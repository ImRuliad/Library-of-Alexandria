---
tags:
  - linear-algebra
  - orthogonality
  - projections
  - orthogonal-complement
status: complete
sources:
  - https://math.mit.edu/~gs/LectureNotes/
  - https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011
  - https://textbooks.math.gatech.edu/ila/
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
    - [[#Orthogonal Subspaces and Complements|Orthogonal Subspaces and Complements]]
    - [[#Projection onto a Line|Projection onto a Line]]
    - [[#Projection onto a Subspace|Projection onto a Subspace]]
    - [[#Why AᵀA Is Invertible|Why AᵀA Is Invertible]]
    - [[#Properties of Projection Matrices|Properties of Projection Matrices]]
- [[#Worked Examples|Worked Examples]]
- [[#Common Mistakes|Common Mistakes]]
- [[#Exercises|Exercises]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Projecting $b$ onto a subspace means finding the point in that subspace closest to $b$. The closest point is where the leftover error is perpendicular to the subspace. Writing "perpendicular" as a dot product gives one equation, $A^\top(b - A\hat{x}) = 0$, and everything follows from it.*

- **Line through $a$:** $p = \dfrac{a^\top b}{a^\top a}\,a$, projection matrix $P = \dfrac{aa^\top}{a^\top a}$.
- **Column space of $A$** (independent columns): solve $A^\top A\hat{x} = A^\top b$, then $p = A\hat{x}$, and $P = A(A^\top A)^{-1}A^\top$.
- **Error $e = b - p$** is perpendicular to every vector in the subspace.
- **Projection matrices** satisfy $P^2 = P$ and $P^\top = P$.
- **Every $b$ splits** uniquely as (part in $S$) + (part in $S^\perp$).
- **Prerequisites:** [[Dot Product, Length and Angle]], [[Rank and the Four Fundamental Subspaces]]. **Next:** [[Least Squares]].

## ***The Problem***
---
*Often $Ax = b$ has no solution because $b$ is not in the column space (noisy measurements never line up perfectly). The best we can do is replace $b$ by the closest vector that is in the column space. Finding it is projection.*

Measure a quantity three times and get $b = (6, 0, 0)$ at times $t = 0, 1, 2$. No straight line passes through all three points, so the system for the line has no solution. The best line corresponds to projecting $b$ onto the column space of the system matrix ([[#Example 3 Projection onto a Plane|Example 3]]). Projection also appears in graphics (shadows), signal processing (keeping the components you trust), and in every orthogonalization algorithm.

## ***Intuition***
---
*Stand above a floor and drop a plumb line. Where it hits the floor is the projection. The plumb line is vertical, which is to say perpendicular to every direction in the floor. Any other point on the floor is farther away, by Pythagoras.*

Why perpendicular means closest: let $p$ be the foot of the perpendicular and $q$ any other point of the subspace. Then $b - q = (b - p) + (p - q)$, with $b - p$ perpendicular to the subspace and $p - q$ inside it. So

$$
\|b - q\|^2 = \|b - p\|^2 + \|p - q\|^2 \ge \|b - p\|^2,
$$

with equality only when $q = p$.

## ***Derivations***
---
*Three steps: what perpendicular subspaces are, projection onto a line, projection onto any subspace.*

#### **Orthogonal Subspaces and Complements**
Subspaces $V$ and $W$ are **orthogonal** if every $v \in V$ is perpendicular to every $w \in W$. The **orthogonal complement** of $S \subseteq \mathbb{R}^n$ is

$$
S^\perp = \{\, x : x \cdot s = 0 \text{ for all } s \in S \,\}.
$$

It is a subspace, and $\dim S + \dim S^\perp = n$. From [[Rank and the Four Fundamental Subspaces]]: $N(A) = C(A^\top)^\perp$ and $N(A^\top) = C(A)^\perp$. Every $b \in \mathbb{R}^n$ splits uniquely as $b = p + e$ with $p \in S$ and $e \in S^\perp$. Projection computes $p$.

#### **Projection onto a Line**
Derived in [[Dot Product, Length and Angle#Projecting One Vector onto Another|the dot product note]]: the closest multiple $\hat{c}\,a$ of $a$ to $b$ has $a^\top(b - \hat{c}a) = 0$, so $\hat{c} = \frac{a^\top b}{a^\top a}$ and

$$
p = \frac{a^\top b}{a^\top a}\,a = \underbrace{\frac{aa^\top}{a^\top a}}_{P}\,b.
$$

The second form moves the number $a^\top b$ next to $a$ and regroups: $a(a^\top b) = (aa^\top)b$. $P$ is an $n\times n$ matrix of rank one.

#### **Projection onto a Subspace**
Let $S = C(A)$ where $A$ is $m \times n$ with **independent columns** $a_1, \dots, a_n$. The projection is some combination $p = \hat{x}_1 a_1 + \cdots + \hat{x}_n a_n = A\hat{x}$. The error $e = b - A\hat{x}$ must be perpendicular to every column:

$$
a_1^\top(b - A\hat{x}) = 0,\quad \dots,\quad a_n^\top(b - A\hat{x}) = 0
\quad\Longleftrightarrow\quad
A^\top(b - A\hat{x}) = 0.
$$

Rearranging gives the **normal equations**:

$$
\boxed{A^\top A\,\hat{x} = A^\top b.}
$$

Then

$$
\hat{x} = (A^\top A)^{-1}A^\top b, \qquad p = A(A^\top A)^{-1}A^\top b, \qquad P = A(A^\top A)^{-1}A^\top.
$$

*In plain English: $A^\top$ measures how much $b$ points along each column, $(A^\top A)^{-1}$ corrects for the columns not being perpendicular to each other, and $A$ rebuilds the vector.* For one column $a$, $A^\top A = a^\top a$ is a number and this reduces to the line formula.

Note that $e = b - A\hat{x}$ satisfies $A^\top e = 0$, so $e \in N(A^\top)$, the left null space. Projection splits $b$ into its column-space part and its left-null-space part.

#### **Why AᵀA Is Invertible**
$A^\top A$ is $n \times n$. If $A^\top A x = 0$, multiply by $x^\top$:

$$
x^\top A^\top A x = (Ax)^\top(Ax) = \|Ax\|^2 = 0 \;\Rightarrow\; Ax = 0 \;\Rightarrow\; x = 0,
$$

the last step because $A$ has independent columns. So $N(A^\top A) = \{0\}$ and $A^\top A$ is invertible. (If the columns are dependent, $A^\top A$ is singular; then use the [[Singular Value Decomposition|pseudoinverse]] or drop the redundant columns.)

#### **Properties of Projection Matrices**
- **$P^2 = P$:** projecting twice changes nothing, since $p$ is already in $S$. Algebra: $A(A^\top A)^{-1}A^\top A(A^\top A)^{-1}A^\top = A(A^\top A)^{-1}A^\top$.
- **$P^\top = P$:** using $(XYZ)^\top = Z^\top Y^\top X^\top$ and the symmetry of $A^\top A$.
- **$I - P$** projects onto $S^\perp$: $(I - P)b = b - p = e$.
- **Eigenvalues** are only 1 (vectors in $S$) and 0 (vectors in $S^\perp$).

## ***Worked Examples***
---
*Example 3 reappears in the least squares note as a line fit.*

#### **Example 1 Projection onto a Line in 3D**
$a = (1, 2, 2)$, $b = (1, 1, 1)$. $a^\top b = 5$, $a^\top a = 9$.

$$
p = \frac59(1, 2, 2) = \left(\tfrac59, \tfrac{10}{9}, \tfrac{10}{9}\right),
\qquad
e = b - p = \left(\tfrac49, -\tfrac19, -\tfrac19\right).
$$

Check $e \perp a$: $\tfrac49 - \tfrac29 - \tfrac29 = 0$. ✓ The projection matrix:

$$
P = \frac{1}{9}\begin{bmatrix} 1 & 2 & 2 \\ 2 & 4 & 4 \\ 2 & 4 & 4 \end{bmatrix}.
$$

Check $Pb$: $\frac19(1 + 2 + 2,\ 2 + 4 + 4,\ 2 + 4 + 4) = \frac19(5, 10, 10)$. ✓

#### **Example 2 Projecting onto a Coordinate Plane**
$A = \begin{bmatrix} 1 & 0 \\ 0 & 1 \\ 0 & 0 \end{bmatrix}$, so $C(A)$ is the $xy$-plane. $A^\top A = I$, and $P = AA^\top = \begin{bmatrix} 1&0&0\\0&1&0\\0&0&0\end{bmatrix}$. Projecting $(3, 4, 5)$ gives $(3, 4, 0)$: drop the $z$ part. When the columns are perpendicular unit vectors, $A^\top A = I$ and projection is easy; that is the motivation for [[Gram-Schmidt and QR Factorization]].

#### **Example 3 Projection onto a Plane**
$$
A = \begin{bmatrix} 1 & 0 \\ 1 & 1 \\ 1 & 2 \end{bmatrix}, \qquad b = \begin{bmatrix} 6 \\ 0 \\ 0 \end{bmatrix}.
$$

Compute the pieces of the normal equations:

$$
A^\top A = \begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 2\end{bmatrix}\begin{bmatrix} 1 & 0 \\ 1 & 1 \\ 1 & 2 \end{bmatrix} = \begin{bmatrix} 3 & 3 \\ 3 & 5 \end{bmatrix}, \qquad A^\top b = \begin{bmatrix} 6 \\ 0 \end{bmatrix}.
$$

Solve $3\hat{x}_1 + 3\hat{x}_2 = 6$, $3\hat{x}_1 + 5\hat{x}_2 = 0$. Subtract: $2\hat{x}_2 = -6$, so $\hat{x}_2 = -3$ and $\hat{x}_1 = 5$.

$$
p = A\hat{x} = 5\begin{bmatrix} 1 \\ 1 \\ 1\end{bmatrix} - 3\begin{bmatrix} 0 \\ 1 \\ 2\end{bmatrix} = \begin{bmatrix} 5 \\ 2 \\ -1 \end{bmatrix},
\qquad
e = b - p = \begin{bmatrix} 1 \\ -2 \\ 1 \end{bmatrix}.
$$

**Check** $A^\top e = (1 - 2 + 1,\ 0 - 2 + 2) = (0, 0)$. ✓ The error is perpendicular to both columns. Its length is $\|e\| = \sqrt6$; no point of the plane is closer to $b$.

## ***Common Mistakes***
---
*Most mistakes are about which formula applies.*

- **Using $P = AA^\top$ when the columns are not orthonormal.** That only works when $A^\top A = I$. In general include $(A^\top A)^{-1}$.
- **Writing $P = A(A^\top A)^{-1}A^\top = AA^{-1}(A^\top)^{-1}A^\top = I$.** $A$ is rectangular and has no inverse, so the factor cannot be split. (If $A$ were square and invertible, $C(A)$ would be everything and $P = I$ would be correct.)
- **Projecting onto a line that does not pass through the origin.** These formulas are for subspaces. Shift first.

## ***Exercises***
---
*Answers are folded.*

1. Project $b = (2, 3, 4)$ onto the line through $a = (1, 1, 1)$. Give $p$ and $e$.
2. Find $P$ for the line through $(3, 4)$ and check that $P^2 = P$.
3. Project $b = (1, 2, 3)$ onto the plane spanned by $(1, 0, 1)$ and $(0, 1, 1)$.
4. If $P$ projects onto a 3-dimensional subspace of $\mathbb{R}^5$, what are the rank of $P$ and of $I - P$?

> [!NOTE]- Answers
> 1. $a^\top b = 9$, $a^\top a = 3$: $p = (3, 3, 3)$, $e = (-1, 0, 1)$, and $e\cdot a = 0$.
> 2. $P = \frac{1}{25}\begin{bmatrix} 9 & 12 \\ 12 & 16 \end{bmatrix}$. $P^2$ entry (1,1): $\frac{1}{625}(81 + 144) = \frac{225}{625} = \frac{9}{25}$. ✓
> 3. $A^\top A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$, $A^\top b = (4, 5)$. Solve: $\hat{x} = (1, 2)$. $p = (1, 2, 3)$. So $b$ was already in the plane, and $e = 0$.
> 4. Rank 3 and rank 2.

## ***Resources***
---
*Strang lecture 15 is the classic derivation of $A^\top A\hat x = A^\top b$.*

- [MIT 18.06SC, Lecture 14: Orthogonal vectors and subspaces; Lecture 15: Projections onto subspaces](https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011).
- [Gilbert Strang, Lecture Notes for Linear Algebra (2021)](https://math.mit.edu/~gs/LectureNotes/): Part 4, "Projections onto lines and subspaces".
- [Interactive Linear Algebra, chapter 6](https://textbooks.math.gatech.edu/ila/): orthogonal complements and orthogonal projection, with pictures.
- [Introduction to Applied Linear Algebra](https://web.stanford.edu/~boyd/vmls/): chapter 5, orthonormal vectors and the Gram-Schmidt algorithm.

## ***Related Notes***
---
*Projection is the geometric heart of fitting data.*

- [[Change of Basis]] — Previous note.
- [[Least Squares]] — Next note. Projection as best fit.
- [[Gram-Schmidt and QR Factorization]] — When the columns are orthonormal, $P = QQ^\top$.
- [[Rank and the Four Fundamental Subspaces]] — Where the complements come from.
