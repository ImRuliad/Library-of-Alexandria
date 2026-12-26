---
tags:
  - compilers
  - foundations
  - verification
  - smt
  - nonlinear-arithmetic
  - cylindrical-algebraic-decomposition
  - decision-procedures
status: complete
sources:
  - https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/nonlinear.pdf
  - https://leodemoura.github.io/files/nlsat.pdf
  - https://iris.unitn.it/retrieve/e3835195-298b-72ef-e053-3705fe0ad821/main.pdf
  - https://arxiv.org/pdf/2003.05633
  - https://gereon-kremer.de/static/2022-ijcar-nonlinear.pdf
  - https://link.springer.com/chapter/10.1007/978-3-031-65627-9_2
  - https://z3prover.github.io/slides/guest-lectures-wien-2025/lecture4-arithmetic.html
  - https://arxiv.org/pdf/1504.06484
  - https://arxiv.org/pdf/2605.26181
  - https://arxiv.org/pdf/2412.00963
  - https://arxiv.org/pdf/2008.13601
  - https://gereon-kremer.de/static/2016-casc-nia.pdf
  - https://www.doi.org/10.1007/978-3-319-52234-0_18
  - https://pureportal.coventry.ac.uk/en/publications/levelwise-construction-of-a-single-cylindrical-algebraic-cell/
  - https://arxiv.org/html/2512.14269v1
  - https://arxiv.org/abs/2601.14424
  - https://arxiv.org/html/2507.00557v2
  - https://arxiv.org/abs/2603.07764v1
  - https://link.springer.com/chapter/10.1007/978-3-031-98682-6_3
  - https://arxiv.org/pdf/2108.05320
  - https://hanielbarbosa.com/papers/2026cpp.pdf
  - https://hanielbarbosa.com/papers/2026fmcad-ffproofs.pdf
  - https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md
  - https://github.com/Z3Prover/z3/issues/11315
  - https://releasealert.dev/github/Z3Prover/z3
  - https://github.com/cvc5/cvc5/blob/main/NEWS.md
  - https://smt-comp.github.io/2026/results/qf_nonlinearrealarith-single-query/
  - https://smt-comp.github.io/2026/results/qf_nonlinearintarith-single-query/
  - https://smt-comp.github.io/2026/participants/
  - https://verus-lang.github.io/verus/guide/nonlinear.html
  - https://dafny.org/dafny/HowToFAQ/FAQNonlinearArith
  - https://www.andrew.cmu.edu/user/bparno/papers/mariposa.pdf
  - https://lean-lang.org/doc/reference/latest/The--grind--tactic/Algebraic-Solver-_LPAR_Commutative-Rings___-Fields_RPAR_
  - https://leanprover-community.github.io/mathlib_docs/tactic/linarith/frontend.html
  - https://cs.stanford.edu/~niemetz/publications/2022/ZoharIMNNPRBT-VMCAI22.pdf
  - https://arxiv.org/pdf/1705.04302
created: 2026-12-25
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Reals Are Decidable, Integers Are Not|Reals Are Decidable, Integers Are Not]]
    - [[#Division Breaks Even the Reals|Division Breaks Even the Reals]]
    - [[#Monomials as Opaque Variables|Monomials as Opaque Variables]]
    - [[#What a Short Refutation Looks Like|What a Short Refutation Looks Like]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Incremental Linearization|Incremental Linearization]]
    - [[#Worked Example: Closing In on the Square Root of Two|Worked Example: Closing In on the Square Root of Two]]
    - [[#Cylindrical Algebraic Decomposition|Cylindrical Algebraic Decomposition]]
    - [[#NLSAT: Search First, Project Later|NLSAT: Search First, Project Later]]
    - [[#Cylindrical Algebraic Coverings|Cylindrical Algebraic Coverings]]
    - [[#Gröbner Bases and Interval Reasoning|Gröbner Bases and Interval Reasoning]]
    - [[#Integers|Integers]]
    - [[#How Z3 and cvc5 Combine the Pieces|How Z3 and cvc5 Combine the Pieces]]
    - [[#Proofs for Nonlinear Lemmas|Proofs for Nonlinear Lemmas]]
- [[#What Verifiers and Compilers Do About It|What Verifiers and Compilers Do About It]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Once two variables are multiplied, the clean theory behind linear arithmetic is gone. Over the reals a complete but very expensive method exists; over the integers none can. Solvers therefore run cheap, incomplete tricks first and keep the heavy algebra for last.*

- **Reals versus integers.** Polynomial constraints over the reals are decidable. Over the integers, even deciding whether one polynomial equation has a solution is undecidable, by the negative answer to Hilbert's tenth problem ([Borralleras et al.](https://arxiv.org/pdf/2008.13601)).
- **The cheap engine is incremental linearization.** Treat $x \cdot y$ as an unknown number, solve the linear problem, and when the answer gets the product wrong, add a linear fact about multiplication that rules that answer out. In Z3's own evaluation it is the nonlinear feature with the "overall biggest impact" ([CAV 2024](https://link.springer.com/chapter/10.1007/978-3-031-65627-9_2)).
- **The complete engine is cylindrical algebra**, used on demand. NLSAT (Z3, Yices2) and cylindrical algebraic coverings (cvc5, SMT-RAT) pick sample values one variable at a time and, when stuck, generalize the failure to a whole region.
- **The two are complementary.** On 11,552 real-arithmetic benchmarks cvc5 solved 8,797 with linearization alone, 10,078 with coverings alone and 10,733 with both ([IJCAR 2022](https://gereon-kremer.de/static/2022-ijcar-nonlinear.pdf)).
- **Verifiers avoid all this on purpose.** Verus turns nonlinear reasoning off by default because it is "somewhat unpredictable" ([Verus guide](https://verus-lang.github.io/verus/guide/nonlinear.html)). The usual cure is to hand the solver the one product fact it needs.
- **As of December 2026**, the best SMT-COMP entry solves 93% of the real problems but 84% of the integer ones, proofs exist for the linearization half but not for the algebra half, and both Z3 and cvc5 fixed wrong-answer bugs in this code this year.

---

## ***The Problem***

---

*A compiler or verifier meets nonlinear arithmetic as soon as an index, size or bound is a product of two unknowns. The facts are usually simple; the trouble is that the solver doesn't know which multiplication to do.*

A matrix stored row by row:

```c
// requires 0 <= i < h, 0 <= j < w, and a has h*w elements
a[i*w + j] = 0;          // is i*w + j < h*w ?
```

Integers are mathematical here, with no overflow. If $w$ were the constant 640, $640i + j$ would be linear and [[Linear Arithmetic in SMT Solvers|simplex]] would finish instantly. With $w$ unknown, $i \cdot w$ is a product of variables, and $i \cdot w + j$ is no longer the affine form that polyhedral analysis needs either ([[Loop Optimizations]], [[Presburger Arithmetic and Quantifier Elimination]]).

The proof is one multiplication followed by linear steps. Since $h - 1 - i \ge 0$ and $w \ge 0$, their product is non-negative:

$$
\begin{aligned}
(h - 1 - i) \cdot w = hw - w - iw &\ge 0 \\
w - 1 - j &\ge 0 \\
iw + j - hw &\ge 0 \quad \text{(the access is out of bounds)} \\
\hline
-1 &\ge 0
\end{aligned}
$$

*In words: multiply two facts you already have, then add three lines. The products $hw$ and $iw$ cancel, so no further knowledge of multiplication is needed.*

Finding the proof means choosing *which* facts to multiply. With $n$ inequalities in scope there are about $n^2/2$ pairs, and nothing says one round of products is enough. That choice, repeated at every step, is what the machinery below tries to make cleverly.

| Where products of unknowns come from | Example |
|---|---|
| Row-major or tiled indexing with symbolic sizes | `i*w + j`, `t*T + k` |
| Capacity and size checks | `count * elem_size <= cap` |
| Closed-form invariants ([[Loop Invariants and Hoare Logic]]) | $2s = i(i-1)$ |
| Modular arithmetic in crypto code | $(x z - y z) \bmod m = 0$ |
| Unknown coefficients in invariant templates | a Farkas multiplier times a template coefficient |
| Bit-vector multiplication translated to integers | $(x \cdot y) \bmod 2^{k}$ |

---

## ***Foundations***

---

*Four ideas explain most design choices: which version of the problem is solvable at all, how division sneaks undecidability back in, how solvers reuse the linear engine, and what a short proof of "no solution" looks like.*

### Reals Are Decidable, Integers Are Not

---

*Counter-intuitively, the continuous version is the easy one. Between two real roots a polynomial cannot change sign, so finitely many sample points tell the whole story. Integers offer no such shortcut.*

| Logic | Variables | Decidable? | Cost |
|---|---|---|---|
| QF_NRA | Real | Yes (without division by variables, see below) | One block of $\exists$: singly exponential in theory, though "currently no algorithms are implemented that realise this bound in general" ([Ábrahám et al.](https://arxiv.org/pdf/2003.05633)) |
| NRA with quantifiers | Real | Yes | Quantifier elimination is inherently doubly exponential ([survey citing Davenport and Heintz 1988](https://arxiv.org/pdf/1504.06484)) |
| QF_NIA | Integer | **No** | A single equation is already undecidable |
| QF_LIA, for contrast | Integer, no products | Yes | NP-complete ([[Linear Arithmetic in SMT Solvers]]) |

For QF_NIA this has a practical meaning. A solver can always find a solution eventually by enumerating integers, but "there is no complete proof system for UNSAT" ([Bjørner, Vienna lectures](https://z3prover.github.io/slides/guest-lectures-wien-2025/lecture4-arithmetic.html)). Every integer solver must sometimes give up or run forever, and a verifier always asks the *unsat* question.

### Division Breaks Even the Reals

---

*SMT-LIB says $x/0$ is some value, but not which one. That small freedom turns out to be enough to encode the integers, so real arithmetic as standardized is undecidable.*

SMT-LIB makes division a total function and leaves division by zero unconstrained. Two results follow:

- **Surprising models.** $3/x^2 + 2 = 0$ is satisfiable: take $x = 0$ and let $3/0 = -2$ ([Brown 2024](https://arxiv.org/pdf/2412.00963)).
- **Undecidability.** Since $x/0$ may be any function of $x$, a formula can add axioms that force it to behave like $\lfloor x \rfloor$. With a floor function you can say "$x$ is an integer", and Hilbert's tenth problem comes back. Dejan Jovanović, co-author of NLSAT, wrote this up in 2026: "the nonlinear real arithmetic theory (NRA) as defined in the SMTLIB standard is undecidable" ([arXiv 2605.26181](https://arxiv.org/pdf/2605.26181)).

*What to do with that:* prove the divisor non-zero before dividing, or multiply the denominators out. Division by a nonzero constant is harmless, and it is what most benchmarks contain, according to the same paper.

### Monomials as Opaque Variables

---

*Give every product a name and forget what it means. The rest of the formula is then linear, and the only thing left to police is whether the names have the right values.*

Replace $i \cdot w$ by a fresh variable $p$ and $h \cdot w$ by $q$. The row-major query becomes linear in $i, j, h, w, p, q$ and goes to simplex:

- If the linear version is **unsat**, so is the original, because forgetting facts can only add solutions.
- If it is **sat**, look at the values. When $\beta(p) = \beta(i) \cdot \beta(w)$ holds for every product, the model is real and the answer is *sat*. Otherwise the solver has found a wrong product and must do something about it.

Everything nonlinear in Z3 and cvc5 starts at that second bullet. This is counterexample-guided abstraction refinement, the loop from [[Craig Interpolation in Synthesis and Verification]] applied to multiplication.

### What a Short Refutation Looks Like

---

*For linear constraints, unsat always has a certificate: non-negative weights that add up to a contradiction. For polynomials the analogue also exists, but the weights are themselves polynomials, and squares join in.*

Take two constraints that cannot hold together: inside the unit circle, and beyond the hyperbola.

$$
x^2 + y^2 < 1 \;\wedge\; xy > 1
$$

One identity settles it:

$$
\underbrace{(1 - x^2 - y^2)}_{>\,0} \;+\; 2\underbrace{(xy - 1)}_{>\,0} \;+\; \underbrace{(x - y)^2}_{\ge\, 0} \;=\; -1
$$

*In words: three quantities that can't be negative add up to $-1$.* Such identities are called **Positivstellensatz certificates**. They generalize the Farkas certificate in [[Linear Arithmetic in SMT Solvers]], and checking one means only expanding polynomials.

The catch is finding it. Nothing in the input mentions $(x-y)^2$. Lean's `nlinarith` guesses in this spirit: it adds $0 \le t^2$ for every square it sees and the products of all pairs of hypotheses, once, and then runs linear arithmetic ([mathlib docs](https://leanprover-community.github.io/mathlib_docs/tactic/linarith/frontend.html)). SMT solvers mostly search differently, and this circle-and-hyperbola pair returns below to show how.

---

## ***How We Got Here***

---

*Logicians proved the real case solvable long before anyone could run it. Usable solvers came from giving up on computing the full answer: first by searching before doing algebra, then by not doing algebra at all unless linear lemmas fail.*

```mermaid
timeline
    title Nonlinear arithmetic in solvers
    1930s : Tarski shows the reals are decidable
    1970 : Matiyasevich settles Hilbert's tenth problem, integers are undecidable
    1975 : Collins introduces cylindrical algebraic decomposition
    1988 : Davenport and Heintz, elimination is doubly exponential
    2010 : Zankl and Middeldorp encode nonlinear problems in bit-vectors
    2012 : NLSAT (Jovanović and de Moura, IJCAR)
    2017 : Integers in MCSAT with conflict-directed branch and bound (VMCAI)
    2018 : Incremental linearization in MathSAT
    2020 : Cylindrical algebraic coverings
    2022 : cvc5 combines coverings and linearization (IJCAR)
    2024 : Levelwise cells : Arithmetic Solving in Z3 (CAV)
    2026 : Linearization rules checked in Lean (CPP) : NRA with SMT-LIB division shown undecidable
```

**Decidable on paper.** Tarski showed in the 1930s that quantifiers over the reals can be eliminated, by a method whose cost no tower of exponentials bounds. Collins' 1975 **cylindrical algebraic decomposition** (CAD) brought that down to doubly exponential in the number of variables, later shown to be inherent ([England, Bradford, Davenport survey](https://arxiv.org/pdf/1504.06484)).

**Search before algebra (2012).** CAD does all its algebra up front and then looks for a solution. NLSAT turned the order around: guess values first, and compute only the algebra that explains the conflict at hand. It solved 1,534 of 1,658 benchmarks, against 1,390 for QEPCAD (a CAD tool), 1,491 for Mathematica 8 and 667 for the Z3 of the day ([IJCAR 2012](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/nonlinear.pdf)).

**No algebra unless needed (2018).** Cimatti, Griggio, Irfan, Roveri and Sebastiani went the other way and described multiplication by linear lemmas added on demand. The same loop handles $\sin$ and $\exp$, for which no CAD exists ([TOCL paper](https://iris.unitn.it/retrieve/e3835195-298b-72ef-e053-3705fe0ad821/main.pdf)).

**Integers by encoding.** With no complete method to aim for, integer solvers grew out of reductions: to bit-vectors with bounded widths, or to linear arithmetic by splitting on the values of a small-domain variable. Borralleras and co-authors impose artificial bounds, solve, and widen them when the bounds turn out to be to blame. Unsat only counts if no artificial bound was used ([arXiv 2008.13601](https://arxiv.org/pdf/2008.13601)).

---

## ***How It Works***

---

*First the cheap loop and why it can run forever, then the algebra that never does, then the helpers in between, integers, and how two real solvers wire it all together.*

The numbers in the worked examples below were computed or checked with a short Python script written for this note. None of them is output from an SMT solver.

### Incremental Linearization

---

*Solve a linear approximation, look at which product came out wrong, add a linear fact that rules it out, repeat. Each lemma is a true statement about multiplication, so unsat answers can be trusted.*

```text
solve(formula):
  replace every product x*y by a fresh variable m_xy
  loop:
    if the linear problem is unsat: return UNSAT
    take its model; find products where m_xy != x * y
    if there are none (or the model can be repaired): return SAT
    add lemmas that are true of multiplication but false in this model
```

The lemma shapes from the [2018 paper](https://iris.unitn.it/retrieve/e3835195-298b-72ef-e053-3705fe0ad821/main.pdf), written for $m = x \cdot y$:

| Lemma | Says | Rules out, for example |
|---|---|---|
| Zero | $m = 0 \iff x = 0 \vee y = 0$ | $x = 0,\; m = 5$ |
| Sign | Same signs give $m > 0$, opposite signs $m < 0$; flipping one sign flips $m$ | $x, y > 0,\; m = -1$ |
| Monotonicity | $\lvert x_1 \rvert \le \lvert x_2 \rvert \wedge \lvert y_1 \rvert \le \lvert y_2 \rvert \Rightarrow \lvert x_1 y_1 \rvert \le \lvert x_2 y_2 \rvert$ | $2 \cdot 3$ valued above $4 \cdot 5$ |
| Tangent plane at $(a, b)$ | $m$ compared with $bx + ay - ab$ | any wrong value near $(a, b)$ |

The tangent lemma rests on one identity:

$$
xy - (bx + ay - ab) = (x - a)(y - b)
$$

*In words: the gap between the product and its tangent plane is itself a product, so its sign depends only on which side of $a$ and $b$ you are.* If $x$ and $y$ are both above (or both below) the tangent point, the product lies above the plane; if they are on opposite sides, it lies below. With $a$ and $b$ fixed numbers, $bx + ay - ab$ is linear, so simplex can use it.

**A quick win.** Suppose $2 \le x \le 3$, $2 \le y \le 3$ and $xy > 9$. Take the tangent plane at $(3, 2)$. Here $x \le 3$ and $y \ge 2$ are on opposite sides, so $xy \le 2x + 3y - 6 \le 6 + 9 - 6 = 9$. One lemma, and the linear solver reports a conflict.

**A miss.** The array example needs $(h - 1 - i) \cdot w \ge 0$, but the tangent lemma needs fixed numbers $a$ and $b$, and here both factors are symbolic. Monotonicity gives $iw \le hw$, but the proof needs $iw + w \le hw$. So a fact that is obvious to a person can fall between the lemma shapes, and other parts of the solver have to supply it, or you do.

### Worked Example: Closing In on the Square Root of Two

---

*Linear lemmas only ever cut with rational numbers. When the solution is irrational, the loop gets closer forever and never arrives, which is why it can't be the whole story.*

Ask for $x > 0$ with $x^2 = 2$. Name $m = x^2$, so the linear problem has $m = 2$ and any positive $x$. The tangent at a point $a > 0$ gives $m \ge 2ax - a^2$, that is

$$
x \le \frac{2 + a^2}{2a}
$$

Start with the model $x = 2$ and suppose the solver always returns the largest $x$ still allowed:

| Round | Model $x$ | $x^2$ (should be 2) | New bound from the tangent at $x$ |
|---|---|---|---|
| 0 | $2$ | $4$ | $x \le 3/2$ |
| 1 | $3/2$ | $2.25$ | $x \le 17/12$ |
| 2 | $17/12$ | $2.00694$ | $x \le 577/408$ |
| 3 | $577/408$ | $2.000006$ | $x \le 665857/470832$ |

*In words: the tangent lemmas are carrying out Newton's method for $\sqrt 2$.* Convergence is excellent and useless, since every model is rational and $\sqrt 2$ is not. The paper gives this very formula as one on which the procedure "would never terminate" ([TOCL paper](https://iris.unitn.it/retrieve/e3835195-298b-72ef-e053-3705fe0ad821/main.pdf)). Ask instead whether $x^2 = 2 \wedge x > 1.5$, and the lemma from round 0 refutes it at once.

That is the general pattern: strong when the answer is *unsat* with some slack, weak when it is *sat* at an awkward point. In cvc5's numbers, linearization alone found 3,421 satisfiable answers against 5,001 for coverings alone, yet it had more unsatisfiable ones, 5,376 against 5,077 ([IJCAR 2022](https://gereon-kremer.de/static/2022-ijcar-nonlinear.pdf)).

### Cylindrical Algebraic Decomposition

---

*Cut space into finitely many cells on which no polynomial changes sign, then test one point per cell. The cells are stacked in cylinders so that they can be built one variable at a time.*

CAD works in two phases. **Projection** eliminates variables: from polynomials in $x, y$ it computes polynomials in $x$ alone whose roots are the only places where the picture above the $x$-axis can change shape. **Lifting** picks a sample in each interval between those roots, substitutes it, and repeats for the next variable.

For the circle $f = x^2 + y^2 - 1$ and the hyperbola $g = xy - 1$, eliminating $y$ gives:

| Projection polynomial | Why the picture can change there | Real roots |
|---|---|---|
| $x^2 - 1$ (from the discriminant of $f$) | the circle starts or ends | $-1,\; 1$ |
| $x$ (leading coefficient of $g$) | the hyperbola goes to infinity | $0$ |
| $x^4 - x^2 + 1$ (resultant of $f$ and $g$) | the two curves cross | none: they never meet |

The roots $-1, 0, 1$ split the $x$-axis into 7 pieces. Above each piece, the roots of $f$ and $g$ in $y$ split the vertical line again:

| Piece of the $x$-axis | $x < -1$ | $-1$ | $(-1, 0)$ | $0$ | $(0, 1)$ | $1$ | $x > 1$ | Total |
|---|---|---|---|---|---|---|---|---|
| Cells stacked above it | 3 | 5 | 7 | 5 | 7 | 5 | 3 | **35** |

Check one point in each of the 35 cells, find that none satisfies both constraints, and the answer is *unsat*. Sample points can be irrational, so the solver needs exact arithmetic on real algebraic numbers such as "the root of $x^2 - 2$ between 1 and 2". This is also how the previous example gets its answer: $\sqrt 2$ is an ordinary value here.

The price is projection. Each eliminated variable can multiply the number and degree of the polynomials, and that repeats, hence the doubly exponential growth. Most of the 35 cells were also a waste of time: nothing above $x > 1$ was ever going to satisfy $x^2 + y^2 < 1$.

### NLSAT: Search First, Project Later

---

*Treat real variables the way a SAT solver treats Booleans: guess a value, propagate, and learn from the conflict. The algebra is used only to turn "this value fails" into "this whole region fails".*

NLSAT decides on literals *and* on values for variables, in a fixed order. On the example:

1. Guess $x = 1/2$.
2. The circle now demands $y^2 < 3/4$; the hyperbola demands $y > 2$. No $y$ works.
3. **Explain.** Project only the polynomials in this conflict, near this point. The same clash happens for every $x$ in $(0, 1)$.
4. **Learn** a clause and backtrack:

$$
\neg(x^2 + y^2 < 1) \;\vee\; \neg(xy > 1) \;\vee\; x \le 0 \;\vee\; x \ge 1
$$

*In words: these two constraints can't both hold while $x$ is strictly between 0 and 1.* The clause contains new literals ($x \le 0$, $x \ge 1$) that weren't in the input. Termination still holds, because all literals that can ever be generated come from a finite set, the full CAD projection ([NLSAT paper, theorems 1 and 5](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/nonlinear.pdf)).

Two gains over plain CAD: polynomials outside the conflict are never projected, and the sample point tells the projection which coefficients vanish, so it can skip the pessimistic cases. The framework, guessing concrete models in place of only truth values, was generalized as **MCSAT** and is the core of Yices2's nonlinear solver.

Since then the work has gone into the *explain* step:

- **Levelwise construction** builds the cell around the sample one variable at a time, choosing among several valid projections at each level ([JSC 2024](https://pureportal.coventry.ac.uk/en/publications/levelwise-construction-of-a-single-cylindrical-algebraic-cell/)). Z3's NLSAT switched to it in 4.15.5, February 2026 ([release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md)).
- **Deliberately smaller cells.** When a high-degree polynomial bounds the cell, put a simple linear bound just inside it and avoid an expensive resultant. More cells, each much cheaper: the best version solved 58 more of 1,684 hard instances ([Promies et al. 2025](https://arxiv.org/html/2512.14269v1)). Z3 5.0.0 ships a version of this as "Nl2Lin".
- **Decision heuristics.** Ordering variables by activity and remembering their last good values, both standard in [[CDCL SAT Solving#Which Variable Next|SAT solvers]], clearly beat a fixed order in Yices2 ([CAV 2025](https://link.springer.com/chapter/10.1007/978-3-031-98682-6_3)).

### Cylindrical Algebraic Coverings

---

*Keep the sampling idea but collect the failed regions in order along each axis. When the intervals cover the whole line, the problem is unsat, and the covering itself shows why.*

The covering method (CDCAC, 2020) also guesses $x$ and generalizes failures, but doesn't learn clauses. At each level it stores excluded **intervals**, which may overlap, and stops when they cover the line.

Above $x = 1/2$, two intervals do the job of seven cells:

$$
\underbrace{(-\infty,\; 2\,]}_{\text{hyperbola needs } y > 2} \;\cup\; \underbrace{\left[\tfrac{\sqrt 3}{2},\; \infty\right)}_{\text{circle needs } y < \sqrt 3/2} \;=\; \mathbb{R}
$$

*In words: each constraint forbids half of the line and the halves overlap.* The overlap stays as long as neither bound jumps or disappears, which is exactly what the polynomials $x^2 - 1$, $x$ and $x^4 - x^2 + 1$ track. So the failure extends to all of $(0, 1)$. Seven samples along $x$ (one per piece) finish the proof, and above $x > 1$ a single constraint is enough.

| | CAD | NLSAT | Coverings |
|---|---|---|---|
| Starts with | Algebra | Guessing | Guessing |
| Remembers conflicts as | nothing, it builds all cells | learned clauses, visible to the whole search | intervals, only for the current path |
| Needs a purpose-built SAT core | No | Yes | No, it plugs in as a theory solver |
| Solved of 11,489, 60 s, same code base ([2020 paper](https://arxiv.org/pdf/2003.05633)) | 8,516 | **8,930** | 8,738 |

The row on SAT cores is my reading of the designs; the authors describe their method as keeping its bookkeeping inside a depth-first procedure. They also found the last two complementary: 555 problems were solved only by NLSAT and 358 only by coverings.

### Gröbner Bases and Interval Reasoning

---

*Two inexpensive helpers. Gröbner bases handle equations by rewriting; intervals handle ranges by plain arithmetic. Neither is complete, and both are often enough.*

**Gröbner bases** treat each equation as a rewrite rule and add missing rules until every polynomial has one normal form. This is completion, as in [[Superposition and Saturation Theorem Proving]], for polynomials. (With 0/1 variables it checks circuits: [[XOR and Algebraic Reasoning in Solvers]].) If $1 = 0$ falls out, the equations are contradictory.

They shine where the reasoning is pure algebra. From $x - y = m \cdot k$ (so $m$ divides $x - y$) conclude $xz - yz = m \cdot (kz)$: multiply the hypothesis by $z$ and nothing else is needed. The same works modulo $2^8$. Lean's `grind` proves `(x + 16) * (x - 16) = x ^ 2` for `UInt8`, because it knows $16 \cdot 16 = 256$ is zero there ([Lean reference](https://lean-lang.org/doc/reference/latest/The--grind--tactic/Algebraic-Solver-_LPAR_Commutative-Rings___-Fields_RPAR_)). The limits: Gröbner bases know nothing about $<$, and they can blow up, so Z3 only runs a "best effort" version with a bounded number of steps ([CAV 2024](https://link.springer.com/chapter/10.1007/978-3-031-65627-9_2)).

**Intervals** push bounds from factors to products and back, as in [[Abstract Interpretation]]. How the polynomial is written matters. With $x \ge 2$, $y \ge -1$, $z \ge 2$:

| Form | Computation | Result |
|---|---|---|
| $xy + xz$ | $[2,\infty) \cdot [-1,\infty) + [2,\infty) \cdot [2,\infty)$ | $(-\infty, \infty)$ |
| $x(y + z)$ | $[2,\infty) \cdot [1, \infty)$ | $[2, \infty)$ |

*In words: the first form forgets that both $x$'s are the same number.* So Z3 tries different factorizations, called **Horner** or **cross-nested** forms, and looks for one whose interval excludes the current value ([Vienna lectures](https://z3prover.github.io/slides/guest-lectures-wien-2025/lecture4-arithmetic.html)).

### Integers

---

*Integer solvers borrow the real machinery, add rounding, and accept that some questions will never be answered.*

- **Start from the reals.** If the real relaxation is unsat, so is the integer problem.
- **Branch and bound.** If $x = 2.4$ comes back, add $x \le 2 \vee x \ge 3$ and continue. In NLSAT-style solvers the branch becomes part of conflict analysis ([VMCAI 2017 abstract](https://www.doi.org/10.1007/978-3-319-52234-0_18)). It "might branch infinitely often for the same variable" ([Kremer, Corzilius, Ábrahám 2016](https://gereon-kremer.de/static/2016-casc-nia.pdf)).
- **Linearization with integer rounding.** Strict inequalities become $\le$ with a step of 1, which makes tangent lemmas bite harder. It "makes the biggest difference for solving NIA in Z3" ([Vienna lectures](https://z3prover.github.io/slides/guest-lectures-wien-2025/lecture4-arithmetic.html)).
- **Divisibility.** From $xy = z$, conclude that $x$ divides $z$; if $x > z \ge 0$ then $z = 0$.
- **Bounded search.** Bit-blast with small widths, or split a small-domain variable into cases so that each case is linear. Good at finding solutions, no help with proving that none exist.

**An example no amount of branching solves.** Is there an integer solution to $x^2 = 3y + 2$? Over the reals there are infinitely many, one for every $x$. Branching fixes $x = 0$, then $1$, then $2$, and each time $y = (x^2 - 2)/3$ is fractional, but another $x$ is always left. The proof is a line of modular arithmetic: a square leaves remainder 0 or 1 when divided by 3, never 2. A solver answers this only if some component happens to think in remainders.

### How Z3 and cvc5 Combine the Pieces

---

*Both run a waterfall: cheap checks first, algebra last. They differ in the algebra at the bottom and in how early they let it run.*

```mermaid
flowchart TD
    A[Linear solver, products as opaque variables] -->|unsat| U[unsat]
    A -->|model| B{All products correct?}
    B -->|yes| S[sat]
    B -->|no| C[Patch values so products match]
    C -->|works| S
    C -->|fails| D[Interval bounds, Horner forms]
    D -->|nothing new| E[Bounded Gröbner reduction]
    E -->|nothing new| F[Linearization lemmas: zero, sign, order, tangent]
    F -->|nothing new| G[NLSAT]
    D -->|lemma| A
    E -->|lemma| A
    F -->|lemma| A
    G -->|conflict clause| A
    G -->|model| S
```

The diagram is Z3's order as presented in section 5 of [Arithmetic Solving in Z3](https://link.springer.com/chapter/10.1007/978-3-031-65627-9_2), simplified. In practice Z3 also makes selected NLSAT calls with a small resource bound *before* the incomplete steps, which costs time on easy problems and pays off overall.

| | Z3 | cvc5 |
|---|---|---|
| Heavy engine | NLSAT | Coverings, using the libpoly library |
| Linearization | Late in the waterfall | First a **light** pass whose lemmas don't create unboundedly many new terms. The full pass, with tangent planes, is off by default for QF_NRA because "it tends to diverge in cases where the coverings solver quickly terminates" |
| Equations | Bounded Gröbner reduction | (not described in the paper) |
| Fixing the model | Three patch attempts per product | "a few very simple heuristics" |

The cvc5 column is from the [IJCAR 2022 system description](https://gereon-kremer.de/static/2022-ijcar-nonlinear.pdf); defaults have changed since, see [[#Where It Is Now]].

### Proofs for Nonlinear Lemmas

---

*A linearization lemma is one identity and easy to check. A region excluded by cylindrical algebra rests on a whole theory of when roots stay put, and nobody checks that end to end yet.*

| Kind of step | What a checker must verify | Status |
|---|---|---|
| Sign, monotonicity, tangent lemma | A small inequality about products | cvc5 emits it; Lean replays it |
| Positivstellensatz certificate | Expand polynomials, compare to $-1$ | Easy to check, rarely what a solver produces |
| Gröbner step | The goal equals $\sum$ (multiplier $\times$ equation) | Practical over finite fields: all 392 proofs cvc5 produced on 403 benchmarks were verified ([FMCAD 2026](https://hanielbarbosa.com/papers/2026fmcad-ffproofs.pdf)) |
| Coverings | The intervals cover the line (easy), and each interval is truly excluded (needs CAD theory) | cvc5 gives "at least a proof skeleton" |
| NLSAT clause | The clause holds for all reals (needs CAD theory) | Its inventors' own slides: "Lemmas are hard to check" ([slides](https://leodemoura.github.io/files/nlsat.pdf)) |

Ábrahám, Davenport, England and Kremer argue that coverings are the better starting point, because "the covering itself is explicit and easy to verify", while the theory underneath "is still a barrier to verifiable proofs" ([2021](https://arxiv.org/pdf/2108.05320)).

The CPP 2026 formalization shows what checking buys. Writing cvc5's linearization calculus in Lean uncovered a wrong formula in one of its $\exp$ rules, since fixed. The replay also isn't complete: one linearization step that cvc5 doesn't justify leaves a hole "in about half the problems" ([Mascarenhas et al.](https://hanielbarbosa.com/papers/2026cpp.pdf)). More in [[Kernel-Checked SMT Proofs in Proof Assistants]] and [[Unsat Cores and Proof Production in SMT]].

---

## ***What Verifiers and Compilers Do About It***

---

*The dependable strategy is to keep nonlinear reasoning out of ordinary queries, prove the few product facts separately, and hand them over as lemmas.*

The array example as a lemma, in Dafny syntax (hand-written for this note, not run):

```dafny
lemma RowMajorInBounds(i: int, j: int, h: int, w: int)
  requires 0 <= i < h && 0 <= j < w
  ensures  i * w + j < h * w
{
  assert (h - 1 - i) * w >= 0;                      // the one product that matters
  assert (h - 1 - i) * w == h * w - w - i * w;      // expand it
}                                                    // the rest is linear
```

*In plain English: a person chose which two facts to multiply. After that the solver only adds.*

| Tool | Default | How to get nonlinear reasoning |
|---|---|---|
| **Verus** | Off, "intentionally" | `assert(...) by(nonlinear_arith)` sends that one fact to Z3 as a separate query without the surrounding context; `by(integer_ring)` sends ring equations to the Singular algebra system, with no inequalities and no division ([guide](https://verus-lang.github.io/verus/guide/nonlinear.html)) |
| **Dafny** | On | Switches reduce it; the FAQ says that leaning on manual lemmas instead improves "overall proof success", and the standard library has many such lemmas ([FAQ](https://dafny.org/dafny/HowToFAQ/FAQNonlinearArith)) |
| **Lean** | On request | `nlinarith` for inequalities, `grind` for ring equations |

**Why the caution.** Nonlinear terms make a query sensitive to things that shouldn't matter. The Mariposa study found one of its six projects, vWasmF, almost free of unstable proofs; that project disables the nonlinear solver, "anecdotally prone to instability", among other measures. The authors suggest limiting nonlinear arithmetic but didn't measure its share of the blame ([FMCAD 2023](https://www.andrew.cmu.edu/user/bparno/papers/mariposa.pdf)). See [[Proof Stability in Auto-Active Verifiers]].

**A concrete case, October 2026.** Someone comparing two Z3 versions on 168,334 proof obligations reported one that 5.1.0 proves in 3.5 seconds and 5.3.1 hadn't finished after 300, ignoring its resource limit on the way. Their profile pointed at the cross-nested interval step. Turning off Gröbner reduction brought the answer back in 30 seconds ([Z3 issue 11315](https://github.com/Z3Prover/z3/issues/11315)). The obligation was provable all along; what changed was how the solver spent its time. Version 5.3.2, released the same day, lists "Respect resource limits during nonlinear common-factor exploration" ([release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md)).

**Compilers mostly use [[Bit-Vector Solving and Bit-Blasting|bit-vectors]] instead.** Machine multiplication wraps, so tools for [[Translation Validation]] and [[Superoptimization]] ask about fixed-width values, which is decidable but not cheap. SAT solvers struggle even to show $a \cdot b = b \cdot a$: in 2016 Armin Biere wrote that "no known technique" managed it beyond 16 bits when the problem is given as plain clauses. Beame and Liew, who quote him, then proved that short proofs exist ([arXiv 1705.04302](https://arxiv.org/pdf/1705.04302)). A better encoding brought 16 bits down to seconds in 2026; [[Bit-Vector Solving and Bit-Blasting#Why Multipliers Are Hard for SAT|the details are here]]. Going the other way, **int-blasting** rewrites a wide `bvmul` as

$$
(x \cdot y) \bmod 2^k
$$

and uses the integer methods from this note. On 35 smart-contract problems with 256-bit words it solved 24, against 16 for the best bit-blaster tried. On general bit-vector benchmarks it isn't competitive ([VMCAI 2022](https://cs.stanford.edu/~niemetz/publications/2022/ZoharIMNNPRBT-VMCAI22.pdf)).

---

## ***Where It Is Now***

---

*As of December 25, 2026: mature engines, tuned harder every year, with real problems mostly solved and integer problems not. Correctness of the algebra code is the uncomfortable part.*

**SMT-COMP 2026, single query, 1,200 seconds:**

| Solver | Real, solved of 1,020 (QF_NRA) | Integer, solved of 2,857 (QF_NIA, QF_NIRA) |
|---|---|---|
| Z3-alpha2 | **946** (winner) | **2,408** (winner) |
| Z3-Z3++ | not listed | 2,408 |
| Z3-GEX | 953 (not eligible in this ranking) | 2,359 |
| Yices2 | 909 | 2,145 |
| cvc5 | 913 | 2,001 |
| SMT-RAT | 849 | not listed |

Sequential scores from the [real](https://smt-comp.github.io/2026/results/qf_nonlinearrealarith-single-query/) and [integer](https://smt-comp.github.io/2026/results/qf_nonlinearintarith-single-query/) pages. Entries built on another solver must beat it by 10% to be eligible, which Z3-GEX missed here; it won the parallel ranking for reals.

- **Strategy matters as much as algorithms, on integers.** Z3-alpha2 searches for better Z3 strategies. It solved 2,408 integer problems where the Z3 it builds on solved 2,192. All three leading integer entries are Z3 derivatives.
- **Z3 in 2026.** 5.0.0 (July) brought levelwise improvements, Nl2Lin and adaptive limits for Gröbner reduction. 5.1.0 (August) added "LP-based nonlinear bound optimization for cross-nested conflicts" and a cheap bound check before the nonlinear engines run. 5.3.0 (October) can optimize an objective over NLSAT cells ([release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md); dates from [releasealert](https://releasealert.dev/github/Z3Prover/z3)). The newest version is 5.5.0 (December 4); I couldn't read its full notes. The notes don't explain the LP step further; from the wording, it asks the linear solver for the tightest current bounds on the parts of a product and feeds those into the interval check.
- **cvc5.** 1.4.0 (September 2026) added an option that states zero lemmas ($v = 0 \Rightarrow vw = 0$) up front, which "significantly reduces run-to-run instability on non-linear integer arithmetic"; 1.5.0 turns it on by default for quantifier-free logics ([NEWS](https://github.com/cvc5/cvc5/blob/main/NEWS.md)).
- **Wrong answers were fixed in both.** Z3 5.3.0 and 5.3.1 fixed unsound power and exponent lemmas. cvc5 1.4.0 fixed two coverings bugs, one of which ignored polynomials that vanish entirely, and 1.5.0 fixed another that "led to wrong answers by the coverings solver". These are the parts that no proof checker covers.
- **Satisfiable instances attract new methods.** HELMS mixes local search in two dimensions with MCSAT and CAD, and reports 2,166 of 2,171 selected problems against 2,067 for Z3, on strict inequalities only for the SMT-LIB part ([Ding et al.](https://arxiv.org/html/2507.00557v2)). GANRA uses gradient descent on GPUs with help from language models. On one benchmark family it reports more than five times as many satisfiable answers in under a twentieth of the time ([March 2026](https://arxiv.org/abs/2603.07764v1)). Neither GPU descent nor local search can show *unsat*.
- **Smaller conflicts from coverings.** Choosing which intervals to keep is a set-covering problem in disguise. A January 2026 paper formalizes it and solves many instances by reduction alone; the effect inside a solver is still to be measured ([Babatunde, England, Sadeghimanesh](https://arxiv.org/abs/2601.14424)).

---

## ***Trade-offs & Open Problems***

---

*Every engine here trades completeness, speed or trust against the others, and the integer case has no end point.*

| Engine | Strong at | Weak at |
|---|---|---|
| Incremental linearization | Unsat with slack, integers, transcendental functions, proofs | Irrational solutions, tight constraints, can loop forever |
| NLSAT | Complete for reals, fast on satisfiable problems | High degree, many variables, unverifiable lemmas |
| Coverings | Complete for reals, works as a plug-in, explicit structure | Slightly behind NLSAT alone; conflicts are not reused across branches |
| Gröbner bases | Equations, modular and finite-field reasoning | Inequalities, blow-up |
| Intervals | Cheap, great with tight bounds | Forgets correlations |
| Bit-blasting, local search, gradient descent | Finding solutions | Cannot prove absence |

- **When to run the expensive engine.** Eager NLSAT calls slow down easy problems and rescue hard ones. No static order suits every benchmark, which is why tuned strategies win.
- **Performance is not monotone.** A solver upgrade that helps on average can lose a specific proof, as in the October 2026 case. Verifiers respond by pinning versions and isolating queries.
- **A checkable proof for algebraic conflicts** is still missing. It needs a formalized theory of when roots of polynomials stay separate, plus solvers that log enough to use it.
- **Division.** Jovanović suggests either fixing a value for $x/0$ or moving division by variables into a different theory. Both would change the meaning or the category of existing benchmarks.
- **Choosing the products.** The hard step in the array example, deciding which facts to multiply, has no principled answer. Tools try all pairs once, follow the current wrong model, or ask a person.

---

## ***Resources***

---

*Start with the Z3 chapter for how an industrial solver orders these steps, then the NLSAT slides and the first half of the coverings paper for the algebra.*

**Start here**

- Bjørner and Nachmanson, [Arithmetic Solving in Z3](https://link.springer.com/chapter/10.1007/978-3-031-65627-9_2), CAV 2024, section 5, and Bjørner's [Vienna lecture 4](https://z3prover.github.io/slides/guest-lectures-wien-2025/lecture4-arithmetic.html), 2025.
- Jovanović and de Moura, [NLSAT slides](https://leodemoura.github.io/files/nlsat.pdf) (the circle-and-hyperbola pair comes from there).

**Core papers**

- Jovanović and de Moura, [Solving Non-linear Arithmetic](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/nonlinear.pdf), IJCAR 2012.
- Cimatti, Griggio, Irfan, Roveri, Sebastiani, [Incremental Linearization for Satisfiability and Verification Modulo Nonlinear Arithmetic and Transcendental Functions](https://iris.unitn.it/retrieve/e3835195-298b-72ef-e053-3705fe0ad821/main.pdf), ACM TOCL 19(3), 2018 (its experiment tables weren't readable for this note).
- Ábrahám, Davenport, England, Kremer, [Deciding the Consistency of Non-Linear Real Arithmetic Constraints with a Conflict Driven Search Using Cylindrical Algebraic Coverings](https://arxiv.org/pdf/2003.05633), 2020.
- Kremer, Reynolds, Barrett, Tinelli, [Cooperating Techniques for Solving Nonlinear Real Arithmetic in the cvc5 SMT Solver](https://gereon-kremer.de/static/2022-ijcar-nonlinear.pdf), IJCAR 2022.
- [Levelwise construction of a single cylindrical algebraic cell](https://pureportal.coventry.ac.uk/en/publications/levelwise-construction-of-a-single-cylindrical-algebraic-cell/), JSC 2024 (abstract only).
- England, Bradford, Davenport, [Recent Advances in Real Geometric Reasoning](https://arxiv.org/pdf/1504.06484): history and complexity.

**Integers and division**

- Borralleras et al., [Incomplete SMT Techniques for Solving Non-Linear Formulas over the Integers](https://arxiv.org/pdf/2008.13601).
- Kremer, Corzilius, Ábrahám, [branch and bound for nonlinear integer arithmetic](https://gereon-kremer.de/static/2016-casc-nia.pdf), CASC 2016; Jovanović, [Solving Nonlinear Integer Arithmetic with MCSAT](https://www.doi.org/10.1007/978-3-319-52234-0_18), VMCAI 2017 (abstract only).
- Jovanović, [Nonlinear Arithmetic with SMTLIB Division is Undecidable](https://arxiv.org/pdf/2605.26181), 2026; Brown, [Semantics of Division for Polynomial Solvers](https://arxiv.org/pdf/2412.00963), 2024.
- Zohar et al., [Bit-Precise Reasoning via Int-Blasting](https://cs.stanford.edu/~niemetz/publications/2022/ZoharIMNNPRBT-VMCAI22.pdf), VMCAI 2022; Beame and Liew, [Towards Verifying Nonlinear Integer Arithmetic](https://arxiv.org/pdf/1705.04302), 2017.

**Recent engine work**

- Promies, Nalbach, Ábrahám, Wagner, [More is Less](https://arxiv.org/html/2512.14269v1), 2025; Hader, Irfan, Graham-Lengrand, [Decision Heuristics in MCSat](https://link.springer.com/chapter/10.1007/978-3-031-98682-6_3), CAV 2025.
- Babatunde, England, Sadeghimanesh, [Optimising Cylindrical Algebraic Coverings](https://arxiv.org/abs/2601.14424), 2026 (abstract only); Ding et al., [A Hybrid SMT-NRA Solver](https://arxiv.org/html/2507.00557v2); Brix et al., [Using GPUs And LLMs Can Be Satisfying](https://arxiv.org/abs/2603.07764v1), 2026 (abstract only).

**Proofs**

- Ábrahám et al., [Proving UNSAT in SMT: The Case of Quantifier Free Non-Linear Real Arithmetic](https://arxiv.org/pdf/2108.05320), 2021.
- Mascarenhas et al., [Formalization of a Proof Calculus for Incremental Linearization](https://hanielbarbosa.com/papers/2026cpp.pdf), CPP 2026.
- Saccomani et al., [Proof Production for Satisfiability Modulo Finite Fields](https://hanielbarbosa.com/papers/2026fmcad-ffproofs.pdf), FMCAD 2026.

**In practice**

- [Verus guide: nonlinear arithmetic](https://verus-lang.github.io/verus/guide/nonlinear.html), [Dafny FAQ](https://dafny.org/dafny/HowToFAQ/FAQNonlinearArith), [Lean `grind` ring solver](https://lean-lang.org/doc/reference/latest/The--grind--tactic/Algebraic-Solver-_LPAR_Commutative-Rings___-Fields_RPAR_), [`nlinarith`](https://leanprover-community.github.io/mathlib_docs/tactic/linarith/frontend.html).
- [Z3 release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md), [cvc5 NEWS](https://github.com/cvc5/cvc5/blob/main/NEWS.md), [SMT-COMP 2026 participants](https://smt-comp.github.io/2026/participants/).
- Zhou et al., [Mariposa](https://www.andrew.cmu.edu/user/bparno/papers/mariposa.pdf), FMCAD 2023.

---

## ***Related Notes***

---

*The linear solver underneath, the neighbours that also sit at the edge of decidability, and the tools that suffer when this part misbehaves.*

- [[CDCL SAT Solving]]: guess, propagate, learn on Booleans; NLSAT does the same on real numbers.
- [[Linear Arithmetic in SMT Solvers]]: the simplex core that every method here feeds with lemmas.
- [[Bit-Vector Solving and Bit-Blasting]]: the same products with wraparound, turned into circuits.
- [[Presburger Arithmetic and Quantifier Elimination]]: integers with quantifiers but no products, the decidable side of the border.
- [[Proof Stability in Auto-Active Verifiers]]: why verifiers switch this theory off.
- [[Unsat Cores and Proof Production in SMT]] and [[Kernel-Checked SMT Proofs in Proof Assistants]]: what happens to these lemmas in a proof.
- [[SMT Quantifier Instantiation and Triggers]]: the other big source of incompleteness in verifier queries.
- [[Effectively Propositional Logic and Decidable Fragments]]: staying decidable by restricting the formula.
- [[Superposition and Saturation Theorem Proving]]: completion, the general form of the Gröbner idea.
- [[Craig Interpolation in Synthesis and Verification]]: the abstraction-refinement loop in its original setting.
- [[Abstract Interpretation]]: interval reasoning as an analysis of its own.
- [[Loop Invariants and Hoare Logic]], [[Dependent and Refinement Types]] and [[Bounds Check Elimination]]: where the queries come from.
- [[Translation Validation]] and [[Superoptimization]]: the bit-vector route around the problem.
- [[Floating-Point Error Analysis Tools]]: nonlinear real expressions with rounding on top.
- [[Hammers and Premise Selection]]: proof assistants that call these solvers.
- [[Pseudo-Boolean Proof Logging]]: another arithmetic proof system, over 0/1 variables.
- [[Floating-Point Decision Procedures]]: what changes when every operation also rounds.
- [[Proof Complexity for Solver Builders]]: what is known about proofs of product identities at bit level.
- [[XOR and Algebraic Reasoning in Solvers]]: the same polynomial methods where every variable is 0 or 1.
