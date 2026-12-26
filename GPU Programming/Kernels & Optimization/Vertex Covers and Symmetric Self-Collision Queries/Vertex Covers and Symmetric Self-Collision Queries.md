---
tags:
  - gpu-programming
  - kernels
  - collision-detection
  - broad-phase
  - bvh
  - physics-simulation
  - load-balancing
aliases:
  - Vertex Cover Queries
  - Contact Cover
  - Half Traversal
  - Pair Traversal
  - Warp-Cooperative BVH Traversal
status: complete
sources:
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/05-cuda-backend.md
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/09-known-issues-and-roadmap.md
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/performance/2026-11-19-collision-detection.md
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/filters/info_stackless_bvh_simplex_trajectory_filter.cu
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/details/info_stackless_bvh.inl
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/info_stackless_bvh.h
  - https://spirimirror.github.io/libuipc-doc/specification/scene_configs/contact
  - https://developer.nvidia.com/blog/thinking-parallel-part-ii-tree-traversal-gpu/
  - https://arxiv.org/html/2409.10743v1
  - https://gamma.cs.unc.edu/RTRI/i3d08_RTRI.pdf
  - https://gamma.cs.unc.edu/CBC
  - https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf
  - https://research.nvidia.com/sites/default/files/pubs/2009-08_Understanding-the-Efficiency/aila2009hpg_paper.pdf
  - https://rqs.umd.edu/publications/cooprt-accelerating-bvh-traversal-ray-tracing-cooperative-threads
  - https://en.wikipedia.org/wiki/Vertex_cover
  - https://www.cs.cornell.edu/courses/cs4820/2012sp/handouts/approx_algs.pdf
created: 2026-12-25
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#One Mesh Against Itself|One Mesh Against Itself]]
    - [[#The Contact Table Is a Graph|The Contact Table Is a Graph]]
    - [[#Vertex Cover in One Picture|Vertex Cover in One Picture]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Step 1 - Skip the Duplicate Half|Step 1: Skip the Duplicate Half]]
    - [[#Step 2 - Choose Who Asks|Step 2: Choose Who Asks]]
    - [[#Step 3 - Edge-Edge With a Cover|Step 3: Edge-Edge With a Cover]]
    - [[#Step 4 - Point-Triangle With a Cover|Step 4: Point-Triangle With a Cover]]
    - [[#Step 5 - Let the Warp Share the Walk|Step 5: Let the Warp Share the Walk]]
    - [[#A Small Test of the Counts|A Small Test of the Counts]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*To find every colliding pair, not every primitive has to ask. It is enough that one side of each allowed pair asks, and picking the cheapest set of askers is a small graph problem called weighted vertex cover.*

- **Two kinds of waste.** When a mesh is tested against itself, each pair is found from both ends. And primitives that may only touch a few other things still walk the whole tree.
- **Fix one, the order rule.** Give every primitive a rank and accept a pair only from its lower rank. Storing the highest rank below each tree node lets a query skip whole subtrees. In Karras's demo this cut traversal from 0.43 ms to 0.25 ms ([NVIDIA blog](https://developer.nvidia.com/blog/thinking-parallel-part-ii-tree-traversal-gpu/)).
- **Fix two, the cover.** Contact settings say which groups may touch. Pick a set $S$ of groups so that every allowed pair has a member in $S$, weighted by primitive count, and let only $S$ ask. The edges of a body under a garment then never ask at all.
- **They conflict.** A cover query must search the full tree, so it loses the order rule's skipping. The cover pays only when $S$ is small. libuipc uses it when $S$ holds under 60% of the primitives ([source](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/filters/info_stackless_bvh_simplex_trajectory_filter.cu)); this note's test puts the break-even in node visits near 50%.
- **Fewer queries need a different kernel.** With one query per lane, a short query list leaves most of the GPU idle. libuipc spreads each query over a warp by passing subtrees between lanes.
- **No separate timing exists.** libuipc published only whole-frame speedups, for a change that also contained other savings.

## ***The Problem***
---
*A broad phase answers "who might touch whom?", and in contact solvers it runs once or more per solver iteration. Most of its work goes into questions whose answer is already known, or known to be useless.*

Implicit contact solvers test two kinds of pairs: **edge-edge (EE)** and **point-triangle (PT)**. The usual GPU pattern is one tree per primitive type and one query per primitive: every edge walks the edge tree, every point walks the triangle tree ([[Collision-Free Line Searches in GPU IPC]]). For some solvers this is the largest cost of a time step ([[Active-Set-Aware CCD for Augmented Lagrangian Contact]]).

Take a garment on a mannequin. The body has 240,400 edges and never collides with itself. The garment has 86,060 edges and collides with itself and the body. The plain scheme launches 326,460 edge queries, and 74% of them come from the body. Every contact a body edge can find would also be found by a garment edge.

The two ideas in this note remove that waste without changing the answer:

1. **Symmetry.** "Edge 5 touches edge 9" and "edge 9 touches edge 5" are one fact. Compute it once.
2. **Coverage.** If each allowed pair has at least one side that asks, no pair is missed.

The answer must stay exact. A missed pair lets the mesh pass through itself, and a doubled pair applies its contact force twice.

## ***Foundations***
---
*Three pieces: how a tree query over the same set differs from one over two sets, how contact settings form a graph, and what a vertex cover of that graph guarantees.*

### One Mesh Against Itself

| Query type | Example | Symmetric? | Duplicates if everyone asks |
|---|---|---|---|
| Self-join: a set against its own tree | Edges against edges | Yes | Each pair twice, plus each item with itself |
| Two-set join: a set against another tree | Points against triangles | No | None |

This difference decides everything later. EE needs a rule for which side reports. PT does not, because "point 3 against triangle 8" can only be asked by point 3.

**Leaf rank.** GPU trees usually sort primitives along a Morton (Z-order) curve, so each leaf has a position in that order, its *rank* ([[Sorting and Hashing on GPUs]]). Every internal node covers a contiguous range of ranks. That makes "all leaves below this node come before me" a single comparison.

**Escape link.** A stackless tree stores in each node the next node to visit once its subtree is finished or rejected, also called a rope. A walk needs only its current node, so it fits in a register ([[Escape Links and Ropes - Stackless Tree Layouts]]).

### The Contact Table Is a Graph

Simulators let users switch contact off between groups. In libuipc each geometry gets a **contact element**, and a **contact tabular** stores, per pair of elements, friction, stiffness and whether contact is enabled ([docs](https://spirimirror.github.io/libuipc-doc/specification/scene_configs/contact)). Other engines use collision groups or bit masks for the same purpose ([[Contact Filtering on GPUs]]).

Read the table as a graph: elements are vertices, enabled pairs are edges, and an element that may touch itself has a loop.

### Vertex Cover in One Picture

A **vertex cover** is "a set of vertices that includes at least one endpoint of every edge of the graph" ([Wikipedia](https://en.wikipedia.org/wiki/Vertex_cover)). Here that sentence means: a set of groups such that every allowed contact has a side that asks.

```mermaid
flowchart LR
    subgraph S["Cover S: these elements ask"]
        G["Garment<br/>86,060 edges"]
    end
    subgraph Q["Outside S: only answer"]
        B["Body<br/>240,400 edges"]
    end
    G --- B
    G --- G
```

Three consequences:

- **A loop forces membership.** Garment-garment contact has only one endpoint, the garment, so it must be in $S$.
- **What is left out is independent.** No two elements outside $S$ may touch each other, or that pair would have no asker.
- **Weights matter more than counts.** Give each element $c$ a weight $w_c$, its number of query primitives, and minimize

$$\sum_{c \in S} w_c \quad \text{so that every enabled pair } (a,b) \text{ has } a \in S \text{ or } b \in S$$

In plain words: launch as few queries as possible without leaving an allowed contact unasked.

**Worked example.** A robot arm (105,700 edges) may touch eight objects of 2,920 edges each, and the objects ignore each other. The smallest cover by count is the arm alone: one element, 105,700 queries. The smallest by weight is all eight objects: 23,360 queries, 4.5 times fewer.

Finding a minimum vertex cover is NP-hard in general ([Wikipedia](https://en.wikipedia.org/wiki/Vertex_cover)). That sounds alarming but matters little here, because the graph has one vertex per contact *element*, often a handful, and not one per edge or triangle.

## ***How We Got Here***
---
*Removing repeated tests is an old theme in cloth simulation. The rank rule came with GPU trees around 2012, and using the contact table to choose the askers is recent.*

- **2008, representative triangles.** Two triangles need 15 elementary tests: 6 vertex-face and 9 edge-edge. Neighboring triangles share vertices and edges, so the same test runs many times. Curtis, Tamstorf and Manocha assign each vertex and edge to exactly one triangle. This removed up to 28x of the tests and gave 4.9x to 5.3x faster queries on four benchmarks ([paper](https://gamma.cs.unc.edu/RTRI/i3d08_RTRI.pdf)). Trees over edges and points directly, as in GPU IPC, avoid this kind of duplicate by construction.
- **2009, connectivity-based culling.** Tang, Curtis, Yoon and Manocha add "orphan sets", which "eliminate almost all redundant elementary tests between adjacent triangles", and normal cones that rule out self-collision for whole smooth patches ([project page](https://gamma.cs.unc.edu/CBC)).
- **2009, sharing work inside a warp.** Aila and Laine study ray traversal on GPUs and describe two ideas used below: postponing leaf tests so that lanes stay together, and work queues that refill idle lanes. The queues gave "almost perfect SIMD utilization" in simulation but cost too much on the hardware of the day ([HPG 2009](https://research.nvidia.com/sites/default/files/pubs/2009-08_Understanding-the-Efficiency/aila2009hpg_paper.pdf)).
- **2012, the order rule.** Karras's blog series requires "that A must appear before B in the tree" and stores the rightmost reachable leaf to skip nodes early ([Part II](https://developer.nvidia.com/blog/thinking-parallel-part-ii-tree-traversal-gpu/)).
- **2023 to 2024, half traversal from the leaf.** ArborX added half neighbor lists in version 1.4 (May 2023, [changelog](https://raw.githubusercontent.com/arborx/ArborX/master/CHANGELOG.md)) and described the method in 2024. It starts query $i$ at its own leaf and follows ropes forward, so "only pairs (i,j) with i < j will be found" ([ArborX paper](https://arxiv.org/html/2409.10743v1)).
- **Nov 2026, contact covers in libuipc.** Part 2 of its CUDA optimization series trims collision detection in the Newton loop. Its [backend guide](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/05-cuda-backend.md) documents the vertex cover and the warp-owned queries described below.

## ***How It Works***
---
*First skip the half of the search you would only repeat, then drop the askers you do not need, then reshape the kernel for the shorter list. The second step partly undoes the first, which is why it has a threshold.*

```mermaid
flowchart TD
    A["Contact table + primitive counts"] --> B{"Table present, square<br/>and symmetric?"}
    B -- "no" --> F["Self-join with the order rule"]
    B -- "yes" --> C["Weighted vertex cover S,<br/>one for EE and one for PT"]
    C --> D{"S holds under 60%<br/>of the primitives?"}
    D -- "no" --> F
    D -- "yes" --> E["Only S asks,<br/>against the full tree"]
    F --> G["Same set of candidate pairs"]
    E --> G
```

### Step 1 - Skip the Duplicate Half

A condensed self-join walk, one query per thread, following the per-lane kernel in [libuipc](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/details/info_stackless_bvh.inl):

```cuda
// q = this thread's leaf rank. Internal nodes: 0..n-2. Leaf r: n-1+r.
int st = 0;                                      // start at the root
while (st != -1) {
  if (st < n - 1 && maxRank[st] <= q) {          // whole subtree is before me
    st = escape[st]; continue;
  }
  if (!overlap(box[st], myBox) || !allowed(cid[st], myCid)) {
    st = escape[st]; continue;                   // too far, or contact disabled
  }
  if (st >= n - 1) {                             // reached a leaf
    if (q < st - (n - 1)) emit(q, st - (n - 1)); // keep it from the lower rank
    st = escape[st];
  } else {
    st = left[st];                               // go one level down
  }
}
```

- **`maxRank[st] <= q`** is the subtree skip. Without it the leaf test alone still gives the right answer, but every pair is searched for from both ends.
- **`allowed(cid[st], ...)`** uses the contact table inside the tree. A node keeps a contact id only if everything below it has the same one, so a uniform subtree can be rejected at its top.
- **`q < rank`** is strict, so an edge never reports itself.

**It does not halve the time.** Every query still descends from the root, and nodes near the root cover ranks on both sides. In the test below the rule removed 33% of node visits when everything may collide with everything, and as little as 14% when most contacts are disabled. Karras measured 42% less time ($1 - 0.25/0.43$).

**ArborX's variant** starts at the query's own leaf and only moves forward, which skips the descent. It needs ropes. The paper lists it among its most significant improvements but gives no separate speedup ([ArborX paper](https://arxiv.org/html/2409.10743v1)). In a CPU count it cut node visits by a further 28% to 61% against the order rule, at the price of emptier warps ([[Escape Links and Ropes - Stackless Tree Layouts]]).

**When both halves are wanted.** Offset Geometric Contact detects each edge-edge contact "exactly twice: one from each side" on purpose. Each edge's thread then writes only its own minimum distance and its own list, with no atomics ([paper](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf); [[Per-Vertex Displacement Bounds Instead of Global CCD]]). Halving the search would mean scattering results to the other side.

### Step 2 - Choose Who Asks

libuipc computes $S$ on the CPU from the downloaded table, once for edges (weighted by edge count) and once for points (weighted by point count) ([source](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/filters/info_stackless_bvh_simplex_trajectory_filter.cu)):

1. **Start with everyone in $S$.** Only elements with at least one primitive and no self-contact may leave. An element without primitives costs nothing, so it stays.
2. **Up to 20 removable elements:** try every subset. That is at most $2^{20} \approx 1$ million, on the CPU.
3. **More than 20:** greedy. Repeatedly add the element with the lowest weight per still-uncovered pair.
4. **Accept or fall back.** Use the cover only if it holds less than 60% of that family's primitives (`covered * 5 < total * 3`).

**How bad can greedy be?** Vertex cover is a set cover problem in which each element covers its enabled pairs. Greedy set cover is within $1 + \ln(\max_i |S_i|)$ of the best ([Cornell notes](https://www.cs.cornell.edu/courses/cs4820/2012sp/handouts/approx_algs.pdf)). With 50 elements that may all touch each other, an element covers at most 49 pairs, so the bound is $1 + \ln 49 = 4.9$ (this note's arithmetic). The same notes give simple methods within a factor of 2. A poor cover costs speed and never correctness, and the 60% check catches the worst case.

The result is cached. It is recomputed only when the table's buffer, its size or a primitive count changes. That is safe because the backend fixes the table and the contact ids at start-up; a future feature that changes ids mid-run must clear the cache itself ([backend guide](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/05-cuda-backend.md)).

### Step 3 - Edge-Edge With a Cover

Edges in $S$ walk the **full** edge tree. For a pair $(i, j)$ found by query $i$:

| Edge $j$ | Who can find the pair | Rule |
|---|---|---|
| Outside $S$ | Only $i$ | Always keep |
| In $S$ | Both $i$ and $j$ | Keep if $i < j$, drop otherwise |

In code this is essentially one line, `if (i == j || (j < i && edge_is_query(j))) return false;`, and kept pairs are stored as `(min, max)` ([source](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/filters/info_stackless_bvh_simplex_trajectory_filter.cu)).

**The order rule's skip is gone.** A subtree of lower-ranked edges may hold a body edge that nobody else will report, so it cannot be skipped. Pairs inside $S$ are walked from both sides and discarded at the leaf. A rough cost model (this note's):

$$\text{cover wins when} \quad \frac{|S|}{E} < \frac{v_{\text{half}}}{v_{\text{full}}}$$

Here $E$ is the number of edges, $v_{\text{half}}$ the average visits of an order-rule query and $v_{\text{full}}$ those of a full-tree query. In plain words: the shorter list has to make up for the longer walks. In the pile test at a 50% share, $v_{\text{half}} = 52.6$ and $v_{\text{full}} = 106.6$, so break-even is $52.6 / 106.6 = 0.49$.

**Two trees instead of one (this note's idea).** Split the work by where the partner lives:

- $S$ against a tree of $S$, as a self-join with the order rule. This finds pairs with both edges in $S$.
- $S$ against a tree of the rest. These pairs have one possible asker, so there are no duplicates.

This restores the skip, at the price of building and refitting two trees. It gave the same pairs in every scene tested and the fewest visits up to about a 60% share.

### Step 4 - Point-Triangle With a Cover

PT is directed, so a cover alone is not enough. If garment and body may touch, both "garment point against body triangle" and "body point against garment triangle" are needed. The garment's points can only ask the first.

libuipc therefore splits the points ([backend guide](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/05-cuda-backend.md)):

| Points | Tree they walk | Finds |
|---|---|---|
| In $S$ | All triangles | Cover points against everything |
| Outside $S$ | Only the triangles of $S$ | Other points against cover triangles |

- **Complete:** a point outside $S$ can only touch elements of $S$, so the small tree holds all its possible partners.
- **No duplicates:** each point walks exactly one tree, and only points ask.
- **Smaller gain than EE:** every point still asks. What shrinks is the tree that the outsiders walk, and the search ends sooner.

### Step 5 - Let the Warp Share the Walk

A cover can cut the list to a few thousand queries. With one query per lane that is bad for a GPU in two ways: too few warps to fill it, and every warp runs until its longest query ends ([[Warp Divergence and Warp-Level Primitives]]).

libuipc's kernel gives each warp a batch of queries and lets lanes trade pieces of the walk ([source](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/details/info_stackless_bvh.inl)):

- **A task is a range.** "Query $q$, from node `st` until the walk reaches `end`." Escape links make this well defined.
- **Donate.** When a lane steps into a left child, it puts the right sibling, up to the old `end`, into a 64-entry pool in shared memory. Its own task now ends at that sibling.
- **Take.** Lanes without a task pull from the pool.
- **Batch the leaves.** Leaves that pass the box test go into a 64-entry queue. Once 32 are waiting, all lanes run the expensive pair test together, and the warp writes its results with one atomic add.

```cuda
// One lane's step: node st survived the box test and is internal.
int right = rightChild[st];
if (myDonationSlot < freeSlots) {                 // room in the warp's pool?
  pool[top + myDonationSlot] = {query, right, end};
  end = right;                                    // my task stops at the sibling
}
st = left[st];                                    // continue on the left side
```

- **`end = right`** works because the left subtree's escape chain leads to the right sibling. Ranges never overlap, so every (query, node) visit happens exactly once.
- **A full pool is harmless.** The lane keeps the right side for itself.
- **`myDonationSlot`** comes from a warp vote: each donating lane counts the donors below it.

**How many queries per warp?** By default the largest power of two, up to 32, that still leaves 32 warps per SM. On a GPU with 128 SMs the target is $32 \times 128 = 4{,}096$ warps:

| Cover queries | Queries per warp | Warps |
|---|---|---|
| 240,400 | 32 | 7,513 |
| 86,060 | 16 | 5,379 |
| 23,360 | 4 | 5,840 |
| 3,000 | 1 | 3,000 |

At 1 query per warp, 32 lanes work on a single tree walk. This is [[Work Stealing and Dynamic Load Balancing|work sharing]] at the smallest scale, inside one warp, where a vote and shared memory replace locks.

### A Small Test of the Counts

libuipc publishes no counts for these pieces, so this note measured node visits with a CPU model: a Morton-ordered tree with escape links, contact ids in the nodes, and synthetic meshes of spheres and ellipsoids. "Edges in $S$" uses the weighted cover. All methods returned the same pairs in every scene.

| Scene (edges) | Edges in $S$ | No symmetry, all ask | Order rule, all ask | Cover, one tree | Cover, two trees |
|---|---|---|---|---|---|
| Garment on body (326,460) | 26% | 24.8M | 17.2M | 11.4M | **10.3M** |
| Fine garment, coarse body (326,460) | 74% | 47.5M | **29.7M** | 40.8M | 32.1M |
| Arm and 8 touching objects (129,060) | 18% | 3.8M | 2.9M | 1.8M | **1.2M** |

To find the break-even, a pile of 200 spheres was split into a group that touches everything (the cover) and a group that only touches the first:

```mermaid
xychart-beta
    title "Node visits relative to the order rule (bars: one tree, line: two trees)"
    x-axis "Share of edges in the cover (%)" ["10", "20", "40", "50", "60", "80", "100"]
    y-axis "Visits, order rule = 1" 0 --> 1.6
    bar [0.44, 0.63, 0.91, 1.01, 1.12, 1.31, 1.48]
    line [0.39, 0.57, 0.80, 0.89, 0.95, 1.05, 1.00]
```

What it shows:

- **One tree breaks even near 50%,** two trees somewhat past 60%.
- **libuipc's 60% is a little generous by this count.** At a 60% share the cover does 12% more visits. Its cutoff may still be right in time, since a visit is not the only cost: the pair test, the output and the kernel's lane use all differ.

The same model, stepping 32 lanes together on the arm scene's 23,360 cover queries, shows what sharing buys:

| Kernel | Warps | Lanes busy | Total warp steps | Longest warp |
|---|---|---|---|---|
| One query per lane | 730 | 56% | 101k | 351 steps |
| Shared, 32 queries per warp | 730 | 94% | 61k | 197 steps |
| Shared, 8 queries per warp | 2,920 | 73% | 78k | 67 steps |
| Shared, 2 queries per warp | 11,680 | 27% | 210k | 37 steps |

Sharing at 32 queries per warp cuts the steps by 40%. Fewer queries per warp waste lanes but shorten the longest warp, which is what limits a kernel too small to fill the GPU. That is the trade the default rule makes.

Read these as counts of work, not as GPU timings. The model ignores caches, the pair test's cost and the overhead of the pool itself.

## ***Where It Is Now***
---
*As of December 2026, the order rule is standard, covers ship in one open solver, and sharing a walk within a warp exists in software there and as a hardware proposal for ray tracing.*

- **libuipc.** `info_stackless_bvh` is the default broad phase ([docs](https://spirimirror.github.io/libuipc-doc/specification/scene_configs/contact)), and `warp_cooperative_query` is on by default ([header](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/info_stackless_bvh.h)).
- **Measured effect, only as a bundle.** The change that trimmed collision detection cut frame time by 1.17x to 1.33x on four of five scenes, on an RTX PRO 5000 Blackwell. It also contained candidate reuse and other savings. The record says no kernel or stage timings were taken ([performance record](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/performance/2026-11-19-collision-detection.md)).
- **Docs lag the code.** The [backend guide](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/05-cuda-backend.md) and [roadmap](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/09-known-issues-and-roadmap.md) say the self-join still uses one query per lane and that the shared kernel is capped at 128 registers. The source on main, read Dec 25, 2026, has a warp-shared self-join and no cap ([source](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/details/info_stackless_bvh.inl)). The performance record tested the cap: frame times with and without it were within 1%.
- **ArborX.** Half traversal is part of its DBSCAN. All its improvements together gave about 9.2x, clustering 37 million particles in under 0.15 s on an A100 ([paper](https://arxiv.org/html/2409.10743v1)).
- **Hardware.** CoopRT (2025) proposes letting idle threads of a warp help busy ones inside the ray-tracing unit: 2.15x geometric mean speedup in simulation, for 3.0% more area in the unit's warp buffer ([abstract](https://rqs.umd.edu/publications/cooprt-accelerating-bvh-traversal-ray-tracing-cooperative-threads)). It is a simulator study, not a product. See [[Ray-Tracing-Core Collision Detection]].

## ***Trade-offs & Open Problems***
---
*The cover is free accuracy-wise and cheap to compute, so the question is only whether a scene has the structure for it. Scenes where everything may touch everything do not.*

| Choice | Gains | Costs |
|---|---|---|
| Order rule | Up to a third fewer visits in the test here, always valid for self-joins | Each pair is known to one side only |
| Report both sides | No atomics, results stay with their owner | Twice the leaf tests and pairs |
| Cover, one tree | Drops whole groups of queries | Loses the subtree skip; needs a small $S$ |
| Cover, two trees | Keeps the skip | A second tree to build and refit |
| Shared walks | Busy lanes, short warps | Shared memory, votes, bigger kernel |

- **It depends on how the scene is set up.** If every object uses one contact element that may touch itself, $S$ is everything and nothing changes. Users gain by giving static or non-self-colliding objects their own element and disabling contact they do not need. libuipc also has a per-body self-collision switch, but the cover reads only the contact table and the counts, so that switch alone does not shrink $S$ (this note's reading of the [source](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/filters/info_stackless_bvh_simplex_trajectory_filter.cu)).
- **The table must be symmetric.** Both the cover and the order rule assume "A may touch B" equals "B may touch A". libuipc checks this and falls back to its original queries with a warning.
- **The weight is a proxy.** Primitive count ignores where things are. A small group in the middle of a crowd can cost more than a large one off to the side. Weighting by last iteration's visits is one possible refinement (this note's, untested).
- **Groups are coarse.** The cover works on whole contact elements. Two distant parts of one garment count as one self-colliding element. Finer splits run into the NP-hard side of the problem.
- **Pair order changes.** Covers and shared walks return the same pairs in another order, so floating-point sums can differ in the last bits ([[Reproducible Floating-Point Summation]]).
- **Open:** nobody has published stage timings for the cover, for the 60% cutoff, or for the default number of queries per warp.

## ***Resources***
---
*libuipc's source is the primary reference for the cover and the shared walk; the blog and ArborX paper explain the order rule; the older cloth papers show the same goal reached by other means.*

- libuipc source on main, read Dec 25, 2026: [trajectory filter](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/filters/info_stackless_bvh_simplex_trajectory_filter.cu) (cover, threshold, duplicate rule), [BVH kernels](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/details/info_stackless_bvh.inl) (order rule, task pool, leaf queue), [BVH header](https://raw.githubusercontent.com/spiriMirror/libuipc/main/src/backends/cuda/collision_detection/info_stackless_bvh.h) (defaults).
- [libuipc CUDA backend guide](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/05-cuda-backend.md), [roadmap](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/09-known-issues-and-roadmap.md) and [performance record](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/performance/2026-11-19-collision-detection.md): the design in words, and what was and was not timed.
- [Karras, Thinking Parallel, Part II: Tree Traversal on the GPU](https://developer.nvidia.com/blog/thinking-parallel-part-ii-tree-traversal-gpu/): the clearest introduction to the order rule and the rightmost-leaf check.
- [Advances in ArborX to support exascale applications](https://arxiv.org/html/2409.10743v1): half traversal that starts at the leaf.
- [Curtis, Tamstorf and Manocha, Representative-Triangles](https://gamma.cs.unc.edu/RTRI/i3d08_RTRI.pdf) and [Tang et al., Connectivity-Based Culling](https://gamma.cs.unc.edu/CBC): removing repeated elementary tests in triangle-based detection.
- [Offset Geometric Contact](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf): why some solvers want both halves.
- [Aila and Laine, Understanding the Efficiency of Ray Traversal on GPUs](https://research.nvidia.com/sites/default/files/pubs/2009-08_Understanding-the-Efficiency/aila2009hpg_paper.pdf): postponed leaves and work queues. [CoopRT](https://rqs.umd.edu/publications/cooprt-accelerating-bvh-traversal-ray-tracing-cooperative-threads): the hardware version of sharing.
- [Vertex cover](https://en.wikipedia.org/wiki/Vertex_cover) and [Cornell approximation notes](https://www.cs.cornell.edu/courses/cs4820/2012sp/handouts/approx_algs.pdf): definitions, hardness and bounds.

## ***Related Notes***
---
*Where these queries are used, the kernels they build on, and other ways to find pairs.*

- [[Active-Set-Aware CCD for Augmented Lagrangian Contact]] — Avoiding a repeated search by keeping its results.
- [[Collision-Free Line Searches in GPU IPC]] — The solver step that asks for these pairs.
- [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]] — What happens to each candidate next.
- [[Batched Continuous Collision Detection on GPUs]] — The wider CCD landscape.
- [[Per-Vertex Displacement Bounds Instead of Global CCD]] — A method that keeps both halves on purpose.
- [[TOI Locking and Barrier-Free Penetration-Free Solvers]] — A solver in which detection dominates.
- [[Sweep and Prune Broad Phases on GPUs]] — Sorting instead of trees, where the sort order removes duplicates.
- [[Incremental GPU Broad Phases with Found and Lost Pairs]] — Reporting only what changed.
- [[Ray-Tracing-Core Collision Detection]] — The same walks in fixed-function hardware.
- [[Wide BVH Construction on GPUs]] — Building 8-wide trees for searches like these.
- [[Treelet Restructuring and Partial BVH Repair on GPUs]] — Keeping the tree good while the surface moves.
- [[GPU Tree Construction - LBVH, Radix Trees and Octrees]] — Planned: how the trees, ranks and escape links are built.
- [[GPU Contact Detection for Cloth and Soft Bodies]] — Planned: detection buffers and tree upkeep for thin shells.
- [[Escape Links and Ropes - Stackless Tree Layouts]] — How escape links are built, what they cost, and when a stack is better.
- [[Short Stacks and Wide BVH Traversal on GPUs]] — Wider nodes as another way to cut reads in overlap queries.
- [[8-Wide BVHs for Collision and Overlap Queries]] — Self-collision with eight children per node, and its measured times.
- [[Component-Aware Trees for Sliding and Layered Cloth]] — Trees that stay good when cloth layers slide, and skipping your own sheet.
- [[Leaf Size for Overlap and Contact Queries]] — Letting a whole patch ask at once, and removing repeated contacts at shared edges.
- [[Recursive and Adaptive Algorithms on GPUs]] — Explicit-stack walks and other ways to run recursion.
- [[Warp Divergence and Warp-Level Primitives]] — Votes, ballots and why lanes idle.
- [[Work Stealing and Dynamic Load Balancing]] — The same idea across blocks.
- [[Persistent Work-Queue Kernels for Uneven Independent Problems]] — Refilling lanes with new problems.
- [[Parallel Graph Coloring, MIS and Matching on GPUs]] — Independent sets, the complement of vertex covers.
- [[Sorting and Hashing on GPUs]] — The Morton sort behind leaf ranks.
- [[Reproducible Floating-Point Summation]] — Why pair order matters for the last bits.
- [[Meshlet and Vertex Compression for GPU Kernels]] — Blocks that repeat shared corners, and what that costs when the mesh moves.
- [[Approximate Contact Search on GPUs]] — Hints sent back to the other side of a pair, and lists that may be incomplete.
- [[Contact Filtering on GPUs]] — The rules themselves: groups, masks, exclusion lists, and where in the pipeline to test them.
- [[Biclique Covers and Bit-Mask Compilation]] — Covering the same contact table with mask bits. A vertex cover gives one valid answer: one star per chosen node.
- [[Changing Contact Filters While a Simulation Runs]] — What happens to the set of searchers when the contact table changes.
- [[Conservative FP32 Rejection Before FP64 Tests]] — How the stored pairs from these queries are re-judged cheaply between tree walks.
