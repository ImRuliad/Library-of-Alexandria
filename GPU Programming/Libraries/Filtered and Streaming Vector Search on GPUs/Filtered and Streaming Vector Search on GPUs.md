---
tags:
  - gpu-programming
  - libraries
  - cuda
  - vector-search
  - ann
  - filtered-search
  - streaming
  - cuvs
  - cagra
status: complete
sources:
  - https://arxiv.org/html/2506.00812v1
  - https://arxiv.org/pdf/2608.16491
  - https://arxiv.org/pdf/2609.16175
  - https://arxiv.org/html/2604.20121v2
  - https://arxiv.org/pdf/2604.16402
  - https://arxiv.org/pdf/2608.21163
  - https://arxiv.org/html/2601.08528v1
  - https://arxiv.org/html/2403.04871v1
  - https://arxiv.org/abs/2105.09613
  - https://dcreager.net/papers/Gollapudi2023/
  - https://docs.rapids.ai/api/cuvs/stable/_sources/indexes/cagra.rst.txt
  - https://docs.nvidia.com/cuvs/api-reference/python-api-neighbors-cagra
  - https://api.crossref.org/works/10.1145%2F3654923
  - https://ar5iv.labs.arxiv.org/html/1603.06549
  - https://docs.rapids.ai/api/cuvs/legacy/filtering/
  - https://docs.nvidia.com/cuvs/user-guide/api-guides/indexing-guide/cagra
  - https://www.github.com/rapidsai/cuvs/releases
  - https://github.com/rapidsai/cuvs/pull/2236
  - https://developer.nvidia.com/blog/optimizing-vector-search-for-indexing-and-real-time-retrieval-with-nvidia-cuvs/
  - https://www.nvidia.com/en-us/data-center/h100/
created: 2026-11-29
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Ways to Apply a Filter|Three Ways to Apply a Filter]]
    - [[#Selectivity and Why Graphs Shatter|Selectivity and Why Graphs Shatter]]
    - [[#Kinds of Filter|Kinds of Filter]]
    - [[#Kinds of Update|Kinds of Update]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Filter Representations on the GPU|Filter Representations on the GPU]]
    - [[#Worked Example: What a Filter Costs in Memory|Worked Example: What a Filter Costs in Memory]]
    - [[#Filtered CAGRA in cuVS|Filtered CAGRA in cuVS]]
    - [[#Worked Example: Brute Force Over the Passing Set|Worked Example: Brute Force Over the Passing Set]]
    - [[#Label-Centric Indexes: VecFlow|Label-Centric Indexes: VecFlow]]
    - [[#Range Filters: Garfield, FROG, GRAB-ANNS and BOA|Range Filters: Garfield, FROG, GRAB-ANNS and BOA]]
    - [[#Inserts, Deletes and Merges|Inserts, Deletes and Merges]]
    - [[#GPU-Native Streaming Updates: GrAND|GPU-Native Streaming Updates: GrAND]]
    - [[#Hybrid CPU-GPU Streaming: SVFusion|Hybrid CPU-GPU Streaming: SVFusion]]
    - [[#Choosing a Strategy|Choosing a Strategy]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Real vector search almost never asks "the nearest vectors, full stop". It asks for the nearest vectors that also pass a filter (this tenant, this label, this date range), over data that keeps changing. Both break the assumptions that make GPU indexes fast, and 2025 to 2026 is when GPU libraries and papers started handling them properly.*

- **Filtering breaks graph search.** A graph index like CAGRA reaches good answers by walking from neighbor to neighbor. If only 1% of vectors pass the filter, most neighbors are forbidden; the walk either wastes work on them or gets stranded in a region with no valid answers. Post-filtering an unfiltered search loses recall, and brute force over the passing set gets slow as that set grows.
- **The GPU toolbox, late 2026.** NVIDIA's cuVS passes a per-vector **bitset** (or a per-query **bitmap**) into search, and in 2026 added **Bloom** and **Roaring** filters for CAGRA plus user-written filter functions compiled with JIT-LTO ([cuVS releases](https://www.github.com/rapidsai/cuvs/releases)). CAGRA widens its internal search list as the filter gets stricter ([cuVS CAGRA guide](https://docs.nvidia.com/cuvs/user-guide/api-guides/indexing-guide/cagra)) and by default hands the query to pre-filtered brute force once more than 90% of vectors are filtered out ([cuVS CAGRA page](https://docs.rapids.ai/api/cuvs/stable/_sources/indexes/cagra.rst.txt)).
- **Purpose-built filtered indexes.** **VecFlow** (SIGMOD '26) builds a CAGRA graph per common label over one shared copy of the data and brute-forces rare labels; on an A100 it reached 5M QPS at 90% recall on SIFT-1M and was up to 135x faster than CPU Filtered-DiskANN ([VecFlow](https://arxiv.org/html/2506.00812v1)). For numeric **range** filters, **Garfield**, **FROG**, **GRAB-ANNS** and **BOA** (all 2026) beat CPU range-filter indexes by one to two orders of magnitude.
- **Streaming updates.** CAGRA was designed for a static dataset; cuVS has `extend`, `merge` and `update_dataset` but no true delete. **GrAND** (PVLDB vol. 20) does batched inserts and in-place deletes entirely on the GPU, with 2.2 to 8.7x the overall throughput of the CPU-GPU hybrid **SVFusion** ([GrAND](https://arxiv.org/pdf/2608.21163)).
- **The one-line rule.** Very selective filter: brute-force the passing set. Moderate filter: filtered graph search with a wider beam. Many repeated labels: a label-centric index. Numeric ranges: an attribute-aware graph. High churn: tombstone bitset now, repair or merge in batches.

## ***The Problem***
---
*An ANN index is tuned to one question: where are the nearest neighbors in the whole dataset? Filters change the dataset per query, and updates change it over time. Both undo the work an index did ahead of time.*

The base problem and the three index families (flat, IVF, graph) are covered in [[Approximate Nearest Neighbor Search on GPUs]]. This note picks up the two things that note only sketches.

**Filtered search** (also called hybrid search) adds a predicate to each query:

| Query | Predicate type | Example |
|---|---|---|
| "Similar products, in stock, in the shoe category" | Label equality (one or many labels) | `category = shoes AND in_stock` |
| "Similar documents from tenant 42" | Label equality, very selective | multi-tenant [[Retrieval-Augmented Generation\|RAG]] |
| "Similar papers from 2020 to 2023" | Numeric range | `2020 <= year <= 2023` |
| "Similar images, price under $50, rating at least 4" | Multi-attribute range | two ranges at once |
| "Anything my user may see" | Arbitrary predicate | an access-control list |

**Streaming** adds a changing dataset: new embeddings arrive every second (new documents, new products), old ones are deleted (expired listings, GDPR erasure), and queries must see a fresh, consistent view without the index being rebuilt.

Why both are hard on a GPU in particular:

| Obstacle | Why it hurts |
|---|---|
| Fixed-degree graphs | CAGRA gives every node the same out-degree (`graph_degree`, 64 by default in cuVS's Python API) so a warp does fixed work per step ([[Approximate Nearest Neighbor Search on GPUs]]). With a 1% filter, on average 0.64 of those 64 neighbors pass, and the filtered graph falls apart. |
| Batch-wide parameters | GPU search runs thousands of queries in lockstep with one beam width. A filter that is easy for one query and hard for the next forces the whole batch to the worst case ([BOA](https://arxiv.org/pdf/2609.16175)). |
| Per-query filter data | A different allowed-set per query means a different bit array per query. For 100M vectors that is 12.5 MB each (worked out below), which a batch of thousands cannot afford. |
| Static memory layout | CAGRA stores the graph as a plain $n \times d$ array of neighbor IDs. Adding a node means finding its neighbors and editing other nodes' lists; deleting one leaves dangling edges that must be repaired. |
| Concurrency | Thousands of threads inserting at once race on the same adjacency lists, and a repair after deletes needs the edges *into* a node, which a forward-only graph does not store ([GrAND](https://arxiv.org/pdf/2608.21163)). |
| GPU memory | Duplicating data per label or per partition, or keeping old and new indexes side by side during a rebuild, competes with the dataset for HBM. |

## ***Foundations***
---
*Four ideas carry the rest of the note: the three places a filter can be applied, selectivity and why low selectivity disconnects a graph, the kinds of filter that need different structures, and the kinds of update an index has to absorb.*

### Three Ways to Apply a Filter

| Strategy | What it does | Cost | Fails when |
|---|---|---|---|
| **Pre-filter + brute force** | Find every vector that passes, compute all their distances, take the top-$k$ | $O(s \cdot n)$ distances | The passing set is large (medium or high selectivity on a big dataset) |
| **Post-filter** | Run unfiltered ANN, ask for more than $k$ results, drop those that fail | about $k/s$ candidates for uniform matches; worst case $O(n)$ | The passing vectors are far from the query (the query and filter are uncorrelated) |
| **In-search (inline) filter** | Walk the graph as usual, but never admit a forbidden node into the result list | Depends on whether the filtered subgraph stays connected | Low selectivity shatters the graph |

Here $s$ is the fraction of vectors that pass. ACORN's paper gives these costs: pre-filtering "scales poorly, becoming inefficient for medium to high selectivity predicates on large datasets", and post-filtering costs $O(\log n + K/s)$ for uniformly spread matches and $O(n)$ in the worst case ([ACORN](https://arxiv.org/html/2403.04871v1)).

*In plain English: post-filtering a 1%-selective query for $k = 10$ means fetching about 1,000 candidates and hoping 10 survive. If the 10 true answers are not near the query in the unfiltered sense, they are not in the 1,000 either.*

### Selectivity and Why Graphs Shatter

Take a graph where every node has $R$ out-edges and a filter that lets through a random fraction $s$ of nodes. The expected number of allowed neighbors per node is

$$E[\text{allowed neighbors}] = R \cdot s$$

*In plain English: each node keeps only the edges that land on allowed nodes, so its useful degree shrinks in proportion to the filter.*

Worked example: $R = 64$, the `graph_degree` default in cuVS's Python API ([cuVS Python API](https://docs.nvidia.com/cuvs/api-reference/python-api-neighbors-cagra); the cuVS CAGRA index page lists 32, which halves every number below).

| Selectivity $s$ | Allowed neighbors per node | What happens |
|---|---|---|
| 50% | 32 | Plenty of paths; inline filtering works |
| 10% | 6.4 | Still navigable, but the walk needs a wider beam |
| 1% | 0.64 | Below one: most allowed nodes have no allowed neighbor; the filtered subgraph breaks into islands |

This is the whole idea behind ACORN (CPU, SIGMOD 2024): build the graph with $M \cdot \gamma$ candidate edges per node, with $\gamma = 1/s_\text{min}$, so that even at the lowest selectivity served the expected allowed degree stays above $M$; below $s_\text{min}$ it falls back to pre-filtering ([ACORN](https://arxiv.org/html/2403.04871v1)). ACORN also lets search hop through a forbidden neighbor to its neighbors (two-hop expansion), so a pruned edge can be recovered at query time. GPU systems answer the same problem differently: by widening the beam (cuVS), by building separate graphs for common labels (VecFlow), or by keeping a few edges into every partition (Garfield, GRAB-ANNS).

### Kinds of Filter

| Kind | Structure it suggests | GPU work |
|---|---|---|
| **Single label**, few labels with many members | One graph per label | VecFlow's IVF-Graph |
| **Single label**, many rare labels | Brute force over that label's list | VecFlow's IVF-BFS |
| **Multi-label AND / OR** | Search the rarest label, check the rest per candidate; or search each label and merge | VecFlow's predicate function |
| **Numeric range** on one attribute | Sort by attribute, build a segment-tree-like hierarchy of neighbor sets | FROG |
| **Multi-attribute range** | Grid of cells, a graph per cell, cross-cell edges | Garfield, GRAB-ANNS |
| **Arbitrary predicate** | A bitset or a function evaluated per candidate | cuVS bitset, bitmap, Bloom, Roaring, filter UDF |

Filtered-DiskANN (Gollapudi et al., WWW 2023) is the CPU reference for label filters: two graph algorithms that connect points by both vector geometry and their label sets, one built incrementally (FilteredVamana, which also supports streaming) and one built in batch (StitchedVamana) ([paper record](https://dcreager.net/papers/Gollapudi2023/)). Most GPU papers compare against one of the two.

### Kinds of Update

| Update | Easy in | Hard in | Why |
|---|---|---|---|
| **Insert** | IVF (append to the nearest list) | Graphs | A new node needs neighbors (a search), and its neighbors need a reverse edge to it (an edit plus a prune) |
| **Delete** | Any index, *lazily*: mark a tombstone and filter it at search time | Graphs, *physically* | Edges into the deleted node must be redirected, and finding them needs a reverse index |
| **Update a vector** | Delete then insert | Same as both | |
| **Merge two indexes** | IVF (concatenate lists if centroids are shared) | Graphs | Nodes in one graph have no edges to the other |

Lazy deletion is the bridge between the two halves of this note: a tombstone is just a filter. Every index that supports a "not deleted" bitset at search time supports deletes, at the cost of recall that slowly drops as tombstones pile up ([SVFusion](https://arxiv.org/html/2601.08528v1)).

FreshDiskANN (Singh et al., 2021) is the CPU reference for streaming graph indexes: "thousands of concurrent real-time inserts, deletes and searches per second each" while "retaining >95% 5-recall@5", with a "5-10x reduction in the cost of maintaining freshness" ([FreshDiskANN](https://arxiv.org/abs/2105.09613)).

## ***How We Got Here***
---
*GPU vector search started as a static, unfiltered problem and has been catching up to what vector databases need: CPU research solved filters and updates first, then GPU libraries added bitsets, and 2025 to 2026 brought GPU-native filtered and streaming designs.*

```mermaid
timeline
    title Filtered and streaming vector search
    2017 : Faiss GPU, static and unfiltered
    2021 : FreshDiskANN, streaming graph on CPU
    2023 : Filtered-DiskANN (WWW), label filters on CPU
         : CAGRA, fixed-degree GPU graph
    2024 : ACORN (SIGMOD), predicate-agnostic filters on CPU
    2025 : cuVS CAGRA keeps recall at 99% filtered (Jul)
         : VecFlow preprint, label filters on GPU (Jun)
    2026 : SVFusion, CPU-GPU streaming (Jan)
         : Garfield and GRAB-ANNS, range filters on GPU (Apr)
         : cuVS 26.08 Bloom filters and filter UDFs
         : GrAND and FROG (Aug), BOA (Sep)
         : cuVS 26.10 Roaring filters, fast merge
```

- **Static era.** Faiss's GPU engine (2017) and CAGRA (ICDE 2024) were designed around a fixed dataset and no predicate; see [[Approximate Nearest Neighbor Search on GPUs]].
- **CPU research first.** FreshDiskANN (2021) showed a graph could take live inserts and deletes; Filtered-DiskANN (2023) and ACORN (2024) showed how to keep a graph navigable under label and arbitrary filters.
- **Bitsets on the GPU.** cuVS (and RAFT before it) took a bit array, one bit per vector, into search: "0 means that the corresponding vector will be filtered", and pre-filtering is "the main method used in all of the vector indexes" ([cuVS filtering docs](https://docs.rapids.ai/api/cuvs/legacy/filtering/)).
- **Recall under heavy filters.** In July 2025 NVIDIA said CAGRA's improved prefiltering "now achieves high recall even when most of the vectors (99%, for example) have been excluded" ([NVIDIA, Jul 2025](https://developer.nvidia.com/blog/optimizing-vector-search-for-indexing-and-real-time-retrieval-with-nvidia-cuvs/)).
- **GPU-native filtered indexes.** VecFlow (preprint Jun 2025, SIGMOD '26), with two NVIDIA authors, made label filtering a first-class GPU index. 2026 brought range filters: Garfield and GRAB-ANNS (April), FROG (August), BOA (September).
- **GPU-native updates.** SVFusion (January 2026) split a streaming graph across GPU, CPU and disk; GrAND (August 2026) kept the whole streaming graph on the GPU. cuVS added `merge` (filters for merge in 26.04, fast merge in 26.10) and `update_dataset` (26.10) ([cuVS releases](https://www.github.com/rapidsai/cuvs/releases)).

## ***How It Works***
---
*First the building blocks every GPU library has (filter data structures and filtered graph search), then the purpose-built filtered indexes, then how indexes absorb inserts, deletes and merges.*

### Filter Representations on the GPU

Every filtered search kernel asks one question per candidate ID: *is this vector allowed for this query?* The answer must be cheap, because it is asked for every neighbor the walk touches. The options trade memory against lookup cost and exactness:

| Representation | Memory | Lookup | Exact? | Per-query? | In cuVS |
|---|---|---|---|---|---|
| **Bitset** (1 bit per vector) | $n/8$ bytes | One load and a shift | Yes | No, shared by the batch | `bitset_filter` ([docs](https://docs.rapids.ai/api/cuvs/legacy/filtering/)) |
| **Bitmap** (a bitset per query) | $q \cdot n/8$ bytes | Same, indexed by query row | Yes | Yes | `bitmap_filter`, shown with brute force ([docs](https://docs.rapids.ai/api/cuvs/legacy/filtering/)) |
| **Bloom filter** over the allowed set | about 10 bits per *allowed* vector for 1% false positives | $k$ hashes and $k$ bit loads | No: false positives let forbidden vectors through | Can be | CAGRA, cuVS 26.08 ([PR 2236](https://github.com/rapidsai/cuvs/pull/2236)) |
| **Roaring bitmap** | Compressed: sorted 16-bit arrays for sparse chunks, 8 kB bitmaps for dense ones, runs for ranges | Find the chunk, then a binary search or a bit test | Yes | Can be | CAGRA, cuVS 26.10 ([releases](https://www.github.com/rapidsai/cuvs/releases)) |
| **Filter function (UDF)** | None beyond your own data | Whatever your function does | Up to you | Up to you | CAGRA, JIT-LTO, cuVS 26.08 |

How a bitset check looks inside a kernel:

```cuda
__device__ bool allowed(const uint32_t* bits, uint32_t id) {
  uint32_t word = bits[id >> 5];   // which 32-bit word holds this ID
  return (word >> (id & 31)) & 1u; // pick the bit inside that word
}
```

- `id >> 5` divides the ID by 32, giving the index of the 32-bit word that holds its bit.
- `bits[...]` is one global (usually L2-cached) load; nearby IDs share a word.
- `id & 31` is the bit position inside the word; shifting right and masking with 1 returns 0 or 1.
- cuVS's convention is that 1 means allowed and 0 means filtered out ([cuVS CAGRA guide](https://docs.nvidia.com/cuvs/user-guide/api-guides/indexing-guide/cagra)).

**Roaring bitmaps** (Lemire, Ssi-Yan-Kai & Kaser) split the 32-bit ID space into chunks of $2^{16}$ IDs keyed by the top 16 bits. A chunk with no more than 4,096 members is an **array container** (sorted 16-bit values); a denser chunk is a **bitmap container** of 1,024 64-bit words (8 kB); runs of consecutive IDs become **run containers** of (start, length) pairs ([Roaring paper](https://ar5iv.labs.arxiv.org/html/1603.06549)). Tenant or date filters often select contiguous ID ranges, which run containers store almost for free.

**Bloom filters** hash each allowed ID into $k$ positions of an $m$-bit array. A query hashes the candidate and tests the same $k$ bits: any zero means "definitely not allowed", all ones means "probably allowed". The false-positive rate with $n_a$ allowed IDs is

$$p \approx \left(1 - e^{-k n_a / m}\right)^k$$

*In plain English: the more bits per allowed item, the fewer collisions; with 10 bits per item and 7 hash functions, about 1 in 120 forbidden vectors slips through.* cuVS builds its Bloom filter on NVIDIA's cuCollections library and sizes it from a target false-positive rate; a reviewer noted that undersized filters "invalidate the requested FPR and can reduce CAGRA recall" ([PR 2236](https://github.com/rapidsai/cuvs/pull/2236)). A false positive means a forbidden vector can appear in the results unless the caller re-checks the final $k$.

**Filter functions.** cuVS 26.08 added "JIT-LTO based filter UDF support for CAGRA" ([releases](https://www.github.com/rapidsai/cuvs/releases)): the user writes a CUDA device function, cuVS compiles it at run time and link-time-optimizes it into the search kernel (see [[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches|Runtime Compilation Toolchain]]), so the check costs no indirect call. The guide is explicit about the limits: a filter UDF "cannot control graph traversal, access PQ/VPQ or graph internals, or change distance computation", and because "UDF selectivity cannot be inferred from arbitrary CUDA source", the caller should pass a filtering rate ([cuVS CAGRA guide](https://docs.nvidia.com/cuvs/user-guide/api-guides/indexing-guide/cagra)).

### Worked Example: What a Filter Costs in Memory

Dataset: $n = 10^8$ vectors. Filter: one tenant owning $n_a = 10^6$ of them ($s = 1\%$). Batch: 1,000 queries.

| Representation | Size | Arithmetic |
|---|---|---|
| Bitset, shared by the batch | 12.5 MB | $10^8 / 8$ bytes |
| Bitmap, one row per query | 12.5 GB | $1{,}000 \times 12.5$ MB |
| Sorted list of allowed IDs | 4 MB | $10^6 \times 4$ bytes |
| Bloom filter, 10 bits per allowed ID, $k = 7$ | 1.25 MB, about 0.8% false positives | $10^6 \times 10 / 8$; $p = (1 - e^{-0.7})^7 \approx 0.5034^7 \approx 0.0082$ |
| Roaring, tenant's IDs spread uniformly | about 2 MB | $10^8 / 2^{16} \approx 1{,}526$ chunks; about 655 IDs each, so array containers of $655 \times 2 \approx 1.3$ kB |
| Roaring, tenant's IDs contiguous | a few bytes per chunk | one run per chunk |

*In plain English: a shared bitset is fine when the whole batch uses one filter, but per-query filters on a large dataset need a representation sized to the allowed set, not to the dataset.* At 1,000 per-query bitmaps the filter alone would take 15% of an 80 GB H100 ([NVIDIA](https://www.nvidia.com/en-us/data-center/h100/)). This is the case Bloom and Roaring filters address.

### Filtered CAGRA in cuVS

cuVS's own docs are candid about where filtered CAGRA fits: it "can work well for moderately small filters", while for filters that remove 80% to 99% of vectors "it is preferred to use brute-force with pre-filtering instead" ([cuVS CAGRA index page](https://docs.rapids.ai/api/cuvs/stable/_sources/indexes/cagra.rst.txt)). What changes with the filter:

- **The beam widens.** "A filter hides some vectors from the search result, so CAGRA may need to explore more of the graph", and "CAGRA can adjust `itopk_size` internally based on the filtering rate"; setting `filtering_rate` to 0.0 turns this off ([cuVS CAGRA guide](https://docs.nvidia.com/cuvs/user-guide/api-guides/indexing-guide/cagra)). `itopk_size` is the length of CAGRA's internal candidate list, so this is post-filtering's "fetch about $k/s$" idea applied to the beam.
- **Results are approximate.** "filtered results are not guaranteed to match exact brute-force filtered search" (same guide).
- **Very selective filters go exact.** The same page says that by default CAGRA hands the filter to pre-filtered brute force once more than 90% of the index is filtered out ([cuVS CAGRA index page](https://docs.rapids.ai/api/cuvs/stable/_sources/indexes/cagra.rst.txt)). cuVS 26.10's Lucene integration added an "exact search fallback for very selective filters", and brute force got a scatter-gather path and fixed "filtered-search dispatch thresholds" ([releases](https://www.github.com/rapidsai/cuvs/releases)).

Using a bitset filter in C++, condensed from the cuVS docs ([cuVS filtering docs](https://docs.rapids.ai/api/cuvs/legacy/filtering/)):

```cpp
auto removed = raft::make_device_vector<uint32_t, uint32_t>(res, n_removed);
raft::copy(removed.data_handle(), removed_host.data(), n_removed, stream);
cuvs::core::bitset<uint32_t, uint32_t> bits(res, removed.view(), index.size());
auto filter = filtering::bitset_filter(bits.view());
cagra::search(res, search_params, index, queries, neighbors, distances, filter);
```

- Line 1 allocates a device array for the IDs to exclude.
- Line 2 copies those IDs from the host on the library's stream.
- Line 3 builds a bitset sized to the index, with the listed IDs cleared.
- Line 4 wraps the bitset as a filter object the search templates understand.
- Line 5 runs CAGRA search; every candidate is checked against the bitset before it can enter the results.

The same pattern with the IDs of deleted vectors is how a cuVS user implements deletes today.

### Worked Example: Brute Force Over the Passing Set

When is "just brute-force the allowed vectors" good enough? Data: $10^8$ vectors of $d = 128$ in fp16 (256 bytes each). Filter: $s = 1\%$, so $10^6$ allowed vectors. GPU: H100 SXM, 3.35 TB/s HBM ([NVIDIA](https://www.nvidia.com/en-us/data-center/h100/)).

$$t_\text{scan} \ge \frac{s \cdot n \cdot d \cdot b}{\text{BW}} = \frac{10^6 \times 128 \times 2\ \text{B}}{3.35 \times 10^{12}\ \text{B/s}} \approx 76\ \mu\text{s}$$

*In plain English: reading 256 MB of allowed vectors takes at least 76 microseconds, however many queries share them.* At $s = 0.01\%$ (10,000 vectors) it is under a microsecond of bandwidth and launch overhead dominates; at $s = 10\%$ it is 0.76 ms per batch, slower than a good graph search. A batch of queries with the *same* filter turns the scan into a GEMM with reuse (see [[Roofline Model and Arithmetic Intensity]]); queries with *different* filters each read their own subset. That crossover is why every system in this note routes very selective queries to brute force and the rest to a graph, and why VecFlow tunes its routing threshold offline.

### Label-Centric Indexes: VecFlow

VecFlow (Xi, Mo, Karsin, Chirkin, Li & Zhang; UIUC, NVIDIA and Microsoft; SIGMOD '26) treats each label's member list like an IVF posting list and picks the search method per label ([VecFlow](https://arxiv.org/html/2506.00812v1)):

```mermaid
flowchart LR
    Q[Query + label l] --> R{"size of label l<br/>below T?"}
    R -- "yes: rare label" --> B["IVF-BFS<br/>fused distance + block top-k<br/>over the label's vectors"]
    R -- "no: common label" --> G["IVF-Graph<br/>CAGRA graph for label l<br/>local IDs mapped to one shared copy"]
    B --> K[top-k]
    G --> K
```

- **Routing.** A label is high-specificity (common) or low-specificity (rare) by the size of its member list against a threshold $T$, chosen by offline profiling; the experiments use $T = 2000$.
- **Common labels: IVF-Graph.** Each gets its own CAGRA graph with *local* vertex IDs and a local-to-global map, all compacted into one structure, over a single global copy of the vectors. The paper calls this "redundancy-bypassing": no vector is duplicated per label, and no index is switched per query.
- **Rare labels: IVF-BFS.** Vectors are laid out interleaved in groups of 32 to match a warp, and one CUDA block per query fuses distance computation with block-level top-k (built on cuVS IVF-Flat). These vectors *are* duplicated once per rare label they carry.
- **Small batches.** Under about 100 queries, a [[Persistent Kernels and Stream-K|persistent kernel]] takes queries from atomic ring buffers, avoiding launch and host synchronization; average QPS gains of 5.68x (SIFT) and 6.72x (YFCC) at single-batch.
- **Multi-label queries.** OR searches each label and merges. AND searches the least specific label and checks the rest with a predicate that binary-searches each point's sorted label array; for common labels a "parallel" policy instead searches every label and merges, which wins above 90% recall.

Memory: at 100M points ($D = 128$, fp32, graph degree term $R' = 16$) the paper estimates 73.67 GB against 71.53 GB for one CAGRA index. Without redundancy-bypassing, per-label graphs on YFCC took 10.8x the memory of one graph; with it, 1.45x (SIFT-1M) to 1.89x (WIKI-1M). Sharing the vectors costs about 11.6% throughput (4.7M vs 5.3M QPS at recall 0.925) for 45% of the memory.

Results (A100 40 GB unless noted):

| Dataset | VecFlow | Baselines |
|---|---|---|
| SIFT-1M, 50 labels | 5M QPS at 90% recall | StitchedVamana 37K QPS at 90% |
| YFCC-10M, 200K labels | 2.6M QPS at 90% recall | IVF² 48K QPS; CAGRA post- and inline-filtered stay below 80% recall |
| WIKI-1M, multi-label AND | 150K QPS at 90% recall | CAGRA post/inline near 0% recall |
| Production recsys, 4M x 64 | 6.51M QPS at 92% recall | CAGRA post-filter 53% recall at 175K QPS |

On a GH200 it ran 1.6 to 2x faster than on the A100. The cost is build time: slower than one CAGRA build, and on YFCC slower than CPU FilteredVamana.

### Range Filters: Garfield, FROG, GRAB-ANNS and BOA

A label filter selects a fixed group; a range filter `lo <= attr <= hi` selects a different contiguous slice of the attribute order for every query, so per-filter graphs are impossible. The 2026 GPU designs all partition by attribute and keep a few edges across partitions:

| System | Index idea | Search idea | Hardware | Reported result |
|---|---|---|---|---|
| **Garfield** (Li et al., Zhejiang; PVLDB vol. 20) | Grid of cells over $p$ attributes (quantile-balanced); a local CAGRA graph per cell; each node keeps 2 neighbors in every other cell, so storage stays $O(n(d + lS))$ | Visit only cells that overlap the query box, ordered by an estimator; cross-cell edges give the next cell's entry points; very selective queries fall back to a global graph; out-of-core mode streams cells from host memory | RTX 3090 | 4.6 to 32.9x iRangeGraph and 77.2 to 235.8x ACORN at recall 0.9 (single attribute); 1.4 to 2.6x a CAGRA post-filter baseline ([Garfield](https://arxiv.org/html/2604.20121v2)) |
| **FROG** (Cui et al.; PVLDB) | Sort by attribute; a segment-tree hierarchy where each vertex stores fixed-size neighbor sets per layer ($n \times H \times m$); neighbors chosen by a "fusion distance" that favors attribute-close points | Locate the layers that match the range; compact valid neighbors with warp `ballot`/`popc`; lazy visited-hash check | RTX 5090, fp16 | 14.7 to 37.7x 44-core CPU baselines and 4.5 to 7.6x the strongest GPU baseline at recall@10 = 0.9; builds 2.4 to 14.8x faster than the previous GPU method ([FROG](https://arxiv.org/pdf/2608.16491)) |
| **GRAB-ANNS** (Zhao et al., Zhejiang; preprint) | Buckets by scalar value, stored contiguously; dense in-bucket edges plus sparse remote edges from a global CAGRA-style graph; appends for inserts | A range becomes a bucket selection; out-of-range candidates dropped by a scalar check before any distance | RTX 3090 Ti | Median 4.21x (1.29 to 9.91x) a filtered-CAGRA baseline; up to 240x CPU SeRF in one setting; experiments up to 10M vectors ([GRAB-ANNS](https://arxiv.org/pdf/2604.16402)) |
| **BOA** (Tumpa & Gupta, UC Riverside) | Plain attribute-unaware Vamana graph; PQ codes on the GPU, graph and vectors on the CPU | Every query starts with beam 10; a confidence test resolves most; survivors re-run with a wider beam. Violated predicates add a distance penalty instead of a hard drop | A100 80 GB + 2x EPYC 7543 | 7 to 12.5x a fixed beam of 500, at 94.05 to 99.96% recall@10 ([BOA](https://arxiv.org/pdf/2609.16175)) |

Two different lessons. Garfield, FROG and GRAB-ANNS change the **index** so the filtered region stays connected. BOA changes the **batch**: it observed that more than half of queries are solved with a beam of 50 or less, so a GPU batch that runs everyone at the worst-case beam wastes most of its work. That idea applies to any filtered GPU search, not just ranges.

### Inserts, Deletes and Merges

What cuVS CAGRA offers as of 26.10 ([cuVS CAGRA guide](https://docs.nvidia.com/cuvs/user-guide/api-guides/indexing-guide/cagra), [releases](https://www.github.com/rapidsai/cuvs/releases)):

| Operation | What it does | Notes |
|---|---|---|
| `extend` | Adds new rows to the graph | "The caller owns dataset concatenation": put old and new vectors in one padded device array, pass the first new row; extend "only grows the graph and rebinds the index to that view". fp16 support added in 26.04. |
| `update_dataset` | Attaches a different dataset view to an existing graph | Added in 26.10; used after loading a saved graph or replacing compressed data |
| `merge` | Combines several indexes into one | Rebuilds over the combined data, or uses the "Fastener" algorithm when its preflight checks pass (the default `AUTO` picks); filters supported since 26.04; "Fast CAGRA Index Merge" in 26.10; Bloom filters not supported in merge |
| Delete | Not an index operation | Done as a search-time bitset of live vectors, then a periodic rebuild or merge |

IVF indexes (IVF-Flat, IVF-PQ) `extend` by appending to the nearest list; the centroids stay fixed, so a drifting data distribution slowly unbalances the lists.

This is the **LSM pattern** from databases (see [[LSM Trees]]): absorb new data in small structures, mark deletes as tombstones, and merge in the background. Lucene, which builds segments and merges them, is the natural host, and cuVS 26.10 changed the Lucene integration to "Merge CAGRA indexes on the GPU instead of rebuilding from vectors".

### GPU-Native Streaming Updates: GrAND

GrAND (Venkatasubba, Deshpande, S. & Vedurada, IIT Hyderabad; PVLDB vol. 20) keeps one graph that is updated in place on the GPU, for both Vamana and CAGRA ([GrAND](https://arxiv.org/pdf/2608.21163)):

```mermaid
flowchart TB
    subgraph Ins["Insert batch"]
        I1["GPU search finds<br/>candidate neighbors"] --> I2["Reverse edges appended<br/>to per-node scratch buffers (atomics)"]
        I2 --> I3["Each dirty node pruned once,<br/>one thread block per node"]
    end
    subgraph Del["Delete batch"]
        D1["Build reverse graph (CSR)<br/>for this batch only"] --> D2["Find nodes with edges<br/>into deleted nodes"]
        D2 --> D3["Replace those edges in place<br/>(CAGRA: find-and-replace)"]
    end
```

- **Batch the repair.** Affected nodes are collected and pruned once per batch instead of once per inserted point, which removes repeated distance work.
- **No locks.** During rebuild each adjacency list has a single owner, so fine-grained locks are unnecessary; for CAGRA a find-and-replace of neighbors with "last-writer-wins" is enough.
- **Reverse graph on demand.** A forward-only graph cannot answer "who points to me?". GrAND builds a reverse graph in CSR form on the GPU for each delete batch rather than maintaining one permanently or scanning everything.
- **No background consolidation.** One continuously repaired graph, plus a preallocated memory pool, replaces the "mark deleted now, rebuild later" approach of FreshDiskANN-style systems.

Results over seven datasets (1M to 100M points) and five workloads (sliding window, interleaved, expiration time, clustered, insert-heavy): overall throughput 2.2 to 8.7x SVFusion and 6.5 to 25.4x FreshDiskANN-GPU; GrAND-CAGRA's average overall gain was 8.76x over SVFusion, and its insert throughput averaged 20.29x SVFusion. At 100M with consolidation off, the baselines lost recall (7% for SVFusion, 21% for FreshDiskANN-GPU on one workload). The limits: the data must fit in GPU memory, with no compression or CPU tier; and at 100M, finding in-neighbors dominated GrAND-CAGRA's delete cost.

### Hybrid CPU-GPU Streaming: SVFusion

SVFusion (Peng et al., Zhejiang University and Huawei; arXiv Jan 2026) takes the opposite position: the full graph and vectors live in CPU DRAM, cold vectors spill to SSD, and the GPU caches hot vectors and subgraphs ([SVFusion](https://arxiv.org/html/2601.08528v1)).

- **Search** starts on the GPU; a cache miss either promotes the vector to the GPU or computes that distance on the CPU, decided by a workload-aware placement policy that weighs expected future accesses (recent frequency, in-degree) against transfer cost.
- **Inserts** use GPU search for candidates and the CPU for reverse edges.
- **Deletes** are lazy (a bitset), with local repair for nodes with many deleted neighbors and a background consolidation once about 20% is deleted; versioned neighbor lists and snapshots keep searches consistent.
- On one A100 40 GB over PCIe 3.0, with datasets from 35M to 1B vectors: 20.9x average search throughput and 3.5x average insert throughput over FreshDiskANN and HNSW, p99 latency held at 16.5 ms (search) and 45.3 ms (insert) where baselines exceeded 900 ms, at 91 to 96% recall@10.

GrAND is faster when everything fits in HBM; SVFusion is the design for datasets that do not. See [[Coherent CPU-GPU Superchips]] for hardware that narrows the gap between the two.

### Choosing a Strategy

| Situation | Reach for | Why |
|---|---|---|
| One filter for a whole batch, any selectivity above a few % | cuVS bitset with CAGRA; let `itopk_size` adapt | Cheapest; CAGRA widens its beam automatically |
| Very selective filter (passing set small enough to scan quickly) | Brute force over the passing IDs | Exact, and cheaper than walking a broken graph |
| Different filter per query, large dataset | Bloom (re-check results) or Roaring filters | Sized to the allowed set, not the dataset |
| Many queries on equality labels with skewed frequencies | Label-centric index (VecFlow design) | Graph per common label, brute force for rare ones |
| Numeric or multi-attribute ranges | Attribute-partitioned graph (Garfield, FROG, GRAB-ANNS) | Filtered region stays connected |
| Mixed easy and hard filters in one batch | Adaptive beam (BOA idea) | Do not run every query at the worst-case beam |
| Live deletes, low churn | Tombstone bitset, periodic rebuild or `merge` | Simple; recall decays slowly |
| High churn, data fits in HBM | GPU-native in-place updates (GrAND design) | Avoids rebuilds and tombstone build-up |
| High churn, data larger than HBM | CPU-GPU tiered graph (SVFusion design) | GPU as a cache for hot parts |

## ***Where It Is Now***
---
*As of November 2026: cuVS covers the building blocks (bitset, bitmap, Bloom, Roaring and UDF filters; extend, merge and update_dataset), while purpose-built filtered and streaming GPU indexes are still research code compared on 1M to 100M-vector benchmarks.*

**Libraries**

- **cuVS v26.10 (Oct 8, 2026)**: Roaring Bitmap filter in CAGRA, fast CAGRA index merge, `update_dataset` for CAGRA, Lucene's exact fallback for very selective filters and GPU-side CAGRA merges, and brute-force filtered-search fixes. **v26.08 (Aug 5, 2026)**: CAGRA Bloom filter and JIT-LTO filter UDFs. **v26.06 (Jun 4, 2026)**: `search_with_filter` for CAGRA in the Rust API. **v26.04 (Apr 8, 2026)**: filters for `cagra::merge`, fp16 `extend` ([cuVS releases](https://www.github.com/rapidsai/cuvs/releases)).
- **No physical delete in CAGRA**: the cuVS CAGRA guide documents extend, merge and update but no delete; deletes are still filters ([cuVS CAGRA guide](https://docs.nvidia.com/cuvs/user-guide/api-guides/indexing-guide/cagra)).
- Filtered search in Faiss's cuVS indexes, and the vector databases built on cuVS, sit on the same bitset path; see [[Approximate Nearest Neighbor Search on GPUs]].

**Research, 2026**

- **Label filters:** VecFlow (SIGMOD '26) is the reference GPU design.
- **Range filters:** Garfield (PVLDB vol. 20), FROG (PVLDB, Aug 2026 preprint), GRAB-ANNS (Apr 2026 preprint), BOA (Sep 2026 preprint). Each benchmarks against a different set of baselines on mostly 1M-scale datasets, so their headline speedups are not comparable with each other.
- **Streaming:** GrAND (PVLDB vol. 20, Aug 2026 preprint) for in-HBM graphs, SVFusion (Jan 2026 preprint) for tiered ones.
- **On CPU**, ACORN and Filtered-DiskANN remain the usual baselines, and most GPU papers report 1 to 2 orders of magnitude over them at recall 0.9.

## ***Trade-offs & Open Problems***
---
*Every design here buys filtered or fresh results with memory, build time, or recall. The open questions are about combining them: filters and updates and compression and out-of-core data, all at once.*

| Trade-off | Detail |
|---|---|
| Memory vs recall under filters | Per-label graphs and cross-partition edges keep recall high but cost memory (VecFlow 1.45 to 1.89x one graph; VecFlow's rare-label lists duplicate vectors 3.54x on YFCC). |
| Build time | VecFlow builds slower than CAGRA; Garfield and FROG report faster builds than CPU range indexes, but not than an unfiltered CAGRA. |
| Fixed beam vs per-query difficulty | GPU batches favor one beam width; filters make query difficulty vary widely (BOA). |
| Exactness of filter structures | Bloom filters save memory but admit forbidden vectors; the false-positive rate must be sized correctly or recall and correctness suffer. |
| Generality of filters | UDF filters accept any predicate but cannot steer traversal; structures that steer traversal (labels, ranges) only support their own predicate type. |
| Tombstones vs repair | Lazy deletes are cheap but recall falls as tombstones accumulate; in-place repair needs reverse edges and batch-level work. |
| HBM capacity | GrAND assumes the dataset fits on the GPU; filtered and streaming designs rarely combine with PQ or RaBitQ compression yet. |

Open problems:

- **Filters plus updates plus compression.** No published GPU system yet combines label or range filtering, streaming inserts and deletes, and compressed codes in one index; the 2026 papers each do one or two.
- **Arbitrary predicates that steer the walk.** ACORN-style "keep enough edges for any filter" ideas have not been carried to fixed-degree GPU graphs in a library.
- **Consistency.** Search during concurrent GPU updates is mostly "last writer wins"; snapshot semantics like SVFusion's are expensive.
- **Benchmarks.** Results use different datasets, GPUs (RTX 3090 to GH200), recall targets and baselines, and most are at 1M to 10M vectors. Treat every speedup in this note as the authors' own measurement, not a ranking.

## ***Resources***
---
*Primary sources first: the cuVS docs and release notes for what the library actually does, then the papers for each design.*

**Library documentation**

- [cuVS filtering guide](https://docs.rapids.ai/api/cuvs/legacy/filtering/): bitset and bitmap filters, prefiltering, C++ examples.
- [cuVS CAGRA index page](https://docs.rapids.ai/api/cuvs/stable/_sources/indexes/cagra.rst.txt): when to use filtered CAGRA vs pre-filtered brute force, and the default 90% hand-off.
- [cuVS CAGRA indexing guide](https://docs.nvidia.com/cuvs/user-guide/api-guides/indexing-guide/cagra): filtering rate and `itopk_size`, filter UDF limits, `extend`, `update_dataset`, `merge` and Fastener.
- [cuVS release notes](https://www.github.com/rapidsai/cuvs/releases): dated record of filters, merge and update features.
- [cuVS PR 2236, CAGRA Bloom filter](https://github.com/rapidsai/cuvs/pull/2236).
- [NVIDIA, Optimizing Vector Search for Indexing and Real-Time Retrieval with cuVS (Jul 2025)](https://developer.nvidia.com/blog/optimizing-vector-search-for-indexing-and-real-time-retrieval-with-nvidia-cuvs/).

**GPU filtered search**

- [Xi et al., VecFlow (SIGMOD '26)](https://arxiv.org/html/2506.00812v1)
- [Li et al., Garfield: multi-attribute range-filtered ANN on GPUs (PVLDB vol. 20)](https://arxiv.org/html/2604.20121v2)
- [Cui et al., FROG: range-filtering ANN on GPUs](https://arxiv.org/pdf/2608.16491)
- [Zhao et al., GRAB-ANNS: GPU-native bucketing](https://arxiv.org/pdf/2604.16402)
- [Tumpa and Gupta, BOA: beamwidth online adaptation for filtered ANNS on a GPU](https://arxiv.org/pdf/2609.16175)

**GPU streaming**

- [Venkatasubba et al., GrAND (PVLDB vol. 20)](https://arxiv.org/pdf/2608.21163)
- [Peng et al., SVFusion: CPU-GPU co-processing for real-time vector search](https://arxiv.org/html/2601.08528v1)

**CPU foundations**

- [Patel et al., ACORN (SIGMOD 2024, PACMMOD vol. 2 no. 3)](https://arxiv.org/html/2403.04871v1): pre- and post-filter costs, predicate subgraph traversal.
- [Gollapudi et al., Filtered-DiskANN: Graph Algorithms for Approximate Nearest Neighbor Search with Filters (WWW 2023)](https://dcreager.net/papers/Gollapudi2023/)
- [Singh et al., FreshDiskANN (2021)](https://arxiv.org/abs/2105.09613)
- [Lemire, Ssi-Yan-Kai and Kaser, Consistently faster and smaller compressed bitmaps with Roaring](https://ar5iv.labs.arxiv.org/html/1603.06549)

**Hardware figures**

- [NVIDIA H100](https://www.nvidia.com/en-us/data-center/h100/): 80 GB HBM, 3.35 TB/s (SXM).

## ***Related Notes***
---
*The parent note on GPU vector search, the kernels this note leans on, and the database ideas behind filters and streaming.*

- [[Approximate Nearest Neighbor Search on GPUs]] — The parent note: brute force, IVF-PQ, CAGRA, compression and libraries.
- [[Vector Quantization Kernels for Search]] — PQ, binary and RaBitQ scan kernels that a compressed filtered index would use.
- [[Top-k and Sampling Kernels]] — The block-level top-k fused into VecFlow's brute-force path.
- [[Persistent Kernels and Stream-K]] — VecFlow's small-batch persistent search loop.
- [[Warp Divergence and Warp-Level Primitives]] — `ballot` and `popc` compaction of valid neighbors in FROG.
- [[Memory Coalescing]] — Warp-interleaved vector layouts for rare-label scans.
- [[Roofline Model and Arithmetic Intensity]] — Why brute force over a shared filter reuses data and per-query filters do not.
- [[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches|Runtime Compilation Toolchain]] — JIT-LTO behind cuVS filter UDFs.
- [[CUDA Memory Model and Atomics]] — Atomic appends and lock-free adjacency updates in GrAND.
- [[Dynamic and Streaming Graphs on GPUs]] — General GPU dynamic-graph structures; GrAND is the vector-search case.
- [[Sorting and Hashing on GPUs]] — Visited hash tables and sorted label arrays.
- [[GPU Databases and Dataframes]] — Filters and vector search as database operators.
- [[Coherent CPU-GPU Superchips]] — Large CPU memory for tiered designs like SVFusion.
- [[Bloom and Range Filters]] — Bloom filter math and range filters in storage engines.
- [[LSM Trees]] — The tombstone-and-merge pattern that CAGRA merge and Lucene segments follow.
- [[Secondary Indexes]] — The database view of indexing by attribute, which filtered vector search combines with similarity.
