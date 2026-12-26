---
tags:
  - gpu-programming
  - kernels
  - trees
  - bvh
  - ray-tracing
  - collision-detection
aliases:
  - Treelet Restructuring
  - TRBVH
  - ATRBVH
  - BVH Repair
  - Partial BVH Rebuild
  - Tree Rotations
status: complete
sources:
  - https://research.nvidia.com/sites/default/files/pubs/2013-07_Fast-Parallel-Construction/karras2013hpg_paper.pdf
  - https://diglib.eg.org/items/01e99bbe-257a-453f-b3fb-ec8106153906/full
  - https://www.highperformancegraphics.org/wp-content/uploads/2015/Papers-Session1/apresentacao.pdf
  - https://dcgi.fel.cvut.cz/wp-content/wpallimport-dist/publications/pdf/publications-2018-meister-cgf-prbvh-paper.pdf
  - https://gpuopen.com/download/publications/HPLOC.pdf
  - https://theses.fr/2026UTLSS039/abes
  - https://www.irit.fr/STORM/site/seminar-14-04-wilhem-barbier-bvh-updates-on-the-gpu-using-adaptive-treelet-restructuring/
  - https://hwrt.cs.utah.edu/papers/hwrt_rotations.pdf
  - https://min-tang.github.io/BVH-OR/files/eg2018.pdf
  - https://techreports.cs.unc.edu/papers/06-010.pdf
  - https://dspace.kaist.ac.kr/bitstream/10203/24301/1/Selective.pdf
  - https://lup.lub.lu.se/search/files/6157592/924448.pdf
  - https://meistdan.github.io/publications/bvh_star/paper.pdf
  - https://developer.nvidia.com/blog/best-practices-for-using-nvidia-rtx-ray-tracing-updated/
  - https://developer.nvidia.com/blog/fast-ray-tracing-of-dynamic-scenes-using-nvidia-optix-9-and-nvidia-rtx-mega-geometry
  - https://nvidia.github.io/warp/stable/api_reference/_generated/warp.Bvh.html
  - https://arxiv.org/html/2611.11586v1
  - https://forums.developer.nvidia.com/t/bvh-updates-slow-on-rtx-4090-pro-6000-blackwell/359575
  - https://patents.google.com/patent/US9817919
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Treelet Is|What a Treelet Is]]
    - [[#Why Rearranging Is Safe|Why Rearranging Is Safe]]
    - [[#A Four-Leaf Example|A Four-Leaf Example]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Pick the Leaves|Pick the Leaves]]
    - [[#Find the Best Shape|Find the Best Shape]]
    - [[#The Cheaper Way - Merge Closest Pairs|The Cheaper Way: Merge Closest Pairs]]
    - [[#Covering the Whole Tree|Covering the Whole Tree]]
    - [[#What Three Rounds Buy|What Three Rounds Buy]]
    - [[#Repair Only Where It Hurts|Repair Only Where It Hurts]]
    - [[#Locks That Settle Conflicts|Locks That Settle Conflicts]]
    - [[#A Test - Which Treelets to Pick|A Test: Which Treelets to Pick]]
    - [[#What a Treelet Costs|What a Treelet Costs]]
    - [[#Repair Against Periodic Rebuilds|Repair Against Periodic Rebuilds]]
    - [[#Wide Trees Are Harder|Wide Trees Are Harder]]
    - [[#Choosing|Choosing]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A search tree over moving objects gets worse every frame. You can rebuild it, or fix small pieces of it. This note explains how the fixing works on a GPU and when it is worth doing.*

- **A treelet is a small patch of a tree,** usually with 7 to 20 leaves. Restructuring finds a better shape for the patch and leaves everything below and above it alone.
- **It began as a way to build good trees.** Three rounds of 7-leaf treelets took a fast but rough tree from 69% to 96% of the ray speed of a slow, careful CPU build ([Karras and Aila, 2013](https://research.nvidia.com/sites/default/files/pubs/2013-07_Fast-Parallel-Construction/karras2013hpg_paper.pdf)).
- **As a builder it has been overtaken.** On one 2022 GPU, H-PLOC builds a tree of about the same quality 2.8 to 3.6 times faster than treelet restructuring does ([Benthin and others, 2024](https://gpuopen.com/download/publications/HPLOC.pdf)).
- **As a repair tool it depends on how local the damage is.** In this note's test, repairing the 500 worst patches per frame kept a scene of 300 drifting objects within about 20% of a fresh tree, if it started from a good one. For sheets of cloth sliding past each other, rebuilding every few frames was better.
- **Choosing the right patches matters most.** Picking those whose box has *grown* most since they were last fixed worked best of four rules in the test.
- **Parallel repairs need a conflict rule.** An atomic maximum on each node lets the most useful repair win, and gives the same tree on every run.

## ***The Problem***
---
*Refitting is cheap but lets the tree decay. Rebuilding restores it but touches every triangle. Repair tries to pay only for the part that went bad.*

A **bounding volume hierarchy (BVH)** is a tree of boxes around objects. When objects move, there are two standard answers:

- **Refit:** keep the tree's shape and recompute the boxes from the leaves up. Answers stay correct. But objects that were neighbors when the tree was built may drift apart, and the box that holds both then grows.
- **Rebuild:** sort everything again and make a new tree ([[Wide BVH Construction on GPUs]]).

How bad does refitting get? This note moved three scenes for 60 frames and counted how many inner nodes a search visits:

| Scene, about 200,000 triangles | Fresh tree | Refit only, frame 20 | Refit only, frame 60 |
|---|---|---|---|
| Four sheets of cloth sliding past each other | 65 | 218 | 740 |
| 300 bumpy spheres drifting through a room | 47 | 89 | 286 |
| Confetti: every triangle flies its own way | 24 | 89 | 752 |

The damage differs in *kind*. The spheres each move as a whole, so the subtree inside each sphere stays perfect and only the few hundred nodes joining the spheres go bad. In the confetti every node goes bad. That difference decides whether repair can work.

## ***Foundations***
---
*Three ideas carry the rest: what the patch is, why changing it breaks nothing outside, and what "better" means.*

### What a Treelet Is

Take any inner node as the **treelet root**. Follow the tree down for a few levels and stop. The nodes where you stop are the **treelet leaves**. Each may be a real triangle or the top of a huge subtree. It makes no difference, because the subtree moves as one piece.

A treelet with $n$ leaves always has $n-1$ inner nodes, root included. Restructuring reuses exactly those $n-1$ nodes, so no memory is allocated.

```mermaid
flowchart TD
    R["Treelet root"] --> A["inner"]
    R --> B["inner"]
    A --> L1["leaf: 40,000 triangles"]
    A --> L2["leaf: 1 triangle"]
    B --> C["inner"]
    B --> L3["leaf: 900 triangles"]
    C --> L4["leaf: 12 triangles"]
    C --> L5["leaf: 5,000 triangles"]
```

*Five leaves, four inner nodes. Only the arrows may change.*

### Why Rearranging Is Safe

- **Below:** the leaves and their subtrees are not touched.
- **Above:** the root's box is the union of all treelet leaves. The same leaves give the same union, whatever the shape. So the root's box does not change, and neither does any box above it.

This second point is what makes repair cheap. A normal edit to a BVH has to update boxes all the way to the top. This one never does. And since a union only takes minimums and maximums, which floating point computes exactly, the root's box comes out bit for bit the same.

### A Four-Leaf Example

The **surface area heuristic (SAH)** says that a box is visited in proportion to its surface area. So the cost of a treelet is the sum of the areas of its inner nodes, and a repair is good if that sum drops.

Use one dimension to keep it small, with length in place of area. Two sheets have slid by ten units. The tree still pairs what used to be neighbors:

| | Pairs | Inner lengths | Sum with root |
|---|---|---|---|
| Before | {0–1, 10–11} and {1–2, 11–12} | 11 and 11 | 34 |
| After | {0–1, 1–2} and {10–11, 11–12} | 2 and 2 | 16 |

The root spans 0 to 12 in both cases. The cost more than halves, and nothing outside the patch notices.

## ***How We Got Here***
---
*Repair is older than GPU ray tracing. Treelets then turned it into a building method, and faster builders have since pushed it back to being a repair method.*

- **2006, repair for collision.** Larsson and Akenine-Möller mark nodes whose children have drifted apart during a refit, and rebuild those subtrees only when a search reaches them ([paper](https://lup.lub.lu.se/search/files/6157592/924448.pdf)).
- **2006, a decay meter.** Lauterbach and others compare each box's area with the sum of its children's areas, now against at build time. They average the change over the tree and rebuild when it passes 0.4 ([report](https://techreports.cs.unc.edu/papers/06-010.pdf)).
- **2007, only where it pays.** Yoon, Curtis and Manocha find pairs of overlapping nodes and rebuild a pair if the expected gain exceeds the expected cost. On an exploding model of 252,000 triangles this was 11 times faster than refitting alone, on one CPU thread ([paper](https://dspace.kaist.ac.kr/bitstream/10203/24301/1/Selective.pdf)).
- **2012, rotations.** Kopta and others swap a child with a grandchild on the other side whenever that lowers the cost, in the same pass as the refit. The combined pass took about 1.5 to 2 times as long as a refit on a CPU. An unoptimized version on a GTX 480 matched a full GPU rebuild, at 4.7 ms against 4.8 ms ([paper](https://hwrt.cs.utah.edu/papers/hwrt_rotations.pdf)).
- **2013, treelets.** Karras and Aila restructure 7-leaf patches over the whole tree, about 40 million triangles per second on a GTX Titan.
- **2015, larger patches.** Domingues and Pedrini replace the exact search by greedy merging. It needs about 30% less time for the same quality ([abstract](https://diglib.eg.org/items/01e99bbe-257a-453f-b3fb-ec8106153906/full)). The method is called **ATRBVH**.
- **2018, move nodes anywhere.** Meister and Bittner let every node look for a better parent in the whole tree, in parallel, with atomic locks. Quality is the best of all these, but builds take seconds ([paper](https://dcgi.fel.cvut.cz/wp-content/wpallimport-dist/publications/pdf/publications-2018-meister-cgf-prbvh-paper.pdf)).
- **2023 to 2026, sampled treelets.** Barbier and Paulin restructure only a chosen few treelets per frame, and extend the idea to wide trees ([thesis record](https://theses.fr/2026UTLSS039/abes)).

## ***How It Works***
---
*First the patch itself: choose its leaves, find its best shape. Then two ways to use it: sweep the whole tree, or hit only the worst spots. Then the price.*

### Pick the Leaves

Karras and Aila grow the patch from its root:

1. Start with the root's two children as leaves.
2. Take the leaf with the largest surface area. Replace it by its two children.
3. Repeat until there are $n$ leaves.

Large boxes are the ones that cost most, so this spends the patch where a change can save most. It is the same rule that the greedy collapse uses in [[Wide BVH Construction on GPUs]].

### Find the Best Shape

Seven leaves can be joined into a binary tree in $(2n-3)!! = 10{,}395$ ways. Trying them all from scratch repeats most of the work. **Dynamic programming** solves each *subset* of leaves once and reuses it.

Write a subset as a 7-bit number. The best cost of joining subset $s$ is

$$C(s) = \text{area}(s) + \min_{p \subset s} \big[ C(p) + C(s \setminus p) \big]$$

In plain words: some split of $s$ into two halves comes last. Its cost is the box around everything, plus the best cost of each half. Single leaves cost nothing, since they are not changed.

```cuda
float C[128];  uint8_t split[128];           // one entry per subset of 7 leaves
for (uint32_t s = 1; s < 128; s++) {
  uint32_t low = s & -s, rest = s ^ low;     // lowest leaf, and the others
  if (rest == 0) { C[s] = 0; continue; }     // a single leaf
  float best = INFINITY;
  for (uint32_t p = rest; p; p = (p - 1) & rest) {   // every subset of "rest"
    float c = C[p] + C[s ^ p];               // both halves already solved
    if (c < best) { best = c; split[s] = p; }
  }
  C[s] = area[s] + best;                     // area[] was filled beforehand
}
```

- **Counting `s` upward is enough.** Every proper subset of `s` is a smaller number, so its cost is ready.
- **`low` always stays on the other side.** That skips mirror images, since "A and B" is the same split as "B and A".
- **`(p - 1) & rest`** steps through all subsets of `rest` without a list.
- **`split`** is read from the top afterwards to write the new child pointers.

**How much work?** The inner loop runs 966 times per treelet, as the paper says and as this note's program counted. The paper gives about 1.15 million calls for plain recursion.

**On a warp.** One warp of 32 threads handles one treelet. Subsets of the same size do not depend on each other, so sizes 2 to 5 run in five fixed rounds, with 10 to 32 lanes busy. The arrays take 636 bytes of [[Shared Memory and Bank Conflicts|shared memory]].

**Why seven?** The authors report that six leaves build 30% to 40% faster but miss important changes, and that eight nearly triple the build time for little gain. This note's counts agree on the work:

| Leaves | Inner loop runs per triangle, three rounds | SAH, spheres (start 74.6) |
|---|---|---|
| 5 | 53 | 64.3 |
| 6 | 150 | 63.3 |
| **7** | 411 | 62.6 |
| 8 | 1,133 | 62.0 |

### The Cheaper Way - Merge Closest Pairs

ATRBVH drops the exact search. It joins the two leaves whose common box is smallest, then repeats until one is left. Distances sit in a small triangular table, so each merge only recomputes one row. The slides use 9 leaves and accept a new shape only if it lowers the cost ([slides](https://www.highperformancegraphics.org/wp-content/uploads/2015/Papers-Session1/apresentacao.pdf)).

| | Exact | Greedy merging |
|---|---|---|
| Work per treelet | Grows about 3 times per extra leaf | Grows with the square or cube of the size |
| Practical size | 7 | 9 to 20 |
| Result | Best shape for the patch | Usually close |

On a GTX 770 it took 69.5% of the exact method's time on average, and traced at 99.7% of its speed. The authors had to write their own version of the exact method, which was about 3 times slower than the published one. In this note's test, two rounds with 9 or 15 leaves came within about 1% of the cost after three exact rounds.

### Covering the Whole Tree

Two treelets that share a node cannot be changed at once. Karras and Aila avoid this by order. Threads start at the triangles and climb. An atomic counter on each node stops the first thread to arrive and lets the second go on. So when a thread reaches a node, both subtrees below it are finished and nobody else is in there.

- **Who gets a treelet.** Every node with at least $\gamma$ triangles below it. $\gamma$ starts at 7 and doubles each round. A tree over $m$ triangles has at most $2m/\gamma - 1$ such nodes, so later rounds are cheaper.
- **Rounds.** Three. More help little.
- **What the counter must also do.** The second thread reads boxes that the first one wrote, so the counter update has to publish them ([[CUDA Memory Model and Atomics]]).

**The weak point is the top.** The number of busy threads shrinks on every level. Barbier's introduction says this limit makes existing treelet methods "uncompetitive with efficient build algorithms" ([thesis record](https://theses.fr/2026UTLSS039/abes)).

### What Three Rounds Buy

Published averages over 20 scenes, relative to a careful CPU build ([Table 3](https://research.nvidia.com/sites/default/files/pubs/2013-07_Fast-Parallel-Construction/karras2013hpg_paper.pdf)):

| Tree | SAH cost | Ray speed | Build, 10-million-triangle San Miguel |
|---|---|---|---|
| Sorted-key tree (LBVH) | 131.5% | 69.4% | 74 ms |
| Three treelet rounds on top | 94.4% | 96.0% | 274 ms |

This note's own count, on simple synthetic scenes, found less to gain:

| | SAH, spheres | Nodes per ray | SAH, sheets | Nodes per overlap search |
|---|---|---|---|---|
| LBVH | 74.6 | 46.6 | 36.8 | 65.0 |
| After round 1 | 64.3 | 42.3 | 35.2 | 62.6 |
| After round 2 | 62.9 | 41.5 | 34.9 | 62.2 |
| After round 3 | 62.6 | 41.4 | 34.9 | 62.2 |
| Three passes of rotations | 70.2 | 44.2 | 36.3 | 64.3 |

Most of the gain comes in the first round, which fits the paper. Rotations see only one swap at a time and stop early.

### Repair Only Where It Hurts

For an animated scene, sweeping the whole tree every frame is wasteful, because most patches are fine. **Sampling** picks a fixed number of roots per frame, those most likely to gain. A seminar abstract by Barbier describes the same goal: a small number of treelets, focused on degraded regions ([IRIT](https://www.irit.fr/STORM/site/seminar-14-04-wilhem-barbier-bvh-updates-on-the-gpu-using-adaptive-treelet-restructuring/)).

The full method was not readable for this note. What follows is this note's own version of the idea, built to see what matters:

```mermaid
flowchart LR
    A["Refit all boxes"] --> B["Score every node,<br/>keep the best K"]
    B --> C["Form treelets,<br/>find best shapes<br/>(read only)"]
    C --> D["Lock: atomic max<br/>on each inner node"]
    D --> E["Winners write<br/>new pointers"]
    E --> F["Search"]
```

Each box is a separate kernel, so nobody reads a pointer while someone else writes it.

**The budget is fixed.** $K$ treelets cost the same in a calm frame and in a wild one. That is the main attraction for real-time work: no frame gets a sudden full rebuild.

### Locks That Settle Conflicts

Sampled roots can sit right above each other, so their patches overlap. The rule here follows the locks of Meister and Bittner, whose key holds the gain in its high bits and the node number in its low bits:

```cuda
// after planning: gain[i] > 0 is the SAH saved by treelet i, root[i] its root
uint64_t key = ((uint64_t)floatBits(gain[i]) << 32) | root[i];
for (int j = 0; j < 6; j++)                  // the 6 inner nodes of a 7-leaf treelet
  atomicMax(&lock[inner[i][j]], key);

// next kernel: a treelet may write only if it holds all of its locks
bool mine = true;
for (int j = 0; j < 6; j++) mine &= (lock[inner[i][j]] == key);
if (mine) writeNewShape(i);
```

- **Positive floats sort like integers,** so a larger gain is a larger key.
- **The root number breaks ties,** so two keys are never equal.
- **`atomicMax`** leaves the best claim on each node, in whatever order threads arrive.
- **`lock`** is set to zero before each round.
- **Losers do nothing** and stay candidates for the next frame.

**Which nodes to lock?** Only the inner ones. A treelet's leaf may be the root of another treelet. One of them rewrites that node's parent pointer, the other its two child pointers, and its box does not change. So they do not collide. The winner should skip writing the root's box, since a neighbor may be reading it.

**Same tree every run.** A maximum does not depend on order, so the set of winners is fixed by the scene. This note ran ten frames with 1, 2, 4 and 8 CPU threads and got identical trees each time. Many builders hand out nodes with counters and cannot promise that ([[Deterministic and Batch-Invariant Kernels]]).

**How often do they collide?** The better the selection, the more it clusters. With $K = 8{,}000$ on the sheets, 4,224 treelets per frame had something to gain and 1,568 got their locks. With random roots it was 1,333 of 1,478. A second locking round in the same frame would use the losers. It is not tested here.

### A Test - Which Treelets to Pick

Same three scenes, 60 frames, starting from a good tree. Each frame does a refit, then the repair. The numbers are inner nodes visited per search, averaged over seven sampled frames. These are counts from a CPU model, not GPU timings.

**Four ways to score a node, 2,000 treelets per frame:**

| Score | Sheets | Spheres |
|---|---|---|
| No repair | 368 | 145 |
| Random | 207 | 93 |
| Largest box | 334 | 55 |
| Lauterbach's ratio, against its value at the last fix, times area | 332 | 88 |
| **Growth in area since the last fix** | **107** | **53** |

- **Largest box** works when the damage is near the top, as with the spheres. On the sheets the damage is at the bottom, and it keeps repairing the wrong nodes.
- **The ratio** is a fine meter for the whole tree but a poor guide to single nodes. If a box and its children all grow together, the ratio does not move.
- **Growth** needs one stored number per node: its area when it was last checked. If a repair finds nothing better, store the new area too, or the same hopeless node is picked every frame.

**Repairing everything against repairing some:**

| Per frame, after the refit | Treelets | Sheets | Spheres | Confetti |
|---|---|---|---|---|
| Nothing | 0 | 368 | 145 | 269 |
| One pass of rotations | 0 | 214 | 79 | 202 |
| 500 by growth | 500 | 246 | 54 | 238 |
| 2,000 by growth | up to 2,000 | 107 | 53 | 180 |
| 8,000 by growth | up to 8,000 | 75 | 53 | 119 |
| One full round | about 48,000 | 70 | 51 | 74 |
| Rebuild (LBVH) | 0 | **62** | **46** | **22** |

- **Spheres:** 500 treelets do almost all that can be done.
- **Sheets:** it takes 8,000, about 4% of the triangles, every frame.
- **Confetti:** nothing keeps up. When every triangle goes its own way, there is no old structure worth saving.
- **A rebuild always gave the best tree.** Repair only ever finds the nearest improvement, so it settles for less.

### What a Treelet Costs

To compare repair with rebuilding, express one treelet in "triangles of a rebuild". These are estimates by this note, from published timings and its own treelet counts.

**GTX Titan, 2013, 7 leaves.** Dragon has 870,000 triangles. The three rounds take 17.0 ms. At about 0.4 treelets per triangle that is 350,000 treelets, or 49 ns each. A plain LBVH of the same model takes 7 ms, or 8 ns per triangle.

$$\frac{49 \text{ ns}}{8 \text{ ns}} \approx 6 \text{ triangles per treelet}$$

**Radeon 7900 XT, 2022, 20 leaves.** San Miguel has 10 million triangles. One ATRBVH round adds about $23.9 - 1.6 = 22.3$ ms to the binary build. At about 0.08 treelets per triangle that is 28 ns each. A complete LBVH build with conversion to 4-wide nodes takes 9.88 ms, or 1 ns per triangle.

$$\frac{28 \text{ ns}}{1 \text{ ns}} \approx 28 \text{ triangles per treelet}$$

So builders got about 8 times faster between these two results, and treelets less than twice as fast per patch. The patches are larger in the second case, so the comparison is loose. The direction is clear all the same: **repair has become more expensive relative to rebuilding.**

One consequence: a full round per frame, 48,000 treelets for 205,000 triangles, costs as much as 1.4 rebuilds even by the kinder 2013 figure. And it gives a worse tree. A full sweep makes sense once, on a tree that will be kept, not every frame.

### Repair Against Periodic Rebuilds

The honest rival is not "rebuild every frame" but "refit, and rebuild every few frames". Here are both over 64 frames, starting from an LBVH. Cost is a share of one full rebuild per frame, at 6 and at 25 triangles per treelet. It leaves out the refit, which all need, and the scoring pass, which only repair needs.

**Spheres:**

| Per frame | Nodes, average | Nodes, worst frame | Cost at 6 | Cost at 25 |
|---|---|---|---|---|
| Rebuild every 4 frames | 48.8 | 53.0 | 25% | 25% |
| Rebuild every 8 | 53.4 | 64.4 | 13% | 13% |
| Rebuild every 16 | 63.5 | 92.9 | 6% | 6% |
| 500 treelets | 62.6 | 69.6 | 1.4% | 6% |
| 2,000 treelets | 55.7 | 59.0 | 6% | 23% |
| 2,000, and rebuild every 16 | 50.7 | 54.1 | 12% | 29% |

**Sheets:**

| Per frame | Nodes, average | Nodes, worst frame | Cost at 6 | Cost at 25 |
|---|---|---|---|---|
| Rebuild every 4 frames | 67.5 | 80.1 | 25% | 25% |
| Rebuild every 8 | 78.8 | 107.7 | 13% | 13% |
| Rebuild every 16 | 108.5 | 198.8 | 6% | 6% |
| 2,000 treelets | 135.6 | 185.1 | 6% | 24% |
| 8,000 treelets | 78.9 | 95.9 | 23% | 98% |
| 2,000, and rebuild every 8 | 76.4 | 102.1 | 18% | 34% |

Compare rows of similar cost:

- **Spheres, cheap treelets:** repair wins. For 12% to 13%, repair with rare rebuilds visits 50.7 nodes and rebuilding every 8 frames visits 53.4. The worst frame is 16% better.
- **Spheres, expensive treelets:** a draw at 6%, except that the worst frame is 25% better with repair. At about 25%, rebuilding wins.
- **Sheets:** rebuilding wins on average wherever the costs are close.

**Repair shines when little moves.** With only 15 of the 300 spheres moving, repair needed about 180 treelets per frame. That held the search at 48.0 nodes, with refitting alone at 52.8 and still rising. The cost was 0.5% to 2% of a rebuild. Rebuilding every 16 frames gave 47.5 for 6%. The larger the still part of the scene, the better this looks, because rebuild cost follows the *size* of the scene and repair cost follows the *change*.

### Wide Trees Are Harder

GPUs prefer to search trees with 4 or 8 children per node ([[Short Stacks and Wide BVH Traversal on GPUs]]). Barbier's introduction says that carrying treelet restructuring over to compressed wide trees raises difficulties, which a chapter of the thesis solves. That chapter could not be read. From the usual 80-byte node layout, this note would expect at least three:

- **Children must sit side by side.** A compressed node stores one address for all its inner children. Moving one subtree to another parent means copying nodes so that both families are contiguous again.
- **The number of nodes can change.** A binary treelet always keeps $n-1$ inner nodes. A wide one may need fewer or more, so memory must be found or left unused.
- **Boxes are stored on a grid.** The 8-bit coordinates are relative to the node's own box, so every changed node has to be encoded again.

The simple way out is to keep the binary tree, repair that, and convert again. But conversion touches the whole tree and is now one of the larger costs of a build, so this throws away much of the saving.

### Choosing

```mermaid
flowchart TD
    A["Objects moved"] --> B{"Search counts still<br/>near the fresh tree?"}
    B -- yes --> C["Refit only"]
    B -- no --> D{"Is the damage local?<br/>Few movers, or rigid parts"}
    D -- "no: everything shifts" --> E["Rebuild every<br/>few frames"]
    D -- yes --> F{"Can you afford a<br/>rebuild spike?"}
    F -- yes --> G["Rebuild every<br/>few frames: simpler"]
    F -- no --> H["Refit, repair the K<br/>most-grown patches,<br/>rare rebuilds"]
```

- **First try the simple thing.** Rebuilding on a schedule needs no new code. [[Ray-Tracing-Core Collision Detection]] has a formula for the interval.
- **Rigid objects need no repair at all** if each has its own tree and a small top tree is rebuilt every frame. The spheres in this test are the case where someone put everything into one tree.
- **Connected sheets** can also get a subtree each ([[8-Wide BVHs for Collision and Overlap Queries]]), or a sheet number inside the sort key, which starts faster ([[Component-Aware Trees for Sliding and Layered Cloth]]).

## ***Where It Is Now***
---
*As of December 2026, the public tools checked here offer refit or rebuild, and nothing in between. Repair is a research topic again, now aimed at wide trees.*

**The builder race is over for now.** Same GPU (Radeon 7900 XT), total time to a 4-wide tree. "Path tracing" is time relative to the best known tree, so lower is better ([Table 1](https://gpuopen.com/download/publications/HPLOC.pdf)):

| Scene | Triangles | LBVH | ATRBVH, 20 leaves | H-PLOC | Path tracing: LBVH / ATRBVH / H-PLOC |
|---|---|---|---|---|---|
| Sponza | 0.3 million | 0.66 ms | 2.65 ms | **0.74 ms** | 1.28 / 1.11 / 1.11 |
| Hairball | 2.9 million | 2.36 ms | 8.23 ms | **2.65 ms** | 1.08 / 1.04 / 1.04 |
| Bistro | 3.8 million | 3.82 ms | 14.5 ms | **4.38 ms** | 1.28 / 1.08 / 1.07 |
| San Miguel | 10 million | 9.88 ms | 32.3 ms | **11.45 ms** | 1.37 / 1.18 / 1.17 |
| Powerplant | 12.7 million | 11.46 ms | 35.2 ms | **12.71 ms** | 1.30 / 1.10 / 1.13 |

The authors put the treelet method's cost down to redundant work, since its patches overlap a lot. The "best known tree" in that table comes from parallel reinsertion, which took 0.6 to 38 seconds.

- **NVIDIA's advice for games** is to update for small deformations, rebuild everything from time to time because decay is hard to detect, and spread the rebuilds over several frames ([blog](https://developer.nvidia.com/blog/best-practices-for-using-nvidia-rtx-ray-tracing-updated/), 2022, last changed in 2023).
- **NVIDIA Warp 1.20** (Nov 30, 2026) has `refit()`, which keeps the shape, and `rebuild()`, which redoes the whole tree in place, with only the sorted-key builder on the GPU. Its page describes no partial repair ([docs](https://nvidia.github.io/warp/stable/api_reference/_generated/warp.Bvh.html)).
- **Research code still uses a plain schedule.** FastGRT, a November 2026 system for training 3D Gaussian scenes with ray tracing, refits every step and rebuilds every 16 once the number of Gaussians is fixed ([paper](https://arxiv.org/html/2611.11586v1)).
- **Collision detection tried repair on GPUs in 2018.** Wang and others rebuild only subtrees that generate many useless tests, and judge that from counts they already keep. The check takes under 5% of the time. They also report that restructuring had a "relatively small effect" on their benchmarks ([paper](https://min-tang.github.io/BVH-OR/files/eg2018.pdf)).
- **Hardware takes another road.** OptiX 9 builds trees over prepared clusters of triangles. NVIDIA says this speeds up rebuilding dense meshes by about ten times against one flat tree. It gives no comparison with refitting ([blog](https://developer.nvidia.com/blog/fast-ray-tracing-of-dynamic-scenes-using-nvidia-optix-9-and-nvidia-rtx-mega-geometry)).
- **Do not assume that an update is cheap. Measure it.** A forum user timed the first OptiX update of a 67-million-triangle tree at 9.1 seconds on an RTX 4090, against 0.12 seconds for the build. Later updates were fast. No cause had been found in the copy read here ([forum](https://forums.developer.nvidia.com/t/bvh-updates-slow-on-rtx-4090-pro-6000-blackwell/359575)).

## ***Trade-offs & Open Problems***
---
*Each method pays in a different coin: search speed, build time, code, or uneven frames.*

| Method | Cost per frame | Tree quality | Catch |
|---|---|---|---|
| Refit only | Lowest, fixed | Decays | Can become many times slower to search |
| Refit and rotate | About 1.5 to 2 times a refit (CPU) | Decays more slowly | Sees one swap at a time |
| Sampled treelets | Fixed, you choose it | Good if damage is local | Scoring, planning, locks; settles below a fresh tree |
| Full treelet round | More than a fast rebuild | Good | Little reason to do it every frame |
| Rebuild every few frames | Low on average, with spikes | Best on average | Worst frame just before the rebuild |
| Rebuild every frame | Highest | Best | Usually more than is needed |

- **No GPU timing for sampled repair was found.** The cost figures here are built from other methods' timings. The planning step is uneven, and the scoring pass reads every node, about as much as a refit. Both need measuring.
- **When should the budget grow?** A fixed $K$ is wasteful in calm frames and too small in wild ones. The scores are already computed, so counting the nodes above a threshold would be a natural control.
- **Local optimum.** Repair improves what is there. Mixing in rare full rebuilds helped in the tests, and a rebuild in the background could replace the spike.
- **Things that hang on node numbers.** Repair rewires nodes, so cached search fronts and escape links in the patch become invalid ([[Escape Links and Ropes - Stackless Tree Layouts]]). A refit keeps them all.
- **Ray tracing hardware** hides the tree, so none of this can be applied there. Only the vendor could.
- **Patents.** NVIDIA holds patents on treelet restructuring, the greedy version included ([example](https://patents.google.com/patent/US9817919)). Worth a check before shipping it.

## ***Resources***
---
*Karras and Aila explain the treelet best. Read the H-PLOC tables next, to see why it is no longer how trees are built.*

- [Karras and Aila, Fast Parallel Construction of High-Quality BVHs](https://research.nvidia.com/sites/default/files/pubs/2013-07_Fast-Parallel-Construction/karras2013hpg_paper.pdf) (HPG 2013): treelet formation, dynamic programming, warp schedule, all Titan timings used here.
- Domingues and Pedrini, ATRBVH (HPG 2015): [abstract](https://diglib.eg.org/items/01e99bbe-257a-453f-b3fb-ec8106153906/full) and [slides](https://www.highperformancegraphics.org/wp-content/uploads/2015/Papers-Session1/apresentacao.pdf). The paper itself would not load, so details come from the slides.
- [Meister and Bittner, Parallel Reinsertion](https://dcgi.fel.cvut.cz/wp-content/wpallimport-dist/publications/pdf/publications-2018-meister-cgf-prbvh-paper.pdf) (2018): atomic-maximum locks that settle conflicts by gain.
- [Benthin and others, H-PLOC](https://gpuopen.com/download/publications/HPLOC.pdf) (2024): the fair comparison on one modern GPU.
- [Barbier's thesis record](https://theses.fr/2026UTLSS039/abes) (March 2026) and an earlier [seminar abstract](https://www.irit.fr/STORM/site/seminar-14-04-wilhem-barbier-bvh-updates-on-the-gpu-using-adaptive-treelet-restructuring/): sampled treelets with conflict resolution, for wide trees.
- [Kopta and others, Fast, Effective BVH Updates for Animated Scenes](https://hwrt.cs.utah.edu/papers/hwrt_rotations.pdf) (2012): rotations during the refit.
- [Yoon, Curtis and Manocha, Selective Restructuring](https://dspace.kaist.ac.kr/bitstream/10203/24301/1/Selective.pdf) (2007), [Lauterbach and others](https://techreports.cs.unc.edu/papers/06-010.pdf) (2006) and [Larsson and Akenine-Möller](https://lup.lub.lu.se/search/files/6157592/924448.pdf) (2006): the early repair ideas and decay meters.
- [Wang and others, BVH ordering and restructuring](https://min-tang.github.io/BVH-OR/files/eg2018.pdf) (2018): repair inside GPU collision detection.
- [Meister and others, A Survey on BVHs for Ray Tracing](https://meistdan.github.io/publications/bvh_star/paper.pdf) (2021): a map of the optimization methods.
- [NVIDIA's RTX best practices](https://developer.nvidia.com/blog/best-practices-for-using-nvidia-rtx-ray-tracing-updated/), the [OptiX 9 cluster post](https://developer.nvidia.com/blog/fast-ray-tracing-of-dynamic-scenes-using-nvidia-optix-9-and-nvidia-rtx-mega-geometry), [Warp's BVH page](https://nvidia.github.io/warp/stable/api_reference/_generated/warp.Bvh.html) and [FastGRT](https://arxiv.org/html/2611.11586v1): practice in 2026.
- **Not read:** the full text of Barbier's thesis. The copy that the author's page links to is behind an access check. So its method and results are not described here beyond the introduction.
- The counts come from this note's own CPU model in C++, with three synthetic scenes of about 200,000 triangles, binary trees and one triangle per leaf. The repair scheme ran on CPU threads, never on a GPU.

## ***Related Notes***
---
*Where the trees come from, how they are searched, and the parallel patterns that repair relies on.*

- [[Wide BVH Construction on GPUs]] — The fast builders that repair has to beat.
- [[Leaf Packing and Triangle Pairs in GPU BVHs]] — Grouping at the leaves instead of in the middle of the tree.
- [[8-Wide BVHs for Collision and Overlap Queries]] — How fast a refit tree goes stale, and one subtree per component.
- [[Leaf Size for Overlap and Contact Queries]] — Fixed patches in the leaves, so that only a small tree above needs rebuilding.
- [[Short Stacks and Wide BVH Traversal on GPUs]] — The wide node that makes repair harder.
- [[Escape Links and Ropes - Stackless Tree Layouts]] — Links that a repair would break.
- [[Ray-Tracing-Core Collision Detection]] — Refit or rebuild when the driver owns the tree.
- [[Vertex Covers and Symmetric Self-Collision Queries]] — Self-collision searches that run on these trees.
- [[Collision-Free Line Searches in GPU IPC]] — A solver that refits many times per step.
- [[GPU Tree Construction - LBVH, Radix Trees and Octrees]] — Planned: the binary builders in detail.
- [[Component-Aware Trees for Sliding and Layered Cloth]] — Avoiding the damage in the sheet scene by changing the sort key.
- [[Cluster Acceleration Structures for Dynamic Geometry]] — Planned: the hardware route.
- [[Parallel Graph Coloring, MIS and Matching on GPUs]] — Picking a set of non-overlapping patches is an independent-set problem.
- [[CUDA Memory Model and Atomics]] — Publishing boxes through a counter, and atomic maximum.
- [[Deterministic and Batch-Invariant Kernels]] — Why order-independent choices give the same tree each run.
- [[Shared Memory and Bank Conflicts]] — Where a warp keeps its 127 subsets.
- [[Incremental Recoloring for Changing Scatter Patterns]] — The same question for colorings: patch the old one or start over.
- [[Changing Contact Filters While a Simulation Runs]] — Repairing group ids in nodes when the shapes have not moved.
- [[Incremental Sorting of Slowly Changing Keys on GPUs]] — The same reuse question for the Morton sort that feeds a build.
