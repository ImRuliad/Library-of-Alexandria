---
tags:
  - compilers
  - foundations
  - sat
  - maxsat
  - optimization
  - solvers
  - formal-verification
status: complete
sources:
  - https://arxiv.org/pdf/0712.1097
  - https://www.cs.uni-potsdam.de/wv/publications/DBLP_conf/iclp/AndresKMS12.pdf
  - https://researchr.org/publication/MorgadoDM14
  - https://pysathq.github.io/docs/html/api/examples/rc2.html
  - https://content.iospress.com/articles/journal-on-satisfiability-boolean-modeling-and-computation/sat190116
  - https://researchr.org/publication/DaviesB11
  - https://www.cs.helsinki.fi/group/sat2013/slides/SAT2013-davies.pdf
  - https://cdn.aaai.org/ocs/12812/12812-57536-1-PB.pdf
  - https://core.ac.uk/download/33739026.pdf
  - https://www.cs.helsinki.fi/group/coreo/aaai16-tutorial/aaai16-maxsat-tutorial.pdf
  - https://www.mancoosi.org/papers/amai11.pdf
  - https://www.cs.helsinki.fi/u/jezberg/papers/CP2017_Berg_Jarvisalo.pdf
  - https://core.ac.uk/download/401689929.pdf
  - https://link.springer.com/10.1007/978-3-030-19212-9_3
  - https://www.iiia.csic.es/media/filer_public/92/e5/92e510d4-a450-4b0c-bd34-298f52e085bc/lipics-cp-2021-38.pdf
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol305-sat2024/LIPIcs.SAT.2024.8/LIPIcs.SAT.2024.8.pdf
  - https://www.ijcai.org/proceedings/2018/0723.pdf
  - https://maxsat-evaluations.github.io/2024/mse24-talk.pdf
  - https://ijcai.org/proceedings/2025/295
  - https://ijcai.org/proceedings/2026/270
  - https://groups.google.com/g/constraints/c/saVjuVdSWWc
  - https://groups.google.com/g/constraints/c/Rv7HQ6kzd1o
  - https://web-genobioinfo.toulouse.inrae.fr/~degivry/soft2026/NadelSlonimskiStrichmanSoft2026.pdf
  - https://dds.technion.ac.il/news/outstanding-global-achievement-for-student-yam-slonimsky-at-maxsat-2026/
  - https://www.floc26.org/competitions/FLoC_Competition_Awards.pdf
  - https://cseweb.ucsd.edu/~lerner/papers/opium.html
  - https://arxiv.org/pdf/1011.1589
  - https://cs.nyu.edu/~wies/publ/finding_minimum_type_error_sources.pdf
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Hard Clauses, Soft Clauses, Weights|Hard Clauses, Soft Clauses, Weights]]
    - [[#Worked Example: Four Packages|Worked Example: Four Packages]]
    - [[#Bounds From Both Sides|Bounds From Both Sides]]
    - [[#Cardinality and Pseudo-Boolean Encodings|Cardinality and Pseudo-Boolean Encodings]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Linear SAT-UNSAT Search|Linear SAT-UNSAT Search]]
    - [[#Core-Guided: Fu-Malik and msu3|Core-Guided: Fu-Malik and msu3]]
    - [[#OLL and RC2: Soft Cardinality Constraints|OLL and RC2: Soft Cardinality Constraints]]
    - [[#Weights: Clause Splitting, Stratification and BLO|Weights: Clause Splitting, Stratification and BLO]]
    - [[#Implicit Hitting Sets: MaxHS|Implicit Hitting Sets: MaxHS]]
    - [[#Branch and Bound With Clause Learning|Branch and Bound With Clause Learning]]
    - [[#Incomplete and Anytime MaxSAT|Incomplete and Anytime MaxSAT]]
    - [[#Which Family When|Which Family When]]
    - [[#Where Compilers and Toolchains Use MaxSAT|Where Compilers and Toolchains Use MaxSAT]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*MaxSAT asks for the assignment that satisfies all the hard clauses and breaks the cheapest set of soft ones. Modern solvers attack it from below (prove the cost is at least k using unsatisfiable cores), from above (find ever-cheaper solutions until the SAT solver says no), or both, and almost all of them are loops around an ordinary incremental SAT solver.*

- **The problem.** Hard clauses must hold; each soft clause has a weight. Minimize the total weight of falsified soft clauses. The falsified set of an optimal assignment is a minimum-weight [[Minimal Unsatisfiable Subsets and Correction Sets|minimal correction set]], so MaxSAT is "the cheapest fix" for an inconsistent constraint set.
- **Three ways to prove optimality.** *Linear SAT-UNSAT search* keeps finding cheaper models until "cost < best" is unsatisfiable. *Core-guided* search (Fu-Malik, msu3, OLL, RC2) raises a lower bound by relaxing one unsatisfiable core at a time. *Implicit hitting set* search (MaxHS) alternates a [[CDCL SAT Solving|SAT solver]] that finds cores with an integer-programming solver that picks the cheapest set of soft clauses hitting all of them ([Bacchus and Järvisalo, AAAI-16 tutorial](https://www.cs.helsinki.fi/group/coreo/aaai16-tutorial/aaai16-maxsat-tutorial.pdf)).
- **Weights need care.** Core-guided solvers split clause weights and work through *strata* of high weights first; when weights form a strict hierarchy (Boolean lexicographic optimization, BLO) the problem decomposes into a sequence of simpler ones ([Marques-Silva et al., AMAI 2011](https://www.mancoosi.org/papers/amai11.pdf); [Berg and Järvisalo, CP 2017](https://www.cs.helsinki.fi/u/jezberg/papers/CP2017_Berg_Jarvisalo.pdf)).
- **When you can't wait.** Incomplete (anytime) solvers combine stochastic local search with SAT-based upper-bound search; in the 2024 MaxSAT Evaluation every anytime category was won by such hybrids ([MSE 2024 results talk](https://maxsat-evaluations.github.io/2024/mse24-talk.pdf)).
- **Where compilers meet it.** Fault localization (BugAssist), minimum type-error sources (MaxSMT, see [[Type Error Localization]]), [[SAT-Based Design Debugging]], and optimal package and dependency resolution are all MaxSAT or weighted MaxSAT problems.
- **Late 2026.** The MaxSAT Evaluation ran its 20th edition with results at SAT 2026 (FLoC). Technion reports its new solver Aperture took first place in 4 of 6 anytime categories; Ruben Martins received the evaluation's Onion Core award for Open-WBO. Exact-track winners for 2026 were not confirmed for this note ([Technion](https://dds.technion.ac.il/news/outstanding-global-achievement-for-student-yam-slonimsky-at-maxsat-2026/); [FLoC awards](https://www.floc26.org/competitions/FLoC_Competition_Awards.pdf)).

---

## ***The Problem***

---

*Most real constraint problems are not "find any solution" but "find the best one, given that not everything can hold". MaxSAT is the Boolean form of that question, and it shows up whenever a tool must choose what to give up.*

A SAT solver answers yes or no. Tools usually need more:

| Situation | Hard constraints | Soft constraints (with weights) | Optimum means |
|---|---|---|---|
| Fault localization in a failing C test | Trace semantics, test input, assertion | "This statement is correct", one per line | Fewest statements to blame ([BugAssist](https://arxiv.org/pdf/1011.1589)) |
| Type-error localization | Library types, annotations | One typing constraint per source location, weighted by size | Cheapest set of locations whose removal makes the program typable ([Pavlinovic, King, Wies](https://cs.nyu.edu/~wies/publ/finding_minimum_type_error_sources.pdf)) |
| Hardware debugging | Circuit copies, stimuli, expected outputs | "This gate is correct" | Fewest suspect gates ([[SAT-Based Design Debugging]]) |
| Package installation | Dependencies, conflicts, the user's request | Keep installed packages, prefer newer or smaller ones | Best installation under a user objective ([OPIUM](https://cseweb.ucsd.edu/~lerner/papers/opium.html); [BLO paper's Mancoosi experiments](https://www.mancoosi.org/papers/amai11.pdf)) |

In every row, the hard part says what *must* hold and the soft part says what we *would like*. Plain SAT can only report that the wishes are jointly impossible; MaxSAT reports the cheapest way to drop some of them, and the cost of that drop. The [[Minimal Unsatisfiable Subsets and Correction Sets]] note covers *any* minimal fix; this note is about finding the *optimal* one fast.

---

## ***Foundations***

---

*Four ideas carry the whole field: the cost function over soft clauses, the worked example below, the fact that every algorithm squeezes the optimum between a lower and an upper bound, and the CNF encodings of "at most k" that let a SAT solver reason about counts.*

### Hard Clauses, Soft Clauses, Weights

A **weighted partial MaxSAT** instance is a set of hard clauses $H$ and soft clauses $S$, each soft clause $c$ with weight $w(c) > 0$ ([AAAI-16 tutorial](https://www.cs.helsinki.fi/group/coreo/aaai16-tutorial/aaai16-maxsat-tutorial.pdf)). For an assignment $\tau$ that satisfies $H$:

$$
\mathrm{cost}(\tau) = \sum_{c \in S,\ \tau \not\models c} w(c), \qquad \mathrm{OPT} = \min_{\tau \models H} \mathrm{cost}(\tau)
$$

In plain English: pay each soft clause's weight if you break it, never break a hard clause, and pay as little as possible. Special cases have their own names: *plain* MaxSAT (no hard clauses, all weights 1), *partial* (hard clauses, unit weights) and *weighted* (no hard clauses). Hard clauses are often written as soft clauses with "infinite" weight; the WCNF file format gives them a "top" weight larger than the sum of all soft weights ([RC2 docs](https://pysathq.github.io/docs/html/api/examples/rc2.html)).

Two more terms recur:

- **Core.** A subset of the soft clauses that, together with $H$, is unsatisfiable. Every optimal solution must break at least one clause of every core.
- **Relaxation (blocking) variable.** A fresh variable $b$ added to a soft clause, $c \vee b$, so that setting $b$ true "pays" to switch $c$ off.

### Worked Example: Four Packages

A package manager must choose which of four packages to install. Variables $a, b, c, d$ mean "install A, B, C, D".

| Constraint | Kind | Meaning |
|---|---|---|
| $(\neg a \vee \neg b)$ | hard | A conflicts with B |
| $(\neg b \vee \neg c)$ | hard | B conflicts with C |
| $(\neg c \vee d)$ | hard | C depends on D |
| $(\neg d \vee \neg a)$ | hard | D conflicts with A |
| $(a)$ weight 4, $(b)$ 2, $(c)$ 2, $(d)$ 1 | soft | the user wants all four, A most of all |

Checked by brute force over all 16 assignments in a short Python script (December 19, 2026):

| Quantity | Value |
|---|---|
| Cores (MUSes over soft clauses) | $\{a,b\}$, $\{a,c\}$, $\{a,d\}$, $\{b,c\}$ |
| Minimal correction sets and their costs | $\{a,b\}$: 6, $\{a,c\}$: 6, $\{b,c,d\}$: 5 |
| Optimum | Install A alone, cost 5 (unique optimum) |

The example is small enough to see the tension: A is the single most valuable package, but keeping it forces dropping B, C and D together (weight 5), which still beats keeping C and D (dropping A and B, weight 6). The traces in [[#How It Works|How It Works]] all run on this instance.

### Bounds From Both Sides

Every complete MaxSAT algorithm closes a gap:

$$
\mathrm{LB} \le \mathrm{OPT} \le \mathrm{UB}
$$

- The **upper bound** is the cost of the best assignment found so far. Any satisfying assignment of $H$ gives one.
- The **lower bound** comes from cores. If $K_1, \dots, K_r$ are *disjoint* cores, $\mathrm{OPT} \ge \sum_i \min_{c \in K_i} w(c)$, because each must lose at least one clause. Overlapping cores need more work, and that is what the relaxation tricks of core-guided search handle.

The solver stops when $\mathrm{LB} = \mathrm{UB}$. Solvers differ in which side they push: SAT-UNSAT search lowers UB, core-guided search raises LB, and IHS and core-boosted solvers move both ([Reduced Cost Fixing for MaxSAT, IJCAI 2018](https://www.ijcai.org/proceedings/2018/0723.pdf), which uses both bounds plus the IP relaxation to fix variables).

### Cardinality and Pseudo-Boolean Encodings

Many algorithms need the SAT solver to understand counts: "at most $k$ of these relaxation variables are true", or "the weighted sum of broken soft clauses is below $B$". SAT solvers only see clauses, so these constraints are encoded:

| Encoding | Expresses | Size | Used in |
|---|---|---|---|
| Pairwise at-most-1 | $\sum b_i \le 1$ | $O(r^2)$ clauses | Original Fu-Malik ([Marques-Silva and Planes](https://arxiv.org/pdf/0712.1097)) |
| BDD-based, Tseitin-encoded | at-most / at-least $k$ | $O(r \cdot k)$ | msu2, msu3 (same source) |
| Totalizer | $\sum b_i \le k$ for any $k$ | One output wire per count, reusable for every bound | RC2 / OLL ([RC2 docs](https://pysathq.github.io/docs/html/api/examples/rc2.html)) |
| Generalized totalizer (GTE) | $\sum w_i b_i < B$ | Grows with the number of distinct achievable sums | Weighted linear search ([Berg, Demirović, Stuckey](https://core.ac.uk/download/401689929.pdf)) |

In plain English: a totalizer is a small adder tree whose output wires say "at least 1 is true", "at least 2 are true", and so on. Asserting "not (at least $k+1$)" as a unit clause, or as an assumption, enforces "at most $k$", and raising $k$ later only needs a different unit, not a new circuit. That incremental reuse is why totalizers fit core-guided search so well.

---

## ***How We Got Here***

---

*MaxSAT started as branch and bound over partial assignments, became practical for industrial problems when Fu and Malik turned unsatisfiable cores into lower bounds in 2006, and has since grown into a field of core-guided, hitting-set and local-search hybrids, measured each year by the MaxSAT Evaluation (its 20th edition ran in 2026).*

```mermaid
timeline
    title MaxSAT algorithms
    2006 : Fu and Malik, core-guided MaxSAT
    2007 : OPIUM, optimal package installation with SAT, PB and ILP (ICSE) ; msu1 to msu3, Marques-Silva and Planes (cores plus cardinality encodings)
    2011 : MaxHS, implicit hitting set (Davies and Bacchus, CP) ; Boolean lexicographic optimization (AMAI) ; BugAssist (PLDI)
    2012 : OLL in unclasp (Andres et al., ICLP) ; diversity-based stratification (Ansótegui et al., CP)
    2014 : OLL for MaxSAT with soft cardinality constraints (Morgado, Dodaro, Marques-Silva, CP) ; MaxSMT type-error sources (OOPSLA)
    2017 : Weight-aware core extraction (Berg and Järvisalo, CP) ; reduced cost fixing for IHS
    2018 : RC2 first in unweighted and weighted complete tracks (2018 and 2019)
    2019 : Core-boosted linear search, Loandra (CPAIOR)
    2021 : MaxCDCL, clause learning inside branch and bound (CP)
    2023 : Local search plus SAT hybrids win all four anytime categories
    2024 : CASHWMaxSAT tops exact weighted, WMaxCDCL tops exact unweighted ; mandatory fuzzing and regression suites
    2026 : 20th evaluation at SAT 2026 (FLoC) ; Aperture tops 4 of 6 anytime categories
```

- **Branch and bound first.** Early exact solvers searched partial assignments and pruned with lower bounds from cheap inconsistency detection. They were strong on random and crafted instances but struggled on large industrial ones; Marques-Silva and Planes's comparison had maxsatz aborting 564 of 698 industrial instances against 82 to 84 for the new core-guided msu2 and msu3 ([arXiv 0712.1097](https://arxiv.org/pdf/0712.1097)).
- **Cores as lower bounds (2006 to 2012).** Fu and Malik's idea, relax each core with blocking variables and an at-most-one constraint, made MaxSAT a sequence of SAT calls. msu2 and msu3 shrank the encodings; the msu family was later shown to work well on design-debugging instances in particular (same paper, Table 2).
- **Hitting sets (2011).** Davies and Bacchus separated the two jobs: SAT finds cores, a MIP solver (CPLEX) chooses what to break ([CP 2011](https://researchr.org/publication/DaviesB11); [SAT 2013 talk](https://www.cs.helsinki.fi/group/sat2013/slides/SAT2013-davies.pdf)).
- **Soft cardinality constraints (2012 to 2019).** OLL, first in the clasp answer-set solver and then in MSCG and RC2, relaxed cores into totalizers whose bounds themselves become soft, which is the design behind RC2 ([Andres et al., ICLP 2012](https://www.cs.uni-potsdam.de/wv/publications/DBLP_conf/iclp/AndresKMS12.pdf); [Morgado, Dodaro, Marques-Silva, CP 2014](https://researchr.org/publication/MorgadoDM14); [RC2, JSAT 2019](https://content.iospress.com/articles/journal-on-satisfiability-boolean-modeling-and-computation/sat190116)).
- **Anytime era (2018 onward).** The evaluation added incomplete tracks, and the winners became hybrids: SAT-based solvers find a first model, local search improves it, and SAT-based search refines it ([SAT 2024, Chu, Li, Ye, Cai](https://drops.dagstuhl.de/storage/00lipics/lipics-vol305-sat2024/LIPIcs.SAT.2024.8/LIPIcs.SAT.2024.8.pdf)).

---

## ***How It Works***

---

*Each family below is a different answer to "which bound do I move, and with what oracle". All of them run on the four-package example, and all of them stop at cost 5.*

### Linear SAT-UNSAT Search

Also called model-improving or upper-bounding search ([AAAI-16 tutorial](https://www.cs.helsinki.fi/group/coreo/aaai16-tutorial/aaai16-maxsat-tutorial.pdf); [Berg, Demirović, Stuckey](https://core.ac.uk/download/401689929.pdf)):

1. Add a relaxation variable $b_i$ to every soft clause: $c_i \vee b_i$.
2. Find any model $\tau$ of $H$; set $\mathrm{UB} = \mathrm{cost}(\tau)$.
3. Add the pseudo-Boolean constraint $\sum_i w_i b_i < \mathrm{UB}$ (encoded, for example, with a generalized totalizer) and solve again.
4. SAT gives a cheaper model: lower UB and repeat. UNSAT proves the last model optimal.

On the example (trace from the Python check):

| Step | Model found | Cost (UB) |
|---|---|---|
| Start | install nothing | 9 |
| SAT | install D | 8 |
| SAT | install C, D | 6 |
| SAT | install A | 5 |
| "cost < 5"? | UNSAT | optimum is 5 |

Strengths: every SAT answer is a usable solution, so it is naturally anytime. Weakness: the final UNSAT call ("nothing cheaper than OPT exists") can be very hard, and the pseudo-Boolean constraint grows with the weights. Aperture's complete stage, for example, is exactly this LinearSU loop, reached after its incomplete stages stall ([Nadel, Slonimski, Strichman, 2026](https://web-genobioinfo.toulouse.inrae.fr/~degivry/soft2026/NadelSlonimskiStrichmanSoft2026.pdf)).

### Core-Guided: Fu-Malik and msu3

Core-guided search works from below, UNSAT to SAT ([Marques-Silva and Planes](https://arxiv.org/pdf/0712.1097)):

- **Fu-Malik (msu1).** Solve $H \cup S$. On UNSAT, take a core $K$. Give each soft clause in $K$ a *new* blocking variable (even if it already has one from an earlier core) and add "exactly one of these new blocking variables is true". The lower bound rises by one. Repeat until SAT. A clause can collect one blocking variable per core it appears in, so the worst case is $O(m^2)$ blocking variables, and the pairwise at-most-one encoding blew up on large cores.
- **msu3.** At most one blocking variable per soft clause. Keep a single counter: "exactly $\lambda$ of the blocking variables are true", with $\lambda$ starting at the number of disjoint cores found first and rising by one on each further UNSAT. New cores only add blocking variables to clauses that lack one. In their experiments on 698 industrial instances with a 1,000-second limit, msu3 aborted 82 and msu2 84, against 228 for msu1, 261 for PBO and 564 for maxsatz ([Table 1](https://arxiv.org/pdf/0712.1097)).

The Fu-Malik loop is "no longer state of the art" ([AAAI-16 tutorial](https://www.cs.helsinki.fi/group/coreo/aaai16-tutorial/aaai16-maxsat-tutorial.pdf)), but it explains the shape of every successor: find core, relax it with a counting constraint, re-solve.

### OLL and RC2: Soft Cardinality Constraints

OLL's move is to make the counting constraint *itself* soft. When a core $K$ with minimum weight $w$ is found:

1. Subtract $w$ from every soft clause in $K$ (clauses that reach 0 stop being soft).
2. Add a new soft constraint "at most 1 of $K$ is false" with weight $w$, encoded with a totalizer.
3. If a later core contains a soft cardinality constraint "at most $n$ of $K'$ false", add "at most $n+1$ of $K'$ false" as a new soft constraint with that core's weight.

Andres et al. describe exactly this in clasp: relaxed literals become hard, "the new at-most-1 constraint becomes a soft rule", and an at-most-$n$ that appears in a core "is relaxed by an at-most-$(n+1)$ rule for the same variables" ([ICLP 2012](https://www.cs.uni-potsdam.de/wv/publications/DBLP_conf/iclp/AndresKMS12.pdf)). On their benchmark `wbds r100_400_11_1`, OLL took 72 s where msu1, msu3, msu4 and clasp's branch and bound all timed out at 300 s.

The trace on the four-package example (Python check, with stratification as in the next section):

| Stratum | Core found | Weight | LB | New soft constraints |
|---|---|---|---|---|
| $w \ge 4$ | none (A alone is fine) | | 0 | |
| $w \ge 2$ | $\{b, c\}$ | 2 | 2 | "at most 1 of $b, c$ false" (2) |
| $w \ge 2$ | $\{a,$ "at most 1 of $b,c$ false"$\}$ | 2 | 4 | "at most 1 of those two false" (2), "at most 2 of $b,c$ false" (2) |
| $w \ge 1$ | $\{a, d\}$ | 1 | 5 | "at most 1 of $a, d$ false" (1) |
| $w \ge 1$ | none: SAT with model "install A" | | 5 | done, LB = UB = 5 |

Read the second core in plain English: "install A" and "keep at least one of B and C" cannot both hold, because A conflicts with B, and C needs D, which conflicts with A. OLL charges 2 for that and moves on, without ever revisiting the clauses one by one.

**RC2** ("relaxable cardinality constraints") is the PySAT implementation of OLL, a refinement of the OLLITI algorithm from the MSCG solver, with extra heuristics ([RC2 docs](https://pysathq.github.io/docs/html/api/examples/rc2.html)):

- **Core exhaustion:** raise a new totalizer's bound "as much as possible" right away, before re-solving.
- **Core reduction:** a deletion-based [[Minimal Unsatisfiable Subsets and Correction Sets|MUS]] pass over each core, with each SAT call capped at 1,000 conflicts; and **core trimming**, which re-solves on the core itself up to a fixed number of times.
- **Intrinsic at-most-one detection:** find soft clauses of which at most one can hold and replace them with a single soft clause (detected by unit propagation, so incomplete).
- **Stratification and BLO** for weights (below).

RC2's authors report it "was ranked first in two complete categories: unweighted and weighted" in the 2018 and 2019 MaxSAT Evaluations (same docs). The API is short:

```python
from pysat.examples.rc2 import RC2
from pysat.formula import WCNF

wcnf = WCNF(from_file='formula.wcnf.xz')
with RC2(wcnf) as rc2:
    for m in rc2.enumerate():          # models from best to worst
        print('model {0} has cost {1}'.format(m, rc2.cost))
```

(From the RC2 docs; not run here, since solvers cannot be installed in this environment.)

### Weights: Clause Splitting, Stratification and BLO

Core-guided search was designed for unit weights. Weights are handled with three tools:

- **Clause splitting (cloning).** A clause of weight $w$ in a core whose minimum weight is $w_{\min}$ is split into a copy of weight $w_{\min}$, relaxed with the core, and a copy of weight $w - w_{\min}$ that stays soft ([AAAI-16 tutorial](https://www.cs.helsinki.fi/group/coreo/aaai16-tutorial/aaai16-maxsat-tutorial.pdf)). That is step 1 of OLL above. *Weight-aware core extraction* (WCE) does the same through assumptions and delays turning cores into cardinality constraints, so several cores can be pulled from the same working formula; on 630 industrial weighted instances from the 2016 evaluation it raised PMRES from 412 to 423 solved and nearly halved total time ([Berg and Järvisalo, CP 2017](https://www.cs.helsinki.fi/u/jezberg/papers/CP2017_Berg_Jarvisalo.pdf)).
- **Stratification.** Only pass soft clauses with weight at least $w_{\max}$ to the SAT solver; when that subset becomes satisfiable, lower $w_{\max}$. Cores found early then have large minimum weights, so the lower bound climbs faster. Ansótegui et al.'s *diversity* heuristic picks the next $w_{\max}$ to balance how many clauses get added against how far the bound drops (described in Berg and Järvisalo, same paper). Soft clauses heavier than $\mathrm{UB} - \mathrm{LB}$ can be **hardened**: breaking one would cost more than the gap allows (RC2 docs).
- **Boolean lexicographic optimization (BLO).** When weights form a strict hierarchy, each weight class outranks everything below it: $w_i > \sum_{j > i} w_j \cdot |C_j|$. Then the instance is really a sequence of objectives, solved one at a time with each optimum fixed before the next. In the 2009 MaxSAT Evaluation, over 80% of weighted instances (214 of 265) met this condition, and all software-upgradeability (Mancoosi) instances did; the iterated core-guided approach won 13 of 29 categories in the MISC live competition ([Marques-Silva, Argelich, Graça, Lynce, AMAI 2011](https://www.mancoosi.org/papers/amai11.pdf)).

On the example, $w = 4 > 2 \cdot 2 + 1 = 5$ fails, so the weights are *not* a BLO hierarchy; stratification still helps, since the first stratum ($a$ alone) is satisfiable and costs no SAT work beyond one call.

### Implicit Hitting Sets: MaxHS

MaxHS splits the work between two solvers ([Davies and Bacchus, CP 2011](https://researchr.org/publication/DaviesB11); [Saikko, Wallner, Järvisalo, KR 2016](https://cdn.aaai.org/ocs/12812/12812-57536-1-PB.pdf)):

1. Keep a set $\mathcal{K}$ of cores, initially empty.
2. Ask an integer-programming solver for a minimum-cost hitting set $h$ of $\mathcal{K}$ (a set of soft clauses that meets every core).
3. Ask SAT whether $H \cup (S \setminus h)$ is satisfiable. If yes, the model is optimal with cost $w(h)$. If no, add the new core to $\mathcal{K}$ and go back to step 2.

```mermaid
flowchart LR
    K["Cores found so far"] --> IP["IP solver: cheapest hitting set h"]
    IP --> SAT{"SAT: hard + soft minus h"}
    SAT -- "sat" --> OPT["Optimal: cost = weight of h"]
    SAT -- "unsat, new core" --> K
```

The trace on the example (cores minimized by deletion; Python check):

| Iteration | Hitting set $h$ | Cost of $h$ | SAT check on the rest | New core |
|---|---|---|---|---|
| 1 | $\emptyset$ | 0 | UNSAT | $\{b, c\}$ |
| 2 | $\{b\}$ | 2 | UNSAT | $\{a, d\}$ |
| 3 | $\{b, d\}$ | 3 | UNSAT | $\{a, c\}$ |
| 4 | $\{c, d\}$ | 3 | UNSAT | $\{a, b\}$ |
| 5 | $\{b, c, d\}$ | 5 | SAT (install A) | optimal, cost 5 |

Each hitting set's cost is a valid lower bound, and the SAT solver never sees a cardinality constraint, which is why IHS shines when there are many distinct weights. The cost is many IP calls; Davies and Bacchus found the hitting-set problems dominate runtime and that using non-optimal (greedy or approximate) hitting sets for most iterations, solving the IP exactly only when needed, "yields even better performance" ([SAT 2013 talk](https://www.cs.helsinki.fi/group/sat2013/slides/SAT2013-davies.pdf)). Later work used the IP's reduced costs to fix variables and shrink the problem ([IJCAI 2018](https://www.ijcai.org/proceedings/2018/0723.pdf)). The same loop with the roles swapped computes a smallest MUS; see [[Minimal Unsatisfiable Subsets and Correction Sets]].

### Branch and Bound With Clause Learning

Branch and bound never left. MaxCDCL (CP 2021) put it inside a CDCL solver: at each node, unit propagation under the current partial assignment finds disjoint *local cores* that give a lower bound, and when that bound reaches the upper bound it is treated as a "soft conflict" from which a clause is learned and the search backjumps ([Li, Xu, Coll, Manyà, Habet, He, CP 2021](https://www.iiia.csic.es/media/filer_public/92/e5/92e510d4-a450-4b0c-bd34-298f52e085bc/lipics-cp-2021-38.pdf)). It ranked in the top 5 of 15 solvers in the 2020 unweighted complete track, and combining it with MaxHS or EvalMaxSAT gave the best portfolio results on the 2019 and 2020 benchmarks. Its weighted successor WMaxCDCL, entered as WMaxCDCL-openwbo1200, won the 2024 unweighted exact track ([MSE 2024](https://maxsat-evaluations.github.io/2024/mse24-talk.pdf)), and an IJCAI 2026 paper adds weight-aware preprocessing and lower bounds to it, claiming "a new state-of-the-art for exact WPMS solving" ([Zhang, Li, Cherif, Li, IJCAI 2026](https://ijcai.org/proceedings/2026/270)).

### Incomplete and Anytime MaxSAT

When the instance is too big to prove optimality, the goal becomes "the best solution within a time limit". Three ingredients dominate:

- **Stochastic local search.** Flip one variable at a time, chosen by a score built from *clause weights*, and raise the weights of clauses that stay falsified at local optima. Hard and soft clauses need different weighting rules: SATLike uses separate increments and a common cap for soft weights; NuWLS initializes soft weights in a range and gives each soft clause its own cap; USW-LS (SAT 2024) raises the weights of all soft clauses at feasible local optima, keeping their original order ([Chu, Li, Ye, Cai, SAT 2024](https://drops.dagstuhl.de/storage/00lipics/lipics-vol305-sat2024/LIPIcs.SAT.2024.8/LIPIcs.SAT.2024.8.pdf)).
- **SAT-based upper bounding.** Linear search, often on a simplified objective (tt-open-wbo-inc clusters weights, per the Aperture paper).
- **Core-boosting.** Run a core-guided solver briefly to *reformulate* the instance (lower weights, fewer soft clauses), then hand the reformulated objective and best model to linear search. On the 172 weighted instances of the 2018 incomplete track, 30 seconds of core-guided search before linear search scored 0.870 on average against 0.854 for the best pure linear solver ([Berg, Demirović, Stuckey, CPAIOR 2019](https://core.ac.uk/download/401689929.pdf)); this is the design of the Loandra solver.

The winning recipe since 2023 is a hybrid pipeline: a SAT solver finds a feasible model, local search improves it, and SAT-based search refines it further. In 2023 "the top-five solvers are all hybrid" in the anytime track (Chu et al.), and in 2024 the four anytime categories went to SPB-MaxSAT-c variants with NuWLS-c and tt-open-wbo-inc close behind, separated by under 0.02 in score ([MSE 2024](https://maxsat-evaluations.github.io/2024/mse24-talk.pdf)).

### Which Family When

| Family | Moves | Strong when | Weak when |
|---|---|---|---|
| Linear SAT-UNSAT | UB down | Good models are easy to find; anytime use | Final UNSAT proof is hard; huge weights bloat the PB encoding |
| Core-guided (OLL/RC2) | LB up | Many soft clauses, small optimum cost, industrial structure | Many distinct weights; cores overlap heavily |
| Implicit hitting set (MaxHS) | LB up, UB on success | Many distinct weights; cores are small | Very many cores needed; IP becomes the bottleneck |
| Branch and bound (MaxCDCL) | Both, by search | Unweighted, random and crafted, tight local bounds | Weighted industrial instances (historically) |
| Local search hybrids | UB down, no proof | Huge instances, fixed time budget | Never proves optimality |

The 2024 exact results show the families coexisting: a core-guided weighted solver (CASHWMaxSAT), UWrMaxSat paired with the SCIP integer-programming solver, and EvalMaxSAT took the weighted podium, and two branch-and-bound solvers took the top unweighted places ([MSE 2024](https://maxsat-evaluations.github.io/2024/mse24-talk.pdf)).

### Where Compilers and Toolchains Use MaxSAT

| Use | Soft clauses | Typical algorithm | Source |
|---|---|---|---|
| Fault localization in C programs | One per program statement in a CBMC trace formula | Partial MaxSAT; each optimum is a minimal set of blamed lines | [BugAssist, PLDI 2011](https://arxiv.org/pdf/1011.1589) |
| Type-error localization | One per typing constraint, weighted by AST size | MaxSMT (CVC4 with a MaxSAT back end) | [Pavlinovic, King, Wies, OOPSLA 2014](https://cs.nyu.edu/~wies/publ/finding_minimum_type_error_sources.pdf) |
| Hardware design debugging | One per gate | Partial MaxSAT; msu2 did best on these in Marques-Silva and Planes's tests | [[SAT-Based Design Debugging]]; [Marques-Silva and Planes](https://arxiv.org/pdf/0712.1097) |
| Package installation and upgrades | Keep, prefer newer, prefer smaller | SAT, PB or ILP (OPIUM); lexicographic MaxSAT (Mancoosi) | [OPIUM](https://cseweb.ucsd.edu/~lerner/papers/opium.html); [AMAI 2011](https://www.mancoosi.org/papers/amai11.pdf) |
| SMT optimization | Soft constraints in Z3's optimization engine and similar | MaxSMT, a MaxSAT engine over theory atoms | [Programming Z3](https://theory.stanford.edu/~nikolaj/programmingz3.html) (section 8.2) |

The compiler connection is mostly *explanation and choice*: whenever a checker must say which constraint to blame, or a toolchain must choose among conflicting options, the cheapest-fix question is MaxSAT. The weights encode trust, and getting them right is as much of the design as the solver (see [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]).

---

## ***Where It Is Now***

---

*As of December 2026 the field is measured by a yearly evaluation with exact, anytime and incremental tracks, the exact podium is shared by core-guided, IP-hybrid and branch-and-bound solvers, and the anytime podium belongs to local-search-plus-SAT hybrids. The 2026 exact results could not be read for this note.*

| Area | State, December 2026 | Source |
|---|---|---|
| MaxSAT Evaluation 2026 | 20th edition; results presented at SAT 2026 within the FLoC Olympic Games. Anytime solvers were scored under every timeout, including an unannounced one between 900 s and 1,800 s. Submission deadline May 17, 2026. | [Final call](https://groups.google.com/g/constraints/c/saVjuVdSWWc); [first call](https://groups.google.com/g/constraints/c/Rv7HQ6kzd1o) |
| 2026 anytime tracks | Technion reports that Aperture (Slonimsky, supervised by Strichman with Nadel) placed first in 4 of 6 anytime categories and second and third in the other two. This is the university's own account; the official tables were not reachable. | [Technion news](https://dds.technion.ac.il/news/outstanding-global-achievement-for-student-yam-slonimsky-at-maxsat-2026/) |
| Aperture design | Staged and complete: SAT for a first model, local search (SPB-Band by default), bit-vector-optimization-based improvement, then linear SAT-UNSAT search after 80 (unweighted) or 50 (weighted) non-improving rounds; incremental IPAMIR-style API. On MSE 2024 anytime benchmarks it outscored that year's winners in all four categories. | [Nadel, Slonimski, Strichman, 2026](https://web-genobioinfo.toulouse.inrae.fr/~degivry/soft2026/NadelSlonimskiStrichmanSoft2026.pdf) |
| 2026 awards | Ruben Martins received the MaxSAT Evaluation 2026 Onion Core award for benchmarks and for Open-WBO, whose architecture many entrants extend. | [FLoC awards](https://www.floc26.org/competitions/FLoC_Competition_Awards.pdf) |
| Exact weighted (latest confirmed, 2024) | CASHWMaxSAT-DisjCom-S6 448 of 571, UWrMaxSat-SCIP 442, EvalMaxSAT 435. CASHWMaxSAT is core-guided with extended stratification and disjoint-core minimization. | [MSE 2024](https://maxsat-evaluations.github.io/2024/mse24-talk.pdf); [Pan, Wang, Cai, IJCAI 2025](https://ijcai.org/proceedings/2025/295) |
| Exact unweighted (2024) | WMaxCDCL-openwbo1200 421 of 553, MaxCDCL-openwbo300 418, UWrMaxSat-SCIP-MaxPre 415. | [MSE 2024](https://maxsat-evaluations.github.io/2024/mse24-talk.pdf) |
| Robustness | Since 2024 entrants must pass a regression suite and an open-source fuzzer, closed-source binaries are barred, and several top exact entries were flagged for wrong answers on at least one instance. ILP preprocessing is "widely adopted". | [MSE 2024](https://maxsat-evaluations.github.io/2024/mse24-talk.pdf) |
| Exact branch and bound | IJCAI 2026 work makes WMaxCDCL use weights in preprocessing and lower bounds, claiming a new state of the art for exact weighted partial MaxSAT. | [IJCAI 2026](https://ijcai.org/proceedings/2026/270) |

---

## ***Trade-offs & Open Problems***

---

*No family dominates, the right one depends on weight structure and on whether you need a proof or just a good answer, and the hardest problems are now trust (wrong answers, certificates) and modeling (weights that mean what you think).*

| Choice | Gain | Cost |
|---|---|---|
| Linear SAT-UNSAT | Anytime, simple, every step a solution | Last UNSAT proof hard; encoding grows with weights |
| Core-guided (OLL) | Strong lower bounds, scales on industrial sets | Weak upper bounds until the end; weights need stratification |
| IHS | Handles many weights, small SAT calls | Many IP calls; slow when cores are numerous |
| Branch and bound | Tight on unweighted crafted instances | Historically weaker on weighted industrial ones |
| Hybrid anytime | Best answers under a deadline | No optimality proof |
| Portfolio | Best coverage (MaxCDCL plus MaxHS solved most) | More engineering, more moving parts |

Open problems and caveats:

- **Correctness.** The 2024 evaluation flagged several top exact solvers for erroneous answers and responded with mandatory fuzzing and regression tests. Users of a solver usually take its "optimal" on trust; certified solvers exist too: core-guided CGSS logs [[Pseudo-Boolean Proof Logging|pseudo-Boolean proofs]] at a median 8.8% slowdown, and doing so exposed two bugs shared with RC2 ([CADE 2023](https://jakobnordstrom.se/docs/publications/CertifiedCoreGuidedMaxSAT_CADE.pdf)).
- **Weights are a model, not a fact.** For fault and type-error localization, the minimum-weight explanation can still be the wrong one; Pavlinovic et al.'s approach missed the true error in 3 of 20 sampled programs. Better solvers do not fix bad weights.
- **Choosing the family automatically.** The 2024 podiums mix four designs, and portfolios beat single solvers; picking an algorithm per instance is unsolved in general.
- **Incremental use.** Compilers and verifiers ask many related queries. Incremental MaxSAT (IPAMIR) exists, but the 2024 incremental track got no new solvers, so the field's best ideas are not all available incrementally.
- **Weights at scale.** Linear search encodings grow with the number of distinct sums, and core-guided search splits clauses per distinct weight; very wide weight ranges still hurt both, which is why stratification, BLO detection and clustering keep reappearing.

---

## ***Resources***

---

*Start with the AAAI-16 tutorial for the map, Marques-Silva and Planes for core-guided basics, the RC2 docs for a modern core-guided solver you can read in Python, and the MaxSAT Evaluation talks for where things stand.*

**Overviews**

- Fahiem Bacchus, Matti Järvisalo, [Maximum Satisfiability (AAAI-16 tutorial slides)](https://www.cs.helsinki.fi/group/coreo/aaai16-tutorial/aaai16-maxsat-tutorial.pdf).
- Paul Saikko, [Re-implementing and Extending a Hybrid SAT-IP Approach to Maximum Satisfiability (M.Sc. thesis, Helsinki 2015)](https://core.ac.uk/download/33739026.pdf), for a short taxonomy and a detailed MaxHS account.

**Core-guided**

- João Marques-Silva, Jordi Planes, [On Using Unsatisfiability for Solving Maximum Satisfiability](https://arxiv.org/pdf/0712.1097) (msu1 to msu3).
- Benjamin Andres, Benjamin Kaufmann, Oliver Matheis, Torsten Schaub, [Unsatisfiability-based optimization in clasp (ICLP 2012)](https://www.cs.uni-potsdam.de/wv/publications/DBLP_conf/iclp/AndresKMS12.pdf).
- António Morgado, Carmine Dodaro, João Marques-Silva, [Core-Guided MaxSAT with Soft Cardinality Constraints (CP 2014)](https://researchr.org/publication/MorgadoDM14) (bibliographic entry; paper not read).
- Alexey Ignatiev, António Morgado, João Marques-Silva, [RC2: an Efficient MaxSAT Solver (JSAT 2019)](https://content.iospress.com/articles/journal-on-satisfiability-boolean-modeling-and-computation/sat190116), and the [PySAT RC2 docs](https://pysathq.github.io/docs/html/api/examples/rc2.html).
- Jeremias Berg, Matti Järvisalo, [Weight-Aware Core Extraction in SAT-Based MaxSAT Solving (CP 2017)](https://www.cs.helsinki.fi/u/jezberg/papers/CP2017_Berg_Jarvisalo.pdf).
- João Marques-Silva, Josep Argelich, Ana Graça, Inês Lynce, [Boolean Lexicographic Optimization: Algorithms & Applications (AMAI 2011)](https://www.mancoosi.org/papers/amai11.pdf).
- Shiwei Pan, Yiyuan Wang, Shaowei Cai, [An Efficient Core-Guided Solver for Weighted Partial MaxSAT (IJCAI 2025)](https://ijcai.org/proceedings/2025/295).

**Implicit hitting sets**

- Jessica Davies, Fahiem Bacchus, [Solving MAXSAT by Solving a Sequence of Simpler SAT Instances (CP 2011)](https://researchr.org/publication/DaviesB11) and [Exploiting the Power of MIP Solvers in MAXSAT (SAT 2013 slides)](https://www.cs.helsinki.fi/group/sat2013/slides/SAT2013-davies.pdf).
- Paul Saikko, Johannes P. Wallner, Matti Järvisalo, [Implicit Hitting Set Algorithms for Reasoning Beyond NP (KR 2016)](https://cdn.aaai.org/ocs/12812/12812-57536-1-PB.pdf).
- Fahiem Bacchus, Antti Hyttinen, Matti Järvisalo, Paul Saikko, [Reduced Cost Fixing for Maximum Satisfiability (IJCAI 2018)](https://www.ijcai.org/proceedings/2018/0723.pdf).

**Branch and bound, incomplete and anytime**

- Chu-Min Li, Zhenxing Xu, Jordi Coll, Felip Manyà, Djamal Habet, Kun He, [Combining Clause Learning and Branch and Bound for MaxSAT (CP 2021)](https://www.iiia.csic.es/media/filer_public/92/e5/92e510d4-a450-4b0c-bd34-298f52e085bc/lipics-cp-2021-38.pdf).
- Jialu Zhang, Chu-Min Li, Sami Cherif, Shuolin Li, [Weight-Aware Branch-and-Bound for Weighted Maximum Satisfiability (IJCAI 2026)](https://ijcai.org/proceedings/2026/270) (abstract only).
- Jeremias Berg, Emir Demirović, Peter J. Stuckey, [Core-Boosted Linear Search for Incomplete MaxSAT (CPAIOR 2019)](https://core.ac.uk/download/401689929.pdf) ([Springer](https://link.springer.com/10.1007/978-3-030-19212-9_3)).
- Yi Chu, Chu-Min Li, Furong Ye, Shaowei Cai, [Enhancing MaxSAT Local Search via a Unified Soft Clause Weighting Scheme (SAT 2024)](https://drops.dagstuhl.de/storage/00lipics/lipics-vol305-sat2024/LIPIcs.SAT.2024.8/LIPIcs.SAT.2024.8.pdf).
- Alexander Nadel, Yam Slonimski, Ofer Strichman, [Aperture: an Anytime, Complete, and Incremental SAT-based optimizer (2026 workshop paper)](https://web-genobioinfo.toulouse.inrae.fr/~degivry/soft2026/NadelSlonimskiStrichmanSoft2026.pdf).

**Evaluations**

- Jeremias Berg, Matti Järvisalo et al., [MaxSAT Evaluation 2024 results talk](https://maxsat-evaluations.github.io/2024/mse24-talk.pdf).
- [MaxSAT Evaluation 2026 final call](https://groups.google.com/g/constraints/c/saVjuVdSWWc); [FLoC 2026 competition awards](https://www.floc26.org/competitions/FLoC_Competition_Awards.pdf); [Technion on Aperture's 2026 results](https://dds.technion.ac.il/news/outstanding-global-achievement-for-student-yam-slonimsky-at-maxsat-2026/).

**Applications**

- Manu Jose, Rupak Majumdar, [Cause Clue Clauses: Error Localization using Maximum Satisfiability (PLDI 2011)](https://arxiv.org/pdf/1011.1589).
- Zvonimir Pavlinovic, Tim King, Thomas Wies, [Finding Minimum Type Error Sources (OOPSLA 2014)](https://cs.nyu.edu/~wies/publ/finding_minimum_type_error_sources.pdf).
- Chris Tucker, David Shuffelton, Ranjit Jhala, Sorin Lerner, [OPIUM: Optimal Package Install/Uninstall Manager (ICSE 2007)](https://cseweb.ucsd.edu/~lerner/papers/opium.html).

**Demos in this note.** The four-package example (its cores, correction sets and unique optimum) and the linear-search, stratified-OLL and IHS traces were checked by brute-force enumeration in short pure-Python scripts (Python 3, December 19 2026); the SAT oracle was enumeration over all 16 assignments and cores were minimized by deletion in a fixed order, so a real solver may find different cores in a different order and still reach cost 5. No MaxSAT solver was run: this environment cannot install them, so the RC2 snippet is quoted from its docs. Not read in full for this note: the official MaxSAT Evaluation 2026 result tables (the evaluation site could not be reached from here), Fu and Malik's 2006 paper (described through Marques-Silva and Planes), Morgado et al. CP 2014, the RC2 journal paper (through PySAT's docs), the NuWLS paper (the publisher's site refused the fetch; described through Chu et al. 2024), and section 8 of Programming Z3.

---

## ***Related Notes***

---

*The theory MaxSAT optimizes over, the debugging and type-checking tools that call it, and neighbouring uses of SAT in synthesis.*

- [[CDCL SAT Solving]]: the solver inside every loop here, and how it reports cores.
- [[Minimal Unsatisfiable Subsets and Correction Sets]]: the MUS/MCS duality; a MaxSAT optimum is a minimum-weight MCS, and IHS is that duality run as an algorithm.
- [[SAT-Based Design Debugging]]: partial MaxSAT formulations for blaming gates, and why msu solvers did well on them.
- [[Functional ECO and Patch Generation]]: the step after localization, where MaxSAT-chosen rectification points become patches.
- [[Type Systems and Inference]]: constraint-based inference, whose failed constraint sets minimum type-error sources weigh with MaxSMT.
- [[Type Error Localization]]: the MaxSMT, Bayesian and search-based approaches to blaming type errors.
- [[Compiler Testing and Fuzzing]]: shrinking failing inputs, the input-side cousin of blame minimization; also how the MaxSAT Evaluation now fuzzes solvers.
- [[Binary Decision Diagrams]]: the diagrams behind BDD-based cardinality encodings.
- [[Exact Logic Synthesis]]: another SAT-based optimization loop that tightens a bound until UNSAT.
- [[Superoptimization]]: SAT/SMT search for the cheapest equivalent code, the same optimize-by-repeated-solving pattern.
- [[Craig Interpolation in Synthesis and Verification]]: the other thing to read off an UNSAT proof.
- [[Unsat Cores and Proof Production in SMT]]: how the cores that core-guided algorithms relax are extracted, and why they come out non-minimal.
- [[Pseudo-Boolean Proof Logging]]: how a MaxSAT solver can prove its optimum to an independent checker.
- [[Formal Methods in Practice]]: SMT solvers and verifiers whose optimization modes expose MaxSMT.
- [[Proof Complexity for Solver Builders]]: the limits that the SAT calls inside these loops inherit.
- [[Symmetry Breaking in SAT]]: removing look-alike solutions before the loop starts.
