---
tags:
  - compilers
  - foundations
  - program-analysis
  - control-flow-analysis
  - 0cfa
  - k-cfa
  - m-cfa
  - abstract-interpretation
  - functional-programming
  - scheme
  - mlton
  - smlnj
  - datalog
status: complete
sources:
  - https://khoury.northeastern.edu/~shivers/papers/pldi88.pdf
  - https://khoury.northeastern.edu/~shivers/papers/cfa-retro.pdf
  - https://bibtex.github.io/ICALP-1981-Jones.html
  - https://www.brics.dk/RS/07/18/BRICS-RS-07-18.pdf
  - https://matt.might.net/articles/implementation-of-kcfa-and-0cfa/
  - https://arxiv.org/pdf/1311.5810
  - https://arxiv.org/pdf/1311.5825
  - https://arxiv.org/pdf/1311.4231
  - https://arxiv.org/abs/1007.4446v2
  - https://arxiv.org/pdf/1102.3676
  - https://arxiv.org/pdf/1007.4268
  - https://arxiv.org/pdf/1507.03137
  - https://arxiv.org/abs/1707.04755
  - https://khoury.northeastern.edu/~shivers/papers/gcfa.pdf
  - https://bibtex.github.io/POPL-1996-Ashley.html
  - https://arxiv.org/pdf/2107.12909
  - https://arxiv.org/html/2411.14330v2
  - https://kimball.germane.net/kang-2026-demand-on-demand.pdf
  - https://kimball.germane.net/whiting-2026-hmcfa.pdf
  - https://pldi26.sigplan.org/details/pldi-2026-papers/19/Flow-Analysis-Based-Closure-Optimization
  - https://scispace.com/pdf/flow-directed-closure-conversion-for-typed-languages-ywnlqyc9vg.pdf
  - https://mlton.sourceforge.io/ClosureConvert
  - https://engineering.purdue.edu/~qobi/papers/fdlcc.pdf
  - https://cs.au.dk/~amoeller/papers/approx
  - https://www.github.com/cs-au-dk/jelly
  - https://arxiv.org/pdf/2410.00603
created: 2026-11-28
updated: 2026-12-19
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What the Analysis Answers|What the Analysis Answers]]
    - [[#0CFA as Set Constraints|0CFA as Set Constraints]]
    - [[#Contexts and Polyvariance|Contexts and Polyvariance]]
    - [[#Why Environments Make It Hard|Why Environments Make It Hard]]
    - [[#The Return-Flow Problem|The Return-Flow Problem]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Worked Example - 0CFA Versus 1CFA|Worked Example - 0CFA Versus 1CFA]]
    - [[#Solving 0CFA With a Worklist|Solving 0CFA With a Worklist]]
    - [[#k-CFA as an Abstract Machine|k-CFA as an Abstract Machine]]
    - [[#The k-CFA Paradox and m-CFA|The k-CFA Paradox and m-CFA]]
    - [[#Matching Calls and Returns|Matching Calls and Returns]]
    - [[#Sharper and Cheaper - Garbage, Counting and Demand|Sharper and Cheaper - Garbage, Counting and Demand]]
    - [[#CFA in Datalog|CFA in Datalog]]
    - [[#What Compilers Do With the Answer|What Compilers Do With the Answer]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*In a higher-order language, the call `(f x)` does not say which function runs: that depends on which closure reached `f`. Control-flow analysis (CFA) answers that question at compile time, conservatively, and almost every optimization of functional code (inlining, closure conversion, defunctionalization, constant propagation across calls) is only as good as that answer.*

- **The question.** "A control-flow analysis approximates at compile time which functions may be applied at run time" ([Midtgaard survey](https://www.brics.dk/RS/07/18/BRICS-RS-07-18.pdf)). Jones named and posed it for the λ-calculus in 1981 ([ICALP 1981](https://bibtex.github.io/ICALP-1981-Jones.html)); Shivers made it a compiler technique for Scheme in 1988 and defined the k-CFA hierarchy ([PLDI 1988](https://khoury.northeastern.edu/~shivers/papers/pldi88.pdf)).
- **0CFA is cheap enough to ship.** It is one set of λs per variable and expression, solvable in cubic time, and complete for polynomial time ([Van Horn and Mairson](https://arxiv.org/pdf/1311.5825)). MLton's whole-program closure conversion is built on it ([Cejtin, Jagannathan, Weeks, ESOP 2000](https://scispace.com/pdf/flow-directed-closure-conversion-for-typed-languages-ywnlqyc9vg.pdf)).
- **k-CFA is more precise and much dearer.** Distinguishing calls by their last *k* call sites is EXPTIME-complete for every k ≥ 1 ([Van Horn and Mairson, ICFP 2008](https://arxiv.org/pdf/1311.5810)), because closures capture environments and the number of abstract environments explodes. The same analysis is polynomial for object-oriented programs; m-CFA borrows that trick to get a polynomial hierarchy for functional ones ([Might, Smaragdakis, Van Horn, PLDI 2010](https://arxiv.org/pdf/1311.4231)).
- **Modern CFA is derived, not hand-designed.** Abstracting Abstract Machines turns an ordinary interpreter into an analysis, where the choice of address allocator *is* the choice of 0CFA, k-CFA or m-CFA ([Van Horn and Might](https://arxiv.org/abs/1007.4446v2)), and pushdown variants match calls with returns exactly, in P4F's case at no extra asymptotic cost ([Gilray et al., POPL 2016](https://arxiv.org/pdf/1507.03137)).
- **As of November 2026:** CFA drives SML/NJ's new safe-for-space closure converter ([Reppy, Shivers, Zhong, PLDI 2026](https://pldi26.sigplan.org/details/pldi-2026-papers/19/Flow-Analysis-Based-Closure-Optimization)); ICFP 2026 added a demand-on-demand CFA that explores 86–91% fewer configurations than k-CFA ([Kang and Germane](https://kimball.germane.net/kang-2026-demand-on-demand.pdf)) and the first practical big-step CFA for effect handlers ([Whiting and Germane](https://kimball.germane.net/whiting-2026-hmcfa.pdf)); and static call-graph tools still beat LLMs at the same job ([Venkatesh et al.](https://arxiv.org/pdf/2410.00603)).

## ***The Problem***
---
*In C, a direct call names its target, so the [[Call Graph Construction|call graph]] falls out of the syntax. In a language with first-class functions, control flow depends on data flow and data flow depends on control flow, so neither can be computed first.*

Look at one line of ML or Scheme:

```scheme
(define (twice f x) (f (f x)))
```

What does `(f x)` call? Nothing in `twice` says. It depends on every caller of `twice`, and on every place those callers got their function arguments from, which may be the return value of yet another call through yet another unknown function. Shivers's way of putting it: once a program is in [[CPS and ANF|CPS]], every control construct is a call, so "the entire control-flow problem reduces simply to discovering which call sites invoke which lambdas" ([Shivers retrospective, 2003](https://khoury.northeastern.edu/~shivers/papers/cfa-retro.pdf)).

Without that answer a compiler is stuck at every unknown call:

| Optimization | What it needs from CFA |
|---|---|
| [[Classic Optimizations\|Inlining]] | A call site with exactly one possible λ, plus proof that the λ's free variables mean the same thing at the call site |
| [[Closure Conversion and Defunctionalization\|Closure conversion]] | Which λs can reach each call site, to pick closure layouts, share environments, or pass free variables in registers |
| Defunctionalization | The set of λs per call site, so `apply` dispatches over a few cases instead of all of them |
| Constant propagation across calls | Which callee receives which argument values, so [[Dataflow Analysis]] can run interprocedurally |
| Dead-code elimination | Which λs are ever called at all |
| Devirtualization in OO code | Which method bodies a virtual call can reach (the same problem with objects instead of closures; see [[Pointer and Alias Analysis]]) |

A [[JIT Compilation|JIT]] sidesteps the problem by watching the program run and recording observed call targets in [[Inline Caches and Code Patching|inline caches]]. An ahead-of-time compiler has no runs to watch, so it has to compute a sound over-approximation instead: a set of λs that is guaranteed to include every λ that could ever be called there.

## ***Foundations***
---
*Five ideas carry the rest: what the analysis computes, the inclusion constraints that define 0CFA, contexts that buy precision, environments that make contexts expensive, and the call/return matching that finite-state analyses get wrong.*

### What the Analysis Answers

*CFA maps program points to sets of abstract closures. Soundness means the sets are never too small; precision means they are not much too big.*

Label every λ and every expression in the program. CFA computes two maps:

- an **abstract cache** $\hat{C}$: for each expression label ℓ, the set of λs whose closures the expression may evaluate to;
- an **abstract environment** $\hat{r}$: for each variable x, the set of λs whose closures x may be bound to.

An answer is **sound** if every closure that appears at a point in any real run is in that point's set. It is allowed to contain λs that never really arrive: "CFAs compute conservative over-approximations" ([Might, k-CFA article](https://matt.might.net/articles/implementation-of-kcfa-and-0cfa/)). Every extra λ is a lost optimization, and, as the complexity results below show, extra λs tend to breed more extra λs.

### 0CFA as Set Constraints

*0CFA keeps one set per variable and per expression, regardless of who called. It can be written as three inclusion rules and solved by growing sets until nothing changes.*

Following Palsberg's constraint formulation, as surveyed by [Midtgaard](https://www.brics.dk/RS/07/18/BRICS-RS-07-18.pdf), the program generates constraints and a solver finds the least solution:

$$
\begin{aligned}
&\text{(abstraction)} && (\lambda x.\, e_0)^{\ell} \;\Rightarrow\; \lambda x.e_0 \in \hat{C}(\ell) \\
&\text{(variable)} && x^{\ell} \;\Rightarrow\; \hat{r}(x) \subseteq \hat{C}(\ell) \\
&\text{(application)} && (e_1^{\ell_1}\; e_2^{\ell_2})^{\ell} \;\Rightarrow\; \forall\, (\lambda y.\, e_0^{\ell_0}) \in \hat{C}(\ell_1):\;\; \hat{C}(\ell_2) \subseteq \hat{r}(y) \;\wedge\; \hat{C}(\ell_0) \subseteq \hat{C}(\ell)
\end{aligned}
$$

In plain English: a λ expression evaluates to itself; a variable reference evaluates to whatever the variable may hold; and at a call, for every λ that might be in operator position, the argument flows into that λ's parameter and the λ's body result flows out as the call's result. The third rule is *conditional*: it only fires once a λ shows up in $\hat{C}(\ell_1)$, which is exactly the "control depends on data" loop from [[#The Problem|The Problem]], resolved by iterating to a fixed point.

This is an inclusion-based (subset-based) analysis; replacing ⊆ with = gives a unification-based analysis such as Henglein's simple closure analysis, which runs in almost linear time ([Midtgaard](https://www.brics.dk/RS/07/18/BRICS-RS-07-18.pdf); [Van Horn and Mairson](https://arxiv.org/pdf/1311.5825)). The same split exists for pointers: Andersen versus Steensgaard in [[Pointer and Alias Analysis]].

With *n* program points, each set has at most *n* members and each application can propagate each λ along each edge, which is where the classic **cubic** bound comes from. Nobody has beaten it in general: Van Horn and Mairson quote the cubic procedure as one that "has not been improved since its discovery in 1968", and Heintze and McAllester showed the problem is 2NPDA-hard (LICS 1997), with linear-time algorithms only when type size is bounded (PLDI 1997) ([Van Horn and Mairson](https://arxiv.org/pdf/1311.5825)).

### Contexts and Polyvariance

*0CFA is monovariant: one answer per variable, merged across all calls. Polyvariant analyses split a variable's binding by context so that unrelated calls stop polluting each other.*

The fix for merging is to bind each variable not once but once per **context**. How a context is chosen defines the analysis:

| Analysis | A context is… | Lineage |
|---|---|---|
| **0CFA** | nothing (one binding per variable) | Shivers 1988 |
| **k-CFA** | the last *k* call sites executed | Shivers 1988, 1991 |
| **Polymorphic splitting** | the `let`-bound occurrence a polymorphic function was used at | Wright and Jagannathan |
| **m-CFA** | the top *m* stack frames | Might, Smaragdakis, Van Horn 2010 |
| **k-object-sensitivity** | the allocation sites of the receiver object and its creators | OO points-to analysis (see [[Pointer and Alias Analysis]]) |
| **H(h, m)** | handler context plus call stack, for effect handlers | Whiting and Germane 2026 |

In Might's implementation, polyvariance comes down to two functions: `tick` pushes the current call's label onto the time and truncates it to *k*, and `alloc` makes an address from the variable plus that time; "k-CFA improves the precision of the flow analysis by considering *in what context* a value flows to an expression" ([Might](https://matt.might.net/articles/implementation-of-kcfa-and-0cfa/)). Set *k* = 0 and every binding of `x` shares one address: that is 0CFA.

### Why Environments Make It Hard

*A closure is a λ plus an environment. In k-CFA the environment maps each free variable to its own context, so the number of distinct abstract closures for one λ can be exponential.*

In a first-order language, a context-sensitive analysis needs only the context of the current call. In a higher-order one, a closure created deep inside one call chain can be invoked from a completely different one, and its free variables still refer to bindings made in the creating chain. So k-CFA's abstract closure pairs a λ with a contour environment that gives *each* free variable its own context. With k > 0 and *f* free variables, the number of possible environments grows like (contexts)^f. Van Horn and Mairson exploit exactly this to encode an exponential-time Turing machine's configurations into closures ([ICFP 2008](https://arxiv.org/pdf/1311.5810)).

Shivers also identified "the environment problem": once infinitely many concrete environments are folded into finitely many abstract ones, you can no longer tell whether two closures of the same λ saw the *same* binding of a free variable, which is what inlining a closure body at a call site needs to know ([retrospective](https://khoury.northeastern.edu/~shivers/papers/cfa-retro.pdf)). Answering it took a separate line of work, environment analysis, that still shows up in the 2026 papers below.

### The Return-Flow Problem

*Finite-state CFAs forget which call a return belongs to, so values returned to one caller leak into every other caller of the same function.*

In CPS the return point is a continuation argument, and continuations are values like any other. 0CFA merges all continuations passed to `id` into one set, so a value returned from one call of `id` flows to every continuation that ever reached `id`. CFA2's authors put it bluntly: "Call/return mismatch introduces precision-degrading spurious control-flow paths" ([Vardoulakis and Shivers](https://arxiv.org/pdf/1102.3676)). First-order interprocedural dataflow solved the same problem with summaries and graph reachability ([[Dataflow Analysis#Interprocedural Analysis|IFDS]]); higher-order CFA did not get an equivalent until 2010, because the stack is not syntactically visible once functions are values. The pushdown analyses in [[#Matching Calls and Returns|Matching Calls and Returns]] are the answer.

## ***How We Got Here***
---
*From a semantics question in the 1970s and 1980s, to Shivers's Scheme compiler analysis, to complexity theory in the 2000s, to analyses derived mechanically from abstract machines and run in Datalog.*

```mermaid
timeline
    title Control-flow analysis for higher-order programs
    1981 : Jones, flow analysis of lambda expressions
    1988 : Shivers, CFA in Scheme (0CFA, k-CFA); Sestoft, closure analysis
    1991 : Shivers thesis, reflow analysis
    1995 : Palsberg, constraint formulation
    1996 : Ashley and Dybvig, sub-0CFA
    1997 : Heintze and McAllester, cubic bottleneck and linear-time subtransitive CFA
    2000 : MLton, flow-directed closure conversion
    2006 : Might and Shivers, abstract GC and counting
    2008 : k-CFA is EXPTIME-complete
    2010 : m-CFA; Abstracting Abstract Machines; CFA2; PDCFA
    2016 : P4F, pushdown precision for free
    2017 : Abstracting Definitional Interpreters
    2021 : CFA in Datalog
    2026 : Flow-based closure optimization in SML/NJ; demand-on-demand CFA; CFA for effect handlers
```

- **Naming the problem (1969–1981).** Reynolds analysed LISP data in 1969 and Jones and Muchnick structured data in 1979; Jones's 1981 work on λ-expressions introduced the term "control-flow analysis" ([Midtgaard](https://www.brics.dk/RS/07/18/BRICS-RS-07-18.pdf); [Jones, ICALP 1981](https://bibtex.github.io/ICALP-1981-Jones.html)).
- **Shivers and the k-CFA hierarchy (1988–1991).** Shivers's PLDI 1988 paper defined CFA for Scheme over a CPS intermediate representation and introduced 0CFA and the k-CFA family ([PLDI 1988](https://khoury.northeastern.edu/~shivers/papers/pldi88.pdf)). At the same time Sestoft developed a closure analysis in his 1988 master's thesis, which Bondorf later simplified for the Similix partial evaluator ([Midtgaard](https://www.brics.dk/RS/07/18/BRICS-RS-07-18.pdf)). Shivers's 1991 thesis added *reflow analysis* for the environment problem; looking back in 2003 he wrote, "This is a thread that has not been picked up—a lesson abandoned" ([retrospective](https://khoury.northeastern.edu/~shivers/papers/cfa-retro.pdf)).
- **Reformulation and cost-cutting (1990s).** Palsberg gave the constraint formulation, Heintze set-based analysis, and Nielson, Nielson and Hankin's 1999 *Principles of Program Analysis* made "flow logic" the textbook form ([Midtgaard](https://www.brics.dk/RS/07/18/BRICS-RS-07-18.pdf)). Because any k > 0 became intractably slow on large programs, Wright and Jagannathan's polymorphic splitting, Heintze and McAllester's on-demand analysis and Ashley's widening-based coarsening all tried to tame it ([retrospective](https://khoury.northeastern.edu/~shivers/papers/cfa-retro.pdf); [Ashley and Dybvig, POPL 1996](https://bibtex.github.io/POPL-1996-Ashley.html)).
- **Into production (2000).** MLton made 0CFA the backbone of whole-program defunctionalization ([Cejtin et al.](https://scispace.com/pdf/flow-directed-closure-conversion-for-typed-languages-ywnlqyc9vg.pdf)); Siskind's Stalin used whole-program flow analysis to strip closures down ([Siskind](https://engineering.purdue.edu/~qobi/papers/fdlcc.pdf)).
- **Complexity settles it (2007–2008).** Van Horn and Mairson showed 0CFA is PTIME-complete (so it cannot be made fast in parallel or log-space without collapsing complexity classes) and k-CFA is EXPTIME-complete for every k ≥ 1 ([PTIME](https://arxiv.org/pdf/1311.5825); [EXPTIME](https://arxiv.org/pdf/1311.5810)).
- **The 2010 burst.** In one year: m-CFA resolved why the same analysis is polynomial for Java ([PLDI 2010](https://arxiv.org/pdf/1311.4231)); Abstracting Abstract Machines gave a recipe for deriving analyses from machines ([Van Horn and Might](https://arxiv.org/abs/1007.4446v2)); CFA2 and PDCFA matched calls with returns ([CFA2](https://arxiv.org/pdf/1102.3676); [PDCFA](https://arxiv.org/pdf/1007.4268)).
- **Engineering the derived analyses (2016–2026).** P4F made pushdown precision cheap ([POPL 2016](https://arxiv.org/pdf/1507.03137)); Abstracting Definitional Interpreters derived analyses from big-step interpreters ([ICFP 2017](https://arxiv.org/abs/1707.04755)); Datalog engines started running CFA as queries ([Silverman et al.](https://arxiv.org/pdf/2107.12909); [Gilray et al., PVLDB 2024](https://arxiv.org/html/2411.14330v2)).

## ***How It Works***
---
*Run 0CFA and 1CFA by hand on a five-line program, solve 0CFA with a worklist, then see how modern analyses are derived from abstract machines, why that costs exponential time, and how m-CFA, pushdown analyses, demand-driven analysis and Datalog tame it.*

### Worked Example - 0CFA Versus 1CFA

*The identity function called twice with different λs is the smallest program that shows why contexts matter.*

This is the direct-style version of the example Might uses ([article](https://matt.might.net/articles/implementation-of-kcfa-and-0cfa/)), with the call sites labelled:

```scheme
(let* ((id (lambda (x) x))
       (a  (id (lambda (z) z)))     ; call site c1
       (b  (id (lambda (y) y))))    ; call site c2
  (b 3))                            ; call site c3: which λ runs?
```

**0CFA.** There is one `x`. Call c1 puts `λz` in it, call c2 puts `λy` in it, and the body of `id` returns `x`, so both calls return both λs:

| Set | 0CFA result |
|---|---|
| $\hat{r}(x)$ | {λz, λy} |
| $\hat{r}(a)$ | {λz, λy} |
| $\hat{r}(b)$ | {λz, λy} |
| targets of c3 | {λz, λy}: unknown call, no inlining |

**1CFA.** `x` gets one address per calling context: `x@c1` and `x@c2`. Each call's return flows only back to its own continuation (here the contexts are enough to keep the two returns apart):

| Set | 1CFA result |
|---|---|
| $\hat{r}(x@c1)$ | {λz} |
| $\hat{r}(x@c2)$ | {λy} |
| $\hat{r}(b)$ | {λy} |
| targets of c3 | {λy}: known call, inline to `3` |

One level of context turned an unknown call into a constant. Wrap `id` in another helper and 1CFA merges again (both calls of `id` now come from the same site inside the helper), which is why *k* keeps creeping up and why the cost does with it.

### Solving 0CFA With a Worklist

*Treat every set as a node, every inclusion as an edge, and push new λs along edges until nothing changes. Conditional constraints add edges as λs arrive.*

```text
for each λ at label ℓ:          add λ to C[ℓ]; push ℓ
for each var x at label ℓ:      add edge r[x] → C[ℓ]
while worklist not empty:
    node := pop()
    for each edge node → dst:   if C[dst] grows: push dst
    for each call (e1^ℓ1 e2^ℓ2)^ℓ whose operator is node:
        for each new λy.e0^ℓ0 in C[ℓ1]:          # conditional rule fires
            add edge C[ℓ2] → r[y];  add edge C[ℓ0] → C[ℓ]
            propagate along the two new edges
```

Each set only grows and has at most *n* members, so the loop terminates; with *O(n)* sets, *O(n²)* edges and up to *n* λs pushed across each, the total is *O(n³)*, the cubic bound from [[#0CFA as Set Constraints|0CFA as Set Constraints]]. This is the same least-fixed-point, monotone-framework machinery as [[Dataflow Analysis]], with a lattice of λ-sets ordered by ⊆.

### k-CFA as an Abstract Machine

*Abstracting Abstract Machines: take a concrete machine, move every recursive structure into a store, bound the store's addresses, and the finite machine you get is a sound, terminating analysis.*

Shivers defined 0CFA as a non-standard abstract denotational semantics ([retrospective](https://khoury.northeastern.edu/~shivers/papers/cfa-retro.pdf)). Today the usual route is operational. Might's k-CFA is a small-step interpreter that "looks suspiciously like an ordinary (if non-deterministic) Scheme interpreter", whose state is `(call, benv, store, time)`, where `benv` maps variables to addresses, the store maps addresses to *sets* of closures, and `time` is the last *k* call labels ([Might](https://matt.might.net/articles/implementation-of-kcfa-and-0cfa/)). Van Horn and Might generalized this into a "derivational approach to abstract interpretation" and applied it to the CEK machine, a lazy Krivine machine and others ([AAM](https://arxiv.org/abs/1007.4446v2)).

```mermaid
flowchart LR
    A["Concrete machine<br/>(e.g. CEK: control, environment, continuation)"] --> B["Store-allocate bindings<br/>and continuations"]
    B --> C["Bound the addresses:<br/>alloc returns finitely many"]
    C --> D["Store holds sets;<br/>writes join, reads branch"]
    D --> E["Explore reachable states<br/>to a fixed point"]
    E --> F["Summarize: call site to set of λs"]
    C -. "alloc = var" .-> G["0CFA"]
    C -. "alloc = var + last k calls" .-> H["k-CFA"]
    C -. "alloc = var + top m frames" .-> I["m-CFA"]
```

Reading the diagram: the analysis designer's main decision is the allocator in box C. Everything else is mechanical, which is why the same recipe has been reused for laziness, stack inspection, exceptions and first-class continuations ([AAM](https://arxiv.org/abs/1007.4446v2)), and in 2026 for effect handlers ([Whiting and Germane](https://kimball.germane.net/whiting-2026-hmcfa.pdf)). It also connects CFA to [[Abstract Interpretation]]: "an abstract interpreter simulates all possible (and, necessarily, some impossible) executions of the program" ([Might](https://matt.might.net/articles/implementation-of-kcfa-and-0cfa/)).

### The k-CFA Paradox and m-CFA

*k-CFA is exponential on functional programs but polynomial on Java. The difference is how environments are built: objects bind all their fields at one place, closures do not.*

Bravenboer and Smaragdakis's Datalog k-CFA for Java runs in polynomial time, yet Van Horn and Mairson proved k-CFA EXPTIME-complete. Might, Smaragdakis and Van Horn resolved the paradox: the specification is the same, but an object's fields are all bound by one constructor in one context, so its environment is one base address; a closure's free variables can each be bound in a different context ([PLDI 2010](https://arxiv.org/pdf/1311.4231)).

m-CFA applies the object trick to closures:

- **Flat closures.** Copy free-variable values into the closure, as a flat [[Closure Conversion and Defunctionalization|closure conversion]] would. Under abstraction a flat closure behaves like an object: one context for all its variables.
- **Top-m frames, not last-k calls.** The context is the top *m* stack frames, and a return restores the caller's context. Last-k call strings run out quickly inside recursion; top-m frames keep bindings apart.

The numbers from the paper: on worst-case programs k = 1 exceeded an hour at 447 terms while m = 1 took 3 seconds; on real programs m = 1 found as many inlinable call sites as k = 1 (136 for `scm2c`) and was usually as fast or faster (143 s versus 179 s on `scm2c`). The authors report that the feasible range of context-sensitive functional analysis grew by two to three orders of magnitude ([PLDI 2010](https://arxiv.org/pdf/1311.4231)).

The same paper also confirms Van Horn and Mairson's counter-intuitive point that precision can *reduce* cost: "imprecision reinforces itself during a flow analysis through an ever-worsening feedback loop" ([ICFP 2008](https://arxiv.org/pdf/1311.5810)). Spurious λs at one call create spurious calls, which create more spurious λs.

### Matching Calls and Returns

*Finite-state analyses merge returns. Pushdown analyses model the stack as a stack, so each return goes back to its own caller. The history is about getting that precision without paying for it.*

| Analysis | Idea | Cost | Source |
|---|---|---|---|
| **CFA2** (2010) | Pushdown model of CPS programs; stack-allocated bindings for most variables, heap for escaping ones; procedure summaries in the style of Sharir and Pnueli | In EXPTIME; more precise than 0CFA and 1CFA on 9 benchmarks, visiting fewer states than 1CFA in 8 of 9 | [Vardoulakis and Shivers](https://arxiv.org/pdf/1102.3676) |
| **PDCFA** (2010) | Pushdown CFA via a Dyck state graph, a pushdown system cut down to its reachable control states | O(n⁶) for monovariant pushdown 0CFA | [Earl, Might, Van Horn](https://arxiv.org/pdf/1007.4268); [P4F](https://arxiv.org/pdf/1507.03137) |
| **P4F** (2016) | Allocate each continuation's address from the callee's entry expression and environment | "perfect call-stack precision at no asymptotic cost"; monovariant case O(n³), same as 0CFA | [Gilray et al., POPL 2016](https://arxiv.org/pdf/1507.03137) |
| **ADI** (2017) | Write the analysis as a big-step definitional interpreter; the metalanguage's own call stack supplies call/return matching | Depends on the interpreter's abstraction | [Darais et al., ICFP 2017](https://arxiv.org/abs/1707.04755) |

P4F's trick fits in one line of the [[#k-CFA as an Abstract Machine|AAM]] recipe: "We allocate a continuation based only on the expression and environment at the entry point" ([P4F](https://arxiv.org/pdf/1507.03137)). Every state in a function body shares that continuation address, and different callers that reach the same entry in different environments get different addresses, so returns stop merging. The [[#Worked Example - 0CFA Versus 1CFA|worked example]]'s 1CFA table assumed exactly this kind of return precision.

### Sharper and Cheaper - Garbage, Counting and Demand

*Two orthogonal levers: throw away abstract bindings that are dead before they merge, and analyse only what a client actually asks about.*

- **Abstract garbage collection and counting (ΓCFA, 2006).** Before joining states, drop store entries unreachable from the current state, so dead bindings stop polluting live ones; and count how many concrete addresses an abstract address stands for, so a count of one licenses must-alias reasoning ([Might and Shivers, ICFP 2006](https://khoury.northeastern.edu/~shivers/papers/gcfa.pdf)). Counting is what environment analysis, and therefore safe inlining of closures with free variables, needs.
- **Demand-driven CFA.** Analyse "only in response to a specific request, rather than exhaustively over the entire program". Plain demand CFA is flow-insensitive, with no store and no memoization ([Kang and Germane, ICFP 2026](https://kimball.germane.net/kang-2026-demand-on-demand.pdf)).
- **Demand-on-demand CFA (DoDCFA, 2026).** An exhaustive analysis with a store that dispatches a demand query only when it meets an unknown reference; the store supports abstract counting for must-alias checks used to decide safe inlining. Against k-CFA it explores "86–91% fewer configurations" while "discovering 13–28% more inlinable call sites", mostly finishing in single-digit milliseconds where several k-CFA runs timed out ([Kang and Germane](https://kimball.germane.net/kang-2026-demand-on-demand.pdf)).

### CFA in Datalog

*AAM-style CFA is a set of monotone rules over relations, which is exactly what Datalog engines are built to evaluate.*

Silverman, Sun, Micinski and Gilray encode m-CFA over a CESK* machine in Soufflé, with algebraic data types for contexts and continuations, global stores to keep worst-case cost polynomial, and P4F-style continuation allocation ([2021](https://arxiv.org/pdf/2107.12909)). Their scaling experiments are a caution: on one term, m = 0 took about 10 minutes and 1.27 GB while m = 1 and m = 2 took under a second, the precision-is-cheaper effect again; and adding threads made it slower ("anti-scalability"), eight threads taking 47 minutes against one thread's 19. Slog, a Datalog with first-class facts, avoids Soufflé's materialized cross products: on 5-k-CFA Soufflé went from about 15 minutes to over three hours as terms grew, while Slog stayed at 2 to 4 seconds ([Gilray et al., PVLDB 2024](https://arxiv.org/html/2411.14330v2)). The same move made Java points-to analysis practical in Doop; see [[Pointer and Alias Analysis]] and, for re-running such analyses after an edit, [[Incremental Datalog and Differential Dataflow]].

### What Compilers Do With the Answer

*Three production patterns: defunctionalize the whole program, choose closure representations, and prove call sites known so they can be inlined.*

- **MLton: flow-directed defunctionalization.** Monomorphize, run a monovariant 0CFA-style analysis, make one datatype per set of λs that can reach a call site, and insert coercions where a smaller set flows into a larger one. Dynamic dispatches came to under 5% of calls ([Cejtin et al.](https://scispace.com/pdf/flow-directed-closure-conversion-for-typed-languages-ywnlqyc9vg.pdf); [MLton ClosureConvert](https://mlton.sourceforge.io/ClosureConvert)). Details in [[Closure Conversion and Defunctionalization]].
- **SML/NJ: representation choices (2026).** Shao and Appel's converter used "a weak, first-order analysis"; Reppy, Shivers and Zhong replace it with "a higher-order flow analysis to inform closure-representation decisions", sharing heap tuples of variables and spreading variables into argument registers while staying safe for space ([PLDI 2026](https://pldi26.sigplan.org/details/pldi-2026-papers/19/Flow-Analysis-Based-Closure-Optimization)).
- **Stalin: closure elimination.** Whole-program flow analysis removes code pointers and environment slots wherever the target is known ([Siskind](https://engineering.purdue.edu/~qobi/papers/fdlcc.pdf)).
- **Inlining and constant propagation.** The m-CFA, CFA2 and DoDCFA papers all measure success in inlinable call sites or constants found, because those are what a [[Classic Optimizations|middle-end]] turns into speed.

## ***Where It Is Now***
---
*As of November 2026, CFA is a mature theory with a lively engineering front: production use in ML compilers, new analyses at ICFP 2026 for demand-driven queries and effect handlers, Datalog engines built with CFA as a benchmark, and call-graph tools for dynamic languages where LLMs have not caught up.*

| Area | State, November 2026 | Source |
|---|---|---|
| **SML/NJ** | New safe-for-space closure converter driven by a higher-order flow analysis, presented at PLDI 2026 (17 June 2026); better code on average than Shao-Appel, with "significant performance gains for some benchmarks" | [PLDI 2026](https://pldi26.sigplan.org/details/pldi-2026-papers/19/Flow-Analysis-Based-Closure-Optimization) |
| **MLton** | Whole-program 0CFA-based defunctionalization still its closure strategy | [ClosureConvert](https://mlton.sourceforge.io/ClosureConvert) |
| **Demand-driven CFA** | DoDCFA (ICFP 2026, PACMPL vol. 10, August 2026): 86–91% fewer configurations and 13–28% more inlinable call sites than k-CFA on R6RS benchmarks | [Kang and Germane](https://kimball.germane.net/kang-2026-demand-on-demand.pdf) |
| **Effect handlers** | HMCFA (ICFP 2026): "the first practical control flow analysis for effect handlers based on big-step semantics", derived via ADI; on 101 benchmarks 2-kCFA timed out on 4, HMCFA on none; polynomial for fixed sensitivity, scaling to large programs left as future work | [Whiting and Germane](https://kimball.germane.net/whiting-2026-hmcfa.pdf) |
| **Datalog engines** | Slog uses m-CFA and k-CFA as headline benchmarks for first-class facts, outscaling Soufflé by large factors | [Gilray et al., PVLDB 2024](https://arxiv.org/html/2411.14330v2) |
| **JavaScript** | Jelly, Aarhus's flow-insensitive control-flow and points-to analysis for Node.js, is the baseline call-graph tool in recent studies; approximate interpretation (PLDI 2024) raised call-graph recall from 75.9% to 88.1% on 36 projects | [Jelly](https://www.github.com/cs-au-dk/jelly); [Laursen, Xu, Møller](https://cs.au.dk/~amoeller/papers/approx) |
| **LLMs versus static CFA** | Static tools "consistently outperform LLMs" on call-graph construction: PyCG 84.9% completeness versus the best LLM's 60.3% on Python micro-benchmarks; Jelly 67.4% soundness versus 42.8% on JavaScript. LLMs did better on type inference | [Venkatesh et al.](https://arxiv.org/pdf/2410.00603) |

Two trends stand out. Research CFA has moved from inventing new hierarchies to *deriving* analyses (AAM, ADI) and running them on general engines (Datalog), so a new language feature like effect handlers gets an analysis in one paper rather than a decade. And compiler use is converging on cheap analyses with good clients: monovariant or demand-driven analysis feeding closure representation and inlining, rather than high-*k* whole-program analysis.

## ***Trade-offs & Open Problems***
---
*Every CFA picks a point between precision, cost and modularity. The theory says the ideal point does not exist; the open problems are about where the practical one sits.*

- **Precision versus cost has a hard floor.** 0CFA is PTIME-complete and cubic; k-CFA is EXPTIME-complete for k ≥ 1 ([Van Horn and Mairson](https://arxiv.org/pdf/1311.5825); [ICFP 2008](https://arxiv.org/pdf/1311.5810)). m-CFA, P4F and demand-driven analysis move the practical frontier without changing those bounds.
- **More precision can be faster.** Spurious flows feed themselves, so a sharper analysis often explores fewer states (CFA2 versus 0CFA; m = 1 versus m = 0 in Datalog). Predicting when this happens for a given program is unsolved.
- **Whole-program assumption.** MLton, Stalin and most CFA papers need the entire program. Separate compilation, libraries and FFI force "unknown callee" escape sets, the same tension as [[Linking and LTO|link-time optimization]] and [[Monomorphization]].
- **Types as an alternative.** Lambda sets put the set of possible λs into the type, making defunctionalization a by-product of type inference ([[Closure Conversion and Defunctionalization]]). How far type-based flow can replace analysis-based flow, and what it costs in code size, is open.
- **The environment problem.** Knowing *which* λ is called is not enough to inline it; you must know its free variables are bound to the same values at the call site. Reflow analysis, ΓCFA counting and DoDCFA's must-alias reasoning each address it, and Shivers's 2003 complaint that the thread was abandoned is only now being answered.
- **Parallel and incremental solving.** PTIME-completeness suggests CFA will not parallelize well in theory, and the Soufflé "anti-scalability" result agrees in practice ([Silverman et al.](https://arxiv.org/pdf/2107.12909)). Updating a CFA after an edit, for IDEs, is a [[Incremental Datalog and Differential Dataflow|differential dataflow]] question with little published practice.
- **Dynamic languages.** For JavaScript and Python the hard part is not closures but [[Reflection in Static Analysis|reflection]], `eval` and dynamic property access; analyses either go unsound or lose most precision. Approximate interpretation's dynamic hints are one hybrid answer ([Laursen, Xu, Møller](https://cs.au.dk/~amoeller/papers/approx)).
- **New control features.** First-class continuations, effect handlers and async each need their own continuation abstraction; HMCFA's scalability beyond small benchmarks is stated future work ([Whiting and Germane](https://kimball.germane.net/whiting-2026-hmcfa.pdf)).

## ***Resources***
---
*Start with Might's k-CFA article for an implementation you can read in one sitting, then Shivers's retrospective for the history, the m-CFA paper for the complexity story, and AAM and P4F for how modern analyses are built.*

**Primary papers**
- [Control flow analysis in Scheme](https://khoury.northeastern.edu/~shivers/papers/pldi88.pdf): Olin Shivers, PLDI 1988. 0CFA and k-CFA.
- [Higher-order control-flow analysis in retrospect](https://khoury.northeastern.edu/~shivers/papers/cfa-retro.pdf): Shivers, 2003. Lessons kept and abandoned.
- [Flow Analysis of Lambda Expressions](https://bibtex.github.io/ICALP-1981-Jones.html): Neil D. Jones, ICALP 1981.
- [Deciding kCFA is complete for EXPTIME](https://arxiv.org/pdf/1311.5810): Van Horn and Mairson, ICFP 2008.
- [Flow analysis, linearity, and PTIME](https://arxiv.org/pdf/1311.5825): Van Horn and Mairson. 0CFA and its approximations are PTIME-complete.
- [Resolving and Exploiting the k-CFA Paradox](https://arxiv.org/pdf/1311.4231): Might, Smaragdakis, Van Horn, PLDI 2010. m-CFA.
- [Abstracting Abstract Machines](https://arxiv.org/abs/1007.4446v2): Van Horn and Might, 2010.
- [CFA2: a Context-Free Approach to Control-Flow Analysis](https://arxiv.org/pdf/1102.3676): Vardoulakis and Shivers.
- [Pushdown Control-Flow Analysis of Higher-Order Programs](https://arxiv.org/pdf/1007.4268): Earl, Might, Van Horn, 2010.
- [Pushdown Control-Flow Analysis for Free](https://arxiv.org/pdf/1507.03137): Gilray, Lyde, Adams, Might, Van Horn, POPL 2016.
- [Abstracting Definitional Interpreters](https://arxiv.org/abs/1707.04755): Darais, Labich, Nguyen, Van Horn, ICFP 2017.
- [Improving flow analyses via ΓCFA](https://khoury.northeastern.edu/~shivers/papers/gcfa.pdf): Might and Shivers, ICFP 2006. Abstract GC and counting.
- [A Practical and Flexible Flow Analysis for Higher-Order Languages](https://bibtex.github.io/POPL-1996-Ashley.html): Ashley and Dybvig, POPL 1996.
- [Flow-Directed Closure Conversion for Typed Languages](https://scispace.com/pdf/flow-directed-closure-conversion-for-typed-languages-ywnlqyc9vg.pdf): Cejtin, Jagannathan, Weeks, ESOP 2000. MLton.
- [Flow-Analysis-Based Closure Optimization](https://pldi26.sigplan.org/details/pldi-2026-papers/19/Flow-Analysis-Based-Closure-Optimization): Reppy, Shivers, Zhong, PLDI 2026.
- [Demand-on-Demand Control-Flow Analysis](https://kimball.germane.net/kang-2026-demand-on-demand.pdf): Kang and Germane, ICFP 2026.
- [HMCFA](https://kimball.germane.net/whiting-2026-hmcfa.pdf): Whiting and Germane, ICFP 2026. CFA for effect handlers.

**Datalog and tools**
- [So You Want to Analyze Scheme Programs With Datalog?](https://arxiv.org/pdf/2107.12909): Silverman, Sun, Micinski, Gilray, 2021.
- [Datalog with First-Class Facts](https://arxiv.org/html/2411.14330v2): Gilray et al., PVLDB 2024. Slog.
- [Jelly](https://www.github.com/cs-au-dk/jelly): JavaScript/TypeScript call-graph and points-to analyzer; [Reducing Static Analysis Unsoundness with Approximate Interpretation](https://cs.au.dk/~amoeller/papers/approx), Laursen, Xu, Møller, PLDI 2024.
- [An Empirical Study of LLMs for Type and Call Graph Analysis in Python and JavaScript](https://arxiv.org/pdf/2410.00603): Venkatesh et al.

**Surveys and explainers**
- [k-CFA: Determining types and/or control-flow in languages like Python, Java and Scheme](https://matt.might.net/articles/implementation-of-kcfa-and-0cfa/): Matt Might. A runnable k-CFA.
- [Control-Flow Analysis of Functional Programs](https://www.brics.dk/RS/07/18/BRICS-RS-07-18.pdf): Jan Midtgaard, BRICS RS-07-18. The survey.
- [MLton ClosureConvert](https://mlton.sourceforge.io/ClosureConvert): how one compiler uses the result.

## ***Related Notes***
---
*CFA sits between the analyses it generalizes and the transformations that consume it.*

- [[Closure Conversion and Defunctionalization]] — The main consumer: MLton and SML/NJ choose closure representations and dispatch sets from CFA.
- [[Abstract Interpretation]] — The theory CFA is an instance of; AAM derives CFAs as abstract interpreters.
- [[Pointer and Alias Analysis]] — CFA is points-to analysis for function values; k-object-sensitivity is its OO twin.
- [[Dataflow Analysis]] — The same fixed-point machinery; IFDS is the first-order answer to call/return matching.
- [[CPS and ANF]] — Shivers's analysis runs on CPS, where every control transfer is a call.
- [[Classic Optimizations]] — Inlining and interprocedural constant propagation need known call sites.
- [[Effect Handlers and Delimited Continuations]] — The 2026 HMCFA analysis targets handler programs.
- [[Escape Analysis]] — Whether closures escape, the question CFA2's stack/heap split asks.
- [[Inline Caches and Code Patching]] — The dynamic alternative: observe call targets instead of predicting them.
- [[JIT Compilation]] — Speculation on observed targets replaces whole-program analysis.
- [[Type Systems and Inference]] — Lambda sets put flow information in types.
- [[Linking and LTO]] — The whole-program view CFA-based compilers need.
- [[Monomorphization]] — MLton's first step before 0CFA: one copy of every polymorphic function per type, so the program is simply typed.
- [[Incremental Datalog and Differential Dataflow]] — Re-running Datalog-encoded analyses after an edit.
- [[Partial Evaluation and Self-Specializing Interpreters]] — Bondorf adapted Sestoft's closure analysis for the Similix partial evaluator.
- [[Call Graph Construction]] — The object-oriented side of the same problem: CHA, RTA, VTA, and recall studies of real tools.
- [[Reflection in Static Analysis]] — Reflection, `eval` and string-named members, the dynamic features that break CFA soundness.
- [[Vector Addition Systems and Coverability]] — Soter builds a counter system for Erlang from a 0-CFA-like analysis, then checks safety by coverability.
- [[Parameterized Verification and Counter Abstraction]] — Soter in the wider setting of verifying programs with any number of processes.
- [[Environment Machines]] — The CEK and CESK machines that abstracting abstract machines starts from, and where they come from.
