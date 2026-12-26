---
tags:
  - gpu-programming
  - libraries
  - collision-detection
  - bvh
  - self-collision
  - physics-simulation
  - data-layout
aliases:
  - BVH Leaf Size for Collision
  - bvh_leaf_size
  - Clustered BVH
  - Edge Clusters
  - Triangle Patches for Collision
status: complete
sources:
  - https://github.com/newton-physics/newton/issues/5976
  - https://nvidia.github.io/warp/v1.20/api_reference/_generated/warp.Bvh.html
  - https://nvidia.github.io/warp/latest/api_reference/_generated/warp.Mesh.html
  - https://github.com/NVIDIA/warp/discussions/1067
  - https://nvidia.github.io/warp/v1.18/project/changelog.html
  - https://www.arxiv.org/pdf/1901.08088
  - https://par.nsf.gov/servlets/purl/10078947
  - https://nvidia-omniverse.github.io/PhysX/physx/5.5.1/_api_build/structPxBVH34MidphaseDesc.html
  - https://jrouwe.github.io/JoltPhysics/class_mesh_shape_settings.html
  - https://gamma.cs.unc.edu/CDCD/main.pdf
  - https://jcgt.org/published/0004/01/01/paper-lowres.pdf
  - https://www.arxiv.org/pdf/2411.11244
  - https://www.pure.ed.ac.uk/ws/files/60657582/bulk_synchronous_parallel_bvh_traversal_for_collision_detection_on_gpus_authorversion_.pdf
  - https://arxiv.org/pdf/2006.09167
  - https://arxiv.org/pdf/1106.1900
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Bigger Leaf Changes|What a Bigger Leaf Changes]]
    - [[#The Break-Even Price|The Break-Even Price]]
    - [[#Three Ways to Form a Group|Three Ways to Form a Group]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Test Setup|Test Setup]]
    - [[#One Vertex Against Many Triangles|One Vertex Against Many Triangles]]
    - [[#When Is a Bigger Leaf Worth It|When Is a Bigger Leaf Worth It]]
    - [[#Which Triangle Was Hit|Which Triangle Was Hit]]
    - [[#The Same Contact Twice|The Same Contact Twice]]
    - [[#Moving Meshes - Groups That Stay Together|Moving Meshes: Groups That Stay Together]]
    - [[#Let the Group Ask|Let the Group Ask]]
    - [[#Nearest-Contact Queries|Nearest-Contact Queries]]
    - [[#Choosing|Choosing]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A collision tree can hold one triangle or edge per leaf, or a small group. Groups make the tree shorter but bring in neighbors nobody asked for. How the group is chosen matters more than how big it is.*

- **Pair triangles only if they share an edge.** In this note's test such pairs cut node reads by 20% to 24% and added only 3% to 7% more triangle tests. Pairs of neighbors in Morton order added 37% to 64%.
- **Do not cut a sorted list every eight items.** Those groups sometimes straddle a jump in space. Eight per leaf then tested about 3 and 4.4 times as many triangles in the two test scenes. Following the tree's natural splits brought that down to 1.6 and 2.1.
- **Choose the groups on the mesh, not in space.** Patches of connected triangles never drift apart. As cloth layers slid past each other for 20 frames, Morton groups went from 90 to 643 triangle tests per query. Patches stayed between 62 and 67.
- **Fixed groups also make rebuilds cheaper.** Only the groups need sorting, about one seventh as many items.
- **One GPU measurement was found.** A December 2026 prototype for the Newton simulator puts 8 cloth edges in each leaf. It finds all edge contacts in 35% less time on a Tesla T4 over 13 scenes, and in 22% less over 6 others ([issue 5976](https://github.com/newton-physics/newton/issues/5976)).
- **Defaults differ.** Since version 1.10, NVIDIA Warp uses 1 for plain box trees and 4 for meshes ([release notes](https://github.com/NVIDIA/warp/discussions/1067)).

## ***The Problem***
---
*Advice on leaf size mostly comes from ray tracing. Contact queries differ in two ways: they want every hit and not just the nearest, and the mesh moves all the time.*

A **bounding volume hierarchy (BVH)** is a tree of boxes. Its **leaves** hold the triangles or edges. A cloth solver asks it, for each vertex and edge, for everything within a small distance ([[8-Wide BVHs for Collision and Overlap Queries]]).

With one triangle per leaf, a mesh of 200,000 triangles needs 199,999 inner nodes. At 64 bytes each, that is 12.8 MB to rewrite whenever the mesh moves. With eight per leaf it is an eighth of that.

[[Leaf Packing and Triangle Pairs in GPU BVHs]] covers how to store several triangles compactly and what that does to rays. It leaves open what happens to contact queries. That is the subject here:

1. How many unwanted triangles does a bigger leaf bring in, and how many node reads does it save?
2. How does the kernel find out which triangle of the group was hit?
3. What happens to the groups when the mesh deforms?

## ***Foundations***
---
*Three ideas: what is gained and lost, one number that decides between two leaf designs, and three ways to choose who shares a leaf.*

### What a Bigger Leaf Changes

| | More items per leaf |
|---|---|
| Inner nodes | Fewer to store, refit and read |
| Dependent reads | Fewer, because the tree is shallower |
| Items tested | More: everything in a reached leaf is tested |
| Leaf boxes | Larger, so more leaves are reached per item wanted |

An item that is tested but does not even overlap the query is a **false candidate**. It costs a box test. It does not have to cost an exact distance test, because the kernel can check the item's own box first.

So the number of *exact* tests need not grow with leaf size. Only the cheap test in front of it does.

### The Break-Even Price

Let a query read $n$ nodes and test $t$ items. Say one item test costs $c$ node reads. The query costs

$$n + c \cdot t$$

Compare a small-leaf design 1 with a large-leaf design 2. The large leaf wins when

$$c < c^* = \frac{n_1 - n_2}{t_2 - t_1}$$

In plain words: divide the node reads you save by the extra tests you take on. If a test is cheaper than that, take the bigger leaf.

**Worked example.** One triangle per leaf: 107.3 reads and 54.9 tests. A pair per leaf: 81.6 reads and 58.6 tests. Then $c^* = 25.7 / 3.7 \approx 7$. A test would have to cost more than seven node reads for the pair to lose. That is hard to imagine, so the pair is a safe choice here.

### Three Ways to Form a Group

| Way | How | Weakness |
|---|---|---|
| **Fixed cuts** | Sort along a space-filling curve, cut every $L$ items | A cut ignores gaps |
| **Subtrees** | Build a tree with single items, then turn each subtree with at most $L$ items into a leaf | Needs the full tree first; leaves are partly empty |
| **Mesh patches** | Grow groups of connected triangles on the undeformed mesh, once | Ignores that other cloth may lie close by |

The first two look at where things are now. The third looks at what is attached to what, which does not change when the mesh moves.

## ***How We Got Here***
---
*Collision code has mostly stayed at one item per leaf. Molecular dynamics tried four, went back to one, and wrote down why. That story is the most useful one for GPU builders.*

- **2005, one triangle per leaf, with a wish.** A GPU method for deformable models encloses a single polygon in each leaf. It names "small clusters (e.g. 2-4 polygons)" as future work ([Govindaraju and others](https://gamma.cs.unc.edu/CDCD/main.pdf)).
- **2011, groups for gravity.** The Bonsai tree code keeps up to 16 particles in a leaf "to reduce the size of the tree-structure". It also lets groups of at most 64 particles walk the tree together ([paper](https://arxiv.org/pdf/1106.1900)).
- **2015, an argument for one.** A study of distance queries on CPUs says it "does not appear to be a good idea to have more than one triangle in a leaf", unless vector instructions test several at once ([JCGT](https://jcgt.org/published/0004/01/01/paper-lowres.pdf)).
- **2016 to 2019, four and back to one.** A GPU neighbor search for particles first found that four per leaf "gave the best traversal times" ([Howard and others](https://par.nsf.gov/servlets/purl/10078947)). The follow-up went to one. Cutting the sorted list into fours had "produced rare large AABBs when a grouping of 4 spanned a jump in the Z-order curve", and these slowed the walk. The authors suggest collapsing subtrees instead ([paper](https://www.arxiv.org/pdf/1901.08088)).
- **2018, still one.** A tree without links for GPU collision stores "one triangle per leaf-node" ([Chitalu and others](https://www.pure.ed.ac.uk/ws/files/60657582/bulk_synchronous_parallel_bvh_traversal_for_collision_detection_on_gpus_authorversion_.pdf)). The later distance library gDist has one or two ([paper](https://www.arxiv.org/pdf/2411.11244)).
- **2020, clusters by width.** GROMACS sizes its particle clusters to the GPU. It "trades computing interactions known to evaluate to zero for improved execution efficiency" ([paper](https://arxiv.org/pdf/2006.09167)).
- **Late 2025, a knob.** Warp 1.10 makes leaf size a parameter.
- **December 2026, edge clusters for cloth.** The Newton prototype, described below.

## ***How It Works***
---
*The counts below compare designs on two cloth scenes. Then come the leaf kernel, the moving mesh, and the step from grouped leaves to grouped questions.*

### Test Setup

This note counted work on the CPU. Both scenes have about 200,000 triangles and 301,000 edges:

- **Crumpled:** one tightly crumpled sheet, with many layers close together.
- **Four sheets:** four wavy sheets 3 mm apart that slide in four directions.

Trees are binary, sorted by Morton code, with both child boxes stored in each 64-byte node. A third of the vertices each ask for all triangles within 4 mm. A leaf takes 12 bytes per distinct corner plus 8 bytes per triangle. All designs returned the same contacts. **These are counts, not GPU timings.**

### One Vertex Against Many Triangles

*First number: crumpled. Second: four sheets.*

| Leaf design | Triangles per leaf | Node reads | Triangles tested | KB read per query | Nodes + leaves, MB |
|---|---|---|---|---|---|
| Single triangle | 1 | 107 and 53 | **55 and 20** | 9.3 and 4.3 | 21.7 and 21.6 |
| Pair sharing an edge | 1.7 and 1.8 | 82 and 42 | 59 and 21 | 7.2 and 3.4 | 14.3 and 13.7 |
| Morton cut, 2 | 2 | 93 and 54 | 75 and 33 | 8.8 and 4.8 | 13.8 and 14.1 |
| Morton cut, 8 | 8 | 69 and 40 | 161 and 90 | 8.9 and 5.3 | 7.0 and 7.6 |
| Morton cut, 16 | 16 | 58 and 34 | 248 and 143 | 9.7 and 6.0 | 5.5 and 6.0 |
| Subtree, up to 8 | 5.1 and 5.5 | 52 and **30** | 88 and 42 | **5.6 and 3.1** | 7.8 and 8.2 |
| Patch, up to 8 | 7.3 | 53 and 38 | 114 and 62 | 5.9 and 3.8 | 6.2 and 6.2 |
| Patch, up to 16 | 13.5 | **45** and 34 | 165 and 114 | 6.1 and 4.4 | **4.9 and 4.9** |

- **A shared edge makes the pair.** Loose Morton pairs save fewer reads and test far more. On the four sheets they saved no node reads at all.
- **Fixed cuts are the worst way to make big leaves.** At eight per leaf they tested about twice as many triangles as subtrees did. This is the effect Howard and others described.
- **Patches share corners.** An average patch has 7.3 triangles on 8.7 distinct corners. Eight Morton neighbors have 12.6 to 14.8 corners.
- **Bytes stop falling at about eight.** Going to 16 costs more in triangles than it saves in nodes.

### When Is a Bigger Leaf Worth It

The break-even price $c^*$ from above, in node reads per triangle test:

| Step | Crumpled | Four sheets |
|---|---|---|
| Single to edge pair | 7.0 | 17 |
| Single to Morton pair | 0.7 | never |
| Edge pair to subtree of 8 | 1.0 | 0.6 |
| Edge pair to patch of 8 | 0.5 | 0.1 |

**How to read it.** Pairs with a shared edge are nearly free. Beyond pairs it depends on your kernel. A box test on data that is already in a register is a few instructions, while a node read can miss every cache. So $c$ is often well below 1, but it must be measured.

**Warps change the picture.** A **warp** is 32 threads that execute together. If each lane walks its own query, everyone waits for the slowest ([[Warp Divergence and Warp-Level Primitives]]). The test also stepped 32 neighboring queries in lockstep: all lanes walk until each has a leaf, then all test.

| Leaf design | Warp steps on nodes | Warp steps on triangles |
|---|---|---|
| Single triangle | 705 and 246 | 82 and 27 |
| Pair sharing an edge | 479 and 169 | 100 and 33 |
| Subtree, up to 8 | 237 and 96 | 181 and 87 |
| Patch, up to 8 | 233 and 137 | 174 and 99 |

Now the step from pairs to subtrees of 8 has a break-even of 3.0 and 1.3, not 1.0 and 0.6. Waiting inflates the walk more than the leaf tests, so grouping gains more on a GPU than the plain counts suggest. A better loop, like the shared walk in [[Vertex Covers and Symmetric Self-Collision Queries]], would shrink that bonus.

### Which Triangle Was Hit

With one triangle per leaf, reaching the leaf names the candidate. With eight, the kernel has to look. A bit mask keeps this compact:

```cuda
// One lane: point p, squared radius r2, a leaf with up to 8 triangles.
struct Patch { int nTri; int vert[12]; uint8_t idx[8][3]; int triId[8]; };

unsigned leafMask(const Patch& L, const float3* x, float3 p, float r2) {
  unsigned mask = 0;
  for (int k = 0; k < L.nTri; k++) {
    float3 a = x[L.vert[L.idx[k][0]]];
    float3 b = x[L.vert[L.idx[k][1]]];
    float3 c = x[L.vert[L.idx[k][2]]];
    float3 lo = min3(a, b, c), hi = max3(a, b, c);   // this triangle's own box
    if (boxDist2(p, lo, hi) <= r2) mask |= 1u << k;
  }
  return mask;                                       // 0: false candidate leaf
}
// in the walk:
unsigned m = leafMask(leaf[id], x, p, r2);
if (m) emit(query, id, m);                           // one record for up to 8 pairs
```

- **`vert`** lists the patch's corners and **`idx`** points into that list. Eight connected triangles have at most ten corners, so twelve places are enough.
- **`min3`, `max3` and `boxDist2`** are small helpers: the box around three points, and the squared distance from a point to a box.
- **`mask`** has bit $k$ set if triangle $k$ is a real candidate.
- **`emit`** writes one record per leaf. A second kernel opens the masks and runs the exact tests, with full warps.

The code reads corners through an index, so a refit only has to update boxes. The byte counts above assume copies inside the leaf instead, which are read faster but must be rewritten every frame. The function gave the right masks as C++ on the CPU, for 200,000 random leaves. It was not run on a GPU, and `__device__` marks are left out.

**The mask also shortens the list.** On the crumpled sheet each query has 55 candidates. As (query, triangle) pairs of 8 bytes that is 440 bytes. In patches of eight they sit in at most 15 leaves. With 24 bits for the leaf and 8 for the mask, each record is still 8 bytes, so at most 120 bytes.

**Exact tests stay the same.** Every design ends with the same 55 or 20 candidates per query. The bigger leaf only moves work from the walk to the box test in front.

### The Same Contact Twice

A vertex near a shared edge is close to both triangles. Each reports it, though it is one contact. In the two scenes the nearest point lay on:

| Nearest point | Crumpled, per query | Four sheets, per query |
|---|---|---|
| Inside a triangle | 0.4 | 1.5 |
| On an edge | 15.7 | 5.6 |
| On a corner | 24.1 | 2.5 |
| **Reports in total** | **40.2** | **9.6** |
| **Distinct features** | **27.8** | **8.4** |

So 31% and 13% of the reports were repeats. Leaf size does not cause this, but a grouped leaf can remove part of it: it sees the neighbors at once and can report each edge or corner once per patch. Repeats across patch borders remain.

Whether repeats matter depends on the solver. If each report adds a force, they must go. If only the smallest distance is kept, they are harmless.

The older cure is to assign each edge and corner to one triangle ahead of time ([[Vertex Covers and Symmetric Self-Collision Queries]]). It fits patches well: give each edge to one patch, and the edge tree gets its groups for free.

### Moving Meshes - Groups That Stay Together

A **refit** recomputes boxes and keeps the tree. A **rebuild** sorts again. With groups there is a third option: keep the groups and rebuild only the tree above them.

Built once, then refit. Triangles tested per query on the four sheets, where neighboring sheets slide past each other by 2 mm per frame:

```mermaid
xychart-beta
    title "Triangles tested per query (bars: Morton groups of 8, line: patches of 8)"
    x-axis "Frames since the build" ["0", "2", "5", "10", "20"]
    y-axis "Triangles tested" 0 --> 700
    bar [90, 123, 159, 284, 643]
    line [62, 67, 62, 63, 65]
```

A Morton group can mix triangles from two sheets. When the sheets slide apart, its box stretches between them. A connected patch cannot do that.

The same holds for pairs. After 20 frames, loose Morton pairs went from 33 to 144 tests per query. Pairs with a shared edge stayed at 21.

**But the tree above still goes stale.** Node reads per query on the four sheets:

| Leaf design | Fresh | Refit for 20 frames | Same groups, new tree above |
|---|---|---|---|
| Single triangle | 53 | 316 | not tested |
| Pair sharing an edge | 42 | 275 | 52 |
| Morton group of 8 | 40 | 166 | 159 |
| Patch of 8 | 38 | 126 | **41** |

- **Patches with a new tree on top are as good as new:** 41 reads and 65 tests, against 38 and 62.
- **Morton groups cannot be saved this way.** The damage is inside the leaves.
- **The rebuild is small.** 200,000 triangles make about 27,500 patches, so the sort handles about a seventh of the items.

The crumpled sheet, whose points move 3.8 mm per frame on average, behaved the same way. After 20 frames, patches with a new tree took 50 reads per query, against 53 at the start.

**When patches cost something.** On a fresh tree, subtree groups of up to 8 beat patches of up to 8 on both scenes. They adapt to where layers lie now. If you rebuild everything each frame anyway, subtrees are the better groups.

### Let the Group Ask

So far each vertex or edge walks alone. If items are grouped in the leaves, the leaf can ask as well: its box walks the tree once for all its members. Molecular dynamics codes work this way.

The test ran edge against edge, with each pair found once. For each pair of leaves that touch, it first checks every edge against the other leaf's box, then compares the survivors:

| Groups | Who asks | Node reads per edge | Box tests per edge |
|---|---|---|---|
| Single edge | Edge | 111 and 61 | 62 and 21 |
| Patch, about 6 edges | Edge | 47 and 35 | 95 and 49 |
| Patch, about 6 edges | Patch | **9.3 and 7.4** | 119 and 58 |
| Patch, about 12 edges | Patch | 4.1 and 3.4 | 124 and 66 |

- **Asking as a group cuts node reads to about a fifth** for the same patches, at 19% to 25% more box tests.
- **All versions gave the same pairs.**
- **Results need sorting out.** Pairs arrive by patch, and most solvers want them by edge or vertex.
- **Work per patch pair varies.** That calls for a queue between the walk and the pair test ([[Work Stealing and Dynamic Load Balancing]]).

### Nearest-Contact Queries

Some solvers want only the closest triangle. Then a good early hit shrinks the search. Warp's manual expects bigger leaves to help here: 1 for box queries, "a larger value like 4 or 8" for closest points ([docs](https://nvidia.github.io/warp/v1.20/api_reference/_generated/warp.Bvh.html)).

Nearest triangle within 20 mm, visiting the closer child first:

| Leaf design | Node reads | Triangles tested |
|---|---|---|
| Single triangle | 48 and 46 | 14 and 16 |
| Pair sharing an edge | 41 and 37 | 15 and 18 |
| Subtree, up to 8 | 32 and 27 | 30 and 35 |
| Morton cut, 8 | 61 and 43 | 106 and 99 |

The break-even price from single triangles to subtrees of 8 is 0.9 and 1.1 here. For the all-overlaps query it was 1.7 and 1.1. **So these counts do not show closest-point queries gaining more from big leaves.** Warp's advice may rest on how its two kernels are written, which counts cannot capture. Its manual tells users to try values on their own workload, and that is the right conclusion.

### Choosing

```mermaid
flowchart TD
    A["Contact queries on<br/>a triangle mesh"] --> B{"Can you change<br/>the leaf kernel?"}
    B -- "no" --> C["Try leaf size 1, 2, 4, 8<br/>in your library"]
    B -- "yes" --> D{"Does the mesh deform<br/>with fixed topology?"}
    D -- "yes" --> E["Connected patches of about 8,<br/>grouped once, tree above<br/>refit or rebuilt"]
    D -- "no" --> F["Subtrees of up to 8"]
    E --> G{"Walk still the<br/>largest cost?"}
    G -- "yes" --> H["Let patches ask"]
```

If this is too much change at once, start with edge-sharing pairs. They helped in every test here and need the smallest change to the kernel.

## ***Where It Is Now***
---
*As of December 26, 2026, libraries offer a knob with rough advice, and one public prototype has measured groups for cloth on a GPU.*

**The Newton prototype.** An issue opened on December 10, 2026 proposes "an optional clustered BVH traversal" for finding edge-edge contacts in cloth ([issue 5976](https://github.com/newton-physics/newton/issues/5976)):

- Edge midpoints are sorted by Morton code **in the rest shape**, and "groups of 8 contiguous IDs are fixed for the lifetime of the topology".
- Each frame the group boxes are recomputed and a Warp tree over them is refit.
- Each edge walks that tree and tests the 8 edges in each leaf it reaches.

Summed times in milliseconds, Tesla T4, Warp 1.20:

| Scenes | Newton today | Groups of 8 | Groups of 12 | Groups of 16 |
|---|---|---|---|---|
| 13 original | 61.1 | 39.7 (-35%) | 39.5 (-35%) | 39.3 (-36%) |
| 6 new | 4.11 | 3.21 (-22%) | 3.31 (-20%) | 3.41 (-17%) |

How to read it:

- **Eight was the safe choice.** It helped in all 19 scenes. Sixteen was slower than today's code in two.
- **It is the detection step only.** Times include refit, detection and output, but not the one-time sort and build. "No full-solver speedup has been measured."
- **Changing the order can change the answer.** Newton stores a limited number of contacts per edge. If the list overflows, a different walk keeps different contacts. A fallback that restores the old result made it 46% *slower* at 32 contacts per edge, and 14% faster at 128.
- **It is a proposal.** The page showed no replies, and the author calls it "not a production-ready patch".

Grouping by the rest shape is the cheap cousin of the patches above. This note's test tried it too, with every edge asking and no duplicate removal. After 20 frames, with a new tree above, groups of 8 in rest order took 106 and 120 node reads per edge, against 184 and 128 for single edges. Connected patches of about 6 edges took 71 and 59, and tested fewer boxes too: 171 and 109, against 263 and 204. So true patches may have more to give than the prototype shows. No timing of that was found.

**What libraries do by default:**

| Library | Items per leaf | What it says |
|---|---|---|
| Warp `wp.Bvh` | 1 | Was a hard-coded 4 before version 1.10 ([notes](https://github.com/NVIDIA/warp/discussions/1067)) |
| Warp `wp.Mesh` | 4 | "A compromise" between overlap and closest-point queries ([notes for 1.10](https://github.com/NVIDIA/warp/discussions/1067)). The current [manual](https://nvidia.github.io/warp/latest/api_reference/_generated/warp.Mesh.html) says only that the default depends on the constructor |
| PhysX mesh cooking (BVH34) | Hint of 4, range 2 to 15 | Fewer means "better runtime performance" and larger meshes ([docs](https://nvidia-omniverse.github.io/PhysX/physx/5.5.1/_api_build/structPxBVH34MidphaseDesc.html)) |
| Jolt mesh shape (CPU) | At most 8 | 4 for speed, 8 for memory ([docs](https://jrouwe.github.io/JoltPhysics/class_mesh_shape_settings.html)) |

**Warp's advice may be aging.** Version 1.18 (October 5, 2026) sped up box and sphere queries on `wp.Bvh` and `wp.Mesh`, "especially" for leaf sizes above 1. It gives no numbers ([changelog](https://nvidia.github.io/warp/v1.18/project/changelog.html)). The manual for 1.20 still recommends 1 for box queries. If you tuned this before 1.18, measure again.

## ***Trade-offs & Open Problems***
---
*The tests agree on how to group. They cannot say what the best size is on your GPU.*

| Choice | Gains | Costs |
|---|---|---|
| Single items | Simplest kernel, fewest tests | Largest tree, longest walks |
| Edge-sharing pairs | Fewer reads, hardly more tests | A pairing step |
| Morton cuts | Trivial to build | Many false candidates; ruined by sliding layers |
| Subtrees | Best groups on a fresh tree | Must be redone when layers move |
| Mesh patches | Never drift, share corners, small rebuilds | More tests than subtrees when fresh |
| Patches that ask | Few node reads | Output by patch, uneven work |

- **No published sweep on a GPU.** Beyond the Newton table, no comparison of leaf sizes for contact queries turned up. Warp's advice comes without numbers.
- **The query distance matters.** The tests used 4 mm with triangle edges of about 4 and 7 mm. With a much smaller distance, a patch of eight is large compared to the query, and more of its triangles are false candidates.
- **Triangle size.** Both scenes have nearly equal triangles. One huge triangle in a group spoils its box.
- **Strongly stretched or torn cloth.** Patches rely on fixed connections. Tearing or remeshing needs new groups. Tight folds inside a patch also loosen its box.
- **Contact filters.** Excluding pairs by body or by neighborhood works per item. A group can be skipped early only if all its members share the same rule ([[Contact Filtering on GPUs]]).
- **Wide trees.** An 8-wide node over single triangles does a similar job: one read, eight boxes. Patches under wide nodes would combine both, and no test of that was found ([[8-Wide BVHs for Collision and Overlap Queries]]).
- **Sheets as subtrees.** Patches fix the leaves. Giving each sheet its own subtree goes one step further, and larger patches of 32 under a new top tree work too ([[Component-Aware Trees for Sliding and Layered Cloth]]).

## ***Resources***
---
*Read the Newton issue for the one GPU measurement, and Howard and others for why fixed cuts disappoint.*

- [Newton issue 5976, Clustered BVH for exhaustive edge-edge self-contact discovery](https://github.com/newton-physics/newton/issues/5976) (December 10, 2026): design, timings for groups of 8, 12 and 16, and the overflow problem.
- [Warp `Bvh` reference](https://nvidia.github.io/warp/v1.20/api_reference/_generated/warp.Bvh.html) (1.20) and [`Mesh` reference](https://nvidia.github.io/warp/latest/api_reference/_generated/warp.Mesh.html): the leaf size parameters.
- [Warp 1.10 release notes](https://github.com/NVIDIA/warp/discussions/1067) and [changelog](https://nvidia.github.io/warp/v1.18/project/changelog.html): when defaults and kernels changed.
- [Howard and others, 2019](https://www.arxiv.org/pdf/1901.08088): from four particles per leaf back to one. The [2016 paper](https://par.nsf.gov/servlets/purl/10078947) has the earlier choice.
- [Govindaraju and others](https://gamma.cs.unc.edu/CDCD/main.pdf) (2005): deformable collision with one polygon per leaf.
- [BVH Split Strategies for Fast Distance Queries](https://jcgt.org/published/0004/01/01/paper-lowres.pdf) (JCGT 2015): leaf size with CPU vector instructions.
- [gDist](https://www.arxiv.org/pdf/2411.11244) (2024) and [Chitalu and others](https://www.pure.ed.ac.uk/ws/files/60657582/bulk_synchronous_parallel_bvh_traversal_for_collision_detection_on_gpus_authorversion_.pdf) (2018): GPU trees with one or two triangles per leaf.
- [GROMACS on GPUs](https://arxiv.org/pdf/2006.09167) (2020) and [Bonsai](https://arxiv.org/pdf/1106.1900): particle clusters that ask as a group.
- [PhysX `PxBVH34MidphaseDesc`](https://nvidia-omniverse.github.io/PhysX/physx/5.5.1/_api_build/structPxBVH34MidphaseDesc.html) and [Jolt `MeshShapeSettings`](https://jrouwe.github.io/JoltPhysics/class_mesh_shape_settings.html): defaults in game physics.
- **Not read:** [PR 58](https://github.com/LuckyIYI/fast-collision-detection/pull/58) of fast-collision-detection, a meshlet-based search that the Newton issue credits for the idea. The page could not be opened.
- The counts come from this note's own CPU model in C++, with two synthetic cloth scenes. Pairs were matched inside blocks of 32 sorted triangles. Patches were grown greedily on the rest shape.

## ***Related Notes***
---
*The trees these leaves hang from, and the solvers that ask.*

- [[Leaf Packing and Triangle Pairs in GPU BVHs]] — How to pair and pack triangles, and leaf size for rays.
- [[8-Wide BVHs for Collision and Overlap Queries]] — Wide nodes over single triangles, and how refit trees go stale.
- [[Vertex Covers and Symmetric Self-Collision Queries]] — Finding each pair once, and warps that share a walk.
- [[Meshlet and Vertex Compression for GPU Kernels]] — Building and packing connected patches.
- [[Escape Links and Ropes - Stackless Tree Layouts]] — The walk above the leaves.
- [[Treelet Restructuring and Partial BVH Repair on GPUs]] — Fixing the tree above when it goes stale.
- [[Wide BVH Construction on GPUs]] — Collapsing a binary tree, which subtree leaves resemble.
- [[Ray-Tracing-Core Collision Detection]] — Trees where the driver picks the leaf size.
- [[Per-Vertex Displacement Bounds Instead of Global CCD]] — A solver built on closest-distance queries.
- [[Collision-Free Line Searches in GPU IPC]] — Where these queries sit in a solver step.
- [[Sorting and Hashing on GPUs]] — The sort that groups make smaller.
- [[Warp Divergence and Warp-Level Primitives]] — Why waiting favors shorter walks.
- [[Work Stealing and Dynamic Load Balancing]] — Queues between the walk and the pair tests.
- [[Component-Aware Trees for Sliding and Layered Cloth]] — One subtree per sheet, larger patches, and a sort key in between.
- [[Contact Filtering on GPUs]] — Skipping pairs that may not touch, by rule, list or tree node.
- [[Seeding Nearest-Neighbor Searches on GPUs]] — First guesses for closest-point queries, and why near-first walks gain little from them.
- [[GPU Contact Detection for Cloth and Soft Bodies]] — Planned: the whole detection step.
- [[GPU Tree Construction - LBVH, Radix Trees and Octrees]] — Planned: building the binary tree.
- [[Approximate Contact Search on GPUs]] — Skipping most of the tree search by repairing last step's contacts.
