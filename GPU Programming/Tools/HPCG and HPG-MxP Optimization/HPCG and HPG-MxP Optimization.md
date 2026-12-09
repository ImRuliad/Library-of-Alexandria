---
tags:
  - gpu-programming
  - tools
  - benchmarks
  - hpcg
  - hpg-mxp
  - sparse
  - multigrid
  - gauss-seidel
  - mixed-precision
  - top500
aliases:
  - HPCG
  - HPG-MxP
  - HPGMP
  - High Performance Conjugate Gradients
  - High Performance GMRES Mixed Precision
status: complete
sources:
  - https://maherou.github.io/Projects/files/docs/HPCG-Specification.pdf
  - https://library.eecs.utk.edu/files/ut-eecs-15-736.pdf
  - https://hpcg-benchmark.org/faq/index.html
  - https://www.hpcg-benchmark.org/software/
  - https://dcs.warwick.ac.uk/pmbs/pmbs14/PMBS/Workshop_Schedule_files/8-CUDAHPCG.pdf
  - https://developer.nvidia.com/blog/optimizing-high-performance-conjugate-gradient-benchmark-gpus
  - https://developer.nvidia.com/blog/accelerating-the-hpcg-benchmark-with-nvidia-math-sparse-libraries
  - https://docs.nvidia.com/nvidia-hpc-benchmarks/HPCG_benchmark.html
  - https://wccftech.com/nvidia-open-sources-hpcg-ai-benchmark-aupports-grace-cpus-ampere-hopper-gpus/
  - https://github.com/rocm/rochpcg
  - https://www.intel.com/content/www/us/en/docs/onemkl/developer-guide-linux/2025-2/overview-of-the-intel-optimized-hpcg.html
  - https://dcs.warwick.ac.uk/pmbs/pmbs22/PMBS/talk14.pdf
  - https://ar5iv.labs.arxiv.org/html/2507.11512
  - https://web3.arxiv.org/pdf/2507.11512
  - https://www.osti.gov/servlets/purl/3005442
  - https://top500.org/lists/hpcg/2026/06/
  - https://top500.org/lists/hpcg/2025/11/
  - https://hpcwire.com/off-the-wire/top500-leadership-holds-steady-as-new-system-turnover-falls-to-a-historic-low
  - https://www.hpcwire.com/2026/11/16/no-change-at-the-top-of-top500-lineshine-still-no-1/
  - https://tomshardware.com/tech-industry/supercomputers/china-tops-the-top500-with-a-cpu-only-supercomputer-ending-el-capitans-reign
  - https://www.amd.com/en/products/accelerators/instinct/mi200/mi250x.html
  - https://www.r-ccs.riken.jp/en/fugaku/about/
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What HPCG Computes|What HPCG Computes]]
    - [[#The Rules in One Table|The Rules in One Table]]
    - [[#Worked Example - HPCG on One Frontier GCD|Worked Example - HPCG on One Frontier GCD]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Where the Time Goes|Where the Time Goes]]
    - [[#Optimization 1 - Multicolor Gauss-Seidel|Optimization 1 - Multicolor Gauss-Seidel]]
    - [[#Optimization 2 - Storage Formats|Optimization 2 - Storage Formats]]
    - [[#Optimization 3 - Skipping and Fusing Work|Optimization 3 - Skipping and Fusing Work]]
    - [[#Optimization 4 - Hiding Communication|Optimization 4 - Hiding Communication]]
    - [[#Optimization 5 - Using the CPU Too|Optimization 5 - Using the CPU Too]]
    - [[#Vendor Implementations|Vendor Implementations]]
    - [[#HPG-MxP - Rules and Where Its Speedup Comes From|HPG-MxP - Rules and Where Its Speedup Comes From]]
    - [[#Reading HPCG to HPL Ratios|Reading HPCG to HPL Ratios]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*HPCG is the TOP500's memory-bound benchmark: a multigrid-preconditioned conjugate gradient solve on a 27-point stencil, scored in FP64 flop/s. Vendor GPU versions win by reordering the Gauss-Seidel smoother into colors, switching to ELL-style storage, fusing or skipping work and hiding halo exchange, all inside rules that ban changing the math. HPG-MxP is its mixed-precision sibling, built on GMRES iterative refinement.*

- **What it measures.** HPCG solves a 3D heat-diffusion problem with preconditioned CG, where the preconditioner is a multigrid V-cycle with symmetric Gauss-Seidel (SYMGS) smoothing ([HPCG spec](https://maherou.github.io/Projects/files/docs/HPCG-Specification.pdf); [Dongarra, Heroux, Luszczek](https://library.eecs.utk.edu/files/ut-eecs-15-736.pdf)). Almost every step streams a sparse matrix, so the score tracks memory bandwidth, not flops ([[Roofline Model and Arithmetic Intensity]]).
- **What vendors change.** Multicolor reordering so Gauss-Seidel rows of one color update in parallel (8 colors for the 27-point stencil), ELLPACK or sliced-ELL storage, a cheaper first sweep and fused residual-plus-restriction, CUDA streams to overlap halo exchange, and on Grace Hopper a split of the grid between CPU and GPU ([Phillips and Fatica, PMBS14](https://dcs.warwick.ac.uk/pmbs/pmbs14/PMBS/Workshop_Schedule_files/8-CUDAHPCG.pdf); [NVIDIA, Sep 2024](https://developer.nvidia.com/blog/accelerating-the-hpcg-benchmark-with-nvidia-math-sparse-libraries); [Kashi et al., SC25](https://web3.arxiv.org/pdf/2507.11512)).
- **What the rules forbid.** Changing the preconditioner or the CG algorithm, using knowledge of the stencil to compress or specialize storage, and any precision below FP64 ([HPCG FAQ](https://hpcg-benchmark.org/faq/index.html)). Reordering is allowed, but any extra iterations it causes are not credited, so the penalty is built in.
- **HPG-MxP.** Same 27-point grid, but solved with GMRES-based iterative refinement (restart 30, CGS2 orthogonalization), one multigrid V-cycle with forward Gauss-Seidel as preconditioner, any precision inside, FP64 for the residual and update. The score is the raw mixed-precision rate times $\min(1, n_d/n_{ir})$, the ratio of double to mixed iteration counts ([Yamazaki et al., PMBS22](https://dcs.warwick.ac.uk/pmbs/pmbs22/PMBS/talk14.pdf); [Kashi et al.](https://ar5iv.labs.arxiv.org/html/2507.11512)). ORNL got 1.6x over FP64 GMRES on all of Frontier, 17.23 PFLOP/s.
- **Reading the ratio.** HPCG lands at about 1% of HPL on GPU machines and 3.6% on Fugaku because the ratio is set mostly by the machine's bytes per flop. Software quality shows up as HPCG flop/s per byte of bandwidth, about 0.10 to 0.12 for good GPU codes ([[#Reading HPCG to HPL Ratios|below]]).
- **Where it is now (Dec 2026).** The November 2026 HPCG list is led by LineShine at 22.00 PFLOP/s, a CPU-only Arm machine with on-package HBM, ahead of El Capitan and Fugaku ([HPCwire, Nov 2026](https://hpcwire.com/off-the-wire/top500-leadership-holds-steady-as-new-system-turnover-falls-to-a-historic-low); [Tom's Hardware](https://tomshardware.com/tech-industry/supercomputers/china-tops-the-top500-with-a-cpu-only-supercomputer-ending-el-capitans-reign)). The reference code is still HPCG 3.1 from 2019 ([HPCG software](https://www.hpcg-benchmark.org/software/)).

## ***The Problem***
---
*HPL rewards dense flops, which GPUs have in abundance, so a machine can top the TOP500 and still crawl on the sparse, bandwidth-bound solvers that most simulation codes run. HPCG was built to measure that other half, and optimizing it is a lesson in what a sparse solver on a GPU can and cannot gain.*

Heroux and Dongarra proposed HPCG in 2013 because HPL rankings had stopped tracking how real applications perform; HPCG was meant to stress data access patterns, irregular memory traffic, global reductions and latency-bound multigrid levels that HPL never touches ([Dongarra, Heroux, Luszczek](https://library.eecs.utk.edu/files/ut-eecs-15-736.pdf)). The four TOP500-family benchmarks now form a 2x2 grid:

| | Dense (compute-bound) | Sparse (bandwidth-bound) |
|---|---|---|
| **FP64 only** | HPL: LU factorization | HPCG: multigrid-preconditioned CG |
| **Mixed precision** | HPL-MxP: low-precision LU + GMRES refinement ([[Mixed-Precision Iterative Refinement and HPL-MxP]]) | HPG-MxP: GMRES-IR with a multigrid preconditioner |

For a GPU programmer, HPCG is a compact version of the problems covered in [[Krylov Solvers on GPUs]] and [[Algebraic Multigrid on GPUs]]: an SpMV-bound inner loop, a Gauss-Seidel smoother whose row-by-row dependencies fight the GPU's need for parallelism (the same issue as in [[Incomplete Factorization Preconditioners on GPUs]] and [[Sparse Triangular Solve Kernels]]), coarse grids too small to fill a GPU, and a global dot product per iteration. What makes it useful as a study is that the rules say exactly which tricks are legal.

## ***Foundations***
---
*Three things to know before reading any vendor's HPCG code: what one CG iteration does, what the rules let you change, and the roofline that caps the result.*

### What HPCG Computes

- **The problem.** A 3D finite-difference heat-diffusion equation with zero Dirichlet boundaries on an $n_x \times n_y \times n_z$ grid per MPI rank. Interior rows of the matrix have 27 nonzeros, boundary rows 7 to 18. The exact solution is all ones and the initial guess all zeros ([Dongarra, Heroux, Luszczek](https://library.eecs.utk.edu/files/ut-eecs-15-736.pdf)).
- **The solver.** Preconditioned CG. The preconditioner is a geometric multigrid V-cycle; each coarsening halves the points in every dimension (8x fewer points per level), with one SYMGS pre-smoothing and one post-smoothing sweep per level. GPU implementers describe the V-cycle as the fine grid plus 3 coarser levels ([PMBS14](https://dcs.warwick.ac.uk/pmbs/pmbs14/PMBS/Workshop_Schedule_files/8-CUDAHPCG.pdf)).
- **SYMGS.** A forward Gauss-Seidel sweep (rows in increasing order, each using the newest values of earlier rows) followed by a backward sweep. It is the expensive and the sequential part.
- **Sets and the iteration target.** The reference code runs 50 CG iterations to set the residual drop to beat. The optimized code then measures how many iterations it needs for the same drop (`numberOfOptCgIters`; "if the optimized CG does not differ from the reference CG convergence behavior, this value will be 50"), and repeats sets of that length to fill the run time. Extra iterations are not credited, and the time spent converting data structures is added to the cost ([HPCG spec](https://maherou.github.io/Projects/files/docs/HPCG-Specification.pdf)).
- **Validation.** A symmetry test checks $x^T A y = y^T A x$ and $x^T M^{-1} y = y^T M^{-1} x$ for random vectors; a spectral test sets a near-diagonal matrix on which unpreconditioned CG must converge in 11 or 12 iterations and SYMGS-preconditioned CG in about one; an SpMV test checks the product against the known right-hand side (same source).
- **Official runs.** At least 1800 seconds of timed benchmark, and the problem must take at least a quarter of main memory so the CG data cannot sit in cache ([HPCG FAQ](https://hpcg-benchmark.org/faq/index.html)).

```mermaid
flowchart TB
    subgraph CG["One CG iteration (FP64)"]
        direction TB
        A["SpMV: q = A p"] --> B["dot + MPI_Allreduce"]
        B --> C["WAXPBY: x, r updates"]
        C --> D["Preconditioner z = M^-1 r"]
        D --> E["dot + MPI_Allreduce"]
        E --> F["WAXPBY: new p"]
    end
    subgraph MG["Multigrid V-cycle inside M^-1"]
        direction TB
        L0a["Level 0: SYMGS pre-smooth"] --> R0["Residual SpMV + restriction"]
        R0 --> L1["Levels 1 to 3: same, 8x smaller each"]
        L1 --> P0["Prolongation"]
        P0 --> L0b["Level 0: SYMGS post-smooth"]
    end
    D -.-> MG
```

### The Rules in One Table

The rules decide which GPU tricks count. Sources: [HPCG spec](https://maherou.github.io/Projects/files/docs/HPCG-Specification.pdf), [FAQ](https://hpcg-benchmark.org/faq/index.html), [Dongarra, Heroux, Luszczek](https://library.eecs.utk.edu/files/ut-eecs-15-736.pdf).

| Allowed | Not allowed |
|---|---|
| Rewrite `ComputeSPMV`, `ComputeSYMGS`, `ComputeDOT`, `ComputeWAXPBY` and the multigrid kernels | Change the preconditioner (it must stay SYMGS multigrid) or the CG algorithm (no pipelined or reordered CG variants) |
| Reorder the grid points (red-black, multicolor) through `OptimizeProblem()` | Use knowledge of the sparsity pattern, symmetry or dimensionality, e.g. stencil-specific or diagonal formats |
| Any general sparse storage format, with conversion time counted | Compress the matrix data |
| System-specific communication (one-sided MPI, neighborhood collectives) | Any arithmetic below 64-bit, in inputs, intermediates or outputs |
| Hardware-specific kernels behind the provided interfaces | Exploit spectral properties or problem regularity for partitioning |

The tension is in the second row: multicoloring is legal and necessary on a GPU, but it changes the Gauss-Seidel ordering and so the preconditioner's strength. The FAQ says it outright: the GPU approach with vectors of length about $n_{rows}/8$ "takes more iterations, which is penalized by HPCG".

### Worked Example - HPCG on One Frontier GCD

*Count the bytes and flops of one CG iteration per fine-grid row, then multiply by bandwidth: that number, not the FP64 peak, is the ceiling.*

Per fine-grid row per iteration, the matrix is streamed six times: one SpMV in CG, two sweeps in pre-smoothing SYMGS, one residual SpMV, two sweeps in post-smoothing SYMGS. Coarse levels add $1/8 + 1/64 + 1/512 \approx 14\%$ more of the same mix, which does not change the ratio. Each pass over a 27-nonzero row reads 27 FP64 values and 27 32-bit indices and does 27 multiply-adds:

$$\text{bytes}_{\text{matrix}} = 6 \times 27 \times (8 + 4) = 1944\ \text{B}, \qquad \text{flops}_{\text{matrix}} = 6 \times 27 \times 2 = 324$$

Adding vector traffic (each pass reads its input vector and writes its output, plus the CG dots and updates; my estimate is about 200 B and 10 flops per row):

$$I \approx \frac{334\ \text{flops}}{2144\ \text{B}} \approx 0.156\ \text{flop/B}$$

**In plain words:** HPCG does about one flop for every 6.4 bytes it moves. Every GPU of the last decade can do hundreds of flops per byte of HBM bandwidth, so HPCG is bandwidth-bound by two orders of magnitude.

**With real numbers.** An MI250X has 3.2 TB/s of HBM and 47.9 TFLOP/s of FP64 vector peak across its two GCDs ([AMD](https://www.amd.com/en/products/accelerators/instinct/mi200/mi250x.html)), so one GCD has about 1.6 TB/s and 24 TFLOP/s.

| Quantity | Value |
|---|---|
| Roofline ceiling for HPCG per GCD | $1.6\ \text{TB/s} \times 0.156 \approx 250$ GFLOP/s |
| Fraction of FP64 vector peak | $250 / 24{,}000 \approx 1.0\%$ |
| Frontier's HPCG list result, 14.05 PFLOP/s, spread over 75,264 GCDs | about 187 GFLOP/s per GCD, about 75% of the ceiling |
| Frontier's HPL, 1,353 PFLOP/s, over the same GCDs | about 18.0 TFLOP/s per GCD |

The per-GCD figures assume the list runs used all 9,408 nodes (75,264 GCDs, the count in [Kashi et al.](https://web3.arxiv.org/pdf/2507.11512)); the lists I read do not state the node count of each run. The ratio $187 / 18{,}000 \approx 1.04\%$ is exactly the HPCG/HPL ratio the list shows for Frontier ([TOP500, June 2026](https://top500.org/lists/hpcg/2026/06/)), and 187 GFLOP/s per 1.6 TB/s is 0.117 flop per byte of peak bandwidth, in line with the 0.10 to 0.11 flop per STREAM byte NVIDIA measured on every Kepler GPU in 2014 ([NVIDIA, Oct 2014](https://developer.nvidia.com/blog/optimizing-high-performance-conjugate-gradient-benchmark-gpus)).

## ***How We Got Here***
---
*HPCG has barely changed since 2014; what changed is the hardware under it and the vendor codes. HPG-MxP arrived in 2022 to ask what mixed precision can do for this kind of solver.*

```mermaid
timeline
    title HPCG and HPG-MxP
    2013 : HPCG technical specification (Heroux, Dongarra, Luszczek)
    2014 : First HPCG list at ISC14 : CUDA HPCG with ELL and multicoloring, Titan 0.322 PF
    2019 : HPCG 3.1 reference code, still current
    2022 : HPG-MxP (HPGMP) proposed at PMBS22, 1.2x on 8 Summit nodes
    2024 : NVIDIA open-sources its HPCG with Grace and heterogeneous modes
    2025 : HPG-MxP on all of Frontier at SC25, 17.23 PF, 1.6x
    2026 : CPU-only LineShine leads HPCG at 22.00 PF
```

- **2013, the specification.** HPCG defined the problem and the rules above; the original text described the preconditioner as additive Schwarz with a local SYMGS sweep and listed multigrid as a future extension ([SAND2013-8752](https://maherou.github.io/Projects/files/docs/HPCG-Specification.pdf)); the multigrid V-cycle is what the code that people run has used since (PMBS14 slides).
- **2014, the first GPU playbook.** Phillips and Fatica's CUDA HPCG went from a cuSPARSE baseline to cuSPARSE plus reordering, then custom kernels plus reordering, then custom kernels plus ELLPACK ([NVIDIA blog](https://developer.nvidia.com/blog/optimizing-high-performance-conjugate-gradient-benchmark-gpus)). On Titan's 18,648 nodes it reached 322,299 GFLOP/s final against 355,189 raw, the gap being the extra iterations and optimization time; GPU clusters were the fastest per processor on the first list (same sources).
- **2019, HPCG 3.1.** The last reference release; later downloads are vendor binaries and containers ([HPCG software](https://www.hpcg-benchmark.org/software/)).
- **2022, HPG-MxP.** Sandia and UTK proposed a GMRES-based mixed-precision benchmark on the HPCG grid. A non-optimized reference on 8 Summit nodes went from 60.2 s to 50.1 s, 1.2x, with component speedups of 1.16x for multigrid, 1.56x for SpMV and 1.39x for CGS2 ([Yamazaki et al.](https://dcs.warwick.ac.uk/pmbs/pmbs22/PMBS/talk14.pdf)).
- **2024, NVIDIA opens its code.** NVIDIA published its HPCG as NVIDIA/nvidia-hpcg in June 2024 ([Wccftech](https://wccftech.com/nvidia-open-sources-hpcg-ai-benchmark-aupports-grace-cpus-ampere-hopper-gpus/)) and described its cuSPARSE and NVPL Sparse internals in September ([NVIDIA blog](https://developer.nvidia.com/blog/accelerating-the-hpcg-benchmark-with-nvidia-math-sparse-libraries)).
- **2025, mixed precision at exascale.** ORNL's optimized HPG-MxP ran on 9,408 Frontier nodes ([Kashi et al., SC25](https://www.osti.gov/servlets/purl/3005442)).

## ***How It Works***
---
*Every HPCG optimization attacks one of three costs: the sequential Gauss-Seidel sweep, the bytes of the matrix, or the latency of communication. The iteration penalty keeps the first one honest.*

### Where the Time Goes

On a K20X with a $128^3$ local grid, NVIDIA's profile of its optimized code put SYMGS at 63% of the time (51% on the finest level, 8%, 3% and 1% on the coarser ones), SpMV at 31%, and vector updates, dot products and the optimization phase at about 2% each ([PMBS14](https://dcs.warwick.ac.uk/pmbs/pmbs14/PMBS/Workshop_Schedule_files/8-CUDAHPCG.pdf); the slide text gives 55% and 26%, the chart 63% and 31%). So the smoother on the fine grid is the target, and at scale the global reductions join it: on all of Titan, `MPI_Allreduce` for dot products took more than 10% of run time ([NVIDIA blog](https://developer.nvidia.com/blog/optimizing-high-performance-conjugate-gradient-benchmark-gpus)).

### Optimization 1 - Multicolor Gauss-Seidel

*Color the grid so that no two neighbors share a color; then all rows of one color can update at once, and a sweep becomes one parallel step per color.*

In natural order, row $i$ of a forward sweep needs the new values of rows before it, so the sweep is a sparse triangular solve with hundreds of dependency levels (see [[Sparse Triangular Solve Kernels]]). If rows are reordered by color, rows inside a color have no edges between them and can all update in parallel, reading neighbors of other colors. A 27-point stencil needs 8 colors, the 3D analogue of red-black ordering ([Kashi et al.](https://web3.arxiv.org/pdf/2507.11512)). Implementations compute the coloring on the GPU, for example with the Jones-Plassmann-Luby independent-set algorithm, and must not use the stencil's known geometry to do it (see [[Parallel Graph Coloring, MIS and Matching on GPUs]]). NVIDIA's 2014 code noted that a parallel coloring usually uses more colors than a serial greedy one and added a recoloring pass when the count got too high ([PMBS14](https://dcs.warwick.ac.uk/pmbs/pmbs14/PMBS/Workshop_Schedule_files/8-CUDAHPCG.pdf)).

```cuda
// One forward Gauss-Seidel step for the rows of one color.
// After reordering, color c owns the contiguous rows [start, end).
__global__ void gs_color(int start, int end, int n, int width,
                         const int*    __restrict__ col,   // ELL, column-major: slot k of row i at k*n + i
                         const double* __restrict__ val,
                         const double* __restrict__ diag,
                         const double* __restrict__ b,
                         double* x) {
  int i = start + blockIdx.x * blockDim.x + threadIdx.x;
  if (i >= end) return;
  double sum = b[i];
  for (int k = 0; k < width; ++k)
    sum -= val[k * n + i] * x[col[k * n + i]];  // padded slots hold value 0
  sum += diag[i] * x[i];                        // the loop also subtracted the diagonal term
  x[i] = sum / diag[i];
}
// Host: forward sweep launches colors 0..C-1 in order; backward sweep launches C-1..0.
```

Line by line:

- **Signature:** one thread per row of the current color; `width` is the ELL row width (27 here), `n` the total row count used as the column-major stride.
- **`int i = start + ...`:** the color's rows are contiguous after the symmetric permutation, so a thread maps straight to a row, and neighboring threads read neighboring addresses in each ELL slot ([[Memory Coalescing]]).
- **The loop:** computes $b_i - \sum_j a_{ij} x_j$ over every stored entry. Because no neighbor shares row $i$'s color, every $x_j$ read is either a value updated by an earlier color in this sweep or an old value, exactly what Gauss-Seidel in the new order requires.
- **`sum += diag[i] * x[i]`:** the diagonal was inside the loop, so it is added back before dividing; then $x_i = (b_i - \sum_{j \ne i} a_{ij} x_j) / a_{ii}$.
- **Host loop:** a forward sweep is $C$ kernel launches, one per color, each a full-GPU parallel step; the backward sweep runs the colors in reverse. With $C = 8$, each launch has about $n/8$ rows, the vector length the FAQ mentions.

**The cost.** The reordered Gauss-Seidel is a different, usually weaker, smoother, so CG needs more iterations than the reference 50. Official runs from the early lists needed 51 to 57 iterations (K: 51, Titan and Piz Daint: 55, Tianhe-2: 57; [PMBS14](https://dcs.warwick.ac.uk/pmbs/pmbs14/PMBS/Workshop_Schedule_files/8-CUDAHPCG.pdf)), and those extra iterations are pure loss in the score. With 8 colors the GPU has $n/8$ independent rows per step instead of the few thousand per level of a level-scheduled triangular solve, which is why everyone pays the penalty anyway.

### Optimization 2 - Storage Formats

*HPCG may use any general sparse format but none tailored to its stencil, so the winners are padded, column-major formats that give coalesced loads.*

- **ELLPACK.** Each row padded to the same width and stored column-major, so thread $i$ and thread $i+1$ read adjacent words in every slot. NVIDIA chose it in 2014 for coalesced access ([NVIDIA blog](https://developer.nvidia.com/blog/optimizing-high-performance-conjugate-gradient-benchmark-gpus)); ORNL's HPG-MxP code uses it to fill 64-wide AMD wavefronts and to drop the row-pointer array ([Kashi et al.](https://web3.arxiv.org/pdf/2507.11512)). Since interior rows all have 27 entries, padding costs little.
- **Sliced ELLPACK.** Rows grouped into slices, each padded only to its own widest row. NVIDIA's current code stores the triangular parts this way, measuring 1.2x faster SpMV and 1.7x faster triangular solves (`SpSV`) than CSR on DGX H100 ([NVIDIA, Sep 2024](https://developer.nvidia.com/blog/accelerating-the-hpcg-benchmark-with-nvidia-math-sparse-libraries)). The slice size is a run-time option (`--gss`, default 4096 on GPU ranks; [NVIDIA docs](https://docs.nvidia.com/nvidia-hpc-benchmarks/HPCG_benchmark.html)).
- **Ellpack Block Sparse (ESB).** Intel's GPU HPCG for Data Center GPU Max converts to ESB for vectorized loads and writes SpMV, triangular solve and SYMGS in SYCL's Explicit SIMD extension ([Intel oneMKL guide](https://www.intel.com/content/www/us/en/docs/onemkl/developer-guide-linux/2025-2/overview-of-the-intel-optimized-hpcg.html)).
- **What is off limits.** Diagonal or stencil formats that would drop the column indices (a third of the matrix bytes), and matrix compression; both would turn HPCG into a structured-grid benchmark ([HPCG FAQ](https://hpcg-benchmark.org/faq/index.html)).

More on these formats in [[Sparse Linear Algebra on GPUs]].

### Optimization 3 - Skipping and Fusing Work

- **A cheaper first sweep.** At the start of each V-cycle level the correction vector is zero, so the forward sweep's terms below the diagonal contribute nothing; NVIDIA's custom smoother skips that work on the first sweep ([PMBS14](https://dcs.warwick.ac.uk/pmbs/pmbs14/PMBS/Workshop_Schedule_files/8-CUDAHPCG.pdf)).
- **Gauss-Seidel as one relaxation sweep.** The reference HPG-MxP code applied the smoother as an SpMV followed by a triangular solve; ORNL replaced it with a single multicolored sweep in relaxation form ([Kashi et al.](https://web3.arxiv.org/pdf/2507.11512)).
- **Fused residual and restriction.** Since restriction is injection, only the residual at coarse-grid points is ever used. ORNL computes the smoothed residual only at those points and never stores the restriction operator ([Kashi et al.](https://web3.arxiv.org/pdf/2507.11512)), which removes most of a matrix pass per level. This is [[Kernel Fusion]] where the fused-away work is simply never done.
- **Vector updates on the device.** ORNL found the HPG-MxP reference doing mixed-precision vector operations on the host and wrote custom WAXPBY kernels (same source).

### Optimization 4 - Hiding Communication

- **Halo exchange behind interior work.** Each rank needs a one-point halo from its neighbors for SpMV and the smoother. GPU codes compute interior rows while the boundary moves: NVIDIA copies boundary data to the host, does MPI send/receive and copies back on a separate stream ([NVIDIA, Sep 2024](https://developer.nvidia.com/blog/accelerating-the-hpcg-benchmark-with-nvidia-math-sparse-libraries)); ORNL uses a "compute" stream and a "halo" stream with one event per neighbor rank ([Kashi et al.](https://web3.arxiv.org/pdf/2507.11512)). See [[Streams, Events and Async Execution]].
- **Overlapping a reduction.** NVIDIA's 2014 code overlapped one of CG's three `MPI_Allreduce` calls with the delayed solution update; the multigrid communication was not overlapped then ([PMBS14](https://dcs.warwick.ac.uk/pmbs/pmbs14/PMBS/Workshop_Schedule_files/8-CUDAHPCG.pdf)). The rules forbid pipelined CG, so the reductions cannot be restructured away the way [[Krylov Solvers on GPUs]] describes for applications.
- **Transport choice.** NVIDIA's HPCG offers five point-to-point modes: host MPI, host `MPI_Alltoallv`, CUDA-aware MPI, CUDA-aware `MPI_Alltoallv` and NCCL (`--p2p 0` to `4`), plus UCX affinity and transport flags ([NVIDIA docs](https://docs.nvidia.com/nvidia-hpc-benchmarks/HPCG_benchmark.html); see [[UCX and UCXX for GPU Communication]] and [[Multi-GPU Communication - NVLink and NCCL]]).

### Optimization 5 - Using the CPU Too

On Grace Hopper, NVIDIA runs one MPI rank per GPU and one or more on the Grace CPU. The GPU and CPU local grids differ only in $x$, so $y$ and $z$ match and the halo stays one point; on GH200 the GPU's grid is 16x the CPU's. Heterogeneous mode was 5% faster than GPU-only, and 17.4x faster than the official CPU-only run on the same GH200 ([NVIDIA, Sep 2024](https://developer.nvidia.com/blog/accelerating-the-hpcg-benchmark-with-nvidia-math-sparse-libraries)). The mode, split dimension and size ratio are flags (`--exm`, `--ddm`, `--g2c`, `--lpm`) ([NVIDIA docs](https://docs.nvidia.com/nvidia-hpc-benchmarks/HPCG_benchmark.html)). The small gain is what the roofline predicts: Grace's LPDDR5X adds little bandwidth next to the GPU's HBM (see [[Coherent CPU-GPU Superchips]]).

### Vendor Implementations

| Code | Hardware | What it does | Source |
|---|---|---|---|
| NVIDIA HPCG (NVIDIA/nvidia-hpcg, also in the HPC-Benchmarks container) | Ampere, Hopper, Grace Hopper, Grace Blackwell, Grace CPU | cuSPARSE and NVPL Sparse `SpMV`/`SpSV`, sliced ELL, graph-coloring reorder, `cusparseSpSV_UpdateMatrix`, stream overlap, NCCL or CUDA-aware MPI, CPU+GPU split, optional GPU L2 compression (`--l2cmp`) | [NVIDIA blog](https://developer.nvidia.com/blog/accelerating-the-hpcg-benchmark-with-nvidia-math-sparse-libraries), [docs](https://docs.nvidia.com/nvidia-hpc-benchmarks/HPCG_benchmark.html) |
| rocHPCG | AMD Instinct GPUs (HIP, ROCm 4.1+) | HIP kernels with rocPRIM; options for memory management and defragmentation; notes that high memory occupancy performs better on AMD; suggests 1860 s runs to clear the 1800 s rule | [rocHPCG README](https://github.com/rocm/rochpcg) |
| Intel optimized HPCG (oneMKL) | Xeon (AVX2, AVX-512) and Data Center GPU Max | CPU: inspector-executor Sparse BLAS for SpMV, SpTRSV, SYMGS. GPU: SYCL with ESIMD kernels, symmetric permutation for SYMGS parallelism, ESB format | [Intel guide](https://www.intel.com/content/www/us/en/docs/onemkl/developer-guide-linux/2025-2/overview-of-the-intel-optimized-hpcg.html) |
| ORNL HPG-MxP | NVIDIA and AMD GPUs (CUDA/HIP device abstraction) | JPL multicoloring on GPU, ELL, fused residual-restriction, two-stream halo overlap, batched CGS2 as transposed GEMV | [Kashi et al.](https://web3.arxiv.org/pdf/2507.11512) |

The rocHPCG README describes few of its internal kernels; I did not find a primary AMD write-up of its coloring and format choices, so they are not listed here.

### HPG-MxP - Rules and Where Its Speedup Comes From

*HPG-MxP keeps HPCG's grid and multigrid but swaps CG for GMRES iterative refinement, so the expensive inner solve can run in lower precision while the answer still reaches FP64 accuracy.*

**Rules** ([Yamazaki et al.](https://dcs.warwick.ac.uk/pmbs/pmbs22/PMBS/talk14.pdf); [Kashi et al.](https://ar5iv.labs.arxiv.org/html/2507.11512)):

- **Problem.** The HPCG 27-point grid, optionally nonsymmetric (advection-diffusion); the symmetric version has 26 on the diagonal and $-1$ off it, weakly diagonally dominant. $b = A \cdot \mathbf{1}$, $x_0 = 0$.
- **Solver.** Right-preconditioned GMRES-IR with restart 30 and classical Gram-Schmidt with reorthogonalization (CGS2). Residual and solution updates must be FP64; everything else may use any precision.
- **Preconditioner.** One geometric multigrid V-cycle, three coarsenings, one forward Gauss-Seidel sweep as pre- and post-smoother; restriction is injection and prolongation its transpose. Matrix scaling is not allowed; permutation is allowed but penalized through iterations.
- **Validation.** On a fixed problem (by default all GPUs of one node), run FP64 GMRES and mixed GMRES-IR until the residual drops 9 orders of magnitude, recording $n_d$ and $n_{ir}$.
- **Score.** $F = F_{raw} \times \min(1, n_d / n_{ir})$, where $F_{raw}$ counts flops of all precisions equally. Fewer iterations earn no bonus. The official run is 1800 s, followed by an FP64 GMRES run of the same length labelled "double".

**Where the 1.6x comes from.** Single precision halves the bytes of the matrix and the Krylov basis, so the theoretical ceiling for an FP64/FP32 mix is 2x. On one Frontier node, $n_d = 2305$ and $n_{ir} = 2382$, a penalty of 0.968. The largest gain came from CGS2: ORNL batched the inner products into transposed GEMV calls, a dense BLAS-2 step that benefits most from FP32 ([Kashi et al.](https://web3.arxiv.org/pdf/2507.11512)). Full Frontier (9,408 nodes, 75,264 GCDs) reached 17.23 PFLOP/s with 78% weak-scaling efficiency, about 1.6x the penalized double run; HPCG on the same nodes gave 10.4 PFLOP/s, which the authors warn is not directly comparable because the solvers differ (same source). FP16 and BF16 were left as future work ([OSTI version](https://www.osti.gov/servlets/purl/3005442)).

Compare HPL-MxP, where El Capitan gets 9.2x over FP64 HPL ([[Mixed-Precision Iterative Refinement and HPL-MxP]]): dense LU can move its flops onto low-precision tensor cores, while a sparse solver can only save bytes, so mixed precision buys at most the ratio of word sizes.

### Reading HPCG to HPL Ratios

*The HPCG/HPL ratio mostly measures the machine's bytes per flop, not how well HPCG was tuned. To judge the software, divide HPCG by memory bandwidth instead.*

A rough model: HPCG $\approx I_{eff} \cdot B$ and HPL $\approx e \cdot P$, where $B$ is memory bandwidth, $P$ FP64 peak, $I_{eff}$ the achieved flops per byte (about 0.10 to 0.12 for good GPU codes, per the [[#Worked Example - HPCG on One Frontier GCD|worked example]]) and $e$ HPL efficiency. So

$$\frac{\text{HPCG}}{\text{HPL}} \approx \frac{I_{eff}}{e} \cdot \frac{B}{P}$$

**In plain words:** the ratio is the machine balance $B/P$ (bytes per flop) scaled by two efficiencies. Ratios from the June 2026 HPCG list ([TOP500](https://top500.org/lists/hpcg/2026/06/)) with balance from vendor figures:

| System | Node or chip | $B/P$ (B/flop, FP64 vector) | HPCG / HPL |
|---|---|---|---|
| Fugaku | A64FX: 1,024 GB/s, 3.38 TFLOP/s ([RIKEN](https://www.r-ccs.riken.jp/en/fugaku/about/)) | 0.30 | 3.6% |
| CHIE-4 | B200: 8 TB/s, about 37 TFLOP/s ([[Blackwell Architecture]]) | about 0.22 | 2.8% |
| Leonardo | A100 | | 1.3% |
| LUMI / Frontier | MI250X GCD: 1.6 TB/s, 24 TFLOP/s | 0.067 | 1.2% / 1.04% |
| HPC7 / El Capitan | MI300A: 5.3 TB/s, 61.3 TFLOP/s ([[AMD MI300A and APU Programming]]) | 0.086 | 1.04% / 0.96% |
| LineShine | LX2 Arm CPU, 32 GB HBM per socket at up to 4 TB/s, no GPU | | 1.0% |
| Alps | GH200 | | 0.84% |
| Aurora | Data Center GPU Max | | 0.55% |

```mermaid
xychart-beta
    title "HPCG as a percent of HPL, June 2026 list"
    x-axis ["Fugaku", "CHIE-4", "Leonardo", "LUMI", "Frontier", "HPC7", "LineShine", "El Capitan", "Alps", "Aurora"]
    y-axis "HPCG / HPL (%)" 0 --> 4
    bar [3.6, 2.8, 1.3, 1.2, 1.04, 1.04, 1.0, 0.96, 0.84, 0.55]
```

How to read it:

- **Balance explains most of it.** Fugaku's 4.5x higher bytes per flop than an MI250X GCD gives about 3.5x the ratio. B200's reduced FP64 makes CHIE-4 look good on this ratio, not better HPCG software.
- **Same chip, same ratio.** Frontier and LUMI (MI250X) and El Capitan and HPC7 (MI300A) land within 0.2 points of each other, so differences between chips matter more than tuning.
- **Low outliers point at the software or the system.** Aurora's 0.55% is about half of what its peers show; the model above cannot tell whether HPCG efficiency, HPL efficiency or the GPU's bandwidth is responsible, so treat it as a question, not a verdict.
- **The HPCG list's own "fraction of peak"** is HPCG divided by Rpeak ([HPCG FAQ](https://hpcg-benchmark.org/faq/index.html)), which folds in the same balance effect.
- **For software efficiency** compare HPCG per node to STREAM per node: NVIDIA's 2014 codes sat at 0.10 to 0.11 flop per STREAM byte on four different GPUs ([NVIDIA blog](https://developer.nvidia.com/blog/optimizing-high-performance-conjugate-gradient-benchmark-gpus)), and Frontier's list result works out to about 0.12 per peak byte.

## ***Where It Is Now***
---
*As of December 2026, HPCG's top spot belongs to a CPU-only machine with HBM, the GPU leaders sit at about 1% of their HPL, and mixed precision for sparse solvers exists as a benchmark and one big published run but not yet as a ranked list.*

**HPCG, November 2026 (SC26).** LineShine "continues to lead HPCG at 22.00 HPCG-Petaflop/s", followed by El Capitan and Fugaku; HANGANG, a GH200 system, is No. 8 at 4.29 ([HPCwire, Nov 2026](https://hpcwire.com/off-the-wire/top500-leadership-holds-steady-as-new-system-turnover-falls-to-a-historic-low)). With 342.6 PFLOP/s of HPL ([HPCwire, Nov 16 2026](https://www.hpcwire.com/2026/11/16/no-change-at-the-top-of-top500-lineshine-still-no-1/)), HANGANG's ratio is about 1.25%. The June 2026 list, which has full figures, had LineShine 22.00, El Capitan 17.41, Fugaku 16.00, Frontier 14.05, then HPC7 (MI300A) 5.95 and Aurora 5.61; JUPITER Booster had not submitted an HPCG result ([TOP500](https://top500.org/lists/hpcg/2026/06/)).

- **A CPU leads.** LineShine has no accelerators: two Armv9 LX2 processors per node, 304 cores each with SVE and SME, 32 GB of on-package HBM at up to 4 TB/s plus DDR5 ([Tom's Hardware](https://tomshardware.com/tech-industry/supercomputers/china-tops-the-top500-with-a-cpu-only-supercomputer-ending-el-capitans-reign)). Its HPCG/HPL ratio is the same 1% as the GPU machines, which supports reading HPCG as a bandwidth benchmark: put enough HBM bandwidth behind any processor and it scores.
- **HPL-MxP, November 2026.** El Capitan 16.7 EFLOP/s, Aurora 11.6, Frontier 11.4 ([HPCwire](https://hpcwire.com/off-the-wire/top500-leadership-holds-steady-as-new-system-turnover-falls-to-a-historic-low)); LineShine was fourth in June at 7.92 ([Tom's Hardware](https://tomshardware.com/tech-industry/supercomputers/china-tops-the-top500-with-a-cpu-only-supercomputer-ending-el-capitans-reign)).
- **HPG-MxP.** I found no ranked HPG-MxP list as of December 2026; the largest published run is ORNL's 17.23 PFLOP/s on full Frontier at SC25 ([Kashi et al.](https://www.osti.gov/servlets/purl/3005442)).
- **Vendor code.** NVIDIA's HPCG ships for x86 GPU systems and for Grace Hopper, Grace Blackwell and Grace CPU, with CPU-only, GPU-only and heterogeneous modes ([NVIDIA docs](https://docs.nvidia.com/nvidia-hpc-benchmarks/HPCG_benchmark.html)). The reference code is still 3.1 (March 2019).
- **The FP64 squeeze.** Blackwell Ultra cuts FP64 to about 1 TFLOP/s ([[Blackwell Architecture]]). HPCG's rules require FP64 arithmetic but it is bandwidth-bound, so a chip with little FP64 but lots of HBM could still post a fair HPCG score while losing HPL; no such result has been submitted that I found.

## ***Trade-offs & Open Problems***
---
*Each HPCG optimization trades something, usually iterations or memory, and the benchmark's own rules raise the question of how far its tricks carry to real applications.*

| Optimization | Gain | Cost |
|---|---|---|
| Multicolor SYMGS (8 colors) | $n/8$-way parallelism per step instead of a level-scheduled solve | Weaker smoother: 51 to 57 iterations instead of 50, uncredited; coloring setup time is counted |
| ELL / sliced ELL | Coalesced loads; 1.2x SpMV, 1.7x SpSV vs CSR on H100 | Padding on boundary rows; slice size to tune |
| Fused residual-restriction, cheaper first sweep | Removes most of a matrix pass per level | Custom kernels per format and vendor |
| Stream overlap of halos | Hides neighbor exchange | Needs enough interior work; coarse levels have little |
| CPU+GPU split | 5% on GH200 | Load-balance tuning per node type |
| Mixed precision (HPG-MxP only) | Up to 2x fewer bytes; 1.6x achieved | Penalty if refinement needs more iterations; FP64 updates stay |

Open problems:

- **Does HPCG predict applications?** Its grid is regular and its matrix fixed, so the tuned codes are close to a best case for SpMV and smoothing; unstructured problems need [[Algebraic Multigrid on GPUs]], with irregular coarsening and [[Sparse Matrix-Matrix Multiplication (SpGEMM) on GPUs|SpGEMM]] setup that HPCG never exercises.
- **Coarse levels and reductions at scale.** Coarse grids cannot fill a GPU and every CG iteration ends in global reductions, so weak scaling falls off (78% for HPG-MxP on full Frontier); the rules forbid the pipelined or s-step CG that applications would use to hide this.
- **Hardware compression versus the rules.** NVIDIA's code has an option to turn on GPU L2 cache compression (`--l2cmp`) while the FAQ forbids compressing the matrix data; the pages I read do not say how the two are reconciled for official runs.
- **Lower precision in HPG-MxP.** FP16 and BF16 remain future work; a sparse solver gains only from fewer bytes, and half precision risks more refinement iterations and the penalty ([OSTI version](https://www.osti.gov/servlets/purl/3005442); [[Low-Precision Formats - FP8, FP4 and MX]]).
- **An HPG-MxP list.** Without ranked submissions, the benchmark is a research tool rather than a ranking, unlike HPL-MxP.
- **Comparability.** HPCG and HPG-MxP numbers on the same machine (14.05 vs 17.23 PFLOP/s on Frontier) are not comparable, because one counts FP64 CG flops and the other counts mixed-precision GMRES flops.

## ***Resources***
---
*The specification and FAQ define the rules; the NVIDIA and ORNL write-ups are the best public accounts of what an optimized GPU version does.*

**Definition and rules**
- [HPCG Benchmark Technical Specification](https://maherou.github.io/Projects/files/docs/HPCG-Specification.pdf), Heroux, Dongarra, Luszczek, SAND2013-8752.
- [HPCG Benchmark: a New Metric for Ranking High Performance Computing Systems](https://library.eecs.utk.edu/files/ut-eecs-15-736.pdf), Dongarra, Heroux, Luszczek, 2015.
- [HPCG FAQ](https://hpcg-benchmark.org/faq/index.html) and [HPCG software releases](https://www.hpcg-benchmark.org/software/).

**GPU implementations**
- [Optimizing the High Performance Conjugate Gradient Benchmark on GPUs](https://developer.nvidia.com/blog/optimizing-high-performance-conjugate-gradient-benchmark-gpus), Fatica and Phillips, NVIDIA, Oct 2014, and the [PMBS14 slides](https://dcs.warwick.ac.uk/pmbs/pmbs14/PMBS/Workshop_Schedule_files/8-CUDAHPCG.pdf).
- [Accelerating the HPCG Benchmark with NVIDIA Math Sparse Libraries](https://developer.nvidia.com/blog/accelerating-the-hpcg-benchmark-with-nvidia-math-sparse-libraries), Almasri, Shustrov, Linford, NVIDIA, Sep 2024; [NVIDIA HPCG docs](https://docs.nvidia.com/nvidia-hpc-benchmarks/HPCG_benchmark.html); [open-source announcement](https://wccftech.com/nvidia-open-sources-hpcg-ai-benchmark-aupports-grace-cpus-ampere-hopper-gpus/).
- [rocHPCG](https://github.com/rocm/rochpcg) and [Intel optimized HPCG](https://www.intel.com/content/www/us/en/docs/onemkl/developer-guide-linux/2025-2/overview-of-the-intel-optimized-hpcg.html).

**HPG-MxP**
- [High Performance GMRES Mixed Precision benchmark](https://dcs.warwick.ac.uk/pmbs/pmbs22/PMBS/talk14.pdf), Yamazaki, Loe, Glusa, Rajamanickam, Luszczek, Dongarra, PMBS22.
- [Scaling the memory wall using mixed-precision - HPG-MxP on an exascale machine](https://ar5iv.labs.arxiv.org/html/2507.11512), Kashi et al., ORNL, SC25 ([PDF](https://web3.arxiv.org/pdf/2507.11512), [OSTI](https://www.osti.gov/servlets/purl/3005442)).

**Lists and hardware**
- [HPCG list, June 2026](https://top500.org/lists/hpcg/2026/06/), [November 2025](https://top500.org/lists/hpcg/2025/11/), [SC26 announcement](https://hpcwire.com/off-the-wire/top500-leadership-holds-steady-as-new-system-turnover-falls-to-a-historic-low).
- [LineShine architecture](https://tomshardware.com/tech-industry/supercomputers/china-tops-the-top500-with-a-cpu-only-supercomputer-ending-el-capitans-reign), Tom's Hardware, June 2026; [MI250X specs](https://www.amd.com/en/products/accelerators/instinct/mi200/mi250x.html); [Fugaku specs](https://www.r-ccs.riken.jp/en/fugaku/about/).

## ***Related Notes***
---
*HPCG is a benchmark built from the sparse kernels and solvers covered elsewhere in the vault; these notes explain the pieces.*

- [[Krylov Solvers on GPUs]] — CG and GMRES on GPUs, and the roofline behind HPCG's 1% of HPL.
- [[Mixed-Precision Iterative Refinement and HPL-MxP]] — GMRES-IR and HPL-MxP, the dense sibling of HPG-MxP.
- [[Algebraic Multigrid on GPUs]] — Multigrid for unstructured problems, HPCG's geometric V-cycle generalized.
- [[Incomplete Factorization Preconditioners on GPUs]] — Multicoloring and level scheduling for the same triangular dependencies.
- [[Sparse Triangular Solve Kernels]] — The exact solves that multicolor Gauss-Seidel avoids.
- [[Parallel Graph Coloring, MIS and Matching on GPUs]] — Jones-Plassmann-Luby and the colorings HPCG codes use.
- [[Sparse Linear Algebra on GPUs]] — CSR, ELL and sliced ELL, and cuSPARSE `SpMV`/`SpSV`.
- [[Sparse Matrix-Matrix Multiplication (SpGEMM) on GPUs]] — The AMG setup cost HPCG never measures.
- [[Roofline Model and Arithmetic Intensity]] — Why bandwidth sets the HPCG ceiling.
- [[Benchmarking GPU Kernels Correctly]] — Timing, warm-up and validation discipline for any benchmark run.
- [[Memory Coalescing]] — Why column-major ELL suits one thread per row.
- [[Kernel Fusion]] — Fused residual and restriction.
- [[Streams, Events and Async Execution]] — The stream overlap of halo exchange.
- [[UCX and UCXX for GPU Communication]] — The transport under CUDA-aware MPI options in NVIDIA's HPCG.
- [[Multi-GPU Communication - NVLink and NCCL]] — NCCL as a halo-exchange backend.
- [[Coherent CPU-GPU Superchips]] — Grace Hopper, where HPCG splits the grid between CPU and GPU.
- [[AMD MI300A and APU Programming]] — El Capitan's chip, second on HPCG.
- [[Blackwell Architecture]] — B200's balance and Blackwell Ultra's FP64 cut.
- [[Low-Precision Formats - FP8, FP4 and MX]] — Formats HPG-MxP might use next.
