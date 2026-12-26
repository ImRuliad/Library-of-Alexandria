---
tags:
  - linear-algebra
  - determinants-and-eigenvalues
  - determinants
  - volume
  - cofactors
status: complete
sources:
  - https://math.mit.edu/~gs/LectureNotes/
  - https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011
  - https://www.3blue1brown.com/topics/linear-algebra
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
    - [[#Three Defining Properties|Three Defining Properties]]
    - [[#Everything Else Follows|Everything Else Follows]]
    - [[#The 2 by 2 Formula from the Properties|The 2 by 2 Formula from the Properties]]
    - [[#Computing Determinants with Pivots|Computing Determinants with Pivots]]
    - [[#The Product Rule|The Product Rule]]
    - [[#Cofactor Expansion|Cofactor Expansion]]
    - [[#Cramer's Rule and the Inverse Formula|Cramer's Rule and the Inverse Formula]]
- [[#Worked Examples|Worked Examples]]
- [[#Common Mistakes|Common Mistakes]]
- [[#Exercises|Exercises]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*The determinant of a square matrix is the factor by which it scales area (2D) or volume (3D and up), with a sign that says whether it flips orientation. It is zero exactly when the matrix squashes space flat, that is, when the matrix is singular.*

- **Geometry:** $|\det A|$ = volume of the box spanned by the columns. Sign negative = orientation reversed (a mirror image).
- **Three properties define it:** $\det I = 1$; swapping two rows flips the sign; it is linear in each row separately.
- **Consequences:** $\det A = 0 \iff A$ singular; $\det(AB) = \det A\,\det B$; $\det A^\top = \det A$; $\det A^{-1} = 1/\det A$.
- **Compute it** as $\pm$(product of pivots), about $\tfrac23 n^3$ FLOPs. Never with the $n!$-term formula for big $n$.
- **$2\times2$:** $ad - bc$. **Triangular:** product of the diagonal.
- **Prerequisites:** [[LU Factorization]], [[Matrix Inverse]]. **Next:** [[Eigenvalues and Eigenvectors]].

## ***The Problem***
---
*We want a single number that says whether a matrix is invertible, and that measures how much it stretches space. The determinant is that number, and it is the key to finding eigenvalues in the next note.*

Changing variables in a double integral (polar coordinates, for instance) needs the factor by which a small square's area changes; that factor is a determinant (the Jacobian). Finding eigenvalues means finding the $\lambda$ that make $A - \lambda I$ singular; the determinant turns that into a polynomial equation.

## ***Intuition***
---
*Apply $A$ to the unit square. It becomes a parallelogram spanned by the two columns of $A$. Its area is $|\det A|$. If the columns are parallel, the parallelogram is flat, its area is zero, and $A$ is not invertible ([3Blue1Brown, The determinant](https://www.3blue1brown.com/topics/linear-algebra)).*

- Scaling by $2$ in $x$ and $3$ in $y$: area $\times 6$, $\det = 6$.
- Rotation: area unchanged, $\det = 1$.
- Shear $\begin{bmatrix}1&1\\0&1\end{bmatrix}$: same base and height, $\det = 1$.
- Reflection across the $x$-axis: area unchanged but flipped, $\det = -1$.
- Projection onto a line: area collapses, $\det = 0$.

Because every region is made of tiny squares, *every* area gets multiplied by the same factor $|\det A|$.

## ***Derivations***
---
*Instead of starting from a formula, start from three properties that "signed volume" must have. Every formula and fact then follows. This is Strang's approach ([MIT 18.06SC, lecture 18](https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011)).*

#### **Three Defining Properties**
1. **$\det I = 1$.** The unit cube has volume 1.
2. **Swapping two rows reverses the sign.** Swapping two edges of a box reverses orientation.
3. **Linear in each row separately** (others held fixed):
$$
\det\begin{bmatrix} t\,r_1 \\ r_2\end{bmatrix} = t\det\begin{bmatrix} r_1 \\ r_2\end{bmatrix},
\qquad
\det\begin{bmatrix} r_1 + r_1' \\ r_2\end{bmatrix} = \det\begin{bmatrix} r_1 \\ r_2\end{bmatrix} + \det\begin{bmatrix} r_1' \\ r_2\end{bmatrix}.
$$
Stretch one edge by $t$, volume times $t$. (Not linear in the whole matrix: $\det(2A) = 2^n\det A$.)

#### **Everything Else Follows**
4. **Two equal rows $\Rightarrow \det = 0$.** Swapping them changes nothing, but property 2 says the sign flips. So $\det = -\det$, hence $0$.
5. **Subtracting a multiple of one row from another does not change $\det$.** By linearity in row $i$:
$$
\det\begin{bmatrix} r_i - \ell r_j \\ r_j \end{bmatrix} = \det\begin{bmatrix} r_i \\ r_j\end{bmatrix} - \ell\det\begin{bmatrix} r_j \\ r_j\end{bmatrix} = \det\begin{bmatrix} r_i \\ r_j\end{bmatrix} - 0.
$$
So **elimination does not change the determinant** (apart from sign flips at row swaps).
6. **A zero row $\Rightarrow \det = 0$.** Take $t = 0$ in property 3.
7. **Triangular $\Rightarrow \det$ = product of the diagonal.** If the diagonal is nonzero, elimination (property 5) clears the off-diagonal entries without changing $\det$, leaving a diagonal matrix; then factor out each diagonal entry by property 3 and use $\det I = 1$. If a diagonal entry is zero, elimination produces a zero row, so $\det = 0$, which is also the product.
8. **$\det A = 0 \iff A$ singular.** Elimination reaches $U$ with the same determinant up to sign. $\det U$ = product of pivots, which is zero exactly when a pivot is missing.

#### **The 2 by 2 Formula from the Properties**
Split each row by linearity:

$$
\det\begin{bmatrix} a & b \\ c & d \end{bmatrix}
= \det\begin{bmatrix} a & 0 \\ c & d \end{bmatrix} + \det\begin{bmatrix} 0 & b \\ c & d \end{bmatrix}
= \det\begin{bmatrix} a & 0 \\ c & 0 \end{bmatrix} + \det\begin{bmatrix} a & 0 \\ 0 & d \end{bmatrix} + \det\begin{bmatrix} 0 & b \\ c & 0 \end{bmatrix} + \det\begin{bmatrix} 0 & b \\ 0 & d \end{bmatrix}.
$$

The first and last have a zero column, so they are singular: $0$. The second is diagonal: $ad$. The third is a row swap of $\begin{bmatrix} c & 0 \\ 0 & b\end{bmatrix}$: $-bc$. Total:

$$
\det\begin{bmatrix} a & b \\ c & d \end{bmatrix} = ad - bc.
$$

Doing the same split on an $n \times n$ matrix gives $n!$ surviving terms, one for each permutation, each a product of $n$ entries with a sign: the **big formula**. For $3\times 3$ that is 6 terms; for $20 \times 20$ about $2.4\times10^{18}$.

#### **Computing Determinants with Pivots**
From properties 5 and 7: if $PA = LU$ with $P$ made of $s$ row swaps,

$$
\det A = (-1)^s \times (\text{product of the pivots}).
$$

Cost: the elimination itself, about $\tfrac23 n^3$ FLOPs. This is how software computes determinants. (In floating point, the product of many pivots overflows or underflows easily, so libraries often return $\log|\det A|$ instead.)

#### **The Product Rule**
$$
\det(AB) = \det A\,\det B.
$$

**Geometric reason:** $B$ scales volume by $\det B$, then $A$ scales the result by $\det A$. **Proof sketch:** if $\det B = 0$, then $B$ is singular, so $AB$ is singular, and both sides are $0$. Otherwise, the function $D(A) = \det(AB)/\det B$ satisfies the three defining properties (row operations on $A$ are row operations on $AB$), and the three properties determine the determinant uniquely, so $D(A) = \det A$.

Consequences: $\det(A^{-1}) = 1/\det A$ (from $\det(AA^{-1}) = \det I = 1$), and $\det(P^{-1}AP) = \det A$ (similar matrices share a determinant). Also $\det A^\top = \det A$ (from $A = LU$, $\det L = 1$ and $\det U^\top = \det U$ since both are triangular), so everything said about rows also holds for columns.

#### **Cofactor Expansion**
Group the big formula by the entries of row 1. For $3\times3$:

$$
\det A = a_{11}\begin{vmatrix} a_{22} & a_{23} \\ a_{32} & a_{33}\end{vmatrix} - a_{12}\begin{vmatrix} a_{21} & a_{23} \\ a_{31} & a_{33}\end{vmatrix} + a_{13}\begin{vmatrix} a_{21} & a_{22} \\ a_{31} & a_{32}\end{vmatrix}.
$$

In general $\det A = \sum_j a_{1j}C_{1j}$ with **cofactor** $C_{ij} = (-1)^{i+j}\det(M_{ij})$, where $M_{ij}$ deletes row $i$ and column $j$. You can expand along any row or column; choose one with many zeros. Useful by hand for $3\times3$ and for symbolic matrices (like $A - \lambda I$), not for computation.

#### **Cramer's Rule and the Inverse Formula**
The cofactors give an explicit inverse: $A^{-1} = \dfrac{1}{\det A}C^\top$, where $C$ is the matrix of cofactors. For $2 \times 2$ this is exactly the formula $\frac{1}{ad - bc}\begin{bmatrix} d & -b \\ -c & a\end{bmatrix}$. Cramer's rule solves $Ax = b$ as $x_j = \det B_j / \det A$, where $B_j$ is $A$ with column $j$ replaced by $b$. Both are useful for theory (they show $A^{-1}$ depends smoothly on the entries) and hopeless for computing with large $n$.

## ***Worked Examples***
---
*Compute Example 2 both ways.*

#### **Example 1 Area of a Parallelogram**
Columns $(3, 1)$ and $(1, 2)$: $\det\begin{bmatrix} 3 & 1 \\ 1 & 2\end{bmatrix} = 6 - 1 = 5$. The unit square (area 1) becomes a parallelogram of area 5. A triangle with vertices $0$, $(3,1)$, $(1,2)$ has half that area: $2.5$.

Swap the columns: $\det = 1 - 6 = -5$. Same area, opposite orientation (going from the first column to the second is now clockwise).

#### **Example 2 A 3 by 3 Two Ways**
$$
A = \begin{bmatrix} 1 & 2 & 1 \\ 3 & 8 & 1 \\ 0 & 4 & 1 \end{bmatrix}.
$$

**Pivots:** from [[LU Factorization]], no row swaps and pivots $1, 2, 5$. So $\det A = 1\cdot2\cdot5 = 10$.

**Cofactors along row 1:**

$$
1\cdot(8\cdot1 - 1\cdot4) - 2\cdot(3\cdot1 - 1\cdot0) + 1\cdot(3\cdot4 - 8\cdot0) = 4 - 6 + 12 = 10. \;✓
$$

#### **Example 3 A Singular Matrix**
$\det\begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{bmatrix} = 1(45 - 48) - 2(36 - 42) + 3(32 - 35) = -3 + 12 - 9 = 0$. Matches what elimination showed in [[Matrix Inverse]]: only two pivots.

#### **Example 4 Product Rule**
$A = \begin{bmatrix} 1 & 2 \\ 3 & 4\end{bmatrix}$ ($\det = -2$), $B = \begin{bmatrix} 5 & 6 \\ 7 & 8\end{bmatrix}$ ($\det = -2$). $AB = \begin{bmatrix} 19 & 22 \\ 43 & 50\end{bmatrix}$ from [[Matrix Multiplication]]: $\det = 950 - 946 = 4 = (-2)(-2)$. ✓

#### **Example 5 Polar Coordinates**
$x = r\cos\theta$, $y = r\sin\theta$. The Jacobian matrix of partial derivatives is $\begin{bmatrix} \cos\theta & -r\sin\theta \\ \sin\theta & r\cos\theta \end{bmatrix}$ with determinant $r\cos^2\theta + r\sin^2\theta = r$. That is why $dx\,dy = r\,dr\,d\theta$.

## ***Common Mistakes***
---
*The determinant is not linear in the whole matrix.*

- **$\det(A + B) = \det A + \det B$.** False. Try $A = B = I$ in $2\times2$: $\det(2I) = 4 \ne 2$.
- **$\det(cA) = c\det A$.** False; it is $c^n\det A$ (each of $n$ rows scales by $c$).
- **Forgetting the sign from row swaps** when computing with pivots.
- **Using a small determinant as a test for "nearly singular".** $\det(0.1\,I_{20}) = 10^{-20}$, but $0.1\,I$ is perfectly well-behaved. Use the condition number instead ([[Conditioning and Numerical Stability]]).

## ***Exercises***
---
*Answers are folded.*

1. Find $\det\begin{bmatrix} 2 & 0 & 1 \\ 1 & 3 & 2 \\ 1 & 1 & 1 \end{bmatrix}$ by cofactors and by elimination.
2. If $\det A = 3$ for a $4 \times 4$ $A$, find $\det(2A)$, $\det(A^{-1})$, $\det(A^2)$, $\det(A^\top)$.
3. Find the area of the triangle with vertices $(1, 1)$, $(4, 2)$, $(2, 5)$.
4. For which $\lambda$ is $\begin{bmatrix} 2 - \lambda & 1 \\ 1 & 2 - \lambda \end{bmatrix}$ singular?

> [!NOTE]- Answers
> 1. Cofactors on row 1: $2(3 - 2) - 0 + 1(1 - 3) = 2 - 2 = 0$. Elimination: R2 $- \frac12$R1 $= (0, 3, \frac32)$, R3 $- \frac12$R1 $= (0, 1, \frac12)$, R3 $- \frac13$R2 $= (0,0,0)$. Singular, $\det = 0$.
> 2. $2^4\cdot 3 = 48$; $\frac13$; $9$; $3$.
> 3. Edges from $(1,1)$: $(3, 1)$ and $(1, 4)$. $\det = 12 - 1 = 11$. Area $= 5.5$.
> 4. $(2 - \lambda)^2 - 1 = 0 \Rightarrow \lambda = 1$ or $\lambda = 3$. These are the eigenvalues of $\begin{bmatrix} 2 & 1 \\ 1 & 2\end{bmatrix}$, the subject of the next note.

## ***Resources***
---
*3Blue1Brown for the area picture, Strang lectures 18 to 20 for the three-property derivation.*

- [3Blue1Brown, Linear Algebra](https://www.3blue1brown.com/topics/linear-algebra): lesson "The determinant".
- [MIT 18.06SC, Lectures 18 to 20](https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011): properties, formulas and cofactors, Cramer's rule and volumes.
- [Gilbert Strang, Lecture Notes for Linear Algebra (2021)](https://math.mit.edu/~gs/LectureNotes/): Part 5, "Determinants".
- [Sheldon Axler, Linear Algebra Done Right](https://linear.axler.net/): introduces determinants late, after eigenvalues, to show how much can be done without them.

## ***Related Notes***
---
*Determinants are mostly a tool for theory and for small matrices.*

- [[Gram-Schmidt and QR Factorization]] — Previous note. Orthogonal matrices have $\det = \pm1$.
- [[Eigenvalues and Eigenvectors]] — Next note. $\det(A - \lambda I) = 0$.
- [[LU Factorization]] — The practical way to compute a determinant.
- [[Matrix Inverse]] — $\det A \ne 0$ is one of the invertibility tests.
