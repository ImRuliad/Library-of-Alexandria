---
tags:
  - gpu-programming
  - libraries
  - physics-simulation
  - collision-detection
  - penetration-free
  - cloth-simulation
  - vertex-block-descent
  - trust-region
aliases:
  - Conservative Displacement Bounds
  - OGC Conservative Bounds
  - Divide and Truncate
  - Per-Vertex Trust Regions
status: complete
sources:
  - https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf
  - https://wanghmin.github.io/publication/wu-2020-sfr/Wu-2020-SFR.pdf
  - https://arxiv.org/abs/2604.15513
  - https://arxiv.org/html/2604.15513
  - https://arxiv.org/pdf/2607.26901
  - https://arxiv.org/pdf/2403.06321
  - https://newton-physics.github.io/newton/1.0.0/api/_generated/newton.solvers.SolverVBD.html
  - https://newton-physics.github.io/newton/latest/api/_generated/newton.solvers.SolverVBD.html
  - https://github.com/newton-physics/newton/pull/4180
  - https://github.com/newton-physics/newton/releases
  - https://isaac-sim.github.io/IsaacLab/develop/source/how-to/solver_tuning_vbd.html
created: 2026-12-20
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Bound|The Bound]]
    - [[#Why Less Than Half the Gap Is Safe|Why Less Than Half the Gap Is Safe]]
    - [[#Truncation Is a Projection onto a Ball|Truncation Is a Projection onto a Ball]]
    - [[#Nothing Found Means the Query Radius|Nothing Found Means the Query Radius]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Solver Loop|The Solver Loop]]
    - [[#Computing the Three Minima on a GPU|Computing the Three Minima on a GPU]]
    - [[#One Kernel - Truncate and Count|One Kernel: Truncate and Count]]
    - [[#When to Detect Again|When to Detect Again]]
    - [[#What Replaces the Line Search|What Replaces the Line Search]]
    - [[#Convergence - What Is and Is Not Shown|Convergence: What Is and Is Not Shown]]
    - [[#Planar Bounds - Divide and Truncate|Planar Bounds: Divide and Truncate]]
    - [[#Rigid Bodies and Curved Paths|Rigid Bodies and Curved Paths]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Instead of one CCD-limited step length for the whole mesh, each vertex gets its own safe radius, computed from distances at the last collision detection, and any update that would leave it is cut back onto it. This removes CCD from the solver loop and removes "TOI locking"; the price is that safety is proven but convergence is only measured.*

- **The bound.** Offset Geometric Contact (OGC) gives vertex $v$ the radius $b_v = \gamma_p \min(d_{\min,v},\ d^E_{\min,v},\ d^T_{\min,v})$ with $0 < \gamma_p < 0.5$, using $\gamma_p = 0.45$ ([OGC, Eq. 21](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)). If every vertex stays within its $b_v$ of where it was at the last detection, the mesh stays intersection-free (Eq. 27).
- **Truncation.** A vertex that moves past its bound is pulled back onto it along the same direction; it can still turn, but not go further ([OGC, Algorithm 3](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)).
- **Detect again only when needed.** OGC reruns detection and recomputes all bounds once 1% of vertices ($\gamma_e = 0.01$) have been clipped; Divide and Truncate (DAT, April 2026) uses a fixed every-5-iterations schedule so the whole step fits in one CUDA graph ([DAT](https://arxiv.org/html/2604.15513)).
- **What it replaces.** The CCD-aware line search of IPC ([[Collision-Free Line Searches in GPU IPC]]). OGC calls its bound a trust region: "The spherical region we compute for each vertex is the trust region" ([OGC, Sec. 3.8](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)).
- **Where it is now (Dec 2026).** Ball-shaped ("isotropic") bounds damp sliding and can deadlock in dense contact, so DAT replaces them with per-pair dividing planes that only stop motion toward a neighbor, reporting 265x more preserved displacement than global CCD on its benchmark. Newton's `SolverVBD` ships DAT for self-contact and, since v1.7 (Oct 2026), rigid-soft contact ([Newton docs](https://newton-physics.github.io/newton/latest/api/_generated/newton.solvers.SolverVBD.html)).

## ***The Problem***
---
*A global step length lets the single closest pair slow every vertex in the scene. Per-vertex bounds trade that global coupling for local, cheap, embarrassingly parallel checks, which suits Gauss-Seidel and Jacobi solvers that already update vertices independently.*

- **TOI locking.** In IPC, CCD returns one step fraction $\alpha$ for the whole mesh, so "the earliest contact" stalls "the entire optimization step" ([[Collision-Free Line Searches in GPU IPC]]). A million free vertices move 1% of their Newton step because one fold allows 1%.
- **Local solvers have no global step.** [[Colored Gauss-Seidel in GPU Physics Solvers|Vertex Block Descent (VBD)]] updates one vertex at a time (one color at a time on the GPU). A global line search would need a reduction over the whole mesh after every color pass, and it would undo the point of a local method.
- **Plain VBD is not penetration-free.** Its collision energy is a quadratic penalty on penetration depth, and the authors state it "cannot guarantee penetration-free results"; CCD runs only on the first iteration unless set otherwise ([VBD, Sec. 3.5 and 7](https://arxiv.org/pdf/2403.06321)).
- **CCD is still a cost.** Even fast GPU CCD ([[Batched Continuous Collision Detection on GPUs]]; [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]]) has to run over swept boxes every iteration that it guards.

The question: can each vertex be told, cheaply and in parallel, how far it may move without any pair crossing, and can a solver live with that limit instead of a line search?

## ***Foundations***
---
*The idea fits on one line: if no vertex moves more than a bit under half of the distance to its nearest neighbor primitive, no two primitives can meet. Everything else is about computing those distances, clipping moves to them, and what to do when no neighbor is found.*

### The Bound

OGC builds the bound from three distances, all measured at the last collision detection ([OGC, Eqs. 21 to 26](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)):

| Term | What it measures | Why it is needed |
|---|---|---|
| $d_{\min,v}$ | Distance from $v$ to the nearest facet not containing $v$ | $v$ hitting a triangle |
| $d^E_{\min,v}$ | Over $v$'s edges $e$: the smallest distance from $e$ to a non-touching edge | Edges through $v$ hitting other edges |
| $d^T_{\min,v}$ | Over $v$'s facets $t$: the smallest distance from a non-member vertex to $t$ | Other vertices hitting triangles that $v$ moves |

$$b_v = \gamma_p \min\left(d_{\min,v},\ d^E_{\min,v},\ d^T_{\min,v}\right), \qquad 0 < \gamma_p < 0.5$$

In plain words: look at every primitive that $v$ is part of, find how close anything else gets to any of them, and allow $v$ just under half of that. The paper picks $\gamma_p = 0.45$ rather than 0.5 to stay conservative under floating-point error ([OGC](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)).

**Worked example (this note's numbers).** A cloth vertex is 4 mm from the nearest other triangle, its edges come no closer than 6 mm to other edges, and the nearest outside vertex to its triangles is 3 mm away. Then $b_v = 0.45 \times \min(4, 6, 3) = 1.35$ mm: until the next detection, this vertex may end up anywhere within 1.35 mm of where it was.

### Why Less Than Half the Gap Is Safe

OGC adopts the guarantee from Wu et al. 2020 and gives only a brief argument ([OGC](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)). The reasoning, reconstructed here for a vertex $v$ and a triangle $t$ that were distance $D$ apart at detection (this note's sketch, for straight-line motion):

1. Every point of $t$ is a fixed convex combination of its three corners, so it moves by at most the largest corner displacement. Each corner $u$ of $t$ has $b_u \le \gamma_p\, d^T_{\min,u} \le \gamma_p\, D$, since $v$ is a non-member vertex of $t$.
2. $v$ itself moves at most $b_v \le \gamma_p\, d_{\min,v} \le \gamma_p\, D$.
3. By the triangle inequality, at any moment along the straight paths the gap is at least $D - 2\gamma_p D = (1 - 2\gamma_p) D > 0$. With $\gamma_p = 0.45$, at least 10% of the gap survives.

The same argument with $d^E$ covers edge-edge pairs. Two consequences follow. The bound is checked against the position at the last detection, not the previous iteration, so it caps the total drift between detections rather than each update. And because the guarantee holds at every point along the way, the solver never needs to know the path the vertex took, only where it ends.

### Truncation Is a Projection onto a Ball

If a vertex's new position $x_v$ is farther than $b_v$ from its detection-time position $x^{\text{prev}}_v$, OGC moves it back ([OGC, Algorithm 3](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)):

$$x_v \leftarrow x^{\text{prev}}_v + b_v\,\frac{x_v - x^{\text{prev}}_v}{\lVert x_v - x^{\text{prev}}_v \rVert}$$

In plain words: keep the direction, shorten the distance to exactly $b_v$. This is the closest point of the ball to the proposed position, so it is a Euclidean projection. The same clamp is applied to the step's initial guess, measured from the start of the step: "any guess within conservative bounds will be penetration-free" ([OGC, Eq. 28](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)). A clipped vertex "cannot move any further, though they can still adjust the direction of their displacement".

### Nothing Found Means the Query Radius

Detection is a range query with radius $r_q \ge r$, where $r$ is the contact (offset) radius. OGC initializes every minimum to $r_q$ "because the query does not look beyond that distance", so a vertex with nothing nearby gets $b_v = 0.45\, r_q$. A larger $r_q$ "will not detect more contacts, but it can potentially improve the conservative bound", and the paper suggests $r_q \approx r$ plus the inertial displacement ([OGC, Sec. 4](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)).

**Worked example (this note's numbers).** A cloth falls at 10 m/s with $\Delta t = 1/60$ s, so each step it wants to move about 167 mm, and $r = 3$ mm. With $r_q = r = 3$ mm, an isolated vertex may move 1.35 mm per detection, so it needs about 124 detection rounds to cover one step. With $r_q = 3 + 167 = 170$ mm it may move 76.5 mm, so it needs 3. That is why OGC ties $r_q$ to the inertial displacement, and why its paper lists sparse, fast scenes as a weakness: motion per detection stays below half the gap, where IPC "can take the full step".

## ***How We Got Here***
---
*Per-vertex safe radii came from GPU cloth in 2020, became a contact model in OGC in 2025, and in 2026 turned into direction-aware planes (DAT) and convex regions (CCFR), with Newton shipping each stage.*

- **Oct 2020, Wu, Wu, Yang and Wang.** "A Safe and Fast Repulsion Method for GPU-based Cloth Self Collisions" (ACM TOG) caps each vertex's move per update at $\sqrt{(B + B_{\text{tight}})^2 - B^2}$ with $B = 6$ mm and $B_{\text{tight}} = 0.5$ mm, which is $\sqrt{6.5^2 - 6^2} = 2.5$ mm, so every pair stays at least $B$ apart along the straight path. It ran a dress at 50.16 FPS against 4.77 FPS for I-Cloth on a GTX 1080 ([Wu et al. 2020](https://wanghmin.github.io/publication/wu-2020-sfr/Wu-2020-SFR.pdf)). The bound is one global distance from edge-length limits, not per-vertex distances.
- **2020, IPC.** The opposite choice: one CCD-limited step for the whole mesh ([[Collision-Free Line Searches in GPU IPC]]).
- **Mar 2024, VBD.** Fast colored Gauss-Seidel for deformables, with penalty contact that is not penetration-free ([arXiv 2403.06321](https://arxiv.org/pdf/2403.06321); [[Colored Gauss-Seidel in GPU Physics Solvers]]).
- **Aug 2025, OGC.** Chen, Hsu, Liu, Macklin, Yang and Yuksel (ACM TOG 44(4)) combine offset contact geometry with per-vertex bounds from the three distances above, a 1% re-detection rule, and VBD or Newton solvers in NVIDIA Warp ([OGC](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)).
- **Mar 2026, Newton 1.0.** `SolverVBD` exposes `particle_conservative_bound_relaxation` (default 0.85, "Relaxation factor for conservative penetration-free projection") and `particle_collision_detection_interval` ([Newton 1.0.0 docs](https://newton-physics.github.io/newton/1.0.0/api/_generated/newton.solvers.SolverVBD.html)).
- **Apr 2026, Divide and Truncate.** Chen, Hsu, Ayman and Macklin (arXiv 2604.15513; the paper states no venue, Newton's source cites it as SIGGRAPH 2026) replace balls with per-pair dividing planes (Planar-DAT), add rigid bodies, rods and tet inversion, and run detection on a fixed schedule ([arXiv 2604.15513](https://arxiv.org/abs/2604.15513)).
- **Jul 2026, Convex Collision-Free Regions.** Kikuchi and Kanai build a convex feasible region per vertex from nearby vertex-face, face-vertex and edge-edge constraints and project onto it inside XPBD, CPU only ([arXiv 2607.26901](https://arxiv.org/pdf/2607.26901); compared in [[Planar Divide-and-Truncate vs Convex Collision-Free Regions]]).
- **Oct to Dec 2026, Newton 1.7 to 1.9.** v1.7.0 (Oct 14) adds "opt-in rigid-soft Divide-and-Truncate" and renames the parameter to `dat_conservative_bound_relaxation`; v1.8.0 (Nov 11) extends it to detailed rigid meshes ([Newton releases](https://github.com/newton-physics/newton/releases); [PR 4180](https://github.com/newton-physics/newton/pull/4180)).

## ***How It Works***
---
*A bound-based solver detects once, computes one radius per vertex, then runs cheap local iterations that each end in a per-vertex clamp. The GPU work is a range query with atomic minima, a clamp kernel with a counter, and a policy for when to detect again.*

### The Solver Loop

```mermaid
flowchart TD
    A["Start of time step: x = x_t"] --> B["Collision detection: range queries with radius r_q"]
    B --> C["Per-vertex bound b_v = 0.45 x min of three distances; record x_prev = x"]
    C --> D["Initial guess, clamped to b_v around x_t"]
    D --> E["Solver iteration: VBD color passes, or a Newton step"]
    E --> F["Truncate: any vertex with |x - x_prev| > b_v goes back onto its bound; count it"]
    F --> G{"Clipped count >= 1% of vertices?"}
    G -->|"yes"| B
    G -->|"no"| H{"Iterations done?"}
    H -->|"no"| E
    H -->|"yes"| I["Velocity update, next step"]
```

This is OGC's Algorithm 3: detection, bounds and $X^{\text{prev}}$ live inside the detection block; truncation and the counter run after each iteration ([OGC](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)). DAT keeps the same shape but replaces the 1% test with a fixed interval ([DAT](https://arxiv.org/html/2604.15513)).

### Computing the Three Minima on a GPU

OGC's GPU version in Warp uses a BVH over the original faces (not the offset ones) and one query per primitive ([OGC, Sec. 4](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)):

| Pass | One thread per | Query | Writes |
|---|---|---|---|
| Vertex-facet | Vertex | Sphere of radius $r_q$ against the facet BVH | $d_{\min,v}$ directly; `atomicMin` into $d_{\min,t}$ of each facet found |
| Edge-edge | Edge | Sphere at the edge midpoint, radius $r_q + l/2$, against the edge BVH | $d_{\min,e}$ |
| Gather | Vertex | None: read the vertex's incident edges and facets | $b_v$ from the three minima |

The scatter into $d_{\min,t}$ is why atomics appear: many vertices can find the same facet. A float minimum over non-negative values can use integer `atomicMin` on the bit pattern ([[CUDA Memory Model and Atomics]]). The contact pairs found in the same queries go into fixed-size per-vertex and per-edge buffers; in Newton the defaults are 32 vertex-triangle and 64 edge-edge slots, and pairs beyond capacity "are silently dropped" ([Newton docs](https://newton-physics.github.io/newton/latest/api/_generated/newton.solvers.SolverVBD.html)). A dropped pair loses its contact force, and a bound computed from incomplete data could be too large (this note's reading: the minimum is only safe if every close primitive was seen; [[Approximate Contact Search on GPUs]] tests what happens when it was not). Building and refitting the BVH is covered in [[GPU Contact Detection for Cloth and Soft Bodies]].

### One Kernel - Truncate and Count

A sketch of the clamp (this note's simplified code; `float3` arithmetic helpers such as `length` are assumed):

```cuda
// After a solver iteration: keep every vertex within b[v] of its detection-time position.
__global__ void truncate_to_bounds(float3* x, const float3* x_prev,
                                   const float* b, int n, int* n_clipped) {
    int v = blockIdx.x * blockDim.x + threadIdx.x;
    bool clipped = false;
    if (v < n) {
        float3 d = x[v] - x_prev[v];               // drift since the last detection
        float len = length(d);
        if (len > b[v]) {                          // outside its safe ball
            x[v] = x_prev[v] + d * (b[v] / len);   // back onto the sphere, same direction
            clipped = true;
        }
    }
    unsigned mask = __ballot_sync(0xffffffffu, clipped);   // which lanes clipped
    if ((threadIdx.x & 31) == 0 && mask)
        atomicAdd(n_clipped, __popc(mask));               // one atomic per warp
}
```

Line by line:

- **`d = x[v] - x_prev[v]`**: the drift is measured from where the vertex was at detection, because that is where the distances behind $b_v$ were measured.
- **`if (len > b[v])`**: strictly greater, as in OGC's line 25; a vertex sitting exactly on its bound is not counted.
- **`x_prev[v] + d * (b[v] / len)`**: the projection from [[#Truncation Is a Projection onto a Ball|Foundations]]; `len > b[v] >= 0` rules out dividing by zero.
- **`__ballot_sync` and `__popc`**: count clipped lanes per warp and do one `atomicAdd` per warp instead of one per vertex, a standard warp aggregation ([[Warp Divergence and Warp-Level Primitives]]). The paper says only that atomic operations update the counter.
- **No neighbor reads.** Each thread touches only its own vertex, so the kernel is one coalesced pass over three arrays. Safety never needs a reduction.

### When to Detect Again

The counter decides when bounds are too tight to be useful. Two policies are in print:

| Policy | Rule | Cost | Source |
|---|---|---|---|
| Adaptive (OGC) | Detect when clipped vertices $\ge \gamma_e K$, $\gamma_e = 0.01$ | Host reads the counter each iteration | [OGC](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf) |
| Fixed (DAT) | Every 5 solver iterations | Detection may run when not needed, or too late | [DAT, Sec. 5.1](https://arxiv.org/html/2604.15513) |
| Newton (current) | `collision_frequency` per collision slot; legacy interval $< 0$ once, $0$ before and after initialization, $k \ge 1$ every $k$ iterations | Set by the user | [Newton docs](https://newton-physics.github.io/newton/latest/api/_generated/newton.solvers.SolverVBD.html) |

DAT rejects the counter because it "requires CPU involvement and would alter the structure of the CUDA graph" ([DAT](https://arxiv.org/html/2604.15513)). A CUDA conditional IF node (CUDA 12.4 and later) can branch on a value a kernel writes, so the counter test could stay on the GPU inside one graph ([[CUDA Graphs]]; [[GPU-Resident Control Loops]]); neither paper reports trying it. [[Keeping Solver Control Decisions in One CUDA Graph]] works through that design and MuJoCo Warp's shipping use of the same pattern for solver loops. Re-detection also shows up in the residual: OGC's Figure 17 shows VBD's residual spiking at each detection.

**Worked example (this note's numbers).** A vertex 20 mm above a static floor, contact radius 3 mm. Each detection lets it close at most 45% of the current gap, so the gap stays at least $20 \times 0.55^k$ mm after $k$ rounds: 11, 6.05, 3.33, 1.83. It reaches the contact radius during the fourth round. IPC's CCD with $c = 0.8$ lets a pair close 80% of its gap per Newton iteration ([[Collision-Free Line Searches in GPU IPC]]), so per round the bound is the more cautious of the two; it wins by not making the rest of the mesh wait.

### What Replaces the Line Search

- **A trust region per vertex.** OGC: "Our method can be viewed as a trust region based method for a constrained optimization problem", in contrast to IPC's "CCD-aware line search technique" ([OGC, Sec. 3.8](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)). Unlike a textbook trust region, the radius is set by geometry, not by how well a model predicted the energy.
- **VBD.** The vertex's local 3x3 Newton step is computed as usual and then clamped. VBD's own experiments already use "no line search" ([arXiv 2403.06321](https://arxiv.org/pdf/2403.06321)).
- **Newton's method.** OGC post-processes the Newton displacement "by truncating them within the conservative bounds" and warns that "much of this potential gain can be lost due to conservative bound culling" ([OGC, Secs. 4.3.2 and 5.4](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)). The paper does not say whether its Newton variant also runs an energy line search.
- **The contact energy helps.** OGC's barrier is quadratic, $\tfrac{k_c}{2}(r - d)^2$, for $d \ge \tau$ and logarithmic below, with $\tau = r/2$ for $C^2$ continuity; volumetric meshes use only the quadratic part. Its Hessian condition number was about 5x smaller than with IPC's barrier in the paper's cloth test ([OGC, Eq. 18 and Fig. 21](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)). A softer barrier makes unclamped steps more reasonable in the first place.

### Convergence - What Is and Is Not Shown

| Claim | Status | Source |
|---|---|---|
| Intersection-free if every vertex stays in its bound | Stated (Eq. 27), argument from Wu et al. 2020 | [OGC](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf) |
| Planar regions are exclusive iff each vertex meets its half-space constraints | Proven (Theorems 3.1 and 3.2, Appendix A) | [DAT](https://arxiv.org/html/2604.15513) |
| Solver converges with truncation | No proof; VBD and Newton reach mean relative residual below $10^{-4}$ (VBD in 500 iterations, Newton at iteration 46 of 50) | [OGC, Fig. 17](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf) |
| Planar truncation converges faster per iteration than isotropic | Measured (Fig. 16); Dykstra projection matches it per iteration at about 50x the time | [DAT](https://arxiv.org/html/2604.15513) |
| Momentum and energy | "Does not preserve momentum or energy" if the solver stops before convergence | [DAT](https://arxiv.org/html/2604.15513) |
| Projection onto convex regions | Finite-step convergence in exact arithmetic; violations "consistently" return to zero in tests | [CCFR](https://arxiv.org/pdf/2607.26901) |

Why a proof is hard (this note's reading): in VBD, clamping a vertex's step along its own descent direction keeps it a descent step for that vertex's local problem when the local energy is convex along the segment, so each block update still does not raise the energy. In a global Newton step, clamping different vertices by different amounts changes the direction of the whole step, so it need not be a descent direction for the total energy. And at a fixed point, clipped vertices sit on their bounds, so convergence also relies on re-detection refreshing those bounds.

### Planar Bounds - Divide and Truncate

A ball limits motion in every direction, including sideways and away from the neighbor. DAT names the two failures: "artificial damping (Fig. 10), since displacements are truncated even when primitives are separating or sliding past each other", and "deadlocks (Fig. 12) when primitives are very close" ([DAT](https://arxiv.org/html/2604.15513)). Planar-DAT gives each close pair a plane between them instead:

- **The plane.** For a vertex and triangle with closest point $c$: normal $n = (x_v - c)/\lVert x_v - c \rVert$, through $p = x_v - \lambda (x_v - c)$. Edge-edge pairs use the two closest points the same way.
- **Where it sits.** Each side's room is proportional to its own approach, where $\delta_v = \max(-\Delta x_v \cdot n, 0)$ and $\delta_t$ is the largest such approach among the triangle's corners, with 0.5 if neither approaches. Newton measures from the triangle: $\lambda = \delta_t / (\delta_v + \delta_t)$ places the plane $\lambda g$ above the triangle, leaving the vertex $(1 - \lambda) g$, and clamps $\lambda$ to $[0.05, 0.95]$ ([Newton source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py)). The paper's printed Eq. 11 reads $\delta_t/(\delta_v + \delta_v)$ against a plane measured from the vertex, which taken literally would give the vertex room in proportion to the triangle's approach. In plain words: the side that is approaching faster gets more of the gap ([[Planar Divide-and-Truncate vs Convex Collision-Free Regions]]).
- **Truncation.** Intersect the ray $x_v + t\,\Delta x_v$ with each plane to get $t_i$; then $t_v = 1$ if $t_i < 0$ or $t_i \ge 1/\gamma_r$, else $t_v = \gamma_r t_i$, with $\gamma_r \in (0, 1)$. Each pair's thread writes its $t_v$ with an atomic minimum, so a vertex obeys its tightest plane (Eq. 16).
- **Beyond the query radius.** Faces that were not found fall back to a ball: each vertex's displacement is capped at $0.5\,\gamma_r\, r_q$. Newton documents the same budget: "0.5 × relaxation × the detection query radius", with `dat_conservative_bound_relaxation` = 0.85 ([Newton docs](https://newton-physics.github.io/newton/latest/api/_generated/newton.solvers.SolverVBD.html)).
- **Inversion.** A tet vertex must stay on its rest side of the opposite face's plane, which "can be cast as a half-space exclusion condition" and reuses the same code ([DAT](https://arxiv.org/html/2604.15513)).

**Worked example (this note's numbers).** Newton's fallback budget with $r_q = 10$ mm is $0.5 \times 0.85 \times 10 = 4.25$ mm per detection, close to OGC's $0.45 \times 10 = 4.5$ mm. For a vertex sliding parallel to a triangle 1 mm below it, OGC's ball allows only $0.45$ mm of travel; DAT's plane does not truncate the slide at all, because $\Delta x_v \cdot n = 0$ gives no intersection with the plane.

On DAT's benchmark of random deformations, Planar-DAT kept 265x (linear) and 289x (rotation plus linear) more per-vertex displacement than a global CCD step, on average ([DAT, Table 2](https://arxiv.org/html/2604.15513)).

### Rigid Bodies and Curved Paths

A rigid body's vertices follow curves under rotation, $\phi_i(t) = R(\theta + t\Delta\theta)\hat x_i + x + t\,\Delta x$, so a straight-ray test is not enough. DAT samples $K = 8$ points on $[0, 1]$ (at $\Delta t = 1/600$ s), finds the first sign change of the signed distance to each plane, bisects, then optionally certifies the prefix with interval arithmetic; the whole body is scaled by $t_b = \min$ over its vertices and planes (Eqs. 18 to 20) ([DAT](https://arxiv.org/html/2604.15513)). Newton exposes the interval step as `rigid_soft_dat_use_interval_arithmetic`, marked experimental ([Newton docs](https://newton-physics.github.io/newton/latest/api/_generated/newton.solvers.SolverVBD.html)). This is a per-body time of impact against planes rather than against geometry, so it is far cheaper than full CCD ([[Bracketed TOI Root Finders on GPUs]]; [[Certified Floating-Point Decisions on GPUs]]).

## ***Where It Is Now***
---
*As of December 2026, per-vertex bounds are the shipping penetration-free method in NVIDIA's Newton VBD solver, now in DAT's planar form, and the research has moved from balls to planes and convex regions.*

**Reported speeds (each paper's own scenes and hardware):**

| Method | Scene | GPU time per step (avg / max) | Hardware | Source |
|---|---|---|---|---|
| OGC + VBD | 50 layers of cloth | 6.3 / 11.5 ms | RTX 4090 | [OGC, Table 1](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf) |
| OGC + VBD | Twisted volumetric mat | 5.51 / 8.5 ms, against 1,893 ms for GIPC (343x) | RTX 4090 | [OGC](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf) |
| OGC + VBD | Cloth on body | 1.2 / 1.4 ms | RTX 4090 | [OGC, Table 1](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf) |
| Planar-DAT + VBD | 200 layers of cloth, 4M vertices | 12.6 / 18.1 ms | RTX PRO 6000 Blackwell | [DAT, Table 1](https://arxiv.org/html/2604.15513) |
| Planar-DAT + VBD | Gear crusher, multi-physics | 1.1 / 1.6 and 1.8 / 2.5 ms | RTX PRO 6000 Blackwell | [DAT, Table 1](https://arxiv.org/html/2604.15513) |
| CCFR | Twisting cloth, 15,908 vertices | 0.90 s per frame (CPU) | Core i9-11900 | [CCFR, Table 1](https://arxiv.org/pdf/2607.26901) |

- **Collision detection is small.** OGC puts detection at about 3% of Newton's time and 10% of VBD's ([OGC](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)); DAT fits a whole step into one CUDA graph by detecting every 5 iterations ([DAT](https://arxiv.org/html/2604.15513)).
- **Newton.** The current docs (1.10.0.dev0, read Dec 2026) describe DAT for soft self-contact and opt-in rigid-soft contact (`rigid_soft_enable_dat`, default off), with an isotropic fallback budget that "bounds the per-detection motion of every dynamic body and particle", a requirement that geometry starts separated ("not a general initial-penetration recovery method"), and primitives that "freeze" if no separating plane can be certified ([Newton docs](https://newton-physics.github.io/newton/latest/api/_generated/newton.solvers.SolverVBD.html)). The releases: rigid-soft DAT in v1.7.0 (Oct 14), extended in v1.8.0 (Nov 11), nothing new on it in v1.9.0 (Dec 10) ([releases](https://github.com/newton-physics/newton/releases)).
- **Isaac Lab.** Its VBD tuning guide (updated Dec 19, 2026) exposes self-contact radius and margin (5 mm defaults), a detection interval of -1 (once before initialization) and buffer sizes 32 and 64, and suggests a positive detection interval when cloth passes through itself ([Isaac Lab guide](https://isaac-sim.github.io/IsaacLab/develop/source/how-to/solver_tuning_vbd.html)).
- **Beyond VBD.** CCFR projects onto convex per-vertex regions and reports 3.8 ms against 14.4 ms per frame for a prior method in its comparison, but only on the CPU, and lists single-precision robustness as open ([arXiv 2607.26901](https://arxiv.org/pdf/2607.26901)).

## ***Trade-offs & Open Problems***
---
*Per-vertex bounds swap a global, exact-but-slow limit for a local, cheap-but-conservative one. Their open problems are the ones a line search hides: convergence proofs, fast sparse motion, and how close pairs share the room between them.*

| Choice | Gains | Costs |
|---|---|---|
| Per-vertex ball (OGC) | No CCD in the loop; one coalesced clamp kernel; no TOI locking | Damps sliding; near-deadlock when close; motion per detection under half the gap |
| Per-pair plane (Planar-DAT) | Sliding and separating motion untouched; 265x more displacement than global CCD in its test | More pairs to process; ball fallback beyond $r_q$; plane placement depends on current motion |
| Convex region (CCFR) | Keeps the intended direction where it can | Per-vertex projection solve (Plesník's finite method; see [[Warp-Friendly Projection onto Small Polytopes]]); CPU only so far |
| Global CCD step (IPC) | Full steps in sparse scenes; exact time of impact | One pair slows everyone ([[Collision-Free Line Searches in GPU IPC]]) |
| Adaptive re-detection (1% rule) | Detects only when bounds bind | Host readback each iteration and a split graph if the host decides; an IF node keeps it in one graph ([[Keeping Solver Control Decisions in One CUDA Graph]]) |
| Fixed re-detection (every $k$) | Whole step in one graph | Tuned by hand; may detect too often or too late |
| Fixed-size contact buffers | Static memory, no allocation | Overflow drops pairs silently |
| $\gamma_p = 0.45$, relaxation 0.85 | Margin for rounding | Smaller moves, more detections |

Open problems:

- **Convergence.** Only safety is proven. A global Newton step with per-vertex clamps is not guaranteed to descend, and no paper read here gives a convergence rate for truncated VBD (this note's observation).
- **Fast, sparse scenes.** OGC lists them as a weakness; the remedy is a larger $r_q$, which costs query time. Combining bounds with CCD in the same solver is named as future work ("switching between penetration-free techniques") ([OGC](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)).
- **Direction-aware bounds.** OGC suggests "using vertex displacement directions to tighten bounds"; DAT and CCFR are two answers, and how they compare on the same scenes and hardware is not published ([[Planar Divide-and-Truncate vs Convex Collision-Free Regions]]).
- **Floating point.** The 0.45 and 0.85 factors are margins chosen by hand rather than derived error bounds ([[Certified Floating-Point Decisions on GPUs]]); CCFR names single precision as an open challenge.
- **Contact discontinuity.** OGC's offset blocks make the contact force discontinuous at some concave boundaries, and DAT inherits that ([DAT](https://arxiv.org/html/2604.15513)).
- **Where the time goes in barrier solvers.** Barrier-free IPC keeps a global CCD and finds CCD becoming the main cost once Newton iterations drop ([[Collision-Free Line Searches in GPU IPC]]); whether per-vertex bounds can replace CCD inside IPC-style barrier solvers is open ([[TOI Locking and Barrier-Free Penetration-Free Solvers]]).

## ***Resources***
---
*OGC defines the ball bounds and the solver loop, Wu et al. 2020 is their origin, DAT is the 2026 planar successor and the basis of Newton's current code.*

- [Chen et al., Offset Geometric Contact (ACM TOG 44(4), 2025)](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf): the bound, Algorithm 3, the 1% rule, timings.
- [Wu, Wu, Yang and Wang, A Safe and Fast Repulsion Method for GPU-based Cloth Self Collisions (ACM TOG, 2020)](https://wanghmin.github.io/publication/wu-2020-sfr/Wu-2020-SFR.pdf): the original displacement cap.
- [Chen, Hsu, Ayman and Macklin, Divide and Truncate (arXiv 2604.15513, April 2026)](https://arxiv.org/html/2604.15513): planar truncation, rigid bodies, inversion, fixed detection schedule.
- [Kikuchi and Kanai, Convex Collision-Free Regions (arXiv 2607.26901)](https://arxiv.org/pdf/2607.26901): per-vertex convex regions and projection.
- [Chen, Diaz and Yuksel, Vertex Block Descent (arXiv 2403.06321)](https://arxiv.org/pdf/2403.06321): the solver the bounds plug into.
- [Newton `SolverVBD`, current docs](https://newton-physics.github.io/newton/latest/api/_generated/newton.solvers.SolverVBD.html), [1.0.0 docs](https://newton-physics.github.io/newton/1.0.0/api/_generated/newton.solvers.SolverVBD.html), [releases](https://github.com/newton-physics/newton/releases) and [PR 4180](https://github.com/newton-physics/newton/pull/4180): the shipped parameters and their history.
- [Isaac Lab VBD tuning guide](https://isaac-sim.github.io/IsaacLab/develop/source/how-to/solver_tuning_vbd.html): practical defaults and symptoms.

## ***Related Notes***
---
*The line-search note is the alternative this note replaces; the solver notes are where the bounds run; the kernel notes cover the atomics, warp counting and graphs the loop is built from.*

- [[Collision-Free Line Searches in GPU IPC]] — The global CCD step bound and TOI locking that per-vertex bounds avoid.
- [[TOI Locking and Barrier-Free Penetration-Free Solvers]] — The other route around TOI locking: keep the global step, let the iterate penetrate.
- [[Planar Divide-and-Truncate vs Convex Collision-Free Regions]] — Planar-DAT and CCFR compared: plane placement, truncation vs projection, GPU cost.
- [[Colored Gauss-Seidel in GPU Physics Solvers]] — VBD, the solver OGC and DAT run inside.
- [[Augmented Lagrangian Rigid-Body Solvers on GPUs]] — AVBD rigid bodies, the rigid side of Newton's VBD.
- [[Batched Continuous Collision Detection on GPUs]] — The CCD that bounds make optional.
- [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]] — Exact per-pair CCD for comparison.
- [[Bracketed TOI Root Finders on GPUs]] — Root finding like DAT's bisection for rigid paths.
- [[Certified Floating-Point Decisions on GPUs]] — Turning hand-picked safety factors into error bounds.
- [[Speculative Contacts and Contact Margins on GPUs]] — Another way to act on contacts before they happen.
- [[CUDA Memory Model and Atomics]] — `atomicMin` on float bit patterns for the distance minima.
- [[Warp Divergence and Warp-Level Primitives]] — Ballot and popcount for the clipped-vertex counter.
- [[Parallel Reduction and Scan]] — The reduction a global step needs and bounds do not.
- [[CUDA Graphs]] — Conditional nodes that could keep the 1% test on the GPU.
- [[GPU-Resident Control Loops]] — Keeping solver control decisions on the device.
- [[Keeping Solver Control Decisions in One CUDA Graph]] — OGC's counter as an IF node vs DAT's fixed schedule.
- [[Warp-Friendly Projection onto Small Polytopes]] — Projecting a move onto a vertex's polytope of planes on a GPU.
- [[GPU Contact Detection for Cloth and Soft Bodies]] — Planned: BVH queries and collision buffers behind the bounds.
- [[8-Wide BVHs for Collision and Overlap Queries]] — Trees for the nearest-contact queries behind the bounds.
- [[Seeding Nearest-Neighbor Searches on GPUs]] — Making the nearest-distance query cheaper, or skipping it.
- [[Component-Aware Trees for Sliding and Layered Cloth]] — The tree to use when garments lie in layers.
- [[Leaf Size for Overlap and Contact Queries]] — Leaf size for nearest-contact and all-overlap queries.
- [[TOI Locking and Barrier-Free Penetration-Free Solvers]] — The other route around a global step.
- [[Active-Set-Aware CCD for Augmented Lagrangian Contact]] — The same distance argument used to keep old candidates valid.
- [[Cubic Barrier and Dynamic Contact Stiffness]] — A barrier solver that keeps the global step but stops after covering 25% of it.
- [[Vertex Covers and Symmetric Self-Collision Queries]] — When finding a pair from one side is enough, and why this method wants both.
- [[Meshlet and Vertex Compression for GPU Kernels]] — Bit widths that must hold while vertices move.
- [[Approximate Contact Search on GPUs]] — What a missed contact or a full buffer does to these bounds.
