---
tags:
  - compilers
  - frontier
  - datalog
  - incremental-computation
  - differential-dataflow
  - dbsp
  - static-analysis
  - program-analysis
status: complete
sources:
  - https://www.microsoft.com/en-us/research/publication/differential-dataflow/
  - https://blog.acolyer.org/?p=979
  - https://sing.stanford.edu/curis-fellowships/rh/naiad.pdf
  - https://arxiv.com/abs/1812.02639
  - https://researchr.org/publication/GuptaMS93
  - https://arxiv.org/pdf/1711.03987
  - https://researchr.org/publication/SzaboEV16
  - https://voelter.de/data/pub/inca-oopsla2018.pdf
  - https://www.pl.informatik.uni-mainz.de/files/2021/04/inca-whole-program.pdf
  - https://pldi21.sigplan.org/details/pldi-2021-papers/1/Incremental-Whole-Program-Analysis-in-Datalog-with-Lattices
  - https://souffle-lang.github.io/ppdp21.html
  - https://mihaibudiu.github.io/work/ddlog.pdf
  - https://awesome.ecosyste.ms/projects/github.com%2Fvmware-archive%2Fdifferential-datalog
  - https://ar5iv.labs.arxiv.org/html/2203.16684
  - https://mihaibudiu.github.io/work/budiu-vldb25.pdf
  - https://github.com/feldera/feldera
  - https://www.feldera.com/overview
  - https://materialize.com/blog/recursion-in-materialize/
  - https://materialize.com/changelog/2024-12-23-recursive-ctes/
  - https://github.com/rust-lang/datafrog
  - https://rust-lang.github.io/polonius/print.html
  - https://arxiv.org/html/2511.00865v1
  - https://arxiv.org/pdf/2607.23971
  - https://githubnext.com/projects/incremental-codeql/
  - https://github.blog/changelog/2025-05-28-incremental-security-analysis-makes-codeql-up-to-20-faster-in-pull-requests
  - https://github.blog/changelog/2026-03-24-faster-incremental-analysis-with-codeql-in-pull-requests/
  - https://github.blog/changelog/2026-06-10-incremental-analysis-for-go-c-c-and-codeql-cli
  - https://docs.github.com/en/code-security/how-tos/find-and-fix-code-vulnerabilities/scan-from-the-command-line/incremental-analysis
  - https://docs.rs/crate/differential-dataflow/latest/builds/3136044
created: 2026-11-28
updated: 2026-11-28
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Semi-Naive Evaluation Is Already Incremental|Semi-Naive Evaluation Is Already Incremental]]
    - [[#Insertions Are Easy, Deletions Are Hard|Insertions Are Easy, Deletions Are Hard]]
    - [[#Three Classic Answers - Counting, DRed, Backward-Forward|Three Classic Answers - Counting, DRed, Backward-Forward]]
    - [[#Changes as Data - Z-Sets and Weighted Collections|Changes as Data - Z-Sets and Weighted Collections]]
    - [[#Partially Ordered Time|Partially Ordered Time]]
    - [[#Lattices and Recursive Aggregation|Lattices and Recursive Aggregation]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#A Worked Example - Deleting One Call Edge|A Worked Example - Deleting One Call Edge]]
    - [[#Differential Dataflow - Iterate, Arrange, Retract|Differential Dataflow - Iterate, Arrange, Retract]]
    - [[#DBSP - Recursion as a Circuit|DBSP - Recursion as a Circuit]]
    - [[#IncA and DRedL - Incremental Lattices|IncA and DRedL - Incremental Lattices]]
    - [[#LADDDER - Inflationary Aggregation on Timestamps|LADDDER - Inflationary Aggregation on Timestamps]]
    - [[#Engines Side by Side|Engines Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Whole-program analyses written in Datalog (points-to, call graphs, [[Taint Analysis|taint]]) take seconds to minutes from scratch, but an edit changes a handful of facts. Incremental Datalog keeps the derived facts and updates them after an edit; differential dataflow and DBSP are the two general engines that make this work even through recursion and deletion.*

- **Datalog is the natural input.** Many analyses are recursive set equations, and [[Dataflow Analysis]] and [[Pointer and Alias Analysis]] show them as Datalog rules (Doop, Soufflé). An edit to the program becomes an edit to the input relations (add or remove `Calls(f, g)`, `Assign(x, y)`), so "re-analyze after an edit" becomes "maintain a recursive view under insertions and deletions".
- **Insertions are the easy half.** Semi-naive evaluation already derives only from *new* facts, so an inserted fact just restarts the fixed-point loop from that fact. **Deletions are the hard half,** because a fact may have other derivations, and in recursive rules a cycle of facts can appear to support itself.
- **Three generations of answers.** Database work from 1993 gave *counting* (track how many derivations a fact has; sound only without recursion) and *DRed* (over-delete everything that might depend on the deleted fact, then re-derive what still holds) ([Gupta, Mumick, Subrahmanian, SIGMOD 1993](https://researchr.org/publication/GuptaMS93)). **Differential dataflow** (McSherry et al., CIDR 2013) stamps every change with a partially ordered time, an (input version, loop iteration) pair, so counts are kept *per iteration* and a cycle cannot hold itself up. **DBSP** (VLDB 2023 best paper) recasts this as a small algebra of streams and proves that semi-naive evaluation and its incremental version fall out of two rewrite rules.
- **Program analysis needs more than sets.** Constant propagation and intervals aggregate lattice values over cycles, which plain incremental Datalog cannot maintain. IncA's **DRedL** (OOPSLA 2018) and **LADDDER** (PLDI 2021, built on differential dataflow) extended incremental solvers to recursive lattice aggregation; LADDDER kept points-to, constant and interval facts current with "the vast majority of changes" processed "in less than 100 ms" on Java programs up to 105k lines ([Szabó, Erdweg, Bergmann, PLDI 2021](https://www.pl.informatik.uni-mainz.de/files/2021/04/inca-whole-program.pdf)).
- **As of November 2026**, fine-grained incremental Datalog is strongest in data systems (Feldera on DBSP, Materialize on differential dataflow) and in research analyzers (FlowLog compiles Soufflé-style programs onto differential dataflow and retracts one Doop fact in about 7 ms versus 2.23 s from scratch). The biggest production static analyzer, GitHub's CodeQL, went *coarse-grained* instead: since 2025 to 2026 it re-extracts only changed files into an overlay on a cached database, with 2026 speedups of up to 70% on long scans.

## ***The Problem***
---
*An IDE or a pull-request check wants analysis results in milliseconds to seconds after an edit, but precise whole-program analyses take minutes and gigabytes from scratch. Re-running them is wasteful because most of the result does not change.*

Whole-program analyses do not fit the per-function or per-file caching that [[Incremental Computation]] gives a compiler front end. A points-to fact about `main` can depend on an allocation in a library three call levels away, and the dependencies are recursive. The numbers that motivated the field:

| Setting | From-scratch cost | Source |
|---|---|---|
| Soufflé points-to on OpenJDK 7 (1.4M variables) | Under a minute, parallel C++ | [[Dataflow Analysis#Analyses Written in Datalog|Dataflow Analysis]] |
| IncA's first solver, lattice points-to on MiniJava | ~35 s initial; deleting *one* assignment took up to 22 s, mean 9 s | [LADDDER paper, §2](https://www.pl.informatik.uni-mainz.de/files/2021/04/inca-whole-program.pdf) |
| GitHub Next's incremental CodeQL prototype | Initialization "could take an hour" and tens of GB for projects under 10 KLoC; updates then averaged a few seconds | [GitHub Next](https://githubnext.com/projects/incremental-codeql/) |

The GitHub Next study also measured the opportunity: for a Ruby SQL-injection analysis, the result changed by more than 10% only for commits touching more than about 1,000 lines ([GitHub Next](https://githubnext.com/projects/incremental-codeql/)). Small edits make small result changes, so an engine whose cost tracks the size of the *change* should win by orders of magnitude.

Three things make that hard:

| Difficulty | Why it bites in program analysis |
|---|---|
| **Recursion** | Reachability, points-to and call-graph construction are fixed points; one deleted edge can invalidate a long chain |
| **Deletion** | Code is deleted as often as added; a deleted fact's consequences may still be derivable some other way |
| **Lattices and aggregation** | Flow-sensitive analyses join values (`⊔`) at merge points; a deletion can *lower* a value, which a monotone fixed-point engine never does |

## ***Foundations***
---
*Six ideas carry the topic: semi-naive evaluation, the asymmetry between insertion and deletion, the classic deletion algorithms, changes represented as weighted data, partially ordered time, and why lattice aggregation needs special handling.*

### Semi-Naive Evaluation Is Already Incremental

Take reachability over a call graph, the core of call-graph-based analyses:

```prolog
Reach(main).
Reach(g) :- Reach(f), Calls(f, g).
```

Naive bottom-up evaluation recomputes every rule from all facts each round. Semi-naive evaluation joins only the facts that are *new* in the last round:

$$
\Delta R_{i+1} = \pi_{g}\big(\Delta R_i \bowtie \mathit{Calls}\big) \setminus R_i,
\qquad
R_{i+1} = R_i \cup \Delta R_{i+1}
$$

*In words: each round, follow call edges only out of functions that became reachable last round, and keep the targets you had not seen. Stop when a round adds nothing.* This is the same worklist algorithm as [[Dataflow Analysis]]; that note shows semi-naive evaluation on Doop's points-to rules.

Semi-naive evaluation is incremental *within* one run: round $i+1$ is an update to round $i$. Incremental Datalog asks for the same thing *across* runs, when the input relation `Calls` itself changes.

### Insertions Are Easy, Deletions Are Hard

If the edit inserts a call edge `Calls(b, c)`, set $\Delta R_0$ to whatever the new edge immediately makes reachable and resume the loop above. Because Datalog without negation is monotone, new input can only add conclusions, and the old result is still a valid starting point.

A deletion has no such shortcut. Removing `Calls(main, a)` makes `a` unreachable only if *no other derivation* of `Reach(a)` survives. Two complications:

- **Alternative derivations.** `c` might be reachable through `a` and through `b`; deleting the edge to `a` must not delete `c`.
- **Self-supporting cycles.** If `a` calls `c` and `c` calls `a`, then `Reach(a)` has a derivation from `Reach(c)` and vice versa. After the edge from `main` goes, each still "has a reason", but neither is truly reachable. Any algorithm that just counts surviving derivations will keep them alive.

### Three Classic Answers - Counting, DRed, Backward-Forward

Gupta, Mumick and Subrahmanian's "Maintaining Views Incrementally" (SIGMOD 1993) introduced the two standard algorithms ([researchr](https://researchr.org/publication/GuptaMS93)); Hu, Motik and Horrocks's AAAI 2018 paper is a clear modern comparison ([arXiv 1711.03987](https://arxiv.org/pdf/1711.03987)):

| Algorithm | Idea | Strength | Weakness |
|---|---|---|---|
| **Counting** | Store how many distinct derivations each fact has; delete a fact when its count hits zero | Optimal for non-recursive rules; no backward search | "applicable only to nonrecursive rules": cyclic derivations keep counts above zero |
| **DRed** (delete and re-derive) | First "overdeleting all facts that depend on the removed explicit facts", then re-derive any overdeleted fact that still has a derivation | Correct with recursion | Overdeletion can sweep away most of the result for a small edit, then rebuild it |
| **Backward/Forward** (Motik et al., AAAI 2015) | Before deleting a fact, search backward and forward for an alternative derivation | "often, but not always, outperforms DRed" | Backward rule evaluation can dominate on some data |

The AAAI 2018 paper's hybrids keep separate counters for non-recursive and recursive derivations and use them to cut overdeletion and backward search ([Hu, Motik, Horrocks](https://arxiv.org/pdf/1711.03987)). IncA's original solver was a DRed-style engine, which is why one deletion could cost almost as much as a fresh run.

### Changes as Data - Z-Sets and Weighted Collections

Differential dataflow and DBSP both represent a collection, and a change to it, as the same kind of object: records with integer weights. DBSP's definition: "A Z-set is a database table where each row has an associated weight, possibly negative" ([DBSP, extended version](https://mihaibudiu.github.io/work/budiu-vldb25.pdf)). A deletion is a row with weight $-1$; applying a change is addition.

With changes as data, the incremental version of any query $Q$ over a stream of inputs is

$$
Q^{\Delta} = D \circ Q \circ I
$$

*In words: add up all changes so far ($I$, integration) to get the current input, run the query, and take the difference of successive outputs ($D$).* The power comes from rules that avoid ever running $Q$ in full. Linear operators (filter, projection, union) are their own incremental versions. A join is bilinear, and its incremental form needs only the change on each side joined with the *accumulated* other side:

$$
\Delta(a \bowtie b) \;=\; \Delta a \bowtie \Delta b \;+\; a_{\text{old}} \bowtie \Delta b \;+\; \Delta a \bowtie b_{\text{old}}
$$

*In words: new join results come from new-meets-new, old-meets-new and new-meets-old; old-meets-old is already in the output.* The one awkward operator is `distinct`, which turns weights into set membership. It is not linear (two derivations of weight 1 add to 2, but `distinct` maps both the sum and each part to 1), so it needs a dedicated incremental form that remembers past input ([DBSP](https://mihaibudiu.github.io/work/budiu-vldb25.pdf)). [[Incremental Computation#Incremental Queries over Collections - DBSP|Incremental Computation]] and [[Stream Processing#Streams, Tables and Incremental Views|Stream Processing]] cover the non-recursive part of DBSP; this note focuses on recursion.

### Partially Ordered Time

The key idea of differential dataflow is that versions of a collection inside an iterative computation are indexed by *pairs* $t = (e, i)$: input version (epoch) $e$ and loop iteration $i$. Pairs are ordered component-wise, so $(0,1)$ and $(1,0)$ are **incomparable**: iteration 1 of the old input and iteration 0 of the new input do not feed each other ([Colyer's summary of the CIDR paper](https://blog.acolyer.org/?p=979)).

Each collection is stored as a trace of differences, and the value at time $t$ is the sum of all differences at times at or before it:

$$
x_t = \sum_{s \le t} \delta x_s
\qquad\Longleftrightarrow\qquad
\delta x_t = x_t - \sum_{s < t} \delta x_s
$$

*In words: a difference at $(e, i)$ records only what is new at that input version and that iteration, after accounting for everything earlier in both directions.* The paper's example is $\delta A_{(1,1)} = A_{(1,1)} - (\delta A_{(0,0)} + \delta A_{(0,1)} + \delta A_{(1,0)})$. A total order would force one dimension to come first, and the paper argues that differences could then "be used either to update the computation's input collections or to perform iteration, but not both" ([Colyer](https://blog.acolyer.org/?p=979)). The partial order is what makes an *edit to the input* and the *iterations of a fixed point* reuse each other's work. Timely dataflow supplies the timestamps: "Every path around a cycle includes a special node that increments the innermost coordinate of the timestamp" ([Murray et al., CACM 2016](https://sing.stanford.edu/curis-fellowships/rh/naiad.pdf)).

### Lattices and Recursive Aggregation

Plain Datalog computes sets, so its only lattice is the powerset ordered by inclusion. Constant propagation, intervals, string prefixes and strong-update points-to need custom lattices and a join ($\sqcup$) or meet over all incoming values, inside recursion (loops in the analyzed program become cycles in the rules). The IncA paper puts the gap plainly: existing incremental frameworks "only consider the powerset lattice", but "many practically relevant analyses build on custom lattices and aggregation over lattice values" ([Szabó et al., OOPSLA 2018](https://voelter.de/data/pub/inca-oopsla2018.pdf)).

The trouble is that an aggregate *changes value* rather than appearing or disappearing. Standard semantics treat the change as delete-old plus insert-new, and a delete inside a recursive aggregate re-triggers the whole deletion problem, now with values that can move down the lattice. [[Abstract Interpretation]] has the general theory of these fixed points.

## ***How We Got Here***
---
*Two lines of work met: deductive databases, which learned to maintain recursive views in the 1990s, and data-parallel dataflow, which learned to iterate incrementally in 2013. Program analysis borrowed from both once analyses moved into Datalog in the late 2000s.*

```mermaid
timeline
    title Incremental Datalog and differential dataflow
    1993 : Counting and DRed (SIGMOD)
    2009 : Doop, points-to in Datalog
    2013 : Differential dataflow (CIDR) and Naiad
    2015 : Backward/Forward maintenance (AAAI)
    2016 : IncA (ASE) and Souffle
    2018 : IncA with lattices (OOPSLA)
    2019 : DDlog, Datalog compiled to differential dataflow
    2020 : Shared arrangements (PVLDB)
    2021 : LADDDER (PLDI), elastic incremental Souffle (PPDP)
    2023 : DBSP best paper at VLDB, Feldera
    2024 : Materialize recursive CTEs stable
    2025 : FlowLog, CodeQL incremental PR scans
    2026 : CodeQL incremental for all languages and the CLI
```

| Year | Milestone | Why it mattered |
|---|---|---|
| 1993 | Gupta, Mumick, Subrahmanian, "Maintaining Views Incrementally" ([SIGMOD](https://researchr.org/publication/GuptaMS93)) | Counting for non-recursive views, DRed for recursive ones; the baseline for 20 years |
| 2013 | McSherry, Murray, Isaacs, Isard, "Differential dataflow" ([CIDR 2013](https://www.microsoft.com/en-us/research/publication/differential-dataflow/)), on the Naiad prototype | Incremental computation for "arbitrarily nested iteration"; maintained strongly connected components of a 24-hour Twitter graph with sub-second latency ([Colyer](https://blog.acolyer.org/?p=979)) |
| 2015 | Motik et al., Backward/Forward | Search for alternative derivations instead of overdeleting ([Hu, Motik, Horrocks](https://arxiv.org/pdf/1711.03987)) |
| 2016 | Szabó, Erdweg, Voelter, "IncA: A DSL for the Definition of Incremental Program Analyses" ([ASE 2016](https://researchr.org/publication/SzaboEV16)) | Incremental analyses inside the MPS language workbench, on the Viatra Query engine; relational only |
| 2018 | IncA with lattices, DRedL ([OOPSLA 2018](https://voelter.de/data/pub/inca-oopsla2018.pdf)) | First incremental maintenance of recursive lattice aggregation for program analyses |
| 2019 | Ryzhyk and Budiu, Differential Datalog ([paper](https://mihaibudiu.github.io/work/ddlog.pdf)), Datalog 2.0 workshop | "A DDlog programmer writes traditional, non-incremental Datalog programs"; the compiler emits Rust over differential dataflow; used for a 6,000-line incremental reimplementation of the OVN network controller |
| 2020 | McSherry, Lattuada, Schwarzkopf, Roscoe, "Shared Arrangements" ([arXiv](https://arxiv.com/abs/1812.02639)) | Indexed state reused across queries; reported "order-of-magnitude improvements", including for program analysis |
| 2021 | LADDDER ([PLDI 2021](https://pldi21.sigplan.org/details/pldi-2021-papers/1/Incremental-Whole-Program-Analysis-in-Datalog-with-Lattices)); Zhao, Subotić, Raghothaman, Scholz, elastic incrementalization ([PPDP 2021](https://souffle-lang.github.io/ppdp21.html)) | Whole-program lattice analyses in milliseconds; and the counterpoint that "recomputation can be cheaper than incrementalization for large updates" |
| 2023 | DBSP, Budiu, Chajed, McSherry, Ryzhyk, Tannen ([VLDB 2023](https://ar5iv.labs.arxiv.org/html/2203.16684)) | "started as an attempt to provide a simpler formalization" of differential dataflow; a universal incrementalization algorithm for SQL and stratified Datalog |
| 2025 to 2026 | FlowLog ([arXiv 2025](https://arxiv.org/html/2511.00865v1), [demo 2026](https://arxiv.org/pdf/2607.23971)); CodeQL incremental PR analysis ([May 2025](https://github.blog/changelog/2025-05-28-incremental-security-analysis-makes-codeql-up-to-20-faster-in-pull-requests) to [June 2026](https://github.blog/changelog/2026-06-10-incremental-analysis-for-go-c-c-and-codeql-cli)) | Optimizing Datalog compiler on differential dataflow; production incrementality, but at file granularity |

## ***How It Works***
---
*One worked example shows why per-iteration counts beat both counting and DRed. Then the mechanisms: differential dataflow's iterate and arrangements, DBSP's circuits, and the two lattice-aware solvers built for program analysis.*

### A Worked Example - Deleting One Call Edge

The program's call graph, as input facts:

```prolog
Calls(main, a).  Calls(a, c).  Calls(c, a).
Calls(main, b).  Calls(b, d).
```

```mermaid
flowchart LR
    main --> a
    a --> c
    c --> a
    main --> b
    b --> d
    linkStyle 0 stroke:#d33,stroke-width:3px
```

From-scratch semi-naive evaluation of `Reach` derives facts in rounds:

| Round | New facts | Derivation |
|---|---|---|
| 0 | `main` | the base fact |
| 1 | `a`, `b` | from `main` |
| 2 | `c`, `d` | `c` from `a`, `d` from `b` |
| 3 | (none new) | `a` derived again from `c`, already present |

Now the edit deletes `Calls(main, a)` (red). The right answer is `Reach = {main, b, d}`: `a` and `c` only hold each other up.

| Algorithm | What it does | Result |
|---|---|---|
| **Counting** (per fact) | `a` had 2 derivations (from `main`, from `c`); now 1. `c` has 1 (from `a`). Nothing hits zero | **Wrong**: keeps `a` and `c` |
| **DRed** | Overdelete `a`, then everything derived from it: `c`. Re-derive: `a` needs `main→a` (gone) or `Reach(c)` (overdeleted); `c` needs `Reach(a)` (overdeleted) | Correct, but the overdeletion phase touches all of `a`'s downstream facts, however many there are |
| **Per-round counts** (differential dataflow, LADDDER) | Each derivation is recorded at the round it first held. `Reach(a)` at round 1 was supported by `Reach(main)` at round 0; the derivation from `c` exists only at round 3, so it cannot support `a` at round 1. Retract the round-1 support: `a` disappears at round 1, `c` at round 2, and the round-3 re-derivation of `a` disappears with `c` | Correct, and work is proportional to the facts whose support actually changed |

LADDDER's paper states the rule that makes the third row work: tuples carry per-timestamp support counts, and "a tuple can only depend on tuples derived in earlier iterations", so cycles cannot become self-justifying. In its own example, deleting one call decrements two counts from 2 to 1 and propagation stops after three steps, "with no over-deletion" ([Szabó, Erdweg, Bergmann](https://www.pl.informatik.uni-mainz.de/files/2021/04/inca-whole-program.pdf)).

Had the edit instead *inserted* `Calls(d, c)`, every engine does the same cheap thing: one new join result, `Reach(c)` gains a derivation at round 3, already present, and semi-naive evaluation stops.

### Differential Dataflow - Iterate, Arrange, Retract

Differential dataflow is a Rust library on top of timely dataflow (the Naiad model, reimplemented). A program is a dataflow graph of collection operators (`map`, `filter`, `join`, `distinct`, `reduce`), plus `iterate` for fixed points. Reachability looks like this (a simplified sketch in the style of the library's examples; exact signatures vary between versions):

```rust
// edges: Collection<(Node, Node)>   roots: Collection<Node>
let reach = roots.iterate(|reach| {
    let edges = edges.enter(&reach.scope());   // bring outer data into the loop
    let roots = roots.enter(&reach.scope());
    reach.map(|n| (n, ()))
         .join_map(&edges, |_src, &(), &dst| dst) // follow one edge
         .concat(&roots)
         .distinct()                              // set semantics
});
```

What happens at run time:

1. **Every update is a `(record, time, diff)` triple.** Deleting an edge feeds `((main, a), epoch 1, -1)` into `edges`.
2. **Inside `iterate`, times gain a loop counter.** The deletion enters the loop at `(1, 0)` and spreads through `join` and `distinct` as differences at `(1, 1)`, `(1, 2)`, and so on, only for records it affects.
3. **Operators keep their input history, indexed by key.** These indexed traces are **arrangements**. A `join` needs the accumulated other side at every earlier time, so it consults the arrangement rather than recomputing. Shared arrangements let several queries, or several rules, reuse one index ([McSherry et al.](https://arxiv.com/abs/1812.02639)).
4. **[[Progress Tracking in Dataflows|Progress tracking]] compacts history.** When the system knows no more updates can arrive at or before some time, it may merge differences up to that time; in the original Naiad prototype, a trace could be consolidated into a checkpoint at time $t$ once no earlier updates could arrive ([Colyer](https://blog.acolyer.org/?p=979)).

Batch and incremental runs share the code path: DDlog's authors note that "non-incremental (traditional) evaluation can be implemented as a special case, starting from empty relations" ([DDlog](https://mihaibudiu.github.io/work/ddlog.pdf)). FlowLog uses this to compile one Soufflé-style program for "one-shot, incremental, or profiled execution" ([FlowLog demo](https://arxiv.org/pdf/2607.23971)).

### DBSP - Recursion as a Circuit

DBSP programs are circuits over streams with four basic operators: lifted functions, delay $z^{-1}$ (the previous stream element), and two for recursion: "δ0 creates a stream from a scalar value, and ∫ creates a scalar value from a stream" ([DBSP](https://ar5iv.labs.arxiv.org/html/2203.16684)). A recursive rule $O = R(I, O)$ becomes a loop: "Build a cycle, connecting the output to the corresponding recursive input via a delay" ([DBSP extended](https://mihaibudiu.github.io/work/budiu-vldb25.pdf)).

```mermaid
flowchart LR
    I[input I] --> d0[δ0: start the loop]
    d0 --> R[rule body R]
    R --> out((iterates))
    out --> z["z⁻¹: last iterate"]
    z --> R
    out --> int["∫: sum to the fixed point"]
    int --> O[output O]
```

*In words: feed the input in once, let the rule body consume its own previous output, and sum the iterates to get the fixed point.* Two results follow by pure algebra:

- **Semi-naive evaluation is derived, not designed.** Replacing $R$ by its incremental version inside the cycle gives a circuit that, the paper says, "implements semi-naive evaluation", adding: "We have just proven the correctness of semi-naive evaluation as an immediate consequence of the cycle rule!" ([DBSP extended](https://mihaibudiu.github.io/work/budiu-vldb25.pdf)).
- **Incremental recursion uses nested streams.** To react to input *changes*, each outer time step carries a whole inner stream of iterations, "streams of streams". Lifting $I$ and $D$ over the outer dimension and applying the same rules gives an incremental recursive circuit. The paper claims "the incrementalized circuit never performs more iterations than the non-incremental circuit", and notes that space grows with the number of fixed-point iterations.

Nested streams are DBSP's version of differential dataflow's (epoch, iteration) pairs: two time dimensions. DBSP's own related-work section grants that differential dataflow's computational model "is more powerful than DBSP"; DBSP's aim was a simpler formalization ([DBSP extended](https://mihaibudiu.github.io/work/budiu-vldb25.pdf)). The DBSP work covers "stratified recursive Datalog programs with negation" and "nested non-monotonic recursion", and gives "a universal algorithm for incrementalizing arbitrary streaming Datalog programs" ([DBSP](https://ar5iv.labs.arxiv.org/html/2203.16684)).

### IncA and DRedL - Incremental Lattices

IncA (ASE 2016) let language engineers write analyses in a DSL that compiles to Datalog-style rules over the program's AST, stored as base relations inside the MPS language workbench. The runtime was Viatra Query, "an incremental engine for graph pattern matching" that is "essentially a variant of Datalog" ([OOPSLA 2018](https://voelter.de/data/pub/inca-oopsla2018.pdf)).

The OOPSLA 2018 extension added lattices with an algorithm called **DRedL**, a generalization of DRed:

1. **Split the change.** Insertions and *increasing replacements* (an aggregate moved up: old ⊑ new, checked at run time) are *monotonic*; other deletions are *anti-monotonic*.
2. **Anti-monotonic phase.** Transitively delete affected tuples (over-approximate, like DRed).
3. **Re-derive** deleted tuples that still have support.
4. **Monotonic phase.** Propagate insertions and increasing replacements to a fixed point.

Aggregation operators (`lub`, `glb`) are kept incrementally in AVL trees of partial aggregates, so updating one input costs $O(\log N)$. The price is four assumptions: recursion must be monotone in the chosen lattice order (no recursion through negation); alternative rules for one aggregate must give disjoint results; non-lattice columns must determine the lattice column; and lattices must have no infinite ascending chains, so widening may be needed. On four Java codebases (9 to 70 KLOC, 1,000 random edits each), points-to updates took a few milliseconds on average after 6.5 s to 64.3 s of initialization, using up to about 5 GB on BerkeleyDB ([OOPSLA 2018](https://voelter.de/data/pub/inca-oopsla2018.pdf)).

### LADDDER - Inflationary Aggregation on Timestamps

LADDDER (PLDI 2021) rebuilt IncA's solver on differential dataflow to fix two problems: DRed-style overdeletion (one deletion taking up to 22 s), and the per-rule monotonicity requirement, under which IncA's lattice points-to analysis diverged ([PLDI 2021](https://www.pl.informatik.uni-mainz.de/files/2021/04/inca-whole-program.pdf)).

- **Inflationary aggregation.** Instead of deleting an old aggregate and inserting a new one, "Laddder never retracts old aggregate results, it only ever inflates the set of aggregate results" along the iteration timeline, then exposes only the latest aggregate per group.
- **Relaxed monotonicity.** Because results only inflate, an analysis needs only "eventual" monotonicity along one well-chosen cut of the recursion, not in every rule. The abstract calls this "a non-standard aggregation semantics which allows us to loosen monotonicity requirements".
- **Per-timestamp aggregators.** Aggregands are stored per iteration in balanced trees, with totals rolled up across timestamps, and propagation stops early when a total does not change.

Evaluation: k-update points-to (k = 5), flow-sensitive interprocedural constant propagation and interval analysis on Soot's Jimple, over five Java programs from 6.5k to 105k lines, with 1,000 edits per analysis. "For all analyses, the vast majority of changes are processed in less than 100 ms", and 99% of points-to updates under 1,000 ms, with outliers near 50 s. Initialization took 57 to 172 s for points-to, and memory reached 3.7 to 8.7 GB ([PLDI 2021](https://www.pl.informatik.uni-mainz.de/files/2021/04/inca-whole-program.pdf)).

### Engines Side by Side

| Engine | Model | Recursion and deletion | Lattices | Role today (Nov 2026) |
|---|---|---|---|---|
| **Soufflé** | Datalog compiled to parallel C++ | Batch; incremental only in a research fork ([PPDP 2021](https://souffle-lang.github.io/ppdp21.html)) | Limited | The fast batch baseline for Doop and analyses |
| **datafrog** | McSherry's "lightweight Datalog engine intended to be embedded in other Rust programs" ([repo](https://github.com/rust-lang/datafrog)) | Batch | No | Runs Polonius's rule variants ([Polonius book](https://rust-lang.github.io/polonius/print.html)) |
| **Differential dataflow** | Rust library, timely dataflow, partially ordered time | Full, per-iteration counts | Via `reduce` | Under Materialize; foundation for DDlog, LADDDER, FlowLog |
| **DDlog** | Typed Datalog compiled to differential dataflow | Full | Aggregates | Repository moved to `vmware-archive`, last push July 2023 ([ecosyste.ms](https://awesome.ecosyste.ms/projects/github.com%2Fvmware-archive%2Fdifferential-datalog)) |
| **IncA / LADDDER** | Analysis DSL, Viatra then differential dataflow | DRedL, then inflationary timestamps | Yes, recursive | Research reference for incremental lattice analyses |
| **DBSP / Feldera** | Z-set stream circuits; SQL via Apache Calcite | Nested streams | Via SQL aggregates | Feldera's open-source incremental SQL engine, recursive queries included |
| **FlowLog** | Soufflé-style Datalog, relational IR, differential dataflow | Full | Boolean and algebraic specialization | Research compiler, 2025 to 2026 |

## ***Where It Is Now***
---
*As of November 2026: incremental Datalog is mature as an engine technology, and data systems sell it, but compilers and static analyzers mostly still recompute at file or function granularity. The research front is making the engines fast enough in batch mode that incrementality comes for free.*

### Static analysis in production: CodeQL chose coarse grain

- **What shipped.** GitHub made CodeQL pull-request scans incremental in stages: JavaScript, TypeScript, Java, Ruby and Python "up to 20% faster" in May 2025, after testing on more than 8,000 repositories ([changelog, May 2025](https://github.blog/changelog/2025-05-28-incremental-security-analysis-makes-codeql-up-to-20-faster-in-pull-requests)); a faster version for C#, Java, JavaScript/TypeScript, Python and Ruby in March 2026; and C/C++, Go and the CodeQL CLI (from 2.25.5) on 10 June 2026 ([changelog, June 2026](https://github.blog/changelog/2026-06-10-incremental-analysis-for-go-c-c-and-codeql-cli)).
- **Measured gains.** Across more than 100,000 repositories in March 2026, scans that took over seven minutes non-incrementally got 70% faster for JavaScript/TypeScript and Python, 63% for Ruby, 51% for Java and 8% for C# ([changelog, March 2026](https://github.blog/changelog/2026-03-24-faster-incremental-analysis-with-codeql-in-pull-requests/)). In June, the same bucket gained 46% for C/C++ and 25% for Go.
- **How.** "Overlay analysis" builds a base database on the default branch, "a full database with cached intermediate results", and a pull request adds a lightweight overlay that "only processes the changed files", detected by comparing Git object IDs. Separately, diff-informed analysis "reports only alerts in lines you added or changed". Overlay needs `build-mode: none`; traced builds are not supported ([GitHub docs](https://docs.github.com/en/code-security/how-tos/find-and-fix-code-vulnerabilities/scan-from-the-command-line/incremental-analysis)).
- **Why not fine-grained.** GitHub Next's 2022 prototype (Tamás Szabó, the IncA author, with Max Schaefer) ran CodeQL analyses on an incremental Viatra engine. Updates averaged seconds, but initialization could take an hour and tens of GB for small projects; the page calls memory "a significant concern", the prototype is archived, and GitHub had "no concrete timeline" for an incremental production evaluator ([GitHub Next](https://githubnext.com/projects/incremental-codeql/)). The production answer reuses the extracted database and cached results, which avoids the memory cost of tracking every derivation.

### Research engines

- **FlowLog** (UW-Madison and Microsoft Gray Systems Lab) compiles Soufflé-style Datalog through a relational IR onto differential dataflow. Its July 2026 tool paper reports it fastest on all 24 benchmarks studied at 32 threads, with median speedups on Doop of 3.9× over Soufflé and 22× over DDlog, and on Polonius inputs 5.9× and 13×, while using about 2× Soufflé's memory on Doop. Retracting one `LoadInstanceField` fact on the tomcat input takes "about 7 ms, versus 2.23 s for full recomputation (320× faster)" ([FlowLog demo](https://arxiv.org/pdf/2607.23971)). The 2025 paper names DDlog's main problem: "the primary bottleneck of DDlog is memory usage" ([FlowLog, 2025](https://arxiv.org/html/2511.00865v1)). [[Dataflow Analysis#Research Directions|Dataflow Analysis]] has FlowLog's batch comparison against Soufflé.
- **The engines are maintained.** differential-dataflow 0.23.0 was built on docs.rs on 13 April 2026 ([docs.rs](https://docs.rs/crate/differential-dataflow/latest/builds/3136044)).

### Data systems carry the technology

- **Feldera** builds on DBSP and evaluates "arbitrary SQL programs incrementally", listing recursive queries among its features under an MIT license; its GitHub releases list v0.365.0 on 13 October (seen November 2026) ([repo](https://github.com/feldera/feldera)). The extended DBSP paper describes its SQL compiler, whose "parser, validator, and the plan generator, are based on the Apache Calcite" project ([DBSP extended](https://mihaibudiu.github.io/work/budiu-vldb25.pdf)). Feldera's own site says Auth0 "keeps 7B+ permission checks fresh" with it, using "complex recursive SQL" over "a massive, constantly changing object graph" ([Feldera](https://www.feldera.com/overview)), an authorization problem shaped like reachability.
- **Materialize**, built on differential dataflow, added `WITH MUTUALLY RECURSIVE`, whose bindings start empty and repeat "until no changes remain" ([McSherry, Jan 2023](https://materialize.com/blog/recursion-in-materialize/)); recursive CTEs became stable on 23 December 2024 ([changelog](https://materialize.com/changelog/2024-12-23-recursive-ctes/)).

The [[Stream Processing]] note covers these systems from the streaming side; the planned [[Materialized Views and Derived Data|Incremental View Maintenance]] note will cover their database side.

## ***Trade-offs & Open Problems***
---
*Incrementality buys update latency with memory, initialization time and engine complexity. Whether that trade pays depends on edit size, analysis shape and how long the analyzer stays resident.*

| Trade-off | Evidence | What it means |
|---|---|---|
| **Memory for speed** | IncA up to ~5 GB, LADDDER 3.7 to 8.7 GB for points-to, GitHub Next tens of GB, DDlog "often orders of magnitude higher" memory than alternatives ([FlowLog](https://arxiv.org/html/2511.00865v1)) | Every derivation's support, per iteration, has to live somewhere. Fine for a resident IDE server on one project; hard for CI fleets |
| **Slower first run** | LADDDER initialization 62.8 s versus 35.2 s for DRedL on MiniJava; 57 to 172 s for points-to | Incrementality pays only if the analyzer stays alive across many edits |
| **Large edits** | "recomputation can be cheaper than incrementalization for large updates" ([PPDP 2021](https://souffle-lang.github.io/ppdp21.html)) | Practical engines need a switch between update and rebuild |
| **Tail latency** | LADDDER points-to outliers near 50 s | A deletion near the root of the call graph is legitimately a large change |
| **Lattice restrictions** | DRedL's four assumptions; widening needed for infinite-height lattices | Widening depends on iteration history, which interacts badly with replaying only some iterations |
| **Fine vs coarse grain** | CodeQL's overlay versus GitHub Next's per-derivation prototype | File-level reuse is cheap and robust; fact-level reuse is fast but costly to keep |

Open problems:

- **Stable fact identities across edits.** An incremental solver sees a diff of input facts. If the extractor renumbers every node ID after an edit, a one-line change looks like a rewrite of the whole program. This is the same stable-identity problem [[Incremental Computation]] describes for rustc's `DefPathHash`, now at the extractor boundary.
- **Memory-lean incremental state.** FlowLog's IR rewrites and shared arrangements cut memory, but no engine yet keeps a Doop-scale analysis resident at a cost comparable to batch Soufflé.
- **Context sensitivity.** Deep context-sensitive analyses produce enormous relations; bounding them (see the OOPSLA 2025 bounded-Datalog work in [[Dataflow Analysis#Research Directions|Dataflow Analysis]]) makes results less deterministic, which complicates exact incremental maintenance.
- **Higher-order and dynamic languages.** [[Control-Flow Analysis for Higher-Order Programs]] shows CFA in Datalog scaling poorly in batch; incremental versions inherit that before they gain anything.
- **Testing incremental analyzers.** The correctness condition is the same as for any incremental system, from-scratch consistency. Differential testing of incremental against batch runs, as in [[Compiler Testing and Fuzzing]], is the obvious check, but published analyzers mostly report speed, not such testing.

## ***Resources***
---
*Primary papers first, then systems and the 2025 to 2026 status sources.*

**Foundations of maintenance**
- [Maintaining Views Incrementally](https://researchr.org/publication/GuptaMS93): Gupta, Mumick, Subrahmanian, SIGMOD 1993. Counting and DRed.
- [Optimised Maintenance of Datalog Materialisations](https://arxiv.org/pdf/1711.03987): Hu, Motik, Horrocks, AAAI 2018. Compares DRed, counting and Backward/Forward, with hybrids.

**Differential dataflow and DBSP**
- [Differential dataflow](https://www.microsoft.com/en-us/research/publication/differential-dataflow/): McSherry, Murray, Isaacs, Isard, CIDR 2013. [Adrian Colyer's summary](https://blog.acolyer.org/?p=979) explains the partially ordered versions well.
- [Incremental, Iterative Data Processing with Timely Dataflow](https://sing.stanford.edu/curis-fellowships/rh/naiad.pdf): Murray et al., CACM, October 2016.
- [Shared Arrangements](https://arxiv.com/abs/1812.02639): McSherry, Lattuada, Schwarzkopf, Roscoe.
- [DBSP: Automatic Incremental View Maintenance for Rich Query Languages](https://ar5iv.labs.arxiv.org/html/2203.16684): VLDB 2023, and the [extended version](https://mihaibudiu.github.io/work/budiu-vldb25.pdf) with recursion, nested streams and the Calcite-based compiler.
- [Differential Datalog](https://mihaibudiu.github.io/work/ddlog.pdf): Ryzhyk and Budiu, 2019.

**Incremental program analysis**
- [IncA: A DSL for the Definition of Incremental Program Analyses](https://researchr.org/publication/SzaboEV16): Szabó, Erdweg, Voelter, ASE 2016.
- [Incrementalizing Lattice-Based Program Analyses in Datalog](https://voelter.de/data/pub/inca-oopsla2018.pdf): Szabó, Bergmann, Erdweg, Voelter, OOPSLA 2018. DRedL.
- [Incremental Whole-Program Analysis in Datalog with Lattices](https://www.pl.informatik.uni-mainz.de/files/2021/04/inca-whole-program.pdf): Szabó, Erdweg, Bergmann, PLDI 2021. LADDDER.
- [Towards Elastic Incrementalization for Datalog](https://souffle-lang.github.io/ppdp21.html): Zhao, Subotić, Raghothaman, Scholz, PPDP 2021.
- [FlowLog: Efficient and Extensible Datalog via Incrementality](https://arxiv.org/html/2511.00865v1) (2025) and [FlowLog: Re-thinking Datalog for Fast and Extensible Static Analysis](https://arxiv.org/pdf/2607.23971) (2026 tool paper).

**Systems and status, 2024 to 2026**
- [GitHub Next: Incremental CodeQL](https://githubnext.com/projects/incremental-codeql/): the archived fine-grained prototype.
- CodeQL incremental analysis changelogs: [May 2025](https://github.blog/changelog/2025-05-28-incremental-security-analysis-makes-codeql-up-to-20-faster-in-pull-requests), [March 2026](https://github.blog/changelog/2026-03-24-faster-incremental-analysis-with-codeql-in-pull-requests/), [June 2026](https://github.blog/changelog/2026-06-10-incremental-analysis-for-go-c-c-and-codeql-cli); and the [overlay analysis docs](https://docs.github.com/en/code-security/how-tos/find-and-fix-code-vulnerabilities/scan-from-the-command-line/incremental-analysis).
- [Feldera](https://github.com/feldera/feldera) and [Recursion in Materialize](https://materialize.com/blog/recursion-in-materialize/).
- [datafrog](https://github.com/rust-lang/datafrog) and the [Polonius book](https://rust-lang.github.io/polonius/print.html).

## ***Related Notes***
---
*Where the pieces of this note come from and where they are used.*

- [[Incremental Computation]] — Query-based incrementality in compilers, and DBSP's non-recursive core.
- [[Dataflow Analysis]] — Fixed points, semi-naive evaluation, analyses written in Datalog, and FlowLog's batch numbers.
- [[Pointer and Alias Analysis]] — Doop and Soufflé, the analyses incremental solvers most often target.
- [[Datalog-Based Program Analysis]] — Planned: writing analyses as Datalog rules, Soufflé, Slog and CodeQL.
- [[Abstract Interpretation]] — Lattices, joins and widening, the theory behind IncA's lattice extension.
- [[Control-Flow Analysis for Higher-Order Programs]] — CFA in Datalog and why it scales poorly.
- [[Flow-Sensitive Borrow Checking]] — Polonius, Rust's Datalog-formulated borrow checker.
- [[Language Servers and IDE Tooling]] — The interactive setting that motivates millisecond analysis updates.
- [[Persistent Compiler Caches]] — Keeping incremental state across process restarts, the step after in-memory incremental analysis.
- [[E-Graphs and Equality Saturation]] — egglog, which recasts e-graphs as a Datalog database.
- [[Stream Processing]] — Streams, tables and DBSP from the streaming-systems side.
- [[Materialized Views and Derived Data|Incremental View Maintenance]] — Planned in Distributed Systems: DBSP, differential dataflow and streaming databases.
- [[Compiler Testing and Fuzzing]] — Differential testing, the natural check for incremental-versus-batch consistency.
- [[Taint Analysis]] — The security analysis CodeQL's incremental pull-request scans keep current.
