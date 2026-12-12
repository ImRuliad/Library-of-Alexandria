---
tags:
  - gpu-programming
  - libraries
  - quasi-monte-carlo
  - bayesian-cubature
  - error-estimation
  - gaussian-processes
  - lattice-rules
  - digital-nets
aliases:
  - Bayesian Cubature
  - Probabilistic Error Bars for QMC
  - QMC Stopping Criteria
  - Bayesian QMC
status: complete
sources:
  - https://arxiv.org/pdf/1809.09803
  - https://link.springer.com/chapter/10.1007/978-3-031-10193-9_15
  - https://arxiv.org/html/2510.24604v1
  - https://arxiv.org/pdf/2511.21915
  - https://arxiv.org/pdf/1702.01491
  - https://arxiv.org/pdf/1410.8615
  - https://www.informs-sim.org/wsc23papers/037.pdf
  - https://arxiv.org/html/2504.18677v2
  - https://arxiv.org/abs/1512.00933v2
  - https://qmcsoftware.github.io/QMCSoftware/api/stopping_criteria/
  - https://qmcsoftware.github.io/QMCSoftware/blogs/bayesian-stopping-criteria/
  - https://www.nvidia.com/en-us/data-center/h100/
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Ways to Put an Error Bar on QMC|Three Ways to Put an Error Bar on QMC]]
    - [[#The Bayesian Credible Interval|The Bayesian Credible Interval]]
    - [[#Empirical Bayes, Full Bayes and GCV|Empirical Bayes, Full Bayes and GCV]]
    - [[#Periodizing Transforms|Periodizing Transforms]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Adaptive Loop|The Adaptive Loop]]
    - [[#The Error Bar on a GPU in PyTorch|The Error Bar on a GPU in PyTorch]]
    - [[#What Replicates Cost|What Replicates Cost]]
    - [[#A Coverage Check|A Coverage Check]]
    - [[#Adaptive-Smoothness Walsh Kernels|Adaptive-Smoothness Walsh Kernels]]
    - [[#Bayesian Multilevel QMC|Bayesian Multilevel QMC]]
    - [[#Worked Example - One Sequence vs 16 Replicates on an H100|Worked Example: One Sequence vs 16 Replicates on an H100]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A QMC estimate is only useful with an error bar, and there are three ways to get one: random replicates, deterministic bounds from Fourier or Walsh coefficients, and a Gaussian-process credible interval. Bayesian cubature is the third, and on lattices and digital nets it costs one FFT or fast Walsh-Hadamard transform per step.*

- **What it is.** Treat the integrand as a Gaussian process (GP), fit its hyperparameters to the function values, and report the posterior of the integral. With a normalized kernel the point estimate is the plain QMC average, so the GP only supplies the error bar, a 99% credible half-width of $2.58\,s\sqrt{\cdot}$ ([Jagadeeswaran & Hickernell 2019](https://arxiv.org/pdf/1809.09803)).
- **Why it matters on GPUs.** Replicates split the budget: $R$ independent randomizations of $N/R$ points each. Bayesian cubature uses one randomized sequence of all $N$ points, which for a sequence converging faster than $N^{-1/2}$ is a more accurate estimate for the same evaluations ([Sorokin thesis](https://arxiv.org/pdf/2511.21915), [Sorokin et al. 2025](https://arxiv.org/html/2510.24604v1)).
- **The catch.** The credible intervals are conservative, sometimes wildly: true errors ranged from near the tolerance down to $10^{-7}$ of it on lattices ([Jagadeeswaran & Hickernell 2019](https://arxiv.org/pdf/1809.09803)), and lattice error bars "often proved unreliable" when periodization did not fit the integrand ([Sorokin et al. 2025](https://arxiv.org/html/2510.24604v1)). Digital-net error bars were "reliable, although, in some cases, mildly conservative".
- **The baseline it competes with.** Plain Student-$t$ intervals over RQMC replicates had the best coverage of three interval methods in a 2,400-case study, failing 3 times against 81 for bootstrap-$t$ and 1,698 for percentile bootstrap ([L'Ecuyer et al. 2023](https://www.informs-sim.org/wsc23papers/037.pdf)).
- **Status (Dec 2026).** Available as `CubQMCBayesLatticeG` and `CubQMCBayesNetG` in QMCPy and as fast Bayesian cubature in FastGPs on PyTorch. No GPU library from a vendor offers any QMC stopping criterion.

## ***The Problem***
---
*QMC converges faster than Monte Carlo, but its deterministic points give no variance to estimate. Without an error estimate you cannot decide when to stop, and on a GPU a wrong stop wastes either accuracy or a lot of compute.*

Monte Carlo has a free error bar: the sample standard deviation over $\sqrt{n}$, plus the central limit theorem. Quasi-Monte Carlo (QMC) replaces random points with a lattice or digital net (see [[Quasi-Monte Carlo on GPUs]] and [[Rank-1 Lattice Rules and Higher-Order Nets on GPUs]]). Its points are not independent, so the sample variance of $f(x_i)$ says nothing about the error of the average. The classical Koksma-Hlawka bound (discrepancy times variation) is real but not computable in practice.

An adaptive integrator needs to answer one question each time it doubles $n$: is $|\mu - \hat\mu_n| \le \varepsilon$ yet? The three answers on offer each cost something different:

| Approach | What it costs | What it guarantees |
|---|---|---|
| RQMC replicates (Student-$t$) | $R$ independent randomizations, each with $N/R$ points: less accuracy per evaluation | Asymptotic coverage as $R \to \infty$ only ([Jain et al. 2026](https://arxiv.org/html/2504.18677v2)) |
| Cone-based deterministic bound | One sequence plus an FFT or FWHT; user-set cone parameters | Holds for every integrand in a "cone" of functions whose Fourier or Walsh coefficients decay steadily ([Hickernell et al. 2018](https://arxiv.org/pdf/1702.01491)) |
| Bayesian credible interval | One sequence, an FFT or FWHT, and a hyperparameter search | Holds with 99% probability if the integrand really is a draw from the fitted GP ([Jagadeeswaran & Hickernell 2019](https://arxiv.org/pdf/1809.09803)) |

The GPU angle is that function evaluations dominate the bill. A Darcy-flow integrand in the Bayesian multilevel QMC paper "required over 12 hours running in parallel on 5 NVIDIA A100 80 GB GPUs" just to generate data ([Sorokin et al. 2025](https://arxiv.org/html/2510.24604v1)). An error estimate that needs fewer of those evaluations, or stops sooner, saves GPU hours directly.

## ***Foundations***
---
*Every QMC error bar rests on an assumption about the integrand: that its randomized estimates are roughly normal, that its Fourier coefficients decay steadily, or that it looks like a GP draw. Knowing which assumption you made tells you how the error bar can fail.*

### Three Ways to Put an Error Bar on QMC

1. **Replicates.** Randomize the point set $R$ times (random shift for lattices, digital shift or scrambling for nets), compute $R$ independent estimates $\hat\mu^{(1)},\dots,\hat\mu^{(R)}$, and report
   $$\bar\mu \pm t_{R-1,\,1-\alpha/2}\,\frac{\hat\sigma}{\sqrt{R}}, \qquad \hat\sigma^2 = \frac{1}{R-1}\sum_{r}\big(\hat\mu^{(r)}-\bar\mu\big)^2 .$$
   *In words:* run the whole QMC estimate several times with fresh randomness and use how much the answers disagree. QMCPy's `CubQMCRepStudentT` does this with `alpha=0.01` and an optional `inflate` factor ([QMCPy docs](https://qmcsoftware.github.io/QMCSoftware/api/stopping_criteria/)). The planned [[RQMC Error Estimation and Confidence Intervals]] note covers this route in depth.
2. **Cone-based bounds.** For a shifted lattice or digital net, the error is a sum of the integrand's Fourier or Walsh coefficients at wavenumbers the point set aliases to zero. The discrete transform of the data estimates those coefficients, and
   $$|\mu - \hat\mu_n| \le \mathfrak{C}(m)\, \widetilde{S}_{m-r,m}(f), \qquad n = 2^m,$$
   where $\widetilde{S}$ sums the absolute discrete coefficients in a band of moderate wavenumbers and $\mathfrak{C}(m)$ is an inflation factor, by default $5 \times 2^{-m}$ ([Hickernell et al. 2018](https://arxiv.org/pdf/1702.01491)). *In words:* if the coefficients you can see are decaying steadily, the ones you cannot see are bounded by them. The guarantee holds for integrands in the "cone" of steadily decaying spectra; a function with high-wavenumber noise "lies outside" it. QMCPy's `CubQMCLatticeG` and `CubQMCNetG` implement this with `fudge=5.0 * 2.0 ** (-m)` ([QMCPy docs](https://qmcsoftware.github.io/QMCSoftware/api/stopping_criteria/)).
3. **Bayesian cubature.** Model $f \sim \mathcal{GP}(m, s^2 C_\theta)$; then $\mu = \int f$ is Gaussian too, and you stop when $\mathbb{P}[|\mu - \hat\mu_n| \le \varepsilon] \ge 99\%$ ([QMCPy blog](https://qmcsoftware.github.io/QMCSoftware/blogs/bayesian-stopping-criteria/)).

Both 2 and 3 need one randomized sequence and one fast transform per doubling. The same transform appears in both; they differ in how they turn the transformed data into a bound.

### The Bayesian Credible Interval

With kernel vector $c_\theta(X)$ of $\int C_\theta(t, x_i)\,dt$ values, Gram matrix $\mathsf{C}_\theta$, and $c_{0,\theta} = \iint C_\theta$, the 99% half-width is

$$
\mathrm{err}_{\mathrm{CI}} = 2.58\, s\,\sqrt{c_{0,\theta} - c_\theta^{\top}\mathsf{C}_\theta^{-1} c_\theta}
$$

([Jagadeeswaran & Hickernell 2019](https://arxiv.org/pdf/1809.09803)). *In words:* 2.58 is the 99.5% normal quantile, $s$ is the fitted size of the integrand's wiggles, and the square root is how much prior uncertainty about $\int f$ the $n$ data points failed to remove. "Naturally, 2.58 and 99% can be replaced by other quantiles and credible levels."

On a rank-1 lattice with a matching shift-invariant kernel normalized so $c_0 = 1$ and $c = \mathbf{1}$, everything reduces to the FFT eigenvalues $\lambda_i$ of the Gram matrix and the FFT $\tilde y$ of the data (see [[Fast Kernel Methods on Lattices and Digital Nets]]). The empirical-Bayes half-width becomes

$$
\mathrm{err}_{\mathrm{EB}} = \frac{2.58}{n}\sqrt{\frac{\mathring\lambda_1}{\lambda_1}\sum_{i=2}^{n}\frac{|\tilde y_i|^2}{\lambda_i}}, \qquad \mathring\lambda_1 = \lambda_1 - n
$$

([Jagadeeswaran & Hickernell 2019](https://arxiv.org/pdf/1809.09803), eq. 40a). *In words:* the sum is how much of the data's energy sits in frequencies the kernel considers unlikely, which is what sets $s$; the factor $\mathring\lambda_1/\lambda_1$ is the leftover prior variance of the integral. $\mathring\lambda_1$ is computed from the kernel minus its constant term, which avoids the catastrophic cancellation in $1 - n/\lambda_1$.

### Empirical Bayes, Full Bayes and GCV

The hyperparameters $\theta$ (and $s$) must be chosen from the same data. The lattice paper gives three ways ([Jagadeeswaran & Hickernell 2019](https://arxiv.org/pdf/1809.09803)):

| Method | How $\theta$ and $s$ are set | Interval |
|---|---|---|
| Empirical Bayes (EB, MLE) | Maximize the marginal likelihood | $2.58\, s_{\mathrm{EB}}\sqrt{\cdot}$ |
| Full Bayes | Non-informative prior $\propto 1/\lambda$ on mean and scale; integrate them out | $t_{n-1,\,0.995}\,\hat\sigma_{\mathrm{full}}$: the centered, scaled integral "has a Student's t-distribution with n-1 degrees of freedom", so the interval is wider than EB, though similar for large $n$ |
| Generalized cross-validation (GCV) | Minimize leave-out prediction error | $2.58\, s_{\mathrm{GCV}}\sqrt{\cdot}$; reached the tolerance fastest on the Gaussian and Keister tests |

QMCPy exposes the choice as `errbd_type` in `'MLE'`, `'GCV'` or `'FULL'` ([QMCPy docs](https://qmcsoftware.github.io/QMCSoftware/api/stopping_criteria/)). The lattice kernel is $K_\theta(x) = \prod_l \big[1 - (-1)^r \eta\, B_{2r}(x_l)\big]$: $r$ sets smoothness, $\eta$ sets how much the output fluctuates. The examples fix $r$ and fit only $\eta$; fitting both "is a technical challenge, not a limitation of our theory" ([Jagadeeswaran & Hickernell 2019](https://arxiv.org/pdf/1809.09803)).

### Periodizing Transforms

Shift-invariant lattice kernels assume $f$ is periodic on $[0,1]^d$. A non-periodic integrand is made periodic by a change of variables $f(x) = g(\Psi(x))\prod_l \Psi'(x_l)$, which keeps the integral ([Jagadeeswaran & Hickernell 2019](https://arxiv.org/pdf/1809.09803)):

| Transform | $\Psi(x)$ | Smoothness of $f$ |
|---|---|---|
| Baker's (tent) | $1 - 2\lvert x - \tfrac12\rvert$ | Continuous, but derivative jumps |
| Sidi $C^1$ | $x - \dfrac{\sin 2\pi x}{2\pi}$, $\Psi'(x) = 1 - \cos 2\pi x$ | $C^1$ periodic |
| Sidi $C^2$ | $\dfrac{8 - 9\cos\pi x + \cos 3\pi x}{16}$ | $C^2$ periodic |

*In words:* the Sidi maps squeeze points toward the edges of the cube and multiply by a weight that vanishes there, so the transformed function and its first derivatives match at 0 and 1. The price is that "smoothness-preserving periodizing transforms ... often create large bumps in the function", which "degrade SI kernel based estimates" ([Sorokin thesis](https://arxiv.org/pdf/2511.21915)). QMCPy's `CubQMCBayesLatticeG` defaults to `ptransform="C1SIN"` with `order=2`; the cone-based `CubQMCLatticeG` defaults to `"BAKER"` ([QMCPy docs](https://qmcsoftware.github.io/QMCSoftware/api/stopping_criteria/)). Digital-net kernels need no periodization, which is a main reason the newer work prefers them.

## ***How We Got Here***
---
*Error estimation for QMC went from replicates (always available, never justified for small R) to provable cone bounds to Bayesian intervals that became cheap only when kernels were matched to point sets.*

| Year | Step | Source |
|---|---|---|
| Before 2014 | Randomized QMC by random shifts and scrambling; standard errors over independent replicates (or internal replications) become the usual practice | [Hickernell et al. 2018](https://arxiv.org/pdf/1702.01491) |
| 2016 | Cone-based adaptive cubature with digital sequences (`cubSobol_g`) and lattices (`cubLattice_g`) in MATLAB GAIL | [Hickernell & Jiménez Rugama](https://arxiv.org/pdf/1410.8615) |
| 2018 | Survey: replicate methods have "no theoretical justification"; cone methods do | [Hickernell et al. 2018](https://arxiv.org/pdf/1702.01491) |
| 2019 | Briol et al., "Probabilistic integration" in Statistical Science: posterior contraction rates for Bayesian quadrature, the case for probabilistic numerics | [arXiv 1512.00933](https://arxiv.org/abs/1512.00933v2) |
| 2019 | Jagadeeswaran & Hickernell: fast automatic Bayesian cubature on lattices, EB/full Bayes/GCV, periodizing transforms, $O(n\log n)$ | [Stat. Comput.](https://arxiv.org/pdf/1809.09803) |
| 2022 | Same with Sobol' points, Walsh kernels and the FWHT; in GAIL and QMCPy | [Springer chapter](https://link.springer.com/chapter/10.1007/978-3-031-10193-9_15) |
| 2023 | L'Ecuyer, Nakayama, Owen & Tuffin: Student-$t$ RQMC intervals cover well in practice; bootstrap variants do worse | [WSC 2023](https://www.informs-sim.org/wsc23papers/037.pdf) |
| Oct 2025 | Fast Bayesian multilevel QMC: no replicates, adaptive-smoothness Walsh kernels, greedy doubling allocation | [Sorokin et al.](https://arxiv.org/html/2510.24604v1) |
| Nov 2025 | Sorokin thesis: FastGPs on PyTorch with GPU support and fast Bayesian cubature | [Thesis](https://arxiv.org/pdf/2511.21915) |
| 2025–26 | Empirical Bernstein and betting intervals: finite-sample RQMC coverage for bounded integrands | [Jain et al.](https://arxiv.org/html/2504.18677v2) |

## ***How It Works***
---
*The loop is: evaluate $f$ on the next block of points, transform, fit hyperparameters, compute the half-width, and stop or double. On a GPU the integrand is the heavy step; the error bar is a few memory-bound transforms that can be batched across hyperparameter candidates.*

### The Adaptive Loop

```mermaid
flowchart TD
    A["n = n_init (power of 2)<br/>one random shift or digital shift"] --> B["Evaluate f on points n/2..n-1<br/>(GPU: the expensive part)"]
    B --> C["Transform data: ỹ = FFT(y) or FWHT(y)<br/>reuse first half's transform"]
    C --> D["Fit θ: minimize EB / GCV loss<br/>(each try: kernel column + FFT)"]
    D --> E["Half-width err from λ and ỹ"]
    E --> F{"err ≤ ε<br/>or n = n_limit?"}
    F -- no --> G["n ← 2n"] --> B
    F -- yes --> H["Return sample mean ± err"]
```

QMCPy's Bayesian criteria start at `n_init=2**8` and stop at `n_limit=2**22`; the cone criteria start at `2**10` and allow up to `2**35` (nets) or `2**30` (lattices) ([QMCPy docs](https://qmcsoftware.github.io/QMCSoftware/api/stopping_criteria/)). The lower Bayesian limit reflects that every doubling refits hyperparameters. The point order must be natural or radical-inverse so that the first $2^m$ points are always a complete lattice or net; see [[Fast Kernel Methods on Lattices and Digital Nets#Ordering - Natural, Linear and Bit-Reversed|ordering]].

### The Error Bar on a GPU in PyTorch

A sketch of the empirical-Bayes half-width for a lattice in linear order, searching a grid of $\eta$ values in one batched transform. This illustrates the method; it is not QMCPy's or FastGPs' code.

```python
import torch

def eb_halfwidth(x, y, r=2, etas=torch.logspace(-3, 3, 64)):
    # x: (n, d) shifted lattice, linear order, x[0] = shift; y: (n,) = f(x); float64 on cuda
    n = y.numel()
    t = (x - x[0]) % 1.0                                   # differences to point 0: first Gram column
    B = t*t - t + 1/6 if r == 1 else t**4 - 2*t**3 + t**2 - 1/30   # Bernoulli B_2 or B_4
    sign = 1.0 if r == 1 else -1.0                         # 1 - (-1)^r * eta * B_2r
    etas = etas.to(y)
    cols = torch.prod(1 + sign * etas[:, None, None] * B, dim=2)    # (G, n): one column per eta
    lam = torch.fft.fft(cols).real                         # (G, n) eigenvalues, one batched cuFFT
    yt2 = torch.fft.fft(y).abs()[1:] ** 2                  # data energy per frequency, once
    ok = (lam > 0).all(dim=1)                              # drop eta values that break positivity
    quad = (yt2 / lam[:, 1:]).sum(dim=1)
    loss = torch.log(quad) + torch.log(lam).mean(dim=1)    # EB loss in the lattice paper's form
    loss[~ok] = float("inf")
    g = torch.argmin(loss)
    lr = (lam[g, 0] - n) / lam[g, 0]                       # leftover prior variance of the integral
    return y.mean(), 2.58 / n * torch.sqrt(lr * quad[g])
```

Line by line:

- `t` is the first column's argument: on a lattice $x_k - x_0 \bmod 1 = \{k z/n\}$, so the random shift cancels and the Gram matrix is the same for every shift.
- `cols` evaluates the product kernel for all $G$ candidate $\eta$ at once. It is $G \cdot n \cdot d$ multiply-adds, one fused elementwise pass on the GPU.
- `torch.fft.fft(cols)` is a batched cuFFT over $G$ columns of length $n$: the whole hyperparameter grid costs one transform call instead of $G$ optimizer steps. Gradient-based search, as FastGPs does with autograd, uses fewer kernel columns but runs them one after another.
- `yt2` is computed once per $n$. Index 0 is dropped because the constant (mean) component is not part of the scale estimate.
- `loss` is $\log\big(\sum_{i\ge2} |\tilde y_i|^2/\lambda_i\big) + \frac1n\sum_i \log\lambda_i$, the profile likelihood after $s$ is maximized out.
- `lr` is $\mathring\lambda_1/\lambda_1$. Here $\lambda_1 - n$ is fine numerically for moderate $\eta$; a production code computes $\mathring\lambda_1$ from the kernel without its constant term, as the paper does.
- The last line is eq. 40a. The returned estimate is the plain sample mean, because the kernel is normalized.

A line-for-line NumPy port of this function, run on a CPU, matched the half-widths of the script behind the [[#A Coverage Check|coverage check]] to within the $\eta$ grid spacing. The PyTorch version itself was not run for this note. For digital nets, replace the Bernoulli kernel with a Walsh kernel and the FFT with an FWHT (see [[Fast Kernel Methods on Lattices and Digital Nets#The FWHT Side|the FWHT side]]).

### What Replicates Cost

Suppose one randomized sequence has root-mean-square error $\approx C n^{-a}$. Splitting $N$ evaluations into $R$ replicates of $N/R$ points and averaging gives

$$
\mathrm{RMSE}_{R} \approx \frac{C\,(N/R)^{-a}}{\sqrt{R}} = C\,N^{-a}\,R^{\,a - 1/2}.
$$

*In words:* compared with one sequence of $N$ points, replicates multiply the error by $R^{a-1/2}$. For plain Monte Carlo ($a = \tfrac12$) the split is free. For scrambled Sobol' on smooth integrands ($a = \tfrac32$), $R = 16$ costs a factor $16^{1} = 16$ in error; at $R = 25$, the count the MLQMC paper says the literature "often uses", it is 25. That penalty is the main argument for single-sequence error bars ([Sorokin et al. 2025](https://arxiv.org/html/2510.24604v1)). The formula is this note's own algebra from the stated rates.

Small $R$ is the usual compromise. The MLQMC paper used $R = 8$, calling it "rather aggressive in comparison to existing literature", and cites L'Ecuyer et al. for coverage failures only at $R = 5$ ([Sorokin et al. 2025](https://arxiv.org/html/2510.24604v1)). In L'Ecuyer et al.'s 2,400 tasks (95% nominal, failure below 92.7%), Student-$t$'s 15 lowest coverages all occurred at $R = 5$ ([L'Ecuyer et al. 2023](https://www.informs-sim.org/wsc23papers/037.pdf)).

On a GPU, replicates are easy to parallelize: an $R \times n$ grid of points, one scramble per row, and a [[Segmented Reductions and Sorts on GPUs|segmented reduction]] per row. That convenience is real, but it does not pay back the $R^{a-1/2}$ accuracy loss when $f$ is expensive.

### A Coverage Check

A small experiment written for this note (NumPy on a CPU, 200 independent random shifts per row) integrates $g(x) = e^{x_1 x_2}$ on $[0,1]^2$, whose exact value is $\mathrm{Ei}(1) - \gamma \approx 1.3179022$. All rows use $N = 1024$ evaluations. Lattice generating vectors were chosen by a quick search on a smoothness criterion ($z = (1, 275)$ for $n = 1024$, $(1, 47)$ for $n = 128$); $\eta$ was fitted by grid search on the EB loss.

| Method (99% nominal) | Coverage | Median half-width ÷ true error | Median true error |
|---|---|---|---|
| Bayesian EB, Sidi $C^1$, $r = 2$, one shift of 1024 | 1.000 | 592 | $4.7\times10^{-9}$ |
| Bayesian EB, Sidi $C^1$, $r = 1$, one shift of 1024 | 1.000 | 218,681 | $5.0\times10^{-9}$ |
| Bayesian EB, baker's, $r = 1$, one shift of 1024 | 1.000 | 164 | $1.7\times10^{-6}$ |
| Student-$t$, 8 shifts of 128, baker's | 1.000 | 4.8 | $2.9\times10^{-5}$ |
| Student-$t$, 8 shifts of 128, Sidi $C^1$ | 0.990 | 5.3 | $5.1\times10^{-7}$ |

*Reading the table:*

- **Accuracy.** For the same 1,024 evaluations, one Sidi-transformed sequence was about 100 times more accurate than 8 replicates of 128 ($4.7\times10^{-9}$ vs $5.1\times10^{-7}$). That is the $R^{a-1/2}$ penalty at work.
- **Error bars.** Every Bayesian interval covered, but by factors of hundreds to hundreds of thousands. The $r = 1$ kernel on a $C^1$-periodized integrand underestimates the smoothness, so it predicts a much slower decay than happens. The replicate intervals were about 5 times the true error, close to what a 99% interval should be.
- **Consistency with the papers.** The original lattice paper reports the same pattern: intervals that "wildly overestimate" the error for smooth test functions, with true error down to $10^{-7}$ of the tolerance ([Jagadeeswaran & Hickernell 2019](https://arxiv.org/pdf/1809.09803)). One function in two dimensions is not a benchmark; treat these numbers as an illustration.

In an adaptive loop, an over-wide interval means the algorithm keeps doubling after it already has the answer. Here, a Bayesian loop with $\varepsilon = 10^{-6}$ would not have stopped at $n = 1024$ even though the error was already $5\times10^{-9}$. Conservative error bars waste evaluations; overconfident ones return wrong answers. Bayesian cubature on lattices errs on the first side.

### Adaptive-Smoothness Walsh Kernels

Digital-net kernels are discontinuous, and a fixed-order kernel bakes in one smoothness. The 2025 MLQMC paper uses a weighted sum

$$
R(x, x') = \beta_1 \widetilde R_1 + \beta_2 \widetilde R_2 + \beta_3 \widetilde R_3 + \beta_4 \widetilde R_4, \qquad \beta_\alpha > 0,
$$

inside the product kernel $K = \gamma \prod_j \big(1 + \eta_j R(x_j, x_j')\big)$, where $\widetilde R_\alpha$ is the order-$\alpha$ digitally-shift-invariant kernel ($\alpha = 1$ from Dick and Pillichshammer 2005, $\alpha \ge 2$ from Sorokin 2025). The paper calls this the first use of weighted sums of these kernels, letting the fitted weights select smoothness ([Sorokin et al. 2025](https://arxiv.org/html/2510.24604v1)). *In words:* rather than guess $r$ as in the lattice code above, let the likelihood decide how much of each smoothness order the data supports. That is exactly the fix the $r = 1$ row of the coverage table needs. All four orders share the same Hadamard eigenvectors, so the sum still diagonalizes with one FWHT. For the 3,844-dimensional Darcy problem the paper used only the $\alpha = 4$ kernel, which "enabled faster hyperparameter optimization and reduced storage".

### Bayesian Multilevel QMC

Multilevel methods write $\nu = \sum_\ell \mathbb{E}[Y_\ell]$ over a hierarchy of cheap-to-expensive approximations and choose $n_\ell$ per level. Classical MLQMC needs replicates on every level to estimate each level's variance. Bayesian MLQMC fits an independent GP to each level's differences and uses one shifted sequence per level; the paper calls it the first MLQMC method that "avoids the need for multiple randomizations on each level" ([Sorokin et al. 2025](https://arxiv.org/html/2510.24604v1)).

The key property is that the posterior variance of a level,

$$
\widehat V_{\ell, n_\ell} = \gamma_\ell\Big[1 - \Big(\frac{1}{n_\ell}\sum_i \mathcal{K}_\ell(x_{\ell,i}, x_{\ell,0})\Big)^{-1}\Big],
$$

is "only a function of the GP hyperparameters and the LD sampling locations", not of new function values. So the algorithm can *predict* what doubling a level would buy before paying for it. Algorithm 3 compares levels by cost-equalized doubling: for levels $\ell$ and $\ell'$ it sets $\hat n_{\ell'} = n_\ell C_\ell / C_{\ell'} + n_{\ell'}$ so both options cost the same, picks the larger projected drop in variance, and doubles that level. Non-power-of-2 sizes are projected by log-log interpolation ([Sorokin et al. 2025](https://arxiv.org/html/2510.24604v1)). The paper rejected a one-shot allocation because hyperparameters fitted on a pilot sample are not accurate enough.

For GPU work this is the most practical idea in the topic: the scheduler decides which simulator to launch next from a cheap transform, so the expensive kernels go where they reduce the error most.

### Worked Example - One Sequence vs 16 Replicates on an H100

Budget: $N = 2^{20}$ evaluations of a smooth integrand on an H100 SXM (3.35 TB/s HBM3, 67 TFLOPS FP64 Tensor Core, per [NVIDIA](https://www.nvidia.com/en-us/data-center/h100/)). Compare $R = 16$ scrambled replicates of $2^{16}$ points with one sequence of $2^{20}$ points plus a Bayesian error bar searched over $G = 64$ hyperparameter values.

| | 16 replicates of $2^{16}$ | One sequence + EB grid |
|---|---|---|
| Error at $a = 3/2$ | $16^{1} = 16\times$ larger | baseline |
| Extra GPU memory for the error bar | 16 partial sums | $G \times n$ complex128 $= 64 \times 2^{20} \times 16$ B $= 1$ GiB |
| Error-bar traffic per doubling | negligible | about 3 passes over 1 GiB $\approx 3$ GB, $\approx 1$ ms at HBM speed |
| Sensitivity to the integrand model | Asymptotic normality of 16 estimates | GP model fit; may be very conservative |

*Reading the table:* at a millisecond per doubling, the Bayesian error bar is noise next to $2^{20}$ evaluations of any integrand worth a GPU. The question is never the transform's cost, it is whether the interval is reliable. The memory figure is the one to watch: at $n = 2^{24}$ the same grid is 16 GiB, so a large search should run the grid in chunks or switch to gradient steps. The traffic and time are this note's estimates from the stated peak bandwidth, not measurements.

## ***Where It Is Now***
---
*As of December 2026, Bayesian cubature for QMC is a working, open-source method from one research group, recommended mainly with digital nets. Replicate-based Student-$t$ intervals remain the default in practice and the better-calibrated choice.*

- **Software.** QMCPy ships `CubQMCBayesLatticeG` (`ptransform="C1SIN"`, `order=2`) and `CubQMCBayesNetG` (order fixed at 1), both with `alpha=0.01`, `n_init=2**8`, `n_limit=2**22` and `errbd_type` in MLE, GCV or FULL, next to the cone-based `CubQMCLatticeG`/`CubQMCNetG` and replicate-based `CubQMCRepStudentT` ([QMCPy docs](https://qmcsoftware.github.io/QMCSoftware/api/stopping_criteria/)). FastGPs offers fast Bayesian cubature with "GPU support, enabled by the PyTorch stack" ([Sorokin thesis](https://arxiv.org/pdf/2511.21915)). MATLAB GAIL has `cubBayesLattice_g`, with $r = 1$ and $r = 2$ kernels ([Jagadeeswaran & Hickernell 2019](https://arxiv.org/pdf/1809.09803)).
- **Reliability, digital nets.** In Bayesian MLQMC across 250 trials, net-based error estimates were "reliable, although, in some cases, mildly conservative"; accurate on two ridge functions, conservative on others ([Sorokin et al. 2025](https://arxiv.org/html/2510.24604v1)).
- **Reliability, lattices.** Lattice error bars "often proved unreliable": on the Asian option and Darcy flow their rate constants were "at least an order of magnitude worse than their true errors for moderate to large budgets", blamed on "an unreasonable periodicity assumption". They were accurate on the lookback option and the elliptic PDE ([Sorokin et al. 2025](https://arxiv.org/html/2510.24604v1)).
- **Replicates as the reference.** In the same study, RQMC standard errors "closely matched the true errors for all problems" at $R = 8$ ([Sorokin et al. 2025](https://arxiv.org/html/2510.24604v1)). L'Ecuyer et al. found plain Student-$t$ the best of three interval methods ([WSC 2023](https://www.informs-sim.org/wsc23papers/037.pdf)).
- **New finite-sample intervals.** Empirical Bernstein and betting intervals (Jain, Hickernell, Owen & Sorokin, revised Jan 2026) give coverage that "holds for any integrand satisfying the given bounds" for integrands in a known $[a, b]$, at the cost of width: Student-$t$ intervals were narrower than the betting ones "99.6% of the time", and for $N = 1024$ the theory says the useful $n$ per replicate is 7 or fewer ([Jain et al.](https://arxiv.org/html/2504.18677v2)). These are a replicate method, so they give up the single-sequence accuracy.
- **GPUs.** No published paper reports GPU timings for the Bayesian error bar itself. The GPU appears as the integrand (Darcy flow on 5 A100s) ([Sorokin et al. 2025](https://arxiv.org/html/2510.24604v1)) and as the PyTorch backend of FastGPs. Neither cuRAND nor any NVIDIA library offers adaptive QMC or error estimation; see [[Random Number Generation on GPUs]] and [[Quasi-Monte Carlo on GPUs]].

## ***Trade-offs & Open Problems***
---
*Bayesian error bars trade calibration for accuracy per evaluation. They are worth it when evaluations are expensive and a conservative stop is acceptable, and a poor choice when you need an interval that means what it says.*

| Issue | What happens | Source or reasoning |
|---|---|---|
| **Conservative intervals** | True error can be $10^{-7}$ of the tolerance; the loop over-samples. In this note's check, half-widths were 164 to 218,681 times the true error. | [Jagadeeswaran & Hickernell 2019](https://arxiv.org/pdf/1809.09803); this note's experiment |
| **Model mismatch on lattices** | Periodizing transforms add bumps; lattice error bars can be an order of magnitude off. | [Sorokin et al. 2025](https://arxiv.org/html/2510.24604v1), [Sorokin thesis](https://arxiv.org/pdf/2511.21915) |
| **Smoothness choice** | A fixed kernel order mismatched to the integrand inflates or deflates the bar. Adaptive-smoothness Walsh kernels address this for nets; lattice codes fix $r$. | [Sorokin et al. 2025](https://arxiv.org/html/2510.24604v1); coverage check |
| **Coverage is not calibrated** | A 99% credible interval is a statement about a GP prior, not a frequency guarantee. On a Matérn example, the algorithm met the tolerance "95% of the time even though we used 99% credible intervals". | [Jagadeeswaran & Hickernell 2019](https://arxiv.org/pdf/1809.09803) |
| **Replicates cost accuracy** | $R^{a-1/2}$ error penalty for the same evaluations; free only for plain MC. | This note's algebra; [Sorokin et al. 2025](https://arxiv.org/html/2510.24604v1) |
| **Small-R replicate intervals** | Asymptotic only; worst coverage at $R = 5$. Finite-sample alternatives need a bounded integrand and are wider. | [L'Ecuyer et al. 2023](https://www.informs-sim.org/wsc23papers/037.pdf), [Jain et al.](https://arxiv.org/html/2504.18677v2) |
| **Cone bounds need parameters** | Guarantees hold only inside the cone; integrands with high-frequency noise fall outside, and cone membership cannot be fully checked from data. | [Hickernell et al. 2018](https://arxiv.org/pdf/1702.01491) |
| **Floating-point determinism** | A stopping rule compares a computed half-width with $\varepsilon$. If the FFT or reductions are not run-to-run deterministic, two runs near the threshold can stop at different $n$. Use deterministic reductions for reproducible runs. | Reasoning; see [[Deterministic Control Flow from Floating-Point Reductions]], [[Reproducible Floating-Point Summation]] and [[Deterministic and Batch-Invariant Kernels]] |
| **Precision** | The quadratic sum divides by small eigenvalues; FP64 is the default in the software. | [[Fast Kernel Methods on Lattices and Digital Nets#Trade-offs & Open Problems|Fast Kernel Methods trade-offs]] |

Open problems the sources raise: why lattice error bars fail on some problems and how to fix them without periodization, how to fit kernel order and shape together on lattices, and a theory for why small-$R$ Student-$t$ intervals work as well as they do, which Jain et al. say "is not yet theoretically understood" ([Jain et al.](https://arxiv.org/html/2504.18677v2)).

## ***Resources***
---
*Start with the lattice Bayesian cubature paper for the formulas, the 2018 survey for the landscape, and the 2025 MLQMC paper for the current reliability picture.*

- Jagadeeswaran & Hickernell, [Fast automatic Bayesian cubature using lattice sampling](https://arxiv.org/pdf/1809.09803) (Stat. Comput. 2019): credible intervals, EB/full Bayes/GCV, periodizing transforms, coverage tests.
- Jagadeeswaran & Hickernell, [Fast automatic Bayesian cubature using Sobol' sampling](https://link.springer.com/chapter/10.1007/978-3-031-10193-9_15) (Springer, 2022): the digital-net version.
- Sorokin, Robbe, Geraci, Eldred & Hickernell, [Fast Bayesian multilevel quasi-Monte Carlo](https://arxiv.org/html/2510.24604v1) (Oct 2025): adaptive-smoothness kernels, doubling allocation, reliability results.
- Sorokin, [Algorithms and scientific software for QMC, fast GP regression, and SciML](https://arxiv.org/pdf/2511.21915) (PhD thesis, Nov 2025): FastGPs, GPU support, periodization caveats.
- Hickernell, Jiménez Rugama & Li, [Adaptive quasi-Monte Carlo methods for cubature](https://arxiv.org/pdf/1702.01491) (2018): replicates vs cone-based bounds.
- Hickernell & Jiménez Rugama, [Reliable adaptive cubature using digital sequences](https://arxiv.org/pdf/1410.8615) (MCQMC 2014, publ. 2016): the cone method for Sobol' points.
- L'Ecuyer, Nakayama, Owen & Tuffin, [Confidence intervals for randomized quasi-Monte Carlo estimators](https://www.informs-sim.org/wsc23papers/037.pdf) (WSC 2023): coverage of Student-$t$ and bootstrap intervals.
- Jain, Hickernell, Owen & Sorokin, [Empirical Bernstein and betting confidence intervals for RQMC](https://arxiv.org/html/2504.18677v2) (arXiv 2504.18677, revised Jan 2026): finite-sample intervals.
- Briol, Oates, Girolami, Osborne & Sejdinovic, [Probabilistic integration: a role in statistical computation?](https://arxiv.org/abs/1512.00933v2) (Statistical Science, 2019): the broader case for Bayesian quadrature.
- QMCPy [stopping criteria API](https://qmcsoftware.github.io/QMCSoftware/api/stopping_criteria/) and [Bayesian stopping criteria explainer](https://qmcsoftware.github.io/QMCSoftware/blogs/bayesian-stopping-criteria/).

## ***Related Notes***
---
*The fast transforms come from the kernel-methods note, the point sets from the lattice and QMC notes, and the replicate alternative from the RQMC notes.*

- [[Fast Kernel Methods on Lattices and Digital Nets]] — How the Gram matrix becomes an FFT or FWHT; this note is about what the resulting error bar is worth.
- [[Quasi-Monte Carlo on GPUs]] — Sobol' points, scrambling and replicate-based RQMC.
- [[Rank-1 Lattice Rules and Higher-Order Nets on GPUs]] — The lattices and nets the error bars are computed on.
- [[Median Lattice Rules and Random Generating Vectors]] — Median-of-randomizations estimates, another way to use several randomizations.
- [[FFT on GPUs]] — Batched cuFFT for the hyperparameter grid.
- [[Random Hadamard Transforms in Low-Precision Training Kernels]] — Fast Walsh-Hadamard kernels in ML.
- [[Parallel Reduction and Scan]] — Replicate means and likelihood sums.
- [[Reproducible Floating-Point Summation]] — Deterministic sums for reproducible stopping decisions.
- [[Deterministic and Batch-Invariant Kernels]] — Run-to-run determinism on GPUs.
- [[Random Number Generation on GPUs]] — Random shifts and scrambles.
- [[RQMC Error Estimation and Confidence Intervals]] — Planned: replicate counts, Student-$t$ vs bootstrap-$t$, GPU replicate batching.
- [[Randomized Lattice Rules Without CBC]] — Planned: randomized lattice constructions.
- [[Monte Carlo Option Pricing on GPUs]] — Planned: the Asian and lookback options used as test problems.
- [[Segmented Reductions and Sorts on GPUs]] — Per-replicate statistics as fixed-size segmented reductions.
