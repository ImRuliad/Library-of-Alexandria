---
tags:
  - gpu-programming
  - kernels-and-optimization
  - determinism
  - reproducibility
  - scatter-add
  - graph-coloring
  - atomics
  - finite-element-assembly
  - unstructured-mesh
  - chemical-kinetics
aliases:
  - Conflict-Free Scatter Scheduling
  - Colored Scatter-Adds
  - Deterministic Indirect Increments
  - Race-Free Scatter by Coloring
status: complete
sources:
  - https://arxiv.org/pdf/1802.03749
  - https://wrap.warwick.ac.uk/182345/7/WRAP-enabling-Bitwise-reproducibility-unstructured-computational-motif-2024.pdf
  - https://www.iitg.ac.in/dsharma/papers/journal/2019_GPU_Warp_Assembly.pdf
  - https://en.wikipedia.org/wiki/Edge_coloring
  - https://nvidia.github.io/warp/v1.20/user_guide/execution_and_performance/deterministic_execution.html
  - https://openxla.org/xla/determinism
  - https://docs.pytorch.org/docs/stable/generated/torch.use_deterministic_algorithms.md
  - https://docs.nvidia.com/megatron-core/developer-guide/nightly/developer/determinism/op-catalog.html
  - https://kokkos.org/kokkos-core-wiki/API/containers/ScatterView.html
  - https://theory.rutgers.edu/resources/pdfs/acs.jcim.8b00462.pdf
  - https://engineering.purdue.edu/tgrogers/publication/chou-micro-2020/
  - https://github.com/MatthewBonanni/mallard/pull/119
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Items, Targets and the Conflict Graph|Items, Targets and the Conflict Graph]]
    - [[#How Many Rounds - Bounds|How Many Rounds: Bounds]]
    - [[#Why Fixed Rounds Give Fixed Bits|Why Fixed Rounds Give Fixed Bits]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Five Ways to Do a Scatter-Add|The Five Ways to Do a Scatter-Add]]
    - [[#Building the Rounds on the Host|Building the Rounds on the Host]]
    - [[#Running the Rounds in a Warp|Running the Rounds in a Warp]]
    - [[#The Gather Alternative and Why It Is the Same Bound|The Gather Alternative and Why It Is the Same Bound]]
    - [[#Two Levels - Block Colors and Thread Colors|Two Levels: Block Colors and Thread Colors]]
    - [[#Worked Example - A Structured Hex Mesh|Worked Example: A Structured Hex Mesh]]
    - [[#Worked Example - Hub Species in a Reaction Mechanism|Worked Example: Hub Species in a Reaction Mechanism]]
    - [[#Choosing a Method|Choosing a Method]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A scatter-add sends many contributions into shared accumulators. Atomics do it fast but in a different order each run, so the low bits change. Scheduling the contributions into rounds where no two touch the same accumulator removes the race and fixes the order, so the result is bitwise reproducible; the price is a round count set by the busiest accumulator.*

- **The pattern.** Each work item (a mesh element, an edge, a chemical reaction, a token) adds into a few targets (nodes, cells, species, rows). Two items that share a target race. Floating-point addition is not associative, so an atomic `+=` gives last-bit differences from run to run ([[Deterministic and Batch-Invariant Kernels]], [[Reproducible Floating-Point Summation]]).
- **The scheduling fix.** Color the items so that items of one color share no target, then run color by color. Within a color the writes are plain read-modify-writes to distinct addresses; across colors the order is fixed by the schedule. This is graph coloring of the conflict graph ([[Parallel Graph Coloring, MIS and Matching on GPUs]]).
- **The hard floor.** The number of rounds can never be smaller than $\Delta$, the number of items that touch the busiest target. A hub (a node shared by many elements, a radical in hundreds of reactions, a popular token row) sets the critical path. Splitting the hub into a few private copies, summed at the end in a fixed order, lowers the floor (this note's reasoning; see [[#Worked Example - Hub Species in a Reaction Mechanism|the worked example]]).
- **Evidence on cost.** On unstructured-mesh codes, hierarchical (block-then-thread) coloring beat atomics by 75% on MiniAero's flux kernel but lost to atomics by 17% on LULESH on a P100 ([Sulyok et al.](https://arxiv.org/pdf/1802.03749)). Making whole OP2 applications bitwise reproducible across process counts cost 2.31× to 10.7× on V100s ([Siklósi, Mudalige & Reguly 2024](https://wrap.warwick.ac.uk/182345/7/WRAP-enabling-Bitwise-reproducibility-unstructured-computational-motif-2024.pdf)).
- **Where it is now (Dec 2026).** Frameworks that promise deterministic scatter do it by sorting contributions by target and reducing in a fixed order, not by coloring: NVIDIA Warp's deterministic mode, XLA's `--xla_gpu_exclude_nondeterministic_ops`, and PyTorch's deterministic `scatter_add_` and `index_add` ([Warp docs](https://nvidia.github.io/warp/v1.20/user_guide/execution_and_performance/deterministic_execution.html), [OpenXLA](https://openxla.org/xla/determinism), [PyTorch](https://docs.pytorch.org/docs/stable/generated/torch.use_deterministic_algorithms.md)). Coloring stays the tool when the pattern is fixed ahead of time (a mesh, a mechanism) and the schedule can be built once.

## ***The Problem***
---
*Scatter-adds are everywhere in scientific and ML kernels, and the fastest way to write them makes results drift by a few bits each run. That drift matters when you need to debug, compare runs or keep step decisions stable.*

The same loop shape shows up across fields:

| Field | Item | Targets it adds into | Typical fan-in at a hub |
|---|---|---|---|
| Finite-element assembly | Element | Its nodes (8 for a linear hexahedron) | Every element around a node |
| Edge-based finite volume (OP2 Airfoil, MG-CFD) | Edge | Its two end cells or vertices | Vertex degree |
| Chemical kinetics, production rates | Reaction | Its 3 to 6 species | Radicals such as H, O, OH in hydrocarbon mechanisms |
| GNN aggregation, MoE combine | Edge or token copy | Destination row | High-degree nodes, popular experts |
| Molecular dynamics | Pair interaction | Both atoms | Neighbor count |

Three facts make this hard on a GPU:

- **Races.** Two threads doing `acc[t] += x` on the same `t` lose an update unless the add is atomic ([[CUDA Memory Model and Atomics]]).
- **Atomics reorder sums.** With atomics the result is correct up to rounding, but which thread lands first depends on timing. $(a+b)+c \ne a+(b+c)$ in floating point, so the last bits wander. In the OP2 Aero case, only 3,599 of 6.5 million values were bitwise identical between an 8-process and a 16-process run, with the rest differing by about $10^{-12}$ to $10^{-4}$ ([Siklósi et al. 2024](https://wrap.warwick.ac.uk/182345/7/WRAP-enabling-Bitwise-reproducibility-unstructured-computational-motif-2024.pdf)). (That paper's drift also comes from partitioning, not only atomics.)
- **Small drifts can become big ones.** When a sum feeds a decision (accept a time step, stop an iteration, route a token), different bits can change the path of the run ([[Deterministic Control Flow from Floating-Point Reductions]]).

The question this note answers: how do you get the same bits every time without giving up most of the speed?

## ***Foundations***
---
*A scatter-add is a bipartite graph between items and targets. Every deterministic method either fixes the order of additions per target or makes the addition itself order-free; coloring fixes the order by construction.*

### Items, Targets and the Conflict Graph

Write the scatter as a sparse matrix-vector product. With $M$ items and $N$ targets, item $i$ has value $v_i$ and coefficients $a_{ti}$ for the targets it touches:

$$
y_t = \sum_{i \,:\, a_{ti} \neq 0} a_{ti}\, v_i
$$

*In words: each target's total is the weighted sum of every item that touches it.* The nonzero pattern of $A$ is a bipartite graph with items on one side and targets on the other. Two items **conflict** if they share a target. The conflict graph has an edge between every pair of conflicting items, and a proper coloring of it is exactly a set of rounds in which no target is written twice.

Two special cases have names:

- **Each item touches one target** (histograms, `index_add`, MoE combine): the conflict graph is a union of cliques, one per target. Round $r$ can simply hold the $r$-th contribution of every target. This is the same as a [[Segmented Reductions and Sorts on GPUs|segmented reduction]] over contributions grouped by target.
- **Each item touches two targets** (edges of a mesh or graph): coloring the items is **edge coloring** of the target graph.

### How Many Rounds - Bounds

Let $d_t$ be the number of items touching target $t$, $\Delta = \max_t d_t$, $s$ the most targets any item touches, and $W$ the number of items one round can run (32 for a warp, or "the whole grid" for a global color).

$$
R \;\ge\; \max\!\left(\Delta,\; \left\lceil \tfrac{M}{W} \right\rceil\right)
$$

*In words: the busiest target needs one round per contribution, and the lanes can only do $W$ items per round.* For the upper bound, each item conflicts with at most $s(\Delta - 1)$ others. A first-fit greedy assignment puts an item in the first round with no conflict and a free lane, so (this note's derivation)

$$
R_{\text{greedy}} \;\le\; s(\Delta - 1) + \left\lceil \tfrac{M}{W} \right\rceil
$$

*In words: an item can be pushed back by at most one round per conflicting item and by rounds that are already full.*

For two-target items the theory is sharper. Vizing's theorem: "for any graph, the edge chromatic number is either Δ(G) or Δ(G) + 1". König's theorem: for bipartite graphs "the optimal number of colors is exactly Δ". Deciding which of the two cases holds is NP-complete (Holyer, 1981), and greedy edge coloring "may sometimes use as many as 2Δ − 1 colors" ([Edge coloring](https://en.wikipedia.org/wiki/Edge_coloring)). A structured quadrilateral grid's vertex graph is bipartite with $\Delta = 4$, so 4 edge colors suffice; OP2's greedy coloring of Airfoil used exactly 4 ([Siklósi et al. 2024](https://wrap.warwick.ac.uk/182345/7/WRAP-enabling-Bitwise-reproducibility-unstructured-computational-motif-2024.pdf)).

Lane utilization is

$$
U = \frac{M}{W \cdot R}
$$

*In words: the fraction of lane-slots that do useful work.* When $\Delta \gg M/W$, utilization collapses, and that is the hub problem.

### Why Fixed Rounds Give Fixed Bits

In a valid schedule each target receives at most one update per round, and rounds run in a fixed order with a barrier between them. So the sequence of floating-point operations applied to `acc[t]` is fixed by the schedule, independent of thread timing. The result is the same bits on every run of the same binary. Across compilers or flags, the code generation must also match (for example whether `acc += c*v` becomes a fused multiply-add), which is a separate concern from the schedule.

Compare the other ways to get determinism:

| Route | Order fixed by | Same bits across GPU models? |
|---|---|---|
| Coloring into rounds | The schedule, built once | Yes, if the schedule and the arithmetic per update are the same |
| Gather by target (owner computes) | The order of the transpose list | Yes, same condition |
| Sort contributions, then segmented reduce | Stable sort key (target, then item or thread index) | Depends on the reduction tree; Warp separates `RUN_TO_RUN` from `GPU_TO_GPU` |
| Integer or fixed-point atomics | Nothing: integer addition is associative | Yes for the sum; precision and range are set by the scale |
| Binned or exact accumulators | Nothing: the arithmetic is order-free | Yes ([[Reproducible Floating-Point Summation]]) |

## ***How We Got Here***
---
*Coloring came first, from mesh codes that needed to avoid races before GPUs had fast atomics. Fast FP64 atomics then made coloring look optional, and the push for reproducible ML training brought determinism back, mostly through sorting.*

```mermaid
timeline
    title Scatter-adds on GPUs
    Before 2011 : Seismic and FEM codes color elements to avoid races
    2011-2013 : Cecka et al. compare GPU FEM assembly strategies : AMBER moves to fixed-point integer force sums
    2016 : Pascal adds native FP64 atomicAdd : Atomics become the default scatter
    2018 : Sulyok et al. compare OP2-style global and hierarchical coloring with atomics : Warp-per-element colored FEM assembly (Kiran et al.)
    2020 : DAB proposes deterministic atomics in hardware : OP2 bitwise-reproducible mode (CCGRID)
    2021 : PyTorch use_deterministic_algorithms
    2024 : Siklósi et al. distributed coloring for reproducibility
    2026 : Warp deterministic mode by sort : XLA exclude-nondeterministic flag : Megatron deterministic paths
```

| Year | Development | Source |
|---|---|---|
| Up to 2018 | FEM assembly codes color elements so that same-colored elements share no node: Komatitsch et al.'s seismic spectral-element code (one block per 125-node element), Zhang and Shen (10× for 8-noded hexahedra), Ohshima et al. (assembly from 2.44 s to 0.65 s for 512,000 elements). Cecka et al. (2011) recommend, for low-order elements, mapping threads to nonzeros of the global matrix, and for high-order elements one thread per element with assembly by reduction | Summarized by [Kiran, Sharma & Gautam](https://www.iitg.ac.in/dsharma/papers/journal/2019_GPU_Warp_Assembly.pdf) |
| 2018 | One warp per element with coloring, no atomics: up to 8.2× over colored assembly-by-element on a K40 | [Kiran, Sharma & Gautam](https://www.iitg.ac.in/dsharma/papers/journal/2019_GPU_Warp_Assembly.pdf) |
| 2018 to 2019 | Sulyok, Balogh, Reguly and Mudalige compare global coloring, atomics, temporary arrays and hierarchical coloring with shared-memory caching on P100 and V100 across five mini-apps | [arXiv 1802.03749](https://arxiv.org/pdf/1802.03749) |
| 2018 | Amber18 keeps fixed-point 64-bit integer force accumulation and says its optimizations "maintain the numerical determinism of the code": "a given GPU will produce identical answers" | [Lee et al.](https://theory.rutgers.edu/resources/pdfs/acs.jcim.8b00462.pdf) |
| 2020 | Deterministic Atomic Buffering (MICRO 2020) orders only atomic instructions in hardware: "4× better than GPUDet" on atomic-heavy apps, "only a 23% slowdown on average" versus a non-deterministic GPU (simulated) | [Chou et al.](https://engineering.purdue.edu/tgrogers/publication/chou-micro-2020/) |
| 2024 | OP2 bitwise reproducibility independent of process count: temporary arrays ordered by global edge ID, or a distributed coloring that "produces identical coloring results regardless of how many parts the graph is partitioned to" | [Siklósi, Mudalige & Reguly](https://wrap.warwick.ac.uk/182345/7/WRAP-enabling-Bitwise-reproducibility-unstructured-computational-motif-2024.pdf) |

## ***How It Works***
---
*There are five practical ways to do a scatter-add; three are deterministic. Coloring is the one that keeps the scatter fused with the computation that produces each contribution, which is why it is worth knowing even though frameworks prefer sorting.*

### The Five Ways to Do a Scatter-Add

| Method | Deterministic | Extra memory | Synchronization | Locality | Where it shines |
|---|---|---|---|---|---|
| Atomics (global or shared) | No (float); yes for integer | None | None | Good: neighbors run together | Low contention, reproducibility not needed |
| Privatize then reduce (per-block copies, Kokkos `ScatterDuplicated`) | Only if the final reduction is fixed-order and nothing inside a copy uses atomics | One copy per block or thread | Final reduction | Good | Few targets, CPU threads ([Kokkos ScatterView](https://kokkos.org/kokkos-core-wiki/API/containers/ScatterView.html)) |
| Coloring into rounds | Yes | Schedule only | Barrier per round | Global coloring: poor; hierarchical: good | Fixed patterns (meshes, mechanisms), in-place read-modify-write kernels |
| Store contributions, gather by target | Yes | One slot per contribution plus a transpose index | One between store and gather | Gather reads are scattered | Patterns known ahead, memory to spare |
| Sort contributions by target, segmented reduce | Run to run (or across GPUs with an order-free reduce) | Records of (target, value), plus sort scratch | Sort and reduce passes | Sort is bandwidth-heavy | Dynamic patterns, framework ops |

Siklósi et al. explain why coloring cannot always be replaced by temporary arrays: when a kernel reads and rewrites the same data (OP2's `OP_RW` access), the increments cannot be stored separately and applied later, so coloring is needed ([Siklósi et al. 2024](https://wrap.warwick.ac.uk/182345/7/WRAP-enabling-Bitwise-reproducibility-unstructured-computational-motif-2024.pdf)).

### Building the Rounds on the Host

The schedule is built once per pattern (per mesh, per mechanism) and reused for every call. A first-fit greedy builder:

```cpp
// tgt[i]: the distinct targets item i writes. W: lanes per round.
std::vector<int> build_rounds(const std::vector<std::vector<int>>& tgt,
                              int ntargets, int W) {
  std::vector<std::vector<char>> used;   // used[r][t] = 1 if round r writes t
  std::vector<int> fill;                 // items already placed in round r
  std::vector<int> round_of(tgt.size());
  for (size_t i = 0; i < tgt.size(); ++i) {
    int r = 0;
    for (;; ++r) {
      if (r == (int)used.size()) { used.emplace_back(ntargets, 0); fill.push_back(0); }
      if (fill[r] == W) continue;                 // round already full
      bool ok = true;
      for (int t : tgt[i]) if (used[r][t]) { ok = false; break; }
      if (ok) break;                              // no shared target: place here
    }
    for (int t : tgt[i]) used[r][t] = 1;
    ++fill[r];
    round_of[i] = r;
  }
  return round_of;
}
```

Line by line:

- `tgt[i]` lists each item's targets once. If a reaction has the same species as reactant and product, merge it into one net coefficient first; otherwise the item conflicts with itself.
- `used[r][t]` records which targets round $r$ already writes; `fill[r]` counts its occupied lanes.
- The inner loop walks rounds from 0 and stops at the first round that has a free lane and no target in common with item `i`. New rounds are created on demand.
- Placing the item marks its targets as used in that round.
- The result `round_of[i]` is turned into a table `sched[r][lane]` of item IDs, padded with $-1$ for idle lanes.

Ordering matters for quality: placing items that touch hubs first (largest-degree-first, the same idea as LDF coloring in [[Parallel Graph Coloring, MIS and Matching on GPUs]]) tends to give fewer rounds. When the lane bound $\lceil M/W \rceil$ is the larger term, better packings exist: one-target scatters reach $\max(\Delta, \lceil M/W\rceil)$ exactly by a wrap-around rule, and equitable coloring guarantees $\max(s(\Delta-1)+1, \lceil M/W\rceil)$ instead of greedy's sum ([[Lane-Capped Coloring and Round Packing]]). For a whole mesh, the greedy pass can be replaced by a parallel GPU coloring; Siklósi et al. found a distributed coloring used more colors than the single-node greedy one (Airfoil 14 vs 4, Aero 17 vs 5, MG-CFD 19 vs 7) but did not need the whole mesh on one node ([Siklósi et al. 2024](https://wrap.warwick.ac.uk/182345/7/WRAP-enabling-Bitwise-reproducibility-unstructured-computational-motif-2024.pdf)).

### Running the Rounds in a Warp

This device function applies one cell's contributions (for example, reaction rates $q_j$ into species production rates, as in [[Warp-Cooperative Rate Evaluation for Large Mechanisms]]) with one warp:

```cuda
struct Upd { int n; int tgt[6]; double coef[6]; };   // one item: up to 6 distinct targets

__device__ void scatter_in_rounds(const int* sched,   // nrounds * 32 item IDs, -1 = idle
                                  int nrounds,
                                  const Upd* items,
                                  const double* val,  // val[i]: item i's value this cell
                                  double* acc)        // shared memory: this cell's targets
{
  const int lane = threadIdx.x & 31;
  for (int r = 0; r < nrounds; ++r) {
    const int i = sched[r * 32 + lane];
    if (i >= 0) {
      const double v = val[i];
      const Upd u = items[i];
      for (int k = 0; k < u.n; ++k)
        acc[u.tgt[k]] += u.coef[k] * v;   // no other lane writes u.tgt[k] in round r
    }
    __syncwarp();                          // round r's writes visible before round r+1
  }
}
```

Line by line:

- `lane` is this thread's position in its warp (0 to 31). Each lane takes the item the schedule assigns it in round `r`.
- `i >= 0` skips idle lanes; those lanes wait, which is the utilization cost.
- `Upd u = items[i]` reads the item's targets and coefficients. In a real kernel this table is read through the read-only path or kept in shared memory ([[Read-Only Data Cache and Load Cache Hints]]).
- `acc[u.tgt[k]] += ...` is a plain load, multiply-add and store. It is safe without atomics because the schedule guarantees no other lane in this round writes the same address.
- `__syncwarp()` orders round $r$'s stores before round $r+1$'s loads. Since Volta, lanes of a warp are not guaranteed to run in lockstep, so the barrier is required, not optional ([[Warp Divergence and Warp-Level Primitives]]).
- Every target is updated in increasing round order, at most once per round, so the order of additions into each `acc[t]` is fixed.

In shared memory the distinct addresses can still collide in banks ([[Shared Memory and Bank Conflicts]]); the schedule could also be built to avoid bank conflicts, at the cost of more rounds.

### The Gather Alternative and Why It Is the Same Bound

The owner-computes version gives each target to one lane, which sums its contributions from a transpose list in a fixed order:

```cuda
for (int t = lane; t < ntargets; t += 32) {
  double s = 0.0;
  for (int p = ptr[t]; p < ptr[t + 1]; ++p)   // contributions to t, fixed order
    s += coef[p] * val[item[p]];
  acc[t] = s;
}
```

- `ptr`, `item`, `coef` are the transpose of the item-to-target pattern, stored like a CSR matrix.
- The lane owning the busiest target does $\Delta$ sequential additions, so the gather's critical path is also at least $\Delta$. Coloring and gather share the same floor.

The real differences are elsewhere. The gather needs every `val[i]` stored before it starts (one slot per item, or per contribution if each contribution is computed separately), which is OP2's temporary-array cost: on V100s, Airfoil went from 0.92 GB to 1.6 GB with temporary arrays versus 1.3 GB with coloring, and MG-CFD from 7.5 GB to 14.4 GB versus 9 GB ([Siklósi et al. 2024](https://wrap.warwick.ac.uk/182345/7/WRAP-enabling-Bitwise-reproducibility-unstructured-computational-motif-2024.pdf)). Rounds instead compute each item's value and apply it in the same step. The gather balances work by target (uneven when degrees vary); rounds balance by item (uneven when a hub forces many sparse rounds).

### Two Levels - Block Colors and Thread Colors

At whole-GPU scale, a global coloring runs each color as its own kernel launch (or grid-wide phase). Sulyok et al. note this gives "virtually no data reuse", because elements that share data land in different launches ([Sulyok et al.](https://arxiv.org/pdf/1802.03749)). OP2's answer is a two-level plan:

```mermaid
flowchart TD
    A[Mesh partitioned into blocks of elements] --> B[Color blocks: blocks of one color share no target in global memory]
    B --> C[Launch one color of blocks]
    C --> D[Each block stages its targets in shared memory]
    D --> E[Color threads inside the block: one thread color per round]
    E --> F[Rounds of plain adds into shared memory, barrier between rounds]
    F --> G[Block writes its targets back to global memory without atomics]
    G --> H{More block colors?}
    H -->|yes| C
    H -->|no| I[Done]
```

Block colors keep write-backs to global memory race-free; thread colors keep shared-memory updates race-free; shared memory gives reuse because neighbors are processed by the same block. More thread colors mean more barriers. On LULESH, "39% stalls were from synchronization on the partitioned mesh", and METIS partitions produced more thread colors than regular block shapes ([Sulyok et al.](https://arxiv.org/pdf/1802.03749)).

Measured results from that study (P100 unless noted):

| App and kernel | Hierarchical coloring result |
|---|---|
| Airfoil `res_calc` | 19% faster than without reordering; 21% kernel and 11% whole-app on V100 |
| Volna `SpaceDiscretization` | About 20% faster kernel, 13% whole app |
| BookLeaf `getacc_scatter` | 1.15× |
| LULESH `IntegrateStressForElems` | 49% faster than the two-step (temporary array) version, but 17% slower than atomics |
| MiniAero `compute_face_flux` | 75% faster than atomics; on V100, 158% over atomics and 92% over two-step |

Source: [Sulyok et al.](https://arxiv.org/pdf/1802.03749). The paper's conclusion says 75% for both LULESH and MiniAero, which conflicts with its own LULESH section; the table uses the section's numbers.

### Worked Example - A Structured Hex Mesh

A $100 \times 100 \times 100$ mesh of linear hexahedra has $M = 10^6$ elements, each touching $s = 8$ nodes. An interior node is shared by 8 elements, so $\Delta = 8$ and $R \ge 8$. Coloring element $(i, j, k)$ by $(i \bmod 2,\, j \bmod 2,\, k \bmod 2)$ gives exactly 8 colors with no two same-colored elements sharing a node (this note's construction). Each color holds 125,000 elements, far more than needed to fill a GPU, so utilization is near 1.

The catch is locality. With global colors, each launch touches every other element in each direction; an element's 8 nodes are reused by its neighbors only in other launches. That is the "virtually no data reuse" effect, and it is why hierarchical coloring with shared-memory staging won on memory-bound kernels in Sulyok et al.

The greedy bound for comparison: $s(\Delta - 1) + 1 = 8 \cdot 7 + 1 = 57$ colors in the worst case without a lane cap. A bad order can be far worse than the 8 the structure allows, so structured meshes should use the structure.

### Worked Example - Hub Species in a Reaction Mechanism

Take a mechanism with $M = 325$ reactions (the size of GRI-Mech 3.0) applied by one warp, $W = 32$, with about $s = 4$ species per reaction. The lane bound is $\lceil 325/32 \rceil = 11$ rounds. Now suppose one radical appears in $d = 60$ reactions (a hypothetical number for illustration, not a count of GRI-Mech). Then:

$$
R \ge 60, \qquad U \le \frac{325}{32 \times 60} \approx 17\%
$$

*In words: the hub forces 60 rounds, most lanes idle in most of them, and the scheduled scatter does about 5 times more rounds than the lanes require.*

Splitting the hub fixes most of this (this note's reasoning): give every species with $d_t > 15$ a set of $\lceil d_t / 15 \rceil$ private accumulators, assign its reactions to the copies round-robin, and after the last round add the copies in a fixed order. Now no accumulator has more than 15 contributions:

| Variant | Round floor | Utilization ceiling | Extra cost |
|---|---|---|---|
| No split | 60 | 17% | None |
| Hubs split to $\le 15$ per copy | $\max(15, 11) = 15$ | $325 / (32 \times 15) \approx 68\%$ | Extra shared slots (4 for the 60-reaction hub), a few fixed-order adds at the end |
| Atomics, for reference | 11 rounds of issue | Up to 100% of issue slots | Collisions serialize in hardware; bits vary run to run |

Greedy scheduling will usually land somewhat above the floor. The split is still deterministic because the copy assignment and the final summation order are fixed. The [[Warp-Cooperative Rate Evaluation for Large Mechanisms]] note found no published chemistry code using conflict-free rounds; mallard uses fixed-order reductions for each lane count instead ([mallard PR 119](https://github.com/MatthewBonanni/mallard/pull/119)).

### Choosing a Method

```mermaid
flowchart TD
    A[Scatter-add into shared targets] --> B{Need the same bits every run?}
    B -->|no| C[Atomics, warp-aggregated or privatized if contended]
    B -->|yes| D{Is the pattern fixed ahead of time?}
    D -->|no| E[Sort by target then segmented reduce, or integer / binned accumulators]
    D -->|yes| F{Does the kernel read and rewrite targets in place?}
    F -->|yes| G[Coloring: hierarchical at GPU scale, rounds inside a warp or block]
    F -->|no| H{Memory for one slot per contribution?}
    H -->|yes| I[Store then fixed-order gather]
    H -->|no| G
    G --> J{Delta much larger than M over W?}
    J -->|yes| K[Split hub targets into private copies, fixed-order final sum]
    J -->|no| L[Use the schedule as is]
```

## ***Where It Is Now***
---
*As of December 2026, the mainstream route to deterministic scatter is sorting, shipped in frameworks with a measured cost. Coloring lives in mesh DSLs and hand-written scientific kernels where the pattern is fixed.*

- **NVIDIA Warp (v1.20 docs).** In deterministic mode, each atomic accumulation writes a record (destination, value); "After the kernel finishes, Warp sorts those records into a stable order and then reduces each group". `RUN_TO_RUN` uses CUB radix sort and reduce-by-key; `GPU_TO_GPU` walks each sorted segment "in thread-index order". On an RTX 4090 (CUDA 12.4), with every write hitting one output, deterministic mode took 0.193 ms versus 1.46 ms for atomics at 1,048,576 writes (faster, because contended atomics serialize); with 65,536 random outputs it was 10× to 23.9× slower (0.079 ms versus 0.0058 ms at 65,536 writes). `GPU_TO_GPU` cost about the same as `RUN_TO_RUN` at low contention but 172 ms at 1,048,576 writes to one output; it walks each sorted segment "in thread-index order", so one long segment is the worst case. Limits: the kernel cannot read the target array, because "Deterministic updates are applied after the kernel"; mixing `atomic_add` and `atomic_max` on one array is rejected ([Warp docs](https://nvidia.github.io/warp/v1.20/user_guide/execution_and_performance/deterministic_execution.html)). That "no read in the same kernel" limit is exactly the `OP_RW` case where coloring is still needed.
- **XLA.** `--xla_gpu_exclude_nondeterministic_ops` enforces deterministic lowerings for scatter, GEMM and convolution; deterministic scatter implementations "replace uncoordinated atomic updates with additional index sorting passes or deterministic reduction steps", which "can lead to substantial runtime throughput loss" ([OpenXLA](https://openxla.org/xla/determinism)).
- **PyTorch (2.16 docs).** Under `torch.use_deterministic_algorithms(True)`, `scatter_add_`, `index_add`, `scatter` with a tensor source, and `scatter_reduce` with `sum` or `mean` act deterministically on CUDA; `put_` with `accumulate=True` throws an error on CUDA ([PyTorch](https://docs.pytorch.org/docs/stable/generated/torch.use_deterministic_algorithms.md)).
- **Megatron Core (2026 nightly docs).** The deterministic MoE unpermute uses `index_add_` instead of the default atomic `scatter_add_`; the Mamba conv1d backward uses "per-block workspace" reduced with an ordered sum instead of `atomicAdd`. All deterministic paths together "cost roughly 15% of step time", about 4% on a large dense model to about 17% on a hybrid MoE, with the MoE scatter and unpermute named as a hotspot ([Megatron op catalog](https://docs.nvidia.com/megatron-core/developer-guide/nightly/developer/determinism/op-catalog.html)).
- **Mesh DSLs.** OP2 ships colored execution plans and a bitwise-reproducible mode; on V100s that mode cost 2.31× to 10.7×, on CPUs 1× to 3.21× ([Siklósi et al. 2024](https://wrap.warwick.ac.uk/182345/7/WRAP-enabling-Bitwise-reproducibility-unstructured-computational-motif-2024.pdf)). Kokkos's `ScatterView` lets one source choose duplication or atomics per execution space ([Kokkos](https://kokkos.org/kokkos-core-wiki/API/containers/ScatterView.html)); its docs make no determinism claim.
- **Molecular dynamics.** AMBER's 64-bit fixed-point force sums give identical answers on a given GPU ([Lee et al.](https://theory.rutgers.edu/resources/pdfs/acs.jcim.8b00462.pdf)), sidestepping scheduling entirely.
- **Hardware.** No shipping GPU orders floating-point atomics deterministically. The DAB proposal (2020, simulated) put the cost at 23% on average for atomic-heavy apps ([Chou et al.](https://engineering.purdue.edu/tgrogers/publication/chou-micro-2020/)).

## ***Trade-offs & Open Problems***
---
*Coloring buys determinism and in-place updates for the price of a schedule, barriers and a round count set by hubs. The open questions are about hubs, locality and keeping schedules valid when the pattern changes.*

| Choice | Gains | Costs |
|---|---|---|
| Global coloring | Simple, deterministic, no extra memory | One launch per color; locality lost |
| Hierarchical coloring | Deterministic, shared-memory reuse; beat atomics on MiniAero | Barriers per thread color; lost to atomics on LULESH |
| Rounds inside a warp | Fused compute and scatter, deterministic | Utilization set by $\Delta$; schedule tables to store |
| Hub splitting | Lower round floor | More accumulators, a final fixed-order sum, more generated code |
| Sort then reduce | Works for any dynamic pattern; fast under heavy contention | Records and sort scratch; 10× to 24× slower than atomics at low contention in Warp's test; cannot read targets in the same kernel |
| Fixed-point atomics | Order-free and cheap | Absolute precision floor and overflow ceiling chosen up front |

Open problems:

- **Hubs at scale.** Power-law graphs (GNNs, recommender embeddings) have hubs whose degree dwarfs $M/W$. Splitting helps, but choosing split factors per target is a load-balancing problem in its own right ([[Work Stealing and Dynamic Load Balancing]], [[GNN Message-Passing Kernels]]).
- **Changing patterns.** A schedule built for one mesh or one routing map is invalid when the pattern changes (adaptive mesh refinement, MoE routing every step). Recoloring incrementally, or falling back to sort, are the options; how cheap incremental recoloring can be on a GPU is not well measured ([[Incremental Recoloring for Changing Scatter Patterns]]).
- **Colors vs locality vs barriers.** Fewer colors means more parallel work per color but less reuse; more thread colors means more reuse but more barriers. Sulyok et al. found the best point differs by application.
- **Bank-aware and coalescing-aware schedules.** Rounds could also be chosen to avoid shared-memory bank conflicts or to make global writes coalesce. No study found by this run measures the trade.
- **Cross-configuration determinism.** A schedule fixes order for one partitioning. Making results independent of process or GPU count needs a partition-independent order (OP2's global edge IDs, or a distributed coloring that gives the same colors for any partition), at the cost measured above.
- **Hardware support.** A deterministic atomic unit (DAB-style) would make most of this unnecessary; none has shipped.

## ***Resources***
---
*OP2's two papers are the best primary sources on coloring versus atomics at scale; Warp's documentation is the clearest modern account of sort-based deterministic scatter with numbers.*

- [Sulyok, Balogh, Reguly & Mudalige, Locality Optimized Unstructured Mesh Algorithms on GPUs (JPDC 2019, arXiv 1802.03749)](https://arxiv.org/pdf/1802.03749): global vs hierarchical coloring vs atomics vs temporary arrays, five mini-apps, P100 and V100.
- [Siklósi, Mudalige & Reguly, Enabling Bitwise Reproducibility for the Unstructured Computational Motif (Applied Sciences 2024)](https://wrap.warwick.ac.uk/182345/7/WRAP-enabling-Bitwise-reproducibility-unstructured-computational-motif-2024.pdf): temporary arrays vs greedy and distributed coloring, memory and slowdowns.
- [Kiran, Sharma & Gautam, GPU-Warp based Finite Element Matrices Generation and Assembly using Coloring Method](https://www.iitg.ac.in/dsharma/papers/journal/2019_GPU_Warp_Assembly.pdf): warp-per-element colored assembly and a survey of earlier colored assembly.
- [Edge coloring (Wikipedia)](https://en.wikipedia.org/wiki/Edge_coloring): Vizing, König, Holyer and greedy bounds.
- [NVIDIA Warp, Deterministic Execution (v1.20)](https://nvidia.github.io/warp/v1.20/user_guide/execution_and_performance/deterministic_execution.html): sort-based deterministic atomics, limits and RTX 4090 timings.
- [OpenXLA, Determinism](https://openxla.org/xla/determinism): the deterministic-lowering flag for scatter.
- [PyTorch, torch.use_deterministic_algorithms](https://docs.pytorch.org/docs/stable/generated/torch.use_deterministic_algorithms.md): which scatter ops are deterministic on CUDA.
- [Megatron Core determinism op catalog](https://docs.nvidia.com/megatron-core/developer-guide/nightly/developer/determinism/op-catalog.html): deterministic replacements for atomic scatters in training, with cost.
- [Kokkos ScatterView](https://kokkos.org/kokkos-core-wiki/API/containers/ScatterView.html): duplication vs atomics behind one interface.
- [Lee et al., GPU-Accelerated Molecular Dynamics and Free Energy Methods in Amber18](https://theory.rutgers.edu/resources/pdfs/acs.jcim.8b00462.pdf): fixed-point force accumulation and determinism.
- [Chou et al., Deterministic Atomic Buffering (MICRO 2020)](https://engineering.purdue.edu/tgrogers/publication/chou-micro-2020/): hardware deterministic atomics, simulated cost.
- [mallard PR 119](https://github.com/MatthewBonanni/mallard/pull/119): fixed-order team reductions in a 2026 Kokkos chemistry solver.

## ***Related Notes***
---
*The coloring note covers the algorithms that build schedules; the determinism and summation notes cover the other routes to the same bits; the chemistry, GNN and group-by notes are where scatter-adds show up.*

- [[Parallel Graph Coloring, MIS and Matching on GPUs]] — Algorithms that compute the colors this note schedules with.
- [[Deterministic and Batch-Invariant Kernels]] — Why and where run-to-run determinism matters.
- [[Reproducible Floating-Point Summation]] — Order-free accumulators and fixed-point sums.
- [[Deterministic Control Flow from Floating-Point Reductions]] — When different bits change the run's path.
- [[Warp-Cooperative Rate Evaluation for Large Mechanisms]] — Reaction-to-species scatter inside one warp.
- [[Segmented Reductions and Sorts on GPUs]] — The gather and sort-then-reduce routes.
- [[Group-By Aggregation Kernels on GPUs]] — Scatter-adds keyed by group.
- [[GPU Histogram and Scatter-Add Kernels]] — Planned: atomics, privatization and contention.
- [[GNN Message-Passing Kernels]] — Scatter-add by destination node and power-law hubs.
- [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] — Token combine as a scatter-add.
- [[CUDA Memory Model and Atomics]] — FP64 `atomicAdd` and memory ordering.
- [[Warp Divergence and Warp-Level Primitives]] — `__syncwarp` between rounds.
- [[Shared Memory and Bank Conflicts]] — Accumulators staged in shared memory.
- [[Work Stealing and Dynamic Load Balancing]] — Balancing uneven rounds and hub work.
- [[Incremental Recoloring for Changing Scatter Patterns]] — Keeping the schedule valid when the mesh refines or routing changes.
- [[Lane-Capped Coloring and Round Packing]] — Packing rounds under the $W$-lane cap; equitable coloring and wrap-around.
- [[Sparse Triangular Solve Kernels]] — Level scheduling, the dependency-ordered cousin of coloring.
- [[Kernel Launch Internals and Launch Overhead]] — The cost of one launch per global color.
- [[Performance Portability Layers - Kokkos, RAJA and C++ stdpar]] — Kokkos `ScatterView`.
- [[Contact Matrix Assembly on GPUs]] — A scatter-add whose targets change every step, and how often atomics change its last bits.
- [[Vector Atomics and Multi-Float Reductions]] — When you keep the atomics: two to eight numbers per instruction, still in a varying order.
