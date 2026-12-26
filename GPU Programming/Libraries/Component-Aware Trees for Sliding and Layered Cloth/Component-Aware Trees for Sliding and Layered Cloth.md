---
tags:
  - gpu-programming
  - libraries
  - collision-detection
  - bvh
  - self-collision
  - cloth
  - physics-simulation
aliases:
  - Component-Aware BVH
  - Per-Component BVH
  - Grouped BVH
  - Layered Cloth BVH
  - BVTT Front Tracking
status: complete
sources:
  - https://github.com/LuckyIYI/fast-collision-detection
  - https://github.com/LuckyIYI/fast-collision-detection/pull/94
  - https://nvidia.github.io/warp/v1.20/api_reference/_generated/warp.Bvh.html
  - https://nvidia.github.io/warp/v1.20/language_reference/_generated/warp.bvh_get_group_root.html
  - https://nvidia.github.io/warp/v1.18/project/changelog.html
  - https://newton-physics.github.io/newton/latest/api/_generated/newton.solvers.SolverVBD.html
  - https://www.sci.utah.edu/~wald/Publications/2017/rebraiding/rebraiding.pdf
  - https://developer.nvidia.com/blog/best-practices-for-using-nvidia-rtx-ray-tracing-updated/
  - https://cgvr.cs.uni-bremen.de/papers/cgf/deform_colldet_cgf.pdf
  - https://cgvr.cs.uni-bremen.de/papers/cgf/deform_colldet_eg04.pdf
  - https://techreports.cs.unc.edu/papers/06-010.pdf
  - https://gamma.cs.unc.edu/PCD/pccd.pdf
  - https://gamma.cs.unc.edu/CSTREAMS/i3d.pdf
  - https://min-tang.github.io/BVH-OR/files/eg2018.pdf
  - https://min-tang.github.io/home/PSCC/
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Two Ways to Group|Two Ways to Group]]
    - [[#Why Mixed Groups Go Bad|Why Mixed Groups Go Bad]]
    - [[#Why Separate Trees Start Slow|Why Separate Trees Start Slow]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Test Setup|Test Setup]]
    - [[#Mixed Against Separate|Mixed Against Separate]]
    - [[#Put the Sheet Number Inside the Key|Put the Sheet Number Inside the Key]]
    - [[#How Coarse Should the Cells Be|How Coarse Should the Cells Be]]
    - [[#One Sheet Folded Over Itself|One Sheet Folded Over Itself]]
    - [[#Fixed Patches With a New Tree on Top|Fixed Patches With a New Tree on Top]]
    - [[#Rebuilding Only the Stale Groups|Rebuilding Only the Stale Groups]]
    - [[#When to Rebuild|When to Rebuild]]
    - [[#Starting From Last Frame's Front|Starting From Last Frame's Front]]
    - [[#Skipping Your Own Sheet|Skipping Your Own Sheet]]
    - [[#Choosing|Choosing]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A jacket slides over a shirt. A search tree that mixes triangles of both goes bad within a few frames. One tree per garment never does, but is slower from the start. A small change to the sort key gets most of both.*

- **Mixed trees decay.** With four sheets sliding over each other, a tree that was only refit needed 2.5 times the node reads after 10 frames and 5 times after 20.
- **One subtree per sheet does not decay,** but starts 1.5 times slower for four sheets and 2.3 times slower for sixteen.
- **The middle way is a sort key.** Sort by coarse position first, then by sheet number, then by fine position. In this note's test that was as fast as the mixed tree when fresh (54 against 53 reads). After 10 frames of refitting it needed 66 reads, against 133.
- **It costs nothing extra.** Same sort, same builder, a few different bits.
- **Pick the coarse cell from the motion.** It should be at least one and a half times as wide as the distance that sheets slide between two rebuilds.
- **Folds in a single sheet work too.** Use a coarse patch number from the flat pattern in place of the sheet number.
- **Libraries are partway there.** NVIDIA Warp can give each group its own subtree since version 1.11 ([changelog](https://nvidia.github.io/warp/v1.18/project/changelog.html)). That is the slow-start version, made for keeping separate worlds apart.

All numbers are counts from a CPU model, not GPU timings.

## ***The Problem***
---
*Cloth layers lie close together and move in different directions. A tree built from positions alone cannot know which triangles will stay together.*

A cloth solver asks, for each vertex and edge, what lies within a few millimeters. A **bounding volume hierarchy (BVH)**, a tree of boxes, answers that by skipping far-away groups.

Building the tree means sorting the triangles by position. So most solvers build it now and then, and in between only **refit** it: they keep the grouping and recompute the boxes.

Refitting works as long as neighbors stay neighbors. In one layer of cloth they do, because the triangles are sewn together. Between two layers they do not. [[8-Wide BVHs for Collision and Overlap Queries]] and [[Treelet Restructuring and Partial BVH Repair on GPUs]] both found sliding sheets to be the case where refit trees fail and where repairing them is a losing game.

This note asks what to do about it:

1. How should a tree use the fact that the mesh has separate pieces?
2. What if one piece folds over itself?
3. How do you notice that a tree has gone bad?

## ***Foundations***
---
*Two groupings, and one picture for each that shows why it fails.*

A **component** is a connected piece of mesh: a sleeve sewn to a shirt is one component with it, a jacket over the shirt is another. Components are found once, from the triangle list.

### Two Ways to Group

| | Mixed tree | One subtree per component |
|---|---|---|
| Sorted by | Position | Component number, then position |
| A low node holds | Whatever is close by | One piece of one garment |
| After sliding | Boxes stretch | Boxes keep their size |
| A query near several layers | Walks one path | Walks one path per layer |

### Why Mixed Groups Go Bad

Take two flat sheets, one directly above the other. A low node holds four triangles from the top sheet and four from the bottom one, in a box 20 mm wide.

The top sheet slides 40 mm. The node still owns the same eight triangles, so its box is now 60 mm wide. Every query under those 60 mm has to open it. All other nodes at that level have stretched the same way, so each query opens about three times as many.

A node that holds eight triangles of *one* sheet moves with that sheet. Its box is still 20 mm wide.

### Why Separate Trees Start Slow

Now four sheets lie within one centimeter. A query near them overlaps all four trees near the top, and near the middle, and near the bottom. It walks four long paths where the mixed tree has one path that only splits at the end.

A useful way to see it: in a mixed tree the layers separate at the **last** few levels. With separate trees they separate at the **first**. Nothing forces either choice. The split can happen at any level.

## ***How We Got Here***
---
*Early cloth code built trees from the mesh, not from space. GPU code switched to sorting by position, because it is fast. Ray tracing met the same conflict and found a compromise.*

- **1990s, follow the mesh.** Volino and Magnenat-Thalmann, and Provot, build the tree from which triangles are connected. A survey gives the reason: faces that are close at the start but not connected are kept out of the same group ([survey](https://cgvr.cs.uni-bremen.de/papers/cgf/deform_colldet_cgf.pdf)). The same survey says that refitting then loses little speed as long as the connections do not change.
- **2006, measure the decay.** Lauterbach and others track how much looser boxes have become and rebuild past a limit ([report](https://techreports.cs.unc.edu/papers/06-010.pdf)).
- **2009 to 2011, remember where you stopped.** Multi-core and GPU code by Tang and others keeps the last search's stopping points, the **front**, and starts the next search there ([multi-core](https://gamma.cs.unc.edu/PCD/pccd.pdf), [GPU](https://gamma.cs.unc.edu/CSTREAMS/i3d.pdf)). The GPU version builds one tree "for the entire scene" and refits it.
- **2017, the compromise in ray tracing.** Scenes are often two-level: a tree per object and a small tree above them. If objects overlap, rays walk several object trees. **Partial re-braiding** lets the top tree reach into the object trees where they overlap. It made path tracing 1.18 to 2.1 times faster than plain two-level trees ([paper](https://www.sci.utah.edu/~wald/Publications/2017/rebraiding/rebraiding.pdf)).
- **2018, judge by work done.** Wang and others decide between refit, rebuild and partial restructuring from counters that the search already keeps ([paper](https://min-tang.github.io/BVH-OR/files/eg2018.pdf)).
- **January 2026, groups in Warp.** Version 1.11.0 adds group-aware trees "to support multi-environment workloads" ([changelog](https://nvidia.github.io/warp/v1.18/project/changelog.html)).
- **2026, components for cloth.** The fast-collision-detection project describes its tree as having "component-aware spatial-median splits" ([README](https://github.com/LuckyIYI/fast-collision-detection)). It does not explain the method there.

**The same conflict in NVIDIA's advice for ray tracing.** Merge objects that overlap, because a ray must otherwise process each one separately. But keep objects that move independently apart, because merging them leaves boxes full of empty space ([blog](https://developer.nvidia.com/blog/best-practices-for-using-nvidia-rtx-ray-tracing-updated/)). Layered garments are both at once.

## ***How It Works***
---
*First the two extremes, measured. Then the key that sits between them, three alternatives, and how to notice decay.*

### Test Setup

This note counted work on the CPU. Both scenes have about 200,000 triangles:

- **Four sheets:** each 1 m by 1 m, wavy, 3 mm apart. They slide in four directions, and neighbors move 2 mm per frame relative to each other. Edges are about 6.5 mm.
- **One folded sheet:** 2 m by 1 m, folded into four layers 3 mm apart. The cloth runs along the fold like a tank track, so neighboring layers slide by 2 mm per frame. Edges are about 4.6 mm.

Trees are binary and sorted by **Morton code**, a number that mixes the bits of x, y and z so that close points get close numbers ([[Sorting and Hashing on GPUs]]). Each node holds both child boxes. A third of the vertices ask for all triangles within 4 mm. All trees gave the same number of candidate triangles. Below, "reads" means nodes read per query.

### Mixed Against Separate

Built once, then only refit, four sheets:

| Reads after | 0 frames | 5 | 10 | 20 | 40 |
|---|---|---|---|---|---|
| Mixed | **53** | 83 | 133 | 269 | 709 |
| One subtree per sheet | 82 | 84 | 84 | 81 | 78 |
| Mixed, rebuilt every frame | 53 | 54 | 53 | 52 | 53 |

The separate trees pass the mixed one at about frame 5. The same happens in an 8-wide tree with groups of eight: 27 reads against 59 when fresh, 110 against 58 after 20 frames.

**More layers make separate trees worse.** Fresh trees, sheets of the same size, 3 mm apart:

| Sheets | Mixed | One subtree each | Ratio |
|---|---|---|---|
| 2 | 36 | 50 | 1.4 |
| 4 | 53 | 82 | 1.5 |
| 8 | 65 | 123 | 1.9 |
| 16 | 72 | 167 | 2.3 |

**Distance removes the problem.** With the four sheets 30 mm apart, the separate trees took 31 reads and the mixed one 30. Separate trees only cost something where layers touch.

### Put the Sheet Number Inside the Key

A sorted-key builder splits on the highest bit that differs. So the order of the bits decides at which level each split happens. Move the sheet number and you move the level where layers separate:

| Key, highest bits first | Tree |
|---|---|
| position | Mixed |
| **coarse position, sheet, fine position** | Mixed on top, pure below |
| sheet, position | One subtree per sheet |

```cuda
// 18 bits per axis; the sheet number goes in after TOP coarse levels
const int LEVELS = 18, TOP = 5, SHEET_BITS = 6;      // up to 64 sheets, 60-bit key

uint64_t clothKey(float3 c, float3 lo, float size, uint32_t sheet) {
  uint64_t m = morton3(quantize((c.x - lo.x) / size, LEVELS),
                       quantize((c.y - lo.y) / size, LEVELS),
                       quantize((c.z - lo.z) / size, LEVELS));
  int low = 3 * (LEVELS - TOP);                      // bits below the cut
  uint64_t coarse = m >> low;                        // which cell
  uint64_t fine   = m & ((1ull << low) - 1);         // where in the cell
  return (coarse << (low + SHEET_BITS)) | ((uint64_t)sheet << low) | fine;
}
```

- **`c`** is the middle of the triangle's box. **`lo`** and **`size`** describe a cube around the scene, so each axis runs from 0 to 1.
- **`quantize` and `morton3`** are the usual helpers: turn a fraction into an 18-bit integer, then interleave three of them.
- **`TOP = 5`** cuts the cube into 32 cells per axis. For a scene 1 m wide a cell is 31 mm.
- **Inside a cell**, all triangles of sheet 0 come before all of sheet 1. So below the cells every node belongs to one sheet.
- **Everything after this line stays the same**: the sort, the builder, the refit and the walk.

Compiled as C++ on the CPU, this function gave the same keys as the test program for all 199,712 triangles. It was not run on a GPU, and `__device__` is left out.

**What it buys.** Four sheets, built once, then refit:

```mermaid
xychart-beta
    title "Node reads per query, refit only. Rising: mixed. Lowest on the right: sheet number after 5 levels. Flat: one subtree per sheet"
    x-axis "Frames since the build" ["0", "2", "5", "10", "20"]
    y-axis "Node reads" 0 --> 280
    line [53, 58, 83, 133, 269]
    line [54, 56, 59, 66, 79]
    line [82, 83, 84, 84, 81]
```

| Sheet number after | Cell | Fresh | 5 frames | 10 | 20 | 40 |
|---|---|---|---|---|---|---|
| 0 levels (separate) | whole scene | 82 | 84 | 84 | 81 | 78 |
| 3 levels | 126 mm | 65 | 67 | 68 | 67 | **69** |
| 4 levels | 63 mm | 59 | 62 | **64** | **67** | 77 |
| **5 levels** | 31 mm | 54 | **59** | 66 | 79 | 119 |
| 6 levels | 16 mm | **51** | 62 | 78 | 118 | 243 |
| 7 levels | 8 mm | 53 | 78 | 120 | 235 | 608 |
| All levels (mixed) | none | 53 | 83 | 133 | 269 | 709 |

- **At 6 levels the fresh tree even beats the mixed one.** Low nodes with one sheet are flat, so their boxes are tight. The mixed tree cuts at fixed heights that need not fall between two sheets.
- **Damage is limited to the levels above the cut.** Those nodes are few and large, so a few millimeters matter less.

With rebuilds it looks like this, averaged over 64 frames:

| Rebuild every | Mixed: average (worst) | 5 levels: average (worst) |
|---|---|---|
| 1 frame | 52 (56) | 54 (56) |
| 4 frames | 57 (66) | 55 (57) |
| 8 frames | 70 (99) | **56 (61)** |
| 16 frames | 106 (191) | 61 (71) |
| 32 frames | 218 (491) | 72 (99) |

So the new key at 8 frames does what the mixed key needs 4 frames for, with a better worst frame. At 16 frames it still beats the mixed key at 8.

**Other distances give the same order.** With a query distance of 1 mm the slowdown after 10 frames was 2.8 times for the mixed tree and 1.3 times for the new key. At 10 mm it was 1.8 and 1.1 times.

**In an 8-wide tree** the picture is the same: 29 reads fresh against 27 for the mixed order, then 36 against 57 after 10 frames.

### How Coarse Should the Cells Be

The slowdown depends on how far sheets slide *compared to a cell*:

| Cell | Neighbors slid | Share of a cell | Slower than fresh by |
|---|---|---|---|
| 63 mm | 40 mm | 0.6 | 1.13 |
| 31 mm | 20 mm | 0.6 | 1.21 |
| 16 mm | 10 mm | 0.6 | 1.21 |
| 63 mm | 80 mm | 1.3 | 1.29 |
| 31 mm | 40 mm | 1.3 | 1.45 |
| 16 mm | 20 mm | 1.3 | 1.52 |

That suggests a rule. If sheets slide $v$ per frame and you rebuild every $k$ frames, choose a cell width $w$ with

$$w \ge 1.5 \, v \, k$$

In plain words: sheets should cross at most two thirds of a cell between rebuilds. That kept the loss at about 20% or less here.

**Worked example.** Sheets slide 2 mm per frame, with a rebuild every 8 frames. Then $w \ge 24$ mm. In a 1 m scene, 5 levels give 31 mm and 6 levels give 16 mm, so take 5.

This rule comes from two scenes with 3 mm gaps. Treat it as a starting point.

### One Sheet Folded Over Itself

A folded sheet is a single component. The sheet number is the same everywhere and helps nothing. Yet its layers slide just as badly: 57 reads when fresh, 90 after 10 frames, 129 after 20.

What tells two layers apart is where they sit on the **flat pattern**, the undeformed cloth. Two layers in the same cell come from distant places on it. So cut the pattern into a few large rectangles and use the rectangle's number as the sheet number:

| Label, after 5 levels | Fresh | 10 frames | 20 | 40 |
|---|---|---|---|---|
| None (mixed) | **57** | 90 | 129 | 200 |
| 4 rectangles | 62 | 64 | 69 | 76 |
| 32 rectangles (8 by 4) | 62 | 65 | 70 | 76 |
| 512 rectangles (32 by 16) | 63 | 65 | 71 | 77 |

- **The number of rectangles hardly matters here.** Four happen to match the four layers. Thirty-two do not depend on where the folds are and work as well.
- **It costs 9% when fresh,** more than in the four-sheet scene.
- **On the four sheets,** adding 32 rectangles to each sheet's number did some harm: 68 reads after 10 frames, not 66.
- **Every rectangle needs a number,** so the label takes more bits. With 4 sheets of 32 rectangles it is 7 bits.

For garments the flat pattern exists already: it is what the tailor cuts. For other meshes, any split into connected patches will do.

### Fixed Patches With a New Tree on Top

The other middle way fixes the lower part of the tree for good. Cut each sheet into connected patches once. Keep the small tree inside each patch, and rebuild only the tree above the patches. [[Leaf Size for Overlap and Contact Queries]] does this with patches of 8. It is re-braiding in its simplest form: the top tree starts from nodes inside the object trees.

Patches of the flat pattern, new top tree every frame:

| Triangles per patch, at most | Items to sort | Four sheets: fresh, frame 20 | Folded sheet: fresh, frame 20 |
|---|---|---|---|
| 8 | 34,112 and 32,768 | 62, 63 | 66, 66 |
| **32** | 8,192 | 61, 65 | 69, 70 |
| 128 | 2,048 | 65, 69 | 72, 71 |
| 2,048 | 128 | 77, 77 | 81, 81 |
| One per sheet, or 4 parts | 4 | 91, 89 | 95, 95 |

- **The last row is slower than the separate trees above** (91 against 82), because it sorts each sheet by its flat pattern and not by position.
- **It never decays,** and works for folds without any labels.
- **The sort is tiny.** 8,192 items stand for 200,000 triangles.
- **It never becomes the fastest tree either.** Fixed patches do not fit today's folds, so it stays 15% to 25% behind a fresh mixed tree.
- **A top tree may stay for some frames too.** With patches of 32 and a new top every 8 frames, reads averaged 67 and 68.

**Which one?** Compare what is sorted per frame, on average:

| Method, four sheets | Items sorted per frame | Reads, average | Reads, worst |
|---|---|---|---|
| Mixed, every 4 frames | 50,000 | 57 | 66 |
| Sheet number inside, every 8 | 25,000 | **56** | **61** |
| Sheet number inside, every 16 | 12,500 | 61 | 71 |
| Patches of 32, new top every 4 | **2,000** | 65 | 71 |

If building is a small share of your step, use the key. If you refresh the tree many times per step, as line searches do ([[Collision-Free Line Searches in GPU IPC]]), patches are worth a look.

### Rebuilding Only the Stale Groups

Can you keep the mixed tree and fix just the groups that went bad? This test cut the mixed tree into subtrees. After each refit it rebuilt every subtree whose boxes had grown past a limit, using only the triangles already in it:

| Largest group | Limit on growth | Four sheets, reads at frame 20, 40 | Sorted per frame |
|---|---|---|---|
| 64 | 1.2 times | 131, 253 | 27% |
| 1,024 | 1.2 times | 74, 94 | 25% |
| 16,384 | 1.2 times | 61, 63 | 29% |
| 16,384 | 2 times | 80, 89 | 11% |

- **Small groups cannot be fixed.** The group itself holds the wrong triangles. Sorting them again does not send them to another group.
- **Large groups can,** but then a quarter of all triangles is sorted in an average frame. A plain rebuild every 4 frames sorts the same amount and averages 57 reads.
- **Sliding is not local.** When a whole sheet moves, all groups go bad at about the same time. Partial rebuilds are for damage in few places, as [[Treelet Restructuring and Partial BVH Repair on GPUs]] shows with drifting objects.

### When to Rebuild

A fixed schedule is simple. If motion varies, let the tree tell you.

**The box-ratio test.** For each node, divide its area by the sum of its children's areas. Compare with the value at build time and average the change over all nodes. Lauterbach and others rebuild when the average passes 0.4 ([report](https://techreports.cs.unc.edu/papers/06-010.pdf)).

**The total-area test.** Add up the areas of all inner nodes, divide by the root's area, and compare with the value at build time. This is the usual cost estimate for a tree.

Both come almost free with a refit. How well do they follow the real slowdown?

| Mixed tree after | Box-ratio average | Total area | Real slowdown in reads |
|---|---|---|---|
| Four sheets, 5 frames | 0.22 | 1.5 times | 1.6 times |
| Four sheets, 10 frames | 0.62 | 2.5 | 2.5 |
| Four sheets, 20 frames | 1.85 | 5.5 | 5.0 |
| Folded sheet, 5 frames | 0.21 | 1.4 | 1.2 |
| Folded sheet, 10 frames | 0.49 | 1.9 | 1.6 |
| Folded sheet, 20 frames | 1.23 | 3.0 | 2.3 |

- **The limit of 0.4 is late here.** It was chosen for ray tracing. It fires after 5 to 10 frames, when contact queries are already up to 2.5 times slower.
- **Total area is easier to use.** It reads directly as "about this much slower", and errs on the high side for the folded sheet.
- **Neither raises a false alarm.** On the separate trees both stayed flat for 64 frames.

**A rule that needs no tuning.** Rebuild once the time lost since the last rebuild equals what a rebuild would cost:

$$\sum_{j} (q_j - q_0) \ge C$$

Here $q_0$ is the query time just after a build, $q_j$ the time $j$ frames later, and $C$ what a rebuild costs beyond a refit. If the slowdown grows by $a$ per frame, the best interval is about $\sqrt{2C/a}$ frames, and at that point the summed loss is exactly $C$. So the rule finds the best interval without knowing $a$. [[Ray-Tracing-Core Collision Detection]] has the same optimum as a formula.

**Worked example.** A rebuild costs 1.5 ms more than a refit, and queries slow down by 0.15 ms per frame. The losses are 0.15, 0.30, 0.45 and 0.60 ms. They sum to 1.5 ms at the fourth frame, so rebuild there. The formula gives $\sqrt{2 \cdot 1.5 / 0.15} \approx 4.5$.

The real curve bends upward, so the rule waits a little too long. In this note's four-sheet test, with three different rebuild costs, it came within 4% of the best fixed interval for the mixed tree and within 1% for the new key.

### Starting From Last Frame's Front

A walk down the tree stops at some set of nodes: leaves, and boxes that are too far away. That set is the **front**. If little moved, next frame's walk will stop at nearly the same places. So store the front and start there.

- **Sprout:** if a stored node is now close, go down from it.
- **Prune:** if two siblings are both in the front and their parent is now too far, store the parent.

**The gain has a ceiling.** In a binary tree a walk that reads $n$ nodes tests $2n$ boxes and stops at $n + 1$ of them. Starting from the front skips the inner boxes only, so it saves at most about half. Published numbers fit: 37% to 47% fewer box tests, and 12% to 21% less time in a serial run ([multi-core paper](https://gamma.cs.unc.edu/PCD/pccd.pdf)).

**A front only works if the tree stays.** A rebuild throws it away. And a refit tree that decays drags the front along. Boxes tested per query, four sheets:

| | Full walk, frame 1 | From the front, frame 1 | Full walk, frame 20 | From the front, frame 20 | Front size, frame 20 |
|---|---|---|---|---|---|
| Mixed, refit | 112 | 82 | 539 | 358 | 270 |
| One subtree per sheet | 169 | 107 | 162 | 104 | **82** |
| One subtree per sheet, never pruned | 169 | 93 | 162 | 169 | 166 |

- **Separate trees and fronts belong together.** The tree is never rebuilt, so the front lives on. The front removes 36% of the tests, which about pays back the slow start: a full walk in a fresh mixed tree tests 107.
- **Without pruning the gain is gone after 20 frames.** Tang and others skip pruning because it "will affect the parallel performance". They count the dead "phantom nodes" and rebuild the front when these exceed 45% of it.
- **It needs memory.** 82 entries of 4 bytes for each of 100,000 vertices and about 300,000 edges come to about 130 MB, if edges behave like vertices.
- **Each entry is a separate read.** A walk loads two boxes at once. A front of 82 loads 82 single boxes from scattered places. So fewer *tests* may still mean more *reads*. This is a reason why fronts are less attractive on GPUs than the test counts suggest.

### Skipping Your Own Sheet

With separate subtrees you can choose which trees to search. In the four-sheet scene, 25 of the 82 reads were spent in the query's own sheet. Where the cloth is flat, these find only the vertex's own neighborhood, most of which a solver discards.

A sheet cannot touch itself while it is flat enough. The classic test collects the normals of a patch into a cone. If the cone's opening angle stays below 180 degrees, and the patch does not cross itself when flattened along the cone's axis, it cannot touch itself ([survey](https://cgvr.cs.uni-bremen.de/papers/cgf/deform_colldet_cgf.pdf)). A GPU method from 2018 combines such cones with a spatial hash and reports collision detection 6 to 8 times faster than earlier GPU methods ([PSCC](https://min-tang.github.io/home/PSCC/)).

Skipping would leave 57 reads here, close to the mixed tree's 53. But the scene is made of flat waves. A real sleeve has folds, and each fold needs the search.

### Choosing

```mermaid
flowchart TD
    A["Tree over<br/>moving cloth"] --> B{"Do layers slide<br/>over each other?"}
    B -- no --> C["Mixed tree,<br/>refit, rare rebuilds"]
    B -- yes --> D{"Can you change<br/>the sort key?"}
    D -- "no" --> E["Mixed tree, rebuild<br/>every 2 to 4 frames"]
    D -- yes --> F{"Is building a<br/>large cost?"}
    F -- no --> G["Sheet or pattern number<br/>inside the key,<br/>rebuild every 8 or so"]
    F -- yes --> H["Fixed patches of 32,<br/>rebuild the top tree"]
```

The frame counts belong to 2 mm of sliding per frame. Scale them to yours.

## ***Where It Is Now***
---
*As of December 26, 2026, the pieces exist in public code, but no library documents a tree made for sliding layers, and no GPU timing of the choice was found.*

**NVIDIA Warp 1.20** accepts a group number per item ([docs](https://nvidia.github.io/warp/v1.20/api_reference/_generated/warp.Bvh.html)). Items of one group "occupy an entire subtree", and a kernel can start there:

```python
bvh = wp.Bvh(lowers=lowers, uppers=uppers, groups=sheet_id)   # one subtree per sheet

@wp.kernel
def count_other(bvh: wp.uint64, sheets: int, lo: wp.array(dtype=wp.vec3),
                hi: wp.array(dtype=wp.vec3), sheet: wp.array(dtype=int),
                out: wp.array(dtype=int)):
    i = wp.tid()
    for g in range(sheets):
        if g == sheet[i]:
            continue                               # skip the own sheet
        root = wp.bvh_get_group_root(bvh, g)
        hit = int(0)
        for hit in wp.bvh_query_aabb(bvh, lo[i], hi[i], root):
            out[i] += 1
```

- **`groups`** takes one 32-bit integer per box.
- **The last argument** of the query is the node to start from.
- **`bvh_get_group_root`** finds the top of a group's subtree. For a number that does not exist it returns -1, and a query from -1 searches the **whole** tree ([docs](https://nvidia.github.io/warp/v1.20/language_reference/_generated/warp.bvh_get_group_root.html)). So a wrong number is not empty, it is slow and returns too much.
- **Limits.** The experimental `cubql` builder does not support groups. For trees built with `sah` or `median`, the stack is only guaranteed to be deep enough if a query starts at a group's root, not at the top.
- **It is the "separate" extreme.** To get the middle way in Warp, make the group number from the coarse cell *and* the sheet. How well its builder handles thousands of groups was not tested here.

The code follows the documentation and was not run.

**Newton** leaves the decision to the user. Its cloth solver refits by default and offers `rebuild_bvh()`, because refitting alone "can lead to deterioration of the BVH's quality" ([docs](https://newton-physics.github.io/newton/latest/api/_generated/newton.solvers.SolverVBD.html)). The page names no test for when, and no grouping by garment.

**fast-collision-detection** is the only project found that names components. Its scene list includes "Two-Layer Shear", which is sliding layers. Its README gives only totals, so what the component-aware splits gain there is not known ([README](https://github.com/LuckyIYI/fast-collision-detection)).

**A warning about fronts.** The same project carries a front-tracking baseline. A change that scores it found that its front never shrinks, although a comment promises a reset every 10 steps. In one scene the edge front grew to 109 million entries against room for 2 million. What does not fit is silently dropped. Across 12 scenes the method missed 28% of the critical edge contacts on average. With larger buffers it found practically all contacts, at 8.9 GB ([PR 94](https://github.com/LuckyIYI/fast-collision-detection/pull/94)). The GPU paper from 2018 also names front memory as its main limit: about 900 MB for 524,288 primitives ([paper](https://min-tang.github.io/BVH-OR/files/eg2018.pdf)).

## ***Trade-offs & Open Problems***
---
*The sort key is the cheapest thing to try. The open question is how much of the gain in reads turns into time on a GPU.*

| Choice | Gains | Costs |
|---|---|---|
| Mixed tree | Fast when fresh, no labels | Unusable after a few frames of sliding |
| One subtree per sheet | Never rebuilt, keeps fronts, can skip sheets | Slow where many layers touch, no help with folds |
| Sheet number inside the key | Fast when fresh, decays slowly, no new code after the key | One number to choose; still needs rebuilds |
| Fixed patches, new top | Never decays, tiny sort, handles folds | 15% to 25% more reads than a fresh mixed tree |
| Partial rebuilds | Good for local damage | Useless for whole sheets sliding |
| Front tracking | Up to half the box tests | Memory, scattered reads, lost at each rebuild |

- **No GPU timings.** Reads are only part of the cost. Threads that wait for each other can change the ranking ([[Warp Divergence and Warp-Level Primitives]]).
- **Simple motion.** Both scenes slide at constant speed. Real garments stick, slip and crumple. Crumpling damages all trees, whatever the key.
- **Even cells.** One cell size fits the whole scene. A scarf that whips past a still coat would want large cells near the scarf only.
- **Key length.** Coarse bits, sheet number and fine bits share 64 bits. With 32-bit keys, 5 coarse levels, 2 bits for the sheet and 5 fine levels just fit. Whether 10 levels in total are fine enough depends on the scene.
- **Tearing and cutting** change components. Labels then need an update, but a stale label only costs speed. The contacts found stay correct.
- **Other builders.** Splitting by surface area ([[Wide BVH Construction on GPUs]]) sees flat boxes and may separate layers on its own. This was not tested.

## ***Resources***
---
*Start with the re-braiding paper for the idea of a movable border between two trees, and the Warp page for what you can use today.*

- [Benthin and others, Improved Two-Level BVHs using Partial Re-Braiding](https://www.sci.utah.edu/~wald/Publications/2017/rebraiding/rebraiding.pdf) (HPG 2017): opening object trees where they overlap.
- [Warp `Bvh`](https://nvidia.github.io/warp/v1.20/api_reference/_generated/warp.Bvh.html), [`bvh_get_group_root`](https://nvidia.github.io/warp/v1.20/language_reference/_generated/warp.bvh_get_group_root.html) and [changelog](https://nvidia.github.io/warp/v1.18/project/changelog.html): grouped trees.
- [Newton `SolverVBD`](https://newton-physics.github.io/newton/latest/api/_generated/newton.solvers.SolverVBD.html): refit by default, rebuild by hand.
- [fast-collision-detection](https://github.com/LuckyIYI/fast-collision-detection) (copy of December 8, 2026) and [PR 94](https://github.com/LuckyIYI/fast-collision-detection/pull/94): a component-aware tree, and how a front can fail.
- [Teschner and others, Collision Detection for Deformable Objects](https://cgvr.cs.uni-bremen.de/papers/cgf/deform_colldet_cgf.pdf), and the [2004 version](https://cgvr.cs.uni-bremen.de/papers/cgf/deform_colldet_eg04.pdf): trees that follow the mesh, normal cones, refitting.
- [Lauterbach and others](https://techreports.cs.unc.edu/papers/06-010.pdf) (2006): the box-ratio test.
- [Tang and others, multi-core](https://gamma.cs.unc.edu/PCD/pccd.pdf) and [Collision-Streams](https://gamma.cs.unc.edu/CSTREAMS/i3d.pdf) (GPU): front tracking.
- [Wang and others](https://min-tang.github.io/BVH-OR/files/eg2018.pdf) (2018): choosing between refit, rebuild and restructuring from counters.
- [NVIDIA's ray tracing best practices](https://developer.nvidia.com/blog/best-practices-for-using-nvidia-rtx-ray-tracing-updated/): when to merge and when to separate.
- **Not read:** the PSCC paper itself (the publisher's page refused it, so only the authors' project page was used), and the source code of fast-collision-detection's tree.
- The counts come from this note's own CPU model in C++, with two synthetic scenes. Placing the sheet number inside the key, and the pattern-number version for folds, are this note's own constructions. No published test of either was found.

## ***Related Notes***
---
*The trees, their repair, and the solvers that search them.*

- [[8-Wide BVHs for Collision and Overlap Queries]] — Where the problem with sliding sheets first showed up.
- [[Leaf Size for Overlap and Contact Queries]] — Patches of connected triangles in the leaves.
- [[Treelet Restructuring and Partial BVH Repair on GPUs]] — Repairing a mixed tree, and when that works.
- [[Vertex Covers and Symmetric Self-Collision Queries]] — Finding each pair once.
- [[Wide BVH Construction on GPUs]] — The builders behind the sort key.
- [[Ray-Tracing-Core Collision Detection]] — A formula for the rebuild interval.
- [[Escape Links and Ropes - Stackless Tree Layouts]] — Walking a subtree without a stack.
- [[Collision-Free Line Searches in GPU IPC]] — A solver that refreshes its tree many times per step.
- [[Incremental GPU Broad Phases with Found and Lost Pairs]] — Reusing last frame's results for whole bodies.
- [[Per-Vertex Displacement Bounds Instead of Global CCD]] — A cloth solver built on these queries.
- [[Sorting and Hashing on GPUs]] — Morton codes and the sort.
- [[Warp Divergence and Warp-Level Primitives]] — Why fewer reads need not mean less time.
- [[GPU Tree Construction - LBVH, Radix Trees and Octrees]] — Planned: how a sorted key becomes a tree.
- [[Approximate Contact Search on GPUs]] — Following sliding contacts from step to step instead of searching a tree.
- [[Contact Filtering on GPUs]] — Skipping pairs by group, with counts for a layered-cloth scene.
- [[GPU Contact Detection for Cloth and Soft Bodies]] — Planned: the queries themselves.
- [[Seeding Nearest-Neighbor Searches on GPUs]] — Another way to reuse the last search: its answer as a starting radius.
