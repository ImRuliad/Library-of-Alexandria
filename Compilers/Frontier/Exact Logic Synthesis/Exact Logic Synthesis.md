---
tags:
  - compilers
  - hardware
  - eda
  - logic-synthesis
  - exact-synthesis
  - sat
  - and-inverter-graphs
  - superoptimization
status: complete
sources:
  - https://infoscience.epfl.ch/record/271569/files/WH-IEEE-SAT-Based.pdf
  - https://si2.epfl.ch/demichel/publications/archive/2017/07965003.pdf
  - https://si2.epfl.ch/demichel/publications/archive/2017/07842552.pdf
  - https://cp4space.hatsya.com/2019/05/28/five-input-boolean-circuits/
  - https://www-cs-staff.stanford.edu/~knuth/programs/fchains4x.w
  - https://bibtex.github.io/SAT-2009-KojevnikovKY.html
  - https://arxiv.org/pdf/2102.12579v3
  - https://arxiv.org/pdf/1108.3675
  - https://www.cs.nthu.edu.tw/~tingting/AST/17.pdf
  - https://people.eecs.berkeley.edu/~alanmi/publications/2024/tech24_resub.pdf
  - https://people.eecs.berkeley.edu/~alanmi/publications/2024/iwls24_transd.pdf
  - https://www.aspdac.com/aspdac2024/archive/pdf/4C-2.pdf
  - https://repositum.tuwien.at/bitstream/20.500.12708/191381/1/Reichl-2023-Circuit%20Minimization%20with%20QBF-Based%20Exact%20Synthesis-vor.pdf
  - https://www.ac.tuwien.ac.at/files/tr/ac-tr-24-001.pdf
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol305-sat2024/LIPIcs.SAT.2024.23/LIPIcs.SAT.2024.23.pdf
  - https://arxiv.org/html/2412.14933v1
  - https://github.com/alanminko/iwls2022-ls-contest
  - https://github.com/alanminko/iwls2026-ls-contest/
  - https://www.cda.cit.tum.de/files/eda/2026_date_exact_synthesis_with_optimal_switching_activity.pdf
  - https://www.arxiv.org/pdf/2408.09858
created: 2026-12-18
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Boolean Chains and Cost Models|Boolean Chains and Cost Models]]
    - [[#NPN Classes and Normal Functions|NPN Classes and Normal Functions]]
    - [[#Worked Example: Every 3-Input Function|Worked Example: Every 3-Input Function]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Search Loop|The Search Loop]]
    - [[#The SAT Encoding|The SAT Encoding]]
    - [[#Symmetry Breaking|Symmetry Breaking]]
    - [[#Topology Families and Parallel Search|Topology Families and Parallel Search]]
    - [[#Enumeration: Knuth's Five-Input Census|Enumeration: Knuth's Five-Input Census]]
    - [[#From Exact Answers to Rewriting Libraries|From Exact Answers to Rewriting Libraries]]
    - [[#Exact Synthesis as a Local Pass|Exact Synthesis as a Local Pass]]
    - [[#High-Effort Flows: deepsyn and Transduction|High-Effort Flows: deepsyn and Transduction]]
    - [[#The Compiler Parallels|The Compiler Parallels]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Exact logic synthesis finds a provably smallest circuit for a Boolean function, usually by asking a SAT solver "is there a circuit with r gates?" for r = 0, 1, 2, ... until the answer is yes. It is the hardware twin of [[Superoptimization]]: perfect answers, but only for functions of about five inputs or circuits of about ten gates, so its real job is to polish small windows of big designs and to precompute the libraries that fast rewriters use.*

- **The question.** Given a truth table and a budget of $r$ gates, does a circuit exist? Encode it as CNF, solve, raise $r$ on UNSAT. The first SAT answer is a minimum circuit, and the UNSAT answers before it are the proof ([Haaswijk et al., TCAD 2020](https://infoscience.epfl.ch/record/271569/files/WH-IEEE-SAT-Based.pdf)).
- **The wall.** It "has been used to synthesize minimum circuits for any 5-input function but it fails to finish on many 6-input functions" ([Mishchenko et al., Standardizing Boolean Transforms, 2024](https://people.eecs.berkeley.edu/~alanmi/publications/2024/tech24_resub.pdf)). Kulikov's rule of thumb: circuits of up to 6 gates take seconds, 7 to 12 can take days, 13 or more is out of reach ([Kulikov et al., 2022](https://arxiv.org/pdf/2102.12579v3)).
- **The census.** Knuth found the minimum cost of every 5-input function over all two-input gates: costs run from 0 to 12, and exactly one NPN class of 1,920 functions needs 12 gates ([Haaswijk et al., ISMVL 2017](https://si2.epfl.ch/demichel/publications/archive/2017/07965003.pdf), Table II, citing TAOCP 4A).
- **Making it faster.** Better CNF encodings, symmetry breaking (up to 72x), restricting the search to one DAG shape at a time ("fences", "partial DAGs") and racing shapes on many threads (up to 68x) are the main levers ([TCAD 2020](https://infoscience.epfl.ch/record/271569/files/WH-IEEE-SAT-Based.pdf)).
- **Used locally.** Since 2021 the winning idea is to cut a big circuit into windows of a handful of gates, resynthesize each window exactly under its don't-cares (see [[Don't-Cares and Boolean Relations]]), and splice it back: Kulikov's local improvement, TU Wien's CIOPS and eSLIM, and SPbSAT's Cirbo, which won the IWLS 2024 contest.
- **Late 2026.** Exact synthesis is a component, not a flow: the best contest results combine ABC's `&deepsyn`, randomized transduction and SAT-based window resynthesis. New work adds objectives beyond size, such as switching activity (TUM, 2026), and the IWLS 2026 contest scored area-delay Pareto fronts instead of one smallest circuit.

---

## ***The Problem***

---

*Heuristic synthesis has no idea how far it is from the best possible circuit. Exact synthesis answers that question for small functions, but the number of functions and of candidate circuits both grow so fast that the answer stops at a few inputs.*

[[Logic Synthesis with And-Inverter Graphs]] shrinks circuits with greedy local rewrites. They are fast, but they stop at a local minimum and give no lower bound: a tool that reports 120 AND gates cannot tell you whether 90 was possible. Exact synthesis gives that missing yardstick, plus truly optimal pieces to build with.

Why it stops at small sizes:

| Inputs $n$ | Functions $2^{2^n}$ | NPN classes | Status |
|---|---|---|---|
| 3 | 256 | 14 | Trivial (see the worked example below) |
| 4 | 65,536 | 222 | Every class solved; no 4-input function needs more than 7 two-input gates |
| 5 | 4,294,967,296 | 616,126 | Solved by Knuth (all two-input gates), and for three-input gates on 48 threads in about 1.3 days |
| 6 | about $1.8 \times 10^{19}$ | 200,253,952,527,184 | Not classified; many single functions fail to finish |

Class counts and run times are from [Haaswijk et al., ISMVL 2017](https://si2.epfl.ch/demichel/publications/archive/2017/07965003.pdf).

The number of candidate circuits grows even faster than the number of functions, because each new gate can pick any two earlier signals. Random functions need exponentially many gates, so "most 5-input functions are hard" ([TCAD 2020](https://infoscience.epfl.ch/record/271569/files/WH-IEEE-SAT-Based.pdf)). Exact synthesis is believed to be intractable in general; no polynomial-time algorithm is known ([ISMVL 2017](https://si2.epfl.ch/demichel/publications/archive/2017/07965003.pdf)).

There are three distinct jobs, and they need different tools:

- **Classify** every function of $n$ inputs once, offline (Knuth's census, the 5-input census with 3-input operators).
- **Synthesize** one given function on demand (a SAT query per size).
- **Improve** a big circuit by exact resynthesis of small windows inside it (local improvement).

---

## ***Foundations***

---

*Three ideas carry the field: the Boolean chain (a precise definition of "a circuit with r gates"), the cost model (which gates are allowed and what they cost), and NPN classes (so one answer serves many functions).*

### Boolean Chains and Cost Models

Knuth's **Boolean chain** for $n$ inputs is a list of steps $x_{n+1}, \dots, x_{n+r}$, where each step applies a two-input operator to two earlier signals:

$$
x_i = x_{j(i)} \circ_i x_{k(i)}, \qquad 1 \le j(i) < k(i) < i
$$

*In plain English: a straight-line program where every line combines two earlier values with one gate, and the outputs are some of those values (or their complements).* Its length $r$ is the cost, and $C(f)$, the **combinational complexity**, is the length of the shortest chain computing $f$. Haaswijk et al. generalize the definition to $k$-input operators ([TCAD 2020](https://infoscience.epfl.ch/record/271569/files/WH-IEEE-SAT-Based.pdf)).

"Minimum" only means something relative to a cost model:

| Model | Gates allowed | Inverters | Typical use |
|---|---|---|---|
| Full binary basis $B_2$ | Any of the 16 two-input functions, unit cost | Free | Knuth's census, circuit complexity theory |
| **AIG** | Two-input AND | Free (complemented edges) | ABC, IWLS contests |
| **XAIG** | AND and XOR, unit cost | Free | Arithmetic, crypto; IWLS 2024 had a separate track |
| **MIG** | Three-input majority | Free | Majority-based logic ([Soeken et al., TCAD 2017](https://si2.epfl.ch/demichel/publications/archive/2017/07842552.pdf)) |
| $k$-input operators | Any $k$-input function | Free | Models $k$-LUT FPGAs |

The models differ a lot. XOR is one gate in $B_2$ and XAIG but three ANDs in an AIG, so a parity-heavy function can be several times larger as an AIG. Cirbo's best known sizes for the $n$-bit counter $\mathrm{SUM}_n$ show this: for $n = 15$, 51 gates as an XAIG against 77 as an AIG ([Cirbo, 2024](https://arxiv.org/html/2412.14933v1)). The trade-off between these IRs is the subject of [[Majority and XOR Logic Representations]].

Exactness is also relative to the chain model itself: other models, such as cyclic circuits, might use fewer gates ([TCAD 2020](https://infoscience.epfl.ch/record/271569/files/WH-IEEE-SAT-Based.pdf)).

### NPN Classes and Normal Functions

Two functions are **NPN-equivalent** if one becomes the other by Negating inputs, Permuting inputs and Negating the output. With free inverters these moves cost nothing, so every member of a class has the same minimum size, and a census needs to solve only one representative per class: 222 for 4 inputs, 616,126 for 5 ([ISMVL 2017](https://si2.epfl.ch/demichel/publications/archive/2017/07965003.pdf)). The same classes index the rewriting library in [[Logic Synthesis with And-Inverter Graphs#NPN Classes|AIG rewriting]].

A function is **normal** if it outputs 0 when all inputs are 0. Any function can be synthesized as a normal one (complement it, synthesize, invert the output) with the same number of steps, so encodings may assume every gate is normal and drop one operator bit per gate ([TCAD 2020](https://infoscience.epfl.ch/record/271569/files/WH-IEEE-SAT-Based.pdf)).

### Worked Example: Every 3-Input Function

For three inputs the whole space is small enough to search by brute force. A short pure-Python breadth-first search (December 18 2026) built every set of AND nodes reachable with up to six gates, with inverters free, and recorded the first size at which each of the 256 functions appeared:

| Minimum ANDs | Functions | NPN classes | Examples |
|---|---|---|---|
| 0 | 8 | 2 | constants, single inputs |
| 1 | 24 | 1 | $a \wedge b$, $a \vee \neg b$ |
| 2 | 64 | 2 | $a \wedge b \wedge c$ |
| 3 | 30 | 2 | $a \oplus b$, multiplexer $a\,?\,b : c$ |
| 4 | 104 | 4 | majority $\langle abc \rangle$ |
| 5 | 8 | 1 | |
| 6 | 18 | 2 | $a \oplus b \oplus c$ |

The counts add to 256 functions and 14 classes. Two concrete minimum chains, written as AIG steps (`!` is a complemented edge):

```text
XOR2, 3 ANDs                     MAJ3, 4 ANDs
n1 = a & !b                      n1 = !a & !b        // !(a | b)
n2 = !a & b                      n2 = c & !n1        // c & (a | b)
f  = !(!n1 & !n2)                n3 = a & b
                                 f  = !(!n2 & !n3)   // n2 | n3
```

The search also shows how fast states grow: 12 distinct gate sets at size 1, 8,291 at size 4 and 553,974 at size 6, for only three inputs. That growth is why real tools use [[CDCL SAT Solving|SAT solvers]] and canonical forms instead of naive enumeration. Both chains above were checked against their truth tables (`0x66` and `0xE8`) in the same script; no synthesis tool was run.

---

## ***How We Got Here***

---

*Exact synthesis started as circuit-complexity mathematics, became practical with SAT solvers in 2009, was industrialized at EPFL around 2017 to 2020, and since 2021 has moved inside high-effort optimization flows driven by the IWLS contests.*

```mermaid
timeline
    title Exact logic synthesis
    2005 : Knuth's exhaustive search finds the minimum cost of every 5-input function
    2006 : ABC rewriting uses precomputed non-redundant 4-input AIG subgraphs
    2009 : Kojevnikov, Kulikov and Yaroslavtsev, SAT encoding for minimum circuits (SAT 2009)
    2011 : rewrite5, heuristic structures for 1,185 practical 5-input classes
    2017 : Exact MIG synthesis with SMT; 5-input census with 3-input operators
    2018-2020 : percy library; DAG topology families and parallel search (TCAD 2020)
    2021-2022 : SAT-based circuit local improvement; IWLS 2022 truth-table contest
    2023 : CIOPS, QBF window resynthesis (AAAI 2023)
    2024 : eSLIM (SAT 2024); transduction; Cirbo wins IWLS 2024
    2026 : Exact synthesis for switching activity; IWLS area-delay Pareto contest
```

- **Knuth's census (2005, published in TAOCP 4A, 2011).** An exhaustive search found the lowest-cost circuits for all 616,126 NPN classes of 5-input functions over $B_2$. It solved all but six classes by induction; those needed 11 or 12 gates, and further computation showed all but one fit in 11, so the last needs exactly 12 ([Goucher, cp4space, 2019](https://cp4space.hatsya.com/2019/05/28/five-input-boolean-circuits/)). Knuth's programs for 4-input chains are public ([fchains4x](https://www-cs-staff.stanford.edu/~knuth/programs/fchains4x.w)).
- **ABC's library (2006).** DAG-aware rewriting replaces 4-input cuts with "all non-redundant AIG subgraphs" of about 40 useful NPN classes, stored as one shared DAG of about 1,000 nodes ([Mishchenko et al., DAC 2006](https://www.cs.nthu.edu.tw/~tingting/AST/17.pdf)). The paper calls them non-redundant, not proven minimum.
- **SAT enters (2009).** Kojevnikov, Kulikov and Yaroslavtsev, "Finding Efficient Circuits Using SAT-Solvers" (SAT 2009, LNCS 5584, pp. 32 to 44) gave the CNF encoding and symmetry-breaking rules that most later tools build on ([bibliographic entry](https://bibtex.github.io/SAT-2009-KojevnikovKY.html); encoding described in [TCAD 2020](https://infoscience.epfl.ch/record/271569/files/WH-IEEE-SAT-Based.pdf)).
- **Bigger cuts, heuristically (about 2011).** Li and Dubrova extended rewriting to 5-input cuts. Only 2,749 of the 616,126 classes appeared as cut functions in the IWLS 2005 benchmarks; they generated structures for 1,185 frequent ones by heuristic enumeration (not exact synthesis), as ABC's `rewrite5`, and got 5.57% more area reduction on large designs ([Li & Dubrova](https://arxiv.org/pdf/1108.3675)).
- **The EPFL years (2017 to 2020).** Soeken et al. computed optimum MIGs for all 222 4-input classes with Z3 in "a bit more than 3 min", a 92x speed-up over prior work, and used them for functional hashing ([TCAD 2017](https://si2.epfl.ch/demichel/publications/archive/2017/07842552.pdf)). Haaswijk et al. classified all 5-input functions with 3-input operators: maximum cost 5, average 8.9 s per class, about 1.3 days on 48 threads ([ISMVL 2017](https://si2.epfl.ch/demichel/publications/archive/2017/07965003.pdf)). Their percy library and the topology-family work followed ([TCAD 2020](https://infoscience.epfl.ch/record/271569/files/WH-IEEE-SAT-Based.pdf)).
- **Local improvement (2021 onward).** Kulikov, Pechenev and Slezkin applied SAT exact synthesis to every small subcircuit of a known circuit and improved the best known upper bound for $\mathrm{MOD3}_n$ to $3n - 5 - [(n+r) \equiv 0 \bmod 3]$ ([arXiv 2102.12579](https://arxiv.org/pdf/2102.12579v3)).
- **Contests (2022 onward).** The IWLS 2022 programming contest gave 100 truth tables (random functions, AES S-boxes, majority, sorters, Espresso and arithmetic benchmarks, LogicNets neurons) and scored the number of AND nodes. EPFL, UCB and TUW placed first to third ([IWLS 2022 contest](https://github.com/alanminko/iwls2022-ls-contest)). The IWLS 2023 contest reused the same functions, obfuscated under NPN equivalence ([Miyasaka et al., IWLS 2024](https://people.eecs.berkeley.edu/~alanmi/publications/2024/iwls24_transd.pdf)).

---

## ***How It Works***

---

*The core is a loop of SAT queries, one per candidate size, each asking whether some r-gate chain matches the truth table. Everything else (encodings, symmetry breaking, topology families, windows) exists to make those queries smaller or fewer.*

### The Search Loop

```mermaid
flowchart LR
    A[Truth table f, n inputs] --> B[r = 0]
    B --> C[Build CNF F_r: does an r-step chain compute f?]
    C --> D{SAT solver}
    D -->|UNSAT| E[r = r + 1] --> C
    D -->|SAT| F[Decode the model into a chain]
    F --> G[Minimum circuit; the UNSAT runs prove nothing smaller exists]
```

Asking for size $r$ only once each, from small to large, gives a size-optimum chain at the first SAT ([TCAD 2020](https://infoscience.epfl.ch/record/271569/files/WH-IEEE-SAT-Based.pdf)). The UNSAT answers are the hard part: proving that *no* 11-gate circuit exists means the solver has to rule out the whole space.

### The SAT Encoding

The **single selection variable (SSV)** encoding, from Kojevnikov et al. and Knuth, uses four kinds of variables for a normal chain with $r$ two-input steps ([TCAD 2020](https://infoscience.epfl.ch/record/271569/files/WH-IEEE-SAT-Based.pdf)):

| Variable | Meaning |
|---|---|
| $x_{it}$ | Value of step $i$ on input row $t$ (its truth table, one bit per row) |
| $s_{ijk}$ | Step $i$ reads signals $j$ and $k$ |
| $f_{ipq}$ | Step $i$'s operator outputs $f_{ipq}$ on inputs $(p, q)$; $f_{i00}$ is omitted for normal steps |
| $g_{hi}$ | Output $h$ is step $i$ |

The central constraint ties them together, for every step $i$, every choice $j < k < i$, every row $t$ and every input pair $(p, q)$:

$$
s_{ijk} \wedge (x_{jt} = p) \wedge (x_{kt} = q) \;\rightarrow\; (x_{it} = f_{ipq})
$$

*In plain English: if step $i$ reads $j$ and $k$, then on every row its value is whatever its operator gives for the values of $j$ and $k$ on that row.* Further clauses say each step picks exactly one pair, and each output's step agrees with the specification: $g_{hi} \rightarrow (x_{it} = f_h(t))$ for every row $t$. Primary inputs have fixed truth tables, so for a 5-input function each step contributes 32 rows of these clauses.

Alternative encodings change how the pair is chosen ([TCAD 2020](https://infoscience.epfl.ch/record/271569/files/WH-IEEE-SAT-Based.pdf)):

- **SSV** has a quadratic number of selection variables (one per pair).
- **MSV** (multiple selection variables) uses one variable per "step $i$ reads $j$" and a cardinality circuit to force exactly two: linear.
- **DITT** (distinct input truth tables) gives each fanin its own copied truth table, decoupling selection from operator propagation.

None wins everywhere. On the 222 4-input classes, the best SSV setting was 30% faster than the best MSV and 47% faster than the best DITT; on random 5-input functions with 3-input operators, MSV was fastest ([TCAD 2020](https://infoscience.epfl.ch/record/271569/files/WH-IEEE-SAT-Based.pdf)). The same CNF shape extends to other models: MIG synthesis encodes three operands with at most one complemented ([TCAD 2017](https://si2.epfl.ch/demichel/publications/archive/2017/07842552.pdf)), and the 2026 TUM work adds counters for each gate's truth-table balance to the DITT encoding to bound switching activity ([Walter, Feldmeier, Wille, 2026](https://www.cda.cit.tum.de/files/eda/2026_date_exact_synthesis_with_optimal_switching_activity.pdf)).

### Symmetry Breaking

Many chains are the same circuit with steps renumbered or operands swapped, and the solver would otherwise refute each copy separately (see [[Symmetry Breaking in SAT]] for the general method). Six standard rules prune them ([TCAD 2020](https://infoscience.epfl.ch/record/271569/files/WH-IEEE-SAT-Based.pdf)):

| Rule | Says |
|---|---|
| N | Every operator is nontrivial (not a constant or a copy of one input) |
| A | Every step is used by a later step or an output |
| R | No step reapplies an operator to the same pair of operands as an earlier one |
| C | Steps are in co-lexicographic order of their operand pairs |
| O | Steps with the same operands have ordered operators |
| S | Symmetric input variables appear in order |

Choosing the rules matters more than choosing the encoding: across all settings, symmetry breaking changed run time by up to 72x and encodings by up to 3.5x, and "enabling more symmetry breaks does not guarantee improved runtimes" ([TCAD 2020](https://infoscience.epfl.ch/record/271569/files/WH-IEEE-SAT-Based.pdf)).

### Topology Families and Parallel Search

Instead of letting the solver choose the circuit's shape and its gates at once, fix the shape first:

- **Fences** split the $r$ gates into levels, $F(k, l)$ for $k$ nodes on $l$ non-empty levels, with $\binom{k-1}{l-1}$ fences per $(k, l)$ and $2^{k-1}$ in total. Each step reads only from the level below, which removes variables and clauses.
- **Partial DAGs** fix the connections among gates and leave only the primary-input connections open; isomorphic ones are removed with Nauty.
- **Parallel search** hands a stream of topologies to threads; the first SAT stops the stage. There is no other communication between threads.

Measured results ([TCAD 2020](https://infoscience.epfl.ch/record/271569/files/WH-IEEE-SAT-Based.pdf)):

| Experiment | Result |
|---|---|
| Partial DAGs on 4-input classes | About 3x faster than SSV and fences |
| Partial DAGs on hard 5-input functions, 1-minute timeout | More than 3x as many solved |
| Parallel partial DAGs, 1,000 5-input functions | Up to 68x over one thread, up to 7x faster than the best generic parallel SAT setup (Glucose-Syrup) |
| 7-input majority decomposition | 20,745 ms with plain SSV, 1,897 ms at 32 threads |

The catch: once a topology is known, filling in the gates is easy (a 19-gate 6-input function was labeled in 0.12 s), but "finding a solution is intractable" without it. On the 8-input sets, partial DAGs did worse than SSV.

### Enumeration: Knuth's Five-Input Census

SAT answers one function at a time. To classify *every* function, enumeration works better: build all chains of cost 1, 2, 3, ..., record each new function's cost, and canonicalize to NPN classes. Knuth's search proceeded by induction in three cases (top-down, bottom-up and "special"), and canonicalized each function to its lexicographically smallest equivalent truth table so a hash lookup finds its class ([cp4space](https://cp4space.hatsya.com/2019/05/28/five-input-boolean-circuits/)).

The result, over $B_2$ with free inverters ([ISMVL 2017](https://si2.epfl.ch/demichel/publications/archive/2017/07965003.pdf), Table II, from TAOCP 4A):

| $C(f)$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Classes | 2 | 2 | 5 | 20 | 93 | 389 | 1,988 | 11,382 | 60,713 | 221,541 | 293,455 | 26,535 | 1 |

*In plain English: almost half of all classes need exactly 10 gates, nearly every 5-input function fits in 11, and one class of 1,920 functions is the hardest at 12.* The class counts sum to 616,126 and the function counts in the same table sum to $2^{32}$ (checked in Python). With 3-input operators the same census tops out at 5 gates ([ISMVL 2017](https://si2.epfl.ch/demichel/publications/archive/2017/07965003.pdf)).

Goucher's `optimal5` database packs Knuth's results into complete normalized circuits and cut the time to canonicalize, look up, transform and check a function from about 10 µs to 209 ns ([cp4space](https://cp4space.hatsya.com/2019/05/28/five-input-boolean-circuits/)). That speed is what makes a 5-input census usable inside an optimizer's inner loop.

### From Exact Answers to Rewriting Libraries

Fast rewriters never call a SAT solver; they look answers up. The pattern is the same as a [[Superoptimization]] peephole database:

1. Enumerate the NPN classes that actually occur as small cut functions in real designs.
2. Compute a minimum (or at least good) circuit for each, offline.
3. At synthesis time, canonicalize each cut's truth table, look up its class, transform the stored circuit to fit, and replace if the DAG-aware gain is positive.

| Library | Cut size | Contents | Exact? |
|---|---|---|---|
| ABC `rewrite` (2006) | 4 | Non-redundant subgraphs of about 40 useful classes, about 1,000 shared nodes | Not claimed |
| ABC `rewrite5` (Li & Dubrova) | 5 | 1,185 practical classes | Heuristic |
| MIG functional hashing (2017) | 4 | Optimum MIGs for all 222 classes | Yes |
| Cirbo database (2024) | 2 to 3 inputs, 1 to 3 outputs | 2,797,112 functions | Yes for XAIG (at most 8 gates); some AIG classes lack a proof |

Sources: [DAC 2006](https://www.cs.nthu.edu.tw/~tingting/AST/17.pdf), [Li & Dubrova](https://arxiv.org/pdf/1108.3675), [TCAD 2017](https://si2.epfl.ch/demichel/publications/archive/2017/07842552.pdf), [Cirbo](https://arxiv.org/html/2412.14933v1).

### Exact Synthesis as a Local Pass

A big circuit cannot be synthesized exactly, but every small piece of it can. **Local improvement** picks a window of a few gates, computes what that window must do, asks exact synthesis for something smaller, and splices the answer in:

```mermaid
flowchart TD
    A[Large circuit] --> B[Pick a window: a few connected gates]
    B --> C[Compute the window's required behaviour, with don't-cares]
    C --> D[Exact synthesis: is there a smaller window?]
    D -->|yes| E[Replace, check no cycle is created]
    D -->|no or timeout| B
    E --> F[Periodically run ABC on the whole circuit]
    F --> B
```

Three generations of this idea:

- **Kulikov et al. (2021 to 2022).** Enumerate subcircuits of about 5 gates and resynthesize each as a completely specified function with SAT (Python, pysat). It cut a 5-input threshold circuit from 23 gates to 10 and found the $\mathrm{SUM}_5$ circuit of 11 gates in about 7 s ([arXiv 2102.12579](https://arxiv.org/pdf/2102.12579v3)).
- **CIOPS (AAAI 2023).** Treats a window as a *multi-output* subcircuit and encodes "a smaller replacement exists" as a QBF, so the replacement may use the full flexibility of all outputs together, not just per-gate don't-cares. Extra constraints stop a replacement from creating a cycle through gates outside the window. On the IWLS 2022 functions it cut 24.3% of gates on average and found "the smallest And-Inverter Graph (AIG) for more functions than all competing entries" ([Reichl, Slivovsky, Szeider, AAAI 2023](https://repositum.tuwien.at/bitstream/20.500.12708/191381/1/Reichl-2023-Circuit%20Minimization%20with%20QBF-Based%20Exact%20Synthesis-vor.pdf)). It also reduced several best-known EPFL benchmark results, for example `cavlc` from 107 to 58 LUTs in 48 hours.
- **eSLIM (SAT 2024).** Replaces QBF with SAT: first compute the window's allowed input-output **Boolean relation** ([[Don't-Cares and Boolean Relations]]) on the care set with incremental SAT, then run an MSV-style exact synthesis over it. **Windowing** computes don't-cares only relative to an enclosing window of 500 to 1,000 gates, so very large circuits become tractable ([Reichl et al., SAT 2024](https://drops.dagstuhl.de/storage/00lipics/lipics-vol305-sat2024/LIPIcs.SAT.2024.23/LIPIcs.SAT.2024.23.pdf); [TU Wien TR](https://www.ac.tuwien.ac.at/files/tr/ac-tr-24-001.pdf)).

Window size is the knob. The TU Wien team states exact synthesis "does not currently scale beyond circuits of about 10 gates" and used subcircuit bounds of 6 gates for the IWLS functions and 4 for EPFL ([TU Wien TR](https://www.ac.tuwien.ac.at/files/tr/ac-tr-24-001.pdf)).

### High-Effort Flows: deepsyn and Transduction

ABC itself ships exact synthesis only as stand-alone commands, `twoexact` (two-input gates) and `lutexact` (LUTs), which take a PLA file or a truth table. Berkeley notes that exact synthesis "is not integrated into any optimization engine in ABC", and is used through external tools such as eSLIM ([Standardizing Boolean Transforms](https://people.eecs.berkeley.edu/~alanmi/publications/2024/tech24_resub.pdf)). Its own high-effort answer to the contests is randomized search:

- **`&deepsyn`** alternates LUT mapping and unmapping with conventional optimization (`&dc2`, `compress2rs`, `&dch`) under a time limit, keeping the best AIG seen.
- **Transduction** temporarily adds function-preserving wires using don't-cares, then removes redundant ones, which lets the AIG climb out of local minima. Miyasaka's version won or tied every medium and large benchmark against the best IWLS 2022 contest entry (for example 9,206 against 11,150 total nodes on the large set of about 1,000-node circuits) ([ASP-DAC 2024](https://www.aspdac.com/aspdac2024/archive/pdf/4C-2.pdf)).
- **Randomized transduction inside `&deepsyn`** gave AIGs 6.8% smaller than plain `&deepsyn` (geometric mean, 48 ten-minute runs) and "discovered a new lower bound for 46 out of 100 benchmarks" of the IWLS 2022/2023 set. Here "lower bound" means a new smallest known circuit, which is an *upper* bound on the true minimum ([Miyasaka et al., IWLS 2024](https://people.eecs.berkeley.edu/~alanmi/publications/2024/iwls24_transd.pdf)).

The exact and randomized approaches cooperate. eSLIM preprocesses with `&deepsyn`; on IWLS 2023, `&deepsyn` alone cut 12.47% of gates and eSLIM's SAT configuration 18.15% ([TU Wien TR](https://www.ac.tuwien.ac.at/files/tr/ac-tr-24-001.pdf)). The gains are largest on mid-sized circuits (about 20 to 25% for 45 to 499 gates) and smallest on the tiniest ones (5.65%).

### The Compiler Parallels

| Exact logic synthesis | Software compilers |
|---|---|
| Minimum chain for a truth table | [[Superoptimization]]: shortest instruction sequence for a function |
| SAT query per size $r$, UNSAT proves optimality | Massalin-style enumeration by length; Denali's SAT query with a cycle budget |
| Precomputed NPN library for rewriting | Superoptimizer-derived peephole databases (Bansal and Aiken 2006; Souper's cache) |
| Window resynthesis under don't-cares | Souper on a single LLVM value under dataflow facts |
| Topology first, then labels | [[Program Synthesis]] sketches: fix the shape, solve for the holes |
| Truth-table spec, checked by construction | CEGIS: synthesize on a few inputs, verify, add counterexamples |
| Result re-checked on the full design | [[Logic Equivalence Checking]] and [[Translation Validation]] |

The difference is the spec. A truth table lists every input, so a hardware synthesizer never needs a separate verifier for the window itself, while software superoptimizers must verify against all $2^{64}$ inputs with SMT. The price is that truth tables double with every input, which is exactly where the 5-input wall comes from.

---

## ***Where It Is Now***

---

*As of December 2026, exact synthesis is solved for 5 inputs, stuck around 6, and lives inside window-based optimizers and contest flows. The newest work changes the objective (power, delay) and the scoring, and learned models are starting to predict near-minimum circuits for 8-input functions.*

- **The ceiling has not moved.** Berkeley's 2024 summary (5-input yes, many 6-input no) and TU Wien's "about 10 gates" are still the stated limits in the work read for this note. No 6-input census exists: the 200 trillion NPN classes are about 325 million times the 5-input count ([ISMVL 2017](https://si2.epfl.ch/demichel/publications/archive/2017/07965003.pdf)).
- **Contests drive the field.** IWLS 2022 and 2023: smallest AIGs for 100 truth tables. IWLS 2024: Cirbo's circuits were the smallest of all teams for more than half the functions in both the AIG and XAIG tracks, 12% smaller on average than the best 2023 circuits, and up to 83% on single functions ([Cirbo](https://arxiv.org/html/2412.14933v1)). IWLS 2026 changed the rules: 100 new multi-output functions (ex200 to ex299, descriptions withheld), scored on area-delay Pareto fronts, won by a JetBrains, NUP, EPFL and MBZUAI team ahead of NTHU and CUHK, and Freiburg ([IWLS 2026 contest](https://github.com/alanminko/iwls2026-ls-contest/)).
- **Objectives beyond size.** Walter, Feldmeier and Wille (TUM, 2026) synthesize circuits with minimum total switching activity. On 4-input NPN classes they cut activity 6.7% on average against ABC's `twoexact` (30.9% at best), solved 211 of 222 classes within 3 days, and 153 of those needed no extra gates ([TUM 2026](https://www.cda.cit.tum.de/files/eda/2026_date_exact_synthesis_with_optimal_switching_activity.pdf)).
- **Learned near-exact synthesis.** ShortCircuit (preprint, 2024) trains a transformer with AlphaZero-style search to build AIGs from 8-input truth tables: 98% success, 18.62% smaller than ABC, and 0.76% larger than a near-optimal reference on average ([arXiv 2408.09858](https://www.arxiv.org/pdf/2408.09858)). It is a heuristic with no optimality proof; see [[ML-Guided Optimization]].
- **Tools you can run.** percy (C++ header-only, EPFL), ABC's `twoexact`/`lutexact`/`&deepsyn`, eSLIM (TU Wien) and Cirbo (Python, github.com/SPbSAT/cirbo). This note ran none of them: this environment cannot install SAT solvers or ABC.

---

## ***Trade-offs & Open Problems***

---

*Exactness buys a proof of optimality at a cost that explodes with inputs, and "optimal" is only as good as the cost model. The open problems are scaling past six inputs, choosing windows, and optimizing what real chips actually pay for.*

| Choice | Gains | Costs |
|---|---|---|
| Exact synthesis vs heuristics | A proof that nothing smaller exists; a yardstick for heuristics | Only about 5 inputs or 10 gates; run times from seconds to days |
| SAT vs enumeration | One function on demand, any cost model | A census needs enumeration; SAT re-proves the same UNSAT cores |
| Precomputed library vs online SAT | Lookup in nanoseconds | Fixed cut size and cost model; libraries are often not proven minimum |
| Large windows vs small | More room to improve, multi-output sharing | Encodings blow up; more timeouts |
| Size-optimal vs delay/power | Simple, well studied | The smallest circuit can be deep or power-hungry; IWLS 2026 now scores area and delay together |

Open problems:

- **Six inputs.** Many single 6-input functions still fail to finish, and a full 6-input census is out of reach with current methods.
- **Finding the right window.** CIOPS grows windows at random with a taboo list and adapts their size to solver time; there is no principled choice yet ([AAAI 2023](https://repositum.tuwien.at/bitstream/20.500.12708/191381/1/Reichl-2023-Circuit%20Minimization%20with%20QBF-Based%20Exact%20Synthesis-vor.pdf)).
- **Global vs local optimality.** A circuit where every window is optimal can still be far from the global minimum; randomized transduction's 46 new best results show how much the greedy flows leave behind.
- **Proving lower bounds.** Exact synthesis proves minimality for tiny functions, but for $\mathrm{SUM}_n$ the best asymptotic upper bound remains $4.5n + o(n)$ XAIG gates and local improvement has not beaten it ([arXiv 2102.12579](https://arxiv.org/pdf/2102.12579v3); [Cirbo](https://arxiv.org/html/2412.14933v1)).
- **Cost models that match silicon.** Node count is a proxy for area; switching activity and logic levels are only now entering exact formulations.

---

## ***Resources***

---

*The encodings paper and the 5-input census first, then the window-based optimizers and the contest pages for the current state.*

**Core papers**

- Winston Haaswijk, Mathias Soeken, Alan Mishchenko, Giovanni De Micheli, [SAT-Based Exact Synthesis: Encodings, Topology Families, and Parallelism (IEEE TCAD 2020)](https://infoscience.epfl.ch/record/271569/files/WH-IEEE-SAT-Based.pdf).
- Winston Haaswijk, Eleonora Testa, Mathias Soeken, Giovanni De Micheli, [Classifying Functions with Exact Synthesis (ISMVL 2017)](https://si2.epfl.ch/demichel/publications/archive/2017/07965003.pdf).
- Mathias Soeken, Luca Amarù, Pierre-Emmanuel Gaillardon, Giovanni De Micheli, [Exact Synthesis of Majority-Inverter Graphs and Its Applications (IEEE TCAD 2017)](https://si2.epfl.ch/demichel/publications/archive/2017/07842552.pdf).
- Arist Kojevnikov, Alexander Kulikov, Grigory Yaroslavtsev, [Finding Efficient Circuits Using SAT-Solvers (SAT 2009)](https://bibtex.github.io/SAT-2009-KojevnikovKY.html).
- Donald Knuth, *The Art of Computer Programming*, Vol. 4A, Section 7.1.2 (2011), and his [fchains4x program](https://www-cs-staff.stanford.edu/~knuth/programs/fchains4x.w).
- Adam P. Goucher, [Five-input Boolean circuits (cp4space, 2019)](https://cp4space.hatsya.com/2019/05/28/five-input-boolean-circuits/).

**Exact synthesis inside optimizers**

- Alexander Kulikov, Danila Pechenev, Nikita Slezkin, [SAT-based Circuit Local Improvement (arXiv 2102.12579)](https://arxiv.org/pdf/2102.12579v3).
- Franz-Xaver Reichl, Friedrich Slivovsky, Stefan Szeider, [Circuit Minimization with QBF-Based Exact Synthesis (AAAI 2023)](https://repositum.tuwien.at/bitstream/20.500.12708/191381/1/Reichl-2023-Circuit%20Minimization%20with%20QBF-Based%20Exact%20Synthesis-vor.pdf), [Improved Circuit Minimization with Exact Synthesis (TU Wien TR, 2024)](https://www.ac.tuwien.ac.at/files/tr/ac-tr-24-001.pdf) and [eSLIM (SAT 2024)](https://drops.dagstuhl.de/storage/00lipics/lipics-vol305-sat2024/LIPIcs.SAT.2024.23/LIPIcs.SAT.2024.23.pdf).
- Daniil Averkov et al., [Cirbo: A New Tool for Boolean Circuit Analysis and Synthesis (arXiv 2412.14933)](https://arxiv.org/html/2412.14933v1).
- Nan Li, Elena Dubrova, [AIG Rewriting Using 5-Input Cuts](https://arxiv.org/pdf/1108.3675).
- Alan Mishchenko, Satrajit Chatterjee, Robert Brayton, [DAG-Aware AIG Rewriting (DAC 2006)](https://www.cs.nthu.edu.tw/~tingting/AST/17.pdf).

**Berkeley and contests**

- Alan Mishchenko, Yukio Miyasaka, John Wawrzynek, Robert Brayton, [Standardizing Boolean Transforms (2024)](https://people.eecs.berkeley.edu/~alanmi/publications/2024/tech24_resub.pdf).
- Yukio Miyasaka, [Transduction Method for AIG Minimization (ASP-DAC 2024)](https://www.aspdac.com/aspdac2024/archive/pdf/4C-2.pdf), and Miyasaka et al., [Randomized Transduction for High-Effort Logic Synthesis (IWLS 2024)](https://people.eecs.berkeley.edu/~alanmi/publications/2024/iwls24_transd.pdf).
- [IWLS 2022 contest](https://github.com/alanminko/iwls2022-ls-contest) and [IWLS 2026 contest](https://github.com/alanminko/iwls2026-ls-contest/).

**Newest directions**

- Marcel Walter, Michael Feldmeier, Robert Wille, [Exact Synthesis with Optimal Switching Activity (TUM, 2026)](https://www.cda.cit.tum.de/files/eda/2026_date_exact_synthesis_with_optimal_switching_activity.pdf).
- Dimitrios Tsaras et al., [ShortCircuit: AlphaZero-Driven Generative Circuit Design (arXiv 2408.09858)](https://www.arxiv.org/pdf/2408.09858).

**Demos in this note** are pen-and-paper chains and a short pure-Python search over all 3-input functions (Python 3, December 18 2026). No SAT solver, ABC or percy was run: this environment cannot install them.

---

## ***Related Notes***

---

*The fast heuristic flow that exact synthesis serves, its software twins, and the checkers and IRs around it.*

- [[CDCL SAT Solving]]: what answers "is there a circuit with r gates?".
- [[Logic Synthesis with And-Inverter Graphs]]: the AIG, cuts, NPN classes and the rewriting library that exact answers feed.
- [[Superoptimization]]: the same "smallest program" problem for instruction sequences, with the same SAT/SMT machinery.
- [[Program Synthesis]]: CEGIS, sketches and enumeration, the general framework both belong to.
- [[Logic Equivalence Checking]]: re-checks a resynthesized design against the original on the same AIG IR.
- [[Don't-Cares and Boolean Relations]]: the care sets and multi-output relations that window resynthesis optimizes under.
- [[Majority and XOR Logic Representations]]: MIGs, XAGs and XMGs, where the cost model changes which circuit is minimum.
- [[E-Graphs and Equality Saturation]]: rewrite-based search, the other way to explore many equivalent circuits at once.
- [[ML-Guided Optimization]]: learned heuristics, including models that predict near-minimum circuits.
- [[Hardware Model Checking with IC3 and k-Induction]]: the other big use of SAT on the same circuits.
- [[Craig Interpolation in Synthesis and Verification]]: extracting a function from a relation out of a proof, the fast but unoptimized alternative to exact search.
- [[Instruction Selection]]: covering with precomputed patterns, the software version of library-based rewriting.
- [[MaxSAT Algorithms]]: the other SAT-based optimization loop, minimizing a weighted cost by tightening bounds until UNSAT.
- [[Pseudo-Boolean Proof Logging]]: a proof format that can certify symmetry breaking and "nothing smaller exists" claims together.
- [[Symmetry Breaking in SAT]]: the general theory behind the six rules above, and tools that find such symmetries by themselves.
- [[XOR and Algebraic Reasoning in Solvers]]: why XOR-heavy circuits are hard for the solver underneath.
- [[CRC and GF(2) Code Generation]]: shortest straight-line programs for XOR-only functions, and how far heuristics have pushed the AES MixColumns record.
- [[Bit Permutation Code Generation]]: the fewest delta swaps for every permutation of 8 bits, by exhaustive search.
