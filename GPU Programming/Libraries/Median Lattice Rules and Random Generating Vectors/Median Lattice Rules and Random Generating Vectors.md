---
tags:
  - gpu-programming
  - libraries
  - quasi-monte-carlo
  - lattice-rules
  - median-qmc
  - rqmc
  - cuda
aliases:
  - Median Lattice Rules
  - Median QMC Rules
  - Median-of-Means QMC
  - Random Generating Vectors
  - Construction-Free Lattice Rules
status: complete
sources:
  - https://arxiv.org/abs/2201.09413
  - https://gerad.ca/en/papers/G-2022-14
  - https://arxiv.org/pdf/2209.13186
  - https://arxiv.org/pdf/2305.19768
  - https://arxiv.org/pdf/2311.00492
  - https://arxiv.org/pdf/1811.11720
  - https://arxiv.org/pdf/2111.12676
  - https://arxiv.org/pdf/2208.05078
  - https://arxiv.org/pdf/2608.17143
  - https://arxiv.org/pdf/2403.02660
  - https://arxiv.org/pdf/2304.10413
  - https://arxiv.org/html/2503.05334v4
  - https://arxiv.org/pdf/2509.24582
  - https://arxiv.org/pdf/2603.05271
  - https://qmcpy.readthedocs.io/en/latest/demo_rst/lattice_random_generator.html
  - https://arxiv.org/pdf/2501.10440
  - https://pypi.org/project/pySecDec
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Why Most Random Vectors Are Good|Why Most Random Vectors Are Good]]
    - [[#The Median Estimator|The Median Estimator]]
    - [[#How Many Candidates|How Many Candidates]]
    - [[#Median of Means for Scrambled Nets|Median of Means for Scrambled Nets]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Two-Phase GPU Pipeline|The Two-Phase GPU Pipeline]]
    - [[#A Candidate-Batched Lattice Kernel|A Candidate-Batched Lattice Kernel]]
    - [[#Picking the Median on the Host|Picking the Median on the Host]]
    - [[#What r Candidates Cost|What r Candidates Cost]]
    - [[#Close Relatives - Best-of-r and Random Primes|Close Relatives: Best-of-r and Random Primes]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A median lattice rule skips the expensive search for a good generating vector: draw $r$ random vectors, integrate once with each, and report the median. It is robust to wrong assumptions about the integrand, and on a GPU the $r$ integrations are one more grid dimension.*

- **The idea.** Draw an odd number $r$ of generating vectors $\mathbf{z}_1,\dots,\mathbf{z}_r$ uniformly from integers coprime to $n$, compute the $r$ rank-1 lattice estimates, take their median. Goda and L'Ecuyer proved this reaches almost the optimal worst-case rate $O(n^{-\alpha+\epsilon})$ in weighted Korobov spaces "with any smoothness and weights", failing with a probability that falls exponentially in $r$ ([Goda & L'Ecuyer 2022](https://arxiv.org/abs/2201.09413)).
- **Why it works.** "The vast majority of the choices of generating vectors turn out to be quite good"; the median filters out the few bad ones ([Goda & L'Ecuyer 2022](https://arxiv.org/abs/2201.09413)).
- **Why people want it.** A component-by-component (CBC) vector is tuned to assumed weights. When those are wrong, CBC "can deteriorate" and even fall behind Sobol' at small $n$, while the median rule stayed stable ([Goda & L'Ecuyer 2022](https://arxiv.org/abs/2201.09413)). Owen's 2026 survey: "The median estimate is robust to such misspecification" ([Owen 2026](https://arxiv.org/pdf/2608.17143)).
- **GPU numbers.** pySecDec's Disteval on an A100 with `lattice_candidates=11`: a two-loop integral to $10^{-10}$ in 7.5 min instead of 98.9 min with its precomputed CBC lattices, because median rules avoid "unlucky lattices" ([Heinrich et al.](https://arxiv.org/pdf/2305.19768)).
- **Cost.** About $r$ extra full lattice sweeps; $r = 11$ to $15$ is the practical sweet spot in both the theory papers and Disteval's benchmark.
- **Where it is now (Dec 2026).** Still no vendor library. Median rules live in pySecDec (opt-in in the 1.6 line; latest release 1.6.6, Oct 2025) and can be built with QMCPy's random generating vectors. Research has moved to medians for function approximation, unbounded integrands on $\mathbb{R}^s$, and universal rules that need no smoothness or weights ([Pan et al. 2026](https://arxiv.org/pdf/2603.05271), [Ye, Dick & Wang](https://arxiv.org/html/2503.05334v4)).

## ***The Problem***
---
*A lattice rule is only as good as its generating vector, and the standard way to find one is a search tuned to assumptions about the integrand. When the assumptions are wrong, or the needed lattice is bigger than any precomputed one, the search fails quietly.*

[[Rank-1 Lattice Rules and Higher-Order Nets on GPUs]] explains the rule itself: point $k$ is $\{k\mathbf{z}/n\}$ and the whole recipe is one integer per dimension. The catch is choosing $\mathbf{z}$. The usual answer, the CBC algorithm, builds $\mathbf{z}$ one coordinate at a time to minimize a worst-case error that depends on a smoothness $\alpha$ and on weights $\gamma_j$ saying how much each variable matters.

That creates three practical problems:

| Problem | What goes wrong | Source |
|---|---|---|
| **Misspecified weights** | A CBC vector built for $\gamma_j = 1/j^3$ was tested on integrands whose important variables were at the other end. CBC "can deteriorate" and lost to Sobol' at small $n$. | [Goda & L'Ecuyer 2022](https://arxiv.org/abs/2201.09413) |
| **Unlucky lattices** | In pySecDec, "often larger $n_i$ results in a larger error, instead of a smaller one." The integrator then overestimates how many samples it needs and wastes GPU time. | [Heinrich et al.](https://arxiv.org/pdf/2305.19768) |
| **Size cap** | Precomputed CBC lattices stopped at about $7\cdot10^{10}$ points, so high-precision runs hit a ceiling. | [pySecDec 1.6 proceedings](https://arxiv.org/pdf/2311.00492) |

The vectors are "precomputed for a class of integrands (via CBC), rather than being personalized for each one", and pySecDec's had assumed "a Korobov space with smoothness $\alpha = 2$ and product weights" ([pySecDec 1.6 proceedings](https://arxiv.org/pdf/2311.00492)). Real Feynman integrands, option payoffs and PDE samples rarely announce their weights.

## ***Foundations***
---
*Three facts carry the method: a random vector is usually nearly as good as the best one, the median throws away the rare bad estimate, and the probability that the median itself is bad drops exponentially with the number of candidates.*

### Why Most Random Vectors Are Good

Goda and L'Ecuyer sampled $10^5$ random generating vectors for $s = 50$ dimensions, $\alpha = 2$, weights $\gamma_j = 1/j^3$ and $n = 251$ or $2039$, and computed each vector's exact worst-case error. The distribution was "very asymmetric": most vectors sit near the good end with a long tail of bad ones ([Goda & L'Ecuyer 2022](https://arxiv.org/abs/2201.09413)). Goda, Suzuki and Matsumoto saw the same right skew for polynomial lattices: "a few 'bad' sets" ([Goda, Suzuki & Matsumoto](https://arxiv.org/pdf/2209.13186)).

Goda later made this exact: "at least half" of all candidate vectors already give a nearly optimal worst-case error ([Goda 2024](https://arxiv.org/pdf/2403.02660)). A mean over random vectors would be dragged by the tail. A median is not.

### The Median Estimator

For $n$ points, let $U_n = \{1 \le z \le n-1 : \gcd(z,n)=1\}$. Draw $\mathbf{z}_1,\dots,\mathbf{z}_r$ independently and uniformly from $U_n^s$, with $r$ odd, and set

$$
Q_{n,\mathbf{z}}(f) = \frac{1}{n}\sum_{k=0}^{n-1} f\!\left(\left\{\frac{k\mathbf{z}}{n}\right\}\right),
\qquad
M_{n,r}(f) = \operatorname{median}\big(Q_{n,\mathbf{z}_1}(f),\dots,Q_{n,\mathbf{z}_r}(f)\big).
$$

*In words:* build $r$ different lattices of the same size, integrate with each, sort the $r$ answers, keep the middle one. The paper's notation and set $U_n$ are from [Goda & L'Ecuyer 2022](https://arxiv.org/abs/2201.09413); pySecDec writes the same formula as its Eq. 8 ([Heinrich et al.](https://arxiv.org/pdf/2305.19768)).

Two consequences for GPUs:

- **Any $n$ works.** The theorem holds for any $n \ge 2$; primes simplify the proof ([Goda & L'Ecuyer 2022](https://arxiv.org/abs/2201.09413)). For $n = 2^m$, "coprime to $n$" just means **odd**, so the 32-bit radical-inverse kernel from the Rank-1 note applies unchanged.
- **No table to ship.** A vector is a seed away. pySecDec notes this makes "the construction of lattices of arbitrary size $n$" possible ([Heinrich et al.](https://arxiv.org/pdf/2305.19768)).

**What is guaranteed.** For any $1/(2\alpha) < \lambda < 1$, the median's worst-case error is bounded by a term of order $\big(\tfrac{1}{\eta\,\varphi(n)}\sum_{\mathfrak{u}}\gamma_{\mathfrak{u}}^{2\lambda}(2\zeta(2\alpha\lambda))^{|\mathfrak{u}|}\big)^{1/(2\lambda)}$, which works out to $c/(\rho n)^{\alpha-\epsilon}$ with $\rho = 4\eta$. The bound fails with probability at most

$$
P_{\text{fail}} \le \frac{\rho^{(r+1)/2}}{4}\quad (r \ge 3 \text{ odd})
$$

for any $\alpha > 1/2$ and any positive weights ([Goda & L'Ecuyer 2022](https://arxiv.org/abs/2201.09413)). The rule is never told $\alpha$ or $\gamma$; the bound simply holds for whatever they truly are.

*In words:* $\eta$ is how picky you are about "good". Pickier means a smaller constant in the error but more chance of failure. The median fails only if more than half of the $r$ draws are bad, which is why $r$ sits in the exponent.

**Worked example.** Take $\rho = 1/2$ (so $\eta = 1/8$):

| $r$ | $P_{\text{fail}} \le (1/2)^{(r+1)/2}/4$ |
|---|---|
| 3 | $1/16 = 6.25\%$ |
| 11 | $1/256 \approx 0.39\%$ |
| 15 | $1/1024 \approx 0.10\%$ |

Each extra pair of candidates halves the bound. The authors suggest "a moderate $r$, say at most 25, is likely enough in practice" ([Goda & L'Ecuyer 2022](https://arxiv.org/abs/2201.09413)).

### How Many Candidates

Goda, Suzuki and Matsumoto give a rule of thumb for confidence $1-\theta$:

$$
r = -2\ln(4\theta)\ \text{(rounded up to odd)}.
$$

*Worked example:* $\theta = 0.01$ gives $-2\ln 0.04 = 6.4$, so $r = 7$. $\theta = 1/7000$ gives $-2\ln(5.7\times10^{-4}) = 14.9$, so $r = 15$, matching their statement that $r = 15$ keeps the failure probability "below 1/7000". The rule ties $r$ to the confidence you want, not to $n$ ([Goda, Suzuki & Matsumoto](https://arxiv.org/pdf/2209.13186)).

Other analyses ask for more. Ye, Dick and Wang's theory for unbounded integrands needs $k \ge 4\lceil r\log_2 N\rceil - 1$ candidates, $O(\log N)$, yet they "observed satisfactory results with the median of only $k = 11$" ([Ye, Dick & Wang](https://arxiv.org/html/2503.05334v4)). The 2026 approximation paper uses $R = 2\lceil\log_2(N/\delta)\rceil - 1$ ([Pan et al. 2026](https://arxiv.org/pdf/2603.05271)). In practice everyone lands on 11 to 15.

### Median of Means for Scrambled Nets

The same trick works for digital nets, with a different reason. Pan and Owen take the median of $2r-1$ independently scrambled $(t,m,s)$-nets: for analytic integrands a scrambled estimate "is usually very accurate apart from outliers that raise its variance", and the median reaches $O(n^{-c\log(n)/s})$, faster than any power of $n$, provided $r$ grows like $m^2 = (\log_2 n)^2$ ([Pan & Owen](https://arxiv.org/pdf/2208.05078)). Goda, Suzuki and Matsumoto's "universal" rule uses randomly scrambled Sobol' or random polynomial lattices and needs neither smoothness nor weights ([Goda, Suzuki & Matsumoto](https://arxiv.org/pdf/2209.13186)).

| Variant | What is randomized | Typical $r$ | Main promise |
|---|---|---|---|
| Median lattice rule | Generating vector $\mathbf{z}$ | 11–15 | Near-optimal worst case for unknown $\alpha$, $\gamma$ |
| Universal median QMC | Scrambling matrix or polynomial lattice | 15 | Near-optimal in three function spaces, untuned |
| Median of means (nets) | Matoušek scramble + digital shift | $\Omega(m^2)$ in theory | Super-polynomial for analytic $f$ |

## ***How We Got Here***
---
*Lattice rules were tuned by search for twenty years. GPU integrators made the search's blind spots expensive, and from 2022 a line of work showed that random vectors plus a median do the job without any search.*

```mermaid
timeline
    title From searched vectors to random ones
    2018 : GPU qmc library for pySecDec uses precomputed CBC vectors
    2021 : Pan and Owen, median of means for 1-D scrambled nets
    2022 : Goda and L'Ecuyer, construction-free median lattice rules
         : Goda, Suzuki and Matsumoto, universal median QMC
    2023 : pySecDec Disteval adds lattice_candidates
         : Kuo, Nuyens and Wilkes, random-prime fixed-vector rule
    2024 : Goda, best-of-r random vectors without CBC
    2025 : Medians for unbounded integrands and L2 approximation
    2026 : Medians for Lp approximation; Owen survey endorses medians
```

| Year | Step | Source |
|---|---|---|
| 2018 | Borowka et al.'s GPU `qmc` ships precomputed CBC vectors, built for Korobov $\alpha=2$ and product weights | [arXiv 1811.11720](https://arxiv.org/pdf/1811.11720), [pySecDec 1.6 proceedings](https://arxiv.org/pdf/2311.00492) |
| 2021 | Pan and Owen: median of means gives super-polynomial accuracy for 1-D randomized nets | [arXiv 2111.12676](https://arxiv.org/pdf/2111.12676) |
| 2022 | Goda and L'Ecuyer: median of random-vector lattice rules, near-optimal for any smoothness and weights (SIAM J. Sci. Comput. 44(4), 2765–2788) | [GERAD G-2022-14](https://gerad.ca/en/papers/G-2022-14) |
| 2022 | Goda, Suzuki and Matsumoto: "universal" median QMC over scrambled nets and polynomial lattices | [arXiv 2209.13186](https://arxiv.org/pdf/2209.13186) |
| 2022 | Pan and Owen extend median of means to $s$ dimensions | [arXiv 2208.05078](https://arxiv.org/pdf/2208.05078) |
| 2023 | pySecDec 1.6 Disteval: `lattice_candidates=r` on CPUs and GPUs | [Heinrich et al.](https://arxiv.org/pdf/2305.19768) |
| 2023 | Kuo, Nuyens and Wilkes: random prime $n$ with one fixed vector | [arXiv 2304.10413](https://arxiv.org/pdf/2304.10413) |
| 2024 | Goda: keep the random vector with the smallest worst-case error | [arXiv 2403.02660](https://arxiv.org/pdf/2403.02660) |
| 2025 | Ye, Dick and Wang: median QMC for unbounded integrands on $\mathbb{R}^s$; Pan, Goda and Kritzer: universal $L_2$ approximation | [arXiv 2503.05334](https://arxiv.org/html/2503.05334v4), [arXiv 2509.24582](https://arxiv.org/pdf/2509.24582) |
| 2026 | Pan, Cai, Dick, Goda and Kritzer: median lattice algorithms for $L_p$ approximation; Owen's survey covers medians in §5.7 | [arXiv 2603.05271](https://arxiv.org/pdf/2603.05271), [Owen 2026](https://arxiv.org/pdf/2608.17143) |

## ***How It Works***
---
*On a GPU a median rule is a lattice kernel with one more grid axis for the candidate vector, a tiny reduction, and a sort of $r$ numbers on the host. Everything that made single lattices fast, fusion and constant memory, still applies.*

### The Two-Phase GPU Pipeline

Disteval's description has two phases: the generating vector is chosen "according to the median QMC rules", and the error bar then comes from "$m$ different random shifts of this lattice", so "an extra $r$ samples of the integral are required in addition to the $m$ samples" ([Heinrich et al.](https://arxiv.org/pdf/2305.19768)). The paper does not spell out the exact selection step; the natural reading, sketched below, is "keep the candidate whose estimate is the median".

```mermaid
flowchart LR
    S["seed"] --> G["draw r odd vectors<br/>z_1..z_r (host)"]
    G --> C[("constant memory<br/>r x d words")]
    C --> P1["phase 1: one launch,<br/>grid.y = candidate"]
    P1 --> R1["r estimates<br/>Q_1..Q_r"]
    R1 --> M["median<br/>(nth_element on host)"]
    M --> P2["phase 2: m random shifts<br/>of the chosen lattice"]
    P2 --> E["mean and standard error"]
```

*Phase 1 picks a lattice, phase 2 measures it. The Goda–L'Ecuyer estimator itself is just the output of $M$; the shifts are Disteval's way to keep an error bar.*

### A Candidate-Batched Lattice Kernel

This extends the Rank-1 note's fused kernel with $n = 2^m \le 2^{31}$. Each block works on one candidate, so its threads read the same $\mathbf{z}_c$ at the same time.

```cuda
__constant__ uint32_t zc[15 * 1000];                   // r = 15 candidates x d = 1000, odd entries

template <class F>
__global__ void median_lattice_sweep(F f, const uint32_t* __restrict__ shift, // r x d, units of 2^-32
                                     int d, uint32_t n, float* block_sums) {
  uint32_t k  = blockIdx.x * blockDim.x + threadIdx.x;   // point index
  int      c  = blockIdx.y;                              // which candidate vector
  const uint32_t* z = zc + c * d;                        // this candidate's row
  float fx = 0.f;
  if (k < n) {
    uint32_t rk = __brev(k);                             // radical inverse of k
    auto s = f.init();
    for (int j = 0; j < d; ++j) {
      uint32_t u = z[j] * rk + shift[c * d + j];         // {z_j*phi(k) + Delta_cj}, wraps mod 1
      s = f.step(s, j, (u >> 8) * 0x1p-24f);             // top 24 bits -> float in [0,1)
    }
    fx = f.finish(s);
  }
  block_reduce_and_store(fx, block_sums, c);             // one partial sum per block per candidate
}
```

Line by line:

- **`zc[15 * 1000]`.** All candidates live in [[Constant Memory and the Constant Caches|constant memory]]. $15 \times 1000 \times 4 = 60{,}000$ bytes, just under the 64 KB limit. At $r = 15$ the most dimensions that fit is $\lfloor 65{,}536/60\rfloor = 1092$; at $r = 11$ it is 1489. Beyond that, keep $\mathbf{z}$ in global memory behind the [[Read-Only Data Cache and Load Cache Hints|read-only cache]].
- **`c = blockIdx.y`.** One grid row per candidate, so all $r$ integrations run in a single launch and fill the GPU even when $n$ is modest. A block never mixes candidates, so each block's constant-cache working set is one row ($4d$ bytes).
- **`z[j] * rk + shift[...]`.** The same integer trick as a single lattice: multiply, add the shift, let 32-bit overflow do the "mod 1". A shift per candidate follows Ye, Dick and Wang, who pair each random vector with an independent random shift ([Ye, Dick & Wang](https://arxiv.org/html/2503.05334v4)). Goda and L'Ecuyer's rule needs no shift; drop it only if the integrand is safe at the origin, since an unshifted lattice contains the point $\mathbf{0}$.
- **`(u >> 8) * 0x1p-24f`.** Keep 24 bits so the float is exact and strictly below 1, which inverse-CDF transforms need.
- **`block_reduce_and_store`.** A block sum per candidate (for example with `cub::BlockReduce`), then a second tiny pass gives the $r$ estimates. See [[Parallel Reduction and Scan]].

For prime $n$ above $2^{32}$, as with Disteval's large lattices, $k z_j \bmod n$ needs more than 64 bits: $k, z_j < n \approx 7\times10^{10}$ makes the product up to $n^2 \approx 4.9\times10^{21}$, past $2^{64} \approx 1.8\times10^{19}$. Use `__umul64hi` for the high half and reduce, as the Rank-1 note describes.

### Picking the Median on the Host

```cpp
std::mt19937_64 rng(seed);                                    // seeded: runs are reproducible
std::vector<uint32_t> z(r * d);
for (auto& zj : z) zj = 2u * uint32_t(rng() % (n / 2)) + 1u;  // uniform odd z in [1, n-1]
cudaMemcpyToSymbol(zc, z.data(), z.size() * sizeof(uint32_t));
// ... launch median_lattice_sweep with grid (ceil(n/256), r), reduce block_sums to est[c] ...
std::nth_element(est.begin(), est.begin() + r / 2, est.end()); // partial sort: O(r)
double Q = est[r / 2];                                         // median of r (odd) estimates
```

- **Line 3.** For $n = 2^m$, $n/2$ is a power of two, so `rng() % (n/2)` is exactly uniform, and $2x+1$ covers every odd number below $n$: the set $U_n$.
- **Lines 6–7.** $r$ is a dozen numbers, so the median costs nothing; [[Sorting and Hashing on GPUs|GPU sorting]] is pointless here. Keep the candidate index alongside each estimate if phase 2 should reuse the winning lattice.
- **Determinism.** The block sums are order-dependent floats. If the median must be bit-reproducible, use a fixed reduction order ([[Deterministic and Batch-Invariant Kernels]]); otherwise two candidates with near-equal estimates can swap places between runs.

### What r Candidates Cost

The median rule spends $r$ full integrations to get one answer. Two things make that cheap in practice.

**Throughput.** "A server-grade GPU such as NVidia A100 can evaluate some integrands $10^{10}$ times per minute" ([pySecDec 1.6 proceedings](https://arxiv.org/pdf/2311.00492)). *Worked example:* $n = 2^{30} \approx 1.07\times10^9$ points and $r = 11$ candidates is $1.18\times10^{10}$ evaluations, about 1.2 minutes at that rate.

**Avoided waste.** An unlucky lattice makes an adaptive integrator ask for far more points than needed. Disteval's benchmark on an A100 (integrand `elliptic2L_physical`, CUDA 11.8) shows the net effect ([Heinrich et al.](https://arxiv.org/pdf/2305.19768)):

```mermaid
xychart-beta
    title "Disteval time to 1e-10 accuracy (minutes, A100)"
    x-axis ["CBC", "r=3", "r=5", "r=7", "r=11", "r=15", "r=23", "r=31", "r=63"]
    y-axis "minutes" 0 --> 100
    bar [98.9, 13.8, 8.0, 9.4, 7.5, 8.2, 14.8, 11.1, 16.7]
```

| Method | $10^{-8}$ | $10^{-10}$ |
|---|---|---|
| CBC (precomputed) | 452 s | 98.9 min |
| Median, $r = 3$ | 44 s | 13.8 min |
| Median, $r = 11$ | 37 s | 7.5 min |
| Median, $r = 15$ | 38 s | 8.2 min |
| Median, $r = 63$ | 66 s | 16.7 min |

*Reading it:* too few candidates leave a real chance of picking a poor lattice; too many spend more on candidates than they save. The authors found "$r = 11$ and $r = 15$ seem to perform the best overall" and that reusing one integrand's median lattice for others "typically leads to longer integration times" ([Heinrich et al.](https://arxiv.org/pdf/2305.19768)). The roughly 13× win here is from avoiding one very unlucky CBC lattice, so expect much less on integrands where CBC was fine.

In general, with $m$ shifts for the error bar, phase 1 adds $r$ sweeps to $m$, so the overhead factor is $(r+m)/m$. For example, $r = 11$ with $m = 10$ shifts (illustrative values) costs 2.1× a shift-only run, which pays off whenever it averts one bad lattice.

### Close Relatives - Best-of-r and Random Primes

Two newer methods reuse the "most vectors are good" fact differently:

| Method | Randomness | How a vector is chosen | Needs $\alpha$, $\gamma$? | GPU note |
|---|---|---|---|---|
| **Median lattice rule** | $r$ random vectors | Median of $r$ integral estimates | No | $r$ integrand sweeps |
| **Best-of-r** ([Goda 2024](https://arxiv.org/pdf/2403.02660)) | Random prime $N \in [M/2, M]$, $r \propto \log M$ random vectors | Smallest computed worst-case error | Yes (the error formula uses them) | $O(rdM)$ cost, $O(dM)$ "if $O(\log M)$ computational nodes are available"; CBC is "harder to parallelize" |
| **Random prime, fixed vector** ([Kuo, Nuyens & Wilkes](https://arxiv.org/pdf/2304.10413)) | Only the number of points | One vector built offline | Yes, offline | One sweep; "the only random element is the choice of the number of function evaluations" |

The last two target a randomized error of $O(n^{-\alpha-1/2+\delta})$, half an order better than the deterministic rate ([Goda 2024](https://arxiv.org/pdf/2403.02660), [Kuo, Nuyens & Wilkes](https://arxiv.org/pdf/2304.10413)). The median rule's selling point is different: it is driven by the integrand itself, so it adapts when the weights are unknown.

## ***Where It Is Now***
---
*As of December 2026, median lattice rules are established theory with one serious GPU user, pySecDec. No vendor library offers them, and new work is extending medians from integration to function approximation.*

- **Libraries.** cuRAND and rocRAND still ship only Sobol' among QMC families (see [[Rank-1 Lattice Rules and Higher-Order Nets on GPUs]]). pySecDec's latest PyPI release is 1.6.6 (Oct 27, 2025) ([PyPI](https://pypi.org/project/pySecDec)); the 1.6 papers describe median rules as available in both the old and new integrators but "not yet the default", enabled with `lattice_candidates` ([pySecDec 1.6 proceedings](https://arxiv.org/pdf/2311.00492)). I could not confirm whether a later 1.6.x release changed that default.
- **QMCPy.** Passing an integer $M$ as `generating_vector` to `qp.Lattice` draws a random vector supporting up to $2^M$ points; its demo takes the median of $r = 11$ random lattices ([QMCPy demo](https://qmcpy.readthedocs.io/en/latest/demo_rst/lattice_random_generator.html)). A student study with QMCPy found median of means beat mean of means above about $10^3$ points, and for lattices "almost always" ([Zhang](https://arxiv.org/pdf/2501.10440)).
- **Survey view.** Owen's August 2026 survey treats the median as the answer to misspecified weights and heavy-tailed scrambled estimates, and cites Pan (2026) for an RMSE of $O(n^{-\alpha-1/2+\epsilon})$ with $R \ge m$ replicates under finite generalized Hardy–Krause variation ([Owen 2026](https://arxiv.org/pdf/2608.17143)).
- **Beyond the unit cube.** Ye, Dick and Wang (2025) extend median QMC to unbounded integrands on $\mathbb{R}^s$; with $k = 11$ it matched CBC on Asian option pricing and on a 30-dimensional elliptic PDE with lognormal coefficients, without choosing weights ([Ye, Dick & Wang](https://arxiv.org/html/2503.05334v4)).
- **Function approximation.** Pan, Cai, Dick, Goda and Kritzer (2026) estimate Fourier coefficients with $R$ random-vector lattices and take a componentwise median per coefficient, proving nearly optimal $L_p$ rates and noting a "fast implementation via the Fast Fourier Transform" ([Pan et al. 2026](https://arxiv.org/pdf/2603.05271)). A universal $L_2$ version needs no smoothness or weights ([Pan, Goda & Kritzer](https://arxiv.org/pdf/2509.24582)). On a GPU that maps naturally to $R$ batched FFTs plus a per-coefficient median, a design sketch rather than a shipped library (see [[FFT on GPUs]]).

## ***Trade-offs & Open Problems***
---
*The median buys robustness and freedom from tables at the price of $r$ integrations, a biased estimator, and weaker error bars. Whether it wins depends on how badly a fixed vector could fail.*

- **Cost against insurance.** With correct weights, CBC lattices beat the median rule in Goda and L'Ecuyer's tests; the median wins when the weights are wrong ([Goda & L'Ecuyer 2022](https://arxiv.org/abs/2201.09413)). Paying $r$ sweeps is worth it when you cannot vouch for the weights, or when an adaptive integrator amplifies a bad lattice.
- **Error bars.** A median of $r$ numbers has no simple standard error. Pan and Owen note that usual median-of-means intervals "would not reflect the increased precision", and call uncertainty quantification open ([Pan & Owen](https://arxiv.org/pdf/2208.05078)). Disteval sidesteps this by running $m$ shifts of the chosen lattice ([Heinrich et al.](https://arxiv.org/pdf/2305.19768)).
- **Bias.** The median of a randomized estimator is not its mean, so averaging medians across runs does not give an unbiased estimate ([Pan & Owen](https://arxiv.org/pdf/2208.05078)).
- **Theory against practice for $r$.** Some theorems ask for $O(\log N)$ or $O((\log N)^2)$ candidates; experiments use 11 to 15 ([Ye, Dick & Wang](https://arxiv.org/html/2503.05334v4), [Pan & Owen](https://arxiv.org/pdf/2208.05078)).
- **Extensibility.** A random vector drawn for one $n$ is not automatically a good embedded sequence for $2n$; an adaptive GPU integrator that doubles $n$ has to decide whether to redraw. Disteval builds lattices per integrand and requested size ([Heinrich et al.](https://arxiv.org/pdf/2305.19768)).
- **Memory for many candidates.** $r \times d$ words fit in constant memory only up to about 1,000 dimensions at $r = 15$ (worked out above); larger problems move $\mathbf{z}$ to cached global memory.
- **Reproducibility.** The answer depends on the seed and, through float reductions, on summation order, so record the seed and use deterministic reductions if results must match bit for bit.

## ***Resources***
---
*Start with Goda and L'Ecuyer for the idea, Heinrich et al. for GPU evidence, and Owen's survey for where medians sit among RQMC tools.*

- Goda & L'Ecuyer, [Construction-free median quasi-Monte Carlo rules for function spaces with unspecified smoothness and general weights](https://arxiv.org/abs/2201.09413), SIAM J. Sci. Comput. 44(4), 2022 ([GERAD record](https://gerad.ca/en/papers/G-2022-14)): the method, the theorem, the misspecified-weights experiment.
- Goda, Suzuki & Matsumoto, [A universal median quasi-Monte Carlo integration](https://arxiv.org/pdf/2209.13186): scrambled nets and polynomial lattices, the $r = -2\ln(4\theta)$ rule.
- Heinrich, Jones, Kerner, Magerya, Olsson, Schlenk, [Numerical scattering amplitudes with pySecDec](https://arxiv.org/pdf/2305.19768): Disteval, `lattice_candidates`, A100 timings.
- [Evaluating scattering amplitudes with pySecDec 1.6](https://arxiv.org/pdf/2311.00492): unlucky lattices, the $7\cdot10^{10}$ cap, GPU throughput.
- Pan & Owen, [1-D](https://arxiv.org/pdf/2111.12676) and [multidimensional](https://arxiv.org/pdf/2208.05078) median of means for randomized nets.
- Owen, [Randomized quasi-Monte Carlo integration](https://arxiv.org/pdf/2608.17143) (Aug 2026), §5.7 on medians.
- Goda, [A randomized lattice rule without component-by-component construction](https://arxiv.org/pdf/2403.02660): best-of-r.
- Kuo, Nuyens & Wilkes, [Random-prime–fixed-vector randomised lattice-based algorithm](https://arxiv.org/pdf/2304.10413).
- Ye, Dick & Wang, [A median QMC method for unbounded integrands over $\mathbb{R}^s$](https://arxiv.org/html/2503.05334v4).
- Pan, Goda & Kritzer, [Universal $L_2$-approximation using median lattice algorithms](https://arxiv.org/pdf/2509.24582); Pan, Cai, Dick, Goda & Kritzer, [Worst-case $L_p$-approximation using median lattice algorithms](https://arxiv.org/pdf/2603.05271).
- QMCPy, [Random lattice generators are not bad](https://qmcpy.readthedocs.io/en/latest/demo_rst/lattice_random_generator.html); Zhang, [Median-of-means sampling for the Keister function](https://arxiv.org/pdf/2501.10440).

## ***Related Notes***
---
*This note sits on top of the lattice note and borrows its kernel; the planned notes below take medians into kernel methods, physics integrators and finance.*

- [[Rank-1 Lattice Rules and Higher-Order Nets on GPUs]] — The lattice rule, CBC vectors and the fused 32-bit kernel this note extends.
- [[Quasi-Monte Carlo on GPUs]] — Sobol', scrambling and RQMC error bars.
- [[Random Number Generation on GPUs]] — Seeds and counter-based generators for drawing vectors and shifts.
- [[Constant Memory and the Constant Caches]] — Where $r \times d$ candidate words live.
- [[Read-Only Data Cache and Load Cache Hints]] — The fallback for large $r \times d$.
- [[Kernel Fusion]] — Generating points inside the integrand.
- [[Parallel Reduction and Scan]] — Per-candidate block sums.
- [[Deterministic and Batch-Invariant Kernels]] — Reproducible medians.
- [[Sorting and Hashing on GPUs]] — Why a dozen numbers need no GPU sort.
- [[FFT on GPUs]] — Batched FFTs for median lattice approximation.
- [[Fast Kernel Methods on Lattices and Digital Nets]] — FFT- and FWHT-diagonalizable kernels on the same point sets; Bayesian error bars without replicates.
- [[GPU Integrators for Feynman Loop Integrals]] — Planned: pySecDec's integrators in depth.
- [[Monte Carlo Option Pricing on GPUs]] — Planned: where median QMC has been tested on Asian options.
- [[Bayesian Cubature and Probabilistic Error Bars for QMC]] — Gaussian-process error bars from one randomized sequence instead of several.
