---
tags:
  - linear-algebra
  - determinants-and-eigenvalues
  - diagonalization
  - matrix-powers
  - markov-chains
  - differential-equations
status: complete
sources:
  - https://math.mit.edu/~gs/LectureNotes/
  - https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011
  - https://textbooks.math.gatech.edu/ila/
  - https://linear.axler.net/
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Intuition|Intuition]]
- [[#Derivations|Derivations]]
    - [[#A = XΛX⁻¹|A = XΛX⁻¹]]
    - [[#Powers of A|Powers of A]]
    - [[#Solving u_k+1 = A u_k|Solving u_k+1 = A u_k]]
    - [[#Differential Equations du dt = Au|Differential Equations du dt = Au]]
    - [[#When Diagonalization Fails|When Diagonalization Fails]]
- [[#Worked Examples|Worked Examples]]
- [[#Common Mistakes|Common Mistakes]]
- [[#Exercises|Exercises]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*If $A$ has $n$ independent eigenvectors, then in the basis of those eigenvectors $A$ is just a diagonal matrix of eigenvalues. Writing $A = X\Lambda X^{-1}$ turns powers, long-run behaviour and differential equations into arithmetic on the eigenvalues.*

- **Diagonalization:** $A = X\Lambda X^{-1}$, with eigenvectors in the columns of $X$ and eigenvalues on the diagonal of $\Lambda$.
- **Powers:** $A^k = X\Lambda^kX^{-1}$, and $\Lambda^k$ just raises each eigenvalue to the $k$-th power.
- **Recipe for $u_k = A^ku_0$:** write $u_0 = c_1x_1 + \cdots + c_nx_n$; then $u_k = c_1\lambda_1^kx_1 + \cdots + c_n\lambda_n^kx_n$.
- **Long run:** the term with the largest $|\lambda|$ dominates. $|\lambda| < 1$ terms die out.
- **Continuous time:** $du/dt = Au$ has $u(t) = \sum c_ie^{\lambda_it}x_i$. Stable when every $\lambda$ has negative real part.
- **Works when** there are $n$ independent eigenvectors (guaranteed if the $n$ eigenvalues are distinct). Fails for defective matrices like $\begin{bmatrix}1&1\\0&1\end{bmatrix}$.
- **Prerequisites:** [[Eigenvalues and Eigenvectors]], [[Change of Basis]]. **Next:** [[Symmetric Matrices and Positive Definiteness]].

## ***The Problem***
---
*Many systems evolve by applying the same linear rule again and again: population models, Markov chains, recurrences like Fibonacci, discretized physics. We want closed-form answers for step $k$ and for the long run.*

Computing $A^{100}$ directly costs 99 matrix products (or about 7 by repeated squaring) and tells you nothing about *why* the result looks the way it does. Diagonalization gives $A^{100}$ for the price of $n$ scalar powers, plus an explanation: which modes grow, which decay, and how fast.

## ***Intuition***
---
*In the eigenvector basis, $A$ acts on each coordinate separately: multiply coordinate $i$ by $\lambda_i$. Nothing mixes. So to apply $A$ $k$ times, translate into eigenvector coordinates, multiply coordinate $i$ by $\lambda_i^k$, and translate back.*

That is the [[Change of Basis]] formula $A_B = B^{-1}AB$ with $B = X$ and $A_B = \Lambda$ diagonal.

## ***Derivations***
---
*One factorization, then four uses of it.*

#### **A = XΛX⁻¹**
Suppose $Ax_i = \lambda_ix_i$ for $i = 1, \dots, n$, with $x_1, \dots, x_n$ independent. Put the eigenvectors in the columns of $X$. By the column picture of [[Matrix Multiplication]],

$$
AX = A\begin{bmatrix} x_1 & \cdots & x_n \end{bmatrix} = \begin{bmatrix} \lambda_1 x_1 & \cdots & \lambda_n x_n \end{bmatrix} = \begin{bmatrix} x_1 & \cdots & x_n \end{bmatrix}\begin{bmatrix} \lambda_1 & & \\ & \ddots & \\ & & \lambda_n\end{bmatrix} = X\Lambda.
$$

(Multiplying $X$ on the right by a diagonal matrix scales its columns.) $X$ is invertible because its columns are independent, so

$$
\boxed{A = X\Lambda X^{-1}} \qquad\text{equivalently}\qquad \Lambda = X^{-1}AX.
$$

#### **Powers of A**
$$
A^2 = (X\Lambda X^{-1})(X\Lambda X^{-1}) = X\Lambda(X^{-1}X)\Lambda X^{-1} = X\Lambda^2X^{-1},
$$

and by induction $A^k = X\Lambda^kX^{-1}$, with $\Lambda^k = \operatorname{diag}(\lambda_1^k, \dots, \lambda_n^k)$. The inner $X^{-1}X$ pairs cancel.

#### **Solving u_k+1 = A u_k**
We want $u_k = A^ku_0$. Three steps:
1. **Expand $u_0$ in eigenvectors:** solve $Xc = u_0$, so $u_0 = c_1x_1 + \cdots + c_nx_n$.
2. **Apply $A^k$ to each piece:** $A^kx_i = \lambda_i^kx_i$.
3. **Add up:**
$$
u_k = c_1\lambda_1^k x_1 + c_2\lambda_2^k x_2 + \cdots + c_n\lambda_n^kx_n.
$$

This is $X\Lambda^kX^{-1}u_0$ read from right to left. **Long-run behaviour** is now visible: if $|\lambda_1| > |\lambda_i|$ for all other $i$, then for large $k$, $u_k \approx c_1\lambda_1^kx_1$. Everything lines up with the dominant eigenvector. If every $|\lambda_i| < 1$, $u_k \to 0$.

#### **Differential Equations du dt = Au**
For the continuous-time system $\frac{du}{dt} = Au$, try $u(t) = e^{\lambda t}x$. Then $\frac{du}{dt} = \lambda e^{\lambda t}x$ and $Au = e^{\lambda t}Ax$, which agree exactly when $Ax = \lambda x$. So each eigenpair gives a solution, and by linearity

$$
u(t) = c_1e^{\lambda_1 t}x_1 + \cdots + c_ne^{\lambda_nt}x_n, \qquad u(0) = c_1x_1 + \cdots + c_nx_n.
$$

Growth is now governed by the **real part** of each $\lambda$: $e^{\lambda t} \to 0$ when $\operatorname{Re}\lambda < 0$. Imaginary parts produce oscillation, since $e^{i\omega t} = \cos\omega t + i\sin\omega t$. In matrix form $u(t) = e^{At}u(0)$ with $e^{At} = Xe^{\Lambda t}X^{-1}$.

| | Discrete $u_{k+1} = Au_k$ | Continuous $du/dt = Au$ |
|---|---|---|
| Mode | $\lambda^k x$ | $e^{\lambda t}x$ |
| Decays when | $\lvert\lambda\rvert < 1$ | $\operatorname{Re}\lambda < 0$ |
| Steady when | $\lambda = 1$ | $\lambda = 0$ |

#### **When Diagonalization Fails**
$A$ is diagonalizable exactly when it has $n$ independent eigenvectors. Guaranteed when the $n$ eigenvalues are distinct ([[Eigenvalues and Eigenvectors#Distinct Eigenvalues Give Independent Eigenvectors|proof]]). With repeated eigenvalues it may or may not work: $I$ is diagonal already; $\begin{bmatrix} 1 & 1 \\ 0 & 1\end{bmatrix}$ has only one eigenvector and is not diagonalizable. For such matrices the best possible form is the **Jordan form**, which has the eigenvalues on the diagonal and some 1s just above; its powers produce terms like $k\lambda^{k-1}$:

$$
\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}^k = \begin{bmatrix} 1 & k \\ 0 & 1 \end{bmatrix}.
$$

Diagonalizability has nothing to do with invertibility. $\begin{bmatrix} 1 & 0 \\ 0 & 0\end{bmatrix}$ is diagonal but singular; $\begin{bmatrix} 1 & 1 \\ 0 & 1\end{bmatrix}$ is invertible but not diagonalizable. And every **symmetric** matrix is diagonalizable, with an orthonormal eigenvector basis ([[Symmetric Matrices and Positive Definiteness]]).

## ***Worked Examples***
---
*Example 2 is a classic: a closed formula for Fibonacci numbers from a $2\times2$ matrix.*

#### **Example 1 The Markov Chain, Solved**
From [[Eigenvalues and Eigenvectors#Example 3 A Markov Matrix|the previous note]]: $A = \begin{bmatrix} 0.8 & 0.3 \\ 0.2 & 0.7\end{bmatrix}$, $\lambda_1 = 1$ with $x_1 = (0.6, 0.4)$, $\lambda_2 = 0.5$ with $x_2 = (1, -1)$.

Start with everyone in the city, $u_0 = (1, 0)$. Expand: $c_1(0.6, 0.4) + c_2(1, -1) = (1, 0)$. Second component: $0.4c_1 - c_2 = 0$. First: $0.6c_1 + c_2 = 1$. Adding: $c_1 = 1$, then $c_2 = 0.4$. So

$$
u_k = \begin{bmatrix} 0.6 \\ 0.4 \end{bmatrix} + 0.4\,(0.5)^k\begin{bmatrix} 1 \\ -1 \end{bmatrix}.
$$

- $k = 1$: $(0.6 + 0.2,\ 0.4 - 0.2) = (0.8, 0.2)$, which matches $Au_0$ = column 1 of $A$. ✓
- $k = 10$: the correction is $0.4 \cdot 0.5^{10} \approx 0.00039$, so $u_{10} \approx (0.6004, 0.3996)$.
- $k \to \infty$: $u_k \to (0.6, 0.4)$, whatever the starting split (only $c_2$ depends on $u_0$, and its term vanishes).

#### **Example 2 Fibonacci Numbers**
$F_0 = 0$, $F_1 = 1$, $F_{k+2} = F_{k+1} + F_k$. Make it first-order with $u_k = (F_{k+1}, F_k)$:

$$
u_{k+1} = \begin{bmatrix} F_{k+2} \\ F_{k+1} \end{bmatrix} = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}\begin{bmatrix} F_{k+1} \\ F_k\end{bmatrix} = Au_k, \qquad u_0 = \begin{bmatrix} 1 \\ 0 \end{bmatrix}.
$$

**Eigenvalues:** $\det(A - \lambda I) = \lambda^2 - \lambda - 1 = 0$, so

$$
\lambda_1 = \frac{1 + \sqrt5}{2} \approx 1.618 \ (\text{the golden ratio } \varphi), \qquad \lambda_2 = \frac{1 - \sqrt5}{2} \approx -0.618.
$$

Check: sum $= 1 = \operatorname{tr}A$, product $= \frac{1 - 5}{4} = -1 = \det A$. ✓

**Eigenvectors:** $(A - \lambda I)x = 0$ has first row $(1 - \lambda)x_1 + x_2 = 0$; the second row is $x_1 - \lambda x_2 = 0$, so $x = (\lambda, 1)$. (Check the first row: $(1 - \lambda)\lambda + 1 = -(\lambda^2 - \lambda - 1) = 0$. ✓)

**Expand $u_0$:** $c_1(\lambda_1, 1) + c_2(\lambda_2, 1) = (1, 0)$. Second component $c_2 = -c_1$; first $c_1(\lambda_1 - \lambda_2) = 1$, with $\lambda_1 - \lambda_2 = \sqrt5$. So $c_1 = 1/\sqrt5$, $c_2 = -1/\sqrt5$.

**Read off $F_k$** (the second component of $u_k$):

$$
F_k = \frac{\lambda_1^k - \lambda_2^k}{\sqrt5} = \frac{1}{\sqrt5}\left[\left(\frac{1 + \sqrt5}{2}\right)^k - \left(\frac{1 - \sqrt5}{2}\right)^k\right].
$$

Since $|\lambda_2| < 1$, its term shrinks to nothing, and $F_k$ is the nearest integer to $\varphi^k/\sqrt5$. Check $k = 10$: $\varphi^{10}/\sqrt5 \approx 55.0036$, and $F_{10} = 55$. ✓ For $k = 100$: $\varphi^{100}/\sqrt5 \approx 3.5422 \times 10^{20}$, and indeed $F_{100} = 354{,}224{,}848{,}179{,}261{,}915{,}075$. Fibonacci numbers grow by a factor of $1.618$ per step, because that is the dominant eigenvalue.

#### **Example 3 A Diagonalization Written Out**
$A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ with $\lambda = 5, 2$ and eigenvectors $(1, 1)$, $(1, -2)$ (from the previous note).

$$
X = \begin{bmatrix} 1 & 1 \\ 1 & -2 \end{bmatrix},\quad \Lambda = \begin{bmatrix} 5 & 0 \\ 0 & 2\end{bmatrix},\quad X^{-1} = \frac{1}{-3}\begin{bmatrix} -2 & -1 \\ -1 & 1 \end{bmatrix} = \frac13\begin{bmatrix} 2 & 1 \\ 1 & -1 \end{bmatrix}.
$$

Check $X\Lambda X^{-1}$: $X\Lambda = \begin{bmatrix} 5 & 2 \\ 5 & -4 \end{bmatrix}$, and $\frac13\begin{bmatrix} 5 & 2 \\ 5 & -4 \end{bmatrix}\begin{bmatrix} 2 & 1 \\ 1 & -1\end{bmatrix} = \frac13\begin{bmatrix} 12 & 3 \\ 6 & 9 \end{bmatrix} = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$. ✓

Then $A^3 = X\Lambda^3X^{-1} = \frac13\begin{bmatrix} 125 & 8 \\ 125 & -16\end{bmatrix}\begin{bmatrix} 2 & 1 \\ 1 & -1\end{bmatrix} = \frac13\begin{bmatrix} 258 & 117 \\ 234 & 141\end{bmatrix} = \begin{bmatrix} 86 & 39 \\ 78 & 47\end{bmatrix}$. (Check trace: $86 + 47 = 133 = 125 + 8$. ✓)

#### **Example 4 A Differential Equation**
$\frac{du}{dt} = Au$ with $A = \begin{bmatrix} -2 & 1 \\ 1 & -2 \end{bmatrix}$ (two connected tanks draining). Eigenvalues: trace $-4$, determinant $3$, so $\lambda^2 + 4\lambda + 3 = 0$, $\lambda = -1, -3$, eigenvectors $(1, 1)$ and $(1, -1)$. From $u(0) = (2, 0) = 1\cdot(1,1) + 1\cdot(1,-1)$:

$$
u(t) = e^{-t}\begin{bmatrix} 1 \\ 1 \end{bmatrix} + e^{-3t}\begin{bmatrix} 1 \\ -1 \end{bmatrix}.
$$

Both eigenvalues are negative, so $u \to 0$. The difference between the tanks (the $(1,-1)$ mode) disappears three times faster than the total (the $(1,1)$ mode).

## ***Common Mistakes***
---
*Order of the factors and the matching of columns are the usual errors.*

- **Writing $A = X^{-1}\Lambda X$.** With eigenvectors in the columns of $X$, it is $X\Lambda X^{-1}$.
- **Mismatching columns.** The $i$-th column of $X$ must go with the $i$-th diagonal entry of $\Lambda$.
- **Thinking repeated eigenvalues mean "not diagonalizable".** Count the eigenvectors, not the eigenvalues.
- **Using the discrete stability test for differential equations.** For $du/dt = Au$, the test is the real part of $\lambda$, not $|\lambda|$.

## ***Exercises***
---
*Answers are folded.*

1. Diagonalize $A = \begin{bmatrix} 1 & 2 \\ 0 & 3 \end{bmatrix}$ and compute $A^{10}$.
2. A sequence has $G_{k+2} = G_{k+1} + 2G_k$, $G_0 = 0$, $G_1 = 1$. Find a formula for $G_k$.
3. Is $\begin{bmatrix} 2 & 0 \\ 0 & 2 \end{bmatrix}$ diagonalizable? Is $\begin{bmatrix} 2 & 1 \\ 0 & 2 \end{bmatrix}$?
4. For $du/dt = \begin{bmatrix} 0 & 1 \\ -1 & 0\end{bmatrix}u$, find the eigenvalues and describe the motion.

> [!NOTE]- Answers
> 1. $\lambda = 1$ with $(1, 0)$, $\lambda = 3$ with $(1, 1)$. $X = \begin{bmatrix} 1 & 1 \\ 0 & 1\end{bmatrix}$, $X^{-1} = \begin{bmatrix} 1 & -1 \\ 0 & 1\end{bmatrix}$. $A^{10} = \begin{bmatrix} 1 & 3^{10} - 1 \\ 0 & 3^{10}\end{bmatrix} = \begin{bmatrix} 1 & 59048 \\ 0 & 59049 \end{bmatrix}$.
> 2. Matrix $\begin{bmatrix} 1 & 2 \\ 1 & 0\end{bmatrix}$, $\lambda^2 - \lambda - 2 = 0$, $\lambda = 2, -1$. $G_k = \frac{2^k - (-1)^k}{3}$. Check: $G_2 = 1$, $G_3 = 3$, $G_4 = 5$.
> 3. Yes (it is already diagonal). No: $\lambda = 2, 2$ but only the eigenvector $(1, 0)$.
> 4. $\lambda = \pm i$, purely imaginary: solutions are $\cos t$, $\sin t$ combinations. The point circles the origin forever, neither growing nor decaying.

## ***Resources***
---
*Strang lectures 22 and 23 cover exactly this note, including Fibonacci and differential equations.*

- [MIT 18.06SC, Lecture 22: Diagonalization and powers of A; Lecture 23: Differential equations and exp(At)](https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011).
- [Gilbert Strang, Lecture Notes for Linear Algebra (2021)](https://math.mit.edu/~gs/LectureNotes/): Part 6, diagonalization and $du/dt = Au$; Part 12, Markov chains.
- [Interactive Linear Algebra, chapter 5](https://textbooks.math.gatech.edu/ila/): diagonalization, and stochastic matrices with the PageRank example.
- [Sheldon Axler, Linear Algebra Done Right, chapter 8](https://linear.axler.net/): generalized eigenvectors and Jordan form, for matrices that cannot be diagonalized.

## ***Related Notes***
---
*Diagonalization is the change of basis that makes a matrix simple.*

- [[Eigenvalues and Eigenvectors]] — Previous note.
- [[Symmetric Matrices and Positive Definiteness]] — Next note. Diagonalization with an orthogonal $X$.
- [[Change of Basis]] — $\Lambda = X^{-1}AX$ is a change of basis.
- [[Singular Value Decomposition]] — A diagonalization that works for every matrix, even rectangular ones.
