---
tags:
  - linear-algebra
  - orthogonality
  - least-squares
  - regression
  - normal-equations
status: complete
sources:
  - https://math.mit.edu/~gs/LectureNotes/
  - https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011
  - https://web.stanford.edu/~boyd/vmls/
  - https://people.maths.ox.ac.uk/trefethen/text.html
  - https://arxiv.org/abs/0907.2397v3
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Intuition|Intuition]]
- [[#Derivations|Derivations]]
    - [[#Setting Up a Fit as Ax = b|Setting Up a Fit as Ax = b]]
    - [[#Derivation 1, Geometry|Derivation 1, Geometry]]
    - [[#Derivation 2, Calculus|Derivation 2, Calculus]]
    - [[#Fitting Other Curves|Fitting Other Curves]]
    - [[#How to Solve It in Practice|How to Solve It in Practice]]
- [[#How We Got Here|How We Got Here]]
- [[#Worked Examples|Worked Examples]]
- [[#Common Mistakes|Common Mistakes]]
- [[#Exercises|Exercises]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*When $Ax = b$ has no solution, least squares finds the $\hat{x}$ that makes $A\hat{x}$ as close to $b$ as possible, measured by the sum of squared errors. The answer solves $A^\top A\hat{x} = A^\top b$. Fitting a line to data is the standard example.*

- **Goal:** minimize $\|Ax - b\|^2 = \sum_i (\text{row}_i \cdot x - b_i)^2$.
- **Answer:** the normal equations $A^\top A\hat{x} = A^\top b$ (when $A$ has independent columns).
- **Two derivations agree:** geometry (project $b$ onto $C(A)$) and calculus (set the gradient $2A^\top(Ax - b)$ to zero).
- **Line fit** $b \approx C + Dt$: $A$ has a column of 1s and a column of $t$s.
- **Numerically**, solve with QR rather than forming $A^\top A$, which squares the condition number.
- **Prerequisites:** [[Orthogonal Projections]]. **Next:** [[Gram-Schmidt and QR Factorization]].

## ***The Problem***
---
*Real data never fits a model exactly. With more measurements than unknowns, the equations contradict each other. We need a principled "best compromise".*

You measure $b = 6, 0, 0$ at times $t = 0, 1, 2$ and believe $b$ is roughly a line $C + Dt$. Three equations, two unknowns:

$$
\begin{aligned}
C + D\cdot 0 &= 6 \\
C + D\cdot 1 &= 0 \\
C + D \cdot 2 &= 0
\end{aligned}
$$

No $(C, D)$ satisfies all three. Least squares picks the line that minimizes the sum of squared vertical misses. This is linear regression, the most used model in statistics and the simplest neural network (one linear layer, squared loss).

## ***Intuition***
---
*Each choice of $x$ gives a vector of predictions $Ax$, which always lies in the column space. The data $b$ sits outside it. The best predictions are the point of the column space nearest to $b$: the projection.*

Squaring the errors does two things: it makes positive and negative misses count the same, and it makes the total a smooth bowl-shaped function of $x$ with one lowest point, which we can find exactly with linear algebra. (Minimizing absolute errors instead is more robust to outliers but needs an iterative method.)

## ***Derivations***
---
*Two independent derivations reach the same equation. Knowing both is useful: the geometric one explains, the calculus one generalizes to [[Optimizers|gradient methods]].*

#### **Setting Up a Fit as Ax = b**
For data points $(t_1, b_1), \dots, (t_m, b_m)$ and the model $b \approx C + Dt$:

$$
\underbrace{\begin{bmatrix} 1 & t_1 \\ 1 & t_2 \\ \vdots & \vdots \\ 1 & t_m \end{bmatrix}}_{A\ (m\times 2)}
\underbrace{\begin{bmatrix} C \\ D \end{bmatrix}}_{x}
\approx
\underbrace{\begin{bmatrix} b_1 \\ b_2 \\ \vdots \\ b_m \end{bmatrix}}_{b}.
$$

The model is **linear in the unknowns** $C, D$. That is what makes it a linear algebra problem, even when the model is curved in $t$.

#### **Derivation 1, Geometry**
From [[Orthogonal Projections]]: the closest point of $C(A)$ to $b$ is $p = A\hat{x}$ with error $e = b - A\hat x$ perpendicular to every column, $A^\top e = 0$, so

$$
A^\top A\hat x = A^\top b.
$$

#### **Derivation 2, Calculus**
Write $E(x) = \|Ax - b\|^2 = (Ax - b)^\top(Ax - b)$. Expand:

$$
E(x) = x^\top A^\top A x - 2\,b^\top A x + b^\top b.
$$

The gradient (vector of partial derivatives) of each term, using $\nabla(x^\top M x) = 2Mx$ for symmetric $M$ and $\nabla(c^\top x) = c$:

$$
\nabla E(x) = 2A^\top A x - 2A^\top b = 2A^\top(Ax - b).
$$

Set it to zero: $A^\top A\hat{x} = A^\top b$. Same equation. And since $A^\top A$ is positive definite (independent columns), $E$ is a bowl with exactly one minimum ([[Symmetric Matrices and Positive Definiteness]]). *In plain English: the gradient $2A^\top(\text{prediction} - \text{data})$ is exactly what gradient descent follows when it trains a linear model with squared loss.*

For the line fit, written out:

$$
A^\top A = \begin{bmatrix} m & \sum t_i \\ \sum t_i & \sum t_i^2 \end{bmatrix},
\qquad
A^\top b = \begin{bmatrix} \sum b_i \\ \sum t_i b_i \end{bmatrix}.
$$

#### **Fitting Other Curves**
Any model that is a linear combination of fixed functions works the same way. For a parabola $b \approx C + Dt + Et^2$, the rows of $A$ are $(1, t_i, t_i^2)$. For $b \approx C + D\sin t$, the rows are $(1, \sin t_i)$. Only the columns of $A$ change.

#### **How to Solve It in Practice**
- **Normal equations + Cholesky:** form $A^\top A$ ($n\times n$) and solve. Fast. But the condition number of $A^\top A$ is the square of that of $A$, so you can lose twice as many digits ([[Conditioning and Numerical Stability]]).
- **QR:** factor $A = QR$; then $\hat{x}$ solves $R\hat{x} = Q^\top b$ ([[Gram-Schmidt and QR Factorization]]). The default in good libraries.
- **SVD:** handles rank-deficient $A$ and gives the minimum-norm solution $\hat x = A^+b$ ([[Singular Value Decomposition]]).
- In NumPy, `np.linalg.lstsq(A, b)` uses the SVD.

## ***How We Got Here***
---
*Least squares was invented to predict where planets and comets would be.*

| Year | Step | Source |
|---|---|---|
| 1805 | Legendre publishes the method of least squares for comet orbits | [Grcar, 2011](https://arxiv.org/abs/0907.2397v3) |
| 1809 | Gauss publishes his version, with the elimination notation later named after him | [Grcar](https://arxiv.org/abs/0907.2397v3) |
| 1965 | Golub shows how to solve least squares stably with Householder QR, avoiding $A^\top A$ | Golub, *Numerische Mathematik* 7, 1965 |

## ***Worked Examples***
---
*Example 1 is the problem from the top of the note. Do Example 2 entirely by hand.*

#### **Example 1 Three Points**
$t = (0, 1, 2)$, $b = (6, 0, 0)$. Then $m = 3$, $\sum t = 3$, $\sum t^2 = 5$, $\sum b = 6$, $\sum tb = 0$:

$$
\begin{bmatrix} 3 & 3 \\ 3 & 5 \end{bmatrix}\begin{bmatrix} \hat C \\ \hat D\end{bmatrix} = \begin{bmatrix} 6 \\ 0 \end{bmatrix}
\quad\Rightarrow\quad \hat C = 5,\ \hat D = -3.
$$

Best line: $b = 5 - 3t$. Predictions at $t = 0, 1, 2$: $5, 2, -1$. Errors $e = b - p = (1, -2, 1)$, sum of squares $1 + 4 + 1 = 6$. This is the projection from [[Orthogonal Projections#Example 3 Projection onto a Plane|the previous note]].

Two properties to check, both from $A^\top e = 0$:
- First row of $A^\top$ is all 1s: the errors sum to zero, $1 - 2 + 1 = 0$. ✓
- Second row is $t$: errors are uncorrelated with $t$, $0\cdot1 + 1\cdot(-2) + 2\cdot 1 = 0$. ✓

#### **Example 2 Four Points**
Data $(1, 1), (2, 2), (3, 2), (4, 4)$. Sums: $m = 4$, $\sum t = 10$, $\sum t^2 = 1 + 4 + 9 + 16 = 30$, $\sum b = 9$, $\sum tb = 1 + 4 + 6 + 16 = 27$.

$$
\begin{bmatrix} 4 & 10 \\ 10 & 30 \end{bmatrix}\begin{bmatrix} \hat C \\ \hat D \end{bmatrix} = \begin{bmatrix} 9 \\ 27 \end{bmatrix}.
$$

Eliminate: Row 2 $- 2.5$Row 1 gives $5\hat D = 27 - 22.5 = 4.5$, so $\hat D = 0.9$. Then $4\hat C = 9 - 9 = 0$, so $\hat C = 0$. Best line: $b = 0.9t$.

Errors $b_i - 0.9t_i = (0.1, 0.2, -0.7, 0.4)$. Sum $= 0$ ✓. Sum of squares $= 0.01 + 0.04 + 0.49 + 0.16 = 0.70$. Try any other line, for example $b = t - 0.5$: errors $(0.5, 0.5, -0.5, 0.5)$, sum of squares $1.0$. Worse, as it must be.

#### **Example 3 A Parabola Through Three Points Exactly**
Fit $b = C + Dt + Et^2$ to the same three points as Example 1. Now $A$ is $3 \times 3$:

$$
A = \begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 1 \\ 1 & 2 & 4 \end{bmatrix}.
$$

It is square and invertible, so the fit is exact: solve $Ax = (6, 0, 0)$. $C = 6$; $6 + D + E = 0$; $6 + 2D + 4E = 0$. From the second $D = -6 - E$; substitute: $6 - 12 - 2E + 4E = 0 \Rightarrow E = 3$, $D = -9$. So $b = 6 - 9t + 3t^2$, with zero error. With as many parameters as points, least squares interpolates; with more, it overfits. Fewer parameters than points is the usual and useful case.

## ***Common Mistakes***
---
*The normal equations look simple but invite a few errors.*

- **Minimizing the wrong error.** Least squares minimizes vertical errors in $b$, not perpendicular distance to the line. (Perpendicular distance is total least squares, solved with the SVD.)
- **Forgetting the column of 1s.** Without it the line is forced through the origin.
- **Thinking "linear" means the curve is a line.** It means linear in the unknown coefficients. A parabola fit is a linear least squares problem.
- **Inverting $A^\top A$ in code.** Use `lstsq` or a QR solve.

## ***Exercises***
---
*Answers are folded.*

1. Fit $b = C + Dt$ to $(-1, 1), (0, 1), (1, 3)$.
2. Fit $b = Dt$ (no intercept) to $(1, 2), (2, 3), (3, 7)$.
3. Show that with the column of 1s in $A$, the least squares errors always sum to zero.
4. Write $A$ for fitting $b \approx C + De^{t}$ to points at $t = 0, 1, 2$.

> [!NOTE]- Answers
> 1. $m = 3$, $\sum t = 0$, $\sum t^2 = 2$, $\sum b = 5$, $\sum tb = -1 + 0 + 3 = 2$. So $3C = 5$, $2D = 2$: $b = \tfrac53 + t$.
> 2. One column $a = (1, 2, 3)$: $\hat D = \frac{a^\top b}{a^\top a} = \frac{2 + 6 + 21}{14} = \frac{29}{14} \approx 2.07$.
> 3. The first row of $A^\top e = 0$ is $(1, 1, \dots, 1)\cdot e = \sum e_i = 0$.
> 4. Rows $(1, e^0), (1, e^1), (1, e^2)$, that is $\begin{bmatrix} 1 & 1 \\ 1 & 2.718 \\ 1 & 7.389\end{bmatrix}$.

## ***Resources***
---
*Boyd and Vandenberghe devote a third of their book to least squares in applications.*

- [Introduction to Applied Linear Algebra](https://web.stanford.edu/~boyd/vmls/): chapters 12 to 14, least squares, data fitting and classification.
- [MIT 18.06SC, Lecture 16: Projection matrices and least squares](https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011).
- [Gilbert Strang, Lecture Notes for Linear Algebra (2021)](https://math.mit.edu/~gs/LectureNotes/): Part 4, "Least squares approximations".
- [Trefethen and Bau, Numerical Linear Algebra](https://people.maths.ox.ac.uk/trefethen/text.html): lectures 11 and 18 to 19 on least squares and its conditioning.

## ***Related Notes***
---
*Least squares is the bridge from linear algebra to statistics and machine learning.*

- [[Orthogonal Projections]] — Previous note.
- [[Gram-Schmidt and QR Factorization]] — Next note. The stable way to solve it.
- [[Optimizers]] — Gradient descent on squared loss follows $2A^\top(Ax - b)$.
- [[Singular Value Decomposition]] — Least squares for rank-deficient $A$.
- [[Krylov Solvers on GPUs]] — Iterative solvers for huge least squares and linear systems.
