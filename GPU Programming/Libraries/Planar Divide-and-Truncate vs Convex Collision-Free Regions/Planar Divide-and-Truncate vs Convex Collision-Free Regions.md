---
tags:
  - gpu-programming
  - libraries
  - physics-simulation
  - collision-detection
  - penetration-free
  - cloth-simulation
  - vertex-block-descent
  - xpbd
  - convex-projection
aliases:
  - Planar-DAT vs CCFR
  - DAT vs CCFR
  - Division Planes vs Convex Feasible Regions
status: complete
sources:
  - https://arxiv.org/html/2604.15513
  - https://arxiv.org/pdf/2604.15513
  - https://arxiv.org/pdf/2607.26901
  - https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf
  - https://github.com/newton-physics/newton/pull/4180
  - https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/particle_vbd_kernels.py
  - https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py
  - https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/solver_vbd.py
  - https://newton-physics.github.io/newton/latest/api/_generated/newton.solvers.SolverVBD.html
  - https://portal.mardi4nfdi.de/wiki/Item:Q874996
created: 2026-12-20
updated: 2026-12-20
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Why a Ball Damps and Deadlocks|Why a Ball Damps and Deadlocks]]
    - [[#A Plane Per Pair Gives a Polytope Per Vertex|A Plane Per Pair Gives a Polytope Per Vertex]]
    - [[#Truncate Along the Ray or Project onto the Region|Truncate Along the Ray or Project onto the Region]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Plane Placement - Approach Speed vs Inverse Mass|Plane Placement: Approach Speed vs Inverse Mass]]
    - [[#Bringing the Move Inside|Bringing the Move Inside]]
    - [[#What Happens Beyond the Query Radius|What Happens Beyond the Query Radius]]
    - [[#Three Worked Examples|Three Worked Examples]]
    - [[#GPU Cost Per Pair - DAT|GPU Cost Per Pair: DAT]]
    - [[#GPU Cost Per Vertex - CCFR|GPU Cost Per Vertex: CCFR]]
    - [[#Same-Scene Comparison - What Exists|Same-Scene Comparison: What Exists]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Planar Divide-and-Truncate (DAT) and Convex Collision-Free Regions (CCFR) both replace OGC's per-vertex ball with a per-vertex polytope cut out by one plane per close pair. They differ in where each plane sits, in how a move that leaves the polytope is brought back, and in where they run: DAT scales the move along its own ray on a GPU, CCFR projects it orthogonally on a CPU.*

- **Shared idea.** For each close vertex-triangle or edge-edge pair, put a plane between the two and let each side move only on its own side. A vertex's allowed region is the intersection of its half-spaces, which is convex ([DAT](https://arxiv.org/html/2604.15513); [CCFR](https://arxiv.org/pdf/2607.26901)). This keeps sliding and separating motion that a ball would cut ([[Per-Vertex Displacement Bounds Instead of Global CCD]]).
- **Plane placement.** DAT gives each side room in proportion to how fast it approaches the other (Newton clamps each side to at least 5% of the gap). CCFR gives each side room in proportion to its inverse mass, independent of the motion ([Newton source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py); [CCFR, Eq. 2](https://arxiv.org/pdf/2607.26901)).
- **Bringing the move inside.** DAT shortens the move to $\gamma_r$ times the first plane crossing, keeping its direction. CCFR projects the proposed position onto the polytope with Plesník's finite method, which keeps the part of the move along the planes ([Plesník 2007](https://portal.mardi4nfdi.de/wiki/Item:Q874996)).
- **GPU cost.** DAT runs one thread per contact pair with an `atomic_min` per vertex, about 13% of a cloth frame; projection with Dykstra's method matched its convergence per iteration at about 50x the time ([DAT, Figs. 5 and 16](https://arxiv.org/html/2604.15513)). CCFR is a per-vertex, variable-length loop with no published GPU version.
- **Where it is now (Dec 2026).** DAT ships in NVIDIA Newton's `SolverVBD` for soft self-contact and opt-in rigid-soft contact; CCFR is a July 2026 arXiv paper with CPU timings only. No paper runs the two on the same scenes.

## ***The Problem***
---
*OGC's ball bound is safe and cheap, but it limits motion in every direction, so it slows sliding and can freeze layers in dense contact. Both methods ask how to keep the safety while giving back the motion that cannot cause a collision.*

- **The ball.** OGC lets vertex $v$ move at most $b_v = 0.45\, d_{\min}$ from its position at the last detection, where $d_{\min}$ is the smallest of three nearby distances ([OGC, Eq. 21](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf); [[Per-Vertex Displacement Bounds Instead of Global CCD]]).
- **Damping.** The ball "treat[s] all directions equally", so moves are cut "even when primitives are separating or sliding past each other"; a released twisted cloth cannot expand freely ([DAT, Fig. 10](https://arxiv.org/html/2604.15513)).
- **Deadlock.** When primitives are very close, the radius shrinks toward zero in every direction, and layers of an unrolling cloth stop sliding ([DAT, Fig. 12](https://arxiv.org/html/2604.15513)). CCFR makes the same point about OGC: the motion "can be overly restricted when the closest constraint is orthogonal to the intended direction" ([CCFR, Sec. 3.2](https://arxiv.org/pdf/2607.26901)).
- **The global alternative is worse.** A CCD-limited step for the whole mesh lets one pair stall every vertex ([[Collision-Free Line Searches in GPU IPC]]); DAT measures 265x more preserved displacement than a global CCD step on its benchmark ([DAT, Table 2](https://arxiv.org/html/2604.15513)).

## ***Foundations***
---
*Three ideas carry the whole comparison: a ball bounds distance and ignores direction; a set of planes bounds only the direction toward each neighbor; and there are two ways to bring a move back inside a set of planes, which give different results.*

### Why a Ball Damps and Deadlocks

Take a vertex at height $h$ above a floor, moving by $\Delta x = (\Delta x_\parallel, \Delta x_\perp)$ along and toward the floor. A ball of radius $b = \gamma h$ allows the whole move only if

$$\sqrt{\Delta x_\parallel^2 + \Delta x_\perp^2} \le \gamma h$$

In plain words: the sliding part $\Delta x_\parallel$ counts against the budget even though it never brings the vertex closer. As $h \to 0$ the budget goes to zero for every direction, which is the deadlock. A plane through the gap instead tests only $\Delta x_\perp$, so pure sliding passes untouched at any height.

### A Plane Per Pair Gives a Polytope Per Vertex

For a pair with closest points $x_A$ and $x_B$, unit normal $n = (x_A - x_B)/\lVert x_A - x_B \rVert$ and gap $g = \lVert x_A - x_B \rVert$, choose a plane at distance $s\,g$ from $A$ toward $B$, $0 < s < 1$. $A$ must stay on its side:

$$n \cdot x_A' \;\ge\; n \cdot x_A - s\,g$$

and $B$ on the other side. Every pair gives each of its vertices one such half-space, so vertex $v$'s allowed region is

$$\mathcal{K}_v = \{\, x : n_i \cdot x \ge c_i \ \text{ for every pair } i \text{ that involves } v \,\}$$

an intersection of half-spaces, hence convex. Both papers argue safety the same way: if every vertex of a triangle or edge stays in its half-space, the whole primitive does, because points of a primitive are fixed convex combinations of its vertices ([DAT, Theorems 3.1 and 3.2](https://arxiv.org/html/2604.15513)). The two sides of a plane can never meet, so the pair cannot collide along straight paths. DAT proves this; CCFR argues it from the construction without a stated theorem ([CCFR, Eq. 3](https://arxiv.org/pdf/2607.26901)).

### Truncate Along the Ray or Project onto the Region

Given a proposed position $x + \Delta x$ outside $\mathcal{K}_v$:

| Operation | Result | Keeps direction? | Cost |
|---|---|---|---|
| Ray truncation (DAT) | $x + t\,\Delta x$ with $t$ the first plane crossing, times $\gamma_r$ | Yes | One ray-plane test per pair |
| Orthogonal projection (CCFR) | The point of $\mathcal{K}_v$ closest to $x + \Delta x$ | No: keeps the part along the planes | A small quadratic program per vertex |

Projection is the closest feasible point, so it keeps at least as much of the move as truncation would in Euclidean distance; it turns the move to slide along the active planes. Truncation stops the whole move, sliding part included, at the first plane it hits. That difference shows up in the first worked example below.

## ***How We Got Here***
---
*Per-vertex safety started as a single global distance in 2020, became a per-vertex ball in OGC in 2025, and split in 2026 into two polytope methods from different groups: DAT from the OGC authors at NVIDIA and Utah for GPUs, and CCFR from Kyoto and Tokyo for position-based dynamics on CPUs.*

- **1967, Bregman.** Successive projection onto convex sets, the method CCFR contrasts its own projection with, because such corrections "can suffer from slow convergence or 'zigzagging' behavior" ([CCFR](https://arxiv.org/pdf/2607.26901)).
- **1986, Boyle and Dykstra.** Dykstra's alternating projection, the projection DAT uses as its "DAP" baseline ([DAT, Appendix B](https://arxiv.org/html/2604.15513)).
- **2007, Plesník.** "Finding the orthogonal projection of a point onto an affine subspace", Linear Algebra and its Applications 422(2), a direct method that CCFR adapts ([MaRDI record](https://portal.mardi4nfdi.de/wiki/Item:Q874996); [CCFR references](https://arxiv.org/pdf/2607.26901)).
- **2020, Wu, Wu, Yang and Wang.** A per-update displacement cap for GPU cloth, the safety argument OGC reuses ([[Per-Vertex Displacement Bounds Instead of Global CCD]]).
- **Aug 2025, OGC.** Per-vertex balls, 1% re-detection rule, VBD in NVIDIA Warp ([OGC](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)).
- **Apr 2026, Divide and Truncate.** Chen, Hsu, Ayman and Macklin, arXiv 2604.15513: Isotropic-DAT and Planar-DAT, rigid bodies, inversion, fixed detection every 5 iterations, all inside one CUDA graph ([DAT](https://arxiv.org/html/2604.15513)). Newton's source cites it as SIGGRAPH 2026 ([Newton source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py)).
- **Jul 2026, Convex Collision-Free Regions.** Kikuchi and Kanai, arXiv 2607.26901: per-vertex convex regions inside XPBD, projected with Plesník's method, CPU timings, code "will be made available" ([CCFR](https://arxiv.org/pdf/2607.26901)).
- **Oct to Dec 2026, Newton 1.7 onward.** PR 4180 adds rigid-soft DAT, moves soft self-contact DAT onto certified separating planes, clamps plane placement and renames the relaxation parameter to `dat_conservative_bound_relaxation` ([PR 4180](https://github.com/newton-physics/newton/pull/4180)).

## ***How It Works***
---
*Both methods run the same three steps per vertex: find nearby pairs, build one plane per pair, then bring the proposed move inside the planes. The differences are in the plane formula, the projection, the fallback when nothing is nearby, and how the GPU work is laid out.*

```mermaid
flowchart TD
    A["Proposed positions x + dx from a solver pass"] --> B{"Method"}
    B -->|"Planar-DAT (GPU, VBD)"| C["One thread per VT or EE pair: plane from approach speeds"]
    C --> D["Ray-plane test per vertex of the pair; atomic_min of t_v"]
    D --> E["Per vertex: x + t_v dx, capped at 0.5 gamma_r r_q"]
    B -->|"CCFR (CPU, XPBD)"| F["Per vertex: gather its VF, EE and FV constraints, planes from inverse masses"]
    F --> G["Sort violated constraints; Plesnik projection onto the active planes"]
    G --> H["Clamp total move to the step bound r; on failure keep x"]
    E --> I["Next solver pass; DAT detects again every 5 iterations"]
    H --> J["Next solver iteration; CCFR detects in every iteration"]
```

### Plane Placement - Approach Speed vs Inverse Mass

**DAT.** Each side's approach is its largest displacement toward the other along $n$:

$$\delta_v = \max(-\Delta x_v \cdot n,\ 0), \qquad \delta_t = \max(\Delta x_a \cdot n,\ \Delta x_b \cdot n,\ \Delta x_c \cdot n,\ 0)$$

with $n$ pointing from the triangle to the vertex and $a, b, c$ the triangle's corners ([DAT, Eqs. 9 and 10](https://arxiv.org/html/2604.15513)). The paper's intent is that "the available room on each side is proportional to the normal components of the displacements", with $\lambda = 0.5$ when neither side approaches. Newton implements it as: measure from the triangle, $\lambda = \delta_t/(\delta_v + \delta_t)$, plane at distance $\lambda g$ from the triangle, so the triangle gets $\lambda g$ and the vertex $(1 - \lambda) g$ ([Newton `place_dat_division_plane`](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py)). The printed Eq. 11 measures from the vertex and reads $\delta_t/(\delta_v + \delta_v)$; taken literally it would give the vertex room in proportion to the triangle's approach, so this note follows the stated intent and the code. Newton also clamps $\lambda$ to $[0.05, 0.95]$, keeps a float32 band of at least $\max(10^{-6}, 4\,\varepsilon_{32}\,\text{scale})$ on each side, and leaves soft self-contact pairs with no strict separating plane unconstrained for that pass so contact forces can push them apart; rigid-soft rows with no certified plane are frozen instead ([[Certified Separating Planes in Float32]]).

In plain words: the side that is moving in gets the room; a side standing still keeps 5%.

**CCFR.** The share is mass-weighted and ignores motion:

$$s = \frac{w_A}{w_A + w_B}$$

with $w$ the inverse masses (barycentric-weighted for a face or edge), so $A$ may close $s\,\varphi$ of the gap $\varphi = \lVert x_A - x_B \rVert - \xi$, where $\xi$ is the thickness offset ([CCFR, Eq. 2 and Algorithm 3](https://arxiv.org/pdf/2607.26901)). The paper calls it "a conservative, mass-weighted bound independent of $\Delta x_B$". Pairs are kept when $\varphi < 2r$; pairs that already intersect at the start are excluded.

In plain words: a fixed obstacle ($w_B = 0$) gives the moving vertex the whole gap; two equal masses split it in half whatever they are doing.

### Bringing the Move Inside

**DAT truncation.** For each plane, intersect the ray $x_v + t\,\Delta x_v$ with it at $t_i$; then

$$t_v = \min_i \begin{cases} 1 & t_i < 0 \ \text{or}\ t_i \ge 1/\gamma_r \\ \gamma_r\, t_i & \text{otherwise} \end{cases}$$

([DAT, Eq. 16](https://arxiv.org/html/2604.15513)). The paper gives $\gamma_r \in (0, 1)$ without a value; Newton uses its shared relaxation factor, default 0.85 ([Newton docs](https://newton-physics.github.io/newton/latest/api/_generated/newton.solvers.SolverVBD.html)). Newton's version uses endpoint signs: a vertex that starts on the wrong side may move toward its side but "may not make its signed distance more negative".

A simplified per-pair kernel (this note's CUDA; Newton's real kernel is in Warp and adds the separator certification):

```cuda
// One thread per vertex-triangle pair: place the plane, then lower t[] for all 4 vertices.
__global__ void planar_dat_vt(const float3* x, const float3* dx, const int4* pairs,
                              int n_pairs, float gamma_r, float* t /* init 1.0f */) {
    int k = blockIdx.x * blockDim.x + threadIdx.x;
    if (k >= n_pairs) return;
    int4 p = pairs[k];                       // p.x = vertex, p.y..p.w = triangle corners
    float3 c = closest_point_on_triangle(x[p.x], x[p.y], x[p.z], x[p.w]);
    float  g = length(x[p.x] - c);           // gap at the reference positions
    float3 n = (x[p.x] - c) / g;             // normal toward the vertex
    float dv = fmaxf(-dot(dx[p.x], n), 0.f); // vertex approach
    float dt = fmaxf(fmaxf(dot(dx[p.y], n), dot(dx[p.z], n)), fmaxf(dot(dx[p.w], n), 0.f));
    float lam = (dv + dt > 0.f) ? dt / (dv + dt) : 0.5f;
    lam = fminf(fmaxf(lam, 0.05f), 0.95f);   // each side keeps at least 5% of the gap
    float plane = lam * g;                    // plane height above the triangle along n
    // Vertex: signed distance above the plane at the start, and after the full move.
    lower_t(t, p.x, g - plane, g - plane + dot(dx[p.x], n), gamma_r);
    // Triangle corners: distance below the plane is measured along -n.
    for (int i = 0; i < 3; ++i) {
        int u = (&p.y)[i];
        float s0 = plane - dot(x[u] - c, n);
        lower_t(t, u, s0, s0 - dot(dx[u], n), gamma_r);
    }
}
__device__ void lower_t(float* t, int v, float s0, float s1, float gamma_r) {
    float tv;
    if (s0 < 0.f) tv = (s1 >= s0) ? 1.f : 0.f; // wrong-side start: may recover, may not deepen
    else if (s1 >= 0.f) return;               // stays on its side: no limit
    else tv = fminf(gamma_r * s0 / (s0 - s1), 1.f);
    if (tv >= 1.f) return;                    // skip the atomic when nothing changes
    atomicMin((int*)&t[v], __float_as_int(tv)); // valid for non-negative floats
}
```

Line by line:

- **`closest_point_on_triangle`, `g`, `n`**: the pair's closest points at the reference (detection-time) positions; the plane lies along this axis.
- **`dv`, `dt`**: how far each side moves toward the other this pass, the DAT approach values; the triangle uses its fastest corner.
- **`lam` and the clamp**: Newton's placement, measured from the triangle, with the 5% floor so a still side keeps some room.
- **`plane = lam * g`**: the plane's height above the triangle; the vertex starts `g - plane` above it.
- **`lower_t`**: `s0` and `s1` are signed distances on the allowed side before and after the full move; a sign change gives the crossing fraction `s0 / (s0 - s1)`, scaled by $\gamma_r$. A vertex that starts on the wrong side may move back but not deeper, as in Newton's `planar_truncation_t`.
- **`atomicMin` on the int bits**: many pairs touch the same vertex; for non-negative floats the integer order equals the float order, so one integer minimum keeps each vertex's tightest plane ([[CUDA Memory Model and Atomics]]). Newton skips the atomic when $t \ge 1$, which saves most of them in loose contact.

**CCFR projection.** Each vertex sorts its violated constraints by depth and projects onto the affine subspace of the active ones with Plesník's method, which builds "equiresidual orthogonal" lines one constraint at a time, skips a constraint whose new direction is near zero (dependent), and "leads to finite-step convergence" ([CCFR, Algorithms 1 and 2](https://arxiv.org/pdf/2607.26901)). One outer pass "is often sufficient"; the result is pulled back by $\varepsilon \approx 10^{-6}$; if the loop fails, the vertex keeps its old position for the step. In 3D at most three planes can be independent, so the active set stays tiny (this note's observation).

A closed-form stand-in for two planes (this note's code, not CCFR's algorithm) shows what projection does that truncation does not:

```cuda
// Project p onto {x : n1.x >= c1, n2.x >= c2} with unit normals.
__device__ float3 project2(float3 p, float3 n1, float c1, float3 n2, float c2) {
    float r1 = c1 - dot(n1, p), r2 = c2 - dot(n2, p);  // > 0 means violated
    if (r1 <= 0.f && r2 <= 0.f) return p;               // already inside
    float3 q1 = p + n1 * fmaxf(r1, 0.f);                 // onto plane 1 only
    if (r1 > 0.f && dot(n2, q1) >= c2) return q1;
    float3 q2 = p + n2 * fmaxf(r2, 0.f);                 // onto plane 2 only
    if (r2 > 0.f && dot(n1, q2) >= c1) return q2;
    float g = dot(n1, n2), det = 1.f - g * g;            // onto the line where both bind
    if (det < 1e-8f) return (r1 > r2) ? q1 : q2;         // near-parallel: tighter plane
    float a = (r1 - g * r2) / det, b = (r2 - g * r1) / det;
    return p + n1 * a + n2 * b;
}
```

- **`r1`, `r2`**: how far $p$ lies outside each plane.
- **`q1`, `q2`**: moving straight back along one normal removes only the offending normal part, so the tangential part of the move survives. If that point also satisfies the other plane, it is the answer.
- **The line case**: when both planes bind, solve the 2x2 system for the multipliers $a, b$ that land on both planes.
- **No atomics.** Each vertex owns its constraints, so the step needs no scatter, but each thread runs a different number of branches ([[Warp Divergence and Warp-Level Primitives]]).

### What Happens Beyond the Query Radius

Planes exist only for pairs that detection found. Both methods add a distance cap for everything else:

| Method | Cap | Why |
|---|---|---|
| Planar-DAT | $\lVert t_v\,\Delta x_v \rVert \le 0.5\,\gamma_r\, r_q$ per detection | Faces beyond the query radius $r_q$ were not seen ([DAT](https://arxiv.org/html/2604.15513)); Newton: "0.5 × relaxation × the detection query radius" ([Newton docs](https://newton-physics.github.io/newton/latest/api/_generated/newton.solvers.SolverVBD.html)) |
| CCFR | $\lVert \Delta x \rVert \le r$ per step, user-set | Guards against "secondary collisions" with primitives not detected ([CCFR, Algorithm 4](https://arxiv.org/pdf/2607.26901)) |

This cap is a ball again, so for large moves both methods fall back toward the isotropic behaviour; DAT lists that as its first limitation.

### Three Worked Examples

All numbers are this note's, using each paper's rules; $\gamma_r = 0.85$ (Newton's default), CCFR $\xi = 0.5$ mm, OGC $\gamma_p = 0.45$.

**1. Sliding diagonally onto a fixed floor.** Gap 2 mm, proposed move 3 mm along and 3 mm into the floor ($\lVert \Delta x \rVert = 4.24$ mm), $r_q = 10$ mm.

| Method | Rule applied | Final move (along, into) | Kept |
|---|---|---|---|
| OGC ball | $b = 0.45 \times 2 = 0.9$ mm | (0.64, 0.64) mm | 21% |
| Planar-DAT | Floor still, $\lambda$ clamped to 0.05: plane 0.1 mm up; crossing $t = 1.9/3 = 0.633$, times 0.85 $= 0.538$ | (1.62, 1.62) mm, ends 0.39 mm above the floor | 54% |
| CCFR | $w_{\text{floor}} = 0$ so $s = 1$; may descend $2 - 0.5 = 1.5$ mm; project | (3.00, 1.50) mm, ends 0.5 mm above | 79%, all of the slide |

Truncation loses the slide with the approach; projection keeps the slide and gives up only the depth.

**2. A vertex between two layers, sliding.** Layers 0.2 mm above and below, proposed slide 1 mm parallel to both, $r_q = 1.5$ mm (DAT uses $r_q = 1.5\, r_c$ with $r_c$ here 1 mm).

- **OGC:** $b = 0.45 \times 0.2 = 0.09$ mm per detection, so at least 12 detection rounds for 1 mm.
- **Planar-DAT:** $\Delta x \cdot n = 0$ for both planes, so no plane truncates; the cap $0.5 \times 0.85 \times 1.5 = 0.64$ mm still applies, so 2 rounds.
- **CCFR:** no constraint is violated, nothing is projected; with $r = 5$ mm (its twisting-cloth setting, 0.005 in scene units) the full 1 mm goes through in one step.

**3. Two equal masses closing.** Gap 2 mm, the vertex moves 3 mm toward the triangle, the triangle 1 mm toward the vertex.

- **Planar-DAT:** the vertex gets $3/4$ of the gap, 1.5 mm, and moves $0.85 \times 1.5 = 1.28$ mm; the triangle gets 0.5 mm and moves 0.43 mm. Together they close 1.7 mm.
- **CCFR:** equal shares of $\varphi = 1.5$ mm, 0.75 mm each; the vertex moves 0.75 mm, the triangle 0.75 mm. Together 1.5 mm, but the fast side keeps a quarter of its move against DAT's 43%.

Motion-adaptive placement suits a fast object hitting a slow one; mass weighting is stable when motion estimates are noisy, because the plane does not move with the iterate.

### GPU Cost Per Pair - DAT

| Item | Figure | Source |
|---|---|---|
| Work per pair | One thread: closest point, plane, up to 4 ray-plane tests, up to 4 `atomic_min` | [DAT, Algorithm 2](https://arxiv.org/html/2604.15513) |
| Atomic scatter vs alternatives | About 20x faster than a naive per-vertex loop, about 2x faster than a block-per-vertex reduction | [DAT](https://arxiv.org/html/2604.15513) |
| Share of a cloth-twist frame | Detection 63.5%, forces and Hessians 13.8%, planar truncation 12.8%, other 9.9% | [DAT, Fig. 5](https://arxiv.org/html/2604.15513) |
| Planar vs isotropic per iteration | About 10% more time | [DAT, Fig. 16](https://arxiv.org/html/2604.15513) |
| When it runs | After each VBD color, before the next; detection every 5 iterations; whole step in one CUDA graph | [DAT](https://arxiv.org/html/2604.15513) |
| Newton rigid-soft | Truncation after every body color, 8 samples and 16 bisections per curved path | [PR 4180](https://github.com/newton-physics/newton/pull/4180); [Newton source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py) |

A rough model (this note's): per pass, cost $\approx N_{\text{pairs}} \cdot (c_{\text{plane}} + 4\,c_{\text{test}}) + N_{\text{clipped}} \cdot c_{\text{atomic}} + N_v \cdot c_{\text{apply}}$. Work grows with contact pairs, not vertices, which is why dense layered cloth is where DAT costs most; the atomics contend only on vertices with many close pairs.

### GPU Cost Per Vertex - CCFR

CCFR has no GPU version; the paper says only that constraints are owned per vertex and processed "in parallel over vertices without recomputing a graph coloring", on an 8-core Core i9-11900 ([CCFR](https://arxiv.org/pdf/2607.26901)). What a GPU port would face (this note's reading):

- **Gather, not scatter.** Each vertex needs its own list of planes from VF, EE and FV pairs, so detection must write per-vertex lists, like Newton's fixed-size collision buffers.
- **Divergence.** The sort and the incremental projection run a different number of steps per vertex; a warp waits for its slowest lane.
- **Detection every iteration.** CCFR runs broad and narrow phase inside every solver iteration, with up to $8.3 \times 10^6$ candidates in its twisting-cloth scene; DAT's fixed every-5 schedule exists to avoid that.
- **Projection cost evidence.** DAT's own projection baseline, Dykstra per vertex using the VBD Hessian block, matched Planar-DAT's convergence per iteration at about 50x the time, and a global version "never" finished an iteration ([DAT, Fig. 16](https://arxiv.org/html/2604.15513)). Plesník's method is direct rather than iterative, so it should be cheaper than Dykstra, but no timing compares them.

### Same-Scene Comparison - What Exists

No paper runs Planar-DAT and CCFR on the same scenes or hardware. CCFR does not cite DAT, and DAT does not mention Plesník projection. What each measured:

| Comparison | Result | Source |
|---|---|---|
| Planar-DAT vs Isotropic-DAT, displacement kept | Mean 2.22x (linear) and 2.34x (rotation plus linear); median 1.42x and 1.65x; max 157.6x and 178.2x | [DAT, Table 2](https://arxiv.org/html/2604.15513) |
| Planar-DAT vs global CCD | Mean 265x and 289x; max 460x and 512x | [DAT, Table 2](https://arxiv.org/html/2604.15513) |
| Planar-DAT vs Dykstra projection (DAP) | Similar convergence per iteration; DAP about 50x slower | [DAT, Fig. 16](https://arxiv.org/html/2604.15513) |
| Planar-DAT vs CCD per iteration | CCD about 16 ms per iteration, over 10x slower than either DAT | [DAT, Fig. 16](https://arxiv.org/html/2604.15513) |
| CCFR vs Lu et al. 2023 (ACCD-based braiding), three cubes | Frame 3.79 ms vs 14.4 ms; collision handling 2.51 ms vs 3.53 ms; Lu's minimum TOI hits zero after frame 65 and the simulation stops | [CCFR, Table 2 and Fig. 8](https://arxiv.org/pdf/2607.26901) |
| CCFR vs OGC | Qualitative only (Fig. 3) | [CCFR](https://arxiv.org/pdf/2607.26901) |

DAT's benchmark: 10 meshes of 3,000 triangles, 100 random deformations each at 1% of the mesh size, $r_q$ twice the deformation. The DAP row is the closest published test of "truncate vs project", and it favoured truncation on cost.

## ***Where It Is Now***
---
*As of December 2026, Planar-DAT is the shipping method in Newton's VBD solver and runs at millisecond step times on a Blackwell GPU, while CCFR is a CPU research method with no released code yet. The open question is whether projection's extra motion is worth its cost on a GPU.*

**Reported times (each paper's own scenes and hardware):**

| Method | Scene | Time | Hardware | Source |
|---|---|---|---|---|
| Planar-DAT + VBD | 200 layers of cloth, 4M vertices | 12.6 / 18.1 ms per step (avg / max) | RTX PRO 6000 Blackwell | [DAT, Table 1](https://arxiv.org/html/2604.15513) |
| Planar-DAT / Isotropic-DAT | Cloth twist release | 1.1 / 1.6 vs 1.0 / 1.6 ms | RTX PRO 6000 Blackwell | [DAT, Table 1](https://arxiv.org/html/2604.15513) |
| Planar-DAT / Isotropic-DAT | Treadmill | 0.55 / 0.9 vs 0.5 / 0.8 ms | RTX PRO 6000 Blackwell | [DAT, Table 1](https://arxiv.org/html/2604.15513) |
| CCFR + XPBD | Twisting cloth, 15,908 vertices | 0.90 / 3.07 s per frame | Core i9-11900 | [CCFR, Table 1](https://arxiv.org/pdf/2607.26901) |
| CCFR + XPBD | Soft wires, 40,000 vertices | 0.39 / 0.56 s per frame | Core i9-11900 | [CCFR, Table 1](https://arxiv.org/pdf/2607.26901) |
| CCFR + XPBD | Hair, 33,095 vertices | 6.64 / 7.73 s per frame | Core i9-11900 | [CCFR, Table 1](https://arxiv.org/pdf/2607.26901) |

- **Newton (main branch, read Dec 20, 2026).** Soft self-contact uses certified vertex-triangle and edge-edge separating planes; placement is clamped to $[0.05, 0.95]$ with a float32 band; rigid-soft DAT is opt-in (`rigid_soft_enable_dat`) with an isotropic budget of 0.5 x relaxation x the smallest rigid-soft query radius ([Newton source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/solver_vbd.py); [Newton docs](https://newton-physics.github.io/newton/latest/api/_generated/newton.solvers.SolverVBD.html)).
- **Planar costs little over isotropic.** Across DAT's Table 1, planar step times run 8 to 15% above isotropic for visibly freer motion.
- **CCFR halts rarely.** At most two consecutive halts, on at most 3% of collision points, in its particle scene; neighbours' changing constraints free stalled vertices ([CCFR, Fig. 12](https://arxiv.org/pdf/2607.26901)).
- **Solvers differ.** DAT plugs into VBD and Newton's method; CCFR into XPBD and states that it "does not rely on nonlinear optimization" and needs no Hessian ([[Colored Gauss-Seidel in GPU Physics Solvers]]).

## ***Trade-offs & Open Problems***
---
*Truncation is cheap and parallel but discards sliding when a move also approaches; projection keeps sliding but costs a per-vertex solve and has no GPU evidence. Plane placement trades responsiveness (DAT) against stability (CCFR).*

| Choice | Gains | Costs |
|---|---|---|
| Ball (OGC, Isotropic-DAT) | One clamp per vertex | Damps sliding; deadlocks when close |
| Planes + ray truncation (Planar-DAT) | Sliding and separating moves untouched; one thread per pair; fits one CUDA graph | A move with any approach loses its slide too; cap of $0.5\gamma_r r_q$ beyond detection |
| Planes + projection (CCFR) | Keeps the slide of an approaching move | Variable-length per-vertex solve; detection each iteration; CPU only |
| Placement by approach (DAT) | Fast side gets the room | Plane moves with the iterate; needs the 5% floor for still sides |
| Placement by inverse mass (CCFR) | Fixed obstacles give full room; motion-independent | Equal masses split the gap whatever they do |
| Safety margin $\gamma_r$ (DAT) | Simple factor | Hand-picked, not an error bound |
| Thickness $\xi$ and step $r$ (CCFR) | Physical offset | $r$ is user-tuned; too small limits speed |

Open problems:

- **A same-scene test.** No published run compares Planar-DAT and CCFR on one scene, solver and machine.
- **Projection on a GPU.** Whether a warp-friendly projection (fixed small active set, closed forms for one to three planes, like `project2` above; see [[Warp-Friendly Projection onto Small Polytopes]]) beats truncation per unit of time is untested; DAT's Dykstra result says a naive projection does not (this note's suggestion).
- **Hybrid.** Truncation along the projected direction, or projection only for vertices whose $t_v$ fell below a threshold, would keep DAT's parallel structure (this note's suggestion).
- **Convergence.** Neither method proves the solver converges with the truncation or projection in the loop; DAT notes truncation "does not preserve momentum or energy" if stopped early.
- **Floating point.** Newton's certified separators and float32 band are the only explicit treatment; CCFR names single precision as an open challenge ([[Certified Separating Planes in Float32]]; [[Certified Floating-Point Decisions on GPUs]]).
- **Control flow.** CCFR runs on the CPU and detects in every iteration, so it makes no detection decision; DAT gave up OGC's adaptive 1% rule because, as DAT puts it, the check "requires CPU involvement". A conditional IF node can keep that decision on the GPU inside one graph ([[Keeping Solver Control Decisions in One CUDA Graph]]).

## ***Resources***
---
*The DAT paper and Newton's Warp kernels are the primary sources for the planar method; the CCFR paper is the only source for convex projection in this setting.*

- [Chen, Hsu, Ayman and Macklin, Divide and Truncate (arXiv 2604.15513)](https://arxiv.org/html/2604.15513) ([PDF](https://arxiv.org/pdf/2604.15513)): Isotropic and Planar DAT, Table 2, Fig. 16, DAP baseline.
- [Kikuchi and Kanai, Convex Collision-Free Regions (arXiv 2607.26901)](https://arxiv.org/pdf/2607.26901): per-vertex regions, Plesník projection, XPBD integration.
- [Chen et al., Offset Geometric Contact (ACM TOG 44(4), 2025)](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf): the ball bound both methods improve on.
- [Newton PR 4180](https://github.com/newton-physics/newton/pull/4180): rigid-soft DAT and certified soft self-contact planes.
- Newton source on main: [particle_vbd_kernels.py](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/particle_vbd_kernels.py), [rigid_vbd_kernels.py](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py), [solver_vbd.py](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/solver_vbd.py).
- [Newton `SolverVBD` docs](https://newton-physics.github.io/newton/latest/api/_generated/newton.solvers.SolverVBD.html): shipped parameters.
- [Plesník, Finding the orthogonal projection of a point onto an affine subspace (Linear Algebra Appl. 422(2), 2007), MaRDI record](https://portal.mardi4nfdi.de/wiki/Item:Q874996): the projection CCFR adapts.

## ***Related Notes***
---
*The displacement-bounds note introduces the ball and the solver loop; the line-search note is the global alternative; the kernel notes cover the atomics and divergence behind each layout.*

- [[Per-Vertex Displacement Bounds Instead of Global CCD]] — OGC balls, the solver loop, and a first look at DAT.
- [[Collision-Free Line Searches in GPU IPC]] — The global CCD step both methods avoid.
- [[Colored Gauss-Seidel in GPU Physics Solvers]] — VBD and XPBD, the solvers DAT and CCFR run in.
- [[Augmented Lagrangian Rigid-Body Solvers on GPUs]] — The rigid side of Newton's VBD that rigid-soft DAT truncates.
- [[Batched Continuous Collision Detection on GPUs]] — CCD that both methods make optional.
- [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]] — Exact per-pair CCD for comparison.
- [[Bracketed TOI Root Finders on GPUs]] — Bisection like DAT's for curved rigid paths.
- [[Certified Floating-Point Decisions on GPUs]] — Turning margins like $\gamma_r$ and Newton's float32 band into proven bounds.
- [[Certified Separating Planes in Float32]] — How Newton certifies each VT and EE plane in float32, its candidate-axis sweep and band.
- [[CUDA Memory Model and Atomics]] — `atomicMin` on float bits for $t_v$.
- [[Warp Divergence and Warp-Level Primitives]] — Why a per-vertex projection loop diverges.
- [[Warp-Friendly Projection onto Small Polytopes]] — Exact closed-form projection onto one to three planes per thread, and where shortcuts fail.
- [[CUDA Graphs]] — DAT's fixed schedule fits one graph.
- [[GPU-Resident Control Loops]] — Keeping detection decisions on the device.
- [[Keeping Solver Control Decisions in One CUDA Graph]] — OGC's counter vs DAT's fixed schedule, and conditional nodes.
- [[TOI Locking and Barrier-Free Penetration-Free Solvers]] — Planned: the barrier-solver route around a global step.
