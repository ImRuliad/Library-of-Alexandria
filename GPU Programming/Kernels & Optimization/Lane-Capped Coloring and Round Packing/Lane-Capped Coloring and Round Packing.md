---
tags:
  - gpu-programming
  - kernels-and-optimization
  - graph-coloring
  - equitable-coloring
  - bin-packing
  - scheduling
  - determinism
  - scatter-add
  - load-balancing
aliases:
  - Bounded Coloring for Warp Rounds
  - Capacitated Coloring
  - Equitable Coloring on GPUs
  - Packing Warp Rounds
status: complete
sources:
  - https://en.wikipedia.org/wiki/Equitable_coloring
  - https://kostochk.web.illinois.edu/docs/2012/comb10kms.pdf
  - https://arxiv.org/pdf/2608.02910
  - https://ftp.math.utah.edu/pub/tex/bib/idx/tcs1995/162/2/225-243.html
  - https://archive.dimacs.rutgers.edu/TechnicalReports/abstracts/1998/98-08.html
  - https://ideas.repec.org/a/spr/jcomop/v3y1999i4d10.1023_a1009871302966.html
  - https://arxiv.org/pdf/2011.04273
  - https://arxiv.org/pdf/1710.03836
  - https://www.numdam.org/item/M2AN_1971__5_3_3_0/
  - https://eprints.soton.ac.uk/145495/1/Scheduling50YearsE-Print.pdf
  - https://eecs.wsu.edu/~ananth/papers/Lu_TPDS16.pdf
  - https://nvidia.github.io/warp/v1.20/api_reference/_generated/warp.utils.graph_coloring_balance.html
  - https://nvidia.github.io/warp/api_reference/_generated/warp.utils.GraphColoringAlgorithm.html
  - https://nvidia.github.io/warp/api_reference/_generated/warp.utils.graph_coloring_get_groups.html
  - https://github.com/NVIDIA/warp/issues/1964
  - https://arxiv.org/pdf/2403.06321
  - https://arxiv.org/pdf/1908.00741
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Problems with One Shape|Three Problems with One Shape]]
    - [[#Bounds - What the Lanes and the Conflicts Each Force|Bounds: What the Lanes and the Conflicts Each Force]]
    - [[#When the Cap Binds|When the Cap Binds]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#One Target per Item - The Wrap-Around Rule|One Target per Item: The Wrap-Around Rule]]
    - [[#Two Targets per Item - Balanced Edge Colorings|Two Targets per Item: Balanced Edge Colorings]]
    - [[#General Items - Capped First-Fit and Its Order|General Items: Capped First-Fit and Its Order]]
    - [[#Repair Under a Cap - One-Hop Eviction|Repair Under a Cap: One-Hop Eviction]]
    - [[#Global Colors - Balance Instead of a Cap|Global Colors: Balance Instead of a Cap]]
    - [[#Padding to the Lane Width|Padding to the Lane Width]]
    - [[#Weighted Items - Rounds Cost Their Slowest Lane|Weighted Items: Rounds Cost Their Slowest Lane]]
    - [[#Worked Examples - Three Schedules|Worked Examples: Three Schedules]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A warp-round schedule is a coloring in which no color may hold more than W items. That one cap turns coloring into bin packing with conflicts; it is NP-hard in general, but the cases GPUs meet most often (one or two targets per item) have exact, simple, deterministic answers.*

- **The setting.** [[Deterministic Scatter-Adds by Conflict-Free Scheduling]] runs a scatter in rounds: no two items in a round share a target, and a round holds at most $W$ items (32 for a warp). That is a vertex coloring of the conflict graph with every color class capped at $W$. Theory calls it **bounded coloring** or **mutual exclusion scheduling** ([Baker & Coffman, TCS 1996](https://ftp.math.utah.edu/pub/tex/bib/idx/tcs1995/162/2/225-243.html)); seen as rounds-are-bins, it is **bin packing with conflicts** with unit-size items.
- **The floor.** Rounds $R \ge \max(\Delta, \lceil M/W \rceil)$: the busiest target needs one round per contribution, and $M$ items need $\lceil M/W\rceil$ rounds of $W$ lanes.
- **Equitable coloring closes the gap to within one.** The Hajnal-Szemerédi theorem (1970) says a graph of maximum degree $D$ has an equitable coloring, class sizes differing by at most one, with $D+1$ colors ([Equitable coloring](https://en.wikipedia.org/wiki/Equitable_coloring)). Applied with enough colors, it gives $R \le \max(D + 1, \lceil M/W \rceil)$, where greedy capped first-fit only guarantees $D + \lceil M/W \rceil$ (this note's derivation). An $O(Dn^2)$ algorithm exists ([Kierstead, Kostochka, Mydlarz & Szemerédi, 2010](https://kostochk.web.illinois.edu/docs/2012/comb10kms.pdf)), too slow for big meshes but fine for warp-sized schedules.
- **Exact special cases.** One target per item (histograms, `index_add`, MoE combine): McNaughton's 1959 wrap-around rule ([Potts & Strusevich](https://eprints.soton.ac.uk/145495/1/Scheduling50YearsE-Print.pdf)) hits the floor exactly, in one parallel pass after a sort. Two targets per item on a bipartite target graph: de Werra's balanced edge colorings hit it too ([Bahmanian & Rodger](https://arxiv.org/pdf/1710.03836)).
- **General case.** Deciding it is NP-complete even on permutation graphs with cap $m \ge 6$ ([Jansen, DIMACS TR 98-08](https://archive.dimacs.rutgers.edu/TechnicalReports/abstracts/1998/98-08.html)). In practice: capped first-fit in a good order, then local moves.
- **Global colors want balance, not a cap.** When each color is a whole launch, tiny colors waste launches and leave the GPU idle. Balancing a greedy coloring halved community-detection time on one graph in [Lu et al. (TPDS 2017)](https://eecs.wsu.edu/~ananth/papers/Lu_TPDS16.pdf), and NVIDIA Warp ships `graph_coloring_balance` ([docs](https://nvidia.github.io/warp/v1.20/api_reference/_generated/warp.utils.graph_coloring_balance.html)). No GPU-parallel equitable or capped coloring code was found by this run (Dec 2026).

## ***The Problem***
---
*A coloring algorithm minimizes colors and ignores how many items each color gets. On a GPU, the size of each color is the parallel width of a step, so skewed sizes either overflow the lanes or leave them idle.*

Ordinary GPU coloring ([[Parallel Graph Coloring, MIS and Matching on GPUs]]) counts colors. Greedy colorings are badly skewed: the first colors are huge and a long tail of colors holds a handful of items each. Lu et al. measured a relative standard deviation of color sizes of 1,885% for first-fit on the uk-2002 web graph (943 colors) and noted that "the smaller classes limit the degree of parallelism during those steps" ([Lu et al.](https://eecs.wsu.edu/~ananth/papers/Lu_TPDS16.pdf)).

That skew hurts in two different ways, depending on what a color becomes on the GPU:

| A color becomes | Constraint | What goes wrong | Fix |
|---|---|---|---|
| One round inside a warp or block (warp rounds, block-local schedules) | At most $W$ items, a hard cap | A big color does not fit; it must spill into extra rounds, which a plain coloring never planned for | Capped coloring (this note) |
| One kernel launch over the whole GPU (global colors) | No cap, but a fixed cost per launch | Tail colors with a few hundred items pay a full launch and a barrier for almost no work | Balanced or equitable coloring |
| One SIMD segment of a vectorized solver | Size a multiple of the vector width | Ragged segments leave vector lanes empty | Padding or reordering (HBMC) |

The question this note answers: given a conflict pattern, how do we build rounds that respect a lane cap, use as few rounds as the bounds allow, stay deterministic, and survive small changes to the pattern ([[Incremental Recoloring for Changing Scatter Patterns]])?

## ***Foundations***
---
*Capped coloring sits where three old problems meet: graph coloring, equitable coloring and bin packing. Two lower bounds, one from conflicts and one from lanes, frame every schedule, and the cap only matters when the lane bound is the larger one.*

### Three Problems with One Shape

Keep the parent note's notation. $M$ items each write up to $s$ targets; $d_t$ items touch target $t$ and $\Delta = \max_t d_t$; two items **conflict** when they share a target, forming the conflict graph $G_c$ with maximum degree $D \le s(\Delta - 1)$. A schedule assigns each item a round $r(i)$.

- **Bounded coloring / mutual exclusion scheduling.** "Given an undirected graph $G$ and a fixed constant $m$, the problem is to find a minimum coloring of $G$ such that each color is used at most $m$ times" ([Jansen, DIMACS TR 98-08](https://archive.dimacs.rutgers.edu/TechnicalReports/abstracts/1998/98-08.html)). With $m = W$, this is exactly the warp-round problem.
- **Equitable coloring.** A proper coloring whose color classes "differ in size by at most one" ([Equitable coloring](https://en.wikipedia.org/wiki/Equitable_coloring)). An equitable $k$-coloring of $M$ items has every class at most $\lceil M/k \rceil$, so it is a capped coloring for any $W \ge \lceil M/k \rceil$.
- **Bin packing with conflicts.** Items with sizes go into unit bins, and conflicting items may not share a bin. Rounds are bins of capacity $W$ and every item has size 1 (or size $1/W$ in unit bins). For general conflict graphs the problem "cannot be approximated within factor $N^{1-\varepsilon}$", while the clique-graph case (groups) now has an asymptotic approximation scheme ([Doron-Arad, Kulik & Shachnai](https://arxiv.org/pdf/2011.04273)). With unit sizes, clique conflicts are easy, as shown below.

### Bounds - What the Lanes and the Conflicts Each Force

Lower bound. Items at one target form a clique, so they need distinct rounds; the lanes force the second term:

$$
R \;\ge\; \max\!\left(\chi(G_c),\; \left\lceil \tfrac{M}{W} \right\rceil\right) \;\ge\; \max\!\left(\Delta,\; \left\lceil \tfrac{M}{W} \right\rceil\right)
$$

*In words: you need at least as many rounds as the conflict graph needs colors, and at least enough rounds to give every item a lane.*

Upper bound from greedy. Capped first-fit puts each item in the first round with no conflict and a free lane. An item is pushed past at most $D$ rounds by its conflicting neighbors and at most $\lfloor (M-1)/W \rfloor$ rounds that are already full, so (the parent note's bound, written with $D$)

$$
R_{\text{greedy}} \;\le\; D + \left\lceil \tfrac{M}{W} \right\rceil
$$

*In words: conflicts and full rounds add up, so greedy can need the sum of the two pressures.*

Upper bound from equitable coloring. Take $k = \max(D+1, \lceil M/W \rceil)$. The graph's maximum degree is at most $k - 1$, so Hajnal-Szemerédi gives an equitable $k$-coloring. Every class then has at most $\lceil M/k \rceil \le W$ items, because $k \ge M/W$ (this note's derivation):

$$
R_{\text{equitable}} \;\le\; \max\!\left(D + 1,\; \left\lceil \tfrac{M}{W} \right\rceil\right)
$$

*In words: some schedule needs only the larger of the two pressures, not their sum.* Kierstead, Kostochka, Mydlarz and Szemerédi find such a coloring "in $O(rn^2)$ time" for maximum degree at most $r$ ([Combinatorica 2010](https://kostochk.web.illinois.edu/docs/2012/comb10kms.pdf)). Their algorithm adds vertices one at a time and restores balance by shifting vertices along paths in an auxiliary digraph of color classes, where an arc from class $U$ to class $V$ means some vertex of $U$ has no neighbor in $V$ and so could move there. That move is the same one used for capped repair [[#Repair Under a Cap - One-Hop Eviction|below]].

### When the Cap Binds

The cap matters only when the lane term is the larger one. Compare $\lceil M/W \rceil$ with the number of colors the conflicts alone would need:

| Regime | Example | What sets $R$ | Tool |
|---|---|---|---|
| Lanes dominate: $\lceil M/W\rceil \gg \chi(G_c)$ | 4,096 histogram contributions in one block, max fan-in 40 | $\lceil M/W \rceil$ | Equitable coloring, wrap-around, balanced edge coloring |
| Conflicts dominate: $\chi(G_c) \gg \lceil M/W\rceil$ | A 325-reaction mechanism in one warp with hub species | Hubs, $\Delta$ and $D$ | Ordinary coloring, LDF order, hub splitting (parent note) |
| Comparable | Most mesh tiles per block | Both | Capped first-fit plus local moves |

In the second regime every color already holds fewer than $W$ items, so a lane cap changes nothing and balance does not help either: inside one warp, a round costs the same whether it has 3 busy lanes or 32. Within a warp only the **number** of rounds matters; across a grid the **sizes** matter (see [[#Global Colors - Balance Instead of a Cap|global colors]]).

## ***How We Got Here***
---
*The pieces are old: wrap-around scheduling from 1959, equitable coloring from 1970, mutual exclusion scheduling from the 1990s. The GPU-facing work is recent and small: balanced coloring for parallel loops (2015), SIMD padding of color segments (2019), and a balancing utility in NVIDIA Warp.*

```mermaid
timeline
    title Capped and balanced colorings
    1959 : McNaughton wrap-around rule for preemptive machine scheduling
    1970 : Hajnal-Szemerédi theorem, equitable (Delta+1)-coloring always exists
    1971 : de Werra, balanced equitable edge colorings of bipartite graphs
    1973 : Meyer defines equitable coloring with a scheduling motivation
    1996-1999 : Mutual exclusion scheduling (Baker-Coffman) : NP-completeness and bin packing with conflicts (Jansen)
    2010 : O(r n^2) equitable coloring algorithm
    2015-2017 : Balanced coloring for parallel computing (Lu et al.)
    2019 : HBMC pads color segments to the SIMD width
    2020 : APTAS for bin packing with clique conflicts
    2024-2026 : Vertex Block Descent colors GPU solvers : Warp graph_coloring_balance : distributed near-equitable coloring
```

| Year | Development | Source |
|---|---|---|
| 1959 | McNaughton: lay all jobs end to end on one imaginary machine, "cut that schedule into at most m segments of length LB", one per machine; with preemption the optimal makespan equals $LB = \max\{\frac{1}{m}\sum_j p_j,\ \max_j p_j\}$ | [Potts & Strusevich, JORS 2009 survey](https://eprints.soton.ac.uk/145495/1/Scheduling50YearsE-Print.pdf) |
| 1964 / 1970 | Erdős conjectures, Hajnal and Szemerédi prove, that any graph of maximum degree $\Delta$ has an equitable $(\Delta+1)$-coloring | [Equitable coloring](https://en.wikipedia.org/wiki/Equitable_coloring) |
| 1971 | de Werra: "Every finite bipartite graph has a balanced, equitable and equalized $k$-edge-coloring for each $k$" (as restated by Bahmanian and Rodger) | [de Werra 1971](https://www.numdam.org/item/M2AN_1971__5_3_3_0/); [Bahmanian & Rodger 2017](https://arxiv.org/pdf/1710.03836) |
| 1973 | Meyer introduces equitable coloring; tasks as vertices, "an edge connects two tasks that should not be performed at the same time", equal time steps for load balance | [Equitable coloring](https://en.wikipedia.org/wiki/Equitable_coloring) |
| 1996 | Baker and Coffman, "Mutual exclusion scheduling", Theoretical Computer Science 162(2) | [TCS 1996 entry](https://ftp.math.utah.edu/pub/tex/bib/idx/tcs1995/162/2/225-243.html) |
| 1998 / 1999 | Jansen: mutual exclusion scheduling NP-complete for permutation graphs and every fixed $m \ge 6$; an asymptotic approximation scheme for bin packing with conflicts on $d$-inductive graphs (trees, grids, planar graphs) | [DIMACS TR 98-08](https://archive.dimacs.rutgers.edu/TechnicalReports/abstracts/1998/98-08.html); [J. Comb. Opt. 1999](https://ideas.repec.org/a/spr/jcomop/v3y1999i4d10.1023_a1009871302966.html) |
| 2010 | Equitable $(r+1)$-coloring in $O(rn^2)$ time | [Kierstead, Kostochka, Mydlarz & Szemerédi](https://kostochk.web.illinois.edu/docs/2012/comb10kms.pdf) |
| 2015 / 2017 | Balanced coloring heuristics (Greedy-LU, VFF, CLU, Sched-Rev, recoloring), parallel on Tilera and x86, applied to community detection | [Lu, Halappanavar, Chavarría-Miranda, Gebremedhin, Panyala & Kalyanaraman, TPDS 2017](https://eecs.wsu.edu/~ananth/papers/Lu_TPDS16.pdf) |
| 2019 | Hierarchical block multi-color ordering: color segments made "a multiple of $b_s w$" with "some dummy unknowns" so every SIMD lane works | [Iwashita, Li & Fukaya, arXiv 1908.00741](https://arxiv.org/pdf/1908.00741) |
| 2020 | APTAS for bin packing with clique-graph conflicts, improving the best ratio of 2 | [Doron-Arad, Kulik & Shachnai, arXiv 2011.04273](https://arxiv.org/pdf/2011.04273) |
| 2024 | Vertex Block Descent: GPU Gauss-Seidel over vertex colors, "only 8 colors for 3,891 vertices" against 76 for element coloring | [Chen et al., arXiv 2403.06321](https://arxiv.org/pdf/2403.06321) |
| 2026 | Warp's `graph_coloring_balance` gains a `max_iterations` bound after an infinite-loop bug; Isaac Lab had disabled balancing for Newton VBD as a workaround | [NVIDIA/warp issue 1964](https://github.com/NVIDIA/warp/issues/1964) |
| Aug 2026 | Distributed near-equitable coloring: trade-offs between palette size and class-size range in CONGEST and Congested Clique | [Nir & Peleg, arXiv 2608.02910](https://arxiv.org/pdf/2608.02910) |

## ***How It Works***
---
*Pick the method by how many targets each item writes. One target has an exact one-pass answer, two targets on a bipartite graph have an exact theorem, and the general case uses capped first-fit plus local moves. Global colors need balancing, vector units need padding.*

### One Target per Item - The Wrap-Around Rule

When each item writes one target (histogram bins, `index_add_`, MoE combine viewed as a scatter), the conflict graph is a union of cliques, one per target, and the floor $R^\ast = \max(\Delta, \lceil M/W\rceil)$ is always reachable. The construction is McNaughton's rule turned sideways (this note's adaptation):

1. Stably sort items by target, so each target's items sit next to each other ([[Segmented Reductions and Sorts on GPUs]]).
2. Walk the sorted list and deal positions round-robin across $R^\ast$ rounds: position $p$ goes to round $p \bmod R^\ast$, lane $\lfloor p / R^\ast \rfloor$.

Why it works: a target's $d_t \le R^\ast$ items occupy consecutive positions, so they land in $d_t$ distinct rounds. Each round gets at most $\lceil M/R^\ast \rceil \le W$ positions, so no round overflows.

```cuda
// perm: item IDs, stably sorted by target. R = max(max fan-in, ceil(M / W)).
// sched: R * W slots, pre-filled with -1 (idle lane).
__global__ void wrap_rounds(const int* perm, int M, int R, int W, int* sched) {
  int p = blockIdx.x * blockDim.x + threadIdx.x;
  if (p >= M) return;
  int r    = p % R;              // consecutive positions go to consecutive rounds
  int lane = p / R;              // how many times we have wrapped around
  sched[r * W + lane] = perm[p]; // lane < ceil(M/R) <= W, so it always fits
}
```

Line by line:

- `perm` comes from a stable radix sort of (target, item) keys, which also makes the result independent of thread timing ([[Sorting and Hashing on GPUs]]).
- `p % R` is the round. Because one target's items are contiguous and there are at most $R$ of them, their rounds are all different.
- `p / R` is the lane. Positions $r, r+R, r+2R, \dots$ share round $r$ and take lanes 0, 1, 2, ...; there are at most $\lceil M/R \rceil \le W$ of them.
- Every thread writes a distinct slot, so the kernel needs no atomics and no second pass.

Two properties come free. The schedule is a pure function of the current pattern, so it is history-free and restart-safe (the concern in [[Incremental Recoloring for Changing Scatter Patterns]]). And each target's additions happen in a fixed order, a rotation of the sorted order (an item that wraps past round $R-1$ lands in round 0 and is added first), so the bits are reproducible ([[Deterministic and Batch-Invariant Kernels]]).

When $\lceil M/W\rceil \ge \Delta$, rounds are full to within one item: utilization $U = M/(W R^\ast)$ is above $1 - 1/W$ apart from the last partial round. This is the same arithmetic that gives a merge-path or CSR-adaptive kernel its balance ([[Merge Path Partitioning]]).

### Two Targets per Item - Balanced Edge Colorings

Items that write two targets (mesh edges, pair interactions with Newton's third law) are edges of the target graph, and a schedule is an edge coloring. For a **bipartite** target graph, de Werra's theorem gives, for any $k$, an edge coloring that is "equalized" ("the number of edges colored with any two colors differs by at most one") and equitable at every vertex ([Bahmanian & Rodger](https://arxiv.org/pdf/1710.03836)). Take $k = \max(\Delta, \lceil M/W\rceil)$: at a vertex of degree at most $k$, equitable means each color appears at most once, so the coloring is proper, and equalized means every class has at most $\lceil M/k\rceil \le W$ edges (this note's derivation). The floor is reached exactly.

Structured quad and hex grids, and the vertex graphs of many FEM meshes on a 2-colorable lattice, are bipartite, which is why the parent note's quad grid needs only $\Delta = 4$ colors. For non-bipartite graphs, Vizing's $\Delta + 1$ plus the equitable bound above apply.

### General Items - Capped First-Fit and Its Order

For three or more targets per item the problem is NP-hard, so codes use the parent note's builder: first-fit with a "round full" check. Three heuristics matter in practice:

- **Order.** Place items that touch hubs first (largest-degree-first). The hard items get early, empty rounds; easy items fill gaps later.
- **Least-used instead of first-fit.** Lu et al.'s Greedy-LU assigns "the least used color among all currently available permissible colors" ([Lu et al.](https://eecs.wsu.edu/~ananth/papers/Lu_TPDS16.pdf)). It balances well but "produced significantly higher number of colors". Inside a warp, where only $R$ matters, first-fit within a fixed $R$ budget is the better default (this note's reasoning).
- **A budgeted pass.** Fix $R = $ the lower bound, run capped first-fit with no new rounds allowed, and send the items that fail to the repair step below; increase $R$ by one only when repair fails. This turns "minimize rounds" into a short series of feasibility checks.

### Repair Under a Cap - One-Hop Eviction

Plain first-fit fails when every round either conflicts with the item or is full. A full round that does **not** conflict is still usable if one of its items can move to a round that has room. That is one arc of the Kierstead-Kostochka class digraph, used for capacity rather than balance (this note's design; no published GPU implementation was found).

```cpp
// sched state: used[r][t] = 1 if round r writes target t; fill[r]; members[r].
bool fits(int i, int r) {
  for (int t : tgt[i]) if (used[r][t]) return false;
  return true;
}

int place(int i) {
  for (int r = 0; r < R; ++r)                      // 1) plain capped first-fit
    if (fill[r] < W && fits(i, r)) return put(i, r);
  for (int r = 0; r < R; ++r) {                    // 2) full round, no conflict:
    if (!fits(i, r)) continue;                     //    make room in it
    for (int j : members[r])                       //    by moving one member j
      for (int q = 0; q < R; ++q)
        if (q != r && fill[q] < W && fits(j, q)) { //    to a round with room
          move(j, r, q);
          return put(i, r);
        }
  }
  return put(i, R++);                              // 3) give up: open a new round
}
```

Line by line:

- `fits` is the conflict test: round `r` must not already write any of item `i`'s targets.
- Step 1 is the parent note's builder. If it succeeds, nothing else runs.
- Step 2 scans rounds that would accept `i` except that they are full. For each member `j`, it looks for another round `q` with a free lane and no conflict with `j`. Moving `j` frees a lane in `r`, and `i` takes it. `move` must update `used`, `fill` and `members` for both rounds.
- Step 3 opens a new round, which is the drift the [[Incremental Recoloring for Changing Scatter Patterns|repair note]] worries about.
- Loops run in fixed index order, so the same input always gives the same schedule; this is what keeps the scatter's bits fixed.

Cost: step 2 is at most $R \cdot W \cdot R$ fit tests of $s$ targets each, about $64 \cdot 32 \cdot 64 \cdot 4 \approx 5 \times 10^5$ cheap checks for a 64-round warp schedule, fine on the host at regrid time. Longer chains (move $j$ to $q$ by first moving $j'$ out of $q$) are the general Kierstead-Kostochka step; they find room more often but cost more and make the result depend on more of the schedule.

The same move empties rounds. To cut $R$ by one, try to move every member of the smallest round into other rounds with room and no conflict; if all moves succeed, the round disappears. That is the round-packing analogue of local search for bin packing with conflicts.

```mermaid
flowchart TD
    A[New or changed item i] --> B{Round with room<br/>and no conflict?}
    B -->|yes| C[Place i there]
    B -->|no| D{Full round r with<br/>no conflict for i?}
    D -->|no| G[Open round R+1]
    D -->|yes| E{Member j of r fits<br/>a round q with room?}
    E -->|yes| F[Move j to q, place i in r]
    E -->|no, try next r or j| D
    G --> H[Later: try to empty the smallest round]
```

### Global Colors - Balance Instead of a Cap

When each color is one kernel launch over the grid, there is no hard cap, but small colors are expensive per item. A simple model (this note's reasoning): a color with $n_c$ items costs about

$$
t_c \;\approx\; t_{\text{launch}} + \max\!\left(\frac{n_c}{B},\ t_{\text{lat}}\right)
$$

*In words: every color pays a launch, then either the time to stream its items at throughput $B$ or the latency of one pass through memory, whichever is larger.* A color too small to fill the GPU pays $t_{\text{lat}}$ for very little work. With $k$ colors fixed, balancing moves items from big colors to the tail so every color reaches the bandwidth-bound regime; it cannot remove the $k \, t_{\text{launch}}$ term, which only fewer colors or [[CUDA Graphs]] and persistent kernels reduce ([[Kernel Launch Internals and Launch Overhead]]).

Measured effects come from CPU threads, not GPUs, but the mechanism is the same. Lu et al. rebalanced a first-fit coloring, then ran Grappolo community detection with one parallel step per color on a 36-core Tilera:

| Input | Without balancing | With VFF balancing | Balancing cost | Modularity |
|---|---|---|---|---|
| MG2 | 954.81 s | 483.80 s | 33.29 s | 0.9984 both |
| uk-2002 | 406.81 s | 254.27 s | 11.66 s | 0.9895 vs 0.9894 |
| Channel | 38.85 s | 20.94 s | 2.13 s | 0.9348 vs 0.9328 |

Source: [Lu et al., TPDS 2017, Table 8](https://eecs.wsu.edu/~ananth/papers/Lu_TPDS16.pdf). Their methods take an existing coloring and move vertices from over-full classes to under-full ones. Vertex-centric VFF moves many at once with speculation and atomics on class sizes, so its result can vary run to run; color-centric CLU works on one over-full class at a time "so there are no conflicts"; scheduled Sched-Rev fixes target classes in advance and needs "no atomic operation or lock" but "could potentially leave bins unbalanced".

NVIDIA Warp exposes the same idea for simulation: `graph_coloring_assign` (MCS or degree-ordered greedy) followed by `graph_coloring_balance(edges, node_colors, color_count, target_max_min_ratio, *, max_iterations=None)`, which moves nodes between colors while keeping the coloring valid until the largest-to-smallest ratio meets the target, then `graph_coloring_get_groups` to turn colors into per-color index arrays ([balance](https://nvidia.github.io/warp/v1.20/api_reference/_generated/warp.utils.graph_coloring_balance.html), [algorithms](https://nvidia.github.io/warp/api_reference/_generated/warp.utils.GraphColoringAlgorithm.html), [groups](https://nvidia.github.io/warp/api_reference/_generated/warp.utils.graph_coloring_get_groups.html)). The balancer takes CPU `int32` arrays, so it runs at setup time, not per step.

### Padding to the Lane Width

The other way to respect a lane width is to make every color a multiple of it. Hierarchical block multi-color ordering (HBMC) groups $w$ same-color blocks (the SIMD width) into one level-1 block and interleaves their rows, so each step is $w$ independent operations in one vector; it assumes each color segment is "a multiple of $b_s w$" and meets that "using some dummy unknowns". The reordering is mathematically equivalent to block multi-color ordering (identical iteration counts, for example 2,129 on Thermal2), and on Skylake the share of packed floating-point instructions "reached 99.7%, although that in the solver using BMC was 12.7%" ([Iwashita, Li & Fukaya](https://arxiv.org/pdf/1908.00741)). The tests were CPU-only, but the layout is the same one a warp wants: color sizes rounded up to 32 so no warp straddles two colors ([[Incomplete Factorization Preconditioners on GPUs]], [[Sparse Triangular Solve Kernels]]).

Padding costs $\sum_c (\lceil n_c/W \rceil W - n_c)$ idle lanes, at most $W - 1$ per color, which is small when colors are large and dominant when they are tiny. Balancing first, then padding, keeps both waste terms small (this note's reasoning).

### Weighted Items - Rounds Cost Their Slowest Lane

Unit sizes assume every item costs the same. In SIMT, a round costs as much as its slowest lane, so with item costs $w_i$ the schedule's time is

$$
T \;=\; \sum_{r=1}^{R} \max_{i \in r} w_i
$$

*In words: each round waits for its most expensive item.* Mixing one expensive reaction (say, a falloff rate with extra exponentials) into a round of cheap ones makes 31 lanes wait. Sorting items by cost (or by code path) before wrap-around or first-fit groups similar items into the same rounds, which reduces both the max term and [[Warp Divergence and Warp-Level Primitives|divergence]] (this note's reasoning). This is the same "sort by work before packing" move that [[Grouped GEMM and Ragged Batches]] and [[Persistent Work-Queue Kernels for Uneven Independent Problems]] use for uneven problems.

### Worked Examples - Three Schedules

All three use $W = 32$. Rounds and utilization are computed from the bounds above, not measured.

**A. Block-local histogram, one target per item.** $M = 4{,}096$ contributions into 300 bins, the busiest bin with $\Delta = 40$.

$$
R^\ast = \max(40,\ \lceil 4096/32 \rceil) = 128, \qquad U = \frac{4096}{32 \times 128} = 100\%
$$

Wrap-around hits 128 rounds, every round with exactly 32 items. Plain first-fit is only guaranteed $(\Delta - 1) + 128 = 167$ rounds, $U \ge 4096/(32 \times 167) \approx 77\%$.

**B. Edges of a 16 × 16 vertex tile of a quad grid, two targets per item.** $M = 2 \times 16 \times 15 = 480$ edges, $\Delta = 4$, bipartite.

$$
R^\ast = \max(4,\ \lceil 480/32 \rceil) = 15, \qquad \frac{480}{15} = 32 \text{ items per round}
$$

De Werra's equalized coloring gives 15 full rounds. First-fit is only guaranteed $s(\Delta-1) + 15 = 2 \times 3 + 15 = 21$ rounds, $U \ge 480/(32 \times 21) \approx 71\%$.

**C. The parent note's 325-reaction mechanism with hubs split to at most 15 per copy, $s \approx 4$.** Conflict degree $D \le 4 \times 14 = 56$, lane bound $\lceil 325/32 \rceil = 11$.

| Bound | Rounds |
|---|---|
| Floor $\max(\Delta, \lceil M/W\rceil)$ | 15 |
| Equitable guarantee $\max(D+1, \lceil M/W\rceil)$ | 57 |
| Capped first-fit guarantee $D + \lceil M/W\rceil$ | 67 |

Here conflicts dominate: every color will hold well under 32 items, the cap never binds, and the useful work is a good conflict-aware order, not packing. The two guarantees are loose; real greedy schedules usually land much closer to the floor than to 57 or 67.

## ***Where It Is Now***
---
*As of December 2026 the theory is mature and the GPU practice thin: Warp's CPU-side balancer is the one shipped tool found, exact constructions for one and two targets are easy to build but unpackaged, and no GPU-parallel equitable or capped coloring was found.*

- **Shipped tools.** NVIDIA Warp's `graph_coloring_balance` (documented from v1.13 to v1.20) is the only production balancing API this run found. Its early-exit guard missed equal-ratio cycles, so it could loop forever (group sizes alternating between `[4, 2, 1]` and `[4, 1, 2]`); the fix bounds the number of recolorings with `max_iterations` and is "in nightly builds and in Warp 1.18", and Isaac Lab disabled balancing for Newton's VBD solver until the fix is verified ([issue 1964](https://github.com/NVIDIA/warp/issues/1964)).
- **Who colors on GPUs.** Vertex Block Descent processes colors one after another with "thousands of vertices within a single color category" working independently, one block of 16 threads per vertex ([Chen et al.](https://arxiv.org/pdf/2403.06321); see [[Colored Gauss-Seidel in GPU Physics Solvers]]). With 8 colors for thousands of vertices, the global-color regime applies, and balance decides how evenly each pass fills the GPU.
- **Measured balancing.** The best measurements are still CPU-only ([Lu et al., 2017](https://eecs.wsu.edu/~ananth/papers/Lu_TPDS16.pdf); HBMC on Xeon and Xeon Phi). No study found by this run measures capped or balanced colorings in warp-round scatter schedules.
- **Theory in 2026.** Distributed near-equitable coloring now has a menu of trade-offs: palette $\Delta + 1$ with class sizes in $[\sigma/2,\ 2\sigma + \dots]$, or a palette up to $2(\Delta+1)$ with sizes in $[\sigma/2, \sigma]$, in $O(\log \Delta)$ to $O(\log n \log \Delta)$ Congested Clique rounds, where $\sigma = n/(\Delta+1)$ ([Nir & Peleg, Aug 2026](https://arxiv.org/pdf/2608.02910)). These are the natural templates for a GPU-parallel equitable coloring; the paper does not mention GPUs.

## ***Trade-offs & Open Problems***
---
*Exact methods exist only for simple item shapes; heuristics trade rounds for setup time and determinism. The open questions are about GPU-parallel versions, capped repair at scale, and costs that are not uniform.*

| Choice | Gains | Costs |
|---|---|---|
| Wrap-around (one target) | Optimal rounds, one parallel pass, history-free | Needs a stable sort; only for one target per item |
| Balanced edge coloring (bipartite, two targets) | Optimal rounds | Construction is more involved than greedy; bipartite only |
| Capped first-fit | Simple, deterministic, fast | Guarantee is the sum of conflict and lane pressure |
| Equitable coloring ($O(Dn^2)$) | Guarantee is the max, not the sum | Quadratic in $n$; sequential |
| One-hop eviction repair | Absorbs inserts without new rounds; deterministic in fixed order | Depends on schedule history; cost grows with $R^2 W$ |
| Balancing global colors | Fills the GPU in every pass; halved Grappolo time on MG2 | Setup time; speculative variants are nondeterministic |
| Padding to $W$ | Every warp single-color, no lane logic | Up to $W-1$ idle lanes per color |

Open problems:

- **GPU-parallel equitable coloring.** Kierstead-Kostochka is sequential and quadratic; Lu et al.'s parallel balancers ran on CPU threads; Warp's balancer runs on the CPU. A deterministic GPU balancer, for example Jones-Plassmann-style rounds of class moves, is unwritten as far as this run found.
- **Capped repair at scale.** The [[Incremental Recoloring for Changing Scatter Patterns|repair note]] flagged lane-capped repair as unstudied. One-hop eviction is a candidate; how often it succeeds on real AMR or particle updates, and how much it depends on history, is unmeasured.
- **Choosing $W$.** A "round" may be a warp (32), a block-wide step (256 or more) or a whole launch. Larger $W$ lowers the lane bound and raises the barrier cost; the best $W$ for a given pattern and GPU has not been studied.
- **Weighted rounds.** Minimizing $\sum_r \max_{i \in r} w_i$ with conflicts and a cap is a batch-scheduling problem with no GPU-oriented study found here.
- **Determinism of balancing.** Speculative balancing (VFF) changes colors with thread timing. For reproducible scatters, only fixed-order or color-centric moves are safe ([[Canonical vs History-Dependent Schedules for Restart Reproducibility]]).
- **Partitioned meshes.** Capped and balanced colorings that give the same schedule for any partition count, as OP2's coloring does for plain colors, are open ([[Partition-Independent Determinism for Unstructured Meshes]]).

## ***Resources***
---
*Lu et al. is the best measured study of balanced coloring for parallel loops; the Kierstead-Kostochka paper is the short, readable algorithm behind equitable coloring; Warp's API docs and issue show the practice.*

- [Equitable coloring (Wikipedia)](https://en.wikipedia.org/wiki/Equitable_coloring): definitions, Hajnal-Szemerédi, Meyer's conjecture, NP-completeness.
- [Kierstead, Kostochka, Mydlarz & Szemerédi, A Fast Algorithm for Equitable Coloring (Combinatorica 2010)](https://kostochk.web.illinois.edu/docs/2012/comb10kms.pdf): $O(rn^2)$ equitable $(r+1)$-coloring.
- [Lu et al., Algorithms for Balanced Graph Colorings with Applications in Parallel Computing (IEEE TPDS 2017)](https://eecs.wsu.edu/~ananth/papers/Lu_TPDS16.pdf): Greedy-LU, VFF, CLU, Sched-Rev, recoloring; Grappolo and distance-2 coloring results.
- [Baker & Coffman, Mutual Exclusion Scheduling (TCS 1996)](https://ftp.math.utah.edu/pub/tex/bib/idx/tcs1995/162/2/225-243.html): the bounded-coloring scheduling problem.
- [Jansen, The Mutual Exclusion Scheduling Problem for Permutation and Comparability Graphs (DIMACS TR 98-08)](https://archive.dimacs.rutgers.edu/TechnicalReports/abstracts/1998/98-08.html): NP-completeness for $m \ge 6$.
- [Jansen, An Approximation Scheme for Bin Packing with Conflicts (J. Comb. Opt. 1999)](https://ideas.repec.org/a/spr/jcomop/v3y1999i4d10.1023_a1009871302966.html): $d$-inductive conflict graphs.
- [Doron-Arad, Kulik & Shachnai, An APTAS for Bin Packing with Clique-graph Conflicts](https://arxiv.org/pdf/2011.04273): group bin packing and a summary of hardness results.
- [Bahmanian & Rodger, Multiply Balanced Edge Colorings of Multigraphs](https://arxiv.org/pdf/1710.03836): restates de Werra's balanced, equitable and equalized edge colorings of bipartite graphs.
- [de Werra, Equitable colorations of graphs (1971)](https://www.numdam.org/item/M2AN_1971__5_3_3_0/): the original.
- [Potts & Strusevich, Fifty Years of Scheduling (JORS 2009)](https://eprints.soton.ac.uk/145495/1/Scheduling50YearsE-Print.pdf): McNaughton's wrap-around rule.
- [Iwashita, Li & Fukaya, Hierarchical Block Multi-Color Ordering (arXiv 1908.00741)](https://arxiv.org/pdf/1908.00741): padding color segments to the SIMD width.
- [NVIDIA Warp, graph_coloring_balance](https://nvidia.github.io/warp/v1.20/api_reference/_generated/warp.utils.graph_coloring_balance.html) and [issue 1964](https://github.com/NVIDIA/warp/issues/1964): the shipped balancer and its termination fix.
- [Chen et al., Vertex Block Descent (arXiv 2403.06321)](https://arxiv.org/pdf/2403.06321): a GPU solver that runs one color at a time.
- [Nir & Peleg, Distributed Algorithms for Near-Equitable Coloring (Aug 2026)](https://arxiv.org/pdf/2608.02910): palette versus class-size trade-offs.

## ***Related Notes***
---
*The scatter note defines the rounds this note packs; the recoloring note keeps them valid as patterns change; the coloring note supplies the algorithms that come before packing.*

- [[Deterministic Scatter-Adds by Conflict-Free Scheduling]] — The warp-round schedule and its round bounds.
- [[Incremental Recoloring for Changing Scatter Patterns]] — Keeping schedules valid when the pattern changes; capped repair was its open problem.
- [[Parallel Graph Coloring, MIS and Matching on GPUs]] — Jones-Plassmann, speculative and hash colorings that produce the starting coloring.
- [[Warp-Cooperative Rate Evaluation for Large Mechanisms]] — Where conflict-dominated warp schedules appear.
- [[Segmented Reductions and Sorts on GPUs]] — The stable sort behind wrap-around and the gather alternative.
- [[Sorting and Hashing on GPUs]] — Radix sort for building `perm`.
- [[Merge Path Partitioning]] — Even splits of work by position, the same arithmetic as wrap-around.
- [[Grouped GEMM and Ragged Batches]] — Packing uneven work into fixed-width hardware units.
- [[Persistent Work-Queue Kernels for Uneven Independent Problems]] — Sorting by cost before packing.
- [[Warp Divergence and Warp-Level Primitives]] — Why a round costs its slowest lane.
- [[Kernel Launch Internals and Launch Overhead]] — The per-color launch cost that tail colors pay.
- [[CUDA Graphs]] — Cutting launch cost when a schedule has many global colors.
- [[Incomplete Factorization Preconditioners on GPUs]] — Multicolor orderings and their SIMD layouts.
- [[Sparse Triangular Solve Kernels]] — Level scheduling, where level sizes skew the same way.
- [[Deterministic and Batch-Invariant Kernels]] — Why the schedule must be a fixed function of the input.
- [[Canonical vs History-Dependent Schedules for Restart Reproducibility]] — Planned: saving or recomputing schedules at restart.
- [[Partition-Independent Determinism for Unstructured Meshes]] — Planned: schedules that do not depend on the partition.
- [[GPU Histogram and Scatter-Add Kernels]] — Planned: atomics and privatization, the alternative to rounds for one-target scatters.
- [[Colored Gauss-Seidel in GPU Physics Solvers]] — VBD, AVBD and other solvers that run one color per pass, and how balance shapes each pass.
- [[Augmented Lagrangian Rigid-Body Solvers on GPUs]] — AVBD recolors a rigid-body contact graph every step.
