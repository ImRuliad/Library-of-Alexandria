---
tags:
  - gpu-programming
  - libraries
  - quasi-monte-carlo
  - lattice-rules
  - higher-order-nets
  - rqmc
  - cuda
aliases:
  - Rank-1 Lattice Rules on GPUs
  - Lattice Rules on GPUs
  - Higher-Order Digital Nets on GPUs
  - Interlaced Digital Nets
  - Randomly Shifted Lattice Rules
status: complete
sources:
  - https://arxiv.org/pdf/2608.17143
  - https://arxiv.org/pdf/2610.25331
  - https://arxiv.org/pdf/1811.11720
  - https://arxiv.org/pdf/2305.19768
  - https://arxiv.org/pdf/2502.14256
  - https://qmcsoftware.org/QMCToolsCL/
  - https://arxiv.org/pdf/2511.21915
  - https://arxiv.org/pdf/2610.10543
  - https://arxiv.org/pdf/1301.6441
  - https://arxiv.org/pdf/1710.10984
  - https://arxiv.org/html/2601.18676v1
  - https://docs.nvidia.com/cuda/curand/host-api-overview.html
  - https://rocm.docs.amd.com/projects/rocRAND/en/latest/conceptual/programmers-guide.html
created: 2026-12-12
updated: 2026-12-13
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Rank-1 Lattice Rules|Rank-1 Lattice Rules]]
    - [[#Worked Example - An 8-Point Fibonacci Lattice|Worked Example: An 8-Point Fibonacci Lattice]]
    - [[#Random Shifts and the Tent Transform|Random Shifts and the Tent Transform]]
    - [[#Extensible Lattice Sequences|Extensible Lattice Sequences]]
    - [[#Higher-Order Digital Nets by Interlacing|Higher-Order Digital Nets by Interlacing]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Fused RQMC Pipeline|The Fused RQMC Pipeline]]
    - [[#A Fused Lattice Kernel in 32-Bit Fixed Point|A Fused Lattice Kernel in 32-Bit Fixed Point]]
    - [[#Where the Generating Vector Lives|Where the Generating Vector Lives]]
    - [[#Interlaced Nets Are Just Wider Digital Nets|Interlaced Nets Are Just Wider Digital Nets]]
    - [[#Software That Does This Today|Software That Does This Today]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Rank-1 lattices and higher-order digital nets are the two quasi-Monte Carlo point families beyond plain Sobol'. On a GPU a lattice point costs one integer multiply per coordinate and its whole recipe fits in constant memory, yet no vendor library ships either family, so people write them into the integrand kernel themselves.*

- **Lattice rule.** Point $k$ is $\{k\mathbf{z}/n\}$: multiply the index by a fixed integer "generating vector" $\mathbf{z}$ and keep the fractional part. Add a random shift $\boldsymbol{\Delta}$ and repeat with several shifts to get an unbiased estimate and an error bar ([Nuyens 2026](https://arxiv.org/pdf/2610.25331)).
- **Rates.** Randomly shifted lattices give about $O(n^{-1})$; with the **tent (baker's) transform** about $O(n^{-2})$ for smooth non-periodic integrands; for smooth *periodic* integrands $O(n^{-\alpha})$ ([Nuyens 2026](https://arxiv.org/pdf/2610.25331), [Owen 2026](https://arxiv.org/pdf/2608.17143)).
- **Higher-order nets.** Interlace the binary digits of $\alpha$ coordinates of a Sobol' or polynomial-lattice net into one coordinate. Scrambled, this reaches an RMSE of $O(n^{-\min(\alpha,d)-1/2+\epsilon})$ for integrands with $\alpha$ smooth derivatives ([Goda & Dick](https://arxiv.org/pdf/1301.6441)), though Owen warns such rates "are seldom seen in difficult problems" ([Owen 2026](https://arxiv.org/pdf/2608.17143)).
- **GPU fit.** With $n = 2^m$ and radical-inverse order, a lattice coordinate is `z[j] * __brev(k) + shift` in wrapping 32-bit arithmetic: exact, stateless, random-access. A higher-order net is an ordinary XOR digital net whose 64-bit generating matrices were interlaced once on the host.
- **Where it is now (Dec 2026).** cuRAND 13.4 and rocRAND 5.2 still ship only Sobol'. GPU lattice rules live in physics integrators (pySecDec's Disteval, 3–10× faster than its predecessor Qmc) and in QMCPy's ecosystem (QMCToolsCL OpenCL kernels, PyTorch kernel methods). A 2026 analysis shows lattice sequences stopped at arbitrary $n$ can decay no faster than $O(n^{-1})$ ([Matiukha et al.](https://arxiv.org/pdf/2610.10543)).

## ***The Problem***
---
*Scrambled Sobol' is the default quasi-Monte Carlo choice, but it leaves speed on the table for very smooth integrands and costs a large table per dimension. Lattices and higher-order nets promise faster convergence with tiny tables, at the price of tuning and of more fragile assumptions.*

[[Quasi-Monte Carlo on GPUs]] covers the Sobol' path: error near $n^{-1}$, or about $n^{-3/2}$ with Owen scrambling. Two kinds of users want more:

| User | Why Sobol' is not enough |
|---|---|
| **Physics (Feynman loop integrals)** | Integrands are smooth after sector decomposition and need 8–14 digits; every extra power of $n$ is worth hours of GPU time ([Borowka et al.](https://arxiv.org/pdf/1811.11720)) |
| **Uncertainty quantification for PDEs** | Each sample is a PDE solve, so samples are expensive; smooth parametric dependence makes $n^{-2}$ or better reachable ([Kuo & Nuyens](https://arxiv.org/pdf/1710.10984)) |
| **Kernel methods and Bayesian cubature** | Lattices make shift-invariant kernel matrices circulant, so an FFT replaces an $O(n^3)$ solve ([QMCPy](https://arxiv.org/pdf/2502.14256)); see [[Fast Kernel Methods on Lattices and Digital Nets]], and [[Bayesian Cubature and Probabilistic Error Bars for QMC]] for how reliable its error bars are |
| **Low-dimensional latent models** | A randomly shifted Fibonacci lattice in 2D covers the latent square evenly with a few thousand points ([Martinez & Williams 2026](https://arxiv.org/html/2601.18676v1)) |

On a GPU the questions are concrete. Can each thread compute its point from its index alone? How much on-chip memory does the recipe need? Can the points be made inside the integrand kernel so nothing goes through HBM? And how does one get error bars from a deterministic rule? Both families answer all four well. The catch is that no vendor library does it for you: cuRAND and rocRAND list only Sobol' generators ([cuRAND 13.4](https://docs.nvidia.com/cuda/curand/host-api-overview.html), [rocRAND](https://rocm.docs.amd.com/projects/rocRAND/en/latest/conceptual/programmers-guide.html)).

## ***Foundations***
---
*Five ideas: the lattice formula and why its error is governed by Fourier coefficients, a worked 8-point example, randomization and periodization, how a lattice grows one power of two at a time, and how interlacing digits turns a net into a higher-order one.*

### Rank-1 Lattice Rules

A rank-1 lattice rule with $n$ points in $d$ dimensions is

$$\mathbf{x}_k = \left\{ \frac{k\,\mathbf{z}}{n} \right\} = \frac{(k\,\mathbf{z}) \bmod n}{n}, \qquad k = 0, \dots, n-1, \qquad Q_n(f) = \frac{1}{n}\sum_{k=0}^{n-1} f(\mathbf{x}_k)$$

*In words: pick $d$ integers $z_1,\dots,z_d$ once; the $k$-th point's $j$-th coordinate is $k z_j$ divided by $n$ with the whole part thrown away.* "A lattice rule is fully specified by the generating vector" ([Nuyens 2026](https://arxiv.org/pdf/2610.25331)). Each $z_j$ must be coprime to $n$, or the one-dimensional projection collapses to fewer than $n$ distinct values; usually $z_1 = 1$. **Korobov lattices** restrict $\mathbf{z} = (1, a, a^2, \dots, a^{d-1}) \bmod n$, so only one number is searched ([Owen 2026](https://arxiv.org/pdf/2608.17143)).

**Why it works.** Write $f$ as a Fourier series. A lattice rule integrates every frequency $\mathbf{h}$ exactly except those with $\mathbf{h}\cdot\mathbf{z} \equiv 0 \pmod n$, which it aliases onto the mean. A good $\mathbf{z}$ pushes all such $\mathbf{h} \neq 0$ to large norms, where a smooth $f$ has tiny coefficients ([Owen 2026](https://arxiv.org/pdf/2608.17143)). That is why lattices love periodic, smooth integrands.

**How $\mathbf{z}$ is found.** The **component-by-component (CBC)** construction fixes $z_1, z_2, \dots$ one at a time, each minimizing a worst-case error for a weighted function space. Fast CBC uses FFTs on a circulant structure and costs $O(d\,n\log n)$ for product weights and $O(d\,n\log n + d^2 n)$ for POD weights ([Kuo & Nuyens](https://arxiv.org/pdf/1710.10984)). The resulting vectors are published as text files (Magic Point Shop, QMC4PDE, LDData), so a GPU user loads them rather than searches.

### Worked Example - An 8-Point Fibonacci Lattice

In 2D the best lattices use consecutive Fibonacci numbers: $n = 8$, $\mathbf{z} = (1, 5)$.

| $k$ | $k \cdot 1 \bmod 8$ | $k \cdot 5 \bmod 8$ | Point |
|---|---|---|---|
| 0 | 0 | 0 | (0, 0) |
| 1 | 1 | 5 | (0.125, 0.625) |
| 2 | 2 | 2 | (0.25, 0.25) |
| 3 | 3 | 7 | (0.375, 0.875) |
| 4 | 4 | 4 | (0.5, 0.5) |
| 5 | 5 | 1 | (0.625, 0.125) |
| 6 | 6 | 6 | (0.75, 0.75) |
| 7 | 7 | 3 | (0.875, 0.375) |

The second column of numerators is a permutation of 0–7, so every row and every column of the $8\times8$ grid holds exactly one point. The cost per coordinate is one multiply and one modulo; with $n = 2^m$ the modulo is a bit mask.

### Random Shifts and the Tent Transform

A deterministic rule has no error bar. The **Cranley–Patterson rotation** adds one uniform random vector $\boldsymbol{\Delta}$ to every point, mod 1. Each shifted point is uniform on the cube, so the estimate is unbiased, and $R$ independent shifts give $R$ estimates whose spread is the error ([Owen 2026](https://arxiv.org/pdf/2608.17143)):

$$\bar{Q} = \frac{1}{R}\sum_{r=1}^{R} \frac{1}{n}\sum_{k=0}^{n-1} f\!\left(\{\mathbf{x}_k + \boldsymbol{\Delta}_r\}\right), \qquad \widehat{\mathrm{SE}}^2 = \frac{1}{R(R-1)}\sum_{r=1}^{R}\left(Q^{(r)} - \bar{Q}\right)^2$$

*In words: rerun the same lattice $R$ times, each slid by a different random offset that wraps around the edges, average, and use the disagreement as the uncertainty.* Unlike scrambling a Sobol' net, the shift "does not generally improve [the] convergence rate" ([Owen 2026](https://arxiv.org/pdf/2608.17143)); it buys error bars, not speed. Practitioners use 10–50 shifts: Borowka et al. say "only 10-20" are needed and default to 32 ([Borowka et al.](https://arxiv.org/pdf/1811.11720)); Nuyens' examples use 10 ([Nuyens 2026](https://arxiv.org/pdf/2610.25331)).

Lattices integrate periodic functions best. A non-periodic integrand gets periodized by a change of variables:

| Transform | Formula | Effect |
|---|---|---|
| **Tent (baker's)** | $\varphi(x) = 1 - \lvert 2x - 1\rvert$ | Measure-preserving; lifts randomly shifted lattices from $O(n^{-1})$ to $O(n^{-2+\epsilon})$ for integrands with two mixed derivatives ([Nuyens 2026](https://arxiv.org/pdf/2610.25331)); apply *after* the shift |
| **Korobov** | weight $\propto u^{r}(1-u)^{r}$ | Higher orders for smooth $f$; can inflate variance exponentially in $d$ ([Borowka et al.](https://arxiv.org/pdf/1811.11720)) |
| **Sidi** | weight $\propto (\sin \pi u)^r$ | Several trig evaluations per coordinate ([Borowka et al.](https://arxiv.org/pdf/1811.11720)) |

Owen's caveat holds for all of them: periodizing changes of variables give integrands "a norm that grows exponentially with s" ([Owen 2026](https://arxiv.org/pdf/2608.17143)). Borowka et al. recommend Korobov weight 3 below about 9 dimensions and the tent transform above.

### Extensible Lattice Sequences

A fixed lattice is good only at its own $n$. To grow $n$ while keeping earlier work, take $n = 2^m$ and odd $z_j$, and order points by the **radical inverse** $\phi_2(k)$ (reverse the bits of $k$ around the binary point):

$$\mathbf{x}_k = \{\mathbf{z}\,\phi_2(k)\}, \qquad \phi_2(k) = \sum_i k_i\, 2^{-i-1} \text{ for } k = \sum_i k_i 2^i$$

The first $2^m$ points in this order are exactly the $2^m$-point lattice, for every $m$ ([Nuyens 2026](https://arxiv.org/pdf/2610.25331)). So a GPU run can double $n$ until the error bar is small enough, reusing every sum already computed.

*Worked example: why extensible vectors need their own search.* Take the Fibonacci vector $(1,5)$ above and look at its first 4 points in radical-inverse order: $\phi_2(0..3) = 0, 0.5, 0.25, 0.75$, giving $(0,0), (0.5,0.5), (0.25,0.25), (0.75,0.75)$, all on the diagonal. Excellent at $n = 8$, useless at $n = 4$. Embedded vectors are therefore chosen to be good at every level at once (a minimax CBC, [Kuo & Nuyens](https://arxiv.org/pdf/1710.10984)).

Stopping between powers of two costs accuracy: for general $n$ the worst-case error bound "can decay no faster than $\mathcal{O}(n^{-1})$", while $n = \lambda 2^p$ with small fixed $\lambda$ still decays nearly at the full rate ([Matiukha, Ding, Hickernell](https://arxiv.org/pdf/2610.10543)).

### Higher-Order Digital Nets by Interlacing

A digital net like Sobol' integrates smooth functions at about $n^{-1}$ however smooth they are. Dick's **interlacing** trick turns smoothness into speed: start from a net in $\alpha d$ dimensions and merge each group of $\alpha$ coordinates into one by alternating their binary digits ([Goda & Dick](https://arxiv.org/pdf/1301.6441)):

$$\mathcal{D}_\alpha(x_1, \dots, x_\alpha) = \sum_{a \ge 1}\sum_{r=1}^{\alpha} x_{r,a}\, 2^{-r-(a-1)\alpha}$$

*In words: digit $a$ of input $r$ becomes digit $(a-1)\alpha + r$ of the output. First digits of all inputs, then all second digits, and so on.*

*Worked example ($\alpha = 2$):* $x_1 = 0.75 = 0.11_2$ and $x_2 = 0.25 = 0.01_2$. Output digits are $x_{1,1}, x_{2,1}, x_{1,2}, x_{2,2} = 1, 0, 1, 1$, so $\mathcal{D}_2 = 0.1011_2 = 0.6875$. This is the same bit interleaving as a Morton code.

| Rule | RMSE for $f$ with $\alpha$ smooth mixed derivatives | Source |
|---|---|---|
| Scrambled Sobol' (Owen) | $O(n^{-3/2+\epsilon})$ | [Owen 2026](https://arxiv.org/pdf/2608.17143) |
| Shifted lattice + tent | $O(n^{-2+\epsilon})$ for $\alpha \ge 2$ | [Nuyens 2026](https://arxiv.org/pdf/2610.25331) |
| Scrambled interlaced net, factor $d$ | $O(n^{-\min(\alpha,d)-1/2+\epsilon})$ | [Goda & Dick](https://arxiv.org/pdf/1301.6441) |

The underlying net can be Sobol' or an **interlaced polynomial lattice rule**, a digital net built from polynomials over GF(2) whose generating vector is found by fast CBC in $O(\alpha\, d\, n\log n)$ ([Goda & Dick](https://arxiv.org/pdf/1301.6441)). With POD or SPOD weights from PDE problems the rate becomes $n^{-1/p}$, with the interlacing factor showing up only in the constant ([Kuo & Nuyens](https://arxiv.org/pdf/1710.10984)).

**Worked example: what the exponent buys.** Going from $n = 2^{16}$ to $2^{20}$ (16× the work): rate $n^{-1}$ gives 16× less error, $n^{-2}$ gives 256×, $n^{-3.5}$ ($\alpha = d = 3$, scrambled) gives $16^{3.5} = 16{,}384\times$. Owen's warning is that Dick's demonstrations have "s = 1 or 2 and d ⩽ 3" and digital nets "are not much better than MC on high dimensional interactions" ([Owen 2026](https://arxiv.org/pdf/2608.17143)); the big exponents need genuinely smooth, low-effective-dimension integrands.

## ***How We Got Here***
---
*Lattice rules are older than Sobol' sequences; what changed is cheap construction of good vectors, the theory that explains when they work in hundreds of dimensions, and GPU integrators that put them inside the integrand.*

| Year | Step | Source |
|---|---|---|
| Early | Korobov lattices: one-parameter vectors $(1, a, a^2, \dots)$ for periodic integrands | via [Owen 2026](https://arxiv.org/pdf/2608.17143) |
| 1976 | Cranley and Patterson: random shift for unbiased estimates and error bars | [Owen 2026](https://arxiv.org/pdf/2608.17143) |
| 2002 | Hickernell: baker's (tent) transform gives $n^{-2}$ for non-periodic $f$ | [Owen 2026](https://arxiv.org/pdf/2608.17143) |
| 2006 | Fast CBC: Cools, Kuo and Nuyens cut search to $O(s\,n \log n)$ scale | [Owen 2026](https://arxiv.org/pdf/2608.17143) |
| 2011 | Dick: scrambled higher-order digital nets (by interlacing) reach the optimal RMSE | [Goda & Dick](https://arxiv.org/pdf/1301.6441) |
| 2017 | QMC4PDE scripts produce lattice and interlaced polynomial lattice vectors for PDE problems | [Kuo & Nuyens](https://arxiv.org/pdf/1710.10984) |
| 2018 | Borowka et al.: header-only C++/CUDA `qmc` integrator with shifted lattices, multi-GPU, inside pySecDec | [arXiv 1811.11720](https://arxiv.org/pdf/1811.11720) |
| 2023 | pySecDec Disteval: lattice generation fused into generated integrand code, CUB reductions, median lattice rules | [arXiv 2305.19768](https://arxiv.org/pdf/2305.19768) |
| 2025 | QMCPy 2.0: lattices, interlaced nets, PyTorch kernel methods; QMCToolsCL adds OpenCL kernels | [QMCPy](https://arxiv.org/pdf/2502.14256), [QMCToolsCL](https://qmcsoftware.org/QMCToolsCL/) |
| 2026 | Owen's RQMC review, Nuyens' lattice tutorial, arbitrary-$n$ analysis of lattice sequences | [Owen](https://arxiv.org/pdf/2608.17143), [Nuyens](https://arxiv.org/pdf/2610.25331), [Matiukha et al.](https://arxiv.org/pdf/2610.10543) |

## ***How It Works***
---
*The GPU recipe is the same for both families: compute each point from its index in registers, feed it straight into the integrand, reduce per shift, and only ever write $R$ partial sums. The details are integer tricks and where to keep a few kilobytes of tables.*

### The Fused RQMC Pipeline

```mermaid
flowchart LR
    K["thread index k"] --> B["radical inverse<br/>__brev(k)"]
    B --> L["u = z_j * brev(k) + Δ_rj<br/>(wraps mod 2^32)"]
    Z[("z in constant memory<br/>Δ in read-only cache")] --> L
    L --> T["tent transform<br/>(optional)"]
    T --> F["integrand f(x)"]
    F --> R["block reduction<br/>per shift r"]
    R --> S["R partial sums<br/>→ mean, standard error"]
```

*Points never touch HBM. The same structure serves a higher-order net if the middle box is replaced by an XOR over interlaced generating-matrix columns.* This is what Disteval does: integrand code "fully includes the integration loop", which allows "fusing lattice generation with integrand evaluation", and NVIDIA's CUB library sums the samples on the device to minimize transfers ([Heinrich et al.](https://arxiv.org/pdf/2305.19768)). See [[Kernel Fusion]] and [[Parallel Reduction and Scan]].

### A Fused Lattice Kernel in 32-Bit Fixed Point

With $n = 2^m \le 2^{32}$ and the radical-inverse order, $\phi_2(k) = \texttt{brev32}(k)\cdot 2^{-32}$ exactly, so $\{z_j \phi_2(k)\} = (z_j \cdot \texttt{brev32}(k) \bmod 2^{32}) \cdot 2^{-32}$. Unsigned 32-bit multiplication already wraps mod $2^{32}$, so the fractional part is free. (Checked against exact rational arithmetic for $\mathbf{z} = (1, 364981, 245389)$, Nuyens' example vector, for $k < 64$.)

```cuda
__constant__ uint32_t z[1024];                 // generating vector: odd entries, n = 2^m

template <class F>
__global__ void lattice_rqmc(F f, const uint32_t* __restrict__ shift, // R x d shifts in units of 2^-32
                             int d, uint32_t n, float* block_sums) {
  uint32_t k  = blockIdx.x * blockDim.x + threadIdx.x;   // point index
  int      r  = blockIdx.y;                              // which random shift
  float    fx = 0.f;
  if (k < n) {
    uint32_t rk = __brev(k);                             // radical inverse of k, 32-bit fixed point
    auto s = f.init();
    for (int j = 0; j < d; ++j) {
      uint32_t u = z[j] * rk + shift[r * d + j];         // {z_j*phi(k) + Delta_j}: both wraps are "mod 1"
      u = (u >> 31) ? ~u : u;                            // tent transform: 2u or 2(1-u), now < 2^31
      float x = (u >> 7) * 0x1p-24f;                     // top 24 bits -> [0,1); never rounds to 1.0f
      s = f.step(s, j, x);                               // accumulate the integrand one coordinate at a time
    }
    fx = f.finish(s);
  }
  block_reduce_and_store(fx, block_sums, r);             // e.g. cub::BlockReduce, one sum per block per shift
}
```

Line by line:

- **`__constant__ uint32_t z[1024]`.** The whole recipe is $4d$ bytes. Every thread reads `z[j]` at the same time, which is the broadcast case [[Constant Memory and the Constant Caches|constant memory]] is built for.
- **`k`, `r`.** One thread per point, one grid row per random shift, so all $R$ replicates run in one launch.
- **`__brev(k)`.** One instruction reverses the 32 bits of $k$: that is $\phi_2(k)$ as a fixed-point fraction. Any thread can start anywhere; there is no state and no skip-ahead.
- **`z[j] * rk + shift`.** The multiply gives $\{z_j\phi_2(k)\}$ and the add applies the Cranley–Patterson shift; both overflow silently mod $2^{32}$, which is exactly "mod 1". The shift is quantized to $2^{-32}$, far below float resolution.
- **Tent line.** For $u < 2^{31}$ (i.e. $x < 1/2$) the tent value $2x$ is $u$ read at scale $2^{-31}$; above, $2(1-x)$ is $\sim\!u$ at the same scale. Shift first, then tent, as Nuyens prescribes ([Nuyens 2026](https://arxiv.org/pdf/2610.25331)).
- **`(u >> 7) * 0x1p-24f`.** Keep 24 bits so the float is exact and strictly below 1; converting all 32 bits would round values near 1 up to `1.0f`, which breaks inverse-CDF transforms.
- **`f.step`.** The integrand consumes coordinates as they are made, so a 1,000-dimensional point never exists as an array.
- **`block_reduce_and_store`.** One partial sum per block per shift; a second tiny pass gives $R$ estimates, their mean and standard error.

For **prime** $n$ (as in Borowka et al.'s vectors, up to about $1.5\times10^{10}$ points) the radical-inverse trick does not apply and $k z_j \bmod n$ needs a 64-bit product, or a 128-bit one via `__umul64hi` above $2^{32}$; the cost is still a handful of integer instructions per coordinate.

**Worked example: why fusing matters even more here.** For $n = 2^{20}$ points in $d = 1000$ dimensions and $R = 16$ shifts, materializing float points is $2^{20} \times 1000 \times 4 \times 16 \approx 67$ GB of writes, about 20 ms at an H100 SXM's 3.35 TB/s before any reads ([[Roofline Model and Arithmetic Intensity]]). Fused, the extra work is a handful of integer instructions per coordinate and the only stores are $R$ sums per block.

### Where the Generating Vector Lives

| Point family | Table per dimension | 1,000 dimensions | Fits in |
|---|---|---|---|
| Rank-1 lattice | one 32-bit $z_j$ | 4 KB | Constant memory (64 KB), and the 8 KB per-SM constant-cache working set |
| Sobol' (32-bit) | 32 direction numbers | 128 KB | Global memory through L1, or [[Shared Memory and Bank Conflicts|shared memory]] in slices |
| Interlaced net, $\alpha = 3$, 64-bit | 32 columns × 8 B for each output dimension | 256 KB | Global memory through L1 or [[Read-Only Data Cache and Load Cache Hints|read-only cache]] |

Constant-memory figures from the vault's [[Constant Memory and the Constant Caches]] note. The lattice's small footprint is its main GPU advantage over Sobol'; the higher-order net is the most table-hungry of the three.

### Interlaced Nets Are Just Wider Digital Nets

Interlacing is linear over GF(2): each output digit is one input digit. So instead of interlacing *points* every time, interlace the *generating matrices* once on the host. The result is an ordinary digital net with 64-bit columns, generated by the same XOR loop as Sobol'. This is how QMC4PDE ships interlaced polynomial lattice rules, as "interlaced generating matrices", and why the same `digitalseq_b2g` routine can produce interlaced Sobol' points ([Kuo & Nuyens](https://arxiv.org/pdf/1710.10984)).

```c
// Host, once: merge column b of alpha input dimensions into column b of one output dimension
uint64_t interlace_col(const uint32_t* col, int alpha) {   // col[r]: input dim r, MSB = first digit
  uint64_t out = 0;
  for (int a = 0; a < 32 && a * alpha < 64; ++a)           // digit a of each input...
    for (int r = 0; r < alpha && a * alpha + r < 64; ++r)
      out |= (uint64_t)((col[r] >> (31 - a)) & 1)          // ...the a-th digit of input r
             << (63 - (a * alpha + r));                    // ...goes to output digit a*alpha + r
  return out;
}

// Device: point k of output dimension j is the XOR of the columns picked by k's bits
__device__ uint64_t net_point(const uint64_t* __restrict__ C, int j, uint32_t k) {
  uint64_t x = 0;
  for (int b = 0; k; ++b, k >>= 1)
    if (k & 1) x ^= C[j * 32 + b];                         // C: interlaced columns, 32 per dimension
  return x;                                                // 64 fractional bits
}
```

- **`interlace_col`.** Implements $\mathcal{D}_\alpha$ on one column; applying it to every column $b$ gives the interlaced generating matrix, since point digits are linear in the index bits.
- **The 64-bit word.** Interlacing $\alpha$ coordinates multiplies the digits needed by $\alpha$. With $\alpha = 3$, only 21 digits of each input survive in 64 bits, which is still more than double precision needs. QMCPy's `DigitalNetB2` takes `t = 64` for this reason ([QMCPy](https://arxiv.org/pdf/2502.14256)).
- **`net_point`.** The [[Quasi-Monte Carlo on GPUs|Sobol' kernel]] with wider words; Gray-code order turns it into one XOR per point per dimension.
- **Randomization.** A random 64-bit XOR per output dimension (digital shift) gives unbiased replicates. For the extra $n^{-1/2}$, the scramble is applied to the $\alpha d$-dimensional net *before* interlacing, as in Goda and Dick's interlaced scrambled rules ([Goda & Dick](https://arxiv.org/pdf/1301.6441)); QMCPy offers higher-order LMS, which it calls "significantly faster than NUS (especially for higher-order nets)" ([QMCPy](https://arxiv.org/pdf/2502.14256)).

### Software That Does This Today

| Software | Families | GPU path | Notes |
|---|---|---|---|
| **`qmc`** (mppmu, header-only C++11) | Shifted rank-1 lattices; Korobov, Sidi, baker transforms | CUDA (CC 3.0+), multi-GPU work queue, CPU workers alongside | CBC vectors to 100 dims (`cbcpt_dn1_100`), up to ~$1.5\times10^{10}$ points in 6 dims; GPU 3.7× faster than CPU on one loop integral, slower on two others ([Borowka et al.](https://arxiv.org/pdf/1811.11720)) |
| **pySecDec Disteval** | Shifted rank-1 lattices, median lattice rules (`lattice_candidates=r`) | Generated CUDA integrands with fused point generation, CUB reductions; distributed workers over ssh | "Usually between 3x and 10x" faster than `qmc` ([Heinrich et al.](https://arxiv.org/pdf/2305.19768)) |
| **QMCPy 2.0** | `qp.Lattice` (natural or linear order, `randomize="shift"`), `qp.DigitalNetB2` with `alpha` interlacing, LMS/NUS/DS | PyTorch versions of its fast kernel methods "to enable GPU acceleration" | Vectors from LDData by file name ([QMCPy](https://arxiv.org/pdf/2502.14256)) |
| **QMCToolsCL** | `lat_gen_natural`, `lat_gen_gray`, `lat_shift_mod_1`, `dnb2_interlace`, `dnb2_nested_uniform_scramble`, `fft_bro_1d_radix2`, `fwht_1d_radix2` | Routines "written as OpenCL kernels" via PyOpenCL, with C translations | Docs give no GPU timings ([QMCToolsCL](https://qmcsoftware.org/QMCToolsCL/)) |
| **cuRAND / rocRAND** | Sobol' only (four variants each) | — | No lattices, Halton or higher-order nets ([cuRAND 13.4](https://docs.nvidia.com/cuda/curand/host-api-overview.html), [rocRAND](https://rocm.docs.amd.com/projects/rocRAND/en/latest/conceptual/programmers-guide.html)) |

**Measured numbers.** On the Genz test suite in 5–10 dimensions, the GPU `qmc` typically finished in about 1 s against 30–80 s on CPUs. On loop integrals the picture is mixed: elliptic 2-loop 9 s on GPU vs 33 s on CPU vs 104 s for [[VEGAS and Adaptive Monte Carlo Integration on GPUs|VEGAS]]; a 6-loop bubble 279 s GPU vs 200 s CPU, where overhead dominates ([Borowka et al.](https://arxiv.org/pdf/1811.11720)). With Korobov weight 3 the 3-loop form factor converged near $n^{-2}$, reaching $10^{-14}$ relative precision at $n \approx 10^9$; the theoretically expected $n^{-3}$ did not appear by $10^8$. Disteval later cut times by 3–5× at high accuracy on GPUs, except for the overhead-bound cases, and was once slower (0.6×) because of "an unlucky lattice", the failure mode [[Median Lattice Rules and Random Generating Vectors|median lattice rules]] target ([Heinrich et al.](https://arxiv.org/pdf/2305.19768)).

## ***Where It Is Now***
---
*As of December 2026 the vendor libraries have not moved past Sobol', the working GPU implementations sit in physics and in the QMCPy family, and the research focus is on choosing and stopping lattices robustly rather than on new constructions.*

- **Vendor libraries.** The cuRAND 13.4 guide (updated Oct 12, 2026) still says "There are 4 variants of the basic SOBOL' quasi random number generator", and rocRAND 5.2.0 (ROCm Core SDK 10.2.0) lists the same four ([cuRAND](https://docs.nvidia.com/cuda/curand/host-api-overview.html), [rocRAND](https://rocm.docs.amd.com/projects/rocRAND/en/latest/conceptual/programmers-guide.html)). Lattices and higher-order nets remain do-it-yourself on GPUs.
- **QMCPy ecosystem.** QMCPy 2.0 (arXiv 2502.14256) ships lattices and interlaced digital nets with PyTorch kernel methods; Sorokin's December 2025 thesis describes FastGPs with "GPU support, enabled by the PyTorch stack" and cites QMCToolsCL for "efficient C implementations" of the generators ([QMCPy](https://arxiv.org/pdf/2502.14256), [Sorokin thesis](https://arxiv.org/pdf/2511.21915)).
- **Physics integrators.** pySecDec's Disteval remains the most complete fused GPU lattice integrator in public: generated integrands, CUB reductions, median lattice rules, and distribution across machines ([Heinrich et al.](https://arxiv.org/pdf/2305.19768)).
- **Stopping at arbitrary $n$ (2026).** Matiukha, Ding and Hickernell show that for extensible lattice sequences the worst-case bound "can decay no faster than $\mathcal{O}(n^{-1})$ for general n", recommend $n = \lambda b^p$ with small $\lambda$, and give optimal sample weights costing $O(sn + n^2)$ via the Toeplitz structure ([arXiv 2610.10543](https://arxiv.org/pdf/2610.10543)). For GPU code that stops on a time budget, this is the argument for always stopping at a power of two times a small factor.
- **Tutorial and practice (Oct 20, 2026).** Nuyens' lattice tutorial gives the radical-inverse construction, the shift-then-tent order, and a warning to use "a mathematically correct modulus", since C/C++ `%` is negative for negative arguments ([Nuyens 2026](https://arxiv.org/pdf/2610.25331)). Unsigned fixed-point arithmetic, as above, sidesteps that.
- **Choosing a family (Aug 2026).** Owen: "Neither dominates the other in accuracy"; "Lattices require more tuning effort to select the vector a than digital nets require"; his default remains scrambled Sobol' with $n = 2^m$ and 10 replicates ([Owen 2026](https://arxiv.org/pdf/2608.17143)).
- **ML use (Jan 2026).** Martinez and Williams train low-dimensional generative models whose latents are randomly shifted Fibonacci (2D) and Korobov (3D) lattices, reused across a minibatch, on one H100; they evaluate 2D models with 6,724 lattice points ([arXiv 2601.18676](https://arxiv.org/html/2601.18676v1)). The lattice is generated outside any special library; it is a few lines of tensor code.

## ***Trade-offs & Open Problems***
---
*Lattices win on simplicity and table size and lose on robustness: a bad vector, a stopped-early $n$ or a non-periodic integrand quietly costs the rate. Higher-order nets promise the most and deliver it least often.*

| | Rank-1 lattice | Scrambled Sobol' | Higher-order interlaced net |
|---|---|---|---|
| **Work per coordinate** | 1 IMUL + 1 IADD (radical-inverse order) | 1 XOR (Gray order) or up to $m$ XORs (direct) | Same as Sobol', 64-bit words |
| **Table per dimension** | 4 bytes | 128 bytes | 256 bytes |
| **Best rate (smooth $f$)** | $n^{-2}$ with tent; $n^{-\alpha}$ if periodic | $n^{-3/2}$ | $n^{-\alpha-1/2}$ scrambled |
| **What randomization buys** | Error bars only | Error bars and $n^{-1/2}$ extra | Error bars and $n^{-1/2}$ extra |
| **Tuning** | Vector depends on weights and $n$ range | Joe–Kuo tables, no tuning | Vector or matrices depend on weights and $\alpha$ |
| **Vendor support** | None | cuRAND, rocRAND, cuRANDDx | None |

Open problems and practical risks:

- **Unlucky vectors.** A CBC vector is good for the weights it was built for. Disteval's 0.6× slowdown came from "an unlucky lattice"; [[Median Lattice Rules and Random Generating Vectors|median rules]] over $r$ random candidate vectors (Goda and L'Ecuyer) are the current fix, at the cost of $r$ full integrations ([Heinrich et al.](https://arxiv.org/pdf/2305.19768), [Owen 2026](https://arxiv.org/pdf/2608.17143)).
- **Non-periodic and kinked integrands.** The tent transform needs two smooth derivatives; Korobov transforms inflate variance with dimension; the `qmc` paper reports worse performance on $C^0$ and discontinuous integrands ([Borowka et al.](https://arxiv.org/pdf/1811.11720)).
- **Stopping between powers of two.** Arbitrary-$n$ lattice sequences drop to $n^{-1}$ bounds ([Matiukha et al.](https://arxiv.org/pdf/2610.10543)); GPU launch sizes should follow $\lambda 2^p$.
- **Higher-order rates in practice.** "Such rates are seldom seen in difficult problems" ([Owen 2026](https://arxiv.org/pdf/2608.17143)); the $n^{-3}$ expected with Korobov weight 3 was not seen by $n = 10^8$ in the `qmc` form-factor test ([Borowka et al.](https://arxiv.org/pdf/1811.11720)).
- **Precision.** Interlacing spends $\alpha$ input digits per output digit; past $\alpha = 3$ a 64-bit word leaves under 16 digits per input. Prime-$n$ lattices beyond $2^{32}$ need 128-bit products.
- **No library.** No CUDA-native, MathDx-style device library offers lattices or interlaced nets; everyone re-implements the loop above. A `cuRANDDx`-style lattice generator with a few published vectors would be small; none exists as of this writing.
- **Determinism.** Points are bitwise reproducible from $(\mathbf{z}, \boldsymbol{\Delta}, k)$, but sums depend on reduction order ([[Deterministic and Batch-Invariant Kernels]]).

## ***Resources***
---
*Theory first, then the GPU integrators and software, then the vendor pages that show what is missing.*

**Theory and tutorials**
- Owen, [Randomized quasi-Monte Carlo integration](https://arxiv.org/pdf/2608.17143) (arXiv, Aug 2026): lattices (Sec. 8), random shifts (Sec. 5.1), higher-order nets (Sec. 5.2), caveats (Sec. 10.4).
- Nuyens, [A gentle introduction to approximating high-dimensional integrals with lattice rules](https://arxiv.org/pdf/2610.25331) (KU Leuven, Oct 20, 2026): construction, embedded sequences, tent transform, fast CBC.
- Kuo & Nuyens, [Application of QMC methods to PDEs with random coefficients: an overview and tutorial](https://arxiv.org/pdf/1710.10984): QMC4PDE scripts, POD/SPOD weights, interlaced polynomial lattice rules.
- Goda & Dick, [Construction of interlaced scrambled polynomial lattice rules of arbitrary high order](https://arxiv.org/pdf/1301.6441): the interlacing function and optimal RMSE rates.
- Matiukha, Ding & Hickernell, [The quality of lattice sequences for arbitrary sample size](https://arxiv.org/pdf/2610.10543) (2026).

**GPU integrators and software**
- Borowka et al., [A GPU compatible quasi-Monte Carlo integrator interfaced to pySecDec](https://arxiv.org/pdf/1811.11720): the `qmc` header-only library.
- Heinrich, Jones, Kerner, Magerya, Olsson, Schlenk, [Numerical scattering amplitudes with pySecDec](https://arxiv.org/pdf/2305.19768): Disteval, median QMC rules, speedups.
- Sorokin et al., [QMCPy](https://arxiv.org/pdf/2502.14256): `Lattice`, `DigitalNetB2(alpha=...)`, fast kernel methods.
- [QMCToolsCL documentation](https://qmcsoftware.org/QMCToolsCL/): OpenCL kernels for lattices, digital nets, interlacing, FFT and FWHT.
- Sorokin, [PhD thesis](https://arxiv.org/pdf/2511.21915) (Dec 2025): QMCPy, FastGPs, GPU support through PyTorch.
- Martinez & Williams, [QMC methods enable extremely low-dimensional deep generative models](https://arxiv.org/html/2601.18676v1) (Jan 2026).

**Vendor documentation**
- [cuRAND host API overview](https://docs.nvidia.com/cuda/curand/host-api-overview.html) (v13.4, Oct 12, 2026) and [rocRAND programmer's guide](https://rocm.docs.amd.com/projects/rocRAND/en/latest/conceptual/programmers-guide.html): Sobol' only.

**Not confirmed this run.** The stand-alone `qmc` library's license (the pySecDec program is GPL v3); the internals of Disteval's CUDA kernels beyond what the paper states; any GPU timing for QMCToolsCL. The fixed-point kernel and interlacing code above are illustrations written for this note, checked for the math in Python but not compiled.

## ***Related Notes***
---
*This note extends the Sobol'-centred QMC note and leans on the same kernel techniques: fusion, reductions and small read-only tables.*

- [[Quasi-Monte Carlo on GPUs]] — Sobol', scrambling, cuRAND and the basics of RQMC error bars.
- [[Median Lattice Rules and Random Generating Vectors]] — Random vectors plus a median instead of a CBC search.
- [[Random Number Generation on GPUs]] — The pseudorandom side of the same libraries.
- [[Device-Side Math Libraries (MathDx)]] — cuRANDDx, the model a device-side lattice library would follow.
- [[Kernel Fusion]] — Generating points inside the integrand kernel.
- [[Parallel Reduction and Scan]] — Per-shift block sums and the final mean and standard error.
- [[Constant Memory and the Constant Caches]] — Where a generating vector belongs.
- [[Read-Only Data Cache and Load Cache Hints]] — Where shifts and interlaced matrices can live.
- [[Shared Memory and Bank Conflicts]] — Staging larger direction-number tables.
- [[FFT on GPUs]] — The transform behind fast lattice kernel methods.
- [[Random Hadamard Transforms in Low-Precision Training Kernels]] — The Walsh–Hadamard transform, used for digital-net kernel methods too.
- [[Roofline Model and Arithmetic Intensity]] — Why materializing points is a bandwidth bill.
- [[Deterministic and Batch-Invariant Kernels]] — Reproducible points, order-dependent sums.
- [[Fast Kernel Methods on Lattices and Digital Nets]] — Circulant and FWHT-diagonal kernel matrices on these point sets: fast GPs and Bayesian cubature.
- [[Bayesian Cubature and Probabilistic Error Bars for QMC]] — Credible intervals on lattice and net estimates, periodizing transforms and their reliability.
