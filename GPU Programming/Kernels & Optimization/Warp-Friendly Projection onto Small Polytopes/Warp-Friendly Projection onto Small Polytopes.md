---
tags:
  - gpu-programming
  - kernels-optimization
  - convex-projection
  - active-set
  - warp-divergence
  - physics-simulation
  - xpbd
  - penetration-free
aliases:
  - Projection onto Few Half-Spaces
  - Per-Thread Polytope Projection
  - Small Active-Set Projection
status: complete
sources:
  - https://arxiv.org/pdf/2607.26901
  - https://arxiv.org/html/2604.15513
  - https://arxiv.org/pdf/2606.08255
  - https://users.ime.usp.br/~egbirgin/publications/brsurveydy.pdf
  - https://en.wikipedia.org/wiki/Dykstra%27s_projection_algorithm
  - https://arxiv.org/pdf/1605.01418
  - https://econpapers.repec.org/RePEc:wly:navlog:v:4:y:1957:i:1:p:79-85
  - https://portal.mardi4nfdi.de/wiki/Publication:59165
  - https://portal.mardi4nfdi.de/wiki/Item:Q874996
  - https://alecjacobson.com/seminar/mueller-et-al-2007.pdf
  - https://matthias-research.github.io/pages/publications/XPBD.pdf
  - https://en.wikipedia.org/wiki/Gilbert%E2%80%93Johnson%E2%80%93Keerthi_distance_algorithm
  - https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py
  - https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/particle_vbd_kernels.py
  - https://docs.nvidia.com/cuda/archive/13.3.1/cuda-programming-guide/02-basics/writing-cuda-kernels.html
  - https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000.md
created: 2026-12-20
updated: 2026-12-20
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The KKT Test That Decides Every Method|The KKT Test That Decides Every Method]]
    - [[#Why Three Planes Is the Magic Number in 3D|Why Three Planes Is the Magic Number in 3D]]
    - [[#Feasible Point vs Closest Point|Feasible Point vs Closest Point]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Four Ways to Project|Four Ways to Project]]
    - [[#A Two-Plane Example Where Shortcuts Fail|A Two-Plane Example Where Shortcuts Fail]]
    - [[#How Often the Shortcuts Fail - A Synthetic Test|How Often the Shortcuts Fail: A Synthetic Test]]
    - [[#Zigzag in a Sharp Wedge|Zigzag in a Sharp Wedge]]
    - [[#A Warp-Uniform Kernel for Up to Three Planes|A Warp-Uniform Kernel for Up to Three Planes]]
    - [[#Registers, Divergence and Memory|Registers, Divergence and Memory]]
    - [[#Weighted Metrics and Curved Sets|Weighted Metrics and Curved Sets]]
    - [[#More Than Three Planes|More Than Three Planes]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Projecting a point onto the intersection of one to three half-spaces is a tiny quadratic program that a single GPU thread can solve exactly in closed form by testing at most seven candidate active sets. The hard parts are not the arithmetic but picking the right active set, keeping a warp from waiting on its slowest lane, and staying robust in float32.*

- **The task.** Find the point of $\mathcal{K} = \{x : n_i \cdot x \ge c_i,\ i = 1..m\}$ closest to a proposed point $p$. In contact solvers $p$ is a vertex's proposed position and each half-space comes from one nearby pair ([[Planar Divide-and-Truncate vs Convex Collision-Free Regions]]).
- **Exact rule.** A candidate built from an active set $\mathcal{A}$ is the projection if and only if it satisfies every plane and all its multipliers are non-negative ([Goela 2026, Theorem 1](https://arxiv.org/pdf/2606.08255)). In 3D with $m \le 3$ that means at most $2^3 - 1 = 7$ candidates, each a 1x1, 2x2 or 3x3 solve.
- **Shortcuts that fail.** Projecting onto all initially violated planes at once was wrong in 48% of this note's random three-plane cases; one sweep of successive projection (what PBD does per contact) was more than 1% off in 63%; a deepest-first incremental projection like CCFR's was wrong in 4.7% (this note's experiment, synthetic geometry).
- **Iterative exact methods.** Dykstra's method finds the true projection; on half-spaces it is Hildreth's 1957 method ([Birgin and Raydan](https://users.ime.usp.br/~egbirgin/publications/brsurveydy.pdf)). It converges only linearly, and in a sharp wedge successive projection needs about $\ln(0.01)/\ln\cos^2\theta$ sweeps for 1%: 150 sweeps at 10°.
- **GPU shape.** Use warp votes so a warp only runs the two- and three-plane paths if some lane needs them, keep plane arrays in registers with full unrolling ([CUDA Programming Guide](https://docs.nvidia.com/cuda/archive/13.3.1/cuda-programming-guide/02-basics/writing-cuda-kernels.html)), and compute $\lVert n_i \times n_j \rVert^2$ rather than $1 - (n_i \cdot n_j)^2$. Streaming 72 bytes per vertex makes the pass memory-bound by about 17x on an RTX PRO 6000 Blackwell (this note's estimate).
- **Where it is now (Dec 2026).** Newton's VBD solver truncates along the ray instead of projecting, after DAT's per-vertex Dykstra baseline ran about 50x slower ([DAT](https://arxiv.org/html/2604.15513)); CCFR projects with Plesník's finite method on a CPU ([CCFR](https://arxiv.org/pdf/2607.26901)). No published GPU kernel times an exact small-polytope projection per vertex.

## ***The Problem***
---
*Penetration-free contact solvers cut each vertex's allowed motion down to a small convex polytope, one plane per nearby pair. Bringing a proposed move back inside that polytope is a projection, and the obvious ways to do it are either wrong, slow to converge, or divergent across a warp.*

- **Where the polytopes come from.** Planar Divide-and-Truncate puts one division plane between each close vertex-triangle or edge-edge pair; Convex Collision-Free Regions builds one half-space per vertex-face, edge-edge or face-vertex constraint. A vertex's allowed region is the intersection, which is convex ([DAT](https://arxiv.org/html/2604.15513); [CCFR, Eqs. 2 and 3](https://arxiv.org/pdf/2607.26901)).
- **Why project rather than truncate.** Truncation shortens the whole move at the first plane it hits, sliding part included. The orthogonal projection keeps the sliding part and gives up only the depth ([[Planar Divide-and-Truncate vs Convex Collision-Free Regions]]).
- **Why it is not free.** DAT tried projection with Dykstra's alternating method per vertex in the Hessian metric and measured "~50× overhead compared to truncation"; a global version "never" finished one iteration in their test ([DAT, Secs. 3.4 and 5.1](https://arxiv.org/html/2604.15513)).
- **Why correctness is subtle.** The CCFR authors note that iterative corrections "do not guarantee that previously satisfied constraints remain satisfied" and "can suffer from slow convergence or 'zigzagging' behavior", so they use Plesník's finite method instead ([CCFR, Sec. 3](https://arxiv.org/pdf/2607.26901)). Plesník's method needed an extra $\varepsilon$ retraction because it "is predicated on exact arithmetic".
- **The GPU question.** Can each thread do an exact projection with a fixed, small amount of work, so that a warp of 32 vertices does not wait for the one vertex wedged into a corner ([[Warp Divergence and Warp-Level Primitives]])?

## ***Foundations***
---
*Three facts make the topic tractable: a projection is fully characterized by a short KKT test, three planes are the most that can bind at a point in 3D, and an algorithm that finds a feasible point is not the same as one that finds the closest point.*

### The KKT Test That Decides Every Method

The projection solves

$$\min_x \tfrac12 \lVert x - p \rVert^2 \quad \text{s.t.} \quad n_i \cdot x \ge c_i,\ i = 1..m$$

with unit normals $n_i$. Define each plane's violation $r_i = c_i - n_i \cdot p$ (positive means $p$ is outside plane $i$). For a chosen active set $\mathcal{A}$, force those planes to hold with equality:

$$x_{\mathcal{A}} = p + \sum_{i \in \mathcal{A}} \lambda_i n_i, \qquad G_{\mathcal{A}} \lambda_{\mathcal{A}} = r_{\mathcal{A}}, \qquad (G_{\mathcal{A}})_{ij} = n_i \cdot n_j$$

$x_{\mathcal{A}}$ is the projection exactly when two checks pass ([Goela 2026, Theorem 1](https://arxiv.org/pdf/2606.08255)):

1. **Primal:** $n_j \cdot x_{\mathcal{A}} \ge c_j$ for every plane, active or not.
2. **Dual:** $\lambda_i \ge 0$ for every active plane.

In plain words: the candidate must be inside the polytope, and every plane in the active set must be pushing the point outward, never pulling it back. A candidate can pass the first check and fail the second; the paper's own two-obstacle example fails "because of dual infeasibility, not primal infeasibility".

For one plane, $G = 1$ and $\lambda_i = r_i$, so the dual check is just $r_i > 0$. For two planes with $g = n_1 \cdot n_2$:

$$\lambda_1 = \frac{r_1 - g\,r_2}{1 - g^2}, \qquad \lambda_2 = \frac{r_2 - g\,r_1}{1 - g^2}$$

For three independent planes, all three bind and $x$ is their intersection point; $\lambda$ follows from $\sum \lambda_i n_i = x - p$.

### Why Three Planes Is the Magic Number in 3D

- **Independent planes.** In $\mathbb{R}^3$ at most three normals are linearly independent, so a non-degenerate optimum has at most three active planes (this note's reading; CCFR makes the same point implicitly by skipping constraints whose new direction is near zero, [CCFR, Algorithm 1](https://arxiv.org/pdf/2607.26901)).
- **Enumeration size.** With $m$ planes, the candidate sets of size at most three number $\sum_{k=0}^{3} \binom{m}{k}$: 8 for $m = 3$ (including "no plane"), 42 for $m = 6$ and 93 for $m = 8$. Goela's search enumerates exactly these subsets and notes it "grows quickly" ([Goela, Algorithm 2](https://arxiv.org/pdf/2606.08255)).
- **Uniqueness.** The objective is strictly convex, so exactly one point passes both checks; in non-degenerate cases exactly one active set does. That is what makes a fixed-order, branch-light test safe: the order of testing does not change the answer.

### Feasible Point vs Closest Point

| Method family | Returns | Example |
|---|---|---|
| Alternating or successive projection | Some point in $\mathcal{K}$ | "gives some arbitrary point in this intersection" ([Wikipedia, Dykstra](https://en.wikipedia.org/wiki/Dykstra%27s_projection_algorithm)) |
| Relaxation for linear inequalities | Some point in $\mathcal{K}$, linear convergence | Agmon; Motzkin and Schoenberg, 1954 ([De Loera et al.](https://arxiv.org/pdf/1605.01418)) |
| Dykstra / Hildreth | The projection of $p$ onto $\mathcal{K}$, in the limit | "the projection of r onto the intersection" ([Wikipedia, Dykstra](https://en.wikipedia.org/wiki/Dykstra%27s_projection_algorithm)) |
| Active-set enumeration, Goldfarb-Idnani, Plesník | The projection, in finitely many steps | [Goela](https://arxiv.org/pdf/2606.08255); [Goldfarb and Idnani](https://portal.mardi4nfdi.de/wiki/Publication:59165); [CCFR](https://arxiv.org/pdf/2607.26901) |

For a solver, "some feasible point" is safe (no penetration) but throws away motion and depends on the order of planes. Birgin and Raydan put it bluntly: for finding the projection, von Neumann's alternating method "is not useful", because "the limit point need not be the closest in the intersection" ([Birgin and Raydan](https://users.ime.usp.br/~egbirgin/publications/brsurveydy.pdf)).

## ***How We Got Here***
---
*The mathematics is from the 1950s to the 1980s; the GPU question is from 2026, when two contact papers needed per-vertex projection and chose opposite answers.*

- **1937, Kaczmarz.** Alternating projections onto the hyperplanes of a linear system ([De Loera et al., references](https://arxiv.org/pdf/1605.01418)).
- **1954, Agmon; Motzkin and Schoenberg.** The relaxation method for linear inequalities: project onto a violated half-space, repeat; converges linearly to a feasible point (Canadian J. Math. 6, pp. 382 to 404) ([De Loera et al.](https://arxiv.org/pdf/1605.01418)).
- **1957, Hildreth.** "A quadratic programming procedure", Naval Research Logistics Quarterly 4(1):79 to 85: dual coordinate updates that do converge to the projection ([RePEc record](https://econpapers.repec.org/RePEc:wly:navlog:v:4:y:1957:i:1:p:79-85)).
- **1983, Dykstra; 1986, Boyle and Dykstra.** A correction term per set that turns alternating projection into a projection method; for linear inequalities it reduces to Hildreth's method (Iusem and De Pierro, 1990), with a linear rate on polyhedra (Deutsch and Hundal, 1994) ([Birgin and Raydan](https://users.ime.usp.br/~egbirgin/publications/brsurveydy.pdf)).
- **1983, Goldfarb and Idnani.** "A numerically stable dual method for solving strictly convex quadratic programs", Mathematical Programming: add the most violated constraint, drop ones with negative multipliers ([MaRDI](https://portal.mardi4nfdi.de/wiki/Publication:59165)).
- **2006, Position Based Dynamics.** Müller et al. project "each constraint independently one after the other"; for an inequality "the projection is only performed if C < 0", weighted by inverse masses ([PBD, VRIPHYS 2006](https://alecjacobson.com/seminar/mueller-et-al-2007.pdf)). For contacts on one vertex this is successive projection.
- **2007, Plesník.** A direct method for the projection onto an affine subspace ([MaRDI](https://portal.mardi4nfdi.de/wiki/Item:Q874996)).
- **2016, XPBD.** Macklin, Müller and Chentanez keep contacts "exactly as in the original PBD method" and use Jacobi iteration for their 3D GPU results ([XPBD, MIG 2016](https://matthias-research.github.io/pages/publications/XPBD.pdf)).
- **2017, Montanari et al.** Signed volumes for GJK's distance subalgorithm, the same "test the faces of a tiny simplex" pattern for closest points, about 10% faster and avoiding "the multiplication of potentially small quantities" ([Wikipedia, GJK](https://en.wikipedia.org/wiki/Gilbert%E2%80%93Johnson%E2%80%93Keerthi_distance_algorithm)).
- **Apr 2026, Divide and Truncate.** Per-vertex Dykstra projection as the "DAP" baseline, about 50x slower than truncation; Planar-DAT chosen ([DAT](https://arxiv.org/html/2604.15513)).
- **Jun 2026, Goela.** Exactness certificates for closed-form projections in control-barrier safety filters, 38.6x faster than a QP solver on one CPU example ([arXiv 2606.08255](https://arxiv.org/pdf/2606.08255)).
- **Jul 2026, Convex Collision-Free Regions.** Plesník's method per vertex inside XPBD, CPU only ([CCFR](https://arxiv.org/pdf/2607.26901)).

## ***How It Works***
---
*All exact methods compute the same point and differ in how they find the active set; the inexact ones differ in which feasible point they land on. On a GPU the winner for one to three planes is a fixed enumeration with warp-level early exits.*

### Four Ways to Project

| Method | Per-thread work | Exact? | Iterations | GPU behavior |
|---|---|---|---|---|
| Successive projection (PBD, relaxation) | One dot and one update per violated plane per sweep | No: order-dependent feasible point | Until feasible; zigzags in sharp wedges | Variable trip count; tiny state |
| Dykstra / Hildreth | Same as above plus one stored scalar $\lambda_i$ per plane | Yes, in the limit | Linear rate; can be thousands of sweeps | Variable trip count; $m$ extra registers |
| Plesník (CCFR variant) | Sorted constraints, incremental orthogonal directions | Exact for the affine set it builds; see the test below | Finite; "often" one outer pass | Sort plus variable-length loop |
| Active-set enumeration | Up to 7 small solves for $m \le 3$ | Yes, with the KKT test | Fixed bound | Fixed work possible; warp votes cut it |

Hildreth's update in this setting, as this note writes it, is projected Gauss-Seidel on the multipliers:

$$\lambda_i \leftarrow \max\!\Big(0,\ \lambda_i + \tfrac{1}{G_{ii}}\big(r_i - \textstyle\sum_j G_{ij}\lambda_j\big)\Big), \qquad x = p + \textstyle\sum_i \lambda_i n_i$$

In plain words: each plane keeps a running push $\lambda_i$; a sweep raises a plane's push if the point is still outside it and lowers it (never below zero) if the point is too far inside. That last part, letting a plane let go, is what plain successive projection lacks, and it is why Dykstra reaches the closest point. The same projected Gauss-Seidel shape runs rigid-body contact solvers ([[Colored Gauss-Seidel in GPU Physics Solvers]]).

### A Two-Plane Example Where Shortcuts Fail

Take the half-planes $y \ge 0$ and $(x + y)/\sqrt2 \ge 0$ (a 135° wedge) and the proposed point $p = (-3, -0.5)$. Both planes are violated: $r_1 = 0.5$, $r_2 = 2.475$.

| Method | Result | Distance from $p$ | Correct? |
|---|---|---|---|
| Project onto both violated planes (violated-set correction) | $(0, 0)$, with $\lambda_1 = -2.5$ | 3.04 | No: dual check fails |
| Successive, plane 1 then plane 2 | $(-1.5, 1.5)$ | 2.50 | No: feasible, not closest |
| Successive, plane 2 then plane 1 | $(-1.25, 1.25)$ | 2.475 | Yes, by luck of order |
| Deepest first (CCFR-style) | Plane 2 first, plane 1 then satisfied: $(-1.25, 1.25)$ | 2.475 | Yes |
| Enumeration with KKT test | Single plane 2 passes both checks | 2.475 | Yes |

All numbers are this note's. The violated-set answer is feasible but 23% farther than needed; the negative $\lambda_1$ says plane 1 should not be in the active set. For two unit-normal planes, deepest-first is always exact in non-degenerate cases: if the shallower plane alone were optimal, projecting onto it would need $r_B\,g \ge r_A$ with $g \le 1$ and $r_B < r_A$, which is impossible (this note's derivation). With three planes that argument breaks.

### How Often the Shortcuts Fail - A Synthetic Test

This note's experiment: 17,584 random cases in 3D, three planes with random unit normals and offsets, $p$ outside at least one plane, the exact answer from full enumeration. It is a stress test, not contact data: real contact polytopes usually have zero or one active plane.

| Shortcut | Wrong (not the closest point) | Notes |
|---|---|---|
| Project onto all initially violated planes | 48% (3,472-case run) | 56% of the wrong answers also penetrate a plane |
| One sweep of successive projection | 63% more than 1% off | Median 11% relative error |
| Deepest-first incremental affine projection, up to 5 outer passes (CCFR-style, this note's reimplementation) | 4.7% | Median 7% farther than optimal among the wrong ones; 0.04% left infeasible |
| Dykstra / Hildreth to $10^{-4}$ relative error | Exact in the limit | Median 4 sweeps, 90th percentile 56, 99th percentile about 3,900; 7% need 100 or more |

The case mix: 43% of cases had one violated plane, 42% two, 14% three, and the exact active set had the same size distribution. The long Dykstra tail comes from nearly parallel planes. The CCFR row is a reimplementation of the idea in its Algorithm 2, not the authors' code, which "will be made available" ([CCFR](https://arxiv.org/pdf/2607.26901)).

### Zigzag in a Sharp Wedge

When the closest point is the apex of a wedge of opening $\theta$, each sweep of successive projection shrinks the error by about $\cos^2\theta$, the classical rate for alternating projection between two lines, which this note's simulation matches. Sweeps for 1% error:

$$n \approx \frac{\ln 0.01}{\ln \cos^2\theta}$$

| Wedge angle | Formula | This note's simulation |
|---|---|---|
| 5° | 604 | — |
| 10° | 150 | 150 |
| 20° | 37 | — |
| 30° | 16 | 17 |
| 45° | 7 | — |
| 60° | 3.3 | 4 |
| 90° | 1 | 1 |

In plain words: two nearly parallel contact planes, like a vertex pinched between two layers of cloth at a shallow angle, make successive projection crawl. This is the "zigzagging" CCFR cites, and it is the regime where a closed-form two-plane solve wins outright: one 2x2 solve replaces hundreds of sweeps. In a warp, one pinched lane holds the other 31 for all of those sweeps.

### A Warp-Uniform Kernel for Up to Three Planes

This note's CUDA: one thread per vertex, planes already gathered into registers, exact projection by enumeration, with warp votes so the two- and three-plane paths run only if some lane needs them.

```cuda
#define FULL 0xffffffffu
// Exact projection of p onto {x : n[i].x >= c[i], i < m}, m <= 3, unit normals.
// Lanes with no vertex must still call this with m = 0, so the full-mask votes are legal.
__device__ float3 project_le3(float3 p, const float3 n[3], const float c[3], int m) {
    float r[3];
    #pragma unroll
    for (int i = 0; i < 3; ++i) r[i] = (i < m) ? c[i] - dot(n[i], p) : -1.f;
    bool done = r[0] <= 0.f && r[1] <= 0.f && r[2] <= 0.f;   // already inside
    float3 best = p;
    if (__all_sync(FULL, done)) return best;                  // common case: one vote

    #pragma unroll
    for (int i = 0; i < 3; ++i) {                             // single-plane candidates
        float3 q = p + n[i] * r[i];                           // lambda_i = r_i
        bool ok = !done && r[i] > 0.f && inside(q, n, c, m, i);
        best = ok ? q : best;  done = done || ok;
    }
    if (__all_sync(FULL, done)) return best;

    #pragma unroll
    for (int k = 0; k < 3; ++k) {                             // pairs (0,1) (0,2) (1,2)
        int i = (k == 2), j = (k == 0) ? 1 : 2;
        if (j >= m) continue;
        float g = dot(n[i], n[j]);
        float det = dot(cross(n[i], n[j]), cross(n[i], n[j]));  // = 1 - g^2, but accurate
        float a = (r[i] - g * r[j]) / det, b = (r[j] - g * r[i]) / det;
        float3 q = p + n[i] * a + n[j] * b;
        bool ok = !done && det > 1e-10f && a >= 0.f && b >= 0.f && inside(q, n, c, m, -1);
        best = ok ? q : best;  done = done || ok;
    }
    if (__all_sync(FULL, done) || m < 3) return best;

    float3 u = cross(n[1], n[2]), v = cross(n[2], n[0]), w = cross(n[0], n[1]);
    float D = dot(n[0], u);                                   // triple product
    float3 q = (u * c[0] + v * c[1] + w * c[2]) / D;          // intersection of all three
    float3 d = q - p;                                         // = sum lambda_i n_i
    bool ok = !done && fabsf(D) > 1e-5f && dot(d, u) / D >= 0.f
                    && dot(d, v) / D >= 0.f && dot(d, w) / D >= 0.f;
    return ok ? q : best;     // degenerate geometry: best may still be p, so the caller re-checks
}
```

Line by line:

- **`r[i]`**: each plane's violation; unused slots get $-1$ so they never look violated. The loop is unrolled so `n[]`, `c[]` and `r[]` stay in registers; an array "indexed with non-constant quantities" goes to local memory, which has "the same latency and bandwidth as global memory accesses" ([CUDA Programming Guide](https://docs.nvidia.com/cuda/archive/13.3.1/cuda-programming-guide/02-basics/writing-cuda-kernels.html)).
- **First `__all_sync`**: if every lane is inside, the warp returns after one vote; this is the usual case in loose contact.
- **Single-plane loop**: the candidate is $p + r_i n_i$; it passes if plane $i$ was violated ($\lambda_i = r_i > 0$) and `inside` confirms the other planes (the helper skips plane `i` and allows a small tolerance). `best = ok ? q : best` compiles to selects, not branches.
- **Pairs**: the 2x2 formula above; the determinant is $\lVert n_i \times n_j \rVert^2$, which equals $1 - g^2$ but keeps its accuracy when the planes are nearly parallel. In float32, $1 - g^2$ is noise once the angle between normals drops below about $\sqrt{2\varepsilon_{32}} \approx 0.028°$ (this note's arithmetic).
- **Triple**: all three planes bind, so $x$ is their intersection, written with cross products; the multipliers are $\lambda_i = d \cdot (n_j \times n_k)/D$ for the cyclic $(i, j, k)$, and the dual check is their sign.
- **Degenerate lanes**: if no candidate passed (coplanar or parallel planes beyond the thresholds), `best` can still be $p$; the caller re-checks the planes and falls back to ray truncation or the old position, both penetration-free.
- **Votes between tiers**: a warp pays for the pair tier only if some lane still has no answer, and for the triple tier only if some lane needs it ([[Warp Divergence and Warp-Level Primitives]]). Inside a tier all lanes run the same instructions, so there is no divergence within it.

### Registers, Divergence and Memory

A rough budget for the kernel above (this note's estimate):

| Item | Floats |
|---|---|
| Normals and offsets, 3 planes | 12 |
| $p$, $r$, best, candidate | 12 |
| Pair or triple temporaries | 6 to 10 |
| **Total live** | about 30 to 34 |

That fits comfortably beside a solver's other state, but storing 8 planes per vertex would need 32 floats for planes alone, which is where [[Register Pressure and Spilling]] starts to bite.

**Arithmetic intensity.** The full enumeration is about 300 FLOPs per vertex in the worst case (residuals 18, singles about 54, pairs about 135, triple about 80; this note's count). Streaming three planes as `float4` (48 B) plus the proposed position (12 B) and the result (12 B) moves 72 B per vertex:

$$I = \frac{300\ \text{FLOP}}{72\ \text{B}} \approx 4.2\ \text{FLOP/B}$$

An RTX PRO 6000 Blackwell has 1,792 GB/s and 125 TFLOPS FP32 peak ([NVIDIA](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000.md)), a balance point of about 70 FLOP/B, so the pass is memory-bound by about 17x ([[Roofline Model and Arithmetic Intensity]]). For DAT's 4-million-vertex cloth scene, one pass is about 0.16 ms of memory traffic against 0.01 ms of arithmetic (this note's arithmetic). The real cost is in gathering the planes: contact lists are per pair, not per vertex, so a projection pass needs a per-vertex gather that truncation avoids with its one-thread-per-pair `atomic_min` layout ([[Planar Divide-and-Truncate vs Convex Collision-Free Regions]]).

**Divergence.** With early exits, a warp's time is set by its worst lane's tier: in a warp where 31 vertices are free and one sits in a three-plane corner, the warp runs all three tiers. Two remedies: accept it (each tier is short and branch-free), or ballot the hard lanes and compact them into a second pass, as in [[Certified Floating-Point Decisions on GPUs]].

```mermaid
flowchart TD
    A["Warp loads p and up to 3 planes per lane"] --> B{"__all_sync: every lane inside?"}
    B -->|yes| Z["Return p"]
    B -->|no| C["Tier 1: test 3 single-plane candidates (selects)"]
    C --> D{"__all_sync: every lane done?"}
    D -->|yes| Z2["Return best"]
    D -->|no| E["Tier 2: test 3 pairs, 2x2 closed form"]
    E --> F{"__all_sync done, or m < 3?"}
    F -->|yes| Z3["Return best"]
    F -->|no| G["Tier 3: intersection of all three planes, sign test"]
    G --> Z4["Return; caller re-checks and truncates degenerate lanes"]
```

### Weighted Metrics and Curved Sets

**A metric changes only the Gram matrix.** DAT's projection baseline used "the vertex block of energy hessian matrix" from VBD as the metric ([DAT, Sec. 5.1](https://arxiv.org/html/2604.15513)). With an SPD 3x3 metric $H$:

$$x = p + H^{-1}\sum_i \lambda_i n_i, \qquad G_{ij} = n_i^{\top} H^{-1} n_j, \qquad r_i = c_i - n_i \cdot p$$

So the per-vertex cost rises by one 3x3 Cholesky and three triangular solves; the enumeration and the KKT test are unchanged (this note's derivation; see [[Batched Small-Matrix Linear Algebra]]). PBD's inverse-mass weighting is the diagonal case ([PBD](https://alecjacobson.com/seminar/mueller-et-al-2007.pdf)).

**Curved sets lose the closed form.** Newton's VBD projects friction onto the Coulomb disk. In the Euclidean metric that is a single scale, `tangent * (cone_limit / tangent_length)`; in an anisotropic metric the multiplier comes from a scalar equation in the metric's eigenbasis, with an early exit when $\sqrt3 \max_i |t_i|$ is already inside the disk, which avoids a division ([Newton `rigid_vbd_kernels.py`](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py), read Dec 20, 2026). Planes keep the closed form in any metric; disks and cones do not.

### More Than Three Planes

- **Enumeration grows.** 93 subsets for 8 planes; a fixed enumeration stops being sensible somewhere past 4 or 5 planes (this note's judgment).
- **Dual active set.** Goldfarb-Idnani style: start from $p$, add the most violated plane, solve, drop any plane whose multiplier turns negative, repeat. In 3D the active set never exceeds three, so each step is a tiny solve, but the step count varies per lane ([Goldfarb and Idnani](https://portal.mardi4nfdi.de/wiki/Publication:59165)).
- **Prune first.** Keep the three deepest violated planes plus any plane the result then violates; this is close to what CCFR's sorted pass does ([CCFR, Algorithm 2](https://arxiv.org/pdf/2607.26901)).
- **Fall back safely.** If a lane cannot certify an answer, ray truncation or "keep the old position", CCFR's own fallback, is still penetration-free ([CCFR, Sec. 3.2](https://arxiv.org/pdf/2607.26901)).

## ***Where It Is Now***
---
*As of December 2026, exact small-polytope projection is used on CPUs (CCFR) and in control safety filters, while the shipping GPU contact solver avoids it in favour of truncation. The gap is a measured GPU kernel, not the mathematics.*

| System | What it does with a vertex's planes | Where | Source |
|---|---|---|---|
| NVIDIA Newton `SolverVBD` (main, read Dec 20, 2026) | Ray truncation with `atomic_min`; 4 threads per collision primitive, each looping over part of its contact list; no polytope projection | GPU (Warp) | [particle_vbd_kernels.py](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/particle_vbd_kernels.py) |
| Newton rigid friction | Closed-form disk projection, Euclidean or metric | GPU (Warp) | [rigid_vbd_kernels.py](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py) |
| Divide and Truncate, DAP baseline | Per-vertex Dykstra in the Hessian metric, about 50x truncation's time; similar convergence per iteration | GPU | [DAT](https://arxiv.org/html/2604.15513) |
| Convex Collision-Free Regions | Plesník's finite method per vertex, $\varepsilon = 10^{-6}$ retraction, one outer pass "often sufficient" | CPU, Core i9-11900 | [CCFR](https://arxiv.org/pdf/2607.26901) |
| CBF safety filters (Goela) | Violated-set closed form with KKT certificate, enumeration fallback; 17 µs mean per step vs 658 µs for a QP solver | CPU | [arXiv 2606.08255](https://arxiv.org/pdf/2606.08255) |

- **CCFR's resolution cost.** In its Table 1 the stage the table calls Resolution averages 25 ms of a 902 ms frame in the twisting-cloth scene and 23 ms of 392 ms for soft wires; detection dominates the worst frames, and at most 3% of collision points halt ([CCFR, Table 1 and Fig. 12](https://arxiv.org/pdf/2607.26901)).
- **No GPU number yet.** This note's search found no paper that times an exact one-to-three-plane projection per vertex on a GPU against truncation. DAT's 50x figure is for an iterative Dykstra in a Hessian metric, not for a closed-form enumeration, so it does not settle the question.

## ***Trade-offs & Open Problems***
---
*For one to three planes, exact enumeration is cheap enough that the remaining costs are data layout and warp behaviour, not arithmetic. The open problems are a GPU benchmark, the gather, and float32 robustness near degenerate corners.*

| Choice | Gains | Costs |
|---|---|---|
| Ray truncation (DAT) | One thread per pair, no gather, fixed work | Loses the sliding part of any approaching move |
| Successive projection (PBD) | Tiny state, simple | Order-dependent; zigzags in sharp wedges |
| Dykstra / Hildreth | Exact in the limit; same loop shape as PGS | Linear rate; long tail with near-parallel planes |
| Plesník (CCFR) | Finite; handles dependent constraints | Sort plus variable loop; not always the closest point with 3+ planes in this note's test |
| Enumeration with KKT test | Exact, bounded work, branch-free tiers | Needs per-vertex plane gather; combinatorial past 3 to 4 planes |

Open problems:

- **A GPU benchmark.** Enumeration vs truncation vs Dykstra on DAT's scenes, same hardware (this note's suggestion).
- **Per-pair to per-vertex.** Projection needs every plane of a vertex in one thread; a segmented gather or a per-vertex contact list adds a pass that truncation avoids ([[Segmented Reductions and Sorts on GPUs]]).
- **Float32 at corners.** Signs of $\lambda$ near zero and near-parallel planes decide the active set; certified decisions with an exact fallback would make the test robust ([[Certified Floating-Point Decisions on GPUs]]; [[Certified Separating Planes in Float32]]).
- **Does projection help convergence?** DAT found Dykstra's projection only matched Planar-DAT per iteration; whether an exact cheap projection improves solver convergence in dense contact is untested.
- **Jacobi vs Gauss-Seidel contacts.** XPBD's GPU results used Jacobi averaging ([XPBD](https://matthias-research.github.io/pages/publications/XPBD.pdf)); a per-vertex exact projection could replace averaged contact corrections, but nobody has published that comparison.

## ***Resources***
---
*The CCFR and DAT papers give the two contact uses; Goela gives the exactness test; Birgin and Raydan cover Dykstra's lineage.*

- [Kikuchi and Kanai, Convex Collision-Free Regions (arXiv 2607.26901)](https://arxiv.org/pdf/2607.26901): Algorithms 1 and 2 (Plesník projection), Table 1.
- [Chen, Hsu, Ayman and Macklin, Divide and Truncate (arXiv 2604.15513)](https://arxiv.org/html/2604.15513): DAP baseline, Fig. 16.
- [Goela, Exactness Certificates for Closed-Form CBF Safety-Filter Projections (arXiv 2606.08255)](https://arxiv.org/pdf/2606.08255): Theorem 1 KKT test, active-set enumeration.
- [Birgin and Raydan, Dykstra's algorithm and robust stopping criteria](https://users.ime.usp.br/~egbirgin/publications/brsurveydy.pdf): Dykstra history, Hildreth equivalence, linear rate.
- [Wikipedia, Dykstra's projection algorithm](https://en.wikipedia.org/wiki/Dykstra%27s_projection_algorithm): projection vs feasible point.
- [De Loera, Haddock and Needell, A Sampling Kaczmarz-Motzkin Algorithm (arXiv 1605.01418)](https://arxiv.org/pdf/1605.01418): relaxation method history and rates.
- [Hildreth 1957, RePEc record](https://econpapers.repec.org/RePEc:wly:navlog:v:4:y:1957:i:1:p:79-85); [Goldfarb and Idnani 1983, MaRDI](https://portal.mardi4nfdi.de/wiki/Publication:59165); [Plesník 2007, MaRDI](https://portal.mardi4nfdi.de/wiki/Item:Q874996).
- [Müller et al., Position Based Dynamics](https://alecjacobson.com/seminar/mueller-et-al-2007.pdf) and [Macklin et al., XPBD](https://matthias-research.github.io/pages/publications/XPBD.pdf): per-constraint contact projection.
- [Wikipedia, GJK](https://en.wikipedia.org/wiki/Gilbert%E2%80%93Johnson%E2%80%93Keerthi_distance_algorithm): Johnson's subalgorithm and Montanari's signed volumes.
- Newton source: [rigid_vbd_kernels.py](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/rigid_vbd_kernels.py), [particle_vbd_kernels.py](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/vbd/particle_vbd_kernels.py).
- [CUDA Programming Guide, Writing SIMT Kernels](https://docs.nvidia.com/cuda/archive/13.3.1/cuda-programming-guide/02-basics/writing-cuda-kernels.html): local memory rules.
- [NVIDIA RTX PRO 6000 Blackwell specifications](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-6000.md): bandwidth and FP32 peak used in the worked example.

## ***Related Notes***
---
*The contact notes are where these polytopes come from; the kernel notes cover the warp, register and floating-point issues the projection runs into.*

- [[Planar Divide-and-Truncate vs Convex Collision-Free Regions]] — Where the per-vertex polytopes come from, truncation vs projection.
- [[Per-Vertex Displacement Bounds Instead of Global CCD]] — The ball bounds these polytopes replace.
- [[Colored Gauss-Seidel in GPU Physics Solvers]] — VBD and XPBD, and the projected Gauss-Seidel shape Hildreth shares.
- [[Augmented Lagrangian Rigid-Body Solvers on GPUs]] — Newton's rigid side, where the friction-disk projection lives.
- [[Batched Interior-Point Methods on GPUs]] — The heavyweight route for larger QPs.
- [[Batched Small-Matrix Linear Algebra]] — 3x3 Cholesky and solves for metric projections.
- [[Masked and Early-Exit Batched Solvers]] — Lanes that finish early in a batched loop.
- [[Warp Divergence and Warp-Level Primitives]] — Votes, selects and why a warp waits for its slowest lane.
- [[Register Pressure and Spilling]] — Keeping plane arrays in registers.
- [[Roofline Model and Arithmetic Intensity]] — Why the pass is memory-bound.
- [[Certified Floating-Point Decisions on GPUs]] — Ballot-and-compact and certified sign tests.
- [[Certified Separating Planes in Float32]] — How Newton checks each plane against whole primitives in float32 before using it.
- [[Segmented Reductions and Sorts on GPUs]] — Gathering per-pair data per vertex.
- [[GPU Rigid-Body Contact Manifolds and Persistence]] — Contact sets that feed rigid solvers.
- [[Collision-Free Line Searches in GPU IPC]] — The global-step alternative to per-vertex regions.
