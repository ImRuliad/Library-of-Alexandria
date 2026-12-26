---
tags:
  - linear-algebra
  - solving-linear-systems
  - gaussian-elimination
  - row-reduction
  - pivots
status: complete
sources:
  - https://math.mit.edu/~gs/LectureNotes/
  - https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011
  - https://textbooks.math.gatech.edu/ila/
  - https://arxiv.org/abs/0907.2397v3
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Intuition|Intuition]]
    - [[#The Row Picture|The Row Picture]]
    - [[#The Column Picture|The Column Picture]]
- [[#How Elimination Works|How Elimination Works]]
    - [[#The Three Allowed Moves|The Three Allowed Moves]]
    - [[#Forward Elimination and Back Substitution|Forward Elimination and Back Substitution]]
    - [[#When Elimination Breaks Down|When Elimination Breaks Down]]
    - [[#Reduced Row Echelon Form|Reduced Row Echelon Form]]
    - [[#How Much Work It Takes|How Much Work It Takes]]
- [[#How We Got Here|How We Got Here]]
- [[#Worked Examples|Worked Examples]]
- [[#Common Mistakes|Common Mistakes]]
- [[#Exercises|Exercises]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A system of linear equations is the matrix equation $Ax = b$. Gaussian elimination solves it by subtracting multiples of one equation from another until the system is triangular, then solving from the bottom up. It is the most important algorithm in the subject.*

- **Two pictures:** rows (each equation is a line or plane, and the solution is where they meet) and columns (find the combination of the columns of $A$ that makes $b$).
- **Elimination:** use the pivot (first nonzero entry in a row) to make zeros below it. Repeat column by column to get an upper triangular $U$.
- **Back substitution:** solve the last equation first, plug in, move up.
- **Three outcomes:** exactly one solution (a full set of pivots), no solution (a row reads $0 = $ nonzero), or infinitely many (a free variable).
- **Cost:** about $\tfrac{2}{3}n^3$ FLOPs for an $n \times n$ system.
- **Prerequisites:** [[Matrices as Linear Transformations]], [[Matrix Multiplication]]. **Next:** [[Matrix Inverse]].

## ***The Problem***
---
*Every model that says "these quantities add up linearly" ends in a system of equations. Circuits, structures, economics, fitting a line, a step of a physics simulation. We need a procedure that always works, tells us when there is no answer, and can be run by a computer on a million unknowns.*

Concretely, solve

$$
\begin{aligned}
x + 2y + z &= 2 \\
3x + 8y + z &= 12 \\
4y + z &= 2.
\end{aligned}
\qquad\Longleftrightarrow\qquad
\underbrace{\begin{bmatrix} 1 & 2 & 1 \\ 3 & 8 & 1 \\ 0 & 4 & 1 \end{bmatrix}}_{A}
\underbrace{\begin{bmatrix} x \\ y \\ z \end{bmatrix}}_{x}
=
\underbrace{\begin{bmatrix} 2 \\ 12 \\ 2 \end{bmatrix}}_{b}.
$$

This is the running example in Strang's course ([MIT 18.06SC](https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011)). We solve it [[#Example 1 Three by Three|below]], and the answer is $(x, y, z) = (2, 1, -2)$.

## ***Intuition***
---
*Before any algorithm, look at what solving means. There are two pictures, and they say different useful things.*

Use a $2 \times 2$ system:

$$
\begin{aligned}
x - 2y &= 1 \\
3x + 2y &= 11
\end{aligned}
$$

#### **The Row Picture**
Each equation is a line in the plane. $x - 2y = 1$ passes through $(1, 0)$ and $(3, 1)$. $3x + 2y = 11$ passes through $(3, 1)$ and $(1, 4)$. The solution is the point on both lines: $(3, 1)$. In 3D each equation is a plane, and three planes usually meet in one point. In $n$ dimensions each equation is a "hyperplane".

#### **The Column Picture**
Read the same system as a linear combination of columns:

$$
x\begin{bmatrix} 1 \\ 3 \end{bmatrix} + y \begin{bmatrix} -2 \\ 2 \end{bmatrix} = \begin{bmatrix} 1 \\ 11 \end{bmatrix}.
$$

*In plain English: how much of column 1 plus how much of column 2 makes $b$?* With $x = 3, y = 1$: $3(1, 3) + 1(-2, 2) = (1, 11)$. ✓ This is the [[Vectors and Linear Combinations|target-hitting question]] from the first note. A solution exists exactly when $b$ is in the span of the columns. That set is the **column space** ([[Vector Spaces and Subspaces]]).

The row picture is easier to draw; the column picture is the one that generalizes and explains when solutions exist.

## ***How Elimination Works***
---
*Elimination never changes the solution set. It only rewrites the equations into an easier form.*

#### **The Three Allowed Moves**
These operations on the equations (rows of the augmented matrix $[A \mid b]$) do not change which $x$ solve the system:

1. **Subtract a multiple of one row from another row.** If $x$ satisfies rows $i$ and $j$, it satisfies row $i - \ell \cdot$ row $j$. And the move can be undone by adding $\ell \cdot$ row $j$ back, so no solutions are gained either.
2. **Swap two rows.** Order of equations is irrelevant.
3. **Multiply a row by a nonzero number.** Undone by dividing.

Moves 1 and 2 are all that elimination needs. Move 3 is used only to make pivots equal to 1 at the very end.

#### **Forward Elimination and Back Substitution**
Work column by column, left to right.

1. **Pick the pivot:** the entry on the diagonal of the current column (row $k$, column $k$). It must be nonzero.
2. **Clear below it:** for each row $i$ below, compute the **multiplier** $\ell_{ik} = \dfrac{a_{ik}}{a_{kk}}$ and replace row $i$ by row $i - \ell_{ik} \cdot$ row $k$. This makes entry $(i, k)$ zero.
3. **Move to the next column** and repeat on the rows below.

When done, the matrix is **upper triangular** $U$ (zeros below the diagonal), with the pivots on its diagonal. Then **back substitution**: the last equation has one unknown; solve it, substitute into the equation above, and so on upward.

#### **When Elimination Breaks Down**
- **Zero in the pivot position, nonzero below.** Swap rows to bring a nonzero entry up. Temporary breakdown, still one solution.
- **Zero in the pivot position and zeros below.** No pivot in this column. The matrix is **singular** (not invertible). Now there are either no solutions or infinitely many, depending on $b$:
    - A row becomes $0 = c$ with $c \neq 0$: **no solution** (the equations contradict each other).
    - A row becomes $0 = 0$: that equation was redundant, and a **free variable** appears: **infinitely many** solutions.

Geometrically for $2 \times 2$: two lines either cross once, are parallel (no solution), or are the same line (infinitely many).

#### **Reduced Row Echelon Form**
If you keep going, you can also (a) clear the entries *above* each pivot and (b) divide each pivot row by its pivot. The result is the **reduced row echelon form** $R = \operatorname{rref}(A)$:
- every pivot is 1,
- every pivot is the only nonzero entry in its column,
- each pivot is to the right of the pivot in the row above,
- zero rows are at the bottom.

$R$ makes the solutions readable at a glance and is the main tool in [[Rank and the Four Fundamental Subspaces]]. For square invertible $A$, $R = I$.

#### **How Much Work It Takes**
Clearing column $k$ of an $n \times n$ matrix updates an $(n - k) \times (n - k)$ block, one multiply and one subtract per entry: about $2(n-k)^2$ FLOPs. Summing over $k$:

$$
\sum_{k=1}^{n-1} 2(n - k)^2 = 2\sum_{j=1}^{n-1} j^2 \approx 2\cdot\frac{n^3}{3} = \frac{2}{3}n^3.
$$

Back substitution is only about $n^2$ FLOPs. For $n = 1000$ that is roughly $6.7 \times 10^8$ FLOPs, well under a second on any laptop. Compare Cramer's rule with cofactor determinants, which costs on the order of $n!$ operations, astronomically more ([[Determinants]]).

## ***How We Got Here***
---
*The method is about 2,000 years old; the name "Gaussian" is much younger than the method.*

| When | Step | Source |
|---|---|---|
| Before 200 AD | The Chinese *Nine Chapters on the Mathematical Art* (chapter 8) solves systems by elimination; Liu Hui comments on it in the 3rd century | [Grcar, 2011](https://arxiv.org/abs/0907.2397v3) |
| 1673 to 1707 | Newton lectures on algebra at Cambridge from 1673; the notes, published in 1707 as *Arithmetica Universalis*, describe the elimination process | [Grcar](https://arxiv.org/abs/0907.2397v3) |
| 1809 to 1810 | Gauss uses elimination in his least-squares work and devises a compact notation for it; Legendre calls the method "ordinary" and Gauss calls it "common" | [Grcar](https://arxiv.org/abs/0907.2397v3) |
| 1800s to 1900s | Professional human "computers" adopt Gauss's notation, turning elimination into a fixed sequence of arithmetic steps | [Grcar](https://arxiv.org/abs/0907.2397v3) |
| First half of the 1900s | Banachiewicz, Dwyer, and von Neumann and Goldstine recast elimination in matrix form, the $A = LU$ view | [Grcar](https://arxiv.org/abs/0907.2397v3) |

## ***Worked Examples***
---
*Follow Example 1 line by line with pencil and paper. It is the template for everything.*

#### **Example 1 Three by Three**
Augmented matrix:

$$
\left[\begin{array}{ccc|c} 1 & 2 & 1 & 2 \\ 3 & 8 & 1 & 12 \\ 0 & 4 & 1 & 2 \end{array}\right]
$$

**Column 1.** Pivot $= 1$. Multiplier for row 2: $\ell_{21} = 3/1 = 3$. Row 2 $-$ 3 Row 1: $(3 - 3,\ 8 - 6,\ 1 - 3 \mid 12 - 6) = (0, 2, -2 \mid 6)$. Row 3 already has a 0, so $\ell_{31} = 0$.

$$
\left[\begin{array}{ccc|c} 1 & 2 & 1 & 2 \\ 0 & 2 & -2 & 6 \\ 0 & 4 & 1 & 2 \end{array}\right]
$$

**Column 2.** Pivot $= 2$. Multiplier $\ell_{32} = 4/2 = 2$. Row 3 $-$ 2 Row 2: $(0,\ 4 - 4,\ 1 - (-4) \mid 2 - 12) = (0, 0, 5 \mid -10)$.

$$
\left[\begin{array}{ccc|c} 1 & 2 & 1 & 2 \\ 0 & 2 & -2 & 6 \\ 0 & 0 & 5 & -10 \end{array}\right]
\qquad \text{pivots } 1, 2, 5.
$$

**Back substitution.**
- Row 3: $5z = -10 \Rightarrow z = -2$.
- Row 2: $2y - 2z = 6 \Rightarrow 2y + 4 = 6 \Rightarrow y = 1$.
- Row 1: $x + 2y + z = 2 \Rightarrow x + 2 - 2 = 2 \Rightarrow x = 2$.

**Check in the original equations:** $2 + 2 - 2 = 2$ ✓, $6 + 8 - 2 = 12$ ✓, $4 - 2 = 2$ ✓.

#### **Example 2 No Solution**
$$
\begin{aligned} x + y &= 1 \\ 2x + 2y &= 3 \end{aligned}
\quad\xrightarrow{\text{Row 2} - 2\,\text{Row 1}}\quad
\begin{aligned} x + y &= 1 \\ 0 &= 1 \end{aligned}
$$

The second row says $0 = 1$: impossible. The lines $x + y = 1$ and $x + y = 1.5$ are parallel. In the column picture, both columns are multiples of $(1, 2)$, and $b = (1, 3)$ is not on that line.

#### **Example 3 Infinitely Many Solutions**
Change $b$ to $(1, 2)$. Elimination gives $x + y = 1$ and $0 = 0$. There is one pivot (in the $x$ column), so $y$ is **free**. Every solution is $x = 1 - y$ for any $y$, that is,

$$
\begin{bmatrix} x \\ y \end{bmatrix} = \begin{bmatrix} 1 \\ 0 \end{bmatrix} + y\begin{bmatrix} -1 \\ 1 \end{bmatrix}.
$$

One particular solution plus any multiple of a direction that $A$ sends to zero. That structure, "particular plus null space", holds for every system ([[Rank and the Four Fundamental Subspaces]]).

#### **Example 4 A Row Swap**
$$
\begin{aligned} 0x + 2y &= 4 \\ 3x + y &= 5 \end{aligned}
$$

The first pivot position holds 0. Swap the rows: $3x + y = 5$, $2y = 4$. Now it is already triangular: $y = 2$, then $3x + 2 = 5 \Rightarrow x = 1$.

## ***Common Mistakes***
---
*Arithmetic slips are the main risk. Check every answer in the original equations.*

- **Forgetting the right-hand side.** Every row operation applies to the whole augmented row, including $b$.
- **Using the wrong multiplier sign.** The multiplier is $\ell = (\text{entry to eliminate}) / (\text{pivot})$, and you *subtract* $\ell$ times the pivot row.
- **Calling 0 a pivot.** A pivot is nonzero by definition. If the diagonal entry is 0, swap or declare that column pivot-free.
- **Concluding "no solution" from a $0 = 0$ row.** That row means a redundant equation, which leads to infinitely many solutions (if no other row is contradictory).

## ***Exercises***
---
*Answers are folded.*

1. Solve $2x + y = 5$, $x - y = 1$ by elimination, then check with the column picture.
2. Solve $x + y + z = 6$, $x + 2y + 3z = 14$, $x + 3y + 6z = 25$. Give the pivots.
3. For which $c$ does $x + 2y = 3$, $2x + 4y = c$ have a solution? How many?
4. Count the FLOPs to eliminate a $4 \times 4$ matrix with the formula $\sum 2(n-k)^2$.

> [!NOTE]- Answers
> 1. Row 2 $- \tfrac12$Row 1: $-\tfrac32 y = 1 - \tfrac52 = -\tfrac32$, so $y = 1$, then $x = 2$. Columns: $2(2, 1) + 1(1, -1) = (5, 1)$. ✓
> 2. Subtract Row 1 from rows 2 and 3: $(0, 1, 2 \mid 8)$, $(0, 2, 5 \mid 19)$. Row 3 $- 2$Row 2: $(0, 0, 1 \mid 3)$. So $z = 3$, $y = 8 - 6 = 2$, $x = 6 - 2 - 3 = 1$. Pivots $1, 1, 1$.
> 3. Row 2 $- 2$Row 1: $0 = c - 6$. Only $c = 6$ works, and then there are infinitely many solutions ($x = 3 - 2y$).
> 4. $k = 1,2,3$: $2(9 + 4 + 1) = 28$ FLOPs (multiply-subtract pairs on the matrix only).

## ***Resources***
---
*Strang's lectures 1 and 2 are the classic presentation. Grcar's paper is a readable history.*

- [MIT 18.06SC, Lectures 1 and 2](https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011): geometry of linear equations, and elimination with matrices.
- [Gilbert Strang, Lecture Notes for Linear Algebra (2021)](https://math.mit.edu/~gs/LectureNotes/): Part 2, "Solving Linear Equations Ax = b".
- [Interactive Linear Algebra](https://textbooks.math.gatech.edu/ila/): chapter 1, row reduction and parametric forms of solution sets.
- [Joseph Grcar, How Ordinary Elimination Became Gaussian Elimination](https://arxiv.org/abs/0907.2397v3): *Historia Mathematica*, 2011.

## ***Related Notes***
---
*Elimination, written as matrices, becomes the LU factorization that every solver library uses.*

- [[Matrix Multiplication]] — Previous note.
- [[Matrix Inverse]] — Next note. Elimination run to the end computes $A^{-1}$.
- [[LU Factorization]] — Elimination recorded as $A = LU$.
- [[Rank and the Four Fundamental Subspaces]] — Free variables and the complete solution in general.
- [[Dense LU and Cholesky Factorization on GPUs]] — Elimination at scale.
- [[Sparse Triangular Solve Kernels]] — Back substitution when most entries are zero.
