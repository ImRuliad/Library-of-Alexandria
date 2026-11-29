---
tags:
  - gpu-programming
  - libraries
  - linear-algebra
  - cholesky
  - mixed-precision
  - tile-low-rank
  - parsec
  - exageostat
  - hicma
  - gaussian-process
  - hpc
aliases:
  - Tile Low-Rank Cholesky
  - TLR Cholesky
  - Mixed-Precision Tile Cholesky
  - Adaptive Precision Cholesky
  - Precision Maps
  - ExaGeoStat
  - HiCMA
status: complete
sources:
  - https://arxiv.org/pdf/2003.05324
  - https://netlib.org/utk/people/JackDongarra/PAPERS/accer-geo-ipds-2022.pdf
  - https://marcgenton.github.io/2022.CAAPNBDGKLS.GB.pdf
  - https://www.netlib.org/utk/people/JackDongarra/PAPERS/extreme-cholesky-pasc-2020.pdf
  - https://arxiv.org/pdf/2108.11932
  - https://www.lip6.fr/Theo.Mary/doc/MixedBLR.pdf
  - https://arxiv.org/pdf/2408.04440
  - https://www.ornl.gov/news/gordon-bell-climate-prize-goes-kaust-frontier-users-exascale-climate-emulator
  - https://cemse.kaust.edu.sa/articles/2024/11/22/kaust-wins-nobel-high-performance-computing-climate-modeling
  - https://arxiv.org/html/2409.01712v1
  - https://arxiv.org/html/2410.09819v1
  - https://marcgenton.github.io/2025.AACGKL.IEEEHPEC.pdf
  - https://arxiv.org/html/2601.08082v3
  - https://arxiv.org/pdf/2610.25039
  - https://github.com/ecrc/exageostatcpp
  - https://www.nvidia.com/en-us/data-center/h100/
created: 2026-11-29
updated: 2026-11-29
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Covariance Matrices Are Smooth Away From the Diagonal|Covariance Matrices Are Smooth Away From the Diagonal]]
    - [[#Tile Low-Rank Storage|Tile Low-Rank Storage]]
    - [[#Why Small Tiles Tolerate Low Precision|Why Small Tiles Tolerate Low Precision]]
    - [[#Worked Example - A Precision Map and a TLR Tile on an H100|Worked Example - A Precision Map and a TLR Tile on an H100]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Tile Cholesky With Four Kinds of Tiles|The Tile Cholesky With Four Kinds of Tiles]]
    - [[#Choosing the Precision Map|Choosing the Precision Map]]
    - [[#Low-Rank Kernels and Recompression|Low-Rank Kernels and Recompression]]
    - [[#Conversion and Communication|Conversion and Communication]]
    - [[#Why a Dynamic Runtime Carries It|Why a Dynamic Runtime Carries It]]
    - [[#What Runs on the GPU Today|What Runs on the GPU Today]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Many big dense matrices in science, above all covariance matrices, carry most of their information in a band near the diagonal. Mixed-precision tile Cholesky stores the far tiles in FP32, FP16 or even FP8, and tile low-rank (TLR) Cholesky stores them as thin $UV^T$ factors; together they turn an $O(N^3)$ FP64 factorization into something several times to orders of magnitude cheaper while keeping the accuracy the application needs.*

- **The setting.** Gaussian-process models (geostatistics, climate emulators, kernel ridge regression for genomics) need the Cholesky factor of an $N \times N$ covariance matrix, with $N$ in the millions. Dense FP64 costs $N^3/3$ flops and $8N^2$ bytes: a 10M matrix is 800 TB ([Cao et al., SC22](https://marcgenton.github.io/2022.CAAPNBDGKLS.GB.pdf)).
- **Mixed precision per tile.** Cut the matrix into tiles (as in [[Task-Based Runtimes for Dense Linear Algebra]]). Keep the diagonal and a band in FP64; run the rest of the `TRSM`/`GEMM` work in FP32, FP16 or FP8 on [[Tensor Cores]]. A **precision map** says which tile gets which format, chosen either by distance from the diagonal (a band) or by each tile's norm relative to the whole matrix ([Abdulah et al. 2019](https://arxiv.org/pdf/2003.05324); [SC22](https://marcgenton.github.io/2022.CAAPNBDGKLS.GB.pdf)).
- **Tile low-rank.** Off-diagonal tiles of a smooth kernel compress to rank $k \ll b$ at a set accuracy (for example $10^{-8}$). Cholesky then costs $O(N^2 k)$ instead of $O(N^3)$; a 42M-point TLR Cholesky took under a day on Shaheen II where dense was estimated at about 77 days ([Cao et al., PASC 2020](https://www.netlib.org/utk/people/JackDongarra/PAPERS/extreme-cholesky-pasc-2020.pdf)).
- **Both at once.** SC22's Gordon Bell entry mixed dense FP64/FP32/FP16 tiles with TLR FP64/FP32 tiles on PaRSEC and reported up to 12x over dense FP64 on 16K Fugaku nodes ([SC22](https://marcgenton.github.io/2022.CAAPNBDGKLS.GB.pdf)).
- **Where it is now (Nov 2026).** The 2024 Gordon Bell Prize for Climate Modelling went to KAUST's exascale climate emulator, whose core is a band-mapped FP64/FP16 Cholesky that reached 0.976 EFlop/s (mixed-precision rate) on 36,100 MI250X GPUs of Frontier ([Abdulah et al., SC24](https://arxiv.org/pdf/2408.04440); [ORNL](https://www.ornl.gov/news/gordon-bell-climate-prize-goes-kaust-frontier-users-exascale-climate-emulator)). A companion genomics run used FP8 off-diagonal tiles on Alps GH200s ([Ltaief et al. 2024](https://arxiv.org/html/2409.01712v1)). On GPUs the dense mixed-precision path is mature; GPU TLR is still mostly research (H2OPUS-TLR), and the 2025 production stack ran its TLR tiles on CPUs ([Alomairy et al., HPEC 2025](https://marcgenton.github.io/2025.AACGKL.IEEEHPEC.pdf)).

## ***The Problem***
---
*A Gaussian-process likelihood needs the log-determinant and a solve with a huge dense covariance matrix, every optimizer step. In FP64 that is cubic work and quadratic memory, so the problem stops fitting long before the science stops wanting more points.*

The log-likelihood of observations $\mathbf{z}$ under a zero-mean Gaussian process with covariance $\Sigma(\theta)$ is

$$
\ell(\theta) = -\tfrac{N}{2}\log(2\pi) - \tfrac12 \log\lvert\Sigma(\theta)\rvert - \tfrac12\,\mathbf{z}^T\Sigma(\theta)^{-1}\mathbf{z}.
$$

*In plain words:* to score one guess of the model parameters $\theta$ (correlation length, smoothness, variance), you need the determinant of $\Sigma$ and $\Sigma^{-1}\mathbf{z}$. Both come from one Cholesky factor $\Sigma = LL^T$: the log-determinant is $2\sum_i \log L_{ii}$, and the solve is two triangular solves. Maximum likelihood estimation repeats this for every $\theta$ the optimizer tries, often dozens to hundreds of times ([Abdulah et al. 2019](https://arxiv.org/pdf/2003.05324)).

| $N$ (locations) | FP64 matrix size | Cholesky flops ($N^3/3$) |
|---|---|---|
| 100,000 | 80 GB | $3.3\times10^{14}$ |
| 1,000,000 | 8 TB | $3.3\times10^{17}$ |
| 10,000,000 | 800 TB | $3.3\times10^{20}$ |

At 10M points one factorization is 0.33 zettaflops, about 5.5 minutes of a machine sustaining 1 EFlop/s *if the matrix fit*; it does not fit in the HBM of any machine listed above, which is why the SC22 team quoted its 12x speedup against an FP64 run that "would fit in memory" only hypothetically ([SC22](https://marcgenton.github.io/2022.CAAPNBDGKLS.GB.pdf)).

Two observations break the wall:

1. **Most tiles carry little information.** Correlation decays with distance, so after a space-filling ordering the far-from-diagonal tiles are small in magnitude and smooth. They do not need 53 bits of mantissa.
2. **Most tiles are compressible.** A smooth kernel evaluated between two distant clusters of points is numerically low rank.

Mixed precision exploits the first, TLR the second. Neither is free: the matrix must stay positive definite through the whole factorization, and the statistics (parameter estimates and prediction error) must match the FP64 answer.

## ***Foundations***
---
*Three ideas carry the field: covariance matrices are smooth far from the diagonal, smooth tiles compress to thin low-rank factors, and the rounding error of a small tile is small in absolute terms. The worked example puts real numbers on all three.*

### Covariance Matrices Are Smooth Away From the Diagonal

A covariance kernel such as the Matérn family gives $\Sigma_{ij} = C(\lVert x_i - x_j \rVert;\theta)$, decreasing with distance. If points are ordered so that nearby points get nearby indices (Morton or Hilbert order), then:

- The diagonal tiles hold the strongest correlations (each point with its neighbors).
- A tile $(i,j)$ far from the diagonal relates two far-apart clusters: its entries are small and vary slowly.

How small and how slowly depends on the **correlation strength**. Weakly correlated fields (short correlation length) decay fast and tolerate aggressive compression and low precision; strongly correlated fields keep large off-diagonal entries. Every paper below reports results separately for weak, medium and strong correlation for this reason ([Abdulah et al. 2019](https://arxiv.org/pdf/2003.05324); [SC22](https://marcgenton.github.io/2022.CAAPNBDGKLS.GB.pdf)).

### Tile Low-Rank Storage

A $b \times b$ tile $A_{ij}$ is replaced by $U_{ij}V_{ij}^T$ with $U, V \in \mathbb{R}^{b\times k}$, where $k$ is the smallest rank meeting an accuracy threshold $\varepsilon$ (truncated SVD or randomized SVD). Diagonal tiles stay dense.

| Quantity | Dense tile | TLR tile |
|---|---|---|
| Storage | $b^2$ | $2bk$ |
| `GEMM` update cost | $2b^3$ | $O(bk^2)$ plus recompression |
| Whole Cholesky | $O(N^3)$ flops, $O(N^2)$ memory | $O(N^2k)$ flops with $b = O(\sqrt N)$; memory observed $O(N^{1.5})$ |

Complexities from [Cao et al., PASC 2020](https://www.netlib.org/utk/people/JackDongarra/PAPERS/extreme-cholesky-pasc-2020.pdf) and [Boukaram et al.](https://arxiv.org/pdf/2108.11932). TLR is the "flat" member of the hierarchical-matrix family: unlike $\mathcal{H}$ or $\mathcal{H}^2$ matrices it has no tree, so it maps directly onto the tile DAG a runtime already knows how to schedule.

### Why Small Tiles Tolerate Low Precision

Storing a tile in a format with unit roundoff $u_{low}$ perturbs it by about $u_{low}\lVert A_{ij}\rVert$. What matters for the final answer is that perturbation *relative to the whole matrix*. If every tile's error stays below $u_{high}\lVert A\rVert_F / NT$ (with $NT$ tiles per dimension, so $NT^2$ tiles), the errors add up in quadrature to at most $u_{high}\lVert A\rVert_F$. That gives the tile-centric rule used from SC22 onward:

$$
\lVert A_{ij}\rVert_F \;<\; \frac{u_{high}\,\lVert A\rVert_F}{NT \cdot u_{low}} \quad\Longrightarrow\quad \text{tile } (i,j) \text{ may be stored in precision } u_{low},
$$

and the paper states that the resulting matrix satisfies $\lVert \hat A - A\rVert_F \le u_{high}\lVert A\rVert_F$ ([SC22](https://marcgenton.github.io/2022.CAAPNBDGKLS.GB.pdf)). *In plain words:* the smaller a tile is compared with the whole matrix, the fewer bits it needs, and the target accuracy $u_{high}$ is a knob for how much total error you accept. The same "error is demagnified by the size of what you round" argument underlies mixed-precision low-rank approximation, where singular vectors with small singular values are stored in bfloat16 or FP32 ([Amestoy et al.](https://www.lip6.fr/Theo.Mary/doc/MixedBLR.pdf)).

Unit roundoffs used below (see [[Low-Precision Formats - FP8, FP4 and MX]]):

| Format | Mantissa bits | Unit roundoff $u$ |
|---|---|---|
| FP64 | 52 | $2^{-53} \approx 1.1\times10^{-16}$ |
| FP32 | 23 | $2^{-24} \approx 6.0\times10^{-8}$ |
| FP16 | 10 | $2^{-11} \approx 4.9\times10^{-4}$ |
| FP8 E4M3 | 3 | $2^{-4} = 6.25\times10^{-2}$ |

### Worked Example - A Precision Map and a TLR Tile on an H100

Take $N = 100{,}000$ points cut into $b = 1{,}000$ tiles, so $NT = 100$. The diagonal of $\Sigma$ is 1 (unit variance), so $\lVert A\rVert_F \ge \sqrt N \approx 316$.

**Which precision can a far tile use?** Suppose a far tile's entries are all about $10^{-4}$. Then $\lVert A_{ij}\rVert_F \approx \sqrt{10^6}\times10^{-4} = 0.1$, and $\lVert A_{ij}\rVert_F/\lVert A\rVert_F \le 0.1/316 \approx 3.2\times10^{-4}$.

| Target $u_{high}$ | FP32 threshold $u_{high}/(NT\,u_{32})$ | FP16 threshold $u_{high}/(NT\,u_{16})$ | Verdict for this tile |
|---|---|---|---|
| $10^{-8}$ (near-FP64 likelihood) | $10^{-8}/(100 \times 6\times10^{-8}) \approx 1.7\times10^{-3}$ | $10^{-8}/(100\times4.9\times10^{-4}) \approx 2\times10^{-7}$ | FP32 yes, FP16 no |
| $10^{-4}$ (statistics-level tolerance) | 17 (always) | $10^{-4}/(100\times4.9\times10^{-4}) \approx 2\times10^{-3}$ | FP16 yes |

*In plain words:* the same tile is FP32-only if you insist on near-FP64 accuracy, but drops to FP16 if the statistics only need about four digits. That choice of $u_{high}$ is exactly where the "accuracy versus speed" debate lives.

**What does the tile cost?** On an H100 SXM (67 TFLOP/s FP64 Tensor Core, about 989 TFLOP/s dense FP16 and 1,979 TFLOP/s dense FP8, 3.35 TB/s HBM3; [NVIDIA](https://www.nvidia.com/en-us/data-center/h100/)), one $1024^3$ tile `GEMM` is $2\times1024^3 \approx 2.15\times10^9$ flops:

| Format | Ideal time | Bytes for three tiles | Time just to stream them |
|---|---|---|---|
| FP64 | 32 µs | 25 MB | 7.5 µs |
| FP16 | 2.2 µs | 6.3 MB | 1.9 µs |
| FP8 | 1.1 µs | 3.1 MB | 0.9 µs |

So dropping a tile from FP64 to FP16 buys up to about 15x in arithmetic, but the FP16 task is now only a couple of microseconds long: about the same as the runtime's per-task overhead discussed in [[Task-Based Runtimes for Dense Linear Algebra#Granularity - The Central Tension|Task-Based Runtimes]]. Low precision pushes tiles toward being too small to schedule.

**What does TLR save?** With rank $k = 30$ (typical of the 16-48 range H2OPUS-TLR reports for 3D covariance at $10^{-6}$; [Boukaram et al.](https://arxiv.org/pdf/2108.11932)), the tile stores $2bk = 60{,}000$ numbers instead of $10^6$: 480 KB instead of 8 MB in FP64, about 17x less. A low-rank update is $O(bk^2) \approx 10^6$ times a constant in the tens, roughly $10^7$ flops against $2\times10^9$ dense, about two orders of magnitude fewer. But those $10^7$ flops come as skinny `GEMM`s, QR and small SVDs that run at a small fraction of peak, which is why GPU TLR depends on batching (see [[Batched Small-Matrix Linear Algebra]]).

## ***How We Got Here***
---
*Two KAUST-led lines, TLR compression (HiCMA) and mixed precision (ExaGeoStat), started on CPUs around 2017-2019, merged on the PaRSEC runtime with ICL, and grew into Gordon Bell entries on Fugaku, Frontier and Alps.*

```mermaid
timeline
    title Tile Low-Rank and Mixed-Precision Cholesky
    2017-2018 : HiCMA TLR Cholesky on StarPU (Akbudak et al.)
              : ExaGeoStat geostatistics framework
    2019-2020 : Mixed-precision tile Cholesky, FP64 band + FP32 (HiPC 2019)
              : Lorapo TLR Cholesky on PaRSEC, 42M points (PASC 2020)
    2021-2022 : FP64/FP32/FP16 on Summit V100s with PaRSEC (TPDS 2022)
              : H2OPUS-TLR, batched TLR Cholesky on one GPU
              : MP + TLR on Fugaku, norm-based precision map (SC22 Gordon Bell finalist)
    2024 : Climate emulator, FP64/FP16 Cholesky at 0.976 EFlop/s on Frontier (Gordon Bell climate prize)
         : GWAS kernel ridge regression with FP8 tiles on Alps (Gordon Bell finalist)
    2025-2026 : TLR + MP energy study on Frontier, Alps, Shaheen III (HPEC 2025)
              : Auto-tuned adaptive precision on GH200 and MI250X (2026)
```

- **TLR on CPUs (2017-2020).** HiCMA (Hierarchical Computations on Manycore Architectures) introduced TLR Cholesky on the StarPU runtime. The PaRSEC port, Lorapo, added dynamically sized messages (send only the actual rank) and a "band distribution" that puts the dense diagonal band on its own process grid; it factored 42M-point 3D covariance matrices on 4,096 Shaheen II nodes in about a day ([PASC 2020](https://www.netlib.org/utk/people/JackDongarra/PAPERS/extreme-cholesky-pasc-2020.pdf)).
- **Mixed precision by band (2019).** Abdulah et al. kept `diag_thick` tiles around the diagonal in FP64 and converted the rest to FP32. With 10% FP64 and 90% FP32 they reported about 1.7-2.2x on K80, P100 and V100 GPUs and up to 1.6x on Shaheen II, with parameter estimates close to FP64. Pure FP32 failed because the covariance can lose positive definiteness, so the FP64 band is mandatory ([Abdulah et al. 2019](https://arxiv.org/pdf/2003.05324)).
- **Adding FP16 on GPUs (2021-2022).** Moving from StarPU/Chameleon to PaRSEC, the TPDS paper added a third band in FP16, using tensor-core `HGEMM` only (other kernels had no half-precision versions). On 128 Summit nodes the 1% FP64 / 99% FP16 variant reached 9.1 PFlop/s, 2.64x over FP64; a smooth wind-speed dataset showed degraded estimates once 90% of tiles were FP32, a reminder that the safe ratio depends on the data ([TPDS 2022](https://netlib.org/utk/people/JackDongarra/PAPERS/accer-geo-ipds-2022.pdf)).
- **GPU TLR (2021).** H2OPUS-TLR did a left-looking TLR Cholesky and $LDL^T$ entirely on one V100 with batched kernels and adaptive randomized approximation, above 1.2 TFLOP/s in FP64, factoring a 131K 2D covariance matrix to $10^{-2}$ in under 4 seconds ([Boukaram et al.](https://arxiv.org/pdf/2108.11932)).
- **MP + TLR together (SC22).** Five tile kinds (dense FP64/FP32/FP16, TLR FP64/FP32), a norm-based precision rule, a rank cut-off back to dense, and auto-tuning of the dense band width, all on PaRSEC. Up to 12x over dense FP64 on 16K Fugaku nodes and up to 79% less memory ([SC22](https://marcgenton.github.io/2022.CAAPNBDGKLS.GB.pdf); finalist status from [HPEC 2025](https://marcgenton.github.io/2025.AACGKL.IEEEHPEC.pdf)).
- **Exascale (2024).** See [[#Where It Is Now|Where It Is Now]].

## ***How It Works***
---
*The algorithm is ordinary right-looking tile Cholesky; what changes is that each tile carries a format tag, each kernel is dispatched by the formats of its operands, and the runtime converts tiles as they move. The hard parts are choosing the map and keeping the low-precision tiles from breaking definiteness.*

### The Tile Cholesky With Four Kinds of Tiles

The loop is the same four-kernel tile Cholesky as in [[Dense LU and Cholesky Factorization on GPUs]] and [[Task-Based Runtimes for Dense Linear Algebra#Tile Algorithms and the Task DAG|Task-Based Runtimes]]. A simplified dispatch, in C-like pseudocode:

```c
for (k = 0; k < nt; k++) {
    dpotrf(A[k][k]);                                   // diagonal tile: always dense FP64
    for (m = k+1; m < nt; m++)
        trsm_by_format(fmt[m][k], A[k][k], A[m][k]);   // dense FP64/FP32 TRSM, or TRSM on V of a U*V^T tile
    for (m = k+1; m < nt; m++) {
        dsyrk(A[m][k], A[m][m]);                       // update the next diagonal tile in FP64
        for (n = k+1; n < m; n++)
            gemm_by_format(fmt[m][n], A[m][k], A[n][k], A[m][n]);
            // FP64 DGEMM, FP32 SGEMM, FP16/FP8 tensor-core GEMM,
            // or a low-rank update followed by recompression
    }
}
```

Line by line:

- `dpotrf(A[k][k])`: the diagonal tile is always dense and always FP64. This is the part that guarantees positive definiteness; every variant in the papers keeps it.
- `trsm_by_format(...)`: the panel solve. For a dense tile it is `DTRSM` or `STRSM`; for a TLR tile $UV^T$ only the $V$ factor needs the triangular solve, because $(UV^T)L^{-T} = U(L^{-1}V)^T$.
- `dsyrk(...)`: the update to the next diagonal tile stays in FP64 for the same definiteness reason.
- `gemm_by_format(fmt[m][n], ...)`: the trailing update, which is almost all the flops. The format of the *output* tile picks the kernel. In practice inputs are converted down to the output's precision (or the tile's precision is fixed for its lifetime), and the GPU runs whatever `GEMM` the vendor library offers for that type, such as FP16 or FP8 tensor-core `GEMM` with wider accumulation ([[cuBLAS and cuDNN]], [[Tensor Cores]]).

The 2019 code kept an FP32 copy of each diagonal tile, so the same column's FP32 solves did not convert it repeatedly, and stored FP32 tiles in the unused upper triangle to save memory ([Abdulah et al. 2019](https://arxiv.org/pdf/2003.05324)).

### Choosing the Precision Map

```mermaid
flowchart TD
    T["Off-diagonal tile (i,j)"] --> R{"Compressible?<br/>rank k at threshold eps<br/>below the dense crossover"}
    R -- yes --> LR["TLR tile U V^T"]
    R -- no --> D["Dense tile"]
    LR --> NL{"Norm rule with u_FP32:<br/>is ||A_ij|| below u_high ||A|| / (NT u_FP32)?"}
    NL -- yes --> LR32["TLR FP32"]
    NL -- no --> LR64["TLR FP64"]
    D --> N16{"Norm rule with u_FP16<br/>(or u_FP8)?"}
    N16 -- yes --> D16["Dense FP16 / FP8"]
    N16 -- no --> N32{"Norm rule with u_FP32?"}
    N32 -- yes --> D32["Dense FP32"]
    N32 -- no --> D64["Dense FP64"]
```

This is a reading of the SC22 scheme ([SC22](https://marcgenton.github.io/2022.CAAPNBDGKLS.GB.pdf)); the published papers use four families of rule:

| Rule | How it decides | Used in | Strength | Weakness |
|---|---|---|---|---|
| **Band** | Distance from diagonal: first $a\%$ of tiles FP64, next $b\%$ FP32, rest FP16 | HiPC 2019, TPDS 2022, SC24 climate runs | Trivial, predictable cost, regular DAG | Ignores the data; the safe band width differs per dataset |
| **Norm-based (tile-centric)** | $\lVert A_{ij}\rVert_F$ against $u_{high}\lVert A\rVert_F/(NT\,u_{low})$ | SC22, OOC Cholesky 2024, HPEC 2025, GWAS 2024 | Ties precision to an error bound; adapts to correlation strength | Needs global and per-tile norms; bound is on $A$, not on the factor |
| **Auto-tuned threshold with checks** | Start at a tolerance (e.g. $10^{-4}$), shrink by 0.9 until FP16 range and relative-magnitude checks pass | Excursion-set work, 2026 | Catches FP16 overflow/underflow the norm rule misses | Heuristic; authors say it does not bound the factorization error |
| **Recursion level** | Large off-diagonal blocks of a recursive Cholesky in FP16, inner blocks FP32/FP64, with per-block scaling | MIT hierarchical recursive precision, 2026 | Pure `GEMM` workload on matrix units | Static; fails on matrices with huge dynamic range |

Sources: [Abdulah et al. 2019](https://arxiv.org/pdf/2003.05324), [TPDS 2022](https://netlib.org/utk/people/JackDongarra/PAPERS/accer-geo-ipds-2022.pdf), [SC22](https://marcgenton.github.io/2022.CAAPNBDGKLS.GB.pdf), [SC24](https://arxiv.org/pdf/2408.04440), [Ren et al.](https://arxiv.org/html/2410.09819v1), [HPEC 2025](https://marcgenton.github.io/2025.AACGKL.IEEEHPEC.pdf), [Zhang et al.](https://arxiv.org/pdf/2610.25039), [Carrica et al.](https://arxiv.org/html/2601.08082v3).

The SC22 team also **auto-tunes the dense band width**: it estimates time-to-solution for several band sizes and picks the fastest, since a TLR tile whose rank is too high is slower than the dense tile it replaced ([SC22](https://marcgenton.github.io/2022.CAAPNBDGKLS.GB.pdf)).

**Range, not just precision.** FP16's largest value is 65,504 and its smallest normal is about $6\times10^{-5}$; FP8 E4M3 is narrower still. A tile that passes the norm rule can still have entries that underflow. The 2026 excursion-set work scales the covariance and rescales operands to keep values in range, and checks the max/min ratio of each FP16 tile ([Zhang et al.](https://arxiv.org/pdf/2610.25039)); MIT's recursive scheme scales each block by its infinity norm before the FP16 `GEMM` ([Carrica et al.](https://arxiv.org/html/2601.08082v3)).

### Low-Rank Kernels and Recompression

- **Compression.** Each off-diagonal tile is generated and compressed with a randomized SVD to threshold $\varepsilon$ (SC22 and PASC 2020 use $10^{-8}$) ([PASC 2020](https://www.netlib.org/utk/people/JackDongarra/PAPERS/extreme-cholesky-pasc-2020.pdf)).
- **`LR_GEMM` grows the rank.** $C - AB^T$ with three rank-$k$ tiles is a sum with rank up to $2k$ or $3k$, so every update ends with a **recompression** (QR of the stacked factors, then a small SVD) back to rank $\le k'$ at threshold $\varepsilon$. This is where most TLR time goes, and it is made of small, latency-bound kernels.
- **Rank cut-off.** SC22 measured that above rank about 200 an FP64 TLR `GEMM` costs more than a dense one, and converts such tiles back to dense ([SC22](https://marcgenton.github.io/2022.CAAPNBDGKLS.GB.pdf)). HPEC 2025 does the same check before the factorization starts ([HPEC 2025](https://marcgenton.github.io/2025.AACGKL.IEEEHPEC.pdf)).
- **Uneven ranks.** Statistical kernels showed more than 2.8x gap between average and maximum rank; 3D squared-exponential the most, which caused the worst load imbalance ([PASC 2020](https://www.netlib.org/utk/people/JackDongarra/PAPERS/extreme-cholesky-pasc-2020.pdf)).
- **On a GPU.** H2OPUS-TLR avoids forming dense updates at all: it compresses each tile of $L$ once, when needed, by sampling the update with matrix products (adaptive randomized approximation), and runs those products as non-uniform batched `GEMM`s. Tiles are sorted by rank and fed to the batch so high-rank tiles do not leave the GPU idle; Schur compensation and modified Cholesky on diagonal tiles protect definiteness ([Boukaram et al.](https://arxiv.org/pdf/2108.11932)).

### Conversion and Communication

A tile is stored in one format but read by tasks that may need another. Two policies:

| Policy | What moves on the network | Used by |
|---|---|---|
| **Receiver-based** | The tile in its stored precision; each receiver converts locally | TPDS 2022 |
| **Sender-based** | The tile already converted to what the receiving task needs; can be smaller | SC24 (dynamic, sender-driven allocation) |

Sender-based conversion shrinks messages when the consumer needs a lower precision and avoids converting the same tile again for each of several `GEMM`s; the SC24 team also changed PaRSEC's collective priorities from bandwidth to latency to reduce starvation at full-machine scale ([SC24](https://arxiv.org/pdf/2408.04440); [TPDS 2022](https://netlib.org/utk/people/JackDongarra/PAPERS/accer-geo-ipds-2022.pdf)). TLR adds a second win: messages carry $2bk$ numbers at the tile's actual rank, which cut one 3D case's communication volume by about 12x ([PASC 2020](https://www.netlib.org/utk/people/JackDongarra/PAPERS/extreme-cholesky-pasc-2020.pdf)).

On a single node, the out-of-core variant applies the same idea to CPU-GPU traffic: tiles cross PCIe or NVLink-C2C in the lowest precision the consumer accepts, which matters more than the arithmetic once the matrix spills out of HBM ([Ren et al.](https://arxiv.org/html/2410.09819v1); see [[Coherent CPU-GPU Superchips]]).

### Why a Dynamic Runtime Carries It

With a precision map and ranks, tiles in the same DAG differ in cost by one to two orders of magnitude (an FP64 dense `GEMM` versus an FP8 one, or a rank-10 versus a rank-150 TLR update). A static schedule tuned for uniform tiles leaves GPUs idle; a dataflow runtime just runs whatever is ready. PaRSEC handles the per-tile precision conversion and the dense/TLR mix as part of the task graph, and its hybrid "band distribution" places the dense band on its own process grid ([PASC 2020](https://www.netlib.org/utk/people/JackDongarra/PAPERS/extreme-cholesky-pasc-2020.pdf); [SC22](https://marcgenton.github.io/2022.CAAPNBDGKLS.GB.pdf)). This is the main real-world case for the runtimes in [[Task-Based Runtimes for Dense Linear Algebra]]. The exception is a fixed map on one node, where KAUST's out-of-core work used a *static* left-looking schedule and beat cuSOLVER's FP64 Cholesky by about 20% on a GH200 ([Ren et al.](https://arxiv.org/html/2410.09819v1)).

### What Runs on the GPU Today

| Piece | On GPUs? | Notes |
|---|---|---|
| Dense FP64 / FP32 tiles | Yes | Vendor BLAS (`DGEMM`, `SGEMM`, `TRSM`) |
| Dense FP16 tiles | Yes | Tensor-core `GEMM`; only the `GEMM` had a half version in 2022 |
| Dense FP8 tiles | Yes, Hopper and later | E4M3 via cuBLASLt in the GWAS run ([Ltaief et al. 2024](https://arxiv.org/html/2409.01712v1)) |
| Precision conversion | Yes | Done by the runtime as tiles move |
| TLR tiles | Research codes only | H2OPUS-TLR on one GPU; in the 2025 PaRSEC/ExaGeoStat runs, TLR tiles ran on CPUs and dense tiles on GPUs ([HPEC 2025](https://marcgenton.github.io/2025.AACGKL.IEEEHPEC.pdf)) |

## ***Where It Is Now***
---
*As of late November 2026, dense mixed-precision tile Cholesky is a proven exascale technique on NVIDIA and AMD GPUs, with FP8 already used for off-diagonal tiles. TLR delivers the biggest savings but is still mostly a CPU technique at scale, and precision maps are still chosen by heuristics rather than proven bounds on the result.*

- **2024 Gordon Bell Prize for Climate Modelling.** KAUST and partners won with an exascale climate emulator ([ORNL](https://www.ornl.gov/news/gordon-bell-climate-prize-goes-kaust-frontier-users-exascale-climate-emulator); [KAUST](https://cemse.kaust.edu.sa/articles/2024/11/22/kaust-wins-nobel-high-performance-computing-climate-modeling)). The emulator transforms climate fields into spherical-harmonic coefficients, fits a vector autoregressive model, and draws new realizations from $N(0, U)$ using the Cholesky factor of the residual covariance $U$, a matrix whose factorization costs $O(L^6)$ in the harmonic degree $L$. The runs used **band** precision maps (FP64 band, rest FP16 for the record runs) on PaRSEC with sender-based conversion; no TLR ([SC24](https://arxiv.org/pdf/2408.04440)).

| System | Nodes / GPUs | Matrix size | Rate (mixed-precision) |
|---|---|---|---|
| Frontier | 9,025 / 36,100 MI250X | 27.24M | 0.976 EFlop/s |
| Alps | 1,936 / 7,744 GH200 | 15.73M | 0.739 EFlop/s |
| Summit | 3,072 / 18,432 V100 | 12.58M | 0.375 EFlop/s |
| Leonardo | 1,024 / 4,096 A100 | 8.39M | 0.243 EFlop/s |

  Rates mix FP64 and FP16 operations and exceed the FP64 peak of the same nodes, so they are not a percent-of-peak figure. On 2,048 Summit nodes the speedups over FP64 were 2x (FP64/FP32), 3.2x (FP64/FP32/FP16) and 5.2x (FP64/FP16) ([SC24](https://arxiv.org/pdf/2408.04440)).
- **FP8 tiles (2024).** KAUST, NVIDIA and partners ran multivariate genome-wide association with kernel ridge regression, whose "Associate" phase is a tile-adaptive mixed-precision Cholesky of $K + \alpha I$. On Alps all off-diagonal tiles went to FP8 (E4M3, because of cuBLASLt operand rules); the whole pipeline sustained 1.805 mixed-precision ExaOp/s on 8,100 GH200s. FP8 lowered prediction correlation on synthetic data (0.56 versus 0.70 for FP16) while still beating linear ridge regression in FP16 ([Ltaief et al. 2024](https://arxiv.org/html/2409.01712v1)). KAUST reports being a double Gordon Bell finalist that year ([KAUST](https://cemse.kaust.edu.sa/articles/2024/11/22/kaust-wins-nobel-high-performance-computing-climate-modeling)); that the GWAS paper is the second entry is my reading, since its text carries a Gordon Bell justification.
- **Energy and memory (2025).** The HPEC 2025 study combined TLR, mixed precision and PaRSEC across three machines. Dense+MP gave up to 4.1x over dense FP64 on Frontier; on 2,048 Shaheen III CPU nodes, TLR+MP cut a 6.22M solve from 6,207 s to 2,456 s, and on 512 nodes cut energy from 2,020 MJ to 575 MJ (71.6% less). Frontier and Alps ran dense+MP only, because there was no GPU TLR implementation in that stack ([HPEC 2025](https://marcgenton.github.io/2025.AACGKL.IEEEHPEC.pdf)).
- **Out-of-core and superchips.** A static, left-looking mixed-precision Cholesky that streams tiles from host memory reached 136.1 TFlop/s mixed precision on one GH200 (58.9 TFlop/s FP64) and up to 3x over FP64-only, with NVLink-C2C clearly ahead of PCIe ([Ren et al.](https://arxiv.org/html/2410.09819v1)).
- **2026 research.** Zhang et al. (arXiv, Oct 2026) extended adaptive mixed-precision Cholesky and a new mixed-precision `TRMM` to confidence regions of spatial excursion sets on A100, GH200 (JUPITER) and MI250X (Frontier), with an auto-tuned FP16 threshold; regions differed from FP64 in only 0.03-0.54% of grid cells ([Zhang et al.](https://arxiv.org/pdf/2610.25039)). MIT's hierarchical recursive precision (arXiv, Jan 2026) reached up to 5.32x over FP64 cuSOLVER on an H200, but only 1.54x on an MI300X, limited by missing mixed-precision `GEMM` in its Julia stack ([Carrica et al.](https://arxiv.org/html/2601.08082v3)).
- **Software.** ExaGeoStatCPP, the C++ successor of ExaGeoStat, needs PaRSEC for the full climate emulator (StarPU is the default runtime) and lists TLR integration on its roadmap; its README says it does not yet build with CUDA 12 or newer ([GitHub](https://github.com/ecrc/exageostatcpp), read Nov 29, 2026). None of cuSOLVER, rocSOLVER or MAGMA ships a TLR or per-tile mixed-precision Cholesky (my reading of their documented APIs; they offer uniform-precision factorization plus iterative refinement, see [[Mixed-Precision Iterative Refinement and HPL-MxP]]).

## ***Trade-offs & Open Problems***
---
*Every saving here is bought with approximation, so the real question is always whether the statistics survive. The open problems are rigorous precision maps, fast GPU TLR, and keeping very short low-precision tasks from drowning in runtime overhead.*

| Choice | Gains | Costs |
|---|---|---|
| Band precision map | Simple, regular, easy to tune once | Data-blind; wrong band breaks accuracy or definiteness |
| Norm-based map | Error bound on $A$; adapts to correlation | Bound on $A$, not on $L$ or the likelihood; FP16/FP8 range issues need separate checks |
| FP16 / FP8 off-diagonal tiles | 3-15x arithmetic, 2-4x less memory and traffic per tile | Tiny tasks; strong correlation needs more FP64; more optimizer iterations |
| TLR tiles | $O(N^2k)$ flops, $O(N^{1.5})$ memory, order-of-magnitude savings | Recompression is latency-bound; uneven ranks unbalance load; little GPU support |
| Iterative refinement instead | FP64-accurate solve from a low-precision factor | Needs a solve, not the factor itself; log-determinant still carries factor error |

Open problems:

- **Accuracy of the statistics, not the matrix.** The norm rule bounds $\lVert\hat A - A\rVert$, but the application needs the log-determinant, the solve and, downstream, parameter estimates. Strongly correlated fields needed more likelihood iterations under mixed precision, sometimes enough to make total MLE time *longer* than FP64 ([Abdulah et al. 2019](https://arxiv.org/pdf/2003.05324)).
- **Positive definiteness.** Low-precision off-diagonal tiles can make the computed matrix indefinite. Every scheme keeps the diagonal (and usually a band) in FP64; GPU TLR adds Schur compensation and diagonal modification ([Boukaram et al.](https://arxiv.org/pdf/2108.11932)). A general guarantee for FP8 tiles does not exist.
- **GPU TLR at scale.** Batched variable-rank QR/SVD and recompression run far below peak; the 2025 production runs put TLR on CPUs ([HPEC 2025](https://marcgenton.github.io/2025.AACGKL.IEEEHPEC.pdf)). Tensor-core low-rank updates, and mixed-precision factors inside each TLR tile in the style of [Amestoy et al.](https://www.lip6.fr/Theo.Mary/doc/MixedBLR.pdf), are open directions ([[Batched Eigenvalue and SVD Solvers on GPUs]]).
- **Granularity collapse.** An FP8 tile `GEMM` at $b = 1024$ is about a microsecond on an H100, close to runtime overhead. Larger tiles hurt the precision map's resolution; smaller ones drown the scheduler ([[Task-Based Runtimes for Dense Linear Algebra#Trade-offs & Open Problems|Task-Based Runtimes]]).
- **Fewer FP64 units.** As FP64 throughput stalls or shrinks on new GPUs, the FP64 band becomes the bottleneck. Running it with [[Floating-Point Emulation on Tensor Cores]] is a natural next step that has not been reported for these codes (my reading of the cited papers).
- **Portability.** AMD lacked some mixed-precision `GEMM` paths in at least one 2026 stack ([Carrica et al.](https://arxiv.org/html/2601.08082v3)), and ExaGeoStatCPP's CUDA version cap shows how fast these research codes fall behind the vendor toolchains ([GitHub](https://github.com/ecrc/exageostatcpp)).

## ***Resources***
---
*Start with the 2019 mixed-precision paper for the core idea and the PASC 2020 paper for TLR, then SC22 for how they combine and SC24 for the exascale runs.*

**Foundations**
- [Geostatistical Modeling and Prediction Using Mixed-Precision Tile Cholesky Factorization](https://arxiv.org/pdf/2003.05324), Abdulah, Ltaief, Sun, Genton, Keyes (HiPC 2019).
- [Extreme-Scale Task-Based Cholesky Factorization Toward Climate and Weather Prediction Applications](https://www.netlib.org/utk/people/JackDongarra/PAPERS/extreme-cholesky-pasc-2020.pdf), Cao et al., PASC 2020.
- [Mixed Precision Low Rank Approximations and their Application to Block Low Rank LU Factorization](https://www.lip6.fr/Theo.Mary/doc/MixedBLR.pdf), Amestoy et al., 2022 (the theory behind norm-scaled precision).

**Development**
- [Accelerating Geostatistical Modeling and Prediction With Mixed-Precision Computations: A High-Productivity Approach With PaRSEC](https://netlib.org/utk/people/JackDongarra/PAPERS/accer-geo-ipds-2022.pdf), Abdulah et al., IEEE TPDS 33(4), 2022.
- [H2OPUS-TLR: High Performance Tile Low Rank Symmetric Factorizations using Adaptive Randomized Approximation](https://arxiv.org/pdf/2108.11932), Boukaram, Zampini, Turkiyyah, Keyes.
- [Reshaping Geostatistical Modeling and Prediction for Extreme-Scale Environmental Applications](https://marcgenton.github.io/2022.CAAPNBDGKLS.GB.pdf), Cao et al., SC22.

**Where it is now**
- [Boosting Earth System Model Outputs and Saving PetaBytes in Their Storage Using Exascale Climate Emulators](https://arxiv.org/pdf/2408.04440), Abdulah et al., SC24; prize coverage from [ORNL](https://www.ornl.gov/news/gordon-bell-climate-prize-goes-kaust-frontier-users-exascale-climate-emulator) and [KAUST](https://cemse.kaust.edu.sa/articles/2024/11/22/kaust-wins-nobel-high-performance-computing-climate-modeling).
- [Toward Capturing Genetic Epistasis From Multivariate Genome-Wide Association Studies Using Mixed-Precision Kernel Ridge Regression](https://arxiv.org/html/2409.01712v1), Ltaief et al., 2024.
- [Accelerating Mixed-Precision Out-of-Core Cholesky Factorization with Static Task Scheduling](https://arxiv.org/html/2410.09819v1), Ren, Ltaief, Abdulah, Keyes, 2024.
- [Sustainably Modeling a Sustainable Future Climate](https://marcgenton.github.io/2025.AACGKL.IEEEHPEC.pdf), Alomairy et al., IEEE HPEC 2025.
- [Hierarchical Recursive Precision for Accelerating Symmetric Linear Solves on MXUs](https://arxiv.org/html/2601.08082v3), Carrica, Alomairy, Ringoot, Edelman, 2026.
- [Mixed-Precision GPU Acceleration for Confidence Regions of Spatial Excursion Sets](https://arxiv.org/pdf/2610.25039), Zhang et al., 2026.

**Software and hardware**
- [ExaGeoStatCPP](https://github.com/ecrc/exageostatcpp) (KAUST ECRC).
- [NVIDIA H100](https://www.nvidia.com/en-us/data-center/h100/) (figures for the worked example).

## ***Related Notes***
---
*The runtime and factorization notes explain what is being scheduled; the precision notes explain the formats and the other ways to get accurate answers from low-precision hardware.*

- [[Task-Based Runtimes for Dense Linear Algebra]] — PaRSEC and StarPU, which schedule these irregular-cost tile graphs.
- [[Dense LU and Cholesky Factorization on GPUs]] — The uniform-precision tile Cholesky this note modifies.
- [[Mixed-Precision Iterative Refinement and HPL-MxP]] — The other mixed-precision route: factor low, refine to FP64.
- [[Floating-Point Emulation on Tensor Cores]] — A possible way to run the FP64 band on low-precision units.
- [[Low-Precision Formats - FP8, FP4 and MX]] — FP16 and FP8 ranges and unit roundoffs.
- [[Tensor Cores]] — Where the FP16 and FP8 tile `GEMM`s run.
- [[Batched Small-Matrix Linear Algebra]] — The batched kernels GPU TLR depends on.
- [[Batched Eigenvalue and SVD Solvers on GPUs]] — The small SVDs and QRs inside recompression.
- [[cuBLAS and cuDNN]] — The vendor `GEMM`s, including cuBLASLt FP8.
- [[Tiled Matrix Multiplication (GEMM)]] — Why the trailing update dominates.
- [[Coherent CPU-GPU Superchips]] — NVLink-C2C, which helps the out-of-core variant.
- [[Stochastic Rounding on GPUs]] — Another way to control low-precision rounding error.
- [[Floating-Point Error Analysis Tools]] — Tools for checking how much error a precision map adds.
- [[Algorithm-Based Fault Tolerance]] — Protecting day-long TLR factorizations.
