---
tags:
  - linear-algebra
  - vectors-and-matrices
  - dot-product
  - norms
  - cauchy-schwarz
status: complete
sources:
  - https://math.mit.edu/~gs/LectureNotes/
  - https://textbooks.math.gatech.edu/ila/
  - https://web.stanford.edu/~boyd/vmls/
  - https://hefferon.net/linearalgebra/
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Intuition|Intuition]]
- [[#Definitions|Definitions]]
    - [[#The Dot Product|The Dot Product]]
    - [[#Length|Length]]
    - [[#Unit Vectors|Unit Vectors]]
- [[#Derivations|Derivations]]
    - [[#Why the Dot Product Measures the Angle|Why the Dot Product Measures the Angle]]
    - [[#The Cauchy-Schwarz Inequality|The Cauchy-Schwarz Inequality]]
    - [[#The Triangle Inequality|The Triangle Inequality]]
    - [[#Projecting One Vector onto Another|Projecting One Vector onto Another]]
- [[#Worked Examples|Worked Examples]]
- [[#Common Mistakes|Common Mistakes]]
- [[#Exercises|Exercises]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*The dot product multiplies two vectors component by component and adds the results. That one number tells you their lengths, the angle between them, and how much of one points along the other.*

- **Definition:** $v \cdot w = v_1 w_1 + v_2 w_2 + \cdots + v_n w_n$. A single number, not a vector.
- **Length:** $\|v\| = \sqrt{v \cdot v}$. This is Pythagoras in $n$ dimensions.
- **Angle:** $v \cdot w = \|v\|\,\|w\|\cos\theta$. So $v \cdot w = 0$ exactly when $v$ and $w$ are perpendicular.
- **Cauchy-Schwarz:** $|v \cdot w| \le \|v\|\,\|w\|$, which is why $\cos\theta$ always lands in $[-1, 1]$.
- **Projection:** the part of $v$ along $w$ is $\dfrac{v \cdot w}{w \cdot w}\, w$.
- **Prerequisites:** [[Vectors and Linear Combinations]]. **Next:** [[Matrices as Linear Transformations]].

## ***The Problem***
---
*Adding and scaling tell you nothing about size or direction. To ask "how long is this?" or "how similar are these two?" you need a way to turn two vectors into a number.*

A search engine stores each document as a vector of word counts. A query is also a vector. Which document is "closest in meaning" to the query? Not the one with the most words in common (long documents would always win), but the one pointing in the most similar **direction**. That is an angle question, and the dot product answers it. The same calculation scores every query against every key in transformer [[Attention]].

## ***Intuition***
---
*The dot product asks: how much do these two vectors agree? Big and positive means they point the same way, zero means they are unrelated (perpendicular), negative means they point in opposing directions.*

Picture shining a light straight down onto the line of $w$. The shadow of $v$ on that line has signed length $\|v\|\cos\theta$. The dot product is that shadow length times $\|w\|$.

- $v$ and $w$ point the same way: shadow is long and positive, dot product is large and positive.
- $v$ is perpendicular to $w$: no shadow, dot product is $0$.
- $v$ points backwards relative to $w$: shadow is negative, dot product is negative.

## ***Definitions***
---
*Three definitions. Every claim in the derivations follows from these and ordinary algebra.*

#### **The Dot Product**
For $v, w \in \mathbb{R}^n$:

$$
v \cdot w = \sum_{i=1}^{n} v_i w_i = v_1 w_1 + v_2 w_2 + \cdots + v_n w_n.
$$

*In plain English: multiply matching components, then add.* In matrix notation it is written $v^\top w$ (a row times a column, see [[Matrix Multiplication]]).

Properties, each checked directly from the sum:
- **Symmetric:** $v \cdot w = w \cdot v$.
- **Linear in each slot:** $(cu + dv) \cdot w = c(u \cdot w) + d(v \cdot w)$.
- **Positive:** $v \cdot v = v_1^2 + \cdots + v_n^2 \ge 0$, and it equals $0$ only when $v = 0$.

#### **Length**
The **length** (or **norm**, or 2-norm) of $v$ is

$$
\|v\| = \sqrt{v \cdot v} = \sqrt{v_1^2 + \cdots + v_n^2}.
$$

*In plain English: this is the Pythagorean theorem.* In 2D, $v = (3,4)$ is the hypotenuse of a right triangle with legs 3 and 4, so its length is $\sqrt{9 + 16} = 5$. In 3D, apply Pythagoras twice: the diagonal of the floor is $\sqrt{v_1^2 + v_2^2}$, and then the vertical leg $v_3$ adds on to give $\sqrt{v_1^2 + v_2^2 + v_3^2}$. The same pattern continues to any $n$.

Scaling scales length: $\|cv\| = \sqrt{c^2 (v \cdot v)} = |c|\,\|v\|$.

The **distance** between $v$ and $w$ is $\|v - w\|$.

#### **Unit Vectors**
A **unit vector** has length 1. To turn any nonzero $v$ into a unit vector pointing the same way, divide by its length:

$$
u = \frac{v}{\|v\|}.
$$

Example: $v = (3, 4)$ gives $u = (0.6, 0.8)$, and $0.6^2 + 0.8^2 = 0.36 + 0.64 = 1$. ✓ This step is called **normalizing**.

## ***Derivations***
---
*Nothing here is to be memorized. Each result is derived from the definitions so you can rebuild it if you forget.*

#### **Why the Dot Product Measures the Angle**
Draw $v$ and $w$ from the same point, with angle $\theta$ between them. The third side of the triangle is $v - w$. The **law of cosines** from trigonometry says

$$
\|v - w\|^2 = \|v\|^2 + \|w\|^2 - 2\|v\|\,\|w\|\cos\theta.
$$

Now compute the left side using only the dot product rules:

$$
\|v - w\|^2 = (v - w)\cdot(v - w) = v\cdot v - 2\,v\cdot w + w\cdot w = \|v\|^2 - 2\,v\cdot w + \|w\|^2.
$$

Set the two expressions equal. The $\|v\|^2$ and $\|w\|^2$ terms cancel, leaving $-2\,v\cdot w = -2\|v\|\,\|w\|\cos\theta$, so

$$
\boxed{\,v \cdot w = \|v\|\,\|w\|\cos\theta\,}
\qquad\text{equivalently}\qquad
\cos\theta = \frac{v \cdot w}{\|v\|\,\|w\|}.
$$

*In plain English: the dot product is the product of the lengths, discounted by how far apart the directions are.* The fraction on the right is called **cosine similarity**. It ignores length entirely, which is why it is used to compare embeddings.

**Perpendicular test.** $\theta = 90°$ exactly when $\cos\theta = 0$, exactly when $v \cdot w = 0$. Vectors with $v \cdot w = 0$ are called **orthogonal**. This test works in any dimension, where you cannot draw a right angle.

#### **The Cauchy-Schwarz Inequality**
In $n$ dimensions we *define* the angle by $\cos\theta = \frac{v\cdot w}{\|v\|\|w\|}$. For that to make sense the fraction must lie in $[-1, 1]$. Here is a proof that it always does, using nothing but the fact that a squared length is never negative.

Take $w \ne 0$ and any number $t$. Then

$$
0 \le \|v - t w\|^2 = (v - tw)\cdot(v - tw) = \|v\|^2 - 2t\,(v\cdot w) + t^2 \|w\|^2.
$$

The right side is a quadratic in $t$ that is never negative. A quadratic $at^2 + bt + c$ that never goes below zero has at most one real root, so its discriminant satisfies $b^2 - 4ac \le 0$. Here $a = \|w\|^2$, $b = -2(v\cdot w)$, $c = \|v\|^2$:

$$
4(v\cdot w)^2 - 4\|w\|^2\|v\|^2 \le 0
\quad\Longrightarrow\quad
|v \cdot w| \le \|v\|\,\|w\|.
$$

Equality holds exactly when $\|v - tw\| = 0$ for some $t$, that is, when $v$ is a multiple of $w$ (the two vectors lie on one line).

#### **The Triangle Inequality**
"A side of a triangle is never longer than the other two sides together." Proof:

$$
\|v + w\|^2 = \|v\|^2 + 2\,v\cdot w + \|w\|^2 \le \|v\|^2 + 2\|v\|\|w\| + \|w\|^2 = (\|v\| + \|w\|)^2,
$$

using Cauchy-Schwarz in the middle step. Take square roots: $\|v + w\| \le \|v\| + \|w\|$.

#### **Projecting One Vector onto Another**
We want the multiple $p = \hat{c}\,w$ of $w$ that is closest to $v$. The closest point is where the leftover $e = v - \hat{c}\,w$ is perpendicular to $w$ (think of dropping a perpendicular to a line). So require $e \cdot w = 0$:

$$
(v - \hat{c}\,w)\cdot w = 0
\;\Longrightarrow\;
v\cdot w - \hat{c}\,(w\cdot w) = 0
\;\Longrightarrow\;
\hat{c} = \frac{v \cdot w}{w \cdot w}.
$$

So the projection of $v$ onto the line through $w$ is

$$
p = \frac{v\cdot w}{w\cdot w}\, w.
$$

*In plain English: measure how much $v$ agrees with $w$, divide by how long $w$ is (squared), and go that far along $w$.* This one formula grows into [[Orthogonal Projections]] and [[Least Squares]].

## ***Worked Examples***
---
*Work each by hand. The numbers are chosen so the arithmetic stays clean.*

#### **Example 1 Dot Product and Angle**
$v = (3, 4)$, $w = (5, 12)$.
- $v \cdot w = 3 \cdot 5 + 4 \cdot 12 = 15 + 48 = 63$.
- $\|v\| = \sqrt{9 + 16} = 5$, $\|w\| = \sqrt{25 + 144} = 13$.
- $\cos\theta = \dfrac{63}{5 \cdot 13} = \dfrac{63}{65} \approx 0.9692$, so $\theta \approx 14.25°$. They point in nearly the same direction.

#### **Example 2 Perpendicular Vectors in 3D**
$v = (1, 2, 2)$, $w = (2, 1, -2)$. Then $v\cdot w = 2 + 2 - 4 = 0$. They are perpendicular, even though you would struggle to see it from the numbers. Both have length $\sqrt{1 + 4 + 4} = 3$.

#### **Example 3 Projection**
Project $v = (3, 4)$ onto $w = (1, 1)$.
- $v\cdot w = 3 + 4 = 7$, $w \cdot w = 1 + 1 = 2$.
- $p = \tfrac{7}{2}(1, 1) = (3.5, 3.5)$.
- Leftover $e = v - p = (-0.5, 0.5)$.
- **Check** that $e \perp w$: $e\cdot w = -0.5 + 0.5 = 0$. ✓
- **Check** Pythagoras: $\|p\|^2 + \|e\|^2 = 24.5 + 0.5 = 25 = \|v\|^2$. ✓

#### **Example 4 Cosine Similarity of Word Counts**
Two documents over the words (gpu, kernel, recipe): $d_1 = (4, 2, 0)$, $d_2 = (2, 1, 0)$, and a third $d_3 = (0, 0, 5)$.
- $d_1$ vs $d_2$: $d_1 \cdot d_2 = 8 + 2 = 10$, $\|d_1\| = \sqrt{20}$, $\|d_2\| = \sqrt{5}$, so $\cos\theta = 10 / \sqrt{100} = 1$. Same topic, different length.
- $d_1$ vs $d_3$: $d_1 \cdot d_3 = 0$. Completely unrelated topics.

## ***Common Mistakes***
---
*Most errors here are about what kind of object you end up with.*

- **Expecting a vector back.** $v \cdot w$ is a number. $(v \cdot w)\,u$ is a vector; $v\cdot(w\cdot u)$ is meaningless (a vector dotted with a number).
- **Writing $\|v + w\| = \|v\| + \|w\|$.** Only true when $v$ and $w$ point the same way. In general use the triangle inequality.
- **Dividing by $w$.** There is no division by a vector. In the projection formula you divide by the *number* $w \cdot w$.
- **Forgetting the square in $w\cdot w$.** The projection coefficient is $\frac{v\cdot w}{\|w\|^2}$, not $\frac{v\cdot w}{\|w\|}$. With $\|w\|$ alone you get the shadow *length*, not the shadow *vector*.

## ***Exercises***
---
*Answers are folded.*

1. Find the length of $(1, -2, 2, 4)$ and a unit vector in its direction.
2. Find the angle between $(1, 0)$ and $(1, \sqrt{3})$.
3. For which $k$ is $(1, k, 3)$ perpendicular to $(2, -1, 1)$?
4. Project $(2, 3)$ onto $(4, 0)$ and check that the leftover is perpendicular.

> [!NOTE]- Answers
> 1. $\sqrt{1 + 4 + 4 + 16} = 5$. Unit vector $(0.2, -0.4, 0.4, 0.8)$.
> 2. Dot product $= 1$, lengths $1$ and $2$, so $\cos\theta = 1/2$ and $\theta = 60°$.
> 3. $2 - k + 3 = 0$, so $k = 5$.
> 4. $\frac{8}{16}(4, 0) = (2, 0)$. Leftover $(0, 3)$, and $(0,3)\cdot(4,0) = 0$. ✓

## ***Resources***
---
*Strang and Hefferon both prove Cauchy-Schwarz; Boyd and Vandenberghe spend a chapter on norms and distances in applications.*

- [Gilbert Strang, Lecture Notes for Linear Algebra (2021)](https://math.mit.edu/~gs/LectureNotes/): "Dot products and lengths" in Part 1.
- [Interactive Linear Algebra, chapter on orthogonality](https://textbooks.math.gatech.edu/ila/): dot products, lengths and orthogonal vectors.
- [Introduction to Applied Linear Algebra (Boyd and Vandenberghe)](https://web.stanford.edu/~boyd/vmls/): chapter 3, "Norm and distance", including document similarity.
- [Jim Hefferon, Linear Algebra](https://hefferon.net/linearalgebra/): free text with a careful proof of Cauchy-Schwarz.

## ***Related Notes***
---
*The dot product reappears in nearly every later note.*

- [[Vectors and Linear Combinations]] — Previous note.
- [[Matrices as Linear Transformations]] — Next note. Each entry of $Ax$ is a dot product of a row of $A$ with $x$.
- [[Orthogonal Projections]] — Projection onto a plane instead of a line.
- [[Gram-Schmidt and QR Factorization]] — Building perpendicular vectors with repeated projections.
- [[Attention]] — Query-key scores are dot products, scaled by $1/\sqrt{d}$.
- [[Tokenization and Embeddings]] — Cosine similarity between embedding vectors.
- [[Reproducible Floating-Point Summation]] — Why a long dot product can give different answers in different summation orders.
