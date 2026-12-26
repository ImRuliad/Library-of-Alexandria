---
tags:
  - linear-algebra
  - svd-and-computation
  - svd
  - low-rank
  - pca
  - pseudoinverse
status: complete
sources:
  - https://math.mit.edu/~gs/LectureNotes/
  - https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011
  - https://drum.lib.umd.edu/items/30400812-51b4-4c66-9e21-57713c98d76b
  - https://www.doi.org/10.1007/BF02288367
  - https://people.maths.ox.ac.uk/trefethen/text.html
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
    - [[#Deriving the SVD from AᵀA|Deriving the SVD from AᵀA]]
    - [[#The Full and Reduced Forms|The Full and Reduced Forms]]
    - [[#A Sum of Rank-One Pieces|A Sum of Rank-One Pieces]]
    - [[#Bases for All Four Subspaces|Bases for All Four Subspaces]]
    - [[#Best Low-Rank Approximation|Best Low-Rank Approximation]]
    - [[#The Pseudoinverse|The Pseudoinverse]]
    - [[#Principal Component Analysis|Principal Component Analysis]]
- [[#How We Got Here|How We Got Here]]
- [[#Worked Examples|Worked Examples]]
- [[#Common Mistakes|Common Mistakes]]
- [[#Exercises|Exercises]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Every matrix, of any shape, is a rotation, then a stretch along the axes, then another rotation: $A = U\Sigma V^\top$. The stretch factors $\sigma_i$ (singular values) rank the directions by importance, and keeping only the largest few gives the best possible low-rank approximation of $A$.*

- **SVD:** $A = U\Sigma V^\top$ for any $m\times n$ $A$. $U$ ($m\times m$) and $V$ ($n\times n$) are orthogonal; $\Sigma$ is $m\times n$ with $\sigma_1 \ge \sigma_2 \ge \cdots \ge \sigma_r > 0$ on its diagonal, $r = \operatorname{rank}A$.
- **Key relation:** $Av_i = \sigma_iu_i$. Right singular vector $v_i$ maps to $\sigma_i$ times left singular vector $u_i$.
- **How to find it:** $v_i$ and $\sigma_i^2$ are eigenvectors and eigenvalues of $A^\top A$; then $u_i = Av_i/\sigma_i$.
- **Rank-one sum:** $A = \sigma_1u_1v_1^\top + \cdots + \sigma_ru_rv_r^\top$.
- **Eckart-Young:** the first $k$ terms are the closest rank-$k$ matrix to $A$; the error is $\sigma_{k+1}$ (spectral norm).
- **Uses:** pseudoinverse and least squares for any $A$, PCA, compression, rank and condition number.
- **Prerequisites:** [[Symmetric Matrices and Positive Definiteness]], [[Rank and the Four Fundamental Subspaces]]. **Next:** [[Conditioning and Numerical Stability]].

## ***The Problem***
---
*Eigenvalues only work for square matrices, and only well for symmetric ones. Most matrices in practice are rectangular: data tables, images, weight matrices. We want a decomposition that works for every matrix and reveals its most important directions.*

A $1000 \times 1000$ grayscale image is a matrix with a million numbers. Much of it is redundant: neighbouring rows look alike. If the matrix is close to a rank-20 matrix, it can be stored with $20 \times (1000 + 1000 + 1) \approx 40{,}000$ numbers, 25 times less. The SVD finds the best such approximation. The same idea compresses neural network weights (low-rank adapters store a weight update as the product of two thin matrices), denoises signals, and recommends movies.

## ***Intuition***
---
*Take the unit circle and apply $A$. The result is always an ellipse (possibly flattened). The longest axis of that ellipse has length $\sigma_1$ and points along $u_1$; it came from the input direction $v_1$. The next axis has length $\sigma_2$, along $u_2$, from $v_2$. The SVD records this: which perpendicular input directions go to which perpendicular output directions, and how much each is stretched.*

Read $A = U\Sigma V^\top$ right to left, applied to $x$:
1. $V^\top$: rotate (or reflect) so the special input directions $v_i$ line up with the axes.
2. $\Sigma$: stretch axis $i$ by $\sigma_i$ (and drop or pad dimensions if $m \ne n$).
3. $U$: rotate the axes onto the output directions $u_i$.

## ***Derivations***
---
*Everything comes from the spectral theorem applied to the symmetric matrix $A^\top A$.*

#### **Deriving the SVD from AᵀA**
$A^\top A$ is $n\times n$, symmetric and positive semidefinite. By the [[Symmetric Matrices and Positive Definiteness#The Spectral Theorem|spectral theorem]] it has orthonormal eigenvectors $v_1, \dots, v_n$ with eigenvalues $\lambda_i \ge 0$. Order them $\lambda_1 \ge \cdots \ge \lambda_r > 0 = \lambda_{r+1} = \cdots$. Define

$$
\sigma_i = \sqrt{\lambda_i}, \qquad u_i = \frac{Av_i}{\sigma_i} \quad (i = 1, \dots, r).
$$

**The $u_i$ are orthonormal:**

$$
u_i^\top u_j = \frac{(Av_i)^\top(Av_j)}{\sigma_i\sigma_j} = \frac{v_i^\top(A^\top Av_j)}{\sigma_i\sigma_j} = \frac{\lambda_j\,v_i^\top v_j}{\sigma_i\sigma_j} = \begin{cases} 1 & i = j \\ 0 & i \neq j \end{cases}.
$$

**And $Av_i = \sigma_iu_i$** by construction. For $i > r$, $\|Av_i\|^2 = v_i^\top A^\top Av_i = \lambda_i = 0$, so $Av_i = 0$. Collect these $n$ equations as columns:

$$
A\begin{bmatrix} v_1 & \cdots & v_n \end{bmatrix} = \begin{bmatrix} u_1 & \cdots & u_m \end{bmatrix}\Sigma \quad\Longrightarrow\quad AV = U\Sigma \quad\Longrightarrow\quad A = U\Sigma V^\top,
$$

after extending $u_1, \dots, u_r$ to an orthonormal basis $u_1, \dots, u_m$ of $\mathbb{R}^m$ (Gram-Schmidt) and using $V^{-1} = V^\top$. The extra $u$'s multiply zero rows of $\Sigma$, so any completion works.

Symmetrically, $AA^\top = U\Sigma\Sigma^\top U^\top$: the $u_i$ are eigenvectors of $AA^\top$ with the same nonzero eigenvalues $\sigma_i^2$.

#### **The Full and Reduced Forms**
- **Full SVD:** $U$ is $m \times m$, $\Sigma$ is $m \times n$, $V$ is $n \times n$.
- **Reduced (thin) SVD:** keep only the first $r$ columns of $U$ and $V$: $A = U_r\Sigma_rV_r^\top$ with $\Sigma_r$ the $r\times r$ diagonal of positive singular values. Same matrix, no zero padding.

#### **A Sum of Rank-One Pieces**
Multiplying out with the outer-product view of [[Matrix Multiplication]]:

$$
A = \sigma_1u_1v_1^\top + \sigma_2u_2v_2^\top + \cdots + \sigma_ru_rv_r^\top.
$$

Each $u_iv_i^\top$ is a rank-one matrix of "size" 1, and the $\sigma_i$ say how much of each is in $A$, in decreasing order. When $A$ is symmetric positive semidefinite, this is exactly the spectral decomposition: $u_i = v_i = q_i$ and $\sigma_i = \lambda_i$.

#### **Bases for All Four Subspaces**
The SVD hands you orthonormal bases for [[Rank and the Four Fundamental Subspaces|the four fundamental subspaces]]:

| Vectors | Orthonormal basis for |
|---|---|
| $v_1, \dots, v_r$ | Row space $C(A^\top)$ |
| $v_{r+1}, \dots, v_n$ | Null space $N(A)$ |
| $u_1, \dots, u_r$ | Column space $C(A)$ |
| $u_{r+1}, \dots, u_m$ | Left null space $N(A^\top)$ |

And $A$ maps the row-space basis to the column-space basis, one-to-one, with stretch factors $\sigma_i$. This is the cleanest statement of what a matrix does.

#### **Best Low-Rank Approximation**
Truncate the sum after $k$ terms: $A_k = \sum_{i=1}^k\sigma_iu_iv_i^\top$. The **Eckart-Young theorem** ([Eckart and Young, 1936](https://www.doi.org/10.1007/BF02288367)) says that among all matrices $B$ of rank at most $k$,

$$
\|A - A_k\|_2 = \sigma_{k+1} \le \|A - B\|_2,
\qquad
\|A - A_k\|_F = \sqrt{\sigma_{k+1}^2 + \cdots + \sigma_r^2} \le \|A - B\|_F.
$$

Here $\|M\|_2$ is the largest stretch $\max\|Mx\|/\|x\| = \sigma_1(M)$, and $\|M\|_F = \sqrt{\sum m_{ij}^2}$ is the Frobenius norm. *In plain English: cutting off the small singular values is the best possible way to compress a matrix, and the singular values tell you exactly how much you lose.*

**Why the spectral-norm error is $\sigma_{k+1}$:** $A - A_k = \sum_{i > k}\sigma_iu_iv_i^\top$ is itself an SVD, and its largest singular value is $\sigma_{k+1}$. (The proof that no other rank-$k$ $B$ does better uses a dimension count: the null space of $B$ has dimension $n - k$ and must meet the $(k+1)$-dimensional span of $v_1, \dots, v_{k+1}$; on a unit vector $x$ in that intersection, $\|(A - B)x\| = \|Ax\| \ge \sigma_{k+1}$.)

**Storage:** $A_k$ needs $k(m + n + 1)$ numbers instead of $mn$.

#### **The Pseudoinverse**
For any $A = U\Sigma V^\top$, define

$$
A^+ = V\Sigma^+U^\top, \qquad \Sigma^+ = \text{transpose of } \Sigma \text{ with each nonzero } \sigma_i \text{ replaced by } 1/\sigma_i.
$$

It inverts $A$ where $A$ can be inverted (row space $\leftrightarrow$ column space, $u_i \mapsto v_i/\sigma_i$) and sends the left null space to zero. Properties:
- If $A$ is invertible, $A^+ = A^{-1}$.
- If $A$ has independent columns, $A^+ = (A^\top A)^{-1}A^\top$, and $A^+b$ is the [[Least Squares|least squares]] solution.
- For any $A$, $\hat{x} = A^+b$ is the least squares solution with the smallest length. This is what `np.linalg.lstsq` and `np.linalg.pinv` compute.

#### **Principal Component Analysis**
Put $N$ data points in $\mathbb{R}^d$ as the rows of $X$ ($N\times d$), and subtract the mean of each column. The sample covariance is $\frac{1}{N - 1}X^\top X$. Its eigenvectors are the right singular vectors $v_i$ of $X$, and its eigenvalues are $\sigma_i^2/(N - 1)$. So:
- $v_1$ is the direction of greatest variance in the data (the first principal component), $v_2$ the next, perpendicular to $v_1$, and so on.
- Projecting each point onto $v_1, \dots, v_k$ (computing $XV_k$) is the best $k$-dimensional summary of the data in the least squares sense, by Eckart-Young.

## ***How We Got Here***
---
*The SVD was discovered several times in the 19th century and became a practical tool only with stable algorithms in the 1960s.*

| Year | Step | Source |
|---|---|---|
| 1873 to 1874 | Beltrami and Jordan independently derive the SVD for square real matrices | [Stewart, 1993](https://drum.lib.umd.edu/items/30400812-51b4-4c66-9e21-57713c98d76b) |
| 1889 | Sylvester derives it again | [Stewart](https://drum.lib.umd.edu/items/30400812-51b4-4c66-9e21-57713c98d76b) |
| 1907 to 1912 | Schmidt (for integral operators, including the approximation theorem) and Weyl (perturbation theory) | [Stewart](https://drum.lib.umd.edu/items/30400812-51b4-4c66-9e21-57713c98d76b) |
| 1936 | Eckart and Young prove the best low-rank approximation theorem in *Psychometrika* | [Eckart and Young](https://www.doi.org/10.1007/BF02288367) |
| 1965 to 1970 | Golub, Kahan and Reinsch give the stable algorithm still used today | [Trefethen and Bau](https://people.maths.ox.ac.uk/trefethen/text.html) |

## ***Worked Examples***
---
*Example 1 is the full computation by hand. Every number in it can be checked.*

#### **Example 1 SVD of a 2 by 2**
$$
A = \begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix}.
$$

**Step 1, $A^\top A$:**

$$
A^\top A = \begin{bmatrix} 3 & 4 \\ 0 & 5 \end{bmatrix}\begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix} = \begin{bmatrix} 25 & 20 \\ 20 & 25 \end{bmatrix}.
$$

**Step 2, eigen of $A^\top A$:** trace 50, determinant $625 - 400 = 225$. $\lambda^2 - 50\lambda + 225 = 0$, so $\lambda = 45, 5$. Eigenvectors $(1, 1)$ and $(-1, 1)$:

$$
\sigma_1 = \sqrt{45} = 3\sqrt5 \approx 6.708, \quad v_1 = \tfrac{1}{\sqrt2}(1, 1); \qquad \sigma_2 = \sqrt5 \approx 2.236, \quad v_2 = \tfrac{1}{\sqrt2}(-1, 1).
$$

**Step 3, $u_i = Av_i/\sigma_i$:**

$$
Av_1 = \tfrac{1}{\sqrt2}(3, 9), \quad u_1 = \frac{(3, 9)}{\sqrt2\cdot3\sqrt5} = \tfrac{1}{\sqrt{10}}(1, 3);
\qquad
Av_2 = \tfrac{1}{\sqrt2}(-3, 1), \quad u_2 = \frac{(-3, 1)}{\sqrt2\cdot\sqrt5} = \tfrac{1}{\sqrt{10}}(-3, 1).
$$

Check $u_1\cdot u_2 = \frac{1}{10}(-3 + 3) = 0$ ✓ and $\|u_1\| = 1$ ✓. Also $\sigma_1\sigma_2 = 3\sqrt5\cdot\sqrt5 = 15 = |\det A|$ ✓ (the area scaling is the product of the stretches).

**Step 4, rank-one pieces:**

$$
\sigma_1u_1v_1^\top = 3\sqrt5\cdot\frac{1}{\sqrt{20}}\begin{bmatrix} 1 & 1 \\ 3 & 3 \end{bmatrix} = \frac32\begin{bmatrix} 1 & 1 \\ 3 & 3\end{bmatrix} = \begin{bmatrix} 1.5 & 1.5 \\ 4.5 & 4.5 \end{bmatrix},
$$

$$
\sigma_2u_2v_2^\top = \sqrt5\cdot\frac{1}{\sqrt{20}}\begin{bmatrix} 3 & -3 \\ -1 & 1 \end{bmatrix} = \frac12\begin{bmatrix} 3 & -3 \\ -1 & 1\end{bmatrix} = \begin{bmatrix} 1.5 & -1.5 \\ -0.5 & 0.5 \end{bmatrix}.
$$

Sum: $\begin{bmatrix} 3 & 0 \\ 4 & 5 \end{bmatrix} = A$. ✓

**Step 5, best rank-one approximation:** $A_1 = \begin{bmatrix} 1.5 & 1.5 \\ 4.5 & 4.5 \end{bmatrix}$. The error $A - A_1 = \sigma_2u_2v_2^\top$ has spectral and Frobenius norm $\sigma_2 = \sqrt5 \approx 2.236$. (Frobenius check: $\sqrt{1.5^2 + 1.5^2 + 0.5^2 + 0.5^2} = \sqrt5$. ✓) Since $\sigma_1^2 / (\sigma_1^2 + \sigma_2^2) = 45/50$, the rank-one piece captures 90% of the "energy" $\|A\|_F^2 = 50$.

#### **Example 2 A Rank-One Matrix and Its Pseudoinverse**
$A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix} = \begin{bmatrix} 1 \\ 2\end{bmatrix}\begin{bmatrix} 1 & 2\end{bmatrix}$. With $u_1 = v_1 = \frac{1}{\sqrt5}(1, 2)$: $A = 5\,u_1v_1^\top$, so $\sigma_1 = 5$, $\sigma_2 = 0$, rank 1.

$$
A^+ = \frac15 v_1u_1^\top = \frac{1}{25}\begin{bmatrix} 1 & 2 \\ 2 & 4\end{bmatrix} = \begin{bmatrix} 0.04 & 0.08 \\ 0.08 & 0.16 \end{bmatrix}.
$$

$A$ has no inverse, but $A^+b$ is the shortest least squares solution. For $b = (1, 0)$: $A^+b = (0.04, 0.08)$, and $A(0.04, 0.08) = (0.2, 0.4)$, which is the projection of $b$ onto the column space, the line through $(1,2)$. ✓

#### **Example 3 Compression Arithmetic**
A $1000 \times 800$ matrix stored as rank 50 needs $50\cdot(1000 + 800 + 1) = 90{,}050$ numbers instead of $800{,}000$: about 11% of the storage. Whether that is acceptable depends on $\sigma_{51}, \sigma_{52}, \dots$; if they are small compared with $\sigma_1$, the picture is almost unchanged.

## ***Common Mistakes***
---
*Singular values are not eigenvalues, except for symmetric positive semidefinite matrices.*

- **Confusing $\sigma_i$ with $|\lambda_i|$.** $A = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ has eigenvalues $0, 0$ but singular values $1, 0$.
- **Choosing $u_i$ independently of $v_i$.** Eigenvectors of $AA^\top$ are only determined up to sign; pick $u_i = Av_i/\sigma_i$ so the signs match.
- **Unordered singular values.** Convention is $\sigma_1 \ge \sigma_2 \ge \cdots$; Eckart-Young needs it.
- **Computing the SVD via $A^\top A$ numerically.** Fine by hand; in floating point it squares the condition number. Libraries work on $A$ directly.

## ***Exercises***
---
*Answers are folded.*

1. Find the singular values of $\begin{bmatrix} 2 & 0 \\ 0 & -3 \end{bmatrix}$ and an SVD.
2. Find the SVD of the $2 \times 1$ matrix $\begin{bmatrix} 3 \\ 4 \end{bmatrix}$.
3. A $500\times 500$ matrix has singular values $\sigma_i = 2^{-i}$. What is the spectral-norm error of the best rank-10 approximation?
4. Show that $\|Ax\| \le \sigma_1\|x\|$ for every $x$.

> [!NOTE]- Answers
> 1. $\sigma = 3, 2$. $U = \begin{bmatrix} 0 & 1 \\ -1 & 0\end{bmatrix}$, $\Sigma = \operatorname{diag}(3, 2)$, $V = \begin{bmatrix} 0 & 1 \\ 1 & 0\end{bmatrix}$. Check: $U\Sigma V^\top = \begin{bmatrix} 0 & 2 \\ -3 & 0\end{bmatrix}V^\top = \begin{bmatrix} 2 & 0 \\ 0 & -3\end{bmatrix}$.
> 2. $A^\top A = 25$, $\sigma_1 = 5$, $v_1 = 1$, $u_1 = (0.6, 0.8)$. $A = u_1\cdot 5\cdot 1$.
> 3. $\sigma_{11} = 2^{-11} \approx 4.9\times10^{-4}$.
> 4. Write $x = \sum c_iv_i$. Then $Ax = \sum c_i\sigma_iu_i$ and $\|Ax\|^2 = \sum c_i^2\sigma_i^2 \le \sigma_1^2\sum c_i^2 = \sigma_1^2\|x\|^2$.

## ***Resources***
---
*Strang calls the SVD the climax of the course; lecture 29 and Part 7 of his notes cover it.*

- [MIT 18.06SC, Lecture 29: Singular value decomposition](https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011).
- [Gilbert Strang, Lecture Notes for Linear Algebra (2021)](https://math.mit.edu/~gs/LectureNotes/): Part 7, "Singular Values and Vectors", including low-rank approximation, PCA and image compression.
- [G. W. Stewart, On the Early History of the Singular Value Decomposition](https://drum.lib.umd.edu/items/30400812-51b4-4c66-9e21-57713c98d76b): *SIAM Review*, 1993.
- [Eckart and Young, The approximation of one matrix by another of lower rank](https://www.doi.org/10.1007/BF02288367): *Psychometrika*, 1936.
- [Trefethen and Bau, Numerical Linear Algebra](https://people.maths.ox.ac.uk/trefethen/text.html): lectures 4 and 5, the SVD as the first topic of the book.

## ***Related Notes***
---
*The SVD connects to almost every other note in this folder, and to several in the ML and GPU folders.*

- [[Symmetric Matrices and Positive Definiteness]] — Previous note.
- [[Conditioning and Numerical Stability]] — Next note. $\sigma_1/\sigma_n$ measures sensitivity.
- [[Rank and the Four Fundamental Subspaces]] — The SVD gives orthonormal bases for all four.
- [[Least Squares]] — Solved for any $A$ by the pseudoinverse.
- [[Batched Eigenvalue and SVD Solvers on GPUs]] — Computing many SVDs at once.
- [[Tile Low-Rank and Mixed-Precision Tile Cholesky]] — Storing big matrices as low-rank tiles.
- [[Quantization]] — Low-rank corrections are often combined with low-precision weights.
- [[Sparse Autoencoders and Interpretability]] — Another way of finding important directions in activations.
