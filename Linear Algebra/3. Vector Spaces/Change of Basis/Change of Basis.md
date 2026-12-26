---
tags:
  - linear-algebra
  - vector-spaces
  - change-of-basis
  - similar-matrices
  - coordinates
status: complete
sources:
  - https://www.3blue1brown.com/topics/linear-algebra
  - https://math.mit.edu/~gs/LectureNotes/
  - https://linear.axler.net/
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
    - [[#Coordinates in a New Basis|Coordinates in a New Basis]]
    - [[#The Matrix of a Map in a New Basis|The Matrix of a Map in a New Basis]]
    - [[#Similar Matrices|Similar Matrices]]
    - [[#Matrices for Maps on Other Spaces|Matrices for Maps on Other Spaces]]
- [[#Worked Examples|Worked Examples]]
- [[#Common Mistakes|Common Mistakes]]
- [[#Exercises|Exercises]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A vector is a fixed arrow; its coordinates depend on which basis you measure it against. A linear map is a fixed action; its matrix depends on the basis too. Choosing a good basis can turn a messy matrix into a diagonal one, and that is the idea behind eigenvalues.*

- **Basis matrix:** put the new basis vectors in the columns of $B$. Then $x = B\,[x]_B$, so $[x]_B = B^{-1}x$.
- **Map in the new basis:** if $A$ is the matrix in standard coordinates, the same map in basis $B$ is $A_B = B^{-1}AB$.
- **Read $B^{-1}AB$ right to left:** translate into standard coordinates, apply $A$, translate back.
- **Similar matrices** ($A' = B^{-1}AB$) represent the same map, so they share determinant, trace, rank and eigenvalues.
- **Prerequisites:** [[Linear Independence, Basis and Dimension]], [[Matrix Inverse]]. **Next:** [[Orthogonal Projections]].

## ***The Problem***
---
*The standard axes are rarely the natural axes of a problem. An ellipse tilted at 45° has an ugly equation in $x, y$ and a clean one along its own axes. A linear map often has preferred directions too. We need to translate vectors and matrices between coordinate systems.*

The symmetric matrix $A = \begin{bmatrix} 2 & 1 \\ 1 & 2\end{bmatrix}$ mixes $x$ and $y$. But along the directions $(1, 1)$ and $(1, -1)$ it does something very simple: stretch the first by 3, leave the second alone. In that basis its matrix is $\begin{bmatrix} 3 & 0 \\ 0 & 1\end{bmatrix}$. This note shows how to get from one to the other.

## ***Intuition***
---
*Two people describe the same arrow. Alice uses the usual grid. Bob uses a grid whose unit arrows are $b_1$ and $b_2$. Bob's "(2, 1)" means "2 of $b_1$ plus 1 of $b_2$", which Alice would call $2b_1 + b_2$. The matrix $B$ with columns $b_1, b_2$ is a translator from Bob's language to Alice's ([3Blue1Brown, change of basis](https://www.3blue1brown.com/topics/linear-algebra)).*

- $B$: Bob's coordinates $\to$ Alice's coordinates.
- $B^{-1}$: Alice's coordinates $\to$ Bob's coordinates.
- If Alice knows a transformation as $A$, Bob applies it by translating to Alice ($B$), doing $A$, translating back ($B^{-1}$): $B^{-1}AB$.

## ***Derivations***
---
*Each formula comes from writing the same vector two ways.*

#### **Coordinates in a New Basis**
Let $b_1, \dots, b_n$ be a basis of $\mathbb{R}^n$ and $B = [\,b_1 \cdots b_n\,]$. The coordinates $[x]_B = (c_1, \dots, c_n)$ of $x$ are defined by $x = c_1b_1 + \cdots + c_nb_n$. By the column picture that is

$$
x = B\,[x]_B \qquad\Longrightarrow\qquad [x]_B = B^{-1}x.
$$

$B$ is invertible because its columns are a basis (independent, $n$ of them, so $n$ pivots).

#### **The Matrix of a Map in a New Basis**
Let $T(x) = Ax$ in standard coordinates. We want the matrix $A_B$ with $[T(x)]_B = A_B[x]_B$. Compute:

$$
[T(x)]_B = B^{-1}(Ax) = B^{-1}A\,(B[x]_B) = (B^{-1}AB)\,[x]_B.
$$

So

$$
\boxed{A_B = B^{-1}AB.}
$$

**Column check.** Column $j$ of $A_B$ should be the coordinates of $T(b_j)$ in basis $B$ (the column rule from [[Matrices as Linear Transformations]], now in Bob's language). Indeed $A_B e_j = B^{-1}A(Be_j) = B^{-1}(Ab_j) = [T(b_j)]_B$. ✓ This gives a fast way to build $A_B$: apply $T$ to each new basis vector and write the answer in the new basis.

#### **Similar Matrices**
Two square matrices are **similar** if $A' = P^{-1}AP$ for some invertible $P$. They are the same map in different coordinates, so anything that does not depend on coordinates is the same for both:

- **Determinant:** $\det(P^{-1}AP) = \det(P^{-1})\det A\det P = \det A$ ([[Determinants]]).
- **Trace:** $\operatorname{tr}(XY) = \operatorname{tr}(YX)$, so $\operatorname{tr}(P^{-1}(AP)) = \operatorname{tr}((AP)P^{-1}) = \operatorname{tr}A$.
- **Rank:** multiplying by invertible matrices does not change rank.
- **Eigenvalues:** if $Ax = \lambda x$ then $A'(P^{-1}x) = P^{-1}APP^{-1}x = P^{-1}Ax = \lambda(P^{-1}x)$. Same $\lambda$, eigenvector translated by $P^{-1}$.

The big question of [[Eigenvalues and Eigenvectors]] and [[Diagonalization and Matrix Powers]] is: **which basis makes $A_B$ as simple as possible?** When the basis is made of eigenvectors, $A_B$ is diagonal.

#### **Matrices for Maps on Other Spaces**
Bases let you write a matrix for a linear map on *any* finite-dimensional space. Take $V = $ polynomials of degree $\le 2$ with basis $1, x, x^2$, and the derivative $D(p) = p'$. It is linear: $(p + q)' = p' + q'$ and $(cp)' = cp'$. Apply $D$ to each basis vector and write the result in the basis:

- $D(1) = 0 = (0, 0, 0)$
- $D(x) = 1 = (1, 0, 0)$
- $D(x^2) = 2x = (0, 2, 0)$

These are the columns:

$$
[D] = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 2 \\ 0 & 0 & 0 \end{bmatrix}.
$$

Test on $p = 5 - x + 4x^2$, coordinates $(5, -1, 4)$: $[D](5, -1, 4) = (-1, 8, 0)$, which is $-1 + 8x$. And indeed $p' = -1 + 8x$. ✓ Calculus became matrix multiplication. The rank of $[D]$ is 2 and its null space is the constants, which is the "$+C$" of integration.

## ***Worked Examples***
---
*Example 2 is the one to remember; it previews diagonalization.*

#### **Example 1 Coordinates**
Basis $b_1 = (1, 1)$, $b_2 = (1, -1)$, so $B = \begin{bmatrix} 1 & 1 \\ 1 & -1\end{bmatrix}$ and $B^{-1} = \frac{1}{-2}\begin{bmatrix} -1 & -1 \\ -1 & 1 \end{bmatrix} = \frac12\begin{bmatrix} 1 & 1 \\ 1 & -1\end{bmatrix}$.

Coordinates of $x = (5, 1)$: $[x]_B = \frac12(5 + 1,\ 5 - 1) = (3, 2)$. Check: $3(1,1) + 2(1, -1) = (5, 1)$. ✓

#### **Example 2 A Symmetric Matrix Becomes Diagonal**
$A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$, same basis as Example 1.

**Fast way (column check):** $Ab_1 = (3, 3) = 3b_1$, coordinates $(3, 0)$. $Ab_2 = (1, -1) = 1\,b_2$, coordinates $(0, 1)$. So $A_B = \begin{bmatrix} 3 & 0 \\ 0 & 1\end{bmatrix}$.

**Formula way:** $AB = \begin{bmatrix} 3 & 1 \\ 3 & -1 \end{bmatrix}$, then

$$
B^{-1}AB = \frac12\begin{bmatrix} 1 & 1 \\ 1 & -1\end{bmatrix}\begin{bmatrix} 3 & 1 \\ 3 & -1 \end{bmatrix} = \frac12\begin{bmatrix} 6 & 0 \\ 0 & 2 \end{bmatrix} = \begin{bmatrix} 3 & 0 \\ 0 & 1 \end{bmatrix}. \;✓
$$

Check the invariants: $\operatorname{tr}A = 4 = 3 + 1$, $\det A = 4 - 1 = 3 = 3 \cdot 1$. ✓

What this means geometrically: $A$ stretches by 3 along the line $y = x$ and does nothing along $y = -x$. That was invisible in the standard basis.

#### **Example 3 Reflection Made Simple**
Reflection across the line $y = 2x$. In standard coordinates this takes work. In the basis $b_1 = (1, 2)$ (on the line) and $b_2 = (-2, 1)$ (perpendicular to it), it is obvious: $T(b_1) = b_1$, $T(b_2) = -b_2$, so $A_B = \begin{bmatrix} 1 & 0 \\ 0 & -1\end{bmatrix}$. Translate back with $A = BA_BB^{-1}$:

$$
B = \begin{bmatrix} 1 & -2 \\ 2 & 1 \end{bmatrix},\quad B^{-1} = \frac15\begin{bmatrix} 1 & 2 \\ -2 & 1 \end{bmatrix},\quad
A = \frac15\begin{bmatrix} 1 & -2 \\ 2 & 1 \end{bmatrix}\begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}\begin{bmatrix} 1 & 2 \\ -2 & 1 \end{bmatrix} = \frac15\begin{bmatrix} -3 & 4 \\ 4 & 3 \end{bmatrix}.
$$

Check: $A(1, 2) = \frac15(-3 + 8,\ 4 + 6) = (1, 2)$ ✓ (on the line, unmoved). $A(-2, 1) = \frac15(6 + 4,\ -8 + 3) = (2, -1)$ ✓ (flipped).

## ***Common Mistakes***
---
*The usual slip is putting $B$ and $B^{-1}$ on the wrong sides.*

- **Writing $BAB^{-1}$ for the new-basis matrix.** With $B$ = columns of new basis vectors in old coordinates, the new-basis matrix is $B^{-1}AB$. Sanity check: the rightmost factor must accept new-basis coordinates, and $B$ does.
- **Thinking the vector changed.** Only its description changed. $(5,1)$ and $(3,2)_B$ are the same arrow.
- **Using a non-basis.** If the "new basis" vectors are dependent, $B$ is singular and none of this works.

## ***Exercises***
---
*Answers are folded.*

1. Find the coordinates of $(7, 4)$ in the basis $(2, 1)$, $(1, 1)$.
2. For $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ and basis $b_1 = (1, 1)$, $b_2 = (1, -2)$, compute $A_B$.
3. Write the matrix of $D = d/dx$ on polynomials of degree $\le 3$ in the basis $1, x, x^2, x^3$. What is $[D]^4$?
4. Show that $\begin{bmatrix} 1 & 1 \\ 0 & 1\end{bmatrix}$ is not similar to $I$.

> [!NOTE]- Answers
> 1. $2c + d = 7$, $c + d = 4$: $c = 3$, $d = 1$.
> 2. $Ab_1 = (5, 5) = 5b_1$; $Ab_2 = (2, -4) = 2b_2$. So $A_B = \begin{bmatrix} 5 & 0 \\ 0 & 2\end{bmatrix}$.
> 3. Columns $(0,0,0,0)$, $(1,0,0,0)$, $(0,2,0,0)$, $(0,0,3,0)$. $[D]^4 = 0$, since the fourth derivative of a cubic is zero.
> 4. $P^{-1}IP = I$ for every $P$, so the only matrix similar to $I$ is $I$ itself.

## ***Resources***
---
*3Blue1Brown's change-of-basis lesson gives the "translator" picture; Axler builds all of linear algebra on matrices of maps in chosen bases.*

- [3Blue1Brown, Linear Algebra](https://www.3blue1brown.com/topics/linear-algebra): lesson "Change of basis".
- [Gilbert Strang, Lecture Notes for Linear Algebra (2021)](https://math.mit.edu/~gs/LectureNotes/): Part 8, "Linear Transformations", including the derivative matrix.
- [Sheldon Axler, Linear Algebra Done Right, chapter 3](https://linear.axler.net/): the matrix of a linear map with respect to bases.
- [Interactive Linear Algebra, chapter 5](https://textbooks.math.gatech.edu/ila/): similarity and the geometry of diagonalizable matrices.

## ***Related Notes***
---
*Good bases are the theme of the rest of the folder.*

- [[Rank and the Four Fundamental Subspaces]] — Previous note.
- [[Orthogonal Projections]] — Next note.
- [[Gram-Schmidt and QR Factorization]] — Building perpendicular bases, where $B^{-1} = B^\top$.
- [[Diagonalization and Matrix Powers]] — The basis that makes $A$ diagonal.
- [[Random Hadamard Transforms in Low-Precision Training Kernels]] — A change of basis used to spread out outliers before quantizing.
