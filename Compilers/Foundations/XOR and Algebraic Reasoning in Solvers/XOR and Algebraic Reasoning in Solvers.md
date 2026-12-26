---
tags:
  - compilers
  - foundations
  - verification
  - sat
  - algebra
  - decision-procedures
status: complete
sources:
  - https://www.cs.toronto.edu/~meel/Papers/cav20-sgm.pdf
  - https://alcom.ee.ntu.edu.tw/assets/publications/cav12.pdf
  - https://easychair.org/publications/open/j1D
  - https://ir.cwi.nl/pub/93/0093D.pdf
  - https://arxiv.org/pdf/1207.0988
  - https://arxiv.org/pdf/1309.3060
  - https://arxiv.org/html/2311.00733v2
  - https://www.jair.org/index.php/jair/article/view/20298
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.5/LIPIcs.SAT.2026.5.pdf
  - https://arxiv.org/abs/2605.15002
  - https://msoos.github.io/xnf-tests/
  - https://github.com/msoos/cryptominisat/releases
  - https://www.cs.cmu.edu/~bryant/pubdir/sat26.pdf
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.40/LIPIcs.SAT.2026.40.pdf
  - https://cca.informatik.uni-freiburg.de/papers/BiereFazekasFleuryFroleyks-SAT24.pdf
  - https://arxiv.org/pdf/2304.04292
  - https://arxiv.org/html/2406.11414v1
  - https://link.springer.com/article/10.1007/s10009-022-00688-6
  - https://cca.informatik.uni-freiburg.de/papers/KaufmannBiere-CASC20.pdf
  - https://arxiv.org/html/2603.09501
  - https://www.danielakaufmann.at/publication/2026_ijcar/2026_IJCAR.pdf
  - https://arxiv.org/html/2611.37210
  - https://arxiv.org/html/2610.08988
  - https://arxiv.org/abs/2609.23015
  - https://wwwdasmod.cs.uni-kl.de/twiki/pub/DASMOD/Publications/BrickenDreyerITWM07.pdf
  - https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html
  - https://www.mail-archive.com/gcc-patches@gcc.gnu.org/msg354108.html
  - https://archive.fosdem.org/2025/schedule/event/fosdem-2025-5171-crc-detection-and-optimization/
  - https://discourse.llvm.org/t/rfc-new-analysis-for-polynomial-hash-recognition/86268
  - https://www.llvm.org/doxygen/HashRecognize_8cpp_source.html
  - https://llvm.org/doxygen/LoopIdiomRecognize_8cpp_source.html
  - https://github.com/llvm/llvm-project/issues/234272
  - https://github.com/llvm/llvm-project/issues/255193
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Arithmetic with Two Numbers|Arithmetic with Two Numbers]]
    - [[#Gauss-Jordan in One Example|Gauss-Jordan in One Example]]
    - [[#Polynomials: Adding the ANDs|Polynomials: Adding the ANDs]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Finding the XORs Again|Finding the XORs Again]]
    - [[#Gauss-Jordan Inside the Search|Gauss-Jordan Inside the Search]]
    - [[#XORs Inside Clauses|XORs Inside Clauses]]
    - [[#Rewriting a Multiplier to Zero|Rewriting a Multiplier to Zero]]
    - [[#Guess and Prove|Guess and Prove]]
    - [[#Writing It Down as a Proof|Writing It Down as a Proof]]
- [[#Worked Example: Parity Alone, Parity with Counting|Worked Example: Parity Alone, Parity with Counting]]
- [[#Where Compilers Meet It: CRC Loops|Where Compilers Meet It: CRC Loops]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A SAT solver thinks in ORs. An XOR says nothing until all but one of its inputs are known, so long chains of them defeat clause learning. The cure is school algebra: treat the XORs as equations and eliminate variables.*

- **The gap is total.** To show that XORing 30 bits in two different orders gives the same result, the small solver written for this note needs about 12,600 conflicts. With Gaussian elimination it needs none.
- **Three tools, by how much is linear:**
  - *XORs beside clauses:* find the XORs, run Gauss-Jordan elimination during the search. CryptoMiniSat does this.
  - *XORs inside clauses:* let every literal be an XOR, and learn such clauses. Xorcle and Xorricane do this.
  - *Products and carries:* polynomials over the integers. This is how multipliers are verified.
- **Algebra is a specialist.** It wins when the hard part really is linear. Mix in counting and most of the advantage goes. A fast adder with long OR chains blows up the polynomials.
- **Compilers use the idea directly.** GCC and LLVM recognize a bit-by-bit CRC loop, check that it is the right linear map, and replace it with a table or a carry-less multiply. Two LLVM bugs in that step were still open when I looked.
- **As of December 2026** CryptoMiniSat still leads in the widest comparison I found (run by its own author), and Lean can check a 64-bit multiplier from circuit file to theorem.

---

## ***The Problem***

---

*An OR with one true input is done. An XOR is never done early. That small difference decides what a clause-based solver can learn.*

Take $x_1 \oplus x_2 \oplus \dots \oplus x_k = 1$, "an odd number of these are true". As clauses, each one forbids a single wrong combination, so all of them are needed:

| Inputs $k$ | Clauses, direct ($2^{k-1}$) | Clauses, cut into triples ($4(k-2)$) | Helper variables |
|---|---|---|---|
| 3 | 4 | 4 | 0 |
| 10 | 512 | 32 | 7 |
| 20 | 524,288 | 72 | 17 |

Nobody writes the middle column for long XORs. Cutting with helper variables keeps the formula small, but it hides the structure:

- **Unit propagation** ([[CDCL SAT Solving#Clauses, Units and Conflicts|the solver's basic step]]) moves only when all inputs but one are set.
- **Two XORs together** often force a value that neither forces alone. Propagation looks at one clause at a time and misses it.
- **No encoding fixes this in general.** Some systems of XORs have no polynomial-size CNF in which unit propagation finds every forced value ([Gwynne and Kullmann, 2013](https://arxiv.org/pdf/1309.3060)).
- **Learning doesn't help either.** For XORs laid out along a well-connected graph, every resolution proof is exponentially long ([[Proof Complexity for Solver Builders#Three Test Formulas|Tseitin formulas]]).

XORs come from checksums, ciphers, hash functions, the sum bits of adders, and every comparison of two circuits (a *miter* asks "is output 1 XOR output 2 ever true?", see [[Logic Equivalence Checking]]).

---

## ***Foundations***

---

*Work with the numbers 0 and 1, where 1 + 1 = 0. Then XOR is addition, AND is multiplication, and two old methods become available: solving linear equations, and simplifying polynomials.*

### Arithmetic with Two Numbers

---

*This number system is called GF(2). In it, every XOR constraint is a linear equation, and adding two valid equations gives a valid equation.*

Adding equations is the whole trick:

$$
\begin{aligned}
x \oplus y \oplus h &= 0\\
h \oplus z &= 1
\end{aligned}
\qquad\Longrightarrow\qquad x \oplus y \oplus z = 1
$$

*In words: $h$ appears twice, and anything XORed with itself vanishes.* One addition removes one variable. With $m$ equations in $n$ variables, solving the whole system takes about $m^2 n$ bit operations, and a computer does 64 of them at once.

A function made only of XORs, shifts and bit selections is **linear**: $f(a \oplus b) = f(a) \oplus f(b)$. Such a function is fully described by what it does to single bits. Two linear functions of 40 input bits agree everywhere if they agree on the 40 inputs with one bit set. That is 40 tests in place of $2^{40}$. (For affine functions, which also XOR in a constant, test the zero input as well.) The CRC section below uses this.

### Gauss-Jordan in One Example

---

*Elimination is done in two flavors. The full one, Gauss-Jordan, finds every forced value. The half one doesn't.*

$$
\begin{aligned}
x_1 \oplus x_2 \oplus x_3 &= 1\\
x_2 \oplus x_3 &= 0
\end{aligned}
$$

- As clauses these are four of length three and two of length two. There is no unit, so propagation is silent.
- **Gaussian elimination** wants a staircase shape. This already is one, so it stops. It too says nothing.
- **Gauss-Jordan** also clears *above* each step. Add the second row to the first: $x_1 = 1$.

Gauss-Jordan finds all values the system forces, and a contradiction if there is one. Plain Gaussian elimination finds contradictions but can miss forced values ([Han and Jiang, CAV 2012](https://alcom.ee.ntu.edu.tw/assets/publications/cav12.pdf); [Laitinen, Junttila, Niemelä](https://arxiv.org/pdf/1207.0988)).

### Polynomials: Adding the ANDs

---

*Real circuits also contain ANDs, which are products. Then lines become polynomials. The question "does this follow?" becomes "does this polynomial reduce to zero?"*

A gate becomes an equation, and you can choose the numbers to work with:

| Constraint on $k$ inputs | Clauses | Terms over GF(2) | Terms over the integers |
|---|---|---|---|
| AND | $k+1$ | 1 | 1 |
| OR | $k+1$ | $2^k - 1$ | $2^k - 1$ |
| XOR | $2^k$ | $k$ | $2^k - 1$ |

*(For "output = gate of inputs", written without helper variables; the term counts are for the gate function alone.)* **No column is small everywhere.** That one table explains most of this note: clauses choke on XOR, GF(2) polynomials choke on OR, and integer polynomials choke on both unless terms cancel. Integers are still worth it, because only they can say "the output *word* is $\sum 2^i s_i$".

Since every variable is 0 or 1, $x^2 = x$, so no exponents are needed. A polynomial is then just a set of variable sets, and can be stored as a [[Binary Decision Diagrams|decision diagram]]. PolyBoRi is built on that ([paper](https://wwwdasmod.cs.uni-kl.de/twiki/pub/DASMOD/Publications/BrickenDreyerITWM07.pdf)).

A **Gröbner basis** is a set of equations completed so that simplifying gives one unique answer, whichever rule you apply first. With such a set, "follows from the equations" means "simplifies to 0". Computing one can be very expensive. The notes on [[Nonlinear Arithmetic in SMT Solvers#Gröbner Bases and Interval Reasoning|nonlinear arithmetic]] and [[Superposition and Saturation Theorem Proving|superposition]] cover the general method. As a proof system this is *polynomial calculus*, one of the [[Proof Complexity for Solver Builders#The Ladder|rungs above resolution]].

---

## ***How We Got Here***

---

*Two lines of work. One put linear algebra into SAT solvers, driven by code breakers. The other used polynomials to check multipliers, driven by hardware. Since 2023 both have been moving toward each other, and toward proofs.*

```mermaid
timeline
    title From clauses to equations
    1998 : Solve the XORs first, then search
    2010 : CryptoMiniSat, cheaper Gaussian elimination in the search
    2012 : Gauss-Jordan kept up to date like a simplex tableau
    2017 : Multipliers checked column by column
    2020 : BIRD2, XORs detached from the clause database
    2023 : 2-Xornado, XORs inside clauses : AMulet2
    2024 : XORs as a first-class proof step
    2026 : Learning XOR clauses, Xorcle and Xorricane : A 64-bit multiplier as one Lean theorem
```

- **Solve first, search later (1998).** The DIMACS *par32* problems took the solvers of the day days, by the authors' account. Warners and van Maaren took out the XORs, solved them as equations, and branched only on the variables left free. That took at most about four minutes ([paper](https://ir.cwi.nl/pub/93/0093D.pdf)).
- **CryptoMiniSat** was built with attacks on ciphers in mind. Its 2010 version sped up Bivium by up to 29% and Trivium by up to 45%, and slowed Grain by up to 23% ([Soos, 2010](https://easychair.org/publications/open/j1D)). That mixed picture has lasted: elimination costs time at every step and has to earn it back. The same paper switches it off when it doesn't.
- **SimpSat (2012)** kept the matrix in fully reduced form and updated it lazily, so that each step became cheap. It checked the equivalence of two CRC-32 circuits in under 3 seconds, where the other methods ran into the two-hour limit ([Han and Jiang](https://alcom.ee.ntu.edu.tw/assets/publications/cav12.pdf)).
- **Approximate model counting** became a major user. It counts solutions by adding random XORs, each of which cuts the solution set about in half, and asking what is left ([Soos, Gocht, Meel, CAV 2020](https://www.cs.toronto.edu/~meel/Papers/cav20-sgm.pdf)).
- **Multipliers** went another way, because their trouble is carries and not parity alone. There the breakthrough was to subtract the specification from the circuit [[Bit-Vector Solving and Bit-Blasting#Algebra on the Circuit|column by column]].

---

## ***How It Works***

---

*First recover the XORs from the clauses. Then pick how deep to let algebra in: next to the clauses, inside them, or instead of them.*

```mermaid
flowchart TD
    F["Formula or circuit"] --> Q{"What is hard about it?"}
    Q -->|"XORs next to ordinary clauses"| G["Gauss-Jordan<br/>beside CDCL"]
    Q -->|"XORs mixed into every clause"| X["XNF solver<br/>literals are XORs"]
    Q -->|"Products and carries"| P["Integer polynomials<br/>reduce spec to 0"]
    P -->|"fast adder left over"| S["SAT solver,<br/>or guess linear relations"]
```

### Finding the XORs Again

---

*The input is usually plain clauses. The solver has to notice that four of them are really one equation.*

CryptoMiniSat does it in two steps ([CAV 2020](https://www.cs.toronto.edu/~meel/Papers/cav20-sgm.pdf)):

1. **Match.** Take a clause with $k$ literals and look for the other $2^{k-1}-1$ over the same variables. If all are there, or implied by shorter ones, it is an XOR.
2. **Glue.** If two XORs share one variable that is used nowhere else, add them. That undoes the cutting: $x_1 \oplus x_2 \oplus x_3 = 0$ and $x_3 \oplus x_4 \oplus x_5 = 1$ become one XOR over four variables.

The glue variables no longer need to be guessed, and the clauses that made up the XORs can be *detached*, so that propagation doesn't visit them.

**Why it has to be repeated.** [[CDCL SAT Solving#Inprocessing: Simplify, Search, Repeat|Simplification]] works on clauses and would be wrong if some constraints lived elsewhere. So the solver turns the XORs into clauses, simplifies, finds the XORs again, searches, and goes around. The authors call the loop BIRD: blast, in-process, recover, destroy.

**What can go wrong:** detection has a size limit. With CryptoMiniSat's default of 7 variables, formulas built from XORs of 8 or more time out ([Soos's evaluation, September 2026](https://msoos.github.io/xnf-tests/)). A formula that looks hopeless may only need `--maxxorsize` raised.

### Gauss-Jordan Inside the Search

---

*Keep the matrix fully reduced. Each time the search sets a variable, check only the rows that care. A row with one open variable forces it. A row with none left and the wrong parity is a conflict.*

Four ideas make this affordable:

| Idea | Why |
|---|---|
| **Two watches per row** | Like [[CDCL SAT Solving#Two Watched Literals\|watched literals]]: as long as two variables of a row are open, the row can't do anything |
| **One watch is the row's own variable** | In reduced form, each row has one variable that no other row has, as in the [[Linear Arithmetic in SMT Solvers\|simplex tableau]]. If it gets set, another variable takes over, and one round of additions restores the form |
| **Rows as bit strings** | "How many variables of this row are open?" is one AND and one population count per 64 variables |
| **Reasons on demand** | Build the explanation clause only if conflict analysis asks for it |

**The bridge to clause learning is the reason clause.** Suppose the row says $x_1 \oplus x_2 \oplus x_3 \oplus x_4 = 1$, and the search has set $x_1 = 1, x_2 = 1, x_3 = 0$. Then $x_4 = 1$, and the reason is

$$
\neg x_1 \vee \neg x_2 \vee x_3 \vee x_4
$$

*In words: one of the many clauses that make up the XOR, namely the one that fits the current situation.* From here on, [[CDCL SAT Solving#Worked Example: Learning from One Conflict|learning]] works as usual. The matrix finds more, but what is *learned* is still an ordinary clause. That is the limit of this design.

### XORs Inside Clauses

---

*Allow each literal to be an XOR of variables. A formula then says things like "x and y differ, or z is true" in one piece. The solver can branch on such statements and learn them.*

This format is called **XNF** (XOR-OR-AND normal form), and its generalized literals are *linerals*. The basic step cancels two XORs against each other:

$$
(\,x \oplus y = 1 \;\vee\; a\,) \qquad (\,x \oplus y = 0 \;\vee\; b\,) \qquad\Longrightarrow\qquad a \vee b
$$

*In words: $x \oplus y$ can't be both.* An ordinary solver would have to split on $x$ and $y$ first. More generally, from $C \vee f$ and $D \vee g$ follows $C \vee D \vee (f + g)$. This is the proof system [[Proof Complexity for Solver Builders#The Ladder|Res(⊕)]].

What changes in the solver:

| | CDCL with Gauss-Jordan | XNF solver |
|---|---|---|
| **Decision** | $x = 1$ | $x \oplus y \oplus z = 1$ |
| **What is known so far** | A set of values | A system of equations |
| **Is this literal false?** | Look it up | Reduce it by the system |
| **What is learned** | A clause | A clause of XORs |
| **Same clause, another form** | No | Yes, many. Choosing a good one is part of the design |

- **2-Xornado** (2023) handles clauses of at most two linerals with a graph of implications. It doesn't learn. On two-round Ascon-128 it solved everything in preprocessing, under 0.3 seconds on average, where CryptoMiniSat needed over 80,000 decisions. On four rounds CryptoMiniSat had fewer timeouts ([paper](https://arxiv.org/html/2311.00733v2)).
- **Xorricane** ([JAIR, August 2026](https://www.jair.org/index.php/jair/article/view/20298)) and **Xorcle** ([SAT 2026](https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.5/LIPIcs.SAT.2026.5.pdf)) both add conflict-driven learning.
- **The price is propagation.** Watching doesn't carry over well: two open linerals can become equal under the current equations. Xorcle's authors tried watch lists, found that they cost more than they saved, and walk through all clauses each time.

### Rewriting a Multiplier to Zero

---

*Write down what the circuit should compute, as "output minus input times input". Replace each gate's output by the gate's formula, from the outputs back to the inputs. If nothing is left, the circuit is correct.*

For an $n$-bit multiplier the starting polynomial is

$$
\sum_i 2^i s_i \;-\; \Big(\sum_i 2^i a_i\Big)\Big(\sum_i 2^i b_i\Big)
$$

The gates, sorted from inputs to outputs, already form a Gröbner basis, so there is nothing to complete. Only substitution is left. [[Bit-Vector Solving and Bit-Blasting#Algebra on the Circuit|The bit-vector note]] shows how the product terms of one adder cancel. What matters is how large the polynomial gets on the way. Measured for this note, the most terms alive at any time:

| Bits $n$ | Simple final adder: gates | Peak terms | Fast final adder: gates | Peak terms |
|---|---|---|---|---|
| 4 | 64 | 33 | 80 | 44 |
| 8 | 320 | 129 | 387 | 408 |
| 12 | 768 | 289 | 902 | 5,304 |
| 16 | 1,408 | 513 | 1,614 | 82,232 |
| 24 | 3,264 | 1,153 | 3,641 | over 400,000, stopped |
| 32 | 5,888 | 2,049 | not run | |

*The simple version peaks at exactly $2n^2 + 1$ terms in every size run from 3 bits up, and 32 bits take 0.02 seconds in Python. The fast version has 15% more gates at 16 bits and needs 160 times the terms.*

- The only difference is the last stage. A **ripple-carry** adder passes the carry along bit by bit, and each step cancels. A **Kogge-Stone** adder computes all carries at once with a tree of ORs and ANDs. An OR of $k$ things has $2^k-1$ terms, and here they don't cancel until very late.
- **The verdicts were checked.** I swapped one random gate in 60 four-bit multipliers and compared with trying all inputs. The method flagged the 56 faulty ones and passed the 4 in which the swap did no harm.

**AMulet2's answer is a division of labor.** It recognizes the fast adder, puts a ripple-carry adder in its place, checks *that* swap with a SAT solver, and does the rest with algebra ([Kaufmann and Biere](https://link.springer.com/article/10.1007/s10009-022-00688-6)). SAT is good at comparing adders, algebra is good at sums of products.

### Guess and Prove

---

*Recognizing adders by shape is fragile. Another way: run the subcircuit on samples, use linear algebra to guess which linear equations always hold, and have a SAT solver confirm them.*

A full adder adds three bits into a sum and a carry. List its eight rows, one column per signal plus one of all ones:

| 1 | $a$ | $b$ | $c$ | sum $s$ | carry $k$ |
|---|---|---|---|---|---|
| 1 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 1 | 0 | 1 |
| … | | | | | |
| 1 | 1 | 1 | 1 | 1 | 1 |

A linear equation that holds in every row is a combination of columns that adds up to zero. The table has six columns and rank five, so there is exactly one:

$$
2k + s - a - b - c = 0
$$

*In words: the data alone reveals that this block is an adder.* It is linear, although the gates inside aren't. That is the point: with *linear* rules, substitution can't make products grow.

TalisMan2.0 does this for whole final adders. Three refinements matter ([Hofstadler, Kaufmann, Chen, IJCAR 2026](https://arxiv.org/html/2603.09501)):

1. **Sample well.** Uniform random inputs rarely excite a long carry chain. They failed on 24 of 207 multipliers. A SAT-based sampler finds the rare cases.
2. **Repair.** If the SAT solver refutes a guess, its counterexample becomes one more row. That was needed for 36 of 207.
3. **No big numbers.** For 64 bits the coefficients reach about $2^{127}$. Instead, run the whole check modulo several small primes in parallel. By the Chinese remainder theorem, enough primes together are as good as the integers.

It solved all 207 benchmarks within 300 seconds each. Linear rules alone solved 98, ordinary substitution alone 79, so it switches between the two.

### Writing It Down as a Proof

---

*Adding two equations is one step for a person and a long detour for a clause-based proof checker. So either take the detour, or teach the checker to add.*

| Route | How an XOR addition is justified | Notes |
|---|---|---|
| **Detour through BDDs** | An XOR over $k$ variables is a decision diagram with $2k-1$ nodes. Build diagrams, name their nodes with new variables, and log that as clauses | Works with [[Clausal Proof Checking for SAT\|standard checkers]]. Proofs reached 100 GB ([Soos and Bryant](https://arxiv.org/pdf/2304.04292)) |
| **XOR as a proof step (FRAT-XOR, XLRUP)** | A line "XOR 3 is XOR 1 plus XOR 2", and lines for going from clauses to XORs and back | Checker `cake_xlrup` is verified. Proofs about 30 times smaller than the detour on average ([2024](https://arxiv.org/html/2406.11414v1)) |
| **Pseudo-Boolean** | Add two equalities over the integers | See [[Pseudo-Boolean Proof Logging]] |
| **LRUP(⊕)** | Unit propagation with linerals instead of literals | Xorcle's format, checked by a basic checker of its own |
| **PAC, LPAC** | "This polynomial is that one times this plus ..." | For multipliers. Checkers Pacheck and Pastèque |

The second row is worth a number. On 1,202 certified model counts, each with many XORs, the pipeline with native XOR steps got 1,018 fully checked. The BDD detour managed 623, and a solver without XOR reasoning 527 ([same paper](https://arxiv.org/html/2406.11414v1)).

Multiplier proofs are small when written well. For simple multipliers, one form (a single weighted sum of the gate equations) has at most $63n^2 - 93n$ terms ([Kaufmann and Biere, 2020](https://cca.informatik.uni-freiburg.de/papers/KaufmannBiere-CASC20.pdf)).

**The seam between two proofs is the weak spot.** AMulet2 hands out an algebraic proof *and* a SAT proof. Each can be right while nothing ensures that they talk about the same circuit. A [November 2026 paper](https://arxiv.org/html/2611.37210) closes that gap in Lean, see [[#Where It Is Now|below]].

---

## ***Worked Example: Parity Alone, Parity with Counting***

---

*Two experiments with the same solver, with and without Gauss-Jordan. In the first the hard part is linear and the search disappears. In the second it is only half linear, and the gain is modest.*

**1. Same XOR, two orders.** XOR $n$ bits one after another, twice, in two random orders. Claim that the results differ. This is the equivalence check for a rebalanced parity tree.

| Bits $n$ | Plain: conflicts, median (worst of 11) | With Gauss-Jordan |
|---|---|---|
| 10 | 202 (306) | 0 |
| 15 | 1,007 (2,734) | 0 |
| 20 | 2,212 (27,838) | 0 |
| 25 | 9,613 (30,294) | 0 |
| 30 | 12,567 (154,722) | 0 |

At 35 bits the plain solver didn't finish the batch in the time I gave it. For algebra the problem is trivial: add up all the equations, everything cancels, and $0 = 1$ is left.

**2. Which errors does a CRC miss?** A checksum misses an error pattern exactly when the pattern's own checksum is zero. That is a set of XORs. Ask for a nonzero pattern with at most three flipped bits, and there is *counting* as well. For all rows below the answer is "there is none".

| Code | Length in bits | Plain: conflicts | With Gauss-Jordan | Time |
|---|---|---|---|---|
| CRC-8 (0x07) | 40 | 1,839 | 1,547 | 0.06 s → 0.09 s |
| CRC-8 (0x07) | 60 | 8,253 | 6,299 | 0.45 s → 0.67 s |
| CRC-8 (0x07) | 80 | 25,696 | 16,166 | 2.5 s → 2.9 s |
| CRC-16 (0x1021) | 64 | 3,547 | 2,014 | 0.17 s → 0.35 s |
| CRC-16 (0x1021) | 96 | 22,996 | 12,708 | 2.5 s → 6.8 s |

*Fewer conflicts everywhere, and slower everywhere.* The elimination saves up to 45% of the search and costs more than that. My elimination is naive (it starts over at every step), so a real solver would do better on time. The conflict counts are the more telling column: with an "at most three" constraint in play, linear algebra shortens the search and doesn't replace it.

**What was run.** A CDCL solver in about 60 lines of C++, with learning, VSIDS and restarts, plus an optional Gauss-Jordan step that produces reason clauses. Both versions agreed with exhaustive search on 4,000 random mixed formulas. Medians of 11 runs in the first table and 5 in the second, with shuffled names. The polynomial counts further up come from a separate Python script. None of it is output from CryptoMiniSat or AMulet2.

---

## ***Where Compilers Meet It: CRC Loops***

---

*A CRC written bit by bit takes eight rounds per byte. It is a linear function, so a compiler can check what it computes and swap in something faster. Both big open-source compilers now do.*

```c
uint16_t step(uint8_t data, uint16_t crc) {
  crc ^= data << 8;
  for (int i = 0; i < 8; i++)
    crc = (crc & 0x8000) ? (crc << 1) ^ 0x1021 : crc << 1;
  return crc;
}
```

It becomes one table lookup, `(crc << 8) ^ T[(crc >> 8) ^ data]`, or a carry-less multiplication, or a CRC instruction. How each of these works, and which is fastest, is in [[CRC and GF(2) Code Generation]].

| | GCC | LLVM |
|---|---|---|
| **Since** | GCC 15, `-foptimize-crc`, [on at `-O2`](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html) | `HashRecognize`, merged June 2025, [used by default since September 2025](https://discourse.llvm.org/t/rfc-new-analysis-for-polynomial-hash-recognition/86268) |
| **How it is sure** | Runs the loop on *symbolic* bits. Each bit of the state is a constant, an input bit, or an XOR of those. Compares with a reference shift register [after every round](https://www.mail-archive.com/gcc-patches@gcc.gnu.org/msg354108.html) | Matches a strict loop shape: one block, a constant trip count, shifts by one, the right bit tested. Uses [[Abstract Interpretation\|known-bits and range facts]] for the test, and allows [no stray instructions](https://www.llvm.org/doxygen/HashRecognize_8cpp_source.html) |
| **What it emits** | Table, carry-less multiply (on x86 only in the development version, since October 2026) or CRC instruction. The authors report [gains of up to 98%](https://archive.fosdem.org/2025/schedule/event/fosdem-2025-5171-crc-detection-and-optimization/) on AArch64 | Table; the development version also has a [carry-less multiply](https://llvm.org/doxygen/LoopIdiomRecognize_8cpp_source.html) path, used [only when optimizing for size](https://lists.llvm.org/pipermail/all-commits/Week-of-Mon-20260713/316280.html) so far |

GCC's symbolic state, "each bit is an XOR of input bits", is exactly a matrix over GF(2), written out by running the code.

**A bug that algebra would have caught.** In October 2026 a fuzzer found a loop that LLVM took for a CRC although it decides by an unusual bit: the top bit of the CRC's *low* byte ([issue 234272](https://github.com/llvm/llvm-project/issues/234272)). The optimized code ignored the data byte altogether. For data 0xff and CRC 0 the loop returns 11,395 and the optimized version 0.

I rebuilt both functions from the report. Both are linear, so 25 inputs decide the question: zero, and the 24 inputs with a single bit set. **All 24 expose the bug.** For the correct loop above against its table version, all 25 agree, and so do all 16,777,216 inputs, tried one by one.

So for a rewrite of this kind, a complete check costs about as much as one unit test, *provided* that both sides are known to be linear. That has to come from the code (only XOR, shifts, masks by constants, and "XOR a constant if this bit is set"). Testing can't establish it.

**Linear algebra has nothing to say about undefined values.** [Issue 255193](https://github.com/llvm/llvm-project/issues/255193), opened December 22, 2026, is about the same rewrite. If the input is [[Undefined Behavior and Compiler Semantics|poison]], the loop only returns poison, but the table version *loads from a poison address*, which is undefined behavior. The function on bits is right and the program is still wrong. [[Translation Validation]] checks both sides of that. GCC had its own kind of failure in 2026, a replaced loop that never ended: see [[CRC and GF(2) Code Generation#How It Went Wrong|the list of bugs]].

---

## ***Where It Is Now***

---

*As of December 26, 2026. XOR support is still a specialty of one mainstream solver. New solvers that learn XOR clauses are promising prototypes. Multiplier checking has reached end-to-end proofs.*

**Who has what**

| Solver | XOR reasoning |
|---|---|
| **CryptoMiniSat 5.20.0** (December 25) | Gauss-Jordan in the search. A busy year: rebuilt search core and native XOR local search (5.15, September), cheaper matrices (5.17, October). 5.20 fixes a matrix left half-updated after an XOR conflict ([releases](https://github.com/msoos/cryptominisat/releases)) |
| **[CaDiCaL 3.0](https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.40/LIPIcs.SAT.2026.40.pdf), Kissat** | No Gauss-Jordan that I found. They detect small XOR *gates* to find [equal signals](https://cca.informatik.uni-freiburg.de/papers/BiereFazekasFleuryFroleyks-SAT24.pdf), up to 4 inputs in the Kissat paper |
| **CaDiCaL-FX, CaDiCaL-PP** (research versions) | Name XORs with new variables, also from learned clauses. On one Tseitin family CaDiCaL solved 0, FX 5, PP 18 ([Bryant et al.](https://www.cs.cmu.edu/~bryant/pubdir/sat26.pdf)) |
| **Xorcle 0.1, Xorricane** | Learn clauses of XORs. In Xorcle, restarts, clause deletion and simplification aren't fully built yet |

**The widest comparison** covers 1,695 problems in 13 families, with 180 seconds each ([September 13, 2026](https://msoos.github.io/xnf-tests/)). It was run by CryptoMiniSat's author, who also patched bugs in both rivals to run them, so read it with that in mind:

| Family (problems) | CryptoMiniSat, new build | Xorcle | Xorricane |
|---|---|---|---|
| All (1,695) | **1,314** | 919 | 583 |
| Tseitin (75) | **75** | **75** | 17 |
| Lifted pebbling (40) | **40** | **40** | 12 |
| Ascon-128, 2-XNF (400) | **318** | 286 | 91 |
| Bivium (50) | **39** | 23 | 36 |
| Random k-XNF (40) | **40** | 36 | **40** |

The Xorcle paper reports the opposite order on its own selection, with a 60-second limit and other solver versions. Both can be true. My reading: learning XOR clauses is the stronger idea on paper, and over 15 years of engineering still outweigh it on most problems. Xorricane's authors, too, claim an advantage only for formulas rich in XORs.

**Proofs**

- **CryptoMiniSat's proofs are XOR-native by default.** The BDD detour and the older FRAT writer are gone; `cake_xlrup` checks the result ([5.15 and 5.17 notes](https://github.com/msoos/cryptominisat/releases)).
- **One theorem from circuit to result.** Kaufmann and Saccomani combine the algebraic and the SAT certificate in Lean: "the circuit in this file is a correct multiplier". All 192 64-bit designs passed, each checked in under seven minutes. The check runs as compiled code (`native_decide`), so Lean's compiler is trusted for one evaluation; with the kernel alone, 2 bits already ran out of 40 GB ([November 2026](https://arxiv.org/html/2611.37210)). See [[Kernel-Checked SMT Proofs in Proof Assistants]] for what that trade means.

**Two limits found this autumn, both with heavy AI involvement.** Both are recent preprints with a Lean formalization. Treat them as new until others have gone through them.

- *Learning XOR clauses isn't a cure-all.* The binary pigeonhole principle needs exponentially long proofs even in Res(⊕) ([Braun](https://arxiv.org/abs/2609.23015), "substantial AI assistance").
- *Regrouping a product is hard for clauses.* For array and Wallace-tree multipliers, $(ab)c = a(bc)$ needs resolution proofs of size $2^{\Omega((n/\log n)^{1/4})}$ ([Liew](https://arxiv.org/html/2610.08988)). He states that the main ideas and core proof "are due to GPT-5.6-Sol". Whether polynomial calculus does better on the bits is open. On whole words it is easy.

---

## ***Trade-offs & Open Problems***

---

*Pick the method by what is hard about the problem, not by which has the best headline. And expect to need two of them.*

| If the hard part is... | Use | Watch out for |
|---|---|---|
| XORs with some logic around them | CryptoMiniSat | XORs longer than the detection limit; elimination that doesn't pay |
| A purely linear function | Compare on single-bit inputs | Prove linearity from the code first |
| XORs woven into every clause | An XNF solver | Prototypes; compare with CryptoMiniSat anyway |
| A multiplier circuit | AMulet2, TalisMan2.0 | Needs to know which wires are the operands. Integer multipliers only; dividers are future work |
| Counting plus parity | A [[Pseudo-Boolean Proof Logging\|pseudo-Boolean]] solver, or a good encoding | No method here is strong at both |
| Parity along a graph | [[Symmetry Breaking in SAT\|Symmetry breaking]] also works | Only when the loops are visible in the formula |

**Open:**

- **Noise.** If a few of the equations may be wrong, elimination fails, since each addition spreads the errors. That problem (learning parity with noise) is believed to be hard, and cryptographic schemes are built on it. The hardest rows in [solver papers](https://arxiv.org/pdf/2304.04292) are small cases of it.
- **When to switch it on.** After more than 15 years this is still a heuristic. Soos's first version already had an off switch, set by "an educated guess".
- **Propagation for XOR clauses** without walking through all of them.
- **Synthesized circuits.** Once a synthesis tool has mixed multiplier and adder logic, there are no clean blocks to recognize. Guess and prove is the current answer, and proving the guesses is the slow part.
- **A mainstream solver with both.** Extension by definitions, as in CaDiCaL-FX, gets part of the benefit with standard proofs and nearly no overhead. Whether that makes Gauss-Jordan unnecessary in practice hasn't been measured, as far as I found: the paper doesn't compare with CryptoMiniSat.

---

## ***Resources***

---

*Start with the CAV 2020 paper for solvers and the AMulet2 paper for circuits. The LLVM issue is the best short lesson in what can go wrong.*

**XORs in SAT solvers**

- Soos, Gocht, Meel, [Tinted, Detached, and Lazy CNF-XOR Solving](https://www.cs.toronto.edu/~meel/Papers/cav20-sgm.pdf), CAV 2020: the BIRD2 loop.
- Han, Jiang, [When Boolean Satisfiability Meets Gaussian Elimination in a Simplex Way](https://alcom.ee.ntu.edu.tw/assets/publications/cav12.pdf), CAV 2012.
- Soos, [Enhanced Gaussian Elimination in DPLL-based SAT Solvers](https://easychair.org/publications/open/j1D), POS 2010.
- Warners, van Maaren, [A two-phase algorithm for solving a class of hard satisfiability problems](https://ir.cwi.nl/pub/93/0093D.pdf), 1998.
- Laitinen, Junttila, Niemelä, [Extending Clause Learning SAT Solvers with Complete Parity Reasoning](https://arxiv.org/pdf/1207.0988), 2012.
- Gwynne, Kullmann, [On SAT Representations of XOR Constraints](https://arxiv.org/pdf/1309.3060), 2013.
- [CryptoMiniSat releases](https://github.com/msoos/cryptominisat/releases) and the [XNF solver evaluation](https://msoos.github.io/xnf-tests/), 2026.

**XORs inside clauses**

- Beame, Sun, [Extending CDCL to Disjunctions of Parity Equations](https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.5/LIPIcs.SAT.2026.5.pdf), SAT 2026 (extended [arXiv version](https://arxiv.org/abs/2605.15002), November 2026).
- Danner, Kreuzer, [Conflict-Driven SAT Solving using XOR-OR-AND Normal Forms](https://www.jair.org/index.php/jair/article/view/20298), JAIR 2026 (theory part and abstract read; I couldn't get at the result tables).
- Andraschko, Danner, Kreuzer, [SAT Solving Using XOR-OR-AND Normal Forms](https://arxiv.org/html/2311.00733v2): 2-Xornado.

**Polynomials and multipliers**

- Kaufmann, Biere, [Improving AMulet2](https://link.springer.com/article/10.1007/s10009-022-00688-6), STTT 2023, and [Nullstellensatz-Proofs for Multiplier Verification](https://cca.informatik.uni-freiburg.de/papers/KaufmannBiere-CASC20.pdf), CASC 2020.
- Hofstadler, Kaufmann, Chen, [Avoiding Big Integers](https://www.danielakaufmann.at/publication/2026_ijcar/2026_IJCAR.pdf), IJCAR 2026: TalisMan2.0.
- Kaufmann, Saccomani, [Composing SAT and Algebraic Certificates in Lean](https://arxiv.org/html/2611.37210), November 2026.
- Brickenstein, Dreyer, [PolyBoRi](https://wwwdasmod.cs.uni-kl.de/twiki/pub/DASMOD/Publications/BrickenDreyerITWM07.pdf), 2007.

**Proofs and limits**

- Soos, Bryant, [Proof Generation for CDCL Solvers Using Gauss-Jordan Elimination](https://arxiv.org/pdf/2304.04292).
- [Formally Certified Approximate Model Counting](https://arxiv.org/html/2406.11414v1), CAV 2024: FRAT-XOR and `cake_xlrup`.
- Bryant and coauthors, [factoring XORs out of learned clauses](https://www.cs.cmu.edu/~bryant/pubdir/sat26.pdf), SAT 2026.
- Liew, [Associativity of Multiplication Is Hard for Resolution](https://arxiv.org/html/2610.08988), October 2026; Braun, [Bit Pigeonhole in Resolution over Parities](https://arxiv.org/abs/2609.23015), September 2026 (abstract).

**CRC in compilers**

- GCC: [verification patch](https://www.mail-archive.com/gcc-patches@gcc.gnu.org/msg354108.html), [FOSDEM 2025 talk](https://archive.fosdem.org/2025/schedule/event/fosdem-2025-5171-crc-detection-and-optimization/).
- LLVM: [RFC](https://discourse.llvm.org/t/rfc-new-analysis-for-polynomial-hash-recognition/86268), [HashRecognize source](https://www.llvm.org/doxygen/HashRecognize_8cpp_source.html), issues [234272](https://github.com/llvm/llvm-project/issues/234272) and [255193](https://github.com/llvm/llvm-project/issues/255193).

---

## ***Related Notes***

---

*Read CDCL SAT Solving first. Proof Complexity explains why all of this is needed.*

- [[CDCL SAT Solving]]: the search that these methods plug into.
- [[Proof Complexity for Solver Builders]]: why clauses can't do parity, and where Res(⊕) and polynomial calculus stand.
- [[Bit-Vector Solving and Bit-Blasting]]: where multipliers come from, and the one-adder example.
- [[Nonlinear Arithmetic in SMT Solvers]]: Gröbner bases for ordinary numbers.
- [[Linear Arithmetic in SMT Solvers]]: the simplex tableau, the older sibling of the XOR matrix.
- [[Pseudo-Boolean Proof Logging]] and [[Clausal Proof Checking for SAT]]: proof formats.
- [[Symmetry Breaking in SAT]]: another way to finish off parity on graphs.
- [[Binary Decision Diagrams]]: small for parity, and the vehicle for the proof detour.
- [[Logic Equivalence Checking]] and [[Exact Logic Synthesis]]: circuits full of XORs.
- [[Kernel-Checked SMT Proofs in Proof Assistants]]: what `native_decide` means for trust.
- [[Translation Validation]] and [[Compiler Testing and Fuzzing]]: how wrong CRC rewrites are found.
- [[Loop Idiom Recognition]] (planned): CRC loops are one idiom among several.
- [[Majority and XOR Logic Representations]] (planned): circuits with XOR as a basic gate.
- [[Knowledge Compilation and Model Counting]] (planned): the main user of random XORs.
- [[CRC and GF(2) Code Generation]]: tables, folding and bit matrices for the same linear functions, and the full list of compiler bugs around CRC loops.
- [[Bit Permutation Code Generation]]: the linear functions with one source per output bit, and why compilers lose track once XOR mixes two sources.
