---
tags:
  - compilers
  - foundations
  - type-systems
  - occurrence-typing
  - narrowing
  - flow-sensitive-typing
  - dataflow-analysis
  - typed-racket
  - typescript
  - python
  - kotlin
status: complete
sources:
  - https://www2.ccs.neu.edu/racket/pubs/popl08-thf.pdf
  - https://arxiv.org/abs/1106.2575
  - https://dx.doi.org/10.1145/1932681.1863561
  - https://arxiv.org/abs/1511.07033v2
  - https://pldi16.sigplan.org/details/pldi-2016-papers/25/Occurrence-Typing-Modulo-Theories
  - https://arxiv.org/abs/1907.05590
  - https://popl22.sigplan.org/details/POPL-2022-popl-research-papers/12/On-Type-Cases-Union-Elimination-and-Occurrence-Typing
  - https://arxiv.org/abs/2111.03354
  - https://arxiv.org/abs/2609.16299
  - https://arxiv.org/abs/2408.14345v3
  - https://users.cs.utah.edu/~blg/publications/apples-to-apples/gg-pj-2025.pdf
  - https://docs.racket-lang.org/ts-guide/occurrence-typing.html
  - https://www.typescriptlang.org/docs/handbook/2/narrowing.html
  - https://devblogs.microsoft.com/typescript/announcing-typescript-4-4/
  - https://devblogs.microsoft.com/typescript/announcing-typescript-5-5-beta
  - https://devblogs.microsoft.com/typescript/announcing-typescript-7.0/
  - https://github.com/microsoft/TypeScript/issues/9998
  - https://effectivetypescript.com/2024/03/24/flownodes/
  - https://peps.python.org/647
  - https://peps.python.org/pep-0742/
  - https://typing.python.org/en/latest/guides/type_narrowing.html
  - https://docs.astral.sh/ty/features/type-system/
  - https://pyrefly.org/blog/type-narrowing/
  - https://github.com/microsoft/pyright/blob/main/docs/internals.md
  - https://kotlinlang.org/spec/type-inference.html
  - https://kotlinlang.org/docs/typecasts.html
  - https://kotlinlang.org/docs/whatsnew20.html
  - https://dart.dev/tools/non-promotion-reasons
  - https://luau.org/types/type-refinements
  - https://flow.org/en/docs/lang/refinements/
  - https://elixir-lang.org/blog/2026/06/03/elixir-v1-20-0-released
  - https://elixir-lang.org/blog/2026/01/09/type-inference-of-all-and-next-15/
  - https://doc.rust-lang.org/reference/expressions/if-expr.html
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Occurrences, Not Variables|Occurrences, Not Variables]]
    - [[#Tests as Propositions|Tests as Propositions]]
    - [[#Narrowing With Set Connectives|Narrowing With Set Connectives]]
    - [[#Narrowing Is a Dataflow Analysis|Narrowing Is a Dataflow Analysis]]
    - [[#Stability: What May Be Narrowed|Stability: What May Be Narrowed]]
    - [[#Worked Example: A Discriminated Union on the CFG|Worked Example: A Discriminated Union on the CFG]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Forward or Backward: Two Ways to Run the Analysis|Forward or Backward: Two Ways to Run the Analysis]]
    - [[#What Produces a Fact|What Produces a Fact]]
    - [[#Aliased Conditions|Aliased Conditions]]
    - [[#User-Defined Predicates|User-Defined Predicates]]
    - [[#Invalidation: When a Fact Dies|Invalidation: When a Fact Dies]]
    - [[#Exhaustiveness and the Empty Type|Exhaustiveness and the Empty Type]]
    - [[#Elixir: Guards and Clause Order|Elixir: Guards and Clause Order]]
    - [[#The Alternative: New Names Instead of New Types|The Alternative: New Names Instead of New Types]]
    - [[#Comparison|Comparison]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Occurrence typing, which most languages now call narrowing, smart casts, promotion or refinement, gives one variable different types at different points in the program, depending on the run-time tests that must have passed to get there. It is what makes union types usable in dynamic-language checkers, and underneath it is a forward [[Dataflow Analysis|dataflow analysis]] over the control-flow graph.*

- **The idea.** After `if (typeof x === "string")`, every use of `x` in the `then` branch is a `string` and every use in the `else` branch is the rest of the union. Typed Racket named this *occurrence typing*: "Occurrence typing assigns distinct subtypes of a parameter to distinct occurrences" ([Tobin-Hochstadt & Felleisen, POPL 2008](https://www2.ccs.neu.edu/racket/pubs/popl08-thf.pdf)).
- **Two ways to see it.** As logic: a test yields one proposition that holds when it is true and another when it is false, and a small proof system derives variable types from them ([Logical Types for Untyped Languages, ICFP 2010](https://dx.doi.org/10.1145/1932681.1863561)). As sets: the `then` branch knows $T \wedge t$ and the `else` branch knows $T \wedge \neg t$, which is the exact rule Python's `TypeIs` specifies ([PEP 742](https://peps.python.org/pep-0742/)).
- **As an analysis.** The Kotlin spec says outright that "Flow-sensitive typing may be considered a specific instance of traditional data-flow analysis", with a lattice of "has type P, does not have type N" facts, transfer functions for each test, and a join that takes the least upper bound ([Kotlin spec](https://kotlinlang.org/spec/type-inference.html)).
- **The hard part is not the branch but the time in between.** A fact about `x` only survives while nothing can change `x`. Every language draws this line differently: Kotlin and Dart refuse to narrow mutable fields, Flow drops property facts after a call, and TypeScript deliberately keeps them, trading soundness for fewer false alarms ([TypeScript #9998](https://github.com/microsoft/TypeScript/issues/9998)).
- **In December 2026.** TypeScript 7.0 (July 2026) ported its checker, narrowing included, to Go "as faithfully as possible"; Elixir 1.20 (June 2026) infers types from guards with unions, intersections and negations; Python has three competing new checkers (ty, Pyrefly, Pyright) with different narrowing coverage; the If-T benchmark (2025) found that "No language has full support"; and a September 2026 preprint found flaws in the original occurrence typing soundness proof and re-proved a repaired calculus in Lean ([Fu, Angiuli & Tobin-Hochstadt](https://arxiv.org/abs/2609.16299)).

---

## ***The Problem***

---

*Programs in dynamic languages already test what kind of value they have before using it. A type checker that ignores those tests either rejects correct code or forces the programmer to cast, so adding types to existing code would mean rewriting it.*

Here is ordinary TypeScript, straight from the handbook ([TypeScript handbook: Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)):

```ts
function padLeft(padding: number | string, input: string): string {
  if (typeof padding === "number") {
    return " ".repeat(padding) + input;   // padding: number
  }
  return padding + input;                 // padding: string
}
```

With one type per variable, `padding` is `number | string` everywhere, `" ".repeat(padding)` is an error, and the programmer has to write `padding as number`. A cast is a promise the checker cannot verify, so the code is less safe than the test that already proves the same fact.

The Typed Scheme paper put the goal plainly: let programmers add types to existing untyped code with few changes. Its example is a function on numbers-or-booleans, `(if (number? x) (= x 1) (not x))`, where `x` must be a `Number` in the `then` arm and a `Boolean` in the `else` arm ([POPL 2008](https://www2.ccs.neu.edu/racket/pubs/popl08-thf.pdf)).

| Code people write | What the checker has to know |
|---|---|
| `if (x === null) return; use(x)` | After the early return, `x` is not `null` |
| `if (shape.kind === "circle")` | The whole object `shape` is the circle variant |
| `const isStr = typeof x === "string"; if (isStr) ...` | A test stored in a variable still narrows `x` |
| `if is_str(x): ...` with a user function | What the function's `True` and `False` mean |
| `if (o.p) { f(); o.p.length }` | Whether `f()` could have changed `o.p` |
| A `switch` that handles every variant | The default branch is unreachable |

Each row is a separate design question, and languages answer them differently.

---

## ***Foundations***

---

*Five ideas carry the rest: types attach to occurrences, a test produces facts for both outcomes, those facts are intersections and negations, propagating them is a dataflow problem, and only stable references may carry facts.*

### Occurrences, Not Variables

*In an ordinary type system a variable has one type in its whole scope; here each use of the variable can have its own.*

The Typed Scheme authors defined the technique this way: "Occurrence typing assigns distinct subtypes of a parameter to distinct occurrences" depending on the control flow that leads to each one ([POPL 2008](https://www2.ccs.neu.edu/racket/pubs/popl08-thf.pdf)). The declared type is an upper bound; each occurrence gets a subtype of it. The Typed Racket guide describes the effect as narrowing a variable's type "within the appropriate branch of the conditional" ([TR guide](https://docs.racket-lang.org/ts-guide/occurrence-typing.html)).

```racket
(: flexible-length (-> (U String (Listof Any)) Integer))
(define (flexible-length str-or-lst)
  (if (string? str-or-lst)
      (string-length str-or-lst)   ; this occurrence: String
      (length str-or-lst)))        ; this occurrence: (Listof Any), by elimination
```

Different languages name the same thing differently: occurrence typing (Typed Racket), narrowing and control flow analysis (TypeScript, Python), smart casts (Kotlin), type promotion (Dart), refinements (Flow, Luau).

### Tests as Propositions

*A predicate's type says what you learn when it returns true and what you learn when it returns false.*

In Typed Racket, `string?` has type `(-> Any Boolean : String)`: the part after the colon says that a true result means the argument is a `String` and a false result means it is not ([TR guide](https://docs.racket-lang.org/ts-guide/occurrence-typing.html)). The ICFP 2010 *logical types* paper generalized this. Its abstract says the original 2008 system had three weaknesses: ad hoc rules for combining predicates, no reasoning about parts of data structures, and no tracking of complex relationships between tests. The fix was to derive, for each expression, "propositional logic formulas" that hold when it evaluates to true or false, and let "a simple proof system" determine variable types from them ([Logical Types for Untyped Languages](https://dx.doi.org/10.1145/1932681.1863561)).

The typing judgment therefore carries two propositions alongside the type. Schematically:

$$
\Gamma \vdash e : \tau \;;\; \psi_{+} \mid \psi_{-}
$$

**In plain English:** in environment $\Gamma$, expression $e$ has type $\tau$; if $e$ evaluates to a true value then $\psi_{+}$ holds, and if it evaluates to false then $\psi_{-}$ holds. For `(string? x)`, $\psi_{+}$ is "$x$ is a `String`" and $\psi_{-}$ is "$x$ is not a `String`". An `if` type-checks its `then` arm under $\Gamma$ plus $\psi_{+}$ and its `else` arm under $\Gamma$ plus $\psi_{-}$. Connectives compose: for `(and a b)`, the true-proposition is $\psi_{+}^{a} \wedge \psi_{+}^{b}$, and the false-proposition is $\psi_{-}^{a} \vee \psi_{-}^{b}$.

A proposition can be one-sided. The guide's `legal-id?` example uses `#:+ Symbol`: a true result implies `Symbol`, and a false result claims nothing ([TR guide](https://docs.racket-lang.org/ts-guide/occurrence-typing.html)). This matters for predicates like "is a valid identifier", where false does not mean "not a symbol".

### Narrowing With Set Connectives

*If types are sets of values, the then-branch knows the intersection with the tested type and the else-branch knows the intersection with its complement.*

Python's PEP 742 writes this down as the formal rule for `TypeIs`. For a variable with declared type $A$ tested by a predicate returning `TypeIs[R]`:

$$
\text{then: } A \wedge R \qquad\qquad \text{else: } A \wedge \neg R
$$

The PEP says type $NP$ "should be narrowed to A∧R, the intersection of A and R" and $NN$ to "A∧¬R, the intersection of A and the complement of R" ([PEP 742](https://peps.python.org/pep-0742/)).

**In plain English:** inside the `then` branch you know both what you knew before and what the test proved; inside the `else` branch you know what you knew before minus what the test would have matched. For `str | int` tested with `is_str`, that gives `str` and `int`.

Python's ty builds narrowing directly on this: "Type narrowing in ty is based on intersections." After `isinstance(obj, Versioned)` on `obj: Serializable`, ty reveals `Serializable & Versioned`; in the `else` of `isinstance(items, list)` on `Item | list[Item]` it computes `list[Item] & ~Item`, "which effectively acts like `list[Item]`" ([ty docs](https://docs.astral.sh/ty/features/type-system/)). A checker without negation types has to approximate the else-branch, which is where [[Set-Theoretic Types]] earn their keep. Castagna and colleagues argued that occurrence typing "never fully exploited the capabilities" of set-theoretic types and built a general framework on them ([Revisiting Occurrence Typing](https://arxiv.org/abs/1907.05590)).

### Narrowing Is a Dataflow Analysis

*Facts are produced at tests, carried along edges of the control-flow graph, combined at join points and killed by assignments: the shape of every classic forward dataflow problem.*

The Kotlin specification is the clearest official statement. Smart casts run on a control-flow graph in which "most non-trivial expressions and statements are simplified and/or desugared", and the spec says "Flow-sensitive typing may be considered a specific instance of traditional data-flow analysis" ([Kotlin spec](https://kotlinlang.org/spec/type-inference.html)).

**The lattice.** For each tracked reference the analysis keeps a pair $P \times N$: $P$ is "the type, which an expression definitely **has**" and $N$ is "the type, which an expression definitely **does not have**". The type used at a use site is

$$
\mathit{smartCastTypeOf}(e) \;=\; \mathit{typeOf}(e) \;\&\; P \;\&\; \mathit{approxNegationType}(N)
$$

Kotlin has no negation types, so the spec over-approximates $\neg N$ to `kotlin.Any` or `kotlin.Any?` ([Kotlin spec](https://kotlinlang.org/spec/type-inference.html)).

**Transfer functions.** In the spirit of the spec's `assume` rules (simplified here): on the edge where `x is T` holds, $T$ is intersected into $P$; on the edge where `x !is T` holds, $T$ is added to $N$; an assignment `x = y` replaces the fact for `x` with the fact for `y`.

**Join.** At a node with several predecessors, the facts are merged with

$$
P_1 \times N_1 \;\sqcup\; P_2 \times N_2 \;=\; \mathrm{LUB}(P_1, P_2) \times \mathrm{GLB}(N_1, N_2)
$$

and $[\![l]\!] = \bigsqcup_{p \in \mathrm{predecessor}(l)} [\![p]\!](s)$ ([Kotlin spec](https://kotlinlang.org/spec/type-inference.html)).

**In plain English:** after an `if` with two arms, `x` is known to have only what both arms agreed on (the least common supertype) and to lack only what both arms ruled out. This is the same "meet over paths" pattern as the [[Dataflow Analysis#Four Classic Analyses|classic analyses]] such as reaching definitions or constant propagation, with types as the abstract values, so the termination argument is the usual one from [[Abstract Interpretation]]: monotone transfer functions on a lattice, plus something to stop infinite climbing in loops. Kotlin's CFG has a `killDataFlow` instruction that "may be used in loops to speed up data-flow analysis convergence", which the spec says is "the current behaviour of the Kotlin compiler" ([Kotlin spec](https://kotlinlang.org/spec/type-inference.html)).

The join is where languages with and without union types part ways. Kotlin 2.0 made `x is Postponed || x is Declined` smart cast to the "closest common supertype", and the release notes say "The common supertype is an approximation of a union type. Union types are not supported in Kotlin" ([Kotlin 2.0](https://kotlinlang.org/docs/whatsnew20.html)). TypeScript or Python would keep `Postponed | Declined`. The If-T benchmark tests exactly this ("merge_with_union") and found that "Mypy is overly conservative when merging branches" ([If-T](https://users.cs.utah.edu/~blg/publications/apples-to-apples/gg-pj-2025.pdf)).

### Stability: What May Be Narrowed

*A fact about a reference is only valid while nothing outside the analyzed code can change what the reference points to.*

The Kotlin spec calls a narrowable reference a *smart cast sink* and requires it to be *stable*: "its value cannot be changed via means external to the CFG." It lists five sources of instability: concurrent writes, mutable value capturing, separate module compilation, custom getters and delegation ([Kotlin spec](https://kotlinlang.org/spec/type-inference.html)). The user-facing rules follow directly ([Kotlin docs](https://kotlinlang.org/docs/typecasts.html)):

| Reference | Can it be smart cast? (Kotlin docs, quoted) |
|---|---|
| `val` local | "Always, except local delegated properties." |
| `val` property | Only if `private`, `internal`, or checked in the declaring module; never `open` or with a custom getter |
| `var` local | "If the variable is not modified between the check and its usage, is not captured in a lambda that modifies it, and is not a local delegated property." |
| `var` property | "Never, because the variable can be modified at any time by other code." |

Every language in this note has some version of this table; [[#Invalidation: When a Fact Dies|Invalidation]] compares them. Stability is the same question [[Pointer and Alias Analysis]] answers for optimizers: can some other path write this location between here and there?

### Worked Example: A Discriminated Union on the CFG

*One function, its control-flow graph, and the type of `s` at each node.*

```ts
type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "square"; side: number };

function area(s: Shape | null): number {
  if (s === null) return 0;
  if (s.kind === "circle") {
    return Math.PI * s.radius ** 2;
  }
  return s.side ** 2;
}
```

```mermaid
flowchart TD
    E["entry<br/>s: circle | square | null"] --> T1{"s === null"}
    T1 -- true --> R0["return 0<br/>s: null"]
    T1 -- false --> T2{"s.kind === 'circle'<br/>s: circle | square"}
    T2 -- true --> R1["return PI * s.radius ** 2<br/>s: circle"]
    T2 -- false --> R2["return s.side ** 2<br/>s: square"]
```

Step by step:

1. **Entry.** $s : \text{circle} \mid \text{square} \mid \text{null}$.
2. **`s === null`, true edge.** Intersect with `null`: $s : \text{null}$. False edge: intersect with $\neg\text{null}$, leaving $\text{circle} \mid \text{square}$. The early `return` means the false edge is the only way to reach the rest of the function, so no join brings `null` back.
3. **`s.kind === "circle"`.** The test is on a property, but because `kind` is a literal-typed field shared by every member, the checker filters the union *of the whole object*: members whose `kind` cannot be `"circle"` are dropped on the true edge, members whose `kind` must be `"circle"` are dropped on the false edge. That is what TypeScript calls a discriminated union ([TS handbook](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)); Flow calls the same pattern disjoint unions ([Flow docs](https://flow.org/en/docs/lang/refinements/)).
4. **Uses.** `s.radius` type-checks only at the circle node, `s.side` only at the square node.

If you added a `triangle` variant, the last `return s.side ** 2` would become a type error, because the false edge would carry $\text{square} \mid \text{triangle}$.

---

## ***How We Got Here***

---

*The idea started as a way to type existing Scheme programs, was rebuilt on logic, then on set-theoretic types, and meanwhile spread into almost every gradually typed mainstream language under other names.*

```mermaid
timeline
    title Occurrence typing and narrowing
    2008 : Typed Scheme, POPL (occurrence typing named)
    2010 : Logical types, ICFP (propositions and a proof system)
    2016 : Occurrence typing modulo theories, PLDI (solver-backed refinements)
    2021 : Python 3.10 TypeGuard : TypeScript 4.4 aliased conditions
    2022 : On type-cases and union elimination, POPL
    2024 : Python 3.13 TypeIs : TypeScript 5.5 inferred predicates : Kotlin 2.0 K2 smart casts
    2025 : If-T benchmark
    2026 : Elixir 1.20 guard inference : TypeScript 7.0 Go port : semantic soundness proof in Lean (preprint)
```

- **2008, Typed Scheme.** Tobin-Hochstadt and Felleisen's POPL paper introduced occurrence typing as the way to let programmers add types to existing PLT Scheme code ([POPL 2008](https://www2.ccs.neu.edu/racket/pubs/popl08-thf.pdf); extended version [arXiv 1106.2575](https://arxiv.org/abs/1106.2575), which reports a mechanized soundness proof). Typed Scheme later became Typed Racket.
- **2010, logical types.** The ICFP paper replaced ad hoc combination rules with propositions and a proof system, and its abstract says the implementation "handles many more untyped programming idioms than the original system" (paraphrased by the ACM page, [ICFP 2010](https://dx.doi.org/10.1145/1932681.1863561)).
- **2016, modulo theories.** Kent, Kempe and Tobin-Hochstadt added solver-backed refinements (linear arithmetic and bitvectors) to Typed Racket's occurrence typing. On every vector access in a 56,000-line Typed Racket corpus they proved 50% safe with no new annotations and close to 80% with a few changes ([arXiv 1511.07033](https://arxiv.org/abs/1511.07033v2); [PLDI 2016](https://pldi16.sigplan.org/details/pldi-2016-papers/25/Occurrence-Typing-Modulo-Theories)). This is where narrowing meets [[Dependent and Refinement Types]] and [[Bounds Check Elimination]].
- **Mainstream adoption.** TypeScript ("control flow analysis"), Flow ("refinements"), Kotlin ("smart casts"), Dart ("type promotion"), Luau and the Python checkers adopted the same core idea, each with its own list of recognized tests and its own stability rules (sources in [[#What Produces a Fact|What Produces a Fact]]).
- **2019 to 2022, set-theoretic reformulation.** Castagna, Lanvin, Laurent and Nguyễn's *Revisiting Occurrence Typing* (arXiv 2019, published in Science of Computer Programming) built occurrence typing on union, intersection and negation types ([arXiv 1907.05590](https://arxiv.org/abs/1907.05590)). The POPL 2022 paper by Castagna, Laurent, Nguyễn and Lutze showed that union elimination plus type-case rules cover occurrence typing, where "the outcome of type tests gives the same expression different types in different branches" (paraphrased), with a canonical MSC-form and a sound reconstruction algorithm ([POPL 2022](https://popl22.sigplan.org/details/POPL-2022-popl-research-papers/12/On-Type-Cases-Union-Elimination-and-Occurrence-Typing)).
- **2021, Python and TypeScript user predicates mature.** PEP 647 added `TypeGuard` to Python 3.10 ([PEP 647](https://peps.python.org/647)); TypeScript 4.4 (August 2021) started narrowing through conditions stored in constants ([TS 4.4](https://devblogs.microsoft.com/typescript/announcing-typescript-4-4/)).
- **2024.** Python 3.13 added `TypeIs` with two-sided narrowing ([PEP 742](https://peps.python.org/pep-0742/)); TypeScript 5.5 began inferring type predicates and narrowing `obj[key]` for constant `obj` and `key` ([TS 5.5](https://devblogs.microsoft.com/typescript/announcing-typescript-5-5-beta)); Kotlin 2.0 (May 21, 2024) shipped the K2 compiler with smart casts in more places ([Kotlin 2.0](https://kotlinlang.org/docs/whatsnew20.html)); Castagna and Duboc published guard analysis for Elixir ([arXiv 2408.14345](https://arxiv.org/abs/2408.14345v3)).
- **2025 to 2026.** Guo and Greenman's If-T benchmark compared checkers head to head ([If-T](https://users.cs.utah.edu/~blg/publications/apples-to-apples/gg-pj-2025.pdf)); Elixir, TypeScript and the theory all moved (see [[#Where It Is Now|Where It Is Now]]).

---

## ***How It Works***

---

*Real implementations differ in which direction they run the analysis, which tests they understand, how far they chase stored conditions and user predicates, and when they throw facts away.*

### Forward or Backward: Two Ways to Run the Analysis

*Kotlin describes a classic forward pass; TypeScript and Pyright build a reversed graph once and walk it backwards on demand from each use.*

- **Forward (Kotlin, per its spec).** Facts flow from tests along CFG edges and merge at joins, exactly as in [[#Narrowing Is a Dataflow Analysis|the lattice above]]. Every node gets a fact whether or not anything uses it.
- **Backward and lazy (TypeScript).** TypeScript "greedily constructs the control flow graph in the binder", attaching flow nodes to AST nodes, each pointing at its antecedents, so the graph is the CFG reversed. The checker's `getFlowTypeOfReference` starts at a use and walks up: at each node it looks for a narrowing pattern (helpers such as `narrowTypeByTypeof` and `narrowTypeByEquality`), and "If it doesn't find one, it moves up to the node's antecedent." At a branch label it walks each incoming path and unions the results ([Vanderkam, Effective TypeScript, 2024](https://effectivetypescript.com/2024/03/24/flownodes/)).
- **Pyright** also has its binder build a "reverse code flow graph" for each scope so the type analyzer can determine "a symbol's type at any point in the code flow based on its antecedents" ([Pyright internals](https://github.com/microsoft/pyright/blob/main/docs/internals.md)).

The backward, demand-driven style is the [[Language Servers and IDE Tooling|editor]]-friendly one: a variable nobody reads never has its flow type computed, which Vanderkam says saves "an enormous amount of work" ([Effective TypeScript](https://effectivetypescript.com/2024/03/24/flownodes/)). The cost is that one query may walk all the way back to the function's entry.

### What Produces a Fact

*Each language has a fixed menu of test shapes the checker recognizes; anything else is just a boolean.*

| Language | Recognized tests (from its own docs) |
|---|---|
| **Typed Racket** | Any predicate whose type carries a proposition (`string?`, `number?`, user predicates with `:` or `#:+`), `let`-aliases of tested values ([TR guide](https://docs.racket-lang.org/ts-guide/occurrence-typing.html)) |
| **TypeScript** | `typeof`, truthiness, `===`/`!==`/`==`/`!=`, `in`, `instanceof`, assignments, type predicates (`x is T`), assertion functions, discriminant properties ([TS handbook](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)) |
| **Python (typing guide)** | `is not None`, truthiness, `isinstance`, `callable`, `TypeIs`, `TypeGuard`; attribute and subscript narrowing "differ between type checkers" ([typing guide](https://typing.python.org/en/latest/guides/type_narrowing.html)) |
| **Pyrefly** | Adds `hasattr`/`getattr` guards, tagged unions of classes or TypedDicts, tuple length checks, and conditions saved in variables ([Pyrefly, Jan 2026](https://pyrefly.org/blog/type-narrowing/)) |
| **Kotlin** | `is`/`!is`, null checks, `as`, early `return` after a negative check, `&&`/`||` ([Kotlin docs](https://kotlinlang.org/docs/typecasts.html); [Kotlin spec](https://kotlinlang.org/spec/type-inference.html)) |
| **Dart** | Type tests and null checks on locals, and on private final fields since Dart 3.2 ([Dart docs](https://dart.dev/tools/non-promotion-reasons)) |
| **Flow** | `typeof`, equality (`!= null` covers `null` and `undefined`), truthiness, `in`, `instanceof`, assignments, `implies x is T` guards ([Flow docs](https://flow.org/en/docs/lang/refinements/)) |
| **Luau** | Truthiness, `type(x) == "number"`, equality to a literal (giving a singleton type), `assert(...)`, composed with `and`/`or`/`not` ([Luau docs](https://luau.org/types/type-refinements)) |
| **Elixir** | Guards (`is_list`, `is_map_key`, `tuple_size`, `and`/`or`/`not`), patterns, and earlier `case` clauses ([Elixir 1.20](https://elixir-lang.org/blog/2026/06/03/elixir-v1-20-0-released)) |

Two details recur. **Negation flips facts:** Luau's docs say "`not x` will refine `x` to be falsy" ([Luau](https://luau.org/types/type-refinements)). **Early exits count:** Kotlin's docs say the compiler "is even smart enough to know that a cast is safe if a negative check leads to a return" ([Kotlin docs](https://kotlinlang.org/docs/typecasts.html)); in the dataflow picture, the `return` simply removes the edge that would have carried the opposite fact to the join.

### Aliased Conditions

*Storing a test in a variable separates where the fact is produced from where it is used, so the checker has to remember what the boolean means.*

```ts
function f(arg: unknown) {
  const argIsString = typeof arg === "string";
  if (argIsString) {
    arg.toUpperCase();   // error before 4.4, OK since
  }
}
```

TypeScript 4.4 will "do a little bit of extra work to see if it contains a type guard", and "will hop through constants" transitively. The condition and the narrowed value must be stable: "If that type guard operates on a `const`, a `readonly` property, or an un-modified parameter, then TypeScript is able to narrow that value appropriately." The depth is bounded but unspecified: "TypeScript doesn't go arbitrarily deep when checking these conditions" ([TS 4.4](https://devblogs.microsoft.com/typescript/announcing-typescript-4-4/)).

Kotlin 2.0 added the same thing (`val isCat = animal is Cat; if (isCat) animal.purr()`) ([Kotlin 2.0](https://kotlinlang.org/docs/whatsnew20.html)), and Pyrefly keeps a saved condition valid until its subject is reassigned, after which "the x_is_int condition is invalidated" ([Pyrefly](https://pyrefly.org/blog/type-narrowing/)). In proposition terms, the variable `argIsString` is bound to the pair $(\psi_{+}, \psi_{-})$ of its initializer, which is precisely what the 2010 logical-types design makes natural.

### User-Defined Predicates

*A function that returns a boolean can be declared to mean a type test, but most checkers take the declaration on trust.*

| Form | True branch | False branch | Checked against the body? |
|---|---|---|---|
| Typed Racket `(-> Any Boolean : T)` | $T$ | $\neg T$ | Yes, except predicates declared `#:opaque` ([If-T](https://users.cs.utah.edu/~blg/publications/apples-to-apples/gg-pj-2025.pdf)) |
| Typed Racket `#:+ T` | $T$ | nothing | (not covered by the sources here) |
| Python `TypeGuard[T]` (3.10) | exactly $T$ | nothing | No |
| Python `TypeIs[T]` (3.13) | $A \wedge T$ | $A \wedge \neg T$ | No |
| TypeScript `x is T` | $T$ | not $T$ | No; inferred since 5.5 |

Python's `TypeGuard` narrows "only in the positive case" ([PEP 647](https://peps.python.org/647)) and "can narrow to a type that is not a subtype of the original type", which the typing guide warns allows unsafe mutation of invariant containers ([typing guide](https://typing.python.org/en/latest/guides/type_narrowing.html)). `TypeIs` fixes both: the narrowed type must be consistent with the input type, and the false branch subtracts it ([PEP 742](https://peps.python.org/pep-0742/)):

```python
from typing import TypeIs, assert_type

def is_str(x: object) -> TypeIs[str]:
    return isinstance(x, str)

def f(x: str | int) -> None:
    if is_str(x):
        assert_type(x, str)
    else:
        assert_type(x, int)
```

The price of the two-sided form is an "if and only if" contract: the function must return true exactly when the argument has the type. TypeScript 5.5 states the same contract for the predicates it now *infers*: if the function returns `false` then `x` "does *not* have type `T`". It infers `x is T` only when the function has no explicit return type, has a single `return` and no implicit returns, does not mutate its parameter, and returns a boolean tied to a refinement of the parameter ([TS 5.5](https://devblogs.microsoft.com/typescript/announcing-typescript-5-5-beta)). That is what lets `array.filter(x => x !== undefined)` return `T[]` instead of `(T | undefined)[]`.

Nobody checks the hand-written ones. The Python guide: "the type checker does not validate whether the function actually behaves as expected" ([typing guide](https://typing.python.org/en/latest/guides/type_narrowing.html)); If-T: "TypeScript, mypy, and Pyright do not check the soundness of user-defined predicates", and "TypeScript does not allow asymmetric predicates" like Racket's `#:+` ([If-T](https://users.cs.utah.edu/~blg/publications/apples-to-apples/gg-pj-2025.pdf)). A wrong predicate is a cast in disguise, the same trust problem [[Higher-Order Contracts]] and [[Gradual Typing]] address at run time.

### Invalidation: When a Fact Dies

*Between the test and the use, code can run that changes the tested thing. Each language decides how paranoid to be, and this decision drives more user-visible behavior than anything else in narrowing.*

```ts
function func(value: { prop?: string }) {
  if (value.prop) {
    otherFunc();          // might delete value.prop through an alias
    value.prop.charAt(0); // Flow: error. TypeScript: allowed.
  }
}
```

| Language | Policy (from its docs) |
|---|---|
| **Flow** | Drops refinements on object properties after a call that might change them; a bare call does not drop a refinement on a local binding; `readonly` does not help because the callee may hold a mutable reference ([Flow docs](https://flow.org/en/docs/lang/refinements/)) |
| **TypeScript** | Deliberately optimistic about calls. The design notes describe two extremes, "*pessimistic* and reset all narrowings" or "*optimistic* and assume the function doesn't modify any state", conclude that "Both of these seem to be bad", and list mitigations like `readonly` fields and `const` parameters ([TypeScript #9998](https://github.com/microsoft/TypeScript/issues/9998)) |
| **Kotlin** | Never narrows `var` properties, `open` properties or custom getters; a `var` local loses its smart cast if modified in between or captured by a modifying lambda ([Kotlin docs](https://kotlinlang.org/docs/typecasts.html)). Kotlin 2.0 treats lambdas passed to inline functions as called in place, so fewer captures count as leaks ([Kotlin 2.0](https://kotlinlang.org/docs/whatsnew20.html)) |
| **Dart** | Promotes locals and, since 3.2, private final fields; refuses public fields (another library could override them), getters, external fields, variables write-captured by a closure, and variables possibly written in an earlier loop iteration ([Dart docs](https://dart.dev/tools/non-promotion-reasons)) |
| **Typed Racket** | No occurrence typing on a variable mutated with `set!` in its scope, or on top-level REPL variables ([TR guide](https://docs.racket-lang.org/ts-guide/occurrence-typing.html)) |
| **Python** | Advice rather than a rule: "avoid using type narrowing on objects that are mutated from other parts of the code", since another thread or coroutine may have "invalidated the earlier condition" ([typing guide](https://typing.python.org/en/latest/guides/type_narrowing.html)) |

The universal workaround is the same in every language: copy the value into an immutable local, then test the local. Dart's docs show `final count = _count; if (count != null) ...` ([Dart](https://dart.dev/tools/non-promotion-reasons)); Flow's show `const prop = value.prop` ([Flow](https://flow.org/en/docs/lang/refinements/)). That turns a heap location, which [[Pointer and Alias Analysis|alias analysis]] would be needed to reason about, into an SSA-like name with one definition.

### Exhaustiveness and the Empty Type

*Narrowing all the way down to nothing proves a branch is unreachable, which turns "did I handle every case?" into a type check.*

"When narrowing, you can reduce the options of a union to a point where you have removed all possibilities and have nothing left. In those cases, TypeScript will use a `never` type" ([TS handbook](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)). Assigning the narrowed value to a `never` variable in a `default` branch makes adding a new variant without handling it a compile error. In set terms the `default` branch carries $T \wedge \neg t_1 \wedge \dots \wedge \neg t_n$, and exhaustiveness is the question of whether that type is empty, the same question [[Coverage Checking with Guards and GADTs]] and [[Pattern Matching Compilation]] answer for patterns. ty pushes this further: "Reachability analysis in ty is based on type inference", rather than matching known patterns like `sys.version_info >= (3, 10)` ([ty docs](https://docs.astral.sh/ty/features/type-system/)).

### Elixir: Guards and Clause Order

*Elixir narrows from guards and from the clauses that did not match, using real negation types.*

Castagna and Duboc's type system for Elixir has "a fine-grained analysis of guards" that refines types in `case` expressions and guarded function definitions ([arXiv 2408.14345](https://arxiv.org/abs/2408.14345v3)). Elixir 1.20 (June 3, 2026) ships it: "When it comes to guards, we can infer unions, intersections, and negations" ([Elixir 1.20](https://elixir-lang.org/blog/2026/06/03/elixir-v1-20-0-released)).

```elixir
def example(x) when is_map_key(x, :foo), do: ...      # x: %{..., foo: dynamic()}
def example(x) when not is_map_key(x, :foo), do: x.foo # x: %{..., foo: not_set()} -> violation

case System.get_env("SOME_VAR") do
  nil -> :not_found
  value -> {:ok, String.upcase(value)}                 # value: binary(), nil ruled out
end
```

The last example is narrowing by clause order: "Elixir uses information from previous clauses to refine subsequent ones" ([Elixir 1.20](https://elixir-lang.org/blog/2026/06/03/elixir-v1-20-0-released)). The January 2026 post explains why this needs care: "pattern matching order becomes a source of negative type information", but a clause can match only partly, so the checker must distinguish "'surely accepted clauses' and 'potentially accepted clauses'" ([Elixir, Jan 2026](https://elixir-lang.org/blog/2026/01/09/type-inference-of-all-and-next-15/)). Only a surely-accepted clause lets the checker subtract its type from the later ones; a clause with an opaque guard cannot.

### The Alternative: New Names Instead of New Types

*Some languages skip narrowing and make the programmer bind a fresh name in each branch; compilers do the same internally with SSI.*

Rust's `if let` binds new variables: "`let` patterns in an `if` condition allow binding new variables into scope when the pattern matches successfully", and since the 2024 edition they chain with `&&` ([Rust reference](https://doc.rust-lang.org/reference/expressions/if-expr.html)):

```rust
if let Some(inner_opt) = outer_opt
    && let Some(number) = inner_opt
    && number == 1
{ println!("Peek a boo"); }
```

Here no type ever changes: `number` is a new variable with its own type. This sidesteps invalidation entirely, because the new name is immutable and owned by the branch, at the cost of making the programmer write the binding. It is the source-level version of [[SSA Form#Gated SSA and SSI|static single information (SSI) form]], which splits a variable at every branch so that each arm's fact attaches to its own name. Narrowing is the same information kept on the old name.

### Comparison

*How the main systems answer the design questions, as documented.*

| | Typed Racket | TypeScript | Python (PEP 742 checkers) | Kotlin | Dart | Elixir |
|---|---|---|---|---|---|---|
| **Name** | Occurrence typing | Narrowing / CFA | Narrowing | Smart casts | Type promotion | Guard analysis |
| **Else branch** | $\neg T$ via propositions | Remove union members | $A \wedge \neg R$ | $N$ approximated by `Any` | (not covered here) | Negation types |
| **Join** | (not covered here) | Union of each path's type | Union (mypy conservative per If-T) | Common supertype | (not covered here) | (not covered here) |
| **Stored conditions** | `let` aliasing | Yes (4.4, bounded depth) | Pyrefly yes | Yes (2.0) | (not covered here) | Yes, via clauses |
| **User predicates checked** | Yes, unless `#:opaque` | No | No | (not covered here) | (not covered here) | n/a |
| **Mutable fields** | No (`set!` blocks) | Optimistic | Checker-specific | Never `var` properties | Private final only | Immutable data |

---

## ***Where It Is Now***

---

*As of December 2026: the theory is getting a sounder footing, the big industrial checkers are being rewritten for speed while keeping their narrowing behavior, and Python's checkers are competing on narrowing coverage.*

- **Soundness revisited (September 2026).** Fu, Angiuli and Tobin-Hochstadt found that restricting which terms may appear in types, as occurrence typing and many refinement systems do, "often break[s] the substitution property", and that this caused "multiple flaws in the formalism and the syntactic type soundness theorem" of the 2010 calculus. The flaws also appear in related papers and in a Typed Racket soundness bug. They repair the calculus and give "a semantic type soundness proof using step-indexed logical relations, formalized in Lean" ([arXiv 2609.16299](https://arxiv.org/abs/2609.16299), preprint; no venue listed as of this writing).
- **TypeScript 7.0 (July 8, 2026).** The Go-native compiler is a "10x faster native port", with full builds "typically" 8x to 12x faster and parallel type-checker workers (default 4, `--checkers`). The port kept "the structure and logic of the original codebase", and code that compiles cleanly in 6.0 "should compile identically in TypeScript 7.0"; the post does not discuss narrowing specifically ([TS 7.0](https://devblogs.microsoft.com/typescript/announcing-typescript-7.0/)). Practically, control flow analysis semantics carry over unchanged.
- **Elixir 1.20 (June 3, 2026).** Gradual type checking with guard inference for every program without annotations, `dynamic()` acting as a range "which can be refined as it is used", and only guaranteed-to-fail violations reported ([Elixir 1.20](https://elixir-lang.org/blog/2026/06/03/elixir-v1-20-0-released)).
- **Python checkers.** ty bases narrowing on intersections ([ty docs](https://docs.astral.sh/ty/features/type-system/)); Pyrefly (January 2026) claims that "no other type checker as of writing supports the full set of narrowing patterns" it lists, and notes that narrowing lacks standardization ([Pyrefly](https://pyrefly.org/blog/type-narrowing/)); the typing guide still says attribute and subscript narrowing "differ between type checkers" ([typing guide](https://typing.python.org/en/latest/guides/type_narrowing.html)).
- **Kotlin K2.** Since 2.0, smart casts flow through stored conditions, `||` (to the common supertype), lambdas passed to inline functions, `catch`/`finally` and increment operators ([Kotlin 2.0](https://kotlinlang.org/docs/whatsnew20.html)).
- **Measuring.** The If-T benchmark (*The Art, Science, and Engineering of Programming*, vol. 10 no. 2, 2025) has 13 items in four groups (basic narrowing, compound structures, advanced control flow, custom predicates). "Every typechecker has full support for basic narrowing features", only Typed Racket handles `nesting_condition`, and "No language has full support for the benchmark"; Typed Racket fails only `tuple_length` ([If-T](https://users.cs.utah.edu/~blg/publications/apples-to-apples/gg-pj-2025.pdf)).

---

## ***Trade-offs & Open Problems***

---

*Narrowing trades soundness against false alarms, precision against cost, and a clean theory against the messy set of tests real code uses.*

| Trade-off | One side | Other side |
|---|---|---|
| Calls between test and use | Pessimistic: reset facts (sound, many false errors) | Optimistic: keep facts (TypeScript; misses real bugs) |
| User predicates | Trusted declarations (Python, TypeScript) | Checked against the body (Typed Racket) |
| Else-branch | True negation types (ty, Elixir, PEP 742) | Approximate (Kotlin's `approxNegationType`) |
| Join | Keep unions (precise, types grow) | Common supertype (small, loses members) |
| Direction | Forward, every node (simple, eager) | Backward, on demand (lazy, repeated walks) |
| Naming | Narrow the old name (no new syntax) | Bind a new name (`if let`, SSI; no invalidation) |

Open problems:

- **No standard.** Each Python checker recognizes a different set of tests, and Pyrefly calls the lack of standardization room for innovation ([Pyrefly](https://pyrefly.org/blog/type-narrowing/)). Code that checks under one tool can fail under another.
- **Unchecked predicates.** Making `TypeIs` and `x is T` sound means checking the predicate's body, which requires the body's own narrowing to prove the "if and only if" ([If-T](https://users.cs.utah.edu/~blg/publications/apples-to-apples/gg-pj-2025.pdf)).
- **Theory that admits real features.** The 2026 soundness work shows that even the founding calculus had a hole; the authors argue the semantic approach can handle Typed Racket's full occurrence typing ([arXiv 2609.16299](https://arxiv.org/abs/2609.16299)).
- **Loops.** Facts that depend on earlier iterations need a fixpoint; Kotlin resets data flow with `killDataFlow` to converge faster ([Kotlin spec](https://kotlinlang.org/spec/type-inference.html)), and Dart refuses promotion for variables possibly written in an earlier iteration ([Dart](https://dart.dev/tools/non-promotion-reasons)). Both give up precision for termination, as [[Abstract Interpretation#Widening and Narrowing|widening]] does (an unrelated meaning of "narrowing").
- **Beyond types.** Solver-backed refinements get further (80% of vector accesses in the 2016 study) but need annotations and an SMT solver in the checker ([arXiv 1511.07033](https://arxiv.org/abs/1511.07033v2)).
- **Graph IRs.** In a sea-of-nodes compiler, pure nodes float free of the branch that guarded them, so a branch-dependent fact is hard to use, which makes control-flow-sensitive typing awkward (see [[Sea of Nodes]]).

---

## ***Resources***

---

*Primary papers first, then each language's own documentation.*

**Papers**
- Sam Tobin-Hochstadt, Matthias Felleisen, [The Design and Implementation of Typed Scheme, POPL 2008](https://www2.ccs.neu.edu/racket/pubs/popl08-thf.pdf); extended version [arXiv 1106.2575](https://arxiv.org/abs/1106.2575).
- Sam Tobin-Hochstadt, Matthias Felleisen, [Logical Types for Untyped Languages, ICFP 2010](https://dx.doi.org/10.1145/1932681.1863561).
- Andrew M. Kent, David Kempe, Sam Tobin-Hochstadt, [Occurrence Typing Modulo Theories, PLDI 2016](https://pldi16.sigplan.org/details/pldi-2016-papers/25/Occurrence-Typing-Modulo-Theories) ([arXiv](https://arxiv.org/abs/1511.07033v2)).
- Giuseppe Castagna, Victor Lanvin, Mickaël Laurent, Kim Nguyễn, [Revisiting Occurrence Typing (arXiv 1907.05590)](https://arxiv.org/abs/1907.05590).
- Giuseppe Castagna, Mickaël Laurent, Kim Nguyễn, Matthew Lutze, [On Type-Cases, Union Elimination, and Occurrence Typing, POPL 2022](https://popl22.sigplan.org/details/POPL-2022-popl-research-papers/12/On-Type-Cases-Union-Elimination-and-Occurrence-Typing).
- Giuseppe Castagna, [Programming with union, intersection, and negation types](https://arxiv.org/abs/2111.03354): survey; its monomorphic language "implements a very general form of occurrence typing".
- Giuseppe Castagna, Guillaume Duboc, [Guard Analysis and Safe Erasure Gradual Typing: a Type System for Elixir](https://arxiv.org/abs/2408.14345v3).
- Hanwen Guo, Ben Greenman, [If-T: A Benchmark for Type Narrowing](https://users.cs.utah.edu/~blg/publications/apples-to-apples/gg-pj-2025.pdf), Programming 2025.
- Yuquan Fu, Carlo Angiuli, Sam Tobin-Hochstadt, [Revisiting Soundness for Occurrence Typing, Semantically](https://arxiv.org/abs/2609.16299), preprint, September 2026.

**Specifications and official docs**
- [Kotlin spec: type inference and smart casts](https://kotlinlang.org/spec/type-inference.html): the clearest statement of narrowing as dataflow; [Kotlin type checks and casts](https://kotlinlang.org/docs/typecasts.html); [What's new in Kotlin 2.0](https://kotlinlang.org/docs/whatsnew20.html).
- [TypeScript handbook: Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html); [TS 4.4](https://devblogs.microsoft.com/typescript/announcing-typescript-4-4/), [TS 5.5](https://devblogs.microsoft.com/typescript/announcing-typescript-5-5-beta), [TS 7.0](https://devblogs.microsoft.com/typescript/announcing-typescript-7.0/) announcements; [Trade-offs in Control Flow Analysis (#9998)](https://github.com/microsoft/TypeScript/issues/9998).
- [PEP 647 TypeGuard](https://peps.python.org/647); [PEP 742 TypeIs](https://peps.python.org/pep-0742/); [Python typing guide: Type Narrowing](https://typing.python.org/en/latest/guides/type_narrowing.html); [ty type system](https://docs.astral.sh/ty/features/type-system/); [Pyright internals](https://github.com/microsoft/pyright/blob/main/docs/internals.md).
- [Typed Racket guide: Occurrence Typing](https://docs.racket-lang.org/ts-guide/occurrence-typing.html); [Dart: Fixing type promotion failures](https://dart.dev/tools/non-promotion-reasons); [Flow refinements](https://flow.org/en/docs/lang/refinements/); [Luau type refinements](https://luau.org/types/type-refinements); [Elixir 1.20 release](https://elixir-lang.org/blog/2026/06/03/elixir-v1-20-0-released); [Rust reference: if and if let](https://doc.rust-lang.org/reference/expressions/if-expr.html).

**Practitioner explainers**
- Dan Vanderkam, [Flow Nodes: How Type Inference Is Implemented](https://effectivetypescript.com/2024/03/24/flownodes/) (2024): a tour of TypeScript's binder and checker.
- Danny Yang, Rebecca Chen, Abby Mitchell, [Type narrowing in Pyrefly](https://pyrefly.org/blog/type-narrowing/) (January 2026).

---

## ***Related Notes***

---

*Where narrowing connects to the rest of the vault.*

- [[Dataflow Analysis]]: narrowing is a forward dataflow problem with types as the lattice.
- [[Set-Theoretic Types]]: where $T \wedge t$ and $T \wedge \neg t$ come from, and why negation makes the else-branch exact.
- [[Type Systems and Inference]]: the static systems narrowing extends.
- [[Gradual Typing]]: the erasure-based checkers (TypeScript, Python, Elixir) that depend on narrowing to be usable.
- [[Higher-Order Contracts]]: run-time checks, the alternative to trusting user predicates.
- [[Dependent and Refinement Types]]: narrowing with arithmetic facts, as in occurrence typing modulo theories.
- [[SSA Form]]: SSI form gives each branch its own name instead of a narrowed type.
- [[Abstract Interpretation]]: the general framework behind lattice-based analyses (and the other meaning of "narrowing").
- [[Pointer and Alias Analysis]]: why facts about fields and properties die across calls.
- [[Coverage Checking with Guards and GADTs]] and [[Pattern Matching Compilation]]: exhaustiveness as emptiness of the remaining type.
- [[Bidirectional Type Checking]]: checking a branch against a narrowed expected type.
- [[Typestate and Session Types]]: another way types change along control flow, tracking protocol state instead of tests.
- [[Flow-Sensitive Borrow Checking]]: flow-sensitive facts about references in Rust.
- [[Sea of Nodes]]: why branch-dependent type facts are hard in graph IRs.
- [[Bounds Check Elimination]]: proving index safety from earlier tests, the optimizer's version of the 2016 vector-access study.
- [[Language Servers and IDE Tooling]]: why lazy, backward flow typing suits editors.
- [[Type Error Localization]]: explaining why a narrowed type was not what the programmer expected.
- [[Binary Decision Diagrams]] (planned) and [[Algebraic Subtyping]] (planned): representations and inference for the union and negation types narrowing produces.
