---
tags:
  - gpu-programming
  - performance-portability
  - kokkos
  - raja
  - umpire
  - stdpar
  - cpp
  - sycl
  - hip
  - cuda
  - unified-memory
  - hpc
status: complete
sources:
  - https://kokkos.org/about/releases/
  - https://raw.githubusercontent.com/kokkos/kokkos/develop/CHANGELOG.md
  - https://github.com/kokkos/kokkos/
  - https://kokkos.org/kokkos-core-wiki/API/core/memory_spaces.html
  - https://kokkos.org/kokkos-core-wiki/API/core/view/view.html
  - https://kokkos.org/kokkos-core-wiki/_sources/usecases/Moving_from_EnableUVM_to_SharedSpace.rst.txt
  - https://kokkos.org/kokkos-core-wiki/deprecations.html
  - https://kokkos.org/kokkos-tutorials/main/KokkosTutorial_02_ViewsAndSpaces.pdf
  - https://kokkos.org/blog/2025-04-view-refactor/
  - https://www.olcf.ornl.gov/?p=49361466
  - https://dalg24.github.io/files/2026-slides-lanl-from-kernels-to-standards-how-kokkos-and-standard-cpp-future-proof-critical-simulation-codes.pdf
  - https://www.osti.gov/pages/biblio/1106586-kokkos-enabling-manycore-performance-portability-through-polymorphic-memory-access-patterns
  - https://www.ornl.gov/publication/kokkos-3-programming-model-extensions-exascale-era
  - https://www.exascaleproject.org/?p=20261
  - https://www.linuxfoundation.org/press/linux-foundation-announces-the-launch-of-the-high-performance-software-foundation
  - https://github.com/LLNL/RAJA
  - https://raw.githubusercontent.com/LLNL/RAJA/develop/RELEASE_NOTES.md
  - https://raw.githubusercontent.com/LLNL/RAJA/develop/examples/tut_daxpy.cpp
  - https://raja.readthedocs.io/en/main/sphinx/user_guide/feature/loop_basic.html
  - https://www.olcf.ornl.gov/wp-content/uploads/RAJA_Tutorial_2hr_2023_FINAL.pdf
  - https://www.osti.gov/servlets/purl/1573949
  - https://umpire.readthedocs.io/en/main/tutorial/resources.html
  - https://umpire.readthedocs.io/en/latest/_sources/sphinx/tutorial/quick_pool.rst.txt
  - https://raw.githubusercontent.com/LLNL/Umpire/develop/examples/tutorial/tut_quick_pool_1.cpp
  - https://raw.githubusercontent.com/LLNL/Umpire/develop/RELEASE_NOTES.md
  - https://www.osti.gov/biblio/1633516
  - https://developer.nvidia.com/blog/accelerating-standard-c-with-gpus-using-stdpar
  - https://docs.nvidia.com/hpc-sdk/archive/23.9/compilers/c++-parallel-algorithms/index.html
  - https://rocm.blogs.amd.com/software-tools-optimization/hipstdpar/README.html
  - https://rocm.docs.amd.com/projects/rocThrust/en/latest/how-to/rocThrust-hipstdpar.html
  - https://adaptivecpp.github.io/AdaptiveCpp/stdpar
  - https://www.intel.com/content/www/us/en/docs/dpcpp-cpp-compiler/developer-guide-reference/current/fsycl-pstl-offload.html
  - https://github.com/NVIDIA/stdexec
  - https://arxiv.org/pdf/2510.14050
  - https://ar5iv.arxiv.org/html/1611.07409
  - https://www.cs.umd.edu/~bhatele/pubs/pdf/2025/ics2025.pdf
  - https://ar5iv.labs.arxiv.org/html/2401.02680
  - https://sc25.supercomputing.org/proceedings/posters/poster_files/post124s2-file2.pdf
  - https://arxiv.org/pdf/2610.41313
created: 2026-12-10
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Single-Source C++ and Device Lambdas|Single-Source C++ and Device Lambdas]]
    - [[#Execution Spaces, Memory Spaces and Accessibility|Execution Spaces, Memory Spaces and Accessibility]]
    - [[#Patterns and Policies|Patterns and Policies]]
    - [[#Layouts - One Array, Two Memory Orders|Layouts: One Array, Two Memory Orders]]
    - [[#Explicit Copies vs Managed Memory|Explicit Copies vs Managed Memory]]
    - [[#Measuring Performance Portability|Measuring Performance Portability]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Layer Stack|The Layer Stack]]
    - [[#Kokkos - Views, Spaces and parallel_for|Kokkos: Views, Spaces and parallel_for]]
    - [[#Kokkos Hierarchical Parallelism and Scratch|Kokkos Hierarchical Parallelism and Scratch]]
    - [[#RAJA - Policies Over Plain Pointers|RAJA: Policies Over Plain Pointers]]
    - [[#Umpire and CHAI - The Memory Half of RAJA|Umpire and CHAI: The Memory Half of RAJA]]
    - [[#C++ Standard Parallelism on GPUs|C++ Standard Parallelism on GPUs]]
    - [[#std execution - Senders and Receivers|std::execution: Senders and Receivers]]
    - [[#Worked Example - Scoring a Port|Worked Example: Scoring a Port]]
    - [[#Worked Example - When Managed Memory Has No Page Faults|Worked Example: When Managed Memory Has No Page Faults]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Kokkos, RAJA and C++ standard parallelism (stdpar) let one C++ source run on NVIDIA, AMD and Intel GPUs and on CPUs. They differ mostly in how much they decide for you about memory: Kokkos owns the arrays, RAJA owns only the loops, and stdpar leaves memory to the hardware's unified memory.*

- **Kokkos** is a C++ library, started at Sandia and now a Linux Foundation project under the High Performance Software Foundation (HPSF). It gives you **execution spaces** (where code runs), **memory spaces** (where data lives), **patterns** (`parallel_for`, `parallel_reduce`, `parallel_scan`) and **policies** (how iterations map to threads). Its `View` is a reference-counted multidimensional array whose memory order follows the memory space: `LayoutLeft` on GPUs for coalescing, `LayoutRight` on the host for caching ([Kokkos tutorial](https://kokkos.org/kokkos-tutorials/main/KokkosTutorial_02_ViewsAndSpaces.pdf)). Kokkos 5.0 requires C++20 and rebuilt `View` on `std::mdspan`; the current release is 5.3.1 (Dec 7, 2026) ([releases](https://kokkos.org/about/releases/), [changelog](https://raw.githubusercontent.com/kokkos/kokkos/develop/CHANGELOG.md)).
- **RAJA** (LLNL) abstracts loops only: `RAJA::forall<policy>(segment, lambda)`, `RAJA::kernel` for loop nests and `RAJA::launch` for teams and threads. It "provides no memory model", so codes pair it with **Umpire** (allocators and pools over named resources like `DEVICE`, `UM`, `PINNED`) and **CHAI** (managed arrays that copy on demand) ([RAJA tutorial](https://www.olcf.ornl.gov/wp-content/uploads/RAJA_Tutorial_2hr_2023_FINAL.pdf)). RAJA 2026.07 and Umpire 2026.07 both require C++20.
- **C++ stdpar** is ISO C++: `std::transform(std::execution::par_unseq, ...)`. NVIDIA's `nvc++ -stdpar=gpu` (2020), AMD's `--hipstdpar` (ROCm 6.1, 2024), AdaptiveCpp's `--acpp-stdpar` and Intel's `-fsycl-pstl-offload` compile those calls to GPU kernels. All rely on some form of unified or managed memory, so performance tracks the memory system: on an MI100 without page-fault support, a managed-memory code was capped at 31.5 GB/s against 1228.8 GB/s, "a 40x difference" ([Lin, McIntosh-Smith, Deakin](https://ar5iv.labs.arxiv.org/html/2401.02680)).
- **How portable are they?** In the ICS 2025 study across V100, A100, H100, MI50 and MI250X, "SYCL most consistently achieves performance portability", followed closely by RAJA and Kokkos ([Davis et al.](https://www.cs.umd.edu/~bhatele/pubs/pdf/2025/ics2025.pdf)). The weak spots were the same everywhere: reductions, atomics and register pressure.
- **Rule of thumb.** Large DOE codes with long lives pick Kokkos or RAJA because they control layout and memory placement. New or small C++ codes on unified-memory machines ([[AMD MI300A and APU Programming|MI300A]], [[Coherent CPU-GPU Superchips|Grace Hopper]]) can start with stdpar and drop to a layer or native code where profiles demand.

## ***The Problem***

---

*DOE's big machines use three GPU vendors, each with its own language, and the same loop wants a different memory layout on a GPU than on a CPU. Rewriting a million-line code per vendor is not an option.*

The U.S. exascale and pre-exascale machines span NVIDIA (Perlmutter, A100), AMD (Frontier, MI250X; El Capitan, MI300A) and Intel (Aurora, Ponte Vecchio) GPUs ([ICS 2025 systems list](https://www.cs.umd.edu/~bhatele/pubs/pdf/2025/ics2025.pdf); [[OpenMP Target Offload and Zero-Copy]]). Their native models are CUDA, HIP and SYCL. A code written in one is locked to that vendor or must be translated and maintained in parallel. Production simulation codes run to hundreds of thousands or millions of lines: LLNL reported porting "over 2 million lines of code" to RAJA ([Beckingsale et al., 2019](https://www.osti.gov/servlets/purl/1573949)).

Two things differ between targets beyond syntax:

- **Memory access pattern.** "CPU threads are independent" while "GPU threads execute synchronized". A CPU wants each thread's next access to hit the same cache line; a GPU wants neighboring threads to touch neighboring addresses ([[Memory Coalescing]]). Getting it wrong "greatly reduces performance (can be 10X)" ([Kokkos tutorial](https://kokkos.org/kokkos-tutorials/main/KokkosTutorial_02_ViewsAndSpaces.pdf)). This was the problem Kokkos was built around: "a major obstacle to performance portability is the diverse and conflicting set of constraints" on memory access patterns ([Edwards, Trott, Sunderland, JPDC 2014](https://www.osti.gov/pages/biblio/1106586-kokkos-enabling-manycore-performance-portability-through-polymorphic-memory-access-patterns)).
- **Memory location.** A discrete GPU has its own HBM; an APU shares memory with the CPU. Code that copies explicitly wastes effort on an APU; code that relies on unified memory can be very slow on a discrete GPU without page-fault support (see the [[#Worked Example - When Managed Memory Has No Page Faults|worked example]]).

Directives ([[OpenMP Target Offload and Zero-Copy]]) are one answer, best for Fortran and C. The C++ answers are libraries built on templates and lambdas (Kokkos, RAJA) and the C++ standard itself (stdpar).

## ***Foundations***

---

*Six ideas carry the whole topic: device-compiled lambdas, the split between where code runs and where data lives, patterns plus policies, layouts, explicit versus managed memory, and a number that scores portability.*

### Single-Source C++ and Device Lambdas

All three approaches are **single-source**: host and device code sit in one C++ file, and the loop body is a lambda (or function object) that the compiler builds for both CPU and GPU. On CUDA and HIP, "a lambda passed to a GPU kernel requires a device annotation, such as `[=] __device__ (…)`" ([RAJA tutorial](https://www.olcf.ornl.gov/wp-content/uploads/RAJA_Tutorial_2hr_2023_FINAL.pdf)). Kokkos hides this behind `KOKKOS_LAMBDA` and RAJA behind `RAJA_DEVICE` / `RAJA_HOST_DEVICE`; stdpar compilers need no annotation because the compiler decides which functions to build for the device.

Capturing by value (`[=]`) matters: the GPU can't follow pointers into the host stack. The NVIDIA stdpar docs say dereferencing stack or global objects inside an offloaded algorithm "causes a memory violation", and lambdas that capture by reference are the usual way to hit it ([NVIDIA blog, 2020](https://developer.nvidia.com/blog/accelerating-standard-c-with-gpus-using-stdpar)).

The layer libraries are template-heavy: each lambda and policy type produces its own instantiation per backend, which is [[Monomorphization]] at scale and the root of their long compile times.

### Execution Spaces, Memory Spaces and Accessibility

Kokkos makes the split explicit ([memory spaces](https://kokkos.org/kokkos-core-wiki/API/core/memory_spaces.html)):

| Kokkos memory space | Meaning | CUDA | HIP | SYCL |
|---|---|---|---|---|
| Device | GPU memory only | `CudaSpace` | `HIPSpace` | `SYCLDeviceUSMSpace` |
| Host pinned | Page-locked host memory the GPU can read | `CudaHostPinnedSpace` | `HIPHostPinnedSpace` | `SYCLHostUSMSpace` |
| Managed | Migrating unified memory | `CudaUVMSpace` | `HIPManagedSpace` | `SYCLSharedUSMSpace` |
| `SharedSpace` (alias) | "memory that can be accessed by any enabled" execution space | `CudaUVMSpace` | `HIPManagedSpace` | `SYCLSharedUSMSpace` |
| `SharedHostPinnedSpace` (alias) | Stays on the host, visible to every space at synchronization points | `CudaHostPinnedSpace` | `HIPHostPinnedSpace` | `SYCLHostUSMSpace` |

`HostSpace` is ordinary CPU memory. A trait, `SpaceAccessibility<ExecSpace, MemSpace>::accessible`, answers "can this execution space touch that memory?" at compile time, and Kokkos guarantees it is `true` for each memory space's own default execution space. Kokkos 5.3 added `DefaultMemorySpace` and `DefaultHostMemorySpace` aliases.

RAJA has execution policies but no memory spaces of its own. Umpire supplies them as named **resources**: `HOST`, `DEVICE` (global GPU memory), `DEVICE_CONST` (constant memory, see [[Constant Memory and the Constant Caches]]), `UM` (unified memory), `PINNED` and `FILE` (memory-mapped files) ([Umpire resources](https://umpire.readthedocs.io/en/main/tutorial/resources.html)).

stdpar has neither: the standard says nothing about device memory, so each compiler maps heap allocations to managed memory or relies on the OS ([[Unified Memory]], [[Heterogeneous Memory and GPU Drivers]]).

### Patterns and Policies

A **pattern** is what the loop computes; a **policy** is how iterations are spread over hardware.

| Concept | Kokkos | RAJA | stdpar |
|---|---|---|---|
| Independent iterations | `parallel_for` | `forall` | `std::for_each`, `std::transform` |
| Reduction | `parallel_reduce` | `ReduceSum<policy, T>` objects | `std::reduce`, `std::transform_reduce` |
| Prefix sum | `parallel_scan` | RAJA scan templates | `std::inclusive_scan` |
| 1-D range | `RangePolicy` | `RangeSegment` | iterator range |
| Tiled multi-D range | `MDRangePolicy` | `RAJA::kernel` with `KernelPolicy` | none (flatten) |
| Teams and threads | `TeamPolicy` | `RAJA::launch` with `Teams`/`Threads` | none |
| Backend choice | execution space template argument | policy type (`cuda_exec<256>`, `hip_exec<256>`, ...) | compiler flag |

Reductions and scans are where portable code most often falls behind native, because the efficient GPU versions need tree reductions in shared memory and warp shuffles ([[Parallel Reduction and Scan]]).

### Layouts - One Array, Two Memory Orders

A 2-D array `A(i, j)` can be stored with `i` contiguous (Fortran order, `LayoutLeft`) or `j` contiguous (C order, `LayoutRight`). Kokkos picks per memory space: "LayoutLeft for CudaSpace, LayoutRight for HostSpace" ([tutorial](https://kokkos.org/kokkos-tutorials/main/KokkosTutorial_02_ViewsAndSpaces.pdf)).

Why it works: in a `parallel_for` over `i`, GPU thread `i` and thread `i+1` run in the same warp and both read `A(i, j)` and `A(i+1, j)` at the same moment. With `LayoutLeft` those are adjacent addresses, so the warp's loads coalesce. On a CPU, thread `i` walks `j` in an inner loop, and with `LayoutRight` that walk stays in one cache line. The source code `A(i, j)` is the same; the compiled index arithmetic differs. RAJA's `View`/`Layout` does the same job but defaults to row-major and leaves the choice to you ([RAJA tutorial](https://www.olcf.ornl.gov/wp-content/uploads/RAJA_Tutorial_2hr_2023_FINAL.pdf)). stdpar has no multi-D arrays beyond what `std::mdspan` (C++23) provides.

### Explicit Copies vs Managed Memory

- **Explicit.** Kokkos allocates a `View` in device memory, makes a host **mirror**, fills it, and copies with `deep_copy`. "Kokkos never performs a hidden deep copy" ([tutorial](https://kokkos.org/kokkos-tutorials/main/KokkosTutorial_02_ViewsAndSpaces.pdf)). RAJA codes do the same through Umpire copies or let CHAI do it.
- **Managed.** `SharedSpace`, Umpire's `UM`, and every stdpar compiler use memory that migrates on access. Kokkos deprecated its old `Kokkos_ENABLE_CUDA_UVM` switch because the driver could move chunks "without notice" and "this makes debugging tedious"; `SharedSpace` makes the choice per allocation instead ([migration guide](https://kokkos.org/kokkos-core-wiki/_sources/usecases/Moving_from_EnableUVM_to_SharedSpace.rst.txt)).

On APUs and coherent superchips the managed path costs little; on discrete GPUs it depends on page-fault support (XNACK on AMD, see [[AMD MI300A and APU Programming]]).

### Measuring Performance Portability

Pennycook, Sewall and Lee (Intel) defined the most-used metric as the harmonic mean of an application's efficiency over a set of platforms $H$ ([PMBS 2016](https://ar5iv.arxiv.org/html/1611.07409)):

$$
\mathrm{PP}(a, p, H) =
\begin{cases}
\dfrac{|H|}{\sum_{i \in H} \dfrac{1}{e_i(a, p)}} & \text{if } a \text{ runs on every platform } i \in H \\[2ex]
0 & \text{otherwise}
\end{cases}
$$

In plain words: average the efficiencies, but in a way that one bad platform drags the score down hard, and one missing platform makes it zero. Efficiency $e_i$ is either **architectural** ("achieved performance as a fraction of peak theoretical hardware performance", see [[Roofline Model and Arithmetic Intensity]]) or **application** ("achieved performance as a fraction of best observed performance"). The ICS 2025 study used application efficiency: best observed runtime divided by the model's runtime ([Davis et al.](https://www.cs.umd.edu/~bhatele/pubs/pdf/2025/ics2025.pdf)). A worked example is [[#Worked Example - Scoring a Port|below]].

## ***How We Got Here***

---

*Kokkos and RAJA came out of the two big NNSA labs preparing for GPU machines in the early 2010s. The C++ standard then absorbed their ideas (parallel algorithms, mdspan, linear algebra, senders), and compilers taught standard C++ to run on GPUs.*

```mermaid
timeline
    title Portable C++ for GPUs
    2013 : Sandia report on Kokkos
    2014 : Kokkos JPDC paper : LLNL ASC codes begin exploring RAJA
    2017 : C++17 parallel algorithms and execution policies
    2019 : RAJA paper, over 2M lines ported for Sierra
    2020 : nvc++ -stdpar offloads C++ algorithms to NVIDIA GPUs
    2022 : Kokkos 3 paper (TPDS)
    2023 : std mdspan in C++23
    2024 : hipstdpar in ROCm 6.1 : HPSF launches with Kokkos
    2025 : Kokkos 5.0 needs C++20, View on mdspan : ICS portability study
    2026 : RAJA and Umpire need C++20 : Kokkos 5.3 adds Rubin and NextSilicon
```

- **2013 to 2014, Kokkos.** Sandia published Kokkos as a C++ library that "enables applications and domain libraries to achieve performance portability" by unifying fine-grain data parallelism with memory access patterns ([Edwards, Trott, Sunderland, JPDC 2014](https://www.osti.gov/pages/biblio/1106586-kokkos-enabling-manycore-performance-portability-through-polymorphic-memory-access-patterns)). The polymorphic layout of `View` was the core idea from the start.
- **2014 to 2019, RAJA.** LLNL ASC applications began exploring RAJA in 2014 to prepare for Sierra, LLNL's first production GPU system. By 2019, "several production codes have adopted RAJA": with the CUDA back-end, GPU nodes ran ARES, ALE3D and ARDRA 13x, 17x and 12x faster than CPU-only nodes, and a 1.52-billion-zone problem ran in 213 minutes on 256 V100s. In the RAJA Performance Suite, 55% of RAJA results were within 10% of the hand-written reference ([Beckingsale et al.](https://www.osti.gov/servlets/purl/1573949)). CHAI added automatic CPU-GPU copies "based on hooks into RAJA"; Umpire, described in the IBM Journal of R&D, added "an application-oriented library for managing memory resources" ([OSTI](https://www.osti.gov/biblio/1633516)).
- **2017, C++17.** The standard gained parallel algorithms with execution policies (`seq`, `par`, `par_unseq`), the interface stdpar compilers later offloaded ([AMD blog](https://rocm.blogs.amd.com/software-tools-optimization/hipstdpar/README.html)).
- **August 2020, nvc++.** NVIDIA's HPC SDK offloaded `par` and `par_unseq` algorithms with `-stdpar`, using CUDA Unified Memory for data. The LULESH stdpar port ran "almost seven times faster" on one A100 than on 40 Skylake cores, and matched the OpenACC version ([NVIDIA blog](https://developer.nvidia.com/blog/accelerating-standard-c-with-gpus-using-stdpar)).
- **2021 to 2022, exascale.** Kokkos 3 added hierarchical parallelism, containers, task graphs and arbitrary-size atomics ([Trott et al., IEEE TPDS 33(4), April 2022](https://www.ornl.gov/publication/kokkos-3-programming-model-extensions-exascale-era)). ECP called Kokkos "a prime example" of its software, used by over 100 projects ([ECP, Feb 2022](https://www.exascaleproject.org/?p=20261)).
- **C++23 and C++26.** `std::mdspan` (P0009), which Kokkos inspired, landed in C++23; a standard linear algebra interface (P1673) is in C++26 ([LANL talk slides, Jan 2026](https://dalg24.github.io/files/2026-slides-lanl-from-kernels-to-standards-how-kokkos-and-standard-cpp-future-proof-critical-simulation-codes.pdf)). The senders and receivers model, P2300, was "accepted into C++26" ([stdexec](https://github.com/NVIDIA/stdexec)).
- **2024.** "Starting with ROCm 6.1, the parallel algorithms seamlessly offload to AMD accelerators via HIPSTDPAR" ([AMD blog, Apr 18, 2024](https://rocm.blogs.amd.com/software-tools-optimization/hipstdpar/README.html)). The Linux Foundation launched HPSF on May 13, 2024 with Kokkos among its first projects ([Linux Foundation](https://www.linuxfoundation.org/press/linux-foundation-announces-the-launch-of-the-high-performance-software-foundation)).
- **2025.** Kokkos 5.0 (late 2025; 5.0.1 followed on Jan 5, 2026) required C++20, re-enabled the `mdspan`-based `View`, completed C++20 module support and removed the task DAG feature ([changelog](https://raw.githubusercontent.com/kokkos/kokkos/develop/CHANGELOG.md); see [[GPU-Resident Task Schedulers]]). RAJA 2025.09 raised its minimum to C++17 ([RAJA release notes](https://raw.githubusercontent.com/LLNL/RAJA/develop/RELEASE_NOTES.md)).
- **2026.** RAJA 2026.07.0 (Aug 4) and Umpire 2026.07.0 moved to C++20; Kokkos shipped 5.1 (Mar 26), 5.2 (Jul 24) and 5.3 (Nov 11) ([releases](https://kokkos.org/about/releases/)). Details are in [[#Where It Is Now|Where It Is Now]].

## ***How It Works***

---

*The same saxpy in each model shows where each one puts the work: Kokkos in the array type, RAJA in the policy, stdpar in the compiler. The snippets follow the projects' own docs and examples; only the stdpar one was compiled in this run (on the CPU with GCC 13, no GPU available).*

### The Layer Stack

```mermaid
flowchart TB
    App["Application C++ source"]
    subgraph Layers["Portability layer"]
        K["Kokkos<br/>View + parallel_for"]
        R["RAJA + Umpire/CHAI<br/>forall + allocators"]
        S["C++ stdpar<br/>std algorithms + policies"]
    end
    subgraph Backends["Backend programming models"]
        CU["CUDA"]
        HI["HIP"]
        SY["SYCL"]
        OM["OpenMP (CPU) / threads"]
    end
    App --> K
    App --> R
    App --> S
    K --> CU & HI & SY & OM
    R --> CU & HI & SY & OM
    S -->|"nvc++"| CU
    S -->|"clang --hipstdpar"| HI
    S -->|"AdaptiveCpp, icpx"| SY
    S -->|"libstdc++ + TBB"| OM
    CU --> NV["NVIDIA GPUs"]
    HI --> AMD["AMD GPUs"]
    SY --> INT["Intel GPUs"]
```

Kokkos lists CUDA, HIP, SYCL, HPX, OpenMP and C++ threads as backends ([README](https://github.com/kokkos/kokkos/)); its changelog also carries OpenMPTarget, OpenACC and, since 5.2, NextSilicon sections ([changelog](https://raw.githubusercontent.com/kokkos/kokkos/develop/CHANGELOG.md)). RAJA's policies cover sequential, OpenMP, CUDA, HIP and SYCL; its tutorial called OpenMP target "available, but not considered production quality" ([RAJA tutorial](https://www.olcf.ornl.gov/wp-content/uploads/RAJA_Tutorial_2hr_2023_FINAL.pdf)). The layers call into the vendor libraries ([[cuBLAS and cuDNN]], rocBLAS, oneMKL) through their own math packages, such as Kokkos Kernels (see [[Sparse Triangular Solve Kernels]], [[Krylov Solvers on GPUs]]).

### Kokkos - Views, Spaces and parallel_for

```cpp
#include <Kokkos_Core.hpp>

int main(int argc, char* argv[]) {
  Kokkos::ScopeGuard guard(argc, argv);            // 1
  const int N = 1 << 24;
  const float a = 2.0f;
  Kokkos::View<float*> x("x", N), y("y", N);       // 2
  auto h_x = Kokkos::create_mirror_view(x);         // 3
  auto h_y = Kokkos::create_mirror_view(y);
  for (int i = 0; i < N; ++i) { h_x(i) = 1.0f; h_y(i) = 2.0f; }
  Kokkos::deep_copy(x, h_x);                        // 4
  Kokkos::deep_copy(y, h_y);
  Kokkos::parallel_for("saxpy", N,                  // 5
    KOKKOS_LAMBDA(const int i) { y(i) = a * x(i) + y(i); });
  Kokkos::deep_copy(h_y, y);                        // 6
}
```

1. `ScopeGuard` initializes Kokkos (picks the device, reads command-line options) and finalizes it at scope exit.
2. Two 1-D `View`s of `N` floats. No memory space is named, so they go in "the default memory space of the default execution space" ([View API](https://kokkos.org/kokkos-core-wiki/API/core/view/view.html)): GPU memory when the CUDA, HIP or SYCL backend is the default. The string is a label used in profiling and error messages. Views behave like `std::shared_ptr`: copying a `View` shares the allocation, and the last copy frees it.
3. `create_mirror_view` gives a host-accessible view of the same shape. "Mirrors are views of equivalent arrays residing in possibly different memory spaces."
4. `deep_copy` is the only way data moves; there is no hidden copy.
5. `parallel_for` with an integer count uses a `RangePolicy` over `[0, N)` on the default execution space. `KOKKOS_LAMBDA` is a capture-by-value lambda with the device annotation the backend needs; it captures the `View`s (cheap handle copies) and `a`.
6. Copy the result back. This `deep_copy` waits for the kernel to finish first.

Change one CMake option (`-DKokkos_ENABLE_HIP=ON` instead of CUDA) and the same file builds for AMD GPUs. For a 2-D `View<double**>`, the GPU build gets `LayoutLeft` and the host build `LayoutRight` with no source change.

**Views and mdspan.** Since 5.0, `View` is built on `std::mdspan`: "Kokkos::View has been refactored to use std::mdspan at its core," removing thousands of lines ([Kokkos blog](https://kokkos.org/blog/2025-04-view-refactor/)). A `View` converts to and from its "natural mdspan" (`LayoutLeft` → `layout_left_padded`, `LayoutRight` → `layout_right_padded`, `LayoutStride` → `layout_stride`), and an mdspan turned into a `View` is unmanaged ([View API](https://kokkos.org/kokkos-core-wiki/API/core/view/view.html)). 5.3 removed the legacy implementation entirely.

**Memory traits.** A fourth template argument adds traits: `Unmanaged` (wrap a pointer you own), `RandomAccess` (lets the backend use the read-only cache path, see [[Read-Only Data Cache and Load Cache Hints]]), `Atomic` (every access is atomic), `Restrict` and `Aligned`.

### Kokkos Hierarchical Parallelism and Scratch

`TeamPolicy` launches a league of teams, each with a fixed number of threads; on CUDA and HIP a team is a thread block. Inside, `TeamThreadRange` splits work over a team's threads and `ThreadVectorRange` over vector lanes (on GPUs, a slice of a warp). On CUDA and HIP, team threads are `threadIdx.y` and vector lanes `threadIdx.x`; for batched solvers built this way see [[Kokkos Hierarchical Parallelism for Batched Solvers]]. Teams get **scratch memory**: level 0 is the GPU's shared memory ([[Shared Memory and Bank Conflicts]]) and level 1 is a slower, larger per-team buffer. Kokkos 5.2 allowed CUDA level-0 requests above 48 kB and raised the level-1 maximum from 20 MB to 80 MB per team ([changelog](https://raw.githubusercontent.com/kokkos/kokkos/develop/CHANGELOG.md)).

`MDRangePolicy` tiles a 2-D to 6-D index space; 5.1 "overhauled MDRangePolicy implementations" for GPU performance ([OLCF briefing](https://www.olcf.ornl.gov/?p=49361466)) and 5.3 enlarged the reduction grid for it on CUDA and HIP. `Kokkos::Experimental::Graph` builds a DAG of kernels that the CUDA and HIP backends launch as a native graph ([[CUDA Graphs]]); 5.0 changed graphs to submit on the default execution space when none is given.

### RAJA - Policies Over Plain Pointers

From RAJA's own daxpy example ([tut_daxpy.cpp](https://raw.githubusercontent.com/LLNL/RAJA/develop/examples/tut_daxpy.cpp)):

```cpp
RAJA::forall<RAJA::seq_exec>(RAJA::RangeSegment(0, N), [=] (int i) {
  a[i] += b[i] * c;
});

RAJA::forall<RAJA::omp_parallel_for_exec>(RAJA::RangeSegment(0, N), [=] (int i) {
  a[i] += b[i] * c;
});

RAJA::forall<RAJA::cuda_exec<256>>(RAJA::RangeSegment(0, N),
  [=] RAJA_DEVICE (int i) {
  a[i] += b[i] * c;
});
```

- The loop body is identical in all three; only the **policy type** changes. That is RAJA's whole idea: porting "mostly means changing the loop header" ([Beckingsale et al.](https://www.osti.gov/servlets/purl/1573949)).
- `RangeSegment(0, N)` is the iteration space. Segments can also be lists of indices, and index sets combine segments.
- `cuda_exec<256>` launches a CUDA kernel with 256-thread blocks; `hip_exec<256>` and `sycl_exec<256>` are the AMD and Intel versions.
- `a`, `b` and `c` here are plain pointers and a scalar. RAJA doesn't know or care where `a` lives; if it's host memory on a discrete GPU, the CUDA kernel faults.
- Codes usually hide the policy behind a type alias chosen at build time. RAJA 2026.07 added "generic device execution policies" that "resolve automatically to the active RAJA GPU back-end", and `RAJA::expt::dynamic_forall` picks among compiled policies at run time ([release notes](https://raw.githubusercontent.com/LLNL/RAJA/develop/RELEASE_NOTES.md), [loop docs](https://raja.readthedocs.io/en/main/sphinx/user_guide/feature/loop_basic.html)).

For loop nests, `RAJA::kernel` takes a `KernelPolicy` made of nested `statement::For` entries, so the same nest can be reordered, tiled or mapped to blocks and threads by changing the type. `RAJA::launch` is the CUDA-like alternative: it "aims to unify thread/block based programming models such as CUDA/HIP/SYCL", takes `LaunchParams(Teams(n), Threads(m))`, and "optionally allows either host or device execution to be chosen at run time" ([loop docs](https://raja.readthedocs.io/en/main/sphinx/user_guide/feature/loop_basic.html)). Reductions are objects: `RAJA::ReduceSum<RAJA::cuda_reduce, double> dot(0.0);` accumulates inside the lambda, and `dot.get()` reads the result after the loop.

### Umpire and CHAI - The Memory Half of RAJA

RAJA "provides no memory model", so applications "must handle memory spaces and transfers", using CHAI or Umpire ([RAJA tutorial](https://www.olcf.ornl.gov/wp-content/uploads/RAJA_Tutorial_2hr_2023_FINAL.pdf)). Umpire's own pool example ([tut_quick_pool_1.cpp](https://raw.githubusercontent.com/LLNL/Umpire/develop/examples/tutorial/tut_quick_pool_1.cpp)):

```cpp
auto& rm = umpire::ResourceManager::getInstance();
auto allocator = rm.getAllocator(resource);             // e.g. "DEVICE"
auto pooled_allocator = rm.makeAllocator<umpire::strategy::QuickPool>(
    resource + "_pool", allocator);
double* data = static_cast<double*>(
    pooled_allocator.allocate(SIZE * sizeof(double)));
pooled_allocator.deallocate(data);
```

- `ResourceManager` is the singleton that knows every resource and allocator.
- `getAllocator("DEVICE")` returns the raw device allocator (`cudaMalloc`/`hipMalloc` underneath).
- `makeAllocator<QuickPool>(name, parent)` builds a named **pool** on top of it. The pool grabs big blocks from the parent and hands out pieces, because "frequently allocating and deallocating memory can be quite costly, especially when you are making large allocations." Its initial size "controls how large the first underlying allocation made will be" and its minimum size "controls the minimum size of any future underlying allocations" ([QuickPool tutorial](https://umpire.readthedocs.io/en/latest/_sources/sphinx/tutorial/quick_pool.rst.txt)).
- Allocators are looked up by name, so a whole multi-physics code can share one device pool instead of each package keeping its own.

The difference pools make is large. In a 4-A100 hypre setup test recorded in [[Algebraic Multigrid on GPUs]], switching the allocator to MallocAsync or Umpire cut setup from 0.877 s to 0.190 s and 0.177 s, and OpenFOAM pooled with Umpire on MI300A ([[AMD MI300A and APU Programming]]).

**CHAI** wraps a pointer in a `ManagedArray` that "moves data to the right memory space for RAJA kernels": when a RAJA loop with a GPU policy captures it, CHAI copies the data to the device if the device copy is stale ([RAJA README](https://github.com/LLNL/RAJA), [Beckingsale et al.](https://www.osti.gov/servlets/purl/1573949)). It is the RAJA counterpart of Kokkos's `DualView`, which keeps host and device copies and tracks which one was modified.

### C++ Standard Parallelism on GPUs

```cpp
#include <algorithm>
#include <execution>
#include <vector>

std::vector<float> x(n, 1.0f), y(n, 2.0f);                // 1
std::transform(std::execution::par_unseq,                  // 2
               x.begin(), x.end(), y.begin(), y.begin(),   // 3
               [a](float xi, float yi) { return a * xi + yi; });  // 4
```

1. Ordinary `std::vector`s on the heap. Heap memory is what stdpar compilers know how to make GPU-visible.
2. `par_unseq` says iterations may run in parallel and interleaved within a thread, which is what a GPU needs (no locks inside the body).
3. Random-access iterators; forward or bidirectional iterators are a compile error under nvc++ ([NVIDIA HPC SDK docs](https://docs.nvidia.com/hpc-sdk/archive/23.9/compilers/c++-parallel-algorithms/index.html)).
4. The lambda captures `a` by value, so it doesn't point at the host stack.

Built with `g++ -std=c++17`, this runs on CPU threads (libstdc++ uses TBB for parallelism where available). Built with a GPU stdpar compiler, it becomes a kernel:

| Compiler | Targets | Policies offloaded | How data reaches the GPU |
|---|---|---|---|
| `nvc++ -stdpar=gpu` (NVIDIA HPC SDK) | NVIDIA | `par` and `par_unseq` (Pascal: `par_unseq` only) | CUDA Unified Memory for heap data allocated in code compiled by nvc++; stack and globals "cannot be automatically managed" on most systems ([docs](https://docs.nvidia.com/hpc-sdk/archive/23.9/compilers/c++-parallel-algorithms/index.html)) |
| `clang++ --hipstdpar --offload-arch=...` (ROCm ≥ 6.1) | AMD | `par_unseq` only: "currently the only one that can be chosen to offload" | Assumes HMM with `HSA_XNACK=1`; or `--hipstdpar-interpose-alloc` replaces all heap allocations with managed ones ([AMD blog](https://rocm.blogs.amd.com/software-tools-optimization/hipstdpar/README.html)); forwards to rocThrust, which it ships with ([rocThrust docs](https://rocm.docs.amd.com/projects/rocThrust/en/latest/how-to/rocThrust-hipstdpar.html)) |
| `acpp --acpp-stdpar` (AdaptiveCpp) | NVIDIA, AMD (CUDA, HIP and generic SSCP flows) | `par_unseq`; `par` experimental, only where hardware gives independent forward progress | Heap allocations become SYCL shared USM; `--acpp-stdpar-system-usm` for MI300 and Grace Hopper skips that ([AdaptiveCpp docs](https://adaptivecpp.github.io/AdaptiveCpp/stdpar)) |
| `icpx -fsycl-pstl-offload` (Intel oneAPI) | SYCL devices | "automatic offloading of C++ standard parallel algorithms to a SYCL device" ([Intel docs](https://www.intel.com/content/www/us/en/docs/dpcpp-cpp-compiler/developer-guide-reference/current/fsycl-pstl-offload.html)) | Uses oneDPL underneath ([Lin et al.](https://ar5iv.labs.arxiv.org/html/2401.02680)) |

Common restrictions across these compilers: no function pointers or virtual calls in the callable, no exceptions in device code, random-access iterators only, and on AMD "selective offload is not possible" (every eligible call in a translation unit goes to the GPU). AdaptiveCpp adds **synchronization elision**: it removes the wait between back-to-back offloaded algorithms when nothing in between depends on device memory, which recovers some of the asynchrony the standard API doesn't express.

Results are close to native when memory cooperates. On MI300A, TeaLeaf took 40.884 s with HIPSTDPAR, 34.286 s with HIP and `hipMalloc`, and 39.573 s with HIP and `hipMallocManaged` plus XNACK, so most of the gap was managed memory, not the algorithm layer ([AMD blog](https://rocm.blogs.amd.com/software-tools-optimization/hipstdpar/README.html)).

### std execution - Senders and Receivers

C++17 algorithms are synchronous and don't say *where* to run. C++26's `std::execution` (P2300) adds **schedulers** (handles to execution resources), **senders** (descriptions of asynchronous work) and algorithms like `then`, `bulk` and `when_all` that compose them into graphs ([stdexec](https://github.com/NVIDIA/stdexec)). NVIDIA's reference implementation, stdexec, provides `nvexec::stream_scheduler` (one GPU) and `nvexec::multi_gpu_stream_scheduler` (all visible GPUs), compiled with `nvc++ -stdpar=gpu`; GPU features need nvc++ 26.5 or later, and nvcc is not yet supported. It is marked experimental. A PNNL/RPI Graph Challenge code built on it ran 55x faster on 8 A100s than the sequential Python reference with "no explicit CUDA code", but compared against no native GPU version ([Mandulak et al.](https://arxiv.org/pdf/2510.14050)). Senders are the standard's answer to what [[Streams, Events and Async Execution]] and Kokkos execution-space instances already do.

### Worked Example - Scoring a Port

**Application efficiency from real numbers.** TeaLeaf on MI300A ([AMD blog](https://rocm.blogs.amd.com/software-tools-optimization/hipstdpar/README.html)), with the fastest run (HIP + `hipMalloc`, 34.286 s) as the best observed:

$$e_{\text{stdpar}} = \frac{34.286}{40.884} = 0.839 \qquad e_{\text{HIP managed}} = \frac{34.286}{39.573} = 0.866$$

So the stdpar version reaches 84% of the best on that machine, and plain HIP with managed memory only 87%: the 13 to 16% loss is mostly the memory mode.

**Why the harmonic mean.** Take an illustrative code (made-up efficiencies) that reaches 0.95 on H100, 0.84 on MI300A and 0.10 on a discrete GPU where its managed memory has no page-fault support:

$$\mathrm{PP} = \frac{3}{\frac{1}{0.95} + \frac{1}{0.84} + \frac{1}{0.10}} = \frac{3}{1.053 + 1.190 + 10.000} = \frac{3}{12.243} = 0.245$$

The arithmetic mean would be $(0.95 + 0.84 + 0.10)/3 = 0.63$, which hides the fact that the code is unusable on one machine. The harmonic mean reports 0.245, and if the code didn't run there at all, 0. That is why the ICS 2025 study's OpenACC column got a zero for CloverLeaf on AMD: Clacc lacked the `host_data` clause ([Davis et al.](https://www.cs.umd.edu/~bhatele/pubs/pdf/2025/ics2025.pdf)).

### Worked Example - When Managed Memory Has No Page Faults

stdpar and `SharedSpace` codes on a discrete GPU depend on the driver migrating pages to HBM. On an AMD MI100 with XNACK disabled, pages can't migrate on fault, so the GPU reads managed memory across PCIe: Lin, McIntosh-Smith and Deakin measured BabelStream "capped at 31.5GB/s" against the MI100's 1228.8 GB/s, "a 40x difference" ([arXiv 2401.02680](https://ar5iv.labs.arxiv.org/html/2401.02680)).

What that means for one BabelStream triad step (`a[i] = b[i] + s * c[i]`) on $N = 2^{25}$ doubles per array:

$$\text{bytes} = 3 \times 8\,\text{B} \times 33{,}554{,}432 = 805{,}306{,}368\,\text{B} \approx 0.805\,\text{GB}$$

$$t_{\text{HBM}} = \frac{0.805\,\text{GB}}{1228.8\,\text{GB/s}} = 0.66\,\text{ms} \qquad t_{\text{PCIe}} = \frac{0.805\,\text{GB}}{31.5\,\text{GB/s}} = 25.6\,\text{ms}$$

Same source, same compiler, 39x slower, decided by whether the GPU can take page faults on that memory (XNACK). With XNACK on, the same paper found stdpar CloverLeaf at "approximately 70% of HIP performance", and on an APU with shared memory "nearly 90%". The fix on discrete GPUs is either page-fault support, an explicit memory space (`Kokkos::View` in `HIPSpace`, Umpire `DEVICE`), or a prefetch. On MI300A and Grace Hopper there is nothing to migrate, which is why stdpar's case is strongest there ([[Coherent CPU-GPU Superchips]], [[GPU TLBs, Page Size and Huge Pages]]).

## ***Where It Is Now***

---

*As of December 10, 2026: all three ecosystems have moved to C++20, Kokkos ships every two to four months with day-one support for new NVIDIA and AMD parts, and the measured gap to native code is small on regular kernels and still real on reductions, atomics and anything that leans on managed memory.*

- **Kokkos 5.x.** 5.3.0 (Nov 11, 2026) added a NextSilicon backend "close to feature complete", NVIDIA Rubin support (see [[Vera Rubin Architecture]]), Intel Battlemage and Hygon DCU targets, a `single` construct for serial device code, and removed the legacy `View` and code guarded by `KOKKOS_ENABLE_DEPRECATED_CODE_4`; its OpenACC backend dropped the Clacc compiler and AMD GPU support. 5.3.1 followed on Dec 7. 5.2 enabled C++23 with NVCC "available since CUDA 13.3.0" and sped up `deep_copy(v, 0)` on MI300A; 5.1 added B300 (`BLACKWELL103`) and MI350/MI355 (`AMD_GFX950`) targets and exported type traits as C++20 concepts ([changelog](https://raw.githubusercontent.com/kokkos/kokkos/develop/CHANGELOG.md), [releases](https://kokkos.org/about/releases/)). Kokkos counts 2,500+ users on its Slack, and the Kokkos-based ArborX library was part of a 2025 Gordon Bell Prize finalist cosmology simulation that ran on 9,000 Frontier nodes for a week ([LANL slides, Jan 2026](https://dalg24.github.io/files/2026-slides-lanl-from-kernels-to-standards-how-kokkos-and-standard-cpp-future-proof-critical-simulation-codes.pdf)).
- **RAJA and friends.** RAJA 2026.07.0 (Aug 4) requires C++20 and CUDA 12 or 13, added generic device policies, CUB/rocPRIM merge sorts, `RAJA::atomicGeneric`, device-side error messages and opt-in JIT through Proteus (see [[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches]]); 2026.07.1 (Sep 29) followed ([release notes](https://raw.githubusercontent.com/LLNL/RAJA/develop/RELEASE_NOTES.md)). Umpire 2026.07 also requires C++20 and added IPC shared-memory release and a node-memory query ([Umpire notes](https://raw.githubusercontent.com/LLNL/Umpire/develop/RELEASE_NOTES.md)).
- **stdpar.** Four compilers offload standard algorithms, all leaning on unified memory. The 2025 SC poster on a particle-in-cell code found stdpar improved 44% from V100 to GH200 (Thrust with UVM: 60%), but on MI300A the main loop took about 10 ns per particle versus 0.8 ns on V100, with atomic reductions in the charge projection as the bottleneck ([El Khoury et al., SC25](https://sc25.supercomputing.org/proceedings/posters/poster_files/post124s2-file2.pdf)). `std::execution` is in C++26 but GPU support is still experimental (stdexec with nvc++ 26.5+).
- **Measured portability.** ICS 2025 (UMD and LLNL; five apps; V100, A100, H100, MI50, MI250X): SYCL had the best portability score, RAJA and Kokkos close behind; CUDA was best or within 3% in 11 of 15 NVIDIA cases; Kokkos and OpenMP beat the HIP port of XSBench on Frontier; Kokkos's CloverLeaf `calc_dt` reduction was slow until rewritten from 2-D to 1-D; RAJA with shared memory ran miniBUDE "27% faster than CUDA" on H100 ([Davis et al.](https://www.cs.umd.edu/~bhatele/pubs/pdf/2025/ics2025.pdf)).
- **Ports by AI agents.** A 2026 University of Tokyo study used an AI coding agent under human direction to port about 140,000 lines of the NICAM climate model from Fortran/OpenACC to about 35,000 lines of C++ with Kokkos 5.1.1; it ran 1.71x faster than the OpenACC baseline on GH200 and 1.54x on MI300A, with human review as the bottleneck ([Ren, Shimokawabe, Yashiro](https://arxiv.org/pdf/2610.41313)). Portability layers give such ports a single target instead of three.

## ***Trade-offs & Open Problems***

---

*Every layer trades some control for one source. The open questions are about memory under unified addressing, per-backend tuning, compile cost, and keeping up with vendor features like tensor cores and asynchronous copies.*

| Approach | Gains | Costs |
|---|---|---|
| Kokkos | Layouts per memory space, explicit memory spaces, hierarchical parallelism, scratch, graphs, a math library (Kokkos Kernels), broad backend list | Owns your array type; heavy templates and long compile times; tuning knobs (team size, tile size) differ per backend |
| RAJA + Umpire + CHAI | Keeps plain pointers and existing data structures; loop transformations by policy type; strong pooling | Three libraries to integrate; memory correctness is on you or on CHAI; complex `KernelPolicy` types |
| C++ stdpar | ISO C++, no library, smallest diff, runs on CPU with any compiler | No memory spaces, streams or team-level control; managed-memory dependence; whole-file offload on AMD; algorithm coverage varies by compiler |
| Native CUDA/HIP/SYCL | Peak control: shared memory, warp primitives, [[Tensor Cores]], [[TMA and Asynchronous Copies]] | One vendor per code path |
| Directives ([[OpenMP Target Offload and Zero-Copy]]) | Works for Fortran and C; incremental | Compiler-to-compiler variance; slower reductions in the ICS 2025 study |

Open problems:

- **Unified memory is a performance mode, not a guarantee.** The same stdpar or `SharedSpace` code runs 39x slower on a discrete AMD GPU without XNACK than with HBM-resident data (worked example above). Codes that must run everywhere still keep explicit spaces, which then cost nothing on APUs but still need maintaining.
- **Reductions and atomics.** The ICS 2025 slow cases (BabelStream dot in OpenMP/OpenACC, Kokkos `calc_dt`) and the SC25 PIC projection bottleneck were all reductions or atomics. Portable reductions depend on each backend's implementation; see [[Parallel Reduction and Scan]] and [[CUDA Memory Model and Atomics]].
- **Per-backend tuning.** The NICAM HIP build reused CUDA tile sizes and reached about 0.96x of the baseline's bandwidth-normalized kernel performance, leaving "room for tuning" ([Ren et al.](https://arxiv.org/pdf/2610.41313)). A single source still needs per-target parameters, and autotuning them is ad hoc ([[GEMM Autotuning and Kernel Selection]]).
- **Compile time and debug performance.** The mdspan-based `View` brought "significant increases in compile time and memory consumption" on old GCC and "a noticeable performance slowdown" in unoptimized debug builds ([Kokkos blog](https://kokkos.org/blog/2025-04-view-refactor/)).
- **Vendor features lag.** Tensor cores, TMA, thread block clusters and warp specialization have no portable spelling in these layers; codes call vendor libraries or drop to native kernels for them ([[Warp Specialization]], [[Thread Block Clusters and Distributed Shared Memory]]).
- **API churn.** Kokkos removed tasking in 5.0 and the legacy `View` in 5.3; RAJA changed default reducer initialization in 2026.07 ("may be a breaking behavior change"). Long-lived codes pin versions.
- **Libraries under unified memory.** Vendor math libraries that branch on "is this a device pointer?" may misbehave with managed or system memory, the same issue noted for OpenMP in [[OpenMP Target Offload and Zero-Copy]].

## ***Resources***

---

*Project docs and changelogs first, then the papers that defined the models, then measurements.*

**Kokkos**
- [Kokkos releases](https://kokkos.org/about/releases/), [CHANGELOG](https://raw.githubusercontent.com/kokkos/kokkos/develop/CHANGELOG.md), [README](https://github.com/kokkos/kokkos/).
- [Memory spaces](https://kokkos.org/kokkos-core-wiki/API/core/memory_spaces.html), [View API](https://kokkos.org/kokkos-core-wiki/API/core/view/view.html), [Moving from EnableUVM to SharedSpace](https://kokkos.org/kokkos-core-wiki/_sources/usecases/Moving_from_EnableUVM_to_SharedSpace.rst.txt), [Deprecations](https://kokkos.org/kokkos-core-wiki/deprecations.html).
- [Kokkos Tutorial 02: Views and Spaces](https://kokkos.org/kokkos-tutorials/main/KokkosTutorial_02_ViewsAndSpaces.pdf).
- [Kokkos::View meets std::mdspan](https://kokkos.org/blog/2025-04-view-refactor/) (Kokkos blog, Apr 2025); [Kokkos 5.1 release briefing](https://www.olcf.ornl.gov/?p=49361466) (OLCF, Apr 2026).
- Edwards, Trott, Sunderland, [Kokkos: Enabling manycore performance portability through polymorphic memory access patterns](https://www.osti.gov/pages/biblio/1106586-kokkos-enabling-manycore-performance-portability-through-polymorphic-memory-access-patterns), JPDC 74(12), 2014.
- Trott et al., [Kokkos 3: Programming Model Extensions for the Exascale Era](https://www.ornl.gov/publication/kokkos-3-programming-model-extensions-exascale-era), IEEE TPDS 33(4), 2022.
- [From kernels to standards: how Kokkos and standard C++ future-proof critical simulation codes](https://dalg24.github.io/files/2026-slides-lanl-from-kernels-to-standards-how-kokkos-and-standard-cpp-future-proof-critical-simulation-codes.pdf), LANL, Jan 2026.

**RAJA, Umpire, CHAI**
- [RAJA repository](https://github.com/LLNL/RAJA), [release notes](https://raw.githubusercontent.com/LLNL/RAJA/develop/RELEASE_NOTES.md), [loop execution docs](https://raja.readthedocs.io/en/main/sphinx/user_guide/feature/loop_basic.html), [daxpy example](https://raw.githubusercontent.com/LLNL/RAJA/develop/examples/tut_daxpy.cpp).
- [RAJA 2-hour tutorial](https://www.olcf.ornl.gov/wp-content/uploads/RAJA_Tutorial_2hr_2023_FINAL.pdf) (OLCF, 2023).
- Beckingsale et al., [RAJA: Portable Performance for Large-Scale Scientific Applications](https://www.osti.gov/servlets/purl/1573949), P3HPC at SC19.
- [Umpire resources tutorial](https://umpire.readthedocs.io/en/main/tutorial/resources.html), [QuickPool tutorial](https://umpire.readthedocs.io/en/latest/_sources/sphinx/tutorial/quick_pool.rst.txt), [quick pool example](https://raw.githubusercontent.com/LLNL/Umpire/develop/examples/tutorial/tut_quick_pool_1.cpp), [release notes](https://raw.githubusercontent.com/LLNL/Umpire/develop/RELEASE_NOTES.md); [Umpire paper record](https://www.osti.gov/biblio/1633516), IBM J. R&D 64(3/4).

**C++ standard parallelism**
- Olsen, Lopez, Lelbach, [Accelerating Standard C++ with GPUs Using stdpar](https://developer.nvidia.com/blog/accelerating-standard-c-with-gpus-using-stdpar), NVIDIA, Aug 2020; [NVIDIA HPC SDK C++ parallel algorithms](https://docs.nvidia.com/hpc-sdk/archive/23.9/compilers/c++-parallel-algorithms/index.html).
- [C++17 parallel algorithms and HIPSTDPAR](https://rocm.blogs.amd.com/software-tools-optimization/hipstdpar/README.html), AMD, Apr 2024; [Using HIPSTDPAR](https://rocm.docs.amd.com/projects/rocThrust/en/latest/how-to/rocThrust-hipstdpar.html).
- [AdaptiveCpp C++ standard parallelism support](https://adaptivecpp.github.io/AdaptiveCpp/stdpar); [Intel -fsycl-pstl-offload](https://www.intel.com/content/www/us/en/docs/dpcpp-cpp-compiler/developer-guide-reference/current/fsycl-pstl-offload.html).
- [NVIDIA stdexec](https://github.com/NVIDIA/stdexec); Mandulak et al., [Anonymized Network Sensing using C++26 std::execution on GPUs](https://arxiv.org/pdf/2510.14050).

**Measurements and metrics**
- Pennycook, Sewall, Lee, [A Metric for Performance Portability](https://ar5iv.arxiv.org/html/1611.07409), PMBS 2016.
- Davis et al., [Taking GPU Programming Models to Task for Performance Portability](https://www.cs.umd.edu/~bhatele/pubs/pdf/2025/ics2025.pdf), ICS 2025.
- Lin, McIntosh-Smith, Deakin, [Initial evaluation of StdPar implementations on AMD GPUs for HPC](https://ar5iv.labs.arxiv.org/html/2401.02680), 2024.
- El Khoury, Lobet, Bigot, Colombet, [C++ Standard Parallelism for GPU Programming in a Particle-In-Cell Application](https://sc25.supercomputing.org/proceedings/posters/poster_files/post124s2-file2.pdf), SC25 poster.
- Ren, Shimokawabe, Yashiro, [Migrating a Legacy Scientific Application with an AI Coding Agent: NICAM from Fortran to Kokkos](https://arxiv.org/pdf/2610.41313), 2026.
- [New Kokkos release improves performance portability](https://www.exascaleproject.org/?p=20261), ECP, Feb 2022; [HPSF launch](https://www.linuxfoundation.org/press/linux-foundation-announces-the-launch-of-the-high-performance-software-foundation), Linux Foundation, May 2024.

## ***Related Notes***

---

*The native models these layers sit on, the memory systems that decide how well they run, and the kernels where portable code still struggles.*

- [[Kokkos Hierarchical Parallelism for Batched Solvers]] — TeamPolicy, scratch levels and KokkosBatched applied to batched solvers.
- [[OpenMP Target Offload and Zero-Copy]] — The directive-based alternative, with the same copy-vs-zero-copy question.
- [[OpenMP Compilation]] — How Clang and GCC lower offload regions, a backend for Kokkos and RAJA on CPUs.
- [[ROCm and HIP]] — The AMD backend, XNACK and target IDs that hipstdpar depends on.
- [[CUDA Programming Model]] — Grids, blocks and threads that `TeamPolicy` and `RAJA::launch` map onto.
- [[GPU Kernel Compilers]] — The wider map of GPU compiler stacks, including SYCL and tile DSLs.
- [[Unified Memory]] — Managed memory, the basis of `SharedSpace`, Umpire `UM` and every stdpar compiler.
- [[AMD MI300A and APU Programming]] — Where unified memory is cheap; allocation costs and pooling with Umpire.
- [[Coherent CPU-GPU Superchips]] — Grace Hopper and Grace Blackwell, the NVIDIA side of the same case.
- [[Heterogeneous Memory and GPU Drivers]] — HMM, the OS mechanism behind system-allocated memory on GPUs.
- [[Memory Coalescing]] — Why Kokkos picks `LayoutLeft` on GPUs.
- [[Shared Memory and Bank Conflicts]] — What Kokkos level-0 scratch and RAJA launch shared memory become.
- [[Parallel Reduction and Scan]] — The patterns behind `parallel_reduce` and `std::reduce`, and the usual weak spot.
- [[CUDA Memory Model and Atomics]] — The atomics Kokkos and RAJA wrap portably.
- [[CUDA Graphs]] — What `Kokkos::Experimental::Graph` launches on NVIDIA.
- [[Streams, Events and Async Execution]] — Execution-space instances and senders map onto streams.
- [[Monomorphization]] — Why template-based layers compile slowly.
- [[GPU-Resident Task Schedulers]] — Includes Kokkos's tasking API and its removal in 5.0.
- [[Krylov Solvers on GPUs]] — Trilinos and Kokkos Kernels solvers built on this layer.
- [[Sparse Triangular Solve Kernels]] — Kokkos Kernels' supernodal solve as a portable library example.
- [[Algebraic Multigrid on GPUs]] — Allocator choice (Umpire, MallocAsync) dominating setup time.
- [[Roofline Model and Arithmetic Intensity]] — Architectural efficiency for the portability metric.
- [[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches]] — JIT compilation, which RAJA now offers through Proteus.
