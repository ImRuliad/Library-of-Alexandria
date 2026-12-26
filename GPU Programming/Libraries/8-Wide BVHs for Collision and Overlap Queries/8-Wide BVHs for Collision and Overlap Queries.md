---
tags:
  - gpu-programming
  - libraries
  - collision-detection
  - bvh
  - self-collision
  - physics-simulation
  - data-layout
  - half-precision
aliases:
  - BVH8 for Collision
  - Wide BVH Collision Detection
  - Implicit BVH8
  - Wide BVH Refit
status: complete
sources:
  - https://github.com/LuckyIYI/fast-collision-detection
  - https://github.com/LuckyIYI/fast-collision-detection/pull/196
  - https://research.nvidia.com/sites/default/files/publications/ylitie2017hpg-paper.pdf
  - https://jcgt.org/published/0011/04/01/paper.pdf
  - https://meistdan.github.io/publications/bvh_star/paper.pdf
  - https://www.arxiv.org/pdf/1901.08088
  - https://codebrowser.dev/qt6/qtquick3dphysics/src/3rdparty/PhysX/source/geomutils/src/mesh/GuBV32.h.html
  - https://github.com/NVIDIA/cuBQL
  - https://www.pure.ed.ac.uk/ws/files/60657582/bulk_synchronous_parallel_bvh_traversal_for_collision_detection_on_gpus_authorversion_.pdf
  - https://docs.nvidia.com/cuda/archive/13.4.2/cuda-math-api/cuda_math_api/group__CUDA__MATH____HALF__MISC.html
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Costs of a Query|Three Costs of a Query]]
    - [[#Collision Is Not Ray Tracing|Collision Is Not Ray Tracing]]
    - [[#Refit in One Paragraph|Refit in One Paragraph]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#A Tree With No Links|A Tree With No Links]]
    - [[#The 96-Byte Node|The 96-Byte Node]]
    - [[#Rounding, Position and Small Gaps|Rounding, Position and Small Gaps]]
    - [[#Refit, One Level at a Time|Refit, One Level at a Time]]
    - [[#A Stack in One Register|A Stack in One Register]]
    - [[#A Small Test - Reads, Boxes and Bytes|A Small Test: Reads, Boxes and Bytes]]
    - [[#How Fast a Refit Tree Goes Stale|How Fast a Refit Tree Goes Stale]]
    - [[#Nearest Contacts Still Want Order|Nearest Contacts Still Want Order]]
    - [[#Choosing|Choosing]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Ray tracers moved to trees with eight children per node years ago. Collision detection can use them too, but for a different reason: the tree must be updated every frame, and a wide tree can be small enough and simple enough to make that cheap.*

- **Fewer waits.** In this note's test, going from two children to eight cut node reads per query to about a half (simple grouping) or a third (careful collapsing).
- **Width alone does not save bytes.** Uncompressed 8-wide nodes read *more* bytes than a binary tree. The saving comes from storing boxes in 16 or 8 bits.
- **No links needed.** Sort the triangles, group them by eight, group the groups by eight, and so on. A child's address is then arithmetic. The node is 96 bytes of pure boxes, and the whole tree is about a fifth of the binary tree's size.
- **Refit is one short pass per level.** 200,000 triangles need six levels. But a refit tree goes stale at the same rate whatever its width.
- **Measured.** An open-source project reports its 8-wide search finding contacts on a Tesla T4 in 6.8 ms over nine scenes, against 41.8 ms for its Newton/Warp reference. Its approximate method, which does not promise every contact, takes 2.9 ms ([README](https://github.com/LuckyIYI/fast-collision-detection)).
- **The implementation counts as much as the tree.** The same project's 8-wide search written in plain Warp is about 4.5 times slower than its native version ([PR 196](https://github.com/LuckyIYI/fast-collision-detection/pull/196)).

## ***The Problem***
---
*A cloth or soft-body solver must ask, for every vertex and edge, "what is close to me?", many times per second, on a mesh that never stops moving.*

A **bounding volume hierarchy (BVH)** answers this by skipping groups of triangles whose box is too far away. The usual GPU version is a **binary** tree over triangles sorted along a space-filling curve, called an **LBVH** ([[GPU Tree Construction - LBVH, Radix Trees and Octrees]]). It has two weak spots:

1. **Long chains of dependent reads.** A binary tree over 200,000 triangles is at least 18 levels deep. Each step waits for the previous node to arrive from memory.
2. **A lot of data to refresh.** With one triangle per leaf there are 200,000 internal nodes. At 64 bytes each that is 13 MB to rewrite whenever the mesh moves.

[[Short Stacks and Wide BVH Traversal on GPUs]] shows how ray tracers fixed the first problem with eight compressed children per node. This note asks whether that carries over to overlap and proximity queries, and what it does to the second problem.

## ***Foundations***
---
*Three costs to keep apart, one difference from ray tracing, and the word "refit".*

### Three Costs of a Query

| Cost | What it is | What a wide node does to it |
|---|---|---|
| Node reads | Steps that must wait for memory | Fewer: each step covers more of the tree |
| Box tests | Arithmetic on child boxes | Same or more: all eight are tested, wanted or not |
| Bytes | Memory traffic | More, unless the boxes are compressed |

A GPU has arithmetic to spare and hides waiting by switching threads ([[Occupancy and Latency Hiding]]). So trading reads for box tests is often good, but only while bytes stay under control.

**Evidence that bytes decide it.** Meister and Bittner compared ray tracing trees on a Radeon RX 6800 XT without compression. Their result: "the trace performance drops significantly with increasing branching factor". They explain that tracing is "memory bandwidth limited", and that wider nodes therefore call for compression. Part of the drop may come from their wide trees using a different traversal kernel than the binary ones ([JCGT 2022](https://jcgt.org/published/0011/04/01/paper.pdf)).

### Collision Is Not Ray Tracing

| | Ray tracing | Collision in a solver |
|---|---|---|
| Lifetime of the tree | Often many frames | One frame or less |
| What is wanted | The nearest hit | Every overlap, or the few nearest contacts |
| Visiting order | Matters a lot | Irrelevant for "all", important for "nearest few" |
| Query shape | A long line | A small box or ball |
| Who builds the tree | A high-quality builder, time permitting | Whatever is fast enough |

So the ray tracer's node is not automatically right. It carries links and an ordering scheme that an all-overlaps query does not use, and it needs a build step that a short-lived tree may not repay.

### Refit in One Paragraph

A **refit** keeps the tree's shape and recomputes its boxes from the leaves up. Answers stay correct, because each box still encloses everything below it. Speed can suffer: once neighbors in the tree are no longer neighbors in space, boxes grow and overlap. A survey of the field puts it this way: "refitting is very fast, but the BVH may degenerate if the changes are significant" ([Meister and others](https://meistdan.github.io/publications/bvh_star/paper.pdf)). A **rebuild** sorts again and starts fresh.

## ***How We Got Here***
---
*Collision code borrowed the pieces one at a time: wide nodes in game physics, small boxes in molecular dynamics, trees without links in OpenCL research.*

- **Wide nodes in PhysX.** Its triangle-mesh format BV32 packs up to 32 children in one node: centers, half-sizes and one data word each. That is $512 + 512 + 128 + 16 = 1{,}168$ bytes, stored field by field rather than child by child ([header](https://codebrowser.dev/qt6/qtquick3dphysics/src/3rdparty/PhysX/source/geomutils/src/mesh/GuBV32.h.html)). Thirty-two is also the number of lanes in a warp, so one lane per child is the natural reading. That is this note's inference, not a statement in the header.
- **2017, the 80-byte node.** Ylitie, Karras and Laine store eight boxes at 8 bits per plane for ray tracing ([paper](https://research.nvidia.com/sites/default/files/publications/ylitie2017hpg-paper.pdf)).
- **2018, no links.** Chitalu, Dubach and Komura pad each binary tree to a full one, so that descendants follow from an index and a depth. Their collision traversal averages 4.4 times faster than an earlier method on a Radeon R9 280X ([paper](https://www.pure.ed.ac.uk/ws/files/60657582/bulk_synchronous_parallel_bvh_traversal_for_collision_detection_on_gpus_authorversion_.pdf)).
- **2019, small boxes in particle simulation.** Howard and others keep a binary tree but store its boxes as 10-bit integers. A node shrinks from 32 to 16 bytes, and neighbor search in a simple fluid runs 1.7 to 3.1 times faster than with their previous BVH code ([paper](https://www.arxiv.org/pdf/1901.08088)). This shows what compression can do without any width.
- **2026, both together for cloth.** The fast-collision-detection project publishes an 8-wide tree with 16-bit boxes for self-collision, first on Apple GPUs and then in CUDA ([README](https://github.com/LuckyIYI/fast-collision-detection)).

## ***How It Works***
---
*Drop the links, shrink the boxes, refresh one level at a time, and walk with a mask per level.*

```mermaid
flowchart LR
    A["New vertex<br/>positions"] --> B{"Tree gone<br/>stale?"}
    B -- "yes" --> C["Sort triangles,<br/>group by eight"]
    B -- "no" --> D["Keep the order"]
    C --> E["Refit boxes,<br/>leaves to root"]
    D --> E
    E --> F["One query per<br/>vertex or edge"]
    F --> G["Contact list"]
```

### A Tree With No Links

Put the triangles in an order where neighbors in the list are neighbors in space, for example by Morton code ([[Sorting and Hashing on GPUs]]). Then:

- Triangles 0 to 7 form the first bottom node, 8 to 15 the second, and so on.
- Bottom nodes 0 to 7 form the first node one level up. Repeat until one node is left.

Child $k$ of node $n$ is simply number $8n + k$ on the level below. Its parent is $n / 8$, rounded down. Nothing has to be stored.

**Worked example.** 203,522 triangles give levels of 25,441, 3,181, 398, 50, 7 and 1 nodes. That is 29,078 nodes in 6 levels, against 203,521 nodes for the binary tree.

**The catch.** Groups are cut every eight items, whether or not there is a natural gap there. A careful builder instead **collapses** a binary tree: start from a node and keep opening its largest child until there are eight. That gives tighter boxes but needs links, and with one triangle per leaf the nodes are only about half full (4.1 of 8 slots in the test below; [[Wide BVH Construction on GPUs]] shows why).

### The 96-Byte Node

Eight children, six planes each, two bytes per plane:

$$8 \times 6 \times 2 = 96 \text{ bytes}$$

The project calls its CUDA node "96-byte conservative FP16 `__half2` nodes" ([README](https://github.com/LuckyIYI/fast-collision-detection)). The boxes alone use all 96 bytes, so child positions must come from somewhere else, most likely the index as above. That last step is this note's inference.

```cuda
struct Node8 { __half2 plane[3][8]; };       // [axis][child] = (low, high)

unsigned testNode(const Node8& nd, float3 q, float r2) {
  float p[3] = {q.x, q.y, q.z};
  unsigned mask = 0;
  for (int k = 0; k < 8; k++) {
    float d2 = 0;
    for (int a = 0; a < 3; a++) {
      float lo = __low2float(nd.plane[a][k]), hi = __high2float(nd.plane[a][k]);
      float d = fmaxf(fmaxf(lo - p[a], p[a] - hi), 0.0f);
      d2 += d * d;
    }
    mask |= (d2 <= r2) << k;
  }
  return mask;
}
```

- **`Node8`** has no pointer, count or flag. Unused slots hold an inside-out box (low = +infinity, high = -infinity), which no query can hit.
- **`__low2float` and `__high2float`** widen the two halves to 32 bits ([CUDA math API](https://docs.nvidia.com/cuda/archive/13.4.2/cuda-math-api/cuda_math_api/group__CUDA__MATH____HALF__MISC.html)).
- **`d`** is how far the point lies outside the box along one axis, or 0 if inside.
- **`mask`** has bit $k$ set if child $k$ is within the radius. The rest of the walk works on this mask.

In real code the function would be marked `__device__`.

### Rounding, Position and Small Gaps

**Round outward.** A stored box must never be smaller than the real one, or contacts are missed. CUDA has the right conversions: `__float2half_rd` rounds down (for low planes) and `__float2half_ru` rounds up (for high planes). This is what "conservative" means here. See [[Certified Floating-Point Decisions on GPUs]] for the general idea.

**Keep coordinates near zero.** A 16-bit float has about 3 decimal digits. Its spacing grows with the size of the number:

| Coordinate | Spacing between 16-bit values |
|---|---|
| 0.5 to 1 m | 0.49 mm |
| 1 to 2 m | 0.98 mm |
| 8 to 16 m | 7.8 mm |

In the test below, moving the same cloth 10 m from the origin quadrupled the triangles to check, from 31 to 125 per query. Moving it 50 m raised that to 796. No contact was lost, but the tree stopped helping. The cure is to store boxes relative to the parent box or the mesh. With offsets from the parent, the count stayed at 31 everywhere, for 12 extra bytes per node.

**Do the distance test in 32 bits.** Squaring a small gap in 16 bits can give exactly zero. The smallest positive 16-bit value is about $6 \times 10^{-8}$, so any gap under about 0.17 mm, in meters, squares to nothing:

$$0.00015^2 = 2.25 \times 10^{-8} \rightarrow 0$$

The project has a change titled "fix sub-mm FP16 pruning underflow on Metal and CUDA" (PR 95). Its text could not be opened for this note, so whether it is this exact effect is unconfirmed.

### Refit, One Level at a Time

Every node of a level depends only on the level below, so each level is one parallel pass:

```cuda
// n = node index on this level. childBox/myBox hold full-precision boxes.
Box u = emptyBox();
for (int k = 0; k < 8; k++) {
  Box c = childBox[8 * n + k];               // triangles' boxes on the bottom level
  for (int a = 0; a < 3; a++)
    node[n].plane[a][k] = __halves2half2(__float2half_rd(c.lo[a]),
                                         __float2half_ru(c.hi[a]));
  u = merge(u, c);
}
myBox[n] = u;                                // input for the next level up
```

- **Each node reads eight boxes, writes one node and one union box.** No atomic counters are needed, unlike the usual binary refit, where the second child to finish must detect that it is second.
- **Carrying `myBox` in full precision** stops rounding from piling up level after level.
- **With parent-relative boxes** the loop runs twice: first find the union, then store offsets from it.

**Bytes written per refit, 203,522 triangles:**

| Tree | Nodes | Bytes per node | Total |
|---|---|---|---|
| Binary, both child boxes in the node | 203,521 | 64 | 13.0 MB |
| 8-wide collapsed, 80-byte node | 65,738 | 80 | 5.3 MB |
| 8-wide grouped, 96-byte node | 29,078 | 96 | **2.8 MB** |

The grouped tree wins twice: small nodes, and every slot full. The working boxes `myBox` add at most 0.7 MB. These totals leave out reading the vertices and making the triangle boxes, which cost the same for all three.

**Launches.** Six levels mean up to six kernel launches, each cheap but not free ([[Kernel Launch Internals and Launch Overhead]]). The top levels hold a handful of nodes, so one thread can finish them. The project describes a "3-dispatch fused refit + query" ([README](https://github.com/LuckyIYI/fast-collision-detection)).

### A Stack in One Register

An all-overlaps walk has to remember which children of each ancestor are still waiting. That is 8 bits per level. In a tree without links, the ancestors themselves need no storage, because the parent of $n$ is $n / 8$. So eight levels, enough for $8^8 \approx 16.8$ million triangles, fit in one 64-bit integer:

```cuda
uint64_t todo = testNode(root, q, r2);       // 8 bits per level, level 0 lowest
unsigned n = 0; int lvl = 0;
while (true) {
  unsigned m = (todo >> (8 * lvl)) & 0xFF;   // children still waiting here
  if (m == 0) {
    if (lvl == 0) break;                     // root is finished
    lvl--; n >>= 3; continue;                // climb: no memory read
  }
  int k = __ffs(m) - 1;                      // take the lowest waiting child
  todo &= ~(1ull << (8 * lvl + k));
  if (lvl == bottom) { testTriangle(order[8 * n + k]); continue; }
  n = 8 * n + k; lvl++;                      // go down
  todo |= (uint64_t)testNode(node[first[lvl] + n], q, r2) << (8 * lvl);
}
```

- **`todo`** replaces the stack. There is nothing in shared or local memory to overflow or spill ([[Register Pressure and Spilling]]).
- **`n >>= 3`** goes back to the parent, and its mask is still in `todo`, so the parent node is not read again.
- **`first[lvl]`** is where each level starts, a table of at most eight numbers.

Run as C++ on the CPU, this loop visited the same number of nodes and found the same contacts as an ordinary stack walk on both test scenes. A rope walk also needs almost no state ([[Escape Links and Ropes - Stackless Tree Layouts]]), but it visits children one at a time and so gives up the wide node's advantage.

### A Small Test - Reads, Boxes and Bytes

This note counted work on the CPU for two cloth scenes of about 200,000 triangles: one **crumpled** sheet, and **four sheets** lying 3 mm apart that slide in different directions. A third of the vertices each ask for all triangles within 4 mm, not counting triangles they belong to. All trees returned the same contacts. These are counts, not GPU timings.

| Tree | Node reads | Boxes tested | Bytes per query |
|---|---|---|---|
| Binary LBVH, 64-byte nodes | 74.0 and 44.4 | 148 and 89 | 4,735 and 2,839 |
| 8-wide grouped, 32-bit boxes (192 bytes) | 35.5 and 21.4 | 283 and 170 | 6,820 and 4,100 |
| 8-wide grouped, 16-bit boxes (96 bytes) | 35.9 and 21.4 | 286 and 170 | 3,450 and 2,050 |
| 8-wide grouped, 8-bit grid (64 bytes) | 36.1 and 21.5 | 288 and 171 | 2,310 and 1,370 |
| 8-wide collapsed, 8-bit grid (80 bytes) | **24.1 and 14.1** | **140 and 90** | **1,930 and 1,130** |

*First number: crumpled sheet. Second: four sheets.*

- **Reads halve with plain grouping** and fall to a third with collapsing.
- **Grouping doubles the box tests.** Its boxes are looser, and every slot is full, so every visit tests eight.
- **32-bit wide nodes cost 44% more bytes than the binary tree.** This fits the drop that Meister and Bittner measured.
- **Coarser boxes barely hurt.** Going from 32 to 8 bits adds under 2% to the reads.
- **Sixteen children per node** cut the reads further, to 24.6 and 16.1, but test 381 and 245 boxes.

The collapsed tree is best per query, and the grouped tree is best per refit. How many queries follow each refit decides between them.

### How Fast a Refit Tree Goes Stale

Same scenes, now moving. Points on the crumpled sheet move up to about 1.4 mm per frame. Neighboring sheets slide past each other by about 2.8 mm per frame, with triangles about 6 mm wide. The tree is built once, then only refit:

```mermaid
xychart-beta
    title "Node reads, refit tree / fresh tree (bars: crumpled, line: four sheets)"
    x-axis "Frames since the last rebuild" ["0", "2", "5", "10", "20"]
    y-axis "Ratio" 0 --> 7
    bar [1.0, 1.03, 1.11, 1.28, 1.70]
    line [1.0, 1.05, 1.51, 2.80, 6.27]
```

*8-wide grouped tree.*

**Width does not help here.** After 20 frames, the binary tree's ratios are 1.7 and 8.7, and the collapsed tree's are 1.6 and 8.6.

**Rebuilding every few frames is enough.** Average node reads over 32 frames, grouped tree:

| Rebuild every | Crumpled | Four sheets |
|---|---|---|
| 1 frame | 35.7 | 25.9 |
| 2 frames | 35.9 (+1%) | 26.6 (+3%) |
| 4 frames | 36.4 (+2%) | 29.1 (+12%) |
| 8 frames | 38.2 (+7%) | 36.8 (+42%) |
| 16 frames | 43.1 (+21%) | 61.2 (+136%) |

A formula for the best interval, from the cost of a rebuild, a refit and the slowdown per frame, is in [[Ray-Tracing-Core Collision Detection]]. Fixing only the worst parts of the tree is the other option ([[Treelet Restructuring and Partial BVH Repair on GPUs]]).

**Sheets that slide apart are the bad case.** A Morton-ordered group can hold triangles from two different sheets. When the sheets move, that group's box stretches to cover both. The alternative is to give each connected sheet its own subtree:

| Four sheets, node reads | Fresh | After 10 frames | After 20 | After 40 |
|---|---|---|---|---|
| Groups mix the sheets | **21.4** | 69.0 | 170 | 487 |
| One subtree per sheet | 56.8 | **55.4** | **54.4** | **51.3** |

Separate subtrees never go stale in this scene, because each sheet moves as a whole. They start 2.7 times slower, because four overlapping trees must each be searched. The project's tree uses "component-aware spatial-median splits" ([README](https://github.com/LuckyIYI/fast-collision-detection)). It does not say why, but this trade is one good reason to care about components. A sort key with the sheet number in the middle gets most of both, as [[Component-Aware Trees for Sliding and Layered Cloth]] shows.

### Nearest Contacts Still Want Order

Some solvers keep only the few closest contacts per vertex. The project scores the top four, for example. Then a close contact found early shrinks the radius and prunes the rest, just like the first hit of a ray.

Searching for the 4 nearest triangles within 20 mm, crumpled sheet, by the order in which children are visited:

| Tree | Reads, stored order | Reads, nearest child first |
|---|---|---|
| Binary | 144.7 | 46.9 |
| 8-wide grouped | 60.4 | 38.2 |
| 8-wide collapsed | 38.9 | **15.1** |

- **Order saves more than width does.** The binary tree gains 3.1 times from it.
- **The one-register stack does not know distances.** It can visit the nearest child first by sorting the mask on arrival, but it cannot skip a waiting child that has since become too far without testing it again.
- **A good first guess replaces order.** Last frame's contacts give a starting radius that is usually tight. In a binary tree, a perfect first guess made left-first and near-first walks do the same work, and it saved a near-first walk only 2% to 4% for one neighbor ([[Seeding Nearest-Neighbor Searches on GPUs]]).

### Choosing

```mermaid
flowchart TD
    A["Proximity queries on<br/>a moving mesh"] --> B{"Must every contact<br/>be found?"}
    B -- "no" --> C["Consider a hash or<br/>k-nearest sampler"]
    B -- "yes" --> D{"Tree refreshed<br/>every step?"}
    D -- "yes" --> E["8-wide grouped, no links,<br/>rebuild every few frames"]
    D -- "no: many queries<br/>per build" --> F["8-wide collapsed,<br/>8-bit boxes"]
```

This follows from counts. Time both on your own scenes before committing.

## ***Where It Is Now***
---
*As of December 2026, this note found one public head-to-head of an 8-wide tree for self-collision, and it is encouraging. Warp, libuipc and ArborX still use binary trees.*

**The project's figures on a Tesla T4,** nine scenes, summed GPU time ([README](https://github.com/LuckyIYI/fast-collision-detection), copy of Dec 8, 2026):

| Method | Time | Against its 8-wide tree |
|---|---|---|
| Approximate k-nearest (`st-knn`, hash s = 2) | 2.95 ms | 2.3x faster |
| 8-wide tree (`bvh8`, exact) | 6.79 ms | 1 |
| Exact grid hash (reference) | 16.0 ms | 2.4x slower |
| Newton / Warp (reference) | 41.8 ms | 6.2x slower |
| GIPC's LBVH, in 64-bit (reference) | 299 ms | 44x slower |

**Newer figures.** The project's leaderboard, read on December 26, 2026, uses 13 scenes. On the T4 the exact tree now takes 5.71 ms and `st-knn` with s = 2 takes 4.58 ms, so the gap shrank from 2.3 to 1.2 times. On the M5 it is 5.55 against 4.15 ms ([leaderboard](https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/LEADERBOARD.md)). The scenes changed too, so do not mix the two sets.

How to read it:

- **These are the project's own numbers.** A later change titled "independent Tesla T4 replication of Suite v3" (PR 259) exists, but its page could not be opened for this note.
- **The references are not matched trees.** The GIPC run uses 64-bit arithmetic, and the README copy of December 8 does not say how the Newton one was set up. So 6.2 times is the gap between two whole implementations, not the effect of eight children.
- **The faster method misses contacts.** On an Apple M5, over 12 scenes, `st-knn` with s = 2 finds 98.6% of the critical edge-edge contacts. These are pairs closer than half the query radius. The exact tree finds 100%. The newer 13-scene table gives `st-knn` 99.9%. In an intersection-free solver, one missed contact can let the cloth pass through itself ([[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]]).
- **Reuse has a price too.** The tree's amortized mode takes 6.2 ms instead of 8.7 ms on the M5, and critical edge-edge recall falls to 98.2%.

**The same idea in plain Warp.** A change merged on Dec 12, 2026 writes the 8-wide search in NVIDIA Warp, with no CUDA extension, 32-bit boxes, Morton grouping, packed child masks and a refit every frame. On an RTX PRO 6000 Blackwell Server Edition, over 13 scenes ([PR 196](https://github.com/LuckyIYI/fast-collision-detection/pull/196)):

| Contacts kept per item | Warp | Native | Gap |
|---|---|---|---|
| 4 | 5.56 ms | 1.23 ms | 4.5x |
| 8 | 6.27 ms | 1.42 ms | 4.4x |

- **Testing siblings together** took the Warp version from 10.9 to 5.6 ms. In other words, treating the eight children as one step was worth almost 2 times.
- **The author calls it** "a reference path, with a substantial speed gap to native BVH8". Box precision, tree shape and kernel structure all differ, so the gap cannot be split into parts.

**Elsewhere:**

| Library | Tree for collision or proximity |
|---|---|
| PhysX | Up to 32 children for triangle meshes ([header](https://codebrowser.dev/qt6/qtquick3dphysics/src/3rdparty/PhysX/source/geomutils/src/mesh/GuBV32.h.html)) |
| cuBQL | Binary by default; `WideBVH<N>` for any fixed width, by a wide builder or by collapsing every few binary levels ([README](https://github.com/NVIDIA/cuBQL), [source](https://raw.githubusercontent.com/NVIDIA/cuBQL/main/cuBQL/builder/cuda/wide_gpu_builder.h)) |
| NVIDIA Warp, libuipc, ArborX | Binary ([[Escape Links and Ropes - Stackless Tree Layouts]]) |

How many triangles or edges to put under each leaf is a separate choice, covered in [[Leaf Size for Overlap and Contact Queries]].

## ***Trade-offs & Open Problems***
---
*An 8-wide tree is a good trade when the boxes are small and the tree is refreshed often. It does not fix stale trees, and nobody has isolated how much width itself contributes on a GPU.*

| Choice | Gains | Costs |
|---|---|---|
| Grouped, no links | Smallest refit, one-register walk, trivial build | About 1.5x the reads and 2x the box tests of a collapsed tree |
| Collapsed, with links | Fewest reads and bytes per query | Extra build pass, half-empty nodes, a real stack |
| 16-bit boxes | Simple: two conversion calls | Useless far from the origin unless made relative |
| 8-bit boxes | Smallest | The grid must be recomputed at every refit |
| Mixing components | Fast when fresh | Goes stale when parts slide |
| One subtree per component | Refits well | Slow where components overlap |
| Component number inside the sort key | Fast when fresh, goes stale slowly | A cell size to choose ([[Component-Aware Trees for Sliding and Layered Cloth]]) |

- **No isolated measurement.** The fair test is the same kernel, precision and sort order with 2, 4 and 8 children on one GPU. No published one turned up.
- **Divergence is missing from the counts.** Threads of a warp finish at different times ([[Warp Divergence and Warp-Level Primitives]]). Fewer, larger steps should help, but this note did not measure it.
- **Duplicate work.** Edge-edge self-queries find each pair twice. The skip rule for binary trees needs only the highest rank below each node, and in a grouped tree that follows from the index. See [[Vertex Covers and Symmetric Self-Collision Queries]].
- **Mixed triangle sizes.** Grouping by eight ignores size. One huge triangle inflates its group and every ancestor. Both test scenes use nearly uniform triangles, so they do not show this.
- **Ray tracing hardware** walks its own wide trees for free, but only answers ray queries ([[Ray-Tracing-Core Collision Detection]]).

## ***Resources***
---
*Start with the project's README for the measurements and with Ylitie and others for the node. The rest explains one ingredient each.*

- [LuckyIYI/fast-collision-detection](https://github.com/LuckyIYI/fast-collision-detection): README with method summaries and both benchmark tables. Read as a copy retrieved on Dec 8, 2026.
- [PR 196, a pure Warp BVH8 search](https://github.com/LuckyIYI/fast-collision-detection/pull/196) (merged Dec 12, 2026): Warp against native, with recall figures.
- [Ylitie, Karras and Laine](https://research.nvidia.com/sites/default/files/publications/ylitie2017hpg-paper.pdf) (HPG 2017): the 80-byte compressed node and the collapsing method.
- [Meister and Bittner, Performance Comparison of Bounding Volume Hierarchies for GPU Ray Tracing](https://jcgt.org/published/0011/04/01/paper.pdf) (JCGT 2022): uncompressed wide trees lose.
- [Meister and others, A Survey on Bounding Volume Hierarchies for Ray Tracing](https://meistdan.github.io/publications/bvh_star/paper.pdf): refitting and when to rebuild.
- [Howard and others, Quantized bounding volume hierarchies](https://www.arxiv.org/pdf/1901.08088) (2019): 16-byte nodes for particle neighbor search.
- [Chitalu, Dubach and Komura, Bulk-synchronous parallel simultaneous BVH traversal for collision detection on GPUs](https://www.pure.ed.ac.uk/ws/files/60657582/bulk_synchronous_parallel_bvh_traversal_for_collision_detection_on_gpus_authorversion_.pdf) (I3D 2018): binary trees without links.
- [PhysX BV32 header](https://codebrowser.dev/qt6/qtquick3dphysics/src/3rdparty/PhysX/source/geomutils/src/mesh/GuBV32.h.html), as shipped in Qt Quick 3D Physics: the 32-wide node.
- [cuBQL](https://github.com/NVIDIA/cuBQL): a CUDA library with wide trees and proximity queries.
- [CUDA half-precision conversions](https://docs.nvidia.com/cuda/archive/13.4.2/cuda-math-api/cuda_math_api/group__CUDA__MATH____HALF__MISC.html): the round-down and round-up calls.
- **Not read:** the project's PRs 9 (the CUDA port), 41, 70, 95, 123, 130 and 259, its leaderboard and its source folders would not open. Its node layout, tree build and traversal are therefore known here only from the README's one-line summaries.
- The counts come from this note's own CPU model in C++, with synthetic cloth. Read them as counts of work, not timings.

## ***Related Notes***
---
*The ray tracing original, the stack-free alternatives, and the solvers that ask these queries.*

- [[Short Stacks and Wide BVH Traversal on GPUs]] — The 80-byte node, child masks and short stacks in ray tracing.
- [[Escape Links and Ropes - Stackless Tree Layouts]] — Walking a binary tree without a stack.
- [[Vertex Covers and Symmetric Self-Collision Queries]] — Finding each pair once and choosing who asks.
- [[Wide BVH Construction on GPUs]] — How to collapse a binary tree quickly, why its nodes end up half full, and when it pays.
- [[Leaf Packing and Triangle Pairs in GPU BVHs]] — Leaves with more than one triangle, and what that does to the tree above them.
- [[Approximate Contact Search on GPUs]] — The faster method that can miss contacts: what it finds, what it misses, and how to use it safely.
- [[Leaf Size for Overlap and Contact Queries]] — Groups of triangles or edges per leaf, and which groups survive sliding layers.
- [[Treelet Restructuring and Partial BVH Repair on GPUs]] — Fixing the stale parts of a refit tree, and why sliding sheets are the hard case.
- [[Component-Aware Trees for Sliding and Layered Cloth]] — Keeping sliding layers apart without paying for separate trees.
- [[GPU Tree Construction - LBVH, Radix Trees and Octrees]] — Planned: the binary trees and their refit.
- [[GPU Contact Detection for Cloth and Soft Bodies]] — Planned: the queries in a cloth solver.
- [[Seeding Nearest-Neighbor Searches on GPUs]] — Starting from last step's contacts, with counts by walk order.
- [[Ray-Tracing-Core Collision Detection]] — Fixed-function trees, and a formula for when to rebuild.
- [[Sweep and Prune Broad Phases on GPUs]] — The sort-based alternative for whole bodies.
- [[Incremental GPU Broad Phases with Found and Lost Pairs]] — Updating pairs instead of searching again.
- [[Collision-Free Line Searches in GPU IPC]] — Where refits happen inside a solver step.
- [[Per-Vertex Displacement Bounds Instead of Global CCD]] — A solver built on nearest-distance queries.
- [[Certified Floating-Point Decisions on GPUs]] — Rounding so that a rejection is always safe.
- [[Meshlet and Vertex Compression for GPU Kernels]] — Packed triangle blocks, and why moving meshes outgrow them.
