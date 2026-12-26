---
tags:
  - linear-algebra
  - vectors-and-matrices
  - matrix-multiplication
  - transpose
status: complete
sources:
  - https://3blue1brown.com/lessons/matrix-multiplication
  - https://math.mit.edu/~gs/LectureNotes/
  - https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011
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
    - [[#Deriving the Rule from Composition|Deriving the Rule from Composition]]
    - [[#Shapes|Shapes]]
    - [[#Four Ways to Read AB|Four Ways to Read AB]]
    - [[#Rules That Hold and One That Does Not|Rules That Hold and One That Does Not]]
    - [[#The Transpose|The Transpose]]
    - [[#Block Multiplication|Block Multiplication]]
    - [[#Cost|Cost]]
- [[#Worked Examples|Worked Examples]]
- [[#Common Mistakes|Common Mistakes]]
- [[#Exercises|Exercises]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Multiplying matrices means doing one linear transformation after another. The familiar "row times column" rule is not a convention someone chose; it is forced by that meaning.*

- **Meaning:** $(AB)x = A(Bx)$. First apply $B$, then $A$. Read right to left.
- **Column rule:** column $j$ of $AB$ is $A$ times column $j$ of $B$.
- **Entry rule:** $(AB)_{ij} = (\text{row } i \text{ of } A)\cdot(\text{column } j \text{ of } B) = \sum_k a_{ik} b_{kj}$.
- **Shapes:** $(m \times n)(n \times p) = (m \times p)$. The inner sizes must match.
- **Associative, not commutative:** $(AB)C = A(BC)$ always; $AB \ne BA$ in general.
- **Transpose:** $(AB)^\top = B^\top A^\top$.
- **Cost:** $2mnp$ floating-point operations, which is why GPUs are built around this operation.
- **Prerequisites:** [[Matrices as Linear Transformations]]. **Next:** [[Linear Systems and Gaussian Elimination]].

## ***The Problem***
---
*If $B$ rotates and $A$ shears, the combined effect "rotate then shear" is also linear, so it has a matrix. What is it, in terms of the entries of $A$ and $B$?*

A 3D renderer applies a camera rotation, then a perspective scaling, then a screen mapping to every vertex. Applying three matrices to each of a million vertices costs three matrix-vector products per vertex. Combining the three matrices into one first costs a little up front and then one product per vertex. To do that we need the product of matrices. A neural network layer stack is the same story: each layer is $W_k x$, and a batch of inputs turns many matrix-vector products into one matrix-matrix product.

## ***Intuition***
---
*Track where the basis vectors go. $B$ sends $e_j$ to column $j$ of $B$. Then $A$ sends that vector somewhere. Wherever it ends up is column $j$ of the combined matrix.*

That is the whole idea ([3Blue1Brown, Matrix multiplication as composition](https://3blue1brown.com/lessons/matrix-multiplication)). Everything else is bookkeeping.

## ***Derivations***
---
*We derive the product from composition, then look at it four ways, then collect the algebra rules with proofs.*

#### **Deriving the Rule from Composition**
Let $B$ be $n \times p$ with columns $b_1, \dots, b_p$, and let $A$ be $m \times n$. For any $x \in \mathbb{R}^p$, by the column picture, $Bx = x_1 b_1 + \cdots + x_p b_p$. Because $A$ is linear,

$$
A(Bx) = A(x_1 b_1 + \cdots + x_p b_p) = x_1 (Ab_1) + \cdots + x_p (Ab_p).
$$

That is a linear combination of the vectors $Ab_1, \dots, Ab_p$ with weights $x_1, \dots, x_p$, which is exactly "a matrix with columns $Ab_j$, times $x$". So the matrix of the composition must be

$$
AB = \begin{bmatrix} | & & | \\ Ab_1 & \cdots & Ab_p \\ | & & | \end{bmatrix}.
$$

Entry $(i, j)$ is component $i$ of $Ab_j$, which by the row picture is (row $i$ of $A$) $\cdot$ $b_j$:

$$
(AB)_{ij} = \sum_{k=1}^{n} a_{ik}\, b_{kj}.
$$

*In plain English: to get the number in row $i$, column $j$ of the answer, walk along row $i$ of $A$ and down column $j$ of $B$, multiply pairs, and add.*

#### **Shapes**
$A$ is $m \times n$, $B$ is $n \times p$. $B$ takes $\mathbb{R}^p \to \mathbb{R}^n$, and $A$ takes $\mathbb{R}^n \to \mathbb{R}^m$. For the chain to connect, $B$'s output size $n$ must equal $A$'s input size $n$. The result goes $\mathbb{R}^p \to \mathbb{R}^m$, so it is $m \times p$:

$$
\underbrace{(m \times n)}_{A}\ \underbrace{(n \times p)}_{B} = (m \times p).
$$

#### **Four Ways to Read AB**
All four give the same matrix. Each is useful in a different situation.

1. **Entries (dot products):** $(AB)_{ij} = \text{row}_i(A) \cdot \text{col}_j(B)$. Best for computing by hand.
2. **Columns:** column $j$ of $AB$ is $A\,\text{col}_j(B)$. So every column of $AB$ is a combination of the columns of $A$.
3. **Rows:** row $i$ of $AB$ is $\text{row}_i(A)\,B$. So every row of $AB$ is a combination of the rows of $B$.
4. **Sum of outer products:**
$$
AB = \sum_{k=1}^{n} \text{col}_k(A)\ \text{row}_k(B).
$$
Each term is a column ($m \times 1$) times a row ($1 \times p$), an $m \times p$ matrix of rank one. Check entry $(i,j)$: term $k$ contributes $a_{ik} b_{kj}$, and summing over $k$ gives the entry rule. This view is the heart of the [[Singular Value Decomposition]] and of low-rank approximations.

Views 2 and 3 explain later facts for free: the columns of $AB$ live in the column space of $A$, and the rows of $AB$ live in the row space of $B$ ([[Rank and the Four Fundamental Subspaces]]).

#### **Rules That Hold and One That Does Not**
- **Associative:** $(AB)C = A(BC)$. Proof: both sides, applied to any $x$, give $A(B(Cx))$. Composition of functions is associative, so the matrices agree. (Proving this from the entry formula is a page of index juggling; the function view makes it one line.)
- **Distributive:** $A(B + C) = AB + AC$ and $(A + B)C = AC + BC$. Follows from linearity of each product.
- **Identity:** $I$ has 1s on the diagonal and 0s elsewhere. $I x = x$, so $AI = IA = A$ (with $I$ of the right size).
- **Not commutative:** $AB \ne BA$ in general. "Rotate then shear" is a different motion from "shear then rotate" ([[#Example 2 Order Matters|Example 2]]). Even the shapes may not allow both: a $2 \times 3$ times a $3 \times 4$ exists, but $3 \times 4$ times $2 \times 3$ does not.

#### **The Transpose**
The **transpose** $A^\top$ swaps rows and columns: $(A^\top)_{ij} = a_{ji}$. An $m \times n$ matrix becomes $n \times m$. A column vector $v$ becomes a row $v^\top$, and the dot product is $v \cdot w = v^\top w$.

**Rule:** $(AB)^\top = B^\top A^\top$. Proof from entries:

$$
\big((AB)^\top\big)_{ij} = (AB)_{ji} = \sum_k a_{jk} b_{ki} = \sum_k (B^\top)_{ik} (A^\top)_{kj} = (B^\top A^\top)_{ij}.
$$

*In plain English: the order reverses, like taking off shoes and socks.* A matrix with $A^\top = A$ is **symmetric**. For any $A$, the product $A^\top A$ is symmetric, since $(A^\top A)^\top = A^\top (A^\top)^\top = A^\top A$. That matrix is the star of [[Least Squares]].

#### **Block Multiplication**
Cut $A$ into blocks along its columns and $B$ into matching blocks along its rows. Then the product works on blocks exactly as it does on numbers:

$$
\begin{bmatrix} A_{11} & A_{12} \\ A_{21} & A_{22} \end{bmatrix}
\begin{bmatrix} B_{11} & B_{12} \\ B_{21} & B_{22} \end{bmatrix}
=
\begin{bmatrix} A_{11}B_{11} + A_{12}B_{21} & A_{11}B_{12} + A_{12}B_{22} \\ A_{21}B_{11} + A_{22}B_{21} & A_{21}B_{12} + A_{22}B_{22} \end{bmatrix},
$$

as long as the block sizes match for each small product. This is why GPU matrix multiplication works on tiles that fit in fast memory: each tile product is a block in this formula ([[Tiled Matrix Multiplication (GEMM)]]).

#### **Cost**
Each of the $mp$ entries of $AB$ is a dot product of length $n$: $n$ multiplications and $n - 1$ additions, usually counted as $n$ multiply-adds or $2n$ floating-point operations (FLOPs). Total:

$$
\text{FLOPs}(AB) \approx 2mnp, \qquad \text{for square } n\times n:\ 2n^3.
$$

For square matrices the data is only $3n^2$ numbers but the work is $2n^3$, so the work per number grows like $n$. That high **arithmetic intensity** is what lets matrix multiply run near a chip's peak ([[Roofline Model and Arithmetic Intensity]], [[Tensor Cores]]).

Order matters for cost even though it does not matter for the answer. With $A$ of size $1000 \times 1000$, $B$ of size $1000 \times 1000$ and $x$ a vector: $(AB)x$ costs about $2\times10^9 + 2\times10^6$ FLOPs; $A(Bx)$ costs $2 \times 2 \times 10^6$. Same result, 500 times less work.

## ***Worked Examples***
---
*Do the arithmetic yourself for Example 1 in all four ways.*

#### **Example 1 A 2 by 2 Product, Four Ways**
$A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$, $B = \begin{bmatrix} 5 & 6 \\ 7 & 8 \end{bmatrix}$.

**Entries:**

$$
AB = \begin{bmatrix} 1\cdot5 + 2\cdot7 & 1\cdot 6 + 2\cdot 8 \\ 3\cdot 5 + 4 \cdot 7 & 3\cdot 6 + 4\cdot 8 \end{bmatrix} = \begin{bmatrix} 19 & 22 \\ 43 & 50 \end{bmatrix}.
$$

**Columns:** $A(5, 7) = 5(1,3) + 7(2,4) = (19, 43)$ and $A(6, 8) = 6(1,3) + 8(2,4) = (22, 50)$. ✓

**Rows:** $(1, 2)B = 1(5,6) + 2(7,8) = (19, 22)$ and $(3,4)B = 3(5,6) + 4(7,8) = (43, 50)$. ✓

**Outer products:**

$$
\begin{bmatrix} 1 \\ 3 \end{bmatrix}\begin{bmatrix} 5 & 6 \end{bmatrix} + \begin{bmatrix} 2 \\ 4 \end{bmatrix}\begin{bmatrix} 7 & 8 \end{bmatrix}
= \begin{bmatrix} 5 & 6 \\ 15 & 18 \end{bmatrix} + \begin{bmatrix} 14 & 16 \\ 28 & 32 \end{bmatrix} = \begin{bmatrix} 19 & 22 \\ 43 & 50 \end{bmatrix}. \;✓
$$

And the other order: $BA = \begin{bmatrix} 5 + 18 & 10 + 24 \\ 7 + 24 & 14 + 32 \end{bmatrix} = \begin{bmatrix} 23 & 34 \\ 31 & 46 \end{bmatrix} \ne AB$.

#### **Example 2 Order Matters**
$R = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ (rotate $90°$) and $S = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ (shear).

"Shear, then rotate" is $RS$ (rightmost acts first):

$$
RS = \begin{bmatrix} 0\cdot1 + (-1)\cdot 0 & 0 \cdot 1 + (-1)\cdot 1 \\ 1\cdot 1 + 0 \cdot 0 & 1 \cdot 1 + 0\cdot 1 \end{bmatrix} = \begin{bmatrix} 0 & -1 \\ 1 & 1 \end{bmatrix}.
$$

"Rotate, then shear" is $SR$:

$$
SR = \begin{bmatrix} 1\cdot 0 + 1\cdot 1 & 1\cdot(-1) + 1 \cdot 0 \\ 0 \cdot 0 + 1 \cdot 1 & 0\cdot(-1) + 1\cdot 0 \end{bmatrix} = \begin{bmatrix} 1 & -1 \\ 1 & 0 \end{bmatrix}.
$$

Check on $e_1 = (1, 0)$: shear leaves it at $(1,0)$, rotation sends that to $(0,1)$, matching column 1 of $RS$. Rotation sends $e_1$ to $(0,1)$, shear sends that to $(1,1)$, matching column 1 of $SR$. ✓

#### **Example 3 Shapes in a Neural Network Layer**
A batch of 32 inputs, each of length 512, is stored as $X$ of shape $32 \times 512$ (one input per row). A layer with 512 inputs and 128 outputs has weights $W$ of shape $512 \times 128$. Then $XW$ is $(32 \times 512)(512 \times 128) = 32 \times 128$: one output row per input. Cost: $2 \cdot 32 \cdot 512 \cdot 128 = 4{,}194{,}304$ FLOPs.

## ***Common Mistakes***
---
*Most of these show up as shape errors in code.*

- **Multiplying entry by entry.** $(AB)_{ij}$ is **not** $a_{ij}b_{ij}$. That is the elementwise (Hadamard) product, a different operation.
- **Reading left to right.** $ABx$ applies $B$ first. Matrices act on what is to their right.
- **Cancelling.** $AB = AC$ does not imply $B = C$. Example: $A = \begin{bmatrix} 1 & 0 \\ 0 & 0\end{bmatrix}$ kills the second row of whatever it multiplies, so $B$ and $C$ can differ in their second rows.
- **$(AB)^\top = A^\top B^\top$.** Wrong order; it is $B^\top A^\top$. The shapes usually will not even match if you get it wrong.

## ***Exercises***
---
*Answers are folded.*

1. Compute $\begin{bmatrix} 1 & 0 & 2 \\ 0 & 1 & -1 \end{bmatrix}\begin{bmatrix} 1 & 2 \\ 0 & 1 \\ 3 & 0\end{bmatrix}$. What shape is the answer?
2. Find two $2\times2$ matrices, neither zero, whose product is the zero matrix.
3. Show that the product of two rotation matrices (by $\alpha$, then by $\beta$) is rotation by $\alpha + \beta$.
4. In which order should you compute $ABx$ when $A, B$ are $n \times n$ and $x$ is a vector, and roughly how many FLOPs does each order cost?

> [!NOTE]- Answers
> 1. $2 \times 2$: $\begin{bmatrix} 1 + 0 + 6 & 2 + 0 + 0 \\ 0 + 0 - 3 & 0 + 1 + 0 \end{bmatrix} = \begin{bmatrix} 7 & 2 \\ -3 & 1 \end{bmatrix}$.
> 2. $A = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ times itself: $A^2 = 0$. (Shift down, then shift down again, falls off the end.)
> 3. Multiply and use the angle-sum identities: entry $(1,1)$ is $\cos\beta\cos\alpha - \sin\beta\sin\alpha = \cos(\alpha+\beta)$, entry $(2,1)$ is $\sin\beta\cos\alpha + \cos\beta\sin\alpha = \sin(\alpha + \beta)$, and similarly for column 2.
> 4. $A(Bx)$: two matrix-vector products, about $4n^2$ FLOPs. $(AB)x$ costs about $2n^3 + 2n^2$.

## ***Resources***
---
*3Blue1Brown for the composition picture; Strang's lecture 3 for the four views.*

- [3Blue1Brown, Matrix multiplication as composition](https://3blue1brown.com/lessons/matrix-multiplication): the derivation in this note, animated.
- [MIT 18.06SC, Lecture 3: Multiplication and inverse matrices](https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011): Strang goes through rows, columns, outer products and blocks.
- [Gilbert Strang, Lecture Notes for Linear Algebra (2021)](https://math.mit.edu/~gs/LectureNotes/): "Matrix-matrix multiplication AB" in Part 1.
- [Introduction to Applied Linear Algebra](https://web.stanford.edu/~boyd/vmls/): chapter 10, with complexity counts.

## ***Related Notes***
---
*Matrix multiplication is the most-optimized operation in computing; much of the GPU folder is about it.*

- [[Matrices as Linear Transformations]] — Previous note.
- [[Linear Systems and Gaussian Elimination]] — Next note. Undoing a matrix.
- [[Matrix Inverse]] — The matrix that multiplies to give $I$.
- [[Tiled Matrix Multiplication (GEMM)]] — Block multiplication on a GPU.
- [[Tensor Cores]] — Hardware that does small block products in one instruction.
- [[Roofline Model and Arithmetic Intensity]] — Why $2n^3$ work on $3n^2$ data runs fast.
- [[cuBLAS and cuDNN]] — The library call behind most `A @ B` in practice.
- [[Attention]] — $QK^\top$ and the product with $V$ are two matrix multiplications.
