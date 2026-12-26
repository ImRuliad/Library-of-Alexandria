---
tags:
  - compilers
  - foundations
  - static-analysis
  - loop-bounds
  - wcet
  - cost-analysis
  - complexity-analysis
  - abstract-interpretation
  - scalar-evolution
  - ranking-functions
  - resource-analysis
status: complete
sources:
  - https://www.es.mdu.se/pdf_publications/152.pdf
  - https://www.es.mdu.se/pdf_publications/995.pdf
  - https://ls12-www.cs.tu-dortmund.de/daes/media/documents/publications/downloads/2009-cgo.pdf
  - https://ar5iv.labs.arxiv.org/html/0903.2251
  - https://microsoft.com/en-us/research/wp-content/uploads/2016/02/popl09_speed.pdf
  - https://ar5iv.labs.arxiv.org/html/1508.04958
  - https://ar5iv.arxiv.org/html/1004.0944
  - https://arxiv.org/pdf/1611.00692
  - https://flint.cs.yale.edu/publications/ccrb.html
  - https://costa.fdi.ucm.es/costa/about.php
  - https://www.sel4.systems/Research/pdfs/complete-high-assurance-determination.pdf
  - https://arxiv.org/abs/2606.28542
  - https://arxiv.org/pdf/2512.18851
  - https://termination-portal.org/wiki/Termination_Competition_2025
  - https://proceedings.mlr.press/v306/gong26e.html
  - https://arxiv.org/pdf/2610.35523
  - https://llvm.org/doxygen/classllvm_1_1ScalarEvolution-members.html
  - https://www.absint.com/ait/features.htm
created: 2026-12-12
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Trip Count, Backedge Count and Bounds|Trip Count, Backedge Count and Bounds]]
    - [[#Three Ways to Get a Bound|Three Ways to Get a Bound]]
    - [[#Counting Nested Iterations|Counting Nested Iterations]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Trip Counts in an Optimizing Compiler - LLVM Scalar Evolution|Trip Counts in an Optimizing Compiler - LLVM Scalar Evolution]]
    - [[#Pattern-Based Bounds for Counted Loops|Pattern-Based Bounds for Counted Loops]]
    - [[#Abstract Execution - SWEET|Abstract Execution - SWEET]]
    - [[#Slicing, Intervals and Polytopes - The WCC Loop Analyzer|Slicing, Intervals and Polytopes - The WCC Loop Analyzer]]
    - [[#Ranking Functions and Size Bounds - KoAT|Ranking Functions and Size Bounds - KoAT]]
    - [[#Counters and Amortization - SPEED and Loopus|Counters and Amortization - SPEED and Loopus]]
    - [[#Resource Types - RAML and C4B|Resource Types - RAML and C4B]]
    - [[#Proof-Linked Bounds on a Binary - seL4|Proof-Linked Bounds on a Binary - seL4]]
    - [[#Flow Facts in Real Toolchains|Flow Facts in Real Toolchains]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Loop bound analysis answers "how many times can this loop run?" without running it. Optimizers want the answer to unroll and vectorize, timing analyzers need it or the worst case is infinite, and cost analyzers turn it into a symbolic complexity like n·log n.*

- **The question.** For each loop (and each recursive function), find a number, or a formula in the inputs, that the iteration count can never exceed, and sometimes a minimum too. In general this is the halting problem, so every method works on a restricted class of loops and over-approximates.
- **Three families of answers.** *Closed forms* from induction variables (`for (i = a; i < b; i += s)` runs $\lceil (b-a)/s \rceil$ times); *abstract simulation* that steps through the loop on sets of values and counts ([SWEET's abstract execution](https://www.es.mdu.se/pdf_publications/995.pdf)); and *proofs of decrease*, where a quantity that drops each iteration and stays non-negative bounds the count, the ranking functions of [[Termination Analysis and Ranking Functions|termination analysis]].
- **Three consumers.** LLVM's Scalar Evolution computes an exact, a constant-maximum and a symbolic-maximum backedge count per loop for [[Loop Optimizations]]. [[Worst-Case Execution Time Analysis|WCET]] tools need a sound constant bound per loop on the binary. Complexity analyzers such as KoAT, Loopus and RAML infer symbolic, sometimes amortized, bounds for whole programs.
- **What this note shows.** Clang 18 on six small loops: an unsigned stride-3 loop gets *no* bound because `i += 3` can wrap past `n`, the same loop with `int` gets `(n−1)/3`, a search loop gets only a symbolic maximum, and a pointer-chasing loop gets nothing; a short Python abstract executor reproduces SWEET's 3-to-5-iteration example.
- **Late 2026:** KoAT's June 2026 tool paper reports finite bounds for 548 of 838 competition integer programs against 457 for CoFloCo ([Lommen, Meyer, Giesl 2026](https://arxiv.org/abs/2606.28542)), and LLM guess-and-check has arrived: ICML 2026's LIFT has an LLM propose loop bounds that a formal procedure then validates ([Gong, Huang, He 2026](https://proceedings.mlr.press/v306/gong26e.html)).

---

## ***The Problem***

---

*A loop's iteration count is the single largest unknown in any estimate of how long or how much a program runs, and it is exactly the fact that vanishes when code is compiled to a binary.*

Three different tools ask the same question and want different answers:

| Consumer | What it needs | Must it be sound? | Typical form |
|---|---|---|---|
| Optimizer ([[Loop Optimizations|unrolling]], [[Vectorization]], [[Bounds Check Elimination]]) | Exact count if possible, else a maximum, plus "is it a multiple of 4?" | Yes when it changes behavior (removing a check), no when it's a heuristic | Per loop entry, symbolic in SSA values |
| [[Worst-Case Execution Time Analysis|WCET analyzer]] | An upper bound (and ideally lower) for every loop, every recursion, in every calling context | Yes: a wrong bound gives an unsafe "safe" deadline | Constant, per context, on the binary |
| Cost and complexity analyzer | A formula in the inputs for total iterations or total resource use | Yes, as an upper bound | Symbolic polynomial, max, log; whole program |

Without a bound on every loop the WCET is infinite, which is why the [[Worst-Case Execution Time Analysis#Loop Bounds and Flow Facts|WCET pipeline]] treats loop bounds as mandatory input and asks the user for any it can't find. The same is true of [[Single-Path Code and Time-Predictable Compilation|single-path code]], where an underestimated bound is a wrong answer, not just a wrong timing, and of PREM-style compilation in [[Cache Partitioning and Memory Bandwidth Regulation]], which needs constant bounds to size memory phases.

The hard cases are familiar code, not exotic code:

```c
for (unsigned i = 0; i < n; i += 3) ...       /* i can wrap past n               */
for (int i = 1; i < n; i *= 2) ...            /* geometric, so log2(n)           */
while (p) p = p->next;                        /* bounded by the list, not by a variable */
for (i = 0; i < n; i++) if (a[i] == k) break; /* data-dependent early exit       */
for (i = 0; i < n; i++) for (j = i; j < n; j++) ...  /* triangular nest       */
```

And the answer has to survive compilation: a bound obvious in C (`i < 100`) becomes a compare against a register in a loop that the compiler may have rotated, unrolled by 4 or fused with another. Facts known at source level are, as the WCET note puts it, lost in the binary unless something carries them through.

---

## ***Foundations***

---

*A few definitions, the three basic strategies, and the arithmetic for nested loops cover most of what follows.*

### Trip Count, Backedge Count and Bounds

*Compilers count backedges, WCET tools count header executions, and both distinguish per-entry counts from totals; mixing them up is an off-by-one or an off-by-n error.*

- **Backedge-taken count**: how many times control returns from the latch to the header. LLVM's Scalar Evolution reports this.
- **Trip count**: how many times the body runs per entry into the loop, which for a loop that runs its body at least once is the backedge-taken count plus one.
- **Exact vs maximum**: an exact count is a formula that is right on every run; a *maximum* is only an upper bound, useful when early exits make the exact count unknown.
- **Relative vs total**: an inner loop's per-entry bound times its number of entries over-approximates the total; a total bound for the inner loop over the whole outer loop is tighter. SWEET computes the triangular loop `bar` as 5,050 total iterations instead of 100 × 100 = 10,000 ([Gustafsson et al. 2006](https://www.es.mdu.se/pdf_publications/995.pdf)).
- **Minimum bounds** matter too: best-case execution time and some schedulability analyses use them.
- **Context**: a function that loops `len` times has different bounds at different call sites, so WCET tools compute bounds per calling context.

Exact iteration counts are undecidable for the same reason termination is, a point [[Loop Invariants and Hoare Logic]] makes for total correctness. Every analysis below therefore picks a class of loops it can handle and over-approximates outside it, or gives up.

### Three Ways to Get a Bound

*Solve the loop's arithmetic in closed form, simulate it on abstract values and count, or prove some quantity decreases and read the bound off that quantity.*

**1. Closed forms from induction variables.** If the exit test compares a basic induction variable to a loop-invariant limit, the count is arithmetic. For a step $s > 0$:

$$
N = \max\left(0, \left\lceil \frac{b - a}{s} \right\rceil\right) \quad\text{for}\quad \texttt{for (i = a; i < b; i += s)}
$$

*In plain English: the gap between the start and the limit, divided by the step and rounded up, or zero if the loop doesn't start.* The catch is machine arithmetic: if `i + s` can wrap around, the formula is wrong, as the demo below shows. Healy et al. built this into the vpo compiler in 1998 ([Healy et al.](https://www.es.mdu.se/pdf_publications/152.pdf)); LLVM's [[Loop Optimizations#Induction Variables and Scalar Evolution|Scalar Evolution]] generalizes it with chains of recurrences.

**2. Abstract simulation.** Run the loop on abstract values ([[Abstract Interpretation]], usually intervals) and count how many abstract iterations happen before the exit condition is surely true. This handles loops with no neat closed form but costs time proportional to the count, and it must avoid *widening*, which would jump straight to "any value" and lose the count.

**3. Proofs of decrease.** Find a function $f$ of the program state with

$$
g(s) \Rightarrow f(s) \ge 1 \qquad\text{and}\qquad g(s) \wedge s \to s' \;\Rightarrow\; f(s') \le f(s) - 1
$$

where $g$ is the loop guard and $s \to s'$ one iteration. Then the loop runs at most $\max(0, f(s_0))$ times from start state $s_0$.

*In plain English: while the loop keeps going, $f$ is at least 1 and drops by at least 1 each time, so after $f(s_0)$ iterations it would have to be below 1, and the loop must have stopped.* This is Floyd's 1967 variant argument, which [[Loop Invariants and Hoare Logic]] covers for proving termination; here the *value* of the variant is the bound. For `while (x > 0) x -= 2;` the function $f(x) = x$ works and gives bound $x_0$, which is safe but twice the true $\lceil x_0/2 \rceil$: proofs of decrease find *a* bound, and tightness is a separate problem. Finding $f$ automatically, for example linear ranking functions by linear programming ([Podelski and Rybalchenko 2004](https://ar5iv.arxiv.org/html/1004.0944)), is the subject of [[Termination Analysis and Ranking Functions]].

### Counting Nested Iterations

*A nest's total count is a sum over the outer loop of the inner count; for affine bounds that sum is the number of integer points in a polytope, which has a closed form.*

For the triangular nest

```c
for (int i = 0; i < n; i++)
  for (int j = i; j < n; j++)
    body();
```

the body runs

$$
\sum_{i=0}^{n-1} (n - i) = \frac{n(n+1)}{2}
$$

times, which is 5,050 for $n = 100$.

*In plain English: the first outer iteration runs the inner loop n times, the next n − 1, and so on down to 1, so the total is the triangle number.* Healy et al. solved such summations with Bernoulli formulas and handled the corner cases where an inner loop runs zero times on some outer iterations ([Healy et al.](https://www.es.mdu.se/pdf_publications/152.pdf)). Geometrically, the iterations are the integer points $\{(i, j) : 0 \le i \le j < n\}$, a triangle. For any polytope with affine bounds, the count of its integer points as a function of a size parameter is an **Ehrhart (quasi-)polynomial**, and libraries such as Barvinok compute it; the WCC loop analyzer uses exactly this ([Lokuciejewski et al. 2009](https://ls12-www.cs.tu-dortmund.de/daes/media/documents/publications/downloads/2009-cgo.pdf)). The same polytope view of iteration spaces underlies the polyhedral model in [[Loop Optimizations]].

---

## ***How We Got Here***

---

*The field grew from two directions that met: real-time people who needed constant bounds on binaries, and program-analysis people who wanted symbolic complexity for whole programs.*

```mermaid
timeline
    title Loop bound analysis
    1967 : Floyd's variants prove termination by a decreasing measure
    1995 : Li and Malik's IPET makes loop bounds linear constraints for WCET
    1998 : Healy et al. bound counted and multi-exit loops in the vpo compiler
    2004 : Podelski and Rybalchenko synthesize linear ranking functions by LP
    2006 : SWEET derives bounds and infeasible paths by abstract execution
    2008-09 : COSTA cost relations, SPEED counters, WCC polytopes, TuBound constraints
    2011-17 : RAML amortized resource types, from first-order to OCaml
    2014-16 : Loopus difference constraints, C4B, seL4 proof-linked bounds, KoAT
    2025-26 : Recursive KoAT, KoAT tool paper, LLM guess-and-check
```

- **The real-time line.** Li and Malik's 1995 implicit path enumeration turned the WCET into an integer linear program in which user-supplied loop bounds are constraints ([[Worst-Case Execution Time Analysis#Path Analysis - IPET With Integer Linear Programming|IPET]]), which made automatic bounds the obvious next target. Healy, Sjödin, Rustagi, Whalley and van Engelen bounded loops with several exits in 1998, extended in a 2000 journal paper ([Healy et al.](https://www.es.mdu.se/pdf_publications/152.pdf)). Mälardalen's SWEET added abstract execution in 2006 ([Gustafsson et al.](https://www.es.mdu.se/pdf_publications/995.pdf)); Dortmund's WCC added slicing and polytopes in 2009 ([Lokuciejewski et al.](https://ls12-www.cs.tu-dortmund.de/daes/media/documents/publications/downloads/2009-cgo.pdf)); Vienna's TuBound used finite-domain constraint solving ([Prantl et al. 2009](https://ar5iv.labs.arxiv.org/html/0903.2251)).
- **The complexity line.** COSTA analyzed Java bytecode by turning it into *cost relations*, recurrence-like equations solved into closed-form upper bounds ([COSTA](https://costa.fdi.ucm.es/costa/about.php)). Microsoft's SPEED (POPL 2009) instrumented counters and bounded them with an invariant generator ([Gulwani, Mehra, Chilimbi](https://microsoft.com/en-us/research/wp-content/uploads/2016/02/popl09_speed.pdf)). Hoffmann's Resource Aware ML made bounds a type-inference problem ([Hoffmann, Das, Weng](https://arxiv.org/pdf/1611.00692)). Loopus showed that a simple abstraction, difference constraints, handles amortized loops ([Sinn, Zuleger, Veith](https://ar5iv.labs.arxiv.org/html/1508.04958)). Aachen's KoAT combined ranking functions with size bounds and its 2026 tool paper reports more bounds on the competition's integer programs than any other tool it compares ([Lommen, Meyer, Giesl 2026](https://arxiv.org/abs/2606.28542)).
- **Where they meet.** The seL4 team's 2016 work computed every loop bound in a verified kernel's binary by reusing the kernel's [[Translation Validation]] proof chain and an SMT solver ([Sewell, Kam, Heiser](https://www.sel4.systems/Research/pdfs/complete-high-assurance-determination.pdf)), using the same "guess an invariant, prove it by induction" moves as termination provers.

---

## ***How It Works***

---

*Nine techniques, from the cheap pattern matching inside every optimizing compiler to SMT-backed proofs on a verified kernel binary, each shown with what it can and cannot bound.*

### Trip Counts in an Optimizing Compiler - LLVM Scalar Evolution

*LLVM computes three kinds of backedge count per loop: exact, constant maximum and symbolic maximum. Machine-integer wraparound is the main reason it gives up.*

ScalarEvolution exposes `getBackedgeTakenCount(L, Kind)` with `Kind` one of `Exact`, `ConstantMaximum` and `SymbolicMaximum`, plus `getSmallConstantTripCount`, `getSmallConstantMaxTripCount`, `getSmallConstantTripMultiple`, per-exit `getExitCount` and *predicated* variants that return a count valid under runtime-checkable assumptions ([LLVM ScalarEvolution, LLVM 24 dev docs](https://llvm.org/doxygen/classllvm_1_1ScalarEvolution-members.html)). The loop unroller, vectorizer and IndVarSimplify all consume these.

Running `opt -passes='print<scalar-evolution>'` on Clang 18's `-O2` output (loop unrolling and vectorization off) for these functions:

```c
void stride3s(int *a, int n)        { for (int i = 0; i < n; i += 3) a[i] += i; }
void stride3u(int *a, unsigned n)   { for (unsigned i = 0; i < n; i += 3) a[i] += i; }
void stride3u_ne(int *a, unsigned n){ for (unsigned i = 0; i != n; i += 3) a[i] += i; }
void capped(int *a, int n)          { for (int i = 0; i < 100 && i < n; i++) a[i] += i; }
int  search(const int *a, int n, int k) { for (int i = 0; i < n; i++) if (a[i] == k) return i; return -1; }
void doubling(int *a, int n)        { for (int i = 1; i < n; i *= 2) a[i] = 0; }
int  length(struct node *p)         { int c = 0; while (p) { c++; p = p->next; } return c; }
void tri(int *a) { for (int i = 0; i < 100; i++) for (int j = i; j < 100; j++) a[j] += i; }
```

| Function | Exact backedge count | Constant max | Symbolic max |
|---|---|---|---|
| `stride3s` | `(n − 1) /u 3` | 1,431,655,764 | same as exact |
| `stride3u` | unpredictable | unpredictable | unpredictable |
| `stride3u_ne` | `−1 + (−1431655765 · n)` (mod 2³²) | −1 (that is, 2³² − 1) | same as exact |
| `capped` | `99 umin (n − 1)` | 99 | same as exact |
| `search` | unpredictable (`<multiple exits>`) | 2,147,483,646 | `n − 1` |
| `doubling` | unpredictable | unpredictable | unpredictable |
| `length` | unpredictable | unpredictable | unpredictable |
| `tri`, inner | `{99,+,−1}` (that is, 99 − i) | 99 | same as exact |
| `tri`, outer | 99 | 99 | 99 |

What the table teaches:

- **Signedness decides.** With `int i`, overflow is [[Undefined Behavior and Compiler Semantics|undefined]], so the `nsw` flag lets SCEV assume `i + 3` never wraps and divide. With `unsigned i`, SCEV has to worry that `i + 3` wraps past 2³² − 1 and lands below `n` again, which would make the loop run forever. Here it never does (every value is a multiple of 3, and 2³² − 1 is one, so `i` lands exactly on the largest value and exits), but proving that needs reasoning SCEV doesn't do, so it reports nothing. Start `i` at 1 and the wrap is real.
- **`!=` with a stride is modular arithmetic.** The `stride3u_ne` count multiplies by the inverse of 3 modulo 2³² (0xAAAAAAAB, printed as −1431655765): the loop ends only when `3k ≡ n (mod 2³²)`, which for `n` not a multiple of 3 takes billions of iterations. The count is exact, and its constant maximum is useless.
- **Early exits give maxima, not counts.** `search` has no exact count, but its symbolic maximum `n − 1` is still enough to prove the loop small for vectorization or a bounds-check removal.
- **Non-affine and heap loops are out of scope.** Chains of recurrences describe additive growth; `i *= 2` is geometric, and `p = p->next` depends on the heap. Both need other methods (KoAT's closed forms below find logarithmic bounds; list length needs a heap abstraction or an annotation).
- **Per entry, not total.** For `tri` SCEV says the inner loop runs `100 − i` times per entry; adding these up to 5,050 is a separate summation step that the optimizer never needs.

### Pattern-Based Bounds for Counted Loops

*The first automatic WCET loop analysis found the branches that can end a loop, solved each one's induction arithmetic, and combined them through a DAG of branch outcomes.*

Healy et al. look inside the loop for **iteration branches**, the conditional branches that directly or indirectly decide whether another iteration happens, using dominators and postdominators. A branch is **known** if its variable is a basic induction variable with constant start, limit and increment; then the iteration on which it changes direction follows from the closed form. The branches go into a precedence DAG with "continue" and "break" nodes, ranges are assigned to its nodes and edges, and minimum and maximum counts are computed bottom-up; their example loop gets 26 to 101 iterations ([Healy et al.](https://www.es.mdu.se/pdf_publications/152.pdf)).

Two refinements still shape today's tools:

- **Symbolic limits with value ranges.** When the limit is a loop-invariant variable, the compiler emits a symbolic iteration expression and the timing analyzer asks the user for the *variable's* range instead of the loop's count. The authors' argument: "Specifying the values of variables is less error prone than specifying the number of loop iterations directly."
- **Non-rectangular nests as summations**, solved symbolically, with the average inner count (total ÷ entries) used to tighten estimates. For the LU benchmark the worst-case overestimate dropped from 6.324× to 1.177× of observed cycles.

### Abstract Execution - SWEET

*Instead of computing a fixed point, SWEET executes the program on intervals, splitting states at unknown branches, and records the iteration count on every path that reaches an exit.*

SWEET's **abstract execution** keeps each numeric variable as an interval and runs loops iteration by iteration "until the abstract version of the loop condition surely returns false", with no widening. When a condition is true for part of an interval and false for the rest, the state splits. Each loop has a *recorder* counting header executions and a *collector* $(l, u)$, initialized to $(\infty, 0)$, updated at every exit as $(\min(r, l), \max(r, u))$ ([Gustafsson et al. 2006](https://www.es.mdu.se/pdf_publications/995.pdf)).

The paper's first example, `i = [1..4]; while (i < 10) i = i + 2;`, reimplemented in a few lines of Python for this note:

```python
def run(lo, hi, limit=10, step=2):
    work, exits = [((lo, hi), 0)], []
    while work:
        (a, b), k = work.pop()
        if a < limit:                      # some values take the loop
            work.append(((a + step, min(b, limit - 1) + step), k + 1))
        if b >= limit:                     # some values leave
            exits.append(k)
    return min(exits), max(exits)

run(1, 4)   # -> (3, 5)
```

| Abstract iteration | Interval for `i` at the test | Outcome |
|---|---|---|
| 0 | [1, 4] | all enter |
| 1 | [3, 6] | all enter |
| 2 | [5, 8] | all enter |
| 3 | [7, 10] | split: [7, 9] enters, 10 exits after 3 iterations |
| 4 | [9, 11] | split: 9 enters, [10, 11] exit after 4 |
| 5 | [11, 11] | exits after 5 |

*In plain English: the four concrete starting values take 5, 4, 4 and 3 iterations; the abstract run never looks at them one by one but still gets the range [3, 5] exactly.*

The same machinery produces **flow facts** beyond loop bounds, in SWEET's annotation syntax: never-executed nodes (`#BB82 = 0`), per-node maximum counts (`#BB91 <= 7`), mutually exclusive pairs (`(#BB33 + #BB57) < 2`) and longer infeasible paths. On the Mälardalen benchmarks SWEET "correctly calculates the maximal number of iterations for all loops in the benchmarks, without using any annotations", and the infeasible-path facts cut computed WCETs by up to 65% (nsichneu). The cost is the cost of simulation: time grows with iteration counts and with splitting, so the user controls where states are merged, and the exclusive-pair analysis for nsichneu took about 575 seconds.

### Slicing, Intervals and Polytopes - The WCC Loop Analyzer

*WCC first deletes everything that can't affect loop exits, then evaluates simple loops in closed form by counting polytope points, and falls back to interval iteration for the rest.*

The WCET-aware C compiler's loop analyzer (Lokuciejewski, Cordes, Falk, Marwedel, CGO 2009) runs three steps ([Lokuciejewski et al.](https://ls12-www.cs.tu-dortmund.de/daes/media/documents/publications/downloads/2009-cgo.pdf)):

1. **Interprocedural slicing** on a system dependence graph, with the loop exit conditions as the slicing criterion. Between 23% and 88% of each benchmark's statements turned out irrelevant to loop counts.
2. **Interval abstract interpretation** with a counter incremented on each body entry: the lower bound is recorded when the exit edge is first taken, the upper bound at the fixed point. Classic widening was "too imprecise", sometimes producing infinite bounds.
3. **Non-iterative polytope evaluation** for loops whose exit conditions are affine and whose updates are `=`, `+=` or `-=` by constants: conditions become a polytope, [[Ehrhart Polynomials and Counting Integer Points|Ehrhart polynomials]] (via the Barvinok library) count its integer points, and no iteration is needed. In their nested example the inner loop's polytope holds 92 points.

Across 96 benchmarks with 707 loops, 21% qualified for the polytope path, 99% of loops were bounded and 96% exactly; the rest were over-approximated by 8% to 51%. The analyzer also caught some wrong *manual* annotations. Because it lives inside the compiler, later transformations such as unrolling update the counts themselves, and the bounds flow to aiT through the low-level IR.

TuBound took a third route at the same time: turn each iteration-variable loop into a finite-domain constraint problem and let a CLP(FD) solver count, which handles nests such as `for (j = i; j > 0; j -= 2)` ([Prantl et al. 2009](https://ar5iv.labs.arxiv.org/html/0903.2251)).

### Ranking Functions and Size Bounds - KoAT

*Termination provers find a ranking function per loop; complexity provers additionally bound how big the ranking function can start, which depends on how large earlier loops let the variables grow.*

A ranking function proves a *local* bound: this loop runs at most $f(s_0)$ times from state $s_0$. To get a bound in the *program's* inputs, you need to know how large $s_0$'s variables can be when the loop is reached, which depends on everything before it. KoAT makes this an alternation between **runtime bounds** (how often each transition runs) and **size bounds** (how large each variable can get), each feeding the other until nothing improves ([Lommen, Meyer, Giesl 2026](https://arxiv.org/abs/2606.28542)).

Its toolbox, as described in the 2026 tool paper:

- **Multiphase linear ranking functions** for linear parts, where a loop passes through phases each ranked by its own linear function. KoAT sticks to linear ranking functions "since these are easy to generate automatically."
- **Closed forms for triangular weakly non-linear (twn) loops**, which handle non-linear updates and can yield *logarithmic* bounds. In the paper's example the inner loop's bound is $\log_2(x_2) + 2$, the whole program's runtime bound is $1 + x_1 \log_2 x_1 + 4 x_1$.
- **Control-flow refinement**, which splits a loop's paths when a single ranking function can't cover them.
- **Modularity**: subprograms analyzed in topological order, each with whichever technique works.

The input is an *integer transition system*: locations, guards and updates over integers, the common format of the complexity competition. Lommen and Giesl extended the approach to non-tail recursion with function results that feed later computation ([Lommen and Giesl 2025](https://arxiv.org/pdf/2512.18851)). Lower bounds are the job of KoAT's sibling LoAT, which proves non-termination or worst-case lower bounds by accelerating loops.

### Counters and Amortization - SPEED and Loopus

*Count iterations with ghost counters and bound the counters with an invariant generator; then notice that per-loop bounds multiply badly, and that tracking how much a variable can grow in total gives the right, amortized answer.*

**SPEED** instruments a counter on each backedge and recursive call, bounds each counter with a linear invariant generator (polyhedra extended with uninterpreted functions, so `Len(L)` can stand for a list's length), and composes them. Several counters avoid needing disjunctive invariants: "We avoid the problem of generating disjunctive invariants by introducing multiple counters." Composition gives non-linear and disjunctive totals such as $\max(0, m - y_0) + \max(0, n - x_0)$. On Microsoft product code and the STL it computed "precise bounds for more than half of the loops that we have seen in practice", averaging 0.25 s per example ([Gulwani, Mehra, Chilimbi 2009](https://microsoft.com/en-us/research/wp-content/uploads/2016/02/popl09_speed.pdf)).

**Loopus** starts from the observation that "the complexity of imperative programs typically arises from counter increments and resets" and abstracts each transition into **difference constraints** $x' \le y + c$ ([Sinn, Zuleger, Veith](https://ar5iv.labs.arxiv.org/html/1508.04958)). A variable that guards a transition and drops on it is that transition's *local bound*; a mutual recursion between transition bounds and variable bounds turns local facts into global ones. The payoff is amortization. A sketch (written for this note, in the style of the paper's examples):

```c
int r = 0;
for (int i = 0; i < n; i++) {
  if (a[i]) r++;                           /* r' <= r + 1, at most n times */
  if (b[i]) while (r > 0) { r--; work(); } /* r' <= r - 1, local bound r   */
}
```

Per loop, the inner `while` can run up to $n$ times on a single outer iteration, so a naive analysis multiplies to $n^2$. But every inner iteration consumes one unit of `r`, and `r` is only ever increased by 1 at most $n$ times in total, so `work()` runs at most $n$ times overall. Loopus derives this kind of linear bound where earlier tools "are only able to deduce that the inner loop can be iterated at most a quadratic number of times", and it can express $\max(m_1, m_2) + 2n$ where a polyhedral invariant only reaches $m_1 + m_2 + 2n$.

### Resource Types - RAML and C4B

*[[Amortized Resource Analysis]] attaches "potential" to data in types; type inference becomes a linear program whose solution is a polynomial bound, and the bound comes with a proof.*

Resource Aware ML assigns non-negative *potential* to values through annotated types: a list of length $n$ might carry $3n$ units. Every operation must be paid for from potential, and what is left flows to the result. Inference fixes a maximum polynomial degree, generates linear inequalities between annotation coefficients, and lets an LP solver minimize the initial potential: "Bound inference is fully automatic and reduced to a linear optimization problem" ([Hoffmann, Das, Weng 2017](https://arxiv.org/pdf/1611.00692)). Bounds are *multivariate*, counting patterns of nodes, which is how quicksort inside a data structure gets the quadratic term in

$$
11 + 22KN + 13K^2N + 13L + 15N
$$

*In plain English: for a list with N A-nodes, L B-nodes and inner lists of length at most K, sorting each inner list costs about $K^2$ steps per A-node, and the traversal is linear in both node counts.* On OCaml's `list.ml`, RAML bounds 47 of 51 functions, all "asymptotically tight", across an evaluation of 411 functions including CompCert code. Cost metrics are pluggable (steps, heap cells, user `tick`s), so the same analysis bounds memory or, in one case study, database queries.

**C4B** brought the potential method to C, with potential on *intervals between variables* rather than on data structures, letting local rules compose across sequenced loops and calls, and emitting proof certificates checked against a formal cost semantics; its evaluation covered more than 2,900 lines of cBench ([Carbonneaux, Hoffmann, Shao, PLDI 2015](https://flint.cs.yale.edu/publications/ccrb.html)). The same group's verified stack bounds for CompCert are covered in [[Static Stack Usage Analysis]].

### Proof-Linked Bounds on a Binary - seL4

*seL4's WCET work bounded every loop in the kernel binary by asking an SMT solver about the compiled code, borrowing the proof chain that already links that binary to verified C.*

Sewell, Kam and Heiser (RTAS 2016) used the seL4 [[Translation Validation]] toolset, which already models the compiled binary in SMT and relates it to the C semantics, with two strategies ([Sewell, Kam, Heiser](https://www.sel4.systems/Research/pdfs/complete-high-assurance-determination.pdf)):

- **Explicit**: unroll the loop's SMT model up to a hypothesized bound and check that the next iteration's path condition is unsatisfiable; practical "up to 128".
- **Abstract**: model the first iteration, jump to a symbolic iteration $n$, and prove invariants by induction, for instance that `r4 − 4n` is constant; then guess inequalities from these linear series and the exit test (`r4 != 256` needs `r4 < 256`) and prove which hold.
- **Binary search** with the solver's incremental mode tightens any proved bound to the best one.

When the binary alone wasn't enough, the analysis moved the question to the matching C loop. Four kernel facts were added as C assertions and *proved* in Isabelle (for example, that each capability-lookup iteration resolves at least one bit), so nothing rests on trust. Result: all 67 bounded loops in seL4 were bounded (22 explicitly, 44 by abstraction, 1 from C), 47 of them (70%) from the binary alone, against 56% in the group's earlier work; five more loops are bounded by preemption points. Infeasible-path elimination then cut the closed-system WCET estimate from 375,000 to 193,000 cycles. The kernel itself is described in [[Microkernels and seL4]].

### Flow Facts in Real Toolchains

*Production tools combine automatic recognition with an annotation language, and the best compilers carry bounds through their own transformations so the binary-level tool doesn't have to rediscover them.*

- **Annotations as the escape hatch.** aiT recognizes loop bounds automatically and asks for annotations "only if the information cannot be" detected, with loop iteration bounds and recursion depths as the main kinds ([AbsInt](https://www.absint.com/ait/features.htm)).
- **Compiler-carried facts.** WCC passes bounds from its high-level IR to its low-level IR and adjusts them when it unrolls ([Lokuciejewski et al.](https://ls12-www.cs.tu-dortmund.de/daes/media/documents/publications/downloads/2009-cgo.pdf)); the Patmos compiler exports bounds in PML files for its `platin` tool, described in [[Single-Path Code and Time-Predictable Compilation#Flow Facts Through the Compiler - PML and platin|Single-Path Code]].
- **Checking the annotations.** An automatic analyzer that can't prove a bound can still refute a wrong one; WCC's analyzer corrected erroneous manual annotations, and seL4's approach removes annotations from the trusted base entirely.

```mermaid
flowchart LR
    SRC[Source loops] --> FE[Front end and IR]
    FE --> SCEV[Induction variables and closed forms]
    FE --> AI[Abstract interpretation or abstract execution]
    FE --> RF[Ranking functions and size bounds]
    ANN[User annotations] --> FACTS
    SCEV --> FACTS[Flow facts: loop bounds, infeasible paths]
    AI --> FACTS
    RF --> FACTS
    FACTS --> OPT[Optimizer: unroll, vectorize, remove checks]
    FACTS --> BIN[Carried to binary]
    BIN --> WCET[WCET: IPET constraints]
    RF --> COST[Complexity bound for the whole program]
```

---

## ***Where It Is Now***

---

*As of December 2026: complexity provers are stronger and handle recursion, compilers keep refining Scalar Evolution's maxima, WCET tools still pair recognition with annotations, and LLMs now propose bounds that solvers check.*

- **KoAT's tool paper (June 2026).** On 838 integer transition systems from the termination problems database with a one-minute limit, KoAT found finite bounds for 548, against 475 for its earlier version and 457 for CoFloCo, at 2.81 s average per success; on 1,222 termination problems it proved termination for 635, the most of any tool, while LoAT disproved 522 ([Lommen, Meyer, Giesl](https://arxiv.org/abs/2606.28542)).
- **Recursion.** Lommen and Giesl's ρ-ITS extension (arXiv, December 2025) lets results of recursive calls feed size bounds; on the same 838 programs plus 45 recursive ones it reports 583 finite bounds against 499 and 464, but still requires that recursive arguments decrease by a linear ranking function and produces no logarithmic bounds for recursion ([Lommen and Giesl](https://arxiv.org/pdf/2512.18851)).
- **Competition.** TermComp 2025 ran its final round on September 3 to 4, 2025, alongside WST 2025, with complexity categories next to termination ones; organizers suggested returning to a 300-second timeout in 2026 ([TermComp 2025](https://termination-portal.org/wiki/Termination_Competition_2025)).
- **LLM guess-and-check.** LIFT (ICML 2026) has an LLM propose loop bounds and a sound validation step either confirm termination or refute the bound by violation analysis; the abstract reports it "significantly outperforms existing termination verification tools" ([Gong, Huang, He](https://proceedings.mlr.press/v306/gong26e.html)). RAINFALL (2026) treats ranking-function synthesis as constrained code completion with UAutomizer as checker and reports 333 of 358 benchmark programs proved, against 314 for the best non-LLM baseline it compared, 346 when combined with PROTON ([Li et al.](https://arxiv.org/pdf/2610.35523)). In both, the LLM only guesses; soundness still comes from a checker, the same division of labor seL4 used with guessed invariants.
- **Compilers.** LLVM's development docs (LLVM 24) list predicated versions of the constant- and symbolic-maximum queries next to the exact one, so a loop's maximum can be used under runtime-checked assumptions as well ([LLVM ScalarEvolution](https://llvm.org/doxygen/classllvm_1_1ScalarEvolution-members.html)).
- **Industry WCET.** aiT's public material still describes automatic loop-bound recognition with optional annotations for loop and recursion bounds ([AbsInt](https://www.absint.com/ait/features.htm)); the pipeline around it is in [[Worst-Case Execution Time Analysis#Where It Is Now|the WCET note]].

---

## ***Trade-offs & Open Problems***

---

*Every method trades how many loops it handles against cost and tightness, and soundness depends on details (wraparound, heap shape, compiler transformations) that are easy to get wrong.*

| Method | Handles | Misses | Cost | Gives |
|---|---|---|---|---|
| Closed forms (SCEV, Healy) | Counted loops, affine nests | Wrap, geometric, heap, data exits | Very low | Exact or max per entry |
| Abstract execution (SWEET) | Most loops with integer state | Huge counts, path explosion | Grows with the count | Tight min and max, infeasible paths |
| Interval AI + polytopes (WCC) | Affine loops, nests | Pointers, structs, non-constant steps | Low to moderate | Exact counts and totals |
| Ranking functions + size bounds (KoAT) | Integer programs, some non-linear, recursion | Heap, floats, non-decreasing recursion | Solver calls | Symbolic, whole-program |
| Counters and difference constraints (SPEED, Loopus) | Imperative code, amortized patterns | Path-sensitive or global facts | Low (Loopus) | Symbolic, amortized |
| Resource types (RAML, C4B) | Functional data, C with intervals | Undecidable cases, much mutation | LP solving | Certified polynomial bounds |
| SMT on the binary (seL4) | Everything in one verified kernel | Code without a proof chain | High, one-time | Constant bounds, no trust gap |

- **Soundness lives in the details.** The stride loop shows how one type changes the answer from "(n−1)/3" to no answer at all; an analysis that ignores wraparound is unsound, and one that respects it gives up on loops a human can see are fine. Facts lost or changed by compilation (unrolling, rotation, fusion) must be carried or recomputed.
- **Heap-dependent loops.** List traversals, tree walks and worklists need a measure of the data structure, from shape analysis, an uninterpreted `Len`, RAML-style types or an annotation. Binary-level WCET tools mostly fall back on annotations.
- **Tightness vs speed.** Simulation is tight and slow, widening is fast and loose; ranking-function bounds can be off by the step factor; per-loop bounds multiply where amortized ones don't.
- **Context and totals.** A per-loop bound times entries over-approximates triangular and amortized nests; total bounds need summation or amortization, and per-context bounds need interprocedural analysis.
- **Annotations as a trust gap.** A wrong manual bound silently produces a wrong "safe" WCET; tools that can refute annotations, and seL4-style proofs, are the fixes, but proofs need a proof chain few systems have.
- **LLM guesses need checkers.** Neural proposals help only where a sound checker exists; how they behave on real embedded C rather than competition benchmarks is unmeasured.
- **Undecidable in the limit.** Every tool will meet loops it can't bound. Lower-bound tools such as LoAT at least tell the user when a loop genuinely has no bound.

---

## ***Resources***

---

*Primary papers for each technique, then the 2025 and 2026 work, then the demo's setup.*

**WCET loop analysis**

- Christopher Healy, Mikael Sjödin, Viresh Rustagi, David Whalley, Robert van Engelen, [Supporting Timing Analysis by Automatic Bounding of Loop Iterations (Real-Time Systems, 2000; extends RTAS 1998)](https://www.es.mdu.se/pdf_publications/152.pdf).
- Jan Gustafsson, Andreas Ermedahl, Christer Sandberg, Björn Lisper, [Automatic Derivation of Loop Bounds and Infeasible Paths for WCET Analysis Using Abstract Execution (RTSS 2006)](https://www.es.mdu.se/pdf_publications/995.pdf).
- Paul Lokuciejewski, Daniel Cordes, Heiko Falk, Peter Marwedel, [A Fast and Precise Static Loop Analysis Based on Abstract Interpretation, Program Slicing and Polytope Models (CGO 2009)](https://ls12-www.cs.tu-dortmund.de/daes/media/documents/publications/downloads/2009-cgo.pdf).
- Adrian Prantl, Jens Knoop, Markus Schordan, Markus Triska, [Constraint Solving for High-Level WCET Analysis (arXiv 2009)](https://ar5iv.labs.arxiv.org/html/0903.2251).
- Thomas Sewell, Felix Kam, Gernot Heiser, [Complete, High-Assurance Determination of Loop Bounds and Infeasible Paths for WCET Analysis (RTAS 2016)](https://www.sel4.systems/Research/pdfs/complete-high-assurance-determination.pdf).
- AbsInt, [aiT features](https://www.absint.com/ait/features.htm).

**Complexity and resource analysis**

- Sumit Gulwani, Krishna Mehra, Trishul Chilimbi, [SPEED: Precise and Efficient Static Estimation of Program Computational Complexity (POPL 2009)](https://microsoft.com/en-us/research/wp-content/uploads/2016/02/popl09_speed.pdf).
- Moritz Sinn, Florian Zuleger, Helmut Veith, [Difference Constraints: An adequate Abstraction for Complexity Analysis of Imperative Programs (FMCAD 2015)](https://ar5iv.labs.arxiv.org/html/1508.04958).
- Jan Hoffmann, Ankush Das, Shu-Chun Weng, [Towards Automatic Resource Bound Analysis for OCaml (POPL 2017)](https://arxiv.org/pdf/1611.00692).
- Quentin Carbonneaux, Jan Hoffmann, Zhong Shao, [Compositional Certified Resource Bounds (PLDI 2015)](https://flint.cs.yale.edu/publications/ccrb.html).
- [COSTA: COSt and Termination Analyzer for Java Bytecode](https://costa.fdi.ucm.es/costa/about.php).
- Roberto Bagnara, Fred Mesnard, Andrea Pescetti, Enea Zaffanella, [The Automatic Synthesis of Linear Ranking Functions: The Complete Unabridged Version](https://ar5iv.arxiv.org/html/1004.0944) (compares Podelski and Rybalchenko's method with Sohn and Van Gelder's).

**2025 and 2026**

- Nils Lommen, Éléanore Meyer, Jürgen Giesl, [KoAT: Automatic Complexity and Termination Analysis of Integer Programs (arXiv, June 2026)](https://arxiv.org/abs/2606.28542).
- Nils Lommen, Jürgen Giesl, [Modular Automatic Complexity Analysis of Recursive Integer Programs (arXiv, December 2025)](https://arxiv.org/pdf/2512.18851).
- [Termination Competition 2025](https://termination-portal.org/wiki/Termination_Competition_2025).
- Zan Gong, Biting Huang, Fei He, [LLM-Guided Loop Bound Generation for Program Termination Verification (ICML 2026)](https://proceedings.mlr.press/v306/gong26e.html).
- Rongkang Li et al., [Ranking Function Generation with LLMs for Termination (arXiv 2026)](https://arxiv.org/pdf/2610.35523).
- [LLVM ScalarEvolution class members (LLVM 24 development docs)](https://llvm.org/doxygen/classllvm_1_1ScalarEvolution-members.html).

**Demos in this note** were run December 12, 2026: the SCEV table with Ubuntu Clang 18.1.3 (`clang -O2 -fno-unroll-loops -fno-vectorize -fno-slp-vectorize -S -emit-llvm`, then `opt -passes='print<scalar-evolution>'`); the abstract-execution sketch with Python 3, written for this note to reproduce the paper's Figure 1 example. The amortized `while (r > 0)` loop is an illustration written for this note, not taken from the Loopus paper. Li and Malik (1995) are cited through the vault's WCET note; Floyd (1967) through the Hoare logic note. The Loopus paper's evaluation section and the end of the RAML and Lommen-Giesl papers were not read (text cut at about 100,000 characters); LIFT was read by abstract only; the Podelski and Rybalchenko paper itself was not read, only Bagnara et al.'s account of it. COSTA's PUBS solver internals and C4B's interval potentials come from background knowledge and the paper's abstract rather than a full reading.

---

## ***Related Notes***

---

*Where loop bounds come from, who consumes them, and the proof techniques they share.*

- [[Ehrhart Polynomials and Counting Integer Points]]: exact parametric iteration counts for affine nests, the polytope path WCC uses.
- [[Worst-Case Execution Time Analysis]]: the main consumer; IPET turns these bounds into linear constraints.
- [[Single-Path Code and Time-Predictable Compilation]] and [[Cache Partitioning and Memory Bandwidth Regulation]]: transformations whose correctness or sizing depends on the bounds.
- [[Static Stack Usage Analysis]]: the memory twin, with the same need for recursion bounds and the same annotation problem.
- [[Loop Optimizations]] and [[Vectorization]]: Scalar Evolution, trip counts and the polyhedral view of iteration spaces.
- [[Bounds Check Elimination]]: another client of SCEV's maximum counts and ranges.
- [[Abstract Interpretation]] and [[Dataflow Analysis]]: intervals, widening and why bound analysis avoids it.
- [[Loop Invariants and Hoare Logic]] and [[Termination Analysis and Ranking Functions]]: variants, ranking functions and total correctness.
- [[Undefined Behavior and Compiler Semantics]]: why `int` loops get counts that `unsigned` loops don't.
- [[Loop-Nesting Forests]], [[Irreducible Control Flow]] and [[SSA Form]]: finding the loops and their induction variables in the first place.
- [[Translation Validation]] and [[Microkernels and seL4]]: the proof chain seL4's bounds ride on.
- [[Symbolic Execution]]: the path-feasibility checks behind infeasible-path facts.
- [[Amortized Resource Analysis]]: the full story of RAML, C4B and their successors, with the potential method worked by hand.
- [[Linear and Uniqueness Types]] and [[Effect Types]]: other type systems that track resources.
- [[Well-Structured Transition Systems]]: well-quasi-order termination arguments and the length function theorems that turn them into (very large) bounds.
- [[Division by Constants and Strength Reduction]]: HotSpot wants fast unsigned division by constants to compute trip counts.
