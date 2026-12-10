---
tags:
  - gpu-programming
  - cuda
  - kernel-launch
  - launch-overhead
  - launch-latency
  - drivers
  - qmd
status: complete
sources:
  - https://blog.doubleword.ai/what-happens-when-you-run-a-cuda-kernel
  - https://download.nvidia.com/open-gpu-doc/qmd/1/clc1c0qmd.h
  - https://download.nvidia.com/open-gpu-doc/qmd/1
  - https://lists.freedesktop.org/archives/mesa-commit/2018-August/084569.html
  - https://docs.nvidia.com/cuda/archive/13.4.1/cuda-driver-api/group__CUDA__EXEC.html
  - https://docs.nvidia.com/cuda/archive/13.1.0/cuda-programming-guide/03-advanced/advanced-host-programming.html
  - https://docs.nvidia.com/cuda/archive/13.4.1/cuda-runtime-api/unioncudaLaunchAttributeValue.html
  - https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/lazy-loading.html
  - https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/05-appendices/environment-variables.html
  - https://developer.nvidia.com/blog/cuda-12-1-supports-large-kernel-parameters
  - https://developer.nvidia.com/blog/understanding-the-visualization-of-overhead-and-latency-in-nsight-systems
  - https://developer.nvidia.com/blog/cuda-graphs
  - https://forums.developer.nvidia.com/t/any-way-to-measure-the-latency-of-a-kernel-launch/221413
  - https://forums.developer.nvidia.com/t/kernel-switch-latency-successive-kernels-switch-latency/309504
  - https://forums.developer.nvidia.com/t/assessing-the-impact-of-high-launch-latency-in-cuda-applications/359452
  - https://forums.developer.nvidia.com/t/kernel-launches-blocking-when-1024-kernels-in-a-queue/33866
  - https://forums.developer.nvidia.com/t/cuda-kernel-blocking-launch/246254
  - https://www.hpcs.cs.tsukuba.ac.jp/icpp2019/data/posters/Poster17-abst.pdf
  - https://hazyresearch.stanford.edu/blog/2025-05-27-no-bubbles
  - https://www.together.ai/blog/road-to-together-compiler
  - https://tinfoil.sh/blog/2026-06-23-confidential-computing-overhead
  - https://arxiv.org/pdf/2605.30571v1
  - https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
    - [[#Three Different Costs Called Launch Overhead|Three Different Costs Called "Launch Overhead"]]
    - [[#When It Matters|When It Matters]]
- [[#Foundations|Foundations]]
    - [[#The Vocabulary|The Vocabulary]]
    - [[#The Layers a Launch Passes Through|The Layers a Launch Passes Through]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#From the Triple Chevron to the Driver|From the Triple Chevron to the Driver]]
    - [[#What the Driver Writes - the QMD|What the Driver Writes: the QMD]]
    - [[#Where the Parameters Go - Constant Bank 0|Where the Parameters Go: Constant Bank 0]]
    - [[#Submission and the Launch Queue|Submission and the Launch Queue]]
    - [[#On the GPU - From Doorbell to First Warp|On the GPU: From Doorbell to First Warp]]
    - [[#cudaLaunchKernelEx and Launch Attributes|cudaLaunchKernelEx and Launch Attributes]]
    - [[#One-Time Costs - Lazy Loading and Stack Growth|One-Time Costs: Lazy Loading and Stack Growth]]
    - [[#Measuring Launch Overhead Yourself|Measuring Launch Overhead Yourself]]
    - [[#Worked Example - Launch Latency vs Parameter Size|Worked Example: Launch Latency vs Parameter Size]]
    - [[#Worked Example - When the Host Becomes the Bottleneck|Worked Example: When the Host Becomes the Bottleneck]]
    - [[#Why CUDA Graphs and PDL Cut It|Why CUDA Graphs and PDL Cut It]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A kernel launch is a few microseconds of CPU work that ends with a 256-byte descriptor and your arguments sitting in GPU-visible memory, plus one doorbell write. That fixed cost is invisible for big kernels and dominant for the hundreds of tiny kernels in an LLM decode step.*

- **What a launch is.** `kernel<<<grid, block>>>(args)` packs the arguments into a buffer, and the user-mode driver (`libcuda`) turns that into a **QMD** (queue meta data, the compute launch descriptor), copies the arguments into **constant bank 0**, writes methods into the channel's pushbuffer and rings a doorbell. The call returns as soon as the doorbell rings ([Doubleword, Jun 2026](https://blog.doubleword.ai/what-happens-when-you-run-a-cuda-kernel); [[GPU Host Interface - Channels, Pushbuffers and Runlists]]).
- **The QMD.** A 256-byte record with the grid and block shape, shared-memory size, register count, program offset, up to eight constant-buffer bindings, two completion semaphores and a pointer to a dependent QMD ([NVIDIA QMD header](https://download.nvidia.com/open-gpu-doc/qmd/1/clc1c0qmd.h)).
- **How much it costs.** Issuing a null kernel takes about 2 µs of host time on current NVIDIA GPUs: 2,077 ns on H100 and 2,496 ns on B200 for a plain `cudaLaunchKernelEx`, against 1,051 / 915 ns as a [[CUDA Graphs|CUDA Graph]] and 731 / 814 ns with [[Programmatic Dependent Launch]] ([Together AI, Nov 2026](https://www.together.ai/blog/road-to-together-compiler)).
- **Parameters cost a little.** An NVIDIA engineer puts the extra launch latency at about *size/4* clock cycles, one per 4-byte word; about 1 KB of arguments added 0.15 to 0.6 µs on three GPUs ([NVIDIA forums](https://forums.developer.nvidia.com/t/any-way-to-measure-the-latency-of-a-kernel-launch/221413)).
- **The framework usually costs more than the driver.** On H100, PyTorch's ATen dispatch took 37 µs to launch a Llama-1B down-projection that runs for 15 µs ([Together AI](https://www.together.ai/blog/road-to-together-compiler)). See [[LLM Serving Frontend Overheads on the Host]].
- **The fixes.** [[CUDA Graphs]] pay the driver's work once and replay it; [[Programmatic Dependent Launch]] hides the device-side gap; [[Kernel Fusion]] and [[Megakernels]] remove launches altogether.

## ***The Problem***
---
*The GPU can only run what the CPU has handed it. When each kernel lasts a few microseconds, handing it over can take as long as running it, and the GPU sits idle between kernels.*

### Three Different Costs Called Launch Overhead

People use one phrase for three costs. Keeping them apart tells you which fix applies.

| Cost | What it is | Where you see it | What fixes it |
|---|---|---|---|
| **Host launch overhead** | CPU time inside the launch call: argument packing, validation, building the QMD, writing the pushbuffer. It caps launches per second. | Width of the launch on Nsight Systems' CUDA API row | [[CUDA Graphs]], fewer kernels ([[Kernel Fusion]]), cheaper framework dispatch |
| **Launch latency** | Time from the start of the launch call to the start of the kernel on the GPU ([NVIDIA, 2020](https://developer.nvidia.com/blog/understanding-the-visualization-of-overhead-and-latency-in-nsight-systems)) | Gap between the API row and the GPU row | Launch earlier (asynchrony), keep the queue full |
| **Dependent launch latency** | Time from the end of kernel A to the start of kernel B in the same stream. NVIDIA's Greg names its parts: "copying kernel parameters, launching the grid, and fetching the first instruction" ([NVIDIA forums](https://forums.developer.nvidia.com/t/kernel-switch-latency-successive-kernels-switch-latency/309504)) | Gaps on the GPU row between back-to-back kernels | [[Programmatic Dependent Launch]], [[Megakernels]], [[Persistent Kernels and Stream-K|persistent kernels]] |

Launch latency is not always a problem. In a queue of dependent kernels, later kernels show growing latency simply because they wait for earlier ones, which means the CPU is safely ahead ([NVIDIA, 2020](https://developer.nvidia.com/blog/understanding-the-visualization-of-overhead-and-latency-in-nsight-systems)). The two costs that waste GPU time are host overhead *longer than the kernels* and the dependent-launch gap.

### When It Matters

- **Small kernels, many of them.** A batch-1 decode step of Qwen-2.5-7B on H100 is roughly 283 kernel launches (about 10 per decoder block, 28 blocks), and removing host overhead with CUDA Graphs cut step time 20.6%, from 14.83 to 11.78 ms ([Chen, May 2026](https://arxiv.org/pdf/2605.30571v1)).
- **Fast GPUs.** The same experiment on an L4 gained only 2.8%: the slower GPU spends long enough on each kernel that the host keeps up (same source).
- **Synchronizing after each launch.** Waiting for every kernel exposes the whole round trip. In njuffa's test, a null launch cost about 3.06 µs when queued and 49.57 µs with a synchronize after each ([NVIDIA forums](https://forums.developer.nvidia.com/t/any-way-to-measure-the-latency-of-a-kernel-launch/221413)).

## ***Foundations***
---
*Launching a kernel is a producer-consumer handoff through memory: the CPU writes a description of the work into a ring the GPU reads, then pokes the GPU to say there is more. The vocabulary below names each piece.*

### The Vocabulary

| Term | Plain meaning |
|---|---|
| **Runtime API** (`libcudart`) | What `<<< >>>` and `cudaLaunchKernel*` call. Thin layer over the driver API. |
| **Driver API** (`libcuda`) | The user-mode driver: `cuLaunchKernel`, `cuLaunchKernelEx`. Closed source. Does most of the work of a launch. |
| **Kernel-mode driver** (`nvidia.ko`) | Sets up channels and memory through `ioctl`s. A steady-state launch does not enter it ([Doubleword](https://blog.doubleword.ai/what-happens-when-you-run-a-cuda-kernel)). |
| **Channel / pushbuffer / GPFIFO / doorbell** | The per-stream command path: methods in a pushbuffer, pointers to them in a ring (GPFIFO), and one MMIO write to say "new work" ([[GPU Host Interface - Channels, Pushbuffers and Runlists]]). |
| **Method** | A (register address, value) pair the GPU's front end executes. |
| **QMD** (TMD) | The compute launch descriptor. Open-source code calls it QMD; Bakita and Anderson call it TMD. |
| **Constant bank 0** | The constant buffer that holds a kernel's arguments and launch geometry such as `blockDim` ([[Constant Memory and the Constant Caches]]). |
| **CWD** | Compute work distributor: hands thread blocks from a QMD to SMs that have room. |
| **Lazy loading** | Uploading a kernel's code to the GPU on its first launch rather than at startup. |

### The Layers a Launch Passes Through

```mermaid
flowchart TB
    subgraph Host["CPU"]
        F["Framework dispatch<br/>(PyTorch ATen, Triton launcher)"] --> R["Runtime: host stub packs args<br/>cudaLaunchKernel / cudaLaunchKernelEx"]
        R --> D["Driver libcuda: lazy load if first call,<br/>build QMD, copy args, write methods"]
        D --> PB["Pushbuffer + GPFIFO entry<br/>(GPU-readable memory)"]
        D --> DB["Doorbell: one MMIO write"]
    end
    subgraph GPU["GPU"]
        H["Host / PBDMA fetches methods"] --> C["Compute front end reads QMD,<br/>binds constant bank 0"]
        C --> W["CWD places blocks on SMs<br/>first instruction fetch"]
        W --> S["Kernel runs, last block retires,<br/>QMD release semaphore written"]
    end
    PB -.-> H
    DB -.-> H
```

Each box costs something. The framework box is often the largest; the driver box is about 2 µs; the GPU boxes are below a microsecond each when the queue is warm ([Together AI](https://www.together.ai/blog/road-to-together-compiler)).

## ***How We Got Here***
---
*The mechanism has barely changed since Kepler: a descriptor in memory plus constant-bank parameters. What changed is how much work a kernel does and how often we launch, so launch cost went from rounding error to a headline cost of LLM decode.*

```mermaid
timeline
    title Kernel launch mechanism and cost
    CC 1.x : Arguments passed in shared memory, 256 bytes max
    Fermi (2010) : Arguments move to constant memory, 4 KB max
    Kepler (2012) : QMD launch descriptors : about 5 µs per launch
    2018 : CUDA 10 Graphs record once, replay many
    2022 : Hopper : clusters and PDL via launch attributes : CUDA 11.7 lazy loading (opt in)
    2023 : CUDA 12.1 parameters up to 32,764 bytes : CUDA 12.3 lazy loading default everywhere
    2024 : CUDA 12.6 constant-time straight-line graph launch
    2026 : Graph plus PDL boundary about 650 ns on H100 and B200 : confidential computing makes launches 2 to 4x slower
```

| When | What changed | Source |
|---|---|---|
| CC 1.x | Arguments travel in shared memory, capped at 256 bytes | [NVIDIA forums, 2010](https://forums.developer.nvidia.com/t/cuda-limit-of-256-byte-for-parameter-passing/131714) via [[Constant Memory and the Constant Caches]] |
| CC 2.x (Fermi) | Arguments live in constant memory, capped at 4,096 bytes | [NVIDIA blog](https://developer.nvidia.com/blog/cuda-12-1-supports-large-kernel-parameters) |
| 2012 (Kepler) | Launch overhead is "about 5 µs", or roughly 200,000 null launches per second (njuffa, ex-NVIDIA) | [NVIDIA forums](https://forums.developer.nvidia.com/t/kernel-switch-latency-successive-kernels-switch-latency/309504) |
| 2016 | NVIDIA publishes QMD headers for Kepler through Pascal compute classes | [open-gpu-doc/qmd](https://download.nvidia.com/open-gpu-doc/qmd/1) |
| 2018-2019 | CUDA Graphs. On V100, 20 kernels of 2.9 µs cost 3.8 µs each as async launches and 3.4 µs as a graph | [Gray, 2019](https://developer.nvidia.com/blog/cuda-graphs) |
| 2019 | Zhang, Wahib and Matsuoka separate CPU launch overhead (small kernels) from execution overhead (large kernels) for normal, cooperative and multi-device launches on V100 | [ICPP '19 poster](https://www.hpcs.cs.tsukuba.ac.jp/icpp2019/data/posters/Poster17-abst.pdf) |
| 2022 | Lazy loading arrives in CUDA 11.7, off by default; Hopper adds clusters and PDL, set through `cudaLaunchKernelEx` attributes | [Lazy Loading](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/lazy-loading.html); [[Programmatic Dependent Launch]] |
| 2023 | CUDA 12.1: parameters up to 32,764 bytes on Volta+ with an R530+ driver. CUDA 12.2 makes lazy loading default on Linux, 12.3 everywhere | [NVIDIA blog](https://developer.nvidia.com/blog/cuda-12-1-supports-large-kernel-parameters); [Lazy Loading](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/lazy-loading.html) |
| 2024 | CUDA 12.6: straight-line graph launch in near-constant time on Ampere+ | [[CUDA Graphs]] |
| 2025-2026 | LLM decode makes launch cost a headline problem: megakernels (May 2025), then Graphs plus PDL matching them (Nov 2026) | [Hazy Research](https://hazyresearch.stanford.edu/blog/2025-05-27-no-bubbles); [Together AI](https://www.together.ai/blog/road-to-together-compiler) |

## ***How It Works***
---
*Follow one launch from source to silicon: the compiler's host stub packs arguments, the driver builds a QMD and copies arguments into constant bank 0, the GPU's front end fetches both, and the work distributor starts blocks. Each step has a cost you can name.*

### From the Triple Chevron to the Driver

Doubleword traced a vector-add kernel on an RTX 4090 with driver 590.48.01 ([Doubleword, Jun 2026](https://blog.doubleword.ai/what-happens-when-you-run-a-cuda-kernel)):

1. **Registration before `main`.** `cudafe++` inserts a constructor that calls `__cudaRegisterBinary` and `__cudaRegisterEntry`, mapping the host stub to the mangled device name.
2. **The host stub packs arguments.** `vadd(a, b, c, n)` becomes a stub that writes the four arguments into a host buffer at byte offsets 0, 8, 16 and 24, then calls into the runtime, which calls `libcuda`.
3. **The driver does the rest in user space.** It loads the module if this is the first call ([[#One-Time Costs - Lazy Loading and Stack Growth|lazy loading]]), copies the argument buffer to constant bank 0, builds the QMD, writes launch methods into the pushbuffer and rings the doorbell. `cuLaunchKernel` returns as soon as the doorbell rings.

The driver API makes the argument contract explicit. `cuLaunchKernel` takes either `kernelParams`, an array of N pointers "to memory that the parameter value is copied from", with offsets and sizes read from the kernel image, or `extra`, a single packed buffer (`CU_LAUNCH_PARAM_BUFFER_POINTER`, `CU_LAUNCH_PARAM_BUFFER_SIZE`) whose sizes and alignment the caller manages ([Driver API, Execution Control](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-driver-api/group__CUDA__EXEC.html)).

```cpp
// Driver API: launch the same kernel with a packed argument buffer.
struct alignas(8) Args { const float *a, *b; float *c; int n; };
Args args{d_a, d_b, d_c, n};
size_t argSize = sizeof(args);
void *extra[] = {
    CU_LAUNCH_PARAM_BUFFER_POINTER, &args,
    CU_LAUNCH_PARAM_BUFFER_SIZE,    &argSize,
    CU_LAUNCH_PARAM_END };
cuLaunchKernel(fn, gridX, 1, 1, 256, 1, 1,
               /*sharedMemBytes=*/0, stream,
               /*kernelParams=*/nullptr, extra);
```

Line by line:
- `Args` mirrors the kernel's parameter list in order, with the same alignment the compiler uses (pointers at 0, 8, 16, the `int` at 24), exactly the layout the host stub builds.
- `extra` is a key-value list: the buffer, its size, then an end marker. The driver copies these bytes as one block.
- `cuLaunchKernel` takes grid size, block size (256 threads), dynamic shared memory, the stream, and no `kernelParams` because `extra` carries them. Once it returns, `args` can be reused; the driver has already copied it.

### What the Driver Writes - the QMD

NVIDIA's published QMD headers (Kepler to Pascal compute classes) describe a 2,048-bit, 256-byte structure. Every field is a bit range, written `MW(hi:lo)` ([clc1c0qmd.h](https://download.nvidia.com/open-gpu-doc/qmd/1/clc1c0qmd.h)). Field positions move between QMD versions, so here are the groups rather than offsets:

| Group | Fields (Pascal QMD names) | What they mean |
|---|---|---|
| Grid | `CTA_RASTER_WIDTH/HEIGHT/DEPTH` | Grid size in blocks |
| Block | `CTA_THREAD_DIMENSION0/1/2` | Block size in threads |
| Resources | `SHARED_MEMORY_SIZE`, `REGISTER_COUNT`, `BARRIER_COUNT` | What each block needs; the CWD uses these for [[Occupancy and Latency Hiding|occupancy]] |
| Code | `PROGRAM_OFFSET`, `SASS_VERSION` | Where the kernel's machine code starts |
| Constant buffers | `CONSTANT_BUFFER_VALID(i)`, `_ADDR_LOWER/UPPER(i)`, `_SIZE(i)` for i = 0..7 | Up to eight bindings; bank 0 holds the arguments |
| Completion | `RELEASE0/1_ADDRESS`, `_PAYLOAD`, `_REDUCTION_OP` | Semaphores written when the grid finishes; how streams and events learn it is done |
| Chaining | `DEPENDENT_QMD_POINTER`, `DEPENDENT_QMD_SCHEDULE_ENABLE` | A QMD can name another QMD to schedule after it |
| Placement | `SM_DISABLE_MASK_LOWER/UPPER` | Which SMs (TPCs) may run it; the lever behind libsmctrl and [[Green Contexts and SM Partitioning|green contexts]] |
| Throttling | `THROTTLED`, `SEQUENTIALLY_RUN_CTAS` | Front-end scheduling controls |

Two details show the size is not arbitrary. The launch descriptor has only eight constant-buffer slots; Mesa's nouveau driver had to route OpenGL's extra uniform buffers through global memory for exactly that reason ([Mesa commit, 2018](https://lists.freedesktop.org/archives/mesa-commit/2018-August/084569.html)). And on Ada the QMD still travels as 256 bytes: Doubleword's pushbuffer dump shows `SET_INLINE_QMD_ADDRESS_A` followed by 64 data words of `LOAD_INLINE_QMD_DATA`, so the descriptor is written inline in the command stream ([Doubleword](https://blog.doubleword.ai/what-happens-when-you-run-a-cuda-kernel)).

The open-gpu-doc QMD directory stops at Pascal. For Ada, Doubleword worked from headers in NVIDIA's open kernel modules and found the same field groups in the dump (grid, block, program offset, bank 0 address, release semaphore) at different offsets. Treat exact offsets as version-specific.

### Where the Parameters Go - Constant Bank 0

The arguments are not passed in registers. The driver copies them into constant bank 0 and puts that bank's address in the QMD's constant-buffer slot 0. In Doubleword's `sm_89` disassembly, `blockDim.x` is at `c[0x0][0x0]`, the stack base at `c[0x0][0x28]`, and the four arguments at `c[0x0][0x160]` through `c[0x0][0x178]` ([Doubleword](https://blog.doubleword.ai/what-happens-when-you-run-a-cuda-kernel)). The `0x160` offset is an ABI detail and changes between architectures; [[Constant Memory and the Constant Caches]] covers how the kernel then reads these values through the constant cache.

Three consequences:
- **Every launch copies its arguments.** Bigger argument blocks mean more bytes for the driver to write and the GPU to fetch. That is why parameter size shows up in launch latency (see the [[#Worked Example - Launch Latency vs Parameter Size|worked example]]).
- **The limit is 32,764 bytes** on Volta and newer since CUDA 12.1 with an R530+ driver, and 4,096 bytes before that or on older GPUs ([NVIDIA blog](https://developer.nvidia.com/blog/cuda-12-1-supports-large-kernel-parameters)).
- **Large parameters beat an extra copy.** Before 12.1, data past 4 KB went through `cudaMemcpyToSymbol` before each launch; passing it as a parameter instead cut an H100 test's application runtime by 28% (same source). For pass-by-reference access to a large parameter, mark it `__grid_constant__` ([[Constant Memory and the Constant Caches]]).

How the driver physically puts the argument bytes in place, inline in the pushbuffer like the QMD or by a separate write, is not documented. NVIDIA's Greg says launch latency grows by "about size/4 clock cycles" with parameter size, which fits the bytes being moved as 4-byte words by the front end; that reading is an inference, not something NVIDIA states ([NVIDIA forums](https://forums.developer.nvidia.com/t/any-way-to-measure-the-latency-of-a-kernel-launch/221413)).

### Submission and the Launch Queue

The methods (an inline QMD, constant-buffer setup, a semaphore release for completion) go into the stream's channel pushbuffer; the driver appends a GPFIFO entry pointing at them, updates `GP_PUT` and writes the doorbell ([[GPU Host Interface - Channels, Pushbuffers and Runlists]]). No system call is involved, which is why a launch can be 2 µs at all.

The pushbuffer is finite, so the CPU can only run so far ahead:
- **Launches block when the queue is full.** A 2014 forum report found launches turning synchronous at 1,024 queued kernels ([NVIDIA forums](https://forums.developer.nvidia.com/t/kernel-launches-blocking-when-1024-kernels-in-a-queue/33866)). In 2023 NVIDIA's Robert Crovella said the limit is not published, that capacity "varied widely with the mix of queued items, dropping to about 100", and njuffa suspected the depth is measured in bytes, so larger arguments mean fewer queued launches ([NVIDIA forums](https://forums.developer.nvidia.com/t/cuda-kernel-blocking-launch/246254)).
- **It is now tunable.** `CUDA_SCALE_LAUNCH_QUEUES` scales "the size of the launch command buffer" by 0.25x, 0.5x, 2x or 4x ([Environment Variables, CUDA 13.4](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/05-appendices/environment-variables.html)).
- **Streams share a few hardware queues.** `CUDA_DEVICE_MAX_CONNECTIONS` (1 to 32, default 8) sets how many compute and copy work queues a context gets. Streams mapped to the same queue can serialize, so NVIDIA recommends at least as many connections as active streams (same source; [[Streams, Events and Async Execution]]).

### On the GPU - From Doorbell to First Warp

```mermaid
sequenceDiagram
    participant App as Host thread
    participant Drv as libcuda
    participant PB as Pushbuffer (GPU-readable)
    participant FE as GPU Host / PBDMA
    participant CWD as Compute front end + CWD
    participant SM as SMs
    App->>Drv: launch kernel(args)
    Drv->>Drv: lazy load (first call only)
    Drv->>PB: args -> bank 0, inline QMD, release semaphore
    Drv->>FE: GP_PUT + doorbell (MMIO)
    Drv-->>App: return (about 2 µs on H100)
    FE->>PB: fetch methods
    FE->>CWD: launch QMD
    CWD->>SM: place blocks where they fit
    SM->>SM: fetch first instruction, run
    SM-->>CWD: last block retires
    CWD->>PB: write release semaphore (stream/event sees completion)
```

On the device side, the cost of a launch is fetching methods and the QMD, binding constant banks, distributing blocks and fetching the first instructions. Retired NVIDIA engineer njuffa attributes most of the device-side latency to "the time for required PCIe transactions, so hardware related", with the driver's share minor ([NVIDIA forums](https://forums.developer.nvidia.com/t/kernel-switch-latency-successive-kernels-switch-latency/309504)). Greg adds that the kernel's instruction count does not change launch latency, though it can lengthen the kernel through instruction-cache misses, and that shared-memory size has "a very small effect" ([NVIDIA forums](https://forums.developer.nvidia.com/t/any-way-to-measure-the-latency-of-a-kernel-launch/221413); [[Instruction Cache and Code Size on GPUs]]).

When the last block retires, the GPU writes the QMD's release semaphore. That memory write is what a later `cudaStreamWaitEvent` acquires on, and what the CPU polls in `cudaStreamSynchronize`, so a synchronize after every launch adds a full round trip ([[GPU Host Interface - Channels, Pushbuffers and Runlists]]).

### cudaLaunchKernelEx and Launch Attributes

The triple chevron has four knobs: grid, block, dynamic shared memory and stream. `cudaLaunchKernelEx` takes a `cudaLaunchConfig_t` with those four plus an array of `cudaLaunchAttribute` entries ([Programming Guide, CUDA 13.1](https://docs.nvidia.com/cuda/archive/13.1.0/cuda-programming-guide/03-advanced/advanced-host-programming.html)). As of CUDA 13.4 the attribute union has 17 members ([Runtime API, CUDA 13.4](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-runtime-api/unioncudaLaunchAttributeValue.html)):

| Attribute | What it controls | Note |
|---|---|---|
| `ClusterDimension`, `PreferredClusterDimension`, `ClusterSchedulingPolicyPreference`, `PortableClusterSizeMode` | [[Thread Block Clusters and Distributed Shared Memory|Cluster]] shape and policy; the preferred size (CC 10.0+) must be a multiple of the minimum | Cluster size can change per launch, unlike `__cluster_dims__` |
| `ProgrammaticStreamSerialization`, `ProgrammaticEvent` | [[Programmatic Dependent Launch]]: let this kernel start before the previous one finishes | The main latency attribute |
| `LaunchCompletionEvent` | An event that fires "when the last block launches", not when it finishes | Lets other work start once this grid is fully resident |
| `Cooperative` | Grid-wide sync guarantee, as `cudaLaunchCooperativeKernel` ([[Cooperative Groups]]) | |
| `Priority` | Execution priority of this kernel | Per launch, not per stream |
| `AccessPolicyWindow` | L2 persistence window for this launch | |
| `MemSyncDomain`, `MemSyncDomainMap` | Which memory-synchronization domain the kernel's fences cover | Keeps one kernel's fences from waiting on unrelated traffic |
| `PreferredSharedMemoryCarveout`, `SharedMemoryMode` | L1 versus shared-memory split, shared-memory mode | |
| `SynchronizationPolicy` | How the host waits on this stream's work | |
| `DeviceUpdatableKernelNode` | Makes the resulting [[CUDA Graphs|graph]] node updatable from the device | Used with [[CUDA Dynamic Parallelism and Device Graph Launch|device graph launch]] |
| `NvlinkUtilCentricScheduling` | Listed with no description in the 13.4 reference | |

```cpp
cudaLaunchAttribute attrs[2];
attrs[0].id = cudaLaunchAttributeProgrammaticStreamSerialization;
attrs[0].val.programmaticStreamSerializationAllowed = 1;
attrs[1].id = cudaLaunchAttributePriority;
attrs[1].val.priority = highestPriority;      // from cudaDeviceGetStreamPriorityRange

cudaLaunchConfig_t cfg = {};
cfg.gridDim = dim3(numBlocks);
cfg.blockDim = dim3(256);
cfg.dynamicSmemBytes = 0;
cfg.stream = stream;
cfg.attrs = attrs;
cfg.numAttrs = 2;

cudaLaunchKernelEx(&cfg, rmsnorm_kernel, d_x, d_w, d_y, hidden);
```

Line by line:
- `attrs[0]` turns on PDL for this launch, so it may begin while the previous kernel in `stream` is still running; the kernel itself must call `cudaGridDependencySynchronize()` before reading that kernel's output.
- `attrs[1]` raises this kernel's scheduling priority without making a separate high-priority stream.
- `cfg` carries the classic four launch settings plus the attribute array.
- `cudaLaunchKernelEx` is a variadic template: arguments follow the kernel and are packed exactly as with `<<< >>>`.

Together AI's 2,077 ns H100 figure for a plain launch was measured with `cudaLaunchKernelEx` itself ([Together AI](https://www.together.ai/blog/road-to-together-compiler)). NVIDIA does not publish what each attribute costs; most plausibly become QMD fields or a few extra methods, but that is an inference.

### One-Time Costs - Lazy Loading and Stack Growth

Two costs land on some launches and not others, which makes them easy to misread as jitter.

- **Lazy loading.** Since CUDA 12.3 (12.2 on Linux) the default `CUDA_MODULE_LOADING=LAZY` loads a kernel's code on its first call: "subsequent calls incur no extra overhead", while `EAGER` gives "higher startup time and GPU memory footprint" but predictable launch overhead ([Environment Variables](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/05-appendices/environment-variables.html)). NVIDIA warns that lazy loading moves module loading into whatever you time, that programs relying on two kernels running concurrently can deadlock if loading serializes them, and that apps which grab all memory at startup can fail to load modules later. `cudaFuncGetAttributes()` forces a kernel to load ahead of time ([Lazy Loading](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/lazy-loading.html); [[CUDA Binary Compatibility and Fatbins]]).
- **Stack growth.** By default the driver expands per-thread stack memory on demand at launch; `CUDA_DEVICE_DEFAULT_STACK_SIZE_MAX=1` pre-allocates the worst case at module load instead, moving that cost from launch to load ([Environment Variables](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/05-appendices/environment-variables.html); [[Register Pressure and Spilling]]).
- **Cold starts in general.** njuffa's advice on a 2026 thread: maximum values "often reflect cold start effects"; judge by minimum and median after warm-up ([NVIDIA forums](https://forums.developer.nvidia.com/t/assessing-the-impact-of-high-launch-latency-in-cuda-applications/359452)).

### Measuring Launch Overhead Yourself

The classic test times many launches of an empty kernel, with and without a synchronize after each ([NVIDIA forums](https://forums.developer.nvidia.com/t/any-way-to-measure-the-latency-of-a-kernel-launch/221413)).

```cpp
template <int N> struct Blob { char bytes[N]; };

template <int N>
__global__ void null_kernel(Blob<N>) {}

template <int N>
double us_per_launch(int iters, bool sync_each) {
    Blob<N> blob{};
    null_kernel<N><<<1, 1>>>(blob);           // warm-up: lazy load, stack setup
    cudaDeviceSynchronize();
    auto t0 = std::chrono::steady_clock::now();
    for (int i = 0; i < iters; ++i) {
        null_kernel<N><<<1, 1>>>(blob);
        if (sync_each) cudaDeviceSynchronize();
    }
    cudaDeviceSynchronize();
    auto t1 = std::chrono::steady_clock::now();
    return std::chrono::duration<double, std::micro>(t1 - t0).count() / iters;
}
```

Line by line:
- `Blob<N>` is an N-byte argument, so one template measures how parameter size changes the cost.
- The warm-up launch pays lazy loading and any one-time setup outside the timed loop.
- With `sync_each = false`, launches queue up and the loop measures **host launch overhead** (the GPU finishes null kernels faster than the CPU can issue them). Keep `iters` well under the queue depth, or the loop starts measuring queue drain.
- With `sync_each = true`, every iteration pays the full round trip: launch, run, completion semaphore, CPU wake-up.
- Dividing by `iters` gives microseconds per launch. Run it under Nsight Systems as well to see the API row and GPU row separately ([[Profiling with Nsight Compute and Nsight Systems]]; [[Benchmarking GPU Kernels Correctly]]).

### Worked Example - Launch Latency vs Parameter Size

Greg's rule of thumb: extra launch latency $\Delta t$ for $P$ bytes of parameters at clock frequency $f$ is

$$\Delta t \approx \frac{P/4}{f}$$

*In plain English: about one clock cycle per 4-byte word of arguments.* NVIDIA does not say which clock; the numbers below assume roughly 1.7 GHz, a typical boost clock.

| Case | $P$ | Cycles | $\Delta t$ at 1.7 GHz |
|---|---|---|---|
| Four pointers and an int (vector add) | 28 B | 7 | about 4 ns |
| About 1 KB of arguments | 1,024 B | 256 | about 0.15 µs |
| Old maximum | 4,096 B | 1,024 | about 0.6 µs |
| Current maximum | 32,764 B | 8,191 | about 4.8 µs |

Check against measurement. With about 1 KB of arguments, null-kernel launch time rose from 2.75 to 2.9 µs on an A40 (+0.15 µs, matching the rule), from 2.5 to 3.1 µs on a GTX 1080 Ti (+0.6 µs) and from 1.8 to 2.2 µs on an RTX 2080 Ti (+0.4 µs) ([NVIDIA forums](https://forums.developer.nvidia.com/t/any-way-to-measure-the-latency-of-a-kernel-launch/221413)). So the rule is the right order of magnitude, older GPUs pay more, and the last row is an extrapolation nobody has published a measurement for: a full 32 KB parameter block could roughly double a launch. Ordinary kernels with a handful of pointers pay nothing measurable.

### Worked Example - When the Host Becomes the Bottleneck

With asynchronous launches the CPU and GPU form a pipeline. If each kernel runs for $t_k$ and issuing it costs the host $t_h$, the GPU's busy fraction in steady state is

$$U \approx \frac{t_k}{\max(t_k,\ t_h)}$$

*In plain English: if the host takes longer to issue a kernel than the GPU takes to run it, the GPU waits for the host.* (Device-side gaps between kernels lower $U$ further; that part is what PDL attacks.)

- **Pure C++ launches, H100.** $t_h \approx 2.1$ µs ([Hazy Research](https://hazyresearch.stanford.edu/blog/2025-05-27-no-bubbles)). A 15 µs kernel: $U \approx 15/15 = 100\%$, host has slack. A 1.5 µs kernel: $U \approx 1.5/2.1 \approx 71\%$.
- **Through PyTorch eager, H100.** ATen dispatch $t_h \approx 37$ µs for a 15 µs down-projection ([Together AI](https://www.together.ai/blog/road-to-together-compiler)): $U \approx 15/37 \approx 41\%$ for that operation.
- **A whole decode step.** Chen's Qwen-2.5-7B step on H100 ran about 283 kernels, and CUDA Graphs removed about 3.05 ms of host time: $3.05\ \text{ms} / 283 \approx 10.8$ µs of host overhead per kernel, five times the driver's own 2 µs. The paper notes that this figure includes stream events, Python and C++ dispatch and allocator work, not only launches ([Chen, May 2026](https://arxiv.org/pdf/2605.30571v1)).

The lesson: when launch overhead is a problem, measure where the host time goes before blaming the driver ([[LLM Serving Frontend Overheads on the Host]]).

### Why CUDA Graphs and PDL Cut It

| Mechanism | Which cost it removes | How |
|---|---|---|
| [[CUDA Graphs]] | Host launch overhead, and some device-side setup | Validation, QMD building and argument packing happen once at instantiation; replay submits prebuilt work. Straight-line graphs launch in near-constant time on Ampere+ since CUDA 12.6 |
| [[Programmatic Dependent Launch]] | Dependent launch latency | The next kernel's blocks are launched while the previous kernel is finishing; they wait in-kernel with `cudaGridDependencySynchronize()` instead of at the stream boundary |
| [[Kernel Fusion]] / [[Megakernels]] | All three, by removing launches | One kernel does the work of many; boundaries become in-kernel syncs |
| [[CUDA Dynamic Parallelism and Device Graph Launch|Device graph launch]] | Host round trip for data-dependent work | The GPU launches the next graph itself |

The QMD's own `DEPENDENT_QMD_POINTER` field shows the hardware has long been able to schedule one descriptor after another without the host; NVIDIA does not document which of these features use it.

## ***Where It Is Now***
---
*As of December 2026, a plain launch costs about 2 µs of host time on H100 and 2.5 µs on B200, Graphs halve that, and Graphs plus PDL bring a kernel boundary to about 650 ns, the same as a megakernel's grid sync. The remaining fights are framework dispatch and special environments such as confidential computing.*

```mermaid
xychart-beta
    title "Launch and sync cost, Together AI Nov 2026 (ns, first bar H100, second B200)"
    x-axis ["cudaLaunchKernelEx", "CUDA Graph", "Coop grid.sync", "PDL"]
    y-axis "Nanoseconds" 0 --> 2600
    bar [2077, 1051, 1043, 731]
    bar [2496, 915, 1281, 814]
```

- **Current numbers (Nov 2026).** Together AI measured, on H100 and B200: plain `cudaLaunchKernelEx` 2,077 / 2,496 ns; CUDA Graph 1,051 / 915 ns; PDL 731 / 814 ns; cooperative `grid.sync()` 1,043 / 1,281 ns. Measured from the end of one kernel to after the sync, a Graph-plus-PDL boundary cost 645 ns on H100 and 642 ns on B200, against 646 and 795 ns for a megakernel grid sync. Its compiler ended up with Inductor plus Graphs plus fine-grained PDL at 975 tokens/s on Llama-1B, against 990 for the megakernel ([Together AI, Nov 2026](https://www.together.ai/blog/road-to-together-compiler); [[Megakernels]]).
- **B200 launches are slower than H100 launches.** The plain launch is about 20% slower on B200 (2,496 vs 2,077 ns), while graph replay is faster (915 vs 1,051 ns), so the gap between eager and graphed launching widened on Blackwell (same source).
- **Libraries are adopting PDL.** cuBLAS 13.0 Update 1 added PDL to some kernels, "decreasing kernel launch latencies when executed alongside other PDL kernels" ([CUDA release notes](https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html)); a known issue through CUDA 13.4 Update 1 notes some cuBLAS GEMMs on CC 10.x and 12.x read device alpha and beta pointers before `cudaGridDependencySynchronize()` (same source). See [[Programmatic Dependent Launch]] for adoption across CUTLASS, FlashInfer and SGLang.
- **Confidential computing multiplies launch cost.** On B300 with CC mode on (driver 595.71.05, CUDA 13.0.88, Intel TDX guests), a pipelined launch went from 7.4 to 26 µs (3.5x) and launch-plus-wait from 14 to 55 µs (3.9x); Hopper's slowdown was about 2.0 to 2.6x. Tinfoil found most of the cost "not coming from the encryption itself, but the setup before the encryption", with the bounce buffer that commands and data pass through as the main source. CUDA Graphs avoid most of it ([Tinfoil, Jun 2026](https://tinfoil.sh/blog/2026-06-23-confidential-computing-overhead); [[Confidential Computing]]).
- **Windows and WDDM still matter.** Launch overhead under WDDM was over 10 µs in njuffa's older tests, and in a Feb 2026 thread, unusually high launch latencies on asynchronous copies in a Windows image-processing app went away after switching the GPU from WDDM to TCC mode ([NVIDIA forums](https://forums.developer.nvidia.com/t/any-way-to-measure-the-latency-of-a-kernel-launch/221413); [NVIDIA forums, 2026](https://forums.developer.nvidia.com/t/assessing-the-impact-of-high-launch-latency-in-cuda-applications/359452)).
- **The driver internals are becoming legible.** Doubleword's June 2026 walkthrough traced a launch from `nvcc` to completion with `strace`, an `LD_PRELOAD` shim on the pushbuffer mapping and a device-side peek kernel, on driver 590.48.01 ([Doubleword](https://blog.doubleword.ai/what-happens-when-you-run-a-cuda-kernel)); together with NVIDIA's open kernel module headers this is the best public picture of what a launch writes.

## ***Trade-offs & Open Problems***
---
*Every way of cutting launch cost trades flexibility for speed: graphs need static shapes, PDL needs careful trigger placement, fusion needs a compiler. And the biggest cost is often above the driver, where CUDA cannot help.*

- **Graphs trade dynamism for speed.** Shapes and pointers are baked in at capture; changing them means updating or re-instantiating the graph, and frameworks copy inputs into static buffers, which can take up to 24% of graph execution time in PyTorch workloads ([[CUDA Graphs]]).
- **Big parameters are convenient but not free.** Passing a 32 KB struct by value saves a separate copy but adds to every launch and, if the queue depth is counted in bytes, lets fewer launches queue. For data that rarely changes, a device buffer or `__constant__` symbol updated only when it changes is cheaper.
- **Undocumented limits.** The launch-queue depth, the exact cost of each attribute, and current QMD layouts are not published; numbers in this note come from microbenchmarks that can shift with each driver ([NVIDIA forums](https://forums.developer.nvidia.com/t/cuda-kernel-blocking-launch/246254)).
- **Lazy loading versus predictability.** The default saves startup time and memory but puts load cost and possible serialization into the first launch of each kernel; latency-critical services either warm up every kernel or run `EAGER`.
- **The framework is the bottleneck.** A 37 µs dispatch for a 15 µs kernel is not a driver problem. Graph capture, C++ runtimes and compilers that emit fewer, larger kernels are the levers ([[LLM Serving Frontend Overheads on the Host]]; [[Kernel Fusion]]).
- **Measurement is easy to get wrong.** Synchronizing after each launch, timing the first call, or profiling with tracing that inflates short events all distort the number; Nsight Systems' own overhead is typically under a microsecond per event, which is not small next to a 2 µs launch ([NVIDIA, 2020](https://developer.nvidia.com/blog/understanding-the-visualization-of-overhead-and-latency-in-nsight-systems)).
- **Open question: how low can a boundary go?** At about 650 ns, Graph-plus-PDL and megakernel syncs cost the same on H100 ([Together AI](https://www.together.ai/blog/road-to-together-compiler)). Whether the next step is hardware (descriptor chaining exposed to software) or more GPU-resident scheduling ([[GPU-Resident Control Loops]]) is unsettled.

## ***Resources***
---
*Start with Doubleword for the full path, the NVIDIA forum threads for numbers and the reasons behind them, and Together AI for the current state of the art.*

- [What happens when you run a CUDA kernel](https://blog.doubleword.ai/what-happens-when-you-run-a-cuda-kernel): Fergus Finn, Doubleword, Jun 2026. End-to-end trace of one launch on an RTX 4090: host stub, constant bank 0 offsets, inline QMD in the pushbuffer, doorbell.
- [NVIDIA QMD headers (Kepler to Pascal)](https://download.nvidia.com/open-gpu-doc/qmd/1): official field layout of the compute launch descriptor, e.g. [clc1c0qmd.h](https://download.nvidia.com/open-gpu-doc/qmd/1/clc1c0qmd.h).
- [Driver API: Execution Control](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-driver-api/group__CUDA__EXEC.html): `cuLaunchKernel`, `kernelParams` vs `extra`.
- [cudaLaunchAttributeValue (CUDA 13.4)](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-runtime-api/unioncudaLaunchAttributeValue.html) and [Advanced host programming](https://docs.nvidia.com/cuda/archive/13.1.0/cuda-programming-guide/03-advanced/advanced-host-programming.html): the launch attributes.
- [Lazy Loading](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/04-special-topics/lazy-loading.html) and [Environment Variables](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-programming-guide/05-appendices/environment-variables.html): `CUDA_MODULE_LOADING`, `CUDA_SCALE_LAUNCH_QUEUES`, `CUDA_DEVICE_MAX_CONNECTIONS`.
- [CUDA 12.1 Supports Large Kernel Parameters](https://developer.nvidia.com/blog/cuda-12-1-supports-large-kernel-parameters): the 32,764-byte limit and its requirements.
- [Any way to measure the latency of a kernel launch?](https://forums.developer.nvidia.com/t/any-way-to-measure-the-latency-of-a-kernel-launch/221413) and [Successive kernels switch latency](https://forums.developer.nvidia.com/t/kernel-switch-latency-successive-kernels-switch-latency/309504): measurements and NVIDIA engineers' explanations, including the size/4 rule.
- [Launch queue blocking (2014)](https://forums.developer.nvidia.com/t/kernel-launches-blocking-when-1024-kernels-in-a-queue/33866) and [(2023)](https://forums.developer.nvidia.com/t/cuda-kernel-blocking-launch/246254): queue depth in practice.
- [Understanding the Visualization of Overhead and Latency in Nsight Systems](https://developer.nvidia.com/blog/understanding-the-visualization-of-overhead-and-latency-in-nsight-systems): NVIDIA, 2020. Definitions of launch latency and overhead.
- [Understanding the Overheads of Launching CUDA Kernels](https://www.hpcs.cs.tsukuba.ac.jp/icpp2019/data/posters/Poster17-abst.pdf): Zhang, Wahib, Matsuoka, ICPP 2019 poster.
- [The road to Together Compiler](https://www.together.ai/blog/road-to-together-compiler): Together AI, Nov 2026. Launch, Graph, PDL and grid-sync costs on H100 and B200.
- [Look Ma, No Bubbles!](https://hazyresearch.stanford.edu/blog/2025-05-27-no-bubbles): Hazy Research, May 2025. Launch cost in Llama-1B decode.
- [Memory-Bound but Not Bandwidth-Limited](https://arxiv.org/pdf/2605.30571v1): Chen, May 2026. CUDA Graphs A/B on H100 and L4 batch-1 decode.
- [How does NVIDIA Confidential Computing impact inference and training performance?](https://tinfoil.sh/blog/2026-06-23-confidential-computing-overhead): Tinfoil, Jun 2026. Launch cost under CC on Hopper and Blackwell.

## ***Related Notes***
---
*A launch touches the command path below it, the constant cache inside the kernel, and every technique for having fewer or cheaper launches.*

- [[GPU Host Interface - Channels, Pushbuffers and Runlists]] — The channel, pushbuffer and doorbell a launch writes into.
- [[Constant Memory and the Constant Caches]] — Constant bank 0, where arguments live, and `__grid_constant__`.
- [[CUDA Graphs]] — Paying launch setup once and replaying it.
- [[Programmatic Dependent Launch]] — Hiding the gap between dependent kernels.
- [[Streams, Events and Async Execution]] — Streams, hardware queues and completion events.
- [[Kernel Fusion]] — Fewer kernels, fewer launches.
- [[Megakernels]] — One launch for a whole forward pass, and why Graphs plus PDL now match it.
- [[Persistent Kernels and Stream-K]] — Keeping blocks resident instead of relaunching.
- [[CUDA Dynamic Parallelism and Device Graph Launch]] — Launches from the GPU.
- [[GPU-Resident Control Loops]] — Moving the scheduling loop onto the GPU.
- [[Cooperative Groups]] — Cooperative launch and grid sync.
- [[Thread Block Clusters and Distributed Shared Memory]] — Cluster launch attributes.
- [[Green Contexts and SM Partitioning]] — The QMD's SM mask, exposed officially.
- [[CUDA Binary Compatibility and Fatbins]] — What lazy loading loads and when PTX is JIT-compiled.
- [[LLM Serving Frontend Overheads on the Host]] — The host costs above the driver.
- [[Profiling with Nsight Compute and Nsight Systems]] — Seeing launch overhead and latency on a timeline.
- [[Benchmarking GPU Kernels Correctly]] — Keeping launch overhead out of kernel timings.
- [[Occupancy and Latency Hiding]] — What the work distributor checks when placing blocks.
- [[Instruction Cache and Code Size on GPUs]] — Why code size affects duration but not launch latency.
- [[Confidential Computing]] — Why encrypted guests make launches slower.
