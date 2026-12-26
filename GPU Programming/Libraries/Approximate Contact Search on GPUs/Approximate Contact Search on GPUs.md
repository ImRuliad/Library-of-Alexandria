---
tags:
  - gpu-programming
  - libraries
  - collision-detection
  - self-collision
  - nearest-neighbor
  - cloth
  - physics-simulation
aliases:
  - Approximate Collision Detection
  - st-knn
  - Spatio-Temporal Neighbor Caching
  - STNC
  - Graph-JFA
status: complete
sources:
  - https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/README.md
  - https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/docs/st_knn_paper.html
  - https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/paper/sections/03_method.tex
  - https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/cuda/src/st_knn.cu
  - https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/LEADERBOARD.md
  - https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/docs/results/suite-v3-a100.md
  - https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/docs/cuda.md
  - https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/docs/warp.md
  - https://cgvr.cs.uni-bremen.de/papers/cgf/deform_colldet_cgf.pdf
  - https://user.informatik.uni-bremen.de/zach/talks/vr05_colldet_tut/Stochastic_Closest_Features.pdf
  - https://www.comp.nus.edu.sg/~tants/jfa.html
  - https://www.cs.princeton.edu/cass/papers/www11.pdf
  - https://courant.nyu.edu/gcl/papers/2020-IPC-A-Technical.pdf
  - https://huggingface.co/darkaIO/nedo-full-cpu
  - https://isaac-sim.github.io/IsaacLab/develop/source/how-to/solver_tuning_vbd.html
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Exact, Approximate and Truncated|Exact, Approximate and Truncated]]
    - [[#Recall|Recall]]
    - [[#Birth and Drift|Birth and Drift]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Five Places to Look|Five Places to Look]]
    - [[#The Kernel|The Kernel]]
    - [[#The Spatial Search Is a Lottery on Purpose|The Spatial Search Is a Lottery on Purpose]]
    - [[#When to Search Again|When to Search Again]]
    - [[#What Each Part Is Worth|What Each Part Is Worth]]
    - [[#Speed Is What Breaks the Schedule|Speed Is What Breaks the Schedule]]
    - [[#How Many to Keep|How Many to Keep]]
    - [[#A Full Buffer Loses the Wrong Ones|A Full Buffer Loses the Wrong Ones]]
    - [[#What a Missed Contact Does|What a Missed Contact Does]]
    - [[#Getting the Guarantee Back|Getting the Guarantee Back]]
    - [[#Choosing|Choosing]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A cloth solver asks the same question hundreds of times per second, and the answer barely changes. An approximate search starts from the last answer and only touches it up. It is fast, and it sometimes misses a contact. This note is about when that is acceptable.*

- **The idea.** Each vertex remembers its four nearest triangles. Every step it checks them again, asks its mesh neighbors what they found, and walks to triangles next door. Only now and then does it search space.
- **Two jobs, two tools.** In this note's test, passing answers around handled *sliding* contacts almost alone. It never found a sheet that arrived from outside. Only the spatial search does that.
- **Measured gain: 1.2 to 3.4 times.** The open-source project behind this method reports 1.47 ms against 3.70 ms for its own exact tree on an A100, and 4.58 against 5.71 ms on a Tesla T4. It finds 99.9% of the critical contacts ([A100](https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/docs/results/suite-v3-a100.md), [leaderboard](https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/LEADERBOARD.md)).
- **Recall is an average, and safety is not.** At 99.9%, a scene with 100,000 critical contacts still misses about 100 of them every step.
- **A full buffer can be worse than an approximate search.** With its default buffers, Newton's exact search kept only 71% of the critical vertex-triangle contacts on the same scenes.
- **How many contacts you keep matters most.** In a closed-loop cloth test, keeping four per query let the cloth cross itself with the approximate *and* the exact search. Keeping 16 with the exact search never did ([CUDA docs](https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/docs/cuda.md)).
- **Safe use.** Search approximately inside the iterations, and let an exact check decide whether the step is accepted.

## ***The Problem***
---
*Finding contacts from scratch wastes what the last step already knew. But starting from old answers can hide new ones.*

A solver with 300 steps per second moves cloth by a few millimeters per step at most. The triangle nearest to a vertex is usually the same as before, or right beside it. An exact search ignores that. It refits a tree or refills a grid, then every vertex and edge searches again ([[8-Wide BVHs for Collision and Overlap Queries]]).

So there is a tempting shortcut: keep the old answer and repair it. The trouble is that a repaired answer has no proof. Three questions follow:

1. What does the repair find, and what can it never find?
2. What does a missed contact do to the solver?
3. How do you get a guarantee back without paying for the full search every time?

## ***Foundations***
---
*Three ways to lose a contact, and the word that measures it.*

### Exact, Approximate and Truncated

| Search | What it promises | How contacts get lost |
|---|---|---|
| **Exact** | Every pair within radius $r$ | Not at all |
| **Exact, small buffer** | It *visits* every pair | The buffer is full, the rest is dropped |
| **Exact, nearest K** | The K closest pairs | Pairs beyond the K-th |
| **Approximate, nearest K** | Probably the K closest pairs | Both: beyond the K-th, or never looked at |

People worry about the last row. The second and third rows lose contacts too, and often more of them.

### Recall

**Recall** is the share of true contacts that the search found:

$$\text{recall} = \frac{\text{true contacts found}}{\text{all true contacts}}$$

The project scores two kinds, for vertex-triangle (VT) and edge-edge (EE) pairs:

- **Critical recall:** only pairs closer than half the search radius, over a window of three steps.
- **Top-4 recall:** the four nearest pairs of each query.

Its limits are 100% for "exact", 99.5% for "high recall" and 95% for "fast" ([README](https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/README.md)).

**Worked example.** A scene has 100,000 critical contacts, as the first test scene below does. At 99.9% recall, 100 are missed in each step. At 300 steps per second that is 30,000 misses per second of motion. Most are harmless: the pair was found one step later, or a neighbor's contact held the cloth. The score does not say which ones were not.

### Birth and Drift

There are two ways a contact appears:

- **Drift.** The vertex slides along a surface that it already knows. The next triangle touches the old one. A walk on the mesh finds it.
- **Birth.** A new surface comes close for the first time. Nothing in the vertex's memory points to it, nor in its neighbors' memories. Only a search in *space* can find it.

Nearly everything about these methods follows from this split.

## ***How We Got Here***
---
*The idea is over twenty years old. What changed is that it now runs beside an exact search on the same GPU, with a score.*

- **2004, random pairs on CPUs.** Guy and Debunne, and Raghupathi and others, keep a list of "active pairs", move each to a local minimum of distance, and add some random pairs every step to find new contacts. The survey by Teschner and others says that such methods allow "no exact or physically-correct simulation" ([survey](https://cgvr.cs.uni-bremen.de/papers/cgf/deform_colldet_cgf.pdf)). A tutorial from 2005 is as plain: the method "cannot be proven error-free" ([slides](https://user.informatik.uni-bremen.de/zach/talks/vr05_colldet_tut/Stochastic_Closest_Features.pdf)).
- **2006, jump flooding.** Rong and Tan fill a grid on the GPU by letting each cell copy the best answer from cells some distance away. The result is close to exact, but not exact ([page](https://www.comp.nus.edu.sg/~tants/jfa.html)). The "JFA" in the project's **Graph-JFA** comes from here. Its neighbors are on a mesh, not on a grid.
- **2011, neighbors of neighbors.** NN-Descent builds nearest-neighbor lists on one principle: "a neighbor of a neighbor is also likely to be a neighbor" ([paper](https://www.cs.princeton.edu/cass/papers/www11.pdf)). [[Approximate Nearest Neighbor Search on GPUs]] covers its descendants for vector search. There, a missed neighbor costs a slightly worse answer. Here it can cost a hole in the cloth.
- **2026, the fast-collision-detection project.** It joins these parts for cloth on Metal, CUDA and Warp, and calls the method **spatio-temporal neighbor caching (STNC)**, or `st-knn` in the code ([paper draft](https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/docs/st_knn_paper.html)).

## ***How It Works***
---
*Collect a handful of candidates from cheap places, measure their distance now, keep the best four. The rest is choosing the places.*

### Five Places to Look

```mermaid
flowchart LR
    A["My contacts from<br/>the last step"] --> P["Candidate<br/>pool"]
    B["Hints from triangles<br/>that found me"] --> P
    C["Contacts of my<br/>mesh neighbors"] --> P
    D["Spatial hash,<br/>every s steps"] --> P
    P --> T["Measure distance,<br/>keep nearest K"]
    T --> W["Walk to triangles<br/>beside the best ones"]
    W --> T
    T --> O["Pairs closer than r<br/>go to the solver"]
    T -. "memory for<br/>the next step" .-> A
```

| Source | Finds | Cost |
|---|---|---|
| **Old contacts** | What has not changed | K distance tests |
| **Reverse hints** | Pairs that the other side saw first | A few tests and one write each |
| **Mesh neighbors** (Graph-JFA) | What spreads across a sheet | One or more tests per neighbor |
| **Spatial hash** | Births | A table to build, many tests |
| **Walk on the target** | Drift | A few tests per step of the walk |

**Every candidate is measured again at its current position.** So the method reports no false contacts: the project counts zero invalid pairs in all its scenes. It only errs by leaving something out.

### The Kernel

This is a simplified version for vertex-triangle pairs, without reverse hints. The project's kernel is much longer. Its four cooperating threads per vertex and its other tricks are left out.

```cuda
struct Slot { float d2; int face; };                   // face < 0: empty, d2 = infinity

__device__ void offer(Slot best[4], int f, const Mesh& m, int v) {
  if (f < 0 || sharesVertexOrRing(m, v, f)) return;
  for (int i = 0; i < 4; i++) if (best[i].face == f) return;   // already kept
  float d2 = pointTriangle2(m, v, f);                          // distance NOW
  int i = 3;
  if (d2 > best[3].d2 || (d2 == best[3].d2 && f > best[3].face)) return;
  for (; i > 0 && (d2 < best[i-1].d2 ||
                  (d2 == best[i-1].d2 && f < best[i-1].face)); i--) best[i] = best[i-1];
  best[i] = {d2, f};
}

__global__ void findNearFaces(Mesh m, const Slot* prev, Slot* next, bool search) {
  int v = blockIdx.x * blockDim.x + threadIdx.x;
  if (v >= m.numVerts) return;
  Slot best[4];
  for (Slot& s : best) s = {INFINITY, -1};

  for (int i = 0; i < 4; i++) offer(best, prev[4*v + i].face, m, v);   // 1. my old contacts
  for (int k = 0; k < 8; k++) {                                        // 2. my neighbors' best
    int n = m.vertNbr[8*v + k];
    if (n >= 0) offer(best, prev[4*n].face, m, v);
  }
  if (search)                                                          // 3. look in space
    for (int c = 0; c < 8; c++)
      for (int s = 0; s < 8; s++) offer(best, m.bucket[8*cellOf(m, v, c) + s], m, v);
  int done[3] = {-1, -1, -1};
  for (int step = 0; step < 3; step++) {                               // 4. walk the target
    int f = -1;
    for (int i = 0; i < 4 && f < 0; i++) {
      int g = best[i].face;
      if (g >= 0 && g != done[0] && g != done[1] && g != done[2]) f = g;
    }
    if (f < 0) break;
    done[step] = f;
    for (int k = 0; k < 3; k++) offer(best, m.faceNbr[3*f + k], m, v);
  }
  for (int i = 0; i < 4; i++) next[4*v + i] = best[i];
}
```

- **`offer`** is a small insertion sort that keeps the four nearest. The second half of each comparison breaks ties by triangle number, so the result does not depend on the order of arrival.
- **`pointTriangle2`** measures the squared distance at the *current* positions. A stored distance is never trusted.
- **`sharesVertexOrRing`** drops triangles that contain the vertex or touch its direct neighbors. They are always close and are not contacts.
- **Part 1 and 2** read only `prev`, and results go only to `next`. So threads never read a half-written list, and no atomics are needed.
- **Part 3** runs only when `search` is true. It reads the 2 by 2 by 2 cells around the vertex, with 8 slots each.
- **Part 4** opens the best triangle that was not opened yet and offers its three neighbors. It does so three times, one less than the number of slots.
- **A cached triangle may lie beyond `r`.** It is kept as a stepping stone, and only pairs within `r` go to the solver.

Compiled as ordinary C++ and run on the CPU, this kernel found 94% to 96% of the critical contacts in the two sliding scenes below. It was not compiled with `nvcc` or run on a GPU.

### The Spatial Search Is a Lottery on Purpose

A normal grid needs a count, a prefix sum and a scatter, so that every cell gets as much room as it needs ([[Sorting and Hashing on GPUs]]). This one skips all that. Each cell has exactly 8 slots. When a cell overflows, **reservoir sampling** decides who stays: the $n$-th arrival replaces a random slot with probability $8/n$. Every triangle in the cell then has the same chance.

- **It is one pass** with one atomic counter per cell.
- **It forgets most of a crowded cell.** In this note's four-sheet scene a cell holds about 55 triangles, so a triangle has a chance of roughly 1 in 7.
- **That is enough,** because the sample only has to land *somewhere* near. One triangle of the right sheet is a seed, and the walk does the rest. The next search draws a new sample.

The project's version files triangles by center, gives very wide ones extra entries, and scans more cells when one is crowded ([source](https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/cuda/src/st_knn.cu)). It builds no table for edges. Edge pairs come from the triangles that the edge's two end points found.

### When to Search Again

The search runs every $s$ steps. The project's settings are $s = 2$ for high recall and $s = 6$ for speed. A fixed schedule fails when something moves fast. So a check runs first in every step: if any vertex has moved more than $r/2$ since the last search, search now. The project folds this check into the kernel that refreshes its state, so the CPU never waits for it.

**How much warning is there?** Suppose both sides move at most $\mu$ per step. Their gap shrinks by at most $2\mu$. To fall from $r$ to the critical $r/2$ takes at least

$$\frac{r/2}{2\mu} = \frac{r}{4\mu} \text{ steps}$$

In plain words: slow contacts are visible for a while before they matter. The paper draft states this bound too.

**Worked example.** Take the radius of 7.5 mm from the project's usage examples and 300 steps per second. A search every 6 steps is early enough if $r/(4\mu) \ge 6$, so $\mu \le 0.31$ mm per step, or 94 mm/s. That is a gentle drape. Cloth thrown at 1 m/s moves 3.3 mm per step and must rely on the movement check.

**The check is not a proof.** Two sheets can each move just under $r/2$ and close a gap of $r$ without triggering it. It works in practice because the search reaches further than $r$ and the memory keeps those distant triangles. The strict version is in [[#Getting the Guarantee Back|Getting the Guarantee Back]].

### What Each Part Is Worth

This note tested a simplified copy of the method on the CPU, for vertex-triangle pairs only. Search radius 5 mm, triangle edges 6 to 7 mm, four contacts kept:

- **Sliding:** four wavy sheets about 2 mm apart, 78,000 triangles, moving 1 mm per step.
- **Folded:** one sheet in folds 2.5 mm apart, 77,000 triangles, running along its folds by 1 mm per step.
- **Arriving:** one sheet lands on another at 1 mm per step.

Critical recall in a single step (share of the four nearest that were found, counting only those closer than 2.5 mm):

| Parts in use | Sliding | Folded | Arriving |
|---|---|---|---|
| Hash only, every step | 21.9% | 18.6% | 37.2% |
| Memory + hash every 2 steps | 41.0% | 28.3% | 96.6% |
| ... + mesh neighbors | 75.9% | 64.4% | 98.4% |
| ... + walk (no mesh neighbors) | 94.5% | 84.6% | 100% |
| ... + mesh neighbors + walk | 97.7% | 94.1% | 100% |
| **All five** | **98.4%** | **95.9%** | **100%** |
| All five, hash every 12 steps | 98.0% | 94.9% | 100% |
| All five, hash only in the first step | 97.9% | 94.6% | **0%** |

- **The last row shows the split.** Without further searches, sliding contacts are still followed. The arriving sheet is never seen.
- **The walk is the strongest single part** for sliding.
- **Searching more often hardly helps sliding.** From every 12th step to every step, recall rose from 98.0% to 98.8%, while distance tests per vertex rose from 23 to 55.
- **What is missed is rarely the nearest.** With all five parts, the nearest triangle was wrong for 0.04% of the vertices with a contact in the sliding scene and 0.57% in the folded one. The misses are mostly numbers two to four, on the other side of the cloth.

The project's scores are higher than these. Its version has more in it, its radius is larger, and its scenes and scoring differ. Read the table as a ranking of the parts.

### Speed Is What Breaks the Schedule

The arriving sheet again, now faster. How many vertices did *not* know their nearest triangle in the step when it first became critical?

| Motion per step | Every 2 steps | Every 6 | Every 12 | Every 12, with movement check |
|---|---|---|---|---|
| Up to 2 mm | 0% | 0% | 0% | 0% |
| 4 mm | 0% | 0.25% | **100%** | 0% |
| 8 mm | 0% | **100%** | **100%** | 0% |

There is no gentle decline. Either a search falls between "in reach" and "critical", or a whole sheet arrives unseen. An average over many scenes hides that. The project saw the same: adding the check raised recall in its fast-motion scene from 75% to 100% ([paper draft](https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/docs/st_knn_paper.html)).

### How Many to Keep

Four slots are cheap. They are also few. Share of the contacts that fit, if the search were perfect:

| Slots per vertex | Sliding: all within 5 mm | Sliding: critical | Folded: all | Folded: critical |
|---|---|---|---|---|
| 1 | 7% | 29% | 9% | 18% |
| 4 | 28% | 84% | 36% | 65% |
| 8 | 54% | 99% | 69% | 95% |
| 16 | 93% | 100% | 100% | 100% |

- **In layered cloth, four slots fill up with one side.** The sheet below takes them, and the sheet above gets none.
- **A score over the top four does not show this.** The project's exact tree keeps four per query and scores 100%, so contacts beyond the fourth cannot count against it. This is this note's reading of the tables.
- **More slots help the search as well.** With 8 slots, this note's version found 99.97% and 99.7% of the critical contacts among the nearest 8, for about 10% more distance tests. More slots mean more seeds.
- **Finer meshes need more.** The number of triangles within $r$ grows with $(r/h)^2$, where $h$ is the edge length.

### A Full Buffer Loses the Wrong Ones

Many engines store contacts in a fixed number of slots, first come, first served. The order of arrival is the order in the tree, not the distance. This note compared that with keeping the nearest, for two sheets and a radius of 6 mm:

| Edge length | Found per vertex | Slots | Critical kept, first come | Critical kept, nearest |
|---|---|---|---|---|
| 6 mm | 10 | 8 | 77% | 100% |
| 3 mm | 30 | 16 | 47% | 100% |
| 2 mm | 97 | 32 | 23% | 100% |
| 1.5 mm | 180 | 32 | 7% | 95% |

Arrival order was modeled by triangle number, so a real tree will give other figures. The real case points the same way. With 16 and 32 slots, Newton's search dropped 95 million vertex-triangle entries on the project's scenes and kept 71% of the critical ones. In one scene, a fold with 32,000 vertices, it kept 12%. With buffers large enough, it found practically all of them in nearly the same time: 36.0 ms against 34.8 ms ([A100 results](https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/docs/results/suite-v3-a100.md)).

So the first question about a solver that lets cloth through is not "is the search exact?" It is "was a buffer full?"

### What a Missed Contact Does

It depends on what the solver uses contacts for:

| Solver | Uses the list for | A missed pair means |
|---|---|---|
| Penalty forces | Pushing apart | No push this step; often repaired by the next one |
| Barrier with a step limit (IPC) | The barrier *and* the largest safe step | Neither: the pair may pass through in one step |
| Per-vertex limits | The distance to the nearest surface | A limit that is too large |

**The barrier method.** IPC's argument rests on completeness. Its list "contains all surface primitive pairs" closer than a limit, so all others are known to be at least that far away ([supplement](https://courant.nyu.edu/gcl/papers/2020-IPC-A-Technical.pdf)). Take one pair out and that sentence is false. See [[Collision-Free Line Searches in GPU IPC]].

**Per-vertex limits.** A vertex may move a bit less than half the distance to the nearest surface ([[Per-Vertex Displacement Bounds Instead of Global CCD]]). If nothing is found, the search radius takes the place of the distance. A miss therefore turns "stay put" into "go ahead".

**A test.** A sheet of 6,400 vertices is pushed onto another one by 2 mm per step and slides sideways. Each vertex may move 0.45 of the smallest distance that its search reports, less a 0.1 mm margin. After 100 steps, how many vertices have ever been on the wrong side?

| Search | Critical recall | Went through |
|---|---|---|
| Exact, all contacts kept | 100% | **0** |
| All five parts, every 2 or 6 steps | 99.77% | **0** |
| All five parts, every 12 steps | 99.72% | 89 |
| All five parts, every 12 steps, with movement check | 99.77% | **0** |
| All five parts, one slot instead of four | 91.9% | 1,084 |
| Memory + hash every 2 steps | 92.1% | 1,472 |
| **Exact, but only the first 4 found are kept** | not scored | **2,908** |

- **Less than 0.1 points of recall separate 0 from 89.** The average cannot tell a safe setting from an unsafe one.
- **The exact search with a small buffer did worse than every approximate search in the table.**
- **This solver is forgiving.** It needs only the *nearest* surface, which the method rarely gets wrong. It also limits motion to 2.25 mm per step, so nothing arrives by surprise.
- **Zero in one test is not a proof.** It is one scene and one random seed, with vertices against triangles only.

**A solver that needs every pair is less forgiving.** NeDO, the Neural Deformable Optimizer of December 2026, is such a solver according to the project. The project put its own search into it and counted the runs in which two layers of cloth crossed, on an H100 ([CUDA docs](https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/docs/cuda.md)):

| Search | Kept per query | Runs with a crossing |
|---|---|---|
| Approximate | 4 | Nearly all |
| **Exact tree** | **4** | **Nearly all** |
| Approximate | 8 | 5 of 60 |
| Exact tree | 16 | 0 of 60 |
| NeDO's own exact grid | not stated | 0 of 60 |

This is the most useful table in the project. Keeping four was fatal with either search. Going from the approximate search with 8 to the exact one with 16 removed the last failures, but both things changed at once, so it does not say which one did it.

Why would a solver need more than the nearest surface? One page on NeDO lists a **Divide and Truncate** part taken from Newton ([model page](https://huggingface.co/darkaIO/nedo-full-cpu)). That method puts a separating plane between each close pair ([[Planar Divide-and-Truncate vs Convex Collision-Free Regions]]). A pair that is not in the list gets no plane. That this explains the crossings is this note's inference.

### Getting the Guarantee Back

**1. Search approximately, accept exactly.** Inside a time step a solver may search many times. Errors in the early rounds only cost quality, as long as the last word is exact. If the exact check finds a violation, go back and repeat with the exact list.

Does it pay? Let an exact search cost $e$, an approximate one $a$, with $n$ searches per accepted step. Then $n a + e < n e$ requires

$$n > \frac{e}{e - a}$$

| GPU and setting | Exact | Approximate | Searches needed to win |
|---|---|---|---|
| Tesla T4, high recall | 5.71 ms | 4.58 ms | 6 |
| Tesla T4, fast | 5.71 ms | 3.04 ms | 3 |
| A100, high recall | 3.70 ms | 1.47 ms | 2 |
| A100, fast | 3.70 ms | 1.09 ms | 2 |

Times are the project's sums over 13 scenes. The formula is this note's, and it assumes that the exact check costs as much as one exact search. **If you search once per step, there is nothing to gain.** Use the exact tree.

**2. An exact list that lasts.** Search a little further than needed, by a margin $m$, and keep *everything* found. The list stays complete until something has moved more than $m/2$:

$$\text{valid while } 2 \cdot \max_i |x_i - x_i^{\text{search}}| \le m$$

Two points that each move $m/2$ toward each other close a gap of $m$, and no more. Particle codes have used such lists for decades. This is the movement check from above, made strict: full search, full list, and a margin that covers the motion.

Distance tests per vertex and step in this note's scenes (common drift of the scene removed, no contact missed in any row):

| Motion per step | Exact every step | Margin 2 mm | Margin 4 mm |
|---|---|---|---|
| 0.25 mm, folded | 58 | **46** (8 searches in 24 steps) | 52 (4) |
| 0.25 mm, sliding | 71 | **49** (6) | 58 (3) |
| 1 mm, folded | 58 | 89 (24) | 79 (12) |
| 1 mm, sliding | 71 | 99 (24) | 91 (12) |

The grid's own cost comes on top and favors fewer searches. The lesson: a strict list pays for slow motion, and the approximate method wins where motion is a large part of the radius. The five-part search took 26 to 40 tests at 1 mm in larger versions of these two scenes.

**3. Limit the motion.** If the solver caps how far a vertex moves per step, you can choose the cap so that no birth goes unseen. Per-vertex limits do this as a side effect.

**4. Always count what you drop.** The project's kernels raise the pair counter first and write only while there is room. So the counter can end up above the capacity, and that shows the loss ([source](https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/cuda/src/st_knn.cu)). It costs nothing extra. A step with an overflow should not be accepted silently.

### Choosing

```mermaid
flowchart TD
    A["Contact search<br/>for a moving mesh"] --> B{"Would one crossing<br/>ruin the run?"}
    B -- "no: games,<br/>previews" --> C["Approximate, 4 to 8 slots,<br/>movement check on"]
    B -- yes --> D{"Several searches per<br/>accepted step?"}
    D -- no --> E["Exact tree, slots sized<br/>to the peak count"]
    D -- yes --> F["Approximate inside,<br/>exact check at the end"]
```

## ***Where It Is Now***
---
*As of December 26, 2026, one project publishes scored results. Its exact tree has been catching up, so the gain from being approximate is smaller than it was three weeks ago on the same GPU.*

**Summed GPU time over 13 scenes** (100% recall for the exact tree, 99.9% critical for "high recall", 98.6% VT and 99.1% EE for "fast"):

| GPU | Exact 8-wide tree | Approximate, high recall (s = 2) | Approximate, fast (s = 6) |
|---|---|---|---|
| Apple M5 | 5.55 ms | 4.15 ms (1.3x faster) | 3.11 ms (1.8x) |
| Tesla T4 | 5.71 ms | 4.58 ms (1.2x) | 3.04 ms (1.9x) |
| A100 | 3.70 ms | 1.47 ms (2.5x) | 1.09 ms (3.4x) |

*M5 and T4: [leaderboard](https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/LEADERBOARD.md). A100: [separate run](https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/docs/results/suite-v3-a100.md) at one commit.*

- **The gap moved.** The README of December 8 had 2.95 against 6.79 ms on the T4, a factor of 2.3, over 9 scenes. The scene set has changed since, so the two are not directly comparable.
- **The project's documents disagree slightly.** For the exact tree on the T4 the paper draft says 6.60 ms and the leaderboard 5.71 ms.
- **Plain Warp is competitive here.** On an L40 (December 9), a version written only in NVIDIA Warp took 0.65 ms, against 0.98 ms for the CUDA version, over 12 scenes. Its EE critical recall was lower, 99.1% against 99.6% ([Warp docs](https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/docs/warp.md)).
- **A variant groups triangles** into patches of up to 32 and tests patches exactly every 6 steps. On the T4 it needs 3.62 ms at 99.9% and 99.8% critical recall. The README recommends it from 32,000 vertices up.
- **All of this comes from the project itself.** The baselines were also run by its contributors. No independent test was found.

**Its own warning.** The Warp page says that cold starts, new contacts, fast deformation and dense or irregular folds "can miss contacts", and that a solver relying on the list "will not see" them. It adds that the exact tree alone "still does not guarantee intersection-free motion", since a list of near pairs is no check of the path between steps.

**Runs may differ.** The random slots depend on which thread comes first, so results can vary slightly from run to run. For reverse hints the project replaced "last writer wins" with an atomic maximum on a scrambled key, because the old way changed EE critical recall by up to 0.3 points depending on order ([Warp docs](https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/docs/warp.md)). If you need repeatable runs, see [[Deterministic and Batch-Invariant Kernels]].

**Newton and Isaac Lab** use exact searches with fixed buffers. Isaac Lab's guide gives defaults of 32 slots per vertex and 64 per edge, and advises raising them "for dense folds or high-resolution cloth" ([guide](https://isaac-sim.github.io/IsaacLab/develop/source/how-to/solver_tuning_vbd.html)). In the A100 test, the peak was 201 per vertex and 351 per edge.

## ***Trade-offs & Open Problems***
---
*The method is sound engineering with an honest score. What is missing is a score that speaks about safety.*

| Choice | Gains | Costs |
|---|---|---|
| Exact tree, large buffers | Complete list | 1.2 to 3.4 times the time |
| Exact tree, small buffers | Little time saved | Loses close contacts without a word |
| Approximate, search every 2 steps | 99.9% critical recall | No proof; a birth can be late |
| Approximate, every 6 steps | Fastest | Leans on the movement check |
| 8 slots instead of 4 | Far fewer crossings | About twice the search time in the project's test |
| Approximate inside, exact at the end | Speed and safety | Needs several searches per step |

- **Better scores.** Recall per step hides clusters and streaks. More telling: the *longest* time a critical contact stayed unknown, the worst scene, and the number of crossings in closed-loop runs. In this note's sliding scene, one critical contact stayed unknown for 7 steps in a row, at an average recall of 98.4%.
- **The closed loop is rare.** Replaying recorded motion cannot show what a miss leads to. Only the NeDO test does, on one scene.
- **Hard spots are known.** The paper draft names vertices with very many edges, edges longer than about four search diameters, and new sheets arriving where all slots are taken. It says 97% of one earlier version's remaining EE misses came from that last case in a single scene.
- **An approximate search that knows when it is unsure** would be better than a schedule. Storing the distance to the first triangle that did *not* fit gives each vertex its own limit. In this note's test that missed nothing, but most vertices had to search again in most steps once motion reached 0.5 mm per step (70% to 77% of them).
- **The tie to solvers with per-vertex limits** looks promising, because they need only the nearest surface and cap the motion. Nobody was found to have published that combination.

## ***Resources***
---
*Start with the CUDA docs for the closed-loop test and the A100 page for what full buffers do. Then read the paper draft for the method.*

- [CUDA docs](https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/docs/cuda.md): slots against crossings in NeDO's cloth scene.
- [A100 results](https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/docs/results/suite-v3-a100.md): all methods at one commit, and Newton scene by scene with small and large buffers.
- [Paper draft](https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/docs/st_knn_paper.html) and its [method section](https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/paper/sections/03_method.tex): the five sources, latency argument and tests of single parts.
- [README](https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/README.md), [leaderboard](https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/LEADERBOARD.md), [Warp docs](https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/docs/warp.md) and [`st_knn.cu`](https://raw.githubusercontent.com/LuckyIYI/fast-collision-detection/main/cuda/src/st_knn.cu).
- [Teschner and others, Collision Detection for Deformable Objects](https://cgvr.cs.uni-bremen.de/papers/cgf/deform_colldet_cgf.pdf): the section on stochastic methods.
- [Stochastic closest features](https://user.informatik.uni-bremen.de/zach/talks/vr05_colldet_tut/Stochastic_Closest_Features.pdf) (2005): the early method on slides.
- [Rong and Tan, Jump Flooding](https://www.comp.nus.edu.sg/~tants/jfa.html) (2006) and [NN-Descent](https://www.cs.princeton.edu/cass/papers/www11.pdf) (2011): the two ancestors of passing answers around.
- [IPC supplement](https://courant.nyu.edu/gcl/papers/2020-IPC-A-Technical.pdf): why the list must be complete.
- [Isaac Lab VBD guide](https://isaac-sim.github.io/IsaacLab/develop/source/how-to/solver_tuning_vbd.html): buffer sizes and detection intervals.
- [NeDO model page](https://huggingface.co/darkaIO/nedo-full-cpu) (a third party's CPU version): what the solver is and who wrote it.
- **Not read:** PR 68 with the Newton measurements (fetch limit; its results page was read instead), and the 2010 paper "Hierarchy Accelerated Stochastic Collision Detection" (its page asked for a browser check).
- **This note's own numbers** come from a CPU model in C++ with synthetic scenes, vertex-triangle pairs only. They are counts, not timings. The model is a simplified copy of the method, not the project's code.

## ***Related Notes***
---
*The exact searches it competes with, and the solvers that depend on the answer.*

- [[8-Wide BVHs for Collision and Overlap Queries]] — The exact tree in the same project.
- [[Leaf Size for Overlap and Contact Queries]] — Tuning that tree's lowest level.
- [[Component-Aware Trees for Sliding and Layered Cloth]] — How exact trees cope with sliding layers.
- [[Vertex Covers and Symmetric Self-Collision Queries]] — Finding each pair once.
- [[Per-Vertex Displacement Bounds Instead of Global CCD]] — A solver that needs only the nearest distance.
- [[Collision-Free Line Searches in GPU IPC]] — A solver that needs every pair.
- [[Planar Divide-and-Truncate vs Convex Collision-Free Regions]] — Another one: a plane or constraint per pair.
- [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]] — An exact check of the path between steps.
- [[TOI Locking and Barrier-Free Penetration-Free Solvers]] — More solvers with a no-crossing promise.
- [[Speculative Contacts and Contact Margins on GPUs]] — Margins as a way to see contacts early.
- [[GPU Rigid-Body Contact Manifolds and Persistence]] — Keeping contacts from step to step for rigid bodies.
- [[Incremental GPU Broad Phases with Found and Lost Pairs]] — Reusing old pairs without losing any.
- [[Approximate Nearest Neighbor Search on GPUs]] — The same trade for vectors.
- [[Sorting and Hashing on GPUs]] — Grids and hash tables done exactly.
- [[Deterministic and Batch-Invariant Kernels]] — Why random slots change results between runs.
- [[Seeding Nearest-Neighbor Searches on GPUs]] — Old answers as a head start for an exact search, and what that is worth.
- [[Contact Filtering on GPUs]] — Which pairs should not count at all.
- [[GPU Contact Detection for Cloth and Soft Bodies]] — Planned: the queries themselves.
- [[Contact Matrix Assembly on GPUs]] — What happens to the contacts once they are found.
