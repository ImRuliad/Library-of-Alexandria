---
tags:
  - gpu-programming
  - libraries
  - linear-algebra
  - qr
  - eigensolver
  - svd
  - cusolver
  - cusolvermp
  - magma
  - elpa
aliases:
  - GPU QR Factorization
  - GPU Symmetric Eigensolver
  - syevd on GPUs
  - geqrf on GPUs
  - Two-Stage Tridiagonalization
  - TSQR on GPUs
status: complete
sources:
  - https://parlab.eecs.berkeley.edu/sites/all/parlab/files/LU,%20QR%20and%20Cholesky%20factorizations%20using%20vector%20capabilities%20of%20GPUs.pdf
  - https://performance.netlib.org/files/publications/2010/icl-utk-1213-2010.pdf
  - https://www2.eecs.berkeley.edu/Pubs/TechRpts/2010/EECS-2010-131.html
  - https://icl.utk.edu/files/publications/2011/icl-utk-467-2011.pdf
  - https://icl.utk.edu/files/publications/2013/icl-utk-561-2013.pdf
  - https://etna.ricam.oeaw.ac.at/vol.44.2015/pp306-326.dir/pp306-326.pdf
  - https://arxiv.org/html/2410.02170v1
  - https://ppopp25.sigplan.org/details/PPoPP-2025-Main-Conference-1/44/Improving-Tridiagonalization-Performance-on-GPU-Architectures
  - https://hpcrl.github.io/ICS2025-webpage/program/Proceedings_ICS25/ics25-51.pdf
  - https://arxiv.org/pdf/2511.16174
  - https://arxiv.org/pdf/2510.12705
  - https://arxiv.org/pdf/2603.20889
  - https://arxiv.org/html/2609.32505
  - https://arxiv.org/html/2605.26599
  - https://arxiv.org/pdf/2502.02460
  - https://nhigham.com/2015/11/24/faster-svd-via-polar-decomposition/
  - https://github.com/pytorch/pytorch/pull/185837
  - https://docs.nvidia.com/cuda/cusolver/contents.html
  - https://docs.nvidia.com/cuda/pdf/CUSOLVER_Library.pdf
  - https://docs.nvidia.com/cuda/cusolvermp/release_notes/index.html
  - https://docs.nvidia.com/cuda/archive/12.6.3/cuda-toolkit-release-notes/index.html
  - https://icl.utk.edu/magma/
created: 2026-11-29
updated: 2026-11-29
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Householder QR and the Block Reflector|Householder QR and the Block Reflector]]
    - [[#The Symmetric Eigensolver Pipeline|The Symmetric Eigensolver Pipeline]]
    - [[#The SVD Pipeline|The SVD Pipeline]]
    - [[#Worked Example - Why Tridiagonalization Is a Bandwidth Problem|Worked Example - Why Tridiagonalization Is a Bandwidth Problem]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Blocked QR on One GPU|Blocked QR on One GPU]]
    - [[#Tall-Skinny QR - TSQR and CholeskyQR2|Tall-Skinny QR - TSQR and CholeskyQR2]]
    - [[#Worked Example - A Tall-Skinny QR on an H100|Worked Example - A Tall-Skinny QR on an H100]]
    - [[#Two-Stage Tridiagonalization|Two-Stage Tridiagonalization]]
    - [[#The Tridiagonal Eigensolver and the Back-Transformation|The Tridiagonal Eigensolver and the Back-Transformation]]
    - [[#Three Routes to the SVD|Three Routes to the SVD]]
    - [[#Calling cuSOLVER|Calling cuSOLVER]]
    - [[#Many GPUs and Many Nodes|Many GPUs and Many Nodes]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*QR factorization on a GPU behaves much like LU: mostly GEMM, held back by a skinny panel. Eigensolvers and the SVD are a different story: their classic first step does half its work as memory-bound matrix-vector products, so on a modern GPU they run at a few percent of peak, and the fixes all trade extra flops for GEMM-shaped work.*

- **QR.** Householder QR (`geqrf`) factors a narrow panel, packs its reflectors into a **block reflector** $I - VTV^T$, and applies it to the rest of the matrix as three GEMMs. Like [[Dense LU and Cholesky Factorization on GPUs|LU]], it is fast for square matrices. For **tall-skinny** matrices it is not: on an H100 cuSOLVER's `Xgeqrf` took 75.7 ms on a $2.048 \times 10^7 \times 32$ FP64 matrix, where a TSQR kernel took 8.1 ms ([Thies and Röhrig-Zöllner](https://arxiv.org/pdf/2603.20889)).
- **Eigensolvers.** A symmetric eigensolver (`syevd`) reduces $A$ to tridiagonal form, solves the tridiagonal problem, then transforms the eigenvectors back. The reduction is the problem: on an H100, cuSOLVER's tridiagonalization reached 2.1 of 67 TFLOP/s and took over 97% of the whole eigensolve ([PPoPP 2025](https://ppopp25.sigplan.org/details/PPoPP-2025-Main-Conference-1/44/Improving-Tridiagonalization-Performance-on-GPU-Architectures)).
- **The fix is two stages.** Reduce dense to **band** with GEMM-rich kernels, then band to tridiagonal with "bulge chasing". It raises total flops (about $4n^3$ to $6n^3$ with eigenvectors) but turns most of them into Level 3 BLAS ([Wang et al. 2025](https://arxiv.org/pdf/2511.16174)). A GPU bulge-chasing design reached 19.6 TFLOP/s on an H100, 9.3× cuSOLVER and 5.2× MAGMA (PPoPP 2025).
- **SVD.** Three routes: bidiagonalize then solve (`gesvd`), [[Batched Eigenvalue and SVD Solvers on GPUs|Jacobi]] (`gesvdj`), or **polar decomposition** first (`gesvdp`, QDWH), which is built from QR or GEMM and suits GPUs but failed above condition number $10^3$ in one 2026 test ([Parkina et al.](https://arxiv.org/html/2609.32505)).
- **Where it is now (Nov 2026).** cuSOLVERMp 0.10.0 (Nov 16, 2026) sped up its distributed `sytrd` and `syevd` on Blackwell-class NVLink GPUs and added a distributed QR least-squares solve; 0.9.0 (Jul 2026) added distributed SVD and polar decomposition ([release notes](https://docs.nvidia.com/cuda/cusolvermp/release_notes/index.html)). Research codes beat the vendor eigensolvers by 4 to 9× on one GPU and 5 to 9× on eight, so the gap between "what the hardware can do" and "what the library does" is larger here than anywhere else in dense linear algebra.

## ***The Problem***
---
*QR and eigendecompositions sit under least squares, PCA, electronic structure, control and every SVD. On a GPU, the parts that are matrix multiplication fly and the parts that are matrix-vector products crawl, and the textbook eigensolver puts half its arithmetic in the second group.*

Who needs these at scale:

- **Least squares and orthogonalization.** QR solves overdetermined $\min\lVert Ax - b\rVert$ stably and orthonormalizes blocks of vectors inside [[Krylov Solvers on GPUs|block Krylov]] and subspace-iteration methods. These blocks are *tall and skinny* (millions of rows, tens of columns).
- **Electronic structure.** DFT codes diagonalize dense Hermitian matrices of size $10^4$ to $10^6$ every self-consistent step; ELPA, a library built for this, ran a $3.2 \times 10^6$ dense diagonalization on LUMI's MI250X GPUs ([Karpov et al.](https://arxiv.org/pdf/2502.02460)).
- **Data and ML.** PCA, spectral clustering, whitening and low-rank compression call `eigh` or `svd`; `torch.linalg.eigh` and `torch.linalg.svd` dispatch to cuSOLVER or MAGMA on a GPU.

Why the eigensolver in particular struggles:

| Fact | Consequence on a GPU |
|---|---|
| A similarity transform must be applied from **both sides** ($Q^TAQ$) | The next column's reflector depends on the whole updated trailing matrix, so each step needs a symmetric matrix-vector product with it |
| About half of the tridiagonal reduction's $\tfrac{4}{3}n^3$ flops are those matrix-vector products | Level 2 BLAS at about 0.5 flop/byte, far below the [[Roofline Model and Arithmetic Intensity\|ridge point]] |
| Compute grew faster than bandwidth: from P100 to H100, over 14× more compute but under 5× more bandwidth (732 to 3,430 GB/s) ([Wang et al. 2024](https://arxiv.org/html/2410.02170v1)) | The memory-bound half dominates more with every generation |
| The tridiagonal reduction takes over 90% of the time when only eigenvalues are wanted ([Haidar et al., SC11](https://icl.utk.edu/files/publications/2011/icl-utk-467-2011.pdf)) | Speeding up anything else barely matters |

QR is "one-sided" (only $Q^TA$), so it blocks cleanly like LU. Eigenvalue and SVD reductions are "two-sided", which is why this note splits into a short QR half and a longer eigensolver half.

## ***Foundations***
---
*Householder reflectors and how a block of them becomes a GEMM; the three phases of a symmetric eigensolver and of the SVD; and one worked example that shows, with H100 numbers, why the tridiagonal reduction is bounded by memory bandwidth.*

### Householder QR and the Block Reflector

A **Householder reflector** $H = I - \tau vv^T$ maps a column $x$ onto a multiple of $e_1$, zeroing everything below the diagonal. QR applies one per column: $H_n \cdots H_2 H_1 A = R$, so $A = QR$ with $Q = H_1 H_2 \cdots H_n$.

| | Cost (m × n, m ≥ n) | Notes |
|---|---|---|
| `geqrf` (Householder QR) | $2mn^2 - \tfrac{2}{3}n^3$; $\tfrac{4}{3}n^3$ for square | Stable for any $A$; no pivoting needed (Golub & Van Loan, *Matrix Computations*, §5.2) |
| `orgqr` | Forms $Q$ explicitly from the stored reflectors | |
| `ormqr` | Applies $Q$ or $Q^T$ to another matrix without forming it | What least squares and eigensolvers use |
| `geqp3` | QR with column pivoting, for rank-revealing | Half its work stays Level 2, as in the tridiagonal reduction |

Applying reflectors one at a time is a rank-1 update per column, which is memory-bound. **Blocking** fixes it. After factoring a panel of $n_b$ columns, LAPACK's `larft` builds a small upper-triangular $T$ so that

$$H_1 H_2 \cdots H_{n_b} = I - V T V^T,$$

where $V$ ($m \times n_b$) holds the reflector vectors (the "compact WY" form, Golub & Van Loan §5.1.7). `larfb` then applies it to the trailing matrix $C$ as

$$C \leftarrow C - V\,\big(T^T (V^T C)\big),$$

which is two GEMMs and one small triangular multiply. In plain words: delay $n_b$ reflections, bundle them, and apply the bundle with matrix multiplies. cuSOLVER exposes `larft` directly as `cusolverDnXlarft` ([cuSOLVER contents](https://docs.nvidia.com/cuda/cusolver/contents.html)).

### The Symmetric Eigensolver Pipeline

For symmetric $A = Q\Lambda Q^T$, LAPACK's `syevd` runs three phases:

```mermaid
flowchart LR
    A["Dense symmetric A<br/>(n x n)"] -->|"1. sytrd<br/>4/3 n^3 flops<br/>half of it BLAS2"| T["Tridiagonal T<br/>Q1^T A Q1 = T"]
    T -->|"2. stedc<br/>divide and conquer"| E["Eigenvalues Lambda<br/>eigenvectors Z of T"]
    E -->|"3. ormtr<br/>2 n^3 flops, BLAS3"| V["Eigenvectors of A<br/>Q = Q1 Z"]
```

1. **Tridiagonalization** (`sytrd`): $Q_1^T A Q_1 = T$ with Householder reflectors from both sides; $\tfrac{4}{3}n^3$ flops ([Haidar et al., SC11](https://icl.utk.edu/files/publications/2011/icl-utk-467-2011.pdf)).
2. **Tridiagonal eigensolver**: divide and conquer (`stedc`) splits $T$ into halves, solves each, and merges with a rank-one update solved by a secular equation; eigenvector merges are GEMMs. Deflation often removes much of the work. QR/QL iteration (`steqr`) or bisection plus inverse iteration (`stebz`/`stein`, or MRRR) are the alternatives.
3. **Back-transformation** (`ormtr`): apply $Q_1$ to $T$'s eigenvectors; GEMM-rich.

Only phase 1 is the bottleneck, and only because of the two-sided structure: to build reflector $k+1$, the algorithm needs $y = A_{22} v$ with the *current* trailing matrix, a symmetric matrix-vector product (`symv`) that must read the whole trailing matrix every column. Blocking (LAPACK's `latrd`) delays the *update*, but cannot delay that read.

### The SVD Pipeline

$A = U\Sigma V^T$ follows the same shape with different names:

| Phase | Symmetric eigensolver | SVD |
|---|---|---|
| Reduce | `sytrd`: dense to tridiagonal | `gebrd`: dense to bidiagonal (reflectors on the left and right) |
| Solve the condensed problem | `stedc` / `steqr` | `bdsqr` (QR iteration) or `bdsdc` (divide and conquer) |
| Back-transform | `ormtr` | `ormbr` on both sides |

`gebrd` has the same Level-2 half as `sytrd` (a `gemv` with $A$ and one with $A^T$ per column), so the SVD inherits the eigensolver's bottleneck. A common trick for tall matrices: QR first, then bidiagonalize only the $n \times n$ factor $R$.

### Worked Example - Why Tridiagonalization Is a Bandwidth Problem

Take $n = 50{,}000$ in FP64 on an H100 SXM: about 3.35 TB/s of HBM3 bandwidth and 67 TFLOP/s of FP64 Tensor Core peak.

**Total work.**
$$\tfrac{4}{3}n^3 = \tfrac{4}{3}(5\times10^4)^3 \approx 1.67 \times 10^{14} \text{ flops}.$$

**The memory-bound half.** At column $k$ the `symv` touches the $(n-k)\times(n-k)$ trailing matrix. Stored as one triangle, each element is read once and used twice ($y_i \mathrel{+}= a_{ij}x_j$ and $y_j \mathrel{+}= a_{ij}x_i$): 4 flops per 8 bytes, so arithmetic intensity is

$$I_{\text{symv}} = \frac{4 \text{ flops}}{8 \text{ bytes}} = 0.5 \text{ flop/byte}.$$

Summed over all columns, the elements read are about $\sum_k (n-k)^2/2 \approx n^3/6 \approx 2.1 \times 10^{13}$, or $1.67 \times 10^{14}$ bytes. At 3.35 TB/s that is

$$t_{\text{symv}} \approx \frac{1.67\times10^{14}}{3.35\times10^{12}} \approx 50 \text{ s}.$$

**The compute-bound half** ($\approx 8.3\times10^{13}$ flops of `syr2k`) at a realistic 40 TFLOP/s takes about 2 s.

**Prediction vs measurement.** The model says about 52 s, almost all of it waiting on memory. Wang et al. measured cuSOLVER's tridiagonalization at 78.5 s of an 80.4 s eigensolve for a 50K matrix on an H100 ([arXiv 2410.02170](https://arxiv.org/html/2410.02170v1)), which is $1.67\times10^{14}/78.5 \approx 2.1$ TFLOP/s, the same 3% of peak the PPoPP paper reports. Plain reading: the GPU's tensor cores sit idle for 95% of an eigensolve, and no kernel tuning of `symv` can fix that, because even a perfect `symv` is capped at $0.5 \times 3.35 = 1.7$ TFLOP/s. Only changing the algorithm can.

## ***How We Got Here***
---
*QR came to GPUs with LU in 2008 and was a solved problem by 2010 except for tall-skinny shapes. Eigensolvers took the two-stage idea from multicore CPUs around 2011 to 2013, but the second stage stayed on the CPU for a decade; moving it to the GPU is the story of 2024 to 2026.*

```mermaid
timeline
    title Dense QR and eigensolvers on GPUs
    2008 : Volkov and Demmel - QR at 192 GFLOP/s on an 8800 GTX - CPU panel, look-ahead
    2010 : MAGMA hybrid QR - CPU panel, GPU trailing update
         : CAQR on one GPU - up to 13x over CULA for tall-skinny
    2011 : Two-stage tridiagonal reduction on multicore (SC11)
    2013 : Two-stage on multiple GPUs - about 6x over one-stage on one GPU (ICS13)
    2015 : CholeskyQR2 error analysis - one GEMM-based pass, safe to kappa about 1e8
    2023 : cuSOLVERMp adds distributed geqrf, sytrd, stedc, syevd
    2025 : GPU bulge chasing - 9.3x over cuSOLVER tridiagonalization (PPoPP)
         : Pipelined multi-GPU eigensolver - 5.7x over cuSOLVERMp
    2026 : cuSOLVERMp adds distributed SVD and polar, then faster sytrd and syevd
         : TSQR kernels near roofline on H100 for very skinny matrices
```

- **2008, QR is just another factorization.** Volkov and Demmel ran QR at 192 GFLOP/s on a GeForce 8800 GTX, 8.3× a Core2 Duo and 4.3× a Core2 Quad, "the overall highest speed among the three" factorizations they built; the panel ran on the CPU, overlapped with GPU updates by look-ahead ([Volkov and Demmel](https://parlab.eecs.berkeley.edu/sites/all/parlab/files/LU,%20QR%20and%20Cholesky%20factorizations%20using%20vector%20capabilities%20of%20GPUs.pdf)).
- **2010, MAGMA.** Tomov, Nath, Ltaief and Dongarra put Level 2 panels on the CPU and Level 3 trailing updates on the GPU for LU, QR and Cholesky, and started on the two-sided reductions (Hessenberg, bidiagonal, tridiagonal) with the same split ([IPDPS 2010 HIPS](https://performance.netlib.org/files/publications/2010/icl-utk-1213-2010.pdf)).
- **2010, tall-skinny QR.** Anderson, Ballard, Demmel and Keutzer ran communication-avoiding QR (CAQR, built on TSQR) entirely on one GPU with compute-bound kernels, beating CULA "by up to 13x for tall-skinny matrices" and making a video background-subtraction SVD 3× faster than with a bandwidth-bound GPU QR ([UCB/EECS-2010-131](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2010/EECS-2010-131.html)).
- **2011 to 2013, two stages.** Haidar, Ltaief and Dongarra showed that one-stage LAPACK tridiagonalization reached "only 8% of the theoretical peak" on a Nehalem node and moved to dense-to-band plus bulge chasing ([SC11](https://icl.utk.edu/files/publications/2011/icl-utk-467-2011.pdf)). Two years later Haidar, Gates, Tomov and Dongarra ran the first stage on GPUs and kept bulge chasing (5 to 10% of the reduction time) on the CPU: about 6× faster than one-stage on one GPU, more than 7× MKL `dsytrd` on one GPU and 20× on six, and 1,070 GFLOP/s on 16 cores plus eight M2090s ([ICS13](https://icl.utk.edu/files/publications/2013/icl-utk-561-2013.pdf)).
- **2015, CholeskyQR2.** Yamamoto, Nakatsukasa, Yanagisawa and Fukaya proved that running Cholesky QR twice gives orthogonality and residual "of order O(u)" whenever $\kappa_2(A) \lesssim u^{-1/2}$, about $10^8$ in FP64 ([ETNA 44](https://etna.ricam.oeaw.ac.at/vol.44.2015/pp306-326.dir/pp306-326.pdf)). That made a pure-GEMM QR respectable.
- **2017 to 2024, vendor coverage.** cuSOLVER added Jacobi `syevj` and `gesvdj` (CUDA 9; see [[Batched Eigenvalue and SVD Solvers on GPUs]]), then the 64-bit API's `Xsyevd`, `Xgesvd`, `Xgesvdp` (polar-based) and `Xgesvdr` (randomized), and a non-symmetric `Xgeev` in CUDA 12.6 Update 2 ([CUDA 12.6 release notes](https://docs.nvidia.com/cuda/archive/12.6.3/cuda-toolkit-release-notes/index.html)). cuSOLVERMp 0.3.0 (HPC SDK 23.1) brought distributed `geqrf`, `ormqr`, `sytrd`, `stedc`, `ormtr` and `syevd` ([release notes](https://docs.nvidia.com/cuda/cusolvermp/release_notes/index.html)).
- **2025, bulge chasing comes to the GPU.** A UESTC group showed the claim that bulge chasing cannot use accelerators was wrong, decoupled the band width from the block size, and ran stage 2 on the GPU: up to 10.1× cuSOLVER's tridiagonalization on H100, 7.5× on A100, 6.0× MAGMA, and 4.1× cuSOLVER end to end ([arXiv 2410.02170](https://arxiv.org/html/2410.02170v1); published version [PPoPP 2025](https://ppopp25.sigplan.org/details/PPoPP-2025-Main-Conference-1/44/Improving-Tridiagonalization-Performance-on-GPU-Architectures)). Tsinghua's Eigen2D attacked the back-transformation instead ([ICS25](https://hpcrl.github.io/ICS2025-webpage/program/Proceedings_ICS25/ics25-51.pdf)), and MIT's Ringoot, Alomairy and Edelman built the first fully GPU-resident band-to-bidiagonal bulge chasing for the SVD ([arXiv 2510.12705](https://arxiv.org/pdf/2510.12705)).

## ***How It Works***
---
*QR on one GPU is a solved problem for square shapes and a specialist's problem for tall-skinny ones. For eigensolvers the work is in three places: making stage 1 GEMM-shaped, running stage 2 on the GPU, and keeping the back-transformation from eating the gains.*

### Blocked QR on One GPU

The schedule is LU's ([[Dense LU and Cholesky Factorization on GPUs#Blocked Right-Looking Factorization|blocked right-looking]]) with Householder panels instead of pivoted ones:

| Step | LAPACK name | GPU character |
|---|---|---|
| Factor an $m \times n_b$ panel | `geqr2` | Level 2: a column norm (a [[Parallel Reduction and Scan\|reduction]]) and a rank-1 update per column |
| Build the block reflector | `larft` | Small: $n_b \times n_b$ triangular $T$ |
| Update the trailing matrix | `larfb` | Two GEMMs plus a triangular multiply; nearly all the flops |

Two differences from LU make QR the easy one:

- **No pivoting, no row swaps.** Householder QR is stable without pivoting, so the [[Memory Coalescing|uncoalesced]] row interchanges that plague GPU LU do not exist.
- **Twice the flops for the same panel.** $\tfrac{4}{3}n^3$ vs LU's $\tfrac{2}{3}n^3$ puts a larger share of the time in GEMM, which is why Volkov and Demmel's QR was their fastest factorization.

Hybrid (CPU panel, GPU update, look-ahead) and GPU-only panels both exist, exactly as for LU; MAGMA offers both and cuSOLVER runs entirely on the GPU.

### Tall-Skinny QR - TSQR and CholeskyQR2

When $m \gg n$ (say $n \le 64$), there is no trailing matrix to speak of: the whole factorization *is* one panel, and `geqrf` degenerates into a sequence of memory-bound column operations, each making a pass over the matrix. Three better algorithms read the matrix once or twice:

**TSQR (Tall-Skinny QR).** Split $A$ into row blocks, QR each block independently, stack the small $R$ factors, and QR the stack. Repeat up a tree.

```mermaid
flowchart BT
    A0["A0 rows"] -->|"QR in one block"| R0["R0 (n x n)"]
    A1["A1 rows"] -->|"QR in one block"| R1["R1"]
    A2["A2 rows"] -->|"QR in one block"| R2["R2"]
    A3["A3 rows"] -->|"QR in one block"| R3["R3"]
    R0 --> R01["QR of [R0; R1] -> R01"]
    R1 --> R01
    R2 --> R23["QR of [R2; R3] -> R23"]
    R3 --> R23
    R01 --> R["QR of [R01; R23] -> final R"]
    R23 --> R
```

Each leaf runs in one thread block from [[Shared Memory and Bank Conflicts|shared memory]], so $A$ is read from HBM once. It is as stable as Householder QR, because it *is* Householder QR, just reassociated ([Anderson et al.](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2010/EECS-2010-131.html)). CAQR extends it to general matrices by using TSQR for every panel.

**CholeskyQR2.** Form the Gram matrix $G = A^TA$ (one GEMM, one pass over $A$), Cholesky-factor $G = R^TR$, set $Q = AR^{-1}$; then do it again on $Q$ to repair orthogonality. In CuPy:

```python
import cupy as cp
from cupyx.scipy.linalg import solve_triangular

def cholesky_qr2(A):
    R = cp.eye(A.shape[1], dtype=A.dtype)
    Q = A
    for _ in range(2):
        G = Q.T @ Q                                   # n x n Gram matrix
        Ri = cp.linalg.cholesky(G).T                  # upper triangular, G = Ri^T Ri
        Q = solve_triangular(Ri, Q.T, trans='T').T    # Q = Q @ inv(Ri)
        R = Ri @ R                                    # A = Q2 R2 R1
    return Q, R
```

Line by line: `Q.T @ Q` is a GEMM with a tiny $n \times n$ output, so it streams $A$ once at full bandwidth. `cholesky(G).T` factors that small matrix (cheap). `solve_triangular(..., trans='T')` solves $X R_i = Q$ for $X$ by solving $R_i^T X^T = Q^T$, i.e. $Q R_i^{-1}$ without forming the inverse. `R = Ri @ R` accumulates the two triangular factors, because $A = Q_1R_1$ and $Q_1 = Q_2R_2$ give $A = Q_2(R_2R_1)$. The catch: $A^TA$ squares the condition number, so this only works when $\kappa_2(A) \lesssim 10^8$ in FP64 ([Yamamoto et al.](https://etna.ricam.oeaw.ac.at/vol.44.2015/pp306-326.dir/pp306-326.pdf)); "shifted" CholeskyQR adds a small diagonal shift to go further.

**SVQB2.** Like CholeskyQR2 but with a small symmetric eigendecomposition of $G$ in place of the Cholesky; it is more robust and fuses into one kernel more easily ([Thies and Röhrig-Zöllner](https://arxiv.org/pdf/2603.20889)).

### Worked Example - A Tall-Skinny QR on an H100

Thies and Röhrig-Zöllner measured an H100 at 34 TFLOP/s FP64 and 2.15 TB/s achievable bandwidth. Take $m = 2.048\times10^7$, $n = 32$, FP64.

**Bytes.** $mn \cdot 8 = 2.048\times10^7 \cdot 32 \cdot 8 = 5.24 \times 10^9$ bytes. Reading it once takes $5.24\times10^9 / 2.15\times10^{12} = 2.4$ ms; reading and writing once, 4.8 ms, which is the roofline time the paper uses.

**Arithmetic intensity.** Householder QR does about $2mn^2$ flops on $8mn$ bytes:

$$I = \frac{2mn^2}{8mn} = \frac{n}{4} \text{ flop/byte} = 8 \text{ for } n = 32.$$

The H100's ridge point here is $34/2.15 \approx 16$ flop/byte, so the problem is memory-bound until $n \approx 64$, which is exactly where the paper sees TSQR turn compute-bound.

**Measured** ([arXiv 2603.20889](https://arxiv.org/pdf/2603.20889), Tables 2 and 3):

| Method | Time (ms) | vs roofline (4.8 ms) |
|---|---|---|
| cuSOLVER `Xgeqrf` | 75.7 | 16× slower |
| Their own Householder QR | 256.1 | 53× slower |
| CholQR2 (Q-less) | 19.27 | 4× |
| SVQB2 (Q-less) | 9.96 | 2.1× |
| TSQR (Q-less) | 8.1 | 1.7× |

At $n = 8$ and $m = 8.192\times10^7$ the gap is starker: 889 ms for cuSOLVER against 2.5 ms for TSQR, over 300×. Plain reading: vendor QR is tuned for square matrices, and a tall-skinny QR needs a different algorithm, not a better-tuned version of the same one.

### Two-Stage Tridiagonalization

```mermaid
flowchart LR
    A["Dense A"] -->|"Stage 1: SBR / band reduction<br/>panel QRs + syr2k updates<br/>BLAS3, on GPU"| B["Band matrix<br/>bandwidth b"]
    B -->|"Stage 2: bulge chasing<br/>n-2 sweeps, O(n^2 b) flops<br/>memory-latency bound"| T["Tridiagonal T"]
    T -->|"stedc"| Z["Eigenpairs of T"]
    Z -->|"Back-transform stage 2<br/>(BC-Back)"| Y["..."]
    Y -->|"Back-transform stage 1<br/>(SBR-Back), GEMM"| V["Eigenvectors of A"]
```

**Stage 1, dense to band.** Instead of zeroing below the first subdiagonal, zero below the $b$-th. Each step QR-factors a tall panel below the band and applies it from both sides with `syr2k`-shaped updates. No `symv` with the whole trailing matrix is needed, so this stage is Level 3 throughout. This is the "successive band reduction" (SBR) the papers name.

**Stage 2, band to tridiagonal.** Annihilate the band one column at a time; each Householder application creates a "bulge" outside the band that must be chased down the diagonal. That is $n-2$ sweeps of small, cache-sized operations, $O(n^2 b)$ flops in total, cheap in flops but full of dependencies. Sweeps can be pipelined: sweep $k+1$ can start once sweep $k$ has moved far enough ahead.

**The bandwidth trade-off.** A large $b$ makes stage 1's GEMMs fatter and faster but stage 2 slower ($O(n^2 b)$). MAGMA defaults to $b$ = 128 or 256; the UESTC group found $b = 64$ best on H100 and A100, and their "detached band reduction" decouples $b$ from the stage-1 block size so the GEMMs can stay wide while the band stays thin ([arXiv 2410.02170](https://arxiv.org/html/2410.02170v1)). They also report bulge chasing taking more than a quarter of MAGMA's tridiagonalization time at $n = 65{,}536$ on H100, the reason it had to move to the GPU.

**The cost.** If eigenvectors are wanted, they must now be back-transformed through *both* stages. Total flops rise from about $4n^3$ to $6n^3$ ([Wang et al. 2025](https://arxiv.org/pdf/2511.16174)), and stage 2's back-transformation is itself awkward.

### The Tridiagonal Eigensolver and the Back-Transformation

- **Divide and conquer (`stedc`)** is the default when vectors are wanted. Its merges are GEMMs, so it runs well on GPUs; cuSOLVER exposes it as `cusolverDnXstedc`, and the NVIDIA LAPACK subset library "only contains GPU accelerated stedc and bdsqr" ([cuSOLVER docs](https://docs.nvidia.com/cuda/pdf/CUSOLVER_Library.pdf)). The 2025 pipelined multi-GPU eigensolver even moves D&C *to the CPU* so it runs in parallel with GPU back-transformation ([arXiv 2511.16174](https://arxiv.org/pdf/2511.16174)).
- **Eigenvalues only** is cheap: no back-transformation and an $O(n^2)$ tridiagonal solve. A May 2026 paper cuts eigenvalue-only D&C's memory from quadratic to linear so large tridiagonal problems fit in GPU memory ([arXiv 2605.26599](https://arxiv.org/html/2605.26599)). See also [[Tridiagonal and Banded Solvers on GPUs]], which covers *linear systems* with tridiagonal matrices, a different problem.
- **Subsets.** `syevdx` computes eigenvalues in a range or by index; ELPA2 on GPUs gets more competitive as fewer eigenvectors are requested ([Karpov et al.](https://arxiv.org/pdf/2502.02460)).
- **The back-transformation of stage 2 (BC-Back)** is the newest bottleneck. Wang et al. call it "the primary bottleneck": citing earlier work, they say it shrinks the two-stage advantage over one-stage from 6.1× to 1.2×; MAGMA's BC-Back GEMMs reach about 6 of 67 TFLOP/s on an H100, and forming the $T$ matrices with `larft` alone takes about 20% of BC-Back time ([arXiv 2511.16174](https://arxiv.org/pdf/2511.16174)). Eigen2D's "2D fusion" of these updates gave 1.21× on that step and 1.06× end to end over MAGMA in FP64 on an A100, and 1.17× on average with TF32/FP32 mixed precision ([ICS25](https://hpcrl.github.io/ICS2025-webpage/program/Proceedings_ICS25/ics25-51.pdf)).

### Three Routes to the SVD

| Route | cuSOLVER routine | Built from | Strength | Weakness |
|---|---|---|---|---|
| Bidiagonalize, then QR iteration or D&C | `gesvd` / `Xgesvd` | `gebrd` (half BLAS2), `bdsqr` | Classic, robust | Inherits the reduction bottleneck |
| One-sided Jacobi | `gesvdj` | Plane rotations, block pairs | Accurate, parallel; best for small and [[Batched Eigenvalue and SVD Solvers on GPUs\|batched]] matrices | More flops; iteration count varies |
| Polar decomposition first | `Xgesvdp` | QDWH (QR-based Halley iteration), then a symmetric eigensolve | Communication-light, GEMM/QR-heavy | Relies on QR speed; condition-number limits in practice |
| Randomized | `Xgesvdr` | Random projection, QR, small SVD | Top-$k$ singular values cheaply | Approximate |

**The polar route** writes $A = U_pH$ (orthogonal times symmetric positive semidefinite), then eigendecomposes $H = QDQ^T$, so $A = (U_pQ)DQ^T$ is an SVD. QDWH computes $U_p$ with a dynamically weighted Halley iteration whose kernel is QR; it does more flops than Golub-Kahan but less communication, which is why it wins on parallel hardware ([Higham](https://nhigham.com/2015/11/24/faster-svd-via-polar-decomposition/)). cuSOLVER also exposes the polar step alone as `cusolverDnXpolar`; a PyTorch pull request proposes `torch.linalg.polar` on it ("cuSOLVER's QR-based Dynamically Weighted Halley (QDWH) algorithm", cuSOLVER 12.2 or newer, no batched API) ([PR #185837](https://github.com/pytorch/pytorch/pull/185837)).

**Matrix-multiply-only polar.** On a B200, Parkina et al. found QDWH spent more than half the SVD time on the polar factor because QR has barely sped up since the A100 while GEMM throughput kept climbing. Replacing QDWH with a Chebyshev-accelerated Newton-Schulz iteration (CANS, GEMM only) gave up to 2× over cuSOLVER's `gesvdp` and up to 10× over `gesvd` and `gesvdj` in TF32 (errors around $10^{-3}$); in FP32 the gain is smaller. `gesvdp` failed for condition numbers above $10^3$ in their tests, and for small matrices `gesvdj` was fastest ([arXiv 2609.32505](https://arxiv.org/html/2609.32505)). This is the same Newton-Schulz trick the Muon optimizer uses to avoid SVDs altogether.

### Calling cuSOLVER

A full symmetric eigendecomposition in FP64 with the 64-bit generic API:

```c
cusolverDnParams_t params;  cusolverDnCreateParams(&params);
size_t dBytes, hBytes;
cusolverDnXsyevd_bufferSize(handle, params, CUSOLVER_EIG_MODE_VECTOR,
                            CUBLAS_FILL_MODE_LOWER, n,
                            CUDA_R_64F, dA, lda, CUDA_R_64F, dW,
                            CUDA_R_64F, &dBytes, &hBytes);
void *dWork;  cudaMalloc(&dWork, dBytes);
void *hWork = malloc(hBytes);
cusolverDnXsyevd(handle, params, CUSOLVER_EIG_MODE_VECTOR,
                 CUBLAS_FILL_MODE_LOWER, n,
                 CUDA_R_64F, dA, lda, CUDA_R_64F, dW, CUDA_R_64F,
                 dWork, dBytes, hWork, hBytes, dInfo);
```

Line by line: `params` holds per-call options (the default algorithm here). `_bufferSize` asks how much device *and host* workspace the solver needs; the host buffer exists because parts of the algorithm may run on the CPU. `CUSOLVER_EIG_MODE_VECTOR` asks for eigenvectors (`NOVECTOR` skips the back-transformation and is much cheaper); `LOWER` says which triangle of `dA` holds the matrix. The three `CUDA_R_64F` arguments are the types of $A$, of the eigenvalue array `dW`, and of the computation. On return `dA` is overwritten with the eigenvectors, `dW` holds eigenvalues in ascending order, and `dInfo` is 0 on success or $i > 0$ if $i$ off-diagonal elements failed to converge. `Xsyevd`, `Xgeqrf`, `Xgesvdp` and `Xgesvdr` are among the routines whose results can vary run to run unless deterministic mode is set ([cuSOLVER docs](https://docs.nvidia.com/cuda/pdf/CUSOLVER_Library.pdf); see [[Deterministic and Batch-Invariant Kernels]]).

QR follows the same pattern: `cusolverDnXgeqrf` returns $R$ in the upper triangle and the reflectors plus `tau` below it; `ormqr` applies $Q^T$ to a right-hand side and a triangular solve finishes least squares (or call `gels`).

### Many GPUs and Many Nodes

| Library | Scope | Dense QR and eigen coverage |
|---|---|---|
| cuSOLVER | One GPU | `Xgeqrf`, `orgqr`, `ormqr`, `Xlarft`; `Xsyevd`, `Xsyevdx`, `syevj`, `Xstedc`, `Xsygvd`; `Xgesvd`, `gesvdj`, `Xgesvdp`, `Xgesvdr`; `Xpolar`; `Xgeev` ([contents](https://docs.nvidia.com/cuda/cusolver/contents.html)) |
| cuSOLVERMp | Many GPUs and nodes, 2D block-cyclic | `geqrf`, `geqrs`, `orgqr`, `ormqr`, `sytrd`, `stedc`, `ormtr`, `syevd`, `sygvd`, `gesvd`, `polar` ([release notes](https://docs.nvidia.com/cuda/cusolvermp/release_notes/index.html)) |
| MAGMA | One node, hybrid CPU+GPU, NVIDIA and AMD | Hybrid QR; one-stage and two-stage symmetric eigensolvers; SVD ([MAGMA](https://icl.utk.edu/magma/)) |
| ELPA | Distributed, electronic structure | ELPA1 (one-stage) and ELPA2 (two-stage); NCCL/RCCL on NVIDIA and AMD, partial Intel via SYCL ([Karpov et al.](https://arxiv.org/pdf/2502.02460)) |
| cuSolverDx | Inside your kernel, small matrices | QR, `heev`, `gesvd`; see [[Device-Side Math Libraries (MathDx)]] |

Two multi-GPU lessons:

- **On GPUs, one-stage can beat two-stage.** ELPA reports that on GPUs "the ELPA1 solver is typically faster", about 3× the best CPU-only setting, while ELPA2 wins on CPUs. On four A100s a 40,960 generalized eigenproblem took 97.8 s with ELPA1 (MPS, four ranks per GPU) against 393 s for 72-core CPU-only ELPA2 ([Karpov et al.](https://arxiv.org/pdf/2502.02460)). Distributed stage 2 and its back-transform are hard to keep busy.
- **Pipelining the stages.** The 2025 pipelined eigensolver overlaps SBR, bulge chasing and back-transformation across GPUs with a blockwise column distribution, and runs D&C on the CPU in parallel. On 8× A100 at $n = 49{,}152$, MAGMA took 217.5 s and cuSOLVERMp 200.0 s, about 1.3% and 1.5% of peak; the pipelined code averaged 5.74× cuSOLVERMp and 6.59× MAGMA on A100, and 5.25× and 9.24× on H100 ([arXiv 2511.16174](https://arxiv.org/pdf/2511.16174)). Communication runs over [[Multi-GPU Communication - NVLink and NCCL|NCCL]].

## ***Where It Is Now***
---
*As of November 2026, the vendor libraries are steadily filling in distributed QR, SVD and polar routines, while the fastest symmetric eigensolvers are still research codes. The direction everywhere is the same: push more of the work into GEMM, even at the cost of more flops.*

- **cuSOLVERMp 0.10.0 (Nov 16, 2026)** improved `cusolverMpSytrd()` "and of cusolverMpSyevd() and cusolverMpSygvd(), which use it" on NVLink GPUs of compute capability 10.x ([[Blackwell Architecture|Blackwell]]); sped up `geqrf`, `orgqr`, `ormqr`, `ormtr`, `stedc` and `polar`; added `cusolverMpGeqrs()` for a "distributed least-squares solve with a QR factorization"; fixed "silently incorrect singular vectors from cusolverMpGesvd()"; and made `syevd` report numerical failure through `info` with a success status ([release notes](https://docs.nvidia.com/cuda/cusolvermp/release_notes/index.html)). 0.9.0 (Jul 8, 2026) had added distributed `gesvd` and `polar`, 0.9.1 (Aug 2026) an eigenvalues-only `stedc`, 0.8.0 (Apr 2026) `orgqr`.
- **cuSOLVER 13.5** (docs dated Nov 2, 2026) lists the single-GPU routines in the table above ([cuSOLVER docs](https://docs.nvidia.com/cuda/pdf/CUSOLVER_Library.pdf)). Its own tridiagonalization behaves like a one-stage, bandwidth-bound reduction on H100 (2.1 TFLOP/s, over 97% of `syevd` time, per [PPoPP 2025](https://ppopp25.sigplan.org/details/PPoPP-2025-Main-Conference-1/44/Improving-Tridiagonalization-Performance-on-GPU-Architectures)); NVIDIA does not document which algorithm it uses, so that is an inference from the measurements.
- **MAGMA 2.10.0 (Feb 26, 2026)** added Blackwell support and batched Jacobi SVD and `ormqr`, but nothing new for large-matrix eigensolvers ([MAGMA](https://icl.utk.edu/magma/)).
- **Research state of the art, one GPU.** Double-blocking band reduction plus GPU bulge chasing: 19.6 TFLOP/s, 9.3× cuSOLVER and 5.2× MAGMA for tridiagonalization on H100 (PPoPP 2025). Band-to-bidiagonal bulge chasing for the SVD runs on NVIDIA, AMD, Intel and Apple GPUs from one Julia code, 4 to 60× over PLASMA at band width 32 ([arXiv 2510.12705](https://arxiv.org/pdf/2510.12705)).
- **Tall-skinny QR.** On H100, TSQR reaches about 100% of roofline for $n \le 8$ and roughly 6 TFLOP/s at $n = 32$; SVQB2 is the authors' recommended portable choice; cuSOLVER's `Xgeqrf` also hit a 32-bit indexing limit on the largest cases ([arXiv 2603.20889](https://arxiv.org/pdf/2603.20889)).
- **FP64 pressure.** As FP64 throughput shrinks on some new GPUs, GEMM-heavy formulations (two-stage, polar, Newton-Schulz) gain, and so do [[Floating-Point Emulation on Tensor Cores|emulated FP64]] and [[Mixed-Precision Iterative Refinement and HPL-MxP|mixed precision]] for the GEMM parts. Mixed-precision eigensolvers are still research (Eigen2D's TF32+FP32 mode, CANS in TF32).

## ***Trade-offs & Open Problems***
---
*Every fix here buys GEMM-friendliness with something: extra flops, a harder back-transformation, a condition-number limit, or code nobody ships. The open problems are about shipping the research codes and making the second stage scale.*

| Choice | Gains | Costs |
|---|---|---|
| One-stage vs two-stage tridiagonalization | Two-stage: Level 3 stage 1, 5 to 10× faster reduction | ~50% more flops with vectors; stage-2 back-transform becomes the bottleneck; ELPA finds one-stage faster on GPUs at scale |
| Band width $b$ | Large $b$: faster stage 1 | Slower bulge chasing ($O(n^2b)$) and more back-transform work |
| Householder vs CholeskyQR2 vs TSQR for tall-skinny | CholQR2/SVQB2: one GEMM per pass, portable; TSQR: fastest | CholQR2 needs $\kappa \lesssim 10^8$; TSQR is hard to write and limited to $n \le 64$ on current GPUs |
| `gesvd` vs `gesvdj` vs `gesvdp` | Jacobi: accurate, best small; polar: GEMM/QR-heavy | Jacobi: more flops; polar: depends on QR speed, failed above $\kappa = 10^3$ in one test |
| Eigenvalues only vs vectors | Skip back-transformation entirely | Not an option when you need the vectors |

Open problems:

- **Shipping two-stage GPU eigensolvers.** The fastest published single-GPU and multi-GPU eigensolvers are research codes; the vendor `syevd` is several times slower. Whether cuSOLVERMp 0.10.0's `sytrd` speedup closes the gap is not yet measured independently.
- **The stage-2 back-transformation.** It turns small Householder sequences into GEMMs of awkward shapes and reaches under 10% of peak in MAGMA ([arXiv 2511.16174](https://arxiv.org/pdf/2511.16174)).
- **Column-pivoted QR.** `geqp3` still has a Level 2 half; no efficient GPU version exists for batched use, and randomized pivoting is the usual workaround (see [[Batched Eigenvalue and SVD Solvers on GPUs]]).
- **Non-symmetric eigenproblems.** `geev` needs a Hessenberg reduction (two-sided, Level 2 heavy) and the QR algorithm with aggressive early deflation, which is very sequential; cuSOLVER's `Xgeev` exists but there is little published GPU performance work on it.
- **Low precision.** Tensor-core-friendly eigensolvers in TF32 or BF16 need refinement to recover FP64 accuracy, a [[Mixed-Precision Iterative Refinement and HPL-MxP|refinement]] story not yet worked out for eigenvectors.
- **Reproducibility.** Several of these routines are non-deterministic by default for speed; see [[Deterministic and Batch-Invariant Kernels]].

## ***Resources***
---
*Papers in rough reading order, then vendor docs. The UESTC papers are the best current account of why GPU eigensolvers are slow.*

**Foundations and history**
- Golub and Van Loan, *Matrix Computations*, 4th ed., chapters 5 (QR, compact WY) and 8 (symmetric eigenproblem).
- [LU, QR and Cholesky Factorizations using Vector Capabilities of GPUs](https://parlab.eecs.berkeley.edu/sites/all/parlab/files/LU,%20QR%20and%20Cholesky%20factorizations%20using%20vector%20capabilities%20of%20GPUs.pdf), Volkov and Demmel, 2008.
- [Dense Linear Algebra Solvers for Multicore with GPU Accelerators](https://performance.netlib.org/files/publications/2010/icl-utk-1213-2010.pdf), Tomov, Nath, Ltaief, Dongarra, IPDPS 2010 workshop slides.
- [Communication-Avoiding QR Decomposition for GPUs](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2010/EECS-2010-131.html), Anderson, Ballard, Demmel, Keutzer, 2010.
- [Parallel Reduction to Condensed Forms for Symmetric Eigenvalue Problems](https://icl.utk.edu/files/publications/2011/icl-utk-467-2011.pdf), Haidar, Ltaief, Dongarra, SC11.
- [Toward a Scalable Multi-GPU Eigensolver via Compute-Intensive Kernels](https://icl.utk.edu/files/publications/2013/icl-utk-561-2013.pdf), Haidar, Gates, Tomov, Dongarra, ICS13.
- [Roundoff Error Analysis of the CholeskyQR2 Algorithm](https://etna.ricam.oeaw.ac.at/vol.44.2015/pp306-326.dir/pp306-326.pdf), Yamamoto, Nakatsukasa, Yanagisawa, Fukaya, ETNA 2015.
- [Faster SVD via Polar Decomposition](https://nhigham.com/2015/11/24/faster-svd-via-polar-decomposition/), Nick Higham's blog.

**Current research**
- [Extracting the Potential of Emerging Hardware Accelerators for Symmetric Eigenvalue Decomposition](https://arxiv.org/html/2410.02170v1), Wang et al., 2024 preprint; [Improving Tridiagonalization Performance on GPU Architectures](https://ppopp25.sigplan.org/details/PPoPP-2025-Main-Conference-1/44/Improving-Tridiagonalization-Performance-on-GPU-Architectures), PPoPP 2025.
- [Pipelined Dense Symmetric Eigenvalue Decomposition on Multi-GPU Architectures](https://arxiv.org/pdf/2511.16174), Wang et al., 2025.
- [An Efficient 2D Fusion Method for High-Performance Two-Stage Eigensolvers](https://hpcrl.github.io/ICS2025-webpage/program/Proceedings_ICS25/ics25-51.pdf), Zhou et al., ICS25.
- [Accelerating Bidiagonalization of Banded Matrices through Memory-Aware Bulge-Chasing on GPUs](https://arxiv.org/pdf/2510.12705), Ringoot, Alomairy, Edelman, 2025.
- [Implementation of QR factorization of tall and very skinny matrices on current GPUs](https://arxiv.org/pdf/2603.20889), Thies and Röhrig-Zöllner, 2026.
- [Fast Differentiable SVD on GPU via Polar Decomposition](https://arxiv.org/html/2609.32505), Parkina et al., 2026.
- [Reducing Internal State in Eigenvalue-Only Divide-and-Conquer Tridiagonal Eigensolvers](https://arxiv.org/html/2605.26599), Zhan and Zhang, May 2026.
- [Solvers for Large-Scale Electronic Structure Theory: ELPA and ELSI](https://arxiv.org/pdf/2502.02460), Karpov et al.

**Docs**
- [cuSOLVER routine list](https://docs.nvidia.com/cuda/cusolver/contents.html) and [cuSOLVER PDF](https://docs.nvidia.com/cuda/pdf/CUSOLVER_Library.pdf) (Release 13.5).
- [cuSOLVERMp release notes](https://docs.nvidia.com/cuda/cusolvermp/release_notes/index.html).
- [MAGMA](https://icl.utk.edu/magma/).
- [PyTorch PR #185837](https://github.com/pytorch/pytorch/pull/185837): `torch.linalg.polar` via cuSOLVER QDWH.

## ***Related Notes***
---
*The batched, tridiagonal and LU notes cover the neighbouring problems; the rest explain the hardware limits this note keeps running into.*

- [[Dense LU and Cholesky Factorization on GPUs]] — The one-sided factorizations whose blocked schedule QR shares.
- [[Batched Eigenvalue and SVD Solvers on GPUs]] — Many small eigenproblems and SVDs; Jacobi methods in depth.
- [[Tridiagonal and Banded Solvers on GPUs]] — Linear systems with tridiagonal and banded matrices (not eigenproblems).
- [[Batched Small-Matrix Linear Algebra]] — Batched QR and the small-matrix kernels.
- [[Device-Side Math Libraries (MathDx)]] — cuSolverDx QR, `heev` and `gesvd` inside a kernel.
- [[cuBLAS and cuDNN]] — The GEMM, SYR2K and SYMV kernels these solvers call.
- [[Tiled Matrix Multiplication (GEMM)]] — Why the Level 3 half is fast.
- [[Roofline Model and Arithmetic Intensity]] — Why `symv` is capped at 0.5 flop/byte.
- [[Tensor Cores]] — Where the GEMM-heavy stages run.
- [[Floating-Point Emulation on Tensor Cores]] — FP64 from low-precision tensor cores.
- [[Mixed-Precision Iterative Refinement and HPL-MxP]] — Recovering FP64 accuracy from low-precision factorizations.
- [[Krylov Solvers on GPUs]] — Block methods that need tall-skinny QR.
- [[Parallel Reduction and Scan]] — Column norms in the Householder panel.
- [[Shared Memory and Bank Conflicts]] — Where TSQR leaves live.
- [[Multi-GPU Communication - NVLink and NCCL]] — Collectives under cuSOLVERMp and ELPA.
- [[Deterministic and Batch-Invariant Kernels]] — Deterministic modes for `syevd`, `geqrf` and `gesvdp`.
- [[Blackwell Architecture]] — The compute-capability 10.x GPUs cuSOLVERMp 0.10.0 tuned for.
- [[ROCm and HIP]] — MAGMA and ELPA on AMD GPUs.
