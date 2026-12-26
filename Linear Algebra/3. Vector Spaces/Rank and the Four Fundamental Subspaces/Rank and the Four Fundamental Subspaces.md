---
tags:
  - linear-algebra
  - vector-spaces
  - rank
  - four-subspaces
  - rank-nullity
status: complete
sources:
  - https://www.math.utoronto.ca/nhoell/strang.pdf
  - https://blogs.mathworks.com/cleve/2016/11/28/four-fundamental-subspaces-of-linear-algebra/
  - https://math.mit.edu/~gs/LectureNotes/
  - https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011
  - https://textbooks.math.gatech.edu/ila/
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Intuition|Intuition]]
- [[#How It Works|How It Works]]
    - [[#Rank|Rank]]
    - [[#Reading the Null Space from RREF|Reading the Null Space from RREF]]
    - [[#Rank-Nullity|Rank-Nullity]]
    - [[#The Complete Solution of Ax = b|The Complete Solution of Ax = b]]
    - [[#The Four Fundamental Subspaces|The Four Fundamental Subspaces]]
    - [[#Row Rank Equals Column Rank|Row Rank Equals Column Rank]]
    - [[#Orthogonality of the Subspaces|Orthogonality of the Subspaces]]
- [[#Worked Example, Start to Finish|Worked Example, Start to Finish]]
- [[#Common Mistakes|Common Mistakes]]
- [[#Exercises|Exercises]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*The rank of a matrix is the number of pivots: the number of truly independent columns (and, surprisingly, of rows). It decides the dimension of all four subspaces attached to the matrix and tells you exactly how many solutions $Ax = b$ has.*

- **Rank $r$** $=$ number of pivots $=$ $\dim C(A)$ $=$ $\dim C(A^\top)$.
- **Rank-nullity:** for $m\times n$ $A$, $\ \dim C(A) + \dim N(A) = n$, that is, pivot columns + free columns = all columns.
- **Complete solution:** $x = x_p + x_n$, one particular solution plus the whole null space.
- **Four subspaces** of an $m\times n$ matrix of rank $r$:

| Subspace | Lives in | Dimension |
|---|---|---|
| Column space $C(A)$ | $\mathbb{R}^m$ | $r$ |
| Null space $N(A)$ | $\mathbb{R}^n$ | $n - r$ |
| Row space $C(A^\top)$ | $\mathbb{R}^n$ | $r$ |
| Left null space $N(A^\top)$ | $\mathbb{R}^m$ | $m - r$ |

- **Orthogonality:** row space $\perp$ null space (in $\mathbb{R}^n$), column space $\perp$ left null space (in $\mathbb{R}^m$).
- **Prerequisites:** [[Linear Independence, Basis and Dimension]]. **Next:** [[Change of Basis]].

## ***The Problem***
---
*For square invertible matrices the story is simple: one solution for every $b$. Most matrices in practice are rectangular or singular. We need to know, for any matrix, which $b$ are reachable, how many solutions there are, and how to write all of them down.*

A data matrix with 10,000 rows (samples) and 300 columns (features) has rank at most 300, but if many features are combinations of others the rank may be 40. That number tells you how many features carry real information. In a circuit, the left null space of the incidence matrix gives Kirchhoff's current law. Strang called the dimension count and orthogonality of these four spaces "the fundamental theorem of linear algebra" ([Strang, 1993](https://www.math.utoronto.ca/nhoell/strang.pdf)).

## ***Intuition***
---
*An $m \times n$ matrix takes $n$ input directions and produces outputs in $m$ dimensions. Some input directions get crushed to zero (the null space). The rest, $r$ of them, survive and fill an $r$-dimensional set of outputs (the column space). Inputs lost plus inputs kept equals all inputs.*

The row space is the set of input directions that *survive*: $A$ maps it one-to-one onto the column space. The left null space is the set of output directions that are *never reached*: the column space misses them. Together, each pair splits its whole space at right angles.

## ***How It Works***
---
*All of this comes from the reduced row echelon form $R$ of $A$.*

#### **Rank**
The **rank** of $A$ is the number of pivots in its echelon form. Why this equals $\dim C(A)$: row operations do not change which **combinations of columns** give zero (they do not change $N(A)$), so the pivot columns of $A$ are independent and every free column is a combination of earlier pivot columns, exactly as in $R$. So the **pivot columns of the original $A$** are a basis of $C(A)$, and there are $r$ of them.

Careful: row operations *do* change the column space itself. Use the pivot columns of $A$, not of $R$, as the basis.

#### **Reading the Null Space from RREF**
Since $Ax = 0$ and $Rx = 0$ have the same solutions, read them from $R$. Each free variable gives one **special solution**: set that free variable to 1, the other free variables to 0, and solve for the pivot variables. The special solutions are a basis of $N(A)$. Their number is the number of free variables, $n - r$.

#### **Rank-Nullity**
Each of the $n$ columns is either a pivot column or a free column:

$$
\underbrace{r}_{\dim C(A)} + \underbrace{(n - r)}_{\dim N(A)} = n.
$$

*In plain English: the dimension of the outputs you can reach plus the dimension of the inputs you destroy equals the number of inputs.* Examples: a $3 \times 5$ matrix has rank $\le 3$, so its null space has dimension $\ge 2$; there are always nonzero solutions of $Ax = 0$.

#### **The Complete Solution of Ax = b**
1. Row reduce $[A \mid b]$ to $[R \mid d]$.
2. If a zero row of $R$ has a nonzero entry in $d$, there is **no solution** ($b \notin C(A)$).
3. Otherwise, a **particular solution** $x_p$: set all free variables to 0 and read the pivot variables from $d$.
4. The **complete solution** is $x = x_p + x_n$, with $x_n$ any combination of the special solutions.

Number of solutions by rank (for $m \times n$ $A$ of rank $r$):

| Case | Shape of $R$ | Solutions of $Ax = b$ |
|---|---|---|
| $r = m = n$ | $I$ | exactly 1 for every $b$ |
| $r = n < m$ (tall, full column rank) | $\begin{bmatrix} I \\ 0\end{bmatrix}$ | 0 or 1 |
| $r = m < n$ (wide, full row rank) | $\begin{bmatrix} I & F\end{bmatrix}$ | infinitely many for every $b$ |
| $r < m$ and $r < n$ | $\begin{bmatrix} I & F \\ 0 & 0\end{bmatrix}$ | 0 or infinitely many |

(Here $F$ stands for the free columns, and $R$ is shown with columns reordered so the pivots come first.)

#### **The Four Fundamental Subspaces**
Applying the same ideas to $A^\top$ gives two more subspaces.

- **Row space** $C(A^\top)$: the span of the rows of $A$ (as vectors in $\mathbb{R}^n$). Row operations replace rows by combinations of rows, so they do **not** change the row space. Basis: the nonzero rows of $R$. Dimension $r$.
- **Left null space** $N(A^\top)$: all $y \in \mathbb{R}^m$ with $A^\top y = 0$, equivalently $y^\top A = 0$. These are the combinations of the **rows** that give the zero row. Dimension $m - r$ (rank-nullity applied to the $n\times m$ matrix $A^\top$, whose rank is also $r$, proved next).

#### **Row Rank Equals Column Rank**
**Claim:** $\dim C(A^\top) = \dim C(A)$.

**Proof via $A = CR$** (the factorization Strang now puts at the start of his course, [Lecture Notes 2021](https://math.mit.edu/~gs/LectureNotes/)). Let $C$ be the $m\times r$ matrix of pivot columns of $A$, and let $R_r$ be the $r\times n$ matrix of nonzero rows of $\operatorname{rref}(A)$. Then $A = C R_r$: column $j$ of $R_r$ holds exactly the coefficients that build column $j$ of $A$ from the pivot columns. Now use the row view of multiplication: every row of $A = CR_r$ is a combination of the $r$ rows of $R_r$. So the row space has dimension at most $r$. The rows of $R_r$ are independent (each has a 1 where the others have 0, in its pivot column), and they are themselves combinations of rows of $A$ (row operations are reversible), so the dimension is exactly $r$. ∎

#### **Orthogonality of the Subspaces**
If $x \in N(A)$, then $Ax = 0$, which says each row of $A$ has dot product 0 with $x$:

$$
Ax = \begin{bmatrix} \text{row}_1 \cdot x \\ \vdots \\ \text{row}_m \cdot x \end{bmatrix} = 0.
$$

So $x$ is perpendicular to every row, and hence to every combination of rows: **the null space is perpendicular to the row space**. The same argument for $A^\top$ shows **the left null space is perpendicular to the column space**. And the dimensions add up: $r + (n - r) = n$ and $r + (m - r) = m$. So each pair is a pair of **orthogonal complements**: every vector in $\mathbb{R}^n$ splits uniquely as (row space part) + (null space part). This picture powers [[Orthogonal Projections]] and [[Least Squares]]. (Cleve Moler's blog draws the standard figure, with a correction the next day: [part 1](https://blogs.mathworks.com/cleve/2016/11/28/four-fundamental-subspaces-of-linear-algebra/).)

## ***Worked Example, Start to Finish***
---
*One matrix, every idea in this note. Do the elimination yourself.*

$$
A = \begin{bmatrix} 1 & 1 & 2 & 3 \\ 2 & 2 & 8 & 10 \\ 3 & 3 & 10 & 13 \end{bmatrix} \qquad (3 \times 4).
$$

**Step 1. Reduce.** Row 2 $- 2$Row 1 $= (0, 0, 4, 4)$; Row 3 $- 3$Row 1 $= (0, 0, 4, 4)$; Row 3 $-$ Row 2 $= (0,0,0,0)$. Divide Row 2 by 4: $(0, 0, 1, 1)$. Row 1 $- 2$Row 2 $= (1, 1, 0, 1)$.

$$
R = \begin{bmatrix} 1 & 1 & 0 & 1 \\ 0 & 0 & 1 & 1 \\ 0 & 0 & 0 & 0 \end{bmatrix}.
$$

Pivots in columns 1 and 3. **Rank $r = 2$.** Free columns: 2 and 4.

**Step 2. Column space.** Basis: columns 1 and 3 **of $A$**: $(1, 2, 3)$ and $(2, 8, 10)$. $\dim C(A) = 2$, a plane in $\mathbb{R}^3$.

**Step 3. Null space.** From $R$: $x_1 = -x_2 - x_4$ and $x_3 = -x_4$.
- $x_2 = 1, x_4 = 0$: $s_1 = (-1, 1, 0, 0)$.
- $x_2 = 0, x_4 = 1$: $s_2 = (-1, 0, -1, 1)$.

Check $As_2$: row 1: $-1 + 0 - 2 + 3 = 0$; row 2: $-2 - 8 + 10 = 0$; row 3: $-3 - 10 + 13 = 0$. ✓ $\dim N(A) = 2$, and $2 + 2 = 4 = n$. ✓

**Step 4. Row space.** Basis: $(1, 1, 0, 1)$ and $(0, 0, 1, 1)$. Dimension 2.

**Step 5. Left null space.** We need $y$ with $y^\top A = 0$. Elimination showed Row 3 $=$ Row 1 + Row 2 (check: $(1 + 2,\ 1 + 2,\ 2 + 8,\ 3 + 10) = (3, 3, 10, 13)$ ✓). So $1\cdot\text{Row}_1 + 1\cdot\text{Row}_2 - 1\cdot\text{Row}_3 = 0$, giving $y = (1, 1, -1)$. $\dim N(A^\top) = 3 - 2 = 1$.

**Step 6. Check orthogonality.** Row space vs null space: $(1,1,0,1)\cdot(-1,1,0,0) = 0$, $(1,1,0,1)\cdot(-1,0,-1,1) = 0$, $(0,0,1,1)\cdot(-1,1,0,0) = 0$, $(0,0,1,1)\cdot(-1,0,-1,1) = 0$. ✓ Column space vs left null space: $(1,2,3)\cdot(1,1,-1) = 0$, $(2,8,10)\cdot(1,1,-1) = 0$. ✓

**Step 7. $A = CR$.**

$$
\begin{bmatrix} 1 & 2 \\ 2 & 8 \\ 3 & 10 \end{bmatrix}\begin{bmatrix} 1 & 1 & 0 & 1 \\ 0 & 0 & 1 & 1 \end{bmatrix} = \begin{bmatrix} 1 & 1 & 2 & 3 \\ 2 & 2 & 8 & 10 \\ 3 & 3 & 10 & 13 \end{bmatrix}. \;✓
$$

(Row 2, for instance: $2(1,1,0,1) + 8(0,0,1,1) = (2, 2, 8, 10)$.)

**Step 8. Solve $Ax = b$.** Which $b$ work? The left null space tells you: $b \in C(A)$ exactly when $y \cdot b = 0$, that is, $b_1 + b_2 - b_3 = 0$. Take $b = (1, 6, 7)$ ($1 + 6 - 7 = 0$ ✓). Reduce $[A \mid b]$ the same way:

$$
\left[\begin{array}{cccc|c} 1 & 1 & 0 & 1 & -1 \\ 0 & 0 & 1 & 1 & 1 \\ 0 & 0 & 0 & 0 & 0 \end{array}\right].
$$

Particular solution (free variables $= 0$): $x_p = (-1, 0, 1, 0)$. Check: $A x_p = (-1 + 2,\ -2 + 8,\ -3 + 10) = (1, 6, 7)$. ✓ Complete solution:

$$
x = \begin{bmatrix} -1 \\ 0 \\ 1 \\ 0 \end{bmatrix} + c_1\begin{bmatrix} -1 \\ 1 \\ 0 \\ 0 \end{bmatrix} + c_2 \begin{bmatrix} -1 \\ 0 \\ -1 \\ 1\end{bmatrix}.
$$

For $b = (1, 6, 8)$, $1 + 6 - 8 \neq 0$, and elimination ends with the row $0 = 1$: no solution.

## ***Common Mistakes***
---
*The classic slip is using the wrong matrix for the column space.*

- **Taking pivot columns of $R$ as a basis of $C(A)$.** $R$'s columns are mostly standard basis vectors; they span a different space. Use the pivot columns of $A$.
- **Taking rows of $A$ blindly as a basis of the row space.** They span it, but may be dependent. The nonzero rows of $R$ are a basis.
- **Forgetting which space each subspace lives in.** $N(A)$ and the row space are in $\mathbb{R}^n$; $C(A)$ and $N(A^\top)$ are in $\mathbb{R}^m$.
- **Thinking rank can exceed the smaller dimension.** $r \le \min(m, n)$ always.

## ***Exercises***
---
*Answers are folded.*

1. Find the rank and a basis for each of the four subspaces of $A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \\ 3 & 6\end{bmatrix}$.
2. A $5 \times 7$ matrix has rank 3. Give the dimensions of all four subspaces.
3. Find the complete solution of $x_1 + 2x_2 + 3x_3 = 6$.
4. Can a $4 \times 4$ matrix have a column space equal to its null space? Explain with rank-nullity.

> [!NOTE]- Answers
> 1. Rank 1. $C(A)$: $(1,2,3)$. Row space: $(1, 2)$. $N(A)$: $(-2, 1)$. $N(A^\top)$: dimension 2, basis $(-2, 1, 0)$ and $(-3, 0, 1)$. Check: both are perpendicular to $(1,2,3)$.
> 2. $C(A)$: 3 (in $\mathbb{R}^5$); $N(A^\top)$: 2; row space: 3 (in $\mathbb{R}^7$); $N(A)$: 4.
> 3. $x_p = (6, 0, 0)$; special solutions $(-2, 1, 0)$, $(-3, 0, 1)$. $x = (6,0,0) + c_1(-2,1,0) + c_2(-3,0,1)$.
> 4. Yes, if $r = n - r$, so $r = 2$. Example: $A = \begin{bmatrix} 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \\ 0&0&0&0\\0&0&0&0 \end{bmatrix}$ has $C(A) = N(A) = \operatorname{span}(e_1, e_2)$.

## ***Resources***
---
*Strang's 1993 paper is short and is the source of the four-subspaces picture.*

- [Gilbert Strang, The Fundamental Theorem of Linear Algebra](https://www.math.utoronto.ca/nhoell/strang.pdf): *American Mathematical Monthly*, 1993.
- [Cleve Moler, Four Fundamental Subspaces of Linear Algebra](https://blogs.mathworks.com/cleve/2016/11/28/four-fundamental-subspaces-of-linear-algebra/): MathWorks blog, 2016, with a [corrected figure](https://blogs.mathworks.com/cleve/2016/11/29/four-fundamental-subspaces-of-linear-algebra-corrected/) the next day.
- [MIT 18.06SC, Lectures 7 to 10](https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011): solving $Ax = 0$ and $Ax = b$, and the four subspaces.
- [Gilbert Strang, Lecture Notes for Linear Algebra (2021)](https://math.mit.edu/~gs/LectureNotes/): $A = CR$ in Part 1, the four subspaces in Part 3.

## ***Related Notes***
---
*Rank is the number every later decomposition reveals.*

- [[Linear Independence, Basis and Dimension]] — Previous note.
- [[Change of Basis]] — Next note.
- [[Orthogonal Projections]] — Splitting a vector into column space and left null space parts.
- [[Singular Value Decomposition]] — Orthonormal bases for all four subspaces at once.
- [[Tile Low-Rank and Mixed-Precision Tile Cholesky]] — Exploiting low rank in big solvers.
