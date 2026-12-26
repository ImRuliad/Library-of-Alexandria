---
tags:
  - compilers
  - foundations
  - verification
  - smt
  - linear-arithmetic
  - simplex
  - integer-programming
status: complete
sources:
  - https://link.springer.com/doi/10.1007/11817963_11
  - https://fm.csl.sri.com/SSFT11/lecture2.pdf
  - https://fm.csl.sri.com/simplics/description.pdf
  - https://cs.nyu.edu/media/publications/king_tim.pdf
  - https://www.cs.utexas.edu/users/hunt/FMCAD/FMCAD13/papers/73-Simplex-Sum-SMT.pdf
  - https://theory.stanford.edu/~barrett/pubs/KBT14.pdf
  - https://www.cs.utexas.edu/~isil/cav2009.pdf
  - http://leodemoura.github.io/files/cutsat.pdf
  - https://es-static.fbk.eu/people/griggio/papers/smt10.pdf
  - https://testweb-11.mpi-inf.mpg.de/fileadmin/inf/rg1/Documents/mbromber_weidenb_fastcubetests.pdf
  - https://jahrbib.sulb.uni-saarland.de/bitstream/20.500.11880/28955/1/thesis_bromberger_v20200224.pdf
  - https://core.ac.uk/download/275925334.pdf
  - https://www.cmi.ac.in/~madhavan/courses/theorem-proving-2014/slides/linear-gomory.pdf
  - https://link.springer.com/chapter/10.1007/978-3-031-65627-9_2
  - https://z3prover.github.io/papers/z3internals.html
  - https://z3prover.github.io/slides/avm.html
  - https://z3prover.github.io/slides/guest-lectures-wien-2025/lecture4-arithmetic.html
  - https://theory.stanford.edu/~nikolaj/z3navigate.html
  - https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md
  - https://github.com/cvc5/cvc5/blob/main/NEWS.md
  - https://github.com/cvc5/cvc5/releases/
  - https://cvc5.github.io/docs/cvc5-1.1.2/proofs/proof_rules.html
  - https://ceur-ws.org/Vol-3455/invited1.pdf
  - https://verit.loria.fr/documentation/alethe-spec.pdf
  - https://hanielbarbosa.com/papers/tacas2023.pdf
  - https://ufmg-smite.github.io/carcara/print.html
  - https://link.springer.com/chapter/10.1007/978-3-032-04167-8_20
  - https://link.springer.com/article/10.1007/s10009-021-00641-z
  - https://arxiv.org/pdf/2211.10219
  - https://arxiv.org/html/2609.16706v1
  - https://arxiv.org/pdf/2603.22877v1
  - https://lean-lang.org/doc/reference/latest/The--grind--tactic/Linear-Integer-Arithmetic/
  - https://smt-comp.github.io/2026/results/qf_linearintarith-single-query
  - https://smt-comp.github.io/2026/results/qf_linearrealarith-single-query
  - https://arxiv.org/pdf/1811.01510
  - https://en.wikipedia.org/wiki/Fourier%E2%80%93Motzkin_elimination
created: 2026-12-25
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#LRA, LIA and Difference Logic|LRA, LIA and Difference Logic]]
    - [[#Farkas' Lemma: What "Unsat" Looks Like|Farkas' Lemma: What "Unsat" Looks Like]]
    - [[#What the SAT Core Asks of an Arithmetic Solver|What the SAT Core Asks of an Arithmetic Solver]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#General Form: A Fixed Tableau and Moving Bounds|General Form: A Fixed Tableau and Moving Bounds]]
    - [[#The Check Loop|The Check Loop]]
    - [[#Worked Example: A Bounds Check|Worked Example: A Bounds Check]]
    - [[#Strict Inequalities and Delta-Rationals|Strict Inequalities and Delta-Rationals]]
    - [[#Bound Propagation|Bound Propagation]]
    - [[#From Rationals to Integers|From Rationals to Integers]]
    - [[#Worked Example: When Branching Never Ends|Worked Example: When Branching Never Ends]]
    - [[#Cuts|Cuts]]
    - [[#The Unit Cube Test|The Unit Cube Test]]
    - [[#Arithmetic Lemmas in Proofs|Arithmetic Lemmas in Proofs]]
    - [[#Alternatives to Simplex|Alternatives to Simplex]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Almost every SMT solver decides linear arithmetic with the same design: a simplex tableau that is set up once, bounds that come and go with the SAT search, and conflicts that can be read straight off a tableau row. Rationals are the easy part; integers are layered on top with rounding, cuts and case splits.*

- **The core design** is Dutertre and de Moura's 2006 "general simplex". Every linear term gets a name, the equations between names never change during search, and the [[CDCL SAT Solving|SAT solver]] only asserts and retracts **bounds** on names. Backtracking therefore restores bounds and values without undoing any pivots ([CAV 2006 abstract](https://link.springer.com/doi/10.1007/11817963_11); [Janota and Jakubův 2026, section 2.2](https://arxiv.org/html/2609.16706v1)).
- **Conflicts come with a certificate.** When a row can't be repaired, its coefficients are the **Farkas multipliers**: weights that add the violated bounds up to $0 \le$ (something negative). The same row gives the SAT solver its learned clause and a proof checker its evidence ([[Unsat Cores and Proof Production in SMT]]).
- **Integers are handled in layers**, cheapest first: solve over the rationals, then try to nudge the solution to integers, then divisibility tests, the unit cube test, cuts, and finally branching ([Bjørner and Nachmanson, CAV 2024](https://link.springer.com/chapter/10.1007/978-3-031-65627-9_2)). Rational feasibility is polynomial; integer feasibility is NP-complete ([Bromberger's thesis](https://jahrbib.sulb.uni-saarland.de/bitstream/20.500.11880/28955/1/thesis_bromberger_v20200224.pdf)).
- **Proofs are solid for reals and patchy for integers.** Real-arithmetic lemmas check by adding up inequalities. Integer reasoning needs rounding steps too, and solvers still sometimes print a bare "this follows by integer arithmetic" ([Barbosa et al., 2023](https://ceur-ws.org/Vol-3455/invited1.pdf)).
- **As of December 2026**, Yices2 and OpenSMT solved the same number of real-arithmetic problems (700 of 766) at SMT-COMP 2026, and a new entrant, QiuQi, won integer arithmetic with 1,807 of 1,965 against 1,710 for OpenSMT ([LRA](https://smt-comp.github.io/2026/results/qf_linearrealarith-single-query) and [LIA](https://smt-comp.github.io/2026/results/qf_linearintarith-single-query) results).

---

## ***The Problem***

---

*Array indices, loop counters, sizes and offsets are all linear arithmetic, so nearly every query from a verifier or a refinement type checker contains some. The solver has to decide thousands of slightly different sets of inequalities per query, and explain each failure briefly.*

Take a loop that writes the odd slots of an array:

```c
// requires len >= 2*n
for (int i = 0; i < n; i++)
    a[2*i + 1] = 0;      // is 2*i + 1 < len ?
```

To prove the access safe, a verifier asks whether the *bad* case is possible (integers here are mathematical, with no overflow):

$$
i \ge 0 \;\wedge\; i < n \;\wedge\; 2n \le len \;\wedge\; 2i + 1 \ge len
$$

*In words: is there a loop iteration, allowed by the precondition, whose index falls outside the array? "unsat" means the check can be dropped.* This is the reasoning behind [[Bounds Check Elimination]], [[Dependent and Refinement Types]] and the arithmetic half of [[Loop Invariants and Hoare Logic]].

One such set of inequalities is an ordinary linear program without an objective. What makes the SMT setting different is everything around it:

| A linear-programming solver | An arithmetic solver inside SMT |
|---|---|
| Solves one large problem | Solves a stream of small variations as the SAT solver decides, propagates and backtracks |
| Optimizes an objective | Mostly just needs feasible or infeasible |
| May use floating point with tolerances | Must be exact, because "unsat" is treated as a proof. Z3 uses "infinite precision 'big-num' numeral representations" and accepts being impractical for large optimization ([CAV 2024](https://link.springer.com/chapter/10.1007/978-3-031-65627-9_2)) |
| Reports "infeasible" | Must say *which* inequalities clash, as few as possible, so the SAT solver learns something general |

---

## ***Foundations***

---

*Three things to have in hand: which arithmetic is meant, what a certificate of infeasibility is, and what interface the SAT solver expects.*

### LRA, LIA and Difference Logic

---

*The same syntax, $\sum a_i x_i \le c$, gives problems of very different difficulty depending on whether the variables are rational or integer and how the coefficients are restricted.*

| Fragment | Atoms | Feasibility of a conjunction | Typical method |
|---|---|---|---|
| Difference logic (QF_IDL, QF_RDL) | $x - y \le k$ | Polynomial | Negative-cycle detection in a graph; Bellman-Ford is $O(E \cdot V)$ ([Bjørner, AVM slides](https://z3prover.github.io/slides/avm.html)) |
| UTVPI | $\pm x \pm y \le k$ | | Specialized engines ([Z3 overview](https://theory.stanford.edu/~nikolaj/z3navigate.html)) |
| Linear real arithmetic (QF_LRA) | $\sum a_i x_i \le c$, rational $x_i$ | Polynomial | Simplex |
| Linear integer arithmetic (QF_LIA) | same, integer $x_i$ | NP-complete | Simplex plus rounding, cuts and branching |

The complexity entries for the last two rows are from [Bromberger's thesis](https://jahrbib.sulb.uni-saarland.de/bitstream/20.500.11880/28955/1/thesis_bromberger_v20200224.pdf). "QF" means quantifier-free. With quantifiers, the integer case is [[Presburger Arithmetic and Quantifier Elimination|Presburger arithmetic]]. Multiplying two variables leaves the linear world entirely, and solvers treat it as a separate, later stage ([[Nonlinear Arithmetic in SMT Solvers]]).

### Farkas' Lemma: What "Unsat" Looks Like

---

*A set of linear inequalities over the rationals is infeasible exactly when some weighted sum of them is an obvious contradiction. Finding the weights may be hard work; checking them is a few additions.*

For constraints $a_1 \cdot x \le b_1, \dots, a_m \cdot x \le b_m$ over the rationals:

$$
\text{infeasible} \iff \exists\, \lambda_1, \dots, \lambda_m \ge 0:\quad \sum_i \lambda_i a_i = 0 \;\text{ and }\; \sum_i \lambda_i b_i < 0
$$

*In words: scale each inequality by a non-negative weight and add them up. If the variables cancel and what remains says $0 \le -1$, the inequalities can't all hold; and if they can't all hold, such weights always exist.* A strict inequality in the sum relaxes the last condition to $\le 0$, since $0 < 0$ is already false.

Three consequences run through this note:

- The constraints with $\lambda_i > 0$ are a sufficient explanation of the conflict. The rest can be ignored.
- The weights are a proof. A checker needs exact arithmetic but no search.
- The lemma is about rationals. Over the integers a set can be infeasible with no such weights, for example $1 \le 3x - 3y \le 2$. That gap is why integer proofs need extra steps.

The same lemma turns invariant templates into constraints on unknown coefficients ([[Loop Invariants and Hoare Logic]]) and polyhedral scheduling into a linear program ([[Loop Optimizations]]).

### What the SAT Core Asks of an Arithmetic Solver

---

*In the CDCL(T) architecture a SAT solver picks truth values for atoms, and the arithmetic solver acts as a referee that must be fast to update, fast to undo, and specific in its complaints.*

The SAT solver sees $i < n$ as an opaque Boolean. When it sets some atoms true and others false, the theory solver must:

1. **Assert** one more atom cheaply.
2. **Check** whether the asserted atoms are consistent.
3. **Explain** an inconsistency as a small set of asserted atoms; its negation becomes a learned clause.
4. **Propagate** atoms that are now forced, with a reason for each.
5. **Backtrack** when the SAT solver undoes decisions.

Standard-form simplex ($Ax = b$, $x \ge 0$, rows added and removed as constraints come and go) does badly at two of these. Dutertre and de Moura's own slides list its drawbacks as "Slow backtracking" and "No theory propagation" ([SSFT 2011 lecture](https://fm.csl.sri.com/SSFT11/lecture2.pdf)).

---

## ***How We Got Here***

---

*The breakthrough was a change of data structure, not a new theorem: keep the equations fixed and let only the bounds move. Most work since has gone into integers, where the rational solver is only the first step.*

```mermaid
timeline
    title Linear arithmetic in SMT solvers
    1826 : Fourier's elimination method, rediscovered by Motzkin in 1936
    2005 : Simplics, a simplex-based successor to ICS (Dutertre and de Moura)
    2006 : General simplex for DPLL(T) (CAV)
    2009 : Cuts from Proofs (Dillig, Dillig, Aiken, CAV)
    2010 : MathSAT layers a Diophantine solver, internal and external branching (SMT workshop)
    2011 : Cutting to the Chase, conflict-driven integer search
    2013 : Sum-of-infeasibilities simplex (FMCAD)
    2016 : Unit cube test (IJCAR)
    2018 : SPASS-SATT wins QF_LIA at SMT-COMP
    2022 : Local search for integer arithmetic (CAV)
    2024 : Arithmetic Solving in Z3 (CAV)
    2026 : QiuQi wins QF_LinearIntArith : primo, an agent-written QF_LRA solver
```

**Elimination.** The oldest method is Fourier-Motzkin: to remove $x$, combine every lower bound on $x$ with every upper bound. Fourier proposed it in 1826 and Motzkin rediscovered it in 1936 ([Wikipedia](https://en.wikipedia.org/wiki/Fourier%E2%80%93Motzkin_elimination)). Each step can multiply the number of inequalities, so eliminating $p$ variables naively is double exponential in $p$ ([Jing, Moreno-Maza, Talaashrafi](https://arxiv.org/pdf/1811.01510)). It survives as a preprocessing step and in small-problem tactics.

**Simplex, awkwardly.** Simplics (2005), SRI's successor to the ICS solver, already had an incremental tableau, explanations without redundant constraints and a Chaff-style SAT solver ([system description](https://fm.csl.sri.com/simplics/description.pdf)).

**Simplex, rearranged (2006).** "A Fast Linear-Arithmetic Solver for DPLL(T)" moved to the general form described below. Its abstract claims fast backtracking, preprocessing that shrinks the problem, efficient theory propagation and a simple treatment of strict inequalities, and performance on par with solvers specialized for difference logic ([CAV 2006](https://link.springer.com/doi/10.1007/11817963_11)). Twenty years later a new solver still describes its theory solver as "anchored in a simplex variant introduced by Dutertre and de Moura" ([Janota and Jakubův](https://arxiv.org/html/2609.16706v1)).

**Integers (2009 to 2018).** Dillig, Dillig and Aiken derived cuts from proofs that the tight equations have no integer solution. Griggio put a Diophantine-equation solver between simplex and branching in MathSAT; the full stack solved 1,281 of 1,312 benchmarks against 1,122 with the equation solver and internal branching switched off ([SMT 2010](https://es-static.fbk.eu/people/griggio/papers/smt10.pdf)). Bromberger and Weidenbach added a cheap test for problems with plenty of integer points, and transformations that make branch and bound terminate; their SPASS-SATT came first in QF_LIA in 2018 ([CADE-27 system description](https://core.ac.uk/download/275925334.pdf)).

---

## ***How It Works***

---

*First the rational solver: its data structure, its main loop, a full worked example, strict bounds and propagation. Then the integer layers. Then how all of it is justified in a proof, and what competes with it.*

The two worked examples were run with a small simplex written in Python for this note (exact fractions, smallest-index pivoting). They are not output from an SMT solver.

### General Form: A Fixed Tableau and Moving Bounds

---

*Name every linear term once, before search starts. After that the solver only ever sees two kinds of fact: equations that never change, and bounds that come and go.*

For each distinct linear term in the formula, introduce an extra variable $s$ and the equation $s = \sum a_i x_i$. Every atom becomes a bound on one variable:

$$
i < n \;\rightsquigarrow\; s_1 = i - n,\;\; s_1 \le -1 \text{ (integers)}
$$

*In words: the definition of $s_1$ goes into the tableau for good; whether the bound $s_1 \le -1$ is active depends on what the SAT solver currently believes.* As the authors' slides put it, "Only bounds (e.g., s1 ≤ 2) are asserted during the search" ([SSFT 2011](https://fm.csl.sri.com/SSFT11/lecture2.pdf)).

The solver's state has three parts:

| Part | What it holds | Undone on backtrack? |
|---|---|---|
| **Tableau** | One row per **basic** variable, written as a combination of the **non-basic** ones | No |
| **Bounds** | Current lower and upper bound of each variable, each with the atom that caused it | Yes |
| **Assignment** $\beta$ | An exact value per variable that satisfies every row | Values restored; no pivoting |

Between checks two invariants hold: $\beta$ satisfies all the equations, and every non-basic variable is within its bounds. Only basic variables can be out of range. ([King's thesis](https://cs.nyu.edu/media/publications/king_tim.pdf) lists these among five invariants.)

Backtracking is cheap because loosening bounds can't invalidate a good assignment. The tableau may look different from how it did earlier in the search, but it is an equivalent way to write the same equations. That is why "no further pivoting is needed, values just need to be restored from the stack" ([Janota and Jakubův](https://arxiv.org/html/2609.16706v1)). SPASS-SATT recomputes an assignment instead of loading a backup, and reports that this helps on one hard benchmark family ([CADE-27](https://core.ac.uk/download/275925334.pdf)).

### The Check Loop

---

*Find a basic variable that is out of range, swap it with a non-basic variable that has room to move, and repeat. If nothing in the row has room, that row is the conflict.*

```text
check():
  loop:
    pick a basic variable x_i outside its bounds        # none? -> SAT over the rationals
    let row: x_i = sum of a_ij * x_j  (x_j non-basic)
    if x_i is too small:
      look for x_j that can push it up:
        a_ij > 0 and x_j below its upper bound, or
        a_ij < 0 and x_j above its lower bound
    (mirror image if x_i is too large)
    if no such x_j: return CONFLICT built from this row
    pivot(x_i, x_j)        # x_j becomes basic, x_i non-basic
    set x_i to the bound it violated, update the basic variables
```

*In plain English: the solver never optimizes anything. It repairs one violated bound at a time and lets the equations carry the change through.* Because it starts from an out-of-range point and restores feasibility, it is usually called a **dual simplex** variant.

**The conflict.** Suppose $x_i$ is below its lower bound $l_i$ and no variable in the row can help. Then every $x_j$ with $a_{ij} > 0$ is at its upper bound and every one with $a_{ij} < 0$ is at its lower bound. The row already has its largest possible value, and that is still less than $l_i$. So

$$
\{\, x_i \ge l_i \,\} \cup \{\, x_j \le u_j : a_{ij} > 0 \,\} \cup \{\, x_j \ge l_j : a_{ij} < 0 \,\}
$$

is infeasible, with Farkas weights $1$ for $x_i$ and $|a_{ij}|$ for each $x_j$. *In words: the tableau row is the certificate, already computed.* King, Barrett and Dutertre note that such single-row explanations are minimal ([FMCAD 2013](https://www.cs.utexas.edu/users/hunt/FMCAD/FMCAD13/papers/73-Simplex-Sum-SMT.pdf)). Minimal here means that no listed bound can be dropped, not that it is the smallest conflict around ([[Minimal Unsatisfiable Subsets and Correction Sets]]).

**Which variable to pick.** Always choosing the smallest-numbered candidate (**Bland's rule**) guarantees termination but tends to be slow. Solvers start with a heuristic, such as choosing a short column or keeping rows sparse, and fall back to Bland's rule after a number of pivots. The **sum-of-infeasibilities** variant instead minimizes the total amount by which bounds are violated, which gives it a global measure of progress; in CVC4 it solved 636 benchmarks against 629, though with extra options enabled the gap on SMT-LIB narrowed to 627 against 625 ([FMCAD 2013](https://www.cs.utexas.edu/users/hunt/FMCAD/FMCAD13/papers/73-Simplex-Sum-SMT.pdf)).

**What dominates the cost.** Exact numbers and row density. Pivoting can fill in a sparse tableau ([Z3 internals](https://z3prover.github.io/papers/z3internals.html)). SPASS-SATT multiplies out denominators so rows hold integers, which "roughly halves the cost of most tableau operations" ([CADE-27](https://core.ac.uk/download/275925334.pdf)); primo keeps small values in machine integers and only falls back to big numbers when needed ([Janota and Jakubův](https://arxiv.org/html/2609.16706v1)).

### Worked Example: A Bounds Check

---

*The array query from the start of the note, solved in two pivots. The final row hands over the proof: twice the loop guard plus the precondition contradicts the out-of-bounds claim.*

Name the terms and turn the atoms into bounds, using $i < n \Rightarrow i - n \le -1$ for integers:

$$
s_1 = i - n, \qquad s_2 = 2n - len, \qquad s_3 = 2i - len
$$

| Atom | Bound | Tag |
|---|---|---|
| $i \ge 0$ | $i \ge 0$ | $a_0$ |
| $i < n$ | $s_1 \le -1$ | $a_1$ |
| $2n \le len$ | $s_2 \le 0$ | $a_2$ |
| $2i + 1 \ge len$ | $s_3 \ge -1$ | $a_3$ |

Everything starts at 0, with $s_1, s_2, s_3$ basic. Assert the bounds in order and check after each:

| Assert | Violated? | Action | $i$ | $n$ | $len$ | $s_1$ | $s_2$ | $s_3$ |
|---|---|---|---|---|---|---|---|---|
| $a_0$ | no | none | 0 | 0 | 0 | 0 | 0 | 0 |
| $a_1$ | $s_1 = 0 > -1$ | pivot $s_1 \leftrightarrow n$ | 0 | 1 | 0 | -1 | 2 | 0 |
| $a_2$ | $s_2 = 2 > 0$ | pivot $s_2 \leftrightarrow len$ | 0 | 1 | 2 | -1 | 0 | -2 |
| $a_3$ | $s_3 = -2 < -1$ | stuck: conflict | | | | | | |

After the two pivots the tableau reads:

$$
n = i - s_1, \qquad len = 2i - 2s_1 - s_2, \qquad s_3 = 2 s_1 + s_2
$$

$s_3$ has to go up, but $s_1$ and $s_2$ both have positive coefficients and both sit at their upper bounds. So the row for $s_3$ is a conflict with weights $2, 1, 1$:

$$
\begin{aligned}
2 \times (i - n &\le -1) \\
1 \times (2n - len &\le 0) \\
1 \times (len - 2i &\le 1) \\
\hline
0 &\le -1
\end{aligned}
$$

*In words: add the loop guard twice, the precondition once and the out-of-bounds claim once, and everything cancels except $0 \le -1$.* The SAT solver learns $\neg a_1 \vee \neg a_2 \vee \neg a_3$. The fact $i \ge 0$ was asserted but never used, so it is not in the clause, and an unsat core built from this lemma would leave it out too.

### Strict Inequalities and Delta-Rationals

---

*Simplex wants closed bounds. For reals, "less than $b$" becomes "at most $b$ minus an unspecified tiny amount", and the tiny amount is carried along as a second number.*

Each value and bound is a pair $(c, k)$ meaning $c + k\delta$, where $\delta$ stands for a positive number smaller than anything that matters. Pairs add component by component and compare lexicographically:

$$
x < b \;\rightsquigarrow\; x \le b - \delta, \qquad (c_1, k_1) < (c_2, k_2) \iff c_1 < c_2 \;\vee\; (c_1 = c_2 \wedge k_1 < k_2)
$$

*In words: compare the ordinary parts first, and use the $\delta$ parts only to break ties.* So $4 < 4 + \delta < 5 - \delta < 5$ ([King's thesis](https://cs.nyu.edu/media/publications/king_tim.pdf)). During search $\delta$ has no value: "We do not compute a δ, we treat it symbolically" ([SSFT 2011](https://fm.csl.sri.com/SSFT11/lecture2.pdf)). A concrete $\delta$, small enough to keep every bound satisfied, is chosen only when a model is printed.

**Reals and integers can disagree.** Declare the same three variables as reals and $a_1$ becomes $s_1 \le -\delta$ instead of $s_1 \le -1$. Rerunning the example gives *sat*, with $i = 0$, $n = \delta$, $len = 2\delta$. Picking $\delta = \tfrac12$ gives $i = 0$, $n = \tfrac12$, $len = 1$, which does satisfy all four constraints. The proof of the bounds check depended on rounding $i < n$ to $i \le n - 1$. An encoding that uses reals for speed can lose exactly this.

### Bound Propagation

---

*If a row limits what a variable can be, atoms about that variable may already be decided. Telling the SAT solver early avoids whole branches of search, but looking for such facts everywhere costs more than it saves.*

- **Same variable.** $x \ge 3$ implies $x \ge 2$. These become cheap binary clauses that the SAT solver handles by itself ([AVM slides](https://z3prover.github.io/slides/avm.html)).
- **Across a row.** From $u = x + 2y$ with $x \ge 0$ and $y > 1$, conclude $u > 2$ ([SSFT 2011](https://fm.csl.sri.com/SSFT11/lecture2.pdf)). This is interval arithmetic on one row, the same calculation as interval analysis in [[Abstract Interpretation]]. The explanation is the set of bounds that were used.
- **Equalities.** If two variables are forced to be equal, other theories such as uninterpreted functions want to know. Z3 looks for cheap row patterns that imply equality and switches this off for pure arithmetic logics ([CAV 2024](https://link.springer.com/chapter/10.1007/978-3-031-65627-9_2)).

Solvers cap the effort. Primo skips long rows and limits how far one propagation can trigger others ([Janota and Jakubův](https://arxiv.org/html/2609.16706v1)). SPASS-SATT measured the gain on QF_LIA as "relatively minor": 24 more instances from bound refinement and 10 from propagation inside branching. Letting the theory solver suggest which truth value to try first was worth far more, 129 instances ([CADE-27](https://core.ac.uk/download/275925334.pdf)).

### From Rationals to Integers

---

*If the rational relaxation is unsat, so is the integer problem, and that settles many queries. Otherwise the solver has a fractional point and a list of increasingly expensive ways to deal with it.*

```mermaid
flowchart TD
    A[Rational simplex] -->|infeasible| U[unsat, Farkas certificate]
    A -->|feasible| B{All integer variables integral?}
    B -->|yes| S[sat]
    B -->|no| C[Patch: shift non-basic values]
    C -->|works| S
    C -->|fails| D[GCD and Diophantine tests]
    D -->|no integer solution| U2[unsat, needs divisibility reasoning]
    D -->|inconclusive| E[Unit cube test]
    E -->|cube fits| S
    E -->|inconclusive| F[Add a cut, or branch on a variable]
    F --> A
```

The diagram simplifies: solvers interleave these steps and differ on the order. Roughly what each does in Z3 ([CAV 2024](https://link.springer.com/chapter/10.1007/978-3-031-65627-9_2); [Vienna lecture 2025](https://z3prover.github.io/slides/guest-lectures-wien-2025/lecture4-arithmetic.html)):

| Step | Idea | Can answer |
|---|---|---|
| **Patching** | Move a non-basic variable slightly so that a dependent basic variable becomes an integer, without breaking bounds | sat |
| **GCD test** | In a row with integer coefficients, the gcd of the coefficients must divide the constant left by the fixed variables | unsat |
| **Diophantine solving** | Solve the tight equations over the integers by substitution, in the style of Pugh's [[Presburger Arithmetic and Quantifier Elimination#The Omega Test: Real and Dark Shadows\|Omega test]]; tighten bounds with the result | unsat, tighter bounds |
| **Unit cube test** | Look for a region big enough that rounding is safe | sat |
| **Cuts** | Add an inequality that removes the fractional point but no integer point | nothing directly |
| **Branching** | Split on $x \le \lfloor v \rfloor \,\vee\, x \ge \lfloor v \rfloor + 1$ | nothing directly |

Branching can stay inside the arithmetic solver or go to the SAT solver as a new clause, called **splitting on demand**. MathSAT does a bounded amount internally, then hands over ([Griggio 2010](https://es-static.fbk.eu/people/griggio/papers/smt10.pdf)). Going through the SAT solver costs new atoms but lets it learn from the split.

### Worked Example: When Branching Never Ends

---

*Two inequalities, two unbounded variables, no integer solution, and branch and bound runs forever. A one-line divisibility argument settles it.*

$$
1 \;\le\; 3x - 3y \;\le\; 2, \qquad x, y \in \mathbb{Z}
$$

$3x - 3y$ is a multiple of 3, and there is none between 1 and 2, so this is unsat. Over the rationals it is an infinite diagonal strip. Simplex starts at $x = \tfrac13, y = 0$. Following one side of the splits:

| Depth | Simplex returns $(x, y)$ | Split on |
|---|---|---|
| 0 | $(\tfrac13, 0)$ | $x \le 0$ or $x \ge 1$ |
| 1 | $(1, \tfrac13)$, taking $x \ge 1$ | $y \le 0$ or $y \ge 1$ |
| 2 | $(\tfrac43, 1)$, taking $y \ge 1$ | $x \le 1$ or $x \ge 2$ |
| 3 | $(2, \tfrac43)$, taking $x \ge 2$ | $y \le 1$ or $y \ge 2$ |
| 4 | $(\tfrac73, 2)$, taking $y \ge 2$ | and so on, up the strip |

Each split moves the point along the strip without ever closing it. In the Python run, limits of 10, 50 and 200 levels visited 39, 199 and 799 nodes and were cut off every time.

The divisibility view closes it immediately. Divide by 3 and round both bounds inward: $\lceil \tfrac13 \rceil \le x - y \le \lfloor \tfrac23 \rfloor$, so $1 \le x - y \le 0$, a contradiction.

Branch and bound "only guarantees termination on bounded problems" ([CADE-27](https://core.ac.uk/download/275925334.pdf)). Bromberger's **Double-Bounded reduction**, combined with Christ and Hoenicke's **Mixed-Echelon-Hermite** transformation, turns any problem into an equisatisfiable bounded one in polynomial time, so branching becomes complete ([thesis](https://jahrbib.sulb.uni-saarland.de/bitstream/20.500.11880/28955/1/thesis_bromberger_v20200224.pdf)). In SPASS-SATT this solved 169 more QF_LIA instances ([CADE-27](https://core.ac.uk/download/275925334.pdf)).

### Cuts

---

*A cut is an inequality that every integer solution satisfies and the current fractional point violates. The simplest comes from dividing and rounding; the two main families are read off a tableau row or off a proof that the tight equations have no integer solution.*

**Divide and round.** From $2x + 2y \le 3$ over the integers, divide by 2 and round down: $x + y \le 1$. This is the step used in the example above, and the one that proof formats call tightening or strengthening.

**Gomory cuts.** Take a row $x_i = \sum_j a_{ij} x_j$ where $x_i$ must be an integer but has the fractional value $\beta(x_i)$, and every $x_j$ in the row sits at a bound. Let $f = \beta(x_i) - \lfloor \beta(x_i) \rfloor$, let $J$ be the variables at their lower bound and $K$ those at their upper bound. Then every integer solution satisfies

$$
\sum_{\substack{j \in J \\ a_{ij} > 0}} \frac{a_{ij}}{1-f}(x_j - l_j)
- \sum_{\substack{j \in J \\ a_{ij} < 0}} \frac{a_{ij}}{f}(x_j - l_j)
+ \sum_{\substack{j \in K \\ a_{ij} > 0}} \frac{a_{ij}}{f}(u_j - x_j)
- \sum_{\substack{j \in K \\ a_{ij} < 0}} \frac{a_{ij}}{1-f}(u_j - x_j) \;\ge\; 1
$$

*In words: to reach an integer, $x_i$ must rise by at least $1 - f$ or fall by at least $f$, and that takes some movement away from the current bounds. The left side measures the movement, and it is 0 at the current point, so the point is cut off.* The derivation follows the general one in [Kroening and Strichman's slides](https://www.cmi.ac.in/~madhavan/courses/theorem-proving-2014/slides/linear-gomory.pdf), which credit Dutertre and de Moura; the formula was also checked by brute force on 11,561 random rows for this note.

*Small case:* $x = \tfrac12 s - y$ with $s \ge 3$ and $y \ge 0$, both at their bounds, gives $x = \tfrac32$ and $f = \tfrac12$. The cut is $(s - 3) + 2y \ge 1$. Since $s = 2x + 2y$, that is $x + 2y \ge 2$, which excludes $(\tfrac32, 0)$ and no integer point with $2x + 2y \ge 3$, $y \ge 0$.

Gomory cuts tend to produce large coefficients, which are slow in exact arithmetic. Z3 ranks candidate rows and first tries cuts with large coefficients in a temporary scope ([CAV 2024](https://link.springer.com/chapter/10.1007/978-3-031-65627-9_2)).

**Cuts from proofs.** Dillig, Dillig and Aiken look at the constraints that are tight at the current vertex, treat them as equations, and use the **Hermite normal form** to ask whether they have an integer solution. If not, they get a single equation with no integer solutions, and branch around that plane instead of around one variable ([CAV 2009](https://www.cs.utexas.edu/~isil/cav2009.pdf)). Ordinary branching adds only planes parallel to the axes, which is why it crawls along diagonal strips. On randomly generated systems with 25 variables their solver averaged 3.45 seconds against 347 for the closest competitor, Yices. In MathSAT, using these cuts more eagerly solved 9 more of the CAV 2009 benchmarks but hurt overall ([Griggio 2010](https://es-static.fbk.eu/people/griggio/papers/smt10.pdf)), a reminder that gains on hard synthetic systems don't always carry over to verification queries.

**Borrowing from optimization solvers.** King, Barrett and Tinelli ran the floating-point MIP solver GLPK, then replayed its proof tree exactly in CVC4. A cut is kept only if it can be re-derived exactly, and if the replay fails the answer is unknown, because floating point "means that they will occasionally return incorrect results" ([FMCAD 2014](https://theory.stanford.edu/~barrett/pubs/KBT14.pdf)).

### The Unit Cube Test

---

*Rounding a rational solution usually breaks some constraint. If the solution sits in the middle of a cube of side 1 that lies entirely inside the feasible region, rounding is always safe.*

For constraints $a_i \cdot x \le b_i$, shrink every bound by the furthest that rounding could move that row, then solve again over the rationals:

$$
a_i \cdot z \;\le\; b_i - \tfrac12 \lVert a_i \rVert_1 \quad \text{for all } i
$$

*In words: rounding moves each variable by at most one half, so it changes $a_i \cdot x$ by at most half the sum of the absolute coefficients. Leave that much room and rounding $z$ to the nearest integers can't break anything* ([Bromberger and Weidenbach, IJCAR 2016](https://testweb-11.mpi-inf.mpg.de/fileadmin/inf/rg1/Documents/mbromber_weidenb_fastcubetests.pdf)).

*Small case:* $-1 \le 2x - 3y \le 4$. Half of $|2| + |{-3}|$ is $2.5$, so the shrunken system is $1.5 \le 2x - 3y \le 1.5$. The point $z = (\tfrac34, 0)$ solves it, and it rounds to $(1, 0)$, where $2x - 3y = 2$ is within the original bounds.

The test costs one more polynomial-time rational check. It can only say sat or "don't know". It always succeeds when the region is infinitely wide in every direction, which is where branching wanders. On such benchmark families the authors' solver ran about 25 times faster with the test than without. Z3 uses a refined version: $x - y \le k$ needs no shrinking at all, because rounding both variables the same way preserves it ([Z3 internals](https://z3prover.github.io/papers/z3internals.html)).

### Arithmetic Lemmas in Proofs

---

*A real-arithmetic conflict is a clause plus its Farkas weights, and checking it is addition. Integer lemmas also need rounding steps, and that is where proofs become coarse.*

The bounds-check conflict as an Alethe step, written by hand for this note:

```smt2
(step t1 (cl (not (< i n))
             (not (<= (* 2 n) len))
             (not (>= (+ (* 2 i) 1) len)))
      :rule la_generic :args (2 1 1))
```

The checker takes the negation of each literal, moves everything to one side, **strengthens** the bound if all variables are integers ($n - i > 0$ becomes $n - i \ge 1$), multiplies by the given weights and adds. The variables must cancel and leave a false statement about constants ([Alethe specification](https://verit.loria.fr/documentation/alethe-spec.pdf)). Here that gives $0 \ge 1$.

How the pieces are represented:

| Reasoning | Certificate | In practice |
|---|---|---|
| Rational conflict or propagation | Farkas weights | Alethe `la_generic`; cvc5's scale-and-sum macro over upper bounds, which takes the multipliers as arguments ([cvc5 rules](https://cvc5.github.io/docs/cvc5-1.1.2/proofs/proof_rules.html)); `farkas` hints in Z3 logs ([release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md)) |
| Rounding a bound | The unrounded bound plus "this term is an integer" | cvc5 `INT_TIGHT_UB` and `INT_TIGHT_LB`; the strengthening step inside `la_generic` |
| Branch on $x \le k \vee x \ge k+1$ | Valid for any integer $x$ | An ordinary clause, itself provable with `la_generic` |
| Cut | A derivation: weighted sum, then rounding | Decomposed into the steps above, or left coarse |
| Whole integer lemma, no detail | None | Alethe `lia_generic`; checking it "can be NP-hard" ([specification](https://verit.loria.fr/documentation/alethe-spec.pdf)) |

Simplex can be instrumented to report the weights "with minimal overhead". Leaving them out moves the cost to the checker: when Z3 proofs were replayed in Isabelle without coefficients, "most of the time is spent searching for the coefficients" ([Barbosa et al., 2023](https://ceur-ws.org/Vol-3455/invited1.pdf)).

Carcara treats `lia_generic` as a **hole**: it doesn't check the step, but can ask an external solver for a detailed proof and splice that in ([Carcara docs](https://ufmg-smite.github.io/carcara/print.html)). In its TACAS 2023 evaluation, 13 of 261 affected proofs timed out during this elaboration and 82 of the other 248 still contained `lia_generic` steps afterwards ([paper](https://hanielbarbosa.com/papers/tacas2023.pdf)).

These lemmas are the arithmetic counterpart of the clause steps in [[Clausal Proof Checking for SAT]], and replaying them inside a proof assistant is covered in [[Kernel-Checked SMT Proofs in Proof Assistants]].

**A second use: interpolants.** Add up only the inequalities from one half of a contradiction, using the same weights, and the result is a single inequality over the shared variables that separates the two halves: a **Farkas interpolant**. Model checkers use these as candidate invariants. Splitting the sum into several shared-variable parts gives stronger, "decomposed" interpolants that can avoid some divergence ([Blicha et al., STTT 2021](https://link.springer.com/article/10.1007/s10009-021-00641-z)). See [[Craig Interpolation in Synthesis and Verification]].

### Alternatives to Simplex

---

*Three other ideas have found a place: search over integer values directly and learn cuts from failures, walk through assignments by local search, and use specialized graph algorithms when the constraints allow it.*

- **Conflict-driven integer search.** *Cutting to the Chase* (cutsat) assigns integer variables one at a time, as CDCL does with Booleans, and turns each conflict into a new implied inequality. The delicate part is keeping learned inequalities strong when coefficients aren't $\pm 1$. In the 2011 evaluation it beat the SMT solvers on real-world MIP and pseudo-Boolean sets, while commercial MIP solvers "outperform all the smt solvers and cutsat by a big margin" ([Jovanović and de Moura](http://leodemoura.github.io/files/cutsat.pdf)). Its descendant is the integer solver in Lean's `grind` tactic ([Lean reference](https://lean-lang.org/doc/reference/latest/The--grind--tactic/Linear-Integer-Arithmetic/)).
- **Local search.** Start from any assignment and repeatedly apply a **critical move**: change one variable to the threshold value that makes a falsified literal true. It can't prove unsat, but it complements simplex. Z3 followed by local search solved 8,161 of 8,512 satisfiable integer instances against 8,002 for Z3 alone, within the same total time limit ([Cai, Li, Zhang](https://arxiv.org/pdf/2211.10219)).
- **Graph algorithms** for difference logic, where a conflict is a negative cycle.
- **Case splits on inequalities themselves**, as in [[Neural Network Verification]], where Reluplex extended simplex with ReLU constraints.

---

## ***Where It Is Now***

---

*As of December 25, 2026: real arithmetic is close to saturated at the top, integer arithmetic had a clear new winner this year, and the active fronts are proofs, agent-written solvers and hardware beyond the CPU.*

**SMT-COMP 2026, single query, 1,200 seconds:**

| Solver | Real arithmetic, solved of 766 (QF_LRA, QF_RDL) | Integer arithmetic, solved of 1,965 (QF_LIA, QF_IDL, QF_LIRA) |
|---|---|---|
| QiuQi | not listed | **1,807** |
| OpenSMT | 700 | 1,710 |
| Yices2 | **700** (winner) | 1,701 |
| cvc5 | 691 | 1,701 |
| Z3-alpha2 | not listed | 1,680 |
| SMTInterpol | 593 | 1,494 |

Sequential scores of selected competing solvers from the [real](https://smt-comp.github.io/2026/results/qf_linearrealarith-single-query) and [integer](https://smt-comp.github.io/2026/results/qf_linearintarith-single-query) result pages. Yices2 won both 24-second categories. I found no public description of how QiuQi works.

- **An agent-written solver reached the front on QF_LRA.** *Primo* is about 35,000 lines of C++, written by LLM agents under human supervision, with a Dutertre-de Moura simplex at its core and CaDiCaL as the SAT solver. After automatic parameter tuning it solved 504 of the 519 QF_LRA problems selected for SMT-COMP 2026, against 502 for OpenSMT and 495 for Yices2 in the authors' own runs. The authors caution that the tuning gains are "largely a short-cutoff phenomenon", that 62 of the 77 extra instances at 30 seconds come from one benchmark family, and that the agents needed "considerable human supervision". It has no integers yet, and the paper describes no proof output ([Janota and Jakubův](https://arxiv.org/html/2609.16706v1)).
- **Z3** replaced its older arithmetic engine step by step. Version 4.8.0 brought in Lev Nachmanson's solver with Hermite-normal-form cuts for selected logics, and 4.15.0 "integrates diophantine equation solving with stronger cuts". On the proof side, 5.3.0 added "Lean reconstruction for QF_LRA and QF_UF", and 5.3.1 records "arithmetic conflict and propagation coefficients for exact replay" ([release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md)). Both date from October 2026, and both cover reals, not integers.
- **cvc5** 1.3.2 (December 2025) updated the linear solver and its Diophantine-equation part. Version 1.4.0 (September 2026) stopped fully normalizing arithmetic equalities in the rewriter, and the 1.5.0 prerelease adds an extension for LIA* constraints ([NEWS](https://github.com/cvc5/cvc5/blob/main/NEWS.md); [releases](https://github.com/cvc5/cvc5/releases/)).
- **Proof assistants run these algorithms natively.** Lean's `grind` includes a cutsat-style solver that is complete for linear integer arithmetic; `+qlia` accepts rational solutions, which is "likely to be faster, but it is incomplete" ([Lean reference](https://lean-lang.org/doc/reference/latest/The--grind--tactic/Linear-Integer-Arithmetic/)). Coltellacci and Merz extended Carcara so that integer proofs can be rebuilt in Lambdapi, and report that it "does not yet scale well in arithmetic-heavy cases" ([FroCoS 2025](https://link.springer.com/chapter/10.1007/978-3-032-04167-8_20)).
- **GPUs, for satisfiable real problems.** FourierSMT (March 2026) smooths the formula and optimizes it by gradient descent. It reports speedups of up to 8 times on scheduling and placement benchmarks, but it runs on GPUs against CPU solvers and can never answer unsat ([Cen, Ebler, Fong](https://arxiv.org/pdf/2603.22877v1)).

---

## ***Trade-offs & Open Problems***

---

*The rational core is mature. What remains hard is integers: choosing between cuts and branches, staying complete, and leaving a proof behind.*

- **Cut or branch?** Cuts can close a gap that branching never would, but they fill the tableau with dense rows and big numbers. No rule is best across benchmark families, so solvers mix fixed schedules, limits and tuning.
- **Exactness costs speed.** Floating-point engines are far faster and sometimes wrong. Exact replay works when it works: GLPK's satisfiable answers were easier to verify than its unsatisfiable ones ([FMCAD 2014](https://theory.stanford.edu/~barrett/pubs/KBT14.pdf)).
- **Completeness is optional in practice.** Transformations that make integer solving terminate exist, but many solvers still rely on heuristics that can loop on unbounded problems.
- **Small conflicts versus fast conflicts.** A single row gives a minimal explanation, but another row might give a much shorter one. Checking all rows for a conflict, not only the violated one, made CVC4 46% faster on QF_LRA ([FMCAD 2013](https://www.cs.utexas.edu/users/hunt/FMCAD/FMCAD13/papers/73-Simplex-Sum-SMT.pdf)).
- **Integer proofs.** In 2023 veriT often gave no justification for integer steps, and cvc5 sometimes didn't either ([Barbosa et al.](https://ceur-ws.org/Vol-3455/invited1.pdf)). Z3's 2026 Lean reconstruction covers reals only.
- **Benchmarks shape solvers.** One family supplied most of primo's tuning gain. The 2026 results also depend on where the line is drawn: Yices2 won the combined real-arithmetic division, while the primo authors describe OpenSMT as the winner on QF_LRA alone.
- **Machine integers are not mathematical integers.** Everything here assumes no overflow. Compilers that care about wraparound use [[Bit-Vector Solving and Bit-Blasting|bit-vectors]] instead, as most [[Translation Validation]] tools do, and pay for it by losing this machinery.

---

## ***Resources***

---

*Start with the SSFT slides for the design and the Z3 paper for a modern integer pipeline. The 2006 paper is the one everybody cites.*

**Start here**

- Dutertre and de Moura, [SSFT 2011 lecture slides](https://fm.csl.sri.com/SSFT11/lecture2.pdf): the general form, infinitesimals and propagation, from the original authors.
- Bjørner and Nachmanson, [Arithmetic Solving in Z3](https://link.springer.com/chapter/10.1007/978-3-031-65627-9_2), CAV 2024; slides from [Vienna 2025](https://z3prover.github.io/slides/guest-lectures-wien-2025/lecture4-arithmetic.html) and the [Alpine Verification Meeting](https://z3prover.github.io/slides/avm.html).
- [Z3 Internals](https://z3prover.github.io/papers/z3internals.html) and [Navigating the Universe of Z3 Theory Solvers](https://theory.stanford.edu/~nikolaj/z3navigate.html).

**Rational arithmetic**

- Dutertre and de Moura, [A Fast Linear-Arithmetic Solver for DPLL(T)](https://link.springer.com/doi/10.1007/11817963_11), CAV 2006 (only the abstract was readable for this note), and [Simplics](https://fm.csl.sri.com/simplics/description.pdf), 2005.
- King, [Effective Algorithms for the Satisfiability of Quantifier-Free Formulas Over Linear Real and Integer Arithmetic](https://cs.nyu.edu/media/publications/king_tim.pdf), PhD thesis, 2014.
- King, Barrett, Dutertre, [Simplex with Sum of Infeasibilities for SMT](https://www.cs.utexas.edu/users/hunt/FMCAD/FMCAD13/papers/73-Simplex-Sum-SMT.pdf), FMCAD 2013.
- Janota and Jakubův, [Vibe-Coded and Tuned: A State-of-the-Art SMT Solver for QF-LRA](https://arxiv.org/html/2609.16706v1), 2026.
- Cen, Ebler, Fong, [Continuous Optimization for Satisfiability Modulo Theories on Linear Real Arithmetic](https://arxiv.org/pdf/2603.22877v1), 2026.
- Fourier-Motzkin: [overview](https://en.wikipedia.org/wiki/Fourier%E2%80%93Motzkin_elimination) and [complexity](https://arxiv.org/pdf/1811.01510).

**Integer arithmetic**

- Dillig, Dillig, Aiken, [Cuts from Proofs](https://www.cs.utexas.edu/~isil/cav2009.pdf), CAV 2009.
- Griggio, [A Practical Approach to SMT(LA(Z))](https://es-static.fbk.eu/people/griggio/papers/smt10.pdf), SMT 2010.
- Jovanović and de Moura, [Cutting to the Chase](http://leodemoura.github.io/files/cutsat.pdf), 2011.
- King, Barrett, Tinelli, [Leveraging Linear and Mixed Integer Programming for SMT](https://theory.stanford.edu/~barrett/pubs/KBT14.pdf), FMCAD 2014.
- Bromberger and Weidenbach, [Fast Cube Tests for LIA Constraint Solving](https://testweb-11.mpi-inf.mpg.de/fileadmin/inf/rg1/Documents/mbromber_weidenb_fastcubetests.pdf), IJCAR 2016; Bromberger's [thesis](https://jahrbib.sulb.uni-saarland.de/bitstream/20.500.11880/28955/1/thesis_bromberger_v20200224.pdf); [SPASS-SATT](https://core.ac.uk/download/275925334.pdf), CADE-27.
- Kroening and Strichman, [Gomory cuts slides](https://www.cmi.ac.in/~madhavan/courses/theorem-proving-2014/slides/linear-gomory.pdf).
- Cai, Li, Zhang, [Local Search For Satisfiability Modulo Integer Arithmetic Theories](https://arxiv.org/pdf/2211.10219).

**Proofs and interpolants**

- Barbosa et al., [Challenges in SMT Proof Production and Checking for Arithmetic Reasoning](https://ceur-ws.org/Vol-3455/invited1.pdf), 2023.
- [Alethe specification](https://verit.loria.fr/documentation/alethe-spec.pdf), [cvc5 proof rules](https://cvc5.github.io/docs/cvc5-1.1.2/proofs/proof_rules.html), [Carcara docs](https://ufmg-smite.github.io/carcara/print.html) and [paper](https://hanielbarbosa.com/papers/tacas2023.pdf).
- Coltellacci and Merz, [Checking Linear Integer Arithmetic Proofs in Lambdapi](https://link.springer.com/chapter/10.1007/978-3-032-04167-8_20), FroCoS 2025.
- Blicha et al., [Using linear algebra in decomposition of Farkas interpolants](https://link.springer.com/article/10.1007/s10009-021-00641-z), STTT 2021.

**Current state**

- SMT-COMP 2026: [QF_LinearRealArith](https://smt-comp.github.io/2026/results/qf_linearrealarith-single-query), [QF_LinearIntArith](https://smt-comp.github.io/2026/results/qf_linearintarith-single-query).
- [Z3 release notes](https://github.com/Z3Prover/z3/blob/master/RELEASE_NOTES.md), [cvc5 NEWS](https://github.com/cvc5/cvc5/blob/main/NEWS.md), [Lean `grind` integer arithmetic](https://lean-lang.org/doc/reference/latest/The--grind--tactic/Linear-Integer-Arithmetic/).

---

## ***Related Notes***

---

*Where arithmetic queries come from, what happens to their answers, and the neighbouring decision procedures.*

- [[CDCL SAT Solving]]: the search loop that asserts the bounds, and the interface a theory solver plugs into.
- [[Superposition and Saturation Theorem Proving]]: provers strong on quantifiers and equality that borrow or rebuild this arithmetic.
- [[Bit-Vector Solving and Bit-Blasting]]: how solvers handle integers that overflow.
- [[Unsat Cores and Proof Production in SMT]]: how arithmetic lemmas fit into a full SMT refutation.
- [[Clausal Proof Checking for SAT]]: the Boolean half of the same proofs.
- [[Kernel-Checked SMT Proofs in Proof Assistants]]: replaying Farkas steps in Isabelle and Lean.
- [[Hammers and Premise Selection]]: proof assistants that send goals to these solvers with facts picked from a library.
- [[SMT Quantifier Instantiation and Triggers]]: the other main theory-side engine, for quantified formulas.
- [[Effectively Propositional Logic and Decidable Fragments]]: what stays decidable once quantifiers enter.
- [[Nonlinear Arithmetic in SMT Solvers]]: what happens when two variables are multiplied, and how the lemmas come back to simplex.
- [[Presburger Arithmetic and Quantifier Elimination]]: integer arithmetic with quantifiers, Cooper's algorithm and the Omega test.
- [[Pseudo-Boolean Proof Logging]]: cutting planes over 0/1 variables as a proof system.
- [[Craig Interpolation in Synthesis and Verification]]: Farkas interpolants in context.
- [[Minimal Unsatisfiable Subsets and Correction Sets]]: what "minimal" means for a conflict.
- [[Loop Invariants and Hoare Logic]], [[Bounds Check Elimination]] and [[Dependent and Refinement Types]]: where the queries come from.
- [[Abstract Interpretation]]: intervals and polyhedra, the approximate counterpart of bound propagation.
- [[Loop Optimizations]] and [[Ehrhart Polynomials and Counting Integer Points]]: other compiler uses of linear inequalities over integers.
- [[Neural Network Verification]]: simplex with ReLU case splits.
- [[Proof Stability in Auto-Active Verifiers]]: why small changes to such queries can change the outcome.
- [[Translation Validation]]: the bit-vector side of the same questions.
- [[Floating-Point Decision Procedures]]: interval solvers for floats that call exact simplex to find joint conflicts.
- [[Proof Complexity for Solver Builders]]: why a counting argument stays short in arithmetic and explodes in clauses.
- [[XOR and Algebraic Reasoning in Solvers]]: the same tableau idea over 0 and 1, where addition is XOR.
