---
tags:
  - gpu-programming
  - libraries
  - linear-algebra
  - task-based-runtime
  - dag-scheduling
  - starpu
  - parsec
  - dplasma
  - slate
  - chameleon
aliases:
  - Task-Based Runtimes
  - DAG Scheduling for Linear Algebra
  - StarPU
  - PaRSEC
  - DPLASMA
  - Tile Algorithms
status: complete
sources:
  - https://arxiv.org/pdf/0709.1272
  - https://www.par.univie.ac.at/project/peppher/publications/Published/ccpe10.pdf
  - https://git.microlab.ntua.gr/exa2pro/starpu-max/raw/fd8f48d684931a5016d941b7a761b75fd67eb992/doc/doxygen/chapters/320_scheduling.doxy
  - https://git.microlab.ntua.gr/exa2pro/starpu-max/raw/fpga/ChangeLog
  - https://www.netlib.org/utk/people/JackDongarra-20130-07-11/PAPERS/dplasmapdsec.pdf
  - https://icl.utk.edu/users/herault/papers/022 - DAGuE - A generic distributed DAG engine for High Per- formance Computing - Parallel Computing (2012).pdf
  - https://performance.netlib.org/files/print/2023/parsec-sc23.pdf
  - https://icl.utk.edu/node/1847
  - https://science.ecosyste.ms/projects/24418/releases
  - https://icl.utk.edu/parsec/overview/
  - https://icl.utk.edu/files/print//parsec-sc25.pdf
  - https://icl.utk.edu/workshops/scheduling23/slides/sched23/YarKhan-202305-SLATE-Scheduling-Workshop-YarKhan-final.pdf
  - https://www.osti.gov/pages/biblio/2479010-evolution-slate-linear-algebra-library
  - https://icl.utk.edu/files/print//slate-sc25.pdf
  - https://impact.ornl.gov/en/publications/plasma-parallel-linear-algebra-software-for-multicore-using-openm/
  - https://dept-info.labri.fr/~thibault/NumPEx-GPU/12-08-fp2_linear_algebra_starpu.pdf
  - https://icl.utk.edu/newsletter/presentations/2023/mathieu-faverge-programming-het-2023-03-24.pdf
  - https://experts.arizona.edu/en/publications/performance-effective-and-low-complexity-task-scheduling-for-hete/
  - https://legion.stanford.edu/overview
  - https://arxiv.org/pdf/2408.04440
  - https://impact.ornl.gov/en/publications/matris-addressing-thechallenges-forportability-andheterogeneity-u/
  - https://arxiv.org/pdf/2611.10055
  - https://arxiv.org/pdf/2602.20561
  - https://arxiv.org/html/2606.11937v1
  - https://www.nvidia.com/en-us/data-center/h100/
created: 2026-11-29
updated: 2026-11-29
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Tile Algorithms and the Task DAG|Tile Algorithms and the Task DAG]]
    - [[#Three Ways to Describe the Graph|Three Ways to Describe the Graph]]
    - [[#Heterogeneous Scheduling - HEFT and Its Descendants|Heterogeneous Scheduling - HEFT and Its Descendants]]
    - [[#Worked Example - Tile Size, Task Count and Transfer Cost on an H100|Worked Example - Tile Size, Task Count and Transfer Cost on an H100]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#StarPU - Sequential Task Flow with Performance Models|StarPU - Sequential Task Flow with Performance Models]]
    - [[#PaRSEC and DPLASMA - Parameterized Task Graphs|PaRSEC and DPLASMA - Parameterized Task Graphs]]
    - [[#SLATE - OpenMP Tasks Inside, MPI Between|SLATE - OpenMP Tasks Inside, MPI Between]]
    - [[#Look-Ahead as a Scheduling Policy|Look-Ahead as a Scheduling Policy]]
    - [[#Data Movement and GPU Memory|Data Movement and GPU Memory]]
    - [[#Granularity - The Central Tension|Granularity - The Central Tension]]
    - [[#The Runtimes Side by Side|The Runtimes Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Instead of writing LU or Cholesky as a loop of big BLAS calls, a task-based library cuts the matrix into tiles, turns each tile kernel into a task, and lets a runtime run the resulting dependency graph on whatever CPUs and GPUs are free. The runtime, not the programmer, decides where each task runs and when each tile moves.*

- **The idea.** Tile algorithms (PLASMA, 2007-2009) rewrite a factorization as many small kernels on $b \times b$ tiles (`POTRF`, `TRSM`, `SYRK`, `GEMM` for Cholesky). Each kernel reads and writes named tiles, so the dependencies form a **directed acyclic graph (DAG)**. A runtime executes the DAG out of order as inputs become ready, which removes LAPACK's fork-join barriers ([Buttari et al.](https://arxiv.org/pdf/0709.1272)).
- **The runtimes.** **StarPU** (Inria) builds the graph from sequentially submitted tasks and schedules with calibrated performance models (`dmda`: minimize predicted finish time *including data transfers*) ([StarPU docs](https://git.microlab.ntua.gr/exa2pro/starpu-max/raw/fd8f48d684931a5016d941b7a761b75fd67eb992/doc/doxygen/chapters/320_scheduling.doxy)). **PaRSEC** (ICL, the engine under **DPLASMA**) describes the graph symbolically as a **parameterized task graph** and never unrolls it in memory ([DPLASMA paper](https://www.netlib.org/utk/people/JackDongarra-20130-07-11/PAPERS/dplasmapdsec.pdf)). **SLATE**, the ScaLAPACK replacement, uses plain OpenMP tasks on each node, coarse "aggregated" tasks with batched BLAS on GPUs, and explicit MPI between nodes ([YarKhan 2023](https://icl.utk.edu/workshops/scheduling23/slides/sched23/YarKhan-202305-SLATE-Scheduling-Workshop-YarKhan-final.pdf)). **Chameleon** runs one set of tile algorithms on StarPU, PaRSEC or OpenMP.
- **Look-ahead falls out of the schedule.** Hand-coded hybrid codes (MAGMA, HPL) hard-wire "factor the next panel early" ([[Dense LU and Cholesky Factorization on GPUs]]). In a DAG runtime the next panel is just a task with no remaining dependencies, and priorities make sure it runs first.
- **The tension is granularity.** GPUs want big tiles (a 1024 FP64 `GEMM` takes about 40 µs on an H100), runtimes cost a few µs per task, and CPUs want smaller tiles. Moving one 8 MB tile over PCIe takes about 3× longer than the `GEMM` that uses it, so placement matters more than raw speed (see the [[#Worked Example - Tile Size, Task Count and Transfer Cost on an H100|worked example]]).
- **Where it is now (Nov 2026).** The biggest task-based runs are mixed-precision Cholesky on PaRSEC: 0.976 EFlop/s on 36,100 MI250X GPUs of Frontier, part of the 2024 Gordon Bell climate prize work ([Abdulah et al.](https://arxiv.org/pdf/2408.04440)). PaRSEC 4.0.2411 added HIP and experimental Level Zero devices ([releases](https://science.ecosyste.ms/projects/24418/releases)); SLATE runs on NVIDIA, AMD and Intel GPUs ([IJHPCA 2025](https://www.osti.gov/pages/biblio/2479010-evolution-slate-linear-algebra-library)). Vendor single-node solvers (cuSOLVER) and record HPL runs still use their own fixed schedules.

## ***The Problem***
---
*A factorization's parallelism changes shape at every step, the machine is a mix of fast GPUs, slower CPUs and links of very different speeds, and the matrix often does not fit on one device. Hand-scheduling all of that per algorithm, per machine, does not scale.*

What a dense solver on a GPU node or cluster has to decide, every step:

| Decision | Why it is hard |
|---|---|
| Which processor runs each kernel | An H100 runs FP64 `GEMM` an order of magnitude faster than a whole CPU socket, but a small panel `POTRF` may be faster on the CPU because it is latency-bound |
| When to move each tile | One 8 MB FP64 tile takes ~130 µs over PCIe 5.0 but ~19 µs over NVLink-C2C; moving it may cost more than computing on it |
| What to run first | The panel at step $k+1$ sits on the critical path; the bulk `GEMM` updates do not |
| How to overlap | Communication, CPU work and several GPU streams must all stay busy at once |
| How to stay correct | Every reordering must respect read-after-write and write-after-read on every tile |

The LAPACK answer is **fork-join**: parallelism comes only from inside each BLAS call, and every step ends with a barrier. Buttari et al. pointed out the cost: "the relative cost of strictly sequential operations (i.e., the panel factorization) increases when the degree of parallelism grows", and threads "are forced to wait in an idle state for the completion of sequential tasks" ([Buttari et al.](https://arxiv.org/pdf/0709.1272)). GPUs make it worse, because they shrink the parallel part much more than the sequential part.

The hybrid answer (MAGMA, HPL) fixes this by hand: CPU panel, GPU update, a look-ahead of depth 1 or 2, explicit streams ([[Dense LU and Cholesky Factorization on GPUs#Hybrid CPU-GPU Factorization with Look-Ahead|Dense LU and Cholesky]]). It is fast but rigid: each algorithm, GPU count and node type needs its own schedule.

Task-based runtimes take a third path: describe *what* each kernel touches, and let a general scheduler work out *when* and *where*.

## ***Foundations***
---
*Three ideas carry the whole field: tile algorithms that produce a task graph, a way to tell the runtime about that graph, and a heterogeneous list scheduler that maps it to processors. The worked example shows why tile size and data movement dominate on GPUs.*

### Tile Algorithms and the Task DAG

Split an $N \times N$ matrix into $n_t \times n_t$ tiles of size $b \times b$ ($n_t = N / b$). Right-looking tile Cholesky ($A = LL^T$) is four kernels:

```c
for (k = 0; k < nt; k++) {
    POTRF(A[k][k]);                          // factor diagonal tile
    for (m = k+1; m < nt; m++)
        TRSM(A[k][k], A[m][k]);              // A[m][k] = A[m][k] * L[k][k]^-T
    for (m = k+1; m < nt; m++) {
        SYRK(A[m][k], A[m][m]);              // A[m][m] -= A[m][k] * A[m][k]^T
        for (n = k+1; n < m; n++)
            GEMM(A[m][k], A[n][k], A[m][n]); // A[m][n] -= A[m][k] * A[n][k]^T
    }
}
```

Line by line:
- **`POTRF`** factors the $b \times b$ diagonal tile. It is small, sequential and latency-bound.
- **`TRSM`** turns each tile below the diagonal into a block of $L$, using the freshly factored diagonal tile.
- **`SYRK`** and **`GEMM`** subtract the new column's contribution from the trailing matrix. This is almost all the flops.

Each call names the tiles it reads and writes. That alone defines the DAG: a task depends on the last earlier task that wrote any tile it reads (read-after-write), and a writer must wait for earlier readers (write-after-read). For $n_t = 3$:

```mermaid
flowchart LR
    P0["POTRF 0"] --> T10["TRSM 1,0"]
    P0 --> T20["TRSM 2,0"]
    T10 --> S10["SYRK 1,0"]
    T20 --> S20["SYRK 2,0"]
    T10 --> G210["GEMM 2,1,0"]
    T20 --> G210
    S10 --> P1["POTRF 1"]
    P1 --> T21["TRSM 2,1"]
    G210 --> T21
    T21 --> S21["SYRK 2,1"]
    S20 --> S21
    S21 --> P2["POTRF 2"]
```

Task counts grow cubically:

$$
\#\text{POTRF} = n_t,\quad \#\text{TRSM} = \#\text{SYRK} = \tfrac{n_t(n_t-1)}{2},\quad \#\text{GEMM} = \tfrac{n_t(n_t-1)(n_t-2)}{6}
$$

In plain English: almost all tasks are `GEMM`s, there are about $n_t^3/6$ of them, and the longest chain (the critical path `POTRF → TRSM → SYRK → POTRF → …`) has only $3n_t - 2$ tasks. For $n_t = 3$ that is 10 tasks, 7 of them on the critical path; for $n_t = 64$ it is 45,760 tasks with a critical path of 190. The bigger the matrix, the more independent `GEMM`s are available to fill GPUs while the panel chain crawls along.

LU and QR tile algorithms follow the same pattern with different kernels. PLASMA's tile QR uses `GEQRT`, `TSQRT`, `LARFB` and `SSRFB`; its tile LU uses "incremental pivoting" kernels (`GETRF`, `TSTRF`, `GESSM`, `SSSSM`), which pivot within pairs of tiles rather than across the whole column ([Buttari et al.](https://arxiv.org/pdf/0709.1272)). That trade (less stable pivoting for a better DAG) is why distributed GPU LU later moved to CALU and threshold pivoting ([[Dense LU and Cholesky Factorization on GPUs#Pivoting Less - CALU, Threshold Pivoting and Butterflies|Dense LU and Cholesky]]).

### Three Ways to Describe the Graph

| Style | How the graph is given | Who uses it | Strength | Weakness |
|---|---|---|---|---|
| **Sequential task flow (STF)** | Run the loop above; each call *submits* a task with access modes (R, W, RW) on data handles; the runtime infers edges from submission order | StarPU, OpenMP `depend`, PaRSEC DTD, OmpSs | Looks like sequential code; easy to port | One thread unrolls the whole DAG; "The sequential insertion of tasks can bottleneck the execution of large DAG" ([Faverge 2023](https://icl.utk.edu/newsletter/presentations/2023/mathieu-faverge-programming-het-2023-03-24.pdf)) |
| **Parameterized task graph (PTG)** | Each task class is a symbolic rule: its index range, where it runs, and formulas for its predecessors and successors | PaRSEC/DPLASMA (JDF language) | Size-independent; any node can compute its own part of the graph with no global unrolling ([PaRSEC SC23](https://performance.netlib.org/files/print/2023/parsec-sc23.pdf)) | Must express dataflow analytically; harder to write |
| **Explicit graph or regions** | Build the DAG directly (Taskflow, CUDA Graphs) or declare data *regions* and *privileges* and let the runtime derive dependencies (Legion) | Legion/Legate, Taskflow | Full control; Legion separates correctness from mapping: "mapping decisions only impact performance" ([Legion](https://legion.stanford.edu/overview)) | More machinery for the programmer |

OpenMP's version of STF is the `depend` clause, which PLASMA adopted in its OpenMP rewrite ([Dongarra et al., TOMS 2019](https://impact.ornl.gov/en/publications/plasma-parallel-linear-algebra-software-for-multicore-using-openm/)):

```c
#pragma omp task depend(inout: A[k][k])
POTRF(A[k][k]);
#pragma omp task depend(in: A[k][k]) depend(inout: A[m][k])
TRSM(A[k][k], A[m][k]);
```

- `depend(inout: A[k][k])` says the task reads and writes the diagonal tile, so it waits for every earlier task that touched it.
- `depend(in: A[k][k])` makes the `TRSM` wait for the `POTRF`; `inout: A[m][k]` orders it against earlier updates of its own tile.

### Heterogeneous Scheduling - HEFT and Its Descendants

Mapping a DAG onto unequal processors is NP-complete in general. The standard heuristic is **HEFT** (Heterogeneous Earliest Finish Time, [Topcuoglu, Hariri, Wu, TPDS 2002](https://experts.arizona.edu/en/publications/performance-effective-and-low-complexity-task-scheduling-for-hete/)): pick tasks in order of "upward rank" (roughly, how long the remaining path to the end of the graph is), and place each on the processor where it would *finish* earliest. "Finish" includes waiting for that processor to free up and moving the inputs there.

Runtimes make this online. StarPU's `dmda` policy places each ready task on the worker minimizing

$$
\alpha \cdot T_{\text{exec}}(\text{task}, \text{worker}) + \beta \cdot T_{\text{transfer}}(\text{inputs} \to \text{worker})
$$

where $T_{\text{exec}}$ comes from a calibrated per-kernel performance model and $T_{\text{transfer}}$ from a bus calibration done at start-up ([StarPU docs](https://git.microlab.ntua.gr/exa2pro/starpu-max/raw/fd8f48d684931a5016d941b7a761b75fd67eb992/doc/doxygen/chapters/320_scheduling.doxy)). In plain English: send the task wherever it will be done soonest, counting both compute and the cost of shipping its tiles. If a kernel has no model yet, `dmda` falls back to `eager` (one shared queue, first idle worker wins).

The other common family is **work stealing** (StarPU `ws`/`lws`, PaRSEC's per-core queues): each worker keeps the tasks it released, and idle workers steal from neighbours. It needs no models and keeps data local, but has no idea that a GPU is 30× faster than the core stealing from it ([[Work Stealing and Dynamic Load Balancing]]).

### Worked Example - Tile Size, Task Count and Transfer Cost on an H100

Take FP64 Cholesky with $N = 65{,}536$ on an H100 SXM: 67 TFLOP/s FP64 tensor core peak, 3.35 TB/s HBM3, PCIe 5.0 at 128 GB/s bidirectional, about 64 GB/s each way ([NVIDIA H100](https://www.nvidia.com/en-us/data-center/h100/)). Assume a well-sized tile `GEMM` sustains 50 TFLOP/s (my assumption, about 75% of peak). Runtime overhead per task: a few µs (StarPU's measured submission overhead plotted in the 0 to 7.5 µs range on V100 nodes ([Faverge 2023](https://icl.utk.edu/newsletter/presentations/2023/mathieu-faverge-programming-het-2023-03-24.pdf)); GCC OpenMP about 7.6 µs per task on CPUs ([Strack et al. 2026](https://arxiv.org/html/2606.11937v1))). Use 5 µs.

| | $b = 1024$ | $b = 2048$ |
|---|---|---|
| Tiles per side $n_t$ | 64 | 32 |
| Total tasks | 45,760 | 5,984 |
| Tile size in bytes ($8b^2$) | 8.4 MB | 33.6 MB |
| One `GEMM` task ($2b^3$ flops) | 2.15 GFLOP, ≈ 43 µs | 17.2 GFLOP, ≈ 344 µs |
| Granularity $G = T_{\text{kernel}} / T_{\text{overhead}}$ | ≈ 9 | ≈ 69 |
| Overhead fraction $100/(G+1)$ | ≈ 10% | ≈ 1.4% |
| Moving one tile over PCIe (64 GB/s) | ≈ 131 µs | ≈ 525 µs |
| Moving one tile over NVLink-C2C (450 GB/s) | ≈ 19 µs | ≈ 75 µs |

How to read it:
- **Overhead.** At $b = 1024$, $G \approx 9$, which a 2026 granularity study calls "marginal" ($1 < G \le 10$); above 10 dynamic scheduling clearly pays ([Anvari and Kaeli](https://arxiv.org/pdf/2602.20561)). Doubling the tile cuts overhead from ~10% to ~1.4% but leaves 7.6× fewer tasks to spread across processors.
- **Transfer dominates.** A tile `GEMM` reads three tiles and writes one. If all three inputs crossed PCIe it would spend about $3 \times 131 = 393$ µs moving data for 43 µs of compute. The tile `GEMM`'s arithmetic intensity is $2b^3 / (4 \cdot 8b^2) = b/16 = 64$ flop/byte at $b = 1024$, while compute over PCIe bandwidth is $67 \times 10^{12} / 64 \times 10^9 \approx 1{,}050$ flop/byte. Each tile must be reused about 16 times per PCIe trip to keep the GPU fed (see [[Roofline Model and Arithmetic Intensity]]). This is why `dmda` counts transfers, why every runtime caches tiles on the GPU, and why superchips with NVLink-C2C ([[Coherent CPU-GPU Superchips]]) change the trade-off.
- **Rule of thumb.** Chameleon's StarPU guidance is tiles of about 500 for CPUs and about 2000 for GPUs ([Thibault, NumPEx](https://dept-info.labri.fr/~thibault/NumPEx-GPU/12-08-fp2_linear_algebra_starpu.pdf)), which matches the table: GPUs need the bigger tile, and the CPU cores then struggle to do useful work on it.

## ***How We Got Here***
---
*Tile algorithms came from multicore CPUs; GPUs arrived in the same years and the runtimes grew up treating them as just another worker. ECP then pushed the two main US libraries, PaRSEC and SLATE, to exascale on three GPU vendors.*

```mermaid
timeline
    title Task-based dense linear algebra
    2007-2009 : PLASMA tile algorithms and dynamic DAG scheduling on multicore
              : StarPU - one task, many implementations, MSI data coherence
    2010-2012 : DAGuE (later PaRSEC) - parameterized task graphs across nodes
              : DPLASMA matches Cray LibSci on Kraken
              : Legion logical regions (SC12)
    2013-2017 : OpenMP 4.0 depend clauses; PLASMA moves to OpenMP tasks
              : Chameleon runs one code on StarPU, PaRSEC or OpenMP
    2016-2023 : ECP - SLATE replaces ScaLAPACK; PaRSEC on NVIDIA, AMD and Intel GPUs
    2024-2026 : PaRSEC mixed-precision Cholesky near 1 EFlop/s on Frontier
              : PaRSEC 4.0 adds HIP and Level Zero; StarPU hierarchical tasks
```

- **2007-2009, tile algorithms.** Buttari, Langou, Kurzak and Dongarra showed tiled Cholesky and QR with dynamic DAG scheduling "around 50% better than a vendor implementation" on a 16-core Opteron node, prioritising tasks on the critical path ([Buttari et al.](https://arxiv.org/pdf/0709.1272)). This became PLASMA.
- **2009, StarPU.** Augonnet, Thibault, Namyst and Wacrenier defined a task that "can be executed on a core or offloaded onto accelerators asynchronously", a data library with "a software MSI caching protocol to minimize the number of transfers", and HEFT scheduling with history-based models. Double-precision LU on 3 CPU cores plus one GPU reached 79.5 GFLOP/s against 61.0 for the GPU alone and 17.4 for the cores alone, slightly *more* than the sum (they report 101.3% efficiency, because the scheduler gave each processor the kernels it was best at) ([StarPU, Euro-Par 2009 / CCPE](https://www.par.univie.ac.at/project/peppher/publications/Published/ccpe10.pdf)).
- **2010-2012, DAGuE and DPLASMA.** ICL's DAGuE (renamed PaRSEC) represented the DAG as "a concise parameterized representation" and scheduled it "without unrolling the JDF in memory". On Kraken (Cray XT5, up to ~3,500 cores in the plotted runs), DPLASMA's Cholesky, LU and QR were "nearly identical to Cray's LibSci in a weak scaling context" ([DPLASMA paper](https://www.netlib.org/utk/people/JackDongarra-20130-07-11/PAPERS/dplasmapdsec.pdf)); see also [DAGuE, Parallel Computing 2012](https://icl.utk.edu/users/herault/papers/022%20-%20DAGuE%20-%20A%20generic%20distributed%20DAG%20engine%20for%20High%20Per-%20formance%20Computing%20-%20Parallel%20Computing%20(2012).pdf).
- **2013-2019, standards.** OpenMP task dependencies made STF portable; PLASMA's rewrite on them appeared in TOMS in 2019 ([Dongarra et al.](https://impact.ornl.gov/en/publications/plasma-parallel-linear-algebra-software-for-multicore-using-openm/)). Inria's Chameleon kept one C code base over three runtimes ([Thibault, NumPEx](https://dept-info.labri.fr/~thibault/NumPEx-GPU/12-08-fp2_linear_algebra_starpu.pdf)).
- **2016-2023, the Exascale Computing Project.** SLATE moved from a static state transition table, to the QUARK DAG runtime, to OpenMP dependencies, learning that "Static state tables are hard" and full DAGs are costly ([YarKhan 2023](https://icl.utk.edu/workshops/scheduling23/slides/sched23/YarKhan-202305-SLATE-Scheduling-Workshop-YarKhan-final.pdf)). On 16 Summit nodes (96 V100s) SLATE's Cholesky reached 77% of the CPU+GPU peak. PaRSEC gained support for NVIDIA, AMD and Intel GPUs ([Bouteiller et al., IJHPCA 2024](https://icl.utk.edu/node/1847)).

## ***How It Works***
---
*All three runtimes do the same four jobs: discover ready tasks, pick a processor, move tiles there, and launch the kernel on a CPU thread or GPU stream. They differ in how they learn the graph and how much they trust models versus locality.*

```mermaid
flowchart LR
    subgraph App["Algorithm (Cholesky, LU, QR)"]
        L["Tile loop or task-class rules"]
    end
    subgraph RT["Runtime"]
        D["Dependency tracking<br/>(per-tile versions)"]
        S["Scheduler<br/>(priority, HEFT, stealing)"]
        M["Data manager<br/>(tile copies, eviction, prefetch)"]
    end
    subgraph HW["Workers"]
        C["CPU cores<br/>(MKL, OpenBLAS)"]
        G["GPU streams<br/>(cuBLAS, rocBLAS)"]
        N["MPI / network"]
    end
    L --> D --> S
    S --> M
    M --> C
    M --> G
    M --> N
    C --> D
    G --> D
```

### StarPU - Sequential Task Flow with Performance Models

A StarPU **codelet** lists one kernel's implementations; a **data handle** registers a tile; `starpu_task_insert` submits a task with access modes:

```c
struct starpu_codelet gemm_cl = {
    .cpu_funcs  = { gemm_cpu },        // calls MKL/OpenBLAS dgemm
    .cuda_funcs = { gemm_cuda },       // calls cublasDgemm on StarPU's stream
    .nbuffers   = 3,
    .modes      = { STARPU_R, STARPU_R, STARPU_RW },
    .model      = &gemm_model          // history-based timing model
};

starpu_task_insert(&gemm_cl,
    STARPU_R,  h[m][k], STARPU_R, h[n][k], STARPU_RW, h[m][n],
    STARPU_PRIORITY, prio, 0);
```

- **`cpu_funcs` / `cuda_funcs`:** the same task can run on either; the scheduler picks.
- **`modes`:** read, read, read-write. StarPU derives every dependency from these and the submission order.
- **`model`:** StarPU records how long this codelet took on each worker for each data size, so `dmda` can predict the next one.
- **`starpu_task_insert`:** returns immediately; the task runs once its tiles are ready. `STARPU_PRIORITY` is how a library pushes panel tasks ahead.

StarPU then keeps tiles coherent across CPU and GPU memories with an MSI-style protocol: a tile can have read-only copies on several devices, and a write invalidates the others ([StarPU CCPE](https://www.par.univie.ac.at/project/peppher/publications/Published/ccpe10.pdf)). Its scheduling policies range from simple to model-based:

| Policy | What it does |
|---|---|
| `eager` | One central queue; any idle worker takes the next task |
| `lws` (default) | Per-worker queues; idle workers steal from neighbours; respects priorities |
| `dm` | HEFT-like: place where predicted termination time is minimal |
| `dmda` | `dm` plus data-transfer time |
| `dmdas` | `dmda`, with per-worker queues sorted by priority |

(Descriptions from the [StarPU scheduling chapter](https://git.microlab.ntua.gr/exa2pro/starpu-max/raw/fd8f48d684931a5016d941b7a761b75fd67eb992/doc/doxygen/chapters/320_scheduling.doxy).) For dense linear algebra with GPUs, `dmdas` is the usual choice in Chameleon-style codes because it combines transfer awareness with the priorities that implement look-ahead.

### PaRSEC and DPLASMA - Parameterized Task Graphs

PaRSEC's PTG says, for each task class, *which instances exist*, *which node owns each*, and *where each input comes from and output goes*, as formulas. A simplified version of the `GEMM` class in DPLASMA's lower Cholesky looks like:

```text
GEMM(m, n, k)
  k = 0 .. NT-3
  m = k+2 .. NT-1
  n = k+1 .. m-1
  : A(m, n)                                   // run where tile (m,n) lives
  READ A <- C TRSM(m, k)
  READ B <- C TRSM(n, k)
  RW   C <- (k == 0) ? A(m, n) : C GEMM(m, n, k-1)
         -> (n == k+1) ? C TRSM(m, n) : C GEMM(m, n, k+1)
BODY [type=CUDA]  cublasDgemm(...)  END
BODY              dgemm(...)        END
```

- **Execution space:** the three ranges list every `GEMM(m, n, k)` instance without storing them.
- **`: A(m, n)`:** owner-computes; the task runs on the process that owns tile $(m, n)$, which fixes inter-node placement.
- **Arrows:** `<-` says where an input comes from (a predecessor task or memory), `->` where the output goes. Given `(m, n, k)`, any process can compute both, so no process ever holds the whole DAG.
- **Two bodies:** PaRSEC chooses the CUDA or CPU body at run time, moving tiles to the GPU and back automatically.

Because successors are computed, not stored, PTG scales to graphs far too large to unroll; PaRSEC's DTD interface offers STF for codes that do not fit this mould ([PaRSEC SC23](https://performance.netlib.org/files/print/2023/parsec-sc23.pdf)). On each node, PaRSEC runs one thread per core, each with local queues and work stealing ([ICL overview](https://icl.utk.edu/parsec/overview/)). GPU tasks are handed to device managers that stage tiles in and out; since 2020 PaRSEC generates host-to-device and device-to-host copies automatically, tracks several versions of a tile, and evicts tiles when the problem exceeds GPU memory. PaRSEC 4.0.2411 added a `device_load_balance_skew` parameter to tune how work splits across several GPUs, and `device_load_balance_allow_cpu` to let CPUs share GPU-eligible work ([releases](https://science.ecosyste.ms/projects/24418/releases)).

### SLATE - OpenMP Tasks Inside, MPI Between

SLATE deliberately uses coarser tasks. A matrix is a "loose" collection of tiles mapped from $(i, j, \text{device})$ to storage, 2D block-cyclic by default, with placeholders for remote tiles. Each step becomes a few **aggregated** tasks (panel, look-ahead columns, trailing update) scheduled by OpenMP dependencies, which "Results in O(n/nb) dependency task graph" instead of $O(n_t^3)$ tasks. Inside an aggregated task, independent tile operations run as nested OpenMP tasks on CPUs or as one **batched BLAS** call on each GPU, and SLATE itself (not the runtime) moves tiles between nodes with MPI multicasts ([YarKhan 2023](https://icl.utk.edu/workshops/scheduling23/slides/sched23/YarKhan-202305-SLATE-Scheduling-Workshop-YarKhan-final.pdf)).

This is a middle road: the runtime sees a small graph (low overhead, no per-tile scheduling decisions), and the GPU sees large batched kernels (good efficiency, see [[Batched Small-Matrix Linear Algebra]]). The cost is less flexibility; SLATE cannot shift individual tiles between CPU and GPU the way StarPU can. Later SLATE work parallelized its once-sequential communication tasks and switched to GPU device-to-device MPI ([IJHPCA 2025](https://www.osti.gov/pages/biblio/2479010-evolution-slate-linear-algebra-library)).

### Look-Ahead as a Scheduling Policy

In MAGMA or HPL, look-ahead is code: update the next panel's columns first, start the CPU panel, then update the rest. In a DAG runtime the same behaviour comes from two ingredients:

1. **The DAG already allows it.** `POTRF(k+1)` depends only on `SYRK(k+1, k)`, not on the whole step-$k$ update. Once that one task finishes, the next panel is ready even though thousands of step-$k$ `GEMM`s are still queued.
2. **Priorities make it happen.** Without priorities a FIFO scheduler would run those `GEMM`s first and the panel would wait. Libraries give tasks near the critical path higher priority, as PLASMA did from the start ([Buttari et al.](https://arxiv.org/pdf/0709.1272)); in StarPU this is `STARPU_PRIORITY` with a priority-aware policy such as `dmdas` or `lws`.

```mermaid
sequenceDiagram
    participant CPU as CPU worker
    participant GPU as GPU worker
    Note over CPU,GPU: Step k
    GPU->>GPU: SYRK(k+1,k) (high priority)
    GPU-->>CPU: tile (k+1,k+1)
    CPU->>CPU: POTRF(k+1) (critical path)
    GPU->>GPU: GEMMs of step k (low priority)
    CPU-->>GPU: L(k+1,k+1)
    GPU->>GPU: TRSMs of step k+1 overlap the tail of step k
```

The depth of look-ahead is no longer a fixed number: it is however far ahead the priorities and available parallelism let the schedule run. SLATE writes look-ahead explicitly, splitting each step into panel, look-ahead and trailing-update tasks, because its aggregated tasks are too coarse for priorities alone to reorder ([YarKhan 2023](https://icl.utk.edu/workshops/scheduling23/slides/sched23/YarKhan-202305-SLATE-Scheduling-Workshop-YarKhan-final.pdf)).

### Data Movement and GPU Memory

Every runtime treats GPU memory as a cache of tiles:

- **Coherence.** A tile may exist on the host and several GPUs; writes invalidate other copies (StarPU's MSI protocol; PaRSEC's multi-version tracking).
- **Prefetch.** Once a task is placed, its inputs can start moving before it is ready. StarPU 1.4 added a "task prefetch level, to improve retaining data in accelerators so we can make prefetch more aggressive" ([ChangeLog](https://git.microlab.ntua.gr/exa2pro/starpu-max/raw/fpga/ChangeLog)).
- **Eviction.** When the working set exceeds GPU memory, the runtime evicts tiles, ideally ones not needed soon. This is how task runtimes handle matrices larger than the GPU, an "out-of-core" mode hand-written codes rarely offer.
- **Pinned host memory and GPUDirect.** Chameleon's guidance: pinning host memory roughly doubles host-to-device speed, and GPUDirect makes device-to-device transfers up to about 10× faster ([Thibault, NumPEx](https://dept-info.labri.fr/~thibault/NumPEx-GPU/12-08-fp2_linear_algebra_starpu.pdf); see [[GPUDirect RDMA and Storage]]).
- **Streams.** Each GPU worker issues kernels and copies on CUDA or HIP streams so that transfers of the next task overlap the current kernel ([[Streams, Events and Async Execution]]).

### Granularity - The Central Tension

| Want | Pushes tiles | Because |
|---|---|---|
| GPU efficiency | Bigger | A 256 or 512 tile `GEMM` cannot fill an H100's 132 SMs |
| Low runtime overhead | Bigger | Overhead per task is fixed at a few µs |
| CPU usefulness | Smaller | A core takes hundreds of ms on a 2048 `GEMM`, blocking the tile |
| Parallelism and load balance | Smaller | More tasks keep more workers busy and shorten the tail |
| Less PCIe traffic per flop | Bigger | Intensity of a tile `GEMM` is $b/16$ flop/byte |

Three answers are in use:

1. **Pick for the GPU and mostly ignore the CPU.** Large tiles (≈2000), CPUs only for panels and communication. This is what most GPU runs end up doing.
2. **Aggregate.** SLATE's coarse tasks plus batched kernels.
3. **Hierarchical (recursive) tasks.** StarPU's research branch lets a task be split into subtasks on demand: big for a GPU, partitioned for CPUs, with partition and unpartition tasks inserted automatically ([Faverge 2023](https://icl.utk.edu/newsletter/presentations/2023/mathieu-faverge-programming-het-2023-03-24.pdf)). DPLASMA's "recursive DAG instantiation (heterogeneous tile sizes)" is the PaRSEC analogue ([PaRSEC SC23](https://performance.netlib.org/files/print/2023/parsec-sc23.pdf)).

### The Runtimes Side by Side

| | StarPU (+ Chameleon) | PaRSEC (+ DPLASMA) | SLATE | OpenMP tasks (PLASMA) | Legion (+ Legate) |
|---|---|---|---|---|---|
| Graph | STF, unrolled | PTG symbolic, or DTD | OpenMP `depend`, aggregated | STF, unrolled | Regions + privileges |
| Placement | `dmda` models, priorities, stealing | Owner-computes across nodes; stealing and GPU load balancing within | Owner-computes, 2D block-cyclic | OpenMP runtime | User-written mapper |
| Distributed | StarPU-MPI | Native | MPI by the library | No | Native |
| GPUs | CUDA, HIP (as used by Chameleon) | CUDA, HIP, Level Zero (exp.) | CUDA, HIP, oneAPI | None (multicore) | CUDA (via Realm) |
| Dense LA coverage | Chameleon: GEMM, POTRF, GETRF, GEQRF/GELQF, GELS ... | Cholesky, LU, QR/LQ, Level 3 BLAS, band reduction (proto) | ScaLAPACK-like, incl. eigen, SVD, polar | Multicore LAPACK subset | Through Legate libraries (not covered here) |

Coverage from [Thibault, NumPEx](https://dept-info.labri.fr/~thibault/NumPEx-GPU/12-08-fp2_linear_algebra_starpu.pdf), [PaRSEC SC23](https://performance.netlib.org/files/print/2023/parsec-sc23.pdf), [SLATE SC25](https://icl.utk.edu/files/print//slate-sc25.pdf), [YarKhan 2023](https://icl.utk.edu/workshops/scheduling23/slides/sched23/YarKhan-202305-SLATE-Scheduling-Workshop-YarKhan-final.pdf) and [Legion](https://legion.stanford.edu/overview).

## ***Where It Is Now***
---
*As of late November 2026, task runtimes own the largest mixed-precision dense factorizations in science, and SLATE is the portable ScaLAPACK successor on DOE machines. Single-GPU vendor solvers and HPL records still use hand-written static schedules, and new work questions whether dynamic scheduling is worth its overhead on fixed graphs.*

- **Exascale mixed-precision Cholesky (2024).** The climate-emulator paper credited with the 2024 Gordon Bell Prize for climate modelling on ICL's PaRSEC flyer ([PaRSEC SC25](https://icl.utk.edu/files/print//parsec-sc25.pdf)) runs tile Cholesky on PaRSEC with per-tile precision (for example FP64 on a band around the diagonal and FP16 elsewhere). It reports **0.976 EFlop/s on 9,025 Frontier nodes (36,100 MI250X)**, 0.739 EFlop/s on 1,936 Alps Grace Hopper nodes, 0.243 on 4,096 Leonardo A100s and 0.375 on 18,432 Summit V100s ([Abdulah et al.](https://arxiv.org/pdf/2408.04440)). A dynamic runtime is what lets tiles of different precisions, and therefore very different costs, share one schedule. Mixed precision itself is covered in [[Mixed-Precision Iterative Refinement and HPL-MxP]], and per-tile precision maps and tile low-rank compression in [[Tile Low-Rank and Mixed-Precision Tile Cholesky]].
- **PaRSEC 4.0.2411.** Added ROCm/HIP device support, experimental Intel Level Zero support, DTD with CUDA, and multi-GPU load-balance controls; it also removed the recursive device for now ([releases](https://science.ecosyste.ms/projects/24418/releases)). The ECP retrospective reports support for NVIDIA, AMD and Intel GPUs ([IJHPCA 2024](https://icl.utk.edu/node/1847)).
- **SLATE.** The 2025 IJHPCA retrospective describes a full tile-consistency protocol, GPU device-to-device MPI, CALU and random butterfly transforms, nonuniform tiles and one code base for AMD, Intel and NVIDIA GPUs ([OSTI](https://www.osti.gov/pages/biblio/2479010-evolution-slate-linear-algebra-library)). Its SC25 material lists task-based polar decomposition on GPU machines ([SLATE SC25](https://icl.utk.edu/files/print//slate-sc25.pdf)).
- **StarPU and Chameleon.** StarPU is on its 1.4 series, with aggressive GPU prefetch, explicit eviction and NVML energy measurement ([ChangeLog](https://git.microlab.ntua.gr/exa2pro/starpu-max/raw/fpga/ChangeLog)); hierarchical tasks remain the main research direction. Chameleon lists compression, mixed precision and a Python interface as in development ([Thibault, NumPEx](https://dept-info.labri.fr/~thibault/NumPEx-GPU/12-08-fp2_linear_algebra_starpu.pdf)).
- **Cross-vendor single nodes.** ORNL's MatRIS (2024) runs tiled Cholesky over the IRIS task runtime on a node with both NVIDIA and AMD GPUs, "competitive" with cuSOLVERMg ([WAMTA 2024](https://impact.ornl.gov/en/publications/matris-addressing-thechallenges-forportability-andheterogeneity-u/)).
- **The static-planning challenge (Nov 2026).** HeteroTask plans a fixed DAG offline (PEFT, a HEFT variant), calibrates overhead terms, then executes the plan with MPI; on A100 nodes it cut completion time by 19.7-72.1% versus StarPU's `dmda`, `eager` and `heft` modes. The workloads were small fixed DAGs (21-52 tasks) rather than tile factorizations, and only single runs were reported ([Tian et al.](https://arxiv.org/pdf/2611.10055)). A companion 2026 study gives the rule of thumb: dynamic scheduling pays when $G = T_{\text{kernel}}/T_{\text{overhead}} > 10$, and $G$ falls as you strong-scale ([Anvari and Kaeli](https://arxiv.org/pdf/2602.20561)).
- **What still does not use them.** cuSOLVER and rocSOLVER expose LAPACK-style calls with their own internal schedules rather than a general task runtime (my reading of their APIs); record HPL runs on Aurora still used static look-ahead of depth 1 ([[Dense LU and Cholesky Factorization on GPUs#Where It Is Now|Dense LU and Cholesky]]). Task runtimes win where the graph is irregular (mixed precision, low-rank tiles as in [[Tile Low-Rank and Mixed-Precision Tile Cholesky]], many GPUs and CPUs, out-of-core), not on a single square factorization on one GPU.

## ***Trade-offs & Open Problems***
---
*Runtimes buy portability and adaptivity with overhead and with less control over the exact kernel sequence. On today's GPUs the overhead is no longer negligible, and several old assumptions (CPUs are worth using, tiles are uniform) are wearing thin.*

| Choice | Gains | Costs |
|---|---|---|
| Dynamic DAG runtime | Adapts to heterogeneity, noise, irregular tiles; look-ahead for free; one code for many machines | µs-scale overhead per task; scheduling decisions hard to reproduce; harder to profile |
| Static hand schedule (MAGMA, HPL, cuSOLVER) | Minimal overhead; every stream and copy tuned | Rewritten per algorithm and machine; brittle as GPU/CPU ratio shifts |
| STF (StarPU, OpenMP) | Easy to write | One submitting thread unrolls the DAG; submission can bottleneck large graphs |
| PTG (PaRSEC) | Scales to huge graphs; no unrolling | Analytic dataflow is hard to write and debug |
| Aggregated tasks (SLATE) | Small graph, big batched GPU kernels | Coarse load balance; explicit look-ahead and communication code |
| Using CPUs too | A few % more flops, panels on low-latency cores | Big GPU tiles are too large for cores; more transfers |

Open problems:

- **Overhead versus GPU speed.** Each GPU generation shortens a tile `GEMM` while runtime overheads stay at µs. Ideas: bigger or hierarchical tasks, batching ready tasks into one kernel, launching subgraphs as [[CUDA Graphs]], or moving the scheduler onto the GPU itself ([[GPU-Resident Task Schedulers]], [[Persistent Kernels and Stream-K]], [[Megakernels]]).
- **Are CPUs worth scheduling?** The 2009 result that CPU+GPU exceeded the sum of parts came from a 3-core, one-GPU machine. On an H100 node the CPUs offer a few percent of the FP64 rate, so most GPU runs keep CPUs for panels, MPI and runtime work only. Superchips with coherent NVLink-C2C may bring them back for panels ([[Coherent CPU-GPU Superchips]]).
- **Static plans for fixed graphs.** If the DAG is known ahead (one factorization, fixed size), an offline plan can beat online heuristics, as HeteroTask suggests; but it loses the adaptivity that mixed-precision and low-rank tiles need.
- **Performance models that age.** `dmda` relies on calibrated kernel timings; clock throttling, MIG partitions or another job on the node make them wrong ([[GPU Power, Thermals and Power Smoothing]], [[MIG and MPS - Sharing a GPU]]).
- **Reproducibility.** Dynamic order changes the order of floating-point updates in some algorithms (reductions, pivot choices in tournament schemes) and makes runs non-repeatable ([[Reproducible Floating-Point Summation]]).
- **Fault tolerance.** At exascale a node may fail mid-factorization; DAG runtimes can in principle re-run lost tasks, and checksum methods are an alternative ([[Algorithm-Based Fault Tolerance]]).
- **Two-sided factorizations.** Reduction to band and tridiagonal form has narrow, memory-bound phases that DAGs do not fix by themselves; DPLASMA lists eigenvalue and SVD support as planned ([PaRSEC SC23](https://performance.netlib.org/files/print/2023/parsec-sc23.pdf); see [[Dense QR and Eigensolvers on GPUs]]).

## ***Resources***
---
*Start with Buttari et al. for why tiles and DAGs, then the StarPU and DPLASMA papers for the two main runtime designs, then the SLATE and PaRSEC ECP retrospectives for what changed on GPUs.*

**Foundations and history**
- [A Class of Parallel Tiled Linear Algebra Algorithms for Multicore Architectures](https://arxiv.org/pdf/0709.1272), Buttari, Langou, Kurzak, Dongarra (Parallel Computing, 2009).
- [StarPU: A Unified Platform for Task Scheduling on Heterogeneous Multicore Architectures](https://www.par.univie.ac.at/project/peppher/publications/Published/ccpe10.pdf), Augonnet, Thibault, Namyst, Wacrenier (Euro-Par 2009; CCPE).
- [Flexible Development of Dense Linear Algebra Algorithms on Massively Parallel Architectures with DPLASMA](https://www.netlib.org/utk/people/JackDongarra-20130-07-11/PAPERS/dplasmapdsec.pdf), Bosilca et al., 2011.
- [DAGuE: A Generic Distributed DAG Engine for High Performance Computing](https://icl.utk.edu/users/herault/papers/022%20-%20DAGuE%20-%20A%20generic%20distributed%20DAG%20engine%20for%20High%20Per-%20formance%20Computing%20-%20Parallel%20Computing%20(2012).pdf), Bosilca et al., Parallel Computing 2012.
- [Performance-Effective and Low-Complexity Task Scheduling for Heterogeneous Computing](https://experts.arizona.edu/en/publications/performance-effective-and-low-complexity-task-scheduling-for-hete/), Topcuoglu, Hariri, Wu, TPDS 2002 (HEFT).
- [PLASMA: Parallel Linear Algebra Software for Multicore Using OpenMP](https://impact.ornl.gov/en/publications/plasma-parallel-linear-algebra-software-for-multicore-using-openm/), Dongarra et al., TOMS 2019.
- [Legion overview](https://legion.stanford.edu/overview), Stanford.

**Runtimes and libraries**
- [StarPU scheduling policies](https://git.microlab.ntua.gr/exa2pro/starpu-max/raw/fd8f48d684931a5016d941b7a761b75fd67eb992/doc/doxygen/chapters/320_scheduling.doxy) and [ChangeLog](https://git.microlab.ntua.gr/exa2pro/starpu-max/raw/fpga/ChangeLog) (mirror of StarPU's doc sources).
- [Linear algebra with StarPU (Chameleon)](https://dept-info.labri.fr/~thibault/NumPEx-GPU/12-08-fp2_linear_algebra_starpu.pdf), Samuel Thibault, NumPEx GPU school.
- [PaRSEC SC23 flyer](https://performance.netlib.org/files/print/2023/parsec-sc23.pdf), [PaRSEC SC25 flyer](https://icl.utk.edu/files/print//parsec-sc25.pdf), [PaRSEC overview](https://icl.utk.edu/parsec/overview/), [PaRSEC releases](https://science.ecosyste.ms/projects/24418/releases).
- [PaRSEC: Scalability, Flexibility, and Hybrid Architecture Support for Task-Based Applications in ECP](https://icl.utk.edu/node/1847), Bouteiller, Herault, Cao, Schuchart, Bosilca, IJHPCA 2024.
- [SLATE scheduling talk](https://icl.utk.edu/workshops/scheduling23/slides/sched23/YarKhan-202305-SLATE-Scheduling-Workshop-YarKhan-final.pdf), Asim YarKhan, 2023.
- [Evolution of the SLATE Linear Algebra Library](https://www.osti.gov/pages/biblio/2479010-evolution-slate-linear-algebra-library), IJHPCA 39(1), 2025; [SLATE SC25 flyer](https://icl.utk.edu/files/print//slate-sc25.pdf).
- [Programming heterogeneous architectures with hierarchical tasks](https://icl.utk.edu/newsletter/presentations/2023/mathieu-faverge-programming-het-2023-03-24.pdf), Mathieu Faverge, 2023.

**Where it is now**
- [Boosting Earth System Model Outputs and Saving PetaBytes in Their Storage Using Exascale Climate Emulators](https://arxiv.org/pdf/2408.04440), Abdulah et al., SC24.
- [MatRIS: tasking for portable Cholesky](https://impact.ornl.gov/en/publications/matris-addressing-thechallenges-forportability-andheterogeneity-u/), Monil et al., WAMTA 2024.
- [HeteroTask: Multi-Variant Task Scheduling and Execution on Distributed Heterogeneous Clusters](https://arxiv.org/pdf/2611.10055), Tian et al., 2026.
- [A Granularity Characterization of Task Scheduling Effectiveness](https://arxiv.org/pdf/2602.20561), Anvari and Kaeli, 2026.
- [From Fork-Join to Asynchronous Tasks: Tiled Cholesky with OpenMP and HPX](https://arxiv.org/html/2606.11937v1), Strack, Van Craen, Pflüger, 2026.

**Hardware numbers**
- [NVIDIA H100](https://www.nvidia.com/en-us/data-center/h100/) (67 TFLOP/s FP64 tensor core, 3.35 TB/s HBM3, PCIe Gen5 128 GB/s on SXM).

## ***Related Notes***
---
*The factorization notes say what is being scheduled; the CUDA and multi-GPU notes cover the mechanisms the runtimes sit on.*

- [[Dense LU and Cholesky Factorization on GPUs]] — The algorithms these runtimes schedule, and the hand-written look-ahead they replace.
- [[Dense QR and Eigensolvers on GPUs]] — Tile QR and the two-sided reductions still mostly outside task runtimes.
- [[Batched Small-Matrix Linear Algebra]] — The batched kernels SLATE uses inside aggregated tasks.
- [[Mixed-Precision Iterative Refinement and HPL-MxP]] — Mixed precision, which per-tile precision in PaRSEC extends.
- [[Tile Low-Rank and Mixed-Precision Tile Cholesky]] — The per-tile precision and low-rank Cholesky that is these runtimes' biggest workload.
- [[cuBLAS and cuDNN]] — The tile kernels the GPU tasks call.
- [[Tiled Matrix Multiplication (GEMM)]] — Why the tile `GEMM` dominates.
- [[Roofline Model and Arithmetic Intensity]] — The $b/16$ flop/byte argument for tile size.
- [[Work Stealing and Dynamic Load Balancing]] — The stealing schedulers inside StarPU and PaRSEC, and on-GPU work queues.
- [[Streams, Events and Async Execution]] — How GPU workers overlap copies and kernels.
- [[CUDA Graphs]] — Static subgraphs that cut launch overhead.
- [[Persistent Kernels and Stream-K]] — Scheduling inside one kernel instead of a runtime.
- [[Megakernels]] — The on-GPU end of the same idea.
- [[Multi-GPU Communication - NVLink and NCCL]] — The links that set transfer costs.
- [[GPUDirect RDMA and Storage]] — Device-to-device tile transfers across nodes.
- [[Coherent CPU-GPU Superchips]] — NVLink-C2C, which makes CPU panels cheaper again.
- [[Unified Memory]] — The hardware-managed alternative to a runtime's tile cache.
- [[ROCm and HIP]] — The AMD backend PaRSEC, StarPU and SLATE support.
- [[Algorithm-Based Fault Tolerance]] — Checksum-based recovery for long factorizations.
- [[Reproducible Floating-Point Summation]] — Why dynamic order can change results.
- [[Profiling with Nsight Compute and Nsight Systems]] — Seeing what a runtime actually did on the GPU.
- [[GPU-Resident Task Schedulers]] — Moving the DAG scheduler itself onto the GPU.
