---
tags:
  - gpu-programming
  - foundations
  - numerics
  - floating-point
  - error-analysis
  - low-precision
  - tensor-cores
aliases:
  - Rounding-Error Analysis
  - Error Bounds for GPU Kernels
  - gamma_n
  - Probabilistic Error Analysis
status: complete
sources:
  - https://arxiv.org/html/2511.10909v1
  - https://eprints.maths.manchester.ac.uk/2673/1/paper.pdf
  - https://www-pequan.lip6.fr/~tmary/doc/SharperProbAna.pdf
  - https://www-pequan.lip6.fr/~tmary/doc/BlockFMA.pdf
  - https://www-pequan.lip6.fr/~tmary/doc/FABsum.pdf
  - https://www.TUHH.De/ti3/paper/rump/OgRuOi05.pdf
  - https://peerj.com/articles/cs-330
  - https://arxiv.org/html/2512.07004v3
  - https://arxiv.org/abs/2412.19437
  - https://arxiv.org/abs/2209.05433
  - https://developer.nvidia.com/blog/accelerating-ai-training-with-tf32-tensor-cores/
  - https://arxiv.org/pdf/2607.18758
  - https://arxiv.org/html/2610.35420
  - https://arxiv.org/abs/2610.38983
  - https://arxiv.org/abs/2404.12556v2
  - https://arxiv.org/html/2411.18747v1
  - https://docs.nvidia.com/cutlass/4.8.0/media/docs/cpp/efficient_gemm.html
created: 2026-12-10
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Rounding Model and Unit Roundoff|The Rounding Model and Unit Roundoff]]
    - [[#Where gamma_n Comes From|Where gamma_n Comes From]]
    - [[#Backward Error, Forward Error and the Gauge|Backward Error, Forward Error and the Gauge]]
    - [[#Cancellation and the Condition Number|Cancellation and the Condition Number]]
    - [[#The Probabilistic sqrt(n) Bound|The Probabilistic sqrt(n) Bound]]
    - [[#When the Data Mean Is Zero|When the Data Mean Is Zero]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Worked Numbers - One Dot Product in Seven Formats|Worked Numbers - One Dot Product in Seven Formats]]
    - [[#The Error Budget of a GPU GEMM|The Error Budget of a GPU GEMM]]
    - [[#Mixed Precision - Input Rounding vs Accumulation|Mixed Precision - Input Rounding vs Accumulation]]
    - [[#Tree Reductions, Blocking and Split-K|Tree Reductions, Blocking and Split-K]]
    - [[#FP8 Accumulators and Promotion, Worked|FP8 Accumulators and Promotion, Worked]]
    - [[#Promotion in Code|Promotion in Code]]
    - [[#Cancellation in a Normalization Kernel, Worked|Cancellation in a Normalization Kernel, Worked]]
    - [[#When the Probabilistic Bound Breaks|When the Probabilistic Bound Breaks]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Rounding-error analysis turns "is this kernel accurate enough?" into arithmetic: count how many roundings each input passes through, multiply by the unit roundoff of each format, and scale by the size of what was added up. The classical worst case grows like n times u and is useless at BF16 or FP8; the probabilistic bound grows like the square root of n and matches what GPUs actually do, as long as rounding is unbiased.*

- **The model.** Every floating-point operation returns the exact result times $(1+\delta)$ with $|\delta| \le u$, the **unit roundoff**: $2^{-24}$ for FP32, $2^{-8}$ for BF16, $2^{-4}$ for FP8 E4M3. An $n$-term dot product picks up at most $n$ such factors per term, which multiply out to $1+\theta_n$ with $|\theta_n| \le \gamma_n = nu/(1-nu)$ ([Higham & Mary](https://eprints.maths.manchester.ac.uk/2673/1/paper.pdf)).
- **The bound.** $|\hat s - s| \le \gamma_n \sum_i |x_i||y_i|$. The right-hand sum, the **gauge**, measures how big the terms were, not how big the answer is. When terms cancel, the relative error is $\gamma_n$ times the **condition number** $\sum|x_iy_i| / |\sum x_iy_i|$ ([Ogita, Rump & Oishi](https://www.TUHH.De/ti3/paper/rump/OgRuOi05.pdf)).
- **The realistic version.** If rounding errors are independent with mean zero, the constant becomes $\tilde\gamma_n(\lambda) \approx \lambda\sqrt{n}\,u$ with high probability, whatever the order of summation ([Higham & Mary](https://eprints.maths.manchester.ac.uk/2673/1/paper.pdf)). If the *data* also has mean zero, the error barely grows with $n$ at all ([Higham & Mary, sharper analysis](https://www-pequan.lip6.fr/~tmary/doc/SharperProbAna.pdf)).
- **What GPU structure does.** Trees, blocking and split-K cut the number of roundings each term sees from $n$ to roughly $\log_2 n$ or $b + n/b$, so a GPU reduction is usually *more* accurate than a serial loop ([[Reproducible Floating-Point Summation]]). Mixed precision splits the budget: inputs rounded once at $u_{\text{low}}$, sums accumulated at $u_{\text{high}}$ ([Blanchard et al.](https://www-pequan.lip6.fr/~tmary/doc/BlockFMA.pdf)).
- **The catch.** Tensor cores are not IEEE: they mostly truncate and use narrow internal accumulators, 13 fractional bits for FP8 on Hopper ([Khattak & Mikaitis](https://arxiv.org/html/2512.07004v3)). Truncation is biased, which breaks the zero-mean assumption behind $\sqrt{n}$. That is why DeepSeek-V3 copied FP8 partial sums out to FP32 every 128 elements ([DeepSeek-V3](https://arxiv.org/abs/2412.19437)).

## ***The Problem***
---
*Every GPU kernel that sums things gets a slightly different answer from the reference, and there is no way to judge "slightly" without a bound. Low precision makes the question urgent, because the bounds people learned for FP64 stop meaning anything at BF16 and FP8.*

Three situations force the question:

| Situation | The question | What goes wrong without analysis |
|---|---|---|
| **Testing a kernel** | Is this output wrong, or just summed in a different order? | Fixed `atol`/`rtol` values either reject correct kernels or pass broken ones; tuned tolerances flagged up to 30% of correct runs once inputs shifted ([Shi, numoracle](https://arxiv.org/abs/2610.38983); see [[Correctness Checking for Generated Kernels]]) |
| **Choosing precision** | Can this GEMM take BF16 or FP8 inputs? Must it accumulate in FP32? | The FP16 worst-case bound "cannot guarantee even one digit of accuracy" once $n \ge 10^3$, yet measured errors are around $10^{-2}$ ([Higham & Mary](https://eprints.maths.manchester.ac.uk/2673/1/paper.pdf)). The classical answer says "never"; the real answer is "often" |
| **Choosing a decomposition** | Does split-K, Stream-K or a different tile size change accuracy? | Each changes the bracketing of every dot product, so the bits change ([[Deterministic and Batch-Invariant Kernels]]). Whether the *error* changes, and in which direction, needs the analysis below |

The scale matters. For a BF16 accumulation of $n = 4096$ terms, the classical constant is $nu = 4096 \cdot 2^{-8} = 16$: a bound on relative error of 1,600%, which says nothing. The probabilistic constant is $\sqrt{4096}\cdot 2^{-8} = 0.25$, which is honest about BF16 accumulation being bad. And FP32 accumulation of the same BF16 inputs gives $\sqrt{4096}\cdot 2^{-24} \approx 3.8\times10^{-6}$, which is why every [[Tensor Cores|tensor core]] path accumulates wide.

## ***Foundations***
---
*Six ideas carry the rest of the note: the one-line rounding model, how n roundings combine into gamma_n, the difference between backward and forward error, why cancellation inflates relative error, the probabilistic square-root-of-n bound, and why the mean of the data matters more than its sign.*

### The Rounding Model and Unit Roundoff

The standard model says each basic operation is exact up to one relative error ([Higham & Mary](https://eprints.maths.manchester.ac.uk/2673/1/paper.pdf)):

$$
\mathrm{fl}(a \;\mathrm{op}\; b) = (a \;\mathrm{op}\; b)(1+\delta), \qquad |\delta| \le u, \qquad \mathrm{op} \in \{+,-,\times,/\}
$$

With $p$ significand bits (counting the hidden bit) and round-to-nearest, $u = 2^{-p}$, which is $\tfrac12\beta^{1-p}$ in base $\beta = 2$ ([Bhola & Duraisamy](https://arxiv.org/html/2411.18747v1)). An FMA $a \times b + c$ rounds once, so it is one $\delta$, not two.

| Format | Significand bits $p$ | Unit roundoff $u$ | Decimal digits ($\approx -\log_{10}u$) | Source for the bit layout |
|---|---|---|---|---|
| FP64 | 53 | $2^{-53} \approx 1.11\times10^{-16}$ | 16 | IEEE 754 |
| FP32 | 24 | $2^{-24} \approx 5.96\times10^{-8}$ | 7.2 | IEEE 754 |
| TF32 | 11 | $2^{-11} \approx 4.88\times10^{-4}$ | 3.3 | 10 mantissa bits, 8 exponent bits ([NVIDIA](https://developer.nvidia.com/blog/accelerating-ai-training-with-tf32-tensor-cores/)) |
| FP16 | 11 | $2^{-11} \approx 4.88\times10^{-4}$ | 3.3 | IEEE 754 |
| BF16 | 8 | $2^{-8} \approx 3.91\times10^{-3}$ | 2.4 | 7 stored + hidden ([[Stochastic Rounding on GPUs]]) |
| FP8 E4M3 | 4 | $2^{-4} = 0.0625$ | 1.2 | 3 mantissa bits ([Micikevicius et al.](https://arxiv.org/abs/2209.05433)) |
| FP8 E5M2 | 3 | $2^{-3} = 0.125$ | 0.9 | 2 mantissa bits ([Micikevicius et al.](https://arxiv.org/abs/2209.05433)) |

**In plain English:** $u$ is the largest relative error one rounding can make. FP32 keeps about 7 decimal digits per operation; FP8 E4M3 keeps barely one.

Two limits of the model matter on GPUs. It ignores underflow and overflow, which are the main danger for FP8 and FP4 and are handled by scaling ([[Low-Precision Formats - FP8, FP4 and MX]]). And it assumes the hardware rounds to nearest; truncation (round toward zero) still fits the model, but with $u$ doubled to $2^{1-p}$, because a truncation can lose up to one whole unit in the last place instead of half of one.

### Where gamma_n Comes From

Sum $s = x_1 + x_2 + \dots + x_n$ left to right. Each addition multiplies the running partial sum by its own $(1+\delta_k)$:

$$
\hat s = \Big(\big((x_1 + x_2)(1+\delta_2) + x_3\big)(1+\delta_3) + \dots\Big)(1+\delta_n)
$$

So $x_1$ and $x_2$ pass through $n-1$ roundings, $x_3$ through $n-2$, and $x_n$ through one. Each term ends up multiplied by a product of $(1+\delta)$ factors, and the key lemma bounds such a product: if $|\delta_i| \le u$, $\rho_i = \pm 1$ and $nu < 1$, then

$$
\prod_{i=1}^{n}(1+\delta_i)^{\rho_i} = 1 + \theta_n, \qquad |\theta_n| \le \gamma_n := \frac{nu}{1-nu}
$$

([Bhola & Duraisamy](https://arxiv.org/html/2411.18747v1), Lemma 2.1, restating Higham). For $nu$ well below 1, $\gamma_n \approx nu$: the relative errors simply add up.

**In plain English:** a term that passes through $n$ roundings can be off by about $n$ times the unit roundoff, in the worst case where every rounding goes the same way.

A dot product $x^\top y$ adds one more rounding per term (the multiply) unless an FMA fuses it, so the constant is $\gamma_n$ either way. Higham's form is undefined once $nu \ge 1$, which low precision reaches quickly: $n = 256$ in BF16. Carson, Ma and Shao (Oct 2026) propose $\gamma_n = (1-u)^{-n} - 1$, which stays valid for any $n$, absorbs divisions cleanly, and is below $2nu$ when $u \le 1/6$ and $nu \le 1$ ([Carson, Ma & Shao](https://arxiv.org/html/2610.35420)).

### Backward Error, Forward Error and the Gauge

Two ways to state how wrong $\hat s$ is:

- **Backward error:** $\hat s$ is the *exact* dot product of slightly perturbed inputs, $\hat s = (x + \Delta x)^\top y$ with $|\Delta x| \le \gamma_n |x|$ elementwise. For a dot product this holds in any summation order ([Higham & Mary](https://eprints.maths.manchester.ac.uk/2673/1/paper.pdf), Theorem 3.1).
- **Forward error:** how far $\hat s$ is from $s$. It follows directly:

$$
|\hat s - s| \le \gamma_n \sum_{i=1}^{n} |x_i||y_i| = \gamma_n\, |x|^\top |y|
$$

The sum $|x|^\top|y|$ is the **gauge**: the dot product recomputed with every term made positive. For a matrix product it is $|A||B|$, computed elementwise, and it is what the reference BLAS tests divide by ([[Correctness Checking for Generated Kernels]]).

**In plain English:** the error is proportional to the size of the *terms* you added, not the size of the *answer*. A GEMM output of 0.01 built from terms of size 100 carries error on the scale of 100 times $\gamma_n$.

### Cancellation and the Condition Number

Divide the forward bound by $|s|$ to get a relative error:

$$
\frac{|\hat s - s|}{|s|} \le \gamma_n \cdot \kappa, \qquad \kappa = \frac{\sum_i |x_i y_i|}{\left|\sum_i x_i y_i\right|}
$$

Ogita, Rump and Oishi define the condition number of a sum as exactly this ratio, $\mathrm{cond}(\sum p_i) = \sum|p_i| / |\sum p_i|$, and of a dot product as twice it, $2|x|^\top|y| / |x^\top y|$, because both vectors may be perturbed ([Ogita, Rump & Oishi](https://www.TUHH.De/ti3/paper/rump/OgRuOi05.pdf)).

- $\kappa = 1$ when all terms have the same sign: relative error is just $\gamma_n$.
- $\kappa$ is large when positive and negative terms nearly cancel. The algorithm is still backward stable; the *problem* is sensitive, and no summation order fixes that.

Worked: standard normal data with $n = 4096$ gives a true dot product of typical size $\sqrt{4096} = 64$ but a gauge near $4096 \cdot \tfrac{2}{\pi} \approx 2608$, so $\kappa \approx 41$ ([[Correctness Checking for Generated Kernels]] has this case in full). An extreme case is in [[#Cancellation in a Normalization Kernel, Worked|the normalization example]] below.

### The Probabilistic sqrt(n) Bound

The worst case assumes every rounding pushes the same way. Higham and Mary replaced that with a weaker assumption: the $\delta$s are **independent random variables with mean zero**, bounded by $u$, with no assumption about their distribution ([Higham & Mary](https://eprints.maths.manchester.ac.uk/2673/1/paper.pdf), Model 2.1). Then for any $\lambda > 0$ (their Theorem 2.4):

$$
|\theta_n| \le \tilde\gamma_n(\lambda) = \exp\!\Big(\lambda\sqrt{n}\,u + \frac{nu^2}{1-u}\Big) - 1 \approx \lambda\sqrt{n}\,u
\quad\text{with probability at least}\quad P(\lambda) = 1 - 2e^{-\lambda^2(1-u)^2/2}
$$

For an inner product, all $n$ terms must stay in bounds at once, so the probability becomes $Q(\lambda, n) = 1 - n\,(1 - P(\lambda))$, again in any summation order ([Higham & Mary](https://eprints.maths.manchester.ac.uk/2673/1/paper.pdf), Theorem 3.1).

**In plain English:** errors that go up and down at random partly cancel, so their sum grows like the square root of their count, just like a random walk. $\lambda$ is a confidence knob: bigger $\lambda$, looser bound, higher probability.

| $\lambda$ | $P(\lambda)$ (one product of factors) | Use |
|---|---|---|
| 1 | below zero, so the theorem promises nothing | Yet it held in all but one of 5,000 uniform $[0,1]$ inner-product runs in the paper's tests |
| 2 | 0.7293 | |
| 3 | 0.9778 | |
| 5 | 1.0000 to four places | |
| about 6 or more | near 1 even after the $n$ factor in $Q$ | What the paper calls the guaranteed regime |

Values for $\lambda \ge 2$ are from the paper's Table 2.1 for FP64; for $\lambda = 1$ the formula gives $1 - 2e^{-1/2} < 0$. The theorem is pessimistic: $\lambda = 2.26$ made the bound hold for every real-world LU factorization the authors tried ([Higham & Mary](https://eprints.maths.manchester.ac.uk/2673/1/paper.pdf)).

Worked: FP32 accumulation, $n = 4096$, $\lambda = 6$. Then $\tilde\gamma \approx 6 \cdot 64 \cdot 5.96\times10^{-8} \approx 2.3\times10^{-5}$, versus the worst case $\gamma_{4096} \approx 2.44\times10^{-4}$, ten times smaller. The probability: $1 - P(6) \approx 2e^{-18} \approx 3\times10^{-8}$, so $Q \approx 1 - 4096 \cdot 3\times10^{-8} \approx 0.9999$.

### When the Data Mean Is Zero

The $\sqrt{n}$ bound still assumes the worst about the data. Higham and Mary's follow-up models the data as random too, and finds the **mean** decides the growth, not the sign ([Higham & Mary, sharper analysis](https://www-pequan.lip6.fr/~tmary/doc/SharperProbAna.pdf)):

$$
|\hat s - s| \le \big(\lambda|\mu_x|\,n^{3/2} + \lambda^2 C_x\, n\big)\,u + O(u^2)
$$

with probability at least $1 - 2n\,e^{-\lambda^2/2}$, where $\mu_x$ is the mean of the data and $C_x$ bounds its magnitude (their Theorem 2.8).

- **Nonzero mean** (uniform $[0,1]$, mean 0.5): the backward error grows like $\sqrt{n}\,u$.
- **Zero mean** (uniform $[-1,1]$): the first term vanishes, and the backward error "does not grow with $n$ and remains close to the unit roundoff $u$". Data on $[-1, 3]$ behaves like $[0,1]$: it is the mean, not negative values, that matters.
- **The fix it suggests:** subtract the mean, sum, add $n\mu_x$ back. For a matrix product, make the rows of $A$ zero-mean with a rank-one correction, at $O(n^2)$ extra cost for an $O(n^3)$ product. In single precision with $n \ge 10^6$, the classical algorithm was less accurate than the centered one run in *half* precision.

**In plain English:** a running sum of values that average zero stays small, so later roundings, which scale with the running sum, stay small too. A running sum of positive values keeps growing, and so does every later rounding error.

## ***How We Got Here***
---
*The worst-case theory is sixty years old and was built for FP64, where n times u is tiny. Low-precision GPUs broke it in practice, and the probabilistic theory, the mixed-precision analysis of tensor cores and the measured hardware models came in a burst after 2018.*

```mermaid
timeline
    title Rounding-error analysis meets GPU arithmetic
    1960s : Wilkinson's backward error analysis and the (1 + delta) model
    2005 : Ogita, Rump and Oishi - condition numbers, compensated dot products
    2017 : Volta tensor cores - FP16 products, FP32 accumulation
    2018 : Higham and Mary - probabilistic sqrt(n) bounds
    2020 : Blanchard et al. - block FMA analysis of tensor cores
         : Higham and Mary - the data mean decides growth
    2021 : Fasi et al. - tensor cores truncate and skip normalization
    2022 : FP8 formats E4M3 and E5M2
    2024 : DeepSeek-V3 - FP8 accumulator keeps about 14 bits, promote every 128
    2025 : Khattak and Mikaitis - per-generation tensor core models
    2026 : Second-moment theory of reduction trees
         : gamma_n that stays valid for nu at least 1
         : Derived error bounds as kernel test oracles
```

| When | What changed | Why it matters for GPU kernels |
|---|---|---|
| 1960s to 2002 | Wilkinson's backward error analysis and Higham's textbook fixed the $(1+\delta)$ model and the $\gamma_n$ constants ([[Floating-Point Error Analysis Tools]]) | The language every later result uses |
| 2005 | Ogita, Rump and Oishi gave condition numbers for sums and dot products and compensated algorithms whose error is "as if computed in doubled working precision" ([paper](https://www.TUHH.De/ti3/paper/rump/OgRuOi05.pdf)) | Separates an unstable *algorithm* from an ill-conditioned *problem* |
| 2017 | [[Tensor Cores]] made mixed-precision dot products the main source of GPU FLOPs | Classical single-precision analysis no longer described the hardware |
| 2018 | Higham and Mary's probabilistic analysis (MIMS EPrint 2018.33): $\lambda\sqrt{n}\,u$ for inner products, matrix products, triangular solves, LU and Cholesky ([paper](https://eprints.maths.manchester.ac.uk/2673/1/paper.pdf)) | Explained why FP16 and BF16 work far better than the worst case predicts |
| 2020 | Blanchard, Higham, Lopez, Mary and Pranesh analysed a **block FMA**, $D = C + AB$ on small blocks with low-precision inputs and high-precision accumulation, and specialised it to V100 tensor cores ([paper](https://www-pequan.lip6.fr/~tmary/doc/BlockFMA.pdf)) | First bounds written for the tensor-core instruction itself |
| 2020 | Higham and Mary's sharper analysis tied growth to the data mean ([paper](https://www-pequan.lip6.fr/~tmary/doc/SharperProbAna.pdf)); Blanchard, Higham and Mary analysed blocked and FABsum summation ([paper](https://www-pequan.lip6.fr/~tmary/doc/FABsum.pdf)) | Bounds for the blocked shapes GPU reductions actually use |
| 2021 | Fasi, Higham, Mikaitis and Pranesh probed V100, T4 and A100 tensor cores: exact products, additions with round-toward-zero, no normalization of partial sums, non-monotonic results ([PeerJ CS](https://peerj.com/articles/cs-330)) | The hardware does not follow the IEEE model the bounds assume |
| 2022 | FP8 E4M3 and E5M2 proposed by Micikevicius et al. ([paper](https://arxiv.org/abs/2209.05433)) | Unit roundoffs of $2^{-4}$ and $2^{-3}$: one rounding is already a 6 to 12% error |
| Dec 2024 | DeepSeek-V3 reported that FP8 GEMM accumulation on H800 keeps "around 14 bits", with nearly 2% maximum relative error at $K = 4096$, and promoted partial sums to FP32 every 128 elements ([DeepSeek-V3](https://arxiv.org/abs/2412.19437); details in [[Low-Precision Formats - FP8, FP4 and MX]]) | A production training run limited by accumulator width, not input format |
| Dec 2025 | Khattak and Mikaitis published bit-level models of tensor cores from V100 to B200 ([paper](https://arxiv.org/html/2512.07004v3)) | Accumulator widths and block sizes to plug into the bounds |
| 2026 | Sao et al. (ORNL, Jul) modelled expected squared error of any reduction tree; Carson, Ma and Shao (Oct) gave trackable, modular analysis and a $\gamma_n$ valid for $nu \ge 1$; Shi (Oct to Nov) used derived bounds as test oracles ([Sao et al.](https://arxiv.org/pdf/2607.18758), [Carson et al.](https://arxiv.org/html/2610.35420), [Shi](https://arxiv.org/abs/2610.38983)) | The theory reaching the shapes and tests GPU kernel writers use |

## ***How It Works***
---
*Applying the analysis to a GPU kernel means listing every place a value is rounded, finding how many roundings each input passes through and at which precision, and adding up u times that count, scaled by the gauge. The examples below do that for a single dot product, a mixed-precision GEMM, split-K, an FP8 accumulator and a normalization kernel.*

### Worked Numbers - One Dot Product in Seven Formats

Take one dot product of length $n = 4096$ and imagine accumulating it entirely in each format. The table gives the two constants that multiply the gauge.

| Format used for the sum | $u$ | Worst case $\approx nu$ | Probabilistic $\sqrt{n}\,u$ ($\lambda = 1$) | Reading |
|---|---|---|---|---|
| FP64 | $1.11\times10^{-16}$ | $4.5\times10^{-13}$ | $7.1\times10^{-15}$ | Exact for any practical purpose |
| FP32 | $5.96\times10^{-8}$ | $2.44\times10^{-4}$ | $3.8\times10^{-6}$ | About 5 good digits on positive data |
| TF32 / FP16 | $4.88\times10^{-4}$ | 2.0 (no guarantee) | 0.031 | 3% typical error; worst case says nothing |
| BF16 | $3.91\times10^{-3}$ | 16 (no guarantee) | 0.25 | 25% typical error; unusable as an accumulator |
| FP8 E4M3 | 0.0625 | 256 | 4.0 | Meaningless |
| FP8 E5M2 | 0.125 | 512 | 8.0 | Meaningless |

Arithmetic for the BF16 row: $4096 \times 2^{-8} = 16$ and $\sqrt{4096} \times 2^{-8} = 64/256 = 0.25$. TF32 and FP8 are input formats; no GPU accumulates in them, and this table shows why. What the table really argues for is the mixed-precision split in the next sections: narrow inputs, wide sums.

### The Error Budget of a GPU GEMM

A modern GEMM rounds in up to five places between the original data and the stored output:

```mermaid
flowchart LR
    A["FP32 or BF16 data"] -->|"quantize: u_in per operand"| B["BF16 or FP8 operands"]
    B -->|"products: exact"| C["Tensor core block sum: u_acc per block step"]
    C -->|"every N_C elements, if promoted"| D["FP32 accumulator: u_32 per add"]
    D -->|"split-K partials: s or log2 s more adds"| E["Reduced tile"]
    E -->|"epilogue store: u_out"| F["BF16 or FP8 output"]
```

To first order, each source adds its own term:

$$
|\hat c_{ij} - c_{ij}| \;\lesssim\; \big(2u_{\text{in}} + B_{\text{acc}}\big)\, g_{ij} \;+\; u_{\text{out}}\,|c_{ij}|, \qquad g_{ij} = \sum_k |a_{ik}||b_{kj}|
$$

- $2u_{\text{in}}$: each product $a_{ik}b_{kj}$ has two rounded operands, each off by at most $u_{\text{in}}$. Zero if the data was already stored in the input format.
- $B_{\text{acc}}$: the accumulation constant, roughly the number of roundings a term passes through times the unit roundoff at which each happens. Use the worst case or the $\sqrt{\cdot}$ version.
- $u_{\text{out}}|c_{ij}|$: one rounding of the final value, relative to the *answer*, not the gauge.

Products of two BF16 or FP16 numbers are exact in FP32 (8 + 8 or 11 + 11 significand bits fit in 24), and the measured tensor cores keep products exact before alignment ([Fasi et al.](https://peerj.com/articles/cs-330)), so the multiply contributes nothing.

### Mixed Precision - Input Rounding vs Accumulation

Blanchard et al. bound a matrix product computed with a block FMA of block size $b$, $q = n/b$ block steps, inputs at $u_{\text{low}}$ and accumulation at $u_{\text{FMA}}$ as ([paper](https://www-pequan.lip6.fr/~tmary/doc/BlockFMA.pdf)):

$$
|C - \hat C| \le \big(\tilde\gamma^{\text{FMA}}_q + \gamma_n + \tilde\gamma^{\text{FMA}}_q\gamma_n\big)\,|A||B|
$$

Specialised to V100 tensor cores ($b = 4$, FP16 inputs), the leading constants are:

| Inputs | TC16 (accumulate in FP16) | TC32 (accumulate in FP32) |
|---|---|---|
| Already FP16 | $nu_{16}$ | $nu_{32}$ |
| FP32, rounded to FP16 | $(n+2)u_{16}$ | $2u_{16} + nu_{32}$ |

**In plain English:** with FP32 accumulation, the error is a fixed cost for rounding the inputs, $2u_{16}$, that does not depend on $n$, plus a growing cost $nu_{32}$ that is tiny. With FP16 accumulation, the growing cost is at FP16 and dominates. In the paper's experiments TC32 errors were $10^{-5}$ to $10^{-2}$ times TC16's, at almost no speed cost; TC32 LU reached about 32 TFLOPs against 36 for TC16 ([Blanchard et al.](https://www-pequan.lip6.fr/~tmary/doc/BlockFMA.pdf)).

**Worked: when does accumulation overtake input rounding?** Set $2u_{\text{in}} = n\,u_{32}$:

| Input format | $2u_{\text{in}}$ | Crossover $n = 2u_{\text{in}}/u_{32}$ |
|---|---|---|
| FP16 | $2^{-10} \approx 9.8\times10^{-4}$ | $2^{14} = 16{,}384$ |
| BF16 | $2^{-7} \approx 7.8\times10^{-3}$ | $2^{17} = 131{,}072$ |
| FP8 E4M3 | $2^{-3} = 0.125$ | $2^{21} \approx 2.1$ million |

For every inner dimension in a transformer, the worst-case accumulation term at FP32 is smaller than the cost of having rounded the inputs at all. The probabilistic accumulation term is smaller still. The chart shows it for BF16 inputs; values are in units of $10^{-3}$ of the gauge.

```mermaid
xychart-beta
    title "BF16 inputs, FP32 accumulation: bound per unit of gauge (x 1e-3)"
    x-axis ["K=1K", "4K", "16K", "64K", "256K", "1M"]
    y-axis "bound (x 1e-3)" 0 --> 72
    line [7.81, 7.81, 7.81, 7.81, 7.81, 7.81]
    line [0.061, 0.244, 0.977, 3.91, 15.6, 62.5]
    line [0.002, 0.004, 0.008, 0.015, 0.031, 0.061]
```

Lines from top at $K = 1\text{K}$: input rounding $2u_{\text{bf16}}$ (flat), worst-case FP32 accumulation $Ku_{32}$, probabilistic FP32 accumulation $\sqrt{K}u_{32}$ (hugging zero). The worst case passes the input cost only past $K = 131{,}072$.

### Tree Reductions, Blocking and Split-K

The bound counts roundings per term, and GPU decompositions change that count. Blanchard, Higham and Mary give the first-order bounds on each term's relative perturbation ([FABsum paper](https://www-pequan.lip6.fr/~tmary/doc/FABsum.pdf); worked for FP32 in [[Reproducible Floating-Point Summation]]):

| Order | Roundings per term (worst) | $n = 2^{20}$ in FP32 |
|---|---|---|
| Recursive (one loop) | $n - 1$ | 0.0625 |
| Blocked, block $b$ | $b + n/b - 2$ | $1.2\times10^{-4}$ at $b = 1024$ |
| Pairwise tree | $\lceil\log_2 n\rceil$ | $1.2\times10^{-6}$ |

A [[Parallel Reduction and Scan|GPU reduction]] is a short serial loop per thread, then a warp shuffle tree of $\log_2 32 = 5$ levels, then block and grid trees, so it sits close to the pairwise row.

**Split-K** is blocked summation. A GEMM tile's $K$ loop is cut into $s$ slices run by different thread blocks, and the partial tiles are added afterwards; CUTLASS's parallel version uses a second, batched reduction kernel over a user-managed workspace ([CUTLASS efficient GEMM](https://docs.nvidia.com/cutlass/4.8.0/media/docs/cpp/efficient_gemm.html); see [[Persistent Kernels and Stream-K]]). With block size $b = K/s$:

$$
\text{serial combine: } \Big(\frac{K}{s} + s - 2\Big)u \qquad \text{tree combine: } \Big(\frac{K}{s} - 1 + \lceil\log_2 s\rceil\Big)u
$$

Worked, FP32 accumulation, $K = 16{,}384$:

| Decomposition | Roundings per term | Worst-case constant |
|---|---|---|
| Data-parallel (one block loops all of $K$) | 16,383 | $16{,}383 \times 5.96\times10^{-8} \approx 9.8\times10^{-4}$ |
| Split-K, $s = 8$, serial combine | 2,054 | $\approx 1.2\times10^{-4}$ |
| Split-K, $s = 8$, tree combine | 2,050 | $\approx 1.2\times10^{-4}$ |

So split-K *tightens* the bound, here eightfold; it is a reproducibility problem, not an accuracy problem ([[Deterministic and Batch-Invariant Kernels]]). Two cautions. Real tensor-core K loops are already blocked inside each MMA (block sizes of 4 to 32 per generation ([Khattak & Mikaitis](https://arxiv.org/html/2512.07004v3))), so the "data-parallel" row is pessimistic. And if a kernel stored its split-K partials in a narrower type than the accumulator, each partial would pick up one extra rounding at that type: $u_{\text{bf16}} \approx 3.9\times10^{-3}$, larger than everything else in the table combined. Check the workspace type before blaming the reduction order.

Sao et al. (Jul 2026) refine this from worst case to expected error for any tree: for centred inputs the RMS error grows with exponent about 1/2 for pairwise trees (with a log factor), 3/4 for two-level blocking with $b \approx \sqrt{k}$, and 1 for sequential accumulation ([Sao et al.](https://arxiv.org/pdf/2607.18758)).

### FP8 Accumulators and Promotion, Worked

The FP8 tensor-core path on Hopper (`wgmma`) aligns and sums products with **13 fractional bits** in blocks of 32, with truncation; Ada is similar. On Blackwell's `tcgen05` FP8 path the width rises to 25 fractional bits ([Khattak & Mikaitis](https://arxiv.org/html/2512.07004v3); [MMA-Sim](https://arxiv.org/html/2511.10909v1)); per-generation detail is in [[Tensor Core Accumulation Numerics]]. That matches DeepSeek's "around 14 bits" (13 fractional plus the leading bit). Treat the Hopper accumulator as having $u_{\text{acc}} \approx 2^{-13} \approx 1.22\times10^{-4}$: a truncation can lose up to one unit in the 13th fractional place.

**Without promotion, $K = 4096$:**

- Worst case: $K u_{\text{acc}} = 4096 \times 2^{-13} = 0.5$ of the gauge.
- Probabilistic, if errors were zero-mean: $\sqrt{4096}\times 2^{-13} = 64 \times 1.22\times10^{-4} \approx 7.8\times10^{-3}$.
- Measured by DeepSeek: maximum relative error near 2% ([DeepSeek-V3](https://arxiv.org/abs/2412.19437)).

The measurement sits between the two bounds. My reading, not DeepSeek's claim: truncation always rounds toward zero, so its errors have a nonzero mean and do not cancel like a random walk, pushing real error above the $\sqrt{n}$ estimate.

**With promotion every $N_C = 128$ elements** (DeepSeek's choice, four `wgmma` instructions), each 128-element partial is added into an FP32 register on the CUDA cores:

- Inner part, worst case: $128 \times 2^{-13} \approx 1.6\times10^{-2}$; probabilistic: $\sqrt{128}\times2^{-13} \approx 1.4\times10^{-3}$.
- Outer part: $K/N_C = 32$ FP32 adds, $32 \times 2^{-24} \approx 1.9\times10^{-6}$, negligible.

The worst-case constant falls by $K/N_C = 32$ and the probabilistic one by $\sqrt{32} \approx 5.7$. The cost is extra FP32 adds and register traffic on the CUDA cores. On Blackwell's 23-bit path the unpromoted worst case is $4096\times2^{-23} \approx 4.9\times10^{-4}$, which is why the workaround is no longer needed there ([[Low-Precision Formats - FP8, FP4 and MX]]). The generation-by-generation details belong in [[Tensor Core Accumulation Numerics]].

### Promotion in Code

The same two-level idea, written out for one thread with FP16 standing in for the narrow accumulator:

```cuda
#include <cuda_fp16.h>

__device__ float dot_promoted(const __half* a, const __half* b, int K) {
    float acc = 0.0f;                              // wide accumulator, u = 2^-24
    for (int k0 = 0; k0 < K; k0 += 128) {          // one chunk of N_C = 128 terms
        __half part = __float2half(0.0f);          // narrow partial sum
        int end = min(k0 + 128, K);
        for (int k = k0; k < end; ++k)
            part = __hfma(a[k], b[k], part);       // FP16 FMA: one rounding at u = 2^-11
        acc += __half2float(part);                 // promote: one FP32 rounding
    }
    return acc;
}
```

- **Line 4:** the running total lives in FP32 and is the only value that sees all $K$ terms.
- **Lines 5 to 7:** the outer loop walks $K$ in chunks of 128 and starts a fresh FP16 partial sum for each, so no FP16 value accumulates more than 128 terms.
- **Lines 8 to 9:** each FMA multiplies and adds in one FP16 rounding; within a chunk a term passes through at most 128 roundings at $2^{-11}$.
- **Line 10:** converting FP16 to FP32 is exact; the add rounds once at $2^{-24}$.

First-order bound: $(128\,u_{16} + \tfrac{K}{128}u_{32})\,g$, so about $6.3\times10^{-2}\,g$ worst case for any $K$ up to millions, against $K u_{16}\,g$ (2.0 at $K = 4096$) for a pure FP16 loop. Real kernels do this at tile granularity in registers, as in DeepGEMM and the cuBLAS block-scaled FP8 paths described in [[Low-Precision Formats - FP8, FP4 and MX]]. A chunk of 128 FP16 products can also overflow FP16's range (largest finite value 65504) on unscaled data, which the $u$ model does not see.

### Cancellation in a Normalization Kernel, Worked

LayerNorm needs a variance. The one-pass formula $\mathrm{var} = \overline{x^2} - \bar x^2$ subtracts two large, nearly equal numbers. Take $n = 4096$ values $x_i = 1000 + z_i$ with $z_i$ of variance 1, in FP32:

- $\overline{x^2} \approx 10^6 + 1$ and $\bar x^2 \approx 10^6$; the answer is about 1.
- The condition number of that final subtraction is $(10^6 + 10^6)/1 \approx 2\times10^6$.
- Even if both means were correctly rounded, each carries error up to $u \cdot 10^6 \approx 0.06$, so the variance can be off by about 0.12: 12%.
- With accumulation error, the worst case $\gamma_{4096}\cdot10^6 \approx 244$ and the probabilistic $\sqrt{4096}\,u \cdot 10^6 \approx 3.8$ both exceed the answer: no correct digits guaranteed.

The two-pass or Welford form subtracts the mean first and sums $(x_i - \bar x)^2$, whose terms are all positive and of size about 1. The condition number of that sum is 1 ([Ogita, Rump & Oishi](https://www.TUHH.De/ti3/paper/rump/OgRuOi05.pdf)), so the relative error is just the accumulation constant: $2.4\times10^{-4}$ worst case, $3.8\times10^{-6}$ typical. The algebra is identical; only the order of operations moved the cancellation out of the rounded part. This is why [[Kernel Fusion|fused]] normalization kernels compute the mean before the variance and keep the statistics in FP32. Measured errors for each method, and the softmax side of the story, are in [[Numerics of Normalization and Softmax Kernels]].

### When the Probabilistic Bound Breaks

The $\sqrt{n}$ result needs independent, zero-mean rounding errors. Higham and Mary list the cases where that fails ([paper](https://eprints.maths.manchester.ac.uk/2673/1/paper.pdf)):

| Failure | Mechanism | GPU example |
|---|---|---|
| **Stagnation** | Once the running sum is $2^p$ times larger than each term, adding a term rounds back to the old sum. Errors all point the same way | Summing ones in BF16 stops at 256 ($256 + 1 = 257$ rounds to 256); in FP16 at 2048; in FP32 at $2^{24}$. Sao et al. saw 95.8% of nodes stagnate in sequential BF16 sums of 8,192 positive values ([paper](https://arxiv.org/pdf/2607.18758)) |
| **Constant or patterned data** | Repeating values give repeating rounding errors, which are not independent; raising $\lambda$ does not help | Padding, constant bias rows, all-ones test inputs |
| **Biased rounding** | Truncation (round toward zero) has a nonzero mean | Tensor-core accumulation on V100 through B200 mostly truncates ([Fasi et al.](https://peerj.com/articles/cs-330); [Khattak & Mikaitis](https://arxiv.org/html/2512.07004v3)) |

The usual remedies each restore an assumption: wider or promoted accumulators stop stagnation; [[Stochastic Rounding on GPUs|stochastic rounding]] makes each rounding unbiased by construction; compensated summation catches each error and adds it back ([[Reproducible Floating-Point Summation]]). Bhola and Duraisamy extend the probabilistic bound to biased rounding through the first two moments of $\log(1+\delta)$, recovering $\sqrt{n}$ growth when the bias is near zero and faster growth when it is not ([Bhola & Duraisamy](https://arxiv.org/abs/2404.12556v2)).

## ***Where It Is Now***
---
*As of December 10, 2026: the theory for one dot product is settled, and the work has moved to the hardware and the shapes GPU kernels really use: measured tensor-core accumulators per generation, expected-error models for arbitrary reduction trees, notation that survives nu greater than 1, and bounds derived automatically to test low-precision kernels.*

- **Hardware models.** Khattak and Mikaitis model every NVIDIA tensor core from V100 to B200, with block sizes from 4 (V100, FP16) to 32 (Hopper and Blackwell FP8), accumulator widths from 20 to 33 bits, and truncation on most paths. Only the FP64 modes on A100, H100, H200 and B200 behave like IEEE FMAs. Their multi-word GEMM test found B200 about two orders of magnitude less accurate than V100 at $n = 10^6$, which they attribute to B200's round-toward-zero accumulation ([Khattak & Mikaitis](https://arxiv.org/html/2512.07004v3)).
- **Trees, not just counts.** Sao et al. (ORNL, Jul 2026) give the expected squared error of a reduction tree as a quadratic form in two tree statistics, total leaf depth and the sum of squared subtree sizes. For NumPy's reduction the model predicted error within 7% from $k = 2^7$ to $2^{20}$, and GEMM error within 3%. It has not yet been validated on GPU hardware; the authors name tensor-core blocks and warp shuffles as next targets ([Sao et al.](https://arxiv.org/pdf/2607.18758)).
- **Notation for low precision.** Carson, Ma and Shao (Oct 27, 2026) propose $\gamma_n = (1-u)^{-n} - 1$, valid when $nu \ge 1$, and a modular style that keeps each local error attached to its source, so a bound for plain summation can be swapped for compensated summation or Ozaki-style multiplication without redoing the derivation. With compensated dot products, block LU reaches $6u + O(nu^2)$ ([Carson, Ma & Shao](https://arxiv.org/html/2610.35420)).
- **Bounds as test oracles.** Shi's numoracle (Oct 30, v2 Nov 10, 2026) derives per-element acceptance regions from a precision-annotated reference program. Across 33,960 correct-kernel runs per GPU on 13 Triton operators it raised no false alarms, while tuned tolerances flagged up to 30% of correct runs, and it killed 116 of 124 effective mutants on an RTX PRO 6000 against 59 to 83 for fixed baselines ([Shi](https://arxiv.org/abs/2610.38983); [[Correctness Checking for Generated Kernels]]).
- **In production.** The accumulation lesson is built into hardware and libraries: FP8 recipes promote or use Blackwell's wider accumulator, and BF16/FP16 GEMMs accumulate in FP32 by default ([[Low-Precision Formats - FP8, FP4 and MX]], [[Low-Precision Training]]). FP64 emulation on low-precision tensor cores relies on the same analysis to pick how many slices it needs ([[Floating-Point Emulation on Tensor Cores]]).

## ***Trade-offs & Open Problems***
---
*Every bound trades safety for usefulness: the worst case is guaranteed and often meaningless, the probabilistic one is realistic but rests on assumptions that GPU hardware itself can break. Computing a bound per element also costs about as much as the kernel.*

| Choice | Gains | Costs |
|---|---|---|
| Worst-case $\gamma_n$ | Holds for any data and any rounding direction | Exceeds 1 once $nu \ge 1$ (BF16 at $n = 256$); orders of magnitude loose |
| Probabilistic $\lambda\sqrt{n}\,u$ | Tracks measured error; useful in BF16/FP16 | Fails under stagnation, patterned data and truncation; $\lambda$ is a judgement call |
| Data-aware (mean-based) bounds | Explains near-constant error for centred data | Needs a model of the data; adversarial inputs void it |
| Expected-error tree models | Compare decompositions by typical error | Calibrated constant for round-to-nearest; no GPU validation yet |
| Promotion / wide accumulators | Removes accumulator growth | Extra CUDA-core work on Hopper FP8; register pressure |
| Centering, compensated sums | $n$-independent error | Extra flops and passes; compensated sums need $\ge 2.5\times$ the flops |
| Gauge-scaled checking | Correct for cancellation | Computing $|A||B|$ is a second GEMM; numoracle's checks cost a median of about 83 times the kernel time ([[Correctness Checking for Generated Kernels]]) |

Open problems:

- **Undocumented hardware.** Accumulator widths, alignment and rounding are reverse-engineered per GPU and per instruction path ([Fasi et al.](https://peerj.com/articles/cs-330), [Khattak & Mikaitis](https://arxiv.org/html/2512.07004v3)). A bound is only as good as its hardware model, and a new generation can change it silently.
- **Bias.** Most theory assumes unbiased rounding; most tensor cores truncate. Bias-aware probabilistic bounds exist ([Bhola & Duraisamy](https://arxiv.org/abs/2404.12556v2)) but are not yet in kernel test tools.
- **Range, not precision.** FP8 and FP4 lose more to overflow, underflow and scale choice than to $u$, and the $(1+\delta)$ model says nothing about those. Block scaling is the practical answer, with its own analysis gap ([[Low-Precision Formats - FP8, FP4 and MX]]).
- **Whole-model error.** Kernel bounds compose poorly through nonlinear layers, normalization and attention; per-layer analysis of LLMs is still early (see [[Quantization]] and [[Low-Precision Training]] for the empirical side).
- **Accuracy vs reproducibility.** The most accurate decomposition (more splits, deeper trees) changes with shape and SM count, so it trades against bit-reproducibility ([[Deterministic and Batch-Invariant Kernels]]).

## ***Resources***
---
*Read Higham and Mary's 2018 paper first for the probabilistic model, then the block FMA paper for tensor cores, then Khattak and Mikaitis for the numbers to plug in. Ogita, Rump and Oishi is the clearest statement of condition numbers.*

- Higham and Mary, [A New Approach to Probabilistic Rounding Error Analysis](https://eprints.maths.manchester.ac.uk/2673/1/paper.pdf) (MIMS EPrint 2018.33): Model 2.1, Theorem 2.4, inner products to Cholesky, failure cases.
- Higham and Mary, [Sharper Probabilistic Backward Error Analysis for Basic Linear Algebra Kernels with Random Data](https://www-pequan.lip6.fr/~tmary/doc/SharperProbAna.pdf) (2020): the data mean, centering.
- Blanchard, Higham, Lopez, Mary and Pranesh, [Mixed Precision Block Fused Multiply-Add: Error Analysis and Application to GPU Tensor Cores](https://www-pequan.lip6.fr/~tmary/doc/BlockFMA.pdf) (2020): TC16 vs TC32 bounds and experiments.
- Blanchard, Higham and Mary, [A Class of Fast and Accurate Summation Algorithms](https://www-pequan.lip6.fr/~tmary/doc/FABsum.pdf) (2020): blocked, pairwise and FABsum bounds.
- Ogita, Rump and Oishi, [Accurate Sum and Dot Product](https://www.TUHH.De/ti3/paper/rump/OgRuOi05.pdf) (SISC 2005): condition numbers, compensated sums.
- Fasi, Higham, Mikaitis and Pranesh, [Numerical Behavior of NVIDIA Tensor Cores](https://peerj.com/articles/cs-330) (PeerJ CS 2021): truncation, no normalization, extra bits.
- Khattak and Mikaitis, [Accurate Models of NVIDIA Tensor Cores](https://arxiv.org/html/2512.07004v3) (Dec 2025, v3): per-generation block sizes and accumulator widths, V100 to B200.
- DeepSeek-AI, [DeepSeek-V3 Technical Report](https://arxiv.org/abs/2412.19437) (Dec 2024), section 3.3: FP8 accumulation precision and promotion.
- Micikevicius et al., [FP8 Formats for Deep Learning](https://arxiv.org/abs/2209.05433) (2022): E4M3 and E5M2.
- Sao, Miniskar, Valero-Lara, Teranishi and Seal, [A Second-Moment Theory for Floating-Point Reduction Trees](https://arxiv.org/pdf/2607.18758) (ORNL, Jul 2026).
- Carson, Ma and Shao, [A Framework for Trackable and Modular Rounding Error Analysis](https://arxiv.org/html/2610.35420) (Oct 2026).
- Shi, [Beyond atol and rtol: Sound Test Oracles for Low-Precision GPU Kernels](https://arxiv.org/abs/2610.38983) (Oct to Nov 2026).
- Bhola and Duraisamy, [Bias- and Variance-Aware Probabilistic Rounding Error Analysis](https://arxiv.org/abs/2404.12556v2) (2024, v2 2025) and [Deterministic and Probabilistic Rounding Error Analysis for Mixed-Precision Arithmetic on Modern Computing Units](https://arxiv.org/html/2411.18747v1) (2024).
- NVIDIA, [Accelerating AI Training with TF32 Tensor Cores](https://developer.nvidia.com/blog/accelerating-ai-training-with-tf32-tensor-cores/): TF32 layout and FP32 accumulation.
- NVIDIA, [CUTLASS: Efficient GEMM](https://docs.nvidia.com/cutlass/4.8.0/media/docs/cpp/efficient_gemm.html): split-K and sliced-K reductions.

## ***Related Notes***
---
*This note supplies the arithmetic that the summation, testing, low-precision and tensor-core notes lean on.*

- [[Reproducible Floating-Point Summation]] — Kahan, binned and correctly rounded sums, and the bounds for recursive, blocked and pairwise orders.
- [[Correctness Checking for Generated Kernels]] — Turning these bounds into test tolerances, with the gauge-based check in code.
- [[Tensor Core Accumulation Numerics]] — Truncation, accumulator width and block size inside the MMA, generation by generation.
- [[Stochastic Rounding on GPUs]] — Making each rounding unbiased so the sqrt(n) bound holds.
- [[Low-Precision Formats - FP8, FP4 and MX]] — The formats behind the unit roundoffs, block scaling and DeepSeek's promotion.
- [[Tensor Cores]] — The hardware whose mixed-precision dot products this analysis describes.
- [[Parallel Reduction and Scan]] — The warp and block trees that make GPU sums nearly pairwise.
- [[Persistent Kernels and Stream-K]] — Split-K and Stream-K, the decompositions whose bounds are worked above.
- [[Tiled Matrix Multiplication (GEMM)]] — The K loop whose accumulation this note bounds.
- [[Deterministic and Batch-Invariant Kernels]] — Why changing the bracketing changes the bits even when it improves the bound.
- [[Floating-Point Emulation on Tensor Cores]] — Error analysis used in reverse, to choose how many low-precision slices give FP64 accuracy.
- [[Mixed-Precision Iterative Refinement and HPL-MxP]] — Getting high-precision answers from low-precision factorizations.
- [[Kernel Fusion]] — Fused normalization and softmax kernels where cancellation matters.
- [[Floating-Point Semantics]] — IEEE rounding modes and what compilers may reorder.
- [[Floating-Point Error Analysis Tools]] — Tools that compute sound and probabilistic bounds automatically.
- [[Low-Precision Training]] — FP8 and FP4 training recipes that rely on wide accumulation.
- [[Quantization]] — Model-side low-precision formats and their accuracy effects.
- [[Numerics of Normalization and Softmax Kernels]] — Variance and softmax numerics in full: measured one-pass vs Welford errors, online softmax, BF16 bias in attention.
- [[Certified Floating-Point Decisions on GPUs]] — Using these bounds to certify signs and threshold tests, with an exact fallback.
- [[Conservative FP32 Rejection Before FP64 Tests]] — A worked error budget for a small geometric kernel, including fused multiply-adds.
