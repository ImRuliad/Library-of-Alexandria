---
tags:
  - gpu-programming
  - libraries
  - kokkos
  - kokkos-kernels
  - hierarchical-parallelism
  - batched
  - batched-solvers
  - scratch-memory
  - occupancy
  - performance-portability
  - hip
  - cuda
aliases:
  - Kokkos TeamPolicy for Batched Solvers
  - KokkosBatched Serial Team TeamVector
  - Kokkos Team Size and Vector Length Tuning
status: complete
sources:
  - https://kokkos.org/kokkos-core-wiki/API/core/policies/TeamPolicy.html
  - https://kokkos.org/kokkos-core-wiki/_sources/ProgrammingGuide/HierarchicalParallelism.md.txt
  - https://kokkos.org/kokkos-core-wiki/API/core/policies/ThreadVectorRange.html
  - https://kokkos.org/kokkos-tutorials/main/KokkosTutorial_04_HierarchicalParallelism.pdf
  - https://raw.githubusercontent.com/kokkos/kokkos/develop/CHANGELOG.md
  - https://kokkos.org/about/releases/
  - https://www.osti.gov/servlets/purl/2224192
  - https://www.sandia.gov/research/publications/details/the-kokkos-openmptarget-backend-implementation-and-lessons-learned-2023-09-01/
  - https://kokkos.org/kokkos-kernels/docs/API/batched/dense-index.html
  - https://kokkos-kernels.readthedocs.io/en/stable/developer/apidocs/batched_dense.html
  - https://kokkos-kernels.readthedocs.io/en/stable/developer/apidocs/batched_sparse.html
  - https://www.osti.gov/servlets/purl/2003140
  - https://www.sandia.gov/research/publications/details/designing-vector-friendly-compact-blas-and-lapack-kernels-2017-11-12/
  - https://cs.utexas.edu/~flame/BLISRetreat2017/slides/Kyungjoo_BLIS_Retreat_2017.pdf
  - https://www.sandia.gov/research/publications/details/performance-portable-batched-sparse-linear-solvers-2023-05-01/
  - https://www.osti.gov/servlets/purl/2001799
  - https://www.sandia.gov/research/publications/details/milestone-49-report-batched-sparse-la-phase-5-implementation-2024-08-17/
  - https://gmd.copernicus.org/articles/19/1281/2026/gmd-19-1281-2026.pdf
  - https://github.com/sandialabs/tines
  - https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html
  - https://rocm.docs.amd.com/en/latest/reference/gpu-specs.html
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Levels - League, Team, Vector|Three Levels - League, Team, Vector]]
    - [[#How the Levels Land on CUDA and HIP|How the Levels Land on CUDA and HIP]]
    - [[#Scratch Levels 0 and 1|Scratch Levels 0 and 1]]
    - [[#Rules That Bite|Rules That Bite]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#One Team per System - The Basic Kernel|One Team per System - The Basic Kernel]]
    - [[#KokkosBatched - Serial, Team and TeamVector|KokkosBatched - Serial, Team and TeamVector]]
    - [[#Batched Sparse Krylov - Several Systems per Team|Batched Sparse Krylov - Several Systems per Team]]
    - [[#Sizing a Team - The Occupancy Arithmetic|Sizing a Team - The Occupancy Arithmetic]]
    - [[#Tuning in Practice - TChem-atm on H100 and MI250X|Tuning in Practice - TChem-atm on H100 and MI250X]]
    - [[#Choosing Team Size and Vector Length|Choosing Team Size and Vector Length]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Kokkos lets one source file express "one small solve per team of threads, with its inner loops split over vector lanes", and maps that onto a CUDA block, a HIP workgroup or a CPU core. For batched solvers the whole game is choosing the team size, the vector length and the scratch level so the per-system matrix fits close to the cores and the GPU still has enough work in flight.*

- **The mapping.** A `TeamPolicy` launches a *league* of *teams*. On CUDA and HIP "each team is mapped to a block", team threads go to `threadIdx.y` and vector lanes to `threadIdx.x`, and vector length is limited by the warp (32) or wavefront (64) size ([Gayatri et al., IWOMP 2023](https://www.osti.gov/servlets/purl/2224192)). So a team of 16 threads with vector length 32 is a 32 × 16 = 512-thread block.
- **Three nested loops.** `TeamThreadRange` splits work over a team's threads, `ThreadVectorRange` over one thread's vector lanes (a slice of a warp on GPUs), and `TeamVectorRange` over both at once ([Kokkos tutorial](https://kokkos.org/kokkos-tutorials/main/KokkosTutorial_04_HierarchicalParallelism.pdf)).
- **Scratch.** Each team can request level-0 scratch ("closest cache", shared memory or LDS on GPUs) and level-1 scratch ("closest storage, e.g. high bandwidth memory") ([TeamPolicy API](https://kokkos.org/kokkos-core-wiki/API/core/policies/TeamPolicy.html)). A batched solver puts its per-system Newton or Krylov workspace there.
- **The solver kernels.** KokkosBatched ships each dense routine in up to three flavours that are called *inside* your kernel: Serial (no nested loop), Team (`TeamThreadRange`) and TeamVector (`TeamThreadRange` plus vector lanes) ([Kokkos Kernels, ECP 2022](https://www.osti.gov/servlets/purl/2003140)). Batched sparse CG and GMRES are built from team-level SpMV, dot, axpy and GEMV pieces ([Liegeois et al., TPDS 2023](https://www.sandia.gov/research/publications/details/performance-portable-batched-sparse-linear-solvers-2023-05-01/)).
- **Tuning matters, and differs by vendor.** TChem-atm's best setting was team 16 × vector 32 on an H100 and team 64 × vector 16 on an MI250X; the H100 setting beat `Kokkos::AUTO` by up to 2×, while on the MI250X the two tied ([TChem-atm, GMD 2026](https://gmd.copernicus.org/articles/19/1281/2026/gmd-19-1281-2026.pdf)).
- **The arithmetic.** On an H100 a 512-thread team holding a 54 × 54 FP64 matrix in level 0 is limited to 2 teams per SM by registers at 64 per thread, not by its 23 KB of scratch. On an MI250X a 100 × 100 FP64 matrix (78 KiB) cannot fit in level 0 at all, because LDS is 64 KiB per CU (worked below).

## ***The Problem***
---
*Batched solvers need two levels of parallelism at once: across thousands of independent systems, and inside each small system. CUDA gives you a grid and blocks; a portable code also has to run on AMD's 64-wide wavefronts and on CPUs. Kokkos's hierarchy is one answer, but it hides the hardware numbers that decide speed.*

Typical batched workloads that land on Kokkos:

| Workload | One system | Size | Where in the vault |
|---|---|---|---|
| Stiff chemistry per cell or particle (TChem, TChem-atm, Tines) | Newton matrix of an implicit step | Tens to a few hundred species | [[Batched Stiff Chemistry Integration on GPUs]], [[Block-per-Cell Implicit Integrators on GPUs]] |
| Block line smoothers (SPARC) | Block tridiagonal line with 3 × 3 to 15 × 15 blocks | Small dense blocks | [[Batched Small-Matrix Linear Algebra]], [[Tridiagonal and Banded Solvers on GPUs]] |
| Collision operators, Pele mechanisms | Sparse matrix with a shared pattern | 54 to a few hundred rows | [[Krylov Solvers on GPUs]], [[Batched Sparse Direct Solvers on GPUs]] |

What goes wrong without care:

- **Too little parallelism per system.** A 54-row system has 54 rows of work. One CUDA block of 256 threads per system leaves most threads idle unless the vector level also takes a loop.
- **Too much memory per system.** A dense FP64 $n \times n$ matrix needs $8n^2$ bytes: 23 KB at $n = 54$, 78 KB at $n = 100$. That fits in Hopper shared memory but not in an MI250X's 64 KiB LDS ([CUDA compute capabilities](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html), [ROCm GPU specs](https://rocm.docs.amd.com/en/latest/reference/gpu-specs.html)).
- **Vendor libraries can't be called inside a kernel.** "CUBLAS (or GPU numeric libraries) cannot be nested inside of a parallel region" ([Kokkos Kernels batched dense](https://kokkos.org/kokkos-kernels/docs/API/batched/dense-index.html)). A solver that does rates, Jacobian, factorization and step control per system needs device-callable linear algebra, which is why KokkosBatched (and NVIDIA's MathDx, see [[Device-Side Math Libraries (MathDx)]]) exist.
- **One setting doesn't port.** The best H100 team shape was wrong for the MI250X in TChem-atm, and the default `AUTO` choice left up to 2× on the table on the H100 ([TChem-atm](https://gmd.copernicus.org/articles/19/1281/2026/gmd-19-1281-2026.pdf)).

## ***Foundations***
---
*Kokkos's hierarchy has three levels and two scratch tiers. Know which CUDA or HIP index each level becomes and what each scratch tier is in hardware, and the tuning knobs stop being magic.*

### Three Levels - League, Team, Vector

`TeamPolicy(league_size, team_size, vector_length = 1)` requests "`league_size` work items, each of which is assigned to a team of threads with `team_size` threads" ([TeamPolicy API](https://kokkos.org/kokkos-core-wiki/API/core/policies/TeamPolicy.html)). Inside the team lambda you nest up to two more levels; "Kokkos lets the user have up to three nested layers of parallelism" ([Programming Guide](https://kokkos.org/kokkos-core-wiki/_sources/ProgrammingGuide/HierarchicalParallelism.md.txt)).

| Level | Kokkos construct | Typical batched-solver use |
|---|---|---|
| League | `TeamPolicy` league index, `team.league_rank()` | Which system (cell, particle, line) this team owns |
| Team threads | `TeamThreadRange(team, n)` | Rows of the matrix, species, reactions |
| Vector lanes | `ThreadVectorRange(team, n)` | Columns of one row, nonzeros of one row, an inner dot product |
| Both at once | `TeamVectorRange(team, n)` | A flat loop over all $n$ or $m \cdot n$ items, using every lane |

`ThreadVectorRange` "Maps to vectorizable loop on CPUs or (sub-)warp level parallelism on GPUs", and "TeamVectorRange uses both thread and vector parallelism" ([Kokkos tutorial](https://kokkos.org/kokkos-tutorials/main/KokkosTutorial_04_HierarchicalParallelism.pdf)).

### How the Levels Land on CUDA and HIP

From the Kokkos developers' description of the GPU backends: "each team is mapped to a block", with "the thread ids in each team mapped to threadIdx.y and vector lanes mapped to threadIdx.x", and "Vector lengths are limited by the warp or wavefront size respectively" ([Gayatri et al.](https://www.osti.gov/servlets/purl/2224192)). Since 5.1 Kokkos also enforces that "vector length must be a power of two" ([changelog](https://raw.githubusercontent.com/kokkos/kokkos/develop/CHANGELOG.md)).

```mermaid
flowchart TB
    L["League: league_size teams<br/>= CUDA grid / HIP grid"] --> T["One team<br/>= one thread block / workgroup<br/>blockDim = (vector_length, team_size)"]
    T --> TT["Team thread r<br/>threadIdx.y = r<br/>TeamThreadRange"]
    TT --> V["Vector lanes 0..V-1<br/>threadIdx.x<br/>ThreadVectorRange<br/>V ≤ 32 (NVIDIA) or 64 (AMD), power of two"]
    T --> S0["Level-0 scratch<br/>shared memory / LDS"]
    T --> S1["Level-1 scratch<br/>per-team slice of HBM"]
```

What this means for warps:

| GPU | Warp/wavefront | Vector length $V$ | Team threads per warp | Example block |
|---|---|---|---|---|
| H100 | 32 | 32 | 1 | team 16 × vector 32 = 512 threads, 16 warps |
| H100 | 32 | 8 | 4 | team 64 × vector 8 = 512 threads, 16 warps |
| MI250X | 64 | 16 | 4 | team 64 × vector 16 = 1,024 threads, 16 wavefronts |
| MI250X | 64 | 64 | 1 | team 16 × vector 64 = 1,024 threads, 16 wavefronts |

Because lanes are `threadIdx.x`, the lanes of one team thread are consecutive in a warp. A vector reduction stays inside one warp (a shuffle reduction, see [[Warp Divergence and Warp-Level Primitives]]), and lanes reading consecutive columns of a row read consecutive addresses ([[Memory Coalescing]]).

### Scratch Levels 0 and 1

Scratch is per-team memory that lives as long as the team: allocations "can not be freed during the lifetime of the team" ([Programming Guide](https://kokkos.org/kokkos-core-wiki/_sources/ProgrammingGuide/HierarchicalParallelism.md.txt)).

| Level | API description | On NVIDIA / AMD | Limit (late 2026) |
|---|---|---|---|
| 0 | "closest cache" | Shared memory / LDS ([Gayatri et al.](https://www.osti.gov/servlets/purl/2224192)), see [[Shared Memory and Bank Conflicts]] | Hardware per-block limit: 227 KB on H100; LDS 64 KiB per CU on MI250X and MI300, 160 KiB on MI355X ([CUDA](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html), [ROCm](https://rocm.docs.amd.com/en/latest/reference/gpu-specs.html)). CUDA requests above 48 kB allowed since Kokkos 5.2 |
| 1 | "closest storage (e.g. high bandwidth memory)" | A per-team slice of device memory | 80 MB per team since 5.2 (was 20 MB) ([changelog](https://raw.githubusercontent.com/kokkos/kokkos/develop/CHANGELOG.md)) |

Requests are made per team, per thread, or both: `set_scratch_size(level, PerTeam(bytes), PerThread(bytes))`, and the total per team is the per-team value plus the per-thread value times team size ([Programming Guide](https://kokkos.org/kokkos-core-wiki/_sources/ProgrammingGuide/HierarchicalParallelism.md.txt)). Level 1 "is equivalent to High Bandwidth Memory in latency and bandwidth" ([tutorial](https://kokkos.org/kokkos-tutorials/main/KokkosTutorial_04_HierarchicalParallelism.pdf)): it saves allocation and indexing work, not memory traffic.

### Rules That Bite

- **No team-to-team sync.** "only a limited number of teams are actually active at the same time, and they must run to completion before new ones are executed" ([Programming Guide](https://kokkos.org/kokkos-core-wiki/_sources/ProgrammingGuide/HierarchicalParallelism.md.txt)). Same rule as CUDA blocks ([[Forward Progress and Inter-Block Synchronization]]); batched solvers are fine because systems are independent.
- **Barriers are explicit.** The outer team lambda has an implicit barrier, but nested `TeamThreadRange` loops do not; after filling scratch, call `team.team_barrier()` or "threads may start to use scratch before all threads are done loading" ([tutorial](https://kokkos.org/kokkos-tutorials/main/KokkosTutorial_04_HierarchicalParallelism.pdf)).
- **No nested `TeamThreadRange`.** "It is not legal to nest multiple parallel loops using the TeamThreadRange policy", though several can follow each other ([Programming Guide](https://kokkos.org/kokkos-core-wiki/_sources/ProgrammingGuide/HierarchicalParallelism.md.txt)).
- **Writes inside a level.** "it is not legal to make a write access to POD data outside the closure of a nested parallel layer"; use `single(PerTeam(team), ...)` or `single(PerThread(team), ...)` for one-writer work such as a step-size update ([Programming Guide](https://kokkos.org/kokkos-core-wiki/_sources/ProgrammingGuide/HierarchicalParallelism.md.txt)).
- **Team size limits are functor-specific.** `team_size_max(f, ParallelForTag())` and `team_size_recommended(...)` depend on the functor, vector length and scratch; "Using a value larger than the return value will result in dispatch failure" ([TeamPolicy API](https://kokkos.org/kokkos-core-wiki/API/core/policies/TeamPolicy.html)).

## ***How We Got Here***
---
*Kokkos's team level came from Sandia's need to run the same small dense and sparse kernels on Xeon Phi and GPUs. Batched solvers grew on top of it, first dense and compact for line smoothers, then sparse Krylov for chemistry and fusion, then whole team-level integrators.*

```mermaid
timeline
    2017 : Compact batched BLAS - Serial and Team interfaces - SC17 poster
    2021 : TChem v2 and Tines - team-level Newton and TrBDF2
    2022 : Kokkos 3 hierarchical parallelism paper - batched sparse GMRES in Kokkos Kernels
    2023 : TPDS batched sparse solvers - IWOMP backend mapping paper
    2024 : ECP batched sparse milestone report
    2025 : Kokkos 4.6 prefers smaller teams
    2026 : TChem-atm tuning on H100 and MI250X - Kokkos 5.1 to 5.3 team policy checks
```

| When | What | Source |
|---|---|---|
| Nov 2017 | Kim et al. propose "a compact data layout that interleaves matrices in blocks sized to the SIMD vector length", with up to 14×, 45× and 27× over OpenMP loops around DGEMM, DTRSM and DGETRF on Knights Landing; Serial = "a single thread is mapped to a single instance", Team = "a team of threads is mapped to a single instance"; used for SPARC's block line smoother | [SC17](https://www.sandia.gov/research/publications/details/designing-vector-friendly-compact-blas-and-lapack-kernels-2017-11-12/), [BLIS Retreat slides](https://cs.utexas.edu/~flame/BLISRetreat2017/slides/Kyungjoo_BLIS_Retreat_2017.pdf) |
| 2020–21 | Sandia's TChem v2 and Tines solve one stiff problem per team with a team-parallel Newton solver and TrBDF2 | [Tines](https://github.com/sandialabs/tines), [[Batched Stiff Chemistry Integration on GPUs]] |
| Apr 2022 | Kokkos 3 paper adds hierarchical parallelism to the published model | [[Performance Portability Layers - Kokkos, RAJA and C++ stdpar]] |
| 2022 | SIAM PP: Kokkos Kernels batched sparse SpMV and GMRES on V100, MI50, Skylake, A64FX; a team solves $m$ systems together | [Liegeois et al., SAND2022-1993C](https://www.osti.gov/servlets/purl/2001799) |
| May 2022 | ECP: KokkosBatched TeamVector defined as "two-level nested parallelism ... with TeamThreadRange and TeamVectorRange" | [Kokkos Kernels, ECP 2022](https://www.osti.gov/servlets/purl/2003140) |
| May 2023 | TPDS: batched CG and GMRES on 20,000 systems on V100: 76× over a block-diagonal sparse solve, 924× over one-at-a-time, 0.51× of cuSOLVER's dense batched solver but with much less memory | [Liegeois et al., TPDS 34(5)](https://www.sandia.gov/research/publications/details/performance-portable-batched-sparse-linear-solvers-2023-05-01/) |
| Sep 2023 | IWOMP paper documents the backend mapping (block, `threadIdx.y`, `threadIdx.x`) | [Gayatri et al.](https://www.sandia.gov/research/publications/details/the-kokkos-openmptarget-backend-implementation-and-lessons-learned-2023-09-01/) |
| Aug 2024 | ECP milestone report on batched band, sparse iterative and sparse direct interfaces across Kokkos Kernels, MAGMA, Ginkgo, hypre, PETSc and SuperLU | [Berger-Vergiat et al.](https://www.sandia.gov/research/publications/details/milestone-49-report-batched-sparse-la-phase-5-implementation-2024-08-17/) |
| 2024–25 | Kokkos 4.5 adds "occupancy tuning for CUDA architectures"; 4.6 changes "block size deduction to prefer smaller blocks/teams" | [changelog](https://raw.githubusercontent.com/kokkos/kokkos/develop/CHANGELOG.md) |
| Feb 2026 | TChem-atm v2.0.0 publishes team × vector sweeps on H100 and MI250X | [TChem-atm](https://gmd.copernicus.org/articles/19/1281/2026/gmd-19-1281-2026.pdf) |
| Mar–Nov 2026 | Kokkos 5.1 enforces power-of-two vector length and `team_size_max`; 5.2 raises scratch limits; 5.3 introspects kernels for maximum team size and shrinks scratch footprint | [changelog](https://raw.githubusercontent.com/kokkos/kokkos/develop/CHANGELOG.md), [releases](https://kokkos.org/about/releases/) |

## ***How It Works***
---
*A batched solver in Kokkos is one `parallel_for` over a `TeamPolicy` whose league is the batch. Inside, the team stages its system in scratch, calls team-level linear algebra, and does per-system control flow with `single`. The design choices are how many systems per team, which KokkosBatched flavour, and how big a team.*

### One Team per System - The Basic Kernel

```cpp
using policy_t = Kokkos::TeamPolicy<>;
using member_t = policy_t::member_type;
using scratch_mat = Kokkos::View<double**, Kokkos::LayoutRight,
    Kokkos::DefaultExecutionSpace::scratch_memory_space,
    Kokkos::MemoryTraits<Kokkos::Unmanaged>>;                       // 1

const int n = 54;                                                    // 2
const size_t bytes = scratch_mat::shmem_size(n, n);                  // 3
policy_t policy(num_systems, Kokkos::AUTO, 32);                      // 4
policy.set_scratch_size(0, Kokkos::PerTeam(bytes));                  // 5

Kokkos::parallel_for("batched_newton", policy,
  KOKKOS_LAMBDA(const member_t& team) {
    const int s = team.league_rank();                                // 6
    scratch_mat J(team.team_scratch(0), n, n);                       // 7
    Kokkos::parallel_for(Kokkos::TeamThreadRange(team, n), [&](int i) {
      Kokkos::parallel_for(Kokkos::ThreadVectorRange(team, n), [&](int j) {
        J(i, j) = A(s, i, j);                                        // 8
      });
    });
    team.team_barrier();                                             // 9
    // factor and solve J with team-level KokkosBatched routines     // 10
  });
```

1. A 2-D `View` type that lives in team scratch and doesn't own its memory: it is a window onto the scratch the policy reserved.
2. System size, e.g. a 54-species mechanism.
3. `shmem_size` returns the bytes this view needs in scratch, including alignment padding.
4. League = number of systems, so one team per system. `AUTO` lets Kokkos pick team size; vector length 32 is one full warp per team thread on NVIDIA.
5. Reserve that many bytes of level-0 scratch (shared memory) per team. Use level 1 instead when the matrix is too big.
6. Which system this team owns.
7. Carve the matrix out of this team's level-0 scratch.
8. Team threads take rows, each thread's vector lanes take columns, so a warp reads 32 consecutive doubles of one row from global memory.
9. All rows must be loaded before any thread starts eliminating.
10. Calls such as `TeamVectorGemm` or `TeamVectorGesv` (below) take `team` as their first argument and use all of its threads and lanes.

### KokkosBatched - Serial, Team and TeamVector

KokkosBatched routines are "header-only functor-level implementations that can be embedded in a parallel region", picked by template arguments ([batched dense API](https://kokkos.org/kokkos-kernels/docs/API/batched/dense-index.html)):

| Flavour | Inner parallelism | Where you call it | When it fits |
|---|---|---|---|
| Serial | "No nested parallel_for is used inside of the function" | A `RangePolicy` body, or the innermost loop of a nested kernel | One system per thread or per vector lane; tiny blocks (3 × 3 to 15 × 15) |
| Team | "A nested parallel_for with TeamThreadRange" | Team lambda | One system per team, rows over threads; "in general is used with SIMD or Ensemble types where vector parallelism is expressed within the type" |
| TeamVector | "Two nested parallel_for with both TeamThreadRange and ThreadVectorRange (or one with TeamVectorRange)" | Team lambda | One system per team on GPUs, using every lane |

Quotes from the [developer docs](https://kokkos-kernels.readthedocs.io/en/stable/developer/apidocs/batched_dense.html) and [ECP 2022 slides](https://www.osti.gov/servlets/purl/2003140). Signatures follow the flavour: `SerialLU<ArgAlgo>`, `TeamLU<MemberType, ArgAlgo>`, `TeamVectorGemm<MemberType, ArgTransA, ArgTransB, ArgAlgo>`:

```cpp
using namespace KokkosBatched;
SerialGemm<Trans::NoTranspose, Trans::NoTranspose, Algo::Gemm::Unblocked>
    ::invoke(1.0, A, B, 0.0, C);                       // one thread does it all
TeamVectorGemm<member_t, Trans::NoTranspose, Trans::NoTranspose,
               Algo::Gemm::Unblocked>
    ::invoke(team, 1.0, A, B, 0.0, C);                 // the whole team does it
```

- The first call runs the whole GEMM in the calling thread (or lane). Put it in a `RangePolicy` with one system per thread.
- The second splits the work over every thread and lane of `team`. All team members must call it together, like a collective.
- `Algo::Gemm::Unblocked` picks the plain triple-loop algorithm; the `ArgAlgo` template argument "allows users to choose (or customize) the batched routines for their application context" ([batched dense API](https://kokkos.org/kokkos-kernels/docs/API/batched/dense-index.html)).

Coverage is uneven, and it shapes solver design. As of the current API table: BLAS 3 (`Gemm`, `Trsm`, `Trmm`, `Syrk`, ...) and `gesv` and `geqrf` have all three flavours, but `getrf`, `getrs`, the banded `gbtrf`/`pbtrf` and `gesvd` are Serial only ([batched dense API](https://kokkos.org/kokkos-kernels/docs/API/batched/dense-index.html), [[Batched Small-Matrix Linear Algebra]]). A team-level Newton solver therefore uses `TeamVectorGesv`, or the older `TeamLU`, or writes its own elimination loop over `TeamThreadRange`.

**Compact layout for tiny blocks.** For 3 × 3 to 15 × 15 blocks, one-system-per-team wastes most of a team. The SC17 design instead interleaves $W$ matrices element by element ($W$ = SIMD width) so that Serial code operating on a packed SIMD type does $W$ systems at once ([Kim et al.](https://www.sandia.gov/research/publications/details/designing-vector-friendly-compact-blas-and-lapack-kernels-2017-11-12/)). On GPUs the same effect comes from one system per thread with an interleaved layout ([[Data Layout Optimization]]).

### Batched Sparse Krylov - Several Systems per Team

Kokkos Kernels' batched sparse solvers assume the systems share one sparsity pattern and differ in values: `Spmv` computes $y_l \leftarrow \alpha_l A_l x_l + \beta_l y_l$ "for N matrices that share one sparsity pattern" ([batched sparse API](https://kokkos-kernels.readthedocs.io/en/stable/developer/apidocs/batched_sparse.html)).

The key trick from the Sandia team: a team solves $m$ systems together ($1 \le m \le 50$), and the team-level SpMV uses `TeamVectorRange(member, 0, m * n)` so each (row, system) pair gets one lane, needing "no reduction or memory synchronization"; with `LayoutLeft`, $j = i / m$ and $k = i \bmod m$. On a V100 with 51,200 matrices this "can double the achieved throughput" over the baseline that loops over systems, rows on `TeamThreadRange` and nonzeros on a `ThreadVectorRange` reduction ([Liegeois et al., SIAM PP 2022](https://www.osti.gov/servlets/purl/2001799)).

```mermaid
flowchart LR
    subgraph Baseline["Baseline: per system"]
      B1["for k in m systems"] --> B2["TeamThreadRange over n rows"] --> B3["ThreadVectorRange reduce over nonzeros"]
    end
    subgraph Flat["Flat: m·n lanes"]
      F1["TeamVectorRange over m·n"] --> F2["lane i: row j = i / m, system k = i mod m"] --> F3["serial loop over row j's nonzeros"]
    end
```

GMRES is then a sequence of team-level SpMV, dot, axpy, copy and GEMV calls separated by `team_barrier()`, iterating while any system is unconverged and stopping updates to converged systems "to avoid underflow" ([SIAM PP 2022](https://www.osti.gov/servlets/purl/2001799)). The `KrylovHandle` carries the maximum iterations, tolerance, the "scratch pad level used to store temporary variables", classical or modified Gram-Schmidt, and an optional residual history ([batched sparse API](https://kokkos-kernels.readthedocs.io/en/stable/developer/apidocs/batched_sparse.html)). Pele's gri30 mechanism ($n = 54$) converged in at most 7 iterations and isooctane ($n = 144$) in at most 17, and sorting systems by iteration count was tested to group similar systems in a team ([SIAM PP 2022](https://www.osti.gov/servlets/purl/2001799)). Grouping $m$ systems per team brings back the lockstep cost of mixed convergence, which [[Masked and Early-Exit Batched Solvers]] covers.

Results on 20,000 systems on V100: 76× faster than a block-diagonal sparse solve and 924× faster than one-at-a-time, but 0.51× the speed of cuSOLVER's dense batched solver, which uses much more memory ([TPDS 2023](https://www.sandia.gov/research/publications/details/performance-portable-batched-sparse-linear-solvers-2023-05-01/)). Ginkgo's batched solvers took the other mapping, one system per block with the whole solve in one kernel ([[Block-per-Cell Implicit Integrators on GPUs]], [[Krylov Solvers on GPUs]]).

### Sizing a Team - The Occupancy Arithmetic

A team is a block, so the usual occupancy limits apply ([[Occupancy and Latency Hiding]]). With team size $T$, vector length $V$, level-0 scratch $S$ bytes per team and $r$ registers per thread, the resident teams per H100 SM are:

$$
R = \min\left( \left\lfloor \frac{2048}{T V} \right\rfloor,\ \left\lfloor \frac{228\,\text{KB}}{S + 1\,\text{KB}} \right\rfloor,\ \left\lfloor \frac{65536}{T V r} \right\rfloor,\ 32 \right)
$$

In words: a team is limited by threads (2,048 per SM), shared memory (228 KB per SM, 1 KB reserved per block), registers (64K per SM) and blocks (32 per SM) on compute capability 9.0 ([CUDA compute capabilities](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html)), whichever runs out first. (Register allocation granularity is ignored here.)

**Worked example, H100, TChem-atm's best shape.** $T = 16$, $V = 32$ gives 512 threads per team. A dense FP64 Jacobian for $n = 54$ takes $8 \cdot 54^2 = 23{,}328$ bytes ≈ 22.8 KB.

- Threads: $\lfloor 2048 / 512 \rfloor = 4$.
- Shared memory: $\lfloor 228 / 23.8 \rfloor = 9$.
- Registers at $r = 64$: $\lfloor 65536 / (512 \cdot 64) \rfloor = 2$. At $r = 32$ it would be 4.

So $R = 2$ at 64 registers per thread: 2 × 132 SMs = 264 systems in flight, at 50% occupancy. At $n = 100$ the matrix is 80,000 bytes ≈ 78.1 KB and shared memory allows only $\lfloor 228 / 79.1 \rfloor = 2$, the same as the register limit. For a 1,000-particle batch (TChem-atm's sweep size), 264 resident teams means about four waves, so the tail of the last wave matters ([[Persistent Work-Queue Kernels for Uneven Independent Problems]]).

**Worked example, MI250X.** Each GCD has 110 CUs with 64 KiB of LDS and 64-wide wavefronts ([ROCm GPU specs](https://rocm.docs.amd.com/en/latest/reference/gpu-specs.html)). TChem-atm's best shape, $T = 64$, $V = 16$, is a 1,024-thread workgroup of 16 wavefronts, with 4 team threads per wavefront.

- $n = 54$ FP64 (22.8 KiB): LDS allows $\lfloor 64 / 22.8 \rfloor = 2$ teams per CU.
- $n = 100$ FP64 (78.1 KiB): does not fit in level 0 at all. Options: level-1 scratch (HBM speed), FP32 factors (39.1 KiB fits once), or a sparse/iterative solver that keeps only vectors in LDS.

**Lane waste from power-of-two vectors.** A vector loop of length $n$ on $V$ lanes runs $\lceil n / V \rceil$ rounds, so lane efficiency is $n / (V \lceil n / V \rceil)$. For $n = 40$: $V = 32$ gives $40 / 64 = 62.5\%$, $V = 8$ gives $40 / 40 = 100\%$. Short inner loops favour short vectors and more team threads.

### Tuning in Practice - TChem-atm on H100 and MI250X

TChem-atm (Kokkos 4.5.01, GMD Feb 2026) batch-evaluates gas and aerosol chemistry with "Nested team-thread parallelism", where "the primary team routine in TChem-atm being the right-hand-side routine" ([TChem-atm](https://gmd.copernicus.org/articles/19/1281/2026/gmd-19-1281-2026.pdf)):

| Setting | H100 (DeltaAI, CUDA) | MI250X (Frontier, HIP) |
|---|---|---|
| Best team × vector (CVODE-GMRES, 1,000 particles) | 16 × 32 | 64 × 16 |
| Best vs `Kokkos::AUTO` | "within a factor of 2 faster" ("up to a twofold improvement") | "both are equal" |
| RHS speedup vs CPU (EPYC 7763, OpenMP) at $10^6$ particles | 2.3× | 5× |

- Over 99.9% of wall-clock time is inside Kokkos kernels, so the team shape is the performance.
- Tines TrBDF2 runs above about 100 particles on the MI250X were dropped because "the required memory exceeding allocatable GPU DRAM capacity": dense per-system workspaces add up.
- The paper writes that "the Kokkos team size and vector size are cast as the x and y dimension of each CUDA block". In the Kokkos backend itself, vector lanes are `threadIdx.x` and team threads `threadIdx.y` ([Gayatri et al.](https://www.osti.gov/servlets/purl/2224192)), so read the paper's 16 × 32 as 16 team threads of 32 lanes each, a 512-thread block.
- Kokkos 4.6 (after the version the paper used) changed `AUTO`'s block-size deduction "to prefer smaller blocks/teams" ([changelog](https://raw.githubusercontent.com/kokkos/kokkos/develop/CHANGELOG.md)), so the AUTO gap may differ on current Kokkos; no newer sweep was found.

### Choosing Team Size and Vector Length

```mermaid
flowchart TD
    A["System size n, inner loop length"] --> B{"Fits one thread?<br/>(n ≲ 15, state in registers)"}
    B -- yes --> S["RangePolicy + KokkosBatched Serial<br/>one system per thread or lane"]
    B -- no --> C{"Shared sparsity pattern,<br/>iterative solve?"}
    C -- yes --> K["Team per m systems<br/>TeamVectorRange over m·n<br/>batched CG/GMRES"]
    C -- no --> D["Team per system, TeamVector routines"]
    D --> E["V = inner loop length rounded to a power of two,<br/>≤ 32 NVIDIA / 64 AMD"]
    E --> F["T so that T·V ≥ 128–256 and scratch fits level 0;<br/>else level 1 or lower precision"]
    F --> G["Sweep T × V per GPU;<br/>check team_size_max / team_size_recommended"]
```

- **Start with `AUTO`, then sweep.** The tutorial's GPU guidance is "Maximum team size: 1024; Recommended team size: 128/256" ([tutorial](https://kokkos.org/kokkos-tutorials/main/KokkosTutorial_04_HierarchicalParallelism.pdf)). Both team size and vector length "can be set at runtime", so a sweep needs no recompile ([TChem-atm](https://gmd.copernicus.org/articles/19/1281/2026/gmd-19-1281-2026.pdf)).
- **Fill the wavefront on AMD.** With $V = 16$ on a 64-wide wavefront, 4 team threads share one wavefront; the MI250X optimum used exactly that.
- **Don't trust one GPU's answer.** H100 and MI250X optima differed by 4× in team size.
- **Make the matrix fit before tuning threads.** A matrix that falls to level 1 costs HBM bandwidth on every elimination step; FP32 factors or a matrix-free iterative solve can matter more than the team shape ([[Mixed-Precision Iterative Refinement and HPL-MxP]]).

## ***Where It Is Now***
---
*As of December 2026: Kokkos 5.3.1 (Dec 7, 2026) is current, with stricter and smarter team-policy checks; KokkosBatched has team-level BLAS 3, gesv and QR but serial-only LU and banded factorizations; the most detailed published batched-solver tuning is TChem-atm's H100 and MI250X sweep. No published team × vector sweep for batched solvers on MI300A, MI355X or Blackwell was found.*

- **Releases.** Kokkos Core and Kernels 5.3.0 (Nov 11, 2026) and 5.3.1 (Dec 7, 2026) are the latest ([releases](https://kokkos.org/about/releases/)).
- **5.3 team changes.** "Introspect TeamPolicy kernels for maximum team size avoiding invalid choices in the dispatch heuristic", "Reduce device memory footprint of team scratch pads", and a new option to use "`RangePolicy` with `ThreadHandle` in place of `ThreadVectorRange` (limited to `parallel_for` for now)" ([changelog](https://raw.githubusercontent.com/kokkos/kokkos/develop/CHANGELOG.md)).
- **5.2 and 5.1.** Level-0 requests above 48 kB on CUDA and 80 MB level-1 scratch per team (5.2); enforced power-of-two vector length and hard failures past `team_size_max` and `scratch_size_max` (5.1). Code that silently ran with a vector length of 24 or an oversized team before 5.1 now fails at launch ([changelog](https://raw.githubusercontent.com/kokkos/kokkos/develop/CHANGELOG.md)).
- **Batched solver coverage.** Team and TeamVector `gesv`, `geqrf` and BLAS 3; Serial-only `getrf`, `getrs`, banded and tridiagonal factorizations ([batched dense API](https://kokkos.org/kokkos-kernels/docs/API/batched/dense-index.html)). Batched sparse CG and GMRES with Jacobi preconditioning ([batched sparse API](https://kokkos-kernels.readthedocs.io/en/stable/developer/apidocs/batched_sparse.html)).
- **Applications.** TChem-atm v2.0.0 runs Tines TrBDF2 and CVODE variants with team parallelism on H100 and MI250X, but its benchmarks are single-cell configurations ([TChem-atm](https://gmd.copernicus.org/articles/19/1281/2026/gmd-19-1281-2026.pdf), [[Block-per-Cell Implicit Integrators on GPUs]]).
- **Newer AMD parts change the scratch math.** MI355X has 160 KiB of LDS per CU against 64 KiB on MI250X and MI300 ([ROCm GPU specs](https://rocm.docs.amd.com/en/latest/reference/gpu-specs.html)), so a 100-species FP64 Newton matrix that cannot sit in MI250X level 0 fits on MI355X. No batched-solver benchmark using that was found.

## ***Trade-offs & Open Problems***
---
*The hierarchy buys portability at the price of tuning knobs whose best values differ by vendor and problem size, and it hides hardware limits (LDS size, registers, warp width) behind abstractions that still decide speed.*

| Choice | Gains | Costs |
|---|---|---|
| One system per team | Matrix in level 0, no cross-system divergence, step control per system | Low occupancy for big $n$; idle lanes for small $n$; tail of the last wave |
| $m$ systems per team (sparse Krylov) | Shared pattern loaded once, all lanes busy, up to 2× SpMV throughput | Systems in a team iterate until the slowest converges |
| Serial per thread | No barriers; works for tiny blocks | State spills from registers as $n$ grows ([[Register Pressure and Spilling]]) |
| Level-1 scratch | Big per-team workspace without manual indexing | HBM latency and bandwidth; per-team footprint limits batch size |
| `Kokkos::AUTO` | No tuning | Up to 2× slower on H100 in TChem-atm |

Open problems:

- **Portable tuning.** Optima differ per GPU and per mechanism, and Kokkos's runtime sizing knows the functor but not the problem. A sweep per machine is still the practice.
- **Team-level LU with pivoting.** `getrf` is Serial only, so pivoted team-level factorization goes through `gesv` or hand-written code.
- **Mixed convergence inside a team.** Grouping systems by expected iteration count helps but needs a cost proxy ([[Masked and Early-Exit Batched Solvers]]).
- **Memory per system.** Dense per-system workspaces made TChem-atm's TrBDF2 runs exceed GPU memory above about 100 particles on MI250X; the paper lists "improved memory layout" as future work ([TChem-atm](https://gmd.copernicus.org/articles/19/1281/2026/gmd-19-1281-2026.pdf)).
- **Wording vs implementation.** Application papers describe the block shape loosely (TChem-atm's "x and y" order is the reverse of the backend's), so check `threadIdx` order against the Kokkos backend before reasoning about coalescing.

## ***Resources***
---
*Primary sources first: the Kokkos docs and changelog, the Sandia batched-solver papers, and TChem-atm's measurements.*

- [Kokkos TeamPolicy API](https://kokkos.org/kokkos-core-wiki/API/core/policies/TeamPolicy.html) and [ThreadVectorRange API](https://kokkos.org/kokkos-core-wiki/API/core/policies/ThreadVectorRange.html).
- [Kokkos Programming Guide: Hierarchical Parallelism](https://kokkos.org/kokkos-core-wiki/_sources/ProgrammingGuide/HierarchicalParallelism.md.txt).
- [The Kokkos Lectures, Module 4: Hierarchical Parallelism](https://kokkos.org/kokkos-tutorials/main/KokkosTutorial_04_HierarchicalParallelism.pdf).
- [Kokkos CHANGELOG](https://raw.githubusercontent.com/kokkos/kokkos/develop/CHANGELOG.md) and [releases](https://kokkos.org/about/releases/).
- [The Kokkos OpenMPTarget Backend: Implementation and Lessons Learned](https://www.osti.gov/servlets/purl/2224192): Gayatri, Doerfert, Ciesko, Olivier, Trott, Lebrun-Grandié, IWOMP 2023 ([record](https://www.sandia.gov/research/publications/details/the-kokkos-openmptarget-backend-implementation-and-lessons-learned-2023-09-01/)). Source of the CUDA/HIP mapping.
- [Kokkos Kernels batched dense API](https://kokkos.org/kokkos-kernels/docs/API/batched/dense-index.html), [developer batched dense](https://kokkos-kernels.readthedocs.io/en/stable/developer/apidocs/batched_dense.html) and [batched sparse](https://kokkos-kernels.readthedocs.io/en/stable/developer/apidocs/batched_sparse.html) docs.
- [Kokkos Kernels Math Library](https://www.osti.gov/servlets/purl/2003140): Berger-Vergiat et al., ECP Annual Meeting 2022.
- [Designing Vector-Friendly Compact BLAS and LAPACK Kernels](https://www.sandia.gov/research/publications/details/designing-vector-friendly-compact-blas-and-lapack-kernels-2017-11-12/): Kim et al., SC17; [BLIS Retreat 2017 slides](https://cs.utexas.edu/~flame/BLISRetreat2017/slides/Kyungjoo_BLIS_Retreat_2017.pdf).
- [Performance Portable Batched Sparse Linear Solvers](https://www.sandia.gov/research/publications/details/performance-portable-batched-sparse-linear-solvers-2023-05-01/): Liegeois, Rajamanickam, Berger-Vergiat, IEEE TPDS 34(5), 2023; [SIAM PP 2022 slides](https://www.osti.gov/servlets/purl/2001799).
- [Milestone 49 Report: Batched Sparse LA Phase 5](https://www.sandia.gov/research/publications/details/milestone-49-report-batched-sparse-la-phase-5-implementation-2024-08-17/): Berger-Vergiat, Liegeois, Rajamanickam, 2024.
- [TChem-atm v2.0.0](https://gmd.copernicus.org/articles/19/1281/2026/gmd-19-1281-2026.pdf): Geoscientific Model Development 19, 1281, 2026.
- [Tines](https://github.com/sandialabs/tines): Sandia's team-level time integrators and Newton solver.
- [CUDA Programming Guide: Compute Capabilities](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html) and [ROCm GPU specifications](https://rocm.docs.amd.com/en/latest/reference/gpu-specs.html).

## ***Related Notes***
---
*The general Kokkos note, the batched-solver notes this one serves, and the hardware notes behind the occupancy arithmetic.*

- [[Performance Portability Layers - Kokkos, RAJA and C++ stdpar]] — Kokkos in general: Views, memory spaces, backends.
- [[Block-per-Cell Implicit Integrators on GPUs]] — One block per stiff system; TChem and Tines in context.
- [[Batched Stiff Chemistry Integration on GPUs]] — The chemistry workloads that drive these kernels.
- [[Batched Small-Matrix Linear Algebra]] — KokkosBatched beside cuBLAS, MAGMA and cuSolverDx.
- [[Krylov Solvers on GPUs]] — CG and GMRES, including Ginkgo's batched solvers.
- [[Batched Sparse Direct Solvers on GPUs]] — The direct alternative for shared-pattern batches.
- [[Masked and Early-Exit Batched Solvers]] — Per-system stopping inside a team or batch (planned).
- [[Device-Side Math Libraries (MathDx)]] — NVIDIA's in-kernel equivalent of KokkosBatched.
- [[Persistent Work-Queue Kernels for Uneven Independent Problems]] — Tails and uneven systems across teams.
- [[CUDA Programming Model]] — Grids, blocks and threads that teams become.
- [[ROCm and HIP]] — Wavefronts and LDS on AMD.
- [[Occupancy and Latency Hiding]] — The per-SM limits in the sizing formula.
- [[Shared Memory and Bank Conflicts]] — What level-0 scratch is.
- [[Warp Divergence and Warp-Level Primitives]] — Vector-lane reductions and lockstep lanes.
- [[Memory Coalescing]] — Why lanes map to `threadIdx.x`.
- [[Data Layout Optimization]] — Interleaved layouts for one-system-per-lane solvers.
- [[Register Pressure and Spilling]] — The register limit in the sizing formula.
- [[Forward Progress and Inter-Block Synchronization]] — Why teams can't wait on each other.
- [[Mixed-Precision Iterative Refinement and HPL-MxP]] — Lower-precision factors to fit scratch.
- [[Tridiagonal and Banded Solvers on GPUs]] — Block line smoothers and banded batches.
