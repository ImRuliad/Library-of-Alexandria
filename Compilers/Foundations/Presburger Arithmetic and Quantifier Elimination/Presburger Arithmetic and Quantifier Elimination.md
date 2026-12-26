---
tags:
  - compilers
  - foundations
  - verification
  - presburger-arithmetic
  - quantifier-elimination
  - dependence-analysis
  - polyhedral-model
  - smt
status: complete
sources:
  - https://www.cs.ox.ac.uk/people/christoph.haase/home/publication/haa-18/haa-18.pdf
  - https://theory.stanford.edu/~arbrad/slides/cs156/lec7.pdf
  - http://www.cs.umd.edu/~pugh/papers/omega.pdf
  - https://drum.lib.umd.edu/items/02b940c2-e57a-4355-898e-06dd8f4db43e
  - https://www.cs.umd.edu/projects/omega
  - https://www.cs.umd.edu/projects/omega/sectionstar3_1.html
  - https://www.cs.utexas.edu/~isil/cs389L/lecture13-6up.pdf
  - https://link.springer.com/doi/10.1007/978-3-7091-9459-1_5
  - https://portal.mardi4nfdi.de/wiki/Publication:1247317
  - https://pure.psu.edu/en/publications/the-complexity-of-presburger-arithmetic-with-bounded-quantifier-a/
  - https://arxiv.org/pdf/cs/0506008
  - https://arxiv.org/pdf/2405.01183
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ICALP.2024.142
  - https://arxiv.org/html/2407.07083v1
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.MFCS.2025.72
  - https://proceedings.kr.org/2025/2/kr2025-0002-akshay-et-al.pdf
  - https://www.sciencedirect.com/science/article/abs/pii/S0747717126000702
  - https://www.csd.uwo.ca/~mmorenom//Publications/ISSAC_2025_talk.pdf
  - https://ondrik.github.io/publications/cav24-presburger-automata.pdf
  - https://infoscience.epfl.ch/record/255788/files/ReynoldsETAL17SolvingQuantified.pdf
  - https://people.ciirc.cvut.cz/~janotmik/lpar15.pdf
  - https://z3prover.github.io/slides/guest-lectures-wien-2025/lecture8-quantifiers.html
  - https://theory.stanford.edu/~nikolaj/programmingz3.html
  - https://www.csl.sri.com/users/sgl/Work/Reports/2026-yicesQS.pdf
  - https://smt-comp.github.io/2026/results/lia-single-query
  - https://smt-comp.github.io/2026/results/arith-single-query
  - https://www.cs.ox.ac.uk/people/christoph.haase/home/trends-in-arithmetic-theories/pdf/verdoolaege-trends-22.pdf
  - https://libisl.sourceforge.io/manual.pdf
  - https://spcl.inf.ethz.ch/Publications/.pdf/fpl.pdf
  - https://acohen.gitlabpages.inria.fr/impact/impact2022/papers/paper9.pdf
  - https://mlir.llvm.org/doxygen/AffineAnalysis_8cpp_source.html
  - https://lists.llvm.org/pipermail/mlir-commits/2026-July/176171.html
  - https://gcc.gnu.org/pipermail/gcc-patches/2006-March/192204.html
  - https://isabelle.in.tum.de/~nipkow/pubs/presburger.pdf
  - https://isabelle.in.tum.de/dist/library/HOL/HOL/Presburger.html
  - https://lean-lang.org/doc/api/Lean/Elab/Tactic/Omega.html
  - https://docs.rocq-prover.org/v8.13/refman/addendum/omega.html
  - https://arxiv.org/abs/2609.34882
  - https://arxiv.org/abs/1703.01212
  - https://arxiv.org/pdf/1705.08792
created: 2026-12-25
updated: 2026-12-25
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What the Language Can and Can't Say|What the Language Can and Can't Say]]
    - [[#Quantifier Elimination in One Idea|Quantifier Elimination in One Idea]]
    - [[#Why Divisibility Has to Be Added|Why Divisibility Has to Be Added]]
    - [[#Semilinear Sets: The Shape of the Answers|Semilinear Sets: The Shape of the Answers]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Cooper's Algorithm|Cooper's Algorithm]]
    - [[#Worked Example: The Footprint of a Strided Loop|Worked Example: The Footprint of a Strided Loop]]
    - [[#The Omega Test: Real and Dark Shadows|The Omega Test: Real and Dark Shadows]]
    - [[#Worked Example: One Variable, Three Outcomes|Worked Example: One Variable, Three Outcomes]]
    - [[#Dependence Analysis With Symbolic Answers|Dependence Analysis With Symbolic Answers]]
    - [[#When a Compiler Really Needs Quantifiers|When a Compiler Really Needs Quantifiers]]
    - [[#Automata: Reading Numbers Bit by Bit|Automata: Reading Numbers Bit by Bit]]
    - [[#Lazy Elimination in SMT Solvers|Lazy Elimination in SMT Solvers]]
    - [[#How isl and MLIR Do It|How isl and MLIR Do It]]
    - [[#How Hard Is It?|How Hard Is It?]]
    - [[#Where Decidability Ends|Where Decidability Ends]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Presburger arithmetic is integer arithmetic with addition, comparison and quantifiers, but no multiplication of variables. Every question in it can be answered by a program, which is why loop optimizers and verifiers are built on it. The cost of the answer depends mostly on how the quantifiers are nested.*

- **The language** is "for all" and "there exists" over integers, with $+$, $\le$ and constant multiples. That is exactly enough to talk about affine loops and array subscripts, and little enough to stay decidable.
- **Quantifier elimination (QE)** turns "is there an $i$ such that ...?" into an equivalent condition that no longer mentions $i$. In a compiler, that condition is a run-time check, a footprint or a dependence distance.
- **Three classic routes.** Cooper's algorithm (1972) tries a finite list of candidate values. Pugh's Omega test (1991) squeezes out a variable like Fourier-Motzkin and patches the gaps between integers. Büchi's automata (1960) read numbers one bit at a time.
- **Worst-case cost is extreme, typical cost is not.** Full Presburger arithmetic needs at least doubly exponential time ([Fischer and Rabin](https://link.springer.com/doi/10.1007/978-3-7091-9459-1_5)). The existential fragment is only NP-complete ([Haase's survey](https://www.cs.ox.ac.uk/people/christoph.haase/home/publication/haa-18/haa-18.pdf)), and in Pugh's dependence problems the expensive steps were never needed ([Pugh](http://www.cs.umd.edu/~pugh/papers/omega.pdf)).
- **A 2024 result corrected the textbooks.** Removing one block of existential quantifiers takes singly exponential time, not doubly as had been claimed ([Haase et al., ICALP 2024](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ICALP.2024.142)).
- **As of December 2026**, quantified integer arithmetic is still hard for solvers: the SMT-COMP 2026 winner solved 214 of 300 LIA problems, and Amaya, an automata-based solver, solved 200 and won the satisfiable-instances ranking ([results](https://smt-comp.github.io/2026/results/lia-single-query)). Compilers mostly reach this theory through isl and MLIR's Presburger library.

---

## ***The Problem***

---

*Loop optimizers and verifiers keep asking questions about integers they can't enumerate, because the bounds are unknown at compile time. Rational approximations give wrong answers in both directions, so the questions need real integer reasoning, sometimes with nested quantifiers.*

Here is a loop with an awkward pair of subscripts:

```c
for (int i = 0; i < N; i++)
    A[2*i] = A[i + 10];
```

Can the iterations run in parallel? Only if no iteration writes an element that another one reads. Written as a formula, with $i$ the writing iteration and $j$ the reading one:

$$
\exists\, i, j:\quad 0 \le i < N \;\wedge\; 0 \le j < N \;\wedge\; 2i = j + 10 \;\wedge\; i \ne j
$$

*In words: are there two different iterations inside the loop bounds that touch the same element?* A yes or no isn't available, because $N$ is unknown. What the compiler wants is the condition on $N$. Here it is $N \ge 6$, so the loop is safe to parallelize exactly when $N \le 5$, and that comparison can be emitted as a run-time guard. The derivation is [[#Dependence Analysis With Symbolic Answers|below]].

Getting there means removing $i$ and $j$ from the formula without changing its meaning. Three things make that harder than it is over the rationals:

| Difficulty | Example | What goes wrong if ignored |
|---|---|---|
| **Gaps between integers** | $4 \le 3x$ and $2x \le 3$ | A rational solution exists ($x = 1.4$), an integer one doesn't |
| **Parity and strides** | $\exists i.\; 2i + 1 = k$ | The answer is "$k$ is odd", which no set of inequalities can say |
| **Nested quantifiers** | "every value read was overwritten first" | It is a $\forall\exists$ question, so checking one system of constraints isn't enough |

The quantifier-free part of this theory, and how solvers search it quickly, is the subject of [[Linear Arithmetic in SMT Solvers]]. This note is about what changes when quantifiers appear.

---

## ***Foundations***

---

*Four things to have in hand: the exact language, what it means to eliminate a quantifier, why the result needs a "divides" predicate, and what the sets this language describes look like.*

### What the Language Can and Can't Say

---

*A Presburger formula combines affine comparisons with and, or, not, for all and there exists. Multiplying by a constant is shorthand for repeated addition; multiplying two variables is forbidden.*

Presburger arithmetic is the first-order theory of the integers with $0$, $1$, $+$ and $<$ ([Haase](https://www.cs.ox.ac.uk/people/christoph.haase/home/publication/haa-18/haa-18.pdf)).

| You can say | How |
|---|---|
| $3i + 2j \le N$ | Constant multiples are repeated addition |
| $k$ is even | $\exists q.\; k = 2q$ |
| $q = \lfloor i / 32 \rfloor$ (a tile index) | $32q \le i \;\wedge\; i < 32q + 32$ |
| $r = i \bmod 4$ | $\exists q.\; i = 4q + r \;\wedge\; 0 \le r < 4$ |
| $m = \max(a, b)$ | $m \ge a \wedge m \ge b \wedge (m = a \vee m = b)$ |

| You can't say | Why it matters |
|---|---|
| $i \cdot j$, or `A[i*n + j]` with $n$ unknown | Linearized arrays with symbolic strides fall outside |
| `A[B[i]]` | The contents of $B$ are an unknown function, not arithmetic |
| $2^k$ | Exponentials are a different, larger theory |

The language of isl, the main compiler library here, is the same thing with floor division built in: true, quasi-affine expressions, $\le$, $=$, the Boolean connectives and both quantifiers ([Verdoolaege, 2022](https://www.cs.ox.ac.uk/people/christoph.haase/home/trends-in-arithmetic-theories/pdf/verdoolaege-trends-22.pdf)).

### Quantifier Elimination in One Idea

---

*Over an infinite domain you can't try every value of a variable. Quantifier elimination works because the formula can only change its mind at a few places, so a finite list of candidates is enough.*

A theory **admits quantifier elimination** if every formula has an equivalent one with no quantifiers. Two reductions make the job small:

1. $\forall x.\, F$ is the same as $\neg \exists x.\, \neg F$, so only $\exists$ needs work.
2. Handle the innermost quantifier first. Then the body $F$ is always quantifier-free.

What remains is one step, repeated: given quantifier-free $F$, find $G$ without $x$ such that $\exists x.\, F(x, \vec{y}) \iff G(\vec{y})$.

*In words: replace "some $x$ works" with a direct test on the other variables.* If all variables get eliminated, what's left is a statement about constants such as $0 < 1$, and the theory is decided.

### Why Divisibility Has to Be Added

---

*Projecting an integer line can leave a set with holes in it. Inequalities can't describe holes, so the target language gets a new predicate, "d divides t".*

Take $\exists x.\; y = 2x$. The answer is "$y$ is even". No Boolean combination of comparisons between $y$ and constants can say that, since any such combination is eventually all true or all false. So plain $+$ and $<$ don't admit QE, and the fix is to add $d \mid t$ ("$d$ divides $t$") for every constant $d$ ([Haase](https://www.cs.ox.ac.uk/people/christoph.haase/home/publication/haa-18/haa-18.pdf)).

Tools pick one of two equivalent spellings. Omega uses divisibility predicates. isl uses floor division, writing $2 \lfloor y/2 \rfloor = y$ ([Verdoolaege, 2022](https://www.cs.ox.ac.uk/people/christoph.haase/home/trends-in-arithmetic-theories/pdf/verdoolaege-trends-22.pdf)).

### Semilinear Sets: The Shape of the Answers

---

*The sets that Presburger formulas define are finite unions of repeating patterns. In one dimension that means "anything you like for a while, then periodic forever".*

A **linear set** starts at a base point and steps by any non-negative combination of periods:

$$
L(\vec{b}, \{\vec{p}_1, \dots, \vec{p}_k\}) = \{\, \vec{b} + \lambda_1 \vec{p}_1 + \dots + \lambda_k \vec{p}_k \;:\; \lambda_i \in \mathbb{N} \,\}
$$

*In words: a corner plus a grid of steps.* A **semilinear set** is a finite union of these. Ginsburg and Spanier showed in 1964 that the semilinear sets are exactly the Presburger-definable ones ([Haase](https://www.cs.ox.ac.uk/people/christoph.haase/home/publication/haa-18/haa-18.pdf)).

A small example: the postage you can make from 5 and 7 cent stamps. It is $\{0, 5, 7, 10, 12, 14, 15, 17, 19, 20, 21, 22\}$ and then every number from 24 on. Irregular at first, then periodic with period 1.

The characterization is a quick way to see what is *not* expressible. The perfect squares never become periodic, so no Presburger formula defines them. It is also how counting problems get closed forms ([[Ehrhart Polynomials and Counting Integer Points]]) and how reachable counter values are described ([[Vector Addition Systems and Coverability]], [[Parameterized Verification and Counter Abstraction]]).

---

## ***How We Got Here***

---

*A 1929 master's thesis proved the theory decidable. Compilers picked it up sixty years later, once Pugh showed that the hard cases almost never occur in array subscripts.*

```mermaid
timeline
    title Deciding integer arithmetic with quantifiers
    1929 : Presburger's thesis, completeness by quantifier elimination
    1960 : Büchi, decision by finite automata
    1964 : Ginsburg and Spanier, definable sets are semilinear
    1972 : Cooper, elimination without disjunctive normal form
    1974 : Fischer and Rabin, doubly exponential lower bound
    1978 : Oppen, triply exponential upper bound
    1980 : Berman, exact complexity class
    1991 : Pugh, the Omega test for dependence analysis
    1992 : Pugh and Wonnacott, quantified dependence questions
    2015 : QSAT in Z3 (Bjørner and Janota)
    2017 : Counterexample-guided instantiation for LIA (Reynolds, King, Kuncak)
    2021 : FPL, the library upstreamed into MLIR (OOPSLA)
    2024 : One quantifier block in singly exponential time (ICALP) : Amaya, automata with algebra (CAV)
    2026 : Omega test verified in Dafny
```

**Logic first.** Tarski asked Presburger to study a fragment of arithmetic, and the resulting thesis proved it complete by eliminating quantifiers. Hilbert saw it as a step toward his program, before Gödel, Turing and Church closed that road for arithmetic with multiplication ([Haase](https://www.cs.ox.ac.uk/people/christoph.haase/home/publication/haa-18/haa-18.pdf)).

**Then practicality.** Presburger's method rewrote the formula into disjunctive normal form at every step. Cooper's 1972 version avoids that, and Oppen showed in 1978 that it runs in triply exponential time ([Haase](https://www.cs.ox.ac.uk/people/christoph.haase/home/publication/haa-18/haa-18.pdf); [Oppen's record](https://portal.mardi4nfdi.de/wiki/Publication:1247317)). Fischer and Rabin had already shown that no method can beat doubly exponential, and that the same bound applies to the *length of proofs*, not only the time to find them ([abstract](https://link.springer.com/doi/10.1007/978-3-7091-9459-1_5)).

**Then compilers.** Exact dependence testing was considered too expensive for a compiler. Pugh measured it: on a 12 MIPS workstation, computing direction vectors for an array pair took under 500 microseconds on average for almost all of his programs ([Pugh](http://www.cs.umd.edu/~pugh/papers/omega.pdf)). The Omega project then grew from a yes/no test into "a complete system for simplifying and verifying Presburger formulas" ([Omega project](https://www.cs.umd.edu/projects/omega)). A 2006 GCC patch added an Omega solver, used only as a checker for GCC's own dependence analyzer ([gcc-patches](https://gcc.gnu.org/pipermail/gcc-patches/2006-March/192204.html)). isl later became the standard library for [[Loop Optimizations#The Polyhedral Model|polyhedral compilation]].

**Then SMT.** Solvers that were excellent without quantifiers borrowed the elimination rules but applied them lazily, one counterexample at a time.

---

## ***How It Works***

---

*Cooper's algorithm is the easiest to state and prove. The Omega test is the one shaped by compiler problems. Automata take a different view of numbers altogether. Modern solvers use pieces of the first two, on demand.*

### Cooper's Algorithm

---

*If some x works, then either one works just above a lower bound, or one works arbitrarily far down. Both cases are finite checks.*

The recipe, following the [Stanford CS156 slides](https://theory.stanford.edu/~arbrad/slides/cs156/lec7.pdf):

1. **Negation normal form.** Push negations down to the atoms.
2. **Only strict inequalities and divisibility.** For example $s = t$ becomes $s < t + 1 \wedge t < s + 1$.
3. **Make every coefficient of $x$ the same.** Multiply each atom so $x$ appears as $\ell x$, where $\ell$ is the least common multiple of its coefficients. Rename $\ell x$ to $x'$ and add $\ell \mid x'$.
4. **Read off three things:** the set $B$ of lower bounds (atoms $b < x'$), the period $\delta$ (least common multiple of all divisors), and $F_{-\infty}$, which is $F$ with every upper-bound atom replaced by true and every lower-bound atom by false.
5. **Write the answer:**

$$
\exists x'.\, F(x') \iff \bigvee_{j=1}^{\delta} F_{-\infty}(j) \;\;\vee\;\; \bigvee_{j=1}^{\delta} \bigvee_{b \in B} F(b + j)
$$

*In words: either $F$ holds for arbitrarily small numbers, in which case only the remainder modulo $\delta$ matters, or $F$ holds within $\delta$ steps above some lower bound.*

The reason is a "slide left" argument. Suppose $x'$ works. Subtract $\delta$. Divisibility atoms don't notice, and upper bounds only get easier. So the smaller value works too, unless the step crossed a lower bound $b$. Keep sliding, and you either stop within $\delta$ of some $b$ or never stop.

There is a mirror-image version using upper bounds, and implementations use whichever set is smaller ([Chaieb and Nipkow](https://isabelle.in.tum.de/~nipkow/pubs/presburger.pdf)).

**The weakness is step 3.** The CS156 slides eliminate $x$ from $3x + 1 > y \wedge 2x - 6 < z \wedge 4 \mid 5x + 1$. The coefficients 3, 2 and 5 give $\ell = 30$, the divisibility atoms push $\delta$ to 120, and three small atoms become a 120-way disjunction.

### Worked Example: The Footprint of a Strided Loop

---

*Which array elements does a loop write? That is a projection, and Cooper's algorithm produces the closed form.*

```c
for (int i = 0; i < n; i++)
    A[2*i + 1] = 0;
```

Element $k$ is written iff $\exists i.\; 0 \le i \wedge i < n \wedge 2i + 1 = k$.

1. Rewrite with $x' = 2i$: $\;-1 < x' \;\wedge\; x' < 2n \;\wedge\; k - 2 < x' \;\wedge\; x' < k \;\wedge\; 2 \mid x'$.
2. $B = \{-1,\; k - 2\}$, $\delta = 2$. $F_{-\infty}$ is false, since there are lower bounds in a conjunction.
3. Candidates are $-1 + 1$, $-1 + 2$, $k - 1$ and $k$. The last fails $x' < k$, and the first two only succeed when they equal $k - 1$. So one candidate matters: $x' = k - 1$.

$$
\text{written}(k) \iff 2 \mid (k - 1) \;\wedge\; 0 \le k - 1 \;\wedge\; k - 1 < 2n
$$

*In words: $k$ is odd and lies between 1 and $2n - 1$.* A brute-force check over small $n$ and $k$ agrees.

In isl notation the same set is `[n] -> { A[k] : (k - 1) mod 2 = 0 and 0 <= k - 1 < 2n }`. Its size, $\max(n, 0)$, is the counting question that [[Ehrhart Polynomials and Counting Integer Points]] picks up.

### The Omega Test: Real and Dark Shadows

---

*Fourier-Motzkin elimination casts a shadow of the solid onto the remaining axes. The Omega test asks which parts of that shadow are guaranteed to have an integer point above them, and searches only the doubtful rim.*

Given a conjunction of constraints, the test first removes **equalities** by substitution. If no variable has coefficient $\pm 1$, a balanced-remainder trick introduces a new variable and shrinks the coefficients until one does. It also **tightens** inequalities: divide by the gcd of the coefficients and round the constant down ([Pugh](http://www.cs.umd.edu/~pugh/papers/omega.pdf)).

Then it eliminates variables. For a lower bound $L \le b\,x$ and an upper bound $a\,x \le U$, with $a, b > 0$:

$$
\textbf{Real shadow:}\quad aL \le bU \qquad\qquad \textbf{Dark shadow:}\quad bU - aL \;\ge\; (a-1)(b-1)
$$

*In words: the real shadow says the gap between the bounds isn't negative, so a rational $x$ fits. The dark shadow says the gap is wide enough that an integer must fall inside.*

```mermaid
flowchart TD
    A["Eliminate x from the constraints"] --> B{"a = 1 or b = 1<br/>for every pair?"}
    B -->|"yes: elimination is exact"| C["Real shadow = dark shadow<br/>continue with one problem"]
    B -->|no| D{"Real shadow has<br/>integer points?"}
    D -->|no| E["No solution"]
    D -->|yes| F{"Dark shadow has<br/>integer points?"}
    F -->|yes| G["Solution exists"]
    F -->|no| H["Splinters: for each lower bound,<br/>try b·x = L + i for a few i"]
    H --> I["Solution exists iff<br/>some splinter has one"]
```

The leftovers lie close to a lower bound, so the test tries $b\,x = L + i$ for each $i$ from 0 to $(ab - a - b)/a$. Each try adds an equality, which removes a variable. These cases are usually called **splinters** or the **grey shadow**. The 1991 paper uses neither term, but the [later lecture notes](https://www.cs.utexas.edu/~isil/cs389L/lecture13-6up.pdf) and implementations do.

**Why it is fast on real code.** If every lower-bound coefficient or every upper-bound coefficient of $x$ is 1, both shadows coincide and nothing is left over. Loop bounds and subscripts are full of 1s. Pugh reports that "none of our test cases required inexact Fourier-Motzkin variable elimination" ([Pugh](http://www.cs.umd.edu/~pugh/papers/omega.pdf)).

**Where it hurts.** Pugh's own "nightmare" is $27 \le 11x + 13y \le 45$ with $-10 \le 7x - 9y \le 4$. The real shadow on $y$ contains the integers 1 and 2, the dark shadow contains none, and all sixteen splinters have to be tried before concluding there is no integer point.

### Worked Example: One Variable, Three Outcomes

---

*A single pair of constraints with coefficients 3 and 2 is enough to see all the cases, and to compare what the two algorithms output.*

Eliminate $x$ from $l \le 3x \wedge 2x \le u$. Here $b = 3$ and $a = 2$, so the real shadow is $2l \le 3u$, the dark shadow is $3u - 2l \ge 2$, and there is one splinter: $3x = l$.

| $l$ | $u$ | $3u - 2l$ | Real shadow | Dark shadow | Integer $x$? | Found by |
|---|---|---|---|---|---|---|
| 3 | 3 | 3 | yes | yes | $x = 1$ | dark shadow |
| 3 | 2 | 0 | yes | no | $x = 1$ | splinter $3x = 3$ |
| 4 | 3 | 1 | yes | no | none | no splinter, $3 \nmid 4$ |
| 5 | 3 | $-1$ | no | no | none | real shadow |

The complete quantifier-free answer from each method:

- **Omega:** $\;3u - 2l \ge 2 \;\;\vee\;\; (3 \mid l \,\wedge\, 2l \le 3u)$
- **Floor division:** $\;2 \lceil l/3 \rceil \le u$

*In words, the second one says: take the smallest integer $x$ that satisfies the lower bound, and check it against the upper bound.* That is isl's style. Both forms agree with brute force for all $l, u$ between $-20$ and $19$ (a small Python script, not solver output).

### Dependence Analysis With Symbolic Answers

---

*Keep the unknown sizes as free variables, eliminate the iteration variables, and the remaining formula is the condition under which the dependence exists.*

Back to `A[2*i] = A[i + 10]`. Split the question by direction, since each kind of dependence constrains different transformations ([[Loop Optimizations#Data Dependence|Data Dependence]]).

**Flow dependence** (iteration $i$ writes, a later $j$ reads): $2i = j + 10$, $i < j$, $0 \le i$, $j < N$.

- Substitute $j = 2i - 10$. Then $i < j$ becomes $i > 10$, and $j < N$ becomes $2i < N + 10$.
- Eliminate $i$: the lower bound $11 \le i$ has coefficient 1, so the elimination is exact. The result is $22 < N + 10$, that is $N \ge 13$.

**Anti dependence** ($j$ reads, a later $i$ overwrites): $j < i$ becomes $i < 10$, $0 \le j$ becomes $i \ge 5$, and $i < N$.

- Eliminate $i$: $5 < 10$ is true, and $5 < N$ remains. The result is $N \ge 6$.

| Trip count | What exists | What is legal |
|---|---|---|
| $N \le 5$ | nothing | any order, including parallel |
| $6 \le N \le 12$ | anti only | parallel if reads happen first (copy the array, or vectorize with loads before stores) |
| $N \ge 13$ | both | the loop must respect real data flow |

A GCD test says "maybe" ($\gcd(2, 1) = 1$ divides everything). The exact test says when. Checked by enumeration for $N$ up to 59.

Pugh gets **direction and distance vectors** the same way: add a variable $d = j - i$ for each common loop, then project onto the $d$s.

### When a Compiler Really Needs Quantifiers

---

*"Do these two accesses touch the same memory?" is one existential question. "Does this value actually reach that read?" needs a for-all with a there-exists inside.*

```c
for (int i = 0; i < n; i++) {
    t[0] = f(i);     // write W
    g(t[0]);         // read R
}
```

Every read of `t[0]` touches the same location as every earlier write, so a memory-based test reports dependences between all iterations. But the value read is always the one written in the *same* iteration. The cross-iteration dependences are false, and once they are gone `t` can be made private to each iteration.

Pugh and Wonnacott state the check directly. A dependence from write $A$ to read $C$ is **killed** by write $B$ when

$$
\forall\, i, k:\; \big(A(i) \text{ reaches the same cell as } C(k),\; A(i) \prec C(k)\big) \;\Rightarrow\; \exists\, j:\; A(i) \prec B(j) \prec C(k) \,\wedge\, B(j) \text{ writes that cell}
$$

*In words: whenever a write and a later read share a cell, some other write gets in between.* In the example, $W$ in iteration $k$ sits between any earlier write and $R$ in iteration $k$, so all cross-iteration dependences die.

Their point was that "the questions we really should be asking go beyond integer programming and require decision procedures for a larger subclass of Presburger formulas" ([Pugh and Wonnacott](https://drum.lib.umd.edu/items/02b940c2-e57a-4355-898e-06dd8f4db43e)). The implementation projects away $j$, then checks that what's left adds nothing to the premise.

Other places the alternation shows up:

- **Coverage:** does every element read get initialized first?
- **Schedule and translation checks:** does every pair of dependent iterations stay ordered after a transformation? That is one existential query on the negation ([[Translation Validation]]).
- **Set difference:** $S \setminus T$ where $T$ was defined with $\exists$ puts that quantifier under a negation.

### Automata: Reading Numbers Bit by Bit

---

*Adding two numbers needs only a carry, so a finite automaton can check an addition by reading all the numbers in parallel, lowest bit first. Logic then becomes automaton operations.*

Encode integers in two's complement, least significant bit first, and feed one bit from each variable at every step. For an equation $\vec{a} \cdot \vec{x} = c$, the state is just the number still to be matched. Reading bits $\vec{\sigma}$ moves from $c$ to $(c - \vec{a} \cdot \vec{\sigma})/2$, or rejects if that is not whole. For $\vec{a} \cdot \vec{x} \le c$ it rounds down instead. Only finitely many states are reachable ([Habermehl et al., CAV 2024](https://ondrik.github.io/publications/cav24-presburger-automata.pdf)).

| Logic | Automaton operation |
|---|---|
| and, or | intersection, union |
| not | complement (needs a deterministic automaton) |
| $\exists x$ | drop the $x$ track, which makes it nondeterministic |
| satisfiable? | is an accepting run reachable? |

**The strided loop again,** $\exists i.\; k - 2i = 1$. Before projection, the state remembers the previous bit of $i$, because doubling a number shifts its bits by one. After dropping the $i$ track and making the result deterministic, three states are left:

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Start
    Start --> Odd: bit of k is 1
    Start --> Reject: bit of k is 0
    Odd --> Odd: 0 or 1
    Reject --> Reject: 0 or 1
    note right of Odd: accepting
```

*The automaton looks at the lowest bit of $k$ and accepts if it is 1.* The same answer Cooper gave, found without arithmetic on formulas.

The cost sits in repeated determinization. Naively it looks non-elementary, one exponential per quantifier alternation, but the automata that arise have extra structure, and the construction can be done in triply exponential time ([Haase](https://www.cs.ox.ac.uk/people/christoph.haase/home/publication/haa-18/haa-18.pdf)). Klaedtke bounded the size of the *minimal* automaton at triply exponential and showed that is tight, even for nondeterministic automata ([Klaedtke](https://arxiv.org/pdf/cs/0506008)).

### Lazy Elimination in SMT Solvers

---

*Full elimination writes down every candidate. An SMT solver instead asks for a counterexample, eliminates only the case that counterexample falls into, and repeats until nothing is left to refute.*

**Counterexample-guided instantiation (CEGQI).** For $\exists \vec{k}\, \forall \vec{x}.\, F$, find a $\vec{k}$ that survives the instances so far, then look for an $\vec{x}$ that breaks it. The new instance is not the raw number but a *term*: the tightest lower bound in that model, plus the offset that puts $x$ in the right residue class. The authors describe the integer version as lazily enumerating one path of Cooper's algorithm. It is sound and complete for one quantifier alternation ([Reynolds, King, Kuncak](https://infoscience.epfl.ch/record/255788/files/ReynoldsETAL17SolvingQuantified.pdf)). The saving can be large: on their *psyco* benchmarks it used 21.9 instances on average out of more than a million possible.

**Model-based projection (MBP) and QSAT.** Z3's approach for arbitrary alternation treats the formula as a game. One player picks values for the $\exists$ variables, the other for the $\forall$ variables, and when a player is stuck, the solver projects the losing position onto the earlier moves and learns to avoid it. Projection uses the Omega test's rule, with the model choosing the branch. For $t \le a x \wedge b x \le s$ ([Bjørner and Janota](https://people.ciirc.cvut.cz/~janotmik/lpar15.pdf); [Bjørner's 2025 lecture](https://z3prover.github.io/slides/guest-lectures-wien-2025/lecture8-quantifiers.html)):

| Case, decided by the model $M$ | Result |
|---|---|
| The gap is at least $(a-1)(b-1)$ | $bt + (a-1)(b-1) \le as$ (the dark shadow) |
| Otherwise, $b \ge a$ | $a \mid t + d$ and $b(t + d) \le as$, with $d = M(-t) \bmod a$ (one splinter) |
| Otherwise, $a > b$ | $b \mid s - d$ and $bt \le a(s - d)$, with $d = M(s) \bmod b$ (one splinter) |

*In words: instead of a disjunction of the dark shadow and every splinter, take the one disjunct the current model satisfies.* The result is an under-approximation, but there are finitely many, so the game ends.

QSAT solved all 64 integer benchmarks in the paper, none taking more than 0.08 seconds, where the older algorithm timed out on 10.

The stamp problem from [Programming Z3](https://theory.stanford.edu/~nikolaj/programmingz3.html), written here in SMT-LIB (not run in this session):

```lisp
(set-logic LIA)
(declare-const v Int)
(assert (forall ((u Int))
  (=> (>= u v)
      (exists ((x Int) (y Int))
        (and (>= x 0) (>= y 0) (= u (+ (* 5 x) (* 7 y))))))))
(check-sat)
```

Eliminating $x$, $y$ and then $u$ by hand gives $v \ge 24$, because 23 is the largest amount 5 and 7 can't make.

[[SMT Quantifier Instantiation and Triggers]] covers what solvers do when the formula also has uninterpreted functions, where none of this is complete.

### How isl and MLIR Do It

---

*Compiler libraries keep sets as unions of polyhedra with a few hidden "division" variables, and use parametric integer programming in place of Cooper or Omega.*

| | isl | FPL (MLIR's Presburger library) |
|---|---|---|
| A set is | a disjunction of conjunctions "with local variables" | "a vector of basic sets of which the Presburger set is a union" |
| Local variables | existentials, or integer divisions $\lfloor e/d \rfloor$ | the same, stored as floor divisions |
| To remove $\exists$ | find one witness as an explicit piecewise function, by parametric integer programming | the same method (Feautrier's PIP) |
| Emptiness | exact integer check | branch and bound with generalized basis reduction |

Sources: [Verdoolaege 2022](https://www.cs.ox.ac.uk/people/christoph.haase/home/trends-in-arithmetic-theories/pdf/verdoolaege-trends-22.pdf), [FPL paper](https://spcl.inf.ethz.ch/Publications/.pdf/fpl.pdf).

**The trick is to make witnesses explicit.** A negated existential such as $\neg \exists a.\, F(x, a)$ is hard to complement. If isl can compute a function $g$ such that $a = g(x)$ works whenever anything does, the formula becomes $\neg F(x, g(x))$ and the quantifier is gone. In the running example $g(l) = \lceil l/3 \rceil$. The isl manual calls this computing the *divs*: it "defines the existentially quantified variables as integer divisions of the other variables" ([isl 0.28 manual](https://libisl.sourceforge.io/manual.pdf)).

**Real inputs are small.** FPL's authors extracted 1.13 million operations from Polly, PPCG and Pluto runs. 90% of sets had a single piece, 99% of coefficients fit in 9 bits, and no test case needed arbitrary-precision numbers. Exploiting that made FPL 5.4 times faster than isl overall ([FPL paper](https://spcl.inf.ethz.ch/Publications/.pdf/fpl.pdf)).

**MLIR has two levels of precision.** The affine dialect originally had only "a rational emptiness check using Fourier-Motzkin elimination"; FPL added the integer-exact one ([Pitchanathan et al., IMPACT 2022](https://acohen.gitlabpages.inria.fr/impact/impact2022/papers/paper9.pdf)). The affine dependence test still calls the quicker `isEmpty()`, described as variable elimination plus a GCD test ([AffineAnalysis.cpp](https://mlir.llvm.org/doxygen/AffineAnalysis_8cpp_source.html)). That is safe, since it can only report a dependence that isn't there. See [[MLIR]] and [[ML Compilers]].

### How Hard Is It?

---

*The headline numbers are frightening, but they need many alternating quantifiers. Most compiler queries have one block, or two.*

| Formulas | Complexity |
|---|---|
| One $\exists$ block, fixed number of variables | P-complete |
| One $\exists$ block | NP-complete |
| $i > 1$ alternating blocks, fixed number of variables | level $\Sigma^P_{i-1}$ of the polynomial hierarchy |
| $i > 1$ alternating blocks | level $\Sigma^{EXP}_{i-1}$ of the weak exponential hierarchy |
| Unrestricted | complete for alternating doubly exponential time with linearly many alternations (Berman) |

All rows are from [Haase's survey](https://www.cs.ox.ac.uk/people/christoph.haase/home/publication/haa-18/haa-18.pdf). Fürer showed earlier that bounding the alternations saves about one exponential, as is typical for such theories ([abstract](https://pure.psu.edu/en/publications/the-complexity-of-presburger-arithmetic-with-bounded-quantifier-a/)).

**Deciding and eliminating are different costs.** Deciding an existential formula is in NP, yet writing its quantifier-free equivalent can take exponential space. Until recently it was believed to need doubly exponential time per block. Haase et al. found the error in that claim and gave a singly exponential procedure, which they also show is the best possible ([paper](https://arxiv.org/pdf/2405.01183)). The idea is to stop removing variables one at a time. Any solvable system $A\vec{x} \le \vec{b}$ has a solution of the form $D\vec{b} + \vec{d}$, with $D$ and $\vec{d}$ drawn from an exponentially large but fixed list, so the whole block goes in one step.

In the same year, Chistikov, Mansutti and Starchak got elimination down to nondeterministic polynomial time for satisfiability. They treat it as Gaussian elimination with guessed slack values, and divide out common factors after each step so numbers stay small ([ICALP 2024](https://arxiv.org/html/2407.07083v1)).

### Where Decidability Ends

---

*The theory sits close to a cliff. Most natural additions push it over, including the array contents and function calls that verification wants.*

| Add this | Result |
|---|---|
| Multiplication of variables | Undecidable (Church, 1936) |
| "$x$ divides $y$" for two variables, with quantifiers | Undecidable (Robinson, 1949); the purely existential fragment is decidable |
| "$y$ is the largest power of 2 dividing $x$" | Decidable (Büchi arithmetic); with two independent bases, undecidable |
| One unknown unary predicate, only $\forall$ quantifiers | Undecidable |
| Unknown predicates, $\exists^*\forall^*$ prefix, comparisons only against ground terms or non-strict between variables | Decidable by finite instantiation |
| One parameter $t$ that may multiply variables | Decidable, with QE once $\lfloor x / \lvert f(t) \rvert \rfloor$ is added |

Rows one to three: [Haase](https://www.cs.ox.ac.uk/people/christoph.haase/home/publication/haa-18/haa-18.pdf). Row four: [Horbach, Voigt, Weidenbach](https://arxiv.org/abs/1703.01212). Row five: [Voigt](https://arxiv.org/pdf/1705.08792), an arithmetic extension of the class in [[Effectively Propositional Logic and Decidable Fragments]]. Row six: [Mansutti and Starchak](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.MFCS.2025.72).

Row four is the one verifiers run into. A read-only Boolean array indexed by integers *is* a unary predicate, so quantified claims about arrays plus index arithmetic have no complete procedure. That is one reason auto-active verifiers such as Dafny fall back on triggers ([[SMT Quantifier Instantiation and Triggers]]). Nonlinear terms get their own heuristics ([[Nonlinear Arithmetic in SMT Solvers]], planned note).

---

## ***Where It Is Now***

---

*As of December 25, 2026: compilers reach this theory mostly through two libraries, the best solver still leaves nearly a third of the quantified benchmarks unsolved, and the theory has had several new results since 2024.*

**Solvers.** SMT-COMP 2026, quantified linear integer arithmetic, 300 benchmarks, 1,200 seconds each, no wrong answers from anyone ([LIA results](https://smt-comp.github.io/2026/results/lia-single-query)):

| Solver | Solved | Approach |
|---|---|---|
| Z3-alpha2 | 214 (winner) | built on Z3 |
| YicesQS | 202 | generalized CEGQI with model-based projection ([2026 description](https://www.csl.sri.com/users/sgl/Work/Reports/2026-yicesQS.pdf)) |
| Amaya | 200 | automata, with algebraic simplification of states |
| cvc5 | 182 | CEGQI |
| UltimateEliminator+MathSAT | 139 | |

- **Automata are back in contention.** Haase's 2018 survey called the approach "not widely applied in practice". Amaya now won the ranking for satisfiable instances. Its 2024 paper shows where it shines: on 55 Frobenius coin problems (the stamp example, generalized) it timed out on 5, against 51 for Z3 and 54 for cvc5 within 60 seconds. On ordinary SMT-LIB formulas the SMT solvers were usually much faster ([CAV 2024](https://ondrik.github.io/publications/cav24-presburger-automata.pdf)).
- **The approaches fail on different inputs.** cvc5 spent 56 CPU seconds in total on everything it solved, and Amaya 3,643. Portfolios benefit from that kind of difference.

**Compilers.**

- **isl 0.28**, with a manual dated June 27, 2026, is still the reference library ([manual](https://libisl.sourceforge.io/manual.pdf)).
- **MLIR** is still tightening its dependence checks. A July 2026 patch adds a missing write-after-read check to affine loop fusion, by composing the fused schedule with the dependence relation and testing for backward pairs ([PR #212045](https://lists.llvm.org/pipermail/mlir-commits/2026-July/176171.html)). Whether it has merged wasn't confirmed here.

**Theory.**

- **2024:** singly exponential elimination of a block, and the NP procedure, both above.
- **2025:** Akshay et al. studied *Presburger functional synthesis*: given a relation between inputs and outputs, build the function. It takes singly exponential time, and some formulas force exponentially large circuits ([KR 2025](https://proceedings.kr.org/2025/2/kr2025-0002-akshay-et-al.pdf)). That is the witness-function step from isl, studied as a problem of its own, and it bears on [[Program Synthesis]].
- **September 2026:** Jing, Lei, Moreno Maza and Mukherjee published a unified account of the polyhedral elimination methods, with implementations compared ([J. Symbolic Computation](https://www.sciencedirect.com/science/article/abs/pii/S0747717126000702); only the abstract was readable). In their 2025 talk they describe the Omega test as a substantial optimization of Williams' projection, which they show is equivalent to Cooper's ([slides](https://www.csd.uwo.ca/~mmorenom//Publications/ISSAC_2025_talk.pdf)).

**Verified implementations.** Proof assistants all have a version, and most are deliberately incomplete:

| Tool | Method | Complete? |
|---|---|---|
| Isabelle `presburger` | Cooper, with both the lower-bound and upper-bound variants proved in the library ([theory](https://isabelle.in.tum.de/dist/library/HOL/HOL/Presburger.html)) | full theory, quantifiers included |
| Lean `omega` | Omega, "currently without 'dark' and 'grey' shadows" ([docs](https://lean-lang.org/doc/api/Lean/Elab/Tactic/Omega.html)) | no; failures from this are "relatively rare" |
| Rocq `omega` | Omega without the final steps; deprecated since 8.12 in favor of `lia` ([docs](https://docs.rocq-prover.org/v8.13/refman/addendum/omega.html)) | no |
| Dafny development (Sep 2026) | all three shadows, with a proof that the recursion ends, which the authors believe is the first ([Brănici-Faraon, Ciobâcă, Gratie](https://arxiv.org/abs/2609.34882)) | yes, for systems of constraints without quantifiers; not built for speed |

---

## ***Trade-offs & Open Problems***

---

*Each method is best at something the others are bad at. The open questions are mostly about closing the distance between the good theory and the solvers people run.*

| Method | Strong when | Weak when | Gives you |
|---|---|---|---|
| **Cooper** | few variables, any Boolean structure, needs a simple correctness proof | coefficients are large or varied (the lcm explodes) | a formula |
| **Omega test** | conjunctions with unit coefficients, as in subscripts | many disjunctions; coefficients all above 1 | a formula, or yes/no |
| **Parametric integer programming (isl, FPL)** | sets must be reused, subtracted, scheduled | output splits into many pieces | an explicit witness function |
| **Automata** | tricky number theory, deep quantifiers, few variables | many variables; large constants | a canonical automaton, hard to turn back into a formula |
| **CEGQI and QSAT** | large formulas where few cases matter | instances where every residue class matters | yes/no and a model, not a formula by default |

- **Exact or approximate?** A dependence test may say "maybe" and stay correct, just less useful. A verifier may not. That is why compilers can stop at the real shadow and proof tools can't call that a proof of satisfiability.
- **Simplification matters more than elimination.** The answer is often correct and unreadable, or full of redundant pieces. isl's heuristics for merging pieces cut constraint counts by 1.57 times on average in FPL's comparison, and FPL left them out ([FPL paper](https://spcl.inf.ethz.ch/Publications/.pdf/fpl.pdf)). In generated code every extra piece is an extra branch.
- **Machine integers aren't these integers.** All of the above assumes unbounded numbers. When `i + 10` can wrap, the model is wrong unless overflow is ruled out first, which is one place where [[Undefined Behavior and Compiler Semantics|signed-overflow rules]] matter. LLVM's loop interchange was held up on exactly this in its dependence analysis ([[Loop Optimizations]]).
- **Proofs.** QE steps are awkward to certify. In Z3's proof objects, procedures such as QSAT appear as "big opaque steps" ([Programming Z3](https://theory.stanford.edu/~nikolaj/programmingz3.html)). See [[Unsat Cores and Proof Production in SMT]].

**Open questions**

- Can the 2024 block-at-a-time algorithms be made fast in practice? This run found no reports of a solver using them.
- No known lower bound separates Presburger arithmetic with counting quantifiers from the plain theory, though the known procedure is non-elementary ([Haase](https://www.cs.ox.ac.uk/people/christoph.haase/home/publication/haa-18/haa-18.pdf)).
- What is the exact cost of one-parametric Presburger arithmetic, the natural home for a symbolic tile size or array stride? The authors guess triply exponential but leave it open ([Mansutti and Starchak](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.MFCS.2025.72)).

---

## ***Resources***

---

*Start with Haase's survey for the theory and Pugh's paper for the compiler view. The CS156 slides are the quickest way to run Cooper's algorithm by hand.*

**Start here**

- Haase, [A Survival Guide to Presburger Arithmetic](https://www.cs.ox.ac.uk/people/christoph.haase/home/publication/haa-18/haa-18.pdf) (2018): history, three decision methods, complexity table.
- Bradley, [CS156 lecture 7, quantifier elimination](https://theory.stanford.edu/~arbrad/slides/cs156/lec7.pdf): Cooper's method in five steps with worked examples.
- Pugh, [The Omega test](http://www.cs.umd.edu/~pugh/papers/omega.pdf) (Supercomputing 1991): shadows, equality elimination, timings.

**Compilers**

- Pugh and Wonnacott, [Eliminating False Data Dependences using the Omega Test](https://drum.lib.umd.edu/items/02b940c2-e57a-4355-898e-06dd8f4db43e): kills, covers and refinement.
- [The Omega Project](https://www.cs.umd.edu/projects/omega) and its [overview of the test](https://www.cs.umd.edu/projects/omega/sectionstar3_1.html).
- Verdoolaege, [isl slides (2022)](https://www.cs.ox.ac.uk/people/christoph.haase/home/trends-in-arithmetic-theories/pdf/verdoolaege-trends-22.pdf) and the [isl 0.28 manual](https://libisl.sourceforge.io/manual.pdf).
- Pitchanathan et al., [FPL](https://spcl.inf.ethz.ch/Publications/.pdf/fpl.pdf) (OOPSLA 2021) and [Bringing Presburger Arithmetic to MLIR](https://acohen.gitlabpages.inria.fr/impact/impact2022/papers/paper9.pdf) (IMPACT 2022).
- Pop, [Omega data dependence test for GCC](https://gcc.gnu.org/pipermail/gcc-patches/2006-March/192204.html) (2006).

**Solvers**

- Bjørner and Janota, [Playing with Quantified Satisfaction](https://people.ciirc.cvut.cz/~janotmik/lpar15.pdf) (2015), and Bjørner's [2025 lecture on quantifiers](https://z3prover.github.io/slides/guest-lectures-wien-2025/lecture8-quantifiers.html).
- Reynolds, King, Kuncak, [Solving Quantified Linear Arithmetic by Counterexample-Guided Instantiation](https://infoscience.epfl.ch/record/255788/files/ReynoldsETAL17SolvingQuantified.pdf) (2017).
- Habermehl et al., [Algebraic Reasoning Meets Automata in Solving Linear Integer Arithmetic](https://ondrik.github.io/publications/cav24-presburger-automata.pdf) (CAV 2024).
- SMT-COMP 2026, [LIA](https://smt-comp.github.io/2026/results/lia-single-query) and [Arith division](https://smt-comp.github.io/2026/results/arith-single-query) results.

**Theory**

- Fischer and Rabin, [Super-Exponential Complexity of Presburger Arithmetic](https://link.springer.com/doi/10.1007/978-3-7091-9459-1_5) (abstract read).
- Klaedtke, [Bounds on the Automata Size for Presburger Arithmetic](https://arxiv.org/pdf/cs/0506008).
- Haase, Krishna, Madnani, Mishra, Zetzsche, [An Efficient Quantifier Elimination Procedure for Presburger Arithmetic](https://arxiv.org/pdf/2405.01183) (ICALP 2024).
- Chistikov, Mansutti, Starchak, [Integer Linear-Exponential Programming in NP by Quantifier Elimination](https://arxiv.org/html/2407.07083v1) (ICALP 2024).
- Mansutti and Starchak, [One-Parametric Presburger Arithmetic Has Quantifier Elimination](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.MFCS.2025.72) (MFCS 2025).
- Akshay et al., [Presburger Functional Synthesis](https://proceedings.kr.org/2025/2/kr2025-0002-akshay-et-al.pdf) (KR 2025).
- Horbach, Voigt, Weidenbach, [The Universal Fragment of Presburger Arithmetic with Unary Uninterpreted Predicates is Undecidable](https://arxiv.org/abs/1703.01212) (2017).

**Proof assistants**

- Chaieb and Nipkow, [Cooper's procedure for Isabelle](https://isabelle.in.tum.de/~nipkow/pubs/presburger.pdf) (draft).
- Brănici-Faraon, Ciobâcă, Gratie, [Formalizing the Omega Test in Dafny](https://arxiv.org/abs/2609.34882) (2026).

---

## ***Related Notes***

---

*The quantifier-free solver underneath, the loop optimizations on top, and the neighbours that count, instantiate or prove things about the same sets.*

- [[Linear Arithmetic in SMT Solvers]]: the same constraints without quantifiers, solved by simplex, cuts and branching.
- [[Loop Optimizations]]: data dependence and the polyhedral model, the main compiler customers.
- [[Ehrhart Polynomials and Counting Integer Points]]: how many points a Presburger set has, as a formula.
- [[Loop Bound Analysis]] and [[Bounds Check Elimination]]: other questions about iteration ranges and subscripts.
- [[MLIR]], [[ML Compilers]]: where FPL lives and what uses it.
- [[SMT Quantifier Instantiation and Triggers]]: CEGQI in context, and what happens when functions are involved.
- [[Effectively Propositional Logic and Decidable Fragments]]: the other well-known decidable logic with quantifiers.
- [[Unsat Cores and Proof Production in SMT]]: why elimination steps are hard to certify.
- [[Kernel-Checked SMT Proofs in Proof Assistants]] and [[Proof Assistant Kernels]]: how tactics like these are trusted.
- [[Craig Interpolation in Synthesis and Verification]]: a way to avoid quantifier elimination when an approximation will do.
- [[Loop Invariants and Hoare Logic]] and [[Dependent and Refinement Types]]: sources of verification conditions in this theory.
- [[Parameterized Verification and Counter Abstraction]], [[Vector Addition Systems and Coverability]] and [[Petri Net Structural Reductions and Invariants]]: counter systems whose reachable sets are studied with Presburger formulas.
- [[Regular Expression Engines]]: the automaton operations (subset construction, minimization) used by the bit-by-bit method.
- [[Translation Validation]] and [[Program Synthesis]]: checking a transformation, and building the witness function.
- [[Nonlinear Arithmetic in SMT Solvers]] (planned): what solvers do once variables get multiplied.
- [[Proof Complexity for Solver Builders]] (planned): lower bounds on proof length, of which Fischer and Rabin's is an extreme case.
