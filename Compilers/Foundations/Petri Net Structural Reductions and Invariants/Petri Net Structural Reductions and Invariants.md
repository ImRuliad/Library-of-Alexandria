---
tags:
  - compilers
  - foundations
  - verification
  - model-checking
  - petri-nets
  - invariants
  - structural-reductions
  - linear-algebra
  - smt
status: complete
sources:
  - https://www.informatik.uni-hamburg.de/TGI/pnbib/m/murata_tadao12.html
  - https://link.springer.com/chapter/10.1007/BFb0016204
  - https://link.springer.com/doi/10.1007/BFb0046845
  - https://www.informatik.uni-hamburg.de/TGI/pnbib/c/colom_j_m7.html
  - https://link.springer.com/content/pdf/10.1007/3-540-61055-3_41.pdf
  - https://arxiv.org/pdf/1807.02973
  - https://vbn.aau.dk/ws/files/307431685/Stubborn_Versus_Structural_Reductions_for_Petri_Nets.pdf
  - https://arxiv.org/abs/2005.12911v1
  - https://arxiv.org/html/2005.12911v4
  - https://arxiv.org/pdf/2302.02686
  - https://arxiv.org/pdf/2306.01466v3
  - https://lmcs.episciences.org/15718
  - https://homes.cs.aau.dk/~srba/files/JLS:TACAS:25.pdf
  - https://arxiv.org/abs/2104.13866
  - https://arxiv.org/abs/2104.12695
  - https://mcc.lip6.fr/2026/
  - https://mcc.lip6.fr/2026/pdf/MCC-2026-results.pdf
  - https://arxiv.org/pdf/2609.34928
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Nets, Markings and the Incidence Matrix|Nets, Markings and the Incidence Matrix]]
    - [[#The State Equation|The State Equation]]
    - [[#P-Semiflows and Place Invariants|P-Semiflows and Place Invariants]]
    - [[#T-Semiflows|T-Semiflows]]
    - [[#Siphons and Traps|Siphons and Traps]]
    - [[#Worked Example: Two Processes and a Lock|Worked Example: Two Processes and a Lock]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Computing Semiflows|Computing Semiflows]]
    - [[#The Reduction Rule Families|The Reduction Rule Families]]
    - [[#What Each Rule Preserves|What Each Rule Preserves]]
    - [[#Reduction Equations and Counting Markings|Reduction Equations and Counting Markings]]
    - [[#The ITS-Tools Loop: Reduce, Prove, Sample|The ITS-Tools Loop: Reduce, Prove, Sample]]
    - [[#Reductions Plus Partial Order Reduction in Tapaal|Reductions Plus Partial Order Reduction in Tapaal]]
    - [[#Temporal Logic After Reduction|Temporal Logic After Reduction]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Before exploring a Petri net's states, modern checkers read its structure: linear invariants prove many properties outright, and reduction rules shrink the net while keeping the property's answer. This structural work, plus SMT and random walks, now settles most queries in the Model Checking Contest before any state-space engine runs.*

- A Petri net's **incidence matrix** $C$ gives a linear over-approximation of reachability, the **state equation** $M = M_0 + C\vec\sigma$. If it has no solution, the target marking is unreachable.
- A **P-semiflow** $y \ge 0$ with $y^\top C = 0$ is a weighted token sum that never changes. It proves facts like mutual exclusion without visiting a single state.
- A **structural reduction** rewrites the net into a smaller one (fuse a chain of places, drop a redundant place or a dead transition) such that the property holds on the small net if and only if it holds on the big one.
- Reductions come with a **preservation class**: some keep deadlocks, some only safety (reachability) properties, some stutter-insensitive [[LTL Model Checking and Büchi Automata|LTL]]. Using a rule outside its class gives wrong answers.
- The TINA team keeps a **system of linear equations** linking the original and reduced markings. Counting the original net's states then becomes counting integer points, the problem of [[Ehrhart Polynomials and Counting Integer Points]].
- In the 2020 contest, Thierry-Mieg reported that ITS-Tools' reductions plus SMT plus random walks produced "the vast majority of answers", not its decision-diagram back end ([arXiv 2005.12911](https://arxiv.org/html/2005.12911v4)).

---

## ***The Problem***

---

*Concurrent systems have far more states than anyone can enumerate, and even the best symbolic encodings run out of memory. Structure is cheap to read and often enough to answer the question, so it pays to try it first.*

A Petri net models concurrency directly: places hold tokens, and a transition fires by taking tokens from its input places and putting tokens on its output places. Ten independent processes with ten local states each already give $10^{10}$ global states. [[Symbolic Model Checking]] and [[Saturation and Decision Diagrams for State Spaces|saturation]] compress such sets, but their memory still depends on the variable order and on how regular the set is.

Many questions do not need the whole set:

- "Can both processes be in their critical section at once?" is answered by one linear equation that holds in every reachable marking.
- "Can this transition ever fire?" is often answered by noticing that its input place starts empty and nothing ever fills it.
- "How many states are there?" can sometimes be answered by a formula, if the net reduces to a small core plus linear bookkeeping.

The same idea runs through compilers. A compiler simplifies a program (dead-code elimination, block merging, constant propagation) before an expensive analysis or code generation, and the simplification must keep the meaning. Structural reductions are that simplification for nets, with "meaning" narrowed to "the answer to this property". Place invariants are the net-level cousin of the linear invariants that [[Abstract Interpretation]] finds with polyhedra and that [[Loop Invariants and Hoare Logic]] asks a programmer for.

The hard part is soundness. Reachability in Petri nets (equivalently, [[Vector Addition Systems and Coverability|vector addition systems]]) is Ackermann-complete, a result from 2021 that settled a question open for 45 years ([Czerwiński and Orlikowski](https://arxiv.org/abs/2104.13866); [Leroux](https://arxiv.org/abs/2104.12695)). Nothing structural can be complete. What it can be is fast, sound for a stated class of properties, and right on most real models.

---

## ***Foundations***

---

*Four ideas carry the subject: the incidence matrix, the state equation it gives, the invariants in its left and right null spaces, and the siphons and traps that capture what linear algebra misses.*

### Nets, Markings and the Incidence Matrix

A place/transition net has places $P$, transitions $T$, and arc weights $\mathrm{Pre}(p,t)$ (tokens $t$ consumes from $p$) and $\mathrm{Post}(p,t)$ (tokens $t$ produces on $p$). A **marking** $M \in \mathbb{N}^{|P|}$ counts tokens per place. Transition $t$ is enabled at $M$ when $M(p) \ge \mathrm{Pre}(p,t)$ for every $p$, and firing it gives $M'(p) = M(p) - \mathrm{Pre}(p,t) + \mathrm{Post}(p,t)$.

The **incidence matrix** is $C = \mathrm{Post} - \mathrm{Pre}$, one row per place and one column per transition. Column $t$ is the net change that firing $t$ makes. The standard survey of these definitions is [Murata 1989](https://www.informatik.uni-hamburg.de/TGI/pnbib/m/murata_tadao12.html) (Proceedings of the IEEE 77(4), 541 to 580).

$C$ forgets one thing: a **self-loop** (read arc), where $t$ takes a token from $p$ and puts it back, contributes $0$ to $C$ even though $p$ must be marked for $t$ to fire. That gap is behind most spurious answers below.

### The State Equation

If a firing sequence $\sigma$ leads from $M_0$ to $M$, and $\vec\sigma \in \mathbb{N}^{|T|}$ counts how often each transition fires in it (its Parikh vector), then

$$M = M_0 + C\,\vec\sigma.$$

*In plain English: the final marking is the start plus the net effect of every firing, added up in any order.* Order disappears, so the equation is necessary but not sufficient. Esparza and Melzer put it as "If the marking equation has no solution, then M is not reachable from M0", and call the method "only a semidecision method" ([TACAS 1996](https://link.springer.com/content/pdf/10.1007/3-540-61055-3_41.pdf)).

A tiny spurious case: transition $t$ needs a token in $p$ and a token in $q$, moves the $p$ token to $r$, and returns the $q$ token. Start with one token in $p$ and none in $q$. Column $t$ of $C$ is $(-1, 0, +1)$ over $(p, q, r)$, so $\vec\sigma = (1)$ solves the equation for target $\{r\}$. But $t$ can never fire, because nothing ever marks $q$.

### P-Semiflows and Place Invariants

A **P-semiflow** is a nonzero $y \in \mathbb{N}^{|P|}$ with $y^\top C = 0$. Multiply the state equation by $y^\top$:

$$y^\top M = y^\top M_0 + \underbrace{y^\top C}_{=\,0}\,\vec\sigma = y^\top M_0.$$

*In plain English: the $y$-weighted token count is the same in every reachable marking, whatever fires.* That is a **place invariant**. Its support (places with $y(p) > 0$) is a set of places that tokens move around but never leave. A net covered by P-semiflows is bounded, since every place sits in some sum that equals a constant.

Allowing negative entries gives **flows**, which form a vector space with a basis computable in polynomial time. Requiring $y \ge 0$ gives **semiflows**, which form a cone. Colom and Silva describe minimal P-semiflows as the extremal directions of that cone and compare Fourier-Motzkin-based algorithms for them, whose complexity they call a central problem ([Petri Nets 1989; LNCS 483](https://www.informatik.uni-hamburg.de/TGI/pnbib/c/colom_j_m7.html)).

### T-Semiflows

A **T-semiflow** is a nonzero $x \in \mathbb{N}^{|T|}$ with $C x = 0$: firing each transition $x(t)$ times returns the net to where it started, if such a sequence can fire at all. T-semiflows describe the repetitive behaviour of a net, such as one full round of a protocol. They are necessary for a bounded net to run forever (a cycle of markings needs one), which links them to liveness and to the throughput analysis used for marked graphs in [[Dynamically Scheduled HLS and Elastic Circuits|elastic circuits]].

### Siphons and Traps

Linear algebra cannot see that a place stays empty. Two set-based notions can:

| Notion | Definition | Property | Typical use |
| --- | --- | --- | --- |
| **Siphon** $S$ | every transition that puts a token into $S$ also takes one from $S$ | an empty siphon stays empty | transitions that need a token from an unmarked siphon are dead |
| **Trap** $R$ | every transition that takes a token from $R$ also puts one into $R$ | a marked trap stays marked | rules out markings that empty an initially marked trap |

Esparza and Melzer add a linear "trap equation" to the state equation and solve both as one mixed integer program; with it they "automatically prove mutual exclusion of five mutual exclusion algorithms" and prove deadlock-freedom of a nine-process slotted ring in 0.68 s, against 4,080 s reported for building a BDD in earlier work ([TACAS 1996](https://link.springer.com/content/pdf/10.1007/3-540-61055-3_41.pdf)). In the spurious example above, $\{q\}$ is an unmarked siphon, which is exactly what kills $t$.

### Worked Example: Two Processes and a Lock

Each process cycles idle → wait → critical section → idle; entering needs the lock token. Places, in order: $\mathit{idle}_1, \mathit{wait}_1, \mathit{cs}_1, \mathit{idle}_2, \mathit{wait}_2, \mathit{cs}_2, \mathit{lock}$. Transitions: $\mathit{req}_i$, $\mathit{enter}_i$ (also takes the lock), $\mathit{leave}_i$ (returns it). Initially $\mathit{idle}_1 = \mathit{idle}_2 = \mathit{lock} = 1$.

```mermaid
flowchart LR
    i1((idle1)) --> r1[req1] --> w1((wait1)) --> e1[enter1] --> c1((cs1)) --> l1[leave1] --> i1
    i2((idle2)) --> r2[req2] --> w2((wait2)) --> e2[enter2] --> c2((cs2)) --> l2[leave2] --> i2
    k((lock)) --> e1
    k --> e2
    l1 --> k
    l2 --> k
```

The incidence matrix (rows are places, columns $\mathit{req}_1, \mathit{enter}_1, \mathit{leave}_1, \mathit{req}_2, \mathit{enter}_2, \mathit{leave}_2$):

$$C = \begin{pmatrix}
-1 & 0 & +1 & 0 & 0 & 0 \\
+1 & -1 & 0 & 0 & 0 & 0 \\
0 & +1 & -1 & 0 & 0 & 0 \\
0 & 0 & 0 & -1 & 0 & +1 \\
0 & 0 & 0 & +1 & -1 & 0 \\
0 & 0 & 0 & 0 & +1 & -1 \\
0 & -1 & +1 & 0 & -1 & +1
\end{pmatrix}$$

Three P-semiflows, each checked by $y^\top C = 0$:

| Semiflow | Invariant | Reading |
| --- | --- | --- |
| $\mathit{idle}_1 + \mathit{wait}_1 + \mathit{cs}_1$ | $= 1$ | process 1 is in exactly one local state |
| $\mathit{idle}_2 + \mathit{wait}_2 + \mathit{cs}_2$ | $= 1$ | same for process 2 |
| $\mathit{cs}_1 + \mathit{cs}_2 + \mathit{lock}$ | $= 1$ | so $\mathit{cs}_1 + \mathit{cs}_2 \le 1$: mutual exclusion holds |

The third row proves the safety property with no state exploration. The T-semiflow $\mathit{req}_1 + \mathit{enter}_1 + \mathit{leave}_1$ is one full round of process 1.

Now reduce. $\mathit{req}_1$ has $\mathit{idle}_1$ as its only input and $\mathit{wait}_1$ as its only output, nothing else takes from $\mathit{idle}_1$ and nothing else feeds $\mathit{wait}_1$. A token in $\mathit{idle}_1$ can always move on, so the two places can be fused into one place $a_1$ with the **reduction equation** $a_1 = \mathit{idle}_1 + \mathit{wait}_1$, and $\mathit{req}_1$ disappears. This is the chain agglomeration of [Berthomieu, Le Botlan and Dal Zilio](https://arxiv.org/pdf/1807.02973). Doing the same for process 2 leaves five places and four transitions:

| Reduced marking $(a_1, \mathit{cs}_1, a_2, \mathit{cs}_2, \mathit{lock})$ | Original markings it stands for |
| --- | --- |
| $(1, 0, 1, 0, 1)$ | $2 \times 2 = 4$ (each $a_i$ token is idle or waiting) |
| $(0, 1, 1, 0, 0)$ | $2$ |
| $(1, 0, 0, 1, 0)$ | $2$ |

Three reduced markings stand for $4 + 2 + 2 = 8$ original ones, and $3 \times 3 - 1 = 8$ (two processes, minus the forbidden both-in-critical-section state) agrees. Both counts, and all three invariants, were checked by enumerating both nets in a short Python script; no Petri net tool was run. The mutual-exclusion invariant survives the reduction because no observed place was touched.

---

## ***How We Got Here***

---

*Reduction rules for nets are as old as the 1980s; what changed after 2018 is that tools started applying dozens of them automatically, interleaved with SMT, and won the contest with them.*

```mermaid
timeline
    1986 : Berthelot, transformations preserving boundedness, liveness, home states (APN 1985, LNCS 222)
    1987 : Berthelot, transformations and decompositions of nets (LNCS 254)
    1989 : Murata's survey (Proc. IEEE) and Colom-Silva on computing minimal P-semiflows
    1996 : Esparza-Melzer, state equation plus traps as integer programming
    2018 : Berthomieu-Le Botlan-Dal Zilio count markings through reductions (tedd)
    2019 : Bønneland et al., structural plus stubborn reductions in Tapaal (JLAMP)
    2020 : Thierry-Mieg, 22 rules plus SMT plus random walks win MCC reachability and deadlock
    2021 : Reachability shown Ackermann-complete; polyhedral reductions (Amat et al.)
    2023 : Automated proofs of polyhedral reductions (Reductron)
    2025 : Reductions for stutter-sensitive LTL (LMCS); token elimination in Tapaal
    2026 : MCC 2026, Tapaal and ITS-Tools take the formula and property awards
```

- **Rules as hand tools (1980s).** Berthelot gave transformations that preserve boundedness, safety, coverage by S-invariants, proper termination, home states, unavoidable states and liveness ([LNCS 222](https://link.springer.com/chapter/10.1007/BFb0016204)), and in 1987 a set preserving boundedness, deadlock freeness, liveness and S-invariant coverage, plus a decomposition method ([LNCS 254](https://link.springer.com/doi/10.1007/BFb0046845)). These were used to simplify a net before reasoning about it by hand.
- **Linear algebra as a verifier (late 1980s to 1990s).** Semiflow computation by Fourier-Motzkin elimination ([Colom and Silva](https://www.informatik.uni-hamburg.de/TGI/pnbib/c/colom_j_m7.html)) and the state equation plus traps as an integer program ([Esparza and Melzer](https://link.springer.com/content/pdf/10.1007/3-540-61055-3_41.pdf)) turned invariants into automatic proofs.
- **Reductions with bookkeeping (2018).** The TINA team kept a linear equation for every reduction step, so the reduced net's state space could be expanded back exactly ([arXiv 1807.02973](https://arxiv.org/pdf/1807.02973)).
- **Reductions as a contest engine (2019 to 2020).** Tapaal combined structural reductions with stubborn sets ([Bønneland et al.](https://vbn.aau.dk/ws/files/307431685/Stubborn_Versus_Structural_Reductions_for_Petri_Nets.pdf)); ITS-Tools combined 22 rules with Z3 and random walks and won MCC 2020's reachability and deadlock categories ([Thierry-Mieg](https://arxiv.org/html/2005.12911v4)).

---

## ***How It Works***

---

*A modern pipeline computes invariants, applies rules until nothing changes, hands the reduced net and a translated property to SMT and to a random walker, and only then calls a state-space engine.*

### Computing Semiflows

- **Flows** (any sign) are the left null space of $C$, found by Gaussian elimination in polynomial time. ITS-Tools adds these to its SMT encoding first and asserts semiflows when found ([arXiv 2005.12911](https://arxiv.org/html/2005.12911v4)).
- **Minimal semiflows** are the extremal rays of $\{y \ge 0 : y^\top C = 0\}$. The classic method is Fourier-Motzkin elimination over the transitions, one column at a time, pruning non-minimal rows ([Colom and Silva](https://www.informatik.uni-hamburg.de/TGI/pnbib/c/colom_j_m7.html)). Their number can grow quickly with the net, so tools compute a generating set rather than every invariant.
- **Uses beyond proofs.** Semiflows guide decision-diagram variable orders: in the 18-algorithm comparison on Petri nets, Gradient-P, which uses P-semiflows, found the single best order most often (see [[Saturation and Decision Diagrams for State Spaces#Variable Order: Sloan, FORCE and Friends|Variable Order]]).
- **Colored nets.** Capra (Milan, arXiv September 2026) verifies symbolic P- and T-semiflows for an extension of symmetric nets with the SNexpression calculator, alongside GreatSPN for unfolding; one symbolic P-semiflow in his production-line example stands for $N^2 K = 8$ ordinary ones ([arXiv 2609.34928](https://arxiv.org/pdf/2609.34928)).

### The Reduction Rule Families

Rule sets differ between tools, but they fall into the same families. The 22 ITS-Tools rules ([arXiv 2005.12911](https://arxiv.org/html/2005.12911v4)) and Tapaal's rules A to I ([Bønneland et al.](https://vbn.aau.dk/ws/files/307431685/Stubborn_Versus_Structural_Reductions_for_Petri_Nets.pdf)) line up like this:

| Family | What it does | ITS-Tools rules | Tapaal rules | Compiler analogue |
| --- | --- | --- | --- | --- |
| Duplicate or dominated transitions | drop $t$ if it is $k$ times another transition, or has the same effect with more preconditions | 1, 2, 3 | D | common subexpression elimination |
| Useless transitions | drop transitions with no net effect, no outputs, or that can never be enabled | 4, 5, 22 | E, G | dead-code elimination |
| Redundant places | drop places that are copies, constant, never marked, never the only reason a transition is disabled (implicit places), or merge places with equivalent futures | 7 to 13, 21 | C, F | removing a variable that is always equal to another |
| Agglomeration | fuse a place's producers and consumers into combined transitions, removing the place | 14 to 17 | A, B | block merging, inlining a straight-line step |
| Graph-based cuts | keep only the part of the net that can influence the property (its "prefix of interest"), or collapse a strongly connected set of free places | 18, 19, 20 | H, I | slicing |

Two rules lean on a solver: ITS-Tools' implicit-place rule drops a place "if the SMT solver proves it never disables a transition on its own", and its dead-transition rule drops a transition the solver proves is never enabled ([arXiv 2005.12911](https://arxiv.org/html/2005.12911v4)). Rule 10 removes a maximal unmarked siphon, which handles the spurious example in [[#The State Equation|The State Equation]].

### What Each Rule Preserves

A reduction is only correct relative to a class of properties. The tools tag every rule:

| Rule (ITS-Tools numbering) | Deadlock | Safety / reachability | Note |
| --- | --- | --- | --- |
| 1 to 3, 7 to 15, 17 to 18, 21, 22 | yes | yes | the "both" group |
| 4 neutral, 5 sink transition, 16 free agglomeration, 20 safety prefix | no | yes | may create or hide deadlocks |
| 6 source transition, 19 deadlock prefix | yes | no | a source transition means no deadlock at all |

Free agglomeration (rule 16) relaxes pre-agglomeration's conditions; it "may lose deadlocks, but preserves safety", and the paper calls it new ([arXiv 2005.12911](https://arxiv.org/html/2005.12911v4)). Tapaal states that its rules "A to F and H are moreover correct also for the deadlock formula", while G and I can create or remove deadlocks ([Bønneland et al.](https://vbn.aau.dk/ws/files/307431685/Stubborn_Versus_Structural_Reductions_for_Petri_Nets.pdf)).

The property itself is part of the input. A place the formula mentions (its **support**) may not be removed or fused, which is why the reduction in the worked example kept $\mathit{cs}_1$, $\mathit{cs}_2$ and $\mathit{lock}$.

### Reduction Equations and Counting Markings

The TINA approach writes a reduction as a triple $(N_1, Q, N_2)$, where $Q$ is a linear system relating markings of the original net $N_1$ and the reduced net $N_2$ ([Berthomieu, Le Botlan, Dal Zilio](https://arxiv.org/pdf/1807.02973)). Its rules:

- **T**, redundant transitions (identity or duplicate), which leave the state space unchanged.
- **R**, redundant places, with an equation $k \cdot p = \rho(m)$ giving $p$ from other places.
- **A**, chain and loop agglomeration, with $m(a) = \sum m(p)$ over the fused places.
- **L**, source-sink pairs, with a bound $p \le k$.

Each reduced marking stands for the set of original markings that satisfy $Q$, a set of integer points in a polyhedron. If the net reduces to nothing, its state space is just the nonnegative integer solutions of $Q$, and the count is a lattice-point count. The number of ways to spread $x$ tokens over $k$ fused places is $\binom{x+k-1}{k-1}$; on HouseConstruction-10 a sub-part sums such terms into the polynomial $\tfrac18 n^4 + \tfrac{11}{12} n^3 + \tfrac{19}{8} n^2 + \tfrac{31}{12} n + 1$, and the whole net gives a degree-18 polynomial in the initial tokens. Counting uses LattE for systems "with, say, less than 50 variables", or the authors' own combinatorial method for "systems with many variables (say thousands)" ([arXiv 1807.02973](https://arxiv.org/pdf/1807.02973)).

Results reported there: about 19% of contest models are fully reducible; Kanban-1000 is counted in 0.11 s against the contest's best 240 s, HouseConstruction-100 in 0.4 s against 630 s; partially reducible nets gain less (Referendum-1000 speedup 2, Peterson-4 speedup 13).

The same equations answer reachability. Amat, Dal Zilio and Le Botlan call this a **polyhedral reduction** (or polyhedral abstraction): reachable markings of $N_1$ are partitioned into convex sets, one per reachable marking of $N_2$. Their Kong tool lifts a target marking through a "token flow graph" built from the equations and checks the result on the reduced net; on instances that reduce by at least half, it "almost double[s]" the reachability queries answered in five minutes (357 versus 181 with the Sift explorer alone) and computes 30% more full concurrency matrices than Cæsar.Bdd ([arXiv 2302.02686](https://arxiv.org/pdf/2302.02686)). Proving that a new rule is a valid polyhedral reduction is undecidable in general; their Reductron tool checks rules with Z3 and the FAST acceleration tool in under a second for most rules (14 s for the largest example) ([arXiv 2306.01466](https://arxiv.org/pdf/2306.01466v3)).

### The ITS-Tools Loop: Reduce, Prove, Sample

Thierry-Mieg's approach alternates three engines on one net until none makes progress ([arXiv 2005.12911](https://arxiv.org/html/2005.12911v4)):

```mermaid
flowchart TD
    A["Net + properties"] --> R["Structural reductions (22 rules)"]
    R --> S["SMT over-approximation: flows, state equation, traps, read and causality constraints"]
    S -->|"UNSAT"| P["Invariant proved"]
    S -->|"SAT: candidate marking and Parikh vector"| W["Random walk, optionally Parikh-guided"]
    W -->|"counter-example found"| F["Invariant false"]
    W -->|"nothing found"| R
    R -->|"no progress"| D["Residual net to decision diagrams or LoLA"]
```

- **Over-approximation.** Z3 gets one integer variable per place and one Parikh count per transition, the state equation, flows, useful traps, and read and causality constraints. Reals are tried before integers. UNSAT is "a definitive 'NO'"; SAT gives only a candidate.
- **Under-approximation.** A memory-less random walk, which the paper says explores "millions of states per second", hunts for counter-examples. 92% of counter-examples came from random or heuristic walks, 8% from Parikh-guided ones.
- **Who answered what (MCC 2020 reachability, 37,243 answers).** Random walk 62.9%, structural reductions 19.4%, SMT 17.6%. For deadlock (1,127 answers): random walk 48.1%, source-transition rule 17.7%, SMT 21.8%, deadlock prefix rule 12.4%. 86 of 103 model families could be structurally reduced for deadlock detection, 71 for reachability.

The scores: ITS-Tools 35,000 in reachability against 33,298 for the 2019 winner Tapaal, and 17,102 in deadlock against 14,842 ([arXiv 2005.12911](https://arxiv.org/html/2005.12911v4)).

### Reductions Plus Partial Order Reduction in Tapaal

Structural reductions remove behaviour that is visible statically; stubborn-set [[Partial Order Reduction|partial order reduction]] prunes interleavings during the search based on the current marking. Tapaal's verifypn engine does both. On MCC 2017's 14,454 queries: no reduction 8,885, stubborn sets 10,654, structural 10,530, both 11,512, and all rules together cut places plus transitions by about 43% on average ([Bønneland et al., JLAMP 2019](https://vbn.aau.dk/ws/files/307431685/Stubborn_Versus_Structural_Reductions_for_Petri_Nets.pdf)).

A 2025 Tapaal paper moves reduction from the net to the marking: **token elimination** zeroes tokens in places that cannot affect the property, so markings merge, while the net structure stays fixed for reuse across CTL subproblems. On MCC 2023 CTL queries the dynamic variant answered 120 more queries and explored 39.3% fewer configurations on hard queries ([Jensen, Larsen, Srba](https://homes.cs.aau.dk/~srba/files/JLS:TACAS:25.pdf); Srba's site files it as TACAS 2025).

### Temporal Logic After Reduction

Agglomeration shortens runs: several firings become one. That is harmless for reachability and for stutter-insensitive LTL (no next operator), and the 2020 paper notes "Most rules can be adapted to support preservation of stutter-invariant temporal logic" ([arXiv 2005.12911](https://arxiv.org/html/2005.12911v4)). Properties that count steps break it.

Paviot-Adet, Poitrenaud, Renault and Thierry-Mieg split stutter-insensitivity into two halves. A language is **shortening-insensitive** if a word that stutters less than a word in the language is also in it, and **lengthening-insensitive** for the dual. On the reduced system one can prove shortening-insensitive properties or refute lengthening-insensitive ones, and splitting a property's language into the four kinds lets reductions be used on arbitrary properties. Their experiments found that most non-random stutter-sensitive properties are one of the two halves ([LMCS 21(2), May 2025](https://lmcs.episciences.org/15718)). The general machinery of LTL checking is in [[LTL Model Checking and Büchi Automata]].

---

## ***Where It Is Now***

---

*As of December 2026: structural methods are the default first stage in every leading Petri-net checker, and the 2026 contest awards went to the tools built around them.*

- **Model Checking Contest 2026** (Petri Nets 2026, Hamburg, June 2026; [MCC 2026](https://mcc.lip6.fr/2026/)): 6 qualified tools, 147 models, 1,953 instances, 25,389 queries. The results slides name Tapaal for the most computed values and the most unique values in Reachability, CTL and LTL; ITS-Tools for both awards in GlobalProperties and UpperBounds; tedd in StateSpace ([MCC 2026 results](https://mcc.lip6.fr/2026/pdf/MCC-2026-results.pdf)). The slides do not map medals to tools in a readable form, and they do not say which technique produced each answer.
- **Polyhedral reductions** are in the TINA toolbox (Reduce) and in Kong and SMPT, and are proved correct with Reductron ([arXiv 2302.02686](https://arxiv.org/pdf/2302.02686); [arXiv 2306.01466](https://arxiv.org/pdf/2306.01466v3)). Counting through reductions is part of tedd's StateSpace approach (see [[Saturation and Decision Diagrams for State Spaces#Where It Is Now|Saturation, Where It Is Now]]).
- **LTL beyond stutter-insensitive** is handled by language splitting ([LMCS, May 2025](https://lmcs.episciences.org/15718)).
- **Colored nets**: symbolic semiflows for extended symmetric nets ([Capra, arXiv September 2026](https://arxiv.org/pdf/2609.34928)).

---

## ***Trade-offs & Open Problems***

---

*Structure is fast and sound for its class, but incomplete, property-specific, and only as trustworthy as each rule's proof.*

| Technique | Strength | Weakness |
| --- | --- | --- |
| State equation (LP / ILP) | one solver call; proves many safety properties | spurious solutions from self-loops and ordering; incomplete |
| Semiflows | reusable invariants; guide variable orders | only linear facts; many minimal semiflows on large nets |
| Traps and siphons | catch what linear algebra misses | possibly exponentially many; ITS-Tools adds only "useful" traps, which help "marginally" |
| Structural reductions | shrink the net for every later engine | per-property; each rule tied to a preservation class |
| Polyhedral reductions | exact expansion; counting by lattice points | gains drop on nets that reduce only partly |
| Random walks | fast counter-examples | prove nothing when they fail |

- **Incompleteness is by design.** Thierry-Mieg's method can leave invariants "neither proven by SMT nor disproven by sampling" ([arXiv 2005.12911](https://arxiv.org/html/2005.12911v4)); those go to a state-space engine.
- **Rule soundness.** With 22 rules and preservation side conditions, one wrong side condition gives wrong verdicts. Checking that a rule is a valid polyhedral reduction is undecidable in general and decidable for parametric nets ([arXiv 2306.01466](https://arxiv.org/pdf/2306.01466v3)).
- **Temporal logic.** CTL and stutter-sensitive LTL limit which rules apply; the 2025 language split widens this but needs automata work per property ([LMCS](https://lmcs.episciences.org/15718)).
- **Partial reductions.** Counting and polyhedral reachability help most when a net reduces almost completely; Referendum-1000 gained a factor of 2 ([arXiv 1807.02973](https://arxiv.org/pdf/1807.02973)).

---

## ***Resources***

---

*Classic theory first, then the papers behind today's contest tools.*

**Foundations**
- Murata, Petri Nets: Properties, Analysis and Applications, Proceedings of the IEEE 77(4), 541 to 580, April 1989 ([bibliography record](https://www.informatik.uni-hamburg.de/TGI/pnbib/m/murata_tadao12.html)).
- Berthelot, [Checking properties of nets using transformations](https://link.springer.com/chapter/10.1007/BFb0016204), Advances in Petri Nets 1985, LNCS 222, 1986.
- Berthelot, [Transformations and decompositions of nets](https://link.springer.com/doi/10.1007/BFb0046845), LNCS 254, 1987.
- Colom and Silva, Convex Geometry and Semiflows in P/T Nets ([bibliography record](https://www.informatik.uni-hamburg.de/TGI/pnbib/c/colom_j_m7.html)), Petri Nets 1989; LNCS 483, 1991.
- Esparza and Melzer, [Verification of Safety Properties Using Integer Programming: Beyond the State Equation](https://link.springer.com/content/pdf/10.1007/3-540-61055-3_41.pdf), TACAS 1996 (LNCS 1055).

**Reductions in today's tools**
- Berthomieu, Le Botlan, Dal Zilio, [Petri Net Reductions for Counting Markings](https://arxiv.org/pdf/1807.02973), arXiv 2018.
- Bønneland, Dyhr, Jensen, Johannsen, Srba, [Stubborn Versus Structural Reductions for Petri Nets](https://vbn.aau.dk/ws/files/307431685/Stubborn_Versus_Structural_Reductions_for_Petri_Nets.pdf), JLAMP 102, 2019 (accepted manuscript).
- Thierry-Mieg, [Structural Reductions Revisited](https://arxiv.org/abs/2005.12911v1), Petri Nets 2020; extended as [Symbolic and Structural Model-Checking](https://arxiv.org/html/2005.12911v4).
- Amat, Dal Zilio, Le Botlan, [Leveraging Polyhedral Reductions for Solving Petri Net Reachability Problems](https://arxiv.org/pdf/2302.02686) (extended version of SPIN 2021).
- Amat, Dal Zilio, Le Botlan, [On the Complexity of Proving Polyhedral Reductions](https://arxiv.org/pdf/2306.01466v3) (extended version of Petri Nets 2023).
- Paviot-Adet, Poitrenaud, Renault, Thierry-Mieg, [Structural Reductions and Stutter Sensitive Properties](https://lmcs.episciences.org/15718), LMCS 2025.
- Jensen, Larsen, Srba, [Token Elimination in Model Checking of Petri Nets](https://homes.cs.aau.dk/~srba/files/JLS:TACAS:25.pdf), 2025.
- Capra, [A Practical Approach To Verifying Structural Invariants In Colored Petri Nets](https://arxiv.org/pdf/2609.34928), arXiv 2026.

**Complexity and contest**
- Czerwiński and Orlikowski, [Reachability in Vector Addition Systems is Ackermann-complete](https://arxiv.org/abs/2104.13866); Leroux, [The Reachability Problem for Petri Nets is Not Primitive Recursive](https://arxiv.org/abs/2104.12695), both 2021.
- Model Checking Contest [2026 results slides](https://mcc.lip6.fr/2026/pdf/MCC-2026-results.pdf).

---

## ***Related Notes***

---

*The state-space engines that run after reduction, the counting and fixpoint theory it borrows, and the compiler analyses that share its shape.*

- [[Saturation and Decision Diagrams for State Spaces]]: the decision-diagram engines (tedd, ITS-Tools) that handle what reductions leave, and semiflow-guided variable orders.
- [[Symbolic Model Checking]]: image-based fixpoints and the MCC results for symbolic engines.
- [[Ehrhart Polynomials and Counting Integer Points]]: counting the integer points that reduction equations describe.
- [[LTL Model Checking and Büchi Automata]] (planned): the temporal properties that reductions must preserve.
- [[Partial Order Reduction]]: stubborn and ample sets, the dynamic counterpart to structural reductions.
- [[Vector Addition Systems and Coverability]]: unbounded nets, where the state equation becomes a pruning test for coverability checkers.
- [[Binary Decision Diagrams]]: the symbolic sets behind the residual engines.
- [[Abstract Interpretation]] and [[Loop Invariants and Hoare Logic]]: linear invariants in programs, found by polyhedra or written by hand.
- [[Dynamically Scheduled HLS and Elastic Circuits]]: marked graphs, the Petri-net subclass used to size buffers in dataflow circuits.
- [[Sea of Nodes]]: an IR whose control semantics is described as a token game like a Petri net.
- [[Minimal Unsatisfiable Subsets and Correction Sets]] and [[MaxSAT Algorithms]]: other uses of SAT and SMT solvers as proof engines.
- [[Formal Methods in Practice]]: explicit-state checking and state explosion in distributed protocols.
- [[Well-Structured Transition Systems]]: Petri nets with resets and transfers, broadcast protocols and lossy channels, where coverability stays decidable through well-quasi-orders.
