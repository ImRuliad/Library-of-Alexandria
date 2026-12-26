---
tags:
  - compilers
  - toolchains
  - hardware
  - eda
  - formal-verification
  - sat
  - maxsat
  - debugging
status: complete
sources:
  - https://www.eecg.utoronto.ca/~veneris/tcad5.pdf
  - https://www.eecg.utoronto.ca/~veneris/4iccad.pdf
  - https://www.eecg.utoronto.ca/~veneris/7date2.pdf
  - https://www.eecg.utoronto.ca/~veneris/7fmcad.pdf
  - https://www.eecg.utoronto.ca/~veneris/9tcad2.pdf
  - https://dblp.uni-trier.de/rec/journals/tcad/ChenSMV10.html
  - https://tugraz.elsevierpure.com/ws/portalfiles/portal/82876871/glvlsi08.pdf
  - https://www.eecg.utoronto.ca/~veneris/10aspdac.pdf
  - https://www.eecg.utoronto.ca/~veneris/13tcad1.pdf
  - https://www.eecg.utoronto.ca/~veneris/tcad18.pdf
  - https://www.eecg.utoronto.ca/~veneris/pubs.html
  - https://cse.sc.edu/~mgv/csce580sp14/reiter-diagnosis.pdf
  - https://static.aminer.org/pdf/20170130/pdfs/pldi/borimk7gwxfob21httmagudx3ew0juvi.pdf
  - https://eejournal.com/article/20100810-vennsa
  - https://community.cadence.com/cadence_blogs_8/b/fv/posts/automate-regression-failure-triage-with-the-cadence-verisium
  - https://semiengineering.com/scaling-autonomous-root-cause-analysis-for-regression-triage/
  - https://arxiv.org/html/2409.15186v2
  - https://arxiv.org/pdf/2611.31709
  - https://past.date-conference.com/date15/files/proceedings/2012/pdffiles/12.6_1.pdf
created: 2026-12-18
updated: 2026-12-25
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Debugging Instance|The Debugging Instance]]
    - [[#Error Models: Multiplexers and Abnormal Predicates|Error Models: Multiplexers and Abnormal Predicates]]
    - [[#Worked Example: One Wrong Gate|Worked Example: One Wrong Gate]]
    - [[#Diagnoses Are Hitting Sets|Diagnoses Are Hitting Sets]]
    - [[#What a Suspect Is and Is Not|What a Suspect Is and Is Not]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Debug Loop|The Debug Loop]]
    - [[#Counting Active Selects Cheaply|Counting Active Selects Cheaply]]
    - [[#Sequential Circuits and Time Frames|Sequential Circuits and Time Frames]]
    - [[#Unsat Cores as a Suspect Filter|Unsat Cores as a Suspect Filter]]
    - [[#MaxSAT Formulations|MaxSAT Formulations]]
    - [[#Long Traces: Windows and Abstraction|Long Traces: Windows and Abstraction]]
    - [[#From Suspects to Fixes: Rectification and ECO|From Suspects to Fixes: Rectification and ECO]]
    - [[#Triage Across a Regression|Triage Across a Regression]]
    - [[#The Software Twin: BugAssist|The Software Twin: BugAssist]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*SAT-based design debugging takes a circuit, a failing test and the expected outputs, and asks a SAT solver which few places in the design could be changed to make the test pass. The answers are "suspects": the lines, gates or RTL statements where a fix exists. It is fault localization done by proof search instead of by staring at waveforms, and it is the front half of every functional ECO.*

- **The trick.** Put a multiplexer on every candidate line. Its select bit chooses between the line's real value and a free variable. Copy the circuit once per failing test, pin the inputs and the *expected* outputs, and ask SAT for an assignment with exactly $N$ selects on. Each solution is a set of $N$ lines that, if they could take other values, would explain every failure ([Smith, Veneris, Ali, Viglas, TCAD 2005](https://www.eecg.utoronto.ca/~veneris/tcad5.pdf)).
- **Why it is the same as AI diagnosis.** Reiter's 1987 theory of diagnosis says a diagnosis is a minimal hitting set of the conflict sets. SAT debugging computes exactly those diagnoses, with the solver supplying conflicts ([Reiter, AIJ 1987](https://cse.sc.edu/~mgv/csce580sp14/reiter-diagnosis.pdf)).
- **Three encodings.** Multiplexers plus a cardinality counter (Smith et al. 2005); unsat cores to prune suspects before the full search, with up to 99% fewer suspects and about 10x speed-ups ([Sülflow et al., GLSVLSI 2008](https://tugraz.elsevierpure.com/ws/portalfiles/portal/82876871/glvlsi08.pdf)); and partial MaxSAT with hard I/O clauses and soft gate clauses, about 4.5x faster than the cardinality version on OpenCores bugs ([Chen et al., TCAD 2010](https://www.eecg.utoronto.ca/~veneris/9tcad2.pdf)).
- **The hard part is time.** A sequential bug needs the circuit unrolled over the whole error trace. Bounded model debugging analyzes only the last few cycles first and grows the window when a suspect points at the window's starting state ([Safarpour, Veneris, Najm, ASP-DAC 2010](https://www.eecg.utoronto.ca/~veneris/10aspdac.pdf)).
- **The same engine fixes as well as finds.** The free values the solver picks at a suspect are samples of the function a patch must implement, which is why ECO tools localize with this encoding before building patches ([Tang et al., DATE 2012](https://past.date-conference.com/date15/files/proceedings/2012/pdffiles/12.6_1.pdf); [[Functional ECO and Patch Generation]]).
- **Late 2026.** The research line moved from finding suspects to triaging hundreds of regression failures by their suspect sets ([Poulos and Veneris, TCAD 2018](https://www.eecg.utoronto.ca/~veneris/tcad18.pdf)). Commercial triage is ML bucketing (Cadence Verisium AutoTriage) and, newest, LLM agents. The 2024 to 2026 LLM localizers do not use SAT at all ([LiK](https://arxiv.org/html/2409.15186v2); [RTLDetective](https://arxiv.org/pdf/2611.31709)).

---

## ***The Problem***

---

*A failing simulation tells you that something is wrong and roughly when it became visible. It does not tell you where the mistake is. Finding that place by hand eats a large share of verification time, and the place where the failure shows is often far from the place where it started.*

A verification engineer's day often looks like this: a regression of thousands of tests runs overnight, a few hundred fail, and each failure is a waveform plus a mismatch at some output on some cycle. The work is to trace backwards through the design, cycle by cycle and module by module, until the wrong statement turns up. A 2018 figure quoted by ChipAgents puts debugging at 44% of verification effort ([Semiconductor Engineering, Oct 29 2026](https://semiengineering.com/scaling-autonomous-root-cause-analysis-for-regression-triage/); a vendor blog, so treat the number as their citation).

Three things make it hard.

- **Distance.** The bug may be excited hundreds of cycles before the output disagrees, and the wrong value may pass through several modules on the way.
- **Ambiguity.** Many places can explain the same failure. Fixing any one of them makes this test pass; only one of them is the real mistake.
- **Volume.** Several failing tests may share one root cause, or one test may hide two. Someone has to decide which failures to look at first and who should look.

The question SAT debugging answers is narrow and exact: *given the design, these failing traces and the expected outputs, which sets of at most $N$ locations can be changed so that every trace passes?* That is the same question a compiler engineer asks when bisecting a miscompile, and the same one a program-repair tool asks of source code (see [[#The Software Twin: BugAssist|The Software Twin: BugAssist]]).

---

## ***Foundations***

---

*Everything here is one idea: a test that fails is a contradiction between the design and the expected outputs, and debugging is finding the smallest set of design parts you must stop trusting to remove that contradiction.*

### The Debugging Instance

A debugging problem has four inputs:

| Input | What it is | Role in the formula |
|---|---|---|
| Design $C$ | Gate-level netlist, or RTL elaborated into word-level or gate-level logic | Clauses describing each gate or statement |
| Stimulus $I$ | Input values for each failing test, per cycle | Unit clauses (fixed) |
| Expected outputs $O$ | What a reference model, assertion or golden netlist says the outputs should be | Unit clauses (fixed) |
| Error bound $N$ | How many locations may be wrong at once | Cardinality constraint |

With the design as written, $C \wedge I \wedge O$ is unsatisfiable, because the design really does produce the wrong outputs on that stimulus. Debugging asks which parts of $C$ to relax to make it satisfiable. Some flows also leave the test bench and the assertion as candidates: Vennsa's OnPoint reported suspects "in the testbench, the assertion, or the design" ([EE Journal, Aug 2010](https://eejournal.com/article/20100810-vennsa)).

### Error Models: Multiplexers and Abnormal Predicates

Two equivalent ways to make a line relaxable:

- **Multiplexer.** Replace line $\ell$ with

$$
\ell' = (\neg s_\ell \wedge \ell) \vee (s_\ell \wedge w_\ell)
$$

  where $s_\ell$ is a select variable and $w_\ell$ is a fresh, unconstrained variable. In plain English: if $s_\ell = 0$ the line behaves as designed, and if $s_\ell = 1$ the solver may give it any value it likes ([Smith et al. 2005](https://www.eecg.utoronto.ca/~veneris/tcad5.pdf)).
- **Abnormal predicate.** Add a literal $a_g$ ("gate $g$ is abnormal") to every clause of gate $g$. With $a_g$ false the clauses force the gate's function; with $a_g$ true they are all satisfied and the gate's output is free ([Sülflow et al. 2008](https://tugraz.elsevierpure.com/ws/portalfiles/portal/82876871/glvlsi08.pdf)). This is Reiter's $AB(c)$ predicate written as clauses.

With one circuit copy $C_j$ per failing test $j$, all copies sharing the same selects $S$, the debugging formula is

$$
\Phi = E_N(S) \wedge \bigwedge_{j=1}^{k} C_j(I_j, O_j)
$$

where $E_N(S)$ says exactly $N$ of the selects are 1. Read it as: "pick $N$ lines, the same $N$ for every test, and for each test find values on those lines that make the outputs come out right." Because the selects are shared but each copy has its own $w$ variables, the fix may need a different value at a suspect for each test. Smith et al. call this model-free diagnosis. Forcing all copies to share one $w$ per line instead models a stuck-at fault (model-based diagnosis), which gives better resolution when that fault model is right ([Smith et al. 2005](https://www.eecg.utoronto.ca/~veneris/tcad5.pdf)).

### Worked Example: One Wrong Gate

A specification and a buggy implementation over inputs $a, b, c, d$:

```text
spec:                     buggy implementation:
g1 = a AND b              g1 = a OR b      <- the bug
g2 = c AND d              g2 = c AND d
g3 = g1 OR g2   (out1)    g3 = g1 OR g2   (out1)
g4 = g1 XOR d   (out2)    g4 = g1 XOR d   (out2)
```

The two disagree on 8 of the 16 input vectors: every vector where exactly one of $a, b$ is 1. Put a multiplexer on each of $g1..g4$ and look at the suspects one failing vector at a time.

| Failing vector $(a,b,c,d)$ | Buggy outputs | Expected outputs | Single suspects (with the value that fixes it) |
|---|---|---|---|
| $(0,1,1,1)$ | $(1, 0)$ | $(1, 1)$ | $g1 = 0$, or $g4 = 1$ |
| $(0,1,0,0)$ | $(1, 1)$ | $(0, 0)$ | $g1 = 0$ only |

The first vector alone cannot tell the real bug from the output gate $g4$: only `out2` is wrong, and forcing `out2` itself would also fix it. The second vector makes both outputs wrong, and only $g1$ feeds both. Intersecting across tests leaves $g1$, which is the actual mistake. With all 8 failing vectors and $N = 1$, the only solution is $\{g1\}$. With $N = 2$ the solver also returns $\{g3, g4\}$, forcing both outputs, which is always a valid but useless explanation, and the supersets of $\{g1\}$.

This was checked by brute-force enumeration in Python; a SAT solver would find the same sets.

### Diagnoses Are Hitting Sets

Reiter's model-based diagnosis predates SAT debugging by almost twenty years and supplies its theory ([Reiter, *Artificial Intelligence* 32, 1987](https://cse.sc.edu/~mgv/csce580sp14/reiter-diagnosis.pdf)):

- A **conflict set** is a set of components that cannot all be normal, given the system description and the observation.
- A **diagnosis** is a minimal set $\Delta$ of components such that assuming exactly $\Delta$ is abnormal is consistent with the observation.
- **Theorem 4.4:** $\Delta$ is a diagnosis if and only if it is a minimal hitting set of the collection of conflict sets.

$$
\Delta \text{ is a diagnosis} \iff \Delta \cap K \neq \emptyset \text{ for every conflict } K, \text{ and no proper subset of } \Delta \text{ has this property.}
$$

In plain English: every reason the design cannot be right must involve at least one part you blame, and you blame as few parts as possible. In SAT terms, a conflict set is the set of gates whose clauses appear in an unsatisfiable core, and a diagnosis is a [[Minimal Unsatisfiable Subsets and Correction Sets|minimal correction set]] (a minimal set of soft clauses whose removal makes the formula satisfiable). That duality is what lets core-based and MaxSAT-based debuggers return the same answers as the multiplexer version.

### What a Suspect Is and Is Not

- **A suspect is a place where a fix exists, not a place where the bug is.** The example's $\{g3, g4\}$ is a valid suspect set that no engineer would accept. More tests shrink the list; they never make it a single certain answer.
- **Error equivalence.** Two different locations can be indistinguishable under any tests, for the same reasons faults can be equivalent in test generation. Smith et al. note that resolution depends on the vectors used and that equivalent solutions are normal ([TCAD 2005](https://www.eecg.utoronto.ca/~veneris/tcad5.pdf)).
- **Dominators help.** If every path from line $x$ to the outputs passes through line $y$, then $y$ can always fix whatever $x$ can. Smith et al. first place multiplexers only on dominators, which they say are about one-fifth of the lines, then refine inside the dominated regions.
- **The cardinality question is real.** One wrong RTL statement can become several wrong gates after synthesis. Debugging at RTL granularity, or grouping the clauses of a statement under one select, keeps $N$ small.

---

## ***How We Got Here***

---

*Diagnosis started as an AI problem and a manufacturing-test problem. SAT debugging joined them around 2004 to 2005 at the University of Toronto, then spent the next decade fighting formula size, and the last decade moving up to regression triage and, lately, to machine learning.*

```mermaid
timeline
    title SAT-based design debugging lineage
    1987 : Reiter, diagnosis from first principles (conflicts and hitting sets)
    2004 : Ali et al., debugging sequential circuits with SAT (ICCAD)
    2005 : Smith, Veneris, Ali, Viglas, multiplexers plus O(n) cardinality counter (TCAD)
    2007 : Abstraction and refinement for debugging (DATE) ; MaxSAT as a suspect filter (FMCAD) ; QBF encodings (ICCAD)
    2008 : Unsat cores to debug multiple errors (GLSVLSI)
    2010 : Bounded model debugging (ASP-DAC) ; MaxSAT debugging journal version (TCAD) ; Vennsa OnPoint ships
    2011 : BugAssist, MaxSAT fault localization for C programs (PLDI)
    2012 : Path-directed abstraction and refinement (DAC, TCAD 2013) ; ECO tools localize with the mux encoding (DATE)
    2018 : Failure triage in RTL regressions from SAT suspect sets (TCAD)
    2019 : Suspect2vec, learned suspect prediction (ASP-DAC)
    2024 to 2026 : LLM bug localization and agentic RTL debugging (arXiv)
```

- **AI diagnosis.** Reiter's paper gives the definitions and the HS-tree algorithm, with conflicts produced on demand by a theorem prover treated as a black box ([AIJ 1987](https://cse.sc.edu/~mgv/csce580sp14/reiter-diagnosis.pdf)). A [[CDCL SAT Solving|SAT solver]] is that black box.
- **SAT arrives.** Ali, Veneris, Safarpour, Drechsler, Smith and Abadir unrolled sequential circuits and put a multiplexer on each line in every cycle with one shared select; on ISCAS'89 and ITC'99 circuits of about 4,000 gates single errors took a few seconds on average, and the largest double-error case (s35932) took 95.8 s for the first, dominator-only pass ([ICCAD 2004](https://www.eecg.utoronto.ca/~veneris/4iccad.pdf); venue from the [Veneris publication list](https://www.eecg.utoronto.ca/~veneris/pubs.html)). Smith et al. published the full formulation the next year ([TCAD 2005](https://www.eecg.utoronto.ca/~veneris/tcad5.pdf)).
- **Shrinking the formula.** Most of the next decade went into making the formula smaller: abstracting state ([DATE 2007](https://www.eecg.utoronto.ca/~veneris/7date2.pdf)), filtering suspects with MaxSAT ([FMCAD 2007](https://www.eecg.utoronto.ca/~veneris/7fmcad.pdf)) or unsat cores ([GLSVLSI 2008](https://tugraz.elsevierpure.com/ws/portalfiles/portal/82876871/glvlsi08.pdf)), QBF encodings that avoid copying the circuit per cycle (Mangassarian et al., ICCAD 2007, from the [publication list](https://www.eecg.utoronto.ca/~veneris/pubs.html)), and debugging only a suffix of the trace ([ASP-DAC 2010](https://www.eecg.utoronto.ca/~veneris/10aspdac.pdf)).
- **A product.** Vennsa Technologies, which Safarpour worked for, sold OnPoint for failed-assertion debugging; in 2010 the company described it as mostly formal, "along with sat solvers" ([EE Journal](https://eejournal.com/article/20100810-vennsa); [ASP-DAC 2010 author line](https://www.eecg.utoronto.ca/~veneris/10aspdac.pdf)).
- **Into ECO.** Tang et al. used the Smith encoding to locate errors before generating patches by interpolation ([DATE 2012](https://past.date-conference.com/date15/files/proceedings/2012/pdffiles/12.6_1.pdf)), the step [[Functional ECO and Patch Generation]] calls finding rectification points.
- **Up to the regression.** From 2018 the Toronto group used SAT suspect sets as signatures to group and route failing tests, then learned to predict suspects ([publication list](https://www.eecg.utoronto.ca/~veneris/pubs.html)).

---

## ***How It Works***

---

*A practical debugger is a loop: build the formula for the cheapest window and the coarsest granularity that might work, ask the solver for suspects, check them, and refine only where needed. Each technique below attacks one of the three costs: circuit size, trace length, and number of solutions.*

### The Debug Loop

```mermaid
flowchart TD
    A[Failing tests + expected outputs] --> B[Pick window of cycles<br/>and suspect granularity]
    B --> C[Build formula: circuit copies,<br/>pinned I/O, error model]
    C --> D{Solve for N suspects}
    D -- UNSAT --> E[N = N + 1]
    E --> D
    D -- solution --> F[Record suspect set,<br/>add blocking clause]
    F --> D
    D -- no more --> G{Any suspect at the window start<br/>or an abstracted part?}
    G -- yes --> H[Grow window or refine abstraction]
    H --> C
    G -- no --> I[Rank, then hand to engineer<br/>or to patch generation]
```

- **Start at $N = 1$** and raise it only when no solution exists. Smith et al. found an exact-$N$ comparator better than "at most $N$," which returns redundant supersets ([TCAD 2005](https://www.eecg.utoronto.ca/~veneris/tcad5.pdf)).
- **Enumerate with blocking clauses.** After a solution with active selects $s_{i_1}, \dots, s_{i_N}$, add $(\neg s_{i_1} \vee \dots \vee \neg s_{i_N})$ so the same set cannot come back, and keep the learned clauses ([TCAD 2005](https://www.eecg.utoronto.ca/~veneris/tcad5.pdf)).
- **Keep the solver off the free variables.** A clause $(s_\ell \vee w_\ell)$ fixes $w_\ell$ whenever the site is inactive, so the solver never branches on it there; Smith et al. report over 250% average speed-up on c2670 and c7552 from this and solution enumeration together.
- **Test in batches.** Split failing tests into passes of $p = 5$ and only keep, for later passes, the lines that were active in earlier solutions.

### Counting Active Selects Cheaply

The constraint "exactly $N$ of $n$ selects are 1" is the expensive part. Written as clauses directly it needs $O(n^{N+1})$ clauses. Smith et al. instead build a binary adder tree over the selects and compare its sum with $N$, which takes $O(n)$ clauses (a full adder is 14 clauses) and lets $N$ change by flipping $\log n + 1$ unit clauses rather than rebuilding the formula ([TCAD 2005](https://www.eecg.utoronto.ca/~veneris/tcad5.pdf)). Later work replaced the counter with MaxSAT, which handles cardinality inside the solver.

### Sequential Circuits and Time Frames

A sequential design is unrolled into an iterative logic array: one copy of the combinational logic per cycle, with next-state outputs of cycle $m-1$ wired to present-state inputs of cycle $m$ ([Ali et al. 2004](https://www.eecg.utoronto.ca/~veneris/4iccad.pdf)).

- **One select per line, shared by every cycle.** A design error is in the hardware, so it is present every cycle even if it is only excited in some of them.
- **Initial state from reset**, as unit clauses. Flip-flops themselves are assumed fault-free in the original formulation.
- **Size** grows as $O(n \cdot k \cdot m)$ for $n$ lines, $k$ failing traces and $m$ cycles. Smith et al. project about 97 million clauses and 14.5 GB for a one-million-gate design with traces of length five ([TCAD 2005](https://www.eecg.utoronto.ca/~veneris/tcad5.pdf)). Real failures are often hundreds of cycles long, which is why the next three sections exist.

### Unsat Cores as a Suspect Filter

Sülflow, Fey, Bloem and Drechsler run the formula once with every abnormal predicate forced to 0. It is unsatisfiable, and the solver's unsat core (mostly derived by propagation, so cheap) names gates that must include a culprit. Those gates' predicates become the only suspects; the loop repeats, adding suspects until the instance becomes satisfiable, with constraints that each core gets at least one active predicate ([GLSVLSI 2008](https://tugraz.elsevierpure.com/ws/portalfiles/portal/82876871/glvlsi08.pdf)).

- They prove the method returns all minimum-cardinality diagnoses, the same answers as the full search.
- Suspects fell by up to 99% and the total time by up to about 10x on combinational benchmarks; for 5 simultaneous faults, 10.81 s against 615.58 s for the standard approach.
- For one or two faults the core extraction can cost more than it saves.

### MaxSAT Formulations

The multiplexer encoding adds variables for every line. Partial [[MaxSAT Algorithms|MaxSAT]] needs none:

| Clause kind | Contents | Solver may violate? |
|---|---|---|
| Hard | Input stimulus, expected outputs | No |
| Soft | The CNF clauses of every gate (or gate groups) | Yes |

A MaxSAT solution leaves the fewest soft clauses unsatisfied; those clauses are a [[Minimal Unsatisfiable Subsets and Correction Sets|minimum correction set]] and map back to gates ([Chen, Safarpour, Marques-Silva, Veneris, TCAD 2010](https://www.eecg.utoronto.ca/~veneris/9tcad2.pdf); journal year from [dblp](https://dblp.uni-trier.de/rec/journals/tcad/ChenSMV10.html)).

- **Finer than a gate.** Each unsatisfied clause is one row of a gate's truth table, so the answer says which input combination of the gate is wrong. In sequential traces each clause also carries its time frame, so a histogram of solutions by cycle shows when the bug was excited.
- **Grouping** clauses by gate or by module turns the same engine into gate-level or hierarchical debugging. Debugging modules first, then clauses inside the guilty module, gave 1.56x per-iteration speed-up on average.
- **Numbers.** Against the Smith encoding on MiniSat on 17 OpenCores and educational bugs, formulas were about 80% smaller and the geometric-mean speed-up was 4.49x (clause level). It lost on the longest traces: mips789 with 158 cycles ran at 0.17x.
- **As a pre-filter.** The FMCAD 2007 version uses MaxSAT with coarse clause groups only to over-approximate the suspect list, removing about 92% of suspects before an exact debugger runs, for about 200x average speed-up ([Safarpour, Mangassarian, Veneris, Liffiton, Sakallah, FMCAD 2007](https://www.eecg.utoronto.ca/~veneris/7fmcad.pdf)).

### Long Traces: Windows and Abstraction

Bugs are usually excited close to where they are observed. Three methods exploit that.

- **Bounded model debugging.** Simulate the trace up to cycle $k_1$, start the formula there with that simulated state, and debug only the suffix to the failure. If a suspect lands on the window's initial state, the error may lie earlier, so extend the window. Grouping all initial-state suspects into one suspect keeps the completeness bound at $N_{max} + 1$ instead of the number of flip-flops plus $N_{max}$. In experiments BMD found the inserted error in 29 of 31 problems against 11 for the full-trace debugger, used under 15% of the trace on average, and never exceeded 8 GB while the baseline ran out of memory on 17 ([Safarpour, Veneris, Najm, ASP-DAC 2010](https://www.eecg.utoronto.ca/~veneris/10aspdac.pdf)).
- **State abstraction.** Replace some flip-flops with free inputs and drop the logic that feeds only them. A suspect on an abstracted part is spurious and triggers refinement. Safarpour and Veneris report up to 60% less memory and about 2x average speed-up ([DATE 2007](https://www.eecg.utoronto.ca/~veneris/7date2.pdf)).
- **Path-directed abstraction.** Keng and Veneris summarize the cycles outside the window with clauses taken from the solver's conflict graphs, refined CEGAR-style. They analyze traces about 64.6% longer than window expansion alone, with 2 memory-outs instead of 12 ([DAC 2012, TCAD 2013](https://www.eecg.utoronto.ca/~veneris/13tcad1.pdf)).

The same windowing idea runs through [[Hardware Model Checking with IC3 and k-Induction]]: never unroll further than the question needs.

### From Suspects to Fixes: Rectification and ECO

For each test, the solver also returns the value $w_\ell$ that a suspect line needed. Those are samples of the function a fix must compute there: 1 on some input vectors, 0 on others. That is exactly the on-set and off-set that [[Functional ECO and Patch Generation]] builds a patch from, and checking that the two sets never overlap over *all* inputs, not just the failing ones, is the rectification-point test in that note.

- **Debugging** asks: is there *some* value per failing test at these $N$ lines? It is an existential question over a handful of tests.
- **Rectification** asks: is there a *function* of the existing signals that fixes the design on every input? That is a 2QBF question, solved by two-copy SAT and read off as a [[Craig Interpolation in Synthesis and Verification|Craig interpolant]], with the gaps between on-set and off-set as [[Don't-Cares and Boolean Relations|don't-cares]].

So ECO engines use debugging as a cheap candidate generator. Tang et al. locate errors with the multiplexer encoding, then generate a patch per error site by interpolation ([DATE 2012](https://past.date-conference.com/date15/files/proceedings/2012/pdffiles/12.6_1.pdf)). Whether the patched design really matches the new specification is then a [[Logic Equivalence Checking]] question.

### Triage Across a Regression

A regression has many failures. Poulos and Veneris run the SAT debugger on each failing test, treat the suspect set as that failure's signature, and rank suspects with an SVM trained on two features: how many cycles separate the suspect's excitation from the failure, and how often the suspect is exercised in passing tests. Failures are then clustered with Affinity Propagation (no fixed number of bins), and each bin goes to the engineer who owns its exemplar's top suspects ([TCAD 2018](https://www.eecg.utoronto.ca/~veneris/tcad18.pdf)).

- Grouping accuracy was 84% and distribution accuracy 81%; fixing the exemplar's root cause cleared 80.6% of a bin's failures.
- The SAT debugger took about 94% of the run time; ranking and binning about 1.2%.

The group then trained models to predict suspect sets without running the full debugger (Suspect2vec, ASP-DAC 2019; probabilistic suspect implications, TCAD 2020; both from the [publication list](https://www.eecg.utoronto.ca/~veneris/pubs.html)).

### The Software Twin: BugAssist

The same formulation localizes bugs in C programs. Jose and Majumdar encode the failing execution path as a trace formula, make the test input and the violated assertion hard clauses, and make each statement's clauses soft, grouped under one selector per line. The complement of a maximum satisfiable subset is a minimal set of statements to blame; blocking clauses enumerate more ([Cause Clue Clauses, PLDI 2011](https://static.aminer.org/pdf/20170130/pdfs/pldi/borimk7gwxfob21httmagudx3ew0juvi.pdf)).

- On the TCAS program from the Siemens suite it pinpointed the exact faulty line in 1,367 of 1,440 runs (about 95%), usually in well under a second, and cut the code to inspect to about 8% of the program.
- Larger Siemens programs needed trace reduction first (slicing, concolic execution, delta debugging); run times ranged up to about 11 hours.

Delta debugging, which [[Compiler Testing and Fuzzing]] uses to shrink failing inputs, minimizes the *test*; SAT debugging minimizes the *blame* inside the program or circuit. They are complementary and often chained.

---

## ***Where It Is Now***

---

*As of December 2026, SAT-based localization is a mature technique that lives inside tools rather than as a headline product. The visible action is in triage across whole regressions and in LLM agents that localize from simulation, and those agents do not use the SAT formulation.*

| Area | State, December 2026 | Source |
|---|---|---|
| Academic SAT debugging | Core formulations settled by about 2013 (cardinality, cores, MaxSAT, windows, abstraction). The Toronto group's later debugging work is triage and learned suspect prediction (2018 to 2020). | [Veneris publication list](https://www.eecg.utoronto.ca/~veneris/pubs.html) |
| Inside ECO | Error localization feeds rectification-point search in functional ECO engines. | [Tang et al. DATE 2012](https://past.date-conference.com/date15/files/proceedings/2012/pdffiles/12.6_1.pdf); [[Functional ECO and Patch Generation]] |
| Commercial triage | Cadence Verisium AutoTriage buckets regression failures with ML and learns from engineers' manual assignments; early users reported up to 70% less debug time (Cadence's claim, Nov 2023). | [Cadence blog](https://community.cadence.com/cadence_blogs_8/b/fv/posts/automate-regression-failure-triage-with-the-cadence-verisium) |
| Agentic root-cause analysis | ChipAgents RCA explores traces, ranks competing hypotheses with confidence scores, and reruns only a few "witness" simulations with waveforms; its Triage pass merges failures with different signatures but one cause. No benchmark is public. | [Semiconductor Engineering sponsored blog, Oct 29 2026](https://semiengineering.com/scaling-autonomous-root-cause-analysis-for-regression-triage/) |
| LLM bug localization | LiK, a fine-tuned 16B model, names the buggy Verilog line with 93.38% pass@1 on 102 RTLLM-derived cases, from the description and code alone, without a testbench. | [arXiv 2409.15186](https://arxiv.org/html/2409.15186v2) |
| Agentic RTL repair | RTLDetective (UCSD) forces an LLM's predicted intermediate values into simulation to test them, then repairs; 86.1% fix rate on 194 buggy instances (74.1% for functional bugs) against 72.2% for MEIC. No SAT or formal step. | [arXiv 2611.31709](https://arxiv.org/pdf/2611.31709) |

Two observations.

- **The LLM work does not compare against SAT debugging.** Neither LiK nor RTLDetective cites or benchmarks against the formal line; their baselines are other LLM tools and simulation-based methods such as Strider. RTLDetective's counterfactual simulation, forcing a value at a signal and checking whether the failure goes away, is the multiplexer idea run by simulation instead of by a solver.
- **The benchmarks differ.** SAT debuggers were judged on ISCAS, ITC'99 and OpenCores designs with long traces; LLM tools on small RTLLM-style designs with short self-checking testbenches. There is no shared benchmark where both have been run.

---

## ***Trade-offs & Open Problems***

---

*SAT debugging is exact about what it answers and silent about what matters most to the engineer: which of the valid suspects is the real bug. Its costs grow with design size times trace length, and its error model decides what it can see.*

| Choice | Gains | Costs |
|---|---|---|
| Multiplexer plus counter | Simple, any SAT solver, exact enumeration | Extra variables per line; counter size; slow for large $N$ |
| Unsat cores first | Big suspect reduction for multiple errors | Overhead dominates for $N \le 2$ |
| MaxSAT | Smaller formula, finer granularity, time-frame info | Slower on long traces in published results |
| Window or abstraction | Handles long traces within memory | Refinement loops; completeness needs care |
| Model-free vs model-based | Model-free catches any error type | Worse resolution than a correct fault model |

- **Ranking, not finding.** The exact method returns every valid suspect set, many of them true but useless (output pins, dominators). Turning a list of 13 or 42 suspects (the averages Ali et al. report for single and double errors) into "look here first" needs heuristics or learning ([ICCAD 2004](https://www.eecg.utoronto.ca/~veneris/4iccad.pdf)).
- **Specification bugs.** The method trusts the expected outputs. If the reference model or assertion is wrong, the suspects are wrong. Including the test bench and assertions as suspects, as OnPoint did, helps but enlarges the search.
- **Missing logic.** A bug that is an omitted condition has no line to put a multiplexer on. The nearest line that can absorb the fix is reported instead, which is correct as a fix site and confusing as a diagnosis.
- **Scale.** Unrolled formulas for million-gate designs over hundreds of cycles remain the limit. Windowing works because bugs are usually close to failures, not always.
- **LLMs and solvers have not been combined.** The obvious hybrid, an LLM proposing hypotheses and a SAT check confirming that a fix exists at the proposed site for all failing tests, has no public evaluation as of December 2026 that this run found.

---

## ***Resources***

---

*Read Smith et al. 2005 for the formulation, Reiter for the theory, Chen et al. 2010 for MaxSAT, and the bounded model debugging paper for how long traces are handled in practice.*

**Theory**

- Raymond Reiter, [A Theory of Diagnosis from First Principles (*Artificial Intelligence* 32, 1987)](https://cse.sc.edu/~mgv/csce580sp14/reiter-diagnosis.pdf).

**Core formulations**

- Moayad Fahim Ali, Andreas Veneris, Sean Safarpour, Rolf Drechsler, Alexander Smith, Magdy Abadir, [Debugging Sequential Circuits Using Boolean Satisfiability (ICCAD 2004)](https://www.eecg.utoronto.ca/~veneris/4iccad.pdf).
- Alexander Smith, Andreas Veneris, Moayad Fahim Ali, Anastasios Viglas, [Fault Diagnosis and Logic Debugging Using Boolean Satisfiability (TCAD 2005)](https://www.eecg.utoronto.ca/~veneris/tcad5.pdf).
- André Sülflow, Görschwin Fey, Roderick Bloem, Rolf Drechsler, [Using Unsatisfiable Cores to Debug Multiple Design Errors (GLSVLSI 2008)](https://tugraz.elsevierpure.com/ws/portalfiles/portal/82876871/glvlsi08.pdf).
- Sean Safarpour, Hratch Mangassarian, Andreas Veneris, Mark H. Liffiton, Karem A. Sakallah, [Improved Design Debugging Using Maximum Satisfiability (FMCAD 2007)](https://www.eecg.utoronto.ca/~veneris/7fmcad.pdf).
- Yibin Chen, Sean Safarpour, João Marques-Silva, Andreas Veneris, [Automated Design Debugging with Maximum Satisfiability (TCAD 2010)](https://www.eecg.utoronto.ca/~veneris/9tcad2.pdf).

**Scaling to long traces**

- Sean Safarpour, Andreas Veneris, [Abstraction and Refinement Techniques in Automated Design Debugging (DATE 2007)](https://www.eecg.utoronto.ca/~veneris/7date2.pdf).
- Sean Safarpour, Andreas Veneris, Farid Najm, [Managing Verification Error Traces with Bounded Model Debugging (ASP-DAC 2010)](https://www.eecg.utoronto.ca/~veneris/10aspdac.pdf).
- Brian Keng, Andreas Veneris, [Path Directed Abstraction and Refinement for SAT-Based Design Debugging (TCAD 2013; DAC 2012)](https://www.eecg.utoronto.ca/~veneris/13tcad1.pdf).

**Triage, ECO and software**

- Zissis Poulos, Andreas Veneris, [Failure Triage in RTL Regression Verification (TCAD 2018)](https://www.eecg.utoronto.ca/~veneris/tcad18.pdf).
- Kai-Fu Tang, Po-Kai Huang, Chun-Nan Chou, Chung-Yang (Ric) Huang, [Multi-Patch Generation for Multi-Error Logic Rectification by Interpolation with Cofactor Reduction (DATE 2012)](https://past.date-conference.com/date15/files/proceedings/2012/pdffiles/12.6_1.pdf).
- Manu Jose, Rupak Majumdar, [Cause Clue Clauses: Error Localization using Maximum Satisfiability (PLDI 2011)](https://static.aminer.org/pdf/20170130/pdfs/pldi/borimk7gwxfob21httmagudx3ew0juvi.pdf).
- [Andreas Veneris's publication list](https://www.eecg.utoronto.ca/~veneris/pubs.html), for the QBF, trace compaction and suspect-prediction papers.

**Industry and frontier**

- [EE Journal on Vennsa OnPoint (Aug 2010)](https://eejournal.com/article/20100810-vennsa).
- [Cadence: automate regression failure triage with Verisium (Nov 2023)](https://community.cadence.com/cadence_blogs_8/b/fv/posts/automate-regression-failure-triage-with-the-cadence-verisium).
- [Semiconductor Engineering: scaling autonomous root-cause analysis for regression triage (ChipAgents, Oct 2026)](https://semiengineering.com/scaling-autonomous-root-cause-analysis-for-regression-triage/).
- Bingkun Yao et al., ["Location is Key": LLM for Functional Bug Localization in Verilog (arXiv 2409.15186)](https://arxiv.org/html/2409.15186v2).
- Neusha Javidnia, Ruisi Zhang, Farinaz Koushanfar, [RTLDetective: Agentic RTL Debugging through Dataflow Analysis and Simulation-Guided Fault Localization (arXiv 2611.31709)](https://arxiv.org/pdf/2611.31709).

**Demos in this note.** The four-gate example was checked by brute-force enumeration of every input vector and every one- and two-line suspect set in a short pure-Python script (Python 3, December 18 2026). No SAT or MaxSAT solver was run: this environment cannot install them. Not confirmed from the sources read: the QBF debugging papers (seen only in the publication list), what became of Vennsa after 2012, and any public evaluation of ChipAgents RCA.

---

## ***Related Notes***

---

*The checker that produces the failures, the theory the suspects come from, and the patching that follows them.*

- [[CDCL SAT Solving]]: how the solver behind these queries searches and reports cores.
- [[Functional ECO and Patch Generation]]: what happens after localization; suspects become rectification points and patches.
- [[Craig Interpolation in Synthesis and Verification]]: how a fix function is read off the two-copy SAT proof once a site is chosen.
- [[Don't-Cares and Boolean Relations]]: the flexibility at a suspect line, the set of values a fix may take.
- [[Logic Equivalence Checking]]: the miter and counterexamples that often start a debugging session, and the check that signs off the fix.
- [[Hardware Model Checking with IC3 and k-Induction]]: where counterexample traces come from, and the same windowing ideas.
- [[Logic Synthesis with And-Inverter Graphs]]: why one RTL bug becomes several wrong gates after synthesis.
- [[LLM-Generated RTL]]: the source of many new bugs, and the LLM tools now localizing them.
- [[LLM-Generated Testbenches and Assertions]]: the expected outputs the debugger must trust.
- [[Compiler Testing and Fuzzing]]: delta debugging and test-case reduction, the complement of blame minimization.
- [[DQBF and Skolem Function Synthesis]]: the quantified form of "is there a fix here for every input."
- [[Minimal Unsatisfiable Subsets and Correction Sets]]: the general theory behind suspects: MUSes, MCSes, the hitting-set duality, and the extraction, enumeration and MaxSAT algorithms debuggers call.
- [[MaxSAT Algorithms]]: the solvers behind the partial MaxSAT formulation, from Fu-Malik and msu3 (which did well on design-debugging benchmarks) to OLL, MaxHS and anytime hybrids.
