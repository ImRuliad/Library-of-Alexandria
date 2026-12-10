---
tags:
  - compilers
  - toolchains
  - openmp
  - parallelism
  - outlining
  - gpu-offload
  - llvm
  - gcc
  - runtimes
status: complete
sources:
  - https://gcc.gnu.org/onlinedocs/gcc-16.2.0/libgomp/Implementing-PARALLEL-construct.html
  - https://www.airs.com/dnovillo/Papers/gcc2006.pdf
  - https://gnu.googlesource.com/gcc/+/refs/heads/trunk/gcc/omp-expand.cc
  - https://gcc.gnu.org/onlinedocs/gcc/OpenMP-and-OpenACC-Options.html
  - https://gcc.gnu.org/onlinedocs/gcc-16.1.0/libgomp/nvptx.html
  - https://gcc.gnu.org/legacy-ml/gcc/2014-07/msg00226.html
  - https://gcc.gnu.org/gcc-16/changes.html
  - https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CGOpenMPRuntime.cpp
  - https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CGOpenMPRuntimeGPU.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Frontend/OpenMP/OMPIRBuilder.h
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Frontend/OpenMP/OMPIRBuilder.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/OpenMPOpt.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Frontend/OpenMP/OMPDeviceConstants.h
  - https://github.com/llvm/llvm-project/blob/main/offload/include/Shared/Environment.h
  - https://openmp.llvm.org/optimizations/OpenMPOpt.html
  - https://openmp.llvm.org/remarks/OptimizationRemarks.html
  - https://openmp.llvm.org/remarks/OMP101.html
  - https://clang.llvm.org/docs/OffloadingDesign.html
  - https://clang.llvm.org/docs/OpenMPSupport.html
  - https://releases.llvm.org/23.1.0/tools/clang/docs/ReleaseNotes.html
  - https://releases.llvm.org/23.1.0/tools/flang/docs/ReleaseNotes.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20190114/619443.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210705/935697.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210705/935728.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20221024/1089958.html
  - https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20260202/803466.html
  - https://discourse.llvm.org/t/rfc-summary-of-f18-openmp-design/53776
  - https://discourse.llvm.org/t/openmp-3-1-implementation-complete/36525
  - https://discourse.llvm.org/t/rfc-introducing-llvm-project-offload/74302
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240415/1343925.html
  - https://researchr.org/publication/DoerfertDF19
  - https://cvw.cac.cornell.edu/openmp/intro/history-evolution
  - https://gcc.gnu.org/pipermail/gcc-patches/2017-May/473723.html
  - https://www.businesswire.com/news/home/20241114597184/en/OpenMP-ARB-Releases-OpenMP-6.0-for-Easier-Programming
  - https://www.hpcwire.com/off-the-wire/openmp-arb-releases-openmp-6-1-api-specification/
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Fork-Join, Outlining and a Runtime|Fork-Join, Outlining and a Runtime]]
    - [[#Data Sharing Becomes an Argument List|Data Sharing Becomes an Argument List]]
    - [[#Worksharing Is Arithmetic Plus Runtime Calls|Worksharing Is Arithmetic Plus Runtime Calls]]
    - [[#GPUs Change the Execution Model|GPUs Change the Execution Model]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#GCC - omp-low, omp-expand and libgomp|GCC - omp-low, omp-expand and libgomp]]
    - [[#Worked Example - One Parallel Loop in GCC|Worked Example - One Parallel Loop in GCC]]
    - [[#Clang - Captured Statements and __kmpc_fork_call|Clang - Captured Statements and __kmpc_fork_call]]
    - [[#Worked Example - The Same Loop in Clang|Worked Example - The Same Loop in Clang]]
    - [[#Reductions and Dynamic Schedules|Reductions and Dynamic Schedules]]
    - [[#OpenMPIRBuilder - One Lowering for Clang, Flang and MLIR|OpenMPIRBuilder - One Lowering for Clang, Flang and MLIR]]
    - [[#Seeing Through the Runtime - Callback Metadata|Seeing Through the Runtime - Callback Metadata]]
    - [[#Target Regions - Host Side|Target Regions - Host Side]]
    - [[#Target Regions - Device Side and the Two Kernel Modes|Target Regions - Device Side and the Two Kernel Modes]]
    - [[#OpenMPOpt - SPMDization, State Machines and Globalization|OpenMPOpt - SPMDization, State Machines and Globalization]]
    - [[#Worked Example - A Generic Kernel Turned SPMD|Worked Example - A Generic Kernel Turned SPMD]]
    - [[#GCC Offloading|GCC Offloading]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*An OpenMP compiler turns each parallel region into a separate function and hands that function to a runtime library, which runs it on a team of threads. Everything else (data sharing, loop splitting, reductions, GPU offload) is bookkeeping around that one move, and most of the optimization work is undoing the damage the move does.*

- **The core move is outlining.** `#pragma omp parallel` cuts its body out into a new function (GCC names it `f._omp_fn.0`, Clang `f.omp_outlined`) and replaces it with one runtime call: `GOMP_parallel` in GCC's libgomp, `__kmpc_fork_call` in LLVM's libomp. The runtime wakes a team of threads and every thread calls the outlined function. This is the same region extraction described in [[Partial Inlining and Function Outlining]], used for parallelism instead of code layout.
- **Data-sharing clauses become an argument list.** Variables the region reads or writes are packed into a struct (GCC's `.omp_data_s`) or passed as pointer arguments (Clang). `shared` means "pass the address"; `firstprivate` means "pass a copy". GCC 13 passed read-only scalars by value in our example; Clang 18 passed them by address, which made the vectorizer insert a run-time overlap check against the scalar.
- **Worksharing is arithmetic plus runtime calls.** A `static` schedule is computed inline from the thread number and team size; `dynamic` and `guided` call the runtime each time a thread needs a new chunk. Reductions become per-thread copies combined at the end with atomics or a runtime-arbitrated critical section.
- **Outlining blinds the optimizer**, because the only call to the new function goes through an opaque runtime entry point. LLVM fixed this in 2019 with `!callback` metadata on `__kmpc_fork_call`, which lets interprocedural passes treat the runtime call as a call to the outlined function.
- **GPU offload adds a second compile and a second problem.** `#pragma omp target` compiles the region for the device as a kernel and calls `__tgt_target_kernel` on the host, with a host fallback if offload fails. OpenMP's model (one main thread that later forks) fits GPUs badly, so a *generic-mode* kernel parks all but one thread in a state machine. LLVM's **OpenMPOpt** pass rewrites such kernels into *SPMD mode* (every thread runs from the start, sequential code guarded by `thread_id == 0` plus barriers), builds custom state machines when it can't, and moves runtime-"globalized" variables into registers or shared memory.
- **Measured here** (GCC 13.3, Clang 18.1, x86-64 host, device IR for `sm_80` without the device runtime): GCC outlined `scale._omp_fn.0` and split the loop inline with `omp_get_num_threads`; Clang outlined `scale.omp_outlined` and called `__kmpc_for_static_init_4`. For a `target teams` region with sequential code before a nested `parallel for`, Clang printed "Transformed generic-mode kernel to SPMD-mode" (OMP120) and replaced three globalized variables with shared memory (OMP111).
- **As of December 2026:** OpenMP 6.1 was released on November 12, 2026 ([HPCwire](https://www.hpcwire.com/off-the-wire/openmp-arb-releases-openmp-6-1-api-specification/)). LLVM 23.1 made Clang's new offloading driver the default "for all offloading compilations" ([Clang 23 notes](https://releases.llvm.org/23.1.0/tools/clang/docs/ReleaseNotes.html)); GCC 16 "greatly reduced" launch overhead for OpenMP target regions on AMD GPUs ([GCC 16 changes](https://gcc.gnu.org/gcc-16/changes.html)). Clang is moving toward one shared lowering, the OpenMPIRBuilder, which Flang and ClangIR already use.

---

## ***The Problem***

---

*OpenMP lets a programmer mark a block "run this in parallel" with a pragma. The compiler has to turn that annotation into real threads, real memory for each variable, and real synchronization, without a thread library call in the source to start from.*

```c
void scale(double *a, double s, int n) {
  #pragma omp parallel for
  for (int i = 0; i < n; i++)
    a[i] *= s;
}
```

Nothing in this C function creates a thread. The pragma asks for three things the language itself has no words for:

1. **A team of threads** must run the loop body, and the function must not return until all of them finish (an implicit barrier).
2. **Each variable needs a sharing rule.** `a`, `s` and `n` are shared by default; the loop counter `i` is private to each thread. The compiler must give each thread access to the shared values and its own `i`.
3. **The iterations must be divided** among the threads, here by the default schedule.

Threads in every mainstream runtime start by calling a function pointer (think `pthread_create(&t, NULL, fn, arg)`). So the loop body, which today lives in the middle of `scale`, has to become its own function with its own arguments. That's the central transformation of OpenMP compilation: **outlining**. Everything after that is a question of what the outlined function receives, what runtime calls go around it, and how much optimization the compiler can recover once the code is split across a function boundary and an opaque runtime call.

GPU offload (`#pragma omp target`) makes it harder. The region must be compiled a second time for a different instruction set, packaged next to the host binary, launched through a driver at run time, and made to fit a machine where thousands of threads start at once rather than one thread that later forks.

---

## ***Foundations***

---

*Four ideas explain almost every line of generated code: fork-join execution through outlined functions, data-sharing clauses turned into arguments, worksharing as index arithmetic or runtime calls, and the mismatch between OpenMP's fork-join model and GPUs' all-threads-at-once model.*

### Fork-Join, Outlining and a Runtime

OpenMP is a *fork-join* model. One thread runs the program; at a `parallel` construct it forks a team, the team runs the region, and the team joins at the end. A compiler implements this with three pieces:

| Piece | GCC | LLVM (Clang, Flang) |
|---|---|---|
| Outlined region | `f._omp_fn.N` | `f.omp_outlined` (Clang), `f..omp_par` (OpenMPIRBuilder) |
| Fork call | `GOMP_parallel(fn, data, num_threads, flags)` | `__kmpc_fork_call(loc, nargs, fn, args...)` |
| Runtime library | libgomp | libomp (CPU), libomptarget plus the device runtime (offload) |

Outlining is legal because a parallel region is a *structured block*: single entry, single exit. GCC's original design notes that parallel regions are single-entry single-exit and that its expansion phase relies on it ([Novillo, GCC Summit 2006](https://www.airs.com/dnovillo/Papers/gcc2006.pdf)). That's the same property LLVM's `CodeExtractor` needs before it will cut a region out (see [[Partial Inlining and Function Outlining]]).

The calling thread is part of the team: it doesn't sit and wait, it calls the outlined function too. libgomp's ABI documentation describes the calling thread running the subfunction directly after the runtime sets up the team ([libgomp, Implementing PARALLEL](https://gcc.gnu.org/onlinedocs/gcc-16.2.0/libgomp/Implementing-PARALLEL-construct.html)).

### Data Sharing Becomes an Argument List

Each variable used inside a region gets a data-sharing attribute, and each attribute has a standard lowering:

| Clause | Meaning | Lowering |
|---|---|---|
| `shared` | All threads see one copy | Pass its address (or, if it is never written and its address never taken, its value) |
| `private` | Each thread gets its own, uninitialized | Local variable in the outlined function |
| `firstprivate` | Own copy, initialized from the original | Pass the value; copy into a local |
| `lastprivate` | Own copy; the last iteration's value is written back | Local plus a conditional store through the original's address |
| `reduction(op:x)` | Own copy, initialized to op's identity; combined at the end | Local plus a combine step (atomic, lock, or tree) |

GCC packs the passed values and addresses into one struct per region, `.omp_data_s`. In Novillo's description, `.omp_data_o` is the outgoing struct in the parent and `.omp_data_i` is a pointer to it in the child; shared variables go by reference and copy-in variables by value ([Novillo 2006](https://www.airs.com/dnovillo/Papers/gcc2006.pdf)). Clang instead passes each captured variable as its own pointer argument through the variadic `__kmpc_fork_call`.

The choice matters for optimization. A value passed by address is a pointer the outlined function can't see the origin of, so alias analysis has to assume it might overlap anything else (see [[Pointer and Alias Analysis]]).

### Worksharing Is Arithmetic Plus Runtime Calls

`#pragma omp for` splits a loop's iterations among the team. With `schedule(static)` and no chunk size, each thread can compute its own range from two numbers the runtime knows: its thread number $t$ and the team size $T$. For $n$ iterations, let $q = \lfloor n / T \rfloor$ and $r = n \bmod T$. Then thread $t$ runs

$$
\text{start}_t = t \cdot q + \min(t, r), \qquad \text{len}_t = q + [\,t < r\,]
$$

**In plain English:** everyone gets $q$ iterations, and the first $r$ threads get one extra, so the ranges are contiguous and differ in length by at most one. GCC emits exactly this inline (see the worked example). Dynamic and guided schedules can't be precomputed, so each thread calls the runtime (`GOMP_loop_*_next`, `__kmpc_dispatch_next_4`) to grab its next chunk.

Every worksharing construct ends with an implicit barrier unless it says `nowait`. When a `for` is the whole body of a `parallel`, the compiler drops the loop's barrier because the region's join already is one; GCC's lowering marks the loop `#pragma omp for nowait` for that reason.

### GPUs Change the Execution Model

On a CPU, "fork a team" means waking pooled threads. On a GPU every thread of a kernel launch starts at once (see [[CUDA Programming Model]]). OpenMP's device model has two levels: `teams` (map to thread blocks) and `parallel` (threads within a block). Code inside a `target teams` region but outside any `parallel` must run on *one* thread per team, and the team's other threads must wait until a `parallel` arrives.

LLVM calls a kernel compiled that way a **generic-mode** kernel: one main thread runs the sequential code, and the others spin in a *state machine* waiting for the main thread to post a parallel region to run. A kernel whose body is a single combined `target teams distribute parallel for` doesn't need any of that: every thread runs the same code from the start. That's an **SPMD-mode** kernel. The flags are spelled out in LLVM's `OMPDeviceConstants.h`: `OMP_TGT_EXEC_MODE_GENERIC = 1`, `OMP_TGT_EXEC_MODE_SPMD = 2`, and `GENERIC_SPMD = 3` for a kernel that started generic and was converted ([OMPDeviceConstants.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Frontend/OpenMP/OMPDeviceConstants.h)).

The other GPU problem is memory. GPU threads have private stacks that other threads can't read, but OpenMP says a variable declared in sequential code is shared with the threads of a later nested `parallel`. The compiler handles this by **globalization**: it allocates such variables through the runtime (`__kmpc_alloc_shared`) in memory every thread can reach. LLVM's docs put the cost plainly: "Data cannot be shared between the threads in a GPU by default", and leftover globalization "should be treated as a defect in the program" ([OpenMPOpt docs](https://openmp.llvm.org/optimizations/OpenMPOpt.html)).

---

## ***How We Got Here***

---

*OpenMP started in 1997 as shared-memory pragmas for Fortran. Its compilers settled on outlining plus a runtime by the mid-2000s; the 2013 addition of accelerators and LLVM's 2019 to 2022 work on making outlined code optimizable shaped the rest.*

```mermaid
timeline
    title OpenMP compilation
    1997 : OpenMP 1.0 for Fortran
    2005 : OpenMP 2.5 merges the Fortran and C/C++ specs
    2006 : GOMP described at the GCC Summit (Novillo), headed for GCC 4.2
    2008 : OpenMP 3.0 adds tasks
    2013 : OpenMP 4.0 adds target offload and simd
    2015 : Clang completes OpenMP 3.1
    2019 : LLVM callback metadata; TRegion paper; Flang plans OpenMPIRBuilder
    2021 : OpenMPOpt SPMDization and custom GPU state machines
    2022 : Custom state machines deferred to link time
    2024 : libomptarget moves to llvm-project/offload; OpenMP 6.0
    2026 : OpenMP 6.1; Clang new offload driver is the default for all offloading
```

- **1997 to 2008, the standard.** OpenMP 1.0 (1997) was Fortran only, with C/C++ following; 2.5 (2005) merged the two specs; 3.0 (2008) added tasks; 4.0 (2013) added accelerators and SIMD ([Cornell Virtual Workshop](https://cvw.cac.cornell.edu/openmp/intro/history-evolution)).
- **2006, GOMP.** Diego Novillo (Red Hat) described GCC's implementation of OpenMP 2.5 for C, C++ and Fortran: front ends emit GENERIC, a lowering pass (`pass_lower_omp`) builds the data-sharing struct, and an expansion pass (`pass_expand_omp`) outlines each parallel body and turns directives into libgomp calls. The paper calls libgomp "essentially a wrapper around the POSIX threads library" and says the work was scheduled for GCC 4.2 ([Novillo 2006](https://www.airs.com/dnovillo/Papers/gcc2006.pdf)).
- **2015, Clang.** On May 7, 2015, Andrey Bokhanko announced that Clang's "OpenMP 3.1 implementation ... is fully complete", with a patch from Alexey Bataev to make libomp the default for `-fopenmp` to follow ([LLVM Discourse](https://discourse.llvm.org/t/openmp-3-1-implementation-complete/36525)).
- **2019, making outlined code optimizable.** Johannes Doerfert landed *abstract call sites*, which let interprocedural constant propagation work "for callbacks, e.g., OpenMP runtime calls or pthreads_create" ([r351628, Jan 2019](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20190114/619443.html)). The same year Doerfert, Monsalve Diaz and Finkel presented the TRegion interface for target regions at IWOMP ([researchr](https://researchr.org/publication/DoerfertDF19)), and Kiran Chandramohan's Flang design put OpenMP in an MLIR dialect translated to LLVM IR by a new OpenMPIRBuilder shared with Clang ([RFC, Nov 2019](https://discourse.llvm.org/t/rfc-summary-of-f18-openmp-design/53776)).
- **2021, OpenMPOpt for GPUs.** On July 10, 2021, Doerfert committed SPMD detection, which "analyzes a kernel and tracks if it can be executed in SPMD-mode" ([d39179d](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210705/935697.html)), and custom state machines for generic regions "based on the potentially called parallel regions", crediting TRegions as the inspiration ([d9659bf](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210705/935728.html)).
- **2022, link-time state machines.** A fix made the custom state machine wait until the device runtime's kernel-init function is *defined*, that is, until LTO; SPMD conversion can still happen early ([41a278f](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20221024/1089958.html)).
- **2023 to 2024, LLVM/Offload.** Doerfert proposed `llvm-project/offload` on October 22, 2023 because everyone "has to write, maintain, and distribute their own flavor of an offload runtime" ([RFC](https://discourse.llvm.org/t/rfc-introducing-llvm-project-offload/74302)); `openmp/libomptarget` moved to `/offload` in April 2024 ([PR #75125](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240415/1343925.html)). OpenMP 6.0 followed on November 14, 2024, adding free-agent threads, task graph recording, `workdistribute` and `groupprivate` ([OpenMP ARB](https://www.businesswire.com/news/home/20241114597184/en/OpenMP-ARB-Releases-OpenMP-6.0-for-Easier-Programming)).

---

## ***How It Works***

---

*GCC and Clang take the same steps in a different order and with different runtimes. Both outline; both call a runtime; for GPUs, LLVM adds an interprocedural pass that rewrites kernels after the fact. The examples below are real compiler output from this machine unless marked as a sketch.*

### GCC - omp-low, omp-expand and libgomp

GCC lowers OpenMP in two GIMPLE passes ([omp-expand.cc](https://gnu.googlesource.com/gcc/+/refs/heads/trunk/gcc/omp-expand.cc); [Novillo 2006](https://www.airs.com/dnovillo/Papers/gcc2006.pdf)):

```mermaid
flowchart LR
    A["C / C++ / Fortran<br/>with pragmas"] --> B["GENERIC<br/>OMP_PARALLEL, OMP_FOR"]
    B --> C["gimplify:<br/>data-sharing clauses"]
    C --> D["omplower:<br/>.omp_data_s, rewrite<br/>variable references"]
    D --> E["CFG build"]
    E --> F["ompexp:<br/>outline _omp_fn.N,<br/>insert GOMP_* calls"]
    F --> G["SSA, normal<br/>optimizations"]
```

1. **`omplower`** decides each variable's sharing, builds the `.omp_data_s` struct, fills `.omp_data_o` in the parent and rewrites uses in the region to load from `.omp_data_i`.
2. **`ompexp`** builds the region tree, moves each region's blocks into a new function (`_omp_fn.N`), and replaces the directives with libgomp calls or inline code.

Expansion runs before SSA construction; Novillo's paper notes that "omp parallel regions cannot be put into SSA form" in that design. The libgomp ABI docs still describe the original `GOMP_parallel_start` / `GOMP_parallel_end` pair ([libgomp docs](https://gcc.gnu.org/onlinedocs/gcc-16.2.0/libgomp/Implementing-PARALLEL-construct.html)); GCC 13 emits a single `GOMP_parallel` that does both, as the dump below shows.

### Worked Example - One Parallel Loop in GCC

*GCC 13.3, `gcc -O2 -fopenmp -fdump-tree-omplower -fdump-tree-ompexp`, the `scale` function from The Problem.*

After `omplower`, GCC has decided the sharing and built the struct. Because the region never writes `a`, `s` or `n` and never takes their addresses, it treats all three as `firstprivate` and copies them by value:

```c
.omp_data_o.2.n = n;
.omp_data_o.2.s = s;
.omp_data_o.2.a = a;
#pragma omp parallel firstprivate(n) firstprivate(s) firstprivate(a) [child fn: scale._omp_fn.0 (.omp_data_o.2)]
  {
    .omp_data_i = (struct .omp_data_s.0 & restrict) &.omp_data_o.2;
    n = .omp_data_i->n;  s = .omp_data_i->s;  a = .omp_data_i->a;
    #pragma omp for nowait
    for (i = 0; i < n.1; i = i + 1)
      ...
```

After `ompexp`, the parent is three stores and one call:

```c
void scale (double * a, double s, int n) {
  .omp_data_o.2.n = n;
  .omp_data_o.2.s = s;
  .omp_data_o.2.a = a;
  __builtin_GOMP_parallel (scale._omp_fn.0, &.omp_data_o.2, 0, 0);
  .omp_data_o.2 = {CLOBBER};
  return;
}
```

The two zeros are `num_threads` (0 means "let the runtime decide") and flags. The child function computes its static chunk inline, which is the formula from [[#Worksharing Is Arithmetic Plus Runtime Calls|Foundations]] written as GIMPLE:

```c
void scale._omp_fn.0 (struct .omp_data_s.0 & restrict .omp_data_i) {
  n = .omp_data_i->n;  s = .omp_data_i->s;  a = .omp_data_i->a;
  D.2906 = __builtin_omp_get_num_threads ();   // T
  D.2907 = __builtin_omp_get_thread_num ();    // t
  q.3  = n.1 / D.2906;                         // q = n / T
  tt.4 = n.1 % D.2906;                         // r = n mod T
  if (D.2907 < tt.4) { tt.4 = 0; q.3 = q.3 + 1; }   // first r threads get one more
  D.2911 = q.3 * D.2907 + tt.4;                // start
  D.2912 = D.2911 + q.3;                       // end
  for (i = D.2911; i < D.2912; i++)
    a[i] = a[i] * s;
}
```

(The branch is reshaped from the dump's basic blocks for reading; every operation is from the dump.) The `.omp_data_i` parameter is declared `restrict`, so later passes know the struct doesn't alias the array.

### Clang - Captured Statements and __kmpc_fork_call

Clang's front end represents the region as a `CapturedStmt` (a body plus the list of variables it captures) and emits the outlined function directly while generating IR: `CGOpenMPRegionInfo` builds on Clang's captured-statement codegen, and the helper is named with the `omp_outlined` suffix ([CGOpenMPRuntime.cpp](https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CGOpenMPRuntime.cpp); GPU specifics in [CGOpenMPRuntimeGPU.cpp](https://github.com/llvm/llvm-project/blob/main/clang/lib/CodeGen/CGOpenMPRuntimeGPU.cpp)). In the IR below, the outlined function's first two parameters are the thread-ID pointers the runtime passes, and each captured variable follows as a pointer. Clang can instead route some constructs through the OpenMPIRBuilder (`-fopenmp-enable-irbuilder`), covered below.

### Worked Example - The Same Loop in Clang

*Clang 18.1, `clang -O2 -fopenmp -S -emit-llvm`, same source.*

```llvm
define dso_local void @scale(ptr noundef %0, double noundef %1, i32 noundef %2) {
  %4 = alloca ptr, align 8
  %5 = alloca double, align 8
  %6 = alloca i32, align 4
  store ptr %0, ptr %4
  store double %1, ptr %5
  store i32 %2, ptr %6
  call void (ptr, i32, ptr, ...) @__kmpc_fork_call(ptr nonnull @2, i32 3,
        ptr nonnull @scale.omp_outlined, ptr nonnull %6, ptr nonnull %4, ptr nonnull %5)
  ret void
}

define internal void @scale.omp_outlined(ptr noalias %0, ptr noalias %1,
        ptr nonnull readonly align 4 dereferenceable(4) %2,   ; &n
        ptr nonnull readonly align 8 dereferenceable(8) %3,   ; &a
        ptr nonnull readonly align 8 dereferenceable(8) %4) { ; &s
  ...
  call void @__kmpc_for_static_init_4(ptr @1, i32 %14, i32 34, ptr %9, ptr %6, ptr %7, ptr %8, i32 1, i32 1)
  ...
```

(Metadata and some attributes trimmed.) Three differences from GCC are visible:

- **Captures go by address.** `n`, `a` and `s` are spilled to stack slots and their addresses passed. Even at `-O2`, Clang 18 didn't turn them into values.
- **The static split is a runtime call.** `__kmpc_for_static_init_4` with schedule kind 34 (static, no chunk) fills in the thread's lower and upper bounds through pointers; `__kmpc_for_static_fini` closes it.
- **The vectorizer pays for the address.** The loop was vectorized to `<2 x double>` with an unroll of 2, but only after a run-time check that `a[lo..hi]` doesn't overlap the 8 bytes of `s`:

```llvm
  %36 = getelementptr inbounds i8, ptr %4, i64 8     ; &s + 8
  %37 = icmp ult ptr %29, %36                        ; a_lo < &s + 8 ?
  %38 = icmp ugt ptr %35, %4                         ; a_hi > &s ?
  %39 = and i1 %37, %38
  br i1 %39, label %scalar_loop, label %vector_loop
```

Because `s` arrives as a pointer, the outlined function can't prove that storing to `a[i]` never changes `s`. GCC's by-value copy avoided the question. This is the classic cost of outlining that the rest of this note keeps running into (see [[Vectorization]] and [[Pointer and Alias Analysis]]).

### Reductions and Dynamic Schedules

*GCC 13.3 and Clang 18.1, `-O2 -fopenmp`, a dot product with `reduction(+:sum) schedule(dynamic, 64)`.*

```c
double dot(const double *x, const double *y, int n) {
  double sum = 0.0;
  #pragma omp parallel for reduction(+:sum) schedule(dynamic, 64)
  for (int i = 0; i < n; i++)
    sum += x[i] * y[i];
  return sum;
}
```

| Step | GCC (libgomp) | Clang (libomp) |
|---|---|---|
| Grab chunks | `GOMP_loop_nonmonotonic_dynamic_start`, then `..._next` until it returns false | `__kmpc_dispatch_init_4`, then `__kmpc_dispatch_next_4` |
| Private copy | local `sum = 0.0` in `dot._omp_fn.0` | local copy in `dot.omp_outlined` |
| Combine | inline compare-and-swap loop on the shared `sum` (`__atomic_load_8`, then `.ATOMIC_COMPARE_EXCHANGE` on the bits of the double) | `switch` on the result of `__kmpc_reduce_nowait`: case 1 does a plain `fadd` then `__kmpc_end_reduce_nowait`; case 2 does `atomicrmw fadd` |

GCC's choice is fixed at compile time: one CAS loop per thread. Clang emits both a guarded plain add and an atomic add, plus a separate combiner function it passes to the runtime (`dot.omp_outlined.omp.reduction.reduction_func`), and lets the runtime's return value pick the path at run time. Note that `schedule(dynamic)` became `nonmonotonic` in GCC: OpenMP 5.0 changed the default for `dynamic` and `guided` without a modifier, "it is now nonmonotonic, while in 4.5 the default was monotonic" ([Jelinek, gcc-patches, May 2017](https://gcc.gnu.org/pipermail/gcc-patches/2017-May/473723.html)), so chunks may be handed out in any order.

### OpenMPIRBuilder - One Lowering for Clang, Flang and MLIR

Two front ends lowering the same constructs twice is a recipe for drift, and Flang needed OpenMP too. The **OpenMPIRBuilder** (`llvm/lib/Frontend/OpenMP`) is a front-end-independent library that emits OpenMP constructs straight into LLVM IR. Its `createParallel` takes callbacks rather than AST nodes:

```cpp
/// \param BodyGenCB Callback that will generate the region code.
/// \param PrivCB Callback to copy a given variable (think copy constructor).
/// \param FiniCB Callback to finalize variable copies.
InsertPointOrErrorTy createParallel(const LocationDescription &Loc, InsertPointTy AllocaIP,
    ArrayRef<BasicBlock *> DeallocBlocks, BodyGenCallbackTy BodyGenCB,
    PrivatizeCallbackTy PrivCB, FinalizeCallbackTy FiniCB, Value *IfCondition,
    Value *NumThreads, omp::ProcBindKind ProcBind, bool IsCancellable);
```

([OMPIRBuilder.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Frontend/OpenMP/OMPIRBuilder.h))

The key design choice is that **outlining is deferred**. The builder first emits the region *inline* in the parent function, between an entry and an exit block, and records an `OutlineInfo` (entry block, exit block, inputs, outputs). At `finalize()` it collects the blocks between entry and exit and hands them to LLVM's ordinary `CodeExtractor`, with the suffix `.omp_par`:

```cpp
std::unique_ptr<CodeExtractor> Extractor =
    OI->createCodeExtractor(Blocks, ArgsInZeroAddressSpace, ".omp_par");
```

([OMPIRBuilder.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Frontend/OpenMP/OMPIRBuilder.cpp)) So the same utility that does [[Partial Inlining and Function Outlining|partial inlining and hot/cold splitting]] produces OpenMP parallel bodies. Worksharing loops go through a `CanonicalLoopInfo` that describes the loop by its trip count, which loop transformations (`tile`, `unroll`, and OpenMP 6.0's `interchange`, `reverse` and `fuse`) can rewrite before the loop is split among threads (see [[Loop Optimizations]]).

**Who uses it.** Flang lowers OpenMP to the MLIR `omp` dialect and translates that to LLVM IR "using the OpenMP IRBuilder" ([Flang design RFC](https://discourse.llvm.org/t/rfc-summary-of-f18-openmp-design/53776); see [[MLIR]]). ClangIR's OpenMP support lowers the same dialect, and a February 2026 review on that work noted that Clang and Flang "take different codegen paths" and suggested both use the same builder functions so their output matches ([cfe-commits, PR #178515](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20260202/803466.html)). Classic Clang still defaults to its own codegen: in the test above, `-fopenmp-enable-irbuilder` produced the same `__kmpc_fork_call` shape for `scale` at `-O1`.

### Seeing Through the Runtime - Callback Metadata

After outlining, the outlined function has no direct callers. Its only use is as an argument to `__kmpc_fork_call`, which is an external function the optimizer knows nothing about. Constant propagation, argument promotion and attribute inference all stop at that call, so a constant like `num_iterations = 1000` passed into the region is lost.

LLVM's fix is a declaration-level annotation. Clang declares the runtime entry with `!callback` metadata saying "argument 2 is a function that will be called with arguments 3 and onward":

```llvm
declare !callback !19 void @__kmpc_fork_call(ptr, i32, ptr, ...)
```

Passes that understand *abstract call sites* then treat the fork as a call to the outlined function. The original 2019 test checked that, for `#pragma omp parallel for firstprivate(q)`, "the constant value of q is propagated into the outlined function" ([r351628](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20190114/619443.html)). GCC took longer: interprocedural constant propagation into OpenMP bodies through their callback edges arrived in 2025 (see [[Function Specialization]]). The same idea is what lets [[Call Graph Construction]] give runtime callbacks a real edge.

### Target Regions - Host Side

*Clang 18.1, `clang -O2 -fopenmp --offload-arch=sm_80 -nogpulib --offload-host-only`, compile only (no device runtime is installed on this machine, so nothing was linked or run).*

```c
void saxpy(float *x, float *y, float a, int n) {
  #pragma omp target teams distribute parallel for map(to: x[0:n]) map(tofrom: y[0:n])
  for (int i = 0; i < n; i++)
    y[i] = a * x[i] + y[i];
}
```

The host side fills a `__tgt_kernel_arguments` struct (pointers, sizes and map types for each mapped variable) and calls the offload runtime. If the call fails, the same region runs on the host as an ordinary `teams` construct:

```llvm
  %30 = call i32 @__tgt_target_kernel(ptr @3, i64 -1, i32 0, i32 0,
          ptr @.__omp_offloading_fe00_80145_saxpy_l2.region_id, ptr %8)
  %31 = icmp eq i32 %30, 0
  br i1 %31, label %done, label %fallback
fallback:
  call void (ptr, i32, ptr, ...) @__kmpc_fork_teams(ptr @3, i32 4,
          ptr @__omp_offloading_fe00_80145_saxpy_l2.omp_outlined, ...)
```

The kernel's name encodes a device ID, a file ID, the function and the source line (`saxpy`, line 2), so host and device compiles agree on it without exchanging anything but the source. The host object also gets one `__tgt_offload_entry` per region in the `omp_offloading_entries` section. Clang's design doc describes the rest of the pipeline ([Offloading Design](https://clang.llvm.org/docs/OffloadingDesign.html)):

```mermaid
flowchart TB
    S["source.c"] --> H["host compile<br/>offload entries,<br/>__tgt_target_kernel calls"]
    S --> D["device compile per arch<br/>-fopenmp-is-target-device"]
    D --> E["embed device image<br/>.llvm.offloading section"]
    H --> E
    E --> W["clang-linker-wrapper<br/>extract, device-link (LTO),<br/>wrap images"]
    W --> X["executable<br/>ctor calls __tgt_register_lib"]
```

The device image travels inside the ordinary host object (section `.llvm.offloading`, magic bytes `0x10FF10AD`), so build systems and archives handle offload objects like any other. At link time `clang-linker-wrapper` pulls the device code back out, links it (with LTO for AMDGPU, SPIR-V or `-foffload-lto`) and generates a constructor that calls `__tgt_register_lib()` at startup.

### Target Regions - Device Side and the Two Kernel Modes

*Clang 18.1, `--offload-device-only`, same flags. Device IR only.*

The device compile emits one kernel per region plus a constant **kernel environment** that tells the device runtime how the kernel behaves. Its first three bytes are `UseGenericStateMachine`, `MayUseNestedParallelism` and `ExecMode` ([Environment.h](https://github.com/llvm/llvm-project/blob/main/offload/include/Shared/Environment.h)). The SAXPY kernel is SPMD from the start:

```llvm
@__omp_offloading_fe00_80145_saxpy_l2_kernel_environment = weak_odr protected constant
  %struct.KernelEnvironmentTy { %struct.ConfigurationEnvironmentTy { i8 0, i8 0, i8 2, ... } ... }
;                                                    no generic SM ^   ^     ^ ExecMode 2 = SPMD
```

A region with sequential code before a nested `parallel` is a different shape:

```c
void generic(float *y, int n) {
  #pragma omp target teams map(tofrom: y[0:n])
  {
    float t = n * 2.0f;          /* sequential part: one thread per team */
    #pragma omp parallel for
    for (int i = 0; i < n; i++)
      y[i] += t;
  }
}
```

At `-O0` Clang emits it as a generic-mode kernel that uses the runtime's generic state machine, and the variables shared with the nested `parallel` (`t`, plus the captured `n` and `y`) are globalized through `__kmpc_alloc_shared` / `__kmpc_free_shared`:

```llvm
generic_l7_kernel_environment = ... { i8 1, i8 1, i8 1, ... }
;                      generic SM ^  nested ^   ^ ExecMode 1 = GENERIC
```

Every kernel starts with `__kmpc_target_init(env, ...)`. In generic mode it returns `-1` on the main thread, which runs the user code; every other thread goes into the state machine, which loops roughly like this (sketch, after the comment in [OpenMPOpt.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/OpenMPOpt.cpp)):

```c
/* sketch of a worker thread in a generic-mode kernel */
for (;;) {
  __kmpc_barrier_simple_generic(...);        /* wait for the main thread */
  void *work_fn;
  bool active = __kmpc_kernel_parallel(&work_fn);
  if (!work_fn) return;                      /* kernel is over */
  if (active) ((void (*)(...))work_fn)(...); /* indirect call */
  __kmpc_kernel_end_parallel();
  __kmpc_barrier_simple_generic(...);
}
```

The main thread posts a parallel region by calling `__kmpc_parallel_51(..., fn, wrapper, args, nargs)`. That's correct but slow: an **indirect call** per region (bad on GPUs, which also blocks inlining), barriers through the runtime, and globalized variables in slow memory.

### OpenMPOpt - SPMDization, State Machines and Globalization

**OpenMPOpt** is an interprocedural pass, on by default at `-O2` and up with `-fopenmp` since LLVM 11, that "will attempt to optimize the module with OpenMP-specific domain-knowledge" ([OpenMPOpt docs](https://openmp.llvm.org/optimizations/OpenMPOpt.html)). Its file header lists its jobs ([OpenMPOpt.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/OpenMPOpt.cpp)):

| Optimization | What it does | Remark |
|---|---|---|
| Runtime call deduplication | Calls like `omp_get_thread_num` are constant within a region; keep one | OMP170 |
| Globalized memory to stack | Variable proven never shared across threads goes back to a thread-private `alloca` (the Attributor's heap-to-stack, see [[Escape Analysis]]) | OMP110 |
| Globalized memory to shared memory | Variable shared by one thread to the team gets a fixed slot in GPU shared memory | OMP111 |
| Parallel region merging | Adjacent `parallel` regions merged to save a fork | OMP150 |
| SPMDization | Generic-mode kernel rewritten to SPMD mode | OMP120 (or OMP121 when blocked) |
| Custom state machine | Generic-mode kernel's worker loop specialized to the known parallel regions | OMP131, OMP132 |

The analysis behind the GPU rows lives in one Attributor abstract attribute, `AAKernelInfo`, which walks every function reachable from a kernel.

**SPMDization.** If every instruction in the sequential parts is safe to execute on all threads, or can be guarded, the pass flips the kernel's `ExecMode` and wraps the unsafe instructions in a guarded region. The guard shape is written out in OpenMPOpt.cpp:

```c
/* guarded region inserted by SPMDization (from the comment in OpenMPOpt.cpp) */
if (__kmpc_get_hardware_thread_id_in_block() == 0) {
  /* execute guarded instructions */
  /* store escaping values to shared memory */
}
__kmpc_barrier_simple_spmd();
/* load escaping values from shared memory */
__kmpc_barrier_simple_spmd();   /* omitted if nothing escapes */
```

What blocks it: per the 2021 commit, the analysis gave up on stores except to `alloca`s, on tasks, on unknown calls, and on worksharing loops with non-static schedules. An unknown function can be declared safe with the `ompx_spmd_amenable` assumption, which the OMP121 remark suggests by name ([d39179d](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210705/935697.html); [remarks](https://openmp.llvm.org/remarks/OptimizationRemarks.html)).

**Custom state machine.** If the kernel must stay generic, the pass replaces the runtime's indirect call with an if-cascade over the parallel regions it found: `if (work_fn == ParFn0) ParFn0(...); else if (work_fn == ParFn1) ...`, with an indirect-call fallback only when unknown regions might exist (OMP132 says so). Direct calls can then be inlined into the worker loop. Since 2022 this rewrite only happens once the device runtime's `__kmpc_target_init` is defined in the module, which in practice means at link time ([41a278f](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20221024/1089958.html)).

### Worked Example - A Generic Kernel Turned SPMD

*Clang 18.1, `-O2 -fopenmp --offload-arch=sm_80 -nogpulib --offload-device-only -Rpass=openmp-opt -Rpass-missed=openmp-opt -Rpass-analysis=openmp-opt`, the `generic` function above.*

The compiler's own report:

```text
tgt.c:7:3: remark: Transformed generic-mode kernel to SPMD-mode. [OMP120]
tgt.c:9:11: remark: Replaced globalized variable with 4 bytes of shared memory. [OMP111]
tgt.c:6:21: remark: Replaced globalized variable with 8 bytes of shared memory. [OMP111]
tgt.c:6:28: remark: Replaced globalized variable with 4 bytes of shared memory. [OMP111]
tgt.c:10:1: remark: Parallel region is used in unexpected ways. Will not attempt to rewrite the state machine. [OMP101]
```

The kernel environment changed from `{ i8 1, i8 1, i8 1 }` at `-O0` to `{ i8 0, i8 0, i8 3 }`: no generic state machine, no nested parallelism, `ExecMode` 3 (`GENERIC_SPMD`, a kernel that was generic and now runs as SPMD). The globalized `t`, `n` and `y` became addrspace(3) shared-memory globals (`@_shared`, `@_shared1`, `@_shared2`), and the sequential `t = n * 2.0f` is guarded exactly as the template says:

```llvm
  %10 = tail call i32 @__kmpc_get_hardware_thread_id_in_block()
  %11 = icmp eq i32 %10, 0
  br i1 %11, label %main_only, label %join
main_only:
  store i32 %13, ptr addrspacecast (ptr addrspace(3) @_shared2 to ptr)   ; n
  store ptr %2,  ptr addrspacecast (ptr addrspace(3) @_shared1 to ptr)   ; y
  br label %join
join:
  tail call void @__kmpc_barrier_simple_spmd(ptr @1, i32 %10)
  ...                                                                    ; second guarded block computes t
  call void @__kmpc_parallel_51(ptr @1, i32 %9, i32 1, i32 -1, i32 -1, ptr @..._omp_outlined_omp_outlined, ...)
```

In SPMD mode `__kmpc_parallel_51` doesn't wake anyone; every thread is already running and simply calls the region. Two controls show what the pass bought:

- **With `-mllvm -openmp-opt-disable-spmdization`**, OpenMPOpt explains why it would otherwise have needed guards ("Value has potential side effects preventing SPMD-mode execution", OMP121) and leaves `ExecMode` 1. Globalization is still removed.
- **With an unknown function in the sequential part** (`setup(y, n)`, declared `declare target` but not defined), SPMDization fails with OMP121 and the hint "Add `__attribute__((assume("ompx_spmd_amenable")))` to the called function to override."

In both generic cases the custom state machine was not built, with remark OMP101. In a device-only compile the device runtime isn't in the module, and since 2022 the rewrite waits for it to be defined; this machine has no device runtime to link, so whether link-time LTO would build it here is unconfirmed.

### GCC Offloading

GCC takes an LTO-based route. Offload compilers are separate GCC builds configured "--enable-as-accelerator-for" the host, and each target provides a `mkoffload` tool that runs the offload compiler in LTO mode over the target regions streamed into the host objects, then wraps the result into an object linked into the host executable, with a constructor calling `GOMP_offload_register` ([Schmidt, gcc list, July 2014](https://gcc.gnu.org/legacy-ml/gcc/2014-07/msg00226.html)). `-foffload=` picks targets; `-foffload=disable` "generates code only for the host fallback" ([GCC options](https://gcc.gnu.org/onlinedocs/gcc/OpenMP-and-OpenACC-Options.html)).

On NVIDIA GPUs GCC maps OpenMP's levels differently from Clang: "OpenMP's simd and OpenACC's vector map to threads", "OpenMP's threads ("parallel") ... map to warps", and teams use a pool sized to the number of teams, launched with `blocks={#threads,warp_size,1}`; GCC emits generic PTX that the CUDA driver compiles just in time ([libgomp nvptx](https://gcc.gnu.org/onlinedocs/gcc-16.1.0/libgomp/nvptx.html)). So in GCC's offload code a `simd` loop runs across the lanes of a warp and `parallel` threads are whole warps, while Clang's kernels above map OpenMP threads to GPU threads.

---

## ***Where It Is Now***

---

*As of December 2026: the spec has moved to 6.1, both compilers are deep into 5.x and early 6.0 features, LLVM's offload stack has a new default driver and its own subproject, and the main open project is putting Clang on the same OpenMPIRBuilder lowering as Flang.*

- **The spec.** OpenMP 6.1 was released November 12, 2026, with grid-style multidimensional teams, a `dyn_groupprivate` clause for small fast device memory, `flatten` and `fuse ... depth` loop directives, `attach` on `map`, hierarchical `OMP_PLACES`, a `scaled` `simdlen` modifier for scalable SIMD, and `omp_get_device_distances` ([HPCwire](https://www.hpcwire.com/off-the-wire/openmp-arb-releases-openmp-6-1-api-specification/)). Several of these (`fuse`, `flatten`, grids) are new lowering work for the OpenMPIRBuilder's canonical-loop machinery.
- **Clang / LLVM 23.1 (August 2026).** The new offloading driver "is now default for all offloading compilations", which changes the ABI for relocatable device code; the old one survives behind `--no-offload-new-driver` for one more release. New clauses include `transparent` on `task`/`taskloop` and a `fallback` modifier on `use_device_ptr` ([Clang 23 notes](https://releases.llvm.org/23.1.0/tools/clang/docs/ReleaseNotes.html)). Clang's status page says it "fully supports OpenMP 4.5, almost all of 5.0 and most of 5.1/2", with 6.0's loop `interchange`, `reverse`, `stripe` and `fuse` done ([OpenMP Support](https://clang.llvm.org/docs/OpenMPSupport.html)). Flang 23 renamed its `-Wopen-mp` warnings to `-Wopenmp` and made `-Werror` cover OpenMP version-support warnings ([Flang 23 notes](https://releases.llvm.org/23.1.0/tools/flang/docs/ReleaseNotes.html)).
- **LLVM main.** A new execution mode, `OMP_TGT_EXEC_MODE_SPMD_NO_LOOP`, sits beside generic and SPMD in `OMPDeviceConstants.h` ([source](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Frontend/OpenMP/OMPDeviceConstants.h)), and the OpenMPIRBuilder is gaining features for ClangIR ([PR #178515 review](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20260202/803466.html)).
- **GCC 16.1 (April 30, 2026).** OpenMP 6.0 `omp_target_memset` and the `no_openmp_constructs` assumption; limited `declare mapper`; `uses_allocators` with predefined allocators; pinned and managed memory allocators using CUDA where available; deprecation warnings on by default for 5.x features 6.0 removed. On AMD GPUs, offload "launch overhead ... was greatly reduced" and MI300 (`gfx942`) support is experimental ([GCC 16 changes](https://gcc.gnu.org/gcc-16/changes.html)).
- **Measured on this machine** (GCC 13.3, Clang 18.1) for the examples above; neither is the late-2026 release, so treat the exact runtime calls and remark wording as 2024-era. The structure (outline, fork call, static init, SPMDization) is unchanged in the current sources read for this note.

---

## ***Trade-offs & Open Problems***

---

*Outlining makes parallelism easy to implement and hard to optimize. Most open work is about getting back what the function boundary hid, and about OpenMP's fork-join model on hardware that doesn't fork.*

- **Outlining hides facts.** Captures by address cost alias information (the vectorizer's overlap check above); constants passed in are lost unless callback-aware passes run; the outlined function can't be inlined back into its caller. GCC's struct-of-values and `restrict` pointer avoid some of it, Clang's per-variable pointers avoid none until IPO runs. Doing optimization *before* outlining (the OpenMPIRBuilder emits the region inline first) is one answer; parallel IRs that keep the region inside its parent, as MLIR's `omp` dialect does, are another.
- **Generic mode is a tax for one sequential statement.** A kernel pays a state machine, extra barriers and globalized memory because one line runs before the `parallel`. SPMDization removes most of it, but only when every side effect can be proven safe or guarded; one unknown call blocks it, and the fix (`ompx_spmd_amenable`) is an unchecked promise from the programmer.
- **Interprocedural analysis wants the whole program.** OpenMPOpt's docs advise keeping offload code in one translation unit and avoiding external visibility. Custom state machines wait for LTO. Separate compilation of device code works against all of this.
- **Two compilers, two models.** GCC and Clang map `simd`, `parallel` and `teams` onto GPU hardware differently, so the same pragmas can perform very differently, and a performance-portable OpenMP program is still partly a myth (see [[ROCm and HIP]] and [[AMD MI300A and APU Programming]] for how labs use it in practice).
- **Runtime decisions vs compile-time decisions.** Clang's reduction leaves the combine strategy to the runtime; GCC fixes a CAS loop at compile time. Which is faster depends on team size and contention, which neither compiler knows when it emits the code.
- **Open: one lowering.** Clang, Flang and ClangIR still produce different IR for the same construct; moving Clang's mature codegen onto the OpenMPIRBuilder without regressions is ongoing work.

---

## ***Resources***

---

*Start with the GCC Summit paper for the classic design, then LLVM's OpenMPOpt source and remarks for the GPU story. The Clang offloading design doc explains the build pipeline.*

- Diego Novillo, ["OpenMP and automatic parallelization in GCC"](https://www.airs.com/dnovillo/Papers/gcc2006.pdf), GCC Summit 2006. The original GOMP design: omp-low, omp-expand, `.omp_data_s`, libgomp.
- GCC, [libgomp: Implementing PARALLEL construct](https://gcc.gnu.org/onlinedocs/gcc-16.2.0/libgomp/Implementing-PARALLEL-construct.html) and [nvptx implementation notes](https://gcc.gnu.org/onlinedocs/gcc-16.1.0/libgomp/nvptx.html).
- GCC source, [omp-expand.cc](https://gnu.googlesource.com/gcc/+/refs/heads/trunk/gcc/omp-expand.cc); [OpenMP and OpenACC options](https://gcc.gnu.org/onlinedocs/gcc/OpenMP-and-OpenACC-Options.html); Bernd Schmidt on [offloading and mkoffload](https://gcc.gnu.org/legacy-ml/gcc/2014-07/msg00226.html) (2014).
- LLVM source: [OMPIRBuilder.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Frontend/OpenMP/OMPIRBuilder.h), [OMPIRBuilder.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Frontend/OpenMP/OMPIRBuilder.cpp), [OpenMPOpt.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/OpenMPOpt.cpp), [OMPDeviceConstants.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Frontend/OpenMP/OMPDeviceConstants.h), [Environment.h](https://github.com/llvm/llvm-project/blob/main/offload/include/Shared/Environment.h).
- LLVM docs: [OpenMP-aware optimizations](https://openmp.llvm.org/optimizations/OpenMPOpt.html), [optimization remarks](https://openmp.llvm.org/remarks/OptimizationRemarks.html) (and [OMP101](https://openmp.llvm.org/remarks/OMP101.html)), [Offloading Design & Internals](https://clang.llvm.org/docs/OffloadingDesign.html), [Clang OpenMP Support](https://clang.llvm.org/docs/OpenMPSupport.html).
- Johannes Doerfert's commits: [abstract call sites for callbacks](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20190114/619443.html) (2019), [SPMD detection](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210705/935697.html) and [custom state machines](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210705/935728.html) (2021), [state machines deferred to LTO](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20221024/1089958.html) (2022).
- J. Doerfert, J. M. Monsalve Diaz, H. Finkel, ["The TRegion Interface and Compiler Optimizations for OpenMP Target Regions"](https://researchr.org/publication/DoerfertDF19), IWOMP 2019.
- Kiran Chandramohan, [RFC: Summary of F18 OpenMP design](https://discourse.llvm.org/t/rfc-summary-of-f18-openmp-design/53776) (2019); Doerfert, [RFC: Introducing llvm-project/offload](https://discourse.llvm.org/t/rfc-introducing-llvm-project-offload/74302) (2023); [libomptarget move to /offload](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240415/1343925.html) (2024).
- Release notes: [Clang 23](https://releases.llvm.org/23.1.0/tools/clang/docs/ReleaseNotes.html), [Flang 23](https://releases.llvm.org/23.1.0/tools/flang/docs/ReleaseNotes.html), [GCC 16](https://gcc.gnu.org/gcc-16/changes.html); spec announcements for [OpenMP 6.0](https://www.businesswire.com/news/home/20241114597184/en/OpenMP-ARB-Releases-OpenMP-6.0-for-Easier-Programming) and [OpenMP 6.1](https://www.hpcwire.com/off-the-wire/openmp-arb-releases-openmp-6-1-api-specification/); [Cornell Virtual Workshop history](https://cvw.cac.cornell.edu/openmp/intro/history-evolution).
- Clang's 3.1 milestone: [OpenMP 3.1 Implementation Complete](https://discourse.llvm.org/t/openmp-3-1-implementation-complete/36525) (2015).

---

## ***Related Notes***

---

*The outlining primitive, the optimizations that recover what it hides, and the GPU and runtime notes that the offload half leans on.*

- [[Partial Inlining and Function Outlining]] — The same `CodeExtractor` cuts out OpenMP parallel bodies.
- [[Inlining]] — What outlining undoes, and why outlined bodies can't be inlined back.
- [[Function Specialization]] — GCC's constant propagation into OpenMP bodies through callback edges.
- [[Call Graph Construction]] — Callback edges for runtime entry points like `__kmpc_fork_call`.
- [[Escape Analysis]] — Heap-to-stack, which OpenMPOpt uses to undo GPU globalization.
- [[Pointer and Alias Analysis]] — Why captures passed by address cost optimizations.
- [[Vectorization]] — OpenMP `simd`, and the overlap check outlining forced in the example.
- [[Loop Optimizations]] — The loop transformations OpenMP 6.0 and 6.1 expose as directives.
- [[Linking and LTO]] — Device linking, and why custom state machines wait for LTO.
- [[MLIR]] — Flang's `omp` dialect, translated through the OpenMPIRBuilder.
- [[LLVM]] — Where OpenMPIRBuilder, OpenMPOpt and the offload runtime live.
- [[GPU Kernel Compilers]] — Other ways of compiling for GPUs.
- [[Concurrency Memory Models]] — What `flush`, atomics and barriers mean underneath.
- [[CUDA Programming Model]] — The all-threads-at-once model generic mode has to emulate fork-join on.
- [[ROCm and HIP]] — AMD's stack, where OpenMP offload is a first-class language.
- [[AMD MI300A and APU Programming]] — OpenMP zero-copy mapping on a unified-memory APU.
- [[Kernel Launch Internals and Launch Overhead]] — The launch cost GCC 16 cut for AMD target regions.
