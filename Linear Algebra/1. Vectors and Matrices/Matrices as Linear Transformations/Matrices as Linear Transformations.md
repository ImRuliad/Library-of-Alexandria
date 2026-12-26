---
tags:
  - linear-algebra
  - vectors-and-matrices
  - matrices
  - linear-transformations
status: complete
sources:
  - https://www.3blue1brown.com/lessons/linear-transformations
  - https://math.mit.edu/~gs/LectureNotes/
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
- [[#Definitions|Definitions]]
    - [[#Linear Transformations|Linear Transformations]]
    - [[#Matrices and Their Shape|Matrices and Their Shape]]
- [[#Derivations|Derivations]]
    - [[#A Linear Map Is Decided by What It Does to the Basis|A Linear Map Is Decided by What It Does to the Basis]]
    - [[#Matrix Times Vector, Two Ways|Matrix Times Vector, Two Ways]]
    - [[#Every Matrix Is Linear|Every Matrix Is Linear]]
- [[#A Catalog of 2D Transformations|A Catalog of 2D Transformations]]
- [[#Worked Examples|Worked Examples]]
- [[#Common Mistakes|Common Mistakes]]
- [[#Exercises|Exercises]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A matrix is a function that moves vectors around while keeping straight lines straight and the origin fixed. Its columns are where the basis vectors land. Knowing that one fact, you can build the matrix for any linear transformation and compute what it does to any vector.*

- **Linear transformation:** a function $T$ with $T(v + w) = T(v) + T(w)$ and $T(cv) = c\,T(v)$.
- **Column rule:** column $j$ of the matrix is $T(e_j)$, where $e_j$ is the $j$-th standard basis vector.
- **Matrix times vector:** $Ax$ is a linear combination of the columns of $A$, with the entries of $x$ as weights. Equivalently, entry $i$ of $Ax$ is (row $i$ of $A$) $\cdot\ x$.
- **Shape:** an $m \times n$ matrix takes vectors in $\mathbb{R}^n$ to vectors in $\mathbb{R}^m$.
- **Prerequisites:** [[Vectors and Linear Combinations]], [[Dot Product, Length and Angle]]. **Next:** [[Matrix Multiplication]].

## ***The Problem***
---
*A rule like "rotate every point 30°" acts on infinitely many points. We want a finite description we can store and compute with. For linear rules, a small grid of numbers is enough.*

A graphics engine rotates, scales and shears millions of vertices per frame. A neural network layer maps a 4096-dimensional vector to another 4096-dimensional vector. Storing an answer for every input is impossible. But if the rule is **linear**, it is completely pinned down by what it does to a handful of vectors, and those outputs, stacked side by side, are the matrix.

## ***Intuition***
---
*Imagine the plane covered in grid lines. A linear transformation moves the grid so that grid lines stay straight, stay parallel, stay evenly spaced, and the origin stays put. The whole motion is fixed once you know where the two arrows $\hat{\imath} = (1,0)$ and $\hat{\jmath} = (0,1)$ end up.*

Any vector is a recipe in terms of $\hat\imath$ and $\hat\jmath$: $(3, 2)$ means "3 of $\hat\imath$ plus 2 of $\hat\jmath$". A linear map respects recipes. If $\hat\imath$ lands at $a$ and $\hat\jmath$ lands at $b$, then $(3,2)$ must land at "3 of $a$ plus 2 of $b$". So the matrix only needs to record $a$ and $b$, and it does so as its two columns. This is the picture 3Blue1Brown builds the whole subject on ([Linear transformations and matrices](https://www.3blue1brown.com/lessons/linear-transformations)).

## ***Definitions***
---
*Two definitions: what makes a function linear, and how a matrix is laid out.*

#### **Linear Transformations**
A function $T: \mathbb{R}^n \to \mathbb{R}^m$ is **linear** when, for all vectors $v, w$ and numbers $c$:

$$
T(v + w) = T(v) + T(w), \qquad T(cv) = c\,T(v).
$$

*In plain English: it does not matter whether you combine first and then transform, or transform first and then combine.* Combined into one line: $T(cv + dw) = c\,T(v) + d\,T(w)$. Two immediate consequences:
- $T(0) = 0$, because $T(0) = T(0 \cdot v) = 0 \cdot T(v) = 0$. A linear map always fixes the origin.
- $T$ sends lines through the origin to lines through the origin (or to the single point $0$).

**Non-examples:** $T(x) = x + (1, 0)$ (a shift) is not linear, since $T(0) = (1,0) \ne 0$. $T(x) = (x_1^2, x_2)$ is not linear, since $T(2e_1) = (4, 0) \neq 2\,T(e_1) = (2, 0)$.

#### **Matrices and Their Shape**
An $m \times n$ matrix is a rectangular array with $m$ rows and $n$ columns. Entry $a_{ij}$ sits in row $i$, column $j$:

$$
A = \begin{bmatrix}
a_{11} & a_{12} & \cdots & a_{1n} \\
a_{21} & a_{22} & \cdots & a_{2n} \\
\vdots & & & \vdots \\
a_{m1} & a_{m2} & \cdots & a_{mn}
\end{bmatrix}
= \begin{bmatrix} | & | & & | \\ a_1 & a_2 & \cdots & a_n \\ | & | & & | \end{bmatrix}.
$$

The second form names the **columns** $a_1, \dots, a_n$, each a vector in $\mathbb{R}^m$. **Rows first, columns second** in every index and every shape.

The **standard basis vectors** of $\mathbb{R}^n$ are $e_1 = (1, 0, \dots, 0)$, $e_2 = (0, 1, 0, \dots, 0)$, up to $e_n$. Every $x$ is $x = x_1 e_1 + x_2 e_2 + \cdots + x_n e_n$.

## ***Derivations***
---
*Here we show that linear maps and matrices are the same thing, and derive the rule for $Ax$ instead of taking it on faith.*

#### **A Linear Map Is Decided by What It Does to the Basis**
Let $T$ be linear. For any $x = x_1 e_1 + \cdots + x_n e_n$, linearity gives

$$
T(x) = T(x_1 e_1 + \cdots + x_n e_n) = x_1\,T(e_1) + x_2\,T(e_2) + \cdots + x_n\,T(e_n).
$$

So $T$ is completely known once we know the $n$ vectors $T(e_1), \dots, T(e_n)$. Store them as the columns of a matrix:

$$
A = \begin{bmatrix} | & & | \\ T(e_1) & \cdots & T(e_n) \\ | & & | \end{bmatrix}.
$$

*In plain English: column $j$ of the matrix answers "where does the $j$-th axis arrow go?"* This is the single most useful fact for building matrices.

#### **Matrix Times Vector, Two Ways**
The previous line motivates the **definition** of $Ax$:

$$
Ax = x_1 a_1 + x_2 a_2 + \cdots + x_n a_n \quad\text{(column picture)}.
$$

Now read off component $i$ of that sum. Component $i$ of $a_j$ is $a_{ij}$, so component $i$ of $Ax$ is $a_{i1}x_1 + a_{i2}x_2 + \cdots + a_{in}x_n$, which is the dot product of row $i$ with $x$:

$$
(Ax)_i = \sum_{j=1}^{n} a_{ij}\,x_j = (\text{row } i \text{ of } A)\cdot x \quad\text{(row picture)}.
$$

Same numbers, two readings:
- **Column picture:** $Ax$ is a mix of the columns. Good for *thinking* (what outputs are reachable?).
- **Row picture:** each output entry is a dot product. Good for *computing by hand*.

#### **Every Matrix Is Linear**
Conversely, $T(x) = Ax$ is always linear, because the column picture is a linear combination:

$$
A(cv + dw) = \sum_j (c v_j + d w_j) a_j = c\sum_j v_j a_j + d\sum_j w_j a_j = c\,Av + d\,Aw.
$$

So "linear transformation from $\mathbb{R}^n$ to $\mathbb{R}^m$" and "$m \times n$ matrix" describe the same thing.

## ***A Catalog of 2D Transformations***
---
*Build each matrix with the column rule: where does $(1,0)$ go, where does $(0,1)$ go.*

| Transformation | $T(e_1)$ | $T(e_2)$ | Matrix |
|---|---|---|---|
| Identity | $(1, 0)$ | $(0, 1)$ | $\begin{bmatrix}1&0\\0&1\end{bmatrix}$ |
| Scale $x$ by 2, $y$ by 3 | $(2, 0)$ | $(0, 3)$ | $\begin{bmatrix}2&0\\0&3\end{bmatrix}$ |
| Rotate by $\theta$ counterclockwise | $(\cos\theta, \sin\theta)$ | $(-\sin\theta, \cos\theta)$ | $\begin{bmatrix}\cos\theta&-\sin\theta\\ \sin\theta&\cos\theta\end{bmatrix}$ |
| Rotate by $90°$ | $(0, 1)$ | $(-1, 0)$ | $\begin{bmatrix}0&-1\\1&0\end{bmatrix}$ |
| Reflect across the line $y = x$ | $(0, 1)$ | $(1, 0)$ | $\begin{bmatrix}0&1\\1&0\end{bmatrix}$ |
| Horizontal shear | $(1, 0)$ | $(1, 1)$ | $\begin{bmatrix}1&1\\0&1\end{bmatrix}$ |
| Project onto the $x$-axis | $(1, 0)$ | $(0, 0)$ | $\begin{bmatrix}1&0\\0&0\end{bmatrix}$ |

**Deriving the rotation matrix.** Rotating $(1, 0)$ by $\theta$ puts it on the unit circle at angle $\theta$: $(\cos\theta, \sin\theta)$. Rotating $(0, 1)$, which starts at angle $90°$, puts it at angle $90° + \theta$: $(\cos(90° + \theta), \sin(90°+\theta)) = (-\sin\theta, \cos\theta)$. Those are the two columns. Rotations of pairs of coordinates are how [[Positional Encoding|rotary position embeddings (RoPE)]] encode position.

## ***Worked Examples***
---
*Practice both pictures until they feel like the same thing.*

#### **Example 1 Row Picture and Column Picture**
$A = \begin{bmatrix} 2 & 1 \\ 1 & 3 \end{bmatrix}$, $x = (1, 2)$.

Row picture:

$$
Ax = \begin{bmatrix} 2\cdot 1 + 1 \cdot 2 \\ 1 \cdot 1 + 3 \cdot 2 \end{bmatrix} = \begin{bmatrix} 4 \\ 7 \end{bmatrix}.
$$

Column picture:

$$
Ax = 1\begin{bmatrix} 2 \\ 1 \end{bmatrix} + 2\begin{bmatrix} 1 \\ 3 \end{bmatrix} = \begin{bmatrix} 4 \\ 7 \end{bmatrix}. \;✓
$$

#### **Example 2 Rotate a Point**
Rotate $(3, 1)$ by $90°$ counterclockwise:

$$
\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}\begin{bmatrix} 3 \\ 1 \end{bmatrix} = \begin{bmatrix} 0\cdot 3 + (-1)\cdot 1 \\ 1\cdot 3 + 0 \cdot 1 \end{bmatrix} = \begin{bmatrix} -1 \\ 3 \end{bmatrix}.
$$

Check: lengths match ($\sqrt{10}$ both), and $(3,1)\cdot(-1,3) = 0$, so the turn is exactly $90°$. ✓

#### **Example 3 Build a Matrix from a Description**
"Find the matrix of the linear map $T: \mathbb{R}^3 \to \mathbb{R}^2$ with $T(x, y, z) = (x + 2z,\ 3y - z)$."

Column rule: $T(e_1) = T(1,0,0) = (1, 0)$, $T(e_2) = (0, 3)$, $T(e_3) = (2, -1)$. So

$$
A = \begin{bmatrix} 1 & 0 & 2 \\ 0 & 3 & -1 \end{bmatrix} \quad (2 \times 3: \text{ takes } \mathbb{R}^3 \text{ to } \mathbb{R}^2).
$$

Test on $(1, 1, 1)$: $A(1,1,1) = (1 + 0 + 2,\ 0 + 3 - 1) = (3, 2)$, and $T(1,1,1) = (1 + 2, 3 - 1) = (3, 2)$. ✓

#### **Example 4 Shear**
The shear $S = \begin{bmatrix} 1 & 1 \\ 0 & 1\end{bmatrix}$ sends $(x, y)$ to $(x + y, y)$. Points on the $x$-axis ($y = 0$) do not move; points higher up slide right in proportion to their height. A unit square becomes a parallelogram with the same base and height, so the same area. That "area is unchanged" fact will be the determinant being 1 ([[Determinants]]).

## ***Common Mistakes***
---
*Shape errors are the most common bugs in linear algebra code too.*

- **Putting the images in rows.** $T(e_j)$ goes in **column** $j$. Putting it in a row gives the transpose, a different map.
- **Wrong shape.** An $m \times n$ matrix needs an input of length $n$ (the number of columns) and gives an output of length $m$ (the number of rows).
- **Calling a shift linear.** $x \mapsto x + b$ with $b \neq 0$ is *affine*, not linear. (Graphics handles shifts by adding an extra coordinate, so the shift becomes a linear map one dimension up.)

## ***Exercises***
---
*Answers are folded.*

1. Compute $\begin{bmatrix} 1 & 2 & 0 \\ -1 & 0 & 3 \end{bmatrix}\begin{bmatrix} 2 \\ 1 \\ 1 \end{bmatrix}$ with both pictures.
2. Write the matrix that reflects across the $x$-axis.
3. Write the matrix that rotates by $45°$, and apply it to $(1, 0)$.
4. Is $T(x, y) = (x + y,\ xy)$ linear? Justify.

> [!NOTE]- Answers
> 1. Rows: $(2 + 2 + 0,\ -2 + 0 + 3) = (4, 1)$. Columns: $2(1,-1) + 1(2, 0) + 1(0, 3) = (4, 1)$.
> 2. $e_1 \mapsto (1, 0)$, $e_2 \mapsto (0, -1)$: $\begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}$.
> 3. $\frac{1}{\sqrt2}\begin{bmatrix} 1 & -1 \\ 1 & 1\end{bmatrix}$; $(1, 0) \mapsto (1/\sqrt2, 1/\sqrt2)$.
> 4. No. $T(2, 2) = (4, 4)$ but $2\,T(1, 1) = 2(2, 1) = (4, 2)$.

## ***Resources***
---
*Watch the 3Blue1Brown lesson first for the moving-grid picture, then read Strang for the algebra.*

- [3Blue1Brown, Linear transformations and matrices](https://www.3blue1brown.com/lessons/linear-transformations): the "columns are where the basis vectors land" picture, animated.
- [Gilbert Strang, Lecture Notes for Linear Algebra (2021)](https://math.mit.edu/~gs/LectureNotes/): "Matrix-vector multiplication" and Part 8, "Linear Transformations".
- [Interactive Linear Algebra](https://textbooks.math.gatech.edu/ila/): chapter on matrix transformations, with interactive grids.
- [Sheldon Axler, Linear Algebra Done Right](https://linear.axler.net/): free fourth edition; treats linear maps as the main object and matrices as their description.

## ***Related Notes***
---
*Matrices as maps is the frame for everything after this.*

- [[Dot Product, Length and Angle]] — Previous note. The row picture is a stack of dot products.
- [[Matrix Multiplication]] — Next note. Doing one map after another.
- [[Change of Basis]] — The same map has different matrices in different coordinate systems.
- [[Positional Encoding]] — RoPE rotates pairs of embedding coordinates with $2\times 2$ rotation matrices.
- [[Tiled Matrix Multiplication (GEMM)]] — How GPUs apply huge matrices fast.
