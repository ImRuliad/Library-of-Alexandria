---
tags:
  - linear-algebra
  - solving-linear-systems
  - lu-factorization
  - pivoting
  - elementary-matrices
status: complete
sources:
  - https://math.mit.edu/~gs/LectureNotes/
  - https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011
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
    - [[#Elimination Steps Are Matrices|Elimination Steps Are Matrices]]
    - [[#Why the Multipliers Land Directly in L|Why the Multipliers Land Directly in L]]
    - [[#Solving with LU|Solving with LU]]
    - [[#Row Exchanges and PA = LU|Row Exchanges and PA = LU]]
    - [[#Why Pivot Even When You Do Not Have To|Why Pivot Even When You Do Not Have To]]
    - [[#LDU and Cholesky|LDU and Cholesky]]
- [[#Worked Examples|Worked Examples]]
- [[#Common Mistakes|Common Mistakes]]
- [[#Exercises|Exercises]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Gaussian elimination secretly factors $A$ into a lower triangular matrix $L$ times an upper triangular matrix $U$. $U$ is what elimination leaves behind; $L$ records the multipliers you used. Once you have $A = LU$, every new right-hand side costs only two cheap triangular solves.*

- **$A = LU$:** $U$ = the upper triangular result of elimination; $L$ = lower triangular, 1s on the diagonal, multiplier $\ell_{ij}$ in position $(i,j)$.
- **Solve $Ax = b$:** forward substitution $Lc = b$, then back substitution $Ux = c$. About $2n^2$ FLOPs after factoring.
- **Cost of factoring:** about $\tfrac23 n^3$ FLOPs, once.
- **Row swaps:** in general $PA = LU$ with a permutation matrix $P$. Software always swaps to put the largest available entry in the pivot position (partial pivoting), for accuracy.
- **Symmetric positive definite $A$:** $A = LL^\top$ (Cholesky), half the work.
- **Prerequisites:** [[Linear Systems and Gaussian Elimination]], [[Matrix Inverse]]. **Next:** [[Vector Spaces and Subspaces]].

## ***The Problem***
---
*A simulation or a design loop solves $Ax = b$ with the same $A$ and thousands of different $b$s. Re-running elimination from scratch every time wastes $\tfrac23 n^3$ FLOPs per solve. We want to do the expensive part once and reuse it.*

The expensive part of elimination depends only on $A$: choosing pivots and multipliers. The right-hand side just goes along for the ride. LU separates the two: factor once ($O(n^3)$), then solve each $b$ in $O(n^2)$. For $n = 10{,}000$, that is roughly $7 \times 10^{11}$ FLOPs once, then $2 \times 10^8$ per right-hand side.

## ***Intuition***
---
*Elimination turns $A$ into $U$ by subtracting multiples of rows. To go back from $U$ to $A$, add those multiples back. The matrix that "adds them back" is $L$.*

In the example from [[Linear Systems and Gaussian Elimination]], we subtracted 3 Row 1 from Row 2, then 2 (new) Row 2 from Row 3. Read in reverse: Row 3 of $A$ is Row 3 of $U$ plus 2 times Row 2 of the middle stage, and so on. $L$ simply stores the 3 and the 2 in the positions where they were used.

## ***Derivations***
---
*We write each elimination step as a matrix, multiply them, and see why the result is so simple.*

#### **Elimination Steps Are Matrices**
"Subtract $\ell$ times row $j$ from row $i$" is multiplication on the left by $E_{ij}$, the identity with $-\ell$ in position $(i, j)$. Example in $3\times 3$, subtract 3 Row 1 from Row 2:

$$
E_{21} = \begin{bmatrix} 1 & 0 & 0 \\ -3 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix},
\qquad
E_{21}\begin{bmatrix} \text{row } 1 \\ \text{row } 2 \\ \text{row } 3\end{bmatrix} = \begin{bmatrix} \text{row } 1 \\ \text{row } 2 - 3\,\text{row } 1 \\ \text{row } 3\end{bmatrix}.
$$

(Use the row picture of [[Matrix Multiplication]]: row 2 of $E_{21}A$ is $(-3, 1, 0)A = -3\,\text{row}_1 + \text{row}_2$.)

Its inverse adds the row back: $E_{21}^{-1}$ has $+3$ in position $(2,1)$.

Elimination on a $3 \times 3$ matrix (no swaps) is $E_{32}E_{31}E_{21}A = U$. Multiply both sides on the left by the inverses in reverse order:

$$
A = E_{21}^{-1}E_{31}^{-1}E_{32}^{-1}\,U = L\,U.
$$

#### **Why the Multipliers Land Directly in L**
Each $E_{ij}^{-1}$ is the identity plus $\ell_{ij}$ in one spot below the diagonal. Multiply them in the order $E_{21}^{-1}E_{31}^{-1}E_{32}^{-1}$:

$$
\begin{bmatrix} 1 & & \\ \ell_{21} & 1 & \\ & & 1 \end{bmatrix}
\begin{bmatrix} 1 & & \\ & 1 & \\ \ell_{31} & & 1 \end{bmatrix}
\begin{bmatrix} 1 & & \\ & 1 & \\ & \ell_{32} & 1 \end{bmatrix}
=
\begin{bmatrix} 1 & 0 & 0 \\ \ell_{21} & 1 & 0 \\ \ell_{31} & \ell_{32} & 1 \end{bmatrix}.
$$

No products of multipliers appear. The reason: when the rightmost factor acts first, it adds $\ell_{32}$ times row 2 into row 3, but row 2 of the identity-like matrix it acts on has nothing in column 1 yet, so nothing mixes. *In plain English: $L$ is just the multipliers written down in their positions.* (The other order, $E_{32}E_{31}E_{21}$, does mix them, which is why we write $A = LU$ and not $L^{-1}A = U$ with $L^{-1}$ stored.)

#### **Solving with LU**
$Ax = b$ becomes $L(Ux) = b$. Name $c = Ux$ and solve two triangular systems:

1. **Forward substitution:** $Lc = b$. The first equation gives $c_1$, the second gives $c_2$ using $c_1$, and so on downward.
2. **Back substitution:** $Ux = c$. Solve from the bottom up.

Each triangular solve costs about $n^2$ FLOPs. Forward substitution with $L$ does exactly what elimination would have done to $b$; $c$ is the right-hand side you saw at the end of elimination.

**Cost of factoring.** Step $k$ updates an $(n-k)\times(n-k)$ block with a multiply and subtract per entry, so the total is $\sum_k 2(n-k)^2 \approx \tfrac23 n^3$ FLOPs, the same count as elimination (it is the same work).

#### **Row Exchanges and PA = LU**
If a zero appears in a pivot position, swap rows. A **permutation matrix** $P$ is the identity with its rows reordered; $PA$ reorders the rows of $A$ the same way. Do all the swaps first (in principle) and then eliminate with no swaps:

$$
PA = LU.
$$

Every invertible matrix has such a factorization. Example: $A = \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$ has no LU (the first pivot is 0), but $P = \begin{bmatrix} 0 & 1 \\ 1 & 0\end{bmatrix}$ gives $PA = \begin{bmatrix} 1 & 1 \\ 0 & 1\end{bmatrix} = I \cdot U$.

#### **Why Pivot Even When You Do Not Have To**
In exact arithmetic any nonzero pivot works. In floating point, a tiny pivot creates huge multipliers that wipe out information. Trefethen and Bau's example (lecture 20 of [Numerical Linear Algebra](https://people.maths.ox.ac.uk/trefethen/text.html)) with $\varepsilon = 10^{-20}$:

$$
A = \begin{bmatrix} \varepsilon & 1 \\ 1 & 1 \end{bmatrix},
\quad
L = \begin{bmatrix} 1 & 0 \\ 10^{20} & 1 \end{bmatrix},
\quad
U = \begin{bmatrix} \varepsilon & 1 \\ 0 & 1 - 10^{20} \end{bmatrix}.
$$

In double precision $1 - 10^{20}$ rounds to $-10^{20}$, so the computed $\tilde U$ has $-10^{20}$ in the corner. Then $L\tilde U = \begin{bmatrix} \varepsilon & 1 \\ 1 & 0 \end{bmatrix}$. The entry $a_{22} = 1$ has been lost completely, and solving with these factors gives garbage.

**Partial pivoting** fixes this: at each step, swap up the row whose entry in the pivot column has the largest absolute value. Then every multiplier satisfies $|\ell_{ij}| \le 1$. Here it swaps the rows first, the pivot is 1, the multiplier is $\varepsilon$, and everything is accurate. This is what LAPACK's `getrf`, `numpy.linalg.solve` and cuSOLVER do by default.

#### **LDU and Cholesky**
Divide each row of $U$ by its pivot to get $U = DU'$, with $D$ the diagonal matrix of pivots and $U'$ having 1s on the diagonal: $A = LDU'$. If $A$ is symmetric, then $U' = L^\top$, so $A = LDL^\top$. If in addition all pivots are positive (the matrix is **positive definite**, see [[Symmetric Matrices and Positive Definiteness]]), set $R = \sqrt{D}\,L^\top$ to get

$$
A = R^\top R \quad (\text{Cholesky}),
$$

with about $\tfrac13 n^3$ FLOPs, half of LU, and no pivoting needed.

## ***Worked Examples***
---
*Example 1 uses the same matrix as the elimination note, so you can compare.*

#### **Example 1 Factor and Solve**
$$
A = \begin{bmatrix} 1 & 2 & 1 \\ 3 & 8 & 1 \\ 0 & 4 & 1 \end{bmatrix}.
$$

Elimination used $\ell_{21} = 3$, $\ell_{31} = 0$, $\ell_{32} = 2$ and ended with pivots 1, 2, 5:

$$
L = \begin{bmatrix} 1 & 0 & 0 \\ 3 & 1 & 0 \\ 0 & 2 & 1 \end{bmatrix},
\qquad
U = \begin{bmatrix} 1 & 2 & 1 \\ 0 & 2 & -2 \\ 0 & 0 & 5 \end{bmatrix}.
$$

**Check $LU = A$ row by row** (row $i$ of $LU$ is a combination of the rows of $U$ with weights from row $i$ of $L$):
- Row 1: $1\cdot(1, 2, 1) = (1, 2, 1)$ ✓
- Row 2: $3\cdot(1,2,1) + 1\cdot(0, 2, -2) = (3, 8, 1)$ ✓
- Row 3: $0\cdot(1,2,1) + 2\cdot(0,2,-2) + 1\cdot(0,0,5) = (0, 4, 1)$ ✓

**Solve $Ax = b$ with $b = (2, 12, 2)$.** Forward, $Lc = b$:
- $c_1 = 2$
- $3c_1 + c_2 = 12 \Rightarrow c_2 = 6$
- $2c_2 + c_3 = 2 \Rightarrow c_3 = -10$

So $c = (2, 6, -10)$, exactly the right side we had after elimination. Back, $Ux = c$: $5z = -10 \Rightarrow z = -2$; $2y - 2z = 6 \Rightarrow y = 1$; $x + 2y + z = 2 \Rightarrow x = 2$. Answer $(2, 1, -2)$. ✓

**A second right-hand side for free.** $b' = (1, 3, 4)$: $c = (1,\ 3 - 3,\ 4 - 0) = (1, 0, 4)$. Then $z = 4/5$, $2y = 0 + 2z \Rightarrow y = 4/5$, $x = 1 - 2y - z = 1 - 8/5 - 4/5 = -7/5$. Check row 2 of $A$: $3(-7/5) + 8(4/5) + 4/5 = (-21 + 32 + 4)/5 = 3$. ✓

#### **Example 2 A 2 by 2 by Hand**
$A = \begin{bmatrix} 4 & 3 \\ 6 & 3 \end{bmatrix}$. Multiplier $\ell_{21} = 6/4 = 1.5$. Row 2 $- 1.5$Row 1 $= (0,\ 3 - 4.5) = (0, -1.5)$.

$$
A = \begin{bmatrix} 1 & 0 \\ 1.5 & 1 \end{bmatrix}\begin{bmatrix} 4 & 3 \\ 0 & -1.5 \end{bmatrix}.
$$

Check row 2: $1.5(4, 3) + (0, -1.5) = (6, 3)$. ✓

#### **Example 3 Partial Pivoting Chooses the Order**
$A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$. Partial pivoting compares $|1|$ and $|3|$ in column 1 and swaps:

$$
PA = \begin{bmatrix} 3 & 4 \\ 1 & 2 \end{bmatrix} = \begin{bmatrix} 1 & 0 \\ \tfrac13 & 1 \end{bmatrix}\begin{bmatrix} 3 & 4 \\ 0 & \tfrac23 \end{bmatrix}.
$$

The multiplier is $\tfrac13$, below 1 in size as promised. Check row 2: $\tfrac13(3,4) + (0, \tfrac23) = (1, \tfrac43 + \tfrac23) = (1, 2)$. ✓

## ***Common Mistakes***
---
*Signs and orders are where LU goes wrong.*

- **Storing $-\ell$ in $L$.** Elimination *subtracts* $\ell$ times a row; $L$ holds $+\ell$ (it adds the rows back).
- **Forgetting $P$ when solving.** With $PA = LU$, solve $LUx = Pb$: permute $b$ first.
- **Assuming every matrix has an $LU$ without swaps.** $\begin{bmatrix} 0 & 1 \\ 1 & 0\end{bmatrix}$ does not.
- **Reusing $L$ and $U$ after changing $A$.** The factors belong to one matrix.

## ***Exercises***
---
*Answers are folded.*

1. Find $L$ and $U$ for $A = \begin{bmatrix} 2 & 1 & 1 \\ 4 & 3 & 3 \\ 8 & 7 & 9 \end{bmatrix}$.
2. Use your factors to solve $Ax = (4, 10, 24)$.
3. Write $A = \begin{bmatrix} 2 & 4 \\ 4 & 11 \end{bmatrix}$ as $LDL^\top$ and as $R^\top R$.
4. How many FLOPs, roughly, to factor a $3000 \times 3000$ matrix and then solve for 100 right-hand sides?

> [!NOTE]- Answers
> 1. $\ell_{21} = 2$, $\ell_{31} = 4$: rows become $(0, 1, 1)$ and $(0, 3, 5)$. Then $\ell_{32} = 3$: row 3 becomes $(0,0,2)$. $L = \begin{bmatrix} 1&0&0\\2&1&0\\4&3&1\end{bmatrix}$, $U = \begin{bmatrix} 2&1&1\\0&1&1\\0&0&2\end{bmatrix}$.
> 2. $Lc = b$: $c = (4,\ 10 - 8,\ 24 - 16 - 6) = (4, 2, 2)$. $Ux = c$: $z = 1$, $y = 2 - 1 = 1$, $2x = 4 - 1 - 1 \Rightarrow x = 1$. So $x = (1, 1, 1)$.
> 3. $\ell_{21} = 2$, second pivot $11 - 8 = 3$. $A = \begin{bmatrix}1&0\\2&1\end{bmatrix}\begin{bmatrix}2&0\\0&3\end{bmatrix}\begin{bmatrix}1&2\\0&1\end{bmatrix}$. $R = \begin{bmatrix}\sqrt2 & 2\sqrt2 \\ 0 & \sqrt3 \end{bmatrix}$; check $R^\top R$ entry (2,2): $8 + 3 = 11$.
> 4. $\tfrac23(3000)^3 = 1.8\times10^{10}$ to factor, plus $100 \cdot 2\cdot 3000^2 = 1.8 \times 10^9$ to solve: about $2 \times 10^{10}$.

## ***Resources***
---
*Strang's lecture 4 for the algebra, Trefethen and Bau lectures 20 to 22 for pivoting and stability.*

- [MIT 18.06SC, Lecture 4: Factorization into A = LU](https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011).
- [Gilbert Strang, Lecture Notes for Linear Algebra (2021)](https://math.mit.edu/~gs/LectureNotes/): Part 2, "Elimination and factorization A = LU" and "Row exchanges and permutations".
- [Trefethen and Bau, Numerical Linear Algebra](https://people.maths.ox.ac.uk/trefethen/text.html): lectures on Gaussian elimination, pivoting, stability and Cholesky.
- [Joseph Grcar, How Ordinary Elimination Became Gaussian Elimination](https://arxiv.org/abs/0907.2397v3): how the matrix form $A = LU$ emerged in the 20th century.

## ***Related Notes***
---
*LU and Cholesky are what dense solvers run; the GPU folder covers how.*

- [[Matrix Inverse]] — Previous note.
- [[Vector Spaces and Subspaces]] — Next note. From computing to structure.
- [[Symmetric Matrices and Positive Definiteness]] — When Cholesky applies.
- [[Conditioning and Numerical Stability]] — Why pivoting matters, in general.
- [[Dense LU and Cholesky Factorization on GPUs]] — Blocked, pivoted LU on GPUs.
- [[Batched Small-Matrix Linear Algebra]] — Thousands of tiny LU factorizations at once.
- [[Level-Scheduled Sparse LU Inside One Thread Block]] — LU when most entries are zero.
- [[Task-Based Runtimes for Dense Linear Algebra]] — Scheduling the tiles of a big factorization.
