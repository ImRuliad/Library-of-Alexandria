---
tags:
  - linear-algebra
  - vector-spaces
  - subspaces
  - column-space
  - null-space
status: complete
sources:
  - https://math.mit.edu/~gs/LectureNotes/
  - https://linear.axler.net/
  - https://hefferon.net/linearalgebra/
  - https://textbooks.math.gatech.edu/ila/
  - https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Intuition|Intuition]]
- [[#Definitions|Definitions]]
    - [[#Vector Space|Vector Space]]
    - [[#Subspace|Subspace]]
- [[#Examples and Non-Examples|Examples and Non-Examples]]
- [[#The Two Subspaces Every Matrix Has|The Two Subspaces Every Matrix Has]]
    - [[#Column Space|Column Space]]
    - [[#Null Space|Null Space]]
- [[#Worked Examples|Worked Examples]]
- [[#Common Mistakes|Common Mistakes]]
- [[#Exercises|Exercises]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A vector space is any collection of objects you can add and scale without leaving the collection. A subspace is a vector space sitting inside a bigger one: in $\mathbb{R}^3$, that means the origin, a line through the origin, a plane through the origin, or everything. Every matrix comes with two subspaces that answer the two basic questions about $Ax = b$.*

- **Vector space:** a set with addition and scalar multiplication obeying the eight rules from [[Vectors and Linear Combinations]].
- **Subspace test:** a subset $S$ is a subspace iff it contains $0$, and $u, v \in S \Rightarrow u + v \in S$ and $cu \in S$.
- **Column space $C(A)$:** all outputs $Ax$. $Ax = b$ is solvable iff $b \in C(A)$.
- **Null space $N(A)$:** all inputs with $Ax = 0$. Solutions of $Ax = b$, when they exist, are unique iff $N(A) = \{0\}$.
- **Non-$\mathbb{R}^n$ examples** (polynomials, matrices, functions) use the same theory unchanged.
- **Prerequisites:** [[Linear Systems and Gaussian Elimination]]. **Next:** [[Linear Independence, Basis and Dimension]].

## ***The Problem***
---
*Until now we asked "what is the solution?". The deeper questions are "for which $b$ is there a solution?" and "how many solutions are there?". The answers are sets of vectors with a special shape, and naming that shape is the point of this note.*

Elimination on one system tells you about one $b$. But an engineer designing a controller wants to know *every* state the system can reach (all $b$ with a solution), and *every* input that does nothing (all $x$ with $Ax = 0$, which would be invisible to sensors). These two sets are always "flat through the origin", and they are the column space and null space.

## ***Intuition***
---
*A subspace is a flat sheet through the origin that you cannot escape by adding or scaling. If you are standing on a plane through the origin in $\mathbb{R}^3$ and you add two arrows lying in that plane, the result still lies in the plane. Scale an arrow in the plane: still in the plane. That closure is the whole definition.*

Things that are **not** subspaces always fail in one of three ways:
- **Missing the origin:** a plane shifted up by 1. Scaling by 0 should give $0$, which is not on the plane.
- **Not closed under scaling:** the first quadrant $\{x \ge 0, y \ge 0\}$. Scaling $(1, 1)$ by $-1$ leaves it.
- **Not closed under adding:** the union of the $x$-axis and the $y$-axis. $(1, 0) + (0, 1) = (1, 1)$ is on neither axis.

## ***Definitions***
---
*The abstract definition is short. Its value is that every theorem proved from it applies to many kinds of objects at once.*

#### **Vector Space**
A **vector space** $V$ is a set of objects (called vectors) with an addition $u + v \in V$ and a scalar multiplication $cu \in V$ (for real $c$), satisfying, for all $u, v, w \in V$ and all $c, d \in \mathbb{R}$:

1. $u + v = v + u$
2. $(u + v) + w = u + (v + w)$
3. There is a zero vector $0$ with $u + 0 = u$
4. Every $u$ has a negative $-u$ with $u + (-u) = 0$
5. $c(u + v) = cu + cv$
6. $(c + d)u = cu + du$
7. $c(du) = (cd)u$
8. $1u = u$

*In plain English: you can add and scale, and the arithmetic behaves the way you expect.* Axler and Hefferon both start from this list ([Linear Algebra Done Right](https://linear.axler.net/), [Hefferon](https://hefferon.net/linearalgebra/)).

#### **Subspace**
A **subspace** of $V$ is a subset $S \subseteq V$ that is itself a vector space with the same operations. You never need to check all eight rules again, because they are inherited from $V$. Only closure needs checking:

> [!Important] Subspace Test
> $S$ is a subspace of $V$ if and only if
> 1. $0 \in S$,
> 2. $u, v \in S \Rightarrow u + v \in S$,
> 3. $u \in S,\ c \in \mathbb{R} \Rightarrow cu \in S$.
>
> Equivalently: $S$ is nonempty and closed under linear combinations.

**Key fact:** the span of any set of vectors is a subspace. A combination of combinations is a combination: $(a_1v_1 + a_2v_2) + (b_1v_1 + b_2v_2) = (a_1 + b_1)v_1 + (a_2 + b_2)v_2$. And every subspace containing $v_1, \dots, v_k$ must contain their span. So **the span is the smallest subspace containing the vectors.**

## ***Examples and Non-Examples***
---
*The abstract spaces matter because linear algebra results then apply to signals, polynomials and functions, not only to lists of numbers.*

| Set | Vector space? | Why |
|---|---|---|
| $\mathbb{R}^n$ | Yes | The model case |
| $\{0\}$ | Yes | The smallest vector space |
| All polynomials of degree $\le 2$: $a + bx + cx^2$ | Yes | Sum and multiples of such polynomials are still degree $\le 2$ |
| Polynomials of degree **exactly** 2 | No | $x^2 + (-x^2) = 0$ has degree 0; also the zero polynomial is missing |
| All $2 \times 2$ matrices | Yes | Add and scale entrywise; it is $\mathbb{R}^4$ in disguise |
| Symmetric $2\times2$ matrices | Yes (subspace of the above) | Sum of symmetric matrices is symmetric |
| Invertible $2\times 2$ matrices | No | Zero matrix is not invertible; $I + (-I) = 0$ |
| Continuous functions $f: \mathbb{R}\to\mathbb{R}$ | Yes | $(f + g)(x) = f(x) + g(x)$ is continuous |
| Solutions of $y'' + y = 0$ | Yes | If $y_1, y_2$ solve it, so does $c_1y_1 + c_2y_2$ (that is why differential equations courses use linear algebra) |
| The line $y = 2x + 1$ in $\mathbb{R}^2$ | No | Misses the origin |
| The line $y = 2x$ in $\mathbb{R}^2$ | Yes | Span of $(1, 2)$ |

**All subspaces of $\mathbb{R}^3$:** $\{0\}$, lines through $0$, planes through $0$, and $\mathbb{R}^3$. Nothing else. (Proving "nothing else" needs dimension, in the next note.)

## ***The Two Subspaces Every Matrix Has***
---
*For an $m\times n$ matrix $A$, the column space lives in $\mathbb{R}^m$ (outputs) and the null space lives in $\mathbb{R}^n$ (inputs).*

#### **Column Space**
$$
C(A) = \{\, Ax : x \in \mathbb{R}^n \,\} = \operatorname{span}(\text{columns of } A) \subseteq \mathbb{R}^m.
$$

It is a span, so it is a subspace. **Why it matters:**

$$
Ax = b \text{ has a solution} \iff b \in C(A).
$$

That is just the column picture: a solution is a recipe for $b$ from the columns.

#### **Null Space**
$$
N(A) = \{\, x \in \mathbb{R}^n : Ax = 0 \,\}.
$$

**It is a subspace:** $A0 = 0$; if $Ax = 0$ and $Ay = 0$ then $A(x + y) = Ax + Ay = 0$ and $A(cx) = c\,Ax = 0$.

**Why it matters:** if $x_p$ solves $Ax = b$, then so does $x_p + x_n$ for any $x_n \in N(A)$, since $A(x_p + x_n) = b + 0 = b$. Conversely, any two solutions differ by a null space vector: $A(x_1 - x_2) = b - b = 0$. So

$$
\{\text{all solutions of } Ax = b\} = x_p + N(A).
$$

*In plain English: one solution, plus anything $A$ cannot see.* The solution is unique exactly when $N(A) = \{0\}$.

**Contrast:** the solution set of $Ax = b$ with $b \neq 0$ is **not** a subspace (it misses the origin, since $A0 = 0 \ne b$). It is a shifted copy of $N(A)$.

## ***Worked Examples***
---
*Each example uses only the subspace test and elimination.*

#### **Example 1 Is This a Subspace?**
$S = \{(x, y, z) : x + 2y - z = 0\}$ in $\mathbb{R}^3$.
- $0$: $0 + 0 - 0 = 0$. ✓
- Sum: if $x_1 + 2y_1 - z_1 = 0$ and $x_2 + 2y_2 - z_2 = 0$, adding gives $(x_1 + x_2) + 2(y_1 + y_2) - (z_1 + z_2) = 0$. ✓
- Scale: $cx + 2cy - cz = c \cdot 0 = 0$. ✓

So $S$ is a subspace, a plane through the origin. Notice $S = N\big(\begin{bmatrix} 1 & 2 & -1\end{bmatrix}\big)$.

$T = \{(x, y, z): x + 2y - z = 4\}$ fails: $(0,0,0)$ is not in $T$.

#### **Example 2 Column Space of a Tall Matrix**
$$
A = \begin{bmatrix} 1 & 0 \\ 4 & 3 \\ 2 & 3 \end{bmatrix}.
$$

$C(A)$ is all $x_1(1, 4, 2) + x_2(0, 3, 3)$: a plane through the origin in $\mathbb{R}^3$ (the columns are not parallel). Is $b = (1, 7, 5)$ in it? Try: first component $x_1 = 1$; second $4 + 3x_2 = 7 \Rightarrow x_2 = 1$; third $2 + 3 = 5$. ✓ Yes. Is $b = (1, 7, 6)$? Same $x_1, x_2$ are forced by the first two components, and the third gives $5 \ne 6$. No solution: $(1, 7, 6) \notin C(A)$.

Two columns can never fill $\mathbb{R}^3$, so most $b$ are not reachable. A tall matrix has a small column space.

#### **Example 3 Null Space of a Wide Matrix**
$A = \begin{bmatrix} 1 & 1 & 1 \end{bmatrix}$ ($1\times 3$). $N(A)$ is the plane $x + y + z = 0$. Choose the free variables $y$ and $z$, and solve $x = -y - z$:

$$
\begin{bmatrix} x \\ y \\ z \end{bmatrix} = y\begin{bmatrix} -1 \\ 1 \\ 0 \end{bmatrix} + z\begin{bmatrix} -1 \\ 0 \\ 1 \end{bmatrix}.
$$

So $N(A) = \operatorname{span}((-1, 1, 0), (-1, 0, 1))$. A wide matrix always has a nonzero null space: more unknowns than equations means free variables.

#### **Example 4 A Function Space**
Let $V$ be polynomials of degree $\le 2$. Is $S = \{p \in V : p(1) = 0\}$ a subspace? Zero polynomial: $0(1) = 0$ ✓. If $p(1) = q(1) = 0$ then $(p + q)(1) = 0$ ✓ and $(cp)(1) = 0$ ✓. Yes. It contains $x - 1$ and $x^2 - 1$, and in fact $S = \operatorname{span}(x - 1, x^2 - 1)$.

## ***Common Mistakes***
---
*Most errors come from checking too little or too much.*

- **Checking only that the set "looks flat".** Always check that $0$ is in it first. That one test catches most non-subspaces.
- **Testing closure with specific numbers only.** One example that works proves nothing; you must show it for all $u, v, c$. One counterexample, though, does disprove.
- **Confusing $C(A)$ and $N(A)$ locations.** For $m \times n$ $A$: $C(A) \subseteq \mathbb{R}^m$ (same size as $b$), $N(A) \subseteq \mathbb{R}^n$ (same size as $x$).
- **Calling the solution set of $Ax = b$ a subspace when $b \neq 0$.** It is a shifted subspace.

## ***Exercises***
---
*Answers are folded.*

1. Which are subspaces of $\mathbb{R}^2$: (a) $\{(x, y): xy = 0\}$, (b) $\{(x, y): x = 3y\}$, (c) $\{(x,y): x^2 + y^2 \le 1\}$?
2. Find the null space of $\begin{bmatrix} 1 & 2 \\ 2 & 4\end{bmatrix}$.
3. Is $(2, 1, 0)$ in the column space of $\begin{bmatrix} 1 & 1 \\ 0 & 1 \\ 1 & 0\end{bmatrix}$?
4. Show that the set of $2 \times 2$ matrices with trace 0 ($a_{11} + a_{22} = 0$) is a subspace.

> [!NOTE]- Answers
> 1. (a) No: $(1, 0) + (0, 1) = (1,1)$ has $xy = 1$. (b) Yes: span of $(3, 1)$. (c) No: $2\cdot(1, 0) = (2, 0)$ leaves the disk.
> 2. $x + 2y = 0$: $N(A) = \operatorname{span}((-2, 1))$.
> 3. $x_1(1, 0, 1) + x_2(1, 1, 0) = (x_1 + x_2, x_2, x_1)$. Need $x_2 = 1$, $x_1 = 0$, then first component $1 \ne 2$. No.
> 4. Zero matrix has trace 0; trace of a sum is the sum of traces; trace of $cA$ is $c$ times the trace. All closure conditions hold.

## ***Resources***
---
*Axler is the cleanest treatment of abstract vector spaces; Strang ties them to $Ax = b$.*

- [Sheldon Axler, Linear Algebra Done Right, chapter 1](https://linear.axler.net/): vector spaces and subspaces, free fourth edition.
- [Jim Hefferon, Linear Algebra, chapter 2](https://hefferon.net/linearalgebra/): many worked examples of what is and is not a vector space.
- [MIT 18.06SC, Lectures 5 and 6](https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011): vector spaces, column space and null space.
- [Interactive Linear Algebra, chapter 2](https://textbooks.math.gatech.edu/ila/): subspaces, column space and null space with pictures.

## ***Related Notes***
---
*Subspaces are the vocabulary for the rest of the folder.*

- [[LU Factorization]] — Previous note.
- [[Linear Independence, Basis and Dimension]] — Next note. Measuring the size of a subspace.
- [[Rank and the Four Fundamental Subspaces]] — The two subspaces here, plus two more from $A^\top$.
- [[Orthogonal Projections]] — Finding the closest point in a subspace.
