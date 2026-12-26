---
tags:
  - gpu-programming
  - kernels
  - data-structures
  - packed-memory-array
  - pma
  - gpma
  - lpma
  - dynamic-graphs
  - csr
  - batch-updates
aliases:
  - PMA on GPUs
  - GPMA
  - GPMA+
  - LPMA
  - Packed Memory Array
  - Sorted Array with Gaps
status: complete
sources:
  - https://arxiv.org/pdf/1709.05061
  - https://www.vldb.org/pvldb/volumes/11/paper/Accelerating%20Dynamic%20Graph%20Analytics%20on%20GPUs
  - https://desert0616.github.io/publications/vldb_gpma_slides.pdf
  - https://mod.wict.pku.edu.cn/docs/20230529103145853707.pdf
  - https://ieeexplore.ieee.org/abstract/document/10058017
  - https://github.com/pkumod/LPMA
  - https://ics.uci.edu/~goodrich/teach/cs263/notes/2006-BenderHu-pods-apma.pdf
  - https://people.csail.mit.edu/hjxu/papers/pcsr.pdf
  - https://people.csail.mit.edu/hjxu/papers/ppcsr-alenex.pdf
  - https://arxiv.org/pdf/2305.05055
  - https://ppopp24.sigplan.org/details/PPoPP-2024-papers/19/CPMA-An-Efficient-Batch-Parallel-Compressed-Set-Without-Pointers
  - https://webpages.uncc.edu/ddai/data/ccgrid22_vcsr_raqib.pdf
  - https://arxiv.org/pdf/2403.02665
  - https://arxiv.org/pdf/2401.17018
  - https://vldb.org/pvldb/vol18/p599-lin.pdf
  - https://arxiv.org/pdf/2502.10959
  - https://arxiv.org/html/2603.11596
  - https://www.nvidia.com/en-us/data-center/h100/
  - https://docs.nvidia.com/cugraph/26.10/api_docs/cugraph_cpp/graph_functions_cpp/
  - https://www.vldb.org/pvldb/vol19/p1740-sun.pdf
created: 2026-12-09
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Layout - Segments, an Implicit Tree and Gaps|The Layout - Segments, an Implicit Tree and Gaps]]
    - [[#Density Bounds|Density Bounds]]
    - [[#What It Costs|What It Costs]]
    - [[#Worked Example - 100 Million Edges on an H100|Worked Example - 100 Million Edges on an H100]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Sequential Insert|The Sequential Insert]]
    - [[#GPMA - One Thread per Update, Locks on the Way Up|GPMA - One Thread per Update, Locks on the Way Up]]
    - [[#GPMA+ - Sort, Group, Rebalance Level by Level|GPMA+ - Sort, Group, Rebalance Level by Level]]
    - [[#Warp, Block and Device Segment Kernels|Warp, Block and Device Segment Kernels]]
    - [[#A Warp-Level TryInsert, Line by Line|A Warp-Level TryInsert, Line by Line]]
    - [[#Deletes and Growth|Deletes and Growth]]
    - [[#LPMA - Levels Instead of Doubling|LPMA - Levels Instead of Doubling]]
    - [[#A Graph on a PMA - CSR with Gaps|A Graph on a PMA - CSR with Gaps]]
    - [[#What the CPU Line Adds - Locks per Leaf and Compression|What the CPU Line Adds - Locks per Leaf and Compression]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*A packed memory array (PMA) is a sorted array that deliberately keeps gaps, so an insert usually shifts a few slots instead of the whole array. On GPUs it is the structure that keeps a dynamic graph in CSR order: scans stay as fast as CSR while batches of edge updates are applied in place.*

- **What it is.** One contiguous sorted array of $N$ slots, cut into leaf segments of about $\log N$ slots, with an implicit binary tree over the segments. Each tree level has a density range; when a segment gets too full, the smallest ancestor still within its range spreads its elements out evenly ([Bender and Hu](https://ics.uci.edu/~goodrich/teach/cs263/notes/2006-BenderHu-pods-apma.pdf)).
- **Cost.** $O(\log^2 N)$ amortized element moves per insert in the worst case, but a scan of $L$ elements costs $O(1 + L/B)$ memory transfers, the same as a plain array.
- **GPU versions.** **GPMA** (Sha, Li, He, Tan; PVLDB 11(1), 2017) gives each update a thread and locks segments on the way up. **GPMA+** drops the locks: sort the batch, group it by leaf with a [[Parallel Reduction and Scan|scan]], then rebalance one tree level at a time with a warp, a block or the whole device per segment, depending on segment size; it reported up to 20.42× over a sequential PMA and 18.30× over GPMA ([technical report](https://arxiv.org/pdf/1709.05061)).
- **LPMA** (Zou, Zhang, Lin, Yu; TKDE 2023) stores the tree's levels as separate arrays, so growing adds a level instead of copying everything into a doubled array; it reported 6–9× (batches of $10^4$) and 10–20× ($10^5$) over GPMA+ on all updates ([paper](https://mod.wict.pku.edu.cn/docs/20230529103145853707.pdf)).
- **Where it stands (Dec 2026).** An independent A100 benchmark found PMA-based GPMA and LPMA among the fastest dynamic structures for BFS and PageRank, but slower to update than hash-based adjacency; LPMA won mixed update-and-query batches ([PVLDB 18(3), 2025](https://vldb.org/pvldb/vol18/p599-lin.pdf)). No vendor library ships a GPU PMA.

## ***The Problem***

---

*Sorted, contiguous data is what GPUs read fastest, and it is exactly what refuses to take an insert. The PMA is a compromise: pay a bounded amount of shifting so that the data stays sorted and nearly contiguous.*

A plain sorted array, like the edge array of a [[Sparse Linear Algebra on GPUs|CSR]] graph, is ideal for reading. Neighbors of a vertex sit side by side, so a warp reads them with [[Memory Coalescing|coalesced]] loads, and lookups are a binary search. But inserting one element in the middle shifts everything after it: $O(N)$ work for one edge. Applying a batch means sorting the batch, merging it into the array and rewriting the row offsets, which still reads and writes the whole structure ([[Dynamic and Streaming Graphs on GPUs]] works through this rebuild cost).

The other common answer is to give up contiguity: per-vertex growable arrays, linked pages or hash slabs. Those take inserts cheaply, but traversals now chase pointers or skip through half-empty slabs, and the 2025 benchmark found that the structures keeping neighbors in vertex-ID order were the ones that stayed fastest for BFS and PageRank ([Lin, Zou, Su](https://vldb.org/pvldb/vol18/p599-lin.pdf)).

The PMA sits between the two. It keeps one sorted array, so scans and binary search work as before, but spreads empty slots through it so most inserts only move elements inside a small neighborhood. The open question for GPUs is how to apply thousands of such inserts at once without threads fighting over the same neighborhoods.

## ***Foundations***

---

*Three ideas carry the whole structure: leaf segments with an implicit tree over them, density bounds that get stricter toward the root, and rebalancing by even redistribution.*

### The Layout - Segments, an Implicit Tree and Gaps

- **Slots.** $N$ slots hold the sorted keys; empty slots hold a sentinel (for example all ones). Keys are kept in order across the whole array, gaps included.
- **Leaf segments.** The array is cut into segments of $\Theta(\log N)$ slots ([Sha et al.](https://arxiv.org/pdf/1709.05061)).
- **Implicit tree.** Two neighboring segments form a parent "window", two windows form the next level, and so on up to the root, which is the whole array. No pointers are stored: a segment's parent is found by index arithmetic, the way a heap is.
- **Height.** With $\Theta(N/\log N)$ leaves, the tree has height $h = \lg N - \lg\lg N + O(1)$ ([Bender and Hu](https://ics.uci.edu/~goodrich/teach/cs263/notes/2006-BenderHu-pods-apma.pdf)).

### Density Bounds

The density of a window is its element count divided by its slot count. Every height $\ell$ (leaves are $\ell = 0$, the root is $\ell = h$) has a range $[\rho_\ell, \tau_\ell]$, set by straight-line interpolation between the leaf bounds and the root bounds ([Bender and Hu](https://ics.uci.edu/~goodrich/teach/cs263/notes/2006-BenderHu-pods-apma.pdf)):

$$
\tau_\ell = \tau_h + (\tau_0 - \tau_h)\,\frac{h-\ell}{h}, \qquad
\rho_\ell = \rho_h - (\rho_h - \rho_0)\,\frac{h-\ell}{h}
$$

In plain words: small windows may be almost full or almost empty, but the bigger the window, the closer to the middle its density must stay. That is what guarantees that a rebalance at a high level leaves plenty of room everywhere below it. The bounds must satisfy $\rho_0 < \dots < \rho_h < \tau_h < \dots < \tau_0$ and $2\rho_h < \tau_h$, so that halving or doubling the array never lands it outside the root's range.

GPMA's worked example uses a 32-slot array with $\tau_0 = 0.92$, $\tau_h = 0.80$, $\rho_0 = 0.08$, $\rho_h = 0.40$ and $h = 3$ ([Sha et al.](https://arxiv.org/pdf/1709.05061)). Plugging in level 1: $\tau_1 = 0.80 + 0.12 \times \tfrac{2}{3} = 0.88$ and $\rho_1 = 0.40 - 0.32 \times \tfrac{2}{3} \approx 0.19$, which matches the paper's table:

| Level | Leaf | 1 | 2 | 3 (root) |
|---|---|---|---|---|
| Window size (slots) | 4 | 8 | 16 | 32 |
| $\rho$ (lower bound) | 0.08 | 0.19 | 0.29 | 0.40 |
| $\tau$ (upper bound) | 0.92 | 0.88 | 0.84 | 0.80 |
| Min / max entries | 1 / 3 | 2 / 6 | 4 / 12 | 8 / 24 |

In that example, inserting the key 48 into a leaf that already holds 3 entries would exceed the leaf's maximum of 3. Its parent (8 slots) is also too full, so the insert climbs to the 16-slot window covering slots 16–31, which has room, and that window's entries are spread out evenly.

### What It Costs

| Operation | Cost | Plain reading |
|---|---|---|
| Insert or delete (worst-case pattern) | $O(\log^2 N)$ amortized moves; $O(1 + \log^2 N / B)$ amortized memory transfers | Each element is moved about $\log N$ times per level, over $\log N$ levels |
| Insert (average, and for sequential patterns with the adaptive PMA) | $O(\log N)$ amortized moves | Most inserts land in a leaf with room |
| Scan of $L$ elements | $O(1 + L/B)$ transfers | Gaps cost a constant factor; order and contiguity are kept |
| Search | $O(\log N)$ | Binary search, skipping gaps |
| GPMA+ batch insert on $K$ processing units | $O(1 + \log^2 N / K)$ amortized per update | Linear speedup over the sequential PMA in $K$ ([Sha et al.](https://arxiv.org/pdf/1709.05061)) |

$B$ is the number of elements in one memory transfer (a cache line on a CPU, a 32-byte sector or 128-byte line on a GPU). Bounds for the first three rows are from [Bender and Hu](https://ics.uci.edu/~goodrich/teach/cs263/notes/2006-BenderHu-pods-apma.pdf).

### Worked Example - 100 Million Edges on an H100

*A back-of-envelope estimate, not a measurement: it shows why touching a few segments beats rewriting the array, and what the gaps cost on reads.*

Take a graph with 100 million edges, each stored as one 8-byte key (32-bit source and 32-bit destination packed together, so sorting by key sorts by source then destination). Use an H100 SXM's 3.35 TB/s of HBM bandwidth ([NVIDIA](https://www.nvidia.com/en-us/data-center/h100/)).

| Quantity | CSR edge array | PMA at 60% average density |
|---|---|---|
| Size | $10^8 \times 8\,\text{B} = 0.80\,\text{GB}$ | $0.80 / 0.6 \approx 1.33\,\text{GB}$ |
| One full scan at 3.35 TB/s | $\approx 0.24\,\text{ms}$ | $\approx 0.40\,\text{ms}$ |
| Rebuild for any batch (read + write the array once) | $\geq 1.6\,\text{GB} \to \geq 0.48\,\text{ms}$, plus the batch sort and offset scan | not needed |
| Batch of $10^4$ inserts into distinct leaves | | leaf of 32 slots $= 256\,\text{B}$; read + write $10^4$ leaves $\approx 5\,\text{MB} \to \approx 1.5\,\mu\text{s}$ of traffic |

So the PMA pays about 1.7× on every full scan (the gap ratio $1/0.6$) and wins on every small batch, because its update traffic scales with the segments touched rather than with the graph. In practice a $10^4$-insert batch is bound by kernel launches, sorting and the occasional high-level rebalance, not by those 5 MB; and when the root overflows, the whole array is copied once anyway (see [[#Deletes and Growth|Deletes and Growth]]). The leaf size of 32 slots is chosen here because $\lg(1.67 \times 10^8) \approx 27$ and a warp has 32 lanes.

## ***How We Got Here***

---

*The PMA is a 1981 database idea, given cache-oblivious bounds around 2000, turned into graph storage in 2017–2018, and ported to GPUs by database groups rather than by GPU vendors.*

```mermaid
timeline
    title Packed memory arrays, from file maintenance to GPU graphs
    1981 : Itai, Konheim and Rodeh - sparse table for sorted files
    2000 : Bender, Demaine, Farach-Colton - PMA inside cache-oblivious B-trees
    2006 : Bender and Hu - adaptive PMA predicts insert patterns
    2017 : GPMA and GPMA+ - first GPU PMA (PVLDB 11)
    2018 : PCSR - CSR whose edge array is a PMA
    2019 : Rewired PMA - De Leo and Boncz
    2021 : PPCSR - parallel PMA with leaf locks
         : Teseo - PMA-based transactional graph store
    2022 : VCSR - vertex-centric PMA
    2023 : LPMA - leveled GPU PMA (TKDE)
    2024 : CPMA and F-Graph - compressed batch-parallel PMA (PPoPP)
         : Qiu et al. build GPU subgraph matching on GPMA
    2025 : A100 benchmark of six GPU dynamic-graph systems (PVLDB 18)
```

| Year | Work | What it added | Source |
|---|---|---|---|
| 1981 | Itai, Konheim, Rodeh | The original "sparse table": a sorted file with gaps and density control | cited in [CPMA](https://arxiv.org/pdf/2305.05055) |
| 1982–1992 | Willard | Density control and worst-case insertion bounds | cited in [CPMA](https://arxiv.org/pdf/2305.05055) |
| 2000/2005 | Bender, Demaine, Farach-Colton | The PMA as the base of cache-oblivious B-trees; the analysis later work uses | cited in [CPMA](https://arxiv.org/pdf/2305.05055) |
| 2006 | Bender and Hu, PODS (journal version ACM TODS 2007) | Adaptive PMA: rebalance unevenly, leaving more gaps where recent inserts landed; sequential, "hammer" and random inserts drop to $O(\log N)$ amortized moves; about 5–7× faster on sequential inserts | [paper](https://ics.uci.edu/~goodrich/teach/cs263/notes/2006-BenderHu-pods-apma.pdf) |
| 2017 | **GPMA / GPMA+** (Sha, Li, He, Tan), PVLDB 11(1) | First GPU PMA; lock-based and lock-free batch updates; warp, block and device kernels by segment size; multi-GPU on up to 1.8B edges | [technical report](https://arxiv.org/pdf/1709.05061), [PVLDB page](https://www.vldb.org/pvldb/volumes/11/paper/Accelerating%20Dynamic%20Graph%20Analytics%20on%20GPUs) |
| 2018 | **PCSR** (Wheatman, Xu) | CSR whose edge array is a PMA, with a per-vertex sentinel; inserts orders of magnitude faster than CSR, traversals within about 2× (BFS and PageRank within 25% for most sizes) | [paper](https://people.csail.mit.edu/hjxu/papers/pcsr.pdf) |
| 2019 | Rewired PMA (De Leo, Boncz) | Serial batch updates on a PMA | cited in [CPMA](https://arxiv.org/pdf/2305.05055) |
| 2021 | **PPCSR** (Wheatman, Xu), SIAM | Parallel PMA with one reader-writer lock per leaf; up to about 80M updates/s; 2–5× faster than Aspen on batches up to about $10^5$ | [paper](https://people.csail.mit.edu/hjxu/papers/ppcsr-alenex.pdf) |
| 2022 | **VCSR** (Islam, Dai), CCGrid | Vertex-centric PMA for a mutable CSR; later the base of DGAP on persistent memory | [paper](https://webpages.uncc.edu/ddai/data/ccgrid22_vcsr_raqib.pdf), [DGAP](https://arxiv.org/pdf/2403.02665) |
| 2023 | **LPMA** (Zou, Zhang, Lin, Yu), TKDE | Levels stored separately; growth by adding a level; top-down and hybrid rebalancing; mixed update-query batches | [paper](https://mod.wict.pku.edu.cn/docs/20230529103145853707.pdf), [code](https://github.com/pkumod/LPMA) |
| 2024 | **CPMA / F-Graph** (Wheatman, Buluç, Burns, Xu), PPoPP | Delta-compressed leaves; batch-parallel merge, count, redistribute; about 3× faster batch inserts and 4× faster range queries than compressed PaC-trees on 64 cores | [paper](https://arxiv.org/pdf/2305.05055), [PPoPP page](https://ppopp24.sigplan.org/details/PPoPP-2024-papers/19/CPMA-An-Efficient-Batch-Parallel-Compressed-Set-Without-Pointers) |
| 2024 | Batch-dynamic subgraph matching (Qiu et al., arXiv) | GPU continuous subgraph matching that adopts GPMA "for its simplicity and efficiency", caching the top tree levels in shared memory | [paper](https://arxiv.org/pdf/2401.17018) |
| 2025 | Lin, Zou, Su, PVLDB 18(3) | Survey and A100 benchmark: PMA structures best for analytics, hashing best for updates | [paper](https://vldb.org/pvldb/vol18/p599-lin.pdf) |

## ***How It Works***

---

*A GPU PMA update is a pipeline of sort, locate, group and rebalance, repeated per tree level; the main design choices are whether threads lock segments or own them, how big a segment a warp or block can handle, and how the array grows.*

### The Sequential Insert

1. **Find the leaf.** Binary search over the leaves' first keys (or the whole array, skipping gaps).
2. **Check the leaf.** If adding the key keeps the leaf within $\tau_0$, shift the leaf's elements to make room and insert.
3. **Climb.** Otherwise move to the parent window and check its density against $\tau_1$, then $\tau_2$, and so on.
4. **Rebalance.** At the first window that can absorb the insert, gather all its elements plus the new one and write them back spread evenly across the window's slots.
5. **Grow.** If even the root is too full, allocate a larger array (classically double) and spread everything over it.

Deletes are the mirror image with the lower bounds $\rho_\ell$ and, at the root, shrinking.

### GPMA - One Thread per Update, Locks on the Way Up

GPMA maps the sequential algorithm directly onto threads ([Sha et al.](https://arxiv.org/pdf/1709.05061)):

- Each insertion gets a thread, which binary-searches its leaf.
- The thread walks up from the leaf, taking a mutex on each window it examines ([[CUDA Memory Model and Atomics|atomics]] on a lock word). If a lock is held by another thread, it **aborts** and retries in the next iteration.
- If the window's density allows, it merges its key and redistributes the window; otherwise it moves to the parent.
- All threads synchronize after each tree level, then release their locks.

In the paper's example, inserting $\{1, 4, 9, 35, 48\}$, the inserts of 4 and 35 collide with neighbors and are retried in a later round. The authors list the bottlenecks: uncoalesced memory access, atomic locks, conflicts between nearby inserts, and uneven work across threads. GPMA was faster than GPMA+ only for very small batches with few conflicts.

### GPMA+ - Sort, Group, Rebalance Level by Level

GPMA+ turns per-update work into per-segment work, so no two threads ever touch the same window and no locks are needed ([Sha et al.](https://arxiv.org/pdf/1709.05061)):

```mermaid
flowchart TD
    A[Batch of updates] --> B[Sort by key<br/>radix sort]
    B --> C[Binary-search each key's leaf]
    C --> D[Run-length encode leaf ids<br/>+ exclusive scan = per-leaf update ranges]
    D --> E{For each segment at this level<br/>in parallel: TryInsert+}
    E -->|fits under tau| F[Merge updates, redistribute evenly]
    E -->|too dense| G[Hand the updates to the parent segment]
    G --> H{Any updates left?}
    F --> H
    H -->|yes, go up one level| E
    H -->|root overflowed| I[Double the root's space,<br/>TryInsert+ on the new root]
    H -->|no| J[Done]
```

- **Sort and locate.** The batch is sorted by key ([[Sorting and Hashing on GPUs|radix sort]]), and each key's leaf is found by binary search. Because the batch is sorted, keys for the same leaf are adjacent.
- **Group.** CUB's run-length encode over the leaf ids gives the distinct leaves and how many updates each received; an exclusive [[Parallel Reduction and Scan|scan]] over those counts gives each leaf's slice of the batch.
- **TryInsert+.** For segment $s$ with $n_s$ elements and $|U_s|$ pending updates, the merge happens if $(n_s + |U_s|) / \text{capacity}(s) < \tau$; then the segment's elements are redistributed evenly. Segments that fail pass their updates to their parent.
- **Level by level.** Kernels run bottom-up, one level per round, until no updates remain. Siblings that both fail merge their update lists at the parent, so each window is handled by exactly one worker.

### Warp, Block and Device Segment Kernels

Window sizes double at each level, so one kernel shape cannot fit all of them. GPMA+ picks the worker by window size (Appendix A of [Sha et al.](https://arxiv.org/pdf/1709.05061)):

| Window size | Worker | Where the data lives | Synchronization |
|---|---|---|---|
| At most 32 entries | One warp | Registers | None beyond the warp ([[Warp Divergence and Warp-Level Primitives|warp primitives]]) |
| Fits in shared memory | One thread block | [[Shared Memory and Bank Conflicts|Shared memory]] | `__syncthreads()` |
| Larger than shared memory | The whole device | Global memory | Kernel boundaries; used rarely |

The paper notes a sharp throughput change at batch size 512 on its TITAN X, because shared memory could not hold larger windows for the block path. The device path is rare because high-level rebalances are rare: that is the point of the density bounds. Qiu et al.'s batch-dynamic subgraph matcher later added [[Cooperative Groups]] to handle small segments and kept the top tree levels in shared memory to speed up the leaf search ([Qiu et al.](https://arxiv.org/pdf/2401.17018)).

### A Warp-Level TryInsert, Line by Line

*A sketch in the style of GPMA+'s warp path, written for this note (not the paper's code): one warp merges a sorted run of updates into a 32-slot leaf and spreads the result evenly, or reports that the leaf is too full.*

```cuda
constexpr unsigned long long EMPTY = ~0ull;

__device__ int lower_bound(const unsigned long long* a, int n, unsigned long long x) {
  int lo = 0, hi = n;
  while (lo < hi) { int mid = (lo + hi) / 2; if (a[mid] < x) lo = mid + 1; else hi = mid; }
  return lo;
}

// One warp per 32-slot leaf. Keys are unique; upd[0..n_upd) is sorted.
__device__ bool warp_try_insert(unsigned long long* seg,         // the leaf, in global memory
                                const unsigned long long* upd, int n_upd,
                                unsigned long long* buf,         // 32 slots of shared memory
                                int cap_max) {                   // floor(tau_0 * 32)
  int lane = threadIdx.x & 31;
  unsigned long long k = seg[lane];                              // (1)
  unsigned live = __ballot_sync(0xffffffffu, k != EMPTY);        // (2)
  int n_old = __popc(live);
  if (n_old + n_upd > cap_max) return false;                     // (3)
  int r = __popc(live & ((1u << lane) - 1));                     // (4)
  if (k != EMPTY) buf[r] = k;
  __syncwarp();
  int m = n_old + n_upd;
  int pos_old = (k != EMPTY) ? r + lower_bound(upd, n_upd, k) : -1;        // (5)
  unsigned long long u = (lane < n_upd) ? upd[lane] : EMPTY;
  int pos_new = (lane < n_upd) ? lane + lower_bound(buf, n_old, u) : -1;   // (6)
  seg[lane] = EMPTY;                                             // (7)
  __syncwarp();
  if (pos_old >= 0) seg[(pos_old * 32) / m] = k;                 // (8)
  if (pos_new >= 0) seg[(pos_new * 32) / m] = u;
  return true;
}
```

1. Each lane loads one slot. 32 lanes × 8 bytes is one 256-byte, fully [[Memory Coalescing|coalesced]] read.
2. `__ballot_sync` builds a 32-bit mask of which slots hold a key; `__popc` counts them. Every lane gets the same count, so the next branch is uniform.
3. The density check: if the leaf would exceed its upper bound, the whole warp returns `false` and the updates roll up to the parent window.
4. Each live key's rank among live keys is the number of live lanes below it. Writing keys to `buf[rank]` packs them to the left, in order, in shared memory.
5. An old key's position in the merged sequence is its own rank plus the number of updates smaller than it.
6. Update number `lane`'s position is its index in the batch plus the number of old keys smaller than it. Steps 5 and 6 are a merge done by ranking, with no sequential merge loop.
7. Clear the leaf. All reads of `seg` happened in step 1, so overwriting is safe.
8. Spread evenly: merged item $i$ of $m$ goes to slot $\lfloor 32i/m \rfloor$. Since $m \le 32$, distinct $i$ map to distinct slots, and gaps end up evenly spaced between keys, ready for the next batch.

The block-level version is the same idea with the window staged in shared memory and a block-wide [[Parallel Reduction and Scan|scan]] replacing the ballot-and-popcount ranking.

### Deletes and Growth

- **Lazy deletion (GPMA, GPMA+).** Deleted entries are only marked; no density check or space recycling happens on delete ([Sha et al.](https://arxiv.org/pdf/1709.05061)). That keeps deletes cheap but lets dead entries take up space and scan bandwidth until a later rebalance squeezes them out.
- **Deletes as negative weights (LPMA).** LPMA treats a delete as the dual of an insert: weights for the same edge accumulate in a batch, and a negative total marks a deletion ([Zou et al.](https://mod.wict.pku.edu.cn/docs/20230529103145853707.pdf)).
- **Root doubling (GPMA+).** When the root overflows, its space is doubled and TryInsert+ runs on the new root ([Sha et al.](https://arxiv.org/pdf/1709.05061)). That means allocating a new array twice the size, rebalancing every segment into it (even those that received no update) and freeing the old one: a latency spike and a source of memory fragmentation ([Zou et al.](https://mod.wict.pku.edu.cn/docs/20230529103145853707.pdf)).

### LPMA - Levels Instead of Doubling

LPMA ("leveled PMA") keeps the same logical tree but stores it differently ([Zou et al.](https://mod.wict.pku.edu.cn/docs/20230529103145853707.pdf)):

- **Layout.** Level 0 is one head segment; level $x \ge 1$ holds $2^{x-1}$ segments. Segments within a level are contiguous, but levels are separate allocations. The levels together form a perfect binary tree whose in-order traversal is the sorted array GPMA+ would store in one piece.
- **Growth.** Instead of doubling, LPMA appends one new level. In in-order terms, every existing segment gains an empty successor, so a later rebalance usually only needs a segment and its new neighbor. The paper estimates over 90% less rebalancing work at $10^6$ segments and $10^5$ inserts, and reports that roll-ups beyond two segments are rare.
- **Three rebalancing modes.** LPMA-B rolls failed inserts up bottom-up, like GPMA+. LPMA-T starts at the top and splits the batch between left and right halves, drilling down only where there is room, which avoids repeating work at lower levels. LPMA-H switches between them on a density threshold $\pi$ (initially 0.6, adjusted adaptively).
- **Mixed batches (Opera).** A batch is split into updates and queries; updates run first, and updates time-stamped after the earliest query are appended and merged later by a compaction step, with query results filtered by timestamp.

| LPMA result (P100, CUDA 7.5) | Number |
|---|---|
| Expansion batches, LPMA-B vs GPMA+ | 61–69× ($10^4$ batches, four largest graphs); 38–46× ($10^5$) |
| All update batches, LPMA-H vs GPMA+ | 6–9× ($10^4$); 10–20× ($10^5$) |
| LPMA-H vs faimGraph on updates | 1.4–1.7× faster on four graphs at $10^4$; faimGraph 1.1–1.6× faster on the road network |
| Updates vs hash-based adjacency | Hash-based "significantly" faster (no number given) |
| Edge-existence query vs faimGraph / Hornet | 12× ($10^4$ batch) / 5× faster |
| Triangle counting vs Hornet | 2.4–5× faster |
| PageRank, BFS | Roughly on par (0.88–1.3×) with faimGraph, Hornet and hash-based |
| Mixed batches, with vs without Opera | 2–6× ($10^4$); 4–11× ($10^5$) |

All numbers from [Zou et al.](https://mod.wict.pku.edu.cn/docs/20230529103145853707.pdf).

### A Graph on a PMA - CSR with Gaps

- **Key = (source, destination).** Sorting edges by source and then destination gives exactly CSR order, so a PMA of edge keys is a CSR edge array with gaps. GPMA stores edges this way and runs BFS, connected components and PageRank directly on it ([Sha et al.](https://arxiv.org/pdf/1709.05061)).
- **Finding a vertex's range.** PCSR adds a vertex array with start and end pointers into the edge PMA, plus a **sentinel** entry at the start of each vertex's range that points back to the vertex, so pointers can be fixed when a rebalance moves elements ([Wheatman and Xu](https://people.csail.mit.edu/hjxu/papers/pcsr.pdf)).
- **Traversal.** A frontier kernel from [[Graph Analytics on GPUs]] reads a vertex's range and skips empty slots. Gaps cost bandwidth (the $1/\text{density}$ factor) and a little divergence, but neighbors stay sorted and contiguous, so load balancing from [[Work Stealing and Dynamic Load Balancing]] works as on CSR.
- **Converting to plain CSR.** When an algorithm needs dense CSR, a stream compaction ([[Parallel Reduction and Scan|scan]]) squeezes out the gaps. LPMA and GPMA+ convert at the same speed, which LPMA reports as about 1.5× faster than faimGraph on most graphs ([Zou et al.](https://mod.wict.pku.edu.cn/docs/20230529103145853707.pdf)).
- **Moving data in and out.** GPMA overlaps PCIe transfers of new batches with computation using asynchronous [[Streams, Events and Async Execution|streams]] ([Sha et al.](https://arxiv.org/pdf/1709.05061)).

### What the CPU Line Adds - Locks per Leaf and Compression

These are CPU designs, but they show what a GPU PMA has not yet adopted:

- **Locks per leaf (PPCSR).** One reader-writer lock per leaf; leaves are never allowed to fill completely (upper bound $\min(d_{leaf}, (\log N - 1)/\log N)$), so an insert can always land immediately and only waits during a redistribute. Elements are **packed left** in each leaf, so an insert never spills into a region another thread holds. A redistribute takes every lock in its subtree in a fixed order, which the authors prove deadlock-free ([Wheatman and Xu](https://people.csail.mit.edu/hjxu/papers/ppcsr-alenex.pdf)).
- **Compression (CPMA).** Leaves are delta-encoded with byte codes, each leaf keeping its first key uncompressed, and density counts bytes rather than elements. The batch insert runs in three phases: merge the batch into target leaves (overflow held out of place), count which windows need rebalancing level by level, then redistribute. The result was more than 2× smaller than an uncompressed PMA, and F-Graph (a whole graph in one CPMA, source and destination packed into 64-bit keys) beat Aspen by 1.3× on algorithms and 2× on batch updates with about 0.6× the space ([Wheatman et al.](https://arxiv.org/pdf/2305.05055)).
- **Growth factor.** CPMA grows by 1.2× in its microbenchmarks; its sensitivity study found smaller factors give smaller space and faster scans, while 1.5× gave the best insert throughput ([Wheatman et al.](https://arxiv.org/pdf/2305.05055)). GPMA+'s doubling sits at the far, space-hungry end of that range.

## ***Where It Is Now***

---

*As of December 2026, GPU PMAs are a settled research design without a product: GPMA+ (2017) and LPMA (2023) remain the reference implementations, independent benchmarks place them as the best dynamic layouts for analytics, and the newer ideas (compression, fine-grained locking) are on CPUs.*

| Item | Status (Dec 2026) | Source |
|---|---|---|
| Reference GPU implementations | GPMA+ (PVLDB 2017) and LPMA (TKDE 2023, public code with GPMA and RPMA variants in the repository) | [Sha et al.](https://arxiv.org/pdf/1709.05061), [LPMA code](https://github.com/pkumod/LPMA) |
| Independent benchmark | PVLDB 18(3), 2025, on A100-40GB: GPMA, LPMA and cuSTINGER the best three for BFS and PageRank, credited to neighbor lists kept in vertex-ID order; GPMA "has trouble with large graphs"; LPMA shows the smallest latency growth when batch size grows 10× and is "the champion" on mixed workloads; both show latency crests at expansions, with LPMA recovering faster; skewed graphs trigger costly local reorganization; adding a coarse lock to LPMA for concurrency raised its runtime "significantly" | [Lin, Zou, Su](https://vldb.org/pvldb/vol18/p599-lin.pdf) |
| Use as a building block | Qiu et al. (2024) build GPU continuous subgraph matching on GPMA, keeping top levels in shared memory and choosing warp, block or device insert paths by segment size | [Qiu et al.](https://arxiv.org/pdf/2401.17018) |
| Vendor libraries | No GPU PMA in cuGraph; its documented graph functions build graphs from edge lists rather than edit them in place (inferred from the API reference, see [[Dynamic and Streaming Graphs on GPUs]]) | [cuGraph 26.10 graph functions](https://docs.nvidia.com/cugraph/26.10/api_docs/cugraph_cpp/graph_functions_cpp/) |
| CPU state of the art | CPMA and F-Graph (PPoPP 2024) for compressed batch-parallel PMAs; DGAP puts a VCSR-style PMA on persistent memory with per-section edge logs (up to 3.2× better updates than XPGraph, LLAMA and GraphOne) | [CPMA](https://arxiv.org/pdf/2305.05055), [DGAP](https://arxiv.org/pdf/2403.02665) |
| CPU storage survey (Feb 2025) | Teseo, the PMA-based store, was the best segmented design for inserts and scanned up to 10× faster than other segmented designs, yet plain CSR still ran analytics 1.2–53.7× faster than the best segmented method | [Su et al.](https://arxiv.org/pdf/2502.10959) |
| Newest gapped-array designs | LHGstore (DAC 2026, CPU) uses gapped arrays inside a learned per-vertex index and reports 5.5–11.7× faster BFS, WCC and SSSP than Teseo | [Qiao et al.](https://arxiv.org/html/2603.11596) |
| New GPU PMA papers | Web searches in December 2026 found no new GPU PMA design after LPMA; recent GPU subgraph-matching work (e.g. gMatch, PVLDB 19(8), 2026) treats the graph as static | [gMatch](https://www.vldb.org/pvldb/vol19/p1740-sun.pdf) |

## ***Trade-offs & Open Problems***

---

*The PMA buys CSR-speed reads with uneven update cost and extra memory; the open problems are concurrency with readers, compression on the GPU, growth spikes and skew.*

| Structure | Reads (BFS, PageRank) | Updates | Memory | Notes |
|---|---|---|---|---|
| Plain CSR, rebuilt per batch | Best | Rewrites everything | Smallest | Best when batches are rare or huge |
| **PMA (GPMA+, LPMA)** | Near CSR; sorted neighbors help edge lookups and triangle counting | Good, but rebalance cascades and expansions make latency uneven | About $1/\text{density}$ over CSR | Best when analytics dominate and updates come in batches |
| Per-vertex hash slabs | Slower scans; neighbors unsorted | Fastest (3.55–122.6× in the 2025 benchmark) | Slab overhead | Best for update-heavy streams ([Lin, Zou, Su](https://vldb.org/pvldb/vol18/p599-lin.pdf)) |
| Growable per-vertex arrays (Hornet, cuSTINGER) | Good | Fast until a vertex's block overflows | Over-allocation per vertex | Allocation management is the hard part |
| Out-of-place sorted runs ([[LSM Trees]]) | Must merge runs on read | Cheap appends | Duplicates until compaction | The storage-engine answer to the same problem; not used for GPU graphs in the papers above |

Open problems:

- **Readers during updates.** GPMA+ and LPMA apply a batch between queries. The 2025 benchmark found concurrency control and mixed workloads still open, and a coarse lock made LPMA much slower ([Lin, Zou, Su](https://vldb.org/pvldb/vol18/p599-lin.pdf)). PPCSR's leaf locks with packed-left leaves are a CPU design that has not been tried on a GPU in the papers found here.
- **Growth spikes.** Doubling rebalances everything at once; LPMA's level appends shrink the spike but the benchmark still sees crests at expansion time. CPMA's smaller growth factors trade space against insert speed on CPUs.
- **Compression.** CPMA halves space on CPUs with delta-encoded leaves. On a GPU, variable-length leaves complicate the warp-per-leaf ranking trick above; [[GPU-Native Columnar Encodings]] and [[GPU Data Compression]] cover the decoding side.
- **Skew.** High-degree vertices concentrate a batch's inserts in a few windows, forcing high-level rebalances and the rare device-wide path. The adaptive PMA's uneven rebalancing targets exactly this pattern but has no GPU version in the literature found here.
- **Deletes.** Lazy deletion leaves dead entries that cost scan bandwidth; recycling them means more rebalancing.
- **Multi-GPU.** GPMA+ ran on three GPUs with up to 1.8B edges, with BFS and connected components limited by communication ([Sha et al.](https://arxiv.org/pdf/1709.05061)); partitioning a PMA across GPUs is otherwise unexplored in these sources ([[Multi-GPU Communication - NVLink and NCCL]]).

## ***Resources***

---

*Start with Bender and Hu for the density bounds, then the GPMA technical report for the GPU design and the LPMA paper for growth; the 2025 PVLDB benchmark says how they compare.*

**Foundations**
- [An Adaptive Packed-Memory Array](https://ics.uci.edu/~goodrich/teach/cs263/notes/2006-BenderHu-pods-apma.pdf), Bender and Hu, PODS 2006: PMA bounds, threshold interpolation, adaptive rebalancing.
- [CPMA: An Efficient Batch-Parallel Compressed Set Without Pointers](https://arxiv.org/pdf/2305.05055), Wheatman, Buluç, Burns, Xu, PPoPP 2024 ([program page](https://ppopp24.sigplan.org/details/PPoPP-2024-papers/19/CPMA-An-Efficient-Batch-Parallel-Compressed-Set-Without-Pointers)): batch-parallel PMA algorithm and the history of the structure.

**GPU PMAs**
- [Technical Report: Accelerating Dynamic Graph Analytics on GPUs](https://arxiv.org/pdf/1709.05061), Sha, Li, He, Tan (GPMA and GPMA+; PVLDB 11(1) [paper page](https://www.vldb.org/pvldb/volumes/11/paper/Accelerating%20Dynamic%20Graph%20Analytics%20on%20GPUs), [slides](https://desert0616.github.io/publications/vldb_gpma_slides.pdf)).
- [An Efficient Data Structure for Dynamic Graph on GPUs](https://mod.wict.pku.edu.cn/docs/20230529103145853707.pdf), Zou, Zhang, Lin, Yu, TKDE 2023 (LPMA; [IEEE page](https://ieeexplore.ieee.org/abstract/document/10058017), [code](https://github.com/pkumod/LPMA)).
- [GPU-Accelerated Batch-Dynamic Subgraph Matching](https://arxiv.org/pdf/2401.17018), Qiu et al., 2024: GPMA as a building block.

**Graphs on PMAs (CPU)**
- [Packed Compressed Sparse Row](https://people.csail.mit.edu/hjxu/papers/pcsr.pdf), Wheatman and Xu, 2018.
- [A Parallel Packed Memory Array to Store Dynamic Graphs](https://people.csail.mit.edu/hjxu/papers/ppcsr-alenex.pdf), Wheatman and Xu, SIAM 2021.
- [VCSR](https://webpages.uncc.edu/ddai/data/ccgrid22_vcsr_raqib.pdf), Islam and Dai, CCGrid 2022; [DGAP](https://arxiv.org/pdf/2403.02665), Islam and Dai, 2024.

**Benchmarks and surveys**
- [Towards Sufficient GPU-accelerated Dynamic Graph Management: Survey and Experiment](https://vldb.org/pvldb/vol18/p599-lin.pdf), Lin, Zou, Su, PVLDB 18(3), 2025.
- [Revisiting the Design of In-Memory Dynamic Graph Storage](https://arxiv.org/pdf/2502.10959), Su et al., 2025 (CPU).
- [LHGstore](https://arxiv.org/html/2603.11596), Qiao et al., DAC 2026 (CPU, gapped arrays in a learned index).

## ***Related Notes***

---

*Where the PMA's users, building blocks and alternatives live.*

- [[Dynamic and Streaming Graphs on GPUs]] — The four families of dynamic adjacency; PMAs are one of them.
- [[Graph Analytics on GPUs]] — The frontier kernels that run on a PMA as on CSR.
- [[Sparse Linear Algebra on GPUs]] — CSR itself, and why it cannot take an insert.
- [[Sorting and Hashing on GPUs]] — Radix sort for the batch; hash slabs as the update-heavy alternative.
- [[Parallel Reduction and Scan]] — Run-length encoding, exclusive scan and gap compaction.
- [[Warp Divergence and Warp-Level Primitives]] — Ballot, popcount and the warp-per-segment path.
- [[Shared Memory and Bank Conflicts]] — The block-per-segment path and cached top levels.
- [[Cooperative Groups]] — Sub-warp groups for small segments in Qiu et al.'s GPMA variant.
- [[CUDA Memory Model and Atomics]] — The segment locks in lock-based GPMA.
- [[Memory Coalescing]] — Why a sorted, contiguous layout reads fast, and what gaps cost.
- [[Work Stealing and Dynamic Load Balancing]] — Balancing skewed neighbor ranges during traversal.
- [[Streams, Events and Async Execution]] — Overlapping batch transfers with updates.
- [[GPU Databases and Dataframes]] — Where the PMA idea came from: sorted files and indexes.
- [[GPU Data Compression]] — What a GPU version of CPMA's compressed leaves would build on.
- [[LSM Trees]] — The out-of-place answer to keeping data sorted under inserts.
- [[Multi-GPU Communication - NVLink and NCCL]] — Communication limits in multi-GPU GPMA+.
- [[Contact Matrix Assembly on GPUs]] — A sparse matrix that changes every step, rebuilt from last step's columns instead of updated in place.
- [[Incremental Sorting of Slowly Changing Keys on GPUs]] — Gapped bins for particles, next to split-and-merge and one-pass alternatives.
