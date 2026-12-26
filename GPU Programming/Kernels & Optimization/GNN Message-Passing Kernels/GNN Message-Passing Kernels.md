---
tags:
  - gpu-programming
  - kernels
  - cuda
  - gnn
  - graph-neural-networks
  - spmm
  - sddmm
  - sparse
  - kernel-fusion
  - heterogeneous-graphs
status: complete
sources:
  - https://arxiv.org/abs/1909.01315
  - https://ar5iv.labs.arxiv.org/html/1909.01315
  - https://arxiv.org/abs/2008.11359
  - https://ar5iv.arxiv.org/html/2008.11359
  - https://sc20.supercomputing.org/proceedings/tech_paper/tech_paper_pages/pap546.html
  - https://arxiv.org/pdf/2007.03179
  - https://sc20.supercomputing.org/proceedings/tech_paper/tech_paper_pages/pap341.html
  - https://arxiv.org/pdf/1803.08601
  - https://arxiv.org/abs/2006.10901
  - https://www.usenix.org/conference/osdi21/presentation/wang-yuke
  - https://arxiv.org/abs/2207.04606
  - https://ar5iv.labs.arxiv.org/html/2207.04606
  - https://ar5iv.labs.arxiv.org/html/2112.02052
  - https://www.usenix.org/conference/atc23/presentation/wang-yuke
  - https://arxiv.org/html/2301.06284v3
  - https://arxiv.org/html/2501.09251v1
  - https://arxiv.org/html/2505.08098v1
  - https://arxiv.org/html/2511.17594v1
  - https://arxiv.org/pdf/2011.06391
  - https://arxiv.org/html/2507.16991v2
  - https://docs.nvidia.com/datascience/notices/rsn0041/
  - https://github.com/rapidsai/cugraph-gnn
  - https://rocm.docs.amd.com/en/docs-7.2.2/compatibility/ml-compatibility/dgl-compatibility.html
  - https://docs.nvidia.com/deeplearning/frameworks/dgl-release-notes/
  - https://docs.nvidia.com/cuda/archive/13.3.1/cusparse/contents.html
  - https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support/
  - https://docs.mlcommons.org/inference/benchmarks/graph/rgat
  - https://www.vldb.org/pvldb/vol17/p2854-gong.pdf
created: 2026-12-10
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Message Passing as Two Sparse Kernels|Message Passing as Two Sparse Kernels]]
    - [[#Why Power-Law Graphs Are Hard|Why Power-Law Graphs Are Hard]]
    - [[#Measuring It: Bytes and FLOPs of One Aggregation|Measuring It: Bytes and FLOPs of One Aggregation]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#A Warp-per-Row CSR SpMM|A Warp-per-Row CSR SpMM]]
    - [[#Load Balancing the Skew|Load Balancing the Skew]]
    - [[#SDDMM and Edge Scores|SDDMM and Edge Scores]]
    - [[#Fusing Gather, Message and Aggregate|Fusing Gather, Message and Aggregate]]
    - [[#Graph Attention: Fusing SDDMM, Softmax and SpMM|Graph Attention: Fusing SDDMM, Softmax and SpMM]]
    - [[#Sparse Aggregation on Tensor Cores|Sparse Aggregation on Tensor Cores]]
    - [[#Heterogeneous Graphs: RGCN and R-GAT|Heterogeneous Graphs: RGCN and R-GAT]]
    - [[#Decompression Fused into Aggregation|Decompression Fused into Aggregation]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Almost every GNN layer is two sparse kernels wrapped around small dense ones: an edge-wise kernel that scores each edge (SDDMM) and a node-wise kernel that sums each node's neighbors (SpMM). Making GNNs fast on GPUs mostly means making those two kernels fast on skewed graphs and never writing a per-edge message tensor to memory.*

- **What it is.** Message passing computes, for every node $v$, a reduction over its neighbors $u$ of a function of $(x_u, x_v, w_{uv})$. DGL showed this is exactly a **generalized SpMM** (aggregate per node) and a **generalized SDDMM** (compute per edge), with user-chosen multiply and reduce operators ([DGL paper](https://ar5iv.labs.arxiv.org/html/1909.01315)).
- **Why it is hard.** Aggregation is a [[Roofline Model and Arithmetic Intensity|bandwidth-bound]] gather of feature rows by random neighbor ID, over graphs whose degrees follow a power law. A hub row can be orders of magnitude longer than the typical row, so naive "one thread or warp per node" kernels leave most of the GPU idle ([[Work Stealing and Dynamic Load Balancing]]).
- **The big wins, in order.** (1) **Fuse** message and reduce so per-edge messages are never materialized: PyG's gather-scatter path used 6.3x more memory than DGL's fused kernels on a 3-layer GAT ([DGL paper](https://ar5iv.labs.arxiv.org/html/1909.01315)). (2) **Parallelize the feature dimension** across lanes for coalesced row reads ([FeatGraph](https://ar5iv.arxiv.org/html/2008.11359), [GE-SpMM](https://arxiv.org/pdf/2007.03179)). (3) **Balance load** with degree bucketing or nonzero splitting ([SparseTIR](https://ar5iv.labs.arxiv.org/html/2207.04606)). (4) For attention, **fuse SDDMM, softmax and SpMM** into one kernel, FlashAttention-style ([Fused3S](https://arxiv.org/html/2505.08098v1)).
- **Heterogeneous graphs.** RGCN and R-GAT add one weight matrix per relation type. The naive path builds a per-edge weight tensor; Hector stores per (source node, relation) instead and reports geomean 8.56x (inference) and 11.34x (training) on RGAT ([Hector, ASPLOS 2024](https://arxiv.org/html/2301.06284v3)).
- **Where it is now (Dec 2026).** cuSPARSE is the SpMM behind PyTorch's sparse ops (the baseline every paper here beats or matches), and CUDA 13.5 (Nov 4, 2026) made CSR SpMM ALG3 1.65 to 2.27x faster ([NVIDIA](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support/)). PyG relies on `EdgeIndex` plus `torch.compile` (2 to 3x average, authors' claim) instead of a custom kernel library ([PyG 2.0](https://arxiv.org/html/2507.16991v2)). NVIDIA's cugraph-ops, which held fused aggregation kernels, left RAPIDS in 25.02 ([RSN 41](https://docs.nvidia.com/datascience/notices/rsn0041/)). Research has moved to Tensor Core sparse kernels and fused sparse attention.

## ***The Problem***
---
*A dense layer is one big GEMM. A GNN layer is a GEMM per node plus an irregular gather-reduce over edges, and the gather-reduce usually dominates: TC-GNN measured aggregation at over 80% of runtime in profiled GCN workloads.*

| What GPUs like | What message passing does | Consequence |
|---|---|---|
| Dense, regular tiles | Each output row reads rows of $X$ at the column indices of a sparse row | Gathers, not streams ([[Memory Coalescing]]) |
| Even work per thread | Power-law degrees: a few hubs with huge neighbor lists next to many nodes with a handful | Idle warps and tail effects ([[Warp Divergence and Warp-Level Primitives]]) |
| High arithmetic intensity | About 2 FLOPs per 4-byte feature element read | Bandwidth-bound; Tensor Cores sit idle unless you restructure |
| Intermediate tensors are cheap | A per-edge message tensor is $\lvert E \rvert \times d$: the node features times the average degree (about 50x on ogbn-products) | Out-of-memory or bandwidth waste ([[Kernel Fusion]]) |
| One op = one kernel | Frameworks express a layer as gather, elementwise, scatter, softmax, scatter | Many launches and round trips through HBM |

The profiling claim is from [TC-GNN](https://ar5iv.labs.arxiv.org/html/2112.02052). The cost of materializing messages is from the [DGL paper](https://ar5iv.labs.arxiv.org/html/1909.01315): on its full-graph GPU benchmarks PyG ran out of memory on Reddit GAT, ogbn-proteins R-GCN and MovieLens-10M GCMC, all of which DGL's fused kernels ran.

## ***Foundations***
---
*Two kernels, one skew problem and one back-of-the-envelope model explain nearly every optimization in the rest of this note.*

### Message Passing as Two Sparse Kernels

Write the graph as a sparse adjacency matrix $A$ (row $v$ lists $v$'s in-neighbors), node features as a dense $N \times d$ matrix $X$.

**Generalized SpMM (aggregate per node):**

$$z_v = \rho\Big(\big\{\, \phi(x_u, x_v, w_{uv}) : u \in \mathcal{N}(v) \,\big\}\Big)$$

In plain words: for each node, combine each neighbor's features with the edge's weight using a "multiply" $\phi$, then reduce them with $\rho$ (sum, mean, max, min). With $\phi = $ multiply and $\rho = $ sum this is ordinary SpMM, $Z = AX$, which is a GCN or GraphSAGE-mean aggregation.

**Generalized SDDMM (compute per edge):**

$$m_{uv} = \phi(x_u, y_v, w_{uv}) \quad \text{for each edge } (u, v)$$

In plain words: for each edge, compute a value from its two endpoints. With $\phi$ = dot product this is SDDMM, $S = (QK^\top) \odot A$: a dense matrix product sampled only where edges exist. Graph-transformer and dot-product attention scores are SDDMMs; GAT's additive scores ($a_l^\top W h_v + a_r^\top W h_u$) are a g-SDDMM with an add operator.

The [DGL paper](https://ar5iv.labs.arxiv.org/html/1909.01315) also notes that the backward pass of either kernel is again a g-SpMM or g-SDDMM, on $A$ or its transpose. That is why a framework needs only two well-tuned kernel families plus their transposes.

| GNN layer | Edge-wise kernel | Node-wise kernel |
|---|---|---|
| GCN | Edge weight is a constant ($1/\sqrt{d_u d_v}$) | SpMM, sum |
| GraphSAGE-mean / -max | None | SpMM, mean or max |
| GIN | None | SpMM, sum, then MLP |
| GAT | g-SDDMM (add) → LeakyReLU → edge softmax | SpMM with attention weights |
| Graph transformer | SDDMM (dot product) → edge softmax | SpMM with attention weights |
| RGCN / R-GAT | Per-relation linear transform, then as GCN / GAT | SpMM per relation, summed |

### Why Power-Law Graphs Are Hard

Real graphs have a few very high-degree **hubs** and a long tail of low-degree nodes. If one warp handles one row, the hub's warp runs for a long time while the rest finish quickly; the kernel's runtime is set by its slowest block ([[Occupancy and Latency Hiding]]). If one thread handles one row, the 32 threads of a warp have different loop counts and diverge. Yang, Buluç and Owens's rule of thumb from SpMM on SuiteSparse: a **merge-based** kernel that splits nonzeros evenly wins when the mean row length $nnz/n$ is below about 9.35, and a **row-split** warp-per-row kernel wins above it; that one threshold matched the best choice 99.3% of the time ([Euro-Par 2018](https://arxiv.org/pdf/1803.08601)).

GNN graphs are worse than mean row length suggests, because the mean hides the tail. That is why GNN kernels add hub-specific paths (split a hub row across many blocks) or bucket rows by degree.

### Measuring It: Bytes and FLOPs of One Aggregation

For sum-aggregation SpMM with $|E|$ nonzeros, $N$ nodes and feature width $d$ in FP32:

$$\text{FLOPs} = 2\,|E|\,d, \qquad \text{Bytes} \in \big[\, \underbrace{8|E| + 2 \cdot 4Nd}_{\text{each } x_u \text{ read once}},\ \underbrace{8|E| + 4|E|d + 4Nd}_{\text{each neighbor row from HBM}} \,\big]$$

In plain words: each nonzero costs one multiply-add per feature, and the bytes depend on how often a neighbor's row is found in cache. The left end is perfect reuse, the right end is none.

**Worked example (a model, not a measurement).** ogbn-products has 2,449,029 nodes and 61,859,140 undirected edges, so about $|E| = 123.7$ million directed nonzeros. Take $d = 128$, FP32, on an H100 SXM (about 3.35 TB/s HBM3):

- FLOPs: $2 \times 123.7\text{M} \times 128 \approx 31.7$ GFLOP.
- Worst case bytes: $4 \times 123.7\text{M} \times 128 \approx 63$ GB of neighbor rows, about **19 ms**. Intensity is about 0.5 FLOP/byte.
- Best case bytes: about $1.0$ GB of indices and values plus $2 \times 4 \times 2.45\text{M} \times 128 \approx 2.5$ GB of $X$ and $Z$, about 3.5 GB or **1 ms**. Intensity is still only about 9 FLOP/byte, far below the H100's ridge point.
- Materializing messages first (the gather-scatter style) writes that same 63 GB edge tensor and reads it back, before anything is summed, and needs 63 GB of HBM to hold it.

So the kernel is bandwidth-bound at every point, and the whole game is cache reuse of $X$ rows (reordering, column partitioning, shared-memory staging) and not writing per-edge tensors.

## ***How We Got Here***
---
*GNN kernels went from scatter-gather on general tensor ops, to fused generalized sparse kernels in frameworks, to compiler-generated and Tensor Core kernels, to fused sparse attention.*

```mermaid
timeline
    title GNN message-passing kernels on GPUs
    2018 : Row-split vs merge-based SpMM design rules (Euro-Par)
    2019 : DGL frames message passing as g-SpMM and g-SDDMM ; PyG uses gather-scatter
    2020 : FeatGraph and GE-SpMM (SC20) ; Sputnik sparse kernels (SC20) ; FusedMM
    2021 : GNNAdvisor (OSDI) - input-aware 2D workload split
    2023 : SparseTIR (ASPLOS) composable formats ; TC-GNN (ATC) sparse GNN on Tensor Cores
    2024 : Hector (ASPLOS) for RGCN, RGAT, HGT ; MLPerf Training adds R-GAT
    2025 : cugraph-ops leaves RAPIDS (25.02) ; Acc-SpMM (PPoPP) ; Fused3S (ICS) ; PyG 2.0 EdgeIndex and torch.compile
    2026 : CUDA 13.5 CSR SpMM ALG3 1.65-2.27x faster
```

| Year | Work | What it changed |
|---|---|---|
| 2018 | [Yang, Buluç, Owens](https://arxiv.org/pdf/1803.08601), Euro-Par | Showed coalesced reads of a row-major dense $B$ are the key SpMM pattern; gave the row-split vs merge-based rule; up to 4.1x over cuSPARSE csrmm2 on a K40c |
| 2019 | [DGL](https://ar5iv.labs.arxiv.org/html/1909.01315) | Message passing = g-SpMM + g-SDDMM with fused message and reduce; no per-edge tensors |
| 2020 | [FeatGraph](https://ar5iv.arxiv.org/html/2008.11359), SC20 | Sparse templates plus user-defined feature functions compiled with TVM; parallelizes the feature dimension; 24 to 206x over Gunrock on GCN aggregation, on par with cuSPARSE; up to 7x end-to-end GPU speedup in DGL |
| 2020 | [GE-SpMM](https://arxiv.org/pdf/2007.03179), SC20 | Works on plain CSR with no preprocessing; coalesced row caching and warp merging; up to 1.41x over cuSPARSE, up to 3.67x less CUDA time inside DGL and PyG |
| 2020 | [Sputnik](https://arxiv.org/abs/2006.10901), SC20 | 1-D tiling, row swizzle (sort rows by length), vector loads, for sparse DL weights; later a standard GNN baseline |
| 2021 | [GNNAdvisor](https://www.usenix.org/conference/osdi21/presentation/wang-yuke), OSDI | Picks neighbor-group and dimension splits from graph and model properties; 3.02x average over DGL |
| 2023 | [SparseTIR](https://ar5iv.labs.arxiv.org/html/2207.04606), ASPLOS | Composable formats (degree-bucketed ELL) and schedules; 1.22 to 2.34x over cuSPARSE on GNN SpMM (V100), 4.20 to 40.18x on RGCN inference |
| 2023 | [TC-GNN](https://ar5iv.labs.arxiv.org/html/2112.02052), USENIX ATC | Condenses sparse rows into dense 16 × 8 TF32 tiles for Tensor Cores; about 1.70x average over DGL |
| 2024 | [Hector](https://arxiv.org/html/2301.06284v3), ASPLOS | Compiler for relational GNNs: compact materialization, operator reordering; up to 43.7x training speedup |
| 2025 | [Acc-SpMM](https://arxiv.org/html/2501.09251v1), PPoPP | Tensor Core SpMM with bitmap blocks and reordering; 1.58x average over cuSPARSE on H100 |
| 2025 | [Fused3S](https://arxiv.org/html/2505.08098v1), ICS | One Tensor Core kernel for SDDMM + softmax + SpMM; 1.6 to 16.3x on H100 over fused and unfused baselines |

A historical footnote on NVIDIA's own library: **cugraph-ops** (`libcugraphops`, `pylibcugraphops`) shipped fused GNN aggregation primitives and backed the `cugraph_pyg.nn` and `cugraph_dgl.nn` convolution layers. RAPIDS stopped releasing it in 25.02. Its sampling code moved into cuGraph, its equivariant primitives became cuEquivariance, the GNN aggregation primitives were "to be relocated" with no destination named, and the conv layers were "temporarily removed" ([RSN 41, Jan 2025](https://docs.nvidia.com/datascience/notices/rsn0041/)).

## ***How It Works***
---
*Start from a simple warp-per-row SpMM, then add the fixes: shared-memory staging, load balancing, fusion of the edge-wise work, Tensor Core tiles, typed weights for heterogeneous graphs, and compression.*

### A Warp-per-Row CSR SpMM

The basic GNN aggregation kernel gives each destination node to one warp and spreads the **feature dimension** across the warp's 32 lanes. Every lane then reads a different element of the same neighbor row, so the read is coalesced even though the neighbor is random.

```cuda
// Z[v, :] = sum over edges e of row v:  val[e] * X[col[e], :]   (CSR, row-major X, Z)
__global__ void spmm_warp_per_row(int n, int d, const int* rowptr, const int* col,
                                  const float* val, const float* X, float* Z) {
  int v    = (blockIdx.x * blockDim.x + threadIdx.x) / 32;   // one warp per output row
  int lane = threadIdx.x % 32;
  if (v >= n) return;
  int begin = rowptr[v], end = rowptr[v + 1];
  for (int f = lane; f < d; f += 32) {                // lanes split the feature dimension
    float acc = 0.f;
    for (int e = begin; e < end; ++e)
      acc += val[e] * X[(size_t)col[e] * d + f];      // 32 lanes read one row of X together
    Z[(size_t)v * d + f] = acc;                       // coalesced store, no atomics needed
  }
}
```

Line by line:

- `v` and `lane`: each warp owns one output row $v$; each thread is one of 32 lanes.
- `begin`, `end`: the slice of the CSR arrays holding $v$'s neighbors.
- `for (f = lane; ...)`: lane 0 handles features 0, 32, 64…; lane 1 handles 1, 33, 65…, so for $d = 128$ each lane does 4 features.
- Inner loop: walks the neighbor list. All 32 lanes load the same `col[e]` (a broadcast) and then 32 consecutive floats of row `col[e]` of $X$ (one 128-byte transaction).
- The store needs no atomics because one warp owns row $v$. This is why **pull-style** (CSR of in-edges) aggregation is preferred over push-style scatter with `atomicAdd` ([[CUDA Memory Model and Atomics]], [[Deterministic and Batch-Invariant Kernels]]).

What is wrong with it, and the published fixes:

| Weakness | Fix | Source |
|---|---|---|
| `col[e]` and `val[e]` are re-read for every group of 32 features | **Coalesced row caching:** the warp loads a tile of the sparse row into shared memory once; 1.25x average on GTX 1080 Ti | [GE-SpMM](https://arxiv.org/pdf/2007.03179) |
| Each sparse element feeds only one output column per thread | **Coarse-grained warp merging:** one thread computes 2 output columns, so a loaded nonzero is reused; CRC + CWM about 1.5x over the baseline | [GE-SpMM](https://arxiv.org/pdf/2007.03179) |
| $d < 32$ wastes lanes | Pack several rows per warp, or vectorize (`float4`) and give a sub-warp to each row | [AutoSAGE](https://arxiv.org/html/2511.17594v1), [Sputnik](https://arxiv.org/abs/2006.10901) |
| One very long hub row stalls its warp | Split the row (next section) | SparseTIR, merge-based SpMM |
| Neighbors of nearby rows do not share cache lines | Reorder nodes (degree sort, community or "data-affinity" reordering) so neighbors cluster | [GNNAdvisor](https://www.usenix.org/conference/osdi21/presentation/wang-yuke), [Acc-SpMM](https://arxiv.org/html/2501.09251v1) |

Max and min aggregations are the same kernel with `fmaxf` in place of `+`, plus an `argmax` index kept for the backward pass. cuSPARSE's plain SpMM does not cover them, which is one reason GE-SpMM and FeatGraph wrote their own kernels; GE-SpMM's SpMM-like max kernel was 2.39 to 6.15x faster than DGL's ([GE-SpMM](https://arxiv.org/pdf/2007.03179)).

### Load Balancing the Skew

Three strategies cover most kernels. They are GNN-specific versions of the patterns in [[Work Stealing and Dynamic Load Balancing]] and [[Graph Analytics on GPUs]].

| Strategy | How it works | Cost |
|---|---|---|
| **Nonzero splitting (merge-based)** | Divide $nnz$ evenly across blocks with a binary search over `rowptr` ([[Merge Path Partitioning\|merge path]]); rows cut at block edges get fixed up afterwards | Extra pass or atomics for the boundary rows |
| **Degree bucketing** | Group rows by length into buckets (powers of two), pad each bucket to a fixed width (ELL), launch a schedule per bucket | Padding FLOPs; preprocessing |
| **Hub splitting** | Give each very high-degree row its own block (or several), and pack the light rows densely | Needs a per-graph partition, plus atomics or a second reduction for split rows |

SparseTIR's **hyb** format is the clearest example of bucketing done by a compiler. It splits the columns into $c$ partitions (each touches only a slice of $X$, which improves L1/L2 hit rates), buckets the rows in each partition by length into ELL sub-matrices, and assigns each thread block a fixed $2^k$ nonzeros with $k = \lceil \log_2(nnz/n) \rceil$, so balance is settled at compile time. Padding added about 13 to 29% extra FLOPs on its test graphs but was usually outweighed by the better schedule; on ogbn-proteins, whose degrees are more uniform, the padding cancelled most of the gain ([SparseTIR](https://ar5iv.labs.arxiv.org/html/2207.04606)). FeatGraph's GPU **hybrid partitioning** does a hand-written version: high-degree vertices are partitioned and staged in shared memory, low-degree vertices handled separately ([FeatGraph](https://ar5iv.arxiv.org/html/2008.11359)).

Because a GNN reuses the same graph for every layer and every epoch (full-graph training and inference), the preprocessing is amortized. For sampled mini-batches, where every batch is a new subgraph, it is not, which is why GE-SpMM insists on plain CSR with "no preprocessing overheads" ([GE-SpMM](https://arxiv.org/pdf/2007.03179); see [[Graph Neural Network Data Loading on GPUs]]).

### SDDMM and Edge Scores

SDDMM produces one value per edge from the two endpoints. For a dot-product score with $h$ heads of width $d_h$:

$$s_{uv}^{(k)} = \langle q_v^{(k)}, k_u^{(k)} \rangle \quad \text{for each } (u,v) \in E,\ k = 1..h$$

A warp (or sub-warp) takes one edge or a run of edges of the same destination, loads $q_v$ once into registers, streams $k_u$ for each neighbor, and reduces each dot product with warp shuffles ([[Warp Divergence and Warp-Level Primitives]]). FeatGraph uses a tree reduction for exactly this case ([FeatGraph](https://ar5iv.arxiv.org/html/2008.11359)). Grouping edges by destination is what lets the same CSR order serve SDDMM and the SpMM that follows.

GAT's **additive** score is cheaper than it looks: $a_l^\top W h_v + a_r^\top W h_u$ splits into one scalar per node for each side, computed by a dense GEMV, then a per-edge add (DGL's `u_add_v`). So GAT's edge kernel moves only scalars per head per edge, not $d$-wide vectors.

**Edge softmax** normalizes scores over each destination's incoming edges:

$$\alpha_{uv} = \frac{\exp(s_{uv} - \max_{u'} s_{u'v})}{\sum_{u' \in \mathcal{N}(v)} \exp(s_{u'v} - \max_{u'} s_{u'v})}$$

That is a segmented max, a segmented sum and an elementwise divide over CSR rows, three more passes over the edge array unless fused.

### Fusing Gather, Message and Aggregate

The big difference between frameworks is whether the per-edge message exists in memory.

```mermaid
flowchart LR
    subgraph Unfused["Gather-scatter (materialized)"]
        direction LR
        A1[X: N x d] -->|index_select by src| B1["Messages: |E| x d in HBM"]
        B1 -->|elementwise phi| C1["|E| x d in HBM"]
        C1 -->|scatter_add by dst, atomics| D1[Z: N x d]
    end
    subgraph Fused["Fused g-SpMM"]
        direction LR
        A2[X: N x d] -->|"per row v: load x_u, apply phi, reduce in registers"| D2[Z: N x d]
    end
```

- **Gather-scatter** (classic PyG `MessagePassing`): `index_select` copies a source row to every edge, an elementwise op applies $\phi$, and `scatter_add` reduces to destinations with atomics. Simple and flexible, but it writes and re-reads an $|E| \times d$ tensor. In DGL's comparison PyG needed 6.3x more memory on a 3-layer GAT over synthetic graphs of average degree 20 and ran out of memory beyond about 60K nodes ([DGL paper](https://ar5iv.labs.arxiv.org/html/1909.01315)).
- **Fused g-SpMM / g-SDDMM** (DGL built-ins, FeatGraph, GE-SpMM): $\phi$ is applied inside the aggregation loop, in registers. GE-SpMM measured larger end-to-end gains in PyG than in DGL for exactly this reason: DGL already fused, PyG materialized ([GE-SpMM](https://arxiv.org/pdf/2007.03179)).
- **FusedMM** goes one step further and fuses an SDDMM and the following SpMM into one kernel for graph embedding and GNN workloads ([FusedMM](https://arxiv.org/pdf/2011.06391)).
- **Compiler fusion today.** PyG 2.x picks SpMM and segmented aggregation when its `EdgeIndex` is sorted, caches CSR/CSC for the backward pass, and falls back to per-edge materialization only when needed (for example in explain mode). With `torch.compile`, the authors report forward plus backward times of 9.45 → 2.79 ms for GraphSAGE and 29.72 → 8.32 ms for GAT ([PyG 2.0](https://arxiv.org/html/2507.16991v2); see [[Kernel Fusion]]).

### Graph Attention: Fusing SDDMM, Softmax and SpMM

A GAT or graph-transformer layer is SDDMM → edge softmax → SpMM, the same shape as attention with a sparse mask. The FlashAttention idea carries over: keep each destination row's scores on-chip, use an **online softmax** (running max and sum), and accumulate $\sum \alpha_{uv} v_u$ without writing $\alpha$ ([[FlashAttention]], [[Sparse Attention]]).

**Fused3S** (ICS 2025) is the current reference design ([paper](https://arxiv.org/html/2505.08098v1)):

- **Binary Sparse Block (BSB) format:** rows are grouped into row windows; nonzero columns in a window are packed into blocks shaped like Tensor Core operands, with a bitmap recording which entries are real edges.
- **One kernel, node-parallel:** each row window computes $QK^\top$ for its blocks on [[Tensor Cores]] (FP16 in, FP32 accumulate), masks with the bitmap, runs the online softmax in FP32, and multiplies by $V$, all without leaving the SM.
- **Load balance and access:** row windows are reordered by work, and registers are remapped so stores coalesce.
- **Results:** on H100, 3S-kernel geomean speedups of 2.2 to 4.5x over DF-GNN, 1.6 to 10.8x over FlashSparse and 14.7 to 16.3x over PyG; end-to-end graph-transformer inference 1.05 to 1.56x over the fused baselines and 5.36x over DGL.

### Sparse Aggregation on Tensor Cores

Tensor Cores need dense $m \times n \times k$ tiles. Sparse rows are not dense, so the trick is to **condense**: within a window of, say, 16 destination rows, gather the distinct neighbor columns, renumber them densely, and the window's sub-matrix becomes a small dense block times a gathered slice of $X$.

| Kernel | Tile / format | Reported result |
|---|---|---|
| [TC-GNN](https://ar5iv.labs.arxiv.org/html/2112.02052), ATC 2023 | Sparse graph translation to dense TF32 tiles (M = N = 16, K = 8); CUDA cores do the gathers, Tensor Cores the MMAs | About 1.70x average over DGL on RTX 3090 |
| [Acc-SpMM](https://arxiv.org/html/2501.09251v1), PPoPP 2025 | BitTCF: 8 × 8 blocks with a 64-bit nonzero bitmap; reordering; double-buffered async-copy pipeline | Over cuSPARSE: 2.52x avg on RTX 4090, 1.91x on A800, 1.58x on H100 |
| [SparseTIR](https://ar5iv.labs.arxiv.org/html/2207.04606) | Tensorization in its stage III IR for blocked formats | Same compiler covers CUDA-core and Tensor Core schedules |

The catch is padding: a window whose 16 rows share few neighbors yields mostly-zero tiles, and TC-GNN's authors note that naively applying Tensor Cores to sparse GNN work can be slower than CUDA-core kernels. Reordering nodes so that rows in a window share neighbors is what makes the tiles dense enough. Note also that the gain over cuSPARSE shrinks on newer GPUs in the paper's own numbers (2.52x average on an RTX 4090, 1.58x on an H100); the paper's numbers alone do not say why.

### Heterogeneous Graphs: RGCN and R-GAT

Heterogeneous graphs have typed nodes and edges (paper-cites-paper, author-writes-paper). RGCN applies one weight per relation $r$:

$$h_v' = \sigma\Big( W_0 h_v + \sum_{r} \sum_{u \in \mathcal{N}_r(v)} \tfrac{1}{c_{v,r}}\, W_r h_u \Big)$$

R-GAT adds per-relation attention. The kernel problem is the **typed linear transform** $W_{r(e)} h_u$:

- **Loop over relations.** DGL's `HeteroConv` launches kernels per relation type; with many relations the launches are small and the GPU is underused ([Hector](https://arxiv.org/html/2301.06284v3)).
- **Per-edge weights.** PyTorch cannot index a weight by edge type inside a GEMM, so frameworks gathered $W_{r(e)}$ into an $|E| \times d_{in} \times d_{out}$ tensor, which is enormous ([Hector](https://arxiv.org/html/2301.06284v3)).
- **Segment / grouped GEMM.** Sort edges (or nodes) by type and run one [[Grouped GEMM and Ragged Batches|grouped GEMM]] whose groups are the type segments. PyG implements its per-type projections with grouped and segmented matmuls in CUTLASS, forward and backward ([PyG 2.0](https://arxiv.org/html/2507.16991v2); [[CUTLASS and CuTe]]).
- **Compact materialization (Hector).** If an edge's output depends only on its source node and type, compute it once per unique (source, type) pair, not once per edge. With **linear operator reordering** (for example folding $W_r$ into the attention vector first), Hector reports geomean 1.79x / 2.59x (RGCN), 8.56x / 11.34x (RGAT) and 2.87x / 8.02x (HGT) for inference / training over the best of DGL, PyG, Seastar, Graphiler and HGL on an RTX 3090, and no out-of-memory errors with compaction on ([Hector, ASPLOS 2024](https://arxiv.org/html/2301.06284v3)).
- **SparseTIR on RGCN** reports 4.20 to 40.18x end-to-end inference over Graphiler, DGL 0.9.1 and PyG 2.2.0 by fusing the typed transform into a composable-format SpMM ([SparseTIR](https://ar5iv.labs.arxiv.org/html/2207.04606)).

R-GAT is also the MLPerf GNN workload: MLPerf Training added R-GAT on the heterogeneous IGBH-Full graph in v4.0 (Jun 2024), and MLPerf Inference has an R-GAT benchmark on IGBH run in PyTorch ([MLCommons inference docs](https://docs.mlcommons.org/inference/benchmarks/graph/rgat); training details in [[Graph Neural Network Data Loading on GPUs]]).

### Decompression Fused into Aggregation

When features are stored compressed to save memory and transfer bandwidth, the aggregation kernel is the natural place to decompress, because each neighbor row is read exactly there. F²CGT stores most node features as cosine-similarity vector-quantized codes (seed nodes get log-uniform scalar quantization), up to 128x compression with under 1% accuracy loss, and fuses decompression into aggregation: the kernel reads a code, looks up the codebook entry in on-chip memory, and adds it to the accumulator, so the full-precision row never exists in HBM ([F²CGT, PVLDB 2024](https://www.vldb.org/pvldb/vol17/p2854-gong.pdf); [[Vector Quantization Kernels for Search]], [[GPU Data Compression]]). Aggregation sums many neighbors, which averages out the per-row quantization error. The same pattern works for FP8 or MX features ([[Low-Precision Formats - FP8, FP4 and MX]]).

## ***Where It Is Now***
---
*As of December 2026, production GNN aggregation runs on cuSPARSE and PyTorch-level fusion rather than dedicated GNN kernel libraries; the specialized kernels live in research code, and the frontier is Tensor Core sparse tiles and fused sparse attention.*

| Item | Status (Dec 2026) | Source |
|---|---|---|
| cuSPARSE SpMM | CUDA 13.5 (Nov 4, 2026): FP32 and FP64 CSR SpMM with ALG3 1.65 to 2.27x faster "across data center GPUs" | [NVIDIA](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support/) |
| cuSPARSE custom-operator SpMM | `cusparseSpMMOp()` (user add/mul/epilogue via JIT LTO, the closest vendor match to g-SpMM) is marked deprecated in the CUDA 13.3.1 docs; `cusparseSpMM()` and `cusparseSDDMM()` remain | [cuSPARSE 13.3.1 contents](https://docs.nvidia.com/cuda/archive/13.3.1/cusparse/contents.html) |
| PyG | `EdgeIndex` with cached CSR/CSC chooses SpMM or segmented aggregation; `torch.compile` claimed 2 to 3x average; CUTLASS grouped matmul for heterogeneous layers. NVIDIA's PyG 26.10 container ships torch-geometric 2.9.0 | [PyG 2.0](https://arxiv.org/html/2507.16991v2), [[Graph Neural Network Data Loading on GPUs]] |
| NVIDIA cugraph-ops | Out of RAPIDS since 25.02; aggregation primitives "to be relocated", conv layers "temporarily removed". The cugraph-gnn README (copy dated Sep 2026) lists cuGraph-PyG and WholeGraph and does not mention conv layers. That the fused layers have not returned is our reading of these pages, not an announcement | [RSN 41](https://docs.nvidia.com/datascience/notices/rsn0041/), [cugraph-gnn](https://github.com/rapidsai/cugraph-gnn) |
| DGL | AMD's ROCm compatibility page (Jan 2026) calls DGL 2.4.0 the latest on Docker Hub and lists `half_spmm` and `segment_mm` as unsupported on ROCm; NVIDIA's DGL container list ends at 25.10 | [ROCm DGL compatibility](https://rocm.docs.amd.com/en/docs-7.2.2/compatibility/ml-compatibility/dgl-compatibility.html), [NVIDIA DGL notes](https://docs.nvidia.com/deeplearning/frameworks/dgl-release-notes/) |
| Tensor Core SpMM | Acc-SpMM: 1.58x average (3.60x max) over cuSPARSE on H100, TF32 | [Acc-SpMM, PPoPP 2025](https://arxiv.org/html/2501.09251v1) |
| Fused sparse attention | Fused3S on H100: up to 16.3x over PyG's 3S path; 5.36x end-to-end graph-transformer inference over DGL | [Fused3S, ICS 2025](https://arxiv.org/html/2505.08098v1) |
| Input-aware scheduling | AutoSAGE (8x A800) picks among CSR SpMM/SDDMM templates with probes on a subgraph: up to 4.7x on synthetic graphs, 2.2 to 3.4x on hub-skewed graphs at $d = 128$, but only 1.04 to 1.08x on Reddit and ogbn-products at $d = 64$ and parity with cuSPARSE at $d \ge 128$ | [AutoSAGE](https://arxiv.org/html/2511.17594v1) |

Trends worth naming:

- **Vendor SpMM caught up at wide features.** AutoSAGE's result is the honest summary of 2026: on real graphs with $d \ge 128$, cuSPARSE is bandwidth-bound and hard to beat; custom kernels pay off at small $d$, extreme skew, non-sum reductions and fused attention.
- **Fusion moved into compilers.** Instead of a fixed kernel per layer (cugraph-ops), frameworks lean on `torch.compile` and [[Triton]] to fuse the elementwise and softmax work around a vendor SpMM.
- **Attention is the growth area.** Graph transformers make the SDDMM-softmax-SpMM chain the hot path, and the techniques are those of sparse LLM attention.
- **AMD coverage is partial.** DGL runs on ROCm with some ops missing; hipSPARSE provides SpMM ([[ROCm and HIP]]).

## ***Trade-offs & Open Problems***
---
*Each optimization buys speed with preprocessing, padding, memory or generality, and the right mix depends on whether the graph is reused and how wide the features are.*

- **Preprocessing vs reuse.** Reordering, bucketing and Tensor Core formats cost a pass over the graph. That pays off in full-graph training and inference, where the graph is fixed, but not on freshly sampled mini-batches, where plain-CSR kernels like GE-SpMM win.
- **Padding vs balance.** ELL buckets and dense Tensor Core tiles waste FLOPs on zeros (13 to 29% in SparseTIR's graphs). On graphs with even degrees the padding can cancel the gain.
- **Pull vs push and determinism.** Pull-style (CSR of in-edges) aggregation needs no atomics and is deterministic; push-style scatter with `atomicAdd` is simpler for the backward pass but reorders floating-point sums run to run ([[Deterministic and Batch-Invariant Kernels]], [[Reproducible Floating-Point Summation]]). Hub splitting brings atomics back.
- **Precision.** Tensor Core kernels use TF32 or FP16 inputs; summing millions of hub neighbors in low precision loses accuracy unless accumulation stays FP32, which every design above does.
- **Generality vs speed.** Fused kernels cover fixed patterns (sum, mean, max, dot-product attention). Custom message functions still drop to gather-scatter in PyG or to a compiler (FeatGraph's UDFs, SparseTIR schedules), and those compilers are research code built on TVM rather than maintained products.
- **Heterogeneous graphs with many relations.** Per-relation launches underuse the GPU; grouped GEMM helps, but load balance across very unequal relation sizes is the [[Grouped GEMM and Ragged Batches|ragged batch]] problem again.
- **Benchmarks are uneven.** Papers compare against different DGL and PyG versions on different GPUs (V100 to H100), mostly on single GPUs and mid-size OGB graphs. Few report on Blackwell, and full end-to-end gains are often much smaller than kernel gains because sampling and loading dominate mini-batch training ([[Graph Neural Network Data Loading on GPUs]]).

## ***Resources***
---
*Primary papers first, then the library and framework sources for the current state.*

**Papers**
- [Deep Graph Library: A Graph-Centric, Highly-Performant Package for Graph Neural Networks](https://ar5iv.labs.arxiv.org/html/1909.01315): Wang et al., 2019. g-SpMM and g-SDDMM; memory comparison with PyG.
- [FeatGraph: A Flexible and Efficient Backend for Graph Neural Network Systems](https://ar5iv.arxiv.org/html/2008.11359): Hu, Ye, Wang et al., SC20 ([proceedings](https://sc20.supercomputing.org/proceedings/tech_paper/tech_paper_pages/pap546.html)).
- [GE-SpMM: General-purpose Sparse Matrix-Matrix Multiplication on GPUs for Graph Neural Networks](https://arxiv.org/pdf/2007.03179): Huang, Dai, Wang, Yang, SC20 ([proceedings](https://sc20.supercomputing.org/proceedings/tech_paper/tech_paper_pages/pap341.html)).
- [Design Principles for Sparse Matrix Multiplication on the GPU](https://arxiv.org/pdf/1803.08601): Yang, Buluç, Owens, Euro-Par 2018.
- [Sparse GPU Kernels for Deep Learning (Sputnik)](https://arxiv.org/abs/2006.10901): Gale, Zaharia, Young, Elsen, SC20.
- [GNNAdvisor: An Adaptive and Efficient Runtime System for GNN Acceleration on GPUs](https://www.usenix.org/conference/osdi21/presentation/wang-yuke): Wang et al., OSDI 2021.
- [FusedMM: A Unified SDDMM-SpMM Kernel for Graph Embedding and Graph Neural Networks](https://arxiv.org/pdf/2011.06391).
- [SparseTIR: Composable Abstractions for Sparse Compilation in Deep Learning](https://ar5iv.labs.arxiv.org/html/2207.04606): Ye et al., ASPLOS 2023.
- [TC-GNN: Bridging Sparse GNN Computation and Dense Tensor Cores on GPUs](https://ar5iv.labs.arxiv.org/html/2112.02052): Wang et al., USENIX ATC 2023 ([talk page](https://www.usenix.org/conference/atc23/presentation/wang-yuke)).
- [Hector: An Efficient Programming and Compilation Framework for Implementing Relational Graph Neural Networks in GPU Architectures](https://arxiv.org/html/2301.06284v3): ASPLOS 2024.
- [Acc-SpMM: Accelerating General-purpose Sparse Matrix-Matrix Multiplication with GPU Tensor Cores](https://arxiv.org/html/2501.09251v1): Zhao et al., PPoPP 2025.
- [Fused3S: Fast Sparse Attention on Tensor Cores](https://arxiv.org/html/2505.08098v1): Li and Chandramowlishwaran, ICS 2025.
- [AutoSAGE: Input-Aware CUDA Scheduling for Sparse GNN Aggregation (SpMM/SDDMM) and CSR Attention](https://arxiv.org/html/2511.17594v1): Stanković.
- [PyG 2.0: Scalable Learning on Real World Graphs](https://arxiv.org/html/2507.16991v2): Fey et al. EdgeIndex, torch.compile, heterogeneous grouped matmul.
- [F²CGT: Two-level Feature Compression](https://www.vldb.org/pvldb/vol17/p2854-gong.pdf): PVLDB 17, 2024. Decompression fused into aggregation.

**Docs and notices**
- [RSN 41: Removing cugraph-ops from RAPIDS](https://docs.nvidia.com/datascience/notices/rsn0041/) and the [cugraph-gnn repository](https://github.com/rapidsai/cugraph-gnn).
- [cuSPARSE documentation (CUDA 13.3.1)](https://docs.nvidia.com/cuda/archive/13.3.1/cusparse/contents.html): `cusparseSpMM`, `cusparseSDDMM`, `cusparseSpMMOp`.
- [CUDA 13.5 release post](https://developer.nvidia.com/blog/nvidia-cuda-13-5-brings-nvidia-vera-rubin-ga-support/): CSR SpMM ALG3 speedups.
- [AMD ROCm DGL compatibility](https://rocm.docs.amd.com/en/docs-7.2.2/compatibility/ml-compatibility/dgl-compatibility.html) and [NVIDIA DGL release notes](https://docs.nvidia.com/deeplearning/frameworks/dgl-release-notes/).
- [MLPerf Inference R-GAT benchmark](https://docs.mlcommons.org/inference/benchmarks/graph/rgat).

## ***Related Notes***
---
*The sparse kernels this note builds on, the load-balancing and fusion techniques it uses, and the data pipeline that feeds it.*

- [[Sparse Linear Algebra on GPUs]] — CSR and Blocked-ELL formats, cuSPARSE, and SpMM/SDDMM in general.
- [[Sparse Matrix-Matrix Multiplication (SpGEMM) on GPUs]] — The sparse-times-sparse cousin; GNN graph contraction.
- [[Graph Neural Network Data Loading on GPUs]] — Sampling and feature gathering that produce the subgraphs these kernels consume.
- [[Graph Analytics on GPUs]] — Frontiers, CSR traversal and degree-based load balancing.
- [[Work Stealing and Dynamic Load Balancing]] — Merge-path and hub splitting in general form.
- [[Kernel Fusion]] — Why not materializing per-edge messages matters.
- [[Tensor Cores]] — The MMA units that condensed sparse tiles target.
- [[FlashAttention]] — Online softmax, reused by fused graph attention.
- [[Sparse Attention]] — The LLM side of masked SDDMM-softmax-SpMM.
- [[Grouped GEMM and Ragged Batches]] — Per-relation transforms in heterogeneous GNNs.
- [[CUTLASS and CuTe]] — PyG's grouped matmul implementation.
- [[Memory Coalescing]] — Feature-dimension parallelism makes random row reads coalesced.
- [[Warp Divergence and Warp-Level Primitives]] — Shuffles for SDDMM dot products; divergence from uneven degrees.
- [[Shared Memory and Bank Conflicts]] — Staging sparse rows and hub neighbors on-chip.
- [[Occupancy and Latency Hiding]] — Why long-tail rows leave SMs idle.
- [[Roofline Model and Arithmetic Intensity]] — Why aggregation is bandwidth-bound.
- [[Parallel Reduction and Scan]] — Segmented reductions and merge-path partitioning.
- [[CUDA Memory Model and Atomics]] — Push-style scatter and its atomics.
- [[Deterministic and Batch-Invariant Kernels]] — Pull vs push and run-to-run reproducibility.
- [[Reproducible Floating-Point Summation]] — Summing hub neighbors in a fixed order.
- [[Vector Quantization Kernels for Search]] — Codebook lookups like those in fused feature decompression.
- [[GPU Data Compression]] — Compressed features read inside aggregation.
- [[Low-Precision Formats - FP8, FP4 and MX]] — Low-precision feature storage.
- [[Triton]] — Fusing elementwise and softmax work around SpMM.
- [[ROCm and HIP]] — DGL and hipSPARSE on AMD GPUs.
- [[Streaming Temporal GNN Serving]] — Temporal attention kernels run only on nodes affected by new edges.
- [[Merge Path Partitioning]] — Nonzero splitting by diagonal search, with the carry fix-up.
- [[Group-By Aggregation Kernels on GPUs]] — The database view of scatter-add aggregation by key.
- [[Vector Atomics and Multi-Float Reductions]] — Cheaper push-style scatters: several features per atomic when a row is contiguous.
