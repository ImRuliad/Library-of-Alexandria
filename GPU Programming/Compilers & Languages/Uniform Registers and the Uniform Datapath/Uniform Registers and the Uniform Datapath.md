---
tags:
  - gpu-programming
  - cuda
  - compilers
  - sass
  - ptxas
  - uniform-registers
  - uniform-datapath
  - scalarization
  - register-file
  - constant-memory
status: complete
sources:
  - https://arxiv.org/pdf/1903.07486
  - https://developer.download.nvidia.com/video/gputechconf/gtc/2019/presentation/s9839-discovering-the-turing-t4-gpu-architecture-with-microbenchmarks.pdf
  - https://www.old.hotchips.org/hc31/HC31_2.12_NVIDIA_final.pdf
  - https://patents.google.com/patent/US10866806
  - https://docs.nvidia.com/cuda/archive/13.4.3/cuda-binary-utilities/index.html
  - https://docs.nvidia.com/cuda/archive/13.4.3/pdf/CUDA_Binary_Utilities.pdf
  - https://arxiv.org/pdf/2503.20481
  - https://arxiv.org/pdf/2611.13860
  - https://people.eecs.berkeley.edu/%7Ekrste/papers/scalarization-cgo2013.pdf
  - https://grigoryevko.github.io/nvopen-tools/ptxas/passes/uniform-regs.html
  - https://grigoryevko.github.io/nvopen-tools/ptxas/targets/blackwell.html
  - https://forums.developer.nvidia.com/t/whats-uniform-register-in-turing/65406
  - https://forums.developer.nvidia.com/t/how-to-apply-uniform-datapath-instruction/261562
  - https://forums.developer.nvidia.com/t/does-every-access-to-constant-memory-require-an-ldc/339212
  - https://forums.developer.nvidia.com/t/why-compiler-prefer-to-use-registers-to-cache-hot-data-rather-than-constant-memory/232471
  - https://forums.developer.nvidia.com/t/what-does-desc-mean-in-sass/258352
  - https://forums.developer.nvidia.com/t/ptx-miscompiled-to-sass-in-a-specific-case-shared-memory-buffer-index/245964
  - https://uliegecsm.github.io/reprospect/api/reprospect.test.sass.instruction.load.html
  - https://newsletter.semianalysis.com/p/dissecting-nvidia-blackwell-tensor
  - https://rocm.blogs.amd.com/software-tools-optimization/amdgcn-isa/README.html
  - https://rocm.docs.amd.com/projects/rocprofiler-compute/en/latest/conceptual/cdna/pipeline-descriptions.html
  - https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.14.1/LLVM/llvm/html/ConvergenceAndUniformity.html
  - https://max.modular.com/api/mojo/max/gpu/primitives/id/warp_id/
created: 2026-12-10
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Uniform vs Divergent Values|Uniform vs Divergent Values]]
    - [[#Two Register Files per Warp|Two Register Files per Warp]]
    - [[#Reading the U in SASS|Reading the U in SASS]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Sub-Core Picture|The Sub-Core Picture]]
    - [[#What the Compiler Promotes|What the Compiler Promotes]]
    - [[#Uniform Registers in Memory Instructions|Uniform Registers in Memory Instructions]]
    - [[#Constants - ULDC, LDCU and the sm_90 LDC Change|Constants: ULDC, LDCU and the sm_90 LDC Change]]
    - [[#Worked Example - Registers Saved and Occupancy|Worked Example: Registers Saved and Occupancy]]
    - [[#Asynchronous Hardware Is Driven From Uniform Registers|Asynchronous Hardware Is Driven From Uniform Registers]]
    - [[#Uniform Floating Point on Blackwell|Uniform Floating Point on Blackwell]]
    - [[#AMD's Scalar Unit for Comparison|AMD's Scalar Unit for Comparison]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Since Turing, every NVIDIA warp has a second, small register file holding one 32-bit value for the whole warp, and a narrow datapath that computes on it. ptxas, not the programmer, decides which values go there; you only see it as `UR` registers and `U`-prefixed opcodes in SASS.*

- **What it is:** per warp, 64 uniform registers (`UR0`–`UR62` plus the zero register `URZ`) and 8 uniform predicates (`UP0`–`UP6` plus `UPT`), next to the usual per-thread `R` registers ([Jia et al. 2019](https://arxiv.org/pdf/1903.07486); [Huerta et al. 2025](https://arxiv.org/pdf/2503.20481)).
- **Why it exists:** values every lane shares (kernel parameters, `blockIdx`, loop counters, base addresses) were stored 32 times and computed 32 times. A uniform copy is stored once and computed once, off the main math pipes ([Hot Chips 31, Turing](https://www.old.hotchips.org/hc31/HC31_2.12_NVIDIA_final.pdf); [patent US10866806](https://patents.google.com/patent/US10866806)).
- **Who controls it:** only ptxas. There is no PTX or CUDA C++ way to ask for a uniform register ([Robert Crovella and njuffa, NVIDIA forums, Aug 2023](https://forums.developer.nvidia.com/t/how-to-apply-uniform-datapath-instruction/261562)). You can only make uniformity easy for the compiler to prove.
- **Where it grew:** Turing (integer ALU, `ULDC`), Ampere (`REDUX`, memory descriptors in `UR`), Hopper (TMA, cluster barriers and `setmaxnreg` issue from it), Blackwell (`LDCU` replaces `ULDC`, uniform FP32 math, and `tcgen05` MMAs issue as `UTC*` instructions) ([CUDA Binary Utilities 13.4.3](https://docs.nvidia.com/cuda/archive/13.4.3/pdf/CUDA_Binary_Utilities.pdf)).
- **Why sm_90 code loads constants first:** from sm_90 on, the compiler no longer folds constant-bank operands into arithmetic; it loads them with `LDC`/`ULDC` (and on Blackwell `LDCU`) and then uses the register. NVIDIA has not said why ([njuffa, NVIDIA forums, Jul 2025](https://forums.developer.nvidia.com/t/does-every-access-to-constant-memory-require-an-ldc/339212)).

## ***The Problem***
---
*A SIMT machine computes everything per thread, even values that are the same in every thread. That wastes registers, register-file bandwidth and issue slots on bookkeeping that a warp only needs once.*

Look at any GEMM or stencil kernel and count what is really per-thread. The tile origin (`blockIdx.x * TILE`), the loop counter `k`, the matrix strides, the base pointers, the loop bound: all identical across the 32 lanes. On a pure SIMT design each of these sits in a 32-lane vector register, so one 4-byte value costs 128 bytes of register file, and every update (`k += 16`) is a full warp instruction that reads and writes 32 lanes.

Studies before Turing put a number on the waste. Lee et al. found that about **30% of thread registers** hold warp-uniform data and about **30% of instructions** are fully redundant across threads; scalarizing them cut instructions dispatched by **29%**, register-file reads and writes by **31%** and per-thread register usage by **20–33%** in their simulator ([Lee et al., CGO 2013](https://people.eecs.berkeley.edu/%7Ekrste/papers/scalarization-cgo2013.pdf)).

The waste matters most in the kernels people care about. Registers per thread decide how many warps fit on an SM ([[Occupancy and Latency Hiding]], [[Register Pressure and Spilling]]), and tensor-core kernels spend nearly all their registers on accumulators. Every register a loop counter does not take is one more for the math.

## ***Foundations***
---
*Three ideas are enough to read uniform code: what makes a value uniform, the two register files a warp owns, and how SASS marks the uniform side.*

### Uniform vs Divergent Values

A value is **uniform** if every active thread of the warp holds the same value for it, and **divergent** if threads may differ. LLVM's definition is the same idea stated precisely: the output of two converged dynamic instances is uniform "if and only if it compares equal for those two dynamic instances" ([LLVM, Convergence and Uniformity](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.14.1/LLVM/llvm/html/ConvergenceAndUniformity.html)).

| Usually uniform | Usually divergent |
|---|---|
| Kernel parameters, `__constant__` reads with a uniform index | `threadIdx`, lane ID |
| `blockIdx`, `gridDim`, `blockDim` | Loads from a per-thread address |
| Loop counters and bounds built from the above | A value merged after a divergent branch |
| Arithmetic on uniform inputs only | Anything derived from a divergent value |

A compiler must *prove* uniformity; a value that happens to be equal at run time but cannot be proven equal stays per-thread. The proof is a forward "divergence" propagation from known-divergent sources, plus control-flow reasoning about branches ([[Warp Divergence and Warp-Level Primitives]]).

### Two Register Files per Warp

| | Regular registers | Uniform registers |
|---|---|---|
| Names in SASS | `R0`–`R254`, `RZ` | `UR0`–`UR62`, `URZ` |
| Copies | One per thread (32 per warp) | One per warp |
| Width | 32 bits per thread | 32 bits per warp |
| Predicates | `P0`–`P6`, `PT` (per thread) | `UP0`–`UP6`, `UPT` (per warp) |
| Who reads them | Every instruction | Uniform instructions, and many regular instructions as an operand |

Sources: 64 uniform registers per warp including `URZ` ([Jia et al. 2019](https://arxiv.org/pdf/1903.07486)); "Each warp has 64 private, 32-bit registers that store values shared by all the threads of the warp" and eight 1-bit uniform predicates ([Huerta et al. 2025](https://arxiv.org/pdf/2503.20481)).

The key asymmetry: **regular instructions can read uniform registers**, but uniform instructions almost only touch uniform registers ([Jia et al. 2019](https://arxiv.org/pdf/1903.07486)). So a uniform value can feed per-thread math directly as an operand (for example an `IMAD` that reads `UR4`), while getting a per-thread value *into* the uniform file needs an explicit move (`R2UR`) or a reduction (`REDUX`, `VOTEU`).

Jia et al. also note that the per-kernel register limit stayed at 256 "including both regular and uniform registers", and that `cuobjdump -dump-resource-usage` reports one count that includes both ([Jia et al. 2019](https://arxiv.org/pdf/1903.07486)).

### Reading the U in SASS

A leading `U` marks an instruction that runs on the uniform datapath. The families, from NVIDIA's own instruction tables ([CUDA Binary Utilities 13.4.3](https://docs.nvidia.com/cuda/archive/13.4.3/pdf/CUDA_Binary_Utilities.pdf)):

| Family | Examples | Meaning |
|---|---|---|
| Uniform integer ALU | `UIADD3`, `UIMAD`, `ULOP3`, `USHF`, `UISETP`, `USEL`, `UMOV` | Add, multiply, logic, shift, compare, select on `UR` |
| Moves into the uniform file | `S2UR`, `R2UR`, `UP2UR`, `UR2UP` | Special register, vector register or predicate into `UR` (and back for predicates) |
| Warp reductions into `UR` | `REDUX`, `VOTEU` | Reduce or vote across lanes, result in one uniform register |
| Constant loads | `ULDC` (Turing to Hopper), `LDCU` and `CS2UR` (Blackwell) | Constant bank into `UR` |
| Branches | `BRXU`, `JMXU` | Indirect branch through a uniform offset |
| Asynchronous engines | `UTMALDG`, `UBLKCP`, `UTCHMMA`, `UTCBAR` | TMA, bulk copies and Blackwell tensor-core MMA, issued with `UR` operands |

PTX has no uniform registers. Its `.uni` suffix (`bra.uni`) tells the assembler a branch is non-divergent, but "bra.uni is not a uniform datapath instruction" ([Robert Crovella, NVIDIA forums, Aug 2023](https://forums.developer.nvidia.com/t/how-to-apply-uniform-datapath-instruction/261562)). Uniform registers appear only after ptxas ([[PTX and SASS]]).

## ***How We Got Here***
---
*Scalarizing SIMT code was a research topic before it was NVIDIA hardware. NVIDIA added a uniform datapath with Turing in 2018 and has given it more work in every generation since.*

```mermaid
timeline
    title Uniform datapath on NVIDIA GPUs
    2013 : Lee et al. (CGO) quantify scalarization on a simulated SIMT GPU
    2017-2018 : NVIDIA files "Uniform register file" patent (priority Nov 2017)
    2018 : Turing (sm_75) adds uniform registers, uniform predicates and an integer uniform datapath
    2020 : Ampere (sm_80) adds REDUX and memory descriptors held in UR
    2022 : Hopper (sm_90) issues TMA, bulk copies, cluster barriers and setmaxnreg from the uniform side
    2024-2025 : Blackwell (sm_100/sm_120) adds LDCU, uniform FP32 math and UTC* tensor-core instructions
```

- **Before Turing.** NVIDIA GPUs had no scalar path; uniform work ran as ordinary warp instructions. Constants could already be read as instruction operands straight from the constant bank (`c[bank][offset]`), which avoided a register for kernel parameters ([[Constant Memory and the Constant Caches]]).
- **The patent.** "Uniform register file for improved resource utilization" (filed Feb 2018, priority Nov 2017, granted Dec 2020; inventors include Jack Choquette) describes a compiler that splits a program into "cohesive blocks" with no divergent instructions, ties each to uniform registers, and runs them on a uniform datapath beside the vector datapath, so "a single copy of data" serves all threads ([US10866806B2](https://patents.google.com/patent/US10866806)).
- **Turing, 2018.** NVIDIA's Hot Chips 31 talk listed "New Uniform registers and datapath" as a change from Pascal: "Automatically promote ops/data when warp-uniform data is detected" and "Executed by an independent datapath" ([John Burgess, Hot Chips 31, Aug 2019](https://www.old.hotchips.org/hc31/HC31_2.12_NVIDIA_final.pdf)). Citadel's microbenchmarking report described it as "a separate, integer-only, scalar datapath" meant to keep index and loop bookkeeping off the floating-point pipes, and enumerated the 64 registers by disassembly ([Jia et al. 2019](https://arxiv.org/pdf/1903.07486)). Forum users found it the same way, by spotting `UR` in SASS ([NVIDIA forums, Sep 2018](https://forums.developer.nvidia.com/t/whats-uniform-register-in-turing/65406)).
- **Ampere and Ada.** The table adds `REDUX` ("Reduction of a Vector Register into a Uniform Register") and `UF2FP` ([CUDA Binary Utilities 13.4.3](https://docs.nvidia.com/cuda/archive/13.4.3/cuda-binary-utilities/index.html)). Global loads start carrying a descriptor operand in a uniform register, `LDG.E R3, desc[UR4][R6.64]` on sm_86 ([NVIDIA forums, 2023–2024](https://forums.developer.nvidia.com/t/what-does-desc-mean-in-sass/258352)).
- **Hopper.** The uniform side becomes the launch pad for asynchronous hardware: `UTMALDG`, `UBLKCP`, `UCGABAR_ARV`/`UCGABAR_WAIT` (cluster barriers) and `USETMAXREG` ("Release, Deallocate and Allocate Registers", the SASS form of `setmaxnreg`) ([CUDA Binary Utilities 13.4.3](https://docs.nvidia.com/cuda/archive/13.4.3/cuda-binary-utilities/index.html)). Compiled code also stops folding constant operands into arithmetic ([[#Constants - ULDC, LDCU and the sm_90 LDC Change|below]]).
- **Blackwell.** 28 uniform-datapath opcodes appear that Hopper's table lacks, including FP32 math (`UFADD`, `UFFMA`, `UFMUL`), conversions, `LDCU` and `CS2UR` in place of `ULDC`, and `UGETNEXTWORKID` for [[Persistent Kernels and Stream-K|persistent]] tile schedulers ([CUDA Binary Utilities 13.4.3, Blackwell and Rubin table](https://docs.nvidia.com/cuda/archive/13.4.3/pdf/CUDA_Binary_Utilities.pdf)).

## ***How It Works***
---
*The uniform datapath is a narrow unit beside each warp scheduler. ptxas finds provably uniform values, rewrites their producers into `U` instructions, and lets ordinary instructions read the result as an operand.*

### The Sub-Core Picture

Each SM has four sub-cores (partitions), each with its own scheduler. NVIDIA's Turing slide shows, per sub-core, a 64 KB regular register file ("512\*32b\*32 threads = 64kB"), a scheduler issuing "1 warp instr/clk", and a uniform datapath at "UDP 1 instr/2 clk" next to a uniform register file ([Hot Chips 31](https://www.old.hotchips.org/hc31/HC31_2.12_NVIDIA_final.pdf)).

```mermaid
block-beta
    columns 3
    sched["Warp scheduler\n1 warp instr / clk"]:3
    rf["Regular RF\n64 KB per sub-core\n32 lanes x 32 bit"] urf["Uniform RF\n1 x 32 bit per register\nUR0-UR62, URZ"] ctl["Constant caches\nL0 / L1 constant"]
    vdp["Vector math pipes\nFMA, INT, tensor, LSU"]:2 udp["Uniform datapath\n1 instr / 2 clk"]
```

Two numbers follow from that slide. A uniform instruction still uses one of the scheduler's issue slots, but it does one lane of work instead of 32 and leaves the vector pipes free. And the uniform datapath accepts at most one instruction every two cycles per sub-core, so a stream that was half uniform would saturate it.

Microbenchmarks add a few timings. Global loads whose address comes from uniform registers are slightly faster to issue and complete: on the GPUs Huerta et al. measured, a 32-bit global load had RAW/WAW latency of **29 cycles** with a uniform address versus **32** with a regular one, "because all threads in a warp share the same register, and thus, a single memory address needs to be computed" ([Huerta et al. 2025](https://arxiv.org/pdf/2503.20481)).

### What the Compiler Promotes

You cannot write a uniform register in CUDA C++ or PTX. ptxas "decides during optimization which instructions go to which datapath", using heuristics that are undisclosed and may change ([njuffa, NVIDIA forums, Aug 2023](https://forums.developer.nvidia.com/t/how-to-apply-uniform-datapath-instruction/261562)).

A reverse-engineering project that documents ptxas internals (unofficial; it describes ptxas 13.0) gives a consistent picture ([nvopen-tools, uniform register passes](https://grigoryevko.github.io/nvopen-tools/ptxas/passes/uniform-regs.html)):

- **Sources of uniformity:** kernel parameters read from constant memory, `LDC` with a uniform address, special registers such as `SR_CTAID` (`blockIdx`), and arithmetic on uniform inputs.
- **Sources of divergence:** thread ID, lane ID, loads from thread-dependent addresses, and merges after divergent branches.
- **What gets moved:** a uniform value whose producing instruction has a `U` form (`IMAD`, `IADD3`, `LOP3`, `ISETP`, `MOV`, `SEL`, ...) and whose consumers can all read `UR`. Per-thread math like `FFMA` and memory operations stay vector instructions; they read the uniform value as an operand.
- **A budget:** the pass tracks uniform-register pressure and stops promoting when the 63 usable registers would overflow, preferring long-lived, heavily used values.

In code, the useful habit is to keep uniform things visibly uniform:

```cuda
__global__ void axpy_tiles(const float* __restrict__ x, float* __restrict__ y,
                           float a, int n, int tiles_per_block) {
    int tile0 = blockIdx.x * tiles_per_block;          // uniform: blockIdx and a parameter
    for (int t = 0; t < tiles_per_block; ++t) {        // uniform: counter and bound
        int base = (tile0 + t) * blockDim.x;           // uniform
        int i = base + threadIdx.x;                    // divergent: adds threadIdx
        if (i < n) y[i] = a * x[i] + y[i];             // per-thread math, uniform operands
    }
}
```

- `tile0`, `t` and `base` depend only on `blockIdx`, `blockDim`, a kernel parameter and a counter, so the compiler can prove them uniform and is free to keep them in `UR` and update them with `UIADD3`/`UIMAD`.
- `i` adds `threadIdx.x`, so it is per-thread and lives in an `R` register; the bounds check `i < n` is a per-thread predicate.
- The multiply-add uses `a` as an operand. On sm_90 and later, expect `a` to be loaded once into a register before the loop rather than read from the constant bank inside the `FFMA`.

Whether ptxas actually does this for a given kernel is visible only in SASS (`cuobjdump -sass`): look for `UIADD3`, `UIMAD` and `UISETP` in the loop body.

A common way to *help* the proof is to broadcast a value from one lane, so the compiler sees it is identical across the warp: for example computing a warp index as `__shfl_sync(0xffffffff, threadIdx.x / 32, 0)`. Forum users name this pattern as the one known trigger ([NVIDIA forums, Jul 2023](https://forums.developer.nvidia.com/t/how-to-apply-uniform-datapath-instruction/261562)), and Mojo's `warp_id` has a `broadcast` option that "broadcasts the warp ID to all threads in the warp, ensuring that all threads in the same warp have the same value" ([Modular docs](https://max.modular.com/api/mojo/max/gpu/primitives/id/warp_id/)). NVIDIA has not documented that the broadcast guarantees promotion.

### Uniform Registers in Memory Instructions

Since Ampere, ordinary loads and stores carry a uniform-register operand:

```
/*0020*/ ULDC.64 UR4, c[0x0][0x118] ;        // sm_86
/*0080*/ LDG.E R3, desc[UR4][R6.64] ;         // sm_86
```

- `ULDC.64 UR4, c[0x0][0x118]` loads a 64-bit value from constant bank 0 (where the driver places launch data) into the uniform pair `UR4:UR5`, once per warp ([sm_86 SASS, NVIDIA forums, Mar 2023](https://forums.developer.nvidia.com/t/ptx-miscompiled-to-sass-in-a-specific-case-shared-memory-buffer-index/245964)).
- `LDG.E R3, desc[UR4][R6.64]` is a per-thread global load: each lane's address is in `R6:R7`, and `desc[UR4]` is a memory descriptor shared by the warp ([sm_86 SASS, NVIDIA forums, May 2024](https://forums.developer.nvidia.com/t/what-does-desc-mean-in-sass/258352)).

NVIDIA has not published what the descriptor holds. Huerta et al. describe it as a uniform register used "to encode the semantics of the memory instruction" ([Huerta et al. 2025](https://arxiv.org/pdf/2503.20481)). The practical lesson is only that every global access in modern SASS depends on a uniform register being set up first, which is why nearly every kernel prologue starts with a constant load into `UR4`.

### Constants: ULDC, LDCU and the sm_90 LDC Change

Constants reach instructions three ways, with very different costs. Wang et al. measured them on an H20 (Hopper) ([Wang et al., Nov 2026](https://arxiv.org/pdf/2611.13860)):

| Path | SASS form | Cache | Hit latency (H20) |
|---|---|---|---|
| Constant operand inside an instruction | `MOV R2, c[0x0][...]` | L0 constant (immediate path) | ~2 cycles |
| Uniform constant load | `ULDC UR4, c[0x0][...]` | L0 constant (data path) | ~15 cycles |
| Constant load into a vector register | `LDC R1, c[0x0][0x37c]` | L1 constant | ~25 cycles |
| Miss to the GPC-level constant cache | any of the above | GCC, 128 KiB per GPC | ~57 cycles |

Wang et al. conclude the folded-operand and `ULDC` paths share one physical L0 (2 KiB, 4-way) while `LDC` uses a separate L1 constant cache of the same geometry. Huerta et al. describe the same split as an L0 "fixed latency" constant cache checked at issue time and an L0 "variable latency" cache used by `LDC`, and note that a fixed-latency miss not served within four cycles makes the scheduler switch warps ([Huerta et al. 2025](https://arxiv.org/pdf/2503.20481)).

**The sm_90 change.** A forum test of one kernel found that sm_52 SASS used a constant operand directly in an `FFMA`, while sm_90 SASS first ran `LDC` into a register. njuffa then checked more widely and reported "load-execute instructions with constant-bank references being generated up to and including `sm_89`", and none for sm_90 and later ([NVIDIA forums, Jul 2025](https://forums.developer.nvidia.com/t/does-every-access-to-constant-memory-require-an-ldc/339212)). NVIDIA has not explained it. The explanations offered in that thread:

- **Simpler scheduling.** A pure load-store design removes the special case of an arithmetic instruction that may miss in a cache at issue (njuffa, unverified).
- **Prefetch.** A separate `LDC`/`ULDC` can issue early and run while the warp does other work, whereas an `ADD` with a constant operand waits for all its operands (Curefab).

The timing data above fits both: a folded operand is fastest when it hits (~2 cycles) but stalls issue when it misses, while a uniform load into `UR` costs ~15 cycles once and then feeds any number of instructions from the uniform register file. That reading is an inference from the measurements, not something NVIDIA has stated.

**Blackwell renames the uniform load.** The Blackwell and Rubin instruction table drops `ULDC` and lists `LDCU` and `CS2UR`, both described as "Load a Value from Constant Memory into a Uniform Register" ([CUDA Binary Utilities 13.4.3](https://docs.nvidia.com/cuda/archive/13.4.3/pdf/CUDA_Binary_Utilities.pdf)). Tooling that pattern-matches SASS has had to learn the new spelling, for example `LDCU UR4, c[0x3][UR0]` ([reprospect](https://uliegecsm.github.io/reprospect/api/reprospect.test.sass.instruction.load.html)). The cuobjdump example in the same NVIDIA document starts with `LDC R1, c[0x0][0x37c]` and then uses `desc[UR4]` in its loads ([CUDA Binary Utilities 13.4.3](https://docs.nvidia.com/cuda/archive/13.4.3/cuda-binary-utilities/index.html)).

### Worked Example: Registers Saved and Occupancy

Holding a 32-bit value per thread costs

$$
B_R = 32 \text{ lanes} \times 4\ \text{B} = 128\ \text{B per warp}, \qquad B_{UR} = 4\ \text{B per warp}
$$

In plain words: a uniform register is 32 times cheaper in storage, and every update to it is one lane of work instead of 32.

The occupancy effect comes from the regular file. On an H100 SM (65,536 registers, at most 64 warps), with registers allocated per warp in units of 256 ([[Register Pressure and Spilling]]):

$$
\text{warps per SM} = \min\left(64,\ \left\lfloor \frac{65{,}536}{\lceil r/8 \rceil \cdot 8 \cdot 32} \right\rfloor\right)
$$

where $r$ is regular registers per thread (block granularity aside).

| Case | Regular registers $r$ | Per warp | Warps per SM | Occupancy |
|---|---|---|---|---|
| 8 uniform values kept per thread | 72 | 2,304 | 28 | 43.75% |
| Same 8 values promoted to `UR` | 64 | 2,048 | 32 | 50% |

With 128-thread blocks the result is the same: 9,216 registers per block fits 7 blocks (28 warps), 8,192 fits 8 blocks (32 warps).

Two cautions. First, this assumes uniform registers do not come out of the 64K regular file; NVIDIA's slide draws the uniform file as a separate structure, but no NVIDIA document states how `UR` use enters the occupancy calculation, and Jia et al. say the reported register count includes both kinds ([Jia et al. 2019](https://arxiv.org/pdf/1903.07486)). Second, ptxas already does this promotion by default, so the realistic gain is from code that *prevents* it, for example a value that is uniform in practice but derived from `threadIdx` in a way the compiler cannot see through.

### Asynchronous Hardware Is Driven From Uniform Registers

From Hopper on, the uniform datapath is how a warp talks to the SM's asynchronous engines. The commands are naturally per-warp or per-CTA (one TMA copy, one MMA for a whole tile), so their operands are uniform:

| Engine | SASS (U-side) | PTX / CUDA | Note |
|---|---|---|---|
| [[TMA and Asynchronous Copies\|TMA]] tensor copies | `UTMALDG`, `UTMASTG`, `UTMAREDG`, `UTMAPF` | `cp.async.bulk.tensor` | Hopper+ |
| Bulk copies, incl. [[Thread Block Clusters and Distributed Shared Memory\|DSMEM]] | `UBLKCP`, `UBLKRED`, `UBLKPF` | `cp.async.bulk` | Hopper+ |
| Cluster barriers | `UCGABAR_ARV`, `UCGABAR_WAIT` | `barrier.cluster` | Hopper+ |
| Register reallocation for [[Warp Specialization]] | `USETMAXREG` | `setmaxnreg` | Hopper+ |
| Fifth-gen [[Tensor Cores]] | `UTCHMMA`, `UTCIMMA`, `UTCQMMA`, `UTCOMMA`, `UTCCP`, `UTCBAR` | `tcgen05.mma`, `tcgen05.cp`, `tcgen05.commit` | Blackwell sm_100 |
| Tile scheduler work IDs | `UGETNEXTWORKID` | probably cluster launch control (by name only) | Blackwell |

Opcode names and descriptions are from NVIDIA's Hopper and Blackwell tables ([CUDA Binary Utilities 13.4.3](https://docs.nvidia.com/cuda/archive/13.4.3/pdf/CUDA_Binary_Utilities.pdf)); the PTX column matches by function, not by a documented mapping.

This lines up with Blackwell's programming model: "`tcgen05` operations are now issued by a single thread on behalf of the entire CTA", where Hopper's `wgmma` was issued by a whole warpgroup, and CuTe's MMA atoms changed from 128 threads to one ([SemiAnalysis, Mar 2026](https://newsletter.semianalysis.com/p/dissecting-nvidia-blackwell-tensor)). An instruction whose operands are all descriptors and addresses that one thread chooses is exactly a uniform instruction; the 128-thread accumulator ownership that made Hopper MMAs vector instructions is gone, because the accumulators live in tensor memory.

### Uniform Floating Point on Blackwell

Through Hopper the uniform ALU was integer-only (plus `UF2FP` packing on Ampere). Blackwell's table adds a full FP32 set: `UFADD`, `UFFMA`, `UFMUL`, `UFMNMX`, `UFSEL`, `UFSET`/`UFSETP`, `UFRND`, and conversions `UF2F`, `UF2I`, `UI2F`, plus integer `UIMNMX`, `UIABS` and SIMD `UVIADD`/`UVIMNMX` ([CUDA Binary Utilities 13.4.3](https://docs.nvidia.com/cuda/archive/13.4.3/pdf/CUDA_Binary_Utilities.pdf)). The ptxas reverse-engineering notes list the uniform FP ALU as present on all five Blackwell targets they cover, including consumer sm_120 and sm_121, so it is not limited to datacenter parts ([nvopen-tools, Blackwell targets](https://grigoryevko.github.io/nvopen-tools/ptxas/targets/blackwell.html)).

What it is for, by inference from the opcodes: warp-uniform floating-point values that previously had to be computed in vector registers, such as a per-tile scale factor, a softmax running max shared across a row tile, a learning-rate or `alpha`/`beta` epilogue scalar, or a block-scaled format's scale computed once per block ([[Low-Precision Formats - FP8, FP4 and MX]]). NVIDIA has published no guidance on which source patterns trigger it.

### AMD's Scalar Unit for Comparison

AMD's GCN and CDNA GPUs build the same idea in more prominently:

| | NVIDIA uniform datapath | AMD scalar unit (GCN/CDNA) |
|---|---|---|
| Registers | 64 `UR` per warp | SGPRs; a 12.5 KiB SGPR file per CU |
| ALU | `U*` instructions, 1 instr / 2 clk per sub-core (Turing) | One SALU per CU, shared by its four SIMDs |
| Control flow | Branches stay warp instructions; `BRXU`/`JMXU` take a uniform offset | All branches and loops are SALU instructions |
| Memory | Constant loads (`ULDC`/`LDCU`); descriptors | `s_load` through the scalar L1 data cache |
| Who chooses | ptxas, by undisclosed heuristics | The compiler: provably uniform values go to SGPRs |
| Kernel arguments | Constant bank 0 | Must arrive in SGPRs |

Sources: "Scalar instructions are for any operation that is provably uniform across the wavefront", kernel flow "is handled using SALU instructions", and kernel arguments are passed through SGPRs ([AMD ROCm blog, May 2024](https://rocm.blogs.amd.com/software-tools-optimization/amdgcn-isa/README.html)); the 12.5 KiB SGPR file and the scalar L1 cache "used for read-only, uniform accesses such as kernel arguments" ([rocprofiler-compute docs](https://rocm.docs.amd.com/projects/rocprofiler-compute/en/latest/conceptual/cdna/pipeline-descriptions.html)). LLVM's AMDGPU backend relies on the generic `UniformityAnalysis` to choose SGPR vs VGPR, the same analysis ptxas performs internally ([LLVM docs](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.14.1/LLVM/llvm/html/ConvergenceAndUniformity.html); [[ROCm and HIP]]).

## ***Where It Is Now***
---
*As of December 2026 the uniform datapath is no longer a side feature for loop counters. It is where constants land, where every memory descriptor lives, and the issue path for TMA and Blackwell tensor cores.*

- **Documented, not programmable (Dec 2026).** NVIDIA's CUDA 13.4 binary utilities list every uniform opcode for Turing through Blackwell and Rubin ([CUDA Binary Utilities 13.4.3](https://docs.nvidia.com/cuda/archive/13.4.3/pdf/CUDA_Binary_Utilities.pdf)), but neither PTX nor CUDA C++ exposes uniform registers. Only ptxas chooses.
- **Blackwell and Rubin share one table.** The uniform section has 61 entries, 28 of them new since Hopper: FP32 math, `LDCU`/`CS2UR`, `UGETNEXTWORKID`, `UMEMSETS`, `UREDGR`/`USTGR` (uniform global reduction and store with release) and `UVIRTCOUNT` ([CUDA Binary Utilities 13.4.3](https://docs.nvidia.com/cuda/archive/13.4.3/pdf/CUDA_Binary_Utilities.pdf)). Vera Rubin's details are in the backlog's planned [[Vera Rubin Architecture]] note.
- **Simulators are catching up.** A Nov 2026 memory-hierarchy study separates the `ULDC` constant path (L0, ~15 cycles) from `LDC` (L1, ~25 cycles) to make simulation models accurate on H20, H100, A800 and RTX 4090 ([Wang et al., Nov 2026](https://arxiv.org/pdf/2611.13860)); Huerta et al. point out that the usual academic baseline still lacks "the uniform register file" ([Huerta et al. 2025](https://arxiv.org/pdf/2503.20481); [[GPU Architecture Simulators]]).
- **Most knowledge is reverse-engineered.** Register counts, latencies and the promotion heuristics come from microbenchmarks and ptxas disassembly, not NVIDIA documentation ([Jia et al. 2019](https://arxiv.org/pdf/1903.07486); [nvopen-tools](https://grigoryevko.github.io/nvopen-tools/ptxas/passes/uniform-regs.html)). Users still ask how to trigger it, and the answer in 2023 and 2025 was the same: you can't directly ([NVIDIA forums](https://forums.developer.nvidia.com/t/how-to-apply-uniform-datapath-instruction/261562)).

## ***Trade-offs & Open Problems***
---
*The uniform datapath is free performance when the compiler can prove uniformity, and invisible when it cannot. The open questions are mostly about control and visibility.*

| Benefit | Cost or limit |
|---|---|
| One copy and one computation per warp for shared values | Only 63 usable uniform registers; ptxas stops promoting when they run out |
| Frees regular registers for accumulators | Whether `UR` use affects occupancy is undocumented |
| Keeps integer bookkeeping off the vector pipes | Uniform datapath issue is half rate (1 instr / 2 clk per sub-core on Turing) and uses a scheduler slot |
| Natural issue path for TMA and `tcgen05` | Proof is conservative: values uniform only at run time stay per-thread |
| `ULDC`/`LDCU` amortize constant reads | Extra load before use since sm_90; the folded-operand path is gone |

Open problems:

- **No programmer control.** There is no `__uniform__` qualifier or PTX uniform register class, so a kernel writer cannot pin a value to `UR` or see a warning when promotion fails. The only check is reading SASS.
- **Undocumented semantics.** What the `desc[URx]` memory descriptor encodes, and why sm_90 dropped constant operands, are both unexplained by NVIDIA ([NVIDIA forums](https://forums.developer.nvidia.com/t/what-does-desc-mean-in-sass/258352); [NVIDIA forums](https://forums.developer.nvidia.com/t/does-every-access-to-constant-memory-require-an-ldc/339212)).
- **Profiler visibility.** Nsight Compute reports registers per thread but publishes no separate uniform-register count or uniform-pipe utilization metric that this note could find ([[Profiling with Nsight Compute and Nsight Systems]]).
- **Compiler front ends.** Triton, CuTe DSL, Mojo and other PTX emitters all depend on ptxas to find uniformity; frameworks work around it with explicit broadcasts like `__shfl_sync` from lane 0 or `elect`-style single-thread issue ([[Triton]], [[CUTLASS and CuTe]]).
- **Uniform FP is new.** How often ptxas uses Blackwell's uniform FP32 ops in real kernels has not been measured publicly.

## ***Resources***
---
*Primary instruction tables first, then the microbenchmark papers that found most of the details, then the forum threads that track the compiler's behavior.*

**NVIDIA**
- [CUDA Binary Utilities 13.4.3 (HTML)](https://docs.nvidia.com/cuda/archive/13.4.3/cuda-binary-utilities/index.html) and [PDF](https://docs.nvidia.com/cuda/archive/13.4.3/pdf/CUDA_Binary_Utilities.pdf): SASS instruction tables per architecture, including the Uniform Datapath sections.
- [John Burgess, "RTX ON – The NVIDIA Turing GPU", Hot Chips 31 (2019)](https://www.old.hotchips.org/hc31/HC31_2.12_NVIDIA_final.pdf): the sub-core slide with the uniform datapath.
- [US10866806B2, Uniform register file for improved resource utilization (granted 2020)](https://patents.google.com/patent/US10866806).
- [GTC 2019 S9839, Discovering the Turing T4 Architecture with Microbenchmarks](https://developer.download.nvidia.com/video/gputechconf/gtc/2019/presentation/s9839-discovering-the-turing-t4-gpu-architecture-with-microbenchmarks.pdf).

**Papers**
- [Jia, Maggioni, Smith, Scarpazza, Dissecting the NVidia Turing T4 GPU via Microbenchmarking (2019)](https://arxiv.org/pdf/1903.07486).
- [Huerta, Abaie Shoushtary, Cruz, González, Analyzing Modern NVIDIA GPU Cores (2025)](https://arxiv.org/pdf/2503.20481).
- [Wang et al., Uncovering the Memory Hierarchy of Modern NVIDIA GPUs for Accurate Simulation (Nov 2026)](https://arxiv.org/pdf/2611.13860).
- [Lee, Krashinsky, Grover, Keckler, Asanović, Convergence and Scalarization for Data-Parallel Architectures (CGO 2013)](https://people.eecs.berkeley.edu/%7Ekrste/papers/scalarization-cgo2013.pdf).

**Compiler internals and tools**
- [nvopen-tools: ptxas uniform register passes](https://grigoryevko.github.io/nvopen-tools/ptxas/passes/uniform-regs.html) and [Blackwell targets](https://grigoryevko.github.io/nvopen-tools/ptxas/targets/blackwell.html) (unofficial reverse engineering of ptxas 13.0).
- [LLVM, Convergence and Uniformity](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.14.1/LLVM/llvm/html/ConvergenceAndUniformity.html).
- [reprospect SASS load matchers](https://uliegecsm.github.io/reprospect/api/reprospect.test.sass.instruction.load.html).
- [SemiAnalysis, Dissecting Nvidia Blackwell (Mar 2026)](https://newsletter.semianalysis.com/p/dissecting-nvidia-blackwell-tensor).

**AMD comparison**
- [AMD ROCm blog, Reading AMD GPU ISA (2024)](https://rocm.blogs.amd.com/software-tools-optimization/amdgcn-isa/README.html); [rocprofiler-compute pipeline descriptions](https://rocm.docs.amd.com/projects/rocprofiler-compute/en/latest/conceptual/cdna/pipeline-descriptions.html).

**NVIDIA forum threads**
- [What's Uniform Register in Turing? (2018–2019)](https://forums.developer.nvidia.com/t/whats-uniform-register-in-turing/65406); [Why compiler prefers registers over constant memory (2022)](https://forums.developer.nvidia.com/t/why-compiler-prefer-to-use-registers-to-cache-hot-data-rather-than-constant-memory/232471); [How to apply uniform datapath instruction (2023)](https://forums.developer.nvidia.com/t/how-to-apply-uniform-datapath-instruction/261562); [What does desc mean in SASS (2023–2024)](https://forums.developer.nvidia.com/t/what-does-desc-mean-in-sass/258352); [Does every access to constant memory require an LDC? (2025)](https://forums.developer.nvidia.com/t/does-every-access-to-constant-memory-require-an-ldc/339212); [sm_86 SASS listing with ULDC (2023)](https://forums.developer.nvidia.com/t/ptx-miscompiled-to-sass-in-a-specific-case-shared-memory-buffer-index/245964).
- [Modular `warp_id` with broadcast](https://max.modular.com/api/mojo/max/gpu/primitives/id/warp_id/).

## ***Related Notes***
---
*Where uniform values come from, what they save, and the hardware that is driven from them.*

- [[PTX and SASS]] — Where `UR` registers and `U` opcodes first show up.
- [[Constant Memory and the Constant Caches]] — The constant caches that `ULDC`, `LDCU` and `LDC` read.
- [[Read-Only Data Cache and Load Cache Hints]] — The other read-only path, for per-thread data.
- [[Warp Divergence and Warp-Level Primitives]] — Uniform vs divergent values and branches.
- [[Register Pressure and Spilling]] — Why freeing regular registers matters.
- [[Occupancy and Latency Hiding]] — How registers per thread set warps per SM.
- [[GPU Architecture Basics]] — SMs, sub-cores and warp schedulers.
- [[TMA and Asynchronous Copies]] — `UTMALDG` and bulk copies issued from the uniform side.
- [[Tensor Cores]] — `tcgen05` MMAs as `UTC*` uniform instructions.
- [[Blackwell Architecture]] — Uniform FP32 and `LDCU`.
- [[Warp Specialization]] — `setmaxnreg` as `USETMAXREG`.
- [[Thread Block Clusters and Distributed Shared Memory]] — Cluster barriers and DSMEM copies.
- [[Persistent Kernels and Stream-K]] — `UGETNEXTWORKID` for tile schedulers.
- [[Low-Precision Formats - FP8, FP4 and MX]] — Per-block scales that uniform FP can compute.
- [[CUTLASS and CuTe]] — Single-thread MMA atoms on Blackwell.
- [[Triton]] — A front end that relies on ptxas for uniformity.
- [[ROCm and HIP]] — AMD's scalar unit and SGPRs.
- [[GPU Microbenchmarking]] — How the register counts and latencies were found.
- [[GPU Architecture Simulators]] — Modeling the uniform file and constant paths.
- [[Profiling with Nsight Compute and Nsight Systems]] — Checking registers and SASS.
- [[Kernel Launch Internals and Launch Overhead]] — What the driver writes into constant bank 0 (planned).
- [[Vera Rubin Architecture]] — The next table of uniform opcodes (planned).
- [[Register File, Operand Collectors and Compiler Control Bits]] — The regular per-thread register file, its banks and cache.
