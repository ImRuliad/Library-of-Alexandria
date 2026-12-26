---
tags:
  - gpu-programming
  - kernels-and-optimization
  - physics-simulation
  - collision-detection
  - broad-phase
  - sweep-and-prune
  - pca
  - batched
aliases:
  - Per-World SAP Directions
  - Adaptive Sweep Axis for SAP
  - SAP Sweep Direction Choice
  - PCA Sweep Direction
status: complete
sources:
  - https://mujoco.readthedocs.io/en/stable/_modules/mujoco_warp/_src/collision_driver.html
  - https://mujoco.readthedocs.io/en/3.11.0/_modules/mujoco_warp/_src/collision_driver.html
  - https://mujoco.readthedocs.io/en/3.10.0/_modules/mujoco_warp/_src/io.html
  - https://github.com/google-deepmind/mujoco_warp/blob/main/mujoco_warp/_src/collision_driver.py
  - https://github.com/google-deepmind/mujoco/blob/main/src/engine/engine_collision_driver.c
  - https://github.com/google-deepmind/mujoco/blob/3.3.0/src/engine/engine_collision_driver.c
  - https://github.com/google-deepmind/mujoco/blob/3.3.0/src/engine/engine_util_solve.c
  - https://mujoco.readthedocs.io/en/latest/_sources/changelog.rst.txt
  - https://github.com/newton-physics/newton/blob/main/newton/_src/geometry/broad_phase_sap.py
  - https://newton-physics.github.io/newton/api/_generated/newton.geometry.BroadPhaseSAP.html
  - https://graphics.ewha.ac.kr/projects/details/gSaP/gSaP.pdf
  - https://arxiv.org/pdf/2112.06300
  - https://mathweb.ucsd.edu/~sbuss/ResearchWeb/EnhancedSweepPrune/SAP_paper_online.pdf
  - https://diglib.eg.org/bitstream/handle/10.2312/pgv20161177/001-010.pdf
  - https://www.cs.princeton.edu/courses/archive/spr01/cs598b/papers/cohen95.pdf
  - https://cdn.jsdelivr.net/npm/cannon@0.6.2/docs/files/src_collision_SAPBroadphase.js.html
  - https://genesis-world.readthedocs.io/en/v0.4.3/user_guide/advanced_topics/collision_contacts_forces.html
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#What MuJoCo's CPU Broad Phase Does Every Step|What MuJoCo's CPU Broad Phase Does Every Step]]
    - [[#The Fixed Direction in MuJoCo Warp and Newton|The Fixed Direction in MuJoCo Warp and Newton]]
    - [[#Six Scenes, Five Directions|Six Scenes, Five Directions]]
    - [[#A Per-World Direction Kernel in CUDA|A Per-World Direction Kernel in CUDA]]
    - [[#Plugging It Into a Batched SAP|Plugging It Into a Batched SAP]]
    - [[#When Most Spread Is Not Fewest Pairs|When Most Spread Is Not Fewest Pairs]]
    - [[#Changing the Direction Over Time|Changing the Direction Over Time]]
    - [[#What It Costs and What It Saves|What It Costs and What It Saves]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*[[Sweep and Prune Broad Phases on GPUs|Sweep and prune]] only rules out pairs that are far apart along its one sweep direction, so the direction decides how many false pairs reach the filter. Batched GPU simulators use one fixed direction for every world; MuJoCo's own CPU code fits a direction to the scene every step, and that costs one tiny reduction per world.*

- **The number that matters.** For a single cloud of objects, sweep candidates scale like $n^2 \bar r / \sigma_{\mathbf d}$, where $\sigma_{\mathbf d}$ is how spread out the object centres are along the sweep direction $\mathbf d$. Maximize the spread, minimize the candidates. The direction of most spread is the top eigenvector of the 3×3 covariance of the centres (PCA).
- **What CPU MuJoCo does.** Every step it builds a covariance-aligned frame from the geom centres and sweeps along the main axis. Up to 3.x it used a full Jacobi eigensolve (`mju_eig3`); 4.1.0 (Dec 1, 2026) changed this to a single-pass shifted covariance plus a few power iterations, and uses the plain world axes when the covariance is nearly diagonal ([main source](https://github.com/google-deepmind/mujoco/blob/main/src/engine/engine_collision_driver.c); [3.3.0 source](https://github.com/google-deepmind/mujoco/blob/3.3.0/src/engine/engine_collision_driver.c); [changelog](https://mujoco.readthedocs.io/en/latest/_sources/changelog.rst.txt)).
- **What GPU MuJoCo Warp and Newton do.** Both sweep every world along the constant `normalize(0.5935, 0.7790, 0.1235)`. Newton's source still says `# TODO: Choose an optimal direction`; MuJoCo Warp's 3.11 docs said `# TODO(team): direction`, and its current source keeps the constant without the TODO ([Newton](https://github.com/newton-physics/newton/blob/main/newton/_src/geometry/broad_phase_sap.py); [MJWarp 3.11](https://mujoco.readthedocs.io/en/3.11.0/_modules/mujoco_warp/_src/collision_driver.html); [MJWarp main](https://github.com/google-deepmind/mujoco_warp/blob/main/mujoco_warp/_src/collision_driver.py)).
- **Where the constant hurts.** It is 83° from vertical (its $z$ weight is 0.125), so tall things collapse: in this note's simulations a 3 m silo of 1,000 grains gives 94,403 candidates along it versus 20,004 along the fitted direction. Flat floors and tabletops are nearly as good either way.
- **Where PCA hurts.** Spread is not the same as separation. For shelving units in a row, PCA picks the row direction and gives 36,303 candidates where the fixed direction gives 20,053. Scoring a dozen candidate directions with a cheap histogram picked a direction within 1.3% of the best of 15 in every scene tried.
- **Late 2026.** No batched GPU simulator this note found picks a direction per world. The change is small: make the direction an array indexed by world, filled by one block reduction per world.

---

## ***The Problem***

---

*A batched simulator runs thousands of worlds at once and does a sweep and prune in each. One global direction has to serve every world, and the worlds that use SAP at all are exactly the big ones where a bad direction costs the most.*

In SAP, every object becomes an interval $[\mathbf d\cdot\mathbf c_i - r_i,\ \mathbf d\cdot\mathbf c_i + r_i]$ on a direction $\mathbf d$. After a sort, each object is compared with the objects whose intervals overlap its own; those candidates then go through a sphere, box or OBB filter ([[Sweep and Prune Broad Phases on GPUs]]). The final pair list does not depend on $\mathbf d$, because the filter is exact. The work does:

- **Candidates cost filter tests.** Each candidate is a binary search, two geom loads and an overlap test in MuJoCo Warp's count-scan-expand sweep ([source](https://mujoco.readthedocs.io/en/stable/_modules/mujoco_warp/_src/collision_driver.html)).
- **Candidates set the sweep's size.** The expand kernel runs a grid-stride loop until it has covered the scanned total, so more candidates mean more loop trips on the same launch.
- **Some engines cap things along the sweep axis.** Newton's `sort_axis_displacement_limit` clamps each shape's motion as projected on the sort axis, and its docs warn "Displacements beyond the cap may cause pairs to be missed" ([source](https://github.com/newton-physics/newton/blob/main/newton/_src/geometry/broad_phase_sap.py)). With that cap on, the direction also changes which fast pairs can slip through.

**Which worlds actually use SAP.** MuJoCo Warp's loader picks all-pairs (NxN) while fewer than 250,000 geom pairs survive static filtering, then `SAP_TILE` below 1,000 geoms, then `SAP_SEGMENTED` ([io.py, 3.10](https://mujoco.readthedocs.io/en/3.10.0/_modules/mujoco_warp/_src/io.html)). With every pair allowed, 250,000 pairs is about 708 geoms (from $n(n-1)/2 = 250{,}000$). So a single humanoid never reaches SAP; bins of parts, granular piles, cluttered rooms and many-robot scenes do. Those are the scenes with real 3D shape, where the direction matters.

**Why one constant cannot be right.** Worlds differ: one world's robot stands, another's has fallen over; a domain-randomized scene can be a tall stack in one world and spread out in the next. Within one world the best direction also moves over an episode. A fixed direction is the best choice only for the average scene its authors had in mind.

---

## ***Foundations***

---

*Projecting onto $\mathbf d$ turns 3D spread into a 1D spread $\sigma_{\mathbf d} = \sqrt{\mathbf d^\top C\,\mathbf d}$. For one cloud of objects, sweep candidates fall as $1/\sigma_{\mathbf d}$, so the best direction is the one with most variance: the first principal component.*

**Spread along a direction.** Let $C$ be the 3×3 covariance of the object centres. The variance of the projections $\mathbf d\cdot\mathbf c_i$ is

$$\sigma_{\mathbf d}^2 = \mathbf d^\top C\,\mathbf d .$$

In plain words: $C$ says how spread out the centres are along every direction at once, and $\mathbf d^\top C \mathbf d$ reads off the spread along $\mathbf d$. Over unit vectors this is largest at the eigenvector of $C$ with the largest eigenvalue $\lambda_1$, where it equals $\lambda_1$.

**Candidates versus spread.** Two intervals of half-width $r$ overlap when their centres are within $2r$ of each other along $\mathbf d$. If the projected centres are spread uniformly over a length $L$ (with $L \gg r$), that happens with probability about $4r/L$, so the candidate count over all $n(n-1)/2 \approx n^2/2$ pairs is

$$W \approx \frac{n^2}{2}\cdot\frac{4r}{L} = \frac{2n^2 r}{L} = \frac{n^2 r}{\sqrt 3\,\sigma_{\mathbf d}} \quad (\text{uniform},\ L = \sqrt{12}\,\sigma_{\mathbf d}).$$

For a Gaussian cloud the same reasoning gives $W \approx n^2 r / (\sqrt\pi\,\sigma_{\mathbf d})$ (this note's derivation: the difference of two centres has standard deviation $\sqrt 2\,\sigma_{\mathbf d}$). Either way: **candidates are proportional to $n^2 \bar r / \sigma_{\mathbf d}$**, so for a single cloud, maximizing $\sigma_{\mathbf d}$ minimizes candidates.

**Worked example (this note's numbers): a silo.** 1,000 grains of radius $r = 0.03$ m fill a cylinder 0.5 m across and 3 m tall.

| Direction | $\sigma_{\mathbf d}$ | Formula | Predicted $W$ | Simulated $W$ |
| --- | --- | --- | --- | --- |
| Vertical (top eigenvector) | $3/\sqrt{12} = 0.866$ m | uniform: $2 n^2 r / L$ | $2\cdot10^6\cdot0.03/3 = 20{,}000$ | 20,004 |
| MuJoCo Warp's fixed $\mathbf d$ | $\sqrt{0.0271} = 0.165$ m | Gaussian: $n^2 r/(\sqrt\pi\,\sigma)$ | $3\cdot10^4/(1.772\cdot0.165) \approx 103{,}000$ | 94,403 |

The variance along the fixed direction uses $C = \operatorname{diag}(0.0156, 0.0156, 0.75)$ (a disc of radius $R$ has $\operatorname{Var}x = R^2/4$; a 3 m uniform height has $\operatorname{Var}z = 9/12$) and $\mathbf d = (0.601, 0.789, 0.125)$: $0.0156\,(0.601^2 + 0.789^2) + 0.75\cdot0.125^2 = 0.0271$. The true count there is 706 pairs, so even the best direction sends about 28 candidates per real pair to the filter; the fixed one sends about 134.

**How fast it degrades with tilt.** Same silo, direction tilted away from vertical by $\theta$ (simulated):

```mermaid
xychart-beta
    title "Silo, 1,000 grains: sweep candidates vs tilt of the sweep direction from vertical"
    x-axis "tilt from vertical (degrees)" ["0", "15", "30", "45", "60", "75", "90"]
    y-axis "candidate pairs" 0 --> 130000
    line [19699, 20257, 22358, 26890, 37000, 63420, 127452]
```

The curve is flat near the optimum: 30° off costs 13%. That is why a rough direction is enough, and why a few power iterations beat an exact eigensolve here.

**Computing $C$ in one pass, safely.** The textbook one-pass form $\frac1n\sum x^2 - (\frac1n\sum x)^2$ cancels badly when coordinates are large compared with the spread, for example worlds laid out 100 m apart in FP32 ([[Numerics of Normalization and Softmax Kernels]] has the same issue for LayerNorm variance). The fix MuJoCo uses: subtract one sample point $\mathbf p_0$ from every centre before summing, so the sums see only local offsets ([main source](https://github.com/google-deepmind/mujoco/blob/main/src/engine/engine_collision_driver.c)). With $\mathbf s = \sum (\mathbf c_i - \mathbf p_0)$ and $S = \sum (\mathbf c_i - \mathbf p_0)(\mathbf c_i - \mathbf p_0)^\top$:

$$n\,C = S - \frac{\mathbf s\,\mathbf s^\top}{n}.$$

Nine running sums (three for $\mathbf s$, six for the symmetric $S$), one reduction.

**Power iteration.** Starting from a vector $\mathbf v$, repeating $\mathbf v \leftarrow C\mathbf v$ turns $\mathbf v$ toward the top eigenvector; the error shrinks by $\lambda_2/\lambda_1$ per step. When $\lambda_2 \approx \lambda_1$ it converges slowly, but then every direction in that plane has nearly the same spread, so a half-converged answer is just as good for SAP.

| Term | Meaning |
| --- | --- |
| $C$ | 3×3 covariance of object centres in one world |
| $\sigma_{\mathbf d}$ | Spread of the projected centres along $\mathbf d$ |
| $W$ | Sweep candidates: pairs whose intervals overlap on $\mathbf d$ |
| PCA direction | Top eigenvector of $C$: direction of most spread |
| Shifted covariance | Sums taken relative to one sample point, to avoid cancellation |
| Identity shortcut | Use the world axes when $C$ is nearly diagonal |

---

## ***How We Got Here***

---

*Picking the sweep axis from the data is old. CPU engines and research GPU codes do it every frame; the batched GPU simulators built for robot learning went back to a constant.*

| Year | Work | Direction choice |
| --- | --- | --- |
| 1995 | I-COLLIDE | Sweeps all three world axes with sorted endpoint lists; no choice needed ([paper](https://www.cs.princeton.edu/courses/archive/spr01/cs598b/papers/cohen95.pdf)) |
| 2009 | Tracy, Buss & Woods | Shows one-axis SAP's false overlaps grow super-linearly; their fix is subdividing space, not the axis ([paper](https://mathweb.ucsd.edu/~sbuss/ResearchWeb/EnhancedSweepPrune/SAP_paper_online.pdf)) |
| 2010 | gSaP (Liu, Harada, Lee, Kim) | "The best sweep direction is the one that allows projection to separate the data as much as possible": PCA, mean by a parallel scan, eigenvalues of the 3×3 by Jacobi; PCA took 3% of the time at 64K objects and sped things up "more than three times" over the $x$ axis; above 64K they compare the variance on $x$, $y$, $z$ instead ([paper](https://graphics.ewha.ac.kr/projects/details/gSaP/gSaP.pdf)) |
| 2010s | cannon.js 0.6 `SAPBroadphase.autoDetectAxis` | Sums $x$, $x^2$ for each axis in one loop and picks the largest variance; the user calls it ([source](https://cdn.jsdelivr.net/npm/cannon@0.6.2/docs/files/src_collision_SAPBroadphase.js.html)) |
| 2016 | Capannini & Larsson | Parallel CPU SAP that swaps its axis when partitions become unbalanced under clustering ([paper](https://diglib.eg.org/bitstream/handle/10.2312/pgv20161177/001-010.pdf)) |
| 2021-25 | Scalable CCD / STQ | Sweeps the axis with the largest variance of box centres, chosen per call ([arXiv 2112.06300](https://arxiv.org/pdf/2112.06300)) |
| to 3.x | MuJoCo CPU `mj_broadphase` | Covariance of non-world geom centres and flex vertices, `mju_eig3` (Jacobi, up to 500 iterations, eigenvalues sorted largest first), AAMMs in that frame, sweep frame axis 0 ([3.3.0](https://github.com/google-deepmind/mujoco/blob/3.3.0/src/engine/engine_collision_driver.c); [`mju_eig3`](https://github.com/google-deepmind/mujoco/blob/3.3.0/src/engine/engine_util_solve.c)) |
| 2025-26 | MuJoCo Warp, Newton | One constant direction for all worlds and all steps, marked TODO ([MJWarp 3.11](https://mujoco.readthedocs.io/en/3.11.0/_modules/mujoco_warp/_src/collision_driver.html); [Newton](https://github.com/newton-physics/newton/blob/main/newton/_src/geometry/broad_phase_sap.py)) |
| Dec 2026 | MuJoCo 4.1.0 CPU | "radix-sort broadphase with single-pass projection frame": shifted one-pass covariance, power iteration, identity shortcut ([changelog](https://mujoco.readthedocs.io/en/latest/_sources/changelog.rst.txt); [main source](https://github.com/google-deepmind/mujoco/blob/main/src/engine/engine_collision_driver.c)) |
| — | Genesis | Fixed $x$ axis, "a single axis (currently X)", insertion sort warm-started from the last frame ([docs](https://genesis-world.readthedocs.io/en/v0.4.3/user_guide/advanced_topics/collision_contacts_forces.html)) |

A plausible reason for the GPU constant (this note's reading): batched simulators first targeted many small worlds, where a world rarely reaches SAP and per-world statistics looked like overhead; a skewed constant avoids the worst case of objects sharing one world coordinate, and nothing has to be stored per world.

---

## ***How It Works***

---

*The method is four steps per world: nine sums, a 3×3 matrix, a few multiply-and-normalize steps, and one vector written out. The interesting parts are where it goes wrong and how it interacts with state kept across steps.*

### What MuJoCo's CPU Broad Phase Does Every Step

From `makeSAPFrame` in MuJoCo's current source ([main](https://github.com/google-deepmind/mujoco/blob/main/src/engine/engine_collision_driver.c)):

1. **Gather points.** Centres of collidable geoms that are not on the world body, plus flex vertices not on the world body. World-body geoms (floors, static scenery) are left out, because their positions say nothing about where the moving objects are.
2. **Shifted one-pass sums.** The first point is the shift origin $\mathbf p_0$; every later point adds its offset and the six products to running sums (`addShiftedCov`).
3. **Centred covariance.** $C = S - \mathbf s\,\mathbf s^\top / n$, with diagonal entries clamped at 0 against rounding.
4. **Identity shortcut.** If the largest off-diagonal entry is at most $0.1\times$ the largest diagonal entry, or the matrix is near zero, keep the world axes and sweep the world axis with the most variance. The code's comment: "SAP is exact in any frame, a rough one prunes as well." Axis-aligned boxes are also cheaper to build.
5. **Normalize** $C$ by its trace, so the eigenvalues lie in $[0, 1]$ and repeated multiplication cannot overflow.
6. **Main axis.** Start from $C\mathbf e_a$, where $a$ is the world axis with most variance, and do 3 power iterations; if the result is degenerate or not finite, fall back to the world frame.
7. **Second and third axes.** Deflate, $D = C - \lambda_0 \mathbf e_0 \mathbf e_0^\top$, do 2 power iterations on $D$ from a vector orthogonal to $\mathbf e_0$, re-orthogonalize, and set $\mathbf e_2 = \mathbf e_0 \times \mathbf e_1$.
8. **Use the frame.** Every body's axis-aligned min/max box (AAMM) is built in this frame, the sweep runs on $\mathbf e_0$, and the other two frame axes do the box-overlap filtering.

Step 8 is a second benefit beyond the sweep: the filter boxes are aligned with the scene, so for a diagonal row of objects they are tighter than world-axis boxes. Before 4.1.0 the same frame came from a full Jacobi eigensolve of the averaged covariance ([3.3.0](https://github.com/google-deepmind/mujoco/blob/3.3.0/src/engine/engine_collision_driver.c)); the newer code keeps the idea and drops the cost.

### The Fixed Direction in MuJoCo Warp and Newton

```python
# MuJoCo Warp, sap_broadphase (current source)
# Random fixed direction.
direction = wp.normalize(wp.vec3(0.5935, 0.7790, 0.1235))
```

([MJWarp main](https://github.com/google-deepmind/mujoco_warp/blob/main/mujoco_warp/_src/collision_driver.py); Newton has the same vector under `# TODO: Choose an optimal direction` ([Newton](https://github.com/newton-physics/newton/blob/main/newton/_src/geometry/broad_phase_sap.py)).)

- **Normalized**, it is $(0.601, 0.789, 0.125)$: 53° from $x$, 38° from $y$, 83° from $z$.
- **MuJoCo Warp's intervals** come from bounding spheres: `center = wp.dot(direction_in, xpos)` and `radius = rbound + max(margin, pair margin)`; planes get `rbound = MJ_MAXVAL` and so overlap everything ([source](https://mujoco.readthedocs.io/en/stable/_modules/mujoco_warp/_src/collision_driver.html)).
- **Newton's intervals** come from AABBs: `radius = wp.dot(wp.abs(direction), half_size)` and `center = wp.dot(direction, 0.5 * (lower + upper))`, so a box's interval is the exact shadow of its AABB on $\mathbf d$ ([source](https://github.com/newton-physics/newton/blob/main/newton/_src/geometry/broad_phase_sap.py)).
- **What the skew buys.** No common layout puts many objects at the same value of $0.601x + 0.789y + 0.125z$, so the constant avoids the disasters of a pure world axis (Genesis's $x$ axis collapses for a row of robots along $y$).
- **What it costs.** Its small $z$ weight means vertical extent is squashed by a factor of 8: a 1.7 m standing figure spans about 0.21 m on the sweep. Stacks, towers, silos and upright robots lose most of their separation.

### Six Scenes, Five Directions

This note's simulation: spheres of equal radius, candidates counted exactly with a sort and binary search, true pairs counted by brute force. "Best world axis" is the world axis with largest variance; "PCA" is the exact top eigenvector.

| Scene | $n$ | True pairs | Fixed $\mathbf d$ | $x$ axis | Best world axis | PCA |
| --- | --- | --- | --- | --- | --- | --- |
| Upright figure: 20 spheres ($r$ 0.08 m) in a 1.6 m column | 20 | 6 | 113 | 110 | 19 | 19 |
| Tower of 30 boxes ($r$ 0.12 m) | 30 | 29 | 226 | 435 | 29 | 29 |
| Flat floor 20×20 m, $r$ 0.1 m | 1,000 | 105 | 9,634 | 9,918 | 9,918 | 9,126 |
| Bin 0.6×0.4×0.4 m, $r$ 0.02 m | 1,000 | 1,270 | 75,171 | 64,185 | 64,185 | 63,988 |
| Silo 0.5 m wide, 3 m tall, $r$ 0.03 m | 1,000 | 706 | 94,403 | 123,770 | 20,004 | 20,039 |
| Five shelving units in a row along $y$, 4 levels, $r$ 0.04 m | 1,000 | 790 | 20,053 | 75,785 | 36,274 | 36,303 |

Reading the table:

- **Tall scenes** are where the constant loses: 6× more candidates than PCA in the upright figure, almost 8× in the tower, 4.7× in the silo.
- **Flat scenes** barely care: the floor and the bin differ by about 6% to 17%.
- **The first two rows would use NxN in MuJoCo Warp anyway** (far under 250,000 pairs). They show the geometry; the last four rows are the sizes that reach SAP.
- **The shelves row is a warning**, covered [[#When Most Spread Is Not Fewest Pairs|below]].

### A Per-World Direction Kernel in CUDA

One block per world computes the nine sums, then one thread turns them into a direction (this note's code, written to mirror MuJoCo's CPU steps):

```cuda
#include <cub/block/block_reduce.cuh>

template <int BLOCK>
__global__ void world_sweep_dir(const float3* xpos, int ngeom,
                                const unsigned char* counted,  // 1 = moving geom, 0 = plane/static
                                const int* first, const int* ncounted,
                                float3* dir) {
  using BR = cub::BlockReduce<float, BLOCK>;
  __shared__ typename BR::TempStorage tmp;
  const int w = blockIdx.x;
  const float3* p = xpos + (size_t)w * ngeom;               // this world's geom centres
  const float3 o = p[first[w]];                             // shift origin: one counted geom

  float s[9] = {};                                          // sum d, then sum d*d^T (6 entries)
  for (int g = threadIdx.x; g < ngeom; g += BLOCK) {
    if (!counted[g]) continue;
    float x = p[g].x - o.x, y = p[g].y - o.y, z = p[g].z - o.z;
    s[0] += x;   s[1] += y;   s[2] += z;
    s[3] += x*x; s[4] += x*y; s[5] += x*z;
    s[6] += y*y; s[7] += y*z; s[8] += z*z;
  }
  for (int k = 0; k < 9; ++k) {                             // block sums, fixed order
    float t = BR(tmp).Sum(s[k]);
    __syncthreads();                                        // tmp is reused next round
    if (threadIdx.x == 0) s[k] = t;
  }
  if (threadIdx.x != 0) return;

  const float inv = 1.f / ncounted[w];
  float C[6] = { s[3] - s[0]*s[0]*inv, s[4] - s[0]*s[1]*inv, s[5] - s[0]*s[2]*inv,
                 s[6] - s[1]*s[1]*inv, s[7] - s[1]*s[2]*inv, s[8] - s[2]*s[2]*inv };
  const int a = (C[0] >= C[3] && C[0] >= C[5]) ? 0 : (C[3] >= C[5] ? 1 : 2);
  const float tr = C[0] + C[3] + C[5];
  if (!(tr > 1e-12f)) { dir[w] = make_float3(a == 0, a == 1, a == 2); return; }
  for (int k = 0; k < 6; ++k) C[k] /= tr;                   // eigenvalues now in [0, 1]

  float3 v = a == 0 ? make_float3(C[0], C[1], C[2])         // v = C e_a
           : a == 1 ? make_float3(C[1], C[3], C[4])
                    : make_float3(C[2], C[4], C[5]);
  for (int it = 0; it < 3; ++it)                            // power iteration v <- C v
    v = make_float3(C[0]*v.x + C[1]*v.y + C[2]*v.z,
                    C[1]*v.x + C[3]*v.y + C[4]*v.z,
                    C[2]*v.x + C[4]*v.y + C[5]*v.z);
  const float len = sqrtf(v.x*v.x + v.y*v.y + v.z*v.z);
  dir[w] = len > 1e-20f ? make_float3(v.x/len, v.y/len, v.z/len)
                        : make_float3(a == 0, a == 1, a == 2);
}
```

Line by line:

- **`one block per world`**: launched as `world_sweep_dir<256><<<nworld, 256>>>`. A world of 1,000 geoms gives each thread about 4 geoms; see [[Parallel Reduction and Scan]] and [[Segmented Reductions and Sorts on GPUs]] for other ways to split many small reductions.
- **`counted`**: planes and other world-static geoms are skipped, as in MuJoCo's CPU code; a plane's centre is an arbitrary point and its interval covers everything anyway.
- **`o = p[first[w]]`**: the shift origin, so the sums hold offsets of metres, not hundreds of metres, and FP32 does not cancel.
- **The strided loop**: each thread keeps nine private sums in registers.
- **`BR(tmp).Sum`**: CUB's block reduction; the result is valid in thread 0 only. The `__syncthreads()` is needed because the same shared scratch is reused for the next of the nine sums. (Nine separate reductions keep the code short; one reduction over a nine-float struct would sync less.)
- **`C[6]`**: the centred covariance times $n$; the factor $n$ does not change eigenvectors.
- **`a`**: the world axis with most variance; used as the power-iteration start and as the fallback.
- **`tr` and the division**: trace normalization, as in MuJoCo, so three multiplications cannot overflow and the threshold `1e-20f` means the same thing in every scene.
- **Three iterations of `v <- C v`**: enough in practice because the candidate count is flat near the optimum (the tilt chart above).
- **`dir[w]`**: one `float3` per world, read later by the projection kernel.

MuJoCo's identity shortcut is left out on purpose: it is a branch on a floating-point comparison, and if the sums differ in their last bits between runs, the branch can flip and the frame with it ([[Deterministic Control Flow from Floating-Point Reductions]]). The block reduction's order is fixed by the code, so on one GPU with one block size the direction is the same every run ([[Reproducible Floating-Point Summation]]).

### Plugging It Into a Batched SAP

```mermaid
flowchart LR
    A["Positions after integration<br/>xpos[world][geom]"] --> B["world_sweep_dir<br/>1 block / world: 9 sums,<br/>3 power iterations"]
    B --> C["dir[world]"]
    A --> D["Project<br/>lo = dir[w]·c - r, hi = dir[w]·c + r"]
    C --> D
    D --> E["Per-world sort<br/>(tile or segmented)"]
    E --> F["Count, scan, expand,<br/>filter → pairs"]
```

What changes in a MuJoCo Warp-style pipeline (this note's sketch):

- **The direction becomes an array.** `direction_in: wp.vec3` becomes `direction_in: wp.array(dtype=wp.vec3)`, read as `direction_in[worldid]` in `sap_project`.
- **Speculative widening follows it.** MuJoCo Warp widens intervals by `dproj = wp.dot(direction_in, geom_dx_in[worldid, geomid])` ([source](https://mujoco.readthedocs.io/en/stable/_modules/mujoco_warp/_src/collision_driver.html)); that dot product must use the same per-world vector ([[Speculative Contacts and Contact Margins on GPUs]]).
- **The sort does not change.** Sort keys are still per-world projections; `SAP_TILE` still sorts one world per block and `SAP_SEGMENTED` still uses `worldid * ngeom` segment bounds ([[Sweep and Prune Broad Phases on GPUs]]).
- **Tile mode can fuse it.** In tile mode one block already owns one world, so the nine sums can be taken in the same kernel that projects and sorts, before the keys are written; there is no extra pass over global memory ([[Kernel Fusion]]).
- **Shared shapes need care.** Newton keeps shapes that belong to every world (`world == -1`, such as a ground plane) in a separate segment ([source](https://github.com/newton-physics/newton/blob/main/newton/_src/geometry/broad_phase_sap.py)). With per-world directions, a shared shape has a different interval in every world; it has to be projected per world or handled outside the sweep, as MuJoCo's CPU code does for world-body geoms.
- **It stays graph-capturable.** The direction never goes back to the host, so the step can still be captured in a [[CUDA Graphs|CUDA graph]].

### When Most Spread Is Not Fewest Pairs

*The $1/\sigma$ rule assumes one cloud. With clusters, the direction of most spread can be the direction that separates clusters from each other while piling up the objects inside each cluster.*

In the shelves scene, five shelving units sit 1.5 m apart along $y$. That gap dominates the variance, so PCA picks $y$. But inside each unit the 200 objects lie along $x$ (1 m) on 4 levels ($z$), and along $y$ they span only 0.4 m. PCA separates units that the sweep would have separated cheaply anyway, and crowds each unit. The fixed direction mixes $x$, $y$ and $z$ and wins: 20,053 candidates against 36,303.

What actually predicts candidates is the distribution of projected **differences** between centres, not the variance. A cheap way to measure it (this note's method):

1. Take $K$ directions: the three world axes, the six face diagonals, the four body diagonals, the current direction and the PCA direction ($K = 15$).
2. For each, bin the projected centres into a histogram with bin width $2\bar r$.
3. Score each direction by $\sum_b \binom{h_b}{2} + \sum_b h_b h_{b+1}$: pairs in the same bin or in neighbouring bins, which approximates interval overlaps.
4. Sweep along the lowest score.

| Scene | Picked by histogram | Best of the 15 | PCA | Fixed |
| --- | --- | --- | --- | --- |
| Flat floor | 9,126 | 9,126 | 9,126 | 9,634 |
| Bin | 63,988 | 63,988 | 63,988 | 75,171 |
| Silo | 20,004 | 20,004 | 20,039 | 94,403 |
| Shelves | 16,858 | 16,653 | 36,303 | 20,053 |

On a GPU this is $K$ shared-memory histograms per world (one block per world, $K\cdot n$ projections and shared-memory atomics), comparable to one small sort, so it suits being run every few steps rather than every step (this note's estimate; untested on a GPU).

### Changing the Direction Over Time

| Broad phase style | Effect of a new direction each step | Suggestion |
| --- | --- | --- |
| Full re-sort every step (MuJoCo Warp, Newton, gSaP) | None: no order is kept | Recompute every step; the cost is one small reduction |
| Insertion sort warm-started from last frame (Genesis, classic CPU SAP) | Destroys the nearly-sorted order, so that step's sort is a cold sort | Recompute every $k$ steps, or switch only when the new score beats the old by a margin (hysteresis) |
| Incremental SAP with found and lost pairs (PhysX GPU) | Old endpoint lists are on the old direction; a switch means a rebuild | Same as above; [[Incremental GPU Broad Phases with Found and Lost Pairs]] |
| Capped displacement along the sort axis (Newton option) | Which fast pairs can be missed changes with the direction | Keep the cap off, or pick the cap with the worst direction in mind |

Two more effects of switching:

- **Output order changes.** The final pair set does not depend on $\mathbf d$, but the order pairs are appended in does, and so does which pairs are dropped if a buffer overflows. Sorting the pairs afterwards (MuJoCo Warp's `sort_contacts` flag) restores a canonical order ([[Deterministic and Batch-Invariant Kernels]]).
- **A direction that jumps can oscillate.** Two nearly equal eigenvalues make the top eigenvector swing between steps. The candidate count barely changes (that is what equal eigenvalues mean), but warm-started schemes pay for every swing; hysteresis fixes it.

### What It Costs and What It Saves

**Worked example (this note's estimates): 1,024 silo worlds on an H100 SXM.** 1,024 worlds × 1,000 geoms.

| Item | Calculation | Result |
| --- | --- | --- |
| Extra memory read for the sums (separate kernel) | $1{,}024{,}000 \times 12$ B $= 12.3$ MB at 3.35 TB/s | ≈ 4 µs, plus a launch |
| Extra read if fused into the tile-sort kernel | xpos is already being read | ≈ 0 |
| Fewer candidates per world | $94{,}403 - 20{,}004$ | 74,399 |
| Fewer candidates per step | $74{,}399 \times 1{,}024$ | ≈ 76 million |
| Time saved at an assumed $10^{10}$ to $10^{11}$ candidate tests per second | $7.6\times10^7 / 10^{10}$ to $/10^{11}$ | ≈ 7.6 ms to 0.76 ms per step |

The cost grows with $n$ (one pass over the centres), while the saving grows with $n^2$ (candidates). So for any world big enough to reach SAP, a per-world direction is cheap insurance; for small worlds the simulator is on NxN and the question does not arise. The tests-per-second range is assumed, not measured: each candidate costs a binary search over the world's scan plus two geom loads and a filter.

---

## ***Where It Is Now***

---

*As of December 2026, CPU MuJoCo fits a sweep frame to the scene every step, while the batched GPU simulators sweep every world along one constant direction. This note found no batched GPU engine that chooses a direction per world.*

- **MuJoCo CPU (4.1.0, Dec 1, 2026; 4.2.0, Dec 16, 2026).** "Radix-sort broadphase with single-pass projection frame" in 4.1.0; the source's `makeSAPFrame` does the shifted covariance, identity shortcut and power iterations described above, and SAP endpoints use a "stable 4-pass 8-bit LSD radix sort" from 96 endpoints up ([changelog](https://mujoco.readthedocs.io/en/latest/_sources/changelog.rst.txt); [main source](https://github.com/google-deepmind/mujoco/blob/main/src/engine/engine_collision_driver.c), read Dec 19, 2026).
- **MuJoCo Warp (stable docs and main, read Dec 19, 2026).** Constant direction, comment "Random fixed direction."; the 3.11 docs carried `# TODO(team): direction` above the same constant ([stable](https://mujoco.readthedocs.io/en/stable/_modules/mujoco_warp/_src/collision_driver.html); [3.11](https://mujoco.readthedocs.io/en/3.11.0/_modules/mujoco_warp/_src/collision_driver.html); [main](https://github.com/google-deepmind/mujoco_warp/blob/main/mujoco_warp/_src/collision_driver.py)).
- **Newton (main, read Dec 19, 2026).** Same constant with `# TODO: Choose an optimal direction`; AABB intervals; sort modes `"segmented"`, `"tile"` and `"auto"` (tile for worlds of up to 512 shapes, in five fixed tile sizes); an optional sort-axis displacement cap ([source](https://github.com/newton-physics/newton/blob/main/newton/_src/geometry/broad_phase_sap.py)). The API page describes "a fixed axis" ([API](https://newton-physics.github.io/newton/api/_generated/newton.geometry.BroadPhaseSAP.html)).
- **Genesis (0.4.3 docs).** Fixed $x$ axis, warm-started insertion sort, up to 4,096 broad-phase pairs per environment by default ([docs](https://genesis-world.readthedocs.io/en/v0.4.3/user_guide/advanced_topics/collision_contacts_forces.html)).
- **Research codes.** STQ picks the largest-variance axis per call ([arXiv 2112.06300](https://arxiv.org/pdf/2112.06300)); gSaP's PCA remains the reference for a GPU PCA sweep direction ([paper](https://graphics.ewha.ac.kr/projects/details/gSaP/gSaP.pdf)).

---

## ***Trade-offs & Open Problems***

---

*Per-world PCA is cheap and wins big on tall scenes, but variance is only a proxy, and switching directions fights any state kept across steps.*

| Choice | Cost per step | Good for | Bad for |
| --- | --- | --- | --- |
| Fixed skewed constant (MJWarp, Newton) | None | Flat scenes; no state; identical behaviour everywhere | Tall scenes: stacks, silos, standing robots |
| Fixed world axis (Genesis) | None | Scenes spread along that axis | Rows along another axis; flat in that axis |
| Largest-variance world axis (STQ, cannon.js) | 6 sums per world | Axis-aligned layouts | Diagonal layouts; clusters |
| PCA per world (gSaP; MuJoCo CPU) | 9 sums + 3×3 work per world | Single clouds of any orientation; also aligns filter boxes (MuJoCo) | Clustered scenes (shelves) |
| Histogram score over $K$ directions | $K$ small histograms per world | Clusters and mixed layouts | Cost $K\times$ higher; run every few steps |
| Subdivided SAP (gSaP columns, Tracy et al.) | Cell assignment, duplicates at walls | Large dense scenes, where no single direction is enough | Tuning; duplicates |

**Open problems.**

- **No shipped batched GPU engine does it.** MuJoCo Warp and Newton keep the constant; a per-world direction is a small change, but this note found no measurement of it on real batched workloads.
- **Better scores than variance.** The histogram score handled the shelves case in this note's tests; whether it holds for real cluttered scenes, and how often to recompute it, is open.
- **Two or three axes.** MuJoCo's CPU code also filters on the other two frame axes; GPU sweeps filter with spheres, AABBs or OBBs in world coordinates. Aligning those filter boxes with the per-world frame is a second, untested gain.
- **One direction is not enough for big dense worlds.** Past a few thousand objects per world the $n^{5/3}$ leak of any single direction returns, and spatial subdivision or a [[GPU Tree Construction - LBVH, Radix Trees and Octrees|BVH]] (planned) wins ([[Sweep and Prune Broad Phases on GPUs]]).
- **Determinism across GPUs.** A fixed reduction order gives the same direction on one GPU model; across architectures or block sizes it may differ in the last bits, which changes candidate order but not the final pair set.

---

## ***Resources***

---

*The code is the main source here: MuJoCo's CPU `makeSAPFrame` for the method, MuJoCo Warp and Newton for the batched form that does not use it, and gSaP for the original GPU PCA argument.*

**Code**

- MuJoCo CPU broad phase: current ([engine_collision_driver.c, main](https://github.com/google-deepmind/mujoco/blob/main/src/engine/engine_collision_driver.c)) and before 4.1 ([3.3.0](https://github.com/google-deepmind/mujoco/blob/3.3.0/src/engine/engine_collision_driver.c)); `mju_eig3` ([engine_util_solve.c, 3.3.0](https://github.com/google-deepmind/mujoco/blob/3.3.0/src/engine/engine_util_solve.c)); changelog ([latest](https://mujoco.readthedocs.io/en/latest/_sources/changelog.rst.txt)).
- MuJoCo Warp `collision_driver` ([stable docs](https://mujoco.readthedocs.io/en/stable/_modules/mujoco_warp/_src/collision_driver.html); [3.11 docs](https://mujoco.readthedocs.io/en/3.11.0/_modules/mujoco_warp/_src/collision_driver.html); [GitHub main](https://github.com/google-deepmind/mujoco_warp/blob/main/mujoco_warp/_src/collision_driver.py)) and broad-phase selection ([io.py 3.10](https://mujoco.readthedocs.io/en/3.10.0/_modules/mujoco_warp/_src/io.html)).
- Newton `broad_phase_sap.py` ([GitHub main](https://github.com/newton-physics/newton/blob/main/newton/_src/geometry/broad_phase_sap.py)) and `BroadPhaseSAP` ([API](https://newton-physics.github.io/newton/api/_generated/newton.geometry.BroadPhaseSAP.html)).
- cannon.js `SAPBroadphase.autoDetectAxis` ([source](https://cdn.jsdelivr.net/npm/cannon@0.6.2/docs/files/src_collision_SAPBroadphase.js.html)).
- Genesis rigid collision docs ([0.4.3](https://genesis-world.readthedocs.io/en/v0.4.3/user_guide/advanced_topics/collision_contacts_forces.html)).

**Papers**

- Liu, Harada, Lee, Kim, "Real-time Collision Culling of a Million Bodies on Graphics Processing Units", SIGGRAPH Asia 2010 ([PDF](https://graphics.ewha.ac.kr/projects/details/gSaP/gSaP.pdf)).
- Belgrod et al., "Time of Impact Dataset for Continuous Collision Detection and a Scalable Conservative Algorithm" (STQ) ([arXiv 2112.06300](https://arxiv.org/pdf/2112.06300)).
- Tracy, Buss, Woods, "Efficient Large-Scale Sweep and Prune Methods with AABB Insertion and Removal", 2009 ([PDF](https://mathweb.ucsd.edu/~sbuss/ResearchWeb/EnhancedSweepPrune/SAP_paper_online.pdf)).
- Capannini, Larsson, "Adaptive Collision Culling for Large-Scale Simulations by a Parallel Sweep and Prune Algorithm", EGPGV 2016 ([PDF](https://diglib.eg.org/bitstream/handle/10.2312/pgv20161177/001-010.pdf)).
- Cohen, Lin, Manocha, Ponamgi, "I-COLLIDE", I3D 1995 ([PDF](https://www.cs.princeton.edu/courses/archive/spr01/cs598b/papers/cohen95.pdf)).

**This note's own work.** The six-scene and tilt numbers come from a short NumPy simulation (spheres of equal radius, exact candidate counts by sort and binary search, brute-force true pairs, seeded random layouts). The candidate formulas, the CUDA kernel, the histogram score and the H100 cost estimate are this note's, not from a source.

---

## ***Related Notes***

---

*The broad-phase note this one extends, the reductions it is built from, and the collision notes that consume its pairs.*

- [[Sweep and Prune Broad Phases on GPUs]] — The full SAP pipeline this note's direction feeds.
- [[Parallel Reduction and Scan]] — Block reductions for the nine sums.
- [[Segmented Reductions and Sorts on GPUs]] — Many small per-world reductions and sorts.
- [[Batched Eigenvalue and SVD Solvers on GPUs]] — Jacobi and other eigensolvers when an exact frame is wanted.
- [[Numerics of Normalization and Softmax Kernels]] — The same one-pass variance cancellation problem.
- [[Reproducible Floating-Point Summation]] — Getting the same direction every run.
- [[Deterministic Control Flow from Floating-Point Reductions]] — Why a threshold on the covariance can flip between runs.
- [[Deterministic and Batch-Invariant Kernels]] — Canonical pair order after the sweep.
- [[Speculative Contacts and Contact Margins on GPUs]] — Intervals widened along the sweep direction.
- [[Batched Continuous Collision Detection on GPUs]] — Swept boxes that make long intervals.
- [[Kernel Fusion]] — Folding the sums into the tile-sort kernel.
- [[CUDA Graphs]] — Keeping the step on the device.
- [[Incremental GPU Broad Phases with Found and Lost Pairs]] — Broad phases with state across steps (PhysX eGPU).
- [[GPU Tree Construction - LBVH, Radix Trees and Octrees]] — Planned: the BVH alternative for big dense worlds.
- [[Contact Filtering on GPUs]] — Keeping worlds apart by index, sort key or tree root.
- [[Biclique Covers and Bit-Mask Compilation]] — Why 32-bit masks cannot keep more than 32 worlds apart.
- [[Changing Contact Filters While a Simulation Runs]] — Giving each world its own temporary rule.
