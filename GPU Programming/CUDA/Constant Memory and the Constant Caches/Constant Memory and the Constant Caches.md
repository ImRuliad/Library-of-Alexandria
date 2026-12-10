---
tags:
  - gpu-programming
  - cuda
  - constant-memory
  - constant-cache
  - kernel-parameters
  - grid-constant
  - memory-hierarchy
status: complete
sources:
  - https://docs.nvidia.com/cuda/pdf/CUDA_C_Best_Practices_Guide.pdf
  - https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html
  - https://docs.nvidia.com/cuda/archive/13.2.1/cuda-programming-guide/05-appendices/cpp-language-extensions.html
  - https://docs.nvidia.com/cuda/pdf/ptx_isa_8.7.pdf
  - https://developer.nvidia.com/blog/cuda-12-1-supports-large-kernel-parameters
  - https://docs.nvidia.com/nsight-compute/ProfilingGuide/index.html
  - https://arxiv.org/pdf/2611.13860
  - https://arxiv.org/pdf/1804.06826
  - https://bilbo.iut-bm.univ-fcomte.fr/and/gitweb/these_gilles.git/blob/HEAD:/DOCS/gpuarch-ispass2010.pdf
  - https://chipsandcheese.com/p/nvidias-h100-funny-l2-and-tons-of-bandwidth
  - https://leimao.github.io/blog/CUDA-Constant-Memory
  - https://blog.doubleword.ai/what-happens-when-you-run-a-cuda-kernel
  - https://forums.developer.nvidia.com/t/constant-cache-details/305489
  - https://forums.developer.nvidia.com/t/does-every-access-to-constant-memory-require-an-ldc/339212
  - https://forums.developer.nvidia.com/t/accessing-beyond-bank-0-in-constant-memory-from-ptx/266570
  - https://forums.developer.nvidia.com/t/cuda-limit-of-256-byte-for-parameter-passing/131714
  - https://forums.developer.nvidia.com/t/storage-point-of-kernel-parameters/28239
  - https://android.googlesource.com/platform/external/pytorch/+/08184aa85c%5E%21
  - https://rocm.docs.amd.com/projects/HIP/en/docs-6.1.2/reference/kernel_language.html
  - https://rocm.docs.amd.com/en/develop/reference/glossary/device-hardware.html
created: 2026-11-28
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Constant Memory Is|What Constant Memory Is]]
    - [[#The Broadcast Rule|The Broadcast Rule]]
    - [[#The Cache Hierarchy Behind It|The Cache Hierarchy Behind It]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Using __constant__|Using __constant__]]
    - [[#Worked Example - Uniform Filter vs Per-Thread Lookup Table|Worked Example: Uniform Filter vs Per-Thread Lookup Table]]
    - [[#Kernel Parameters Live in Constant Banks|Kernel Parameters Live in Constant Banks]]
    - [[#Large Kernel Parameters and __grid_constant__|Large Kernel Parameters and __grid_constant__]]
    - [[#What It Looks Like in SASS|What It Looks Like in SASS]]
    - [[#Choosing Where Read-Only Data Goes|Choosing Where Read-Only Data Goes]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Constant memory is a 64 KB read-only slice of device memory with its own small caches next to each SM. It is fast when every thread in a warp reads the same address and slow when they read different ones, and it quietly carries every kernel's parameters.*

- **Size.** A device has **64 KB** of `__constant__` memory, and NVIDIA lists an **8 KB constant-cache working set per SM** for every compute capability from 7.x to 12.x ([Programming Guide, Compute Capabilities](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html)).
- **The rule.** "Accesses to different addresses by threads within a warp are serialized", so the cost grows with the number of distinct addresses. When all 32 threads read one address, constant memory "can be as fast as a register access" ([Best Practices Guide 13.5](https://docs.nvidia.com/cuda/pdf/CUDA_C_Best_Practices_Guide.pdf)).
- **The hardware.** Microbenchmarks find a **2 KiB** L1 constant cache per SM (64-byte lines, 4-way) on every generation from Kepler to Hopper, backed by a mid-level cache that on Ampere, Ada and Hopper is a **128 KiB per-GPC "GCC" shared with instructions** ([Jia et al. 2018](https://arxiv.org/pdf/1804.06826); [Wang et al. 2026](https://arxiv.org/pdf/2611.13860)).
- **Latency on H20 (Hopper):** about 2 cycles for an operand folded into an instruction, 15 for a uniform load, 25 for an `LDC` hit in the L1 constant cache and 57 when it misses to the GCC ([Wang et al. 2026](https://arxiv.org/pdf/2611.13860)).
- **Kernel parameters live there too.** Arguments are passed through a constant bank. The limit was 4 KB until **CUDA 12.1 raised it to 32,764 bytes on Volta and newer**, which removed a whole class of "copy the rest into `__constant__`" workarounds ([NVIDIA blog](https://developer.nvidia.com/blog/cuda-12-1-supports-large-kernel-parameters)).
- **`__grid_constant__`** marks a `const` kernel parameter whose address you may take; all threads see the same address, and the compiler does not make a per-thread copy ([C++ Language Extensions](https://docs.nvidia.com/cuda/archive/13.2.1/cuda-programming-guide/05-appendices/cpp-language-extensions.html)). TMA tensor maps are passed this way ([[TMA and Asynchronous Copies]]).
- **Use it for** coefficients, small tables indexed by something warp-uniform, and parameters. **Don't use it for** per-thread or random lookups: on an RTX 3090, random reads from constant memory were about **8x slower** than the same reads from global memory ([Lei Mao, 2023](https://leimao.github.io/blog/CUDA-Constant-Memory)).

## ***The Problem***
---
*Many kernels read the same small set of values over and over: filter taps, physical constants, polynomial coefficients, matrix shapes, pointers. Spending a register per thread on each one, or a global-memory load per warp, wastes the two resources GPUs are shortest of.*

Every thread of a convolution kernel needs all 49 taps of a 7x7 filter. Keeping them in registers would cost 49 registers per thread and hurt occupancy ([[Register Pressure and Spilling]], [[Occupancy and Latency Hiding]]). Loading them from global memory works, but each load competes with the real data stream for L1 and load/store bandwidth ([[GPU Memory Hierarchy]]). Staging them in shared memory costs a copy and a barrier at the start of every block ([[Shared Memory and Bank Conflicts]]).

What these values have in common is that, at any moment, **every thread in a warp wants the same one**. GPUs have long had a separate path built for exactly that case: one fetch, broadcast to 32 lanes, through caches that never compete with the data path. Constant memory is that path. The catch is that it is built only for that case, and the wrong access pattern turns it from the fastest read on the chip into one of the slowest.

## ***Foundations***
---
*Three things to hold: where constant memory physically lives, the warp-level rule that decides its speed, and the small cache hierarchy between it and the SM.*

### What Constant Memory Is

| Property | Value | Source |
|---|---|---|
| Physical location | Device memory (DRAM), reached through dedicated constant caches | [Best Practices Guide](https://docs.nvidia.com/cuda/pdf/CUDA_C_Best_Practices_Guide.pdf), Table 1 ("Off-chip, cached, read-only") |
| User-visible size | 64 KB per device, all compute capabilities | [Compute Capabilities](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html) |
| Cache working set | 8 KB per SM, CC 7.x to 12.x | same |
| Who can write | The host only (`cudaMemcpyToSymbol` and friends); read-only in device code | [C++ Language Extensions](https://docs.nvidia.com/cuda/archive/13.2.1/cuda-programming-guide/05-appendices/cpp-language-extensions.html) |
| Lifetime | The program / CUDA context, one instance per device | same |
| PTX state space | `.const` | [PTX ISA](https://docs.nvidia.com/cuda/pdf/ptx_isa_8.7.pdf), section 5.1.3 |

"Constant" means constant **for the duration of a kernel**, not constant for the program. The host can rewrite it between launches; device code cannot write it at all. That guarantee is what lets the hardware cache it aggressively without any coherence machinery ([[CUDA Memory Model and Atomics]]).

### The Broadcast Rule

The constant cache serves **one address per request**. When a warp executes a constant load, the hardware splits it into as many requests as there are distinct addresses among the 32 lanes and serves them one after another ([Best Practices Guide](https://docs.nvidia.com/cuda/pdf/CUDA_C_Best_Practices_Guide.pdf); confirmed on Volta by [Jia et al. 2018](https://arxiv.org/pdf/1804.06826), which also shows the latency of concurrent warp loads growing with the number of distinct locations).

$$
\text{requests per warp load} = U, \qquad U = \text{number of distinct addresses among the 32 lanes}
$$

In plain English: the cost is set by how many *different* words the warp asks for, not by how many threads ask. Thirty-two threads reading `c[5]` cost one request; thirty-two threads reading `c[0]` to `c[31]` cost thirty-two.

This is the opposite of global memory, which wants consecutive threads to read *consecutive* addresses so they share a few 32-byte sectors ([[Memory Coalescing]]). The pattern that is perfect for one is the worst case for the other.

When indices are random over a table of $n$ entries, the expected number of distinct addresses is

$$
E[U] = n\left(1 - \left(1 - \tfrac{1}{n}\right)^{32}\right)
$$

| Table entries $n$ | Expected requests per warp |
|---|---|
| 4 | 4.0 |
| 16 | 14.0 |
| 64 | 25.3 |
| 256 | 30.1 |
| 1024 | 31.5 |

So a 4-entry table indexed per thread costs at most 4 requests, but a 256-entry lookup table indexed by pixel value costs about 30, nearly full serialization.

### The Cache Hierarchy Behind It

NVIDIA documents almost nothing beyond the 8 KB working-set figure. What is known comes from microbenchmarks.

| Level | GT200 (2008) | Kepler to Volta | Ampere, Ada, Hopper | Notes |
|---|---|---|---|---|
| L1 constant cache | 2 KB per SM, 64 B lines, 4-way | 2 KiB per SM, 64 B lines, 8 sets x 4 ways | 2 KiB, 64 B lines, 8 x 4, Tree-PLRU | Same geometry for 15+ years |
| Mid-level ("L1.5") | 8 KB per TPC, 256 B lines, shared with instructions | 32 KiB (Kepler, Maxwell, P4); at least 64 KiB (P100, V100), 256 B lines | **GCC**: 128 KiB per GPC, 256 B lines, 8-way, shared with instructions | Volta's L1.5 constant cache coincides with its L1 instruction cache |
| Next level | 32 KB global, shared with instructions | L2 (unified data, instructions, constants) | L2 | |
| Sources | [Wong et al. 2010](https://bilbo.iut-bm.univ-fcomte.fr/and/gitweb/these_gilles.git/blob/HEAD:/DOCS/gpuarch-ispass2010.pdf) | [Jia et al. 2018](https://arxiv.org/pdf/1804.06826) | [Wang et al. 2026](https://arxiv.org/pdf/2611.13860) | |

Measured broadcast latencies:

| Where the value is found | Volta V100 (cycles) | Hopper H20 (cycles) |
|---|---|---|
| Folded into the instruction as an operand (L0, "IMC" path) | n/a | ~2 |
| Uniform load (`ULDC`, L0 "DCC" path) | n/a | ~15 |
| L1 constant cache (`LDC`) | ~27 | ~25 |
| L1.5 / GCC | ~89 | ~57 |
| L2 | ~245 | not reported |

Sources: [Jia et al. 2018, Table 3.1](https://arxiv.org/pdf/1804.06826); [Wang et al. 2026](https://arxiv.org/pdf/2611.13860). Wang et al. describe three constant paths on Hopper: two L0 views (IMC and DCC) that share one physical 2 KiB cache, possibly per SM sub-partition, and a separate 2 KiB L1 (IDC) shared by the whole SM. Their L0/L1 geometry is the same on H20, H100, A800 and RTX 4090.

Nsight Compute's unit glossary names the mid-level unit: the **GCC**, an "L1.5 constant cache in the General Processing Cluster" that caches "constant data and instructions" ([Nsight Compute Profiling Guide](https://docs.nvidia.com/nsight-compute/ProfilingGuide/index.html)). So constants and code compete for it, which is why a kernel that blows its instruction cache can also start missing on constants ([[Instruction Cache and Code Size on GPUs]]).

```mermaid
flowchart LR
  A["Warp issues a constant read"] --> B{"Distinct addresses in the warp?"}
  B -->|"one"| C["One request, broadcast to all 32 lanes"]
  B -->|"U of them"| D["U requests, one after another"]
  C --> E["L1 constant cache, 2 KiB per SM, about 25 cycles"]
  D --> E
  E -->|"miss"| F["GPC constant cache (GCC), 128 KiB, shared with instructions, about 57 cycles"]
  F -->|"miss"| G["L2, shared with all data"]
  G -->|"miss"| H["Device memory"]
```

## ***How We Got Here***
---
*Constant memory is one of the oldest parts of CUDA and has barely changed in size since 2006. What changed is what it carries: kernel arguments moved into it with Fermi, and those arguments grew eightfold in 2023.*

```mermaid
timeline
  title Constant memory and kernel parameters
  2006-2008 : Tesla G80 and GT200 ship 64 KB of constant memory : GT200 has 2 KB L1 per SM, 8 KB per TPC and 32 KB global constant caches : CC 1.x passes kernel arguments in shared memory, 256 bytes max
  2010 : Fermi CC 2.x moves kernel arguments into constant memory, 4 KB max
  2012-2016 : Kepler, Maxwell, Pascal keep 2 KiB L1 plus 32 to 64 KiB L1.5 constant caches separate from instruction caches
  2017 : Volta merges the L1.5 constant cache with the L1 instruction cache
  2023 : CUDA 12.1 raises kernel parameters to 32764 bytes on Volta and newer : Chips and Cheese finds flat, L1-like constant latency on H100
  2024 : PyTorch foreach kernels move to 32 KB argument structs
  2026 : Microbenchmarks map Hopper's constant caches and a 128 KiB per-GPC GCC shared with code
```

Milestones and their sources:

- **Tesla.** The 64 KB limit dates back to the Tesla architecture ([Chips and Cheese, 2023](https://chipsandcheese.com/p/nvidias-h100-funny-l2-and-tons-of-bandwidth)). GT200 already had a three-level constant hierarchy, with the second and third levels shared with instructions ([Wong et al. 2010](https://bilbo.iut-bm.univ-fcomte.fr/and/gitweb/these_gilles.git/blob/HEAD:/DOCS/gpuarch-ispass2010.pdf)). On compute capability 1.x, kernel arguments went through shared memory and were capped at 256 bytes ([NVIDIA forums, 2010](https://forums.developer.nvidia.com/t/cuda-limit-of-256-byte-for-parameter-passing/131714)).
- **Fermi onward.** From compute capability 2.x, arguments live in constant memory ([NVIDIA forums, 2013](https://forums.developer.nvidia.com/t/storage-point-of-kernel-parameters/28239)), with a 4,096-byte limit that held until 2023 ([NVIDIA blog](https://developer.nvidia.com/blog/cuda-12-1-supports-large-kernel-parameters)).
- **Kepler to Volta.** The L1 constant cache stayed at 2 KiB, 64 B lines, 4-way. The mid-level grew from 32 KiB to at least 64 KiB, and on Volta it became the same structure as the L1 instruction cache: filling the instruction cache with long FFMA sequences drove the constant L1.5 miss rate from 0% to 100% ([Jia et al. 2018](https://arxiv.org/pdf/1804.06826)).
- **Banks.** Since CC 3.0, compiled code has used at most three constant banks: one 64 KB bank backs `__constant__` data (bank 3 on CC 3.0 with CUDA 9.2), and others hold kernel arguments and compiler-generated immediates (bank 0 for arguments) ([njuffa on the NVIDIA forums, 2023](https://forums.developer.nvidia.com/t/accessing-beyond-bank-0-in-constant-memory-from-ptx/266570)). PTX describes an extra 640 KB in ten 64 KB regions for driver-allocated buffers, but the PTX ISA now marks the banked constant state space deprecated ([PTX ISA 8.7](https://docs.nvidia.com/cuda/pdf/ptx_isa_8.7.pdf), section 5.1.3.1).
- **CUDA 12.1 (2023).** Kernel parameters up to 32,764 bytes on Volta and newer, with an R530+ driver ([NVIDIA blog](https://developer.nvidia.com/blog/cuda-12-1-supports-large-kernel-parameters)).

## ***How It Works***
---
*In code, constant memory is a qualifier and a host-side copy. In hardware, it is a bank of words that instructions can read directly or through a load. The interesting decisions are when it beats the alternatives and how kernel parameters fit in.*

### Using __constant__

```cuda
__constant__ float c_filter[49];                       // 196 bytes in the constant bank

__global__ void conv7x7(const float* in, float* out, int w, int h) {
  int x = blockIdx.x * blockDim.x + threadIdx.x;
  int y = blockIdx.y * blockDim.y + threadIdx.y;
  if (x >= w || y >= h) return;
  float acc = 0.f;
  #pragma unroll
  for (int i = 0; i < 49; ++i) {
    int xx = min(max(x + i % 7 - 3, 0), w - 1);
    int yy = min(max(y + i / 7 - 3, 0), h - 1);
    acc += c_filter[i] * in[yy * w + xx];              // every lane reads the same c_filter[i]
  }
  out[y * w + x] = acc;
}

// host, before launch
cudaMemcpyToSymbol(c_filter, h_filter, sizeof(c_filter));
```

Line by line:

- `__constant__ float c_filter[49];` declares a global array in the constant space. It exists once per device and lasts as long as the CUDA context.
- `x`, `y` are this thread's pixel coordinates; out-of-range threads leave.
- The loop walks the 49 taps. `xx` and `yy` clamp the neighbour coordinates to the image edge.
- `c_filter[i]` is the key line. `i` is the loop counter, identical in every lane, so each warp makes **one** constant request per tap and the value is broadcast. With `#pragma unroll`, `i` is a compile-time constant, so the address is fixed in the instruction.
- `in[yy * w + xx]` is an ordinary global load, coalesced across the warp ([[Memory Coalescing]]). The two loads use different paths and do not compete.
- `cudaMemcpyToSymbol` copies the 196 bytes from host memory into the constant bank. `cudaMemcpyToSymbolAsync` does the same on a stream ([[Streams, Events and Async Execution]]).

### Worked Example: Uniform Filter vs Per-Thread Lookup Table

Two kernels, same table size, opposite results.

**Case 1, filter taps.** 49 floats = 196 bytes, which fits in 4 lines of the 2 KiB L1 constant cache. Each tap is one request per warp. After the first warp warms the cache, every request is a hit. With compile-time indices, code for sm_89 and earlier can fold the value straight into the FMA as an operand; on sm_90 and later the compiler loads it first ([[#What It Looks Like in SASS|below]]), at about 25 cycles for an L1 constant hit on Hopper.

**Case 2, a 256-entry tone curve** (`float lut[256]`, 1 KiB) indexed by each pixel's 8-bit value. Pixel values differ across a warp, so by the table above a warp makes about **30 serialized requests** per lookup where Case 1 made one. The table still fits in the L1 constant cache, so each request hits, but the warp waits for all 30 in sequence.

Lei Mao measured this effect on an RTX 3090 with a full 64 KB constant array and the same reads from global memory ([blog, Dec 2023](https://leimao.github.io/blog/CUDA-Constant-Memory)), 12.8M adds, 1,024 threads per block:

| Access pattern | Constant (ms) | Global (ms) | Constant / global |
|---|---|---|---|
| One address per block | 0.152 | 0.171 | 0.89 |
| One address per warp | 0.164 | 0.190 | 0.87 |
| One address per thread | 0.282 | 0.165 | 1.71 |
| Pseudo-random | 1.293 | 0.160 | 8.10 |

```mermaid
xychart-beta
  title "Constant time / global time, RTX 3090 (lower is better for constant)"
  x-axis ["per block", "per warp", "per thread", "random"]
  y-axis "ratio" 0 --> 9
  bar [0.89, 0.87, 1.71, 8.10]
```

The reading: about 10% faster than global memory when the warp agrees on an address, 1.7x slower when each thread reads its own word, 8x slower for random reads. For Case 2, put the table in shared memory ([[Shared Memory and Bank Conflicts]]) or read it through the read-only data path with `__ldg` / `const __restrict__` ([[Read-Only Data Cache and Load Cache Hints]]).

### Kernel Parameters Live in Constant Banks

When you launch `kernel<<<grid, block>>>(a, b, c, n)`, the arguments do not travel in registers. The driver writes them into **constant bank 0**, alongside launch geometry such as `blockDim`, and records the bank's address in the launch descriptor (the QMD) it hands to the GPU ([Doubleword, Jun 2026](https://blog.doubleword.ai/what-happens-when-you-run-a-cuda-kernel)). In that post's `sm_89` (RTX 4090) disassembly, `blockDim.x` sits at `c[0x0][0x0]` and the four arguments at `c[0x0][0x160]` through `c[0x0][0x178]`. The exact offsets are an ABI detail that changes between architectures. The rest of what the driver writes per launch, and what parameter size does to launch latency, is in [[Kernel Launch Internals and Launch Overhead]].

Two consequences:

- **Every kernel already uses constant memory.** Parameters are naturally warp-uniform, which is exactly the access the constant cache is built for.
- **Parameters are read-only.** If a kernel writes to a parameter, the compiler copies it to per-thread local memory first, which can cost more than the parameter saved ([NVIDIA blog](https://developer.nvidia.com/blog/cuda-12-1-supports-large-kernel-parameters); see [[Register Pressure and Spilling]] for what local memory costs).

### Large Kernel Parameters and __grid_constant__

Before CUDA 12.1, anything past 4,096 bytes of arguments had to be copied into a `__constant__` array with `cudaMemcpyToSymbol` before each launch. That extra copy is a separate operation, so latency-bound kernels paid for it every time ([NVIDIA blog](https://developer.nvidia.com/blog/cuda-12-1-supports-large-kernel-parameters)).

```cuda
struct Params { float coeffs[8000]; int n; };          // 32,004 bytes: legal on Volta+ with CUDA 12.1+

__global__ void scale(const __grid_constant__ Params p, float* x) {
  int i = blockIdx.x * blockDim.x + threadIdx.x;
  if (i < p.n) x[i] *= p.coeffs[blockIdx.x % 8000];   // index is the same for the whole block
  const float* base = &p.coeffs[0];                    // allowed: same address in every thread
}
```

Line by line:

- `Params` holds 8,000 floats plus a count, just under the 32,764-byte cap. On pre-Volta GPUs or with a pre-R530 driver, the launch fails with `CUDA_ERROR_NOT_SUPPORTED`.
- `const __grid_constant__ Params p` tells the compiler that `p` is never modified, so it can leave it in the constant bank instead of making "a per-thread copy", and that taking its address is allowed: "All threads in the kernel see the same address" ([C++ Language Extensions](https://docs.nvidia.com/cuda/archive/13.2.1/cuda-programming-guide/05-appendices/cpp-language-extensions.html)). Writing to it is undefined behaviour.
- `p.coeffs[blockIdx.x % 8000]` uses a block-uniform index, so the read is a broadcast. A per-thread index here would hit the same serialization as any constant read, since the data sits in a constant bank.
- `&p.coeffs[0]` shows why the qualifier exists: libraries pass descriptors whose address the hardware or a callee needs, such as TMA tensor maps ([[TMA and Asynchronous Copies]]).

The measured win, from NVIDIA's H100 test accumulating 8,000 integers over 1,000 iterations: about **28% lower application runtime** and **9% lower kernel time** than the 4 KB-plus-`cudaMemcpyToSymbol` version. One caveat for libraries: if any object file uses the larger limit, all device objects must be recompiled with CUDA 12.1 or the linker errors ([NVIDIA blog](https://developer.nvidia.com/blog/cuda-12-1-supports-large-kernel-parameters)).

PyTorch's `multi_tensor_apply` (the engine behind `torch._foreach_*` and fused optimizers) packs tensor pointers and chunk metadata into the argument struct. Moving from 4 KB to 32 KB raised the tensors per launch at depth 1 from 110 to 770 and blocks per launch from 320 to 2,240. On H100, `torch._foreach_copy_` went from 0.891 ms to 0.683 ms of device time (1,458 to 1,902 GB/s). PyTorch only uses the large variant with CUDA 12.1+, compute capability 7.0+, outside CUDA graph capture, and not on ROCm or Windows ([PyTorch commit, Aug 2024](https://android.googlesource.com/platform/external/pytorch/+/08184aa85c%5E%21); [[CUDA Graphs]]).

### What It Looks Like in SASS

Constant operands appear as `c[bank][offset]` ([[PTX and SASS]]). There are three ways an instruction reaches them:

| Form | Example | When | Path (Wang et al. 2026, H20) |
|---|---|---|---|
| Operand folded into an ALU instruction | `FFMA R2, R2, c[0x3][0x1010], R3` | Address known at compile time | L0, about 2 cycles |
| Uniform load into a [[Uniform Registers and the Uniform Datapath\|uniform register]] | `ULDC UR4, c[0x0][...]` (`LDCU` on Blackwell) | Warp-uniform value reused by many instructions | L0, about 15 cycles |
| Explicit load into a regular register | `LDC R16, c[0x0][0x210]` | Dynamic index, or the compiler's choice | L1 constant cache, about 25 cycles |

A 2025 forum thread found that compiler-generated SASS uses constant-bank operands inside arithmetic instructions "up to and including sm_89", but loads them with `LDC` first on sm_90 and later ([njuffa, NVIDIA forums, Jul 2025](https://forums.developer.nvidia.com/t/does-every-access-to-constant-memory-require-an-ldc/339212)). The replies treat it as a compiler or design choice, not a documented change; one suggests the separate load works as a prefetch that can issue without stalling. Either way, counting `LDC` instructions in `cuobjdump -sass` output is a quick way to see how much constant traffic a kernel has.

### Choosing Where Read-Only Data Goes

| Option | Best for | Cost or limit |
|---|---|---|
| Compile-time constant (template parameter, `constexpr`) | Values known when compiling | No memory traffic; one kernel variant per value ([[Instruction Cache and Code Size on GPUs]]) |
| Kernel parameter | Per-launch scalars, pointers, small structs, descriptors | 32,764 bytes on Volta+ (4 KB before CUDA 12.1); uniform reads only |
| `__constant__` | Coefficients and tables read uniformly, shared by many launches | 64 KB per device; host-written; serializes on divergent reads |
| Read-only data cache (`__ldg`, `const __restrict__`) | Large read-only arrays with per-thread indices | Goes through L1 with data; wants coalesced access ([[Memory Coalescing]], [[Read-Only Data Cache and Load Cache Hints]]) |
| Shared memory | Per-thread or random lookups into a small table | Copy-in per block; bank conflicts ([[Shared Memory and Bank Conflicts]]) |
| Registers | A handful of values every thread uses constantly | Register pressure ([[Register Pressure and Spilling]]) |

On AMD GPUs, HIP keeps the `__constant__` qualifier and `hipMemcpyToSymbol` ([HIP kernel language](https://rocm.docs.amd.com/projects/HIP/en/docs-6.1.2/reference/kernel_language.html)), but AMD's hardware glossary describes no separate constant-cache hierarchy. Its closest equivalent is the scalar unit, which works on one value per wavefront and reads through a scalar data cache, which is per CU on Instinct GPUs and per WGP on Radeon ([ROCm hardware glossary](https://rocm.docs.amd.com/en/develop/reference/glossary/device-hardware.html); [[ROCm and HIP]]).

## ***Where It Is Now***
---
*As of November 2026 the programming model is unchanged: 64 KB, host-written, broadcast-or-serialize. The activity is in kernel parameters, which libraries now use to pass large descriptors, and in reverse-engineering a cache NVIDIA still does not document.*

- **The documented numbers have not moved.** The CUDA 13.4.2 Programming Guide (Sep 2026) lists 64 KB of constant memory and an 8 KB per-SM working set for CC 7.x through 12.x, and the 13.5 Best Practices Guide (Nov 2026) repeats the serialization rule ([Compute Capabilities](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html); [Best Practices Guide](https://docs.nvidia.com/cuda/pdf/CUDA_C_Best_Practices_Guide.pdf)).
- **Kernel parameters do more of the work.** The 32,764-byte limit lets libraries pass whole metadata structs and descriptors instead of staging them in global or constant memory: PyTorch's foreach kernels since 2024, and Hopper/Blackwell kernels that pass TMA tensor maps as `const __grid_constant__` parameters ([[TMA and Asynchronous Copies]]).
- **Hopper still has constant caches, probably.** In 2023 Chips and Cheese found H100's constant latency flat across the full 64 KB and "nearly identical to L1 cache latency", and suggested H100 "might be using the L1 data cache to hold constant data", without confirming it ([Chips and Cheese, Jul 2023](https://chipsandcheese.com/p/nvidias-h100-funny-l2-and-tons-of-bandwidth)). The November 2026 GemAtlas study used SASS-level probes on H20 and found dedicated 2 KiB L0 and L1 constant caches and a 128 KiB per-GPC GCC, with the same organization on H100, A800 and RTX 4090 ([Wang et al. 2026](https://arxiv.org/pdf/2611.13860)). The two results are not yet reconciled.
- **Blackwell is unmapped.** The University of Delaware's Blackwell microbenchmark study (Mar 2026 revision) covers tensor memory, tensor cores, FP4/FP6, the decompression engine and memory bandwidth, but reports no constant-cache sizes or latencies ([Jarmusch and Chandrasekaran, 2026](https://arxiv.org/html/2512.02189v3)). No other public measurement was found for this note.
- **Code and constants still share the GCC.** Megakernels with hundreds of KB of SASS put pressure on the same 128 KiB cache that backs constant misses ([[Megakernels]], [[Instruction Cache and Code Size on GPUs]]).

## ***Trade-offs & Open Problems***
---
*Constant memory trades flexibility for a cheap broadcast path. The open problems are mostly about not knowing exactly what the hardware does.*

| Choice | Gains | Costs |
|---|---|---|
| `__constant__` instead of global | Separate cache, no L1 data pollution, broadcast to 32 lanes, can be an instruction operand | 64 KB cap; serialized when lanes disagree; extra host copy if values change per launch |
| Large kernel parameters instead of `__constant__` | No separate copy per launch; per-launch values for free | Volta+, CUDA 12.1+, R530+ driver; all device objects must be rebuilt; larger launch payload |
| `__grid_constant__` | Address-taking without a per-thread copy | Must be `const`; writing is undefined behaviour |
| Compile-time constants instead | Zero memory traffic | More kernel variants, more code, more instruction-cache pressure |

Open problems:

- **Undocumented hardware.** NVIDIA's one official figure (8 KB working set per SM) does not match any measured level: 2 KiB L1 and 128 KiB GCC. Sizes, sharing and replacement policy come from microbenchmarks; the GCC's replacement policy is still unidentified ([Wang et al. 2026](https://arxiv.org/pdf/2611.13860)).
- **Conflicting Hopper results** (above), and nothing yet on Blackwell.
- **No profiler view of constant traffic.** Nsight Compute names the GCC but exposes few constant-specific metrics, so a constant-bound kernel shows up indirectly as stalls ([forum thread, 2024 to 2026](https://forums.developer.nvidia.com/t/constant-cache-details/305489); [[Profiling with Nsight Compute and Nsight Systems]]).
- **The 64 KB ceiling** has held since Tesla while everything else on the GPU grew by orders of magnitude. Large read-only data now goes through the read-only data path or kernel parameters instead.
- **Silent serialization.** Nothing at compile time warns that a constant read is indexed per thread; the only symptom is a slow kernel. The usual guard is to keep constant indices dependent only on loop counters, `blockIdx` or other warp-uniform values.

## ***Resources***
---
*Start with the Best Practices Guide section for the rule and NVIDIA's CUDA 12.1 post for kernel parameters. Use Jia et al. and Wang et al. for the hardware, and Lei Mao's post for a quick benchmark you can rerun.*

**Primary docs**
- [CUDA C++ Best Practices Guide, release 13.5](https://docs.nvidia.com/cuda/pdf/CUDA_C_Best_Practices_Guide.pdf): NVIDIA, Nov 2026. Section 10.2.6 Constant Memory.
- [CUDA Programming Guide: Compute Capabilities](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html): NVIDIA, CUDA 13.4.2. 64 KB and 8 KB per SM.
- [CUDA Programming Guide: C++ Language Extensions](https://docs.nvidia.com/cuda/archive/13.2.1/cuda-programming-guide/05-appendices/cpp-language-extensions.html): NVIDIA. `__constant__`, `__grid_constant__`, symbol APIs.
- [PTX ISA 8.7](https://docs.nvidia.com/cuda/pdf/ptx_isa_8.7.pdf): NVIDIA. Constant state space and the deprecated banked form.
- [CUDA 12.1 Supports Large Kernel Parameters](https://developer.nvidia.com/blog/cuda-12-1-supports-large-kernel-parameters): NVIDIA developer blog, 2023.
- [Nsight Compute Profiling Guide](https://docs.nvidia.com/nsight-compute/ProfilingGuide/index.html): NVIDIA. The GCC unit.
- [HIP C++ language extensions](https://rocm.docs.amd.com/projects/HIP/en/docs-6.1.2/reference/kernel_language.html) and [ROCm hardware glossary](https://rocm.docs.amd.com/en/develop/reference/glossary/device-hardware.html): AMD.

**Practitioner**
- [CUDA Constant Memory](https://leimao.github.io/blog/CUDA-Constant-Memory): Lei Mao, Dec 2023. Benchmark of four access patterns on RTX 3090.
- [NVIDIA's H100: Funny L2, and Tons of Bandwidth](https://chipsandcheese.com/p/nvidias-h100-funny-l2-and-tons-of-bandwidth): Chester Lam, Chips and Cheese, Jul 2023. "No more constant cache?"
- [What happens when you run a CUDA kernel](https://blog.doubleword.ai/what-happens-when-you-run-a-cuda-kernel): Doubleword, Jun 2026. Constant bank 0 and the QMD.
- [Add support for 32KB multi_tensor_apply kernel arguments](https://android.googlesource.com/platform/external/pytorch/+/08184aa85c%5E%21): Yifu Wang, PyTorch, Aug 2024.
- NVIDIA forums: [Constant cache details](https://forums.developer.nvidia.com/t/constant-cache-details/305489) (2024 to 2026), [Does every access to constant memory require an LDC?](https://forums.developer.nvidia.com/t/does-every-access-to-constant-memory-require-an-ldc/339212) (2025), [Accessing beyond bank 0 in __constant__ memory from PTX?](https://forums.developer.nvidia.com/t/accessing-beyond-bank-0-in-constant-memory-from-ptx/266570) (2023), [CUDA limit of 256 byte for parameter passing](https://forums.developer.nvidia.com/t/cuda-limit-of-256-byte-for-parameter-passing/131714) (2010), [Storage point of kernel parameters](https://forums.developer.nvidia.com/t/storage-point-of-kernel-parameters/28239) (2013).

**Research**
- [Demystifying GPU Microarchitecture through Microbenchmarking](https://bilbo.iut-bm.univ-fcomte.fr/and/gitweb/these_gilles.git/blob/HEAD:/DOCS/gpuarch-ispass2010.pdf): Wong, Papadopoulou, Sadooghi-Alvandi, Moshovos (Toronto), ISPASS 2010. GT200 constant caches.
- [Dissecting the NVIDIA Volta GPU Architecture via Microbenchmarking](https://arxiv.org/pdf/1804.06826): Jia, Maggioni, Staiger, Scarpazza (Citadel), 2018. Table 3.1, Kepler to Volta constant caches.
- [Uncovering the Memory Hierarchy of Modern NVIDIA GPUs for Accurate Simulation](https://arxiv.org/pdf/2611.13860): Wang, Zhou, Liu, Wang, Chen (HKUST Guangzhou, Tsinghua), Nov 2026. GemAtlas; constant paths, GCC geometry.
- [Microbenchmarking NVIDIA's Blackwell Architecture](https://arxiv.org/html/2512.02189v3): Jarmusch, Chandrasekaran (Delaware), 2026.

## ***Related Notes***
---
*The notes this one builds on or feeds into, each with what it adds.*

- [[GPU Memory Hierarchy]] — Where the constant caches sit beside registers, shared memory, L1 and L2.
- [[Instruction Cache and Code Size on GPUs]] — The GCC holds both code and constants; big kernels evict both.
- [[PTX and SASS]] — `.const`, `c[bank][offset]` operands and `LDC`.
- [[CUDA Programming Model]] — Memory spaces at a glance, constant memory among them.
- [[Memory Coalescing]] — The opposite access rule for global memory.
- [[Shared Memory and Bank Conflicts]] — The better home for per-thread lookup tables.
- [[Warp Divergence and Warp-Level Primitives]] — Warp-uniform values and why they matter.
- [[TMA and Asynchronous Copies]] — Tensor maps passed as `__grid_constant__` parameters.
- [[Register Pressure and Spilling]] — Where written parameters end up: local memory.
- [[Occupancy and Latency Hiding]] — Why keeping coefficients out of registers helps.
- [[CUDA Graphs]] — Why PyTorch keeps 4 KB argument structs under graph capture.
- [[Megakernels]] — Code size pressure on the shared GCC.
- [[Profiling with Nsight Compute and Nsight Systems]] — The GCC unit and stall reasons.
- [[ROCm and HIP]] — `__constant__` on AMD and the scalar data cache.
- [[CUDA Memory Model and Atomics]] — Why read-only-per-kernel data needs no coherence.
- [[Read-Only Data Cache and Load Cache Hints]] — The other read-only path, for per-thread indices, and cache hints.
- [[Uniform Registers and the Uniform Datapath]] — Where `ULDC` and Blackwell's `LDCU` put warp-uniform constants.
- [[Kernel Launch Internals and Launch Overhead]] — How arguments reach constant bank 0 on each launch, and what parameter size costs.
