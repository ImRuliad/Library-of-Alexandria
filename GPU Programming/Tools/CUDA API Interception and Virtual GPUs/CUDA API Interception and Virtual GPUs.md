---
tags:
  - gpu-programming
  - cuda
  - tools
  - virtualization
  - api-interception
  - api-remoting
  - emulation
  - multi-tenancy
aliases:
  - CUDA API Interception
  - CUDA API Remoting
  - Remote GPUs
  - Virtual GPUs
  - GPU-Free Emulation
  - LD_PRELOAD CUDA Shims
status: complete
sources:
  - https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/driver-entry-point-access.html
  - https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/nvcc.html
  - https://docs.nvidia.com/cuda/archive/13.3.0/cuda-compiler-driver-nvcc/contents.html
  - https://docs.nvidia.com/cuda/cuda-driver-api/cuda_driver_api/group__CUDA__DRIVER__ENTRY__POINT.html
  - https://docs.nvidia.com/cuda/developer-preview/13.4/cuda-driver-api/cuda_driver_api/cuda_8h_source.html
  - https://docs.vllm.ai/en/stable/design/cuda_graphs/
  - https://forums.developer.nvidia.com/t/how-to-hook-cuda-runtime-api-in-cuda-11-4/190050
  - https://forums.developer.nvidia.com/t/cugetexporttable-explanation/259109
  - https://github.com/NVIDIA/nccl/blob/master/src/misc/cudawrap.cc
  - https://github.com/fatlipp/CUinterwarp
  - https://github.com/halfcrazy/HAMi-core
  - https://raw.githubusercontent.com/Project-HAMi/HAMi/master/README.md
  - https://itnext.io/hami-on-a-t4-hard-memory-limits-soft-compute-5660c4691515
  - https://arxiv.org/html/2512.22125v1
  - https://www.hpca.uji.es/rcuda
  - https://events.cels.anl.gov/ross/2023/slides/ross2023-kroening.pdf
  - https://arxiv.org/html/2401.13354v1
  - https://www.thundercompute.com/blog/how-thunder-compute-works-gpu-over-tcp
  - https://arxiv.org/pdf/2503.20191
  - https://arxiv.org/html/2505.01616v3
  - https://www.usenix.org/conference/nsdi26/presentation/qin
  - https://arxiv.org/html/2601.00397v1
  - https://nvidia.github.io/k8s-test-infra/guides/hami/
  - https://docs.nvidia.com/nvcf/fake-gpu-operator
  - https://pypi.org/project/cuda-mock/
  - https://phoronix.com/news/zluda-cuda-13.1-compatibility
  - https://phoronix.com/news/ZLUDA-6-Released
  - https://docs.nvidia.com/vgpu/latest/whats-new-vgpu/release-notes.html
  - https://docs.nvidia.com/ai-enterprise/release-7/7.2/infra-software/vgpu.html
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Layers a CUDA Call Passes Through|The Layers a CUDA Call Passes Through]]
    - [[#How LD_PRELOAD Interposition Works|How LD_PRELOAD Interposition Works]]
    - [[#Four Things People Build on Interception|Four Things People Build on Interception]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Choosing the Layer to Intercept|Choosing the Layer to Intercept]]
    - [[#Why Wrapping Symbols Stopped Being Enough - cuGetProcAddress|Why Wrapping Symbols Stopped Being Enough - cuGetProcAddress]]
    - [[#A Minimal Driver Shim|A Minimal Driver Shim]]
    - [[#Enforcing Limits - HAMi-core|Enforcing Limits - HAMi-core]]
    - [[#Worked Example: What a 3840 MiB Limit Really Holds|Worked Example: What a 3840 MiB Limit Really Holds]]
    - [[#Remote GPUs - API Remoting|Remote GPUs - API Remoting]]
    - [[#Worked Example: The Cost of Remoting a Decode Step|Worked Example: The Cost of Remoting a Decode Step]]
    - [[#Virtual Devices With No GPU - Maya, Phantora and Revati|Virtual Devices With No GPU - Maya, Phantora and Revati]]
    - [[#GPU-Free CI - What You Can and Cannot Test|GPU-Free CI - What You Can and Cannot Test]]
    - [[#What Breaks|What Breaks]]
    - [[#The Other Meaning of Virtual GPU - Hypervisor vGPU|The Other Meaning of Virtual GPU - Hypervisor vGPU]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Every CUDA program reaches the GPU through a few shared libraries, so a library slipped in ahead of them can watch, limit, forward or fake every call without changing the program. That one trick underlies GPU sharing in Kubernetes, remote GPUs over the network, and GPU-free emulators that run real vLLM on a laptop.*

- **The mechanism.** A shim library is loaded before NVIDIA's (usually with `LD_PRELOAD`, sometimes `/etc/ld.so.preload` or by patching the linker tables) and defines CUDA functions with the same names. The program calls the shim; the shim does its work and, if it wants, calls the real function ([[Executable Loading and Dynamic Linking]]).
- **Where it hooks.** Four layers: the framework (PyTorch operators), the CUDA runtime (`libcudart`), the CUDA driver (`libcuda`), or the kernel driver and hypervisor. Most production shims hook the **driver**, because cuBLAS, NCCL and the runtime itself all end there ([HAMi-core](https://github.com/halfcrazy/HAMi-core); [[Software GPU Schedulers for Multi-Tenant Inference]]).
- **The catch since CUDA 11.3.** The runtime and libraries no longer look up driver functions by symbol name; they ask the driver for function pointers through `cuGetProcAddress` and `cudaGetDriverEntryPointByVersion`. A shim that only defines `cuMemAlloc_v2` sees nothing from such callers, so modern shims also hook the entry-point lookup (and often `dlsym`) ([NVIDIA forum, 2021-2022](https://forums.developer.nvidia.com/t/how-to-hook-cuda-runtime-api-in-cuda-11-4/190050); [NCCL `cudawrap.cc`](https://github.com/NVIDIA/nccl/blob/master/src/misc/cudawrap.cc)).
- **Four uses.**
    - *Limit:* HAMi-core gives each container a hard memory cap and a soft compute share on a shared GPU.
    - *Forward:* rCUDA, Cricket and Thunder Compute send the calls to a GPU on another machine.
    - *Fake:* Maya, Phantora and Revati present GPUs that do not exist and replace kernels with predicted durations, so real training and serving code runs on CPUs.
    - *Trace:* CUPTI-based profilers and NVBit load through the supported `CUDA_INJECTION64_PATH` hook instead ([[Binary Instrumentation with NVBit]]).
- **Now (Dec 2026).** HAMi is a CNCF Incubating project; on a T4 its memory cap is hard but its compute cap is a time budget, not a partition ([ITNEXT, Nov 2026](https://itnext.io/hami-on-a-t4-hard-memory-limits-soft-compute-5660c4691515)). Remote GPUs are sold commercially at "within ~10% of native" for AI work ([Thunder Compute, Jun 2026](https://www.thundercompute.com/blog/how-thunder-compute-works-gpu-over-tcp)). Emulators run unmodified vLLM and SGLang 5 to 17× faster than real GPUs with under 5% error ([Revati](https://arxiv.org/html/2601.00397v1)).
- **What breaks.** Anything that reaches the GPU without a hookable call: undocumented driver export tables, kernels launched from inside closed libraries via pointers you never saw, [[CUDA Graphs]] replayed with one call, [[Unified Memory]] page faults, NCCL's own transports, and code that reads tensor values to decide what to do next.

## ***The Problem***
---
*A GPU is driven by a closed driver that applications call directly. Anyone who wants to share it, move it, meter it or pretend to have one has no source to change, so they change what the application links against instead.*

Five pressures drive people to put something between a CUDA program and the GPU:

| Pressure | What they want | Why the program can't just be changed |
|---|---|---|
| **Sharing** | Ten notebooks or small models on one 80 GB GPU, each with its own memory cap | Frameworks grab memory greedily; the users don't control their code ([HAMi on a T4](https://itnext.io/hami-on-a-t4-hard-memory-limits-soft-compute-5660c4691515)) |
| **Pooling** | CPU-only VMs that borrow a GPU from elsewhere when they need one | GPUs sit idle in fixed boxes; a provider can serve about 1.8× more users by attaching them over the network ([Thunder Compute](https://www.thundercompute.com/blog/how-thunder-compute-works-gpu-over-tcp)) |
| **Scheduling** | Hold back best-effort kernels when a latency-critical request arrives | The driver queues are first-in first-out and invisible ([[Software GPU Schedulers for Multi-Tenant Inference]]) |
| **Planning without hardware** | Try 100 serving configurations without renting 64 GPUs for weeks | Revati's authors put that at 12,800 to 25,600 GPU-hours ([Revati](https://arxiv.org/html/2601.00397v1); [[LLM Inference Performance Simulators]]) |
| **Testing without hardware** | CI for a serving engine or a Kubernetes GPU stack on plain CPU runners | GPU runners are scarce and expensive; most bugs are in control logic, not kernels |

All five want the same thing: control over the calls without the application's cooperation. On Linux the dynamic linker already offers it.

## ***Foundations***
---
*Three ideas carry the whole topic: the stack of libraries a CUDA call travels through, how the dynamic linker lets one library stand in front of another, and the handful of things people do once they are in front.*

### The Layers a CUDA Call Passes Through

```mermaid
flowchart TB
    A["Application: PyTorch, vLLM, your binary"] --> B["Libraries: cuBLAS, cuDNN, NCCL, Triton launcher"]
    A --> C["CUDA runtime: libcudart (static by default, or shared)"]
    B --> C
    B -->|"cudaGetDriverEntryPointByVersion"| D
    C -->|"loads driver, asks for function pointers"| D["CUDA driver: libcuda.so"]
    D -->|"ioctl on /dev/nvidia*"| E["Kernel driver: nvidia.ko"]
    E --> F["GPU"]
    H1["Framework hooks: Phantora tracer, Orion"] -.-> A
    H2["Runtime and library symbols: Maya, rCUDA"] -.-> C
    H3["Driver API hooks: HAMi-core, Cricket, Berth, Thunder Compute"] -.-> D
    H4["Hypervisor: NVIDIA vGPU, MIG-backed vGPU"] -.-> E
```

- **Runtime API** (`cudaMalloc`, `cudaLaunchKernel`): the friendly layer most code uses. `nvcc` links it **statically by default**; `--cudart=shared` selects `libcudart.so` ([CUDA Programming Guide, nvcc](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/nvcc.html)). A static runtime has no runtime symbols left to interpose, which is the first reason shims moved down a layer.
- **Driver API** (`cuMemAlloc_v2`, `cuLaunchKernel`): one shared library, `libcuda.so`, installed with the driver, not the toolkit. Everything ends here, including the static runtime, which loads it at run time; that is why a statically linked binary shows no `libcuda` dependency in `ldd` ([Robert Crovella, NVIDIA forum, Sep 2021](https://forums.developer.nvidia.com/t/how-to-hook-cuda-runtime-api-in-cuda-11-4/190050)).
- **Versioned symbols.** Driver functions carry `_v2`, `_v3` suffixes when their signature changes, and per-thread-default-stream variants end in `_ptsz` or `_ptds` ([Driver Entry Point Access](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/driver-entry-point-access.html)). A shim has to cover every variant a caller might use.
- **Below the driver**: `ioctl`s on `/dev/nvidia*`, undocumented. The container toolkit mounts exactly these files and libraries into containers ([[Deploying CUDA in Containers and Clusters]]); kernel launches themselves are writes into GPU-visible queues that no library call sees ([[Kernel Launch Internals and Launch Overhead]], [[GPU Host Interface - Channels, Pushbuffers and Runlists]]).

### How LD_PRELOAD Interposition Works

The glibc loader searches libraries in a fixed order and the **first definition of a symbol wins**. `LD_PRELOAD` (then `/etc/ld.so.preload`) puts libraries at the front of that order, which is how memory debuggers and every CUDA shim get in ([[Executable Loading and Dynamic Linking]]). Inside its wrapper, the shim finds the real function with `dlsym(RTLD_NEXT, "name")`, which means "the next definition after me".

Two limits matter for CUDA:

1. **Only calls that go through the global symbol lookup can be caught.** A call compiled into the same binary (static `libcudart`), or a pointer looked up with `dlsym(handle, ...)` on a specific library handle, never consults the preload.
2. **Secure-execution mode strips `LD_PRELOAD`** for set-user-ID programs ([[Executable Loading and Dynamic Linking]]). The flip side is risk: a preload runs with the process's full power, which is how the NVIDIAScape container escape worked when an image set `LD_PRELOAD` that a privileged hook inherited ([[Deploying CUDA in Containers and Clusters]]).

### Four Things People Build on Interception

| Goal | What the shim does with each call | Needs a real GPU locally? | Examples |
|---|---|---|---|
| **Limit** | Counts memory, refuses past a cap, throttles launches | Yes | HAMi-core, BUD-FCSP |
| **Schedule** | Queues launches per tenant, releases them by priority | Yes | TGS, LithOS, Berth ([[Software GPU Schedulers for Multi-Tenant Inference]]) |
| **Forward (remote)** | Serializes the call, runs it on another machine, returns the result | No (needs one somewhere) | rCUDA, Cricket, Thunder Compute |
| **Fake (emulate)** | Answers device queries, tracks memory, turns kernels into predicted delays | No | Maya, Phantora, Revati |
| **Observe** | Logs or times each call | Yes | CUPTI tracers, NVBit, cuda-mock |

Observing has a supported door: setting `CUDA_INJECTION64_PATH` makes the CUDA stack load a tool library when CUDA initializes, the hook CUPTI tracers and NVBit use ([[Binary Instrumentation with NVBit]]). The other four goals use preload shims because they must change what the call does, not just see it.

## ***How We Got Here***
---
*Interception began as a way to borrow GPUs over InfiniBand in HPC clusters, became the standard way to slice GPUs in Kubernetes, had to be reworked when CUDA 11.3 changed how driver functions are found, and in 2025-2026 became the base of GPU-free emulators for LLM systems.*

```mermaid
timeline
    title CUDA API interception
    HPC remoting : rCUDA client and server, TCP and InfiniBand (developed with UPV until Jan 2015)
    2020 : Cricket, ONC RPC remoting (Eiling, Lankes, Monti)
    2021 : CUDA 11.3 adds cuGetProcAddress : old LD_PRELOAD driver shims go blind
    2023 : Cricket in unikernels (ROSS 2023)
    2024 : Network requirements for API remoting (SJTU, Jan)
    2025 : Maya (Mar) and Phantora (May) emulate GPUs for training : GPU-Virt-Bench (Dec)
    2026 : Revati emulates serving (Jan) : ZLUDA v6 loses funding (Jun) : HAMi 2.11 measured on a T4 (Nov)
```

- **API remoting for clusters.** rCUDA is a client-server middleware whose client is "a transparent replacement for the native CUDA libraries", exposing the runtime and driver APIs plus cuBLAS, cuFFT, cuRAND and cuSPARSE, over "highly optimized TCP and low-level InfiniBand pipelined communications"; it was developed at Universitat Jaume I jointly with UPV until January 2015 ([rCUDA](https://www.hpca.uji.es/rcuda)). The goal was higher accelerator utilization across a cluster.
- **Open remoting.** Cricket (RWTH Aachen) moves "the proprietary, device-dependent code into a separate process" and talks to it over ONC RPC; in 2023 its authors wrote a Rust RPC client so unikernels could use remote GPUs, finding "RPC based GPU access is feasible" but bandwidth-limited ([ROSS 2023 slides](https://events.cels.anl.gov/ross/2023/slides/ross2023-kroening.pdf)).
- **The 11.3 break.** Users reported in 2021 that preload hooks worked on binaries built with CUDA 10.0 but not 11.4, and that `LD_DEBUG=symbols` showed no driver symbol lookups at all for the newer build. The diagnosis: CUDA 11.3 added `cuGetProcAddress`, and other driver symbols are no longer looked up by name, so a shim must hook `cuGetProcAddress` and return its own pointers ([NVIDIA forum](https://forums.developer.nvidia.com/t/how-to-hook-cuda-runtime-api-in-cuda-11-4/190050)).
- **Kubernetes slicing.** HAMi built `libvgpu.so`, which works "by Hijacking the API-call between CUDA-Runtime(libcudart.so) and CUDA-Driver(libcuda.so)" ([HAMi-core](https://github.com/halfcrazy/HAMi-core)), and is now a CNCF Incubating project ([HAMi README](https://raw.githubusercontent.com/Project-HAMi/HAMi/master/README.md)).
- **Remoting meets AI.** An SJTU study in January 2024 measured what network a remoted AI workload needs (below), turning remoting from a curiosity into a sizing exercise ([Wang et al.](https://arxiv.org/html/2401.13354v1)).
- **Emulation for planning.** Georgia Tech's Maya (Mar 2025) used `LD_PRELOAD` to replace the runtime, driver, cuBLAS, cuDNN and NCCL so training jobs run with no GPU ([Maya](https://arxiv.org/pdf/2503.20191)); Phantora (NSDI 2026) did the same with a replaced runtime and NCCL plus a network simulator ([Phantora](https://arxiv.org/html/2505.01616v3)); Revati (Jan 2026) carried the idea to LLM serving with a shared virtual clock ([Revati](https://arxiv.org/html/2601.00397v1)).

## ***How It Works***
---
*The hard part is not writing a wrapper; it is catching every path by which a call can reach the driver, deciding what a faked or forwarded call must return, and knowing which state you can never see.*

### Choosing the Layer to Intercept

| Layer | Sees | Misses | Who uses it |
|---|---|---|---|
| **Framework** (PyTorch dispatcher) | Operator names and tensor shapes | Anything outside the framework; custom CUDA extensions | Phantora's tracer (about 500 lines of C++), Orion ([Phantora](https://arxiv.org/html/2505.01616v3)) |
| **Runtime and libraries** (`cudart`, cuBLAS, NCCL symbols) | High-level calls with meaning (`cublasGemmEx` has M, N, K) | Static `cudart`; calls libraries make internally | Maya, rCUDA ([Maya](https://arxiv.org/pdf/2503.20191)) |
| **Driver** (`libcuda`) | Every allocation and launch, whoever made it | Meaning: a launch is a function handle and a pointer array, not "attention with batch 32" | HAMi-core, Cricket, Berth, Thunder Compute |
| **Kernel driver / hypervisor** | Everything, enforced by hardware | Needs vendor support; no per-call semantics | NVIDIA vGPU |

Phantora's authors make the trade-off concrete: they rejected hooking `cudaLaunchKernel` because it "only exposes parameter pointers, not tensor shapes", and a timing model needs shapes ([Phantora](https://arxiv.org/html/2505.01616v3)). Schedulers make the opposite choice: Berth found that a wrapper around `cudaLaunchKernel` misses launches made inside cuBLAS and cuDNN, so it hooks the driver's launch path ([[Software GPU Schedulers for Multi-Tenant Inference]]). **Enforcement wants the lowest layer; modeling wants the highest.**

### Why Wrapping Symbols Stopped Being Enough - cuGetProcAddress

Since CUDA 11.3 the driver exposes `cuGetProcAddress`, described as analogous to `dlsym`: give it a name like `"cuMemAlloc"` and a CUDA version, and it returns a pointer to the matching versioned implementation ([Driver Entry Point Access](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/driver-entry-point-access.html)). The runtime equivalent is `cudaGetDriverEntryPointByVersion`. Callers use them to pick the right `_v2`/`_ptsz` variant and to use new driver features from older toolkits.

NCCL is a clear example. Its `cudawrap.cc` fills function pointers like `pfn_cuMemCreate` with a `LOAD_SYM` macro that calls `cudaGetDriverEntryPointByVersion` on CUDA 13 runtimes and `cudaGetDriverEntryPoint` on CUDA 12, with a comment saying the driver functions are "loaded with cuGetProcAddress for versioning" ([NCCL source](https://github.com/NVIDIA/nccl/blob/master/src/misc/cudawrap.cc)). A shim that only defines `cuMemCreate` never sees NCCL's allocations.

So a shim that wants coverage must sit on **three doors**:

1. The exported symbols (`cuMemAlloc_v2`, `cuLaunchKernel`, ...) for old-style callers.
2. `cuGetProcAddress` (and the runtime entry-point calls), swapping its own functions into the pointers handed back. A known trap: the hook loops if it resolves the real `cuGetProcAddress` through itself ([NVIDIA forum, Jun 2022](https://forums.developer.nvidia.com/t/how-to-hook-cuda-runtime-api-in-cuda-11-4/190050)).
3. `dlsym` itself, because a runtime that opens `libcuda` with `dlopen` and looks up symbols on that handle never consults the preload. GPU-Virt-Bench describes HAMi-core as intercepting driver and NVML calls "via dlsym hooks" ([GPU-Virt-Bench](https://arxiv.org/html/2512.22125v1)). Others patch the linker's tables directly: cuda-mock modifies the PLT so it needs no recompilation of PyTorch or Paddle ([cuda-mock](https://pypi.org/project/cuda-mock/)), and a 2023 forum post proposes runtime GOT patching ([NVIDIA forum](https://forums.developer.nvidia.com/t/how-to-hook-cuda-runtime-api-in-cuda-11-4/190050)).

### A Minimal Driver Shim

A sketch that caps device memory at 4 GiB and covers doors 1 and 2 (not tested; real shims also hook `dlsym`, frees, `cuMemCreate`, the async allocators and every versioned name):

```c
// shim.c  -- gcc -shared -fPIC shim.c -o libshim.so -ldl
#define _GNU_SOURCE
#include <dlfcn.h>
#include <string.h>
#include <cuda.h>

static size_t used, limit = 4ull << 30;                 // 4 GiB budget
typedef CUresult (*alloc_fn)(CUdeviceptr *, size_t);
static alloc_fn real_alloc;

static CUresult my_alloc(CUdeviceptr *p, size_t n) {
  if (used + n > limit) return CUDA_ERROR_OUT_OF_MEMORY;  // refuse past budget
  CUresult r = real_alloc(p, n);
  if (r == CUDA_SUCCESS) used += n;
  return r;
}

// Door 1: callers that call the exported symbol
CUresult cuMemAlloc_v2(CUdeviceptr *p, size_t n) {
  if (!real_alloc) real_alloc = (alloc_fn)dlsym(RTLD_NEXT, "cuMemAlloc_v2");
  return my_alloc(p, n);
}

// Door 2: callers that ask the driver for a pointer (cudart >= 11.3, NCCL)
typedef CUresult (*gpa_fn)(const char *, void **, int, cuuint64_t,
                           CUdriverProcAddressQueryResult *);
CUresult cuGetProcAddress_v2(const char *sym, void **pfn, int ver,
                             cuuint64_t flags, CUdriverProcAddressQueryResult *st) {
  static gpa_fn real_gpa;
  if (!real_gpa) real_gpa = (gpa_fn)dlsym(RTLD_NEXT, "cuGetProcAddress_v2");
  CUresult r = real_gpa(sym, pfn, ver, flags, st);
  if (r == CUDA_SUCCESS && strcmp(sym, "cuMemAlloc") == 0) {
    real_alloc = (alloc_fn)*pfn;   // remember the driver's version
    *pfn = (void *)my_alloc;       // hand back ours instead
  }
  return r;
}
```

Line by line, in plain words:

- **`#define _GNU_SOURCE` and `dlfcn.h`** unlock `RTLD_NEXT`, the "find the next library's copy of this function" lookup.
- **`used` and `limit`** are the budget. A real shim keeps them in shared memory so several processes in one container share one budget; HAMi-core uses shared regions with semaphores for this ([GPU-Virt-Bench](https://arxiv.org/html/2512.22125v1)).
- **`my_alloc`** is the policy: refuse with the normal out-of-memory error if the request would cross the cap, otherwise call the real allocator and count the bytes. Returning a normal CUDA error matters: PyTorch then raises its usual `OutOfMemoryError` instead of crashing.
- **`cuMemAlloc_v2`** has exactly the driver's name (`cuda.h` has `#define cuMemAlloc cuMemAlloc_v2`), so the loader binds callers to this copy first. It lazily finds the real one with `dlsym(RTLD_NEXT, ...)`.
- **`cuGetProcAddress_v2`** is the exported name behind `cuGetProcAddress` (`#define cuGetProcAddress cuGetProcAddress_v2` in current `cuda.h`, with the five-argument signature `symbol, pfn, cudaVersion, flags, symbolStatus`). It asks the real driver for the pointer, and when the caller asked for `"cuMemAlloc"` it keeps the real pointer and hands back `my_alloc`. The symbol is asked for by its base name; the version argument picks the `_v2` implementation ([Driver Entry Point Access](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/driver-entry-point-access.html)).
- **Missing on purpose**: `cuMemFree_v2` (so `used` only grows), the `cuMemCreate` virtual-memory path, stream-ordered `cuMemAllocAsync`, NVML (so `nvidia-smi` still shows the whole card), and door 3. Each gap is a way for a workload to slip past the cap.

### Enforcing Limits - HAMi-core

HAMi-core is the most deployed shim. Its README sets the contract in environment variables: `CUDA_DEVICE_MEMORY_LIMIT` ("the upper limit of device memory", e.g. `2g`) and `CUDA_DEVICE_SM_LIMIT` ("the sm utility percentage of each device", e.g. `50`), loaded with `LD_PRELOAD=./libvgpu.so` ([HAMi-core](https://github.com/halfcrazy/HAMi-core)). In a HAMi Kubernetes pod, `/etc/ld.so.preload` points at `libvgpu.so` and the limits arrive as per-device variables like `CUDA_DEVICE_MEMORY_LIMIT_0` ([ITNEXT, Nov 2026](https://itnext.io/hami-on-a-t4-hard-memory-limits-soft-compute-5660c4691515)).

What a November 2026 test of HAMi 2.11.0 on an EKS T4 (16 GB, 40 SMs) found ([Babaei, ITNEXT](https://itnext.io/hami-on-a-t4-hard-memory-limits-soft-compute-5660c4691515)):

| Property | Result |
|---|---|
| **Memory cap** | Hard. A pod allocating 256 MiB chunks stopped at 3.50 GiB under a 3840 MiB limit; time-slicing alone let it reach 14.25 GiB. HAMi-core logged `Device 0 OOM 4133486592 / 4026531840` and PyTorch raised a normal `OutOfMemoryError` in that pod only |
| **What the pod sees** | `nvidia-smi` shows a T4 with 3840 MiB, because HAMi-core also intercepts NVML; PyTorch reports 3.75 GiB |
| **Compute cap** | Soft. A 25% pod still sees all 40 SMs (MPS would show 10). Alone, it ran at 99.9% of whole-GPU speed; four 25% pods got 22.9% each; after one crashed, survivors ran at 31 to 33% |
| **Mechanism** | A per-GPU token bucket charged per launch (grid × block size), refilled by a thread comparing NVML per-process utilization to the limit; it throttles time, not SM placement |
| **Faults** | A device-side assert in one pod did not stop the other three |
| **Threat model** | Holds against greedy workloads, not hostile ones that bypass the preload |

So HAMi-core's compute share behaves like time-slicing with a governor, not like [[MIG and MPS - Sharing a GPU|MIG]] or [[Green Contexts and SM Partitioning|SM partitioning]]. A December 2025 benchmark from Bud Ecosystem puts numbers on the cost: 85 ns added per intercepted call, kernel launch latency 4.2 µs native versus 15.3 µs under HAMi, allocation 12.5 µs versus 45.2 µs, and SM-share accuracy of 85.4% (their own layer, BUD-FCSP, reached 8.7 µs launches and 92.7%) ([GPU-Virt-Bench](https://arxiv.org/html/2512.22125v1)). Their MIG baseline is simulated from specifications and the tests are synthetic kernels on one A100, so read these as relative, not absolute.

### Worked Example: What a 3840 MiB Limit Really Holds

The cap counts everything the process allocates through the driver, including the CUDA context. In the T4 test the fifteenth 256 MiB chunk would have taken the total to 3942 MiB ([ITNEXT](https://itnext.io/hami-on-a-t4-hard-memory-limits-soft-compute-5660c4691515)), so the context and other overhead were

$$
C = 3942 - 15 \times 256 = 3942 - 3840 = 102\ \text{MiB}.
$$

The number of chunks that fit is

$$
k = \left\lfloor \frac{L - C}{s} \right\rfloor = \left\lfloor \frac{3840 - 102}{256} \right\rfloor = \lfloor 14.6 \rfloor = 14,
$$

which is the 14 chunks (3.50 GiB) the pod actually got. In plain English: the per-pod limit is not the per-pod tensor budget; subtract the context (about 100 MiB here, more on bigger GPUs and with more libraries loaded) and the allocator's rounding before sizing a model to a slice.

### Remote GPUs - API Remoting

Remoting splits the program from the GPU: a client shim on the CPU machine turns each call into a message; a server on the GPU machine runs it with the real driver and sends back the result.

```mermaid
sequenceDiagram
    participant App as App (CPU-only VM)
    participant Shim as Client shim
    participant Srv as GPU server
    participant GPU as Real driver and GPU
    App->>Shim: cudaMalloc(&p, 1 GiB)
    Shim->>Srv: RPC alloc(1 GiB)
    Srv->>GPU: cuMemAlloc
    GPU-->>Srv: device pointer
    Srv-->>Shim: pointer
    Shim-->>App: p (valid only on the server)
    App->>Shim: cudaMemcpyAsync(p, host, n)
    Shim->>Srv: RPC copy + n bytes over the network
    App->>Shim: cudaLaunchKernel(f, grid, args)
    Note over Shim,Srv: async calls can be sent without waiting
    App->>Shim: cudaStreamSynchronize
    Shim->>Srv: RPC sync (must wait one round trip)
    Srv-->>Shim: done
```

The cost is round trips on synchronous calls plus bytes over a link far slower than PCIe. The SJTU study (A100 and V100, ConnectX-6) found ([Wang et al., Jan 2024](https://arxiv.org/html/2401.13354v1)):

- Naive remoting costs 3.6 to 58× per API over shared memory and 3.9 to 102× over RDMA in microbenchmarks; existing open-source remoting adds up to 27× to AI applications.
- Without optimization, 72 to 84% of the APIs an inference job calls are synchronous. **Shadow resources** (keeping local copies of state such as device properties or handles so queries answer without the network) make 88 to 98% of calls local and 0 to 11% asynchronous.
- With those fixes, 200 Gbps RDMA at 2 to 5 µs RTT costs at most 6%; 5 to 20 µs latency keeps most inference under 5% overhead; GPT-2 lost only about 2.5% at 10 µs and 1 Gbps, but ResNet slowed 135 to 277% under constrained bandwidth, and BERT training degraded 1.8 to 209.3% as latency rose from 5 to 100 µs.

Remoting is now also sold as a product. Thunder Compute's virtualization "sits at the CUDA layer", sends calls over TCP across the data center fabric, reports AI performance "within ~10% of native", reattaches a GPU in tens of milliseconds and pitches it for I/O-bound agent sandboxes and long reservations ([Thunder Compute, Jun 2026](https://www.thundercompute.com/blog/how-thunder-compute-works-gpu-over-tcp)). Hobby and research projects such as CUinterwarp list rCUDA-style remote execution as future work on top of a `cuGetProcAddress`-based interceptor that, its README says, works "regardless of whether cudart is linked statically or dynamically" ([CUinterwarp](https://github.com/fatlipp/CUinterwarp)).

### Worked Example: The Cost of Remoting a Decode Step

A simple model of one step of work (my own, following the SJTU cost model's assumptions that GPU time dominates and calls are issued one after another):

$$
T_{\text{remote}} \approx T_{\text{GPU}} + N_{\text{sync}} \cdot \text{RTT} + \frac{B}{\text{BW}}
$$

In words: the GPU time, plus one network round trip for every call the program must wait on, plus the time to move the bytes. Take a decode step with $T_{\text{GPU}} = 25$ ms, 1,000 API calls, 1 MB of input and output, a 10 µs round trip and a 100 Gbps (12.5 GB/s) link.

| Case | Synchronous calls | Round-trip cost | Transfer | Overhead |
|---|---|---|---|---|
| Naive (78% synchronous, mid-range of 72-84%) | 780 | 780 × 10 µs = 7.8 ms | 1 MB / 12.5 GB/s = 0.08 ms | 7.9 / 25 = **32%** |
| Shadow resources (say 2% still synchronous) | 20 | 0.2 ms | 0.08 ms | 0.28 / 25 = **1.1%** |

The illustrative numbers show why the published fix is about *which* calls wait, not about a faster network: cutting synchronous calls 39× matters more than doubling bandwidth. It also shows what remoting cannot fix: a workload that moves gigabytes per step (training data loading, large KV-cache transfers) pays $B/\text{BW}$ in full.

### Virtual Devices With No GPU - Maya, Phantora and Revati

Emulators go one step further than remoting: there is no GPU anywhere. The shim must answer every query a real device would, keep the application's bookkeeping consistent, and replace each kernel with a time.

| | Maya (Mar 2025) | Phantora (NSDI 2026) | Revati (Jan 2026) |
|---|---|---|---|
| Target | Training | Training | LLM serving (vLLM, SGLang) |
| Hook | `LD_PRELOAD` over runtime, driver, cuBLAS, cuDNN, NCCL | Replaced CUDA runtime and NCCL plus a PyTorch tracer | `LD_PRELOAD` device emulation layer, about 6,000 lines of C++ |
| Memory | Tracks allocations, models OOM, answers `cudaMemGetInfo` | Tracks usage; OOMs match a real RTX 3090 including caching-allocator fragmentation | Small "metadata" buffers (below 4 MB) backed by host memory; large ones get "virtual pointers with no physical backing" |
| Kernels | Become "no-ops that record metadata" | Profiled once per shape on one GPU, cached | Durations from a Vidur-based predictor |
| Time | Event-driven simulator | Per-container clock, rollback on late events | Shared virtual clock advanced by a Timekeeper barrier |
| Collectives | NCCL calls recorded | Flow-level network simulator | NCCL collectives become barriers, no data moved |
| Reported accuracy | Under 5% error; within 1% for about 65% of 8×V100 configs | 1 to 15% per-iteration error | Under 5% TTFT/TPOT error, 5 to 17× faster than real |

Sources: [Maya](https://arxiv.org/pdf/2503.20191), [Phantora](https://arxiv.org/html/2505.01616v3), [Revati](https://arxiv.org/html/2601.00397v1).

Three design points recur:

- **Split memory by whether the CPU reads it.** Revati backs small buffers with real host memory so control data (like SGLang's batch broadcast over NCCL) stays correct, and gives weights and KV caches unbacked addresses. It "raises a fatal exception if the application attempts to read from a virtual compute buffer" rather than return garbage ([Revati](https://arxiv.org/html/2601.00397v1)). Phantora similarly maps CPU-initialized parameters into shared memory across containers, which let one server emulate 64 GPUs in 44.5 GB ([Phantora](https://arxiv.org/html/2505.01616v3)).
- **Fast-forward time, never run it.** Revati keeps $t_{\text{virtual}} = t_{\text{wall}} + \text{offset}$; each actor asks to jump, the Timekeeper advances to the smallest requested target once all actors have asked, and "in the worst case, REVATI degenerates to sleep-based emulation—slow but never incorrect" ([Revati](https://arxiv.org/html/2601.00397v1)). Phantora instead requires applications to use its time functions in place of calls like `time.time()` ([Phantora](https://arxiv.org/html/2505.01616v3)).
- **Keep a little framework knowledge.** Both Revati (under 50 lines per engine) and Phantora (4 lines for DeepSpeed) patch the framework because predicting time from driver-level arguments "would require complex reverse-engineering of framework internals" for operations like flash attention and MoE routing ([Revati](https://arxiv.org/html/2601.00397v1)). Fully transparent emulation is still a goal.

The wider simulator landscape these fit into is in [[LLM Inference Performance Simulators]]; cycle-level simulators that run real kernels are in [[GPU Architecture Simulators]].

### GPU-Free CI - What You Can and Cannot Test

A ladder of fakes, each catching a different class of bug:

| Fake | What it simulates | Catches | Cannot test |
|---|---|---|---|
| **Fake GPU Operator** (Run:ai chart, used in NVIDIA Cloud Functions docs) | Advertises `nvidia.com/gpu` on nodes via KWOK device plugins | Scheduling, quotas, controllers that count GPUs | Anything inside a pod; "for non-production use only" ([NVIDIA NVCF docs](https://docs.nvidia.com/nvcf/fake-gpu-operator)) |
| **NVML mock** (NVIDIA k8s-test-infra "Mokka", nvml-mock 0.7.0) | Answers NVML discovery with profiles like `gb300` (four devices); mock driver so `nvidia-smi` works in pods | Device plugins, HAMi scheduling, what limits a container sees | "Mokka has no CUDA, so nothing in the pod allocates GPU memory or launches kernels" ([Mokka HAMi guide](https://nvidia.github.io/k8s-test-infra/guides/hami/)) |
| **Runtime mock** (cuda-mock 1.2.1, Dec 2026) | PLT-patched CUDA runtime calls redirected to mocks | Code paths, call counts, allocation logs; started as running Triton without a GPU | Kernel results ([cuda-mock](https://pypi.org/project/cuda-mock/)) |
| **Emulator** (Revati, Phantora) | Whole devices, memory, time and collectives | Scheduler behavior, OOMs, throughput and latency regressions in real engine code | Value-dependent control flow, kernel numerics, custom kernels the predictor has never seen |
| **Real GPU** | Everything | Numerics, races, performance | Cost |

The practical pattern: run the control-plane and engine-scheduler tests on the fakes on every commit, and keep real-GPU runs for kernels, numerics and performance ([[Correctness Checking for Generated Kernels]], [[Benchmarking GPU Kernels Correctly]]).

### What Breaks

| Thing | Why interception struggles | What people do |
|---|---|---|
| **Undocumented export tables** | `cuGetExportTable` returns tables of pointers into internal driver functions that the runtime uses; NVIDIA says it "is undocumented" and may change "with no formal notice" ([NVIDIA forum, Jul 2023](https://forums.developer.nvidia.com/t/cugetexporttable-explanation/259109)) | Remoting and emulation projects must reverse-engineer or pass through them; this is the most fragile part of any shim |
| **Static `cudart`** | No runtime symbols to interpose ([NVIDIA forum](https://forums.developer.nvidia.com/t/how-to-hook-cuda-runtime-api-in-cuda-11-4/190050)) | Hook the driver; `nvcc` 13.3 also lists a `hybrid` value for `--cudart` whose behavior I couldn't find documented ([nvcc options](https://docs.nvidia.com/cuda/archive/13.3.0/cuda-compiler-driver-nvcc/contents.html)) |
| **Pointer-resolved driver calls** | NCCL, the runtime and others get pointers via entry-point APIs | Hook `cuGetProcAddress`, the runtime entry-point calls and `dlsym` |
| **Launches inside closed libraries** | cuBLAS and cuDNN launch their own kernels; a runtime-level wrapper misses them | Hook the driver launch path ([[Software GPU Schedulers for Multi-Tenant Inference]]) |
| **[[CUDA Graphs]]** | Many kernels replay with one `cuGraphLaunch`; a limiter sees one call, an emulator must time a whole graph | Gate the whole graph launch; emulators must model the captured graph. Revati's paper doesn't discuss graphs ([Revati](https://arxiv.org/html/2601.00397v1)), though vLLM uses them by default for decode ([vLLM docs](https://docs.vllm.ai/en/stable/design/cuda_graphs/)) |
| **NCCL transports** | NCCL moves data with its own proxies, NVLink, shared memory, IPC handles and RDMA, not via hookable copies | Emulators replace NCCL wholesale; remoting stages cross-node data through the client or leaves collectives local |
| **[[Unified Memory]] and host-mapped memory** | Accesses are CPU or GPU page faults, not API calls | A remoter or emulator cannot see them; my reading is that this makes managed memory the hardest feature to forward (not covered in the sources I read) |
| **Value-dependent control flow** | MoE routing, speculative decoding acceptance, early exit read GPU results | Phantora lists these as unsupported; Revati aborts on CPU reads of compute buffers ([Phantora](https://arxiv.org/html/2505.01616v3), [Revati](https://arxiv.org/html/2601.00397v1)) |
| **JIT and fatbin registration** | Triton, NVRTC and module loading register code through driver calls; an emulator must accept modules it never runs | Treat module loads as no-ops and key timings by kernel name ([[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches]], [[CUDA Binary Compatibility and Fatbins]]) |
| **Kernels that never return to the host** | Persistent kernels and device-side launches ([[CUDA Dynamic Parallelism and Device Graph Launch]]) | No host call to intercept; out of reach |
| **Hostile code** | A process can call `ioctl`s directly, unset the preload, or load its own `libcuda` | Use hardware isolation (MIG, vGPU, whole GPUs) for untrusted tenants |

### The Other Meaning of Virtual GPU - Hypervisor vGPU

"Virtual GPU" also names NVIDIA's hypervisor product, which works below every layer above. A vGPU Manager runs in the hypervisor and a guest driver in each VM gets "direct access to the GPU for performance-critical fast paths"; profiles are **time-sliced** (VMs take turns on all SMs), **MIG-backed** (each VM has exclusive compute of a GPU instance) or, since the RTX Pro 6000 Blackwell Server Edition, **time-sliced inside a MIG instance**; Ampere and later need SR-IOV and VT-d/IOMMU enabled ([NVIDIA vGPU for Compute](https://docs.nvidia.com/ai-enterprise/release-7/7.2/infra-software/vgpu.html); [[Virtualization and Hypervisors]]).

It trades flexibility for isolation: unified memory is off by default and enabling it "disables vGPU migration for the VM", PCIe P2P is unsupported, and MIG-backed vGPUs get no P2P or NVSwitch ([NVIDIA vGPU for Compute](https://docs.nvidia.com/ai-enterprise/release-7/7.2/infra-software/vgpu.html)). Release 20.2 (docs updated Sep 2026) added multiple MIG-backed vGPUs per VM on VCF 9.1 ([vGPU release notes](https://docs.nvidia.com/vgpu/latest/whats-new-vgpu/release-notes.html)). The rule of thumb: API interception for trusted, cheap, fine-grained sharing; vGPU or [[MIG and MPS - Sharing a GPU|MIG]] when tenants don't trust each other.

A third relative is **API reimplementation**: instead of wrapping NVIDIA's driver, write a new one with the same interface on other hardware. ZLUDA runs unmodified CUDA apps on non-NVIDIA GPUs, added CUDA 13.1 compatibility in January 2026, and lost its commercial funding with v6 in June 2026, becoming a "weekend project" ([Phoronix, Jan 2026](https://phoronix.com/news/zluda-cuda-13.1-compatibility); [Phoronix, Jun 2026](https://phoronix.com/news/ZLUDA-6-Released); compare [[ROCm and HIP]]).

## ***Where It Is Now***
---
*As of December 2026, driver-level interception is the default way to slice GPUs in Kubernetes, remote GPUs are a commercial product, and emulation has become a credible way to plan and test LLM serving without hardware.*

- **Kubernetes slicing is mainstream, with honest limits.** HAMi is CNCF Incubating ([HAMi README](https://raw.githubusercontent.com/Project-HAMi/HAMi/master/README.md)); 2.11.0 gives hard memory caps and soft compute shares, and in one test the GPU Operator re-enabled NVIDIA's own device plugin beside it ([ITNEXT, Nov 2026](https://itnext.io/hami-on-a-t4-hard-memory-limits-soft-compute-5660c4691515)). Research layers like BUD-FCSP claim to halve HAMi's launch overhead ([GPU-Virt-Bench](https://arxiv.org/html/2512.22125v1)).
- **GPU-free testing has vendor support.** NVIDIA publishes an NVML mock (Mokka) for exercising device plugins and HAMi on CPU nodes, and NVIDIA Cloud Functions documents the Fake GPU Operator for CI ([Mokka](https://nvidia.github.io/k8s-test-infra/guides/hami/); [NVCF](https://docs.nvidia.com/nvcf/fake-gpu-operator)). Neither runs kernels.
- **Remote GPUs are sold.** Thunder Compute's GPU-over-TCP is described as within about 10% of native and lets one fleet serve about 1.8× more users ([Thunder Compute](https://www.thundercompute.com/blog/how-thunder-compute-works-gpu-over-tcp)). The academic baseline remains Cricket ([Wang et al.](https://arxiv.org/html/2401.13354v1)).
- **Emulators run the real engine.** Revati runs unmodified vLLM and SGLang 5 to 17× and 6 to 12× faster than real GPUs with under 5% error; Phantora (NSDI 2026) runs torchtitan unchanged ([Revati](https://arxiv.org/html/2601.00397v1); [Phantora](https://www.usenix.org/conference/nsdi26/presentation/qin)). Revati's evaluation covers only a 4×H200 machine; emulating a 128-GPU cluster is stated as a goal.
- **The ground keeps moving under shims.** NCCL's switch to `cudaGetDriverEntryPointByVersion` on CUDA 13 runtimes ([NCCL source](https://github.com/NVIDIA/nccl/blob/master/src/misc/cudawrap.cc)) is one more lookup path to cover, and every new driver feature (green contexts, new allocators) is a new path a limiter must learn about.

## ***Trade-offs & Open Problems***
---
*Interception buys deployment anywhere at the price of completeness: you only control what passes through a call you know about, on an interface the vendor can change at any release.*

- **Transparency versus coverage.** Hooking public symbols is portable but misses pointer lookups, export tables and anything below the API. Hooking deeper (ioctls, PTX rewriting) catches more but breaks on each driver release.
- **Meaning versus enforcement.** High layers know shapes and operators; low layers see every launch. Emulators want the first, limiters the second, and both end up patching a little of the other layer.
- **Soft versus hard isolation.** Shim compute limits are time budgets that drift above caps when neighbors leave and cannot stop a long kernel mid-flight ([ITNEXT](https://itnext.io/hami-on-a-t4-hard-memory-limits-soft-compute-5660c4691515); [[GPU Preemption and Time-Slicing]]). Hardware partitions are exact but coarse.
- **Security.** A preload is cooperative: any process can bypass it, and the injection path itself has been an escape route ([[Deploying CUDA in Containers and Clusters]]). Interception is a quota tool, not a security boundary.
- **Remoting's data problem.** Calls can be made asynchronous and local; bytes cannot. Bandwidth-heavy work (ResNet-style input pipelines, KV-cache moves) loses most ([Wang et al.](https://arxiv.org/html/2401.13354v1)).
- **Emulation fidelity.** Predicted kernel times miss value-dependent speed, shared caches between emulated containers and congestion ([Phantora](https://arxiv.org/html/2505.01616v3)); predicting new GPUs from specs alone triples error ([[LLM Inference Performance Simulators]]).
- **Open.** A vendor-supported interception interface for policy (not just observation like CUPTI injection); emulation of [[CUDA Graphs]] and value-dependent control flow; checkpoint and migration of remoted or emulated sessions ([[Checkpointing]]); what `--cudart=hybrid` means for interposition.

## ***Resources***
---
*Primary sources first; the forum threads are where the practical traps are written down.*

- [Driver Entry Point Access](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/driver-entry-point-access.html): NVIDIA, CUDA Programming Guide. `cuGetProcAddress`, versioned symbols, `_ptsz`/`_ptds`.
- [Driver API: Entry Point Access](https://docs.nvidia.com/cuda/cuda-driver-api/cuda_driver_api/group__CUDA__DRIVER__ENTRY__POINT.html) and [`cuda.h` source](https://docs.nvidia.com/cuda/developer-preview/13.4/cuda-driver-api/cuda_driver_api/cuda_8h_source.html): the `cuGetProcAddress` signature and `_v2` defines.
- [NVCC in the Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/nvcc.html): static runtime by default.
- [How to hook CUDA runtime API in CUDA 11.4](https://forums.developer.nvidia.com/t/how-to-hook-cuda-runtime-api-in-cuda-11-4/190050): NVIDIA forum, 2021-2023. The 11.3 break and fixes.
- [cuGetExportTable explanation](https://forums.developer.nvidia.com/t/cugetexporttable-explanation/259109): NVIDIA forum, Jul 2023.
- [NCCL `cudawrap.cc`](https://github.com/NVIDIA/nccl/blob/master/src/misc/cudawrap.cc): how NCCL resolves driver functions.
- [HAMi-core README](https://github.com/halfcrazy/HAMi-core) (a fork mirroring Project-HAMi's) and [HAMi README](https://raw.githubusercontent.com/Project-HAMi/HAMi/master/README.md).
- [HAMi on a T4: Hard Memory Limits, Soft Compute](https://itnext.io/hami-on-a-t4-hard-memory-limits-soft-compute-5660c4691515): Ahmad Babaei, ITNEXT, Nov 2026. Best measured account of shim limits.
- [GPU-Virt-Bench](https://arxiv.org/html/2512.22125v1): Bud Ecosystem, Dec 2025. Overhead and isolation metrics.
- [rCUDA](https://www.hpca.uji.es/rcuda): Universitat Jaume I.
- [Cricket in unikernels, ROSS 2023](https://events.cels.anl.gov/ross/2023/slides/ross2023-kroening.pdf): RWTH Aachen.
- [Characterizing Network Requirements for GPU API Remoting in AI Applications](https://arxiv.org/html/2401.13354v1): Wang et al., SJTU, Jan 2024.
- [How Thunder Compute works (GPU-over-TCP)](https://www.thundercompute.com/blog/how-thunder-compute-works-gpu-over-tcp): Jun 2026.
- [Maya](https://arxiv.org/pdf/2503.20191): Yarlagadda et al., Georgia Tech, 2025.
- [Phantora](https://arxiv.org/html/2505.01616v3): Qin et al., NSDI 2026 ([USENIX page](https://www.usenix.org/conference/nsdi26/presentation/qin)).
- [Revati](https://arxiv.org/html/2601.00397v1): Agrawal et al., Georgia Tech, Jan 2026.
- [Mokka: HAMi without hardware](https://nvidia.github.io/k8s-test-infra/guides/hami/) and [Fake GPU Operator](https://docs.nvidia.com/nvcf/fake-gpu-operator): NVIDIA.
- [cuda-mock](https://pypi.org/project/cuda-mock/): PLT-patching CUDA runtime mock and tracer.
- [CUinterwarp](https://github.com/fatlipp/CUinterwarp): small `cuGetProcAddress` interceptor.
- [NVIDIA vGPU for Compute](https://docs.nvidia.com/ai-enterprise/release-7/7.2/infra-software/vgpu.html) and [vGPU release notes](https://docs.nvidia.com/vgpu/latest/whats-new-vgpu/release-notes.html).
- [ZLUDA CUDA 13.1 compatibility](https://phoronix.com/news/zluda-cuda-13.1-compatibility) and [ZLUDA v6](https://phoronix.com/news/ZLUDA-6-Released): Phoronix, 2026.

Couldn't confirm: Cricket's handling of hidden driver functions (its issue tracker turned the fetch away); the meaning of `--cudart=hybrid`; whether Revati handles CUDA Graphs.

## ***Related Notes***
---
*Interception touches sharing, scheduling, simulation, containers and the dynamic linker; these are the neighbors.*

- [[Software GPU Schedulers for Multi-Tenant Inference]]: schedulers built on driver interception (TGS, LithOS, Berth)
- [[MIG and MPS - Sharing a GPU]]: hardware and driver sharing that shims imitate in software
- [[Green Contexts and SM Partitioning]]: real SM partitions, versus shim time budgets
- [[GPU Preemption and Time-Slicing]]: why a shim can't stop a running kernel
- [[LLM Inference Performance Simulators]]: where Revati and other emulators fit
- [[GPU Architecture Simulators]]: running real kernels on simulated hardware instead
- [[Deploying CUDA in Containers and Clusters]]: how libraries and devices get into containers, and the `LD_PRELOAD` escape
- [[Binary Instrumentation with NVBit]]: the supported `CUDA_INJECTION64_PATH` door
- [[Profiling with Nsight Compute and Nsight Systems]]: CUPTI-based observation
- [[Kernel Launch Internals and Launch Overhead]]: what a launch is below the API
- [[GPU Host Interface - Channels, Pushbuffers and Runlists]]: the queues no API hook sees
- [[Streams, Events and Async Execution]]: the calls remoting makes asynchronous
- [[CUDA Graphs]]: one call, many kernels
- [[CUDA Dynamic Parallelism and Device Graph Launch]]: launches with no host call
- [[Unified Memory]]: page faults instead of calls
- [[Multi-GPU Communication - NVLink and NCCL]]: why NCCL is replaced, not wrapped
- [[cuBLAS and cuDNN]]: closed libraries that launch their own kernels
- [[CUDA Binary Compatibility and Fatbins]]: module registration and driver versions
- [[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches]]: JIT modules an emulator must accept
- [[ROCm and HIP]]: the other route to CUDA code on AMD
- [[Correctness Checking for Generated Kernels]] and [[Benchmarking GPU Kernels Correctly]]: what still needs a real GPU
- [[Executable Loading and Dynamic Linking]]: symbol lookup order, `LD_PRELOAD`, `dlsym`
- [[Virtualization and Hypervisors]]: SR-IOV, VFIO and the hypervisor side of vGPU
- [[Checkpointing]]: cuda-checkpoint and migrating GPU processes
- [[Disaggregated Systems]]: remote GPUs as one form of disaggregation
