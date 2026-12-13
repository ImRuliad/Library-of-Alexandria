---
tags:
  - compilers
  - foundations
  - multi-stage-programming
  - staging
  - metaprogramming
  - partial-evaluation
  - code-generation
  - metaocaml
  - lms
  - buildit
  - template-haskell
  - scala-3
status: complete
sources:
  - https://static.aminer.org/pdf/PDF/000/538/255/multi_stage_programming_with_explicit_annotations.pdf
  - https://www.springerprofessional.de/doi/10.1145/258993.259019
  - https://www.cs.tufts.edu/~nr/cs257/archive/walid-taha/thesis.pdf
  - https://www.infosun.fim.uni-passau.de/cl/lehre/sem-ws1516/Multistage.pdf
  - https://docs.huihoo.com/okmij.org/ftp/ML/MetaOCaml.html
  - https://bibtex.github.io/FLOPS-2014-Kiselyov.html
  - https://opam.ocaml.org/packages/ocaml-variants/ocaml-variants.5.3.0+BER/
  - https://www.cl.cam.ac.uk/~jdy22/papers/let-rec-insertion-without-effects-lights-or-magic-pepm.pdf
  - https://nowpublishers.com/article/Details/PGL-038
  - https://infoscience.epfl.ch/record/178274/files/lms-cacm2012.pdf
  - https://infoscience.epfl.ch/record/150347
  - https://www.cs.purdue.edu/homes/rompf/papers/tahboub-sigmod18.pdf
  - https://arxiv.org/pdf/1612.06668
  - https://commit.csail.mit.edu/papers/2021/ajay-cgo21-buildit.pdf
  - https://commit.csail.mit.edu/papers/2023/ajay-cgo23-d2x.pdf
  - https://pldi24.sigplan.org/details/pldi-2024-tutorials/3/Democratizing-DSL-development-with-the-BuildIt-Framework
  - https://www.microsoft.com/en-us/research/publication/template-meta-programming-for-haskell/
  - https://www.cl.cam.ac.uk/~jdy22/papers/staging-with-class.pdf
  - https://scala-lang.org/api/docs/metaprogramming/staging.html
  - https://infoscience.epfl.ch/record/257176/files/A%20Practical%20Unification%20of%20Multi-stage%20Programming%20and%20Macros.pdf?version=1
  - https://www.cl.cam.ac.uk/~jdy22/papers/macocaml-staging-composable-and-compilable-macros.pdf
  - https://www.cl.cam.ac.uk/~jdy22/papers/mechanised-semantics-of-multi-stage-programming.pdf
  - https://arxiv.org/pdf/2209.09729
  - https://terralang.org/publications.html
  - https://www.compilers.cs.uni-saarland.de/papers/anydsl.pdf
  - https://kristoff.it/blog/what-is-zig-comptime/
  - https://docs.rs/crate/stageleft/latest
  - https://docs.rs/crate/stageleft/0.7.0/source/README.md
  - https://pldi25.sigplan.org/details/pldi-2025-papers/65/Multi-stage-Relational-Programming
  - https://arxiv.org/abs/2606.30854
  - https://ghc.gitlab.haskell.org/ghc/doc/users_guide/exts/template_haskell.html
  - https://bibtex.github.io/GPCE-2018-StuckiBO.html
  - https://www.cambridge.org/core/books/abs/twolevel-functional-languages/introduction/119F512D7169FE11D8FCF1921DA52203
created: 2026-12-09
updated: 2026-12-13
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Stages, Levels and Code Values|Stages, Levels and Code Values]]
    - [[#The Four MetaML Operators|The Four MetaML Operators]]
    - [[#Staging Is Hand-Written Binding-Time Analysis|Staging Is Hand-Written Binding-Time Analysis]]
    - [[#Run-Time Staging vs Compile-Time Staging|Run-Time Staging vs Compile-Time Staging]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Worked Example: Staging power in Four Systems|Worked Example: Staging power in Four Systems]]
    - [[#Staging an Interpreter Gives a Compiler|Staging an Interpreter Gives a Compiler]]
    - [[#Quotes vs Types: Two Ways to Mark the Later Stage|Quotes vs Types: Two Ways to Mark the Later Stage]]
    - [[#Let-Insertion, Code Duplication and Scope Extrusion|Let-Insertion, Code Duplication and Scope Extrusion]]
    - [[#Type Safety of Generated Code|Type Safety of Generated Code]]
    - [[#What People Build With It|What People Build With It]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Multi-stage programming (MSP) lets you write a program that builds a faster, specialized program, using a few annotations that say which parts run now and which parts become code for later. It is partial evaluation with the binding-time decisions written by hand, and it is the standard way to turn an interpreter or a library into a compiler without writing a compiler.*

- **The idea in one line.** Taha's slogan: "A Staged Program = A Conventional Program + Staging Annotations" ([Taha, *A Gentle Introduction*, 2004](https://www.infosun.fim.uni-passau.de/cl/lehre/sem-ws1516/Multistage.pdf)). Annotations split the program into a *present* stage that runs now and a *future* stage that is emitted as code.
- **The core operators.** MetaML (Taha and Sheard, PEPM 1997) introduced four: *brackets* delay a computation into code, *escape* splices code into code, *run* executes code, and *lift* turns a plain value into a code literal ([Taha and Sheard](https://static.aminer.org/pdf/PDF/000/538/255/multi_stage_programming_with_explicit_annotations.pdf)). Almost every later system is a variant of these.
- **Relation to partial evaluation.** The MetaML paper describes staging annotations as essentially manual *binding-time analysis* (BTA), the step an offline [[Partial Evaluation and Self-Specializing Interpreters|partial evaluator]] runs automatically. You trade automation for control and predictability.
- **The main families.** Quote-based (MetaML, BER MetaOCaml, Template Haskell, Scala 3 quotes, Terra, MacoCaml), type-based (Scala LMS's `Rep[T]`, C++ BuildIt's `dyn<T>`/`static<T>`), and annotation-guided online PE (AnyDSL). Compile-time-only evaluation such as Zig's `comptime` sits next to them; see the planned [[Compile-Time Function Evaluation]].
- **Why compiler people care.** Staging an interpreter with respect to its program is the first Futamura projection done by hand. Purdue's LB2 query compiler is a staged query interpreter that "approaches HyPer performance" ([Tahboub, Essertel and Rompf, SIGMOD 2018](https://www.cs.purdue.edu/homes/rompf/papers/tahboub-sigmod18.pdf)); strymonas uses staging to guarantee stream fusion ([Kiselyov et al., POPL 2017](https://arxiv.org/pdf/1612.06668)).
- **As of December 2026**, BER MetaOCaml tracks OCaml 5.3 (N153, May 2025), Scala 3 ships runtime staging as `scala3-staging`, Rust has a staging library in Hydro's Stageleft (0.16.0, September 2026), and the theory is being mechanized: a Rocq development of run-time plus compile-time staging appeared at OOPSLA 2026 ([Li et al.](https://www.cl.cam.ac.uk/~jdy22/papers/mechanised-semantics-of-multi-stage-programming.pdf)), and a 2026 preprint proves when staging with let-insertion preserves meaning ([Tan and Wei](https://arxiv.org/abs/2606.30854)).

## ***The Problem***
---
*Generic, abstract code is pleasant to write and slow to run; hand-specialized code is fast and painful to write and maintain. Staging lets you keep the generic code and still get the specialized one, without trusting an optimizer to find it.*

Three recurring situations motivate staging:

| Situation | Generic version | What you want instead |
|---|---|---|
| An interpreter for a DSL, a regex, a query plan | Walks a tree on every input, paying dispatch overhead each time | Straight-line code for *this* program, query or pattern |
| A numeric kernel with a known parameter (FFT size, matrix shape, exponent) | Loops and branches on a value that never changes | Unrolled, branch-free code for that size |
| A library of combinators (streams, parsers, collections) | Closures, tuples and intermediate structures at every step | One fused loop with no allocation |

The usual answers each have a gap:

- **Write the fast version by hand.** It works, but you now maintain one copy per specialization, and the generic version and the fast version drift apart.
- **Trust the optimizer.** [[Classic Optimizations]] such as constant folding, inlining and loop unrolling, plus [[Monomorphization]], recover much of this, but only when heuristics fire. Kiselyov et al. note that Java 8 streams run "more than 10x slower" than hand-written loops on benchmarks that do not match the simple patterns the JIT handles ([POPL 2017](https://arxiv.org/pdf/1612.06668)).
- **Use an automatic partial evaluator.** Offline PE needs a binding-time analysis that may be imprecise, and the MetaML authors argue automatic BTA becomes harder to control past two stages ([Taha and Sheard](https://static.aminer.org/pdf/PDF/000/538/255/multi_stage_programming_with_explicit_annotations.pdf)). You also cannot easily see or steer what it decides.

Staging takes the middle path: the programmer states the binding times, the language guarantees the generator is well-formed (in typed systems, that the generated code is well typed), and the generator runs as ordinary code.

## ***Foundations***
---
*Four ideas carry the topic: code is a value with a stage level, a small set of operators moves computation between levels, the annotations are a binding-time analysis you write yourself, and generation can happen at run time or at compile time.*

### Stages, Levels and Code Values
*Every expression lives at a level that counts how many stages away from "now" it is; a value of type `code` holds a program fragment for the next level.*

In a two-stage program the *present* stage (level 0) runs as normal and the *future* stage (level 1) is data: a typed syntax tree. MetaOCaml writes its type `'a code`, Scala 3 writes `Expr[T]`, Typed Template Haskell writes `Code a`, LMS writes `Rep[T]`, and BuildIt writes `dyn<T>`.

Quote-based systems compute an expression's level from its nesting. MacoCaml states the rule directly: the level is "the number of quotes minus the number of splices" ([Xie et al., ICFP 2023](https://www.cl.cam.ac.uk/~jdy22/papers/macocaml-staging-composable-and-compilable-macros.pdf)):

$$
\text{level}(e) = \#\text{quotes enclosing } e \;-\; \#\text{splices enclosing } e
$$

*In words: each quote pushes code one stage later; each splice pulls it one stage earlier.* Scala 3's documentation gives the same rule in three cases: more splices than quotes means the code runs at compile time as a macro; equal counts means ordinary code; more quotes than splices means the code is staged and built at run time, and an excess of more than one is multi-staged ([Scala 3 reference](https://scala-lang.org/api/docs/metaprogramming/staging.html)).

The well-formedness rule that follows is *phase consistency* (also called stage or level consistency): a variable bound at one level may only be used at the same level, unless the language explicitly allows moving it (next section).

### The Four MetaML Operators
*Brackets, escape, run and lift are the whole vocabulary; most systems add or remove one of them.*

| Operator | MetaML / MetaOCaml | Scala 3 | Typed Template Haskell | What it does |
|---|---|---|---|---|
| Bracket (quote) | `<e>` / `.< e >.` | `'{ e }` | `[\|\| e \|\|]` | Delay `e`; produce a code value |
| Escape (splice) | `~e` / `.~e` | `${ e }` | `$$e` | Run `e` now, insert the resulting code into the enclosing bracket |
| Run | `run e` / `Runcode.run e` | `staging.run(e)` | (none at run time) | Compile and execute a code value in the current stage |
| Lift | `lift e` | `Expr(v)` / `ToExpr` | `lift` | Turn a ground value into a code literal |

Sources: [Taha and Sheard](https://static.aminer.org/pdf/PDF/000/538/255/multi_stage_programming_with_explicit_annotations.pdf), [BER MetaOCaml page](https://docs.huihoo.com/okmij.org/ftp/ML/MetaOCaml.html), [Scala 3 staging](https://scala-lang.org/api/docs/metaprogramming/staging.html). The MetaML paper says bracket is "the primary means for delaying a computation", that escape may appear only inside brackets, and that run acts like `eval`.

**Cross-stage persistence (CSP).** MetaML lets a variable bound in an earlier stage be used in a later one: the generated code refers to the existing value instead of a syntactic copy ([Taha and Sheard](https://static.aminer.org/pdf/PDF/000/538/255/multi_stage_programming_with_explicit_annotations.pdf)). This is convenient for run-time staging (the code can point at a live closure) but impossible when code must be printed to a file or compiled separately, which is why systems that emit source text (Terra to LLVM, BuildIt to C) or offshore to C restrict it.

### Staging Is Hand-Written Binding-Time Analysis
*An offline partial evaluator first labels every value static or dynamic, then specializes. Staging asks the programmer to write those labels into the program.*

[[Partial Evaluation and Self-Specializing Interpreters]] covers the partial evaluation equation. For a program $p$ with static input $s$ and dynamic input $d$, a specializer `mix` satisfies

$$
[\![p]\!](s, d) = [\![\, [\![\texttt{mix}]\!](p, s) \,]\!](d)
$$

*In words: specializing $p$ to $s$ and running the result on $d$ gives the same answer as running $p$ on both.* An offline partial evaluator gets there in two steps: a binding-time analysis marks every expression static or dynamic, then a specializer executes the static parts and emits the dynamic ones.

A staged program is the annotated program written by hand. Static parts are ordinary code; dynamic parts sit inside brackets (or have a `Rep`/`dyn` type); escapes are where static results get plugged into dynamic code. Running the present stage *is* the specializer. Taha and Sheard say exactly this: staging annotations are manual BTA, and they relate MetaML to Glück and Jørgensen's multi-level BTA ([PEPM 1997](https://static.aminer.org/pdf/PDF/000/538/255/multi_stage_programming_with_explicit_annotations.pdf)). In PE terms, a staged program is a hand-written *generating extension*: the program that `mix` would produce if you specialized `mix` to $p$.

Taha's three-step method makes this a programming discipline ([*A Gentle Introduction*](https://www.infosun.fim.uni-passau.de/cl/lehre/sem-ws1516/Multistage.pdf)):

1. Write and test the unstaged program.
2. Reshape its data structures so they can be split by stage ("binding-time engineering", borrowed from PE).
3. Add annotations, then check the staged version gives the same results and the expected speed.

### Run-Time Staging vs Compile-Time Staging
*The generator can run while your program runs (then compile and call the result), or while your program compiles (then the result is part of the binary). The two have different costs and different safety stories.*

| | Run-time staging | Compile-time staging |
|---|---|---|
| Generator runs | In the running program, with real input | Inside the compiler, before the program exists |
| Needs at run time | A compiler or code generator (MetaOCaml's `Runcode.run`, Scala's `staging.Compiler`, an LLVM JIT) | Nothing; the result is ordinary code |
| Specializes on | Data only known at run time: a query, a file format, a matrix read from disk | Constants known at build time: types, sizes, config |
| Examples | MetaML, BER MetaOCaml, Scala LMS, Scala 3 `staging.run`, Terra (JIT mode) | Template Haskell, Typed TH, Scala 3 macros, MacoCaml, Stageleft, Zig `comptime`, C++ templates and `constexpr` |
| Closest cousin | [[JIT Compilation]] driven by the programmer | Macros; [[Monomorphization]] |

MacoCaml's authors frame the split directly: MetaML-style systems have "no compile-time bindings, top-level splices, or compile-time evaluation", while macros need a *phase distinction* so that compile-time heaps and compile-time-only definitions can be erased before run time ([ICFP 2023](https://www.cl.cam.ac.uk/~jdy22/papers/macocaml-staging-composable-and-compilable-macros.pdf)). Scala 3 unifies the two with one quote/splice design: a splice outside any quote is a macro, a quote passed to `staging.run` is run-time staging ([Stucki, Biboudis and Odersky, GPCE 2018](https://infoscience.epfl.ch/record/257176/files/A%20Practical%20Unification%20of%20Multi-stage%20Programming%20and%20Macros.pdf?version=1); [Scala 3 reference](https://scala-lang.org/api/docs/metaprogramming/staging.html)).

## ***How We Got Here***
---
*Staging grew out of partial evaluation's two-level languages in the early 1990s, became a typed programming discipline with MetaML in 1997, and then split into quote-based languages, type-based libraries and compile-time macro systems.*

```mermaid
timeline
    title Multi-stage programming lineage
    1971 : Futamura projections - specializing an interpreter yields a compiler
    1992 : Nielson and Nielson two-level functional languages
    1997 : Taha and Sheard - MetaML, multi-stage programming with explicit annotations
    2002 : Sheard and Peyton Jones - Template Haskell, compile-time metaprogramming in GHC
    2010 : Rompf and Odersky - Lightweight Modular Staging in Scala (Rep[T])
    2013 : DeVito et al. - Terra, Lua stages a low-level language
    2014 : Kiselyov - BER MetaOCaml system description (FLOPS)
    2017 : strymonas - staged stream fusion in MetaOCaml and LMS
    2018 : LB2 staged query compiler - AnyDSL partial evaluation framework - Scala 3 unifies macros and staging
    2021 : BuildIt - type-based staging in plain C++
    2022 : Typed Template Haskell gets a specification - Kovacs two-level type theory
    2023 : MacoCaml compile-time staging for OCaml
    2026 : Rocq-mechanised semantics of run-time plus compile-time staging
```

- **Two-level languages (late 1980s to early 1990s).** Partial evaluation research (Jones, Gomard, Sestoft; Flemming Nielson and Hanne Riis Nielson's *Two-Level Functional Languages*, 1992 ([Cambridge](https://www.cambridge.org/core/books/abs/twolevel-functional-languages/introduction/119F512D7169FE11D8FCF1921DA52203))) used two-level λ-calculi as the *output* of binding-time analysis: underlined operations are dynamic, plain ones static. MetaML's starting point was to "extend Nielsen and Nielsen's two-level notation to an arbitrary number of stages" and treat it as a language programmers write directly ([Taha and Sheard](https://static.aminer.org/pdf/PDF/000/538/255/multi_stage_programming_with_explicit_annotations.pdf)).
- **MetaML (1997).** Taha and Sheard (Oregon Graduate Institute) introduced the four annotations, cross-stage persistence, and a type system that checks the whole multi-stage program once, before the first stage, and so catches phase errors early ([PEPM 1997](https://www.springerprofessional.de/doi/10.1145/258993.259019)). Taha's 1999 thesis developed the semantics ([thesis](https://www.cs.tufts.edu/~nr/cs257/archive/walid-taha/thesis.pdf)).
- **MetaOCaml and BER MetaOCaml (2000s to now).** MetaOCaml carried MetaML's design into OCaml. Oleg Kiselyov's BER ("Bracket, Escape, Run") reimplementation keeps it as a conservative extension of OCaml; since version N100 it checks generated code for scope extrusion, and it states that "A well-typed BER MetaOCaml program generates only well-typed programs" ([MetaOCaml page](https://docs.huihoo.com/okmij.org/ftp/ML/MetaOCaml.html); [FLOPS 2014](https://bibtex.github.io/FLOPS-2014-Kiselyov.html)). Kiselyov's 2018 monograph *Reconciling Abstraction with High Performance* is the long-form guide ([Foundations and Trends](https://nowpublishers.com/article/Details/PGL-038)).
- **Template Haskell (2002).** Sheard and Peyton Jones proposed "compile-time meta-programming" for Haskell, for polytypic programs, macro-like expansion and user-directed optimization, implemented in GHC ([Haskell Workshop 2002](https://www.microsoft.com/en-us/research/publication/template-meta-programming-for-haskell/)). It began untyped (manipulating `Exp` syntax trees); Typed Template Haskell added typed quotations `[|| e ||]` of type `Code m a`, spliced with `$$x` ([GHC user guide](https://ghc.gitlab.haskell.org/ghc/doc/users_guide/exts/template_haskell.html)).
- **Lightweight Modular Staging (2010).** Rompf and Odersky (EPFL) staged Scala "using only types to distinguish the two stages": change `Double` to `Rep[Double]` and the operations on it build an IR instead of computing ([CACM 2012](https://infoscience.epfl.ch/record/178274/files/lms-cacm2012.pdf); [GPCE 2010 record](https://infoscience.epfl.ch/record/150347)). Delite, LegoBase, LB2 and Flare grew on it.
- **Terra (2013).** DeVito et al. used Lua as the meta language to "stage the execution of a novel low-level language, Terra", which can run without Lua's runtime ([Terra publications](https://terralang.org/publications.html)).
- **AnyDSL (2018).** Leißa et al. went the other way: an *online* partial evaluator over the Thorin CPS IR, steered by per-parameter filters, so removing the annotations leaves the same program running unspecialized ([OOPSLA 2018](https://www.compilers.cs.uni-saarland.de/papers/anydsl.pdf)).
- **Scala 3 (2018 onward).** Quotes and splices replaced Scala 2's macro system, with run-time staging as a library ([GPCE 2018](https://infoscience.epfl.ch/record/257176/files/A%20Practical%20Unification%20of%20Multi-stage%20Programming%20and%20Macros.pdf?version=1)).
- **BuildIt (2021).** Brahmakshatriya and Amarasinghe (MIT) brought type-based staging to C++ as a pure library, extracting control flow by re-executing the generator ([CGO 2021](https://commit.csail.mit.edu/papers/2021/ajay-cgo21-buildit.pdf)).
- **Types and semantics (2022 onward).** *Staging with Class* gave Typed Template Haskell a sound treatment of type classes ([POPL 2022](https://www.cl.cam.ac.uk/~jdy22/papers/staging-with-class.pdf)); Kovács showed staging for a full dependent type theory via [[Normalization by Evaluation|staging-by-evaluation]] ([ICFP 2022](https://arxiv.org/pdf/2209.09729)); MacoCaml added compile-time staging to OCaml ([ICFP 2023](https://www.cl.cam.ac.uk/~jdy22/papers/macocaml-staging-composable-and-compilable-macros.pdf)).

## ***How It Works***
---
*A staged program is ordinary code in which some values are code. Running it builds a residual program; the interesting engineering is in how the later stage is marked, how sharing and scoping are kept correct, and what guarantees the generated code gets.*

### Worked Example: Staging power in Four Systems
*Computing $x^n$ with $n$ known early is the "hello world" of staging: the recursion on $n$ runs in the present stage and only the multiplications are left.*

**Unstaged (OCaml).** From Taha's tutorial ([*A Gentle Introduction*](https://www.infosun.fim.uni-passau.de/cl/lehre/sem-ws1516/Multistage.pdf)):

```ocaml
let rec power (n, x) =
  match n with
    0 -> 1
  | n -> x * (power (n-1, x))
```

**Staged (MetaOCaml).** `x` becomes code; `n` stays a plain integer. Brackets build the multiplication, escapes splice in the recursive result:

```ocaml
let rec power (n, x) =
  match n with
    0 -> .<1>.
  | n -> .<.~x * .~(power (n-1, x))>.

let power2 = Runcode.run .<fun x -> .~(power (2, .<x>.))>.
```

Taha writes the specializer with the older `.!` run operator, which BER MetaOCaml now spells `Runcode.run`. He says the result "behaves exactly as if we had defined it 'by hand' to be fun x -> 1*x*x" ([tutorial](https://www.infosun.fim.uni-passau.de/cl/lehre/sem-ws1516/Multistage.pdf); [MetaOCaml page](https://docs.huihoo.com/okmij.org/ftp/ML/MetaOCaml.html)). The recursion, the match on `n` and the call overhead all ran during generation and are gone.

**Compile-time (MacoCaml).** The same generator as a macro, spliced at top level so it runs while the program is compiled ([ICFP 2023](https://www.cl.cam.ac.uk/~jdy22/papers/macocaml-staging-composable-and-compilable-macros.pdf)):

```ocaml
macro rec mpower' n x = (* int -> int expr -> int expr *)
  if n = 0 then << 1 >> else << $x * $(mpower' (n - 1) x) >>
macro mpower n = << fun x -> $(mpower' n <<x>>) >>

let power5 = $(mpower 5)
(* residual: fun x -> x * (x * (x * (x * (x * 1)))) *)
```

**Run-time (Scala 3).** Quotes `'{...}` and splices `${...}`, compiled at run time by an embedded compiler ([Scala 3 reference](https://scala-lang.org/api/docs/metaprogramming/staging.html)):

```scala
given staging.Compiler = staging.Compiler.make(getClass.getClassLoader)

val power3: Double => Double = staging.run {
  val code = '{ (x: Double) => ${ unrolledPowerCode('x, 3) } }
  println(code.show)   // ((x: scala.Double) => x.*(x.*(x)))
  code
}
power3(2.0)            // 8.0
```

(`unrolledPowerCode` is the same recursive generator as above, written with Scala quotes; the reference defines it on its macros page. The project needs the `scala3-staging` library.)

**Type-based (LMS, sketch).** No quotes at all: the exponent is an `Int`, the base is a `Rep[Double]`, and `*` on `Rep` values builds IR nodes. Following the CACM paper's description ([Rompf and Odersky](https://infoscience.epfl.ch/record/178274/files/lms-cacm2012.pdf)):

```scala
trait Power { this: Arith =>
  def power(b: Rep[Double], n: Int): Rep[Double] =
    if (n == 0) 1.0 else b * power(b, n - 1)
}
```

Because `n` is known while the generator runs, the `if` and the recursion happen at generation time; what remains in the IR is a chain of multiplications, which smart constructors can then simplify (for example `x * 1` to `x`).

### Staging an Interpreter Gives a Compiler
*Annotate an interpreter so that the program being interpreted is static and its input is dynamic, and running the annotated interpreter on a program emits compiled code for it. This is the first Futamura projection, done by hand.*

```mermaid
flowchart LR
    P[Source program<br/>static] --> SI[Staged interpreter<br/>present stage runs]
    SI --> C[Residual code<br/>no dispatch left]
    C -->|run, or emit and compile| R[Native or VM code]
    D[Program input<br/>dynamic] --> R
    R --> O[Output]
```

Taha's tutorial stages an interpreter for a small language, *lint*. The variable case becomes `Var s -> env s`, the integer case `Int i -> .<i>.`, and staging the factorial program yields

```ocaml
.<let rec f = fun x -> if x = 0 then 1 else x * (f (x - 1)) in (f 10)>.
```

which he calls "exactly the same code that we would have written by hand for that specific program". On MetaOCaml's bytecode backend, the simple interpreter ran at 1,570% of hand-written OCaml's time on `fact 10`; the staged one at 100%; a staged, CPS-converted version with inlining at 87 to 90% ([*A Gentle Introduction*, §3.8](https://www.infosun.fim.uni-passau.de/cl/lehre/sem-ws1516/Multistage.pdf)). The CPS step matters: an interpreter written in direct style with error handling stages poorly (417%), and converting it to [[CPS and ANF|continuation-passing style]] lets the error checks resolve at generation time. That is binding-time engineering in practice.

BuildIt shows the same trick in C++: a staged BrainFuck interpreter outputs, for `+[+[+[-]]]`, triply nested `while` loops that do not exist anywhere in the interpreter source ([CGO 2021](https://commit.csail.mit.edu/papers/2021/ajay-cgo21-buildit.pdf)). [[Regular Expression Engines]] that compile a pattern to code are another instance, and [[Partial Evaluation and Self-Specializing Interpreters]] covers the automatic version (Truffle, PyPy, weval).

### Quotes vs Types: Two Ways to Mark the Later Stage
*Quote-based systems mark later-stage code syntactically; type-based systems mark it by type and use operator overloading. The choice decides whether you can analyze and rewrite the generated code.*

| | Quote-based (MetaOCaml, TH, Scala 3, Terra, MacoCaml) | Type-based (LMS, BuildIt, Stageleft partly) | Annotated online PE (AnyDSL) |
|---|---|---|---|
| How later-stage code is marked | Brackets and escapes in the source | A wrapper type: `Rep[T]`, `dyn<T>` | Filters on parameters: `@(?n)`, `$e` to block |
| Moving code between stages | Add or remove brackets | Change a declared type | Edit the filter |
| What the generator produces | An opaque code value (MetaOCaml) or a syntax tree (TH) | A graph IR you can rewrite | Specialized Thorin IR |
| Optimizing generated code | Usually left to the downstream compiler; MetaOCaml code is a "black box" that can be combined but not inspected | Smart constructors, CSE, DCE and fusion during generation | Standard compiler passes after PE |
| Control flow on later-stage values | Written inside brackets | Needs language support (Scala-Virtualized) or BuildIt's re-execution | Ordinary |

**LMS's graph IR.** Each staged operation is a smart constructor. LMS stores definitions in a "sea of nodes" graph (see [[Sea of Nodes]]), gives each a symbol much like [[CPS and ANF|A-normal form]], and looks up structurally equal nodes before creating one, which yields global value numbering for free. Rewrites such as `x * 1 → x` are stackable traits, and unused nodes are dropped at emission. Because staged operations are combinators applied in order, evaluation order is kept and work is not duplicated ([CACM 2012](https://infoscience.epfl.ch/record/178274/files/lms-cacm2012.pdf)). Turning a naive FFT into a staged one took about two lines, and the output was a fixed butterfly network with no branches or intermediate structures.

**BuildIt's re-execution.** C++ cannot overload `if` or `while`. When a `dyn<bool>` is used as a condition, BuildIt *forks*: it re-runs the generator down the true path and the false path and merges the two ASTs into an if-then-else. *Static tags* (a stack trace plus a snapshot of live static variables) identify when two executions reached the same point, so BuildIt can trim duplicated suffixes, memoize, and turn a revisited tag into a loop. Without memoization the number of builder contexts grows as $2^{\text{iter}+1}-1$; with it, as $2\cdot\text{iter}+1$ (41 contexts in 0.01 s instead of about 2.1 million in 96 s at 20 iterations) ([CGO 2021](https://commit.csail.mit.edu/papers/2021/ajay-cgo21-buildit.pdf)).

```cpp
// BuildIt style (sketch from the paper's description)
dyn<int> power(dyn<int> x, static<int> n) {
  dyn<int> r = 1;
  for (static<int> i = 0; i < n; i = i + 1)   // static loop: unrolled
    r = r * x;                                  // dyn ops: emitted as code
  return r;
}
```

**AnyDSL's filters.** `@(?n)` on a parameter means "specialize when `n` is a constant at the call site"; `$e` hides a value from that test to stop specialization. The authors argue that "the author of a function knows best when and how that function is to be partially evaluated" and that, unlike quote- or type-based staging, deleting the annotations leaves a correct unspecialized program ([OOPSLA 2018](https://www.compilers.cs.uni-saarland.de/papers/anydsl.pdf)).

### Let-Insertion, Code Duplication and Scope Extrusion
*Naively splicing code can copy an expensive expression into many places; fixing that by inserting `let` bindings can move code outside the scope of its variables. This pair of problems is the main correctness hazard in staging.*

Splicing a code value twice copies it twice. In `.<.~e + .~e>.`, the expression `e` is computed twice at run time, and if `e` has side effects, the meaning changes too. The fix is *let-insertion*: emit `let t = e in ...` and splice `t`. But the `let` must often be placed higher up than the generator that wants it, which is non-compositional; implementations historically used control effects (shift/reset; see [[Effect Handlers and Delimited Continuations]]) or mutable state to float bindings upward.

Floating a binding too high causes *scope extrusion*: the bound expression mentions a variable whose binder is further in, so the generated code has an unbound or wrongly bound variable. Kiselyov and Yallop's *Let (Rec) Insertion Without Effects, Lights or Magic* gives a denotational semantics with "virtual" bindings that float up until a `let locus` marker turns them into real `let`/`let rec`; it guided let(rec) insertion in MetaOCaml N111 ([preprint, 2022](https://www.cl.cam.ac.uk/~jdy22/papers/let-rec-insertion-without-effects-lights-or-magic-pepm.pdf)). BER MetaOCaml also checks for scope extrusion when code is built, so the "well-typed generator gives well-typed code" guarantee holds even when effects are used during generation ([MetaOCaml page](https://docs.huihoo.com/okmij.org/ftp/ML/MetaOCaml.html)).

Let-insertion is also what makes the staged program's meaning match the unstaged one. Tan and Wei (2026) model automatic let-insertion as a control effect in a type-and-effect system (see [[Effect Types]]) and prove, with logical relations, that a well-typed two-stage program that evaluates to `code t₂` produces a `t₂` contextually equivalent to the program with its annotations erased, including with mutable references in the second stage ([arXiv 2606.30854](https://arxiv.org/abs/2606.30854)).

### Type Safety of Generated Code
*The selling point of typed staging is that a type-correct generator cannot produce ill-typed code. Getting that guarantee to survive effects, type classes and dependent types has taken thirty years.*

- **MetaML** type-checks once, before the first stage, so phase errors are caught early and all later stages are type-safe ([Taha and Sheard](https://static.aminer.org/pdf/PDF/000/538/255/multi_stage_programming_with_explicit_annotations.pdf)).
- **Effects** break naive proofs because of scope extrusion; BER MetaOCaml adds a run-time check rather than a static one.
- **Type classes.** In Typed Template Haskell a class method inside a quote elaborates to a dictionary that may be bound at level 0 but used at level 1. *Staging with Class* shows GHC 9.0.1 rejecting a reasonable example and argues the implementation was unsound; it fixes this with staged constraints `CodeC C` and proves that "well-typed, well-staged source programs always elaborate to well-typed, well-staged core programs" ([POPL 2022](https://www.cl.cam.ac.uk/~jdy22/papers/staging-with-class.pdf)).
- **Dependent types.** In Kovács's two-level type theory, level-1 (meta) types "are staged away" and quote and splice are definitional inverses; staging is computed by evaluation in a presheaf model, like [[Normalization by Evaluation]], and the output contains no splices ([ICFP 2022](https://arxiv.org/pdf/2209.09729)). See [[Dependent and Refinement Types]].
- **Run-time plus compile-time.** Li, Kramarz, Xie and Yallop's λ$run calculus is described as the first to combine MetaML-style `run` with top-level splices; their Rocq 9.0 proofs cover type soundness, elaboration soundness and phase distinction, and they found and fixed a missing precondition in MacoCaml's elaboration-soundness statement ([OOPSLA 2026](https://www.cl.cam.ac.uk/~jdy22/papers/mechanised-semantics-of-multi-stage-programming.pdf); see [[Mechanized Language Specifications]]).

### What People Build With It
*Staging pays off where an interpreter or a combinator library sits on a hot path and its "program" is known before its data.*

| Domain | System | What staging removes | Result reported |
|---|---|---|---|
| Database queries | LB2 (Scala LMS, emits C) | Operator tree and iterator dispatch; a query compiler is "a staged query interpreter" | About 1,100 modified lines vs about 2,800 for DBLAB; 2 to 3x faster than HyPer on TPC-H Q3, Q11, Q16, Q18 at SF10 single-core, HyPer 2 to 3x faster on Q2, Q17 ([SIGMOD 2018](https://www.cs.purdue.edu/homes/rompf/papers/tahboub-sigmod18.pdf)) |
| Stream libraries | strymonas (MetaOCaml and LMS) | Closures, tuples, intermediate streams | "The generated code has no closures, tuples or other heap-allocated structures"; matches hand-written loops ([POPL 2017](https://arxiv.org/pdf/1612.06668)) |
| Sparse tensor compilers | TACO level formats in BuildIt | Hand-built IR construction for lowering | Same generated code as the hand-built version, written as library code ([CGO 2021](https://commit.csail.mit.edu/papers/2021/ajay-cgo21-buildit.pdf)) |
| Image processing, ray tracing, sequence alignment | AnyDSL | Generic traversal and stencil code | Blur 1.99 vs Halide's 1.77 Gpixel/s on CPU; ray tracing mostly within 10% of Embree and OptiX-era kernels ([OOPSLA 2018](https://www.compilers.cs.uni-saarland.de/papers/anydsl.pdf)) |
| Parallel DSLs | Delite (LMS) | DSL abstraction overhead; enables loop fusion for CPUs and GPUs | ([CACM 2012](https://infoscience.epfl.ch/record/178274/files/lms-cacm2012.pdf)) |
| Numerics | MetaOCaml | Generic FFT, Gaussian elimination, stencils | Listed applications on the MetaOCaml page ([MetaOCaml](https://docs.huihoo.com/okmij.org/ftp/ML/MetaOCaml.html)) |
| Program synthesis | staged miniKanren | Interpretive overhead on known parts of a sketch | "Significant performance gains" across synthesis problems ([PLDI 2025](https://pldi25.sigplan.org/details/pldi-2025-papers/65/Multi-stage-Relational-Programming)); see [[Program Synthesis]] |

The GPU side of the vault has the same pattern: [[Query Compilation and JIT on GPUs]], and kernel DSLs in [[GPU Kernel Compilers]] that build kernels from Python before compiling them.

## ***Where It Is Now***
---
*As of December 2026, staging is stable in OCaml, Scala and Haskell, spreading to Rust and C++ as libraries, and the theory is moving into proof assistants. The open frontier is making staged programs provably equivalent to the code they replace.*

- **BER MetaOCaml N153 (May 2025).** opam's `ocaml-variants.5.3.0+BER` package is "BER-N153 MetaOCaml", published 6 May 2025 and maintained by Jeremy Yallop, so MetaOCaml now follows OCaml 5 ([opam](https://opam.ocaml.org/packages/ocaml-variants/ocaml-variants.5.3.0+BER/)). Earlier variants (4.11.1, 4.14.1) remain listed.
- **Scala 3.** Run-time staging is a standard library module: add `scala3-staging`, make a `staging.Compiler`, call `staging.run` ([Scala 3 reference](https://scala-lang.org/api/docs/metaprogramming/staging.html)). Macros use the same quotes and splices.
- **Rust: Stageleft.** Stageleft calls itself "Type-safe staged programming for Rust"; `q!(...)` "quotes code, which means that it will be spliced into the final generated code", staged functions are marked `#[stageleft::entry]`, and `build.rs` scripts generate the final crate ([README](https://docs.rs/crate/stageleft/0.7.0/source/README.md)). Version 0.16.0 is dated 17 September 2026, and its repository lives under the Hydro project's GitHub organization ([docs.rs](https://docs.rs/crate/stageleft/latest)).
- **C++: BuildIt keeps growing.** The PLDI 2024 tutorial says BuildIt DSLs target parallel CPUs, GPUs "and now FPGAs", and that debugging support can be added "without a single line of code change" via D2X ([PLDI 2024 tutorial](https://pldi24.sigplan.org/details/pldi-2024-tutorials/3/Democratizing-DSL-development-with-the-BuildIt-Framework); [D2X, CGO 2023](https://commit.csail.mit.edu/papers/2023/ajay-cgo23-d2x.pdf)). Talks there covered NetBlocks, a hybrid IR for BuildIt, and fusion of general-purpose code.
- **Mechanised semantics (April 2026).** The λ$run family in Rocq 9.0 (constructive, axiom-free, locally nameless) proves type soundness for run-time and compile-time staging together, with extensions for cross-stage persistence and multi-level use ([OOPSLA 2026](https://www.cl.cam.ac.uk/~jdy22/papers/mechanised-semantics-of-multi-stage-programming.pdf)).
- **Semantics preservation (2026).** Tan and Wei's preprint (v2, August 2026) claims a "simple and definitive answer" to Inoue and Taha's question of when staging annotations preserve semantics, for typed two-stage calculi with let-insertion and references; the metatheory is mechanized ([arXiv 2606.30854](https://arxiv.org/abs/2606.30854)).
- **Staging outside functional programming.** Multi-stage relational programming (Ballantyne, Sanna, Hemann, Byrd and Amin, PLDI 2025) stages miniKanren relational interpreters so only the unknown "holes" are interpreted at run time ([PLDI 2025](https://pldi25.sigplan.org/details/pldi-2025-papers/65/Multi-stage-Relational-Programming)).
- **Compile-time evaluation as the mainstream form.** Most programmers meet staging as compile-time evaluation: Zig passes types as `comptime` values and resolves `inline for`, `if` and `switch` at compile time ([Loris Cro, 2019](https://kristoff.it/blog/what-is-zig-comptime/)); C++ has `constexpr` and templates. These run code early but do not build typed code values, so they sit beside MSP rather than inside it; see the planned [[Compile-Time Function Evaluation]].

## ***Trade-offs & Open Problems***
---
*Staging gives control and guarantees at the cost of annotation work, tooling and, for run-time staging, a compiler in the loop. The hard research problems are effects, sharing, and proving the staged program means the same thing.*

| Trade-off | Detail |
|---|---|
| Annotation burden | You do the binding-time analysis. Programs often need restructuring first (CPS, splitting data structures by stage); Taha's interpreter needed CPS to stage error handling well. |
| Code-size blow-up | Unrolling on a static value multiplies code. Without memoization BuildIt's extraction was exponential in loop iterations; generators must decide what to leave as loops. |
| Sharing and evaluation order | Splicing duplicates code; let-insertion fixes it but risks scope extrusion. Systems use control effects, run-time checks or virtual bindings, each with costs. |
| Run-time compile cost | Run-time staging pays generation plus compilation at run time (Scala's embedded compiler, MetaOCaml's `Runcode`), so it only wins when the generated code runs long enough. See [[Tiering Policies and Warm-up]] for the JIT version of this trade. |
| Inspecting generated code | MetaOCaml code values are opaque, which keeps hygiene and types simple but rules out rewriting them; LMS's IR allows optimization during generation but is a bigger framework (about 7k lines per the LB2 paper). |
| Cross-stage persistence | Convenient for in-process staging, unusable when code must be printed, offshored to C or compiled separately. |
| Debugging | Errors show up in generated code the programmer never wrote. D2X exists because this is a real barrier ([CGO 2023](https://commit.csail.mit.edu/papers/2023/ajay-cgo23-d2x.pdf)). |
| Language features | Type classes, modules and dependent types each needed new theory (*Staging with Class*, MacoCaml's module levels, 2LTT). |

Open problems:

- **Semantics preservation with more effects.** Tan and Wei cover references in the second stage; exceptions, control effects and concurrency in generators remain open in mechanized form.
- **Static scope-extrusion safety.** Kiselyov and Yallop left a type system preventing scope extrusion under let-insertion as future work; BER MetaOCaml still relies on a dynamic check.
- **Automating the annotations back.** Annotated PE (AnyDSL) and online PE (Truffle, weval) sit between full staging and full automation; how little annotation is enough remains a design question ([[Partial Evaluation and Self-Specializing Interpreters]]).
- **Mainstream adoption.** Staging is standard in research DSLs and query compilers but rare in everyday code outside macros and compile-time evaluation; Stageleft and BuildIt are attempts to bring it to systems languages without compiler changes.

## ***Resources***
---
*Start with Taha's tutorial for the idea, the MetaOCaml and LMS papers for the two main styles, then the 2022 to 2026 papers for types and semantics.*

**Foundations and tutorials**
- [Multi-Stage Programming with Explicit Annotations](https://static.aminer.org/pdf/PDF/000/538/255/multi_stage_programming_with_explicit_annotations.pdf): Walid Taha and Tim Sheard, PEPM 1997 ([ACM record](https://www.springerprofessional.de/doi/10.1145/258993.259019)). MetaML's four annotations.
- [Multi-Stage Programming: Its Theory and Applications](https://www.cs.tufts.edu/~nr/cs257/archive/walid-taha/thesis.pdf): Walid Taha, PhD thesis, 1999.
- [A Gentle Introduction to Multi-stage Programming](https://www.infosun.fim.uni-passau.de/cl/lehre/sem-ws1516/Multistage.pdf): Walid Taha, LNCS 3016, 2004. The power and lint interpreter examples.
- [Reconciling Abstraction with High Performance: A MetaOCaml approach](https://nowpublishers.com/article/Details/PGL-038): Oleg Kiselyov, Foundations and Trends in Programming Languages, 2018.

**Systems**
- [BER MetaOCaml](https://docs.huihoo.com/okmij.org/ftp/ML/MetaOCaml.html) and [The Design and Implementation of BER MetaOCaml](https://bibtex.github.io/FLOPS-2014-Kiselyov.html): Oleg Kiselyov, FLOPS 2014; [opam package N153](https://opam.ocaml.org/packages/ocaml-variants/ocaml-variants.5.3.0+BER/).
- [Lightweight Modular Staging](https://infoscience.epfl.ch/record/178274/files/lms-cacm2012.pdf): Tiark Rompf and Martin Odersky, CACM 2012 (GPCE 2010 original: [record](https://infoscience.epfl.ch/record/150347)).
- [BuildIt](https://commit.csail.mit.edu/papers/2021/ajay-cgo21-buildit.pdf): Ajay Brahmakshatriya and Saman Amarasinghe, CGO 2021; [D2X](https://commit.csail.mit.edu/papers/2023/ajay-cgo23-d2x.pdf), CGO 2023; [PLDI 2024 tutorial](https://pldi24.sigplan.org/details/pldi-2024-tutorials/3/Democratizing-DSL-development-with-the-BuildIt-Framework).
- [Template Meta-programming for Haskell](https://www.microsoft.com/en-us/research/publication/template-meta-programming-for-haskell/): Tim Sheard and Simon Peyton Jones, Haskell Workshop 2002.
- [Scala 3 run-time multi-stage programming](https://scala-lang.org/api/docs/metaprogramming/staging.html) and [A Practical Unification of Multi-stage Programming and Macros](https://infoscience.epfl.ch/record/257176/files/A%20Practical%20Unification%20of%20Multi-stage%20Programming%20and%20Macros.pdf?version=1): Stucki, Biboudis and Odersky, GPCE 2018.
- [Terra publications](https://terralang.org/publications.html): DeVito et al., PLDI 2013 and later.
- [AnyDSL: A Partial Evaluation Framework for Programming High-Performance Libraries](https://www.compilers.cs.uni-saarland.de/papers/anydsl.pdf): Leißa et al., OOPSLA 2018.
- [MacoCaml: Staging Composable and Compilable Macros](https://www.cl.cam.ac.uk/~jdy22/papers/macocaml-staging-composable-and-compilable-macros.pdf): Xie, White, Nicole and Yallop, ICFP 2023.
- [Stageleft](https://docs.rs/crate/stageleft/latest) ([README](https://docs.rs/crate/stageleft/0.7.0/source/README.md)): staged programming for Rust, Hydro project.
- [What is Zig's comptime?](https://kristoff.it/blog/what-is-zig-comptime/): Loris Cro, 2019.

**Applications**
- [How to Architect a Query Compiler, Revisited](https://www.cs.purdue.edu/homes/rompf/papers/tahboub-sigmod18.pdf): Tahboub, Essertel and Rompf, SIGMOD 2018 (LB2).
- [Stream Fusion, to Completeness](https://arxiv.org/pdf/1612.06668): Oleg Kiselyov, Aggelos Biboudis, Nick Palladinos and Yannis Smaragdakis, POPL 2017 (strymonas).
- [Multi-stage Relational Programming](https://pldi25.sigplan.org/details/pldi-2025-papers/65/Multi-stage-Relational-Programming): Ballantyne, Sanna, Hemann, Byrd and Amin, PLDI 2025.

**Types and semantics**
- [Let (Rec) Insertion Without Effects, Lights or Magic](https://www.cl.cam.ac.uk/~jdy22/papers/let-rec-insertion-without-effects-lights-or-magic-pepm.pdf): Kiselyov and Yallop, 2022.
- [Staging with Class: A Specification for Typed Template Haskell](https://www.cl.cam.ac.uk/~jdy22/papers/staging-with-class.pdf): Xie, Pickering, Löh, Wu, Yallop and Wang, POPL 2022.
- [Staged Compilation with Two-Level Type Theory](https://arxiv.org/pdf/2209.09729): András Kovács, ICFP 2022.
- [Mechanised Semantics of Multi-stage Programming](https://www.cl.cam.ac.uk/~jdy22/papers/mechanised-semantics-of-multi-stage-programming.pdf): Li, Kramarz, Xie and Yallop, OOPSLA 2026.
- [When Do Staging Annotations Preserve Semantics?](https://arxiv.org/abs/2606.30854): Jun Tan and Guannan Wei, arXiv 2026.

## ***Related Notes***
---
*Staging is partial evaluation by hand; these notes cover the automatic version, the machinery it reuses, and the places generated code ends up.*

- [[Partial Evaluation and Self-Specializing Interpreters]] — The automatic counterpart: Futamura projections, binding-time analysis, Truffle and PyPy.
- [[Normalization by Evaluation]] — Staging-by-evaluation for two-level type theory; type-directed partial evaluation.
- [[Compile-Time Function Evaluation]] — Planned: constexpr, Zig `comptime`, Rust const eval; running code early without code values.
- [[Supercompilation]] — Planned: Turchin's driving and deforestation, an automatic cousin of staged fusion.
- [[Quickening and Interpreter Specialization]] — Planned: interpreters that specialize themselves at run time, with no annotations.
- [[Monomorphization]] — Compile-time specialization of generics, the most widespread staging-like transformation.
- [[Classic Optimizations]] — Constant folding and inlining, the work the present stage does by construction.
- [[JIT Compilation]] — Run-time code generation driven by profiles instead of programmer annotations.
- [[Copy-and-Patch Compilation]] — Code templates compiled ahead of time and instantiated by patching, a very cheap second stage.
- [[CPS and ANF]] — CPS for binding-time engineering; ANF-style symbols in LMS's IR.
- [[Effect Handlers and Delimited Continuations]] — Shift/reset as the classic implementation of let-insertion.
- [[Effect Types]] — Let-insertion tracked as an effect in recent semantics-preservation proofs.
- [[Sea of Nodes]] — The graph IR style LMS uses for staged code.
- [[Dependent and Refinement Types]] — Two-level type theory brings staging to dependent types.
- [[Mechanized Language Specifications]] — The Rocq development of run-time plus compile-time staging.
- [[Regular Expression Engines]] — Compiling a regex is specializing a matcher to a pattern.
- [[Program Synthesis]] — Staged relational interpreters for synthesis from sketches.
- [[GPU Kernel Compilers]] — Python-embedded kernel DSLs that build code before compiling it.
- [[Query Compilation and JIT on GPUs]] — Query compilers on GPUs, the domain where LB2-style staging pays off.
- [[Tiering Policies and Warm-up]] — When paying to generate code at run time is worth it.
- [[High-Level Synthesis from Functional Languages]] — Chisel and Lava as staged programs whose second stage is a circuit.
