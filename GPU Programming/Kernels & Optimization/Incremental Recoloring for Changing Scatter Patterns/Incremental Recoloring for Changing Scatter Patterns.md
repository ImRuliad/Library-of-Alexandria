---
tags:
  - gpu-programming
  - kernels-and-optimization
  - determinism
  - scatter-add
  - graph-coloring
  - dynamic-graphs
  - adaptive-mesh-refinement
  - mixture-of-experts
  - unstructured-mesh
aliases:
  - Dynamic Recoloring of Scatter Schedules
  - Keeping Conflict-Free Schedules Valid
  - Local Color Repair
status: complete
sources:
  - https://par.nsf.gov/servlets/purl/10451238
  - https://arxiv.org/abs/1711.04355v1
  - https://arxiv.org/html/2512.09218v1
  - https://arxiv.org/html/2512.08742v1
  - https://arxiv.org/pdf/2311.03267
  - https://arxiv.org/pdf/2611.06611
  - https://arxiv.org/pdf/1601.07613
  - https://docs.mfem.org/4.9/restriction_8cpp_source.html
  - https://docs.nvidia.com/megatron-core/developer-guide/nightly/developer/determinism/op-catalog.html
  - https://arxiv.org/pdf/2101.12149
  - https://docs.lammps.org/Speed_kokkos.html
  - https://arxiv.org/abs/2206.01784v1
  - https://wrap.warwick.ac.uk/182345/7/WRAP-enabling-Bitwise-reproducibility-unstructured-computational-motif-2024.pdf
  - https://arxiv.org/pdf/1802.03749
  - https://rd.springer.com/content/pdf/10.1007/978-3-319-14313-2_38.pdf
  - https://www.nvidia.com/en-us/data-center/h100/
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Changes When the Pattern Changes|What Changes When the Pattern Changes]]
    - [[#Why One New Item Is Easy and Keeping Colors Few Is Not|Why One New Item Is Easy and Keeping Colors Few Is Not]]
    - [[#A Cost Model - Rebuild, Repair or Sort|A Cost Model: Rebuild, Repair or Sort]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Four Ways to Keep the Scatter Deterministic|Four Ways to Keep the Scatter Deterministic]]
    - [[#Local Repair on the GPU|Local Repair on the GPU]]
    - [[#The Hidden Cost - Per-Color Lists|The Hidden Cost: Per-Color Lists]]
    - [[#Structured Refinement - Colors by Formula|Structured Refinement: Colors by Formula]]
    - [[#Sort the Pattern, Not the Values|Sort the Pattern, Not the Values]]
    - [[#MoE Routing - The Coloring Comes Free|MoE Routing: The Coloring Comes Free]]
    - [[#Worked Example - Refining 1 Percent of a Hex Mesh|Worked Example: Refining 1 Percent of a Hex Mesh]]
    - [[#Choosing a Strategy|Choosing a Strategy]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A conflict-free schedule for scatter-adds is built for one pattern. When a mesh refines or tokens reroute, the schedule must be repaired, rebuilt or replaced by sorting; which is cheapest depends on how often and how much the pattern changes, and whether the repaired schedule must give the same bits as a fresh one.*

- **The setting.** [[Deterministic Scatter-Adds by Conflict-Free Scheduling]] splits contributions into rounds (colors) where no two touch the same target, which gives the same bits every run. The schedule is a function of the pattern: which items touch which targets. Adaptive mesh refinement ([[Adaptive Mesh Refinement Frameworks on GPUs]]) changes the pattern every regrid; MoE routing ([[Mixture of Experts]]) changes it every step.
- **Three answers.** *Local repair*: uncolor only the items whose conflicts changed and give them free colors. *Full recolor*: run a GPU coloring on the new pattern ([[Parallel Graph Coloring, MIS and Matching on GPUs]]). *Sort fallback*: drop the schedule and sort contributions by target each step, then reduce in a fixed order ([[Segmented Reductions and Sorts on GPUs]]).
- **Repair is cheap in theory and on GPUs.** A changed item can always take one of $D+1$ colors, where $D$ is its number of conflicts, without touching anything else. Dynamic $(\Delta+1)$-coloring now runs in $O(1)$ expected time per update in theory ([Ghaffari & Koo, Dec 2025](https://arxiv.org/html/2512.09218v1)), and a GPU repair algorithm (LVCU) was "up to 20X faster" than recoloring from scratch with Kokkos while using comparable or fewer colors ([Khanda et al., HiPC 2022](https://par.nsf.gov/servlets/purl/10451238)).
- **But the coloring is rarely the bottleneck.** The per-color item lists are a sort of all items by color, so a local change still rebuilds global lists unless they are kept per block (this note's reasoning). And a repaired coloring depends on the history of changes, so a restarted run that recolors from scratch gets different rounds and different bits unless the schedule is saved or canonical.
- **What practitioners do (Dec 2026).** Structured AMR can compute child colors by formula from the parent's color ([Giuliani & Krivodonova](https://arxiv.org/pdf/1601.07613)); MFEM rebuilds a per-DoF gather list when the space changes and never colors ([MFEM source](https://docs.mfem.org/4.9/restriction_8cpp_source.html)); Megatron swaps MoE `scatter_add_` for deterministic `index_add_`, and its deterministic mode as a whole costs about 4% to 17% of step time ([Megatron op catalog](https://docs.nvidia.com/megatron-core/developer-guide/nightly/developer/determinism/op-catalog.html)). For MoE combine, the top-$k$ slot index is already an optimal coloring, so nothing needs recoloring (this note's reasoning).

## ***The Problem***
---
*Coloring pays off only when its setup is spread over many calls. Adaptive meshes, moving particles and learned routing all change the pattern, and each change threatens either correctness (a stale schedule races) or reproducibility (a new schedule changes the order of additions).*

A schedule built for yesterday's pattern is not just slow on today's; it is wrong. If two items in one round now share a target, their plain read-modify-writes race and an update is lost. So every pattern change forces one of three moves before the next scatter:

| Workload | What changes | How often | How much |
|---|---|---|---|
| Adaptive mesh refinement (FEM, finite volume) | Elements split or merge; new nodes, hanging nodes | Every regrid, often every 5 to 100 steps | A few percent of elements near fronts |
| Particle-in-cell deposition | Which cells each particle touches | Every step | Every particle may move cells |
| Molecular dynamics, half neighbor lists | Which atom pairs interact | Each neighbor-list rebuild | Mostly small shifts |
| MoE combine and its backward | Which expert outputs each token sums | Every step | All of it |
| Embedding-gradient scatter | Which vocabulary rows get gradient | Every step | All of it, with hub rows |

Three questions decide the method:

1. **How often does the pattern change relative to how often the scatter runs?** A rebuild every regrid is spread over many steps; a change every step is not.
2. **How local is the change?** Refining near a shock touches a few percent of a mesh; rerouting tokens touches everything.
3. **Must the bits match a fresh run?** Run-to-run determinism only needs the same schedule for the same history. Restart-from-checkpoint or cross-configuration determinism needs the schedule to be a function of the current pattern alone, or saved with the checkpoint ([[Checkpointing]]).

## ***Foundations***
---
*A changing scatter pattern is a dynamic graph-coloring problem on the conflict graph. Keeping some valid coloring is easy; keeping few colors, keeping the per-color lists cheap, and keeping the result independent of history are the real constraints.*

### What Changes When the Pattern Changes

Recall the setup. Items $i$ (elements, edges, particles, token copies) add into targets $t$ (nodes, cells, token rows). Two items **conflict** when they share a target, and a coloring of the conflict graph $G_c$ gives the rounds. Write $D_i$ for item $i$'s number of conflicts (its degree in $G_c$) and $\Delta_t$ for the number of items touching target $t$.

A pattern change is a batch of edits to $G_c$:

- **Item deleted** (a coarse element replaced by children): its edges vanish. The coloring stays valid, but it may now use more colors than needed.
- **Item inserted** (a child element, a new pair): new edges to every item sharing a target. Only the new item needs a color.
- **Item's targets changed** (a particle moved cell, a token rerouted): equivalent to delete plus insert.

Only insertions can break validity, and only at the inserted item or at an existing item whose new neighbor shares its color.

### Why One New Item Is Easy and Keeping Colors Few Is Not

An inserted item has $D_i$ conflicting neighbors, so among any $D_i + 1$ colors at least one is free. Giving it the smallest free color (first-fit) never touches another item and costs $O(D_i)$ work: read the neighbors' colors, take the lowest gap. With $D = \max_i D_i$, the palette never needs more than $D + 1$ colors.

$$
c(i) \;=\; \min\{\, c \ge 0 \;:\; c \ne c(j)\ \ \forall j \in N_{G_c}(i) \,\}
$$

*In words: a new item takes the smallest color none of its conflicting neighbors uses.*

Why then is there a research literature? Three reasons:

- **Huge degrees.** On social graphs $D$ can be in the thousands, so even reading the neighbors is expensive. Theory papers aim for update time independent of $\Delta$: $O(\log \Delta)$ expected amortized for $(\Delta+1)$-coloring ([Bhattacharya, Chakrabarty, Henzinger & Nanongkai, 2017](https://arxiv.org/abs/1711.04355v1)), then $O(1)$ ([Ghaffari & Koo, 2025](https://arxiv.org/html/2512.09218v1)). Mesh conflict graphs have $D$ in the tens, so this does not matter for most scatter schedules.
- **Color count drift.** Deletions free colors that first-fit will not reclaim. For a scatter schedule the number of colors is the number of rounds (or launches), so drift is a direct slowdown.
- **Edge coloring wants $\Delta$, not $2\Delta - 1$.** For two-target items (mesh edges), the optimum is $\Delta$ or $\Delta+1$, but greedy repair can reach $2\Delta - 1$; dynamic algorithms that keep $(1+\epsilon)\Delta$ colors exist but carry large constants ([Bhattacharya, Costa, Panski & Solomon](https://arxiv.org/pdf/2311.03267); [Ghaffari & Peng, Nov 2026](https://arxiv.org/pdf/2611.06611)).

The scatter-schedule version adds a fourth constraint the theory ignores: **lanes**. If each round may hold at most $W$ items (a warp, or a block's worth), a color can be "full", and repair must also respect that cap, as in the round builder of the parent note ([[Lane-Capped Coloring and Round Packing]]).

### A Cost Model - Rebuild, Repair or Sort

Let the scatter run every step and the pattern change every $k$ steps. Per step:

$$
T_{\text{schedule}} \;=\; T_{\text{scatter}}(R) \;+\; \frac{T_{\text{update}}}{k},
\qquad
T_{\text{sort}} \;=\; T_{\text{write records}} + T_{\text{sort}}(Ms) + T_{\text{reduce}}
$$

*In words: a schedule costs its scatter (which grows with the number of rounds $R$) plus its update spread over the steps it serves; the sort route pays its full cost every step, with $M$ items of $s$ targets each producing $Ms$ records.*

$T_{\text{update}}$ is either a full recolor, $\approx P\,(M + |E_c|)$ work over $P$ speculative passes, or a repair, $\approx P'\,(|\mathcal{D}| + |E_c(\mathcal{D})|)$ over the dirty set $\mathcal{D}$, **plus** rebuilding the per-color item lists (see [[#The Hidden Cost - Per-Color Lists|below]]). The sort route wins when $k$ is close to 1 (the pattern changes every step) or when $R$ is driven far above the lane bound by hubs. Schedules win when $k$ is large and the kernel needs in-place read-modify-write, which a sort-then-reduce cannot fuse.

## ***How We Got Here***
---
*Mesh codes met changing patterns first through AMR and handled them with structure; graph theory turned dynamic coloring into a fast-moving area after 2017; GPU repair codes appeared in 2022; ML training met the problem through MoE and answered it with sorting.*

```mermaid
timeline
    title Keeping scatter schedules valid as patterns change
    2014 : Ljungkvist compares atomics and coloring for GPU matrix-free FEM on uniform meshes
    2016 : Giuliani and Krivodonova color AMR faces by formula from the parent
    2017-2018 : Dynamic (Delta+1) vertex coloring in O(log Delta) amortized time
    2019-2023 : Dynamic (1+eps)Delta edge coloring (Duan-He-Zhang, Christiansen)
    2021 : WarpX on GPUs uses atomics plus sorting particles every 4 steps
    2022 : LVCU repairs GPU colorings up to 20x faster than Kokkos from scratch
    2024 : OP2 partition-independent coloring for bitwise reproducibility
    2025 : O(1) dynamic and parallel batch-dynamic (Delta+1) coloring
    2026 : Constant-time dynamic edge coloring : Megatron deterministic MoE unpermute
```

| Year | Development | Source |
|---|---|---|
| 2014 | One thread per element, atomics versus coloring on GPUs: "using a coloring approach was more efficient than using atomic intrinsics", but "For the uniform meshes considered in this paper, the coloring is trivial" | [Ljungkvist, Euro-Par 2014 workshops](https://rd.springer.com/content/pdf/10.1007/978-3-319-14313-2_38.pdf) |
| 2016 | Edge coloring for GPU CFD: 3 colors for triangles and 4 for tetrahedra, against up to 5 and 7 from greedy; adaptive meshes keep 6 colors with a closed-form child mapping, so the full mesh is never recolored | [Giuliani & Krivodonova, arXiv 1601.07613](https://arxiv.org/pdf/1601.07613) |
| 2017 | Dynamic $(\Delta+1)$-vertex coloring with $O(\log\Delta)$ expected amortized update time; deterministic $(1+o(1))\Delta$ in polylog amortized | [Bhattacharya et al.](https://arxiv.org/abs/1711.04355v1) |
| 2021 | WarpX on GPUs: atomic writes straight to global memory for deposition; particles sorted by cell every 4 steps by default, a ≈7.5× gap between optimal sorting and none on one benchmark | [Myers et al.](https://arxiv.org/pdf/2101.12149) |
| 2022 | LVCU: GPU repair of colorings after edge batches, recoloring endpoints with the higher ID, "up to 20X faster" than Kokkos coloring from scratch | [Khanda, Bhowmick, Liang & Das, HiPC 2022](https://par.nsf.gov/servlets/purl/10451238) |
| 2024 | OP2's distributed coloring "produces identical coloring results regardless of how many parts the graph is partitioned to", for bitwise reproducibility across process counts | [Siklósi, Mudalige & Reguly](https://wrap.warwick.ac.uk/182345/7/WRAP-enabling-Bitwise-reproducibility-unstructured-computational-motif-2024.pdf) |
| Dec 2025 | $(\Delta+1)$-coloring with $O(1)$ worst-case expected update time, plus a parallel batch version with $O(1)$ work per update and polylog depth | [Ghaffari & Koo](https://arxiv.org/html/2512.09218v1) |
| Dec 2025 | Parallel batch-dynamic $(\Delta+1)$-coloring, $O(\log\Delta)$ expected amortized work and polylog span per batch | [Hutton & Melrod](https://arxiv.org/html/2512.08742v1) |
| Nov 2026 | $(1+\epsilon)\Delta$ edge coloring in $\mathrm{poly}(1/\epsilon)$ worst-case expected update time | [Ghaffari & Peng](https://arxiv.org/pdf/2611.06611) |

None of the 2017 to 2026 theory papers report an implementation or experiments in the text we read.

## ***How It Works***
---
*Four strategies cover the field: repair, recolor, compute colors by formula, or abandon colors for a sorted gather. The deciding detail is often not the coloring but the per-color lists and whether the result must be history-free.*

### Four Ways to Keep the Scatter Deterministic

| Strategy | Work per change | Colors | Depends on history? | Best when |
|---|---|---|---|---|
| Local repair (first-fit on dirty items) | $O(\lvert\mathcal{D}\rvert \cdot D)$ plus list rebuild | Drifts upward over many changes | Yes, unless periodically rebuilt | Small, local, frequent-ish changes (AMR fronts) |
| Full recolor on the GPU | $O(M + \lvert E_c\rvert)$ per pass, several passes | Fresh (speculative methods ~greedy quality) | No, if the coloring algorithm is deterministic | Large changes, rare regrids, restart-safe runs |
| Colors by formula | $O(1)$ per new item | Fixed bound by geometry | No | Structured refinement (quadtree/octree splits with level balance) |
| Sorted gather (rebuild transpose, or sort values) | $O(Ms)$ sort per change, or per step | None | No, with a stable sort | Changes every step (MoE, PIC), or kernels without in-place updates |

### Local Repair on the GPU

Repair has two stages: find the **dirty set** $\mathcal{D}$, then color it. Since kept items keep their colors and only dirty items choose new ones, the dirty set only has to hold inserted items and items whose targets changed; adding their neighbors lets repair also pull colors back down, at more cost. Coloring the dirty set in parallel must not depend on thread timing, or the schedule (and so the bits) would vary run to run. A Jones-Plassmann-style round restricted to $\mathcal{D}$ does that: an item colors itself only once every conflicting dirty item with higher priority has a color.

```cuda
// One repair round. color[] holds -1 for dirty, uncolored items.
// nbr_ptr/nbr: CSR of the conflict graph after the change.
__device__ __forceinline__ unsigned prio(int i) {          // fixed hash: same every run
  unsigned x = (unsigned)i * 2654435761u; return x ^ (x >> 16);
}
__device__ __forceinline__ bool before(int j, int i) {     // total order: hash, then ID
  unsigned pj = prio(j), pi = prio(i);
  return pj > pi || (pj == pi && j < i);
}

__global__ void repair_round(const int* dirty, int ndirty,
                             const int* nbr_ptr, const int* nbr,
                             volatile int* color, int* remaining) {
  int k = blockIdx.x * blockDim.x + threadIdx.x;
  if (k >= ndirty) return;
  int i = dirty[k];
  if (color[i] >= 0) return;                               // colored in an earlier round
  unsigned long long forbid = 0;
  for (int p = nbr_ptr[i]; p < nbr_ptr[i + 1]; ++p) {
    int j = nbr[p], cj = color[j];
    if (cj < 0) { if (before(j, i)) return; else continue; } // wait for higher priority
    if (cj < 64) forbid |= 1ull << cj;
  }
  color[i] = __ffsll(~forbid) - 1;                         // smallest free color
  atomicSub(remaining, 1);
}
```

Line by line:

- `prio` is a fixed integer hash, so priorities are random-looking (short dependency chains, as Luby's argument wants) but identical on every run. `before` breaks hash ties by ID, giving a total order.
- The kernel runs over the dirty list only; clean items keep their colors and are just read.
- For each conflicting neighbor: an uncolored neighbor that comes first means "not my turn yet", so the thread returns and retries next round. An uncolored neighbor that comes later is ignored, because it will wait for us.
- `forbid` is a 64-bit mask of neighbor colors; `__ffsll(~forbid) - 1` finds the lowest clear bit, the smallest free color, in one instruction ([[Warp Divergence and Warp-Level Primitives]]). The sketch assumes fewer than 64 colors.
- `volatile` makes each read go to memory, so a neighbor colored earlier in this same round can be seen. If a thread sees a stale $-1$ from a higher-priority neighbor, it only waits one extra round; it never takes a wrong color.
- The host launches rounds until `remaining` reaches 0.

Why it is deterministic: when item $i$ finally colors, every higher-priority conflicting item already has its final color and every lower-priority dirty item is still uncolored. So $i$'s color equals what a sequential first-fit in priority order would give, whatever the timing (this note's argument, the same one behind deterministic Jones-Plassmann coloring such as ECL-GC in [[Parallel Graph Coloring, MIS and Matching on GPUs]]). Speculative repair, which colors everything at once and fixes conflicts afterwards, is faster per round but its result depends on which thread read first. LVCU is speculative with an ID tie-break: dirty endpoints pick the lowest color in a 32-bit "partial saturation" set and conflicts are resolved "by choosing and recoloring the vertex with larger ID", repeated until none remain ([Khanda et al.](https://par.nsf.gov/servlets/purl/10451238)). Its colors matched or beat Kokkos from scratch on the tested graphs (for example 102 versus 124 to 126 colors on one 5-million-edge-change case).

### The Hidden Cost - Per-Color Lists

A scatter kernel does not run "all items of color $c$" by scanning colors; it reads a list of item IDs per color (or a round table `sched[r][lane]`). Those lists are a **sort of all items by color**. Changing the color of a few thousand items moves them between lists, and rebuilding the lists is a full counting sort over $M$ items, the same order of work as a fresh greedy pass (this note's reasoning).

Two ways out:

- **Block-local lists.** OP2-style hierarchical plans already split the mesh into blocks with a block coloring and per-block thread colors ([Sulyok et al.](https://arxiv.org/pdf/1802.03749)). A refinement only touches the blocks that contain changed items and their neighbors; rebuild those blocks' thread colors and lists, and repair the block coloring for the few blocks whose shared targets changed.
- **Slack.** Keep per-color lists with spare capacity (like a [[Packed Memory Arrays on GPUs|packed memory array]]), so a recolored item is a remove and an insert. This trades memory and some idle lanes for cheap updates.

Order inside a list matters too. If lists are rebuilt with atomics (each thread grabs the next slot in its color's list), the order of items within a color is timing-dependent. That is harmless for a pure colored scatter, because items of one color write disjoint targets. It is not harmless for a **gather** list, where the order inside a target's list is the order of additions.

### Structured Refinement - Colors by Formula

When refinement is regular, the child's color can be computed from the parent's, with no search. Giuliani and Krivodonova color the faces of a triangle mesh with the minimum 3 colors; after splitting triangles into four, with neighbors at most one level apart, they use 6 colors, which they argue is the minimum because a coarse element can have six refined neighbors, and give each child face its color by a closed-form modular mapping from the parent face's color; "adaptive coloring is a simple mapping from the original coloring, which can be done quickly and in parallel" ([arXiv 1601.07613](https://arxiv.org/pdf/1601.07613)). Coarsening restores the parent's colors.

The idea extends in principle to octree AMR of hexahedra, starting from the [[Deterministic Scatter-Adds by Conflict-Free Scheduling#Worked Example - A Structured Hex Mesh|parity coloring]] of the parent note (color by the parity of integer coordinates on each level, plus a level bit). Hanging nodes complicate it: when a fine element's contributions are passed through constraints onto the coarse neighbor's nodes, two same-parity fine elements two cells apart can reach the same coarse node, so elements next to a level change need a rule on the coarse grid's parity instead (this note's reasoning; this run found no published octree formula). Colors by formula are history-free, which makes restart reproducibility automatic.

### Sort the Pattern, Not the Values

The sort fallback has two very different forms:

- **Sort values every step.** Write a (target, value) record per contribution, radix-sort by target, reduce each segment in a fixed order. This is what NVIDIA Warp's deterministic mode and the framework ops do (see the parent note). Its cost repeats every step.
- **Sort the pattern once per change.** Build the transpose index, for each target the list of contributing (item, slot) pairs, with a counting sort, then run an owner-computes gather every step. MFEM's `ElementRestriction` does exactly this: the constructor counts "how many local nodes point to its global dof", prefix-sums the counts into offsets, and fills `indices[offsets[gid]++]`; the transpose then runs one thread per global DoF summing `d_offsets[i]` to `d_offsets[i+1]` in list order, with no atomics ([MFEM 4.9 source](https://docs.mfem.org/4.9/restriction_8cpp_source.html)).

The second form is a schedule too: it is a coloring of contributions by their rank within the target, and the critical path is still $\Delta$ (the parent note's floor). Its update after a refinement is a counting sort of $Ms$ integers, cheap and history-free *if* the fill is stable. MFEM fills sequentially on the host; a GPU fill with `atomicAdd` slot grabbing would make the list order, and so the sum order, timing-dependent. A GPU build should instead sort (target, item, slot) keys with a stable radix sort ([[Sorting and Hashing on GPUs]]).

The gather cannot replace coloring when the kernel reads and rewrites targets in place, as the parent note explains for OP2's `OP_RW` access.

Molecular dynamics shows the same split. With the KOKKOS package on GPUs, LAMMPS defaults to "full" neighbor lists with Newton's third law off, because "full neighbor lists avoid the need for duplication or atomic operations", at the price of computing each pair twice; "For CUDA and half neighbor lists, the KOKKOS package always uses atomic operations" ([LAMMPS docs](https://docs.lammps.org/Speed_kokkos.html)). The full list is a gather that is rebuilt with every neighbor-list rebuild, so no coloring ever has to be maintained.

### MoE Routing - The Coloring Comes Free

MoE combine sums, for each token, the outputs of its top-$k$ experts weighted by the gate. Viewed as a scatter, the items are the $k \cdot T$ token copies and the targets are the $T$ token rows. Every target has exactly $k$ contributions, so $\Delta = k$ and the floor is $k$ rounds. The slot index $j \in [0, k)$, which expert of the token's top-$k$ list a copy came from, is already a proper coloring with exactly $k$ colors: in round $j$, each token row receives its $j$-th copy and nothing else (this note's reasoning). So per-step rerouting needs no recoloring at all. The combine can be written as a gather with the permutation map the dispatch already built:

```cuda
// out[t] = sum_j gate[t][j] * y[pos[t][j]], j in fixed order 0..k-1
int t = blockIdx.x;                              // one block per token row
for (int d = threadIdx.x; d < hidden; d += blockDim.x) {
  float acc = 0.f;
  for (int j = 0; j < K; ++j)                    // fixed slot order: same bits every run
    acc += gate[t * K + j] * y[(size_t)pos[t * K + j] * hidden + d];
  out[(size_t)t * hidden + d] = acc;
}
```

- `pos[t*K + j]` is where token `t`'s $j$-th copy landed in the expert-sorted buffer; dispatch computed it when it permuted tokens by expert ([[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]]).
- The inner loop adds the $k$ copies in slot order, so the result does not depend on which expert finished first.
- Every block does the same $k$ loads per element, so there is no hub problem on this side.

Megatron's default unpermute uses `scatter_add_`, which its catalog labels "(atomic accumulation)"; the deterministic path replaces it with `index_add_`, "deterministic under torch deterministic algorithms and CUDA-graph safe" ([Megatron op catalog](https://docs.nvidia.com/megatron-core/developer-guide/nightly/developer/determinism/op-catalog.html)). The hard MoE-adjacent scatters are elsewhere: embedding gradients into vocabulary rows (power-law hubs, new pattern every step; Megatron replaces the atomic `F.embedding` backward with direct indexing) and the expert weight gradients, which are GEMMs ([[Deterministic and Batch-Invariant Kernels]]).

### Worked Example - Refining 1 Percent of a Hex Mesh

Take $M = 10^6$ linear hexahedra ($s = 8$ nodes each), regridded every $k = 20$ steps, on an H100 SXM with about 3.35 TB/s of HBM bandwidth ([NVIDIA H100](https://www.nvidia.com/en-us/data-center/h100/)). All traffic numbers below are this note's estimates from bytes moved, not measurements.

**Option A, sort values every step.** $Ms = 8 \times 10^6$ records of a 4-byte node ID and an 8-byte value, 96 MB. Node IDs up to about $10^6$ need 20 bits, so a radix sort with 8-bit digits takes 3 passes, each reading and writing the records:

$$
96 + 3 \times (2 \times 96) + 96 \;\approx\; 770 \text{ MB per step}
\;\Rightarrow\; \frac{0.77\ \text{GB}}{3.35\ \text{TB/s}} \approx 0.23\ \text{ms}
$$

*In words: writing the records, three sort passes and the reduction move about 770 MB, which takes at least 0.23 ms at full bandwidth.* For scale, Onesweep sorts 256M random 32-bit keys at 29.4 GKey/s on an A100 ([Adinets & Merrill](https://arxiv.org/abs/2206.01784v1)); key-value sorts with 8-byte values move more bytes per key.

**Option B, colored in-place scatter with an occasional rebuild.** The scatter reads and writes the touched node values: $8 \times 10^6 \times 8\ \text{B} \times 2 \approx 128$ MB, about 0.04 ms at full bandwidth (no reuse assumed, the worst case for global colors). A full rebuild at regrid costs a few coloring passes over the conflict graph plus a list rebuild, comparable to one Option A step or a few; spread over $k = 20$ steps it adds roughly 0.01 to 0.05 ms per step.

**Option C, local repair.** Refining 1% of elements creates $8 \times 10^4$ children and dirties perhaps $10^5$ items with their neighbors. Coloring them is about a tenth of a full pass. But with global per-color lists the list rebuild is still a pass over all $10^6$ items, so the saving over Option B is small. With 4,096-element blocks there are about 244 blocks; if the refinement is clustered near one front, the dirty items fall in a handful of blocks and their neighbors, and only those blocks' lists are rebuilt.

| Option | Per-step cost (estimate) | History-free? |
|---|---|---|
| A: sort values | ≈0.23 ms + launches | Yes (stable sort) |
| B: colored scatter, full rebuild every 20 steps | ≈0.04 ms + 0.01 to 0.05 ms amortized | Yes, with a deterministic coloring |
| C: colored scatter, block-local repair | ≈0.04 ms + small amortized | No, unless the schedule is saved or periodically rebuilt |

The lesson: at a regrid every 20 steps, any schedule beats re-sorting values every step by several times in bytes moved, and repair only helps over a full rebuild if the lists are kept per block.

### Choosing a Strategy

```mermaid
flowchart TD
    A[Scatter pattern changed] --> B{Changes every step?}
    B -->|yes| C{Fixed fan-in per target, like top-k combine?}
    C -->|yes| D[Use the slot index as the color: fixed-order gather]
    C -->|no| E[Sort values by target each step, or gather with duplicated compute]
    B -->|no| F{Kernel updates targets in place?}
    F -->|no| G[Rebuild transpose list with a stable counting sort, then gather]
    F -->|yes| H{Refinement regular, e.g. split into 4 or 8 with level balance?}
    H -->|yes| I[Colors by formula from parent color and level]
    H -->|no| J{Change touches a small fraction and lists are per block?}
    J -->|yes| K[Deterministic local repair of dirty items and touched blocks]
    J -->|no| L[Full deterministic recolor on the GPU]
    K --> M{Must match a restarted run bit for bit?}
    M -->|yes| N[Save the schedule in the checkpoint, or rebuild from scratch at restart and at fixed intervals]
    M -->|no| O[Keep repairing; rebuild when color count drifts up]
```

## ***Where It Is Now***
---
*As of December 2026, dynamic coloring is a solved problem in theory with no production GPU library, and practitioners avoid it: structured codes compute colors, FEM libraries rebuild gathers, and ML frameworks sort.*

- **Theory (Dec 2025 to Nov 2026).** $(\Delta+1)$ vertex coloring in $O(1)$ expected update time with a parallel batch version ([Ghaffari & Koo](https://arxiv.org/html/2512.09218v1)), parallel batch-dynamic $O(\log \Delta)$ ([Hutton & Melrod](https://arxiv.org/html/2512.08742v1)) and constant-time $(1+\epsilon)\Delta$ edge coloring ([Ghaffari & Peng](https://arxiv.org/pdf/2611.06611)). None report a GPU implementation.
- **GPU repair.** LVCU (2022) remains the clearest GPU result for coloring repair: "up to 20X faster" than Kokkos from scratch on single GPUs with comparable or fewer colors, and updates in "within 160 milliseconds" on 8 GPUs for graphs with over 130 million vertices ([Khanda et al.](https://par.nsf.gov/servlets/purl/10451238)). The closest 2026 work maintains an MIS rather than a coloring, and wins only for small batches (DMG-MIS, in [[Parallel Graph Coloring, MIS and Matching on GPUs]]). The general pattern, incremental wins for small batches and loses to rebuild for large ones, matches what [[Dynamic and Streaming Graphs on GPUs]] reports for other problems.
- **Mesh and particle codes.** MFEM's GPU transpose is a gather over offsets rebuilt with the space ([source](https://docs.mfem.org/4.9/restriction_8cpp_source.html)); WarpX deposits with global atomics and re-sorts particles every 4 steps by default for locality, noting that "we only need an approximate ordering" ([Myers et al.](https://arxiv.org/pdf/2101.12149)), which is fine for speed but not for bitwise determinism; LAMMPS KOKKOS defaults to full neighbor lists on GPUs ([docs](https://docs.lammps.org/Speed_kokkos.html)).
- **ML training.** Deterministic paths cost "roughly 15% of step time" in Megatron, "approximately four percent on a large dense model to approximately 17% on a hybrid MoE model", and "Models that rely heavily on Mixture of Experts (MoE) pay more" ([Megatron op catalog](https://docs.nvidia.com/megatron-core/developer-guide/nightly/developer/determinism/op-catalog.html)).
- **Gap.** This run found no published measurement of incremental recoloring of scatter schedules under AMR on GPUs, and no GPU library that offers dynamic coloring as an API.

## ***Trade-offs & Open Problems***
---
*Repair saves coloring work but adds history, color drift and list maintenance; rebuilds are simple and history-free; sorting is general but pays every step. The open questions are about where the crossovers lie on real AMR runs and how to make repair history-free.*

| Choice | Gains | Costs |
|---|---|---|
| Local repair | Work proportional to the change | History-dependent schedule; color drift; global lists still rebuilt unless blocked |
| Full recolor | Fresh, few colors; history-free if deterministic | Pass over the whole conflict graph per change |
| Colors by formula | $O(1)$, parallel, history-free | Only for regular refinement; more colors than a fitted coloring (6 vs 3 for triangles) |
| Rebuild transpose and gather | History-free, no colors, no in-kernel barriers | Memory for the index; no in-place read-modify-write; critical path still $\Delta$ |
| Sort values every step | Works for any pattern | Several times the bytes of a colored scatter per step |
| Slot index as color (MoE combine) | Free, optimal $k$ rounds | Only when fan-in per target is fixed |

Open problems:

- **History-free repair.** A canonical coloring (one that depends only on the current pattern, such as first-fit in a fixed global order) cannot generally be repaired locally: one change can cascade through the priority order. How far cascades go on real AMR meshes is unmeasured.
- **When to rebuild.** Repair lets colors drift upward. A policy that rebuilds when colors exceed a threshold, or at fixed intervals so that restarts line up, has not been studied for scatter schedules.
- **Lane-capped repair.** Theory treats colors as unbounded sets; a warp-round schedule caps each color at $W$ items. Repair with capacity limits is a bin-packing variant without published GPU work that this run found; [[Lane-Capped Coloring and Round Packing]] sketches a one-hop eviction repair and the bounds it works against.
- **Hubs that move.** Embedding rows and popular experts change every step; splitting hubs ([[Deterministic Scatter-Adds by Conflict-Free Scheduling#Worked Example - Hub Species in a Reaction Mechanism|parent note]]) needs per-step hub detection, which is itself a histogram ([[GPU Histogram and Scatter-Add Kernels]]).
- **Distributed meshes.** Repair across partitions needs halo color exchange and must stay partition-independent for cross-configuration reproducibility, the problem OP2 solved for static meshes ([Siklósi et al.](https://wrap.warwick.ac.uk/182345/7/WRAP-enabling-Bitwise-reproducibility-unstructured-computational-motif-2024.pdf); [[Partition-Independent Determinism for Unstructured Meshes]]).

## ***Resources***
---
*The LVCU paper is the only GPU coloring-repair study with numbers; the Giuliani paper is the clearest AMR-specific treatment; MFEM's source shows the gather route in production code.*

- [Khanda, Bhowmick, Liang & Das, Parallel Vertex Color Update on Large Dynamic Networks (HiPC 2022)](https://par.nsf.gov/servlets/purl/10451238): LVCU, single- and multi-GPU coloring repair against Kokkos from scratch.
- [Giuliani & Krivodonova, Edge coloring in unstructured CFD codes (arXiv 1601.07613)](https://arxiv.org/pdf/1601.07613): minimal face colorings for GPU DG solvers and a formula for adaptive meshes.
- [Bhattacharya, Chakrabarty, Henzinger & Nanongkai, Dynamic Algorithms for Graph Coloring (arXiv 1711.04355)](https://arxiv.org/abs/1711.04355v1): $O(\log\Delta)$ amortized dynamic $(\Delta+1)$-coloring.
- [Ghaffari & Koo, Dynamic Graph Coloring: Sequential, Parallel, and Distributed (Dec 2025)](https://arxiv.org/html/2512.09218v1): $O(1)$ updates and batch-parallel version.
- [Hutton & Melrod, Parallel Batch Dynamic Vertex Coloring in O(log Δ) Amortized Update Time](https://arxiv.org/html/2512.08742v1).
- [Bhattacharya, Costa, Panski & Solomon, Nibbling at Long Cycles: Dynamic (and Static) Edge Coloring in Optimal Time](https://arxiv.org/pdf/2311.03267): survey of dynamic edge-coloring bounds.
- [Ghaffari & Peng, Constant-Time Dynamic Edge Coloring, via Dynamic Splitting and LLL (Nov 2026)](https://arxiv.org/pdf/2611.06611).
- [MFEM 4.9 restriction.cpp](https://docs.mfem.org/4.9/restriction_8cpp_source.html): offsets/indices construction and the per-DoF gather transpose.
- [Megatron Core determinism op catalog](https://docs.nvidia.com/megatron-core/developer-guide/nightly/developer/determinism/op-catalog.html): MoE unpermute and embedding replacements, with cost.
- [Myers et al., Porting WarpX to GPU-accelerated platforms](https://arxiv.org/pdf/2101.12149): atomics for deposition and periodic particle sorting.
- [LAMMPS KOKKOS package docs](https://docs.lammps.org/Speed_kokkos.html): full vs half neighbor lists on GPUs.
- [Adinets & Merrill, Onesweep (arXiv 2206.01784)](https://arxiv.org/abs/2206.01784v1): GPU radix sort throughput for the sort fallback.
- [Siklósi, Mudalige & Reguly 2024](https://wrap.warwick.ac.uk/182345/7/WRAP-enabling-Bitwise-reproducibility-unstructured-computational-motif-2024.pdf) and [Sulyok et al.](https://arxiv.org/pdf/1802.03749): partition-independent and hierarchical coloring.
- [Ljungkvist, Matrix-Free Finite-Element Operator Application on GPUs (Euro-Par 2014 workshops)](https://rd.springer.com/content/pdf/10.1007/978-3-319-14313-2_38.pdf): atomics vs coloring on uniform meshes.

## ***Related Notes***
---
*The parent note explains why schedules give fixed bits; the coloring and dynamic-graph notes give the algorithms; the MoE, sorting and reduction notes cover the routes that avoid recoloring altogether.*

- [[Deterministic Scatter-Adds by Conflict-Free Scheduling]] — The static schedule this note keeps valid.
- [[Parallel Graph Coloring, MIS and Matching on GPUs]] — Full recoloring algorithms, Jones-Plassmann priorities, DMG-MIS.
- [[Dynamic and Streaming Graphs on GPUs]] — Incremental vs rebuild crossovers for other graph problems.
- [[Treelet Restructuring and Partial BVH Repair on GPUs]] — The same patch-or-rebuild question for search trees.
- [[Deterministic and Batch-Invariant Kernels]] — Why bits must match run to run.
- [[Reproducible Floating-Point Summation]] — Order-free accumulators that make schedules unnecessary.
- [[Segmented Reductions and Sorts on GPUs]] — The sort-then-reduce fallback.
- [[Sorting and Hashing on GPUs]] — Radix sort for transpose rebuilds.
- [[Parallel Reduction and Scan]] — Prefix sums behind counting sorts and list rebuilds.
- [[Fused MoE Kernels - Dispatch, Expert GEMM and Combine]] — Where the top-$k$ permutation comes from.
- [[Mixture of Experts]] — Routing that changes every step.
- [[Expert Parallelism and MoE Serving]] — Dispatch and combine across GPUs.
- [[Packed Memory Arrays on GPUs]] — Slack-based lists that make moves cheap.
- [[Work Stealing and Dynamic Load Balancing]] — Uneven rounds after changes.
- [[Warp Divergence and Warp-Level Primitives]] — `__ffsll` and bit masks for first-fit.
- [[CUDA Memory Model and Atomics]] — Why `volatile` reads and atomic slot grabs behave as they do.
- [[Checkpointing]] — Saving schedules so restarts give the same bits.
- [[GPU Histogram and Scatter-Add Kernels]] — Planned: atomics, privatization and hub detection.
- [[Adaptive Mesh Refinement Frameworks on GPUs]] — Planned: block-structured and octree AMR on GPUs.
- [[Partition-Independent Determinism for Unstructured Meshes]] — Planned: OP2-style ordering across process counts.
- [[Lane-Capped Coloring and Round Packing]] — Rounds capped at $W$ items: bounds, wrap-around and repair under the cap.
- [[Colored Gauss-Seidel in GPU Physics Solvers]] — Physics solvers whose contact graphs change every step: keep, recolor or overflow.
- [[Augmented Lagrangian Rigid-Body Solvers on GPUs]] — AVBD runs an incremental greedy recoloring of the body-contact graph every step.
- [[GPU Rigid-Body Contact Manifolds and Persistence]] — New and broken contact lists, the input for local recoloring in physics.
- [[Vector Atomics and Multi-Float Reductions]] — A cheaper atomic scatter, for patterns that change too often to color.
