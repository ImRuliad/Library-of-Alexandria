---
tags:
  - compilers
  - foundations
  - type-systems
  - gradual-typing
  - casts
  - blame
  - typed-racket
  - typescript
  - python
status: complete
sources:
  - https://www.schemeworkshop.org/2006/13-siek.pdf
  - https://khoury.northeastern.edu/~samth/dls-slides.pdf
  - https://samth.github.io/gradual-typing-bib
  - https://users.cs.northwestern.edu/~robby/pubs/papers/esop2009-wf.pdf
  - http://www.ccs.neu.edu/home/amal/papers/blameall.pdf
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.SNAPL.2015.274
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol032-snapl2015/LIPIcs.SNAPL.2015.274/LIPIcs.SNAPL.2015.274.pdf
  - https://popl16.sigplan.org/details/POPL-2016-papers/59/Abstracting-Gradual-Typing
  - https://pleiad.cl/_media/people/etanter/agt.pdf
  - https://popl16.sigplan.org/details/POPL-2016-papers/19/Is-Sound-Gradual-Typing-Dead-
  - https://www.ccs.neu.edu/home/asumu/slides/popl-2016-01-21.pdf
  - https://scholarworks.iu.edu/dspace/items/131d8f23-1943-45ae-86c3-28a6a526f0e0/full
  - https://www.cs.cornell.edu/~ross/publications/nomalive
  - https://arxiv.org/abs/1902.07808
  - https://arxiv.org/pdf/1802.06375
  - https://pldi19.sigplan.org/details/pldi-2019-papers/54/Toward-Efficient-Gradual-Typing-for-Structural-Types-via-Coercions
  - https://par.nsf.gov/servlets/purl/10331159
  - https://docs.racket-lang.org/ts-reference/behavior-of-types.html
  - https://blog.racket-lang.org/2022/11/shallow-typed-racket.html
  - https://arxiv.org/pdf/1807.02786
  - https://arxiv.org/abs/1807.04596v3
  - https://gavinbierman.github.io/assets/pdf/ecoop2014.pdf
  - https://typing.python.org/en/latest/spec/concepts.html
  - https://cs.brown.edu/~sk/Publications/Papers/Published/lgmvpk-static-python/
  - https://dart.dev/language/type-system
  - https://elixir-lang.org/blog/2023/09/20/strong-arrows-gradual-typing/
  - https://elixir-lang.org/blog/2026/06/03/elixir-v1-20-0-released
  - https://arxiv.org/pdf/2408.14345
  - https://devforum.roblox.com/t/general-release-luau%E2%80%99s-new-type-solver/4084991
  - https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/
  - https://arxiv.org/pdf/2603.05649
  - https://arxiv.org/abs/2607.13727
  - https://popl17.sigplan.org/details/POPL-2017-papers/35/Big-Types-in-Little-Runtime-Open-World-Soundness-and-Collaborative-Blame-for-Gradual
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Unknown Type and Consistency|The Unknown Type and Consistency]]
    - [[#Casts: Where the Checks Go|Casts: Where the Checks Go]]
    - [[#Blame|Blame]]
    - [[#The Gradual Guarantee|The Gradual Guarantee]]
    - [[#Worked Example: One Bad Call, Four Languages|Worked Example: One Bad Call, Four Languages]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Abstracting Gradual Typing|Abstracting Gradual Typing]]
    - [[#The Semantics Spectrum: Deep, Shallow, Concrete, Erased|The Semantics Spectrum: Deep, Shallow, Concrete, Erased]]
    - [[#Making Casts Cheap|Making Casts Cheap]]
    - [[#Gradual Polymorphism and Parametricity|Gradual Polymorphism and Parametricity]]
    - [[#Typed Racket|Typed Racket]]
    - [[#TypeScript and the Python Checkers|TypeScript and the Python Checkers]]
    - [[#Static Python, Dart and Luau|Static Python, Dart and Luau]]
    - [[#Elixir: Safe Erasure|Elixir: Safe Erasure]]
    - [[#Comparison|Comparison]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Gradual typing lets typed and untyped code live in one program by adding an "unknown" type that the checker treats as compatible with anything. The hard part isn't the type checker; it's deciding what happens at run time where the two kinds of code meet, and that decision splits real languages into very different camps.*

- **The idea.** Add a type `?` (spelled `Any`, `any` or `dynamic()` in real languages) and replace type *equality* with *consistency*: two types are consistent if they agree wherever both are known. Fully annotated programs type check exactly as in the static language; unannotated ones type check like a dynamic language ([Siek & Taha, 2006](https://www.schemeworkshop.org/2006/13-siek.pdf)).
- **The run-time question.** When a value crosses from untyped into typed code, does anything check it? *Sound* gradual languages insert casts (Typed Racket, Reticulated Python, Static Python). *Optional* type systems erase types and check nothing (TypeScript, mypy, Pyright). TypeScript's designers chose this on purpose: its type system "is not statically sound by design" ([Bierman, Abadi & Torgersen, ECOOP 2014](https://gavinbierman.github.io/assets/pdf/ecoop2014.pdf)).
- **Blame and the guarantee.** A failed cast names the boundary responsible, and the *blame theorem* says it is never the more precisely typed side ([Wadler & Findler, ESOP 2009](https://users.cs.northwestern.edu/~robby/pubs/papers/esop2009-wf.pdf)). The *gradual guarantee* says removing annotations never adds static errors and never changes a program's result except to remove cast failures ([Siek et al., SNAPL 2015](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.SNAPL.2015.274)).
- **The price.** Sound casts on higher-order values can be ruinous: in Typed Racket in 2016, only 10.5% of 75,844 mixed configurations ran within 3x of untyped ([Takikawa et al., POPL 2016](https://www.ccs.neu.edu/home/asumu/slides/popl-2016-01-21.pdf)). A decade of work (coercions, transient checks, JITs, mixing deep and shallow types) has cut the median worst case to about 3x ([Greenman, PLDI 2022](https://par.nsf.gov/servlets/purl/10331159)).
- **In December 2026.** TypeScript 7 and the Python checkers keep erasure; Typed Racket offers Deep, Shallow and Optional modes; Elixir 1.20 (June 2026) ships a gradual [[Set-Theoretic Types|set-theoretic]] type system that stays sound without inserting checks.

---

## ***The Problem***

---

*Programs start untyped and grow; teams want types later without rewriting everything at once. The question is what a type annotation should promise when part of the program has none.*

Dynamic languages win early: no annotations, quick prototypes. Static languages win later: errors caught before running, documentation that can't drift, and types a compiler can exploit. Siek and Taha's starting point was that "static and dynamic type systems have well-known strengths and weaknesses", and that a type may be "partially known/unknown at compile time" ([Siek & Taha 2006](https://www.schemeworkshop.org/2006/13-siek.pdf)). Tobin-Hochstadt and Felleisen told the same story as a migration problem: a Scheme budgeting script grows until a client demands a rewrite in C++, when what the author wanted was to add types one module at a time ([Interlanguage Migration, DLS 2006 slides](https://khoury.northeastern.edu/~samth/dls-slides.pdf)).

Three things have to be designed:

| Question | Why it is hard |
|---|---|
| **Static:** when does partly typed code type check? | Ordinary equality rejects `int` vs unknown; "anything goes" accepts everything. Consistency has to sit in between. |
| **Dynamic:** what happens when an untyped value reaches typed code? | A first-order value (a number) can be checked once. A function or a mutable object can't: you only learn it misbehaves when it is called or written to later. |
| **Cost:** how much do those checks cost, and where? | Wrapping every higher-order value in a checking proxy can make a half-typed program far slower than either the fully typed or the untyped version. |

Every real system answers the second question differently, and that answer, more than the checker, decides what the types actually guarantee.

---

## ***Foundations***

---

*Four ideas carry the whole field: the unknown type with its consistency relation, casts inserted at the seams, blame to say which side broke a promise, and the gradual guarantee to say annotations shouldn't change meaning.*

### The Unknown Type and Consistency

*Consistency is equality with "don't know" as a wildcard. It is deliberately not transitive, or the type system would collapse.*

Siek and Taha write `?` for "the dynamic type" and define consistency $\sim$ by four rules ([2006](https://www.schemeworkshop.org/2006/13-siek.pdf)):

$$
\frac{}{\;T \sim T\;} \qquad
\frac{}{\;? \sim T\;} \qquad
\frac{}{\;T \sim ?\;} \qquad
\frac{A_1 \sim B_1 \qquad A_2 \sim B_2}{A_1 \to A_2 \;\sim\; B_1 \to B_2}
$$

**In plain English:** every type is consistent with itself, the unknown type is consistent with everything, and two function types are consistent if their parts are. The paper's intuition is that consistency compares only the parts of two types that are known, like two partial functions that agree wherever both are defined.

Consistency is reflexive and symmetric but not transitive: `int ~ ?` and `? ~ bool` both hold, yet `int ~ bool` must not, or every program would type check. The gradual typing rules are the [[Type Systems and Inference|static rules]] with equality swapped for consistency where a type is compared, for example at function application:

$$
\frac{\Gamma \vdash e_1 : A \to B \qquad \Gamma \vdash e_2 : A' \qquad A' \sim A}{\Gamma \vdash e_1\,e_2 : B}
$$

**In plain English:** you may pass an argument whose type is merely *consistent* with the parameter type. Passing a `?` to an `int` parameter is fine statically; whether it really is an int is now a run-time question.

Two sanity theorems anchor the design. With no `?` anywhere, the gradual system assigns the same types as the simply typed lambda calculus (Siek & Taha's Theorem 1), so typed programs lose nothing. And an untyped program, read with every annotation as `?`, is well typed and behaves as it did in the dynamic language ([Siek et al. 2015, Theorems 1 and 2](https://drops.dagstuhl.de/storage/00lipics/lipics-vol032-snapl2015/LIPIcs.SNAPL.2015.274/LIPIcs.SNAPL.2015.274.pdf)).

The companion relation is *precision*: $T \sqsubseteq T'$ means $T$ is at least as precise as $T'$. Every type is more precise than `?`, base types relate to themselves, and function types relate component by component. Siek et al. note this relation is also known as *naive subtyping* ([SNAPL 2015](https://drops.dagstuhl.de/storage/00lipics/lipics-vol032-snapl2015/LIPIcs.SNAPL.2015.274/LIPIcs.SNAPL.2015.274.pdf)). Precision extends to programs: one program is more precise than another if it is the same program with more precise annotations.

### Casts: Where the Checks Go

*A sound gradual compiler elaborates the source into an internal language with explicit casts wherever the checker relied on consistency rather than equality.*

Wherever the checker accepted $A' \sim A$ with $A' \neq A$, the compiler inserts a cast $\langle A \Leftarrow A' \rangle^{p}$, where $p$ is a *blame label* naming that spot in the source. Where types were equal, nothing is inserted, which is why Siek and Taha could prove "the cost of dynamism is 'pay-as-you-go'" ([2006](https://www.schemeworkshop.org/2006/13-siek.pdf)).

```text
-- source (gradual)                 -- elaborated (cast calculus)
let inc = λ(x : int). x + 1         let inc = λ(x : int). x + 1
let f   = λ(g : ?). g true          let f   = λ(g : ?). (⟨?→? ⇐ ?⟩^q g) (⟨? ⇐ bool⟩ true)
f inc                               f (⟨? ⇐ int→int⟩^p inc)
```

Casts behave differently by type:

- **First-order casts** (to `int`, to `bool`) check the value's run-time tag immediately and either pass it through or fail.
- **Higher-order casts** can't be checked immediately: whether `inc` really is `int → int` can only be judged call by call. Casting a function *wraps* it in a proxy that casts each argument on the way in and each result on the way out. Mutable references and objects need similar proxies on every read and write.

This is the root of every performance story later in this note: proxies allocate, add indirection, and can pile up, one per boundary crossing. It is also how [[Typed Holes and Live Programming|Hazel]] keeps running past a failed check: a failed cast there acts like a hole rather than a crash.

### Blame

*When a cast fails, the error should name the boundary whose promise was broken, and a well-typed side should never be the one named.*

[[Higher-Order Contracts|Contracts]] in Racket already tracked blame; Wadler and Findler's *blame calculus* brought it to gradual types ([ESOP 2009](https://users.cs.northwestern.edu/~robby/pubs/papers/esop2009-wf.pdf)). Each cast $\langle T \Leftarrow S \rangle^{p}$ can fail two ways:

- **Positive blame $p$:** the term inside the cast produced a bad value (the untyped function returned a string).
- **Negative blame $\bar{p}$:** the context misused it (someone called the typed function with a string).

The function-cast wrapper swaps the label at the argument position, which is how negative blame arises. They split ordinary subtyping into *positive* and *negative* subtyping and prove that a cast from $S$ to $T$ can never take positive blame when $S <:^{+} T$, nor negative blame when $S <:^{-} T$. Both together give ordinary subtyping, and positive one way plus negative the other gives naive subtyping (precision). The upshot is the slogan in the title, **well-typed programs can't be blamed**: when a cast between a more precise and a less precise type fails, the less precisely typed side is at fault.

In the elaborated example above, running `f inc` passes `true` into the wrapper around `inc`, whose argument cast $\langle \text{int} \Leftarrow ? \rangle^{\bar p}$ fails. The label is $\bar{p}$: negative blame on cast $p$, so the fault lies with the untyped context `f` that misused `inc`, not with the typed `inc`.

### The Gradual Guarantee

*Siek, Vitousek, Cimini and Boyland noticed "gradual" being stretched to cover any mix of static and dynamic typing, and drew a line: changing annotations should not change behavior.*

By 2015 the term had been "diluted" to nearly any combination of static and dynamic checking, partly because the 2006 paper's formal criteria were incomplete. *Refined Criteria for Gradual Typing* adds the gradual guarantee ([SNAPL 2015](https://drops.dagstuhl.de/storage/00lipics/lipics-vol032-snapl2015/LIPIcs.SNAPL.2015.274/LIPIcs.SNAPL.2015.274.pdf)). Let $e \sqsubseteq e'$ ($e$ is more precisely annotated than $e'$) and $\vdash e : T$. Then:

1. **Static:** $\vdash e' : T'$ with $T \sqsubseteq T'$.
2. **Dynamic, forward:** if $e$ evaluates to $v$, then $e'$ evaluates to some $v'$ with $v \sqsubseteq v'$; if $e$ diverges, so does $e'$.
3. **Dynamic, backward:** if $e'$ evaluates to $v'$, then either $e$ evaluates to some $v \sqsubseteq v'$ or $e$ ends in a blame error.

**In plain English:** deleting annotations never introduces a type error, and "the less precise program behaves the same as the more precise one except that it might have fewer trapped errors". Adding annotations can only add cast failures, never change an answer.

The paper mechanizes the proof for the gradually typed lambda calculus in Isabelle and then surveys designs against it. Plain mutable references in the original GTLC break part 1. TS\*, a gradually typed JavaScript dialect, breaks part 2: a partly typed version of an example raises a trapped error where both the untyped and fully typed versions return `true`. Typed Racket's sealing semantics for polymorphism also breaks part 2, because a type test on a sealed value quietly returns false ([SNAPL 2015](https://drops.dagstuhl.de/storage/00lipics/lipics-vol032-snapl2015/LIPIcs.SNAPL.2015.274/LIPIcs.SNAPL.2015.274.pdf)).

New and Ahmed later recast the dynamic half, which they call *graduality*, as a property like parametricity: "graduality is to gradual typing what parametricity is to polymorphism", with casts between more and less precise types forming *embedding-projection pairs* that only add checks one way and round-trip the other ([New & Ahmed 2018](https://arxiv.org/pdf/1807.02786)).

Python's typing spec adopts the static half as a guideline, not a law: "Removing type annotations (making the program more dynamic) should not result in additional static type errors", but "we don't take the gradual guarantee as a strict requirement" ([typing spec, concepts](https://typing.python.org/en/latest/spec/concepts.html)).

### Worked Example: One Bad Call, Four Languages

*The same mistake, an untyped caller passing a string to a typed function, plays out four different ways depending on the run-time semantics.*

**TypeScript (erased).** Types leave "no trace in the JavaScript emitted by the compiler" ([Bierman et al.](https://gavinbierman.github.io/assets/pdf/ecoop2014.pdf)), so nothing stops the call:

```ts
function inc(x: number): number { return x + 1; }
const g: any = inc;      // any is assignable to and from everything
const r = g("1");        // type checks; at run time JavaScript computes "1" + 1 === "11"
```

`r` holds the string `"11"` while `inc`'s signature promised a number. The error surfaces later, far from its cause.

**Typed Racket, Deep (default).** The type becomes a [[Higher-Order Contracts|higher-order contract]] at the module boundary ([docs](https://docs.racket-lang.org/ts-reference/behavior-of-types.html)):

```racket
#lang typed/racket            ; Deep: also #lang typed/racket/deep
(require/typed "names.rkt"
  [get-names (-> (Listof String))])
(string-upcase (first (get-names)))
```

If the untyped `get-names` returns `'(1 2)`, the contract rejects the whole list as it crosses into typed code and blames `names.rkt`. Switching the first line to `#lang typed/racket/shallow` checks only that the result is a list; the error appears when `first` hands back a non-string. With `#lang typed/racket/optional` nothing is checked, and `string-upcase` fails inside Racket's own primitive, the way untyped Racket would.

**Elixir (safe erasure).** No checks are inserted, but the checker proves when existing VM checks already cover the gap ([strong arrows post](https://elixir-lang.org/blog/2023/09/20/strong-arrows-gradual-typing/)):

```elixir
$ (integer() -> integer()) and (float() -> float())
def increment(number), do: number + 1

def untyped_caller(arg), do: increment(arg)   # arg : dynamic()
```

`number + 1` already raises `ArithmeticError` for any non-number, so `increment` returns its declared type even when called from untyped code, and the checker can trust that result type without a cast.

| Semantics | Where the bad string is caught | Who is blamed |
|---|---|---|
| Erased (TypeScript, mypy, Typed Racket Optional) | Never by the types; maybe later by the runtime | Nobody, or the wrong place |
| Deep (Typed Racket default) | At the boundary, the moment the value enters typed code | The untyped module |
| Shallow / transient (Typed Racket Shallow, Reticulated) | When typed code uses the value | Imprecise; the check fires at the use site |
| Safe erasure (Elixir) | By the VM's own check inside the function | The VM raises a normal runtime error |

---

## ***How We Got Here***

---

*Gradual typing grew out of two lines in 2006, Siek and Taha's calculus and Tobin-Hochstadt and Felleisen's module-level migration with contracts, and then spent a decade on blame, criteria and performance before the theory and industry converged on "types that may or may not be enforced".*

```mermaid
timeline
    title Gradual typing
    2006 : Siek and Taha define the unknown type and consistency
         : Tobin-Hochstadt and Felleisen propose module-by-module migration with contracts and blame
    2008 : Typed Scheme, later Typed Racket, at POPL
    2009 : Wadler and Findler's blame calculus proves well-typed programs can't be blamed
    2011 : Ahmed, Findler, Siek and Wadler add polymorphism with dynamic sealing
    2014 : TypeScript formalized as deliberately unsound and fully erased
    2015 : Siek, Vitousek, Cimini and Boyland state the gradual guarantee
    2016 : Abstracting Gradual Typing derives gradual languages from static ones
         : Is Sound Gradual Typing Dead? measures crippling cast overheads
    2017 : Pycket and Nom show sound gradual typing can be fast
    2019 : Grift's coercions, gradual System F, set-theoretic gradual typing
    2022 : Typed Racket adds Shallow and Optional modes; Static Python paper
    2026 : Elixir 1.20 ships sound gradual set-theoretic types without inserted checks
```

The arc in more detail:

- **Two origins, 2006.** Siek and Taha worked at the level of individual types inside a lambda calculus ([Scheme Workshop 2006](https://www.schemeworkshop.org/2006/13-siek.pdf)). Tobin-Hochstadt and Felleisen worked at the level of modules: each module is typed or untyped, types at the boundary become contracts, and blame proves run-time type errors are assigned to untyped code ([DLS 2006 slides](https://khoury.northeastern.edu/~samth/dls-slides.pdf)). Their Typed Scheme followed at POPL 2008 ([gradual typing bibliography](https://samth.github.io/gradual-typing-bib)).
- **Blame, 2009 to 2011.** The blame calculus (ESOP 2009) unified contracts and gradual types; "Blame for All" (POPL 2011) extended it to polymorphism, enforcing parametricity "by a kind of dynamic sealing" ([Ahmed, Findler, Siek & Wadler](http://www.ccs.neu.edu/home/amal/papers/blameall.pdf)).
- **Industry goes optional.** TypeScript adopted `any` with full erasure; Bierman, Abadi and Torgersen's formalization found that "the designers of TypeScript made a conscious decision not to insist on static soundness" ([ECOOP 2014](https://gavinbierman.github.io/assets/pdf/ecoop2014.pdf)). Python's type hints took the same path.
- **Criteria, 2015 to 2016.** The gradual guarantee (SNAPL 2015) gave a test that separates gradual typing from "some mix of static and dynamic". *Abstracting Gradual Typing* ([Garcia, Clark & Tanter, POPL 2016](https://popl16.sigplan.org/details/POPL-2016-papers/59/Abstracting-Gradual-Typing)) turned design into a recipe.
- **The performance crisis, 2016.** *Is Sound Gradual Typing Dead?* ran 12 Typed Racket benchmarks in all 75,844 typed/untyped configurations, which "took 3 months to run"; only 0.4% were within 1.1x of untyped and 10.5% within 3x ([Takikawa et al., POPL 2016 slides](https://www.ccs.neu.edu/home/asumu/slides/popl-2016-01-21.pdf)).
- **The answers, 2017 onward.** Tracing JITs, nominal designs, coercions, transient checks and mixed deep/shallow types each attacked the overhead (see [[#Making Casts Cheap|Making Casts Cheap]]).

---

## ***How It Works***

---

*This section covers the main design tools (AGT, the spectrum of run-time semantics, cast implementation, polymorphism) and then how each production language puts them together.*

### Abstracting Gradual Typing

*AGT treats a gradual type as an abstraction of a set of static types, the same move [[Abstract Interpretation]] makes for program values, and derives the gradual type system and its run-time checks from the static one.*

Garcia, Clark and Tanter start from a static type system with a proven safety theorem ([POPL 2016](https://popl16.sigplan.org/details/POPL-2016-papers/59/Abstracting-Gradual-Typing); [Tanter's talk slides](https://pleiad.cl/_media/people/etanter/agt.pdf)):

- **Concretization $\gamma$.** Each gradual type stands for a set of static types: $\gamma(?) = $ all types, $\gamma(\text{Int} \to ?) = \{\text{Int} \to T\}$. The slides call this "the only design decision".
- **Abstraction $\alpha$.** Maps a set of static types back to the most precise gradual type covering it. $(\alpha, \gamma)$ form a Galois connection.
- **Lifting.** A static predicate holds for gradual types if it holds for *some* pair of concretizations:

$$
\widetilde{P}(G_1, G_2) \iff \exists\, T_1 \in \gamma(G_1),\; T_2 \in \gamma(G_2).\; P(T_1, T_2)
$$

**In plain English:** a gradual judgment holds if it *could* hold once the unknowns are filled in. Lift equality and you get consistency; lift subtyping and you get *consistent subtyping*. Non-transitivity falls out: `int ~ ? ~ bool` doesn't give `int ~ bool`.

- **Evidence.** Each consistency judgment carries *evidence* of why it might hold. At run time, chaining two judgments composes their evidence; if composition is undefined, that is a cast error. The type safety proof of the static language then carries over, and the gradual guarantee holds by construction.

AGT has been applied to subtyping and records, gradual rows, [[Effect Types|effects]], references, security typing and [[Dependent and Refinement Types|refinements]] ([slides](https://pleiad.cl/_media/people/etanter/agt.pdf)). Python's typing spec now uses the same vocabulary: a *materialization* of a type replaces zero or more `Any`s with types, and "consistent subtyping defines 'assignability' for Python" ([typing spec](https://typing.python.org/en/latest/spec/concepts.html)).

### The Semantics Spectrum: Deep, Shallow, Concrete, Erased

*Gradual languages share the checker and differ in what a type annotation promises at run time. Greenman's work names the main points on this spectrum.*

| Semantics | What a type `List[str]` promises | How it is enforced | Example systems |
|---|---|---|---|
| **Deep** (also called *natural* or *guarded*) | Every interaction with the value respects the type, forever | Full checks at boundaries; proxies around functions, objects, mutable data | Typed Racket default; Grift |
| **Shallow** (*transient*) | The value has the right top-level shape where typed code touches it | Constant-time tag checks at boundaries and at each use in typed code; no proxies | Reticulated Python; Typed Racket Shallow; Static Python's transient types |
| **Concrete** | The value was *created* with this exact type | Run-time type tags on objects; a cheap tag comparison, no wrappers | Nom; Static Python's concrete types |
| **Erased** (*optional*) | Nothing at run time | None | TypeScript; mypy, Pyright, ty, Pyrefly; Typed Racket Optional |
| **Safe erasure** | The checker's types are sound | No inserted checks; the checker proves existing VM checks and guards suffice | Elixir |

Typed Racket's documentation puts the deep/shallow difference crisply: "Deep types are permanent whereas Shallow types are temporary" ([docs](https://docs.racket-lang.org/ts-reference/behavior-of-types.html)). Greenman's PLDI 2022 model proves that deep types satisfy *complete monitoring* (every interaction is checked) while shallow types satisfy a weaker first-order soundness ([PLDI 2022](https://par.nsf.gov/servlets/purl/10331159)).

```mermaid
flowchart LR
    U["Untyped value<br/>crosses into typed code"] --> Q{"Semantics?"}
    Q -->|Deep| D["Full check now;<br/>wrap functions and mutables<br/>in checking proxies"]
    Q -->|Shallow| S["Check top-level tag now;<br/>re-check at each use"]
    Q -->|Concrete| C["Compare the object's<br/>creation-time type tag"]
    Q -->|Erased| E["No check"]
    D --> B["Errors blame the boundary"]
    S --> L["Errors fire at the use site"]
    C --> B
    E --> N["Errors surface later,<br/>or never"]
```

### Making Casts Cheap

*Each technique attacks a different source of overhead: proxies that pile up, proxies that exist at all, or checks the compiler could have proven unnecessary.*

- **Space-efficient casts and coercions.** Casting a function repeatedly can stack proxy upon proxy. Herman, Tomb and Flanagan (TFP 2007; HOSC 2010) showed casts can be represented so they compose. Grift, an ahead-of-time compiler for a gradual language, implements casts as *coercions* that compress on composition, leaving at most one proxy on a reference. Plain type-based casts "can accumulate and consume an unbounded amount of space"; in a quicksort benchmark, repeatedly cast arrays turned $O(n^2)$ into $O(n^3)$, which coercions eliminate ([Kuhlenschmidt, Almahallawi & Siek, PLDI 2019](https://arxiv.org/pdf/1802.06375)). Their *monotonic references* store run-time type information in the heap instead of proxying each access and "eliminate all overhead in statically typed code".
- **Transient checks.** Reticulated Python "inserts lightweight checks throughout a program rather than installing proxies on higher order values". Slowdowns reached about 6x as programs moved toward fully typed on CPython; a static analysis removing redundant checks brought many configurations close to untyped speed, and on PyPy the overhead dropped to roughly zero ([Vitousek, Siek & Chaudhuri 2019](https://arxiv.org/abs/1902.07808)).
- **A tracing JIT.** Pycket, a tracing [[JIT Compilation|JIT]] for Racket built on RPython, removes more than 90% of the gradual typing overhead on the Takikawa et al. benchmarks, partly by giving Racket's chaperones and impersonators [[Hidden Classes and Elements Kinds|hidden classes]] ([Bauman, Bolz-Tereick, Siek & Tobin-Hochstadt, OOPSLA 2017](https://scholarworks.iu.edu/dspace/items/131d8f23-1943-45ae-86c3-28a6a526f0e0/full)).
- **Design for it from the start.** Muehlboeck and Tate's nominal object-oriented language, designed together with its gradual semantics, "suffers minimal overhead even in adversarial benchmarks identified in earlier work" ([OOPSLA 2017](https://www.cs.cornell.edu/~ross/publications/nomalive)). Nominal types make a cast a tag check, like a [[Subtype Checking|subtype check]], rather than a structural traversal.
- **Mix deep and shallow.** Greenman's Typed Racket lets each module pick. Across sixteen benchmarks, a median 37.5% of configurations run fastest with a mix, and "median worst-case overhead drops from several orders of magnitude down to 3x relative to untyped"; on one benchmark the worst case fell from 15000x (Deep alone) to 3.16x ([PLDI 2022](https://par.nsf.gov/servlets/purl/10331159)).
- **Choose annotations for speed.** Adding annotations can slow a gradual program. TypePycker picks a subset of inferred annotations by their position on data flows; on Reticulated Python it beat using all inferred annotations in 32 of 41 programs, sometimes by more than 5x ([Li, Dai, Yamazaki & Chiba, Programming 2026](https://arxiv.org/pdf/2603.05649)).

### Gradual Polymorphism and Parametricity

*Mixing `?` with type variables threatens parametricity, the guarantee that a polymorphic function can't inspect values of abstract type. The fixes involve sealing values at run time, and they collide with the gradual guarantee.*

If `∀X. X → X` can be called from untyped code with an `int`, nothing stops a dishonest implementation (cast to `?`, test for int) from behaving non-uniformly. *Blame for All* enforces parametricity with dynamic sealing: values entering at an abstract type are sealed and can only be unsealed by the same instantiation ([Ahmed et al., POPL 2011](http://www.ccs.neu.edu/home/amal/papers/blameall.pdf)). It proves a blame theorem, that subtype-to-supertype casts never fail, and a "Jack-of-All-Trades" principle: if instantiating a type variable with some type gives an answer, instantiating it with `?` gives the same answer.

Sealing is where the gradual guarantee breaks. In Typed Racket "a sealed value is never an integer, so the type test returns false", so adding a polymorphic annotation changes the result; the Polymorphic Blame Calculus avoids this by making a type test on a sealed value a trapped error ([Siek et al. 2015](https://drops.dagstuhl.de/storage/00lipics/lipics-vol032-snapl2015/LIPIcs.SNAPL.2015.274/LIPIcs.SNAPL.2015.274.pdf)). Toro, Labrada and Tanter's GSF, a gradual System F derived partly with AGT, reports that keeping relational parametricity while gradualizing System F "has proven extremely challenging" ([Gradual Parametricity, Revisited, POPL 2019](https://arxiv.org/abs/1807.04596v3)). The same tension reappears when [[Typed Holes and Live Programming|Hazel]] uses `?` for type holes in a polymorphic language.

### Typed Racket

*The longest-running sound gradual language: module-level migration, contracts at boundaries, and since Racket 8.7 a choice of three run-time semantics per module.*

- **Granularity.** Whole modules are typed or untyped; `require/typed` gives types to untyped imports, and types on exports to untyped clients become contracts.
- **Three languages.** `#lang typed/racket` (Deep), `typed/racket/shallow` and `typed/racket/optional` share "the same static types and compile-time checks" and differ only at run time. Switching is "usually a one-line change" ([docs](https://docs.racket-lang.org/ts-reference/behavior-of-types.html)). They shipped with Racket 8.7 in November 2022 ([Racket blog](https://blog.racket-lang.org/2022/11/shallow-typed-racket.html)).
- **Costs.** Deep gives full type-directed optimization but high boundary cost for higher-order types such as `HashTable`, `->*` and `Object`; Shallow costs constant time for those and linear time for types such as `U` and `Object`; Optional costs nothing and guarantees nothing.
- **Guidance.** Use Deep for self-contained groups of typed modules, Shallow where typed code talks often to untyped code, Optional for predictable performance during migration ([docs](https://docs.racket-lang.org/ts-reference/behavior-of-types.html); [blog](https://blog.racket-lang.org/2022/11/shallow-typed-racket.html)).

### TypeScript and the Python Checkers

*The most widely used gradual type systems are optional: `any` is consistent with everything and types vanish before the code runs.*

- **TypeScript.** "Any type can be implicitly converted to any and any can be implicitly converted to any other type", and as a result "assignment compatibility is no longer transitive". There are "no run-time representations of types, and hence no run-time type checking" ([Bierman et al., ECOOP 2014](https://gavinbierman.github.io/assets/pdf/ecoop2014.pdf)). What makes it usable is flow-sensitive narrowing and [[Bidirectional Type Checking|contextual typing]] (see [[Type Systems and Inference]]).
- **Python.** The typing spec defines gradual types formally: "A gradual type can be a fully static type, Any itself, or a type that contains a gradual form as a sub-part"; two fully static types are consistent only if they are the same type; assignability is consistent subtyping ([typing spec](https://typing.python.org/en/latest/spec/concepts.html)). Python's main checkers (mypy, Pyright, ty, Pyrefly) enforce nothing at run time.

### Static Python, Dart and Luau

*Three industrial points between sound and optional: Instagram's checked Python dialect, Dart's checked downcasts from `dynamic`, and Roblox's opt-in strictness.*

- **Static Python.** Built by Instagram engineers and described as "sound, fast, and reasonably expressive in production", it mixes *concrete* types (full soundness, low overhead, but nonlocal constraints) with *transient* types (shallow soundness, easier to adopt). Method-based JIT compilation removes transient overhead, and piecemeal migration of the Instagram web server measurably raised requests per second at maximum CPU load. Formalizing it found several implementation errors, "some of them fatal" ([Lu et al., Programming 2023](https://cs.brown.edu/~sk/Publications/Papers/Published/lgmvpk-static-python/)).
- **Dart.** Dart's type system is sound, combining static checks with run-time checks. "Expressions with a static type of `dynamic` can be implicitly cast to a more specific type", and a mismatch throws a `TypeError` at run time; the analyzer's strict-casts mode turns these implicit casts into errors ([Dart docs](https://dart.dev/language/type-system)).
- **Luau.** Roblox's Lua dialect is typed per file or project in `nocheck`, `nonstrict` or `strict` mode. Roblox announced general release of its new type solver on November 20, 2025; the new nonstrict mode limits itself to lint-style issues and cases where "we can prove that the code will behave nonsensically at runtime" ([Roblox announcement](https://devforum.roblox.com/t/general-release-luau%E2%80%99s-new-type-solver/4084991)).

### Elixir: Safe Erasure

*Elixir's type system, designed with Castagna and Duboc, combines gradual typing with [[Set-Theoretic Types|set-theoretic types]] and stays sound without inserting any checks.*

- **`dynamic()` is a range, not a wildcard.** It can be intersected with static types (`dynamic() and number()`), and it narrows as code uses a value. "Elixir will only emit a typing violation if the supplied types and the accepted types are disjoint", so reported errors are ones guaranteed to fail ([Elixir 1.20 release post](https://elixir-lang.org/blog/2026/06/03/elixir-v1-20-0-released)).
- **Strong arrows.** A function is *strong* if it "can be statically proven that, when evaluated on values outside of its input types (i.e. its domain), it will error". The checker negates the domain (set-theoretic types make the complement computable), checks the body, and if the result is `none()` or inside the declared output, callers from untyped code can trust the return type with no cast ([strong arrows post](https://elixir-lang.org/blog/2023/09/20/strong-arrows-gradual-typing/)).
- **Safe erasure.** "The compiler does not insert any dynamic check in the code apart from those explicitly written by the programmer", and "the type-checker knows which parts of the code are checked by the VM or the programmer, and which are not" ([Castagna & Duboc, Guard Analysis and Safe Erasure Gradual Typing](https://arxiv.org/pdf/2408.14345)). Guards in `case` and function heads refine types, a cousin of the narrowing in [[Dataflow Analysis]].

### Comparison

| System | Granularity | Run-time semantics | Gradual guarantee | Overhead |
|---|---|---|---|---|
| GTLC (Siek & Taha) | Per type | Deep casts with blame | Holds (mechanized) | Proxies on functions |
| Typed Racket | Per module | Deep, Shallow or Optional per module | Breaks for polymorphism (sealing) | Deep up to 15000x worst case alone; mixing ~3x median worst case |
| Reticulated Python | Per type | Transient | Not assessed in SNAPL 2015 | Up to ~6x on CPython; ~0 on PyPy with check removal |
| Grift | Per type | Deep via coercions; monotonic refs | Designed for it | Partly typed: 0.42x to 2.36x Racket's speed (geometric means) |
| Static Python | Per module/class | Concrete plus transient | Not claimed | Measurable throughput gain at Instagram |
| TypeScript | Per type | Erased | Static half only | None |
| mypy, Pyright, ty, Pyrefly | Per type | Erased | Static half as a guideline | None |
| Dart | Per type | Checked downcasts from `dynamic` | Not claimed | Run-time cast checks |
| Elixir 1.20 | Whole program, inferred (no annotations yet) | Safe erasure | Errors only on disjoint types | None beyond the VM's own checks |

---

## ***Where It Is Now***

---

*As of December 2026, the optional camp dominates by user count, the sound camp has solved most of its worst performance cases, and new languages are finding a third way.*

- **TypeScript 7 (July 2026)** is the Go port of the compiler, with the same type system and erasure ([announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)). `any` remains consistent with everything.
- **Python typing spec** now states gradual typing in AGT terms (materialization, consistency, assignability) and treats the gradual guarantee as "a useful guideline" ([spec](https://typing.python.org/en/latest/spec/concepts.html)). Checkers (mypy, Pyright, ty, Pyrefly) are covered in [[Type Systems and Inference]].
- **Elixir 1.20 (June 3, 2026)** completed the first milestone: "perform type inference and gradually type check every Elixir program, without introducing type annotations". Next come efficient recursive and parametric types, then typed structs, then user-written type signatures ([release post](https://elixir-lang.org/blog/2026/06/03/elixir-v1-20-0-released)).
- **Luau's new type solver** is in general release; its Studio beta flag was removed on January 7, 2026, and the old engine stays available "through 2026" ([Roblox](https://devforum.roblox.com/t/general-release-luau%E2%80%99s-new-type-solver/4084991)).
- **Typed Racket** keeps Deep, Shallow and Optional as the main way to tune soundness against speed ([docs](https://docs.racket-lang.org/ts-reference/behavior-of-types.html)).
- **Research in 2026.** Annotation selection for performance (TypePycker, Programming 2026) ([paper](https://arxiv.org/pdf/2603.05649)); decomposable type highlighting that shows programmers how casts and types were derived in Hazel's bidirectional cast system (arXiv, July 2026) ([paper](https://arxiv.org/abs/2607.13727)); and the gradual machinery behind [[Typed Holes and Live Programming]], [[Type Error Localization]] and [[Bidirectional Type Checking]].

---

## ***Trade-offs & Open Problems***

---

*No design gets soundness, speed, a clean gradual guarantee and ease of adoption all at once; each real language picks two or three.*

- **Soundness versus speed.** Deep types catch errors at the boundary and enable type-directed optimization, but cost the most where typed and untyped code chat. Erasure costs nothing and guarantees nothing; the compiler can't use the types to optimize, and an `any` can make a signature lie. Shallow and concrete types sit between, with weaker or nonlocal guarantees.
- **Error location.** Deep blame points at the guilty boundary. Transient checks fire at the use site, which may be far from the cause; Vitousek et al. worked on blame for transient semantics in [*Big Types in Little Runtime* (POPL 2017)](https://popl17.sigplan.org/details/POPL-2017-papers/35/Big-Types-in-Little-Runtime-Open-World-Soundness-and-Collaborative-Blame-for-Gradual). Erased systems report nothing at run time.
- **Proxies break identity.** Wrapping an object in a checking proxy means the typed and untyped sides hold different objects: "proxies interfere with object identity" (Siek et al. 2015 on Reticulated Python).
- **Mutable state and polymorphism.** Naive mutable references break the static half of the gradual guarantee, and sealing-based parametricity breaks the dynamic half. Fixes exist (monotonic references, careful sealing semantics) but each adds cost or complexity.
- **Annotations can be wrong.** Gradual types assume the annotation is the truth. Prior work cited by bidirectional type slicing found 49% of gradual-typing annotations incorrect ([[Type Error Localization]]), which is why some checkers let users question annotations.
- **More types can mean slower code.** In sound systems, adding an annotation moves a boundary and may add casts on a hot path; choosing annotations for speed is itself a search problem.
- **What "gradual" means.** Siek et al. drew the line at the gradual guarantee; most industrial systems satisfy at most its static half. Whether optional typing deserves the name is still argued.

---

## ***Resources***

---

*Start with Siek and Taha for the core idea, then the SNAPL 2015 paper for the criteria and a survey, then Takikawa et al. and Greenman for the performance story. The Typed Racket and Python spec pages show how it looks to users.*

**Foundations**
- Jeremy G. Siek, Walid Taha, [Gradual Typing for Functional Languages, Scheme Workshop 2006](https://www.schemeworkshop.org/2006/13-siek.pdf).
- Sam Tobin-Hochstadt, Matthias Felleisen, Interlanguage Migration: From Scripts to Programs, DLS 2006 ([slides](https://khoury.northeastern.edu/~samth/dls-slides.pdf)); The Design and Implementation of Typed Scheme, POPL 2008 (both listed in the [gradual typing bibliography](https://samth.github.io/gradual-typing-bib)).
- Philip Wadler, Robert Bruce Findler, [Well-Typed Programs Can't Be Blamed, ESOP 2009](https://users.cs.northwestern.edu/~robby/pubs/papers/esop2009-wf.pdf).
- Amal Ahmed, Robert Bruce Findler, Jeremy G. Siek, Philip Wadler, [Blame for All, POPL 2011](http://www.ccs.neu.edu/home/amal/papers/blameall.pdf).
- Jeremy G. Siek, Michael M. Vitousek, Matteo Cimini, John Tang Boyland, [Refined Criteria for Gradual Typing, SNAPL 2015](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.SNAPL.2015.274) ([PDF](https://drops.dagstuhl.de/storage/00lipics/lipics-vol032-snapl2015/LIPIcs.SNAPL.2015.274/LIPIcs.SNAPL.2015.274.pdf)).
- Ronald Garcia, Alison M. Clark, Éric Tanter, [Abstracting Gradual Typing, POPL 2016](https://popl16.sigplan.org/details/POPL-2016-papers/59/Abstracting-Gradual-Typing) ([Tanter's slides](https://pleiad.cl/_media/people/etanter/agt.pdf)).
- Max S. New, Amal Ahmed, [Graduality from Embedding-Projection Pairs (extended version)](https://arxiv.org/pdf/1807.02786).
- Matías Toro, Elizabeth Labrada, Éric Tanter, [Gradual Parametricity, Revisited, POPL 2019](https://arxiv.org/abs/1807.04596v3).
- Giuseppe Castagna, Victor Lanvin, Tommaso Petrucciani, Jeremy G. Siek, [Gradual Typing: A New Perspective, POPL 2019](https://www.irif.fr/~gc/papers/popl19.pdf) (set-theoretic gradual typing; listed in the [gradual typing bibliography](https://samth.github.io/gradual-typing-bib)).

**Performance**
- Asumu Takikawa, Daniel Feltey, Ben Greenman, Max S. New, Jan Vitek, Matthias Felleisen, [Is Sound Gradual Typing Dead?, POPL 2016](https://popl16.sigplan.org/details/POPL-2016-papers/19/Is-Sound-Gradual-Typing-Dead-) ([talk slides](https://www.ccs.neu.edu/home/asumu/slides/popl-2016-01-21.pdf)).
- Spenser Bauman, Carl Friedrich Bolz-Tereick, Jeremy Siek, Sam Tobin-Hochstadt, [Sound Gradual Typing: Only Mostly Dead, OOPSLA 2017](https://scholarworks.iu.edu/dspace/items/131d8f23-1943-45ae-86c3-28a6a526f0e0/full).
- Fabian Muehlboeck, Ross Tate, [Sound Gradual Typing is Nominally Alive and Well, OOPSLA 2017](https://www.cs.cornell.edu/~ross/publications/nomalive).
- Andre Kuhlenschmidt, Deyaaeldeen Almahallawi, Jeremy G. Siek, [Toward Efficient Gradual Typing for Structural Types via Coercions, PLDI 2019](https://pldi19.sigplan.org/details/pldi-2019-papers/54/Toward-Efficient-Gradual-Typing-for-Structural-Types-via-Coercions) ([arXiv](https://arxiv.org/pdf/1802.06375)).
- Michael M. Vitousek, Jeremy G. Siek, Avik Chaudhuri, [Optimizing and Evaluating Transient Gradual Typing, 2019](https://arxiv.org/abs/1902.07808).
- Ben Greenman, [Deep and Shallow Types for Gradual Languages, PLDI 2022](https://par.nsf.gov/servlets/purl/10331159).
- Senxi Li, Feng Dai, Tetsuro Yamazaki, Shigeru Chiba, [Efficient Selection of Type Annotations for Performance Improvement in Gradual Typing, Programming 2026](https://arxiv.org/pdf/2603.05649).

**Languages**
- Typed Racket: [Deep, Shallow, and Optional Semantics](https://docs.racket-lang.org/ts-reference/behavior-of-types.html); [Shallow and Optional Typed Racket (Racket blog, Nov 2022)](https://blog.racket-lang.org/2022/11/shallow-typed-racket.html).
- TypeScript: Gavin Bierman, Martín Abadi, Mads Torgersen, [Understanding TypeScript, ECOOP 2014](https://gavinbierman.github.io/assets/pdf/ecoop2014.pdf); [Announcing TypeScript 7.0](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/).
- Python: [Typing spec, type system concepts](https://typing.python.org/en/latest/spec/concepts.html); Kuang-Chen Lu, Ben Greenman, Carl Meyer, Dino Viehland, Aniket Panse, Shriram Krishnamurthi, [Gradual Soundness: Lessons from Static Python, Programming 2023](https://cs.brown.edu/~sk/Publications/Papers/Published/lgmvpk-static-python/).
- Dart: [The Dart type system](https://dart.dev/language/type-system).
- Elixir: José Valim, [Strong arrows: a new approach to gradual typing (2023)](https://elixir-lang.org/blog/2023/09/20/strong-arrows-gradual-typing/); [Elixir v1.20 released (June 2026)](https://elixir-lang.org/blog/2026/06/03/elixir-v1-20-0-released); Giuseppe Castagna, Guillaume Duboc, [Guard Analysis and Safe Erasure Gradual Typing: a Type System for Elixir](https://arxiv.org/pdf/2408.14345).
- Luau: [General release of Luau's New Type Solver (Nov 2025)](https://devforum.roblox.com/t/general-release-luau%E2%80%99s-new-type-solver/4084991).
- Hazel: Max Carroll, Anil Madhavapeddy, Patrick Ferris, [Decomposable Type Highlighting for Bidirectional Type and Cast System (arXiv, July 2026)](https://arxiv.org/abs/2607.13727).

---

## ***Related Notes***

---

*Where gradual typing connects to the rest of the vault.*

- [[Type Systems and Inference]]: the static systems gradual typing extends, plus flow-sensitive narrowing in TypeScript and Python.
- [[Bidirectional Type Checking]]: the checking style most gradual systems use; consistency replaces equality at the mode switch.
- [[Typed Holes and Live Programming]]: Hazel uses the unknown type for holes and casts to keep running past errors.
- [[Type Error Localization]]: what to blame statically when annotations themselves may be wrong.
- [[Abstract Interpretation]]: the Galois connections AGT borrows to define gradual types.
- [[Subtype Checking]]: the fast tag checks that make nominal and concrete casts cheap.
- [[Generic Variance and Reified Casts]]: run-time casts and type tests in languages with reified generics.
- [[Runtime Type Metadata and Reflection]]: the run-time type information that casts and concrete types read.
- [[Dynamic Value Representation]]: the tags first-order casts check.
- [[JIT Compilation]] and [[Deoptimization and Speculation]]: how Pycket and Static Python's JIT remove cast overhead.
- [[Hidden Classes and Elements Kinds]]: the object-shape trick Pycket applies to Racket's chaperones.
- [[Higher-Order Contracts]]: the wrappers, blame rules, chaperones and collapsible contracts that Deep Typed Racket compiles types into.
- [[Set-Theoretic Types]]: union, intersection and negation types with semantic subtyping, the basis of Elixir's strong arrows and the POPL 2019 reading of `?`.
- [[Effect Types]] and [[Dependent and Refinement Types]]: type systems AGT has gradualized.
- [[Dataflow Analysis]]: the analysis behind narrowing and Elixir's guard refinement.
- [[Occurrence Typing and Narrowing]]: how TypeScript, Python, Typed Racket and Elixir refine types along branches, and why unchecked user predicates act like casts.
- [[Compiler Benchmarking Methodology]]: measuring all configurations of a gradual program is a benchmarking problem in its own right.
- [[Secure Compilation and Property Preservation]]: casts at the typed-untyped border as a defense, and the proof technique that grew from it.
