---
tags:
  - gpu-programming
  - cuda
  - compilers
  - nvrtc
  - nvjitlink
  - jit
  - lto
  - kernel-cache
  - runtime-compilation
status: complete
sources:
  - https://docs.nvidia.com/cuda/nvrtc/index.html
  - https://docs.nvidia.com/cuda/archive/13.4.3/nvrtc/index.html
  - https://docs.nvidia.com/cuda/archive/12.2.2/pdf/NVRTC_User_Guide.pdf
  - https://docs.nvidia.com/cuda/archive/11.6.0/nvrtc/index.html
  - https://docs.nvidia.com/cuda/nvjitlink/
  - https://docs.nvidia.com/cuda/ptx-compiler-api/index.html
  - https://docs.nvidia.com/cuda/archive/11.1.1/pdf/PTX_Compiler_API_User_Guide.pdf
  - https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compile-time.html
  - https://docs.nvidia.com/cuda/cuda-features-archive/index.html
  - https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html
  - https://docs.nvidia.com/deploy/cuda-compatibility/latest/minor-version-compatibility.html
  - https://developer.nvidia.com/blog/?p=4187
  - https://developer.nvidia.com/blog/cuda-12-0-compiler-support-for-runtime-lto-using-nvjitlink-library
  - https://developer.nvidia.com/blog/optimizing-compile-times-for-cuda-c/
  - https://developer.nvidia.com/blog/efficient-transforms-in-cudf-using-jit-compilation/
  - https://github.com/NVIDIA/jitify/blob/jitify2/README.md
  - https://github.com/NVIDIA/jitify/blob/jitify2/jitify2_user_guide.md
  - https://newreleases.io/project/github/rapidsai/cudf/release/v26.08.00
  - https://github.com/cupy/cupy/blob/main/docs/source/reference/environment.rst
  - https://github.com/cupy/cupy/blob/main/cupy/cuda/compiler.py
  - https://dev-discuss.pytorch.org/t/keeping-pytorchs-ops-maintainable-the-jiterator/468
  - https://github.com/pytorch/pytorch/blob/main/aten/src/ATen/native/cuda/jit_utils.cpp
  - https://nvidia.github.io/cuda-python/cuda-core/latest/generated/cuda.core.utils.FileStreamProgramCache.html
  - https://nvidia.github.io/numba-cuda/user/caching.html
  - https://docs.nvidia.com/cutlass/4.5.3/media/docs/pythonDSL/cute_dsl_general/dsl_jit_caching.html
  - https://rocm.docs.amd.com/projects/HIP/en/docs-7.14.0/how-to/hip_rtc.html
  - https://www.vldb.org/pvldb/vol19/p4658-schule.pdf
created: 2026-11-29
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Four Libraries and the Driver|The Four Libraries and the Driver]]
    - [[#Three Things NVRTC Can Hand You|Three Things NVRTC Can Hand You]]
    - [[#Version Rules|Version Rules]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Whole Pipeline|The Whole Pipeline]]
    - [[#Compiling a Template Kernel with NVRTC|Compiling a Template Kernel with NVRTC]]
    - [[#Where the Compile Time Goes|Where the Compile Time Goes]]
    - [[#NVRTC Options That Buy Time|NVRTC Options That Buy Time]]
    - [[#Linking Fragments at Runtime with nvJitLink|Linking Fragments at Runtime with nvJitLink]]
    - [[#Kernel Caches - Three Layers|Kernel Caches - Three Layers]]
    - [[#Designing a Cache Key|Designing a Cache Key]]
    - [[#How Real Libraries Cache|How Real Libraries Cache]]
    - [[#The AMD Counterpart - HIPRTC and Comgr|The AMD Counterpart - HIPRTC and Comgr]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*CUDA has a small set of libraries for compiling GPU code while a program runs: NVRTC turns a CUDA C++ string into PTX, a cubin or LTO-IR; nvJitLink links pieces together, optionally optimizing across them; and the driver JIT turns PTX into machine code. Every runtime compile costs tens of milliseconds to a second, so every serious user puts a kernel cache in front of it.*

- **NVRTC** compiles a CUDA C++ source string in-process, with no `nvcc`, no host compiler and no GPU needed. It returns **PTX**, a **cubin** (finished [[PTX and SASS|SASS]]) or **LTO-IR**. Since CUDA 13.3 it can also install its own copy of the CUDA and CCCL headers, so a full toolkit is not required on the target machine ([NVRTC docs v13.5](https://docs.nvidia.com/cuda/nvrtc/index.html), [CUDA Features Archive](https://docs.nvidia.com/cuda/cuda-features-archive/index.html)).
- **nvJitLink** (CUDA 12.0+) links cubins, PTX, fatbins, objects and LTO-IR at runtime; with `-lto` it inlines and optimizes across modules compiled at different times. It replaced the driver's own JIT LTO, which broke CUDA's compatibility promises ([NVIDIA, Jan 2023](https://developer.nvidia.com/blog/cuda-12-0-compiler-support-for-runtime-lto-using-nvjitlink-library)).
- **Cost.** NVRTC has a fixed cost of about 80 to 120 ms per call before any real work ([Bamberg, VLDB 2026](https://www.vldb.org/pvldb/vol19/p4658-schule.pdf)); a cuDF string kernel takes about 600 ms cold and about 3 ms to load from its cache ([NVIDIA, Aug 2025](https://developer.nvidia.com/blog/efficient-transforms-in-cudf-using-jit-compilation/)). In NVIDIA's sample timing the optimizer, not parsing, is most of the time ([Programming Guide §5.5](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compile-time.html)).
- **Speed knobs:** precompiled headers (`--pch`, CUDA 12.8+), `--minimal`, `--Ofast-compile` (CUDA 12.9+), `--split-compile`, and compiling everything in one call instead of many.
- **Caches come in three layers:** an in-process map, an application disk cache of cubins (CuPy, PyTorch Jiterator, Jitify, cuDF, `cuda.core`, Numba, CuTe DSL), and the driver's compute cache for PTX. A good key covers source, options, target, compiler version, headers and template names, and writes go through a temp file and a rename.
- **Where it is now (Nov 2026):** CUDA 13.5 ships NVRTC, nvJitLink, nvPTXCompiler and nvFatbin as version 13.5.37; `cuda.core` has built-in in-memory and on-disk program caches (13.3); cuDF replaced Jitify with its own RTCX library (26.08); nvJitLink can opt into the newer LLVM-based backend for pre-Blackwell GPUs (`-nvvm-latest`, 13.5) ([Release Notes 13.5](https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html)).

## ***The Problem***
---
*Offline compilation has to guess, ahead of time, every kernel a program might need. When the right kernel depends on data the program only sees at runtime, such as types, sizes, user expressions or query plans, the choice is between shipping a huge binary, running slow generic code, or compiling at runtime and paying for it.*

`nvcc` builds a [[CUDA Binary Compatibility and Fatbins|fatbin]] before the program ships. That works when the set of kernels is small and known. It breaks down in three common situations:

| Situation | Example | Why offline fails |
|---|---|---|
| Combinatorial explosion | Elementwise ops × dtypes × broadcasting in PyTorch; FFT sizes × callbacks in cuFFT | Precompiling every combination bloats binaries and the CUDA context ([[Instruction Cache and Code Size on GPUs]]) |
| Code that does not exist yet | A user's Python lambda, a SQL expression, a Triton-style autotuned tile | The source is written after the library ships ([[Query Compilation and JIT on GPUs]], [[Numba and CuPy]]) |
| Constants worth baking in | A matrix size, a stride, a filter literal | Known only at runtime, but a kernel with them as compile-time constants unrolls and specializes better ([[GEMM Autotuning and Kernel Selection]]) |

Runtime compilation answers all three, but it moves a compiler into the application's critical path. A cold compile costs from about 0.1 s to well over a second, which is longer than many kernels run. In PyTorch's own measurement, the first call of a jiterated `gcd` op took "over 2500 times as long" as the 58 µs precompiled kernel ([Jiterator, Jan 2022](https://dev-discuss.pytorch.org/t/keeping-pytorchs-ops-maintainable-the-jiterator/468)). So the real engineering problem is not "how do I call the compiler" but "how do I call it as rarely and as cheaply as possible, and reuse what it produced safely".

## ***Foundations***
---
*Know which library produces which artifact, which artifact to keep, and which version rules decide whether a kept artifact still works. Most runtime-compilation bugs are a version mismatch or a cache that kept the wrong thing.*

### The Four Libraries and the Driver

| Component | Input | Output | Ships as | Introduced |
|---|---|---|---|---|
| **NVRTC** (`libnvrtc`) | CUDA C++ source string, plus headers | PTX, cubin, LTO-IR (also Tile IR, OptiX IR) | Shared and static library, plus `nvrtc-builtins` | Preview in CUDA 7.0, 2015 ([NVIDIA](https://developer.nvidia.com/blog/?p=4187)) |
| **PTX Compiler API** (`nvPTXCompiler`) | PTX string | Cubin | Static library only | Documented from CUDA 11.1 ([User Guide 11.1](https://docs.nvidia.com/cuda/archive/11.1.1/pdf/PTX_Compiler_API_User_Guide.pdf)) |
| **nvJitLink** (`libnvJitLink`) | Cubin, PTX, LTO-IR, fatbin, object, library | Linked cubin (or PTX / LTO-IR with `-lto`) | Shared and static library | CUDA 12.0 |
| **nvFatbin** | Cubins, PTX, LTO-IR | A fatbin built at runtime | Library | CUDA 12.4 (see [[CUDA Binary Compatibility and Fatbins#Building Fatbins at Runtime with nvFatbin|Fatbins]]) |
| **Driver JIT** (`libcuda`) | PTX inside a module or fatbin | SASS, kept in the compute cache | Part of the driver | Since the start of CUDA |

Two points make this table make sense:

- **The toolkit libraries are versioned with the toolkit, not the driver.** That is the whole reason nvPTXCompiler and nvJitLink exist. The PTX Compiler API docs give the reasons plainly: the driver ties compiling and loading together, an older driver's JIT "may not" support the newest PTX, and "with CUDA driver, there is no control over caching of the JIT compilation results" ([PTX Compiler API v13.4](https://docs.nvidia.com/cuda/ptx-compiler-api/index.html)).
- **NVRTC is self-contained.** It "does not depend on any other libraries or headers from the CUDA toolkit" and runs without a GPU ([NVRTC docs](https://docs.nvidia.com/cuda/archive/13.4.3/nvrtc/index.html)). It only needs the matching `nvrtc-builtins` library, and "each NVRTC library is compatible only with the NVRTC-builtins library from the same CUDA toolkit" ([NVRTC 12.2](https://docs.nvidia.com/cuda/archive/12.2.2/pdf/NVRTC_User_Guide.pdf)).

### Three Things NVRTC Can Hand You

| Ask for | How | What you get | Use it when |
|---|---|---|---|
| **PTX** | `-arch=compute_XY` (default `compute_75` in 13.x) | Virtual assembly; the driver JITs it to SASS at load time | You want forward compatibility with GPUs you have not seen, or you will link with other PTX |
| **Cubin** | `-arch=sm_XY` | Finished SASS for one GPU; the driver loads it with no JIT | The common case for a cache: you know the GPU you are on |
| **LTO-IR** | `-dlto` (implies `-rdc=true`), then `nvrtcGetLTOIR` | Optimizer-level IR, only useful as input to nvJitLink with `-lto` | You will link it against prebuilt fragments and want cross-module inlining |

Sources: [NVRTC docs v13.4](https://docs.nvidia.com/cuda/archive/13.4.3/nvrtc/index.html). "No cubin is available if the value specified to `-arch` is a virtual architecture", and with `-dlto` no PTX or cubin is produced at all.

The cubin path matters more than it looks. CuPy compiles straight to SASS by default "to support CUDA Enhanced Compatibility" ([CuPy env vars](https://github.com/cupy/cupy/blob/main/docs/source/reference/environment.rst)), because PTX made by a newer NVRTC cannot be JIT-compiled by an older driver, while a cubin only needs a driver from the same major family ([CUDA Compatibility](https://docs.nvidia.com/deploy/cuda-compatibility/latest/minor-version-compatibility.html)). PyTorch's Jiterator makes the same choice: it emits SASS when NVRTC knows the GPU, and falls back to PTX only when the GPU is newer than its NVRTC ([`jit_utils.cpp`](https://github.com/pytorch/pytorch/blob/main/aten/src/ATen/native/cuda/jit_utils.cpp)).

### Version Rules

| Rule | Statement | Source |
|---|---|---|
| NVRTC soname | `libnvrtc.so.MAJOR` from CUDA 12 on (`nvrtc64_X0_0.dll` on Windows), so a client keeps working with a newer minor release of the same major | [NVRTC 11.6](https://docs.nvidia.com/cuda/archive/11.6.0/nvrtc/index.html), [NVRTC 12.2](https://docs.nvidia.com/cuda/archive/12.2.2/pdf/NVRTC_User_Guide.pdf) |
| NVRTC builtins | Must come from the same toolkit as `libnvrtc` | [NVRTC 12.2](https://docs.nvidia.com/cuda/archive/12.2.2/pdf/NVRTC_User_Guide.pdf) |
| nvJitLink minor versions | "Compatible across minor versions in a release, but may not be compatible across major versions"; objects from 12.0 and 12.1 link with 12.1 or later, not with 12.0 | [nvJitLink v13.5](https://docs.nvidia.com/cuda/nvjitlink/) |
| LTO-IR across majors | "Works for ELF and PTX inputs, but does not work with LTOIR inputs" | same |
| `a` targets | Linking `sm_90a`-style code against any other SM version always fails | same |
| Driver for the output | A cubin from a 13.x toolkit runs on any driver that meets the 13.x minimum; PTX from a newer toolkit needs a driver at least that new to JIT it | [CUDA Compatibility](https://docs.nvidia.com/deploy/cuda-compatibility/latest/minor-version-compatibility.html), [[CUDA Binary Compatibility and Fatbins#The Driver and Toolkit Rules|Fatbins]] |

In plain English: pin LTO-IR to one CUDA major version, keep nvJitLink at least as new as the newest toolkit that produced any LTO-IR you feed it, and prefer cubins for anything you cache to disk.

## ***How We Got Here***
---
*Runtime compilation started as a preview library in 2015, gained a linker that lived in the driver, then moved everything into toolkit libraries so the compatibility rules could hold. Since 2024 the work has been about compile speed and caching.*

```mermaid
timeline
    title Runtime compilation in CUDA
    2015 : CUDA 7.0 previews NVRTC
    2020 : CUDA 11.1 documents the PTX Compiler API : CUDA 11.2 offline device LTO : cuDF compiles UDF kernels with Jitify and NVRTC
    2021 : CUDA 11.4 previews JIT LTO inside the driver (cuLink)
    2022 : PyTorch Jiterator compiles rare elementwise ops with NVRTC
    2023 : CUDA 12.0 nvJitLink, driver JIT LTO deprecated
    2024 : CUDA 12.4 nvFatbin and NVRTC -minimal
    2025 : CUDA 12.8 NVRTC precompiled headers and device time trace : CUDA 12.9 --Ofast-compile
    2026 : CUDA 13.3 bundled headers and cuda.core program caches : cuDF 26.08 RTCX replaces Jitify : CUDA 13.5 nvJitLink -nvvm-latest
```

- **NVRTC (2015).** CUDA 7.0 shipped "the new Runtime Compilation library (nvrtc)" as "a preview feature" ([NVIDIA](https://developer.nvidia.com/blog/?p=4187)). The API has kept its shape since: create a program, compile with options, fetch the output.
- **Jitify.** NVRTC's rough edges (finding headers, instantiating templates, mangled names, caching) led NVIDIA to publish Jitify, a single-header wrapper; `jitify2` now handles "all NVRTC, nvJitLink, and CUDA Driver API calls" and "caching compiled kernels in memory and on disk" ([Jitify README](https://github.com/NVIDIA/jitify/blob/jitify2/README.md)). CuPy and cuDF used it for years.
- **The linker problem.** CUDA 11.2 added offline device LTO, and CUDA 11.4 previewed JIT LTO through the driver's `cuLink` APIs. Because that depended on an optimizer shipped inside the driver, it had no minor-version or backward-compatibility guarantees, and CUDA 12.0 deprecated it in favor of **nvJitLink**, a toolkit library ([NVIDIA, Jan 2023](https://developer.nvidia.com/blog/cuda-12-0-compiler-support-for-runtime-lto-using-nvjitlink-library)).
- **Users at scale.** PyTorch's Jiterator (Jan 2022) moved rarely used elementwise ops to NVRTC to cut binary and context size ([Jiterator](https://dev-discuss.pytorch.org/t/keeping-pytorchs-ops-maintainable-the-jiterator/468)); cuFFT and cuVS moved to LTO fragments linked by nvJitLink; cuDF made JIT a core path (see [[Query Compilation and JIT on GPUs#JIT in cuDF|Query Compilation]]).
- **Compile speed (2024 to 2026).** `-minimal` arrived in CUDA 12.4 (the `__CUDACC_RTC_MINIMAL__` macro is defined "since CUDA 12.4"), PCH and `--fdevice-time-trace` in 12.8, `--Ofast-compile` in 12.9, bundled headers in 13.3 ([NVRTC docs](https://docs.nvidia.com/cuda/nvrtc/index.html), [Features Archive](https://docs.nvidia.com/cuda/cuda-features-archive/index.html), [NVIDIA, Mar 2025](https://developer.nvidia.com/blog/optimizing-compile-times-for-cuda-c/)).

## ***How It Works***
---
*Source goes into NVRTC, comes out as PTX, a cubin or LTO-IR, optionally passes through nvJitLink, and is loaded with the driver API. Around that sits a cache keyed on everything that could change the output. The speed tricks attack either the compiler's front end (headers) or its optimizer.*

### The Whole Pipeline

```mermaid
flowchart LR
    subgraph app["Application"]
        GEN["Generate or pick source<br/>(template + runtime constants)"]
        KEY["Hash key:<br/>source, options, arch,<br/>compiler version, headers"]
    end
    subgraph cache["Kernel caches"]
        MEM{"In-process<br/>map?"}
        DISK{"Disk cache<br/>(cubin)?"}
    end
    subgraph tk["Toolkit libraries"]
        NVRTC["NVRTC"]
        JL["nvJitLink<br/>(-lto)"]
        FRAG[("Prebuilt<br/>LTO-IR fragments")]
    end
    subgraph drv["Driver"]
        LOAD["cuModuleLoadData /<br/>cuLibraryLoadData"]
        JIT["PTX JIT +<br/>compute cache"]
    end
    GEN --> KEY --> MEM
    MEM -- hit --> RUN["Launch kernel"]
    MEM -- miss --> DISK
    DISK -- hit --> LOAD
    DISK -- miss --> NVRTC
    NVRTC -- "cubin" --> LOAD
    NVRTC -- "PTX" --> JIT --> LOAD
    NVRTC -- "LTO-IR" --> JL
    FRAG --> JL
    JL -- "cubin" --> LOAD
    LOAD --> RUN
    NVRTC -. "write back" .-> DISK
    JL -. "write back" .-> DISK
```

The design rule in this picture: everything to the right of the disk cache is slow (tens of milliseconds to seconds), and everything to the left is fast (microseconds to a few milliseconds). Each layer exists to keep work from reaching the next.

### Compiling a Template Kernel with NVRTC

```cpp
const char* src = R"(
template <int N, typename T>
__global__ void scale(T* x, int n) {
  int i = blockIdx.x * blockDim.x + threadIdx.x;
  if (i < n) x[i] *= T(N);
})";
nvrtcProgram prog;
nvrtcCreateProgram(&prog, src, "scale.cu", 0, nullptr, nullptr);
nvrtcAddNameExpression(prog, "scale<4, float>");
const char* opts[] = {"--gpu-architecture=sm_90", "-std=c++17"};
nvrtcCompileProgram(prog, 2, opts);
const char* mangled;
nvrtcGetLoweredName(prog, "scale<4, float>", &mangled);
size_t n; nvrtcGetCUBINSize(prog, &n);
std::vector<char> cubin(n); nvrtcGetCUBIN(prog, cubin.data());
CUmodule mod; CUfunction fn;
cuModuleLoadData(&mod, cubin.data());
cuModuleGetFunction(&fn, mod, mangled);
nvrtcDestroyProgram(&prog);
```

Line by line, in plain words:

- **`src`**: the kernel as an ordinary C++ string. Here `N` is a template parameter, so the multiplier becomes a compile-time constant in the generated code. A real system would build this string at runtime.
- **`nvrtcCreateProgram`**: wraps the string as a program. The two `0, nullptr` arguments are an optional list of in-memory headers; only headers given here or found on include paths can be `#include`d.
- **`nvrtcAddNameExpression`**: tells NVRTC which template instance you want. It must be called before compiling, and it forces that instance to be generated.
- **`--gpu-architecture=sm_90`**: a real architecture, so NVRTC can emit a cubin and the driver will not JIT anything. `compute_90` would give PTX only.
- **`nvrtcCompileProgram`**: the expensive call. Only the output of the last compile on a program can be retrieved, and "NVRTC does not generate valid PTX when the compilation fails", so check the result and read `nvrtcGetProgramLog` on failure.
- **`nvrtcGetLoweredName`**: returns the mangled symbol (something like `_Z5scaleILi4EfEvPT0_i`) for the name you registered. You need it to find the kernel in the module. The string belongs to the program, so use it before `nvrtcDestroyProgram`.
- **`nvrtcGetCUBIN`**: copies out the SASS image. This is the thing to store in a disk cache.
- **`cuModuleLoadData` / `cuModuleGetFunction`**: driver API calls that load the image and look up the kernel; launch it with `cuLaunchKernel`.

API facts from [NVRTC docs v13.4](https://docs.nvidia.com/cuda/archive/13.4.3/nvrtc/index.html). On threads: "Multiple threads can invoke NVRTC API functions concurrently, as long as there is no race condition", meaning no two threads touch the same `nvrtcProgram` while one is compiling ([NVRTC 12.2](https://docs.nvidia.com/cuda/archive/12.2.2/pdf/NVRTC_User_Guide.pdf)). So the usual way to compile many kernels faster is one program per thread.

### Where the Compile Time Goes

NVIDIA's compile-time appendix shows a sample NVRTC `-time` breakdown: **front end 30 ms, NVVM optimizer 1000 ms, PTX translation 14 ms** ([Programming Guide §5.5, v13.5](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compile-time.html)). The front end (parsing headers and templates) grows with how much you `#include`; the optimizer grows with how much code survives into the kernel. Different knobs attack different phases, so measure first with `--time=<file>` (CSV per phase) or `--fdevice-time-trace=<file>` (a Chrome or Perfetto trace) ([NVIDIA, Mar 2025](https://developer.nvidia.com/blog/optimizing-compile-times-for-cuda-c/)).

The cost model a cache lives by:

$$
T_{\text{startup}} = k_{\text{miss}} \cdot C_{\text{compile}} + k_{\text{hit}} \cdot L_{\text{load}}
$$

In plain English: start-up time is the number of kernels that must be compiled times the cost of a compile, plus the number found in the cache times the cost of loading one.

Worked example with cuDF's published numbers, $C_{\text{compile}} \approx 600$ ms and $L_{\text{load}} \approx 3$ ms, with cached kernels around 130 KB each ([NVIDIA, Aug 2025](https://developer.nvidia.com/blog/efficient-transforms-in-cudf-using-jit-compilation/)). A workload that needs 50 distinct kernels:

| State | Calculation | Start-up cost |
|---|---|---|
| Cold (empty cache) | $50 \times 600$ ms | 30 s |
| Warm (all cached) | $50 \times 3$ ms | 0.15 s |
| Disk used | $50 \times 130$ KB | about 6.5 MB |

A 200× difference for 6.5 MB of disk is why nobody ships runtime compilation without a cache. It also shows what matters most: cache hit rate across processes and machines, not the speed of any one compile.

### NVRTC Options That Buy Time

| Option | Attacks | What it does | Catch |
|---|---|---|---|
| `--pch` (auto) or `--create-pch` / `--use-pch` | Front end | Saves the parsed state of a common header prefix and reuses it | "PCH files must be created and used in the same dynamic instance of the NVRTC library", so they help many compiles in one process, not across runs; PCH "serializes frontend processing", which hurts many concurrent NVRTC threads ([NVRTC docs](https://docs.nvidia.com/cuda/nvrtc/index.html), [§5.5](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compile-time.html)) |
| `--minimal` | Fixed cost | Leaves out textures, surfaces, device-side launch and some runtime types | NVIDIA's own appendix says both "tens of microseconds" and "tens of milliseconds" for the saving ([§5.5](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compile-time.html)) |
| `--Ofast-compile={0,min,mid,max}` | Optimizer | Skips expensive optimizations; `max` "disabling many optimizations" | Slower kernels; measure the run-time cost |
| `--split-compile=<n>` | Optimizer | Runs optimization on `n` threads (0 = all cores, 1 = off) | Little run-time effect, more CPU |
| `-gen-opt-lto` | Link step | Optimizes before emitting LTO-IR | The optimizer runs twice and "may change the generated machine code" |
| `--no-cache` | n/a | "Disable the use of cache for both ptx and cubin code generation" | The option implies NVRTC keeps a cache of its own; the guide lists a Caching section, but its text could not be read for this note ([NVRTC 13.5](https://docs.nvidia.com/cuda/nvrtc/index.html)) |
| One call for many kernels | Fixed cost | Put all needed kernels in one program | Bamberg, TPC-H Q8 (seven kernels): one fused call took 91 to 98 ms vs ~420 ms for one call per kernel, and nvcc took about 0.5 to 3.8 s ([VLDB 2026](https://www.vldb.org/pvldb/vol19/p4658-schule.pdf)) |

The PCH heap is a practical gotcha: if creating a PCH fails with `NVRTC_ERROR_PCH_CREATE_HEAP_EXHAUSTED`, ask `nvrtcGetPCHHeapSizeRequired` and grow it with `nvrtcSetPCHHeapSize` ([NVRTC docs](https://docs.nvidia.com/cuda/archive/13.4.3/nvrtc/index.html)). CuPy exposes PCH as `CUPY_NVRTC_USE_PCH=1` and recommends it exactly when many kernels compile at once, for example with an empty cache ([CuPy env vars](https://github.com/cupy/cupy/blob/main/docs/source/reference/environment.rst)).

### Linking Fragments at Runtime with nvJitLink

The alternative to compiling a whole kernel at runtime is to compile the heavy, generic parts offline as LTO-IR and generate only small glue code at runtime. nvJitLink then links and optimizes across both, so the glue can be inlined into the library code as if they had been written together.

```cpp
// glue_ltoir came from NVRTC with "-dlto" and nvrtcGetLTOIR
nvJitLinkHandle h;
const char* lopts[] = {"-lto", "-arch=sm_90"};
nvJitLinkCreate(&h, 2, lopts);
nvJitLinkAddData(h, NVJITLINK_INPUT_LTOIR, lib_ltoir, lib_size, "library");
nvJitLinkAddData(h, NVJITLINK_INPUT_LTOIR, glue_ltoir, glue_size, "glue");
nvJitLinkComplete(h);
size_t sz; nvJitLinkGetLinkedCubinSize(h, &sz);
std::vector<char> cubin(sz); nvJitLinkGetLinkedCubin(h, cubin.data());
nvJitLinkDestroy(&h);
```

- **`-lto`**: link-time optimization across all inputs. Without it, nvJitLink is a plain linker.
- **`-arch=sm_90`**: required; the target for the final cubin.
- **`nvJitLinkAddData(..., NVJITLINK_INPUT_LTOIR, ...)`**: adds an input and says what kind it is. Other kinds are `CUBIN`, `PTX`, `FATBIN`, `OBJECT`, `LIBRARY`, `INDEX` and `ANY`.
- **`nvJitLinkComplete`**: does the link and optimization; this is the slow step. On failure, read `nvJitLinkGetErrorLog`.
- **`nvJitLinkGetLinkedCubin`**: the result, loaded with `cuModuleLoadData` like any other cubin, and cached like one.

Useful options ([nvJitLink v13.5](https://docs.nvidia.com/cuda/nvjitlink/)): `-kernels-used=<name>` and `-variables-used=<name>` let the linker drop everything else, which shrinks both the link time and the output; `-split-compile` and the more aggressive `-split-compile-extended` parallelize the LTO optimizer; `-Ofc` trades code quality for link speed; `-ptx` emits PTX instead of a cubin (only with `-lto`); `-nvvm-latest` opts into the newest NVVM backend for pre-Blackwell targets. NVIDIA's examples of the payoff: cuFFT callbacks inlined this way ran nearly 2× faster than indirect calls, and building FFT kernels at runtime gave up to 3× on sizes under 8K ([NVIDIA, Jan 2023](https://developer.nvidia.com/blog/cuda-12-0-compiler-support-for-runtime-lto-using-nvjitlink-library)). See [[Linking and LTO]] for how LTO works on CPUs and [[FFT on GPUs]] for cuFFT's LTO callbacks.

### Kernel Caches - Three Layers

```mermaid
sequenceDiagram
    participant A as Application
    participant M as In-process map
    participant D as Disk cache
    participant N as NVRTC / nvJitLink
    participant V as Driver
    A->>M: lookup(key)
    alt hit
        M-->>A: CUfunction (microseconds)
    else miss
        A->>D: read file named by hash(key)
        alt hit
            D-->>A: cubin bytes
            A->>V: cuModuleLoadData (about 1 to 3 ms)
        else miss
            A->>N: compile and link (0.1 to 1 s)
            N-->>A: cubin
            A->>D: write temp file, then rename
            A->>V: cuModuleLoadData
        end
        V-->>A: CUfunction
        A->>M: insert(key)
    end
```

| Layer | Holds | Lives | Invalidated by |
|---|---|---|---|
| In-process map | Loaded `CUfunction`s or modules, keyed by a small user key | One process | Process exit |
| Application disk cache | Cubins (sometimes LTO-IR), named by a hash of the key | Across runs, often in `~/.cache` | Anything the key covers: source, options, compiler version |
| Driver compute cache | SASS the driver JIT-compiled from PTX | Across runs, `~/.nv/ComputeCache` by default | Every driver upgrade wipes it ([[CUDA Binary Compatibility and Fatbins#JIT and the Compute Cache|Fatbins]]) |

A cache of cubins keyed on the NVRTC version keeps working across driver upgrades within a major family, because cubins do not need the driver's JIT. A PTX-only design leans on the driver's cache and pays the full JIT again after every driver update. That is another reason libraries cache cubins.

### Designing a Cache Key

A key has to change whenever the output could change, and stay the same otherwise. The general theory is in [[Persistent Compiler Caches#The Cache Key|Persistent Compiler Caches]]; for GPU kernels the inputs are:

| Key input | Why | Example of a miss done wrong |
|---|---|---|
| Source text | The kernel itself | A literal leaks into the source, so `x > 5` and `x > 6` compile separately |
| Options | `-O`, `-arch`, `-ftz`, `-D` macros change code | Turning on `-lineinfo` silently reuses an optimized cubin |
| Target (`sm_XY`) | A cubin is per architecture | A cubin for 9.0 loaded on a 12.0 GPU fails to load |
| Compiler identity | A new NVRTC may generate different code | Toolkit upgrade serves cubins from the old compiler forever |
| Headers | An `#include` can change without the source changing | A library upgrade changes a header, the cache never notices |
| Template / name expressions | Different instances, different mangled names | Two instances share an entry |

CuPy's key shows how far a careful implementation goes ([`compiler.py`](https://github.com/cupy/cupy/blob/main/cupy/cuda/compiler.py)): it hashes the architecture, options, NVRTC version, backend and bundled-header flag; the result of **preprocessing an empty file** with those options, which catches compiler-internal version changes that a version number might miss; a key for the headers; the source; and the sorted name expressions. The file is named by that hash plus `.cubin` or `.ltoir`.

PyTorch's Jiterator instead spells the key into the file name: `<kernel>_arch<major>.<minor>_nvrtc<major>.<minor>_<ptx|sass>_<source length>_<SHA-1 of source>` ([`jit_utils.cpp`](https://github.com/pytorch/pytorch/blob/main/aten/src/ATen/native/cuda/jit_utils.cpp)). It writes to `<path>_tmp_<pid>` and then renames it into place, so a reader never sees a half-written file even with several processes compiling at once. `cuda.core`'s `FileStreamProgramCache` does the same, "so concurrent readers never observe a partially-written entry" ([cuda.core docs](https://nvidia.github.io/cuda-python/cuda-core/latest/generated/cuda.core.utils.FileStreamProgramCache.html)).

### How Real Libraries Cache

| Library | Compiler | Disk location (default) | Controls | Key notes |
|---|---|---|---|---|
| **CuPy** | NVRTC (Jitify for headers) | `~/.cupy/kernel_cache` | `CUPY_CACHE_DIR`, `CUPY_CACHE_IN_MEMORY=1`, `CUPY_NVRTC_USE_PCH=1`, `CUPY_COMPILE_WITH_PTX=1`, `CUPY_CACHE_SAVE_CUDA_SOURCE=1` | Hash of the inputs above; cubin by default ([env vars](https://github.com/cupy/cupy/blob/main/docs/source/reference/environment.rst)) |
| **PyTorch Jiterator** | NVRTC | `$XDG_CACHE_HOME/torch/kernels` or `~/.cache/torch/kernels` | `PYTORCH_KERNEL_CACHE_PATH`, `USE_PYTORCH_KERNEL_CACHE=0` to disable | Key in file name; temp file then rename ([`jit_utils.cpp`](https://github.com/pytorch/pytorch/blob/main/aten/src/ATen/native/cuda/jit_utils.cpp)) |
| **Jitify2** | NVRTC, nvJitLink | Optional directory, e.g. `get_user_cache_dir("my_jit_cache")` | `ProgramCache<Key>(max_size, ...)`; user-defined keys skip hashing | Offline `jitify2_preprocess` bakes headers into the binary ([user guide](https://github.com/NVIDIA/jitify/blob/jitify2/jitify2_user_guide.md)) |
| **cuDF** | NVRTC via RTCX (26.08+), LTO-IR fragments | `LIBCUDF_KERNEL_CACHE_PATH` | Cache management functions; 26.08 "Improve cuDF's Kernel Cache Directory Resolution" | ~600 ms cold, ~3 ms cached, ~130 KB per kernel ([NVIDIA](https://developer.nvidia.com/blog/efficient-transforms-in-cudf-using-jit-compilation/), [26.08](https://newreleases.io/project/github/rapidsai/cudf/release/v26.08.00)) |
| **cuda.core** (CUDA Python) | NVRTC, NVVM, nvJitLink | `~/.cache/cuda-python/program-cache` | `Program.compile(cache=...)`; `InMemoryProgramCache` (LRU, one process), `FileStreamProgramCache` (disk, cross-process, soft size cap, LRU by access time) | Keys pin the NVRTC version; nvJitLink entries are "deliberately driver-version independent" ([docs](https://nvidia.github.io/cuda-python/cuda-core/latest/generated/cuda.core.utils.FileStreamProgramCache.html)) |
| **Numba (numba-cuda)** | NVVM | `__pycache__` next to the source, else `~/.cache/numba` | `@cuda.jit(cache=True)` | One cache file per compute capability ([docs](https://nvidia.github.io/numba-cuda/user/caching.html)) |
| **CuTe DSL** | MLIR to cubin | `/tmp/<user>/cutlass_python_cache` | `CUTE_DSL_CACHE_DIR`, `CUTE_DSL_DISABLE_FILE_CACHING` | Key hashes the generated MLIR, the DSL's Python sources, shared libraries and environment variables ([CUTLASS 4.5 docs](https://docs.nvidia.com/cutlass/4.5.3/media/docs/pythonDSL/cute_dsl_general/dsl_jit_caching.html)) |

Two lessons from the table. First, the default directory matters: CuTe DSL's default is under `/tmp`, which the system may clear, so its docs tell users to point it at a persistent directory, and every container deployment of any of these needs a mounted volume or it starts cold every time. Second, a key can only include what the library can see: CuTe DSL regenerates the MLIR on every call precisely because Python globals can change the kernel without changing the source, and it hashes the result.

### The AMD Counterpart - HIPRTC and Comgr

AMD's [[ROCm and HIP|HIP]] mirrors the design closely. HIPRTC has the same create, add name expression, compile, get code, destroy flow; `--gpu-architecture` (same as `--offload-arch`) picks a `gfx` target; `-fgpu-rdc` emits LLVM bitcode instead of a binary, and `hiprtcLinkCreate` / `AddData` / `Complete` link bitcode at runtime. Caching happens one layer down, in the Comgr library: "To force full recompilation for each HIPRTC API invocation, set `AMD_COMGR_CACHE=0`." Bitcode compatibility is stricter than NVIDIA's LTO-IR rule: it is guaranteed only when the producing ROCm version matches the runtime compiler ([HIPRTC guide, ROCm 7.14](https://rocm.docs.amd.com/projects/HIP/en/docs-7.14.0/how-to/hip_rtc.html)). CuPy's AMD path caches HIPRTC output as `.hsaco` files with the same hashing scheme ([`compiler.py`](https://github.com/cupy/cupy/blob/main/cupy/cuda/compiler.py)).

## ***Where It Is Now***
---
*As of November 2026, the runtime toolchain is a stable set of versioned libraries, and the action is in packaging (no toolkit needed on the target), shared caches built into NVIDIA's own Python stack, and libraries building their own runtime layers on top.*

- **CUDA 13.5 (Nov 2026).** NVRTC, nvJitLink, nvPTXCompiler and nvFatbin all ship as 13.5.37. nvJitLink and [[libNVVM and the NVVM IR|libNVVM]] gained opt-in use of the newer LLVM-based backend for pre-Blackwell GPUs (`-nvvm-latest`, "a no-op on Blackwell and later"). CUDA-GDB now preserves NVRTC input source for debugging JIT-compiled kernels when `-G` or `-lineinfo` is on, and `nvprune --precompile` turns shipped PTX into SASS at packaging time to remove runtime JIT ([Release Notes 13.5](https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html), [nvJitLink](https://docs.nvidia.com/cuda/nvjitlink/)).
- **Bundled headers (13.3+).** NVRTC carries "a set of CUDA Toolkit headers and CUDA C++ Core Libraries (CCCL) within libnvrtc-builtins", installed with `nvrtcInstallBundledHeaders` or `--use-bundled-headers=<dir>` ([NVRTC docs](https://docs.nvidia.com/cuda/nvrtc/index.html)); 13.5's `cuda.core` exposes this as `ProgramOptions.use_bundled_headers`. NVIDIA notes this needs no full CUDA Toolkit installation, so a Python package can JIT code that includes CUDA or CCCL headers on a machine with only the driver and the NVRTC wheel.
- **Caching moves into the platform.** `cuda.core` 1.0 (CUDA 13.3) added `cache=` to `Program.compile()` with in-memory and on-disk caches, and 13.4's `cuda.core` 1.1.1 "hardens program-cache permissions" ([Features Archive](https://docs.nvidia.com/cuda/cuda-features-archive/index.html)). CUDA Tile Python 1.6 added a `cutile-cache log` command ([[CUDA Tile and cuTile]]).
- **Libraries own their runtime layer.** cuDF 26.08 introduced **LibRTCX**, replaced Jitify with it, added LTO transform kernels, let NVRTC choose its automatic PCH directory, and prepared RTCX "for standalone usage" ([cuDF 26.08](https://newreleases.io/project/github/rapidsai/cudf/release/v26.08.00)). CuPy's current docs expose NVRTC PCH through `CUPY_NVRTC_USE_PCH` (CUDA 12.8+).
- **The floor is still about 100 ms.** Whole-query engines still measure NVRTC's fixed cost at 80 to 120 ms per call, and the best published response is to fuse compiles and cache aggressively, not a faster compiler ([Bamberg, VLDB 2026](https://www.vldb.org/pvldb/vol19/p4658-schule.pdf)).

## ***Trade-offs & Open Problems***
---
*Runtime compilation trades a first-run delay and operational complexity (caches, versions, disk) for smaller binaries and faster, more specialized kernels. Most open problems are about the first run and about caches that silently go stale or miss.*

- **First-run latency.** Even with PCH and `-Ofc`, a cold compile is tens to hundreds of milliseconds. Fixes are all workarounds: prewarm caches at install time, ship a pre-populated cache (see [[Kernel Cache Prewarming and Shipping JIT Caches]]), compile in a background thread and run a generic kernel meanwhile, or fall back to an interpreter (PG-Strom's choice, see [[Query Compilation and JIT on GPUs]]).
- **PCH versus parallelism.** PCH speeds up one thread's compiles but "serializes frontend processing", so a service compiling on many threads may be faster without it. And PCH files die with the process, so they never help across runs.
- **Speed versus code quality.** `--Ofast-compile=max` and `-split-compile-extended` can make the kernel slower, which defeats the point when the reason for JIT was a faster specialized kernel.
- **Cache correctness.** A key that misses an input (a header, a macro, the compiler build) serves stale code with no error. CuPy's preprocess-an-empty-file trick and CuTe DSL's hashing of its own sources and libraries exist because version numbers alone were not enough.
- **Cache hygiene.** Of the disk caches above, only `cuda.core` documents an on-disk size cap (Jitify's `max_size` bounds its in-memory cache), `/tmp` defaults vanish, home directories on network filesystems are slow, and multiple processes writing at once need atomic renames. `cuda.core`'s soft cap can briefly be exceeded under concurrent writers, and its writes are not crash-durable.
- **Version coupling.** LTO-IR only links within one CUDA major version, `a` targets link with nothing else, and HIPRTC bitcode needs an exact ROCm match, so prebuilt fragments must be rebuilt for each major toolkit.
- **Doc drift.** NVIDIA's compile-time appendix gives two different sizes for the `-minimal` saving, and the NVRTC HTML guide's later sections (versioning, caching, thread safety) are hard to find in current releases; this note cites the 12.2 PDF for thread safety and the 11.6 page for sonames.
- **Security.** A disk cache is code that will be loaded and run. Shared or world-writable cache directories let one user plant kernels for another; `cuda.core` tightened its cache permissions in 13.4 for this reason ([Features Archive](https://docs.nvidia.com/cuda/cuda-features-archive/index.html)). See [[Persistent Compiler Caches#Security|Persistent Compiler Caches]].

## ***Resources***
---
*Primary docs first, then the posts from the teams that built the libraries, then the source code of the caches, which is often the only precise description of the key.*

- [NVRTC User Guide](https://docs.nvidia.com/cuda/nvrtc/index.html): NVIDIA, v13.5. API, options, PCH, bundled headers, `--no-cache`.
- [NVRTC User Guide v13.4.3](https://docs.nvidia.com/cuda/archive/13.4.3/nvrtc/index.html): output kinds, default `-arch`, PCH heap API.
- [NVRTC User Guide 12.2 (PDF)](https://docs.nvidia.com/cuda/archive/12.2.2/pdf/NVRTC_User_Guide.pdf) and [11.6](https://docs.nvidia.com/cuda/archive/11.6.0/nvrtc/index.html): versioning, builtins, thread safety, stack size.
- [nvJitLink](https://docs.nvidia.com/cuda/nvjitlink/): NVIDIA, v13.5. API, options, compatibility rules.
- [PTX Compiler APIs](https://docs.nvidia.com/cuda/ptx-compiler-api/index.html): NVIDIA, v13.4. Why PTX compilation moved out of the driver.
- [CUDA Programming Guide §5.5, Improving CUDA Compilation Time](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compile-time.html): NVIDIA, v13.5. `-time` breakdown, PCH, `-minimal`, `-Ofc`, split compile.
- [CUDA 12.0 Compiler Support for Runtime LTO Using nvJitLink Library](https://developer.nvidia.com/blog/cuda-12-0-compiler-support-for-runtime-lto-using-nvjitlink-library): Sundaram et al., NVIDIA, Jan 2023.
- [Optimizing Compile Times for CUDA C++](https://developer.nvidia.com/blog/optimizing-compile-times-for-cuda-c/): Gupta et al., NVIDIA, Mar 2025. `--fdevice-time-trace` with NVRTC.
- [Efficient Transforms in cuDF Using JIT Compilation](https://developer.nvidia.com/blog/efficient-transforms-in-cudf-using-jit-compilation/): Ayantunde, Wendt and Kimball, NVIDIA, Aug 2025.
- [CUDA Toolkit 13.5 Release Notes](https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html) and [CUDA Features Archive](https://docs.nvidia.com/cuda/cuda-features-archive/index.html).
- [Jitify2 README](https://github.com/NVIDIA/jitify/blob/jitify2/README.md) and [user guide](https://github.com/NVIDIA/jitify/blob/jitify2/jitify2_user_guide.md).
- [cuDF 26.08 release notes](https://newreleases.io/project/github/rapidsai/cudf/release/v26.08.00): RTCX, LTO transforms, cache directory resolution.
- [CuPy environment variables](https://github.com/cupy/cupy/blob/main/docs/source/reference/environment.rst) and [`cupy/cuda/compiler.py`](https://github.com/cupy/cupy/blob/main/cupy/cuda/compiler.py): cache directory, PCH, cache key.
- [Keeping PyTorch's Ops Maintainable: The Jiterator](https://dev-discuss.pytorch.org/t/keeping-pytorchs-ops-maintainable-the-jiterator/468): ngimel, Jan 2022; [`jit_utils.cpp`](https://github.com/pytorch/pytorch/blob/main/aten/src/ATen/native/cuda/jit_utils.cpp) for the on-disk cache.
- [cuda.core FileStreamProgramCache](https://nvidia.github.io/cuda-python/cuda-core/latest/generated/cuda.core.utils.FileStreamProgramCache.html), [numba-cuda caching](https://nvidia.github.io/numba-cuda/user/caching.html), [CuTe DSL JIT caching](https://docs.nvidia.com/cutlass/4.5.3/media/docs/pythonDSL/cute_dsl_general/dsl_jit_caching.html).
- [HIPRTC programming guide](https://rocm.docs.amd.com/projects/HIP/en/docs-7.14.0/how-to/hip_rtc.html): AMD, ROCm 7.14.
- [Alwahibi, Jangebashvili and Schüle, VLDB 2026](https://www.vldb.org/pvldb/vol19/p4658-schule.pdf): NVRTC fixed cost and fused compilation.

## ***Related Notes***
---
*The notes on what gets compiled, what consumes the output, and the CPU-side ideas these caches borrow.*

- [[Query Compilation and JIT on GPUs]] — The biggest user of this toolchain: databases generating kernels per query.
- [[CUDA Binary Compatibility and Fatbins]] — Driver rules, the compute cache, and nvFatbin for packaging runtime output.
- [[PTX and SASS]] — The two code formats NVRTC emits and the driver loads.
- [[Numba and CuPy]] — Python JITs built on NVVM and NVRTC, with their own caches.
- [[libNVVM and the NVVM IR]] — The NVVM optimizer as a library: IR in, PTX or LTO-IR out.
- [[Triton]] — A different runtime compiler stack with its own kernel cache.
- [[CUDA Tile and cuTile]] — Tile IR, another output NVRTC and the driver now handle.
- [[ROCm and HIP]] — HIPRTC and Comgr on AMD.
- [[FFT on GPUs]] — cuFFT's LTO callbacks, linked with nvJitLink at plan time.
- [[Device-Side Math Libraries (MathDx)]] — Device-side libraries often used from NVRTC-compiled kernels.
- [[GEMM Autotuning and Kernel Selection]] — Specializing kernels at runtime and remembering the winners.
- [[Kernel Fusion]] — What runtime compilation makes possible for arbitrary expressions.
- [[Instruction Cache and Code Size on GPUs]] — Why shipping every kernel offline does not scale.
- [[CUDA Programming Model]] — The driver API used to load and launch compiled modules.
- [[JIT Compilation]] — The CPU-side theory of compiling at runtime.
- [[Linking and LTO]] — Link-time optimization, which nvJitLink brings to runtime.
- [[Persistent Compiler Caches]] — Cache keys, toolchain identity and cache security in ccache, sccache and friends.
- [[GPU Kernel Compilers]] — The compiler-side view of GPU code generation.
- [[Deploying CUDA in Containers and Clusters]] — Keeping JIT caches alive across short-lived containers.
- [[Kernel Cache Prewarming and Shipping JIT Caches]] — Compiling once per hardware target and shipping the caches to a fleet.
