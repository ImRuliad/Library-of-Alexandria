---
tags:
  - compilers
  - foundations
  - verification
  - model-checking
  - partial-order-reduction
  - concurrency
  - stateless-model-checking
  - petri-nets
status: complete
sources:
  - https://link.springer.com/doi/10.1007/3-540-53863-1_36
  - https://link.springer.com/doi/10.1007/BF00709154
  - https://link.springer.com/content/pdf/10.1007/3-540-55179-4_32.pdf
  - https://link.springer.com/content/pdf/10.1007/3-540-56922-7_34.pdf
  - https://link.springer.com/content/pdf/10.1007/3-540-56922-7_36.pdf
  - https://link.springer.com/book/10.1007/3-540-60761-7
  - https://rd.springer.com/content/pdf/10.1007/978-0-387-34878-0_13.pdf
  - https://spinroot.com/spin/Man/Pan.html
  - https://escholarship.org/content/qt47c9f29c/qt47c9f29c.pdf
  - https://user.it.uu.se/~parosha/publications/papers/popl2014.pdf
  - https://arxiv.org/abs/1507.00980
  - https://arxiv.org/abs/1504.02587
  - https://arxiv.org/pdf/1912.09875v4
  - https://plv.mpi-sws.org/wmc/popl2022-trust-full.pdf
  - https://plv.mpi-sws.org/genmc/
  - https://arxiv.org/abs/2405.11128
  - https://github.com/nidhugg/nidhugg
  - https://github.com/tokio-rs/loom
  - https://arxiv.org/html/2411.16921v1
  - https://arxiv.org/pdf/2512.23996
  - https://arxiv.org/pdf/2611.18069
  - https://www.cs.upc.edu/~albert/papers/cav18.pdf
  - https://vbn.aau.dk/ws/files/307431685/Stubborn_Versus_Structural_Reductions_for_Petri_Nets.pdf
  - https://en.wikipedia.org/wiki/Partial_order_reduction
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Independence and Commuting Steps|Independence and Commuting Steps]]
    - [[#Mazurkiewicz Traces|Mazurkiewicz Traces]]
    - [[#Persistent, Stubborn and Ample Sets|Persistent, Stubborn and Ample Sets]]
    - [[#Sleep Sets|Sleep Sets]]
    - [[#The Ignoring Problem and the Cycle Proviso|The Ignoring Problem and the Cycle Proviso]]
    - [[#Visibility and Stutter-Insensitive Properties|Visibility and Stutter-Insensitive Properties]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Static POR in an Explicit-State Search|Static POR in an Explicit-State Search]]
    - [[#Computing a Stubborn Set in a Petri Net|Computing a Stubborn Set in a Petri Net]]
    - [[#Dynamic POR: Find Races at Run Time|Dynamic POR: Find Races at Run Time]]
    - [[#Worked Example: Three Threads, Two Traces|Worked Example: Three Threads, Two Traces]]
    - [[#Source Sets, Wakeup Trees and Optimality|Source Sets, Wakeup Trees and Optimality]]
    - [[#TruSt: Optimal and Linear Memory|TruSt: Optimal and Linear Memory]]
    - [[#Coarser Equivalences: Reads-From and Beyond|Coarser Equivalences: Reads-From and Beyond]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Concurrent programs have astronomically many interleavings, but most differ only in the order of steps that do not affect each other. Partial order reduction (POR) explores one representative per class of equivalent interleavings and still gives the right answer for the property being checked.*

- Two steps are **independent** when running them in either order gives the same state and neither disables the other. Interleavings that differ only by swapping adjacent independent steps form one **Mazurkiewicz trace**, and a property like "no deadlock" or "no assertion failure" has the same answer on every interleaving of a trace.
- **Static POR** (1989 to 1996) picks, at each state, a small subset of enabled steps to explore: Valmari's **stubborn sets**, Godefroid's **persistent sets** and Peled's **ample sets**. **Sleep sets** remember which steps were already tried. A **cycle proviso** stops the search from ignoring a step forever.
- **SPIN** applies a static reduction by default (its sample output from Spin 3.0, 1997, already shows it); compiling with `-DNOREDUCE` turns it off ([Pan options](https://spinroot.com/spin/Man/Pan.html)). Petri net tools like Tapaal combine stubborn sets with [[Petri Net Structural Reductions and Invariants|structural reductions]].
- **Dynamic POR** ([Flanagan and Godefroid, POPL 2005](https://escholarship.org/content/qt47c9f29c/qt47c9f29c.pdf)) runs real executions, watches which steps actually conflict, and adds backtracking points only for those races. It powers **stateless model checkers** for C, C++, Java and Erlang.
- **Optimal DPOR** ([Abdulla et al., POPL 2014](https://user.it.uu.se/~parosha/publications/papers/popl2014.pdf)) explores exactly one interleaving per trace. **TruSt** ([POPL 2022](https://plv.mpi-sws.org/wmc/popl2022-trust-full.pdf)) does it with linear memory and under weak memory models; it drives GenMC.
- In 2026 the frontier is counting and choosing: counting traces is #P-complete, but unbiased estimators now predict how big a DPOR run will be ([PLDI 2026](https://arxiv.org/pdf/2512.23996)), and estimators choose between a Mazurkiewicz checker and a coarser reads-from checker ([arXiv 2611.18069](https://arxiv.org/pdf/2611.18069)).

---

## ***The Problem***

---

*Every scheduling choice multiplies the number of executions. Most of those executions are the same computation written in a different order, and checking them all is wasted work.*

Take $n$ threads that each run $k$ steps with no synchronization. The number of interleavings is the multinomial coefficient

$$\frac{(nk)!}{(k!)^n}.$$

*In plain English: line up all $nk$ steps in any order, but each thread's own steps must stay in program order.* Two threads of ten steps give $20!/(10!)^2 = 184{,}756$ interleavings. If no step of one thread touches what the other uses, all 184,756 end in the same state: they form **one** equivalence class.

Explicit-state checkers like SPIN and TLC (see [[Formal Methods in Practice]]) store every reached state, so redundant interleavings cost both time and memory. [[Symbolic Model Checking]] and [[Saturation and Decision Diagrams for State Spaces|saturation]] compress the state set instead. POR attacks the problem from a third side: never generate the redundant interleavings in the first place.

The idea is familiar from compilers. [[Instruction Scheduling]] reorders instructions freely as long as no dependence (read-after-write, write-after-read, write-after-write) is violated; dependence analysis tells it which pairs commute. POR uses the same kind of dependence relation in reverse: instead of asking "which orders may I pick?", it asks "which orders do I *not* need to check, because they commute into one I already checked?" Happens-before tracking, the core of a dynamic race detector like ThreadSanitizer (see [[Sanitizers]]), is also the core of dynamic POR.

The difficulty is soundness. Pruning a step can hide a bug if the pruned order leads somewhere new, if the property can see the order, or if the search loops and keeps postponing the pruned step. Each of the conditions below closes one of those holes.

---

## ***Foundations***

---

*Six ideas carry the field: independence, traces, reduced sets of steps to explore, sleep sets, the cycle proviso and visibility. Every algorithm below is a different way of computing or combining them.*

### Independence and Commuting Steps

Two transitions $a$ and $b$ are **independent** if, in every state $s$ where both are enabled:

1. firing $a$ does not disable $b$, and firing $b$ does not disable $a$, and
2. firing them in either order reaches the same state: $s \xrightarrow{ab} s'$ and $s \xrightarrow{ba} s'$.

*In plain English: neither step can stop the other, and the order they run in does not matter.* Anything not independent is **dependent**. For shared-memory programs, the usual approximation is that two steps are dependent if they are in the same thread, or if they access the same variable and at least one writes it ([Flanagan and Godefroid](https://escholarship.org/content/qt47c9f29c/qt47c9f29c.pdf)). Locks, message queues and Petri net places each get their own rules.

Finer dependence gives more reduction. Godefroid and Pirottin showed in 1993 that refining operations on shared objects and allowing **conditional** (state-dependent) independence cut a protocol's stored states from 56,626 to 9,920, against 251,409 with no reduction ([CAV 1993](https://link.springer.com/content/pdf/10.1007/3-540-56922-7_36.pdf)). Constrained DPOR (Albert et al., CAV 2018) goes further and synthesizes independence constraints with an SMT solver: two atomic blocks "commute only when certain independence constraints (ICs) are satisfied" ([paper](https://www.cs.upc.edu/~albert/papers/cav18.pdf)).

### Mazurkiewicz Traces

Call two interleavings equivalent if one can be turned into the other by repeatedly swapping adjacent independent steps. The equivalence classes are **Mazurkiewicz traces**. A trace can also be drawn as a partial order on events (the **happens-before** order): $e_1 \to e_2$ when $e_1$ comes first and they are dependent, closed under transitivity ([Abdulla et al.](https://user.it.uu.se/~parosha/publications/papers/popl2014.pdf)). Every linearization of that partial order is one interleaving of the trace, which is where "partial order" reduction gets its name.

Any property that depends only on the final states and on which events happened, such as deadlock, a failed assertion or a data race, has the same answer on every interleaving of a trace. So checking one per trace is enough.

### Persistent, Stubborn and Ample Sets

Static POR changes one line of a depth-first search: instead of exploring every enabled transition at state $s$, explore a subset $r(s)$. Three schools defined the subset almost at once.

| Name | Origin | The key requirement on $r(s)$ |
| --- | --- | --- |
| **Stubborn set** | Valmari, ICATPN 1989 ([LNCS 483](https://link.springer.com/doi/10.1007/3-540-53863-1_36)) | Stubborn steps commute with any sequence of non-stubborn steps, and at least one stubborn step stays enabled whatever the others do. Defined over all transitions, enabled or not. |
| **Persistent set** | Godefroid, early 1990s ([CAV 1993](https://link.springer.com/content/pdf/10.1007/3-540-56922-7_36.pdf); [thesis, LNCS 1032](https://link.springer.com/book/10.1007/3-540-60761-7)) | From $s$, no sequence of steps outside the set can execute a step that is dependent on a step inside it. Defined over enabled transitions. |
| **Ample set** | Peled, CAV 1993 ([paper](https://link.springer.com/content/pdf/10.1007/3-540-56922-7_34.pdf)) | A dependent step outside the set "cannot become enabled unless at least one operation from" the set is executed, plus visibility and cycle conditions for temporal logic. |

The three are close relatives. The persistent and ample conditions are what a dependence argument needs; stubborn sets add the "commute with any non-stubborn sequence" phrasing that Valmari's school still uses (the Aalborg group's condition W says "a stubborn action commutes with any sequence of nonstubborn actions", [arXiv 1912.09875](https://arxiv.org/pdf/1912.09875v4)). Because stubborn sets may contain disabled transitions, they are easy to compute by closure on a Petri net, which is why Petri net tools use them.

The textbook form of the ample-set conditions is usually written C0 to C3 ([overview](https://en.wikipedia.org/wiki/Partial_order_reduction)):

| Condition | Plain English | Preserves |
| --- | --- | --- |
| C0 | $r(s)$ is empty only if nothing is enabled. | deadlocks |
| C1 | Along any path from $s$, no step dependent on $r(s)$ runs before some step of $r(s)$ runs. | deadlocks, with C0 |
| C2 | If $r(s)$ is not all of the enabled steps, every step in it is invisible to the property. | stutter-insensitive LTL |
| C3 | No cycle in the reduced graph may keep postponing a step that is enabled on it. | LTL, by fixing the ignoring problem |

### Sleep Sets

Persistent sets alone still explore some redundant paths: after exploring $a$ then $b$ from $s$, exploring $b$ first will reach $b\,a$ again. A **sleep set** fixes this by remembering, at each state, the enabled transitions that "will not be executed from s" because an equivalent path was already covered ([Godefroid and Wolper, CAV 1991](https://link.springer.com/content/pdf/10.1007/3-540-55179-4_32.pdf)). A transition leaves the sleep set as soon as a step dependent on it runs.

Sleep sets alone "can only reduce the number of explored transitions, not the number of explored states"; combined with persistent sets they reduce states too ([Flanagan and Godefroid](https://escholarship.org/content/qt47c9f29c/qt47c9f29c.pdf)). On a round-robin access protocol, the 1991 deadlock checker visited 35 states for seven participants where the full search visited 2,016, and the reduced counts grew linearly ([CAV 1991](https://link.springer.com/content/pdf/10.1007/3-540-55179-4_32.pdf)).

### The Ignoring Problem and the Cycle Proviso

If the reduced search runs around a cycle of steps from one process, a step from another process that is enabled the whole time may never be chosen. The reduced graph then *ignores* it, and a property that depends on it can be answered wrongly. Valmari pointed out the need for a fix; SPIN uses Peled's stronger version ([Holzmann and Peled, 1995](https://rd.springer.com/content/pdf/10.1007/978-0-387-34878-0_13.pdf)).

In a depth-first search the usual fix is cheap: a reduced set is accepted only if none of its successors is on the DFS stack (closes a cycle). Otherwise the state is fully expanded. SPIN's reduction "fails unless all transitions explored for the current process have produced successor states" off the stack ([Holzmann and Peled](https://rd.springer.com/content/pdf/10.1007/978-0-387-34878-0_13.pdf)). Valmari later argued for making models "AG EF terminating" (a terminal state reachable from every state), because then the basic strong stubborn set method preserves safety and some progress properties "without any additional condition for solving the ignoring problem" ([arXiv 1504.02587](https://arxiv.org/abs/1504.02587)).

### Visibility and Stutter-Insensitive Properties

A property that observes a variable can tell apart orders that write it differently, so steps that change an observed variable are **visible** and must not be reordered freely. And a property using LTL's "next" operator can count steps, which reordering changes. So POR for temporal logic is limited to **stutter-insensitive** properties, typically LTL without next. Valmari's 1992 LTL-preserving stubborn sets need the formula known in advance, no next operator and a finite reduced space ([FMSD 1992](https://link.springer.com/doi/10.1007/BF00709154)); Peled's ample sets preserve next-free LTL ([CAV 1993](https://link.springer.com/content/pdf/10.1007/3-540-56922-7_34.pdf)). See [[LTL Model Checking and Büchi Automata]] for the automata side.

---

## ***How We Got Here***

---

*POR began as a Petri net technique, became standard in protocol checkers in the 1990s, and was reinvented for real programs in 2005. The last decade has been about optimality, memory and weak memory models.*

```mermaid
timeline
    title Partial order reduction
    1989 : Valmari, stubborn sets (ICATPN, LNCS 483 in 1991)
    1991 : Godefroid and Wolper, sleep sets for deadlock checking
    1992 : Valmari, LTL-preserving stubborn sets (FMSD)
    1993 : Peled, ample sets (CAV) : Godefroid and Pirottin, refined and conditional dependencies
    1995 : Holzmann and Peled, static reduction in SPIN
    1996 : Godefroid thesis, LNCS 1032
    2005 : Flanagan and Godefroid, dynamic POR (POPL)
    2014 : Abdulla et al., source sets and optimal DPOR (POPL)
    2015 : Rodriguez et al., unfolding-based POR
    2022 : Kokologiannakis et al., TruSt (POPL), GenMC
    2024 : POP in Nidhugg : SPORE, symmetry plus POR (PLDI)
    2026 : Trace counting estimators (PLDI) : choosing coarser DPOR (arXiv)
```

- **Petri nets and protocols (1989 to 1996).** Valmari's stubborn sets preserved "all terminal states and the existence of nontermination", with extensions for invariant violations and livelocks, for elementary, place/transition and coloured nets ([LNCS 483](https://link.springer.com/doi/10.1007/3-540-53863-1_36)). Godefroid and Wolper adapted the idea to deadlock detection with sleep sets ([CAV 1991](https://link.springer.com/content/pdf/10.1007/3-540-55179-4_32.pdf)), and Peled's ample sets targeted next-free LTL ([CAV 1993](https://link.springer.com/content/pdf/10.1007/3-540-56922-7_34.pdf)). Godefroid's thesis collected the persistent-set view ([LNCS 1032](https://link.springer.com/book/10.1007/3-540-60761-7)).
- **SPIN (1995).** Holzmann and Peled computed independence *before* the search, from Promela facts like exclusive access to a channel, so "the ordering step itself introduces virtually no runtime overhead". On their benchmarks, a leader-election model fell from 45,885 states to 79 and a two-phase-commit model from 3,918,286 to 391,534; a sleep-set dynamic variant was slower ([FDT VII](https://rd.springer.com/content/pdf/10.1007/978-0-387-34878-0_13.pdf)).
- **Dynamic POR (2005).** Static independence must assume the worst about pointers and array indices. Flanagan and Godefroid instead run an arbitrary interleaving, track "their interactions" at run time, and add backtracking points only where steps really conflicted; on their Indexer benchmark the reduced space was "a single path" up to 11 threads, while static POR "quickly suffers from state explosion" ([POPL 2005](https://escholarship.org/content/qt47c9f29c/qt47c9f29c.pdf)).
- **Optimality (2014).** Abdulla, Aronis, Jonsson and Sagonas replaced persistent sets with **source sets** and added **wakeup trees**, giving the first DPOR that "always explores exactly one interleaving per Mazurkiewicz trace" ([POPL 2014](https://user.it.uu.se/~parosha/publications/papers/popl2014.pdf)), implemented in the Erlang checker Concuerror.
- **Memory and weak memory (2022 onward).** TruSt showed optimality is possible with linear memory and for weak memory models like TSO, PSO and RC11 ([POPL 2022](https://plv.mpi-sws.org/wmc/popl2022-trust-full.pdf)). POP brought polynomial-space optimal DPOR to Nidhugg ([arXiv 2405.11128](https://arxiv.org/abs/2405.11128)).

---

## ***How It Works***

---

*Static POR picks a reduced set from the program text before or during an explicit-state search. Dynamic POR learns the dependencies from executions and fixes up its choices afterwards. Both end up exploring roughly one interleaving per trace.*

### Static POR in an Explicit-State Search

The reduction lives entirely in the expansion step of a DFS:

```text
dfs(s):
  mark s visited; push s on stack
  R := reduced_set(s)                 # ample / persistent / stubborn set
  if some t in R leads to a state on the stack:
      R := enabled(s)                 # cycle proviso: fully expand
  for t in R:
      s' := fire(t, s)
      if s' not visited: dfs(s')
  pop s
```

`reduced_set` tries candidates in a cheap order. SPIN's version prescans processes for one whose next statements are all "safe" (touching only local variables, or a channel it has exclusive send or receive access to) and tries that process alone first ([Holzmann and Peled](https://rd.springer.com/content/pdf/10.1007/978-0-387-34878-0_13.pdf)). If the candidate fails a condition, it falls back to the next process and in the worst case to every enabled transition. On a model where nothing is independent, the reduced search costs about the same as the full one: 100,001 states either way in their worst-case test.

SPIN still prints `+ Partial Order Reduction` when the default reduction is on; `-DNOREDUCE` disables it, and `-DCTL` restricts it to reductions "consistent with branching time logics like CTL" ([Pan options](https://spinroot.com/spin/Man/Pan.html)).

### Computing a Stubborn Set in a Petri Net

On a place/transition net, a stubborn set at marking $M$ can be built by closure. This is the classic construction behind Valmari's method for nets ([LNCS 483](https://link.springer.com/doi/10.1007/3-540-53863-1_36)) and the stubborn-set engines in tools like Tapaal ([Bønneland et al.](https://vbn.aau.dk/ws/files/307431685/Stubborn_Versus_Structural_Reductions_for_Petri_Nets.pdf)):

1. Start with one enabled transition $t$.
2. For each **enabled** $t$ in the set, add every transition that takes tokens from one of $t$'s input places. Those are the only transitions that can disable $t$ or be disabled by it.
3. For each **disabled** $t$ in the set, pick one input place $p$ that has too few tokens and add every transition that puts tokens into $p$. Until one of those fires, $t$ stays disabled, so nothing outside the set can make $t$ relevant.
4. Repeat until nothing new is added. Explore only the enabled members.

*In plain English: keep pulling in whatever could interfere with what is already in the set. Disabled transitions let the closure stop early, because only a few transitions can ever wake them.*

Tapaal runs this alongside its [[Petri Net Structural Reductions and Invariants|structural reduction rules]]. On the Model Checking Contest 2017's 14,454 queries, stubborn sets alone answered 10,654 against 8,885 with no reduction, and stubborn plus structural answered 11,512 ([Bønneland et al., JLAMP 2019](https://vbn.aau.dk/ws/files/307431685/Stubborn_Versus_Structural_Reductions_for_Petri_Nets.pdf)).

### Dynamic POR: Find Races at Run Time

Real programs have pointers, so a checker cannot know statically which steps will touch the same address. Stateless model checkers (VeriSoft, CHESS, Concuerror, Nidhugg, GenMC) instead *run* the program under a controlled scheduler, one complete execution at a time, without storing states. DPOR decides where to backtrack:

1. Run any complete execution $E$ and record each step's accessed objects.
2. For each step $e$ in $E$, find the last earlier step $e'$ that is dependent with it and **not** already ordered before it by happens-before through other steps. That pair is a **race**: their order could have been reversed.
3. At the state just before $e'$, add a step to the **backtrack set** that can lead to $e$ running first. Flanagan and Godefroid add "any single one of the processes in E" that can start such a path, or all enabled processes if none can ([POPL 2005](https://escholarship.org/content/qt47c9f29c/qt47c9f29c.pdf)).
4. Backtrack depth-first, running new executions from the recorded states, until every backtrack set is exhausted.

Happens-before is kept with vector clocks: "if i ≤ j and Si is dependent with Sj then i →S j", closed transitively ([POPL 2005](https://escholarship.org/content/qt47c9f29c/qt47c9f29c.pdf)). The 2005 algorithm assumes acyclic state spaces, which "is common for software because executions usually terminate"; for cycles, "the depth of the search has to be bounded somehow".

### Worked Example: Three Threads, Two Traces

```c
int x = 0, y = 0;
// Thread A        // Thread B        // Thread C
x = 1;             y = 1;             int r = x;
```

There are $3! = 6$ interleavings. B touches only `y`, so it is independent of both other steps. A writes `x` and C reads it, so they are dependent. The traces are **{A before C}** and **{C before A}**: two classes, with `r == 1` and `r == 0`.

| Run | Executed order | Races found | Action |
| --- | --- | --- | --- |
| 1 | A, B, C | A (write `x`) and C (read `x`) are dependent and not ordered by anything else | add C to the backtrack set at the initial state; A goes to the sleep set there |
| 2 | C, A, B | C before A; B races with nothing | nothing left to do |

DPOR stops after 2 executions, one per trace. A naive scheduler explores all 6, and a scheduler that ignores B entirely could still try "B first" orders that change nothing.

### Source Sets, Wakeup Trees and Optimality

Persistent-set DPOR is sound but adds more backtrack points than needed, and "persistent sets are not powerful enough to completely prevent sleep-set blocked exploration" (runs that start, then find every enabled step asleep) ([POPL 2014](https://user.it.uu.se/~parosha/publications/papers/popl2014.pdf)).

- A **source set** at $s$ only needs to contain, for every execution from $s$, some process that can be first in an equivalent execution. "Every persistent set is a source set, but not conversely", and source sets are "provably minimal".
- **Source-DPOR** adds a process to the backtrack set only if no process that could start the reversed race is already there.
- **Optimal-DPOR** replaces backtrack sets with **wakeup trees**: short execution fragments that say exactly how to start each new exploration so it is never sleep-set blocked.

The effect on Concuerror's benchmarks ([POPL 2014, Tables 1 and 2](https://user.it.uu.se/~parosha/publications/papers/popl2014.pdf)):

| Benchmark | Classic DPOR traces | Source-DPOR | Optimal-DPOR | Time (classic / optimal) |
| --- | --- | --- | --- | --- |
| filesystem(19) | 4,096 | 64 | 64 | 8m33s / 19.57s |
| indexer(15) | 341,832 | 4,096 | 4,096 | 56m20s / 52.35s |
| lastzero(15) | 9,378,091 | 302,587 | 147,456 | 1539m11s / 30m13s |

Source-DPOR is usually already optimal; `lastzero` shows where wakeup trees matter. Wakeup trees cost "never more than 10%" in their experiments, but storing execution sequences can use exponential memory.

### TruSt: Optimal and Linear Memory

TruSt (Kokologiannakis, Marmanis, Gladstein, Vafeiadis, POPL 2022) works on **execution graphs** rather than interleavings. It adds events one at a time and, when a new write could have been read by an earlier read, *revisits* that read by cutting the graph back, instead of recording backtrack sequences. Earlier algorithms were "either exploration-optimal ... but may use exponential memory in the size of the program, or maintain polynomial memory consumption but potentially explore exponentially many redundant interleavings"; TruSt explores "exactly one interleaving per equivalence class with linear memory consumption" ([paper](https://plv.mpi-sws.org/wmc/popl2022-trust-full.pdf)).

Two more properties made it the engine of GenMC:

- It is parametric in the memory model and applies to TSO, PSO and RC11, the models in [[Concurrency Memory Models]].
- It is "embarrassingly parallelizable", because different exploration options share no state.

In its evaluation, "Nidhugg/optimal also consumes an exponential amount of memory" and runs out on `lastzero(20)`. POP (Abdulla et al., 2024) answers on Nidhugg's side with polynomial-space optimal DPOR under sequential consistency, using parsimonious and eager race reversal and a space-efficient replacement for sleep sets ([arXiv 2405.11128](https://arxiv.org/abs/2405.11128)).

### Coarser Equivalences: Reads-From and Beyond

Mazurkiewicz equivalence still separates executions that differ only in the order of two writes nobody reads in between. **Reads-from** equivalence "groups executions with the same events and read sources", and value-based variants go further ([arXiv 2611.18069](https://arxiv.org/pdf/2611.18069)). Coarser classes can mean exponentially fewer explorations, but each class can cost more to generate (checking that a reads-from choice is consistent is itself hard), "so the net speedup is not guaranteed". TruSt supports both the coherence-based and reads-from partitions ([POPL 2022](https://plv.mpi-sws.org/wmc/popl2022-trust-full.pdf)); Nidhugg has a reads-from mode for sequential consistency.

A different route is to give up on interleavings altogether: **unfolding-based POR** builds a net unfolding of the program and explores "at most one execution per Mazurkiewicz trace", sometimes exponentially fewer executions, and handles non-terminating executions with state caching ([Rodríguez et al.](https://arxiv.org/abs/1507.00980)).

---

## ***Where It Is Now***

---

*As of December 2026, optimal DPOR is the standard engine for checking concurrent C, C++ and Java code under weak memory, static stubborn sets remain standard in Petri net and protocol checkers, and research has turned to predicting and choosing reductions rather than inventing new ones.*

- **GenMC** checks concurrent C/C++ under RC11, IMM and the Linux kernel memory model with a TruSt-based algorithm that is "sound, complete, and optimal", plus lock- and barrier-aware POR, symmetry reduction and automatic spinloop bounding ([GenMC](https://plv.mpi-sws.org/genmc/)). Recent work listed there: TACAS 2024 (usability and performance), SPORE (symmetry plus POR, PLDI 2024), and two POPL 2025 papers, RELINCHE (linearizability under relaxed memory) and mixed-size accesses. Rust's Miri has a GenMC mode that its own docs call "not yet fully implemented" (see [[Concurrency Memory Models]]).
- **Nidhugg** checks LLVM IR, mainly C with pthreads, for SC, TSO, PSO, POWER and ARM, and supports LLVM 8 to 19; POWER and ARM are unsupported from LLVM 15 ([repository](https://github.com/nidhugg/nidhugg)). POP is implemented there and "scales better than TruSt on programs with long executions" ([arXiv 2405.11128](https://arxiv.org/abs/2405.11128)).
- **Java and GPUs.** JMC implements TruSt for Java ([PLDI 2026](https://arxiv.org/pdf/2512.23996)). GPUMC uses DPOR to check GPU kernels under scoped memory models (see [[GPU Memory Model Testing and Verification]]).
- **Rust in practice.** Loom, Tokio's checker for lock-free code, says it "uses state reduction techniques to avoid combinatorial explosion", pointing to the CDSChecker paper ([Loom README](https://github.com/tokio-rs/loom)); [[Formal Methods in Practice]] covers its use alongside Shuttle.
- **Protocols and nets.** SPIN's static reduction is still on by default ([Pan options](https://spinroot.com/spin/Man/Pan.html)). Tapaal combines stubborn sets with structural reductions in the Model Checking Contest ([Bønneland et al.](https://vbn.aau.dk/ws/files/307431685/Stubborn_Versus_Structural_Reductions_for_Petri_Nets.pdf)).
- **Theory (2024 to 2026).**
    - Stateful POR (with cycles and state caching) has a trace-optimal algorithm, but it needs an NP-complete oracle, and "a polynomially close to optimal partial-order algorithm cannot exist unless P=NP" ([Herbreteau et al., arXiv 2411.16921](https://arxiv.org/html/2411.16921v1)).
    - Counting Mazurkiewicz traces is #P-complete; turning TruSt's exploration tree into an unbiased estimator gives estimates "typically within a 20% band" in "a few hundred trials" on spaces of $10^5$ to $10^6$ classes ([Balasubramanian et al., PLDI 2026](https://arxiv.org/pdf/2512.23996)). That tells a user, before a long run, whether it will finish.
    - Counting reads-from classes is #P-hard too, but the CoEst estimator picks the faster of GenMC (Mazurkiewicz) and Nidhugg (reads-from) "in 99.4% of runs" on 34 configurations ([Zhang, Majumdar, Mathur, Ong, arXiv 2611.18069](https://arxiv.org/pdf/2611.18069)).

---

## ***Trade-offs & Open Problems***

---

*Every reduction trades how much it prunes against how much it costs to decide what to prune, and how many properties it still preserves.*

| Approach | Strength | Weakness |
| --- | --- | --- |
| Static stubborn / ample sets | cheap per state; works with stateful search and cycles; SPIN, Petri net tools | needs conservative dependence; one bad pointer or shared queue kills the reduction |
| Sleep sets alone | trivial to add | reduce transitions, not states |
| Classic (persistent-set) DPOR | precise dependence from real runs; no state storage | redundant and sleep-blocked runs; assumes terminating programs |
| Source-DPOR | usually optimal, cheap | can still hit sleep-set blocking |
| Optimal-DPOR (wakeup trees) | exactly one run per trace | sequences in backtrack sets can take exponential memory |
| TruSt / POP | optimal with linear or polynomial memory; TruSt handles weak memory | more complex; reads-from consistency checks can be costly |
| Reads-from and value-based | exponentially fewer classes on some programs | per-class cost can erase the gain |

- **Choosing the order matters.** The same system can reduce to linear or to $2^n$ states depending on which action is tried first ([arXiv 2411.16921](https://arxiv.org/html/2411.16921v1)), and finding the best choice is NP-hard to approximate.
- **Cycles and liveness.** Stateless DPOR assumes executions terminate; spin loops need bounding (GenMC bounds them automatically). Liveness properties need the cycle proviso, which weakens reduction.
- **Property preservation.** POR for LTL needs stutter insensitivity and known visible actions; CTL needs a stricter subset (SPIN's `-DCTL`). Get the visibility condition wrong and the checker silently misses bugs.
- **Data nondeterminism.** POR prunes scheduling choices, not input values; programs with large input spaces need symbolic execution or bounded inputs on top.
- **Combining reductions.** Symmetry plus POR (SPORE), structural plus stubborn (Tapaal) and POR plus symbolic state sets each need their own soundness proof.

---

## ***Resources***

---

*The founding papers first, then the dynamic line, then the 2024 to 2026 work.*

**Static POR**
- Valmari, [Stubborn sets for reduced state space generation](https://link.springer.com/doi/10.1007/3-540-53863-1_36), Advances in Petri Nets 1990, LNCS 483, 1991.
- Valmari, [A stubborn attack on state explosion](https://link.springer.com/doi/10.1007/BF00709154), Formal Methods in System Design 1(4), 1992.
- Godefroid and Wolper, [Using Partial Orders for the Efficient Verification of Deadlock Freedom and Safety Properties](https://link.springer.com/content/pdf/10.1007/3-540-55179-4_32.pdf), CAV 1991.
- Peled, [All from One, One for All: on Model Checking Using Representatives](https://link.springer.com/content/pdf/10.1007/3-540-56922-7_34.pdf), CAV 1993.
- Godefroid and Pirottin, [Refining Dependencies Improves Partial-Order Verification Methods](https://link.springer.com/content/pdf/10.1007/3-540-56922-7_36.pdf), CAV 1993.
- Godefroid, [Partial-Order Methods for the Verification of Concurrent Systems](https://link.springer.com/book/10.1007/3-540-60761-7), LNCS 1032, 1996.
- Holzmann and Peled, [An Improvement in Formal Verification](https://rd.springer.com/content/pdf/10.1007/978-0-387-34878-0_13.pdf), Formal Description Techniques VII, 1995; SPIN's [Pan verification options](https://spinroot.com/spin/Man/Pan.html).
- Valmari, [Stop It, and Be Stubborn!](https://arxiv.org/abs/1504.02587), ACSD 2015.
- Bønneland et al., [Stubborn Versus Structural Reductions for Petri Nets](https://vbn.aau.dk/ws/files/307431685/Stubborn_Versus_Structural_Reductions_for_Petri_Nets.pdf), JLAMP 2019; [Stubborn Set Reduction for Two-Player Reachability Games](https://arxiv.org/pdf/1912.09875v4) (CONCUR 2019, extended).

**Dynamic POR**
- Flanagan and Godefroid, [Dynamic Partial-Order Reduction for Model Checking Software](https://escholarship.org/content/qt47c9f29c/qt47c9f29c.pdf), POPL 2005.
- Abdulla, Aronis, Jonsson, Sagonas, [Optimal Dynamic Partial Order Reduction](https://user.it.uu.se/~parosha/publications/papers/popl2014.pdf), POPL 2014.
- Rodríguez, Sousa, Sharma, Kroening, [Unfolding-based Partial Order Reduction](https://arxiv.org/abs/1507.00980), 2015.
- Albert, Gómez-Zamalloa, Isabel, Rubio, [Constrained Dynamic Partial Order Reduction](https://www.cs.upc.edu/~albert/papers/cav18.pdf), CAV 2018.
- Kokologiannakis, Marmanis, Gladstein, Vafeiadis, [Truly Stateless, Optimal Dynamic Partial Order Reduction](https://plv.mpi-sws.org/wmc/popl2022-trust-full.pdf), POPL 2022.
- Abdulla, Atig, Das, Jonsson, Sagonas, [Parsimonious Optimal Dynamic Partial Order Reduction](https://arxiv.org/abs/2405.11128), 2024.

**2024 to 2026**
- Herbreteau, Larroze-Jardiné, Point, Walukiewicz, [Revisiting Stateful Partial-Order Reduction](https://arxiv.org/html/2411.16921v1), 2024.
- Balasubramanian, Khoshechin Jorshari, Majumdar, Mathur, Zhang, [State Space Estimation for DPOR-Based Model Checkers](https://arxiv.org/pdf/2512.23996), PLDI 2026.
- Zhang, Majumdar, Mathur, Ong, [Quantifying the Advantage of Coarser DPOR](https://arxiv.org/pdf/2611.18069), arXiv 2026.

**Tools**
- [GenMC](https://plv.mpi-sws.org/genmc/), [Nidhugg](https://github.com/nidhugg/nidhugg), [Loom](https://github.com/tokio-rs/loom).

---

## ***Related Notes***

---

*The other state-space weapons, the memory models that DPOR checks against, and the compiler ideas it borrows.*

- [[Simulation Proofs for Compiler Correctness]]: matching runs that differ in silent steps, for compilers.
- [[Petri Net Structural Reductions and Invariants]]: static reductions of the net itself, combined with stubborn sets in Tapaal.
- [[Symbolic Model Checking]] and [[Saturation and Decision Diagrams for State Spaces]]: compress the set of states instead of pruning interleavings.
- [[Binary Decision Diagrams]]: the data structure behind symbolic state sets.
- [[LTL Model Checking and Büchi Automata]] (planned): the stutter-insensitive properties that POR preserves.
- [[Vector Addition Systems and Coverability]]: unbounded Petri nets, where state spaces are infinite and safety becomes coverability.
- [[Parameterized Verification and Counter Abstraction]]: when the number of threads is itself a parameter; threshold-automata checkers accelerate commuting rules much as POR prunes them.
- [[Concurrency Memory Models]]: RC11, TSO and the axiomatic models that GenMC's DPOR explores.
- [[GPU Memory Model Testing and Verification]]: GPUMC, DPOR for scoped GPU memory models.
- [[Formal Methods in Practice]]: explicit-state checking with TLC and stateless checking with Loom and Shuttle.
- [[Sanitizers]]: happens-before race detection in ThreadSanitizer, the same idea DPOR uses to find races.
- [[Instruction Scheduling]]: reordering independent instructions, the compiler-side use of the same dependence relation.
- [[Deterministic Simulation Testing]]: controlling the scheduler to reproduce concurrency bugs, without exhaustive exploration.
- [[Symmetry Breaking in SAT]]: skipping renamed copies instead of reordered ones, for formulas rather than state spaces.
