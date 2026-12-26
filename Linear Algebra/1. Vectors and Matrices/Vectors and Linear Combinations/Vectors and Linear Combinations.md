---
tags:
  - linear-algebra
  - vectors-and-matrices
  - vectors
  - linear-combinations
  - span
status: complete
sources:
  - https://math.mit.edu/~gs/LectureNotes/
  - https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011
  - https://textbooks.math.gatech.edu/ila/
  - https://web.stanford.edu/~boyd/vmls/
  - https://3blue1brown.com/topics/linear-algebra
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Intuition|Intuition]]
- [[#Definitions|Definitions]]
    - [[#What a Vector Is|What a Vector Is]]
    - [[#The Two Operations|The Two Operations]]
    - [[#Linear Combinations|Linear Combinations]]
    - [[#Span|Span]]
- [[#Worked Examples|Worked Examples]]
- [[#Common Mistakes|Common Mistakes]]
- [[#Exercises|Exercises]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Linear algebra studies one operation: take some vectors, scale each by a number, and add the results. That is a linear combination. Almost every later idea (solving equations, matrices, subspaces, eigenvectors) is a question about which vectors you can or cannot reach this way.*

- **A vector** in $\mathbb{R}^n$ is an ordered list of $n$ real numbers, like $v = (2, 1)$. Picture it as an arrow from the origin to the point $(2,1)$.
- **You can do exactly two things** with vectors: add them (componentwise) and multiply them by a scalar (a single number).
- **A linear combination** of $v$ and $w$ is $cv + dw$ for any numbers $c, d$.
- **The span** of a set of vectors is the set of all their linear combinations. Two non-parallel vectors in $\mathbb{R}^2$ span the whole plane; two parallel ones span only a line.
- **Prerequisites:** none beyond high-school algebra. **Next:** [[Dot Product, Length and Angle]].

## ***The Problem***
---
*Many real questions are of the form "can I build this target out of these ingredients, and how much of each do I need?" Linear combinations are the exact language for that question.*

A recipe needs 4 units of protein and 9 units of carbs. Food A gives $(2, 1)$ per serving (2 protein, 1 carb). Food B gives $(-1, 3)$ per serving (imagine B is a supplement that *removes* 1 unit of protein). How many servings of each give exactly $(4, 9)$?

Written as vectors, the question is: find numbers $c$ and $d$ with

$$
c \begin{bmatrix} 2 \\ 1 \end{bmatrix} + d \begin{bmatrix} -1 \\ 3 \end{bmatrix} = \begin{bmatrix} 4 \\ 9 \end{bmatrix}.
$$

*In plain English: how much of ingredient A plus how much of ingredient B lands exactly on the target?* That single sentence is the seed of the whole subject. When there are thousands of ingredients and thousands of targets (pixels, model weights, sensor readings), you need the machinery in the rest of this folder. The answer here is $c = 3$, $d = 2$, worked out [[#Example 2 Hitting a Target|below]].

## ***Intuition***
---
*Think of vectors as moves on a grid. Adding vectors means doing one move after another. Scaling means doing the same move longer, shorter, or backwards.*

- $v = (2, 1)$ means "2 steps right, 1 step up".
- $v + w$ means "do move $v$, then do move $w$". Tip to tail. The order does not matter: you end in the same place.
- $3v$ means "do move $v$ three times" $= (6, 3)$. $-v$ means "do it backwards" $= (-2, -1)$. $0.5v$ means "go halfway" $= (1, 0.5)$.
- A linear combination $cv + dw$ means "some amount of move $v$, then some amount of move $w$".

The question "what is the span of $v$ and $w$?" becomes "if I may use moves $v$ and $w$ any number of times, forwards or backwards, including fractions, where can I end up?" With $v = (2,1)$ and $w = (-1,3)$ the answer is *anywhere in the plane*. With $v = (1, 2)$ and $u = (2, 4)$ the answer is only *the line through the origin in direction $(1,2)$*, because $u$ is just $2v$ and adds no new direction.

> [!Important] Key Takeaway
> Span is about **directions**, not about how many vectors you have. Extra vectors that point in a direction you can already build add nothing. This idea gets a precise name in [[Linear Independence, Basis and Dimension]].

## ***Definitions***
---
*Everything below is exact. Use these definitions to check any claim.*

#### **What a Vector Is**
A vector in $\mathbb{R}^n$ is an ordered $n$-tuple of real numbers:

$$
v = \begin{bmatrix} v_1 \\ v_2 \\ \vdots \\ v_n \end{bmatrix} \in \mathbb{R}^n.
$$

By convention vectors are **columns**. To save space we often write $v = (v_1, \dots, v_n)$, but it still means a column. $v_i$ is the $i$-th **component**. Two vectors are equal exactly when every component is equal. The **zero vector** $0 = (0, \dots, 0)$ is the "do nothing" move.

The same object has two pictures, and you should be able to switch between them:
1. **A point** at coordinates $(v_1, \dots, v_n)$.
2. **An arrow** from the origin to that point (or, equivalently, a displacement you can draw anywhere).

A third view matters in computing: a vector is **just a list of numbers**, such as an image of 784 pixels being a vector in $\mathbb{R}^{784}$ or a token embedding being a vector in $\mathbb{R}^{4096}$ ([[Tokenization and Embeddings]]). No picture exists in 784 dimensions, but every rule below still works, because the rules only use components.

#### **The Two Operations**
**Addition** (only for vectors of the same length):

$$
v + w = \begin{bmatrix} v_1 + w_1 \\ \vdots \\ v_n + w_n \end{bmatrix}
$$

**Scalar multiplication** (for any real number $c$):

$$
cv = \begin{bmatrix} c\,v_1 \\ \vdots \\ c\,v_n \end{bmatrix}
$$

*In plain English: both operations work one component at a time.* Because of that, they inherit the ordinary rules of arithmetic. For all vectors $u, v, w$ and numbers $c, d$:

| Rule | Statement | Why it holds |
|---|---|---|
| Commutative | $v + w = w + v$ | $v_i + w_i = w_i + v_i$ for each $i$ |
| Associative | $(u + v) + w = u + (v + w)$ | Same for real numbers in each component |
| Zero | $v + 0 = v$ | $v_i + 0 = v_i$ |
| Negatives | $v + (-v) = 0$ | $v_i - v_i = 0$ |
| Distributive (vectors) | $c(v + w) = cv + cw$ | $c(v_i + w_i) = cv_i + cw_i$ |
| Distributive (scalars) | $(c + d)v = cv + dv$ | $(c+d)v_i = cv_i + dv_i$ |
| Scalar associativity | $c(dv) = (cd)v$ | $c(dv_i) = (cd)v_i$ |
| One | $1v = v$ | $1 \cdot v_i = v_i$ |

These eight rules are all you will ever use. In [[Vector Spaces and Subspaces]] they become the *definition* of a vector space, which lets the same theory apply to polynomials, functions and matrices.

#### **Linear Combinations**
Given vectors $v_1, \dots, v_k$ in $\mathbb{R}^n$ and numbers $c_1, \dots, c_k$, the vector

$$
c_1 v_1 + c_2 v_2 + \cdots + c_k v_k
$$

is a **linear combination** of $v_1, \dots, v_k$. The numbers $c_i$ are the **coefficients** (or weights).

*In plain English: scale each vector, then add them up.* Special cases worth knowing:
- All coefficients 0 gives the zero vector. So $0$ is a linear combination of *any* set of vectors.
- One coefficient 1 and the rest 0 gives back that vector. So each $v_i$ is a combination of the set.
- Coefficients $\tfrac12, \tfrac12$ give the midpoint $\tfrac12(v + w)$.

#### **Span**
The **span** of $v_1, \dots, v_k$ is the set of *all* their linear combinations:

$$
\operatorname{span}(v_1, \dots, v_k) = \{\, c_1 v_1 + \cdots + c_k v_k \;:\; c_1, \dots, c_k \in \mathbb{R} \,\}.
$$

Possible shapes in $\mathbb{R}^3$, and why:
- **Just the origin**: only if every $v_i = 0$.
- **A line through the origin**: all $v_i$ are multiples of one nonzero vector.
- **A plane through the origin**: two non-parallel directions, and every other $v_i$ lies in their plane.
- **All of $\mathbb{R}^3$**: three directions that do not all lie in one plane.

A span always contains the origin (take all $c_i = 0$). So a line or plane that misses the origin is never a span.

## ***Worked Examples***
---
*Do each one on paper before reading the solution.*

#### **Example 1 Basic Arithmetic**
Let $v = (2, 1)$ and $w = (-1, 3)$.
- $v + w = (2 + (-1),\ 1 + 3) = (1, 4)$.
- $3v = (6, 3)$.
- $2v - w = (4, 2) - (-1, 3) = (4 - (-1),\ 2 - 3) = (5, -1)$.
- $\tfrac12(v + w) = (0.5, 2)$, the midpoint between the tips of $v$ and $w$.

#### **Example 2 Hitting a Target**
Find $c, d$ with $c(2, 1) + d(-1, 3) = (4, 9)$.

Write out each component as its own equation:

$$
\begin{aligned}
2c - d &= 4 \quad &\text{(first components)} \\
c + 3d &= 9 \quad &\text{(second components)}
\end{aligned}
$$

From the first, $d = 2c - 4$. Substitute into the second: $c + 3(2c - 4) = 9 \Rightarrow 7c - 12 = 9 \Rightarrow c = 3$. Then $d = 2(3) - 4 = 2$.

**Check:** $3(2,1) + 2(-1,3) = (6, 3) + (-2, 6) = (4, 9)$. ✓

Notice what happened: a question about vectors turned into a **system of linear equations**. That is not a coincidence. [[Linear Systems and Gaussian Elimination]] is exactly the study of this question.

#### **Example 3 A Span That Is Only a Line**
Let $v = (1, 2)$ and $u = (2, 4)$. Is $(3, 5)$ in their span?

Any combination is $c(1,2) + d(2,4) = (c + 2d,\ 2c + 4d) = (c + 2d)(1, 2)$. Every combination is a multiple of $(1,2)$, so the second component is always twice the first. For $(3,5)$ we would need $5 = 2 \cdot 3 = 6$. False. So $(3,5)$ is **not** in the span. The span is the line $y = 2x$.

#### **Example 4 A Plane in Three Dimensions**
Let $a = (1, 0, 1)$ and $b = (0, 1, 1)$. A general combination is

$$
s\,a + t\,b = (s,\ t,\ s + t).
$$

So a point $(x, y, z)$ is in the span exactly when $z = x + y$. That is a plane through the origin.
- Is $(2, 3, 5)$ in the span? $2 + 3 = 5$. Yes: $s = 2$, $t = 3$.
- Is $(2, 3, 4)$ in the span? $2 + 3 \ne 4$. No.

## ***Common Mistakes***
---
*These are the errors that cause confusion three notes later.*

- **Adding vectors of different lengths.** $(1, 2) + (1, 2, 3)$ is undefined. Not zero, not padded. Undefined.
- **Thinking more vectors means a bigger span.** $\operatorname{span}((1,2), (2,4), (3,6))$ is still just a line.
- **Forgetting the origin.** Every span contains $0$. A "span" that misses the origin is a mistake in the work.
- **Mixing up points and arrows.** The arrow $(1, 1)$ drawn starting at $(5, 5)$ is the same vector $(1,1)$. Only its length and direction matter.

## ***Exercises***
---
*Answers are folded. Open one only after you have an answer of your own.*

1. Compute $3(1, -2, 4) - 2(0, 1, -1)$.
2. Find $c, d$ with $c(1, 1) + d(1, -1) = (5, 1)$.
3. Is $(1, 1, 1)$ in the span of $(1, 0, 1)$ and $(0, 1, 1)$?
4. Describe the span of $(1, 0, 0)$, $(0, 1, 0)$ and $(1, 1, 0)$ in $\mathbb{R}^3$.

> [!NOTE]- Answers
> 1. $(3, -6, 12) - (0, 2, -2) = (3, -8, 14)$.
> 2. $c + d = 5$ and $c - d = 1$. Adding gives $2c = 6$, so $c = 3$, $d = 2$. Check: $(3+2, 3-2) = (5, 1)$.
> 3. Combinations are $(s, t, s + t)$. We need $s = 1$, $t = 1$, $s + t = 1$, but $1 + 1 = 2 \neq 1$. **No.**
> 4. The third vector is the sum of the first two, so it adds no new direction. The span is the plane $z = 0$ (the $xy$-plane).

## ***Resources***
---
*Strang's first chapter and the first two 3Blue1Brown lessons cover this note. Boyd and Vandenberghe show how vectors model real data.*

- [Gilbert Strang, Lecture Notes for Linear Algebra (2021)](https://math.mit.edu/~gs/LectureNotes/): Part 1, "Basic Ideas of Linear Algebra", opens with linear combinations.
- [MIT 18.06SC Linear Algebra (OCW)](https://www.ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011): Lecture 1, "The geometry of linear equations".
- [Interactive Linear Algebra (Margalit and Rabinoff)](https://textbooks.math.gatech.edu/ila/): free textbook with draggable pictures of spans.
- [Introduction to Applied Linear Algebra (Boyd and Vandenberghe)](https://web.stanford.edu/~boyd/vmls/): chapters 1 to 3 use vectors for documents, images and time series.
- [3Blue1Brown, Linear Algebra](https://3blue1brown.com/topics/linear-algebra): lessons on vectors, and on "linear combinations, span and basis vectors".

## ***Related Notes***
---
*Where this idea goes next, and where it already appears in the vault.*

- [[Linear Algebra - Start Here]] — Reading order for this folder.
- [[Dot Product, Length and Angle]] — Next note: measuring vectors.
- [[Matrices as Linear Transformations]] — A matrix times a vector is a linear combination of its columns.
- [[Linear Independence, Basis and Dimension]] — When extra vectors add nothing to a span.
- [[Tokenization and Embeddings]] — Words as vectors in a few thousand dimensions.
