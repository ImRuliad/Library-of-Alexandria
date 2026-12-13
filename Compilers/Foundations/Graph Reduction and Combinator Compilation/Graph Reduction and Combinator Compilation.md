---
tags:
  - compilers
  - foundations
  - graph-reduction
  - combinators
  - lazy-evaluation
  - supercombinators
  - lambda-lifting
  - g-machine
  - tim
  - abstract-machines
  - haskell
status: complete
sources:
  - https://www.cs.kent.ac.uk/people/staff/dat/tfp12/tfp12.pdf
  - https://crypto.stanford.edu/~blynn/compiler/sem.html
  - https://courses.grainger.illinois.edu/cs522/sp2016/ANewImplementationTechniqueForApplicativeLanguages.pdf
  - https://www.cs.ox.ac.uk/files/3309/PRG40.pdf
  - https://bibtex.github.io/SCC-1984-Johnsson.html
  - https://researchr.org/publication/Augustsson84
  - https://link.springer.com/doi/10.1007/3-540-15975-4_37
  - https://link.springer.com/doi/10.1007/3-540-18317-5_3
  - https://microsoft.com/en-us/research/uploads/prod/1992/01/tutor.pdf
  - https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/spineless-jfp.pdf
  - https://bibtex.github.io/LISP-1980-ClarkeGMN.html
  - https://www.cambridge.org/core/services/aop-cambridge-core/content/view/9818E081664ADAFE9F61F1AEDAD0B043/S0956796812000214a.pdf/the-reduceron-reconfigured-and-re-evaluated.pdf
  - https://link.springer.com/chapter/10.1007/978-3-319-90686-7_3
  - https://theory.stanford.edu/~blynn/lambda/kiselyov.html
  - https://arxiv.org/pdf/1910.03217
  - https://lists.seas.upenn.edu/pipermail/types-list/2018/002009.html
  - https://hackage-content-origin.haskell.org/package/MicroHs
  - https://hackage.haskell.org/package/MicroHs-0.15.0.0/src/README.md
  - https://sigplan.org/OpenTOC/haskell24.html
  - https://core.ac.uk/download/17192191.pdf
  - https://docs.rs/crate/hvm/latest/source/paper/PAPER.typst
  - https://downloads.haskell.org/ghc/latest/docs/users_guide/using-optimisation.html
created: 2026-12-12
updated: 2026-12-13
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Terms as Graphs|Terms as Graphs]]
    - [[#Combinators and Combinatory Logic|Combinators and Combinatory Logic]]
    - [[#The Spine|The Spine]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Bracket Abstraction|Bracket Abstraction]]
    - [[#Turner's Reduction Machine|Turner's Reduction Machine]]
    - [[#Supercombinators and Lambda Lifting|Supercombinators and Lambda Lifting]]
    - [[#Full Laziness|Full Laziness]]
    - [[#Template Instantiation|Template Instantiation]]
    - [[#The G-machine|The G-machine]]
    - [[#TIM and Going Spineless|TIM and Going Spineless]]
    - [[#Side by Side|Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Graph reduction runs a functional program by rewriting a graph of function applications in place, so a shared argument is computed once and every user sees the result. Compiling to combinators removes variables altogether, and the history of lazy compilers is the story of making each rewrite step bigger and cheaper until it looked like ordinary compiled code.*

- **Graph, not tree.** Wadsworth's 1971 thesis showed that normal-order reduction need not repeat work if the term is a directed acyclic graph: β-reduction updates the redex in place, so "a single copy of the argument is retained, with pointers to it from each place in the function body" ([Turner, *Some History of Functional Programming*](https://www.cs.kent.ac.uk/people/staff/dat/tfp12/tfp12.pdf)). That is the "need" in [[Lazy Evaluation and the STG Machine|call-by-need]].
- **Combinators remove the environment.** Turner (1979) compiled lazy SASL into the fixed combinators S, K, I plus B and C by *bracket abstraction*, then ran a tiny machine that only rewrites the graph. There is no environment and no variable lookup; recursion becomes a cyclic graph ([Turner 1979](https://courses.grainger.illinois.edu/cs522/sp2016/ANewImplementationTechniqueForApplicativeLanguages.pdf)).
- **Bigger steps win.** S, K and I each do very little. Hughes's *supercombinators* (1983) and Johnsson's *lambda lifting* (1985) turn each source function into one combinator, and the G-machine (Johnsson and Augustsson, 1984) compiles each one into code that builds its result directly, which "showed that one could compile lazy functional programs to rather efficient code".
- **Then the graph disappears.** TIM (1987) and the Spineless G-machine (1988) stopped building application nodes for calls; the STG machine (1992) kept only closures, and GHC still descends from it ([STG paper](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/spineless-jfp.pdf)).
- **Late 2026:** combinator compilation is alive where small and portable matters more than fast. Lennart Augustsson's MicroHs (0.17.4.0, December 3, 2026) translates Haskell "to SKI style combinators via λ-calculus" and runs them on a small C runtime that can fit on microcontrollers ([Hackage](https://hackage-content-origin.haskell.org/package/MicroHs)). Kiselyov (2018) gave a bracket abstraction with linear output size.

## ***The Problem***

---

*A lazy language promises to evaluate each argument at most once and only if needed. A plain substitution-based evaluator breaks the first half of that promise, and an environment-based one makes laziness awkward to implement.*

Take:

```haskell
square x = x * x
main = square (1 + 2)
```

Reducing the *text* in normal order (leftmost-outermost, so arguments are not evaluated early) copies the argument expression into the body:

```text
square (1 + 2)
=> (1 + 2) * (1 + 2)      -- the argument is now written twice
=> 3 * (1 + 2)
=> 3 * 3                  -- and computed twice
=> 9
```

Normal order evaluates nothing it does not need, but it repeats work. Applicative order (evaluate arguments first) never repeats work, but it evaluates arguments nobody needs and loops on some programs that normal order finishes. Wadsworth's insight was that you do not have to choose: keep the term as a graph, let both uses of `x` point at the same node, and when that node is reduced, overwrite it with its value ([Kent history](https://www.cs.kent.ac.uk/people/staff/dat/tfp12/tfp12.pdf)).

```mermaid
flowchart LR
    subgraph Tree["Tree (text) reduction"]
        m1["*"] --> a1["1 + 2"]
        m1 --> a2["1 + 2"]
    end
    subgraph Graph["Graph reduction"]
        m2["*"] --> s["1 + 2<br/>(overwritten with 3<br/>the first time it is reduced)"]
        m2 --> s
    end
```

That fixes *sharing*. The second problem is *variables*. The standard way to implement functions is an environment, a record of variable bindings carried around with the code (see [[Closure Conversion and Defunctionalization]]). A lazy argument is then a suspended expression plus the environment it needs, and the machinery for building, sharing and updating those pairs was what made early lazy evaluators slow. Turner reported that a lazy version of the SECD machine (Landin's environment-based machine, see [[Environment Machines]]) was slowed "by an order of magnitude" relative to its strict version ([Turner 1979](https://courses.grainger.illinois.edu/cs522/sp2016/ANewImplementationTechniqueForApplicativeLanguages.pdf)). Combinators answer that by compiling the variables away before the program runs.

## ***Foundations***

---

*Three ideas carry the subject: a program is a graph of applications that is rewritten in place; combinatory logic shows variables are unnecessary; and the "spine" of a graph is how a machine finds the next thing to reduce.*

### Terms as Graphs

*Every expression is a node. An application node points to a function and one argument, so a call with several arguments is a chain of application nodes.*

`f a b` is `(f a) b`: two binary application nodes, written `@`. A *redex* is a node that matches a reduction rule, such as a function applied to as many arguments as it takes. *Reducing* a redex means building the result and then overwriting the redex's root node with it (or with an *indirection* pointing at it), so every other pointer to that node now sees the value. Because pure functional programs have no assignment, overwriting a node with an equal value is safe; Turner's paper makes exactly this argument ([Turner 1979](https://courses.grainger.illinois.edu/cs522/sp2016/ANewImplementationTechniqueForApplicativeLanguages.pdf)).

Two consequences fall out:

- **Sharing is free.** A `let`, or a variable used twice, is just two pointers to one node.
- **Recursion is a cycle.** A recursive definition can point back at itself, so the graph is not always a tree or even acyclic. Turner's `Y` rule builds the cycle directly instead of unfolding `Y h` into `h (Y h)`, and because of cycles he used a mark-scan [[Garbage Collection|garbage collector]] rather than [[Reference Counting and Reuse|reference counting]].

### Combinators and Combinatory Logic

*A combinator is a function with no free variables, defined only by how it rearranges its arguments. A handful of them can express every λ-term.*

Turner's machine uses these rules, where each line rewrites an application spine with enough arguments ([Turner 1979](https://courses.grainger.illinois.edu/cs522/sp2016/ANewImplementationTechniqueForApplicativeLanguages.pdf)):

| Combinator | Rule | Reading |
|---|---|---|
| `S` | `S f g x → f x (g x)` | Give `x` to both `f` and `g`, then apply |
| `K` | `K x y → x` | Keep the first argument, drop the second |
| `I` | `I x → x` | Identity |
| `B` | `B f g x → f (g x)` | Composition: only `g` needs `x` |
| `C` | `C f g x → f x g` | Flip: only `f` needs `x` |

S and K alone are enough for everything (I is `S K K`). The history is old. As Kiselyov put it in 2018 on the TYPES list (asking to be corrected), Schönfinkel had the main idea of moving variables out to the margin, Curry showed that λ-calculus is "combinatorially complete", and Turner deserves the credit for the optimizations that made it practical ([types-list, 2018](https://lists.seas.upenn.edu/pipermail/types-list/2018/002009.html)).

*In words: `S` duplicates an argument, `K` discards one, and `B` and `C` route an argument to only the side that uses it. Any function body is some arrangement of duplicating, discarding and routing.*

### The Spine

*The spine is the chain of left-hand pointers from the root down through application nodes to the function at the bottom. Walking it tells the machine what function is being called and with which arguments.*

```text
           @            <- root of the expression: twice inc 3
          / \
         @   3
        / \
   twice   inc
```

To find the next redex in normal order, the machine *unwinds* the spine: it follows left pointers, pushing each application node onto a *spine stack*, until it reaches a function or combinator. Then it checks whether there are enough arguments on the stack. If there are, it reduces; if not, the expression is already in weak head normal form (a partial application) and evaluation stops. The "spineless" in later machine names means not building or walking this chain for ordinary calls ([[#TIM and Going Spineless|below]]).

## ***How We Got Here***

---

*Graph reduction came in 1971, combinators made it simple in 1979, and the 1980s spent a decade making each step bigger, from three-letter combinators to compiled supercombinators to machines with no application graph at all.*

```mermaid
timeline
    title Graph reduction and combinator compilation
    1971 : Wadsworth's thesis, normal graph reduction
    1979 : Turner compiles lazy SASL to S K I B C combinators
    1980 : SKIM, an S K I reduction machine in hardware
    1983 : Hughes, supercombinators and full laziness
    1984 : Johnsson's G-machine and Augustsson's Lazy ML compiler
         : NORMA hardware combinator machine
    1985 : Johnsson, lambda lifting
    1987 : Fairbairn and Wray, TIM
    1988 : Spineless G-machine
    1992 : Spineless Tagless G-machine
    2012 : Reduceron on FPGA, re-evaluated
    2018 : Kiselyov, linear-size translation to SKI
    2024 : MicroHs at the Haskell Symposium
```

| Year | Step | Source |
|---|---|---|
| 1971 | Wadsworth (thesis, ch. 4) shows the cost of normal order "can be overcome" by normal graph reduction | [Kent history](https://www.cs.kent.ac.uk/people/staff/dat/tfp12/tfp12.pdf) |
| 1979 | Turner, "A New Implementation Technique for Applicative Languages", *Software: Practice and Experience* 9, 31 to 49: S, K, I, B, C, cyclic `Y` | [Turner 1979](https://courses.grainger.illinois.edu/cs522/sp2016/ANewImplementationTechniqueForApplicativeLanguages.pdf) |
| 1980 | Clarke, Gladstone, MacLean and Norman, "SKIM: The S, K, I Reduction Machine", LISP Conference, 128 to 135 | [citation](https://bibtex.github.io/LISP-1980-ClarkeGMN.html) |
| 1983 | Hughes, *The Design and Implementation of Programming Languages* (Oxford PRG-40): supercombinators, maximal free expressions, full laziness | [PRG-40](https://www.cs.ox.ac.uk/files/3309/PRG40.pdf) |
| 1984 | Johnsson, "Efficient Compilation of Lazy Evaluation" (SIGPLAN Compiler Construction, 58 to 69); Augustsson, "A Compiler for Lazy ML" (LFP '84, 218 to 227) | [Johnsson](https://bibtex.github.io/SCC-1984-Johnsson.html), [Augustsson](https://researchr.org/publication/Augustsson84) |
| 1984 | NORMA, a hardware combinator reduction machine; "two were built in TTL logic", with software written in SASL | [Kent history](https://www.cs.kent.ac.uk/people/staff/dat/tfp12/tfp12.pdf) |
| 1985 | Johnsson, "Lambda Lifting: Transforming Programs to Recursive Equations" (FPCA, LNCS 201) | [Springer](https://link.springer.com/doi/10.1007/3-540-15975-4_37) |
| 1987 | Fairbairn and Wray, "Tim: A Simple, Lazy Abstract Machine to Execute Supercombinators" (FPCA, LNCS 274) | [Springer](https://link.springer.com/doi/10.1007/3-540-18317-5_3) |
| 1988 | Burn, Peyton Jones and Robson, the Spineless G-machine | [STG paper](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/spineless-jfp.pdf) |
| 1992 | Peyton Jones, the STG machine; Peyton Jones and Lester's tutorial book with runnable template instantiation, G-machine and TIM implementations | [STG paper](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/spineless-jfp.pdf), [tutorial](https://microsoft.com/en-us/research/uploads/prod/1992/01/tutor.pdf) |

Turner sums up the arc in one sentence: combinators allowed "a much simpler abstract machine", but "for compilation to native code on stock hardware it is better to use λ-abstractions derived from the program source as combinators with potentially bigger reduction steps", which needs λ-lifting; the Chalmers Lazy ML compiler did this from 1984, and its G-machine was "refined by Simon Peyton Jones (1992) to the Spineless Tagless G-machine" ([Kent history](https://www.cs.kent.ac.uk/people/staff/dat/tfp12/tfp12.pdf)). The [[Lazy Evaluation and the STG Machine]] note picks up the story from there.

## ***How It Works***

---

*There are two compilation routes, fixed combinators and program-derived supercombinators, and three machine styles for running the result: interpret a template, compile the template to code, or skip the graph and push arguments.*

```mermaid
flowchart TD
    src["Lazy functional program<br/>(λ-terms with free variables)"]
    src -->|"bracket abstraction"| ski["Fixed combinators<br/>S K I B C ..."]
    src -->|"lambda lifting /<br/>supercombinator abstraction"| sc["Supercombinators<br/>(one per source function)"]
    ski --> turner["Turner's reduction machine<br/>(interpret rewrite rules on the graph)"]
    sc --> ti["Template instantiation<br/>(copy the body into the heap)"]
    sc --> gm["G-machine<br/>(compile the body to graph-building code)"]
    gm --> sgm["Spineless G-machine"]
    sc --> tim["TIM<br/>(frames of closures, no application spine)"]
    sgm --> stg["STG machine (GHC)"]
    tim --> stg
```

### Bracket Abstraction

*Bracket abstraction removes one λ at a time. `[x] E` means "a combinator expression that, applied to x, behaves like E", and the rules push the abstraction down the term until every x is gone.*

Turner's three base rules ([Turner 1979](https://courses.grainger.illinois.edu/cs522/sp2016/ANewImplementationTechniqueForApplicativeLanguages.pdf)):

$$
\begin{aligned}
[x]\,(E_1\ E_2) &= S\ ([x]E_1)\ ([x]E_2) \\
[x]\,x &= I \\
[x]\,y &= K\ y \quad (y \ne x)
\end{aligned}
$$

*In words: to abstract `x` out of an application, abstract it out of both halves and let `S` hand the argument to each; `x` itself becomes "return the argument"; anything else becomes "ignore the argument".*

The base rules are correct but wasteful, because `S` sends the argument to both sides even when one side does not use it. Turner adds optimizations, tried in order:

| Optimization | When it fires | Effect |
|---|---|---|
| `S (K E1) (K E2) → K (E1 E2)` | Neither side uses `x` | The whole thing ignores `x` |
| `S (K E1) I → E1` | The body is `E1 x` with `x` not in `E1` | η-reduction |
| `S (K E1) E2 → B E1 E2` | Only the right side uses `x` | Route `x` right only |
| `S E1 (K E2) → C E1 E2` | Only the left side uses `x` | Route `x` left only |

A worked example, `twice = \f -> \x -> f (f x)`. The table was produced by a short Python script of mine implementing both rule sets and reducing `twice g y` with the rewrite rules above:

| Translation | Output | Size | Rewrite steps the script's reducer took for `twice g y` to reach `g (g y)` |
|---|---|---|---|
| Base rules only | `S (S (K S) (S (K K) I)) (S (S (K S) (S (K K) I)) (K I))` | 18 combinators | 8 |
| With Turner's optimizations | `S B I` | 3 combinators | 2 |

Check by hand: `S B I g y → B g (I g) y → g (I g y) → g (g y)` (the last `I` step happens when `g`'s argument is needed).

The base rules blow up fast as λs nest. On the family `\x0 ... \x(n-1) -> x(n-1) x(n-2) ... x0` the same script gives:

| n (nested λs) | 2 | 4 | 6 | 8 |
|---|---|---|---|---|
| Base rules | 10 | 244 | 3,646 | 45,928 |
| Turner's rules | 2 | 11 | 36 | 85 |

Here n counts nested λs, not the size of the term. Measured by term size, Lachowski and others proved the base translation grows by $\Theta(n^3)$ in the worst case, and that with B and C an $O(n \log n)$ translation is possible (Noshita had one in 1985) ([as summarized by Lester, 2019](https://arxiv.org/pdf/1910.03217)). Ben Lynn's notes say classic algorithms still "blow up quadratically" on terms like $\lambda \ldots \lambda\, 0 \ldots n$ ([Lynn](https://theory.stanford.edu/~blynn/lambda/kiselyov.html)).

Kiselyov (FLOPS 2018) took a different route: rather than rewriting syntax, he computes each term's combinator form compositionally as its meaning, following its typing derivation, from input with de Bruijn indices. With that input "both output size and running time can be made linear" in the size of the term, using *bulk* combinators `Bn`, `Cn`, `Sn` that route many variables at once ([Springer](https://link.springer.com/chapter/10.1007/978-3-319-90686-7_3), [Lynn](https://theory.stanford.edu/~blynn/lambda/kiselyov.html)). His `K`-optimization only inserts a `K` for an unused variable when it is finally abstracted, so terms with an unused variable shrink: Lynn's example, a two-λ term in which one variable is unused, goes from `S(BS(BKI))(BKI)` to `K(SII)`. Lester notes the linear bound partly reflects how the input is measured, since unary de Bruijn indices inflate the input size ([Lester](https://arxiv.org/pdf/1910.03217)).

### Turner's Reduction Machine

*Once the program is combinators, the machine is just a loop: unwind the spine, find the combinator at the bottom, and if it has enough arguments, rewrite.*

Turner's machine does normal-order graph reduction, so "arguments are not evaluated needlessly, yet they are evaluated at most once"; shared subtrees are pointed to, not copied; constant subexpressions are replaced by their values after first use, so "the overhead of user-defined abstractions falls to zero after the first call" ([Turner 1979](https://courses.grainger.illinois.edu/cs522/sp2016/ANewImplementationTechniqueForApplicativeLanguages.pdf)). Strict primitives such as `+` force their arguments by unwinding and reducing them first.

His numbers, against Landin's [[Environment Machines|SECD machine]]:

| Measure | Combinators vs SECD | Source |
|---|---|---|
| Code size (factorial body) | 13 cells vs 24 | Turner 1979 |
| Code size (average) | about 6 vs 14 cells per source line | Turner 1979 |
| Speed vs strict SECD | roughly 2 times slower in general, faster on call-heavy code | Turner 1979 |
| Speed vs lazy SECD | "much superior in execution speed" | Turner 1979 |

The appeal was the simplicity: the whole evaluator is a dozen rewrite rules and a garbage collector. That simplicity is why it was built in hardware twice, as SKIM (1980) and NORMA, and why it suits a tiny portable runtime today.

### Supercombinators and Lambda Lifting

*S and K steps are tiny, so a program spends its time shuffling arguments. Supercombinators make the compiler emit one combinator per source function, so each reduction step does a whole function's worth of work.*

Hughes observed that an application of `S` "does not achieve very much compared to an application of some larger combinators", and defined combinators that take several arguments at once and have no free variables; his supercombinator method was "already more efficient than Turner's method" ([Hughes, PRG-40](https://www.cs.ox.ac.uk/files/3309/PRG40.pdf)). A *supercombinator* is a function `$F a1 ... an = E` where `E` has no free variables other than the `ai` and contains no λ except other supercombinators.

*Lambda lifting* gets there by making each local function's free variables into extra parameters and moving the function to the top level. Johnsson's 1985 paper formalized it as "a technique for transforming a functional program with local function definitions" into recursive equations, for the Lazy ML compiler ([Springer](https://link.springer.com/doi/10.1007/3-540-15975-4_37)). The [[Closure Conversion and Defunctionalization]] note covers the transformation itself, its limits, and GHC's modern *selective* lambda lifting.

```haskell
-- source
sumSq xs = foldr (\x acc -> x * x + acc) 0 xs

-- after lambda lifting: the lambda had no free variables, so it simply
-- becomes a top-level supercombinator of two arguments
$step x acc = x * x + acc
sumSq xs    = foldr $step 0 xs
```

*In words: the program becomes a flat set of rewrite rules, one per function, each saying "an application of this name to n arguments rewrites to this body". The machine never sees a λ.*

### Full Laziness

*Laziness shares an argument across its uses. Full laziness also shares a subexpression across repeated calls of the function that contains it, by floating it out to where its free variables are bound.*

```haskell
f x xs = map (\y -> y + sqrt x) xs

-- naive lifting: sqrt x is recomputed for every element of xs
$g x y = y + sqrt x
f x xs = map ($g x) xs

-- fully lazy lifting: sqrt x is a maximal free expression of the lambda,
-- so it becomes the parameter; it is a shared thunk, computed at most once
$g s y = y + s
f x xs = map ($g (sqrt x)) xs
```

Hughes called an expression that mentions none of the λ's bound variable, and is not part of any larger such expression, a *maximal free expression*, and his goal was that "every expression is evaluated at most once after the variables in it have been bound" ([PRG-40](https://www.cs.ox.ac.uk/files/3309/PRG40.pdf)). GHC still has this as `-ffull-laziness`, "also known as let-floating", off by default but enabled by `-O`, with the warning that it "increases sharing, which can lead to increased memory residency" ([GHC 9.14.2 User's Guide](https://downloads.haskell.org/ghc/latest/docs/users_guide/using-optimisation.html)). The space cost is the same trade as in [[Lazy Evaluation and the STG Machine#Space Leaks and the Garbage Collector|space leaks]]: a floated value lives as long as anything that might reuse it.

### Template Instantiation

*The simplest supercombinator machine treats each function body as a template: when a function has enough arguments, it copies the body into the heap with the arguments plugged in, then overwrites the redex root.*

Peyton Jones and Lester's tutorial builds this first ([tutorial, ch. 2](https://microsoft.com/en-us/research/uploads/prod/1992/01/tutor.pdf)). The state is a stack, a dump (saved stacks for evaluating strict arguments), a heap and a table of globals. One step looks at the node on top of the stack:

| Top of stack | Action |
|---|---|
| Application `@ f a` | Push `f` (unwind one more level of the spine) |
| Supercombinator with n arguments available | Instantiate its body in the heap, overwrite the n-th application node (the redex root) with the result or an indirection, pop n |
| Indirection | Replace it on the stack with its target |
| Number or constructor with an empty dump | Done: the expression is in weak head normal form |
| Primitive like `+` | Push the current stack on the dump and evaluate the argument first |

Template instantiation is slow because it walks the body's syntax tree on every call. Every later machine is an answer to "do that walk once, at compile time".

### The G-machine

*The G-machine compiles each supercombinator body into a sequence of instructions that build exactly that body's graph. The template walk happens once, in the compiler.*

Johnsson's 1984 machine, implemented in Augustsson's Lazy ML compiler, is described in the tutorial with instructions such as `Pushglobal`, `Pushint`, `Push n`, `Mkap`, `Update n`, `Pop n`, `Slide`, `Unwind`, `Eval` and `Alloc` ([tutorial, ch. 3 and 4](https://microsoft.com/en-us/research/uploads/prod/1992/01/tutor.pdf)). The basic compilation schemes are:

$$
\begin{aligned}
\mathcal{R}[\![e]\!]\,\rho\,d &= \mathcal{C}[\![e]\!]\,\rho \mathbin{+\!\!+} [\texttt{Update } d,\ \texttt{Pop } d,\ \texttt{Unwind}] \\
\mathcal{C}[\![f]\!]\,\rho &= [\texttt{Pushglobal } f] \\
\mathcal{C}[\![x]\!]\,\rho &= [\texttt{Push } (\rho\,x)] \\
\mathcal{C}[\![e_1\ e_2]\!]\,\rho &= \mathcal{C}[\![e_2]\!]\,\rho \mathbin{+\!\!+} \mathcal{C}[\![e_1]\!]\,\rho^{+1} \mathbin{+\!\!+} [\texttt{Mkap}]
\end{aligned}
$$

*In words: the C scheme emits code that builds the graph of an expression on top of the stack, argument first, then function, then an application node joining them (ρ maps each variable to its stack offset, and ρ⁺¹ shifts every offset by one because something new is on the stack). The R scheme builds the whole body, overwrites the redex root with it, pops the arguments, and carries on unwinding.*

For `twice f x = f (f x)`, with `f` at offset 0 and `x` at offset 1 after unwinding (hand-derived from the schemes above; untested):

| Instruction | Stack afterwards (top first) |
|---|---|
| (entry) | `f`, `x`, root |
| `Push 1` | `x`, `f`, `x`, root |
| `Push 1` | `f`, `x`, `f`, `x`, root |
| `Mkap` | `(f x)`, `f`, `x`, root |
| `Push 1` | `f`, `(f x)`, `f`, `x`, root |
| `Mkap` | `(f (f x))`, `f`, `x`, root |
| `Update 2` | `f`, `x`, root (root now an indirection to `f (f x)`) |
| `Pop 2` | root |
| `Unwind` | continue reducing whatever root now is |

Later G-machine refinements avoid building graph at all where it is not needed: an expression in a strict position is compiled with an E scheme that evaluates it directly instead of building a node and then reducing it, arithmetic works on unboxed values, and `case` compiles to a jump on the constructor tag (`Casejump`, `Split` in the tutorial). Those changes are what let the 1980s compilers produce code that, in the STG paper's words, looks "quite similar" to code from Lisp compilers ([STG paper](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/spineless-jfp.pdf)).

### TIM and Going Spineless

*If a function will consume its arguments anyway, why build application nodes for the call at all? TIM and the Spineless G-machine push arguments on the stack and jump to the function, building graph only for things that must be shared.*

Fairbairn and Wray's TIM represents every value as a closure: "a pair of a code pointer and a pointer to a heap-allocated frame" ([STG paper](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/spineless-jfp.pdf)). Its three instructions are ([tutorial, ch. 4](https://microsoft.com/en-us/research/uploads/prod/1992/01/tutor.pdf)):

| Instruction | Meaning |
|---|---|
| `Take n` | Move n argument closures from the stack into a new frame |
| `Push mode` | Push a closure (an argument from the frame, a constant, or a code label) |
| `Enter mode` | Jump to a closure's code with its frame as the current frame |

The authors claimed TIM "usually executes programmes faster than the G-machine style of abstract machine" while being about as easy to implement as an S-K reducer ([FPCA 1987](https://link.springer.com/doi/10.1007/3-540-18317-5_3)). The Spineless G-machine (1988) made the same move inside the G-machine family. Both are *push/enter* machines: "push the argument on an evaluation stack, and tail-call (or enter) the function", the model the STG paper says "is used by the G-machine, TIM, and the STG machine" ([STG paper](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/spineless-jfp.pdf)).

The STG machine combined going spineless with going *tagless* (every heap object answers "enter" by jumping to its own code), and it decides "closure-by-closure" whether a thunk needs updating, a property "it shares with TIM and the Spineless G-machine". How STG works, and why GHC later moved from push/enter to eval/apply, is in [[Lazy Evaluation and the STG Machine]].

### Side by Side

*Each machine moves work from run time to compile time, and gives up some uniformity for speed.*

| Machine | Unit of code | Call builds application graph? | Body construction | Who used it |
|---|---|---|---|---|
| Turner SK reduction | Fixed combinators | Yes, everywhere | Rewrite rules, interpreted | SASL, Miranda, SKIM, NORMA, MicroHs today |
| Template instantiation | Supercombinators | Yes | Walk the template at run time | Teaching; Reduceron in hardware |
| G-machine | Supercombinators | Yes, but strict contexts avoid it | Compiled code builds the graph | Lazy ML |
| TIM / Spineless G-machine | Supercombinators | No: push arguments, enter | Compiled code; frames of closures | Research, Peyton Jones and Lester's book |
| STG machine | Closures | No | Compiled code; let = allocate, case = evaluate | GHC |
| Clean's ABC machine | Graph rewrite rules | Graph store with A (node), B (basic value) and C (return address) stacks | Compiled code | Clean ([Koopman 1990](https://core.ac.uk/download/17192191.pdf)) |

## ***Where It Is Now***

---

*As of December 2026, mainstream lazy compilers (GHC) are closure machines whose graph-reduction roots show only in thunk updates and sharing. Combinator compilation has found a second life in small, self-hosting, portable compilers; hardware graph reducers remain research.*

- **MicroHs.** Lennart Augustsson, who wrote the 1984 Lazy ML compiler, now maintains MicroHs, a compiler "for an extended subset of Haskell 2010, with many GHC extensions" that translates "to combinators" executed "by a small, portable runtime system written in C" ([Hackage, 0.17.4.0, uploaded December 3, 2026](https://hackage-content-origin.haskell.org/package/MicroHs)). It is self-hosting and bootstraps from a C compiler plus an included combinator file; the runtime's cells hold two pointers, a bitmap allocator and "a simple mark-scan garbage collector", and its serializer keeps "graph structure (sharing and cycles)" ([README, 0.15](https://hackage.haskell.org/package/MicroHs-0.15.0.0/src/README.md)). The runtime is "small enough to run on micro-controllers", there is a browser version, and the README says running through JavaScript/WASM is "almost as fast as running natively". It was presented at the 2024 Haskell Symposium: "It translates Haskell to SKI style combinators via λ-calculus" ([Haskell 2024 OpenTOC](https://sigplan.org/OpenTOC/haskell24.html)). The README lists gaps against GHC (for example `BangPatterns` only partly effective, missing FFI features, some errors not reported) and does not publish a speed comparison with GHC.
- **Kiselyov's translation in practice.** Ben Lynn's compiler series builds on it ("a bracket abstraction algorithm by Oleg Kiselyov breathes new life into the old approach", [Lynn, LC to CL](https://crypto.stanford.edu/~blynn/compiler/sem.html)) and explains the bulk-combinator version step by step ([Lynn](https://theory.stanford.edu/~blynn/lambda/kiselyov.html)).
- **GHC.** GHC 9.14 (the long-term-support series in late 2026, per the [[Lazy Evaluation and the STG Machine|STG note]]) is a direct descendant of the G-machine through STG. Graph reduction survives in its runtime as thunk update, indirections and blackholing, and in its optimizer as full laziness (`-ffull-laziness`) and selective lambda lifting ([GHC 9.14.2 User's Guide](https://downloads.haskell.org/ghc/latest/docs/users_guide/using-optimisation.html); see [[Lazy Evaluation and the STG Machine]]).
- **Hardware.** The Reduceron, a template-instantiation processor on a Xilinx Virtex-5 FPGA, performs each reduction rule in one clock cycle at 96 MHz. Its authors found GHC code on a 3 GHz PC "around 4 to 5 times faster", and conventionally compiled code on the same FPGA's soft processor 5 to 10 times slower; the clock-rate gap and the small on-chip heap were the limits ([Naylor and Runciman, JFP 2012](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/9818E081664ADAFE9F61F1AEDAD0B043/S0956796812000214a.pdf/the-reduceron-reconfigured-and-re-evaluated.pdf)). No newer hardware graph reducer was found in this run. The alternative, compiling each functional program into its own circuit, is covered in [[High-Level Synthesis from Functional Languages]].
- **Interaction combinators (a different "combinator").** HVM2 evaluates Lafont's *interaction combinators* (see [[Interaction Nets and Optimal Reduction]]), a graph-rewriting model whose rewrites are all local, so they run in parallel: the HVM2 paper reports up to "74 billion interactions per second on an NVIDIA RTX 4090". It is eager, not lazy ("HVM2 will never halt" on infinite structures), some λ-terms "can not be soundly reduced" without extra handling, and single-threaded it is about 5 times slower than GHC by its own account ([HVM2 paper](https://docs.rs/crate/hvm/latest/source/paper/PAPER.typst)). It shares the "program as rewritable graph" view, not the SK machinery.

## ***Trade-offs & Open Problems***

---

*Graph reduction trades speed for uniformity: every step is a small, local, obviously correct rewrite. Each optimization since 1979 buys speed by making steps bigger and less uniform.*

| Choice | Gains | Costs |
|---|---|---|
| Fixed combinators (SK) | Tiny, portable evaluator; no environments; code is data and easy to serialize | Many small steps; output size grows quickly without good abstraction; poor use of registers |
| Supercombinators | Fewer, bigger steps; one combinator per function | Needs lambda lifting; more parameters per call |
| Full laziness | Shares work across calls | Longer-lived values, more memory residency |
| Compiled G-machine | No template walk at run time | Still builds graph for every call that is not strict |
| Spineless machines (TIM, STG) | Calls look like ordinary calls; no application nodes | The machine no longer "is" graph reduction; sharing must be managed per closure |
| Hardware reducers | One reduction per cycle | Cannot match commodity CPU clock rates and memory sizes |

Open questions that remain live:

- **How small can the translation be?** Kiselyov's linear bound depends on how the input is measured and on bulk combinators the runtime must support; what is the best practical combinator set for a fast interpreter is still argued over in implementations like MicroHs and Lynn's compiler.
- **Performance of combinator runtimes.** There is no published, current benchmark of MicroHs against GHC; the tradeoff between "runs anywhere from a C compiler" and native-code speed has not been measured in the sources found here.
- **Parallel graph reduction.** Graph rewriting looks naturally parallel, and the 1992 tutorial already ends with a parallel G-machine, but demand-driven evaluation only finds work as it is needed. HVM2 gets massive parallelism by dropping laziness ([[Interaction Nets and Optimal Reduction]]); combining the two remains open.
- **Space behaviour.** Sharing is the point of graph reduction and also the cause of space leaks; full laziness makes the trade sharper, and GHC's documentation warns it does not apply full laziness consistently.

## ***Resources***

---

*Turner's 1979 paper and the Peyton Jones and Lester tutorial are the two best places to start; the tutorial has runnable implementations of every machine above.*

- [Turner, "A New Implementation Technique for Applicative Languages" (1979)](https://courses.grainger.illinois.edu/cs522/sp2016/ANewImplementationTechniqueForApplicativeLanguages.pdf): S, K, I, B, C, bracket abstraction, cyclic Y, measurements against SECD.
- [Turner, "Some History of Functional Programming" (TFP 2012)](https://www.cs.kent.ac.uk/people/staff/dat/tfp12/tfp12.pdf): Wadsworth's graph reduction, SASL, NORMA, λ-lifting, the G-machine to STG lineage.
- [Hughes, *The Design and Implementation of Programming Languages* (PRG-40, 1983)](https://www.cs.ox.ac.uk/files/3309/PRG40.pdf): supercombinators and full laziness.
- [Johnsson, "Efficient Compilation of Lazy Evaluation" (1984)](https://bibtex.github.io/SCC-1984-Johnsson.html) and [Augustsson, "A Compiler for Lazy ML" (1984)](https://researchr.org/publication/Augustsson84): the G-machine.
- [Johnsson, "Lambda Lifting" (FPCA 1985)](https://link.springer.com/doi/10.1007/3-540-15975-4_37).
- [Fairbairn and Wray, "Tim" (FPCA 1987)](https://link.springer.com/doi/10.1007/3-540-18317-5_3).
- [Peyton Jones and Lester, *Implementing Functional Languages: A Tutorial* (1992)](https://microsoft.com/en-us/research/uploads/prod/1992/01/tutor.pdf): template instantiation, G-machine, TIM, parallel G-machine, lambda lifting, with code.
- [Peyton Jones, the Spineless Tagless G-machine (JFP 1992)](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/spineless-jfp.pdf): how STG relates to the G-machine and TIM.
- [Clarke et al., "SKIM" (LISP 1980)](https://bibtex.github.io/LISP-1980-ClarkeGMN.html): combinator reduction in hardware.
- [Naylor and Runciman, "The Reduceron Reconfigured and Re-evaluated" (JFP 2012)](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/9818E081664ADAFE9F61F1AEDAD0B043/S0956796812000214a.pdf/the-reduceron-reconfigured-and-re-evaluated.pdf).
- [Kiselyov, "λ to SKI, Semantically" (FLOPS 2018)](https://link.springer.com/chapter/10.1007/978-3-319-90686-7_3) and [Ben Lynn's walkthrough](https://theory.stanford.edu/~blynn/lambda/kiselyov.html).
- [Lester, "Understanding the Expressive Power of Unhygienic Substitution" (2019)](https://arxiv.org/pdf/1910.03217): a compact summary of size bounds for bracket abstraction.
- [MicroHs on Hackage](https://hackage-content-origin.haskell.org/package/MicroHs) and its [README](https://hackage.haskell.org/package/MicroHs-0.15.0.0/src/README.md).
- [Koopman, *Functional Programs as Executable Specifications* (1990)](https://core.ac.uk/download/17192191.pdf): Clean as term graph rewriting, the ABC machine.
- [HVM2 paper](https://docs.rs/crate/hvm/latest/source/paper/PAPER.typst): interaction combinators on GPUs.

## ***Related Notes***

---

*Where the machines here led, and the transformations they depend on.*

- [[Lazy Evaluation and the STG Machine]] — What came after the G-machine: thunks, update frames, eval/apply, pointer tags.
- [[Closure Conversion and Defunctionalization]] — Lambda lifting in detail, and the environment-based alternative to combinators.
- [[CPS and ANF]] — Another way to make every intermediate value named before code generation.
- [[Garbage Collection]] — Mark-scan collection of cyclic graphs, as in Turner's machine and MicroHs.
- [[Reference Counting and Reuse]] — Why cycles from recursion pushed graph reducers to tracing GC.
- [[Normalization by Evaluation]] — Another way to evaluate λ-terms by their meaning, close in spirit to Kiselyov's translation.
- [[Partial Evaluation and Self-Specializing Interpreters]] — Turning an interpreter of rewrite rules into compiled code, the same move the G-machine made by hand.
- [[Demand Analysis and Worker-Wrapper]] — How a lazy compiler finds the strict positions where building graph can be skipped (planned note).
- [[Operational Semantics]] — Abstract machines as specifications of evaluation (planned note).
- [[Environment Machines]] — The environment-based alternative in full: SECD, CEK, Krivine's machine, the CAM and OCaml's ZAM, and how they are derived from evaluators.
- [[Cost Models for the Lambda Calculus]] — Why sharing, in graphs or environments, is what makes β-step counts an honest time measure.
- [[Interaction Nets and Optimal Reduction]] — Graph rewriting with only local, two-node rewrites: Lamping's optimal reduction, Lafont's interaction combinators, HVM2 on GPUs and why Bend 2 left them.
- [[High-Level Synthesis from Functional Languages]] — Compiling functional programs straight into circuits (Clash, FHW, Geometry of Synthesis) instead of building a reduction processor.
