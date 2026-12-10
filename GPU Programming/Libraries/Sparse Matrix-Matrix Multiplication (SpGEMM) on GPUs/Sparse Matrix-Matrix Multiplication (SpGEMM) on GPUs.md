---
tags:
  - gpu-programming
  - libraries
  - linear-algebra
  - sparse
  - spgemm
  - cusparse
  - hashing
  - multigrid
aliases:
  - SpGEMM
  - SpGEMM on GPUs
  - Sparse x Sparse Matrix Multiplication
  - Sparse General Matrix-Matrix Multiplication
status: complete
sources:
  - https://doi.org/10.1145/355791.355796
  - https://arxiv.org/pdf/2002.11273
  - https://ideals.illinois.edu/items/42610/bitstreams/128203/data.pdf
  - https://api.crossref.org/works/10.1145%2F2699470
  - https://arxiv.org/pdf/1504.05022
  - https://www.sc16.supercomputing.org/sc-archive/tech_poster/poster_files/post180s2-file2.pdf
  - https://arxiv.org/pdf/1801.03065
  - https://www.tugraz.at/fileadmin/user_upload/Institute/ICG/Downloads/team_steinberger/Publications/spECK.pdf
  - https://arxiv.org/pdf/2009.14600
  - https://www.ssslab.cn/assets/papers/2022-niu-tilespgemm.pdf
  - https://arxiv.org/pdf/2206.07244
  - https://arxiv.org/pdf/2207.13848
  - https://www.ssslab.cn/assets/papers/2024-lu-AmgT-final.pdf
  - https://hnuhpc.github.io/DeepThinking/publication/ieee-international-symposium-on-high-performance-computer-architecture2025
  - https://arxiv.org/pdf/2604.19004
  - https://arxiv.org/pdf/2607.22866
  - https://arxiv.org/abs/2603.21444
  - https://arxiv.org/abs/2504.06408v2
  - https://arxiv.org/abs/2512.12036v1
  - https://zenodo.org/records/19649488
  - https://docs.nvidia.com/cuda/cusparse/generic-api/generic-api-functions.html
  - https://docs.nvidia.com/cuda/archive/13.0.0/cuda-toolkit-release-notes/index.html
  - https://docs.nvidia.com/cuda/archive/13.4.2/pdf/CUDA_Toolkit_Release_Notes.pdf
  - https://forums.developer.nvidia.com/t/repetitive-calls-to-cusparsespgemm/144686
  - https://rocm.docs.amd.com/projects/hipfort/en/develop/doxygen/html/interfacehipfort__rocsparse_1_1rocsparse__spgemm.html
  - https://www.nvidia.com/en-us/data-center/h100/
created: 2026-12-09
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Four Ways to Write C = AB|Four Ways to Write C = AB]]
    - [[#Products, Output Size and the Compression Ratio|Products, Output Size and the Compression Ratio]]
    - [[#Worked Example - Squaring a 2D Laplacian on an H100|Worked Example - Squaring a 2D Laplacian on an H100]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Pipeline - Analyze, Bin, Count, Allocate, Fill|The Pipeline - Analyze, Bin, Count, Allocate, Fill]]
    - [[#Sizing the Output - Exact, Upper Bound or Estimate|Sizing the Output - Exact, Upper Bound or Estimate]]
    - [[#Accumulators - Hash, Dense, ESC and Others|Accumulators - Hash, Dense, ESC and Others]]
    - [[#A Shared-Memory Hash Accumulator in CUDA|A Shared-Memory Hash Accumulator in CUDA]]
    - [[#Load Balancing by Binning Rows|Load Balancing by Binning Rows]]
    - [[#Heavy Rows - Global Tables and Multisplit|Heavy Rows - Global Tables and Multisplit]]
    - [[#Tiled and Block SpGEMM|Tiled and Block SpGEMM]]
    - [[#Tensor-Core SpGEMM|Tensor-Core SpGEMM]]
    - [[#Reusing the Symbolic Phase|Reusing the Symbolic Phase]]
    - [[#Libraries and Their APIs|Libraries and Their APIs]]
    - [[#Multi-GPU and Distributed SpGEMM|Multi-GPU and Distributed SpGEMM]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*SpGEMM multiplies two sparse matrices into a third sparse matrix whose size nobody knows in advance. Every GPU design is an answer to three questions: how to size the output, how to merge partial products for one output row (the accumulator), and how to balance rows whose work differs by orders of magnitude.*

- **What it is.** $C = AB$ with $A$, $B$ and $C$ all sparse. Almost every GPU code uses Gustavson's row-by-row form: row $i$ of $C$ is a sum of rows of $B$, picked and scaled by the nonzeros of row $i$ of $A$ ([Gustavson 1978](https://doi.org/10.1145/355791.355796); [Gao et al. survey](https://arxiv.org/pdf/2002.11273)).
- **Where it matters.** The Galerkin product $P^TAP$ in [[Algebraic Multigrid on GPUs|algebraic multigrid]] setup (about 59% of hypre setup time on an H100 in AmgT's tests; [AmgT](https://www.ssslab.cn/assets/papers/2024-lu-AmgT-final.pdf)), graph algorithms on semirings ([[Graph Analytics on GPUs]]), Markov clustering, graph contraction and GNN training ([near-HBM paper](https://arxiv.org/abs/2512.12036v1)), and ParILUT's candidate search ([[Incomplete Factorization Preconditioners on GPUs]]).
- **Why it is hard.** The output size is unknown; the intermediate products can outnumber the outputs many times over; row work is wildly uneven; and arithmetic intensity is tiny (well under 1 flop per byte; [[#Worked Example - Squaring a 2D Laplacian on an H100|worked example]]). Two state-of-the-art codes averaged only 3 to 4% of FP64 peak on an RTX 3090 Ti ([Ocean](https://arxiv.org/pdf/2604.19004)).
- **The standard GPU recipe.** A cheap analysis pass counts each row's products, rows are **binned** by that count, a **symbolic** pass counts each output row exactly, a prefix sum allocates $C$, and a **numeric** pass fills it. Each bin uses an **accumulator** sized for it: hash tables in [[Shared Memory and Bank Conflicts|shared memory]] for most rows, dense arrays for dense spans, expand-sort-compress (ESC) for tiny rows, global memory for heavy rows ([nsparse](https://www.sc16.supercomputing.org/sc-archive/tech_poster/poster_files/post180s2-file2.pdf), [spECK](https://www.tugraz.at/fileadmin/user_upload/Institute/ICG/Downloads/team_steinberger/Publications/spECK.pdf), [OpSparse](https://arxiv.org/pdf/2206.07244)).
- **Where it is now (Dec 2026).** Research codes beat cuSPARSE by large factors: Ocean (ICS 2026) replaces most of the symbolic pass with HyperLogLog estimates and reports 18.8x over cuSPARSE and 1.4x over spECK by geomean on an A100; Intel's gMAGNUS reports 1.81x over cuSPARSE on an H200 for irregular matrices. cuSPARSE added 64-bit indices to SpGEMM in CUDA 13.0 and deprecated its structure-reuse API (`SpGEMMreuse`) in 13.2 Update 1 ([release notes](https://docs.nvidia.com/cuda/archive/13.4.2/pdf/CUDA_Toolkit_Release_Notes.pdf)). Tensor-core SpGEMM (AmgT, ACC-AMG) helps only where blocks are dense.

## ***The Problem***
---
*Dense GEMM knows its output shape and has huge data reuse; SpGEMM has neither. The output's sparsity pattern has to be discovered, and most of the cost is moving and merging indices, not multiplying numbers.*

SpGEMM is the sparse kernel with the most moving parts. Compare it with its neighbours from [[Sparse Linear Algebra on GPUs]]:

| Kernel | Output | Output size known? | Main cost |
|---|---|---|---|
| SpMV, $y = Ax$ | Dense vector | Yes | Streaming $A$ from memory |
| SpMM, $Y = AX$ | Dense matrix | Yes | Streaming $A$, reusing it across columns of $X$ |
| SDDMM | Sparse, same pattern as a mask | Yes | Gathering rows of two dense matrices |
| **SpGEMM, $C = AB$** | **Sparse** | **No** | **Finding and merging duplicate column indices** |

The four difficulties, from the survey by Gao et al. ([arXiv:2002.11273](https://arxiv.org/pdf/2002.11273)) and later GPU papers:

1. **Size prediction.** $C$ must be allocated before it is written. Counting exactly costs roughly a second pass over the inputs; guessing risks running out of memory or wasting it.
2. **Result accumulation.** Each output row receives many partial products with repeated column indices that must be summed: that is a hash table, a sort or a dense scratch array, per row, on thousands of rows at once.
3. **Load balance.** One row of $A$ may produce 10 products and another 10 million. On power-law graphs a few "heavy" rows dominate.
4. **Memory.** The intermediate products can be many times the size of $C$; cuSPARSE's fastest algorithm asks for a buffer "several times larger" than it ends up using ([cuSPARSE docs](https://docs.nvidia.com/cuda/cusparse/generic-api/generic-api-functions.html)), and users have run out of device memory on it ([NVIDIA forum](https://forums.developer.nvidia.com/t/repetitive-calls-to-cusparsespgemm/144686)).

## ***Foundations***
---
*Four ways to write the product, the two numbers that predict cost (products and output nonzeros), and a worked example showing why SpGEMM runs at one or two percent of a GPU's arithmetic peak even in the best case.*

### Four Ways to Write C = AB

| Formulation | Formula | What it means | GPU fit |
|---|---|---|---|
| Inner product | $c_{ij} = \sum_k a_{ik} b_{kj}$ | Intersect row $i$ of $A$ with column $j$ of $B$ | Poor: you don't know which $(i,j)$ are nonzero, so you test far too many pairs |
| Outer product | $C = \sum_k a_{*k}\, b_{k*}$ | Sum of rank-1 sparse products | Good parallelism, but every partial product must be merged globally; used for heavy rows by gMAGNUS |
| **Row-by-row (Gustavson)** | $c_{i*} = \sum_{k:\,a_{ik}\neq 0} a_{ik}\, b_{k*}$ | Row $i$ of $C$ is a weighted sum of rows of $B$ | **The default**: rows are independent, CSR in and CSR out |
| Column-by-column | $c_{*j} = \sum_{k:\,b_{kj}\neq 0} a_{*k}\, b_{kj}$ | The same, for CSC | Same as row-by-row, transposed |

Source: the survey's taxonomy ([Gao et al.](https://arxiv.org/pdf/2002.11273)), which notes most research uses the row-by-row form.

### Products, Output Size and the Compression Ratio

Two counts predict almost everything:

$$
\text{prod}(i) = \sum_{k:\, a_{ik}\neq 0} \text{nnz}(b_{k*}), \qquad \text{flops}(C) = 2\sum_i \text{prod}(i), \qquad \text{CR} = \frac{\sum_i \text{prod}(i)}{\text{nnz}(C)}
$$

In plain words: the **products** of row $i$ are the number of multiply-adds it needs, which is cheap to count (sum the lengths of the $B$ rows it touches). The **compression ratio** (CR) says how many products collapse into each output nonzero. CR = 1 means no column repeats; CR = 10 means an expand-everything method needs ten times the memory of the result ([Du et al.](https://arxiv.org/pdf/2207.13848)).

- $\text{prod}(i)$ is an exact **upper bound** on $\text{nnz}(c_{i*})$, and costs $O(\text{nnz}(A))$ to compute.
- $\text{nnz}(c_{i*})$ itself is only known after merging, which is the symbolic pass.

### Worked Example - Squaring a 2D Laplacian on an H100

Take the 5-point Laplacian on a $1000 \times 1000$ grid: $10^6$ rows, 5 nonzeros per row, FP64 values and 32-bit indices (12 bytes per stored nonzero). Compute $C = A^2$.

| Quantity | Value | Why |
|---|---|---|
| Products per row | $5 \times 5 = 25$ | Each of row $i$'s 5 neighbours brings a 5-nonzero row of $A$ |
| Output nonzeros per row | 13 | $A^2$ couples points up to 2 grid steps apart (the 13-point stencil) |
| CR | $25/13 \approx 1.9$ | Low: a typical PDE matrix |
| Flops | $2 \times 25 \times 10^6 = 50$ Mflop | |
| Minimum traffic | $\approx 64 + 64 + 160 = 288$ MB | Read $A$ and $B$ once (5M nonzeros × 12 B + row pointers, each), write $C$ (13M × 12 B + row pointers) |
| Arithmetic intensity | $50 / 288 \approx 0.17$ flop/byte | |

On an H100 SXM (3.35 TB/s HBM3, 34 TFLOPS FP64 on CUDA cores; [NVIDIA](https://www.nvidia.com/en-us/data-center/h100/)), the [[Roofline Model and Arithmetic Intensity|roofline]] floor is

$$
t_{\min} = \frac{288\ \text{MB}}{3.35\ \text{TB/s}} \approx 86\ \mu\text{s} \quad\Rightarrow\quad \frac{50\ \text{Mflop}}{86\ \mu\text{s}} \approx 0.58\ \text{TFLOP/s} \approx 1.7\%\ \text{of FP64 peak.}$$

In plain words: even a perfect kernel that touches each byte once is limited to under 2% of the chip's FP64 arithmetic. Real kernels do worse: a symbolic pass rereads the index arrays, rows of $B$ are gathered randomly (each is reread by about 5 rows of $A$, and only [[GPU Memory Hierarchy|L2]] hits save that), and accumulators cost shared-memory atomics. An ESC method that writes all 25M products as (column, value) pairs before merging would add about 300 MB of temporary storage, more than the output itself.

## ***How We Got Here***
---
*The algorithm is from 1978; the GPU story is a sequence of answers to the "unknown output" problem: sort everything (ESC), then hash in shared memory, then analyze cheaply and pick per row, then tile, then estimate.*

```mermaid
timeline
    title GPU SpGEMM milestones
    1978 : Gustavson's row-by-row algorithm
    2011 : ESC (expand, sort, compress) in CUSP for AMG setup
    2015 : Optimized ESC, Dalton, Olson, Bell (ACM TOMS) : bhSPARSE hybrid allocation and binning
    2017 : nsparse shared-memory hash tables : KKMEM two-level hashmaps and symbolic reuse
    2019 : AC-SpGEMM adaptive chunked ESC, bit-stable
    2020 : spECK lightweight analysis : tSparse on Tensor Cores
    2022 : TileSpGEMM 16x16 tiles : OpSparse tuned hash pipeline
    2024 : AmgT tensor-core SpGEMM in hypre
    2025 : HSMU-SpGEMM (HPCA)
    2026 : Ocean HyperLogLog estimation : gMAGNUS multisplit for heavy rows : Trident distributed SpGEMM
```

- **1978, Gustavson.** Row-by-row multiplication with a dense scratch array per row, in time proportional to the products plus the matrix dimensions ([ACM TOMS 4(3)](https://doi.org/10.1145/355791.355796)).
- **2011 to 2015, ESC.** Bell, Dalton and Olson built GPU AMG from data-parallel primitives in CUSP: expand all products, radix-sort by (row, column), compress duplicates. It is simple and balanced but memory-hungry; sorting dominated. Dalton, Olson and Bell's 2015 rewrite sorts each row locally in registers or shared memory (rows up to 32 entries per thread, 736 per warp, 3840 per thread block, larger ones on the global path) and averaged 3.1x over reference CUSP and 6.5x over cuSPARSE for the AMG product $AP$ ([paper](https://ideals.illinois.edu/items/42610/bitstreams/128203/data.pdf); [ACM TOMS 41(4)](https://api.crossref.org/works/10.1145%2F2699470)).
- **2015, bhSPARSE.** Liu and Vinter combined an upper-bound allocation with progressive reallocation and split rows into 38 bins in five groups, each with its own accumulator ([arXiv:1504.05022](https://arxiv.org/pdf/1504.05022); summarized in the [survey](https://arxiv.org/pdf/2002.11273)).
- **2016 to 2017, hash tables.** Nagasaka, Nukada and Matsuoka (nsparse) binned rows into 7 groups by product count and gave each group a shared-memory hash table with linear probing and `atomicCAS`, then compacted and sorted each row: up to 4.0x (single) and 3.3x (double) over the libraries of the day, with less memory ([SC16 poster](https://www.sc16.supercomputing.org/sc-archive/tech_poster/poster_files/post180s2-file2.pdf)). Deveci, Trott and Rajamanickam's KKMEM in Kokkos Kernels used a two-level hashmap (small table in shared memory, overflow table in global memory from a memory pool) and kept the symbolic result so the numeric phase alone can rerun when values change ([arXiv:1801.03065](https://arxiv.org/pdf/1801.03065)).
- **2019 to 2020, adapt per row.** AC-SpGEMM made ESC adaptive and bit-stable ([survey](https://arxiv.org/pdf/2002.11273)). spECK (PPoPP 2020) added an $O(\text{nnz}(A))$ analysis that, for each row, counts products and the min/max output column; it then chooses a dense accumulator when the column span is dense enough and a hash table otherwise, and decides whether binning is worth it. It was fastest on 79% of 2,263 SuiteSparse matrices, averaging 108% of the per-matrix best time against 1360% for cuSPARSE ([spECK](https://www.tugraz.at/fileadmin/user_upload/Institute/ICG/Downloads/team_steinberger/Publications/spECK.pdf)).
- **2020 to 2022, tiles.** tSparse ran $8\times8$ bitmap tiles through FP16 [[Tensor Cores]] ([arXiv:2009.14600](https://arxiv.org/pdf/2009.14600)); TileSpGEMM (PPoPP 2022) made $16\times16$ sparse tiles the unit of work in FP64 on CUDA cores ([paper](https://www.ssslab.cn/assets/papers/2022-niu-tilespgemm.pdf)). OpSparse removed seven inefficiencies in nsparse and spECK, from global-memory atomics in binning to unoverlapped allocation ([arXiv:2206.07244](https://arxiv.org/pdf/2206.07244)).
- **2024 onward, AMG and estimation.** AmgT put block SpGEMM on FP64 Tensor Cores inside hypre ([AmgT](https://www.ssslab.cn/assets/papers/2024-lu-AmgT-final.pdf)); Ocean (2026) attacks the symbolic pass itself with probabilistic counting ([arXiv:2604.19004](https://arxiv.org/pdf/2604.19004)).

## ***How It Works***
---
*A modern GPU SpGEMM is a pipeline of small kernels: analyze, bin, count, scan, allocate, fill. Each piece has a few well-understood variants, and the libraries differ mainly in which variant each row gets.*

### The Pipeline - Analyze, Bin, Count, Allocate, Fill

```mermaid
flowchart LR
    subgraph Analysis
        A1["Count products per row<br/>prod(i) = sum of nnz(B rows)"] --> A2["Bin rows by prod(i)<br/>(shared-memory atomics)"]
    end
    subgraph Symbolic
        S1["Count nnz of each C row<br/>(hash or dense, per bin)"] --> S2["Prefix sum -> C row pointers<br/>allocate C cols and vals"]
    end
    subgraph Numeric
        N1["Re-bin by nnz(C row)"] --> N2["Accumulate values<br/>(hash / dense / ESC)"] --> N3["Compact and sort<br/>each row's columns"]
    end
    Analysis --> Symbolic --> Numeric
```

OpSparse's description of the hash pipeline is typical ([arXiv:2206.07244](https://arxiv.org/pdf/2206.07244)):

1. **Setup.** Allocate $C$'s row-pointer array and the binning metadata in one call; compute $\text{prod}(i)$ per row.
2. **Symbolic.** Bin rows by $\text{prod}(i)$, count each output row with a shared-memory hash table, and redo rows that overflow with a global-memory table.
3. **Allocate.** An exclusive [[Parallel Reduction and Scan|prefix sum]] of the row counts gives $C$'s row pointers; allocate column and value arrays. OpSparse overlaps this allocation with kernel execution on separate [[Streams, Events and Async Execution|streams]].
4. **Numeric.** Re-bin by the now-exact output size, accumulate values, compact the hash table, and sort each row by column.

Two-pass designs spend most of their time in the two passes: Ocean measured the symbolic pass at about 28% of spECK's runtime, even though it produces just one number per output row ([Ocean](https://arxiv.org/pdf/2604.19004)).

### Sizing the Output - Exact, Upper Bound or Estimate

| Method | How | Cost | Risk | Used by |
|---|---|---|---|---|
| **Exact (symbolic pass)** | Run the accumulator once on indices only | Roughly another pass over $A$ and $B$ | None | cuSPARSE, Kokkos Kernels, nsparse, spECK, OpSparse |
| **Upper bound** | Allocate $\text{prod}(i)$ slots per row | $O(\text{nnz}(A))$ | Over-allocates by CR (2x to 10x or more) | CUSP's ESC, cuSPARSE ALG1's first call |
| **Progressive** | Guess, grow about 1.5x on overflow | Cheap if the guess holds | Reallocation and recompute on a GPU are costly | bhSPARSE (hybrid with upper bound) |
| **Probabilistic estimate** | Sample rows, or sketch column sets | A few percent of a pass | Underestimates need a fallback | hypre (Cohen-style estimate), Ocean (HyperLogLog) |

Sources: [survey](https://arxiv.org/pdf/2002.11273), [cuSPARSE docs](https://docs.nvidia.com/cuda/cusparse/generic-api/generic-api-functions.html), [[Algebraic Multigrid on GPUs#The Galerkin Product - SpGEMM Dominates Setup|AMG note]] (hypre), [Ocean](https://arxiv.org/pdf/2604.19004).

Two estimators are worth knowing:

- **Sampled compression ratio** (Du et al., 2022). Compute exactly on a random sample of $\min(0.003\,M,\ 300)$ rows, take $\widehat{\text{CR}} = \text{prod}_{\text{sample}} / \text{nnz}_{\text{sample}}$, then predict $\text{nnz}(c_{i*}) \approx \text{prod}(i)/\widehat{\text{CR}}$. Errors in the two sampled counts are correlated and partly cancel: 1.56% mean absolute error on 625 test cases, about 0.7% overhead (on CPUs) ([arXiv:2207.13848](https://arxiv.org/pdf/2207.13848)).
- **HyperLogLog sketches** (Ocean, 2026). Build a small sketch of the column set of each row of $B$; the sketch of an output row is the merge (register-wise max) of its $B$ rows' sketches, which estimates the number of *distinct* columns without enumerating them. Ocean first samples about 3% of rows to measure expansion and compression and then picks one of three workflows: upper bound when rows average under 64 products, HyperLogLog when they average at least 64 and both ratios are at least 8, and an exact symbolic pass otherwise; a fallback kernel fixes rows the sketch underestimated ([arXiv:2604.19004](https://arxiv.org/pdf/2604.19004)).

### Accumulators - Hash, Dense, ESC and Others

An accumulator merges one output row's partial products by column index.

| Accumulator | Data structure | Best for | Weakness |
|---|---|---|---|
| **Hash** | Open-addressing table keyed by column, in [[Shared Memory and Bank Conflicts\|shared memory]], spill to global | Most rows; the default in cuSPARSE, Kokkos Kernels, nsparse, OpSparse | Collisions, bank conflicts, unsorted output needs a sort |
| **Dense** | Array covering the row's column span (plus an occupancy bitmap) | Rows whose output columns are packed in a narrow span | Span can exceed shared memory; scanning it costs time when it is sparse |
| **ESC** | Write all products, sort by column, add equal keys | Very short rows; bit-stable results | Memory proportional to products, sort cost |
| **Merge / heap** | Merge the sorted $B$ rows directly (heap of size $k$, or register-level merges) | Few, long, sorted inputs; CPUs | Hard to parallelize inside a row on a GPU |
| **Binary search (HSMU)** | Search into a precomputed sorted column list | Packing more of shared memory than a hash table can | More complex than hashing (per Ocean's comparison) |

Sources: [survey](https://arxiv.org/pdf/2002.11273), [spECK](https://www.tugraz.at/fileadmin/user_upload/Institute/ICG/Downloads/team_steinberger/Publications/spECK.pdf), [HSMU-SpGEMM (HPCA 2025)](https://hnuhpc.github.io/DeepThinking/publication/ieee-international-symposium-on-high-performance-computer-architecture2025), [Ocean](https://arxiv.org/pdf/2604.19004). The hashing and sorting machinery itself is in [[Sorting and Hashing on GPUs]].

The modern answer is "all of them, per row." spECK uses a dense accumulator in the numeric step for medium rows whose span is more than 18% populated, a hash table otherwise, and direct copying for rows that touch a single row of $B$ ([spECK](https://www.tugraz.at/fileadmin/user_upload/Institute/ICG/Downloads/team_steinberger/Publications/spECK.pdf)). Ocean combines a hash table with keys in shared memory and values in global memory for long rows, a dense accumulator with a bitmap queried only when compression is high, and ESC for very short rows ([Ocean](https://arxiv.org/pdf/2604.19004)).

### A Shared-Memory Hash Accumulator in CUDA

A simplified numeric-phase kernel: one thread block computes one row of $C$, after a symbolic pass sized the row and chose a table at least twice as large as the row's output. (Real libraries pack several short rows per block, bin rows, and sort the result.)

```cuda
template <int TABLE>  // power of two, >= 2 * nnz of this output row
__global__ void spgemm_numeric_hash(const int* Arp, const int* Acol, const double* Aval,
                                    const int* Brp, const int* Bcol, const double* Bval,
                                    const int* Crp, int* Ccol, double* Cval) {
  __shared__ int    keys[TABLE];
  __shared__ double vals[TABLE];
  __shared__ int    count;
  for (int t = threadIdx.x; t < TABLE; t += blockDim.x) { keys[t] = -1; vals[t] = 0.0; }
  if (threadIdx.x == 0) count = 0;
  __syncthreads();

  const int i = blockIdx.x;                                   // output row i
  for (int ja = Arp[i]; ja < Arp[i + 1]; ++ja) {              // each a_ik in row i of A
    const int k = Acol[ja];
    const double a = Aval[ja];
    for (int jb = Brp[k] + threadIdx.x; jb < Brp[k + 1]; jb += blockDim.x) {
      const int col = Bcol[jb];
      int h = (col * 107) & (TABLE - 1);                      // hash = multiply, then mask
      while (true) {
        const int prev = atomicCAS(&keys[h], -1, col);        // claim empty slot, or find ours
        if (prev == -1 || prev == col) { atomicAdd(&vals[h], a * Bval[jb]); break; }
        h = (h + 1) & (TABLE - 1);                            // linear probing on collision
      }
    }
  }
  __syncthreads();
  for (int t = threadIdx.x; t < TABLE; t += blockDim.x)       // compact occupied slots into C
    if (keys[t] != -1) {
      const int p = Crp[i] + atomicAdd(&count, 1);
      Ccol[p] = keys[t];
      Cval[p] = vals[t];
    }
}
```

Line by line, in plain words:

- **Template `TABLE`.** The table size is fixed at compile time and is a power of two, so `& (TABLE - 1)` replaces a slow modulo. Libraries compile one kernel per bin size; OpSparse uses power-of-two tables in the symbolic step and a modulo in the numeric step to keep occupancy full ([OpSparse](https://arxiv.org/pdf/2206.07244)).
- **`keys`, `vals` in shared memory.** The table lives on-chip; `-1` marks an empty slot. For an FP64 table of 2,048 entries this is 24 KB, which limits how many blocks fit on an SM ([[Occupancy and Latency Hiding]]).
- **Outer loop over `ja`.** Walk the nonzeros $a_{ik}$ of row $i$ of $A$; each selects row $k$ of $B$.
- **Inner loop over `jb`.** The block's threads split row $k$ of $B$, so consecutive threads read consecutive `Bcol`/`Bval` entries ([[Memory Coalescing|coalesced]]).
- **`atomicCAS`.** Atomically claim an empty slot for `col`. If the slot already holds `col`, another thread put the same column there, and we just add. If it holds a different column, it is a collision and we probe the next slot ([[CUDA Memory Model and Atomics]]).
- **`atomicAdd(&vals[h], ...)`.** Sums the product into the slot. Because threads add in a run-dependent order, FP64 results can differ in the last bits between runs; cuSPARSE documents its SpGEMM algorithms as deterministic, while rocSPARSE says its SpGEMM is not ([[Deterministic and Batch-Invariant Kernels]], [[Reproducible Floating-Point Summation]]).
- **Compaction.** A shared counter hands out output positions. The columns come out in hash order, so a per-row sort follows when sorted CSR is required (cuSPARSE guarantees sorted output; [docs](https://docs.nvidia.com/cuda/cusparse/generic-api/generic-api-functions.html)).

The symbolic version is the same kernel without `vals`: it counts how many slots were newly claimed (`prev == -1`).

### Load Balancing by Binning Rows

Row work spans orders of magnitude, so a fixed "one warp per row" mapping either idles most threads or overflows shared memory. **Binning** groups rows by product count (symbolic) or output size (numeric) and launches one kernel configuration per bin, from many rows per warp up to a whole block, or a global-memory table, per row:

- nsparse: 7 groups, one warp per short row, one block per long row, groups run on separate streams ([poster](https://www.sc16.supercomputing.org/sc-archive/tech_poster/poster_files/post180s2-file2.pdf)).
- spECK: bins by scratchpad need with five or six kernel configurations, skips binning when the max/average ratio says it won't pay, and sizes thread groups inside a block from the average row length, worth up to 8x on its own ([spECK](https://www.tugraz.at/fileadmin/user_upload/Institute/ICG/Downloads/team_steinberger/Publications/spECK.pdf)).
- OpSparse: counts bins with shared-memory atomics, then writes row IDs into one array of length $M$ shared by the symbolic and numeric binning, avoiding the global atomics that made binning over 10% of runtime elsewhere ([OpSparse](https://arxiv.org/pdf/2206.07244)).

This is the sparse version of the general problem in [[Work Stealing and Dynamic Load Balancing]].

### Heavy Rows - Global Tables and Multisplit

A row with millions of products doesn't fit any on-chip accumulator. The classic fallback is a global-memory hash table for that row (nsparse, OpSparse) or a two-level table that spills from shared to global memory (KKMEM). Intel's **gMAGNUS** (2026) instead builds the heavy rows' products with an outer product and reorders each row's products into chunks by column range (a "hierarchical multisplit"), so that each chunk spans a narrow enough range for a dense accumulator in local memory; extra levels subdivide further when needed. On an H200 it reports geomean speedups of 1.81x over cuSPARSE, 3.29x over OpSparse and 7.62x over TileSpGEMM across 330 SuiteSparse and 384 R-MAT matrices, with the biggest gains on power-law graphs ([arXiv:2607.22866](https://arxiv.org/pdf/2607.22866)). Its intermediate matrix still ranged from 0.47 to 21.41 GB on the representative inputs.

### Tiled and Block SpGEMM

Instead of rows, treat the matrix as a grid of small sparse tiles and multiply tiles, as [[Tiled Matrix Multiplication (GEMM)|dense GEMM]] does.

**TileSpGEMM** (PPoPP 2022) uses $16\times16$ tiles, so local indices fit in 8 bits and each tile row's pattern is a 16-bit mask ([paper](https://www.ssslab.cn/assets/papers/2022-niu-tilespgemm.pdf)):

1. Compute the **tile-level** structure of $C$ with an ordinary SpGEMM on the tile pattern (under 5% of runtime).
2. **Symbolic:** for each output tile, intersect tile rows of $A$ with tile columns of $B$, OR the matching row masks to get the tile's pattern, and popcount for row pointers, all in shared memory.
3. **Numeric:** one warp per tile, with a sparse accumulator for tiles below 192 of 256 nonzeros and a 256-entry dense accumulator above.

On an RTX 3090 it averaged 1.77x over cuSPARSE and 1.16x over spECK across 142 matrices, peaking at 203 GFLOP/s, but it is slow on very sparse matrices (cop20k_A spreads 18.7M nonzeros over about 15.9M tiles) and needs the tiled format up front.

**Block SpGEMM** for systems of PDEs is the same idea with physics-given blocks: elasticity AMG multiplies $3\times3$ by $3\times6$ blocks, a shape vendor libraries don't support, so PETSc wrote its own kernel ([[Algebraic Multigrid on GPUs#The Galerkin Product - SpGEMM Dominates Setup|AMG note]]).

### Tensor-Core SpGEMM

[[Tensor Cores]] only do dense tiles, so tensor-core SpGEMM stores small dense blocks and sends only dense-enough block products to them:

| Method | Tiles | Precision | GPUs | Result |
|---|---|---|---|---|
| tSparse (2020) | $8\times8$ bitmap tiles; two tiles placed diagonally in one $16\times16$ MMA | FP16 in, FP32 accumulate | Titan RTX, RTX 2070 | 3.12x over cuSPARSE, but 0.81x vs spECK on Titan RTX; only pays when nnz(A) > 300,000 and rows average > 42 nonzeros ([arXiv:2009.14600](https://arxiv.org/pdf/2009.14600)) |
| AmgT (SC24) | $4\times4$ tiles with a 16-bit bitmap (mBSR); a tile pair goes to Tensor Cores when the $A$ tile has at least 10 nonzeros | FP64 `mma` m8n8k4 (half the result used), mixed precision on coarse levels | A100, H100 (MI210 on vector cores only) | SpGEMM 3.09x (A100) and 2.40x (H100) over cuSPARSE by geomean; setup 1.57x and 1.53x over hypre ([AmgT](https://www.ssslab.cn/assets/papers/2024-lu-AmgT-final.pdf)) |
| ACC-AMG (2026) | Performance model per block pair chooses Tensor Cores or CUDA cores; block-wise load balancing; mixed precision; integrated in hypre | Mixed | Not stated on the artifact page | Zenodo artifact, Apr 2026, archive named for SC26; no numbers public there ([Zenodo](https://zenodo.org/records/19649488)) |

AmgT's own mixed-precision SpGEMM was only 1.06x faster than its FP64 SpGEMM by geomean: SpGEMM is limited by memory and index work, so cheaper arithmetic barely matters ([AmgT](https://www.ssslab.cn/assets/papers/2024-lu-AmgT-final.pdf)).

### Reusing the Symbolic Phase

In time stepping and Newton solves, $A$ changes values but not pattern, so $C$'s pattern is fixed and only the numeric pass needs to rerun:

- **Kokkos Kernels** keeps the symbolic handle; its "reuse" case runs only the numeric phase ([arXiv:1801.03065](https://arxiv.org/pdf/1801.03065)).
- **rocSPARSE** has explicit `symbolic` and `numeric` stages (CSR only) that compute the pattern once and the values many times ([rocSPARSE](https://rocm.docs.amd.com/projects/hipfort/en/develop/doxygen/html/interfacehipfort__rocsparse_1_1rocsparse__spgemm.html)).
- **cuSPARSE** offered this through `cusparseSpGEMMreuse` (work estimation, nnz, copy, then repeated compute), which keeps all intermediate products in memory and fails above $2^{31}-1$ of them; it was deprecated in CUDA 13.2 Update 1 ([docs](https://docs.nvidia.com/cuda/cusparse/generic-api/generic-api-functions.html), [release notes](https://docs.nvidia.com/cuda/archive/13.4.2/pdf/CUDA_Toolkit_Release_Notes.pdf)).
- **PETSc** gates the AMG triple product's recompute on object state, cutting a block PtAP on 8 GPUs from 31.8 ms to 10.2 ms ([[Algebraic Multigrid on GPUs#The Galerkin Product - SpGEMM Dominates Setup|AMG note]]).

### Libraries and Their APIs

| Library | API shape | Accumulator / algorithms | Notes |
|---|---|---|---|
| **cuSPARSE** `cusparseSpGEMM` | `workEstimation` → (`estimateMemory`) → `compute` → `copy` | ALG1 (default, fastest, two `compute` calls, first returns an upper-bound buffer "several times larger" than needed); ALG2 (less memory, slower); ALG3 (computes products in chunks of `chunk_fraction` × products, least memory); all deterministic | CSR only, non-transpose only; FP32/FP64/complex (16-bit types deprecated); inputs may be unsorted, output is sorted; CUDA Graph capture supported ([docs](https://docs.nvidia.com/cuda/cusparse/generic-api/generic-api-functions.html)) |
| **rocSPARSE** `rocsparse_spgemm` | Stages `buffer_size` → `nnz` → `compute`, or `symbolic` → `numeric` | Computes $C = \alpha\,AB + \beta D$ | CSR and BSR (symbolic/numeric CSR only); 32- or 64-bit indices; not deterministic; no hipGraph capture ([docs](https://rocm.docs.amd.com/projects/hipfort/en/develop/doxygen/html/interfacehipfort__rocsparse_1_1rocsparse__spgemm.html); [[ROCm and HIP]]) |
| **Kokkos Kernels** | Symbolic and numeric handles | KKMEM two-level hash plus memory pool, other variants chosen per architecture | Portable (CUDA, HIP, SYCL, OpenMP); symbolic reuse ([arXiv:1801.03065](https://arxiv.org/pdf/1801.03065)) |
| **hypre** | Internal, inside BoomerAMG setup | Hash accumulators, unsorted rows, upper-bound or estimated sizes, row binning | The workload most GPU SpGEMM papers target ([[Algebraic Multigrid on GPUs]]) |
| Research codes | Stand-alone | nsparse, spECK, OpSparse, TileSpGEMM, HSMU-SpGEMM, Ocean, gMAGNUS | Usually beat the vendor library; rarely packaged for production |

A cuSPARSE ALG3 call in outline: create the descriptor; `cusparseSpGEMM_workEstimation` twice (query size, then run); `cusparseSpGEMM_getNumProducts` to read the product count; `cusparseSpGEMM_estimateMemory` with a `chunk_fraction` in $(0, 1]$ (smaller means less memory); `cusparseSpGEMM_compute` twice; read $C$'s size, allocate it, and `cusparseSpGEMM_copy` into it ([docs](https://docs.nvidia.com/cuda/cusparse/generic-api/generic-api-functions.html)).

### Multi-GPU and Distributed SpGEMM

When $A$, $B$ or $C$ don't fit on one GPU, SpGEMM becomes a communication problem:

- **2D and 3D distributions** (CombBLAS style) split the matrices over a process grid and broadcast blocks. McFarland, Bellavita and Guidi ported CombBLAS SpGEMM to GPUs on arbitrary semirings with a hybrid scheme that switches between host-to-host and device-to-device transfers by message size: over 2x over CPU-only CombBLAS and up to 3x over PETSc on large inputs ([arXiv:2504.06408](https://arxiv.org/abs/2504.06408v2)).
- **Trident** (2026) partitions to match the network hierarchy, keeping most traffic on fast intra-node links ([[Multi-GPU Communication - NVLink and NCCL|NVLink]]) and less on the inter-node network: 1.54x geomean (up to 2.38x) over a 2D SpGEMM and up to 2x less inter-node traffic on Perlmutter ([arXiv:2603.21444](https://arxiv.org/abs/2603.21444)).
- **Near-memory processing.** Li et al. pair a hash-based multi-phase GPU SpGEMM with logic near the HBM that speeds up its indirect accesses, reporting 76.5% less time than cuSPARSE for graph contraction and 1.95x for GNN training ([arXiv:2512.12036](https://arxiv.org/abs/2512.12036v1)). It is a hardware proposal, not something today's GPUs can run.

## ***Where It Is Now***
---
*As of December 2026, the research frontier has moved from "which accumulator" to "skip the counting" (estimation) and "split the heavy rows" (multisplit), while vendor libraries trail the best research codes by large factors on hard matrices.*

**Research, 2025 to 2026:**

| Work | Date | Idea | Reported result |
|---|---|---|---|
| HSMU-SpGEMM | HPCA, Mar 2025 | Accumulator that fills more of shared memory than a hash table; faster symbolic stage | Beat nsparse, spECK, OpSparse, cuSPARSE on Turing, Ampere, Ada (no figures on the abstract page; [HPCA 2025](https://hnuhpc.github.io/DeepThinking/publication/ieee-international-symposium-on-high-performance-computer-architecture2025)) |
| Ocean (Li, Guidi) | arXiv Apr 2026, ICS 2026 | HyperLogLog output estimation; hybrid hash/dense/ESC accumulators | A100, 337 square matrices: 18.8x over cuSPARSE, 1.4x over spECK, 2.6x over OpSparse, 3.5x over TileSpGEMM, 2.0x over HSMU; best on 86%. H100: 1.6x over spECK ([arXiv:2604.19004](https://arxiv.org/pdf/2604.19004)) |
| gMAGNUS (Intel) | arXiv Jul 2026 | Outer product plus hierarchical multisplit for heavy rows | H200: 1.81x over cuSPARSE, 3.29x over OpSparse; also Ponte Vecchio ([arXiv:2607.22866](https://arxiv.org/pdf/2607.22866)) |
| Trident | Mar 2026 | Hierarchy-aware distributed partitioning | 1.54x geomean over 2D SpGEMM on Perlmutter ([arXiv:2603.21444](https://arxiv.org/abs/2603.21444)) |
| ACC-AMG | Apr 2026 artifact | Per-block choice of Tensor Cores vs CUDA cores in hypre's AMG SpGEMM | No public numbers yet ([Zenodo](https://zenodo.org/records/19649488)) |

Read these speedups with care: each paper picks its own matrix set, GPU and baselines, and excludes runs where a baseline failed (gMAGNUS says so explicitly). The consistent signal across Ocean, gMAGNUS and earlier work is that cuSPARSE is several times slower than the best research code on irregular matrices, and that no single research code wins everywhere ([[Benchmarking GPU Kernels Correctly]]).

**Vendor libraries (CUDA 13.x, AMD ROCm):**

- cuSPARSE 13.0 added **64-bit index** support for SpGEMM ([13.0 release notes](https://docs.nvidia.com/cuda/archive/13.0.0/cuda-toolkit-release-notes/index.html)); 13.2 Update 1 **deprecated `SpGEMMreuse`**; 13.3 added a generic **SpGEAM** (sparse plus sparse), made about 40% faster in 13.3 Update 1 ([13.4.2 notes](https://docs.nvidia.com/cuda/archive/13.4.2/pdf/CUDA_Toolkit_Release_Notes.pdf)). The vault's [[Sparse Linear Algebra on GPUs#Where It Is Now|Sparse Linear Algebra note]] records no SpGEMM changes in CUDA 13.4 or 13.5.
- rocSPARSE keeps separate symbolic and numeric stages and BSR SpGEMM, but is not deterministic ([docs](https://rocm.docs.amd.com/projects/hipfort/en/develop/doxygen/html/interfacehipfort__rocsparse_1_1rocsparse__spgemm.html)).
- In AMG, SpGEMM remains the setup bottleneck, and hypre plus PETSc carry their own kernels (hash SpGEMM in hypre, block PtAP in PETSc) rather than relying on vendor SpGEMM ([[Algebraic Multigrid on GPUs]]).

## ***Trade-offs & Open Problems***
---
*Every design trades memory against passes, and generality against matching a matrix's structure. The open questions are whether estimation can safely replace counting, how vendor APIs will support pattern reuse, and whether Tensor Cores will ever matter for general sparsity.*

| Choice | Gains | Costs |
|---|---|---|
| Exact two-pass (symbolic + numeric) | Exact memory, precise load balance for the numeric pass | A second pass that can be over a quarter of runtime |
| Upper bound / ESC | One pass, simple, balanced | Memory grows with CR; sorts are expensive |
| Estimation (sampling, HyperLogLog) | Most of the counting cost removed | Underestimates need a fallback kernel; accuracy depends on the matrix |
| Hash accumulator | Works for any row shape | Collisions, bank conflicts, unsorted output, nondeterministic atomics |
| Dense accumulator | No hashing; fastest when the span is dense | Wastes time and space on sparse spans |
| Tiles / blocks | Data reuse, bit-level symbolic, Tensor Cores | Poor on very sparse or unstructured matrices; format conversion |
| Tensor Cores | Useful for dense blocks in AMG coarse levels | Small gains overall; memory, not math, is the limit |
| Pattern reuse | Numeric-only reruns in solvers | Holding symbolic state in memory; cuSPARSE's API for it is deprecated |

- **Memory, not math, is the limit.** The worked example's ceiling is under 2% of FP64 peak, and measured codes sit near it. New GPU generations add far more flops than bandwidth, so SpGEMM's fraction of peak keeps falling.
- **The unknown output.** Ocean's results suggest estimation can replace most counting, but it needs a correct fallback, and how well HyperLogLog works on adversarial or highly skewed matrices is still being measured.
- **Pattern reuse in cuSPARSE.** With `SpGEMMreuse` deprecated in 13.2 Update 1, I found no NVIDIA statement of what replaces it; solver libraries that need numeric-only reruns may keep their own kernels.
- **Docs vs release notes.** The current cuSPARSE SpGEMM page still says only 32-bit indices are supported, while the CUDA 13.0 notes announce 64-bit index support; test before relying on 64-bit SpGEMM.
- **Determinism.** Hash accumulators with atomic adds give run-to-run differences; cuSPARSE documents its SpGEMM as deterministic, rocSPARSE does not, and ESC-style AC-SpGEMM was built to be bit-stable ([[Deterministic and Batch-Invariant Kernels]]).
- **Rectangular and block shapes.** Systems of PDEs need block shapes vendor libraries lack (see the [[Algebraic Multigrid on GPUs|AMG note]]); tile-based methods assume square tiles.
- **Benchmark comparability.** Papers use different subsets of SuiteSparse, different GPUs and different failure handling. A shared, reported benchmark protocol would make the 1.4x vs 18.8x style comparisons meaningful.
- **Semirings and masks.** Graph uses (GraphBLAS, Markov clustering) need SpGEMM on other semirings and with output masks, which cuSPARSE does not offer; distributed GPU work (CombBLAS, Trident) is where this lives today ([[Graph Analytics on GPUs]]).

## ***Resources***
---
*Start with the survey for the map, spECK and OpSparse for how a production-quality hash pipeline is built, and Ocean for the 2026 state of the art.*

**Foundations and surveys**
- [Two Fast Algorithms for Sparse Matrices: Multiplication and Permuted Transposition](https://doi.org/10.1145/355791.355796), Gustavson, ACM TOMS 1978.
- [A Systematic Survey of General Sparse Matrix-Matrix Multiplication](https://arxiv.org/pdf/2002.11273), Gao, Tan, Ji, Zhao: formulations, size prediction, accumulators.

**GPU algorithms**
- [Optimizing Sparse Matrix-Matrix Multiplication for the GPU](https://ideals.illinois.edu/items/42610/bitstreams/128203/data.pdf), Dalton, Olson, Bell, ACM TOMS 2015: optimized ESC.
- [A Framework for General Sparse Matrix-Matrix Multiplication on GPUs and Heterogeneous Processors](https://arxiv.org/pdf/1504.05022), Liu and Vinter (bhSPARSE).
- [Nagasaka, Nukada, Matsuoka, SC16 poster](https://www.sc16.supercomputing.org/sc-archive/tech_poster/poster_files/post180s2-file2.pdf): shared-memory hash SpGEMM (nsparse).
- [Multi-threaded Sparse Matrix-Matrix Multiplication for Many-Core and GPU Architectures](https://arxiv.org/pdf/1801.03065), Deveci, Trott, Rajamanickam (KKMEM).
- [spECK](https://www.tugraz.at/fileadmin/user_upload/Institute/ICG/Downloads/team_steinberger/Publications/spECK.pdf), Parger, Winter, Mlakar, Steinberger, PPoPP 2020.
- [OpSparse](https://arxiv.org/pdf/2206.07244), Du et al., 2022.
- [TileSpGEMM](https://www.ssslab.cn/assets/papers/2022-niu-tilespgemm.pdf), Niu et al., PPoPP 2022.
- [Predicting the Output Structure of Sparse Matrix Multiplication with Sampled Compression Ratio](https://arxiv.org/pdf/2207.13848), Du et al., 2022.
- [HSMU-SpGEMM](https://hnuhpc.github.io/DeepThinking/publication/ieee-international-symposium-on-high-performance-computer-architecture2025), Wu et al., HPCA 2025.
- [Ocean: Fast Estimation-Based SpGEMM on GPU](https://arxiv.org/pdf/2604.19004), Li and Guidi, 2026.
- [gMAGNUS: Fast SpGEMM on GPUs for Irregular Matrices via Hierarchical Multisplit](https://arxiv.org/pdf/2607.22866), Wolfson-Pou, Helal, Petrini (Intel), 2026.

**Tensor Cores and AMG**
- [Accelerating Sparse Matrix-Matrix Multiplication with GPU Tensor Cores](https://arxiv.org/pdf/2009.14600), Zachariadis et al. (tSparse), 2020.
- [AmgT: Algebraic Multigrid Solver on Tensor Cores](https://www.ssslab.cn/assets/papers/2024-lu-AmgT-final.pdf), Lu et al., SC24.
- [ACC-AMG artifact](https://zenodo.org/records/19649488), Bai, Apr 2026.

**Distributed and hardware**
- [Communication-Avoiding SpGEMM via Trident Partitioning](https://arxiv.org/abs/2603.21444), Bellavita et al., 2026.
- [Parallel GPU-Enabled Algorithms for SpGEMM on Arbitrary Semirings](https://arxiv.org/abs/2504.06408v2), McFarland, Bellavita, Guidi, 2025.
- [Accelerating SpGEMM on GPUs with Processing Near HBMs](https://arxiv.org/abs/2512.12036v1), Li et al., 2025.

**Library documentation**
- [cuSPARSE Generic API functions](https://docs.nvidia.com/cuda/cusparse/generic-api/generic-api-functions.html) (`cusparseSpGEMM`, `cusparseSpGEMMreuse`).
- [CUDA 13.0 release notes](https://docs.nvidia.com/cuda/archive/13.0.0/cuda-toolkit-release-notes/index.html) and [CUDA 13.4.2 release notes PDF](https://docs.nvidia.com/cuda/archive/13.4.2/pdf/CUDA_Toolkit_Release_Notes.pdf).
- [rocsparse_spgemm reference](https://rocm.docs.amd.com/projects/hipfort/en/develop/doxygen/html/interfacehipfort__rocsparse_1_1rocsparse__spgemm.html).
- [NVIDIA H100 specifications](https://www.nvidia.com/en-us/data-center/h100/).

## ***Related Notes***
---
*SpGEMM sits under multigrid setup and graph algorithms, and is built from hashing, scans, atomics and load balancing.*

- [[Sparse Linear Algebra on GPUs]] — Formats, cuSPARSE, and SpMV/SpMM, the neighbouring kernels.
- [[Algebraic Multigrid on GPUs]] — The biggest consumer: the Galerkin product $P^TAP$ in setup.
- [[Incomplete Factorization Preconditioners on GPUs]] — ParILUT's SpGEMM-shaped candidate search.
- [[Krylov Solvers on GPUs]] — Where AMG setup cost is paid back.
- [[Graph Analytics on GPUs]] — Semiring products, GraphBLAS `mxm`, triangle counting.
- [[Graph Neural Network Data Loading on GPUs]] — Sparse adjacency products in GNN pipelines.
- [[Parallel Graph Coloring, MIS and Matching on GPUs]] — The coarsening steps that build $P$ before the Galerkin product.
- [[Sparse Triangular Solve Kernels]] — The other irregular sparse kernel with an analysis phase.
- [[Sorting and Hashing on GPUs]] — Hash tables and segmented sorts behind the accumulators.
- [[Shared Memory and Bank Conflicts]] — Where the hash tables live and why probing patterns matter.
- [[CUDA Memory Model and Atomics]] — `atomicCAS` slot claiming and atomic accumulation.
- [[Parallel Reduction and Scan]] — Prefix sums that turn row counts into row pointers.
- [[Work Stealing and Dynamic Load Balancing]] — Binning as a load-balancing scheme.
- [[Tensor Cores]] — Dense tiles inside AmgT and tSparse.
- [[Tiled Matrix Multiplication (GEMM)]] — The dense tiling that TileSpGEMM borrows.
- [[Roofline Model and Arithmetic Intensity]] — Why SpGEMM runs at a few percent of peak.
- [[Deterministic and Batch-Invariant Kernels]] — Atomic accumulation vs bit-stable results.
- [[Multi-GPU Communication - NVLink and NCCL]] — Links that hierarchy-aware distributed SpGEMM exploits.
- [[ROCm and HIP]] — rocSPARSE on AMD GPUs.
- [[GNN Message-Passing Kernels]] — SpMM and SDDMM as GNN aggregation and edge-score kernels.
