---
tags:
  - linear-algebra
  - solving-linear-systems
  - inverse
  - gauss-jordan
status: complete
sources:
  - https://math.mit.edu/~gs/LectureNotes/
  - https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011
  - https://textbooks.math.gatech.edu/ila/
  - https://people.maths.ox.ac.uk/trefethen/text.html
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Intuition|Intuition]]
- [[#Definitions|Definitions]]
- [[#Derivations|Derivations]]
    - [[#When an Inverse Cannot Exist|When an Inverse Cannot Exist]]
    - [[#The 2 by 2 Formula|The 2 by 2 Formula]]
    - [[#Gauss-Jordan Elimination|Gauss-Jordan Elimination]]
    - [[#Inverse of a Product|Inverse of a Product]]
    - [[#Equivalent Tests for Invertibility|Equivalent Tests for Invertibility]]
- [[#Why You Rarely Compute an Inverse|Why You Rarely Compute an Inverse]]
- [[#Worked Examples|Worked Examples]]
- [[#Common Mistakes|Common Mistakes]]
- [[#Exercises|Exercises]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*The inverse $A^{-1}$ undoes $A$: if $A$ sends $x$ to $b$, then $A^{-1}$ sends $b$ back to $x$. It exists exactly when $A$ is square and loses no information, meaning elimination finds $n$ pivots.*

- **Definition:** $A^{-1}A = I$ and $AA^{-1} = I$. Only square matrices can have one.
- **Exists iff** any of: $n$ nonzero pivots; $Ax = 0$ only for $x = 0$; columns independent; $\det A \neq 0$.
- **$2 \times 2$:** $\begin{bmatrix} a & b \\ c & d \end{bmatrix}^{-1} = \dfrac{1}{ad - bc}\begin{bmatrix} d & -b \\ -c & a \end{bmatrix}$.
- **Compute it** by Gauss-Jordan: row reduce $[A \mid I]$ to $[I \mid A^{-1}]$.
- **Products reverse:** $(AB)^{-1} = B^{-1}A^{-1}$.
- **In practice** solve $Ax = b$ with elimination ([[LU Factorization]]) instead of forming $A^{-1}$. It is about 3 times cheaper and more accurate.
- **Prerequisites:** [[Linear Systems and Gaussian Elimination]]. **Next:** [[LU Factorization]].

## ***The Problem***
---
*Elimination solves $Ax = b$ for one $b$. Sometimes you want a formula for the solution as a function of $b$, or you want to reason about "undoing" a transformation. The inverse is that formula.*

A camera transform $A$ maps world coordinates to screen coordinates. Picking an object with the mouse needs the reverse map, screen to world. A cryptographic Hill cipher multiplies blocks of letters by a matrix; decryption multiplies by the inverse. In algebra, writing $x = A^{-1}b$ makes it easy to see how the solution depends on $b$ (it is linear in $b$) even if you never compute $A^{-1}$ numerically.

## ***Intuition***
---
*A transformation can be undone only if it does not squash anything. If two different inputs land on the same output, nothing can tell them apart afterwards.*

- A rotation is invertible: rotate back.
- A scaling by 2 is invertible: scale by $\tfrac12$.
- Projection onto the $x$-axis is **not** invertible: $(3, 5)$ and $(3, -1)$ both land on $(3, 0)$, and there is no way to recover which one you started from. It squashes the plane onto a line.

So the question "is $A$ invertible?" is the question "does $A$ squash some nonzero direction down to zero?"

## ***Definitions***
---
*One definition plus a fact about square matrices.*

An $n \times n$ matrix $A$ is **invertible** (or **nonsingular**) if there is a matrix $A^{-1}$ with

$$
A^{-1}A = I \qquad\text{and}\qquad AA^{-1} = I.
$$

A matrix with no inverse is **singular**. Facts:
- **The inverse is unique.** If $BA = I$ and $AC = I$, then $B = BI = B(AC) = (BA)C = IC = C$.
- **For square matrices, one side is enough.** If $BA = I$ then automatically $AB = I$. (Reason: $BA = I$ means $Ax = 0 \Rightarrow x = BAx = 0$, so $A$ has $n$ pivots, so $A$ has a two-sided inverse, which by uniqueness is $B$.)
- **Solving:** if $A$ is invertible, $Ax = b$ has exactly one solution, $x = A^{-1}b$. Multiply both sides of $Ax = b$ on the left by $A^{-1}$.

## ***Derivations***
---
*We derive when an inverse exists, a formula for $2\times2$, an algorithm for $n \times n$, and the product rule.*

#### **When an Inverse Cannot Exist**
Suppose $Ax = 0$ for some $x \neq 0$. If $A^{-1}$ existed, then $x = A^{-1}Ax = A^{-1}0 = 0$, a contradiction. So:

$$
\text{if a nonzero } x \text{ has } Ax = 0, \text{ then } A \text{ is singular}.
$$

Example: $A = \begin{bmatrix} 1 & 2 \\ 2 & 4\end{bmatrix}$ has $A(2, -1) = (0, 0)$. Singular. Its second column is twice its first, so $2\cdot(\text{col }1) - 1\cdot(\text{col }2) = 0$.

#### **The 2 by 2 Formula**
Look for $X$ with $AX = I$, where $A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$. Try the guess $X = \begin{bmatrix} d & -b \\ -c & a\end{bmatrix}$ (swap the diagonal, negate the off-diagonal):

$$
\begin{bmatrix} a & b \\ c & d \end{bmatrix}\begin{bmatrix} d & -b \\ -c & a\end{bmatrix} = \begin{bmatrix} ad - bc & -ab + ba \\ cd - dc & -cb + da\end{bmatrix} = (ad - bc)\,I.
$$

So dividing by the number $ad - bc$ gives the inverse, as long as that number is not zero:

$$
A^{-1} = \frac{1}{ad - bc}\begin{bmatrix} d & -b \\ -c & a \end{bmatrix}, \qquad ad - bc \ne 0.
$$

The number $ad - bc$ is the **determinant**. When it is zero, the columns $(a, c)$ and $(b, d)$ are parallel and $A$ squashes the plane onto a line ([[Determinants]]).

#### **Gauss-Jordan Elimination**
$AX = I$ is really $n$ systems at once: column $j$ of $X$ solves $Ax_j = e_j$. Solve them all together by row reducing the wide matrix $[A \mid I]$. Row operations that turn $A$ into $I$ turn $I$ into $A^{-1}$:

$$
[\,A \mid I\,] \;\xrightarrow{\text{row operations}}\; [\,I \mid A^{-1}\,].
$$

*Why it works:* each row operation is multiplication on the left by an **elementary matrix** $E$ (for example, "subtract 3 times row 1 from row 2" is $I$ with a $-3$ in position $(2,1)$). If the sequence $E_k \cdots E_2 E_1$ turns $A$ into $I$, then $E_k\cdots E_1 A = I$, so $E_k \cdots E_1 = A^{-1}$. Applying the same sequence to the right half gives $E_k \cdots E_1 I = A^{-1}$.

If elimination runs out of pivots before reaching $I$, $A$ is singular.

#### **Inverse of a Product**
If $A$ and $B$ are invertible $n \times n$ matrices, then

$$
(AB)^{-1} = B^{-1}A^{-1}.
$$

Check: $(AB)(B^{-1}A^{-1}) = A(BB^{-1})A^{-1} = AIA^{-1} = AA^{-1} = I$. *In plain English: to undo "do $B$, then $A$", first undo $A$, then undo $B$.* Similarly $(A^\top)^{-1} = (A^{-1})^\top$, by transposing $AA^{-1} = I$.

#### **Equivalent Tests for Invertibility**
For a square $n \times n$ matrix $A$, these statements are all true together or all false together. This list grows as later notes add to it.

1. $A$ is invertible.
2. Elimination produces $n$ nonzero pivots (possibly after row swaps).
3. $Ax = 0$ has only the solution $x = 0$.
4. $Ax = b$ has exactly one solution for every $b$.
5. The columns of $A$ are linearly independent ([[Linear Independence, Basis and Dimension]]).
6. The columns of $A$ span $\mathbb{R}^n$.
7. $\operatorname{rank} A = n$ ([[Rank and the Four Fundamental Subspaces]]).
8. $\det A \neq 0$ ([[Determinants]]).
9. $0$ is not an eigenvalue of $A$ ([[Eigenvalues and Eigenvectors]]).

The chain 2 → 3 → 4 is elimination: with $n$ pivots, back substitution produces exactly one answer for any right-hand side. 3 → 2: if a column had no pivot, its variable would be free, and setting it to 1 would give a nonzero solution of $Ax = 0$.

## ***Why You Rarely Compute an Inverse***
---
*Numerical software almost never forms $A^{-1}$. To solve $Ax = b$, it factors $A$ and solves triangular systems.*

- **Cost:** computing $A^{-1}$ costs about $2n^3$ FLOPs; then $A^{-1}b$ is another $2n^2$. Factoring $A = LU$ costs about $\tfrac23 n^3$, then two triangular solves cost $2n^2$. So the inverse route is about 3 times more expensive.
- **Accuracy:** in floating-point, $x = A^{-1}b$ is usually less accurate than the solution from LU with partial pivoting, especially when $A$ is ill-conditioned ([[Conditioning and Numerical Stability]]; Trefethen and Bau make the same point in their [Numerical Linear Algebra](https://people.maths.ox.ac.uk/trefethen/text.html)).
- **Sparsity:** if $A$ is sparse (mostly zeros), $A^{-1}$ is usually dense. A sparse $10^6 \times 10^6$ matrix fits in memory; its inverse, with $10^{12}$ entries, does not ([[Sparse Linear Algebra on GPUs]]).

In code: `np.linalg.solve(A, b)`, not `np.linalg.inv(A) @ b`.

## ***Worked Examples***
---
*Example 2 is long. It is worth doing once fully by hand.*

#### **Example 1 A 2 by 2 Inverse**
$A = \begin{bmatrix} 2 & 1 \\ 5 & 3\end{bmatrix}$. Determinant $ad - bc = 6 - 5 = 1$. So

$$
A^{-1} = \frac{1}{1}\begin{bmatrix} 3 & -1 \\ -5 & 2 \end{bmatrix}.
$$

Check: $\begin{bmatrix} 2 & 1 \\ 5 & 3\end{bmatrix}\begin{bmatrix} 3 & -1 \\ -5 & 2 \end{bmatrix} = \begin{bmatrix} 6 - 5 & -2 + 2 \\ 15 - 15 & -5 + 6\end{bmatrix} = I$. ✓

Use it: the solution of $Ax = (4, 11)$ is $A^{-1}(4, 11) = (12 - 11,\ -20 + 22) = (1, 2)$. Check: $2 + 2 = 4$, $5 + 6 = 11$. ✓

#### **Example 2 Gauss-Jordan on a 3 by 3**
$$
K = \begin{bmatrix} 2 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 2 \end{bmatrix}
$$

(This matrix shows up whenever you discretize a second derivative, for example heat flow along a rod.)

Start with $[K \mid I]$:

$$
\left[\begin{array}{ccc|ccc} 2 & -1 & 0 & 1 & 0 & 0 \\ -1 & 2 & -1 & 0 & 1 & 0 \\ 0 & -1 & 2 & 0 & 0 & 1 \end{array}\right]
$$

**Down: clear below the pivots.** Row 2 $+ \tfrac12$Row 1 (multiplier $-\tfrac12$):

$$
\left[\begin{array}{ccc|ccc} 2 & -1 & 0 & 1 & 0 & 0 \\ 0 & \tfrac32 & -1 & \tfrac12 & 1 & 0 \\ 0 & -1 & 2 & 0 & 0 & 1 \end{array}\right]
$$

Row 3 $+ \tfrac23$Row 2: entry $(3,3)$ becomes $2 - \tfrac23 = \tfrac43$; right side becomes $(\tfrac13, \tfrac23, 1)$:

$$
\left[\begin{array}{ccc|ccc} 2 & -1 & 0 & 1 & 0 & 0 \\ 0 & \tfrac32 & -1 & \tfrac12 & 1 & 0 \\ 0 & 0 & \tfrac43 & \tfrac13 & \tfrac23 & 1 \end{array}\right]
\qquad\text{pivots } 2, \tfrac32, \tfrac43.
$$

**Up: clear above the pivots.** Row 2 $+ \tfrac34$Row 3: entry $(2,3)$ becomes 0; right side $(\tfrac12 + \tfrac14,\ 1 + \tfrac12,\ \tfrac34) = (\tfrac34, \tfrac32, \tfrac34)$.

Row 1 $+ \tfrac23$Row 2: entry $(1,2)$ becomes 0; right side $(1 + \tfrac12,\ 0 + 1,\ 0 + \tfrac12) = (\tfrac32, 1, \tfrac12)$:

$$
\left[\begin{array}{ccc|ccc} 2 & 0 & 0 & \tfrac32 & 1 & \tfrac12 \\ 0 & \tfrac32 & 0 & \tfrac34 & \tfrac32 & \tfrac34 \\ 0 & 0 & \tfrac43 & \tfrac13 & \tfrac23 & 1 \end{array}\right]
$$

**Scale each row by its pivot:**

$$
K^{-1} = \begin{bmatrix} \tfrac34 & \tfrac12 & \tfrac14 \\ \tfrac12 & 1 & \tfrac12 \\ \tfrac14 & \tfrac12 & \tfrac34 \end{bmatrix} = \frac14\begin{bmatrix} 3 & 2 & 1 \\ 2 & 4 & 2 \\ 1 & 2 & 3 \end{bmatrix}.
$$

**Check** one entry of $KK^{-1}$: row 1 of $K$ times column 1 of $K^{-1}$ is $\tfrac14(2\cdot3 - 1\cdot2 + 0) = 1$. ✓ Row 2 times column 1: $\tfrac14(-3 + 4 - 1) = 0$. ✓ Notice $K$ is sparse (tridiagonal) and $K^{-1}$ is completely full.

#### **Example 3 Detecting a Singular Matrix**
$$
A = \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{bmatrix}.
$$

Row 2 $- 4$Row 1 $= (0, -3, -6)$. Row 3 $- 7$Row 1 $= (0, -6, -12)$. Row 3 $- 2$Row 2 $= (0, 0, 0)$. Only two pivots, so $A$ is singular. The nonzero $x = (1, -2, 1)$ gives $Ax = (1 - 4 + 3,\ 4 - 10 + 6,\ 7 - 16 + 9) = 0$.

## ***Common Mistakes***
---
*Inverses obey different algebra from numbers.*

- **$(AB)^{-1} = A^{-1}B^{-1}$.** Wrong order. It is $B^{-1}A^{-1}$.
- **$(A + B)^{-1} = A^{-1} + B^{-1}$.** False even for numbers: $\tfrac{1}{1 + 1} \ne 1 + 1$.
- **Inverting a non-square matrix.** A $3\times 2$ matrix cannot have a two-sided inverse. It may have a left inverse or a pseudoinverse ([[Singular Value Decomposition]]).
- **Writing $\frac{B}{A}$.** Matrix division is not defined. Write $A^{-1}B$ or $BA^{-1}$; they are usually different.

## ***Exercises***
---
*Answers are folded.*

1. Invert $\begin{bmatrix} 4 & 7 \\ 2 & 6 \end{bmatrix}$ and check.
2. For which $c$ is $\begin{bmatrix} 1 & c \\ c & 4 \end{bmatrix}$ singular?
3. Show that if $A$ is invertible then $A^2$ is invertible, and find $(A^2)^{-1}$.
4. The elementary matrix $E$ subtracts 3 times row 1 from row 2 of a $2 \times 2$ matrix. Write $E$ and $E^{-1}$.

> [!NOTE]- Answers
> 1. Determinant $24 - 14 = 10$. Inverse $\frac{1}{10}\begin{bmatrix} 6 & -7 \\ -2 & 4 \end{bmatrix}$. Check entry (1,1): $\frac{1}{10}(24 - 14) = 1$.
> 2. Determinant $4 - c^2 = 0$, so $c = 2$ or $c = -2$.
> 3. $(A^2)^{-1} = (AA)^{-1} = A^{-1}A^{-1} = (A^{-1})^2$.
> 4. $E = \begin{bmatrix} 1 & 0 \\ -3 & 1 \end{bmatrix}$, $E^{-1} = \begin{bmatrix} 1 & 0 \\ 3 & 1 \end{bmatrix}$ (add the 3 rows back).

## ***Resources***
---
*Strang's lecture 3 introduces Gauss-Jordan; Trefethen and Bau explain why solvers avoid the inverse.*

- [MIT 18.06SC, Lecture 3: Multiplication and inverse matrices](https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011).
- [Gilbert Strang, Lecture Notes for Linear Algebra (2021)](https://math.mit.edu/~gs/LectureNotes/): Part 2, "Inverse matrices" and "Elimination and inverse matrices".
- [Interactive Linear Algebra](https://textbooks.math.gatech.edu/ila/): chapter 3, the invertible matrix theorem.
- [Trefethen and Bau, Numerical Linear Algebra](https://people.maths.ox.ac.uk/trefethen/text.html): SIAM, 1997. Lectures 20 to 23 on elimination in floating point.

## ***Related Notes***
---
*The inverse is a concept you think with; LU is the tool you compute with.*

- [[Linear Systems and Gaussian Elimination]] — Previous note.
- [[LU Factorization]] — Next note. What solvers do instead of inverting.
- [[Determinants]] — The number that decides invertibility.
- [[Conditioning and Numerical Stability]] — How close to singular a matrix is, and why it matters.
- [[Dense LU and Cholesky Factorization on GPUs]] — The factorizations GPU libraries provide.
