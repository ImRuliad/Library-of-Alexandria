---
tags:
  - gpu-programming
  - libraries
  - physics-simulation
  - collision-detection
  - continuous-collision
  - time-of-impact
  - broad-phase
  - deformables
aliases:
  - Scalable CCD
  - GPU Tight Inclusion
  - Sweep and Tiniest Queue
  - STQ Broad Phase
  - Primitive-Level CCD
status: complete
sources:
  - https://arxiv.org/abs/2112.06300
  - https://arxiv.org/pdf/2112.06300
  - https://arxiv.org/html/2112.06300v2
  - https://continuous-collision-detection.github.io/scalable_ccd
  - https://github.com/Continuous-Collision-Detection/Scalable-CCD
  - https://archive.nyu.edu/handle/2451/74508
  - https://arxiv.org/pdf/2009.13349
  - https://continuous-collision-detection.github.io/tight_inclusion
  - https://archive.nyu.edu/handle/2451/61518
  - https://arxiv.org/abs/2012.04457
  - https://arxiv.org/pdf/2308.09400
  - https://arxiv.org/html/2411.06224v4
  - https://arxiv.org/pdf/2605.04773
  - https://gamma.cs.unc.edu/CSTREAMS/i3d.pdf
  - https://github.com/ipc-sim/ipc-toolkit
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Vertex-Face and Edge-Edge Queries|Vertex-Face and Edge-Edge Queries]]
    - [[#Inclusion Functions|Inclusion Functions]]
    - [[#Conservative in Floating Point|Conservative in Floating Point]]
    - [[#Minimum Separation|Minimum Separation]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Pipeline|The Pipeline]]
    - [[#Broad Phase - Sweep and Tiniest Queue|Broad Phase: Sweep and Tiniest Queue]]
    - [[#Narrow Phase - Interval Splits as the Unit of Work|Narrow Phase: Interval Splits as the Unit of Work]]
    - [[#Memory, Overflow and Batching|Memory, Overflow and Batching]]
    - [[#Inside an IPC Line Search|Inside an IPC Line Search]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*For meshes, cloth and soft bodies, continuous collision detection (CCD) runs between millions of small primitive pairs (a vertex against a triangle, an edge against an edge), and a contact solver like IPC needs a guarantee that none of them is missed. Scalable CCD is the reference GPU design that keeps that guarantee: a sort-and-queue broad phase and an interval-bisection narrow phase whose unit of parallel work is one interval split, not one query.*

- **The job.** Given every vertex's position at the start and end of a step (linear motion in between), find the earliest time any vertex passes through any triangle or any two edges cross, and never report "no collision" when there is one ([Belgrod et al.](https://arxiv.org/abs/2112.06300)).
- **Broad phase, Sweep and Tiniest Queue (STQ).** Sort swept boxes along the axis where their centres vary most, then advance one candidate pointer per box, all boxes at once, in a queue that never holds more than $n - 1$ pairs, so its memory can be reserved up front ([paper](https://arxiv.org/pdf/2112.06300)).
- **Narrow phase, GPU [[Bracketed TOI Root Finders on GPUs|Tight Inclusion]].** Each candidate starts as one box in time and surface parameters; a level of the search tests every live box in parallel and writes its two halves to the next queue with `atomicAdd`. The authors "parallelize over interval splits instead of queries", which spreads hard queries over many threads ([paper](https://arxiv.org/pdf/2112.06300)).
- **Results.** On an RTX 3080 Ti the narrow phase is "up to 80 times faster than CPU" and the whole pipeline "up to 20 times faster for larger scenes than the best existing combination (BVH for broad-phase and CPU parallel TI)" ([paper](https://arxiv.org/pdf/2112.06300)).
- **Where it is now (Dec 2026).** The code is public (Apache-2.0, CUDA optional), the paper is still a preprint (v5, June 2025), and the shipped GPU IPC solvers (GIPC, StiffGIPC, AGIPC at SIGGRAPH 2026) use BVH broad phases with additive CCD rather than STQ and Tight Inclusion.

## ***The Problem***
---
*A deformable solver moves thousands to millions of vertices each step, and a missed crossing leaves the mesh tangled for good. CCD has to be both exhaustive and fast, and the fast CPU methods were found to miss collisions.*

- **Every step, every pair.** For a triangle mesh, the elementary CCD queries are vertex-face and edge-edge pairs. A single scene in the Scalable CCD benchmark contributes millions of them; the dataset holds "over 3.3M edge-edge and 728K vertex-face" queries with exact answers ([paper](https://arxiv.org/pdf/2112.06300)).
- **IPC raises the bar.** Incremental Potential Contact keeps the mesh intersection-free by only taking line-search steps that CCD has cleared, so CCD runs inside every Newton iteration, not once per frame, and a single false negative breaks the guarantee ([[Batched Continuous Collision Detection on GPUs]]).
- **Fast methods miss.** Belgrod et al. tested 13 CCD algorithms on their benchmark and found that several "have problems with efficiency or accuracy" ([arXiv 2112.06300](https://arxiv.org/abs/2112.06300)). Scalable CCD's Table 1 reports additive CCD (ACCD) with 258,080 false negatives on the N-Bodies scene and 2,470 on Cloth-Funnel, and calls it "not conservative", speculating that "this is due to floating-point rounding errors in distance computations (involving square roots)" ([paper](https://arxiv.org/pdf/2112.06300)).
- **The GPU shape is awkward.** Query costs differ a lot: most pairs are rejected by the first test, a few need dozens of bisections. A thread per query leaves most lanes idle while one hard query finishes ([[Warp Divergence and Warp-Level Primitives]]).

The question for this note: how do you build a GPU CCD that never misses, uses bounded memory, and keeps lanes busy when query costs vary by orders of magnitude?

## ***Foundations***
---
*Primitive-level CCD asks whether a function of time and two surface parameters has a zero in a box. Tight Inclusion answers it by bisecting that box and testing each piece with a cheap, provably safe bounding box of the function, padded by a floating-point error bound and an optional minimum separation.*

### Vertex-Face and Edge-Edge Queries

Within a step, each vertex moves on a straight line, $x(t) = (1 - t)\,x^0 + t\,x^1$ for $t \in [0, 1]$. A collision means the gap between two primitives reaches zero at some point on them. Written as functions of time $t$ and surface parameters $u, v$ (this note's notation, following the definitions in [Wang et al.](https://arxiv.org/pdf/2009.13349)):

$$F_{\text{vf}}(t, u, v) = p(t) - \big[(1 - u - v)\,a(t) + u\,b(t) + v\,c(t)\big]$$

$$F_{\text{ee}}(t, u, v) = \big[(1 - u)\,a(t) + u\,b(t)\big] - \big[(1 - v)\,c(t) + v\,d(t)\big]$$

In plain words: $F_{\text{vf}}$ is the vector from a point on the moving triangle $abc$ to the moving vertex $p$; $F_{\text{ee}}$ is the vector between a point on edge $ab$ and a point on edge $cd$. A collision is a zero of $F$ in the domain, and the time of impact (TOI) is the smallest $t$ of any zero.

The classic method sets the four points coplanar, which gives a cubic in $t$, solves it, and then checks whether the coplanar point lies inside the face. Wang et al. found that filtering these "spurious roots" is the hard part for such methods ([arXiv 2009.13349](https://arxiv.org/pdf/2009.13349); [[Bracketed TOI Root Finders on GPUs]]).

### Inclusion Functions

An inclusion function gives, for a box $B$ of $(t, u, v)$ values, a box guaranteed to contain every value of $F$ over $B$. If that output box does not contain the origin, $F$ has no zero in $B$ and the box can be dropped.

Tight Inclusion's Proposition 1: the tightest axis-aligned inclusion comes from evaluating $F$ at the eight corners $v_1, \dots, v_8$ of $B$ and taking, per coordinate $c$, "$m^c = \min_{i=1,...,8} (v_i^c),\ M^c = \max_{i=1,...,8} (v_i^c)$" ([arXiv 2009.13349](https://arxiv.org/pdf/2009.13349)). In plain words: $F$ is linear in each of $t$, $u$ and $v$ when the other two are held fixed, so its extremes over a box sit at the box's corners (this note's reading of why the proposition holds).

The algorithm then bisects: test the box; if it may contain a zero and is not yet small, split it in two and test the halves. The CPU version explores "in a breadth-first manner", with the queue sorted by time within each level, so the first box that is small enough and still may collide gives the earliest root ([arXiv 2009.13349](https://arxiv.org/pdf/2009.13349)).

**Worked example (this note's).** With the default tolerance $\delta = 10^{-6}$ ([Wang et al.](https://arxiv.org/pdf/2009.13349)), shrinking the time side of a box from width 1 to below $\delta$ takes $\lceil \log_2 10^6 \rceil = 20$ halvings. If each level keeps 2 to 4 live boxes for a hard query, that query does roughly 40 to 80 box tests on the time axis alone, while an easy query is rejected by its first test. That 40-to-1 spread is what the GPU design has to absorb.

### Conservative in Floating Point

Corner values are computed in floating point, so a box that truly excludes the origin could be computed as including it, or the reverse. Tight Inclusion therefore tests against a small cube $C_\varepsilon = [-\varepsilon^x, \varepsilon^x] \times [-\varepsilon^y, \varepsilon^y] \times [-\varepsilon^z, \varepsilon^z]$ instead of the origin, with a bound from forward error analysis. For vertex-face queries ([arXiv 2009.13349](https://arxiv.org/pdf/2009.13349)):

$$\varepsilon^x_{\text{vf}} = 6.661338147750939 \times 10^{-15}\, \gamma_x^3, \qquad \gamma_x = \max(x_{\max}, 1)$$

where $x_{\max}$ is the largest absolute $x$ coordinate among the query's vertices. In plain words: the possible rounding error grows with the cube of how far the coordinates are from the origin, so the test box is widened by that much.

**Worked example (this note's numbers).** A cloth near the origin with coordinates up to 1 m gives $\varepsilon \approx 6.7 \times 10^{-15}$ m. The same cloth placed 100 m from the origin gives $\gamma^3 = 10^6$ and $\varepsilon \approx 6.7 \times 10^{-9}$ m, a million times wider. The test stays safe either way; what grows is the chance of a false positive, which is the same far-from-the-origin cost discussed in [[Certified Floating-Point Decisions on GPUs]].

The price of safety is false positives: on the simulation queries, Tight Inclusion reported 2 false positives on vertex-face and 17 on edge-edge, with 0 false negatives, at 0.74 and 0.78 µs per query on the CPU ([arXiv 2009.13349](https://arxiv.org/pdf/2009.13349)).

### Minimum Separation

Contact solvers rarely want primitives to touch exactly. Tight Inclusion supports a minimum separation distance $d$ by "displacing the six faces" of the inclusion box outward by $d$, which means measuring distance in the Chebyshev (max-coordinate) norm rather than the Euclidean one ([arXiv 2009.13349](https://arxiv.org/pdf/2009.13349)). In plain words: two primitives count as colliding once every coordinate of their gap is within $d$, which is a slightly larger zone than a sphere of radius $d$ and so stays conservative.

Scalable CCD chooses $d$ per query from the starting distance $d_0$ between the primitives: "We use $0.2d_0$ in all our experiments" ([paper](https://arxiv.org/pdf/2112.06300)). Because the primitives start farther apart than $0.2\,d_0$, the true TOI is above zero. Worked numbers (this note's): two cloth layers starting 1 mm apart stop no closer than 0.2 mm.

## ***How We Got Here***
---
*GPU CCD began around 2010 with cubic solvers and heavy filtering; IPC then demanded CCD that never misses; Tight Inclusion supplied it on the CPU, and Scalable CCD carried it to the GPU.*

- **Cubic solvers on early GPUs (about 2011).** Collision-Streams (Tang, Manocha, Lin and Tong) split each triangle pair into up to 15 elementary tests (6 vertex-face, 9 edge-edge), culled them with feature bounding volumes and "non-penetration filters", and solved the cubics with Newton iteration; it took "4.4ms and 10ms per frame" on a funnel scene on a GTX 480 and GTX 285 ([Collision-Streams](https://gamma.cs.unc.edu/CSTREAMS/i3d.pdf)). Fast, but built on the cubic method whose spurious-root filtering the 2021 benchmark found hard to get right.
- **2021, Tight Inclusion.** Wang, Ferguson, Schneider, Jiang, Attene and Panozzo released a large benchmark and the inclusion-based method, published in ACM Transactions on Graphics 40(5), article 188; "Our conservative CCD never misses collisions", with "an explicit trade-off between runtime efficiency and the number of false positives reported" ([project page](https://continuous-collision-detection.github.io/tight_inclusion); [dataset](https://archive.nyu.edu/handle/2451/61518)).
- **2021, ACCD.** Codimensional IPC introduced additive CCD, conservative advancement on primitives that stops once a pair's gap falls to $s = 0.1$ of its starting value, which is simple and fast ([arXiv 2012.04457](https://arxiv.org/abs/2012.04457)); see [[Batched Continuous Collision Detection on GPUs]].
- **Dec 2021, Scalable CCD on arXiv.** The first version was titled "Scalable and Conservative Continuous Collision Detection for GPU" ([v2](https://arxiv.org/html/2112.06300v2)); later versions became "Time of Impact Dataset for Continuous Collision Detection and a Scalable Conservative Algorithm", adding an exact-TOI benchmark and testing 13 algorithms ([arXiv 2112.06300](https://arxiv.org/abs/2112.06300)).
- **2023 to 2026, GPU IPC solvers.** GIPC adopted ACCD as "a numerically stable scheme" that "improves efficiency in our parallel implementation on the GPU", with a BVH that "follows Karras [2012]" ([GIPC](https://arxiv.org/pdf/2308.09400)); StiffGIPC and AGIPC followed, the latter with "a stack-less BVH traversal" ([AGIPC](https://arxiv.org/pdf/2605.04773)).
- **June 2025 to Aug 2026.** Scalable CCD reached arXiv v5 (June 6, 2025); its project page still lists it "In submission" and was last updated Aug 5, 2026 ([project page](https://continuous-collision-detection.github.io/scalable_ccd)).

## ***How It Works***
---
*Scalable CCD is two GPU stages joined by a list of candidate pairs. Both stages are written around queues whose size is known or checked, so that memory can be reserved ahead and a full queue triggers a smaller rerun rather than a crash.*

### The Pipeline

```mermaid
flowchart TD
    A["Vertices at start and end of step"] --> B["Swept boxes per vertex, edge, face (float, rounded outward)"]
    B --> C["Pick axis with largest variance of box centres"]
    C --> D["Sort boxes by min coordinate on that axis"]
    D --> E["STQ rounds: advance one cursor per box, test other two axes"]
    E -->|"output too big"| F["Split boxes into two batches, restart"]
    F --> E
    E --> G["Candidate VF and EE pairs"]
    G --> H["One initial interval per pair"]
    H --> I["TI level: test every live interval in parallel"]
    I -->|"halves appended with atomicAdd"| J["Swap input and output queues"]
    J --> I
    I -->|"queue overflow"| K["Discard, rerun with half of the pairs"]
    K --> H
    I -->|"queue empty"| L["Earliest TOI t* (global, updated under a mutex)"]
```

Each part, from the paper ([arXiv 2112.06300](https://arxiv.org/pdf/2112.06300)):

- **Boxes** are stored in single precision, rounded so they can only grow, which can let "a few spurious pairs" through but never drops a real one. The narrow phase runs "using the same precision as the input", double in all the experiments.
- **The broad phase** finds pairs of boxes that overlap; it may report extra pairs but never misses one.
- **The narrow phase** decides each candidate pair exactly enough to be conservative and keeps the earliest TOI $t^*$ over all pairs.

### Broad Phase - Sweep and Tiniest Queue

Classic [[Sweep and Prune Broad Phases on GPUs|sweep and prune]] sorts boxes along one axis and, for each box $i$, walks forward through later boxes $j$ until box $j$ starts after box $i$ ends. On a GPU, a thread per box would walk a different number of steps, so a few boxes in crowded regions would stall their warps.

STQ turns the walk into rounds ([paper](https://arxiv.org/pdf/2112.06300)):

1. **Axis.** Compute the variance of the box centres and sort along the "most varying axis", by each box's minimum coordinate. The paper's reason: that axis "will lead to the smallest possible queue among the three axes if the data is uniformly distributed".
2. **First round.** Pair each box with its successor if they overlap on that axis.
3. **Each later round.** For every queued pair $(b_i, b_j)$, test the other two axes and record a real overlap; if the pair still overlaps on the sorted axis, "we add the pair $(b_i, b_{j+1})$ to an output queue Q'".
4. **Stop** when the queue is empty.

Each box has at most one live cursor, so the queue holds "at most $k-1$ elements" for $k$ boxes and shrinks round by round. That bound is what lets the GPU version "pre-allocate the correct queue size and guarantee that we will always have the necessary space". The work is grouped "into m blocks containing 32 queries each", one warp's worth, and "we exploit shared memory per thread block" ([paper](https://arxiv.org/pdf/2112.06300)).

A sketch of one round (this note's simplified code; the released version adds shared-memory staging):

```cuda
// One STQ round. boxes[] is sorted by min on 'axis'; in[] holds pairs (i, j), j > i.
__global__ void stq_round(const Box* boxes, int k, int axis,
                          const int2* in, int in_n,
                          int2* out, int* out_n, int2* hits, int* hits_n) {
    int q = blockIdx.x * blockDim.x + threadIdx.x;
    if (q >= in_n) return;
    int2 p = in[q];
    Box bi = boxes[p.x], bj = boxes[p.y];
    if (bj.lo[axis] > bi.hi[axis]) return;              // sorted, so no later j can overlap i
    if (overlap(bi, bj, (axis + 1) % 3) && overlap(bi, bj, (axis + 2) % 3))
        hits[atomicAdd(hits_n, 1)] = p;                 // real candidate pair
    if (p.y + 1 < k)
        out[atomicAdd(out_n, 1)] = make_int2(p.x, p.y + 1);  // advance i's cursor by one
}
```

Line by line:

- **`q`, `p`**: one thread per live cursor; `p.x` is the box that owns the cursor, `p.y` the box it is looking at now.
- **`if (bj.lo[axis] > bi.hi[axis]) return;`**: because boxes are sorted by their low end, once box $j$ starts after box $i$ ends, every later box does too, so the cursor retires.
- **The two `overlap` calls**: the other two axes decide whether the pair is a real candidate.
- **`hits[atomicAdd(...)]`**: an atomic counter appends the pair to the output without a lock ([[CUDA Memory Model and Atomics]]).
- **`out[...] = (p.x, p.y + 1)`**: the cursor moves to the next box and goes into the next round's queue; at most one entry per box, hence the $k - 1$ bound.

Every thread does the same small amount of work per round, which is the point: the uneven walk length becomes a varying number of rounds, and lanes never wait on one long walk ([[Work Stealing and Dynamic Load Balancing]] solves the same imbalance another way).

**Worked example (this note's numbers).** A queued pair is two 4-byte indices, 8 bytes, matching the paper's $S_i = 8$ bytes. For 10 million boxes the queue never needs more than $10^7 \times 8 = 80$ MB, known before the first round. The paper's own figure: "we can fit 97,612,893 boxes on 4 GB of memory" ([paper](https://arxiv.org/pdf/2112.06300)).

### Narrow Phase - Interval Splits as the Unit of Work

The GPU version of Tight Inclusion keeps the bisection but changes what a thread owns ([paper](https://arxiv.org/pdf/2112.06300)):

- **The queue holds intervals, not queries.** Each candidate pair starts as one interval (a box in $t, u, v$). In each level, all intervals in $Q$ are processed in parallel; for one that may still contain a root, "we split I into a left I^l and right I^r interval" and append both to $Q'$; then "we swap the roles of the two queues".
- **Appends use `atomicAdd`.** "We keep track of the size of Q' and use atomicAdd to increase the size counter when appending new elements."
- **Dropping work.** An interval whose start is not earlier than the current best $t^*$ "can safely be skipped"; one whose box misses the tolerance box "can be discarded as it does not contain a root".
- **Reporting.** A collision is reported when "the width w(I) of I is smaller than a user-provided tolerance δ", or when the box lies inside the tolerance box. Then $t^*$ is lowered: "We update $t^*$ using a mutex as atomicMin does not support floating-point numbers."

So a hard query that keeps four live boxes for 20 levels gets four threads per level, while an easy query frees its thread after one test. The authors: "We can thus parallelize over interval splits instead of queries" ([paper](https://arxiv.org/pdf/2112.06300)). This is the same trade as [[Persistent Work-Queue Kernels for Uneven Independent Problems]] and [[Recursive and Adaptive Algorithms on GPUs]]: turn a deep, uneven recursion into breadth-first levels of uniform tasks.

A sketch of one level (this note's simplified code, not the released kernel):

```cuda
// One Tight Inclusion level. t_best holds the bits of a non-negative double.
__global__ void ti_level(const Query* qs, const Interval* in, int in_n,
                         Interval* out, int* out_n, int cap, int* overflow,
                         unsigned long long* t_best, double delta) {
    int k = blockIdx.x * blockDim.x + threadIdx.x;
    if (k >= in_n) return;
    Interval I = in[k];
    if (I.t0 >= __longlong_as_double(*t_best)) return;      // cannot beat best TOI
    if (!inclusion_hits_eps_box(qs[I.query], I)) return;      // 8 corners + error bound
    if (I.width() < delta) {                                  // small enough: report
        atomicMin(t_best, (unsigned long long)__double_as_longlong(I.t0));
        return;
    }
    int s = atomicAdd(out_n, 2);
    if (s + 2 > cap) { *overflow = 1; return; }               // host reruns with half the pairs
    split(I, out[s], out[s + 1]);                             // halve one of t, u, v
}
```

Line by line:

- **The `t0 >= t_best` test**: an interval that starts no earlier than the best TOI found so far cannot change the answer, so it is dropped; this is how the GPU version keeps "earliest" without sorting the queue.
- **`inclusion_hits_eps_box`**: evaluate $F$ at the interval's eight corners, take the per-coordinate min and max, and check overlap with $C_\varepsilon$ widened by the minimum separation.
- **The report branch**: the interval's start time is a safe (early) TOI. This sketch lowers $t^*$ with a 64-bit `atomicMin` on the bit pattern, which works because non-negative IEEE doubles order the same way as their bits read as unsigned integers; the paper uses a mutex instead (this note's alternative, not benchmarked).
- **`atomicAdd(out_n, 2)` and `cap`**: reserve two slots; if the queue is full, raise a flag rather than write past the end.
- **`split`**: write the two halves; which of $t$, $u$, $v$ is halved is a policy choice the paper does not spell out.

What the GPU version gives up: the CPU version sorts each level by time so the first reported box is the earliest; here pruning by $t^*$ does that job, which can leave more live intervals early in the search when $t^*$ is still 1.

### Memory, Overflow and Batching

Both stages run in memory that is sized before they start and rerun on overflow ([paper](https://arxiv.org/pdf/2112.06300)):

| Stage | Size known ahead? | On overflow |
|---|---|---|
| STQ working queue | Yes, at most $k - 1$ pairs | Cannot overflow |
| Broad-phase output (candidate pairs) | No | Stop, "split the boxes into two batches", restart until each batch fits; batch size "depends on the available memory" |
| Narrow-phase interval queue | Capacity $M / S_I$, with $S_I$ = 252 bytes per interval and $M$ "the available memory after running the broad phase" | "discard the results and re-run the narrow phase using half of the pairs C" |

**Worked example (this note's numbers).** On a 12 GB RTX 3080 Ti with, say, 10 GB left after the broad phase, the interval queue holds $10 \times 10^9 / 252 \approx 39.7$ million intervals. A step with 20 million candidate pairs fits at the first level, but if more than about half of them survive to the second level and split, the queue overflows and the pass restarts with 10 million pairs per batch. Restarts cost time, never correctness, and the earliest TOI over batches is just the minimum of each batch's $t^*$.

If the first pass returns $t^* = 0$ (possible because inclusion is conservative), the appendix describes a rerun with the minimum separation set to 0, with the result then scaled by 0.8 to avoid exact contact ([paper](https://arxiv.org/pdf/2112.06300)).

### Inside an IPC Line Search

In IPC, each Newton iteration proposes a step $\Delta x$ for all vertices. CCD treats $x$ and $x + \Delta x$ as the start and end of a linear motion and returns $t^* \in [0, 1]$; the line search then starts from step length $\alpha = \min(1, t^*)$ (often scaled down a little) and backtracks on energy. GIPC's Algorithm 1 does exactly this with ACCD: it sets the step to the minimum of 1 and the maximum feasible step, moves the state, recomputes contact pairs and repeats while the energy has not decreased ([GIPC](https://arxiv.org/pdf/2308.09400)).

Scalable CCD was tested inside IPC in PolyFEM (numbers from the paper's Table 2, [paper](https://arxiv.org/pdf/2112.06300)):

| Scene | CCD time, CPU baseline | CCD time, Scalable CCD | Whole-run speedup |
|---|---|---|---|
| Five cubes | 34.3 s | 5.88 s | 4.78x (36.0 s to 7.52 s) |
| Mat twist | 7.92 s | 2.60 s | 1.08x |

How the bound is computed, reused and folded into termination on the GPU is in [[Collision-Free Line Searches in GPU IPC]]. The text gives the same two runs as "4.5×" and "only 8%" faster, slightly different from its table. For the mat twist, the elastic solve dominates, which matches the authors' limitation that for dense meshes "the speedup provided when using our method becomes less prominent".

CCD-only speedups over BVH plus CPU parallel Tight Inclusion, per benchmark scene ([paper](https://arxiv.org/pdf/2112.06300)):

```mermaid
xychart-beta
    title "Scalable CCD speedup over BVH + CPU parallel TI (RTX 3080 Ti)"
    x-axis ["Armadillo-Rollers", "Cloth-Ball", "Cloth-Funnel", "N-Bodies", "Rod-Twist"]
    y-axis "Speedup (x)" 0 --> 25
    bar [3, 10, 1.6, 22, 17]
```

The broad phase alone "peaks at 10 times faster", is "3.76× faster on average" than sweep and prune, and is "faster than BVH on large scenes (N-Bodies and Rod-Twist)" with "a comparable time for smaller ones" ([paper](https://arxiv.org/pdf/2112.06300)). Note that the headline "up to 20 times" sits next to a 22x entry for N-Bodies in the same paper.

## ***Where It Is Now***
---
*As of December 2026, Scalable CCD is public research code and an unpublished preprint, while the GPU IPC solvers people actually run use BVH broad phases with additive CCD. CCD remains a small but real share of GPU IPC time.*

- **The code.** The [Scalable-CCD repository](https://github.com/Continuous-Collision-Detection/Scalable-CCD) describes itself as "Sweep and Tiniest Queue & Tight-Inclusion GPU CCD", Apache-2.0, with CUDA optional through the CMake option `SCALABLE_CCD_WITH_CUDA`; its usage section still reads "ToDo: Write usage instructions" (page read as of a Sep 30, 2026 snapshot: 240 commits, 21 stars).
- **The paper.** arXiv v5, June 6, 2025; the project page says "In submission" and lists "Algorithms and Testing Framework (coming soon!)", last updated Aug 5, 2026 ([project page](https://continuous-collision-detection.github.io/scalable_ccd)). The exact-TOI dataset is at [NYU](https://archive.nyu.edu/handle/2451/74508).
- **GPU IPC uses ACCD.** GIPC uses ACCD with a Karras-style BVH; from its Table 5, CCD is about 1.7% to 5% of GPU run time in three scenes, against 1.4% to 16% on the CPU ([GIPC](https://arxiv.org/pdf/2308.09400), shares computed from the table). AGIPC (SIGGRAPH 2026) uses "a stack-less BVH traversal" and its Table 1 puts CCD at roughly 3% to 19% of total time ([AGIPC](https://arxiv.org/pdf/2605.04773), shares computed from the table). Neither paper names Tight Inclusion; StiffGIPC's text names no CCD algorithm ([StiffGIPC](https://arxiv.org/html/2411.06224v4)).
- **The tension.** The method that GPU solvers ship (ACCD) is the one Scalable CCD's benchmark reports as missing collisions. Whether that matters depends on whether a rare miss is tolerable for the application (this note's reading).
- **CPU tooling.** ipc-toolkit advertises "Broad- and narrow-phase continuous collision detection (CCD) of linear and nonlinear trajectories"; its README does not mention a GPU path ([ipc-toolkit](https://github.com/ipc-sim/ipc-toolkit)).

## ***Trade-offs & Open Problems***
---
*Scalable CCD buys a no-miss guarantee and bounded memory with double-precision arithmetic, rebuilds every call, and restarts on overflow. The open questions are mostly about reuse across steps and about motion that is not linear.*

| Choice | Gains | Costs |
|---|---|---|
| STQ broad phase | Uniform work per round, queue size known ahead | Re-sorts every call; no reuse across Newton iterations, unlike a BVH front cache |
| BVH broad phase (GIPC, AGIPC) | Refit and front caching across iterations | Uneven traversal per query; stack or [[Escape Links and Ropes - Stackless Tree Layouts\|stack-less]] tricks needed |
| Tight Inclusion narrow phase | Never misses; tunable false positives | Double precision; 252 bytes per live interval |
| ACCD narrow phase | Simple, fast, little memory | Misses reported on the benchmark (floating-point rounding, per the authors' guess) |
| Overflow by restart | Simple and safe | Lost work on a bad step; latency spikes |
| Mutex vs atomic minimum for $t^*$ | Mutex works for any type | Atomic minimum on the bits of a non-negative double is cheaper (this note's suggestion, untested) |

Open problems:

- **Reuse across iterations.** IPC calls CCD many times with nearby states; STQ rebuilds from scratch each time. Incremental re-sorting or carrying candidate lists forward is not part of the published method (this note's observation).
- **Consumer GPUs and FP64.** The authors note limited double-precision support on consumer cards but argue it does not hurt the narrow phase; a float narrow phase with larger error bounds is unexplored here ([paper](https://arxiv.org/pdf/2112.06300); [[Certified Floating-Point Decisions on GPUs]]).
- **Small scenes.** For tiny scenes the method's overhead makes things slower, per the paper's Table 2 notes ([paper](https://arxiv.org/pdf/2112.06300)).
- **Multi-GPU.** The authors say it "could be extended to run on multi-GPU", with only preliminary tests ([paper](https://arxiv.org/pdf/2112.06300)).
- **Nonlinear motion.** Rigid bodies rotate, so vertices do not move in straight lines; certified first-root methods for that case are open ([[Certified First-Root Brackets for Rotating Rigid Bodies]]).
- **Correctness evidence.** Passing the benchmark "is not a formal proof of correctness", and the no-zero-TOI split "has not been encountered in practice" to fail but might under floating-point division ([paper](https://arxiv.org/pdf/2112.06300)).

## ***Resources***
---
*The Scalable CCD paper is the GPU reference; the Tight Inclusion paper explains the inclusion test and its error bounds; the GPU IPC papers show what ships.*

- [Belgrod et al., Time of Impact Dataset for CCD and a Scalable Conservative Algorithm](https://arxiv.org/abs/2112.06300) ([PDF](https://arxiv.org/pdf/2112.06300), [first version](https://arxiv.org/html/2112.06300v2)), [project page](https://continuous-collision-detection.github.io/scalable_ccd), [code](https://github.com/Continuous-Collision-Detection/Scalable-CCD), [dataset](https://archive.nyu.edu/handle/2451/74508).
- [Wang et al., A Large Scale Benchmark and an Inclusion-Based Algorithm for CCD](https://arxiv.org/pdf/2009.13349), [Tight Inclusion project](https://continuous-collision-detection.github.io/tight_inclusion), [benchmark data](https://archive.nyu.edu/handle/2451/61518).
- [Li, Kaufman and Jiang, Codimensional Incremental Potential Contact (ACCD)](https://arxiv.org/abs/2012.04457).
- [GIPC](https://arxiv.org/pdf/2308.09400), [StiffGIPC](https://arxiv.org/html/2411.06224v4), [AGIPC (SIGGRAPH 2026)](https://arxiv.org/pdf/2605.04773).
- [Tang et al., Collision-Streams](https://gamma.cs.unc.edu/CSTREAMS/i3d.pdf): early GPU CCD with cubic solving.
- [ipc-toolkit](https://github.com/ipc-sim/ipc-toolkit): CPU IPC building blocks, CCD included.

## ***Related Notes***
---
*The CCD notes cover rigid-body sweeps and root finders; the kernel notes cover the queue and atomic patterns this design is built from.*

- [[Batched Continuous Collision Detection on GPUs]] — Rigid-body TOI stages and the wider CCD landscape, with a short summary of this pipeline.
- [[Bracketed TOI Root Finders on GPUs]] — Root finders inside each TOI query, including Tight Inclusion's place among them.
- [[Certified First-Root Brackets for Rotating Rigid Bodies]] — Planned: inclusion and CA for motion that is not linear.
- [[Certified Floating-Point Decisions on GPUs]] — Error bounds that make a floating-point test safe.
- [[Speculative Contacts and Contact Margins on GPUs]] — The rigid-body alternative to sweeps.
- [[Persistent Work-Queue Kernels for Uneven Independent Problems]] — Queues that keep lanes busy when task costs vary.
- [[Recursive and Adaptive Algorithms on GPUs]] — Turning recursion into breadth-first levels.
- [[Escape Links and Ropes - Stackless Tree Layouts]] — Walking a BVH broad phase without a stack.
- [[8-Wide BVHs for Collision and Overlap Queries]] — Eight children per node and 16-bit boxes rounded outward.
- [[Work Stealing and Dynamic Load Balancing]] — Another fix for uneven per-thread work.
- [[CUDA Memory Model and Atomics]] — `atomicAdd` appends and atomic minimums.
- [[Warp Divergence and Warp-Level Primitives]] — Why a thread per query wastes lanes.
- [[Sorting and Hashing on GPUs]] — The sort under STQ, and spatial hashing as a broad-phase alternative.
- [[GPU Tree Construction - LBVH, Radix Trees and Octrees]] — Planned: the BVHs that GPU IPC solvers use instead.
- [[GPU Contact Detection for Cloth and Soft Bodies]] — Planned: discrete proximity queries for thin shells.
- [[Swept-Volume Collision Checking for Robot Trajectories]] — Planned: swept spheres and RT-core CCD for robots.
- [[Sweep and Prune Broad Phases on GPUs]] — Axis choice, count-scan-expand sweeps, subdivision and incremental re-sorts.
- [[Collision-Free Line Searches in GPU IPC]] — How the per-pair TOI becomes IPC's global step bound, and what it costs.
- [[Active-Set-Aware CCD for Augmented Lagrangian Contact]] — Sharing and reusing candidate lists between solver iterations.
- [[Cubic Barrier and Dynamic Contact Stiffness]] — A single-precision solver that relies on ACCD, and its author's warning about rounding at tight gaps.
- [[Approximate Contact Search on GPUs]] — Approximate lists inside the solver loop, with an exact check such as this one at the end.
- [[Conservative FP32 Rejection Before FP64 Tests]] — Using float32 only to reject, so FP64 runs on the close pairs.
