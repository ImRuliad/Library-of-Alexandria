---
tags:
  - compilers
  - hardware
  - eda
  - logic-synthesis
  - dont-cares
  - boolean-relations
  - sat
  - and-inverter-graphs
status: complete
sources:
  - https://si2.epfl.ch/demichel/publications/mcgraw/reductions/boolean.4.pdf
  - https://www2.eecs.berkeley.edu/Pubs/TechRpts/1989/ERL-89-88.pdf
  - https://www2.eecs.berkeley.edu/Pubs/TechRpts/1990/ERL-90-76.pdf
  - https://si2.epfl.ch/demichel/publications/archive/1991/91ILSW1-12.pdf
  - https://www.cs.upc.edu/%7Ejordicf/gavina/BIB/files/dac04.pdf
  - https://www.arxiv.org/pdf/0710.4695
  - https://people.eecs.berkeley.edu/~alanmi/publications/2005/tcad05_s&s.pdf
  - https://people.eecs.berkeley.edu/~alanmi/publications/2009/fpga09_mfs.pdf
  - https://people.eecs.berkeley.edu/~alanmi/publications/2017/iwls17_mfs.pdf
  - https://alcom.ee.ntu.edu.tw/assets/publications/iccad09-r2f.pdf
  - https://arxiv.org/pdf/2007.02579
  - https://people.eecs.berkeley.edu/~alanmi/publications/2024/tech24_resub.pdf
  - https://repositum.tuwien.at/bitstream/20.500.12708/191381/1/Reichl-2023-Circuit%20Minimization%20with%20QBF-Based%20Exact%20Synthesis-vor.pdf
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol305-sat2024/LIPIcs.SAT.2024.23/LIPIcs.SAT.2024.23.pdf
  - https://infosciences.epfl.ch/record/306591/files/DATE24.pdf
  - https://people.eecs.berkeley.edu/~alanmi/publications/2025/tcad25_seq.pdf
  - https://people.eecs.berkeley.edu/~alanmi/publications/2025/iwls25_dc.pdf
  - https://www.cse.cuhk.edu.hk/~byu/papers/C308-ASPDAC2026-DCLOG.pdf
  - https://ceur-ws.org/Vol-4228/short2.pdf
  - https://yosyshq.readthedocs.io/projects/yosys/en/0.40/cmd/abc.html
  - https://llvm.org/doxygen/InstCombineSimplifyDemanded_8cpp_source.html
  - https://people.eecs.berkeley.edu/~alanmi/publications
created: 2026-12-18
updated: 2026-12-19
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Where the Freedom Comes From|Where the Freedom Comes From]]
    - [[#The Formulas|The Formulas]]
    - [[#Worked Example: An Observability Don't-Care|Worked Example: An Observability Don't-Care]]
    - [[#Worked Example: A Controllability Don't-Care|Worked Example: A Controllability Don't-Care]]
    - [[#Why Don't-Cares Interact: Compatible ODCs|Why Don't-Cares Interact: Compatible ODCs]]
    - [[#Boolean Relations|Boolean Relations]]
    - [[#Worked Example: A Relation That Don't-Cares Cannot Express|Worked Example: A Relation That Don't-Cares Cannot Express]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Windows|Windows]]
    - [[#Care Sets: Simulate First, Then SAT|Care Sets: Simulate First, Then SAT]]
    - [[#Using the Care Set: Resubstitution and Interpolation|Using the Care Set: Resubstitution and Interpolation]]
    - [[#Simulation-Guided Synthesis|Simulation-Guided Synthesis]]
    - [[#Solving Boolean Relations|Solving Boolean Relations]]
    - [[#Don't-Cares Inside Rewriting and Mapping|Don't-Cares Inside Rewriting and Mapping]]
    - [[#Sequential Don't-Cares|Sequential Don't-Cares]]
    - [[#In the Tools: mfs, mfs2 and resub_core|In the Tools: mfs, mfs2 and resub_core]]
    - [[#The Compiler Parallels|The Compiler Parallels]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A gate inside a circuit is usually over-specified: some input combinations never reach it, and for others its output never reaches anything that matters. Those combinations are its don't-cares, and every serious logic optimizer exploits them to swap in a smaller function. A Boolean relation is the multi-output version: it says which combinations of several outputs are acceptable, which is strictly more freedom than per-output don't-cares can describe.*

- **Two sources of freedom.** *Controllability* (or satisfiability) don't-cares are input patterns a node never sees, because its fanins are correlated. *Observability* don't-cares are patterns where the node's value never changes any output. Together they form the node's **complete don't-care** set ([Mishchenko & Brayton, DATE 2005](https://www.arxiv.org/pdf/0710.4695)).
- **The rule.** Replacing a node's function $f$ by $g$ is safe exactly when they differ only inside the don't-care set: $f \oplus g \le \mathrm{DC}$ ([De Micheli, Boolean methods](https://si2.epfl.ch/demichel/publications/mcgraw/reductions/boolean.4.pdf)).
- **The catch.** Don't-cares of different nodes are not independent: using one node's freedom can use up another's. Classic tools fixed this with smaller *compatible* sets; modern ones apply each node's full set and recompute before moving on.
- **How they are computed now.** Not with BDDs over the whole circuit but per node inside a small **window**: random simulation finds most care patterns, a SAT solver enumerates the rest, and [[Craig Interpolation in Synthesis and Verification|Craig interpolation]] produces the new function. This is ABC's `mfs` family, run by default in Yosys's LUT flow (`dch -f; if; mfs2; lutpack`) ([FPGA 2009](https://people.eecs.berkeley.edu/~alanmi/publications/2009/fpga09_mfs.pdf); [Yosys abc docs](https://yosyshq.readthedocs.io/projects/yosys/en/0.40/cmd/abc.html)).
- **Relations are where the frontier is.** Solving a Boolean relation is a binate covering problem, harder than don't-care minimization ([Bañeres, Cortadella, Kishinevsky, DAC 2004](https://www.cs.upc.edu/%7Ejordicf/gavina/BIB/files/dac04.pdf)). TU Wien's eSLIM computes the relation of a multi-output window with incremental SAT and resynthesizes it exactly; on the IWLS 2023 functions it cut 11.75% of gates on average against 5.82% for ABC's `deepsyn` ([SAT 2024](https://drops.dagstuhl.de/storage/00lipics/lipics-vol305-sat2024/LIPIcs.SAT.2024.23/LIPIcs.SAT.2024.23.pdf)).
- **Late 2026.** Don't-cares are being pushed into rewriting databases, LUT decomposition, sequential optimization and ML-guided filtering. The open problem is cost: computing them can make a pass several times slower, and most cuts turn out to have none.

---

## ***The Problem***

---

*Local optimization looks at a gate in isolation, so it must preserve the gate's exact truth table. The surrounding circuit usually allows much more, but working out how much needs a global question about the whole design, which is exactly what scales badly.*

[[Logic Synthesis with And-Inverter Graphs]] rewrites small cuts of the graph, and each rewrite must keep the cut's function the same for every input pattern. That is safe but wasteful. Consider a node whose fanins are $a \wedge b$ and $a \vee b$: the pattern "first is 1, second is 0" can never happen, yet the rewrite still pays to get it right. Or a node that feeds an OR whose other input is 1 whenever this node would matter: its output is invisible in those cases, so its function there is irrelevant.

The freedom is real and large. Mishchenko and Brayton report that complete don't-cares contain about 20% more local don't-care minterms than the compatible sets used by Berkeley's SIS, and that exploiting them cut factored-form literals to 0.79 of the starting circuit on ITC'99, ISCAS and PicoJava designs with one pass ([DATE 2005](https://www.arxiv.org/pdf/0710.4695)). On mapped FPGA designs, don't-care resynthesis removed 45.0% of LUTs on academic benchmarks and 11.8% on industrial ones ([FPGA 2009](https://people.eecs.berkeley.edu/~alanmi/publications/2009/fpga09_mfs.pdf)).

Three things make this hard:

| Difficulty | Why it hurts |
|---|---|
| The question is global | Whether a pattern reaches a node depends on everything upstream; whether its value matters depends on everything downstream. |
| Freedoms interact | Changing node $x$ inside its don't-cares can change what is observable at node $y$, so the two sets cannot both be used blindly. |
| One output is not enough | When a window has several outputs, the allowed output *combinations* form a relation that per-output don't-cares cannot express, and solving it is harder. |

---

## ***Foundations***

---

*Don't-cares come from the environment (external), from correlated signals (controllability or satisfiability), and from masked signals (observability). The formulas are short; the art is in computing them locally and using them without conflicts.*

### Where the Freedom Comes From

| Kind | Meaning | Example |
|---|---|---|
| External controllability (input) DC | Input patterns the environment never produces | The inputs come from a one-hot decoder, so two of them are never 1 together |
| External observability (output) DC | Patterns where an output is not looked at | An output is only latched when an enable is 1 |
| Satisfiability DC (SDC) | Points where a node's variable disagrees with its own function, which can never occur | $y = a \wedge b$ makes $y=1, a=0$ impossible |
| Controllability DC | Patterns of a node's fanins that never occur, derived from the SDCs | The fanins $a \wedge b$ and $a \vee b$ never read "1, 0" |
| Observability DC (ODC) | Patterns where flipping the node changes no output | The node feeds an OR whose other input is 1 |
| Complete DC | Controllability plus observability, the largest freedom for one node | What ABC's `mfs` computes per node |

Two naming warnings. In De Micheli's textbook terms, **CDC** means *controllability* don't-care ([slides](https://si2.epfl.ch/demichel/publications/mcgraw/reductions/boolean.4.pdf)); in Mishchenko and Brayton's papers, **CDC** means *complete* don't-care ([DATE 2005](https://www.arxiv.org/pdf/0710.4695)). And Muroga's transduction method called the same freedom **permissible functions**: the set of functions a node may take without changing the outputs ([Muroga et al., IEEE Transactions on Computers, 1989](https://dblp.uni-trier.de/rec/journals/tc/MurogaKLC89.html)).

### The Formulas

For a network with internal variables $y_j$ computing local functions $f_j$, the **satisfiability don't-care** set collects every point where a variable disagrees with its own function:

$$
\mathrm{SDC} = \sum_j \left( y_j \oplus f_j \right)
$$

*In plain English: in the extended space of inputs plus internal wires, any point where a wire's value is not what its gate computes is impossible, so a downstream gate may do anything there.* McGeer and Brayton note it projects to nothing on the primary inputs, so it is only useful to gates that see internal wires ([UCB/ERL M89/88](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1989/ERL-89-88.pdf)). Projecting it onto a node's fanins gives that node's controllability don't-cares, which is the complement of the image of the fanins' functions.

For observability, the **Boolean difference** says when flipping $x$ flips an output $F_j$:

$$
\frac{\partial F_j}{\partial x} = F_j|_{x=1} \oplus F_j|_{x=0}
$$

and $x$ is unobservable when no output sees the flip (or the output itself is not observed):

$$
\mathrm{ODC}_x = \prod_j \left( \mathrm{ODC}^{\mathrm{ext}}_j + \overline{\frac{\partial F_j}{\partial x}} \right)
$$

*In plain English: for each output, either nobody looks at it or it comes out the same with $x=0$ and $x=1$; the node is free only where that holds for every output at once.* In a tree it propagates backward one gate at a time: $\mathrm{ODC}_x = \overline{\partial f_y / \partial x} + \mathrm{ODC}_y$ when $y$ is $x$'s only fanout. Reconvergent fanout breaks this simple rule; the exact stem formula needs cofactors, which is why older tools approximated it ([De Micheli](https://si2.epfl.ch/demichel/publications/mcgraw/reductions/boolean.4.pdf); [Damiani & De Micheli](https://si2.epfl.ch/demichel/publications/archive/1991/91ILSW1-12.pdf)).

The **feasibility rule** ties it together. Replacing node function $f_x$ by $g_x$ introduces a perturbation $\delta = f_x \oplus g_x$, and

$$
\delta \le \mathrm{DC}_x = \mathrm{ODC}_x + \mathrm{CDC}_x + \mathrm{DC}^{\mathrm{ext}}
$$

*In plain English: the new gate may differ from the old one only on patterns that never happen or never matter.*

### Worked Example: An Observability Don't-Care

```
n = a AND (b OR c)      -- 2 gates
f = n OR c
```

When $c = 1$, $f = 1$ whatever $n$ is, so $\mathrm{ODC}_n = c$. With $c = 0$, $n = a \wedge b$. So $n$ may become the cheaper $a \wedge b$:

```
n' = a AND b            -- 1 gate
f  = n' OR c            -- same f for all 8 inputs
```

A brute-force check over all eight patterns confirms $f$ is unchanged, and lists the ODC as exactly the four patterns with $c = 1$ (Python 3, December 18 2026). Here $\delta = a \wedge \neg b \wedge c \le c = \mathrm{ODC}_n$, matching the feasibility rule.

### Worked Example: A Controllability Don't-Care

```
n1 = a AND b
n2 = a OR  b
g  = n1 XOR n2          -- 3 AND nodes in an AIG
```

Over all four values of $(a, b)$, the pair $(n_1, n_2)$ only ever takes $(0,0)$, $(0,1)$ and $(1,1)$; $(1,0)$ is a controllability don't-care. On the three reachable points XOR agrees with $\neg n_1 \wedge n_2$, which is one AND node with a complemented edge. The check confirms $g$ still computes $a \oplus b$. A purely local rewriter that must keep XOR's truth table on all four points can never find this.

### Why Don't-Cares Interact: Compatible ODCs

Each node's ODC assumes every other node keeps its function. Change two nodes at once and the assumption fails: De Micheli's slides give a case where node $y$ may change from $b \wedge c$ to $c$ and node $x$ may change from $a \wedge b$ to $a$, but not both ([slides](https://si2.epfl.ch/demichel/publications/mcgraw/reductions/boolean.4.pdf)).

There are two fixes:

| Approach | How | Cost |
|---|---|---|
| **Compatible ODCs (CODCs)** | Shrink each node's set, in a fixed order, so any combination of changes inside them is safe. Used by SIS's `full_simplify`. | Loses freedom; CDCs have about 20% more don't-care minterms than CODCs ([DATE 2005](https://www.arxiv.org/pdf/0710.4695)). |
| **Full sets, one node at a time** | Compute the node's complete set, apply the change, then compute the next node's set on the changed network. Used by `mfs`. | No sharing between nodes; order still matters. |

Damiani and De Micheli also showed that the classic compatible sets are not maximal, and that earlier local approximations of stem ODCs covered only part of the true ODC ([1991 workshop paper](https://si2.epfl.ch/demichel/publications/archive/1991/91ILSW1-12.pdf)).

### Boolean Relations

A **Boolean relation** is a set $R \subseteq \mathbb{B}^n \times \mathbb{B}^m$: for each input vector it lists the *set* of allowed output vectors. It is well defined when every input has at least one allowed output, and a function $f$ is **compatible** with it when $\forall x.\ (x, f(x)) \in R$ ([DAC 2004](https://www.cs.upc.edu/%7Ejordicf/gavina/BIB/files/dac04.pdf)).

An incompletely specified function is the special case where each input's allowed set is a *cube*: each output is either fixed or a free "-". A relation can say "any of 00, 01, 10", which no per-output don't-care can. Watanabe and Brayton's 1990 example: a 3-bit adder feeds a comparator that cannot tell sums 0, 1 and 2 apart, so for those inputs the adder may output any of $\{000, 001, 010\}$, and minimizing with the relation gave a smaller cover than with don't-cares alone ([UCB/ERL M90/76](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1990/ERL-90-76.pdf)).

Relations arise whenever several nodes are optimized together: the window's outputs are judged jointly by the logic downstream. Solving them is a **binate** covering problem, where minimizing an incompletely specified function is only unate, and outputs cannot be minimized independently because one output's choice constrains the others ([DAC 2004](https://www.cs.upc.edu/%7Ejordicf/gavina/BIB/files/dac04.pdf)).

### Worked Example: A Relation That Don't-Cares Cannot Express

A window with inputs $a, b$ has two outputs $u, v$, and the only thing downstream is $z = u \wedge v$, which must equal $a \wedge b$.

| $a\,b$ | Allowed $(u, v)$ |
|---|---|
| 00 | 00, 01, 10 |
| 01 | 00, 01, 10 |
| 10 | 00, 01, 10 |
| 11 | 11 |

The original window is $u = a$, $v = b$ (no gates). The relation also allows $u = a \wedge b,\ v = 1$, which moves all the logic to one output and makes the other a constant. Enumerating every pair of 2-input functions, 27 pairs are compatible with the relation. If you project the relation onto per-output don't-cares (each output is "-" on the first three rows), 64 pairs look allowed and 37 of them are wrong, for example $u = v = a$, which gives $z = 1$ on input 10 (Python 3 brute force, December 18 2026). Per-output don't-cares are either unsafe (treated independently) or have to be shrunk to compatible sets, which loses the "move logic between outputs" solutions.

---

## ***How We Got Here***

---

*Don't-cares started as a two-level minimization input, became the core of multi-level optimization in the Berkeley tools, nearly drowned in BDD blow-up, and were rescued by windowing, simulation and SAT. Relations followed the same path twenty years later.*

```mermaid
timeline
    title Don't-cares and Boolean relations
    1980s : Two-level minimizers take a DC set (Espresso)
          : MIS and SIS simplify nodes with SDCs and ODCs
    1989 : SDC and observability formalized (McGeer and Brayton)
         : Muroga's transduction uses permissible functions
    1990 : Boolean relations used for multi-level networks (Watanabe and Brayton)
    1991 : Exact stem ODCs and larger compatible sets (Damiani and De Micheli)
    2004 : BREL, recursive Boolean relation solver (DAC)
    2005 : SAT-based complete don't-cares in windows (DATE) and simulation plus SAT (TCAD 2006)
    2009 : mfs, resubstitution by interpolation on mapped networks (FPGA)
         : Interpolating functions from large relations (ICCAD)
    2017 : mfs2, mfs3 and the delay-oriented &mfsd (IWLS)
    2020 : Simulation-guided resubstitution
    2023 : CIOPS, QBF over multi-output windows (AAAI)
    2024 : eSLIM, SAT-computed relations (SAT 2024); DCs in rewriting databases; sequential ODCs (DATE)
    2025 : DCs in Ashenhurst-Curtis LUT decomposition (IWLS); sequential ODCs journal (TCAD)
    2026 : ML-predicted cuts worth a DC computation (DCLOG, ASP-DAC)
```

- **BDD era.** Through the 1990s don't-cares were computed with [[Binary Decision Diagrams|BDDs]] over the whole network. SIS's `full_simplify` used compatible ODCs; it ran about 14 times slower than windowed `mfs` and failed to finish on part of the MCNC set ([DATE 2005](https://www.arxiv.org/pdf/0710.4695)).
- **SAT and windows.** Mishchenko and Brayton's 2005 paper replaced global BDDs with a SAT miter in a window of a few levels around each node. SAT was about 20% faster than BDDs on 1x1 windows, more than 2x faster on 2x2 and more than 7x faster on 4x4 ([TCAD 2006](https://people.eecs.berkeley.edu/~alanmi/publications/2005/tcad05_s&s.pdf)).
- **Interpolation.** The 2009 `mfs` paper made resubstitution itself SAT-based: once a set of divisors is proven sufficient, the new function is read off the UNSAT proof as a Craig interpolant ([FPGA 2009](https://people.eecs.berkeley.edu/~alanmi/publications/2009/fpga09_mfs.pdf)). The same year Jiang, Lin and Hung used interpolation to extract functions from relations with about 1,700 inputs and outputs, where BDDs failed on five of ten circuits ([ICCAD 2009](https://alcom.ee.ntu.edu.tw/assets/publications/iccad09-r2f.pdf)).
- **Simulation first.** From 2020 the EPFL and Berkeley groups treated simulation signatures as an approximate care set for whole flows, calling SAT only to confirm ([arXiv 2007.02579](https://arxiv.org/pdf/2007.02579)).
- **Relations meet exact synthesis.** CIOPS (2023) and eSLIM (2024) resynthesize multi-output windows exactly under their full relation, which is how they beat single-output don't-care methods ([AAAI 2023](https://repositum.tuwien.at/bitstream/20.500.12708/191381/1/Reichl-2023-Circuit%20Minimization%20with%20QBF-Based%20Exact%20Synthesis-vor.pdf); [SAT 2024](https://drops.dagstuhl.de/storage/00lipics/lipics-vol305-sat2024/LIPIcs.SAT.2024.23/LIPIcs.SAT.2024.23.pdf)). See [[Exact Logic Synthesis]].

---

## ***How It Works***

---

*The modern recipe is local and incremental: pick a node, cut a window around it, find its care set by simulating and then asking a SAT solver, look for existing signals that can rebuild it within that care set, and read the new function out of the solver's proof.*

```mermaid
flowchart TD
    A[Pick a node, outputs toward inputs] --> B[Build a window: n levels of fanin, m levels of fanout]
    B --> C[Miter: two copies of the window, node inverted in one]
    C --> D[Random simulation collects most care patterns]
    D --> E[SAT enumerates the remaining care patterns]
    E --> F[Collect candidate divisors in the window]
    F --> G{Simulation filter: can these divisors tell apart what the node tells apart?}
    G -- no --> F
    G -- maybe --> H{SAT check}
    H -- SAT, counterexample --> F
    H -- UNSAT --> I[Craig interpolant gives the new function of the divisors]
    I --> J[Replace node, update network]
    J --> A
```

### Windows

A window for node $N$ takes $n$ levels of its fanin cone and $m$ levels of its fanout cone, plus the reconvergent paths between them. **Leaves** are outside nodes feeding the window; **roots** are window nodes feeding the outside ([DATE 2005](https://www.arxiv.org/pdf/0710.4695)). Don't-cares computed in a window are a *subset* of the true ones, since the window cannot see correlations or masking beyond its border, so they are always safe to use. Windows are built on the fly, may overlap, and need no partitioning of the network.

The 2009 version prunes fanout nodes that have no path back to the window's inputs, since they cannot create observability don't-cares; the 2017 version builds **reconvergence-driven** windows that keep only paths that reconverge, found by an undirected traversal that marks nodes reached twice ([FPGA 2009](https://people.eecs.berkeley.edu/~alanmi/publications/2009/fpga09_mfs.pdf); [IWLS 2017](https://people.eecs.berkeley.edu/~alanmi/publications/2017/iwls17_mfs.pdf)).

### Care Sets: Simulate First, Then SAT

The **care set** of node $x$ over its local fanins $\vec{\ell}$ is

$$
\mathrm{Care}_x(\vec{\ell}) = \exists \vec{p}.\ \big(\vec{\ell} = L(\vec{p})\big) \wedge \big(F(\vec{p})|_{x=0} \neq F(\vec{p})|_{x=1}\big)
$$

*In plain English: a local fanin pattern matters if some window input pattern both produces it and lets a flip of $x$ reach a window output.* The first conjunct is controllability and the second is observability, so its complement is the complete don't-care set.

ABC builds this as a **miter**: two copies of the window that differ only by an inverter at $x$'s output, XORed at the roots and ORed together ([DATE 2005](https://www.arxiv.org/pdf/0710.4695)). Then:

1. **Simulate.** Random patterns through the miter mark care minterms cheaply. Simulation stops when it saturates, for instance no new minterm in 10 rounds of 32 patterns ([TCAD 2006](https://people.eecs.berkeley.edu/~alanmi/publications/2005/tcad05_s&s.pdf)).
2. **Block and enumerate.** Encode the miter in CNF (three clauses per AND), assert the miter output, add the simulated minterms as blocking clauses, and enumerate the remaining solutions one by one, blocking each. Often none remain.
3. **Stop at about 10 inputs.** Each solution is a local minterm, so this only works for nodes with roughly 10 or fewer fanins; larger nodes are decomposed first.

Turning simulation off made care-set and resubstitution runs typically an order of magnitude slower ([TCAD 2006](https://people.eecs.berkeley.edu/~alanmi/publications/2005/tcad05_s&s.pdf)).

### Using the Care Set: Resubstitution and Interpolation

`mfs` does not minimize the node's sum-of-products against its don't-cares the way 1990s tools did; it tries to rebuild the node from **divisors**, signals already in the window ([FPGA 2009](https://people.eecs.berkeley.edu/~alanmi/publications/2009/fpga09_mfs.pdf)).

- **Candidates.** Nodes on paths from the node's fanin-cone inputs, plus nodes whose support avoids the remaining window inputs; up to about 100 work well.
- **Feasibility.** A set of divisors $D$ can rebuild $x$ within its care set exactly when no two care patterns that disagree on $x$ agree on all of $D$. Simulation on pairs of patterns rejects most sets (about 94% in the 2006 experiments) and SAT decides the rest ([TCAD 2006](https://people.eecs.berkeley.edu/~alanmi/publications/2005/tcad05_s&s.pdf)).
- **The function.** When the SAT check is UNSAT, its resolution proof yields a **Craig interpolant** $h(D)$, a function of the divisors alone that agrees with $x$ on the care set. With 6-LUT targets the support is small enough to compute it as a truth table that fits one LUT ([FPGA 2009](https://people.eecs.berkeley.edu/~alanmi/publications/2009/fpga09_mfs.pdf)).

A rule of thumb from the 2005 experiments is about one second per 3,000 literals for 2x2 windows on 2005 hardware ([DATE 2005](https://www.arxiv.org/pdf/0710.4695)). The same 2009 paper also used *artificial* external don't-cares, one-hot constraints on inputs, and got 31.3% less area, equivalent only on the given care set.

### Simulation-Guided Synthesis

Lee, Riener, Mishchenko, Brayton and De Micheli turned the order around: keep simulation signatures for every node as an approximation of its *global* function, so satisfiability don't-cares are accounted for automatically, and call SAT only to confirm a candidate ([arXiv 2007.02579](https://arxiv.org/pdf/2007.02579)).

- **Expressive patterns.** Generate patterns so every node is 0 and 1 at least $b$ times (a stuck-at style SAT query per node), and make them observable through a fanout cone of limited depth (5 suggested).
- **Counterexamples are recycled.** Each failed SAT check adds a pattern, so later passes need fewer SAT calls.
- **Result.** Against ABC's `resub -K 10`, size gains averaged 40.96% higher at the same cut size and 73.82% higher with cuts of 100 leaves, at 0.33 s and 0.95 s average runtime versus 0.12 s. Observability don't-cares were left as future work.

### Solving Boolean Relations

Three families, each matching a scale:

| Method | Idea | Scale |
|---|---|---|
| **BREL** (DAC 2004) | Branch and bound. Minimize each output's projected don't-care function (an over-approximation); if the result breaks the relation, pick a conflicting input and output, split the relation in two, recurse, and prune branches that cannot beat the best solution. BDD-based. | Small relations; 0.86 of gyocro's mapped area at 0.44 of its CPU time ([DAC 2004](https://www.cs.upc.edu/%7Ejordicf/gavina/BIB/files/dac04.pdf)) |
| **Interpolation** (ICCAD 2009) | Determinize one output at a time: the interpolant of $\neg R(x, 0)$ and $\neg R(x, 1)$ is a valid function for a single output; substitute it into the relation for the next output. | About 1,700 inputs and outputs, but the raw results were about 3x larger and 4x deeper until resynthesized ([ICCAD 2009](https://alcom.ee.ntu.edu.tw/assets/publications/iccad09-r2f.pdf)) |
| **Exact synthesis over the relation** (CIOPS 2023, eSLIM 2024) | Compute the window's relation, then ask a SAT or QBF solver for the smallest circuit compatible with it. | Subcircuits of 4 to 6 gates and at most 10 inputs inside windows of 500 to 1,000 gates ([SAT 2024](https://drops.dagstuhl.de/storage/00lipics/lipics-vol305-sat2024/LIPIcs.SAT.2024.23/LIPIcs.SAT.2024.23.pdf)) |

eSLIM's relation computation is a neat reuse of the miter idea. Cut the subcircuit $S$ out of the circuit $C$, giving $C'$ with fresh inputs $I$ where $S$'s outputs were. Ask SAT for an assignment where $C$ and $C'$ disagree; each answer is a conflicting pair (inputs of $S$, values on $I$) that must be excluded. Failed assumptions shrink each conflict to a smaller cube, which is added both to the relation and as a blocking clause, all in one incremental solver. The relation is then every (input, output) pair not excluded ([SAT 2024](https://drops.dagstuhl.de/storage/00lipics/lipics-vol305-sat2024/LIPIcs.SAT.2024.23/LIPIcs.SAT.2024.23.pdf)).

| IWLS 2023 functions, average gate reduction | CIOPS | ABC `deepsyn` | eSLIM (QBF) | eSLIM (SAT) |
|---|---|---|---|---|
| All instances | 4.34% | 5.82% | 9.51% | 11.75% |
| 131 to 492 gates | 6.12% | 9.32% | 15.75% | 19.76% |

The Berkeley "Standardizing Boolean Transforms" report puts the distinction plainly: exact synthesis "can handle the general case of multi-output Boolean relations", while don't-care resubstitution and rewriting are single-output, changing one node's function at a time. Its proposed common input format is a PLA variant (type `fdr`) where "-" in an output column marks a don't-care and a relation is written by repeating an input row with different outputs ([tech report 2024](https://people.eecs.berkeley.edu/~alanmi/publications/2024/tech24_resub.pdf)).

### Don't-Cares Inside Rewriting and Mapping

- **Rewriting databases.** Tempia Calvino and De Micheli extend NPN rewriting tables with *don't-care classes*: for each 4-input NPN class, the don't-care sets that unlock a smaller implementation. A cut's controllability don't-cares come from simulating a reconvergence-driven window and projecting onto the leaves. On MIGs it gave up to 14.32% (4.31% on average) smaller circuits than a state-of-the-art flow, roughly doubling runtime on the `hyp` benchmark (58.73 s to 118.51 s); most of the cost is computing and projecting the don't-cares ([EPFL, DATE 2024 per file name](https://infosciences.epfl.ch/record/306591/files/DATE24.pdf)).
- **LUT decomposition.** Hien, Walter, Tempia Calvino, Mishchenko and Wille add cut controllability don't-cares to Ashenhurst-Curtis decomposition for delay-driven 6-LUT mapping: incompletely specified column functions can merge, lowering column multiplicity. Success rose from 51.04% to 53.43% on average, and from 16.11% to 23.27% with four late-arriving inputs, at about 1.5x the runtime ([IWLS 2025](https://people.eecs.berkeley.edu/~alanmi/publications/2025/iwls25_dc.pdf)).
- **Delay after mapping.** `&mfsd` uses complete don't-cares and a QBF formulation that can change several LUTs of a multi-output window at once; it improved delay of 60 industrial designs by 4.0% over the S44 mapper alone, at a cost of more than 10% area before area recovery ([IWLS 2017](https://people.eecs.berkeley.edu/~alanmi/publications/2017/iwls17_mfs.pdf)).

### Sequential Don't-Cares

A register-level design has more freedom: patterns that occur only in **unreachable states** are don't-cares too. Exact sequential ODCs are too expensive, so Marakkalage et al. approximate them with bounded induction: a $k$-frame base case from the reset state and a $(k{+}1)$-frame inductive case with free state, each candidate change checked by a SAT miter over a bounded window. Changes validated this way preserve sequential equivalence. On industrial designs after place and route it gave 3.16% less combinational area and 2.50% less total power ([TCAD 2025](https://people.eecs.berkeley.edu/~alanmi/publications/2025/tcad25_seq.pdf); earlier version at DATE 2024). The induction machinery is the same as in [[Hardware Model Checking with IC3 and k-Induction]].

### In the Tools: mfs, mfs2 and resub_core

| Tool | What it does |
|---|---|
| ABC `mfs` | Windowed complete don't-cares, resubstitution by interpolation, on mapped networks ([FPGA 2009](https://people.eecs.berkeley.edu/~alanmi/publications/2009/fpga09_mfs.pdf)) |
| ABC `mfs2` / `mfs3` | SAT-based don't-care optimization for LUT-mapped and standard-cell-mapped networks respectively ([IWLS 2017](https://people.eecs.berkeley.edu/~alanmi/publications/2017/iwls17_mfs.pdf)); `mfs2` calls `resub_core` ([tech report 2024](https://people.eecs.berkeley.edu/~alanmi/publications/2024/tech24_resub.pdf)) |
| ABC `resub_core` | Don't-care resubstitution on a PLA file: pick a minimal divisor set, then compute the function over it |
| Yosys `abc -lut` | Default script ends `dch -f; if; mfs2; lutpack`, so every open-source FPGA flow using it runs don't-care resynthesis after mapping ([Yosys docs, v0.40](https://yosyshq.readthedocs.io/projects/yosys/en/0.40/cmd/abc.html)) |
| mockturtle (EPFL) | Simulation-guided resubstitution and don't-care rewriting for AIGs, MIGs and XAGs ([arXiv 2007.02579](https://arxiv.org/pdf/2007.02579)) |
| eSLIM (TU Wien) | Relation-based exact window resynthesis ([SAT 2024](https://drops.dagstuhl.de/storage/00lipics/lipics-vol305-sat2024/LIPIcs.SAT.2024.23/LIPIcs.SAT.2024.23.pdf)) |

### The Compiler Parallels

Software compilers use the same two freedoms under other names:

| Logic synthesis | Software compiler |
|---|---|
| Observability don't-care | **Demanded bits**: LLVM's `SimplifyDemandedUseBits` is called when "only the bits set in DemandedMask of the result of V are ever used downstream", and may then replace V with a constant or an operand ([InstCombineSimplifyDemanded.cpp](https://llvm.org/doxygen/InstCombineSimplifyDemanded_8cpp_source.html)); dead-value elimination is the all-bits case |
| Controllability don't-care | Facts about values that can reach an instruction: known bits and ranges from [[Abstract Interpretation]] and [[Dataflow Analysis]] |
| External don't-care | `undef`, `poison` and undefined behavior give the optimizer freedom the source never constrained ([[Undefined Behavior and Compiler Semantics]]) |
| Feasibility $\delta \le \mathrm{DC}$ | Refinement: the new code may only differ where the old was unconstrained ([[Translation Validation]]) |
| Resubstitution by divisors | Reusing an existing value (GVN, CSE) in [[Classic Optimizations]] |
| Boolean relation | A multi-result rewrite judged only by its combined effect, as in [[Superoptimization]] with a partial specification |

The difference is scale of effort: a circuit optimizer will spend a SAT call per node, which a compiler rarely affords outside [[Superoptimization]].

---

## ***Where It Is Now***

---

*As of December 2026, don't-care resynthesis is a standard last step in FPGA and ASIC logic flows, and the research has moved to making it cheaper, applying it to new steps (rewriting, LUT decomposition, sequential logic), and using full multi-output relations in high-effort flows.*

- **Default in open flows.** Yosys's LUT script still runs `mfs2` after mapping ([Yosys docs](https://yosyshq.readthedocs.io/projects/yosys/en/0.40/cmd/abc.html)), and the [[Logic Synthesis with And-Inverter Graphs]] pipeline treats it as the post-mapping cleanup.
- **Contest flows use relations.** The best results on the IWLS logic synthesis contest functions come from window resynthesis under full relations (eSLIM, CIOPS, Cirbo) combined with ABC's `&deepsyn` and transduction; see [[Exact Logic Synthesis]] and [[Transduction and High-Effort AIG Optimization]].
- **Cost is the target.** DCLOG (CUHK and collaborators, ASP-DAC 2026 per the authors' file name) observes that computing don't-cares made rewriting about 6x slower on large networks and that many cuts have none, so it uses a pretrained graph neural network to predict node output probabilities and computes don't-cares only for promising cuts. On MIGs it reported 15.64% smaller circuits than resubstitution and 1.44% smaller than don't-care rewriting at 44.70% less runtime than the latter ([DCLOG](https://www.cse.cuhk.edu.hk/~byu/papers/C308-ASPDAC2026-DCLOG.pdf)). See [[ML-Guided Optimization]].
- **New places to use them.** Don't-cares now feed LUT decomposition ([IWLS 2025](https://people.eecs.berkeley.edu/~alanmi/publications/2025/iwls25_dc.pdf)) and sequential optimization with induction ([TCAD 2025](https://people.eecs.berkeley.edu/~alanmi/publications/2025/tcad25_seq.pdf)).
- **Extracting many functions at once.** Slivovsky (FLoC 2026 workshop) shows one resolution refutation can yield definitions for a whole set of outputs, the multi-output analogue of interpolation-based resubstitution. On 594 functional-synthesis benchmarks it solved 551 instances against 568 for the one-call-per-output baseline, with a median 1.7x runtime and 2.2x larger circuits, so it is not yet a win ([CEUR Vol-4228](https://ceur-ws.org/Vol-4228/short2.pdf)).

---

## ***Trade-offs & Open Problems***

---

*More freedom means more optimization but more computation and more interaction between changes. The open questions are how big a window is worth it, how to use multi-output freedom without exact synthesis, and how to predict where the freedom is.*

| Choice | Gains | Costs |
|---|---|---|
| Complete DCs vs compatible ODCs | About 20% more freedom per node | Must recompute after each change; result depends on node order |
| Bigger windows | See more correlation and masking | SAT queries grow; care-set enumeration is limited to about 10 local inputs |
| Simulation only vs SAT-confirmed | Fast, global view | Simulation alone can accept illegal changes, so every change still needs SAT |
| Per-output DCs vs full relation | Unate covering, scalable | Misses solutions that move logic between outputs (the 27 vs 37 example above) |
| Relation plus exact synthesis | Best known sizes on contest functions | Only tiny subcircuits; hours of runtime |
| Artificial external DCs | Large area cuts (31.3% in 2009) | The design is only correct on the assumed inputs, which must be guaranteed by the environment |

Open problems:

- **Where the don't-cares are.** Most windows have few or none, so a cheap predictor (DCLOG's route) or a better structural test could save most of the runtime.
- **Multi-output freedom without exact synthesis.** Relations beat don't-cares, but today's relation solvers are either BDD-bound (BREL), produce bloated circuits (interpolation) or only handle a handful of gates (eSLIM).
- **Order.** Using one node's full set changes the next node's, and no principled order is known beyond outputs-to-inputs.
- **Observability in simulation-guided flows.** Signatures capture controllability for free but observability needs extra work; the 2020 paper left ODCs as future work.
- **Sequential completeness.** Bounded induction is incomplete, especially with feedback, so sequential don't-cares are always an under-approximation.

---

## ***Resources***

---

*Start with De Micheli's slides for the definitions, then the 2005 and 2009 Berkeley papers for how ABC does it, then BREL and eSLIM for relations.*

**Foundations**

- Giovanni De Micheli, [Boolean methods: don't care extraction (slides for *Synthesis and Optimization of Digital Circuits*)](https://si2.epfl.ch/demichel/publications/mcgraw/reductions/boolean.4.pdf).
- Patrick McGeer, Robert Brayton, [Consistency and Observability Invariance in Multi-Level Logic Synthesis (UCB/ERL M89/88, 1989)](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1989/ERL-89-88.pdf).
- Maurizio Damiani, Giovanni De Micheli, [Derivation of Don't Care Conditions (1991)](https://si2.epfl.ch/demichel/publications/archive/1991/91ILSW1-12.pdf).
- Yosinori Watanabe, Robert Brayton, [Incremental Synthesis for "Engineering Changes" (UCB/ERL M90/76, 1990)](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1990/ERL-90-76.pdf), for the adder and comparator relation.

**SAT-based don't-cares (Berkeley)**

- Alan Mishchenko, Robert Brayton, [SAT-Based Complete Don't-Care Computation for Network Optimization (DATE 2005)](https://www.arxiv.org/pdf/0710.4695).
- Alan Mishchenko et al., [Using Simulation and Satisfiability to Compute Flexibilities in Boolean Networks (IEEE TCAD 2006)](https://people.eecs.berkeley.edu/~alanmi/publications/2005/tcad05_s&s.pdf).
- Alan Mishchenko, Robert Brayton, Jie-Hong Roland Jiang, Stephen Jang, [Scalable Don't-Care-Based Logic Optimization and Resynthesis (FPGA 2009)](https://people.eecs.berkeley.edu/~alanmi/publications/2009/fpga09_mfs.pdf).
- Alan Mishchenko, Robert Brayton, Ana Petkovska, Mathias Soeken, [SAT-Based Optimization with Don't-Cares Revisited (IWLS 2017)](https://people.eecs.berkeley.edu/~alanmi/publications/2017/iwls17_mfs.pdf).
- Alan Mishchenko et al., [Standardizing Boolean Transforms (2024)](https://people.eecs.berkeley.edu/~alanmi/publications/2024/tech24_resub.pdf), and the full [publication list](https://people.eecs.berkeley.edu/~alanmi/publications).

**Boolean relations**

- David Bañeres, Jordi Cortadella, Mike Kishinevsky, [A Recursive Paradigm to Solve Boolean Relations (DAC 2004)](https://www.cs.upc.edu/%7Ejordicf/gavina/BIB/files/dac04.pdf).
- Jie-Hong R. Jiang, Hsuan-Po Lin, Wei-Lun Hung, [Interpolating Functions from Large Boolean Relations (ICCAD 2009)](https://alcom.ee.ntu.edu.tw/assets/publications/iccad09-r2f.pdf).
- Franz-Xaver Reichl, Friedrich Slivovsky, Stefan Szeider, [CIOPS (AAAI 2023)](https://repositum.tuwien.at/bitstream/20.500.12708/191381/1/Reichl-2023-Circuit%20Minimization%20with%20QBF-Based%20Exact%20Synthesis-vor.pdf) and [eSLIM (SAT 2024)](https://drops.dagstuhl.de/storage/00lipics/lipics-vol305-sat2024/LIPIcs.SAT.2024.23/LIPIcs.SAT.2024.23.pdf).
- Friedrich Slivovsky, [Multiple Definitions from a Single Resolution Proof (CI-BD-SOQE 2026)](https://ceur-ws.org/Vol-4228/short2.pdf).

**Newer uses**

- Siang-Yun Lee, Heinz Riener, Alan Mishchenko, Robert Brayton, Giovanni De Micheli, [Simulation-Guided Boolean Resubstitution (arXiv 2007.02579)](https://arxiv.org/pdf/2007.02579).
- Alessandro Tempia Calvino, Giovanni De Micheli, [Scalable Logic Rewriting Using Don't Cares (EPFL)](https://infosciences.epfl.ch/record/306591/files/DATE24.pdf).
- Dewmini Sudara Marakkalage et al., [Scalable Sequential Logic Synthesis Using Observability Don't Care Conditions (IEEE TCAD 2025)](https://people.eecs.berkeley.edu/~alanmi/publications/2025/tcad25_seq.pdf).
- Benjamin Hien et al., [Ashenhurst-Curtis Decomposition Using Don't Cares (IWLS 2025)](https://people.eecs.berkeley.edu/~alanmi/publications/2025/iwls25_dc.pdf).
- Rongliang Fu et al., [DCLOG: Don't Cares-based Logic Optimization using Pre-training Graph Neural Networks](https://www.cse.cuhk.edu.hk/~byu/papers/C308-ASPDAC2026-DCLOG.pdf).

**Tools**

- [Yosys `abc` pass documentation (v0.40)](https://yosyshq.readthedocs.io/projects/yosys/en/0.40/cmd/abc.html) for the default scripts.
- [LLVM InstCombineSimplifyDemanded.cpp](https://llvm.org/doxygen/InstCombineSimplifyDemanded_8cpp_source.html) for the software analogue.

**Demos in this note** are the three worked examples, checked by brute-force enumeration in a short pure-Python script (Python 3, December 18 2026). ABC, mockturtle and SAT solvers were not run: this environment cannot install them. The Muroga 1989 citation is from its dblp record title and authors key; the record page itself refused the fetch.

---

## ***Related Notes***

---

*The optimizers that consume don't-cares, the checkers that keep them honest, and the software ideas that mirror them.*

- [[Logic Synthesis with And-Inverter Graphs]]: the AIG, resubstitution and `mfs2` in the ABC pipeline that this note explains.
- [[Exact Logic Synthesis]]: CIOPS and eSLIM resynthesize windows exactly under the relations described here.
- [[Craig Interpolation in Synthesis and Verification]]: how the new function is read off the SAT proof, interpolant strength, and the same trick in functional dependency, ECO patches and model checking.
- [[Transduction and High-Effort AIG Optimization]]: Muroga's permissible functions revived, adding and removing wires with don't-cares.
- [[Functional ECO and Patch Generation]]: every ECO patch is an incompletely specified function, on-set where the net must be 1, off-set where it must be 0.
- [[Logic Equivalence Checking]]: the same miters and SAT sweeping, and how X values and RTL don't-cares are checked.
- [[Hardware Model Checking with IC3 and k-Induction]]: the induction behind sequential don't-cares.
- [[Symbolic Model Checking]]: exact BDD reachable sets, and the Restrict operator that uses don't-cares to shrink transition relations.
- [[Majority and XOR Logic Representations]]: MIGs and XAGs, where don't-care rewriting databases are also built.
- [[ML-Guided Optimization]]: predicting where don't-cares exist (DCLOG).
- [[Superoptimization]] and [[Program Synthesis]]: synthesizing code under a partial specification, the software form of a relation.
- [[Undefined Behavior and Compiler Semantics]]: `undef` and `poison` as the compiler's external don't-cares.
- [[Dataflow Analysis]] and [[Abstract Interpretation]]: known bits and demanded bits, the software controllability and observability facts.
- [[Binary Decision Diagrams]]: the data structure behind global don't-care computation in the 1990s.
- [[Classic Optimizations]]: CSE, GVN and dead-code elimination, the software resubstitution and ODC cases.
- [[Translation Validation]]: refinement, the software feasibility rule.
- [[SAT-Based Design Debugging]]: a free variable on a suspect line is a full don't-care; the values the solver picks there sample the fix's care set.
