---
tags:
  - gpu-programming
  - cuda
  - compilers
  - nvvm
  - libnvvm
  - llvm
  - ptx
  - lto
status: complete
sources:
  - https://docs.nvidia.com/cuda/libnvvm-api/index.html
  - https://docs.nvidia.com/cuda/archive/12.2.2/libnvvm-api/index.html
  - https://docs.nvidia.com/cuda/nvvm-ir-spec/
  - https://docs.nvidia.com/cuda/archive/13.0.2/nvvm-ir-spec/index.html.md
  - https://docs.nvidia.com/cuda/archive/13.4.2/nvvm-ir-spec/index.html
  - https://docs.nvidia.com/cuda/cuda-features-archive/index.html
  - https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compile-time.html
  - https://developer.nvidia.com/cuda-llvm-compiler
  - https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support
  - https://developer.nvidia.com/blog/understanding-ptx-the-assembly-language-of-cuda-gpu-computing
  - https://blog.llvm.org/2011/12/nvidia-cuda-41-compiler-now-built-on.html
  - https://nvidianews.nvidia.com/news/nvidia-contributes-cuda-compiler-to-open-source-community
  - https://github.com/NVIDIA/numba-cuda/blob/main/numba_cuda/numba/cuda/cudadrv/nvvm.py
  - https://nvidia.github.io/cuda-python/cuda-core/latest/generated/cuda.core.Program.html
  - https://github.com/JuliaGPU/NVVM.jl
  - https://arxiv.org/pdf/1712.03112
  - https://rust-gpu.github.io/Rust-CUDA/cuda/pipeline.html
  - https://lib.rs/crates/rustc_codegen_nvvm
  - https://llvm.org/devmtg/2025-10/slides/lightning_talks/chen_dakkak.pdf
  - https://mlir.llvm.org/docs/Dialects/NVVMDialect
  - https://blog.rust-lang.org/2026/05/01/nvptx-baseline-update/
  - https://developer.nvidia.com/blog/introducing-cuda-rust-two-tracks-for-writing-gpu-kernels/
  - https://github.com/NVIDIA/cuda-samples/blob/master/Samples/7_libNVVM/README.md
created: 2026-12-12
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Five Things Called NVVM|Five Things Called NVVM]]
    - [[#Where libNVVM Sits in the Toolchain|Where libNVVM Sits in the Toolchain]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#What Makes LLVM IR Into NVVM IR|What Makes LLVM IR Into NVVM IR]]
    - [[#A Minimal NVVM IR Kernel|A Minimal NVVM IR Kernel]]
    - [[#The Two Dialects|The Two Dialects]]
    - [[#The libNVVM API Line by Line|The libNVVM API Line by Line]]
    - [[#Compile Options|Compile Options]]
    - [[#PTX or LTO-IR|PTX or LTO-IR]]
    - [[#Where the Compile Time Goes|Where the Compile Time Goes]]
    - [[#How Frontends Feed It|How Frontends Feed It]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*libNVVM is the closed-source NVIDIA library that takes LLVM-style IR and turns it into PTX (or LTO-IR). It is the same optimizer and code generator `nvcc` and NVRTC use, packaged so other languages can reach it without writing their own PTX generator.*

- **NVVM IR** is a restricted, annotated form of [[LLVM]] IR with fixed address-space numbers, one data layout, one target triple (`nvptx64-*-cuda`) and kernels marked through `!nvvm.annotations` metadata ([NVVM IR spec v13.5](https://docs.nvidia.com/cuda/nvvm-ir-spec/)).
- **libNVVM** (header `nvvm.h`, API v4.0) has a small C API: create a program, add modules, verify, compile, read the result and the log ([libNVVM API v13.5](https://docs.nvidia.com/cuda/libnvvm-api/index.html)).
- **Two dialects.** The *LLVM 7 dialect* is based on LLVM 7.0.1 and works for every supported GPU. The *modern dialect* tracks a recent LLVM release (LLVM 22.1.0 as of CUDA 13.4/13.5) and only targets Blackwell and later (`compute_100`+) ([NVVM IR spec](https://docs.nvidia.com/cuda/nvvm-ir-spec/)).
- **Outputs.** PTX by default; LTO-IR with `-gen-lto`, which [[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches|nvJitLink]] can link and optimize across modules.
- **Who uses it.** `nvcc` and NVRTC internally; numba-cuda (it downgrades LLVM 15 text IR to the LLVM 7 dialect); `cuda.core`'s `Program(code_type="nvvm")`; Rust-CUDA's `rustc_codegen_nvvm`; Julia's NVVM.jl wrapper. CUDA.jl, Triton and Mojo instead use upstream LLVM's open NVPTX backend.
- **CUDA 13.5 (Nov 2026)** added `-nvvm-latest`, which "previews this newer NVVM on all GPU architectures" and is "a no-op on Blackwell and later" ([libNVVM API v13.5](https://docs.nvidia.com/cuda/libnvvm-api/index.html)).

## ***The Problem***
---
*Every new GPU language needs a way to emit PTX. Writing a PTX code generator by hand is a lot of work, and the result rarely matches NVIDIA's own optimizer, so NVIDIA ships its optimizer as a library with a documented input language.*

A compiler for a GPU language (Python kernels, Julia, Rust, a database's generated query code) has to end at [[PTX and SASS|PTX]], the virtual ISA the driver accepts. There are three ways to get there:

| Route | What you write | What you get | Catch |
|---|---|---|---|
| Hand-written PTX emitter | Your own instruction selection, register handling, control flow lowering | Full control | You re-implement an optimizing back end; NVIDIA advises against it |
| Upstream LLVM NVPTX back end | LLVM IR at whatever LLVM version you ship | Open source, current LLVM | Not NVIDIA's production optimizer; you own the LLVM build |
| **libNVVM** | NVVM IR (LLVM IR under extra rules) | NVIDIA's own optimizer and PTX generator, the one `nvcc` uses | Closed source, and pre-Blackwell input is pinned to LLVM 7.0.1 IR |

NVIDIA's own advice is direct: "Developers interested in making DSLs should explore NVVM IR and libNVVM", because "these will likely be preferable to implementing bespoke PTX generation" ([NVIDIA blog, Mar 2025](https://developer.nvidia.com/blog/understanding-ptx-the-assembly-language-of-cuda-gpu-computing)).

The hard part is not the API, which is a dozen functions. It is the input contract: NVVM IR fixes the LLVM version, so a frontend built on a newer LLVM has to translate its IR down, or use the modern dialect and give up pre-Blackwell GPUs.

## ***Foundations***
---
*"NVVM" names five different things, and mixing them up is the most common confusion around this topic. Once they are separated, libNVVM is easy to place: it sits between a frontend's IR and PTX, exactly where NVRTC's own optimizer sits.*

### Five Things Called NVVM

| Name | What it is | Open? | Where it lives |
|---|---|---|---|
| **NVVM** (the compiler) | NVIDIA's LLVM-based optimizer and PTX generator inside `nvcc` and NVRTC; shows up as "NVVM Optimizer" in `-time` output | No | CUDA Toolkit |
| **libNVVM** | That compiler as a C library (`nvvm.h`, `libnvvm.so`) | No (binary + docs + samples) | CUDA Toolkit `nvvm/` |
| **NVVM IR** | The input language libNVVM accepts: LLVM IR with rules | Spec is public | [NVVM IR spec](https://docs.nvidia.com/cuda/nvvm-ir-spec/) |
| **`llvm.nvvm.*` intrinsics** | NVIDIA-specific intrinsics in LLVM IR, e.g. `llvm.nvvm.read.ptx.sreg.tid.x`; understood both by libNVVM and by upstream LLVM's NVPTX back end | Yes (upstream) | LLVM ([[LLVM#LLVM IR in One Page|LLVM note]]) |
| **MLIR NVVM dialect** | "MLIR's LLVM-IR-based, NVIDIA-specific backend dialect"; ops like `nvvm.barrier` usually map to one `llvm.nvvm.*` intrinsic, then go through the **NVPTX** back end | Yes (upstream) | [MLIR docs](https://mlir.llvm.org/docs/Dialects/NVVMDialect), [[MLIR]] |

In plain words: only the first two are NVIDIA's closed compiler. A project that says it "targets NVVM" through [[MLIR]] (Mojo, Triton's lowering) is usually using the open NVPTX back end, not libNVVM. A project that links `libnvvm.so` (numba-cuda, Rust-CUDA) is using NVIDIA's compiler.

### Where libNVVM Sits in the Toolchain

NVIDIA describes the CUDA compiler as "based on the widely used LLVM open source compiler infrastructure", with libNVVM provided "for developers who generate PTX from NVVM IR" and libdevice as "math function libraries in LLVM bitcode format" (`libdevice.*.bc`) ([CUDA LLVM Compiler](https://developer.nvidia.com/cuda-llvm-compiler)).

```mermaid
flowchart LR
    subgraph FE["Frontends"]
        CPP["CUDA C++<br/>(nvcc, NVRTC)"]
        NB["numba-cuda<br/>(llvmlite IR)"]
        RS["Rust-CUDA<br/>rustc_codegen_nvvm"]
        CC["cuda.core<br/>Program code_type=nvvm"]
    end
    LD[("libdevice.bc<br/>math functions")]
    NVVM["libNVVM<br/>NVVM optimizer + PTX generator"]
    CPP --> NVVM
    NB --> NVVM
    RS --> NVVM
    CC --> NVVM
    LD -. "lazy add" .-> NVVM
    NVVM -- "default" --> PTX["PTX"]
    NVVM -- "-gen-lto" --> LTO["LTO-IR"]
    PTX --> DRV["ptxas or driver JIT<br/>→ SASS"]
    LTO --> JL["nvJitLink -lto<br/>→ SASS"]
    subgraph OPEN["Open-source route (no libNVVM)"]
        JUL["CUDA.jl, Triton, Mojo"] --> NVPTX["LLVM NVPTX back end"] --> PTX2["PTX"]
    end
```

How to read it: the left column is anything that can produce NVVM IR. libNVVM optimizes it (pulling in only the libdevice functions it needs) and emits PTX, which [[PTX and SASS|ptxas or the driver JIT]] turns into SASS, or LTO-IR, which nvJitLink links. The box at the bottom is the alternative route that never touches libNVVM.

## ***How We Got Here***
---
*NVIDIA moved CUDA's compiler onto LLVM in 2011, gave the PTX back end to LLVM in 2012, and has shipped its own LLVM-based optimizer as libNVVM ever since. The big recent change is a second IR dialect, added for Blackwell in CUDA 12.8, that tracks current LLVM.*

| When | What changed | Source |
|---|---|---|
| Dec 2011, CUDA 4.1 | NVIDIA "switched over to using LLVM inside the CUDA C/C++ compiler" for Fermi and later, using it for optimization, PTX generation and debug info | [LLVM blog](https://blog.llvm.org/2011/12/nvidia-cuda-41-compiler-now-built-on.html) |
| May 2012 | NVIDIA contributes "source code changes to the LLVM core and parallel thread execution backend" (what became upstream NVPTX) | [NVIDIA press release](https://nvidianews.nvidia.com/news/nvidia-contributes-cuda-compiler-to-open-source-community) |
| 2017 | CUDAnative.jl (now CUDA.jl) chooses the upstream NVPTX back end, since "any Julia distribution already includes LLVM", while linking NVIDIA's libdevice for math | [Besard et al.](https://arxiv.org/pdf/1712.03112) |
| CUDA 12.0 (Dec 2022) | NVVM IR 2.0, "incompatible with NVVM IR 1.x"; linking 1.11 with 2.0 is a compiler error | [Features Archive](https://docs.nvidia.com/cuda/cuda-features-archive/index.html) |
| CUDA 12.2 | libNVVM samples move out of the toolkit to GitHub; the API manual still lists only PTX output (no `-gen-lto`) and `compute_50`–`compute_90` | [Features Archive](https://docs.nvidia.com/cuda/cuda-features-archive/index.html), [libNVVM API v12.2](https://docs.nvidia.com/cuda/archive/12.2.2/libnvvm-api/index.html) |
| CUDA 12.3 | "Enhanced thread support when using the libNVVM API"; concurrent NVVM processing on by default | [Features Archive](https://docs.nvidia.com/cuda/cuda-features-archive/index.html) |
| CUDA 12.8 (Jan 2025) | Blackwell "uses an updated NVVM IR dialect, based on LLVM 18.1.8 IR (the "modern" dialect)"; older-dialect bitcode for pre-Blackwell "can be used to target Blackwell and later" | [Features Archive](https://docs.nvidia.com/cuda/cuda-features-archive/index.html) |
| CUDA 13.0 | Modern dialect moves to LLVM 20.1.0 | [NVVM IR spec v13.0](https://docs.nvidia.com/cuda/archive/13.0.2/nvvm-ir-spec/index.html.md) |
| CUDA 13.4 | Modern dialect on LLVM 22.1.0 | [NVVM IR spec v13.4](https://docs.nvidia.com/cuda/archive/13.4.2/nvvm-ir-spec/index.html) |
| CUDA 13.5 (Nov 2026) | `-nvvm-latest` option; advanced controls file (ACF) support extended "to the PTX Compiler and NVVM libraries" | [libNVVM API v13.5](https://docs.nvidia.com/cuda/libnvvm-api/index.html), [CUDA 13.5 blog](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support) |

```mermaid
timeline
    title libNVVM and NVVM IR
    2011 : CUDA 4.1 moves the CUDA compiler onto LLVM
    2012 : NVPTX back end contributed to LLVM
    2022 : CUDA 12.0 NVVM IR 2.0
    2025 : CUDA 12.8 modern dialect (LLVM 18.1.8) for Blackwell
    2026 : CUDA 13.4 modern dialect on LLVM 22.1.0 : CUDA 13.5 -nvvm-latest and ACF for NVVM
```

## ***How It Works***
---
*An NVVM IR module is an LLVM module that follows a short list of extra rules. libNVVM takes one or more of them, links them (and libdevice), optimizes, and emits PTX or LTO-IR. The options are the same precision and target switches you know from `nvcc`.*

### What Makes LLVM IR Into NVVM IR

The spec "describes version 2.0 of the NVVM IR and version 3.1 of the NVVM debug metadata" ([NVVM IR spec v13.5](https://docs.nvidia.com/cuda/nvvm-ir-spec/)). The rules that matter in practice:

| Rule | NVVM IR requirement |
|---|---|
| **Target triple** | Only `nvptx64-*-cuda` (the 32-bit `nvptx-*-cuda` is deprecated) |
| **Data layout** | One supported 64-bit layout, `e-p:64:64:64-i1:8:8-…-n16:32:64` (32-bit layouts deprecated) |
| **Address spaces** | 0 generic (and code), 1 global, 3 shared, 4 constant, 5 local; 2 and 101+ reserved |
| **Kernels** | Marked with the `kernel` property in `!nvvm.annotations`; LLVM calling-convention markings "are accepted and ignored", and calls follow the PTX calling convention |
| **Version tag** | `!nvvmir.version` holds the IR major/minor (and optionally the debug metadata version); if absent, 1.0 is assumed |
| **Not supported** | Thread-local storage, comdats, ifuncs, `fence`, atomic loads and stores, `token`, `fp128`/`x86_fp80`/`ppc_fp128`, DLL storage classes |
| **Reserved names** | `llvm.nvvm.*` and `nvvm.*` for NVVM intrinsics: atomics, barriers, special registers (thread and block IDs), textures and surfaces, warp shuffle/vote/match |

The address spaces are the [[GPU Memory Hierarchy|memory hierarchy]] in IR form: a pointer in `addrspace(3)` is a [[Shared Memory and Bank Conflicts|shared memory]] pointer, so the optimizer can emit `ld.shared` rather than a generic load that has to check where the address points.

Rust-CUDA's documentation lists the same rules from the user side: "Many intrinsics are unsupported", irregular integer types like `i4` or `i111` "are unsupported and will segfault", "Global names cannot include `.`", and "Function ABIs are ignored, everything uses the PTX calling convention" ([Rust-CUDA pipeline](https://rust-gpu.github.io/Rust-CUDA/cuda/pipeline.html)).

### A Minimal NVVM IR Kernel

A kernel that scales a float array in place, written in the LLVM 7 dialect (typed pointers) following the spec's rules above:

```llvm
target datalayout = "e-p:64:64:64-i1:8:8-i8:8:8-i16:16:16-i32:32:32-i64:64:64-i128:128:128-f32:32:32-f64:64:64-v16:16:16-v32:32:32-v64:64:64-v128:128:128-n16:32:64"
target triple = "nvptx64-unknown-cuda"

define void @scale(float addrspace(1)* %x, float %a) {
entry:
  %tid = call i32 @llvm.nvvm.read.ptx.sreg.tid.x()
  %p   = getelementptr float, float addrspace(1)* %x, i32 %tid
  %v   = load float, float addrspace(1)* %p, align 4
  %r   = fmul float %v, %a
  store float %r, float addrspace(1)* %p, align 4
  ret void
}

declare i32 @llvm.nvvm.read.ptx.sreg.tid.x()

!nvvm.annotations = !{!0}
!0 = !{void (float addrspace(1)*, float)* @scale, !"kernel", i32 1}
!nvvmir.version = !{!1}
!1 = !{i32 2, i32 0}
```

Line by line:

- **`target datalayout` / `target triple`:** the one layout and triple NVVM IR accepts. Anything else should fail `nvvmVerifyProgram`.
- **`define void @scale(float addrspace(1)* %x, float %a)`:** a function whose first argument points into global memory (address space 1). Nothing here says "kernel" yet.
- **`call i32 @llvm.nvvm.read.ptx.sreg.tid.x()`:** reads `threadIdx.x`, the PTX special register `%tid.x`, through an NVVM intrinsic.
- **`getelementptr` / `load` / `fmul` / `store`:** ordinary LLVM IR: compute `&x[tid]`, load, multiply by `a`, store back. Because the pointer is `addrspace(1)`, the PTX will use `ld.global` / `st.global`.
- **`!nvvm.annotations`:** the line that makes `@scale` a kernel (`.entry` in PTX) instead of a device function (`.func`).
- **`!nvvmir.version = {2, 0}`:** tells libNVVM this is NVVM IR 2.0. Without it, libNVVM assumes 1.0, which 2.0 cannot be linked with.

There is no bounds check because this is a sketch of the IR shape; a real frontend would compare against a length argument. In the modern dialect, the same kernel uses opaque pointers (`ptr addrspace(1)`), since LLVM 15+ no longer has typed pointers.

### The Two Dialects

| | LLVM 7 dialect | Modern dialect |
|---|---|---|
| Based on | LLVM 7.0.1 | "a more recent public release version of LLVM" (LLVM 18.1.8 in 12.8, 20.1.0 in 13.0, 22.1.0 in 13.4/13.5) |
| Targets | All supported architectures | "only supports Blackwell and later architectures (compute capability `compute_100` or greater)" |
| Pointers | Typed (`float*`) | Opaque (`ptr`) |
| Deprecations | Text input deprecated | `%mode` form of `shfl.sync` deprecated |
| Cross-use | Old-dialect bitcode built for pre-Blackwell "can be used to target Blackwell and later" (12.8) | Not usable for pre-Blackwell targets |

Sources: [NVVM IR spec v13.5](https://docs.nvidia.com/cuda/nvvm-ir-spec/), [v13.0](https://docs.nvidia.com/cuda/archive/13.0.2/nvvm-ir-spec/index.html.md), [v13.4](https://docs.nvidia.com/cuda/archive/13.4.2/nvvm-ir-spec/index.html), [Features Archive](https://docs.nvidia.com/cuda/cuda-features-archive/index.html).

In plain words: a frontend that wants one IR for every GPU from Turing to Rubin still has to emit LLVM 7-era IR. A frontend that only cares about Blackwell and newer can emit IR close to its own LLVM version.

### The libNVVM API Line by Line

The API has three groups: compilation (`nvvmCreateProgram`, `nvvmAddModuleToProgram`, `nvvmLazyAddModuleToProgram`, `nvvmVerifyProgram`, `nvvmCompileProgram`, `nvvmGetCompiledResult[Size]`, `nvvmGetProgramLog[Size]`, `nvvmDestroyProgram`), version queries (`nvvmVersion`, `nvvmIRVersion`, `nvvmLLVMVersion`) and `nvvmGetErrorString` ([libNVVM API v13.5](https://docs.nvidia.com/cuda/libnvvm-api/index.html)). A minimal driver, error checks left out:

```c
#include <nvvm.h>

nvvmProgram prog;
nvvmCreateProgram(&prog);
nvvmAddModuleToProgram(prog, ir, ir_size, "scale");                // our module
nvvmLazyAddModuleToProgram(prog, libdev, libdev_size, "libdevice"); // only what is used
const char *opts[] = { "-arch=compute_90", "-opt=3", "-ftz=1" };
nvvmVerifyProgram(prog, 3, opts);
nvvmResult rc = nvvmCompileProgram(prog, 3, opts);
size_t n;  nvvmGetCompiledResultSize(prog, &n);
char *ptx = malloc(n);  nvvmGetCompiledResult(prog, ptx);
nvvmDestroyProgram(&prog);
```

- **`nvvmCreateProgram`:** makes an empty compilation unit, like `nvrtcCreateProgram` but for IR instead of C++ source.
- **`nvvmAddModuleToProgram`:** adds a module as bitcode (or deprecated text). Several modules can be added; libNVVM links them before optimizing.
- **`nvvmLazyAddModuleToProgram`:** adds a module whose functions are pulled in only if referenced. This is how libdevice is meant to be added, so a kernel that calls one `__nv_expf` does not drag in the whole math library. numba-cuda does exactly this ([numba-cuda nvvm.py](https://github.com/NVIDIA/numba-cuda/blob/main/numba_cuda/numba/cuda/cudadrv/nvvm.py)).
- **`opts`:** the target and precision switches described below.
- **`nvvmVerifyProgram`:** checks the IR against the NVVM rules (triple, layout, address spaces, unsupported features) without compiling. numba-cuda adds libdevice *after* verification "so that it is not subject to the verifier's requirements".
- **`nvvmCompileProgram`:** links, optimizes and emits PTX (or LTO-IR). On failure, `nvvmGetProgramLog` holds the diagnostics.
- **`nvvmGetCompiledResultSize` / `nvvmGetCompiledResult`:** the usual two-call pattern for reading a buffer of unknown size.

The library is documented as thread-safe, and clients can compile faster by running several compilations at once on separate programs ([libNVVM API v13.5](https://docs.nvidia.com/cuda/libnvvm-api/index.html)).

### Compile Options

From the v13.5 manual ([libNVVM API](https://docs.nvidia.com/cuda/libnvvm-api/index.html)):

| Option | Values (default) | Meaning |
|---|---|---|
| `-arch=` | `compute_75` (default), 80, 87, 89, 90, 90a, 100, 100a, 100f, 103(a/f), 110(a/f), 120(a/f), 121(a/f) | Virtual architecture of the output PTX; `a` and `f` are the [[CUDA Binary Compatibility and Fatbins|arch- and family-specific]] targets |
| `-opt=` | 0 or 3 (3) | Optimization off or full |
| `-g` | flag | Full debug info; only with `-opt=0`, needs NVVM debug metadata in the IR |
| `-ftz=` | 0 (preserve denormals) or 1 | Flush single-precision denormals to zero |
| `-prec-sqrt=` | 1 (IEEE round-to-nearest) or 0 (faster approximation) | Single-precision `sqrt` |
| `-prec-div=` | 1 (IEEE) or 0 (faster approximation) | Single-precision division and reciprocal |
| `-fma=` | 1 (contract) or 0 | Whether `a*b+c` may be fused into one FMA |
| `-jump-table-density=` | 0–101 (101) | When a `switch` becomes a `brx.idx` jump table |
| `-gen-lto` | flag | "Generate LTO IR instead of PTX" |
| `-ptx-version-target=` | 86–94 (highest available) | PTX ISA version of the output, as major×10+minor; Blackwell (`compute_100`) and later only |
| `-nvvm-latest` | flag | "Use the most recent LLVM-based NVVM release. Previews this newer NVVM on all GPU architectures"; no-op on Blackwell and later |

The precision flags are the same trade as `nvcc --use_fast_math`: `-ftz=1 -prec-div=0 -prec-sqrt=0 -fma=1` gives faster single-precision math and different rounding, which is why [[Floating-Point Semantics|floating-point]] results can differ between a Numba kernel and a CUDA C++ kernel compiled with different defaults. Line-level debug info is controlled by the debug metadata in the IR, not by a flag. Compared with CUDA 12.2, the default architecture moved from `compute_52` to `compute_75`, and the Maxwell to Volta targets are gone ([libNVVM API v12.2](https://docs.nvidia.com/cuda/archive/12.2.2/libnvvm-api/index.html)).

### PTX or LTO-IR

| Output | Produced by | Consumed by | Use it when |
|---|---|---|---|
| **PTX** | default | `ptxas`, the driver JIT (`cuModuleLoadData`), nvPTXCompiler | You want a self-contained kernel now |
| **LTO-IR** | `-gen-lto` | nvJitLink with `-lto` | You will link against other LTO-IR (library fragments, NVRTC output, user callbacks) and want inlining across them |

LTO-IR from libNVVM is the same kind of object NVRTC produces with `-dlto`, so a Python JIT can generate a small user function as NVVM IR, compile it to LTO-IR, and let [[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches#Linking Fragments at Runtime with nvJitLink|nvJitLink]] inline it into a prebuilt library kernel. The version rules from that note apply: pin LTO-IR to one CUDA major version and keep nvJitLink at least as new as whatever produced it. `cuda.core` exposes this directly: `Program` takes `code_type` "c++", "ptx" or "nvvm", and `target_type` "ptx", "cubin" or "ltoir" ([cuda.core Program](https://nvidia.github.io/cuda-python/cuda-core/latest/generated/cuda.core.Program.html)).

### Where the Compile Time Goes

NVIDIA's compile-time appendix shows an NVRTC `-time` breakdown for one file: CUDA C++ front end 30 ms, **NVVM optimizer 1000 ms**, PTX translation 14 ms ([CUDA Programming Guide, compile time](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compile-time.html)). The share spent in NVVM is

$$f_{\text{NVVM}} = \frac{t_{\text{NVVM}}}{t_{\text{front}} + t_{\text{NVVM}} + t_{\text{PTX}}} = \frac{1000}{30 + 1000 + 14} \approx 0.96$$

In plain words: in that example, about 96% of the time to get PTX is spent in the part that libNVVM *is*. A frontend that calls libNVVM directly skips the C++ parsing (30 ms) but pays the same optimizer cost, so calling libNVVM does not by itself make JIT compiles fast. What helps is compiling less: lazy-adding libdevice, smaller modules, `-opt=0` for debugging, and caching the result (see [[Kernel Cache Prewarming and Shipping JIT Caches]]). The appendix names "the NVVM or PTXAS compilation steps" as the compile time bottlenecks.

### How Frontends Feed It

| Frontend | Route to PTX | Notes |
|---|---|---|
| `nvcc` / NVRTC | CUDA C++ front end → NVVM optimizer → PTX | The same compiler libNVVM exposes ([compile-time appendix](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compile-time.html)) |
| **numba-cuda** | Python → llvmlite LLVM IR (text) → rewritten to LLVM 7 dialect → libNVVM | `llvm150_to_70_ir` ("Convert LLVM 15.0 IR for LLVM 7.0") strips attributes LLVM 7 lacks; atomics it cannot express are swapped for inline IR; libdevice added lazily; `-gen-lto` passed through for LTO-IR ([nvvm.py](https://github.com/NVIDIA/numba-cuda/blob/main/numba_cuda/numba/cuda/cudadrv/nvvm.py)). See [[Numba and CuPy]] |
| **cuda.core** | NVVM IR string or bytes → `Program(code_type="nvvm")` | Returns PTX, cubin or LTO-IR; `use_libdevice=True` needs an extra digest for caching ([cuda.core Program](https://nvidia.github.io/cuda-python/cuda-core/latest/generated/cuda.core.Program.html)) |
| **Rust-CUDA** (`rustc_codegen_nvvm`) | Rust MIR → NVVM IR → libNVVM | "targets NVVM IR (a subset of LLVM IR) for the libnvvm library" ([lib.rs](https://lib.rs/crates/rustc_codegen_nvvm)) |
| **NVVM.jl** | Julia wrapper over libNVVM | Always uses the latest libNVVM, so only its NVVM IR version is supported, and the PTX ISA it emits may be newer than your driver supports ([NVVM.jl](https://github.com/JuliaGPU/NVVM.jl)) |
| CUDA.jl | Julia's own LLVM → upstream NVPTX → PTX | No libNVVM; links libdevice ([Besard et al.](https://arxiv.org/pdf/1712.03112)) |
| [[Triton]] | Triton IR → LLVM → NVPTX → ptxas | No libNVVM |
| Mojo | MLIR with the `nvvm` dialect → LLVM → PTX | "Generate executables without using vendor toolkits or libraries" ([Modular, LLVM Dev 2025](https://llvm.org/devmtg/2025-10/slides/lightning_talks/chen_dakkak.pdf)) |

The numba-cuda row shows the cost of the LLVM 7 dialect concretely: a modern LLVM writes text IR with attributes and syntax LLVM 7 has never seen, so the frontend patches the text before handing it over. Each new llvmlite LLVM version risks a new incompatibility.

## ***Where It Is Now***
---
*As of December 2026, libNVVM is a stable, versioned toolkit component with a two-dialect input story: LLVM 7.0.1 IR for everything, LLVM 22.1.0 IR for Blackwell and later, and an opt-in flag to try the newer compiler on older GPUs.*

- **CUDA 13.5 manual (updated Dec 3, 2026).** libNVVM API v4.0, architectures `compute_75` through `compute_121f`, PTX or LTO-IR output, `-ptx-version-target` for Blackwell+, and `-nvvm-latest` ([libNVVM API v13.5](https://docs.nvidia.com/cuda/libnvvm-api/index.html)).
- **What `-nvvm-latest` implies.** The manual says it "previews this newer NVVM on all GPU architectures" and is a no-op on Blackwell and later. The reasonable reading (an inference, not stated outright) is that Blackwell+ targets already get the newer LLVM-based NVVM by default, and pre-Blackwell targets can now opt in to it. The same option exists in nvJitLink, which matters for LTO-IR ([[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches#Where It Is Now|Runtime Compilation note]]).
- **Modern dialect on LLVM 22.1.0** since CUDA 13.4, after 18.1.8 (12.8) and 20.1.0 (13.0). NVIDIA has moved it forward every few toolkit releases ([NVVM IR spec](https://docs.nvidia.com/cuda/nvvm-ir-spec/)).
- **Compiler tuning reaches libNVVM.** CUDA 13.5 "extends advanced controls file (ACF) support to the PTX Compiler and NVVM libraries", so CompileIQ-generated compiler controls apply to frontends built on libNVVM, not only to `nvcc` ([CUDA 13.5 blog, Nov 4, 2026](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support)).
- **Python is the biggest direct user.** numba-cuda still converts LLVM 15 IR to the LLVM 7 dialect; its MLIR-based successor, numba-cuda-mlir (introduced with CUDA 13.3), runs on MLIR and the modern NVVM toolchain ([[Numba and CuPy#Numba in 2026|Numba and CuPy]]). `cuda.core` makes NVVM IR a first-class input next to C++ and PTX.
- **Rust moved toward NVIDIA's own tracks.** NVIDIA's Sep 2026 CUDA Rust post describes cuda-oxide (Rust MIR → Pliron IR → LLVM IR → PTX) and cutile-rs (Tile IR), not libNVVM ([NVIDIA, Sep 2026](https://developer.nvidia.com/blog/introducing-cuda-rust-two-tracks-for-writing-gpu-kernels/)); the libNVVM-based `rustc_codegen_nvvm` crate's last published release on lib.rs is 0.3.0 from Feb 2022 ([lib.rs](https://lib.rs/crates/rustc_codegen_nvvm)). Upstream Rust's own `nvptx64-nvidia-cuda` target (on the open NVPTX back end) raised its baseline to `sm_70` and PTX 7.0 in Rust 1.97 (Jul 2026), citing defects that caused "compiler crashes or miscompilations" on older targets ([Rust blog](https://blog.rust-lang.org/2026/05/01/nvptx-baseline-update/)).
- **Samples.** NVIDIA keeps libNVVM samples (IR-to-PTX, linking with libdevice) in the public CUDA samples repository ([cuda-samples 7_libNVVM](https://github.com/NVIDIA/cuda-samples/blob/master/Samples/7_libNVVM/README.md)).

## ***Trade-offs & Open Problems***
---
*libNVVM gives a frontend NVIDIA's production optimizer for the price of a fixed, old IR version and a closed binary. Whether that beats the open NVPTX back end depends on how many GPU generations you support and how much you want to own.*

| | libNVVM | Upstream LLVM NVPTX |
|---|---|---|
| Optimizer | NVIDIA's production NVVM, same as `nvcc` | Open LLVM pipeline plus NVPTX |
| IR version | LLVM 7.0.1 for all GPUs; recent LLVM only for Blackwell+ | Whatever LLVM you build |
| Source | Closed; bugs need NVIDIA | Open; you can patch and bisect |
| Shipping | Part of the CUDA Toolkit | You ship (or reuse) an LLVM build |
| Tuning | ACF/CompileIQ controls (13.5) | LLVM flags and passes |
| New hardware features | Arrive with the toolkit release | Arrive when upstream adds intrinsics, which can be later (e.g. [[Stochastic Rounding on GPUs|`cvt.rs`]] in late 2025 or [[Programmatic Dependent Launch|`griddepcontrol`]] in Jan 2025) |

Open problems:

- **The LLVM 7 floor.** As long as pre-Blackwell GPUs need the LLVM 7 dialect, a frontend on a current LLVM must translate its IR down. numba-cuda's text rewriting is the visible cost, and text input itself is deprecated in libNVVM ([libNVVM API](https://docs.nvidia.com/cuda/libnvvm-api/index.html)). `-nvvm-latest` is a preview of the newer compiler, not (as documented) a modern-IR input path for older GPUs, so the question of when the old dialect can be dropped is still open.
- **Two code paths.** A frontend that wants modern IR on Blackwell and old IR elsewhere maintains two emitters, or emits old IR everywhere and gives up newer LLVM features on all GPUs.
- **Version coupling.** NVVM.jl's README shows the classic trap: the newest libNVVM emits the newest PTX ISA, which an older driver may refuse, and libNVVM 12.x+ will not link IR 1.x modules. `-ptx-version-target` helps on Blackwell+, but not on older targets ([NVVM.jl](https://github.com/JuliaGPU/NVVM.jl)). See [[CUDA Binary Compatibility and Fatbins]].
- **Compile time.** The optimizer is the slow step (about 96% of the example above), and libNVVM has no built-in cache; every frontend builds its own ([[Kernel Cache Prewarming and Shipping JIT Caches]]).
- **Testing a closed compiler.** Bugs in a closed optimizer can only be found from the outside, by [[Differential Testing and Fuzzing of GPU Compilers and Libraries|differential testing]] against other back ends.
- **Name confusion.** "NVVM" in MLIR or in LLVM intrinsic names does not mean libNVVM, which makes it easy to misread which compiler a project depends on.

## ***Resources***
---
*Primary references first, then the frontends that use libNVVM and the projects that chose not to.*

**NVIDIA documentation**
- [libNVVM API v13.5](https://docs.nvidia.com/cuda/libnvvm-api/index.html) and [v12.2](https://docs.nvidia.com/cuda/archive/12.2.2/libnvvm-api/index.html)
- [NVVM IR Specification v13.5](https://docs.nvidia.com/cuda/nvvm-ir-spec/), [v13.0](https://docs.nvidia.com/cuda/archive/13.0.2/nvvm-ir-spec/index.html.md), [v13.4](https://docs.nvidia.com/cuda/archive/13.4.2/nvvm-ir-spec/index.html)
- [CUDA Features Archive](https://docs.nvidia.com/cuda/cuda-features-archive/index.html) (12.0, 12.2, 12.3, 12.8 entries)
- [CUDA Programming Guide: compile-time appendix](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compile-time.html)
- [CUDA LLVM Compiler](https://developer.nvidia.com/cuda-llvm-compiler) and [libNVVM samples](https://github.com/NVIDIA/cuda-samples/blob/master/Samples/7_libNVVM/README.md)
- [Understanding PTX (NVIDIA, Mar 2025)](https://developer.nvidia.com/blog/understanding-ptx-the-assembly-language-of-cuda-gpu-computing), [CUDA 13.5 (Nov 2026)](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support), [CUDA Rust two tracks (Sep 2026)](https://developer.nvidia.com/blog/introducing-cuda-rust-two-tracks-for-writing-gpu-kernels/)

**History**
- [LLVM blog: CUDA 4.1 built on LLVM (Dec 2011)](https://blog.llvm.org/2011/12/nvidia-cuda-41-compiler-now-built-on.html)
- [NVIDIA contributes CUDA compiler to LLVM (May 2012)](https://nvidianews.nvidia.com/news/nvidia-contributes-cuda-compiler-to-open-source-community)

**Frontends**
- [numba-cuda `nvvm.py`](https://github.com/NVIDIA/numba-cuda/blob/main/numba_cuda/numba/cuda/cudadrv/nvvm.py)
- [cuda.core `Program`](https://nvidia.github.io/cuda-python/cuda-core/latest/generated/cuda.core.Program.html)
- [NVVM.jl](https://github.com/JuliaGPU/NVVM.jl); [Besard et al., Effective Extensible Programming: Unleashing Julia on GPUs](https://arxiv.org/pdf/1712.03112)
- [Rust-CUDA pipeline](https://rust-gpu.github.io/Rust-CUDA/cuda/pipeline.html), [rustc_codegen_nvvm](https://lib.rs/crates/rustc_codegen_nvvm), [Rust nvptx baseline update](https://blog.rust-lang.org/2026/05/01/nvptx-baseline-update/)
- [Modular: Mojo GPU compilation (LLVM Dev 2025)](https://llvm.org/devmtg/2025-10/slides/lightning_talks/chen_dakkak.pdf)
- [MLIR NVVM dialect](https://mlir.llvm.org/docs/Dialects/NVVMDialect)

## ***Related Notes***
---
*Where libNVVM's input comes from, what consumes its output, and the open-source compilers it is measured against.*

- [[PTX and SASS]] — The PTX libNVVM emits and how ptxas and the driver turn it into SASS.
- [[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches]] — NVRTC (the C++ route into the same optimizer) and nvJitLink (the consumer of LTO-IR).
- [[Numba and CuPy]] — The biggest Python user of libNVVM, and its MLIR successor.
- [[Kernel Cache Prewarming and Shipping JIT Caches]] — Hiding the optimizer's cost by caching its output.
- [[CUDA Binary Compatibility and Fatbins]] — PTX ISA versions, `a`/`f` targets and driver compatibility.
- [[Triton]] — A GPU compiler that uses upstream NVPTX instead.
- [[CUDA Tile and cuTile]] — NVIDIA's tile-level IR, a different route to SASS.
- [[Blackwell Architecture]] — The generation that brought the modern NVVM IR dialect.
- [[Differential Testing and Fuzzing of GPU Compilers and Libraries]] — How bugs in closed GPU compilers get found.
- [[Query Compilation and JIT on GPUs]] — Systems that generate kernels at runtime and pick a compiler route.
- [[ROCm and HIP]] — AMD's counterpart stack.
- [[LLVM]] — The IR NVVM IR is built on, and the NVPTX back end.
- [[MLIR]] — Where the separate, open `nvvm` dialect lives.
- [[GPU Kernel Compilers]] — The compiler-side view of GPU code generation.
- [[Intermediate Representations]] — Why compilers hand IR, not source, between stages.
- [[Linking and LTO]] — Link-time optimization, which `-gen-lto` and nvJitLink bring to GPUs.
- [[JIT Compilation]] — The CPU-side theory behind runtime compilers built on libNVVM.
- [[Floating-Point Semantics]] — What `-ftz`, `-prec-div`, `-prec-sqrt` and `-fma` change.
- [[Vector Atomics and Multi-Float Reductions]] — LLVM's new elementwise atomics, and a default that turns FP32 adds into loops.
