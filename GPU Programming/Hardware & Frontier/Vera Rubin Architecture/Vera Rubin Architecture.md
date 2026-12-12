---
aliases:
  - Rubin
  - Vera Rubin
  - R200
  - SM107
  - sm_107
  - Vera Rubin NVL72
tags:
  - gpu-programming
  - hardware
  - rubin
  - nvidia
  - tensor-cores
status: complete
sources:
  - https://arxiv.org/html/2601.19026v1
  - https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/
  - https://developer.nvidia.com/blog/inside-the-NVIDIA-rubin-platform-six-new-chips-one-ai-supercomputer
  - https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html
  - https://docs.nvidia.com/cutlass/latest/media/docs/pythonDSL/rubin_support.html
  - https://docs.nvidia.com/cuda/archive/13.4.3/parallel-thread-execution/index.html
  - https://docs.nvidia.com/cuda/archive/13.4.1/cuda-toolkit-release-notes/index.html
  - https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support
  - https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/
  - https://www.nvidia.com/en-us/data-center/hgx/
  - https://servethehome.com/nvidia-updates-rubin-gpu-specs-as-first-production-hardware-arrives
  - https://wccftech.com/nvidia-official-statement-on-vera-rubin-spec-change/
  - https://nvidianews.nvidia.com/news/vera-rubin-full-production-agentic-ai-factory
  - https://newsletter.semianalysis.com/p/vera-rubin-nvl72-vs-gb200-nvl72-inference
  - https://developer.nvidia.com/blog/?p=125323
  - https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-Third-Quarter-Fiscal-2027/
  - https://glennklockwood.com/garden/processors/R200
  - https://www.tomshardware.com/pc-components/gpus/nvidias-kyber-rack-for-rubin-ultra-slips-to-2028
  - https://tomshardware.com/pc-components/gpus/nvidias-vera-rubin-platform-in-depth-inside-nvidias-most-complex-ai-and-hpc-platform-to-date
  - https://www.hpcwire.com/2026/11/16/nvidia-recommits-to-fp64-with-a-new-gpu-the-rubin-hpc/
  - https://www.theregister.com/2026/01/18/nvidia_fp64_emulation/
created: 2026-12-10
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Parts and the Names|The Parts and the Names]]
    - [[#The Numbers That Matter|The Numbers That Matter]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Two Dies, 224 SMs|Two Dies, 224 SMs]]
    - [[#The SM - Bigger Memories, Fewer Warps|The SM: Bigger Memories, Fewer Warps]]
    - [[#Tensor Cores - Twice the K per Clock|Tensor Cores: Twice the K per Clock]]
    - [[#New Formats - UE5M3 Scales and a 3-Bit Lookup Table|New Formats: UE5M3 Scales and a 3-Bit Lookup Table]]
    - [[#Softmax Hardware|Softmax Hardware]]
    - [[#Data Movement - TMA, Ring Buffers and Counted Writes|Data Movement: TMA, Ring Buffers and Counted Writes]]
    - [[#Compiling for Rubin|Compiling for Rubin]]
    - [[#The Rack - Vera Rubin NVL72|The Rack: Vera Rubin NVL72]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Rubin (compute capability 10.7, `sm_107`) is NVIDIA's 2026 data-center GPU after [[Blackwell Architecture|Blackwell]]. It keeps Blackwell's programming model (`tcgen05`, Tensor Memory, two dies acting as one GPU) and makes every part of it bigger, while quietly halving how many warps an SM can hold.*

- **The chip:** two reticle-limited compute dies, 336 billion transistors, 224 SMs and 896 Tensor Cores, with up to 288 GB of HBM4 ([NVIDIA, Jul 2026](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/)).
- **Shipping specs are lower than the launch specs.** NVIDIA's NVL72 page now lists **19.2 TB/s** of HBM4 and **3 TB/s** of NVLink 6 per GPU, down from the 22 TB/s and 3.6 TB/s announced earlier; NVIDIA calls the old figures "preliminary architectural targets" ([NVL72 page](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/), [Wccftech, Oct 2026](https://wccftech.com/nvidia-official-statement-on-vera-rubin-spec-change/)).
- **Math:** 35 PFLOPS dense NVFP4, 50 PFLOPS sparse, 17.5 PFLOPS dense FP8, 4 PFLOPS dense BF16 and 33 TFLOPS FP64 per GPU ([NVL72 page](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/), [HGX page](https://www.nvidia.com/en-us/data-center/hgx/)). The Tensor Core does twice the K-dimension work per clock.
- **The SM for kernel writers:** 288 KB of Tensor Memory (up from 256 KB), up to 328 KB of shared memory (up from 228 KB, with an opt-in), but at most **32 resident warps and 16 blocks** per SM (down from 64 and 32) ([CUTLASS](https://docs.nvidia.com/cutlass/latest/media/docs/pythonDSL/rubin_support.html), [CUDA Programming Guide 13.5](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html)).
- **Software:** `compute_100f` code runs on Rubin unchanged; Rubin-only features need `sm_107f` or `sm_107a` (CUDA 13.4 preview, 13.5 GA, Nov 2026).
- **Where it is now (Dec 2026):** Vera Rubin NVL72 racks have shipped to the large clouds, MLPerf Training v6.1 shows about 1.4x to 2x over GB300 NVL72, and kernels are still being retuned for the new SM.

## ***The Problem***
---
*Blackwell's bottlenecks set Rubin's agenda: memory bandwidth for decode, the softmax units in attention, and the shared-memory traffic needed to feed ever-faster Tensor Cores.*

- **Decode is bandwidth-bound.** Generating a token streams the weights and [[KV Cache]] from HBM with little reuse, so tokens per second track bytes per second (see [[Roofline Model and Arithmetic Intensity]]). Blackwell Ultra stopped at 8 TB/s.
- **The non-matmul units fell behind.** On Blackwell the Tensor Core doubled but the special-function unit's exponential and shared-memory bandwidth did not, so FlashAttention-4 had to compute part of its `exp` on the FMA units (see [[Blackwell Architecture#Inside the SM|Blackwell, Inside the SM]] and [[FlashAttention]]).
- **Agentic and MoE serving.** Long contexts and many small experts mean many small, ragged GEMMs and lots of data shuffling between GPUs ([[Grouped GEMM and Ragged Batches]], [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]]), so launch overhead, descriptor setup and synchronization cost as much as raw FLOPs.
- **Power.** A rack already drew about 120 kW with Blackwell; adding more GPUs means more work per joule, not just more joules ([[GPU Power, Thermals and Power Smoothing]]).

Rubin's answers: HBM4 with a wider interface, faster exponentials, a Tensor Core that reuses its B operand and reads more K per clock, and TMA and NVLink features aimed at MoE.

## ***Foundations***
---
*"Vera Rubin" is a platform: Vera is the CPU, Rubin is the GPU, and NVL72 is the rack. The numbers NVIDIA quotes changed between announcement and shipping, so always check which set a source uses.*

### The Parts and the Names

| Name | What it is | Key facts |
|---|---|---|
| **Rubin GPU** (R200) | Two-die data-center GPU, CC **10.7** | 224 SMs, 288 GB HBM4, NVLink 6 |
| **Vera CPU** | NVIDIA Arm CPU, successor to Grace | 88 custom Olympus cores, 176 threads, up to 1.5 TB LPDDR5X at up to 1.2 TB/s, NVLink-C2C at 1.8 TB/s ([NVIDIA, Jan 2026](https://developer.nvidia.com/blog/inside-the-NVIDIA-rubin-platform-six-new-chips-one-ai-supercomputer)) |
| **Vera Rubin superchip** | One Vera + two Rubin GPUs | 576 GB HBM4, up to 1.5 TB LPDDR5X ([NVL72 page](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/)) |
| **Vera Rubin NVL72** | Rack of 36 superchips, 72 GPUs | 20.7 TB HBM4, 216 TB/s NVLink 6 |
| **HGX Rubin NVL8** | 8 GPUs with an x86 host | Board for conventional servers ([HGX page](https://www.nvidia.com/en-us/data-center/hgx/)) |
| **Rubin Ultra** | Next step, planned for 2027 | Reportedly cut from four dies to two; its Kyber rack reportedly slipped to 2028 (not confirmed by NVIDIA) |

**The rack name.** At GTC 2025 NVIDIA said it would count dies rather than packages from Rubin on, which would have made this rack "NVL144"; at CES 2026 it kept "NVL72" ([Lockwood](https://glennklockwood.com/garden/processors/R200)). Older material says NVL144 for the same 72-package rack.

**Rubin is in the Blackwell family.** Its compute capability is 10.7, the same major version as B200 (10.0) and B300 (10.3). That one digit decides a lot about binary compatibility; see [[#Compiling for Rubin|Compiling for Rubin]].

### The Numbers That Matter

| Per GPU | B200 | B300 (Blackwell Ultra) | Rubin (shipping) |
|---|---|---|---|
| Dies / transistors | 2 / 208 B | 2 / 208 B | 2 / 336 B |
| SMs | 148 | up to 160 | 224 |
| HBM | 180 to 192 GB HBM3e | 288 GB HBM3e | 288 GB HBM4 |
| HBM bandwidth | 8 TB/s | 8 TB/s | **19.2 TB/s** (22 TB/s preliminary) |
| Dense BF16 | 2.25 PF | 2.25 PF | 4 PF |
| Dense FP8 | 4.5 PF | 5 PF | 17.5 PF |
| Dense FP4 | 9 PF | 15 PF | 35 PF (50 PF sparse) |
| FP64 | 37 TF | about 1.2 TF | 33 TF vector, 200 TF emulated matrix |
| INT8 | 4.5 POPS | | 250 TOPS |
| NVLink per GPU | 1.8 TB/s | 1.8 TB/s | **3 TB/s** (3.6 TB/s preliminary) |

Sources: B200 and B300 from [[Blackwell Architecture]]; Rubin from the [NVL72 page](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/), the [HGX page](https://www.nvidia.com/en-us/data-center/hgx/) (BF16, INT8) and [NVIDIA's platform blog](https://developer.nvidia.com/blog/inside-the-NVIDIA-rubin-platform-six-new-chips-one-ai-supercomputer) (FP64). The HGX page still showed 22 TB/s and 3.6 TB/s when read on Dec 10, 2026, while the NVL72 page shows the revised figures. Pre-launch estimates put Rubin near 1.8 kW per GPU ([Tom's Hardware, Nov 2025](https://tomshardware.com/pc-components/gpus/nvidias-vera-rubin-platform-in-depth-inside-nvidias-most-complex-ai-and-hpc-platform-to-date)); NVIDIA's deep dive gives no TDP.

**INT8 is a hint, not a typo.** 250 TOPS is about 1/18 of B200's INT8 rate, and the programming guide's Tensor Core table lists INT8 inputs for CC 10.0 but not for 10.7 ([CUDA Programming Guide 13.5](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html)). Integer Tensor Core math has been replaced for FP64 emulation by a new `kind::ti16` MMA (see [[#Tensor Cores - Twice the K per Clock|below]]).

**Worked example: did the ridge move?** The [[Roofline Model and Arithmetic Intensity|ridge point]] is peak FLOPs divided by memory bandwidth:

$$I^{*} = \frac{P_{\text{peak}}}{B_{\text{HBM}}}$$

*In words: how many FLOPs a kernel must do per byte it reads before it stops waiting on memory.*

| Precision | B300 | Rubin (shipping, 19.2 TB/s) |
|---|---|---|
| Dense FP4 | $15 \times 10^{15} / 8 \times 10^{12} \approx 1{,}875$ | $35 \times 10^{15} / 19.2 \times 10^{12} \approx 1{,}823$ |
| Dense FP8 | $5 \times 10^{15} / 8 \times 10^{12} = 625$ | $17.5 \times 10^{15} / 19.2 \times 10^{12} \approx 911$ |
| Dense BF16 | $2.25 \times 10^{15} / 8 \times 10^{12} \approx 281$ | $4 \times 10^{15} / 19.2 \times 10^{12} \approx 208$ |

*In plain English:* for FP4, Rubin grew bandwidth and math by about the same 2.3 to 2.4x, so an FP4 kernel that was memory-bound on B300 is about as memory-bound on Rubin, just 2.4x faster. BF16 kernels become compute-bound sooner (ridge 281 to 208), and FP8 kernels need about 1.5x more reuse than before to keep the Tensor Cores busy. With the preliminary 22 TB/s, the FP4 ridge would have been about 1,591.

## ***How We Got Here***
---
*Rubin went from a roadmap slide in 2024 to shipping racks in late 2026, with its software arriving in two CUDA releases and its specs revised just before volume shipments.*

```mermaid
timeline
    title Rubin, from roadmap to racks
    Mar 2025 : GTC roadmap : Rubin 2026, Rubin Ultra 2027, die-counting names
    Jan 2026 : CES launch : six chips, NVL72 name kept, "in production"
    May 2026 : GTC Taipei : "ramping into full production", shipments from fall
    Jul 2026 : Architecture deep dive : 224 SMs, 336B transistors, 2x K per clock
    Sep 2026 : Specs revised : 19.2 TB/s HBM4, 3 TB/s NVLink 6
    Sep 2026 : CUTLASS 4.8 : Rubin SM107 support on the CUDA 13.4 developer preview
    Nov 2026 : CUDA 13.5 : Rubin GA; MLPerf Training v6.1 results
```

- **Launch (CES, Jan 5, 2026).** NVIDIA presented "six new chips, one AI supercomputer": Vera CPU, Rubin GPU, NVLink 6 switch, ConnectX-9, BlueField-4 and Spectrum-6, with NVFP4 at 50 PFLOPS for inference and 35 PFLOPS for training per GPU ([NVIDIA, Jan 2026](https://developer.nvidia.com/blog/inside-the-NVIDIA-rubin-platform-six-new-chips-one-ai-supercomputer)).
- **Production (May 31, 2026).** At GTC Taipei NVIDIA said Vera Rubin was "ramping into full production" and that "production shipments of Vera Rubin are set to begin starting this fall" ([NVIDIA](https://nvidianews.nvidia.com/news/vera-rubin-full-production-agentic-ai-factory)).
- **Architecture (Jul 21, 2026).** NVIDIA's deep dive gave the SM count, transistor count, the doubled K throughput and the faster exponentials ([NVIDIA](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/)). Two days later SemiAnalysis published CoreWeave's first rack numbers (see [[#Where It Is Now|Where It Is Now]]).
- **Spec revision (Sep 2026).** NVIDIA's pages dropped per-GPU HBM4 bandwidth from 22 to 19.2 TB/s (8 stacks of 2,048 bits at 9.375 instead of 10.75 Gbps) and NVLink from 3.6 to 3 TB/s, while scale-out networking rose from 0.4 to 0.45 TB/s ([ServeTheHome, Oct 2026](https://servethehome.com/nvidia-updates-rubin-gpu-specs-as-first-production-hardware-arrives)). NVIDIA: "Final specifications on nvidia.com and the Vera Rubin datasheet reflect what the system sustains at qualified, volume production" ([Wccftech](https://wccftech.com/nvidia-official-statement-on-vera-rubin-spec-change/)).
- **Software.** CUDA 13.4 offered Rubin "as a developer preview", not for "benchmarking, performance analysis, or production" ([13.4 release notes](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-toolkit-release-notes/index.html)); CUDA 13.5 (Nov 4, 2026) moved it to general availability ([NVIDIA](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support)).

## ***How It Works***
---
*Most of what you know from Blackwell still applies. The changes are in sizes (more SMs, more TMEM and shared memory, fewer resident warps), in the Tensor Core path, and in features aimed at attention and MoE.*

### Two Dies, 224 SMs

```mermaid
block-beta
    columns 5
    h1["HBM4 x4"] d1["Compute die 0<br/>SMs, Tensor Cores<br/>L2 slices"] l["NV-HBI"] d2["Compute die 1<br/>SMs, Tensor Cores<br/>L2 slices"] h2["HBM4 x4"]
    space n1["NVLink 6<br/>3 TB/s per GPU"] space c1["NVLink-C2C<br/>1.8 TB/s to Vera"] space
```

*Layout simplified from NVIDIA's description; NVIDIA has not published how SMs or L2 split between the dies.*

- Two reticle-limited compute dies are joined on one package by NV-HBI, as on Blackwell, and appear to CUDA as one GPU ([NVIDIA](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/)). The near-die/far-die costs and the locality-domain APIs that deal with them are in [[Multi-Die GPUs and Locality Domains]] and [[Green Contexts and SM Partitioning]].
- 896 Tensor Cores over 224 SMs is four per SM, the same as Blackwell. NVIDIA describes a "large centralized L2 cache" but gives no size.
- HBM4 doubles the interface width per stack compared with HBM3e (2,048 bits), which is where most of the bandwidth gain comes from; eight 12-high stacks give 288 GB ([NVIDIA](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/), [ServeTheHome](https://servethehome.com/nvidia-updates-rubin-gpu-specs-as-first-production-hardware-arrives)).

### The SM - Bigger Memories, Fewer Warps

*This table is the one to read before porting a kernel. The surprise is the halved warp limit.*

| Per SM | CC 10.0 (B200) | CC 10.7 (Rubin) |
|---|---|---|
| Max resident warps | 64 | **32** |
| Max resident threads | 2,048 | **1,024** |
| Max resident blocks | 32 | **16** |
| Registers | 64K 32-bit, max 255 per thread | same |
| Unified data cache (L1 + shared) | 256 KB | 336 KB |
| Max shared memory per SM | 228 KB | 328 KB (opt-in) |
| Max shared memory per block | 227 KB | 327 KB (opt-in) |
| Tensor Memory | 256 KB (512 columns) | 288 KB (576 columns) |
| FP32 : FP64 throughput | | 4 : 1 |

Sources: [CUDA Programming Guide 13.5, Tables 33 to 35](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html); TMEM from [CUTLASS](https://docs.nvidia.com/cutlass/latest/media/docs/pythonDSL/rubin_support.html). The 576-column figure is TMEM's 128 lanes of 32-bit cells: $576 \times 128 \times 4 = 294{,}912$ bytes $= 288$ KB.

- **The 328 KB mode is opt-in.** Kernels that use it "must explicitly enable `cudaSharedMemoryModeAllowOversizedSharedMemory`" through the `cudaFuncAttributeSharedMemoryMode` function attribute or the `cudaLaunchAttributeSharedMemoryMode` launch attribute (same guide). The guide does not say what the mode costs. By subtraction, 328 KB of shared memory in a 336 KB unified cache leaves about 8 KB for L1, so expect global loads that relied on L1 to suffer (see [[Read-Only Data Cache and Load Cache Hints]]); that is our arithmetic, not NVIDIA's statement.
- **PTX's 228 KB is a different limit.** PTX ISA 9.4 lists 228 KB for `sm_107a` as the "maximum statically allocated shared memory size" ([PTX ISA 9.4 §5.1.7](https://docs.nvidia.com/cuda/archive/13.4.3/parallel-thread-execution/index.html)). Above that you need dynamic shared memory.
- **Why fewer warps is survivable.** Rubin's fast kernels are [[Warp Specialization|warp-specialized]]: a few producer warps drive TMA, one thread issues `tcgen05.mma`, and a few warpgroups run the epilogue. They rarely use more than 16 to 24 warps per SM and hide latency with asynchronous copies, not with extra warps (see [[Occupancy and Latency Hiding]]). Classic SIMT kernels that relied on 2,048 threads per SM to hide memory latency are the ones at risk.

```cpp
// Opt a kernel into Rubin's 328 KB shared-memory configuration
cudaFuncSetAttribute(gemm_kernel, cudaFuncAttributeSharedMemoryMode,
                     cudaSharedMemoryModeAllowOversizedSharedMemory);     // 1
cudaFuncSetAttribute(gemm_kernel, cudaFuncAttributeMaxDynamicSharedMemorySize,
                     327 * 1024);                                          // 2
gemm_kernel<<<grid, 384, 327 * 1024, stream>>>(args);                      // 3
```

1. Turns on the oversized mode; without it the SM stays at the 228 KB configuration. The attribute and value names are from the 13.5 programming guide; check the runtime API reference for the exact call on your toolkit.
2. Raises the per-block dynamic shared memory cap to the 327 KB maximum, the same opt-in step every architecture since Volta needs above 48 KB.
3. Launches with 384 threads (three warpgroups, a typical producer plus two consumers) and the full 327 KB of dynamic shared memory, which means one block per SM.

**Worked example: occupancy on the new limits.** Take a memory-bound elementwise kernel with 256-thread blocks and 32 registers per thread, and no shared memory.

- On B200, registers allow $65{,}536 / (256 \times 32) = 8$ blocks, i.e. 64 warps, and the warp limit is also 64. Occupancy is 100% at 2,048 threads.
- On Rubin, registers would still allow 8 blocks, but the 1,024-thread limit caps it at $1{,}024 / 256 = 4$ blocks, 32 warps.

*In plain English:* the same kernel has half as many threads in flight per SM. With 224 SMs instead of 148 the whole GPU holds $224 \times 1{,}024 = 229{,}376$ resident threads versus $148 \times 2{,}048 = 303{,}104$ on B200, about 24% fewer, while the bandwidth it must cover rose 2.4x. By Little's law (bytes in flight = bandwidth x latency, see [[Memory Coalescing]]), each thread now has to keep roughly three times more bytes in flight: use wider vector loads, more independent loads per thread, or TMA bulk copies.

### Tensor Cores - Twice the K per Clock

*The instruction family is still `tcgen05`: allocate TMEM, issue MMA from one thread, commit to an mbarrier, load the accumulator out. What changed are the shapes, the operand paths and new qualifiers.*

- **Twice the K.** "A GEMM that takes four K iterations on Blackwell takes two on Rubin" ([NVIDIA](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/)). CUTLASS's Rubin MMAs take K=128 per instruction for dense NVFP4 and K=64 for FP8 mixed with FP4 or FP6, "twice the K of the Blackwell instruction" ([CUTLASS](https://docs.nvidia.com/cutlass/latest/media/docs/pythonDSL/rubin_support.html)). More K per instruction means fewer instructions per tile and more bytes of A and B consumed per MMA, so shared memory and TMA have to deliver more per clock; the larger shared memory and TMEM pay for deeper pipelines.
- **B-operand collector reuse.** A new `.collector::b::*` qualifier on `tcgen05.mma` keeps a B tile resident across consecutive MMAs, so shared memory is read once per tile rather than once per MMA ([PTX ISA 9.4](https://docs.nvidia.com/cuda/archive/13.4.3/parallel-thread-execution/index.html), [CUTLASS](https://docs.nvidia.com/cutlass/latest/media/docs/pythonDSL/rubin_support.html)). This attacks the shared-memory bandwidth limit FlashAttention-4 hit on Blackwell (see [[Shared Memory and Bank Conflicts]]).
- **Early release of A.** A `tcgen05.commit` variant (`.sync_restrict::shared::read::mma::a`) signals when the MMA has finished reading the A operand, so the producer can refill that pipeline stage before the whole MMA completes (same sources).
- **True 2:4 sparsity for FP4**, "instead of the Blackwell pairwise expansion" (CUTLASS), and a `.spcompress` qualifier on `tcgen05.ld` that NVIDIA uses to load attention scores out of TMEM in 2:4-compressed form ([NVIDIA](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/)).
- **Densely packed FP6** at K=64, and an `.exclusive` qualifier on `tcgen05.alloc` and `dealloc`.
- **`kind::ti16` replaces integer MMAs for FP64 emulation.** cuBLAS 13.4 runs Ozaki-I and Ozaki-II DGEMM emulation on Rubin through "a new TI16 type through `tcgen05.mma`", reaching about 212 TFLOPS for emulated DGEMM and 301 TFLOPS for ZGEMM ([13.4 release notes](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-toolkit-release-notes/index.html); see [[Floating-Point Emulation on Tensor Cores]]).

PTX ISA 9.4's release notes list these qualifiers without naming an architecture; CUTLASS lists the matching features as Rubin features, which is why they are grouped here. The full `tcgen05` model is in [[Tensor Cores]] and [[CUTLASS and CuTe]].

### New Formats - UE5M3 Scales and a 3-Bit Lookup Table

*Block-scaled formats store small values plus a shared scale per block (see [[Low-Precision Formats - FP8, FP4 and MX]]). Rubin adds a new scale type and a lookup-table weight format.*

- **UE5M3 scales.** PTX 9.4 adds "UE5M3 as scale type for `tcgen05.mma` and `tcgen05.mma.sp`", an "8-bit unsigned floating-point format" ([PTX ISA 9.4](https://docs.nvidia.com/cuda/archive/13.4.3/parallel-thread-execution/index.html)). CUDA Tile and Tile IR expose it as `float8_e5m3fnu` / `fnv8E5M3FNU`, an alternative block-scale type for `f4E2M1FN` (FP4) data accumulating to FP32, on `sm_107` ([13.4 release notes](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-toolkit-release-notes/index.html)). CUTLASS adds UE5M3 scales for NVFP4 and block-32 scaling with E4M3 and E5M3 scales.
- **Why a new scale type.** NVFP4's E4M3 scale spends a bit on a sign it never needs and has only four exponent bits, which is why NVFP4 also needs a per-tensor FP32 scale (see [[Blackwell Architecture#Block-Scaled FP4|Block-Scaled FP4]]). An unsigned E5M3 keeps three mantissa bits and gains an exponent bit, roughly squaring the dynamic range, which should make the second-level scale less necessary. NVIDIA has not published a rationale, but IBM's PTQ study found UE5M3 without a tensor scale matches or beats E4M3 with one ([Fasoli et al.](https://arxiv.org/html/2601.19026v1)); see [[NVFP4 Global Scale Without an Extra Pass]]. AMD's CDNA 5 adds an E5M3 scale too.
- **3-bit LUT for B.** A `.decompress::lut::b` qualifier lets `tcgen05.mma` take a B operand stored as 3-bit indices into a lookup table, a format NVIDIA says "can retain up to MXFP8 accuracy" ([NVIDIA](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/), [PTX ISA 9.4](https://docs.nvidia.com/cuda/archive/13.4.3/parallel-thread-execution/index.html)). This is the hardware form of codebook quantization (see [[Quantization]] and [[Vector Quantization Kernels for Search]]): weights cost 3 bits each and decompress inside the Tensor Core, not in registers.

**Worked example: decode bytes for a 70B model.** Streaming every weight once per token:

| Format | Bits per weight | Bytes | Time at 19.2 TB/s |
|---|---|---|---|
| FP8 | 8 | 70 GB | 3.6 ms |
| NVFP4 | $4 + 8/16 = 4.5$ | 39.4 GB | 2.1 ms |
| 3-bit LUT | about 3 (plus a small table) | about 26 GB | about 1.4 ms |

*In plain English:* at batch 1, a dense 70B model's decode floor drops from about 3.6 ms per token to about 1.4 ms when weights go from FP8 to 3 bits, before counting the KV cache. The LUT row assumes the table is negligible; NVIDIA has not published the table size or block structure.

### Softmax Hardware

- **Faster exponentials.** Relative to Blackwell, exponential throughput per clock per SM is 2x for FP32 and 4x for BF16/FP16; Blackwell Ultra had 2x for both ([NVIDIA](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/)).
- **Packed operations.** A packed base-2 exponential on FP16x2 and BF16x2 registers, and mixed-format packed arithmetic (FP32 with FP16x2 or BF16x2 operands) for the softmax ([CUTLASS](https://docs.nvidia.com/cutlass/latest/media/docs/pythonDSL/rubin_support.html)).

The 4x BF16 rate only helps if the softmax is computed in 16-bit. Kernels that keep the row maximum and sum in FP32 but exponentiate in BF16x2 get most of the gain, at some accuracy cost that each attention kernel has to justify (see [[FlashAttention]] and [[Deterministic and Batch-Invariant Kernels]]).

### Data Movement - TMA, Ring Buffers and Counted Writes

*Rubin's non-math features are mostly about ragged MoE work and keeping producers and consumers in lockstep with less software overhead.*

| Feature | What it does | Where documented |
|---|---|---|
| **Inline TMA descriptor updates** | Override a descriptor's base pointer and stride per instruction; share one descriptor across MoE experts | [NVIDIA](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/) |
| **TMA data validity reporting** | Consumers wait on per-tile data arrival; CC 10.7 only, needs `compute_107f` or `compute_107a` | [Programming Guide 13.5](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html), [CUTLASS](https://docs.nvidia.com/cutlass/latest/media/docs/pythonDSL/rubin_support.html) |
| **Shared-memory ring buffers** | A descriptor mode that carries the next buffer's address | [CUTLASS](https://docs.nvidia.com/cutlass/latest/media/docs/pythonDSL/rubin_support.html) |
| **`.multicast::cluster::32b`** | New multicast form for `mbarrier`, `cp.async.bulk` and `tcgen05.commit` | [PTX ISA 9.4](https://docs.nvidia.com/cuda/archive/13.4.3/parallel-thread-execution/index.html) |
| **Tile-level producer-consumer triggering** | A finer-grained successor to [[Programmatic Dependent Launch]] between kernels | [NVIDIA](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/) |
| **Counted writes** | Device-initiated NVLink transfers that count completion, cutting synchronization | same |

Inline descriptor updates matter for [[Grouped GEMM and Ragged Batches]]: on Hopper and Blackwell a grouped GEMM over many experts either prepares one TMA descriptor per expert in global memory or rewrites descriptors with `tensormap.replace`, a fence and a proxy sync (see [[TMA and Asynchronous Copies]]). Counted writes are the hardware side of the fabric transport and device-initiated communication in [[NCCL Device API and GPU-Initiated Networking]], [[GPU-Initiated Communication with NVSHMEM]] and [[Compute Fabric Transport and Logical Endpoints]].

### Compiling for Rubin

```bash
nvcc -gencode arch=compute_100f,code=sm_100f gemm.cu   # 1
nvcc -gencode arch=compute_103f,code=sm_103f gemm.cu   # 2
nvcc -gencode arch=compute_107f,code=sm_107f gemm.cu   # 3
nvcc -gencode arch=compute_107a,code=sm_107a gemm.cu   # 4
```

1. **Blackwell family code.** The programming guide states `compute_100f` "is compatible with devices of Compute Capability 10.0, 10.3, and 10.7", so B200-era `tcgen05` kernels run on Rubin without a rebuild; the driver re-finalizes the cubin for the GPU it finds (see [[CUDA Binary Compatibility and Fatbins]]). This is how SemiAnalysis can say "Rubin is able to reuse Blackwell's kernels" ([SemiAnalysis, Jul 2026](https://newsletter.semianalysis.com/p/vera-rubin-nvl72-vs-gb200-nvl72-inference)). They will not use Rubin's new K shapes or formats.
2. **Blackwell Ultra family code** runs on 10.3 and 10.7, so B300 features (such as its faster exponentials) carry over.
3. **Rubin family code** may use features guaranteed on 10.7 and later family members, such as TMA validity reporting.
4. **Rubin-only code** runs on CC 10.7 and nothing else.

Sources: [CUDA Programming Guide 13.5](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html); PTX ISA 9.4 "adds support for target `sm_107f`" and `sm_107a` ([PTX ISA 9.4](https://docs.nvidia.com/cuda/archive/13.4.3/parallel-thread-execution/index.html)). Library support: cuBLAS added "the NVIDIA Rubin (compute capability 10.7) GPU architecture" in 13.4 ([release notes](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-toolkit-release-notes/index.html)); CUTLASS 4.8 and 4.9 expose the Rubin features in C++, CuTe DSL and a lower-level "Primitives" API ([CUTLASS](https://docs.nvidia.com/cutlass/latest/media/docs/pythonDSL/rubin_support.html)); CUDA Tile supports `sm_107` (see [[CUDA Tile and cuTile]]).

**Windows: no TCC.** "Tesla Compute Cluster (TCC) is not supported on Rubin and later GPUs"; Windows uses WDDM or the compute-only MCDM driver model ([NVIDIA, Nov 2026](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support)).

### The Rack - Vera Rubin NVL72

| Vera Rubin NVL72 (shipping) | Value |
|---|---|
| GPUs / CPUs | 72 Rubin, 36 Vera |
| HBM4 | 20.7 TB at 1,400 TB/s |
| NVLink 6 | 216 TB/s rack, 3 TB/s per GPU |
| CPU memory | up to 54 TB LPDDR5X |
| NVLink-C2C | 1.8 TB/s per superchip |
| NVFP4 | 3,600 PF sparse inference, 2,520 PF dense training |
| FP8/FP6 | 1,260 PF dense |
| Scale-out | 32.4 TB/s (ConnectX-9, 1.6 Tb/s per GPU) |

Sources: [NVL72 page](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/), [Wccftech](https://wccftech.com/nvidia-official-statement-on-vera-rubin-spec-change/), [NVIDIA, Jan 2026](https://developer.nvidia.com/blog/inside-the-NVIDIA-rubin-platform-six-new-chips-one-ai-supercomputer).

- **Same Oberon rack shape as GB200/GB300**, third-generation MGX, with 45 °C liquid cooling, hot-swappable NVLink switch trays and power smoothing built into the power supplies ([NVIDIA](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/), [Lockwood](https://glennklockwood.com/garden/processors/R200); see [[GPU Power, Thermals and Power Smoothing]]).
- **In-network math.** Each NVLink 6 switch tray has 14.4 TFLOPS of FP8 SHARP compute for reductions ([NVIDIA, Jan 2026](https://developer.nvidia.com/blog/inside-the-NVIDIA-rubin-platform-six-new-chips-one-ai-supercomputer); see [[Multi-GPU Communication - NVLink and NCCL]]).
- **Coherent CPU memory.** Each Vera reaches its two GPUs over NVLink-C2C at about 1.8 TB/s, twice Grace, which makes CPU memory a usable KV-cache and weight tier (see [[Coherent CPU-GPU Superchips]], [[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]] and [[Tiered Memory for LLM Serving - HBM, CPU and Remote Tiers]]).
- **Confidential computing** extends to the rack with TEE-I/O.

## ***Where It Is Now***
---
*As of December 2026, Vera Rubin NVL72 is shipping in volume to the big clouds, early benchmarks show 1.4x to 2x per GPU over Blackwell Ultra in training and larger gains at high interactivity in inference, and the kernels are still young.*

- **Shipping.** NVIDIA's results for the quarter ended Oct 25, 2026 say Vera Rubin NVL72 "has shipped", with racks at CoreWeave, Google Cloud, Microsoft Azure, Oracle Cloud and Nebius ([NVIDIA, Nov 2026](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-Third-Quarter-Fiscal-2027/)).
- **Training (MLPerf v6.1, Nov 16, 2026).** Against GB300 NVL72: 2x on DeepSeek-V3 671B pretraining (4.14 versus 8.03 minutes on 1,024 GPUs), 1.5x to 1.6x on Llama 3.1 8B, gpt-oss 20B, LoRA and FLUX.1, and 1.4x on Qwen3.5 GRPO and DLRMv4. Against GB200 the DeepSeek-V3 result is about 3x ([NVIDIA](https://developer.nvidia.com/blog/?p=125323)). NVIDIA did not state the precision used.
- **Inference (early, unverified).** CoreWeave's engineering-sample rack ran DeepSeek-R1 at "5.4x performance per MW and 5x performance per dollar over GB200 NVL72", with the advantage over GB300 growing from about 2x at 100 tokens/s per user to about 5.4x at 300; at 350 tokens/s per user only Rubin could serve at all. SemiAnalysis notes "We have not independently verified them" and that "engineers will still need to tune and rewrite kernels" for speed of light ([SemiAnalysis, Jul 2026](https://newsletter.semianalysis.com/p/vera-rubin-nvl72-vs-gb200-nvl72-inference)).
- **Libraries.** cuBLAS 13.5 improved NVFP4 and MXFP8 GEMM on Vera Rubin ([NVIDIA, Nov 2026](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support)). cuBLAS 13.4 had a known issue where `cublasLtMatmul()` "can produce incorrect results on B300 and Rubin GPUs" for NVFP4 with one algorithm configuration ([13.4 release notes](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-toolkit-release-notes/index.html)); pin library versions when validating numerics.
- **What comes next.** Rubin Ultra is planned for 2027, reportedly as a two-die rather than four-die part, and its 144-package Kyber rack reportedly slipped to 2028; NVIDIA said only "Our roadmap is intact" ([Tom's Hardware, Jul 2026](https://www.tomshardware.com/pc-components/gpus/nvidias-kyber-rack-for-rubin-ultra-slips-to-2028)). At SC26 NVIDIA announced a separate **Rubin HPC** part for 2028 with native FP64 matrix support ([HPCwire, Nov 2026](https://www.hpcwire.com/2026/11/16/nvidia-recommits-to-fp64-with-a-new-gpu-the-rubin-hpc/)).
- **No independent microbenchmarks yet.** No public paper had measured Rubin's achieved HBM4 bandwidth, `tcgen05` latencies or die-to-die penalty as of this note; SemiAnalysis said it had "not yet run" its own Rubin benchmarks in July.

## ***Trade-offs & Open Problems***
---
*Rubin is a very big Blackwell. Its risks are the ones of any scale-up: specs that slip, balance points that move, and code that runs but is not fast.*

- **Moving targets.** The bandwidth and NVLink numbers that model papers, capacity plans and roofline charts used through mid-2026 were 13% and 17% too high. NVIDIA's HGX page still showed the old figures on Dec 10, 2026. Check which spec a benchmark or paper assumed.
- **Fewer warps, same registers.** Halving resident threads favors asynchronous, warp-specialized kernels and penalizes classic latency-hiding by occupancy. Library code adapts; long-tail custom kernels, database operators and HPC stencils may lose throughput until retuned (see [[Occupancy and Latency Hiding]]).
- **Runs is not fast.** `sm_100f` binaries run on Rubin, so nothing breaks, which makes it easy to miss that they use half the K per instruction, no B-operand reuse and none of the new formats. Expect a long tail of Blackwell-tuned kernels on Rubin hardware.
- **Shared memory versus L1.** The 328 KB mode leaves little L1. Whether the gain in pipeline depth outweighs lost caching depends on the kernel, and NVIDIA has published no guidance.
- **FP64 and INT8.** 33 TFLOPS of FP64 vector is far better than B300's 1.2 but far below the low-precision rates; The Register puts the gap at more than 1,000x ([The Register, Jan 2026](https://www.theregister.com/2026/01/18/nvidia_fp64_emulation/)). INT8 Tensor Core support is gone. HPC users rely on emulation ([[Floating-Point Emulation on Tensor Cores]], [[Mixed-Precision Iterative Refinement and HPL-MxP]]) until Rubin HPC.
- **Lower precision keeps winning.** 4x faster BF16 exponentials, 3-bit LUT weights and true 2:4 sparse attention all trade accuracy for speed. Each needs model-specific validation, and the results so far are mostly vendor claims.
- **Power.** Pre-launch estimates of about 1.8 kW per GPU put rack power well above GB200. NVIDIA's answer is power smoothing and DSX MaxLPS, which it says fits "up to 40% more GPUs within the same power budget" ([NVIDIA](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/)); see [[Energy-Aware Training - Frequency and Power Planning]].

## ***Resources***
---
*Start with NVIDIA's architecture deep dive and the compute-capability tables in the programming guide, then CUTLASS's Rubin support matrix for what kernels can use.*

**Primary**
- [Inside NVIDIA Rubin GPU Architecture](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/): NVIDIA, Jul 21, 2026. SMs, K throughput, exponentials, TMA features.
- [Inside the NVIDIA Vera Rubin Platform: Six New Chips](https://developer.nvidia.com/blog/inside-the-NVIDIA-rubin-platform-six-new-chips-one-ai-supercomputer): NVIDIA, Jan 5, 2026. Vera, NVLink 6, ConnectX-9, BlueField-4.
- [CUDA Programming Guide: Compute Capabilities](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html): CUDA 13.5. The CC 10.7 limits and family compatibility.
- [PTX ISA 9.4](https://docs.nvidia.com/cuda/archive/13.4.3/parallel-thread-execution/index.html): `sm_107` targets and the new `tcgen05` qualifiers.
- [Vera Rubin NVL72 specs](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/): the revised shipping figures.
- [CUDA 13.4 release notes](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-toolkit-release-notes/index.html) and [CUDA 13.5 blog](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support): developer preview, GA, cuBLAS, TCC.

**Programming**
- [CUTLASS Rubin Feature Support](https://docs.nvidia.com/cutlass/latest/media/docs/pythonDSL/rubin_support.html): which Rubin features each CUTLASS API exposes.

**Analysis and measurements**
- [Vera Rubin NVL72 vs GB200 NVL72 inference](https://newsletter.semianalysis.com/p/vera-rubin-nvl72-vs-gb200-nvl72-inference): SemiAnalysis, Jul 2026 (CoreWeave numbers, unverified).
- [Vera Rubin NVL72 in MLPerf Training v6.1](https://developer.nvidia.com/blog/?p=125323): NVIDIA, Nov 2026.
- [NVIDIA updates Rubin GPU specs](https://servethehome.com/nvidia-updates-rubin-gpu-specs-as-first-production-hardware-arrives): ServeTheHome, Oct 2026, with [NVIDIA's statement](https://wccftech.com/nvidia-official-statement-on-vera-rubin-spec-change/).
- [Glenn Lockwood's R200 page](https://glennklockwood.com/garden/processors/R200): spec summary and the NVL72/NVL144 naming story. Its FP8 figure (4 PF) disagrees with NVIDIA's 17.5 PF dense.

## ***Related Notes***
---
*Rubin builds on every Blackwell note; read these for the pieces it extends.*

- [[Blackwell Architecture]] — The generation Rubin extends; `tcgen05`, TMEM, NVL72.
- [[Tensor Cores]] — The `tcgen05` instruction model and its history.
- [[Low-Precision Formats - FP8, FP4 and MX]] — NVFP4, MX formats and the E5M3 scale.
- [[Multi-Die GPUs and Locality Domains]] — Two dies as one GPU and what crossing costs.
- [[Occupancy and Latency Hiding]] — Why the 32-warp limit matters and when it does not.
- [[Warp Specialization]] — The kernel structure that copes with fewer warps.
- [[TMA and Asynchronous Copies]] — The copy engine Rubin extends with inline descriptors and validity reporting.
- [[Thread Block Clusters and Distributed Shared Memory]] — Clusters, CTA pairs and multicast.
- [[CUDA Binary Compatibility and Fatbins]] — Why `sm_100f` code runs on CC 10.7.
- [[PTX and SASS]] — `a` and `f` targets in PTX.
- [[Uniform Registers and the Uniform Datapath]] — The Blackwell and Rubin SASS instruction tables.
- [[CUTLASS and CuTe]] — The main way Rubin kernels get written.
- [[CUDA Tile and cuTile]] — Tile IR with `sm_107` and `float8_e5m3fnu`.
- [[Floating-Point Emulation on Tensor Cores]] — Ozaki emulation and `kind::ti16`.
- [[FlashAttention]] — The kernel shaped by Rubin's softmax hardware.
- [[Grouped GEMM and Ragged Batches]] — Where inline TMA descriptors pay off.
- [[Coherent CPU-GPU Superchips]] — Vera, NVLink-C2C and CPU memory.
- [[Multi-GPU Communication - NVLink and NCCL]] — NVLink 6 and NVL72.
- [[NCCL Device API and GPU-Initiated Networking]] — Device-initiated transfers that counted writes support.
- [[GPU Power, Thermals and Power Smoothing]] — Rubin's power smoothing and rack power.
- [[Roofline Model and Arithmetic Intensity]] — Ridge points with the revised bandwidth.
- [[AI Accelerators]] — Rubin against TPUs, Trainium and AMD's MI455X.
