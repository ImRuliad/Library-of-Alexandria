---
tags:
  - gpu-programming
  - libraries
  - physics-simulation
  - gauss-seidel
  - graph-coloring
  - vertex-block-descent
  - cloth
  - soft-bodies
  - rigid-bodies
aliases:
  - Vertex Block Descent on GPUs
  - Multicolor Gauss-Seidel for Simulation
  - VBD
  - Parallel Gauss-Seidel in Physics Engines
status: complete
sources:
  - https://arxiv.org/pdf/2403.06321
  - https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf
  - https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf
  - https://arxiv.org/pdf/2506.06494
  - https://graphics.cs.uh.edu/wp-content/papers/2026/2026-HPG-PAA-PhysicalSim.pdf
  - https://arxiv.org/html/2511.23131v1
  - https://zhai-xiao.github.io/assets/publication/2025_graph_coloring.pdf
  - https://profs.etsmtl.ca/sandrews/publication/xpbd_mig2022
  - https://iris.uniroma1.it/handle/11573/936714
  - https://box2d.org/posts/2024/08/simd-matters/
  - https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/constraint_graph.c
  - https://newton-physics.github.io/newton/api/_generated/newton.solvers.SolverVBD.html
  - https://newton-physics.github.io/newton/1.2.0/api/_generated/newton.solvers.SolverVBD.html
  - https://newton-physics.github.io/newton/1.0.0/api/_generated/newton.solvers.SolverVBD.html
  - https://newton-physics.github.io/newton/latest/api/_generated/newton.solvers.SolverVBD.html
  - https://newton-physics.github.io/newton/api/_generated/newton.sim.color_graph.html
  - https://newton-physics.github.io/newton/generated/core/newton.ModelBuilder.html
  - https://nvidia.github.io/warp/api_reference/_generated/warp.utils.GraphColoringAlgorithm.html
  - https://github.com/NVIDIA/warp/issues/1964
  - https://developer.nvidia.com/blog/newton-adds-contact-rich-manipulation-and-locomotion-capabilities-for-industrial-robotics
  - https://www.linuxfoundation.org/press/linux-foundation-announces-contribution-of-newton-by-disney-research-google-deepmind-and-nvidia-to-accelerate-open-robot-learning
  - https://ntrs.nasa.gov/api/citations/19850026209/downloads/19850026209.pdf
  - https://www.cs.cornell.edu/%7Ebindel/class/cs6210-f12/notes/lec33.pdf
  - https://images.nvidia.com/aem-dam/Solutions/geforce/ada/nvidia-ada-gpu-architecture.pdf
created: 2026-12-19
updated: 2026-12-20
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Jacobi, Colored Gauss-Seidel and Sequential Gauss-Seidel|Jacobi, Colored Gauss-Seidel and Sequential Gauss-Seidel]]
    - [[#What Gets Colored - Elements, Constraints, Vertices or Bodies|What Gets Colored: Elements, Constraints, Vertices or Bodies]]
    - [[#Lower Bounds on the Number of Colors|Lower Bounds on the Number of Colors]]
    - [[#Worked Example - How Full Is One Color Pass|Worked Example: How Full Is One Color Pass]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#One VBD Step|One VBD Step]]
    - [[#The Per-Color Kernel - One Small Group per Vertex|The Per-Color Kernel: One Small Group per Vertex]]
    - [[#Collisions and a Changing Graph - Four Policies|Collisions and a Changing Graph: Four Policies]]
    - [[#Color Balance per Pass|Color Balance per Pass]]
    - [[#Convergence and the Number of Colors|Convergence and the Number of Colors]]
    - [[#Chebyshev Acceleration - Worked Numbers|Chebyshev Acceleration: Worked Numbers]]
    - [[#Launch Count and CUDA Graphs|Launch Count and CUDA Graphs]]
    - [[#Skipping the Colors - Jacobi That Converges Like Gauss-Seidel|Skipping the Colors: Jacobi That Converges Like Gauss-Seidel]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Gauss-Seidel updates one unknown at a time using its neighbors' newest values, which a GPU cannot do directly. Physics solvers color the coupling graph so that each color is a batch of independent updates, then run one parallel pass per color; what gets colored, how collisions change the graph, and how even the colors are decide how well this works.*

- **The trick.** Two unknowns can be updated at the same time if no force, element or constraint couples them. Color the graph of those couplings, and a Gauss-Seidel sweep becomes $C$ parallel passes, one per color ([[Parallel Graph Coloring, MIS and Matching on GPUs]]).
- **What you color matters more than how.** Position-based dynamics (XPBD) traditionally colors *constraints*: a tetrahedral mesh then needs 60 or more colors. Vertex Block Descent (VBD) colors *vertices*: the same kind of mesh needs about 8 to 13. On a 3,891-vertex tet mesh, VBD reported 8 vertex colors against 76 element colors ([Chen et al. 2024](https://arxiv.org/pdf/2403.06321); [Yang et al. 2026](https://graphics.cs.uh.edu/wp-content/papers/2026/2026-HPG-PAA-PhysicalSim.pdf)).
- **Collisions add edges every step.** VBD keeps its precomputed colors and lets the rare same-color colliding pairs update Jacobi-style; Augmented VBD (AVBD) recolors incrementally every step with contacts included; Box2D v3 keeps persistent greedy colors plus an overflow bucket ([AVBD](https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf); [Box2D](https://box2d.org/posts/2024/08/simd-matters/)).
- **Each color is a whole launch, so balance matters.** Newton's default coloring (maximum cardinality search, then balancing until the largest color is at most 1.1x the smallest) exists so that no pass is a sliver ([Newton docs](https://newton-physics.github.io/newton/api/_generated/newton.sim.color_graph.html)). See [[Lane-Capped Coloring and Round Packing#Global Colors - Balance Instead of a Cap|global colors]] for the theory.
- **Where it is now (Dec 2026).** VBD plus AVBD ships in Newton 1.0 (GA at GTC, March 2026) for cables, cloth, volumetric deformables and rigid bodies; the research frontier is either making colored Gauss-Seidel converge faster (Chebyshev, Anderson acceleration, offset contact) or dropping the colors altogether (JGS2).

## ***The Problem***
---
*Gauss-Seidel is the workhorse of real-time physics because it converges fast per iteration and needs no global matrix. But each update reads values written by the update before it, and a GPU wants tens of thousands of independent updates at once.*

- **Implicit physics is an optimization.** An implicit Euler step for cloth, soft bodies or stacked rigid bodies minimizes inertia plus elastic and contact energy over all positions. Solving that globally (Newton's method with a sparse factorization) is accurate but slow and hard to parallelize; JGS2 reports about 150 seconds per Newton iteration just for the Cholesky factorization of one Armadillo scene ([Lan et al. 2025](https://arxiv.org/pdf/2506.06494)).
- **Local solvers trade accuracy for parallelism.** Position-based dynamics, projective dynamics and VBD instead solve many tiny local problems (one constraint, one element, one vertex) and sweep over them repeatedly. A *Jacobi* sweep updates everything from the old values, so it is fully parallel. A *Gauss-Seidel* sweep uses each new value immediately, so information travels further per sweep. On the model Poisson problem, one Gauss-Seidel iteration cuts the error as much as two Jacobi iterations, because $\rho(R_{GS}) = \rho(R_J)^2$ ([Bindel, Cornell CS6210 notes](https://www.cs.cornell.edu/%7Ebindel/class/cs6210-f12/notes/lec33.pdf)). VBD says the same for elastodynamics: Jacobi iterations "typically converge substantially slower than Gauss-Seidel iterations" ([Chen et al.](https://arxiv.org/pdf/2403.06321)).
- **Coloring buys parallel Gauss-Seidel, at a price.** With $C$ colors, a sweep is $C$ dependent passes. Each pass is a kernel launch (or a grid-wide barrier), each pass only has the work of one color to fill the GPU, and every new collision can join two unknowns that were in the same color.
- **The three questions this note answers.** What should be colored so that $C$ is small? What happens when contacts change the graph every step? How do the number and sizes of colors change speed and convergence?

## ***Foundations***
---
*A color is a set of unknowns with no coupling between them, so they can all be updated at once from the same snapshot. Everything else (the count, the sizes, the convergence) follows from which graph you color.*

### Jacobi, Colored Gauss-Seidel and Sequential Gauss-Seidel

| Scheme | Reads | Parallel width | Information moved per iteration | Typical GPU use |
|---|---|---|---|---|
| Jacobi | Only last iteration's values | Every unknown at once, one launch | One coupling hop | PBD with averaging and over-relaxation; JGS2 |
| Colored Gauss-Seidel | Newest values of other colors, old values of its own | One color at a time, $C$ launches | Up to $C$ hops along color-increasing paths | VBD, AVBD, colored XPBD, Box2D v3 (SIMD), Vivace |
| Sequential Gauss-Seidel | Newest value of everything | One unknown at a time | Up to the whole mesh in one sweep | CPU solvers, sequential impulse |

In a colored sweep, an unknown of color 3 sees the already-updated values of its color-1 and color-2 neighbors and the old values of its color-4-and-up neighbors. It is still Gauss-Seidel, just in a particular order: *color order*.

### What Gets Colored - Elements, Constraints, Vertices or Bodies

The unit of the local solve decides which graph is colored, and that graph decides the color count.

| Local solve | Graph that is colored | Two items conflict when | Color count seen | Source |
|---|---|---|---|---|
| One constraint or element (XPBD, Vivace) | The *dual* graph of elements | They share a vertex | 60+ for tet meshes; 167 to 182 for Vivace's colorings of three cut meshes | [Yang et al. 2026](https://graphics.cs.uh.edu/wp-content/papers/2026/2026-HPG-PAA-PhysicalSim.pdf); [Yu et al. 2025](https://zhai-xiao.github.io/assets/publication/2025_graph_coloring.pdf) |
| A cluster of constraints (block XPBD) | The graph of clusters | Clusters share a vertex | 24 to 33 for the same three meshes with clustering plus SCGC | [Yu et al. 2025](https://zhai-xiao.github.io/assets/publication/2025_graph_coloring.pdf); [Ton-That et al. 2023](https://profs.etsmtl.ca/sandrews/publication/xpbd_mig2022) |
| One vertex, 3 unknowns (VBD) | The mesh's vertex graph | Some force element uses both | 8 for a 3,891-vertex tet mesh, 3 for 2D cloth, 6 to 13 in practice | [Chen et al. 2024](https://arxiv.org/pdf/2403.06321); [Yang et al. 2026](https://graphics.cs.uh.edu/wp-content/papers/2026/2026-HPG-PAA-PhysicalSim.pdf) |
| One rigid body, 6 unknowns (AVBD) | The body graph | A joint, force or contact links them | Not reported; greedy coloring "typically converges after a few iterations" | [Giles et al. 2025](https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf) |
| One contact or joint (Box2D v3) | The constraint graph | They share a non-static body | 8 for a 5,050-body pyramid | [Catto 2024](https://box2d.org/posts/2024/08/simd-matters/) |

The VBD condition, quoted: vertices are colored so that "no force element uses multiple vertices of the same color" ([Chen et al.](https://arxiv.org/pdf/2403.06321)). Box2D's refinement is that static bodies never count, because the solver never writes them: "No static contacts in color 0" ([Box2D source](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/constraint_graph.c)).

### Lower Bounds on the Number of Colors

*Each kind of graph has an obvious floor, and the floors explain the 10x gap between element and vertex coloring.*

- **Element coloring.** All elements around one vertex share that vertex, so they all conflict with each other: they form a clique. The color count is at least the largest number of elements meeting at any vertex. Ton-That, Kry and Andrews put it as: minimal graph coloring "is bounded from below by the maximum valence of the finite element mesh" ([2023](https://profs.etsmtl.ca/sandrews/publication/xpbd_mig2022)). Tetrahedral meshes have vertices touched by dozens of tets, which is why element colorings land at 60 to 76.
- **Vertex coloring.** The vertices of one element all conflict with each other, so the floor is the element's vertex count: 4 for a tetrahedron, 3 for a triangle (this note's derivation). That is why 2D cloth needed 3 colors in VBD's example and tet meshes need 8 to 13: the floor is small and greedy colorings land a few colors above it. Bending forces that use the four vertices of two adjacent triangles raise the floor to 4, which is why Newton's `color()` has an `include_bending` switch ([ModelBuilder docs](https://newton-physics.github.io/newton/generated/core/newton.ModelBuilder.html)).
- **Clustering moves between the two.** Grouping constraints into clusters shrinks the dual graph's valence, which is how block XPBD gets from about 170 colors to about 30 ([Yu et al. 2025](https://zhai-xiao.github.io/assets/publication/2025_graph_coloring.pdf)). VBD's vertex is the extreme case: each "cluster" is every element around one vertex.

### Worked Example - How Full Is One Color Pass

*Few colors also means big colors, which is what keeps a GPU busy. Small meshes still underfill the GPU even with few colors.*

Take VBD's 3,891-vertex tet mesh with 14,802 tets and 8 colors ([Chen et al.](https://arxiv.org/pdf/2403.06321)) on an RTX 4090 (128 SMs, [Ada whitepaper](https://images.nvidia.com/aem-dam/Solutions/geforce/ada/nvidia-ada-gpu-architecture.pdf); 1,536 resident threads per SM on compute capability 8.9, [[Occupancy and Latency Hiding]]):

$$
\text{vertices per color} \approx \frac{3{,}891}{8} \approx 486, \qquad
\text{threads per pass} = 486 \times 16 = 7{,}776
$$

$$
\text{fill} = \frac{7{,}776}{128 \times 1{,}536} = \frac{7{,}776}{196{,}608} \approx 4\%
$$

*In words: one color pass of a small mesh uses about 4% of the thread slots on the GPU.* The 16 threads per vertex come from the paper's block size; they also match the mesh, since each tet touches 4 vertices, so a vertex is in about $4 \times 14{,}802 / 3{,}891 \approx 15.2$ tets on average (this note's arithmetic).

With element coloring the same mesh would give $14{,}802 / 76 \approx 195$ elements per pass, even fewer. At the other end, VBD's 216-ball scene has 48 million vertices and 9 colors: about 5.3 million vertices, or 85 million threads, per pass, hundreds of full waves of the GPU. Small scenes are launch-bound and underfilled; big scenes are throughput-bound and colors barely matter for fill. The practical answers for small scenes are batching many independent worlds into one pass (as robot-learning engines do) or more threads per vertex.

## ***How We Got Here***
---
*Multicolor ordering is a 1980s idea from parallel SOR. Graphics picked it up for GPU soft bodies in 2016, and VBD's 2024 switch from coloring constraints to coloring vertices made it the default in GPU physics engines.*

```mermaid
timeline
    title Colored Gauss-Seidel in simulation
    1982-1985 : Multi-color SOR for parallel computers (Adams and Ortega) : four-color 9-point orderings with the rowwise convergence rate (Adams and Jordan)
    2016 : Vivace, randomized GPU graph coloring every frame for PD and PBD
    2022-2023 : Block Neo-Hookean XPBD clusters constraints to cut colors
    2024 : Vertex Block Descent colors vertices (8 vs 76 colors) : Box2D v3 colors contacts for SIMD
    2025 : AVBD for rigid bodies and joints : Offset Geometric Contact : JGS2 drops coloring : Newton contributed to the Linux Foundation : SCGC recoloring for soft-body cutting
    2026 : Newton 1.0 GA with VBD and AVBD : Warp balancer gets an iteration bound : Periodic Anderson acceleration on top of VBD
```

- **1982 to 1985, numerical analysis.** Adams and Ortega's "A Multi-Color SOR Method for Parallel Computation" (1982) colored grid nodes so that same-color nodes update together. Adams and Jordan then showed how to pick orderings that keep the convergence rate: for the 9-point stencil a four-color ordering has "the same asymptotic rate of convergence as the rowwise ordering", though the 72 possible four-color orderings can differ ([Adams, ICASE 85-35](https://ntrs.nasa.gov/api/citations/19850026209/downloads/19850026209.pdf)). The same idea later became multicolor Gauss-Seidel smoothers and ILU on GPUs ([[Incomplete Factorization Preconditioners on GPUs]], [[Algebraic Multigrid on GPUs]], [[HPCG and HPG-MxP Optimization]]).
- **Mid-2010s, Jacobi or colors.** GPU position-based dynamics commonly runs Jacobi updates whose displacements are averaged, and "since averaging slows down the convergence of the method, the displacements are usually multiplied by an over-relaxation factor" $\omega \in [1, 2)$ ([Chaudhary, Pokhariya & Narain 2025](https://arxiv.org/html/2511.23131v1)). Fratarcangeli, Tibaldo and Pellacini's **Vivace** (SIGGRAPH Asia 2016) instead partitioned the equations "using a randomized graph coloring algorithm" at the start of each frame, running "completely on the GPU" and supporting changes in constraint topology, and reported faster convergence and better stability than the Jacobi state of the art for small time budgets ([abstract](https://iris.uniroma1.it/handle/11573/936714); the full text was not read for this note).
- **2022 to 2023, fewer colors by clustering.** Ton-That, Kry and Andrews grouped "highly dependent constraints into supernodes", which "significantly reduce[s] the number of partitions" and lets a coupled block solve converge faster ([Computers & Graphics 2023](https://profs.etsmtl.ca/sandrews/publication/xpbd_mig2022)).
- **2024, color the vertices.** Chen, Diaz and Yuksel's **Vertex Block Descent** (SIGGRAPH 2024) made each vertex the local problem, a 3x3 Newton step, so coloring vertices is enough: 8 colors instead of 76 on their tet example, and "nearly an order of magnitude performance improvement" from giving each vertex a block of threads instead of one thread ([arXiv 2403.06321](https://arxiv.org/pdf/2403.06321)). The same summer Box2D v3 shipped a graph-colored SIMD contact solver ([Catto 2024](https://box2d.org/posts/2024/08/simd-matters/)).
- **2025, rigid bodies, contact and alternatives.** **AVBD** added an augmented-Lagrangian dual step for hard constraints, joints and friction, with per-body 6x6 solves ([[Augmented Lagrangian Rigid-Body Solvers on GPUs]]; [Giles, Diaz & Yuksel](https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf)). **Offset Geometric Contact** gave VBD penetration-free contact with [[Per-Vertex Displacement Bounds Instead of Global CCD|per-vertex displacement bounds]] ([Chen et al.](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)). **JGS2** showed a Jacobi method that converges nearly like Newton without coloring ([Lan et al.](https://arxiv.org/pdf/2506.06494)). Disney Research, Google DeepMind and NVIDIA contributed the Warp-based **Newton** engine to the Linux Foundation ([press release](https://www.linuxfoundation.org/press/linux-foundation-announces-contribution-of-newton-by-disney-research-google-deepmind-and-nvidia-to-accelerate-open-robot-learning)).
- **2026, production.** Newton 1.0 went GA at GTC in March 2026 with VBD for cables, cloth and volumetric deformables ([NVIDIA blog, Mar 16 2026](https://developer.nvidia.com/blog/newton-adds-contact-rich-manipulation-and-locomotion-capabilities-for-industrial-robotics)); Warp's color balancer got a termination bound after it looped forever in Newton's VBD path ([issue 1964](https://github.com/NVIDIA/warp/issues/1964)).

## ***How It Works***
---
*A VBD step predicts positions, then runs a fixed number of colored sweeps, each sweep one pass per color, and optionally accelerates between sweeps. The details that matter on a GPU are the per-vertex reduction, what happens when contacts break the coloring, and how many launches all of this costs.*

### One VBD Step

For a time step $h$, VBD minimizes the implicit-Euler objective one vertex at a time ([Chen et al.](https://arxiv.org/pdf/2403.06321)):

$$
G_i(\mathbf{x}_i) = \frac{m_i}{2h^2}\,\lVert \mathbf{x}_i - \mathbf{y}_i \rVert^2 + \sum_{j \in \mathcal{F}_i} E_j(\mathbf{x}), \qquad \mathbf{y} = \mathbf{x}^t + h\,\mathbf{v}^t + h^2 \mathbf{a}_{\text{ext}}
$$

*In words: vertex $i$ wants to stay near where inertia would carry it ($\mathbf{y}_i$) while lowering the energy of every element $j$ that touches it ($\mathcal{F}_i$), with the other vertices held fixed.* One Newton step on this 3-variable problem is

$$
\mathbf{H}_i \, \Delta \mathbf{x}_i = \mathbf{f}_i, \qquad
\mathbf{H}_i = \frac{m_i}{h^2}\mathbf{I} + \sum_{j \in \mathcal{F}_i} \frac{\partial^2 E_j}{\partial \mathbf{x}_i^2}, \qquad
\mathbf{f}_i = -\frac{m_i}{h^2}(\mathbf{x}_i - \mathbf{y}_i) - \sum_{j \in \mathcal{F}_i} \frac{\partial E_j}{\partial \mathbf{x}_i}
$$

*In words: add up a 3x3 stiffness matrix and a 3-vector force from the vertex's elements, then solve a 3x3 system.* The paper solves it analytically, skips the vertex for that iteration if $|\det \mathbf{H}_i| \le \epsilon$, does no positive-definite projection (it calls projection "notably costly due to multiple SVD decompositions"), and drops the optional local line search, which cost about 40% more time with no measurable benefit.

```mermaid
flowchart TD
    A["Predict y = x + h v + h^2 a"] --> B["Collision detection (DCD; CCD every n iterations)"]
    B --> C{"Iteration k < K?"}
    C -- yes --> D["For color c = 1..C"]
    D --> E["Pass 1: each vertex of color c<br/>sums element forces and Hessians,<br/>solves 3x3, writes x_new"]
    E --> F["Pass 2: copy x_new to x<br/>for color c"]
    F --> G{"More colors?"}
    G -- yes --> D
    G -- no --> H["Chebyshev update of all positions"]
    H --> C
    C -- no --> I["v = (x - x_t) / h"]
```

Each color is two GPU passes: the update, which writes to an auxiliary buffer, and a copy back. The buffer is what lets colliding vertices of the same color update safely (see [[#Collisions and a Changing Graph - Four Policies|collisions]]).

### The Per-Color Kernel - One Small Group per Vertex

*A vertex touches about 15 elements, each needing a small gradient and Hessian. VBD assigns one block of 16 threads per vertex and reduces the results, which was about 10x faster than one thread per vertex.*

The paper uses "one block per vertex" in a color, threads computing that vertex's elements in parallel, partial results summed in shared memory, and "16 for all the experiments" threads per block ([Chen et al.](https://arxiv.org/pdf/2403.06321)). A CUDA sketch of the same layout, using warp shuffles instead of shared memory since 16 threads fit in half a warp (this note's variant; see [[Warp Divergence and Warp-Level Primitives]]):

```cuda
// One half-warp (16 lanes) per vertex of the current color.
__global__ void vbd_color_pass(const int* color_verts, int n_color,
                               const int* adj_off, const int* adj_elem,
                               const float3* x, const float3* y, const float* m,
                               float inv_h2, float3* x_new) {
  int g    = (blockIdx.x * blockDim.x + threadIdx.x) / 16;   // group index
  int lane = threadIdx.x & 15;                               // lane in group
  if (g >= n_color) return;
  int v = color_verts[g];                                    // vertex to update
  float f[3] = {0}, H[9] = {0};
  for (int k = adj_off[v] + lane; k < adj_off[v + 1]; k += 16)
    add_element_grad_hess(adj_elem[k], v, x, f, H);          // -dE/dx_v, d2E/dx_v2
  unsigned mask = 0xFFFFu << (threadIdx.x & 16);             // this half-warp
  for (int s = 8; s > 0; s >>= 1)                             // tree sum over 16 lanes
    for (int q = 0; q < 12; ++q) {
      float* p = q < 3 ? &f[q] : &H[q - 3];
      *p += __shfl_down_sync(mask, *p, s, 16);
    }
  if (lane == 0) {
    float a = m[v] * inv_h2;                                  // inertia m/h^2
    H[0] += a; H[4] += a; H[8] += a;
    f[0] -= a * (x[v].x - y[v].x); f[1] -= a * (x[v].y - y[v].y); f[2] -= a * (x[v].z - y[v].z);
    x_new[v] = x[v] + solve3x3_or_zero(H, f, 1e-12f);        // skip if det ~ 0
  }
}
```

Line by line, in plain words:

- **Group index and lane.** Sixteen consecutive threads form one group; each group owns one vertex of the color. `color_verts` is the list of vertex ids in this color, built once by the coloring step.
- **Element loop.** The vertex's elements are listed in a CSR-style adjacency (`adj_off`, `adj_elem`). Lane 0 takes elements 0, 16, 32 and so on, lane 1 takes 1, 17, 33, so 15 elements finish in one round with one lane idle.
- **The reduction.** Each lane holds a partial 3-vector and 3x3 matrix (12 floats). Four shuffle rounds (offsets 8, 4, 2, 1) add them into lane 0, the same tree as in [[Parallel Reduction and Scan]], with no shared memory and no barrier.
- **Inertia and solve.** Lane 0 adds $m/h^2$ to the Hessian's diagonal and the inertial pull to the force, solves the 3x3 system (Cramer's rule or a small LU; see [[Batched Small-Matrix Linear Algebra]]), and writes the new position to `x_new`, not `x`.
- **Why reading `x` is safe.** Every other vertex an element uses has a different color, so nothing this kernel reads from `x` is written during the pass. Only collisions can break that, which is why the write goes to a separate buffer and a second pass copies it back.

The kernel reads neighbor positions through irregular gathers, so it is latency- and bandwidth-bound rather than compute-bound; the per-element energy (for example Neo-Hookean) is the main arithmetic.

### Collisions and a Changing Graph - Four Policies

*Contacts couple unknowns that the precomputed coloring treated as independent. Engines either ignore the rare conflicts, recolor each step, keep persistent colors with an overflow, or recolor only near changes.*

| Policy | Who | What happens to a same-color colliding pair | Cost |
|---|---|---|---|
| Keep the colors, tolerate conflicts | VBD, Newton `SolverVBD` for particles | Both read old positions and write `x_new`: a Jacobi update for that pair, Gauss-Seidel for everyone else | Free; tiny convergence loss |
| Recolor every step with contacts | AVBD, Vivace | No conflicts; colors follow the contact graph | A coloring per step; AVBD uses incremental greedy coloring, which "typically converges after a few iterations" |
| Persistent colors with an overflow bucket | Box2D v3 | Each new contact goes to the first color where neither body is taken; if none fits, an overflow set | Bitset test per new contact; the overflow color has no bitset and is handled apart from the regular colors |
| Recolor only near topology changes | SCGC soft-body cutting | Clusters around the cut are recolored each frame | About 1.2 to 2.6 ms per frame for 11K to 55K-element models on an RTX 3090 |

Details from the sources:

- **VBD's argument for not recoloring.** Colors are computed "for material forces only" and "not recomputed for collisions". With "vertex-face collisions at most one pair and with edge-edge collisions at most two pairs" sharing a color, the Jacobi exchanges are rare, and results with and without recoloring were "highly similar, though not identical" ([Chen et al.](https://arxiv.org/pdf/2403.06321)). VBD also excludes colliding vertices from Chebyshev acceleration for the rest of the step, since contact energy is stiff and discontinuous.
- **AVBD recolors.** "We perform an incremental greedy coloring once per time step, considering all constraints, forces, and collisions" ([Giles et al.](https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf)). For rigid piles this matters more than for cloth: one body touches many others, so ignoring contact edges would put many coupled bodies in the same color (this note's reasoning).
- **Box2D's persistent bitsets.** Each color has a bitset with one bit per body; a new contact takes the first color where neither body's bit is set, and colors persist across steps instead of being recomputed ([Catto 2024](https://box2d.org/posts/2024/08/simd-matters/)). In the v3.0 source there are 12 colors, the last being `b2_overflowIndex`, with "No bitset for overflow color" ([source](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/constraint_graph.c)). This is first-fit with a fixed palette, the same structure as capped first-fit in [[Lane-Capped Coloring and Round Packing]].
- **Recoloring as a GPU kernel.** SCGC extends the ECL-GC Jones-Plassmann coloring with a "Color Preemption" shortcut and reports 10 to 20% less coloring time than ECL-GC ([Yu et al. 2025](https://zhai-xiao.github.io/assets/publication/2025_graph_coloring.pdf)); see [[Parallel Graph Coloring, MIS and Matching on GPUs]] and, for local repair, [[Incremental Recoloring for Changing Scatter Patterns]].

A consequence for reproducibility: a coloring that depends on contact history (Box2D's persistent colors, AVBD's incremental greedy) makes the Gauss-Seidel order, and so the floating-point result, depend on history. Restarting from a checkpoint reproduces a run only if the colors are saved too (this note's reasoning; see [[Canonical vs History-Dependent Schedules for Restart Reproducibility]] and [[Deterministic and Batch-Invariant Kernels]]).

### Color Balance per Pass

*A pass is as long as its color is big, and the GPU is idle in tiny colors. Greedy colorings make a few big colors and a tail of small ones, so engines balance them.*

- **The skew is real.** In Box2D's 5,050-body pyramid with 14,950 contacts, color 1 had 2,524 constraints and color 8 only 32 ([Catto 2024](https://box2d.org/posts/2024/08/simd-matters/)). For a GPU, a 32-item color is one warp on one SM for a whole launch.
- **Newton's defaults.** `ModelBuilder.color(include_bending=False, balance_colors=True, target_max_min_color_ratio=1.1, coloring_algorithm=ColoringAlgorithm.MCS)`. Maximum cardinality search (MCS) "typically generates 30% to 50% fewer colors compared to the ordered greedy algorithm" at about twice the runtime, and balancing moves vertices between colors until the largest group is at most 1.1x the smallest ([color_graph docs](https://newton-physics.github.io/newton/api/_generated/newton.sim.color_graph.html); [ModelBuilder docs](https://newton-physics.github.io/newton/generated/core/newton.ModelBuilder.html)). The algorithms come from Warp: `MCS` ("Maximum Cardinality Search based coloring") and `GREEDY` ("Degree-ordered greedy") ([Warp docs](https://nvidia.github.io/warp/api_reference/_generated/warp.utils.GraphColoringAlgorithm.html)).
- **Balance is a setup step.** Warp's balancer runs on the CPU at model build time, and it once looped forever on equal-ratio cycles; Isaac Lab disabled balancing for Newton's VBD until a `max_iterations` bound shipped ([issue 1964](https://github.com/NVIDIA/warp/issues/1964); details in [[Lane-Capped Coloring and Round Packing#Where It Is Now|the lane-capped note]]).
- **Balance and count pull against each other.** Vivace's coloring had the most even class sizes of six methods compared but five to seven times the colors of SCGC ([Yu et al. 2025](https://zhai-xiao.github.io/assets/publication/2025_graph_coloring.pdf)). For a launch-per-color solver the count usually matters more, because every color pays a launch and a dependency.

Worked example (this note's arithmetic): 100,000 vertices in 10 colors. Balanced, every pass has 10,000 vertices. A typical greedy skew of, say, 30,000 in color 1 down to 1,000 in color 10 gives the same total work, but the last colors launch far too little to fill a 128-SM GPU at 16 threads per vertex ($1{,}000 \times 16 = 16{,}000$ threads, about 8% of the slots), so their passes cost close to a full launch for a sliver of work.

### Convergence and the Number of Colors

*Fewer colors means wider passes but each sweep is "less Gauss-Seidel". The coupling a sweep can carry is bounded by how many color steps a signal can climb.*

- **Propagation per iteration.** In a colored sweep, a change at a color-1 vertex reaches a color-2 neighbor in the same iteration, and so on up the colors. VBD states that a perturbation travels across at most as many vertices as there are colors in one iteration ([Chen et al.](https://arxiv.org/pdf/2403.06321)). On a path whose colors don't increase, it moves one hop, as in Jacobi; Yang et al. summarize VBD's behavior as "each iteration moves information by at most one vertex hop through the colored sweep" ([2026](https://graphics.cs.uh.edu/wp-content/papers/2026/2026-HPG-PAA-PhysicalSim.pdf)).
- **What that means for stiff, large meshes.** A beam 100 vertices long needs between about $100/C$ and 100 iterations for a push at one end to reach the other (this note's arithmetic, for $C = 8$: 13 to 100). This is the root of VBD's stated limitations: "not ideal for high-resolution stiff systems, as it may require too many iterations", and poor convergence at a 1:10,000 stiffness ratio ([Chen et al.](https://arxiv.org/pdf/2403.06321)).
- **The order matters, not only the count.** For grid stencils, some multicolor orderings keep the asymptotic rate of the natural ordering and others don't; for the 9-point stencil, 72 four-color orderings exist and they can differ ([Adams 1985](https://ntrs.nasa.gov/api/citations/19850026209/downloads/19850026209.pdf)). For unstructured meshes, no study found by this run measures how convergence changes with the number or order of colors at a fixed mesh; VBD only argues that Jacobi exchanges are rare enough that the exchange "follows the Gauss-Seidel order".
- **Rigid piles are the hard case.** AVBD's comparisons are mostly about how many iterations each method needs to keep a pile standing: 110,000 bodies took 3.5 ms with 4 AVBD iterations (9.8 ms with collision detection) versus 10.8 ms with 15 VBD iterations, 14.1 ms with 15 sequential-impulse iterations, and 19.5 ms with 6 XPBD substeps, on an RTX 4090 with DirectX 11 compute shaders ([Giles et al.](https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf)). They name the limit plainly: "information propagation (ie. forces) across constraints is limited by the number of iterations".

### Chebyshev Acceleration - Worked Numbers

*VBD reuses the Chebyshev semi-iterative method: after each full colored sweep, every position is pushed further along its last two changes by a factor that grows toward an optimum.*

With an estimated spectral radius $\rho \in (0, 1)$ of the plain iteration, VBD uses $\omega_1 = 1$ and $\omega_2 = 2/(2 - \rho^2)$ ([Chen et al.](https://arxiv.org/pdf/2403.06321)); later factors follow the standard Chebyshev recurrence

$$
\omega_{n+1} = \frac{4}{4 - \rho^2 \omega_n}, \qquad \mathbf{x}^{(n)} = \omega_n\left(\bar{\mathbf{x}}^{(n)} - \mathbf{x}^{(n-2)}\right) + \mathbf{x}^{(n-2)}
$$

*In words: $\bar{\mathbf{x}}^{(n)}$ is the plain Gauss-Seidel result of sweep $n$; the accelerated position overshoots it, measured from two sweeps back.* Worked numbers for VBD's usual $\rho = 0.95$ ($\rho^2 = 0.9025$):

| $n$ | $\omega_n$ |
|---|---|
| 1 | 1 |
| 2 | $2 / (2 - 0.9025) = 1.822$ |
| 3 | $4 / (4 - 0.9025 \times 1.822) = 1.698$ |
| limit | $2 / (1 + \sqrt{1 - \rho^2}) = 2 / (1 + 0.312) = 1.524$ |

The limit is the fixed point of the recurrence (this note's derivation). The update is one extra elementwise kernel per sweep over all vertices, cheap next to $C$ color passes; colliding vertices are left out of it ([Chen et al.](https://arxiv.org/pdf/2403.06321)). Choosing $\rho$ too high makes the overshoot unstable; VBD used 0.95 in most scenes and 0.75 to 0.93 in a beam test.

### Launch Count and CUDA Graphs

*Every color is a dependency, so a step costs launches proportional to colors times iterations. Few colors and graph capture keep the host from becoming the bottleneck.*

$$
\text{launches per step} \approx K \times C \times 2 + K \quad (\text{update and copy per color, plus one Chebyshev pass per sweep})
$$

With $K = 10$ iterations (Newton's default, [SolverVBD docs](https://newton-physics.github.io/newton/api/_generated/newton.solvers.SolverVBD.html)) and $C = 8$, that is 170 launches. At about 2 µs of host time per plain launch on current GPUs ([[Kernel Launch Internals and Launch Overhead]]), that is about 0.34 ms of launch overhead per step, a sizeable share of a 1 to 6 ms step like OGC's cloth scenes. An element-colored XPBD solver with 60+ colors pays "correspondingly many kernel launches" ([Yang et al. 2026](https://graphics.cs.uh.edu/wp-content/papers/2026/2026-HPG-PAA-PhysicalSim.pdf)): about 600 per iteration-set at the same $K$ (this note's arithmetic).

The usual fix is to capture the whole step as a [[CUDA Graphs|CUDA Graph]], which roughly halves per-launch host cost and removes the CPU from the loop; Newton's solver docs note that lazy buffer resizing during CUDA graph capture needs Warp's memory pool ([SolverVBD 1.2.0 docs](https://newton-physics.github.io/newton/1.2.0/api/_generated/newton.solvers.SolverVBD.html)). Fusing all colors into one persistent kernel with a grid-wide barrier between colors is the other route ([[Forward Progress and Inter-Block Synchronization]], [[Megakernels]]); this run found no published GPU physics engine that does it.

### Skipping the Colors - Jacobi That Converges Like Gauss-Seidel

*If Jacobi converged as fast, coloring would be unnecessary: one launch per iteration, full width, no recoloring for contacts. That is the bet of the newest methods.*

- **JGS2 (SIGGRAPH 2025).** Each vertex still solves a 3x3 problem, but its local Hessian includes a correction for how the rest of the mesh responds (the complementary energy "condensed to a subspace", approximated with "four or six" cubature elements per vertex). That targets "overshoot, which is the major reason behind the slow convergence of parallel solvers", and the default variant is plain Jacobi: "The implementation of Jacobi parallelization is straightforward." The authors report a colored GS variant gave no noticeable difference, and speedups such as "40x faster than VBD" on an Armadillo and 50x to 100x over GPU methods overall, on an RTX 3090 ([Lan et al. 2025](https://arxiv.org/pdf/2506.06494)). Its quadratic convergence breaks down for non-smooth energies like IPC barriers.
- **Periodic Anderson acceleration (July 2026).** Keeps VBD's colored sweeps and periodically extrapolates from a history of iterates, reducing elastic energy 6 to 49% more than VBD with Chebyshev at under 5% wall-clock overhead, on an RTX 4090 ([Yang, Navkar & Deng](https://graphics.cs.uh.edu/wp-content/papers/2026/2026-HPG-PAA-PhysicalSim.pdf)).
- **Jacobi with over-relaxation stays common.** Generalized PBD reports "in practice, we use Jacobi with over-relaxation for improved parallelizability" even though its algorithm is written Gauss-Seidel style ([Chaudhary et al. 2025](https://arxiv.org/html/2511.23131v1)).

## ***Where It Is Now***
---
*As of December 2026, vertex-colored block Gauss-Seidel is the production default for GPU deformables, now extended to rigid bodies, while research splits between accelerating it and replacing coloring with smarter Jacobi.*

- **Newton 1.0.** GA at GTC (March 2026); "Powered by the Vertex Block Descent (VBD) solver, Newton handles linear deformables (cables)", plus thin and volumetric deformables, coupled with MuJoCo Warp and implicit MPM ([NVIDIA blog](https://developer.nvidia.com/blog/newton-adds-contact-rich-manipulation-and-locomotion-capabilities-for-industrial-robotics)). `SolverVBD` is "An implicit solver using Vertex Block Descent (VBD) for particles and Augmented VBD (AVBD) for rigid bodies", requires `particle_color_groups` and `body_color_groups`, defaults to 10 iterations, supports BALL, FIXED, FREE, REVOLUTE, PRISMATIC, D6 and CABLE joints, and exposes the augmented-Lagrangian controls (`rigid_avbd_alpha=0.95`, `rigid_avbd_beta=0.0` for fixed stiffness, `rigid_avbd_gamma=0.999`) ([1.2.0 docs](https://newton-physics.github.io/newton/1.2.0/api/_generated/newton.solvers.SolverVBD.html)).
- **Contact.** OGC on top of VBD in Warp runs 50 stacked cloth layers (246K vertices) at 6.3 ms average per step on an RTX 4090, and twisted a volumetric mat at 5.51 ms per step against 1,893 ms for GPU IPC (GIPC), a 343x gap ([Chen et al. 2025](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf)). Newton's `SolverVBD` carries the bound-relaxation parameter (`particle_conservative_bound_relaxation=0.85` in 1.0 to 1.6, renamed `dat_conservative_bound_relaxation` in 1.7, where each side's motion budget between detections is 0.5 × relaxation × the query radius; the 0.42 value under the name `penetration_free_conservative_bound_relaxation` is from an older unversioned docs page) ([1.0.0 docs](https://newton-physics.github.io/newton/1.0.0/api/_generated/newton.solvers.SolverVBD.html); [current docs](https://newton-physics.github.io/newton/latest/api/_generated/newton.solvers.SolverVBD.html); [[Per-Vertex Displacement Bounds Instead of Global CCD]]) and fixed-size per-vertex and per-edge collision buffers that "may result in undetected collisions" if undersized ([docs](https://newton-physics.github.io/newton/api/_generated/newton.solvers.SolverVBD.html)).
- **Coloring practice.** Particles are colored once at build time with MCS and balanced to a 1.1 ratio; AVBD-style rigid solvers recolor per step; CPU engines like Box2D keep persistent colors for SIMD lanes; GPU recoloring kernels for changing topology (SCGC) reach 1 to 3 ms per frame at tens of thousands of elements.
- **Research directions.** Faster convergence for stiff and high-resolution cases (PAA in 2026, JGS2 in 2025), robust contact (OGC), and rigid-body hard constraints (AVBD).

## ***Trade-offs & Open Problems***
---
*Every choice trades launches and parallel width against how much a sweep propagates; the open problems sit where contacts change the graph and where stiffness outruns local propagation.*

| Choice | Gains | Costs |
|---|---|---|
| Color vertices instead of elements | ~10x fewer colors, bigger passes | Per-vertex reduction over ~15 elements; 3x3 solve per vertex |
| Keep colors through collisions | No per-step coloring | A few Jacobi pairs; small convergence loss |
| Recolor every step | Exact Gauss-Seidel order with contacts | Coloring time per step; history-dependent order |
| Balance colors | Even passes, no sliver launches | Setup time; sometimes more colors |
| More colors (finer) | Closer to sequential GS per sweep | More launches, smaller passes |
| Chebyshev or Anderson | Fewer sweeps | Tuning ($\rho$, history size); excluded at contacts |
| Jacobi with correction (JGS2) | One launch per iteration, no coloring | Precomputation, cubature, breaks with barrier energies |

Open problems:

- **Convergence versus color count on unstructured meshes.** Classic results cover grid stencils; this run found no study of how the number, sizes or order of colors change convergence for VBD-style solvers at a fixed mesh.
- **Balanced recoloring on the GPU, every step.** AVBD recolors per step and Warp balances once on the CPU; a deterministic GPU kernel that recolors contact graphs and keeps colors balanced is unwritten as far as this run found ([[GPU-Parallel Equitable and Balanced Coloring]]).
- **Small scenes.** A few thousand vertices fill about 4% of a big GPU per pass; batching many worlds per launch or fusing colors into one persistent kernel are the options, and their trade-offs for VBD are unmeasured.
- **Stiff and high-resolution systems.** Local propagation limits remain the stated weakness of VBD and AVBD; multigrid or global corrections on top of colored sweeps are open.
- **Reproducibility.** History-dependent colorings change the order of floating-point updates across restarts and across contact histories.

## ***Resources***
---
*VBD and AVBD are the two papers to read first; the Newton docs show how they ship; Box2D's post is the clearest short explanation of colored solvers with persistent colors.*

- [Chen, Diaz & Yuksel, Vertex Block Descent (SIGGRAPH 2024, arXiv 2403.06321)](https://arxiv.org/pdf/2403.06321): vertex coloring, GPU layout, collisions without recoloring, Chebyshev.
- [Giles, Diaz & Yuksel, Augmented Vertex Block Descent (SIGGRAPH 2025)](https://cemyuksel.com/research/papers/Augmented_VBD-SIGGRAPH25.pdf): rigid bodies, joints, per-step recoloring, large-pile timings.
- [Chen et al., Offset Geometric Contact (SIGGRAPH 2025)](https://graphics.cs.utah.edu/research/projects/ogc/Offset_Geometric_Contact-SIGGRAPH2025.pdf): penetration-free contact for VBD on the GPU.
- [Lan et al., JGS2 (SIGGRAPH 2025)](https://arxiv.org/pdf/2506.06494): Jacobi that converges near second order, no coloring needed.
- [Yang, Navkar & Deng, Periodic Anderson Acceleration (PACMCGIT, July 2026)](https://graphics.cs.uh.edu/wp-content/papers/2026/2026-HPG-PAA-PhysicalSim.pdf): accelerating VBD; color counts for vertex vs element coloring.
- [Yu et al., Parallel Constraint Graph Partitioning and Coloring for Realtime Soft-Body Cutting (PG 2025)](https://zhai-xiao.github.io/assets/publication/2025_graph_coloring.pdf): GPU recoloring, color counts and balance across six methods.
- [Ton-That, Kry & Andrews, Parallel Block Neo-Hookean XPBD using Graph Clustering (2023)](https://profs.etsmtl.ca/sandrews/publication/xpbd_mig2022): clustering to cut colors.
- [Fratarcangeli, Tibaldo & Pellacini, Vivace (SIGGRAPH Asia 2016), abstract](https://iris.uniroma1.it/handle/11573/936714): randomized GPU coloring per frame.
- [Catto, SIMD Matters (Box2D, Aug 2024)](https://box2d.org/posts/2024/08/simd-matters/) and [Box2D v3 constraint_graph.c](https://docs.rs/crate/box2d_sys/0.2.1/source/box2d/src/constraint_graph.c): persistent bitset colors and the overflow color.
- [Newton SolverVBD](https://newton-physics.github.io/newton/1.2.0/api/_generated/newton.solvers.SolverVBD.html), [color_graph](https://newton-physics.github.io/newton/api/_generated/newton.sim.color_graph.html) and [ModelBuilder](https://newton-physics.github.io/newton/generated/core/newton.ModelBuilder.html) docs: the shipped API.
- [Adams, Reordering Computations for Parallel Execution (ICASE 85-35)](https://ntrs.nasa.gov/api/citations/19850026209/downloads/19850026209.pdf): multicolor orderings that keep the convergence rate.
- [Bindel, CS6210 lecture notes](https://www.cs.cornell.edu/%7Ebindel/class/cs6210-f12/notes/lec33.pdf): Jacobi vs Gauss-Seidel on the model problem.

## ***Related Notes***
---
*The coloring notes supply the algorithms and the balance theory; the linear-algebra notes use the same multicolor trick for smoothers and preconditioners; the launch notes explain the per-color cost.*

- [[Parallel Graph Coloring, MIS and Matching on GPUs]] — Jones-Plassmann, ECL-GC and other colorings that produce the colors.
- [[Lane-Capped Coloring and Round Packing]] — Balance versus caps, and Warp's balancer.
- [[Incremental Recoloring for Changing Scatter Patterns]] — Local repair when contacts or cuts change the graph.
- [[Deterministic Scatter-Adds by Conflict-Free Scheduling]] — The same conflict-free rounds used for deterministic accumulation.
- [[Incomplete Factorization Preconditioners on GPUs]] — Multicolor ILU and its convergence cost.
- [[Algebraic Multigrid on GPUs]] — Multicolor Gauss-Seidel smoothers.
- [[HPCG and HPG-MxP Optimization]] — Multicolor symmetric Gauss-Seidel in a benchmark.
- [[Sparse Triangular Solve Kernels]] — Level scheduling, the other way to parallelize a dependent sweep.
- [[Krylov Solvers on GPUs]] — The global alternative to local sweeps.
- [[Batched Small-Matrix Linear Algebra]] — 3x3 and 6x6 solves per vertex or body.
- [[Parallel Reduction and Scan]] — The per-vertex force and Hessian sum.
- [[Warp Divergence and Warp-Level Primitives]] — Half-warp shuffles for the reduction.
- [[Occupancy and Latency Hiding]] — Why small colors underfill the GPU.
- [[Kernel Launch Internals and Launch Overhead]] — Cost of one launch per color.
- [[CUDA Graphs]] — Capturing a whole step's launches.
- [[Forward Progress and Inter-Block Synchronization]] — Grid barriers if colors are fused into one kernel.
- [[Megakernels]] — The persistent single-kernel alternative.
- [[Deterministic and Batch-Invariant Kernels]] — Why the update order must be fixed for reproducible runs.
- [[GPU-Parallel Equitable and Balanced Coloring]] — Planned: balancing colors on the GPU.
- [[Canonical vs History-Dependent Schedules for Restart Reproducibility]] — Planned: saving or recomputing colorings at restart.
- [[Augmented Lagrangian Rigid-Body Solvers on GPUs]] — AVBD's dual step, per-body 6x6 solves, joints and stacking.
- [[Jacobi Solvers That Converge Like Gauss-Seidel]] — Planned: JGS2, A-Jacobi and Anderson acceleration for GPU elastodynamics.
- [[Per-Vertex Displacement Bounds Instead of Global CCD]] — OGC and Divide-and-Truncate bounds that make VBD penetration-free.
- [[Planar Divide-and-Truncate vs Convex Collision-Free Regions]] — Planar division planes in VBD vs convex-region projection in XPBD.
- [[Warp-Friendly Projection onto Small Polytopes]] — Per-vertex contact projection; Hildreth's method as projected Gauss-Seidel on the multipliers.
- [[GPU Contact Detection for Cloth and Soft Bodies]] — Planned: BVH refit, offset geometric contact and collision buffers.
- [[GPU Rigid-Body Contact Manifolds and Persistence]] — Matching contacts across steps so a sweep can start from last step's forces.
- [[Batched Continuous Collision Detection on GPUs]] — Time-of-impact sweeps on the GPU, the CCD step in the VBD loop above.
