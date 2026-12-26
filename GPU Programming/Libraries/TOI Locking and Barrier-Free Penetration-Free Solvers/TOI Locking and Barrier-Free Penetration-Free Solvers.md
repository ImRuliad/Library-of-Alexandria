---
tags:
  - gpu-programming
  - libraries
  - physics-simulation
  - collision-detection
  - incremental-potential-contact
  - augmented-lagrangian
  - penetration-free
  - newton
aliases:
  - TOI Locking
  - Barrier-Free IPC
  - AL-IPC
  - Intersection-Free Advancement
  - Cumulative TOI Termination
status: complete
sources:
  - https://arxiv.org/html/2512.12151v2
  - https://arxiv.org/abs/2512.12151v2
  - https://arxiv.org/pdf/2512.12151v3
  - https://simulation-intelligence.github.io/barrier-free/
  - https://spirimirror.github.io/libuipc-doc/specification/scene_config/
  - https://spirimirror.github.io/libuipc-doc/specification/scene_configs/newton/
  - https://pypi.org/project/pyuipc/
  - https://arxiv.org/html/2407.00046v1
  - https://api.crossref.org/works/10.1145%2F3687988
  - https://par.nsf.gov/servlets/purl/10190974
  - https://arxiv.org/pdf/2308.09400
  - https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf
  - https://arxiv.org/pdf/2611.39802
created: 2026-12-20
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What TOI Locking Is|What TOI Locking Is]]
    - [[#Why the Barrier Forces a Safe Iterate|Why the Barrier Forces a Safe Iterate]]
    - [[#The Augmented Lagrangian in One Dimension|The Augmented Lagrangian in One Dimension]]
    - [[#Two States - the Iterate and the Safe Path|Two States: the Iterate and the Safe Path]]
    - [[#Cumulative TOI Termination|Cumulative TOI Termination]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Outer Loop|The Outer Loop]]
    - [[#Linearized Constraints and Their Update|Linearized Constraints and Their Update]]
    - [[#Choosing the Penalty Once per Step|Choosing the Penalty Once per Step]]
    - [[#Active Set - Earliest Pair per Vertex|Active Set: Earliest Pair per Vertex]]
    - [[#GPU Building Blocks|GPU Building Blocks]]
    - [[#Why CCD Becomes the Dominant Cost|Why CCD Becomes the Dominant Cost]]
    - [[#libuipc AL-IPC and the Semi-Implicit Exit|libuipc AL-IPC and the Semi-Implicit Exit]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*IPC's one global step length lets the earliest contact in the scene cut every Newton update short, and its log barrier makes the linear solves stiff. Barrier-free IPC (Zheng, Luo and Li, ACM TOG 2026) replaces the barrier with an augmented Lagrangian, lets the optimization iterate penetrate, and walks a separate safe state forward by CCD; the result is 27x to 103x faster than GIPC per time step on the paper's scenes, and CCD becomes the largest cost.*

- **TOI locking.** In IPC, "each Newton update is truncated by the smallest time-of-impact (TOI) detected via continuous collision detection" ([Zheng, Luo and Li](https://arxiv.org/html/2512.12151v2)). Contacts are then found one layer at a time, and the truncated Newton point, with what it knew about later contacts, is thrown away ([[Collision-Free Line Searches in GPU IPC]]).
- **The fix.** Keep two states: an iterate $\hat x$ that solves an augmented Lagrangian subproblem and may penetrate, and a safe state $x$ that moves toward it by the CCD step: $x^{[k+1]} = (1 - \alpha^{[k+1]})\,x^{[k]} + \alpha^{[k+1]}\,\hat x^{[k+1]}$ ([arXiv 2512.12151](https://arxiv.org/html/2512.12151v2)).
- **Stopping rule.** Stop when the safe state no longer depends on the early iterates: their total weight $\prod_{j \ge K_{\min}} (1 - \alpha^{[j]})$ falls below $\varepsilon = 10^{-3}$.
- **Numbers (RTX 4090).** 3.5x to 10.4x fewer Newton iterations than GIPC with the same TOI-based stopping rule, and 11x to 24x cheaper PCG per iteration on three scenes; CCD rises from 5% to 8% of GIPC's time to 34% to 76% of the new solver's time (this note's arithmetic from Table 1 of [v3](https://arxiv.org/pdf/2512.12151v3)).
- **Where it is now (Dec 2026).** The paper is in ACM TOG 2026 (SIGGRAPH 2026). libuipc ships it as `contact/constitution = "al-ipc"`, contributed by Genesis AI in March 2026, and its plain IPC mode uses the same cumulative-step idea as an extra early exit by default ([libuipc config](https://spirimirror.github.io/libuipc-doc/specification/scene_config/); [pyuipc](https://pypi.org/project/pyuipc/)).

## ***The Problem***
---
*IPC is robust because every iterate stays intersection-free, but that same rule makes it slow: one close pair shortens the step for the whole mesh, and the barrier that keeps pairs apart makes every linear solve badly conditioned. The question is how to keep the guarantee without paying for it in every iteration.*

Zheng, Luo and Li name two bottlenecks in GPU IPC ([arXiv 2512.12151](https://arxiv.org/html/2512.12151v2)):

| Bottleneck | Cause | Effect |
|---|---|---|
| Ill-conditioning | The log barrier's stiffness grows without bound as a gap closes | PCG needs many iterations; GIPC's PCG takes 305 s of a 529 s step on the paper's Fig. 1 scene |
| TOI locking | One CCD step fraction $\alpha$ for all vertices, and the truncated point is discarded | Many Newton iterations to collect the contact set; GIPC needs 409 Newton iterations per step on the same scene |

The paper also measures the line search itself: GIPC spends 154.66 s of that 528.57 s step there, which the authors put down to rebuilding the BVH at each backtracking trial ([arXiv 2512.12151](https://arxiv.org/html/2512.12151v2), Table 1). The kernel-level side of that line search is in [[Collision-Free Line Searches in GPU IPC]]; this note is about changing the solver so that fewer of those searches are needed.

## ***Foundations***
---
*Four ideas carry the method: why a global CCD step locks progress, why a barrier solver cannot simply ignore it, how an augmented Lagrangian enforces contact without huge stiffness, and how a weighted sum of iterates gives a stopping rule.*

### What TOI Locking Is

In IPC's line search the CCD bound caps the step: $\alpha \leftarrow \min(1, \text{StepSizeUpperBound}(x, p))$ ([IPC](https://par.nsf.gov/servlets/purl/10190974)). The paper's Figure 2 explains what goes wrong ([arXiv 2512.12151](https://arxiv.org/html/2512.12151v2)):

1. **The earliest contact stalls the whole step.** If one pair would touch at 1% of the Newton step, every vertex moves 1%.
2. **Only that contact enters the barrier.** Pairs that would have touched later along the step are still far apart at the truncated point, so their barrier terms stay at zero.
3. **The information is thrown away.** IPC keeps only the truncated point. Next iteration, Newton has to rediscover the later contacts, and the next-earliest one locks the step again.

So contacts are found roughly one layer per iteration. For a stack of layers, a pile of objects or a twisted cloth, that is many iterations.

```mermaid
flowchart LR
    A["Newton step p<br/>from safe x"] --> B["CCD over all pairs<br/>alpha = min TOI"]
    B --> C["x += alpha p<br/>(one scalar for all vertices)"]
    C --> D{"Later contacts<br/>known?"}
    D -- "no: point discarded" --> A
```

### Why the Barrier Forces a Safe Iterate

IPC's barrier $b(d) = -(d - \hat d)^2 \ln(d / \hat d)$ for $0 < d < \hat d$ is undefined at $d \le 0$ ([IPC](https://par.nsf.gov/servlets/purl/10190974)). A barrier solver therefore cannot evaluate its energy at a penetrating point, and every iterate must stay intersection-free. That is why the CCD step bound sits inside each line search, and why the barrier's curvature, which grows as $d \to 0$, appears in every Hessian. The 2024 Barrier-Augmented Lagrangian (BAL) method adds multipliers to improve conditioning but keeps the log barrier on the active set, so its iterates are still bound to be intersection-free ([Guo et al., ACM TOG 43(6)](https://arxiv.org/html/2407.00046v1)).

To get rid of TOI locking, the optimization iterate must be allowed to penetrate. That needs a contact term that is defined on both sides of the surface, and a separate mechanism that keeps the returned state clean.

### The Augmented Lagrangian in One Dimension

An augmented Lagrangian enforces a constraint $c \ge 0$ with a quadratic penalty of fixed stiffness $\mu$ and a multiplier $\lambda$ that is learned over outer iterations. The penalty only has to be stiff enough to make progress; $\lambda$ carries the actual contact force.

**Toy model (this note's numbers).** A vertex is pulled by a spring of stiffness $k = 1000$ N/m toward a point 3 mm past a constraint, so with $y$ the signed gap minus the offset, the spring wants $y_t = -3$ mm. The subproblem is

$$\min_y\ \tfrac{k}{2}(y - y_t)^2 + \tfrac{\mu}{2}(y - s)^2 - \lambda (y - s), \qquad s = \max(0,\ y - \lambda/\mu)$$

with the multiplier update $\lambda \leftarrow \lambda - \mu (y - s)$. While the constraint is violated, $s = 0$, and setting the derivative to zero gives $y = (k y_t + \lambda)/(k + \mu)$. Substituting the update shows that each outer iteration multiplies the violation by

$$\frac{k}{k + \mu}.$$

In plain words: the multiplier soaks up the force the penalty could not supply, and the violation shrinks by a fixed factor per update, without $\mu$ ever growing. With $\mu = 0.1k = 100$ N/m (the ratio the paper uses, see below), the first solve leaves $y = -2.73$ mm and each update keeps 91% of it. With a 1 mm offset $\delta$ between the constraint and the real surface, the iterate is clear of the real surface once $|y| < 1$ mm, which takes 11 more updates ($2.73 \times 0.909^{11} \approx 0.95$). A pure penalty with $\lambda = 0$ would need $\mu > 2k$ to keep the violation under 1 mm, 20 times stiffer, and in a full mesh that stiffness lands in the Hessian.

### Two States - the Iterate and the Safe Path

Barrier-free IPC keeps the penetrating iterate $\hat x$ and builds a piecewise-linear safe path behind it ([arXiv 2512.12151](https://arxiv.org/html/2512.12151v2)):

$$x^{[k+1]} = (1 - \alpha^{[k+1]})\,x^{[k]} + \alpha^{[k+1]}\,\hat x^{[k+1]}, \qquad \alpha^{[k+1]} = \text{MaxStepSize}\big(x^{[k]} \to \hat x^{[k+1]}\big)$$

In plain words: run CCD on the straight segment from the last safe state to the new iterate, and move the safe state as far along it as CCD allows. The iterate is never truncated, so contacts with a later TOI keep their constraints and multipliers and "respond immediately" (Figure 2c in the paper). The offset $\delta$ is what lets $\alpha$ reach 1: the constraints aim for a gap of $\delta$, so an iterate that misses that target by less than $\delta$ is still intersection-free.

### Cumulative TOI Termination

Unrolling the blend writes the safe state as a weighted sum of the starting state and every iterate:

$$x^{[k]} = \sum_{i=0}^{k} \beta_i^{[k]}\,\hat x^{[i]}, \qquad \beta_i^{[k]} = \alpha^{[i]} \prod_{j=i+1}^{k} \big(1 - \alpha^{[j]}\big), \quad \alpha^{[0]} = 1$$

The solver stops when the early states no longer matter: $\sum_{i=0}^{K_{\min}-1} \beta_i^{[k]} < \varepsilon$ with $\varepsilon = 10^{-3}$ ([arXiv 2512.12151](https://arxiv.org/html/2512.12151v2)). Because the states $0, \dots, K_{\min}-1$ together make up $x^{[K_{\min}-1]}$, whose weights sum to 1, that sum equals one running product (this note's derivation):

$$\sum_{i=0}^{K_{\min}-1} \beta_i^{[k]} = \prod_{j=K_{\min}}^{k} \big(1 - \alpha^{[j]}\big)$$

So the solver needs only a scalar $\beta \leftarrow (1 - \alpha)\beta$ from iteration $K_{\min}$ on, which is exactly how the algorithm and libuipc implement it.

**Worked example (this note's numbers).** If every step after $K_{\min}$ is clipped to $\alpha = 0.5$, $\beta = 0.5^{n}$ falls below $10^{-3}$ after 10 steps. If one fold clips every step to $\alpha = 0.01$, it takes $\ln 10^{-3} / \ln 0.99 \approx 688$ steps. In barrier-free IPC the iterate is not truncated, so once the contact set settles and the iterate is within $\delta$ of its targets, CCD can return $\alpha = 1$ and $\beta$ drops to 0 at once (this note's reading).

**What it means physically.** The paper shows that one Newton step per time step matches semi-implicit Euler, with local error $O(h^2)$, so $K_{\min} = 1$ gives semi-implicit behavior; a larger $K_{\min}$ makes the result lean on later, better-converged states. It argues first-order accuracy overall: contact-set changes happen at finitely many moments, each adding $O(h)$ error, and a 1D test shows slope-1 convergence (Fig. 7). The experiments use $K_{\min} = 6$ for friction and cloth and $K_{\min} = 2$ otherwise ([arXiv 2512.12151](https://arxiv.org/html/2512.12151v2)).

## ***How We Got Here***
---
*IPC made robust contact a solver property in 2020; GPU ports in 2023 and 2024 made it fast enough to measure where time goes; 2024 and 2025 work attacked conditioning and the global step from several sides; barrier-free IPC (Dec 2025) removed the barrier and the lock together, and libuipc shipped it in 2026.*

- **2020, IPC.** Li et al. (ACM TOG 39(4)) introduce the log barrier and the CCD-filtered line search, so every iterate is intersection-free ([IPC](https://par.nsf.gov/servlets/purl/10190974)).
- **2023 to 2024, GIPC.** A Gauss-Newton GPU IPC on an RTX 4090 with ACCD over an LBVH, which calls `updateBVHs()` inside each Newton iteration ([arXiv 2308.09400](https://arxiv.org/pdf/2308.09400)). It is the main baseline below.
- **Nov 2024, BAL.** Guo, Li, Yang, Li and Wang (ACM TOG 43(6)) add an augmented Lagrangian on top of the barrier to improve conditioning, with block-Jacobi warm starts for PCG; they report up to 3.8x over GIPC and 80.1x over IPC ([arXiv 2407.00046](https://arxiv.org/html/2407.00046v1); [Crossref](https://api.crossref.org/works/10.1145%2F3687988)).
- **Aug 2025, OGC.** Offset Geometric Contact removes CCD from the loop with per-vertex displacement bounds instead of a global step ([[Per-Vertex Displacement Bounds Instead of Global CCD]]; [OGC](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)).
- **Dec 13, 2025, barrier-free IPC.** Zheng, Luo and Li (CMU; Li also at Genesis AI) post "Robust and Efficient Penetration-Free Elastodynamics without Barriers", naming TOI locking; v2 follows on Jan 5, 2026 ([arXiv 2512.12151](https://arxiv.org/abs/2512.12151v2)), and v3 on May 28, 2026, with new GIPC timings for the animal-well scene ([v3](https://arxiv.org/pdf/2512.12151v3)). It appears in ACM TOG 2026 with a SIGGRAPH 2026 presentation, DOI 10.1145/3811035, with code on an `AL-release` branch of a libuipc fork ([project page](https://simulation-intelligence.github.io/barrier-free/)).
- **Mar 29, 2026, libuipc AL-IPC.** pyuipc's news thanks "Genesis AI for contributing AL-IPC (Augmented Lagrangian IPC) integration" ([pyuipc](https://pypi.org/project/pyuipc/)).
- **Nov 2026, batched IPC.** B-IPC runs IPC across robot environments with a per-environment CCD step bound and compares against libuipc ([arXiv 2611.39802](https://arxiv.org/pdf/2611.39802)).

## ***How It Works***
---
*One outer iteration solves a smooth subproblem with no CCD, then runs CCD twice: once to grow the constraint set and once to move the safe state. The GPU work is the usual Newton pipeline plus a per-vertex filter and two reductions.*

### The Outer Loop

The paper's Algorithms 1 to 3 ([arXiv 2512.12151](https://arxiv.org/html/2512.12151v2)), as one loop:

```mermaid
flowchart TD
    S["Start of step: x = x_hat = x_t, beta = 1, k = 0"] --> P
    P["SolveSubproblem: linearize constraints at safe x,<br/>Newton + PCG + backtracking on L (no CCD)"] --> U
    U["Update multipliers and slacks once"] --> A
    A["UpdateActiveSet: BVH + CCD on x to x_hat,<br/>keep earliest pair per vertex, decay inactive"] --> M
    M["MaxStepSize: CCD on x to x_hat, alpha"] --> B
    B["x = (1 - alpha) x + alpha x_hat"] --> T
    T{"k + 1 >= K_min?"} -- yes --> Q["beta = (1 - alpha) beta"]
    T -- no --> K
    Q --> K{"beta > epsilon?"}
    K -- yes --> P
    K -- no --> E["Return safe x, velocity (x - x_t) / h"]
```

- **The subproblem has no CCD.** Its line search backtracks on the augmented energy $L$ until a full step is accepted; for linear elasticity that is one Newton step. This reading follows the paper's Algorithm 2; the paper does not spell out that no TOI check runs there, but the iterate is allowed to penetrate, so none is needed.
- **CCD is called twice per outer iteration**, both times on a straight segment from the safe state: once in `UpdateActiveSet` and once in `MaxStepSize`. That is how the paper's pseudocode reads. libuipc's AL loop runs one detection and uses its results for both ([[Active-Set-Aware CCD for Augmented Lagrangian Contact]]).
- **The returned state is the safe one.** The penetrating iterate never leaves the solver.

### Linearized Constraints and Their Update

Each active pair $i$ gets a constraint linearized at the last safe state $x$ ([arXiv 2512.12151](https://arxiv.org/html/2512.12151v2), Eq. 10):

$$c_i(\hat x) = d_i(x) + \nabla d_i(x)^{\mathsf T}(\hat x - x) - \delta \ \ge\ 0$$

In plain words: replace the true distance by its tangent plane at the safe state, and ask for a gap of at least $\delta$ along it. Because $x$ is fixed during the subproblem, each $c_i$ is linear in $\hat x$, so its Hessian contribution is a constant rank-one block, not a barrier that stiffens as the gap closes. With slacks $s_i \ge 0$ and weights $\gamma_i$, the energy is

$$L(\hat x) = E(\hat x) + \sum_i \gamma_i \Big[\tfrac{\mu}{2}\,(c_i - s_i)^2 - \lambda_i\,(c_i - s_i)\Big]$$

and after each subproblem the updates are $s_i \leftarrow \max(0, c_i - \lambda_i/\mu)$ and $\lambda_i \leftarrow \lambda_i - \mu(c_i - s_i)$, with $\lambda_i$ reset to 0 for constraints that are inactive ($s_i > 0$). Inactive constraints decay, $\gamma_i \leftarrow 0.9\,\gamma_i$, and are dropped below 0.01, so a contact that separates fades out over about 44 iterations ($\ln 0.01 / \ln 0.9 \approx 43.7$) instead of vanishing at once.

$\delta$ plays the role of IPC's $\hat d$ and is set from mesh resolution: 1 mm in most of the paper's scenes, 0.2 mm for chain rings and twisting rods, 2 mm for cloth and $10^{-6}$ m for a masonry arch (Table 2).

### Choosing the Penalty Once per Step

$\mu$ is set once per time step from the elastic Hessian, $\mu = C \max_i (\nabla^2 E)_{ii}$ with $C = 0.1$, "to keep conditioning close to the elastic Hessian's" ([arXiv 2512.12151](https://arxiv.org/html/2512.12151v2)). A fallback doubles $\mu$ and halves $\delta$ if $\alpha$ stays below $10^{-4}$ for 50 iterations; the authors report it never triggered.

**Worked example (this note's numbers).** If the largest diagonal entry of the elastic Hessian (mass over $h^2$ plus stiffness) is $10^6$ N/m, then $\mu = 10^5$ N/m. A single active constraint on a vertex then adds about 10% of that entry to its diagonal block, so the PCG iteration count stays close to that of the contact-free problem. In the toy model above, the same ratio made each multiplier update keep 91% of the violation; that is consistent with the 16 to 30 outer iterations per step the paper reports, though the paper does not make this link.

### Active Set - Earliest Pair per Vertex

`UpdateActiveSet` runs BVH and CCD queries on the segment from $x^{[k]}$ to $\hat x^{[k]}$, keeps only pairs that are the earliest collision for at least one vertex, and adds them with $\lambda = 0$, $\gamma = 1$ ([arXiv 2512.12151](https://arxiv.org/html/2512.12151v2), Alg. 3). This is the key difference from IPC: IPC learns about the single earliest pair in the scene per iteration, this filter learns about the earliest pair at every vertex.

On a GPU the filter is a per-vertex minimum. A sketch (this note's code, not the paper's), with TOIs in $[0, 1]$ so their float bit patterns sort like the numbers:

```cuda
// Pass 1: one thread per pair that CCD found colliding on x -> x_hat.
__global__ void earliestPerVertex(int nPairs, const int4* verts,
                                  const float* toi, unsigned long long* best) {
  int p = blockIdx.x * blockDim.x + threadIdx.x;
  if (p >= nPairs) return;
  unsigned long long key =
      ((unsigned long long)__float_as_uint(toi[p]) << 32) | (unsigned)p;
  int4 v = verts[p];                       // pair's vertices, -1 if unused
  if (v.x >= 0) atomicMin(&best[v.x], key);
  if (v.y >= 0) atomicMin(&best[v.y], key);
  if (v.z >= 0) atomicMin(&best[v.z], key);
  if (v.w >= 0) atomicMin(&best[v.w], key);
}
```

- `key` puts the TOI in the high 32 bits and the pair index in the low 32 bits, so one 64-bit `atomicMin` picks the earliest pair and breaks ties by index, which keeps the result deterministic ([[CUDA Memory Model and Atomics]]).
- `__float_as_uint` reinterprets the TOI's bits; for non-negative floats, larger numbers have larger bit patterns, so integer order is float order.
- Each pair writes to up to four vertices (point-triangle or edge-edge); `best` starts at all ones before the launch.
- A second pass keeps pair $p$ if any of its vertices has `(best[v] & 0xffffffff) == p`, then compacts the kept pairs with a scan ([[Parallel Reduction and Scan]]).

### GPU Building Blocks

The paper's implementation, on an i9-13900K with an RTX 4090 ([arXiv 2512.12151](https://arxiv.org/html/2512.12151v2)):

| Stage | Implementation |
|---|---|
| Hessian storage | Symmetric 3x3 block sparse row (BSR), diagonal and upper blocks only ([[Sparse Linear Algebra on GPUs]]) |
| PSD projection | Analytic, per vertex block; 2.34x fewer multiplications and 3.17x faster assembly |
| Linear solve | CG with 3x3 block-Jacobi preconditioner, relative tolerance $10^{-4}$, warp-level reduction in the BSR SpMV ([[Krylov Solvers on GPUs]]) |
| Broad phase | Linear BVH ([[GPU Tree Construction - LBVH, Radix Trees and Octrees]]) |
| Narrow phase | ACCD ([[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]]) |
| Libraries | Thrust and cuBLAS |

Two scalars steer the loop: $\alpha$, a global minimum over CCD results, and $\beta$, updated from it. Each needs a reduction and, if the host decides whether to iterate, a device-to-host read per outer iteration; keeping that decision on the device is the subject of [[Keeping Solver Control Decisions in One CUDA Graph]].

### Why CCD Becomes the Dominant Cost

Table 1 of the paper (seconds per time step), with per-iteration costs computed here by dividing by the Newton iteration count ([arXiv 2512.12151v3](https://arxiv.org/pdf/2512.12151v3); v2 had slower GIPC numbers for Fig. 4, 228.79 iterations and 125.02 s):

| Scene | Solver | Newton iters | PCG | CCD | Total | PCG per iter | CCD per iter |
|---|---|---|---|---|---|---|---|
| Fig. 1 squishy balls | Barrier-free | 30.09 | 1.229 | 3.124 | 5.367 | 0.041 | 0.104 |
| | GIPC (residual stop) | 408.93 | 305.46 | 33.65 | 528.57 | 0.747 | 0.082 |
| Fig. 3 chain rings | Barrier-free | 16.13 | 0.114 | 0.499 | 0.657 | 0.0071 | 0.031 |
| | GIPC (residual stop) | 261.61 | 44.52 | 3.432 | 67.77 | 0.170 | 0.013 |
| Fig. 4 animal well | Barrier-free | 19.23 | 0.534 | 0.446 | 1.300 | 0.028 | 0.023 |
| | GIPC (residual stop) | 224.75 | 69.74 | 9.50 | 115.31 | 0.310 | 0.042 |

Read across: PCG per iteration falls 11x to 24x because the Hessian no longer carries barrier stiffness, and Newton iterations fall 12x to 16x against GIPC's residual stop (3.5x to 10.4x against GIPC with the TOI stop: 137.42, 167.06 and 68.06 iterations). CCD per iteration does not fall, and on two scenes it rises; the algorithm now calls it twice per iteration. So its share of the time jumps:

```mermaid
xychart-beta
    title "CCD share of total time per step (paper's Table 1)"
    x-axis ["Fig 1 GIPC", "Fig 1 barrier-free", "Fig 3 GIPC", "Fig 3 barrier-free", "Fig 4 GIPC", "Fig 4 barrier-free"]
    y-axis "CCD share (%)" 0 --> 80
    bar [6.4, 58.2, 5.1, 76.0, 8.2, 34.3]
```

The paper says the same in words: in collision-intensive scenes "the cost of CCD surpasses the linear solver and becomes the dominating factor", 2.69x the PCG time on a stacked-cloth test, and its BVH queries "currently do not exploit information from the active constraint set" ([v3](https://arxiv.org/pdf/2512.12151v3)). How that information could be used safely is the subject of [[Active-Set-Aware CCD for Augmented Lagrangian Contact]]. Its own line search costs 0.134 s per step on the Fig. 1 scene against GIPC's 154.66 s.

This is Amdahl's law applied to a solver: once PCG and iteration count shrink, the part that did not shrink sets the time.

$$T_{\text{step}} \approx N_{\text{iter}}\,\big(t_{\text{PCG}} + t_{\text{CCD}} + t_{\text{asm}}\big)$$

On the Fig. 1 scene, cutting $t_{\text{CCD}}$ in half would save 1.56 s of 5.37 s (29%), while halving PCG would save 0.61 s (11%).

### libuipc AL-IPC and the Semi-Implicit Exit

libuipc exposes both ideas, with its own defaults ([libuipc config](https://spirimirror.github.io/libuipc-doc/specification/scene_config/); [libuipc Newton docs](https://spirimirror.github.io/libuipc-doc/specification/scene_configs/newton/)):

| Key | Default | Meaning (docs) |
|---|---|---|
| `contact/constitution` | `"ipc"` | `"al-ipc"` selects "augmented-Lagrangian IPC" |
| `contact/al-ipc/mu_scale_mode` | `"per_vertex"` | "stable mass-based per-vertex estimate"; `"diag_norm"` is "experimental" |
| `contact/al-ipc/mu_scale_fem` | `5e7` | $\mu_i = m_i \cdot 5 \times 10^7 \cdot \Delta t^2$ |
| `contact/al-ipc/mu_scale_abd` | `1e5` | Same, with body mass, for affine bodies |
| `contact/al-ipc/mu_scale_diag_norm` | `0.1` | $\mu = 0.1 \max_i \lvert H_E(i,i) \rvert$, the paper's rule |
| `contact/al-ipc/toi_threshold` | `0.1` | "Remaining cumulative safe-path weight tolerated by AL termination" |
| `contact/al-ipc/alpha_lower_bound` | `1e-6` | "CCD steps at or below this value do not advance the collision-free state or termination progress" |
| `contact/al-ipc/decay_factor` | `0.3` | Multiplies an inactive constraint's weight after each outer update |
| `newton/semi_implicit/enable`, `K_min`, `beta_tol` | on, 6, `1e-3` | Plain IPC: $\beta \leftarrow (1-\alpha)\beta$ from `K_min` on, and $\beta \le$ `beta_tol` is "an additional early-exit condition" |

AL-IPC's weight "starts at one and ... stays at one for the first `K_min - 1` completed outer updates", then updates by $w \leftarrow (1 - \alpha_{\text{CCD}})\,w$; it terminates when $w \le$ `toi_threshold` and the animation and `newton/min_iter` checks pass. Backtracking in the inner solve does not count as an outer update.

**Worked example (this note's numbers).** The library's defaults are looser than the paper's: with every clipped step at $\alpha = 0.5$, $w \le 0.1$ after 4 counted steps against 10 for $\varepsilon = 10^{-3}$. Counting starts at `K_min`, so with the default of 6 that is 9 outer updates in all against 15. Inactive constraints fade faster too: with a decay factor of 0.3 a weight falls below 0.01 in 4 updates ($0.3^4 = 0.0081$) against 44 at 0.9. The paper does not report these settings, so results from the library and the paper are not directly comparable.

**Per-vertex penalty.** For a 1 g FEM vertex at $\Delta t = 0.01$ s, $\mu_i = 10^{-3} \times 5 \times 10^7 \times 10^{-4} = 5$ N/m. The penalty scales with each vertex's own mass, so a light vertex is not given the stiffness that the heaviest or stiffest part of the scene would need; the docs do not say how the constant $5 \times 10^7$ was chosen.

## ***Where It Is Now***
---
*As of December 2026, barrier-free IPC is published, has code, and ships in libuipc as an opt-in contact pipeline; the cumulative-step stop is on by default even in plain IPC mode there. The open engineering is CCD, now the biggest cost in the fast solver.*

- **Publication.** ACM TOG 2026, presented at SIGGRAPH 2026, DOI 10.1145/3811035; code on the `AL-release` branch of a libuipc fork ([project page](https://simulation-intelligence.github.io/barrier-free/)).
- **Measured gains (paper, RTX 4090).** 98.5x over GIPC on the Fig. 1 squishy balls (5.37 s against 528.57 s per step), 103.15x on chain rings, 26.9x to 59.18x against GIPC with the same TOI stopping rule, 5.05x to 84.4x over the Cubic Barrier method (most of the 84.4x is matrix assembly in an older version of that solver, see [[Cubic Barrier and Dynamic Contact Stiffness]] and [[Contact Matrix Assembly on GPUs]]), and 33.1x over OGC on a twisting-cloth case with OGC still showing artifacts. Against IPC with TOI termination, 4.24x fewer Newton iterations on average ([arXiv 2512.12151](https://arxiv.org/html/2512.12151v2)). These are the authors' comparisons on their scenes.
- **The stopping rule alone helps barrier solvers.** Adding the TOI-based stop to GIPC cuts its Newton iterations 3.3x on the animal-well scene (224.75 to 68.06) and its time 2.4x (115.31 s to 47.75 s) (Table 1 of [v3](https://arxiv.org/pdf/2512.12151v3)). The paper's text still says 2.67x, which matches v2's table.
- **libuipc.** `contact/constitution = "al-ipc"` with mass-based per-vertex $\mu$ by default; plain IPC mode uses the semi-implicit $\beta$ exit by default with `K_min = 6`, `beta_tol = 1e-3`. A [v1.0.0 release](https://github.com/spiriMirror/libuipc/releases/tag/v1.0.0) is listed on GitHub, and the title of [PR 534](https://github.com/spiriMirror/libuipc/pull/534) says it corrects AL-IPC termination for that version. Neither page could be opened on Dec 25, 2026, so the rule above is the one in the docs. pyuipc 0.0.30 was released Nov 26, 2026 ([pyuipc](https://pypi.org/project/pyuipc/); [libuipc config](https://spirimirror.github.io/libuipc-doc/specification/scene_config/)).
- **Other routes around the lock.** Per-vertex bounds (OGC, Divide and Truncate in Newton's VBD solver) drop the global CCD step entirely ([[Per-Vertex Displacement Bounds Instead of Global CCD]]; [[Planar Divide-and-Truncate vs Convex Collision-Free Regions]]); batched IPC keeps the global step but scopes it per environment ([arXiv 2611.39802](https://arxiv.org/pdf/2611.39802); [[Collision-Free Line Searches in GPU IPC]]).

## ***Trade-offs & Open Problems***
---
*The method trades a barrier's built-in guarantee for an argument that depends on parameters, and trades many cheap iterations for fewer iterations that each run CCD twice. Each of those choices has a cost the paper names.*

| Choice | Gains | Costs |
|---|---|---|
| Penetrating iterate, safe path | No TOI locking; later contacts kept | Two states in memory; CCD twice per iteration |
| Linearized constraints at the safe state | Constant Hessian blocks, good conditioning | Tangent plane can be poor for large rotations; needs re-linearization each iteration |
| Fixed $\mu$ with multipliers | Hessian stays near the elastic one | Violation shrinks by a fixed factor per update, so tens of outer iterations |
| Offset $\delta$ | Lets $\alpha = 1$ while constraints are slightly violated | Too large: visible gaps; too small: "constraint conflicts" (paper) |
| Cumulative TOI stop | Stops without full convergence; cut GIPC iterations 3.3x on one scene | First-order accurate, semi-implicit flavor, not a converged implicit Euler step |
| Earliest pair per vertex | Many contacts per iteration | Atomic per-vertex minimum plus a compaction pass |

- **Guarantees depend on parameters.** Robustness rests on a large enough $\mu$ and a small enough $\delta$; the adaptive fallback exists but never fired in the paper's tests ([arXiv 2512.12151](https://arxiv.org/html/2512.12151v2)).
- **CCD that ignores the active set.** The paper's BVH queries "currently do not exploit information from the active constraint set". [[Active-Set-Aware CCD for Augmented Lagrangian Contact]] covers what can be reused safely, and why querying only near active constraints is not enough. The refit-versus-rebuild question is in [[Collision-Free Line Searches in GPU IPC]] and [[Incremental GPU Broad Phases with Found and Lost Pairs]].
- **Cloth.** Supported but "not fully optimized"; co-dimensional filtering is left as future work.
- **Nonlinear elasticity.** Finite termination and first-order accuracy are shown for linear elasticity; for nonlinear materials the authors rely on experiments.
- **Combining routes.** Whether per-vertex displacement bounds could replace the global $\alpha$ in the safe-path blend, giving each vertex its own step, is not in the papers read here (this note's observation).
- **Library and paper differ.** libuipc's default termination (0.1), decay (0.3) and per-vertex $\mu$ differ from the paper's (0.001, 0.9, global $\mu$); benchmarks need to state which were used.

## ***Resources***
---
*The paper is the primary source for the method and its numbers; the libuipc docs are the source for what ships.*

- [Zheng, Luo and Li, Robust and Efficient Penetration-Free Elastodynamics without Barriers](https://arxiv.org/html/2512.12151v2) ([abstract](https://arxiv.org/abs/2512.12151v2); [project page and code](https://simulation-intelligence.github.io/barrier-free/)): TOI locking, augmented Lagrangian, safe path, cumulative termination. Table 1 timings are from [v3](https://arxiv.org/pdf/2512.12151v3).
- [libuipc scene configuration](https://spirimirror.github.io/libuipc-doc/specification/scene_config/): `al-ipc` keys and defaults.
- [libuipc Newton docs](https://spirimirror.github.io/libuipc-doc/specification/scene_configs/newton/): semi-implicit $\beta$ exit and AL-IPC termination weight.
- [pyuipc on PyPI](https://pypi.org/project/pyuipc/): AL-IPC integration date and releases.
- [Guo et al., Barrier-Augmented Lagrangian for GPU-based Elastodynamic Contact](https://arxiv.org/html/2407.00046v1) ([ACM TOG 43(6)](https://api.crossref.org/works/10.1145%2F3687988)): multipliers on top of the barrier.
- [Li et al., Incremental Potential Contact](https://par.nsf.gov/servlets/purl/10190974): the barrier and CCD-filtered line search.
- [GIPC](https://arxiv.org/pdf/2308.09400): the GPU IPC baseline.
- [OGC](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf): per-vertex bounds, the other route around the global step.
- [B-IPC](https://arxiv.org/pdf/2611.39802): batched IPC with per-environment step bounds.

## ***Related Notes***
---
*The line-search kernels this method calls less often, the other ways around a global step, and the GPU pieces it is built from.*

- [[Collision-Free Line Searches in GPU IPC]] — The global CCD step bound that causes TOI locking, and its GPU kernels.
- [[Per-Vertex Displacement Bounds Instead of Global CCD]] — OGC and Divide-and-Truncate: per-vertex limits instead of one step.
- [[Planar Divide-and-Truncate vs Convex Collision-Free Regions]] — Direction-aware per-vertex regions.
- [[Cubic Barrier and Dynamic Contact Stiffness]] — The single-precision barrier solver this method is benchmarked against.
- [[Augmented Lagrangian Rigid-Body Solvers on GPUs]] — Augmented Lagrangian contact for rigid bodies (AVBD).
- [[Active-Set-Aware CCD for Augmented Lagrangian Contact]] — How to cut the CCD cost that dominates here.
- [[Primitive-Level CCD on GPUs - Scalable CCD and Tight Inclusion]] — The narrow phase run on each candidate.
- [[Batched Continuous Collision Detection on GPUs]] — Conservative advancement and the wider CCD landscape.
- [[Incremental GPU Broad Phases with Found and Lost Pairs]] — Reusing broad-phase work across iterations.
- [[GPU Tree Construction - LBVH, Radix Trees and Octrees]] — Planned: the LBVHs these solvers build and refit.
- [[Krylov Solvers on GPUs]] — The block-Jacobi PCG inside each subproblem.
- [[Sparse Linear Algebra on GPUs]] — BSR storage and SpMV.
- [[CUDA Memory Model and Atomics]] — 64-bit `atomicMin` for the earliest pair per vertex.
- [[Parallel Reduction and Scan]] — The global minimum for $\alpha$ and pair compaction.
- [[Keeping Solver Control Decisions in One CUDA Graph]] — Keeping the $\alpha$ and $\beta$ decisions on the device.
- [[Masked and Early-Exit Batched Solvers]] — Per-environment stopping when many scenes share a launch.
- [[Colored Gauss-Seidel in GPU Physics Solvers]] — The local-solver family that uses per-vertex bounds instead.
- [[Vertex Covers and Symmetric Self-Collision Queries]] — Cutting the cost of the BVH queries that dominate CCD here.
- [[Approximate Contact Search on GPUs]] — What happens to a no-crossing promise when the contact list has gaps.
- [[Contact Matrix Assembly on GPUs]] — Building the contact Hessian with sorts, caches or no matrix at all.
