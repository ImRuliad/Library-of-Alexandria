---
tags:
  - gpu-programming
  - libraries
  - cuda
  - gnn
  - temporal-graphs
  - dynamic-graphs
  - tgn
  - tgat
  - inference-serving
  - incremental-computation
  - streaming
status: complete
sources:
  - https://arxiv.org/abs/2603.21090
  - https://arxiv.org/html/2603.21090
  - https://ar5iv.arxiv.org/html/2006.10637
  - https://arxiv.org/pdf/2006.10637
  - https://ar5iv.labs.arxiv.org/html/2002.07962
  - https://snap.stanford.edu/jodie
  - https://arxiv.org/abs/2011.11545
  - https://ar5iv.labs.arxiv.org/html/2203.14883
  - https://www.vldb.org/pvldb/vol15/p1572-zhou.pdf
  - https://github.com/amazon-research/tgl
  - https://ppopp23.sigplan.org/details/PPoPP-2023-papers/27/TGOpt-Redundancy-Aware-Optimizations-for-Temporal-Graph-Attention-Networks
  - https://experts.illinois.edu/en/publications/tglite-a-lightweight-programming-framework-for-continuous-time-te/
  - https://tglite.readthedocs.io/en/latest/tutorial/tblock.html
  - https://arxiv.org/pdf/2307.07649
  - https://arxiv.org/html/2402.15113v2
  - https://www.arxiv.org/pdf/2402.05396
  - https://arxiv.org/pdf/2307.01026
  - https://arxiv.org/html/2510.07586v1
  - https://pytorch-geometric.readthedocs.io/en/2.7.0/_modules/torch_geometric/nn/models/tgn.html
  - https://arxiv.org/pdf/2205.13084
  - https://arxiv.org/pdf/2203.05095
  - https://builder.aws.com/content/3GOhzaJTDuyVJkggyy7ZfAWDgku/detecting-fraud-in-real-time-with-temporal-graph-networks-on-aws-part
  - https://arxiv.org/html/2603.20622
  - https://arxiv.org/html/2609.25814
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Memory-Based Temporal GNN Computes|What a Memory-Based Temporal GNN Computes]]
    - [[#Time Encoding|Time Encoding]]
    - [[#Training vs Serving|Training vs Serving]]
    - [[#Measuring It: Memory Footprint and the Affected Set|Measuring It: Memory Footprint and the Affected Set]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#GPU-Resident State|GPU-Resident State]]
    - [[#The Per-Batch Serving Pipeline|The Per-Batch Serving Pipeline]]
    - [[#Dirty-Node Propagation on the GPU|Dirty-Node Propagation on the GPU]]
    - [[#Removing Redundant Work Inside a Batch|Removing Redundant Work Inside a Batch]]
    - [[#Batching, Ordering and Staleness|Batching, Ordering and Staleness]]
    - [[#Drift-Aware Rebuilds|Drift-Aware Rebuilds]]
    - [[#The Production Pattern: Split Fast and Slow Paths|The Production Pattern: Split Fast and Slow Paths]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A temporal GNN keeps a small recurrent "memory" vector per node and updates it as edges stream in. Serving it well on a GPU means keeping that memory and a time-ordered adjacency on the device, updating only the nodes an edge batch touches, and recomputing embeddings only for nodes within L hops of those edges instead of the whole graph.*

- **What is being served.** Models like TGN and TGAT turn a stream of timestamped edges (a payment, a message, a click) into node embeddings used for link prediction, fraud scores or recommendations. Memory-based models (JODIE, APAN, TGN) carry a per-node state vector updated by a GRU; attention-based models (TGAT) attend over a node's most recent neighbors with a time encoding ([TGN](https://ar5iv.arxiv.org/html/2006.10637), [TGAT](https://ar5iv.labs.arxiv.org/html/2002.07962)).
- **Why serving differs from training.** Training systems (TGL, TGLite, MSPipe, DistTGL) process a fixed history in mini-batches. Serving faces an unbounded stream, needs low latency per batch, and must keep every node's embedding fresh. StreamTGN observes that existing systems reuse the training pipeline at inference, so each new batch triggers work proportional to all nodes ([StreamTGN](https://arxiv.org/abs/2603.21090)).
- **The key idea.** In an $L$-layer model a new edge can only change embeddings of nodes within $L$ hops of its endpoints. On Stack-Overflow (2.58M nodes) that affected set was about 0.1% of nodes per batch, so StreamTGN marks dirty nodes on the GPU and recomputes only those ([StreamTGN](https://arxiv.org/html/2603.21090)).
- **The numbers (authors' claims, one RTX 4090).** Refreshing all embeddings after a batch of 600 edges: 4.5x (Reddit) to 739x (Stack-Overflow) faster than TGL for TGN, up to 4,207x for TGAT. End-to-end per-batch latency including prediction and the GRU update: only 2.3x to 3.7x, because the GRU memory update alone is 53 to 67% of StreamTGN's time ([StreamTGN](https://arxiv.org/html/2603.21090)).
- **Where it is now (Dec 2026).** No vendor library serves temporal GNNs. StreamTGN is a single-version arXiv preprint (Mar 22, 2026) with no listed code. Production write-ups instead split the model: a slow batch path computes heavy embeddings into a key-value store and a fast GPU path scores each event with a light head ([BRIGHT, eBay](https://arxiv.org/pdf/2205.13084), [AWS, Jul 2026](https://builder.aws.com/content/3GOhzaJTDuyVJkggyy7ZfAWDgku/detecting-fraud-in-real-time-with-temporal-graph-networks-on-aws-part)).

## ***The Problem***
---
*A temporal GNN's state changes with every event, and a naive server recomputes the whole graph's embeddings to stay fresh. Most of that work is wasted, but finding the small part that is not wasted is itself an irregular graph traversal.*

| What serving wants | What a temporal GNN does | Consequence |
|---|---|---|
| Fixed cost per request | Each edge changes two nodes' memories, which changes the embeddings of every node that samples them as neighbors | Cost depends on the graph's local shape, not the request ([[Dynamic and Streaming Graphs on GPUs]]) |
| Fresh results | Memory is only updated when a node is in an event, so idle nodes go stale; the embedding module exists to correct that ([TGN](https://ar5iv.arxiv.org/html/2006.10637)) | Embeddings of untouched nodes still change when their neighbors change |
| Large batches for GPU efficiency | All events in a batch read the same pre-batch memory | Bigger batches lose intra-batch dependencies; TGN chose batch 200 as "a good trade-off between speed and update granularity" ([TGN PDF](https://arxiv.org/pdf/2006.10637)) |
| Reuse of training code | Training systems recompute everything for each batch | StreamTGN measured TGL taking 30 s per 600-edge batch to refresh Stack-Overflow embeddings ([StreamTGN](https://arxiv.org/html/2603.21090)) |
| State that fits on one device | Node memory is $\lvert V \rvert \times d$ floats plus a mailbox per node | On billion-edge graphs TGL keeps memory and mailbox in host memory ([TGL](https://ar5iv.labs.arxiv.org/html/2203.14883)) |

StreamTGN frames the stakes with a compute split: in its framing of production use, training is about 4% and inference about 96% of compute time, yet the systems literature had optimized training ([StreamTGN](https://arxiv.org/html/2603.21090)). Treat the split as the authors' motivating figure, not a measurement of any particular deployment.

## ***Foundations***
---
*Four ideas are enough to follow the rest: what state a temporal GNN keeps, how it encodes time, why serving is a different job from training, and how to estimate memory and work.*

### What a Memory-Based Temporal GNN Computes

TGN generalizes earlier models into five modules ([TGN](https://ar5iv.arxiv.org/html/2006.10637)). For an event between nodes $i$ and $j$ at time $t$ with edge features $e_{ij}(t)$:

| Module | Formula | Plain reading |
|---|---|---|
| Message | $m_i(t) = \mathrm{msg}(s_i(t^-), s_j(t^-), \Delta t, e_{ij}(t))$ | Package the two memories, the time since $i$'s last update and the edge features. TGN uses concatenation |
| Aggregator | $\bar m_i(t) = \mathrm{agg}(m_i(t_1), \dots, m_i(t_b))$ | If $i$ got several messages in one batch, keep the latest or average them |
| Memory updater | $s_i(t) = \mathrm{mem}(\bar m_i(t), s_i(t^-))$ | A GRU or LSTM cell folds the message into the node's state |
| Embedding | $z_i(t) = \sum_{j \in N_i^k([0,t])} h(s_i(t), s_j(t), e_{ij}, v_i, v_j)$ | Attend or sum over sampled temporal neighbors to correct for stale memory |
| Decoder | e.g. an MLP on $(z_i, z_j)$ | Score a candidate edge or classify a node |

The embedding module has variants: identity ($z_i = s_i$), JODIE-style time projection $(1 + \Delta t \cdot w) \circ s_i$, temporal graph attention over $L$ layers, and a cheaper temporal graph sum. With memory, TGN found one attention layer enough, which is why TGN-attn was "up to 30x faster than TGAT per epoch" ([TGN PDF](https://arxiv.org/pdf/2006.10637)). Without memory (TGAT), every embedding is computed from scratch from the $L$-hop temporal neighborhood.

### Time Encoding

Attention needs to know how long ago each neighbor interaction happened. TGAT maps a time gap to a vector of sinusoids ([TGAT](https://ar5iv.labs.arxiv.org/html/2002.07962)):

$$\Phi_d(t) = \sqrt{\tfrac{1}{d}}\,[\cos(\omega_1 t), \sin(\omega_1 t), \dots, \cos(\omega_d t), \sin(\omega_d t)]$$

**Plain reading.** Each frequency $\omega_k$ turns the gap into a point on a circle; low frequencies distinguish days from months, high ones distinguish seconds from minutes. Because the kernel only depends on differences, the model feeds $t - t_j$ (how long ago neighbor $j$ was seen) rather than absolute timestamps, and the target node itself gets $\Phi(0)$.

**Why it matters for serving.** The encoding is cheap but called once per sampled neighbor per layer per query. Many gaps repeat (events in the same second), so TGOpt precomputes and memoizes encodings ([TGOpt](https://ppopp23.sigplan.org/details/PPoPP-2023-papers/27/TGOpt-Redundancy-Aware-Optimizations-for-Temporal-Graph-Attention-Networks)), and an FPGA design replaced the encoder with a 128-entry lookup table whose outputs are precomputed through the weight matrices ([TGNN on FPGA](https://arxiv.org/pdf/2203.05095)).

### Training vs Serving

| | Training (TGL, MSPipe, DistTGL) | Serving (StreamTGN, production) |
|---|---|---|
| Input | A fixed, time-sorted edge log, replayed each epoch | An unbounded live stream |
| Goal | Throughput per epoch at acceptable accuracy | Latency per batch and freshness of every embedding the application reads |
| Memory updates | Delayed: TGN updates memory with the previous batch's stored messages before predicting the current batch, so an event never leaks into its own prediction ([TGN PDF](https://arxiv.org/pdf/2006.10637)) | Same ordering at inference: predictions use pre-batch memory ([StreamTGN](https://arxiv.org/html/2603.21090)) |
| Gradients | Flow through memory updates, which is why memory updates sit inside the autograd graph | None; the GRU is a fixed function and its writes can be done in place |
| What is recomputed | Embeddings for the batch's sampled nodes | Embeddings for whatever the application caches (often every node) |

The TGB benchmark codifies the serving rule for evaluation: test edges may update the memory module after they are predicted, but never the model weights ([TGB](https://arxiv.org/pdf/2307.01026)).

### Measuring It: Memory Footprint and the Affected Set

**State size.** Node memory is

$$M_{\text{mem}} = \lvert V \rvert \cdot d_{\text{mem}} \cdot 4\ \text{bytes (FP32)}$$

plus a last-update timestamp per node, a mailbox of recent messages (TGL keeps 1 mail per node for most models and 10 for APAN), the temporal adjacency and any embedding cache ([TGL](https://ar5iv.labs.arxiv.org/html/2203.14883)).

*Worked example (illustrative $d_{\text{mem}} = 100$).* Stack-Overflow has 2.58M nodes: $2.58 \times 10^6 \times 100 \times 4 \approx 1.0$ GB, which fits easily on a 24 GB RTX 4090, the GPU StreamTGN used. TGL's MAG graph has about 122M nodes: $122 \times 10^6 \times 100 \times 4 \approx 49$ GB for memory alone, which is why TGL keeps memory and mailbox in host memory for multi-GPU training ([TGL](https://ar5iv.labs.arxiv.org/html/2203.14883); [[Unified Memory]]).

**Work per batch.** Let a batch hold $B$ edges, each with two endpoints, and let each hop multiply the set of nodes that read a changed node by at most $f$ (how many nodes keep a given node in their sampled neighborhood). After $L$ layers:

$$\lvert A \rvert \le 2B \cdot f^{L}$$

StreamTGN states the same bound in its own notation as $\lvert A \rvert \le 2B \cdot L^K$ ([StreamTGN](https://arxiv.org/html/2603.21090)). Incremental refresh costs roughly $c \cdot \lvert A \rvert$ plus a fixed per-batch cost (the GRU update for the $\le 2B$ touched nodes and the predictions), while full refresh costs $c \cdot \lvert V \rvert$.

*Worked example.* $B = 600$, $f = 10$, $L = 1$: $\lvert A \rvert \le 12{,}000$. On Stack-Overflow that is at most $12{,}000 / 2.58\text{M} \approx 0.47\%$ of nodes, and StreamTGN measured about 0.1%. On Wikipedia (9,228 nodes) the bound exceeds the graph, and the measured affected ratio was 8% to 22%, which is why speedups there are single digits ([StreamTGN](https://arxiv.org/html/2603.21090)). The rule of thumb: the win scales with $\lvert V \rvert / \lvert A \rvert$, so it is large on big sparse graphs and small on small dense ones.

## ***How We Got Here***
---
*Temporal GNNs came from recommendation and social-network research around 2019-2020; systems work then went to training at scale (2022-2024), and only in 2026 did a paper treat streaming inference as its own GPU systems problem.*

```mermaid
timeline
    title Temporal GNNs, from models to serving systems
    2019 : JODIE (KDD) - coupled RNN embeddings, t-Batch
    2020 : TGAT - attention plus functional time encoding
         : TGN - memory + embedding modules, batch 200
         : APAN (SIGMOD 2021) - asynchronous mailbox for real-time inference
    2022 : TGL (PVLDB 15) - T-CSR, parallel sampler, billion-edge training
         : BRIGHT (CIKM) - eBay batch plus real-time split
         : TGNN on FPGA (IPDPS) - simplified attention, time-encoding LUT
    2023 : TGOpt (PPoPP) - dedup, memoize, precompute for TGAT inference
         : TGB (NeurIPS) - streaming evaluation protocol
         : DistTGL - memory parallelism across 32 GPUs
    2024 : TGLite (ASPLOS) - TBlock abstraction
         : MSPipe (KDD) - bounded-staleness pipeline
         : TASER - GPU temporal neighbor finder
    2025 : TGM - unified CTDG and DTDG library
    2026 : StreamTGN - GPU-resident incremental serving
         : NeutronRT - incremental static-GNN inference
```

- **Models (2019-2020).** JODIE learns an embedding trajectory per entity and batches independent edges with t-Batch ([JODIE](https://snap.stanford.edu/jodie)). TGAT added attention over temporal neighbors with the $\Phi$ encoding ([TGAT](https://ar5iv.labs.arxiv.org/html/2002.07962)). TGN unified memory and embedding modules and is the common baseline since ([TGN](https://ar5iv.arxiv.org/html/2006.10637)).
- **Early latency work.** APAN decoupled graph computation from model inference with an asynchronous mailbox, claiming 8.7x faster inference, motivated by online fraud detection ([APAN](https://arxiv.org/abs/2011.11545)). BRIGHT and the FPGA design attacked latency by changing the model rather than the system.
- **Training systems (2022-2024).** TGL introduced T-CSR (per-node edges sorted by time, so a time window is a pointer lookup), a parallel C++ temporal sampler (173x faster on average), and node memory plus mailbox placement ([TGL](https://ar5iv.labs.arxiv.org/html/2203.14883)). DistTGL and MSPipe then fought staleness when scaling batches and GPUs ([DistTGL](https://arxiv.org/pdf/2307.07649), [MSPipe](https://arxiv.org/html/2402.15113v2)). TASER moved the T-CSR neighbor finder onto the GPU, 37 to 56x faster than TGL's CPU finder ([TASER](https://www.arxiv.org/pdf/2402.05396)).
- **Inference-specific kernels (2023-2024).** TGOpt (2.9x geomean on GPU for TGAT) and TGLite (1.09x to 4.65x inference over TGL) removed redundant work within a batch, but still recomputed every requested node each time ([TGOpt](https://ppopp23.sigplan.org/details/PPoPP-2023-papers/27/TGOpt-Redundancy-Aware-Optimizations-for-Temporal-Graph-Attention-Networks), [TGLite](https://experts.illinois.edu/en/publications/tglite-a-lightweight-programming-framework-for-continuous-time-te/)).
- **Incremental serving (2026).** StreamTGN applies the incremental-computation idea from [[Dynamic and Streaming Graphs on GPUs]] to temporal GNN embeddings ([StreamTGN](https://arxiv.org/abs/2603.21090)). NeutronRT did the same for static GNNs on evolving graphs the same month ([NeutronRT](https://arxiv.org/html/2603.20622)).

## ***How It Works***
---
*A streaming server is a loop over edge batches: stage the edges, update the touched nodes' memory, find who else is affected, recompute only them, and answer queries from a cache. Each step is a familiar GPU pattern: ring buffers, scatter with atomics, frontier expansion, gather and small dense matmuls.*

### GPU-Resident State

StreamTGN keeps four structures on the GPU ([StreamTGN](https://arxiv.org/html/2603.21090)):

```mermaid
block-beta
  columns 4
  q["Edge queue<br/>(transient ring buffer,<br/>flushed per batch)"]:1
  adj["Temporal adjacency<br/>(persistent,<br/>O(1) amortized append)"]:1
  mem["Node memory<br/>|V| x d, GRU-updated<br/>in place"]:1
  cache["Embedding cache<br/>|V| x d_emb,<br/>invalidated by dirty flags"]:1
```

| Structure | Lifetime | GPU pattern | Vault note |
|---|---|---|---|
| Edge queue | Transient, per batch | Ring buffer filled by the ingest stream, drained at the batch boundary | [[Streams, Events and Async Execution]] |
| Temporal adjacency | Persistent | Per-node edge lists sorted by time, append-only; TGL's T-CSR is the static version | [[Packed Memory Arrays on GPUs]], [[Dynamic and Streaming Graphs on GPUs]] |
| Node memory | Persistent | Dense $\lvert V \rvert \times d$ tensor, rows updated by a batched GRU | [[Batched Small-Matrix Linear Algebra]] |
| Embedding cache | Persistent | Dense tensor plus a dirty flag per row | [[Memory Coalescing]] |

StreamTGN also keeps a per-node neighbor cache for sampling with reported 70 to 90% hit rates. PyG's reference `TGNMemory` shows the same state in its simplest form: `memory` and `last_update` are GPU buffers, while pending messages live in Python dicts keyed by node ID; `LastNeighborLoader` holds a fixed-width `(num_nodes, size)` table of each node's most recent neighbors and keeps the newest by `topk` on event ID ([PyG TGN source](https://pytorch-geometric.readthedocs.io/en/2.7.0/_modules/torch_geometric/nn/models/tgn.html)). The dicts are a CPU round trip per batch, which is exactly what a serving system removes.

### The Per-Batch Serving Pipeline

```mermaid
flowchart LR
    subgraph Ingest
        S[Event stream] --> Q[Edge queue on GPU]
    end
    subgraph Batch["Per batch (B edges)"]
        Q --> P[Predict with pre-batch memory]
        P --> U[Aggregate messages + GRU update for touched nodes]
        U --> D[Mark dirty: L-hop reverse expansion]
        D --> G[Sample neighbors + gather features and memory for dirty nodes]
        G --> E[Recompute embeddings for dirty nodes]
        E --> C[Write embedding cache]
    end
    C --> R[Queries read cache]
```

1. **Predict.** Score the batch's events using memory as it stood before the batch (the leakage rule above).
2. **Update memory.** Build messages for both endpoints, reduce per node (latest or mean), run one batched GRU over the touched rows and write back. PyG does the "latest" reduction with `scatter_argmax` on timestamps and the `last_update` refresh with a scatter max ([PyG TGN source](https://pytorch-geometric.readthedocs.io/en/2.7.0/_modules/torch_geometric/nn/models/tgn.html); [[Parallel Reduction and Scan]], [[CUDA Memory Model and Atomics]]).
3. **Append edges** to the temporal adjacency.
4. **Find the affected set** (next section).
5. **Recompute embeddings** for affected nodes only: sample, gather sorted by node ID for coalescing, run the attention layer, write the cache. This is the same SDDMM-softmax-SpMM shape as static graph attention ([[GNN Message-Passing Kernels]]).

StreamTGN's stage breakdown shows where time goes after incrementalization: the GRU memory update is 53 to 67% of latency, and affected-set detection plus sampling only 7 to 11% ([StreamTGN](https://arxiv.org/html/2603.21090)). In other words, once recomputation is incremental, the fixed per-batch work dominates, and the next target is fusing message construction, reduction and the GRU into one kernel ([[Kernel Fusion]]) and launching the whole loop as a [[CUDA Graphs|CUDA Graph]].

### Dirty-Node Propagation on the GPU

StreamTGN calls this dirty-flag propagation but gives no kernel-level detail ([StreamTGN](https://arxiv.org/html/2603.21090)). Below is an illustrative sketch of one hop, written for this note, using a reverse adjacency (for each node $u$, the nodes $v$ whose embeddings read $u$):

```cuda
__global__ void dirty_hop(const int* frontier, int n_frontier,
                          const int* rev_ptr, const int* rev_idx,
                          unsigned* dirty_epoch, unsigned epoch,
                          int* next, int* n_next) {
  int i = blockIdx.x * blockDim.x + threadIdx.x;
  if (i >= n_frontier) return;
  int u = frontier[i];
  for (int e = rev_ptr[u]; e < rev_ptr[u + 1]; ++e) {
    int v = rev_idx[e];
    if (atomicExch(&dirty_epoch[v], epoch) != epoch) {
      next[atomicAdd(n_next, 1)] = v;
    }
  }
}
```

- `frontier` holds the nodes marked at the previous hop; hop 0 is the batch's endpoints.
- `rev_ptr`/`rev_idx` is a CSR of reverse dependencies: `rev_idx[rev_ptr[u] .. rev_ptr[u+1])` lists the nodes that sample `u`.
- One thread takes one frontier node `u`.
- The loop walks every node `v` that depends on `u`.
- `atomicExch` stamps `v` with the current batch number and returns the old stamp. If the old stamp differs, this thread is the first to reach `v` in this batch, so it appends `v` to the next frontier. Stamping with a batch number instead of a boolean means the flags never need clearing between batches.
- `atomicAdd` on a counter reserves a slot in `next`.

Running it $L$ times gives the affected set. Two GPU issues show up immediately: hubs give one thread a very long loop (use warp-per-node or merge-path splitting, as in [[Graph Analytics on GPUs]] and [[Work Stealing and Dynamic Load Balancing]]), and the single `atomicAdd` counter serializes under heavy contention (aggregate per warp with a ballot first, see [[Warp Divergence and Warp-Level Primitives]]). The reverse adjacency is itself dynamic: with most-recent-$k$ sampling, appending an edge can push an older neighbor out of a node's window, so the dependency set changes every batch.

### Removing Redundant Work Inside a Batch

Before incremental serving, inference work went to removing repeats within each batch:

| Technique | What repeats | Effect |
|---|---|---|
| Deduplication | The same (node, time) target appears several times in a batch | Compute once, scatter results back ([TGLite `tg.op.dedup`](https://tglite.readthedocs.io/en/latest/tutorial/tblock.html)) |
| Memoization | A neighbor's embedding at a time already computed in an earlier batch | Cache by (node, timestamp) ([TGOpt](https://ppopp23.sigplan.org/details/PPoPP-2023-papers/27/TGOpt-Redundancy-Aware-Optimizations-for-Temporal-Graph-Attention-Networks), TGLite `tg.op.cache`) |
| Precomputation | Time encodings of repeated gaps | Table of $\Phi(\Delta t)$ or $\Phi(\Delta t) W$ ([TGOpt](https://ppopp23.sigplan.org/details/PPoPP-2023-papers/27/TGOpt-Redundancy-Aware-Optimizations-for-Temporal-Graph-Attention-Networks), [FPGA LUT](https://arxiv.org/pdf/2203.05095)) |
| Neighbor pruning | Low-weight neighbors in attention | Keep top 2 to 6 neighbors; the FPGA design cut compute about 85% on Wikipedia for 0.002 to 0.003 lower AP ([TGNN on FPGA](https://arxiv.org/pdf/2203.05095)) |
| Pinned feature preload | Edge and node features copied from host each batch | TGLite's `tg.op.preload(head, use_pin=True)` stages through pinned memory ([TBlock docs](https://tglite.readthedocs.io/en/latest/tutorial/tblock.html)) |

These multiply with incrementalization: StreamTGN still has to compute the affected nodes, and dedup and memoization make that cheaper. Deduplication is a sort-and-unique on (node, time) keys ([[Sorting and Hashing on GPUs]]).

### Batching, Ordering and Staleness

Exact event-by-event processing is sequential. Every system relaxes it:

- **Shared timestamp per batch.** StreamTGN gives all edges in a batch the batch's maximum timestamp and predicts with pre-batch memory, with an error bound $\lambda \eta B K$ that grows with batch size and depth ([StreamTGN](https://arxiv.org/html/2603.21090)).
- **Bounded staleness in training.** MSPipe lets a batch read memory updated $k$ iterations ago so fetches overlap compute, choosing minimal bounds of 2 to 4 and capping stale nodes at 50%. It reports 1.50x to 2.45x over TGL with 0 to 1.6% AP loss before its mitigation ([MSPipe](https://arxiv.org/html/2402.15113v2)).
- **Memory parallelism.** DistTGL gives each trainer group its own memory copy over a time segment, so no memory crosses machines; throughput scaled 7.27x on 8 GPUs and 25.08x on 32 ([DistTGL](https://arxiv.org/pdf/2307.07649)). That trick is for training; a server needs one consistent memory.

The batch size is therefore a three-way trade-off: GPU efficiency wants large $B$, accuracy wants small $B$, and the affected set grows linearly with $B$. StreamTGN's speedup on Wikipedia fell from 12.5x to 4.1x as $B$ went from 200 to 1,000 ([StreamTGN](https://arxiv.org/html/2603.21090)).

### Drift-Aware Rebuilds

StreamTGN offers an exact mode and a cheaper "delta" mode that approximates how attention outputs change. Approximation error accumulates, so it tracks a per-node drift estimate with decay $\gamma$ and triggers a partial or full rebuild when a global drift metric exceeds $\delta_{\max}$ ([StreamTGN](https://arxiv.org/html/2603.21090)). The paper gives a drift bound but only a stability plot as evidence, with no comparison against rebuilding at a fixed interval. The pattern is the same one used for approximate vector indexes that are rebuilt after enough updates ([[Filtered and Streaming Vector Search on GPUs]]).

### The Production Pattern: Split Fast and Slow Paths

The deployments that are written up avoid recomputing multi-hop embeddings per event:

- **BRIGHT (eBay, CIKM 2022).** A batch network computes entity embeddings daily into a key-value store; a real-time network (one graph convolution plus a decoder) scores each transaction from them. P99 latency on CUDA fell from 251.35 ms to 72.57 ms; the graph had about 66M nodes and 332M edges ([BRIGHT](https://arxiv.org/pdf/2205.13084)).
- **AWS reference design (Jul 2026).** 128-dimensional TGN memory vectors live in ElastiCache for Valkey with a 90-day inactivity TTL; a fast GPU endpoint scores every transaction with a ~20 ms target, and a slower structural model runs on the ~3% that score high. Batch embeddings refresh hourly. The latencies are targets, not measurements, and the accuracy figure is from synthetic data ([AWS builder post](https://builder.aws.com/content/3GOhzaJTDuyVJkggyy7ZfAWDgku/detecting-fraud-in-real-time-with-temporal-graph-networks-on-aws-part)).

Here the node memory is in a networked store, not GPU memory, and freshness is bought with model simplicity. GPU-resident incremental serving is the research answer to getting multi-hop freshness without that split.

## ***Where It Is Now***
---
*As of December 2026, streaming temporal GNN serving on GPUs is a research topic with one dedicated system; libraries target training, and production uses a batch-plus-fast-path split with memory in a key-value store.*

| Item | Status (Dec 2026) | Source |
|---|---|---|
| StreamTGN | arXiv v1 only (Mar 22, 2026), no venue or code listed. Single RTX 4090, eight graphs up to 2.58M nodes / 47.9M edges (Stack-Overflow) plus GDELT (191M edges); TGN, TGAT, DySAT | [StreamTGN abstract](https://arxiv.org/abs/2603.21090) |
| StreamTGN results | Full refresh vs TGL (B = 600): TGN 5.8x Wikipedia, 4.5x Reddit, 8.6x MOOC, 12.6x GDELT, 739x Stack-Overflow (30,004 ms to 40.6 ms); TGAT up to 4,207x; per-batch latency 2.3x to 3.7x. Claims "identical accuracy", but the delta mode is bounded-error and a "< 0.5%" degradation is cited without a table; the Stack-Overflow baseline also appears as 33,984 ms with 626x elsewhere in the paper | [StreamTGN](https://arxiv.org/html/2603.21090) |
| Inference frameworks | TGLite (ASPLOS 2024): 1.09x to 4.65x inference over TGL on V100 and A100. TGOpt (PPoPP 2023): 2.9x geomean on GPU for TGAT | [TGLite](https://experts.illinois.edu/en/publications/tglite-a-lightweight-programming-framework-for-continuous-time-te/), [TGOpt](https://ppopp23.sigplan.org/details/PPoPP-2023-papers/27/TGOpt-Redundancy-Aware-Optimizations-for-Temporal-Graph-Attention-Networks) |
| Research libraries | TGM (2025 preprint) unifies continuous- and discrete-time models, about 7.8x faster training than DyGLib on average; data stays in host memory and moves to the GPU per batch; no serving or streaming ingestion | [TGM](https://arxiv.org/html/2510.07586v1) |
| PyG | `TGNMemory` and `LastNeighborLoader` remain the reference implementation (2.7.0 source): GPU tensors for memory, Python dicts for pending messages | [PyG TGN source](https://pytorch-geometric.readthedocs.io/en/2.7.0/_modules/torch_geometric/nn/models/tgn.html) |
| Vendor support | cuGraph-PyG offers temporal neighbor sampling strategies but no temporal memory or serving path (our reading of the docs cited in the linked note) | [[Graph Neural Network Data Loading on GPUs]] |
| Static-GNN analogue | NeutronRT (2026 preprint): incremental GNN inference on evolving graphs, GPU BFS for affected nodes, cached aggregates with inverse-and-add deltas, 1.7x to 145.8x over prior systems on an A6000 with embeddings in host memory via zero-copy | [NeutronRT](https://arxiv.org/html/2603.20622) |
| Discrete-time caching | CacheDyG (ADMA 2026) caches temporal propagation and refreshes it on a schedule, 3.2x to 19.3x faster per epoch than the fastest baseline | [CacheDyG](https://arxiv.org/html/2609.25814) |
| Production | Batch embeddings plus a light real-time head; memory vectors in a key-value store (BRIGHT 2022, AWS Jul 2026) | [BRIGHT](https://arxiv.org/pdf/2205.13084), [AWS](https://builder.aws.com/content/3GOhzaJTDuyVJkggyy7ZfAWDgku/detecting-fraud-in-real-time-with-temporal-graph-networks-on-aws-part) |

Trends worth naming:

- **Inference finally gets its own systems.** 2026 brought incremental serving for both temporal (StreamTGN) and static (NeutronRT) GNNs, the same month, from different groups.
- **The bottleneck moved to the fixed per-batch work.** After incrementalization, the GRU update dominates, so the next gains are kernel fusion and launch-overhead removal rather than smarter recomputation.
- **Benchmarks are still small.** Most results are on graphs with tens of thousands of nodes; TGB found most temporal models ran out of GPU memory on its medium and large datasets, with TGN and DyRep (ported to PyG) the exceptions ([TGB](https://arxiv.org/pdf/2307.01026)).
- **Simple baselines remain strong.** On TGB's tgbl-coin, the memorization heuristic EdgeBank reached 0.580 MRR against TGN's 0.586, at about an order of magnitude less time ([TGB](https://arxiv.org/pdf/2307.01026)). A serving system has to beat that cost-accuracy point, not only TGL.

## ***Trade-offs & Open Problems***
---
*Every speedup here trades freshness, exactness, memory or generality; the open problems are hubs, multi-GPU state, and showing the approximations hold on real traffic.*

- **Batch size vs freshness vs work.** Larger batches use the GPU better but make more predictions read stale memory and grow the affected set linearly. There is no published adaptive policy for serving that picks $B$ from load and latency targets.
- **Exact vs approximate.** The delta mode and rebuild threshold trade bounded error for speed; the bounds are analytic and the empirical check is thin. Neighbor pruning and simplified attention (FPGA) need distillation and still lose a little AP.
- **Hubs.** A hub that many nodes sample makes the reverse expansion explode; one celebrity account touching a batch can make $\lvert A \rvert$ a large share of $\lvert V \rvert$. Capping reverse fan-out changes model semantics.
- **Dynamic dependency tracking.** With most-recent-$k$ neighbor sampling, who reads whom changes every batch, so the reverse adjacency must be maintained alongside the forward one, doubling update cost ([[Dynamic and Streaming Graphs on GPUs]]).
- **Memory capacity and placement.** Billion-node memories do not fit one GPU. Options are host memory with zero-copy or [[Unified Memory]] (NeutronRT, TGL), a key-value store (production), or sharding across GPUs, which needs cross-GPU reads for neighbors on other shards ([[Symmetric Memory Programming in PyTorch]]). StreamTGN leaves distributed serving as future work.
- **Consistency for readers.** Queries arriving mid-batch see either old or new memory; serving systems must define which, and in-place GRU writes need double-buffering or versioning to give a clean answer.
- **Determinism.** "Latest message" reductions with `scatter_argmax` and atomic scatters can tie-break differently run to run ([[Deterministic and Batch-Invariant Kernels]]).
- **Evaluation gaps.** Single-GPU, mostly small datasets, baselines that are training systems (TGL) rather than tuned servers, and inconsistencies inside the StreamTGN paper. No tail-latency (P99) numbers under realistic arrival rates exist for GPU-resident temporal GNN serving.
- **Is the model worth serving?** EdgeBank's strength on some TGB datasets means the right comparison includes simple heuristics and the split-path production design.

## ***Resources***
---
*Primary papers first, then frameworks and production write-ups.*

**Models**
- [JODIE: Predicting Dynamic Embedding Trajectory in Temporal Interaction Networks](https://snap.stanford.edu/jodie): Kumar, Zhang, Leskovec, KDD 2019.
- [Inductive Representation Learning on Temporal Graphs (TGAT)](https://ar5iv.labs.arxiv.org/html/2002.07962): Xu et al. (Walmart Labs). Functional time encoding.
- [Temporal Graph Networks for Deep Learning on Dynamic Graphs (TGN)](https://ar5iv.arxiv.org/html/2006.10637) ([PDF](https://arxiv.org/pdf/2006.10637)): Rossi et al. (Twitter), 2020.
- [APAN: Asynchronous Propagation Attention Network for Real-time Temporal Graph Embedding](https://arxiv.org/abs/2011.11545): Wang et al., SIGMOD 2021.

**Systems**
- [StreamTGN: A GPU-Efficient Serving System for Streaming Temporal Graph Neural Networks](https://arxiv.org/html/2603.21090): Zhang, Qiao, Zhang, Yuan, Wang, arXiv Mar 2026.
- [TGL: A General Framework for Temporal GNN Training on Billion-Scale Graphs](https://ar5iv.labs.arxiv.org/html/2203.14883): Zhou et al. (AWS), PVLDB 15 ([PDF](https://www.vldb.org/pvldb/vol15/p1572-zhou.pdf), [code](https://github.com/amazon-research/tgl)).
- [TGOpt: Redundancy-Aware Optimizations for Temporal Graph Attention Networks](https://ppopp23.sigplan.org/details/PPoPP-2023-papers/27/TGOpt-Redundancy-Aware-Optimizations-for-Temporal-Graph-Attention-Networks): Wang and Mendis, PPoPP 2023.
- [TGLite: A Lightweight Programming Framework for Continuous-Time Temporal GNNs](https://experts.illinois.edu/en/publications/tglite-a-lightweight-programming-framework-for-continuous-time-te/): Wang and Mendis, ASPLOS 2024 ([TBlock docs](https://tglite.readthedocs.io/en/latest/tutorial/tblock.html)).
- [DistTGL: Distributed Memory-Based Temporal Graph Neural Network Training](https://arxiv.org/pdf/2307.07649): Zhou et al.
- [MSPipe: Efficient Temporal GNN Training via Staleness-Aware Pipeline](https://arxiv.org/html/2402.15113v2): Sheng et al., KDD 2024.
- [TASER: Temporal Adaptive Sampling for Fast and Accurate Dynamic Graph Representation Learning](https://www.arxiv.org/pdf/2402.05396): Deng, Zhou et al. GPU T-CSR neighbor finder.
- [Model-Architecture Co-Design for High Performance Temporal GNN Inference on FPGA](https://arxiv.org/pdf/2203.05095): Zhou et al., IPDPS 2022.
- [Incremental GNN Embedding Computation on Streaming Graphs (NeutronRT)](https://arxiv.org/html/2603.20622): Wang et al., 2026.
- [CacheDyG: Decoupling Temporal Propagation for Efficient Dynamic Graph Learning](https://arxiv.org/html/2609.25814): Zong and Yuan, ADMA 2026.

**Benchmarks and libraries**
- [Temporal Graph Benchmark (TGB)](https://arxiv.org/pdf/2307.01026): Huang et al., NeurIPS 2023 Datasets and Benchmarks.
- [TGM: A Modular and Efficient Library for Machine Learning on Temporal Graphs](https://arxiv.org/html/2510.07586v1): Chmura et al., 2025.
- [PyG `TGNMemory` and `LastNeighborLoader` source (2.7.0)](https://pytorch-geometric.readthedocs.io/en/2.7.0/_modules/torch_geometric/nn/models/tgn.html).

**Production**
- [BRIGHT: Graph Neural Networks in Real-Time Fraud Detection](https://arxiv.org/pdf/2205.13084): Lu et al. (eBay), CIKM 2022.
- [Detecting fraud in real time with temporal graph networks on AWS, part 1](https://builder.aws.com/content/3GOhzaJTDuyVJkggyy7ZfAWDgku/detecting-fraud-in-real-time-with-temporal-graph-networks-on-aws-part): Haddad, Jul 2026.

## ***Related Notes***
---
*The dynamic-graph structures this builds on, the GNN kernels it runs, and the serving and GPU techniques it needs.*

- [[Dynamic and Streaming Graphs on GPUs]] — Updatable adjacency and incremental algorithms; StreamTGN's general setting.
- [[GNN Message-Passing Kernels]] — The attention and aggregation kernels run on the affected set.
- [[Graph Neural Network Data Loading on GPUs]] — Temporal neighbor sampling and feature stores.
- [[Graph Analytics on GPUs]] — Frontier expansion and degree-aware load balancing for dirty propagation.
- [[Packed Memory Arrays on GPUs]] — Sorted, gapped arrays for time-ordered edge lists.
- [[Embedding Tables and Recommender Data Loading on GPUs]] — Large per-entity state tables on and off the GPU.
- [[Filtered and Streaming Vector Search on GPUs]] — Incremental updates with periodic rebuilds, the same drift trade-off.
- [[Software GPU Schedulers for Multi-Tenant Inference]] — Sharing a GPU between serving loops.
- [[Streams, Events and Async Execution]] — Overlapping ingest, update and query.
- [[CUDA Graphs]] — Launching the fixed per-batch pipeline cheaply.
- [[Kernel Fusion]] — Fusing message, reduce and GRU, now the dominant cost.
- [[Batched Small-Matrix Linear Algebra]] — The batched GRU update over touched rows.
- [[Parallel Reduction and Scan]] — Per-node message reductions and frontier compaction.
- [[CUDA Memory Model and Atomics]] — Atomic stamps and counters in dirty propagation.
- [[Sorting and Hashing on GPUs]] — Deduplicating (node, time) targets.
- [[Work Stealing and Dynamic Load Balancing]] — Splitting hub reverse lists.
- [[Warp Divergence and Warp-Level Primitives]] — Warp-aggregated atomics for frontier appends.
- [[Memory Coalescing]] — Sorted gathers of memory and features.
- [[Unified Memory]] — Node memory larger than device memory.
- [[Symmetric Memory Programming in PyTorch]] — Cross-GPU reads if memory is sharded.
- [[Deterministic and Batch-Invariant Kernels]] — Tie-breaking in scatter reductions.
