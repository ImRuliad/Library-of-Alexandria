---
tags:
  - gpu-programming
  - libraries
  - cuda
  - recommender-systems
  - dlrm
  - embedding-tables
  - torchrec
  - fbgemm
  - hugectr
  - hierarchicalkv
  - data-loading
status: complete
sources:
  - https://arxiv.org/abs/1906.00091
  - https://ar5iv.labs.arxiv.org/html/1906.00091
  - https://ar5iv.labs.arxiv.org/html/2104.05158
  - https://ar5iv.labs.arxiv.org/html/2108.09373
  - https://arxiv.org/pdf/2210.08803
  - https://arxiv.org/html/2603.17168
  - https://github.com/nvidia-merlin/hierarchicalkv
  - https://www.github.com/NVIDIA-Merlin/HugeCTR/blob/main/release_notes.md
  - https://docs.pytorch.org/torchrec/_sources/concepts.rst.txt
  - https://pytorch.org/torchrec/torchrec.distributed.html
  - https://pytorch.org/blog/torchrec-fbgemm-1/
  - https://docs.pytorch.org/FBGEMM/_modules/fbgemm_gpu/split_table_batched_embeddings_ops_training.html
  - https://arxiv.org/html/2602.17050v1
  - https://ar5iv.labs.arxiv.org/html/2209.07663
  - https://ipads.se.sjtu.edu.cn/zh/publications/SongSOSP23.pdf
  - https://developer.nvidia.com/blog/breaking-mlperf-training-records-with-nvidia-h100-gpus
  - https://developer.nvidia.com/blog/nvidia-blackwell-tops-mlperf-training-6-0-with-industry-leading-scale-and-performance
  - https://developer.nvidia.com/blog/?p=125323
  - https://mlcommons.org/?p=3663
  - https://rocm.docs.amd.com/projects/primus/en/latest/04-technical-guides/recommendation/dlrm_v4/benchmark.html
  - https://www.amd.com/en/blogs/2026/amd-advances-ai-training-across-more-workloads-in-mlperf-training.html
  - https://developer.nvidia.com/blog/how-generative-recommenders-are-redefining-recsys-at-scale/
  - https://www.nvidia.com/en-us/data-center/h100/
  - https://mlcommons.org/2026/11/mlperf-training-v6-1-insights/
  - https://pytorch.org/torchrec/torchrec.distributed.planner.html
created: 2026-12-10
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What an Embedding Table Is|What an Embedding Table Is]]
    - [[#The DLRM Shape|The DLRM Shape]]
    - [[#Sizing It: Bytes, Not FLOPs|Sizing It: Bytes, Not FLOPs]]
    - [[#Skew Is the Lever|Skew Is the Lever]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Training Step End to End|The Training Step End to End]]
    - [[#The Lookup Kernel: EmbeddingBag and TBE|The Lookup Kernel: EmbeddingBag and TBE]]
    - [[#Sharding Tables Across GPUs|Sharding Tables Across GPUs]]
    - [[#When Tables Outgrow HBM: Caches, UVM and Tiers|When Tables Outgrow HBM: Caches, UVM and Tiers]]
    - [[#Dynamic Tables: GPU Hash Tables With Eviction|Dynamic Tables: GPU Hash Tables With Eviction]]
    - [[#Feeding the Trainer: Data Ingestion and Pipelining|Feeding the Trainer: Data Ingestion and Pipelining]]
    - [[#The Library Map|The Library Map]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Recommender models are mostly giant lookup tables: billions of rows, one per user, item or other ID, read a few hundred rows at a time per example. On GPUs the job is a memory and communication problem (where the rows live, how they are gathered, how the vectors cross GPUs) far more than a math problem.*

- **What it is.** A deep learning recommendation model (DLRM) turns each categorical feature (user ID, item ID, country, ...) into a dense vector by looking it up in an **embedding table**, pools the vectors per feature, mixes them with dense features in small MLPs, and predicts a click or a rating ([Naumov et al., 2019](https://arxiv.org/abs/1906.00091)). "Embeddings contribute the majority of the parameters" ([DLRM paper](https://ar5iv.labs.arxiv.org/html/1906.00091)).
- **Why it is hard on GPUs.** Pooling does about one add per element read, so it sits hundreds of times below the [[Roofline Model and Arithmetic Intensity|roofline]] ridge. Tables are tens of GB to tens of TB, so they do not fit one GPU, and IDs are random, so reads are gathers.
- **The GPU moves.** Fuse all of a GPU's table lookups and the sparse optimizer into a couple of kernels (**TBE**, table-batched embedding); **shard** tables across GPUs (table-, row-, column-wise) and exchange inputs and pooled vectors with **all-to-all**; put cold rows in host memory or SSD behind an HBM **cache**; and use **GPU hash tables with eviction** when the ID space is unbounded.
- **The stack.** Meta's **TorchRec** + **FBGEMM-GPU** (the PyTorch path); NVIDIA Merlin's **HugeCTR** and its successor pieces **HierarchicalKV** (a GPU hash table with cache semantics) and **DynamicEmb** (a TorchRec backend built on it).
- **Where it is now (Dec 2026).** The field is moving from DLRM-style click models to **generative recommenders** (HSTU, sequence models). MLPerf Training v6.1 (Nov 2026) retired DLRM-dcnv2 after seven rounds and replaced it with **DLRMv4**, an HSTU ranker on the Yambda-5b dataset ([MLCommons, Nov 2026](https://mlcommons.org/2026/11/mlperf-training-v6-1-insights/)). HugeCTR deprecated its inference parameter server and embedding cache in v25.03; NVIDIA's new work lands in DynamicEmb, nv-embedding-cache and recsys-examples ([NVIDIA, Aug 2026](https://developer.nvidia.com/blog/how-generative-recommenders-are-redefining-recsys-at-scale/)).

## ***The Problem***
---
*A recommender has to remember something about every user and every item it has ever seen, and it learns those memories by gradient descent. That makes its parameters huge, sparse and unevenly used, which breaks the usual GPU assumptions.*

| GPU assumption | What embedding tables do instead | Consequence |
|---|---|---|
| Parameters fit in HBM | Production tables reach many TB; Meta's 12-trillion-parameter model-F needed 96 TB before compression, 24 TB after ([Mudigere et al., ISCA 2022](https://ar5iv.labs.arxiv.org/html/2104.05158)) | Tables are sharded across many GPUs and spill to host memory or SSD |
| Math dominates | Pooling a bag of rows is a sum: ~0.5 FLOP per byte in FP16 | Bandwidth-bound, like a [[Parallel Reduction and Scan|reduction]] over gathered data |
| Access is regular | Rows are fetched by random ID; a bag holds 1 to ~100 IDs | Gathers, not streams ([[Memory Coalescing]] applies within a row, not across rows) |
| Every parameter gets a gradient each step | Only rows touched by the batch get gradients | Sparse updates; the optimizer has to be fused into the lookup's backward |
| Data parallelism is the default | Replicating a TB table on every GPU is impossible | Mixed parallelism: model-parallel tables, data-parallel MLPs, with all-to-all between ([DLRM paper](https://ar5iv.labs.arxiv.org/html/1906.00091)) |
| The ID space is fixed | New users and items appear every minute; old ones go stale | Hashing (with collisions) or dynamic hash tables with eviction ([Monolith](https://ar5iv.labs.arxiv.org/html/2209.07663)) |
| The input pipeline is cheap | Meta found storage and online preprocessing "can already consume more power than the actual GPU trainers themselves" ([Zhao et al., ISCA 2022](https://ar5iv.labs.arxiv.org/html/2108.09373)) | Data loading is a system in its own right |

## ***Foundations***
---
*Four ideas carry the rest of the note: a table lookup is a sparse matrix product, DLRM mixes two kinds of parallelism, the cost is counted in bytes, and skew in which IDs are popular is what makes caching work.*

### What an Embedding Table Is

An embedding table for one categorical feature is a matrix $W \in \mathbb{R}^{N \times D}$: $N$ rows (one per possible ID, or per hash bucket) of $D$ numbers each. For one example the feature is a **bag** of IDs (a user's last 20 clicked items, say), and the layer outputs the **pooled** vector

$$
e = \sum_{i \in \text{bag}} w_i \, W[\text{id}_i,:]
$$

where $w_i$ is an optional per-ID weight (1 for a plain sum). In plain words: fetch each ID's row and add them up. A single-ID feature ("one-hot") is just a row read; a multi-ID feature ("multi-hot") is a gather plus a sum. Mathematically this is a sparse-times-dense matrix product (the bag is a sparse row with a few ones), which is why [[Sparse Linear Algebra on GPUs]] is a cousin, but in practice nobody builds the sparse matrix: the operator is called `EmbeddingBag` in PyTorch and was `SparseLengthsSum` in Caffe2 ([DLRM paper](https://ar5iv.labs.arxiv.org/html/1906.00091)).

The input format that goes with it is **jagged**: one flat array of all IDs for a batch, plus an **offsets** array saying where each bag starts. TorchRec's `KeyedJaggedTensor` stores several features that way in one object ([TorchRec concepts](https://docs.pytorch.org/torchrec/_sources/concepts.rst.txt)).

The LLM cousin is the token embedding table ([[Tokenization and Embeddings]]): same lookup, but with a vocabulary of ~10⁵ rows it is small. Recommender tables have 10⁶ to 10⁹ rows per feature and dozens to hundreds of features.

### The DLRM Shape

```mermaid
flowchart LR
    subgraph Sparse["Model parallel (sharded)"]
        IDS["Categorical IDs<br/>(jagged)"] --> EMB["Embedding lookups<br/>+ pooling"]
    end
    subgraph Dense["Data parallel (replicated)"]
        DF["Dense features"] --> BOT["Bottom MLP"]
        INT["Feature interaction<br/>(dot products or DCNv2 cross layers)"]
        TOP["Top MLP + sigmoid"]
    end
    EMB -- "all-to-all" --> INT
    BOT --> INT
    INT --> TOP --> P["Click probability"]
```

Continuous features go through a "bottom" MLP; categorical features go through embedding tables; the model forms pairwise dot products among all the vectors, concatenates them with the dense vector and runs a "top" MLP ([DLRM paper](https://ar5iv.labs.arxiv.org/html/1906.00091)). DLRM-DCNv2 (the MLPerf model from 2023 to mid-2026) swaps the dot products for DCN-v2 cross layers ([NVIDIA, Jun 2023](https://developer.nvidia.com/blog/breaking-mlperf-training-records-with-nvidia-h100-gpus)).

The paper's key systems observation: tables are **model-parallel** (each lives on some GPUs) while MLPs are **data-parallel**, so a personalized all-to-all must move each pooled vector from the GPU that owns the table to the GPU that owns the example. "Combined model and data parallelism is a unique requirement of DLRM" ([DLRM paper](https://ar5iv.labs.arxiv.org/html/1906.00091)). That all-to-all is the same pattern as expert dispatch in [[Mixture of Experts]] ([[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]]).

### Sizing It: Bytes, Not FLOPs

Take the MLPerf DLRMv2 shape as MLCommons describes it: 26 tables, 200M rows in total, $D = 128$, 214 lookups per example, about 50 GB in FP16 ([MLCommons, Feb 2026](https://mlcommons.org/?p=3663)).

**Worked example 1: does it fit?**
- FP32: $200 \times 10^6 \times 128 \times 4\text{ B} = 102.4$ GB. FP16: 51.2 GB (MLCommons' "about 50 GB").
- One H100 SXM has 80 GB. So in FP32 the tables alone do not fit one GPU, and Adagrad state would add more; on 8 GPUs they fit comfortably. Production models are 100 to 1,000× bigger.

**Worked example 2: bytes per step and arithmetic intensity.** Per example, rows gathered $= 214 \times 128 \times 2\text{ B} = 54{,}784$ B $\approx 54.8$ KB (FP16). Pooled output $= 26 \times 128 \times 2\text{ B} = 6{,}656$ B. With 8,192 examples per GPU:

$$
\text{bytes gathered} = 8{,}192 \times 54{,}784 \approx 449 \text{ MB per step}
$$

- From HBM3 at 3.35 TB/s ([NVIDIA H100](https://www.nvidia.com/en-us/data-center/h100/)): $449\text{ MB} / 3.35\text{ TB/s} \approx 0.13$ ms if the gather ran at full bandwidth (it will not quite, since rows are only 256 B).
- Over PCIe Gen5 x16 at its nominal ~64 GB/s per direction: about 7 ms, roughly 50× slower. Meta's Neo paper describes the same "roughly 50×" PCIe-to-HBM gap ([Mudigere et al.](https://ar5iv.labs.arxiv.org/html/2104.05158)).
- Arithmetic intensity of SUM pooling: one add per 2-byte element, $I \approx 0.5$ FLOP/B. The H100 SXM ridge point is $989 \text{ TFLOP/s} / 3.35 \text{ TB/s} \approx 295$ FLOP/B. Pooling sits about 590× below it: no amount of tensor-core math helps; only bytes matter.

These are models, not measurements; they show why every technique below is about moving fewer bytes or moving them over faster links.

### Skew Is the Lever

Real ID streams are heavily skewed (power-law-like): a small set of popular items and active users receives most lookups. That is what makes an HBM **cache** in front of host memory work, and what makes **hybrid** sharding work (replicate the hot rows everywhere, shard the cold rows). HugeCTR's hybrid embedding caches "frequently used embeddings" on every GPU and shards the infrequent ones ([HugeCTR, RecSys 2022](https://arxiv.org/pdf/2210.08803)).

**Worked example 3: hit rate decides bandwidth.** If a fraction $h$ of row reads hit the HBM cache and the rest go over PCIe, the effective bandwidth is the harmonic mix

$$
B_{\text{eff}} = \frac{1}{\dfrac{h}{B_{\text{HBM}}} + \dfrac{1-h}{B_{\text{PCIe}}}}
$$

With $B_{\text{HBM}} = 3{,}350$ GB/s and $B_{\text{PCIe}} = 64$ GB/s:

| Hit rate $h$ | $B_{\text{eff}}$ | Fraction of HBM speed |
|---|---|---|
| 0.80 | 297 GB/s | 9% |
| 0.90 | 546 GB/s | 16% |
| 0.99 | 2,214 GB/s | 66% |
| 0.999 | 3,187 GB/s | 95% |

In plain words: the misses dominate. A 90% hit rate still leaves the GPU at a sixth of its memory speed; the last few percent of hits are what matter, which is why caches use admission control, smart eviction and prefetching, and why skew-aware placement solvers exist (UGache, below).

## ***How We Got Here***
---
*Recommenders started on CPU parameter servers because the tables lived in DRAM. They moved to GPUs once fused lookup kernels, all-to-all sharding and HBM caches made the tables tractable, and now they are moving again, toward sequence models and dynamic tables.*

| Year | Milestone | Why it mattered |
|---|---|---|
| 2016 to 2018 | Wide & Deep, DeepFM, DCN; CPU parameter-server training | Embeddings on many CPU servers, asynchronous updates; GPUs only for dense parts |
| 2019 | [DLRM](https://arxiv.org/abs/1906.00091) (Meta) | Open reference model; names the model-parallel tables + data-parallel MLP + all-to-all pattern |
| 2020 to 2021 | HugeCTR in MLPerf; DLRM on Criteo 1TB enters MLPerf Training | GPU-only training of the whole model; 24.6× over a 4-node CPU cluster on one DGX A100 ([HugeCTR](https://arxiv.org/pdf/2210.08803)) |
| 2021 to 2022 | [Neo / ZionEX](https://ar5iv.labs.arxiv.org/html/2104.05158) (Meta, ISCA 2022) | Fused lookup + optimizer kernels, 4D sharding, set-associative HBM cache; 12T-parameter model on 128 GPUs; up to 40× over the previous CPU platform |
| 2022 | TorchRec open-sourced; [HugeCTR](https://arxiv.org/pdf/2210.08803) HPS and SOK; [Monolith](https://ar5iv.labs.arxiv.org/html/2209.07663) (ByteDance); HierarchicalKV open-sourced (Oct) | Recommender sharding becomes a library; collisionless hash tables for real-time training |
| 2022 | [Meta DSI study](https://ar5iv.labs.arxiv.org/html/2108.09373) (ISCA 2022) | Shows data storage and preprocessing can out-consume the GPU trainers |
| 2023 | MLPerf Training v3.0 introduces DLRM-DCNv2 on multi-hot Criteo; [UGache](https://ipads.se.sjtu.edu.cn/zh/publications/SongSOSP23.pdf) (SOSP) | Multi-hot bags make pooling and input distribution realistic; multi-GPU cache placement as an optimization problem |
| 2024 | TorchRec and FBGEMM 1.0 ([PyTorch, Oct 2024](https://pytorch.org/blog/torchrec-fbgemm-1/)); HSTU generative recommender (Meta) | Stable APIs; sequence models start replacing feature-crossing ranking models |
| 2025 | HugeCTR v25.03 adds Blackwell, deprecates its parameter server and embedding cache ([release notes](https://www.github.com/NVIDIA-Merlin/HugeCTR/blob/main/release_notes.md)) | NVIDIA's new work moves to TorchRec-compatible components |
| 2026 | [MPZCH](https://arxiv.org/html/2602.17050v1) (Meta); [HierarchicalKV paper](https://arxiv.org/html/2603.17168); DynamicEmb + recsys-examples ([NVIDIA, Aug 2026](https://developer.nvidia.com/blog/how-generative-recommenders-are-redefining-recsys-at-scale/)); MLPerf Training v6.1 runs DLRMv4 (HSTU) | Collision-free dynamic tables on GPU; the benchmark itself becomes a generative recommender |

## ***How It Works***
---
*A training step gathers jagged IDs, ships them to the GPUs that own each table, runs one fused lookup kernel per GPU, ships pooled vectors back, runs the dense model data-parallel, then reverses the path and applies a fused sparse optimizer. Everything below is a way to make one of those hops cheaper.*

### The Training Step End to End

```mermaid
flowchart TB
    subgraph Load["Data loading (CPU / preprocessing service)"]
        R["Read columnar samples"] --> PRE["Decode, hash, bucketize<br/>into jagged IDs + offsets"]
    end
    PRE -->|"H2D copy (pinned)"| IDIST
    subgraph Fwd["Forward (per GPU)"]
        IDIST["Input dist: all-to-all of IDs<br/>to table owners"] --> TBE["Fused lookup + pooling (TBE)<br/>HBM / cache / UVM / hash table"]
        TBE --> ODIST["Output dist: all-to-all of<br/>pooled vectors back"]
        ODIST --> DENSE["Dense model, data parallel<br/>(MLPs, DCNv2 or HSTU)"]
    end
    DENSE --> BWD["Backward: dense grads all-reduce;<br/>embedding grads all-to-all back to owners"]
    BWD --> OPT["Fused sparse optimizer<br/>(e.g. row-wise Adagrad) updates only touched rows"]
```

TorchRec describes the same three forward stages for a sharded module: input distribution, embedding lookup, and output distribution, with "all2all" communication on both sides and the backward reversing them ([TorchRec concepts](https://docs.pytorch.org/torchrec/_sources/concepts.rst.txt)).

### The Lookup Kernel: EmbeddingBag and TBE

The naive implementation launches one `EmbeddingBag` per table and runs a separate optimizer step. With dozens to hundreds of tables, that is hundreds of tiny, launch-bound kernels plus an optimizer that touches the whole table. The production answer, from Meta's Neo, is to **fuse horizontally and vertically**:

- **Horizontal fusion.** "Neo fuses multiple embedding lookups on the same GPU into a single CUDA kernel" ([Mudigere et al.](https://ar5iv.labs.arxiv.org/html/2104.05158)). FBGEMM-GPU ships this as **TBE**, `SplitTableBatchedEmbeddingBagsCodegen`: all of a GPU's tables become one operator over one concatenated weight buffer, with per-table offsets ([FBGEMM source](https://docs.pytorch.org/FBGEMM/_modules/fbgemm_gpu/split_table_batched_embeddings_ops_training.html)). See [[Kernel Fusion]].
- **Optimizer fused into backward.** The backward kernel computes each touched row's gradient and applies the optimizer in place, so each GPU launches about two kernels per iteration (forward, and backward plus update). Fusion gave up to 7× over a native implementation in Neo. TorchRec exposes the same idea as "a seamless API to fuse the backwards pass and optimizer step" ([TorchRec concepts](https://docs.pytorch.org/torchrec/_sources/concepts.rst.txt)).
- **Row-wise optimizer state.** Row-wise Adagrad keeps one accumulator per row instead of per element, a $D$-fold cut in optimizer memory ([Mudigere et al.](https://ar5iv.labs.arxiv.org/html/2104.05158)). FBGEMM's TBE supports `EXACT_ROWWISE_ADAGRAD`, Adam, LAMB, SGD and others ([FBGEMM source](https://docs.pytorch.org/FBGEMM/_modules/fbgemm_gpu/split_table_batched_embeddings_ops_training.html)).
- **Lower precision.** FP16 tables were worth about 20% QPS in Neo, and model-F's footprint went from 96 TB to 24 TB with row-wise Adagrad plus FP16 ([Mudigere et al.](https://ar5iv.labs.arxiv.org/html/2104.05158)). Inference goes further with INT8/INT4 row-quantized tables (see [[Low-Precision Formats - FP8, FP4 and MX]]).
- **Duplicate IDs in backward.** Several examples in a batch can hit the same row, so gradients for that row must be summed before the update. Kernels sort or [[Sorting and Hashing on GPUs|hash]] the batch's IDs to find unique rows, segment-reduce their gradients, then update each unique row once: a race-free alternative to atomics on hot rows.

A minimal sum-pooling kernel shows the forward's shape (one warp per bag; real TBE adds vectorized loads, multiple tables, weights and precision variants):

```cuda
// out[b,:] = sum of table[indices[i],:] for i in bag b
__global__ void embedding_bag_sum(const __half* __restrict__ table,   // [rows, D]
                                  const int64_t* __restrict__ indices, // all IDs, bag after bag
                                  const int64_t* __restrict__ offsets, // bag b = [offsets[b], offsets[b+1])
                                  float* __restrict__ out, int num_bags, int D) {
  int bag  = (blockIdx.x * blockDim.x + threadIdx.x) / 32;  // one warp per bag
  int lane = threadIdx.x % 32;
  if (bag >= num_bags) return;
  for (int d = lane; d < D; d += 32) {                       // lanes split the D columns
    float acc = 0.f;
    for (int64_t i = offsets[bag]; i < offsets[bag + 1]; ++i)
      acc += __half2float(table[indices[i] * D + d]);        // 32 lanes read one row together
    out[(int64_t)bag * D + d] = acc;
  }
}
```

- Line 1 to 4: the table is one flat `[rows, D]` buffer; `indices` and `offsets` are the jagged batch.
- `bag = .../32`: each warp owns one bag, so a whole bag's sum stays in one warp's registers with no atomics.
- `for (d = lane ...)`: the 32 lanes cover 32 consecutive columns, so each row read is one coalesced access of $32 \times 2 = 64$ B; with $D = 128$ the loop runs 4 times per row.
- Inner loop: walk the bag's IDs and accumulate in FP32 even though the table is FP16, which is the usual mixed-precision choice.
- The weakness: bags have very different lengths (1 versus 100 IDs), so some warps finish early; production kernels balance this with [[Work Stealing and Dynamic Load Balancing|load balancing]] across warps or by splitting long bags ([[Warp Divergence and Warp-Level Primitives]]).

### Sharding Tables Across GPUs

TorchRec names the options; HugeCTR and Neo use the same set under other names ([TorchRec concepts](https://docs.pytorch.org/torchrec/_sources/concepts.rst.txt); [HugeCTR](https://arxiv.org/pdf/2210.08803); [Neo](https://ar5iv.labs.arxiv.org/html/2104.05158)):

| Scheme | What it does | Good for | Cost |
|---|---|---|---|
| **Data parallel (DP)** | Every GPU holds the whole table | Small tables (countries, device types) | Gradient all-reduce; memory × GPUs |
| **Table-wise (TW)** | Each table lives whole on one GPU | Many medium tables | Load imbalance if tables differ in size or traffic |
| **Row-wise (RW)** | Rows split (usually evenly) across all GPUs | Huge tables | Every lookup is a scatter to its owner; partial sums need a reduce |
| **Column-wise (CW)** | Columns ($D$) split; each shard holds a slice of every row | Wide tables, balancing load | Outputs must be concatenated; more messages |
| **Table-row-wise (TWRW)** | A table on one host, rows split across that host's GPUs | Multi-node: keeps traffic on NVLink | Needs node-aware all-to-all |
| **Grid (GS)** | CW shards, each placed TWRW on a host | Very large and wide tables | Most complex plan |

A **planner** picks a scheme per table by weighing memory limits, estimated lookup compute, bandwidth and topology ([TorchRec concepts](https://docs.pytorch.org/torchrec/_sources/concepts.rst.txt)). Neo framed placement as a partitioning problem (balance communication and load across trainers) and found the largest-differencing (Karmarkar-Karp) heuristic generally beat greedy; sharding optimizations were worth about 20% QPS ([Mudigere et al.](https://ar5iv.labs.arxiv.org/html/2104.05158)). See [[Partitioning]] for the distributed-systems side of the same problem.

A sketch of how that looks in TorchRec. `ParameterConstraints(sharding_types=..., compute_kernels=...)`, `Topology(world_size, compute_device)` and the planner's `constraints` argument are as in the [planner API](https://pytorch.org/torchrec/torchrec.distributed.planner.html); the compute-kernel enum names have changed across versions (older tutorials print `batched_fused`), so check `EmbeddingComputeKernel` in your install:

```python
import torch, torchrec
from torchrec.distributed.planner import EmbeddingShardingPlanner, Topology
from torchrec.distributed.planner.types import ParameterConstraints
from torchrec.distributed.types import ShardingType
from torchrec.distributed.embedding_types import EmbeddingComputeKernel

tables = [
    torchrec.EmbeddingBagConfig(name="t_user", embedding_dim=128, num_embeddings=40_000_000,
                                feature_names=["user_id"], pooling=torchrec.PoolingType.SUM),
    torchrec.EmbeddingBagConfig(name="t_country", embedding_dim=128, num_embeddings=300,
                                feature_names=["country"], pooling=torchrec.PoolingType.SUM),
]
ebc = torchrec.EmbeddingBagCollection(tables=tables, device=torch.device("meta"))

constraints = {
    "t_user": ParameterConstraints(sharding_types=[ShardingType.ROW_WISE.value],
                                   compute_kernels=[EmbeddingComputeKernel.FUSED_UVM_CACHING.value]),
    "t_country": ParameterConstraints(sharding_types=[ShardingType.DATA_PARALLEL.value]),
}
planner = EmbeddingShardingPlanner(topology=Topology(world_size=8, compute_device="cuda"),
                                   constraints=constraints)
```

- `device=torch.device("meta")`: declare the 40M-row table without allocating it; sharding allocates only each GPU's piece.
- `t_user`: row-wise across 8 GPUs, and each shard lives in unified memory with an HBM cache in front (next section).
- `t_country`: 300 rows is tiny, so replicate it and all-reduce its gradient like a dense weight.
- The planner fills in everything not constrained, and `DistributedModelParallel` then builds the sharded module and the all-to-alls.

**Worked example 4: the all-to-all.** Keep 8 GPUs and 8,192 examples each (65,536 global). Each step's pooled outputs total $65{,}536 \times 6{,}656 \text{ B} \approx 436$ MB; with table-wise sharding each GPU computes about an eighth and ships 7/8 of that to the other GPUs, about 48 MB out per GPU. On NVLink 4 (450 GB/s per direction on H100) that is about 0.1 ms; over a 400 Gb/s (50 GB/s) InfiniBand NIC it is about 1 ms, ten times longer. That is why NVIDIA's MLPerf DLRM-DCNv2 runs first reduce embedding vectors inside a node over NVLink and then send fewer bytes over InfiniBand, on the rails that reach the destination GPU ([NVIDIA, Jun 2023](https://developer.nvidia.com/blog/breaking-mlperf-training-records-with-nvidia-h100-gpus)), and why Neo sent the forward all-to-all in FP16 and the backward in BF16 for almost 30% speedup with no quality loss ([Mudigere et al.](https://ar5iv.labs.arxiv.org/html/2104.05158)). See [[Multi-GPU Communication - NVLink and NCCL]].

### When Tables Outgrow HBM: Caches, UVM and Tiers

```mermaid
block-beta
    columns 1
    A["HBM: hot rows (cache) + hash-table keys and scores ~ TB/s"]
    B["Peer GPU HBM over NVLink ~ hundreds of GB/s"]
    C["Host DRAM (pinned / UVM / NVLink-C2C) ~ 50-900 GB/s"]
    D["Local SSD / remote parameter store ~ GB/s"]
```

The tiers are the same ones a GNN feature store uses ([[Graph Neural Network Data Loading on GPUs]]), and the techniques overlap:

- **Unified memory with a software cache.** FBGEMM's TBE has placement options `DEVICE` (HBM), `MANAGED` (unified memory), `MANAGED_CACHING` ("placing an embedding table in the unified virtual memory and using the GPU global memory (HBM) as a cache") and `HOST`. Cache size defaults to `cache_load_factor = 0.2` of all rows; replacement is LRU or LFU; a prefetch pipeline (LRU only) loads the next batch's rows on a side stream ([FBGEMM source](https://docs.pytorch.org/FBGEMM/_modules/fbgemm_gpu/split_table_batched_embeddings_ops_training.html)). See [[Unified Memory]] and [[Streams, Events and Async Execution]].
- **Why not plain UVM paging?** Page faults move 4 KB to 2 MB pages for a 256-byte row. Neo's 32-way set-associative row cache with LRU/LFU beat CUDA UVM by about 15% end to end ([Mudigere et al.](https://ar5iv.labs.arxiv.org/html/2104.05158)).
- **Multi-GPU caches: replicate or partition?** Replicating the hottest rows on every GPU wastes capacity; partitioning holds more distinct rows but sends most hits over NVLink. UGache solves the placement as a mixed-integer program over hotness and assigns GPU cores to each source link to avoid congestion, beating replication and partition designs by 1.93× and 1.63× on average ([UGache, SOSP 2023](https://ipads.se.sjtu.edu.cn/zh/publications/SongSOSP23.pdf)).
- **Inference tiers.** HugeCTR's Hierarchical Parameter Server put a GPU embedding cache over a CPU-memory "volatile database" (Redis-backed across nodes) over an SSD "persistent database", with Kafka streaming online updates ([HugeCTR](https://arxiv.org/pdf/2210.08803)); it was deprecated in v25.03. Its 2026 successor, **nv-embedding-cache**, has the same HBM / DRAM / remote-store shape with a lockless invalidate-and-commit protocol and drop-in `NVEmbedding`/`NVEmbeddingBag` modules ([NVIDIA, Aug 2026](https://developer.nvidia.com/blog/how-generative-recommenders-are-redefining-recsys-at-scale/)).
- **Bigger, faster host memory.** Coherent superchips change the miss cost: NVLink-C2C reaches host memory far faster than PCIe, and NVIDIA pitched GH200 systems at recommenders with 10 TB tables ([[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]], [[Coherent CPU-GPU Superchips]]). SSD tiers use [[GPUDirect RDMA and Storage|GPUDirect Storage]].

### Dynamic Tables: GPU Hash Tables With Eviction

A fixed table indexes rows by `id % N` (or a hash), so different IDs collide and share a row. Monolith showed collisions hurt quality and built a **collisionless** cuckoo hash table, with frequency filtering before an ID gets a row and expiry after inactivity ([Monolith](https://ar5iv.labs.arxiv.org/html/2209.07663)). Moving that to the GPU needs a hash table that is *meant* to be full:

- **HierarchicalKV (HKV).** Each key maps to a bucket of 128 slots; an 8-bit digest per slot packs a bucket's digests into one 128-byte cache line, so a miss costs one line load. Each slot carries a **score** (LRU time, LFU count, epoch or a custom value). When a bucket is full, the insert replaces the lowest-score slot by compare-and-swap, or is **rejected** if its own score is lower (admission control). Keys, digests and scores stay in HBM; values can overflow to pinned host memory. On an H100 NVL, `find` reached up to 3.9 billion key-values/s in pure HBM, stayed within about 1% across load factors 0.25 to 1.0 at $D = 32$, and was about 1.4× WarpCore at load factor 0.5; hybrid HBM + host mode keeps 96% of HBM throughput when returning pointers, but copying values drops to 0.172 B-KV/s, bound by PCIe ([HKV paper, 2026](https://arxiv.org/html/2603.17168)). It is used by HugeCTR, TensorFlow Recommenders Addons and NVIDIA's recsys-examples. See [[Sorting and Hashing on GPUs]] for GPU hash table basics.
- **DynamicEmb** builds on HKV as a TorchRec backend: rows are allocated only for IDs the model sees, span HBM and pinned host memory, shard row-wise through `EmbeddingBagCollection`/`EmbeddingCollection`, and use fused kernels for lookup and gradient reduction ([NVIDIA, Aug 2026](https://developer.nvidia.com/blog/how-generative-recommenders-are-redefining-recsys-at-scale/)).
- **MPZCH** (Meta, open-sourced in TorchRec) uses linear probing with identity and metadata tensors and TTL or LRU eviction, resetting a slot's embedding and optimizer state on eviction so new IDs do not inherit stale vectors. With 150M IDs in a 200M-row table it reached zero collisions where Sigrid hashing collided about 29.6%; in production it runs a 4-billion-row user table. Its batched lookup took about 0.8 to 0.9 ms in HBM versus about 4.4 ms in UVM and 6.1 to 8.9 ms on CPU ([MPZCH, 2026](https://arxiv.org/html/2602.17050v1)).

### Feeding the Trainer: Data Ingestion and Pipelining

Recommender data is wide (hundreds to thousands of features per sample) and huge. Meta's DSI study reported training tables of 2.9 to 29 PB per model, jobs reading only 9 to 11% of stored features, and **9 to 55 preprocessing servers per 8-GPU trainer node** to supply 4.7 to 16.5 GB/s of ingestion per node ([Zhao et al., ISCA 2022](https://ar5iv.labs.arxiv.org/html/2108.09373)). The lessons carry over to any GPU recommender stack:

- **Store columnar, read only the features you need** (projection pushdown), as in [[GPU Parquet and File Decoding]].
- **Do the hashing and bucketizing once** and ship jagged IDs, not raw strings; GPU ETL (cuDF-based tooling, [[GPU Databases and Dataframes]]) can do it on the GPU.
- **Pipeline across batches.** TorchRec's `TrainPipelineSparseDist` "overlaps dataloading device transfer (copy to GPU), inter-device communications (input_dist), and computation (forward, backward)" ([TorchRec docs](https://pytorch.org/torchrec/torchrec.distributed.html)), so batch $k+1$'s IDs are being all-to-all'd while batch $k$ trains. NVIDIA's MLPerf runs likewise prefetch the next iteration's input distribution and filter categories so each GPU receives only the IDs it owns ([NVIDIA, Jun 2023](https://developer.nvidia.com/blog/breaking-mlperf-training-records-with-nvidia-h100-gpus)). See [[Compute-Communication Overlap for Tensor Parallelism]] for the same overlap idea in LLM training.
- **Balance work across ranks.** With sequence models, user histories vary wildly in length; NVIDIA's HSTU training pipeline adds dynamic shuffling to balance ranks and overlaps embedding communication and prefetch with dense compute, lifting MFU from 7.65% to 31.40% on two DGX H100 nodes ([NVIDIA, Aug 2026](https://developer.nvidia.com/blog/how-generative-recommenders-are-redefining-recsys-at-scale/)).

### The Library Map

| Library | From | Role | Status (Dec 2026) |
|---|---|---|---|
| **TorchRec** | Meta / PyTorch | Sharding, planner, `KeyedJaggedTensor`, train pipelines, ZCH/MPZCH | 1.0 stable since Oct 2024; Meta's production path |
| **FBGEMM-GPU** | Meta | TBE kernels, UVM caching, quantized inference tables, jagged ops | Ships with TorchRec |
| **HugeCTR** | NVIDIA Merlin | Full GPU recommender framework; SOK for TensorFlow | v25.03 added Blackwell (sm_100); HPS and embedding cache deprecated |
| **HierarchicalKV** | NVIDIA Merlin | Header-only GPU hash table with eviction, HBM + host values | Open source since Oct 2022; 2026 paper |
| **DynamicEmb** | NVIDIA | HKV-based dynamic tables as a TorchRec backend | Part of recsys-examples (2025 to 2026) |
| **nv-embedding-cache** | NVIDIA | HBM / DRAM / remote-store inference cache | Announced Aug 2026 |
| **WholeGraph** | NVIDIA RAPIDS | Multi-GPU embedding storage for GNNs | See [[Graph Neural Network Data Loading on GPUs]] |

## ***Where It Is Now***
---
*As of December 2026, the GPU embedding stack is mature for classic ranking models, and the frontier has moved to generative (sequence) recommenders whose tables are dynamic and whose dense part looks like a transformer.*

- **Benchmarks changed.** MLPerf Training v6.0 (June 2026) still had DLRM-dcnv2; NVIDIA's best was 0.67 minutes on 64 GB300 GPUs ([NVIDIA, Jun 2026](https://developer.nvidia.com/blog/nvidia-blackwell-tops-mlperf-training-6-0-with-industry-leading-scale-and-performance)). In v6.1 (November 2026) MLCommons retired it: "DLRM-DCNv2 has been retired after 7 rounds (3 years), replaced by DLRMv4 (HSTU)" ([MLCommons, Nov 2026](https://mlcommons.org/2026/11/mlperf-training-v6-1-insights/)). DLRMv4 is an HSTU ranker (3 layers, width 512) on Yambda-5b (4.76B events, 1M users, 9.39M items), AUC target 0.75, with 512-wide FP32 tables up to 100M rows ([AMD Primus docs](https://rocm.docs.amd.com/projects/primus/en/latest/04-technical-guides/recommendation/dlrm_v4/benchmark.html)). By my sum of the listed tables that is about 293M rows, roughly 600 GB in FP32, six times DLRMv2's FP32 size. Vera Rubin NVL72 ran it in 2.829 minutes on 128 GPUs, 1.4× GB300 NVL72's 3.871 minutes ([NVIDIA, Nov 2026](https://developer.nvidia.com/blog/?p=125323)); AMD submitted DLRMv4 for the first time ([AMD, Nov 2026](https://www.amd.com/en/blogs/2026/amd-advances-ai-training-across-more-workloads-in-mlperf-training.html)).
- **Inference followed.** MLPerf Inference added DLRMv3 (generative, HSTU-based) in early 2026: about 1 TB of model versus DLRMv2's 50 GB and 260 GFLOP per candidate versus 40 MFLOP ([MLCommons, Feb 2026](https://mlcommons.org/?p=3663)). With nv-embedding-cache, NVIDIA reported 99,997 queries/s for DLRMv3 in the server scenario ([NVIDIA, Aug 2026](https://developer.nvidia.com/blog/how-generative-recommenders-are-redefining-recsys-at-scale/)).
- **Dynamic tables are standard.** Collision-free hash tables with eviction (HKV/DynamicEmb on the NVIDIA side, ZCH/MPZCH in TorchRec) replace fixed-size hashed tables for user and item IDs in fresh, real-time models.
- **NVIDIA's stack consolidated around TorchRec.** HugeCTR is in a slimmed state (inference parameter server and cache deprecated in v25.03); new components (DynamicEmb, nv-embedding-cache, HSTU ops) plug into TorchRec and Megatron-Core in recsys-examples.
- **Hardware helps the miss path.** Grace-based superchips and NVL72 racks make "host" and "peer" memory far faster than PCIe, which shrinks the penalty in worked example 3. The embedding problem does not go away, but the tiers move closer together.

## ***Trade-offs & Open Problems***
---
*Every choice trades capacity against bandwidth or quality against freshness, and the hardest problems are the skewed, shifting ID distributions that no static plan fits.*

| Choice | Gain | Cost |
|---|---|---|
| Hashed fixed tables | Bounded memory, no dynamic structure | Collisions blend unrelated IDs; quality loss grows with table pressure ([Monolith](https://ar5iv.labs.arxiv.org/html/2209.07663); [MPZCH](https://arxiv.org/html/2602.17050v1)) |
| Dynamic hash tables | No collisions, fresh IDs, eviction of stale ones | Extra metadata in HBM; admission and eviction policy now affect model quality |
| HBM cache over UVM or host | Tables far bigger than HBM | Hit rate is everything (worked example 3); misses stall the step |
| Row-wise sharding | Even memory, scales to any table | Every lookup crosses GPUs; partial sums need reduction |
| Table-wise sharding | Cheap, local lookups | Load imbalance when tables differ in size or traffic |
| Low-precision tables and comms | 2 to 4× fewer bytes | Training stability for rarely-updated rows; tuning per table |
| Prefetching and pipelining | Hides loading and communication | Staleness if a row is updated between prefetch and use; more memory for batches in flight |

Open problems:

- **Shifting skew.** Popular items change hourly. Static plans and cache placements go stale, so re-sharding and online re-placement (without stopping training) remain hard.
- **All-to-all at scale.** Each GPU talks to every other GPU every step. Small messages favour GPU-initiated communication ([[GPU-Initiated Communication with NVSHMEM]]); large ones favour NCCL, and the crossover depends on table count and batch size.
- **Sequence models change the cost mix.** HSTU-style models spend real FLOPs in attention over long user histories, so embedding lookups now share the step with transformer compute and KV caches ([[KV Cache]]); load balancing across ranks with very different history lengths is an open issue.
- **The data pipeline's power bill.** Preprocessing and storage can cost as much as the GPUs ([Zhao et al.](https://ar5iv.labs.arxiv.org/html/2108.09373)); moving more of it onto GPUs, or sharing it across jobs, is unsolved at fleet scale.
- **Compression that keeps quality.** Mixed-dimension, quantized and hashed-trick tables trade memory for accuracy in ways that are hard to predict before training.

## ***Resources***
---
*Papers for the ideas, library docs for the APIs, and NVIDIA and MLCommons posts for where things stand.*

**Papers**
- [Deep Learning Recommendation Model for Personalization and Recommendation Systems (DLRM)](https://arxiv.org/abs/1906.00091): Naumov et al., Meta, 2019. The model and the mixed-parallelism pattern.
- [Software-Hardware Co-design for Fast and Scalable Training of Deep Learning Recommendation Models (Neo/ZionEX)](https://ar5iv.labs.arxiv.org/html/2104.05158): Mudigere et al., ISCA 2022. Fused kernels, 4D sharding, software cache, 12T parameters.
- [Understanding Data Storage and Ingestion for Large-Scale Deep Recommendation Model Training](https://ar5iv.labs.arxiv.org/html/2108.09373): Zhao et al., ISCA 2022. The DSI pipeline and its power cost.
- [Merlin HugeCTR: GPU-accelerated Recommender System Training and Inference](https://arxiv.org/pdf/2210.08803): RecSys 2022. Embedding designs, SOK, HPS.
- [Monolith: Real Time Recommendation System With Collisionless Embedding Table](https://ar5iv.labs.arxiv.org/html/2209.07663): ByteDance, RecSys 2022 workshop.
- [UGache: A Unified GPU Cache for Embedding-based Deep Learning](https://ipads.se.sjtu.edu.cn/zh/publications/SongSOSP23.pdf): Song et al., SOSP 2023.
- [HierarchicalKV: A GPU Hash Table with Cache Semantics for Continuous Online Embedding Storage](https://arxiv.org/html/2603.17168): Rong et al., 2026.
- [Multi-Probe Zero Collision Hash (MPZCH)](https://arxiv.org/html/2602.17050v1): Zhao, Xue et al., Meta, 2026.

**Docs and code**
- [TorchRec concepts](https://docs.pytorch.org/torchrec/_sources/concepts.rst.txt), [torchrec.distributed](https://pytorch.org/torchrec/torchrec.distributed.html) and the [planner API](https://pytorch.org/torchrec/torchrec.distributed.planner.html).
- [FBGEMM-GPU TBE training ops](https://docs.pytorch.org/FBGEMM/_modules/fbgemm_gpu/split_table_batched_embeddings_ops_training.html).
- [HierarchicalKV on GitHub](https://github.com/nvidia-merlin/hierarchicalkv).
- [HugeCTR release notes](https://www.github.com/NVIDIA-Merlin/HugeCTR/blob/main/release_notes.md).
- [DLRMv4 benchmark reference (AMD Primus)](https://rocm.docs.amd.com/projects/primus/en/latest/04-technical-guides/recommendation/dlrm_v4/benchmark.html).

**Posts**
- [TorchRec and FBGEMM 1.0 Stable Release](https://pytorch.org/blog/torchrec-fbgemm-1/): PyTorch, Oct 2024.
- [Breaking MLPerf Training Records with NVIDIA H100 GPUs](https://developer.nvidia.com/blog/breaking-mlperf-training-records-with-nvidia-h100-gpus): NVIDIA, Jun 2023 (DLRM-DCNv2 optimizations).
- [How Generative Recommenders Are Redefining RecSys at Scale](https://developer.nvidia.com/blog/how-generative-recommenders-are-redefining-recsys-at-scale/): NVIDIA, Aug 2026 (DynamicEmb, nv-embedding-cache, HSTU).
- [DLRMv3: Generative recommendation benchmark in MLPerf Inference](https://mlcommons.org/?p=3663): MLCommons, Feb 2026.
- [NVIDIA Vera Rubin NVL72 in MLPerf Training v6.1](https://developer.nvidia.com/blog/?p=125323): NVIDIA, Nov 2026.
- [MLPerf Training v6.1: Bigger Clusters, Broader Hardware](https://mlcommons.org/2026/11/mlperf-training-v6-1-insights/): MLCommons, Nov 2026 (DLRM-DCNv2 retired, DLRMv4 added).

## ***Related Notes***
---
*The kernels, memory paths and multi-GPU plumbing underneath recommender embeddings, plus the GNN and LLM cousins that share them.*

- [[Graph Neural Network Data Loading on GPUs]] — The sparse-graph cousin: random feature gathers, HBM caches and WholeGraph stores.
- [[Sorting and Hashing on GPUs]] — GPU hash tables and dedup of IDs before the sparse update.
- [[Unified Memory]] — Managed memory behind FBGEMM's UVM and UVM-caching placements.
- [[Memory Coalescing]] — Why a 256-byte row read is coalesced but a bag of rows is a gather.
- [[Roofline Model and Arithmetic Intensity]] — Pooling at ~0.5 FLOP/B, far below the ridge.
- [[Kernel Fusion]] — Table-batched lookups and the optimizer fused into backward.
- [[Parallel Reduction and Scan]] — Pooling is a segmented sum; offsets come from a scan.
- [[Warp Divergence and Warp-Level Primitives]] — Warp-per-bag kernels and uneven bag lengths.
- [[Work Stealing and Dynamic Load Balancing]] — Balancing bags and ranks of very different sizes.
- [[Multi-GPU Communication - NVLink and NCCL]] — The input and output all-to-alls.
- [[GPU-Initiated Communication with NVSHMEM]] — Small-message all-to-all from inside kernels.
- [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] — The same dispatch-compute-combine all-to-all pattern.
- [[Compute-Communication Overlap for Tensor Parallelism]] — Overlap ideas behind pipelined input distribution.
- [[Streams, Events and Async Execution]] — Prefetching the next batch's rows on a side stream.
- [[Extended GPU Memory (EGM) and Multi-Node NVLink Memory]] — Rack-scale memory pitched at 10 TB embedding tables.
- [[Coherent CPU-GPU Superchips]] — NVLink-C2C makes host-resident rows cheaper.
- [[GPUDirect RDMA and Storage]] — SSD and network tiers for very large tables.
- [[Low-Precision Formats - FP8, FP4 and MX]] — FP16 and quantized tables and communication.
- [[GPU Parquet and File Decoding]] — Columnar training data and projection pushdown.
- [[GPU Databases and Dataframes]] — GPU ETL for feature preprocessing.
- [[Approximate Nearest Neighbor Search on GPUs]] — The retrieval stage that runs before ranking, over learned embeddings.
- [[Mixture of Experts]] — Another sparse, all-to-all-heavy model family.
- [[Tokenization and Embeddings]] — The small LLM-side embedding table.
- [[KV Cache]] — Generative recommenders bring transformer KV caches into ranking.
- [[Partitioning]] — The distributed-systems view of how to split tables.
- [[Read-Only Data Cache and Load Cache Hints]] — `const __restrict__` table reads and keeping hot rows in L2.
- [[Vector Atomics and Multi-Float Reductions]] — Paired half-precision adds for scattering gradient rows, with measured gains.
