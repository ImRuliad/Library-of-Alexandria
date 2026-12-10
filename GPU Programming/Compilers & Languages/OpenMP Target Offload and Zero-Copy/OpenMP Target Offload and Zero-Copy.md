---
tags:
  - gpu-programming
  - openmp
  - offload
  - compilers
  - fortran
  - data-mapping
  - unified-shared-memory
  - zero-copy
  - mi300a
  - hpc
status: complete
sources:
  - https://www.openmp.org/spec-html/5.0/openmpsu109.html
  - https://www.openmp.org/specifications/
  - https://www.hpcwire.com/off-the-wire/openmp-arb-releases-openmp-6-1-api-specification/
  - https://www.nersc.gov/assets/OpenMP_Introduction_to_Offload_Oct2023_Part2.pdf
  - https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.4/conceptual/openmp.html
  - https://rocm.docs.amd.com/projects/llvm-project/en/latest/conceptual/openmp.html
  - https://conferences.computer.org/sc-wpub/pdfs/SC-W2024-6oZmigAQfgJ1GhPL0yE3pS/555400b420/555400b420.pdf
  - https://lists.llvm.org/pipermail/openmp-commits/2024-January/027394.html
  - https://codebrowser.dev/llvm/offload/test/mapping/auto_zero_copy.cpp.html
  - https://openmp.llvm.org/design/Runtimes.html
  - https://developer.nvidia.com/blog/simplifying-gpu-programming-for-hpc-with-the-nvidia-grace-hopper-superchip
  - https://docs.nvidia.com/hpc-sdk/archive/26.11/compilers/hpc-compilers-user-guide/index.html
  - https://hpc.llnl.gov/documentation/user-guides/using-el-capitan-systems/introduction-and-quickstart/fortran
  - https://rocm.blogs.amd.com/ecosystems-and-partners/fortran-journey/README.html
  - https://rocm.docs.amd.com/en/docs-7.0.0/about/release-notes.html
  - https://docs.alcf.anl.gov/aurora/programming-models/openmp-aurora
  - https://arxiv.org/pdf/2505.07392
  - https://arxiv.org/html/2410.00801v1
  - https://rocm.docs.amd.com/en/docs-7.14.0/reference/gpu-arch/mi250.html
  - https://arxiv.org/pdf/2503.00408
  - https://arxiv.org/pdf/2608.14554
  - https://par.nsf.gov/biblio/10534558-openmp-kernel-language-extensions-performance-portable-gpu-codes
  - https://www.osti.gov/biblio/2483412
  - https://gcc.gnu.org/onlinedocs/libgomp/nvptx.html
  - https://clang.llvm.org/docs/OpenMPSupport.html
  - https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20230918/500139.html
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Host Device and Device Data Environment|Host Device and Device Data Environment]]
    - [[#The Execution Hierarchy - target, teams, distribute, parallel|The Execution Hierarchy: target, teams, distribute, parallel]]
    - [[#Map Types and the Reference Count|Map Types and the Reference Count]]
    - [[#Implicit Mapping Rules|Implicit Mapping Rules]]
    - [[#Copy, Unified Shared Memory and Zero-Copy|Copy, Unified Shared Memory and Zero-Copy]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#A Saxpy in C and Fortran|A Saxpy in C and Fortran]]
    - [[#Keeping Data on the Device - target data|Keeping Data on the Device: target data]]
    - [[#Unstructured Lifetimes - enter data, exit data, update|Unstructured Lifetimes: enter data, exit data, update]]
    - [[#Device-Only Buffers - omp_target_alloc and is_device_ptr|Device-Only Buffers: omp_target_alloc and is_device_ptr]]
    - [[#Asynchronous Offload - nowait and depend|Asynchronous Offload: nowait and depend]]
    - [[#requires unified_shared_memory|requires unified_shared_memory]]
    - [[#How the Runtime Picks Copy or Zero-Copy on AMD GPUs|How the Runtime Picks Copy or Zero-Copy on AMD GPUs]]
    - [[#Worked Example - What a Map Costs on Frontier and El Capitan|Worked Example: What a Map Costs on Frontier and El Capitan]]
    - [[#Seeing What the Runtime Did - LIBOMPTARGET_INFO|Seeing What the Runtime Did: LIBOMPTARGET_INFO]]
    - [[#Compilers and Flags|Compilers and Flags]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*OpenMP target offload lets a C, C++ or Fortran program put a loop on a GPU with a pragma, and its `map` clauses say which data the GPU needs. Whether those maps copy data or just pass a pointer is decided by the hardware and the runtime, not the source, and that choice is now the biggest performance lever in OpenMP GPU codes.*

- **The model.** `#pragma omp target` runs a region on a device. `teams distribute parallel for` (Fortran: `parallel do`) spreads a loop over thread blocks and their threads, much like a CUDA grid (see [[CUDA Programming Model]]). Data reaches the device through `map(to|from|tofrom|alloc: ...)` clauses, kept alive across kernels by `target data` or `target enter data` / `target exit data`.
- **The reference count.** Every mapped object has a device copy with a count. Data is copied *in* only when the count goes from 0 to 1 and copied *out* only when it drops to 0 (unless `always` forces it), per the OpenMP 5.0 spec ([§2.19.7.1](https://www.openmp.org/spec-html/5.0/openmpsu109.html)). That rule is why wrapping kernels in a `target data` region removes copies without touching the kernels.
- **Zero-copy.** On memory that both CPU and GPU can address, the runtime can skip allocation and copies entirely and hand the kernel the host pointer. AMD's runtime does this automatically on an MI300A with XNACK on, and on discrete Instinct GPUs only on request ([ROCm OpenMP docs](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.4/conceptual/openmp.html)). AMD measured 7.8x and 4.9x speedups over copy mode on two SPECaccel 2023 codes and an 11% loss on a third ([Bertolli et al., SC-W 2024](https://conferences.computer.org/sc-wpub/pdfs/SC-W2024-6oZmigAQfgJ1GhPL0yE3pS/555400b420/555400b420.pdf)).
- **On a discrete GPU, zero-copy is not free.** Every access crosses the CPU-GPU link. On Frontier that link is 36 GB/s each way per GCD against 1.6 TB/s of HBM, and the MFC team measured 42-51% slowdowns from keeping one buffer on the host there versus no difference on El Capitan's MI300A ([MFC, 2025](https://arxiv.org/pdf/2505.07392)).
- **Fortran is the reason it matters.** On El Capitan, "OpenMP is the way to effectively use the GPUs from Fortran codes" because HIP kernels can't be written in Fortran ([LLNL](https://hpc.llnl.gov/documentation/user-guides/using-el-capitan-systems/introduction-and-quickstart/fortran)).
- **As of December 2026:** OpenMP 6.1 (Nov 12, 2026) adds multidimensional "grid" execution spaces, an `attach` map modifier and `dyn_groupprivate` ([HPCwire](https://www.hpcwire.com/off-the-wire/openmp-arb-releases-openmp-6-1-api-specification/)). AMD's LLVM-Flang-based Fortran compiler ships in ROCm 7 as the replacement for Classic Flang ([ROCm 7.0 notes](https://rocm.docs.amd.com/en/docs-7.0.0/about/release-notes.html)). How the compiler *lowers* these pragmas is in [[OpenMP Compilation]].

## ***The Problem***

---

*Huge scientific codes, many in Fortran, have to run on NVIDIA, AMD and Intel GPUs without being rewritten three times. Directives solve the rewrite, but the data has to get to the GPU somehow, and getting that wrong costs more than the kernel.*

Department of Energy codes often run to hundreds of thousands of lines, live for decades and are written by domain scientists. A CUDA port locks them to one vendor, and HIP and SYCL still mean rewriting kernels in C++. Fortran codes can't write device kernels at all on AMD systems ([LLNL](https://hpc.llnl.gov/documentation/user-guides/using-el-capitan-systems/introduction-and-quickstart/fortran)). OpenMP, which most of these codes already used for CPU threads, offers the cheapest path: annotate the hot loops and let the compiler build the kernels.

The hard part is memory. A discrete GPU has its own HBM, reached from the CPU over a link roughly 50x slower than that HBM (see the [[#Worked Example - What a Map Costs on Frontier and El Capitan|worked example]]). A naive port that maps every array in and out around every loop spends most of its time copying. A careful port keeps data resident on the GPU, but then the programmer has to track which copy (host or device) is current, and deep data structures (Fortran derived types with allocatable components, C++ objects holding pointers) have to be mapped piece by piece.

APUs and coherent superchips (MI300A, Grace Hopper) change the question again: the GPU can read host memory directly, so the maps the programmer worked hard to write may now be pure overhead. The same source has to run well on both kinds of machine.

## ***Foundations***

---

*Five ideas explain OpenMP offload: a host device that hands regions to target devices, a three-level loop hierarchy, maps governed by a reference count, implicit rules for what isn't mapped, and the choice between copying and sharing memory.*

### Host Device and Device Data Environment

An OpenMP program starts on the **host device**. A `target` construct hands a region of code to a **target device** (a GPU), and the runtime may fall back to running it on the host if no device is available. Each device has a **device data environment**: the set of variables that currently have a device copy (the spec calls each one a *corresponding list item*). The LLVM runtime keeps this as a mapping table from host address ranges to device address ranges, with a reference count per entry; its info output prints this table with a `RefCount` column ([LLVM runtime docs](https://openmp.llvm.org/design/Runtimes.html)). Programmers usually call it the "present table", and the `present` map modifier checks it.

### The Execution Hierarchy - target, teams, distribute, parallel

| Construct | What it creates | CUDA/HIP analogue |
|---|---|---|
| `target` | A region that runs on the device | A kernel launch |
| `teams` | A league of teams, each with its own threads | Thread blocks in a grid |
| `distribute` | Splits loop iterations across teams | Block-level work split |
| `parallel for` / `parallel do` | Threads inside one team, splitting that team's chunk | Threads in a block |
| `simd` | Vector lanes inside a thread | (warp lanes, implementation-defined) |
| `loop` (5.0) | Lets the compiler choose the mapping | |

The combined form `target teams distribute parallel for` puts one loop across all GPU threads at once, which LLVM compiles as an efficient SPMD-mode kernel. Splitting the constructs apart, with sequential code between `teams` and `parallel`, forces a slower generic-mode kernel; [[OpenMP Compilation]] shows the generated code for both.

OpenMP 6.1 adds **multidimensional execution spaces**, "enabling grid-based programming", which the ARB pitched as bringing "the grid-based programming style that many GPU developers know from CUDA and HIP to a portable, open standard" ([HPCwire, Nov 2026](https://www.hpcwire.com/off-the-wire/openmp-arb-releases-openmp-6-1-api-specification/)).

### Map Types and the Reference Count

The OpenMP 5.0 spec defines what a `map` does in terms of a per-object reference count ([§2.19.7.1](https://www.openmp.org/spec-html/5.0/openmpsu109.html)):

| Map type | On entry | On exit |
|---|---|---|
| `to` | Allocate if not present; count +1; copy host to device if the count is now 1 | Count −1; free at 0 |
| `from` | Allocate if not present; count +1; no copy | Count −1; copy device to host if the count is now 0, then free |
| `tofrom` (default) | As `to` | As `from` |
| `alloc` | Allocate if not present; count +1; no copy | Count −1; free at 0 |
| `release` | (exit only) | Count −1; free at 0 |
| `delete` | (exit only) | Count set to 0; free |

Two modifiers change the copy rule. `always` forces the copy "even when the count is not one (entry) or not zero (exit)". `present` (OpenMP 5.1) turns a missing object into an error: "If the list item is not present it causes a runtime error" ([ORNL/NERSC slides](https://www.nersc.gov/assets/OpenMP_Introduction_to_Offload_Oct2023_Part2.pdf)).

*In plain English: only the outermost map of an object moves data. An inner `map(tofrom: a)` on a kernel nested inside a `target data` region for `a` just bumps the count and copies nothing.* This is the most common surprise in OpenMP offload: a programmer adds `map(tofrom: y)` to a kernel to "get the results back", and nothing comes back, because an enclosing region still holds `y` with count 1. The fix is `target update from(y)` or `map(always, from: y)`.

```mermaid
sequenceDiagram
    participant H as Host code
    participant R as Runtime (present table)
    participant D as GPU memory
    H->>R: target data map(tofrom: a[0:n])
    R->>D: allocate a, copy host to device (count 0 to 1)
    H->>R: target ... map(tofrom: a[0:n])
    R-->>H: present, count 1 to 2, no copy
    Note over D: kernel runs on device a
    R-->>H: exit kernel, count 2 to 1, no copy back
    H->>R: end target data
    R->>D: count 1 to 0, copy device to host, free
```

### Implicit Mapping Rules

Anything used in a target region but not named in a clause follows default rules ([OpenMP 5.0 §2.19.7](https://www.openmp.org/spec-html/5.0/openmpsu109.html)):

- **Non-scalars (arrays, structs):** "treated as if it had appeared in a map clause with a map-type of tofrom."
- **Scalars:** "not mapped, but instead has an implicit data-sharing attribute of firstprivate". Each thread gets a copy of the value at launch; writes are lost. (Fortran scalars with `TARGET`, `ALLOCATABLE` or `POINTER` attributes are mapped `tofrom` instead.)
- **C/C++ pointers:** "treated as if it is the base pointer of a zero-length array section". The runtime looks the address up in the present table and passes the device address if found. If the pointed-to data was never mapped, the kernel gets a pointer it can't use (or, under unified memory, the host pointer, which works).

`defaultmap(...)` overrides these per category, e.g. `defaultmap(tofrom: scalar)`; OpenMP 6.1 adds a new variable category and modifier for `default` and `defaultmap` ([HPCwire](https://www.hpcwire.com/off-the-wire/openmp-arb-releases-openmp-6-1-api-specification/)).

### Copy, Unified Shared Memory and Zero-Copy

There are three ways a runtime can implement a `map`. AMD's paper names them precisely ([Bertolli et al.](https://conferences.computer.org/sc-wpub/pdfs/SC-W2024-6oZmigAQfgJ1GhPL0yE3pS/555400b420/555400b420.pdf)):

| Mode | What a map does | Needs |
|---|---|---|
| **Copy** ("legacy") | Allocates a device buffer and copies per the table above; kernels get device pointers | Any GPU |
| **Unified shared memory (USM)** | Nothing; kernels get host pointers by value. Globals get an extra level of indirection in GPU code | `#pragma omp requires unified_shared_memory`, and hardware that lets the GPU read any host page |
| **Implicit zero-copy** | Same as USM, but chosen by the runtime for a program built *without* the `requires` pragma | AMD: MI300A with XNACK on, or a discrete GPU with `OMPX_APU_MAPS=1` |

AMD's docs define the goal: "Zero-copy is the implementation of OpenMP data mapping that does not result in GPU memory allocations and CPU-to-GPU memory copies" ([ROCm OpenMP docs](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.4/conceptual/openmp.html)). Under USM "the omp requires unified_shared_memory pragma makes the map clause on target constructs optional."

On AMD GPUs the hardware feature underneath is **XNACK**, the GPU's ability to retry a memory access after a page fault; with it, a kernel can touch a `malloc` page the GPU has never seen. It must be on "both at compile- and run-time" (`--offload-arch=gfx90a:xnack+` or plain `gfx90a`, and `HSA_XNACK=1`). [[AMD MI300A and APU Programming]] covers XNACK, first-touch faults and allocator costs in depth. On NVIDIA, the equivalents are HMM on PCIe systems and the coherent NVLink-C2C link on Grace Hopper (see [[Unified Memory]] and [[Coherent CPU-GPU Superchips]]).

A fourth AMD mode, **eager maps**, keeps zero-copy's no-allocation behavior but has each `map` prefault the GPU page table for the mapped range through a ROCr call (`svm_attributes_set`), so kernels don't take first-touch faults. It doesn't need XNACK, but the prefault is a system call ([Bertolli et al.](https://conferences.computer.org/sc-wpub/pdfs/SC-W2024-6oZmigAQfgJ1GhPL0yE3pS/555400b420/555400b420.pdf)).

## ***How We Got Here***

---

*OpenMP grew device support one gap at a time: first offload, then data lifetimes that outlive a function, then unified memory, then pointer-chasing data structures, then grid-shaped execution. AMD's APU and DOE's exascale machines turned zero-copy from a spec feature into a default.*

```mermaid
timeline
    title OpenMP offload, data mapping and zero-copy
    2013 : OpenMP 4.0 target, teams, distribute, target data
    2015 : OpenMP 4.5 enter/exit data, is_device_ptr, scalars firstprivate
    2018 : OpenMP 5.0 requires unified_shared_memory, declare mapper, loop
    2020 : OpenMP 5.1 present modifier, has_device_addr, interop
    2023 : ompx_bare kernel-language extensions in LLVM
    2024 : LLVM auto zero-copy on MI300A; AMD SC-W paper; OpenMP 6.0
    2025 : ROCm 7.0 ships AMD Next-Gen Fortran on LLVM Flang
    2026 : OpenMP 6.1 grids, attach modifier, dyn_groupprivate
```

- **2013, OpenMP 4.0.** Added `target`, `teams`, `distribute` and structured `target data` regions (spec list at [openmp.org](https://www.openmp.org/specifications/)). Data could live on the device only inside one lexical block, which doesn't fit codes that allocate in one routine and compute in another.
- **2015, OpenMP 4.5.** Added unstructured `target enter data` / `target exit data`, `is_device_ptr` and `use_device_ptr` for interop with CUDA/HIP buffers, `nowait`/`depend` on target constructs, and made scalars `firstprivate` by default so a kernel no longer copied every scalar back.
- **2018, OpenMP 5.0.** Added `requires unified_shared_memory`, `declare mapper` (a reusable recipe for mapping a struct and its pointed-to members), the `loop` construct, and the rule that a bare pointer maps as a zero-length array section.
- **2020-2021, OpenMP 5.1 and 5.2.** Added the `present` modifier, `has_device_addr`, and the `interop` construct for sharing streams with native runtimes; 5.2 renamed `declare target to` to `enter`.
- **2023, a kernel language inside OpenMP.** LLVM added initial support for an OpenMP kernel language ([PR #66844](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20230918/500139.html)), with `ompx_bare` and related extensions so CUDA-style kernels can be written in OpenMP; six CUDA proxy apps ported this way "sometimes match and occasionally exceed" native CUDA/HIP on NVIDIA and AMD GPUs ([SC-W 2023](https://par.nsf.gov/biblio/10534558-openmp-kernel-language-extensions-performance-portable-gpu-codes)).
- **January 2024, automatic zero-copy.** LLVM's offload runtime gained "automatic unified shared memory on MI300A" ([PR #77512](https://lists.llvm.org/pipermail/openmp-commits/2024-January/027394.html)). The upstream test runs the same binary with `OMPX_APU_MAPS=1 HSA_XNACK=1` and checks for "Return HstPtrBegin ... for unified shared memory", then with `HSA_XNACK=0` and checks for "Creating new map entry" ([auto_zero_copy.cpp](https://codebrowser.dev/llvm/offload/test/mapping/auto_zero_copy.cpp.html)).
- **November 2024.** AMD's SC'24 workshop paper measured the modes on MI300A, and AMD previewed its LLVM-Flang-based Fortran compiler with OpenMP offload, BabelStream at 88-113% of HIP across MI250X, MI300A and MI300X ([ROCm blog, Nov 13, 2024](https://rocm.blogs.amd.com/ecosystems-and-partners/fortran-journey/README.html)).
- **2025.** ROCm 7.0 "introduces the AMD Next-Gen Fortran compiler", `llvm-flang`, as the strategic replacement for Classic Flang ([ROCm 7.0 notes](https://rocm.docs.amd.com/en/docs-7.0.0/about/release-notes.html)). The MFC flow solver ran on all of El Capitan with that compiler in OpenMP USM mode ([MFC](https://arxiv.org/pdf/2505.07392)).
- **November 12, 2026, OpenMP 6.1.** Multidimensional execution spaces, `dyn_groupprivate` for small fast device memory with runtime-sized lifetimes, an `attach` modifier on `map` for finer pointer-attachment control, and `omp_get_device_distances` for picking a device ([HPCwire](https://www.hpcwire.com/off-the-wire/openmp-arb-releases-openmp-6-1-api-specification/)).

## ***How It Works***

---

*The code patterns below are the ones real ports use, from a one-line saxpy to device-resident data with unstructured lifetimes, async launches and unified memory. They are written to the spec; they were not compiled for a GPU in this run (no GPU or offload runtime on this machine).*

### A Saxpy in C and Fortran

```c
void saxpy(int n, float a, const float *x, float *y) {
  #pragma omp target teams distribute parallel for \
          map(to: x[0:n]) map(tofrom: y[0:n])
  for (int i = 0; i < n; i++)
    y[i] = a * x[i] + y[i];
}
```

- `target`: launch this loop on the default device.
- `teams distribute parallel for`: spread iterations across thread blocks and their threads; this combined form compiles to an SPMD kernel.
- `map(to: x[0:n])`: `x` is read-only, so copy it in and never back. `x[0:n]` is an **array section** (start, length), needed because a C pointer carries no size.
- `map(tofrom: y[0:n])`: copy in, copy out.
- `n` and `a` are scalars, so they are implicitly `firstprivate`: passed by value as kernel arguments.

```fortran
subroutine saxpy(n, a, x, y)
  integer, intent(in) :: n
  real, intent(in) :: a, x(n)
  real, intent(inout) :: y(n)
  integer :: i
  !$omp target teams distribute parallel do map(to: x) map(tofrom: y)
  do i = 1, n
    y(i) = a * x(i) + y(i)
  end do
end subroutine
```

Fortran arrays carry their bounds, so `map(to: x)` needs no section. This is the shape of code that lets a Fortran solver use a GPU without a line of C++.

### Keeping Data on the Device - target data

```c
double *a = malloc(n * sizeof *a), *b = malloc(n * sizeof *b);
/* ... initialize a on the host ... */
#pragma omp target data map(tofrom: a[0:n]) map(alloc: b[0:n])
for (int it = 0; it < iters; ++it) {
  #pragma omp target teams distribute parallel for
  for (int i = 1; i < n - 1; ++i)
    b[i] = (a[i-1] + a[i] + a[i+1]) / 3.0;
  #pragma omp target teams distribute parallel for
  for (int i = 1; i < n - 1; ++i)
    a[i] = b[i];
}
```

- The `target data` region copies `a` in once and allocates `b` on the device without copying (`alloc`, since `b` is scratch).
- The two kernels name no maps. `a` and `b` are pointers, so they map implicitly as zero-length array sections; the runtime finds them present and passes device addresses. Nothing is copied per iteration.
- At the closing brace `a`'s count drops to 0, so it is copied back once; `b` is freed without a copy.

This one pragma is usually the first and largest optimization in a port: without it, every kernel would copy `a` both ways (see the [[#Worked Example - What a Map Costs on Frontier and El Capitan|worked example]]).

### Unstructured Lifetimes - enter data, exit data, update

Real codes allocate a field in a constructor and free it in a destructor, so the device lifetime can't be a block:

```c
typedef struct { int n; double *u; } field_t;

void field_create(field_t *f, int n) {
  f->n = n;
  f->u = calloc(n, sizeof *f->u);
  #pragma omp target enter data map(to: f[0:1]) map(alloc: f->u[0:n])
}
void field_to_host(field_t *f) {
  #pragma omp target update from(f->u[0:f->n])
}
void field_destroy(field_t *f) {
  #pragma omp target exit data map(delete: f->u[0:f->n], f[0:1])
  free(f->u);
}
```

- `map(to: f[0:1])` copies the struct itself (including its host value of `u`).
- `map(alloc: f->u[0:n])` allocates the array and **attaches** it: the runtime overwrites the device copy of `f->u` with the device address, so device code that follows `f->u` lands in device memory. OpenMP 6.1's new `attach` modifier gives finer control over exactly this step ([HPCwire](https://www.hpcwire.com/off-the-wire/openmp-arb-releases-openmp-6-1-api-specification/)).
- `target update from(...)` copies the current device values back without changing any count, for checkpoints or I/O.
- `map(delete: ...)` frees regardless of the count.

For structures with many pointer members, `declare mapper` (5.0) packages these steps so every `map(f)` does the deep copy.

### Device-Only Buffers - omp_target_alloc and is_device_ptr

```c
double *tmp = omp_target_alloc(n * sizeof(double), omp_get_default_device());
#pragma omp target teams distribute parallel for is_device_ptr(tmp)
for (int i = 0; i < n; ++i) tmp[i] = 0.0;
omp_target_free(tmp, omp_get_default_device());
```

`omp_target_alloc` returns a device address with no host twin, and `is_device_ptr(tmp)` tells the compiler to pass it through untranslated. Igor Sfiligoi (UCSD, 2026) argues for this style for GPU-only data: it avoids mirrored buffers going stale and the "hefty performance penalty" of default copies, and on a shared-memory APU, mirroring every buffer "effectively cuts the available memory in half". The costs are more allocation code (especially in Fortran) and the need to label buffers consistently ([Sfiligoi, arXiv 2608.14554](https://arxiv.org/pdf/2608.14554)). The paper is a position paper with no measurements.

### Asynchronous Offload - nowait and depend

```c
#pragma omp target teams distribute parallel for nowait \
        depend(out: y[0:n]) map(to: x[0:n]) map(tofrom: y[0:n])
for (int i = 0; i < n; ++i) y[i] += x[i];

#pragma omp target update from(y[0:n]) nowait depend(in: y[0:n])
/* ... host work overlaps both ... */
#pragma omp taskwait
```

- `nowait` turns the target region into a deferred task, so the host thread continues.
- `depend(out: y)` / `depend(in: y)` orders the copy-back after the kernel, like two operations on one CUDA stream (see [[Streams, Events and Async Execution]]).
- `taskwait` joins. The LLVM runtime maps such tasks onto device queues (`LIBOMPTARGET_NUM_INITIAL_STREAMS` sets how many are pre-created) ([LLVM runtime docs](https://openmp.llvm.org/design/Runtimes.html)).

On AMD, asynchronous copies are the default only up to `LIBOMPTARGET_AMDGPU_MAX_ASYNC_COPY_BYTES` (1 MB); above that "the runtime falls back to a synchronous data transfer" ([ROCm OpenMP docs](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.4/conceptual/openmp.html)).

### requires unified_shared_memory

```c
#pragma omp requires unified_shared_memory

void saxpy(int n, float a, const float *x, float *y) {
  #pragma omp target teams distribute parallel for
  for (int i = 0; i < n; i++)
    y[i] = a * x[i] + y[i];
}
```

- The `requires` directive must appear in every translation unit that has target code; it promises the program needs USM and tells the compiler and runtime to treat host pointers as valid on the device.
- No maps: `x` and `y` are plain `malloc` pointers, used directly by the GPU.
- On hardware that can't do it (AMD with XNACK off) the program gets a runtime warning, or an error with `OMPX_STRICT_SANITY_CHECKS=true` ([ROCm OpenMP docs](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.4/conceptual/openmp.html)). LLVM also offers `-fopenmp-force-usm` to get the same behavior without editing source.
- NVIDIA's HPC compilers reach the same place with a flag: NVIDIA's Grace Hopper post shows `-gpu=unified` making data clauses optional for OpenACC ([NVIDIA blog, Nov 2023](https://developer.nvidia.com/blog/simplifying-gpu-programming-for-hpc-with-the-nvidia-grace-hopper-superchip)), and the MFC team built with `-gpu=mem:unified` on Alps' GH200 nodes ([MFC](https://arxiv.org/pdf/2505.07392)).

Keeping the maps in a USM build is harmless and can still help: NVIDIA notes data clauses are "optional" under unified memory but "may lead to a performance uplift", since they act as placement hints ([NVIDIA blog](https://developer.nvidia.com/blog/simplifying-gpu-programming-for-hpc-with-the-nvidia-grace-hopper-superchip)).

### How the Runtime Picks Copy or Zero-Copy on AMD GPUs

The same binary behaves differently by machine and environment ([ROCm OpenMP docs](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.4/conceptual/openmp.html)):

| Machine | Configuration | No `requires` pragma | `requires unified_shared_memory` |
|---|---|---|---|
| MI300A | XNACK on | Implicit zero-copy | Zero-copy |
| MI300A | XNACK off | Copy | Runtime warning |
| MI200, MI300X | XNACK on, `OMPX_APU_MAPS=1` | Implicit zero-copy | Zero-copy |
| MI200, MI300X | XNACK on | Copy | Zero-copy |
| MI200, MI300X | XNACK off | Copy | Runtime warning |

```mermaid
flowchart TB
    A["map clause reached at run time"] --> B{"Program has requires<br/>unified_shared_memory?"}
    B -- yes --> C{"XNACK on?"}
    C -- yes --> Z["Zero-copy: pass host pointer"]
    C -- no --> W["Runtime warning<br/>(error with OMPX_STRICT_SANITY_CHECKS)"]
    B -- no --> D{"XNACK on and<br/>(MI300A or OMPX_APU_MAPS=1)?"}
    D -- yes --> IZ["Implicit zero-copy<br/>(globals still copied)"]
    D -- no --> CP["Copy: allocate device buffer,<br/>copy per reference count"]
```

Two details from AMD's paper: implicit zero-copy still copies mapped **global** variables system-to-system "to keep host and device copies consistent", and in copy mode on MI300A a `to` map is an HBM-to-HBM copy, since both "host" and "device" memory are the same HBM ([Bertolli et al.](https://conferences.computer.org/sc-wpub/pdfs/SC-W2024-6oZmigAQfgJ1GhPL0yE3pS/555400b420/555400b420.pdf)). `OMPX_DGPU_MAPS` forces copies "regardless of the HSA_XNACK setting" for debugging and comparison.

What the modes measured on MI300A (copy time ÷ zero-copy time, above 1 favors zero-copy), SPECaccel 2023 ([Bertolli et al., Table II](https://conferences.computer.org/sc-wpub/pdfs/SC-W2024-6oZmigAQfgJ1GhPL0yE3pS/555400b420/555400b420.pdf)):

| Benchmark | Implicit zero-copy | USM | Eager maps |
|---|---|---|---|
| 403.stencil | 0.99 | 0.99 | 0.98 |
| 404.lbm | 1.05 | 1.043 | 1.025 |
| 452.ep | 0.89 | 0.89 | 0.99 |
| 457.spC | 7.80 | 7.61 | 8.10 |
| 470.bt | 4.88 | 4.77 | 5.10 |

*In plain English: codes that re-map data around many small kernels (spC, bt) win big because zero-copy deletes all the copies; codes that map once and compute a lot (stencil, lbm) barely notice; and ep loses 11% because zero-copy moves the page-fault cost into the kernel, which eager maps mostly recovers.* For QMCPack the paper reports a 1.2x to 2.3x advantage for zero-copy; in copy mode one run made 307,607 HSA async-copy calls with 1 thread and 1,124,258 with 8, against 3 under zero-copy.

### Worked Example - What a Map Costs on Frontier and El Capitan

A simple model for one iteration of a loop whose kernel touches $B_{\text{kernel}}$ bytes and whose maps move $B_{\text{to}}$ in and $B_{\text{from}}$ out:

$$
t_{\text{iter}} \approx \frac{B_{\text{to}} + B_{\text{from}}}{\beta_{\text{link}}} + \frac{B_{\text{kernel}}}{\beta_{\text{HBM}}}
$$

*In plain English: time is copy bytes over the link speed plus kernel bytes over the memory speed.* Take the stencil above with a 4 GiB array (4.295 GB), so each sweep reads and writes about $B_{\text{kernel}} = 8.59$ GB. For simplicity the link figures below use the measured host-to-device rates for both directions.

**Frontier, one MI250X GCD.** HBM2e gives 1.6 TB/s per GCD ([AMD MI250 docs](https://rocm.docs.amd.com/en/docs-7.14.0/reference/gpu-arch/mi250.html)). The CPU link is 36 GB/s per direction, and the best measured host-to-device copy from pinned memory was 28.3 GB/s ([Schieffer et al.](https://arxiv.org/html/2410.00801v1)).

| Port | Per sweep | 100 sweeps |
|---|---|---|
| `map(tofrom: a)` on every kernel | $8.59/28.3 + 8.59/1600 = 0.304 + 0.0054 = 0.309$ s | 30.9 s |
| One `target data` around the loop | $0.0054$ s kernel only | $0.304 + 0.54 = 0.84$ s |
| Zero-copy (kernel reads and writes host memory over the link; ≈25.5 GB/s measured zero-copy host-to-device) | $8.59/25.5 = 0.34$ s | 34 s |

The first row is 57x slower per sweep than the kernel alone; hoisting the map gives a 37x end-to-end speedup with no change to the kernels. Zero-copy on a discrete GPU is the *worst* row, because every access crosses the link: that is why AMD keeps copy mode as the default on MI200/MI300X, and why the MFC team saw "performance degradation of 42% and 51% ... for FP32 and FP64" on Frontier just from keeping one Runge-Kutta stage in host memory, attributed to "the slower xGMI links between the Trento CPU and MI250X GCDs" ([MFC](https://arxiv.org/pdf/2505.07392)). Measured page migration with XNACK was only 2.8 GB/s ([Schieffer et al.](https://arxiv.org/html/2410.00801v1)).

**El Capitan, MI300A.** There is no link: host and device memory are the same HBM. Copy mode still costs something, because a `tofrom` map copies 4 GiB from one HBM address to another and back (16 GiB of extra reads and writes per round trip) and doubles the footprint. Zero-copy removes both. The MFC paper found "there is no difference between unified/in-core as the device shares a unified HBM pool."

**GH200.** The C2C link is coherent and fast enough that MFC measured "less than 5%" loss from moving to unified memory on Alps (FP64 IGR timing 3.83 to 4.18 ns in its Table 3) ([MFC](https://arxiv.org/pdf/2505.07392)).

The lesson: write the maps as if the machine were discrete, hoist them out of loops, and let the runtime turn them into no-ops where memory is shared.

### Seeing What the Runtime Did - LIBOMPTARGET_INFO

LLVM's runtime prints every mapping decision when asked ([LLVM runtime docs](https://openmp.llvm.org/design/Runtimes.html)):

```text
$ LIBOMPTARGET_INFO=-1 ./stencil
Info: Entering OpenMP data region at zaxpy.cpp:14:1 with 2 arguments:
Info: Copying data from host to device, HstPtr=0x00007fff0d259a40, ...
Info: Mapping exists (implicit) with HstPtrBegin=0x00007fff0d255a40, ...
Info: Exiting OpenMP data region at zaxpy.cpp:14:1 with 2 arguments:
Info: Host Ptr           Target Ptr         Size (B) RefCount Declaration
```

- Bit `0x01` prints kernel arguments, `0x02` flags maps that already exist, `0x20` prints copies; `-1` prints everything.
- "Mapping exists" lines are the reference count at work; a "Copying data" line inside a loop is the bug from the worked example.
- In zero-copy mode the lines change to "Return HstPtrBegin ... for unified shared memory" ([upstream test](https://codebrowser.dev/llvm/offload/test/mapping/auto_zero_copy.cpp.html)).
- `LIBOMPTARGET_KERNEL_TRACE=2` adds timing for launches and transfers on AMD ([ROCm OpenMP docs](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.4/conceptual/openmp.html)).
- `LIBOMPTARGET_MAP_FORCE_ATOMIC` exists because "the OpenMP standard guarantees that map clauses are atomic. However, the this can have a drastic performance impact" (sic) ([LLVM runtime docs](https://openmp.llvm.org/design/Runtimes.html)).

For timelines, NVIDIA builds show up in Nsight Systems and AMD builds in rocprof like any other kernel (see [[Profiling with Nsight Compute and Nsight Systems]]).

### Compilers and Flags

| Compiler | GPUs | Offload command (example) | Notes |
|---|---|---|---|
| LLVM Clang / Flang (upstream) | NVIDIA, AMD | `clang -O3 -fopenmp --offload-arch=gfx942 x.c` | Shared `offload` runtime; lowering in [[OpenMP Compilation]] |
| AMD ROCm (`amdclang`, `amdflang`) | AMD | `amdflang -fopenmp --offload-arch=gfx942 x.f90` | Downstream LLVM; `-fopenmp-target-fast`, zero-copy modes above |
| HPE Cray CCE (`crayftn`) | AMD (on HPE Cray systems) | `crayftn -O3 -fopenmp -haccel=amd_gfx942 x.f90` | LLNL's documented Fortran path on El Capitan ([LLNL](https://hpc.llnl.gov/documentation/user-guides/using-el-capitan-systems/introduction-and-quickstart/fortran)) |
| NVIDIA HPC SDK (`nvc`, `nvc++`, `nvfortran`) | NVIDIA | `nvfortran -mp=gpu x.f90` | Supports "a subset" of OpenMP; also OpenACC ([NVHPC guide](https://docs.nvidia.com/hpc-sdk/archive/26.11/compilers/hpc-compilers-user-guide/index.html)) |
| Intel oneAPI (`icx`, `icpx`, `ifx`) | Intel | `ifx -fiopenmp -fopenmp-targets=spir64_gen -Xs "-device pvc" x.f90` | Aurora's offload path ([ALCF](https://docs.alcf.anl.gov/aurora/programming-models/openmp-aurora)) |
| GCC | NVIDIA, AMD | `gcc -fopenmp -foffload=nvptx-none x.c` | Needs a GCC built with offload support ([libgomp nvptx](https://gcc.gnu.org/onlinedocs/libgomp/nvptx.html)) |

On AMD, `-fopenmp-target-fast` lets the compiler generate a specialized **no-loop** kernel (one iteration per thread, no loop inside the kernel); asking for a team count with `num_teams` gets a **big-jump-loop** kernel instead, so "avoid setting teams, threads, or schedule environment variables if you want the no-loop kernel" ([ROCm OpenMP docs](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.4/conceptual/openmp.html)). AMD also generates "cross-team optimized reduction" kernels for `reduction` clauses ([ROCm docs, latest](https://rocm.docs.amd.com/projects/llvm-project/en/latest/conceptual/openmp.html)); the general technique is in [[Parallel Reduction and Scan]].

## ***Where It Is Now***

---

*As of December 10, 2026: the standard has caught up with CUDA-style grids, the AMD Fortran toolchain has moved to LLVM Flang, and zero-copy is the default on APUs. Performance still varies by compiler and version more than by hardware.*

- **Standard.** OpenMP 6.1 was released on November 12, 2026, with multidimensional execution spaces, `dyn_groupprivate`, the `attach` map modifier, new `default`/`defaultmap` options, `omp_get_device_distances` and `omp_default_device` ([HPCwire](https://www.hpcwire.com/off-the-wire/openmp-arb-releases-openmp-6-1-api-specification/)). Compiler support for 6.0 and 6.1 features lags the spec; check the [Clang OpenMP support page](https://clang.llvm.org/docs/OpenMPSupport.html) per feature.
- **Toolchains.** LLVM 23.1 made the new offloading driver the default for all offloading, and GCC 16 "greatly reduced" OpenMP target launch overhead on AMD GPUs (both covered with sources in [[OpenMP Compilation]]). AMD's Next-Gen Fortran (`llvm-flang`) replaced Classic Flang starting in ROCm 7.0 ([ROCm 7.0 notes](https://rocm.docs.amd.com/en/docs-7.0.0/about/release-notes.html)).
- **Zero-copy in production.** MFC ran 113T grid points on 10,750 El Capitan nodes with 97% weak-scaling efficiency using AMD's next-gen Flang in OpenMP USM mode, and, with OpenACC or OpenMP, >200T grid points on 9,408 Frontier nodes ([MFC, arXiv 2505.07392](https://arxiv.org/pdf/2505.07392)). On Grace Hopper, ORNL's optimized OpenMP sum reductions reached 89-95% of peak GPU memory bandwidth, and co-running the reduction on CPU and GPU in unified-memory mode averaged 2.48x or 1.07x over GPU-only depending on where the input lived ([OSTI 2483412](https://www.osti.gov/biblio/2483412)).
- **Performance gap to native.** AMD's own BabelStream ports reach 88-113% of HIP ([ROCm blog](https://rocm.blogs.amd.com/ecosystems-and-partners/fortran-journey/README.html)). Independent microbenchmarks from Brookhaven found OpenMP offload "generally slower" than CUDA and HIP on the kernels tested, with regressions between Clang versions; on Frontier, atomic-capture time fell from 47.27 µs (ROCm 5.4.3) to 22.49 µs (AFAR 25.12) for the same code ([Atif et al., arXiv 2503.00408](https://arxiv.org/pdf/2503.00408)).
- **Style debate.** With APUs common, the argument has shifted from "how do I write the maps" to "should data be mirrored at all": Sfiligoi (2026) recommends device-only buffers plus a few mirrored ones for CPU access, and notes that many GPU libraries' behavior under unified memory "is often undefined" ([arXiv 2608.14554](https://arxiv.org/pdf/2608.14554)).

## ***Trade-offs & Open Problems***

---

*Directives buy portability and a small diff, and pay for it in control, in compiler-to-compiler variance and in a memory model whose behavior depends on the machine it runs on.*

| Choice | Gains | Costs |
|---|---|---|
| Explicit maps, copy mode | Works on every GPU; data placement is visible | Programmer tracks which copy is current; deep copies of nested data are verbose |
| `requires unified_shared_memory` | Smallest diff; no stale copies; full APU memory | Fails (warning/error) on hardware without page-fault support; discrete GPUs read over a slow link |
| Implicit zero-copy (runtime picks) | Same binary is fast on MI300A and correct on MI300X | Behavior depends on `HSA_XNACK` and env vars at run time; first-touch faults move into kernels |
| Device-only buffers (`omp_target_alloc`) | No mirrored memory; no staleness | More code; host can't touch the data on a discrete GPU |
| `ompx_bare` / kernel-style extensions | CUDA-like control in OpenMP | Non-standard; LLVM-only |

Open problems:

- **Stale-copy bugs.** In copy mode, a host write after `target enter data` is silently invisible to the device until `target update to`. The reference-count rule that makes nested maps cheap also makes the "I mapped it `tofrom` and nothing came back" bug common. `present` modifiers and `LIBOMPTARGET_INFO` help, but there is no static checker in wide use.
- **Same source, different machines.** A USM-only code runs on MI300A and GH200 but not on a discrete MI300X without XNACK. Codes that want both keep the maps, which then cost nothing on APUs but still have to be maintained.
- **First-touch and TLB costs.** Zero-copy moves page faults into kernels; AMD's eager maps trade them for system calls (QMCPack: "under a second" saved, "a few seconds" of prefaulting) ([Bertolli et al.](https://conferences.computer.org/sc-wpub/pdfs/SC-W2024-6oZmigAQfgJ1GhPL0yE3pS/555400b420/555400b420.pdf)). Page size and TLB reach then matter; see [[GPU TLBs, Page Size and Huge Pages]] (planned).
- **Atomics on shared memory.** AMD's fast FP atomics (`-munsafe-fp-atomics`) are unsafe on fine-grained memory, which is what XNACK-backed host memory is; such data should be mapped explicitly first ([ROCm OpenMP docs](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.4/conceptual/openmp.html)). See [[CUDA Memory Model and Atomics]].
- **Compiler variance.** The same pragma can produce SPMD or generic kernels, no-loop or big-jump kernels, depending on clauses and compiler; performance across Clang versions is not monotonic ([Atif et al.](https://arxiv.org/pdf/2503.00408)). Codes pin compiler versions per machine.
- **Libraries.** Calling cuBLAS or rocBLAS from OpenMP needs `use_device_ptr`/`use_device_addr` or `interop`; under unified memory, libraries that branch on "is this a device pointer?" may misbehave ([Sfiligoi](https://arxiv.org/pdf/2608.14554)).
- **Portability layers compete.** Kokkos, RAJA and C++ standard parallelism solve the same problem from C++, with explicit memory spaces; see [[Performance Portability Layers - Kokkos, RAJA and C++ stdpar]] (planned).

## ***Resources***

---

*Primary specs and vendor docs first, then measurements.*

**Specifications and runtime docs**
- [OpenMP 5.0 §2.19.7 Data-Mapping Rules](https://www.openmp.org/spec-html/5.0/openmpsu109.html): the reference-count definition of `map`.
- [OpenMP specifications index](https://www.openmp.org/specifications/) and [OpenMP 6.1 release, HPCwire, Nov 12, 2026](https://www.hpcwire.com/off-the-wire/openmp-arb-releases-openmp-6-1-api-specification/).
- [LLVM/OpenMP Runtimes](https://openmp.llvm.org/design/Runtimes.html): `LIBOMPTARGET_*` variables and info output.
- [ROCm OpenMP support (docs-7.2.4)](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.4/conceptual/openmp.html) and [latest](https://rocm.docs.amd.com/projects/llvm-project/en/latest/conceptual/openmp.html): XNACK, zero-copy tables, `OMPX_*` variables, specialized kernels.
- [LLVM PR #77512](https://lists.llvm.org/pipermail/openmp-commits/2024-January/027394.html) and its [auto_zero_copy.cpp test](https://codebrowser.dev/llvm/offload/test/mapping/auto_zero_copy.cpp.html).
- [NVIDIA HPC Compilers User's Guide 26.11](https://docs.nvidia.com/hpc-sdk/archive/26.11/compilers/hpc-compilers-user-guide/index.html).
- [LLNL El Capitan Fortran quickstart](https://hpc.llnl.gov/documentation/user-guides/using-el-capitan-systems/introduction-and-quickstart/fortran), [ALCF Aurora OpenMP guide](https://docs.alcf.anl.gov/aurora/programming-models/openmp-aurora), [GCC libgomp nvptx](https://gcc.gnu.org/onlinedocs/libgomp/nvptx.html).

**Tutorials**
- Pophale, Budiardja, Elwasif (ORNL), [Introduction to OpenMP Offload Part II](https://www.nersc.gov/assets/OpenMP_Introduction_to_Offload_Oct2023_Part2.pdf), Oct 2023.

**Papers and measurements**
- Bertolli et al. (AMD), [Performance Analysis of Runtime Handling of Zero-Copy for OpenMP Programs on MI300A APUs](https://conferences.computer.org/sc-wpub/pdfs/SC-W2024-6oZmigAQfgJ1GhPL0yE3pS/555400b420/555400b420.pdf), SC-W 2024.
- [MFC at full scale on El Capitan, Frontier and Alps](https://arxiv.org/pdf/2505.07392), 2025: OpenMP USM in production and unified vs in-core numbers.
- Schieffer et al., [Understanding Data Movement in AMD Multi-GPU Systems with Infinity Fabric](https://arxiv.org/html/2410.00801v1): measured Frontier CPU-GCD bandwidths.
- Atif et al. (BNL/LBNL), [A Microbenchmark Framework for Performance Evaluation of OpenMP Target Offloading](https://arxiv.org/pdf/2503.00408).
- Sfiligoi (UCSD), [The benefits and challenges of explicit memory management in OpenMP Target GPU offloading](https://arxiv.org/pdf/2608.14554), 2026.
- [OpenMP Kernel Language Extensions for Performance Portable GPU Codes](https://par.nsf.gov/biblio/10534558-openmp-kernel-language-extensions-performance-portable-gpu-codes), SC-W 2023.
- [Sum Reduction with OpenMP Offload on NVIDIA Grace-Hopper](https://www.osti.gov/biblio/2483412), ORNL.
- [Introducing AMD's Next-Gen Fortran Compiler](https://rocm.blogs.amd.com/ecosystems-and-partners/fortran-journey/README.html), ROCm blog, Nov 2024; [ROCm 7.0 release notes](https://rocm.docs.amd.com/en/docs-7.0.0/about/release-notes.html).
- Lopez, Larkin et al., [Simplifying GPU Programming for HPC with the NVIDIA Grace Hopper Superchip](https://developer.nvidia.com/blog/simplifying-gpu-programming-for-hpc-with-the-nvidia-grace-hopper-superchip), Nov 2023.
- [AMD Instinct MI250 microarchitecture](https://rocm.docs.amd.com/en/docs-7.14.0/reference/gpu-arch/mi250.html).

## ***Related Notes***

---

*How the pragmas are compiled, the memory systems that make zero-copy possible, and the alternatives.*

- [[OpenMP Compilation]] — How Clang and GCC lower `target` regions: outlining, SPMD vs generic kernels, the offload driver.
- [[AMD MI300A and APU Programming]] — XNACK, allocators and first-touch costs behind zero-copy.
- [[Unified Memory]] — CUDA's managed memory and HMM, the NVIDIA side of USM.
- [[Coherent CPU-GPU Superchips]] — Grace Hopper and Grace Blackwell, where unified memory is cheap.
- [[ROCm and HIP]] — The AMD stack and target IDs like `gfx942:xnack+`.
- [[CUDA Programming Model]] — Grids, blocks and threads that `teams` and `parallel` map onto.
- [[Streams, Events and Async Execution]] — What `nowait` and `depend` become underneath.
- [[Kernel Launch Internals and Launch Overhead]] — Why many small target regions cost more than their maps.
- [[Parallel Reduction and Scan]] — What a `reduction` clause has to generate.
- [[CUDA Memory Model and Atomics]] — Atomics and coherence on shared memory.
- [[Profiling with Nsight Compute and Nsight Systems]] — Timelines for offloaded kernels.
- [[Debugging with compute-sanitizer and cuda-gdb]] — Includes AddressSanitizer for OpenMP device code on ROCm.
- [[GPU TLBs, Page Size and Huge Pages]] — Page-size effects on zero-copy (planned).
- [[Performance Portability Layers - Kokkos, RAJA and C++ stdpar]] — The C++ alternatives (planned).
- [[GPU Kernel Compilers]] — Wider survey of GPU compiler stacks.
