---
tags:
  - compilers
  - foundations
  - verification
  - sat
  - symmetry
  - decision-procedures
status: complete
sources:
  - https://ix.cs.uoregon.edu/~luks/symmetry.pdf
  - https://web.eecs.umich.edu/~imarkov/pubs/conf/dac03-shatter.pdf
  - https://web.eecs.umich.edu/~imarkov/pubs/conf/ijcai03-symbrk.pdf
  - https://web.eecs.umich.edu/~imarkov/pubs/jour/tc06-sym.pdf
  - https://web.eecs.umich.edu/~imarkov/pubs/conf/sat10-sym.pdf
  - https://lirias.kuleuven.be/retrieve/440155
  - https://www.jair.org/index.php/jair/article/download/18744/27261/52402
  - https://arxiv.org/pdf/2302.06351
  - https://arxiv.org/pdf/2205.12799
  - https://arxiv.org/abs/math/0611531v5
  - https://arxiv.org/html/2601.16855v1
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.4/LIPIcs.SAT.2026.4.pdf
  - https://arxiv.org/html/2407.04419v1
  - https://arxiv.org/pdf/2406.13657
  - https://arxiv.org/html/2511.16637v1
  - https://www.birs.ca/cmo-workshops/2018/18w5208/files/DevriendtJo.pdf
  - https://link.springer.com/chapter/10.1007/978-3-319-89960-2_6
  - https://repositum.tuwien.at/bitstream/20.500.12708/208555/1/Kirchweger-2024-ACM%20Transactions%20on%20Computational%20Logic-vor.pdf
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol379-cp2026/LIPIcs.CP.2026.33/LIPIcs.CP.2026.33.pdf
  - https://satcompetition.github.io/2026/downloads/satcomp26slides.pdf
  - https://satcompetition.github.io/2026/
  - https://repositum.tuwien.at/bitstream/20.500.12708/232006/2/Fazekas-2026-Proceedings%20of%20SAT%20Competition%202026%20%20Solver%20and%20Benchmark%20De...-vor.pdf
  - https://arxiv.org/html/2608.08421
  - https://arxiv.org/pdf/1109.2347
  - https://arxiv.org/pdf/1804.02452
  - https://members.loria.fr/SMerz/papers/cade2011symmetry.html
  - https://arxiv.org/pdf/1908.00860
  - https://projects.csail.mit.edu/publications/abstracts/abstracts07/emina/emina.html
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Counts as a Symmetry|What Counts as a Symmetry]]
    - [[#Orbits, Generators, Stabilizers|Orbits, Generators, Stabilizers]]
    - [[#Why Adding Clauses Is Allowed|Why Adding Clauses Is Allowed]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Step 1: Turn the Formula into a Graph|Step 1: Turn the Formula into a Graph]]
    - [[#Step 2: Lex-Leader, the General Recipe|Step 2: Lex-Leader, the General Recipe]]
    - [[#Generators Are Not Enough|Generators Are Not Enough]]
    - [[#Step 3: Recognize the Shape|Step 3: Recognize the Shape]]
    - [[#Fixing: Only One- and Two-Literal Clauses|Fixing: Only One- and Two-Literal Clauses]]
    - [[#Repeat|Repeat]]
    - [[#Breaking Symmetry During the Search|Breaking Symmetry During the Search]]
    - [[#Proving It|Proving It]]
- [[#Worked Example: Coloring with Interchangeable Registers|Worked Example: Coloring with Interchangeable Registers]]
- [[#Where Compilers Meet It|Where Compilers Meet It]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*If two registers are interchangeable, a solver that has ruled out one shouldn't have to rule out the other. Symmetry breaking adds a few clauses that say "of all the solutions that look alike, keep only this one". The hard part is finding the symmetries and choosing the clauses.*

- **The idea:** find the ways a formula can be rearranged without changing it, then add clauses that keep at least one solution out of each group of look-alikes. Satisfiable stays satisfiable.
- **The gain can be total.** With 29 one-literal clauses, "9 pigeons into 8 holes" falls to unit propagation. Without them, the small solver written for this note needs about 23,500 conflicts.
- **The usual tool chain** turns the formula into a graph, runs a graph-automorphism program on it, and adds *lex-leader* clauses ("this assignment comes no later in the dictionary than its mirror image").
- **What changed recently:** tools now recognize common *shapes* of symmetry, such as interchangeable rows of a table, and break them with one- and two-literal clauses instead of long constraints. Then they simplify and look again.
- **As of December 2026** this is mainstream. The preprocessor satsuma in front of Kissat won the 2026 SAT Competition's main track with 276 problems solved, against 255 for the runner-up, and its lead comes from unsatisfiable problems.
- **It isn't free.** On satisfiable formulas it often doesn't help and can hurt. On formulas without symmetry it does nothing.

---

## ***The Problem***

---

*A solver learns from its mistakes, but only literally. It doesn't notice that a mistake with register 1 is the same mistake as with register 2.*

Take the question "can these values be kept in $k$ registers?", written as a formula with a variable for each pair of value and register. Every solution comes in $k!$ copies, because the registers can be renamed. That is harmless when there is a solution. When there is none, the solver has to refute all the copies:

- [[CDCL SAT Solving|Clause learning]] turns a failed attempt into a clause, for example "not ($a$ in r1 and $b$ in r2)".
- The same clause with r1 and r2 swapped is just as true. The solver doesn't have it, and will run into it later.
- With 8 registers there are up to 40,320 versions of each such fact.

The pigeonhole principle is the pure form of this: $n+1$ pigeons don't fit in $n$ holes. All pigeons are alike, all holes are alike, and every proof in the solver's own language is exponentially long ([[Proof Complexity for Solver Builders#Three Test Formulas|why]]).

A person would say "*without loss of generality*, the first pigeon sits in hole 1". Symmetry breaking is a way to say that to a solver, and to have it checked.

> **Not the same thing:** [[Symmetry Reduction]] (planned) does this for a *model checker*, which visits states and can compare them with each other. Here there are no states, only a formula, and all we can do is add to it.

---

## ***Foundations***

---

*A symmetry is a renaming that leaves the formula as it was. All symmetries of a formula form a group, and three words from group theory are enough to follow the tools: orbit, generator, stabilizer.*

### What Counts as a Symmetry

---

*Rename the literals. If the same set of clauses comes out, that renaming is a symmetry. Solutions go to solutions, non-solutions to non-solutions.*

A symmetry $\varphi$ of a CNF formula $F$ is a permutation of its literals with two properties:

$$
\varphi(F) = F \qquad\text{and}\qquad \varphi(\neg x) = \neg \varphi(x)
$$

*In words: the clauses come out the same, apart from their order, and a variable and its negation move together.*

The running example is four clauses in a ring:

$$
F = (a \vee b) \wedge (b \vee c) \wedge (c \vee d) \wedge (d \vee a)
$$

- Moving everyone one place along ($a \to b \to c \to d \to a$) gives the same four clauses. So does swapping $a$ and $c$.
- There are 8 symmetries in total: the rotations and reflections of a square.
- A symmetry may also flip signs. In $(x \vee y) \wedge (\neg x \vee \neg y)$, "$x$ and $y$ differ", replacing both variables by their negations changes nothing. This is **negation symmetry**.

These are *syntactic* symmetries: you can see them in the clauses. A formula can have more, hidden ones that only hold for its set of solutions. Practical tools look for syntactic ones.

### Orbits, Generators, Stabilizers

---

*The orbit is where something can be moved to. Generators are a short list from which all symmetries follow. A stabilizer is what is left once you pin something down.*

| Term | Meaning | In the ring |
|---|---|---|
| **Group** | All symmetries together | 8 of them |
| **Orbit** of a literal | Every literal it can be moved to | $a$ can go to $a, b, c, d$ |
| **Orbit** of an assignment | All its look-alikes | $\{a, c\}$ true and $\{b, d\}$ true are one orbit |
| **Generators** | A few symmetries from which all others follow by combining | One rotation and one reflection |
| **Stabilizer** of $a$ | The symmetries that leave $a$ in place | Do nothing, or swap $b$ and $d$ |

$F$ has 7 solutions in 3 orbits: two opposite corners true (2 solutions), three corners true (4), all true (1). A perfect symmetry breaker leaves exactly 3.

Generators matter because groups are huge and generator lists are short. The $k!$ permutations of $k$ registers follow from $k-1$ swaps of neighbors.

### Why Adding Clauses Is Allowed

---

*The new clauses don't follow from the formula. They throw solutions away on purpose. That is safe as long as every orbit keeps at least one.*

A **symmetry-breaking predicate** $P$ is a formula such that every orbit of assignments contains at least one that satisfies $P$. Then:

$$
F \text{ is satisfiable} \;\Longleftrightarrow\; F \wedge P \text{ is satisfiable}
$$

*In words: if $F$ has a solution, one of its look-alikes also satisfies $P$, and a look-alike of a solution is a solution.*

- $P$ is **complete** if exactly one per orbit survives, and **partial** if several may.
- Two predicates that are each fine can be wrong together. For "$x$ and $y$ differ", adding $x \le y$ is fine and adding $y \le x$ is fine. Add both and the formula becomes unsatisfiable, though it has two solutions. **All clauses have to agree on one idea of which look-alike to keep.** Most bugs in this area are violations of that sentence, and it is also what makes the proofs hard.

---

## ***How We Got Here***

---

*The recipe is from 1996. Then came ten years of making the constraints small, ten of making them cleverer, and since 2024 a change of plan: recognize the shape first, and add as little as possible.*

```mermaid
timeline
    title Breaking symmetry in SAT
    1996 : Crawford, Ginsberg, Luks, Roy, lex-leader predicates
    2003 : Shatter, linear size and generators only
    2006 : Orbitopal fixing, in integer programming
    2016 : BreakID, looks at the structure of the group
    2017 : Symmetric explanation learning : 2018, CDCLSym breaks during search
    2021 : SAT modulo symmetries for graphs
    2023 : Dominance makes breaking checkable
    2024 : satsuma recognizes shapes
    2026 : Orbitopal fixing for SAT : Simplify, order, break, repeat : Wins the SAT Competition main track
```

- **Crawford, Ginsberg, Luks and Roy (KR 1996)** gave the recipe still in use: reduce symmetry finding to graph automorphism, then demand the first assignment of each orbit in dictionary order. They also showed that computing a predicate that is true *only* of that first one is NP-hard ([as summarized in 2024](https://arxiv.org/html/2407.04419v1)).
- **Shatter (DAC 2003)** made it practical in two steps. The constraint for one symmetry became linear in size instead of quadratic, and only generators got one. On its benchmarks, Chaff's total time went from 6,854 seconds to 3.4. Adding 5,402 combinations of generators as well made it *slower*: 29 seconds ([paper](https://web.eecs.umich.edu/~imarkov/pubs/conf/dac03-shatter.pdf)). More breaking isn't better.
- **BreakID (from 2013, paper in 2016)** noticed that the choice of generators matters, and went looking for groups of interchangeable rows, which can be broken completely with a formula of linear size ([Devriendt's thesis](https://lirias.kuleuven.be/retrieve/440155)).
- **satsuma (SAT 2024, journal version JAIR 2026)** made shape recognition systematic ([paper](https://www.jair.org/index.php/jair/article/download/18744/27261/52402)).
- **Trust** was the brake throughout. Competitions want a checkable proof for every *unsat*, and nobody knew how to write one for several symmetries at once. Symmetry breaking is also "notoriously difficult to implement correctly", as a [2025 paper](https://arxiv.org/html/2511.16637v1) on certifying it says, and the SAT community insists on proofs.

---

## ***How It Works***

---

*Find, choose, add. First a graph program finds the symmetries. Then the tool picks which look-alike to keep. Then it writes clauses for that, or proof steps too.*

```mermaid
flowchart LR
    F["Formula"] --> S["Simplify"]
    S --> G["Build graph"]
    G --> A["Find symmetries<br/>saucy, dejavu"]
    A --> R["Recognize shapes<br/>rows, rows and columns"]
    R --> B["Add clauses<br/>and proof steps"]
    B -->|"new units, new symmetries"| S
    B --> C["CDCL solver"]
```

*The arrow back is the 2026 addition. Older tools go through once.*

### Step 1: Turn the Formula into a Graph

---

*Symmetries of a formula are symmetries of a graph, and there are very good programs for those.*

- **A node per literal**, with an edge between $x$ and $\neg x$.
- **A node per clause**, in a second color, with edges to its literals. Colors may not be mixed.
- **Two-literal clauses need no node:** an edge between the two literals will do. The ring formula turns into an actual ring.

A color-preserving symmetry of this graph is a symmetry of the formula, and the other way round.

**Saucy** (used by Shatter and BreakID) and **dejavu** (used by satsuma) find them. Both work by *refinement*: give nodes different colors if their neighborhoods differ, repeat until nothing changes, then single out one node and continue. No fast algorithm is known for all graphs, but formulas give large, sparse, simple ones, and that is what these tools are built for:

- In a survey of 1,183 problems from the 2009 competition, saucy finished 93% in under a second. The largest graph had over 32 million nodes ([Katebi, Sakallah, Markov](https://web.eecs.umich.edu/~imarkov/pubs/conf/sat10-sym.pdf)).
- In the same survey 323 problems had some symmetry: about half of the application problems (144 of 292), two thirds of the crafted ones, and almost no random ones.

*In words: finding symmetry is usually cheap, and symmetry is common. Whether breaking it helps is another matter.*

### Step 2: Lex-Leader, the General Recipe

---

*Put the variables in a fixed order and read an assignment as a word of zeros and ones. Of all look-alikes, keep the one that comes first in the dictionary.*

For a variable order $x_1, \dots, x_n$ and each symmetry $\varphi$, demand

$$
(x_1, \dots, x_n) \;\preceq_{\text{lex}}\; (\varphi(x_1), \dots, \varphi(x_n))
$$

*In words: this assignment is not beaten by its image under $\varphi$.* Do it for all symmetries and exactly one assignment per orbit survives.

As clauses, write $y_i$ for $\varphi(x_i)$ and let the helper $e_i$ stand for "equal so far, up to position $i$". Three clauses per position do it, as in [BreakID](https://lirias.kuleuven.be/retrieve/440155):

$$
(\neg e_{i-1} \vee \neg x_i \vee y_i) \qquad (\neg e_{i-1} \vee \neg x_i \vee e_i) \qquad (\neg e_{i-1} \vee y_i \vee e_i)
$$

*In words: while the two words agree, $x_i$ may not be 1 where $y_i$ is 0. If both are 1, or both are 0, they still agree.* At the first position $e_0$ is true and is left out, at the last no $e_i$ is needed. (I checked this version exhaustively for lengths 2 to 4.)

Positions that $\varphi$ doesn't move can be skipped. Tools also cut the constraint off after some length: Shatter's gains leveled off after about 10 positions, and BreakID stops at 50 helpers by default.

### Generators Are Not Enough

---

*There are too many symmetries to write a constraint for each, so tools write one per generator. How much that breaks depends on which generators they happen to get.*

A small count, for a table of 4 rows and 4 columns of zeros and ones in which the rows may be reordered. There are 65,536 tables in 3,876 orbits. Both generator sets below produce *the same group*:

| Constraints added | Tables left | Per orbit |
|---|---|---|
| None | 65,536 | 16.9 |
| 2 generators: swap the first two rows, rotate all rows | 32,776 | 8.5 |
| 3 generators: swap each pair of neighboring rows | 3,876 | 1 |

*Same group, one constraint more, and the breaking goes from poor to perfect.* The reason is that "each row is no larger than the next" means "the rows are sorted", and a table has only one sorted version. An automorphism program returns some generators, not the good ones.

If **columns** may be reordered as well, sorting neighbors is no longer perfect:

| Table | All | Orbits | Left with sorted rows and columns |
|---|---|---|---|
| 3 × 3 | 512 | 36 | 45 |
| 4 × 3 | 4,096 | 87 | 130 |
| 4 × 4 | 65,536 | 317 | 650 |

*(Both tables counted by enumeration for this note.)*

There is a good reason to expect no perfect and cheap solution here. If a polynomial-time algorithm produced complete predicates for rows and columns, even with extra variables and any choice of representative, there would be short certificates that two graphs are *not* isomorphic, which is a well-known open problem ([Anders, Brenner and Rattan, 2024](https://arxiv.org/html/2407.04419v1)). For symmetries of trees, on the other hand, complete predicates of linear size exist.

### Step 3: Recognize the Shape

---

*Most useful symmetry comes from a few patterns that people put into encodings: interchangeable things. Recognize the pattern, and you know the good generators and the good variable order.*

| Shape | Looks like | Typical source |
|---|---|---|
| **Row symmetry** | A table whose rows may be reordered | Colors, registers, machines, threads |
| **Row-column symmetry** | Rows and columns, independently | Pigeons and holes |
| **Johnson symmetry** | Variables stand for *pairs* of things, and the things may be renamed | Edges of an unknown graph |
| **Negation symmetry** | Variables may flip together | Parity constraints |

satsuma looks for the first three by singling out a node, refining, and reading the table off the colors that result. It then *checks* the guess, so a wrong one costs time and not soundness. What fits no shape goes through dejavu and gets ordinary lex-leader constraints ([JAIR](https://www.jair.org/index.php/jair/article/download/18744/27261/52402)).

Same solver behind it (Kissat 4.0.1, 5,000 seconds), from that paper:

| Family | Problems | Kissat | + BreakID | + satsuma |
|---|---|---|---|---|
| 2024 competition | 400 | 318 | 322 | 330 |
| Pigeonhole | 16 | 2 | 12 | 16 |
| Clique-coloring | 21 | 9 | 12 | 21 |
| Ramsey | 14 | 6 | 6 | 10 |
| Coloring | 55 | 22 | 29 | 30 |

*Clique-coloring and Ramsey formulas have Johnson symmetry. That is where recognizing it pays.*

### Fixing: Only One- and Two-Literal Clauses

---

*Lex-leader constraints are long and bring helper variables along. Often a handful of plain facts does the job: "this is true, those are false".*

A formula with extra constraints is a bigger formula. The [2026 fixing paper](https://arxiv.org/html/2601.16855v1) names the effect: adding too many clauses "often causes the solver's performance to degrade". So it adds only units, clauses with a single literal, which make the formula *smaller*.

**Orbitopal fixing** comes from [integer programming](https://arxiv.org/abs/math/0611531v5). It needs a table with interchangeable rows, where each column says "one of these". Here are 4 pigeons and 3 holes, with holes as rows:

| | Pigeon 1 | Pigeon 2 | Pigeon 3 | Pigeon 4 |
|---|---|---|---|---|
| **Hole 1** | **1** | · | · | · |
| **Hole 2** | **0** | · | · | · |
| **Hole 3** | **0** | **0** | · | · |

1. Pigeon 1 sits somewhere. Call that hole 1.
2. Pigeon 2 sits in hole 1 or in some other. Call the other one hole 2. So it isn't in hole 3.
3. And so on: the $i$-th column uses only the first $i$ rows.

After that, unit propagation finishes: hole 1 is taken, so pigeon 2 must be in hole 2, so pigeon 3 must be in hole 3, and pigeon 4 has no place. Measured for this note:

| Holes | Plain | + one unit (pigeon 1 in hole 1) | + sorted holes (lex-leader) | + orbitopal units |
|---|---|---|---|---|
| 5 | 146 | 29 | 18 | 11 units, 0 conflicts |
| 6 | 940 | 144 | 38 | 16 units, 0 conflicts |
| 7 | 5,526 | 858 | 60 | 22 units, 0 conflicts |
| 8 | 23,541 | 4,722 | 117 | 29 units, 0 conflicts |
| 9 | not run | 23,527 | 174 | 37 units, 0 conflicts |
| 10 | not run | not run | 329 | 46 units, 0 conflicts |

*Conflicts until "unsatisfiable".* The second column is the first one shifted down by a row: one "without loss of generality" buys exactly one size. Sorted holes turn exponential growth into slow growth. The units leave nothing to do.

**Two more rules**, from the same paper:

- **Clausal fixing:** if all literals of a clause lie in one orbit, one of them must be true, and it may as well be this one. Fix it.
- **Negation fixing:** if some symmetry sends $x$ to $\neg x$, fix $x$ to true.

The second one is fatal to parity formulas. Take the smallest [[Proof Complexity for Solver Builders#Three Test Formulas|Tseitin formula]], three variables that all have to differ from each other. Flipping all three changes nothing, so set $x$ to true. Then $y$ is false, $z$ is false, and $y$ and $z$ don't differ. (Solving the [[XOR and Algebraic Reasoning in Solvers|equations]] directly is the other way.) For larger graphs, flipping the variables along any closed loop is a symmetry:

| Nodes | Variables | Conflicts, plain (3 graphs) | Units needed | Conflicts after |
|---|---|---|---|---|
| 20 | 30 | 77 to 125 | 11 | 0 |
| 40 | 60 | 2,873 to 4,272 | 21 | 0 |
| 60 | 90 | 12,138 to 143,206 | 31 | 0 |

*(For this note. The units were placed by hand, on the edges outside a spanning tree. A tool has to find the loops first.)*

**SST cuts** are the two-literal version, for orbits without a nice shape. Pick a literal and make it the smallest of its orbit. In the ring, with $a$ as the smallest:

$$
(\neg a \vee b) \wedge (\neg a \vee c) \wedge (\neg a \vee d)
$$

*In words: if $a$ is true, everyone is.* Of the 7 solutions, 3 are left: one per orbit, so here it is perfect. Then continue with the *stabilizer* of $a$, the symmetries that leave $a$ alone, and pick the next literal. Restricting to the stabilizer is what keeps the choices consistent with each other.

**What was run.** A CDCL solver of about 60 lines of C++ (learning, VSIDS, restarts, no clause deletion), compared with exhaustive search on 3,000 random formulas with no mismatch. Conflict counts are medians of 11 runs with shuffled variables and clauses, apart from the parity table. The orbitopal columns use unit propagation only. None of this is output from satsuma or a production solver.

### Repeat

---

*A unit clause simplifies the formula. The simpler formula can have symmetries that the old one didn't. So go around again.*

This is the idea of [Simplify, Order, Break, Repeat](https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.4/LIPIcs.SAT.2026.4.pdf) (Anders, Codel, Heule, SAT 2026). It treats symmetry breaking "as a simplification mechanism". It only works because the added clauses are short: long lex-leader constraints with helper variables would bury the remaining symmetry.

Three design choices carry it:

1. **Loop** until no symmetry is left or a limit is hit.
2. **Order by cliques.** When fixing colors, start with a set of nodes that are all connected to each other. The example below shows why.
3. **Pick connected literals.** For SST cuts, prefer literals that share clauses with those already handled.

With CaDiCaL 3.0 behind it. PAR-2 is the average time in seconds, with a timeout counted double (the limit is 5,000):

| Preprocessor | Anniversary set (5,344) | 2025 competition (386) | Synthetic (236) |
|---|---|---|---|
| None | 2,884 / 3,979 | 2,738 / 301 | 7,111 / 70 |
| BreakID | 2,557 / 4,151 | 2,622 / 306 | 4,297 / 136 |
| Lex-leader (satsuma) | 2,606 / 4,128 | 2,279 / 320 | 3,470 / 156 |
| Fixing once | 2,669 / 4,088 | 2,399 / 316 | 4,469 / 132 |
| **Full loop** | **2,513 / 4,170** | **2,124 / 325** | **912 / 215** |

*PAR-2 / problems solved.* Read the columns from right to left. On puzzles built to be symmetric the difference is enormous, and 82% of them never reach the solver. On real problem sets it is a solid 12% to 22% in PAR-2. The preprocessing takes under 1% of the average solving time.

**Order matters inside the pipeline too.** Usual preprocessing can destroy symmetry. Removing units, pure literals and subsumed clauses is safe. Eliminating variables one at a time is not, nor is adding learned clauses ([Anders, 2022](https://arxiv.org/pdf/2205.12799)). So break symmetries *before* the solver's own simplification.

### Breaking Symmetry During the Search

---

*Instead of adding clauses up front, watch the search and step in when it enters a region whose mirror image is already done. More powerful, more work, and tied to one solver.*

| Method | What it does |
|---|---|
| **Symmetric learning** | Learned a clause? Learn its images as well. All of them is far too many |
| **Symmetric explanation learning** (2017) | Keep only images that would propagate something right now ([slides](https://www.birs.ca/cmo-workshops/2018/18w5208/files/DevriendtJo.pdf)) |
| **CDCLSym** (2018) | Build the lex-leader clause only when the search violates it. About ten times fewer clauses than BreakID. Good on *unsat*, little gain on *sat* ([paper](https://link.springer.com/chapter/10.1007/978-3-319-89960-2_6)) |
| **SAT modulo symmetries** (2021) | For "is there a graph such that...": a plug-in checks if the half-built graph can still be the smallest of its kind, and if not, adds a clause |

**SAT modulo symmetries (SMS)** fills the gap that static breaking leaves for graphs. Its check may give up on a half-built graph, but on a finished one it is exact, so every graph found is unique up to renaming. It plugs into CaDiCaL through the same [[CDCL SAT Solving#Inside an SMT Solver|propagator interface]] that SMT solvers use. In one series on graphs without short cycles, it settled the 23-node case in under 20 seconds, where the static encoding ran into the 4-hour limit ([Kirchweger and Szeider, 2024](https://repositum.tuwien.at/bitstream/20.500.12708/208555/1/Kirchweger-2024-ACM%20Transactions%20on%20Computational%20Logic-vor.pdf)).

### Proving It

---

*The added clauses don't follow from the formula, so the proof has to argue "without loss of generality" in a way a program can check. There are two formats for it.*

| Route | Idea | Used by |
|---|---|---|
| **SR proofs** | For each clause, give a renaming that repairs any solution violating it. A generalization of DRAT | satsuma's fixing loop |
| **VeriPB with dominance** | Repairing may break other added constraints, as long as each repair moves down in one fixed order | BreakID, satsuma's lex-leader mode |

- **For SR** see [[Clausal Proof Checking for SAT#Beyond RAT: PR and SR|Clausal Proof Checking]]. The repair must respect *everything added so far*. Fixing lends itself to that, since the units are added in a suitable order: column by column, top to bottom.
- **For dominance** see [[Pseudo-Boolean Proof Logging#Dominance: Breaking Many Symmetries|Pseudo-Boolean Proof Logging]], which also has the newer, faster encoding.
- **Why two?** One symmetry can always be broken inside DRAT. For several at once, with general lex-leader constraints, nobody knows a way, and there are reasons to doubt that one exists ([Kołodziejczyk and Thapen](https://arxiv.org/pdf/2406.13657)). Dominance covers every lex-leader constraint. SR covers less and is simpler to check.

Of the 5,344 anniversary formulas, 4,801 of the loop's SR proofs were accepted, with a median of 0.2 seconds. The rest ran out of time or memory; none was rejected.

---

## ***Worked Example: Coloring with Interchangeable Registers***

---

*Same graph, same solver, four versions of the formula. Any symmetry breaking gives a factor of about ten. Choosing what to break first gives another fifty.*

The question: can the nodes of this graph be colored with $k$ colors, so that connected nodes differ? Read "node" as a value, "connected" as "live at the same time", "color" as a register. That is the core of [[Register Allocation]].

The colors are interchangeable rows. Four ways to handle that:

- **Plain:** nothing.
- **Sorted colors:** lex-leader constraints between neighboring colors.
- **Fix, arbitrary order:** node 1 gets color 1, node 2 one of the first two, and so on.
- **Fix, clique first:** the same, but start with the largest set of nodes that are all connected to each other.

Eight random graphs, 32 nodes, half of all possible edges. Median conflicts:

| Version | One color too few (*unsat*) | Just enough colors (*sat*) |
|---|---|---|
| Plain | 2,262 | 114 |
| Sorted colors | 155 | 119 |
| Fix, arbitrary order | 222 | 109 |
| Fix, clique first | 4 | 10 |

The hardest of the eight graphs needed 23,544 conflicts plain, 3,628 with sorted colors, 4,334 with arbitrary fixing, and 8 with the clique first.

**Three things to read off:**

1. **Breaking helps *unsat*.** That is where all copies have to be refuted.
2. **It does little for *sat*.** One solution is enough, and look-alikes are extra chances to find one. On the worst single graph, sorting tripled the conflicts in the satisfiable case (200 to 655).
3. **What you break first matters more than how.** The nodes of a clique must all differ. Fixing them gives each its own color at once, with full propagation. Fixing unconnected nodes gives only "one of the first three".

The SAT 2026 paper found the same on real coloring benchmarks. With clique order, 46 of 55 were solved by preprocessing alone, without it 1 of 55.

*(For this note, with the small solver described above. Median over five shuffles per graph, then over graphs. In seven of the eight graphs the clique is no larger than the number of colors allowed, so it isn't a proof by itself.)*

For registers there is a twist. In [[SSA Form]] the interference graph is chordal, so the largest clique *is* the number of registers needed, and no search is required at all. Search comes back with precolored registers, coalescing, and spill costs. Precolored registers also *remove* symmetry: a register with a fixed job isn't interchangeable any more.

---

## ***Where Compilers Meet It***

---

*Wherever a compiler tool asks an exact solver for the best or smallest something, the "something" usually has interchangeable parts.*

| Where | What is interchangeable | What is done |
|---|---|---|
| [[Register Allocation]] as exact coloring | Registers of a class | Simple breaking works best: the most complete color ordering was the *slowest*, and a short one plus automorphism-based breaking the fastest ([Ramani et al.](https://arxiv.org/pdf/1109.2347)) |
| Unison: allocation and [[Instruction Scheduling]] together | Registers; copies that could each carry the same spill | Constraints that values appear in a fixed first-use order, plus dominance rules ([paper, Sec. 10.2](https://arxiv.org/pdf/1804.02452)) |
| [[Exact Logic Synthesis]] | Gate numbers, operand order | Six hand-written rules, worth up to 72x ([[Exact Logic Synthesis#Symmetry Breaking\|details]]) |
| [[Superoptimization]] by enumeration | Register names | Canonical names in order of appearance, so each program is tried once |
| SMT with uninterpreted functions | Constants that may be permuted | Restrict the first term to one constant, the next to two. In 2011 it put veriT ahead of the winners of recent competitions in that category ([Déharbe et al.](https://members.loria.fr/SMerz/papers/cade2011symmetry.html)) |
| SMT with nonlinear integers | Whatever is found on the Boolean level | 905 more problems solved than plain CVC4 on the 2018 set, in a setup that drops the constraints again after a time limit ([2019](https://arxiv.org/pdf/1908.00860)) |
| Model finding with Kodkod, the engine behind Alloy | Atoms of the same type | Built in; naming individual atoms makes detection as hard as graph automorphism ([overview](https://projects.csail.mit.edu/publications/abstracts/abstracts07/emina/emina.html)) |

The middle rows look to me like orbitopal fixing under other names. "First-use order", "canonical register names" and "the $i$-th term uses only the first $i$ constants" all say: *number things in the order in which you meet them*.

**When you write an encoding yourself** (my own summary of the above):

1. **Break what you know by hand.** You know that the registers are alike. A tool has to rediscover it from clauses, and may fail if your encoding hides it.
2. **Use first-use order, and put the most constrained things first.**
3. **Use one order for everything.** If you sort registers one way and stack slots another, prove that both can hold together, or let a tool with proof output do it.
4. **Leave it out if you expect *sat*,** or run both versions side by side.
5. **Don't bother for tiny groups.** Swapping two operands gives two copies, so at best it halves the assignments to consider. [[Bit-Vector Solving and Bit-Blasting|Normalizing the terms]] is the better tool there.

---

## ***Where It Is Now***

---

*As of December 26, 2026. Static breaking with short clauses is the state of the art for general solving, proofs come with it, and for graph problems the dynamic route leads.*

**The 2026 SAT Competition** ([slides](https://satcompetition.github.io/2026/downloads/satcomp26slides.pdf)):

| Ranking | Winner | Solved | Second | Solved |
|---|---|---|---|---|
| Main, all | satsuma-iter+kissat | 276 | Kissat-MAB-HyPre | 255 |
| Main, *unsat* | satsuma-iter+kissat | 149 | Kissat-MAB-HyPre-V2 | 121 |
| Main, *sat* | satsuma-iter+aekissat-mab | 136 | Kissat-MAB-HyPre | 134 |

- **Read it by row.** The lead is 28 problems on *unsat* and 2 on *sat*. (On *sat*, Lymphosat solved 146, in a separate category for solvers written by language models.) Corrections published later touched only third places ([site](https://satcompetition.github.io/2026/)).
- **Two satsuma teams, two philosophies.** The winner (Anders and Codel) runs the loop with short clauses and writes SR proofs. A second entry, Satsuma-Lex+Kissat, keeps lex-leader constraints and writes VeriPB proofs ([solver descriptions](https://repositum.tuwien.at/bitstream/20.500.12708/232006/2/Fazekas-2026-Proceedings%20of%20SAT%20Competition%202026%20%20Solver%20and%20Benchmark%20De...-vor.pdf)).
- **Lex-leader isn't obsolete.** Within satsuma it still does better on pigeonhole in a binary encoding and on Ramsey problems. In the January paper it was ahead of one-shot fixing on *unsat*, and lost the most on *sat* ([Orbitopal Fixing in SAT](https://arxiv.org/html/2601.16855v1)).
- **Graph search.** For SMS, a 2026 study split hard problems into many smaller ones for parallel solving. The best way cut total time by 2 to 10 times ([CP 2026](https://drops.dagstuhl.de/storage/00lipics/lipics-vol379-cp2026/LIPIcs.CP.2026.33/LIPIcs.CP.2026.33.pdf)).
- **Hand-made breaking still carries results in mathematics.** Tarski's "high school algebra" laws don't imply every true identity about sums, products and powers. In August, Subercaseaux and Przybocki showed that the smallest structure proving this for Wilkie's identity has 12 elements. For size 10, lex-leader constraints on the interchangeable elements took the run from 1,844 to 66 seconds ([arXiv](https://arxiv.org/html/2608.08421)).

---

## ***Trade-offs & Open Problems***

---

*Breaking more is not always better, and the best tool so far can't say in advance whether it will pay off.*

| Choice | For | Against |
|---|---|---|
| Lex-leader constraints | Work for any symmetry, strong on *unsat* | Long, need helper variables, hurt *sat* most |
| Fixing (units) | Formula gets smaller, short proofs | Only for certain shapes |
| SST cuts (binary) | Any orbit, no helpers | Weaker per symmetry |
| Dynamic breaking | Can be complete, nothing up front | Tied to one solver, costs time during search |
| By hand, in the encoding | Uses what you know | Easy to get wrong, no proof |

- **Satisfiable formulas.** All variants in the January 2026 paper lost some of them. Its authors blame part of that on satsuma's own simplification, not on the breaking. satsuma's losses against plain Kissat on the 2024 set were "predominantly on satisfiable instances".
- **The order of steps changes the result.** Adding a clause can destroy a symmetry that would have been worth more. The authors of the loop call it "inherently non-confluent", and ask for a theory of when repeating helps.
- **Rows and columns.** The theory says a perfect cheap predicate is unlikely. How good a cheap one can be is open.
- **Lost symmetry.** Translation to clauses can hide symmetries that were plain in the source problem. Cardinality constraints are a typical case. One proposal is to let the user hand over a graph of the original problem along with the formula.
- **Symmetry of parts.** A formula can become symmetric only after some choices have been made. Static tools don't see that.
- **Small and many.** Verification queries are often small and incremental. Added symmetry clauses stay behind when the next assertion comes, and that assertion may not be symmetric. A clause that was "without loss of generality" for the first query can then be wrong for the second. (This is my inference from the definition. I found no solver documentation that treats it.)

---

## ***Resources***

---

*Start with the SAT 2026 paper for the current method and the BreakID chapter for the classical one. The complexity papers explain why nobody has a perfect answer.*

**Finding and breaking**

- Luks and Roy, [The Complexity of Symmetry-Breaking Formulas](https://ix.cs.uoregon.edu/~luks/symmetry.pdf): even *testing* whether an assignment is the lex-leader is coNP-complete.
- Aloul, Markov, Sakallah, [Shatter](https://web.eecs.umich.edu/~imarkov/pubs/conf/dac03-shatter.pdf) (DAC 2003); the [IJCAI 2003](https://web.eecs.umich.edu/~imarkov/pubs/conf/ijcai03-symbrk.pdf) and [2006 journal](https://web.eecs.umich.edu/~imarkov/pubs/jour/tc06-sym.pdf) versions.
- Katebi, Sakallah, Markov, [Symmetry and Satisfiability: An Update](https://web.eecs.umich.edu/~imarkov/pubs/conf/sat10-sym.pdf): how much symmetry real formulas have.
- Devriendt, [Exploiting Symmetry in Model Expansion for Predicate and Propositional Logic](https://lirias.kuleuven.be/retrieve/440155) (KU Leuven, 2017): the thesis with the full account of BreakID, first published with Bogaerts, Bruynooghe and Denecker at SAT 2016.
- Anders, Brenner, Rattan, [Satsuma: Structure-Based Symmetry Breaking in SAT](https://www.jair.org/index.php/jair/article/download/18744/27261/52402) (JAIR 2026).
- Anders, Codel, Heule, [Orbitopal Fixing in SAT](https://arxiv.org/html/2601.16855v1) (January 2026) and [Simplify, Order, Break, Repeat](https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.4/LIPIcs.SAT.2026.4.pdf) (SAT 2026).
- Kaibel, Peinhardt, Pfetsch, [Orbitopal Fixing](https://arxiv.org/abs/math/0611531v5): the original, for integer programs.

**Graph programs and preprocessing**

- Anders, Schweitzer, Stieß, [Engineering a Preprocessor for Symmetry Detection](https://arxiv.org/pdf/2302.06351): timings of saucy, Traces, bliss and dejavu on SAT graphs.
- Anders, [SAT Preprocessors and Symmetry](https://arxiv.org/pdf/2205.12799): which simplifications keep symmetry.

**During the search**

- Devriendt, [slides on static and dynamic symmetry handling](https://www.birs.ca/cmo-workshops/2018/18w5208/files/DevriendtJo.pdf).
- Metin and others, [CDCLSym](https://link.springer.com/chapter/10.1007/978-3-319-89960-2_6) (TACAS 2018).
- Kirchweger, Szeider, [SAT Modulo Symmetries for Graph Generation and Enumeration](https://repositum.tuwien.at/bitstream/20.500.12708/208555/1/Kirchweger-2024-ACM%20Transactions%20on%20Computational%20Logic-vor.pdf) (2024).

**Limits and proofs**

- Anders, Brenner, Rattan, [The Complexity of Symmetry Breaking Beyond Lex-Leader](https://arxiv.org/html/2407.04419v1) (CP 2024).
- Kołodziejczyk, Thapen, [on symmetry breaking and proof systems](https://arxiv.org/pdf/2406.13657).
- [Faster Certified Symmetry Breaking Using Orders With Auxiliary Variables](https://arxiv.org/html/2511.16637v1) (AAAI 2026).

---

## ***Related Notes***

---

*The solver behind the preprocessor, the proof formats that make it trustworthy, and the compiler problems with interchangeable parts.*

- [[CDCL SAT Solving]]: the search that all this feeds.
- [[Proof Complexity for Solver Builders]]: why pigeonhole and parity are hopeless without help.
- [[Clausal Proof Checking for SAT]] and [[Pseudo-Boolean Proof Logging]]: SR and dominance in detail.
- [[Exact Logic Synthesis]]: hand-written symmetry rules in a real tool.
- [[Register Allocation]], [[Stack Frame Layout and Slot Coloring]] and [[Instruction Scheduling]]: coloring and scheduling with interchangeable resources.
- [[Superoptimization]] and [[Program Synthesis]]: canonical forms as symmetry breaking for programs.
- [[MaxSAT Algorithms]]: optimization on top of SAT, where every improvement step has the same copies.
- [[SMT Quantifier Instantiation and Triggers]] and [[Linear Arithmetic in SMT Solvers]]: the theories around the Boolean core.
- [[Symmetry Reduction]] (planned): the same idea for states of a model checker.
- [[Partial Order Reduction]]: skipping reorderings instead of renamings.
- [[XOR and Algebraic Reasoning in Solvers]]: the direct way to handle parity, by solving the equations.
