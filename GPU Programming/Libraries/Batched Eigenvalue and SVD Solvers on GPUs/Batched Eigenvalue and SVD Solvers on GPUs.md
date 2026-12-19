---
tags:
  - gpu-programming
  - libraries
  - eigenvalues
  - svd
  - jacobi
  - batched
  - cusolver
  - magma
  - linear-algebra
  - cuda
aliases:
  - Batched SVD on GPUs
  - Batched Eigensolvers on GPUs
  - Batched Jacobi SVD
  - One-Sided Jacobi on GPUs
  - syevjBatched
  - gesvdjBatched
status: complete
sources:
  - https://arxiv.org/pdf/2601.17979
  - https://icl.utk.edu/magma/
  - https://tanniu.github.io/files/paper20.pdf
  - https://www.sc22.supercomputing.org/presentation/index-434.htm
  - https://arxiv.org/pdf/1707.05141
  - https://arxiv.org/pdf/2308.03310
  - https://www.r-ccs.riken.jp/labs/lpnctrt/projects/eigengbatched
  - https://docs.nvidia.com/cuda/cusolver/contents.html
  - https://docs.nvidia.com/cuda/archive/9.0/pdf/CUSOLVER_Library.pdf
  - https://docs.nvidia.com/cuda/archive/12.6.3/cuda-toolkit-release-notes/index.html
  - https://icl.utk.edu/bblas/sc24/files/2-sc24-batch-linear-algebra-bof-nvidia.pdf
  - https://github.com/pytorch/pytorch/blob/main/aten/src/ATen/native/cuda/linalg/BatchLinearAlgebraLib.cpp
  - https://app.semanticdiff.com/gh/strisunshinewentingwang/pytorch/commit/d57ce8cf8989c0b737e636d8d7abe16c1f08f70b
  - https://forums.developer.nvidia.com/t/syevj-performance/178522
  - https://docs.nvidia.com/cuda/cusolverdx/get_started/functions/heev.html
  - https://docs.nvidia.com/cuda/cusolverdx/0.3.0/release_notes.html
  - https://docs.nvidia.com/cuda/mathdx/release_notes.html
  - https://rocm.docs.amd.com/projects/hipfort/en/develop/doxygen/html/interfacehipfort__rocsolver_1_1rocsolver__ssyevj__batched.html
  - https://rocm.docs.amd.com/projects/hipfort/en/develop/doxygen/html/interfacehipfort__rocsolver_1_1rocsolver__sgesvdj__batched.html
  - https://pages.mtu.edu/~struther/Courses/OLD/Other/Older/4610_09/ProjectPlans/Jacobi%20Stuff/JacobiAccuracyBeatsQR_Demmel_1992_SIAM_Mat_Anal_p1204_V13_N4.pdf
  - https://arxiv.org/pdf/2608.28952
  - https://arxiv.org/abs/physics/0610206
  - https://github.com/jaemolihm/ElectronPhonon.jl/pull/92
  - https://kellerjordan.github.io/posts/muon/
  - https://www.nvidia.com/en-us/data-center/h100/
created: 2026-11-29
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Two Routes to an Eigendecomposition|Two Routes to an Eigendecomposition]]
    - [[#Two-Sided Jacobi for Symmetric Eigenproblems|Two-Sided Jacobi for Symmetric Eigenproblems]]
    - [[#Worked Example - One Jacobi Rotation|Worked Example: One Jacobi Rotation]]
    - [[#One-Sided Jacobi for the SVD|One-Sided Jacobi for the SVD]]
    - [[#Sweeps, Orderings and Convergence|Sweeps, Orderings and Convergence]]
    - [[#Accuracy - Why Jacobi and Why Not the Gram Matrix|Accuracy: Why Jacobi, and Why Not the Gram Matrix]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Choosing a Strategy by Size|Choosing a Strategy by Size]]
    - [[#Tiny Matrices - One Thread or One Warp per Matrix|Tiny Matrices: One Thread or One Warp per Matrix]]
    - [[#Worked Example - Is a Batch of 32x32 SVDs Memory-Bound|Worked Example: Is a Batch of 32x32 SVDs Memory-Bound?]]
    - [[#Medium Matrices - Whole Matrix in Shared Memory|Medium Matrices: Whole Matrix in Shared Memory]]
    - [[#Larger Matrices - Blocked One-Sided Jacobi|Larger Matrices: Blocked One-Sided Jacobi]]
    - [[#Masking Converged Matrices|Masking Converged Matrices]]
    - [[#The Reduction Route - Tridiagonalize per Warp|The Reduction Route: Tridiagonalize per Warp]]
    - [[#Libraries|Libraries]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Thousands of small eigenproblems or SVDs at once are a different job from one big one: the parallelism is across matrices, so the old, "slow" Jacobi method beats the LAPACK workhorses. The hard parts are sizes just past what fits on chip, matrices that converge at different speeds, and vendor routines that stop at 32.*

- **The workload.** Many independent small symmetric eigenproblems ($A = Q \Lambda Q^T$) or SVDs ($A = U \Sigma V^T$): ensemble Kalman filters, hierarchical-matrix compression, electronic-structure codes, per-pixel or per-element physics ([Hasegawa et al.](https://arxiv.org/pdf/2308.03310), [Boukaram et al.](https://arxiv.org/pdf/1707.05141), [ElectronPhonon.jl](https://github.com/jaemolihm/ElectronPhonon.jl/pull/92)).
- **Why Jacobi.** Jacobi methods kill one off-diagonal pair at a time with a plane rotation, and $n/2$ disjoint pairs can be rotated at once. They do more arithmetic than LAPACK's reduce-to-tridiagonal route, but every step is parallel, data stays on chip, and the answer is often *more* accurate ([Demmel & Veselić 1992](https://pages.mtu.edu/~struther/Courses/OLD/Other/Older/4610_09/ProjectPlans/Jacobi%20Stuff/JacobiAccuracyBeatsQR_Demmel_1992_SIAM_Mat_Anal_p1204_V13_N4.pdf)).
- **Size tiers.** Up to about 12: one thread per matrix in registers. Up to about 32: one warp per matrix. Up to what fits in [[Shared Memory and Bank Conflicts|shared memory]]: one block per matrix. Beyond: **blocked one-sided Jacobi**, which turns each step into [[Batched Small-Matrix Linear Algebra|batched]] GEMMs plus a tiny eigensolve ([Abdelfattah & Fasi 2026](https://arxiv.org/pdf/2601.17979), [Xiao et al., SC22](https://tanniu.github.io/files/paper20.pdf)).
- **The cliff.** cuSOLVER's batched Jacobi routines `syevjBatched` and `gesvdjBatched` are for $n \le 32$; PyTorch only routes to them below that line ([PyTorch](https://github.com/pytorch/pytorch/blob/main/aten/src/ATen/native/cuda/linalg/BatchLinearAlgebraLib.cpp)). On an A100 a batch of 16,384 FP32 eigenproblems took 4.1 ms at size 32 and 922.8 ms at size 48 ([Hasegawa et al.](https://arxiv.org/pdf/2308.03310)).
- **Where it is now (Nov 2026).** MAGMA 2.10 (Feb 2026) ships a blocked one-sided Jacobi batch SVD that is 2.2 to 33.4× faster than cuSOLVER on very small FP64 matrices on GH200 and covers sizes cuSOLVER does not ([arXiv 2601.17979](https://arxiv.org/pdf/2601.17979), [MAGMA](https://icl.utk.edu/magma/)); cuSOLVER added `XsyevBatched` (CUDA 12.6 Update 2); cuSolverDx (0.3.0 onward) puts batched `heev` and `gesvd` inside your own kernel.

## ***The Problem***
---
*Small dense eigenproblems arrive in huge batches in simulation, statistics and machine learning. A single LAPACK call per matrix wastes the GPU, and the classic algorithm for one big matrix is the wrong shape for thousands of small ones.*

Where batches of small eigenproblems and SVDs come from:

| Source | What is decomposed | Typical shape |
|---|---|---|
| Ensemble data assimilation (LETKF) | An $M \times M$ symmetric matrix per grid point, $M$ = ensemble size | $M$ = 16 to 64, batch = number of grid points, e.g. $128^2$ ([Hasegawa et al.](https://arxiv.org/pdf/2308.03310)) |
| Hierarchical ($\mathcal{H}^2$) matrix compression | SVDs of leaf bases and transfer matrices, level by level | Leaf size 64, rank 64, batches per tree level ([Boukaram et al.](https://arxiv.org/pdf/1707.05141)) |
| Electronic structure and electron-phonon codes | A small Hermitian Hamiltonian per $k$-point | 3 to a few dozen, $2^{18}$ matrices in one benchmark ([ElectronPhonon.jl](https://github.com/jaemolihm/ElectronPhonon.jl/pull/92)) |
| Data assimilation and SuiteSparse-derived tests | Square SVDs | 50 to 1024 ([W-cycle SVD](https://tanniu.github.io/files/paper20.pdf)) |
| Graphics, mechanics, physics | $3 \times 3$ symmetric tensors (stress, inertia, covariance) | Millions of $3 \times 3$ ([Kopp](https://arxiv.org/abs/physics/0610206)) |

The single-matrix algorithm ([[Dense QR and Eigensolvers on GPUs]]) reduces $A$ to tridiagonal (eigen) or bidiagonal (SVD) form with Householder reflections, solves the small banded problem with QR iteration or divide-and-conquer, then back-transforms. Half of the reduction is matrix-vector work that is memory-bound, and each step depends on the last. For one $10{,}000 \times 10{,}000$ matrix there is enough work inside each step to fill a GPU. For 10,000 matrices of size 32 there is not: each matrix is 8 KB in FP64, the whole problem fits in an L2 cache, and launch latency and serial dependencies dominate.

Two more things make batches awkward:

- **Iterations differ per matrix.** Eigensolvers and SVDs are iterative. A batch moves at the pace of its slowest member unless finished matrices are skipped.
- **Library coverage stops early.** cuSOLVER's batched Jacobi SVD is limited to $m, n \le 32$, and above 32 its batched eigensolver falls back to running non-batched kernels one matrix at a time ([Hasegawa et al.](https://arxiv.org/pdf/2308.03310)). Much real work sits at 33 to 1,000.

## ***Foundations***
---
*Everything here rests on one idea: a 2×2 rotation that zeroes one off-diagonal entry. Two-sided Jacobi applies it to $A$ for eigenvalues; one-sided Jacobi applies it to columns for the SVD; blocking applies it to whole column blocks.*

### Two Routes to an Eigendecomposition

| | Reduction route (LAPACK `syevd`, `gesvd`) | Jacobi route (`syevj`, `gesvdj`, `gesvj`) |
|---|---|---|
| Steps | Householder to tridiagonal/bidiagonal, then QR or divide-and-conquer, then back-transform | Repeated sweeps of plane rotations until off-diagonal mass is below tolerance |
| Arithmetic | Lowest known count for dense matrices | Higher; NVIDIA staff: "The asymptotic complexity of Jacobi is much higher than the SYEVD" ([NVIDIA forum](https://forums.developer.nvidia.com/t/syevj-performance/178522)) |
| Parallelism inside one matrix | Limited; each reflector depends on the last | $n/2$ independent rotations per step |
| Accuracy | Backward stable | Backward stable, and provably more accurate for small eigenvalues of positive definite matrices ([Demmel & Veselić](https://pages.mtu.edu/~struther/Courses/OLD/Other/Older/4610_09/ProjectPlans/Jacobi%20Stuff/JacobiAccuracyBeatsQR_Demmel_1992_SIAM_Mat_Anal_p1204_V13_N4.pdf)) |
| Sweet spot on GPUs | One large matrix | Many small matrices; NVIDIA says its Jacobi solver "targets small matrices (orders of 32, 64, 128, etc)" ([NVIDIA forum](https://forums.developer.nvidia.com/t/syevj-performance/178522)) |

### Two-Sided Jacobi for Symmetric Eigenproblems

Pick an off-diagonal pair $(p, q)$ of a symmetric $A$. A rotation $J$ that acts only on rows and columns $p, q$,

$$J = \begin{pmatrix} c & s \\ -s & c \end{pmatrix}\ \text{(in rows/cols } p, q), \qquad c^2 + s^2 = 1,$$

can be chosen so that $A' = J^T A J$ has $a'_{pq} = 0$. The standard choice:

$$\tau = \frac{a_{qq} - a_{pp}}{2 a_{pq}}, \qquad t = \frac{\operatorname{sign}(\tau)}{|\tau| + \sqrt{1 + \tau^2}}, \qquad c = \frac{1}{\sqrt{1+t^2}}, \quad s = t\,c,$$

and then $a'_{pp} = a_{pp} - t\,a_{pq}$, $a'_{qq} = a_{qq} + t\,a_{pq}$.

Plain reading: $t = \tan\theta$ is the smaller of the two possible rotation angles, which keeps the rotation close to the identity and the arithmetic stable. Each rotation moves the "mass" $a_{pq}^2$ from off the diagonal onto it. Repeating over all pairs drives $A$ to diagonal; the diagonal holds the eigenvalues and the product of all $J$'s holds the eigenvectors. A later rotation can refill an entry zeroed earlier, which is why the method needs several passes.

### Worked Example - One Jacobi Rotation

Take $A = \begin{pmatrix} 4 & 1 \\ 1 & 3 \end{pmatrix}$, whose eigenvalues are $\tfrac{7 \pm \sqrt{5}}{2} = 4.618$ and $2.382$.

| Quantity | Value |
|---|---|
| $\tau = (3 - 4)/(2 \cdot 1)$ | $-0.5$ |
| $t = -1 / (0.5 + \sqrt{1.25})$ | $-1 / 1.618 = -0.618$ |
| $c = 1/\sqrt{1 + 0.382}$ | $0.851$ |
| $s = t\,c$ | $-0.526$ |
| $a'_{pp} = 4 - (-0.618)(1)$ | $4.618$ |
| $a'_{qq} = 3 + (-0.618)(1)$ | $2.382$ |

For a $2 \times 2$ matrix one rotation is exact. For $n \times n$ one rotation is exact for its pair only, and a full pass over all $n(n-1)/2$ pairs is called a **sweep**.

### One-Sided Jacobi for the SVD

Hestenes' one-sided method never forms a symmetric matrix. It rotates *columns* of $A$ until they are mutually orthogonal. For columns $a_p, a_q$ define

$$\alpha = \lVert a_p \rVert^2, \qquad \beta = \lVert a_q \rVert^2, \qquad \gamma = a_p^T a_q .$$

These are the entries of the $2 \times 2$ block of $A^TA$, so the same rotation formula applies with $\zeta = (\beta - \alpha)/(2\gamma)$. Apply it to the columns: $a_p \leftarrow c\,a_p - s\,a_q$, $a_q \leftarrow s\,a_p + c\,a_q$ (and the same to $V$, which starts as $I$). When all columns are orthogonal, $AV = U\Sigma$: the column norms are the singular values $\sigma_i$, the normalized columns are $U$, and the accumulated rotations are $V$.

Plain reading: two-sided Jacobi diagonalizes $A^TA$ implicitly while only ever touching $A$. Each pair costs three dot products of length $m$ and two column updates, all of which are perfectly regular vector work, a good fit for a warp.

### Sweeps, Orderings and Convergence

- **Cyclic ordering.** Visit pairs row by row: $(1,2), (1,3), \dots$. Simple, but serial.
- **Parallel (round-robin) ordering.** Group the $n(n-1)/2$ pairs into $n-1$ rounds of $n/2$ *disjoint* pairs, like a round-robin tournament. All rotations in a round touch different columns, so they run at the same time. The blocked GPU solvers use exactly this non-pivoted round-robin ordering on block columns ([Abdelfattah & Fasi](https://arxiv.org/pdf/2601.17979)).
- **Convergence test.** A pair is left alone when it is already orthogonal to working precision. MAGMA's batch SVD rotates only when $|g_{ji}| \ge k\,u\,\sqrt{g_{ii} g_{jj}}$ with $k = 30$ and $u$ the unit roundoff ([Abdelfattah & Fasi](https://arxiv.org/pdf/2601.17979)). Worked numbers: FP64 $u = 2^{-53} \approx 1.11 \times 10^{-16}$, so $k u = 3.33 \times 10^{-15}$; FP32 $u = 2^{-24}$, $ku = 1.79 \times 10^{-6}$. Those are exactly the accuracy thresholds the paper reports.
- **Sweep count.** Cyclic Jacobi converges quadratically once off-diagonal entries are small, so the number of sweeps grows only slowly with $n$ (Golub & Van Loan, *Matrix Computations*, §8.5). In a batch, though, every matrix pays for the slowest one unless finished matrices are masked out ([[#Masking Converged Matrices]]).
- **Cost per sweep.** $O(n^3)$ arithmetic, which recent work shows can match the communication lower bounds of matrix multiplication when blocked ([Demmel et al., Aug 2026](https://arxiv.org/pdf/2608.28952)).

### Accuracy - Why Jacobi and Why Not the Gram Matrix

- **Jacobi is accurate.** Demmel and Veselić proved that, for symmetric positive definite matrices, Jacobi with a proper stopping rule computes small eigenvalues "with a uniformly better relative accuracy bound than QR, divide and conquer, traditional bisection", and showed similar results for one-sided Jacobi SVD of general matrices ([Demmel & Veselić 1992](https://pages.mtu.edu/~struther/Courses/OLD/Other/Older/4610_09/ProjectPlans/Jacobi%20Stuff/JacobiAccuracyBeatsQR_Demmel_1992_SIAM_Mat_Anal_p1204_V13_N4.pdf)). Kopp's $3 \times 3$ study found Jacobi the most accurate but also the slowest of the methods tested ([Kopp](https://arxiv.org/abs/physics/0610206)).
- **Forming $A^TA$ is the tempting shortcut.** It turns an SVD into a symmetric eigenproblem and a GEMM. The cost is that $A^TA$ has singular values $\sigma_i^2$, so the condition number is squared and small $\sigma_i$ get lost in rounding. Boukaram et al. saw exactly this: with condition number $10^7$ their Gram-matrix block Jacobi failed to converge in single precision, while the direct (QR-based) variant always converged ([arXiv 1707.05141](https://arxiv.org/pdf/1707.05141)).
- **The blocked GPU solvers use small Gram matrices safely.** They form only the $2n_b \times 2n_b$ Gram matrix of a *pair of column blocks*, use its eigenvectors as a rotation, and apply that rotation to the original columns. Errors in one step are corrected in the next sweep, so the final $U$ and $V$ come from the columns of $A$, not from the Gram matrix.

## ***How We Got Here***
---
*Jacobi's 1846 method lost to QR on serial machines, came back for parallel ones in the 1980s, and became the default for batched GPU work once batches of small problems showed up in the 2010s.*

```mermaid
timeline
    title Batched eigenvalue and SVD solvers
    1846 : Jacobi's rotation method
    1958 : Hestenes one-sided Jacobi for the SVD
    1992 : Demmel and Veselic - Jacobi more accurate than QR
    2017 : CUDA 9 cuSOLVER syevjBatched and gesvdjBatched : KBLAS batched SVD on P100
    2021 : PyTorch routes eigh to syevjBatched for n up to 32 (CUDA 11.3 U1+)
    2022 : W-cycle SVD (SC22) : EigenG-Batched (ScalAH22)
    2024 : CUDA 12.6 U2 cusolverDnXsyevBatched
    2025 : cuSolverDx 0.3.0 HEEV and GESVD in device code
    2026 : MAGMA 2.10 batch SVD : Parallel Jacobi lower bounds
```

- **1846 to 1992, the method.** Jacobi diagonalized symmetric matrices by rotations in 1846; Hestenes' 1958 one-sided form made it an SVD method, QR iteration replaced it on serial machines because it needs fewer flops, and Brent and Luk's parallel orderings followed in the 1980s (all as told in Golub & Van Loan). Those orderings and Demmel and Veselić's 1992 accuracy result ([SIAM J. Matrix Anal. Appl. 13(4)](https://pages.mtu.edu/~struther/Courses/OLD/Other/Older/4610_09/ProjectPlans/Jacobi%20Stuff/JacobiAccuracyBeatsQR_Demmel_1992_SIAM_Mat_Anal_p1204_V13_N4.pdf)) gave it two reasons to come back: parallelism and precision.
- **2017, first batched GPU solvers.** cuSOLVER in CUDA 9 listed `gesvdjBatched` and `syevjBatched` alongside the non-batched `gesvdj` and `syevj` ([CUDA 9.0 cuSOLVER](https://docs.nvidia.com/cuda/archive/9.0/pdf/CUSOLVER_Library.pdf)). KAUST's KBLAS group published batched QR and one-sided Jacobi SVD on the P100 in three tiers (registers, shared memory, block Jacobi in global memory) for hierarchical-matrix compression, passing "800/400 GFLOP/s" on 1,000 matrices of 512×512 in single/double ([Boukaram et al.](https://arxiv.org/pdf/1707.05141)).
- **2021, frameworks adopt them.** PyTorch PR #62003 gave `torch.linalg.eigh` a `syevjBatched` path "only used when `batch_size > 1` and `matrix_size <= 32`", enabled only for CUDA 11.3 Update 1 or newer because "there were known numerical issues on cusolver `syevj_batched`" before it ([PyTorch commit](https://app.semanticdiff.com/gh/strisunshinewentingwang/pytorch/commit/d57ce8cf8989c0b737e636d8d7abe16c1f08f70b)).
- **2022, beyond 32.** W-cycle SVD (SC22) made one-sided Jacobi "size-oblivious" by recursing on block pairs until they fit on chip, beating cuSOLVER's batched API by 2.6 to 10.2× at $m, n \le 32$ and 2 to 20× above it on a V100 ([Xiao et al.](https://tanniu.github.io/files/paper20.pdf)). RIKEN's EigenG-Batched did the opposite: per-warp Householder tridiagonalization and QL, for LETKF ensembles ([Hasegawa et al.](https://arxiv.org/pdf/2308.03310)).
- **2024 to 2025, vendors widen coverage.** CUDA 12.6 Update 2 added `cusolverDnXsyevBatched` "to solve uniform batched Hermitian eigenvalue problems" (with a launch bug: it "can compute an incorrect result when the batch size is at least 2" unless the workspace is zeroed) ([CUDA 12.6 release notes](https://docs.nvidia.com/cuda/archive/12.6.3/cuda-toolkit-release-notes/index.html)). NVIDIA's SC24 talk listed batched SVDJ "(n<=32, m<=32)" and SVDA performance work for CUDA 12.8 ([SC24 BoF](https://icl.utk.edu/bblas/sc24/files/2-sc24-batch-linear-algebra-bof-nvidia.pdf)). cuSolverDx 0.3.0 (MathDx 25.12) added batched HEEV, GESVD, BDSVD and HTEV in device code ([cuSolverDx 0.3.0](https://docs.nvidia.com/cuda/cusolverdx/0.3.0/release_notes.html), [MathDx](https://docs.nvidia.com/cuda/mathdx/release_notes.html)).
- **2026, MAGMA's batch SVD.** Abdelfattah and Fasi's blocked one-sided Jacobi with an inexact inner eigensolver, fused vector updates and masking shipped in MAGMA 2.10.0 ([arXiv 2601.17979](https://arxiv.org/pdf/2601.17979), [MAGMA](https://icl.utk.edu/magma/)).

## ***How It Works***
---
*A batched solver is really four solvers chosen by size: registers, a warp, a block's shared memory, and blocked Jacobi on top of batched GEMM. The reduction route is the alternative when Jacobi's extra flops start to matter.*

### Choosing a Strategy by Size

```mermaid
flowchart TD
    A[Batch of n x n problems] --> B{n <= ~12?}
    B -- yes --> T[One thread per matrix<br/>Jacobi in registers]
    B -- no --> C{n <= 32?}
    C -- yes --> W[One warp per matrix<br/>cuSOLVER syevjBatched / gesvdjBatched]
    C -- no --> D{Matrix + workspace<br/>fit in shared memory?}
    D -- yes --> S[One block per matrix<br/>single-kernel Jacobi on chip]
    D -- no --> G[Blocked one-sided Jacobi<br/>batched GEMM + small eigensolve per block pair]
    D -- "eigenvalues, n moderate" --> R[Reduction route<br/>per-warp tridiagonalize + QL]
```

The thresholds are not universal; they move with precision (complex FP64 is 16 bytes per entry), GPU shared memory size and whether vectors are wanted. The numbers above come from the sources in the next subsections.

### Tiny Matrices - One Thread or One Warp per Matrix

**One thread per matrix.** For $n$ up to about a dozen, a whole matrix fits in one thread's registers or local memory and needs no communication. ElectronPhonon.jl (Oct 2026) replaced cuSOLVER's `heevjBatched` with a one-thread cyclic complex Jacobi for $n \le 12$: on an A100, 130 ns down to 3.8 ns per $3 \times 3$ matrix and 3,240 ns down to 598 ns at $n = 12$; at $n = 16$ Jacobi was slower than cuSOLVER on an H100, which set the cutoff ([PR #92](https://github.com/jaemolihm/ElectronPhonon.jl/pull/92)). The same PR removed a hidden cost: the Julia wrapper read the `info` array back to the host after each chunk of $2^{16}$ matrices, a blocking sync that detected nothing ([PR #92](https://github.com/jaemolihm/ElectronPhonon.jl/pull/92)). For $3 \times 3$ specifically, closed-form (Cardano) eigenvalues are more than 2× faster than iterative methods but can become inaccurate when entries differ greatly in size; Kopp's hybrid falls back to QL when that risk is detected ([Kopp](https://arxiv.org/abs/physics/0610206)).

**One warp per matrix.** For $n \le 32$, give each matrix row to one lane. Dot products become warp reductions with shuffles ([[Warp Divergence and Warp-Level Primitives]]), and a column rotation is two multiply-adds per lane. A sketch of one one-sided Jacobi step for column pair $(p, q)$:

```cuda
// Lane i holds row i of columns p and q of A (ap, aq) and of V (vp, vq).
// Rows beyond m are zero-padded so every lane takes part.
__device__ void rotate_pair(double &ap, double &aq, double &vp, double &vq, double tol)
{
    double alpha = ap * ap, beta = aq * aq, gamma = ap * aq;
    for (int off = 16; off > 0; off >>= 1) {                 // butterfly sums over 32 lanes
        alpha += __shfl_xor_sync(0xffffffff, alpha, off);
        beta  += __shfl_xor_sync(0xffffffff, beta,  off);
        gamma += __shfl_xor_sync(0xffffffff, gamma, off);
    }
    if (fabs(gamma) <= tol * sqrt(alpha * beta)) return;     // pair already orthogonal
    double zeta = (beta - alpha) / (2.0 * gamma);
    double t = copysign(1.0, zeta) / (fabs(zeta) + sqrt(1.0 + zeta * zeta));
    double c = rsqrt(1.0 + t * t), s = c * t;
    double ap_new = c * ap - s * aq;  aq = s * ap + c * aq;  ap = ap_new;  // rotate A's columns
    double vp_new = c * vp - s * vq;  vq = s * vp + c * vq;  vp = vp_new;  // and V's columns
}
```

Line by line:
- Each lane squares and multiplies its own entries: its share of $\lVert a_p\rVert^2$, $\lVert a_q\rVert^2$ and $a_p^T a_q$.
- The `__shfl_xor_sync` loop adds those shares across the 32 lanes in five steps; afterwards every lane holds the full sums, so no shared memory is needed.
- The `if` is the convergence test from [[#Sweeps, Orderings and Convergence]]; `tol` would be $k u$, e.g. $30 \times 2^{-53}$. Every lane computes the same sums, so the branch is uniform and causes no divergence.
- `zeta`, `t`, `c`, `s` are the rotation formulas, computed redundantly by every lane (cheaper than broadcasting).
- The last two lines rotate the two columns of $A$ and of $V$, one row per lane.

A full sweep calls this for every pair; a round-robin schedule lets a block with several warps work on disjoint pairs at once. The KBLAS register kernel found that this redundant per-lane convergence and rotation math dominated at about 1,900 cycles, and that registers spill above size 30 ([Boukaram et al.](https://arxiv.org/pdf/1707.05141)) ([[Register Pressure and Spilling]]).

### Worked Example - Is a Batch of 32x32 SVDs Memory-Bound

Take 10,000 FP64 matrices of $32 \times 32$ on an H100 SXM (34 TFLOPS FP64 non-Tensor, 3.35 TB/s HBM3 ([NVIDIA](https://www.nvidia.com/en-us/data-center/h100/))).

| Step | Arithmetic | Result |
|---|---|---|
| Flops per pair | 3 dot products ($6m$) + rotate $A$ ($6m$) + rotate $V$ ($6n$) | $12 \cdot 32 + 6 \cdot 32 = 576$ |
| Pairs per sweep | $n(n-1)/2$ | 496 |
| Flops per sweep | $496 \times 576$ | 0.29 Mflop |
| Flops per matrix, assuming 8 sweeps | $8 \times 0.29$ M | 2.3 Mflop |
| Bytes per matrix | read $A$ (8 KB), write $U$ (8 KB), $V$ (8 KB), $\Sigma$ (0.25 KB) | ≈ 24 KB |
| Arithmetic intensity | $2.3\text{M} / 24\text{K}$ | ≈ 94 flop/byte |
| H100 ridge point | $34 / 3.35$ | ≈ 10 flop/byte |

Plain reading: if each matrix is read once and stays on chip for all its sweeps, the job is nine times past the [[Roofline Model and Arithmetic Intensity|roofline]] ridge, so HBM is not the limit. The whole batch moves 240 MB (about 73 µs of HBM time) and needs 23 GFLOP (about 0.7 ms at peak). In practice neither bound is reached: dependent shuffles, square roots and divides make these kernels latency-bound, which is why occupancy and how many pairs run at once matter more than bandwidth ([[Occupancy and Latency Hiding]]). The picture flips if a solver re-reads the matrix from global memory every sweep; then eight sweeps cost eight trips to HBM.

### Medium Matrices - Whole Matrix in Shared Memory

Once $n$ passes 32, a warp per row no longer covers a column, but the matrix may still fit in shared memory. Then a thread block loads it once, runs every sweep on chip, and writes $U$, $\Sigma$, $V$ once:

- KBLAS's shared-memory kernel kept the whole matrix in up to 48 KB, gave each column pair a warp, and scaled until $64 \times 64$, where it hit the 1,024-thread block limit ([Boukaram et al.](https://arxiv.org/pdf/1707.05141)).
- MAGMA's single-kernel path is an unblocked one-sided Jacobi kernel used whenever the matrix and workspace fit in shared memory, reading the input once and writing the outputs once ([Abdelfattah & Fasi](https://arxiv.org/pdf/2601.17979)).
- W-cycle SVD gives each column pair $\alpha \in \{1, \tfrac12, \tfrac14, \tfrac18\}$ warps, chosen by a GCD rule or a decision tree, so small columns do not waste lanes ([Xiao et al.](https://tanniu.github.io/files/paper20.pdf)).

How big can "fits" get? Hopper gives one block up to 227 KB of shared memory ([[Shared Memory and Bank Conflicts]]). One-sided Jacobi needs $A$ and $V$: $2 \times 8 n^2$ bytes in FP64, so $n \le \sqrt{227{,}000/16} \approx 119$. Complex FP64 halves that area again, to about 84.

### Larger Matrices - Blocked One-Sided Jacobi

Beyond shared memory, rotate *blocks* of columns instead of single columns. Split $A$ into $\ell = \lceil n/n_b \rceil$ block columns of width $n_b$ and, for each pair $(i, j)$ in a round-robin round:

```mermaid
flowchart LR
    subgraph Round["One round: l/2 disjoint block pairs per matrix, all matrices at once"]
        G["Gram matrix<br/>G = [Ai Aj]^H [Ai Aj]<br/>(3 batched GEMMs)"] --> E["Batched 2nb x 2nb<br/>two-sided Jacobi eigensolve<br/>(one sweep only)"]
        E --> U["Fused update<br/>[Ai Aj] <- [Ai Aj] W<br/>[Vi Vj] <- [Vi Vj] W"]
    end
    U --> M{"Pair converged?<br/>(W was identity)"}
    M -- yes --> K["Mask matrix out of<br/>later rounds"]
    M -- no --> Round
```

1. **Gram matrix.** Form $G = [A_i\ A_j]^H [A_i\ A_j]$, a $2n_b \times 2n_b$ Hermitian matrix, with three concurrent batched GEMMs ($A_i^H A_i$, $A_j^H A_i$, $A_j^H A_j$) ([Abdelfattah & Fasi](https://arxiv.org/pdf/2601.17979)).
2. **Small eigensolve.** Compute $G = W \Lambda W^H$ with a batched two-sided Jacobi eigensolver that fits in shared memory.
3. **Update.** Multiply the block columns of $A$ and $V$ by $W$. This orthogonalizes the two blocks against each other.

W-cycle SVD adds recursion: if even the Gram matrix does not fit, split the block pair into narrower blocks and run Jacobi on that, giving a "W"-shaped descent and return each sub-sweep; an auto-tuner picks the widths ([Xiao et al.](https://tanniu.github.io/files/paper20.pdf)).

Why this helps, in roofline terms. Forming the Gram matrix of an $m \times 2n_b$ block pair costs $2m(2n_b)^2 = 8mn_b^2$ flops and reads $m \cdot 2n_b \cdot 8$ bytes in FP64:

$$I_{\text{Gram}} = \frac{8 m n_b^2}{16 m n_b} = \frac{n_b}{2} \ \text{flop/byte}.$$

The update $[A_i\ A_j] W$ costs the same flops but reads *and* writes the block, so $I_{\text{update}} = n_b/4$. With $n_b = 32$: 16 and 8 flop/byte, either side of the H100's ridge of about 10. So the update is the memory-bound step, which is exactly what MAGMA attacks with a **fused vector update**: one kernel, each thread block owns an $m_b \times n_b$ tile, reads each block column once and keeps intermediates in registers, replacing two batched GEMM calls ([Abdelfattah & Fasi](https://arxiv.org/pdf/2601.17979)). See [[Kernel Fusion]] and [[Tiled Matrix Multiplication (GEMM)]].

Two more MAGMA choices:

- **Inexact inner eigensolver.** Run only *one sweep* of the $2n_b \times 2n_b$ eigensolver per outer step instead of solving it to convergence. The outer Jacobi corrects what is left. This alone gave 1.6 to 2.2× on both GPUs; convergence is shown empirically, because one theoretical condition (uniformly bounded cosines) is no longer enforced ([Abdelfattah & Fasi](https://arxiv.org/pdf/2601.17979)).
- **Block size is capped by shared memory.** The eigensolver needs about $8 n_b^2$ elements. For complex FP64 (16 bytes) on the MI300A's 64 KiB: $8 \cdot 22^2 \cdot 16 = 61{,}952$ bytes fits, $8 \cdot 23^2 \cdot 16 = 67{,}712$ does not, so $n_b \le 22$ ([Abdelfattah & Fasi](https://arxiv.org/pdf/2601.17979)).

For tall-skinny matrices ($m \gg n$), do a batched QR first, take the SVD of the small $R$, and recover $U = Q\hat U$ ([Abdelfattah & Fasi](https://arxiv.org/pdf/2601.17979)); a column-pivoted QR would speed convergence but no efficient GPU version was available to the authors.

### Masking Converged Matrices

Matrices in a batch converge after different numbers of sweeps. A naive batch runs every matrix until the slowest finishes. MAGMA detects a matrix whose inner eigensolver converged after exactly one sweep (its block Gram matrices were already diagonal, so $W = I$) and **masks** it out of later sweeps and vector updates. That added up to 14% on GH200 and 18% on MI300A on top of the fused update, for a total of up to 2.7× over the baseline design; the Gram-matrix GEMMs are *not* masked, because vendor batched BLAS has no mask argument ([Abdelfattah & Fasi](https://arxiv.org/pdf/2601.17979)). The same uniform-steps problem shows up in batched Newton and Krylov solvers ([[Batched Small-Matrix Linear Algebra]]).

### The Reduction Route - Tridiagonalize per Warp

Jacobi is not the only batched option. For eigenvalues of moderate $n$, the reduction route's lower flop count can win if each matrix gets enough threads:

- **EigenG-Batched** (RIKEN) gives each matrix a warp, packs several matrices per warp when $M < 32$ with tiled cooperative groups, and runs Householder tridiagonalization, implicit-shift QL and a blocked back-transform. On an A100 in FP32 with a batch of $128^2$ ([Hasegawa et al.](https://arxiv.org/pdf/2308.03310)):

```mermaid
xychart-beta
    title "Batched FP32 eigensolve on A100, batch 16,384 (ms, lower is better)"
    x-axis "Matrix size M" [16, 32, 48, 64]
    y-axis "Time (ms)" 0 --> 1000
    bar [0.7, 4.1, 922.8, 927.4]
    bar [1.3, 2.4, 7.8, 14.2]
```

  The first bar series is cuSOLVER `syevjBatched`, the second EigenG-Batched. cuSOLVER wins at 16 (1.86×), loses at 32 (1.71×), and falls off a cliff at 48 and 64 (118× and 65.3×) because above 32 it "calls different non-batched kernels" one matrix after another ([Hasegawa et al.](https://arxiv.org/pdf/2308.03310)).
- **cuSolverDx `heev`** computes eigenvalues "using the QR algorithm" with an intermediate tridiagonal matrix, returns them in ascending order, reports per-matrix `info` when off-diagonals of that tridiagonal fail to converge, and supports only `no_vectors` and `overwrite_vectors` ([cuSolverDx HEEV](https://docs.nvidia.com/cuda/cusolverdx/get_started/functions/heev.html)). It runs inside your kernel; see [[Device-Side Math Libraries (MathDx)]].
- **cuSOLVER `XsyevBatched`** solves uniform batches of Hermitian eigenproblems without the 32 limit; NVIDIA's release notes do not say which algorithm it uses ([CUDA 12.6 release notes](https://docs.nvidia.com/cuda/archive/12.6.3/cuda-toolkit-release-notes/index.html)).

### Libraries

| Library | Routines | Notes |
|---|---|---|
| cuSOLVER | `syevjBatched`, `gesvdjBatched` | Batched Jacobi; `gesvdjBatched` requires $m, n \le 32$ ([PyTorch](https://github.com/pytorch/pytorch/blob/main/aten/src/ATen/native/cuda/linalg/BatchLinearAlgebraLib.cpp), [SC24](https://icl.utk.edu/bblas/sc24/files/2-sc24-batch-linear-algebra-bof-nvidia.pdf)); `syevjBatched` is efficient only to 32 ([Hasegawa et al.](https://arxiv.org/pdf/2308.03310)). Sorting can be switched off only for the batched versions, and residual and sweep queries are not supported after a batched call ([CUDA 9.0 cuSOLVER](https://docs.nvidia.com/cuda/archive/9.0/pdf/CUSOLVER_Library.pdf)) |
| cuSOLVER | `gesvdaStridedBatched` | Strided batched SVD that PyTorch's dispatcher describes as "preferred for 'tall skinny' (m > n) matrices" and requires $m \ge n$; PyTorch uses it only when asked ([PyTorch](https://github.com/pytorch/pytorch/blob/main/aten/src/ATen/native/cuda/linalg/BatchLinearAlgebraLib.cpp)) |
| cuSOLVER | `XsyevBatched` | Uniform batched Hermitian eigensolver, CUDA 12.6 U2 ([release notes](https://docs.nvidia.com/cuda/archive/12.6.3/cuda-toolkit-release-notes/index.html)) |
| cuSolverDx | `heev`, `htev`, `gesvd`, `bdsvd` | Device-side, batched or not, since 0.3.0 ([cuSolverDx 0.3.0](https://docs.nvidia.com/cuda/cusolverdx/0.3.0/release_notes.html)) |
| MAGMA | `magma_?gesvj_batched` (plus a QR-first variant) | Blocked one-sided Jacobi batch SVD, CUDA and ROCm, 2.10.0 ([MAGMA](https://icl.utk.edu/magma/)) |
| rocSOLVER | `syevj_batched`, `gesvdj_batched` | Jacobi with no stated size cap; returns per-matrix `n_sweeps` and `residual`, and `info[l] = 1` when matrix $l$ did not converge ([syevj_batched](https://rocm.docs.amd.com/projects/hipfort/en/develop/doxygen/html/interfacehipfort__rocsolver_1_1rocsolver__ssyevj__batched.html), [gesvdj_batched](https://rocm.docs.amd.com/projects/hipfort/en/develop/doxygen/html/interfacehipfort__rocsolver_1_1rocsolver__sgesvdj__batched.html)); see [[ROCm and HIP]] |
| KBLAS | Batched one-sided Jacobi SVD | Competitive on tall-skinny matrices (faster than MAGMA in FP32 at small sizes), but returns no right singular vectors and does not support AMD ([Abdelfattah & Fasi](https://arxiv.org/pdf/2601.17979)) |

PyTorch's SVD dispatch is a useful map of the trade-offs: the default driver is `gesvdj`, switching to `gesvdjBatched` when $m, n \le 32$; it notes that "gesvdj driver may be numerically unstable for large sized matrix"; after the call it checks convergence (a device-host sync) and, if no driver was requested, falls back to `gesvd` for matrices that did not converge ([PyTorch](https://github.com/pytorch/pytorch/blob/main/aten/src/ATen/native/cuda/linalg/BatchLinearAlgebraLib.cpp)).

## ***Where It Is Now***
---
*As of late November 2026, the fastest batched SVD for sizes above 32 is in MAGMA, NVIDIA's batched coverage is spread over three APIs, and research is moving from "make Jacobi fast" to "make Jacobi provably communication-optimal".*

- **MAGMA 2.10.0 (Feb 26, 2026)** shipped the Abdelfattah-Fasi batch SVD ([MAGMA](https://icl.utk.edu/magma/)). Measured results ([arXiv 2601.17979](https://arxiv.org/pdf/2601.17979)):

| Test | GH200 (H200 GPU) | MI300A |
|---|---|---|
| Very small, FP64, batch 10,000 | 2.2 to 33.4× vs cuSOLVER; 1.4 to 2.6× vs KBLAS | "over two orders of magnitude" vs rocSOLVER |
| Very small, complex FP64 | 3.2 to 80.6× vs cuSOLVER | |
| Square to 1,000, batch 1,000 | Up to 5.9× vs KBLAS (FP64); 1.9 to 8.9× vs W-cycle SVD; cuSOLVER has no batched routine in this range | 4.1 to 57.7× vs rocSOLVER (FP64) |
| Tall-skinny, 16 columns | 1.2 to 1.5× vs KBLAS (FP64) | 20.5 to 123.1× vs rocSOLVER (FP64) |

  Accuracy met the $30u$ thresholds "in the large majority of cases"; right-singular-vector orthogonality slightly exceeded it in FP64 for two test families. W-cycle SVD's small-matrix interface failed most accuracy checks in the same tests ([arXiv 2601.17979](https://arxiv.org/pdf/2601.17979)).
- **cuSOLVER 13.5** (docs last updated Nov 2, 2026) still lists `gesvdjBatched`, `gesvdaStridedBatched`, `syevjBatched` and `cusolverDnXsyevBatched` ([cuSOLVER contents](https://docs.nvidia.com/cuda/cusolver/contents.html)). The non-symmetric `cusolverDnXgeev`, added in the same 12.6 U2 release, is not a batched routine ([release notes](https://docs.nvidia.com/cuda/archive/12.6.3/cuda-toolkit-release-notes/index.html)).
- **cuSolverDx**: the 0.6.0 docs (MathDx 26.10) cover `heev` with the QR algorithm ([HEEV](https://docs.nvidia.com/cuda/cusolverdx/get_started/functions/heev.html), [MathDx](https://docs.nvidia.com/cuda/mathdx/release_notes.html)). It is the NVIDIA-supported way to fuse a small eigensolve into the kernel that builds the matrix.
- **Applications are writing their own.** ElectronPhonon.jl's October 2026 switch to a one-thread Jacobi for $n \le 12$ cut a full A100 run from 36.2 s to 15.6 s, with results matching to $4.8 \times 10^{-16}$ relative ([PR #92](https://github.com/jaemolihm/ElectronPhonon.jl/pull/92)). Library routines are still tuned for the 16 to 32 range and lose badly below it.
- **Machine learning mostly avoids the SVD.** The Muon optimizer orthogonalizes each weight update with Newton-Schulz iterations instead of an SVD, which its author calls "far too slow", because Newton-Schulz iterations "can be stably run in bfloat16" as plain matrix multiplies on [[Tensor Cores]] ([Jordan](https://kellerjordan.github.io/posts/muon/); see [[Optimizers]]).
- **Theory.** Demmel, Luo, Schneider and Wang (Aug 2026) give parallel blocked Jacobi for eigenvalues and the SVD with $O(n^3/P)$ arithmetic and bandwidth-optimal $O(n^2/\sqrt{P})$ communication per sweep on a 2D layout, prove a bandwidth-latency trade-off $W \cdot S = \Omega(n^2)$, and note that the one-sided SVD version spends most of its time on matrix multiplication, which suits GPUs ([arXiv 2608.28952](https://arxiv.org/pdf/2608.28952)).

## ***Trade-offs & Open Problems***
---
*Jacobi buys parallelism and accuracy with extra flops and iteration-dependent run time. Every implementation then trades on-chip capacity against block size, and generality against the size range it is tuned for.*

| Issue | What goes wrong | What people do |
|---|---|---|
| **Flops vs parallelism** | Jacobi does more arithmetic than reduction; at large $n$ `syevj` falls behind `syevd` ([NVIDIA forum](https://forums.developer.nvidia.com/t/syevj-performance/178522)) | Jacobi for small and batched, reduction for one big matrix; EigenG-style per-warp reduction for moderate eigenvalue-only batches |
| **The 32 cliff** | cuSOLVER batched Jacobi stops being batched above 32 | MAGMA, W-cycle SVD, EigenG-Batched, `XsyevBatched`, or a custom kernel |
| **On-chip capacity** | Block size $n_b$ and the single-kernel path are capped by shared memory, worse for complex FP64 and on 64 KiB GPUs | Narrower blocks; recursion (W-cycle); [[Thread Block Clusters and Distributed Shared Memory\|cluster shared memory]] is untried in the published work |
| **Uneven convergence** | A batch runs as long as its slowest matrix | Masking (MAGMA); vendor batched BLAS has no mask, so Gram GEMMs still run |
| **Gram matrix accuracy** | Squares the condition number; fails in FP32 at $\kappa = 10^7$ | Use small block-pair Gram matrices only as rotations; QR first for tall-skinny |
| **Host syncs** | Checking `info` or convergence forces a device-host sync per call or chunk | Check on the device; defer checks; batch the readback |
| **Tiny sizes** | Library kernels tuned for 16 to 32 waste most of a warp at $n = 3$ | One thread per matrix; closed form with a fallback for $3 \times 3$ |
| **Sorting and output order** | cuSOLVER batched routines sort by default; rocSOLVER can leave order "unspecified" | Set sorting explicitly when portability matters |

Open problems:

- **Convergence proofs for the fast variants.** The one-sweep inner eigensolver is faster but drops one condition of the block-Jacobi convergence theory; it converges in tests, not by proof ([arXiv 2601.17979](https://arxiv.org/pdf/2601.17979)).
- **Column-pivoted QR on GPUs.** Preconditioning Jacobi with pivoted QR speeds convergence on CPUs; no efficient batched GPU version exists to use ([arXiv 2601.17979](https://arxiv.org/pdf/2601.17979)). See [[Dense QR and Eigensolvers on GPUs]].
- **Variable-size batches.** MAGMA's batch SVD is fixed-size; NVIDIA showed a variable-size eigensolver only as a proof of concept at SC24 ([SC24 BoF](https://icl.utk.edu/bblas/sc24/files/2-sc24-batch-linear-algebra-bof-nvidia.pdf)). Ragged batches remain a padding problem ([[Grouped GEMM and Ragged Batches]]).
- **Tensor Cores.** The blocked method is mostly GEMM, but the FP64 Tensor Core path is shrinking on new GPUs, and low-precision Jacobi needs care with accuracy ([[Floating-Point Emulation on Tensor Cores]]). W-cycle SVD lists bf16 support as future work ([Xiao et al.](https://tanniu.github.io/files/paper20.pdf)).
- **Non-symmetric batches.** Batched general eigenproblems (`geev`) have no vendor batched routine in cuSOLVER as of 13.5.

## ***Resources***
---
*Start with the MAGMA paper for the current design and the EigenG paper for the reduction alternative; Demmel and Veselić explain why Jacobi is worth the flops.*

**Batched GPU solvers**
- Abdelfattah, Fasi, [An Efficient Batch Solver for the Singular Value Decomposition on GPUs](https://arxiv.org/pdf/2601.17979) (2026): blocked one-sided Jacobi, one-sweep inner eigensolver, fused update, masking; in MAGMA 2.10.
- Xiao et al., [W-Cycle SVD: A Multilevel Algorithm for Batched SVD on GPUs](https://tanniu.github.io/files/paper20.pdf) ([SC22](https://www.sc22.supercomputing.org/presentation/index-434.htm)).
- Boukaram, Turkiyyah, Ltaief, Keyes, [Batched QR and SVD Algorithms on GPUs with Applications in Hierarchical Matrix Compression](https://arxiv.org/pdf/1707.05141) (2017): register, shared-memory and block-Jacobi tiers (KBLAS).
- Hasegawa et al., [GPU Optimization of Lattice Boltzmann Method with Local Ensemble Transform Kalman Filter](https://arxiv.org/pdf/2308.03310) (ScalAH22): EigenG-Batched vs `syevjBatched`; [EigenG-Batched project page](https://www.r-ccs.riken.jp/labs/lpnctrt/projects/eigengbatched).

**Algorithms and accuracy**
- Demmel, Veselić, [Jacobi's Method is More Accurate than QR](https://pages.mtu.edu/~struther/Courses/OLD/Other/Older/4610_09/ProjectPlans/Jacobi%20Stuff/JacobiAccuracyBeatsQR_Demmel_1992_SIAM_Mat_Anal_p1204_V13_N4.pdf) (SIAM J. Matrix Anal. Appl., 1992).
- Demmel, Luo, Schneider, Wang, [Minimizing the Arithmetic and Communication Complexity of Jacobi's Method, Part Two](https://arxiv.org/pdf/2608.28952) (2026).
- Kopp, [Efficient numerical diagonalization of hermitian 3x3 matrices](https://arxiv.org/abs/physics/0610206) (2006/2008).
- Golub, Van Loan, *Matrix Computations*, §8.5 (Jacobi methods) and §8.6 (SVD).

**Library documentation and code**
- cuSOLVER [contents (13.5)](https://docs.nvidia.com/cuda/cusolver/contents.html) and [CUDA 9.0 manual](https://docs.nvidia.com/cuda/archive/9.0/pdf/CUSOLVER_Library.pdf); [CUDA 12.6 release notes](https://docs.nvidia.com/cuda/archive/12.6.3/cuda-toolkit-release-notes/index.html).
- NVIDIA, [Batched linear algebra BoF slides, SC24](https://icl.utk.edu/bblas/sc24/files/2-sc24-batch-linear-algebra-bof-nvidia.pdf).
- cuSolverDx [HEEV](https://docs.nvidia.com/cuda/cusolverdx/get_started/functions/heev.html), [0.3.0 release notes](https://docs.nvidia.com/cuda/cusolverdx/0.3.0/release_notes.html); [MathDx release notes](https://docs.nvidia.com/cuda/mathdx/release_notes.html).
- rocSOLVER [syevj_batched](https://rocm.docs.amd.com/projects/hipfort/en/develop/doxygen/html/interfacehipfort__rocsolver_1_1rocsolver__ssyevj__batched.html), [gesvdj_batched](https://rocm.docs.amd.com/projects/hipfort/en/develop/doxygen/html/interfacehipfort__rocsolver_1_1rocsolver__sgesvdj__batched.html).
- [MAGMA](https://icl.utk.edu/magma/) release notes.
- PyTorch [BatchLinearAlgebraLib.cpp](https://github.com/pytorch/pytorch/blob/main/aten/src/ATen/native/cuda/linalg/BatchLinearAlgebraLib.cpp) (SVD driver dispatch) and the [syevjBatched commit](https://app.semanticdiff.com/gh/strisunshinewentingwang/pytorch/commit/d57ce8cf8989c0b737e636d8d7abe16c1f08f70b).

**Practice**
- NVIDIA forum, [syevj performance](https://forums.developer.nvidia.com/t/syevj-performance/178522): when Jacobi loses to `syevd`.
- ElectronPhonon.jl [PR #92](https://github.com/jaemolihm/ElectronPhonon.jl/pull/92): one-thread-per-matrix Jacobi with A100/H100/A6000 numbers.

## ***Related Notes***
---
*Batched eigensolvers sit next to the other batched dense solvers and lean on the same warp, shared-memory and GEMM machinery.*

- [[Batched Small-Matrix Linear Algebra]] — Batched LU, Cholesky and QR; batch layouts; MAGMA vs vendor coverage.
- [[Dense QR and Eigensolvers on GPUs]] — The single-large-matrix route: tridiagonal reduction, divide-and-conquer.
- [[Dense LU and Cholesky Factorization on GPUs]] — Blocked factorizations at scale.
- [[Tridiagonal and Banded Solvers on GPUs]] — The tridiagonal systems the reduction route ends in.
- [[Device-Side Math Libraries (MathDx)]] — cuSolverDx `heev` and `gesvd` inside your own kernel.
- [[Warp Divergence and Warp-Level Primitives]] — Shuffle reductions for column dot products.
- [[Shared Memory and Bank Conflicts]] — Where medium matrices live for all their sweeps.
- [[Register Pressure and Spilling]] — Why one-thread and one-warp kernels stop near 30.
- [[Occupancy and Latency Hiding]] — Latency-bound rotation kernels.
- [[Tiled Matrix Multiplication (GEMM)]] — The Gram and update GEMMs in blocked Jacobi.
- [[Kernel Fusion]] — MAGMA's fused vector update.
- [[Grouped GEMM and Ragged Batches]] — Variable-size batches.
- [[Roofline Model and Arithmetic Intensity]] — $n_b/2$ and $n_b/4$ flop/byte.
- [[Floating-Point Emulation on Tensor Cores]] — FP64 throughput trends that blocked Jacobi depends on.
- [[ROCm and HIP]] — rocSOLVER and MAGMA on AMD.
- [[AMD MI300A and APU Programming]] — The APU in MAGMA's tests.
- [[Optimizers]] — Muon's Newton-Schulz orthogonalization instead of an SVD.
- [[Masked and Early-Exit Batched Solvers]] — Masking vs compaction for matrices that converge at different speeds.
