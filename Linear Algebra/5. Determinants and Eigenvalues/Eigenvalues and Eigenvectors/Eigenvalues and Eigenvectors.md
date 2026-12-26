---
tags:
  - linear-algebra
  - determinants-and-eigenvalues
  - eigenvalues
  - eigenvectors
  - characteristic-polynomial
status: complete
sources:
  - https://math.mit.edu/~gs/LectureNotes/
  - https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011
  - https://www.3blue1brown.com/topics/linear-algebra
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
    - [[#Definition|Definition]]
    - [[#Finding Eigenvalues, the Characteristic Polynomial|Finding Eigenvalues, the Characteristic Polynomial]]
    - [[#Finding Eigenvectors|Finding Eigenvectors]]
    - [[#Trace and Determinant|Trace and Determinant]]
    - [[#Eigenvalues You Can Read Off|Eigenvalues You Can Read Off]]
    - [[#Distinct Eigenvalues Give Independent Eigenvectors|Distinct Eigenvalues Give Independent Eigenvectors]]
    - [[#When Things Go Wrong, Complex and Repeated Eigenvalues|When Things Go Wrong, Complex and Repeated Eigenvalues]]
    - [[#How Computers Find Eigenvalues|How Computers Find Eigenvalues]]
- [[#Worked Examples|Worked Examples]]
- [[#Common Mistakes|Common Mistakes]]
- [[#Exercises|Exercises]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Most vectors change direction when a matrix acts on them. Eigenvectors are the special directions that do not: $A$ only stretches them, by a factor $\lambda$ called the eigenvalue. Knowing these directions and factors tells you what $A$ does when applied over and over.*

- **Definition:** $Ax = \lambda x$ with $x \neq 0$.
- **Find $\lambda$:** solve $\det(A - \lambda I) = 0$, a polynomial of degree $n$ (the characteristic polynomial).
- **Find $x$:** for each $\lambda$, solve $(A - \lambda I)x = 0$, a null space.
- **Checks:** sum of eigenvalues $=$ trace (sum of the diagonal); product $=$ determinant.
- **Read-offs:** triangular matrices have their eigenvalues on the diagonal. $A^k$ has eigenvalues $\lambda^k$, same eigenvectors.
- **Distinct eigenvalues** give independent eigenvectors. Rotations have complex eigenvalues. Some matrices have too few eigenvectors.
- **Prerequisites:** [[Determinants]], [[Rank and the Four Fundamental Subspaces]]. **Next:** [[Diagonalization and Matrix Powers]].

## ***The Problem***
---
*A matrix applied once is easy to compute. Applied a hundred times, or continuously over time, it is hard to predict, unless you know the directions it simply stretches.*

Each year, 20% of city dwellers move to the suburbs and 30% of suburbanites move to the city. Write the populations as $u = (\text{city}, \text{suburbs})$; next year's is $Au$ with $A = \begin{bmatrix} 0.8 & 0.3 \\ 0.2 & 0.7\end{bmatrix}$. What happens after 50 years? Computing $A^{50}u$ by brute force works, but it does not explain anything. Eigenvalues will show in one line that the populations settle at a 60/40 split, and how fast ([[#Example 3 A Markov Matrix|Example 3]]). The same idea gives the stability of a control system, the vibration modes of a bridge, the importance scores of web pages, and the principal components of data.

## ***Intuition***
---
*Watch every arrow in the plane as $A$ acts. Most arrows get knocked off their line through the origin. A few stay on their own line, only getting longer, shorter or flipped. Those lines are the eigenvector directions, and the stretch factor along each is the eigenvalue ([3Blue1Brown, Eigenvectors and eigenvalues](https://www.3blue1brown.com/topics/linear-algebra)).*

- $\lambda > 1$: stretched. $0 < \lambda < 1$: shrunk. $\lambda < 0$: flipped. $\lambda = 0$: crushed to zero (so the eigenvectors with $\lambda = 0$ are the null space).
- Along an eigenvector, applying $A$ $k$ times is just multiplying by $\lambda^k$. Directions with $|\lambda| > 1$ grow, directions with $|\lambda| < 1$ die out.

## ***Derivations***
---
*The algebra reduces eigenvalues to a determinant and eigenvectors to a null space. Both are tools from earlier notes.*

#### **Definition**
For a square $n \times n$ matrix $A$, a number $\lambda$ is an **eigenvalue** and a nonzero vector $x$ is a corresponding **eigenvector** if

$$
Ax = \lambda x.
$$

$x = 0$ is excluded because $A0 = \lambda 0$ for every $\lambda$, which says nothing. Any nonzero multiple of an eigenvector is also an eigenvector for the same $\lambda$, and all the eigenvectors for one $\lambda$ (plus $0$) form a subspace, the **eigenspace**.

#### **Finding Eigenvalues, the Characteristic Polynomial**
Rewrite $Ax = \lambda x$ as $Ax - \lambda Ix = 0$:

$$
(A - \lambda I)\,x = 0.
$$

We need a nonzero $x$ in the null space of $A - \lambda I$. That happens exactly when $A - \lambda I$ is singular, which happens exactly when its determinant is zero:

$$
\boxed{\det(A - \lambda I) = 0.}
$$

Expanding the determinant gives a polynomial of degree $n$ in $\lambda$, the **characteristic polynomial**. Its $n$ roots (counted with multiplicity, possibly complex) are the eigenvalues. For $2 \times 2$:

$$
\det\begin{bmatrix} a - \lambda & b \\ c & d - \lambda \end{bmatrix} = (a - \lambda)(d - \lambda) - bc = \lambda^2 - (a + d)\lambda + (ad - bc).
$$

#### **Finding Eigenvectors**
For each eigenvalue $\lambda_i$, solve $(A - \lambda_i I)x = 0$ by elimination; the special solutions are a basis of the eigenspace ([[Rank and the Four Fundamental Subspaces#Reading the Null Space from RREF|null space recipe]]). By construction $A - \lambda_i I$ is singular, so there is always at least one free variable. If elimination finds none, you made an arithmetic error in $\lambda_i$.

#### **Trace and Determinant**
For $2\times 2$ the characteristic polynomial is $\lambda^2 - (a + d)\lambda + (ad - bc)$. A monic quadratic with roots $\lambda_1, \lambda_2$ is $(\lambda - \lambda_1)(\lambda - \lambda_2) = \lambda^2 - (\lambda_1 + \lambda_2)\lambda + \lambda_1\lambda_2$. Comparing coefficients:

$$
\lambda_1 + \lambda_2 = a + d = \operatorname{tr}A, \qquad \lambda_1\lambda_2 = ad - bc = \det A.
$$

The same holds for $n\times n$: the sum of all eigenvalues is the trace, the product is the determinant. (Product: set $\lambda = 0$ in $\det(A - \lambda I) = \prod(\lambda_i - \lambda)$. Sum: the coefficient of $\lambda^{n-1}$ comes only from the product of the diagonal entries.) These are the quickest checks on any eigenvalue computation. Corollary: $A$ is singular $\iff$ $\det A = 0 \iff$ $0$ is an eigenvalue.

#### **Eigenvalues You Can Read Off**
- **Triangular $A$:** $A - \lambda I$ is triangular, its determinant is $\prod(a_{ii} - \lambda)$, so the eigenvalues are the diagonal entries.
- **Powers:** if $Ax = \lambda x$ then $A^2x = A(\lambda x) = \lambda Ax = \lambda^2 x$, and in general $A^kx = \lambda^kx$.
- **Inverse:** if $A$ is invertible, $x = A^{-1}Ax = \lambda A^{-1}x$, so $A^{-1}x = \frac{1}{\lambda}x$.
- **Shift:** $(A + cI)x = (\lambda + c)x$. Same eigenvectors, eigenvalues shifted by $c$.
- **Projection $P$:** $P^2 = P$ forces $\lambda^2 = \lambda$, so $\lambda \in \{0, 1\}$.
- **Similar matrices** share eigenvalues ([[Change of Basis#Similar Matrices|proof]]).

Caution: eigenvalues of $A + B$ and $AB$ are **not** in general sums or products of eigenvalues of $A$ and $B$ (unless $A$ and $B$ share eigenvectors).

#### **Distinct Eigenvalues Give Independent Eigenvectors**
**Claim:** if $\lambda_1 \ne \lambda_2$, their eigenvectors $x_1, x_2$ are independent. **Proof:** suppose $c_1x_1 + c_2x_2 = 0$. Apply $A$: $c_1\lambda_1x_1 + c_2\lambda_2x_2 = 0$. Subtract $\lambda_2$ times the first equation: $c_1(\lambda_1 - \lambda_2)x_1 = 0$. Since $\lambda_1 \ne \lambda_2$ and $x_1 \ne 0$, $c_1 = 0$; then $c_2x_2 = 0$ gives $c_2 = 0$. The same argument, repeated, works for any number of distinct eigenvalues. So **$n$ distinct eigenvalues give a basis of eigenvectors**, which is the setting of the next note.

#### **When Things Go Wrong, Complex and Repeated Eigenvalues**
- **Complex eigenvalues.** Rotation by $90°$, $\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$, has $\lambda^2 + 1 = 0$, so $\lambda = \pm i$. No real direction stays on its own line, which matches the picture: a rotation moves every line. Complex eigenvalues of real matrices come in conjugate pairs $a \pm bi$ and signal rotation; $|\lambda|$ still gives the growth rate.
- **Repeated eigenvalues, too few eigenvectors.** The shear $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ has $\lambda = 1, 1$. But $A - I = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ has a one-dimensional null space, spanned by $(1, 0)$. Only one eigenvector direction for a double eigenvalue. Such matrices are called **defective** and cannot be diagonalized.
- **Repeated eigenvalue, enough eigenvectors.** $I$ has $\lambda = 1, 1$ and every vector is an eigenvector. Repetition alone is not a problem.

#### **How Computers Find Eigenvalues**
Never by finding roots of the characteristic polynomial: those roots are extremely sensitive to rounding in the coefficients. Instead:
- **Power iteration:** repeat $x \leftarrow Ax/\|Ax\|$. The component along the eigenvector with the largest $|\lambda|$ grows fastest, so $x$ converges to it, at a rate set by $|\lambda_2/\lambda_1|$. This is the core of PageRank.
- **The QR algorithm:** repeatedly factor $A_k = Q_kR_k$ and set $A_{k+1} = R_kQ_k = Q_k^\top A_kQ_k$ (similar, so same eigenvalues). With shifts and a preliminary reduction to Hessenberg form, it converges to a triangular matrix with the eigenvalues on the diagonal. It is what LAPACK and `numpy.linalg.eig` use ([[Dense QR and Eigensolvers on GPUs]]).

## ***Worked Examples***
---
*Always check the answer with trace and determinant, and by multiplying $Ax$.*

#### **Example 1 A Symmetric 2 by 2**
$A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$. Characteristic polynomial: $\lambda^2 - 4\lambda + 3 = (\lambda - 1)(\lambda - 3)$. Eigenvalues $3$ and $1$.
- $\lambda = 3$: $A - 3I = \begin{bmatrix} -1 & 1 \\ 1 & -1 \end{bmatrix}$, null space spanned by $(1, 1)$.
- $\lambda = 1$: $A - I = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$, null space spanned by $(1, -1)$.

Checks: $3 + 1 = 4 = \operatorname{tr}A$, $3\cdot1 = 3 = \det A$, $A(1, 1) = (3, 3)$, $A(1, -1) = (1, -1)$. ✓ The eigenvectors are perpendicular, a property of symmetric matrices ([[Symmetric Matrices and Positive Definiteness]]).

#### **Example 2 A Non-Symmetric 2 by 2**
$A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$. Trace 7, determinant $12 - 2 = 10$. Characteristic polynomial $\lambda^2 - 7\lambda + 10 = (\lambda - 5)(\lambda - 2)$.
- $\lambda = 5$: $A - 5I = \begin{bmatrix} -1 & 1 \\ 2 & -2 \end{bmatrix}$, eigenvector $(1, 1)$. Check: $A(1,1) = (5, 5)$. ✓
- $\lambda = 2$: $A - 2I = \begin{bmatrix} 2 & 1 \\ 2 & 1 \end{bmatrix}$, eigenvector $(1, -2)$. Check: $A(1, -2) = (4 - 2,\ 2 - 6) = (2, -4)$. ✓

These eigenvectors are not perpendicular: $(1,1)\cdot(1,-2) = -1$.

#### **Example 3 A Markov Matrix**
$A = \begin{bmatrix} 0.8 & 0.3 \\ 0.2 & 0.7 \end{bmatrix}$ from the city/suburbs problem. Columns sum to 1 (nobody disappears). Trace $1.5$, determinant $0.56 - 0.06 = 0.5$. Characteristic polynomial $\lambda^2 - 1.5\lambda + 0.5 = (\lambda - 1)(\lambda - 0.5)$.
- $\lambda = 1$: $A - I = \begin{bmatrix} -0.2 & 0.3 \\ 0.2 & -0.3 \end{bmatrix}$, eigenvector $(3, 2)$, or scaled to sum to 1, $(0.6, 0.4)$. This is the **steady state**: $A(0.6, 0.4) = (0.48 + 0.12,\ 0.12 + 0.28) = (0.6, 0.4)$. ✓
- $\lambda = 0.5$: $A - 0.5I = \begin{bmatrix} 0.3 & 0.3 \\ 0.2 & 0.2 \end{bmatrix}$, eigenvector $(1, -1)$.

Every column-sums-to-1 matrix has $\lambda = 1$, because $A^\top(1,1) = (1,1)$ and $A$, $A^\top$ have the same eigenvalues. The second eigenvalue $0.5$ says any deviation from the steady state halves every year. The full solution is in [[Diagonalization and Matrix Powers]].

#### **Example 4 A Triangular 3 by 3**
$A = \begin{bmatrix} 2 & 1 & 0 \\ 0 & 3 & 1 \\ 0 & 0 & 5 \end{bmatrix}$. Eigenvalues $2, 3, 5$ (the diagonal). Check: trace $10 = 2 + 3 + 5$. For $\lambda = 3$: $A - 3I = \begin{bmatrix} -1 & 1 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 2\end{bmatrix}$; the second and third rows force $x_3 = 0$, the first gives $x_1 = x_2$, so $x = (1, 1, 0)$. Check $A(1,1,0) = (3, 3, 0)$. ✓

## ***Common Mistakes***
---
*Eigenvalue errors are easy to catch with the trace and determinant checks; use them every time.*

- **Allowing $x = 0$.** Eigenvectors are nonzero by definition.
- **Row reducing $A$ first.** Elimination changes eigenvalues. $\begin{bmatrix} 2 & 1 \\ 1 & 2\end{bmatrix}$ reduces to $\begin{bmatrix} 2 & 1 \\ 0 & 1.5 \end{bmatrix}$ with eigenvalues $2, 1.5$, not $3, 1$.
- **Writing $\det(A) - \lambda$.** It is $\det(A - \lambda I)$: subtract $\lambda$ from every diagonal entry, then take the determinant.
- **Assuming every matrix has real eigenvalues or a full set of eigenvectors.** Rotations and shears are the counterexamples.

## ***Exercises***
---
*Answers are folded.*

1. Find the eigenvalues and eigenvectors of $\begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$.
2. Find the eigenvalues of $\begin{bmatrix} 0 & 1 \\ -2 & 3 \end{bmatrix}$ and check with trace and determinant.
3. If $A$ has eigenvalues $2$ and $-1$, what are the eigenvalues of $A^3$, $A^{-1}$ and $A + 4I$?
4. Find the eigenvalues of $\begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta\end{bmatrix}$.

> [!NOTE]- Answers
> 1. $\lambda^2 - 2\lambda - 3 = 0$: $\lambda = 3$ with $(1, 1)$, $\lambda = -1$ with $(1, -1)$.
> 2. $\lambda^2 - 3\lambda + 2 = 0$: $\lambda = 1, 2$. Trace $3 = 1 + 2$, determinant $0 + 2 = 2 = 1\cdot 2$.
> 3. $A^3$: $8, -1$. $A^{-1}$: $\tfrac12, -1$. $A + 4I$: $6, 3$.
> 4. $\lambda^2 - 2\cos\theta\,\lambda + 1 = 0$, so $\lambda = \cos\theta \pm i\sin\theta = e^{\pm i\theta}$. Both have $|\lambda| = 1$: rotation neither grows nor shrinks.

## ***Resources***
---
*Watch 3Blue1Brown first for the picture; Strang lecture 21 for the algebra.*

- [3Blue1Brown, Linear Algebra](https://www.3blue1brown.com/topics/linear-algebra): lesson "Eigenvectors and eigenvalues" and the "quick trick" lesson on using the trace and determinant.
- [MIT 18.06SC, Lecture 21: Eigenvalues and eigenvectors](https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011).
- [Gilbert Strang, Lecture Notes for Linear Algebra (2021)](https://math.mit.edu/~gs/LectureNotes/): Part 6, "Eigenvalues and Eigenvectors".
- [Interactive Linear Algebra, chapter 5](https://textbooks.math.gatech.edu/ila/): eigenvalues, the characteristic polynomial and complex eigenvalues, with pictures.
- [Sheldon Axler, Linear Algebra Done Right, chapter 5](https://linear.axler.net/): eigenvalues proved to exist without determinants.

## ***Related Notes***
---
*Eigenvalues come back in every note that follows.*

- [[Determinants]] — Previous note.
- [[Diagonalization and Matrix Powers]] — Next note. Using eigenvectors as a basis.
- [[Symmetric Matrices and Positive Definiteness]] — Real eigenvalues and perpendicular eigenvectors.
- [[Singular Value Decomposition]] — Eigenvalues of $A^\top A$ give singular values.
- [[Dense QR and Eigensolvers on GPUs]] — The QR algorithm on GPUs.
- [[Batched Eigenvalue and SVD Solvers on GPUs]] — Many small eigenproblems at once.
