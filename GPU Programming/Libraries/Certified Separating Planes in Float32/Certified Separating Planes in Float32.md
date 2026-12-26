---
tags:
  - gpu-programming
  - libraries
  - physics-simulation
  - collision-detection
  - penetration-free
  - floating-point
  - robustness
  - separating-axis
aliases:
  - Certified Separators
  - Certified VT and EE Separating Planes
  - Float32 Separating Planes
status: complete
sources:
  - https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py
  - https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/particle_vbd_kernels.py
  - https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/interval_arithmetic.py
  - https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/geometry/kernels.py
  - https://github.com/newton-physics/newton/pull/4180
  - https://newton-physics.github.io/newton/latest/api/_generated/newton.solvers.SolverVBD.html
  - https://arxiv.org/html/2604.15513
  - https://w1.graphics.cornell.edu/pubs/1990/Bar90a.pdf
  - https://www.merl.com/publications/docs/TR97-05.pdf
  - https://oreilly.com/library/view/game-physics-cookbook/9781787123663/ch11s09.html
  - https://www.cs.ubc.ca/~rbridson/docs/brochu-siggraph2012-ccd.pdf
created: 2026-12-20
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Separating Plane Certifies|What a Separating Plane Certifies]]
    - [[#Why the Closest-Point Axis Fails in Float32|Why the Closest-Point Axis Fails in Float32]]
    - [[#An Empty Band Scaled to the Coordinates|An Empty Band Scaled to the Coordinates]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Step 1 - Certify One Axis Against Whole Primitives|Step 1: Certify One Axis Against Whole Primitives]]
    - [[#Step 2 - The Candidate-Axis Sweep|Step 2: The Candidate-Axis Sweep]]
    - [[#Step 3 - Place the Plane and Keep the Band|Step 3: Place the Plane and Keep the Band]]
    - [[#Step 4 - Wrong-Side Starts Recover but Never Deepen|Step 4: Wrong-Side Starts Recover but Never Deepen]]
    - [[#When No Separator Exists|When No Separator Exists]]
    - [[#A Float32 Experiment|A Float32 Experiment]]
    - [[#Cost vs a Plain Closest-Point Plane|Cost vs a Plain Closest-Point Plane]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A plane between a vertex and a triangle, or between two edges, is only a safety guarantee if every corner of both primitives really lies on its own side. In float32 the textbook closest-point plane often fails that test when the gap is small next to the coordinates, so NVIDIA Newton checks each plane against the whole primitives, tries a short list of other axes when the first fails, and keeps a band a few float32 steps wide on each side.*

- **The job.** Planar Divide-and-Truncate (DAT) puts one plane between each close vertex-triangle (VT) or edge-edge (EE) pair and lets each side move only on its own side ([[Planar Divide-and-Truncate vs Convex Collision-Free Regions]]). Safety rests entirely on the plane separating the two primitives at the reference positions.
- **What goes wrong.** The DAT paper builds the normal from the closest points, which in exact arithmetic always separates two disjoint convex sets. In float32 the closest point on a 1 cm triangle at 1 m from the origin carries an error near one float32 step, which tilts the normal enough to cut the triangle's far corner once the gap drops below about 35 micrometres (this note's estimate and experiment below).
- **Newton's fix.** Certify a candidate axis by projecting all corners of both primitives onto it and requiring a strictly positive gap. Try the closest-point axis first; if its certified gap is under two band widths, sweep up to 6 axes for VT and 9 for EE in both orientations and keep the widest certified gap ([Newton source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py)).
- **Scale-adaptive band.** Each side keeps an empty half-band of $\varepsilon = \max(10^{-6},\ 4\,\varepsilon_{32}\,S)$ metres, where $S$ is the largest coordinate magnitude of the pair, so the band stays about 4 to 8 float32 steps wide at any distance from the origin.
- **Wrong-side starts.** A vertex that starts inside the band or on the wrong side may move back toward its side but its truncation factor drops to 0 if it would go deeper ([Newton source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py)).
- **Where it is now (Dec 2026).** Shipped in Newton's `SolverVBD` for soft self-contact and opt-in rigid-soft contact via PR 4180. Soft self-contact leaves a pair with no certified plane free for that pass; rigid-soft contact freezes it. No timing for the sweep is published.

## ***The Problem***
---
*DAT's proof of penetration-free motion assumes the division plane really separates the pair. A float32 plane that clips one corner of a triangle breaks that assumption silently, and the error grows with distance from the origin, exactly where large scenes put their geometry.*

- **The proof needs a true separator.** DAT argues that if every vertex of a triangle stays on its side of a plane, the whole triangle does, because the triangle is a convex combination of its vertices ([DAT, Appendix A.1](https://arxiv.org/html/2604.15513)). That only works if the plane separates the whole primitives at the start.
- **The paper's construction.** The normal is $n = \mathrm{normalize}(x_v - c_{v,t})$ for VT and $\mathrm{normalize}(c_{e',e} - c_{e,e'})$ for EE, with $c$ the closest points; "as long as they do not intersect, the division plane can be found by finding the closest point to each other" ([DAT, Sec. 3.3](https://arxiv.org/html/2604.15513)). The paper does not discuss floating-point precision, parallel edges, or touching pairs.
- **Newton's own warning.** The source notes that "subtracting two absolute world-space projections loses a micrometer gap at meter-scale coordinates", and that it observed "nanometer-scale FP32 plane-crossing failures" in its meter-scale examples ([Newton source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py)).
- **Why float32 at all.** The solver runs on GPUs where FP32 throughput far exceeds FP64 on most parts, and every pair is processed every few solver iterations ([[Certified Floating-Point Decisions on GPUs]]; [[Rounding-Error Analysis for GPU Kernels]]).
- **Contact gaps are tiny.** DAT's cloth uses a contact radius of about 0.2 mm, so gaps of tens of micrometres are routine in dense contact ([DAT, Sec. 5.1](https://arxiv.org/html/2604.15513)).

## ***Foundations***
---
*Three facts carry the whole design: a separating plane is checked by projecting corners onto its normal; a float32 closest point has an absolute error tied to the coordinates, not to the gap; and a safety margin has to be measured in float32 steps at the current coordinate size.*

### What a Separating Plane Certifies

For unit axis $n$ pointing from primitive $B$ toward primitive $A$, the **support gap** is

$$\text{gap}(n) = \min_{a \in \text{corners}(A)} n\cdot a \;-\; \max_{b \in \text{corners}(B)} n \cdot b$$

In plain words: project every corner of both primitives onto the axis; the gap is the space between the lowest corner of $A$ and the highest corner of $B$. If $\text{gap}(n) > 0$, any plane perpendicular to $n$ inside that interval separates the primitives, because a triangle or edge projects onto the interval spanned by its corners. This is the separating axis test, restricted to a single axis ([Baraff 1990, Sec. 7](https://w1.graphics.cornell.edu/pubs/1990/Bar90a.pdf): "A separating plane between two objects is a plane such that each object lies in a different half-space of the plane").

Only 4 corners matter for VT (1 plus 3) and 4 for EE (2 plus 2), so one certification is 4 dot products.

### Why the Closest-Point Axis Fails in Float32

In exact arithmetic the closest-point direction always gives a positive support gap for two disjoint convex sets. In float32, the closest point $c$ on a triangle at coordinate size $X$ carries an absolute error $\delta_c$ of roughly one float32 step at $X$, because it is formed as $a + u\,(b-a) + w\,(c-a)$ and the final addition rounds to the grid at $X$. The axis then tilts by about $\delta_c / g$ for gap $g$, and a corner at distance $L$ from the closest point moves along the axis by about $L\,\delta_c / g$. The plane clips that corner when

$$\frac{L\,\delta_c}{g} \gtrsim g \quad\Longleftrightarrow\quad g \lesssim \sqrt{L\,\delta_c}$$

In plain words: the closest-point axis becomes unreliable once the gap is below the geometric mean of the triangle size and the float32 step at that position (this note's derivation).

**Worked example** with $L = 1$ cm and $\varepsilon_{32} = 2^{-23} \approx 1.19\times 10^{-7}$:

| Position $X$ | Float32 step at $X$ | $\sqrt{L\,\delta_c}$ |
|---|---|---|
| 1 m | $1.19 \times 10^{-7}$ m | 35 µm |
| 10 m | $9.5 \times 10^{-7}$ m | 97 µm |
| 100 m | $7.6 \times 10^{-6}$ m | 276 µm |

At 100 m, a cloth vertex hovering 0.1 mm over a 1 cm triangle is already in the unreliable range. The face normal, by contrast, is built from edge vectors $b-a$ and $c-a$, which are differences of nearby float32 values and nearly exact, so its direction error does not grow with $X$.

### An Empty Band Scaled to the Coordinates

A certified gap that is barely positive leaves no room for the rounding in later steps (plane placement, the truncation test, the next detection). Newton keeps an empty half-band of width

$$\varepsilon(S) = \max\!\left(10^{-6},\; 4\,\varepsilon_{32}\,S\right), \qquad S = \max\left(1,\ \max_i \lVert x_i \rVert_\infty\right)$$

on each side of the plane ([Newton `dat_separation_epsilon`](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py)). The source explains the factor: $\varepsilon_{32}\,|S|$ is "between one and two" float32 spacings at $S$, so the band is "roughly four to eight float32 spacings wide".

In plain words: below about 2.1 m the band is a fixed 1 µm; beyond that it grows with the coordinates so it never shrinks to a fraction of a float32 step.

| $S$ | $\varepsilon$ | Float32 steps at $S$ |
|---|---|---|
| 1 m | 1.0 µm | about 8 |
| 10 m | 4.77 µm | about 5 |
| 100 m | 47.7 µm | about 6 |
| 1 km | 477 µm | about 8 |

## ***How We Got Here***
---
*Separating planes are a 1990 idea for rigid convex polyhedra; robust geometry and exact CCD made float rounding a first-class concern in the 2000s and 2010s; DAT in 2026 made one plane per primitive pair the whole safety argument, and Newton added the float32 certification on top.*

- **1990, Baraff.** Separating planes for convex polyhedra, cached between steps: "we cache the face or two edges embedded in the separating plane as a witness", so the new plane "is obtained simply from the old one without the need for any numerical computations"; his Dice run logged 345,793 cache hits and 1,384 misses ([Baraff 1990, Secs. 7 and 9](https://w1.graphics.cornell.edu/pubs/1990/Bar90a.pdf)).
- **1997, Mirtich, V-Clip.** Surveys the approach: Baraff's algorithm "maintains a separating plane that embeds a face of one of the polyhedra, or one edge from each", and "the polyhedra are disjoint if and only if such a separating plane can be found" ([MERL TR-97-05](https://www.merl.com/publications/docs/TR97-05.pdf)).
- **Separating axis test lore.** Edge-edge axes come from cross products, and "when edges or face normals are parallel, we end up with an invalid axis to test" ([Game Physics Cookbook, SAT robustness](https://oreilly.com/library/view/game-physics-cookbook/9781787123663/ch11s09.html)). Newton's EE sweep adds endpoint-to-segment axes for exactly this case.
- **1997 onward, robust predicates.** Shewchuk-style filters certify a sign or fall back to exact arithmetic ([[Certified Floating-Point Decisions on GPUs]]).
- **2012, Brochu, Edwards and Bridson.** Geometrically exact CCD for cloth, a response to float false negatives in VT and EE tests ([Brochu et al. 2012](https://www.cs.ubc.ca/~rbridson/docs/brochu-siggraph2012-ccd.pdf); [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]]).
- **Apr 2026, Divide and Truncate.** Chen, Hsu, Ayman and Macklin define planes from closest points, assume an intersection-free start, and do not discuss precision ([DAT](https://arxiv.org/html/2604.15513)).
- **Late 2026, Newton PR 4180.** "Add rigid-soft Divide-and-Truncate to SolverVBD": soft self-contact division planes are now built from "certified primitive-pair separators", the closest-point axis is "recomputed and certified against the complete VT/EE pair", failures fall back to "a sweep of candidate axes", truncation uses endpoint signs with a "scale-adaptive float32 separation band", and wrong-side vertices "may now recover but can no longer deepen" ([PR 4180](https://github.com/newton-physics/newton/pull/4180), stored copy read Sep 27, 2026).

## ***How It Works***
---
*Per pair, the kernel computes a band width from the coordinates, tries the closest-point axis, sweeps a short list of axes if needed, places the plane with each side keeping at least the band, and then truncates each corner's straight move by endpoint signs. Every step is a handful of float32 dot products, so it fits the one-thread-per-pair layout DAT already uses.*

```mermaid
flowchart TD
    A["VT or EE pair at reference positions"] --> B["S = max(1, largest |coordinate|); eps = max(1e-6, 4 eps32 S)"]
    B --> C["Closest-point axis; certify against all 4 corners"]
    C -->|"gap >= 2 eps"| G["Use it"]
    C -->|"gap < 2 eps or not valid"| D["Sweep: VT 6 axes, EE 9 axes, both signs"]
    D -->|"some gap > 0"| E["Keep the widest certified gap"]
    D -->|"none"| F{"Which contact?"}
    F -->|"soft self-contact"| F1["Leave pair unconstrained this pass"]
    F -->|"rigid-soft mesh row"| F2["Freeze: t = 0 for its particles and body"]
    E --> H["Place plane: lambda from approach speeds, clamp to max(0.05, eps/gap)"]
    G --> H
    H --> I["Per corner: endpoint-sign truncation with the band; atomic min of t"]
```

### Step 1 - Certify One Axis Against Whole Primitives

Newton's `_certify_primitive_pair_separator` normalizes the axis, then measures every projection relative to one corner of the negative-side primitive rather than the world origin, because "subtracting two absolute world-space projections loses a micrometer gap at meter-scale coordinates". It returns the support corners and the gap, and accepts only `gap > 0.0`: "every zero-gap row fails closed", since a vertex can touch a triangle tangentially in its face plane and edges can cross inside a shared plane ([Newton source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py)).

A CUDA rendering of that check (this note's translation of the Warp code):

```cuda
// Certify axis n (unit after normalizing) for A = pos side, B = neg side.
__device__ bool certify(float3 raw_n, const float3* A, int na, const float3* B, int nb,
                        float3& n, float& gap) {
    float len = length(raw_n);
    if (len <= 1e-9f) return false;              // degenerate axis
    n = raw_n / len;
    float3 o = B[0];                             // local origin: a corner of B
    float lowA = dot(n, A[0] - o);
    for (int i = 1; i < na; ++i) lowA = fminf(lowA, dot(n, A[i] - o));
    float highB = 0.f;                           // B[0] projects to exactly 0
    for (int i = 1; i < nb; ++i) highB = fmaxf(highB, dot(n, B[i] - o));
    gap = lowA - highB;
    return gap > 0.f;                            // strict: touching fails closed
}
```

- **`len <= 1e-9f`**: an axis from a near-zero cross product or coincident points has no direction to trust; Newton uses the same 1e-9 length floor.
- **`o = B[0]`**: every difference `A[i] - o` is between nearby coordinates, so the subtraction is close to exact (Sterbenz's lemma when the values are within a factor of two), and the dot products then work on small numbers.
- **`lowA`, `highB`**: the lowest corner of $A$ and highest corner of $B$ along $n$; the gap between them is the support gap.
- **`gap > 0.f`**: zero counts as failure, so a pair lying in a shared plane is never certified.

### Step 2 - The Candidate-Axis Sweep

If the closest-point axis is invalid or its gap is below $2\varepsilon$, Newton tests a fixed list in both orientations and keeps the widest certified gap ([`find_vertex_triangle_separator`, `find_edge_edge_separator`](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py)):

| Pair | Candidates | Why each helps |
|---|---|---|
| VT | 0: closest-point axis (recomputed) | Correct in exact arithmetic; cheapest when the gap is comfortable |
| VT | 1: face normal | Built from edge vectors, so its error does not grow with distance from the origin |
| VT | 2 to 4: face normal crossed with edges AB, AC, BC | In-plane axes for a vertex beside an edge, outside the face's prism |
| VT | 5: caller's normal hint | Rigid-soft passes the collision pipeline's normal; soft self-contact passes zero (skipped) |
| EE | 0: closest-point axis from Warp's segment-segment routine | As above |
| EE | 1: normalized edge cross product | Classic SAT edge axis; rejected when the relative sine is under $10^{-4}$ |
| EE | 2 to 5: each endpoint to the other segment | Works for near-parallel edges, where the cross product is useless |
| EE | 6, 7: closest axis with each edge's direction removed | Keeps the axis perpendicular to one edge when the closest points are ill-conditioned |
| EE | 8: caller's normal hint | As for VT |

Two details matter for float32. The edge cross product is normalized only when $\lVert e_0 \times e_1 \rVert^2 > 10^{-8}\,\lVert e_0\rVert^2 \lVert e_1\rVert^2$, a relative sine of $10^{-4}$, because below that "the cross product is too poorly conditioned to normalize reliably in float32". And the endpoint-to-segment projections start "from the numerically nearer endpoint", which keeps the rounding of the projection small ([Newton source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py)).

This is the same idea as Baraff's witness: a face or a pair of edges defines the plane. The difference is that Newton recomputes it every detection and checks it numerically instead of caching it.

### Step 3 - Place the Plane and Keep the Band

With a certified axis $n$, support corner $b^\ast$ of the negative side and gap $g$, `place_dat_division_plane` puts the plane at $b^\ast + \lambda g\, n$ with

$$\lambda = \frac{\delta_-}{\delta_+ + \delta_-}, \qquad \lambda \leftarrow \mathrm{clamp}\!\left(\lambda,\; m,\; 1-m\right), \quad m = \max\!\left(0.05,\ \frac{\varepsilon}{g}\right)$$

where $\delta_\pm$ are the largest approach speeds of each side along $n$; if $g < 2\varepsilon$, $\lambda$ stays at 0.5 because "the midpoint maximizes the available clearance even though the full band cannot fit" ([Newton source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py)).

In plain words: each side keeps at least 5% of the gap and at least one band width, so after placement both reference supports sit at least $\varepsilon$ from the plane whenever the gap allows.

**Worked example.** Gap 10 µm at $S = 1$ m, so $\varepsilon = 1$ µm and $m = \max(0.05, 0.1) = 0.1$. A still triangle and a vertex falling fast give raw $\lambda = 0$, clamped to 0.1: the plane sits 1 µm above the triangle's highest corner. The vertex may approach to $\varepsilon$ beyond the plane, i.e. 2 µm above the triangle, so it can close 8 µm of the 10 µm gap before $\gamma_r$. Without the band ($m = 0.05$) it could close 9.5 µm but would end 0.5 µm from the triangle, about 4 float32 steps.

### Step 4 - Wrong-Side Starts Recover but Never Deepen

`planar_truncation_t` measures each corner's signed distance to the plane minus the band, $s_0 = n\cdot(x - d) - \varepsilon$, and $s_1 = s_0 + n\cdot\Delta x$ after the full move:

| Start | End | Result |
|---|---|---|
| $s_0 \ge 0$ | $s_1 \ge 0$ | $t = 1$, whole move |
| $s_0 \ge 0$ | $s_1 < 0$ | $t = \gamma_r \cdot s_0/(s_0 - s_1)$, stop before the band |
| $s_0 < 0$ | $s_1 \ge s_0$ | $t = 1$, moving back toward its side is allowed |
| $s_0 < 0$ | $s_1 < s_0$ | $t = 0$, no move this pass |

([Newton source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py)). The decision uses endpoint signs, "rather than an absolute displacement tolerance", so no fixed length threshold has to fit every scene scale. Each corner's $t$ goes into a per-particle `atomic_min`, skipped when $t \ge 1$, with $-0$ turned into $+0$ "so ties have identical bits" ([particle kernels](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/particle_vbd_kernels.py); [[CUDA Memory Model and Atomics]]).

**Worked example, a gap too small for the band.** Gap 1 µm at $S = 1$ m, $\varepsilon = 1$ µm. The gap is under $2\varepsilon$, so the plane sits at the midpoint, 0.5 µm from each support. Both supports start at $s_0 = 0.5 - 1 = -0.5$ µm: both count as wrong-side starts. Either side may move away from the other in full; any move toward the other gets $t = 0$. The pair can only open up until the next detection, which is the safe direction.

For rigid bodies the path curves, so endpoint signs are not enough: "an arc can first worsen and then recover". A rigid row that starts inside the band is released only if its end is no worse and an interval bound proves the signed distance never increases along the whole arc; crossings are bracketed by 8 samples and 16 bisections, with an optional interval-arithmetic check of the whole prefix that "expand[s] a correctly rounded float32 result by one ULP" and pads sine and cosine by 4 ULPs ([Newton source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py); [interval_arithmetic.py](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/interval_arithmetic.py); [[Bracketed TOI Root Finders on GPUs]]).

### When No Separator Exists

The two contact paths handle a failed sweep in opposite ways:

| Path | On failure | Stated reason |
|---|---|---|
| Soft self-contact (cloth VT and EE) | Pair left unconstrained for this pass | DAT "cannot tell which side is safe"; "freezing it would pin both edges at the reference indefinitely. Contact forces separate it and a later detection certifies a separator" ([particle kernels](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/particle_vbd_kernels.py)) |
| Rigid-soft mesh rows | Warning printed; $t = 0$ for the row's particles and body | "A failed dense row must not silently become a no-op: preserve the reference configuration until a valid separator is available" ([Newton source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py)); docs: "the affected primitives freeze" ([SolverVBD docs](https://newton-physics.github.io/newton/latest/api/_generated/newton.solvers.SolverVBD.html)) |

PR 4180 lists the soft-side choice as a behaviour change to shipped self-contact DAT ([PR 4180](https://github.com/newton-physics/newton/pull/4180)). The rigid-soft docs also state the method "requires initially separated geometry" and "is not a general initial-penetration recovery method".

### A Float32 Experiment

To see how often the closest-point axis fails, this note ran a small NumPy 2.5 experiment: random 1 cm triangles in random orientations at coordinate offset $X$, a vertex at gap $g$ above a random interior point, all rounded to float32. The closest point uses the same Ericson-style region test that Newton's `triangle_closest_point` uses ([Newton geometry kernels](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/geometry/kernels.py)). "Valid" means the float32 axis has a positive support gap when checked in float64 on the float32 inputs. 3,000 trials per row.

| $X$ | $g$ | Closest-point axis valid | Face axis valid | Face axis gap $\ge 2\varepsilon$ |
|---|---|---|---|---|
| 1 m | 100 µm | 99.6% | 100% | 100% |
| 1 m | 10 µm | 31.3% | 100% | 100% |
| 1 m | 1 µm | 0.1% | 100% | 0% (band does not fit) |
| 10 m | 100 µm | 98.1% | 100% | 100% |
| 10 m | 10 µm | 1.6% | 100% | 91.6% |
| 100 m | 100 µm | 37.7% | 100% | 95.6% |
| 100 m | 10 µm | 0.1% | 100% | 0% |

What it shows:

- **The threshold matches the estimate.** Failures start near $\sqrt{L\,\delta_c}$: 35 µm at 1 m, 276 µm at 100 m.
- **The fallback matters most in exactly the cases that need it.** For a vertex over the face interior, the face normal is valid in every trial.
- **Float32 certification is rarely fooled.** Using the vertex-relative projections, the float32 gap claimed positive while the float64 check said otherwise in at most 0.07% of trials, all with gaps far below the band; none passed the $2\varepsilon$ gate. That is why Newton returns early only at $2\varepsilon$ and treats smaller certified gaps with the midpoint rule.

Limits: this covers only the face-interior VT case, uses NumPy's float32 rather than Warp's CUDA code, and does not test EE pairs. It is evidence for the mechanism, not a measurement of Newton.

### Cost vs a Plain Closest-Point Plane

No timing of the sweep is published. PR 4180 says the single-color example's frame time is "unchanged", without the figure ([PR 4180](https://github.com/newton-physics/newton/pull/4180)). Counting the work (this note's estimate from the source):

| Path | VT | EE |
|---|---|---|
| Plain closest-point plane (DAT paper) | Closest point, 1 normalize | Segment-segment closest points, 1 normalize |
| Certified, fast path | + 1 certification (4 dot products) | + up to 2 certifications |
| Certified, full sweep (worst case) | + 12 more certifications, 3 cross products | + 16 more certifications, 1 cross product, 4 endpoint projections |

Each certification is about 4 vector subtractions, 4 dot products and a normalize, so the worst case is roughly 50 to 70 dot products per pair against about 4 for the plain plane. In a GPU kernel the cost that matters is divergence: Newton assigns 4 threads to each primitive's collision list ([particle kernels](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/particle_vbd_kernels.py)), so a warp runs the sweep whenever any of its lanes needs it ([[Warp Divergence and Warp-Level Primitives]]).

A rough model: per pass, extra time $\approx N_{\text{pairs}} \cdot c_{\text{cert}} + N_{\text{warps with a fallback lane}} \cdot 13\,c_{\text{cert}}$ for VT. From the experiment, fallbacks are rare when gaps are large next to $\sqrt{L\,\delta_c}$ and common in tight contact far from the origin. Planar truncation was 12.8% of a cloth-twist frame in the DAT paper's measurements ([DAT, Fig. 5](https://arxiv.org/html/2604.15513)), so even doubling it would add about 13% to a frame; that is an upper-bound estimate, not a measurement.

## ***Where It Is Now***
---
*As of December 2026, certified separators are in NVIDIA Newton's main branch for every Planar-DAT path, with a float32 band, a candidate sweep and opposite failure policies for soft and rigid contact. The DAT paper itself still describes plain closest-point planes, and this run found no other published penetration-free solver that states a float32 separator check.*

- **Newton (main branch, source read Dec 20, 2026; docs 1.10.0.dev0).** Soft self-contact VT and EE planes are certified; rigid-soft BVH rows (VT, TV and EE) use the same finder with the collision pipeline's normal as a ninth or sixth candidate; analytic SDF rows have "no complete rigid primitive" and keep their stored point and normal, with an existing penetration clamped to a zero plane gap ([Newton source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py)).
- **Defaults.** `dat_conservative_bound_relaxation = 0.85`; `rigid_soft_enable_dat = False`; `rigid_soft_dat_use_interval_arithmetic = False`, marked experimental; per-detection motion budget 0.5 x relaxation x the query radius ([SolverVBD docs](https://newton-physics.github.io/newton/latest/api/_generated/newton.solvers.SolverVBD.html)).
- **Tests.** PR 4180 adds `TestVBDRigidDAT` (planar endpoint-sign rules, division-plane extremes, a sphere drop with a DAT-off control) and interval-arithmetic tests for "nextafter parity, interval containment"; its example asserts "< 1e-4 m" penetration over 300 frames ([PR 4180](https://github.com/newton-physics/newton/pull/4180)).
- **Determinism.** The PR reports eager runs differing by about 1e-3 m run to run on an RTX 6000 Ada even in `DeterministicMode.RUN_TO_RUN`, and graph-capture replays matching eager runs within 1e-2 m ([PR 4180](https://github.com/newton-physics/newton/pull/4180); [[Deterministic and Batch-Invariant Kernels]]).
- **Other methods.** CCFR, the CPU alternative to Planar-DAT, builds planes from mass-weighted closest points and names single precision as open ([[Planar Divide-and-Truncate vs Convex Collision-Free Regions]]). Exact and inclusion-based CCD handle float error inside the time-of-impact test instead ([[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]]).

## ***Trade-offs & Open Problems***
---
*The certification makes each plane trustworthy in float32 with a small, bounded amount of extra work, but "certified" here means checked against all corners in float32 with a margin, not proven in exact arithmetic, and the failure policies trade motion against safety in ways nobody has measured.*

| Choice | Gains | Costs |
|---|---|---|
| Check every corner, not just the closest point | Catches tilted normals and touching pairs | 4 more dot products per pair |
| Candidate sweep | Recovers a valid plane in tight, far-from-origin contact | Up to about 13 to 18 certifications; warp divergence |
| Widest certified gap wins | Most room for motion and rounding | Plane may not be perpendicular to the closest direction, so it can be tighter for one side's motion |
| Scale-adaptive band | Margin stays several float32 steps at any position | Up to 477 µm of unusable gap at 1 km from the origin |
| Endpoint-sign truncation | No scene-dependent tolerance | $t = 0$ freezes a corner for the whole pass if it would deepen |
| Soft self-contact: free on failure | No permanent pinning | That pair has no DAT guarantee for the pass; forces must separate it |
| Rigid-soft: freeze on failure | Never silently drops a constraint | Can stall a body until a separator appears |

**Open problems:**

- **Certified in float32, not exactly.** The gap test itself rounds; Newton relies on the $2\varepsilon$ gate and the band rather than an error bound or an exact fallback. A Shewchuk-style filter on the support gap would make it a proof ([[Certified Floating-Point Decisions on GPUs]]; [[Interval Arithmetic on GPUs]]).
- **No published cost.** Nobody reports how often the sweep runs or what it costs per frame on a large cloth scene.
- **Origin placement.** The band grows with distance from the world origin; scenes far from it lose usable gap. Recentering coordinates per island or per contact would keep the band at 1 µm.
- **Coherence.** Baraff cached the witness feature between steps; Newton recomputes every detection. Caching the winning candidate index could skip most of the sweep.
- **Projection methods.** A projection-based alternative such as CCFR needs the same certified planes, and float32 projection adds its own active-set sign decisions ([[Warp-Friendly Projection onto Small Polytopes]]).

## ***Resources***
---
*Newton's source is the primary reference, because the certification lives in code comments rather than a paper; Baraff and Mirtich give the separating-plane background.*

- [Newton `rigid_vbd_kernels.py`](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py): `dat_separation_epsilon`, `_certify_primitive_pair_separator`, `find_vertex_triangle_separator`, `find_edge_edge_separator`, `place_dat_division_plane`, `planar_truncation_t`, rigid trajectory truncation (read Dec 20, 2026).
- [Newton `particle_vbd_kernels.py`](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/particle_vbd_kernels.py): soft self-contact plane builders and the per-pair truncation kernel.
- [Newton `interval_arithmetic.py`](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/interval_arithmetic.py): one-ULP interval enclosures for rigid arcs.
- [Newton geometry `kernels.py`](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/geometry/kernels.py): the triangle closest-point routine.
- [Newton PR 4180](https://github.com/newton-physics/newton/pull/4180): rigid-soft DAT and the move to certified separators.
- [SolverVBD documentation](https://newton-physics.github.io/newton/latest/api/_generated/newton.solvers.SolverVBD.html): DAT parameters and limits.
- [Chen, Hsu, Ayman and Macklin, Divide and Truncate (arXiv 2604.15513)](https://arxiv.org/html/2604.15513).
- [Baraff, Curved Surfaces and Coherence for Non-Penetrating Rigid Body Simulation (SIGGRAPH 1990)](https://w1.graphics.cornell.edu/pubs/1990/Bar90a.pdf).
- [Mirtich, V-Clip (MERL TR-97-05)](https://www.merl.com/publications/docs/TR97-05.pdf).
- [Game Physics Cookbook, Robustness of the Separating Axis Theorem](https://oreilly.com/library/view/game-physics-cookbook/9781787123663/ch11s09.html).
- [Brochu, Edwards and Bridson, Efficient Geometrically Exact Continuous Collision Detection (SIGGRAPH 2012)](https://www.cs.ubc.ca/~rbridson/docs/brochu-siggraph2012-ccd.pdf).

## ***Related Notes***
---
*Start with the Planar-DAT comparison for where these planes are used, then the floating-point notes for the general tools.*

- [[Planar Divide-and-Truncate vs Convex Collision-Free Regions]] — where the planes are used and how moves are truncated.
- [[Per-Vertex Displacement Bounds Instead of Global CCD]] — the isotropic OGC bound DAT replaces.
- [[Certified Floating-Point Decisions on GPUs]] — filters with exact fallback for signs like the support gap.
- [[Rounding-Error Analysis for GPU Kernels]] — how float32 error grows in dot products and differences.
- [[Interval Arithmetic on GPUs]] — Planned: directed rounding for interval enclosures like Newton's rigid arcs.
- [[Bracketed TOI Root Finders on GPUs]] — sampling and bisection for curved trajectories.
- [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]] — the CCD alternative and its float handling.
- [[Warp-Friendly Projection onto Small Polytopes]] — projecting onto the regions these planes cut out.
- [[Warp Divergence and Warp-Level Primitives]] — why a rare fallback can still slow a warp.
- [[CUDA Memory Model and Atomics]] — the per-particle `atomic_min` of truncation factors.
- [[Deterministic and Batch-Invariant Kernels]] — run-to-run differences in atomic-heavy solvers.
- [[Colored Gauss-Seidel in GPU Physics Solvers]] — the VBD coloring that schedules truncation passes.
- [[GPU Rigid-Body Contact Manifolds and Persistence]] — caching contact features across steps, the modern form of Baraff's witness.
- [[Cubic Barrier and Dynamic Contact Stiffness]] — A full contact solver in float32: where tiny gaps run out of digits.
- [[Conservative FP32 Rejection Before FP64 Tests]] — The same projection idea used to drop far pairs, with FP64 behind it.
