---
tags:
  - linear-algebra
  - vector-spaces
  - linear-independence
  - basis
  - dimension
status: complete
sources:
  - https://math.mit.edu/~gs/LectureNotes/
  - https://linear.axler.net/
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
    - [[#Linear Independence|Linear Independence]]
    - [[#Basis|Basis]]
    - [[#Dimension|Dimension]]
- [[#Derivations|Derivations]]
    - [[#Testing Independence with a Matrix|Testing Independence with a Matrix]]
    - [[#Coordinates in a Basis Are Unique|Coordinates in a Basis Are Unique]]
    - [[#Why Every Basis Has the Same Size|Why Every Basis Has the Same Size]]
    - [[#Consequences|Consequences]]
- [[#Worked Examples|Worked Examples]]
- [[#Common Mistakes|Common Mistakes]]
- [[#Exercises|Exercises]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Vectors are independent when none of them is redundant. A basis is a set of independent vectors that spans the space: exactly enough to build everything, with no waste. Every basis of a space has the same number of vectors, and that number is the dimension.*

- **Independent:** $c_1v_1 + \cdots + c_kv_k = 0$ forces every $c_i = 0$. Equivalently, no $v_i$ is a combination of the others.
- **Matrix test:** put the vectors in the columns of $A$. Independent $\iff N(A) = \{0\} \iff$ a pivot in every column.
- **Basis:** independent and spanning. Every vector has **exactly one** set of coordinates in a basis.
- **Dimension:** the number of vectors in any basis. $\dim \mathbb{R}^n = n$.
- **Shortcut:** in a space of dimension $n$, any $n$ independent vectors are automatically a basis, and more than $n$ vectors are always dependent.
- **Prerequisites:** [[Vector Spaces and Subspaces]]. **Next:** [[Rank and the Four Fundamental Subspaces]].

## ***The Problem***
---
*A subspace has infinitely many vectors. We want the shortest possible list that describes it completely, and a way to measure how "big" it is.*

A data engineer has 50 sensor channels, but suspects some channels are just sums of others. How many truly independent signals are there? A storage system wants to describe a plane in $\mathbb{R}^{1000}$ with as few numbers as possible. Both questions are "find a basis and count it".

## ***Intuition***
---
*Think of each vector as a new direction you are allowed to travel. A vector is redundant if you could already get there using the others. Independence means every vector adds a genuinely new direction.*

In $\mathbb{R}^3$:
- $(1, 0, 0)$ and $(2, 0, 0)$ are dependent: same direction.
- $(1, 0, 0)$, $(0, 1, 0)$, $(1, 1, 0)$ are dependent: the third is in the floor plane the first two already cover.
- $(1, 0, 0)$, $(0, 1, 0)$, $(0, 0, 1)$ are independent: each points off the plane of the others.
- Any four vectors in $\mathbb{R}^3$ are dependent: there are only three independent directions available.

## ***Definitions***
---
*Three definitions, each built on the one before.*

#### **Linear Independence**
Vectors $v_1, \dots, v_k$ are **linearly independent** if the only solution of

$$
c_1 v_1 + c_2 v_2 + \cdots + c_k v_k = 0
$$

is $c_1 = c_2 = \cdots = c_k = 0$. Otherwise they are **dependent**: some combination with not-all-zero coefficients gives $0$.

**Why this matches "no redundancy":** if $c_1v_1 + \cdots + c_kv_k = 0$ with, say, $c_j \neq 0$, divide by $c_j$ and solve for $v_j$:

$$
v_j = -\frac{1}{c_j}\sum_{i \neq j} c_i v_i,
$$

so $v_j$ is a combination of the others. Conversely, if $v_j = \sum_{i \ne j} a_i v_i$, then $\sum_{i\neq j} a_iv_i - v_j = 0$ is a combination with coefficient $-1 \ne 0$.

Special cases: any set containing $0$ is dependent ($1 \cdot 0 = 0$). Two vectors are dependent exactly when one is a multiple of the other.

#### **Basis**
A **basis** of a vector space $V$ is a list of vectors that is
1. **linearly independent**, and
2. **spans** $V$.

The **standard basis** of $\mathbb{R}^n$ is $e_1, \dots, e_n$. But there are infinitely many bases: any two non-parallel vectors are a basis of $\mathbb{R}^2$.

#### **Dimension**
The **dimension** of $V$ is the number of vectors in a basis of $V$. This definition only makes sense because every basis of $V$ has the same size; that is proved [[#Why Every Basis Has the Same Size|below]]. Conventions: $\dim\{0\} = 0$ (the empty basis).

## ***Derivations***
---
*Three results: a practical test, uniqueness of coordinates, and the theorem that makes dimension well defined.*

#### **Testing Independence with a Matrix**
Put $v_1, \dots, v_k \in \mathbb{R}^m$ into the columns of an $m \times k$ matrix $A$. Then $c_1v_1 + \cdots + c_kv_k = Ac$. So

$$
v_1, \dots, v_k \text{ independent} \iff Ac = 0 \text{ only for } c = 0 \iff N(A) = \{0\}.
$$

Run elimination. Each column without a pivot gives a free variable and so a nonzero $c$ in the null space. So **independent $\iff$ every column has a pivot.** If $k > m$ there are more columns than rows, at most $m$ pivots, and so some column is pivot-free: **more than $m$ vectors in $\mathbb{R}^m$ are always dependent.**

#### **Coordinates in a Basis Are Unique**
Let $b_1, \dots, b_n$ be a basis of $V$. Because they span, every $v \in V$ can be written $v = c_1 b_1 + \cdots + c_n b_n$. Suppose it can also be written $v = d_1 b_1 + \cdots + d_n b_n$. Subtract:

$$
0 = (c_1 - d_1) b_1 + \cdots + (c_n - d_n) b_n.
$$

Independence forces each $c_i - d_i = 0$, so $c_i = d_i$. The numbers $(c_1, \dots, c_n)$ are the **coordinates** of $v$ in this basis. Spanning gives existence; independence gives uniqueness.

#### **Why Every Basis Has the Same Size**
**Claim.** If $w_1, \dots, w_n$ are in $V$ and $V$ is spanned by $v_1, \dots, v_m$ with $n > m$, then the $w$'s are dependent.

**Proof** (Strang's version, using only the matrix test above). Each $w_j$ is a combination of the $v$'s: $w_j = a_{1j}v_1 + \cdots + a_{mj}v_m$. Collect the coefficients in an $m \times n$ matrix $A = [a_{ij}]$. In block form, $W = VA$, where $W$ has columns $w_j$ and $V$ has columns $v_i$. Since $A$ has more columns ($n$) than rows ($m$), there is a nonzero $c$ with $Ac = 0$. Then

$$
Wc = V(Ac) = V0 = 0
$$

with $c \neq 0$, so the $w$'s are dependent. ∎

**Consequence.** Let $\{v_1, \dots, v_m\}$ and $\{w_1, \dots, w_n\}$ both be bases of $V$. The $v$'s span and the $w$'s are independent, so $n \le m$. Swap roles: $m \le n$. So $m = n$. Dimension is well defined.

#### **Consequences**
In a space $V$ of dimension $n$:
- Any $n + 1$ or more vectors are dependent.
- Any fewer than $n$ vectors cannot span.
- Any $n$ independent vectors span, so they are a basis. (If they did not span, some $v$ outside their span could be added and the $n+1$ vectors would still be independent, contradicting the first bullet.)
- Any $n$ spanning vectors are independent, so they are a basis.
- A subspace $S$ of $V$ has $\dim S \le \dim V$, with equality only if $S = V$. This is why the subspaces of $\mathbb{R}^3$ are exactly: the origin (dim 0), lines (1), planes (2), and $\mathbb{R}^3$ (3).

So for $n$ vectors in an $n$-dimensional space you only need to check **one** of independence or spanning.

## ***Worked Examples***
---
*Use elimination for every independence question.*

#### **Example 1 A Dependent Set**
$v_1 = (1, 2, 3)$, $v_2 = (4, 5, 6)$, $v_3 = (7, 8, 9)$. Put them in columns and eliminate:

$$
\begin{bmatrix} 1 & 4 & 7 \\ 2 & 5 & 8 \\ 3 & 6 & 9 \end{bmatrix}
\to
\begin{bmatrix} 1 & 4 & 7 \\ 0 & -3 & -6 \\ 0 & -6 & -12 \end{bmatrix}
\to
\begin{bmatrix} 1 & 4 & 7 \\ 0 & -3 & -6 \\ 0 & 0 & 0 \end{bmatrix}.
$$

Column 3 has no pivot, so the vectors are dependent. Find the combination: set $c_3 = 1$; row 2 gives $-3c_2 - 6 = 0 \Rightarrow c_2 = -2$; row 1 gives $c_1 + 4(-2) + 7 = 0 \Rightarrow c_1 = 1$. So $v_1 - 2v_2 + v_3 = 0$. Check: $(1 - 8 + 7,\ 2 - 10 + 8,\ 3 - 12 + 9) = (0, 0, 0)$. ✓ They span only a plane.

#### **Example 2 A Basis and Coordinates**
$b_1 = (1, 0, 0)$, $b_2 = (1, 1, 0)$, $b_3 = (1, 1, 1)$. The matrix with these columns is upper triangular with 1s on the diagonal: three pivots, so independent, so (three vectors in $\mathbb{R}^3$) a basis.

Coordinates of $v = (3, 5, 2)$: solve $c_1b_1 + c_2b_2 + c_3b_3 = (c_1 + c_2 + c_3,\ c_2 + c_3,\ c_3) = (3, 5, 2)$. Bottom up: $c_3 = 2$, $c_2 = 5 - 2 = 3$, $c_1 = 3 - 3 - 2 = -2$. So the coordinates are $(-2, 3, 2)$. Check: $-2(1,0,0) + 3(1,1,0) + 2(1,1,1) = (-2 + 3 + 2,\ 3 + 2,\ 2) = (3, 5, 2)$. ✓

Same vector, different coordinates in a different basis. [[Change of Basis]] is about converting between them.

#### **Example 3 Dimension of a Null Space**
From [[Vector Spaces and Subspaces]], $N\big(\begin{bmatrix}1 & 1 & 1\end{bmatrix}\big) = \operatorname{span}((-1, 1, 0), (-1, 0, 1))$. These two are independent (neither is a multiple of the other), so they are a basis and $\dim N = 2$. A plane, as expected. The count is the number of free variables.

#### **Example 4 Polynomials**
In $V = $ polynomials of degree $\le 2$, the list $1, x, x^2$ is a basis: it spans (every $a + bx + cx^2$ is a combination) and it is independent (if $c_0 + c_1x + c_2x^2$ is the zero polynomial, every coefficient is 0). So $\dim V = 3$, and $p(x) = 5 - x + 4x^2$ has coordinates $(5, -1, 4)$. Effectively $V$ is $\mathbb{R}^3$ with different labels.

Are $1 + x$, $1 - x$, $x^2$ a basis? Three vectors in a 3-dimensional space, so check independence only: $a(1 + x) + b(1 - x) + cx^2 = (a + b) + (a - b)x + cx^2 = 0$ forces $a + b = 0$, $a - b = 0$, $c = 0$, so $a = b = c = 0$. Yes.

## ***Common Mistakes***
---
*Independence is about the whole set, not pairs.*

- **Checking pairs only.** $(1, 0)$, $(0, 1)$, $(1, 1)$ are pairwise non-parallel but dependent as a set.
- **Saying "the basis".** A space has infinitely many bases. Only the dimension is fixed.
- **Counting vectors instead of pivots.** The dimension of a span is the number of pivots, not the number of vectors listed.
- **Mixing up the space and its ambient space.** A plane inside $\mathbb{R}^5$ has dimension 2, even though its vectors have 5 components.

## ***Exercises***
---
*Answers are folded.*

1. Are $(1, 1, 0)$, $(0, 1, 1)$, $(1, 0, 1)$ independent?
2. Find a basis for, and the dimension of, the span of $(1, 2, 1)$, $(2, 4, 2)$, $(0, 1, 1)$.
3. Find the coordinates of $(4, 1)$ in the basis $(1, 1)$, $(1, -1)$.
4. What is the dimension of the space of symmetric $3 \times 3$ matrices? Give a basis.

> [!NOTE]- Answers
> 1. Columns $\to$ eliminate: $\begin{bmatrix}1&0&1\\1&1&0\\0&1&1\end{bmatrix} \to \begin{bmatrix}1&0&1\\0&1&-1\\0&1&1\end{bmatrix}\to\begin{bmatrix}1&0&1\\0&1&-1\\0&0&2\end{bmatrix}$. Three pivots: independent.
> 2. The second is twice the first, so drop it. $(1,2,1)$ and $(0,1,1)$ are not parallel: a basis, dimension 2.
> 3. $c + d = 4$, $c - d = 1$: $c = 2.5$, $d = 1.5$.
> 4. Dimension 6: choose the 3 diagonal entries and the 3 entries above the diagonal freely. Basis: $E_{11}, E_{22}, E_{33}$ (one 1 on the diagonal) and $E_{12} + E_{21}$, $E_{13} + E_{31}$, $E_{23} + E_{32}$.

## ***Resources***
---
*Strang lectures 9 and 10 for the matrix view; Axler chapter 2 for the abstract proofs.*

- [MIT 18.06SC, Lecture 9: Independence, basis and dimension](https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011).
- [Gilbert Strang, Lecture Notes for Linear Algebra (2021)](https://math.mit.edu/~gs/LectureNotes/): Part 3, "Basis and dimension", including the $W = VA$ proof used here.
- [Sheldon Axler, Linear Algebra Done Right, chapter 2](https://linear.axler.net/): finite-dimensional spaces, with the exchange-lemma proof.
- [Interactive Linear Algebra, chapter 2](https://textbooks.math.gatech.edu/ila/): linear independence and the basis theorem.

## ***Related Notes***
---
*Dimension is the number that the rest of the theory counts.*

- [[Vector Spaces and Subspaces]] — Previous note.
- [[Rank and the Four Fundamental Subspaces]] — Next note. Dimensions of the subspaces of a matrix.
- [[Change of Basis]] — Moving coordinates between bases.
- [[Gram-Schmidt and QR Factorization]] — Turning any basis into a perpendicular one.
