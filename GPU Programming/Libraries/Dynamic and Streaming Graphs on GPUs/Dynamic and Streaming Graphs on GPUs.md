---
tags:
  - gpu-programming
  - libraries
  - cuda
  - graph-analytics
  - dynamic-graphs
  - streaming-graphs
  - hornet
  - faimgraph
  - slab-hash
  - packed-memory-array
  - incremental-algorithms
status: complete
sources:
  - https://davidbader.net/publication/2016-gb/2016-gb.pdf
  - https://davidbader.net/publication/2018-bgbb/2018-bgbb.pdf
  - https://people.mpi-inf.mpg.de/alumni/d4/2026/rzayer/hpdgp.mpi-inf.mpg.de/pappe/faimGraph.pdf
  - https://sc18.supercomputing.org/proceedings/tech_paper/tech_paper_pages/pap167.html
  - https://arxiv.org/pdf/1709.05061
  - https://par.nsf.gov/servlets/purl/10171714
  - https://maawad.github.io/talks/GpuDynamicGraphs_IPDPS20.pdf
  - https://github.com/pkumod/LPMA
  - https://ieeexplore.ieee.org/abstract/document/10058017
  - https://arxiv.org/pdf/2306.08252
  - https://arxiv.org/pdf/2305.17813
  - https://vufind.katalog.k.utb.cz/SummonRecord/FETCH-LOGICAL-c319t-e2a98eeef37ca00b7ef3afd954026cbea5ea94bb497b977719bdf3db380bec573/Details
  - https://arxiv.org/html/2404.08299v2
  - https://www.vldb.org/pvldb/vol18/p599-lin.pdf
  - https://arxiv.org/html/2511.05895
  - https://arxiv.org/html/2603.21090
  - https://arxiv.org/pdf/2608.21163
  - https://arxiv.org/pdf/2509.16407
  - https://docs.nvidia.com/cugraph/26.10/api_docs/cugraph_cpp/graph_functions_cpp/
created: 2026-11-28
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Static, Dynamic and Streaming|Static, Dynamic and Streaming]]
    - [[#Why CSR Cannot Take an Insert|Why CSR Cannot Take an Insert]]
    - [[#The Four Families of Dynamic Adjacency|The Four Families of Dynamic Adjacency]]
    - [[#Measuring It: Updates per Second and the Rebuild Break-Even|Measuring It: Updates per Second and the Rebuild Break-Even]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Batch Update Pipeline|The Batch Update Pipeline]]
    - [[#Growable Arrays: cuSTINGER and Hornet|Growable Arrays: cuSTINGER and Hornet]]
    - [[#Paged Lists and a GPU Allocator: faimGraph|Paged Lists and a GPU Allocator: faimGraph]]
    - [[#Per-Vertex Hash Tables: SlabGraph and Meerkat|Per-Vertex Hash Tables: SlabGraph and Meerkat]]
    - [[#Packed Memory Arrays: GPMA and LPMA|Packed Memory Arrays: GPMA and LPMA]]
    - [[#Incremental BFS and SSSP|Incremental BFS and SSSP]]
    - [[#Decremental Updates and the Dependence Tree|Decremental Updates and the Dependence Tree]]
    - [[#Incremental PageRank: Warm Starts and Dynamic Frontiers|Incremental PageRank: Warm Starts and Dynamic Frontiers]]
    - [[#Triangles, Components and Flows|Triangles, Components and Flows]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A dynamic graph changes while you analyze it: edges and vertices arrive and leave in batches. On a GPU that needs two things the static stack lacks: an adjacency structure that takes inserts and deletes without a full rebuild, and algorithms that update an answer instead of recomputing it.*

- **What it is.** Keeping a graph on the GPU in a structure that accepts **batches** of edge inserts and deletes (and sometimes vertex inserts and deletes), then running analytics such as BFS, PageRank or triangle counting on the changed graph, ideally touching only the part that changed.
- **The structures.** Four families: **growable per-vertex arrays** (cuSTINGER, Hornet), **paged linked lists** with an on-GPU allocator (faimGraph), **per-vertex hash tables** built from warp-sized slabs (SlabGraph, Meerkat, Gunrock's dynamic mode) and **packed memory arrays** that keep a CSR-like sorted array with gaps (GPMA, GPMA+, LPMA).
- **The numbers.** Hash-based adjacency inserted 3.4–14.8× faster than Hornet and faimGraph on a TITAN V, up to about 665 million edges/s at batch size $2^{20}$ ([Awad et al., IPDPS 2020](https://par.nsf.gov/servlets/purl/10171714)). An independent 2025 benchmark on A100s found the hash-based design fastest at updates by 3.55–122.6×, but the sorted, CSR-like packed memory arrays fastest for BFS and PageRank ([Lin, Zou and Su, PVLDB 2025](https://www.vldb.org/pvldb/vol18/p599-lin.pdf)).
- **The algorithms.** Insert-only BFS and SSSP restart the frontier loop from the inserted edges. Deletes need a **dependence (parent) tree** to know whose answer is now invalid. PageRank either warm-starts from the old ranks or runs a **dynamic frontier** that only iterates on affected vertices: 2.1× over static GPU PageRank on real dynamic graphs on an A100 ([Sahu 2024](https://arxiv.org/html/2404.08299v2)).
- **Where it is now (Nov 2026).** Still research code. NVIDIA's cuGraph builds graphs from edge lists and documents no in-place edge insert or delete, so production pipelines rebuild snapshots. New 2026 work applies the same ideas to max flow, temporal GNN serving and ANN graph indexes; the hard open problems are mixed update-and-query concurrency and deletes.

## ***The Problem***
---
*Real graphs change: payments, follows, road closures, new documents in a vector index. A static GPU library forces a choice between stale answers and a full rebuild per change, and on a large graph the rebuild can cost more than the analysis.*

| Requirement | What the static GPU stack does | Why it hurts |
|---|---|---|
| Add or remove a few edges | Rebuild [[Sparse Linear Algebra on GPUs\|CSR]] from the edge list | Every byte of a multi-GB structure moves to apply a few KB of change |
| Fresh answers after each batch | Recompute BFS, PageRank or components from scratch | Work is proportional to the whole graph, not to the change |
| Vertex arrivals and departures | Renumber and rebuild | IDs shift, so every array indexed by vertex shifts too |
| Updates and queries at the same time | Not supported; snapshots are immutable | Analytics see either the old graph or wait for the new one |
| Memory that grows and shrinks | One `cudaMalloc` sized for the graph | Device-side allocation per vertex is slow and fragments memory |

The core tension is that CSR, the format that makes static traversal fast ([[Graph Analytics on GPUs]]), is a single packed array: its compactness is exactly what makes inserting into the middle of it expensive. Every dynamic structure gives up some of that compactness (gaps, blocks, pointers, hash slack) to buy cheap updates, and pays for it at query time.

## ***Foundations***
---
*Four ideas carry the rest: the update models researchers use, why CSR resists change, the four ways to lay out a changing adjacency list, and the arithmetic that says when a rebuild is simply cheaper.*

### Static, Dynamic and Streaming

| Term | Meaning | Typical GPU model |
|---|---|---|
| **Static** | Graph fixed for the life of the computation | Build CSR once, run kernels |
| **Dynamic (batch-dynamic)** | Graph changes between computations in batches of inserts and deletes | Update phase, then query phase; the two do not overlap ("phase-concurrent") |
| **Streaming** | Updates arrive continuously, often with a sliding window that expires old edges | Batch the stream into windows, apply each batch, refresh the answer |
| **Incremental / decremental** | An algorithm that handles only inserts / only deletes | Insertions can only improve shortest paths; deletions can only worsen them |
| **Fully dynamic** | Handles both | Usually decomposed into a decremental pass then an incremental pass |

GPU systems almost all assume **batches**: thousands to millions of updates applied together, because a single update cannot fill a GPU. The SlabGraph authors state the assumption plainly: updates and queries are "phase-concurrent," and fully concurrent operation is future work ([Awad et al.](https://par.nsf.gov/servlets/purl/10171714)).

### Why CSR Cannot Take an Insert

In CSR, vertex $v$'s neighbors live in `col_idx[row_offsets[v] .. row_offsets[v+1])`. Inserting an edge $(v, u)$:

1. Every neighbor list after $v$'s must shift right by one slot in `col_idx`.
2. Every `row_offsets[w]` for $w > v$ must increase by one.

For one edge that is $O(m)$ data movement. A batch of $B$ edges can be applied in one pass (sort the batch, merge it into the sorted CSR, rewrite the offsets with a [[Parallel Reduction and Scan|prefix scan]]), but that pass still reads and writes the whole structure. Deletions are the same in reverse. This is the **rebuild baseline** every dynamic structure is measured against; GPMA's authors used cuSPARSE CSR rebuilds as theirs ([Sha et al.](https://arxiv.org/pdf/1709.05061)).

### The Four Families of Dynamic Adjacency

| Family | Layout | Insert | Query / scan | Examples |
|---|---|---|---|---|
| **Growable arrays** | Each vertex owns a contiguous array with slack; when full, allocate a bigger one and copy | Append if room, else reallocate | Contiguous, CSR-like scans | cuSTINGER (2016), Hornet (2018) |
| **Paged lists** | Each vertex owns a linked list of fixed-size pages from a device-side pool | Append to last page or grab a page | One pointer hop per page | faimGraph (2018) |
| **Hash tables** | Each vertex owns a small hash table of warp-sized slabs | Hash and insert; duplicates caught for free | O(1) edge lookup, but scans visit empty slots | SlabGraph (2020), Meerkat (2023/24), Gunrock dynamic |
| **Packed memory arrays (PMA)** | One sorted array with deliberate gaps, kept within density bounds by local rebalancing | Insert into a gap, rebalance a segment when too dense | Nearly CSR order, so traversal stays fast | GPMA/GPMA+ (2017), LPMA (2023) |

A fifth, newer variant, GraphVine, links fixed-size edge blocks per vertex as an unsorted **complete binary tree** so that no balancing is needed ([GraphVine](https://arxiv.org/pdf/2306.08252)).

### Measuring It: Updates per Second and the Rebuild Break-Even

Update throughput is reported in **updates (or edges) per second** for a given batch size $B$. It always rises with $B$, because small batches cannot fill the GPU. The question that matters in practice is when a dynamic structure beats simply rebuilding CSR.

A rough model: a merge-based rebuild must at least read the old structure and write the new one, so for a structure of $S$ bytes on a GPU with memory bandwidth $BW$:

$$T_{\text{rebuild}} \gtrsim \frac{2S}{BW}$$

A dynamic structure with sustained update rate $r$ applies a batch of $B$ updates in about $B / r$. They cost the same at the **break-even batch size**:

$$B^{*} \approx r \cdot \frac{2S}{BW}$$

In plain words: the faster the rebuild (small graph, fast memory), the smaller the batch at which rebuilding wins; the faster the dynamic structure, the larger the batch it can still handle better.

**Worked example (a model, not a measurement).** Take the graph from [[Graph Analytics on GPUs]]: 100 million vertices, 1.6 billion edges, about $S = 6.8$ GB in CSR. On an H100 SXM with about 3.35 TB/s:

- $T_{\text{rebuild}} \gtrsim 2 \times 6.8 \times 10^9 / 3.35 \times 10^{12} \approx 4.1$ ms.
- At $r = 2 \times 10^8$ updates/s (Hornet's headline rate): $B^{*} \approx 0.8$ million edges, about 0.05% of the graph.
- At $r = 6 \times 10^8$ updates/s (hash-based, near its $2^{20}$-batch rate): $B^{*} \approx 2.4$ million edges, about 0.15%.

Two caveats push the real break-even higher. A real rebuild also sorts, deduplicates and renumbers, so it costs several times the bandwidth bound. And the published update rates come from older GPUs (P100, TITAN V), so on an H100 both sides speed up. The lesson survives the caveats: dynamic structures win when batches are a small fraction of the graph, and the 2026 dynamic max-flow work found exactly that, with static recomputation winning once batches grew ([Kannappan et al., PVLDB 2026](https://arxiv.org/html/2511.05895)).

## ***How We Got Here***
---
*GPU dynamic graphs started as a port of a CPU structure (STINGER), then split into three lines: smarter memory management, hash tables borrowed from GPU hashing research, and packed memory arrays borrowed from databases.*

```mermaid
timeline
    title Dynamic graph structures on GPUs
    2016 : cuSTINGER - per-vertex arrays, GPU port of STINGER
    2017 : GPMA and GPMA+ - packed memory array on GPU (PVLDB)
    2018 : Hornet - power-of-two block arrays (HPEC)
         : faimGraph - paged lists, on-GPU memory manager (SC18)
         : SlabHash - warp-cooperative dynamic hash table (IPDPS)
    2020 : SlabGraph - one slab hash per vertex (IPDPS)
    2023 : LPMA - leveled PMA (TKDE)
         : GraphVine - edge-block trees
    2024 : Meerkat - dynamic BFS, SSSP, PageRank, TC, WCC on SlabGraph (IJPP)
         : DF-P PageRank on GPU - dynamic frontier with pruning
    2025 : PVLDB survey and experiment across six GPU systems
    2026 : Dynamic max flow (PVLDB 19), StreamTGN, GrAND dynamic ANN graphs
```

| Year | System | What it added | Source |
|---|---|---|---|
| 2016 | **cuSTINGER** (Green, Bader) | "The first data structure for maintaining dynamic graphs" on CUDA GPUs: one array per vertex in structure-of-arrays form, reallocate and copy when full. About 15k updates/s for single-update batches, over 1M/s at 10k, up to 10M/s for large batches on a K40; triangle counting 1–10% slower than CSR | [cuSTINGER](https://davidbader.net/publication/2016-gb/2016-gb.pdf) |
| 2017 | **GPMA / GPMA+** (Sha et al.) | Packed memory array on the GPU. GPMA locks segments; GPMA+ sorts updates and rebalances level by level with no locks; up to 20.42× over PMA and 18.30× over GPMA; analytics on par with cuSPARSE CSR | [arXiv 1709.05061](https://arxiv.org/pdf/1709.05061) |
| 2018 | **Hornet** (Busato, Green, Bombieri, Bader) | Power-of-two **block arrays** managed by bit trees and B+trees; "over 200 million updates per second"; 5–35% more memory than CSR; BFS up to 10% faster than CSR | [Hornet](https://davidbader.net/publication/2018-bgbb/2018-bgbb.pdf) |
| 2018 | **faimGraph** (Winter et al.) | Fully dynamic vertices and edges, all memory managed on the GPU with reuse queues; "up to 200 million edge updates per second" | [faimGraph](https://people.mpi-inf.mpg.de/alumni/d4/2026/rzayer/hpdgp.mpi-inf.mpg.de/pappe/faimGraph.pdf), [SC18](https://sc18.supercomputing.org/proceedings/tech_paper/tech_paper_pages/pap167.html) |
| 2020 | **SlabGraph** (Awad, Ashkiani, Porumbescu, Owens) | A slab hash per vertex; 3.4–14.8× faster insertion than prior work | [IPDPS 2020](https://par.nsf.gov/servlets/purl/10171714), [talk](https://maawad.github.io/talks/GpuDynamicGraphs_IPDPS20.pdf) |
| 2023 | **LPMA** (Zou, Zhang, Lin, Yu) | Leveled packed memory array for GPUs | [TKDE 2023](https://ieeexplore.ieee.org/abstract/document/10058017), [code](https://github.com/pkumod/LPMA) |
| 2024 | **Meerkat** (Concessao, Cheramangalath, Dev, Nasre) | Algorithm framework on SlabGraph with iterators over only the updated slabs; incremental and decremental BFS, SSSP, PageRank and triangle counting, incremental WCC | [arXiv 2305.17813](https://arxiv.org/pdf/2305.17813); IJPP 52(5-6), Dec 2024 ([record](https://vufind.katalog.k.utb.cz/SummonRecord/FETCH-LOGICAL-c319t-e2a98eeef37ca00b7ef3afd954026cbea5ea94bb497b977719bdf3db380bec573/Details)) |

The hash-table line grew directly out of GPU hashing research ([[Sorting and Hashing on GPUs]]): SlabHash (IPDPS 2018) showed that chaining becomes workable on a GPU when each list node is a 128-byte slab processed by a whole warp, and SlabGraph made each vertex's adjacency one such table.

## ***How It Works***
---
*Every structure runs the same batch pipeline: sort and deduplicate the batch, find room, write the edges, reclaim what was freed. They differ in how they find room. The algorithms then reuse the static frontier loop, seeded from the changed edges.*

### The Batch Update Pipeline

```mermaid
flowchart LR
    A[Batch of edge updates<br/>host or device] --> B[Radix sort by source<br/>remove in-batch duplicates]
    B --> C[Group by source vertex<br/>segment offsets via scan]
    C --> D{Room in the<br/>vertex's storage?}
    D -- yes --> E[Write edges in place<br/>check against existing edges]
    D -- no --> F[Allocate bigger block,<br/>new page or new slab]
    F --> G[Copy old edges with<br/>load-balanced kernel]
    G --> E
    E --> H[Reclaim freed blocks<br/>update degrees and pointers]
```

The steps borrow from static graph and sparse kernels:

- **Sorting the batch** groups updates by source, which turns many scattered writes into one contiguous write per vertex and removes duplicates inside the batch ([[Sorting and Hashing on GPUs]]).
- **Segment offsets** come from a [[Parallel Reduction and Scan|scan]] or run-length encoding; GPMA+ uses CUB's run-length encode and exclusive scan for exactly this ([Sha et al.](https://arxiv.org/pdf/1709.05061)).
- **Copying** reallocated lists is the same power-law load-balancing problem as a BFS advance, and Hornet uses the same binary-search load balancing ([[Work Stealing and Dynamic Load Balancing]]).
- **Duplicate checking against existing edges** is the expensive part for array-based designs (scan the vertex's list) and nearly free for hash-based ones (the insert itself finds the key).

### Growable Arrays: cuSTINGER and Hornet

**cuSTINGER** gave each vertex one array and, when it filled, allocated a larger one and copied the edges across. Insertions and deletions run as separate two-phase processes ([cuSTINGER](https://davidbader.net/publication/2016-gb/2016-gb.pdf)).

**Hornet** made the reallocation cheap and the memory bounded ([Hornet](https://davidbader.net/publication/2018-bgbb/2018-bgbb.pdf)):

- A vertex's edges sit in a **block** of $2^{k}$ slots, where $2^{k}$ is the smallest power of two that holds its degree. Over-allocation is at most 2× and averaged about 1.4× $|E|$ in the paper.
- Equal-sized blocks are grouped in **block arrays**. Each block array has a bit tree (a leaf per block, 1 = free; each internal node ORs its children), so finding a free block takes $O(\log |BA|)$ steps.
- One B+tree per block size tracks which block arrays still have free blocks.
- A batch update radix-sorts the batch by source, converts it to CSR, moves vertices that outgrow their block to a block of the next size, copies in parallel, then returns old blocks. A list shrinks to a smaller block when its degree falls below half its block size.

Because each list is still contiguous, scans look like CSR: Hornet reported BFS up to 10% faster than CSR (attributed to locality) at 5–35% more memory than CSR. On a P100 it reached up to 800 million updates/s, about 1 billion with duplicate checking off.

### Paged Lists and a GPU Allocator: faimGraph

faimGraph keeps each vertex's edges on **fixed-size pages** (64 bytes by default) chained into a linked list, and manages all memory on the device: one large allocation, with vertex data and edge pages growing from opposite ends ([faimGraph](https://people.mpi-inf.mpg.de/alumni/d4/2026/rzayer/hpdgp.mpi-inf.mpg.de/pappe/faimGraph.pdf)).

- Freed vertex IDs and pages go into **index queues**, and allocation pops from a queue before growing the region, so allocation is $O(1)$ and memory is reused instead of leaking under churn.
- That made faimGraph the first GPU structure with fully dynamic **vertices**: 2–50 million vertex insertions per second.
- On a Titan Xp it reported up to 200 million edge updates/s, uniform insertion 1.6–16.5× faster than Hornet at 100k-edge batches, and PageRank 1.5–5.5× faster than cuSTINGER.

The cost is a pointer hop per page during scans; a 64-byte page holds only 16 four-byte neighbor IDs, so a high-degree vertex is a long chain.

### Per-Vertex Hash Tables: SlabGraph and Meerkat

SlabGraph replaces each adjacency list with a **slab hash** ([Awad et al.](https://par.nsf.gov/servlets/purl/10171714)):

- A **vertex dictionary** (an array indexed by vertex ID) points to each vertex's table, so growing the vertex set copies pointers only.
- The number of base buckets is $\lceil |A_u| / (lf \cdot B_c) \rceil$ with load factor $lf = 0.7$ and bucket capacity $B_c = 15$ key-value pairs (map variant, for weighted edges) or 30 keys (set variant). Each bucket is a chain of 128-byte slabs; collision slabs come from a dynamic slab allocator.
- **Warp-cooperative work sharing:** each thread owns one update, but the warp processes the 32 threads' updates one at a time, all 32 lanes reading one slab together so the access is coalesced. The catch is that all lanes must be active, so these operations cannot sit inside divergent branches ([[Warp Divergence and Warp-Level Primitives]]).
- **Inserts** use replace semantics, so an edge is never stored twice and degrees stay exact. **Deletes** write a tombstone; inserts skip tombstones and append at the chain's end.

On a TITAN V, edge insertion at batch $2^{16}$ ran at about 501 million edges/s versus 92 (faimGraph) and 34 (Hornet); at $2^{20}$ it reached about 665 million versus Hornet's 84.

```mermaid
xychart-beta
    title "Edge insertion, batch 2^16, TITAN V (million edges/s)"
    x-axis ["Hornet", "faimGraph", "SlabGraph"]
    y-axis "Million edges/s" 0 --> 550
    bar [33.67, 92.47, 501.33]
```

The price shows up in scans: an unsorted hash table cannot do merge-based set intersection, so static triangle counting was usually slower than on the sorted structures (for example 222 ms versus Hornet's 22 ms on `ldoor`), and insertion throughput "drops by a factor of 2.5" when chains average length 5.

**Meerkat** builds an algorithm framework on SlabGraph ([Meerkat](https://arxiv.org/pdf/2305.17813)):

- It moves head-slab allocation into one large `cudaMalloc` for the whole graph, cutting memory 1.4–3.67× versus per-vertex allocation.
- An **UpdateIterator** visits only slabs that received new edges in the last batch, using per-slab-list `is_updated` and `alloc_addr` fields; this is what lets incremental algorithms touch only new edges.
- On an RTX 2080 Ti it reported 12.6× faster queries and 12.94× faster bulk inserts than Hornet, and faster static BFS (1.17×), SSSP (1.32×), PageRank (1.74×) and WCC (6.08×) on average; static triangle counting remained the exception, with Hornet 31× faster on average.

### Packed Memory Arrays: GPMA and LPMA

A **packed memory array** keeps all edges in one sorted array with gaps, so the layout stays CSR-like and scans stay fast, while inserts usually land in a nearby gap ([Sha et al.](https://arxiv.org/pdf/1709.05061)). [[Packed Memory Arrays on GPUs]] covers the structure, its density bounds and the GPU kernels in depth.

- The array is split into leaf segments of $O(\log N)$ slots, and segments pair up into a binary tree of larger segments.
- Each tree level has a density range $[\rho, \tau]$: in the paper's example, leaves of 4 slots allow 8–92% full, and 32-slot segments allow 40–80%.
- When an insert pushes a segment past $\tau$ (or a delete below $\rho$), the nearest ancestor whose density is still in range **redistributes** its elements evenly. Amortized cost is $O(\log^2 N)$ worst case.

**GPMA** gives each insert a thread that locks segments on the way up, retrying on conflict; the authors list uncoalesced access, atomic locks, conflicts and uneven work as its bottlenecks. **GPMA+** removes locks: sort the batch, group it by target leaf, then rebalance bottom-up one level at a time, assigning each segment to a warp, a block (in [[Shared Memory and Bank Conflicts|shared memory]]) or the whole device by its size. GPMA+ reported up to 20.42× over PMA and 18.30× over GPMA, with BFS, connected components and PageRank on the updated graph close to cuSPARSE CSR speed. **LPMA** (TKDE 2023) is the leveled successor from Lei Zou's group, and the only one of six systems in the 2025 benchmark that natively separates updates from queries ([PVLDB 2025](https://www.vldb.org/pvldb/vol18/p599-lin.pdf)).

### Incremental BFS and SSSP

With insertions only, a vertex's BFS depth or shortest distance can only go **down**, and only if some path now uses a new edge. So the incremental algorithm is the static frontier loop from [[Graph Analytics on GPUs]] with a different starting frontier: the targets of inserted edges that improved. Meerkat seeds its incremental BFS and SSSP exactly this way ([Meerkat](https://arxiv.org/pdf/2305.17813)).

```cuda
__global__ void seed_from_inserts(const int* src, const int* dst, int nb,
                                  int* depth, int* frontier, int* frontier_len) {
  int i = blockIdx.x * blockDim.x + threadIdx.x;
  if (i >= nb) return;
  int u = src[i], v = dst[i];
  int du = depth[u];
  if (du == INT_MAX) return;
  int cand = du + 1;
  if (atomicMin(&depth[v], cand) > cand)
    frontier[atomicAdd(frontier_len, 1)] = v;
}
```

Line by line:

- **Signature:** the batch's inserted edges arrive as two arrays (`src`, `dst`) of length `nb`; `depth` is last round's BFS answer, kept on the GPU between batches.
- **`i = ...; if (i >= nb) return;`** one thread per inserted edge.
- **`du = depth[u]; if (du == INT_MAX) return;`** if the new edge starts at an unreachable vertex, it cannot shorten anything, so the thread stops.
- **`cand = du + 1`** the depth $v$ would have if reached through the new edge.
- **`atomicMin(&depth[v], cand) > cand`** lowers $v$'s depth if the candidate is better; the old value comes back, so the thread knows whether it actually improved $v$. Several new edges may hit the same $v$, which is why this is an atomic ([[CUDA Memory Model and Atomics]]).
- **`frontier[atomicAdd(...)] = v`** an improved $v$ joins the next frontier. Duplicates are possible and are removed by the usual filter step.

After seeding, the normal advance/filter loop propagates the improvement outward, touching only vertices whose depth changes. For weighted SSSP replace `+ 1` with the edge weight.

### Decremental Updates and the Dependence Tree

Deletions are harder: a deleted edge can **raise** distances, and a vertex cannot tell locally whether some other path still gives it the old distance. Meerkat's decremental BFS and SSSP keep a **dependence tree**, each vertex's parent on its current shortest path ([Meerkat](https://arxiv.org/pdf/2305.17813)):

1. If a deleted edge is a tree edge $(p, v)$, mark $v$ invalid.
2. Propagate invalidation down the tree: every descendant of $v$ may have lost its path.
3. Build a frontier from the **valid** vertices bordering the invalidated region, and rerun the frontier loop to give the invalid vertices new distances.

Deleting a non-tree edge changes nothing. The cost depends on how much of the tree hangs below the deleted edges: deleting an edge near the source of a BFS can invalidate most of the graph, which is why fully dynamic algorithms usually lose to recomputation for large or unlucky delete batches.

### Incremental PageRank: Warm Starts and Dynamic Frontiers

PageRank has no "affected subtree", since any edge change moves every rank a little. Two strategies:

- **Warm start (naive-dynamic):** start power iteration from the previous ranks instead of uniform ones. Meerkat does this; on Orkut with 10K-edge incremental batches it converged in about 20% of the static iterations, but each iteration still touches the whole graph ([Meerkat](https://arxiv.org/pdf/2305.17813)).
- **Dynamic frontier (DF) and DF with pruning (DF-P):** mark only vertices near changed edges as affected and iterate on them; when a vertex's rank changes by more than a frontier tolerance, mark its out-neighbors; with pruning, drop a vertex whose rank has settled ([Sahu, arXiv 2404.08299](https://arxiv.org/html/2404.08299v2)).

The DF-P GPU implementation (A100, April 2024) uses tolerances of $10^{-6}$ for the frontier and pruning, $10^{-10}$ for convergence, splits vertices into low-degree (thread per vertex) and high-degree (block per vertex) sets, and reports:

| Comparison | Result |
|---|---|
| Static GPU PageRank vs Hornet / Gunrock | 31× / 5.9× faster (sk-2005 in 4.2 s, 471 million edges/s) |
| DF-P vs static, real dynamic graphs (batches $10^{-5}$ to $10^{-3}$ of edges) | 2.1× faster |
| DF-P vs static, large static graphs with random batches (80% inserts) | 3.1× faster |

The trade is approximation: DF-P stops propagating changes below a tolerance, so ranks can drift slightly from a full recomputation.

### Triangles, Components and Flows

- **Triangle counting** updates the count with inclusion-exclusion over triangles that touch batch edges, intersecting only the endpoints' neighbor lists (Meerkat). Hornet used dynamic triangle counting inside k-truss decomposition at about 48 million updates/s ([Hornet](https://davidbader.net/publication/2018-bgbb/2018-bgbb.pdf)).
- **Weakly connected components** are easy under inserts (union-find over new edges, scanning only updated slabs) and, in Meerkat's words, unsolved on GPUs under deletes, because a deleted edge may or may not split a component.
- **Max flow** (PVLDB 2026) keeps the previous residual graph, adjusts capacities in place, pushes back excess flow where a capacity fell below the current flow, and reruns push-relabel only until no active vertices remain. On a V100 it reached 8.8× (Stack Overflow) and 21.3× (Wikiwt) over static recomputation at 1% incremental updates, but static recomputation won on UK-2002 and at larger batches. It uses a bi-directional CSR, not a dynamic structure, because capacity changes do not alter the edge set ([Kannappan, Kumar and Nasre](https://arxiv.org/html/2511.05895)).

## ***Where It Is Now***
---
*As of late November 2026, dynamic graphs on GPUs are a mature research area without a production library: the structures date from 2016–2023, an independent 2025 benchmark has mapped which wins where, and new work applies the incremental idea to flows, GNN serving and vector indexes.*

| Item | Status (Nov 2026) | Source |
|---|---|---|
| Production libraries | cuGraph 26.10's graph functions build graphs from edge lists, renumber and decompress; no function for inserting or deleting edges in an existing graph is documented, so pipelines rebuild snapshots (inferred from the API reference) | [cuGraph 26.10 graph functions](https://docs.nvidia.com/cugraph/26.10/api_docs/cugraph_cpp/graph_functions_cpp/) |
| Independent benchmark | PVLDB 18(3), 2025: cuSTINGER, Hornet, faimGraph, Gunrock (with a SlabHash dynamic store), GPMA and LPMA on A100-40GB. Hash-based Gunrock fastest at updates by 3.55–122.6×; GPMA, LPMA and cuSTINGER fastest for BFS and PageRank thanks to vertex-ordered locality; only LPMA natively supports mixed updates and queries | [Lin, Zou, Su](https://www.vldb.org/pvldb/vol18/p599-lin.pdf) |
| Benchmark's advice | Hash tables for update-heavy work; convert to a compact layout for analytics when real-time answers are not required; allocate big up front with custom memory management; concurrency control and mixed workloads remain open | [Lin, Zou, Su](https://www.vldb.org/pvldb/vol18/p599-lin.pdf) |
| Algorithm frameworks | Meerkat published in IJPP 52(5-6), Dec 2024; DF-P PageRank on GPU (Apr 2024) | [Meerkat record](https://vufind.katalog.k.utb.cz/SummonRecord/FETCH-LOGICAL-c319t-e2a98eeef37ca00b7ef3afd954026cbea5ea94bb497b977719bdf3db380bec573/Details), [DF-P](https://arxiv.org/html/2404.08299v2) |
| Dynamic max flow | PVLDB 19(1), 2026: residual reuse on GPU; up to 21.3× at 1% updates; static wins as batches grow | [arXiv 2511.05895](https://arxiv.org/html/2511.05895) |
| Streaming temporal GNNs | StreamTGN (arXiv, Mar 2026) keeps node memory on the GPU and recomputes only nodes within $L$ hops of new edges; 4.5–739× for global embedding refresh over TGL on TGN, 2.3–3.7× per-batch latency, one RTX 4090; "identical accuracy" is the authors' claim, and its approximate delta mode is bounded-error ([[Streaming Temporal GNN Serving]]) | [StreamTGN](https://arxiv.org/html/2603.21090) |
| Dynamic ANN graphs | GrAND (PVLDB vol. 20) does GPU-native inserts and deletes on CAGRA and Vamana graph indexes with lock-free adjacency updates | [GrAND](https://arxiv.org/pdf/2608.21163); see [[Approximate Nearest Neighbor Search on GPUs]] and [[Filtered and Streaming Vector Search on GPUs]] |
| Hash-table correctness | WarpSpeed (Sep 2025) observed duplicate keys in SlabHash under concurrent inserts and deletes, a warning for any slab-based adjacency that relaxes phase separation | [arXiv 2509.16407](https://arxiv.org/pdf/2509.16407); see [[Sorting and Hashing on GPUs]] |

Trends worth naming:

- **The structure question is answered; the algorithm question is not.** The 2025 benchmark settles the classic trade (hash for updates, sorted for scans). New papers since are about incremental algorithms for specific problems (flows, embeddings, ANN repair), each with its own "affected region" rule.
- **Recompute stays competitive.** Faster HBM makes rebuilds cheaper every generation, so the break-even batch keeps shrinking relative to the graph, and several 2026 results report static recomputation winning at modest batch sizes.
- **The demand moved to AI workloads.** The most active streaming-graph work in 2026 serves temporal GNNs ([[Streaming Temporal GNN Serving]]) and vector indexes, not classic BFS or PageRank, and it lives inside those systems rather than in a general graph library.

## ***Trade-offs & Open Problems***
---
*Every design trades update speed for scan speed and memory. The open problems are the ones the batch model hides: overlapping updates with queries, handling deletes, and scaling beyond one GPU.*

| Choice | Wins | Loses |
|---|---|---|
| Rebuild CSR per batch | Fastest analytics, simplest code, no extra memory | Cost proportional to the whole graph; loses for small batches |
| Growable arrays (Hornet) | Near-CSR scans, sorted lists possible | Reallocation and copying on growth; up to 2× slack |
| Paged lists (faimGraph) | Fully dynamic vertices, memory reuse | Pointer hops on scans, short pages for high-degree vertices |
| Hash tables (SlabGraph, Meerkat) | Fastest updates, free deduplication, O(1) edge lookup | Unsorted: slow set intersection (triangles); tombstones and empty slots waste memory and scan time |
| Packed memory arrays (GPMA, LPMA) | CSR-like scans, fastest BFS and PageRank in the 2025 benchmark | Rebalancing cascades make update cost uneven; slower updates than hashing |
| Incremental algorithms | Work proportional to the change | Extra state (dependence trees, flags), approximation (DF-P), and worse-than-static behavior for big or unlucky delete batches |

Open problems:

- **Concurrent updates and queries.** Nearly every GPU system is phase-concurrent. The 2025 benchmark found coarse locks on LPMA "significantly increased" runtime, while fine-grained per-page locks helped faimGraph; correct lock-free mixed operation is unsolved, and WarpSpeed's duplicate keys show how easy it is to get wrong ([PVLDB 2025](https://www.vldb.org/pvldb/vol18/p599-lin.pdf); [WarpSpeed](https://arxiv.org/pdf/2509.16407)).
- **Deletes.** Decremental connectivity on GPUs is unsolved (Meerkat); decremental BFS and SSSP degrade when deletes hit near the root; tombstones are rarely compacted (SlabGraph only notes they "can later be completely flushed out"; GraphVine lists compaction as future work).
- **Memory stability.** Reorganizing data mid-run causes unstable performance; the benchmark's advice is large upfront allocation with custom management, the faimGraph approach.
- **Multi-GPU.** Naive partitioning is fine for edge lookups, but cross-partition edges make complex patterns slower on four GPUs than on one ([PVLDB 2025](https://www.vldb.org/pvldb/vol18/p599-lin.pdf); [[Multi-GPU Communication - NVLink and NCCL]]).
- **No production library.** Production users rebuild snapshots in cuGraph or cuDF; the research structures were evaluated on Kepler through Ampere GPUs and none is part of an NVIDIA or RAPIDS library.
- **Accuracy contracts.** Approximate incremental algorithms (DF-P, drift-aware GNN refresh) need a policy for when to resynchronize with a full recomputation.

## ***Resources***
---
*The structure papers first, then the benchmark that compares them, then the incremental algorithms.*

**Structures**
- [cuSTINGER: Supporting Dynamic Graph Algorithms for GPUs](https://davidbader.net/publication/2016-gb/2016-gb.pdf): Green and Bader, 2016. The first GPU dynamic graph structure.
- [Hornet: An Efficient Data Structure for Dynamic Sparse Graphs and Matrices on GPUs](https://davidbader.net/publication/2018-bgbb/2018-bgbb.pdf): Busato, Green, Bombieri and Bader, HPEC 2018.
- [faimGraph: High Performance Management of Fully-Dynamic Graphs under Tight Memory Constraints on the GPU](https://people.mpi-inf.mpg.de/alumni/d4/2026/rzayer/hpdgp.mpi-inf.mpg.de/pappe/faimGraph.pdf): Winter et al., [SC18](https://sc18.supercomputing.org/proceedings/tech_paper/tech_paper_pages/pap167.html).
- [Accelerating Dynamic Graph Analytics on GPUs (GPMA, technical report)](https://arxiv.org/pdf/1709.05061): Sha, Li, He and Tan.
- [Dynamic Graphs on the GPU](https://par.nsf.gov/servlets/purl/10171714): Awad, Ashkiani, Porumbescu and Owens, IPDPS 2020 ([slides](https://maawad.github.io/talks/GpuDynamicGraphs_IPDPS20.pdf)).
- [An Efficient Data Structure for Dynamic Graph on GPUs (LPMA)](https://ieeexplore.ieee.org/abstract/document/10058017): Zou, Zhang, Lin and Yu, TKDE 2023 ([code](https://github.com/pkumod/LPMA)).
- [GraphVine: A Data Structure to Optimize Dynamic Graph Processing on GPUs](https://arxiv.org/pdf/2306.08252): Krishnan, Tavva and Nasre.

**Comparison**
- [Towards Sufficient GPU-accelerated Dynamic Graph Management: Survey and Experiment](https://www.vldb.org/pvldb/vol18/p599-lin.pdf): Lin, Zou and Su, PVLDB 18(3), 2025. Best single read for choosing a design.

**Algorithms**
- [Meerkat: A Framework for Dynamic Graph Algorithms on GPUs](https://arxiv.org/pdf/2305.17813): Concessao, Cheramangalath, Dev and Nasre, IJPP 2024.
- [Efficient GPU Implementation of Static and Incrementally Expanding DF-P PageRank for Dynamic Graphs](https://arxiv.org/html/2404.08299v2): Sahu, 2024.
- [Efficient Dynamic MaxFlow Computation on GPUs](https://arxiv.org/html/2511.05895): Kannappan, Kumar and Nasre, PVLDB 19, 2026.
- [StreamTGN: A GPU-Efficient Serving System for Streaming Temporal Graph Neural Networks](https://arxiv.org/html/2603.21090): Zhang et al., 2026.
- [GrAND: GPU-based Dynamic Graph Indexes for ANN Search](https://arxiv.org/pdf/2608.21163): PVLDB vol. 20.

**Hashing background**
- [WarpSpeed](https://arxiv.org/pdf/2509.16407): McCoy and Pandey, 2025; concurrent GPU hash table designs and their correctness pitfalls.

## ***Related Notes***
---
*Where the static pieces and the neighboring workloads live.*

- [[Graph Analytics on GPUs]] — The static frontier loop, CSR and load balancing that every dynamic algorithm reuses.
- [[Graph Neural Network Data Loading on GPUs]] — Sampling and feature stores; streaming temporal GNNs are the newest dynamic-graph consumer.
- [[Streaming Temporal GNN Serving]] — StreamTGN's GPU-resident node memory and dirty-node recompute in depth.
- [[Sorting and Hashing on GPUs]] — SlabHash and the concurrent hash tables behind hash-based adjacency; radix sort for batch preprocessing.
- [[Sparse Linear Algebra on GPUs]] — CSR and its rebuild cost; dynamic graphs are evolving sparse matrices.
- [[Parallel Reduction and Scan]] — Segment offsets and frontier compaction in every batch update.
- [[Work Stealing and Dynamic Load Balancing]] — Load-balanced copying of power-law adjacency lists.
- [[CUDA Memory Model and Atomics]] — `atomicMin` seeding, lock-based GPMA and the concurrency questions.
- [[Warp Divergence and Warp-Level Primitives]] — Warp-cooperative slab processing and its all-lanes-active rule.
- [[Shared Memory and Bank Conflicts]] — Block-level segment rebalancing in GPMA+.
- [[Incremental Recoloring for Changing Scatter Patterns]] — Dynamic graph coloring on GPUs (LVCU) and the repair-vs-rebuild crossover for scatter schedules.
- [[Packed Memory Arrays on GPUs]] — The PMA in depth: density bounds, GPMA+'s level-by-level kernels, LPMA's leveled growth.
- [[Memory Coalescing]] — Why sorted, contiguous adjacency scans faster than hash slabs and pages.
- [[Approximate Nearest Neighbor Search on GPUs]] — GrAND's streaming inserts and deletes on graph indexes.
- [[Filtered and Streaming Vector Search on GPUs]] — GrAND and SVFusion in detail, next to cuVS extend, merge and tombstone filters.
- [[GPU Databases and Dataframes]] — Where edge lists usually live, and the rebuild path through cuDF.
- [[Multi-GPU Communication - NVLink and NCCL]] — Cross-partition edges in multi-GPU dynamic graphs.
- [[Parallel Graph Coloring, MIS and Matching on GPUs]] — Includes DMG-MIS, which keeps an independent set valid under batched edge updates.
- [[Incremental Sorting of Slowly Changing Keys on GPUs]] — Batch merge against rebuild, for keys in simulations.
