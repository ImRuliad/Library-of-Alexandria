---
tags:
  - linear-algebra
  - orthogonality
  - gram-schmidt
  - qr-factorization
  - orthogonal-matrices
status: complete
sources:
  - https://math.mit.edu/~gs/LectureNotes/
  - https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011
  - https://people.maths.ox.ac.uk/trefethen/text.html
  - https://textbooks.math.gatech.edu/ila/
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Intuition|Intuition]]
- [[#Derivations|Derivations]]
    - [[#Orthonormal Vectors and Orthogonal Matrices|Orthonormal Vectors and Orthogonal Matrices]]
    - [[#Why Orthonormal Bases Make Everything Easy|Why Orthonormal Bases Make Everything Easy]]
    - [[#The Gram-Schmidt Process|The Gram-Schmidt Process]]
    - [[#A = QR|A = QR]]
    - [[#Least Squares with QR|Least Squares with QR]]
    - [[#How Libraries Actually Do It|How Libraries Actually Do It]]
- [[#Worked Examples|Worked Examples]]
- [[#Common Mistakes|Common Mistakes]]
- [[#Exercises|Exercises]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*An orthonormal basis is a basis of perpendicular unit vectors. In such a basis, coordinates are dot products, projections are $QQ^\top$, and inverses are transposes. Gram-Schmidt turns any basis into an orthonormal one by subtracting projections, and recording what it did gives $A = QR$.*

- **Orthonormal:** $q_i \cdot q_j = 0$ for $i \ne j$, and $q_i \cdot q_i = 1$. In matrix form $Q^\top Q = I$.
- **Orthogonal matrix:** square with orthonormal columns, so $Q^{-1} = Q^\top$. It preserves lengths and angles (rotations and reflections).
- **Gram-Schmidt:** $q_1 = a_1/\|a_1\|$; then for each next vector, subtract its projections onto the earlier $q$'s and normalize.
- **$A = QR$:** $Q$ has orthonormal columns, $R$ is upper triangular with $r_{ij} = q_i^\top a_j$.
- **Least squares:** solve $R\hat{x} = Q^\top b$. More accurate than the normal equations.
- **Prerequisites:** [[Orthogonal Projections]], [[Least Squares]]. **Next:** [[Determinants]].

## ***The Problem***
---
*Projection and least squares require $(A^\top A)^{-1}$, which is expensive and numerically fragile. If the columns of $A$ were perpendicular unit vectors, $A^\top A$ would be $I$ and all of that would vanish. So: can we replace any basis by a perpendicular one that spans the same space?*

Yes, and the replacement is not just a convenience. Orthogonal matrices never amplify rounding errors (they preserve lengths), which is why the most reliable algorithms in numerical linear algebra (QR for least squares, the QR algorithm for eigenvalues, the SVD) are built from them.

## ***Intuition***
---
*Take your first vector as the first direction. For the second vector, remove the part of it that points along the first direction; what remains is perpendicular. For the third, remove its parts along both earlier directions. Normalize each leftover to length 1. Each step is the projection formula from the dot product note, used repeatedly.*

## ***Derivations***
---
*We start with what orthonormal matrices buy you, then derive the algorithm and the factorization.*

#### **Orthonormal Vectors and Orthogonal Matrices**
Let $Q = [\,q_1 \cdots q_n\,]$ be $m\times n$. Entry $(i, j)$ of $Q^\top Q$ is $q_i^\top q_j$. So

$$
q_1, \dots, q_n \text{ orthonormal} \iff Q^\top Q = I.
$$

If $Q$ is square, $Q^\top Q = I$ means $Q^\top = Q^{-1}$, and then $QQ^\top = I$ too. Such a $Q$ is called an **orthogonal matrix** (the name is historical; "orthonormal matrix" would be more accurate). Examples: rotations $\begin{bmatrix}\cos\theta & -\sin\theta\\ \sin\theta & \cos\theta\end{bmatrix}$, reflections, permutation matrices.

**Lengths are preserved:** $\|Qx\|^2 = (Qx)^\top(Qx) = x^\top Q^\top Q x = x^\top x = \|x\|^2$. Likewise dot products: $(Qx)\cdot(Qy) = x\cdot y$. So angles are preserved too.

#### **Why Orthonormal Bases Make Everything Easy**
- **Coordinates are dot products.** If $v = c_1q_1 + \cdots + c_nq_n$, dot both sides with $q_i$: every term but one vanishes and $q_i\cdot q_i = 1$, so $c_i = q_i \cdot v$. No system to solve.
- **Projection simplifies.** With $A = Q$, $A^\top A = I$ and the projection onto $C(Q)$ is $P = Q(Q^\top Q)^{-1}Q^\top = QQ^\top$, that is, $p = \sum_i (q_i\cdot b)\,q_i$: add up the projections onto each direction separately.
- **Least squares simplifies.** $Q^\top Q\hat{x} = Q^\top b$ becomes $\hat{x} = Q^\top b$.

#### **The Gram-Schmidt Process**
Input: independent $a_1, \dots, a_n$. Output: orthonormal $q_1, \dots, q_n$ with the same span at every stage, $\operatorname{span}(q_1..q_k) = \operatorname{span}(a_1..a_k)$.

For $k = 1, \dots, n$:

$$
v_k = a_k - \sum_{i=1}^{k-1} (q_i^\top a_k)\,q_i, \qquad q_k = \frac{v_k}{\|v_k\|}.
$$

*In plain English: remove from $a_k$ its shadow on every earlier direction, then rescale to length 1.*

**Why $v_k \perp q_j$ for $j < k$:** dot with $q_j$ and use orthonormality of the earlier $q$'s:

$$
q_j^\top v_k = q_j^\top a_k - \sum_{i<k}(q_i^\top a_k)\,q_j^\top q_i = q_j^\top a_k - q_j^\top a_k = 0.
$$

**Why $v_k \ne 0$:** if $v_k = 0$, then $a_k$ would be a combination of $q_1, \dots, q_{k-1}$, hence of $a_1, \dots, a_{k-1}$, contradicting independence.

#### **A = QR**
Rearrange the Gram-Schmidt formula to express each $a_k$ in terms of the $q$'s:

$$
a_k = (q_1^\top a_k)\,q_1 + \cdots + (q_{k-1}^\top a_k)\,q_{k-1} + \|v_k\|\,q_k.
$$

So $a_k$ only uses $q_1, \dots, q_k$. In matrix form:

$$
\underbrace{\begin{bmatrix} | & & | \\ a_1 & \cdots & a_n \\ | & & | \end{bmatrix}}_{A}
=
\underbrace{\begin{bmatrix} | & & | \\ q_1 & \cdots & q_n \\ | & & | \end{bmatrix}}_{Q}
\underbrace{\begin{bmatrix} r_{11} & r_{12} & \cdots & r_{1n} \\ 0 & r_{22} & \cdots & r_{2n} \\ & & \ddots & \vdots \\ 0 & & & r_{nn}\end{bmatrix}}_{R},
\qquad r_{ij} = q_i^\top a_j\ (i < j),\quad r_{kk} = \|v_k\| > 0.
$$

Since $Q^\top Q = I$, also $R = Q^\top A$. Every matrix with independent columns has this factorization.

#### **Least Squares with QR**
Substitute $A = QR$ into the normal equations:

$$
A^\top A\hat{x} = A^\top b \;\Rightarrow\; R^\top Q^\top Q R\hat{x} = R^\top Q^\top b \;\Rightarrow\; R^\top R\hat{x} = R^\top Q^\top b \;\Rightarrow\; R\hat{x} = Q^\top b,
$$

cancelling the invertible $R^\top$. Then back substitution, since $R$ is triangular. $A^\top A$ is never formed, which avoids squaring the condition number ([[Conditioning and Numerical Stability]]).

#### **How Libraries Actually Do It**
Classical Gram-Schmidt, as written above, loses orthogonality in floating point when the columns are nearly dependent. Two fixes, both covered in Trefethen and Bau's [Numerical Linear Algebra](https://people.maths.ox.ac.uk/trefethen/text.html) (lectures 7 to 10):
- **Modified Gram-Schmidt:** subtract each projection from the *current* $v_k$ one at a time, instead of all from the original $a_k$. Same in exact arithmetic, much better in floating point.
- **Householder reflections:** multiply $A$ by a sequence of reflections $H = I - 2uu^\top$ (with $\|u\| = 1$), each zeroing out a column below the diagonal. The product of reflections is an exactly orthogonal $Q$. This is what LAPACK (`geqrf`) and cuSOLVER use. Cost for $m\times n$: about $2mn^2 - \tfrac23 n^3$ FLOPs.

## ***Worked Examples***
---
*Example 2 is the full process on three vectors. Keep fractions; check orthogonality at the end.*

#### **Example 1 Two Vectors**
$a_1 = (3, 4)$, $a_2 = (1, 2)$.
- $q_1 = (3, 4)/5 = (0.6, 0.8)$.
- $q_1^\top a_2 = 0.6 + 1.6 = 2.2$. $v_2 = (1, 2) - 2.2(0.6, 0.8) = (1 - 1.32,\ 2 - 1.76) = (-0.32, 0.24)$.
- $\|v_2\| = \sqrt{0.1024 + 0.0576} = \sqrt{0.16} = 0.4$. $q_2 = (-0.8, 0.6)$.

Check: $q_1\cdot q_2 = -0.48 + 0.48 = 0$ ✓. So

$$
\begin{bmatrix} 3 & 1 \\ 4 & 2 \end{bmatrix} = \begin{bmatrix} 0.6 & -0.8 \\ 0.8 & 0.6 \end{bmatrix}\begin{bmatrix} 5 & 2.2 \\ 0 & 0.4 \end{bmatrix}.
$$

Check column 2: $2.2(0.6, 0.8) + 0.4(-0.8, 0.6) = (1.32 - 0.32,\ 1.76 + 0.24) = (1, 2)$. ✓

#### **Example 2 Three Vectors in 3D**
$a = (1, 1, 0)$, $b = (1, 0, 1)$, $c = (0, 1, 1)$.

**Step 1.** $\|a\| = \sqrt2$, $q_1 = \frac{1}{\sqrt2}(1, 1, 0)$.

**Step 2.** $q_1^\top b = \frac{1}{\sqrt2}$. Subtract $\frac{1}{\sqrt2}q_1 = \frac12(1,1,0)$:

$$
v_2 = (1, 0, 1) - (\tfrac12, \tfrac12, 0) = (\tfrac12, -\tfrac12, 1), \qquad \|v_2\| = \sqrt{\tfrac14 + \tfrac14 + 1} = \sqrt{\tfrac32}.
$$

$q_2 = v_2/\|v_2\| = \frac{1}{\sqrt6}(1, -1, 2)$.

**Step 3.** $q_1^\top c = \frac{1}{\sqrt2}$, contributing $\frac12(1, 1, 0)$. $q_2^\top c = \frac{1}{\sqrt6}(0 - 1 + 2) = \frac{1}{\sqrt6}$, contributing $\frac16(1, -1, 2)$.

$$
v_3 = (0, 1, 1) - (\tfrac12, \tfrac12, 0) - (\tfrac16, -\tfrac16, \tfrac13) = (-\tfrac23, \tfrac23, \tfrac23), \qquad \|v_3\| = \tfrac{2}{\sqrt3}.
$$

$q_3 = \frac{1}{\sqrt3}(-1, 1, 1)$.

**Check orthogonality:** $q_1\cdot q_2 \propto 1 - 1 + 0 = 0$; $q_1\cdot q_3 \propto -1 + 1 + 0 = 0$; $q_2\cdot q_3 \propto -1 - 1 + 2 = 0$. ✓

**R:**

$$
R = \begin{bmatrix} \sqrt2 & \tfrac{1}{\sqrt2} & \tfrac{1}{\sqrt2} \\ 0 & \sqrt{\tfrac32} & \tfrac{1}{\sqrt6} \\ 0 & 0 & \tfrac{2}{\sqrt3} \end{bmatrix} \approx \begin{bmatrix} 1.414 & 0.707 & 0.707 \\ 0 & 1.225 & 0.408 \\ 0 & 0 & 1.155 \end{bmatrix}.
$$

#### **Example 3 Least Squares by QR**
Redo the line fit from [[Least Squares]]: $A = \begin{bmatrix} 1 & 0 \\ 1 & 1 \\ 1 & 2 \end{bmatrix}$, $b = (6, 0, 0)$.
- $q_1 = \frac{1}{\sqrt3}(1, 1, 1)$, $r_{11} = \sqrt3$.
- $r_{12} = q_1^\top a_2 = \frac{3}{\sqrt3} = \sqrt3$. $v_2 = (0,1,2) - (1, 1, 1) = (-1, 0, 1)$, $r_{22} = \sqrt2$, $q_2 = \frac{1}{\sqrt2}(-1, 0, 1)$.
- $Q^\top b = \left(\frac{6}{\sqrt3},\ \frac{-6}{\sqrt2}\right) = (2\sqrt3,\ -3\sqrt2)$.
- Solve $R\hat{x} = Q^\top b$: $\sqrt2\,\hat D = -3\sqrt2 \Rightarrow \hat D = -3$; $\sqrt3\,\hat C + \sqrt3\,\hat D = 2\sqrt3 \Rightarrow \hat C = 5$.

Same answer as the normal equations, $b = 5 - 3t$. ✓

## ***Common Mistakes***
---
*Gram-Schmidt errors are almost always about which vector you project.*

- **Projecting onto the $a$'s instead of the $q$'s.** The subtraction uses the orthonormal $q_i$ (or the unnormalized $v_i$ with $v_i^\top v_i$ in the denominator), never the original $a_i$.
- **Forgetting to normalize.** Without it, $Q^\top Q$ is diagonal but not $I$.
- **Expecting $QQ^\top = I$ for a tall $Q$.** For $m > n$, $Q^\top Q = I_n$ but $QQ^\top$ is the projection onto $C(Q)$, not the identity.
- **Using classical Gram-Schmidt in production code.** Use a library QR (Householder).

## ***Exercises***
---
*Answers are folded.*

1. Apply Gram-Schmidt to $(1, 0, 1)$ and $(1, 1, 0)$.
2. Show that a product of two orthogonal matrices is orthogonal.
3. Find the QR factorization of $\begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$ (hint: the columns are already orthogonal).
4. If $Q$ is orthogonal, what are the possible values of $\det Q$?

> [!NOTE]- Answers
> 1. $q_1 = \frac{1}{\sqrt2}(1,0,1)$. $q_1^\top a_2 = \frac{1}{\sqrt2}$, $v_2 = (1,1,0) - \frac12(1,0,1) = (\frac12, 1, -\frac12)$, $\|v_2\| = \sqrt{\frac32}$, $q_2 = \frac{1}{\sqrt6}(1, 2, -1)$.
> 2. $(Q_1Q_2)^\top(Q_1Q_2) = Q_2^\top Q_1^\top Q_1 Q_2 = Q_2^\top Q_2 = I$.
> 3. $Q = \frac{1}{\sqrt2}\begin{bmatrix} 1 & 1 \\ 1 & -1\end{bmatrix}$, $R = \begin{bmatrix} \sqrt2 & 0 \\ 0 & \sqrt2 \end{bmatrix}$.
> 4. $\det(Q^\top Q) = (\det Q)^2 = 1$, so $\det Q = \pm1$ (rotations $+1$, reflections $-1$).

## ***Resources***
---
*Strang lecture 17 for the algebra; Trefethen and Bau for the numerically sound versions.*

- [MIT 18.06SC, Lecture 17: Orthogonal matrices and Gram-Schmidt](https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011).
- [Gilbert Strang, Lecture Notes for Linear Algebra (2021)](https://math.mit.edu/~gs/LectureNotes/): Part 4, "Orthogonal matrices and Gram-Schmidt".
- [Trefethen and Bau, Numerical Linear Algebra](https://people.maths.ox.ac.uk/trefethen/text.html): lectures 7 to 11 on QR, Gram-Schmidt, Householder and least squares.
- [Interactive Linear Algebra, chapter 6](https://textbooks.math.gatech.edu/ila/): orthogonal sets and orthogonal projection, with pictures.

## ***Related Notes***
---
*Orthogonal matrices are the stable building blocks of numerical linear algebra.*

- [[Least Squares]] — Previous note.
- [[Determinants]] — Next note.
- [[Symmetric Matrices and Positive Definiteness]] — Every symmetric matrix has an orthonormal eigenvector basis.
- [[Singular Value Decomposition]] — $A = U\Sigma V^\top$ with two orthogonal matrices.
- [[Dense QR and Eigensolvers on GPUs]] — Householder QR on GPUs.
- [[Random Hadamard Transforms in Low-Precision Training Kernels]] — An orthogonal transform applied before quantization.
