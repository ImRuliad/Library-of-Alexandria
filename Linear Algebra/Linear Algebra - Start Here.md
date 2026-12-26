---
tags:
  - linear-algebra
  - map-of-content
  - reading-order
status: complete
sources:
  - https://math.mit.edu/~gs/LectureNotes/
  - https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011
  - https://textbooks.math.gatech.edu/ila/
  - https://linear.axler.net/
  - https://hefferon.net/linearalgebra/
  - https://web.stanford.edu/~boyd/vmls/
  - https://3blue1brown.com/topics/linear-algebra
  - https://people.maths.ox.ac.uk/trefethen/text.html
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#How to Use These Notes|How to Use These Notes]]
- [[#Reading Order|Reading Order]]
- [[#How the Ideas Connect|How the Ideas Connect]]
- [[#Notation|Notation]]
- [[#The Big Theorem in One Place|The Big Theorem in One Place]]
- [[#Where Linear Algebra Shows Up in This Vault|Where Linear Algebra Shows Up in This Vault]]
- [[#Resources|Resources]]

## ***TL;DR***
---
*Twenty notes that teach linear algebra from first principles, in six parts. Read them in order. Each note builds intuition first, derives every result instead of stating it, and ends with worked numeric examples and exercises with folded answers.*

- **Start with** [[Vectors and Linear Combinations]]. The only prerequisite is high-school algebra.
- **Each note opens** with a TL;DR that lists its prerequisites and the next note.
- **The path:** vectors and matrices → solving $Ax = b$ → vector spaces and rank → orthogonality and least squares → determinants and eigenvalues → the SVD and numerical computation.
- **Time:** about one to two hours per note if you do the examples and exercises by hand.

## ***How to Use These Notes***
---
*Linear algebra is learned by computing. Reading the derivations is not enough; the worked examples are there to be redone.*

1. **Read the TL;DR**, then the Problem and Intuition sections, before any formulas. Know what question the note answers.
2. **Follow each derivation with a pencil.** Every step is meant to be checkable from earlier notes. If a step is not clear, the link next to it points to where the idea was introduced.
3. **Redo every worked example without looking**, then compare. The examples reuse the same few matrices across notes (for instance $\begin{bmatrix} 1 & 2 & 1 \\ 3 & 8 & 1 \\ 0 & 4 & 1\end{bmatrix}$ in elimination, LU and determinants, and $\begin{bmatrix} 2 & 1 \\ 1 & 2\end{bmatrix}$ in change of basis, eigenvalues and symmetric matrices) so you can watch one object from several angles.
4. **Do the exercises before opening the answers.** Answers are in folded callouts.
5. **Check with a computer afterwards**, not instead. In Python: `import numpy as np`, then `np.linalg.solve`, `np.linalg.eig`, `np.linalg.svd`, `np.linalg.matrix_rank`, `np.linalg.cond`.
6. **Watch the matching 3Blue1Brown lesson** for any note whose picture does not click. The geometric pictures in these notes follow that series.

## ***Reading Order***
---
*Six parts. Within each part, the order matters; the parts themselves also build on each other.*

| # | Note | What you will be able to do |
|---|---|---|
| **Part 1** | **Vectors and Matrices** | |
| 1 | [[Vectors and Linear Combinations]] | Add and scale vectors; decide whether a target is in a span |
| 2 | [[Dot Product, Length and Angle]] | Compute lengths, angles, projections onto a line; prove Cauchy-Schwarz |
| 3 | [[Matrices as Linear Transformations]] | Build the matrix of any linear map; compute $Ax$ two ways |
| 4 | [[Matrix Multiplication]] | Derive and use the product four ways; count FLOPs |
| **Part 2** | **Solving Linear Systems** | |
| 5 | [[Linear Systems and Gaussian Elimination]] | Solve $Ax = b$ by elimination; recognize no or infinitely many solutions |
| 6 | [[Matrix Inverse]] | Invert by Gauss-Jordan; know when an inverse exists and when not to use one |
| 7 | [[LU Factorization]] | Factor $A = LU$ and $PA = LU$; solve many right-hand sides cheaply; pivot |
| **Part 3** | **Vector Spaces** | |
| 8 | [[Vector Spaces and Subspaces]] | Test for subspaces; find column spaces and null spaces |
| 9 | [[Linear Independence, Basis and Dimension]] | Test independence; find coordinates; prove dimension is well defined |
| 10 | [[Rank and the Four Fundamental Subspaces]] | Find rank, all four subspaces, and the complete solution of $Ax = b$ |
| 11 | [[Change of Basis]] | Translate vectors and matrices between bases; use similarity |
| **Part 4** | **Orthogonality** | |
| 12 | [[Orthogonal Projections]] | Project onto any subspace; derive the normal equations |
| 13 | [[Least Squares]] | Fit lines and curves to data; derive the fit by geometry and calculus |
| 14 | [[Gram-Schmidt and QR Factorization]] | Orthonormalize a basis; factor $A = QR$; solve least squares stably |
| **Part 5** | **Determinants and Eigenvalues** | |
| 15 | [[Determinants]] | Derive the determinant from three properties; compute it from pivots |
| 16 | [[Eigenvalues and Eigenvectors]] | Find eigenvalues and eigenvectors; check them with trace and determinant |
| 17 | [[Diagonalization and Matrix Powers]] | Compute $A^k$, solve recurrences (Fibonacci) and $du/dt = Au$ |
| 18 | [[Symmetric Matrices and Positive Definiteness]] | Use the spectral theorem; test positive definiteness five ways |
| **Part 6** | **The SVD and Computation** | |
| 19 | [[Singular Value Decomposition]] | Compute an SVD; find the best low-rank approximation; use the pseudoinverse and PCA |
| 20 | [[Conditioning and Numerical Stability]] | Judge when an answer can be trusted; pick stable algorithms |

## ***How the Ideas Connect***
---
*Every arrow means "is used to derive".*

```mermaid
graph TD
    V[Vectors and combinations] --> D[Dot product]
    V --> M[Matrices as maps]
    M --> MM[Matrix multiplication]
    MM --> GE[Gaussian elimination]
    GE --> INV[Inverse]
    GE --> LU[LU]
    GE --> VS[Subspaces]
    VS --> B[Basis and dimension]
    B --> R[Rank and four subspaces]
    B --> CB[Change of basis]
    D --> P[Projections]
    R --> P
    P --> LS[Least squares]
    P --> QR[Gram-Schmidt and QR]
    LS --> QR
    LU --> DET[Determinants]
    DET --> EIG[Eigenvalues]
    CB --> DIAG[Diagonalization]
    EIG --> DIAG
    QR --> SYM[Symmetric and positive definite]
    DIAG --> SYM
    SYM --> SVD[SVD]
    R --> SVD
    SVD --> COND[Conditioning]
    LU --> COND
```

Three threads run through the whole folder:
- **$Ax = b$:** when it can be solved (column space), how many solutions (null space), how to solve it (LU), what to do when it cannot be solved (least squares), and how accurately (conditioning).
- **Good bases:** coordinates (basis), perpendicular bases (QR), eigenvector bases (diagonalization), and the best pair of perpendicular bases for any matrix (SVD).
- **Factorizations:** $A = LU$, $A = CR$, $A = QR$, $A = X\Lambda X^{-1}$, $A = Q\Lambda Q^\top$, $A = U\Sigma V^\top$. Each one is a compact record of an algorithm.

## ***Notation***
---
*The same symbols are used in every note.*

| Symbol | Meaning |
|---|---|
| $\mathbb{R}^n$ | All lists of $n$ real numbers |
| $v, w, x, b$ | Vectors, always columns |
| $A$ ($m \times n$) | Matrix with $m$ rows and $n$ columns; $a_{ij}$ is row $i$, column $j$ |
| $e_j$ | Standard basis vector: 1 in position $j$, 0 elsewhere |
| $I$ | Identity matrix |
| $A^\top$ | Transpose: rows become columns |
| $v \cdot w = v^\top w$ | Dot product |
| $\|v\|$ | Length (2-norm) |
| $C(A)$, $N(A)$ | Column space, null space |
| $C(A^\top)$, $N(A^\top)$ | Row space, left null space |
| $r$ | Rank |
| $\lambda$, $x$ | Eigenvalue, eigenvector |
| $\sigma_i$, $u_i$, $v_i$ | Singular value, left and right singular vectors |
| $\kappa(A)$ | Condition number $\sigma_1/\sigma_n$ |

## ***The Big Theorem in One Place***
---
*For a square $n\times n$ matrix $A$, all of these say the same thing. Each note adds a line.*

| Statement | Note |
|---|---|
| $A$ is invertible | [[Matrix Inverse]] |
| Elimination finds $n$ nonzero pivots | [[Linear Systems and Gaussian Elimination]] |
| $Ax = b$ has exactly one solution for every $b$ | [[Linear Systems and Gaussian Elimination]] |
| $Ax = 0$ only for $x = 0$, so $N(A) = \{0\}$ | [[Vector Spaces and Subspaces]] |
| The columns are independent and span $\mathbb{R}^n$ (a basis) | [[Linear Independence, Basis and Dimension]] |
| $\operatorname{rank}A = n$ | [[Rank and the Four Fundamental Subspaces]] |
| $\det A \ne 0$ | [[Determinants]] |
| $0$ is not an eigenvalue | [[Eigenvalues and Eigenvectors]] |
| All singular values are positive, $\sigma_n > 0$ | [[Singular Value Decomposition]] |
| $\kappa(A) < \infty$ | [[Conditioning and Numerical Stability]] |

## ***Where Linear Algebra Shows Up in This Vault***
---
*These notes give the background for a large part of the GPU, compiler and ML folders.*

- **Matrix multiplication at speed:** [[Tiled Matrix Multiplication (GEMM)]], [[Tensor Cores]], [[CUTLASS and CuTe]], [[cuBLAS and cuDNN]], [[Grouped GEMM and Ragged Batches]], [[GEMM Autotuning and Kernel Selection]], [[Roofline Model and Arithmetic Intensity]].
- **Factorizations and solvers on GPUs:** [[Dense LU and Cholesky Factorization on GPUs]], [[Dense QR and Eigensolvers on GPUs]], [[Batched Eigenvalue and SVD Solvers on GPUs]], [[Batched Small-Matrix Linear Algebra]], [[Task-Based Runtimes for Dense Linear Algebra]], [[Tile Low-Rank and Mixed-Precision Tile Cholesky]], [[Tridiagonal and Banded Solvers on GPUs]].
- **Sparse and iterative methods:** [[Sparse Linear Algebra on GPUs]], [[Sparse Matrix-Matrix Multiplication (SpGEMM) on GPUs]], [[Sparse Triangular Solve Kernels]], [[Krylov Solvers on GPUs]], [[Level-Scheduled Sparse LU Inside One Thread Block]], [[HPCG and HPG-MxP Optimization]].
- **Numerics:** [[Rounding-Error Analysis for GPU Kernels]], [[Tensor Core Accumulation Numerics]], [[Floating-Point Emulation on Tensor Cores]], [[Reproducible Floating-Point Summation]].
- **Machine learning:** [[Attention]] (dot products and two matrix multiplies), [[Positional Encoding]] (rotation matrices), [[Tokenization and Embeddings]] (vectors and cosine similarity), [[Residual Stream and Normalization]], [[Optimizers]] (gradients and curvature), [[Quantization]], [[Random Hadamard Transforms in Low-Precision Training Kernels]] (orthogonal transforms).

## ***Resources***
---
*If you want a single companion text, use Strang. If you want proofs in an abstract setting, use Axler. If you want pictures, use 3Blue1Brown and Margalit and Rabinoff.*

**Courses and lecture notes**
- [MIT 18.06SC Linear Algebra (OCW)](https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011): Gilbert Strang's video lectures, problem sets and recitations. The order of this folder follows it closely.
- [Gilbert Strang, Lecture Notes for Linear Algebra (2021)](https://math.mit.edu/~gs/LectureNotes/): starts from $A = CR$ and covers everything here plus applications to data.

**Free textbooks**
- [Interactive Linear Algebra (Margalit and Rabinoff)](https://textbooks.math.gatech.edu/ila/): Georgia Tech's open text with interactive figures.
- [Sheldon Axler, Linear Algebra Done Right](https://linear.axler.net/): open-access fourth edition, proof-based.
- [Jim Hefferon, Linear Algebra](https://hefferon.net/linearalgebra/): free, with many exercises and worked answers.
- [Boyd and Vandenberghe, Introduction to Applied Linear Algebra](https://web.stanford.edu/~boyd/vmls/): vectors, matrices and least squares in data science and engineering.

**Pictures and numerics**
- [3Blue1Brown, Essence of Linear Algebra](https://3blue1brown.com/topics/linear-algebra): short animated lessons for the geometric intuition.
- [Trefethen and Bau, Numerical Linear Algebra](https://people.maths.ox.ac.uk/trefethen/text.html): how the algorithms behave in floating point; the next book after these notes if you are heading toward GPU solvers.
