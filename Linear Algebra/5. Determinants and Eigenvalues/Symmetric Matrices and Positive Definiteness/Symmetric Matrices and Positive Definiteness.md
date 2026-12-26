---
tags:
  - linear-algebra
  - determinants-and-eigenvalues
  - symmetric-matrices
  - spectral-theorem
  - positive-definite
  - quadratic-forms
status: complete
sources:
  - https://math.mit.edu/~gs/LectureNotes/
  - https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011
  - https://linear.axler.net/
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
    - [[#Real Eigenvalues|Real Eigenvalues]]
    - [[#Perpendicular Eigenvectors|Perpendicular Eigenvectors]]
    - [[#The Spectral Theorem|The Spectral Theorem]]
    - [[#Quadratic Forms|Quadratic Forms]]
    - [[#Positive Definite Matrices and Five Equivalent Tests|Positive Definite Matrices and Five Equivalent Tests]]
    - [[#The Geometry, Ellipses and Bowls|The Geometry, Ellipses and Bowls]]
- [[#Where These Matrices Come From|Where These Matrices Come From]]
- [[#Worked Examples|Worked Examples]]
- [[#Common Mistakes|Common Mistakes]]
- [[#Exercises|Exercises]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Symmetric matrices ($A^\top = A$) are the best-behaved matrices there are: their eigenvalues are real, their eigenvectors are perpendicular, and they can always be diagonalized by a rotation. Positive definite matrices are the symmetric ones with all eigenvalues positive; they describe energies, covariances and the curvature at the bottom of a bowl.*

- **Spectral theorem:** every real symmetric $A$ is $A = Q\Lambda Q^\top$ with $Q$ orthogonal and $\Lambda$ real diagonal.
- **Equivalently:** $A = \lambda_1q_1q_1^\top + \cdots + \lambda_nq_nq_n^\top$, a sum of projections weighted by eigenvalues.
- **Positive definite:** $x^\top Ax > 0$ for every $x \ne 0$.
- **Tests (all equivalent, for symmetric $A$):** all eigenvalues $> 0$; all pivots $> 0$; all upper-left determinants $> 0$; $A = R^\top R$ with $R$ having independent columns; $x^\top Ax > 0$.
- **$A^\top A$** is always positive semidefinite, and positive definite when $A$ has independent columns.
- **Prerequisites:** [[Diagonalization and Matrix Powers]], [[Gram-Schmidt and QR Factorization]]. **Next:** [[Singular Value Decomposition]].

## ***The Problem***
---
*General matrices can have complex eigenvalues and too few eigenvectors. But the matrices that come out of real problems (covariances, energies, Hessians, $A^\top A$ in least squares) are symmetric, and for them none of those problems occur. We want to know exactly what symmetry buys, and how to tell when a symmetric matrix is "positive".*

In optimization, a point where the gradient is zero is a minimum when the matrix of second derivatives (the Hessian) is positive definite. In statistics, a covariance matrix must be positive semidefinite, and its eigenvectors are the principal components. In engineering, a stiffness matrix is positive definite exactly when the structure is stable. All three are the same test.

## ***Intuition***
---
*A symmetric matrix stretches space along $n$ perpendicular axes, by possibly different amounts, and does nothing else: no shearing, no rotating. Rotate to those axes, scale, rotate back.*

Compare $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ (symmetric: stretch by 3 along $(1,1)$, by 1 along $(1,-1)$, axes perpendicular) with $\begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ (not symmetric: eigenvectors $(1,1)$ and $(1,-2)$ are not perpendicular, so it stretches along slanted axes, which looks like stretching plus shearing). Positive definite adds: all the stretch factors are positive, so nothing gets flipped or crushed.

## ***Derivations***
---
*Three proofs (real eigenvalues, perpendicular eigenvectors, the spectral theorem), then the theory of positive definiteness.*

#### **Real Eigenvalues**
Let $A$ be real symmetric and $Ax = \lambda x$, allowing complex $\lambda$ and $x$ for the moment. Take complex conjugates (written $\bar{\ }$): $A\bar{x} = \bar\lambda\bar{x}$, since $A$ is real. Now compute $\bar{x}^\top Ax$ two ways:

$$
\bar x^\top(Ax) = \lambda\,\bar x^\top x, \qquad (\bar x^\top A)x = (A^\top\bar x)^\top x = (A\bar x)^\top x = \bar\lambda\,\bar x^\top x.
$$

So $\lambda\,\bar x^\top x = \bar\lambda\,\bar x^\top x$. And $\bar x^\top x = \sum|x_i|^2 > 0$ for $x \ne 0$. Hence $\lambda = \bar\lambda$: **$\lambda$ is real.** The eigenvectors can then be chosen real too.

#### **Perpendicular Eigenvectors**
Let $Ax = \lambda_1x$ and $Ay = \lambda_2y$ with $\lambda_1 \ne \lambda_2$. Then

$$
\lambda_1\,x^\top y = (Ax)^\top y = x^\top A^\top y = x^\top Ay = \lambda_2\,x^\top y,
$$

so $(\lambda_1 - \lambda_2)\,x^\top y = 0$, and $x^\top y = 0$. **Eigenvectors for different eigenvalues are perpendicular.** (Symmetry was used in $A^\top = A$.) For a repeated eigenvalue, Gram-Schmidt inside its eigenspace gives perpendicular eigenvectors there too.

#### **The Spectral Theorem**
**Theorem.** A real symmetric $n\times n$ matrix has $n$ real eigenvalues and an orthonormal basis of eigenvectors $q_1, \dots, q_n$. With $Q = [q_1 \cdots q_n]$,

$$
A = Q\Lambda Q^\top = \sum_{i=1}^n \lambda_i\,q_iq_i^\top.
$$

The first form is [[Diagonalization and Matrix Powers|diagonalization]] with $X = Q$ and $X^{-1} = Q^\top$. The second is the outer-product view of [[Matrix Multiplication]] applied to $(Q\Lambda)Q^\top$. Each $q_iq_i^\top$ is the projection onto the line through $q_i$, so *a symmetric matrix is a weighted sum of perpendicular projections.* (The full proof that repeated eigenvalues never cause a shortage of eigenvectors goes by induction on $n$, or via the Schur form; see Axler chapter 7, [Linear Algebra Done Right](https://linear.axler.net/).)

#### **Quadratic Forms**
For symmetric $A$, the function $f(x) = x^\top Ax$ is a **quadratic form**. In $2 \times 2$:

$$
\begin{bmatrix} x & y \end{bmatrix}\begin{bmatrix} a & b \\ b & c \end{bmatrix}\begin{bmatrix} x \\ y \end{bmatrix} = ax^2 + 2bxy + cy^2.
$$

In the eigenvector coordinates $z = Q^\top x$ the cross terms disappear:

$$
x^\top Ax = x^\top Q\Lambda Q^\top x = z^\top\Lambda z = \lambda_1z_1^2 + \cdots + \lambda_nz_n^2.
$$

*In plain English: rotate to the principal axes, and the quadratic is a sum of squares, each weighted by an eigenvalue.* This is the "principal axis theorem".

#### **Positive Definite Matrices and Five Equivalent Tests**
A symmetric $A$ is **positive definite** if $x^\top Ax > 0$ for all $x \neq 0$. For symmetric $A$, these are equivalent:

1. **Energy:** $x^\top Ax > 0$ for all $x \ne 0$.
2. **Eigenvalues:** all $\lambda_i > 0$.
3. **Pivots:** all pivots of elimination are $> 0$ (no row swaps needed).
4. **Upper-left determinants:** $\det$ of the top-left $1\times1$, $2\times2$, ..., $n\times n$ blocks are all $> 0$.
5. **Factor:** $A = R^\top R$ for some $R$ with independent columns (for example the Cholesky factor).

Why some of these agree:
- **1 ⇔ 2:** $x^\top Ax = \sum\lambda_iz_i^2$. If all $\lambda_i > 0$ this is positive for $z \ne 0$. Conversely $q_i^\top Aq_i = \lambda_i$, so $\lambda_i > 0$.
- **5 ⇒ 1:** $x^\top R^\top Rx = \|Rx\|^2 > 0$ when $Rx \ne 0$, which independent columns guarantee.
- **3 ⇔ 1, in $2\times 2$:** complete the square. With pivots $a$ and $c - b^2/a$,
$$
ax^2 + 2bxy + cy^2 = a\left(x + \frac{b}{a}y\right)^2 + \left(c - \frac{b^2}{a}\right)y^2.
$$
The multiplier $b/a$ appears inside the square and the pivots appear outside. Positive pivots make the expression a positive sum of squares. In general, $A = LDL^\top$ gives $x^\top Ax = \sum d_i(L^\top x)_i^2$ with the pivots $d_i$ as weights.
- **3 ⇔ 4:** the $k$-th upper-left determinant equals the product of the first $k$ pivots.

**Semidefinite:** replace $> 0$ by $\ge 0$ throughout (eigenvalues $\ge 0$, $x^\top Ax \ge 0$). $A^\top A$ is always positive semidefinite, since $x^\top A^\top Ax = \|Ax\|^2 \ge 0$.

#### **The Geometry, Ellipses and Bowls**
For positive definite $A$:
- **The graph of $f(x) = x^\top Ax$ is a bowl** with its minimum at $0$. The eigenvalues are the curvatures along the principal axes. A bowl that is much steeper in one direction than another (a large ratio $\lambda_{\max}/\lambda_{\min}$) is what makes gradient descent zigzag ([[Optimizers]]).
- **The level set $x^\top Ax = 1$ is an ellipse** (ellipsoid in higher dimensions) with axes along the eigenvectors $q_i$ and half-lengths $1/\sqrt{\lambda_i}$. In $z$ coordinates it reads $\lambda_1z_1^2 + \lambda_2z_2^2 = 1$.

If some eigenvalue is negative, the graph is a saddle and the level set is a hyperbola: the matrix is **indefinite**.

## ***Where These Matrices Come From***
---
*Positive definite matrices are not exotic. They are the normal case in applications.*

| Source | Matrix | Why positive (semi)definite |
|---|---|---|
| Least squares | $A^\top A$ | $x^\top A^\top Ax = \|Ax\|^2$ ([[Least Squares]]) |
| Statistics | Covariance $\Sigma = \frac{1}{N}\sum (x_i - \mu)(x_i - \mu)^\top$ | Variance of $w^\top x$ is $w^\top\Sigma w \ge 0$ |
| Optimization | Hessian $\nabla^2 f$ at a strict local minimum | The function curves up in every direction |
| Physics | Stiffness or mass matrices | Energy $\tfrac12 x^\top Kx$ is positive |
| Kernels in ML | Gram matrix $K_{ij} = k(x_i, x_j)$ | Defined to be positive semidefinite |

## ***Worked Examples***
---
*Use all five tests on Example 2 and watch them agree.*

#### **Example 1 Spectral Decomposition**
$A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$: $\lambda = 3, 1$ with unit eigenvectors $q_1 = \frac{1}{\sqrt2}(1, 1)$, $q_2 = \frac{1}{\sqrt2}(1, -1)$.

$$
A = 3\cdot\frac12\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix} + 1\cdot\frac12\begin{bmatrix} 1 & -1 \\ -1 & 1 \end{bmatrix} = \begin{bmatrix} 1.5 + 0.5 & 1.5 - 0.5 \\ 1.5 - 0.5 & 1.5 + 0.5 \end{bmatrix} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}. \;✓
$$

#### **Example 2 Five Tests on One Matrix**
Same $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$.
1. **Energy:** $2x^2 + 2xy + 2y^2 = 2(x + \tfrac12y)^2 + \tfrac32y^2 > 0$ unless $x = y = 0$. ✓
2. **Eigenvalues:** $3, 1 > 0$. ✓
3. **Pivots:** $2$ and $2 - \tfrac12 = \tfrac32$, both $> 0$. ✓ (They appear in the completed square in test 1.)
4. **Upper-left determinants:** $2 > 0$ and $\det A = 3 > 0$. ✓ ($3 = 2 \cdot \tfrac32$, the product of the pivots.)
5. **Cholesky:** $A = LL^\top$ with $L = \begin{bmatrix} \sqrt2 & 0 \\ \frac{1}{\sqrt2} & \sqrt{\tfrac32} \end{bmatrix}$. Check: $LL^\top = \begin{bmatrix} 2 & 1 \\ 1 & \tfrac12 + \tfrac32 \end{bmatrix} = A$. ✓

**Ellipse:** $2x^2 + 2xy + 2y^2 = 1$ has its long axis along $(1, -1)$ with half-length $1/\sqrt1 = 1$, and its short axis along $(1, 1)$ with half-length $1/\sqrt3 \approx 0.577$. Check the point $\frac{1}{\sqrt2}(1, -1)$: $2\cdot\tfrac12 - 2\cdot\tfrac12 + 2\cdot\tfrac12 = 1$. ✓

#### **Example 3 Indefinite and Semidefinite**
- $B = \begin{bmatrix} 1 & 3 \\ 3 & 1 \end{bmatrix}$: $\det B = 1 - 9 = -8 < 0$, so one eigenvalue is negative ($\lambda = 4, -2$). At $x = (1, -1)$: $x^\top Bx = 1 - 6 + 1 = -4 < 0$. Indefinite: a saddle.
- $C = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$: $\lambda = 5, 0$. $x^\top Cx = (x + 2y)^2 \ge 0$, and $= 0$ along $x = -2y$. Positive semidefinite, not definite.

#### **Example 4 A Hessian Test**
Is $(0, 0)$ a minimum of $f(x, y) = x^2 + 4xy + 5y^2$? Write $f = \begin{bmatrix} x & y \end{bmatrix}\begin{bmatrix} 1 & 2 \\ 2 & 5 \end{bmatrix}\begin{bmatrix} x \\ y\end{bmatrix}$. Upper-left determinants: $1 > 0$, $5 - 4 = 1 > 0$. Positive definite, so yes: $f = (x + 2y)^2 + y^2$.

## ***Common Mistakes***
---
*Positive entries are not positive definite.*

- **Positive entries $\Rightarrow$ positive definite.** $\begin{bmatrix} 1 & 3 \\ 3 & 1\end{bmatrix}$ has all positive entries and is indefinite.
- **Applying the tests to non-symmetric matrices.** The tests assume $A = A^\top$. For a non-symmetric $M$, $x^\top Mx = x^\top\tfrac12(M + M^\top)x$, so test the symmetric part.
- **Checking only $\det A > 0$.** $-I$ in $2\times2$ has $\det = 1$ and is negative definite. All the upper-left determinants are needed.
- **Forgetting to normalize eigenvectors** when building $Q$. $Q^\top Q = I$ needs unit vectors.

## ***Exercises***
---
*Answers are folded.*

1. Write $A = \begin{bmatrix} 5 & 4 \\ 4 & 5 \end{bmatrix}$ as $Q\Lambda Q^\top$.
2. For which $b$ is $\begin{bmatrix} 2 & b \\ b & 8 \end{bmatrix}$ positive definite?
3. Is $\begin{bmatrix} 2 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 2 \end{bmatrix}$ positive definite? Use upper-left determinants.
4. Show that if $A$ and $B$ are positive definite, so is $A + B$.

> [!NOTE]- Answers
> 1. $\lambda = 9$ with $\frac{1}{\sqrt2}(1,1)$, $\lambda = 1$ with $\frac{1}{\sqrt2}(1,-1)$. $Q = \frac{1}{\sqrt2}\begin{bmatrix}1&1\\1&-1\end{bmatrix}$, $\Lambda = \operatorname{diag}(9, 1)$.
> 2. $2 > 0$ and $16 - b^2 > 0$: $-4 < b < 4$.
> 3. Determinants $2$, $3$, $4$, all positive. Yes. (Pivots $2, \tfrac32, \tfrac43$, as found in [[Matrix Inverse]].)
> 4. $x^\top(A + B)x = x^\top Ax + x^\top Bx > 0$ for $x \neq 0$.

## ***Resources***
---
*Strang lectures 25 to 27; Boyd and Vandenberghe for applications of positive definite matrices.*

- [MIT 18.06SC, Lectures 25 to 27](https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011): symmetric matrices, positive definiteness, minima.
- [Gilbert Strang, Lecture Notes for Linear Algebra (2021)](https://math.mit.edu/~gs/LectureNotes/): Part 6, "Symmetric positive definite matrices" and Rayleigh quotients.
- [Sheldon Axler, Linear Algebra Done Right, chapter 7](https://linear.axler.net/): the spectral theorem and positive operators, with full proofs.
- [Introduction to Applied Linear Algebra](https://web.stanford.edu/~boyd/vmls/): Gram matrices and least squares in practice.

## ***Related Notes***
---
*Symmetric positive definite matrices are where linear algebra meets optimization and statistics.*

- [[Diagonalization and Matrix Powers]] — Previous note.
- [[Singular Value Decomposition]] — Next note. Built from the spectral theorem applied to $A^\top A$.
- [[LU Factorization]] — Cholesky $A = LL^\top$ for positive definite $A$.
- [[Least Squares]] — Where $A^\top A$ comes from.
- [[Optimizers]] — The Hessian's eigenvalues set the step sizes that gradient methods can use.
- [[Dense LU and Cholesky Factorization on GPUs]] — Cholesky at scale.
- [[Tile Low-Rank and Mixed-Precision Tile Cholesky]] — Cholesky for huge covariance matrices.
