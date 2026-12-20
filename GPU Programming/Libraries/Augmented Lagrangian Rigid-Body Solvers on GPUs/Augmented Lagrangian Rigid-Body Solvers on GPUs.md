---
tags:
  - gpu-programming
  - libraries
  - physics-simulation
  - rigid-bodies
  - augmented-lagrangian
  - vertex-block-descent
  - graph-coloring
  - contact
aliases:
  - AVBD
  - Augmented Vertex Block Descent
  - Augmented Lagrangian Rigid Bodies on GPUs
status: complete
sources:
  - https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf
  - https://graphics.cs.utah.edu/research/projects/avbd/
  - https://graphics.cs.utah.edu/research/projects/avbd/Augmented_VBD-SIGGRAPH25_RTL.pdf
  - https://arxiv.org/pdf/2403.06321
  - https://www.mit.edu/~dimitrib/Multiplier_Methods_Paper.pdf
  - https://box2d.org/files/ErinCatto_SequentialImpulses_GDC2006.pdf
  - https://box2d.org/posts/2024/02/solver2d/
  - https://matthias-research.github.io/pages/publications/PBDBodies.pdf
  - https://newton-physics.github.io/newton/1.0.0/api/_generated/newton.solvers.SolverVBD.html
  - https://newton-physics.github.io/newton/1.2.0/api/_generated/newton.solvers.SolverVBD.html
  - https://newton-physics.github.io/newton/1.2.0/api/newton_solvers.html
  - https://isaac-sim.github.io/IsaacLab/develop/source/how-to/solver_tuning_vbd.html
  - https://developer.nvidia.com/blog/newton-adds-contact-rich-manipulation-and-locomotion-capabilities-for-industrial-robotics
  - https://github.com/savant117/avbd-demo2d
  - https://github.com/savant117/avbd-demo3d
  - https://github.com/sbobyn/three-avbd/wiki
  - https://github.com/jure/webphysics
  - https://images.nvidia.com/aem-dam/Solutions/geforce/ada/nvidia-ada-gpu-architecture.pdf
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Primal and Dual Solvers|Primal and Dual Solvers]]
    - [[#Penalty, Lagrange Multipliers and the Augmented Lagrangian|Penalty, Lagrange Multipliers and the Augmented Lagrangian]]
    - [[#Worked Example - A Heavy Body on a Stiff Joint|Worked Example: A Heavy Body on a Stiff Joint]]
    - [[#A Rigid Body as a Six-Unknown Vertex|A Rigid Body as a Six-Unknown Vertex]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#One AVBD Step|One AVBD Step]]
    - [[#The Primal Pass - One 6x6 Solve per Body|The Primal Pass: One 6x6 Solve per Body]]
    - [[#The Dual Pass - Multipliers, Stiffness Ramping and Friction|The Dual Pass: Multipliers, Stiffness Ramping and Friction]]
    - [[#Keeping the 6x6 System Positive Definite|Keeping the 6x6 System Positive Definite]]
    - [[#Error Correction and Warm Starting|Error Correction and Warm Starting]]
    - [[#Coloring a Contact Graph Every Step|Coloring a Contact Graph Every Step]]
    - [[#Worked Example - Where the Time Goes in a 110,000-Body Pile|Worked Example: Where the Time Goes in a 110,000-Body Pile]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Augmented Vertex Block Descent (AVBD) turns Vertex Block Descent into a rigid-body solver: each body is one 6-unknown block solved in a colored Gauss-Seidel sweep, and hard joints and contacts are enforced with Lagrange multipliers that are updated after every sweep. On a GPU this gives stable stacks of hundreds of thousands of bodies in a few iterations, because the expensive part is gathering contact data, not the math.*

- **The idea in one line.** Write every joint and contact as an energy $\tfrac12 k\,C^2 + \lambda C$; solve each body's 6x6 Newton step with the multiplier $\lambda$ frozen (the *primal* pass, one color at a time), then update $\lambda \leftarrow kC + \lambda$ for every constraint at once (the *dual* pass) ([Giles, Diaz & Yuksel 2025](https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf)).
- **Why it beats plain penalties.** A penalty spring of stiffness $k$ stretches by force over $k$; the multiplier carries the force instead, so the constraint error goes toward zero with a finite $k$. That is the method of multipliers from 1969 optimization, applied per constraint ([Bertsekas 1976](https://www.mit.edu/~dimitrib/Multiplier_Methods_Paper.pdf)).
- **What makes it work in practice.** A stiffness ramp ($k \leftarrow k + \beta|C|$, $\beta = 10$), contact and friction limits as clamps on $\lambda$, a diagonal approximation that keeps each 6x6 system positive definite, partial error correction ($\alpha = 0.95$) and warm starting across steps ($\gamma = 0.99$). The paper used those three values for every example.
- **GPU numbers (RTX 4090, DirectX 11 compute).** 110,000 bodies: 3.5 ms with 4 AVBD iterations (9.8 ms with collision detection) against 10.8 ms for 15 VBD iterations, 14.1 ms for 15 sequential-impulse iterations and 19.5 ms for 6 XPBD substeps; 510,000 bodies: 10.3 ms against 26.5, 78.4 and 524.7 ms.
- **Where it is now (Dec 2026).** Newton's `SolverVBD` integrates rigid bodies with AVBD; between the 1.0 and 1.2 docs it went from soft, ramped penalties with four joint types to hard contacts and hard joints by default with seven joint types ([1.0](https://newton-physics.github.io/newton/1.0.0/api/_generated/newton.solvers.SolverVBD.html), [1.2](https://newton-physics.github.io/newton/1.2.0/api/_generated/newton.solvers.SolverVBD.html)). Independent WebGPU ports run the paper's scenes in a browser ([three-avbd](https://github.com/sbobyn/three-avbd/wiki)).

## ***The Problem***
---
*Rigid-body engines must keep tall stacks standing, heavy objects hanging from light chains and joints from stretching, all in a fixed time budget. The usual GPU-friendly solvers either need many iterations for that or lose stiffness, and the methods that are exact need a global solve that a GPU does badly.*

- **Hard constraints are infinitely stiff.** A contact must not let two boxes pass through each other and a joint must not stretch. Treated as springs, they need enormous stiffness, and a system with both very stiff and very soft parts is badly conditioned: an iterative solver propagates the soft parts' forces very slowly. VBD's authors list a 1:10,000 stiffness ratio as a case where VBD converges poorly ([Chen et al. 2024](https://arxiv.org/pdf/2403.06321)).
- **Large mass ratios break local solvers.** A 50,000:1 mass ratio between a pendulum's bob and its links stretched or broke XPBD and sequential impulse in AVBD's tests; only AVBD held the chain length ([Giles et al.](https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf), Fig. 7).
- **Stacks need force to travel down the pile.** A 40-level pile only stands if the weight of the top reaches the bottom within one frame. Local solvers move information a limited distance per iteration, so piles are the standard test of how many iterations a method needs (see [[Colored Gauss-Seidel in GPU Physics Solvers#Convergence and the Number of Colors|propagation per sweep]]).
- **The GPU wants wide, independent work.** Sequential impulse is Gauss-Seidel over constraints, which serializes on shared bodies; XPBD runs many substeps of cheap updates; a global Newton solve needs a sparse factorization per step ([[Sparse Linear Algebra on GPUs]]). The question AVBD answers is how to get hard constraints and large ratios while keeping VBD's one-block-per-body parallel sweep.

## ***Foundations***
---
*Two ideas meet here: VBD's primal block descent, where each body moves to lower the total energy with its neighbors held still, and the augmented Lagrangian, where a per-constraint multiplier carries the constraint force so stiffness need not be infinite.*

### Primal and Dual Solvers

| Family | Unknowns iterated | One local update | Cost scales with | Examples |
|---|---|---|---|---|
| Dual (constraint space) | One impulse or multiplier per constraint | Solve one constraint, push both bodies | Number of constraints | Sequential impulse (PGS), XPBD, Box2D Soft Step |
| Primal (body space) | One position block per body | Minimize the body's local energy over all constraints touching it | Number of bodies | VBD, AVBD |
| Primal-dual | Body blocks, then multipliers | Primal sweep with $\lambda$ fixed, then $\lambda$ update | Bodies for the sweep, constraints for the cheap dual update | AVBD |

AVBD's own summary: primal methods (VBD, AVBD) scale with bodies, dual methods (XPBD, sequential impulse) scale with constraints ([Giles et al.](https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf)). In a pile each body touches several others through several contact points, so there are many more contact rows than bodies, which favors the primal side. Box2D's Catto makes the related point that "Constraint loops are much more expensive than body loops" ([Solver2D, 2024](https://box2d.org/posts/2024/02/solver2d/)).

### Penalty, Lagrange Multipliers and the Augmented Lagrangian

For a constraint $C_j(\mathbf{x}) = 0$ (a joint gap, a contact penetration), three ways to put it into the energy that implicit Euler minimizes:

| Method | Energy term | Force on body $i$ | Behavior |
|---|---|---|---|
| Penalty | $\tfrac12 k\,C_j^2$ | $-k\,C_j\,\partial C_j/\partial \mathbf{x}_i$ | Error $= $ force$/k$; needs $k \to \infty$ |
| Lagrange multiplier | $\lambda_j C_j$ | $-\lambda_j\,\partial C_j/\partial \mathbf{x}_i$ | Exact, but $\lambda$ comes from a saddle-point system |
| Augmented Lagrangian | $\tfrac12 k\,C_j^2 + \lambda_j C_j$ | $-(k\,C_j + \lambda_j)\,\partial C_j/\partial \mathbf{x}_i$ | Exact at the fixed point with finite $k$ |

The augmented-Lagrangian loop alternates a primal minimization with $\lambda$ fixed and a dual update ([Giles et al.](https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf), Eq. 8 to 11):

$$
\lambda_j^{(n+1)} = k_j^{(n)}\,C_j(\mathbf{x}) + \lambda_j^{(n)}
$$

*In words: whatever error the spring still leaves, multiply by its stiffness and add it to the remembered force.* When the error is zero the multiplier stops changing, and it then holds exactly the force the constraint has to carry. This is the method of multipliers that Hestenes and Powell proposed independently in 1969; its point is that "convergence may occur without the need to increase $c_k$ to infinity", which avoids the ill-conditioning of pure penalties, provided the penalty is above a threshold ([Bertsekas 1976](https://www.mit.edu/~dimitrib/Multiplier_Methods_Paper.pdf)).

### Worked Example - A Heavy Body on a Stiff Joint

*A small example shows why multipliers matter for mass ratios. The numbers use Newton's default joint stiffness ceiling and AVBD's 50,000:1 pendulum ratio; the arithmetic is this note's.*

Take a 1 kg link holding a 50,000 kg body under gravity ($g = 9.81\ \text{m/s}^2$), joint stiffness $k = 10^5$ N/m (Newton's `rigid_joint_linear_ke` default, [1.2 docs](https://newton-physics.github.io/newton/1.2.0/api/_generated/newton.solvers.SolverVBD.html)), time step $h = 1/60$ s (AVBD's step).

$$
\text{penalty stretch} = \frac{m g}{k} = \frac{50{,}000 \times 9.81}{10^5} \approx 4.9\ \text{m}
$$

*In words: as a plain spring, the joint would sag almost five meters.* With a multiplier, the quasi-static fixed point of the dual update is $C = 0$ and $\lambda = m g \approx 490{,}500$ N: the spring only has to push the remaining error to zero, not hold the load.

Now look at the 6x6 system each body solves. Its inertia term is $M/h^2$ (see below):

$$
\frac{m_{\text{heavy}}}{h^2} = 50{,}000 \times 3{,}600 = 1.8 \times 10^{8}\ \text{N/m}, \qquad
\frac{m_{\text{link}}}{h^2} = 1 \times 3{,}600 = 3{,}600\ \text{N/m}
$$

*In words: inside one step, the heavy body behaves like a spring 1,800 times stiffer than the joint, and the link like one 28 times softer than the joint.* The heavy body barely moves in its own local solve, and the link is pulled around by its joints. A primal solver handles this ratio inside each body's block; a solver that works constraint by constraint has to pass the heavy body's weight through many weak updates, which is where XPBD and sequential impulse stretched in AVBD's pendulum test.

### A Rigid Body as a Six-Unknown Vertex

VBD's unknown per vertex is a 3-vector. AVBD's per body is a position $\mathbf{p}_i$ and a unit quaternion $\mathbf{q}_i$, six degrees of freedom, with "subtraction" defined so that differences are 6-vectors ([Giles et al.](https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf), Eq. 20 and 21):

$$
\mathbf{x}_i - \mathbf{x}_j = \begin{bmatrix} \mathbf{p}_i - \mathbf{p}_j \\ \left(2\,\mathbf{q}_i \mathbf{q}_j^{-1}\right)_{v} \end{bmatrix}, \qquad
\mathbf{q} \leftarrow \text{normalize}\!\left(\mathbf{q} + \tfrac12 (0, \Delta\boldsymbol{\omega})\,\mathbf{q}\right)
$$

*In words: the rotational part of a difference is the vector part of twice the relative quaternion, a small-angle rotation vector; an update rotates by $\Delta\boldsymbol\omega$ and renormalizes.* The mass matrix $\mathbf{M}_i$ is 6x6 with the mass in the upper block and the world-space inertia tensor in the lower block. Each body's local problem is then the VBD objective with $\mathbf{M}_i$ in place of $m_i\mathbf{I}$:

$$
G_i(\mathbf{x}_i) = \frac{1}{2h^2}\,\lVert \mathbf{x}_i - \mathbf{y}_i \rVert^2_{\mathbf{M}_i} + \sum_{j \in \mathcal{F}_i} E_j(\mathbf{x})
$$

*In words: stay close to where inertia would take you, measured with the body's mass and inertia, while lowering the energy of every joint, contact and force touching you.* One quasi-Newton step solves a 6x6 system per body; see [[Batched Small-Matrix Linear Algebra]] for why 6x6 solves are register-sized work.

## ***How We Got Here***
---
*Real-time rigid bodies moved from velocity-level impulses to position-level substepping to primal block descent. AVBD is the 2025 step that put augmented-Lagrangian multipliers on top of VBD, and it reached production in NVIDIA's Newton engine within a year.*

```mermaid
timeline
    title Toward augmented-Lagrangian rigid bodies on GPUs
    1969 : Method of multipliers (Hestenes, Powell)
    2006 : Sequential impulses for game physics (Catto, GDC)
    2020 : XPBD rigid bodies with many substeps of one iteration
    2024 : Vertex Block Descent : Solver2D comparison, Box2D v3 Soft Step
    2025 : AVBD at SIGGRAPH and Real-Time Live : reference 2D and 3D demos
    2026 : Newton 1.0 SolverVBD with AVBD rigid bodies : hard contacts and joints by Newton 1.2 : WebGPU ports
```

- **1969 to 1976, optimization.** The method of multipliers (Hestenes; Powell, "different but equivalent") fixed the penalty method's need for infinite penalties; Bertsekas's 1976 survey gives the update $y^{k+1} = y^k + c_k h(x^k)$ for the quadratic penalty ([Bertsekas](https://www.mit.edu/~dimitrib/Multiplier_Methods_Paper.pdf)).
- **2006, sequential impulses.** Catto's GDC talk popularized solving contact and joint impulses one constraint at a time with accumulated, clamped impulses and warm starting, the basis of Box2D and many engines ([GDC 2006 slides](https://box2d.org/files/ErinCatto_SequentialImpulses_GDC2006.pdf)). Clamping an accumulated impulse to a range is the same move AVBD later makes on $\lambda$.
- **2020, XPBD for rigid bodies.** Müller, Macklin and colleagues argued that for accuracy "the best choice ... is to choose the maximum number of substeps with one iteration each", and that their XPBD-based method handles "infinitely stiff joints" and large mass ratios ([SCA 2020](https://matthias-research.github.io/pages/publications/PBDBodies.pdf)).
- **2024, comparisons and VBD.** Catto's Solver2D compared eight Gauss-Seidel variants and XPBD and adopted sub-stepping with warm starting, soft constraints and relaxation as Box2D v3's "Soft Step" ([Solver2D](https://box2d.org/posts/2024/02/solver2d/)). The same year VBD made each vertex the local problem of a colored block Gauss-Seidel sweep ([Chen et al.](https://arxiv.org/pdf/2403.06321); [[Colored Gauss-Seidel in GPU Physics Solvers]]).
- **2025, AVBD.** Giles, Diaz and Yuksel (ACM TOG 44(4), SIGGRAPH 2025) extended VBD with the augmented Lagrangian, rigid bodies, joints and friction, and showed it at Real-Time Live with "large scenes with over a million objects" ([project page](https://graphics.cs.utah.edu/research/projects/avbd/); [RTL abstract](https://graphics.cs.utah.edu/research/projects/avbd/Augmented_VBD-SIGGRAPH25_RTL.pdf)). MIT-licensed 2D and 3D C++ reference demos followed, described as "not intended to be a super optimized implementation" ([2D](https://github.com/savant117/avbd-demo2d), [3D](https://github.com/savant117/avbd-demo3d)).
- **2026, production and ports.** Newton 1.0's `SolverVBD` used "Augmented VBD (AVBD) for rigid bodies" with soft, ramped penalties; by the 1.2 docs contacts and structural joints default to hard augmented-Lagrangian mode (see [[#Where It Is Now|Where It Is Now]]). WebGPU ports (three-avbd, webphysics) run the full step in a browser.

## ***How It Works***
---
*Each step predicts inertial targets, detects contacts, recolors the body graph, then runs a few iterations of "primal sweep per color, dual update for all constraints". Velocities come from the position change at the end, as in any position-based implicit Euler step.*

### One AVBD Step

```mermaid
flowchart TD
    A["Inertial target y = x + h v + h^2 g<br/>per body (position and rotation)"] --> B["Broad phase: LBVH, then pair list"]
    B --> C["Narrow phase: contact points,<br/>reuse lambda and k from last step"]
    C --> D["Greedy coloring of bodies with<br/>joints, forces and contacts"]
    D --> E["Warm start: k = max(gamma k_prev, k_start),<br/>lambda = alpha gamma lambda_prev"]
    E --> F{"Iteration n < N?"}
    F -- yes --> G["Primal: for each color,<br/>every body builds 6x6 H and f, LDLT solve,<br/>double-buffered write"]
    G --> H["Dual: every constraint updates lambda<br/>(clamped) and ramps k"]
    H --> F
    F -- no --> I["v = (x - x_t) / h"]
```

This follows the paper's Algorithm 1 and Section 4: LBVH broad phase, discrete narrow phase that "persists" $\lambda$ and $k$ per contact, one incremental greedy coloring per step, per-color primal solves with a double-buffered write, then a parallel dual and stiffness update for all constraints ([Giles et al.](https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf)). For expensive constraints such as contacts, $C$ is replaced by a Taylor expansion about the step's start positions, with the second-order term dropped for contacts, so each iteration only does cheap linear algebra on stored Jacobians. All examples used $h = 1/60$ s.

### The Primal Pass - One 6x6 Solve per Body

*For each body of the current color: sum the 6x6 Hessian and 6-vector force from every constraint touching it, add inertia, solve. The paper solves with LDLᵀ and calls the step quasi-Newton because of the Hessian approximation.*

A CUDA sketch, one thread per body (the paper does not say how many threads it gives a body; this layout and the data structures are this note's):

```cuda
// One thread per body of the current color.
__global__ void avbd_primal_color(const int* bodies, int n,          // bodies in this color
                                  const int* row_off, const Row* rows,  // constraint rows per body
                                  const Body* B, const float* lam, const float* k,
                                  float inv_h2, Pose* x_out) {
  int t = blockIdx.x * blockDim.x + threadIdx.x;
  if (t >= n) return;
  int i = bodies[t];
  float H[21], f[6];                                   // packed symmetric 6x6, rhs
  inertia_term(B[i], inv_h2, H, f);                    // M/h^2 and -M/h^2 (x - y)
  for (int r = row_off[i]; r < row_off[i + 1]; ++r) {  // every joint/contact row on body i
    const Row& c = rows[r];
    float C   = c.C0 + dot6(c.J, delta6(B[i], c.lin_pose)); // first-order C about x_t
    float lp  = clamp(k[c.id] * C + lam[c.id], c.lo, c.hi); // lambda+ (Eq. 13)
    float kh  = hessian_stiffness(k[c.id], lam[c.id], C, c.lo, c.hi); // Eq. 14
    axpy6(-lp, c.J, f);                                // f -= lambda+ * J
    syr6(kh, c.J, H);                                  // H += kh * J^T J
    add_diag6(c.G_diag_norms, fabsf(lp), H);           // diagonal geometric term
  }
  float dx[6];
  ldlt6_solve(H, f, dx);                               // 6x6 LDL^T, H stays SPD
  x_out[i] = apply_delta(B[i].x, dx);                  // p += dx[0:3]; q rotated by dx[3:6]
}
```

Line by line, in plain words:

- **One thread, one body.** `bodies` lists the body ids in this color. No two bodies of a color share a constraint, so they can all run at once (see [[Parallel Graph Coloring, MIS and Matching on GPUs]]).
- **Inertia first.** `inertia_term` puts $\mathbf{M}_i/h^2$ on the Hessian and the pull toward the inertial target $\mathbf{y}_i$ into the right-hand side, the same as VBD's $m/h^2$ but 6x6.
- **One row per constraint direction.** A contact point is three rows (normal and two tangents) in a contact frame; a ball joint is three rows; a fixed joint six. Each row has a 1x6 Jacobian `J` for this body. `C` is evaluated from the stored value at the step start plus the Jacobian times this body's displacement, the paper's Taylor shortcut.
- **Clamped force.** `lp` is $\lambda^+ = \text{clamp}(kC + \lambda)$: a contact normal row has limits $[0, \infty)$ so it can only push; friction rows are limited to $\pm\mu\lambda_n^+$ ([[#The Dual Pass - Multipliers, Stiffness Ramping and Friction|dual pass]]).
- **Hessian stiffness.** When the clamp is active, the row's stiffness in the Hessian is rescaled (Eq. 14) so the Hessian matches the force that is actually applied.
- **Rank-1 updates.** `syr6` adds $k\,\mathbf{J}^\top\mathbf{J}$ to the 21 stored entries of the symmetric 6x6. This is where nearly all of the arithmetic is.
- **Geometric term, diagonalized.** Rotational constraints have a second-derivative term $\lambda\,\partial^2 C/\partial\mathbf{x}^2$ that can make the Hessian indefinite. AVBD replaces it by a diagonal matrix of its column norms (see below), so the 6x6 stays positive definite and `ldlt6_solve` never fails.
- **Write elsewhere.** Results go to `x_out`, then a copy pass. As in VBD, the double buffer makes the rare same-color conflict a Jacobi-style exchange instead of a race.

Register footprint: 21 + 6 floats of accumulator plus the pose, about the same as VBD's 3x3 per vertex times three. A thread-per-body kernel has no cross-thread reduction but serializes over a body's rows; a body with 24 contact rows times three directions loops 72 times. A group of threads per body with a shuffle reduction, as VBD does per vertex, is the other option ([[Colored Gauss-Seidel in GPU Physics Solvers#The Per-Color Kernel - One Small Group per Vertex|VBD's kernel]]).

### The Dual Pass - Multipliers, Stiffness Ramping and Friction

*After each sweep, every constraint updates its own multiplier and stiffness, independently of all others. This pass needs no coloring: it is one launch over all constraints.*

The update for a constraint with force limits ([Giles et al.](https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf), Eq. 12 to 16):

$$
\lambda_j \leftarrow \text{clamp}\!\left(k_j C_j + \lambda_j,\ \lambda_{\min},\ \lambda_{\max}\right), \qquad
k_j \leftarrow \min\!\left(k_j^{*},\ k_j + \beta\,|C_j|\right) \ \text{only if } \lambda_{\min} < \lambda_j < \lambda_{\max}
$$

*In words: add the remaining error times stiffness to the multiplier and keep it within the allowed force range; if the constraint is active and not at a limit, stiffen it in proportion to how wrong it still is, up to its true stiffness.*

```cuda
// One thread per constraint row; no coloring needed.
__global__ void avbd_dual(int m, const Row* rows, const Pose* x,
                          float* lam, float* k, float beta) {
  int r = blockIdx.x * blockDim.x + threadIdx.x;
  if (r >= m) return;
  float C  = eval_C(rows[r], x);                        // error at the new positions
  float lo = rows[r].lo, hi = rows[r].hi;
  if (rows[r].is_friction)                              // cone from the normal row
    { hi = rows[r].mu * lam[rows[r].normal]; lo = -hi; }
  float l  = k[r] * C + lam[r];
  lam[r]   = fminf(fmaxf(l, lo), hi);
  if (l > lo && l < hi)                                 // not clamped: ramp stiffness
    k[r] = fminf(rows[r].k_true, k[r] + beta * fabsf(C));
}
```

- **Independent rows.** Each thread reads two body poses and writes its own row's $\lambda$ and $k$; nothing else writes them, so the pass has no conflicts and no colors.
- **Friction reads its normal.** A tangent row's limit is $\mu$ times the normal row's newest $\lambda$. In this sketch the normal row may update in the same launch, so friction sees either the old or the new normal force; doing normals before tangents, or all three rows of a contact in one thread, removes that race (this note's observation; the paper treats the contact as one 3D constraint, $C = [\hat t\ \hat b\ \hat n]^\top(\mathbf{r}_a - \mathbf{r}_b)$).
- **Contacts can only push.** Normal rows use $\lambda_{\min} = 0$, $\lambda_{\max} = \infty$. Friction uses static $\mu_s$ if last frame stayed inside the cone and dynamic $\mu_d$ once it had to clamp. The paper's examples build the friction Hessian without the clamp rescaling.
- **Hard versus soft.** Hard constraints have $k^* = \infty$ and ramp freely (bounded only by "large (but finite)" caps); soft forces with a real stiffness $k^*$ ramp up to it, which keeps early iterations from facing the full stiffness ratio. That is what let AVBD match a 10,000:1 spring chain in 5 iterations where VBD needed 30 or more substeps (Fig. 2).
- **β is forgiving.** The paper used $\beta = 10$ and reports similar results for any $\beta \in [1, 1000]$; $\beta = 0$ (no ramp) still converges, more slowly. $\beta$ has units of stiffness per unit of constraint error, so the right number depends on the scene's length and mass units (this note's observation), which may explain why Newton 1.0 defaulted `rigid_avbd_beta` to $10^5$.

### Keeping the 6x6 System Positive Definite

The Hessian of one constraint row is ([Giles et al.](https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf), Eq. 17)

$$
\mathbf{H}_{ij} = k_j \left(\frac{\partial C_j}{\partial \mathbf{x}_i}\right)^{\!\top}\!\frac{\partial C_j}{\partial \mathbf{x}_i} + \mathbf{G}_{ij}, \qquad \mathbf{G}_{ij} = \lambda_j^{+}\,\frac{\partial^2 C_j}{\partial \mathbf{x}_i^2}
$$

*In words: the first part is always positive semi-definite; the second, from how the constraint's direction turns as the body rotates, can be negative.* AVBD replaces $\mathbf{G}$ by $\tilde{\mathbf{G}} = \text{diag}(g)$ with $g_c$ the norm of column $c$, crediting Andrews et al. (2017). A diagonal with non-negative entries keeps $\mathbf{H}$ positive definite once inertia is added, so an LDLᵀ solve always succeeds. This is the main practical difference from VBD, which skips a vertex whose 3x3 Hessian is near-singular; AVBD never needs to skip. The authors tried switching to the full Newton Hessian when $|\det \mathbf{G}|$ is small and saw "minor vibrations", so they did not use it.

### Error Correction and Warm Starting

*Two small changes keep stacks quiet: correct only most of last step's error, and start each step from most of last step's multipliers and stiffness.*

- **Partial correction.** AVBD solves for $C_j(\mathbf{x}) = C_j^{*}(\mathbf{x}) - \alpha\,C_j^{*}(\mathbf{x}_t)$ with $\alpha = 0.95$: error already present at the step start is fixed 95% at a time, which "spreads correction over several frames" instead of launching overlapping boxes apart. $\alpha = 1$ removes all old error at once and needs a separate post-stabilization solve to avoid adding energy; $\alpha = 0$ gave explosive correction in their parameter sweep.
- **Warm start.** $k_j^{(0)} = \max(\gamma k_j^{t}, k_{\text{start}})$ and $\lambda_j^{(0)} = \alpha\gamma\lambda_j^{t}$ with $\gamma = 0.99$. A resting contact starts each step with $0.95 \times 0.99 \approx 94\%$ of last step's force, and the first dual updates restore the rest (this note's arithmetic). With warm starting, the stiffness-ratio test reached the reference in a single iteration; $\gamma = 0$ "fails to accumulate tension".
- **Why λ is scaled by α too.** Force used to correct old error should not carry into the next step, or the system gains energy over time.

Warm starting needs per-contact identity across steps: the narrow phase must match this step's contact points to last step's so it can carry $\lambda$ and $k$, the same persistent-manifold machinery that sequential-impulse engines use for accumulated impulses ([Catto 2006](https://box2d.org/files/ErinCatto_SequentialImpulses_GDC2006.pdf); see [[GPU Rigid-Body Contact Manifolds and Persistence]]). In Newton 1.2 this is opt-in: `SolverVBD`'s `rigid_contact_history` defaults to `False` and needs `CollisionPipeline(contact_matching="latest")` to restore $\lambda$, $k$ and sticky anchors ([1.2 docs](https://newton-physics.github.io/newton/1.2.0/api/_generated/newton.solvers.SolverVBD.html)).

### Coloring a Contact Graph Every Step

*Bodies in a pile touch different neighbors every step, so AVBD recolors every step, including contacts, with an incremental greedy coloring that starts from last step's colors.*

- **What is colored.** Bodies, with an edge for every joint, force and collision ([Giles et al.](https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf)). Unlike cloth, where VBD keeps material-only colors and tolerates the rare same-color collision, a pile's coupling is mostly contacts, so ignoring them would make most of the sweep Jacobi ([[Colored Gauss-Seidel in GPU Physics Solvers#Collisions and a Changing Graph - Four Policies|four policies]]).
- **How.** "Incremental greedy coloring once per time step", run Jacobi-style in parallel, which "typically converges after a few iterations". The three-avbd port uses Jones-Plassmann coloring on a CSR adjacency instead ([wiki](https://github.com/sbobyn/three-avbd/wiki)); both are standard [[Parallel Graph Coloring, MIS and Matching on GPUs|GPU colorings]], and the incremental version is the local-repair problem of [[Incremental Recoloring for Changing Scatter Patterns]].
- **Order.** Randomizing the color order each step helped some hard cases in the authors' tests, but no reported result used it.
- **Consequence.** Colors depend on contact history, so the Gauss-Seidel order, and with it the floating-point result, depends on history too (see [[Canonical vs History-Dependent Schedules for Restart Reproducibility]]). three-avbd reports steps that are "deterministic on a given device" and a seeded GPU step matching its CPU reference to $3 \times 10^{-6}$.

The paper does not report how many colors its piles needed. Newton exposes the colors as `body_color_groups`, built by `ModelBuilder.color()` for particles and bodies together ([1.2 docs](https://newton-physics.github.io/newton/1.2.0/api/_generated/newton.solvers.SolverVBD.html)).

### Worked Example - Where the Time Goes in a 110,000-Body Pile

*A rough roofline estimate says the AVBD solver is bound by memory traffic and latency, not arithmetic: the 6x6 solves are almost free next to gathering contact data. The contact counts and record sizes are this note's assumptions; the timings and GPU figures are from the sources.*

Assumptions (this note's): each box in the pile touches about 6 neighbors with 4 contact points each, so 24 points per body; a contact point record (two anchor points, a 3x3 contact frame, three $\lambda$, three $k$, three stored errors) is about 108 bytes. RTX 4090: 1,008 GB/s memory bandwidth, 82.6 TFLOPS FP32, 72 MB L2 ([Ada whitepaper](https://images.nvidia.com/aem-dam/Solutions/geforce/ada/nvidia-ada-gpu-architecture.pdf)).

$$
\text{primal bytes per body} \approx 24 \times 108 + 6 \times 28 + 100 \approx 2.9\ \text{KB}, \qquad
110{,}000 \times 2.9\ \text{KB} \approx 320\ \text{MB}
$$

$$
\text{dual bytes} \approx \frac{110{,}000 \times 24}{2} \times (108 + 2 \times 28 + 24) \approx 250\ \text{MB}
$$

*In words: one primal sweep streams about 320 MB (each body reads all its contact points and its neighbors' poses), and one dual pass about 250 MB (each contact point, shared by two bodies, is read once with both poses and written back).* Per iteration that is about 570 MB, or

$$
\frac{570\ \text{MB}}{1{,}008\ \text{GB/s}} \approx 0.57\ \text{ms}, \qquad 4 \text{ iterations} \approx 2.3\ \text{ms}
$$

against the paper's 3.5 ms solver time for this scene. The working set is four times the 72 MB L2, so little of it stays cached between passes. Arithmetic, by contrast: three rows per point, each a symmetric rank-1 update of 21 entries (about 42 FLOPs) plus the force, gives roughly $24 \times 3 \times 55 \approx 4{,}000$ FLOPs per body, and the 6x6 LDLᵀ solve adds about 150:

$$
\text{intensity} \approx \frac{4{,}150\ \text{FLOP}}{2{,}900\ \text{B}} \approx 1.4\ \text{FLOP/B} \ \ll\ \frac{82.6\ \text{TFLOP/s}}{1.008\ \text{TB/s}} \approx 82\ \text{FLOP/B}
$$

*In words: the kernel does about 60 times too little arithmetic per byte to be compute-bound* ([[Roofline Model and Arithmetic Intensity]]). The remaining gap between 2.3 and 3.5 ms is plausible for irregular gathers, launches per color and the copy passes. Two lessons follow: compact contact records and body-sorted storage (so a body's rows are contiguous) matter more than a faster 6x6 solver; and fewer iterations, which is what AVBD buys over VBD (4 versus 15 here), cut time almost linearly, as the paper notes cost "scales linearly with iterations/substeps".

```mermaid
xychart-beta
    title "Solver time per frame, RTX 4090 (ms, excluding collision detection)"
    x-axis ["SI 110k", "XPBD 110k", "VBD 110k", "AVBD 110k", "SI 510k", "VBD 510k", "AVBD 510k"]
    y-axis "ms" 0 --> 80
    bar [14.1, 19.5, 10.8, 3.5, 78.4, 26.5, 10.3]
```

XPBD's 524.7 ms on the 510,000-body pile is left off the chart's scale. Iterations per method: 110,000 bodies, sequential impulse 15, XPBD 6 substeps, VBD 15, AVBD 4; 510,000 bodies, sequential impulse 27, XPBD 26 substeps (it still collapsed after several seconds), VBD 8, AVBD 3 ([Giles et al.](https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf), Table 1). The paper's Figure 3 caption and the Real-Time Live abstract say 4 AVBD iterations for the 510,000 pile while Table 1 says 3; neither source explains the difference.

## ***Where It Is Now***
---
*As of December 2026, AVBD is the rigid-body half of Newton's VBD solver and the basis of several open WebGPU engines. Newton moved within the year from soft, ramped penalties to hard augmented-Lagrangian contacts and joints by default.*

- **Newton 1.0 (GA at GTC, March 2026, [NVIDIA blog](https://developer.nvidia.com/blog/newton-adds-contact-rich-manipulation-and-locomotion-capabilities-for-industrial-robotics)).** `SolverVBD` used AVBD for rigid bodies with BALL, FIXED, FREE and CABLE joints (no PRISMATIC, REVOLUTE, DISTANCE or D6), `rigid_avbd_beta = 1.0e5`, `rigid_avbd_gamma = 0.99`, and per-type `k_start` seeds; rigid joints and contacts used adaptive penalties, not hard constraints ([1.0 docs](https://newton-physics.github.io/newton/1.0.0/api/_generated/newton.solvers.SolverVBD.html)).
- **Newton 1.2 (docs read Dec 2026).** Body-body contacts default to hard mode (`rigid_contact_hard=True`) and non-cable structural joints to hard mode, with per-slot override; penalty stiffness is "fixed by default (`rigid_avbd_beta=0`)" unless ramping is turned on; `rigid_avbd_alpha = 0.95`, `rigid_avbd_gamma = 0.999`; joints now include REVOLUTE, PRISMATIC and D6 with limits and drives, while DISTANCE joints, armature, joint friction, effort and velocity limits, and equality and mimic constraints are unsupported. Contact buffers are fixed-size (64 body-body and 256 body-particle contacts per body by default), and undersizing them can cause "contact overflow" ([1.2 docs](https://newton-physics.github.io/newton/1.2.0/api/_generated/newton.solvers.SolverVBD.html); [solver table](https://newton-physics.github.io/newton/1.2.0/api/newton_solvers.html)). Joint and limit damping are dimensionless Rayleigh coefficients ($D = k_d \times k_e$), so the general default `limit_kd = 10` over-damps under VBD.
- **Isaac Lab on Newton.** Its VBD guide (Dec 18, 2026) describes "compliant ALM with finite stiffness" for rigid joints and contacts, structural joint stiffness defaults of $10^5$, and raising `rigid_body_contact_buffer_size` to 256 for cables; it says its config leaves `rigid_avbd_alpha` unset so Newton uses 0.0, which differs from the 0.95 default on Newton's own page ([Isaac Lab guide](https://isaac-sim.github.io/IsaacLab/develop/source/how-to/solver_tuning_vbd.html)). This run did not resolve which default a given Isaac Lab release actually runs with.
- **WebGPU ports.** three-avbd (TypeScript, Three.js, WGSL) runs "the whole step ... on the GPU, following the paper's Algorithm 1" with hashed-grid broad phase, up to eight contacts per pair, 6x6 LDLᵀ per body and indirect dispatch "so the CPU never reads a count back"; on an Apple M4 Max in Chrome it reports 10.4 ms for the 110k brick ring (4 iterations), 6.4 ms for 34k bodies and 71k joints (10 iterations) and 25.5 ms for 506k bricks (3 iterations), which it notes is not like-for-like with the paper's RTX 4090 ([wiki](https://github.com/sbobyn/three-avbd/wiki)). webphysics uses an LBVH broad phase and greedy coloring but solves colors in place rather than double-buffered, and calls itself "an initial proof of concept" ([repo](https://github.com/jure/webphysics)).
- **Mixed scenes.** The paper's largest mixed example ran 35,000 rigid bodies, 72,000 joints and 10,000-vertex cloth at 16 ms per frame including collision detection with 10 iterations; Newton supports two-way body-particle contact and a one-way mode where rigid bodies come from an external solver.

## ***Trade-offs & Open Problems***
---
*AVBD trades a few extra passes per iteration for far fewer iterations. Its limits are the ones every local solver shares: forces cross a large mechanism only as fast as iterations allow, and collision detection can cost as much as the solve.*

| Choice | Gains | Costs |
|---|---|---|
| Primal per-body solve (vs per-constraint) | Handles mass ratios inside one block; work scales with bodies | 6x6 assembly over all contact rows; needs coloring |
| Augmented Lagrangian (vs penalty) | Zero error with finite stiffness; no stretch under load | Extra dual pass per iteration; per-constraint state to store and warm-start |
| Stiffness ramp $\beta$ | Early iterations see small stiffness ratios | Unit-dependent parameter; ramp only when unclamped |
| Diagonal geometric term | Always SPD, never skips a body | Quasi-Newton: slower than exact Newton near convergence |
| $\alpha < 1$ | Quiet stacks, no explosive separation | Old penetration takes several frames to clear |
| Recolor every step | True Gauss-Seidel order with contacts | Coloring time each step; history-dependent order |
| Double-buffered write | Safe same-color conflicts | An extra copy pass per color |

Open problems:

- **Propagation across big mechanisms.** The authors state that force propagation "across constraints is limited by the number of iterations" and suggest combining AVBD with a global solver; a multigrid or global correction on top of colored sweeps is unpublished as far as this run found ([[Algebraic Multigrid on GPUs]], [[Krylov Solvers on GPUs]]).
- **Energy.** Backward Euler dissipates energy at large steps (BDF2 is named as future work), while position correction can inject it; post-stabilization removes the injection at the cost of a second solve.
- **Collision detection.** Collision detection took about 6.3 ms of the 9.8 ms frame for the 110,000-body pile, more than the solver. The authors note that GPU APIs only expose ray queries against acceleration structures, and they want box or closest-triangle queries ([[GPU Contact Detection for Cloth and Soft Bodies]]).
- **Coloring cost and balance.** Neither the paper nor the ports report color counts or coloring time for piles; whether balanced or lane-capped colorings help at these sizes is unmeasured ([[GPU-Parallel Equitable and Balanced Coloring]], [[Lane-Capped Coloring and Round Packing]]).
- **Parameter units.** $\beta$ ranges from 10 (paper) through $10^5$ (Newton 1.0) to 0 (Newton 1.2 default); a unit-free form of the ramp would make defaults portable.
- **Reproducibility.** Per-step greedy recoloring and in-place variants make results depend on contact history and launch order ([[Deterministic and Batch-Invariant Kernels]]).

## ***Resources***
---
*The AVBD paper is the primary source; the Newton docs show what ships; the method-of-multipliers survey and Catto's posts give the background on both sides.*

- [Giles, Diaz & Yuksel, Augmented Vertex Block Descent (SIGGRAPH 2025)](https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf): formulation, parameters, timings.
- [AVBD project page](https://graphics.cs.utah.edu/research/projects/avbd/): video, web demos, code links.
- [Crazy Fast Physics! (SIGGRAPH 2025 Real-Time Live abstract)](https://graphics.cs.utah.edu/research/projects/avbd/Augmented_VBD-SIGGRAPH25_RTL.pdf): demo scenes and the fixed parameter set.
- [AVBD 2D reference demo](https://github.com/savant117/avbd-demo2d) and [3D reference demo](https://github.com/savant117/avbd-demo3d): MIT-licensed C++, written for clarity.
- [Chen, Diaz & Yuksel, Vertex Block Descent (SIGGRAPH 2024)](https://arxiv.org/pdf/2403.06321): the primal sweep AVBD builds on.
- [Bertsekas, Multiplier Methods: A Survey (1976)](https://www.mit.edu/~dimitrib/Multiplier_Methods_Paper.pdf): the method of multipliers and finite penalties.
- [Catto, Fast and Simple Physics using Sequential Impulses (GDC 2006)](https://box2d.org/files/ErinCatto_SequentialImpulses_GDC2006.pdf): the dual-side baseline.
- [Catto, Solver2D (2024)](https://box2d.org/posts/2024/02/solver2d/): eight Gauss-Seidel variants and XPBD compared.
- [Müller et al., Detailed Rigid Body Simulation with XPBD (SCA 2020)](https://matthias-research.github.io/pages/publications/PBDBodies.pdf): the substepping alternative.
- [Newton SolverVBD 1.0 docs](https://newton-physics.github.io/newton/1.0.0/api/_generated/newton.solvers.SolverVBD.html), [1.2 docs](https://newton-physics.github.io/newton/1.2.0/api/_generated/newton.solvers.SolverVBD.html) and [solver feature table](https://newton-physics.github.io/newton/1.2.0/api/newton_solvers.html).
- [Isaac Lab VBD solver tuning guide](https://isaac-sim.github.io/IsaacLab/develop/source/how-to/solver_tuning_vbd.html): practical knobs on Newton.
- [three-avbd](https://github.com/sbobyn/three-avbd/wiki) and [webphysics](https://github.com/jure/webphysics): WebGPU implementations.
- [NVIDIA Ada GPU architecture whitepaper](https://images.nvidia.com/aem-dam/Solutions/geforce/ada/nvidia-ada-gpu-architecture.pdf): RTX 4090 bandwidth, FP32 rate and L2.

## ***Related Notes***
---
*The colored Gauss-Seidel note covers the sweep AVBD runs; the coloring notes produce its colors; the small-matrix and roofline notes explain the per-body cost.*

- [[Colored Gauss-Seidel in GPU Physics Solvers]] — VBD, the colored sweep, and how contacts change the graph.
- [[Parallel Graph Coloring, MIS and Matching on GPUs]] — Greedy and Jones-Plassmann colorings used per step.
- [[Incremental Recoloring for Changing Scatter Patterns]] — Repairing colors as contacts appear and vanish.
- [[Lane-Capped Coloring and Round Packing]] — Balancing color sizes.
- [[Batched Small-Matrix Linear Algebra]] — 6x6 LDLᵀ solves in registers.
- [[Roofline Model and Arithmetic Intensity]] — Why the solve is bandwidth-bound.
- [[Parallel Reduction and Scan]] — Summing per-row contributions if a body gets a thread group.
- [[Warp Divergence and Warp-Level Primitives]] — Uneven contact counts per body within a warp.
- [[Sparse Linear Algebra on GPUs]] — The global-solve alternative.
- [[Krylov Solvers on GPUs]] — Global corrections that local sweeps lack.
- [[Algebraic Multigrid on GPUs]] — Multilevel ideas for long-range propagation.
- [[CUDA Graphs]] — Capturing the per-color and dual launches of a step.
- [[Kernel Launch Internals and Launch Overhead]] — Cost of two launches per color per iteration.
- [[Deterministic and Batch-Invariant Kernels]] — Fixed update order for reproducible runs.
- [[Canonical vs History-Dependent Schedules for Restart Reproducibility]] — Planned: saving per-step colorings at checkpoints.
- [[GPU-Parallel Equitable and Balanced Coloring]] — Planned: balanced recoloring on the device.
- [[GPU Contact Detection for Cloth and Soft Bodies]] — Planned: broad and narrow phase on the GPU.
- [[Jacobi Solvers That Converge Like Gauss-Seidel]] — Planned: dropping the colors altogether.
- [[GPU Rigid-Body Contact Manifolds and Persistence]] — Matching contact points across steps so λ and k can be warm-started.
- [[TOI Locking and Barrier-Free Penetration-Free Solvers]] — Augmented Lagrangian contact for deformables, with a CCD-guarded safe state.
