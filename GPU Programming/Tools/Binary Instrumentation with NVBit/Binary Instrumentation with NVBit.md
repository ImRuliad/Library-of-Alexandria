---
tags:
  - gpu-programming
  - cuda
  - tools
  - profiling
  - binary-instrumentation
  - sass
  - nvbit
aliases:
  - NVBit
  - GPU Binary Instrumentation
  - Dynamic Binary Instrumentation for GPUs
  - SASS Instrumentation
status: complete
sources:
  - https://research.nvidia.com/publication/2019-10_nvbit-dynamic-binary-instrumentation-framework-nvidia-gpus
  - https://d1qx31qr3h6wln.cloudfront.net/publications/MICRO_2019_NVBit.pdf
  - https://github.com/NVlabs/NVBit
  - https://github.com/NVlabs/NVBit/blob/master/README.md
  - https://github.com/NVlabs/NVBit/releases
  - https://research.nvidia.com/publication/2015-06_flexible-software-profiling-gpu-architectures
  - https://www.cs.utexas.edu/users/skeckler/pubs/ISCA_2015_SASSI.pdf
  - https://github.com/NVlabs/SASSI
  - https://research.nvidia.com/sites/default/files/pubs/2017-04_SASSIFI%3A-An-Architecture-level//2017-ISPASS-SASSIFI.pdf
  - https://research.nvidia.com/publication/2021-06_nvbitfi-dynamic-fault-injection-gpus
  - https://github.com/LLNL/GPU-FPX
  - https://docs.nvidia.com/nsight-compute/ProfilingGuide
  - https://docs.nvidia.com/cupti/api/group__CUPTI__SASS__METRICS__API.html
  - https://eunomia-dev.pages.dev/others/nvbit-tutorial/tools/instr_count
  - https://eunomia-dev.pages.dev/others/cupti-tutorial/cupti_trace_injection
  - https://raw.githubusercontent.com/facebookexperimental/CUTracer/main/readme.md
  - https://www.usenix.org/conference/osdi25/presentation/huang-songlin
  - https://open-neutrino.github.io/Neutrino-Preprint.pdf
  - https://neutrino-gpu.github.io/docs/differs
  - https://sc25.supercomputing.org/proceedings/posters/poster_files/post161s2-file2.pdf
  - https://arxiv.org/html/2507.18729v1
  - https://arxiv.org/html/2603.00551
  - https://arxiv.org/pdf/2609.12299
  - https://arxiv.org/pdf/2611.13762
  - https://arxiv.org/abs/2603.12485
created: 2026-12-11
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Ways to See Inside a Kernel|Three Ways to See Inside a Kernel]]
    - [[#Static vs Dynamic Instrumentation|Static vs Dynamic Instrumentation]]
    - [[#Why the Instrumentation Point Is SASS|Why the Instrumentation Point Is SASS]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Getting Into the Process: Injection|Getting Into the Process: Injection]]
    - [[#The Core: Lifter, Trampolines and Code Swapping|The Core: Lifter, Trampolines and Code Swapping]]
    - [[#The Tool API|The Tool API]]
    - [[#A Complete Tool: Counting Instructions|A Complete Tool: Counting Instructions]]
    - [[#Memory and Branch Tracing: Getting Data Back to the Host|Memory and Branch Tracing: Getting Data Back to the Host]]
    - [[#What It Costs and How Sampling Cuts It|What It Costs and How Sampling Cuts It]]
    - [[#Worked Example: How Much Sampling Buys|Worked Example: How Much Sampling Buys]]
    - [[#NVBit vs CUPTI SASS Metrics vs Nsight Sampling|NVBit vs CUPTI SASS Metrics vs Nsight Sampling]]
    - [[#What People Build With It|What People Build With It]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*NVBit is NVIDIA Research's library for rewriting a GPU program's machine code (SASS) while it runs, so a tool can count, trace or change every instruction of any CUDA program, including closed libraries like cuBLAS, without recompiling anything. It is the foundation under most research GPU tracers, simulators' trace generators, fault injectors and coverage-guided fuzzers.*

- **What it is:** a shared library you link your *tool* against. The tool is loaded into an unmodified CUDA application, gets a callback whenever a kernel is about to launch, walks the kernel's SASS instructions, and asks NVBit to insert calls to small CUDA device functions before or after chosen instructions ([MICRO 2019](https://research.nvidia.com/publication/2019-10_nvbit-dynamic-binary-instrumentation-framework-nvidia-gpus)).
- **Why binary and dynamic:** in ML workloads, precompiled libraries executed 74% to 96% of all instructions (88% on average), so a compiler-based tool that only sees your own source misses most of the work ([NVBit paper](https://d1qx31qr3h6wln.cloudfront.net/publications/MICRO_2019_NVBit.pdf)).
- **How it works:** each instrumented instruction is replaced by a jump to a *trampoline* that saves registers, calls your function, restores registers, runs the original instruction and jumps back. Original and instrumented copies are swapped per launch, so you can instrument one launch in a thousand.
- **What it costs:** instrumenting every instruction of SPEC ACCEL averaged **36.4x** slowdown (up to 112x); instrumenting only the first launch of each grid shape dropped it to **2.3x** with under 0.6% error in the results ([NVBit paper](https://d1qx31qr3h6wln.cloudfront.net/publications/MICRO_2019_NVBit.pdf)).
- **Where it fits:** [[Profiling with Nsight Compute and Nsight Systems|Nsight Compute]] and CUPTI give fixed metrics from hardware counters, PC sampling and NVIDIA's own SASS patching; NVBit is what you reach for when you need a measurement nobody built, such as every address a warp touches.
- **Where it is now (Dec 2026):** NVBit 1.8.2 (Nov 18, 2026) supports compute capability 3.5 to 12.1 on Linux x86_64 and aarch64, has alpha TMA support, and is still a "research prototype" outside the CUDA Toolkit ([README](https://github.com/NVlabs/NVBit/blob/master/README.md); [releases](https://github.com/NVlabs/NVBit/releases)). Newer tools (Meta's CUTracer, Argus, ForeSight, cuFuzz) build on it; Neutrino and Luthier are the main alternatives at the PTX and AMD levels.

## ***The Problem***
---
*Hardware counters tell you how many things happened in a kernel, not which instruction did them or with what values. To answer "which loads are uncoalesced", "what addresses did this warp touch" or "what if this register flipped a bit", you need code that runs alongside every instruction, and on a GPU that code has to be inserted into machine code you usually don't own.*

Some questions a performance engineer or researcher asks, and why the standard tools stop short:

| Question | Why counters and sampling aren't enough |
|---|---|
| Which global loads in cuDNN's convolution touch more than 4 cache lines per warp? | Counters give a kernel-wide total; you need each instruction's addresses ([[Memory Coalescing]]) |
| What is the exact dynamic instruction mix of this kernel, per opcode? | Nsight gives instruction classes; a custom histogram needs per-instruction hooks |
| What memory trace does a [[GPU Architecture Simulators|cycle-level simulator]] need to replay this PyTorch run? | Needs every warp's SASS stream with addresses, in order |
| Does this program produce a floating-point NaN, and in which instruction? | Needs to inspect each FP instruction's result register |
| How does the output change if a register bit flips? | Needs to *write* registers mid-kernel |
| Which device basic blocks did this fuzz input reach? | Needs coverage of closed-source device code ([[Differential Testing and Fuzzing of GPU Compilers and Libraries]]) |

On a CPU the answer has been dynamic binary instrumentation (DBI) for decades: Intel Pin, Valgrind and DynamoRIO rewrite x86 code on the fly. GPUs make this harder in four ways:

1. **The machine code is undocumented.** NVIDIA publishes [[PTX and SASS|PTX]] but not the SASS encoding, and SASS changes every architecture.
2. **There is no OS on the device to trap into.** Rewriting has to happen on the host, before launch, inside the driver's code-loading path.
3. **Thousands of threads run the hook at once.** A hook that costs 20 instructions runs 20 instructions *per thread per instrumented instruction*.
4. **Resources are shared and tight.** The hook can't use shared memory or constant banks the kernel may already fill, and every register it needs is one the kernel might be using ([[Register Pressure and Spilling]]).

## ***Foundations***
---
*Three families of tools look inside GPU kernels, at different costs. Binary instrumentation is the most flexible and the most expensive, and NVBit's design choices (dynamic, at the SASS level, tools written in CUDA) follow from what earlier static approaches could not reach.*

#### **Three Ways to See Inside a Kernel**

| Approach | How it works | Granularity | Typical overhead | Example |
|---|---|---|---|---|
| **Hardware counters** | Read performance-monitor counters before and after (or periodically during) the kernel | Per kernel, or a timeline of samples | "Very low" per NVIDIA ([NCU guide](https://docs.nvidia.com/nsight-compute/ProfilingGuide)), but many metrics need several replay passes | Nsight Compute sections, PM sampling |
| **PC / warp-stall sampling** | Hardware periodically records a warp's program counter and stall reason | Per instruction, statistical | Low; accuracy depends on sample rate | Nsight Compute Source Counters |
| **Instrumentation** | Insert extra code that runs with the program | Every execution of every chosen instruction, exact | Highest: "Software-patched metrics incur the highest overhead, as they require the kernel to be modified" ([NCU guide](https://docs.nvidia.com/nsight-compute/ProfilingGuide)) | NVBit tools, Nsight's `sass_*` metrics, [[Debugging with compute-sanitizer and cuda-gdb|Compute Sanitizer]] |

The first two are fixed menus. Instrumentation is the only one that runs *your* code, so it is the only one that can compute something new: a reuse distance, a per-warp address set, a coverage bitmap.

#### **Static vs Dynamic Instrumentation**

| | Static (compile time) | Dynamic (run time, on the binary) |
|---|---|---|
| **When code is inserted** | While compiling the program | When the driver loads the kernel, before launch |
| **Needs source / rebuild** | Yes | No |
| **Sees closed libraries (cuBLAS, cuDNN, NCCL)** | No | Yes |
| **Sees driver-JIT'd PTX (Triton, NVRTC, OpenACC)** | Only if the instrumenting compiler does the JIT | Yes |
| **Can change what is instrumented per launch** | No, fixed at compile time | Yes |
| **Knows the code well** | Yes, has the compiler's IR and register allocation | Must disassemble and work around register use |
| **GPU examples** | SASSI (in `ptxas`), Compute Sanitizer's compile-time memcheck | NVBit, Luthier (AMD) |

The NVBit paper's main argument is the library row: in Torch7 ML workloads, precompiled libraries executed 74% to 96% of instructions, and excluding them, as a compiler-based tool must, "considerably" overestimated memory divergence ([NVBit paper](https://d1qx31qr3h6wln.cloudfront.net/publications/MICRO_2019_NVBit.pdf)).

#### **Why the Instrumentation Point Is SASS**

A CUDA kernel reaches the GPU as PTX (virtual ISA), SASS (real ISA), or both in a fatbin ([[CUDA Binary Compatibility and Fatbins]]). Instrumenting PTX is easier (it is documented and stable) but has two problems: `ptxas` reorders and optimizes the instrumented PTX, so the result no longer matches what runs uninstrumented, and a PTX instruction does not map one-to-one to SASS instructions. The NVBit authors call PTX-level tools like Ocelot "less precise" for this reason ([NVBit paper](https://d1qx31qr3h6wln.cloudfront.net/publications/MICRO_2019_NVBit.pdf)). SASS is what actually executes, so counts and addresses are exact. The price is that NVBit has to carry its own disassembler and assembler for each GPU family, which is why every new architecture needs a new NVBit release.

## ***How We Got Here***
---
*GPU instrumentation went from compiler hacks inside NVIDIA, to a dynamic framework anyone could use, to a crowded 2025-2026 field where NVBit is the base layer for tracers, fuzzers and simulators and newer projects attack its overhead and portability.*

- **2015, SASSI.** NVIDIA Research's "SASS Instrumentor" was "implemented as the final compiler pass in ptxas", so it did not disturb instruction scheduling or register allocation. Handlers could run before any instruction or only before memory, branch or register-writing instructions. Slowdowns ranged from a harmonic mean of about 1.4x for branch profiling to over 160x whole-program and 722x for the worst kernel, with about 80% of the cost in ABI compliance and register spilling rather than the handler ([SASSI, ISCA 2015](https://www.cs.utexas.edu/users/skeckler/pubs/ISCA_2015_SASSI.pdf)). It needed a recompile, the CUDA 7 toolchain and a Fermi, Kepler or Maxwell GPU ([SASSI repo](https://github.com/NVlabs/SASSI)).
- **2017, SASSIFI.** A SASSI-based fault injector for resilience studies ([ISPASS 2017](https://research.nvidia.com/sites/default/files/pubs/2017-04_SASSIFI%3A-An-Architecture-level//2017-ISPASS-SASSIFI.pdf)); it inherited the recompile requirement.
- **2019, NVBit.** Villa, Stephenson, Nellans and Keckler (MICRO 2019) made the same idea dynamic: intercept the driver, disassemble SASS at load time, patch in trampolines. It supported Kepler through Volta and ran CUDA, OpenCL, OpenACC and CUDA Fortran binaries ([NVBit paper](https://d1qx31qr3h6wln.cloudfront.net/publications/MICRO_2019_NVBit.pdf)). SASSI's repo now reads "SASSI is deprecated! ... please use NVBit!" ([SASSI repo](https://github.com/NVlabs/SASSI)).
- **2020, Accel-Sim.** The Accel-Sim simulator's SASS tracer was built on NVBit; its authors say Accel-Sim "would not exist" without it (see [[GPU Architecture Simulators]]).
- **2021, NVBitFI and iGUARD.** NVIDIA's NVBitFI (DSN 2021) does fault injection "dynamically and selectively", instrumenting only the dynamic kernels it needs, with no source access ([NVBitFI](https://research.nvidia.com/publication/2021-06_nvbitfi-dynamic-fault-injection-gpus)). iGUARD (SOSP 2021) detects races with NVBit-inserted checks running on the GPU ([[GPU Memory Model Testing and Verification]]).
- **2023, GPU-FPX.** An LLNL/Utah tool that detects floating-point exceptions (NaN, Inf, subnormals) in compiled binaries, about "16× faster" than the earlier NVBit-based BinFPE ([GPU-FPX](https://github.com/LLNL/GPU-FPX)).
- **2025, alternatives appear.** Neutrino (OSDI 2025) probes at the PTX and AMD GCN assembly level instead of SASS ([Neutrino](https://www.usenix.org/conference/osdi25/presentation/huang-songlin)); Luthier (ISPASS 2025) brings dynamic binary instrumentation to AMD GPUs ([Luthier](https://sc25.supercomputing.org/proceedings/posters/poster_files/post161s2-file2.pdf)); NVBit 1.7.x adds sm_120, sm_110 and CUDA 13.
- **2026, NVBit as infrastructure.** NVBit 1.8 adds alpha TMA support and green contexts; Meta's CUTracer, cuFuzz (OOPSLA 2026), ForeSight and Argus build on it.

```mermaid
timeline
    title GPU binary instrumentation
    2015 : SASSI, static, inside ptxas
    2017 : SASSIFI fault injection
    2019 : NVBit, dynamic SASS rewriting, Kepler to Volta
    2020 : Accel-Sim SASS tracer on NVBit
    2021 : NVBitFI, iGUARD
    2023 : GPU-FPX floating-point exceptions
    2025 : Neutrino (PTX probes), Luthier (AMD DBI), NVBit sm_120 and CUDA 13
    2026 : NVBit 1.8 TMA alpha, CUTracer, cuFuzz, Argus, ForeSight
```

## ***How It Works***
---
*An NVBit tool is a shared library with a few callbacks. NVBit's core gets it into the process, hands it each kernel's instructions as objects it can inspect, and turns "call this function before that instruction" requests into patched machine code that it swaps in for the launches you choose.*

#### **Getting Into the Process: Injection**

The tool is compiled into a `.so` and loaded into the target program at start-up, with no change to the program:

```bash
# Two common ways to load an NVBit tool
LD_PRELOAD=./tools/instr_count/instr_count.so ./my_app                 # 1
CUDA_INJECTION64_PATH=./tools/instr_count/instr_count.so ./my_app      # 2
```

1. `LD_PRELOAD` tells the Linux dynamic linker to load the library before any other, so its symbols can wrap the CUDA driver API. This is how the 2019 paper describes NVBit's "Driver Interposer" ([NVBit paper](https://d1qx31qr3h6wln.cloudfront.net/publications/MICRO_2019_NVBit.pdf)); GPU-FPX's README still uses it ([GPU-FPX](https://github.com/LLNL/GPU-FPX)).
2. `CUDA_INJECTION64_PATH` asks the CUDA stack itself to load the library when CUDA initializes, the same hook CUPTI-based tracers use ([CUPTI injection tutorial](https://eunomia-dev.pages.dev/others/cupti-tutorial/cupti_trace_injection)). Current NVBit tutorials and Meta's CUTracer document this form ([NVBit tutorial](https://eunomia-dev.pages.dev/others/nvbit-tutorial/tools/instr_count); [CUTracer](https://raw.githubusercontent.com/facebookexperimental/CUTracer/main/readme.md)).

Either way, once inside, NVBit sees every driver API call: module loads, function lookups and launches. That is the moment a [[Kernel Launch Internals and Launch Overhead|kernel launch]] can be intercepted and its code swapped. Interception of the CUDA API in general (shims, virtual devices, remote GPUs) is its own topic; see [[CUDA API Interception and Virtual GPUs]].

#### **The Core: Lifter, Trampolines and Code Swapping**

The 2019 paper describes five parts ([NVBit paper](https://d1qx31qr3h6wln.cloudfront.net/publications/MICRO_2019_NVBit.pdf)):

| Part | Job |
|---|---|
| **Driver interposer** | Wraps driver calls; records each function's register count, stack use, code location and the device functions it calls; forwards events to the tool |
| **Instruction lifter** | Disassembles SASS into a machine-independent `Instr` object per instruction (one-to-one), as a flat list or as basic blocks (falls back to flat when it meets indirect jumps) |
| **Hardware abstraction layer** | Per-family facts: instruction size (64-bit on Kepler to Pascal, 128-bit from Volta), register counts, ABI version, assembler and disassembler |
| **Code generator** | Builds the patched code and trampolines |
| **Code loader / unloader** | Swaps original and instrumented code in place; both are the same size at the same address, so a swap costs about one `cudaMemcpy` of the code |

The code generator's trick is the trampoline. Each instrumented instruction is overwritten with a jump; the jump goes to a small stub that does the bookkeeping and then returns:

```mermaid
flowchart LR
    subgraph Kernel["Patched kernel code"]
        A["instr N-1"] --> J["JMP tramp_N (replaces instr N)"]
        R["instr N+1"]
    end
    subgraph T["Trampoline for instr N"]
        S["Save live registers"] --> P["Load call arguments (predicate, regs, constants)"]
        P --> C["CALL tool device function"]
        C --> Q["Restore registers"]
        Q --> O["Run original instr N (offsets fixed up)"]
    end
    J --> S
    O --> R
```

Three consequences follow from this design:

- **Every active thread pays.** The save, call and restore run on all active threads of the warp each time the instruction executes, even if the tool function only does work in lane 0.
- **Register use matters.** The trampoline saves "the minimum set of registers" from a fixed menu of save/restore routines, but saving to local memory is still costly and can disturb caches ([NVBit paper](https://d1qx31qr3h6wln.cloudfront.net/publications/MICRO_2019_NVBit.pdf)).
- **Patching happens only before a launch.** GPUs can't recompile their own code mid-run, so a kernel is instrumented when it is first launched, and `nvbit_enable_instrumented` picks the original or patched copy for each later launch.

```mermaid
sequenceDiagram
    participant App as CUDA app
    participant NV as NVBit core (in-process)
    participant Tool as Your tool (.so)
    participant GPU
    App->>NV: cuModuleLoad (cubin or PTX)
    NV->>Tool: nvbit_at_cuda_event(cuModuleLoad)
    App->>NV: cuLaunchKernel(f, grid, ...)
    NV->>Tool: nvbit_at_cuda_event(cuLaunchKernel, is_exit=0)
    Tool->>NV: nvbit_get_instrs(f), nvbit_insert_call(...)
    Tool->>NV: nvbit_enable_instrumented(f, true)
    NV->>GPU: copy patched code in, launch
    GPU-->>NV: kernel done
    NV->>Tool: nvbit_at_cuda_event(cuLaunchKernel, is_exit=1)
    Tool->>Tool: read counters, print or log
```

#### **The Tool API**

The API groups, as the paper lists them ([NVBit paper](https://d1qx31qr3h6wln.cloudfront.net/publications/MICRO_2019_NVBit.pdf)):

| Group | Main calls | Used for |
|---|---|---|
| **Callbacks** | `nvbit_at_init`, `nvbit_at_term`, `nvbit_at_cuda_event` (entry and exit of every driver call), `nvbit_at_ctx_init` | Knowing when kernels load and launch |
| **Inspection** | `nvbit_get_instrs`, `nvbit_get_basic_blocks`, `nvbit_get_related_functions`; `Instr` methods for opcode, operands, memory type, line info | Choosing where to instrument |
| **Instrumentation** | `nvbit_insert_call(instr, "fn", IPOINT_BEFORE or IPOINT_AFTER)`; `nvbit_add_call_arg_*` for the guard predicate, a register value, an immediate, a constant-bank value, a memory address; `nvbit_remove_orig` | Inserting the hook and its arguments |
| **Control** | `nvbit_enable_instrumented`, `nvbit_reset_instrumentation` | Choosing per launch, re-instrumenting |
| **Device helpers** | `nvbit_read_reg32/64`, `nvbit_write_reg32/64` | Reading or corrupting application registers (fault injection) |

Recent releases added `nvbit_launch_kernel` and `nvbit_load_tool_module` so a tool can launch its own helper kernels (1.7.7), `nvbit_dump_cubin` (1.7.6), `getSassBinary` and green-context support (1.8), and renamed the tool-thread calls to `nvbit_set_tool_thread` (1.8.1) ([releases](https://github.com/NVlabs/NVBit/releases)).

#### **A Complete Tool: Counting Instructions**

This is a trimmed version of NVBit's `instr_count` example, the "hello world" of GPU binary instrumentation ([NVBit tutorial](https://eunomia-dev.pages.dev/others/nvbit-tutorial/tools/instr_count)). The device side is the function NVBit will call:

```cuda
// inject_funcs.cu: runs on the GPU, called by the trampoline
extern "C" __device__ __noinline__                     // 1
void count_instrs(int pred, int count_warp_level, uint64_t pcounter) {
    const int active_mask = __ballot_sync(__activemask(), 1);      // 2
    const int pred_mask   = __ballot_sync(__activemask(), pred);   // 3
    const int laneid      = threadIdx.x & 31;
    const int first_lane  = __ffs(active_mask) - 1;                // 4
    if (laneid == first_lane) {                                    // 5
        uint64_t n = count_warp_level ? 1 : __popc(pred_mask);     // 6
        atomicAdd((unsigned long long*)pcounter, n);               // 7
    }
}
```

1. `extern "C"` keeps the name unmangled so the host side can refer to it by string; `__noinline__` keeps it a real function the trampoline can call.
2. Which threads of the warp reached this instruction (see [[Warp Divergence and Warp-Level Primitives]]).
3. Which of them have the instruction's guard predicate true, meaning they actually execute it rather than skip it.
4. Pick one leader lane, so the warp does one atomic, not 32.
5. Only the leader updates memory.
6. Count 1 per warp, or the number of threads that really executed.
7. One global atomic per warp per instrumented instruction. This line is most of the tool's cost.

The host side decides where to call it, at each launch:

```cpp
// instr_count.cu: runs on the CPU inside the app's process
__managed__ uint64_t counter = 0;                                   // 1

void nvbit_at_cuda_event(CUcontext ctx, int is_exit, nvbit_api_cuda_t cbid,
                         const char* name, void* params, CUresult* status) {
    if (cbid != API_CUDA_cuLaunchKernel) return;                    // 2
    auto* p = (cuLaunchKernel_params*)params;
    if (!is_exit) {
        for (auto* instr : nvbit_get_instrs(ctx, p->f)) {           // 3
            nvbit_insert_call(instr, "count_instrs", IPOINT_BEFORE);// 4
            nvbit_add_call_arg_guard_pred_val(instr);               // 5
            nvbit_add_call_arg_const_val32(instr, 1);               // 6
            nvbit_add_call_arg_const_val64(instr, (uint64_t)&counter);
        }
        nvbit_enable_instrumented(ctx, p->f, true);                 // 7
        counter = 0;
    } else {
        cudaDeviceSynchronize();                                    // 8
        printf("%s: %lu warp instructions\n", name, counter);
    }
}
```

1. A [[Unified Memory|managed]] counter both CPU and GPU can see.
2. Only kernel launches matter here; other driver calls are ignored.
3. Get the kernel's SASS as `Instr` objects. (The real tool also walks `nvbit_get_related_functions` to catch device functions the kernel calls, and remembers which functions it already patched.)
4. Insert a call to `count_instrs` before every instruction.
5. First argument: the instruction's guard predicate value, per thread.
6. Second and third: constants baked into the trampoline (warp-level mode, the counter's address).
7. Launch the patched copy this time.
8. On launch exit, wait for the kernel and print. The `cudaDeviceSynchronize` also serializes launches, a cost every naive tool pays.

The example tool reads environment variables to narrow its scope: `INSTR_BEGIN`/`INSTR_END` (which instruction indices), `START_GRID_NUM`/`END_GRID_NUM` (which launches), `COUNT_WARP_LEVEL`, `EXCLUDE_PRED_OFF` ([NVBit tutorial](https://eunomia-dev.pages.dev/others/nvbit-tutorial/tools/instr_count)). Those knobs are how real users keep overhead bearable.

#### **Memory and Branch Tracing: Getting Data Back to the Host**

Counting fits in one atomic. Tracing (every address, every branch outcome) produces far more data than fits in GPU memory, so NVBit's `mem_trace` example streams records through a **channel**: a device-side buffer that the injected function pushes records into and a host thread drains.

- **Memory tracing:** instrument instructions whose `Instr` reports a global memory operation; pass the effective address with `nvbit_add_call_arg_mref_addr64`; in the device function, each active lane writes its address and the warp pushes a record with the instruction's index, the CTA and warp ID, and 32 addresses. A host thread reads records and, for example, counts distinct 32-byte sectors per warp instruction, the measurement behind the paper's memory-divergence study and [[Memory Coalescing]] analysis.
- **Branch tracing:** instrument `BRA` and similar control instructions with `IPOINT_BEFORE` and pass the guard predicate; the ballot of the predicate tells you which lanes took the branch, and therefore where [[Warp Divergence and Warp-Level Primitives|divergence]] happens.
- **Basic-block counting:** instrument only the first instruction of each block from `nvbit_get_basic_blocks`, then multiply by block length. This is far cheaper than per-instruction counting; cuFuzz records which device basic blocks ran in the same spirit ([cuFuzz](https://arxiv.org/abs/2603.12485)).

Release-note details show what makes this hard in practice ([releases](https://github.com/NVlabs/NVBit/releases)): NVBit 1.7.5 says "NVBit serializes all kernel launches"; 1.7.7 removed the forced kernel serialization from `mem_trace` and stopped the channel using a separate async copy stream by default; 1.8.1 fixed "a synchronization issue in `channel.hpp`" between GPU producers and the CPU reader; 1.7.7 added parsing of Blackwell [[Tensor Cores|tensor memory]] addresses; 1.8 added alpha support for generating global and shared addresses from [[TMA and Asynchronous Copies|TMA]] instructions on Hopper and Blackwell. Before that, a TMA bulk copy was one instruction whose many addresses a tracer could not see.

#### **What It Costs and How Sampling Cuts It**

The paper's measurements, on a TITAN V (Volta) ([NVBit paper](https://d1qx31qr3h6wln.cloudfront.net/publications/MICRO_2019_NVBit.pdf)):

| Measurement | Result |
|---|---|
| JIT cost of instrumenting every kernel once (SPEC ACCEL, medium inputs) | Under 5% on average, up to about 20%; disassembly is the largest part; worst for programs with many unique kernels |
| Instruction histogram, every instruction, every launch (large inputs) | 36.4x average, up to 112x; the longest benchmark would take about 24 hours |
| Same tool, instrument only the first launch per grid shape | 2.3x average |
| Error introduced by that sampling | Under 0.6% on average; 0% when control flow depends only on grid dimensions |

Newer tools report similar shapes. cuThermo, an NVBit memory heat-map profiler, ran at 1.07x to 1.97x on SpMV and compression codes but 9.86x on GEMM because "GEMM generates a large number of memory access requests"; thread-block sampling is its main fix ([cuThermo](https://arxiv.org/html/2507.18729v1)). GCL-Sampler records only one SM per kernel to keep tracing cost down ([GCL-Sampler](https://arxiv.org/html/2603.00551)). In Argus, an all-CTA PC-to-region mapping pass on NVBit added 109.4 ms to a 37.95 µs kernel, which is why Argus runs it in its own isolated pass and never mixes it with timing measurements ([Argus](https://arxiv.org/pdf/2609.12299)).

Overhead, approximately, scales with:

$$
T_{\text{instr}} \approx T_{\text{orig}} + \sum_{i \in \text{instrumented}} E_i \cdot \left(c_{\text{tramp}} + c_{\text{fn}}\right)
$$

In plain words: added time is the number of times instrumented instructions execute ($E_i$, per warp) times the cost of one trampoline (save, restore, jump) plus your function's body (atomics, channel pushes). So the three levers are: instrument fewer instructions (only memory ops, only block heads), fewer launches (sampling), and make the function cheaper (one atomic per warp, not per thread).

#### **Worked Example: How Much Sampling Buys**

Model a sampled run as a mix: a fraction $f$ of the dynamic work runs instrumented at full slowdown $S$, the rest at native speed.

$$
S_{\text{sampled}} \approx f \cdot S + (1 - f)
$$

With the paper's averages, $S = 36.4$ and $S_{\text{sampled}} = 2.3$:

$$
f \approx \frac{2.3 - 1}{36.4 - 1} = \frac{1.3}{35.4} \approx 3.7\%
$$

So on average only about 4% of SPEC ACCEL's kernel time fell in the first launch of each grid shape, and that small slice was enough for a histogram within 0.6% of the full answer. This is an illustration: averages of ratios do not combine exactly, and the real fraction differs per benchmark. The practical reading holds: if a 10-minute training step would take about 6 hours fully instrumented (36.4x), instrumenting 4% of launches brings it to about 23 minutes.

#### **NVBit vs CUPTI SASS Metrics vs Nsight Sampling**

NVIDIA's own profilers also patch SASS, but only for a fixed set of metrics.

| | NVBit | CUPTI SASS Metrics API | Nsight Compute | PC / PM sampling |
|---|---|---|---|---|
| **Mechanism** | Your device code patched in at any instruction | NVIDIA's SASS patching for a fixed metric list | Metrics named `sass_*` "are SASS metrics collected with SW-patching" in separate replay passes | Hardware samples, no code change |
| **What you can measure** | Anything you can compute from predicates, registers and addresses | Supported per-instruction metrics (e.g. executed instructions), aggregated per GPU, SM or SM sub-partition ([CUPTI](https://docs.nvidia.com/cupti/api/group__CUPTI__SASS__METRICS__API.html)) | Per-instruction source counters, branch efficiency | Stall reasons, timelines |
| **Write registers / change behavior** | Yes | No | No | No |
| **Status** | Research prototype, no guaranteed support | Supported product API | Supported product | Supported product |
| **Overhead** | Depends on your tool; 2x to 100x+ | Argus measured 3.85 to 12.92 ms extra per collection on a 38 µs kernel ([Argus](https://arxiv.org/pdf/2609.12299)) | "Highest overhead" class; timing never collected in those passes ([NCU guide](https://docs.nvidia.com/nsight-compute/ProfilingGuide)) | Low |
| **New architectures** | Needs an NVBit release | Day one with CUDA | Day one with CUDA | Day one, if the hardware supports it |

Rule of thumb: if Nsight Compute or CUPTI already has the metric, use it, because it is supported and works on new GPUs immediately. Reach for NVBit when you need raw per-thread data, custom aggregation, or to change execution (fault injection, delay injection, instruction emulation). ForeSight shows the two used together: NCU's SASS source counters for per-instruction counts, NVBit for per-warp address traces ([ForeSight](https://arxiv.org/pdf/2611.13762)).

#### **What People Build With It**

| Tool | What NVBit does in it | Source |
|---|---|---|
| Accel-Sim tracer | Records each warp's SASS stream and addresses for [[GPU Architecture Simulators|simulation]] | Accel-Sim |
| NVBitFI | Injects bit flips into destination registers of chosen dynamic instructions | [NVBitFI](https://research.nvidia.com/publication/2021-06_nvbitfi-dynamic-fault-injection-gpus) |
| GPU-FPX | Checks FP results for NaN, Inf and subnormals | [GPU-FPX](https://github.com/LLNL/GPU-FPX) |
| iGUARD | Race checks on global memory, run on the GPU | [[GPU Memory Model Testing and Verification]] |
| cuFuzz | Device basic-block coverage for AFL++ | [cuFuzz](https://arxiv.org/abs/2603.12485) |
| CUTracer (Meta) | Per-warp instruction histograms for Triton's Proton profiler, hang detection, and race detection by injecting random delays before `BAR`, `MEMBAR`, `ATOM` and `RED` | [CUTracer](https://raw.githubusercontent.com/facebookexperimental/CUTracer/main/readme.md) |
| cuThermo | Memory heat maps to find inefficient access patterns | [cuThermo](https://arxiv.org/html/2507.18729v1) |
| ForeSight | Per-warp address traces for reuse-distance cache models in an [[Analytical GPU Performance Models|analytical model]]; collection took a median 170 s per workload on H20 vs 233 s for Accel-Sim's tracer | [ForeSight](https://arxiv.org/pdf/2611.13762) |
| Argus | Maps SASS PCs to user-marked code regions per warp, so CUPTI's per-PC metrics can be split by region | [Argus](https://arxiv.org/pdf/2609.12299) |

The original paper also showed instruction *emulation*: replacing a placeholder instruction with a call to a warp-wide 32-point FFT, so the warp executed 21 instructions instead of 150 for the CUDA-code version, a way to prototype new instructions on real hardware ([NVBit paper](https://d1qx31qr3h6wln.cloudfront.net/publications/MICRO_2019_NVBit.pdf)).

## ***Where It Is Now***
---
*As of December 2026, NVBit is actively maintained but still labelled a research prototype. It tracks CUDA releases within weeks, covers Blackwell and Thor, and has started to handle the asynchronous copy and tensor-memory instructions that dominate modern AI kernels. The open questions are overhead, AMD support and visibility into hardware-driven data movement.*

**Versions and support (Dec 2026).** The release page shows day and month only; years below are inferred from the CUDA header version each release bundles ([releases](https://github.com/NVlabs/NVBit/releases)).

| Release | Date | Changes |
|---|---|---|
| 1.7.4 | Feb 2025 | sm_120 support; some APIs now take a `CUcontext` (breaking) |
| 1.7.5 | Jun 2025 | CUDA 12.9 headers; SASS text now matches `nvdisasm`; race fix in multithreaded programs |
| 1.7.6 | Sep 2025 | CUDA 13.0; sm_110 (Thor); `nvbit_dump_cubin`; line info on Hopper and newer only by disassembling the cubin with `nvdisasm` |
| 1.7.7 | Feb 2026 | CUDA 13.1; tensor-memory address parsing; device `printf`/`assert` in tool code; tools can launch their own kernels |
| 1.8 | Apr 6, 2026 | CUDA 13.2; TMA support ("Alpha release with limitations") on Hopper and Blackwell; green contexts; `getSassBinary` |
| 1.8.1 | Sep 29, 2026 | Build moved to CMake (Makefiles removed); tool-thread API renamed; uniform-register (`URZ`) index decoding fixed for Blackwell and newer |
| 1.8.2 | Nov 18, 2026 | CUDA 13.5 headers; fix for older drivers (pre-590.44.01); cooperative-launch counting fix |

Requirements per the README: compute capability 3.5 to 12.1, Linux on x86_64 or aarch64, CUDA 12.0 or newer, GCC 8.5 or newer. NVBit is "not part of the official CUDA toolkit" and comes with no guaranteed support ([README](https://github.com/NVlabs/NVBit/blob/master/README.md)). Rubin is compute capability 10.7 ([[Vera Rubin Architecture]]), inside that range, but no release note names it; treat Rubin support as unconfirmed until one does.

**The ecosystem.** Most 2025-2026 GPU measurement research that needs instruction-level data uses NVBit: simulators' samplers (GCL-Sampler, Feb 2026), analytical models (ForeSight, late 2026), fuzzers (cuFuzz, OOPSLA 2026), and production-oriented tooling from Meta (CUTracer, Argus). The pattern in the newest work is to run NVBit in its own pass and join its results with CUPTI or Nsight data afterwards, because NVBit's timing distortion would spoil timing metrics.

**The alternatives.**

| | NVBit | Neutrino | Luthier |
|---|---|---|---|
| Level | SASS (machine code) | PTX on NVIDIA, GCN assembly on AMD | AMD machine code, lifted to LLVM MIR |
| Hook | Driver interposition | `LD_PRELOAD` wrapper of `libcuda`/`libamdhip` module-load and launch calls, then re-assemble with `ptxas` | Intercept launches, JIT-compile and inline instrumentation |
| Vendors | NVIDIA | NVIDIA and AMD | AMD |
| Reported overhead | 2.3x sampled to 36.4x full (histogram, 2019) | About 1.04x for lightweight probes, 7.12x for a full memory trace | About 50x on an instruction counter, which the authors call 10x lower than NVBit's |
| Source | [NVBit paper](https://d1qx31qr3h6wln.cloudfront.net/publications/MICRO_2019_NVBit.pdf) | [Neutrino preprint](https://open-neutrino.github.io/Neutrino-Preprint.pdf) | [Luthier](https://sc25.supercomputing.org/proceedings/posters/poster_files/post161s2-file2.pdf) |

The numbers in that row are not comparable head to head: they use different tools, GPUs (Luthier compares its MI100 runs with NVBit on a V100) and workloads. Neutrino's critique of NVBit is about design, not speed: injected functions are "pure" device functions that can't share state, so a probe that needs a value from an earlier point (timing an instruction, for example) has to round-trip through memory ([Neutrino site](https://neutrino-gpu.github.io/docs/differs)). Neutrino's PTX level has the opposite weakness: `ptxas` re-optimizes the probed code, so what runs is not exactly the original kernel (one probed kernel ran faster, which the authors attribute to scheduling changes).

## ***Trade-offs & Open Problems***
---
*Binary instrumentation buys total visibility at the cost of speed, fidelity and dependence on a research tool that must reverse-engineer each new GPU. Most open problems come from the newest hardware: work done by asynchronous engines that no SASS instruction fully describes.*

| Trade-off | What it means in practice |
|---|---|
| **Visibility vs speed** | Full instrumentation is tens to hundreds of times slower; sampling launches or blocks is mandatory for real workloads |
| **Observation changes behavior** | Instrumentation can change results of programs with races or timing dependence ([NVBit paper](https://d1qx31qr3h6wln.cloudfront.net/publications/MICRO_2019_NVBit.pdf)); cuDNN can pick different algorithms under profiling, which raised GCL-Sampler's error on phi-2 to about 10% ([GCL-Sampler](https://arxiv.org/html/2603.00551)) |
| **No timing** | An instrumented run's cycle counts are meaningless; time separately, as Argus and Nsight do |
| **Serialization** | Tools that sync at each launch exit destroy stream concurrency, so overlap bugs (see [[Streams, Events and Async Execution]]) may vanish under the tool |
| **Hook restrictions** | Injected functions can't use shared or constant memory or call the libraries being instrumented ([NVBit paper](https://d1qx31qr3h6wln.cloudfront.net/publications/MICRO_2019_NVBit.pdf)) |
| **Replacing instructions is unsafe** | `nvbit_remove_orig` works, but "NVBit does not guarantee that the application will continue to work correctly" ([README](https://github.com/NVlabs/NVBit/blob/master/README.md)) |
| **Coverage of new GPUs lags** | Each architecture needs new decoding; bugs like the Blackwell `URZ` index (fixed in 1.8.1) show how subtle this is ([[Uniform Registers and the Uniform Datapath]]) |
| **Clashes with other tools** | Running NVBit and [[Debugging with compute-sanitizer and cuda-gdb|Compute Sanitizer]] in the same process interferes; cuFuzz runs them in separate processes |

Open problems as of late 2026:

- **Asynchronous engines.** A TMA load or a `tcgen05` tensor-memory operation is one SASS instruction whose real work (many addresses, many bytes) happens in hardware. NVBit 1.8's TMA support is alpha and generates the addresses on the host from the TMA instruction; that tells a tool which bytes a copy covers, not when the copy engine moved them ([releases](https://github.com/NVlabs/NVBit/releases)).
- **Line info on Hopper and newer.** NVBit can't map instructions to source lines directly on Hopper and later; tools must disassemble the cubin with `nvdisasm` ([releases](https://github.com/NVlabs/NVBit/releases)).
- **Overhead.** The trampoline's save/restore is the dominant cost. The 2019 paper noted that reserving dedicated registers for instrumentation would avoid it but would lower [[Occupancy and Latency Hiding|occupancy]] and need a new ABI; Luthier's approach (inline the hook, reuse free registers) is the main published answer.
- **Portability and licensing.** NVBit is NVIDIA-only and ships under the CUDA Toolkit EULA rather than an open-source license (GPU-FPX distributes its code as patch files for that reason ([GPU-FPX](https://github.com/LLNL/GPU-FPX))). AMD has Luthier and Neutrino, and no tool spans both vendors at the machine-code level.
- **Undocumented compiler-set state.** Accurate tracing for simulators increasingly needs the control bits `ptxas` encodes into each instruction (stall counts, barriers); see [[Register File, Operand Collectors and Compiler Control Bits]].

## ***Resources***
---
*Start with the MICRO 2019 paper and the repo's example tools; the release notes are the only record of what works on Hopper and Blackwell.*

**Primary**
- [NVBit: A Dynamic Binary Instrumentation Framework for NVIDIA GPUs, Villa et al., MICRO 2019](https://research.nvidia.com/publication/2019-10_nvbit-dynamic-binary-instrumentation-framework-nvidia-gpus) ([PDF](https://d1qx31qr3h6wln.cloudfront.net/publications/MICRO_2019_NVBit.pdf))
- [NVlabs/NVBit repository](https://github.com/NVlabs/NVBit), [README](https://github.com/NVlabs/NVBit/blob/master/README.md) and [releases](https://github.com/NVlabs/NVBit/releases)
- [Flexible Software Profiling of GPU Architectures (SASSI), Stephenson et al., ISCA 2015](https://research.nvidia.com/publication/2015-06_flexible-software-profiling-gpu-architectures) ([PDF](https://www.cs.utexas.edu/users/skeckler/pubs/ISCA_2015_SASSI.pdf)); [SASSI repo (deprecated)](https://github.com/NVlabs/SASSI)
- [NVBitFI: Dynamic Fault Injection for GPUs, Tsai et al., DSN 2021](https://research.nvidia.com/publication/2021-06_nvbitfi-dynamic-fault-injection-gpus)
- [Nsight Compute Profiling Guide](https://docs.nvidia.com/nsight-compute/ProfilingGuide): SW-patched `sass_*` metrics, PM and warp-state sampling
- [CUPTI SASS Metrics API](https://docs.nvidia.com/cupti/api/group__CUPTI__SASS__METRICS__API.html)

**Tutorials**
- [NVBit tutorial: instruction counting](https://eunomia-dev.pages.dev/others/nvbit-tutorial/tools/instr_count)
- [CUPTI trace injection tutorial](https://eunomia-dev.pages.dev/others/cupti-tutorial/cupti_trace_injection): how `CUDA_INJECTION64_PATH` loading works

**Tools built on NVBit**
- [CUTracer (Meta)](https://raw.githubusercontent.com/facebookexperimental/CUTracer/main/readme.md)
- [GPU-FPX (LLNL)](https://github.com/LLNL/GPU-FPX)
- [cuThermo: GPU memory heat-map profiling, Zhao et al., Jul 2025](https://arxiv.org/html/2507.18729v1)
- [cuFuzz, Ibn Ziad & Kozyrakis, OOPSLA 2026](https://arxiv.org/abs/2603.12485)
- [GCL-Sampler, Wang et al., Feb 2026](https://arxiv.org/html/2603.00551)
- [Argus: cross-layer GPU measurements around semantic regions, Yao et al., 2026](https://arxiv.org/pdf/2609.12299)
- [ForeSight / UnitSight: Exploiting What NVIDIA Profilers Hide, Wang et al., 2026](https://arxiv.org/pdf/2611.13762)

**Alternatives**
- [Neutrino: Fine-grained GPU Kernel Profiling via Programmable Probing, Huang & Wu, OSDI 2025](https://www.usenix.org/conference/osdi25/presentation/huang-songlin) ([preprint](https://open-neutrino.github.io/Neutrino-Preprint.pdf); [comparison page](https://neutrino-gpu.github.io/docs/differs))
- [Luthier: A Dynamic Binary Instrumentation Framework Targeting AMD GPUs, Raayai-Ardakani, Rubin & Kaeli, ISPASS 2025 (SC25 poster)](https://sc25.supercomputing.org/proceedings/posters/poster_files/post161s2-file2.pdf)

## ***Related Notes***
---
*NVBit sits between the profilers that report fixed metrics and the simulators, fuzzers and checkers that need raw instruction streams.*

- [[Profiling with Nsight Compute and Nsight Systems]]: the supported profilers and their SASS-patched metrics
- [[GPU Architecture Simulators]]: Accel-Sim's NVBit tracer
- [[Differential Testing and Fuzzing of GPU Compilers and Libraries]]: cuFuzz's NVBit coverage
- [[GPU Memory Model Testing and Verification]]: iGUARD
- [[Debugging with compute-sanitizer and cuda-gdb]]
- [[Benchmarking GPU Kernels Correctly]]: why instrumented runs can't be timed
- [[GPU Microbenchmarking]]
- [[Analytical GPU Performance Models]]
- [[GPU Fault Tolerance in Production]]: what fault injection studies feed
- [[PTX and SASS]]
- [[CUDA Binary Compatibility and Fatbins]]
- [[Kernel Launch Internals and Launch Overhead]]
- [[Memory Coalescing]]
- [[Warp Divergence and Warp-Level Primitives]]
- [[Register Pressure and Spilling]]
- [[Occupancy and Latency Hiding]]
- [[TMA and Asynchronous Copies]]
- [[Tensor Cores]]
- [[Uniform Registers and the Uniform Datapath]]
- [[Green Contexts and SM Partitioning]]
- [[Triton]]
- [[ROCm and HIP]]
- [[CUDA API Interception and Virtual GPUs]] — Shims that limit, forward or fake CUDA calls rather than observe them.
- [[Register File, Operand Collectors and Compiler Control Bits]] — The control bits and register file that instrumented code must respect.
- [[Binary Lifting and Decompilation]]: the CPU-side theory of lifting machine code
- [[Inline Caches and Code Patching]]: patching running code on CPUs
- [[Sanitizers]]
- [[eBPF Whole-System Profilers]]: the CPU-side programmable-probe model Neutrino borrows from
