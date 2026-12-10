---
tags:
  - gpu-programming
  - cuda
  - compilers
  - fatbin
  - binary-compatibility
  - ptx
  - jit
  - deployment
status: complete
sources:
  - https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/cuda-platform.html
  - https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/nvcc.html
  - https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html
  - https://docs.nvidia.com/deploy/cuda-compatibility/latest/index.html
  - https://docs.nvidia.com/deploy/cuda-compatibility/latest/minor-version-compatibility.html
  - https://docs.nvidia.com/deploy/cuda-compatibility/latest/forward-compatibility.html
  - https://developer.nvidia.com/blog/parallelforall/cuda-pro-tip-understand-fat-binaries-jit-caching/
  - https://developer.nvidia.com/blog/nvidia-blackwell-and-nvidia-cuda-12-9-introduce-family-specific-architecture-features/
  - https://developer.nvidia.com/blog/runtime-fatbin-creation-using-the-nvidia-cuda-toolkit-12-4-compiler/
  - https://docs.nvidia.com/cuda/nvfatbin/index.html
  - https://developer.nvidia.com/blog/navigating-gpu-architecture-support-a-guide-for-nvidia-cuda-developers
  - https://developer.nvidia.com/blog/whats-new-and-important-in-cuda-toolkit-13-0/
  - https://docs.nvidia.com/cuda/archive/13.0.0/cuda-toolkit-release-notes/
  - https://docs.nvidia.com/cuda/cuda-features-archive/index.html
  - https://docs.nvidia.com/cuda/archive/13.4.3/cuda-features-archive/index.html
  - https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support/
  - https://llvm.googlesource.com/llvm-project/clang/+/28db5aef0560d0cb7a818b82a4008dea10a74e44/tools/clang-linker-wrapper/OffloadWrapper.cpp
  - https://grigoryevko.github.io/nvopen-tools/nvlink/input/fatbin-extraction.html
  - https://cmake.org/cmake/help/v4.4/prop_tgt/CUDA_ARCHITECTURES.html
  - https://dev-discuss.pytorch.org/t/notice-cuda-12-6-wheels-will-no-longer-be-published-from-pytorch-2-15-drops-maxwell-pascal-volta/3432
  - https://docs.rs/cudarc/latest/cudarc/runtime/sys/enum.cudaError.html
created: 2026-11-28
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Two Separate Compatibility Questions|Two Separate Compatibility Questions]]
    - [[#Targets and the Device Code Rules|Targets and the Device Code Rules]]
    - [[#The Driver and Toolkit Rules|The Driver and Toolkit Rules]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Building a Fatbin with nvcc|Building a Fatbin with nvcc]]
    - [[#Inside the Fatbin Container|Inside the Fatbin Container]]
    - [[#Loading - How the Driver Picks an Image|Loading - How the Driver Picks an Image]]
    - [[#JIT and the Compute Cache|JIT and the Compute Cache]]
    - [[#Off-Target Finalization on CC 10.0 and Later|Off-Target Finalization on CC 10.0 and Later]]
    - [[#Building Fatbins at Runtime with nvFatbin|Building Fatbins at Runtime with nvFatbin]]
    - [[#Running a New Toolkit on an Old Driver|Running a New Toolkit on an Old Driver]]
    - [[#Checking What a Binary Contains|Checking What a Binary Contains]]
    - [[#Errors and What They Mean|Errors and What They Mean]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A CUDA program does not ship one GPU binary: it ships a fatbin, a container with machine code (cubins) for several GPU generations plus PTX that the driver can compile for GPUs that did not exist yet. Whether a program runs on a given machine depends on two separate checks: does the fatbin hold code this GPU can use, and is the installed driver new enough for the toolkit that built it.*

- **A fatbin is a bundle of device code images.** Each image is either a **cubin** (finished [[PTX and SASS|SASS]] for one compute capability, in an ELF file) or **PTX** (virtual assembly). `nvcc` embeds the fatbin in the host executable, in an ELF section called `.nv_fatbin`, and registers it with the CUDA runtime at program start ([CUDA Programming Guide §2.7](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/nvcc.html), [LLVM OffloadWrapper](https://llvm.googlesource.com/llvm-project/clang/+/28db5aef0560d0cb7a818b82a4008dea10a74e44/tools/clang-linker-wrapper/OffloadWrapper.cpp)).
- **Device code rules.** A cubin runs on its own compute capability and later minor versions of the same major; PTX can be JIT-compiled for any equal or higher compute capability; `a` (architecture-specific) code runs on exactly one GPU and `f` (family-specific) code on one family ([CUDA Programming Guide §1.3](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/cuda-platform.html), [NVIDIA, May 2025](https://developer.nvidia.com/blog/nvidia-blackwell-and-nvidia-cuda-12-9-introduce-family-specific-architecture-features/)).
- **Driver rules.** A newer driver always runs code from an older toolkit. Since CUDA 11, a toolkit runs on any driver of its major family that meets the minimum (525 for CUDA 12.x, 580 for CUDA 13.x), except that PTX from a newer toolkit cannot be JIT-compiled by an older driver. For a newer major toolkit on an older driver, datacenter and Jetson systems can install the `cuda-compat` package ([CUDA Compatibility](https://docs.nvidia.com/deploy/cuda-compatibility/latest/minor-version-compatibility.html)).
- **JIT is a safety net, not a plan.** The driver caches JIT results in the compute cache (`~/.nv/ComputeCache`, 1 GiB by default), and wipes it on every driver upgrade ([Environment Variables](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html)).
- **Where it is now (Nov 2026):** CUDA 13.0 removed offline compilation for pre-Turing GPUs; CUDA 13.4 added `sm_107` (Rubin) as a developer preview and concatenated-entry fatbins; CUDA 13.5 adds `nvprune --precompile` to turn shipped PTX into SASS at packaging time; and the 13.5 programming guide says that from compute capability 10.0, compatibility inside a GPU family is managed in software by the driver, which re-finalizes cubins for the GPU it finds ([CUDA Features Archive](https://docs.nvidia.com/cuda/cuda-features-archive/index.html), [CUDA Programming Guide §1.3](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/cuda-platform.html)).

## ***The Problem***
---
*NVIDIA changes its machine instruction set every GPU generation and ships a new driver every few months, yet a library built today has to run on the GPUs and drivers its users already have, and on GPUs that do not exist yet. Fatbins and the compatibility rules are how CUDA squares that.*

On a CPU, an x86-64 program compiled ten years ago still runs, because the instruction set is frozen. NVIDIA chose the opposite: "NVIDIA GPUs are not binary compatible between major compute capability versions" ([CUDA Programming Guide §1.3.4](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/cuda-platform.html)). That leaves every CUDA vendor with four problems at once:

| Problem | Example | Tool CUDA gives you |
|---|---|---|
| Many GPU generations in the field | One PyTorch wheel must run on Turing (CC 7.5) through Blackwell (CC 12.0) | A fatbin with one cubin per generation |
| GPUs released after you ship | A library built in 2024 meets a Rubin GPU in 2026 | PTX in the fatbin, JIT-compiled by the driver |
| Drivers older than your toolkit | A cluster pinned to driver 580 runs code built with CUDA 13.4 | Minor version compatibility, the `cuda-compat` package |
| Size | One cubin per architecture times every template instance | Trimming targets, compression, lazy loading ([[Instruction Cache and Code Size on GPUs]]) |

The failure modes are quiet. A program with only PTX for an old architecture runs on a new GPU, but pays a JIT delay at start and may miss the new GPU's fast paths. A program with no matching code at all fails only when it launches its first kernel, with "no kernel image is available for execution on the device". This note is about getting those choices right on purpose.

## ***Foundations***
---
*Keep two questions apart: can this GPU run the device code in the binary (a property of the fatbin), and can this driver run code from the toolkit that built it (a property of the installation). Most confusing CUDA errors come from mixing them up.*

### Two Separate Compatibility Questions

| Question | Decided by | Rule of thumb | Typical error when it fails |
|---|---|---|---|
| GPU vs device code | The images in the fatbin and the GPU's compute capability | Ship cubins for the GPUs you support, plus PTX for the newest | `cudaErrorNoKernelImageForDevice` (209) |
| Driver vs toolkit | The installed `libcuda.so` driver and the CUDA version that built the program | Newer drivers run older toolkits; within a major version, a minimum driver is enough | `cudaErrorInsufficientDriver` (35), `cudaErrorUnsupportedPtxVersion` (222) |

Error codes from the CUDA runtime's `cudaError` enum ([cudarc bindings of the CUDA headers](https://docs.rs/cudarc/latest/cudarc/runtime/sys/enum.cudaError.html)).

Key vocabulary, all defined in the [CUDA Programming Guide §1.3](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/cuda-platform.html) and [§2.7](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/nvcc.html):

- **Compute capability (CC):** a version number `X.Y` for a GPU's hardware features and SASS dialect (8.0 is A100, 9.0 is H100, 10.0 is B200, 12.0 is consumer Blackwell).
- **Virtual architecture (`compute_XY`):** a PTX feature level. Code compiled for it is PTX.
- **Real architecture (`sm_XY`):** a SASS dialect. Code compiled for it is a cubin.
- **Cubin:** an ELF file of SASS for one real architecture.
- **Fatbin (fat binary):** a container that holds several cubins and PTX images. `nvcc` embeds it in the host program; it can also be a standalone `.fatbin` file loaded with `cuModuleLoad`.
- **Driver JIT:** the copy of [[PTX and SASS|ptxas]] inside the driver that compiles PTX at load time.

### Targets and the Device Code Rules

| Image | Built with | Runs on | Forward compatible? |
|---|---|---|---|
| Cubin, baseline | `code=sm_86` | CC 8.6 and 8.9, not 8.0, not 9.0 | Only to later minors of the same major |
| PTX, baseline | `code=compute_80` | Any CC ≥ 8.0, by JIT | Yes, across majors |
| Cubin or PTX, family (`f`) | `arch=compute_100f` | "Devices with the same major version and equal or higher minor version"; today the `sm_100f` family is CC 10.0 and 10.3 | Only within the family |
| Cubin or PTX, architecture (`a`) | `arch=compute_90a`, `code=sm_90a` | Exactly that CC | "No forward-compatibility for either PTX or a cubin" |

Sources: [CUDA Programming Guide §1.3.4](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/cuda-platform.html) (the 8.6 example is NVIDIA's own), [NVIDIA, May 2025](https://developer.nvidia.com/blog/nvidia-blackwell-and-nvidia-cuda-12-9-introduce-family-specific-architecture-features/). The `a` and `f` targets exist because the fastest [[Tensor Cores|Tensor Core]] and [[TMA and Asynchronous Copies|TMA]] instructions are not guaranteed on future GPUs; see [[PTX and SASS#Architecture-Specific and Family-Specific PTX|PTX and SASS]] for what they unlock.

Two details matter in practice. First, NVIDIA promises binary compatibility "only for binaries created by NVIDIA tools such as `nvcc`" ([CUDA Programming Guide §1.3.4](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/cuda-platform.html)). Second, `code=sm_100` and `code=sm_100f` "are aliases of each other and will generate the same cubin" ([NVIDIA, May 2025](https://developer.nvidia.com/blog/nvidia-blackwell-and-nvidia-cuda-12-9-introduce-family-specific-architecture-features/)).

### The Driver and Toolkit Rules

The CUDA runtime (`libcudart`) comes with the toolkit and is linked into your program; the CUDA driver (`libcuda.so`, plus the kernel module) comes with the NVIDIA display driver. "The CUDA Toolkit is a separate software product from the NVIDIA driver" ([CUDA Programming Guide §1.3](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/cuda-platform.html)). Three rules connect them:

| Case | Works? | Since | Conditions |
|---|---|---|---|
| Old toolkit, newer driver | Yes | Always | None. This is the normal upgrade path. |
| Newer minor toolkit, older driver, same major (e.g. built with 13.4, driver 580 from 13.0) | Yes, "minor version compatibility" | CUDA 11 | Driver ≥ the major's minimum (525 for 12.x, 580 for 13.x); no PTX JIT; some new features return `cudaErrorCallRequiresNewerDriver` |
| Newer major toolkit, older driver (e.g. CUDA 13 on a 535 driver) | Only with the `cuda-compat` package | — | Data center GPUs, select NGC Server Ready RTX SKUs and Jetson only |

Sources: [Minor Version Compatibility](https://docs.nvidia.com/deploy/cuda-compatibility/latest/minor-version-compatibility.html), [Forward Compatibility](https://docs.nvidia.com/deploy/cuda-compatibility/latest/forward-compatibility.html). The guide is blunt about the PTX limit: "Applications that compile device code to PTX will not work on older drivers", because the driver's JIT only understands PTX versions up to its own release. Relatedly, the guide says "Minor Compatibility requires passing the target architecture argument to NVCC" (e.g. `-arch=sm_xx`), which puts cubins in the binary for the driver to load instead of relying on JIT.

## ***How We Got Here***
---
*The fatbin is as old as CUDA, but almost everything around it changed: how big it may be, how it is compressed and loaded, which drivers can read it, and, since Blackwell, how strictly a cubin is tied to one chip.*

```mermaid
timeline
    title CUDA binary compatibility milestones
    2007 : CUDA 1.0 and PTX 1.0 ship cubins plus PTX
    2013 : JIT compute cache documented, 256 MiB default
    2020 : CUDA 11.0 adds minor version compatibility
    2022 : CUDA 11.7 lazy loading, CUDA 12.0 driver minimum 525
    2024 : CUDA 12.4 nvFatbin builds fatbins at runtime
    2025 : CUDA 12.9 family targets; CUDA 13.0 drops pre-Turing, Zstd fatbins
    2026 : CUDA 13.4 sm_107 and concatenated fatbins; CUDA 13.5 nvprune precompile
```

- **2007, the design.** PTX 1.0 was meant as "a stable ISA that spans multiple GPU generations" (see [[PTX and SASS#How We Got Here|PTX and SASS]]), so fatbins carried PTX for the future and cubins for the present from the start.
- **2013, JIT costs become visible.** Mark Harris's "Understand Fat Binaries and JIT Caching" explained that the driver caches JIT output, that the cache "is automatically invalidated when the device driver is upgraded", and that the default size had grown from 32 MiB to 256 MiB in driver 334, because one large library had overflowed the old default and paid JIT on every launch. His advice still holds: "it is best to build the application to avoid JIT entirely" ([NVIDIA, 2013](https://developer.nvidia.com/blog/parallelforall/cuda-pro-tip-understand-fat-binaries-jit-caching/)).
- **2020, CUDA 11 decouples toolkit and driver upgrades.** "From CUDA 11 onwards, applications compiled with a CUDA Toolkit release from within a CUDA major release family can run" on any driver that meets that family's minimum ([Minor Version Compatibility](https://docs.nvidia.com/deploy/cuda-compatibility/latest/minor-version-compatibility.html)). Before that, every toolkit upgrade forced a driver upgrade or the compat package.
- **2021 to 2023, size.** Binaries grew into gigabytes (see [[Instruction Cache and Code Size on GPUs]]). CUDA answered with unused-kernel pruning, lazy loading (11.7; default on Linux in 12.2 with driver 535, on Windows in 12.3) and fatbin compression ([CUDA Features Archive](https://docs.nvidia.com/cuda/archive/13.4.3/cuda-features-archive/index.html)).
- **March 2024, CUDA 12.4: nvFatbin.** A library to build fatbins in memory, for JIT systems that previously had to shell out to the `fatbinary` command-line tool ([NVIDIA, Jun 2024](https://developer.nvidia.com/blog/runtime-fatbin-creation-using-the-nvidia-cuda-toolkit-12-4-compiler/)).
- **2025, Blackwell splits the targets.** CUDA 12.8 added `sm_100`, `sm_101` and `sm_120`; 12.9 added `sm_103`, `sm_121` and the family-specific (`f`) target class ([CUDA Features Archive](https://docs.nvidia.com/cuda/archive/13.4.3/cuda-features-archive/index.html)).
- **August 2025, CUDA 13.0 cleans house.** Offline compilation and library support for Maxwell, Pascal and Volta (CC below 7.5) were removed; driver branch R580, a three-year long-term-support branch, is the last to run those GPUs. Fatbin compression switched from LZ4 to Zstd. "SM101 has been renumbered as SM110." The minimum Linux driver became 580.65.06 ([CUDA 13.0 Release Notes](https://docs.nvidia.com/cuda/archive/13.0.0/cuda-toolkit-release-notes/), [NVIDIA, Aug 2025](https://developer.nvidia.com/blog/navigating-gpu-architecture-support-a-guide-for-nvidia-cuda-developers)).
- **2026.** Some CUDA 13.3 and 13.4 features need drivers r610 and R615; 13.4 previews `sm_107` (Rubin), and 13.5 (Nov 2026) makes Rubin generally available ([CUDA Features Archive](https://docs.nvidia.com/cuda/cuda-features-archive/index.html), [NVIDIA, Nov 2026](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support/)).

## ***How It Works***
---
*Follow one binary from the build command to the first kernel launch: nvcc builds images per target and packs them, the host program registers the fatbin, the driver picks an image when a kernel is first needed, and JIT or re-finalization fills the gaps.*

### Building a Fatbin with nvcc

`nvcc` runs the front end once per virtual architecture you list, producing PTX, then runs `ptxas` once per real architecture to produce cubins, and packs the results into one fatbin "so that a single binary can support multiple virtual and target hardware ISAs" ([CUDA Programming Guide §2.7](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/nvcc.html)).

```mermaid
flowchart LR
    SRC[kernels.cu] --> FE80[front end: compute_80 PTX]
    SRC --> FE90[front end: compute_90 PTX]
    SRC --> FE100[front end: compute_100 PTX]
    FE80 --> AS80[ptxas: sm_80 cubin]
    FE90 --> AS90[ptxas: sm_90 cubin]
    FE100 --> AS100[ptxas: sm_100 cubin]
    subgraph FB[fatbin in .nv_fatbin]
        AS80
        AS90
        AS100
        P100[compute_100 PTX kept for the future]
    end
    FE100 --> P100
    FB --> HOST[host executable or .so]
```

The command for that picture:

```bash
nvcc -gencode arch=compute_80,code=sm_80 \
     -gencode arch=compute_90,code=sm_90 \
     -gencode arch=compute_100,code=[sm_100,compute_100] \
     -o app main.cu kernels.cu
```

- Line 1: compile to `compute_80` PTX, assemble it to an `sm_80` cubin, keep only the cubin. Covers A100 and, by the same-major rule, RTX 30 and 40 series (CC 8.6, 8.9).
- Line 2: same for Hopper (`sm_90`).
- Line 3: build the Blackwell cubin and also keep the `compute_100` PTX itself, so a GPU newer than anything listed (a future CC 11.x or 13.x part) can JIT it.
- Leaving out a PTX entry gives a binary that refuses to run on any future major version.

The shorthands expand to these patterns. From the 13.5 guide ([CUDA Programming Guide §2.7](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/nvcc.html)):

| Flag | Embeds | Future GPUs? |
|---|---|---|
| `-arch=sm_80` | `sm_80` cubin and `compute_80` PTX | Yes, via PTX |
| `-arch=compute_80` | PTX only | Yes, always JIT |
| `-arch=native` | Cubin for the GPU in the build machine | "No PTX, no GPU forward compatibility" |
| `-arch=all` | Cubins for every supported architecture plus the latest PTX | Yes |
| `-arch=all-major` | Cubins for each major (`sm_80`, `sm_90`, ...) plus the latest PTX | Yes |
| none | PTX and cubin for the oldest architecture the toolkit supports | Yes, but slow on new GPUs |

Build systems speak the same language: CMake's `CUDA_ARCHITECTURES` takes `80-real` (cubin only), `90-virtual` (PTX only), a bare `100` (both), and `all`, `all-major` (CMake 3.23) or `native` (3.24) ([CMake docs](https://cmake.org/cmake/help/v4.4/prop_tgt/CUDA_ARCHITECTURES.html)). PyTorch's `TORCH_CUDA_ARCH_LIST` uses compute capabilities such as `"8.0;9.0"`.

### Inside the Fatbin Container

NVIDIA documents what goes into a fatbin, not its byte layout. Two outside sources fill in the structure:

- **LLVM's open-source CUDA support**, which must produce binaries the NVIDIA runtime accepts, puts the fatbin image in section `.nv_fatbin` and a small wrapper in `.nvFatBinSegment`. The wrapper holds a magic number `0x466243b1`, a version (1) and a pointer to the image. A static constructor calls `__cudaRegisterFatBinary` on the wrapper, `__cudaRegisterFunction` for each kernel and `__cudaRegisterFatBinaryEnd`, and an `atexit` handler calls `__cudaUnregisterFatBinary` ([LLVM OffloadWrapper.cpp](https://llvm.googlesource.com/llvm-project/clang/+/28db5aef0560d0cb7a818b82a4008dea10a74e44/tools/clang-linker-wrapper/OffloadWrapper.cpp)).
- **A reverse-engineering study of `nvlink`** (unofficial, from decompiled code) reports the image layout: an outer header with magic `0xBA55ED50`, then entries that each record a kind (1 = PTX, 2 = cubin ELF, 8 = NVVM IR, the form [[Linking and LTO|LTO]] IR takes), the target SM number, flags (including a compression bit) and compressed size ([nvopen-tools](https://grigoryevko.github.io/nvopen-tools/nvlink/input/fatbin-extraction.html)).

```mermaid
block-beta
    columns 1
    W["host ELF section .nvFatBinSegment: wrapper (magic 0x466243b1, version 1, pointer)"]
    H["host ELF section .nv_fatbin: header (magic 0xBA55ED50, sizes)"]
    block:E
        columns 4
        E1["entry: cubin sm_80"]
        E2["entry: cubin sm_90"]
        E3["entry: cubin sm_100"]
        E4["entry: PTX compute_100"]
    end
```

Treat the byte offsets as unstable; use `cuobjdump`, `nvdisasm` or nvFatbin rather than parsing the format yourself. Entries are compressed by default (LZ4 before CUDA 13.0, Zstd since); `--compress-mode` chooses `speed`, `size`, `balance` or `none` ([CUDA 13.0 Release Notes](https://docs.nvidia.com/cuda/archive/13.0.0/cuda-toolkit-release-notes/)). NVIDIA's documents disagree on today's default: the 13.0 release notes say it equals `balance`, the 13.5 programming guide says "The default mode is `speed`" ([CUDA Programming Guide §2.7](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/nvcc.html)).

### Loading - How the Driver Picks an Image

With lazy loading (the default, `CUDA_MODULE_LOADING=LAZY`), nothing is chosen until a kernel handle is first needed; then the driver searches the fatbin for that kernel ([Environment Variables](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html)). The search, as the CUDA docs describe it ([CUDA Programming Guide §1.3.4](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/cuda-platform.html), [NVIDIA, 2013](https://developer.nvidia.com/blog/parallelforall/cuda-pro-tip-understand-fat-binaries-jit-caching/)):

```mermaid
flowchart TD
    A[Kernel first needed] --> B{Cubin for this exact CC?}
    B -- yes --> RUN[Load it and run]
    B -- no --> C{Compatible cubin: same major, lower minor, or same family?}
    C -- "yes, CC 9.x or earlier" --> RUN
    C -- "yes, CC 10.0 or later" --> F[Driver re-finalizes the cubin for this GPU, may cache it] --> RUN
    C -- no --> D{PTX at or below this CC?}
    D -- yes --> J{In compute cache?}
    J -- yes --> RUN
    J -- no --> K[JIT with the driver's ptxas, store in cache] --> RUN
    D -- no --> X[cudaErrorNoKernelImageForDevice]
```

Two things the flowchart hides. The docs describe the rules each image satisfies, not the driver's tie-breaking order, so when a fatbin holds both a usable cubin and usable PTX, `CUDA_FORCE_PTX_JIT=1` and `CUDA_DISABLE_PTX_JIT=1` let you force one path or the other to test it. And `a` images only match their exact GPU, which is why a fatbin with an `sm_90a` cubin and no baseline code fails on every other GPU.

### JIT and the Compute Cache

"PTX code loaded by an application at runtime is compiled to binary code by the device driver", which "automatically caches a copy of the generated binary code", and the cache "is automatically invalidated when the device driver is upgraded" ([CUDA Programming Guide §1.3](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/cuda-platform.html)). The knobs, from the CUDA 13.5 guide ([Environment Variables](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html)):

| Variable | Effect | Default |
|---|---|---|
| `CUDA_CACHE_PATH` | Where JIT output and finalized cubins go | `~/.nv/ComputeCache` (Linux), `%APPDATA%\NVIDIA\ComputeCache` (Windows) |
| `CUDA_CACHE_MAXSIZE` | Cache size in bytes; "binaries that exceed this size are not cached" | 1 GiB desktop/server, 256 MiB embedded; max 4 GiB |
| `CUDA_CACHE_DISABLE=1` | Recompile every run | Off |
| `CUDA_FORCE_PTX_JIT=1` | Ignore embedded cubins, JIT the PTX | Off |
| `CUDA_DISABLE_PTX_JIT=1` | Never JIT; use only a compatible cubin | Off |
| `CUDA_MODULE_LOADING` | `LAZY` (load each kernel on first use) or `EAGER` | `LAZY` |

The cache matters most for programs that ship only PTX for a GPU, or for containers whose home directory is thrown away. A rough check of whether JIT output will stay cached:

$$
\text{cached} \iff \sum_{k \in \text{kernels JIT-compiled}} \text{size}(\text{cubin}_k) \;\le\; \texttt{CUDA\_CACHE\_MAXSIZE}
$$

In plain English: the cache keeps results only while their total size fits the limit, so a program whose JIT output is larger than the cache pays JIT again on later runs. That is exactly what happened in NVIDIA's 2013 example, when one large library exceeded the then-default 256 MiB ([NVIDIA, 2013](https://developer.nvidia.com/blog/parallelforall/cuda-pro-tip-understand-fat-binaries-jit-caching/)). Worked example with today's limits: if a PTX-only build of a library JIT-compiles to 1.5 GiB of SASS, the 1 GiB default cannot hold it; setting `CUDA_CACHE_MAXSIZE=4294967296` (4 GiB, the maximum) does, but the first run still pays the full JIT, and every driver upgrade wipes the cache and starts over. The durable fix is to ship a cubin for that GPU.

Two practical consequences. In containers, point `CUDA_CACHE_PATH` at a persistent volume or every new container JITs from scratch. And on shared or network home directories, the 2013 advice still applies: put the cache on a fast local disk.

### Off-Target Finalization on CC 10.0 and Later

The CUDA 13.5 programming guide adds a new rule that changes how cubins behave from Blackwell on: "Beginning with compute capability 10.0, intra-family binary compatibility is software-managed by the NVIDIA driver." Cubins for CC 10.0 and later "use a format which extends the binary representation to provide intra-family binary compatibility". When such a cubin, built for one GPU, loads on a different but compatible GPU in its family, "the driver performs just-in-time finalization to bind the cubin to the architecture of the target GPU" ([CUDA Programming Guide §1.3.4](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/cuda-platform.html)).

What that means in practice:

- **It is cheaper than PTX JIT** but not free: the guide says it can still lengthen module load time, and results may be cached under the same cache variables.
- **It is lazy by default.** "Lazy Function Finalization (LFF) is enabled by default for off-target finalization": each function is finalized when first used. `CUDA_DISABLE_FUNCTION_LAZY_FINALIZATION=1` switches to eager finalization, and "When LFF is active, parallel finalization and caching are both disabled".
- **Older cubins are untouched.** "Cubins for compute capability 9.x and earlier are not eligible for runtime re-finalization"; they run as built on later minors of their major, as they always have.

This explains how one `sm_100f` cubin can serve both B200 (CC 10.0) and B300 (CC 10.3): the binary is not literally identical SASS for both chips; the driver adjusts it. The guide does not list which compute capabilities form each family, so check the family list for your toolkit before relying on it. This text first appears in the 13.5 guide; the 13.2 to 13.4 guides do not have it (checked Nov 28, 2026).

### Building Fatbins at Runtime with nvFatbin

[[Query Compilation and JIT on GPUs|JIT compilers]] that generate kernels at runtime often want to store results the same way `nvcc` does: cubins for the GPUs at hand plus PTX for later. Before CUDA 12.4 that meant writing files and running the `fatbinary` tool. nvFatbin does it in memory: "No more writing to files, no more calling `exec`, no more parsing command line outputs." TensorRT is NVIDIA's own example: it "wants to store both CUBINs for existing architectures, as well as PTX for future architectures" ([NVIDIA, Jun 2024](https://developer.nvidia.com/blog/runtime-fatbin-creation-using-the-nvidia-cuda-toolkit-12-4-compiler/)).

```cpp
nvFatbinHandle h;
const char* opts[] = {"-64", "-compress=true"};
nvFatbinCreate(&h, opts, 2);
nvFatbinAddCubin(h, cubin80, cubin80Size, "80", "saxpy");
nvFatbinAddCubin(h, cubin90, cubin90Size, "90", "saxpy");
nvFatbinAddPTX(h, ptx, ptxSize, "90", "saxpy", nullptr);
size_t size;  nvFatbinSize(h, &size);
std::vector<char> fatbin(size);  nvFatbinGet(h, fatbin.data());
nvFatbinDestroy(&h);
cuModuleLoadData(&module, fatbin.data());
```

- Lines 1 to 3: create a handle with options for 64-bit entries and compression.
- Lines 4 and 5: add two cubins (here produced earlier by [[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches|NVRTC]]), tagged with their SM number and a name used for identification.
- Line 6: add PTX so GPUs newer than CC 9.0 can JIT it.
- Lines 7 and 8: ask for the size, allocate, and write the fatbin into the buffer. `nvFatbinSize` must come before `nvFatbinGet`.
- Line 9: free the handle. Line 10: load the result like any fatbin with the driver API.

The API also has `nvFatbinAddLTOIR` (for [[Linking and LTO|link-time optimization]] IR), `nvFatbinAddReloc` (relocatable PTX from a host object, for driver-API JIT linking) and `nvFatbinAddTileIR` (for [[CUDA Tile and cuTile|CUDA Tile IR]]) ([nvFatbin 13.5](https://docs.nvidia.com/cuda/nvfatbin/index.html)). nvFatbin neither compiles nor links and does not need a GPU or driver, so it can run on a build server. Its version rule: the library's major version must be at least the highest major version among its inputs, and the result loads only on a driver of the same major version or newer ([NVIDIA, Jun 2024](https://developer.nvidia.com/blog/runtime-fatbin-creation-using-the-nvidia-cuda-toolkit-12-4-compiler/)).

### Running a New Toolkit on an Old Driver

Clusters often lag on drivers because a driver upgrade needs a reboot and requalification. Within a major version this is now routine; across majors it takes the compat package.

```mermaid
sequenceDiagram
    participant App as App built with CUDA 13.4
    participant RT as libcudart 13.4 (in the app)
    participant Drv as libcuda.so on the system
    App->>RT: first CUDA call
    RT->>Drv: query driver version
    alt driver 580 or newer (13.x family)
        Drv-->>RT: OK, minor version compatibility
        RT->>Drv: load sm_XX cubins
        Note over RT,Drv: PTX JIT of 13.4 PTX fails on a 580 driver
    else driver 535 (12.x family), cuda-compat-13-4 on LD_LIBRARY_PATH
        Drv-->>RT: compat libcuda.so 13.4 answers
    else driver 535, no compat package
        Drv-->>RT: cudaErrorInsufficientDriver
    end
```

The forward compatibility package `cuda-compat-<major>-<minor>` installs a newer `libcuda.so`, PTX JIT compiler and NVVM into e.g. `/usr/local/cuda-13.4/compat/`; "This package only provides the libraries, and does not configure the system to find such libraries", so you set `LD_LIBRARY_PATH` yourself. It works only on data center GPUs, select NGC Server Ready RTX SKUs and Jetson; "the forward-compatible upgrade path is for CUDA only", so OpenGL and Vulkan interop are not covered, and errors 803 (driver mismatch) and 804 (hardware not supported) report misuse. Its support table runs one way only: a `cuda-compat-13-x` package works only on the listed base driver branches below its own (as of Nov 11, 2026, 13.1 to 13.4 on 535, 570 and 580, but 13.5 on 535 and 580 only, not 570, and "New Feature Branches are not supported targets"), and "older forward compatibility packages are not supported on new driver versions", so remove the package when the system driver catches up ([Forward Compatibility](https://docs.nvidia.com/deploy/cuda-compatibility/latest/forward-compatibility.html)). In containers, official CUDA and NGC images carry these libraries and the NVIDIA Container Toolkit decides when to load them; see [[Deploying CUDA in Containers and Clusters#Forward Compatibility Inside Containers|Deploying CUDA in Containers and Clusters]].

### Checking What a Binary Contains

```bash
cuobjdump --list-elf libkernels.so     # cubins: one line per sm_XX image
cuobjdump --list-ptx libkernels.so     # PTX images and their compute_XX level
CUDA_DISABLE_PTX_JIT=1 ./app           # fails if this GPU only has PTX to run
CUDA_FORCE_PTX_JIT=1 ./app             # proves the PTX path works for future GPUs
```

- Lines 1 and 2: list what the fatbin holds. If your GPU's CC (or a lower minor of the same major) is missing from the ELF list, it is running JIT-compiled PTX. The `cuobjdump` tool and its options are covered in [[PTX and SASS#Tools for Reading the Levels|PTX and SASS]].
- Line 3: make the app fail instead of silently JIT-compiling, which catches a missing cubin in CI.
- Line 4: the inverse test NVIDIA's architecture compatibility guides recommend: run on today's GPU as if it were a future one, using only the PTX.

### Errors and What They Mean

| Error | Code | Usual cause | Fix |
|---|---|---|---|
| `cudaErrorNoKernelImageForDevice` | 209 | No cubin or PTX usable on this GPU, e.g. an `sm_90a`-only build on Blackwell, or a wheel built before the GPU existed without PTX | Add a cubin for this CC or a baseline PTX entry |
| `cudaErrorUnsupportedPtxVersion` | 222 | PTX newer than the driver's JIT, e.g. 13.4 PTX on a 580 driver | Upgrade the driver or ship cubins |
| `cudaErrorInsufficientDriver` | 35 | Driver older than the toolkit's major-version minimum | Upgrade the driver, or `cuda-compat` on supported hardware |
| `cudaErrorCallRequiresNewerDriver` | 36 | A feature from a newer minor toolkit on an older driver of the same major | Check the feature at runtime or upgrade |
| `cudaErrorJitCompilerNotFound` | 221 | The driver's PTX JIT library is missing | Install the full driver, or the compat package's JIT |
| `cudaErrorSystemDriverMismatch` / `cudaErrorCompatNotSupportedOnDevice` | 803 / 804 | Compat package used wrongly, or on unsupported hardware | See [Forward Compatibility](https://docs.nvidia.com/deploy/cuda-compatibility/latest/forward-compatibility.html) |

Codes from the CUDA runtime enum ([cudarc bindings](https://docs.rs/cudarc/latest/cudarc/runtime/sys/enum.cudaError.html)).

## ***Where It Is Now***
---
*As of late November 2026 the trend is fewer, smarter targets: old architectures are being dropped from toolkits and wheels, Blackwell-era cubins stretch across a family through driver re-finalization, and packaging tools now try to remove JIT from the user's machine entirely.*

- **Toolkit and driver baseline.** CUDA 13.5 (Nov 2026) supports PTX ISA 9.5; Vera Rubin support is generally available after a developer preview of `sm_107` in 13.4; some 13.3 and 13.4 features need drivers r610 and R615, while every 13.x toolkit runs on 580 or newer through minor version compatibility ([CUDA Features Archive](https://docs.nvidia.com/cuda/cuda-features-archive/index.html), [Minor Version Compatibility](https://docs.nvidia.com/deploy/cuda-compatibility/latest/minor-version-compatibility.html)). From Rubin on, Windows supports only the WDDM and MCDM driver models, not TCC ([NVIDIA, Nov 2026](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support/)).
- **JIT moved to packaging time.** CUDA 13.5's `nvprune --precompile` compiles the PTX and Tile IR in a fatbin to SASS while packaging, which "eliminates runtime JIT overhead for downstream consumers who deploy fat binaries to known target architectures" ([NVIDIA, Nov 2026](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support/)). CUDA 13.3 folded `nvprune` into `nvcc` ([CUDA Features Archive](https://docs.nvidia.com/cuda/cuda-features-archive/index.html)).
- **Fatbins compress across entries.** CUDA 13.4 added "concatenated-entry fatbins in `nvFatbin` and `fatbinary` for cross-entry similarity compression": cubins for neighbouring architectures share most of their bytes, so compressing them together saves space (nvFatbin option `-concat`) ([CUDA Features Archive](https://docs.nvidia.com/cuda/cuda-features-archive/index.html), [nvFatbin 13.5](https://docs.nvidia.com/cuda/nvfatbin/index.html)).
- **Family compatibility is now driver-managed.** The CUDA 13.5 guide's off-target finalization text (above) makes Blackwell-and-later cubins portable within a family by design, at some load-time cost, rather than by an unchanging SASS encoding.
- **Old GPUs are leaving the ecosystem.** CUDA 13.0 cannot compile for CC below 7.5; R580 (LTS to about mid-2028) is the last driver for them ([NVIDIA, Aug 2025](https://developer.nvidia.com/blog/navigating-gpu-architecture-support-a-guide-for-nvidia-cuda-developers)). PyTorch followed: its CUDA 13.x wheels cover Turing (`sm_75`) through Blackwell, and PyTorch 2.14 is the last release with a prebuilt wheel for Maxwell, Pascal and Volta, announced Sept 4, 2026 ([PyTorch dev-discuss](https://dev-discuss.pytorch.org/t/notice-cuda-12-6-wheels-will-no-longer-be-published-from-pytorch-2-15-drops-maxwell-pascal-volta/3432)).
- **The `sm_110` renumbering is still felt.** Jetson Thor code built as `sm_101` with CUDA 12.x must be rebuilt as `sm_110` with CUDA 13.0 or later, since "SM101 has been renumbered as SM110" ([CUDA 13.0 Release Notes](https://docs.nvidia.com/cuda/archive/13.0.0/cuda-toolkit-release-notes/)).

## ***Trade-offs & Open Problems***
---
*Every target choice trades size and build time against speed and reach. The hard cases are fast-path code that is tied to one chip, JIT costs that land on users, and a binary format whose details are undocumented.*

| Choice | Gains | Costs |
|---|---|---|
| Many cubins (`-arch=all`) | Native speed everywhere, no JIT | Build time and binary size grow with every target ([[Instruction Cache and Code Size on GPUs]]) |
| PTX only | Smallest build, runs on any newer GPU | JIT on first run and after each driver upgrade; misses `a`/`f` fast paths; needs a driver at least as new as the toolkit |
| `a`/`f` targets | Full [[Tensor Cores]], [[TMA and Asynchronous Copies|TMA]] and `tcgen05` speed | No forward compatibility; needs a baseline fallback, doubling compiled code for those kernels |
| Pinning the driver, using minor version compatibility | Toolkit upgrades without reboots | No PTX JIT of new PTX; some APIs return error 36 |
| `cuda-compat` package | New major toolkit on an old driver | Data center, NGC-ready RTX and Jetson only; no graphics interop; extra deployment care |

Open problems:

- **Silent fallbacks.** A program that JIT-compiles baseline PTX on a new GPU "works", so nobody notices it lost its fast path; the [[PTX and SASS#Fatbins and the Loader's Choice|loader-choice example]] shows the trap. Only CI checks such as `CUDA_DISABLE_PTX_JIT=1` catch it.
- **Undocumented format.** The fatbin layout is known from LLVM and reverse engineering, not from NVIDIA; tooling outside NVIDIA's (alternative compilers, binary analysers) depends on unofficial knowledge.
- **Which family is my GPU in?** The off-target finalization rule refers to GPU families without listing them in the guide; the family blog lists only `sm_100f` (CC 10.0 and 10.3). Developers have to track family membership per toolkit.
- **Doc drift.** NVIDIA's own documents disagree on the default `--compress-mode` (`balance` in the 13.0 release notes, `speed` in the 13.5 guide), and the compute cache's default size has changed over the years (32 MiB, then 256 MiB, now 1 GiB).
- **Cache lifetime.** Driver upgrades invalidate the compute cache, and [[Linking and LTO|LTO]] IR only links within one CUDA major version, so long-lived kernel caches for JIT systems expire on schedules outside their control (see [[Query Compilation and JIT on GPUs]]).
- **AMD's version of the same problem.** HIP code objects are built per `gfx` ISA, with feature flags such as `xnack`, so AMD libraries face the same packaging trade-offs; see [[ROCm and HIP]].

## ***Resources***
---
*Read the CUDA Programming Guide's platform chapter for the device rules and the CUDA Compatibility guide for the driver rules; the rest is detail for specific jobs.*

**Primary docs**
- [CUDA Programming Guide §1.3, The CUDA Platform](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/cuda-platform.html): NVIDIA, v13.5. Cubin and PTX compatibility, compute cache, off-target finalization for CC 10.0+.
- [CUDA Programming Guide §2.7, NVCC](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/nvcc.html): NVIDIA, v13.5. `-arch`, `-gencode`, `all`/`all-major`/`native`, compression modes.
- [CUDA Environment Variables](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/environment-variables.html): NVIDIA, v13.5. Cache, JIT and module-loading variables.
- [CUDA Compatibility](https://docs.nvidia.com/deploy/cuda-compatibility/latest/index.html), [Minor Version Compatibility](https://docs.nvidia.com/deploy/cuda-compatibility/latest/minor-version-compatibility.html), [Forward Compatibility](https://docs.nvidia.com/deploy/cuda-compatibility/latest/forward-compatibility.html): NVIDIA, updated Sept 2026. Driver and toolkit rules, `cuda-compat`.
- [nvFatbin User Guide](https://docs.nvidia.com/cuda/nvfatbin/index.html): NVIDIA, v13.5, Nov 2026.
- [CUDA Toolkit 13.0 Release Notes](https://docs.nvidia.com/cuda/archive/13.0.0/cuda-toolkit-release-notes/) and [CUDA Features Archive](https://docs.nvidia.com/cuda/cuda-features-archive/index.html): NVIDIA. Architecture removals, Zstd, `sm_110`, 13.3 to 13.5 changes.

**Explainers**
- [CUDA Pro Tip: Understand Fat Binaries and JIT Caching](https://developer.nvidia.com/blog/parallelforall/cuda-pro-tip-understand-fat-binaries-jit-caching/): Mark Harris, NVIDIA, 2013. Still the clearest short explanation.
- [NVIDIA Blackwell and CUDA 12.9 Introduce Family-Specific Architecture Features](https://developer.nvidia.com/blog/nvidia-blackwell-and-nvidia-cuda-12-9-introduce-family-specific-architecture-features/): NVIDIA, May 2025. `a` vs `f` targets with build lines.
- [Runtime Fatbin Creation Using the CUDA Toolkit 12.4 Compiler](https://developer.nvidia.com/blog/runtime-fatbin-creation-using-the-nvidia-cuda-toolkit-12-4-compiler/): Waxman, Murphy, Armstrong and Oh, NVIDIA, Jun 2024.
- [Navigating GPU Architecture Support](https://developer.nvidia.com/blog/navigating-gpu-architecture-support-a-guide-for-nvidia-cuda-developers): Bentz and Scudiero, NVIDIA, Aug 2025. Pre-Turing removal and driver branches.
- [What's New and Important in CUDA Toolkit 13.0](https://developer.nvidia.com/blog/whats-new-and-important-in-cuda-toolkit-13-0/): NVIDIA, Aug 2025. Zstd fatbins, unified Arm toolkit.
- [CUDA 13.5 Brings Vera Rubin GA Support](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support/): Jonathan Bentz, NVIDIA, Nov 2026. `nvprune --precompile`.

**Format and tooling**
- [LLVM clang-linker-wrapper OffloadWrapper.cpp](https://llvm.googlesource.com/llvm-project/clang/+/28db5aef0560d0cb7a818b82a4008dea10a74e44/tools/clang-linker-wrapper/OffloadWrapper.cpp): fatbin wrapper magic, sections and registration calls, from open-source code.
- [nvopen-tools: fatbin extraction in nvlink](https://grigoryevko.github.io/nvopen-tools/nvlink/input/fatbin-extraction.html): unofficial reverse engineering of the container layout.
- [CMake CUDA_ARCHITECTURES](https://cmake.org/cmake/help/v4.4/prop_tgt/CUDA_ARCHITECTURES.html): `-real`, `-virtual`, `all`, `native`.
- [PyTorch notice on dropping Maxwell, Pascal and Volta](https://dev-discuss.pytorch.org/t/notice-cuda-12-6-wheels-will-no-longer-be-published-from-pytorch-2-15-drops-maxwell-pascal-volta/3432): Sept 2026.

## ***Related Notes***
---
*The neighbours: what goes into the fatbin, what happens when it is too big, and the systems that build fatbins at runtime.*

- [[PTX and SASS]] — The two kinds of code a fatbin holds, `a`/`f` PTX, and `cuobjdump`.
- [[Instruction Cache and Code Size on GPUs]] — Fatbin size, compression, pruning and lazy loading.
- [[Query Compilation and JIT on GPUs]] — NVRTC and nvJitLink producing images at runtime, and why their caches expire.
- [[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches]] — The runtime compilers that feed nvFatbin.
- [[CUDA Programming Model]] — Runtime vs driver API, where fatbins are registered and loaded.
- [[Blackwell Architecture]] — `sm_100`, `sm_103`, `sm_110`, `sm_120`, `sm_121` and the first family-specific targets.
- [[Tensor Cores]] — The features that make `a`/`f` targets worth their portability cost.
- [[CUDA Tile and cuTile]] — Tile IR, a second portable format that fatbins and nvFatbin now carry.
- [[Numba and CuPy]] — Python JITs that cache compiled kernels and rely on driver JIT.
- [[Triton]] — Compiles per GPU at runtime and keeps its own cache instead of shipping fatbins.
- [[ROCm and HIP]] — AMD's code objects and `gfx` targets, the counterpart problem.
- [[Linking and LTO]] — LTO IR, one of the image kinds a fatbin can hold.
- [[Compiler, Assembler, Linker, and Loader]] — The CPU-side pipeline that fatbin registration rides on.
- [[GPU Kernel Compilers]] — The compiler-side view of GPU code generation.
- [[Deploying CUDA in Containers and Clusters]] — These rules in containers: injected drivers, cuda-compat in images, cache volumes and CI checks.
