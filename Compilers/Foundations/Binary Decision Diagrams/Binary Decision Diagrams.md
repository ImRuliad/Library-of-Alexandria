---
tags:
  - compilers
  - foundations
  - data-structures
  - boolean-functions
  - bdd
  - zdd
  - model-checking
  - logic-synthesis
  - points-to-analysis
  - set-theoretic-types
status: complete
sources:
  - https://apps.dtic.mil/sti/pdfs/ADA470446.pdf
  - https://apps.dtic.mil/sti/tr/pdf/ADA253822.pdf
  - https://kilthub.cmu.edu/articles/journal_contribution/Graph-Based_Algorithms_for_Boolean_Function_Manipulation/6622400
  - https://eprints.lib.hokudai.ac.jp/repo/huscap/all/53121/201309111118.pdf
  - https://eccc.weizmann.ac.il/report/1998/001/download
  - https://researchr.org/publication/Rudell93
  - https://lics.siglog.org/1990/BurchClarkeMcMillan-Symbolicmodelchecki.html
  - https://plg.uwaterloo.ca/~olhotak/pubs/pldi03.pdf
  - https://suif.stanford.edu/~jwhaley/papers/pldi04.pdf
  - https://www.doc.ic.ac.uk/~livshits/papers/abstracts/pods05.abstract.html
  - https://yanniss.github.io/doop-oopsla09prelim.pdf
  - https://elixir-lang.org/blog/2025/12/02/lazier-bdds-for-set-theoretic-types/
  - https://arxiv.org/pdf/2611.09927
  - https://research.utwente.nl/en/publications/sylvan-multi-core-decision-diagrams/
  - https://sylvan.readthedocs.io/
  - https://arxiv.org/abs/2104.12101v5
  - https://arxiv.org/abs/2505.11229v1
  - https://link.springer.com/chapter/10.1007/978-3-031-57256-2_13
  - https://pypi.org/project/oxidd
  - https://arxiv.org/pdf/1107.0020
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Shannon Expansion and Decision Trees|Shannon Expansion and Decision Trees]]
    - [[#Ordering and Reduction Give a Canonical Form|Ordering and Reduction Give a Canonical Form]]
    - [[#Worked Example: Reducing a Decision Tree|Worked Example: Reducing a Decision Tree]]
    - [[#Variable Ordering Decides Everything|Variable Ordering Decides Everything]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Apply, ITE and the Two Hash Tables|Apply, ITE and the Two Hash Tables]]
    - [[#Complement Edges|Complement Edges]]
    - [[#Restrict, Quantify and the Relational Product|Restrict, Quantify and the Relational Product]]
    - [[#Dynamic Reordering and Sifting|Dynamic Reordering and Sifting]]
    - [[#Zero-Suppressed BDDs|Zero-Suppressed BDDs]]
    - [[#BDDs in Model Checking and Logic Synthesis|BDDs in Model Checking and Logic Synthesis]]
    - [[#BDDs in Program Analysis: Paddle and bddbddb|BDDs in Program Analysis: Paddle and bddbddb]]
    - [[#BDDs for Types: Lazy BDDs and BDTs|BDDs for Types: Lazy BDDs and BDTs]]
    - [[#Variants at a Glance|Variants at a Glance]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A binary decision diagram stores a Boolean function as a shared graph of if-then-else tests on variables taken in a fixed order. With that order fixed and duplicates merged, every function has exactly one diagram, so equality is a pointer comparison and most operations cost time proportional to the graph sizes. The catch is the order: a good one keeps the graph small, a bad one makes it exponential.*

- **The structure.** A **reduced ordered BDD** (ROBDD, usually just "BDD") is a DAG with two leaves, 0 and 1. Each inner node tests one variable and has a low (variable = 0) and high (variable = 1) child. Variables appear in the same order on every path, no node has identical children, and no two nodes are identical ([Bryant 1986](https://apps.dtic.mil/sti/pdfs/ADA470446.pdf)).
- **Why it matters.** Under those rules each function has one diagram, up to isomorphism (Bryant's Theorem 1). Checking that two circuits, two sets of states or two types are equal becomes "are these the same node?". Combining two diagrams with AND, OR or XOR costs $O(|G_1| \cdot |G_2|)$.
- **The catch.** Size depends on the variable order. Bryant's own example $x_1x_2 + x_3x_4 + x_5x_6$ needs 8 vertices in one order and 16 in another, and the gap grows exponentially with $n$. Some functions, like the middle bits of an integer multiplier, are exponential in every order ([Bryant 1992 survey](https://apps.dtic.mil/sti/tr/pdf/ADA253822.pdf)). Finding a good order is NP-hard ([Sieling 1998](https://eccc.weizmann.ac.il/report/1998/001/download), citing Bollig and Wegener 1996).
- **Where compilers meet them.** BDDs drove [[Symbolic Model Checking|symbolic model checking]] and the 1990s logic-synthesis tools behind [[Logic Equivalence Checking]] and [[Don't-Cares and Boolean Relations]]. In program analysis they powered context-sensitive [[Pointer and Alias Analysis]] (Paddle, bddbddb) until plain Datalog engines overtook them. In type checkers, CDuce and Elixir store [[Set-Theoretic Types]] as (lazy) BDDs.
- **In December 2026.** Elixir 1.20 checks every program with "lazier" BDDs; Laurent and Nguyễn's OOPSLA 2026 paper argues for unshared binary decision *trees* in type checkers; OxiDD 0.13.0 (September 2026) ships BDDs, complement-edge BDDs and ZDDs from Rust and Python; Adiar pushes BDDs into external memory. SAT on [[Logic Synthesis with And-Inverter Graphs|AIGs]] has replaced BDDs as the default engine for large hardware.

---

## ***The Problem***

---

*Many compiler and verification questions are questions about Boolean functions or finite sets: "are these two circuits equal?", "which states can this machine reach?", "which objects can this pointer hold in this calling context?", "is this type empty?". Truth tables and clause lists either explode or make equality expensive. BDDs give a representation where many of these questions are cheap.*

Consider the straightforward options for a function of $n$ inputs:

| Representation | Size | Equality test | AND / OR | Satisfiability |
|---|---|---|---|---|
| Truth table | always $2^n$ | linear in the table | linear in the table | linear in the table |
| CNF (clauses) | often small | coNP-hard | AND is cheap, OR is not | NP-complete (a SAT call) |
| DNF (sum of products) | often small | coNP-hard | OR is cheap, AND multiplies terms | easy |
| Circuit / [[Logic Synthesis with And-Inverter Graphs|AIG]] | small | needs a SAT call | constant (add a gate) | needs a SAT call |
| ROBDD | small for many practical functions, exponential for some | constant (same node?) | $O(\lvert G_1\rvert \cdot \lvert G_2\rvert)$ | constant (is it the 0 leaf?) |

Bryant's point was that "by restricting the representation, Boolean manipulation becomes much simpler computationally" ([1992 survey](https://apps.dtic.mil/sti/tr/pdf/ADA253822.pdf)). You pay once, while building the diagram; afterwards equality, tautology and satisfiability are free, and counting solutions is linear. That trade is right when you build a function once and ask many questions about it, or when you repeat an operation to a fixed point, as reachability and points-to analysis do.

The same need shows up outside hardware. A context-sensitive pointer analysis of a large Java program has "over $10^{14}$ contexts" even after collapsing recursion ([Lam et al., PODS 2005](https://www.doc.ic.ac.uk/~livshits/papers/abstracts/pods05.abstract.html)). No explicit table holds that, but the facts for different contexts are mostly the same, and a BDD stores shared structure once.

---

## ***Foundations***

---

*Three ideas carry everything: Shannon expansion splits a function on one variable, a fixed variable order plus two reduction rules makes the diagram canonical, and the order decides whether the diagram is small.*

### Shannon Expansion and Decision Trees

*Any Boolean function splits into the case where a variable is 0 and the case where it is 1. Applying the split recursively gives a binary decision tree; sharing equal subtrees turns the tree into a DAG.*

For a function $f$ and variable $x$, write $f|_{x=0}$ and $f|_{x=1}$ for the **cofactors**: $f$ with $x$ fixed. Shannon's expansion says

$$
f = \bar{x} \cdot f|_{x=0} \;+\; x \cdot f|_{x=1}
$$

In plain English: to evaluate $f$, look at $x$, then evaluate whichever cofactor applies. Expanding on $x_1$, then each cofactor on $x_2$, and so on, gives a full decision tree with $2^n$ leaves. That tree is no better than a truth table. The gain comes from noticing that many subtrees compute the same function and storing each one once.

### Ordering and Reduction Give a Canonical Form

*Fix a variable order and apply two rules until nothing changes. What remains is the unique smallest diagram for that function and that order.*

Bryant's 1986 definitions ([IEEE TC C-35(8), pp. 677-691](https://apps.dtic.mil/sti/pdfs/ADA470446.pdf)):

- **Ordered.** Along every path from the root, variable indices strictly increase. No variable is tested twice.
- **Reduced.** (1) No node has `low == high` (the test would be pointless, so delete the node). (2) No two distinct nodes have the same variable, the same low child and the same high child (merge them).

**Theorem (canonicity).** For a fixed order, each Boolean function has exactly one reduced ordered diagram up to isomorphism, and any other ordered diagram for it has more vertices.

The practical consequence is that a BDD library keeps every node in one hash table keyed by `(var, low, high)` and never creates a duplicate. Then two functions are equal exactly when they are the same pointer, a tautology is the pointer to leaf 1, and an unsatisfiable function is the pointer to leaf 0.

### Worked Example: Reducing a Decision Tree

*Taking $f = (x_1 \wedge x_2) \vee x_3$ from a 7-test tree down to a 3-node BDD shows both reduction rules at work.*

The full tree on order $x_1 < x_2 < x_3$ has 7 tests and 8 leaves. Reduce it:

1. The leaves collapse to two nodes, `0` and `1`.
2. Every $x_3$ test has low = `0`, high = `1`, so all four are the same node $x_3$ (merge rule).
3. Under $x_1 = 0$ the $x_2$ test leads to $x_3$ on both sides, so it is deleted (redundant-test rule).
4. Under $x_1 = 1$ the $x_2$ test has low = $x_3$, high = `1`, so it stays.

The result has three tests. Dashed edges are the low (0) branch.

```mermaid
flowchart TD
    x1((x1)) -.->|0| x3((x3))
    x1 -->|1| x2((x2))
    x2 -.->|0| x3
    x2 -->|1| one[1]
    x3 -.->|0| zero[0]
    x3 -->|1| one
```

The node for $x_3$ is shared by two parents: it is the function "$x_3$", which both "$x_1 = 0$" and "$x_1 = 1, x_2 = 0$" reduce to.

### Variable Ordering Decides Everything

*The same function can have a linear diagram in one order and an exponential one in another, and some functions are exponential in every order. This is the single biggest practical fact about BDDs.*

Bryant's example ([1986](https://apps.dtic.mil/sti/pdfs/ADA470446.pdf)):

| Function | Order | Vertices (incl. 2 leaves) |
|---|---|---|
| $x_1x_2 + x_3x_4 + x_5x_6$ | $x_1, x_2, x_3, x_4, x_5, x_6$ | 8 |
| the same function | $x_1, x_3, x_5, x_2, x_4, x_6$ | 16 |
| $x_1x_2 + \dots + x_{2n-1}x_{2n}$ | pairs adjacent | $2n + 2$ |
| the same with pairs split | all first halves, then second halves | exponential in $n$ |

Why: read the variables in order and ask how many different "remaining functions" can be pending at each level. With pairs adjacent, the diagram only has to remember "already true" or "waiting for this pair's second bit". With pairs split, it has to remember which of the first halves were 1, which is $2^n$ possibilities. Bryant compared this to a bit-serial processor: the number of nodes at a level is the number of distinct states it needs.

Known size facts ([1992 survey](https://apps.dtic.mil/sti/tr/pdf/ADA253822.pdf)):

- **Symmetric functions** are between linear (parity, $2n + 1$ vertices) and quadratic.
- **Integer addition** is linear with the operand bits interleaved and exponential with one operand's bits all before the other's.
- **Integer multiplication** is exponential in every order: "the middle two outputs of an n-bit multiplier have exponential OBDD representations" (Bryant 1991). [[CDCL SAT Solving|SAT solvers]] struggle with multipliers too, for a different reason; see [[Bit-Vector Solving and Bit-Blasting]].
- **Finding the best order** is hard. The decision version of OBDD minimization is NP-complete (Bollig and Wegener, IEEE TC 45, 1996), and exact algorithms are exponential ([Sieling, ECCC 1998](https://eccc.weizmann.ac.il/report/1998/001/download)).

The rule of thumb that follows: put variables that interact close together in the order, and put "control" variables that select between cases near the top.

---

## ***How We Got Here***

---

*Decision diagrams existed before 1986; Bryant's paper made them a practical data structure with a fixed order, reduction rules and efficient algorithms. Then came engineering (hash tables, complement edges, reordering), killer applications in hardware verification, variants for sets, and a detour into program analysis and type checking.*

```mermaid
timeline
    1938 : Shannon studies Boolean function manipulation
    1978 : Akers, binary decision diagrams
    1986 : Bryant, ordered BDDs, canonical form, Apply
    1990 : Brace, Rudell and Bryant, efficient BDD package
         : Burch, Clarke, McMillan, Dill, Hwang, symbolic model checking
    1993 : Rudell, dynamic reordering (sifting)
         : Minato, zero-suppressed BDDs
    2003 : Berndl et al., points-to analysis using BDDs
    2004 : Whaley and Lam, bddbddb (PLDI best paper)
         : Frisch, BDDs with lazy unions for CDuce types
    2009 : Doop beats BDD-based Paddle with plain Datalog
    2015 : Sylvan, multi-core decision diagrams
    2024 : OxiDD in Rust
    2025 : Elixir, lazier BDDs for set-theoretic types
    2026 : Laurent and Nguyen, implementing set-theoretic types
```

| Year | Who | What changed |
|---|---|---|
| 1938 | Shannon | Systematic Boolean function manipulation; the expansion every BDD algorithm uses ([Minato 2013](https://eprints.lib.hokudai.ac.jp/repo/huscap/all/53121/201309111118.pdf)). |
| 1978 | Akers | "Binary decision diagrams", IEEE Transactions on Computers ([cited by Minato 2013](https://eprints.lib.hokudai.ac.jp/repo/huscap/all/53121/201309111118.pdf)). |
| 1986 | Bryant | Fixed order + reduction = canonical form; Apply in $O(\lvert G_1\rvert \lvert G_2\rvert)$; ALU verification up to 64 bits on a VAX 11/780 in 95.8 CPU minutes, with the equality graph at 2,897 vertices ([IEEE TC](https://apps.dtic.mil/sti/pdfs/ADA470446.pdf)). Minato calls it "the epoch-making paper". |
| 1990 | Brace, Rudell, Bryant | "Efficient implementation of a BDD package" (DAC '90, pp. 40-45): one unique table, a computed cache and complement edges, the design nearly every later package copies (cited in [Bryant 1992](https://apps.dtic.mil/sti/tr/pdf/ADA253822.pdf) and [Minato 2013](https://eprints.lib.hokudai.ac.jp/repo/huscap/all/53121/201309111118.pdf)). |
| 1990 | Burch, Clarke, McMillan, Dill, Hwang | "Symbolic model checking: $10^{20}$ states and beyond" (LICS 1990, pp. 428-439): states represented symbolically with BDDs; LICS Test-of-Time Award 2010 ([LICS](https://lics.siglog.org/1990/BurchClarkeMcMillan-Symbolicmodelchecki.html)). |
| 1993 | Rudell | "Dynamic variable ordering for ordered binary decision diagrams" (ICCAD 1993, pp. 42-47): sifting ([researchr](https://researchr.org/publication/Rudell93)). |
| 1993 | Minato | Zero-suppressed BDDs for sets of combinations (DAC '93, pp. 272-277). |
| 1996 | Bollig, Wegener | Improving a variable order is NP-complete. |
| 2003 | Berndl, Lhoták, Qian, Hendren, Umanee | Points-to analysis for Java in BDDs; 38 MB vs 244 MB for a hand-coded solver on jEdit ([PLDI 2003](https://plg.uwaterloo.ca/~olhotak/pubs/pldi03.pdf)). |
| 2004 | Whaley, Lam | Cloning-based context-sensitive pointer analysis with BDDs; bddbddb compiles Datalog to BDD operations ([PLDI 2004](https://suif.stanford.edu/~jwhaley/papers/pldi04.pdf)). |
| 2004 | Frisch | BDDs with lazy unions for CDuce's types ([as credited by Elixir](https://elixir-lang.org/blog/2025/12/02/lazier-bdds-for-set-theoretic-types/)). |
| 2009 | Bravenboer, Smaragdakis | Doop: plain Datalog over B-trees, "more than 15x faster" than BDD-based Paddle ([OOPSLA 2009](https://yanniss.github.io/doop-oopsla09prelim.pdf)). |
| 2009 onward | Knuth; Minato's group | TAOCP's BDD section (2009) popularizes ZDDs and the Simpath algorithm; frontier-based search for graph enumeration ([Minato 2013](https://eprints.lib.hokudai.ac.jp/repo/huscap/all/53121/201309111118.pdf)). |

---

## ***How It Works***

---

*A BDD package is a hash table of nodes plus a cache of results, and almost every operation is one recursive pattern: split on the top variable, recurse on both cofactors, look the answer up before computing it, and build the result node through the hash table.*

### Apply, ITE and the Two Hash Tables

*Every binary operation follows Shannon expansion in lockstep on both arguments. Two tables make it polynomial: a unique table keeps results canonical, a computed table stops repeated work.*

Bryant's **Apply** combines $f$ and $g$ with any binary operator $\odot$. Let $x$ be the earlier of the two top variables:

$$
f \odot g \;=\; \bar{x}\cdot\big(f|_{x=0} \odot g|_{x=0}\big) \;+\; x\cdot\big(f|_{x=1} \odot g|_{x=1}\big)
$$

In plain English: split both functions on the same variable, combine the matching halves, and glue the two results back under a node for $x$. A cofactor on a variable that a diagram doesn't test at its root is just the diagram itself, so the recursion is cheap to set up.

```text
apply(op, f, g):
    if terminal_case(op, f, g): return it          # e.g. AND(0, _) = 0
    if (op, f, g) in computed: return computed[(op, f, g)]
    x  = min(top_var(f), top_var(g))
    lo = apply(op, f|x=0, g|x=0)
    hi = apply(op, f|x=1, g|x=1)
    r  = lo if lo == hi else unique.get_or_create(x, lo, hi)
    computed[(op, f, g)] = r
    return r
```

- **Unique table.** `get_or_create(x, lo, hi)` returns the existing node if one matches, so the result is reduced as it is built.
- **Computed table (operation cache).** Each pair of subgraphs is combined at most once, which gives the $O(\lvert G_1\rvert \cdot \lvert G_2\rvert)$ bound. Bryant reported 40-50% cache hit rates and controlling-value shortcuts in about 10% of calls ([1986](https://apps.dtic.mil/sti/pdfs/ADA470446.pdf)). The bound is tight: the result can have about $\tfrac12 \lvert G_1\rvert \lvert G_2\rvert$ vertices.
- **ITE.** Packages descended from Brace, Rudell and Bryant implement one ternary operator, $\mathrm{ite}(f, g, h) = f \cdot g + \bar{f} \cdot h$, and express the binary ones through it ($f \wedge g = \mathrm{ite}(f, g, 0)$, $\neg f = \mathrm{ite}(f, 0, 1)$). One cache then serves all operators.

Real caches are lossy (fixed size, overwrite on collision) and nodes are reference-counted or garbage-collected, because a long computation creates and discards millions of intermediate nodes.

### Complement Edges

*Marking an edge as "negated" lets $f$ and $\neg f$ share one graph, makes negation constant time and roughly halves memory on many workloads, at the price of a normalization rule.*

With complement edges (Bryant's survey calls them "complement arcs", citing Brace et al. 1990), a pointer carries one extra bit meaning "the function below, negated". Only one leaf is needed. Canonicity needs a convention, typically that the high edge of every node is never complemented; a node that would violate it is stored with the complement pushed to its parent. OxiDD ships both plain BDDs and complement-edge BDDs (BCDDs) and measures them separately: the BCDD variant was its fastest single-threaded engine on 15-Queens ([OxiDD, TACAS 2024](https://link.springer.com/chapter/10.1007/978-3-031-57256-2_13)).

### Restrict, Quantify and the Relational Product

*Fixing a variable, projecting a variable away and composing a relation with a set are the operations analyses actually use. The last one, done in a single pass, is what made symbolic model checking and BDD points-to analysis fast.*

- **Restrict** $f|_{x=c}$: one traversal, linear in the graph ([1992 survey](https://apps.dtic.mil/sti/tr/pdf/ADA253822.pdf)).
- **Existential quantification** $\exists x.\, f = f|_{x=0} \vee f|_{x=1}$, and universal with $\wedge$. Quantifying one variable is quadratic in the worst case; a set of variables is done in one recursive pass.
- **Satisfying-assignment count** is linear: count paths to leaf 1, weighting each skipped level by 2.
- **Relational product** $\exists \vec{y}.\,(R(\vec{x},\vec{y}) \wedge S(\vec{y},\vec{z}))$: join two relations and project out the shared columns. Doing the AND and the $\exists$ together avoids building the large intermediate conjunction. Berndl et al. call it `relprod`, followed by `replace` to rename the result's variables back into the domain a later step expects ([PLDI 2003](https://plg.uwaterloo.ca/~olhotak/pubs/pldi03.pdf)).

**Relations as BDDs.** Number the elements of each finite domain (states, variables, heap sites, contexts) and write each number in binary. A relation over $k$ domains becomes a Boolean function over all their bits: true exactly for the tuples in the relation. Union is OR, intersection is AND, join-and-project is the relational product. This is the encoding bddbddb uses for Datalog ([PODS 2005](https://www.doc.ic.ac.uk/~livshits/papers/abstracts/pods05.abstract.html)).

### Dynamic Reordering and Sifting

*Because a good order is hard to know in advance, packages change it on the fly by swapping adjacent levels, which is a cheap local operation.*

Swapping two adjacent variables rewrites only the nodes on those two levels; everything above and below keeps its identity. **Sifting** (Rudell, ICCAD 1993) uses that: take one variable at a time, move it through every position by adjacent swaps while watching the total node count, and leave it where the count was smallest. It is a heuristic, consistent with the NP-hardness above, and it costs time: OxiDD's 2024 paper lists sifting as future work, offering level swaps and static orders only ([TACAS 2024](https://link.springer.com/chapter/10.1007/978-3-031-57256-2_13)).

Static orders still matter. For ALU verification Bryant found the best order put control inputs and carry first, then data bits interleaved from least to most significant ([1986](https://apps.dtic.mil/sti/pdfs/ADA470446.pdf)); Berndl et al. found that putting program variables before heap sites, not interleaved, cut `relprod` from about 4.2 s to under 0.5 s per call, and that the library's default order could not finish real benchmarks at all ([PLDI 2003](https://plg.uwaterloo.ca/~olhotak/pubs/pldi03.pdf)).

### Zero-Suppressed BDDs

*ZDDs change one reduction rule so that variables absent from most solutions cost nothing. That suits sets of sparse combinations: sets of paths, item sets, cubes.*

A plain BDD deletes a node whose two edges agree, so a variable that "doesn't matter" disappears. A **ZDD** instead deletes a node whose **1-edge points to the 0 leaf**, so a variable that is "always 0" disappears ([Minato 2013](https://eprints.lib.hokudai.ac.jp/repo/huscap/all/53121/201309111118.pdf)):

| | BDD reduction | ZDD reduction |
|---|---|---|
| Delete node when | low == high | high == 0 |
| Natural for | functions where many variables are irrelevant | sets of combinations where each item is usually absent |
| Leaves mean | false / true | empty family $\emptyset$ / family $\{\emptyset\}$ |

Minato's rule of thumb: if each item appears in about 1% of combinations, a ZDD can be up to about 100 times smaller than a BDD. ZDD operations are set-family operations (union, intersection, difference, `onset`, `offset`, `change`, `count`), and Knuth's "family algebra" adds product, quotient and remainder. Knuth's Simpath builds the ZDD of all paths between two vertices of a graph, which grew into frontier-based search for enumerating paths, cycles and spanning trees.

### BDDs in Model Checking and Logic Synthesis

*Symbolic model checking represents whole sets of states and the transition relation as BDDs and computes reachable states as a fixed point of relational products. Logic synthesis and equivalence checking used BDDs for canonical comparison and for computing don't-cares.*

With states encoded as bit vectors $\vec{x}$, a set of states $S(\vec{x})$ and a transition relation $T(\vec{x}, \vec{x}')$ are both BDDs. One step forward is the **image**:

$$
\mathrm{Img}(S)(\vec{x}') = \exists \vec{x}.\; S(\vec{x}) \wedge T(\vec{x}, \vec{x}')
$$

then rename $\vec{x}'$ back to $\vec{x}$ ([[Symbolic Model Checking]] covers partitioned relations, quantification scheduling and frontiers; [[Saturation and Decision Diagrams for State Spaces]] covers saturation). Reachability iterates $R_0 = I$, $R_{i+1} = R_i \vee \mathrm{Img}(R_i)$ until $R_{i+1} = R_i$, which is a pointer comparison. In plain English: start from the initial states, keep adding every state one step away, stop when nothing new appears. Burch et al. built CTL model checking, LTL satisfiability, observational equivalence and $\omega$-automata language containment on this machinery ([LICS 1990](https://lics.siglog.org/1990/BurchClarkeMcMillan-Symbolicmodelchecki.html)). Bryant's survey reports systems "with over $10^{20}$ states" analyzed this way ([1992](https://apps.dtic.mil/sti/tr/pdf/ADA253822.pdf)).

In synthesis the same survey lists equivalence checking of combinational and sequential circuits, design-error correction, test generation and **don't-care computation**. The vault's [[Don't-Cares and Boolean Relations]] note tells how global BDD don't-cares became windowed SAT, and [[Logic Equivalence Checking]] how BDD sweeping gave way to SAT sweeping on [[Logic Synthesis with And-Inverter Graphs|AIGs]]. On the verification side, [[Craig Interpolation in Synthesis and Verification]] covers interpolation-based model checking, which over-approximates images instead of computing them exactly as BDD reachability does.

### BDDs in Program Analysis: Paddle and bddbddb

*From 2003 to about 2009 BDDs were the way to make context-sensitive points-to analysis fit in memory, because the points-to facts of different calling contexts are mostly identical and BDDs share them. Plain Datalog engines with careful indexing then caught up and passed them.*

**Berndl et al. (PLDI 2003)** encoded a context-insensitive Andersen-style analysis for Java as BDD relations: `pointsTo` $\subseteq V \times H$ (variables × heap sites), assignment edges, and field load and store relations, solved by repeated `relprod` + `replace` + union until a fixed point, with an incremental version that propagates only new pairs (about 10x faster on jEdit). On their largest benchmark the BDD solver used 38 MB against 244 MB for the hand-coded SPARK solver, and solved configurations where SPARK ran out of 2 GB ([PLDI 2003](https://plg.uwaterloo.ca/~olhotak/pubs/pldi03.pdf)). Lhoták's later Paddle framework built on this.

**Whaley and Lam (PLDI 2004)** went context-sensitive by cloning: give every acyclic calling context its own copy of each method, then run a context-insensitive analysis over the expanded graph. The number of contexts explodes ("over $10^{14}$ contexts" in a typical large program), but the facts for most contexts are the same, and BDDs store the shared structure once. Their **bddbddb** tool stores program facts as relations, takes analyses written as Datalog queries and "translates database queries into optimized BDD programs": a join becomes a relational product, a projection an $\exists$, and a column change a rename ([PLDI 2004](https://suif.stanford.edu/~jwhaley/papers/pldi04.pdf); [PODS 2005](https://www.doc.ic.ac.uk/~livshits/papers/abstracts/pods05.abstract.html)). The vault's [[Taint Analysis]] and [[Reflection in Static Analysis]] notes cover analyses built on it.

**Then Doop (OOPSLA 2009).** Bravenboer and Smaragdakis wrote the same analyses in plain Datalog on a B-tree engine and reported Doop "more than 15x faster" than Paddle for 1-call-site sensitivity on DaCapo, scaling "to very precise analyses that are impossible with" Paddle and bddbddb, "with fairly routine data structures (plain B-trees)" ([OOPSLA 2009](https://yanniss.github.io/doop-oopsla09prelim.pdf)). Since then the mainstream is explicit Datalog (Doop, Soufflé), described in [[Pointer and Alias Analysis]] and [[Incremental Datalog and Differential Dataflow]]. The lesson: BDD compression is real, but it is hostage to variable order, and a good explicit engine with good indexes is easier to make fast predictably.

### BDDs for Types: Lazy BDDs and BDTs

*Set-theoretic type checkers need to decide whether a Boolean combination of type atoms is empty. They store each kind of type as a decision diagram over atoms, and the engineering question is how much laziness and sharing pays.*

In [[Set-Theoretic Types]] a type such as `(int or atom) and not 0` is a Boolean formula over atoms. Elixir stores each component as ([Elixir blog, Dec 2025](https://elixir-lang.org/blog/2025/12/02/lazier-bdds-for-set-theoretic-types/)):

```elixir
type bdd() = :top or :bottom or {type(), constrained :: bdd(), dual :: bdd()}
# meaning: (type and constrained) or (not type and dual)
```

Atoms are ordered by Elixir's term order, so this is an ordered diagram and duplicates are found as nodes are built. Intersections and differences are cheap, but "the BDD expansion grows exponentially in size on consecutive unions". The fix, credited to Alain Frisch's 2004 work for CDuce, is a **lazy union** branch:

```elixir
type lazy_bdd() = :top or :bottom or
  {type(), constrained :: lazy_bdd(), uncertain :: lazy_bdd(), dual :: lazy_bdd()}
# meaning: (type and constrained) or uncertain or (not type and dual)
```

Unions go into `uncertain` unexpanded. Elixir found that intersecting nodes with the same atom pushed unions back into the expanded form, so its "lazier" rules distribute the intersection to keep `U1 and U2` in the uncertain slot; after that "most projects now type check faster than in Elixir v1.18". A March 2026 update to the post removed the special cases for equal atoms because they slowed Elixir 1.20.

Laurent and Nguyễn's SSTT library takes another route: **binary decision trees** whose leaves can be lattice elements and whose identical subtrees are *not* forced to be shared ("variants of Reduced Ordered Binary Decision Diagrams"). Their measurements: hash-consing shared about 50% of nodes, but "the overhead caused by the look-up in memoization tables outweighs the benefits", costing 1.91x to 2.64x slowdowns without simplification; their default semantic simplification cost 1.56x to 1.76x over the ideal baseline; overall SSTT was 20%, 50% and 40% faster than CDuce on three corpora ([OOPSLA 2026](https://arxiv.org/pdf/2611.09927)). They also note that lazy BDDs give linear-time unions but make some operations, such as negation, more expensive.

### Variants at a Glance

*The decision-diagram family changes the leaves, the reduction rule or the sharing discipline to fit a workload.*

| Variant | Change from ROBDD | Typical use | Source in this note |
|---|---|---|---|
| Complement-edge BDD | negation bit on edges | general-purpose packages | Brace et al. 1990; OxiDD BCDD |
| ZDD | delete node when high = 0 | sparse set families, path enumeration | Minato 1993 |
| MTBDD | leaves hold values, not just 0/1 | functions with non-Boolean results | Sylvan, OxiDD |
| LDD (list DD) | multi-valued, list-shaped levels | symbolic model checking of integer vectors ([[Saturation and Decision Diagrams for State Spaces]]) | Sylvan |
| Lazy BDD | extra unexpanded-union branch | set-theoretic types (CDuce, Elixir) | Elixir 2025 |
| BDT (SSTT) | no forced sharing, lattice leaves | set-theoretic types | Laurent and Nguyễn 2026 |
| SDD | decomposition over a variable tree | knowledge compilation | Darwiche 2011 (via Minato 2013) |

---

## ***Where It Is Now***

---

*As of December 2026: BDDs are no longer the default engine for big hardware or for points-to analysis, but they are alive in type checkers, in model checking of systems with structure SAT handles poorly, and in a new generation of libraries built for multi-core and external memory.*

- **Type checkers (2025-2026).** Elixir 1.20 (June 2026) runs set-theoretic inference on every program on top of lazier BDDs ([Elixir blog](https://elixir-lang.org/blog/2025/12/02/lazier-bdds-for-set-theoretic-types/)); the post was revised in March 2026 to match the compiler. Laurent and Nguyễn's OOPSLA 2026 paper is the first detailed comparison of representations and argues against hash-consing in this setting ([arXiv 2611.09927](https://arxiv.org/pdf/2611.09927)).
- **Libraries.** OxiDD, a Rust framework for BDDs, complement-edge BDDs, ZDDs, MTBDDs and ternary DDs, reached 0.13.0 on its Python package on September 28, 2026 ([PyPI](https://pypi.org/project/oxidd); [TACAS 2024](https://link.springer.com/chapter/10.1007/978-3-031-57256-2_13)). In its 2024 benchmarks BuDDy was best overall single-threaded, OxiDD best on 15-Queens, and Sylvan scaled better at high thread counts. **Sylvan** (C, Lace work stealing; BDDs, MTBDDs, LDDs) remains the standard parallel package ([docs](https://sylvan.readthedocs.io/); [TACAS 2015](https://research.utwente.nl/en/publications/sylvan-multi-core-decision-diagrams/)).
- **External memory.** Adiar recasts Reduce and Apply as I/O-efficient sweeps so BDDs can outgrow RAM; it is 1.47x to 3.69x slower than CUDD and Sylvan on in-memory sizes, using "a fraction of the main memory" ([arXiv 2104.12101](https://arxiv.org/abs/2104.12101v5)). A 2025 preprint adds the relational product for model checking: about an order of magnitude slower than depth-first packages but "several orders of magnitude faster" than the older external-memory package CAL on large instances ([arXiv 2505.11229](https://arxiv.org/abs/2505.11229v1)).
- **Hardware.** Equivalence checking and logic optimization run on AIGs with SAT and simulation, keeping BDDs for small windows if at all (see [[Logic Equivalence Checking]], [[Don't-Cares and Boolean Relations]], [[Logic Synthesis with And-Inverter Graphs]]).
- **Program analysis.** Points-to analysis is written in explicit Datalog (Doop, Soufflé); BDD engines such as bddbddb are historical (see [[Pointer and Alias Analysis]]).

---

## ***Trade-offs & Open Problems***

---

*BDDs buy constant-time equality and cheap repeated queries with a size that is unpredictable and sometimes exponential. Every open problem is a version of "how do we keep the diagram small, or decide when not to use one".*

| Trade-off | Upside | Downside |
|---|---|---|
| Canonical form | equality, tautology, SAT are O(1); fixed points detect convergence by pointer | must build the whole function first |
| Fixed variable order | makes canonicity and Apply work | wrong order is exponential; best order NP-hard to find |
| Sharing via unique table | compresses huge relations (10^14 contexts) | hash lookups, poor cache locality; SSTT found sharing not worth it for types |
| Operation cache | polynomial Apply | memory; lossy caches recompute |
| Exact image computation | precise reachability | blow-up on datapaths; SAT-based methods such as interpolation scale further on many designs |
| Lazy unions | linear unions for types | negation and some checks cost more |

Open problems:

- **Ordering.** Sifting and its descendants are heuristics; machine-learned orderings have been tried ([Grumberg, Livne, Markovitch](https://arxiv.org/pdf/1107.0020)) but no method is reliable on arbitrary inputs. Bryant's multiplier bound means no ordering trick helps there.
- **Parallelism and memory.** Apply is a recursive, pointer-chasing algorithm. Sylvan and OxiDD show work stealing helps up to a point; OxiDD measured no parallel speedup on its verification benchmarks and was slower at 32 threads than at 16 ([TACAS 2024](https://link.springer.com/chapter/10.1007/978-3-031-57256-2_13)). Adiar trades speed for disk.
- **BDD vs SAT.** Deciding when a problem is "BDD-shaped" (lots of quantification or counting, moderate width) versus "SAT-shaped" is still done by engineers' judgment and portfolio tools.
- **Types.** Which representation suits which type workload (lazy BDDs, BDTs with simplification, hash-consed or not) is an open engineering question that Elixir's and SSTT's experience is only starting to answer.

---

## ***Resources***

---

*Start with Bryant's 1992 survey for the whole picture, then the 1986 paper for the proofs. For applications, read the model checking and points-to papers; for types, the Elixir post and Laurent and Nguyễn.*

- Randal E. Bryant, [Graph-Based Algorithms for Boolean Function Manipulation](https://apps.dtic.mil/sti/pdfs/ADA470446.pdf), IEEE Transactions on Computers C-35(8), 1986 (re-typeset edition with author notes; [CMU record](https://kilthub.cmu.edu/articles/journal_contribution/Graph-Based_Algorithms_for_Boolean_Function_Manipulation/6622400)).
- Randal E. Bryant, [Symbolic Boolean Manipulation with Ordered Binary Decision Diagrams](https://apps.dtic.mil/sti/tr/pdf/ADA253822.pdf), CMU-CS-92-160, 1992 (ACM Computing Surveys).
- Shin-ichi Minato, [Techniques of BDD/ZDD: Brief History and Recent Activity](https://eprints.lib.hokudai.ac.jp/repo/huscap/all/53121/201309111118.pdf), IEICE Trans. Inf. & Syst. E96-D(7), 2013.
- Detlef Sieling, [On the Existence of Polynomial Time Approximation Schemes for OBDD Minimization](https://eccc.weizmann.ac.il/report/1998/001/download), ECCC 1998 (for ordering hardness and Bollig-Wegener).
- Richard Rudell, [Dynamic variable ordering for ordered binary decision diagrams](https://researchr.org/publication/Rudell93), ICCAD 1993.
- Burch, Clarke, McMillan, Dill, Hwang, [Symbolic model checking: 10^20 states and beyond](https://lics.siglog.org/1990/BurchClarkeMcMillan-Symbolicmodelchecki.html), LICS 1990.
- Berndl, Lhoták, Qian, Hendren, Umanee, [Points-to Analysis using BDDs](https://plg.uwaterloo.ca/~olhotak/pubs/pldi03.pdf), PLDI 2003.
- John Whaley, Monica S. Lam, [Cloning-Based Context-Sensitive Pointer Alias Analysis Using Binary Decision Diagrams](https://suif.stanford.edu/~jwhaley/papers/pldi04.pdf), PLDI 2004.
- Lam, Whaley, Livshits et al., [Context-Sensitive Program Analysis as Database Queries](https://www.doc.ic.ac.uk/~livshits/papers/abstracts/pods05.abstract.html), PODS 2005.
- Martin Bravenboer, Yannis Smaragdakis, [Strictly Declarative Specification of Sophisticated Points-to Analyses](https://yanniss.github.io/doop-oopsla09prelim.pdf), OOPSLA 2009.
- José Valim, Guillaume Duboc, [Lazier Binary Decision Diagrams for set-theoretic types](https://elixir-lang.org/blog/2025/12/02/lazier-bdds-for-set-theoretic-types/), Dec 2025 (updated Mar 2026).
- Mickaël Laurent, Kim Nguyễn, [Implementing Set-Theoretic Types](https://arxiv.org/pdf/2611.09927), OOPSLA 2026.
- Tom van Dijk, Jaco van de Pol, [Sylvan: Multi-core Decision Diagrams](https://research.utwente.nl/en/publications/sylvan-multi-core-decision-diagrams/), TACAS 2015; [Sylvan docs](https://sylvan.readthedocs.io/).
- Sølvsten, van de Pol et al., [Efficient Binary Decision Diagram Manipulation in External Memory](https://arxiv.org/abs/2104.12101v5) (Adiar) and [Symbolic Model Checking in External Memory](https://arxiv.org/abs/2505.11229v1) (2025 preprint).
- Husung, Dubslaff, Hermanns, Köhl, [OxiDD: A Safe, Concurrent, Modular, and Performant Decision Diagram Framework in Rust](https://link.springer.com/chapter/10.1007/978-3-031-57256-2_13), TACAS 2024; [oxidd on PyPI](https://pypi.org/project/oxidd).

---

## ***Related Notes***

---

*Where BDDs are used, and what replaced them.*

- [[CDCL SAT Solving]]: the search-based alternative, which finds one solution instead of storing all.
- [[Set-Theoretic Types]]: lazy BDDs and BDTs as the representation of union, intersection and negation types.
- [[Bit-Vector Solving and Bit-Blasting]]: the circuit-to-SAT route, and multipliers as the shared hard case.
- [[Occurrence Typing and Narrowing]]: produces the union and negation types these diagrams store.
- [[Logic Equivalence Checking]]: BDDs as the first canonical equivalence checker, then BDD sweeping, then SAT.
- [[Don't-Cares and Boolean Relations]]: global BDD don't-cares and their windowed SAT successors.
- [[Logic Synthesis with And-Inverter Graphs]]: the non-canonical representation that displaced BDDs in synthesis.
- [[Symbolic Model Checking]]: CTL and reachability as BDD fixpoints, image computation, and where decision diagrams still win.
- [[Saturation and Decision Diagrams for State Spaces]]: multi-valued, list and set decision diagrams for concurrent models, and the saturation iteration order.
- [[Craig Interpolation in Synthesis and Verification]]: interpolation-based model checking as the alternative to exact BDD images.
- [[Pointer and Alias Analysis]]: the analyses Paddle and bddbddb computed, now done in explicit Datalog.
- [[Incremental Datalog and Differential Dataflow]]: today's Datalog engines for program analysis.
- [[Taint Analysis]] and [[Reflection in Static Analysis]]: analyses built on bddbddb's points-to results.
- [[MaxSAT Algorithms]]: BDD-based cardinality encodings.
- [[Pseudo-Boolean Proof Logging]]: BDDs as the bridge that turns pseudo-Boolean proofs into clausal ones.
- [[Dataflow Analysis]]: fixed points over lattices, the same iteration pattern as BDD reachability.
- [[Proof Complexity for Solver Builders]]: BDD operations as extended-resolution proofs, which can count when the order is right.
- [[XOR and Algebraic Reasoning in Solvers]]: parity as linear equations, and these diagrams as a way to justify each step in a proof.
