---
tags:
  - compilers
  - foundations
  - sat
  - smt
  - maxsat
  - debugging
  - explanation
  - formal-verification
status: complete
sources:
  - https://markliffiton.com/publications/jar_liffiton_CAMUS.pdf
  - https://markliffiton.com/publications/constraints_liffiton_marco.pdf
  - https://github.com/liffiton/marco
  - https://ijcai.org/proceedings/2013/98
  - https://ijcai.org/proceedings/2013/0098.pdf
  - https://ijcai.org/proceedings/2015/280
  - https://www.cs.utexas.edu/~hunt/FMCAD/FMCAD11/papers/74.pdf
  - https://cdn.aaai.org/AAAI/2004/AAAI04-027.pdf
  - https://www.ac.tuwien.ac.at/files/pub/fleischner-kullmann-szeider-2002.pdf
  - https://cse.sc.edu/~mgv/csce580sp14/reiter-diagnosis.pdf
  - https://arxiv.org/pdf/0712.1097
  - https://cdn.aaai.org/ocs/12812/12812-57536-1-PB.pdf
  - https://pysathq.github.io/docs/html/api/examples/rc2.html
  - https://pysathq.github.io/docs/html/api/examples/musx.html
  - https://pysathq.github.io/docs/html/api/examples/optux.html
  - https://arxiv.org/pdf/2105.11763
  - https://alexeyignatiev.github.io/assets/pdf/inams-kr21-ea.pdf
  - https://pmc.ncbi.nlm.nih.gov/articles/PMC7439739/
  - https://theory.stanford.edu/~nikolaj/programmingz3.html
  - https://cvc5.github.io/blog/2024/04/15/interfaces-for-understanding-cvc5.html
  - https://groups.csail.mit.edu/sdg/pubs/2008/mincore-fm08.pdf
  - https://arxiv.org/pdf/1011.1589
  - https://cs.nyu.edu/~wies/publ/finding_minimum_type_error_sources.pdf
  - https://www.cs.cornell.edu/andru/papers/diagnostic/
  - https://dafny.org/blog/2023/10/27/proof-dependencies/
  - https://arxiv.org/pdf/2608.30818
  - https://www.andrew.cmu.edu/user/bparno/papers/shake.pdf
  - https://arxiv.org/pdf/2608.10755
  - https://arxiv.org/abs/2604.09001
  - https://arxiv.org/html/2610.35169
  - https://arxiv.org/html/2608.14771
  - https://groups.google.com/g/constraints/c/Rv7HQ6kzd1o
  - https://jar-ben.github.io/papers/dissertationRevised.pdf
created: 2026-12-19
updated: 2026-12-25
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Four Sets and Their Names|Four Sets and Their Names]]
    - [[#Worked Example: Six Clauses|Worked Example: Six Clauses]]
    - [[#Hitting-Set Duality|Hitting-Set Duality]]
    - [[#The Power-Set Lattice|The Power-Set Lattice]]
    - [[#How Hard It Is|How Hard It Is]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Clause Selectors and Assumptions|Clause Selectors and Assumptions]]
    - [[#Extracting One MUS|Extracting One MUS]]
    - [[#Extracting One MCS|Extracting One MCS]]
    - [[#MaxSAT Is a Minimum Correction Set|MaxSAT Is a Minimum Correction Set]]
    - [[#Enumerating Many: CAMUS and MARCO|Enumerating Many: CAMUS and MARCO]]
    - [[#Smallest and Optimal MUSes|Smallest and Optimal MUSes]]
    - [[#Groups, SMT and Specifications|Groups, SMT and Specifications]]
    - [[#Where Compilers and Verifiers Use Them|Where Compilers and Verifiers Use Them]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*When a set of constraints has no solution, two questions follow: which few constraints already clash with each other (a minimal unsatisfiable subset, MUS), and which few constraints you must drop to make the rest work (a minimal correction set, MCS). Every MCS hits every MUS and the other way round, and that one duality is the engine behind SAT-based bug localization, type-error blame, MaxSAT, unsat cores in verifiers and "why" explanations.*

- **The two objects.** An MUS is unsatisfiable, but removing any one of its members makes it satisfiable. An MCS is a set whose removal makes the whole system satisfiable, with no smaller subset doing so. The complement of an MCS is a maximal satisfiable subset (MSS) ([Liffiton and Sakallah, JAR 2008](https://markliffiton.com/publications/jar_liffiton_CAMUS.pdf)).
- **The duality.** A set is an MCS exactly when it is a minimal hitting set of all the MUSes, and a set is an MUS exactly when it is a minimal hitting set of all the MCSes. It is the propositional form of Reiter's 1987 diagnosis theorem: diagnoses are minimal hitting sets of conflicts ([CAMUS paper, Theorem 1](https://markliffiton.com/publications/jar_liffiton_CAMUS.pdf); [Reiter, AIJ 1987](https://cse.sc.edu/~mgv/csce580sp14/reiter-diagnosis.pdf)).
- **One of each is cheap; all of them is not.** A deletion loop finds one MUS with one SAT call per constraint. Model rotation and its recursive form cut that by up to two or three orders of magnitude on hard instances ([Belov and Marques-Silva, FMCAD 2011](https://www.cs.utexas.edu/~hunt/FMCAD/FMCAD11/papers/74.pdf)). There can be exponentially many MUSes, so enumerators such as MARCO aim to deliver them one at a time, anytime ([Liffiton et al., Constraints 2015](https://markliffiton.com/publications/constraints_liffiton_marco.pdf)).
- **MaxSAT is the smallest correction.** For unweighted [[MaxSAT Algorithms|MaxSAT]], the clauses an optimal assignment falsifies form a minimum-size MCS. Core-guided and implicit-hitting-set MaxSAT solvers are built directly on cores and hitting sets ([Marques-Silva and Planes on Fu and Malik](https://arxiv.org/pdf/0712.1097); [Saikko, Wallner, Järvisalo, KR 2016](https://cdn.aaai.org/ocs/12812/12812-57536-1-PB.pdf)).
- **Where compilers meet it.** BugAssist blames C statements with MaxSAT, OCaml type errors are localized as minimum-weight MCSes ([[Type Error Localization]]), Rosette's `debug` returns a minimal core, and Dafny warns about redundant or contradictory assumptions from Z3's unsat cores ([BugAssist](https://arxiv.org/pdf/1011.1589); [Pavlinovic, King, Wies, OOPSLA 2014](https://cs.nyu.edu/~wies/publ/finding_minimum_type_error_sources.pdf); [Dafny blog, Oct 2023](https://dafny.org/blog/2023/10/27/proof-dependencies/)).
- **Late 2026.** Unsat cores returned by solvers are usually *not* minimal, and 2026 tools are adding explicit minimization to fix that: ProofPulse uses deletion-based core minimization for Dafny coverage, and PPProbe extracts MUSes from probabilistic Datalog analyses to remove contradictory alarms ([ProofPulse](https://arxiv.org/pdf/2608.30818); [PPProbe](https://arxiv.org/pdf/2608.10755)).

---

## ***The Problem***

---

*A solver that answers "unsatisfiable" has told you something is wrong but not what. Every tool that turns a failed check into an error message, a bug location or a suggested fix has to answer the follow-up questions, and these are the precise forms of them.*

Many compiler and verification tasks end with an unsatisfiable formula:

| Task | The constraints | "UNSAT" means |
|---|---|---|
| Type inference | One typing constraint per program location | The program is ill-typed |
| Bounded model checking of a failing test | Program semantics, the test input, the assertion | The test really fails |
| Verifier goal (Dafny, F*, Verus) | Assumptions, axioms, the negated goal | The goal is proved |
| Equivalence or design check | Circuit, stimulus, expected outputs | The design is wrong on that stimulus |
| Static analysis with probabilistic facts | Derived alarms plus derivation rules | Some alarms contradict each other |

"UNSAT" is the end of the solver's job and the start of the user's. The user wants one of three things:

- **Why?** Which handful of constraints already conflict? Answering that gives an explanation, a type-error message, or proof that a goal holds only because the assumptions contradict each other. That is an **MUS**.
- **What to change?** What is the least I must give up to make the rest consistent? That gives a bug location, a blamed program expression, or a repair site. That is an **MCS**.
- **What is the best fix?** Among all ways to restore consistency, which one breaks the fewest (or cheapest) constraints? That is **MaxSAT**, and the answer is a minimum MCS.

A raw unsat core, the set of assertions a solver happened to use (how solvers extract it is in [[Unsat Cores and Proof Production in SMT]]), answers the first question only roughly. It is guaranteed to be unsatisfiable but not minimal, so it can blame constraints that play no part in the conflict ([Programming Z3](https://theory.stanford.edu/~nikolaj/programmingz3.html): "By default solvers do not return minimal cores").

---

## ***Foundations***

---

*Everything rests on four definitions and one theorem. Once you see that "unsatisfiable" is monotone (adding constraints never fixes a conflict), MUSes and MCSes become the two edges of the same boundary, and each can be computed from the other.*

### Four Sets and Their Names

Let $F$ be a finite set of constraints (clauses, SMT assertions, typing constraints, whatever the solver checks), and suppose $F$ is unsatisfiable. Definitions follow the CAMUS paper ([Liffiton and Sakallah](https://markliffiton.com/publications/jar_liffiton_CAMUS.pdf)):

| Name | Definition | Plain English |
|---|---|---|
| **MUS** (minimal unsatisfiable subset) | $U \subseteq F$, $U$ unsat, and $U \setminus \{c\}$ sat for every $c \in U$ | A conflict with nothing extra in it |
| **MSS** (maximal satisfiable subset) | $S \subseteq F$, $S$ sat, and $S \cup \{c\}$ unsat for every $c \in F \setminus S$ | As much as can hold at once |
| **MCS** (minimal correction set, also CoMSS) | $M \subseteq F$, $F \setminus M$ sat, and no proper subset of $M$ has that property | The least you must throw away |
| **Unsat core** | Any unsatisfiable $C \subseteq F$ | What a solver reports; may be far from minimal |

Two further words appear everywhere:

- **Minimal vs. minimum.** *Minimal* means no single member can be removed (subset-minimal). *Minimum* means smallest size, or smallest total weight, over all of them. A formula can have a minimal MUS of size 10 and a minimum one of size 2.
- **Necessary (transition) clause.** A clause that belongs to every MUS. Equivalently, $c$ is a transition clause when $F \setminus \{c\}$ is satisfiable ([Belov and Marques-Silva, FMCAD 2011](https://www.cs.utexas.edu/~hunt/FMCAD/FMCAD11/papers/74.pdf)). A singleton MCS $\{c\}$ is the same thing.

Every MCS is the complement of an MSS and vice versa, so "find an MCS" and "find an MSS" are one problem.

### Worked Example: Six Clauses

This is the example from the CAMUS paper ([JAR 2008, Section 2.1](https://markliffiton.com/publications/jar_liffiton_CAMUS.pdf)):

$$
\underbrace{(x_1)}_{C_1} \wedge \underbrace{(\neg x_1)}_{C_2} \wedge \underbrace{(\neg x_1 \vee x_2)}_{C_3} \wedge \underbrace{(\neg x_2)}_{C_4} \wedge \underbrace{(\neg x_1 \vee x_3)}_{C_5} \wedge \underbrace{(\neg x_3)}_{C_6}
$$

In plain English: $C_1$ says $x_1$ is true, and three separate arguments say it is false: directly ($C_2$), through $x_2$ ($C_3$, $C_4$), and through $x_3$ ($C_5$, $C_6$).

| | Sets |
|---|---|
| MUSes | $\{C_1,C_2\}$, $\{C_1,C_3,C_4\}$, $\{C_1,C_5,C_6\}$ |
| MCSes | $\{C_1\}$, $\{C_2,C_3,C_5\}$, $\{C_2,C_3,C_6\}$, $\{C_2,C_4,C_5\}$, $\{C_2,C_4,C_6\}$ |
| Minimum MCS | $\{C_1\}$, so the MaxSAT optimum satisfies 5 of 6 clauses |
| Necessary clause | $C_1$ (it is in every MUS, and $\{C_1\}$ is an MCS) |

Read it as a debugging story. If the clauses were program statements and the formula a failing test, there are three independent reasons the test fails, and two kinds of fix: change the one statement every reason passes through ($C_1$), or break each of the three reasons separately (one clause from each MUS, such as $C_2, C_3, C_5$). The tables above were checked by brute force over all $2^6$ subsets and all $2^3$ assignments in a short pure-Python script (December 19, 2026), which also confirmed the duality in the next section on this instance.

### Hitting-Set Duality

A **hitting set** of a family of sets $\mathcal{K}$ is a set $H$ that shares at least one element with every member of $\mathcal{K}$. It is *minimal* (irreducible) if no proper subset is also a hitting set. The central theorem:

$$
M \in \mathrm{MCSes}(F) \iff M \text{ is a minimal hitting set of } \mathrm{MUSes}(F)
$$

$$
U \in \mathrm{MUSes}(F) \iff U \text{ is a minimal hitting set of } \mathrm{MCSes}(F)
$$

In plain English: to make $F$ satisfiable you must break every conflict, so a correction must hit every MUS, and a minimal correction hits each one as economically as possible. Conversely, every MUS must survive the removal of any correction except those that touch it, so it must contain at least one clause of every MCS.

Liffiton and Sakallah state this as Theorem 1 and point to Birnbaum and Lozinskii (2003) for the proof, noting that Bailey and Stuckey and others observed it independently ([JAR 2008](https://markliffiton.com/publications/jar_liffiton_CAMUS.pdf)). The older source is Reiter's theory of diagnosis, where a diagnosis is a minimal hitting set of the conflict sets ([AIJ 1987](https://cse.sc.edu/~mgv/csce580sp14/reiter-diagnosis.pdf)). In Reiter's terms an MUS is a minimal conflict and an MCS is a diagnosis, which is why [[SAT-Based Design Debugging]] can call its suspects either name. Explainable-AI work reuses the same pair: abductive explanations ("why this prediction") are MUSes and contrastive explanations ("what would change it") are MCSes, each the minimal hitting sets of the other ([Ignatiev, Narodytska, Asher, Marques-Silva, AI\*IA 2020](https://alexeyignatiev.github.io/assets/pdf/inams-kr21-ea.pdf)).

On the example: $\{C_2,C_3,C_5\}$ hits $\{C_1,C_2\}$ at $C_2$, $\{C_1,C_3,C_4\}$ at $C_3$ and $\{C_1,C_5,C_6\}$ at $C_5$, and dropping any of the three leaves an MUS unhit.

### The Power-Set Lattice

Satisfiability is **monotone** over subsets: every subset of a satisfiable set is satisfiable, and every superset of an unsatisfiable set is unsatisfiable. So the $2^n$ subsets of $F$ split into a lower SAT region and an upper UNSAT region, and:

- MUSes are the *minimal* points of the UNSAT region.
- MSSes are the *maximal* points of the SAT region, and MCSes are their complements.

The MARCO paper frames enumeration exactly this way, as mapping the boundary of a power-set lattice ([Liffiton et al.](https://markliffiton.com/publications/constraints_liffiton_marco.pdf)). Nothing in the algorithms needs Boolean clauses as such: any monotone predicate over subsets works. That is why the same code enumerates MUSes of SMT assertions, LTL specifications or ASP programs, and why tools like MUST call themselves "domain agnostic" ([Bendík and Černá, TACAS 2020](https://pmc.ncbi.nlm.nih.gov/articles/PMC7439739/)).

### How Hard It Is

- **Recognizing one MUS** is $D^P$-complete (an NP question and a coNP question at once): "is it unsat?" plus "is every one-clause removal sat?" ([Fleischner, Kullmann, Szeider, citing Papadimitriou and Wolfe 1988](https://www.ac.tuwien.ac.at/files/pub/fleischner-kullmann-szeider-2002.pdf)).
- **Finding one MUS or one MCS** takes polynomially many SAT calls (at most one per constraint with the deletion or linear-search methods below), so it is easy relative to a SAT oracle.
- **Finding all of them** is hard in a different way: the number of MUSes and of MCSes can be exponential in $|F|$, and computing one family from the other is the minimal-hypergraph-transversal problem. CAMUS's own experiments had automotive configuration instances where Phase 1 timed out after printing tens of thousands of MCSes ([JAR 2008, Section 8](https://markliffiton.com/publications/jar_liffiton_CAMUS.pdf)).
- **Finding a minimum MCS** is MaxSAT, which is NP-hard as an optimization problem.

---

## ***How We Got Here***

---

*The ideas came from model-based diagnosis in AI, moved into constraint programming as "explanations and relaxations", and became SAT tools in the 2000s. Since 2010 the work has split into faster single extraction, anytime enumeration, and optimization (MaxSAT and optimal cores), and the uses have spread into verifiers, type checkers and explainable AI.*

```mermaid
timeline
    title MUSes and MCSes, from diagnosis to verifiers
    1987 : Reiter, diagnosis from first principles (conflicts and hitting sets)
    1988 : Papadimitriou and Wolfe, recognizing minimal unsatisfiability is D^P-complete
    2003 : Birnbaum and Lozinskii prove the MUS/MCS hitting-set duality for clauses
    2004 : Junker, QuickXplain (divide-and-conquer conflicts for CP and configuration)
    2005 : Bailey and Stuckey, MUSes by hitting-set dualization (PADL)
    2006 : Fu and Malik, core-guided MaxSAT
    2008 : CAMUS (all MCSes, then all MUSes) ; Torlak et al., minimal cores of Alloy specs
    2011 : MaxHS, implicit hitting set MaxSAT ; BugAssist (PLDI) ; recursive model rotation in MUSer2 (FMCAD)
    2013 : MARCO (CPAIOR) and eMUS (AAAI) ; CLD and enhanced MCS extraction (IJCAI)
    2014 : Minimum type error sources by MaxSMT (OOPSLA) ; SHErrLoc (POPL) ; Rosette debug (PLDI)
    2015 : LBX literal-based MCS extraction ; smallest MUS by MHS dualization (CP)
    2019 : RC2 ranks first in unweighted and weighted MaxSAT Evaluation tracks (2018 and 2019)
    2020 : MUST domain-agnostic MUS enumeration (TACAS) ; MUS/MCS duality for explanations
    2023 : Dafny proof dependencies from Z3 unsat cores ; OCUS for step-wise explanations
    2024 : Shake, unsat cores to prune SMT context (FMCAD)
    2026 : MaxSAT Evaluation's 20th edition at SAT 2026 ; ProofPulse, PPProbe, learned MUS enumeration
```

- **Diagnosis first.** Reiter's 1987 paper defined conflicts and diagnoses for a system described in logic and proved that diagnoses are minimal hitting sets of conflicts ([AIJ 1987](https://cse.sc.edu/~mgv/csce580sp14/reiter-diagnosis.pdf)). MUS and MCS are that theory with clauses as components.
- **Constraint programming.** Junker's QuickXplain computed preferred conflicts by splitting the constraint list in half and recursing, using between 33 and 270 checks for an 8-element conflict among a million constraints, and became the explanation facility of an industrial configurator ([AAAI 2004](https://cdn.aaai.org/AAAI/2004/AAAI04-027.pdf)).
- **SAT tools.** CAMUS (Liffiton and Sakallah) computed every MCS with an incremental SAT solver and then every MUS as hitting sets ([JAR 2008](https://markliffiton.com/publications/jar_liffiton_CAMUS.pdf)). Fu and Malik's MaxSAT algorithm relaxed one unsat core at a time ([as described by Marques-Silva and Planes](https://arxiv.org/pdf/0712.1097)). The 2011 SAT Competition had an MUS track; its 300 instances became MARCO's benchmark set ([Constraints 2015](https://markliffiton.com/publications/constraints_liffiton_marco.pdf)).
- **Uses in programming tools.** 2011 to 2014 brought the program-facing applications: BugAssist for C, minimum type error sources for OCaml, SHErrLoc for type inference and information flow, and Rosette's `debug` query (see [[#Where Compilers and Verifiers Use Them|Where Compilers and Verifiers Use Them]]).

---

## ***How It Works***

---

*All practical algorithms share one trick, switching constraints on and off with selector literals in an incremental solver, and then differ in how they search the lattice: shrink toward an MUS, grow toward an MSS, optimize for MaxSAT, or alternate between both edges to enumerate.*

### Clause Selectors and Assumptions

Rewrite each soft constraint $c_i$ as $(\neg s_i \vee c_i)$ with a fresh selector variable $s_i$. Assuming $s_i$ true switches $c_i$ on; leaving it free switches it off. A modern SAT solver's [[CDCL SAT Solving#Assumptions and Failed Assumptions|*solve under assumptions*]] call then checks any subset without rebuilding the solver, and on UNSAT it reports which assumptions it used, which is an unsat core over the selectors ([PySAT MUSX docs](https://pysathq.github.io/docs/html/api/examples/musx.html); CAMUS uses the same encoding with clause selectors $y_i$, [JAR 2008](https://markliffiton.com/publications/jar_liffiton_CAMUS.pdf)).

The same idea at the SMT level is a named assertion. The SMT-LIB form below is the standard interface; it is a hand sketch, not run here:

```lisp
(set-option :produce-unsat-cores true)
(declare-const x Int)
(assert (! (> x 10) :named a1))
(assert (! (< x 5)  :named a2))
(assert (! (> x 0)  :named a3))
(check-sat)          ; unsat
(get-unsat-core)     ; some subset of (a1 a2 a3), e.g. (a1 a2); minimality not promised
```

Solvers can be asked to try harder. Z3 exposes `smt.core.minimize` and `sat.core.minimize`, though it warns minimization "is not guaranteed to take effect" when tactics preprocess the formula ([Programming Z3](https://theory.stanford.edu/~nikolaj/programmingz3.html)). cvc5's `minimal-unsat-cores` uses "a greedy algorithm to drop assertions", giving cores that are locally but not globally minimal ([cvc5 blog, April 2024](https://cvc5.github.io/blog/2024/04/15/interfaces-for-understanding-cvc5.html)). "Locally minimal" is exactly the MUS definition; "not globally minimal" means not minimum.

### Extracting One MUS

Start from a core $C$ (any unsat subset, often the solver's own core) and remove what is not needed.

- **Deletion-based.** For each $c \in C$: if $C \setminus \{c\}$ is still unsat, delete $c$ for good (and you may shrink further to the new core the solver returns); otherwise $c$ is necessary and stays. One SAT call per constraint ([PySAT MUSX](https://pysathq.github.io/docs/html/api/examples/musx.html)).
- **Insertion-based.** Grow a satisfiable set one constraint at a time until it turns unsat; the last constraint added is necessary. Repeat with that constraint fixed.
- **Divide and conquer (QuickXplain).** Split the candidates in half; if one half together with the background is already unsat, discard the other half in one check. Worst case $2k\log_2(n/k) + 2k$ checks for an MUS of size $k$ among $n$ constraints, best case $\log_2(n/k) + 2k$ ([Junker, AAAI 2004, Table 4](https://cdn.aaai.org/AAAI/2004/AAAI04-027.pdf)). It wins when the MUS is tiny relative to $F$.
- **Model rotation.** When $F \setminus \{c\}$ is satisfiable with model $h$, $c$ is the only clause $h$ falsifies. Flip one variable of $c$ in $h$; if exactly one clause $c'$ is now falsified, $c'$ is necessary too, found with no SAT call. Recursive model rotation explores every variable and backtracks. In MUSer2 it cut total CPU time on commonly solved instances from 20,249 s to 12,609 s, raised solved instances from 474 to 488, and gave over two orders of magnitude on design-debugging and abstraction-refinement instances ([Belov and Marques-Silva, FMCAD 2011](https://www.cs.utexas.edu/~hunt/FMCAD/FMCAD11/papers/74.pdf)).

The result depends on the order you try constraints. On the six-clause example, deleting in the order $C_1, \dots, C_6$ keeps $C_1$ (it is necessary), then deletes $C_2$, $C_3$ and $C_4$ because the rest stays unsat, and ends at $\{C_1, C_5, C_6\}$ after six checks (checked in the same Python script). Trying them in the reverse order, $C_6$ first, ends at $\{C_1, C_2\}$ instead (same script). This is why tools put the constraints you would *rather* blame early, or the ones you trust late, and why QuickXplain is defined over a preference order.

### Extracting One MCS

Grow a satisfiable set toward an MSS; the complement is an MCS. Marques-Silva, Heras, Janota, Previti and Belov compared the main methods ([IJCAI 2013](https://ijcai.org/proceedings/2013/0098.pdf)):

| Method | Idea | SAT calls |
|---|---|---|
| Basic linear search (BLS) | Try to add each falsified clause in turn | $O(m)$ for $m$ clauses |
| Enhanced linear search (ELS) | BLS, plus keep every clause the latest model satisfies, and start from a good model | Fewer in practice |
| FastDiag | QuickXplain's divide and conquer, applied to corrections | $O(k + k\log(m/k))$ for an MCS of size $k$ |
| Clause D (CLD) | Ask for a model satisfying *the disjunction* $D$ of all still-falsified clauses; if none exists, they form an MCS | $m - p + 1$, with $p$ the smallest MCS size |

On 866 instances with a 30-minute limit, CLD solved 812, ELS 804, enhanced FastDiag 802 and the earlier CAMUS2 565; a portfolio of ELS, EFD and CLD beat each alone ([IJCAI 2013](https://ijcai.org/proceedings/2013/0098.pdf)). Two years later LBX reasoned about literals rather than clauses, using the link between MCSes and backbones (literals true in every model), and reported substantial further gains ([Mencía, Previti, Marques-Silva, IJCAI 2015](https://ijcai.org/proceedings/2015/280)).

The same paper used MCS extraction as a fast MaxSAT approximation: the smallest MCS found is an upper bound on the MaxSAT cost, and on 560 instances with 120 seconds each, CLD had about 6 times as many winning cases as SAT4J and 2.4 times as many as the IROTS local search.

### MaxSAT Is a Minimum Correction Set

Partial MaxSAT splits $F$ into hard clauses $H$ (must hold) and soft clauses $S$ with weights $w$:

$$
\mathrm{cost}^* \;=\; \min_{M \subseteq S,\ H \cup (S \setminus M)\ \text{sat}} \ \sum_{c \in M} w(c)
$$

In plain English: drop the cheapest set of soft clauses that makes the rest consistent with the hard ones. The optimal $M$ is a minimum-weight MCS, and by the duality it is a minimum-weight hitting set of the MUSes. Two solver families use this directly (the full catalogue, with linear search, OLL, stratification and anytime solvers, is in [[MaxSAT Algorithms]]):

- **Core-guided (Fu and Malik, 2006).** Solve; on UNSAT take a core, give each soft clause in it a fresh relaxation variable, and add "exactly one of these is relaxed". Repeat until SAT. Each iteration raises the lower bound by one ([Marques-Silva and Planes, arXiv 0712.1097](https://arxiv.org/pdf/0712.1097)). RC2, the solver inside PySAT, refines this with relaxable cardinality constraints (the OLL algorithm), and ranked first in the unweighted and weighted complete tracks of the 2018 and 2019 MaxSAT Evaluations ([PySAT RC2 docs](https://pysathq.github.io/docs/html/api/examples/rc2.html)). RC2 also minimizes each core with a bounded deletion pass, the MUS algorithm above.
- **Implicit hitting set (MaxHS, Davies and Bacchus).** Keep a growing list of cores. Ask an integer-programming solver for a minimum-cost hitting set $h$ of them. Ask SAT whether $H \cup (S \setminus h)$ is satisfiable. If yes, $h$ is optimal; if no, add the new core and repeat ([Saikko, Wallner, Järvisalo, KR 2016](https://cdn.aaai.org/ocs/12812/12812-57536-1-PB.pdf)). This is the duality run as an algorithm: the optimum MCS is found as a hitting set of MUS-like cores without listing all MUSes.

```mermaid
flowchart LR
    A["Cores K found so far"] --> B["IP: minimum-cost hitting set h of K"]
    B --> C{"SAT check: hard + soft minus h"}
    C -- "sat" --> D["h is an optimal correction set"]
    C -- "unsat, new core k" --> E["Add k to K"]
    E --> B
```

### Enumerating Many: CAMUS and MARCO

Two strategies, both from the duality:

- **CAMUS: all MCSes, then all MUSes.** Phase 1 adds an AtMost$(k)$ constraint on disabled selectors and raises $k$ from 0; every model found gives an MCS, and a blocking clause $\bigvee_{i\in M} y_i$ forbids it and its supersets. Phase 2 computes all minimal hitting sets of the MCSes with a recursive branching search ([JAR 2008](https://markliffiton.com/publications/jar_liffiton_CAMUS.pdf)). Phase 2 averaged about 26,000 MUSes per second, but Phase 1 must finish first, and it often cannot.
- **MARCO: walk the lattice.** Keep a *map* formula with one variable per constraint whose models are the unexplored subsets. Pick a seed from the map. If the seed is satisfiable, grow it to an MSS and add a clause blocking it and all its subsets ("BlockDown"); if unsatisfiable, shrink it to an MUS and block it and all its supersets ("BlockUp"). Shrink and grow are plug-ins, so any single-MUS extractor (MUSer2 in the reference implementation) fits ([Constraints 2015](https://markliffiton.com/publications/constraints_liffiton_marco.pdf); [MARCO on GitHub](https://github.com/liffiton/marco)).

```mermaid
flowchart TD
    M["Map: unexplored subsets"] --> S["Seed = a model of the map"]
    S --> Q{"Seed satisfiable?"}
    Q -- "yes" --> G["Grow to an MSS<br/>(its complement is an MCS)"]
    G --> BD["Block it and every subset"]
    Q -- "no" --> SH["Shrink to an MUS"]
    SH --> BU["Block it and every superset"]
    BD --> M
    BU --> M
```

MARCO is anytime: the first MUS costs about one single-MUS extraction, and later ones arrive at a similar pace. Taking maximal models of the map biases it toward MUSes (a satisfiable maximal seed is already an MSS, so grow is free); minimal models bias it toward MCSes. On 300 SAT Competition 2011 MUS-track instances with a one-hour limit, complete enumeration finished on no more than 30, and CAMUS was usually fastest when it did; but MARCO found 100 or more MUSes on 137 instances against 28 for CAMUS's size-limited mode ([Constraints 2015](https://markliffiton.com/publications/constraints_liffiton_marco.pdf)). Previti and Marques-Silva's eMUS (AAAI 2013) is the same algorithm with a preference-based SAT solver. Z3 ships a short MARCO in its Python examples, reproduced in Programming Z3 ([Bjørner et al.](https://theory.stanford.edu/~nikolaj/programmingz3.html)). Later online enumerators (ReMUS, TOME, UNIMUS) are collected in Bendík and Černá's domain-agnostic MUST tool ([TACAS 2020](https://pmc.ncbi.nlm.nih.gov/articles/PMC7439739/)).

### Smallest and Optimal MUSes

Sometimes the shortest explanation is what you want. A **smallest MUS** is a minimum hitting set of all MCSes, so it is computed with the same implicit-hitting-set loop as MaxHS, with the roles swapped: propose a minimum hitting set of the MCSes found so far; if it is unsat, it is the answer; if not, grow it to an MSS and add the complement MCS. PySAT's OptUx implements this, with weights, after Ignatiev, Previti, Liffiton and Marques-Silva (CP 2015) ([PySAT OptUx docs](https://pysathq.github.io/docs/html/api/examples/optux.html)).

Gamba, Bogaerts and Guns generalized it to an **optimal constrained unsatisfiable subset (OCUS)**: the cheapest unsat subset under a cost function that also satisfies an extra predicate $p$. They use it to produce step-by-step human explanations of logic puzzles, one OCUS call per step instead of many MUS calls ([arXiv 2105.11763](https://arxiv.org/pdf/2105.11763)).

### Groups, SMT and Specifications

- **Group MUS.** Real constraints are rarely single clauses: a gate, a program statement or a type annotation becomes many clauses. Putting one selector on a whole group gives group MUSes and group MCSes (MARCO reads the GCNF format for this). On hardware instances, grouping let CAMUS finish every case in under two seconds where most otherwise timed out ([JAR 2008, Table III](https://markliffiton.com/publications/jar_liffiton_CAMUS.pdf)).
- **SMT and specifications.** The algorithms only need a sat/unsat oracle, so they apply unchanged to SMT assertions. Torlak, Chang and Jackson found minimal cores of Alloy specifications at the level of specification constraints rather than CNF clauses, and reused learned resolvents between checks ("recycling core extraction"), about 10x faster on average than naive deletion; the one-step core with no minimization averaged 2.4x the size of a minimal one ([FM 2008](https://groups.csail.mit.edu/sdg/pubs/2008/mincore-fm08.pdf)).

### Where Compilers and Verifiers Use Them

| Tool or use | The constraints | Soft vs. hard | What is computed |
|---|---|---|---|
| [[SAT-Based Design Debugging]] | Circuit copies per failing test, stimulus, expected outputs | Gates soft; I/O hard | MCSes (suspects) via MaxSAT or cores |
| BugAssist (PLDI 2011) | Bounded-model-checking trace formula of a failing C run, built with CBMC | Statements soft; input and assertion hard | MCSes as blamed lines; found the exact faulty line in 1,367 of 1,440 TCAS runs ([arXiv 1011.1589](https://arxiv.org/pdf/1011.1589)) |
| Minimum type error sources (OOPSLA 2014) | One typing constraint per OCaml location | Library code and annotations hard; locations soft, weighted by AST size | Minimum-weight MCS via MaxSMT (CVC4 plus Sat4j); missed the true error in 3 of 20 sampled programs against 6 for OCaml's own checker ([Pavlinovic, King, Wies](https://cs.nyu.edu/~wies/publ/finding_minimum_type_error_sources.pdf)) |
| SHErrLoc (POPL 2014) | Constraint system from OCaml type inference or Jif information flow | All constraints, ranked with a Bayesian prior that most code is right | Likeliest explanations, including missing assumptions ([Zhang and Myers](https://www.cs.cornell.edu/andru/papers/diagnostic/)) |
| Rosette `debug` (PLDI 2014) | Assertions of a solver-aided program | | A minimal unsat core (see [[Program Synthesis]]) |
| Dafny proof dependencies (v4.4, 2023) | Each proof goal's SMT query | | Z3 unsat cores; warns on contradictory or redundant assumptions; about 30% extra verification time; cores "not guaranteed to be minimal" ([Dafny blog](https://dafny.org/blog/2023/10/27/proof-dependencies/)) |
| Shake (FMCAD 2024) | Axioms and context of F\*/Verus-style SMT queries | | Uses unsat cores as an oracle of relevant context; core-only queries kept 99.5% of stable queries stable and mitigated instability in 78.3% of unstable ones ([Zhou et al.](https://www.andrew.cmu.edu/user/bparno/papers/shake.pdf)) |
| PPProbe (2026) | Probabilistic Datalog derivations of static-analysis alarms | | MUSes of mutually inconsistent alarms, then MaxSAT to keep the largest consistent set; removed 47.7% of inconsistent alarms on average ([arXiv 2608.10755](https://arxiv.org/pdf/2608.10755)) |

The compiler-facing pattern is always the same: make the things you might blame soft, make the things you trust hard, and ask for an MCS (what to change) or an MUS (why it fails). The weights are where domain knowledge goes. Pavlinovic et al. weight each location by the size of its AST subtree so that small expressions are blamed first; the duality explains why the same MaxSAT call also implicitly considers every conflict. [[Type Systems and Inference]] notes that constraint-based checkers see all constraints at once and so *can* blame the least-trusted one; this is the machinery that does it.

The cousin in testing is delta debugging. ddmin shrinks a failing *input* by removing chunks while the failure persists, which is the same deletion search, but "still fails" is a property of a test run rather than of logic, so nothing guarantees it is monotone the way unsatisfiability is (see [[Compiler Testing and Fuzzing]]). MUS extraction shrinks the *constraints*, where monotonicity holds by logic.

---

## ***Where It Is Now***

---

*As of December 2026 the core algorithms are mature and packaged (PySAT, MARCO, MUST, solver options), MaxSAT runs a yearly evaluation, and the new work is about using minimal cores well: in verifiers, in static-analysis triage, in explanation, and as feedback for LLMs.*

| Area | State, December 2026 | Source |
|---|---|---|
| MaxSAT solvers | The MaxSAT Evaluation's 20th edition (call issued March 2026) presented results at SAT 2026, affiliated with the FLoC Olympic Games. Technion reports its new Aperture solver placed first in 4 of 6 anytime categories; exact-track winners not confirmed (see [[MaxSAT Algorithms]]). | [Call for contributions](https://groups.google.com/g/constraints/c/Rv7HQ6kzd1o); [Technion](https://dds.technion.ac.il/news/outstanding-global-achievement-for-student-yam-slonimsky-at-maxsat-2026/) |
| Solver cores | Z3 and cvc5 still return non-minimal cores by default; minimization is opt-in and greedy (cvc5 calls its cores locally but not globally minimal). | [Programming Z3](https://theory.stanford.edu/~nikolaj/programmingz3.html); [cvc5 blog](https://cvc5.github.io/blog/2024/04/15/interfaces-for-understanding-cvc5.html) |
| Verifier coverage | ProofPulse (INESC TEC and CMU) turns Dafny's prover log into a dependency graph and optionally minimizes cores by deletion first; minimization removed all false positives for preconditions (precision 1.00, recall 0.91 on 252 programs). Quantified facts are often reported uncovered because their triggers do not show in cores. | [arXiv 2608.30818](https://arxiv.org/pdf/2608.30818) |
| Static-analysis triage | PPProbe (Purdue) samples likely conflicts from Datalog derivation graphs, shrinks them with cvc5 and deletion, and reports 2.5x to 24x the MUS throughput of general enumerators such as MARCO and ReMUS on its 70 benchmarks. | [arXiv 2608.10755](https://arxiv.org/pdf/2608.10755) |
| Learned enumeration | HyMUSE (April 2026) trains a hypergraph neural network with reinforcement learning to propose MUS and MSS candidates, reporting more MUSes per budget of satisfiability checks; no numbers in the abstract. | [arXiv 2604.09001](https://arxiv.org/abs/2604.09001) |
| Explanations | MUS/MCS duality is the standard way to compute "why" and "why not" explanations; a 2026 paper defines both directly over LTLf traces and enumerates them with MARCO and clingo. | [Ignatiev et al.](https://alexeyignatiev.github.io/assets/pdf/inams-kr21-ea.pdf); [arXiv 2610.35169](https://arxiv.org/html/2610.35169) |
| LLM feedback | Returning a minimal unsat core to a model that wrote an infeasible ASP program cut fabricated answers on infeasible problems from 79% to 7% for a weaker model; for a strong model it made no significant difference (IJCAI-ECAI 2026 workshop poster). | [arXiv 2608.14771](https://arxiv.org/html/2608.14771) |

---

## ***Trade-offs & Open Problems***

---

*The choice is always between a quick, possibly bloated core, one minimal explanation that depends on search order, the single best explanation at optimization cost, or many explanations with no promise of finishing.*

| Choice | Gain | Cost |
|---|---|---|
| Raw solver core | Free with the UNSAT answer | Not minimal; blames innocent constraints (2.4x minimal size in Torlak et al.'s Alloy study) |
| One MUS (deletion, QuickXplain, rotation) | Minimal, about one SAT call per constraint | Which MUS you get depends on order; may not be the smallest or the "real" one |
| One MCS (CLD, LBX) | Minimal fix, fast, gives MaxSAT upper bounds | Same order dependence |
| Minimum MCS (MaxSAT) | Best fix under your weights | NP-hard optimization; weights must encode trust correctly |
| Smallest MUS (OptUx, OCUS) | Shortest explanation | Needs many MCSes to converge |
| Enumerate (MARCO, MUST) | Shows every reason, lets a user choose | Possibly exponential output; anytime but rarely complete |

Open problems and caveats:

- **Minimal is not correct.** The minimum-weight blame is a guess about intent. Pavlinovic et al.'s ranking still missed in 3 of 20 programs, and BugAssist's runs on larger programs needed slicing first. SAT debugging has the same ambiguity: many places explain one failure.
- **Granularity.** Group boundaries decide what can be blamed. Too coarse and the answer is vague; too fine and the formula blows up.
- **Cores and quantifiers.** In SMT with quantifiers, a core lists asserted formulas but not which instantiations mattered, which is why ProofPulse misreports quantified facts and why Shake had to add back missing assertions with bisection for about 8% of F\* queries.
- **Counting and sampling.** When there are millions of MUSes, users need a few representative ones; approximate counting and diverse sampling are active work ([Bendík's dissertation on enumeration and counting](https://jar-ben.github.io/papers/dissertationRevised.pdf)), and learned guidance (HyMUSE) is new and unproven at scale.
- **Proof-carrying explanations.** An MUS is easy to *check* (one UNSAT call plus one SAT call per member), so it can serve as a certificate. Tools rarely ship that check, and solver-reported cores are taken on trust.

---

## ***Resources***

---

*Start with the CAMUS paper for definitions and the duality, the MARCO paper for enumeration, and the IJCAI 2013 MCS paper for the practical algorithms. PySAT's MUSX, OptUx and RC2 are the shortest readable implementations.*

**Theory and definitions**

- Raymond Reiter, [A Theory of Diagnosis from First Principles (*Artificial Intelligence* 32, 1987)](https://cse.sc.edu/~mgv/csce580sp14/reiter-diagnosis.pdf).
- Mark H. Liffiton, Karem A. Sakallah, [Algorithms for Computing Minimal Unsatisfiable Subsets of Constraints (*J. Automated Reasoning*, 2008)](https://markliffiton.com/publications/jar_liffiton_CAMUS.pdf).
- Herbert Fleischner, Oliver Kullmann, Stefan Szeider, [Polynomial-Time Recognition of Minimal Unsatisfiable Formulas with Fixed Clause-Variable Difference](https://www.ac.tuwien.ac.at/files/pub/fleischner-kullmann-szeider-2002.pdf), for the $D^P$-completeness result and its source.

**Single extraction**

- Ulrich Junker, [QuickXplain: Preferred Explanations and Relaxations for Over-Constrained Problems (AAAI 2004)](https://cdn.aaai.org/AAAI/2004/AAAI04-027.pdf).
- Anton Belov, João Marques-Silva, [Accelerating MUS Extraction with Recursive Model Rotation (FMCAD 2011)](https://www.cs.utexas.edu/~hunt/FMCAD/FMCAD11/papers/74.pdf).
- João Marques-Silva, Federico Heras, Mikoláš Janota, Alessandro Previti, Anton Belov, [On Computing Minimal Correction Subsets (IJCAI 2013)](https://ijcai.org/proceedings/2013/0098.pdf).
- Carlos Mencía, Alessandro Previti, João Marques-Silva, [Literal-Based MCS Extraction (IJCAI 2015)](https://ijcai.org/proceedings/2015/280).

**Enumeration and optimization**

- Mark H. Liffiton, Alessandro Previti, Ammar Malik, João Marques-Silva, [Fast, Flexible MUS Enumeration (*Constraints*, 2015)](https://markliffiton.com/publications/constraints_liffiton_marco.pdf), and the [MARCO implementation](https://github.com/liffiton/marco).
- Jaroslav Bendík, Ivana Černá, [MUST: Minimal Unsatisfiable Subsets Enumeration Tool (TACAS 2020)](https://pmc.ncbi.nlm.nih.gov/articles/PMC7439739/).
- João Marques-Silva, Jordi Planes, [On Using Unsatisfiability for Solving Maximum Satisfiability](https://arxiv.org/pdf/0712.1097), for Fu and Malik's algorithm and its msu successors.
- Paul Saikko, Johannes P. Wallner, Matti Järvisalo, [Implicit Hitting Set Algorithms for Reasoning Beyond NP (KR 2016)](https://cdn.aaai.org/ocs/12812/12812-57536-1-PB.pdf).
- Emilio Gamba, Bart Bogaerts, Tias Guns, [Efficiently Explaining CSPs with Unsatisfiable Subset Optimization](https://arxiv.org/pdf/2105.11763).
- PySAT docs: [MUSX](https://pysathq.github.io/docs/html/api/examples/musx.html), [OptUx](https://pysathq.github.io/docs/html/api/examples/optux.html), [RC2](https://pysathq.github.io/docs/html/api/examples/rc2.html).

**Solvers and specifications**

- Nikolaj Bjørner, Leonardo de Moura, Lev Nachmanson, Christoph Wintersteiger, [Programming Z3](https://theory.stanford.edu/~nikolaj/programmingz3.html), sections on cores, MSS and MARCO.
- Andrew Reynolds, [Interfaces for Understanding cvc5 (April 2024)](https://cvc5.github.io/blog/2024/04/15/interfaces-for-understanding-cvc5.html).
- Emina Torlak, Felix Sheng-Ho Chang, Daniel Jackson, [Finding Minimal Unsatisfiable Cores of Declarative Specifications (FM 2008)](https://groups.csail.mit.edu/sdg/pubs/2008/mincore-fm08.pdf).

**Programming tools**

- Manu Jose, Rupak Majumdar, [Cause Clue Clauses: Error Localization using Maximum Satisfiability (PLDI 2011)](https://arxiv.org/pdf/1011.1589).
- Zvonimir Pavlinovic, Tim King, Thomas Wies, [Finding Minimum Type Error Sources (OOPSLA 2014)](https://cs.nyu.edu/~wies/publ/finding_minimum_type_error_sources.pdf).
- Danfeng Zhang, Andrew C. Myers, [Toward General Diagnosis of Static Errors (POPL 2014)](https://www.cs.cornell.edu/andru/papers/diagnostic/).
- Aaron Tomb, [Identifying specification problems in Dafny programs (Dafny blog, Oct 2023)](https://dafny.org/blog/2023/10/27/proof-dependencies/).
- Yi Zhou, Jay Bosamiya, Jessica Li, Marijn J. H. Heule, Bryan Parno, [Context Pruning for More Robust SMT-based Program Verification (FMCAD 2024)](https://www.andrew.cmu.edu/user/bparno/papers/shake.pdf).

**Explanation and frontier**

- Alexey Ignatiev, Nina Narodytska, Nicholas Asher, João Marques-Silva, [From Contrastive to Abductive Explanations and Back Again](https://alexeyignatiev.github.io/assets/pdf/inams-kr21-ea.pdf).
- Álvaro F. Silva, Ruben Martins, Alexandra Mendes, [ProofPulse: Interactive Proof Coverage Analysis for Dafny (arXiv 2608.30818)](https://arxiv.org/pdf/2608.30818).
- Siyu Chen, Chungha Sung, Xuyang Li, Jingbo Wang, [Conflict Extraction in Probabilistic Datalog Analyses (arXiv 2608.10755)](https://arxiv.org/pdf/2608.10755).
- Hiroya Ijima, Koichiro Yawata, [Hypergraph Neural Networks Accelerate MUS Enumeration (arXiv 2604.09001)](https://arxiv.org/abs/2604.09001).
- Valeria Fionda, Antonio Ielo, Francesco Ricca, [Formal Explanations for Linear Temporal Logic over Finite Traces (arXiv 2610.35169)](https://arxiv.org/html/2610.35169).
- Dipankar Sarkar, [From Errors to Proofs: Minimal-Core-Guided Repair for Neuro-Symbolic Constraint Solving (arXiv 2608.14771)](https://arxiv.org/html/2608.14771).

**Demos in this note.** The six-clause example (its MUSes, MCSes, the duality in both directions, the MaxSAT optimum and the deletion trace) was checked by brute-force enumeration in a short pure-Python script (Python 3, December 19 2026). No SAT, SMT or MaxSAT solver was run: this environment cannot install them, so the SMT-LIB snippet is a hand sketch. Not read in full for this note: Bailey and Stuckey (PADL 2005), Birnbaum and Lozinskii (2003), the smallest-MUS CP 2015 paper (cited through PySAT's docs), the RC2 journal paper (cited through PySAT's docs), Davies and Bacchus's original MaxHS paper (described through Saikko et al.), Bendík's dissertation, and the MaxSAT Evaluation 2026 results.

---

## ***Related Notes***

---

*The uses of MUSes and MCSes in hardware and software debugging, the other proof-mining technique, and the checkers whose errors they explain.*

- [[CDCL SAT Solving]]: how one solver answers many related queries and hands back a first core.
- [[MaxSAT Algorithms]]: how solvers find the minimum-weight correction set: linear search, core-guided OLL and RC2, implicit hitting sets, branch and bound, and anytime hybrids.
- [[SAT-Based Design Debugging]]: the hardware application in depth; suspects are MCSes, and Reiter's diagnoses are this note's duality.
- [[Functional ECO and Patch Generation]]: what follows localization, turning a correction site into a patch.
- [[Craig Interpolation in Synthesis and Verification]]: the other thing you can read off an UNSAT proof, a formula between two parts rather than a subset of constraints.
- [[Don't-Cares and Boolean Relations]]: the freedom at a blamed signal once a correction is chosen.
- [[Logic Equivalence Checking]]: the miters whose failures start debugging.
- [[Type Systems and Inference]]: constraint-based type checking, where minimum error sources come from.
- [[Type Error Localization]]: the whole family of type-error blame methods, with slices as MUSes and minimum error sources as MCSes.
- [[Program Synthesis]]: Rosette's `debug` query and the CEGIS loops that also run on solver cores.
- [[Compiler Testing and Fuzzing]]: delta debugging, the input-side cousin of MUS extraction.
- [[Dependent and Refinement Types]]: SMT-backed checkers whose failed goals need the same explanations.
- [[Formal Methods in Practice]]: the SMT solvers and verifiers (Dafny, Verus, F\*) that report unsat cores.
- [[Proof Stability in Auto-Active Verifiers]]: unsat cores as the relevance oracle behind context pruning (Shake), proof localization and F* hints.
- [[Clausal Proof Checking for SAT]]: DRAT-trim's backward checking, which writes a trimmed core that MUS extractors can start from.
- [[Hammers and Premise Selection]]: shrinking the fact list a prover used before handing it to a weaker native tactic.
- [[Unsat Cores and Proof Production in SMT]]: where a solver's core comes from (assumption literals or proof leaves), why it isn't minimal, and the proofs that certify an UNSAT answer.
- [[LLM-Based RTL Debugging and Repair]]: the LLM localizers that skip this machinery entirely.
- [[DQBF and Skolem Function Synthesis]]: the quantified form of "is there a fix at these sites".
