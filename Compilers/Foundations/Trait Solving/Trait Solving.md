---
tags:
  - compilers
  - foundations
  - type-systems
  - trait-solving
  - type-classes
  - rust
  - haskell
  - swift
  - logic-programming
status: complete
sources:
  - https://rustc-dev-guide.rust-lang.org/traits/resolution.html
  - https://rustc-dev-guide.rust-lang.org/traits/lowering-to-logic.html
  - https://rustc-dev-guide.rust-lang.org/solve/trait-solving.html
  - https://rustc-dev-guide.rust-lang.org/solve/canonicalization.html
  - https://rustc-dev-guide.rust-lang.org/solve/coinduction.html
  - https://rustc-dev-guide.rust-lang.org/solve/caching.html
  - https://rustc-dev-guide.rust-lang.org/solve/significant-changes.html
  - https://github.com/rust-lang/rust/blob/main/compiler/rustc_type_ir/src/search_graph/mod.rs
  - https://github.com/rust-lang/rust/blob/main/compiler/rustc_next_trait_solver/src/solve/search_graph.rs
  - https://github.com/rust-lang/rust/blob/main/compiler/rustc_next_trait_solver/src/solve/eval_ctxt/mod.rs
  - https://github.com/rust-lang/rust/blob/main/compiler/rustc_session/src/config.rs
  - https://github.com/rust-lang/rust/blob/main/RELEASES.md
  - https://github.com/rust-lang/rust/pull/164209
  - https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/
  - https://goals.rust-lang.org/2026/next-solver.html
  - https://lwn.net/Articles/1063124/
  - https://glonce.com/rustc-s-next-trait-solver-is-due-in/
  - https://github.com/rust-lang/rust/issues/25860
  - https://www.cs.tufts.edu/~nr/cs257/archive/phil-wadler/class.pdf
  - https://www.microsoft.com/en-us/research/?p=252845
  - https://arxiv.org/abs/2001.04301
  - https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/instances.html
  - https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/conformances.tex
  - https://forums.swift.org/t/the-requirement-machine-a-new-generics-implementation-based-on-term-rewriting/55601
created: 2026-12-11
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Traits as Logic Programs|Traits as Logic Programs]]
    - [[#Goals, Candidates and Three Answers|Goals, Candidates and Three Answers]]
    - [[#Induction, Coinduction and Cycles|Induction, Coinduction and Cycles]]
    - [[#Coherence - Why the Answer Must Be Unique|Coherence - Why the Answer Must Be Unique]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Old rustc Solver - Selection and Fulfillment|The Old rustc Solver - Selection and Fulfillment]]
    - [[#Where-Clauses Shadow Impls - a Demo|Where-Clauses Shadow Impls - a Demo]]
    - [[#The Next-Generation Solver - One Goal at a Time|The Next-Generation Solver - One Goal at a Time]]
    - [[#Canonicalization|Canonicalization]]
    - [[#The Search Graph - Cycles as a Fixpoint|The Search Graph - Cycles as a Fixpoint]]
    - [[#Old vs New on the Same Programs|Old vs New on the Same Programs]]
    - [[#Why TAIT, RTN and Async in dyn Wait on It|Why TAIT, RTN and Async in dyn Wait on It]]
    - [[#GHC Instance Resolution|GHC Instance Resolution]]
    - [[#Swift Conformance Lookup and the Requirement Machine|Swift Conformance Lookup and the Requirement Machine]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Every time a generic function is called, the compiler has to prove that some type implements some trait, and to find out which implementation does it. That proof search is a small logic-programming engine inside the type checker, and getting its corner cases right (cycles, ambiguity, caching, associated types) decides what programs a language accepts and whether its type system is sound.*

- **What it is.** Trait solving (Rust), instance resolution (Haskell) and conformance checking (Swift) answer "does `T: Trait` hold, and by which impl?" Each impl is a rule: `impl<T: Clone> Clone for Vec<T>` reads as "`Vec<T>: Clone` holds if `T: Clone` holds". The checker chains rules backwards from the goal, Prolog-style ([rustc dev guide](https://rustc-dev-guide.rust-lang.org/traits/lowering-to-logic.html)).
- **Three answers, not two.** A goal can hold, fail, or be *ambiguous*: "can't tell yet", usually because an inference variable isn't known. Ambiguity is how the solver and [[Type Systems and Inference|type inference]] cooperate: the goal waits until inference learns more.
- **Cycles are the hard part.** Proving `List<T>: Send` needs `Box<List<T>>: Send`, which needs `List<T>: Send` again. Rust accepts that cycle for auto traits and `Sized` (coinduction: an infinite proof is fine) but not for ordinary traits, where a cycle means overflow or ambiguity ([dev guide, coinduction](https://rustc-dev-guide.rust-lang.org/solve/coinduction.html)).
- **rustc is swapping solvers.** The old solver (selection plus a fulfillment worklist) grew over ten years. The next-generation solver canonicalizes every goal, caches globally, and treats cycles as a fixpoint computed by a *search graph*. It has run coherence checking since Rust 1.84 (January 2025), went on by default on nightly on August 21, 2026, and the team calls it "the largest single change to the Rust compiler since its initial release" ([Rust Blog](https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/)).
- **What waits on it.** Type alias `impl Trait`, return type notation and so async methods through `dyn` ([[Naming Opaque Types]], [[Async Functions Through Trait Objects]]), plus fixes for "the remaining type system unsoundnesses".
- **Others.** GHC matches instance heads without backtracking and can build recursive dictionaries; Swift guarantees at most one conformance per type and protocol and answers generic-signature questions with a term-rewriting system called the Requirement Machine.
- **As of December 11, 2026:** rustc `main` (1.102.0) uses the new solver everywhere by default; the 1.101.0 beta and the 1.100.1 stable still use it only for coherence (checked in the source today). So stable Rust gets it in 1.102, due February 4, 2027 on the six-week cadence.

---

## ***The Problem***

---

*A trait bound looks like a simple yes/no lookup, but generic impls make it a search with recursion, unknowns and loops. The checker has to finish, give the same answer every time, and never say yes when the answer is no.*

Take three lines of Rust:

```rust
fn print_all<T: Debug>(xs: &[T]) { /* ... */ }
let v = vec![vec![1u32]];
print_all(&[v]);            // needs Vec<Vec<u32>>: Debug
```

To accept the call, rustc must prove `Vec<Vec<u32>>: Debug`. No impl says that directly. The standard library has `impl<T: Debug> Debug for Vec<T>`, so the goal becomes `Vec<u32>: Debug`, then `u32: Debug`, which an impl states outright. That's a three-step proof, and the impls chosen along the way are exactly what [[Monomorphization]] later stamps out as code.

Real programs make this harder in four ways:

| Difficulty | Example | What the solver must do |
|---|---|---|
| **Unknown types** | `let x = Default::default(); takes_u32(x);` | Goal `?X: Default` can't be decided until `?X` is inferred; answer "ambiguous" and retry later |
| **Several candidates** | a where-clause `T: Get<u16>` and a blanket impl `impl<T> Get<u8> for T` | Pick one, or report ambiguity; never pick differently in two places |
| **Associated types** | `<T as Iterator>::Item == u32` | Normalize the projection, which is itself a trait goal, possibly under binders like `for<'a>` |
| **Cycles** | a recursive `struct List<T> { next: Option<Box<List<T>>> }` asking `List<T>: Send` | Decide when a loop in the proof is a valid proof and when it is nonsense |

Get any of these wrong and the language misbehaves. Too strict and valid code is rejected (the [[Opaque Result Types and Type Erasure|recursive `impl Trait`]] case below). Too loose and the type system is unsound: Rust's issue [#25860](https://github.com/rust-lang/rust/issues/25860), open since 2015, lets safe code forge a `'static` reference through implied lifetime bounds, and the team says fixing the remaining unsoundnesses is blocked on the new solver ([Rust Blog, Aug 2026](https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/)). And too slow is its own failure: the same post reports a crate (`datafusion`) that "compiles more than 8x faster" once the solver changed, meaning most of its old compile time was trait solving.

---

## ***Foundations***

---

*Four ideas carry the rest of the note: impls are logic rules, a goal has three possible answers, a cycle can be a proof or a bug depending on the trait, and the whole thing only works if every goal has at most one answer.*

### Traits as Logic Programs

*An impl is a Horn clause; a trait bound is a query. Rust's solvers are Prolog engines specialized for types.*

Wadler and Blott's 1989 type classes paper set the template: a class constraint is a predicate on types, an instance declaration is a rule for proving it, and the compiler turns each proof into a *dictionary* (a record of method pointers) passed at run time ([[Type Classes and Dictionary Passing]]) ([Wadler & Blott, POPL 1989](https://www.cs.tufts.edu/~nr/cs257/archive/phil-wadler/class.pdf)). Rust passes no dictionaries for static calls; it uses the proof to choose code during [[Monomorphization]], and builds a vtable only for `dyn Trait` ([[Virtual and Interface Dispatch]]).

The rustc dev guide writes impls out as logic ([lowering to logic](https://rustc-dev-guide.rust-lang.org/traits/lowering-to-logic.html)):

```text
Clone(usize).
Clone(Vec<?T>) :- Clone(?T).
```

"For any type `?T`, Clone is implemented for `Vec<?T>` if clone is implemented for `?T`." Proving `Clone(Vec<Vec<usize>>)` applies the second rule twice and the first once. Proving `Clone(Vec<Bar>)` fails because no rule concludes `Clone(Bar)`.

Plain Horn clauses aren't quite enough. Checking a generic function means proving something *for all* `T`, under the assumption that `T`'s where-clauses hold:

```text
fooTypeChecks :- forall<T> { if (Clone(T)) { Clone(Vec<T>) } }.
```

The guide names the logic needed: "first-order hereditary harrop" clauses, "standard Horn clauses with `forall` and `if` in the body". In solver terms, `forall<T>` introduces a *placeholder* (a type you may not choose), and `if (...)` adds to the *param env*, the set of assumptions in scope.

### Goals, Candidates and Three Answers

*A goal is a predicate plus the assumptions it must hold under; each way of proving it is a candidate; the result is yes, no, or maybe.*

In the new rustc solver "a goal is represented as the `predicate` we have to prove and the `param_env` in which this predicate has to hold" ([dev guide](https://rustc-dev-guide.rust-lang.org/solve/trait-solving.html)). Predicates include trait bounds (`Vec<T>: Clone`), projection equalities (`<Vec<T> as IntoIterator>::Item == T`), well-formedness and outlives bounds.

A goal is proved by trying *candidates*:

- **Impl candidates:** user or library impls whose header unifies with the goal.
- **ParamEnv candidates:** where-clauses in scope, like `T: Clone` inside `fn f<T: Clone>`.
- **Built-in candidates:** compiler-provided impls for auto traits (`Send`, `Sync`), `Sized`, `Copy` for tuples, closures, function pointers and so on.
- **Alias-bound candidates:** bounds declared on an associated type or opaque type, usable when the alias can't be normalized further.

The answer is one of:

| Answer | Meaning | Rust representation |
|---|---|---|
| **Yes** | Proved, possibly with constraints on inference variables (e.g. `?X := Vec<?Y>`) and on regions | `Ok(Response { certainty: Yes, .. })` |
| **Maybe** | Ambiguous: more than one way could work, or something isn't known yet, or overflow | `Certainty::Maybe { .. }` |
| **No** | No candidate can apply, whatever inference learns later | `Err(NoSolution)` |

"Maybe" is not an error. During type checking, ambiguous goals sit in a queue; as inference fixes more variables they are retried, and only goals still ambiguous at the end become "type annotations needed" errors. Overflow (hitting the recursion limit) is also reported as "maybe" in the new solver, so the limit "can change a result without failing compilation" ([caching chapter](https://rustc-dev-guide.rust-lang.org/solve/caching.html)).

### Induction, Coinduction and Cycles

*An inductive proof must be finite; a coinductive proof may go on forever. Which one applies decides whether a cycle in the proof search is a success or a failure.*

The dev guide's definitions: "To **inductively** prove a goal you need to provide a finite proof tree for it", while a coinductive proof tree may be infinite ([coinduction chapter](https://rustc-dev-guide.rust-lang.org/solve/coinduction.html)). In fixed-point terms, if $F$ is the "one step of impls" function on sets of facts:

$$
\text{Holds}_{\text{ind}} = \mu X.\, F(X) \qquad \text{Holds}_{\text{coind}} = \nu X.\, F(X)
$$

*The inductive reading takes the **least** fixed point: only facts you can build from the ground up in finitely many steps. The coinductive reading takes the **greatest**: every fact that is consistent with the rules, including ones that only justify each other in a loop.*

Why would a loop ever be a proof? Because for auto traits a loop is exactly what recursive data looks like:

```rust
struct List<T> { value: T, next: Option<Box<List<T>>> }
// List<u32>: Send
//   needs u32: Send                       (impl, done)
//   needs Option<Box<List<u32>>>: Send
//     needs Box<List<u32>>: Send
//       needs List<u32>: Send             <- the original goal again
```

Every component of a `List<u32>` really is `Send`; the loop just reflects that the type contains itself. Treating the cycle as success is sound here because the auto-trait impl is structural and the same "impl" is used all the way down. rustc therefore treats auto traits, `Sized` and well-formedness goals as coinductive: "We currently only consider auto-traits, `Sized`, and `WF`-goals to be coinductive" ([coinduction chapter](https://rustc-dev-guide.rust-lang.org/solve/coinduction.html)).

For ordinary traits a cycle is rejected, and for associated-type normalization accepting it would be unsound. The guide's example: if `<() as Trait>::Assoc` is defined as itself, a coinductive reading would let it "normalize" to any type at all, `Vec<u32>` included. The proposed rule is that normalization must be *productive*: a cycle is acceptable only if it passes through a real type constructor.

### Coherence - Why the Answer Must Be Unique

*If two impls could both prove `T: Trait`, different parts of the program could pick different ones. Languages either forbid overlap or define a strict winner.*

Trait solving is only meaningful if "which impl?" has one answer program-wide. Rust enforces this with *coherence*: impls may not overlap, and the *orphan rule* stops a crate from implementing a foreign trait for a foreign type. Checking overlap is itself a trait-solving problem ("can any type satisfy both impl headers and their where-clauses?"), which is why coherence was the first place rustc switched to the new solver (Rust 1.84, January 2025: "The next-generation trait solver is now enabled for coherence, fixing multiple soundness issues" ([RELEASES.md](https://github.com/rust-lang/rust/blob/main/RELEASES.md))). Rust 1.100 (November 12, 2026) extended that to the orphan check ("Enable next solver by default in orphanck").

Swift states the same property directly: global conformance lookup is *coherent* if looking up a conformance you already have gives the same one back, and Swift guarantees it only "if there is *at most* one conformance for every possible pairing of type with protocol" ([Swift generics book](https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/conformances.tex)). GHC allows overlap but defines a winner (see [[#GHC Instance Resolution|GHC Instance Resolution]]).

---

## ***How We Got Here***

---

*Type classes gave the logic in 1989; Rust spent 2015 to 2023 trying to reuse a general logic engine (Chalk), then rebuilt the ideas inside rustc. GHC, Lean and Swift each hit cycles, ambiguity or undecidability along the way and answered differently.*

```mermaid
timeline
    title Trait and instance resolution
    1989 : Wadler and Blott, type classes as predicates with dictionary passing
    2005 : Lämmel and Peyton Jones, Scrap your boilerplate with class, recursive dictionaries in GHC
    2015 : Chalk's first commit (July), Rust traits as Prolog-like logic
    2017 : Lowering Rust traits to logic, blog series and Chalk rules
    2020 : Tabled typeclass resolution for Lean 4
    2022 : Swift Requirement Machine replaces the GenericSignatureBuilder (5.6) : rustc next-generation solver starts (October)
    2023 : Rust decides not to adopt Chalk, rewrites the solver inside rustc
    2024 : Rust 1.79 makes inductive cycles ambiguous
    2025 : Rust 1.84 (Jan) uses the new solver for coherence : rust-analyzer drops Chalk (Oct)
    2026 : New solver default on nightly (Aug 21) : Stabilization FCP (Oct 14) : main switched, 1.102 (Dec)
```

- **1989, type classes.** Wadler and Blott introduced classes as a way to make ad-hoc polymorphism "less ad hoc", translating class constraints into dictionary arguments ([POPL 1989](https://www.cs.tufts.edu/~nr/cs257/archive/phil-wadler/class.pdf)). Instance resolution is the step that builds those dictionaries.
- **2005, cycles become a feature in Haskell.** Lämmel and Peyton Jones's *Scrap your boilerplate with class* (ICFP 2005) needed instances that depend on themselves, and pointed out "the usefulness of recursive dictionaries" ([MSR page](https://www.microsoft.com/en-us/research/?p=252845)): GHC can tie the knot and build a dictionary that refers to itself.
- **2015 to 2023, Chalk.** Chalk began in July 2015 as an attempt to express Rust's trait system as Prolog-like logic rules ([Glonce](https://glonce.com/rustc-s-next-trait-solver-is-due-in/)), with an SLG (tabling) solver and later a recursive solver ([LWN](https://lwn.net/Articles/1063124/)). rust-analyzer used it for years. In 2023 the team decided not to adopt Chalk in rustc, mainly because its error messages lagged behind rustc's, and to rewrite the solver inside the compiler using Chalk's lessons ([LWN](https://lwn.net/Articles/1063124/)).
- **2020, tabling in Lean.** Selsam, Ullrich and de Moura's tabled typeclass resolution targeted "exponential running times in the presence of diamonds and divergence in the presence of cycles", and was implemented for Lean 4 ([arXiv 2001.04301](https://arxiv.org/abs/2001.04301)). Tabling is memoization that also detects when a subgoal is already in progress, the same two concerns rustc's search graph handles.
- **2022, Swift and term rewriting.** Slava Pestov's Requirement Machine replaced the GenericSignatureBuilder, which had exponential time and memory on wide protocol hierarchies and minimization bugs ([Swift Forums, Feb 2022](https://forums.swift.org/t/the-requirement-machine-a-new-generics-implementation-based-on-term-rewriting/55601)).
- **2022 to 2026, rustc's next solver.** Work "officially started in October 2022" ([Glonce](https://glonce.com/rustc-s-next-trait-solver-is-due-in/)). Rust 1.79 (June 2024) changed "inductive trait solver cycles to be ambiguous"; 1.84 (January 2025) used the new solver for coherence; rust-analyzer switched from Chalk to it on October 27, 2025 ([[Language Servers and IDE Tooling]]). LWN counted 76 open and 78 closed bugs tied to the new solver in March 2026 ([LWN](https://lwn.net/Articles/1063124/)); it went on by default on nightly on August 21, 2026.

---

## ***How It Works***

---

*First the old rustc design and a quirk both solvers share, then the new solver's three parts (eager nested goals, canonicalization, the search graph), then real compiler output comparing the two, then GHC and Swift.*

### The Old rustc Solver - Selection and Fulfillment

*A worklist of obligations; for each, find the one candidate that applies, confirm it, and push its nested obligations back on the list.*

The dev guide describes three parts: selection, fulfillment and evaluation ([trait resolution](https://rustc-dev-guide.rust-lang.org/traits/resolution.html)).

- **Obligations.** "We use the term *obligation* to refer to a trait reference in need of an impl." Type checking emits them as it walks function bodies.
- **Selection** decides how one obligation can be resolved and returns `Ok(Some(selection))`, `Ok(None)` ("we are not yet sure whether the obligation can be resolved or not"), or `Err` (definitely not). It runs in two phases:
    - *Candidate assembly* collects impls whose headers unify with the obligation (ignoring their where-clauses) and where-clauses from the param env. If several survive, *winnowing* evaluates their where-clauses to drop ones that can't hold. The guide's example: with `impl<T: Copy> Get for T` and `impl<T: Get> Get for Box<T>`, a call on `Box<u16>` matches both headers, but the first needs `Box<u16>: Copy`, which fails, so one candidate remains.
    - *Confirmation* unifies the chosen impl's remaining type parameters with the obligation; "Confirmation is where an error would be reported" when, for example, an impl fixes an output type the caller disagrees with.
- **Fulfillment** is "a worklist of obligations to be selected". Selecting an impl adds its where-clauses as new obligations, and the loop runs until everything is proved, an error appears, or only ambiguous obligations remain. Fulfillment is also what "constrains inference variables".
- **Evaluation** answers "does this hold?" *without* constraining inference variables, and winnowing uses it.

The design grew incrementally over ten years, and its weak points are structural: it normalizes associated types eagerly (which fails for aliases under binders such as `for<'a>`), it only iterates nested goals to a fixpoint in fulfillment and not in evaluation, and its caching wasn't built around a uniform notion of "the same goal" ([significant changes](https://rustc-dev-guide.rust-lang.org/solve/significant-changes.html)).

### Where-Clauses Shadow Impls - a Demo

*If a where-clause can prove a goal, impls are not considered at all. This rule is old, the new solver keeps it on purpose, and it surprises people.*

The dev guide lists it as a "major quirk" of the new solver kept for compatibility: if a `ParamEnv` or alias-bound candidate can prove a goal, "all impl candidates are discarded" ([significant changes](https://rustc-dev-guide.rust-lang.org/solve/significant-changes.html)). Run on rustc 1.97.0 with both solvers:

```rust
trait Get<X> { fn get(&self) -> X; }
impl<T> Get<u8> for T { fn get(&self) -> u8 { 8 } }

pub fn f<T: Get<u16>>(t: T) -> u8 {
    t.get()
}
```

```text
error[E0308]: mismatched types
 --> shadow.rs:5:5
  |
4 | pub fn f<T: Get<u16>>(t: T) -> u8 {
  |                                -- expected `u8` because of return type
5 |     t.get()
  |     ^^^^^^^ expected `u8`, found `u16`
```

The method call creates the goal `T: Get<?X>`. Two candidates could apply: the where-clause `T: Get<u16>` and the blanket impl `Get<u8> for T`. Because the where-clause applies, the impl is hidden, so `?X := u16` and the return type mismatches. Writing the trait out, `<T as Get<u8>>::get(&t)`, compiles with both solvers: the goal `T: Get<u8>` doesn't match the where-clause, so the impl is used. The benefit of the rule is that generic code is checked against its declared bounds, not against whichever impls happen to exist; the cost is examples like this one.

### The Next-Generation Solver - One Goal at a Time

*Each goal is solved as a pure, cacheable query: canonicalize it, check the cache, try every candidate (recursively solving nested goals right away), merge the candidates' answers, and return one canonical response.*

```mermaid
flowchart TD
    A["Goal: predicate + param_env<br/>e.g. Vec#lt;?x#gt;: Clone"] --> B["Canonicalize<br/>exists#lt;T#gt; Vec#lt;T#gt;: Clone"]
    B --> C{"Global cache hit?"}
    C -- yes --> R["Instantiate response<br/>in caller's inference context"]
    C -- no --> D{"Goal already on<br/>the search stack?"}
    D -- "yes: cycle" --> E["Use provisional result<br/>(Yes if coinductive,<br/>ambiguous otherwise)"]
    D -- no --> F["Assemble candidates:<br/>param env, alias bounds,<br/>impls, built-ins"]
    F --> G["For each candidate:<br/>solve nested goals now,<br/>recursively"]
    G --> H["Merge candidate responses<br/>(env candidates hide impls)"]
    H --> I{"Cycle head and result<br/>differs from provisional?"}
    I -- "yes (max 8 steps)" --> G
    I -- no --> J["Store in cache (cycle roots only)"] --> R
    E --> R
```

Compared with the old design ([significant changes](https://rustc-dev-guide.rust-lang.org/solve/significant-changes.html)):

- **Nested goals are evaluated eagerly** inside the query instead of being handed back to a caller's worklist, and they are always iterated to a fixpoint.
- **Alias equality is deferred.** Relating `<T as Iterator>::Item` to another type emits an `AliasRelate` goal that waits until the alias can be normalized, instead of normalizing eagerly. That is what fixes associated types under binders.
- **Normalization is a function.** `NormalizesTo` goals compute *the* normalized type into a fresh inference variable rather than checking against an expected type.
- **Diagnostics come from proof trees** built lazily on the error path, so the common, successful path doesn't pay for error bookkeeping. The guide still calls this "not yet fully fleshed out and somewhat hacky". How the `BestObligation` walk picks the obligation to blame is covered in [[Type Error Localization]].

### Canonicalization

*Rename the unknowns in a goal to bound variables so that `u32: Trait<?x>` and `u32: Trait<?y>` are the same query, solve it once, and translate the answer back.*

The dev guide's example ([canonicalization](https://rustc-dev-guide.rust-lang.org/solve/canonicalization.html)):

| Step | Value |
|---|---|
| Caller's goal | `u32: Trait<?x>` (`?x` is an inference variable in the caller) |
| Canonical query | `exists<T> u32: Trait<T>`, remembering `T` stands for `?x` |
| Inside the query | instantiate `T` as a fresh `?0`; prove `u32: Trait<?0>`; it holds only if `?0 = Vec<?1>` |
| Canonical response | `Certainty::Yes`, with `T` mapped to `exists<U> Vec<U>` |
| Back in the caller | instantiate `U` as a fresh `?z`, unify `?x` with `Vec<?z>` |

Three details matter:

- **Regions are erased into fresh variables.** `&'a (): Trait<'a>` becomes `exists<'0, '1> &'0 (): Trait<'1>`: the solver checks the shape first and returns the needed outlives relations (`'a: 'b`) as *external constraints* for borrow checking to solve later ([[Flow-Sensitive Borrow Checking]]).
- **Generic parameters become placeholders** in the root universe, so the same generic goal in two functions can share a cache entry.
- **It forces a fixpoint algorithm for cycles.** Canonicalizing nested goals during evaluation means the solver can no longer see "this exact inference variable again", only "this canonical goal again", and "canonicalizing goals during evaluation forces the new implementation to use a fixpoint algorithm" ([significant changes](https://rustc-dev-guide.rust-lang.org/solve/significant-changes.html)). The guide's warning example: `impl<T> Foo for Wrapper<Wrapper<T>> where Wrapper<T>: Foo` makes `Wrapper<?0>: Foo` lead to `Wrapper<?1>: Foo`, which canonicalizes to the same goal even though the proof tree isn't actually infinite.

Canonicalization is the trait-solver version of [[Interning and Hash-Consing|hash-consing]]: make equal things identical so a lookup table can find them, and the reason the global cache can work across functions and, with incremental compilation, across compiler runs ([[Incremental Computation]]).

### The Search Graph - Cycles as a Fixpoint

*When a goal depends on itself, start from a guess, re-solve the cycle with that guess, and repeat until the answer stops changing. Inductive and coinductive cycles differ only in the first guess.*

The search graph is "responsible for caching and cycle detection in the trait solver", and its source calls it "one of the most-involved self-contained components of the compiler"; it is fuzz-tested ([search_graph/mod.rs](https://github.com/rust-lang/rust/blob/main/compiler/rustc_type_ir/src/search_graph/mod.rs)). How a cycle is solved ([caching chapter](https://rustc-dev-guide.rust-lang.org/solve/caching.html), [search_graph.rs](https://github.com/rust-lang/rust/blob/main/compiler/rustc_next_trait_solver/src/solve/search_graph.rs)):

1. Goals being solved sit on a stack. Reaching a goal already on the stack makes that entry a **cycle head**.
2. The recursive use returns a **provisional result** chosen by the *kind* of path from the head back to itself:

| `PathKind` (rustc source) | When | Initial provisional result |
|---|---|---|
| `Coinductive` | the cycle has at least one coinductive step (auto trait or `Sized` goal) | `Yes`, no constraints |
| `Unknown` | only normalization and coinductive-trait steps that aren't yet trusted | ambiguous (overflow) |
| `ForcedAmbiguity` | a cycle through where-clauses of ordinary traits | ambiguous |
| `Inductive` | only unproductive steps | treated as `Unknown` for now |

3. When the head finishes, compare its result with the provisional one. Equal: the cycle is solved. Different: replace the provisional result and **rerun** the head. After the first iteration only the provisional result matters, not the path kind.
4. Give up after `FIXPOINT_STEP_LIMIT = 8` reruns and return ambiguity.
5. Only the **cycle root** (the deepest stack entry involved in any cycle) goes into the global cache, because a participant's answer can depend on which goal happened to be the root. A per-cycle *provisional cache* may affect behavior "as long as the resulting behavior is still correct", while the global cache "has to be completely unobservable".

As an equation, with $E$ the "evaluate the head once, given a guess for the recursive uses" step:

$$
r_0 = \text{init}(\text{PathKind}), \qquad r_{i+1} = E(r_i), \qquad \text{stop when } r_{i+1} = r_i \text{ or } i = 8
$$

*Start from the guess the path kind allows (optimistic "yes" for coinductive cycles, cautious "maybe" otherwise), keep re-solving with the latest answer plugged in, and accept the first answer that reproduces itself. This is the same chaotic-iteration idea as [[Dataflow Analysis]], applied to proofs.*

Why are ordinary-trait cycles "ambiguous" instead of "no"? The source is explicit: "We probably want to make all traits coinductive in the future", so a cycle through ordinary where-clauses returns ambiguity "to prevent people from relying on this" ([eval_ctxt](https://github.com/rust-lang/rust/blob/main/compiler/rustc_next_trait_solver/src/solve/eval_ctxt/mod.rs)). Returning `No` would let crates depend on the cycle failing (say, via negative reasoning in coherence), which would make the planned switch a breaking change. For inductive cycles the comment is "we are not 100% confident in the implementation yet and any incorrect errors would be unsound". The goal plan includes "an RFC on cycle semantics" ([project goal](https://goals.rust-lang.org/2026/next-solver.html)).

### Old vs New on the Same Programs

*Run on the local rustc 1.97.0 (July 2026 stable) with the default solver and with `-Znext-solver=globally`. Note that 1.97's next solver is older than today's nightly.*

| Program | Old solver | Next solver |
|---|---|---|
| `List<u32>: Send` for a recursive list (coinductive auto-trait cycle) | compiles | compiles |
| Recursive `impl Trait`: `fn foo(b: bool) -> impl Sized { if b { foo(false) + 1 } else { 0 } }` (the Rust Blog's example) | `error[E0369]: cannot add {integer} to impl Sized` | compiles |
| `impl<T: OtherTrait> Trait for (T, for<'a> fn(<T as OtherTrait>::Assoc<'a>))` used with `(u32, for<'a> fn(&'a u32))` (Rust Blog's example) | `error[E0277]: the trait bound ... is not satisfied` | compiles |
| `impl<T: Debug> Debug for Node<T> where Option<Box<Node<T>>>: Debug` (cycle through an ordinary trait) | `error[E0275]: overflow evaluating the requirement Node<u32>: Debug` | same E0275 |
| Same shape for `Clone` with `where Option<Box<List<T>>>: Clone`, then `l.clone()` | `error[E0599]: no method named clone found` | `error[E0275]: overflow evaluating the requirement List<u32>: Clone` |
| Where-clause shadowing (demo above) | E0308 | E0308 |

Reading the rows:

- **Recursive `impl Trait`.** The old solver special-cased return-position `impl Trait` by reading the signature, so inside `foo`, the recursive call's type was just "opaque" and `+ 1` had no impl. The new solver's opaque-type handling lets the body see the hidden type it is defining ([Rust Blog](https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/)).
- **Higher-ranked associated types.** The old solver needed to normalize `<T as OtherTrait>::Assoc<'a>` eagerly while `T` was still unknown and under the `for<'a>` binder, so matching failed. Deferred `AliasRelate` goals wait until `T = u32` is known.
- **The `Debug`/`Clone` cycles** are the cases the coinduction chapter says should eventually be accepted: the natural recursive impl is fine *without* the where-clause (the method call is checked inside the impl), but moving the requirement into the where-clause turns it into a trait-solver cycle through an ordinary trait. Both solvers reject it; the old one even reports the method as missing. Making all traits coinductive would accept these, once the implied-supertrait and normalization soundness problems listed in the chapter are fixed.

### Why TAIT, RTN and Async in dyn Wait on It

*Named opaque types can be defined and used anywhere a type can appear, so "what is this opaque type's hidden type?" becomes part of trait solving itself. Only the new solver models that.*

- **Opaque types as solver state.** With type alias `impl Trait` (TAIT), a function inside the defining scope may both *define* the hidden type and *ask trait questions* about the alias. The new solver tracks opaque-type definitions as part of each query's inputs and outputs (note the `AccessedOpaques` in the search-graph signatures above), so a cached answer records which opaques it looked at. The old solver had only the signature-reading shortcut. The Rust Blog: this rework "is why the next-generation trait solver is necessary to stabilize TAIT and RTN" ([Rust Blog](https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/)); details in [[Naming Opaque Types]].
- **Return type notation** (`T: Trait<method(..): Send>`) names a method's opaque return type in a bound. That puts auto-trait goals on opaque types into ordinary where-clauses, where the leakage of `Send` through opaques ([[Auto Trait Leakage]]) and cycles meet. RTN is the caller-side half of making async methods usable through `dyn Trait` with `Send` bounds ([[Async Functions Through Trait Objects]]).
- **Beyond opaques.** The project goal lists more features stalled on the old implementation: "coinductive trait semantics, perfect derive, where-bounds on binders, and better higher-ranked bound handling", and the Rust Blog adds new implicit default bounds such as `Move` and `Forget` ([project goal](https://goals.rust-lang.org/2026/next-solver.html)).

### GHC Instance Resolution

*GHC commits to an instance by its head alone and never backtracks. Overlap is allowed with explicit pragmas, termination is guaranteed by syntactic conditions unless you opt out, and cycles can produce recursive dictionaries.*

From the GHC user's guide ([instance declarations](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/instances.html)):

- **Heads only.** "When matching, GHC takes no account of the context of the instance declaration." So `instance Show a => Show [a]` matches every `Show [t]` goal, and only after committing does GHC try to prove `Show t`. Rust's winnowing step, which looks at where-clauses to drop candidates, has no counterpart; the price is that a failed context is an error rather than a reason to try another instance.
- **Overlap rules.** By default "exactly one instance must match". With `OVERLAPPING`/`OVERLAPPABLE`/`OVERLAPS` pragmas, a more specific instance beats a less specific one. If several non-incoherent candidates remain, "the search fails"; if all remaining are `INCOHERENT`, GHC returns "an arbitrary surviving candidate". The guide warns that overlap can cause incoherence and that the specializer assumes classes are coherent.
- **Termination by syntax.** The Paterson conditions require each context constraint to be smaller than the instance head ("No type variable has more occurrences in the constraint than in the head", fewer constructors and variables, no type functions) so "each reduction step makes the problem smaller by at least one constructor". The coverage condition does the same for functional dependencies. `UndecidableInstances` lifts these, permitting instances "which may lead to type-checker non-termination".
- **Cycles.** GHC can solve a goal using a dictionary for itself, building a recursive dictionary, which is how the SYB-with-class instances work ([Lämmel & Peyton Jones, ICFP 2005](https://www.microsoft.com/en-us/research/?p=252845)). The guide's section on loopy superclasses restricts how a wanted superclass constraint may be solved from givens, because otherwise "subtle looping dictionaries" can be built: the same implied-supertrait unsoundness rustc's coinduction chapter worries about.

| | rustc | GHC |
|---|---|---|
| Candidate choice | assemble, winnow by where-clauses, env hides impls | match heads only, commit, no backtracking |
| Overlap | forbidden (specialization unstable) | allowed with pragmas, most specific wins |
| Termination | recursion limit, overflow is ambiguity | Paterson/coverage conditions, or opt out |
| Cycles | coinductive for auto traits, `Sized`, WF; otherwise ambiguity or overflow | recursive dictionaries, restricted for superclasses |
| Result of a proof | chosen impl for [[Monomorphization]] or a vtable | dictionary passed at run time (specialized when possible) |

### Swift Conformance Lookup and the Requirement Machine

*Swift splits the problem: looking up a concrete conformance is a table lookup, while reasoning about generic type parameters is a rewriting problem solved by Knuth-Bendix completion.*

From the Swift generics book ([conformances chapter](https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/conformances.tex)):

- **Global conformance lookup.** Every nominal type has a *conformance lookup table* holding conformances declared on it, its extensions and (for classes) its superclasses. Asking whether `Array<Int>` conforms to `P` finds the normal conformance of `Array` and applies `Array<Int>`'s substitutions to it. For a type parameter, lookup forms an *abstract conformance* whose validity the generic signature must establish.
- **Conditional conformances** (`extension Array: Equatable where Element: Equatable`) are found by lookup but their conditional requirements are checked separately, the Swift version of Rust's nested goals.
- **Uniqueness is assumed, not always guaranteed.** Coherence holds only with at most one conformance per type-protocol pair. Retroactive conformances (a type and protocol both from other modules) can create overlapping conformances, after which "The compiler will pick the first one it finds, but this may not be consistent between invocations". Swift 6 warns about them unless marked `@retroactive`. Library evolution plus subclassing can still produce overlap at run time, and the book says fixing that "would be a major undertaking". Runtime checks like `x as? P` search conformance records in the binary ([[Runtime Type Metadata and Reflection]], [[Swift Witness Tables and Resilience]]).
- **Generic signatures by term rewriting.** Questions like "does `T.Element` conform to `Hashable`?" or "are `T.Index` and `U.Index` the same type?" under a set of requirements are answered by the Requirement Machine, which encodes requirements as a string rewriting system and completes it with [[Superposition and Saturation Theorem Proving#Critical Pairs and Knuth-Bendix Completion|Knuth-Bendix]]. Pestov: completion "is a semi-decision procedure that either terminates with a correct solution or runs forever", so it runs under limits and rejects signatures that exceed them; "A valid Swift compiler *cannot* claim to accept all 'syntactically valid' generic signatures" ([Swift Forums](https://forums.swift.org/t/the-requirement-machine-a-new-generics-implementation-based-on-term-rewriting/55601)).
- **Associated type inference is NP-hard.** The book encodes 3SAT as a protocol conformance whose valid type-witness assignments are satisfying assignments, so inferring associated types can solve SAT.

---

## ***Where It Is Now***

---

*As of December 11, 2026: the new solver is the default on rustc `main` and ships to stable in 1.102 (February 2027). The cycle-semantics RFC, broad coinduction, and the features waiting behind the solver are next.*

**Rust (checked against rustc source on December 11, 2026)**

- **Release state.** On `main` (version 1.102.0) `NextSolverConfig::default()` returns `Globally`. On `beta` (1.101.0) and on stable 1.100.1 it still returns `Coherence` unless the build sets `CFG_DEFAULT_NEXT_SOLVER_GLOBALLY`, the switch used for nightly ([config.rs](https://github.com/rust-lang/rust/blob/main/compiler/rustc_session/src/config.rs)). With 1.100.0 released November 12, 2026 ([RELEASES.md](https://github.com/rust-lang/rust/blob/main/RELEASES.md)), the six-week cadence puts 1.101 on December 24, 2026 and 1.102 on February 4, 2027.
- **How it got there.** lcnr's stabilization PR [#164209](https://github.com/rust-lang/rust/pull/164209) entered final comment period on October 14, 2026, targeting 1.101 with a note that the team could delay "by at most one release if necessary". A November 29 write-up of a EuroRust 2026 talk by a developer who worked on solver performance full time says it "will finally land in Rust 1.102.0", and that performance "was a major blocker" late on ([Glonce](https://glonce.com/rustc-s-next-trait-solver-is-due-in/)). I found no official post explaining the one-release slip; the source tree matches 1.102.
- **Measured impact.** Over 200 GitHub issues fixed ("an underapproximation"); across the top 20,000 crates "nearly all" performed the same, with `datafusion` over 8x faster and a type-level chess program going from hanging to about a minute ([Rust Blog](https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/)). Known breakage is tracked in issue #160895, which the blog links.
- **Still open in the design.** Inductive cycles start as ambiguity; ordinary-trait cycles are forced ambiguous; coinduction for all traits waits on the implied-supertrait and productive-normalization problems ([coinduction chapter](https://rustc-dev-guide.rust-lang.org/solve/coinduction.html)). The provisional-cache section of the caching chapter is still a TODO. Remaining goal items are the cycle-semantics RFC, then removing the old implementation ([project goal](https://goals.rust-lang.org/2026/next-solver.html)).
- **Downstream.** TAIT, ATPIT and RTN are still unstable on `main`; their goal says stabilization "is intended to happen late this year", which can't happen on stable before 1.102 ([[Naming Opaque Types]]). rust-analyzer already uses the same solver as rustc ([[Language Servers and IDE Tooling]]). a-mir-formality models trait proving in its `prove/` module ([[Mechanized Language Specifications]]).

**Haskell and Swift**

- GHC's guide (latest) still documents head-only matching, the overlap pragmas and the Paterson conditions as above; the deprecated `OverlappingInstances`/`IncoherentInstances` flags remain deprecated in favor of pragmas.
- Swift's generics book on `main` still says overlapping conformances are a known limitation and that associated type inference could move to an exact-cover (XCC) solver "if the time spent in associated type inference ever becomes non-trivial".

---

## ***Trade-offs & Open Problems***

---

*Every design here trades completeness for termination, flexibility for coherence, or simplicity for speed. The big open question for Rust is how far coinduction can go without becoming unsound.*

- **Coinduction everywhere vs soundness.** All-coinductive traits would accept the natural recursive `Clone`/`Debug` where-clauses and allow implied bounds from impl headers (fixing issue #100051-style holes). But the guide shows two ways it goes wrong: proving a supertrait using itself, and normalizations that justify themselves. The proposed productivity rule is, in the author's words, "subtle and might be wrong" ([coinduction chapter](https://rustc-dev-guide.rust-lang.org/solve/coinduction.html)).
- **Ambiguity as a placeholder.** Answering "maybe" for cycles keeps the future open but means users see "type annotations needed" or overflow where the honest answer is "this design question isn't settled".
- **Caching vs observability.** Results must not depend on cache state, cycle order or remaining recursion depth, so entries store depth information and only cycle roots are cached globally. The guide admits this is "more restrictive than necessary".
- **Performance cliffs.** Canonicalizing and caching every nested goal costs time on simple code and wins big on pathological code. Before stabilization, the solver team reported memory that grows quadratically in nested goals for deep auto-trait proofs ([[Type Systems and Inference]]). Fixpoint reruns can multiply work in big cycles; the step limit of 8 bounds that, at the price of ambiguity.
- **Shadowing vs flexibility.** Env candidates hiding impls makes generic code predictable but rejects programs like the `Get<u8>`/`Get<u16>` demo. The new solver keeps the rule deliberately, as a compatibility "major quirk".
- **Commit-and-fail vs search.** GHC's no-backtracking commitment makes resolution predictable and fast but rejects programs a backtracking search would accept; Rust's winnowing is a limited form of that search. Tabling (Lean 4) shows full search can be made efficient, but it complicates error messages, the very reason rustc didn't adopt Chalk.
- **Undecidability.** Swift's Requirement Machine and GHC's `UndecidableInstances` both admit that the general problem has no total algorithm. Languages choose between syntactic restrictions (Paterson), resource limits (Swift completion limits, Rust's recursion limit) and opt-outs. Datalog-style evaluation is one more option, used for analyses rather than type checking today ([[Datalog-Based Program Analysis]]).
- **Coherence across modules.** Rust's orphan rule is strict enough to give global uniqueness but blocks legitimate impls; Swift's looser retroactive conformances risk overlap at run time. Neither has a sound and flexible middle ground yet; ML-style modules avoid the problem by passing implementations explicitly ([[ML Module Systems and Abstract Types]]).

---

## ***Resources***

---

*Read the dev guide's "solve" chapters for the new design, the Rust Blog for its effects, and the GHC guide and Swift generics book for the comparisons.*

**rustc**
- rustc dev guide: [trait resolution (old solver)](https://rustc-dev-guide.rust-lang.org/traits/resolution.html), [lowering to logic](https://rustc-dev-guide.rust-lang.org/traits/lowering-to-logic.html), [the new solver](https://rustc-dev-guide.rust-lang.org/solve/trait-solving.html), [canonicalization](https://rustc-dev-guide.rust-lang.org/solve/canonicalization.html), [coinduction](https://rustc-dev-guide.rust-lang.org/solve/coinduction.html), [caching](https://rustc-dev-guide.rust-lang.org/solve/caching.html), [significant changes](https://rustc-dev-guide.rust-lang.org/solve/significant-changes.html).
- Source: [`rustc_type_ir/src/search_graph/mod.rs`](https://github.com/rust-lang/rust/blob/main/compiler/rustc_type_ir/src/search_graph/mod.rs), [`rustc_next_trait_solver/src/solve/search_graph.rs`](https://github.com/rust-lang/rust/blob/main/compiler/rustc_next_trait_solver/src/solve/search_graph.rs), [`eval_ctxt/mod.rs`](https://github.com/rust-lang/rust/blob/main/compiler/rustc_next_trait_solver/src/solve/eval_ctxt/mod.rs), [`rustc_session/src/config.rs`](https://github.com/rust-lang/rust/blob/main/compiler/rustc_session/src/config.rs), [RELEASES.md](https://github.com/rust-lang/rust/blob/main/RELEASES.md).
- [Enabling the next-generation trait solver on nightly](https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/) (lcnr, Rust Blog, Aug 21, 2026); [stabilization PR #164209](https://github.com/rust-lang/rust/pull/164209); [project goal](https://goals.rust-lang.org/2026/next-solver.html).
- [Rust's next-generation trait solver](https://lwn.net/Articles/1063124/) (Daroc Alden, LWN, March 30, 2026): the clearest outside explanation of provisional caching and Chalk's history.
- [Rustc's next trait solver is due in Rust 1.102.0](https://glonce.com/rustc-s-next-trait-solver-is-due-in/) (Glonce, Nov 29, 2026, write-up of a EuroRust 2026 talk).
- [Issue #25860](https://github.com/rust-lang/rust/issues/25860): the implied-bounds unsoundness.

**Type classes and other languages**
- Wadler and Blott, [How to make ad-hoc polymorphism less ad hoc](https://www.cs.tufts.edu/~nr/cs257/archive/phil-wadler/class.pdf) (POPL 1989).
- Lämmel and Peyton Jones, [Scrap your boilerplate with class](https://www.microsoft.com/en-us/research/?p=252845) (ICFP 2005): recursive dictionaries.
- Selsam, Ullrich and de Moura, [Tabled Typeclass Resolution](https://arxiv.org/abs/2001.04301) (2020): tabling for diamonds and cycles in Lean 4.
- GHC user's guide, [instance declarations and resolution](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/instances.html).
- Swift generics book, [conformances chapter](https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/conformances.tex); Pestov, [The Requirement Machine](https://forums.swift.org/t/the-requirement-machine-a-new-generics-implementation-based-on-term-rewriting/55601) (Swift Forums, Feb 2022).

**Demos.** The compiler output in this note was produced on rustc 1.97.0 (2026-07-07) with and without `-Znext-solver=globally` (via `RUSTC_BOOTSTRAP=1`).

---

## ***Related Notes***

---

*Where trait solving's answers are consumed, and the neighbouring problems that share its machinery.*

- [[Simulation Proofs for Compiler Correctness]]: coinduction again, used there to match two programs that run forever.
- [[Superposition and Saturation Theorem Proving]]: critical pairs and completion worked through on a small example, the algorithm behind Swift's Requirement Machine.
- [[Type Systems and Inference]]: inference in general, and the new solver's timeline and performance numbers.
- [[Bidirectional Type Checking]]: rustc's expectations, and how pending `Fn` obligations give closures their parameter types.
- [[Naming Opaque Types]]: TAIT and ATPIT, the main features unblocked by the new solver's opaque-type handling.
- [[Opaque Result Types and Type Erasure]]: return-position `impl Trait` and why recursive calls changed behavior.
- [[Async Functions Through Trait Objects]]: RTN and `Send` bounds on async methods in `dyn Trait`.
- [[Auto Trait Leakage]]: how auto-trait goals see through opaque types.
- [[Type Classes and Dictionary Passing]]: what a resolved instance becomes at run time in Haskell, and coherence and orphan rules in depth.
- [[Monomorphization]]: what the chosen impls turn into, and why each instance repeats trait solving.
- [[Virtual and Interface Dispatch]]: vtables built from impls for `dyn Trait`.
- [[Swift Witness Tables and Resilience]]: what a Swift conformance looks like at run time.
- [[Runtime Type Metadata and Reflection]]: dynamic conformance lookup for casts.
- [[Flow-Sensitive Borrow Checking]]: consumes the region constraints trait solving returns.
- [[Incremental Computation]]: why cached solver results must be unobservable across runs.
- [[Language Servers and IDE Tooling]]: rust-analyzer's move from Chalk to the same solver.
- [[Mechanized Language Specifications]]: a-mir-formality's model of trait proving.
- [[Dataflow Analysis]]: the same fixpoint iteration, over facts about programs instead of proofs.
- [[Interning and Hash-Consing]]: canonical forms so equal things can be found in a cache.
- [[Datalog-Based Program Analysis]]: logic programming with guaranteed termination, used for analyses.
- [[ML Module Systems and Abstract Types]]: explicit implementations instead of resolved ones.
- [[Dependent and Refinement Types]]: when type-level computation becomes full proof search.
- [[Type Error Localization]]: choosing which failed constraint or obligation to report.
