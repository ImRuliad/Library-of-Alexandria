---
tags:
  - gpu-programming
  - kernels-and-optimization
  - physics-simulation
  - collision-detection
  - broad-phase
  - sweep-and-prune
  - load-balancing
aliases:
  - Sweep and Prune on GPUs
  - GPU Sweep and Prune
  - GPU SAP
  - Sort and Sweep on GPUs
  - gSaP
status: complete
sources:
  - https://www.cs.princeton.edu/courses/archive/spr01/cs598b/papers/cohen95.pdf
  - https://mathweb.ucsd.edu/~sbuss/ResearchWeb/EnhancedSweepPrune/SAP_paper_online.pdf
  - https://math.ucsd.edu/~sbuss/ResearchWeb/EnhancedSweepPrune
  - https://graphics.ewha.ac.kr/gSaP/
  - https://graphics.ewha.ac.kr/projects/details/gSaP/gSaP.pdf
  - https://diglib.eg.org/handle/10.2312/pgv20161177
  - https://diglib.eg.org/bitstream/handle/10.2312/pgv20161177/001-010.pdf
  - https://www.cs.nthu.edu.tw/~ychung/Journal/2013-ACM-TMCS.pdf
  - https://developer.nvidia.com/gpugems/gpugems3/part-v-physics-simulation/chapter-32-broad-phase-collision-detection-cuda
  - https://developer.nvidia.com/blog/thinking-parallel-part-i-collision-detection/
  - https://arxiv.org/pdf/2112.06300
  - https://mujoco.readthedocs.io/en/stable/_modules/mujoco_warp/_src/collision_driver.html
  - https://mujoco.readthedocs.io/en/3.11.0/_modules/mujoco_warp/_src/collision_driver.html
  - https://mujoco.readthedocs.io/en/stable/_modules/mujoco_warp/_src/types.html
  - https://mujoco.readthedocs.io/en/3.10.0/_modules/mujoco_warp/_src/io.html
  - https://nvidia.github.io/warp/latest/language_reference/_generated/warp.tile_sort.html
  - https://nvidia.github.io/warp/latest/api_reference/_generated/warp.utils.segmented_sort_pairs.html
  - https://newton-physics.github.io/newton/1.9.0/concepts/collisions.html
  - https://newton-physics.github.io/newton/1.0.0/concepts/collisions.html
  - https://newton-physics.github.io/newton/api/_generated/newton.geometry.BroadPhaseSAP.html
  - https://shi-eric.github.io/newton/api/_generated/newton.geometry.BroadPhaseSAP.html
  - https://nvidia-omniverse.github.io/PhysX/physx/5.5.1/_api_build/structPxBroadPhaseType.html
  - https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/GPURigidBodies.html
  - https://nvidia-omniverse.github.io/PhysX/physx/5.5.1/_api_build/structPxGpuDynamicsMemoryConfig.html
  - https://genesis-world.readthedocs.io/en/v0.4.3/user_guide/advanced_topics/collision_contacts_forces.html
  - https://deepwiki.com/bulletphysics/bullet3/7.4-opencl-gpu-acceleration
  - https://arxiv.org/abs/2402.14801v3
  - https://github.com/google-deepmind/mujoco/blob/main/src/engine/engine_collision_driver.c
  - https://github.com/newton-physics/newton/blob/main/newton/_src/geometry/broad_phase_sap.py
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Pipeline|The Pipeline]]
    - [[#Choosing the Sweep Axis|Choosing the Sweep Axis]]
    - [[#Sorting - One Big Sort or Many Small Ones|Sorting: One Big Sort or Many Small Ones]]
    - [[#The Sweep - Three Ways to Split the Work|The Sweep: Three Ways to Split the Work]]
    - [[#Count, Scan, Expand in CUDA|Count, Scan, Expand in CUDA]]
    - [[#Why One Axis Leaks - and Subdivided SAP|Why One Axis Leaks, and Subdivided SAP]]
    - [[#Reusing Last Step's Order|Reusing Last Step's Order]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Sweep and prune (SAP) finds which bounding boxes might touch by sorting them along one direction and only comparing boxes whose intervals overlap there. On a GPU the sort is easy; the hard parts are that boxes have wildly different numbers of neighbours, and that one axis lets through far more pairs than really overlap.*

- **The idea.** Project every box onto an axis as an interval $[\text{lo}, \text{hi}]$, sort by $\text{lo}$, and for each box compare only the boxes that start before it ends. Pairs that pass are then tested on the other axes ([I-COLLIDE, 1995](https://www.cs.princeton.edu/courses/archive/spr01/cs598b/papers/cohen95.pdf)).
- **CPU version.** Keep sorted endpoint lists on three axes and repair them each frame with insertion sort, which is nearly linear when objects move a little ([I-COLLIDE](https://www.cs.princeton.edu/courses/archive/spr01/cs598b/papers/cohen95.pdf)). That repair is sequential, so GPUs re-sort from scratch with a [[Sorting and Hashing on GPUs|radix sort]] instead.
- **The GPU problem.** "One thread per box, walk forward" gives each thread a different walk length; large boxes walk far and stall their warps ([Karras, 2012](https://developer.nvidia.com/blog/thinking-parallel-part-i-collision-detection/)).
- **Three fixes for the walk.** Split long walks into chunks of at most $\tau$ tests (gSaP, [Liu et al. 2010](https://graphics.ewha.ac.kr/projects/details/gSaP/gSaP.pdf)); count each box's walk, scan, and give every thread one pair (MuJoCo Warp and Newton, [source](https://mujoco.readthedocs.io/en/stable/_modules/mujoco_warp/_src/collision_driver.html)); or advance one cursor per box in rounds (STQ, [Belgrod et al.](https://arxiv.org/pdf/2112.06300)).
- **The axis problem.** One-axis overlaps grow faster than real overlaps, roughly as $n^{5/3}$ at fixed density ([Tracy, Buss & Woods 2009](https://mathweb.ucsd.edu/~sbuss/ResearchWeb/EnhancedSweepPrune/SAP_paper_online.pdf)). Fixes: pick the axis with most spread (variance or PCA), and cut space into columns so each sweep is short.
- **Late 2026.** SAP is the large-scene broad phase in MuJoCo Warp and Newton (both Warp-based, built for thousands of parallel worlds), PhysX's GPU broad phase is an "incremental sweep and prune", and Genesis uses an insertion-sort SAP with warm start. BVHs dominate for meshes and deformables.

---

## ***The Problem***

---

*A physics step has to find touching pairs among $n$ objects. Testing all $n(n-1)/2$ pairs is fine for 50 objects and hopeless for a million; the broad phase is the cheap filter that cuts the list to pairs that might touch.*

The narrow phase (exact shape tests, contact generation, [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion|CCD]]) is expensive per pair. The broad phase must hand it a list that:

- **Never misses** a pair whose bounding boxes overlap.
- **Has few extras**, because every false pair costs a narrow-phase test.
- **Is cheap to make**, ideally near $O(n)$ per step, including when everything moves.

On a GPU there are two extra demands:

- **Even work per thread.** Lanes in a warp run together; one thread with a long loop holds up 31 others ([[Warp Divergence and Warp-Level Primitives]]).
- **Known or bounded output size.** Kernels cannot grow arrays mid-launch, so the number of pairs must be counted first or bounded ahead of time ([PhysX GPU docs](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/GPURigidBodies.html): GPU buffers are pre-allocated and overflowing "contacts/constraints/pairs" are discarded).

Sweep and prune is one of three broad-phase families; the others are uniform grids / spatial hashing and bounding volume hierarchies ([[GPU Tree Construction - LBVH, Radix Trees and Octrees|LBVH]]). This note covers SAP and when it beats the other two.

---

## ***Foundations***

---

*Two boxes overlap only if their intervals overlap on every axis. SAP turns that into a 1D problem: sort intervals on one axis, and the overlap test for that axis becomes "who starts before I end".*

**Interval overlap.** Box $i$ projects onto axis $a$ as $[\ell_i, h_i]$. Two intervals overlap when

$$\ell_j \le h_i \quad\text{and}\quad \ell_i \le h_j .$$

In plain words: neither one ends before the other starts.

**The sorted trick.** Sort boxes so $\ell_0 \le \ell_1 \le \dots \le \ell_{n-1}$. For $j > i$ we already know $\ell_i \le \ell_j$, so the only test left is $\ell_j \le h_i$. And since the $\ell$ values only grow, the boxes that overlap box $i$ on this axis are a contiguous run $j = i+1, \dots, k_i - 1$, where $k_i$ is the first index with $\ell_{k_i} > h_i$. That run length

$$c_i = k_i - (i+1)$$

is box $i$'s "walk", and it can be found by binary search in $O(\log n)$.

**Projecting onto any direction.** The axis need not be $x$, $y$ or $z$. For a unit direction $\mathbf{d}$ and a bounding sphere with centre $\mathbf{c}$ and radius $r$, the interval is $[\mathbf{d}\cdot\mathbf{c} - r,\ \mathbf{d}\cdot\mathbf{c} + r]$. A box projects to $\mathbf{d}\cdot\mathbf{c} \pm \sum_a |d_a|\, e_a$ with half-extents $e_a$. Sphere intervals have a nice property: they do not change when the object rotates. I-COLLIDE found the same thing with "fixed cubes", which caused fewer sort swaps under rotation than tight boxes ([I-COLLIDE](https://www.cs.princeton.edu/courses/archive/spr01/cs598b/papers/cohen95.pdf)).

**Cost on a CPU.** With three sorted endpoint lists kept from frame to frame, insertion sort does one swap per pair of endpoints that cross, so the cost is $O(n + s)$ where $s$ counts swaps; I-COLLIDE notes each axis's swap count can be $O(n^2)$ in the worst case ([I-COLLIDE](https://www.cs.princeton.edu/courses/archive/spr01/cs598b/papers/cohen95.pdf)).

| Term | Meaning |
| --- | --- |
| Endpoint list | The sorted list of all $\ell$ and $h$ values on one axis (CPU style) |
| Sort-and-sweep | Sort by $\ell$ only, then walk forward from each box (GPU style) |
| Walk / range $c_i$ | How many later boxes overlap box $i$ on the sweep axis |
| False positive | A pair that overlaps on the sweep axis but not in 3D |
| Temporal coherence | Objects move little per step, so last step's order is almost right |

---

## ***How We Got Here***

---

*SAP started as a CPU algorithm whose speed came from cheap, coherent insertion-sort repairs. GPUs threw that away and replaced it with full sorts plus clever splitting of the sweep work.*

| Year | Work | What it added |
| --- | --- | --- |
| 1995 | I-COLLIDE (Cohen, Lin, Manocha, Ponamgi) | Named "sweep and prune": sorted endpoints per axis, insertion sort with coherence, one boolean flag per axis per pair ([paper](https://www.cs.princeton.edu/courses/archive/spr01/cs598b/papers/cohen95.pdf)) |
| 2007 | GPU Gems 3, ch. 32 (Le Grand) | Calls sort and sweep "a great starting point", then builds its CUDA broad phase on spatial subdivision instead ([chapter](https://developer.nvidia.com/gpugems/gpugems3/part-v-physics-simulation/chapter-32-broad-phase-collision-detection-cuda)) |
| 2009 | Tracy, Buss & Woods | Showed one-axis false overlaps grow super-linearly; subdivided SAP (a grid of SAP instances, ~300 objects per cell best) and segmented interval lists for fast insert/remove ([paper](https://mathweb.ucsd.edu/~sbuss/ResearchWeb/EnhancedSweepPrune/SAP_paper_online.pdf)) |
| 2010 | gSaP (Liu, Harada, Lee, Kim) | First full GPU SAP: radix sort, PCA sweep direction, workload split into chunks of $\tau$ tests, columns of cells across the sweep direction; 960K random boxes in 161 ms on a Tesla C1060 ([paper](https://graphics.ewha.ac.kr/projects/details/gSaP/gSaP.pdf)) |
| 2012 | Karras, "Thinking Parallel" | Explained why naive GPU sort-and-sweep diverges ("threads responsible for large objects will generally perform more work") and moved to BVHs ([blog](https://developer.nvidia.com/blog/thinking-parallel-part-i-collision-detection/)) |
| ~2013 | Bullet 3 OpenCL | `b3GpuSapBroadphase`, a parallel 3D SAP with a shared-memory kernel, beside grid and LBVH broad phases ([DeepWiki summary](https://deepwiki.com/bulletphysics/bullet3/7.4-opencl-gpu-acceleration)) |
| 2013 | Lo, Lee, Chung, Chung (PBIG) | Grid-based box intersection on GPU, $10^7$ boxes "within one second" on a Tesla C2070; frames Liu et al. as a "coarse partition" plus sweep-line ([paper](https://www.cs.nthu.edu.tw/~ychung/Journal/2013-ACM-TMCS.pdf)) |
| 2016 | Capannini & Larsson | Parallel CPU SAP on two axes with object-count partitions and an axis swap under clustering; ~1M objects in 122 to 167 ms on 16 cores ([paper](https://diglib.eg.org/bitstream/handle/10.2312/pgv20161177/001-010.pdf)) |
| 2021-25 | Scalable CCD / STQ (Belgrod et al.) | "Sweep and Tiniest Queue": one cursor per box, rounds, a queue bounded by $n-1$ ([arXiv 2112.06300](https://arxiv.org/pdf/2112.06300)) |
| 2025-26 | MuJoCo Warp, Newton | Batched SAP over thousands of worlds: fixed projection direction, per-world tile sort or segmented sort, count-scan-expand sweep ([MJWarp source](https://mujoco.readthedocs.io/en/stable/_modules/mujoco_warp/_src/collision_driver.html); [Newton](https://newton-physics.github.io/newton/1.9.0/concepts/collisions.html)) |

---

## ***How It Works***

---

*Every GPU SAP is the same four stages: project, sort, sweep, filter. The designs differ in how they pick the axis, how they sort many small worlds, and above all how they split the uneven sweep across threads.*

### The Pipeline

```mermaid
flowchart LR
    A["Project: one interval per object<br/>lo = d·c - r, hi = d·c + r"] --> B["Sort by lo<br/>(radix, tile or segmented)"]
    B --> C["Count: c_i = later boxes with lo ≤ hi_i<br/>(binary search)"]
    C --> D["Inclusive scan of c_i<br/>total W = candidate pairs"]
    D --> E["Expand: thread t finds its box i by<br/>binary search, partner j = i + 1 + offset"]
    E --> F["Filter: other axes, sphere, OBB,<br/>masks, sleeping"]
    F --> G["Atomic append to pair list<br/>→ narrow phase"]
```

This is the shape of MuJoCo Warp's `sap_broadphase`: `sap_project`, a sort, `sap_range` (one count per geom), `array_scan` ("used for load balancing among the threads"), then `_sap_broadphase`, where each thread runs `sap_binary_search` over the cumulative sum to find its pair ([source](https://mujoco.readthedocs.io/en/3.11.0/_modules/mujoco_warp/_src/collision_driver.html)).

### Choosing the Sweep Axis

*The axis decides how many false pairs survive. The best one spreads objects out the most.*

| Choice | Used by | Reason and cost |
| --- | --- | --- |
| Axis with largest variance of centres | STQ ([paper](https://arxiv.org/pdf/2112.06300)); gSaP above 64K objects ([paper](https://graphics.ewha.ac.kr/projects/details/gSaP/gSaP.pdf)) | One parallel reduction for three variances; "smallest possible queue among the three axes if the data is uniformly distributed" (STQ) |
| First principal component (PCA) | gSaP up to 64K objects | 3×3 covariance from a scan, eigenvector by Jacobi; 3% of time at 64K, and "more than three times" faster overall than sweeping $x$ ([paper](https://graphics.ewha.ac.kr/projects/details/gSaP/gSaP.pdf)) |
| Fixed "random" direction | MuJoCo Warp (`wp.vec3(0.5935, 0.7790, 0.1235)`, normalized, "random fixed direction", with a `TODO(team): direction` in 3.11; current source keeps the constant without the TODO) ([source](https://mujoco.readthedocs.io/en/3.11.0/_modules/mujoco_warp/_src/collision_driver.html)); Newton projects "along a fixed axis" ([API](https://newton-physics.github.io/newton/api/_generated/newton.geometry.BroadPhaseSAP.html)), the same vector under `# TODO: Choose an optimal direction` ([source](https://github.com/newton-physics/newton/blob/main/newton/_src/geometry/broad_phase_sap.py)) | Free; a skewed direction avoids the worst case of many objects sharing one world coordinate, such as robots lined up in a row (this note's reading of why) |
| Fixed $x$ axis | Genesis ("currently X") ([docs](https://genesis-world.readthedocs.io/en/v0.4.3/user_guide/advanced_topics/collision_contacts_forces.html)) | Free; bad if the scene is flat in $x$ |
| Covariance-aligned frame every step | MuJoCo CPU: `mju_eig3` up to 3.x; shifted one-pass covariance and power iteration from 4.1.0 (Dec 2026) ([source](https://github.com/google-deepmind/mujoco/blob/main/src/engine/engine_collision_driver.c)) | One pass over geom centres; sweeps the main axis and filters boxes on the other two frame axes; see [[Per-World Sweep Directions for Batched Simulators]] |
| Swap axis when partitions get unbalanced | Capannini & Larsson (CPU) ([paper](https://diglib.eg.org/bitstream/handle/10.2312/pgv20161177/001-010.pdf)) | $O(n)$ boundary recompute; kept a plane-cluster test at about 40 ms per frame where the fixed axis slowed sharply |

**Variance in one line.** For axis $a$ with centres $c_{i,a}$:

$$\operatorname{Var}_a = \frac{1}{n}\sum_i c_{i,a}^2 - \Big(\frac{1}{n}\sum_i c_{i,a}\Big)^2 .$$

Two sums per axis, so one reduction of six numbers picks the axis ([[Parallel Reduction and Scan]]). [[Per-World Sweep Directions for Batched Simulators]] works out how much a per-world direction saves in batched simulators, and where most variance is the wrong choice. Use a shifted or two-pass form in FP32 if coordinates are large, because the subtraction can cancel badly ([[Numerics of Normalization and Softmax Kernels]] has the same issue for variance).

### Sorting - One Big Sort or Many Small Ones

*The sort is the predictable part. What matters is whether you have one big scene or thousands of small ones.*

- **One big scene.** A device-wide [[Sorting and Hashing on GPUs|radix sort]] of $(\ell_i, i)$ pairs, linear in $n$ ([Karras](https://developer.nvidia.com/blog/thinking-parallel-part-i-collision-detection/); [gSaP](https://graphics.ewha.ac.kr/projects/details/gSaP/gSaP.pdf)).
- **Many small worlds (RL training).** Each world is its own segment. MuJoCo Warp has two modes ([types](https://mujoco.readthedocs.io/en/stable/_modules/mujoco_warp/_src/types.html); [driver](https://mujoco.readthedocs.io/en/stable/_modules/mujoco_warp/_src/collision_driver.html)):
  - `SAP_TILE`: one thread block per world loads the world's keys into shared memory and calls `wp.tile_sort`, a cooperative block sort that is "not stable" ([Warp docs](https://nvidia.github.io/warp/latest/language_reference/_generated/warp.tile_sort.html)); see [[Register Sorting Networks and Small Sorts]] and [[Shared Memory and Bank Conflicts]].
  - `SAP_SEGMENTED`: one call to `wp.utils.segmented_sort_pairs` over all worlds, segment boundaries at `worldid * ngeom`. That sort is "stable within each segment" and needs key and value arrays of "at least `2 * count` elements" as scratch ([Warp docs](https://nvidia.github.io/warp/latest/api_reference/_generated/warp.utils.segmented_sort_pairs.html)), which is why MuJoCo Warp allocates `2 * d.nworld` rows in that mode. See [[Segmented Reductions and Sorts on GPUs]].
- **Picking between them.** MuJoCo Warp's model loader picks for you: NxN if the number of geom pairs that survive static filtering is under 250,000, otherwise `SAP_TILE` when `ngeom < 1000`, otherwise `SAP_SEGMENTED` ([io.py, 3.10](https://mujoco.readthedocs.io/en/3.10.0/_modules/mujoco_warp/_src/io.html)). In plain words: brute force while it is cheap, a shared-memory sort while a world fits in a block, a global segmented sort after that.

### The Sweep - Three Ways to Split the Work

*After sorting, box $i$ must test $c_i$ neighbours, and $c_i$ can range from 0 to $n-1$. The three GPU designs differ only in how they turn that uneven work into even work.*

| Design | Unit of work per thread | Balanced? | Output size known? | Passes |
| --- | --- | --- | --- | --- |
| Naive: one thread per box, walk until $\ell_j > h_i$ | One whole walk | No; the longest walk sets the warp's time ([Karras](https://developer.nvidia.com/blog/thinking-parallel-part-i-collision-detection/)) | No | 1 |
| gSaP: chunks of $\tau$ tests | Up to $\tau$ tests of one box | Mostly; big boxes get $\lceil c_i/\tau \rceil$ threads, found by binary-searching $h_i$ in the sorted list ([paper](https://graphics.ewha.ac.kr/projects/details/gSaP/gSaP.pdf)) | Thread count yes, hits no | Count, then sweep |
| Count-scan-expand (MuJoCo Warp, Newton) | One candidate pair (or a few, grid-stride) | Yes, exactly | Candidates $W$ yes; hits bounded by $W$ | Count, scan, expand |
| STQ rounds (Scalable CCD) | One cursor step per round | Yes within a round; total rounds = longest walk | Queue $\le n-1$ always ([paper](https://arxiv.org/pdf/2112.06300)) | One launch per round |

gSaP measured what balancing buys: 13.71 ms with it versus 30.05 ms without, for 64K spheres on a Tesla C1060 ([paper](https://graphics.ewha.ac.kr/projects/details/gSaP/gSaP.pdf)). Count-scan-expand is the same "load-balanced search" pattern as [[Merge Path Partitioning]]: an exclusive prefix sum turns uneven per-item counts into a flat index space, and a binary search maps each flat index back to its item. STQ's full design, code and memory bounds are in [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]]; its broad phase alone was "3.76× faster on average" than plain sweep and prune in that paper.

**MuJoCo Warp's launch size.** The expand kernel is launched with `nsweep = 5 * nworldgeom` threads, a guess that "assumes each geom has 5 other geoms", and each thread loops with stride `nsweep` until it passes the total `cumulative_sum[nworldgeom - 1]` ([source](https://mujoco.readthedocs.io/en/3.11.0/_modules/mujoco_warp/_src/collision_driver.html)). So the launch never reads the total back to the host (no sync), and correctness does not depend on the guess. Newton exposes the same factor as `sweep_thread_count_multiplier` (default 5) ([API](https://newton-physics.github.io/newton/api/_generated/newton.geometry.BroadPhaseSAP.html)).

### Count, Scan, Expand in CUDA

A minimal version for one scene (this note's code, simplified; MuJoCo Warp's real kernels add worlds, wrap-around indexing, masks and filters):

```cuda
struct Box { float lo[3], hi[3]; };

// Boxes are sorted by lo on the sweep axis; key[i] = lo, hi_s[i] = hi on that axis.
__global__ void sap_count(const float* key, const float* hi_s, int n, int* cnt) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i >= n) return;
    float h = hi_s[i];
    int a = i + 1, b = n;                 // find first k > i with key[k] > h
    while (a < b) { int m = (a + b) >> 1; if (key[m] <= h) a = m + 1; else b = m; }
    cnt[i] = a - (i + 1);                 // c_i: later boxes overlapping i on this axis
}

// incl[] is the inclusive scan of cnt[]; W = incl[n-1] candidate pairs in total.
__global__ void sap_expand(const int* incl, int n, const int* W_ptr,
                           const Box* box, int2* out, int* out_n, int cap) {
    int W = *W_ptr;                       // read on device: no host round trip
    for (int t = blockIdx.x * blockDim.x + threadIdx.x; t < W;
         t += gridDim.x * blockDim.x) {
        int a = 0, b = n;                 // owner i = first index with incl[i] > t
        while (a < b) { int m = (a + b) >> 1; if (incl[m] <= t) a = m + 1; else b = m; }
        int i = a;
        int j = i + 1 + (t - (i ? incl[i - 1] : 0));
        if (overlap_other_axes(box[i], box[j])) {
            int slot = atomicAdd(out_n, 1);
            if (slot < cap) out[slot] = make_int2(i, j);   // drop past capacity, count still grows
        }
    }
}
```

Line by line:

- **`sap_count`**: one thread per sorted box. The binary search finds where box $i$'s walk ends, so the count costs $O(\log n)$ no matter how long the walk is.
- **`cnt[i] = a - (i + 1)`**: the walk length $c_i$; only later boxes are counted, so each pair appears once.
- **The scan** (CUB, Warp `array_scan`, or [[Parallel Reduction and Scan]]) turns counts into running totals; the last one is $W$.
- **`W = *W_ptr`**: the total stays on the device, so the kernel can be launched with a fixed grid and captured in a [[CUDA Graphs|CUDA graph]].
- **The grid-stride loop**: each thread handles candidate indices $t, t + \text{stride}, \dots$; every candidate costs the same, so lanes stay in step.
- **Second binary search**: maps flat index $t$ to its owner $i$; $j$ is $i$'s $(t - \text{incl}[i-1])$-th neighbour.
- **`overlap_other_axes`**: the sweep axis is already known to overlap; this tests the remaining axes (or a sphere, OBB, mask; MuJoCo Warp's `_broadphase_filter` has PLANE, SPHERE, AABB and OBB bits ([types](https://mujoco.readthedocs.io/en/stable/_modules/mujoco_warp/_src/types.html))).
- **`atomicAdd` and `cap`**: survivors are appended without locks ([[CUDA Memory Model and Atomics]]). MuJoCo Warp also drops writes past `naconmax`; the counter still tells you how far over you went. Append order is nondeterministic; sort the pairs afterwards if you need [[Deterministic and Batch-Invariant Kernels|determinism]] (MuJoCo Warp's `collision()` has a `sort_contacts` flag for "deterministic contact sorting").

**Worked example (this note's numbers): one plane among 1,000 geoms.** MuJoCo Warp gives a plane `rbound = MJ_MAXVAL`, so its interval covers the whole axis ([source](https://mujoco.readthedocs.io/en/stable/_modules/mujoco_warp/_src/collision_driver.html)). It sorts first and gets $c = 999$; say the other geoms average $c = 5$. A thread-per-box walk would make the plane's warp take about 999 steps while the other 31 lanes in that warp finish after about 5: roughly $200\times$ idle time in that warp. With count-scan-expand, the $999 + 999 \times 5 \approx 6{,}000$ candidates are spread over $5 \times 1000 = 5{,}000$ threads, so each thread does one or two tests.

### Why One Axis Leaks - and Subdivided SAP

*A single sweep axis only rules out pairs that are far apart along that axis. In a big 3D scene most pairs that overlap in $x$ are far apart in $y$ or $z$, and that leak grows faster than the scene.*

Take $n$ boxes of side $s$ spread uniformly in a cube of side $L$. Two intervals of length $s$ overlap on one axis with probability about $p_1 = 2s/L$, and in 3D with $p_3 = (2s/L)^3$.

**Worked example.** $n = 10^6$, $s = 1$, $L = 100$ (one box per unit volume):

| Quantity | Formula | Value |
| --- | --- | --- |
| All pairs | $n^2/2$ | $5 \times 10^{11}$ |
| One-axis overlaps (sweep candidates) | $p_1 \cdot n^2/2$ | $0.02 \times 5\times10^{11} = 10^{10}$ |
| Real 3D overlaps | $p_3 \cdot n^2/2$ | $8\times10^{-6} \times 5\times10^{11} = 4\times10^{6}$ |
| Candidates per real overlap | $p_1/p_3$ | 2,500 |

At fixed density $L = n^{1/3}s$, so each box has about $2n^{2/3}$ one-axis neighbours while its real neighbours stay constant. Total sweep work grows like $n^{5/3}$, which is the exponent Tracy, Buss and Woods predict for three dimensions; they measured 1.76 ([paper](https://mathweb.ucsd.edu/~sbuss/ResearchWeb/EnhancedSweepPrune/SAP_paper_online.pdf)).

```mermaid
xychart-beta
    title "One-axis neighbours per box at fixed density (2·n^(2/3)); real neighbours stay ≈ 8"
    x-axis ["n = 10^4", "n = 10^5", "n = 10^6"]
    y-axis "neighbours per box" 0 --> 21000
    bar [928, 4309, 20000]
```

**Subdivision fixes the leak.** Cut space into columns parallel to the sweep direction and run SAP in each column. gSaP uses an $m \times m$ grid across the two non-sweep axes, puts boxes that cross a column wall into a separate "boundary" set, and shifts each column along the sweep axis by its index times the scene length so columns never overlap in one global sort ([paper](https://graphics.ewha.ac.kr/projects/details/gSaP/gSaP.pdf)). It then filters further inside a cell with 2D subcell bit codes: an AND of two boxes' codes says whether they share a subcell. Tracy et al. found about "three hundred objects in each cell" optimal on the CPU ([paper](https://mathweb.ucsd.edu/~sbuss/ResearchWeb/EnhancedSweepPrune/SAP_paper_online.pdf)).

In the example above, a $10 \times 10$ grid of columns leaves $10^4$ boxes per column, so each box has about $0.02 \times 10^4 = 200$ one-axis neighbours instead of 20,000: about $10^8$ candidates instead of $10^{10}$. The price: boxes within $s/2$ of a wall are duplicated (with column width 10 and $s = 1$, about 19% of boxes cross at least one wall) and duplicate pairs must be removed or owned by one column (this note's estimate). If a box-pair test runs at an assumed $10^{11}$ per second, that is the difference between about 100 ms and 1 ms per step.

The sorted shift trick is worth seeing: give column $q$ the key $\ell_i + q \cdot L$. One global sort now sorts every column at once, and a walk can never cross into the next column because the next column's keys start at least $L$ higher. It is the same idea as a segment ID in the high bits of a sort key ([[Segmented Reductions and Sorts on GPUs]]).

### Reusing Last Step's Order

*The CPU SAP is fast because last frame's order is almost right. Most GPU SAPs ignore that and re-sort fully; a few keep it.*

| Approach | Who | How |
| --- | --- | --- |
| Insertion sort from last order | I-COLLIDE, classic CPU engines; Genesis "warm-start ... insertion sort is almost linear" ([docs](https://genesis-world.readthedocs.io/en/v0.4.3/user_guide/advanced_topics/collision_contacts_forces.html)) | Cost $O(n + \text{swaps})$, but sequential within one list; parallelism comes from many environments |
| Full radix or segmented sort every step | gSaP, MuJoCo Warp (sort index reset to identity each call), Newton | Cost does not depend on motion; no state to keep |
| Incremental GPU SAP with found and lost pairs | PhysX `eGPU`: "GPU-based incremental sweep and prune", "great when lots of shapes are moving" ([PhysX 5.5.1](https://nvidia-omniverse.github.io/PhysX/physx/5.5.1/_api_build/structPxBroadPhaseType.html)); buffers sized by `foundLostPairsCapacity` ([config](https://nvidia-omniverse.github.io/PhysX/physx/5.5.1/_api_build/structPxGpuDynamicsMemoryConfig.html)) | Reports only pairs that start or stop overlapping, so per-pair state (contact caches) can live with the pair ([[GPU Rigid-Body Contact Manifolds and Persistence]]); internals in [[Incremental GPU Broad Phases with Found and Lost Pairs]] |
| Previous frame sets bucket bounds | Capannini & Larsson (CPU) | Bucketed radix sort whose partitions come from last frame ([paper](https://diglib.eg.org/bitstream/handle/10.2312/pgv20161177/001-010.pdf)) |
| Reuse within one step | MuJoCo Warp `sap_reuse` | Keeps `sort_index` and `cumulative_sum` between the full pass and the "incremental" pass that handles bodies waking from sleep, "only when projection inputs remain unchanged" ([source](https://mujoco.readthedocs.io/en/stable/_modules/mujoco_warp/_src/collision_driver.html)); it is not reuse across steps |

Two things push GPUs toward full sorts. A radix sort costs about the same for nearly sorted and random keys, and is already cheap ([[Incremental Sorting of Slowly Changing Keys on GPUs]] has the break-even points); and reporting only changes (found/lost) needs the old pair set kept and diffed, which costs memory. PhysX gets the best of both: it radix-sorts fully but starts from last step's order with identity ranks, so the ranks say where each endpoint was, and only start/end crossings are tested ([[Incremental GPU Broad Phases with Found and Lost Pairs]]). An option this note did not find in a shipped GPU engine: start from last step's permutation and run a few parallel odd-even transposition passes, which finishes in as many passes as the furthest any box moved in the order (this note's observation, untested; the incremental note estimates it only pays inside one block).

---

## ***Where It Is Now***

---

*As of December 2026, SAP is the default "large scene" broad phase in the Warp-based robotics simulators, an incremental SAP sits behind PhysX's GPU broad phase, and BVHs remain the choice for meshes, cloth and GPU IPC.*

- **MuJoCo Warp (3.10 to 3.11 docs, read Dec 2026).** `BroadphaseType` is `NXN`, `SAP_TILE` or `SAP_SEGMENTED`; the loader picks NxN under 250,000 filtered pairs, then tile sort under 1,000 geoms, then segmented sort ([io.py](https://mujoco.readthedocs.io/en/3.10.0/_modules/mujoco_warp/_src/io.html)). The sweep direction is still a fixed constant; 3.11 marked it `TODO`, and the current source keeps the constant without the comment ([driver](https://mujoco.readthedocs.io/en/3.11.0/_modules/mujoco_warp/_src/collision_driver.html); [[Per-World Sweep Directions for Batched Simulators]]). Intervals come from bounding spheres plus margins, and with speculative contacts enabled they are widened by each geom's projected displacement ([[Speculative Contacts and Contact Margins on GPUs]]).
- **Newton (1.9, Dec 2026).** Broad phase modes `"nxn"`, `"sap"` and `"explicit"`; default is EXPLICIT (precomputed pairs); docs say NxN suits "<100 shapes per world" and SAP "larger scenes with spatial coherence", with AABBs expanded by `margin + gap` ([1.9 docs](https://newton-physics.github.io/newton/1.9.0/concepts/collisions.html)). An earlier docs build listed a `sort_type` of SEGMENTED or TILE ([mirror](https://shi-eric.github.io/newton/api/_generated/newton.geometry.BroadPhaseSAP.html)); the current API page lists only `sweep_thread_count_multiplier` among tuning defaults ([API](https://newton-physics.github.io/newton/api/_generated/newton.geometry.BroadPhaseSAP.html)).
- **PhysX 5.** CPU choices are SAP ("3-axes sweep-and-prune"), MBP, ABP and PABP; `eGPU` is a GPU incremental SAP over all three axes and can be paired with CPU or GPU dynamics; its source has been public since 5.6 ([[Incremental GPU Broad Phases with Found and Lost Pairs]]; [enum](https://nvidia-omniverse.github.io/PhysX/physx/5.5.1/_api_build/structPxBroadPhaseType.html); [GPU guide](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/GPURigidBodies.html)).
- **Genesis (0.4.3 docs).** Insertion-sort SAP on the $x$ axis with warm start, a per-environment cap of 4,096 broad-phase pairs by default, and hibernated bodies skipped ([docs](https://genesis-world.readthedocs.io/en/v0.4.3/user_guide/advanced_topics/collision_contacts_forces.html)).
- **Deformables and CCD.** Scalable CCD's STQ is public research code; the GPU IPC solvers people run use BVH broad phases ([[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]]). Rigid-body solvers such as AVBD use an LBVH broad phase ([[Augmented Lagrangian Rigid-Body Solvers on GPUs]]).
- **Ray tracing cores.** Mochi's first version (arXiv, Feb 2024) mapped both broad and narrow phase onto RT cores and reported up to 520x on synthetic spheres and 5x to 28x on real meshes against the Oibvh GPU BVH ([arXiv 2402.14801v1](https://arxiv.org/abs/2402.14801v1)); the May 2025 v3 and the ICS 2026 paper narrow it to spheres, with up to 23.11x over Oibvh ([arXiv 2604.23520](https://arxiv.org/abs/2604.23520)). Another hierarchical rival to SAP ([[Ray-Tracing-Core Collision Detection]]).

**Why SAP fits batched robot learning (this note's reading).** RL training runs thousands of small, independent worlds. Each world has tens to a few hundred geoms; one block per world can sort in shared memory, there is no tree to refit, and the count-scan-expand sweep keeps every lane busy even when a floor plane overlaps everything.

---

## ***Trade-offs & Open Problems***

---

*SAP is simple, stateless and well balanced once the sweep is split properly. It loses when the scene is big and dense in 3D, when objects vary hugely in size, or when a tree can be reused across many queries.*

| Broad phase | Wins when | Loses when |
| --- | --- | --- |
| NxN (all pairs) | Under ~100 shapes per world (Newton), or under 250K filtered pairs (MuJoCo Warp) | Quadratic beyond that |
| Explicit pair list | Few allowed pairs, fixed at load time (Newton default) | Pair list grows quadratically with shapes per world |
| SAP, one axis, full sort | Many small worlds; scenes spread along one direction; no state wanted | Large dense 3D scenes ($n^{5/3}$ candidates); flat scenes along the chosen axis |
| SAP + column subdivision (gSaP) | Large uniform scenes | Parameters ($\tau$, $m$) need tuning; gSaP: "not completely automatic" ([paper](https://graphics.ewha.ac.kr/projects/details/gSaP/gSaP.pdf)); duplicates at walls |
| STQ rounds | Output memory must be bounded ahead (CCD) | Many launches when one walk is long; re-sorts every call ([[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]]) |
| Uniform grid / spatial hash | Similar-sized objects; even work per thread | "Teapot in a stadium": mixed sizes ([Karras](https://developer.nvidia.com/blog/thinking-parallel-part-i-collision-detection/); [[Sorting and Hashing on GPUs]]) |
| LBVH | Mixed sizes, meshes, many queries per build, refit across iterations | Uneven traversal per query; build cost each step if not refit ([[GPU Tree Construction - LBVH, Radix Trees and Octrees]]) |

**Open problems.**

- **Picking the direction automatically.** MuJoCo Warp's fixed direction is marked `TODO`; PCA helped gSaP up to 64K objects, and above that gSaP fell back to the best of $x$, $y$, $z$ because PCA's benefit "is becoming less significant" ([paper](https://graphics.ewha.ac.kr/projects/details/gSaP/gSaP.pdf)). A per-world direction for batched sims costs one tiny reduction per world; this note did not find a batched GPU engine that does it, though CPU MuJoCo fits a frame every step ([[Per-World Sweep Directions for Batched Simulators]]).
- **Coherence on the GPU.** Insertion sort's $O(n + s)$ is sequential; PhysX's incremental GPU SAP recovers the swaps from a full radix sort's ranks but is costly after mass teleports ([[Incremental GPU Broad Phases with Found and Lost Pairs]]); full re-sorts throw coherence away ([[#Reusing Last Step's Order|above]]).
- **Output size.** Count-scan-expand knows the candidate total $W$ but not the hit total; engines cap the output and drop the rest (PhysX discards overflow; MuJoCo Warp drops past `naconmax`; Genesis caps at 4,096 per environment). Silent drops are a correctness risk; check the counters.
- **Very large objects.** A box that spans the scene has $c_i \approx n$. Count-scan-expand handles the work, but every one of those $n$ candidates still reaches the filter; engines special-case planes and static geometry instead.
- **Determinism.** Atomic append order varies run to run; sorting pairs by $(i, j)$ after the broad phase restores a canonical order at the cost of one more sort ([[Deterministic and Batch-Invariant Kernels]]).
- **Swept boxes for CCD.** Widening intervals by motion (MuJoCo Warp speculative mode; [[Batched Continuous Collision Detection on GPUs]]) makes fast bodies long intervals, which is exactly the large-object case.

---

## ***Resources***

---

*Primary sources first: I-COLLIDE for the idea, Tracy et al. for why one axis leaks, gSaP for the first full GPU design, and MuJoCo Warp's source for the current batched form.*

**Papers**

- Cohen, Lin, Manocha, Ponamgi, "I-COLLIDE: An Interactive and Exact Collision Detection System for Large-Scale Environments", I3D 1995 ([PDF](https://www.cs.princeton.edu/courses/archive/spr01/cs598b/papers/cohen95.pdf)).
- Tracy, Buss, Woods, "Efficient Large-Scale Sweep and Prune Methods with AABB Insertion and Removal", 2009 ([PDF](https://mathweb.ucsd.edu/~sbuss/ResearchWeb/EnhancedSweepPrune/SAP_paper_online.pdf); [project page](https://math.ucsd.edu/~sbuss/ResearchWeb/EnhancedSweepPrune)).
- Liu, Harada, Lee, Kim, "Real-time Collision Culling of a Million Bodies on Graphics Processing Units", SIGGRAPH Asia 2010 ([project](https://graphics.ewha.ac.kr/gSaP/); [PDF](https://graphics.ewha.ac.kr/projects/details/gSaP/gSaP.pdf)).
- Lo, Lee, Chung, Chung, "Optimizing Pairwise Box Intersection Checking on GPUs for Large-Scale Simulations", ACM TOMACS 2013 ([PDF](https://www.cs.nthu.edu.tw/~ychung/Journal/2013-ACM-TMCS.pdf)).
- Capannini, Larsson, "Adaptive Collision Culling for Large-Scale Simulations by a Parallel Sweep and Prune Algorithm", EGPGV 2016 ([page](https://diglib.eg.org/handle/10.2312/pgv20161177); [PDF](https://diglib.eg.org/bitstream/handle/10.2312/pgv20161177/001-010.pdf)).
- Belgrod et al., "Time of Impact Dataset for Continuous Collision Detection and a Scalable Conservative Algorithm" (STQ) ([arXiv 2112.06300](https://arxiv.org/pdf/2112.06300)).
- Mandarapu, James, Kulkarni, "Mochi: Fast & Exact Collision Detection" ([arXiv 2402.14801](https://arxiv.org/abs/2402.14801v3)).

**Explainers**

- Le Grand, "Broad-Phase Collision Detection with CUDA", GPU Gems 3 ch. 32 ([chapter](https://developer.nvidia.com/gpugems/gpugems3/part-v-physics-simulation/chapter-32-broad-phase-collision-detection-cuda)).
- Karras, "Thinking Parallel, Part I: Collision Detection on the GPU", NVIDIA blog, Nov 2012 ([post](https://developer.nvidia.com/blog/thinking-parallel-part-i-collision-detection/)).

**Code and docs**

- MuJoCo Warp `collision_driver` source ([stable](https://mujoco.readthedocs.io/en/stable/_modules/mujoco_warp/_src/collision_driver.html); [3.11](https://mujoco.readthedocs.io/en/3.11.0/_modules/mujoco_warp/_src/collision_driver.html)), types ([types](https://mujoco.readthedocs.io/en/stable/_modules/mujoco_warp/_src/types.html)), default selection ([io.py 3.10](https://mujoco.readthedocs.io/en/3.10.0/_modules/mujoco_warp/_src/io.html)).
- Warp `tile_sort` ([docs](https://nvidia.github.io/warp/latest/language_reference/_generated/warp.tile_sort.html)) and `segmented_sort_pairs` ([docs](https://nvidia.github.io/warp/latest/api_reference/_generated/warp.utils.segmented_sort_pairs.html)).
- Newton collisions ([1.9](https://newton-physics.github.io/newton/1.9.0/concepts/collisions.html); [1.0](https://newton-physics.github.io/newton/1.0.0/concepts/collisions.html)) and `BroadPhaseSAP` ([API](https://newton-physics.github.io/newton/api/_generated/newton.geometry.BroadPhaseSAP.html)).
- PhysX 5 `PxBroadPhaseType` ([5.5.1](https://nvidia-omniverse.github.io/PhysX/physx/5.5.1/_api_build/structPxBroadPhaseType.html)), GPU rigid bodies ([5.4.0](https://nvidia-omniverse.github.io/PhysX/physx/5.4.0/docs/GPURigidBodies.html)), `PxGpuDynamicsMemoryConfig` ([5.5.1](https://nvidia-omniverse.github.io/PhysX/physx/5.5.1/_api_build/structPxGpuDynamicsMemoryConfig.html)).
- Genesis rigid collision docs ([0.4.3](https://genesis-world.readthedocs.io/en/v0.4.3/user_guide/advanced_topics/collision_contacts_forces.html)).
- Bullet 3 OpenCL broad phases, third-party summary ([DeepWiki](https://deepwiki.com/bulletphysics/bullet3/7.4-opencl-gpu-acceleration)).

---

## ***Related Notes***

---

*The collision notes use this broad phase; the kernel notes cover the sort, scan and load-balanced search it is built from.*

- [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]] — STQ, the round-based SAP, in full.
- [[Escape Links and Ropes - Stackless Tree Layouts]] — The tree-based way to find the same overlaps.
- [[8-Wide BVHs for Collision and Overlap Queries]] — The tree-based way with fewer, wider steps.
- [[Per-World Sweep Directions for Batched Simulators]] — Choosing the sweep direction per world: PCA, histograms and costs.
- [[Batched Continuous Collision Detection on GPUs]] — Swept boxes that feed a broad phase.
- [[Speculative Contacts and Contact Margins on GPUs]] — Why broad-phase boxes are inflated by margin and gap.
- [[Incremental GPU Broad Phases with Found and Lost Pairs]] — PhysX's incremental three-axis GPU SAP, pair-list diffing and per-pair state across steps.
- [[GPU Rigid-Body Contact Manifolds and Persistence]] — Found and lost pairs and per-pair contact state.
- [[Augmented Lagrangian Rigid-Body Solvers on GPUs]] — An LBVH broad phase in a full rigid-body step.
- [[GPU Tree Construction - LBVH, Radix Trees and Octrees]] — Planned: the BVH alternative.
- [[Ray-Tracing-Core Collision Detection]] — BVH broad phases walked by RT cores (Mochi, RT-DCD).
- [[Sorting and Hashing on GPUs]] — Radix sort under SAP, and spatial hashing as the grid alternative.
- [[Segmented Reductions and Sorts on GPUs]] — Per-world sorts.
- [[Register Sorting Networks and Small Sorts]] — Block-local sorts like `tile_sort`.
- [[Parallel Reduction and Scan]] — The scan behind count-scan-expand, and variance reductions.
- [[Merge Path Partitioning]] — The same binary-search-over-prefix-sum load balancing.
- [[Work Stealing and Dynamic Load Balancing]] — Other ways to even out uneven work.
- [[Warp Divergence and Warp-Level Primitives]] — Why uneven walks are slow.
- [[CUDA Memory Model and Atomics]] — Atomic append of pairs.
- [[Deterministic and Batch-Invariant Kernels]] — Canonical pair order.
- [[Vertex Covers and Symmetric Self-Collision Queries]] — How tree queries avoid reporting a pair twice.
- [[Contact Filtering on GPUs]] — The masks and exclusion lists behind the filter stage, and which test to run first.
- [[Changing Contact Filters While a Simulation Runs]] — Why a stateless sweep needs no repair after a rule change.
- [[Incremental Sorting of Slowly Changing Keys on GPUs]] — The general form of reusing last step's order.
