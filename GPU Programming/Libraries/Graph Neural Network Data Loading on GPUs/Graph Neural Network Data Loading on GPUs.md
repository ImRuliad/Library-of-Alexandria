---
tags:
  - gpu-programming
  - libraries
  - cuda
  - gnn
  - graph-neural-networks
  - neighbor-sampling
  - cugraph
  - wholegraph
  - pyg
  - dgl
  - data-loading
status: complete
sources:
  - https://arxiv.org/abs/2009.06693
  - https://ar5iv.labs.arxiv.org/html/2009.06693
  - https://cdn.amazon.science/ed/4d/71e8885c4234a7f98b109674a6a0/gsampler-general-and-efficient-gpu-based-graph-sampling-for-graph-learning.pdf
  - https://ar5iv.labs.arxiv.org/html/2103.03330
  - https://cdn.amazon.science/70/b4/c4efd54f44b695d62dd7f441fccb/dsp-efficient-gnn-training-with-multiple-gpus.pdf
  - https://arxiv.org/pdf/2305.16588
  - https://www.vldb.org/pvldb/vol17/p1227-park.pdf
  - https://www.vldb.org/pvldb/vol17/p2854-gong.pdf
  - https://arxiv.org/pdf/2602.01872.pdf
  - https://ar5iv.labs.arxiv.org/html/2507.16991
  - https://www.dgl.ai/dgl_docs/guide/minibatch-gpu-sampling.html
  - https://www.dgl.ai/release/2024/03/06/release.html
  - https://docs.nvidia.com/deeplearning/frameworks/dgl-release-notes/
  - https://developer.nvidia.com/blog/optimizing-memory-and-retrieval-for-graph-neural-networks-with-wholegraph-part-1
  - https://docs.nvidia.com/cugraph/latest/wholegraph/basics/wholegraph_intro/
  - https://docs.nvidia.com/cugraph/26.10/api_docs/api/cugraph-pyg/cugraph_pyg.loader.NeighborLoader/
  - https://docs.nvidia.com/cugraph/26.10/api_docs/cugraph-pyg/data_loaders/
  - https://github.com/rapidsai/cugraph-gnn
  - https://docs.rapids.ai/notices/rsn0041/
  - https://docs.nvidia.com/deeplearning/frameworks/pyg-release-notes/rel-26-10.html
  - https://newreleases.io/project/github/pyg-team/pytorch_geometric/release/2.8.0
  - https://www.businesswire.com/news/home/20240612941727/en
  - https://developer.nvidia.com/blog/nvidia-sets-new-generative-ai-performance-and-scale-records-in-mlperf-training-v4-0
  - https://developer.nvidia.com/blog/nvidia-blackwell-delivers-up-to-2-6x-higher-performance-in-mlperf-training-v5-0/
  - https://developer.nvidia.com/blog/nvidia-blackwell-tops-mlperf-training-6-0-with-industry-leading-scale-and-performance
created: 2026-11-28
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Mini-Batch Training and the Neighborhood Explosion|Mini-Batch Training and the Neighborhood Explosion]]
    - [[#Fan-Out Sampling|Fan-Out Sampling]]
    - [[#Where the Bytes Live|Where the Bytes Live]]
    - [[#Measuring It: Bytes per Mini-Batch|Measuring It: Bytes per Mini-Batch]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Loader Pipeline|The Loader Pipeline]]
    - [[#Sampling Kernels on the GPU|Sampling Kernels on the GPU]]
    - [[#Deduplication and Relabeling|Deduplication and Relabeling]]
    - [[#Feature Gathering: Copy, Zero-Copy and Caches|Feature Gathering: Copy, Zero-Copy and Caches]]
    - [[#Multi-GPU: Partitioned Graphs and Feature Stores|Multi-GPU: Partitioned Graphs and Feature Stores]]
    - [[#Beyond Host Memory: Storage and Compression|Beyond Host Memory: Storage and Compression]]
    - [[#The Production Stack: PyG, cuGraph-PyG and WholeGraph|The Production Stack: PyG, cuGraph-PyG and WholeGraph]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Training a graph neural network on a big graph is usually limited by getting the data to the GPU, not by the model's math. Each mini-batch needs a sampled subgraph and the feature vectors of every node in it, and both are irregular gathers over data that is often larger than GPU memory.*

- **What it is.** The part of a GNN training loop that turns a batch of seed nodes into a ready-to-train mini-batch: **sample** each seed's multi-hop neighborhood, **deduplicate and relabel** the sampled nodes, **gather** their feature vectors, and hand the subgraph plus features to the model.
- **Why it dominates.** gSampler measured sampling alone at up to 96.2% of end-to-end training time, and 45.8% for GraphSAGE on ogbn-products even with DGL's GPU sampler ([gSampler, SOSP 2023](https://cdn.amazon.science/ed/4d/71e8885c4234a7f98b109674a6a0/gsampler-general-and-efficient-gpu-based-graph-sampling-for-graph-learning.pdf)). Feature gathering is the other half: features are typically most of the dataset (94.7% of the 1 TB IGB-Full graph, per [GIDS](https://www.vldb.org/pvldb/vol17/p1227-park.pdf)).
- **The GPU moves.** Sample on the GPU instead of CPU worker processes; let GPU threads read features straight out of pinned host memory (**zero-copy/UVA**) instead of a CPU gather plus `memcpy`; **cache** hot features in HBM; **partition** graph and features across NVLink-connected GPUs; and, past host memory, have GPU threads read SSDs directly.
- **The stack.** **PyG** defines `FeatureStore`/`GraphStore`/sampler interfaces; **cuGraph-PyG** implements them with GPU sampling; **WholeGraph** provides the distributed feature and graph storage underneath. DGL's **GraphBolt** is the other GPU pipeline.
- **Where it is now (Nov 2026).** cuGraph-PyG plus WholeGraph (in the `cugraph-gnn` repo) is NVIDIA's GNN path; cuGraph-DGL was removed in RAPIDS 25.08. NVIDIA's PyG 26.10 container (Nov 17, 2026) ships torch-geometric 2.9.0 and pyg-lib 0.10.0, while NVIDIA's DGL container list stops at 25.10. Research has moved to storage-backed loading, feature compression and avoiding feature exchange altogether.

## ***The Problem***
---
*A GNN layer combines each node's features with its neighbors' features. Train on mini-batches and you need the neighbors of the neighbors too, so a batch of 1,024 seeds can touch close to a million nodes, scattered randomly through a graph that may not fit on the GPU.*

| GPU assumption | What GNN data loading does instead | Consequence |
|---|---|---|
| The working set is known and dense | Each batch's subgraph is random, built fresh every step | No reuse across steps unless you cache by popularity |
| Data sits in HBM | Big graphs' features are tens of GB to TB; they sit in host memory, peer GPUs or SSD | Every feature row crosses PCIe, NVLink or the network ([[Roofline Model and Arithmetic Intensity|bandwidth-bound]]) |
| Reads are coalesced | Feature rows are fetched by random node ID; adjacency lists by random vertex | Gathers, not streams ([[Memory Coalescing]]) |
| Work per thread is even | Degrees follow a power law; a hub has millions of neighbors, most nodes a handful | The same load-balance problem as [[Graph Analytics on GPUs]] |
| The model is the expensive part | A 2- or 3-layer GraphSAGE does little math per node | The GPU waits on the loader; profiles show idle SMs between steps |

The classic failure mode is a CPU-side loader: several worker processes sample in C++, gather features into a contiguous buffer, and copy it to the GPU. With one GPU that can keep up; with eight GPUs the host's memory bandwidth and cores become the limit. Min et al. found the CPU-gather path 2.3 to 3.1× slower than DMA-based transfers and showed it gets worse as GPUs are added ([PyTorch-Direct, PVLDB 2020](https://ar5iv.labs.arxiv.org/html/2103.03330)).

## ***Foundations***
---
*Four ideas carry the rest of the note: why mini-batches need sampling, what a fan-out is, where each piece of data lives, and how to estimate the bytes a batch moves.*

### Mini-Batch Training and the Neighborhood Explosion

A message-passing GNN with $L$ layers computes each node's output from its $L$-hop neighborhood. Full-graph training keeps every node's activations for every layer in memory, which stops working once the graph has hundreds of millions of nodes. **Mini-batch training** picks a batch of **seed** (target) nodes and computes only what those seeds need.

The catch: without limits, the $L$-hop neighborhood of a few seeds in a power-law graph covers much of the graph. Two or three hops from a hub reaches millions of nodes.

### Fan-Out Sampling

**Neighbor sampling** (GraphSAGE-style) caps the neighborhood: at each hop, keep at most $f_\ell$ random neighbors per node. A fan-out list like `[15, 10, 5]` means 15 neighbors at hop 1, 10 per hop-1 node at hop 2, and 5 per hop-2 node at hop 3. Variants:

| Sampler | What it picks | Note |
|---|---|---|
| **Node-wise (neighbor) sampling** | Up to $f$ neighbors per frontier node, independently | The default in PyG `NeighborLoader`, DGL and cuGraph-PyG |
| **Biased / weighted** | Neighbors with probability proportional to an edge weight | cuGraph-PyG's `weight_attr` ([docs](https://docs.nvidia.com/cugraph/26.10/api_docs/api/cugraph-pyg/cugraph_pyg.loader.NeighborLoader/)) |
| **Temporal** | Only neighbors inside a time window, uniformly or the most recent | cuGraph-PyG's `temporal_strategy='uniform'` or `'last'` |
| **Layer-wise (LADIES and similar)** | A fixed number of nodes per layer, shared by the whole batch | Bounds growth to linear in depth; gSampler and GIDS evaluate it |
| **Random-walk (PinSAGE and similar)** | Neighbors by visit counts of short walks | DGL's `PinSAGESampler` runs on GPU ([DGL guide](https://www.dgl.ai/dgl_docs/guide/minibatch-gpu-sampling.html)) |

### Where the Bytes Live

A GNN dataset has two parts with very different access patterns:

| Part | Typical size | Access pattern | Usual home |
|---|---|---|---|
| **Topology** (CSR/CSC of edges) | A small fraction of the dataset (5.1% of IGB-Full) | Fine-grained: read a node's offset pair, then a few random entries of its adjacency list | GPU if it fits; else pinned host memory read by the GPU |
| **Features** (one vector per node) | Most of the dataset (94.7% of IGB-Full; "several kilobytes per vertex" in large workloads per [NVIDIA](https://developer.nvidia.com/blog/optimizing-memory-and-retrieval-for-graph-neural-networks-with-wholegraph-part-1)) | Row gather: whole rows of $d$ elements by random node ID | Host memory, a cache in HBM, peer GPUs, or SSD |
| **Labels, seeds** | Small | Streamed per batch | GPU |

Sizes from GIDS's IGB-Full: 269 million nodes, 4.0 billion edges, 1024-dimensional features, 1084 GB total ([PVLDB 2024](https://www.vldb.org/pvldb/vol17/p1227-park.pdf)). ogbn-papers100M has 111 million nodes with 128-dimensional features ([NVIDIA](https://developer.nvidia.com/blog/optimizing-memory-and-retrieval-for-graph-neural-networks-with-wholegraph-part-1)); in FP32 that is $111 \times 10^6 \times 128 \times 4 \approx 57$ GB of features alone.

### Measuring It: Bytes per Mini-Batch

An upper bound on the nodes a batch touches, for $B$ seeds and fan-outs $f_1, \dots, f_L$:

$$N_{\max} = B \left(1 + f_1 + f_1 f_2 + \dots + \prod_{\ell=1}^{L} f_\ell\right)$$

and the feature bytes it must move are about $N_{\text{unique}} \cdot d \cdot s$, where $d$ is the feature width and $s$ the bytes per element. In plain words: every hop multiplies the frontier by its fan-out, deduplication then removes repeats, and each surviving node costs one feature row.

**Worked example (a model, not a measurement).** $B = 1024$, fan-outs `[15, 10, 5]`, 128-dimensional FP32 features (512 B per row):

- $N_{\max} = 1024 \times (1 + 15 + 150 + 750) = 1024 \times 916 \approx 938{,}000$ nodes.
- Upper bound on bytes: $938{,}000 \times 512 \approx 480$ MB per batch. Deduplication cuts this, often a lot, on graphs with hubs.
- Over PCIe Gen4 x16 at roughly 25 GB/s achieved, 480 MB takes about 19 ms. From HBM3 at 3.35 TB/s (H100 SXM) it takes about 0.14 ms. A 3-layer GraphSAGE step on that batch can easily be under 19 ms, so where the features live decides the step time.

A feature cache in HBM with hit rate $h$ gives an effective bandwidth of

$$B_{\text{eff}} = \left(\frac{h}{B_{\text{HBM}}} + \frac{1-h}{B_{\text{PCIe}}}\right)^{-1}$$

With $h = 0.9$, $B_{\text{HBM}} = 3350$ GB/s and $B_{\text{PCIe}} = 25$ GB/s: $1 / (0.9/3350 + 0.1/25) \approx 234$ GB/s. Even a 90% hit rate leaves the 10% of misses taking about 94% of the time. This is why papers chase hit rate and why multi-GPU systems pool their caches over NVLink.

## ***How We Got Here***
---
*Loading moved from CPU worker processes to the GPU in stages: first sampling kernels, then zero-copy feature reads, then caches and multi-GPU partitioning, then storage and compression for graphs bigger than host memory.*

```mermaid
timeline
    title GNN data loading on GPUs
    2017 : GraphSAGE popularizes fan-out neighbor sampling (CPU loaders)
    2020 : PyTorch-Direct - GPU zero-copy feature gather from host memory (PVLDB)
         : PaGraph and similar - cache hot features in GPU memory
    2021 : NextDoor - transit-parallel GPU sampling (EuroSys)
         : DGL 0.7 GPU sampling (2021), then DGL 0.8 UVA sampling of pinned graphs (2022)
    2023 : DSP - partitioned graph and cache across NVLink GPUs (PPoPP)
         : Legion - NVLink-clique caches with a PCIe cost model (ATC)
         : gSampler - matrix-centric GPU sampling, up to 32.7x (SOSP)
    2024 : WholeGraph posts and DGL 2.1 GraphBolt on GPU
         : GIDS - GPU-initiated SSD reads (PVLDB) - F2CGT feature compression (PVLDB)
         : MLPerf Training v4.0 adds R-GAT on IGBH-Full (2.2 TB)
    2025 : cuGraph-DGL removed (RAPIDS 25.08) - PyG 2.0 paper reports 2-8x loading speedups
    2026 : NVIDIA PyG 26.10 container with torch-geometric 2.9 - Grappa avoids feature exchange (PVLDB)
```

| Year | Step | What it changed |
|---|---|---|
| 2020 | [PyTorch-Direct](https://ar5iv.labs.arxiv.org/html/2103.03330) (Min et al., PVLDB 14(1)) | GPU threads read sparse feature rows from host memory directly; aligned accesses reach 88–93% of block-copy bandwidth |
| 2021 | [NextDoor](https://ar5iv.labs.arxiv.org/html/2009.06693) (Jangda et al., EuroSys) | Group samples by their shared "transit" vertex so a warp reads one adjacency list; up to 4.75× faster GNN training |
| 2021–22 | [DGL GPU and UVA sampling](https://www.dgl.ai/dgl_docs/guide/minibatch-gpu-sampling.html) | Sampling kernels in a mainstream framework; UVA lets the GPU sample a graph too big for HBM |
| 2023 | [DSP](https://cdn.amazon.science/70/b4/c4efd54f44b695d62dd7f441fccb/dsp-efficient-gnn-training-with-multiple-gpus.pdf) (PPoPP) | Push sampling tasks to the GPU that owns the adjacency list; up to 26× overall |
| 2023 | [Legion](https://arxiv.org/pdf/2305.16588) (USENIX ATC) | One cache per NVLink clique, split between topology and features by a PCIe-traffic cost model |
| 2023 | [gSampler](https://cdn.amazon.science/ed/4d/71e8885c4234a7f98b109674a6a0/gsampler-general-and-efficient-gpu-based-graph-sampling-for-graph-learning.pdf) (SOSP) | Samplers written as sparse-matrix operators, fused and batched; 6.54× average over the best baseline |
| 2024 | [GIDS](https://www.vldb.org/pvldb/vol17/p1227-park.pdf) (PVLDB 17) | GPU threads read features straight from NVMe SSDs; up to 582× over DGL's mmap baseline |
| 2024 | [WholeGraph](https://developer.nvidia.com/blog/optimizing-memory-and-retrieval-for-graph-neural-networks-with-wholegraph-part-1), [GraphBolt](https://www.dgl.ai/release/2024/03/06/release.html) | Production multi-GPU feature stores and GPU pipelines in the two big frameworks |

## ***How It Works***
---
*A GPU loader is a pipeline of irregular kernels: sample hop by hop, compact and relabel, gather feature rows from wherever they live, and overlap all of it with the previous step's training.*

### The Loader Pipeline

```mermaid
flowchart LR
    S[Seed nodes for batch i] --> H1
    subgraph Sample["Sample (per hop, on GPU)"]
        H1[Hop 1: pick up to f1 neighbors] --> H2[Hop 2: up to f2 per node] --> H3[Hop 3: up to f3 per node]
    end
    H3 --> D[Deduplicate and relabel to local IDs]
    D --> G
    subgraph Gather["Gather features"]
        G{Where is the row?} -->|cache hit| C[HBM cache]
        G -->|peer GPU| P[NVLink read]
        G -->|miss| Hm[Pinned host memory via zero-copy]
        G -->|beyond host| SSD[NVMe via GPU-initiated I/O]
    end
    C & P & Hm & SSD --> M[Mini-batch: blocks + feature tensor]
    M --> T[Train step i-1 runs meanwhile]
```

Each stage runs on its own [[Streams, Events and Async Execution|CUDA stream]] so batch $i$'s sampling and gathering overlap batch $i-1$'s training. DGL's GraphBolt exposes this as `overlap_feature_fetch` and `overlap_graph_fetch`, which its release notes say can cut runtimes by up to 2× ([DGL 2.1](https://www.dgl.ai/release/2024/03/06/release.html)). DSP runs sampler, loader and trainer workers concurrently with producer-consumer queues of capacity 2 ([DSP](https://cdn.amazon.science/70/b4/c4efd54f44b695d62dd7f441fccb/dsp-efficient-gnn-training-with-multiple-gpus.pdf)).

### Sampling Kernels on the GPU

The core operation is "for each frontier node, pick $k$ distinct random neighbors from its CSR slice." A minimal one-thread-per-seed version using Floyd's algorithm:

```cuda
__global__ void sample_neighbors(const int64_t* row_ptr, const int32_t* col,
                                 const int32_t* seeds, int num_seeds, int k,
                                 uint64_t rng_seed, int32_t* out, int32_t* out_cnt) {
  int i = blockIdx.x * blockDim.x + threadIdx.x;
  if (i >= num_seeds) return;
  int v = seeds[i];
  int64_t beg = row_ptr[v];
  int deg = (int)(row_ptr[v + 1] - beg);
  int32_t* dst = out + (int64_t)i * k;
  if (deg <= k) {                          // small vertex: keep every neighbor
    for (int j = 0; j < deg; ++j) dst[j] = col[beg + j];
    out_cnt[i] = deg; return;
  }
  curandStatePhilox4_32_10_t rng;
  curand_init(rng_seed, i, 0, &rng);       // independent counter-based stream per seed
  int pick[32]; int n = 0;                 // assumes k <= 32
  for (int j = deg - k; j < deg; ++j) {    // Floyd: k distinct positions in [0, deg)
    int t = curand(&rng) % (j + 1);
    bool dup = false;
    for (int q = 0; q < n; ++q) dup |= (pick[q] == t);
    pick[n++] = dup ? j : t;
  }
  for (int q = 0; q < k; ++q) dst[q] = col[beg + pick[q]];
  out_cnt[i] = k;
}
```

Line by line, in plain words:

- `row_ptr[v]` and `row_ptr[v+1]` bound node `v`'s neighbor list in `col`, as in [[Sparse Linear Algebra on GPUs|CSR]]; their difference is the degree.
- If the node has $k$ or fewer neighbors, take them all. With fan-outs around 10, this is most nodes in a power-law graph.
- `curand_init(rng_seed, i, 0, ...)` gives each seed its own Philox stream, so results do not depend on thread scheduling ([[Random Number Generation on GPUs]]).
- **Floyd's algorithm** picks $k$ distinct positions out of `deg` in exactly $k$ draws: for each $j$ from `deg-k` to `deg-1`, draw $t \in [0, j]$; if $t$ was already chosen, take $j$ instead. No retries, no bitmap over the whole adjacency list.
- The final loop gathers the chosen neighbor IDs. `% (j+1)` has a tiny modulo bias; production code uses a bias-free bounded draw.

What this sketch gets wrong at scale is load balance and access pattern: one thread per seed serializes hubs, and threads in a warp read unrelated adjacency lists. Production samplers fix that the way [[Graph Analytics on GPUs]] does:

- **NextDoor's transit-parallelism** groups all samples that expand the same transit vertex, so their threads read one adjacency list together (coalesced, cacheable). It picks a kernel by work size: **sub-warp** for fewer than 32 neighbors (neighbors in registers, read with warp shuffles), **thread block** for 32 to 1,024 (neighbors in [[Shared Memory and Bank Conflicts|shared memory]]), and **grid** above 1,024 ([NextDoor](https://ar5iv.labs.arxiv.org/html/2009.06693)). See [[Warp Divergence and Warp-Level Primitives]].
- **gSampler** writes sampling as sparse-matrix operations in four steps, **Extract, Compute, Select, Finalize** (for example `A[:, frontiers]` to extract columns), then fuses Extract with Select, picks CSR/CSC/COO per operator, and samples several mini-batches at once ("super-batching") within a memory budget. It reports 1.14–32.7× (6.54× average) over the best baseline and 30.0% less DGL training time for GraphSAGE ([gSampler](https://cdn.amazon.science/ed/4d/71e8885c4234a7f98b109674a6a0/gsampler-general-and-efficient-gpu-based-graph-sampling-for-graph-learning.pdf)). The same matrix view is GraphBLAS's ([[Graph Analytics on GPUs]]).
- **Sampling a graph that is not in HBM.** DGL's UVA mode (since 0.8) pins the CSR in host memory and lets sampling kernels read it over PCIe with zero-copy loads, which suits the small, scattered reads sampling makes ([DGL guide](https://www.dgl.ai/dgl_docs/guide/minibatch-gpu-sampling.html), [[Unified Memory]]).

### Deduplication and Relabeling

After each hop the sampled neighbor IDs contain repeats (two seeds share a neighbor) and are global IDs in the hundreds of millions. Before the next hop and before gathering, the loader:

1. **Deduplicates** the frontier, by sorting or by inserting into a GPU hash table ([[Sorting and Hashing on GPUs]]).
2. **Relabels** surviving nodes to dense local IDs $0..N-1$ with a prefix sum over "is new" flags ([[Parallel Reduction and Scan]]), and rewrites the sampled edges in local IDs.
3. Emits per-layer bipartite **blocks** (message-flow graphs) that the GNN layers consume, plus the list of global IDs to gather.

This step is easy to overlook and not free: it is a hash or sort over up to $N_{\max}$ IDs per hop, and its output order decides how coalesced the feature gather is.

### Feature Gathering: Copy, Zero-Copy and Caches

Three ways to get $N$ feature rows to the GPU:

| Method | How | Good | Bad |
|---|---|---|---|
| **CPU gather + DMA** | CPU workers copy rows into a contiguous pinned buffer; one `cudaMemcpyAsync` | Simple; full PCIe efficiency for the copy | CPU memory bandwidth and cores become the limit with several GPUs |
| **Zero-copy (UVA)** | Features pinned and mapped into the GPU address space; a gather kernel reads rows directly | No CPU work; scales with GPUs | Misaligned rows waste PCIe requests unless the kernel aligns them |
| **GPU cache + fallback** | Hot rows stored in HBM; misses served by zero-copy | Most rows at HBM speed | Hit rate decides everything (see the formula above) |

PyTorch-Direct showed the alignment issue concretely: a 480-byte row split across 128-byte cache lines makes a warp issue 8 PCIe requests; shifting each warp's accesses to a 128-byte boundary cuts it to 5, lifting misaligned cases from 78–82% to 88–93% of block-transfer bandwidth. Optimized zero-copy was 16–44% faster than DMA on one GPU and 65–92% faster on two ([Min et al.](https://ar5iv.labs.arxiv.org/html/2103.03330)). The same coalescing rules apply as in any gather ([[Memory Coalescing]]).

**What to cache.** Systems rank nodes by expected access frequency: degree, a pre-sampling pass that counts hits (Legion), or weighted reverse PageRank (GIDS's CPU buffer). Legion caches **both** topology and features for hot vertices and splits HBM between them by searching a cost model of total PCIe traffic in 1% steps ([Legion](https://arxiv.org/pdf/2305.16588)). DGL's GraphBolt offers `GPUCachedFeature` for the same purpose ([DGL 2.1](https://www.dgl.ai/release/2024/03/06/release.html)).

### Multi-GPU: Partitioned Graphs and Feature Stores

With 8 GPUs, replicating a cache on each wastes 7/8 of the capacity. The multi-GPU designs pool it:

- **Partitioned cache over NVLink.** DSP partitions topology with METIS (one patch per GPU) and spreads hot features across GPUs without replication; cold features stay in host memory via UVA. Its **Collective Sampling Primitive** sends each sampling task to the GPU that owns the node's adjacency list (shuffle, sample, reshuffle with NCCL all-to-all) instead of pulling adjacency lists across ([DSP](https://cdn.amazon.science/70/b4/c4efd54f44b695d62dd7f441fccb/dsp-efficient-gnn-training-with-multiple-gpus.pdf), [[Multi-GPU Communication - NVLink and NCCL]], [[Distributed GPU Shuffles]]).
- **One cache per NVLink clique.** Legion detects cliques from the topology matrix (for example two cliques of four on a DGX-V100), partitions the graph per clique, and hash-partitions training vertices within it, so no cache is duplicated inside a clique. It reports 3.78–5.69× over DGL's UVA path on DGX-V100 and handles a 1-billion-vertex, 42.5-billion-edge graph with 512 GB of features ([Legion](https://arxiv.org/pdf/2305.16588)).
- **WholeGraph's WholeMemory.** A tensor-like allocation spread over GPUs in three address modes: **continuous** (all GPUs' pieces mapped into one address space, one pointer plus offset), **chunked** (one pointer per GPU, caller computes chunk and local offset) and **distributed** (remote memory not mapped, accessed through WholeMemory functions; works across nodes). Storage can be GPU memory or pinned host memory; remote reads use NVLink peer access or bulk NCCL transfers. `WholeMemoryEmbedding.gather(indices)` returns rows as a PyTorch tensor, with optional caching and sparse optimizers that update only touched rows ([NVIDIA, Mar 2024](https://developer.nvidia.com/blog/optimizing-memory-and-retrieval-for-graph-neural-networks-with-wholegraph-part-1); [WholeGraph docs](https://docs.nvidia.com/cugraph/latest/wholegraph/basics/wholegraph_intro/)).

### Beyond Host Memory: Storage and Compression

When features exceed host memory (IGBH-Full is 2.77 TB), two directions:

- **GPU-initiated storage reads.** GIDS builds on BaM so GPU threads submit NVMe reads themselves, hiding SSD latency with thread parallelism instead of OS page faults ([[GPUDirect RDMA and Storage]]). Its tricks: a **storage access accumulator** that lets sampling run ahead until enough requests are queued to saturate the SSDs, a **constant CPU buffer** of hot features (by weighted reverse PageRank) that pushes effective bandwidth past one SSD's limit, and **window buffering** that looks ahead 8 mini-batches so cache lines needed soon are not evicted (2.19× higher hit ratio). The graph structure, about 5% of the data, stays pinned in host memory for UVA sampling. Results on one A100: up to 582× over DGL's mmap loader on Samsung 980 Pro SSDs and 1.3–3.1× over plain BaM ([GIDS](https://www.vldb.org/pvldb/vol17/p1227-park.pdf)).
- **Compressing features.** F²CGT quantizes features in two levels: log-uniform scalar quantization for seed nodes (to protect accuracy) and cosine-similarity vector quantization for the rest (aggregation hides their error), up to 128× compression with under 1% accuracy loss. Decompression is fused into the [[GNN Message-Passing Kernels|aggregation kernel]], which frees memory for a larger cache; the compressed graph is small enough to replicate on every machine. It reports 1.23–2.56× over DGL, DUCATI and Legion on 8 GPUs and 3.58–71.46× on up to 32 GPUs ([F²CGT, PVLDB 2024](https://www.vldb.org/pvldb/vol17/p2854-gong.pdf); see [[GPU Data Compression]] and [[Low-Precision Formats - FP8, FP4 and MX]]).

### The Production Stack: PyG, cuGraph-PyG and WholeGraph

PyG 2.x splits loading into three pluggable parts: a **feature store** (only needs a `get`), a **graph store**, and a **sampler**. The loader passes seeds to the sampler, which samples from the graph store; the loader then fetches features from the feature store and assembles the mini-batch ([PyG 2.0, KDD 2025 workshop](https://ar5iv.labs.arxiv.org/html/2507.16991)). That is what lets a GPU backend slot in without changing the training loop:

```python
from torch_geometric.loader import NeighborLoader

loader = NeighborLoader(
    data,                      # Data/HeteroData, or (feature_store, graph_store)
    num_neighbors=[15, 10, 5], # fan-out per hop
    batch_size=1024,           # seeds per mini-batch
    input_nodes=train_idx,     # which nodes are seeds
)
for batch in loader:
    out = model(batch.x, batch.edge_index)[:batch.batch_size]
```

- `num_neighbors` is the fan-out list from [[#Fan-Out Sampling|Fan-Out Sampling]]; `batch_size` is $B$.
- Each `batch` is the relabeled subgraph; its first `batch_size` nodes are the seeds, so the loss is taken on those rows only.
- **cuGraph-PyG** provides duck-typed `NeighborLoader`, `LinkNeighborLoader`, `NodeLoader` and `LinkLoader` with the same arguments, where `data` can be a `(FeatureStore, GraphStore)` tuple and sampling runs on the GPU through cuGraph/pylibcugraph. Its loader adds `weight_attr` for biased sampling, temporal strategies, `compression` for samples written to disk, and `local_seeds_per_call` to bound sampling memory; `subgraph_type` only supports `'directional'` ([cuGraph-PyG 26.10 docs](https://docs.nvidia.com/cugraph/26.10/api_docs/api/cugraph-pyg/cugraph_pyg.loader.NeighborLoader/), [data loaders](https://docs.nvidia.com/cugraph/26.10/api_docs/cugraph-pyg/data_loaders/)).
- **WholeGraph** (`pylibwholegraph` over native `libwholegraph`) supplies the distributed feature and graph storage cuGraph-PyG can use, plus weighted and unweighted sampling without replacement over WholeMemory-backed CSR ([WholeGraph docs](https://docs.nvidia.com/cugraph/latest/wholegraph/basics/wholegraph_intro/)).
- **DGL GraphBolt** is the parallel design on the DGL side: nearly all stages on GPU (except sampling with replacement), pinned-in-place or fully-on-GPU graph and features, GPU feature cache, and overlap on side streams. DGL 2.1 reported up to 4.2× for single-GPU node classification over its CPU path and 2.31× on 8 GPUs for ogbn-papers100M over legacy DGL ([DGL 2.1, Mar 2024](https://www.dgl.ai/release/2024/03/06/release.html)).

## ***Where It Is Now***
---
*As of late November 2026, NVIDIA's GNN loading path is PyG plus cuGraph-PyG plus WholeGraph; DGL's GPU path has lost NVIDIA's packaging; and the frontier research is about graphs bigger than one machine's memory.*

| Item | Status (Nov 2026) | Source |
|---|---|---|
| cuGraph GNN stack | `cugraph-gnn` repo holds cuGraph-PyG and WholeGraph; cuGraph-DGL "removed in release 25.08", with no further DGL work planned | [cugraph-gnn README](https://github.com/rapidsai/cugraph-gnn) |
| cuGraph-PyG API | 26.10 docs list `NeighborLoader`, `LinkNeighborLoader` and distributed sampler classes; `weight_attr`, temporal `'uniform'`/`'last'` | [26.10 docs](https://docs.nvidia.com/cugraph/26.10/api_docs/api/cugraph-pyg/cugraph_pyg.loader.NeighborLoader/) |
| NVIDIA PyG container | 26.10 (Nov 17, 2026): torch-geometric 2.9.0, pyg-lib 0.10.0; focus on GNN+LLM workloads; Rubin support since 26.09 | [PyG 26.10 notes](https://docs.nvidia.com/deeplearning/frameworks/pyg-release-notes/rel-26-10.html) |
| PyG 2.8 | `torch-cluster` and `torch-spline-conv` deprecated in favor of pyg-lib; native distributed examples removed; points users to `cugraph-gnn` examples | [PyG 2.8 release](https://newreleases.io/project/github/pyg-team/pytorch_geometric/release/2.8.0) |
| NVIDIA DGL container | Release list ends at 25.10 (page updated Apr 29, 2026); no 26.xx entries. That DGL packaging has stopped is an inference, not an announcement | [DGL release notes](https://docs.nvidia.com/deeplearning/frameworks/dgl-release-notes/) |
| PyG + cuGraph speedups | 2–8× data loading speedups "with minimal code changes", near-linear GPU scaling (authors' claim) | [PyG 2.0 paper](https://ar5iv.labs.arxiv.org/html/2507.16991) |
| MLPerf GNN benchmark | R-GAT on IGBH-Full (547M nodes, 5.8B edges, about 2.2 TB) added in Training v4.0 (Jun 2024): 1.1 min on 512 H100s. v5.0: 0.84 min at scale; 8 GPUs 4.97 min on Blackwell vs 11.18 min on H100. NVIDIA's v6.0 posts (Jun 2026) do not list R-GAT | [MLCommons release](https://www.businesswire.com/news/home/20240612941727/en), [v4.0](https://developer.nvidia.com/blog/nvidia-sets-new-generative-ai-performance-and-scale-records-in-mlperf-training-v4-0), [v5.0](https://developer.nvidia.com/blog/nvidia-blackwell-delivers-up-to-2-6x-higher-performance-in-mlperf-training-v5-0/), [v6.0](https://developer.nvidia.com/blog/nvidia-blackwell-tops-mlperf-training-6-0-with-industry-leading-scale-and-performance) |
| Research direction | Grappa (PVLDB 19, 2026) trains partitions in isolation and syncs only gradients, so no features cross partitions; about 4× faster on average (up to 13×) and one epoch of a 1.1-trillion-edge graph on one V100 machine | [Grappa](https://arxiv.org/pdf/2602.01872.pdf) |

Trends worth naming:

- **Less custom loader code.** Framework interfaces (PyG's stores, GraphBolt's pipeline) absorbed what DSP, Legion and PyTorch-Direct showed, so most users now get GPU sampling and zero-copy gathers by choosing a backend.
- **The bottleneck moved to capacity.** Single-node loaders are good enough on graphs that fit in host memory; the open work is TB-scale features (storage, compression) and multi-node feature exchange.
- **MLPerf's GNN step got short.** At under a minute at scale in v5.0, R-GAT's time is dominated by per-step overheads, and NVIDIA's v5.0 tuning was CUDA Graph scope and fusing small copies into one Triton kernel ([v5.0](https://developer.nvidia.com/blog/nvidia-blackwell-delivers-up-to-2-6x-higher-performance-in-mlperf-training-v5-0/); [[CUDA Graphs]]).

## ***Trade-offs & Open Problems***
---
*Every choice trades memory capacity, bandwidth and statistical quality against each other, and the right point depends on the graph's size relative to HBM, host memory and SSD.*

- **Sampling quality vs speed.** Smaller fan-outs and layer-wise samplers move fewer bytes but add variance; isolated-partition training (Grappa) needs a correction to stay unbiased. Systems papers report time per epoch; fewer report time to target accuracy.
- **Graph on GPU vs pinned host.** Topology in HBM samples fastest but steals space from the feature cache. Legion's cost model and gSampler's memory budget are two answers; there is no default rule.
- **Cache policy is static.** Most caches are filled once from degree or pre-sampling counts. Access frequencies under neighbor sampling are skewed but shift with training-set order; adaptive GPU caches remain research.
- **Determinism.** Sampling uses RNG and hash-based dedup; with counter-based RNG per seed the sampled set can be reproducible, but atomics in compaction can still reorder rows ([[Deterministic and Batch-Invariant Kernels]]).
- **Multi-node.** NVLink pools caches inside a node or NVL72 rack; across nodes, feature fetches go over the network and dominate. Replicating compressed features (F²CGT) or avoiding exchange (Grappa) are the current escapes.
- **Superchips are untested ground in this literature.** The papers above measure PCIe-attached GPUs. On [[Coherent CPU-GPU Superchips|Grace Hopper and Grace Blackwell]], zero-copy reads of host-resident features run over NVLink-C2C instead of PCIe, which changes the cache-vs-host balance in the $B_{\text{eff}}$ formula; published GNN loader measurements on these systems are scarce.
- **Ecosystem churn.** cuGraph-DGL ([README](https://github.com/rapidsai/cugraph-gnn)), cugraph-ops ([RSN 41](https://docs.rapids.ai/notices/rsn0041/)) and PyG's own distributed examples (PyG 2.8) have been removed; code written against them needs porting. DGL's future packaging on NVIDIA's side is unclear.
- **CUDA-first.** cuGraph-PyG and WholeGraph are CUDA-only; DGL and PyG run on [[ROCm and HIP]], but the multi-GPU feature-store pieces have no AMD equivalent of the same maturity.

## ***Resources***
---
*Start with gSampler for why sampling costs so much and how to write it as matrix operators, PyTorch-Direct for zero-copy gathers, Legion and DSP for multi-GPU caches, and GIDS for storage. The WholeGraph post and the cuGraph-PyG docs are what you would actually use.*

**Papers**
- [Accelerating Graph Sampling for Graph Machine Learning using GPUs (NextDoor)](https://arxiv.org/abs/2009.06693): Jangda et al., EuroSys 2021. Transit-parallel sampling, sub-warp/block/grid kernels.
- [gSampler: General and Efficient GPU-based Graph Sampling for Graph Learning](https://cdn.amazon.science/ed/4d/71e8885c4234a7f98b109674a6a0/gsampler-general-and-efficient-gpu-based-graph-sampling-for-graph-learning.pdf): SOSP 2023. Extract-Compute-Select-Finalize, fusion, super-batching; sampling's share of training time.
- [Large Graph Convolutional Network Training with GPU-Oriented Data Communication Architecture (PyTorch-Direct)](https://ar5iv.labs.arxiv.org/html/2103.03330): Min et al., PVLDB 14(1). Zero-copy feature gathers and alignment.
- [DSP: Efficient GNN Training with Multiple GPUs](https://cdn.amazon.science/70/b4/c4efd54f44b695d62dd7f441fccb/dsp-efficient-gnn-training-with-multiple-gpus.pdf): PPoPP 2023. Collective sampling and partitioned caches.
- [Legion](https://arxiv.org/pdf/2305.16588): USENIX ATC 2023. NVLink-clique caches with a PCIe-traffic cost model.
- [GIDS: Accelerating Sampling and Aggregation Operations in GNN Frameworks with GPU Initiated Direct Storage Accesses](https://www.vldb.org/pvldb/vol17/p1227-park.pdf): Park et al., PVLDB 17, 2024.
- [F²CGT: Two-level Feature Compression](https://www.vldb.org/pvldb/vol17/p2854-gong.pdf): Ma et al., PVLDB 17(11), 2024.
- [Grappa: Gradient-Only Communication for Scalable GNN Training](https://arxiv.org/pdf/2602.01872.pdf): Xu, Siebenbrunner and Bindschaedler, PVLDB 19(1), 2026.
- [PyG 2.0: Scalable Learning on Real World Graphs](https://ar5iv.labs.arxiv.org/html/2507.16991): Fey et al., KDD 2025 workshop. Feature/graph store design and cuGraph integration.

**Docs and posts**
- [Optimizing Memory and Retrieval for Graph Neural Networks with WholeGraph, Part 1](https://developer.nvidia.com/blog/optimizing-memory-and-retrieval-for-graph-neural-networks-with-wholegraph-part-1): Dongxu Yang, NVIDIA, Mar 2024.
- [WholeGraph overview](https://docs.nvidia.com/cugraph/latest/wholegraph/basics/wholegraph_intro/) and [cuGraph-PyG NeighborLoader (26.10)](https://docs.nvidia.com/cugraph/26.10/api_docs/api/cugraph-pyg/cugraph_pyg.loader.NeighborLoader/).
- [cugraph-gnn on GitHub](https://github.com/rapidsai/cugraph-gnn): current home of cuGraph-PyG and WholeGraph, with maintained examples.
- [DGL: Using GPU for Neighborhood Sampling](https://www.dgl.ai/dgl_docs/guide/minibatch-gpu-sampling.html) and [DGL 2.1 release (GraphBolt on GPU)](https://www.dgl.ai/release/2024/03/06/release.html).
- [NVIDIA PyG 26.10 release notes](https://docs.nvidia.com/deeplearning/frameworks/pyg-release-notes/rel-26-10.html).

## ***Related Notes***
---
*The graph kernels underneath, the memory paths features travel, and the multi-GPU plumbing that pools caches.*

- [[Graph Analytics on GPUs]] — CSR, frontiers and degree-based load balancing; sampling is a bounded frontier expansion.
- [[Sparse Linear Algebra on GPUs]] — The CSR format and the matrix view gSampler builds on.
- [[Random Number Generation on GPUs]] — Counter-based Philox streams per seed for reproducible sampling.
- [[Sorting and Hashing on GPUs]] — Deduplicating sampled IDs.
- [[Parallel Reduction and Scan]] — Relabeling and compaction with prefix sums.
- [[Warp Divergence and Warp-Level Primitives]] — Why one thread per seed stalls warps; sub-warp kernels with shuffles.
- [[Memory Coalescing]] — Feature gathers are row gathers; alignment matters over PCIe too.
- [[Unified Memory]] — Pinned, mapped host memory and UVA zero-copy access.
- [[GPUDirect RDMA and Storage]] — Direct SSD and network paths behind storage-backed loaders.
- [[Multi-GPU Communication - NVLink and NCCL]] — NVLink peer reads and all-to-all for partitioned stores.
- [[Distributed GPU Shuffles]] — The shuffle-sample-reshuffle pattern in collective sampling.
- [[Coherent CPU-GPU Superchips]] — NVLink-C2C changes the cost of host-resident features.
- [[Streams, Events and Async Execution]] — Overlapping sampling, gathering and training.
- [[CUDA Graphs]] — Cutting per-step launch overhead once loading is fast.
- [[GPU Data Compression]] — Compressed features as a way to fit and move more.
- [[Low-Precision Formats - FP8, FP4 and MX]] — Quantized feature storage.
- [[GPU Databases and Dataframes]] — cuDF edge lists and the RAPIDS stack around cuGraph.
- [[Approximate Nearest Neighbor Search on GPUs]] — Another gather-dominated workload over large embedding tables.
- [[Roofline Model and Arithmetic Intensity]] — Why a GNN step is bandwidth-bound.
- [[Dynamic and Streaming Graphs on GPUs]] — Graphs that change between batches; streaming temporal GNN serving recomputes only nodes near new edges.
- [[Streaming Temporal GNN Serving]] — Serving TGN and TGAT on a live edge stream; uses temporal sampling at inference time.
- [[GNN Message-Passing Kernels]] — The SpMM and SDDMM kernels that consume each sampled mini-batch.
- [[Embedding Tables and Recommender Data Loading on GPUs]] — The dense-ID cousin: sharded recommender embedding tables, HBM caches and GPU hash tables.
