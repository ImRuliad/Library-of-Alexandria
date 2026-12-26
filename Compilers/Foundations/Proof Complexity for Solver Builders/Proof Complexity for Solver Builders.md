---
tags:
  - compilers
  - foundations
  - verification
  - sat
  - proof-complexity
  - decision-procedures
status: complete
sources:
  - https://www.csc.kth.se/~jakobn/research/ProofComplexityChapter.pdf
  - https://people.cs.umass.edu/~immerman/pub/NordstromComplexityColumn7_1_2015.pdf
  - https://www.cs.columbia.edu/~toni/Courses/ProofComplexity2025/ScribeNotes/l1-scribe.pdf
  - https://www.cs.columbia.edu/~toni/Courses/ProofComplexity2025/ScribeNotes/l6-scribe.pdf
  - https://cs.columbia.edu/~toni/Courses/ProofComplexity2025/ScribeNotes/l7-scribe.pdf
  - https://mathweb.ucsd.edu/~sbuss/ResearchWeb/Banff2014/talkslides.pdf
  - https://www.csc.kth.se/~miksa/papers/LongProofs_SAT.pdf
  - https://arxiv.org/pdf/1904.02991
  - https://arxiv.org/pdf/2004.08037
  - https://www.arxiv.org/pdf/2402.10351
  - https://arxiv.org/pdf/2006.04124
  - https://arxiv.org/pdf/2102.05019
  - https://arxiv.org/abs/1703.02469v1
  - https://www.csc.kth.se/~jakobn/project-proofcplx/docs/ProofSystemsPBsolving_SAT.pdf
  - https://www.ijcai.org/proceedings/2019/237
  - https://marcvinyals.gitlab.io/research/papers/HardExamplesVsids.pdf
  - https://link.springer.com/chapter/10.1007/978-3-319-96142-2_18
  - https://arxiv.org/pdf/1705.04302
  - https://ar5iv.labs.arxiv.org/html/2207.11284
  - https://pmc.ncbi.nlm.nih.gov/articles/PMC7089731/
  - https://www.cs.cmu.edu/~bryant/pubdir/tocl23.pdf
  - https://arxiv.org/html/2406.14190v5
  - https://arxiv.org/html/2610.08988
  - https://arxiv.org/abs/2609.23015
  - https://arxiv.org/html/2603.26286
  - https://arxiv.org/pdf/2603.16156
  - https://arxiv.org/abs/2605.15002
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.5/LIPIcs.SAT.2026.5.pdf
  - https://www.cs.cmu.edu/~bryant/pubdir/sat26.pdf
  - https://ilariobonacina.github.io/publications/2026-BBKL-sat.pdf
  - https://arxiv.org/html/2612.06123
created: 2026-12-25
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#A Solver Is a Proof System Plus a Search|A Solver Is a Proof System Plus a Search]]
    - [[#Comparing Two Systems|Comparing Two Systems]]
    - [[#Three Test Formulas|Three Test Formulas]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Ladder|The Ladder]]
    - [[#Worked Example: One Principle, Four Proofs|Worked Example: One Principle, Four Proofs]]
    - [[#Why Short Proofs Are Narrow|Why Short Proofs Are Narrow]]
    - [[#Having a Stronger Rule Is Not Using It|Having a Stronger Rule Is Not Using It]]
    - [[#Finding Proofs Is Hard Too|Finding Proofs Is Hard Too]]
    - [[#Theories Are Proof Systems|Theories Are Proof Systems]]
    - [[#Multipliers: Swapping Is Easy, Regrouping Is Not|Multipliers: Swapping Is Easy, Regrouping Is Not]]
- [[#What to Do With a Stuck Query|What to Do With a Stuck Query]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*When a solver says "unsatisfiable", its run contains a proof. Proof complexity asks how short such a proof can be in a given style of reasoning. If every proof is huge, no amount of tuning will make that solver fast on that formula.*

- **Each solver family speaks one proof language.** [[CDCL SAT Solving|CDCL]] speaks resolution, pseudo-Boolean solvers speak (part of) cutting planes, and solvers that invent new variables speak extended resolution.
- **Three kinds of formula tell the languages apart.** Counting (pigeonhole) and parity (Tseitin) are hopeless in resolution. Cutting planes can count. Linear algebra handles parity. Cliques and colors defeat both resolution and cutting planes.
- **A short proof existing is not the same as finding it.** Given the definitions that make pigeonhole easy, the small solver written for this note ignored them: 21,016 conflicts with them, 21,096 without. Finding near-shortest resolution or cutting-planes proofs is NP-hard in general.
- **For compilers,** the useful split is in multiplication. Proofs that $a \cdot b = b \cdot a$ are polynomial in resolution, but hard to find. For $(a \cdot b) \cdot c = a \cdot (b \cdot c)$ an October 2026 preprint shows there are no polynomial ones. That is a reason to regroup products *before* [[Bit-Vector Solving and Bit-Blasting|bit-blasting]].
- **The use of all this** is diagnosis: it says when to stop tuning and change the encoding, the rewriting or the solver.

---

## ***The Problem***

---

*A query that doesn't finish looks the same whether it is one restart away from an answer or can't be answered this way before the sun burns out. Running time alone can't tell these apart. A lower bound on proof length can.*

Suppose an equivalence check in a [[Translation Validation|translation validator]] times out. There are three explanations, and each calls for something different:

| What is wrong | What helps |
|---|---|
| A short proof exists, the search missed it | Other heuristics, seeds, restarts, encodings |
| No short proof exists *in this solver's language* | A different language: other solver, new variables, rewriting first |
| No short proof is known in any language | Change the question: abstract, split, bound the width |

Engineers usually try the first row for all three. The theory can say that you are in the second.

It is a one-sided tool. A lower bound says "never fast". An upper bound says only "a short proof is out there somewhere". And the bounds are asymptotic: they describe growth, not whether 32 bits will finish tonight.

---

## ***Foundations***

---

*A proof system is a file format with a fast checker. The size of the shortest valid file is a floor under the running time of every solver that could write that file.*

### A Solver Is a Proof System Plus a Search

---

*Split a solver into the steps it is allowed to take and the way it picks them. The first part decides what is possible, the second what happens.*

A **propositional proof system** is a polynomial-time checker $V(x, p)$. A formula $x$ is unsatisfiable exactly when some $p$ makes $V$ accept ([Columbia notes, lecture 1](https://www.cs.columbia.edu/~toni/Courses/ProofComplexity2025/ScribeNotes/l1-scribe.pdf)). [[Clausal Proof Checking for SAT|DRAT]] with its checker is one. [[Pseudo-Boolean Proof Logging|VeriPB]] is another.

$$
\text{time}(\text{solver}, F) \;\ge\; \min \{\, |p| \;:\; V(F, p) = \text{accept} \,\}
$$

*In words: a solver that writes its proof as it goes can't finish faster than it takes to write the shortest one.*

So there are always two gaps:

- **From the shortest proof to small:** a property of the language. This is what lower bounds are about.
- **From the proof found to the shortest:** a property of the search. This is what heuristics are about.

Could one system have short proofs for everything? Cook and Reckhow showed that this holds exactly if NP = coNP, which hardly anyone expects. In practice every system should have its hard formulas. For the strongest ones nobody can name them.

### Comparing Two Systems

---

*System P simulates Q if every Q-proof can be turned into a P-proof that is at most polynomially longer. The arrows in the ladder below mean exactly that.*

- **P simulates Q:** whatever is short in Q is short in P. Cutting planes simulates resolution.
- **Equivalent:** each simulates the other. DRAT and extended resolution are, see [[Clausal Proof Checking for SAT]].
- **Separated:** some family of formulas is short in P and exponential in Q. Pigeonhole separates cutting planes from resolution.

"Polynomially" is generous. A proof that grows like $n^6$ counts as short here, and can still be out of reach.

### Three Test Formulas

---

*Each of these is obvious to a person for one reason: you can count, you can add up parities, or you know that a clique needs that many colors. Take away the reason and only case analysis is left.*

| Formula | Claims that | Why it is false | Skill it tests |
|---|---|---|---|
| **Pigeonhole**, PHP | $n+1$ pigeons fit in $n$ holes, one each | $n+1 > n$ | Counting |
| **Tseitin** | Edges of a graph can be marked so that every node has a prescribed parity, and the prescribed parities add up to an odd number | Every edge is counted twice, so the total must be even | Arithmetic mod 2 |
| **Clique-coclique** | A graph has a clique of $m$ nodes and a coloring with $m-1$ colors | Each clique node needs its own color | Combining a guess about one object with a guess about another |

The smallest Tseitin formula is a triangle with odd parity at each corner. The edges are $x, y, z$:

$$
x \oplus y = 1 \qquad y \oplus z = 1 \qquad x \oplus z = 1
$$

*In words: each pair differs. Add all three equations: every variable cancels, and $0 = 1$ is left.* On a triangle, trying cases is as good. On a graph with many links everywhere (an *expander*) it is exponentially worse.

These shapes turn up in real queries. "At most $k$ of these registers are live" is counting. CRCs, checksums, ciphers and adder sum bits are parity.

---

## ***How We Got Here***

---

*The field began as an approach to P versus NP. It became useful to engineers once people noticed that SAT solvers were writing resolution proofs, and that known hard formulas were also the ones that timed out.*

```mermaid
timeline
    title Proof length, from logic to solvers
    1976 : Cook, short pigeonhole proofs with new variables
    1979 : Cook and Reckhow define proof systems
    1985 : Haken, pigeonhole is exponential in resolution
    1987 : Urquhart, Tseitin formulas too : Cutting planes can count
    1997 : Pudlák, clique-coclique defeats cutting planes
    2001 : Short proofs are narrow (Ben-Sasson, Wigderson)
    2011 : CDCL matches resolution, with ideal guesses
    2018 : Proof complexity of SMT solvers (CAV)
    2020 : Finding resolution proofs is NP-hard (JACM) : Tseitin turns out manageable for cutting planes
    2026 : Multiplier associativity is hard for resolution : First exponential bound for unrestricted Res(⊕)
```

- **Haken's result (1985)** was the first proof that a natural formula has no short resolution proof ([Mikša and Nordström](https://www.csc.kth.se/~miksa/papers/LongProofs_SAT.pdf)). It came eleven years before clause learning.
- **CDCL = resolution (2011).** Pipatsrisawat and Darwiche showed that CDCL can reproduce any resolution proof with polynomial overhead. The guesses are chosen "non-constructively", by someone who already knows the proof, and nothing is ever deleted ([Buss and Nordström](https://www.csc.kth.se/~jakobn/research/ProofComplexityChapter.pdf)).
- **A conjecture that fell (2020).** For years Tseitin formulas were expected to be exponentially hard for cutting planes. In 2015 Nordström still called it "plausible" ([survey](https://people.cs.umass.edu/~immerman/pub/NordstromComplexityColumn7_1_2015.pdf)). Dadush and Tiwari then found proofs of length $2^{\Delta}(n\Delta)^{O(\log n)}$, where $\Delta$ is the largest number of edges at a node ([arXiv](https://arxiv.org/pdf/2006.04124)). That is only a little more than polynomial. A reminder that "no short proof known" and "no short proof exists" are different statements.

---

## ***How It Works***

---

*First the ladder of languages, then one principle proved in four of them. Then the parts that matter most in practice: narrow proofs, rules that go unused, and why no solver can always find the short proof.*

### The Ladder

---

*Higher rungs have shorter proofs and are harder to search. Most solvers live on the lowest useful rung, and visit the next one with a special trick.*

```mermaid
flowchart BT
    T["Tree-like resolution<br/>backtracking without learning"] --> R["Resolution<br/>CDCL"]
    R --> CP["Cutting planes<br/>pseudo-Boolean solvers"]
    R --> PC["Polynomial calculus<br/>Gröbner bases"]
    R --> X["Res(⊕)<br/>CDCL with XORs"]
    CP --> F["Frege<br/>textbook logic"]
    PC --> EF
    X --> F
    F --> EF["Extended resolution = extended Frege<br/>DRAT, PR, SR, BDD-based proofs"]
    EF --> G["G1<br/>VeriPB with dominance"]
```

*An arrow means "can be simulated by". Systems without an arrow between them, like cutting planes and Res(⊕), are not ordered here.*

| System | A line is | Pigeonhole | Tseitin on expanders | Clique-coclique |
|---|---|---|---|---|
| Resolution | A clause | Exponential | Exponential | Exponential |
| Polynomial calculus | A polynomial that must be 0 | Exponential | Short, working mod 2 | |
| Res(⊕) | An OR of parity equations | Short for the bijective version, exponential for the binary one | Short | |
| Cutting planes | A linear inequality | Short | Slightly more than polynomial | Exponential |
| Frege | Any formula | Short | Short | No bound known |
| Extended resolution | A clause, may name new variables | Short | Short | No bound known |

*Sources: [2015 survey](https://people.cs.umass.edu/~immerman/pub/NordstromComplexityColumn7_1_2015.pdf), [Buss's slides](https://mathweb.ucsd.edu/~sbuss/ResearchWeb/Banff2014/talkslides.pdf), [2006.04124](https://arxiv.org/pdf/2006.04124), [2605.15002](https://arxiv.org/abs/2605.15002), [2609.23015](https://arxiv.org/abs/2609.23015). An empty cell means I didn't look it up, not that it is open.*

Three things to read off:

1. **No middle rung wins everywhere.** Counting and parity are separate skills. A solver with one still needs help with the other.
2. **Lower bounds stop at Frege.** It is open whether *every* tautology has a polynomial Frege proof. Limiting formulas to a fixed nesting depth brings the bounds back: pigeonhole is then exponential again ([Columbia, lecture 6](https://www.cs.columbia.edu/~toni/Courses/ProofComplexity2025/ScribeNotes/l6-scribe.pdf)).
3. **New variables are the strongest tool.** Naming intermediate results takes plain clauses from the bottom rung nearly to the top. That is what the RAT rule in [[Clausal Proof Checking for SAT|DRAT]] allows, and why the format never had to change when solvers got cleverer.

Between resolution and extended resolution there is a practical halfway house. **PR clauses** allow "without loss of generality" steps but no new variables, and pigeonhole gets proofs linear in the size of the formula, made of clauses with at most two literals ([Heule, Kiesl, Biere](https://pmc.ncbi.nlm.nih.gov/articles/PMC7089731/)). They look like the clauses a [[Symmetry Breaking in SAT|symmetry breaker]] would add.

**G1** and how dominance reaches it are covered in [[Pseudo-Boolean Proof Logging#Dominance: Breaking Many Symmetries|Pseudo-Boolean Proof Logging]].

### Worked Example: One Principle, Four Proofs

---

*The same false claim, that n+1 pigeons fit into n holes, proved wrong in four ways. Two grow exponentially, two grow like a small power of n. The gap opens around ten pigeons.*

**In resolution, with a good order.** Go through the pigeons one at a time and remember which *set* of holes is taken. There are $2^n$ sets, and the proof visits them all.

**In cutting planes.** Each hole holds at most one pigeon. Add that up over all holes: at most $n$ pigeons are housed. Add the claim that all $n+1$ are: $n \ge n+1$. The only work is turning "no two of them" into "at most one", one pigeon at a time, with a multiplication and a rounded division. [[Pseudo-Boolean Proof Logging#Worked Example: Three Pigeons, Two Holes|Pseudo-Boolean Proof Logging]] shows it in full for three pigeons.

**In extended resolution (Cook, 1976).** Turn a seating of $n+1$ pigeons in $n$ holes into one of $n$ pigeons in $n-1$ holes, by naming it:

$$
q_{i,j} \;\leftrightarrow\; p_{i,j} \vee (p_{i,n} \wedge p_{n+1,j})
$$

*In words: remove the last pigeon and the last hole. If pigeon $i$ was sitting in the last hole, let it take the last pigeon's place. Everyone else stays.* If $p$ was a valid seating, so is $q$. Repeat until two pigeons share one hole. It is an ordinary proof by induction, written as clauses.

Measured for this note:

| Holes $n$ | CDCL, usual heuristics: conflicts | CDCL, one pigeon after another: conflicts | Extended resolution: clauses | Cutting planes: steps |
|---|---|---|---|---|
| 5 | 145 | 50 | 305 | 115 |
| 6 | 902 | 130 | 581 | 186 |
| 7 | 4,334 | 322 | 1,008 | 280 |
| 8 | 21,096 | 770 | 1,632 | 400 |
| 10 | | 4,098 | 3,685 | 730 |
| 12 | | 20,482 | 7,228 | 1,200 |

*How to read it:* the units differ, so compare growth along a column, not across a row. The second column fits $(n-2) \cdot 2^{n-1} + 2$ exactly in all eight sizes run (5 to 12). The third grows like $n^4/4$, the fourth like $n^3/2$. The first is about five times more work per hole, for a formula where doubling is possible. So here the solver is *also* far from the best proof in its own language.

**What was run.** A small CDCL solver in C++, with VSIDS and restarts, compared against exhaustive search on 3,000 random formulas with no mismatch. The first column is the median of 11 runs with shuffled variable names. The second uses a fixed variable order and is one run. Every clause of the extended-resolution proofs was checked by unit propagation, and the cutting-planes steps by exact arithmetic. None of these numbers comes from a production solver.

**Parity, the same way.** Tseitin formulas on random graphs with three edges per node, against Gaussian elimination on the same equations:

| Nodes | Variables | CDCL conflicts (median of 11 graphs) | Row additions, Gaussian elimination |
|---|---|---|---|
| 20 | 30 | 254 | 19 |
| 30 | 45 | 545 | 29 |
| 40 | 60 | 4,584 | 39 |
| 50 | 75 | 13,153 | 49 |
| 60 | 90 | 52,800 | 59 |

*A formula with 90 variables already costs tens of thousands of conflicts. Whoever sees the equations needs one addition per node.* Solvers with XOR support, such as CryptoMiniSat, exist for this reason; see [[XOR and Algebraic Reasoning in Solvers]].

### Why Short Proofs Are Narrow

---

*If a formula made of short clauses has a short resolution proof, it also has one in which all clauses stay fairly short. So "do I need a long clause?" is nearly the same question as "do I need a long proof?"*

The **width** $w$ of a proof is the length of its longest clause. For a formula over $n$ variables with clauses of at most $k$ literals, Ben-Sasson and Wigderson showed (as given in the [Handbook chapter](https://www.csc.kth.se/~jakobn/research/ProofComplexityChapter.pdf)):

$$
\text{length} \;\ge\; \exp\!\Big(\Omega\Big(\frac{(w-k)^2}{n}\Big)\Big)
$$

*In words: if every proof must at some point hold a clause that mentions a constant fraction of all variables, every proof is exponentially long.* Almost all known resolution lower bounds go through this formula.

For a builder it says two things:

- **Short learned clauses are worth keeping.** The theory and the measurements in [[CDCL SAT Solving#Forgetting Clauses|CDCL SAT Solving]] agree on that.
- **Look for a bottleneck.** If a circuit can be cut into slices with few wires between them, facts about one slice fit in short clauses. If everything depends on everything, they don't. The 64-bit adder identity is easy for this reason: one carry wire between slices.

A 2026 paper gives that intuition a name, **proofdoor**: a way of cutting the formula into chunks such that what one chunk must tell the next is small. Small proofdoors imply short resolution proofs. Commutativity of *floating-point addition* has them. The same paper warns that the cut matters: put it at the output of a multiplier and the message between the two sides needs at least $2^n$ clauses ([Singh, Vinyals, Ganesh](https://arxiv.org/html/2603.26286)). The messages are [[Craig Interpolation in Synthesis and Verification|interpolants]].

### Having a Stronger Rule Is Not Using It

---

*Three ways to own a strong proof system and still get resolution out of it: feed it clauses, branch by habit, or never touch the new variables.*

**1. The input hides the structure.** Pseudo-Boolean solvers reason with inequalities, so they should breeze through pigeonhole. Given the same problem as *clauses*, the common designs can't. When conflict analysis only adds two constraints if a variable cancels, and then rounds by either division or saturation, each refutation of a clause-only formula turns into a resolution proof of the same length ([Vinyals et al., 2018](https://www.csc.kth.se/~jakobn/project-proofcplx/docs/ProofSystemsPBsolving_SAT.pdf)). Sat4j takes exponential time on pigeonhole in clauses and is fast on it in inequalities ([2015 survey](https://people.cs.umass.edu/~immerman/pub/NordstromComplexityColumn7_1_2015.pdf)). *Hand over counting constraints as constraints. Once they are clauses, the solver would have to rediscover them.*

Details of the rule matter as well. Division can be exponentially stronger than saturation, while a single saturation step can cost exponentially many divisions ([Gocht, Nordström, Yehudayoff, 2019](https://www.ijcai.org/proceedings/2019/237)). Neither replaces the other.

**2. The heuristic looks the wrong way.** "CDCL simulates resolution" assumes perfect guesses. With real ones it is false. Vinyals built formulas with polynomial resolution proofs on which VMTF, CHB and common forms of VSIDS and LRB take exponential time. They share one habit: preferring variables from recent conflicts. The formula contains a hard but irrelevant part that attracts them. A fixed order solved in under a second what every one of these heuristics failed to do in an hour ([AAAI 2020](https://marcvinyals.gitlab.io/research/papers/HardExamplesVsids.pdf)).

**3. The new variables are there, and nobody asks.** For this note I added all of Cook's definitions to the pigeonhole clauses. Now a polynomial *resolution* proof exists: it is the third column of the table above.

| Holes $n$ | Conflicts, plain formula | Conflicts, with Cook's definitions |
|---|---|---|
| 6 | 902 | 900 |
| 7 | 4,334 | 4,961 |
| 8 | 21,096 | 21,016 |

*No difference.* Branching on the new variables first didn't help either (38,241 conflicts at $n = 8$). The proof needs a specific order, one level of the induction at a time, and conflict-driven search has no reason to follow it. This is one small solver, but it fits the wider experience: solvers gain from extended resolution when a *procedure* decides what to name and when to use it, as in [[CDCL SAT Solving#Inprocessing: Simplify, Search, Repeat|bounded variable addition]].

BDD-based solvers are the clearest case of such a procedure. Each BDD node is a new variable, each BDD operation a few proof steps. On pigeonhole, encoded with helper variables, Bryant and Heule got to $n = 210$, where Kissat stopped at 13. The price: the user had to supply the order. With the automatic orders the BDD solver stopped at 13 too. With the plain at-most-one encoding it stayed exponential ([2023](https://www.cs.cmu.edu/~bryant/pubdir/tocl23.pdf)). See [[Binary Decision Diagrams]] for why the order is everything.

### Finding Proofs Is Hard Too

---

*A system is "automatable" if some algorithm finds a proof in time polynomial in the shortest one. For resolution and cutting planes that is impossible unless P = NP. So "a short proof exists" is never a promise.*

| System | Automatable? | Assumption |
|---|---|---|
| Resolution | No | P ≠ NP ([Atserias and Müller](https://arxiv.org/pdf/1904.02991)) |
| Cutting planes | No | P ≠ NP ([Göös et al., 2020](https://arxiv.org/pdf/2004.08037)) |
| Threshold-gate Frege (TC⁰) | No | Factoring certain integers is hard; since 2024 also against quantum computers, if a lattice problem is hard for them |
| Extended Frege, so extended resolution | No | Factoring is hard |

*The last two rows follow the summary in [Arteche, Carenini and Gray](https://www.arxiv.org/pdf/2402.10351).*

The idea behind the first row is neat. Take any formula $F$ and write down a second formula that says "$F$ has a short resolution refutation". If $F$ is satisfiable, that second formula is false *and* has a short refutation. If $F$ is unsatisfiable, a suitable version of it only has very long ones. An algorithm that always found near-shortest proofs would therefore decide SAT.

What remains possible is finding proofs that are simple in a measurable way:

- **Narrow resolution proofs** of width $w$ can be found in about $n^{O(w)}$ steps, by trying all clauses that short. CDCL with random guesses gets there too ([[CDCL SAT Solving#What Makes an Instance Hard|details]]).
- **Low-degree algebraic proofs** of degree $d$ can be found in $n^{O(d)}$ ([Columbia, lecture 7](https://cs.columbia.edu/~toni/Courses/ProofComplexity2025/ScribeNotes/l7-scribe.pdf)).

*In words: search is affordable when some small number describes how entangled the proof is.*

### Theories Are Proof Systems

---

*An SMT theory adds steps that count as one line. Depending on whether the solver may invent new atoms, that is a small gain or a jump of several rungs.*

Robere, Kolokolova and Ganesh treated SMT solvers as resolution plus theory steps ([CAV 2018](https://link.springer.com/chapter/10.1007/978-3-319-96142-2_18), all with ideal guesses):

- **Linear arithmetic** gives short proofs of pigeonhole *and* Tseitin formulas. The Boolean variables are read as numbers, and the theory adds them up.
- **Equality with functions**, if the solver may create new equations between terms, simulates Frege. That is a rung above cutting planes in the ladder.
- **Without new atoms** the theory solver can only talk about the atoms in the input. This is the usual setup, and the weaker one.

So the choice of theory is a choice of proof language. A counting argument stated in [[Linear Arithmetic in SMT Solvers|linear arithmetic]] and the same argument flattened to bits are, to the solver, different problems.

### Multipliers: Swapping Is Easy, Regrouping Is Not

---

*For compilers this is the most useful result of the past few years. Bit-level proofs that factors may be swapped are polynomial. Bit-level proofs that a product may be regrouped are not, at least in resolution, if a new preprint holds up.*

| Identity, $n$-bit array multipliers | Shortest resolution proof |
|---|---|
| $a \cdot b = b \cdot a$ | At most about $n^6 \log n$ ([Beame and Liew](https://arxiv.org/pdf/1705.04302)) |
| $a \cdot (b + c) = a \cdot b + a \cdot c$ | At most about $n^6 \log n$ (same paper) |
| Any identity in which each term has at most two factors | Polynomial (same paper, proof sketched) |
| $(a \cdot b) \cdot c = a \cdot (b \cdot c)$ | At least $2^{\Omega((n/\log n)^{1/4})}$ ([Liew, October 2026](https://arxiv.org/html/2610.08988)) |

Beame and Liew had left associativity open. The new bound covers array and Wallace-tree multipliers and even holds for Frege proofs of bounded depth. It doesn't cover Booth or Karatsuba multipliers.

**Three cautions.**

- **It is a preprint.** The author states that the main ideas of the proof came from an AI model. A machine-checked version in Lean exists, also AI-generated, and he warns that its definitions "are a potential source of error".
- **It says nothing about 64 bits.** The constants "do not give concrete hardness at practical bit-widths". It rules out good *scaling*.
- **"Polynomial" doesn't mean solved.** For the small solver, both kinds look bad at sizes it can reach (median conflicts over 5 shufflings, full-width products, for this note):

| Width | $a \cdot b = b \cdot a$ | $a(b+c) = ab + ac$ | $(ab)c = a(bc)$ |
|---|---|---|---|
| 2 | 14 | 77 | 54 |
| 3 | 89 | 820 | 1,202 |
| 4 | 512 | 7,685 | 9,894 |
| 5 | 2,034 | 55,792 | not run |
| 7 | 40,991 | not run | not run |

*Swapping grows about fourfold per bit even though $n^6 \log n$ proofs exist. That is the search gap, not the language gap.* You couldn't tell from this table that the third column is the one with a proven barrier.

**What to take from it:** Bitwuzla, cvc5 and Z3 all bring products into a standard order and grouping before bit-blasting. If the result holds, it explains why that step can't be left to the SAT solver. In a [[Superoptimization|superoptimizer]] or a validator of your own, do the same for every rewrite that regroups products.

---

## ***What to Do With a Stuck Query***

---

*Ask what a person would use to see that it is unsatisfiable, then check whether the solver's language has a word for it.*

This table is my own summary of the sections above and the linked notes.

| If the argument needs | Resolution alone | Try | Note |
|---|---|---|---|
| Counting, "at most k" | Exponential | State it as inequalities, not clauses; pseudo-Boolean solver or linear arithmetic | [[Pseudo-Boolean Proof Logging]] |
| "All of these look alike" | Often exponential | Symmetry breaking before solving | [[Symmetry Breaking in SAT]] |
| Parity, checksums, ciphers | Exponential | Gaussian elimination, or a solver that detects XORs | [[XOR and Algebraic Reasoning in Solvers]] |
| "Both circuits compute the same intermediate values" | Short, if it finds them | Merge equal nodes bottom-up | [[Logic Equivalence Checking]] |
| Regrouping products | Exponential | Normalize at word level first | [[Bit-Vector Solving and Bit-Blasting]] |
| Induction over time or size | Grows with the bound | Find an invariant instead of unrolling | [[Symbolic Model Checking]] |
| Facts passed along a chain of slices | Short | Keep the slices visible in the encoding, then CDCL | [[Bit-Vector Solving and Bit-Blasting]] |

Two cheap experiments separate the search gap from the language gap:

1. **Scale it down.** Run widths 4, 5, 6, 7 and look at the ratio. A constant factor per bit is exponential growth *for this solver*.
2. **Shuffle it.** Rename variables and reorder clauses. If the time varies wildly between seeds, short runs exist and search is the problem. If all seeds are equally bad, suspect the language. This is a hint, not a proof: on pigeonhole every shuffled run above was far from the best resolution proof.

---

## ***Where It Is Now***

---

*As of December 25, 2026. This was an unusually busy autumn, with several results produced with heavy use of AI and checked in Lean. Most are preprints.*

**Lower bounds**

- **Associativity of multiplication** is hard for resolution ([October 2026](https://arxiv.org/html/2610.08988)), as described above.
- **Res(⊕) has its first exponential lower bound without restrictions.** Earlier ones needed the proof to be tree-like, regular or of bounded depth. Kamil Braun shows that the *binary* pigeonhole principle, where each pigeon names its hole as a binary number, needs $2^{\Omega(n/\log^2 n)}$ clauses. The proof was developed "with substantial AI assistance" and is formalized in Lean 4 ([September 2026](https://arxiv.org/abs/2609.23015)). It is a different formula from the one-variable-per-hole version that Res(⊕) solvers handle well.
- **Finding out is undecidable in general.** No algorithm can decide whether a computable family of formulas has polynomial resolution proofs ([proofdoor paper](https://arxiv.org/html/2603.26286)). There will be no complete list of what CDCL finds easy.

**Upper bounds**

- **Frege can beat brute force on 3-CNF.** Every unsatisfiable formula with clauses of bounded length has a Frege proof of size $2^{o(n)}$, and an algorithm that writes it down ([Uezato and Sonoda, December 2026](https://arxiv.org/html/2612.06123)). It is a theoretical result with huge constants.
- **Weak "without loss of generality" steps go far.** Set-blocked clauses, with no new variables and no deletion, give short proofs for the mutilated chessboard and some matching and mod-3 counting formulas ([Bonacina et al., SAT 2026](https://ilariobonacina.github.io/publications/2026-BBKL-sat.pdf)). No solver yet.
- **Learning beats backtracking, now without the ideal guesses.** A fixed CDCL configuration provably solves the ordering principle in polynomial time, where every backtracking solver needs exponential time ([Samar, Vinyals, Ganesh, SAT 2026](https://arxiv.org/pdf/2603.16156)). It restarts after every conflict and relies on a particular tie-break.

**Solvers climbing the ladder**

| Solver | Language | What it showed |
|---|---|---|
| CaDiCaL-PP, CaDiCaL-FX ([SAT 2026](https://www.cs.cmu.edu/~bryant/pubdir/sat26.pdf)) | Extended resolution, by finding XOR and if-then-else gates | On one set of Tseitin formulas CaDiCaL solved 0, FX 5 and PP 18. FX adds "little-to-no overhead" elsewhere and is planned for the next release |
| Xorcle ([SAT 2026](https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.5/LIPIcs.SAT.2026.5.pdf)) | Res(⊕): branches on and learns parity equations | Tseitin formulas in near-polynomial time, by the authors' measurements. The [arXiv version](https://arxiv.org/abs/2605.15002) adds perfect matching and pigeonhole, given as plain clauses. A prototype |
| xMapleLCM ([2026](https://arxiv.org/html/2406.14190v5)) | Extended resolution during conflict analysis | 14 of 23 interval-matching problems in its best setting, where Kissat solved none. No systematic gain on competition problems |

The pattern is the same in all three rows: large gains on formulas made to be hard, little change on the rest. That fits the theory. A stronger language only helps where the weaker one was the bottleneck.

---

## ***Trade-offs & Open Problems***

---

*The stronger the language, the shorter the proofs and the larger the space to search. Nobody knows how to have both, and there is evidence that you can't in general.*

| Choice | Gain | Cost |
|---|---|---|
| Stay with resolution | Fast steps, well-understood heuristics, small checkers | Counting, parity and products are out |
| Add one skill (XOR, cardinality) | Fixes one family completely | Must detect it in the input; proof logging gets harder |
| New variables | Close to the strongest system anyone uses | No good general rule for what to name |
| Stronger input language | The structure is never lost | A solver that is slower on everything else |

- **The bounds don't predict individual runs.** Nordström points to formulas that are easy in theory and yet "much harder than provably hard ones" in practice. In one study the hardest instances for solvers had polynomial resolution proofs, and formulas with 100 to 120 variables were out of reach ([Mikša and Nordström](https://www.csc.kth.se/~miksa/papers/LongProofs_SAT.pdf)).
- **Realistic CDCL.** Does it still match resolution when it deletes clauses as real solvers do? Can it do without restarts? Both are listed as open problems in the [Handbook chapter](https://www.csc.kth.se/~jakobn/research/ProofComplexityChapter.pdf).
- **Random formulas and cutting planes.** Random $k$-SAT is exponentially hard for cutting planes when the clause length $k$ grows like $\log n$ ([Fleming et al.](https://arxiv.org/abs/1703.02469v1)). That result doesn't cover fixed short clauses such as 3-SAT.
- **Bit-level products beyond resolution.** Does associativity have short proofs in cutting planes or polynomial calculus? Liew conjectures not. If it does, that would be a recipe for a better multiplier check.
- **Frege with mod-p gates.** Circuits of this kind have had lower bounds for decades. For the matching proof system "we do not even have conditional results" ([Columbia, lecture 7](https://cs.columbia.edu/~toni/Courses/ProofComplexity2025/ScribeNotes/l7-scribe.pdf)).
- **The top of the ladder.** No superpolynomial lower bound is known for Frege or extended resolution. So for DRAT there is no formula of which we can say that it has no short proof.

---

## ***Resources***

---

*Read Nordström's 2015 survey first: it is written for people who care about solvers. The Handbook chapter is the reference.*

**Start here**

- Nordström, [On the Interplay Between Proof Complexity and SAT Solving](https://people.cs.umass.edu/~immerman/pub/NordstromComplexityColumn7_1_2015.pdf), SIGLOG News 2015.
- Buss and Nordström, [Proof Complexity and SAT Solving](https://www.csc.kth.se/~jakobn/research/ProofComplexityChapter.pdf), Handbook of Satisfiability, 2021.
- Pitassi, Columbia course notes 2025: [definitions](https://www.cs.columbia.edu/~toni/Courses/ProofComplexity2025/ScribeNotes/l1-scribe.pdf), [bounded-depth Frege](https://www.cs.columbia.edu/~toni/Courses/ProofComplexity2025/ScribeNotes/l6-scribe.pdf), [algebraic systems](https://cs.columbia.edu/~toni/Courses/ProofComplexity2025/ScribeNotes/l7-scribe.pdf).
- Buss, [slides on Frege and extended Frege](https://mathweb.ucsd.edu/~sbuss/ResearchWeb/Banff2014/talkslides.pdf), 2014.

**From theory to solver behavior**

- Vinyals et al., [In Between Resolution and Cutting Planes](https://www.csc.kth.se/~jakobn/project-proofcplx/docs/ProofSystemsPBsolving_SAT.pdf), SAT 2018; Gocht, Nordström, Yehudayoff, [On Division Versus Saturation](https://www.ijcai.org/proceedings/2019/237), IJCAI 2019 (abstract).
- Vinyals, [Hard Examples for Common Variable Decision Heuristics](https://marcvinyals.gitlab.io/research/papers/HardExamplesVsids.pdf), AAAI 2020.
- Mikša and Nordström, [Long Proofs of (Seemingly) Simple Formulas](https://www.csc.kth.se/~miksa/papers/LongProofs_SAT.pdf), SAT 2014.
- Robere, Kolokolova, Ganesh, [The Proof Complexity of SMT Solvers](https://link.springer.com/chapter/10.1007/978-3-319-96142-2_18), CAV 2018.
- Singh, Vinyals, Ganesh, [Proofdoors and the Efficiency of CDCL Solvers](https://arxiv.org/html/2603.26286), 2026; Samar, Vinyals, Ganesh, [Deterministic CDCL and DPLL](https://arxiv.org/pdf/2603.16156), SAT 2026.

**Hardness of finding proofs**

- Atserias and Müller, [Automating Resolution Is NP-Hard](https://arxiv.org/pdf/1904.02991), JACM 2020; Göös, Koroth, Mertz, Pitassi, [Automating Cutting Planes Is NP-Hard](https://arxiv.org/pdf/2004.08037), 2020; Arteche, Carenini, Gray, [Quantum Automating TC⁰-Frege](https://www.arxiv.org/pdf/2402.10351), CCC 2024.

**Specific formulas**

- Multipliers: Beame and Liew, [Towards Verifying Nonlinear Integer Arithmetic](https://arxiv.org/pdf/1705.04302), 2017; Liew, [Associativity of Multiplication Is Hard for Resolution](https://arxiv.org/html/2610.08988), 2026.
- Parity: Dadush and Tiwari, [On the Complexity of Branching Proofs](https://arxiv.org/pdf/2006.04124), 2020; Fleming et al., [On the Power and Limitations of Branch and Cut](https://arxiv.org/pdf/2102.05019), 2021; Braun, [Bit Pigeonhole in Resolution over Parities](https://arxiv.org/abs/2609.23015), 2026 (abstract).
- Pigeonhole: [Towards the Shortest DRAT Proof of the Pigeonhole Principle](https://ar5iv.labs.arxiv.org/html/2207.11284), which brings Cook's $O(n^4)$ clauses down to about $\tfrac{5}{2}n^3$; Heule, Kiesl, Biere, [Strong Extension-Free Proof Systems](https://pmc.ncbi.nlm.nih.gov/articles/PMC7089731/).
- BDD proofs: Bryant and Heule, [Generating Extended Resolution Proofs with a BDD-Based SAT Solver](https://www.cs.cmu.edu/~bryant/pubdir/tocl23.pdf), 2023.

---

## ***Related Notes***

---

*The solvers whose limits this note explains, the formats that write their proofs down, and the places where the hard formulas come from.*

- [[CDCL SAT Solving]]: the solver that speaks resolution, and what makes its instances hard.
- [[Clausal Proof Checking for SAT]]: DRAT, PR and SR, the extended-resolution level as file formats.
- [[Pseudo-Boolean Proof Logging]]: cutting planes in practice, and the step up to G1.
- [[Bit-Vector Solving and Bit-Blasting]]: where multipliers turn into clauses.
- [[Craig Interpolation in Synthesis and Verification]]: how clique-coclique bounds follow from interpolants.
- [[Binary Decision Diagrams]]: a different way to reach extended-resolution proofs.
- [[Linear Arithmetic in SMT Solvers]], [[Nonlinear Arithmetic in SMT Solvers]] and [[Floating-Point Decision Procedures]]: theories as stronger languages.
- [[Presburger Arithmetic and Quantifier Elimination]]: a decidable theory with proven astronomical cost.
- [[MaxSAT Algorithms]] and [[Minimal Unsatisfiable Subsets and Correction Sets]]: loops that call a solver many times and inherit its limits.
- [[Unsat Cores and Proof Production in SMT]] and [[Kernel-Checked SMT Proofs in Proof Assistants]]: what is done with the proof afterwards.
- [[Logic Equivalence Checking]], [[Symbolic Model Checking]], [[Translation Validation]] and [[Superoptimization]]: where stuck queries come from.
- [[Superposition and Saturation Theorem Proving]]: resolution lifted to first-order logic.
- [[Proof Stability in Auto-Active Verifiers]]: the search gap as a daily nuisance.
- [[Symmetry Breaking in SAT]]: the usual cure for pigeonhole-like formulas, and for parity on graphs.
- [[XOR and Algebraic Reasoning in Solvers]]: the solvers behind the Res(⊕) and polynomial calculus rungs: Gauss-Jordan, XOR clauses, multipliers as polynomials.
