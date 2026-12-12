---
tags:
  - gpu-programming
  - libraries
  - quasi-monte-carlo
  - lattice-rules
  - digital-nets
  - gaussian-processes
  - bayesian-cubature
  - fft
  - walsh-hadamard
aliases:
  - Fast Kernel Methods
  - Fast Bayesian Cubature
  - Fast Gaussian Processes on Low-Discrepancy Points
  - Matching Kernels and Designs
  - FastGPs
status: complete
sources:
  - https://arxiv.org/pdf/1809.09803
  - https://link.springer.com/chapter/10.1007/978-3-031-10193-9_15
  - https://arxiv.org/pdf/2210.03253
  - https://arxiv.org/html/2502.14256v2
  - https://proceedings.mlr.press/v271/sorokin25a.html
  - https://arxiv.org/pdf/2511.21915
  - https://arxiv.org/html/2510.24604v1
  - https://arxiv.org/html/2603.16014v1
  - https://arxiv.org/abs/2603.16014
  - https://arxiv.org/pdf/2007.06367
  - https://ideas.repec.org/h/spr/sprchp/978-3-540-31186-7_31.html
  - https://alegresor.github.io/fastgps/examples/simple/fgp_lattice
  - https://www.nvidia.com/en-us/data-center/h100/
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Kernel Method Has to Compute|What a Kernel Method Has to Compute]]
    - [[#Lattices and Shift-Invariant Kernels Give Circulant Matrices|Lattices and Shift-Invariant Kernels Give Circulant Matrices]]
    - [[#Digital Nets and Walsh Kernels Give Hadamard-Diagonal Matrices|Digital Nets and Walsh Kernels Give Hadamard-Diagonal Matrices]]
    - [[#Everything From the First Column|Everything From the First Column]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Pipeline|The Pipeline]]
    - [[#A cuFFT Solve on a Lattice|A cuFFT Solve on a Lattice]]
    - [[#Hyperparameters by Autograd in PyTorch|Hyperparameters by Autograd in PyTorch]]
    - [[#The FWHT Side|The FWHT Side]]
    - [[#Ordering - Natural, Linear and Bit-Reversed|Ordering: Natural, Linear and Bit-Reversed]]
    - [[#Fast Bayesian Cubature|Fast Bayesian Cubature]]
    - [[#Worked Example - n = 2 to the 20 on an H100|Worked Example: n = 2^20 on an H100]]
    - [[#Derivatives, Batches and Multiple Tasks|Derivatives, Batches and Multiple Tasks]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*If you choose the sample points and the kernel to match, a Gaussian process or Bayesian cubature fit stops being an $O(n^3)$ dense solve and becomes a couple of FFTs or fast Walsh-Hadamard transforms. On a GPU that turns the hardest part of the method into a memory-bound transform of a few megabytes.*

- **The trick.** Put the data on a rank-1 lattice and use a shift-invariant kernel, and the Gram matrix is circulant, so the FFT diagonalizes it. Put the data on a base-2 digital net and use a digitally-shift-invariant (Walsh) kernel, and the fast Walsh-Hadamard transform (FWHT) diagonalizes it ([QMCPy 2.0](https://arxiv.org/html/2502.14256v2), [Sorokin thesis](https://arxiv.org/pdf/2511.21915)).
- **The payoff.** Fitting, including hyperparameter search, costs $O(n \log n + nd)$ work and $O(n)$ storage instead of $O(n^3 + n^2 d)$ work and $O(n^2)$ storage ([Sorokin thesis](https://arxiv.org/pdf/2511.21915)). In the original lattice Bayesian cubature paper a test problem went from "over 20 seconds" to "just under 0.01 seconds" ([Jagadeeswaran & Hickernell 2019](https://arxiv.org/pdf/1809.09803)).
- **Why it is exact.** Nothing is approximated: the eigenvalues are the transform of the Gram matrix's first column, and $K^{-1}y$ and $\log\det K$ fall out of them directly.
- **The price.** You must control the design of experiments (powers of 2, specific point sets), lattice kernels assume the function is periodic, and digital-net kernels are discontinuous ([Sorokin thesis](https://arxiv.org/pdf/2511.21915)).
- **GPU status (Dec 2026).** The working software is QMCPy (kernels, fast Gram matrices, `fftbr`/`fwht`) and FastGPs, which "is built on the PyTorch stack" with GPU support; the March 2026 multitask paper brings exact multitask GPs to $O(N \log N)$ ([Sorokin thesis](https://arxiv.org/pdf/2511.21915), [Sorokin et al. 2026](https://arxiv.org/abs/2603.16014)). No vendor library ships any of this; the GPU pieces are cuFFT plus a few elementwise kernels.

## ***The Problem***
---
*Kernel methods give honest error bars, but their cost grows with the cube of the sample count and their memory with its square. That ceiling is low enough that a GPU cannot rescue it.*

A Gaussian process (GP) regression or Bayesian cubature fit needs the $n \times n$ Gram matrix $K_{ij} = k(x_i, x_j)$ of the data. The standard route is a Cholesky factorization, which costs about $n^3/3$ flops, and every step of a hyperparameter search repeats it. Jagadeeswaran's thesis puts the generic cost at $O(n\$(f) + N_{\text{opt}}[n^2\$(C) + n^3])$, where $N_{\text{opt}}$ is the number of optimizer steps and $\$(\cdot)$ the cost of one function or kernel evaluation ([Jagadeeswaran thesis](https://arxiv.org/pdf/2210.03253)).

| Approach | Fit work | Storage | Source |
|---|---|---|---|
| Exact GP | $O(n^3 + n^2 d)$ | $O(n^2)$ | [Sorokin thesis](https://arxiv.org/pdf/2511.21915) |
| Exact GP with $m$ derivatives per point | $O(n^3 m^3 + n^2 m^2 d)$ | $O(n^2 m^2)$ | [Sorokin, Robbe & Hickernell 2025](https://proceedings.mlr.press/v271/sorokin25a.html) |
| Grid design + product kernel (Kronecker) | $O(d\, n^{3/d})$ | $O(d\, n^{2/d})$ | [Sorokin, Robbe & Hickernell 2025](https://proceedings.mlr.press/v271/sorokin25a.html) |
| Lattice or digital net + matching kernel | $O(n \log n + nd)$ | $O(n)$ | [Sorokin thesis](https://arxiv.org/pdf/2511.21915) |

The grid trick only helps when $d$ is small, because a grid with $n^{1/d}$ points per axis is useless in 20 dimensions. Low-discrepancy points are the opposite: they are designed for high $d$, which is where [[Quasi-Monte Carlo on GPUs]] and [[Rank-1 Lattice Rules and Higher-Order Nets on GPUs]] use them. The question this note answers is what happens when you fit a kernel model on those same points.

Concrete pain, from the sources: a basic Matérn-kernel Bayesian cubature "took more than an hour to compute" an estimate with $n = 2^{14}$ ([Jagadeeswaran thesis](https://arxiv.org/pdf/2210.03253)). In the 2026 multitask GP benchmarks, the dense baselines were only run up to $N \le 2048$ (Cholesky) and $N \le 4096$ (conjugate gradient in GPyTorch), while the fast method fit $N = 57{,}344$ points on a laptop ([Sorokin et al. 2026](https://arxiv.org/html/2603.16014v1)).

## ***Foundations***
---
*Every quantity a GP needs is a product with $K^{-1}$ or a log-determinant. If $K$ has known eigenvectors with a fast transform, both become elementwise operations in the transformed space.*

### What a Kernel Method Has to Compute

With data $y$ at points $x_1,\dots,x_n$, a kernel $k$, and a small noise or nugget $\sigma^2$:

| Quantity | Formula | Used for |
|---|---|---|
| Weights | $a = (K + \sigma^2 I)^{-1} y$ | Posterior mean $\mu(x) = k(x)^{\top} a$ |
| Quadratic form | $y^{\top}(K + \sigma^2 I)^{-1} y$ | Likelihood, scale estimate |
| Log-determinant | $\log\det(K + \sigma^2 I)$ | Likelihood |
| Posterior variance | $k(x,x) - k(x)^{\top}(K + \sigma^2 I)^{-1} k(x)$ | Error bars |

The negative log marginal likelihood that hyperparameter search minimizes is

$$
\mathcal{L}(\theta) = \tfrac{1}{2}\, y^{\top}(K_\theta + \sigma^2 I)^{-1} y + \tfrac{1}{2}\log\det(K_\theta + \sigma^2 I) + \tfrac{n}{2}\log 2\pi .
$$

*In words:* the first term rewards fitting the data, the second penalizes an over-flexible kernel. Both need the whole matrix. Generalized cross-validation (GCV) is the other loss the sources use; it needs the same ingredients ([Jagadeeswaran & Hickernell 2019](https://arxiv.org/pdf/1809.09803), [Sorokin thesis](https://arxiv.org/pdf/2511.21915)).

Now suppose $K = \frac{1}{n} V \Lambda V^{H}$ with $V^{H} V = nI$ and a transform $b \mapsto V^{H} b$ that costs $O(n \log n)$. Jagadeeswaran calls this "a fast Bayesian transform" and $k$ "a fast Bayesian transform kernel" ([Jagadeeswaran thesis](https://arxiv.org/pdf/2210.03253)). Then with $\hat y = V^{H} y$:

$$
y^{\top} K^{-1} y = \frac{1}{n}\sum_{i=1}^{n} \frac{|\hat y_i|^2}{\lambda_i},
\qquad
\log\det K = \sum_{i=1}^{n}\log\lambda_i ,
\qquad
K^{-1} y = \frac{1}{n} V\big(\hat y \oslash \lambda\big).
$$

*In words:* transform the data, divide by the eigenvalues, transform back. Adding $\sigma^2 I$ just adds $\sigma^2$ to every $\lambda_i$. Two structures give such a $V$.

### Lattices and Shift-Invariant Kernels Give Circulant Matrices

A rank-1 lattice is $x_k = \{k\mathbf{z}/n\}$, $k = 0,\dots,n-1$ (see [[Rank-1 Lattice Rules and Higher-Order Nets on GPUs]]). It is a group under addition mod 1: $x_k - x_j = x_{k-j \bmod n}$.

A shift-invariant (SI) kernel depends only on the difference mod 1, $k(t,x) = K(t - x \bmod 1)$ ([Jagadeeswaran & Hickernell 2019](https://arxiv.org/pdf/1809.09803)). So $K_{kj} = K(x_{(k-j) \bmod n})$ depends only on $k - j \bmod n$: the matrix is circulant, "contains only n distinct values", and the DFT diagonalizes it ([Kaarnioja et al.](https://arxiv.org/pdf/2007.06367)).

QMCPy's product-weight SI kernel uses Bernoulli polynomials ([QMCPy 2.0](https://arxiv.org/html/2502.14256v2)):

$$
K(u,v) = \prod_{j=1}^{d}\Big(1 + \gamma_j\, \eta_{\alpha}\big((u_j - v_j) \bmod 1\big)\Big),
\qquad
\eta_{\alpha}(\delta) = \frac{(2\pi)^{2\alpha}}{(-1)^{\alpha+1}(2\alpha)!}\, B_{2\alpha}(\delta).
$$

*In words:* each coordinate contributes $1$ plus a weighted periodic bump whose smoothness is $\alpha$. For $\alpha = 1$, $B_2(\delta) = \delta^2 - \delta + \tfrac{1}{6}$, so $\eta_1(\delta) = 2\pi^2(\delta^2 - \delta + \tfrac16)$, which is $\pi^2/3 \approx 3.29$ at $\delta = 0$ and $-\pi^2/6$ at $\delta = 1/2$. Larger $\gamma_j$ says coordinate $j$ matters more. The Fourier coefficients of $\eta_\alpha$ decay like $|h|^{-2\alpha}$, which is why it encodes smoothness.

### Digital Nets and Walsh Kernels Give Hadamard-Diagonal Matrices

A base-2 digital net (Sobol' and friends, see [[Quasi-Monte Carlo on GPUs]]) is a group under digit-wise XOR, written $\ominus$ (in base 2, $\oplus$ and $\ominus$ coincide). A digitally-shift-invariant (DSI) kernel depends only on $x \ominus z$. QMCPy writes it as a Walsh series ([QMCPy 2.0](https://arxiv.org/html/2502.14256v2)):

$$
K(x,z) = \sum_{k \ge 0} \frac{\mathrm{wal}_k(x \ominus z)}{b^{\mu_\alpha(k)}},
\qquad
\mu_\alpha(k) = \sum_{\ell=1}^{\min\{\alpha,\#k\}} (a_\ell + 1),
$$

where $a_1 > a_2 > \dots$ are the positions of the nonzero digits of $k$, and $\mathrm{wal}_k(x) = (-1)^{\sum_i k_i x_{i+1}}$ in base 2. *In words:* a Walsh function is a $\pm 1$ square wave, and higher-frequency waves get smaller weights. QMCPy 2.0 derives closed forms "up to order 4 smoothness" in base 2 using $\beta(x) = -\lfloor \log_2 x \rfloor$; the $\alpha = 1$ case comes from Dick and Pillichshammer (2005) ([QMCPy 2.0](https://arxiv.org/html/2502.14256v2)). $\beta(x)$ is just a count-leading-zeros on the fixed-point digits, one `__clzll` on a GPU.

Pairing a digital net with a DSI kernel "yields a nested block Toeplitz matrix" whose eigenvectors are the Hadamard matrix: $K = \frac{1}{n}\widetilde{H}^{(m)} H^{(m)}$ ([QMCPy 2.0](https://arxiv.org/html/2502.14256v2)). In radical-inverse order, point $i$'s digits are the bit reversal of $i$, so $x_i \ominus x_j$ is the point with index $i \oplus j$ and $K_{ij}$ depends only on $i \oplus j$. A matrix indexed by XOR is diagonalized by the Sylvester Hadamard matrix, and the FWHT applies it in $n\log_2 n$ additions.

### Everything From the First Column

For both structures, "the eigenvalues may be identified as the fast Bayesian transform of the first column" of $K$ ([Jagadeeswaran thesis](https://arxiv.org/pdf/2210.03253)):

$$
\lambda = \mathrm{FFT}(K_{:,1}) \ \text{(lattice)},
\qquad
\lambda = H\, K_{:,1} \ \text{(digital net)}.
$$

The first eigenvector is the all-ones vector, with eigenvalue $\lambda_1 = \sum_i K_{i1}$. *In words:* evaluate the kernel between point $0$ and every other point ($nd$ work), transform once, and you hold the full spectrum. A check written for this note (NumPy on a CPU, $n = 1024$, $d = 3$, $\alpha = 1$) confirmed the lattice Gram matrix is circulant, that the FFT solve matches a dense solve to a relative $9\times10^{-14}$, and that $\sum\log\lambda_i$ equals the dense log-determinant to 13 digits; the dense solve took 164 ms and the FFT solve 0.6 ms.

## ***How We Got Here***
---
*The idea is twenty years old in spline theory; what changed after 2019 is that it became an automatic algorithm, then a library, then a GPU-capable PyTorch package with derivatives and multiple tasks.*

| Year | Step | Source |
|---|---|---|
| 2005 | Dick and Pillichshammer: the order-1 Walsh kernel for digital nets, later reused by QMCPy | [QMCPy 2.0](https://arxiv.org/html/2502.14256v2) |
| 2006 | Zeng, Leung and Hickernell: splines on integration lattices with periodic kernels, which "make the spline easier to compute and analyze" | [MCQMC 2004 proceedings](https://ideas.repec.org/h/spr/sprchp/978-3-540-31186-7_31.html) |
| 2019 | Jagadeeswaran and Hickernell: automatic Bayesian cubature on lattices, FFT diagonalization, empirical Bayes, full Bayes and GCV, implemented in MATLAB's GAIL | [Stat. Comput. preprint](https://arxiv.org/pdf/1809.09803) |
| 2019 | Jagadeeswaran's thesis: the "fast Bayesian transform" framing and the Sobol' + Walsh + FWHT version | [Thesis](https://arxiv.org/pdf/2210.03253) |
| 2021–22 | Kaarnioja, Kazashi, Kuo, Nobile and Sloan: lattice-point kernel interpolation for parametric PDEs, FFT solve, dimension-independent error bounds | [Numer. Math. preprint](https://arxiv.org/pdf/2007.06367) |
| 2022 | Sobol' Bayesian cubature published; in GAIL and QMCPy | [Springer chapter](https://link.springer.com/chapter/10.1007/978-3-031-10193-9_15) |
| 2025 | QMCPy 2.0: SI and DSI kernels up to order 4, `FastGramMatrixLattice`, `fftbr`/`ifftbr`/`fwht` | [QMCPy 2.0](https://arxiv.org/html/2502.14256v2) |
| 2025 | Fast GPs with derivative information: $O(m^2 n\log n + m^3 n + nm^2 d)$ | [ProbNum 2025](https://proceedings.mlr.press/v271/sorokin25a.html) |
| Oct 2025 | Fast Bayesian multilevel QMC: GP error bars replace random replicates in MLQMC | [Sorokin et al.](https://arxiv.org/html/2510.24604v1) |
| Nov 2025 | Sorokin's thesis: FastGPs on PyTorch with GPU support, batched and multitask GPs, fast Bayesian cubature | [Thesis](https://arxiv.org/pdf/2511.21915) |
| Mar 2026 | Fast multitask GPs: block structure, $O(N\log N)$ with equal task sizes (v2 Sep 2026 adds the quark-gluon plasma surrogate) | [arXiv 2603.16014](https://arxiv.org/abs/2603.16014) |

## ***How It Works***
---
*A fit is one kernel sweep over $n$ points, one transform of that column, one transform of the data, and elementwise arithmetic. On a GPU the kernel sweep is embarrassingly parallel and the transforms are cuFFT calls or a butterfly kernel.*

### The Pipeline

```mermaid
flowchart LR
    A["Points x_i<br/>(lattice or digital net,<br/>n = 2^m)"] --> B["Evaluate f(x_i)<br/>(user integrand, O(n·cost(f)))"]
    A --> C["First column c_i = K(x_i ⊖ x_0)<br/>(O(nd) per θ)"]
    C --> D["λ = FFT(c) or FWHT(c)<br/>O(n log n)"]
    B --> E["ŷ = FFT(y) or FWHT(y)<br/>once per n"]
    D --> F["Loss: Σ|ŷ|²/(nλ) + Σ log λ<br/>O(n)"]
    E --> F
    F -->|"gradient step on θ"| C
    F --> G["a = inverse transform of ŷ/λ<br/>posterior mean, variance, cubature"]
```

Per optimizer step only the column and its transform are recomputed; $\hat y$ is computed once for a given $n$. Jagadeeswaran's cost theorem says exactly this: $O(n\$(f))$ for the function values, $O(N_{\text{opt}}\, n\, \$(C_\theta))$ for the columns, and $O(N_{\text{opt}}\, n\log n)$ for the transforms, "with no dependence on $d$" in the last term ([Jagadeeswaran & Hickernell 2019](https://arxiv.org/pdf/1809.09803)).

### A cuFFT Solve on a Lattice

The core of a lattice GP fit, with points in linear order, data `d_y`, and the first Gram column `d_c` already on the device. Both are real, and the column is symmetric ($c_k = c_{n-k}$), so real-to-complex transforms halve the work.

```cuda
// lam[i] = Re(FFT(c))[i] for i <= n/2 (the spectrum of a real symmetric circulant is real)
__global__ void divide_by_eigs(cufftDoubleComplex* yh, const cufftDoubleComplex* ch,
                               double s2, int nh, int n) {
  int i = blockIdx.x * blockDim.x + threadIdx.x;
  if (i < nh) {
    double inv = 1.0 / ((ch[i].x + s2) * n);  // 1/n undoes cuFFT's unnormalized inverse
    yh[i].x *= inv;
    yh[i].y *= inv;
  }
}

// host side
int nh = n / 2 + 1;
cufftPlan1d(&fwd, n, CUFFT_D2Z, 1);
cufftPlan1d(&inv, n, CUFFT_Z2D, 1);
cufftExecD2Z(fwd, d_c, d_ch);                       // eigenvalues in d_ch[i].x
cufftExecD2Z(fwd, d_y, d_yh);                       // data in the eigenbasis
divide_by_eigs<<<(nh + 255) / 256, 256>>>(d_yh, d_ch, s2, nh, n);
cufftExecZ2D(inv, d_yh, d_a);                       // a = (K + s2 I)^{-1} y
```

Line by line:

- `divide_by_eigs` is the whole "solve": in the eigenbasis the matrix is diagonal, so inverting it is one division per frequency. `ch[i].x` is the real eigenvalue; its imaginary part is zero up to rounding because the column is symmetric.
- `s2` is the nugget or noise variance. Adding it to every eigenvalue is the same as adding $\sigma^2 I$ to $K$.
- The factor $1/n$ is there because cuFFT's inverse transform is unnormalized: forward then inverse multiplies by $n$ ([[FFT on GPUs]]).
- `CUFFT_D2Z` stores only the $n/2+1$ non-redundant frequencies of a real signal; `CUFFT_Z2D` assumes Hermitian symmetry and returns a real vector.
- The three transforms and one kernel can be captured in a [[CUDA Graphs|CUDA graph]] when the fit repeats, since an optimizer step is short and launch overhead matters at small $n$ ([[Kernel Launch Internals and Launch Overhead]]).

The same quantities give the likelihood: $\sum_i |\hat y_i|^2 / (n(\lambda_i + \sigma^2))$ and $\sum_i \log(\lambda_i + \sigma^2)$ are two [[Parallel Reduction and Scan|reductions]] over the $n/2+1$ stored frequencies, with the interior ones counted twice.

### Hyperparameters by Autograd in PyTorch

FastGPs optimizes "either the marginal log-likelihood (MLL) or generalized cross validation (GCV) loss" and gets GPU support "enabled by the PyTorch stack" ([Sorokin thesis](https://arxiv.org/pdf/2511.21915)). The pattern, in plain PyTorch (this is an illustration of the method, not FastGPs' code):

```python
import math, torch

def lattice_nll(x, y, log_gamma, log_s2, alpha1=True):
    # x: (n, d) lattice in linear order with x[0] = 0; y: (n,); all float64 on cuda
    g = log_gamma.exp()                                   # per-dimension weights
    t = x % 1.0
    eta = 2 * math.pi**2 * (t * t - t + 1.0 / 6.0)        # eta_1 = 2 pi^2 B_2(t)
    c = torch.prod(1 + g * eta, dim=1)                    # first Gram column K(x_i - x_0)
    lam = torch.fft.fft(c).real + log_s2.exp()            # eigenvalues + nugget
    yh = torch.fft.fft(y)                                 # in practice cached per n
    n = y.numel()
    quad = (yh.abs() ** 2 / lam).sum() / n
    return 0.5 * quad + 0.5 * torch.log(lam).sum() + 0.5 * n * math.log(2 * math.pi)
```

- `c` is the only place the hyperparameters enter. It is $nd$ multiply-adds, which on a GPU is a single fused elementwise pass.
- `torch.fft.fft` runs on cuFFT and is differentiable, so `loss.backward()` gives gradients for $\gamma$ and $\sigma^2$ at the same $O(n\log n + nd)$ cost.
- `quad` and `log(lam).sum()` are the two likelihood terms from [[#What a Kernel Method Has to Compute|Foundations]]. The identity $y^{\top}K^{-1}y = \frac1n\sum|\hat y_i|^2/\lambda_i$ was checked against a dense solve while writing this note.
- Float64 is the default for a reason (see [[#Trade-offs & Open Problems|Trade-offs]]). FastGPs' lattice example sets the default dtype to float64 unless the device is Apple's `mps` ([FastGPs docs](https://alegresor.github.io/fastgps/examples/simple/fgp_lattice)).

### The FWHT Side

PyTorch has no Walsh-Hadamard transform, so a digital-net fit needs one. A butterfly in tensor ops:

```python
def fwht(x):                                   # last axis has length n = 2^m
    n, h = x.shape[-1], 1
    while h < n:
        x = x.view(*x.shape[:-1], n // (2 * h), 2, h)
        a, b = x[..., 0, :], x[..., 1, :]      # pairs that differ in bit log2(h)
        x = torch.stack((a + b, a - b), dim=-2).view(*x.shape[:-3], n)
        h *= 2
    return x
```

- Each pass pairs entries whose indices differ in one bit and replaces them with their sum and difference; $\log_2 n$ passes apply the Sylvester Hadamard matrix (checked against an explicit $H_{64}$).
- Each pass reads and writes the whole array, so this version is $\log_2 n$ round trips to HBM. A fused CUDA kernel does the first several stages in registers and [[Shared Memory and Bank Conflicts|shared memory]] and only goes to global memory for the long strides, the same structure as an FFT ([[FFT on GPUs]]).
- QMCPy's `qp.fwht` acts on the last axis, which must have length $2^m$ ([QMCPy 2.0](https://arxiv.org/html/2502.14256v2)). Sorokin notes that SymPy's FWHT is "significantly slower" ([Sorokin thesis](https://arxiv.org/pdf/2511.21915)).
- ML already has fast Hadamard kernels: the Dao AI Lab butterfly and HadaCore on tensor cores ([[Random Hadamard Transforms in Low-Precision Training Kernels]]). Those are tuned for many short transforms (sizes like 16 to 32K) in FP16/BF16, whereas a GP needs one long transform in FP64, so they do not drop in directly.

### Ordering - Natural, Linear and Bit-Reversed

Lattices are usually generated in natural (van der Corput) order so that the first $2^m$ points are always a lattice and $n$ can be doubled. In that order the Gram matrix is "a permutation of the rows and columns of a circulant matrix", and $V^{H}b$ is "the discrete Fourier transform of a vector whose rows have been permuted" ([Jagadeeswaran & Hickernell 2019](https://arxiv.org/pdf/1809.09803)). The permutation is bit reversal, so QMCPy provides a bit-reversed FFT (`fftbr`, `ifftbr`) and advises: "one should generate lattice points in natural order and skip the first step of the FFT", because a decimation-in-time FFT begins with exactly that reordering ([QMCPy 2.0](https://arxiv.org/html/2502.14256v2)).

cuFFT does not expose a "skip the bit reversal" switch, so on NVIDIA GPUs the practical options are a gather with a bit-reversed index (one extra memory pass, `__brev` gives the index), or keeping the data in linear order. Digital nets in radical-inverse order need nothing: the FWHT works on that order directly.

Natural order also makes doubling cheap. QMCPy updates $K\mathbf{y}$ and $K^{-1}\mathbf{y}$ when $n$ doubles by reusing the transform of the first half ([QMCPy 2.0](https://arxiv.org/html/2502.14256v2)), the same last butterfly stage that combines two half-size FFTs.

### Fast Bayesian Cubature

Bayesian cubature treats the integrand as a GP draw and reports the posterior of $\int f$. If the kernel is normalized so that $\int k(t,x)\,dt = 1$, the posterior mean "reduces to the sample mean" ([Jagadeeswaran & Hickernell 2019](https://arxiv.org/pdf/1809.09803)), so the point estimate is the ordinary QMC average and the GP only supplies the error bar.

That error bar is simple because the vector of kernel integrals is all ones, which is the first eigenvector:

$$
\operatorname{Var}\Big[\int f \,\Big|\, y\Big] \propto 1 - \mathbf{1}^{\top}K^{-1}\mathbf{1} = 1 - \frac{n}{\lambda_1}.
$$

*In words:* the posterior variance of the integral depends only on the largest eigenvalue. Computing it as written cancels catastrophically when $\lambda_1 \approx n$, so the paper subtracts the constant part of the kernel and uses $1 - n/\lambda_1 = \mathring{\lambda}_1/(\mathring{\lambda}_1 + n)$ ([Jagadeeswaran & Hickernell 2019](https://arxiv.org/pdf/1809.09803)). The 99% credible half-width is $2.58\, s\sqrt{\cdot}$, and the algorithm doubles $n$ until the half-width is below the tolerance. Periodizing transforms (baker's, Sidi $C^1$, Sidi $C^2$) make non-periodic integrands fit the lattice kernel.

A useful property for allocation: the Bayesian QMC error estimate "is only a function of the GP hyperparameters and the LD sampling locations", so it can predict how much the error will drop if a level's sample count doubles before any new function values exist ([Sorokin et al. 2025](https://arxiv.org/html/2510.24604v1)). That replaces the $R$ random replicates that [[Median Lattice Rules and Random Generating Vectors|RQMC error estimation]] normally needs. How reliable these error bars turn out to be, and how they compare with replicates and cone-based bounds, is the subject of [[Bayesian Cubature and Probabilistic Error Bars for QMC]].

### Worked Example - n = 2 to the 20 on an H100

Take $n = 2^{20} = 1{,}048{,}576$ points in FP64 on an H100 SXM (3.35 TB/s HBM3, 67 TFLOPS FP64 Tensor Core, 50 MB L2, per [NVIDIA](https://www.nvidia.com/en-us/data-center/h100/)). QMCPy's own example builds a lattice Gram matrix at exactly this size with $d = 5$ and $\alpha = 4$ and solves with it ([QMCPy 2.0](https://arxiv.org/html/2502.14256v2)).

| Step | Dense GP | Fast lattice GP |
|---|---|---|
| Storage of $K$ | $n^2 \times 8$ B $= 2^{43}$ B $= 8$ TiB | first column, $2^{23}$ B $= 8$ MiB |
| Factor or transform | $n^3/3 \approx 3.8\times10^{17}$ flops | $\approx 5 n\log_2 n \approx 1.0\times10^{8}$ flops |
| Time at peak | $3.8\times10^{17} / 6.7\times10^{13} \approx 5{,}700$ s, about 1.6 h, if it fit | memory-bound: a few passes over 16 MiB of complex data |

*Reading the table:* the dense fit is impossible twice over, since 8 TiB is about a hundred times the GPU's 80 GB, and an hour and a half per optimizer step. The fast fit's data (8 MiB real column, 16 MiB complex spectrum) fits in L2. Its arithmetic intensity is about $10^8$ flops over tens of megabytes moved, a few flops per byte, far left on the [[Roofline Model and Arithmetic Intensity|roofline]]. As an estimate, three full passes over 16 MiB read and written is about 100 MB, or roughly 30 µs at HBM speed and less from L2. These are estimates from the stated peaks, not measurements; at this size the per-step cost is dominated by kernel launches and the column evaluation ($nd = 5\times10^6$ multiply-adds), not by the transform.

What stays expensive is *prediction*. The posterior mean at an arbitrary point needs $k(x)^{\top} a$, which is $O(n)$ per point, $O(n m d)$ for $m$ test points ([Kaarnioja et al.](https://arxiv.org/pdf/2007.06367)). Evaluating on a *shifted copy* of the lattice is again an FFT, $O(Ln\log n)$ for $L$ shifts. On a GPU, arbitrary-point prediction is a dense cross-kernel matrix-vector product, the kind of brute-force kernel sum that KeOps and tiled [[Kernel Fusion|fused]] kernels are built for.

### Derivatives, Batches and Multiple Tasks

- **Derivatives.** With $m$ derivative observations per point (from autodiff of a simulator), the Gram matrix is an $m \times m$ block matrix whose blocks share the same eigenvectors. Each frequency then needs an $m \times m$ solve: $O(m^2 n\log n + m^3 n + nm^2 d)$ work and $O(nm^2)$ storage ([Sorokin, Robbe & Hickernell 2025](https://proceedings.mlr.press/v271/sorokin25a.html)). On a GPU that is $n$ independent tiny solves, the shape of [[Batched Small-Matrix Linear Algebra]].
- **Batches.** FastGPs supports batched GPs "for simultaneously modeling vector-output simulations" ([Sorokin thesis](https://arxiv.org/pdf/2511.21915)): many independent transforms of the same length, which is cuFFT's batched plan.
- **Multiple tasks.** A multitask kernel is a task kernel times a spatial kernel, $R = BB^{\top} + \operatorname{diag}(t)$. With per-task point sets of size $n_\ell$, the transformed matrix is a block matrix of diagonal blocks, inverted by recursive $2\times2$ block inversion where "after reindexing tasks, the Schur complements become diagonal". With $L$ equal-size tasks that costs $O(L^3 n)$ plus $O(L^2(n\log n + dn))$ to form; badly unbalanced sizes push toward $O(N^2)$ ([Sorokin et al. 2026](https://arxiv.org/html/2603.16014v1)).

## ***Where It Is Now***
---
*As of December 2026 fast kernel methods on low-discrepancy points are a working research stack built by one group around QMCPy and FastGPs. GPU use comes through PyTorch rather than custom kernels, and the published benchmarks run on laptops.*

- **Software.** QMCPy 2.0 provides `KernelShiftInvar`, `KernelDigShiftInvar`, `FastGramMatrixLattice`, `fftbr`, `ifftbr` and `fwht` ([QMCPy 2.0](https://arxiv.org/html/2502.14256v2)). FastGPs (`pip install fastgps`) adds lattice and digital-net GP classes, batched, multitask and derivative-informed GPs, fast Bayesian cubature and "efficient variance projections for multilevel methods", on PyTorch with GPU support ([Sorokin thesis](https://arxiv.org/pdf/2511.21915)). Its lattice example fits 1,024 points of a 1-D Ackley function and reports a relative $L_2$ error of $1.96\times10^{-4}$, falling to $6.43\times10^{-6}$ after one doubling ([FastGPs docs](https://alegresor.github.io/fastgps/examples/simple/fgp_lattice)).
- **Measured speed.** A 2-D Ackley GP with $n = 4096$ fit "over a thousand times faster" than a standard GP with slightly better accuracy ([Sorokin thesis](https://arxiv.org/pdf/2511.21915)). The multitask method fit $N = 57{,}344$ points with about 200 likelihood steps in under 15 seconds on an M3 MacBook Pro in double precision, and reached cubature errors below $10^{-8}$ on a benchmark where baselines stalled near $10^{-6}$ ([Sorokin et al. 2026](https://arxiv.org/html/2603.16014v1)).
- **Digital nets are winning in practice.** The multitask paper ran only the digital-net variant because "the periodicity requirement for the SI-LAT variant significantly hurts performance" ([Sorokin et al. 2026](https://arxiv.org/html/2603.16014v1)). In Bayesian multilevel QMC, digital-net error estimates were "found to be reliable", while lattice standard errors "often proved unreliable" on an Asian option and a Darcy flow problem ([Sorokin et al. 2025](https://arxiv.org/html/2510.24604v1)).
- **GPUs in the papers.** None of the 2025–26 papers report a GPU timing for the fast method itself. The one GPU figure is the Darcy flow simulator in the MLQMC paper, which "required over 12 hours running in parallel on 5 NVIDIA A100 80 GB GPUs" to generate data ([Sorokin et al. 2025](https://arxiv.org/html/2510.24604v1)). That fits the cost model: once fitting is $O(n\log n)$, the simulator, not the GP, is the GPU workload.
- **Theory.** Lattice kernel interpolation reaches a worst-case $L_2$ error of $O(n^{-\alpha/4+\delta})$, matching a lower bound of $n^{-\alpha/4}$ for any lattice-based method, with constants independent of dimension under weight conditions ([Kaarnioja et al.](https://arxiv.org/pdf/2007.06367)).
- **Not in vendor libraries.** Neither cuRAND nor any NVIDIA math library ships lattice rules, Walsh kernels or a long FP64 FWHT; see [[Rank-1 Lattice Rules and Higher-Order Nets on GPUs]] for the point-generation side.

## ***Trade-offs & Open Problems***
---
*The speed is bought with constraints on the data and the kernel. The open questions are about smoothness, error-bar reliability and precision, not about the transform.*

| Issue | What happens | Source or reasoning |
|---|---|---|
| **You must own the design** | Points must be a lattice or digital net, $n$ a power of 2. Fast GPs need LD points, so "one must control the design of experiments". Scattered or historical data cannot use this. | [Sorokin thesis](https://arxiv.org/pdf/2511.21915) |
| **Lattice kernels are periodic** | Non-periodic functions need a periodizing transform, which can "create large bumps in the function" and raise its variation. | [Sorokin thesis](https://arxiv.org/pdf/2511.21915), [Jagadeeswaran & Hickernell 2019](https://arxiv.org/pdf/1809.09803) |
| **Walsh kernels are discontinuous** | DSI kernels "are discontinuous", so the posterior mean is piecewise constant at fine scales. Adaptive-smoothness DSI kernels (weighted sums of higher orders) are the current fix. | [Sorokin thesis](https://arxiv.org/pdf/2511.21915), [Sorokin et al. 2025](https://arxiv.org/html/2510.24604v1) |
| **Conservative error bars** | Lattice Bayesian cubature's true error ranged from near the tolerance to about $10^{-7}$ of it; digital-net standard errors were "rather conservative". Safe, but wasteful samples. | [Jagadeeswaran & Hickernell 2019](https://arxiv.org/pdf/1809.09803), [Sorokin et al. 2025](https://arxiv.org/html/2510.24604v1) |
| **Precision** | Eigenvalues span from about $n$ down to tiny values, and $1 - n/\lambda_1$ cancels. In FP32 the small eigenvalues and the log-determinant lose most of their digits, which is why the software defaults to FP64. On FP64-light GPUs this costs less than it seems, because the transform is memory-bound. | [Jagadeeswaran & Hickernell 2019](https://arxiv.org/pdf/1809.09803); FP32 remark is reasoning from the spectrum, not a published test |
| **Prediction is still dense** | $O(n)$ per arbitrary test point. Many test points at large $n$ need a tiled kernel-sum kernel, unless the test set is itself a shifted lattice. | [Kaarnioja et al.](https://arxiv.org/pdf/2007.06367) |
| **Unbalanced multitask** | Cost moves toward $O(N^2)$ as task sizes diverge. | [Sorokin et al. 2026](https://arxiv.org/html/2603.16014v1) |
| **Bit-reversed FFT on GPUs** | QMCPy's skip-the-first-step FFT has no cuFFT equivalent; a gather pass or linear order is needed. | [QMCPy 2.0](https://arxiv.org/html/2502.14256v2); cuFFT remark from its documented plan types |
| **No FP64 long FWHT kernel** | ML Hadamard kernels target short FP16 transforms; a GP needs one long FP64 transform, so a dedicated kernel would help. | Reasoning from [[Random Hadamard Transforms in Low-Precision Training Kernels]] |

Open questions the sources raise: whether lattice error bars can be made reliable without periodization, how far higher-order and adaptive DSI kernels close the smoothness gap, and how the multitask block algorithm behaves with dozens of tasks.

## ***Resources***
---
*The two Jagadeeswaran papers explain the method; QMCPy 2.0 is the reference for kernels and APIs; Sorokin's thesis and the 2026 multitask paper show where it is going.*

- Jagadeeswaran & Hickernell, [Fast automatic Bayesian cubature using lattice sampling](https://arxiv.org/pdf/1809.09803) (Stat. Comput. 2019): circulant Gram matrices, cost theorem, the $1 - n/\lambda_1$ cancellation fix, periodizing transforms.
- Jagadeeswaran & Hickernell, [Fast automatic Bayesian cubature using Sobol' sampling](https://link.springer.com/chapter/10.1007/978-3-031-10193-9_15) (Springer, 2022): DSI kernels and the FWHT.
- Jagadeeswaran, [Fast automatic Bayesian cubature using matching kernels and designs](https://arxiv.org/pdf/2210.03253) (PhD thesis, IIT, 2019): the "fast Bayesian transform" conditions.
- Sorokin et al., [QMCPy 2.0](https://arxiv.org/html/2502.14256v2) (2025): SI and DSI kernel formulas, closed forms up to order 4, `FastGramMatrixLattice`, `fftbr`, `fwht`.
- Sorokin, [Algorithms and scientific software for QMC, fast GP regression, and SciML](https://arxiv.org/pdf/2511.21915) (PhD thesis, Nov 2025): FastGPs and its features.
- Sorokin, Robbe & Hickernell, [Fast Gaussian process regression for high dimensional functions with derivative information](https://proceedings.mlr.press/v271/sorokin25a.html) (ProbNum 2025).
- Sorokin, Robbe, Geraci, Eldred & Hickernell, [Fast Bayesian multilevel quasi-Monte Carlo](https://arxiv.org/html/2510.24604v1) (Oct 2025).
- Sorokin, Robbe, Liu, Mak & Hickernell, [Fast multitask Gaussian processes](https://arxiv.org/abs/2603.16014) (Mar 2026, v2 Sep 2026).
- Kaarnioja, Kazashi, Kuo, Nobile & Sloan, [Fast approximation by periodic kernel-based lattice-point interpolation](https://arxiv.org/pdf/2007.06367) (Numer. Math.).
- Zeng, Leung & Hickernell, [Error analysis of splines for periodic problems using lattice designs](https://ideas.repec.org/h/spr/sprchp/978-3-540-31186-7_31.html) (MCQMC 2004, publ. 2006).
- [FastGPs fast lattice GP example](https://alegresor.github.io/fastgps/examples/simple/fgp_lattice): API, dtype handling, cubature output.

## ***Related Notes***
---
*The point sets come from the lattice and QMC notes, the transforms from the FFT and Hadamard notes, and the dense alternatives from the linear algebra notes.*

- [[Rank-1 Lattice Rules and Higher-Order Nets on GPUs]] — The lattices and digital nets this note fits kernels on.
- [[Quasi-Monte Carlo on GPUs]] — Sobol' points, digital shifts and RQMC.
- [[Median Lattice Rules and Random Generating Vectors]] — The replicate-based error estimates that Bayesian cubature replaces.
- [[FFT on GPUs]] — cuFFT plans, real-to-complex transforms and bit reversal.
- [[Random Hadamard Transforms in Low-Precision Training Kernels]] — Fast Walsh-Hadamard kernels in ML.
- [[Dense LU and Cholesky Factorization on GPUs]] — The $O(n^3)$ route this avoids.
- [[Tile Low-Rank and Mixed-Precision Tile Cholesky]] — The approximate route for scattered data.
- [[Krylov Solvers on GPUs]] — Conjugate gradient, the iterative route used by GPyTorch.
- [[Batched Small-Matrix Linear Algebra]] — Per-frequency solves for derivative and multitask GPs.
- [[Parallel Reduction and Scan]] — Likelihood sums.
- [[Roofline Model and Arithmetic Intensity]] — Why the fast fit is memory-bound.
- [[CUDA Graphs]] — Capturing the short per-step pipeline.
- [[Gaussian Process Likelihoods at Scale on GPUs]] — Planned: exact MLE, Vecchia, KeOps and GPyTorch for general data.
- [[Lattice-Based Function Approximation on GPUs]] — Planned: Fourier coefficients from one lattice FFT.
- [[GPU Integrators for Feynman Loop Integrals]] — Planned: where lattice QMC runs on GPUs today.
- [[Bayesian Cubature and Probabilistic Error Bars for QMC]] — How reliable the fast Bayesian error bars are, against replicates and cone-based bounds.
