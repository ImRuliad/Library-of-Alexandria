---
tags:
  - gpu-programming
  - libraries
  - monte-carlo
  - vegas
  - importance-sampling
  - stratified-sampling
  - numerical-integration
  - cuda
aliases:
  - VEGAS on GPUs
  - VEGAS+
  - Adaptive Monte Carlo Integration
  - m-Cubes
  - cuVegas
  - VegasFlow
status: complete
sources:
  - https://arxiv.org/pdf/2009.05112
  - https://arxiv.org/pdf/2202.01753
  - https://arxiv.org/html/2408.09229v1
  - https://ar5iv.labs.arxiv.org/html/2002.12921
  - https://vegas.readthedocs.io/en/stable/compiled_integrands.html
  - https://zenodo.org/records/18395234
  - https://joss.theoj.org/papers/10.21105/joss.03439.pdf
  - https://arxiv.org/html/2602.06895v2
  - https://arxiv.org/pdf/2610.17177
  - https://arxiv.org/abs/2603.22407
  - https://arxiv.org/pdf/2104.06494
  - https://arxiv.org/html/1010.2107.pdf
created: 2026-12-13
updated: 2026-12-13
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Monte Carlo Error and Importance Sampling|Monte Carlo Error and Importance Sampling]]
    - [[#The VEGAS Map|The VEGAS Map]]
    - [[#Worked Example - One Narrow Peak, Then Eight|Worked Example: One Narrow Peak, Then Eight]]
    - [[#Stratification and VEGAS+|Stratification and VEGAS+]]
    - [[#Combining Iterations|Combining Iterations]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#One Iteration as a GPU Pipeline|One Iteration as a GPU Pipeline]]
    - [[#A Classic VEGAS Fill Kernel|A Classic VEGAS Fill Kernel]]
    - [[#Mapping Samples to Hypercubes|Mapping Samples to Hypercubes]]
    - [[#Where the Grid Update Runs|Where the Grid Update Runs]]
    - [[#The Implementations Side by Side|The Implementations Side by Side]]
    - [[#Memory and Atomics Budget|Memory and Atomics Budget]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*VEGAS learns where an integrand is large and moves its random samples there, one axis at a time; VEGAS+ also moves extra samples into the sub-boxes whose estimates are noisiest. Both are almost entirely "evaluate millions of independent points, then sum", which is why GPU versions run tens to thousands of times faster than the serial Python code, until the integrand's shape or its cost stops cooperating.*

- **The idea.** Plain Monte Carlo spreads samples evenly and its error is $\sigma_f/\sqrt{N}$. VEGAS builds a change of variables $x(y)$, one piecewise-linear map per axis, so that uniform samples in $y$ land densely where $|f|$ is large. The map is refitted after every iteration from a histogram of $J^2 f^2$ along each axis ([Lepage 2021](https://arxiv.org/pdf/2009.05112)).
- **VEGAS+.** Lepage's 2020 update adds *adaptive stratified sampling*: the $y$-cube is cut into $N_{st}^D$ hypercubes, and each gets samples in proportion to $\sigma_h^{\beta}$ ($\beta = 0.75$), at least 2. Across his examples it was "2−19×" more accurate than classic VEGAS ([Lepage 2021](https://arxiv.org/pdf/2009.05112)).
- **GPU mapping.** The sample loop is embarrassingly parallel; the per-axis histograms are scatter-adds (atomics); the estimates and per-hypercube variances are reductions and segmented reductions; the grid refit is small and serial. m-Cubes (V100, 2022) was "more than one order of magnitude faster" than gVEGAS and 10–45× faster than ZMCintegral ([m-Cubes](https://arxiv.org/pdf/2202.01753)); cuVegas (A100, 2024) reports a 278× geometric-mean speedup over Lepage's CPU `vegas` on seven test integrands and 21.6× over VegasFlow ([cuVegas](https://arxiv.org/html/2408.09229v1)).
- **Where it breaks.** Structures along diagonals defeat an axis-by-axis map; stratification switches itself off in high dimension (VEGAS+ needs $N_{ev} \geq 2^{D+2}$ per iteration, about $1.3\times10^8$ at $D = 25$); and when the integrand is an expensive physics matrix element the GPU speedup of the *sampler* stops mattering ([Lepage 2021](https://arxiv.org/pdf/2009.05112), [MadSpace](https://arxiv.org/html/2602.06895v2)).
- **Where it is now (Dec 2026).** Lepage's `vegas` 6.4.1 (Jan 27, 2026) runs GPU integrands through JAX or MLX batch functions with `gpu_pad=True` ([docs](https://vegas.readthedocs.io/en/stable/compiled_integrands.html), [Zenodo](https://zenodo.org/records/18395234)). In collider physics, MadSpace runs VEGAS natively on GPUs, and the Oct 2026 MadNIS paper shows neural importance sampling beating VEGAS by 6.7–100× in unweighting efficiency on $t\bar t$ + jets ([MadSpace](https://arxiv.org/html/2602.06895v2), [MadNIS LO](https://arxiv.org/pdf/2610.17177)).

## ***The Problem***
---
*Many integrals in physics, finance and statistics have 4 to 30 dimensions and narrow peaks. Grid quadrature is impossible at that dimension and plain Monte Carlo wastes almost every sample, so the sampler has to learn the integrand as it goes.*

- **Dimension kills grids.** A tensor-product rule with 10 points per axis needs $10^{D}$ evaluations: $10^8$ at $D = 8$, $10^{25}$ at $D = 25$. Monte Carlo's error does not depend on $D$ directly, only on the variance of $f$.
- **Peaks kill plain Monte Carlo.** If $f$ is concentrated in a small region, the variance is enormous, because nearly every sample sees $f \approx 0$ and a few see huge values. The worked example below shows a factor of $4\times10^{11}$ in relative variance for an 8-dimensional Gaussian peak.
- **The shape is unknown in advance.** Hand-built mappings (for example, sampling Breit–Wigner resonances in collider physics) help, but the remaining structure must be learned from samples. VEGAS does that learning cheaply: one histogram per axis.
- **Why GPUs.** Each VEGAS iteration evaluates $10^4$ to $10^8$ independent points ([Lepage 2021](https://arxiv.org/pdf/2009.05112)), a perfect fit for thousands of threads. The serial pieces are small: a grid of $D \times N_g$ numbers and, for VEGAS+, one count per hypercube.
- **Why not just use a deterministic adaptive rule?** Deterministic cubature like PAGANI subdivides regions and is fast at a few digits in moderate dimension, but its region list grows with dimension and precision ([[Recursive and Adaptive Algorithms on GPUs]], [PAGANI](https://arxiv.org/pdf/2104.06494)). [[Quasi-Monte Carlo on GPUs|Quasi-Monte Carlo]] gets near-$1/n$ convergence for smooth integrands but does not adapt to peaks. VEGAS is the adaptive Monte Carlo option.

## ***Foundations***
---
*Three ideas carry the whole method: importance sampling moves samples toward the integrand, a separable piecewise-linear map is a cheap way to do that, and stratification spends samples where the estimate is noisy.*

### Monte Carlo Error and Importance Sampling

For $I = \int_{[0,1]^D} f(x)\,dx$, plain Monte Carlo draws $x_i$ uniformly and returns

$$\hat I = \frac{1}{N}\sum_{i=1}^{N} f(x_i), \qquad \sigma_{\hat I} = \frac{\sigma_f}{\sqrt N}, \qquad \sigma_f^2 = \int f^2\,dx - I^2.$$

*In words: average $f$ at random points; the error shrinks with the square root of the sample count, and is proportional to how much $f$ varies.*

Importance sampling draws $x_i$ from a density $p(x)$ instead and averages $f/p$:

$$\hat I_p = \frac{1}{N}\sum_{i=1}^{N} \frac{f(x_i)}{p(x_i)}, \qquad \sigma^2_{f/p} = \int \frac{f^2}{p}\,dx - I^2.$$

*In words: sample more where $p$ is big, and down-weight those samples by $1/p$ so the answer stays unbiased. If $p \propto |f|$, every sample returns the same value and the variance is zero.* The whole game is building a $p$ close to $|f|/I$ that is cheap to sample.

### The VEGAS Map

VEGAS builds $p$ as a change of variables $x = x(y)$ from a uniform $y \in [0,1]^D$. On each axis, $[0,1]$ is split into $N_g$ intervals of widths $\Delta x_i$ ("$N_g = 1000$ is typical"), and each interval is mapped linearly onto an equal slice $\Delta y = 1/N_g$ ([Lepage 2021](https://arxiv.org/pdf/2009.05112)). The Jacobian along that axis is a step function:

$$J_d(y) = N_g\,\Delta x_{i(y)}, \qquad J(y) = \prod_{d=1}^{D} J_d(y_d), \qquad I = \int_{[0,1]^D} J(y)\,f\big(x(y)\big)\,dy.$$

*In words: narrow intervals get as many samples as wide ones, so narrow intervals are where samples crowd; the Jacobian $J$ is small there and corrects the weight.*

**Refitting the grid.** During an iteration, VEGAS accumulates, for each axis $d$ and each interval $i$, $d_i$ = the average of $J^2 f^2$ over samples whose $y_d$ fell in interval $i$. The $d_i$ are smoothed with neighbours (weights like $(d_{i-1} + 6d_i + d_{i+1})/8$), compressed as $\big((1 - d_i)/\ln(1/d_i)\big)^{\alpha}$ after normalizing, and new interval edges are chosen so each interval holds an equal share of the compressed $d$ ([Lepage 2021](https://arxiv.org/pdf/2009.05112)).

- $\alpha$ is a damping parameter "typically of order one"; classic VEGAS "typically defaults to $\alpha = 1.5$", and $\alpha = 0$ freezes the grid. Lepage used $\alpha = 0.2$ on one integral to keep the grid from oscillating.
- The map is **separable**: one 1D grid per axis. That is what makes it cheap ($D \times N_g$ numbers) and also what limits it (below).

### Worked Example - One Narrow Peak, Then Eight

Take a 1D Gaussian bump $f(x) = e^{-(x-0.5)^2/(2s^2)}$ with $s = 0.01$ on $[0,1]$. Numbers below were computed for this note (Python, exact integrals for the plain case, trapezoid integration per interval for the grid case).

| Quantity | Value |
|---|---|
| $I = s\sqrt{2\pi}$ | 0.02507 |
| $\int f^2\,dx = s\sqrt{\pi}$ | 0.01772 |
| Plain MC $\sigma_f/I$ per sample | 5.22 |
| Plain MC relative error at $N = 10^6$ | $5.2\times10^{-3}$ |
| Idealized adapted grid, $N_g = 1000$, each interval holding an equal share of $\int f$: $\sigma_{Jf}/I$ per sample | 0.44 |
| Adapted relative error at $N = 10^6$ | $4.4\times10^{-4}$ |
| Variance reduction | 142× (so 142× fewer samples for the same error) |
| Narrowest interval | $2.5\times10^{-5}$ (40× narrower than uniform) |

*Reading: with the grid adapted, the same million samples give a 12× smaller error.* With only $N_g = 50$ intervals the gain is 10×, and with 100 it is 18×, which is why VEGAS uses hundreds to a thousand intervals.

Now put the same bump on each of 8 axes: $f(x) = \prod_{d=1}^{8} e^{-(x_d - 0.5)^2/(2s^2)}$. Relative variances multiply across independent axes:

$$\frac{\sigma_f^2}{I^2} = \left(\frac{\int f_1^2}{I_1^2}\right)^{8} - 1 = 28.2^{8} - 1 \approx 4.0\times10^{11}, \qquad \frac{\sigma_{Jf}^2}{I^2} = 1.191^{8} - 1 \approx 3.06.$$

*Reading: plain Monte Carlo needs about $1.3\times10^{11}$ times as many samples as the adapted VEGAS map for the same error. A relative error of $10^{-3}$ costs about $4\times10^{17}$ plain samples, or about $3\times10^{6}$ VEGAS samples.* This is the best case for VEGAS: the integrand is a product of 1D functions, exactly the shape a separable map can represent. Rotate the same peak off the axes into a ridge along the diagonal and most of this gain disappears ([Lepage 2021](https://arxiv.org/pdf/2009.05112)).

### Stratification and VEGAS+

Stratified sampling splits the $y$-cube into sub-boxes and samples each separately, so the between-box variation drops out of the error. Classic VEGAS already does this with a fixed, uniform split of $(N_{ev}/2)^{1/D}$ boxes per axis and equal samples per box. VEGAS+ makes it adaptive ([Lepage 2021](https://arxiv.org/pdf/2009.05112)):

$$N_{st} = \left\lfloor \left(\frac{N_{ev}}{4}\right)^{1/D} \right\rfloor, \qquad d_h = \sigma_h(Jf)^{\beta}, \qquad n_h = \max\!\left(2,\; \frac{N_{ev}\, d_h}{\sum_{h'} d_{h'}}\right), \qquad \beta = 0.75.$$

*In words: cut each axis into $N_{st}$ slices (so $N_{st}^D$ hypercubes); give each hypercube samples in proportion to how noisy its estimate was last iteration, damped by $\beta$; never fewer than 2, so every hypercube can still estimate its own variance.*

| $D$ | $N_{ev}$ per iteration | $N_{st}$ | Hypercubes | Mean samples per hypercube |
|---|---|---|---|---|
| 8 | $10^6$ | 4 | 65,536 | 15.3 |
| 8 | $10^8$ | 8 | 16.8 M | 6.0 |
| 25 | $10^8$ | 1 | 1 (off) | — |
| 25 | $1.4\times10^8$ | 2 | 33.6 M | 4.2 |

*Reading: stratification needs at least 2 slices per axis, so $N_{ev} \geq 4 \cdot 2^{D}$; at $D = 25$ it "only turns on when $N_{ev} \geq 1.3\times10^8$" ([Lepage 2021](https://arxiv.org/pdf/2009.05112)). Below that, VEGAS+ is classic VEGAS.* (Table computed from the formula for this note.)

Two things make adaptive stratification complementary to the map: it reacts to structure the separable map cannot represent (several peaks, diagonal ridges), and it works per hypercube rather than per axis. Lepage measured VEGAS+ about 3× more accurate than classic VEGAS on a 4D diagonal ridge and 3–4× on a muon $g-2$ integral ([Lepage 2021](https://arxiv.org/pdf/2009.05112)).

### Combining Iterations

Each iteration $j$ gives an estimate $I_j \pm \sigma_j$. VEGAS combines them with inverse-variance weights and checks consistency with $\chi^2$ ([Lepage 2021](https://arxiv.org/pdf/2009.05112)):

$$\bar I = \frac{\sum_j I_j/\sigma_j^2}{\sum_j 1/\sigma_j^2}, \qquad \sigma_{\bar I} = \Big(\sum_j \sigma_j^{-2}\Big)^{-1/2}, \qquad \chi^2 = \sum_j \frac{(I_j - \bar I)^2}{\sigma_j^2}.$$

*In words: trust less noisy iterations more; if the iterations disagree by more than their error bars suggest ($\chi^2$ much larger than the number of iterations minus one), something is wrong: early iterations were not yet adapted, or $N_{ev}$ is too small for the per-iteration errors to be Gaussian.*

- "$N_{it} = 5-20$ is usually enough"; raising $N_{ev}$ is generally better than raising $N_{it}$.
- The weighted average is biased, because $\sigma_j$ is estimated from the same samples as $I_j$. The bias falls like $1/N_{ev}$; Lepage measured about −0.05% at $N_{ev} = 10^5$ on one example, negligible unless $N_{it} \geq 50$. For many small iterations: discard the first 10–20, set $\alpha = 0$, and take an unweighted average ([Lepage 2021](https://arxiv.org/pdf/2009.05112)).
- This matters on GPUs, where it is tempting to run many tiny iterations; see [[Bayesian Cubature and Probabilistic Error Bars for QMC]] for other ways to put an error bar on a cubature estimate.

## ***How We Got Here***
---
*VEGAS is a 1978 algorithm that kept its shape for forty years. The GPU story is a decade of ports, each moving one more piece off the CPU, followed by machine-learned samplers that replace the map itself where VEGAS runs out.*

```mermaid
timeline
    title VEGAS and adaptive Monte Carlo on GPUs
    1978 : Lepage publishes VEGAS, separable adaptive map plus fixed stratification
    2010 : gVEGAS ports VEGAS-style integration to CUDA
    2020 : VegasFlow runs VEGAS on TensorFlow, CPU and multi-GPU
         : Lepage posts VEGAS+ with adaptive stratification
    2021 : torchquad adds VEGAS+ in PyTorch
         : PAGANI deterministic adaptive cubature on GPU
    2022 : m-Cubes, CUDA and Kokkos VEGAS with batched sub-cubes
    2024 : cuVegas, full VEGAS+ on GPUs with grid update on device
    2026 : vegas 6.4.1 with JAX and MLX GPU integrands
         : MadSpace runs VEGAS natively on GPUs for event generation
         : MadNIS ready for production at LO
```

- **1978, VEGAS.** G. P. Lepage's original algorithm (J. Comput. Phys. 27) introduced the separable adaptive map and fixed stratification, and became widely used in particle physics ([Lepage 2021, refs.](https://arxiv.org/pdf/2009.05112)).
- **2010, gVEGAS.** Kanzaki's GPU Monte Carlo integration ([arXiv 1010.2107](https://arxiv.org/html/1010.2107.pdf)) was an early CUDA port of VEGAS; m-Cubes later notes it is limited to fewer samples by how it allocates GPU memory ([m-Cubes](https://arxiv.org/pdf/2202.01753)).
- **2020, VegasFlow.** Carrazza and Cruz-Martinez wrote VEGAS in TensorFlow primitives so the same code runs on CPU threads or several GPUs in one machine. On 16-dimensional Genz functions an RTX 2080 Ti took 86–92 s against 1,004–1,086 s for Lepage's `vegas`, about 12×; graph mode was about 3× faster than eager mode ([VegasFlow](https://ar5iv.labs.arxiv.org/html/2002.12921)).
- **2020–2021, VEGAS+.** Lepage's "Adaptive multidimensional integration: VEGAS enhanced" (arXiv Sep 2020, J. Comput. Phys. 2021) added adaptive stratification ([Lepage 2021](https://arxiv.org/pdf/2009.05112)). torchquad (ESA, JOSS Aug 2021) shipped VEGAS+ in PyTorch, single or double precision ([torchquad](https://joss.theoj.org/papers/10.21105/joss.03439.pdf)).
- **2022, m-Cubes.** Sakiotis et al. gave each GPU thread a batch of sub-cubes with equal samples, accumulated bin contributions with atomics, and refit the grid on the CPU between iterations ([m-Cubes](https://arxiv.org/pdf/2202.01753)). The same group built PAGANI, the deterministic adaptive counterpart ([PAGANI](https://arxiv.org/pdf/2104.06494)).
- **2024, cuVegas.** Tolotti, Jnini, Vella and Passerone (University of Trento) implemented full VEGAS+ in CUDA, including adaptive stratification and the map update on the GPU, with multi-GPU support ([cuVegas](https://arxiv.org/html/2408.09229v1)).
- **2026.** Lepage's `vegas` reached 6.4.1; MadSpace (Heimel, Mattelaer, Winterhalder) made VEGAS and neural importance sampling interchangeable GPU components of MadGraph-style event generation; MadNIS moved to production at LO ([Zenodo](https://zenodo.org/records/18395234), [MadSpace](https://arxiv.org/html/2602.06895v2), [MadNIS LO](https://arxiv.org/pdf/2610.17177)).

## ***How It Works***
---
*A GPU VEGAS iteration is four kernels: sample and evaluate, scatter-add the histograms, reduce the estimates, and refit. The interesting engineering is in the scatter-adds, the mapping of a variable number of samples to each hypercube, and where the small serial refit runs.*

### One Iteration as a GPU Pipeline

```mermaid
flowchart LR
    subgraph GPU["GPU, per iteration"]
        A["Map samples to hypercubes<br/>(scan of n_h)"] --> B["Fill kernel:<br/>draw y, map to x, J"]
        B --> C["Evaluate f(x)<br/>(user integrand)"]
        C --> D["Scatter-add J²f² into<br/>D × N_g axis bins"]
        C --> E["Per-hypercube sums<br/>of Jf and (Jf)²"]
        E --> F["Reduce: I_j, σ_j"]
    end
    subgraph REFIT["Refit (serial, small)"]
        G["Smooth and damp d_i,<br/>new grid edges"]
        H["σ_h^β → new n_h"]
    end
    D --> G
    E --> H
    F --> K["Weighted average, χ²"]
    G --> A
    H --> A
```

| Step | Parallel pattern | Size |
|---|---|---|
| Draw $y$, map to $x$, Jacobian | Independent per sample; needs a counter-based RNG ([[Random Number Generation on GPUs]]) | $N_{ev} \times D$ |
| Evaluate $f$ | Independent per sample; usually the dominant cost | $N_{ev}$ |
| Axis histograms $d_i$ | Scatter-add with atomics ([[CUDA Memory Model and Atomics]]) | $D \times N_g$ bins |
| Hypercube sums (VEGAS+) | Segmented reduction ([[Segmented Reductions and Sorts on GPUs]]) | $N_{st}^D$ segments |
| $I_j$, $\sigma_j$ | Reduction ([[Parallel Reduction and Scan]]) | 2 numbers |
| Grid refit | Sequential sweep per axis | $D \times N_g$ |
| New $n_h$ | Map then reduction, then scan for offsets | $N_{st}^D$ |

### A Classic VEGAS Fill Kernel

A minimal fill kernel for classic VEGAS (map only, no adaptive stratification), in the shape m-Cubes and cuVegas both use: per-thread RNG state, a grid-stride loop, a scatter-add per axis, and one block reduction at the end. This is an illustration for this note, not code from either project.

```cuda
#include <curand_kernel.h>
#define MAXD 32

__device__ double integrand(const double* x, int D);   // user-supplied

__global__ void vegas_fill(const double* __restrict__ edges,  // D x (Ng+1) grid edges
                           int D, int Ng, long nEval, unsigned long long seed,
                           double* __restrict__ binAcc,        // D x Ng, sums of (J f)^2
                           double* __restrict__ sums)          // [sum Jf, sum (Jf)^2]
{
    long tid = blockIdx.x * (long)blockDim.x + threadIdx.x;
    curandStatePhilox4_32_10_t st;
    curand_init(seed, tid, 0, &st);
    double s1 = 0.0, s2 = 0.0;
    for (long i = tid; i < nEval; i += (long)gridDim.x * blockDim.x) {
        double x[MAXD], J = 1.0;
        int bin[MAXD];
        for (int d = 0; d < D; ++d) {
            double y = curand_uniform_double(&st) * Ng;
            int k = min((int)y, Ng - 1);
            const double* e = edges + d * (Ng + 1);
            double dx = e[k + 1] - e[k];
            x[d] = e[k] + (y - k) * dx;
            J *= Ng * dx;
            bin[d] = k;
        }
        double w = J * integrand(x, D);
        s1 += w;  s2 += w * w;
        for (int d = 0; d < D; ++d)
            atomicAdd(&binAcc[d * Ng + bin[d]], w * w);
    }
    // block-level reduction of s1, s2, then one atomicAdd each into sums[] (omitted)
}
```

Line by line, in plain words:

- `curand_init(seed, tid, 0, &st)` gives every thread its own Philox subsequence, so threads never share random numbers and the run is reproducible for a fixed grid size.
- The `for (long i = tid; ...)` loop is a grid-stride loop: a fixed number of threads covers any $N_{ev}$.
- `y = uniform * Ng` draws $y_d$ already scaled to interval units; its integer part `k` is the interval, its fractional part is the position inside it. `min(..., Ng-1)` guards the endpoint, since `curand_uniform_double` can return exactly 1.0.
- `x[d] = e[k] + (y - k) * dx` is the piecewise-linear map; `J *= Ng * dx` multiplies in that axis's Jacobian $N_g \Delta x_k$.
- `w = J * integrand(x, D)` is one sample of $Jf$, the quantity whose mean is $I$.
- `s1`, `s2` accumulate $\sum Jf$ and $\sum (Jf)^2$ in registers; they become $I_j$ and $\sigma_j$ after the reduction.
- `atomicAdd(&binAcc[d * Ng + bin[d]], w * w)` adds $J^2f^2$ into the interval this sample used on each axis; the host or a refit kernel divides by counts to get $d_i$. Double-precision `atomicAdd` needs compute capability 6.0 or later.

Because $y$ is always uniform, each of the $N_g$ bins on an axis receives about $N_{ev}/N_g$ adds in every iteration, adapted or not: the map moves the *bin edges*, not the traffic. So the atomics are not piled onto the peak; their cost is set by the total, $D \times N_{ev}$ adds per iteration (own reasoning for this note, from the map's definition).

### Mapping Samples to Hypercubes

With adaptive stratification, hypercube $h$ gets $n_h$ samples and $n_h$ varies by orders of magnitude. Two ways to parallelize:

| Approach | How | Problem |
|---|---|---|
| Thread per hypercube | Thread $h$ loops over its own $n_h$ samples | Load imbalance: one hot hypercube stalls its warp and block ([cuVegas](https://arxiv.org/html/2408.09229v1)) |
| Equal batches of samples | Exclusive scan of $n_h$ gives offsets; each sample index finds its hypercube by binary search on the offsets | One extra scan and search per iteration |
| Equal samples per sub-cube (m-Cubes) | Every sub-cube gets $p = \text{maxcalls}/m$ samples, threads take batches of sub-cubes | Balanced, but this is classic (non-adaptive) stratification ([m-Cubes](https://arxiv.org/pdf/2202.01753)) |

cuVegas uses the second: a `mapEvalsToCubes` step assigns each evaluation to its hypercube from the stratification counts, so each thread does about the same work. It runs on the GPU by default but falls back to the CPU (OpenMP) when one hypercube holds too large a fraction of all evaluations ([cuVegas](https://arxiv.org/html/2408.09229v1)). The scan-then-search pattern is the same load-balanced search used for segmented reductions and merge partitioning ([[Segmented Reductions and Sorts on GPUs]], [[Parallel Reduction and Scan]]); the per-hypercube $\sum Jf$ and $\sum (Jf)^2$ that feed $\sigma_h$ are then a segmented reduction over those same segments.

### Where the Grid Update Runs

The refit is a sequential sweep over $N_g$ intervals per axis: smooth, damp, then walk the cumulative sum to place new edges. It is small ($D \times N_g$ values), so where it runs is about transfers and synchronization, not FLOPs.

| Implementation | Refit location | Consequence |
|---|---|---|
| m-Cubes | CPU between iterations; only bin boundaries and contributions cross PCIe. After `ita` adjusting iterations, later iterations skip the refit entirely ([m-Cubes](https://arxiv.org/pdf/2202.01753)) | One host round trip per iteration |
| cuVegas | GPU: `updateEvalsPerCube`, smoothing and `updateMap` kernels on a high-priority CUDA stream separate from the estimation stream ([cuVegas](https://arxiv.org/html/2408.09229v1)) | No host transfers; refit overlaps work ([[Streams, Events and Async Execution]]) |
| `vegas` (Python) with GPU integrand | Library on CPU, only the integrand batch on GPU via JAX or MLX ([docs](https://vegas.readthedocs.io/en/stable/compiled_integrands.html)) | Sample generation and refit stay on CPU; each batch crosses to the GPU |
| MadSpace | Grids optimized in an initial adaptation phase, then frozen for event generation ([MadSpace](https://arxiv.org/html/2602.06895v2)) | Production phase has no refit at all |

Freezing the grid after a few iterations (m-Cubes' second loop, MadSpace's production phase, and Lepage's $\alpha = 0$ advice for unbiased averages) is also what turns the iteration loop into a fixed sequence of identical launches, the shape that [[CUDA Graphs]] capture well.

### The Implementations Side by Side

| Library | Year | Algorithm | Backend | Headline measurement |
|---|---|---|---|---|
| `vegas` (Lepage) | 1978–2026 | VEGAS+ | Cython CPU; GPU integrands via JAX/MLX | GPU integrand "more than 20 times faster" than the vectorized batch integrand on a 2024 laptop ("less than 1 sec versus 20 sec") ([docs](https://vegas.readthedocs.io/en/stable/compiled_integrands.html)) |
| gVEGAS | 2010 | VEGAS/BASES | CUDA | m-Cubes is "more than one order of magnitude faster" ([m-Cubes](https://arxiv.org/pdf/2202.01753)) |
| VegasFlow | 2020 | VEGAS (map) | TensorFlow, multi-GPU in one node | ≈12× over `vegas` on 16D Genz, RTX 2080 Ti ([VegasFlow](https://ar5iv.labs.arxiv.org/html/2002.12921)) |
| torchquad | 2021 | VEGAS+ | PyTorch | No benchmark in the paper ([torchquad](https://joss.theoj.org/papers/10.21105/joss.03439.pdf)) |
| m-Cubes | 2022 | VEGAS, uniform sub-cubes | CUDA, Kokkos | Reported 45× and 10× over ZMCintegral on a 6D and a 9D integrand (V100); Kokkos kernels 9–17% slower than CUDA ([m-Cubes](https://arxiv.org/pdf/2202.01753)) |
| cuVegas | 2024 | VEGAS+ | CUDA, multi-GPU | 278× geomean over `vegas` (CPU), 21.6× over VegasFlow, 6.3× over torchquad on seven integrands; 6.81× on 8 A100s ([cuVegas](https://arxiv.org/html/2408.09229v1)) |
| MadSpace | 2026 | VEGAS and MadNIS | CUDA, HIP | ≈30 M weighted events/s for Drell–Yan + 1 jet on an A100, about 250× MG5aMC ([MadSpace](https://arxiv.org/html/2602.06895v2)) |

Caveats on the comparisons: cuVegas's abstract, introduction and conclusion give different headline factors ("a factor of two", "up to a factor of 20", "2x to 20x" against Python GPU frameworks), and its torchquad numbers are a worst case because torchquad stopped early with larger errors ([cuVegas](https://arxiv.org/html/2408.09229v1)). m-Cubes did not benchmark Lepage's `vegas` or VegasFlow directly ([m-Cubes](https://arxiv.org/pdf/2202.01753)). The large speedups over the CPU are against one CPU process unless noted; cuVegas also reports a 96-thread CPU baseline ("Vegas96"), against which its Asian-option speedup drops from 1,210× to 262× ([cuVegas](https://arxiv.org/html/2408.09229v1)).

### Memory and Atomics Budget

Illustrative sizes for $D = 8$, $N_g = 1000$, double precision (own arithmetic for this note):

| Array | Size | Bytes | Where it lives |
|---|---|---|---|
| Grid edges | $D \times (N_g + 1)$ | 64 KB | Fits in L2 and in shared memory; lookups are data-dependent, "nearly random" in global memory ([cuVegas](https://arxiv.org/html/2408.09229v1)) |
| Axis histograms $d_i$ (sum and count) | $2 \times D \times N_g$ | 128 KB | Global atomics, or a privatized copy per block in [[Shared Memory and Bank Conflicts|shared memory]] then one merge |
| Hypercube sums, $N_{ev} = 10^8$ | $3 \times 8^8$ ($\sum Jf$, $\sum (Jf)^2$, $n_h$) | ≈400 MB | Global memory |
| Philox state per thread | 48 B per `curandState` (cuVegas's figure) | 48 MB at $10^6$ threads | cuVegas caps `batch_size` near $10^9$ states by GPU RAM ([cuVegas](https://arxiv.org/html/2408.09229v1)) |

Two consequences. First, at $D = 25$ the same histogram is 400 KB, larger than an H100 block's shared memory, so per-block privatization stops fitting and the kernel falls back to global atomics. Second, the hypercube arrays scale with $N_{st}^D$, which is why VEGAS+ caps $N_{st}$ by $N_{ev}$: there is never more than about one hypercube per 4 samples.

## ***Where It Is Now***
---
*As of December 2026, adaptive Monte Carlo on GPUs has two lives: general-purpose VEGAS+ libraries for scientists who write their own integrands, and collider event generators where VEGAS is now the baseline that learned samplers beat at high jet multiplicity.*

- **Lepage's `vegas` stays the reference.** Version 6.4.1 (Jan 27, 2026) added `vegas.restratify(integ, f)`, which re-stratifies $y$-space for "high-dimensional integrals that are hard to integrate in a few directions", and `correlate_integrals` for integrating several integrands together ([Zenodo](https://zenodo.org/records/18395234)). Its GPU path is the integrand: wrap a `jax.jit` or `mx.compile` function in `@vegas.rbatchintegrand` and set `gpu_pad=True` so every batch has a constant shape; the padding wastes less than `max_neval_hcube / min_neval_batch` of the evaluations ([docs](https://vegas.readthedocs.io/en/stable/compiled_integrands.html)).
- **Full-GPU VEGAS+ exists but is research code.** cuVegas (Aug 2024) is the most complete public CUDA VEGAS+, with stratification, map update and multi-GPU on the device ([cuVegas](https://arxiv.org/html/2408.09229v1)); m-Cubes remains the portable (Kokkos) option ([m-Cubes](https://arxiv.org/pdf/2202.01753)). Neither is a vendor library; this run found no VEGAS integrator in NVIDIA's or AMD's math libraries.
- **Collider physics moved the sampler onto the GPU.** MadSpace (arXiv Feb 2026, revised Nov 18, 2026) supports VEGAS and normalizing-flow sampling "natively on GPUs", optimizes VEGAS grids in an adaptation phase and freezes them for generation, and switches the default to MadNIS "for higher jet multiplicities". On an A100 it reaches about 30 M weighted events/s for Drell–Yan plus one jet, about 250× MG5aMC; for $gg \to t\bar t gg$, where the matrix element dominates, the throughput ratio "approaches unity" ([MadSpace](https://arxiv.org/html/2602.06895v2)).
- **Neural importance sampling beats VEGAS where VEGAS is weakest.** "MadNIS, Ready for Production at LO" (Oct 14, 2026) measured unweighting efficiencies of 0.64 / 0.38 / 0.160 against VEGAS's 0.095 / 0.015 / 0.0016 for $t\bar t$ + 1 / 2 / 3 jets, factors of 6.7, 25 and 100. Training breaks even with VEGAS at about $9\times10^6$, $1.5\times10^5$ and $6\times10^3$ events respectively, and for one jet "VEGAS is already efficient, so only large samples benefit" ([MadNIS LO](https://arxiv.org/pdf/2610.17177)). "MadNIS at NLO" (Mar 2026, revised Nov 12, 2026) extends the approach to next-to-leading order with surrogate amplitudes ([MadNIS NLO](https://arxiv.org/abs/2603.22407)).
- **The open question is the middle ground.** At low dimension or low multiplicity, VEGAS with good analytic mappings is cheap and already efficient, and the GPU's job is raw throughput; at high multiplicity, a learned sampler's training cost is quickly repaid. Choosing between them per process is now an automatic decision inside generators like MadSpace rather than a research question ([MadSpace](https://arxiv.org/html/2602.06895v2), [MadNIS LO](https://arxiv.org/pdf/2610.17177)).

## ***Trade-offs & Open Problems***
---
*GPU VEGAS loses accuracy when the integrand's structure is not axis-aligned or the per-iteration statistics are too thin, and loses throughput when the integrand is expensive, the batch is small, or the serial refit and host round trips dominate.*

**Where accuracy is lost**

| Failure | Why | Mitigation |
|---|---|---|
| Diagonal ridges, several peaks on a diagonal | A separable map "will generally have difficulty handling large structures aligned along diagonals", and creates "phantom" peaks where samples are wasted ([Lepage 2021](https://arxiv.org/pdf/2009.05112)) | VEGAS+ stratification; a variable change that aligns peaks with axes; multi-channel or learned samplers |
| High $D$ with modest $N_{ev}$ | Stratification needs $N_{ev} \geq 2^{D+2}$, so it is off below $1.3\times10^8$ at $D = 25$ ([Lepage 2021](https://arxiv.org/pdf/2009.05112)) | `vegas.restratify` for a few important directions ([Zenodo](https://zenodo.org/records/18395234)) |
| Many small iterations | Weighted-average bias $\propto 1/N_{ev}$, unreliable $\chi^2$ ([Lepage 2021](https://arxiv.org/pdf/2009.05112)) | Fewer, larger iterations; freeze the grid ($\alpha = 0$) and take an unweighted average |
| Grid oscillation | Over-aggressive refit on spiky integrands | Lower $\alpha$ (Lepage used 0.2 on one example) |
| Run-to-run differences | Floating-point atomics add in a different order each run, so the refit and hence the next iteration's samples change | Fixed-order block reductions or reproducible sums ([[Reproducible Floating-Point Summation]], [[Deterministic Control Flow from Floating-Point Reductions]]) |
| Single-precision accumulation | Summing $10^8$ weights in FP32 loses digits; torchquad supports both precisions ([torchquad](https://joss.theoj.org/papers/10.21105/joss.03439.pdf)), cuVegas keeps double and lists mixed precision as future work ([cuVegas](https://arxiv.org/html/2408.09229v1)) | FP64 accumulators even with FP32 integrands |

**Where throughput is lost**

- **The integrand dominates.** For closed-form test integrands, evaluation is usually under 1% of m-Cubes' runtime and at most 18% ([m-Cubes](https://arxiv.org/pdf/2202.01753)); for physics matrix elements it is the opposite, and the sampler's speedup disappears ($gg \to t\bar t gg$ in MadSpace) ([MadSpace](https://arxiv.org/html/2602.06895v2)).
- **Small batches.** `vegas`'s GPU integrand "is just as fast as the GPU versions when `N=1`", the case where the batch is too small to fill the device ([docs](https://vegas.readthedocs.io/en/stable/compiled_integrands.html)). Per-iteration launch and transfer costs dominate small $N_{ev}$; cuVegas measured about 350 ms of context initialization per GPU ([cuVegas](https://arxiv.org/html/2408.09229v1)).
- **Imbalanced hypercubes.** Adaptive $n_h$ produces hot hypercubes; a thread-per-hypercube kernel serializes them, and even cuVegas falls back to the CPU for the mapping step when one hypercube takes too large a share ([cuVegas](https://arxiv.org/html/2408.09229v1)).
- **Dimension scaling.** cuVegas reports kernel time growing faster than linearly with dimension, and 0.85 parallel efficiency on 8 GPUs ([cuVegas](https://arxiv.org/html/2408.09229v1)). Memory for VegasFlow and torchquad ran out on cuVegas's Asian-option and path-integral cases.
- **Portability cost.** m-Cubes' Kokkos kernels were 9–17% slower than CUDA on a V100 (though faster end to end because of other overheads), and its overhead grew to 20–50% on more compute-intensive cases ([m-Cubes](https://arxiv.org/pdf/2202.01753)).

**Open problems**

- Error bars you can trust at low sample counts per hypercube (2 samples give a very noisy $\sigma_h$).
- Combining VEGAS maps with [[Quasi-Monte Carlo on GPUs|randomized QMC]] point sets inside each hypercube, for smooth integrands where QMC's faster convergence would apply.
- When to switch from VEGAS to a learned sampler automatically, counting training time ([MadNIS LO](https://arxiv.org/pdf/2610.17177)).
- A deterministic GPU VEGAS whose grid, and therefore answer, does not depend on atomic ordering.

## ***Resources***
---
*Lepage's 2021 paper is the reference for the algorithm; m-Cubes and cuVegas are the two serious CUDA designs; MadSpace and MadNIS show where the field is going.*

**Algorithm**
- G. P. Lepage, "Adaptive multidimensional integration: VEGAS enhanced", J. Comput. Phys. 2021 ([arXiv 2009.05112](https://arxiv.org/pdf/2009.05112)): the map, the refit, VEGAS+ stratification, iteration averaging and bias, failure cases.
- `vegas` documentation, "Compiled Integrands for Speed; GPUs" ([vegas.readthedocs.io](https://vegas.readthedocs.io/en/stable/compiled_integrands.html)) and the 6.4.1 release record ([Zenodo](https://zenodo.org/records/18395234)).
- G. P. Lepage, "A new algorithm for adaptive multidimensional integration", J. Comput. Phys. 27 (1978): the original VEGAS, cited via the 2021 paper (not fetched this run).

**GPU implementations**
- Sakiotis et al., "m-Cubes: An efficient and portable implementation of multi-dimensional integration for GPUs" ([arXiv 2202.01753](https://arxiv.org/pdf/2202.01753)).
- Tolotti, Jnini, Vella, Passerone, "cuVegas: Accelerate Multidimensional Monte Carlo Integration through a Parallelized CUDA-based Implementation of the VEGAS Enhanced Algorithm" ([arXiv 2408.09229](https://arxiv.org/html/2408.09229v1)).
- Carrazza and Cruz-Martinez, "VegasFlow: accelerating Monte Carlo simulation across multiple hardware platforms" ([arXiv 2002.12921](https://ar5iv.labs.arxiv.org/html/2002.12921)).
- Gómez, Toftevaag, Meoni, "torchquad: Numerical Integration in Arbitrary Dimensions with PyTorch", JOSS 6(64) 3439, 2021 ([JOSS](https://joss.theoj.org/papers/10.21105/joss.03439.pdf)).
- Kanzaki, "Monte Carlo integration on GPU" (gVEGAS) ([arXiv 1010.2107](https://arxiv.org/html/1010.2107.pdf)); the page could not be read this run (fetch limit), so only its existence and m-Cubes' comparison are used here.
- Sakiotis et al., PAGANI, SC 2021 ([arXiv 2104.06494](https://arxiv.org/pdf/2104.06494)): deterministic adaptive cubature for comparison.

**Event generation and learned samplers**
- Heimel, Mattelaer, Winterhalder, "MadSpace – Event Generation for the Era of GPUs and ML" ([arXiv 2602.06895](https://arxiv.org/html/2602.06895v2)).
- Heimel, Mattelaer, Massaro, Winterhalder, "MadNIS, Ready for Production at LO" ([arXiv 2610.17177](https://arxiv.org/pdf/2610.17177)).
- De Crescenzo et al., "MadNIS at NLO" ([arXiv 2603.22407](https://arxiv.org/abs/2603.22407)).

## ***Related Notes***
---
*The neighbours are the other integration notes (QMC, lattices, deterministic adaptive cubature) and the GPU primitives a VEGAS iteration is built from.*

- [[Quasi-Monte Carlo on GPUs]] — Non-adaptive low-discrepancy sampling; better for smooth integrands, no adaptation to peaks.
- [[Rank-1 Lattice Rules and Higher-Order Nets on GPUs]] — Lattice integrators that loop-integral codes use instead of VEGAS, with GPU vs VEGAS timings.
- [[Median Lattice Rules and Random Generating Vectors]] — Robust lattice rules without a tuned generating vector.
- [[Bayesian Cubature and Probabilistic Error Bars for QMC]] — Other ways to attach an error bar to a cubature estimate.
- [[Fast Kernel Methods on Lattices and Digital Nets]] — Kernel-based alternatives on structured point sets.
- [[Recursive and Adaptive Algorithms on GPUs]] — PAGANI, deterministic adaptive cubature, and breadth-first refinement on GPUs.
- [[Random Number Generation on GPUs]] — Philox and other counter-based generators for per-thread samples.
- [[Parallel Reduction and Scan]] — Iteration estimates and the scan that assigns samples to hypercubes.
- [[Segmented Reductions and Sorts on GPUs]] — Per-hypercube variance sums and load-balanced search.
- [[CUDA Memory Model and Atomics]] — The scatter-adds into the axis histograms.
- [[Shared Memory and Bank Conflicts]] — Privatized per-block histograms.
- [[Reproducible Floating-Point Summation]] — Order-independent sums for reproducible grids.
- [[Deterministic Control Flow from Floating-Point Reductions]] — How rounding in a reduction can change which samples the next iteration draws.
- [[Streams, Events and Async Execution]] — Running the refit on its own high-priority stream.
- [[CUDA Graphs]] — Capturing the fixed per-iteration launch sequence once the grid is frozen.
- [[Numba and CuPy]] — Python routes to GPU integrands.
- [[Monte Carlo Option Pricing on GPUs]] — Planned: Asian options, one of cuVegas's test problems.
- [[Neural Importance Sampling on GPUs]] — Planned: normalizing-flow samplers (MadNIS) that replace the VEGAS map.
- [[Multi-Channel Phase-Space Integration on GPUs]] — Planned: channel weights and per-channel grids in GPU event generators.
- [[GPU Histogram and Scatter-Add Kernels]] — Planned: privatized histograms and atomic contention.
- [[Batched Adaptive ODE Solvers on GPUs]] — Another adaptive method on GPUs whose decisions come from per-instance error estimates.
