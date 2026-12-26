---
tags:
  - gpu-programming
  - libraries
  - physics-simulation
  - contact
  - cloth
  - strain-limiting
  - single-precision
  - incremental-potential-contact
aliases:
  - Cubic Barrier
  - Elasticity-Inclusive Dynamic Stiffness
  - ppf-contact-solver
  - ZOZO's Contact Solver
status: complete
sources:
  - https://zozo.box.com/s/ckss1ejz0lbw848pg1qo7eqtvujsogy5
  - https://dl.acm.org/doi/10.1145/3687908
  - https://github.com/st-tech/ppf-contact-solver
  - https://github.com/st-tech/ppf-contact-solver/blob/main/articles/hindsight.md
  - https://github.com/st-tech/ppf-contact-solver/blob/main/articles/penetration_free.md
  - https://github.com/st-tech/ppf-contact-solver/blob/main/articles/performance.md
  - https://github.com/st-tech/ppf-contact-solver/blob/main/articles/criticism.md
  - https://github.com/st-tech/ppf-contact-solver/blob/main/articles/changes.md
  - https://st-tech.github.io/ppf-contact-solver/jupyterlab_api/simulation_parameters.html
  - https://st-tech.github.io/ppf-contact-solver/jupyterlab_api/material_parameters.html
  - https://st-tech.github.io/ppf-contact-solver/jupyterlab_api/log_channels.html
  - https://arxiv.org/pdf/2512.12151v3
  - https://arxiv.org/pdf/2308.09400
created: 2026-12-25
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Gap, Force and Curvature|Gap, Force and Curvature]]
    - [[#Search Direction Locking|Search Direction Locking]]
    - [[#Strain Limiting Is a Contact Problem Too|Strain Limiting Is a Contact Problem Too]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Cubic Barrier|The Cubic Barrier]]
    - [[#Elasticity-Inclusive Stiffness|Elasticity-Inclusive Stiffness]]
    - [[#Why the Stiffness Is Frozen|Why the Stiffness Is Frozen]]
    - [[#The Time Step That Shrinks Itself|The Time Step That Shrinks Itself]]
    - [[#The GPU Pipeline|The GPU Pipeline]]
    - [[#What Single Precision Costs|What Single Precision Costs]]
    - [[#Log Barrier, Cubic Barrier or Augmented Lagrangian|Log Barrier, Cubic Barrier or Augmented Lagrangian]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Ryoichi Ando's 2024 solver swaps IPC's log barrier for a cubic one that stays finite, and sets each contact's stiffness from the gap and the local elastic stiffness. It runs in single precision on one GPU and has handled 168 million contacts on an RTX 4090. The cubic shape matters for strain limiting; the stiffness rule is what helps contact.*

- **The barrier.** $\psi(g) = -\frac{2\kappa}{3\hat g}(g - \hat g)^3$ below the activation gap $\hat g$. Its curvature rises smoothly from 0 to $4\kappa$, so a Newton step never collapses to nothing at tiny gaps, as it does with a log barrier ([Ando 2024](https://zozo.box.com/s/ckss1ejz0lbw848pg1qo7eqtvujsogy5)).
- **The stiffness.** $\bar\kappa = m/g^2 + \mathbf n \cdot (H \mathbf n)$: an inertia-like term that grows as the gap closes, plus how stiff the elastic material already is along the contact normal. It is recomputed at every Newton step and treated as a constant when differentiating.
- **The surprise in the ablation.** Without strain limiting, cubic and log barriers gave "nearly identical results" with this stiffness rule (0.3% to 1.1% apart in time). The author concludes the cubic barrier "makes a difference only when strain limiting is present".
- **The weak spot.** Large density or stiffness ratios. The paper says the solver diverges beyond about two orders of magnitude, and a 2025 competitor reports PCG failing to converge on two of its hard scenes ([Zheng, Luo and Li](https://arxiv.org/pdf/2512.12151v3)).
- **Where it is now (Dec 2026).** ZOZO's open-source solver still defaults to the cubic barrier. It gained a Blender add-on, Metal, ROCm and CPU backends in 2026, and runs about 2.9x faster per frame on average than its May 2026 version ([performance article](https://github.com/st-tech/ppf-contact-solver/blob/main/articles/performance.md)).

## ***The Problem***
---
*A barrier keeps surfaces apart by pushing harder as they approach. The two design choices are its shape and its strength, and a poor choice of either makes a GPU Newton solver stall, diverge or need double precision.*

Incremental Potential Contact (IPC) uses a log barrier, which goes to infinity at contact ([[Collision-Free Line Searches in GPU IPC]]). That gives a clean guarantee and two practical problems:

| Problem | What goes wrong | Ando's answer |
|---|---|---|
| Shape | Near zero gap, force divided by curvature gives a tiny Newton step, so a pair that gets very close stays very close | A cubic barrier with bounded curvature |
| Strength | One stiffness $\kappa$ has to be tuned. IPC picks it by balancing forces, then needs lower and upper bounds and a doubling rule | A stiffness computed per contact from the gap, the mass and the elastic Hessian |

Both hurt more on a GPU. The linear solve is an iterative PCG whose cost follows the condition number ([[Krylov Solvers on GPUs]]), and consumer GPUs run double precision at a small fraction of their single-precision rate, so the prize is a solver that survives in FP32.

## ***Foundations***
---
*Three ideas are enough: what force and curvature mean for a barrier, why a log barrier can freeze a Newton step, and why a limit on cloth stretch is the same kind of constraint as contact.*

### Gap, Force and Curvature

Let $g$ be the distance between two primitives and $\hat g$ the distance at which the barrier switches on. Three quantities matter:

- **Energy** $\psi(g)$: the penalty for being close.
- **Force** $-\psi'(g)$: how hard the pair is pushed apart.
- **Curvature** $\psi''(g)$: how fast the force changes. It goes into the Hessian, so it decides how hard the linear system is to solve.

If the barrier were the only energy, one Newton step would open the gap by force divided by curvature, $-\psi'/\psi''$.

### Search Direction Locking

The paper calls the log barrier's failure *search direction locking*. The log barrier, as the paper writes it, is $\psi_{\ln}(g) = -\kappa (g - \hat g)^2 \ln(g/\hat g)$. Near zero its force grows like $1/g$ and its curvature like $1/g^2$, so the step is about $g$ itself: a gap of a nanometre opens by about a nanometre.

This note's arithmetic, with gaps measured in units of $\hat g$:

| Gap $g/\hat g$ | Cubic step | Log step |
|---|---|---|
| 0.5 | 0.25 | 0.19 |
| 0.1 | 0.45 | 0.10 |
| $10^{-3}$ | 0.50 | 0.0010 |
| $10^{-6}$ | 0.50 | 0.0000010 |

In plain words: the cubic barrier's step is always half the distance back to $\hat g$, while the log barrier's step only about doubles a tiny gap. Repeating the step until the gap passes $\hat g/2$ takes 1 step for the cubic and 20 for the log barrier from $10^{-6}\hat g$. A solver that stops after a handful of Newton steps never gets there. This is the barrier alone; in a real system elasticity and inertia pull on the step too.

It is a different problem from [[TOI Locking and Barrier-Free Penetration-Free Solvers|TOI locking]], where the direction is fine but one early collision cuts the step short for the whole mesh.

GIPC's authors saw it first and capped the curvature near contact. The paper reports that this removes the locking but makes the directions excessively large, so the line search cuts them back ([Ando 2024](https://zozo.box.com/s/ckss1ejz0lbw848pg1qo7eqtvujsogy5), Sections 1 and 5.1).

### Strain Limiting Is a Contact Problem Too

Real cloth barely stretches. Making it very stiff to match that produces false wrinkles, so simulators use soft cloth with a hard limit on stretch. For each triangle, the singular values $\sigma_1, \sigma_2$ of its deformation say how much it is stretched (1.02 means 2%). Limiting stretch means keeping a gap open:

$$g_{SL} = 1 + \tau + \hat\varepsilon - \max(\sigma_1, \sigma_2)$$

With $\tau = \hat\varepsilon = 0.025$ the triangle can never stretch past 5%, and the barrier switches on at 2.5%. So one barrier serves contact, walls and stretch. The stretch gap is much the harder one: the paper finds strain limiting is "the most stringent constraint" in its cloth scenes and the most sensitive to floating-point accuracy.

## ***How We Got Here***
---
*Log barriers made contact robust in 2020, GPU ports exposed their numerical cost, and Ando's 2024 paper changed both the shape and the strength. A year later a barrier-free method used it as a baseline and beat it.*

- **2020 to 2021, IPC and CIPC.** Log barriers with a collision-checked line search, extended to cloth and strain limits by CIPC. Ando's solver "inherits many components from CIPC".
- **2023 to 2024, GIPC.** A GPU Gauss-Newton IPC in double precision that identifies the locking problem and caps the barrier's curvature ([GIPC](https://arxiv.org/pdf/2308.09400)).
- **December 2024, the cubic barrier.** ACM TOG 43(6), Article 224, by a single author at ZOZO in Japan, with the code released as open source ([Ando 2024](https://dl.acm.org/doi/10.1145/3687908)).
- **December 2024 to February 2025, corrections.** The author's hindsight notes fix the quadratic comparison and a slope angle, and add a warning about rounding in collision detection ([hindsight](https://github.com/st-tech/ppf-contact-solver/blob/main/articles/hindsight.md)).
- **December 2025, barrier-free IPC.** Zheng, Luo and Li benchmark against it and report 5.05x to 84.4x speedups ([arXiv 2512.12151](https://arxiv.org/pdf/2512.12151v3)).
- **2026, from paper code to a tool.** Blender add-on (April 30), rigid bodies, sand and a large speedup (June 30), Metal, ROCm and CPU backends (September) ([changes](https://github.com/st-tech/ppf-contact-solver/blob/main/articles/changes.md)).

## ***How It Works***
---
*Pick the barrier, compute each contact's stiffness from the elastic matrix, freeze it, take one Newton step, and advance time only as far as the collision checks allowed. On the GPU, the hard part is assembling a matrix with tens of millions of contacts.*

### The Cubic Barrier

$$\psi_{\text{weak}}(g, \hat g, \kappa) = \begin{cases} -\dfrac{2\kappa}{3\hat g}(g - \hat g)^3 & g \le \hat g \\ 0 & \text{otherwise} \end{cases}$$

Differentiating gives:

$$-\psi' = \frac{2\kappa}{\hat g}(\hat g - g)^2, \qquad \psi'' = 4\kappa\left(1 - \frac{g}{\hat g}\right)$$

In plain words: at the edge of the barrier both the force and the curvature are zero, so a contact switches on gently. At zero gap the curvature is $4\kappa$ and no more.

> The paper's Section 3.3 says the curvature approaches $2\kappa$ as $g \to 0$. Its own Eq. 1 gives $4\kappa$ there and $2\kappa$ at half the gap, and the author's later notes say the same ([hindsight](https://github.com/st-tech/ppf-contact-solver/blob/main/articles/hindsight.md)).

**Why not quadratic?** A quadratic barrier has its full curvature the moment it switches on. The author's comparison is a fan that always runs at full speed. The first comparison in the paper used a quadratic whose curvature had the wrong magnitude; with the corrected $\kappa(g - \hat g)^2$ most artifacts improved, but dominoes still snagged when they touched lightly.

**What is given up.** The energy is finite at zero gap, so the barrier alone cannot forbid penetration. Two things make up for it: the stiffness goes to infinity as the gap closes, and the line search runs continuous collision detection (CCD).

### Elasticity-Inclusive Stiffness

The design rule: make the contact about as stiff as what it is pushing against. A vertex of mass $m$ resists being moved with stiffness $m/\Delta t^2$ from inertia, plus $\mathbf n \cdot (H\mathbf n)$ from elasticity, where $H$ is the elastic Hessian and $\mathbf n$ the contact direction. The barrier's stiffness copies that form with the gap in place of the time step:

$$\bar\kappa = \frac{m}{g^2} + \mathbf n \cdot (H \mathbf n)$$

For a real contact, $\mathbf n$ becomes $\mathbf w / \lVert \mathbf w \rVert$ with $\mathbf w = W^T(\mathbf p - \mathbf q)$: the contact direction spread over the 2 to 4 vertices involved, using their interpolation weights. Pins, walls and strain limits use the same formula with their own mass, gap and direction.

The swap of $g$ for $\Delta t$ looks odd but works in SI units because $\hat g / \Delta t$ is often near 1 m/s, for example a 1 mm gap with a 1 ms step. The two numbers are then about the same size.

**Worked example (this note's numbers).** Take $m = 10^{-6}$ kg (a small cloth vertex), $\hat g = 1$ mm, and elastic stiffness along the normal of 500 N/m.

| Gap | $m/g^2$ (N/m) | $\bar\kappa$ (N/m) | Curvature $4\bar\kappa(1 - g/\hat g)$ (N/m) |
|---|---|---|---|
| 0.5 mm | 4 | 504 | 1,008 |
| 0.1 mm | 100 | 600 | 2,160 |
| 0.01 mm | 10,000 | 10,500 | 41,580 |

At ordinary gaps the elastic term does the work. The distance term is a safety net that takes over below about 0.045 mm, where $m/g^2 = 500$.

Now press the pair together with 0.25 N and ask where it settles. With the elastic term, at 0.50 mm. Without it, at 0.08 mm. With ten times the force, both end up near 0.03 mm. So the elastic term keeps contacts wide open under ordinary loads and helps little under extreme ones.

The paper's test shows the same thing. Twisting a cylinder without the elastic term drove the gaps toward zero and made the sheets look too thin. Adding a fixed offset to restore the thickness still left the run 7.3 times more expensive.

### Why the Stiffness Is Frozen

$\bar\kappa$ depends on the positions, so an exact derivative of $\psi$ would include $\partial\bar\kappa/\partial x$. The solver leaves it out: it evaluates $\bar\kappa$ at the current positions, then treats it as a constant. There are two reasons:

- **Locking.** Differentiating the $1/g^2$ would bring search direction locking back.
- **Cost.** It avoids derivatives of $H$, which would be sixth-order tensors.

The price is that the objective changes slightly at every Newton step, so there is no fixed function to minimize to high accuracy. The paper says so: the method "exhibits minor fluctuations and does not reach the gradient-vanishing point as precisely as fully implicit schemes".

### The Time Step That Shrinks Itself

Most solvers iterate until the residual is small. This one tracks how much of the time step it has covered, and stops early:

```mermaid
flowchart TD
    A["beta = 0"] --> B["Assemble elastic H, then contacts<br/>with stiffness read from H"]
    B --> C["Solve H d = f with PCG"]
    C --> D["CCD from x to x + 1.25 d<br/>gives safe fraction alpha"]
    D --> E["x += alpha d<br/>beta += (1 - beta) alpha"]
    E --> F{"beta >= 0.25?"}
    F -- no --> B
    F -- yes --> G["One more Newton step<br/>with time step beta dt"]
    G --> H["Advance time by beta dt"]
```

- **$\beta$ is the fraction of the step covered.** A particle that moves by a fraction $\alpha$ of what is left, again and again, has covered $1 - \prod(1 - \alpha)$.
- **The simulated time shrinks to match.** If only 30% of the step was reachable, the solver declares that $0.3\,\Delta t$ passed. Setting $\beta = 1$ instead produced "dragging artifacts".
- **The 1.25 factor.** Checking collisions 25% past the target keeps vertices from landing right against a limit, where the next stiffness would be huge.

This is close to the cumulative stopping rule in [[TOI Locking and Barrier-Free Penetration-Free Solvers]], with two differences: the threshold is far looser (75% may remain, against 0.1%), and here the leftover becomes a shorter time step.

**Worked example (this note's numbers).** Suppose every collision check allows $\alpha = 0.163$. The default rule stops after 2 steps with $\beta = 0.30$. A 0.1% rule needs 39 steps.

**Friction needs more.** With few Newton steps, friction coefficients are "not physical". The paper uses 32 fixed steps and $\Delta t = 10$ ms when friction has to be right, and the docs advise a minimum of 16 or more ([parameters](https://st-tech.github.io/ppf-contact-solver/jupyterlab_api/simulation_parameters.html)).

### The GPU Pipeline

The paper's solver builds an explicit sparse matrix of $3 \times 3$ blocks and solves it with block-Jacobi PCG to a relative residual of $10^{-3}$, on one RTX 4090.

| Stage | How it is done | Why |
|---|---|---|
| Elastic Hessian | Assembled first, into a fixed sparsity pattern from the mesh | The contact stiffness reads it |
| Contact Hessian | Each contact looks up its blocks in last step's index table and adds with atomics; misses are appended | Contacts repeat between steps |
| Block lookup order | Diagonal, then mesh pattern, then contact table | Cheapest first, like a cache |
| Linear solve | FP32 vectors; the scalars $\alpha, \beta$ of CG on the host in FP64 | A few scalars cost nothing in FP64 |
| Line search | Additive CCD on contacts, plus a limit on stretch | Keeps every accepted step intersection-free |

**The cached index table is what makes the size possible.** Without it, one matrix entry per contact contribution is written before duplicates are merged, roughly an order of magnitude more than the final matrix. On the scene with 168 million contacts, the paper says memory would not fit in the RTX 4090's 24 GB. How the cached scheme works, what it costs and how it compares with sorting is in [[Contact Matrix Assembly on GPUs]].

A sketch of the stiffness step (this note's code, not the project's), for a contact over up to four vertices:

```cuda
// w[a]: contact direction times vertex a's weight (Wt * (p - q)).
// elastic(i, j): 3x3 block of the already assembled elastic Hessian, or zero.
__device__ float contactStiffness(const int v[4], const float3 w[4],
                                  float mass, float gap) {
  float quad = 0.f, norm2 = 0.f;
  for (int a = 0; a < 4; ++a) {
    norm2 += dot(w[a], w[a]);
    for (int b = 0; b < 4; ++b)
      quad += dot(w[a], elastic(v[a], v[b]) * w[b]);
  }
  return mass / (gap * gap) + quad / norm2;
}
```

- The double loop computes $\mathbf w \cdot (H \mathbf w)$ from the 16 blocks that couple the contact's own vertices. Everything else in $H$ multiplies a zero in $\mathbf w$.
- Dividing by `norm2` normalizes the direction, so the result is a stiffness in N/m.
- `elastic(...)` is a lookup in the mesh's sparse pattern. Two vertices from different parts of the cloth usually share no block, and the lookup returns zero.
- The elastic matrix must be complete, and must not change, while contacts are added. The solver's log has a timer, `asm-copy`, for copying the elastic matrix into a reference used for contact stiffness ([log channels](https://st-tech.github.io/ppf-contact-solver/jupyterlab_api/log_channels.html)).

**What the paper measured** (RTX 4090, average of all steps):

| Scene | Contacts, average (peak) | Newton steps | Per video frame |
|---|---|---|---|
| Five twisted cylinders | 100.57M (168.35M) | 1.0 | 194 s |
| Woven cylinder | 5.50M (6.04M) | 8.7 | 745 s |
| Eight squishy balls | 1.34M (2.89M) | 1.6 | 196 s |
| Fishing knot | 6.14K (17.05K) | 2.0 | 3.30 s |

### What Single Precision Costs

FP32 is why the solver is practical on a consumer card, and it sets the limits:

- **Tiny stretch gaps have no digits left.** Stretch values sit near 1.0, where neighbouring FP32 numbers are $1.2 \times 10^{-7}$ apart. With a log barrier the paper saw the smallest strain gap hover around $10^{-6}$ to $10^{-7}$ before the condition number came out as NaN. That is 1 to 8 representable steps (this note's arithmetic). The cubic barrier's job is to keep gaps out of that range.
- **Rounding can break the collision check.** Additive CCD relies on an accurate distance at each sub-step. In FP32 "the computed distance may be inaccurate when the gap is extremely tight, potentially leading to pass-through". The author does not claim a fix, and notes that a badly conditioned system usually shows up first ([hindsight](https://github.com/st-tech/ppf-contact-solver/blob/main/articles/hindsight.md)). Safer checks are in [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]] and [[Certified Separating Planes in Float32]].
- **CG breaks on large contrasts.** The paper reports divergence beyond roughly two orders of magnitude difference in density or stiffness, and suggests a stronger preconditioner. The solver now offers `schwarz` and `multigrid` besides the default `block-jacobi`.

### Log Barrier, Cubic Barrier or Augmented Lagrangian

| | Log barrier (IPC, GIPC) | Cubic with dynamic stiffness | Augmented Lagrangian (barrier-free IPC) |
|---|---|---|---|
| Energy at zero gap | Infinite | Finite, but $\bar\kappa \to \infty$ | Defined on both sides |
| Curvature as the gap closes | Unbounded | At most $4\bar\kappa$, and $\bar\kappa$ grows as $1/g^2$ | Constant $\mu$ |
| Where contact strength comes from | Tuned $\kappa$ with bounds | Gap, mass, elastic Hessian | Learned multipliers |
| Can an iterate penetrate? | No | No | Yes; a separate safe state cannot |
| Precision in the published code | FP64 | FP32 | FP64 |
| Stops when | Residual is small | 25% of the step is covered | Early states weigh under 0.1% |

The key row is the second. The dynamic stiffness bounds the curvature *for a given $\kappa$*, but $\kappa$ still blows up with the gap, so very tight contacts still make a stiff system. This is the core of the criticism in the barrier-free paper: with $\kappa \leftarrow O(d^{-2} + \rho(H))$, conditioning diverges as the gap goes to zero, as with IPC. (It writes the contact Hessian as $O(d^{-1})$. From Ando's Eqs. 1 and 4 this note gets $4m/g^2$. Both diverge.)

**The benchmark, read closely.** Both solvers on an RTX 4090 with the same $10^{-3}$ stopping rule, seconds per time step ([arXiv 2512.12151v3](https://arxiv.org/pdf/2512.12151v3), Table 1; shares are this note's arithmetic):

| Scene | Cubic total | Matrix assembly | PCG | CG iterations per solve, cubic vs barrier-free | Barrier-free total | Ratio |
|---|---|---|---|---|---|---|
| Fig. 1 squishy balls | 452.92 | 414.42 (91%) | 29.44 (7%) | 145 vs 28 | 5.367 | 84.4x |
| Fig. 4 animal well | 23.30 | 6.571 (28%) | 14.56 (62%) | 433 vs 54 | 1.300 | 17.9x |
| Fig. 23 trapped balls | 2.930 | 0.686 (23%) | 2.039 (70%) | 506 vs 45 | 0.580 | 5.05x |

- **The 84.4x is mostly assembly, not the barrier.** At 1.15 million contacts, matrix assembly takes 91% of the time in the tested version. In the solver's 2024 code that timer also contains the contact search, run twice ([[Contact Matrix Assembly on GPUs]]). With assembly left out of both solvers, the gap on that scene is about 8x. On PCG alone the paper gives 23.9x.
- **The conditioning cost is real.** CG needs 5 to 11 times more iterations per solve on every scene, which is what the theory predicts.
- **The settings were not the solver's own.** The shared $10^{-3}$ rule is much tighter than its default of 25% covered. The default takes fewer steps but also advances less time, so this table does not say how the two would compare in normal use (this note's caution).
- **The version is old.** The same figures are already in v2, from January 2026, so the tested code predates the June 2026 speedup.
- **It also failed.** "In two of our challenging cases, Cubic Barrier fails due to PCG non-convergence near the most challenging part of the simulation." The paper's text does not name the two cases.

## ***Where It Is Now***
---
*As of December 25, 2026, the method lives on as an actively developed open-source solver used mainly for offline cloth work. Its author is open about its limits, and faster research solvers exist.*

- **Still the default.** The `barrier` parameter is `cubic`, with `quad` and `log` as options. Other defaults: $\Delta t$ = 1 ms, contact gap 1 mm, CG tolerance $10^{-3}$, `target-toi` 0.25, `line-search-max-t` 1.25 ([simulation parameters](https://st-tech.github.io/ppf-contact-solver/jupyterlab_api/simulation_parameters.html); [material parameters](https://st-tech.github.io/ppf-contact-solver/jupyterlab_api/material_parameters.html)).
- **Faster.** On 21 scenes and one L40S, about 2.9x less time per frame on average than the May 21, 2026 version, with a median of 2.2x and a range of 1.73x to 5.40x. These are the project's own measurements ([performance](https://github.com/st-tech/ppf-contact-solver/blob/main/articles/performance.md)).
- **Larger.** The README lists 184.1 million contacts at 144.5 s per frame on an RTX 4090 for the five-cylinder twist.
- **Beyond CUDA.** Metal, ROCm and CPU backends since September 2026. The README calls CPU and Metal slow and meant for small examples, and says the author owns no AMD GPU. The CUDA build needs CUDA 13.2 or newer ([repository](https://github.com/st-tech/ppf-contact-solver)).
- **The guarantee, in the author's words** (page updated December 18, 2026): contact is penetration-free "only when a solution is found". In extreme cases the solver "may crash, stall, or take nearly forever". Cloth pinched by an animated collider can stop with "Newton solve made no progress (over-constrained configuration)", and the suggested fix is to let the collider give way slightly ([penetration-free article](https://github.com/st-tech/ppf-contact-solver/blob/main/articles/penetration_free.md)).
- **Stated limits.** Not real time, "not the fastest", not differentiable, one maintainer. The project also collects public criticism, including runs that do not finish ([criticism](https://github.com/st-tech/ppf-contact-solver/blob/main/articles/criticism.md)).

## ***Trade-offs & Open Problems***
---
*The method trades exact convergence for speed and FP32, and trades a tuned constant for one that has to be read out of the matrix. The hardest cases, very tight gaps and large stiffness contrasts, are still hard.*

| Choice | Gains | Costs |
|---|---|---|
| Cubic instead of log | No search direction locking; strict strain limits in FP32 | Finite at contact, so safety rests on CCD and growing stiffness |
| Stiffness from the elastic Hessian | No tuning; wide contact gaps | Elasticity must be assembled first, with a lookup per contact |
| Frozen stiffness | Simple derivatives, no locking | No fixed objective; small fluctuations remain |
| Stop at 25% of the step | Often 1 to 3 Newton steps | Time advances in uneven pieces; friction needs many more steps |
| FP32 throughout | Fast and compact on consumer GPUs | Fails at large contrasts; rounding risk in CCD |
| Explicit matrix with a cached index | 168M contacts in 24 GB | Assembly can dominate, as in the Fig. 1 benchmark |

- **When to pick it.** Thin, nearly inextensible cloth with strict stretch limits, offline, on one GPU. For contact without strain limits, the paper's own ablation says a log barrier with the same stiffness rule does as well.
- **Large steps.** At $\Delta t = 100$ ms the motion "tends to become stiffened". The paper recommends 1 to 10 ms.
- **A fair rematch is missing.** The sources read here have no comparison of the current solver, at its own defaults, with barrier-free IPC per second of simulated time (this note's observation).
- **Could the pieces be mixed?** The elastic term is close in spirit to barrier-free IPC's $\mu$, which is also set from the elastic Hessian, but once for the whole mesh. A per-contact $\mu$ from $\mathbf n \cdot (H\mathbf n)$ is not tested in the papers read here (this note's observation).
- **Not checked for this note.** The line-search details in the paper's supplementary PDF, and the solver's source code beyond its matrix assembly (read for [[Contact Matrix Assembly on GPUs]]).

## ***Resources***
---
*The paper is the primary source for the method; the hindsight page corrects it; the barrier-free paper is the independent test.*

- [Ando, A Cubic Barrier with Elasticity-Inclusive Dynamic Stiffness](https://zozo.box.com/s/ckss1ejz0lbw848pg1qo7eqtvujsogy5) ([ACM TOG 43(6), Article 224](https://dl.acm.org/doi/10.1145/3687908)): Eqs. 1, 4 to 9, Algorithm 1, Table 1, ablations in Section 5, limits in Section 6.
- [Hindsight and follow-ups](https://github.com/st-tech/ppf-contact-solver/blob/main/articles/hindsight.md): curvature values, corrected quadratic barrier, FP32 rounding in CCD.
- [ppf-contact-solver](https://github.com/st-tech/ppf-contact-solver): code, large-scale timings, limitations. Articles on [performance](https://github.com/st-tech/ppf-contact-solver/blob/main/articles/performance.md), [the penetration-free guarantee](https://github.com/st-tech/ppf-contact-solver/blob/main/articles/penetration_free.md), [criticism](https://github.com/st-tech/ppf-contact-solver/blob/main/articles/criticism.md) and [changes](https://github.com/st-tech/ppf-contact-solver/blob/main/articles/changes.md).
- [Simulation parameters](https://st-tech.github.io/ppf-contact-solver/jupyterlab_api/simulation_parameters.html), [material parameters](https://st-tech.github.io/ppf-contact-solver/jupyterlab_api/material_parameters.html) and [log channels](https://st-tech.github.io/ppf-contact-solver/jupyterlab_api/log_channels.html): current defaults.
- [Zheng, Luo and Li, Robust and Efficient Penetration-Free Elastodynamics without Barriers, v3](https://arxiv.org/pdf/2512.12151v3): the head-to-head timings and the conditioning criticism (Section 6.4, Table 1).
- [GIPC](https://arxiv.org/pdf/2308.09400): the GPU log-barrier solver with capped curvature.

## ***Related Notes***
---
*The solvers it competes with, and the GPU pieces it is made from.*

- [[TOI Locking and Barrier-Free Penetration-Free Solvers]] — The augmented Lagrangian method that benchmarks against this one.
- [[Active-Set-Aware CCD for Augmented Lagrangian Contact]] — Cutting the CCD cost of that method.
- [[Collision-Free Line Searches in GPU IPC]] — The log barrier and the CCD-filtered line search.
- [[Per-Vertex Displacement Bounds Instead of Global CCD]] — Avoiding the global step altogether.
- [[Augmented Lagrangian Rigid-Body Solvers on GPUs]] — Stiffness ramps and multipliers for rigid bodies.
- [[Colored Gauss-Seidel in GPU Physics Solvers]] — The local-solver family the paper suggests for better friction.
- [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]] — Collision checks that account for rounding.
- [[Certified Separating Planes in Float32]] — Making FP32 geometry decisions safe.
- [[Krylov Solvers on GPUs]] — The PCG that conditioning makes slow.
- [[Algebraic Multigrid on GPUs]] — The kind of preconditioner that large contrasts call for.
- [[Sparse Linear Algebra on GPUs]] — Block sparse storage and SpMV.
- [[CUDA Memory Model and Atomics]] — Atomic adds into the cached contact matrix.
- [[Mixed-Precision Iterative Refinement and HPL-MxP]] — Another way to get accuracy from FP32 solves.
- [[Contact Matrix Assembly on GPUs]] — How that matrix is built, and why it took 91% of one benchmark.
- [[Vector Atomics and Multi-Float Reductions]] — How the contact block adds could drop from nine atomics to three.
