---
tags:
  - gpu-programming
  - libraries
  - tridiagonal
  - banded-matrices
  - cyclic-reduction
  - cusparse
  - cusolverdx
  - magma
  - linear-algebra
  - cuda
aliases:
  - Tridiagonal Solvers on GPUs
  - Banded Solvers on GPUs
  - Cyclic Reduction on GPUs
  - Parallel Cyclic Reduction
  - Thomas Algorithm on GPUs
  - Batched Band LU
status: complete
sources:
  - https://research.nvidia.com/sites/default/files/pubs/2010-01_Fast-Tridiagonal-Solvers/Zhang_Fast_2009.pdf
  - https://research.nvidia.com/publication/2011-09_hybrid-method-solving-tridiagonal-systems-gpu
  - https://sc12.supercomputing.org/schedule/event_detail.php-evid=pap208.html
  - https://people.maths.ox.ac.uk/gilesm/files/toms_16b.pdf
  - https://impact.ornl.gov/en/publications/cuthomasbatch-and-cuthomasvbatch-cuda-routines-to-compute-batch-o/
  - https://arxiv.org/pdf/1909.04539
  - https://arxiv.org/pdf/2101.06550
  - https://docs.nvidia.com/cuda/cusparse/contents.html
  - https://docs.nvidia.com/cuda/pdf/CUSPARSE_Library.pdf
  - https://rocm.docs.amd.com/projects/hipfort/en/latest/doxygen/html/interfacehipfort__hipsparse_1_1hipsparsesgtsvinterleavedbatch.html
  - https://docs.nvidia.com/cuda/cusolverdx/get_started/functions/gtsv.html
  - https://docs.nvidia.com/cuda/cusolverdx/release_notes.html
  - https://docs.nvidia.com/cuda/cusolverdx/api/execution_ops.html
  - https://www.csm.ornl.gov/srt/conferences/Scala/2023/paper_1.pdf
  - https://icl.utk.edu/magma/
  - https://pratikvn.github.io/about/cv/docs/doctorate/papers/2024-batched-banded.pdf
  - https://journals.sagepub.com/doi/10.1177/10943420251347460
  - https://spiral.imperial.ac.uk/server/api/core/bitstreams/a7891a6b-ed3a-4c0b-a64f-8eb96f0bace4/content
  - https://arxiv.org/pdf/2509.03015v3
  - https://arxiv.org/pdf/2512.09058
  - https://arxiv.org/pdf/1909.05423
  - https://docs.jax.dev/en/latest/_autosummary/jax.lax.linalg.tridiagonal_solve.html
created: 2026-11-29
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Thomas Algorithm|The Thomas Algorithm]]
    - [[#Worked Example - Thomas on a 4x4 System|Worked Example: Thomas on a 4x4 System]]
    - [[#Cyclic Reduction and Parallel Cyclic Reduction|Cyclic Reduction and Parallel Cyclic Reduction]]
    - [[#Steps vs Work|Steps vs Work]]
    - [[#Worked Example - Why a Batched Tridiagonal Solve Is Pure Bandwidth|Worked Example: Why a Batched Tridiagonal Solve Is Pure Bandwidth]]
    - [[#Banded Matrices and Band Storage|Banded Matrices and Band Storage]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Choosing a Strategy|Choosing a Strategy]]
    - [[#One Thread per System - Interleaved Thomas|One Thread per System: Interleaved Thomas]]
    - [[#The Unit-Stride Direction Problem|The Unit-Stride Direction Problem]]
    - [[#One Block per System - PCR in Shared Memory|One Block per System: PCR in Shared Memory]]
    - [[#Hybrids - CR plus PCR, Thomas plus PCR|Hybrids: CR plus PCR, Thomas plus PCR]]
    - [[#Few Huge Systems - Partitioning, SPIKE and Pivoting|Few Huge Systems: Partitioning, SPIKE and Pivoting]]
    - [[#Batched Band LU|Batched Band LU]]
    - [[#Libraries|Libraries]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A tridiagonal solve is a chain of dependencies that a serial CPU loop handles in $8n$ operations. On a GPU the trick is to find parallelism somewhere else: across many independent systems, or by spending extra arithmetic (cyclic reduction) to cut the chain into $\log_2 n$ steps.*

- **The matrix.** Each equation touches only its two neighbours: $a_i x_{i-1} + b_i x_i + c_i x_{i+1} = d_i$. These come from implicit time steps (ADI, Crank–Nicolson), compact finite differences, cubic splines and spectral Poisson solvers ([Zhang, Cohen & Owens 2010](https://research.nvidia.com/sites/default/files/pubs/2010-01_Fast-Tridiagonal-Solvers/Zhang_Fast_2009.pdf)). Banded matrices generalize this to $k_l$ sub- and $k_u$ superdiagonals.
- **Three ways to go parallel.**
    1. **Many systems:** one thread runs the serial **Thomas** algorithm on one system, with an *interleaved* layout so a warp's loads coalesce. This is cuThomasBatch, now cuSPARSE `gtsvInterleavedBatch` ([Valero-Lara et al. 2018](https://impact.ornl.gov/en/publications/cuthomasbatch-and-cuthomasvbatch-cuda-routines-to-compute-batch-o/), [Gloster et al. 2019](https://arxiv.org/pdf/1909.04539)).
    2. **Medium systems:** one thread block per system runs **cyclic reduction (CR)** or **parallel cyclic reduction (PCR)** in [[Shared Memory and Bank Conflicts|shared memory]]; hybrids such as CR+PCR or Thomas+PCR beat both parents ([Zhang et al.](https://research.nvidia.com/sites/default/files/pubs/2010-01_Fast-Tridiagonal-Solvers/Zhang_Fast_2009.pdf), [Laszlo, Giles & Appleyard 2016](https://people.maths.ox.ac.uk/gilesm/files/toms_16b.pdf)).
    3. **A few huge systems:** partition the matrix (SPIKE, PDD), solve pieces independently, then solve a small reduced system ([Chang et al., SC12](https://sc12.supercomputing.org/schedule/event_detail.php-evid=pap208.html), [Akkurt et al. 2025](https://spiral.imperial.ac.uk/server/api/core/bitstreams/a7891a6b-ed3a-4c0b-a64f-8eb96f0bace4/content)).
- **It is all bandwidth.** Thomas does about 8 flops per unknown on at least 40 bytes in FP64. Even a perfect kernel runs at about 1% of an H100's FP64 peak; the goal is to touch memory as few times as possible.
- **Banded.** No vendor library offered batched band LU with pivoting until MAGMA's 2023 sliding-window kernels ([Abdelfattah et al., ScalAH'23](https://www.csm.ornl.gov/srt/conferences/Scala/2023/paper_1.pdf)); Ginkgo added batched band and tridiagonal solvers soon after ([Nayak, Aggarwal & Anzt](https://pratikvn.github.io/about/cv/docs/doctorate/papers/2024-batched-banded.pdf)).
- **Where it is now (Nov 2026).** cuSPARSE 13.5 (manual dated Nov 4, 2026) still ships the `gtsv2` family in its legacy chapter; cuSolverDx's in-kernel `GTSV_NO_PIVOT` (a PCR + Thomas hybrid, since 0.3.0) lets a solve live inside your own kernel; distributed and block-tridiagonal variants are the active research.

## ***The Problem***
---
*Tridiagonal systems are everywhere in scientific codes and are among the cheapest linear systems there are. The difficulty on a GPU is not the arithmetic but the shape: one long dependency chain per system.*

A tridiagonal matrix stores three diagonals: $a$ (below), $b$ (main), $c$ (above). With right-hand side $d$, row $i$ reads

$$a_i x_{i-1} + b_i x_i + c_i x_{i+1} = d_i, \qquad a_1 = c_n = 0.$$

Where they come from:

| Source | Why tridiagonal | Typical batch shape |
|---|---|---|
| ADI (alternating direction implicit) PDE steps | Each implicit sweep along one grid line couples only neighbours on that line | One system per grid line, so as many systems as there are lines |
| Compact (high-order) finite differences | The derivative stencil is implicit along each line | Same as ADI, solved every time step ([Akkurt et al.](https://spiral.imperial.ac.uk/server/api/core/bitstreams/a7891a6b-ed3a-4c0b-a64f-8eb96f0bace4/content)) |
| Spectral Poisson solvers | After FFTs in two directions, the third direction is a tridiagonal solve per wavenumber pair | $n_x n_y$ systems of $n_z$ unknowns, each with different diagonals ([PittPack](https://arxiv.org/pdf/1909.05423)); see [[FFT on GPUs]] |
| Cubic splines, depth-of-field blurs, shallow-water models, line relaxation in multigrid | One-dimensional coupling | Varies ([Zhang et al.](https://research.nvidia.com/sites/default/files/pubs/2010-01_Fast-Tridiagonal-Solvers/Zhang_Fast_2009.pdf)) |
| Optimal control and interior-point steps ([[Batched Interior-Point Methods on GPUs]]) | Block tridiagonal in time | Batches of small dense blocks ([BlockDSS](https://arxiv.org/pdf/2509.03015v3), [Cyqlone](https://arxiv.org/pdf/2512.09058)) |

The textbook solver, Gaussian elimination specialized to three diagonals (the **Thomas algorithm**), is a forward sweep then a backward sweep, each step needing the previous one. One system therefore offers almost no parallelism. Three situations call for different fixes:

- **Many independent systems** (ADI, compact schemes): parallelism is free across systems. The problem becomes memory layout.
- **Some hundreds of moderate systems**: not enough systems to fill a GPU with one per thread, so each system needs internal parallelism.
- **A few very large systems** (or one): the chain must be broken up, and pivoting for stability becomes the hard part.

**Banded matrices** add more diagonals: $k_l$ below and $k_u$ above. They appear in implicit plasma codes (XGC's velocity-space matrices have $k_l = k_u = 33$ and 992 rows, from a 31×32 velocity grid), in higher-order 1D discretizations and in pentadiagonal fourth-order problems ([Nayak et al.](https://pratikvn.github.io/about/cv/docs/doctorate/papers/2024-batched-banded.pdf), [Gloster et al.](https://arxiv.org/pdf/1909.04539)). Here the tool is band LU with partial pivoting, which on a GPU is mostly a batching and on-chip-memory problem.

## ***Foundations***
---
*Three algorithms cover nearly everything: Thomas (least work, fully serial), cyclic reduction (little extra work, $\approx 2\log_2 n$ steps) and parallel cyclic reduction (more work, $\log_2 n$ steps). Every GPU solver mixes them.*

### The Thomas Algorithm

Forward elimination turns the matrix upper-bidiagonal with a unit diagonal; back substitution reads off $x$.

$$c'_1 = \frac{c_1}{b_1},\quad d'_1 = \frac{d_1}{b_1},\qquad
c'_i = \frac{c_i}{b_i - a_i c'_{i-1}},\quad d'_i = \frac{d_i - a_i d'_{i-1}}{b_i - a_i c'_{i-1}}$$

$$x_n = d'_n,\qquad x_i = d'_i - c'_i\, x_{i+1}.$$

Plain reading: walking down, each row subtracts a multiple of the row above to kill its $a_i$, and is then scaled so its diagonal is 1. Walking up, each $x_i$ is its own right-hand side minus the effect of the unknown below it. The cost is about $8n$ operations and $2n$ dependent steps ([Zhang et al.](https://research.nvidia.com/sites/default/files/pubs/2010-01_Fast-Tridiagonal-Solvers/Zhang_Fast_2009.pdf)).

There is **no pivoting**. The algorithm is safe when the matrix is strictly diagonally dominant ($|b_i| > |a_i| + |c_i|$), which most diffusion and compact-scheme matrices are. For a general tridiagonal matrix it can divide by a tiny or zero pivot; hipSPARSE's documentation of the interleaved batched solver says plainly that Thomas "is the fastest but is not stable, while LU and QR are slower but are stable" ([hipSPARSE](https://rocm.docs.amd.com/projects/hipfort/en/latest/doxygen/html/interfacehipfort__hipsparse_1_1hipsparsesgtsvinterleavedbatch.html)).

### Worked Example - Thomas on a 4x4 System

Take the 1D Laplacian $\text{tridiag}(-1, 2, -1)$ with $d = (1, 0, 0, 1)$, whose solution is $x = (1, 1, 1, 1)$.

| $i$ | Denominator $b_i - a_i c'_{i-1}$ | $c'_i$ | $d'_i$ |
|---|---|---|---|
| 1 | $2$ | $-1/2$ | $1/2$ |
| 2 | $2 - (-1)(-\tfrac12) = 1.5$ | $-2/3$ | $(0 + \tfrac12)/1.5 = 1/3$ |
| 3 | $2 - (-1)(-\tfrac23) = 4/3$ | $-3/4$ | $(0 + \tfrac13)/\tfrac43 = 1/4$ |
| 4 | $2 - (-1)(-\tfrac34) = 5/4$ | (unused) | $(1 + \tfrac14)/\tfrac54 = 1$ |

Back substitution: $x_4 = 1$, $x_3 = \tfrac14 + \tfrac34 \cdot 1 = 1$, $x_2 = \tfrac13 + \tfrac23 = 1$, $x_1 = \tfrac12 + \tfrac12 = 1$. Note the denominators stay well above zero (2, 1.5, 1.33, 1.25) because the matrix is diagonally dominant; that is the stability argument in miniature.

### Cyclic Reduction and Parallel Cyclic Reduction

**Cyclic reduction** (Hockney, 1965) eliminates every odd-numbered unknown from the even-numbered equations at once. Using equations $i-1$ and $i+1$ to remove $x_{i-1}$ and $x_{i+1}$ from equation $i$:

$$k_1 = \frac{a_i}{b_{i-1}},\quad k_2 = \frac{c_i}{b_{i+1}}$$

$$a'_i = -a_{i-1}k_1,\quad b'_i = b_i - c_{i-1}k_1 - a_{i+1}k_2,\quad c'_i = -c_{i+1}k_2,\quad d'_i = d_i - d_{i-1}k_1 - d_{i+1}k_2$$

([Zhang et al.](https://research.nvidia.com/sites/default/files/pubs/2010-01_Fast-Tridiagonal-Solvers/Zhang_Fast_2009.pdf)). Plain reading: equation $i$ now couples $x_{i-2}$, $x_i$, $x_{i+2}$, so the even equations form a tridiagonal system half the size. Repeat until one or two unknowns are left (**forward reduction**), solve those, then walk back up filling in the odd unknowns from their already-known neighbours (**back substitution**). Every update within a level is independent, so a level is one parallel step.

**Parallel cyclic reduction** (Hockney & Jesshope, 1981) applies the same update to *every* equation at each step, not just the even ones. One system of size $n$ becomes two independent systems of size $n/2$ (odds and evens), then four of $n/4$, and after $\log_2 n$ steps every equation stands alone and $x_i = d_i / b_i$. No back substitution is needed. **Recursive doubling** (Stone, 1973) instead writes the recurrence as a product of $2\times2$ or $3\times3$ matrices and evaluates it with a [[Parallel Reduction and Scan|scan]] ([Zhang et al.](https://research.nvidia.com/sites/default/files/pubs/2010-01_Fast-Tridiagonal-Solvers/Zhang_Fast_2009.pdf)).

### Steps vs Work

The trade is classic parallel-algorithm design: fewer steps cost more total work.

| Algorithm | Operations | Parallel steps | Notes ([Zhang et al.](https://research.nvidia.com/sites/default/files/pubs/2010-01_Fast-Tridiagonal-Solvers/Zhang_Fast_2009.pdf)) |
|---|---|---|---|
| Thomas | $8n$ | $2n$ | Least work, no parallelism within a system |
| CR | $17n$ | $2\log_2 n - 1$ | Work-efficient; active threads halve every step; stride doubles so shared-memory bank conflicts grow |
| PCR | $12\,n\log_2 n$ | $\log_2 n$ | All threads busy every step; no bank conflicts; $\log_2 n$ times more work |
| Recursive doubling | $20\,n\log_2 n$ | $\log_2 n + 2$ | Scan form; most work |
| CR + PCR hybrid | between | $2\log_2 n - \log_2 m - 1$ | CR shrinks to size $m$, PCR solves that, CR substitutes back |

For $n = 512$: Thomas needs 1,024 dependent steps, CR 17, PCR 9. PCR does $12 \times 9 = 108$ operations per unknown against Thomas's 8, a 13.5× work premium for a 114× cut in steps.

### Worked Example - Why a Batched Tridiagonal Solve Is Pure Bandwidth

Take an ADI sweep on a $4096 \times 4096$ grid: 4,096 systems of 4,096 unknowns, $N = 16{,}777{,}216$ unknowns, FP64, on an H100 SXM (3.35 TB/s HBM, about 34 TFLOPS FP64 on the CUDA cores; [NVIDIA](https://www.nvidia.com/en-us/data-center/h100/)).

- **Minimum traffic.** Read $a, b, c, d$ and write $x$: 5 words, 40 bytes per unknown, so $16.8\text{M} \times 40 = 0.67$ GB, or **0.20 ms** at full bandwidth.
- **Thomas from global memory.** The forward sweep also writes $c'$ and $d'$, and the backward sweep reads them back: 9 words, 72 bytes per unknown, 1.21 GB, **0.36 ms**.
- **Flops.** $8N = 134$ MFLOP. In 0.36 ms that is about 0.37 TFLOPS, roughly 1.1% of FP64 peak. Arithmetic intensity is $8/72 \approx 0.11$ flop/byte against a ridge point near 10 ([[Roofline Model and Arithmetic Intensity]]).
- **What PCR costs on chip.** If one system fits in [[Shared Memory and Bank Conflicts|shared memory]] (4 arrays × 4,096 × 8 B = 128 KB, under Hopper's 228 KB per SM), PCR's $12 \log_2 4096 = 144$ operations per unknown over 40 bytes gives $3.6$ flop/byte: still below the ridge. On a modern GPU, the extra arithmetic of PCR is nearly free *if* the data stays on chip; the real cost is that only one or two such blocks fit per SM.

The lesson that every GPU paper repeats: count bytes, not flops. Thomas wins when the batch is large enough to saturate bandwidth, and parallel variants win when they keep the system on chip or when there are too few systems to fill the machine.

### Banded Matrices and Band Storage

A band matrix with $k_l$ sub- and $k_u$ superdiagonals is stored LAPACK-style as a dense array of diagonals. Partial pivoting can push fill-in $k_l$ further above the diagonal, so solvers allocate $2k_l + k_u + 1$ rows of length $n$ ([Nayak et al.](https://pratikvn.github.io/about/cv/docs/doctorate/papers/2024-batched-banded.pdf)).

Worked example: XGC's $k_l = k_u = 33$, $n = 992$ needs $2(33) + 33 + 1 = 100$ diagonals × 992 × 8 B $\approx 794$ KB per matrix. That does not fit in any GPU's shared memory, which is why batched band LU either streams the matrix through a window (MAGMA) or keeps it in global memory and caches only pivots (Ginkgo); see [[#Batched Band LU|Batched Band LU]].

## ***How We Got Here***
---
*The algorithms are from the vector-computer era; the GPU story is about mapping them onto shared memory, warps and batches, then adding the pivoting and band support that real applications need.*

```mermaid
timeline
    title Tridiagonal and banded solvers, from vector machines to GPUs
    1965 : Hockney introduces cyclic reduction for Poisson's equation
    1973 : Stone - recursive doubling
    1981 : Hockney and Jesshope - parallel cyclic reduction
    2010 : Zhang, Cohen, Owens - CR, PCR, RD and hybrids on a GTX 280 (PPoPP)
    2011 : Hybrid method chapter in GPU Computing Gems
    2012 : Chang et al. - SPIKE with diagonal pivoting (SC12)
    2016 : Laszlo, Giles, Appleyard - batch Thomas and warp-shuffle Thomas-PCR (ACM TOMS)
    2018 : cuThomasBatch - later shipped as cuSPARSE gtsvInterleavedBatch
    2023 : MAGMA batched band LU with pivoting (ScalAH'23)
    2024 : MAGMA 2.8.0 gbtrf/gbsv batched - Ginkgo batched band solvers
    2025 : DistD2-TDS distributed solver - BlockDSS block tridiagonal
```

- **Vector-machine roots.** Cyclic reduction came from Hockney's 1965 fast Poisson solver, PCR from Hockney and Jesshope's 1981 *Parallel Computers*, recursive doubling from Stone in 1973 (as cited by [Zhang et al.](https://research.nvidia.com/sites/default/files/pubs/2010-01_Fast-Tridiagonal-Solvers/Zhang_Fast_2009.pdf)).
- **First GPU solvers.** Kass et al. used CR for depth-of-field blurs and Sengupta et al. for real-time shallow water (cited in Zhang et al.).
- **2010: the systematic comparison.** Zhang, Cohen and Owens implemented all five solvers on a GTX 280, one system per block, for sizes from 64 systems of 64 unknowns to 512 of 512. They found CR's shared-memory stride doubling causes "more and more bank conflicts", and that a CR+PCR hybrid "takes 61% and 21% less time than CR and PCR respectively" at 512×512. Headline: "up to a 28x speedup over a sequential LAPACK solver" ([Zhang et al.](https://research.nvidia.com/sites/default/files/pubs/2010-01_Fast-Tridiagonal-Solvers/Zhang_Fast_2009.pdf)).
- **2011.** The *GPU Computing Gems* chapter combined a work-efficient and a step-efficient algorithm and reported 8× (single) and 2× (double) over an optimized multi-threaded CPU solver ([NVIDIA Research](https://research.nvidia.com/publication/2011-09_hybrid-method-solving-tridiagonal-systems-gpu)).
- **2012: stability.** Chang, Stratton, Kim and Hwu presented what they called the first numerically stable GPU tridiagonal solver: SPIKE partitioning with "a general 1-by-1 or 2-by-2 diagonal pivoting algorithm" per block, quality comparable to MKL and Matlab, and speed "comparable to the GPU tridiagonal solvers in existing packages like NVIDIA CUSPARSE" ([SC12](https://sc12.supercomputing.org/schedule/event_detail.php-evid=pap208.html)).
- **2016: batches done right.** Laszlo, Giles and Appleyard showed that for batches the work-optimal Thomas algorithm wins once memory access is fixed, beating cuSPARSE `gtsvStridedBatch` by 2.5 to 3.1× with shared-memory transposition on a K40m ([ACM TOMS](https://people.maths.ox.ac.uk/gilesm/files/toms_16b.pdf)).
- **2018: interleaved batches.** Valero-Lara et al.'s cuThomasBatch, one thread per system with interleaved storage, was "up to 5× (in double precision) and 6× (in single precision) faster" than `gtsvStridedBatch` on a P100 ([CCPE 2018](https://impact.ornl.gov/en/publications/cuthomasbatch-and-cuthomasvbatch-cuda-routines-to-compute-batch-o/)); it became cuSPARSE's `gtsvInterleavedBatch` ([Gloster et al.](https://arxiv.org/pdf/1909.04539), [Gloster thesis](https://arxiv.org/pdf/2101.06550)).
- **2023 to 2025: bands, batches of bands, distribution.** MAGMA's batched band LU (H100 and MI250x), Ginkgo's batched band and tridiagonal solvers (A100), the DistD2-TDS distributed solver scaled to 384 H100s, and BlockDSS for block tridiagonal systems from batched BLAS.

## ***How It Works***
---
*Pick the mapping from the batch shape first, then the algorithm. Most real codes are batched, and for batches the winner is usually the simplest algorithm with the best memory layout.*

### Choosing a Strategy

```mermaid
flowchart TD
    Q{"Batch shape?"} -->|"Many systems: at least one per GPU thread"| T["One thread per system<br/>Thomas, interleaved or transposed layout"]
    Q -->|"Hundreds of systems, each fits on chip"| B["One block or warp per system<br/>CR / PCR / hybrids in shared memory or registers"]
    Q -->|"A few huge systems"| P["Partition: SPIKE or PDD<br/>independent pieces, then a small reduced system"]
    T --> S{"Need pivoting?"}
    B --> S
    P --> S
    S -->|"Diagonally dominant"| N["No pivoting: fastest"]
    S -->|"General matrix"| V["Pivoted LU, QR or diagonal pivoting"]
```

Rules of thumb from the literature:

- In the non-unit-stride directions of a 3D grid, Thomas-PCR is best up to about system size 320 (single) or 384 (double), after which plain Thomas wins on simplicity ([Laszlo et al.](https://people.maths.ox.ac.uk/gilesm/files/toms_16b.pdf)).
- PCR beats CR on a GPU despite more work, because CR's later steps idle most threads and suffer bank conflicts; CR+PCR beats both ([Zhang et al.](https://research.nvidia.com/sites/default/files/pubs/2010-01_Fast-Tridiagonal-Solvers/Zhang_Fast_2009.pdf)).
- For batches of tiny systems (8 to 64 unknowns), keep each system in registers; cuSolverDx suggests its one-thread-per-problem `Thread` mode for tridiagonal problems up to $N \le 50$ ([execution operators](https://docs.nvidia.com/cuda/cusolverdx/api/execution_ops.html)). See [[Batched Small-Matrix Linear Algebra]].

### One Thread per System - Interleaved Thomas

With $S$ systems, store element $i$ of system $s$ at index `i * S + s`. Thread $s$ walks its own system, and at every step the 32 threads of a warp touch 32 consecutive words, so every load is [[Memory Coalescing|coalesced]].

```cuda
// a, b, c, d: n*S doubles, interleaved; x overwrites d; cp is scratch (n*S)
__global__ void thomas_interleaved(const double* a, const double* b,
                                   const double* c, double* d,
                                   double* cp, int n, int S) {
  int s = blockIdx.x * blockDim.x + threadIdx.x;
  if (s >= S) return;
  double cprev = c[s] / b[s];               // c'_1
  double dprev = d[s] / b[s];               // d'_1
  cp[s] = cprev; d[s] = dprev;
  for (int i = 1; i < n; ++i) {             // forward sweep
    int k = i * S + s;                      // neighbouring threads: neighbouring k
    double m = 1.0 / (b[k] - a[k] * cprev);
    cprev = c[k] * m;
    dprev = (d[k] - a[k] * dprev) * m;
    cp[k] = cprev; d[k] = dprev;
  }
  double x = dprev;                         // x_n = d'_n
  for (int i = n - 2; i >= 0; --i) {        // backward sweep
    int k = i * S + s;
    x = d[k] - cp[k] * x;                   // x_i = d'_i - c'_i x_{i+1}
    d[k] = x;
  }
}
```

Line by line:

- **`s`** is the system this thread owns; there is no communication between threads at all.
- **`cprev`, `dprev`** hold $c'_{i-1}$ and $d'_{i-1}$ in registers, so each step reads only the four input coefficients of row $i$.
- **`k = i * S + s`**: because $s$ varies fastest across a warp, the warp's 32 reads of `a[k]` hit one contiguous 256-byte span.
- **`m`** is the reciprocal of the pivot $b_i - a_i c'_{i-1}$; one division, two multiplies. No check for a zero pivot: this is the unpivoted algorithm.
- **The backward sweep** keeps $x_{i+1}$ in a register and reads back the stored $c'_i$, $d'_i$; this is the extra 4 words per unknown in the bandwidth example.

The catch is that the data must *already* be interleaved. ADI lines in the slow-varying directions of a 3D array naturally are; lines along the fastest-varying direction are not, and converting costs a full pass over memory. Gloster et al. go further when every system shares one matrix and only the right-hand sides differ (constant-coefficient ADI): store one left-hand side and an interleaved batch of right-hand sides, which "achieves large reductions in data usage along with a substantial speed-up" over cuThomasBatch ([Gloster et al.](https://arxiv.org/pdf/1909.04539)).

### The Unit-Stride Direction Problem

For lines along $x$ (adjacent elements of one line are adjacent in memory), one thread per line means 32 threads read 32 addresses $n$ words apart: each warp load touches 32 cache lines and uses 8 bytes of each. Laszlo et al.'s fixes ([ACM TOMS](https://people.maths.ox.ac.uk/gilesm/files/toms_16b.pdf)):

1. **Local transpose in shared memory.** A warp cooperatively loads a $32 \times 32$ tile of 32 lines with coalesced reads, transposes it in shared memory, and each thread then sweeps its own line. Measured: 2.5 to 3.1× over cuSPARSE `gtsvStridedBatch` on a K40m, and 6.1 to 7.2× over a naive one-thread-per-line Thomas.
2. **Transpose in registers with warp shuffles.** The same transpose through [[Warp Divergence and Warp-Level Primitives|`__shfl` operations]], avoiding shared memory; the paper reports 3.3 to 4.3× over cuSPARSE depending on precision and size.
3. **Thomas-PCR hybrid.** Each thread first runs a modified Thomas on its own chunk of the line, reducing the line to a small system of chunk-boundary unknowns; one warp then solves that system with PCR through shuffles, and each thread finishes its chunk. When the line fits in registers this is about twice as fast as transposed Thomas.

### One Block per System - PCR in Shared Memory

When there are too few systems to give one per thread, give each system a block and its unknowns to threads:

```cuda
// One block solves one system of n = blockDim.x unknowns (n <= 1024).
__global__ void pcr_block(const double* A, const double* B, const double* C,
                          const double* D, double* X, int n) {
  extern __shared__ double sm[];                       // 4*n doubles
  double *a = sm, *b = a + n, *c = b + n, *d = c + n;
  int i = threadIdx.x, base = blockIdx.x * n;
  a[i] = A[base + i]; b[i] = B[base + i];
  c[i] = C[base + i]; d[i] = D[base + i];
  __syncthreads();
  for (int s = 1; s < n; s *= 2) {                     // log2(n) steps
    int lo = i - s, hi = i + s;
    double k1 = (lo >= 0) ? a[i] / b[lo] : 0.0;
    double k2 = (hi <  n) ? c[i] / b[hi] : 0.0;
    double na = (lo >= 0) ? -a[lo] * k1 : 0.0;
    double nc = (hi <  n) ? -c[hi] * k2 : 0.0;
    double nb = b[i] - (lo >= 0 ? c[lo] * k1 : 0.0) - (hi < n ? a[hi] * k2 : 0.0);
    double nd = d[i] - (lo >= 0 ? d[lo] * k1 : 0.0) - (hi < n ? d[hi] * k2 : 0.0);
    __syncthreads();                                   // all reads done
    a[i] = na; b[i] = nb; c[i] = nc; d[i] = nd;
    __syncthreads();                                   // writes visible
  }
  X[base + i] = d[i] / b[i];                           // each row now decoupled
}
```

Line by line:

- **The loads** bring the whole system into [[Shared Memory and Bank Conflicts|shared memory]] once, with coalesced global reads; after that only on-chip traffic remains.
- **`s`** is the current coupling distance. At step $s$, equation $i$ is coupled to $i-s$ and $i+s$; the update uses those two equations to remove them and couples $i$ to $i \pm 2s$ instead.
- **`k1`, `k2`** are the CR/PCR multipliers from the Foundations formulas; out-of-range neighbours contribute zero, which handles the system's ends.
- **Two barriers** per step: one so no thread overwrites a value its neighbour still needs to read, one so the new values are visible before the next step. With $n = 512$ the loop runs 9 steps and 18 barriers.
- **The final line**: once $2s \ge n$ every equation has no neighbours left, so $x_i = d_i / b_i$.

Neighbour accesses at distance $s$ are a fixed offset for the whole warp, so PCR has no bank conflicts; CR's in-place variant accesses at stride $2^k$ and does ([Zhang et al.](https://research.nvidia.com/sites/default/files/pubs/2010-01_Fast-Tridiagonal-Solvers/Zhang_Fast_2009.pdf)).

### Hybrids - CR plus PCR, Thomas plus PCR

Both parents have a weak phase. CR's last steps leave almost all threads idle; PCR's first steps do $n$-wide work when $n/2$ would do. The hybrids switch at a size $m$:

- **CR + PCR:** CR reduces until $m$ unknowns are left, PCR solves those $m$ with every thread busy, CR substitutes back. Zhang et al. found the best $m$ is "far larger than the warp size", because switching early also avoids CR's worst bank conflicts.
- **Thomas + PCR:** split the system into $p$ chunks; each thread reduces its chunk with a Thomas-like sweep to two boundary equations, PCR solves the $2p$-unknown boundary system, then each thread back-substitutes its chunk. This is the shape of Laszlo et al.'s warp solver and of cuSolverDx's `GTSV_NO_PIVOT`, which NVIDIA describes as "a hybrid of Parallel Cyclic Reduction (PCR) and the Thomas algorithm" chosen for "the best performance across problem sizes" ([cuSolverDx GTSV](https://docs.nvidia.com/cuda/cusolverdx/get_started/functions/gtsv.html)).
- **Merge tiling (Ginkgo):** a parallel divide-and-conquer Gaussian elimination with a tunable tile size and number of merge steps, and an auto mode; on an A100 it beat cuSPARSE's batched tridiagonal solver "by 1.7× on average", over 3× at 8×8 ([Nayak et al.](https://pratikvn.github.io/about/cv/docs/doctorate/papers/2024-batched-banded.pdf)).

### Few Huge Systems - Partitioning, SPIKE and Pivoting

A single system with millions of unknowns is split into $p$ partitions:

1. Each partition is factored independently (any of the methods above).
2. The couplings between neighbouring partitions form a **reduced system** of about $2p$ unknowns, also tridiagonal or block tridiagonal.
3. Solve the reduced system (recursively, or on one block), then correct each partition.

**SPIKE** does this exactly for general matrices. Chang et al. combined it with 1×1/2×2 **diagonal pivoting** inside each partition to get the first stable GPU tridiagonal solver, plus a data-layout transformation and "dynamic tiling" to reduce the memory overhead caused by branch divergence ([SC12](https://sc12.supercomputing.org/schedule/event_detail.php-evid=pap208.html)).

**PDD (parallel diagonally dominant)** drops the small couplings that diagonal dominance makes negligible, so partitions only exchange $2\times2$ boundary systems with their neighbours. DistD2-TDS (Imperial and EPCC, 2025) builds on Thomas plus PDD with a layout that packs groups of systems contiguously, needs "only 2 sets of MPI communications", obtains "identical results compared to the Thomas algorithm", and sustains about 66% of peak bandwidth at scale, with 79.9% strong-scaling efficiency from 12 to 384 H100s on MareNostrum 5 ([Akkurt et al.](https://spiral.imperial.ac.uk/server/api/core/bitstreams/a7891a6b-ed3a-4c0b-a64f-8eb96f0bace4/content)). See [[Multi-GPU Communication - NVLink and NCCL]] for the transport side.

### Batched Band LU

Band LU with partial pivoting is LU restricted to the band, plus the extra $k_l$ rows of fill. The GPU work is in keeping each matrix's active window on chip.

**MAGMA (ScalAH'23, in MAGMA since 2.8.0)** chooses among three kernels ([Abdelfattah et al.](https://www.csm.ornl.gov/srt/conferences/Scala/2023/paper_1.pdf)):

| Design | When | How |
|---|---|---|
| Fully fused | Very small matrices (up to 32 or 64) | Whole matrix in shared memory or registers; still "not always the best option (despite the optimal memory traffic)" |
| Sliding window | Most cases | One block per matrix factors $n_b$ columns per iteration; shared memory holds $(k_v + n_b + 1)(k_v + k_l + 1)$ elements with $k_v = k_l + k_u$, independent of $n$ |
| Fallback | Window too large | Unblocked GBTF2 on memory-bound BLAS kernels |

Worked example: for XGC's $k_l = k_u = 33$, $k_v = 66$; with a panel width $n_b = 8$ (an illustrative choice) the window is $(66 + 8 + 1)(66 + 33 + 1) = 75 \times 100 = 7{,}500$ doubles, 60 KB. That fits beside other blocks in a Hopper SM, while the full 794 KB matrix (from the Foundations example) never could. Measured against MKL with OpenMP on a Xeon Gold 6140, batch of 1,000 FP64 matrices:

| $(k_l, k_u)$ | DGBTRF, H100 avg | DGBSV 10 RHS, H100 avg | DGBSV 10 RHS, MI250x avg |
|---|---|---|---|
| (2, 3) | 3.07× | 3.69× | 1.57× |
| (10, 7) | 3.56× | 4.64× | 1.61× |

The authors' summary is honest: "Shared memory capacity is a bottleneck" and "Chances of parallelism are limited" to the batch dimension.

**Ginkgo** maps "one linear system solve (factorization + triangular solves) to one workgroup", in one kernel, with the band in global memory and the pivot vector in shared memory. It uses column-by-column LU for $k_l + k_u < 32$ and a blocked panel LU for wider bands; on XGC matrices a panel of 8 gave 2.5× over MKL on 76 Icelake cores. The specialised tridiagonal path beat Ginkgo's own general band solver by almost 10× ([Nayak et al.](https://pratikvn.github.io/about/cv/docs/doctorate/papers/2024-batched-banded.pdf)).

**Block tridiagonal** systems use the same CR/Thomas structure with blocks instead of scalars: BlockDSS eliminates independent blocks with batched POTRF, TRSM and GEMM (see [[Batched Small-Matrix Linear Algebra]] and [[Dense LU and Cholesky Factorization on GPUs]]), and Laszlo et al. found a Thomas-based block solver faster than block PCR ([ACM TOMS](https://people.maths.ox.ac.uk/gilesm/files/toms_16b.pdf)).

### Libraries

| Library | Routines | What it does |
|---|---|---|
| cuSPARSE | `gtsv2`, `gtsv2_nopivot` | One tridiagonal matrix, many right-hand sides; pivoting and non-pivoting variants ([contents](https://docs.nvidia.com/cuda/cusparse/contents.html)) |
| cuSPARSE | `gtsv2StridedBatch` | Many systems of the same size at a fixed stride; performance "can vary approximately by two times" with size, best at powers of two ([Laszlo et al.](https://people.maths.ox.ac.uk/gilesm/files/toms_16b.pdf)) |
| cuSPARSE | `gtsvInterleavedBatch` | Interleaved batches (cuThomasBatch); `algo` selects Thomas (0), LU (1) or QR (2) in the API that hipSPARSE mirrors ([hipSPARSE](https://rocm.docs.amd.com/projects/hipfort/en/latest/doxygen/html/interfacehipfort__hipsparse_1_1hipsparsesgtsvinterleavedbatch.html)) |
| cuSPARSE | `gpsvInterleavedBatch` | Interleaved batched **pentadiagonal** solves; the reference that cuPentBatch was measured against ([Gloster thesis](https://arxiv.org/pdf/2101.06550)) |
| cuSolverDx | `GTSV_NO_PIVOT` | Device-side, batched or not, PCR + Thomas hybrid, no pivoting; `dl`, `d`, `du` are not overwritten (unlike LAPACK); a zero pivot is reported per batch in `info` ([GTSV](https://docs.nvidia.com/cuda/cusolverdx/get_started/functions/gtsv.html)); see [[Device-Side Math Libraries (MathDx)]] |
| MAGMA | Batched and strided-batched GBTRF and GBSV | Batched band LU with partial pivoting on CUDA and ROCm ([MAGMA](https://icl.utk.edu/magma/)) |
| Ginkgo | Batched band and tridiagonal solvers | Workgroup per system; merge-tiling tridiagonal ([Nayak et al.](https://pratikvn.github.io/about/cv/docs/doctorate/papers/2024-batched-banded.pdf)) |
| rocSPARSE / hipSPARSE | `gtsv`, `gtsv_no_pivot`, strided and interleaved batch, `gpsv_interleaved_batch` | AMD equivalents of the cuSPARSE set ([hipSPARSE](https://rocm.docs.amd.com/projects/hipfort/en/latest/doxygen/html/interfacehipfort__hipsparse_1_1hipsparsesgtsvinterleavedbatch.html)); see [[ROCm and HIP]] |
| JAX | `jax.lax.linalg.tridiagonal_solve` | Batched `[..., m]` diagonals on CPU and GPU; `perturb_singular` nudges "near-zero pivots in the partially pivoted LU decomposition" ([JAX](https://docs.jax.dev/en/latest/_autosummary/jax.lax.linalg.tridiagonal_solve.html)) |

The interleaved routines expect padded diagonals: "the first element of the lower diagonal must be zero" and "the last element of the upper diagonal must be zero", so in interleaved storage the first `batchCount` entries of the lower array and the last `batchCount` of the upper array are zeros ([hipSPARSE](https://rocm.docs.amd.com/projects/hipfort/en/latest/doxygen/html/interfacehipfort__hipsparse_1_1hipsparsesgtsvinterleavedbatch.html)).

Many production codes still write their own solver. PittPack's spectral Poisson solver skipped cuSPARSE because its systems "have different diagonal elements" after the FFTs and per-system host calls lost batch parallelism; on a V100 it found PCR "9.1% faster than CR-P" and 12.7% faster than low-memory Thomas at size 4,095, but chose Thomas for memory at scale ([Hasbestan & Senocak](https://arxiv.org/pdf/1909.05423)).

## ***Where It Is Now***
---
*As of late November 2026 the scalar tridiagonal problem is solved engineering: the open work is in fusing solves into larger kernels, in distributed and block-tridiagonal variants, and in banded solvers with pivoting.*

- **cuSPARSE 13.5 (manual dated Nov 4, 2026).** `gtsv2`, `gtsv2_nopivot`, `gtsv2StridedBatch`, `gtsvInterleavedBatch` and `gpsvInterleavedBatch` are still in the legacy API chapter (tridiagonal, batched tridiagonal and batched pentadiagonal solve), and the table of contents does not mark them deprecated, while several neighbouring legacy routines are ([cuSPARSE PDF](https://docs.nvidia.com/cuda/pdf/CUSPARSE_Library.pdf), [contents](https://docs.nvidia.com/cuda/cusparse/contents.html)).
- **cuSolverDx.** `GTSV_NO_PIVOT` arrived in 0.3.0 ("Support for batched or non-batched General tridiagonal linear system solver"); the release notes fetched on Nov 29, 2026 end at 0.5.0 ([release notes](https://docs.nvidia.com/cuda/cusolverdx/release_notes.html)). It has no pivoting variant; to solve $A^T X = B$ you swap `dl` and `du` ([GTSV](https://docs.nvidia.com/cuda/cusolverdx/get_started/functions/gtsv.html)). It is an NVIDIA-supported way to put a tridiagonal solve *inside* your own kernel, next to the stencil that produced it ([[Kernel Fusion]]).
- **MAGMA.** Batched and strided-batched band LU (GBTRF, GBSV) since 2.8.0 (Mar 28, 2024); 2.10.0 (Feb 26, 2026) added Blackwell (sm_100, sm_120) support ([MAGMA](https://icl.utk.edu/magma/)). The authors' to-do list (register-file use, JIT for specific band structures, variable-size batches, Intel GPUs) is still the frontier for band LU.
- **Ginkgo.** Batched band and tridiagonal solvers, published in IJHPCA in 2025 ([SAGE](https://journals.sagepub.com/doi/10.1177/10943420251347460)): about 2× on average for banded and 3× for tridiagonal over state-of-the-art and vendor codes in the authors' tests ([preprint](https://pratikvn.github.io/about/cv/docs/doctorate/papers/2024-batched-banded.pdf)).
- **Distributed.** DistD2-TDS (CPC, 2025) runs the same code on A100, V100, GH200 and Grace/EPYC CPUs and scales to 384 H100s; its main cost is reordering the layout when the sweep direction changes, 7 to 12% extra data movement in their 3D test ([Akkurt et al.](https://spiral.imperial.ac.uk/server/api/core/bitstreams/a7891a6b-ed3a-4c0b-a64f-8eb96f0bace4/content)).
- **Block tridiagonal.** BlockDSS (v3, Dec 2025) on H200 and MI300X beats cuDSS for large blocks and loses for small ones because of launch overhead ([arXiv 2509.03015](https://arxiv.org/pdf/2509.03015v3)). On the CPU side, Cyqlone (v2, Mar 2026) applies cyclic reduction to the block tridiagonal Schur complement of optimal-control KKT systems with batched SIMD; it does not target GPUs, which leaves a GPU port open ([arXiv 2512.09058](https://arxiv.org/pdf/2512.09058)).
- **Hardware drift.** FP64 Tensor Core throughput is shrinking on recent GPUs, but tridiagonal solves are bandwidth-bound and do not use [[Tensor Cores]], so what matters to them is HBM bandwidth. AMD's Nicholas Malaya has named banded linear algebra among the cases where FP64 emulation on Tensor Cores can break down ([The Register, Jan 2026](https://www.theregister.com/2026/01/18/nvidia_fp64_emulation/); see [[Floating-Point Emulation on Tensor Cores]]).

## ***Trade-offs & Open Problems***
---
*Every choice trades work for parallelism, or layout for convenience. The library you can call is rarely the fastest for your exact batch shape, and stability is the part people most often skip.*

| Issue | What goes wrong | What people do |
|---|---|---|
| **Pivoting vs speed** | Thomas, CR and PCR have no pivoting; a near-zero pivot silently gives garbage on non-dominant matrices | Use `nopivot` only for diagonally dominant systems; otherwise LU/QR (`algo` 1/2), diagonal pivoting (SPIKE) or `perturb_singular` |
| **Layout** | One-thread-per-system Thomas needs interleaved data; the unit-stride direction of a 3D array is the worst case | Local transposes in shared memory or registers; DistD2-style grouped layouts; produce data interleaved at the source |
| **Size sensitivity** | CR/PCR codes are fastest at powers of two; cuSPARSE's batched solver varies about 2× with size | Pad systems; pick a hybrid switch point by size |
| **Work premium** | PCR does $\log_2 n$ times Thomas's work | Use PCR only on the small reduced system (hybrids) |
| **On-chip capacity** | Block-per-system solvers are limited by shared memory (four FP64 arrays of 4,096 = 128 KB) and band LU by its window | Register-resident small systems; sliding windows; FP32 where accuracy allows |
| **Varying diagonals and sizes** | Batched APIs assume one size; many applications have per-system matrices or variable sizes | cuThomasVBatch, MAGMA vbatched designs (planned for band), custom kernels |
| **Library interfaces** | cuSPARSE's tridiagonal routines are host-called and sit in the legacy API; per-system calls lose batch parallelism (PittPack) | cuSolverDx inside kernels; write a 30-line Thomas kernel |
| **Distribution** | One huge system needs partitioning and communication | PDD for dominant systems, SPIKE for general ones |

Open problems:

- **Stable and fast in one routine.** The stable options (pivoted LU, QR, diagonal pivoting) are noticeably slower than Thomas; a cheap test that falls back only for the systems that need it is still done by hand.
- **Fusing with the producer.** ADI and compact schemes compute the right-hand side with a stencil, solve, and repeat in three directions. Fusing all of it (DistD2 fuses the RHS with the forward pass) is application-specific code, not a library call.
- **Band LU beyond shared memory.** For $k_l + k_u$ above a few dozen, even the sliding window spills; using registers, [[Thread Block Clusters and Distributed Shared Memory|distributed shared memory]], or Level 3 kernels on blocked bands is listed as future work by both MAGMA and Ginkgo.
- **Block tridiagonal at small block sizes.** Launch overhead dominates for blocks under about 128 ([BlockDSS](https://arxiv.org/pdf/2509.03015v3)); persistent or fused kernels ([[Persistent Kernels and Stream-K]], [[CUDA Graphs]]) are the obvious lever.

## ***Resources***
---
*The 2010 comparison and the 2016 batch paper are the best starting points; the library docs and the band LU papers cover today's tools.*

**Algorithms and classic GPU papers**
- Zhang, Cohen, Owens, [Fast Tridiagonal Solvers on the GPU](https://research.nvidia.com/sites/default/files/pubs/2010-01_Fast-Tridiagonal-Solvers/Zhang_Fast_2009.pdf) (PPoPP 2010): CR, PCR, RD and hybrids, with operation and step counts.
- Zhang, Cohen, Davidson, Owens, [A Hybrid Method for Solving Tridiagonal Systems on the GPU](https://research.nvidia.com/publication/2011-09_hybrid-method-solving-tridiagonal-systems-gpu) (GPU Computing Gems, 2011).
- Chang, Stratton, Kim, Hwu, [A Scalable, Numerically Stable, High-Performance Tridiagonal Solver Using GPUs](https://sc12.supercomputing.org/schedule/event_detail.php-evid=pap208.html) (SC12): SPIKE plus diagonal pivoting.
- Laszlo, Giles, Appleyard, [Manycore Algorithms for Batch Scalar and Block Tridiagonal Solvers](https://people.maths.ox.ac.uk/gilesm/files/toms_16b.pdf) (ACM TOMS, 2016).
- Valero-Lara et al., [cuThomasBatch and cuThomasVBatch](https://impact.ornl.gov/en/publications/cuthomasbatch-and-cuthomasvbatch-cuda-routines-to-compute-batch-o/) (CCPE, 2018).
- Gloster, Carroll, Bustamante, Ó Náraigh, [Efficient Interleaved Batch Matrix Solvers for CUDA](https://arxiv.org/pdf/1909.04539) (2019), and Gloster's thesis [GPU Methodologies for Numerical PDEs](https://arxiv.org/pdf/2101.06550) (2020, cuPentBatch).
- Also cited through Zhang et al.: Hockney (J. ACM 1965), Stone (J. ACM 1973), Hockney & Jesshope, *Parallel Computers* (1981).

**Banded and block tridiagonal**
- Abdelfattah, Tomov, Luszczek, Anzt, Dongarra, [GPU-based LU Factorization and Solve on Batches of Matrices with Band Structure](https://www.csm.ornl.gov/srt/conferences/Scala/2023/paper_1.pdf) (ScalAH'23).
- Nayak, Aggarwal, Anzt, [Efficient solution of batched band linear systems on GPUs](https://pratikvn.github.io/about/cv/docs/doctorate/papers/2024-batched-banded.pdf) ([IJHPCA 2025](https://journals.sagepub.com/doi/10.1177/10943420251347460)).
- Jin, Montoison, Shin, [Harnessing Batched BLAS/LAPACK Kernels on GPUs for Parallel Solutions of Block Tridiagonal Systems](https://arxiv.org/pdf/2509.03015v3) (2025).
- Pas, Patrinos, [Cyqlone](https://arxiv.org/pdf/2512.09058) (2025, v2 2026): cyclic reduction for optimal-control KKT systems (CPU).

**Distributed and applications**
- Akkurt, Lemaire, Bartholomew, Laizet, [A distributed-memory tridiagonal solver based on a specialised data structure](https://spiral.imperial.ac.uk/server/api/core/bitstreams/a7891a6b-ed3a-4c0b-a64f-8eb96f0bace4/content) (CPC 315, 2025).
- Hasbestan, Senocak, [PittPack](https://arxiv.org/pdf/1909.05423): spectral Poisson with GPU tridiagonal solves.

**Library documentation**
- cuSPARSE [contents](https://docs.nvidia.com/cuda/cusparse/contents.html) and [13.5 manual](https://docs.nvidia.com/cuda/pdf/CUSPARSE_Library.pdf) (tridiagonal and pentadiagonal solves).
- cuSolverDx [GTSV](https://docs.nvidia.com/cuda/cusolverdx/get_started/functions/gtsv.html), [execution operators](https://docs.nvidia.com/cuda/cusolverdx/api/execution_ops.html), [release notes](https://docs.nvidia.com/cuda/cusolverdx/release_notes.html).
- hipSPARSE [gtsvInterleavedBatch](https://rocm.docs.amd.com/projects/hipfort/en/latest/doxygen/html/interfacehipfort__hipsparse_1_1hipsparsesgtsvinterleavedbatch.html).
- [MAGMA](https://icl.utk.edu/magma/) release notes.
- JAX [`tridiagonal_solve`](https://docs.jax.dev/en/latest/_autosummary/jax.lax.linalg.tridiagonal_solve.html).

## ***Related Notes***
---
*Tridiagonal and banded solvers sit between the batched dense solvers and the sparse ones, and lean on the same memory techniques.*

- [[Batched Small-Matrix Linear Algebra]] — Tiny dense solves, interleaved layouts, cuSolverDx `Thread` mode.
- [[Dense LU and Cholesky Factorization on GPUs]] — Pivoted LU at scale; band LU is its restricted cousin.
- [[Sparse Linear Algebra on GPUs]] — cuSPARSE, the library the `gtsv` family ships in.
- [[Krylov Solvers on GPUs]] — Where line and tridiagonal preconditioners are used.
- [[Device-Side Math Libraries (MathDx)]] — cuSolverDx `GTSV_NO_PIVOT` inside your own kernel.
- [[Batched Eigenvalue and SVD Solvers on GPUs]] — Batched eigensolvers, whose reduction route ends in a tridiagonal eigenproblem.
- [[FFT on GPUs]] — Spectral Poisson solvers that end in a batch of tridiagonal solves.
- [[Parallel Reduction and Scan]] — Recursive doubling as a scan; the steps-vs-work trade.
- [[Memory Coalescing]] — Why interleaved layouts matter.
- [[Shared Memory and Bank Conflicts]] — CR's stride-doubling conflicts; PCR's conflict-free access.
- [[Warp Divergence and Warp-Level Primitives]] — Shuffle-based transposes and warp-level PCR.
- [[Roofline Model and Arithmetic Intensity]] — 0.11 flop/byte and the bandwidth floor.
- [[Kernel Fusion]] — Solving inside the kernel that builds the right-hand side.
- [[ROCm and HIP]] — rocSPARSE, hipSPARSE and MAGMA on AMD GPUs.
- [[Dense QR and Eigensolvers on GPUs]] — Tridiagonal and banded *eigenproblems*: two-stage reduction, bulge chasing and divide and conquer.
