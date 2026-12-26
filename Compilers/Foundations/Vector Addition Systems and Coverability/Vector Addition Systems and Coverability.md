---
tags:
  - compilers
  - foundations
  - verification
  - model-checking
  - petri-nets
  - vector-addition-systems
  - coverability
  - well-quasi-orders
  - concurrency
  - complexity
status: complete
sources:
  - https://portal.mardi4nfdi.de/wiki/Publication:2540014
  - https://arxiv.org/pdf/1710.07258
  - https://user.it.uu.se/~parosha/tutorials/bsl10.pdf
  - https://arxiv.org/abs/2305.01581
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol374-icalp2026/LIPIcs.ICALP.2026.177/LIPIcs.ICALP.2026.177.pdf
  - https://arxiv.org/pdf/2602.15483
  - https://arxiv.org/pdf/1903.08575
  - https://arxiv.org/abs/2104.13866
  - https://arxiv.org/abs/2104.12695
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ICALP.2024.136
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.CONCUR.2026.24
  - https://arxiv.org/pdf/2511.19212
  - https://link.springer.com/chapter/10.1007/978-3-030-45231-5_13
  - https://arxiv.org/pdf/1510.05724
  - https://arxiv.org/pdf/1607.05956
  - https://arxiv.org/pdf/1301.7321
  - https://arxiv.org/pdf/2010.07912
  - https://ora.ox.ac.uk/objects/uuid:1d16b4b5-524a-40db-b7bf-062374f8679c/files/rdj52w503s
  - https://arxiv.org/pdf/1303.2201
  - https://arxiv.org/pdf/1011.0551
  - https://research.cs.wisc.edu/wpis/abstracts/popl17.abs.html
created: 2026-12-19
updated: 2026-12-25
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#VAS, VASS and Petri Nets|VAS, VASS and Petri Nets]]
    - [[#Three Questions: Reachability, Coverability, Boundedness|Three Questions: Reachability, Coverability, Boundedness]]
    - [[#Monotonicity and Well-Quasi-Orders|Monotonicity and Well-Quasi-Orders]]
    - [[#Upward- and Downward-Closed Sets|Upward- and Downward-Closed Sets]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Running Example: A Lock with Unbounded Thread Creation|Running Example: A Lock with Unbounded Thread Creation]]
    - [[#Forward: The Karp-Miller Tree|Forward: The Karp-Miller Tree]]
    - [[#Backward: Minimal Predecessors to a Fixpoint|Backward: Minimal Predecessors to a Fixpoint]]
    - [[#Rackoff: Why Coverability Is in EXPSPACE|Rackoff: Why Coverability Is in EXPSPACE]]
    - [[#Pruning with Relaxations: QCover, ICover, FastForward|Pruning with Relaxations: QCover, ICover, FastForward]]
    - [[#IC3 for Coverability|IC3 for Coverability]]
    - [[#Reachability: Decomposition and the Ackermann Story|Reachability: Decomposition and the Ackermann Story]]
    - [[#From Programs to Counters|From Programs to Counters]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A vector addition system is a program whose only state is a handful of natural-number counters that go up and down by fixed amounts and may never go below zero. Asking "can a bad configuration be covered?" is decidable and EXPSPACE-complete; asking "can this exact configuration be reached?" is decidable but Ackermann-complete.*

- **The model.** A vector addition system (VAS) of dimension $d$ is a finite set of integer vectors in $\mathbb{Z}^d$. A configuration is a vector of naturals. A step adds one of the vectors, and is allowed only if no counter goes negative. Adding a finite control state gives a VASS. Both are the same thing as Petri nets, seen as arithmetic.
- **Coverability** asks whether some reachable configuration is at least a target, counter by counter. Safety properties of systems with unboundedly many identical threads or messages come out as coverability ("can two threads be in the critical section?").
- **Two classic algorithms.** The forward Karp-Miller tree (1967/1969) replaces counters that can be pumped by $\omega$. The backward algorithm works with upward-closed sets, represented by their finitely many minimal elements, and terminates because $\le$ on $\mathbb{N}^d$ is a well-quasi-order (Dickson's lemma).
- **Complexity.** Coverability is EXPSPACE-hard (Lipton 1976) and in EXPSPACE (Rackoff 1978). Reachability, decidable since Mayr 1981, was shown Ackermann-complete in 2021 ([Czerwiński and Orlikowski](https://arxiv.org/abs/2104.13866); [Leroux](https://arxiv.org/abs/2104.12695)).
- **Practice.** Tools such as MIST, BFC, ICover and FastForward check coverability on nets abstracted from multithreaded C, Erlang and asynchronous programs, using cheap linear relaxations to prune the search.
- **As of December 2026** the theory is still moving: tight fine-grained bounds for coverability, bounds by "geometric dimension" (ICALP 2026), and an $\mathcal{F}_{d-2}$ bound for $d$-dimensional VAS reachability (CONCUR 2026).

---

## ***The Problem***

---

*Many concurrent programs have finitely many local states but unboundedly many threads, tasks or messages. Counting how many are in each state turns the program into a vector addition system, and the safety question becomes a coverability question over an infinite state space.*

Picture a server that spawns a new worker thread per request. Each worker runs the same code with finitely many local states (idle, waiting for the lock, in the critical section). Explicit-state model checking, even with [[Partial Order Reduction]], needs a fixed number of threads; [[Symbolic Model Checking]] and [[Saturation and Decision Diagrams for State Spaces]] need a finite state space. With unbounded spawning there is neither.

The fix is **counter abstraction** (the wider story, with cutoffs and threshold automata, is in [[Parameterized Verification and Counter Abstraction]]): forget which thread is which and keep one counter per local state, plus the shared state. "Thread moves from idle to critical when the lock is free" becomes "subtract 1 from `idle` and `lock`, add 1 to `crit`". The result is a VASS, and the property "no two threads in the critical section" becomes "no reachable configuration has `crit` $\ge 2$". That is coverability, because it asks about every configuration **above** a threshold, not about one exact vector.

The same move appears for message passing (count messages of each kind in each mailbox and forget their order) and for asynchronous programs (count pending tasks of each kind). It is how D'Osualdo, Kochems and Ong verify Erlang ([arXiv 1303.2201](https://arxiv.org/pdf/1303.2201)) and how Ganty and Majumdar decide safety of asynchronous programs ([TOPLAS](https://arxiv.org/pdf/1011.0551)).

The price is that the state space is infinite. What makes the problem solvable is a special structure: having **more** tokens never disables a step. That monotonicity, plus a well-quasi-order, is the core of this note.

---

## ***Foundations***

---

*Four ideas: the model and its variants, the three standard questions, monotonicity with respect to a well-quasi-order, and the finite representation of upward-closed sets by minimal elements.*

### VAS, VASS and Petri Nets

A **vector addition system** of dimension $d$ is a finite set $A \subseteq \mathbb{Z}^d$. A configuration is $x \in \mathbb{N}^d$, and

$$
x \xrightarrow{a} x + a \quad \text{if } x + a \in \mathbb{N}^d .
$$

In words: add the vector, but only if every counter stays non-negative. A **VASS** adds a finite set of control states $Q$, with transitions $(p, a, q)$; a configuration is a pair $(p, x)$. VASS are more convenient for modelling programs, and the two are interreducible at the cost of extra dimensions, though fine-grained results do not always transfer between them ([CONCUR 2026](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.CONCUR.2026.24)).

A **Petri net** is the same object in another notation: places are counters, a transition with input weights $\mathrm{Pre}(t)$ and output weights $\mathrm{Post}(t)$ is enabled at marking $M$ when $M \ge \mathrm{Pre}(t)$, and its effect is the column $C(t) = \mathrm{Post}(t) - \mathrm{Pre}(t)$ of the incidence matrix (see [[Petri Net Structural Reductions and Invariants]]). The one difference is that a VAS step only checks the final vector, while a Petri net checks $\mathrm{Pre}(t)$ first, which matters for self-loops; the standard encodings handle this. The complexity papers say "VASS reachability" and "Petri net reachability" interchangeably ([Czerwiński and Orlikowski](https://arxiv.org/abs/2104.13866)).

### Three Questions: Reachability, Coverability, Boundedness

| Question | Asks | Complexity |
| --- | --- | --- |
| **Reachability** | can the initial configuration reach exactly $y$? | Ackermann-complete ([2021](https://arxiv.org/abs/2104.13866)) |
| **Coverability** | can it reach some $y' \ge y$? | EXPSPACE-complete (Lipton 1976; Rackoff 1978) |
| **Boundedness** | is the reachable set finite? | EXPSPACE-complete (Lipton; Rackoff) |

The complexity entries for coverability and boundedness are as summarised in the ICALP 2026 introduction ([Czerwiński et al.](https://drops.dagstuhl.de/storage/00lipics/lipics-vol374-icalp2026/LIPIcs.ICALP.2026.177/LIPIcs.ICALP.2026.177.pdf)).

Safety properties of counter-abstracted programs are almost always coverability: "a thread is in state $s$" means "counter $s \ge 1$", which is upward closed. Reachability is needed when the property mentions **absence**, such as "all threads have finished" (`running = 0`), which a mutex-style threshold cannot express.

### Monotonicity and Well-Quasi-Orders

Order configurations componentwise: $x \le y$ iff $x_i \le y_i$ for all $i$. Two facts drive everything.

1. **Monotonicity.** If $x \le y$ and $x \to x'$, then $y \to y + (x' - x) \ge x'$. Extra tokens never hurt: whatever a small configuration can do, a larger one can do too and stays larger.
2. **Well-quasi-order.** $(\mathbb{N}^d, \le)$ is a **wqo**: every infinite sequence $x_1, x_2, \dots$ has $i < j$ with $x_i \le x_j$. This is **Dickson's lemma**. Equivalently, there are no infinite "bad" sequences and no infinite antichains.

A transition system with a wqo and monotone steps is a **[[Well-Structured Transition Systems|well-structured transition system]]** (WSTS). Petri nets (with Dickson's lemma) and lossy channel systems (with Higman's lemma on subwords) are the standard examples ([Abdulla, tutorial](https://user.it.uu.se/~parosha/tutorials/bsl10.pdf)).

### Upward- and Downward-Closed Sets

A set $U$ is **upward closed** if $x \in U$ and $x \le y$ imply $y \in U$. Because $\le$ is a wqo, $U$ has finitely many minimal elements, and $U = \uparrow\{m_1, \dots, m_k\}$. That finite **basis** is how backward algorithms store infinite sets.

Downward-closed sets are the complement. Over $\mathbb{N}^d$ they are finite unions of **ideals**, which can be written as vectors in $(\mathbb{N} \cup \{\omega\})^d$: $(\omega, 1, 0)$ stands for "anything in the first counter, at most 1 in the second, 0 in the third". The **cover** of a system is the downward closure of its reachable set, and its finite ideal decomposition is called the **clover**. Coverability of $y$ is exactly "$y$ is in the cover" ([Blondin, Finkel, Goubault-Larrecq](https://arxiv.org/pdf/1710.07258)).

Monotonicity gives the key closure property: the set of predecessors of an upward-closed set is again upward closed ([Abdulla](https://user.it.uu.se/~parosha/tutorials/bsl10.pdf)).

---

## ***How We Got Here***

---

*Coverability was solved early with simple algorithms and tight bounds. Reachability took 45 years to pin down, and the wqo view of coverability turned into a general method for infinite-state verification.*

```mermaid
timeline
    title Vector addition systems, coverability and reachability
    1967-1969 : Karp and Miller, coverability tree (parallel program schemata)
    1976 : Lipton, EXPSPACE-hardness of coverability
         : Cardoza, Lipton, Meyer, Karp-Miller trees can be Ackermannian in size
    1978 : Rackoff, coverability and boundedness in EXPSPACE
    1981-1992 : Mayr decides reachability; Kosaraju and Lambert simplify the decomposition
    1987 : Finkel generalises Karp-Miller beyond Petri nets
    1996-2001 : Backward coverability for well-structured systems (Abdulla et al.; Finkel and Schnoebelen)
    2009-2013 : Asynchronous programs (Ganty, Majumdar), BFC, IC3 for coverability, Soter for Erlang
    2015-2016 : QCover and ICover prune with continuous and linear relaxations
    2019 : Reachability TOWER-hard; Leroux and Schmitz, Ackermann upper bound
    2021 : Reachability Ackermann-complete
    2023-2024 : Rackoff's bound tightened; F_d for d-VASS reachability
    2025-2026 : Parameterised coverability (IPEC 2025); geometric dimension (ICALP 2026); F_(d-2) for VAS (CONCUR 2026)
```

| Year | Who | What changed |
| --- | --- | --- |
| 1967/1969 | Karp, Miller | "Parallel program schemata" ([JCSS 1969](https://portal.mardi4nfdi.de/wiki/Publication:2540014), DOI 10.1016/S0022-0000(69)80011-5; conference version cited as 1967 by [Blondin et al.](https://arxiv.org/pdf/1710.07258)) introduced vector addition systems and the coverability tree. |
| 1976 | Lipton | Coverability is EXPSPACE-hard, with runs of length $n^{2^{\Omega(d)}}$ needed in the worst case ([Künnemann et al.](https://arxiv.org/abs/2305.01581)). |
| 1976 | Cardoza, Lipton, Meyer | Karp-Miller trees have worst-case Ackermannian size, cited by [Leroux and Schmitz](https://arxiv.org/pdf/1903.08575). |
| 1978 | Rackoff | Coverability and boundedness are in EXPSPACE: if a target is coverable, a short covering run exists ([ICALP 2026 intro](https://drops.dagstuhl.de/storage/00lipics/lipics-vol374-icalp2026/LIPIcs.ICALP.2026.177/LIPIcs.ICALP.2026.177.pdf)). |
| 1981 to 1992 | Mayr; Kosaraju; Lambert | Reachability is decidable, via the decomposition now called KLMST, which builds Karp-Miller trees inside and is non-primitive-recursive ([Leroux and Schmitz](https://arxiv.org/pdf/1903.08575)). |
| 1987 | Finkel | Generalised Karp-Miller to well-structured systems with strict monotonicity ([Blondin et al.](https://arxiv.org/pdf/1710.07258)). |
| 1996 to 2001 | Abdulla et al.; Finkel, Schnoebelen | The backward algorithm on upward-closed sets, for any well-structured system ([Abdulla](https://user.it.uu.se/~parosha/tutorials/bsl10.pdf)). |
| 2009 to 2011 | Ganty, Majumdar | Asynchronous programs reduce to Petri nets in polynomial time; safety is EXPSPACE-complete ([TOPLAS](https://arxiv.org/pdf/1011.0551), POPL 2009 preliminary version). |
| 2012 to 2013 | Kaiser, Kroening, Wahl; Kloos et al.; D'Osualdo, Kochems, Ong | BFC for multithreaded Boolean programs ([Kaiser thesis](https://ora.ox.ac.uk/objects/uuid:1d16b4b5-524a-40db-b7bf-062374f8679c/files/rdj52w503s)); IC3 adapted to coverability ([arXiv 1301.7321](https://arxiv.org/pdf/1301.7321)); Soter for Erlang ([arXiv 1303.2201](https://arxiv.org/pdf/1303.2201)). |
| 2015 to 2016 | Blondin, Finkel, Haase, Haddad; Geffroy, Leroux, Sutre | Continuous Petri nets and the rational state equation as pruning tests ([QCover](https://arxiv.org/pdf/1510.05724), [ICover](https://arxiv.org/pdf/1607.05956)). |
| 2019 | Czerwiński et al.; Leroux, Schmitz | Reachability TOWER-hard (STOC 2019), and in Ackermann, in $\mathcal{F}_{d+4}$ for fixed $d$ ([LICS 2019](https://arxiv.org/pdf/1903.08575)). |
| 2021 | Czerwiński, Orlikowski; Leroux | Reachability Ackermann-complete; $\mathcal{F}_k$-hard already in dimension $6k$ ([arXiv 2104.13866](https://arxiv.org/abs/2104.13866), [arXiv 2104.12695](https://arxiv.org/abs/2104.12695)). |
| 2023 | Künnemann, Mazowiecki, Schütze, Sinclair-Banks, Węgrzycki | Rackoff's exponent improved from $2^{O(d \log d)}$ to $2^{O(d)}$, matching Lipton, plus ETH lower bounds ([arXiv 2305.01581](https://arxiv.org/abs/2305.01581)). |
| 2024 | Fu, Yang, Zheng | $d$-VASS reachability in $\mathcal{F}_d$ ([ICALP 2024](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ICALP.2024.136)). |

---

## ***How It Works***

---

*One small example, solved forwards with Karp-Miller and backwards with minimal predecessors, then why the bounds hold, how practical tools prune, and how programs become nets.*

### Running Example: A Lock with Unbounded Thread Creation

Counters $(\texttt{idle}, \texttt{crit}, \texttt{lock})$, initial configuration $(0, 0, 1)$ (no threads, lock free). Three transitions, each with the tokens it needs and its effect:

| Transition | Needs $\mathrm{Pre}$ | Effect $C = \mathrm{Post} - \mathrm{Pre}$ | Meaning |
| --- | --- | --- | --- |
| `spawn` | $(0,0,0)$ | $(+1, 0, 0)$ | a new thread appears, idle |
| `acquire` | $(1,0,1)$ | $(-1, +1, -1)$ | an idle thread takes the free lock |
| `release` | $(0,1,0)$ | $(+1, -1, +1)$ | the thread leaves and frees the lock |

Bad states: `crit` $\ge 2$, the upward closure of $(0, 2, 0)$. Question: is $(0,2,0)$ coverable?

### Forward: The Karp-Miller Tree

Build a tree of configurations from the initial one. On each new node $x$, look at its ancestors: if some ancestor $x' < x$, the path from $x'$ to $x$ only adds tokens, so by monotonicity it can be repeated forever. Replace every coordinate where $x_i > x'_i$ by $\omega$. Stop a branch when its label already appeared on the path ([Blondin et al.](https://arxiv.org/pdf/1710.07258)).

```mermaid
flowchart TD
    A["(0,0,1)"] -->|spawn| B["(1,0,1) > (0,0,1)<br/>accelerate to (ω,0,1)"]
    B -->|spawn| C["(ω,0,1) seen: stop"]
    B -->|acquire| D["(ω,1,0)"]
    D -->|spawn| E["(ω,1,0) seen: stop"]
    D -->|release| F["(ω,0,1) seen: stop"]
```

The labels give the clover $\{(\omega,0,1), (\omega,1,0)\}$: any number of idle threads, and at most one token across `crit` and `lock` together. $(0,2,0)$ is below neither, so it is **not coverable**. The tree terminates because $\omega$ can be introduced at most $d$ times along a branch and Dickson's lemma rules out infinite branches without a comparable ancestor ([Blondin et al.](https://arxiv.org/pdf/1710.07258)).

Two caveats. The tree can be Ackermannian in size in the worst case (Cardoza, Lipton, Meyer, via [Leroux and Schmitz](https://arxiv.org/pdf/1903.08575)). And $\omega$ loses exact counts, so the tree decides coverability and boundedness but not reachability. The minimal coverability set can be computed with less memory than the full tree; Finkel, Haddad and Khmelnitsky's MinCov fixes an incomplete earlier algorithm and bounds its extra space by a double exponential ([FoSSaCS 2020](https://link.springer.com/chapter/10.1007/978-3-030-45231-5_13)).

### Backward: Minimal Predecessors to a Fixpoint

Work from the bad set instead. For a Petri-net transition $t$ and basis element $m$, the minimal configuration from which firing $t$ lands in $\uparrow m$ is

$$
\mathrm{pre}_t(m) = \max\bigl(\mathrm{Pre}(t),\; m - C(t)\bigr) \quad \text{(componentwise)} .
$$

Read it as: you need at least what $t$ consumes, and at least enough that after $t$'s effect you are still above $m$. Keep a basis, add new predecessors, and drop any element above another (it is subsumed). Stop when nothing new appears; the target is coverable iff the initial configuration is above some basis element ([Abdulla](https://user.it.uu.se/~parosha/tutorials/bsl10.pdf)).

| Step | Expand | New minimal predecessors | Basis after |
| --- | --- | --- | --- |
| 0 | | | $(0,2,0)$ |
| 1 | $(0,2,0)$ | `acquire`: $\max((1,0,1),(1,1,1)) = (1,1,1)$; `spawn` and `release` give subsumed points | $(0,2,0), (1,1,1)$ |
| 2 | $(1,1,1)$ | `spawn`: $(0,1,1)$, which subsumes $(1,1,1)$ | $(0,2,0), (0,1,1)$ |
| 3 | $(0,1,1)$ | `acquire`: $(1,0,2)$ | $(0,2,0), (0,1,1), (1,0,2)$ |
| 4 | $(1,0,2)$ | `spawn`: $(0,0,2)$, which subsumes $(1,0,2)$ | $(0,2,0), (0,1,1), (0,0,2)$ |
| 5 | $(0,0,2)$ | all predecessors subsumed | fixpoint |

The fixpoint says "bad is reachable from exactly the configurations with $\texttt{crit} + \texttt{lock} \ge 2$". The initial $(0,0,1)$ is above none of the three, so the system is safe. The basis has rediscovered the place invariant $\texttt{crit} + \texttt{lock} = 1$ from [[Petri Net Structural Reductions and Invariants]].

Termination: the elements added form a sequence with no $x_i \le x_j$ for $i < j$, which Dickson's lemma forbids from being infinite ([Abdulla](https://user.it.uu.se/~parosha/tutorials/bsl10.pdf)). The proof gives no useful bound by itself, which is why Rackoff's argument matters.

The analogy to compilers is direct. Backward coverability is a backward [[Dataflow Analysis]] whose lattice has infinite height but no infinite strictly increasing chains of upward-closed sets, so it terminates **without** widening. Karp-Miller's $\omega$ acceleration is the forward analogue of a widening in [[Abstract Interpretation]], except that it is exact for coverability.

### Rackoff: Why Coverability Is in EXPSPACE

Rackoff's argument is an induction on the number of counters. Suppose a target needs at most $B$ in each counter. If, along a covering run, some counter climbs above a large threshold, then for the rest of the run it can be treated as unbounded: no short remaining run in the other $d-1$ counters can drain it. So either all counters stay small (a finite search) or one counter goes high and the problem drops to dimension $d-1$. Unrolling gives a bound on the length of a **shortest** covering run, and a nondeterministic search over runs of that length needs only exponential space.

The bounds as stated today:

| Bound | Length of shortest covering run | Source |
| --- | --- | --- |
| Rackoff 1978 (Rosier-Yen form) | $n^{2^{O(d \log d)}}$ | [Künnemann et al.](https://arxiv.org/abs/2305.01581) |
| Lipton 1976 lower bound | $n^{2^{\Omega(d)}}$ needed | [Künnemann et al.](https://arxiv.org/abs/2305.01581) |
| Künnemann et al. 2023 | $n^{2^{O(d)}}$, so a deterministic $n^{2^{O(d)}}$-time algorithm; no $n^{2^{o(d)}}$ algorithm under ETH | [arXiv 2305.01581](https://arxiv.org/abs/2305.01581) |
| Czerwiński et al. 2026 | $n^{2^{O(g)}}$ with $g$ the geometric dimension (dimension of the cycle space) | [ICALP 2026](https://drops.dagstuhl.de/storage/00lipics/lipics-vol374-icalp2026/LIPIcs.ICALP.2026.177/LIPIcs.ICALP.2026.177.pdf) |

Here $n$ is the size of the (unary) system. In plain English: for a fixed number of counters coverability is polynomial in the size of the net, but the polynomial's degree is doubly exponential in the number of counters, and under the Exponential Time Hypothesis that dependence cannot be improved much.

### Pruning with Relaxations: QCover, ICover, FastForward

The backward algorithm wastes time on basis elements that are obviously unreachable. Cheap over-approximations of reachability prune them:

- **Continuous Petri nets** let transitions fire fractional amounts. If $m$ is not coverable continuously, it is not coverable at all. Continuous reachability is decidable in polynomial time (Fraca and Haddad), and QCover encodes it in linear-size existential rational arithmetic for an SMT solver. On 176 benchmark instances QCover decided 142, against 122 for BFC, 95 for Petrinizer and 74 for MIST; it was strongest on safe instances (105 of 115) and weaker on unsafe ones, where BFC led ([Blondin, Finkel, Haase, Haddad](https://arxiv.org/pdf/1510.05724)).
- **The state equation over $\mathbb{Q}$** ($M = M_0 + C \sigma$, $\sigma \ge 0$ rational) plus a sign analysis that removes transitions that can never fire. ICover showed this coincides with the continuous test on pre-processed nets and is cheaper, solving one more instance than QCover in about half the time (5,162 s vs 10,318 s total) ([Geffroy, Leroux, Sutre](https://arxiv.org/pdf/1607.05956)).
- **Guided forward search.** FastForward uses the rational state equation as a distance heuristic for A* and greedy best-first search, so it also returns short witnesses. With a 10-minute limit it was the only tool to decide all 61 coverable instances, though BFC remained faster ([Blondin, Haase, Offtermatt](https://arxiv.org/pdf/2010.07912)).

The idea is the one behind [[Petri Net Structural Reductions and Invariants]]: linear algebra is a fast, sound filter, and the exact search runs only on what it cannot settle.

### IC3 for Coverability

IC3 (see [[Craig Interpolation in Synthesis and Verification]] and [[Symbolic Model Checking]]) keeps frames $R_0, \dots, R_N$ that over-approximate configurations reachable in at most $i$ steps and refines them one blocked bad state at a time. Kloos, Majumdar, Niksic and Piskac adapted it to well-structured systems: frames are **downward-closed** sets, blocked states are **upward-closed** sets given by minimal elements, and generalisation enlarges a blocked set while keeping it relatively inductive. It terminates for "downward-finite" systems, which include Petri nets, broadcast protocols and lossy channel systems, and fails to terminate on a constructed example outside that class ([arXiv 1301.7321](https://arxiv.org/pdf/1301.7321)). Their tool IIC did well on uncoverable instances and poorly on several coverable multithreaded ones.

### Reachability: Decomposition and the Ackermann Story

Exact reachability is much harder because $\omega$ forgets counts. The classic algorithm (Mayr, Kosaraju, Lambert: KLMST) decomposes the system into pieces where every counter is either bounded or can be pumped in both directions, checks a linear-integer condition on each piece, and refines when the check is inconclusive. It builds Karp-Miller trees inside and is non-primitive-recursive ([Leroux and Schmitz](https://arxiv.org/pdf/1903.08575)).

| Result | Bound | Source |
| --- | --- | --- |
| Lower bound before 2019 | EXPSPACE-hard (Lipton) | [Leroux and Schmitz](https://arxiv.org/pdf/1903.08575) |
| STOC 2019 | TOWER-hard | same |
| LICS 2019 | in Ackermann; in $\mathcal{F}_{d+4}$ for fixed dimension $d$ | same |
| 2021 | Ackermann-complete; $\mathcal{F}_k$-hard in dimension $6k$ | [arXiv 2104.13866](https://arxiv.org/abs/2104.13866) |
| ICALP 2024 | $d$-VASS in $\mathcal{F}_d$ | [Fu, Yang, Zheng](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ICALP.2024.136) |
| CONCUR 2026 | $d$-VAS (no control states) in $\mathcal{F}_{d-2}$; 4-VAS in PSPACE; 5-VAS elementary | [Chen, Fu, Zheng](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.CONCUR.2026.24) |

$\mathcal{F}_k$ is the $k$-th level of the fast-growing (Grzegorczyk) hierarchy: $\mathcal{F}_3$ is TOWER, and the union over all $k$ is primitive recursive, while Ackermann sits above all of them. In low dimension the picture is concrete: 2-VASS reachability is in PSPACE and binary 1-VASS reachability is NP-complete ([ICALP 2026 intro](https://drops.dagstuhl.de/storage/00lipics/lipics-vol374-icalp2026/LIPIcs.ICALP.2026.177/LIPIcs.ICALP.2026.177.pdf)).

For a compiler writer the lesson is: if your abstraction needs exact reachability (for example "all tasks done"), expect no general tool and look for structure; if it needs coverability, the problem is hard in theory and often fast in practice.

### From Programs to Counters

| Source | Abstraction | Counters count | Property as coverability | Tool |
| --- | --- | --- | --- | --- |
| Multithreaded C / Boolean programs | predicate abstraction, then counter abstraction | threads per local state | "two threads in the critical section" | BFC ([Kaiser](https://ora.ox.ac.uk/objects/uuid:1d16b4b5-524a-40db-b7bf-062374f8679c/files/rdj52w503s)) |
| Erlang (Core Erlang fragment) | 0-CFA-style analysis builds an Actor Communicating System | processes per pid class and state; messages per mailbox, order forgotten | mailbox bounds, mutual exclusion | Soter, BFC back end ([arXiv 1303.2201](https://arxiv.org/pdf/1303.2201)) |
| Asynchronous programs (post a handler, run to completion) | handlers summarised by Parikh images, stitched into one net | pending tasks of each kind | global-state reachability; buffer boundedness | theory ([TOPLAS](https://arxiv.org/pdf/1011.0551)) |
| Java API synthesis | places are types, tokens are available values, transitions are methods | values of each type | reach the target signature (exact reachability, bounded search) | SyPet ([POPL 2017](https://research.cs.wisc.edu/wpis/abstracts/popl17.abs.html)) |

Details worth knowing from each:

- **BFC.** Kaiser's thesis notes that predicate abstraction of shared-memory programs loses monotonicity, and restores it with a closure operator before the counter system is well-structured. BFC then runs backward coverability while widening the set of safety queries gradually (fewer threads first), with a forward engine that soundly reports coverable states in parallel. It verifies the ticket lock for unbounded threads with a proof tree of 17 vertices ([Kaiser 2013](https://ora.ox.ac.uk/objects/uuid:1d16b4b5-524a-40db-b7bf-062374f8679c/files/rdj52w503s)).
- **Soter.** The [[Control-Flow Analysis for Higher-Order Programs]] machinery (a 0-CFA-like abstract semantics) builds the counter model in polynomial time. Properties that depend on mailbox order or on the call stack cannot be proved, because the abstraction forgets both ([arXiv 1303.2201](https://arxiv.org/pdf/1303.2201)).
- **Asynchronous programs.** Safety and buffer boundedness are EXPSPACE-complete; fair termination is polynomial-time equivalent to Petri net reachability; letting handlers cancel pending tasks keeps safety decidable but makes boundedness undecidable, and testing for "no pending tasks" makes safety undecidable ([Ganty and Majumdar](https://arxiv.org/pdf/1011.0551)). The last point is the zero-test problem: a VASS cannot test a counter for zero, and adding that test gives a Minsky machine.
- **SyPet.** Uses a compact Petri-net model of an API and reachability analysis to find call sequences that might implement a signature, then checks candidates with tests ([POPL 2017 abstract](https://research.cs.wisc.edu/wpis/abstracts/popl17.abs.html)); see [[Program Synthesis]]. FastForward's benchmarks include 30 SyPet instances ([arXiv 2010.07912](https://arxiv.org/pdf/2010.07912)).

---

## ***Where It Is Now***

---

*As of December 2026: coverability's complexity is understood down to fine-grained and parameterised bounds, reachability's upper bounds keep dropping by dimension, and the practical tools are a decade old and mostly unchanged.*

- **Parameterised coverability (IPEC 2025).** Pilipczuk, Schmitz and Sinclair-Banks show coverability parameterised by dimension, with unary numbers, is XNL-complete; with binary numbers it is para-PSPACE-complete. Fixed-parameter tractability by the size of the system is open ([arXiv 2511.19212](https://arxiv.org/pdf/2511.19212), v2 December 10, 2025).
- **Geometric dimension (ICALP 2026).** Czerwiński, Guttenberg, Orlikowski, Sinclair-Banks and Zheng replace the number of counters $d$ by the dimension $g$ of the cycle space: coverability witnesses of length $n^{2^{O(g)}}$, unboundedness witnesses of length $n^{2^{O(g \log g)}}$, polynomial-size witnesses when $g$ is fixed. They also show reachability is TOWER-hard for SCC dimension 4 ([ICALP 2026](https://drops.dagstuhl.de/storage/00lipics/lipics-vol374-icalp2026/LIPIcs.ICALP.2026.177/LIPIcs.ICALP.2026.177.pdf); [arXiv 2602.15483](https://arxiv.org/pdf/2602.15483)). For counter-abstracted programs this is good news: many counters can share few independent cycles.
- **VAS reachability by dimension (CONCUR 2026).** Chen, Fu and Zheng refine Rackoff's extraction technique into a "pumpability" analysis: $\mathcal{F}_{d-2}$ for $d$-dimensional VAS, PSPACE for 4-VAS and ELEMENTARY for 5-VAS ([CONCUR 2026](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.CONCUR.2026.24), published August 24, 2026).
- **Tools.** The tools compared in the literature are still MIST, BFC, Petrinizer, QCover, ICover, IIC, MinCov and FastForward, with benchmark suites going back to the 2015 QCover collection ([arXiv 2010.07912](https://arxiv.org/pdf/2010.07912)). I found no newer general-purpose coverability checker in 2025 to 2026 sources. For bounded nets, the Model Checking Contest tools in [[Petri Net Structural Reductions and Invariants]] are where engineering effort has gone.

---

## ***Trade-offs & Open Problems***

---

*Forward or backward, exact or relaxed, and the gap between what the abstraction can express and what the program needs.*

| Approach | Strength | Weakness |
| --- | --- | --- |
| Karp-Miller / MinCov (forward) | decides coverability and boundedness at once; gives the whole clover | worst-case Ackermannian tree; memory |
| Backward with minimal bases | simple; basis is a readable proof (an inductive upward-closed set) | basis can blow up; no witness run for free |
| Relaxation-pruned backward (QCover, ICover) | fast on safe instances | weaker on unsafe ones |
| Guided forward (FastForward) | short witnesses; decided all coverable benchmarks | needs an LP/MILP solver; slower than BFC |
| IC3 (IIC) | incremental, inductive invariants | struggled on some coverable thread benchmarks |

- **Expressiveness.** No zero tests and no ordered mailboxes in the basic model. Small extensions bite: in asynchronous programs, a test for "no pending tasks" makes safety undecidable ([Ganty and Majumdar](https://arxiv.org/pdf/1011.0551)), and the generalised Karp-Miller procedure does not terminate on transfer Petri nets or broadcast protocols ([Blondin et al.](https://arxiv.org/pdf/1710.07258)).
- **Abstraction loses monotonicity.** Predicate abstraction of real programs is not automatically well-structured; BFC needs a monotonic closure, which adds behaviours and so over-approximates further ([Kaiser](https://ora.ox.ac.uk/objects/uuid:1d16b4b5-524a-40db-b7bf-062374f8679c/files/rdj52w503s)).
- **Reachability's gap in fixed dimension.** Upper bounds ($\mathcal{F}_d$ for VASS, $\mathcal{F}_{d-2}$ for VAS) and lower bounds ($\mathcal{F}_k$-hard in dimension $6k$) still do not meet dimension by dimension, so the exact complexity for most fixed dimensions is open ([CONCUR 2026](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.CONCUR.2026.24); [arXiv 2104.13866](https://arxiv.org/abs/2104.13866)).
- **Fine-grained coverability.** Matching upper and conditional lower bounds exist in dimension, but bounded VASS still show gaps (for fixed $d$, $n^{d-2-o(1)}$ lower vs $O(n^{d+1})$ upper) ([Künnemann et al.](https://arxiv.org/abs/2305.01581)).
- **Tools lag theory.** New structural parameters like geometric dimension have not, as far as I found, been turned into tool heuristics.

---

## ***Resources***

---

*Primary papers first, then the tools and program-verification uses.*

**Foundations and complexity**
- Karp and Miller, Parallel program schemata, JCSS 1969 ([record](https://portal.mardi4nfdi.de/wiki/Publication:2540014)).
- Abdulla, [Well (and Better) Quasi-Ordered Transition Systems](https://user.it.uu.se/~parosha/tutorials/bsl10.pdf), Bulletin of Symbolic Logic (author's copy).
- Blondin, Finkel, Goubault-Larrecq, [Forward Analysis for WSTS, Part III: Karp-Miller Trees](https://arxiv.org/pdf/1710.07258), extended version of FSTTCS 2017.
- Finkel, Haddad, Khmelnitsky, [Minimal Coverability Tree Construction Made Complete and Efficient](https://link.springer.com/chapter/10.1007/978-3-030-45231-5_13), FoSSaCS 2020.
- Künnemann, Mazowiecki, Schütze, Sinclair-Banks, Węgrzycki, [Coverability in VASS Revisited: Improving Rackoff's Bound to Obtain Conditional Optimality](https://arxiv.org/abs/2305.01581), 2023.
- Leroux and Schmitz, [Reachability in Vector Addition Systems is Primitive-Recursive in Fixed Dimension](https://arxiv.org/pdf/1903.08575), LICS 2019.
- Czerwiński and Orlikowski, [Reachability in Vector Addition Systems is Ackermann-complete](https://arxiv.org/abs/2104.13866); Leroux, [The Reachability Problem for Petri Nets is Not Primitive Recursive](https://arxiv.org/abs/2104.12695), both 2021.
- Fu, Yang, Zheng, [Improved Algorithm for Reachability in d-VASS](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ICALP.2024.136), ICALP 2024.
- Pilipczuk, Schmitz, Sinclair-Banks, [A Note on the Parameterised Complexity of Coverability in Vector Addition Systems](https://arxiv.org/pdf/2511.19212), IPEC 2025.
- Czerwiński, Guttenberg, Orlikowski, Sinclair-Banks, Zheng, [Exploring VASS Parameterised by Geometric Dimension](https://drops.dagstuhl.de/storage/00lipics/lipics-vol374-icalp2026/LIPIcs.ICALP.2026.177/LIPIcs.ICALP.2026.177.pdf), ICALP 2026.
- Chen, Fu, Zheng, [Improving Reachability in Vector Addition Systems Through Pumpability](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.CONCUR.2026.24), CONCUR 2026.

**Algorithms and tools**
- Blondin, Finkel, Haase, Haddad, [Approaching the Coverability Problem Continuously](https://arxiv.org/pdf/1510.05724) (QCover).
- Geffroy, Leroux, Sutre, [Occam's Razor Applied to the Petri Net Coverability Problem](https://arxiv.org/pdf/1607.05956) (ICover).
- Kloos, Majumdar, Niksic, Piskac, [Incremental, Inductive Coverability](https://arxiv.org/pdf/1301.7321) (IIC).
- Blondin, Haase, Offtermatt, [Directed Reachability for Infinite-State Systems](https://arxiv.org/pdf/2010.07912) (FastForward).

**Programs as counter systems**
- Kaiser, [Monotonicity in Shared-Memory Program Verification](https://ora.ox.ac.uk/objects/uuid:1d16b4b5-524a-40db-b7bf-062374f8679c/files/rdj52w503s), Oxford DPhil thesis 2013 (BFC).
- D'Osualdo, Kochems, Ong, [Automatic Verification of Erlang-Style Concurrency](https://arxiv.org/pdf/1303.2201) (Soter).
- Ganty and Majumdar, [Algorithmic Verification of Asynchronous Programs](https://arxiv.org/pdf/1011.0551), TOPLAS.
- Feng, Martins, Wang, Dillig, Reps, [Component-Based Synthesis for Complex APIs](https://research.cs.wisc.edu/wpis/abstracts/popl17.abs.html), POPL 2017 (SyPet).

---

## ***Related Notes***

---

*The finite-state Petri-net techniques this extends to infinite state, the fixpoint analyses it resembles, and the program analyses that produce counter systems.*

- [[Well-Structured Transition Systems]]: the general wqo framework this note's algorithms are instances of, with lossy channels, broadcast protocols, reset nets and their much higher complexity.
- [[Petri Net Structural Reductions and Invariants]]: the incidence matrix, state equation and place invariants that coverability tools use for pruning.
- [[Presburger Arithmetic and Quantifier Elimination]]: semilinear sets, the shape many reachable counter sets take, and the logic that defines them.
- [[Partial Order Reduction]]: interleaving reduction for bounded systems; unbounded ones need the methods here.
- [[Saturation and Decision Diagrams for State Spaces]] and [[Symbolic Model Checking]]: symbolic state-space methods for bounded nets.
- [[Craig Interpolation in Synthesis and Verification]]: interpolation and IC3, which IIC adapts to well-structured systems.
- [[Hardware Model Checking with IC3 and k-Induction]] (planned): IC3/PDR on finite-state hardware, the original setting of IIC's algorithm.
- [[Net Unfoldings and Event Structures]] (planned): concurrency-aware exploration of bounded nets.
- [[Parameterized Verification and Counter Abstraction]]: the wider problem of verifying any number of processes, with cutoffs, truncated counters and threshold automata.
- [[Symmetry Reduction]] (planned): the finite-state cousin of counter abstraction, which also forgets thread identities.
- [[LTL Model Checking and Büchi Automata]] (planned): liveness, which for VASS needs reachability-level machinery.
- [[Dataflow Analysis]] and [[Abstract Interpretation]]: fixpoints, widening, and why wqo-based iteration terminates without it.
- [[Control-Flow Analysis for Higher-Order Programs]]: the 0-CFA-style analysis Soter uses to build its counter model.
- [[Program Synthesis]]: SyPet's Petri-net search for API call sequences.
- [[Loop Invariants and Hoare Logic]]: inductive invariants; a backward coverability basis is one.
- [[Formal Methods in Practice]]: explicit-state model checking and state explosion in distributed protocols.
