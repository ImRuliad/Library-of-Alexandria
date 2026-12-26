---
tags:
  - linear-algebra
  - svd-and-computation
  - condition-number
  - floating-point
  - numerical-stability
  - norms
status: complete
sources:
  - https://people.maths.ox.ac.uk/trefethen/text.html
  - https://math.mit.edu/~gs/LectureNotes/
  - https://ocw.mit.edu/courses/mathematics/18-335j-introduction-to-numerical-methods-spring-2019/week-2/
  - https://web.stanford.edu/~boyd/vmls/
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Intuition|Intuition]]
- [[#Derivations|Derivations]]
    - [[#Vector and Matrix Norms|Vector and Matrix Norms]]
    - [[#The Condition Number|The Condition Number]]
    - [[#The Error Bound|The Error Bound]]
    - [[#Floating Point in One Paragraph|Floating Point in One Paragraph]]
    - [[#Stable and Unstable Algorithms|Stable and Unstable Algorithms]]
    - [[#Practical Rules|Practical Rules]]
- [[#Cost Table|Cost Table]]
- [[#Worked Examples|Worked Examples]]
- [[#Common Mistakes|Common Mistakes]]
- [[#Exercises|Exercises]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Some problems amplify small errors in the data no matter how carefully you compute. The condition number $\kappa(A) = \sigma_{\max}/\sigma_{\min}$ measures that amplification for $Ax = b$. A good algorithm adds only rounding-sized errors on top; the condition number decides how much those errors then grow.*

- **Condition number:** $\kappa(A) = \|A\|\,\|A^{-1}\| = \sigma_1/\sigma_n$ (2-norm). Always $\ge 1$. $\kappa = \infty$ for singular $A$.
- **Error bound:** $\dfrac{\|\delta x\|}{\|x\|} \le \kappa(A)\,\dfrac{\|\delta b\|}{\|b\|}$.
- **Rule of thumb:** with double precision (about 16 digits), expect to lose about $\log_{10}\kappa(A)$ digits in the solution.
- **Conditioning is a property of the problem; stability is a property of the algorithm.** LU with partial pivoting, Householder QR and the SVD are stable in practice; forming $A^\top A$ or $A^{-1}$ adds avoidable error.
- **Prerequisites:** [[Singular Value Decomposition]], [[LU Factorization]]. This is the last note in the reading order.

## ***The Problem***
---
*Exact arithmetic is a fiction on computers. Every number is rounded to about 16 significant digits (or 7 in single precision, 3 in half precision), and every measurement has noise. We need to know when those small errors stay small and when they explode.*

Two systems can look almost identical and behave completely differently. One gives the same answer to 15 digits no matter how you compute it. The other changes its answer from $(1, 1)$ to $(0, 2)$ when one entry of $b$ changes in the fifth decimal place ([[#Example 1 A Nearly Singular System|Example 1]]). No algorithm can fix the second system; you need to recognize it, and then either reformulate, regularize, or accept the uncertainty. For GPU work this matters even more, because tensor cores compute in low precision ([[Tensor Core Accumulation Numerics]]).

## ***Intuition***
---
*Think of the two lines in a $2\times2$ system. If they cross at a wide angle, nudging one line moves the crossing point only a little. If they are nearly parallel, a tiny nudge slides the crossing point a long way along them. Nearly parallel lines mean nearly dependent columns, a nearly singular matrix, and a large condition number.*

In SVD terms: $A$ stretches some direction by $\sigma_1$ and squashes another by $\sigma_n$. Solving $Ax = b$ undoes $A$, so it stretches the squashed direction back by $1/\sigma_n$. Any error in $b$ that happens to lie along that direction gets multiplied by $1/\sigma_n$, while the true signal may have been along the $\sigma_1$ direction. The ratio of those two effects is $\sigma_1/\sigma_n$.

## ***Derivations***
---
*Norms first, then the condition number, then the bound.*

#### **Vector and Matrix Norms**
A **vector norm** measures size: the 2-norm $\|x\|_2 = \sqrt{\sum x_i^2}$ (the usual length), the 1-norm $\sum|x_i|$, the max-norm $\max|x_i|$. The **matrix 2-norm** is the largest stretch:

$$
\|A\|_2 = \max_{x \neq 0}\frac{\|Ax\|_2}{\|x\|_2} = \sigma_1(A).
$$

(Proved in the last exercise of [[Singular Value Decomposition]].) It satisfies $\|Ax\| \le \|A\|\,\|x\|$ and $\|AB\| \le \|A\|\,\|B\|$. The inverse undoes the stretches, so $\|A^{-1}\|_2 = 1/\sigma_n$.

#### **The Condition Number**
For invertible square $A$:

$$
\kappa(A) = \|A\|\,\|A^{-1}\| = \frac{\sigma_1}{\sigma_n} \ge 1.
$$

- $\kappa(I) = 1$; $\kappa(Q) = 1$ for any orthogonal $Q$ (all $\sigma_i = 1$). Orthogonal matrices are perfectly conditioned.
- $\kappa(cA) = \kappa(A)$: scaling does not change conditioning. That is why a small determinant is **not** a sign of trouble ([[Determinants#Common Mistakes|see Determinants]]).
- For symmetric positive definite $A$, $\kappa = \lambda_{\max}/\lambda_{\min}$.
- $\kappa(A^\top A) = \kappa(A)^2$, since the singular values of $A^\top A$ are $\sigma_i^2$.

#### **The Error Bound**
Solve $Ax = b$ exactly, but with data error: $A(x + \delta x) = b + \delta b$. Subtract $Ax = b$: $A\,\delta x = \delta b$, so $\delta x = A^{-1}\delta b$ and

$$
\|\delta x\| \le \|A^{-1}\|\,\|\delta b\|.
$$

Also $\|b\| = \|Ax\| \le \|A\|\,\|x\|$, so $\frac{1}{\|x\|} \le \frac{\|A\|}{\|b\|}$. Multiply the two inequalities:

$$
\boxed{\frac{\|\delta x\|}{\|x\|} \le \|A\|\,\|A^{-1}\|\,\frac{\|\delta b\|}{\|b\|} = \kappa(A)\,\frac{\|\delta b\|}{\|b\|}.}
$$

*In plain English: the relative error in the answer can be up to $\kappa$ times the relative error in the data.* The bound is attained when $b$ lies along $u_1$ and $\delta b$ along $u_n$. A similar bound, with a slightly more complicated form, holds for errors in $A$ itself.

#### **Floating Point in One Paragraph**
IEEE double precision stores numbers with a 53-bit significand, so each arithmetic result is the exact result rounded to a relative error of at most $u = 2^{-53} \approx 1.1 \times 10^{-16}$ (the **unit roundoff**; "machine epsilon", the gap between 1 and the next number, is $2^{-52} \approx 2.2\times10^{-16}$). Single precision has machine epsilon about $1.2\times10^{-7}$, half precision (FP16) about $9.8\times10^{-4}$. Every stored input already carries a relative error of about $u$. So even a perfect algorithm faces $\|\delta b\|/\|b\| \approx u$, and the bound above says to expect a relative error around $\kappa(A)\,u$ in $x$. With $u \approx 10^{-16}$, that is the "lose $\log_{10}\kappa$ digits" rule. Details of how rounding errors accumulate in sums and dot products are in [[Rounding-Error Analysis for GPU Kernels]].

#### **Stable and Unstable Algorithms**
An algorithm is **backward stable** if the answer it computes is the exact answer to a slightly perturbed problem: $\tilde x$ solves $(A + \delta A)\tilde x = b$ with $\|\delta A\|/\|A\|$ on the order of $u$. Then the error in $\tilde x$ is about $\kappa(A)\,u$, as good as the data allows. This is the key idea of Trefethen and Bau's [Numerical Linear Algebra](https://people.maths.ox.ac.uk/trefethen/text.html) (lectures 12 to 17).

| Algorithm | Stability |
|---|---|
| LU **without** pivoting | Unstable: tiny pivots create huge multipliers ([[LU Factorization#Why Pivot Even When You Do Not Have To\|the $\varepsilon$ example]]) |
| LU with partial pivoting | Backward stable in practice (rare contrived counterexamples exist) |
| Cholesky on positive definite $A$ | Backward stable, no pivoting needed |
| Householder QR | Backward stable |
| Classical Gram-Schmidt | Can lose orthogonality badly |
| Normal equations $A^\top A\hat x = A^\top b$ | Works with $\kappa(A)^2$: can lose twice the digits |
| $x = A^{-1}b$ via an explicit inverse | Usually less accurate than solving with LU |

#### **Practical Rules**
1. **Solve, do not invert.** `solve(A, b)`, not `inv(A) @ b`.
2. **Use QR or SVD for least squares**, not the normal equations, when $\kappa(A)$ is large.
3. **Check $\kappa$** (`np.linalg.cond`) when an answer looks wrong. If $\kappa \approx 10^{12}$, a double-precision answer has about 4 trustworthy digits.
4. **For ill-conditioned problems, change the problem:** drop near-dependent columns, use the truncated SVD (discard tiny $\sigma_i$), or add regularization, $\min\|Ax - b\|^2 + \alpha\|x\|^2$, which replaces $A^\top A$ by $A^\top A + \alpha I$ and raises every eigenvalue by $\alpha$.
5. **Lower precision multiplies the problem.** In FP16 ($u \approx 5\times10^{-4}$) even $\kappa = 10^3$ can wipe out every digit; mixed-precision methods compute in low precision and correct the residual in high precision ([[Floating-Point Emulation on Tensor Cores]]).

## ***Cost Table***
---
*Operation counts for dense $n\times n$ matrices (FLOPs = floating-point operations), as used throughout this folder.*

| Operation | FLOPs (leading term) | Note |
|---|---|---|
| Dot product $x^\top y$ | $2n$ | Level-1 BLAS |
| Matrix-vector $Ax$ | $2n^2$ | Level-2 BLAS, memory-bound |
| Matrix multiply $AB$ | $2n^3$ | Level-3 BLAS, compute-bound ([[Roofline Model and Arithmetic Intensity]]) |
| Triangular solve | $n^2$ | Forward or back substitution |
| LU factorization | $\tfrac23 n^3$ | [[LU Factorization]] |
| Cholesky | $\tfrac13 n^3$ | Symmetric positive definite only |
| Householder QR ($m \times n$) | $2mn^2 - \tfrac23n^3$ | $\tfrac43n^3$ when square |
| Explicit inverse | $2n^3$ | Rarely needed |
| Symmetric eigenvalues and SVD | a modest multiple of $n^3$ | Iterative, cost depends on what is requested |

The level-3 operations (matrix multiply and the factorizations, which libraries organize around it) do $O(n^3)$ work on $O(n^2)$ data, which is why they run near peak speed on GPUs ([[cuBLAS and cuDNN]], [[Tiled Matrix Multiplication (GEMM)]]).

## ***Worked Examples***
---
*Example 1 is small enough to do by hand and still dramatic.*

#### **Example 1 A Nearly Singular System**
$$
A = \begin{bmatrix} 1 & 1 \\ 1 & 1.0001 \end{bmatrix}, \qquad b = \begin{bmatrix} 2 \\ 2.0001 \end{bmatrix} \;\Rightarrow\; x = \begin{bmatrix} 1 \\ 1 \end{bmatrix}.
$$

Now change $b_2$ by $0.0001$: $b' = (2, 2.0002)$. Subtract the equations: $0.0001\,x_2 = 0.0002$, so $x_2 = 2$ and $x_1 = 0$. The answer moved from $(1, 1)$ to $(0, 2)$.

- Relative change in $b$: $\|(0, 0.0001)\|/\|(2, 2.0001)\| \approx 0.0001/2.83 \approx 3.5\times10^{-5}$.
- Relative change in $x$: $\|(-1, 1)\|/\|(1,1)\| = 1$.
- Amplification $\approx 1/(3.5\times10^{-5}) \approx 2.8 \times 10^4$.

The condition number: $A$ is symmetric with eigenvalues $\approx 2.00005$ and $\approx 0.00005$, so $\kappa \approx 40{,}002$. The observed amplification is below the bound, as it must be. Geometrically, the lines $x_1 + x_2 = 2$ and $x_1 + 1.0001x_2 = 2.0001$ are almost parallel.

#### **Example 2 The Hilbert Matrix**
$H_{ij} = \frac{1}{i + j - 1}$ is a famous ill-conditioned matrix. For $n = 10$, $\kappa(H) \approx 1.6\times10^{13}$. Set $x = (1, \dots, 1)$, compute $b = Hx$, and solve $Hx = b$ in double precision with LU: the computed $x$ has errors around $2\times10^{-5}$. About 5 correct digits remain out of 16; the bound $\kappa u \approx 2\times10^{-3}$ is pessimistic here but has the right message. Nothing is wrong with the algorithm; the problem is ill-conditioned.

#### **Example 3 Squaring the Condition Number**
If $\kappa(A) = 10^6$, then $\kappa(A^\top A) = 10^{12}$. Solving least squares through the normal equations in double precision can leave about $16 - 12 = 4$ digits, while QR on $A$ itself leaves about $16 - 6 = 10$.

## ***Common Mistakes***
---
*Most numerical surprises come from blaming the algorithm for the problem or the other way round.*

- **Using $\det A$ to judge near-singularity.** Use $\kappa(A)$; the determinant changes with scaling.
- **Blaming the algorithm for an ill-conditioned problem.** If $\kappa$ is large, a stable algorithm still gives an uncertain answer.
- **Blaming the problem for an unstable algorithm.** If $\kappa$ is small and the answer is still bad, the method is at fault (no pivoting, normal equations, explicit inverse).
- **Checking only the residual.** A small residual $\|b - A\tilde x\|$ does not mean a small error $\|x - \tilde x\|$ when $\kappa$ is large.

## ***Exercises***
---
*Answers are folded.*

1. Find $\kappa(A)$ for $A = \begin{bmatrix} 3 & 0 \\ 0 & 0.01 \end{bmatrix}$.
2. If $\kappa(A) = 10^8$ and you solve in single precision ($u \approx 6\times10^{-8}$), how many digits can you expect?
3. Show that $\kappa(AB) \le \kappa(A)\kappa(B)$.
4. Why does adding $\alpha I$ to $A^\top A$ improve conditioning? Give $\kappa$ before and after if the eigenvalues of $A^\top A$ are $100$ and $10^{-6}$, with $\alpha = 10^{-2}$.

> [!NOTE]- Answers
> 1. Singular values $3$ and $0.01$: $\kappa = 300$.
> 2. $\kappa u \approx 6$: none. The result could be entirely wrong.
> 3. $\|AB\|\,\|(AB)^{-1}\| = \|AB\|\,\|B^{-1}A^{-1}\| \le \|A\|\|B\|\|B^{-1}\|\|A^{-1}\|$.
> 4. It raises every eigenvalue by $\alpha$ without changing the eigenvectors. Before: $100/10^{-6} = 10^8$. After: $100.01/0.010001 \approx 10^4$. (The price is a slightly biased answer.)

## ***Resources***
---
*Trefethen and Bau is the standard first book on these ideas; read lectures 12 to 15 and 20 to 23.*

- [Trefethen and Bau, Numerical Linear Algebra](https://people.maths.ox.ac.uk/trefethen/text.html): conditioning, floating point, stability, and the stability of LU, QR and least squares.
- [MIT 18.335J, Introduction to Numerical Methods, week 2](https://ocw.mit.edu/courses/mathematics/18-335j-introduction-to-numerical-methods-spring-2019/week-2/): floating-point summation and backward stability.
- [Gilbert Strang, Lecture Notes for Linear Algebra (2021)](https://math.mit.edu/~gs/LectureNotes/): Part 4, "Vector and matrix norms".
- [Introduction to Applied Linear Algebra](https://web.stanford.edu/~boyd/vmls/): regularized least squares in applications.

## ***Related Notes***
---
*From here, the GPU and ML folders pick up how these operations are computed at scale.*

- [[Singular Value Decomposition]] — Previous note. Where $\sigma_1/\sigma_n$ comes from.
- [[Linear Algebra - Start Here]] — Back to the reading order.
- [[Rounding-Error Analysis for GPU Kernels]] — How rounding errors add up inside kernels.
- [[Tensor Core Accumulation Numerics]] — Precision of the accumulators in low-precision matrix multiply.
- [[Floating-Point Emulation on Tensor Cores]] — Recovering high precision from low-precision hardware.
- [[Reproducible Floating-Point Summation]] — Why summation order changes the answer.
- [[Krylov Solvers on GPUs]] — Iterative solvers whose speed depends on $\kappa$.
- [[Numerics of Normalization and Softmax Kernels]] — Conditioning ideas in everyday ML kernels.
