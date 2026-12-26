---
tags:
  - compilers
  - foundations
  - polyhedral-model
  - static-analysis
  - cost-analysis
  - cache-modeling
  - ehrhart-polynomials
  - barvinok
  - presburger-arithmetic
  - generating-functions
status: complete
sources:
  - https://en.wikipedia.org/wiki/Ehrhart_polynomial
  - https://arxiv.org/pdf/1405.7647
  - https://matthbeck.github.io/ccd.html
  - https://pubsonline.informs.org/doi/fpi/10.1287/moor.19.4.769
  - https://pubsonline.informs.org/doi/10.1287/moor.22.3.545
  - https://drum.lib.umd.edu/items/1c8074a3-11f4-4eab-9530-613fcaf03521
  - https://api.crossref.org/works/10.1023%2FA%3A1008069920230
  - https://doi.org/10.1145/1023833.1023868
  - https://researchr.org/publication/VerdoolaegeSBLB04/bibtex
  - https://link.springer.com/doi/10.1007/s00453-006-1231-0
  - https://arxiv.org/pdf/math/0504059
  - https://math.ucdavis.edu/~latte/theory.php
  - https://www.math.ucdavis.edu/~deloera/researchsummary/barvinokalgorithm-latte1.pdf
  - https://barvinok.sourceforge.io/barvinok.pdf
  - https://www.cs.ox.ac.uk/people/christoph.haase/home/trends-in-arithmetic-theories/pdf/verdoolaege-trends-22.pdf
  - https://www.cecs.uci.edu/~papers/esweek06/cases/p74.pdf
  - https://popl18.sigplan.org/details/POPL-2018-papers/19/Analytical-Modeling-of-Cache-Behavior-for-Affine-Programs
  - https://arxiv.org/pdf/2001.01653
  - https://ar5iv.labs.arxiv.org/html/2203.14845
  - https://arxiv.org/pdf/1911.06664
  - https://ls12-www.cs.tu-dortmund.de/daes/media/documents/publications/downloads/2009-cgo.pdf
  - https://lists.llvm.org/pipermail/mlir-commits/2023-December/032816.html
  - https://mlir.llvm.org/doxygen/Barvinok_8cpp_source.html
  - https://github.com/llvm/llvm-project/blob/main/mlir/include/mlir/Analysis/Presburger/Barvinok.h
  - https://dylangeng.github.io/posts/2023/10/blog-post-1
  - https://arxiv.org/pdf/2310.13788
  - https://link.springer.com/article/10.1007/s10589-024-00632-1
  - https://arxiv.org/pdf/2605.22378
created: 2026-12-12
updated: 2026-12-25
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Lattice Points and Dilations|Lattice Points and Dilations]]
    - [[#Ehrhart's Theorem|Ehrhart's Theorem]]
    - [[#Rational Polytopes and Quasi-Polynomials|Rational Polytopes and Quasi-Polynomials]]
    - [[#Reciprocity and Pick's Theorem|Reciprocity and Pick's Theorem]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#From a Loop Nest to a Counting Problem|From a Loop Nest to a Counting Problem]]
    - [[#Parameters, Chambers and Piecewise Answers|Parameters, Chambers and Piecewise Answers]]
    - [[#Generating Functions and Brion's Theorem|Generating Functions and Brion's Theorem]]
    - [[#Barvinok's Signed Unimodular Decomposition|Barvinok's Signed Unimodular Decomposition]]
    - [[#Getting the Number Out - Evaluating at One|Getting the Number Out - Evaluating at One]]
    - [[#Interpolation, the Older Route|Interpolation, the Older Route]]
    - [[#Projections, Footprints and Z-Polytopes|Projections, Footprints and Z-Polytopes]]
    - [[#What Compilers Count|What Compilers Count]]
    - [[#Cache Models Built on Counting|Cache Models Built on Counting]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Counting the integer points inside a polytope tells a compiler how many times a loop body runs, how many array elements it touches and how many of those touches miss in cache. Ehrhart theory says the answer is a (quasi-)polynomial in the loop bounds, and Barvinok's algorithm computes that polynomial symbolically in polynomial time when the dimension is fixed.*

- **The question.** A loop nest with affine bounds is a polytope; its iterations are the integer points inside. "How many iterations, as a formula in $N$ and $M$?" is a parametric counting problem, and so are "how many distinct `A[i+j]` are touched?" and "how many accesses have a reuse distance larger than the cache?"
- **Ehrhart's answer (1962).** Scale a polytope with integer vertices by $t$ and the point count is a polynomial in $t$ of degree equal to the dimension, with the volume as leading coefficient. With rational vertices it becomes a *quasi-polynomial*: polynomial pieces that cycle with a period, written in practice with `floor` ([Wikipedia](https://en.wikipedia.org/wiki/Ehrhart_polynomial), [Breuer](https://arxiv.org/pdf/1405.7647)).
- **Barvinok's algorithm (1994).** Encode the points as a generating function, split it over vertex cones (Brion), break each cone into a short signed sum of unimodular cones whose generating functions have closed forms, then evaluate at $x = 1$. Polynomial time for fixed dimension, where only dimensions 1 to 4 had been known before ([Barvinok, MOR 1994](https://pubsonline.informs.org/doi/fpi/10.1287/moor.19.4.769)).
- **In compilers.** Pugh asked "how and why" in 1994; Clauss and Loechner built parametric Ehrhart polynomials for loop nests; Verdoolaege et al. made it parametric with Barvinok's method, which became the **barvinok** library on top of [[Loop Optimizations#The Polyhedral Model|isl]]. Users include WCET loop analyzers, memory-size reduction, and exact cache-miss models such as PolyCache and HayStack.
- **Late 2026:** barvinok 0.41.9 (manual dated July 2026) is still the reference tool, MLIR's Presburger library carries a work-in-progress Barvinok implementation, and mainstream production compilers still count trip counts with closed forms rather than general point counting.

---

## ***The Problem***

---

*Many compiler decisions need a number, not a yes or no: how much work, how much memory, how much traffic. When the program is a nest of affine loops, those numbers are counts of integer points in parametric polytopes, and simulating the loops to get them costs as much as running the program.*

Dependence analysis asks an **emptiness** question: is there an integer point where two accesses collide? Cost questions ask a **cardinality** question about the same kind of set. Pugh's 1994 list of why a compiler wants counts is still a good map: estimating loop execution time, memory and cache usage, floating-point operation counts, data that must be communicated in a distributed computation, load balance, and message-buffer sizes ([Pugh, PLDI 1994](https://drum.lib.umd.edu/items/1c8074a3-11f4-4eab-9530-613fcaf03521)).

Three things make this harder than it looks:

| Difficulty | Example | Why naive approaches fail |
|---|---|---|
| **Parameters** | `for i in 0..N, for j in i..M` | The answer must be a formula in $N, M$, not a number, and the formula changes shape depending on whether $N \le M$ |
| **Rational corners** | `for i, j with 2i + 2j <= t` | The count jumps only every second $t$, so no single polynomial fits |
| **Images, not domains** | Distinct elements of `A[2*i + j]` | Different iterations hit the same element, so the count is not the iteration count |

Enumerating every point answers one instance and costs time proportional to the problem size, which is exactly what a cost model must avoid. [[Loop Bound Analysis]] gets per-loop bounds by other means (ranking functions, abstract interpretation); counting gives the exact total for the affine fragment, triangular and skewed nests included.

---

## ***Foundations***

---

*The math in four steps: polytopes and their integer points, Ehrhart's polynomial for integer-vertex polytopes, quasi-polynomials once vertices are fractional, and the reciprocity law that ties counts of closed and open polytopes together.*

### Lattice Points and Dilations

*A polytope is the bounded solution set of linear inequalities; its lattice points are the solutions with integer coordinates. Dilating by $t$ multiplies every vertex by $t$.*

A **polytope** $P = \{\vec{x} \in \mathbb{R}^d : A\vec{x} \le \vec{b}\}$ (bounded). It is a **lattice polytope** if all its vertices have integer coordinates and **rational** if they are rational. The **Ehrhart function** counts lattice points of the $t$-th dilate:

$$
L_P(t) \;=\; \#\big(tP \cap \mathbb{Z}^d\big), \qquad t = 0, 1, 2, \dots
$$

**In plain English:** blow the shape up by a factor of $t$ and count the integer grid points inside, boundary included.

Two examples from the [Wikipedia article](https://en.wikipedia.org/wiki/Ehrhart_polynomial) and [Breuer's survey](https://arxiv.org/pdf/1405.7647):

- The unit cube $[0,1]^d$: $tP = [0,t]^d$ holds $L(t) = (t+1)^d$ points.
- The standard triangle with vertices $(0,0), (1,0), (0,1)$: $L(t) = \binom{t+2}{2} = \tfrac{(t+1)(t+2)}{2}$, the triangle numbers 1, 3, 6, 10, 15, ...

That triangle is also the iteration space of `for i in 0..=t, for j in 0..=t-i`, which is why compilers care.

### Ehrhart's Theorem

*For a lattice polytope, the count is a polynomial in the dilation factor whose degree is the dimension and whose top coefficient is the volume.*

Ehrhart showed in 1962 that for a $d$-dimensional lattice polytope, $L_P(t)$ is a polynomial of degree $d$ ([Wikipedia](https://en.wikipedia.org/wiki/Ehrhart_polynomial)):

$$
L_P(t) = c_d\, t^d + c_{d-1}\, t^{d-1} + \cdots + c_1 t + c_0
$$

- $c_d = \operatorname{vol}(P)$, the ordinary $d$-dimensional volume (for the standard lattice).
- $c_{d-1}$ is half the boundary's lattice-normalized surface area: sum each facet's $(d-1)$-volume divided by twice the covolume of its lattice.
- $c_0 = 1$ for a polytope, its Euler characteristic.

**In plain English:** for large $t$ the count is basically the volume times $t^d$; the next term corrects for the points sitting on the boundary; and at $t = 0$ the shape shrinks to the single point at the origin. Check on the triangle: $\tfrac{(t+1)(t+2)}{2} = \tfrac12 t^2 + \tfrac32 t + 1$, area $\tfrac12$, constant 1.

Stanley's non-negativity theorem (1980) adds structure: writing $L_P$ in the basis $\binom{t+d-i}{d}$, the coefficients (the $h^*$-vector) are non-negative integers ([Breuer, Thm. 7](https://arxiv.org/pdf/1405.7647)). For the triangle, $h^* = (1, 0, 0)$.

### Rational Polytopes and Quasi-Polynomials

*With fractional vertices the count is a quasi-polynomial: a different polynomial for each residue class of $t$, with period dividing the lcm of the vertex denominators.*

A **quasi-polynomial** is $L(t) = c_d(t)\,t^d + \dots + c_0(t)$ where each $c_i$ is periodic in $t$. For a rational polytope, $L_P$ is a quasi-polynomial, the leading coefficient is still the volume, and the lcm of the vertices' denominators is a period ([Breuer, Thm. 1](https://arxiv.org/pdf/1405.7647)).

Example: the half-size triangle with vertices $(0,0), (\tfrac12, 0), (0, \tfrac12)$, that is, the loop `for i, j >= 0 with 2i + 2j <= t`. Counting by brute force in plain Python:

| $t$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| $L(t)$ | 1 | 1 | 3 | 3 | 6 | 6 | 10 | 10 | 15 |

$$
L(t) = \begin{cases} \dfrac{(t+2)(t+4)}{8} & t \text{ even} \\[2mm] \dfrac{(t+1)(t+3)}{8} & t \text{ odd} \end{cases}
\qquad\equiv\qquad
L(t) = \frac{\big(\lfloor t/2 \rfloor + 1\big)\big(\lfloor t/2 \rfloor + 2\big)}{2}
$$

**In plain English:** the shape gains new points only every second step, so two polynomials alternate. The right-hand form hides the period inside a `floor`; that "step-polynomial" style is what compiler tools print, because a table of periodic coefficients grows with the period while a floor expression does not ([Verdoolaege and Woods](https://arxiv.org/pdf/math/0504059); [Verdoolaege 2022 slides](https://www.cs.ox.ac.uk/people/christoph.haase/home/trends-in-arithmetic-theories/pdf/verdoolaege-trends-22.pdf), which define a quasi-polynomial expression as "a rational polynomial expression with variables replaced by integer quasi affine expressions").

### Reciprocity and Pick's Theorem

*Plugging a negative dilation into the Ehrhart polynomial counts interior points, and in two dimensions the whole theory collapses to Pick's area formula.*

**Ehrhart-Macdonald reciprocity** (Macdonald 1971): for a $d$-dimensional polytope,

$$
L_P(-t) = (-1)^d\, \#\big(\mathbb{Z}^d \cap t\,P^\circ\big)
$$

where $P^\circ$ is the relative interior ([Breuer, Thm. 2](https://arxiv.org/pdf/1405.7647)). **In plain English:** the same formula, read backwards, counts the points strictly inside. For the triangle, $L(-t) = \tfrac{(t-1)(t-2)}{2}$, which gives 0, 0, 1, 3, 6, 10, 15 interior points for $t = 1..7$; brute force agrees. For a loop nest that is the difference between `<=` and `<` bounds on every face, for free.

In dimension 2, Ehrhart's coefficients reduce to **Pick's theorem**, $A = I + \tfrac{B}{2} - 1$ for a lattice polygon with $I$ interior and $B$ boundary points; the [Wikipedia article](https://en.wikipedia.org/wiki/Ehrhart_polynomial) calls Ehrhart theory "a higher-dimensional generalization of Pick's theorem". Pick has no direct analogue in 3D, which is one reason counting needs real algorithms there.

Reciprocity is not only theory. A May 2026 preprint computes Ehrhart polynomials of Gelfand-Tsetlin polytopes by interpolating, using reciprocity to get cheap values at negative dilations (often zero) instead of expensive positive ones, and reports about 1 ms where an earlier tool took about 491 s ([Alexandersson](https://arxiv.org/pdf/2605.22378)).

---

## ***How We Got Here***

---

*Ehrhart's 1960s theorem stayed in combinatorics until compiler writers in the 1990s needed symbolic counts; Barvinok's algorithm then made counting efficient, and the Leuven-Strasbourg line of work turned it into a parametric tool that polyhedral compilers could call.*

```mermaid
timeline
    title Counting integer points, from math to compilers
    1962 : Ehrhart - lattice point counts of dilated polytopes are (quasi-)polynomials
    1971 : Macdonald - reciprocity for interior points
    1994 : Barvinok - polynomial-time counting in fixed dimension (MOR)
         : Pugh - Counting solutions to Presburger formulas, how and why (PLDI)
    1996-1998 : Clauss and Loechner - parametric vertices, chambers, Ehrhart polynomials of loop nests by interpolation (PolyLib)
    1997 : Dyer and Kannan - simpler proof of Barvinok's algorithm
    2004 : LattE - first implementation of Barvinok's algorithm
         : Verdoolaege et al. (CASES) - analytical parametric Ehrhart polynomials via Barvinok
    2005-2007 : barvinok library; step-polynomials with floors; Algorithmica journal version
    2006 : Seghir and Loechner - counting images of polytopes for memory size (CASES)
    2009 : WCC loop analyzer counts polytope points for WCET loop bounds (CGO)
    2018-2019 : PolyCache (POPL) and HayStack (PLDI) - exact cache-miss counting
    2023-2026 : MLIR Presburger library gains generating functions and a Barvinok work in progress; barvinok 0.41.9
```

- **The math (1960s to 1980s).** Ehrhart's theorem, Macdonald's reciprocity and Stanley's $h^*$ results built a theory of *what* the counts look like, but computing them in more than a few dimensions remained hard.
- **Barvinok (1994).** Alexander Barvinok showed counting is polynomial-time for each fixed dimension; "previously such algorithms were known for dimensions d = 1, 2, 3, and 4 only" ([MOR 19(4)](https://pubsonline.informs.org/doi/fpi/10.1287/moor.19.4.769)). Dyer and Kannan then gave a simpler version needing "only very elementary properties of exponential sums" ([MOR 22(3)](https://pubsonline.informs.org/doi/10.1287/moor.22.3.545)).
- **Compilers ask (1994 to 1998).** In the same year, Bill Pugh's PLDI paper counted solutions of Presburger formulas symbolically with the Omega library and listed the compiler uses quoted in [[#The Problem|The Problem]] ([Pugh](https://drum.lib.umd.edu/items/1c8074a3-11f4-4eab-9530-613fcaf03521)). Philippe Clauss and Vincent Loechner at Strasbourg computed *parametric* Ehrhart polynomials for loop nests: find the parametric vertices, split parameter space into chambers, and on each chamber fit the polynomial by counting enough small instances (ICS 1996; [J. VLSI Signal Processing 19(2), 1998](https://api.crossref.org/works/10.1023%2FA%3A1008069920230)). This lived in PolyLib.
- **Barvinok goes parametric (2004 to 2007).** LattE (De Loera, Hemmecke, Tauzer, Yoshida, 2004) was "the first computer implementation of A. Barvinok's algorithm" ([LattE](https://math.ucdavis.edu/~latte/theory.php)), for fixed polytopes. Verdoolaege, Seghir, Beyls, Loechner and Bruynooghe replaced interpolation, which could take exponential time, blow up the output or fail outright, with an analytical extension of Barvinok's method that "always yields a solution" with polynomially sized output in fixed dimension (CASES 2004, [Algorithmica 48, 2007](https://link.springer.com/doi/10.1007/s00453-006-1231-0)). That code became the **barvinok** library.
- **Uses spread (2006 onward).** Exact memory sizes for array contraction ([Seghir and Loechner, CASES 2006](https://www.cecs.uci.edu/~papers/esweek06/cases/p74.pdf)), WCET loop bounds in the WCC compiler ([Lokuciejewski et al., CGO 2009](https://ls12-www.cs.tu-dortmund.de/daes/media/documents/publications/downloads/2009-cgo.pdf)), and closed-form cache-miss models ([PolyCache, POPL 2018](https://popl18.sigplan.org/details/POPL-2018-papers/19/Analytical-Modeling-of-Cache-Behavior-for-Affine-Programs); [HayStack, PLDI 2019](https://arxiv.org/pdf/2001.01653)).

---

## ***How It Works***

---

*Turn the loop nest or access set into a parametric polytope, represent its lattice points as a rational generating function, decompose that function into pieces with closed forms, and collapse it to a count; parameters split the answer into chambers, each with its own quasi-polynomial.*

```mermaid
flowchart TD
    A["Affine loop nest / Presburger set<br/>{ S[i,j] : 0 <= i < N and i <= j < M }"] --> B["Parametric polytope P(N,M)<br/>+ existential variables eliminated or handled"]
    B --> C["Parametric vertices and chambers<br/>(Clauss-Loechner decomposition)"]
    C --> D["Per vertex: tangent cone<br/>(Brion's theorem: GF of P = sum of vertex-cone GFs)"]
    D --> E["Barvinok: signed sum of unimodular cones<br/>each with closed-form GF x^v / prod(1 - x^g)"]
    E --> F["Evaluate at x = 1<br/>substitute x_i = (1+s)^mu_i, take constant term"]
    F --> G["Piecewise quasi-polynomial<br/>one per chamber, floors for periodicity"]
```

### From a Loop Nest to a Counting Problem

*Loop bounds become the inequalities of the polytope, and the polyhedral model already has them in exactly that form.*

```c
for (i = 0; i < N; i++)
  for (j = i; j < M; j++)
    S(i, j);
```

In isl notation, the domain of `S` is `[N, M] -> { S[i, j] : 0 <= i < N and i <= j < M }`. The polyhedral model in [[Loop Optimizations#The Polyhedral Model|Loop Optimizations]] builds these domains for dependence analysis and scheduling; counting asks for the cardinality of the same set. The barvinok library exposes this as `card` in its `iscc` calculator. Its manual's own example ([barvinok manual, §1.2.4](https://barvinok.sourceforge.io/barvinok.pdf)):

```text
card { A[i] -> B[j] : 0 <= j <= i }
  = { A[i] -> (1 + i) : i >= 0 }
```

**In plain English:** for each `A[i]`, the number of related `B[j]` is $i+1$, valid whenever $i \ge 0$. The answer is itself a map from points to quasi-polynomials, which is how counts compose with the rest of the polyhedral toolchain.

### Parameters, Chambers and Piecewise Answers

*A parametric polytope changes its shape as parameters cross certain hyperplanes, so the count is a different quasi-polynomial on each region ("chamber") of parameter space.*

For the nest above (with $N, M \ge 0$), sum the inner trip counts $M - i$ over the outer loop, clipped at zero:

$$
\#S(N, M) = \begin{cases} NM - \dfrac{N(N-1)}{2} & 0 \le N \le M \\[2mm] \dfrac{M(M+1)}{2} & 0 \le M < N \end{cases}
$$

**In plain English:** while $N \le M$ the triangle is cut off by the outer bound $N$; once $N$ passes $M$, outer iterations beyond $M$ do no work and the count is a full triangle. Brute force in Python agrees at $(N, M) = (3,5), (5,5), (7,5), (10,4)$, giving 12, 15, 15, 10. Written by hand in isl's notation (not tool output), the result has the shape:

```text
[N, M] -> { (N*M - 1/2*N^2 + 1/2*N) : 0 <= N <= M ;
            (1/2*M^2 + 1/2*M)        : 0 <= M < N }
```

The chambers come from the **parametric vertices**: each vertex of $P(N, M)$ is an affine function of the parameters, valid only where the inequalities that define it stay tight and consistent. Clauss and Loechner's chamber decomposition finds those regions, and MLIR's Presburger library has an implementation of it described as "an implementation of the Clauss-Loechner algorithm for chamber decomposition" ([MLIR Barvinok.cpp](https://mlir.llvm.org/doxygen/Barvinok_8cpp_source.html)).

### Generating Functions and Brion's Theorem

*Write the lattice points as a sum of monomials; for a cone that infinite sum has a short rational closed form, and Brion's theorem says a polytope's sum is the sum of its vertex cones' sums.*

The **generating function** of a set $S \subseteq \mathbb{Z}^d$ is $f_S(\vec{x}) = \sum_{\vec{p} \in S} \vec{x}^{\vec{p}}$, with $\vec{x}^{\vec{p}} = x_1^{p_1} \cdots x_d^{p_d}$. Then $f_S(1, \dots, 1) = |S|$. For a polytope the sum is finite but can have astronomically many terms; for an infinite cone it is infinite but rational. In 1D, the half-line $[a, \infty)$ gives a geometric series:

$$
\sum_{k \ge a} x^k = \frac{x^a}{1 - x}
\qquad\qquad
\sum_{k \le b} x^k = \frac{x^b}{1 - x^{-1}}
$$

**Brion's theorem**: the generating function of a polytope equals the sum of the generating functions of its **tangent cones**, one per vertex. In 1D the interval $[a, b]$ has two vertex cones, and the two infinite series cancel everywhere except on $[a, b]$:

$$
\frac{x^a}{1 - x} + \frac{x^b}{1 - x^{-1}} \;=\; \frac{x^a - x^{b+1}}{1 - x} \;=\; x^a + x^{a+1} + \dots + x^b
$$

**In plain English:** "everything from $a$ upward" plus "everything from $b$ downward" double-counts the interval and covers everything else exactly once with opposite signs (as rational functions, the two tails cancel). The length $b - a + 1$ is what you get as $x \to 1$.

The same works in 2D. For the dilated triangle with vertices $(0,0), (t,0), (0,t)$, the three vertex cones are unimodular, so:

$$
f(x, y) = \frac{1}{(1-x)(1-y)} + \frac{x^t}{(1-x^{-1})(1-x^{-1}y)} + \frac{y^t}{(1-y^{-1})(1-x y^{-1})}
$$

Checked in exact rational arithmetic with plain Python for $t = 2, 3, 5$ at $x = 3/10, y = 7/10$:

```python
from fractions import Fraction as F
def direct(x, y, t):      # sum of monomials over the lattice points
    return sum(x**a * y**b for a in range(t+1) for b in range(t+1) if a + b <= t)
def brion(x, y, t):       # sum over the three vertex cones
    return (1/((1-x)*(1-y)) + x**t/((1-1/x)*(1-y/x)) + y**t/((1-1/y)*(1-x/y)))
assert all(direct(F(3,10), F(7,10), t) == brion(F(3,10), F(7,10), t) for t in (2, 3, 5))
```

The number of terms in Brion's sum depends on the number of vertices, not on $t$: three fractions describe the triangle whatever its size.

### Barvinok's Signed Unimodular Decomposition

*Cones with a single lattice point in their fundamental box have a one-term generating function; Barvinok's insight is that any cone is a short signed combination of such cones.*

A simplicial cone generated by integer vectors $\vec{g}_1, \dots, \vec{g}_d$ has an **index**, $|\det(\vec{g}_1, \dots, \vec{g}_d)|$, the number of lattice points in its half-open fundamental parallelepiped. A cone with index 1 is **unimodular**, and its generating function is a single term:

$$
f_{\vec{v} + \text{cone}(\vec{g}_1..\vec{g}_d)}(\vec{x}) \;=\; \frac{\vec{x}^{\vec{v}'}}{\prod_{j=1}^{d} \big(1 - \vec{x}^{\vec{g}_j}\big)}
$$

where $\vec{v}'$ is the unique lattice point of the shifted fundamental box (equal to $\vec{v}$ when the apex is integral). MLIR's code describes exactly this form: "sign * x^num / prod_j (1 - x^den_j)" ([MLIR Barvinok.cpp](https://mlir.llvm.org/doxygen/Barvinok_8cpp_source.html)).

A high-index cone could be cut into unimodular pieces by triangulation, but the number of pieces can grow with the index, which grows with the numbers in the input. Barvinok's trick: find a short lattice vector $\vec{w}$ (via lattice basis reduction) and replace the cone by $d$ cones, each with one generator swapped for $\vec{w}$, with signs $\pm 1$. Each new cone has a much smaller index, so after a recursion whose depth grows only very slowly with the index, everything is unimodular. Lower-dimensional overlaps can be ignored by working with "polarized" or primal "irrational" variants ([LattE overview](https://www.math.ucdavis.edu/~deloera/researchsummary/barvinokalgorithm-latte1.pdf); the barvinok manual implements decomposition in both dual and primal space, [§5.3-5.4](https://barvinok.sourceforge.io/barvinok.pdf)).

**In plain English:** instead of chopping a skinny cone into many slivers, write it as "this fat cone, minus that one, plus another", where each piece is easy. The number of pieces stays polynomial in the input size once the dimension is fixed. A 2024 paper gives the best known bound for this approach as $\nu \cdot 2^{O(d)} \cdot (\log_2 \Delta)^{d \ln d}$ operations, with $\Delta$ the largest subdeterminant and $\nu$ the number of vertices ([Gribanov et al.](https://arxiv.org/pdf/2310.13788)): fine for $d = 3$ or $4$, explosive for $d = 15$.

### Getting the Number Out - Evaluating at One

*Every unimodular term has a pole at $\vec{x} = \vec{1}$ even though their sum does not, so tools substitute a one-variable curve through $\vec{1}$ and read off the constant term of a Laurent expansion.*

You cannot plug $x = y = 1$ into the triangle's three fractions: each term divides by zero, and only the sum is finite. The standard fix is to pick an integer vector $\vec{\mu}$ not orthogonal to any generator, substitute $x_i = (1 + s)^{\mu_i}$ (or $e^{\mu_i s}$), expand each term as a Laurent series in $s$, and add the constant terms. Numerically, for the triangle with $\vec{\mu} = (1, 2)$ and $s = 10^{-5}$, the three-term sum evaluates to 6.0005, 10.0007, 21.0014 for $t = 2, 3, 5$, approaching the true counts 6, 10, 21.

MLIR implements exactly this: `getNonOrthogonalVector` picks $\vec{\mu}$, `substituteMuInTerm` performs the substitution, and `computeNumTerms` takes the constant coefficient, citing Verdoolaege et al. 2007 ([MLIR Barvinok.cpp](https://mlir.llvm.org/doxygen/Barvinok_8cpp_source.html)). In the parametric case, the vertex $\vec{v}(N, M)$ appears in exponents, and the fractional parts of the parametric vertex coordinates turn into `floor` terms: that is where quasi-polynomials come from.

### Interpolation, the Older Route

*If you know the answer is a quasi-polynomial of known degree and period, count enough small instances and solve for the coefficients; simple, but fragile.*

Clauss and Loechner's 1998 method: on each chamber, the count is a quasi-polynomial of degree $d$ with period $p$, so evaluate it by enumeration at enough parameter values per residue class and solve a linear system ([Clauss and Loechner](https://api.crossref.org/works/10.1023%2FA%3A1008069920230)). It needs no generating functions, but the number of sample points grows with $p^{\#\text{params}}$, chambers can be too thin to hold enough integer samples, and in those cases the method fails. Those are the three faults the Barvinok-based method was designed to remove ([Verdoolaege et al. 2004 abstract](https://doi.org/10.1145/1023833.1023868)). Interpolation is still the right tool when evaluating a single instance is cheap, as the Gelfand-Tsetlin work above shows.

### Projections, Footprints and Z-Polytopes

*Counting distinct memory elements means counting the image of a polytope under an affine map, which can have holes and overlaps; tools handle it by eliminating existential variables or by counting Z-polytopes.*

The iteration domain of `for i, j in 0..N` has $N^2$ points, but the set of array elements touched is the *image* under the access function, and images overlap:

| Access | Elements touched for $N = 1..6$ | Closed form |
|---|---|---|
| `A[i + j]` | 1, 3, 5, 7, 9, 11 | $2N - 1$ |
| `A[2*i + j]` | 1, 4, 7, 10, 13, 16 | $3N - 2$ |
| `A[2*i + 2*j]` | 1, 3, 5, 7, 9, 11 | $2N - 1$, but only even indices |

(Counts by brute force in Python.) The set `{ A[k] : exists i, j in [0, N) with k = 2i + j }` has **existentially quantified** variables, so it is a projection, not a polytope. The third row is a **Z-polytope**: a polytope intersected with a sublattice (even integers), where the count is not the polytope's volume-based count. Seghir and Loechner compute such images as unions of parametric Z-polytopes by inclusion-exclusion, convert each to an ordinary polytope, and count it, reporting average speedups of about 2.05× and 2.71× over the earlier barvinok approach depending on output form ([CASES 2006](https://www.cecs.uci.edu/~papers/esweek06/cases/p74.pdf)). The barvinok library handles existentials with parametric integer programming and, for two existential variables, a Scarf-Woods technique ([manual §2.6](https://barvinok.sourceforge.io/barvinok.pdf)). Verdoolaege and Woods showed that rational generating functions can represent and count such projected sets in general ([arXiv](https://arxiv.org/pdf/math/0504059)).

### What Compilers Count

*The same cardinality operator answers questions about time, memory, communication and caches; the set changes, the algorithm does not.*

| Question | Set being counted | Example consumer |
|---|---|---|
| Trip count / execution time | Iteration domain of a statement | Execution-time estimation ([Pugh](https://drum.lib.umd.edu/items/1c8074a3-11f4-4eab-9530-613fcaf03521)); [[Loop Bound Analysis]] in WCC ([CGO 2009](https://ls12-www.cs.tu-dortmund.de/daes/media/documents/publications/downloads/2009-cgo.pdf)) |
| Flop count, arithmetic intensity | Domain, weighted by ops per statement | Performance models, [[Roofline Model and Arithmetic Intensity]] |
| Memory footprint, array size after contraction | Image of domain under access map | [[Data Layout Optimization]], scratchpad sizing ([Seghir and Loechner](https://www.cecs.uci.edu/~papers/esweek06/cases/p74.pdf)) |
| Communication volume | Data written by one processor, read by another | Distributed-memory code generation ([Pugh](https://drum.lib.umd.edu/items/1c8074a3-11f4-4eab-9530-613fcaf03521)) |
| Load balance | Iterations per processor or per tile | Static scheduling of [[OpenMP Compilation|parallel loops]] |
| Cache misses | Accesses whose reuse distance exceeds capacity | PolyCache, HayStack ([[#Cache Models Built on Counting|below]]) |

In the WCC loop analyzer, 21% of 707 loops qualified for the polytope path, where conditions become a polytope and the barvinok library counts its points without iterating ([Lokuciejewski et al.](https://ls12-www.cs.tu-dortmund.de/daes/media/documents/publications/downloads/2009-cgo.pdf); see [[Loop Bound Analysis#Slicing, Intervals and Polytopes - The WCC Loop Analyzer|Loop Bound Analysis]]).

Sums are a generalization: the barvinok library also computes $\sum_{\vec{p} \in P} q(\vec{p})$ for a quasi-polynomial $q$ (`isl_pw_qpolynomial_sum`), which gives, for example, total work in a nest whose inner cost is itself a function of the outer indices ([manual §1.1](https://barvinok.sourceforge.io/barvinok.pdf)).

### Cache Models Built on Counting

*Exact cache models express misses as a count of accesses whose reuse distance is too large, which is a counting problem over a set that is itself defined by counts.*

- **PolyCache** (Bao, Krishnamoorthy, Pouchet, Sadayappan, POPL 2018) claims "the first closed-form solution for exact modeling of misses in a set-associative cache hierarchy" for affine programs, aimed at "simulation-less selection of program transformations at compile-time" ([POPL page](https://popl18.sigplan.org/details/POPL-2018-papers/19/Analytical-Modeling-of-Cache-Behavior-for-Affine-Programs)).
- **HayStack** (Gysi, Grosser, Brandner, Hoefler, PLDI 2019) models fully associative LRU caches. It uses "symbolic counting techniques twice": once to compute each access's stack distance (how many distinct lines were touched since the last use), and once to count accesses whose distance exceeds the cache size; "we compute the cardinality |M| using the Barvinok algorithm" on top of isl. Stack distances are often non-affine, so it enumerates only the non-affine dimensions and counts the rest symbolically. It reports modeling errors below 0.6% on real hardware, runtime "mostly problem size independent", and results "often within seconds" ([arXiv](https://arxiv.org/pdf/2001.01653)).
- **Warping simulation** (Morelli and Reineke, PLDI 2022) is the counterpoint: simulate concretely, detect when the cache state repeats up to renaming, and skip ahead. It uses isl but not Barvinok counting, supports real replacement policies such as Pseudo-LRU, and is often slower than HayStack on average but more accurate where full associativity is the wrong model ([extended version](https://ar5iv.labs.arxiv.org/html/2203.14845)).

Data-movement *lower bounds* need cardinality reasoning too, but of a different kind: IOLB bounds the size of a set from bounds on its projections with the discrete Brascamp-Lieb inequality, evaluated on the 30 PolyBench kernels, where 11 bounds matched a manually optimized schedule ([Olivry et al., PLDI 2020](https://arxiv.org/pdf/1911.06664)).

---

## ***Where It Is Now***

---

*As of December 2026: the barvinok library remains the reference tool for parametric counting in polyhedral compilation, MLIR is growing its own implementation, theory still finds faster representations, and production compilers outside the polyhedral world do not do general point counting.*

- **barvinok 0.41.9.** The library's manual is dated July 5, 2026; it builds on isl (its PolyLib interface is marked obsolescent but PolyLib is still used internally for parametric vertices and chambers) and provides counting, weighted summation, and upper and lower bounds on the resulting quasi-polynomials, with the `iscc` calculator as a front end ([manual](https://barvinok.sourceforge.io/barvinok.pdf)).
- **MLIR's Presburger library.** FPL, the Presburger library contributed to MLIR, does set operations and emptiness tests for dependence checks in the affine dialect ([Geng, Oct 2023](https://dylangeng.github.io/posts/2023/10/blog-post-1)). Generating functions and quasi-polynomials for Barvinok's algorithm landed from December 2023 (PR #75702, [mlir-commits](https://lists.llvm.org/pipermail/mlir-commits/2023-December/032816.html)). The header on `main` still says "Currently a work in progress": it assumes every tangent cone is unimodular, so Barvinok's signed decomposition is not there yet, and it has no top-level "count this `IntegerRelation`" entry point; `computeNumTerms` counts the terms of a generating function ([Barvinok.h](https://github.com/llvm/llvm-project/blob/main/mlir/include/mlir/Analysis/Presburger/Barvinok.h), read December 2026).
- **Production compilers.** LLVM and GCC compute trip counts with per-loop closed forms (scalar evolution), and their polyhedral passes Polly and Graphite remain opt-in; see [[Loop Optimizations]]. Counting shows up in research cost models, WCET tools and analytical cache models rather than in default pipelines.
- **Theory.** Gribanov, Malyshev, Pardalos and Zolotykh give "piece-wise periodic step-polynomials", a representation with better *evaluation* complexity when the constraint matrix has bounded entries; it is theoretical, with no implementation or benchmarks ([Comput. Optim. Appl.](https://link.springer.com/article/10.1007/s10589-024-00632-1), [arXiv](https://arxiv.org/pdf/2310.13788)). On the combinatorics side, reciprocity-assisted interpolation (May 2026) shows that for structured polytopes, problem-specific counting can beat general tools by orders of magnitude ([Alexandersson](https://arxiv.org/pdf/2605.22378)).
- **Other tools.** LattE integrale (UC Davis) counts points, integrates polynomials over polytopes and computes Ehrhart quasi-polynomial coefficients for fixed (non-parametric) polytopes ([LattE](https://math.ucdavis.edu/~latte/theory.php)).

---

## ***Trade-offs & Open Problems***

---

*Exact counting is powerful inside its niche and brittle at its edges: dimension, parameters, existentials and non-affine code each push it toward approximation or enumeration.*

| Approach | Gives you | Costs you |
|---|---|---|
| Brute-force enumeration | Exact count for one instance, any code | Time proportional to the count; no formula |
| Closed forms per loop (SCEV-style) | Fast trip counts for simple loops | No triangular sums across nests, no footprints |
| Interpolation (Clauss-Loechner) | Simple parametric polynomials | Exponential sample counts; can fail on thin chambers |
| Barvinok, parametric (barvinok library) | Exact piecewise quasi-polynomials | Exponential in dimension; chamber count and output size can explode |
| Analytical cache models (PolyCache, HayStack) | Exact misses without simulation | Affine programs only; replacement-policy assumptions; non-affine dimensions fall back to enumeration |

- **Dimension.** Polynomial for fixed $d$ hides an exponent of roughly $d \log d$ in the decomposition size ([Gribanov et al.](https://arxiv.org/pdf/2310.13788)). Loop nests are shallow, so this is usually fine; joint counts over several statements and existentials are where it bites.
- **Chambers.** Each parameter adds hyperplanes that split parameter space; the output can be a long list of pieces, most of which a compiler never needs. Upper and lower *bounds* on the quasi-polynomial are often enough for a cost model and much smaller ([barvinok manual](https://barvinok.sourceforge.io/barvinok.pdf)).
- **Existentials and images.** Footprints and Z-polytopes need projection, which in the worst case is as hard as the general [[Presburger Arithmetic and Quantifier Elimination|Presburger]] problem; tools use special cases (few existentials, integer transformations).
- **Affine-only.** Data-dependent bounds, indirection (`A[B[i]]`) and non-affine subscripts leave the model; HayStack's partial enumeration is the pragmatic answer, and warping simulation sidesteps counting entirely.
- **Production adoption.** The open question is less algorithmic than practical: will MLIR finish a built-in Barvinok so tensor and loop compilers can count without linking a separate library? The current code handles only unimodular tangent cones.

---

## ***Resources***

---

*Start with Breuer's survey or the Beck-Robins book for the math, then Verdoolaege et al. 2007 for the compiler algorithm, the barvinok manual for the tool, and HayStack for a modern application.*

- **Math:** [Ehrhart polynomial (Wikipedia)](https://en.wikipedia.org/wiki/Ehrhart_polynomial); Felix Breuer, [An Invitation to Ehrhart Theory](https://arxiv.org/pdf/1405.7647); Beck and Robins, *Computing the Continuous Discretely*, 2nd ed. 2015, final draft free for individual use from [the author's page](https://matthbeck.github.io/ccd.html).
- **Algorithm:** Barvinok, [A Polynomial Time Algorithm for Counting Integral Points in Polyhedra When the Dimension is Fixed, MOR 1994](https://pubsonline.informs.org/doi/fpi/10.1287/moor.19.4.769); Dyer and Kannan, [On Barvinok's Algorithm, MOR 1997](https://pubsonline.informs.org/doi/10.1287/moor.22.3.545); De Loera et al., [Barvinok's algorithm and LattE overview](https://www.math.ucdavis.edu/~deloera/researchsummary/barvinokalgorithm-latte1.pdf).
- **Compiler papers:** Pugh, [Counting Solutions to Presburger Formulas: How and Why, PLDI 1994](https://drum.lib.umd.edu/items/1c8074a3-11f4-4eab-9530-613fcaf03521); Clauss and Loechner, [Parametric Analysis of Polyhedral Iteration Spaces, 1998](https://api.crossref.org/works/10.1023%2FA%3A1008069920230); Verdoolaege et al., [CASES 2004](https://doi.org/10.1145/1023833.1023868) and [Algorithmica 2007](https://link.springer.com/doi/10.1007/s00453-006-1231-0); Verdoolaege and Woods, [Counting with Rational Generating Functions](https://arxiv.org/pdf/math/0504059); Seghir and Loechner, [Memory Optimization by Counting Points in Integer Transformations of Parametric Polytopes, CASES 2006](https://www.cecs.uci.edu/~papers/esweek06/cases/p74.pdf).
- **Applications:** [PolyCache, POPL 2018](https://popl18.sigplan.org/details/POPL-2018-papers/19/Analytical-Modeling-of-Cache-Behavior-for-Affine-Programs); [HayStack, PLDI 2019](https://arxiv.org/pdf/2001.01653); [Warping Cache Simulation, PLDI 2022](https://ar5iv.labs.arxiv.org/html/2203.14845); [IOLB, PLDI 2020](https://arxiv.org/pdf/1911.06664); [WCC loop analyzer, CGO 2009](https://ls12-www.cs.tu-dortmund.de/daes/media/documents/publications/downloads/2009-cgo.pdf).
- **Tools:** [barvinok manual](https://barvinok.sourceforge.io/barvinok.pdf); Verdoolaege's [2022 slides on Presburger tools](https://www.cs.ox.ac.uk/people/christoph.haase/home/trends-in-arithmetic-theories/pdf/verdoolaege-trends-22.pdf); [LattE](https://math.ucdavis.edu/~latte/theory.php); MLIR [Barvinok.h](https://github.com/llvm/llvm-project/blob/main/mlir/include/mlir/Analysis/Presburger/Barvinok.h) and [Barvinok.cpp](https://mlir.llvm.org/doxygen/Barvinok_8cpp_source.html).
- **Recent theory:** Gribanov et al., [A New and Faster Representation for Counting Integer Points in Parametric Polyhedra](https://arxiv.org/pdf/2310.13788); Alexandersson, [Fast computation of Ehrhart polynomials of Gelfand-Tsetlin polytopes via Macdonald reciprocity](https://arxiv.org/pdf/2605.22378).

---

## ***Related Notes***

---

*Where the polytopes come from, who consumes the counts, and the neighboring ways to bound loops and costs.*

- [[Loop Optimizations]]: the polyhedral model, isl, Polly and Graphite; counting is the cardinality question over the same domains.
- [[Loop Bound Analysis]]: per-loop bounds by ranking functions and abstract interpretation; the WCC analyzer counts polytope points with barvinok.
- [[Presburger Arithmetic and Quantifier Elimination]]: how the projections and existentials are removed before anything is counted.
- [[Worst-Case Execution Time Analysis]]: the main consumer of sound loop counts in real-time systems.
- [[Amortized Resource Analysis]]: type-based cost bounds for programs outside the affine fragment.
- [[Abstract Interpretation]]: convex polyhedra as an abstract domain, the same objects used for approximation instead of exact counting.
- [[Saturation and Decision Diagrams for State Spaces]]: counting Petri-net markings by net reductions plus lattice-point counting (LattE or native) in TINA's tedd.
- [[Petri Net Structural Reductions and Invariants]]: the reduction equations whose integer solutions are those markings.
- [[Data Layout Optimization]] and [[Vectorization]]: transformations whose payoff depends on footprints and access counts.
- [[Cache Partitioning and Memory Bandwidth Regulation]]: per-nest footprints from polyhedral analysis drive partitioning decisions.
- [[Microarchitectural Performance Models]] and [[ML-Guided Optimization]]: the cost models that analytical counts feed or compete with.
- [[MLIR]] and [[LLVM]]: where the Presburger library and scalar evolution live.
- [[GPU Kernel Compilers]] and [[ML Compilers]]: tile-size and footprint decisions for tensor programs.
- [[Roofline Model and Arithmetic Intensity]] and [[GPU Memory Hierarchy]]: flop and byte counts are exactly what point counting computes for affine kernels.
- [[OpenMP Compilation]]: static scheduling and load balance of parallel loops.
