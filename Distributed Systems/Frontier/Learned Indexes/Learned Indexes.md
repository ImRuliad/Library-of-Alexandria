---
tags:
  - distributed-systems
  - frontier
  - learned-index
  - indexing
  - storage-engines
  - machine-learning-for-systems
status: complete
sources:
  - https://arxiv.org/abs/1712.01208
  - https://arxiv.org/pdf/1910.06169
  - https://pgm.di.unipi.it/
  - http://proceedings.mlr.press/v119/ferragina20a/ferragina20a.pdf
  - https://arxiv.org/pdf/1905.08898
  - https://arxiv.org/pdf/1911.13014
  - https://arxiv.org/pdf/2410.00846
  - https://www.vldb.org/pvldb/vol15/p3004-wongkham.pdf
  - https://arxiv.org/pdf/2305.01237
  - https://minhui-xie.github.io/papers/sigmod26-robust_learned_index.pdf
  - https://arxiv.org/pdf/2610.33770
  - https://arxiv.org/abs/2008.00297
  - https://arxiv.org/pdf/2604.24975
  - https://arxiv.org/abs/2005.14213
  - https://ar5iv.labs.arxiv.org/html/2005.14213
  - https://arxiv.org/pdf/2012.12501
  - https://arxiv.org/pdf/2605.23815
  - https://cheops-workshop.github.io/talks2026/cheops26-fuad.pdf
  - https://www.usenix.org/conference/osdi20/presentation/wei
  - https://usenix.org/conference/fast23/presentation/li-pengfei
  - https://arxiv.org/html/2508.14239v1
created: 2026-12-10
updated: 2026-12-18
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#An Index Is a CDF|An Index Is a CDF]]
    - [[#Error Bounds and the Last Mile|Error Bounds and the Last Mile]]
    - [[#Why Real Data Is Learnable|Why Real Data Is Learnable]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#RMI, the Recursive Model Index|RMI, the Recursive Model Index]]
    - [[#PGM-index, Bounded Error by Construction|PGM-index, Bounded Error by Construction]]
    - [[#ALEX, Updates with Gapped Arrays|ALEX, Updates with Gapped Arrays]]
    - [[#Learned Hashing and Learned Filters|Learned Hashing and Learned Filters]]
    - [[#Inside LSM Trees|Inside LSM Trees]]
    - [[#Across the Network|Across the Network]]
    - [[#Comparing the Families|Comparing the Families]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A sorted index is a function from a key to a position, and that function is the data's cumulative distribution scaled by its size. Learn that function with a few small models, bound the error, and finish with a short local search: the result can be orders of magnitude smaller than a B-tree and often faster. Eight years on, the read-only case is well understood; updates, concurrency, skew and adversaries are where it still breaks.*

- **The idea.** Kraska, Beutel, Chi, Dean and Polyzotis (Google, SIGMOD 2018) reframed B-trees, hash maps and Bloom filters as models: a range index predicts a key's position as $F(k) \cdot N$, where $F$ is the key CDF. Their Recursive Model Index (RMI) was up to 70% faster than a cache-optimized B-tree "while saving an order-of-magnitude in memory" on real datasets ([Kraska et al.](https://arxiv.org/abs/1712.01208)).
- **RMI** stacks models in stages and stores each leaf model's min and max error, so a lookup is model, model, then a short search. Its worst-case error isn't known until it's trained.
- **PGM-index** (VLDB 2020) builds the optimal set of line segments that each predict within $\pm\varepsilon$ of the true position, recursively, in one pass. It has the same worst-case I/O bound as a B-tree and, with $\varepsilon = \Theta(B)$, uses $O(n/B^2)$ space with high probability against a B-tree's $\Theta(n/B)$ ([Ferragina and Vinciguerra](https://arxiv.org/pdf/1910.06169); [ICML 2020](http://proceedings.mlr.press/v119/ferragina20a/ferragina20a.pdf)).
- **ALEX** (SIGMOD 2020) makes learned indexes updatable: keys go where the model predicts, in arrays with deliberate gaps, and nodes expand or split by a cost model. It reported up to 4.1 times the throughput of a B+-tree with an index up to 800 times smaller ([Ding et al.](https://arxiv.org/pdf/1905.08898)).
- **In distributed systems** the ideas show up as per-file models in [[LSM Trees]] (Bourbon, Bigtable, a 2026 RocksDB study), client-side models that let a client compute where a key lives in a remote server's memory over [[RDMA and Datacenter Transports|RDMA]] (XStore, ROLEX), and learned, order-preserving hashing for a [[Peer Discovery and Kademlia DHTs|DHT]] (LEAD). Learned Bloom and range filters are covered in [[Bloom and Range Filters]].
- **Where it is now (Dec 2026).** Robustness studies dominate: a September 2025 analysis (PACMMOD, presented at SIGMOD 2026) found "none of the SOTA updatable learned indexes can robustly outperform traditional indexes" ([Luo et al.](https://minhui-xie.github.io/papers/sigmod26-robust_learned_index.pdf)); a 2026 paper traced concurrent insert stalls to every node rebuilding at once; a 2026 workshop paper put ALEX+ inside PostgreSQL and saw a 2.8x lookup win shrink to 1.46x, and to 3–10% end to end.

## ***The Problem***
---
*Indexes are the biggest metadata most databases keep in memory, and the classic ones are general-purpose by design: they cost the same whatever the keys look like. Real keys (timestamps, IDs, coordinates) have structure, and a structure-blind index pays for space and cache misses it doesn't need.*

A B+-tree answers "where is key $k$, or the first key after it?" in $O(\log_B n)$ steps for any key set. It achieves that by storing separator keys: roughly one per leaf page, plus pointers. That generality has costs:

- **Space grows with $n$.** A B+-tree over $n$ keys with pages of $B$ keys keeps about $n/B$ separators. For a billion keys that's millions of entries, and in an LSM it's repeated per file as fence pointers (see [[LSM Trees]]).
- **Each level is a cache miss.** A lookup walks the tree's height, and each node is a dependent memory access.
- **It ignores structure.** If keys are the integers 1 to 1,000,000, the position of key $k$ is $k - 1$. A B-tree still builds a full tree; a one-line model needs two numbers.

Kraska et al. put it this way: indexes "are models" and can be replaced by learned models plus a small structure that keeps the same guarantees ([Kraska et al.](https://arxiv.org/abs/1712.01208)). The questions this raises, and that the field has spent eight years answering, are: how much error can you bound, what happens when keys are inserted or the distribution changes, and does the win survive a real system with concurrency, disks, string keys and adversaries?

## ***Foundations***
---
*Three ideas carry the whole topic: position is the CDF scaled by $N$; a model only needs to be close if a bounded local search finishes the job; and the reason this works on real data has a clean probabilistic answer.*

### An Index Is a CDF

*For a sorted array, the rank of a key is how many keys are smaller, which is exactly $N$ times the empirical CDF. Predicting rank is fitting a monotone curve.*

$$
\text{pos}(k) \approx F(k) \cdot N
$$

*In words:* $F(k)$ is the fraction of keys less than or equal to $k$; multiply by the number of keys and you have its position ([Kraska et al., §2](https://arxiv.org/abs/1712.01208)).

*Worked example.* Ten sorted keys at ranks 0 to 9:

| Rank | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| Key | 3 | 7 | 12 | 18 | 21 | 26 | 33 | 37 | 41 | 48 |
| $f(k) = (k-3)/5$ | 0 | 0.8 | 1.8 | 3 | 3.6 | 4.6 | 6 | 6.8 | 7.6 | 9 |
| Error | 0 | 0.2 | 0.2 | 0 | 0.4 | 0.4 | 0 | 0.2 | 0.4 | 0 |

One line (two numbers) predicts every rank within 0.4. To look up 26: $f(26) = 4.6$, round to 5, check positions 4 to 6, found at 5. To find the predecessor of 30 (absent): $f(30) = 5.4$, check 4 to 6, and 26 at position 5 is the answer. A B+-tree would have stored separator keys instead of a line.

### Error Bounds and the Last Mile

*A model is allowed to be wrong as long as you know by how much. The guarantee comes from the error bound and the local search, not from the model.*

$$
\left| f(k) - \text{rank}(k) \right| \le \varepsilon \quad \text{for every key } k
$$

*In words:* if every prediction is within $\varepsilon$ of the true rank, a binary search over the $2\varepsilon + 1$ positions around the prediction always finds the key or its predecessor ([PGM paper, Definition 1](https://arxiv.org/pdf/1910.06169)). With $\varepsilon = 64$ that window is 129 slots, about 7 comparisons, often within a couple of cache lines.

There are two ways to get that bound:

- **Measure it after training** (RMI): store the min and max error each leaf model made on its keys and search that interval. Correct, but the bound can be large and is only known once you've trained ([Kraska et al., §3](https://arxiv.org/abs/1712.01208)).
- **Build to it** (PGM-index, FITing-tree, RadixSpline): choose segments so the error never exceeds a $\varepsilon$ you picked in advance ([PGM paper](https://arxiv.org/pdf/1910.06169)).

The search inside the window matters more than it looks. A 2024 analysis of PGM found the internal error-bounded searches, not model evaluation, took 69–81% of lookup time, and that standard binary search mispredicts about half its branches ([Liu et al., arXiv 2024](https://arxiv.org/pdf/2410.00846)).

### Why Real Data Is Learnable

*If gaps between consecutive keys behave like a random walk with a steady average, a line with slope $1/\mu$ tracks the walk for about $\varepsilon^2$ keys before drifting out of the band. That turns "learnable" into a number.*

Ferragina, Lillo and Vinciguerra (ICML 2020) model the gaps between consecutive keys as i.i.d. with mean $\mu$ and variance $\sigma^2$. If $\varepsilon$ is "sufficiently larger than $\sigma/\mu$", a segment with slope $1/\mu$ covers on average

$$
\mathbb{E}[\text{keys per segment}] = \frac{\mu^2}{\sigma^2}\,\varepsilon^2,
\qquad
s \to \frac{\sigma^2}{\mu^2}\cdot\frac{n}{\varepsilon^2}\ \text{segments}
$$

and with $\varepsilon = \Theta(B)$ the PGM-index "uses $O(n/B^2)$ space with high probability" while answering in $O(\log_B n)$ I/Os, against $\Theta(n/B)$ space for a B+-tree ([Ferragina, Lillo and Vinciguerra, Theorems 1 and 4, Corollary 2](http://proceedings.mlr.press/v119/ferragina20a/ferragina20a.pdf)).

*In words:* the number of segments falls with the square of the error you allow, and grows with how irregular the gaps are ($\sigma/\mu$).

*Worked example (illustrative arithmetic).* One billion keys whose gaps are exponential, so $\sigma = \mu$, with $\varepsilon = 64$:

- Each segment covers about $64^2 = 4{,}096$ keys, so about $10^9 / 4{,}096 \approx 244{,}000$ segments.
- At three 8-byte numbers per segment (first key, slope, intercept), that's about 5.9 MB.
- A B+-tree whose leaves point at 128-key pages (the same last-mile window, $2\varepsilon$) needs about $10^9/128 \approx 7.8$ million separator entries; at 16 bytes each (key and pointer), about 125 MB.
- If the gaps were half as variable ($\sigma = \mu/2$), segments would cover four times as many keys.

The assumption is i.i.d. gaps; the authors say the results should extend to weakly dependent gaps but left that for later work ([ICML 2020](http://proceedings.mlr.press/v119/ferragina20a/ferragina20a.pdf)). Real data with bursts and holes (log timestamps, map coordinates) is exactly where the constant gets worse.

## ***How We Got Here***
---
*The idea arrived as a provocation from Google in late 2017, got its theory and its updatable designs in 2020, and since 2022 the literature has mostly been careful benchmarks asking whether the gains survive real conditions.*

```mermaid
timeline
    title Learned indexes, 2017 to 2026
    2017 : The Case for Learned Index Structures (arXiv, Dec)
    2018 : SIGMOD version, RMI, learned hash maps, learned Bloom filters
    2019 : FITing-tree, error-bounded segments
         : SOSD benchmark (extended abstract)
    2020 : PGM-index (VLDB), ALEX (SIGMOD)
         : Why are learned indexes so effective (ICML)
         : Bourbon and XStore (OSDI), Bigtable prototype
    2022 : Are updatable learned indexes ready (VLDB)
         : Poisoning attacks on RMI (SIGMOD)
         : SNARF learned range filter
    2023 : ROLEX on disaggregated memory (FAST)
         : Updatable learned indexes on disk lose to B+-trees in most mixed workloads
    2024 : PGM++, the search inside the window is the bottleneck
    2025 : Robustness study, crashes and 10x space (PACMMOD)
    2026 : ALEX poisoning, synchronized rebuilds
         : PostLearn in PostgreSQL, learned RocksDB
```

- **2017–2018, the case.** The paper (arXiv December 2017, SIGMOD 2018) proposed RMI, learned hash functions that cut conflicts "by up to 77%", and learned Bloom filters that were 36% smaller at a 1% false-positive rate on 1.7 million phishing URLs. It named inserts and updates an open challenge and suggested a delta index ([Kraska et al.](https://arxiv.org/abs/1712.01208)).
- **2019–2020, bounds and updates.** FITing-tree and then the PGM-index replaced "measure the error" with "build to the error". PGM's paper reported a B+-tree's 874 MiB matched in query speed by 87 KiB, and 3.9 times lower mean error than an RMI with 10 times faster construction ([PGM paper](https://arxiv.org/pdf/1910.06169)). ALEX made the structure updatable. The ICML paper explained why the space savings are real.
- **2019–2020, benchmarks.** SOSD (TUM and MIT) compared RMI, RadixSpline, ART, FAST, B-trees and interpolation search on eight 200-million-key datasets. RMI and RadixSpline took about 70 ns on normal data against 592 ns for a B-tree, with about 3% and under 1% space overhead against a B-tree's 16% ([Kipf et al.](https://arxiv.org/pdf/1911.13014)).
- **2020, into systems.** Bourbon learned per-file models in a WiscKey-based [[LSM Trees|LSM]]; a Google prototype replaced Bigtable's SSTable block index; XStore put a learned model on RDMA clients.
- **2022 onward, scrutiny.** Benchmarks of updatable indexes, disk-resident indexes, adversarial inputs and concurrency found real gains but fragile ones (see [[#Where It Is Now|Where It Is Now]]).

## ***How It Works***
---
*Three designs cover most of the space: RMI (a hierarchy of models with measured error), PGM (optimal segments with a fixed error) and ALEX (a tree of models over gapped arrays that absorbs inserts). The distributed-systems uses then reuse one of them in a new place.*

```mermaid
flowchart LR
    Q["lookup(k)"] --> M1["Root model picks a child"]
    M1 --> M2["Leaf model predicts position p"]
    M2 --> W["Window [p - err_lo, p + err_hi]"]
    W --> S["Local search: linear for small windows, branchless binary otherwise"]
    S --> R["Key or predecessor"]
```

### RMI, the Recursive Model Index

*A small tree of models, trained top-down. Each stage narrows which model to ask next; the last stage predicts a position and carries its own error interval.*

- **Shape.** Stage 1 is one model (often linear or a tiny neural net) that maps a key to one of $M$ stage-2 models; the last stage predicts the position. Stages are trained separately, each on the keys routed to it ([Kraska et al., §3.3](https://arxiv.org/abs/1712.01208)).
- **Error.** Each last-stage model stores the min and max error it made; lookups search that interval with a model-biased binary or quaternary search.
- **Hybrid fallback.** A leaf whose error exceeds a threshold can be replaced by a B-tree, which bounds the worst case near B-tree cost.
- *Example.* A two-stage RMI with 1,000 linear leaves over 200 million keys: the root sends key $k$ to leaf 417, which predicts position 83,402,115 and has stored error $[-12, +30]$; the lookup searches 43 slots.
- **The catch.** The bound is whatever training produced. Measured max errors on the datasets that study tested ranged from 63 to $3.1 \times 10^5$ positions, which is why a 2024 study advises caution with RMI for worst-case latency ([Liu et al.](https://arxiv.org/pdf/2410.00846)).

### PGM-index, Bounded Error by Construction

*Fix $\varepsilon$ first, then compute the fewest line segments that stay within it, in one streaming pass. Repeat on the segments' first keys until one segment is left.*

- **Optimal segments.** A streaming algorithm (after O'Rourke) grows the convex hull of the points $(k_i, \text{rank}(k_i))$ and closes a segment when the hull no longer fits in a band of height $2\varepsilon$. This finds the minimum number of segments in linear time, and each segment covers at least $2\varepsilon$ keys, so there are at most $n/(2\varepsilon)$ ([PGM paper, Lemmas 1–2](https://arxiv.org/pdf/1910.06169)).
- **Recursion.** The first key of each segment becomes the input to the next level, until a single root segment remains. A query visits one segment per level and finishes with a search over about $2\varepsilon$ positions. In RAM that's $O(\log m + \log \varepsilon)$; in external memory, $O(\log_c m)$ I/Os with $c \ge 2\varepsilon = \Omega(B)$, matching the predecessor-search lower bound.
- **Variants.** A compressed version stores intercepts succinctly and shares slopes, saving up to 52.2% space at $\varepsilon = 64$ for up to 24.5% slower queries; a distribution-aware version answers in time proportional to the query distribution's entropy ([PGM paper, §3–4](https://arxiv.org/pdf/1910.06169)). The library adds a dynamic version with $O(\log_B n)$ amortized inserts and deletes and $O(\log_B^2 n)$ dynamic predecessor queries ([pgm.di.unipi.it](https://pgm.di.unipi.it/)).

*Worked example ($\varepsilon = 1$).* Keys $1, 2, 3, 4, 5, 100, 101, 102, 103, 104$ at ranks 0 to 9. No single line fits within $\pm 1$: the jump from 5 to 100 bends the CDF. The optimal model is two segments:

| Segment | First key | Slope | Intercept | Covers |
|---|---|---|---|---|
| $s_1$ | 1 | 1 | 0 | keys 1–5, ranks 0–4 |
| $s_2$ | 100 | 1 | 5 | keys 100–104, ranks 5–9 |

Lookup 102: the root picks $s_2$ (since $100 \le 102$), predicts $(102 - 100) \cdot 1 + 5 = 7$, searches ranks 6 to 8 and finds 102 at 7. Each segment covers 5 keys, at least $2\varepsilon = 2$ as the lemma promises.

### ALEX, Updates with Gapped Arrays

*The original learned index assumed a static sorted array. ALEX leaves gaps where the model expects future keys, inserts at the predicted slot, and reshapes the tree only when measured cost drifts from predicted cost.*

- **Gapped arrays.** Each data node keeps keys in an array with empty slots, tracked by a bitmap. A key goes where the node's linear model predicts, so the model stays accurate and inserts rarely shift neighbors ([Ding et al.](https://arxiv.org/pdf/1905.08898)).
- **Exponential search.** Lookups start at the predicted slot and search outward. ALEX doesn't store error bounds; it relies on model-based placement keeping errors small.
- **Adaptive structure.** Inner nodes are linear models with power-of-two fanouts, so the tree can partition the key space unevenly and split without retraining. When a full node's measured cost is more than 50% above expected, a cost model picks among expanding, retraining, splitting sideways or splitting down.
- **Results.** Up to 4.1 times a B+-tree's throughput read-only and up to 4.0 times on read-write mixes, with indexes up to 800 and 2,000 times smaller; it also beat ART and the original learned index in the paper's single-threaded tests on 100 million keys.

*Worked example.* A data node with 8 slots and model $\text{slot}(k) = \lfloor (k - 10)/5 \rfloor$ holds 10, 20, 30, 40 in slots 0, 2, 4, 6. Inserting 25 maps to slot 3, which is empty: it goes in with no shifting. Inserting 27 also maps to slot 3, now taken, so ALEX shifts toward the nearest gap. As the node fills, the next prediction collision gets more expensive, which is what the expansion thresholds are for. In the ALEX code, bulk load fills nodes to density 0.7 and a node is rebuilt into a larger one at 0.8 ([Namuganga and Bindschaedler, 2026](https://arxiv.org/pdf/2610.33770)).

### Learned Hashing and Learned Filters

*The same model can replace a hash function or the first stage of a filter. Filters are covered fully in their own note; here is only the link.*

- **Learned hash maps.** Using the CDF scaled to table size as the hash function spreads keys by their real distribution; the original paper reported up to 77% fewer conflicts on map data ([Kraska et al., §4](https://arxiv.org/abs/1712.01208)). Because the CDF preserves order, a learned hash also keeps nearby keys nearby, which LEAD uses for range queries in a DHT (below).
- **Learned Bloom filters** put a classifier in front of a small backup Bloom filter that catches the classifier's false negatives; **learned range filters** (SNARF, Oasis) map keys in order into a compressed bit array. Their trade-offs (fewer false positives, slower queries, sensitivity to drift) and the 2026 comparison against adaptive filters are in [[Bloom and Range Filters]].

### Inside LSM Trees

*LSM files are immutable once written, which removes the hardest part of learned indexing (updates). The question becomes which files live long enough to be worth a model.*

- **Bourbon (OSDI 2020)** learns a greedy piecewise linear model per SSTable on top of WiscKey's key-value separation, so files hold fixed-size key-and-pointer records. Its guidelines come from measuring file lifetimes: favor lower levels (at 5% writes, L0 files lived about 2 minutes and L4 files about 150), wait before learning a new file because about 2% of even L4 files die within a second, and don't learn whole levels under heavy writes. A cost-benefit analyzer decides per file; lookups improved 1.23x to 1.78x ([Dai et al.](https://ar5iv.labs.arxiv.org/html/2005.14213)).
- **Bigtable prototype (2020).** Google replaced each SSTable's two-level block index with a linear-regression model trained at SSTable creation plus an array of block locations, converting string keys to integers with a per-character base. On a 256-million-row table across 5 tablet servers, p99 point-lookup latency fell 38% and throughput rose 54%; the paper calls these preliminary and doesn't claim production rollout ([Abu-Libdeh et al.](https://arxiv.org/pdf/2012.12501)).
- **Learned RocksDB (McGill, 2026).** A "pragmatic" study swapped the memtable skip list for ALEX+ (reusing the previous memtable's learned "skeleton" to avoid cold starts) and each SST's fence-pointer table for a block-aware PGM with $\varepsilon = 1$ trained on each block's first key, stored next to the Bloom filter. It reported up to 1.77x RocksDB on read-only and 1.3x on write-only workloads, with the PGM at 0.26% of a 64 MB SST against 0.45% for RocksDB's fence table, but tested only 8-byte numeric keys with compression off ([Vashisth et al.](https://arxiv.org/pdf/2605.23815)).

### Across the Network

*Over RDMA, a remote lookup that walks a tree costs a round trip per level. A model small enough to cache on the client can compute where the data is and go straight there.*

```mermaid
sequenceDiagram
    participant C as Client (cached model)
    participant S as Server memory
    C->>C: model(k) predicts a logical position range
    C->>C: indirection maps logical to actual positions
    C->>S: RDMA read of the predicted range
    S-->>C: records
    C->>C: validate: is k in what came back?
    alt found
        C->>C: return value
    else stale model or miss
        C->>S: fallback to the server's tree index
        S-->>C: value
    end
```

- **XStore (OSDI 2020)** keeps a tree index on the server for inserts and a "learned cache" on clients for gets and scans. An indirection layer from logical to actual positions lets a stale model still predict correctly, and a validation step with a fallback catches wrong predictions. One server handled over 80 million read-only requests per second, up to 5.9 times DrTM-Tree, Cell and eRPC+Masstree; the learned cache saved 99% of client memory for a 20% throughput cost ([Wei et al.](https://www.usenix.org/conference/osdi20/presentation/wei)).
- **ROLEX (FAST 2023)** targets disaggregated memory: a retraining-decoupled model (a bias term plus constraints on data movement) means writes don't force immediate retraining, compute nodes modify data with one-sided RDMA verbs, and retraining runs asynchronously on the memory nodes. Up to 2.2 times better than prior schemes on dynamic workloads ([Li et al.](https://usenix.org/conference/fast23/presentation/li-pengfei)). See [[Disaggregated Systems]].
- **LEAD (arXiv, Aug 2025)** replaces Chord's random hash with an RMI-learned, order-preserving hash so that nearby keys land on nearby peers, while peer IDs and finger tables stay Chord-style. Peers average leaf-model updates with neighbors once new keys reach about 40% of storage. On a 90-peer testbed a 500-key range query took about 145 ms against 259 ms for batched Chord lookups, and in simulation it used under 15 messages per range query against over 50 for the next best ([Wang et al.](https://arxiv.org/html/2508.14239v1)). Order-preserving placement brings back the hotspot risk that random hashing avoids (see [[Partitioning]]); LEAD runs about 10 virtual peers per node to spread load.

### Comparing the Families

*Pick by whether the data changes, whether you need a worst-case bound, and where the index lives.*

| Design | Updates | Error bound | Strength | Weakness |
|---|---|---|---|---|
| RMI | Static (rebuild) | Measured per leaf | Very fast on smooth data | Worst-case error unknown until trained |
| RadixSpline | Static, one pass | Fixed | Simple, under 1% space on SOSD | Slower build than RMI on SOSD |
| PGM-index | Dynamic version in library | Fixed $\varepsilon$, I/O-optimal | Provable space and time | Internal searches dominate lookups |
| ALEX | Inserts, deletes | None stored | Fast mixed workloads in memory | Fragile under sorted inserts and skew |
| LIPP | Inserts | Exact positions | Fast lookups | 4–5x ALEX's memory; scans suffer |
| Per-SST models (Bourbon, Bigtable) | Files immutable | Per model | Fits LSM immutability | Short-lived files waste training |
| Client-side models (XStore, ROLEX) | Indirection, fallback | Validated per read | Saves RDMA round trips | Staleness and retraining coordination |

Sources: [SOSD](https://arxiv.org/pdf/1911.13014), [PGM](https://arxiv.org/pdf/1910.06169), [ALEX](https://arxiv.org/pdf/1905.08898), [Wongkham et al.](https://www.vldb.org/pvldb/vol15/p3004-wongkham.pdf), [Liu et al.](https://arxiv.org/pdf/2410.00846).

## ***Where It Is Now***
---
*As of December 2026 the field's center of gravity has moved from new structures to making existing ones robust and putting them inside real engines. The read-only, in-memory, integer-key case is a solved win; everything outside it carries caveats.*

- **Updatable indexes: fast on average, fragile at the edges.** VLDB 2022 found updatable learned indexes beat traditional ones in over 80% of single-threaded data-workload combinations, with ALEX+ "almost ready" and LSM-style indexing recommended for write-heavy work; distribution shift cut ALEX's throughput by up to 52% ([Wongkham et al.](https://www.vldb.org/pvldb/vol15/p3004-wongkham.pdf)). A 2025 robustness study (PACMMOD, Sep 2025, SIGMOD 2026) went further: lookup throughput swung by 84% (ALEX) to 186% (DILI) across conditions against under 10% for ART and B+-trees; DILI failed 87 of 124 single-threaded cases; FINEdex crashed in 105 multi-threaded cases; ALEX and LIPP could reach about 10 times the size of the indexed data; and a single outlier key near the top of the 64-bit range dropped ALEX lookups by up to 80% ([Luo et al.](https://minhui-xie.github.io/papers/sigmod26-robust_learned_index.pdf)).
- **Concurrency: synchronized rebuilds (2026).** Because bulk load fills every ALEX node to the same density, nodes hit the rebuild threshold together and rebuild in bursts that block concurrent readers and writers. On 400 million SOSD keys, bursts in 21% of batches caused 89% of inserts slower than 100 µs, and three of five concurrent learned indexes tested lost keys or stalled. A short-lived side buffer plus background rebuilds cut slow inserts 231-fold single-threaded and about 17-fold at 16 threads, for 6–10% higher median lookup latency ([Namuganga and Bindschaedler, MPI-SWS](https://arxiv.org/pdf/2610.33770)).
- **On disk, B+-trees still win most mixed workloads.** Moving updatable learned indexes to disk, the B+-tree won 6 of 9 read-write cases, had much lower p99 and used less space than every learned index except PGM, which was best write-only ([Lan et al., SIGMOD 2023](https://arxiv.org/pdf/2305.01237)).
- **Adversaries.** (Across all structures: [[Adversarial Inputs to Data Structures]].) Poisoning the CDF that RMI trains on raised its error about 300-fold, and its second-stage error about 3,000-fold ([Kornaropoulos et al.](https://arxiv.org/abs/2008.00297)). An April 2026 study of ALEX found static poisoning within noise but insert-then-lookup algorithmic complexity attacks slowed it about 2 to 2.8 times; no defenses were evaluated ([Jue, arXiv 2026](https://arxiv.org/pdf/2604.24975)). Compare the HyperLogLog attacks in [[Probabilistic Sketches]] and adaptive filters in [[Bloom and Range Filters]].
- **Inside real engines (2026).** PostLearn (CHEOPS '26, McGill) added ALEX+ to PostgreSQL as an index access method: a 2.8x point-lookup win in isolation became 1.46x inside PostgreSQL (executor and MVCC visibility checks) and about 3–10% end to end with multiple clients; B+-trees won scans past about 1,000 tuples, and the index is read-only with no WAL or crash recovery yet ([Fuad et al.](https://cheops-workshop.github.io/talks2026/cheops26-fuad.pdf)). The learned RocksDB study above is the LSM counterpart. Both are research prototypes; the integrations found in this run were all prototypes or papers, not features shipped in an engine's release.
- **Tuning and search.** PGM++ (2024) made PGM up to 2.31 times faster by replacing its inner binary search with a hybrid linear and branchless search, skipping sparse upper levels, and tuning $\varepsilon$ from gap statistics in under a microsecond rather than the 10+ minutes CDFShop took ([Liu et al.](https://arxiv.org/pdf/2410.00846)).

## ***Trade-offs & Open Problems***
---
*Learned indexes trade generality for compactness. Every open problem is a place where the data, the workload or the attacker stops looking like the training set.*

| Trade-off | Learned index | Classic index |
|---|---|---|
| Space | Grows with how irregular the keys are; can be $O(n/B^2)$ | $\Theta(n/B)$ whatever the keys |
| Worst case | Bounded only by design (PGM) or by measurement (RMI) | Bounded by the structure |
| Distribution shift | Degrades until retrained | Unaffected |
| Inserts | Gaps, buffers or rebuilds; bursts under concurrency | Local splits |
| String keys | Need conversion to numbers; gains shrink | Native |
| Adversarial keys | Attacker can shape the CDF | Only via known worst cases |

- **Updates without cliffs.** Gapped arrays and buffers move cost around rather than removing it; the 2026 rebuild-burst work shows the cost can synchronize across nodes. The 2025 robustness study's authors call for redesigning updatable indexes with robustness as a first principle ([Luo et al.](https://minhui-xie.github.io/papers/sigmod26-robust_learned_index.pdf)).
- **Strings and composite keys.** SOSD covers only integers; the original paper's string speedups were small; Bigtable converted strings to integers per character position; the 2026 RocksDB and PostgreSQL studies tested numeric keys only.
- **Transactions and recovery.** A learned index in a real database must be versioned with MVCC, logged or rebuildable after a crash, and latched for concurrency. PostLearn has none of these yet. See [[Write-Ahead Logging]] and [[MVCC and Version Garbage Collection]].
- **Distributed retraining.** Client-side models (XStore, ROLEX) and peer-averaged models (LEAD) need a story for staleness, validation and who retrains; this is a small consensus-and-caching problem layered on the index (compare [[Caching and Invalidation]]).
- **Security.** Poisoning and complexity attacks are demonstrated; defenses (outlier detection, structural monitoring, randomization) are proposed but not evaluated.
- **When it's worth it.** The best fit is a large, mostly static, integer-keyed sorted dataset that must stay in memory: SSTable indexes, read-mostly caches, time-series blocks. For write-heavy, latency-critical or adversarial workloads, the 2023–2026 evidence favors B+-trees and ART.

## ***Resources***
---
*Start with the original paper and the PGM paper, then read the 2022 and 2025 benchmark studies before believing any speedup.*

- [The Case for Learned Index Structures](https://arxiv.org/abs/1712.01208): Kraska, Beutel, Chi, Dean and Polyzotis, SIGMOD 2018 (arXiv Dec 2017).
- [The PGM-index: a fully-dynamic compressed learned index with provable worst-case bounds](https://arxiv.org/pdf/1910.06169): Ferragina and Vinciguerra, PVLDB 13(8), 2020. Library and docs at [pgm.di.unipi.it](https://pgm.di.unipi.it/).
- [Why Are Learned Indexes So Effective?](http://proceedings.mlr.press/v119/ferragina20a/ferragina20a.pdf): Ferragina, Lillo and Vinciguerra, ICML 2020.
- [ALEX: An Updatable Adaptive Learned Index](https://arxiv.org/pdf/1905.08898): Ding et al., SIGMOD 2020.
- [SOSD: A Benchmark for Learned Indexes](https://arxiv.org/pdf/1911.13014): Kipf, Marcus et al., extended abstract, 2019.
- [Why Are Learned Indexes So Effective but Sometimes Ineffective?](https://arxiv.org/pdf/2410.00846): Liu et al., arXiv 2024 (PGM++).
- [Are Updatable Learned Indexes Ready?](https://www.vldb.org/pvldb/vol15/p3004-wongkham.pdf): Wongkham et al., PVLDB 15, 2022.
- [Updatable Learned Indexes Meet Disk-Resident DBMS](https://arxiv.org/pdf/2305.01237): Lan, Bao, Culpepper and Borovica-Gajic, SIGMOD 2023 (PACMMOD 1(2)).
- [Understanding Robustness Issues of Updatable Learned Indexes](https://minhui-xie.github.io/papers/sigmod26-robust_learned_index.pdf): Luo, Xie, Tong, Jiang and Chai, PACMMOD 3(4), Sep 2025.
- [Synchronized Rebuilds: The Hidden Cost of Concurrent Inserts in Learned Indexes](https://arxiv.org/pdf/2610.33770): Namuganga and Bindschaedler, MPI-SWS, 2026.
- [The Price of Tailoring the Index to Your Data: Poisoning Attacks on Learned Index Structures](https://arxiv.org/abs/2008.00297): Kornaropoulos, Ren and Tamassia, SIGMOD 2022.
- [Poisoning Learned Index Structures: Static and Dynamic Adversarial Attacks on ALEX](https://arxiv.org/pdf/2604.24975): Jue, arXiv Apr 2026.
- [From WiscKey to Bourbon: A Learned Index for Log-Structured Merge Trees](https://arxiv.org/abs/2005.14213): Dai et al., OSDI 2020.
- [Learned Indexes for a Google-scale Disk-based Database](https://arxiv.org/pdf/2012.12501): Abu-Libdeh et al., 2020.
- [A Pragmatic Approach to Learned Indexing in RocksDB](https://arxiv.org/pdf/2605.23815): Vashisth, Kemme, Michaud and Balmau, 2026.
- [PostLearn: Towards a Learned Index for PostgreSQL](https://cheops-workshop.github.io/talks2026/cheops26-fuad.pdf): Fuad, Vashisth, Balmau and Kemme, CHEOPS '26.
- [Fast RDMA-based Ordered Key-Value Store using Remote Learned Cache (XStore)](https://www.usenix.org/conference/osdi20/presentation/wei): Wei et al., OSDI 2020.
- [ROLEX: A Scalable RDMA-oriented Learned Key-Value Store for Disaggregated Memory Systems](https://usenix.org/conference/fast23/presentation/li-pengfei): Li et al., FAST 2023.
- [A Distributed Learned Hash Table (LEAD)](https://arxiv.org/html/2508.14239v1): Wang, Liu, Hu, Qian and Zhang, 2025.

## ***Related Notes***
---
*Where learned indexes plug in, and the structures they compete with.*

- [[Bloom and Range Filters]] — Learned Bloom filters and learned range filters (SNARF, Oasis), and how they compare with provable and adaptive filters.
- [[LSM Trees]] — Fence pointers and per-file block indexes, the most natural home for learned models because files are immutable.
- [[Secondary Indexes]] — The indexes a database actually maintains, and why update cost dominates there.
- [[Probabilistic Sketches]] — Another family of compact summaries, with its own adversarial attacks.
- [[Disaggregated Systems]] — Compute and memory pools where a client-side model saves RDMA round trips (ROLEX).
- [[RDMA and Datacenter Transports]] — One-sided reads, the operation XStore and ROLEX build lookups on.
- [[Disaggregated LSMs and Compaction Offload]] — LSMs over remote memory and storage, including Leaper's learned prefetcher.
- [[Partitioning]] — Range versus hash placement, the trade-off an order-preserving learned hash brings back.
- [[Write-Ahead Logging]] — What a learned index in a real database still needs for crash recovery.
- [[MVCC and Version Garbage Collection]] — Versioned visibility checks that ate much of PostLearn's speedup.
- [[Caching and Invalidation]] — Stale client-side models are a cache-invalidation problem.
- [[Disaggregated Memory Indexes]] — B+trees, radix trees and hash indexes over RDMA and CXL memory, the non-learned alternatives to XStore and ROLEX.
- [[Adversarial Inputs to Data Structures]] — RMI poisoning and ALEX insert attacks next to hash flooding and the defenses that carry over.
