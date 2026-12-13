---
tags:
  - gpu-programming
  - libraries
  - quasi-monte-carlo
  - sobol
  - curand
  - curanddx
  - monte-carlo
  - cuda
aliases:
  - QMC on GPUs
  - Sobol on GPUs
  - Scrambled Sobol
  - Randomized Quasi-Monte Carlo
  - RQMC
status: complete
sources:
  - https://docs.nvidia.com/cuda/curand/host-api-overview.html
  - https://docs.nvidia.com/cuda/curand/device-api-overview.html
  - https://docs.nvidia.com/cuda/developer-preview/13.4/curand/curand/group__HOST.html
  - https://docs.nvidia.com/cuda/curanddx/
  - https://docs.nvidia.com/cuda/curanddx/examples/sobol.html
  - https://turing.une.edu.au/~cosc330/lectures/cuda-samples/Samples/5_Domain_Specific/SobolQRNG/sobol_gpu.cu
  - https://core.ac.uk/download/29195013.pdf
  - https://arxiv.org/pdf/2608.17143
  - https://jcgt.org/published/0009/04/01/paper.pdf
  - https://arxiv.org/pdf/2311.11664
  - https://ueaeprints.uea.ac.uk/103216/1/cgvc20261017.pdf
  - https://arxiv.org/pdf/2510.02111
  - https://arxiv.org/pdf/1408.5526
  - https://raw.githubusercontent.com/pytorch/pytorch/main/torch/quasirandom.py
  - https://botorch.readthedocs.io/en/latest/_modules/botorch/sampling/normal.html
  - https://arxiv.org/pdf/2502.14256
  - https://developer.blender.org/rBa06c9b5ca83
  - https://developer.blender.org/rBb0cc8e8ddec3f1771b69234860b40511be975039
  - https://rocm.docs.amd.com/projects/rocRAND/en/latest/conceptual/programmers-guide.html
  - https://forums.developer.nvidia.com/t/early-cuda-port-of-our-sota-sobol-generator-already-beats-curanddx-2-3x-on-a-tesla-t4/384620
created: 2026-11-29
updated: 2026-12-13
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Monte Carlo Error vs Discrepancy|Monte Carlo Error vs Discrepancy]]
    - [[#Digital Nets and the Sobol' Sequence|Digital Nets and the Sobol' Sequence]]
    - [[#Worked Example - The First Eight 2D Sobol' Points|Worked Example: The First Eight 2D Sobol' Points]]
    - [[#Randomized QMC and Error Bars|Randomized QMC and Error Bars]]
    - [[#Effective Dimension - Why QMC Works in 1000 Dimensions|Effective Dimension: Why QMC Works in 1000 Dimensions]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The QMC Pipeline on a GPU|The QMC Pipeline on a GPU]]
    - [[#A Gray-Code Sobol' Kernel|A Gray-Code Sobol' Kernel]]
    - [[#cuRAND Host API|cuRAND Host API]]
    - [[#cuRAND Device API and cuRANDDx|cuRAND Device API and cuRANDDx]]
    - [[#Owen Scrambling with a Hash|Owen Scrambling with a Hash]]
    - [[#From Uniforms to Paths - Inverse CDF and Brownian Bridge|From Uniforms to Paths: Inverse CDF and Brownian Bridge]]
    - [[#PyTorch, BoTorch and QMCPy|PyTorch, BoTorch and QMCPy]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Quasi-Monte Carlo replaces random sample points with points designed to fill space evenly. For smooth integrands with low effective dimension it gets an error near $1/n$ instead of Monte Carlo's $1/\sqrt{n}$, and the Sobol' sequence it usually uses is a few XORs per coordinate, which suits GPUs well.*

- **The idea.** Monte Carlo averages $f$ at $n$ random points; its error falls like $\sigma/\sqrt{n}$. Quasi-Monte Carlo (QMC) uses a **low-discrepancy** point set instead. For nice integrands the error falls close to $1/n$, and with **scrambling** (randomized QMC, RQMC) close to $n^{-3/2}$ ([Owen 2026](https://arxiv.org/pdf/2608.17143)).
- **Sobol' points are cheap.** Each coordinate is an XOR of "direction numbers" picked by the bits of the point's index. Successive points differ by one XOR (Gray-code order), and any point can be computed directly from its index, so every GPU thread can start anywhere ([NVIDIA SobolQRNG sample](https://turing.une.edu.au/~cosc330/lectures/cuda-samples/Samples/5_Domain_Specific/SobolQRNG/sobol_gpu.cu)).
- **cuRAND** ships four Sobol' generators (32/64-bit, plain/scrambled) for up to 20,000 dimensions with Joe–Kuo direction numbers; there is no seed, only direction vectors, scramble constants and an offset ([host API](https://docs.nvidia.com/cuda/curand/host-api-overview.html), [device API](https://docs.nvidia.com/cuda/curand/device-api-overview.html)). **cuRANDDx** brings the same generators into your kernel ([cuRANDDx](https://docs.nvidia.com/cuda/curanddx/)).
- **When it wins.** Integrals in finance, rendering and Bayesian optimization where a few input variables carry most of the variance. On a GPU, Xu and Ökten measured scrambled Sobol' converging at about $N^{-0.95}$ against $N^{-0.52}$ for Philox when pricing LIBOR caplets ([Xu & Ökten](https://arxiv.org/pdf/1408.5526)).
- **When it doesn't.** Discontinuous integrands, genuinely high-dimensional interactions, sample counts that are not powers of two, and anything that needs *independent* random draws (dropout, sampling tokens). Those stay with [[Random Number Generation on GPUs|pseudorandom generators]].
- **Where it is now (Nov 2026).** cuRAND v13.4 docs (Oct 12, 2026) still list the same four Sobol' variants; cuRANDDx reuses cuRAND's host tables. Owen's August 2026 review calls Sobol' with Matoušek's linear scramble, $n = 2^m$ and 10 replicates "a reasonable default" ([Owen 2026](https://arxiv.org/pdf/2608.17143)). New work is on cheaper Owen scrambling for parallel, random-access use (ART-Owen, coarse scrambling).

## ***The Problem***
---
*Monte Carlo is the most parallel algorithm there is, and also one of the slowest to converge: every extra digit of accuracy costs 100× more samples. A GPU makes each sample cheap but does nothing about that exponent.*

Monte Carlo estimates an integral over the unit cube by averaging:

$$\hat{I}_n = \frac{1}{n} \sum_{i=0}^{n-1} f(\mathbf{x}_i), \qquad \text{RMSE} = \frac{\sigma}{\sqrt{n}}$$

*In words: average the function at $n$ random points; the typical error is the function's standard deviation divided by the square root of the sample count.* The $\sqrt{n}$ does not care about dimension or smoothness, which is Monte Carlo's strength and its weakness ([Owen 2026](https://arxiv.org/pdf/2608.17143)).

| Target accuracy (σ = 1) | Monte Carlo samples |
|---|---|
| $10^{-2}$ | $10^4$ |
| $10^{-3}$ | $10^6$ |
| $10^{-4}$ | $10^8$ |

A GPU can push $10^8$ samples, but a bank pricing thousands of instruments, a renderer computing millions of pixels or a Bayesian optimizer evaluating thousands of acquisition points multiplies that by its workload. The question is whether better *points*, not more of them, can bend the curve. Random points clump and leave gaps by chance; points placed evenly on purpose do not.

Two practical constraints shape the GPU answer:

| Constraint | Why it matters on a GPU |
|---|---|
| **Random access** | Thousands of threads need to start at different points of the sequence without generating everything before them. |
| **Error bars** | A deterministic point set has no variance, so it gives no error estimate. Finance and science need one. |
| **Dimensionality** | A path-dependent option with 360 time steps is a 360-dimensional integral; rendering uses dozens of dimensions per light path. |
| **Bandwidth** | Writing $2^{20}$ points × 1,000 dimensions as floats is 4.2 GB of HBM traffic before any work is done (see [[#Where It Is Now|Where It Is Now]] for the fix). |

## ***Foundations***
---
*Five ideas carry the note: what discrepancy is and why it bounds the error, how Sobol' points are built from bits, a worked example by hand, how randomization gives back error bars, and why "dimension" in practice means effective dimension.*

### Monte Carlo Error vs Discrepancy

The **star discrepancy** $D^*$ of a point set measures the worst gap between "fraction of points inside a box anchored at the origin" and "volume of that box". The Koksma–Hlawka inequality turns it into an error bound:

$$\left| \hat{I}_n - I \right| \le V_{HK}(f) \cdot D^*(\mathbf{x}_0, \dots, \mathbf{x}_{n-1})$$

*In words: error ≤ (how wiggly the function is) × (how unevenly the points are spread).* Good constructions have $D^* = O\!\left((\log n)^{d-1}/n\right)$ in $d$ dimensions, so for integrands of bounded variation QMC reaches $O(n^{-1+\epsilon})$ ([Owen 2026](https://arxiv.org/pdf/2608.17143)).

| Method | RMSE for smooth $f$ | Error estimate? |
|---|---|---|
| Monte Carlo | $\sigma n^{-1/2}$ | Yes, from the sample variance |
| QMC (deterministic Sobol') | $O(n^{-1+\epsilon})$ | No |
| RQMC, random digital shift | about $O(n^{-1})$ | Yes, from replicates |
| RQMC, Owen (nested uniform) scrambling | $O(n^{-3/2+\epsilon})$ | Yes, from replicates |

Sources: [Owen 2026](https://arxiv.org/pdf/2608.17143) for MC, QMC and Owen scrambling; [Burley 2020](https://jcgt.org/published/0009/04/01/paper.pdf) for the digit-scrambled ("random digital shift") rate.

What that means in digits, idealized with every constant set to 1 and log factors ignored:

```mermaid
xychart-beta
    title "Correct digits vs sample count (idealized rates, constants = 1)"
    x-axis "log2(n)" [10, 12, 14, 16, 18, 20]
    y-axis "-log10(error)" 0 --> 10
    line [1.5, 1.8, 2.1, 2.4, 2.7, 3.0]
    line [3.0, 3.6, 4.2, 4.8, 5.4, 6.0]
    line [4.5, 5.4, 6.3, 7.2, 8.1, 9.0]
```

*Bottom line Monte Carlo ($n^{-1/2}$), middle QMC ($n^{-1}$), top scrambled RQMC ($n^{-3/2}$). At $n = 2^{20} \approx 10^6$ the three give about 3, 6 and 9 digits if the rates held with constant 1. They rarely hold that cleanly; the point is the slope.*

**Worked example, and the catch.** With $n = 2^{20}$ and $d = 10$: $(\ln n)^{d-1}/n = 13.86^9 / 1.05\times10^6 \approx 1.8 \times 10^4$. The "error bound" is bigger than any integral on the unit cube, so the theory is vacuous at this size, yet QMC often wins in 10 or even 300 dimensions in practice. The reason is [[#Effective Dimension - Why QMC Works in 1000 Dimensions|effective dimension]], below.

### Digital Nets and the Sobol' Sequence

A **$(t, m, d)$-net in base 2** is a set of $2^m$ points such that every "elementary box" of volume $2^{t-m}$ (each side a dyadic interval $[a/2^k, (a+1)/2^k)$) contains exactly $2^t$ points. $t = 0$ is perfect stratification. A **$(t, d)$-sequence** is an infinite sequence whose every aligned block of $2^m$ points is a $(t, m, d)$-net ([Owen 2026](https://arxiv.org/pdf/2608.17143)).

The **Sobol' sequence** builds such a sequence one dimension at a time:

1. Pick a primitive polynomial over GF(2) of degree $s$ for dimension $j$, with coefficients $a_1, \dots, a_{s-1}$.
2. Choose initial odd integers $m_1, \dots, m_s$ (with $m_k < 2^k$). The rest follow from the recurrence ([Joe & Kuo 2008](https://core.ac.uk/download/29195013.pdf), Eq. 2.2):

$$m_k = 2a_1 m_{k-1} \oplus 2^2 a_2 m_{k-2} \oplus \cdots \oplus 2^{s-1}a_{s-1} m_{k-s+1} \oplus 2^s m_{k-s} \oplus m_{k-s}$$

3. The **direction numbers** are $v_k = m_k / 2^k$, stored as 32-bit integers $V_k = m_k \cdot 2^{32-k}$.
4. Point $i$ in dimension $j$ is the XOR of the $V_k$ selected by the bits $i_1, i_2, \dots$ of $i$:

$$x_{i} = i_1 V_1 \oplus i_2 V_2 \oplus \cdots \oplus i_{32} V_{32}$$

*In words: each bit of the point's index switches one fixed 32-bit pattern on or off, and the coordinate is the XOR of the patterns that are on. No multiplication, no division, no state.*

The **Antonov–Saleev Gray-code trick** reorders the points so that consecutive points differ in one bit of the (Gray-coded) index: $x_{n+1} = x_n \oplus V_c$, where $c$ is the position of the lowest zero bit of $n$. Any aligned block of $2^m$ points is the same *set* in either order, so the net property survives ([Joe & Kuo 2008](https://core.ac.uk/download/29195013.pdf); [NVIDIA sample](https://turing.une.edu.au/~cosc330/lectures/cuda-samples/Samples/5_Domain_Specific/SobolQRNG/sobol_gpu.cu)).

**Where the direction numbers come from.** The quality of dimension $j$ against dimension $j'$ depends entirely on the initial $m_k$. Joe and Kuo searched them to optimize the $t$-values of **two-dimensional projections**, keeping "Property A" up to 1,111 dimensions; using all primitive polynomials up to degree 18 gave **21,201 dimensions** ([Joe & Kuo 2008](https://core.ac.uk/download/29195013.pdf)). Their "new-joe-kuo-6.21201" table is what cuRAND (capped at 20,000) and PyTorch load.

### Worked Example - The First Eight 2D Sobol' Points

Dimension 1 uses $m_k = 1$ for every $k$, so $v_k = 2^{-k}$: $v_1 = 0.5,\ v_2 = 0.25,\ v_3 = 0.125$.

Dimension 2 uses the polynomial $x + 1$ ($s = 1$, $m_1 = 1$), so $m_k = 2m_{k-1} \oplus m_{k-1}$: $m = 1, 3, 5$, giving $v_1 = 0.5$ (binary 0.1), $v_2 = 0.75$ (0.11), $v_3 = 0.625$ (0.101).

Gray-code generation, starting from $x_0 = (0, 0)$:

| $n$ | Lowest zero bit of $n-1$ | XOR with | Dim 1 | Dim 2 |
|---|---|---|---|---|
| 0 | — | — | 0 | 0 |
| 1 | bit 1 | $v_1$ | 0.5 | 0.5 |
| 2 | bit 2 | $v_2$ | 0.75 | 0.25 |
| 3 | bit 1 | $v_1$ | 0.25 | 0.75 |
| 4 | bit 3 | $v_3$ | 0.375 | 0.375 |
| 5 | bit 1 | $v_1$ | 0.875 | 0.875 |
| 6 | bit 2 | $v_2$ | 0.625 | 0.125 |
| 7 | bit 1 | $v_1$ | 0.125 | 0.625 |

The third point ($n = 2$) is exactly what PyTorch's docstring prints as the third row of `SobolEngine(dimension=5).draw(3)`, which starts `0.75, 0.25` ([torch/quasirandom.py](https://raw.githubusercontent.com/pytorch/pytorch/main/torch/quasirandom.py)).

*Check the stratification yourself:* the first 4 points put one point in each quadrant. The 8 points put exactly one point in each of the 8 boxes "x-half × y-quarter" and in each of the 8 boxes "x-quarter × y-half"; that is a $(0, 3, 2)$-net. Eight random points would leave some boxes empty and double up others.

### Randomized QMC and Error Bars

Deterministic points have no variance, so there is nothing to estimate an error from. **Randomized QMC** applies a random transformation that keeps the net structure but makes each point uniformly distributed. Then $R$ independent randomizations give $R$ unbiased estimates, and their spread is the error bar ([Owen 2026](https://arxiv.org/pdf/2608.17143)):

$$\hat{I} = \frac{1}{R}\sum_{r=1}^{R} \hat{I}^{(r)}, \qquad \widehat{\mathrm{Var}}(\hat{I}) = \frac{1}{R(R-1)} \sum_{r=1}^{R} \left(\hat{I}^{(r)} - \hat{I}\right)^2$$

*In words: run the whole QMC estimate $R$ times with independent scrambles, average the answers, and use how much they disagree as the uncertainty.* Owen's "reasonable default" is Sobol' points with Matoušek's (1998) scramble, i.e. LMS plus a digital shift, at $n = 2^m$ and $R = 10$ replicates ([Owen 2026](https://arxiv.org/pdf/2608.17143)).

| Randomization | What it does | Cost | Rate (smooth $f$) |
|---|---|---|---|
| **Random digital shift** | XOR every coordinate with one random word per dimension | 1 XOR | ≈ $n^{-1}$ |
| **Linear matrix scramble (LMS) + shift** | Multiply the digit vector by a random lower-triangular binary matrix, then shift | Done once on the direction numbers | Cheap stand-in for Owen ([QMCPy](https://arxiv.org/pdf/2502.14256)) |
| **Owen / nested uniform scrambling (NUS)** | Permute each digit depending on all digits before it | A tree of random bits, or a hash | $n^{-3/2+\epsilon}$ |
| **Cranley–Patterson rotation** (lattices) | Add a random vector mod 1 | 1 add | Does not improve the lattice rate ([Owen 2026](https://arxiv.org/pdf/2608.17143)) |

Owen scrambling also has a safety net: for any square-integrable $f$, its variance is at most a constant ("gain coefficient") times the Monte Carlo variance; for $t = 0$ nets that constant is about $e \approx 2.72$ ([Burley 2020](https://jcgt.org/published/0009/04/01/paper.pdf)), though for Sobol' in many dimensions the gain coefficients can grow exponentially with dimension ([Owen 2026](https://arxiv.org/pdf/2608.17143)).

### Effective Dimension - Why QMC Works in 1000 Dimensions

Write $f$ as a sum of pieces that each depend on a subset of the variables (its ANOVA decomposition). If almost all the variance sits in pieces involving the **first few variables** (truncation sense) or **few variables at a time** (superposition sense), the integrand has low **effective dimension**. Those are the cases where QMC's evenly spread low-dimensional projections pay off ([Owen 2026](https://arxiv.org/pdf/2608.17143)).

This is why problem formulation matters as much as the point set. The first Sobol' dimensions are the best ones, so you feed them the most important variables. In path simulation that means a **Brownian bridge** or **principal components** construction, which puts most of the variance of the path into the first few inputs ([Owen 2026](https://arxiv.org/pdf/2608.17143), citing Moskowitz & Caflisch 1996). See [[#From Uniforms to Paths - Inverse CDF and Brownian Bridge|How It Works]].

## ***How We Got Here***
---
*QMC is older than GPUs by forty years. The GPU chapter is about making the points random-access, putting them in libraries, and making scrambling cheap enough to do on the fly.*

```mermaid
timeline
    title Quasi-Monte Carlo, from theory to GPU kernels
    1967 : Sobol' defines his sequences
    1979-1988 : Antonov-Saleev Gray-code update : Bratley-Fox implementation
    1997-1998 : Owen scrambling and its variance theory
    2003-2008 : Joe-Kuo direction numbers, 1,111 dims (2003) then 21,201 dims with good 2D projections (2008)
    2010s : cuRAND ships Sobol' 32/64, plain and scrambled : NVIDIA SobolQRNG CUDA sample : GPU RQMC for finance (Xu-Okten)
    2020 : Burley's hash-based Owen scrambling for rendering
    2023 : ART-Owen random-access scrambling (KAUST, NVIDIA)
    2025-2026 : cuRANDDx Sobol' in MathDx : coarse scrambling : Owen RQMC review : generalized ART-Owen
```

- **The math (1967–1998).** Sobol' gave the construction; Antonov and Saleev the one-XOR update; Bratley and Fox a widely used implementation, which NVIDIA's own CUDA sample still cites as its derivation ([sample](https://turing.une.edu.au/~cosc330/lectures/cuda-samples/Samples/5_Domain_Specific/SobolQRNG/sobol_gpu.cu)). Owen's scrambling and its variance analysis (1997–1998) turned QMC into an unbiased method with error bars and a better rate; PyTorch's `SobolEngine` cites Owen's 1998 "Scrambling Sobol and Niederreiter-Xing points" ([source](https://raw.githubusercontent.com/pytorch/pytorch/main/torch/quasirandom.py)).
- **Direction numbers (1988–2008).** Bratley and Fox's implementation handled dimensions "up to 40"; Joe and Kuo extended it to 1,111 dimensions in 2003. Their 2008 search over primitive polynomials up to degree 18 gave 21,201 dimensions tuned for two-dimensional projections ([Joe & Kuo](https://core.ac.uk/download/29195013.pdf)); it became the default table everywhere.
- **GPU libraries (2010s).** cuRAND added Sobol' alongside its pseudorandom generators, with the `QUASI_DEFAULT` dimension-major layout and the JOEKUO6 tables ([host API reference](https://docs.nvidia.com/cuda/developer-preview/13.4/curand/curand/group__HOST.html)). AMD's rocRAND mirrors the same four Sobol' variants and ordering ([rocRAND guide](https://rocm.docs.amd.com/projects/rocRAND/en/latest/conceptual/programmers-guide.html)). Finance groups moved RQMC pricing to GPUs; Xu and Ökten's GTX 670 study is a representative example ([arXiv 1408.5526](https://arxiv.org/pdf/1408.5526)).
- **Rendering (2020–2023).** Path tracers need random access to samples (any pixel, any sample index, in any order). Burley's hash-based Owen scrambling made that cheap ([JCGT 2020](https://jcgt.org/published/0009/04/01/paper.pdf)). Blender Cycles added it as a "Sobol-Burley" pattern, which reduced noise in some scenes but was slower, "particularly on the CPU" ([commit](https://developer.blender.org/rBa06c9b5ca83)); Cycles later replaced its default pretabulated 2D PMJ02 pattern with pretabulated 4D Sobol' because "Sobol allows us to naturally extend to more dimensions" ([commit](https://developer.blender.org/rBb0cc8e8ddec3f1771b69234860b40511be975039)); ART-Owen (Ahmed, Pharr, Wonka) gave full control of the scrambling tree with random access ([arXiv 2311.11664](https://arxiv.org/pdf/2311.11664)).

## ***How It Works***
---
*On a GPU, a QMC estimate is an index-to-point map (Gray code plus XORs), an optional scramble (one XOR or a hash), a transform to the distribution you need, the integrand, and a reduction, repeated for a handful of independent scrambles.*

### The QMC Pipeline on a GPU

```mermaid
flowchart LR
    subgraph T["Per thread, fused in one kernel"]
        direction LR
        i[point index i] --> g["Gray code g = i ^ (i >> 1)"]
        g --> x["XOR direction numbers V_k for set bits of g"]
        x --> s["Scramble: XOR shift or Owen hash (replicate r)"]
        s --> u["u in [0,1)^d"]
        u --> z["Inverse normal CDF, Brownian bridge"]
        z --> f["Integrand f (payoff, radiance, acquisition)"]
    end
    f --> red["Block and grid reduction"]
    red --> est["Estimate for replicate r"]
    est --> out["Mean and error bar over R replicates"]
```

The reduction step is a standard [[Parallel Reduction and Scan|parallel reduction]]. Fusing everything into one kernel avoids writing points to HBM at all ([[Kernel Fusion]]).

### A Gray-Code Sobol' Kernel

A minimal kernel that writes $n$ points of $d$ dimensions in the cuRAND layout (all of dimension 0, then all of dimension 1, ...):

```cuda
__global__ void sobol32(const unsigned* dirs,   // [d][32] direction numbers
                        float* out,             // [d][n] output, dimension-major
                        unsigned n, unsigned offset) {
    __shared__ unsigned v[32];
    unsigned d = blockIdx.y;                       // one grid row per dimension
    if (threadIdx.x < 32) v[threadIdx.x] = dirs[d * 32 + threadIdx.x];
    __syncthreads();
    for (unsigned i = blockIdx.x * blockDim.x + threadIdx.x; i < n;
         i += gridDim.x * blockDim.x) {
        unsigned idx = i + offset;
        unsigned g = idx ^ (idx >> 1);             // Gray code of the index
        unsigned x = 0;
        while (g) {                                // XOR V_k for each set bit
            x ^= v[__ffs(g) - 1];
            g &= g - 1;                            // clear lowest set bit
        }
        out[d * n + i] = x * 0x1p-32f;             // scale to [0, 1)
    }
}
```

Line by line:

- **`dirs`, `out`:** the 32 direction numbers per dimension come from a table (cuRAND hands you one); output is dimension-major, so consecutive threads write consecutive floats and the stores are coalesced ([[Memory Coalescing]]).
- **`__shared__ unsigned v[32]`:** the block's 32 direction numbers live in [[Shared Memory and Bank Conflicts|shared memory]]. Every thread reads them repeatedly, so one global load per block is enough.
- **`blockIdx.y` as dimension:** dimensions are independent, so a 2D grid gives one row of blocks per dimension, as NVIDIA's sample does ([sample](https://turing.une.edu.au/~cosc330/lectures/cuda-samples/Samples/5_Domain_Specific/SobolQRNG/sobol_gpu.cu)).
- **Grid-stride loop:** each thread handles indices $i$, $i + \text{stride}$, ...; `offset` lets a later launch continue the sequence where an earlier one stopped.
- **`g = idx ^ (idx >> 1)`:** the Gray code of the index. Computing the point from $g$ directly means no thread depends on any other thread's previous point.
- **The `while` loop:** `__ffs` finds the lowest set bit, the XOR adds that direction number, and `g &= g - 1` clears the bit. A 20-bit index has about 10 set bits on average, so about 10 shared-memory reads and XORs per coordinate. The trip count varies per thread, a small source of [[Warp Divergence and Warp-Level Primitives|warp divergence]].
- **`x * 0x1p-32f`:** multiply by $2^{-32}$ to map the 32-bit integer to $[0, 1)$. Note that $x_0 = 0$ is a legitimate point; an inverse CDF must handle it.

NVIDIA's production sample removes the per-point loop: once a thread has its first point, it jumps by a power-of-two stride using **two** XORs, because over a stride of $2^b$ every lower direction number is applied an even number of times and cancels, leaving $V_{b}$ and one higher $V_c$ ([sample comments](https://turing.une.edu.au/~cosc330/lectures/cuda-samples/Samples/5_Domain_Specific/SobolQRNG/sobol_gpu.cu)). That makes generation essentially free compared with the store.

### cuRAND Host API

The host API fills a device buffer with a library kernel ([host API](https://docs.nvidia.com/cuda/curand/host-api-overview.html), [reference](https://docs.nvidia.com/cuda/developer-preview/13.4/curand/curand/group__HOST.html)):

```cuda
curandGenerator_t gen;
curandCreateGenerator(&gen, CURAND_RNG_QUASI_SCRAMBLED_SOBOL32);
curandSetQuasiRandomGeneratorDimensions(gen, 360);   // 1 to 20000
curandSetGeneratorOffset(gen, 0);                    // skip ahead in the sequence
curandGenerateUniform(gen, d_u, 360 * (1u << 16));   // 2^16 points of 360 dims
```

- **`CURAND_RNG_QUASI_SCRAMBLED_SOBOL32`:** one of four quasirandom types (`SOBOL32`, `SCRAMBLED_SOBOL32`, `SOBOL64`, `SCRAMBLED_SOBOL64`); the default quasirandom type is Sobol32. 64-bit types need `curandGenerateLongLong` for raw integers.
- **Dimensions:** "Legal values for `num_dimensions` are 1 to 20000."
- **Count:** must be a multiple of the dimension count; the output is $n/d$ results from dimension 1, then $n/d$ from dimension 2, and so on. Several short calls give the same $d$-dimensional *vectors* as one long call, but not the same memory layout.
- **No seed.** Quasirandom generators have direction vectors, scramble constants and an offset only.

The tables behind it are public: `curandGetDirectionVectors32/64` returns 32 (or 64) direction numbers per dimension from `CURAND_DIRECTION_VECTORS_32_JOEKUO6` or its `SCRAMBLED_` counterpart, and `curandGetScrambleConstants32/64` returns one constant per dimension ([reference](https://docs.nvidia.com/cuda/developer-preview/13.4/curand/curand/group__HOST.html)).

*What "scrambled" means here (this note's reading of the API):* cuRAND's scrambled Sobol' uses a fixed table of scrambled direction vectors and a fixed per-dimension starting value; with no seed, every run gives the same points. It improves the point set but is not a randomization you can replicate. For RQMC error bars you add your own per-replicate random digital shift (XOR a random 32-bit word per dimension), or your own Owen scramble.

### cuRAND Device API and cuRANDDx

The **device API** gives each thread a Sobol' state for **one dimension**: `curand_init` takes the 32 (or 64) direction numbers, an offset and, for scrambled types, `scramble_c`, "the initial value of the scrambled sequence". "There is no seed parameter, only direction vectors and offset." `skipahead` jumps the state. A 3-dimensional problem keeps three states per thread, and NVIDIA's sphere-volume example uses dimensions `3*id`, `3*id+1` and `3*id+2` ([device API](https://docs.nvidia.com/cuda/curand/device-api-overview.html)).

**Quasirandom normals use the inverse CDF**, not Box–Muller: "The normal distribution functions for quasirandom generation use the inverse cumulative density function to preserve the dimensionality of the quasirandom sequence" ([device API](https://docs.nvidia.com/cuda/curand/device-api-overview.html)). Box–Muller would mix two coordinates into each normal and smear the stratification.

**cuRANDDx** ([[Device-Side Math Libraries (MathDx)|MathDx]]) replaces the device API, which its docs call "out-dated and no longer being updated", and lists "32- and 64-bit SOBOL and Scrambled SOBOL quasirandom generators" ([cuRANDDx](https://docs.nvidia.com/cuda/curanddx/)). Its Sobol' example ([source](https://docs.nvidia.com/cuda/curanddx/examples/sobol.html)):

```cuda
using RNG = decltype(curanddx::Generator<curanddx::scrambled_sobol64>() +
                     curanddx::SM<800>() + curanddx::Thread());
// host: tables still come from cuRAND
curandGetDirectionVectors64(&h_dirs, CURAND_SCRAMBLED_DIRECTION_VECTORS_64_JOEKUO6);
curandGetScrambleConstants64(&h_consts);
// device, per output element:
RNG rng(dim, d_dirs, offset + index_in_dim, d_consts);
```

- **The descriptor** (`Generator<...> + SM<...> + Thread()`) fixes generator, target architecture and thread-level execution at compile time, like the other Dx libraries.
- **The tables** are fetched once on the host through cuRAND and copied to the GPU; cuRANDDx does not ship its own.
- **The constructor** takes the dimension, the tables and a position, so each thread can produce any element. The example assigns "for each dimension, tid0 generates the first number, tid1 the second number etc." and checks its output is bitwise equal to the cuRAND host generator with the same offset.

### Owen Scrambling with a Hash

Full Owen scrambling needs a random bit for every node of a binary tree over the digits, which is too much to store. Laine and Karras found a hash whose output bit $k$ depends only on input bits $\le k$ (multiplying by an even constant only moves information leftward), which is a nested uniform permutation. Owen scrambling needs the opposite direction, so Burley reverses the bits around it ([Burley 2020](https://jcgt.org/published/0009/04/01/paper.pdf), Listings 1–2, with CUDA's `__brev` for the reversal):

```cuda
__device__ unsigned lk_permute(unsigned x, unsigned seed) {
    x += seed;
    x ^= x * 0x6c50b47cu;
    x ^= x * 0xb82f1e52u;
    x ^= x * 0xc7afe638u;
    x ^= x * 0x8d22f6e6u;
    return x;
}
__device__ unsigned owen_scramble(unsigned x, unsigned seed) {
    return __brev(lk_permute(__brev(x), seed));   // reverse, permute, reverse
}
```

- **`x += seed`:** the seed picks which random permutation you get; use a different seed per dimension and per replicate.
- **`x ^= x * even_constant`:** the product of $x$ with an even number has no influence from higher bits on lower ones, so each output bit depends only on lower input bits. XORing it back keeps the map invertible.
- **`__brev`:** reversing the bits turns "depends on lower bits" into "depends on higher bits", which is what nested scrambling of the digits $0.d_1 d_2 d_3\ldots$ needs.
- **Cost:** two bit reversals, four multiplies and four XORs per coordinate, all in registers, at any sample index. That random access is what makes it fit a GPU path tracer.

Burley also scrambles the **index** with the same function before computing points, which shuffles the order of a 4-dimensional Sobol' set and decorrelates groups of dimensions reused as "padding" ([Burley 2020](https://jcgt.org/published/0009/04/01/paper.pdf)). Blender's commit gives the reason to pad instead of using high Sobol' dimensions: high-dimensional Sobol' has sampling holes that take too many samples to fill ([commit](https://developer.blender.org/rBa06c9b5ca83)).

### From Uniforms to Paths - Inverse CDF and Brownian Bridge

Most integrands want normals. With QMC, coordinate $j$ becomes one normal through the inverse CDF, $z_j = \Phi^{-1}(u_j)$, which keeps each dimension's stratification (cuRAND's choice, above).

For a Brownian path on $[0, T]$ with $2^k$ steps, the **Brownian bridge** spends the best coordinates on the biggest moves:

- $z_1$ sets the endpoint: $W(T) = \sqrt{T}\, z_1$.
- $z_2$ sets the midpoint given the ends: $W(T/2) = \tfrac{1}{2}\big(W(0) + W(T)\big) + \sqrt{T/4}\, z_2$.
- Each later coordinate fills a midpoint between two known points: for neighbours at times $s < t$, $W\!\left(\tfrac{s+t}{2}\right) = \tfrac{1}{2}\big(W(s) + W(t)\big) + \sqrt{(t-s)/4}\; z$.

*In words: first decide where the path ends, then where it is halfway, then quarter-way, and so on. Each new coordinate only adds a wiggle whose size halves in variance every level, so the first few Sobol' dimensions decide most of the outcome.* Owen notes it can make "the first few variables extremely important reducing the effective dimension" ([Owen 2026](https://arxiv.org/pdf/2608.17143)).

**Worked example.** A one-year path with 256 daily steps, $T = 1$: the endpoint's standard deviation is $\sqrt{1} = 1$; the first midpoint adds $\sqrt{1/4} = 0.5$; the next level's two midpoints add $\sqrt{1/8} \approx 0.35$ each. By level 8 a midpoint adds only $\sqrt{1/512} \approx 0.044$. An Asian option's average price leans mostly on those first few coordinates, which get the best Sobol' dimensions. With the plain step-by-step construction, every day's increment has the same standard deviation $\sqrt{1/256} = 0.0625$ and the variance is spread evenly across all 256 dimensions.

On a GPU each thread builds its path in registers or shared memory, level by level; the bridge is a fixed data-independent schedule, so there is no divergence.

### PyTorch, BoTorch and QMCPy

| Tool | Generator | Scrambling | Where it runs |
|---|---|---|---|
| `torch.quasirandom.SobolEngine` | Joe–Kuo table, `MAXDIM = 21201`, 30 bits | LMS (random lower-triangular matrix) plus random digital shift, seeded | State and draws on the CPU; result then moved by the caller ([source](https://raw.githubusercontent.com/pytorch/pytorch/main/torch/quasirandom.py)) |
| BoTorch `SobolQMCNormalSampler` | `draw_sobol_normal_samples` on SobolEngine | Scrambled, seeded | Moves base samples to the posterior's device; raises an error if $q \cdot o$ exceeds 21,201 dimensions ([source](https://botorch.readthedocs.io/en/latest/_modules/botorch/sampling/normal.html)) |
| QMCPy 2.0 | Digital nets, rank-1 lattices, Halton | LMS, digital shift, digital permutation, NUS | PyTorch versions of its [[Fast Kernel Methods on Lattices and Digital Nets|fast kernel methods]] for GPUs ([paper](https://arxiv.org/pdf/2502.14256)) |

PyTorch's draws are sequential ("the samples are dependent on the previous samples") and built on CPU tensors, so a GPU user either draws on the CPU and copies, or uses cuRAND/cuRANDDx. In Bayesian optimization the draw is small (fixed base samples reused across many acquisition evaluations), so the CPU path is rarely the bottleneck.

## ***Where It Is Now***
---
*As of late November 2026, the GPU QMC stack is stable and small: cuRAND and rocRAND for buffers, cuRANDDx for in-kernel points, CPU-side PyTorch for ML. The research action is in scrambling methods that stay random-access and cheap.*

- **cuRAND, v13.4 docs (updated Oct 12, 2026).** Four Sobol' variants, "up to 20,000 dimensions", JOEKUO6 direction vectors, dimension-major output, no seed ([host API](https://docs.nvidia.com/cuda/curand/host-api-overview.html), [reference](https://docs.nvidia.com/cuda/developer-preview/13.4/curand/curand/group__HOST.html)). No new quasirandom generator types (no Halton, no lattices, no Owen scrambling).
- **cuRANDDx.** 32/64-bit Sobol' and scrambled Sobol' in-kernel; the example still pulls tables from cuRAND's host API ([cuRANDDx](https://docs.nvidia.com/cuda/curanddx/), [example](https://docs.nvidia.com/cuda/curanddx/examples/sobol.html)). MathDx 26.10.0 ships cuRANDDx 0.2.5 (see [[Random Number Generation on GPUs]]).
- **AMD.** rocRAND (docs for ROCm Core SDK 10.2.0) has the same four Sobol' variants and a single `QUASI_DEFAULT` ordering ([rocRAND guide](https://rocm.docs.amd.com/projects/rocRAND/en/latest/conceptual/programmers-guide.html)).
- **Third-party speed claims.** A September 28, 2026 forum post reports an early CUDA port of a Sobol32 generator ("SofL") at 8.75 µs vs 20.40 µs for cuRANDDx for 65,536 points × 32 dimensions on a Tesla T4 (2.33×), with bitwise-equal output. It is a self-reported, unreviewed per-call latency, not an independent benchmark ([forum](https://forums.developer.nvidia.com/t/early-cuda-port-of-our-sota-sobol-generator-already-beats-curanddx-2-3x-on-a-tesla-t4/384620)).
- **Practice guidance.** Owen's RQMC review (arXiv 2608.17143, Aug 17, 2026) gives as "a reasonable default" Sobol' points with Matoušek's scramble, $n = 2^m$ and $R = 10$ replicates; warns that $n = 1000$ can be much worse than $1024$ and even $512$; and calls skipping the first Sobol' point "a poor practice" ([Owen 2026](https://arxiv.org/pdf/2608.17143)).
- **Scrambling research.** ART-Owen (Ahmed, Pharr, Wonka) gives random-access Owen scrambling at about 1.64× the generation time of unscrambled Sobol' on an RTX 4090, under 2% of total render time in their chair scene ([arXiv 2311.11664](https://arxiv.org/pdf/2311.11664)). Generalized ART-Owen (CGVC 2026) extends it to bases 8 and 16 and calls base 16 "slightly less GPU-friendly due to the use of 64-bit words" ([paper](https://ueaeprints.uea.ac.uk/103216/1/cgvc20261017.pdf)). Coarse scrambling (Suzuki; v2 June 2026) keeps the stronger $(0, e, d)$-sequence property with gain coefficients growing as $O(\log d)$, but is worse for one-dimensional projections ([arXiv 2510.02111](https://arxiv.org/pdf/2510.02111)).
- **Measured GPU benefit.** The cleanest public GPU comparison remains Xu & Ökten: on a GTX 670, scrambled Sobol' standard deviation fell as about $N^{-0.95}$ for LIBOR caplets and $N^{-0.86}$ for mortgage-backed securities, against about $N^{-0.5}$ for Philox and XORWOW ([arXiv 1408.5526](https://arxiv.org/pdf/1408.5526)).

**Worked example: what that slope buys.** Going from $N = 2^{16}$ to $2^{20}$ samples (16× the work), the Sobol' error shrinks by $16^{0.95} \approx 13.9\times$ and the Philox error by $16^{0.52} \approx 4.2\times$. To get Sobol's 13.9× improvement with Philox would take about $13.9^{1/0.52} \approx 158\times$ the samples instead of 16×.

**Worked example: why fuse.** Writing $2^{20}$ points × 1,000 dimensions as 4-byte floats is $4.19$ GB. At an H100's roughly 3.35 TB/s that is about 1.25 ms just to store them, and as much again to read them back. Generating each coordinate in registers costs about ten XORs and shared-memory reads, so the fused version is limited by the integrand, not the points ([[Roofline Model and Arithmetic Intensity]]).

## ***Trade-offs & Open Problems***
---
*QMC is a bet on smoothness and low effective dimension. When the bet is right it is the cheapest speedup in Monte Carlo; when it is wrong, scrambled QMC still roughly matches Monte Carlo, and plain QMC can quietly give a biased answer with no error bar.*

| Issue | What goes wrong | What people do |
|---|---|---|
| **Discontinuities and kinks** | Barrier, digital and acceptance-rejection payoffs break the smoothness QMC needs; "the acceptance-rejection decision introduces a discontinuity that diminishes the effectiveness of (R)QMC" ([Owen 2026](https://arxiv.org/pdf/2608.17143)) | Smoothing (conditional expectation, preintegration); fall back to MC for those parts |
| **High effective dimension** | "we do not expect digital nets, scrambled or otherwise, to be much better than MC on high dimensional interactions" ([Owen 2026](https://arxiv.org/pdf/2608.17143)) | Brownian bridge or PCA ordering; QMC for the first few dimensions, pseudorandom for the rest |
| **Sample counts** | The rates hold at complete nets, $n = 2^m$; "adding even one more sample may add error proportional to 1/N" ([Burley 2020](https://jcgt.org/published/0009/04/01/paper.pdf)) | Size grids so total points are $2^m$; never "skip the first point" |
| **No seed in cuRAND** | Scrambled cuRAND points are fixed, so there is no built-in way to get independent replicates | Per-replicate random digital shift or hash-based Owen scramble on top |
| **Dimension caps** | cuRAND stops at 20,000 dimensions, PyTorch at 21,201; Joe–Kuo keep Property A only to 1,111 | Padding (reuse a few good dimensions with shuffling) as renderers do |
| **Quality of high dimensions** | Some 2D projections of high Sobol' dimensions are poorly stratified; renderers report sampling holes that take very many samples to fill ([Blender](https://developer.blender.org/rBa06c9b5ca83)) | Owen scrambling, padding, better direction-number searches |
| **Normals cost** | Inverse CDF per coordinate is more expensive than Box–Muller and needs care at $u = 0$ | Fast rational approximations; clamp the zero point |
| **Gain coefficients** | Owen-scrambled Sobol' can have gain coefficients that grow exponentially with dimension ([Owen 2026](https://arxiv.org/pdf/2608.17143)) | Coarse scrambling, base-16 ART-Owen (open research) |
| **Not a general RNG** | QMC points are correlated by design; using them for dropout, token sampling or SGD shuffling is wrong | Keep [[Random Number Generation on GPUs|Philox and friends]] for anything that needs independence |
| **Determinism** | Same index, same tables, same scramble seed give bitwise-identical points on any GPU, but the sum still depends on reduction order | Fixed-order reductions ([[Deterministic and Batch-Invariant Kernels]]) |

Open problems:

- **Owen scrambling in libraries.** Neither cuRAND nor cuRANDDx offers seeded nested uniform scrambling; GPU users either write Burley's hash themselves or use LMS on the CPU (PyTorch).
- **Lattices and higher-order nets on GPUs.** Rank-1 lattices ($x_i = \{i\mathbf{a}/n + \boldsymbol{\Delta}\}$) are a multiply and a fractional part per coordinate and are easy to fuse, but no GPU vendor library ships them. GPU implementations exist outside the vendor stack: pySecDec's `qmc` and Disteval integrators (CUDA) and QMCToolsCL's OpenCL kernels; see [[Rank-1 Lattice Rules and Higher-Order Nets on GPUs]]. Choosing the generating vector at random and taking a median over several draws avoids tuning it to assumed weights; see [[Median Lattice Rules and Random Generating Vectors]].
- **Error estimation per pixel or per instrument.** Ten replicates multiply the work by ten if each is run in full; sharing work across replicates while keeping them independent is still done case by case.

## ***Resources***
---
*Primary references for the generators and tables, the scrambling papers, and the measurements quoted above.*

**NVIDIA and AMD documentation**
- [cuRAND host API overview](https://docs.nvidia.com/cuda/curand/host-api-overview.html) (updated Oct 12, 2026): Sobol' variants, 20,000 dimensions, output ordering.
- [cuRAND host API reference (13.4)](https://docs.nvidia.com/cuda/developer-preview/13.4/curand/curand/group__HOST.html): generator enums, `curandSetQuasiRandomGeneratorDimensions`, direction-vector and scramble-constant getters.
- [cuRAND device API overview](https://docs.nvidia.com/cuda/curand/device-api-overview.html): per-dimension Sobol' states, `scramble_c`, inverse-CDF normals.
- [cuRANDDx](https://docs.nvidia.com/cuda/curanddx/) and its [scrambled Sobol' example](https://docs.nvidia.com/cuda/curanddx/examples/sobol.html).
- NVIDIA CUDA sample [SobolQRNG `sobol_gpu.cu`](https://turing.une.edu.au/~cosc330/lectures/cuda-samples/Samples/5_Domain_Specific/SobolQRNG/sobol_gpu.cu) (mirror): the Gray-code stride trick.
- [rocRAND programmer's guide](https://rocm.docs.amd.com/projects/rocRAND/en/latest/conceptual/programmers-guide.html): AMD's Sobol' generators.

**Theory**
- Owen, [Randomized quasi-Monte Carlo integration](https://arxiv.org/pdf/2608.17143) (arXiv, Aug 2026): rates, replicates, sample sizes, effective dimension, Brownian bridge.
- Joe & Kuo, [Constructing Sobol' sequences with better two-dimensional projections](https://core.ac.uk/download/29195013.pdf) (SIAM J. Sci. Comput., 2008): the 21,201-dimension direction numbers.
- Suzuki, [Coarse scrambling for Sobol' and Niederreiter sequences](https://arxiv.org/pdf/2510.02111) (2025, v2 2026).
- Also cited through the sources above: Sobol' (1967), Antonov & Saleev (1979), Bratley & Fox (1988), Owen "Scrambling Sobol and Niederreiter-Xing points" (1998), Moskowitz & Caflisch (1996).

**Scrambling for parallel and rendering use**
- Burley, [Practical Hash-based Owen Scrambling](https://jcgt.org/published/0009/04/01/paper.pdf) (JCGT 2020).
- Ahmed, Pharr, Wonka, [ART-Owen Scrambling](https://arxiv.org/pdf/2311.11664) (2023).
- Ahmed & Wang, [Generalized ART-Owen Scrambling](https://ueaeprints.uea.ac.uk/103216/1/cgvc20261017.pdf) (CGVC 2026).
- Blender, [Cycles: add Sobol-Burley sampling pattern](https://developer.blender.org/rBa06c9b5ca83) and [switch from pretabulated 2D PMJ02 to pretabulated 4D Sobol](https://developer.blender.org/rBb0cc8e8ddec3f1771b69234860b40511be975039).

**Software and measurements**
- PyTorch [`torch/quasirandom.py`](https://raw.githubusercontent.com/pytorch/pytorch/main/torch/quasirandom.py) and BoTorch [`sampling/normal.py`](https://botorch.readthedocs.io/en/latest/_modules/botorch/sampling/normal.html).
- Sorokin, [QMCPy](https://arxiv.org/pdf/2502.14256): randomized low-discrepancy sequences in Python.
- Xu & Ökten, [High Performance Financial Simulation Using Randomized Quasi-Monte Carlo Methods](https://arxiv.org/pdf/1408.5526): GPU convergence rates for Sobol' vs Philox/XORWOW.
- [SofL forum post](https://forums.developer.nvidia.com/t/early-cuda-port-of-our-sota-sobol-generator-already-beats-curanddx-2-3x-on-a-tesla-t4/384620) (Sept 2026): unreviewed speed claim against cuRANDDx.

## ***Related Notes***
---
*QMC sits next to the RNG libraries it ships with and leans on the usual kernel techniques for speed.*

- [[Rank-1 Lattice Rules and Higher-Order Nets on GPUs]] — The other QMC point families: shifted lattices, tent transform, interlaced higher-order nets.
- [[Median Lattice Rules and Random Generating Vectors]] — Median of random-vector lattice estimates, robust to misspecified weights.
- [[Random Number Generation on GPUs]] — cuRAND, cuRANDDx and Philox: the pseudorandom side of the same libraries.
- [[Device-Side Math Libraries (MathDx)]] — cuRANDDx alongside cuBLASDx, cuFFTDx and cuSolverDx.
- [[Kernel Fusion]] — Generating points inside the integrand kernel instead of storing them.
- [[Parallel Reduction and Scan]] — Summing millions of integrand values into an estimate.
- [[Memory Coalescing]] — Why the dimension-major layout keeps loads and stores coalesced.
- [[Shared Memory and Bank Conflicts]] — Where the per-dimension direction numbers live.
- [[Warp Divergence and Warp-Level Primitives]] — Variable-length bit loops and how the stride trick avoids them.
- [[Roofline Model and Arithmetic Intensity]] — Generating to HBM vs generating in registers.
- [[Deterministic and Batch-Invariant Kernels]] — Bitwise-reproducible points, order-dependent sums.
- [[Stochastic Rounding on GPUs]] — A consumer of random bits that must stay pseudorandom.
- [[ROCm and HIP]] — rocRAND's Sobol' generators on AMD GPUs.
- [[Fast Kernel Methods on Lattices and Digital Nets]] — Gaussian processes and Bayesian cubature on lattices and digital nets in $O(n \log n)$.
- [[Bayesian Cubature and Probabilistic Error Bars for QMC]] — Single-sequence error bars from Gaussian processes, compared with replicate-based RQMC intervals.
- [[VEGAS and Adaptive Monte Carlo Integration on GPUs]] — The adaptive alternative: importance-sampling grids and stratification for peaked integrands.
