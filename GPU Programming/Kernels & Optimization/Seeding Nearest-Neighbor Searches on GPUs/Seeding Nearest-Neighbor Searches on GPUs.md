---
tags:
  - gpu-programming
  - kernels
  - trees
  - bvh
  - nearest-neighbor
  - tree-traversal
  - collision-detection
  - temporal-coherence
aliases:
  - Search Radius Seeding
  - Warm-Started Nearest-Neighbor Search
  - Initial Search Radius
  - Upper-Bound Seeding
status: complete
sources:
  - https://graphics.ewha.ac.kr/gADF/gADF.pdf
  - https://arxiv.org/pdf/2610.35347
  - https://arxiv.org/pdf/2207.00514
  - https://dalg24.github.io/files/2023-paper-icpp-emst.pdf
  - https://epub.uni-bayreuth.de/5288/1/cgf.14177.pdf
  - https://arxiv.org/html/2604.05885
  - https://arxiv.org/html/2605.06408v1
  - https://arxiv.org/pdf/2305.18356
  - https://arxiv.org/pdf/2201.01366
  - https://ar5iv.labs.arxiv.org/html/2210.12859
  - https://github.com/ingowald/cudaKDTree
  - https://raw.githubusercontent.com/ingowald/cudaKDTree/master/cukd/knn.h
  - https://core.ac.uk/download/524926769.pdf
  - https://www.cvl.iis.u-tokyo.ac.jp/class2014/2014w/paper/4.3DdataProcessing/20080109_05_Nuchter_Cached_k-dtree_3DIM2007.pdf
  - https://www.cs.ucdavis.edu/~amenta/pubs/shiftedSorting.pdf
  - https://raw.githubusercontent.com/NVIDIA/warp/main/warp/native/mesh.h
  - https://nvidia.github.io/warp/latest/language_reference/_generated/warp.mesh_query_point.html
  - https://raw.githubusercontent.com/arborx/ArborX/master/src/spatial/detail/ArborX_TreeTraversal.hpp
  - https://gitee.com/mirrors_NVIDIA/cuBQL
  - https://ankachan.github.io/reports/bvh-query-perf-walkthrough/
  - https://docs.nvidia.com/cuda/floating-point/
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Shrinking Radius|The Shrinking Radius]]
    - [[#Any Real Distance Is a Valid Seed|Any Real Distance Is a Valid Seed]]
    - [[#The Floor|The Floor]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Where Seeds Come From|Where Seeds Come From]]
    - [[#What a Seed Saves|What a Seed Saves]]
    - [[#Far Queries Are the Exception|Far Queries Are the Exception]]
    - [[#Neighbors on the Morton Curve|Neighbors on the Morton Curve]]
    - [[#Last Step's Answer|Last Step's Answer]]
    - [[#The K Nearest|The K Nearest]]
    - [[#The Kernel|The Kernel]]
    - [[#Three Ways to Get It Wrong|Three Ways to Get It Wrong]]
    - [[#When the Radius Cannot Shrink|When the Radius Cannot Shrink]]
    - [[#Skipping the Search|Skipping the Search]]
    - [[#Choosing|Choosing]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A nearest-neighbor search throws away everything farther than the best answer so far. A seed is a decent answer handed to it before it starts. Whether that helps depends almost entirely on how the walk is ordered.*

- **The idea.** Measure the distance to something that is probably close, such as last step's answer. Use it as the starting radius instead of infinity. The result stays exact.
- **Fixed-order walks need it.** In this note's test a walk that always goes left first needed 2,125 box tests per query without a seed and 62 with one. A published GPU kernel of that kind went from 372 ms to 26 ms ([Liu and Kim](https://graphics.ewha.ac.kr/gADF/gADF.pdf)).
- **Near-first walks mostly do not.** They find a good radius by themselves on the first trip down. Even a *perfect* seed saved only 2% to 4% of the box tests for a single nearest point.
- **Two cases still gain with a near-first stack:** large $k$ (up to 23% at $k = 32$) and queries far from the surface (up to 39% in the middle of a sphere).
- **The classic bug.** Pass the seed's distance as the limit to a search that wants something *strictly* closer. If the seed was the answer, the search returns nothing. Keep the seed's id as the answer you already have.
- **The bigger prize is often skipping the query.** If the last answer was 12 mm away and nothing moved more than 1 mm, nothing can be within 5 mm now.

## ***The Problem***
---
*Every query starts out knowing nothing, so its first steps are wasted on far-away things. Simulations and point-cloud codes ask nearly the same question again and again.*

Take a point and a tree of boxes, a **bounding volume hierarchy (BVH)**. To find the nearest object, walk the tree and skip each box that is farther than the best distance so far. At the start there is no best distance, so nothing can be skipped.

How long that lasts depends on the walk:

- **Near-first with a stack** goes to the closer child at every level. The first leaf it reaches is usually close, and from then on it skips well.
- **Fixed order** visits children left to right for every query. Rope trees work this way, because the order is stored in the tree ([[Escape Links and Ropes - Stackless Tree Layouts]]). A query on the right-hand side of the scene first creeps through everything on the left.

Meanwhile good first guesses are often lying around. The last time step knew the answer. The neighboring query just found its own. The objects are already sorted so that neighbors in memory are neighbors in space. This note is about using them, and about how much they are worth.

## ***Foundations***
---
*One number drives the search, one rule makes a seed safe, and one limit says how much it can save.*

### The Shrinking Radius

Libraries call this pattern a **shrinking-radius query**: a point, a starting radius, and a function that may return a smaller radius after each object it sees ([cuBQL](https://gitee.com/mirrors_NVIDIA/cuBQL)). One nearest object and the $k$ nearest are the same walk. Only the radius differs:

| Query | Current radius |
|---|---|
| Nearest one | Best distance so far |
| $k$ nearest | The $k$-th best distance so far, or infinity while fewer than $k$ are known |

### Any Real Distance Is a Valid Seed

Let $d^*$ be the true nearest distance and $s$ any object in the set. Then

$$d^* \le \text{dist}(q, s)$$

In plain words: the nearest object is at most as far as any object you can name. So the distance to *any* member of the set is a safe starting radius. A bad seed costs time, never correctness.

For $k$ neighbors, name at least $k$ **different** objects and take the $k$-th smallest of their distances.

The seed must be something the search itself would accept. If the search ignores the query's own point or triangles that share a vertex with it, the seeds must ignore them too. Otherwise the radius starts at zero.

### The Floor

How good a seed is can be written as one ratio:

$$\rho = \frac{r_0}{d^*}, \qquad \rho \ge 1$$

Here $r_0$ is the starting radius. A **perfect seed** has $\rho = 1$. Even then the walk must open every box that is closer than $d^*$, because any of them might hold something nearer. That work is a floor.

**Seeding can only remove the work between what your walk does now and that floor.** So the first question is not "how good is my seed?" It is "how far above the floor am I?"

## ***How We Got Here***
---
*Point-cloud alignment reused old answers on CPUs first. GPUs got seeds as a side effect of sorting.*

- **2007, cached k-d trees.** Aligning two scans repeats the same search dozens of times. Nüchter and others store the leaf where each answer was found, start there next time, and climb only if needed. The time fell by 41% to 59% on real scans and 29% on random points, with exact results ([paper](https://www.cvl.iis.u-tokyo.ac.jp/class2014/2014w/paper/4.3DdataProcessing/20080109_05_Nuchter_Cached_k-dtree_3DIM2007.pdf)).
- **2012, candidates from the curve.** Li and others sort points along a space-filling curve on a GTX 480 and take $k$ candidates on each side, for five shifted copies of the data. That was the whole search, so the result is approximate ([paper](https://www.cs.ucdavis.edu/~amenta/pubs/shiftedSorting.pdf)).
- **GTX 580 era, a seed from the parent.** Liu and Kim fill an octree with distances to a mesh. Each cell starts from the triangle that was closest to its parent cell. That made the query "around 15 times faster" than starting from an arbitrary triangle ([paper](https://graphics.ewha.ac.kr/gADF/gADF.pdf)).
- **2022, spanning trees.** ArborX needs the nearest point *in another cluster*, over and over. It takes the first bound from neighbors on the Morton curve that belong to different clusters. The authors say it "works well in practice" but give no separate measurement ([paper](https://dalg24.github.io/files/2023-paper-icpp-emst.pdf)).
- **2022, walking from the last answer.** Anderson and others hop along a Delaunay graph from the previous neighbor to the new one. The average walk took 1.4 to 2.1 steps ([paper](https://core.ac.uk/download/524926769.pdf)).
- **2026, remembered radii.** CVTSplat stores the search radius of every query between training iterations. Its search takes 13.7 ms with the stored radius and 46.8 ms without it ([paper](https://arxiv.org/pdf/2610.35347)).

## ***How It Works***
---
*First what seeds are worth, measured by counting. Then the kernel, and the mistakes that make a seeded search silently wrong.*

All counts below come from this note's own CPU model: Morton-ordered binary trees with one object per leaf, float32, synthetic scenes. They are **counts of work, not GPU timings**. "Box tests" include both children for stack walks. Every result was checked against the unseeded search.

### Where Seeds Come From

| Source | Needs | Good when |
|---|---|---|
| **Last step's answer**, measured again | 4 bytes per query, objects that keep their ids | Things move less than the spacing between objects |
| **Neighbors on the Morton curve** | Queries that are part of the sorted set, or a binary search | Always available after a tree build |
| **A nearby query's answer** (a warp leader, a parent cell) | One extra pass, or a result passed down | Queries are sorted, or refine a grid |
| **A guess from density** | A count of points per cell | Nothing is known yet; must be checked, since it is not a real distance |

The last row is different in kind. A guessed radius can be too small, and then the search must be repeated with a larger one.

### What a Seed Saves

200,000 points, each looking for its nearest other point. Box tests per query:

| Walk | Seed | Uniform | Clustered | Surface |
|---|---|---|---|---|
| Stack, near first | None | 57.7 | 67.2 | 48.1 |
| Stack, near first | Two curve neighbors | 57.6 | 67.1 | 48.0 |
| Stack, near first | **Perfect** | **55.4** | **64.9** | **47.1** |
| Stack, left first | None | 2,125 | 1,890 | 2,103 |
| Stack, left first | Two curve neighbors | 62.5 | 72.1 | 49.3 |
| Ropes | Two curve neighbors | 63.5 | 73.1 | 50.3 |
| Ropes | Perfect | 56.4 | 65.9 | 48.1 |

- **Near-first is already within 2% to 4% of the floor.** No seed can fix what is not broken. Two curve neighbors saved 0.1 box tests and cost two distance tests.
- **Fixed order is 29 to 45 times above the floor,** and one cheap seed removes nearly all of it.
- **With a perfect seed, order does not matter.** Left first and near first then do exactly the same work. A seed is a substitute for ordering.

This also explains why papers disagree about seeding. Liu and Kim's 14-fold gain came with a walk that visits "its left child sub-tree" first and updates its bound only at leaves. The same seed on a near-first walk would have found little to save.

### Far Queries Are the Exception

Now 64,000 query points around a bumpy sphere of 200,000 triangles, looking for the nearest triangle. Distances are in triangle edge lengths. The **warp leader** seed runs the first query of each group of 32 alone and hands its triangle to the other 31. The **last step** seed is the answer from before the query moved by 0.3 edges.

| Distance to surface | Near first, no seed | Warp leader | Last step | Perfect | Triangle tests, none → last step |
|---|---|---|---|---|---|
| On it | 55.7 | 55.4 | 52.8 | 51.7 | 3.9 → 4.2 |
| About 1 edge | 97.5 | 97.2 | 95.2 | 95.1 | 15 → 15 |
| About 10 edges | 467 | 455 | 437 | 436 | 118 → 106 |
| About 40 edges | 1,628 | 1,393 | 1,260 | 1,258 | 444 → 295 |
| Center of the sphere | 6,392 | 3,986 | 3,931 | 3,907 | 675 → 207 |

*Middle columns are box tests per query.*

- **Far away, many triangles are almost equally close.** Even if the first trip down gives a radius that is only a little too large, thousands of boxes can sit in that thin gap.
- **The savings are in the expensive tests.** In the center, triangle tests fell to less than a third.
- **The floor itself rises steeply.** The query from the center costs about 75 times more than one on the surface, even with a perfect seed. If you do not need far answers, a maximum distance helps far more than any seed.

### Neighbors on the Morton Curve

Trees built from sorted codes leave the points in memory order along a space-filling curve ([[Sorting and Hashing on GPUs]]). So `i-1` and `i+1` are usually close to point `i`. Seed quality $\rho$, uniform scene, one nearest neighbor:

| Neighbors measured | Median | 1 in 10 worse than | 1 in 100 worse than |
|---|---|---|---|
| 2 | 1.16 | 2.46 | 4.86 |
| 4 | 1.00 | 2.11 | 4.18 |
| 16 | 1.00 | 1.64 | 3.34 |
| 128 | 1.00 | 1.24 | 2.57 |

- **Two are nearly enough.** Half of all points get a radius within 16% of the best.
- **The tail does not go away.** The curve makes long jumps, and points beside a jump have their real neighbor far away in memory. Measuring 64 times as many only halved the worst cases.
- **The tail matters to a warp,** because 32 lanes wait for the slowest one ([[Warp Divergence and Warp-Level Primitives]]). For ropes, the perfect seed cut box tests by 11% against two neighbors, and warp steps by 15%.

**Why the ratio matters more in a grid.** A search that scans everything within $r_0$ and does not shrink looks at about $\rho^3$ times as many points in a volume. For the median above that is $1.16^3 \approx 1.6$. For the worst 1% it is more than $4.86^3 \approx 115$. A tree walk shrinks its radius as it goes and forgives this.

### Last Step's Answer

Remember which object was nearest, and measure it again at today's positions. Each point here moves by its own random step, given in units of the median spacing (uniform scene):

| Motion per step | Old answer still right | Median $\rho$ | Ropes, last answer | Ropes, two curve neighbors |
|---|---|---|---|---|
| 0.1 | 89% | 1.00 | **56.6** | 63.5 |
| 0.5 | 53% | 1.00 | **59.7** | 63.7 |
| 1 | 23% | 1.50 | 67.6 | **63.8** |
| 3 | 3% | 4.0 | 115 | **64.6** |
| 10 | 0.3% | 12.5 | 305 | **65.7** |

- **The break-even is about one spacing per step.** Beyond that the curve is the better source. Curve neighbors do not care how far things moved, since the curve is rebuilt.
- **Only relative motion counts.** When all points moved by 10 spacings in a smooth flow, the old answer was still right for 70% of them and took 59.7 box tests.
- **Use both if unsure.** Take the smaller distance. It costs three distance tests in all.

**Measure again, do not estimate.** If the query moved by $a$ and the object by $b$, then the new distance is at most $d_{\text{old}} + a + b$. That is also a valid radius, but it assumes the worst. The new distance to the same object is never larger, and it costs one distance test.

**Store ids that survive the sort.** The tree reorders objects on every rebuild. A remembered *position in the sorted array* points to something else next step. That is still a valid seed, just a useless one, so nothing fails and nobody notices.

### The K Nearest

For $k$ neighbors the near-first walk is further from the floor, because the radius stays infinite until $k$ objects have been seen. Box tests per query, uniform scene:

| | $k=1$ | $k=8$ | $k=32$ |
|---|---|---|---|
| Stack, no seed | 57.7 | 126 | 281 |
| Stack, 64 curve neighbors | 56.7 | 120 | 276 |
| Stack, perfect seed | 55.4 | 108 | 217 |
| Possible saving | 4% | 15% | 23% |
| Ropes, 64 curve neighbors | 58.0 | 126 | 330 |

- **Curve neighbors do not pay for themselves here.** At $k = 32$, measuring 64 of them removed 4.5 box tests and added 57 distance tests on balance.
- **Old lists do.** With 32 remembered neighbors and motion of half a spacing, box tests fell from 284 to 240 (15%), for 9 more distance tests per query. At a tenth of a spacing the saving was 24%, for no extra distance tests.
- **Ropes need generous seeds.** With only 32 curve neighbors for $k = 32$, the $k$-th smallest is simply the farthest of them, and ropes took 741 box tests. Measure at least $2k$.

**Where to keep the list.** Each thread holds $k$ pairs of distance and id. For $k = 32$ that is 256 bytes, or 64 registers. An H100 has 256 KB of registers per SM and room for 2,048 threads, so 128 bytes per thread when full. The list alone then limits the SM to half its threads ([[Occupancy and Latency Hiding]]).

| Choice | Used by | Notes |
|---|---|---|
| Sorted array in registers | Jakob and Guthe | Insertion sort, unrolled for each $k$. Together with a better tree and walk, instructions per cycle rose from 0.15 to 2.82 ([paper](https://epub.uni-bayreuth.de/5288/1/cgf.14177.pdf)) |
| Heap in device memory | ArborX | Works for any $k$. The radius starts at infinity ([source](https://raw.githubusercontent.com/arborx/ArborX/master/src/spatial/detail/ArborX_TreeTraversal.hpp)) |
| Sorted array or heap, chosen by type | cudaKDTree | `FixedCandidateList<k>` for small $k$, `HeapCandidateList<k>` for large. Each entry packs distance and id into 64 bits ([source](https://raw.githubusercontent.com/ingowald/cudaKDTree/master/cukd/knn.h)) |
| Gather, then sort | CVTSplat | One warp per query collects everything within the radius into shared memory and sorts once ([paper](https://arxiv.org/pdf/2610.35347)) |

The last choice has no shrinking radius at all, so it depends completely on its seed.

**A seed can be a full list of placeholders.** cudaKDTree fills all $k$ entries with the squared starting radius and id $-1$ before the walk. The current radius is then always the largest entry, and no "is the list full yet?" test is needed ([source](https://raw.githubusercontent.com/ingowald/cudaKDTree/master/cukd/knn.h)). Two consequences, by this note's reading:

- If the radius was too small, the leftover $-1$ entries show it. Check for them before you trust a guessed seed.
- The radius goes in as a distance and is squared inside. Taking a square root of a stored squared distance and squaring it again can round down and lose the point it came from, so enlarge the seed slightly.

Its readme warns that the heap is indexed at run time and "will thus generate some gmem traffic", so the plain sorted list is better for small $k$ ([readme](https://github.com/ingowald/cudaKDTree)). See [[Top-k and Sampling Kernels]] and [[Register Sorting Networks and Small Sorts]] for the sorting side.

### The Kernel

Nearest triangle with last step's answer as the seed, near child first:

```cuda
// last[q]: ORIGINAL id of the triangle found one step ago, or -1.
__global__ void closestSeeded(Tree t, const float3* pos, int* last, float* outD2,
                              int n, float maxDist) {
  int q = blockIdx.x * blockDim.x + threadIdx.x;
  if (q >= n) return;
  float3 p   = pos[q];
  int   best = last[q];
  float d2   = maxDist * maxDist;
  if (best >= 0) {                                  // 1. measure the seed today
    float s = pointTri2(p, t.tri[best]);
    if (s < d2) d2 = s; else best = -1;
  }
  int stk[32]; float stkD[32]; int sp = 0, node = 0;
  while (true) {
    int next = -1;
    if (t.isLeaf(node)) {
      int   f = t.primId(node);                     // sorted slot -> original id
      float s = pointTri2(p, t.tri[f]);
      if (s < d2) { d2 = s; best = f; }             // 2. strictly closer only
    } else {
      int a = t.left[node], b = t.right[node];
      float da = boxDist2(p, t.box[a]), db = boxDist2(p, t.box[b]);
      if (db < da) { swap(a, b); swap(da, db); }    // 3. near child in a
      if (db < d2) { stk[sp] = b; stkD[sp++] = db; }
      if (da < d2) next = a;
    }
    while (next < 0 && sp > 0)                      // 4. drop stale entries
      if (stkD[--sp] < d2) next = stk[sp];
    if (next < 0) break;
    node = next;
  }
  last[q] = best;  outD2[q] = d2;                   // 5. next step's seed
}
```

- **Step 1** turns the old answer into a real distance. If it is now outside `maxDist`, it is forgotten.
- **Step 2** is why this is safe. `best` already holds the seed, so finding nothing better means the seed *is* the answer.
- **Step 4** compares stored distances against the current radius, so entries that became too far cost no memory read. A tuned version of Warp's query does this too ([walkthrough](https://ankachan.github.io/reports/bvh-query-perf-walkthrough/)).
- **`swap` and `boxDist2`** are small helpers that are not shown. **A 32-entry stack can overflow** on a deep tree. Check for it ([[Short Stacks and Wide BVH Traversal on GPUs]]).

The same control flow was run as C++ on the CPU, with a 64-entry stack. Its distances matched the unseeded search in all 80,000 queries, and brute force in all 160 that were checked. It was not compiled with `nvcc` or run on a GPU.

### Three Ways to Get It Wrong

**1. Asking for something strictly closer.** Warp's `mesh_query_point` "returns no result if no face is strictly closer than this distance" ([docs](https://nvidia.github.io/warp/latest/language_reference/_generated/warp.mesh_query_point.html)). Pass the seed's own distance as `max_dist`, and a correct seed produces *no hit*. In this note's test, two curve neighbors already contained the answer for 40% to 54% of the points, and all of those came back empty. The better the seed, the more often it fails.

The fix is to treat "no hit" as "the seed wins":

```python
d = wp.length(p - closest_on_face(mesh, last[tid], p))     # your own helper
q = wp.mesh_query_point_no_sign(mesh, p, wp.min(d, max_dist))
if q.result:
    last[tid] = q.face          # something strictly closer turned up
# otherwise the old face is still the nearest, if d < max_dist
```

This snippet follows the documented behavior and has not been run. The first step needs an ordinary query, since there is no old face yet.

**2. Trusting that the same formula gives the same number.** A tempting alternative is an inclusive test: accept anything at or below the seed's distance, and let the walk find the seed again. It works only if both places compute the distance to the last bit. Compilers merge a multiply and an add into one step (**FMA**) where they see fit, and may choose differently in two places. NVIDIA's guide warns that "seemingly identical computations can produce different results" ([docs](https://docs.nvidia.com/cuda/floating-point/)).

Built with merging allowed, this note's CPU model returned *nothing* for 2.5% to 3.9% of its inclusive seeded queries. With merging off it never did. Making the squared radius one millionth larger also fixed every case. More on this in [[Certified Floating-Point Decisions on GPUs]].

- **For one neighbor:** keep the seed as the answer, as the kernel does. No tolerance is needed.
- **For $k$ neighbors:** use the seeds only as a radius, and enlarge it slightly.

**3. Counting a neighbor twice.** If the seeds go into the $k$-nearest list, the walk meets them again. Without an id check they are added a second time and push out real neighbors. With eight seeds for $k = 8$, the final list was wrong for 95% to 98% of the queries. The same applies to the seeds themselves: $k$ distances with a duplicate among them give a radius that is too small.

**And one surprise: history.** Two triangles that share an edge can be equally close. The seeded search keeps the old one, the unseeded search takes the first it meets. The distance is the same and the id is not. That happened for 0.3% of queries on the surface, 7% at 10 edges and 9% at 40. If a restart must reproduce a run exactly, break ties by id, or save the seeds with the state ([[Deterministic and Batch-Invariant Kernels]]).

### When the Radius Cannot Shrink

Ray-tracing cores find points near a query by giving each point a box of half-width $r$ and shooting a very short ray. The radius is built into the boxes, so it cannot shrink during the walk ([[Ray-Tracing-Core Collision Detection]]). There the first radius is everything:

- **RTNN** (2022) sorts queries into groups with their own box size, from a grid count. On one LiDAR scan that added a factor of 154 for $k$-nearest search, and on another data set it made things slower ([paper](https://arxiv.org/pdf/2201.01366)).
- **TrueKNN** (2023) samples 100 points, starts at the smallest distance found, and doubles the radius until every query has $k$ neighbors. Its authors found that the starting value made "an insignificant difference" in most cases ([paper](https://arxiv.org/pdf/2305.18356)).

**Why start too small rather than too large?** In a volume, each doubling looks at 8 times as many points. All rounds before the last add up to at most

$$\frac{1}{8} + \frac{1}{64} + \dots = \frac{1}{7} \approx 14\%$$

of the last round. Starting at twice the needed radius costs 8 times the work at once. On a surface the factor is 4 and the sum is 33%. This is this note's arithmetic, and it ignores the fixed cost of each extra launch.

### Skipping the Search

A seed bounds the answer from above. The same motion bounds it from **below**:

$$d_{\text{new}} \ge d_{\text{old}} - (a + b)$$

Here $a$ is how far the query moved and $b$ the most that any object moved. If that is still larger than the range you care about, there is nothing to find.

**Worked example.** A cloth vertex was 12 mm from the nearest triangle. Contacts matter below 5 mm. Everything moves at most 1 mm per step, so the gap closes by at most 2 mm per step. The vertex can skip $\lfloor (12-5)/2 \rfloor = 3$ steps. It needs one stored float and one subtraction.

This holds only if the old search was exact. If it stopped at a maximum distance and found nothing, use that maximum as $d_{\text{old}}$. [[Approximate Contact Search on GPUs]] measures the related trick of keeping a list with a safety margin, and [[Per-Vertex Displacement Bounds Instead of Global CCD]] turns the same inequality into a limit on motion.

### Choosing

```mermaid
flowchart TD
    A["Repeated nearest search"] --> B{"Is the old distance, minus<br/>the motion, out of range?"}
    B -- "yes" --> C["Skip the query"]
    B -- "no" --> D{"How does the walk<br/>choose children?"}
    D -- "fixed order: ropes" --> E["Always seed: last answer,<br/>else curve neighbors"]
    D -- "near first: stack" --> F{"Large k, or far<br/>from the surface?"}
    F -- "yes" --> G["Seed from the last<br/>answer or a warp leader"]
    F -- "no" --> H["Seeding saves a few percent:<br/>measure before keeping it"]
    D -- "fixed radius: RT cores, grids" --> I["Per-query radius from<br/>last step or density"]
```

## ***Where It Is Now***
---
*As of December 2026, most libraries let you pass a starting radius and leave the rest to you.*

| Library | Starting radius | Who seeds it |
|---|---|---|
| NVIDIA Warp, mesh queries | `max_dist` argument, strict comparison | You |
| cuBQL | Argument of the shrinking-radius template | You |
| cudaKDTree | Argument of the candidate list | You |
| ArborX, nearest queries | Infinity | Nobody. Its spanning-tree code seeds itself |
| JZ-Tree (Apr 2026) | Computed from counts and node distances | The library |

Sources: [Warp code](https://raw.githubusercontent.com/NVIDIA/warp/main/warp/native/mesh.h), [cuBQL readme (mirror by Gitee)](https://gitee.com/mirrors_NVIDIA/cuBQL), [cudaKDTree code](https://raw.githubusercontent.com/ingowald/cudaKDTree/master/cukd/knn.h), [ArborX code](https://raw.githubusercontent.com/arborx/ArborX/master/src/spatial/detail/ArborX_TreeTraversal.hpp), [JZ-Tree paper](https://arxiv.org/html/2604.05885).

- **Bounds without measuring points.** JZ-Tree walks groups of queries against groups of points. It knows how many points each tree node holds and the largest possible distance to them. The smallest radius that surely contains $k$ points is a safe start. For 10 million uniform points and $k = 30$ it reports 73 ms against ArborX's 406 ms on an A100. The whole design contributes to that, not the bound alone ([paper](https://arxiv.org/html/2604.05885)).
- **Remembered radii pay in fixed-radius designs.** CVTSplat's stored radii spare it a trial-and-error search for the right one. With 4 million points and $k = 32$ on what appears to be an RTX 5090, queries took 13.7 ms with them and 46.8 ms without ([paper](https://arxiv.org/pdf/2610.35347)).
- **The same seed can help one GPU and not another.** A 2026 Voronoi code can start each cell with an 8-nearest search that limits its first radius. The authors switch it on for the RTX 5090 and off for the H200 ([paper](https://arxiv.org/html/2605.06408v1)).
- **A cutoff can beat everything, if you accept fewer answers.** Wald tests a stack-free k-d tree on random 4D points on an RTX 3090 Ti. For $k = 4$, a maximum radius of 0.01 raised the score from 42.1 to 334 million on a million points, but only from 16.5 to 19.1 million on 100 million ([paper](https://ar5iv.labs.arxiv.org/html/2210.12859); the unit is not labeled, probably queries per second). By this note's arithmetic, a ball of that size holds 0.05 of the million points on average and 5 of the 100 million. So the large gain comes from queries that find nothing.

## ***Trade-offs & Open Problems***
---
*Seeds are cheap, which makes it easy to add them where they do nothing.*

- **Nobody has published the comparison that matters.** No GPU timing of seeded against unseeded near-first walks for one neighbor turned up. This note's counts say the gain is a few percent. A GPU might see less, because the seed is one more scattered memory read, or more, if the first trip down is unusually slow.
- **State per query.** Seeds tie a query to its past. They must be reset when a mesh is cut, a body is removed or ids are reused. An out-of-date id that is still in range is harmless. One past the end of the array is a crash.
- **Starting at the leaf is a different trick.** Cached k-d trees begin in the old leaf and climb. They can stop early because k-d cells never overlap: a ball inside the cell cannot touch anything outside it. BVH boxes do overlap, so a ball inside one box may still contain an object from a different branch. In a BVH, seed the *radius* and start at the root.
- **Warp leaders cost a pass.** The leader's 31 neighbors wait for it. That is worth it for far queries and for fixed-order walks (2,776 down to 182 box tests on the surface), not for near-first walks close by.
- **Open: seeds with quality control.** The slowest lanes come from the few bad seeds. Finding those cheaply, and giving only them a second guess, has not been studied as far as this note could find.
- **Not covered by the test:** wide trees, k-d trees, more than one object per leaf, and real scenes.

## ***Resources***
---
*Papers with measured seeds first, then the libraries whose code was read.*

- [Liu and Kim, Exact and Adaptive Signed Distance Fields Computation for Rigid and Deformable Models on GPUs](https://graphics.ewha.ac.kr/gADF/gADF.pdf): the parent's triangle as a seed, 372 ms to 26 ms on a GTX 580.
- [Toussaint et al., CVTSplat](https://arxiv.org/pdf/2610.35347) (2026): stored radii, gather-then-sort, and timings with and without them.
- [Prokopenko et al., A single-tree algorithm to compute the Euclidean minimum spanning tree on GPUs](https://arxiv.org/pdf/2207.00514) (2022): bounds from curve neighbors in other clusters.
- [Jakob and Guthe, Optimizing LBVH-Construction and Hierarchy-Traversal to accelerate kNN Queries](https://epub.uni-bayreuth.de/5288/1/cgf.14177.pdf) (2021): candidate lists in registers.
- [JZ-Tree](https://arxiv.org/html/2604.05885) (2026): radii from counts, dual tree walks.
- [Nüchter et al., Cached k-d tree search for ICP](https://www.cvl.iis.u-tokyo.ac.jp/class2014/2014w/paper/4.3DdataProcessing/20080109_05_Nuchter_Cached_k-dtree_3DIM2007.pdf) (2007) and [Anderson et al., Delaunay walk](https://core.ac.uk/download/524926769.pdf) (2022): reusing answers when aligning scans.
- [Li et al., shifted sorting](https://www.cs.ucdavis.edu/~amenta/pubs/shiftedSorting.pdf): neighbors from several shifted curves.
- [RTNN](https://arxiv.org/pdf/2201.01366) (2022) and [RT-kNNS Unbound (TrueKNN)](https://arxiv.org/pdf/2305.18356) (2023): choosing a radius when it cannot shrink.
- [Scalable GPU Construction of 3D Voronoi and Power Diagrams](https://arxiv.org/html/2605.06408v1) (2026): an optional warm start, on or off by GPU.
- [Wald, A Stack-Free Traversal Algorithm for Left-Balanced k-d Trees](https://ar5iv.labs.arxiv.org/html/2210.12859) (2022): shrinking radii and cutoffs.
- [NVIDIA Warp mesh.h](https://raw.githubusercontent.com/NVIDIA/warp/main/warp/native/mesh.h), [mesh_query_point](https://nvidia.github.io/warp/latest/language_reference/_generated/warp.mesh_query_point.html) and the [query tuning walkthrough](https://ankachan.github.io/reports/bvh-query-perf-walkthrough/): strict limits, near-first order, distances on the stack.
- [Wald, cudaKDTree](https://github.com/ingowald/cudaKDTree): ready-made candidate lists, stack-based and stack-free walks. The readme and [knn.h](https://raw.githubusercontent.com/ingowald/cudaKDTree/master/cukd/knn.h) were read on Dec 26, 2026; the traversal files were not.
- The counts come from this note's own CPU model in C++: 200,000 points or triangles (100,000 for remembered $k$-nearest lists), synthetic scenes, 63-bit Morton codes.

## ***Related Notes***
---
*The walks that seeds speed up, and the problems that ask for them.*

- [[Escape Links and Ropes - Stackless Tree Layouts]] — The fixed-order walk that needs a seed most.
- [[Short Stacks and Wide BVH Traversal on GPUs]] — Near-first walks, and what their stacks cost.
- [[Approximate Contact Search on GPUs]] — Old answers as the whole search, not only its start.
- [[Approximate Nearest Neighbor Search on GPUs]] — High-dimensional search, where the entry point into a graph plays the seed's part.
- [[8-Wide BVHs for Collision and Overlap Queries]] — Nearest contacts in wide trees, and why order matters there.
- [[Leaf Size for Overlap and Contact Queries]] — The other setting of a closest-point query.
- [[Component-Aware Trees for Sliding and Layered Cloth]] — Reusing the tree walk instead of its answer.
- [[Per-Vertex Displacement Bounds Instead of Global CCD]] — A solver that asks for the nearest distance at every vertex.
- [[Ray-Tracing-Core Collision Detection]] — Searches with a radius fixed at build time.
- [[Sorting and Hashing on GPUs]] — The Morton sort that supplies curve neighbors.
- [[Top-k and Sampling Kernels]] and [[Register Sorting Networks and Small Sorts]] — Keeping the best $k$ per thread.
- [[Certified Floating-Point Decisions on GPUs]] — Why two copies of one formula can disagree.
- [[Deterministic and Batch-Invariant Kernels]] — Results that do not depend on history.
- [[Warp Divergence and Warp-Level Primitives]] and [[Occupancy and Latency Hiding]] — Why slow lanes and long lists hurt.
