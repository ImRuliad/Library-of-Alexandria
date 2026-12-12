---
tags:
  - compilers
  - foundations
  - type-systems
  - opaque-types
  - existential-types
  - rust
  - swift
  - cpp
  - trait-solving
status: complete
sources:
  - https://homepages.inf.ed.ac.uk/gdp/publications/Abstract_existential.pdf
  - https://ocaml.org/manual/moduleexamples.html
  - https://github.com/rust-lang/rfcs/blob/master/text/2071-impl-trait-existential-types.md
  - https://rust-lang.github.io/rfcs/2515-type_alias_impl_trait.html
  - https://rust-lang.github.io/impl-trait-initiative/explainer/tait.html
  - https://doc.rust-lang.org/unstable-book/language-features/type-alias-impl-trait.html
  - https://doc.rust-lang.org/unstable-book/language-features/impl-trait-in-assoc-type.html
  - https://doc.rust-lang.org/nightly/core/prelude/v1/attr.define_opaque.html
  - https://doc.rust-lang.org/nightly/error_codes/E0792.html
  - https://rustc-dev-guide.rust-lang.org/opaque-types-type-alias-impl-trait.html
  - https://rustc-dev-guide.rust-lang.org/opaque-types-impl-trait-inference.html
  - https://rustc-dev-guide.rust-lang.org/solve/opaque-types.html
  - https://hackmd.io/CDj92gZdTzilDWORdKhLQA
  - https://hackmd.io/i-xpzf-LR7q75pSRTDVSaA
  - https://github.com/rust-lang/rust/pull/138954
  - https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/
  - https://github.com/rust-lang/rust/pull/164209
  - https://glonce.com/rustc-s-next-trait-solver-is-due-in/
  - https://goals.rust-lang.org/2026/rtn.html
  - https://goals.rust-lang.org/2024h2/ATPIT.html
  - https://github.com/rust-lang/rust/blob/main/compiler/rustc_feature/src/unstable.rs
  - https://github.com/rust-lang/rust/blob/main/compiler/rustc_session/src/config.rs
  - https://github.com/rust-lang/rust/blob/main/RELEASES.md
  - https://github.com/swiftlang/swift-evolution/blob/main/proposals/0244-opaque-result-types.md
  - https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/opaque-result-types.tex
  - https://forums.swift.org/t/future-work-on-opaque-result-types/50999
  - https://forums.swift.org/t/structural-opaque-result-types/50998
created: 2026-12-11
updated: 2026-12-12
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#A Name, a Scope and One Hidden Type|A Name, a Scope and One Hidden Type]]
    - [[#Defining and Non-Defining Uses|Defining and Non-Defining Uses]]
    - [[#Why Defining Uses Must Be Fully Generic|Why Defining Uses Must Be Fully Generic]]
    - [[#Auto Traits Leak|Auto Traits Leak]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Rust Type Alias impl Trait|Rust Type Alias impl Trait]]
    - [[#Rust Associated Type impl Trait|Rust Associated Type impl Trait]]
    - [[#Inside the Defining Scope - an Ambiguity Demo|Inside the Defining Scope - an Ambiguity Demo]]
    - [[#How rustc Finds the Hidden Type|How rustc Finds the Hidden Type]]
    - [[#Why TAIT Waits on the Next-Generation Solver|Why TAIT Waits on the Next-Generation Solver]]
    - [[#Swift - Names Only Through Associated Types|Swift - Names Only Through Associated Types]]
    - [[#C++ and OCaml for Contrast|C++ and OCaml for Contrast]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*An opaque result type hides a concrete type behind a trait, but on its own it can't be written down anywhere else: not in a struct field, not as an associated type, not in a second function. Naming it means giving it an alias and deciding which code is allowed to fix what the alias stands for.*

- **The gap.** Return-position `impl Trait` (Rust) and `some P` (Swift) hide one fixed type chosen by the function ([[Opaque Result Types and Type Erasure]]). Neither gives that type a name, so a closure-typed iterator can't go in a struct field and a trait impl can't say "my `Future` is the type of this `async` block" without boxing.
- **Rust's answer: type alias `impl Trait` (TAIT) and associated type `impl Trait` (ATPIT).** `type Evens = impl Iterator<Item = u32>;` declares a named opaque type. Its hidden type is fixed by *defining uses*: on today's nightly, functions marked `#[define_opaque(Evens)]`; for ATPIT, the methods of the same impl. Every other use sees only the bounds.
- **Three rules make it sound.** All defining uses must agree on one hidden type; a defining use must use the alias's generic parameters fully generically (`Foo<U>`, not `Foo<u32>`, error E0792); and auto traits like `Send` leak through, so asking about them inside the defining scope, before the type is known, is ambiguous.
- **Why it's still unstable.** The old trait solver special-cased return-position `impl Trait` by reading the function's signature. TAIT, ATPIT and return type notation can be defined or named in many more places, and the trait-system team says reworking opaque types for that is "why the next-generation trait solver is necessary to stabilize TAIT and RTN" ([Rust Blog, Aug 2026](https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/)).
- **Swift has no source spelling.** `some` only *declares* an opaque type. Swift code can still name one indirectly through associated type inference (`Horses.Iterator`), and textual interface files use the internal `@_opaqueReturnTypeOf("mangled", index)`; named opaque result types were partly implemented in 2022, and I found no accepted proposal for them ([generics book](https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/opaque-result-types.tex)).
- **As of December 11, 2026:** `type_alias_impl_trait`, `impl_trait_in_assoc_type` and `return_type_notation` are still unstable on rustc `main`. `main` (the future 1.102) now runs the next-generation solver everywhere by default; the 1.101 beta still uses it only for coherence. The RTN/TAIT project goal still says stabilization "is intended to happen late this year".

---

## ***The Problem***

---

*Hiding a type is easy; hiding it while still letting other code store it, return it from a trait, or agree it's the same type is not. Each of those needs a name.*

Take an iterator over even numbers. The real type, `Filter<Range<u32>, {closure}>`, contains a closure, and closures have no name you can write. Return-position `impl Trait` works:

```rust
fn evens(n: u32) -> impl Iterator<Item = u32> { (0..n).filter(|x| x % 2 == 0) }
```

But the moment you need that type *somewhere else*, stable Rust stops you. rustc 1.97:

```text
error[E0562]: `impl Trait` is not allowed in field types
 --> field.rs:1:21
1 | struct Holder { it: impl Iterator<Item = u32> }
  |                     ^^^^^^^^^^^^^^^^^^^^^^^^^
  = note: `impl Trait` is only allowed in arguments and return types of functions and methods
```

The same wall shows up in traits. A Tower-style `Service` trait has an associated `Future` type. An implementation whose `call` is an `async` block can't write that block's type, so on stable it either boxes (`Pin<Box<dyn Future>>`, an allocation and a virtual call per request) or hand-writes a future state machine. RFC 2071 called this "a huge restriction" back in 2017: "it isn't possible to return an `impl Trait` type from a trait implementation" ([RFC 2071](https://github.com/rust-lang/rfcs/blob/master/text/2071-impl-trait-existential-types.md)).

The third need is sameness. Two functions in a library may return the same hidden type, and callers should be able to rely on that, for example to store results of both in one `Vec`. Two separate `-> impl Iterator` returns are two different opaque types even if their hidden types match.

| Need | Return-position `impl Trait` / `some P` | Named opaque type |
|---|---|---|
| Hide the type from callers | yes | yes |
| Store it in a struct field or static | no | yes |
| Use it as a trait's associated type | only implicitly (Rust RPITIT, Swift inference) | yes |
| Promise two APIs share one hidden type | no | yes |
| Avoid boxing and dynamic dispatch | yes | yes |

---

## ***Foundations***

---

*A named opaque type is an existential type with a name and a fenced-off region of code that may look inside. Everything else in this note is detail about who counts as "inside".*

### A Name, a Scope and One Hidden Type

*The theory is old: abstract types are existential types, and ML modules have named them since the 1980s. What's new in Rust and Swift is that the hidden type is inferred rather than written.*

Mitchell and Plotkin showed that an abstract data type is a value of existential type, $\exists t.\,\tau(t)$: a package of a hidden representation $t$ and operations typed against it ([Mitchell, Plotkin, TOPLAS 1988](https://homepages.inf.ed.ac.uk/gdp/publications/Abstract_existential.pdf)). In plain English: "there is some type $t$, and here is what you can do with it". [[ML Module Systems and Abstract Types|ML module systems]] make that package nameable. OCaml's manual restricts a queue module with a signature in which `type 'a queue` is "now an abstract type", so outside code sees the name but not the list underneath ([OCaml manual, ch. 2](https://ocaml.org/manual/moduleexamples.html)).

Rust's named opaque types have the same three parts, but the representation is never written by hand:

| Part | OCaml abstract type | Rust TAIT |
|---|---|---|
| Name and interface | `type 'a queue` in a signature | `type Evens = impl Iterator<Item = u32>;` |
| Region that sees the representation | the structure being sealed | the *defining scope*: items allowed to define it |
| Representation | written in the structure (`'a list`) | inferred from the defining uses |

RFC 2515 leaned into the inference reading on purpose. It replaced the placeholder `existential type` syntax with `impl Trait` in type aliases, arguing that `impl Trait` is better explained as "type inference" than as "existentially-quantified types", which are "a technical type theoretic concept that are not widely encountered outside type theory" ([RFC 2515](https://rust-lang.github.io/rfcs/2515-type_alias_impl_trait.html)).

### Defining and Non-Defining Uses

*Every mention of the alias is either a defining use, which may reveal and fix the hidden type, or a non-defining use, which may only rely on the bounds.*

The rustc dev guide states it directly: "A defining use reveals the underlying hidden type", while a non-defining use makes the opaque type *rigid*, an abstract type the solver can't look into ([dev guide: opaque types in the new solver](https://rustc-dev-guide.rust-lang.org/solve/opaque-types.html)).

- **Return-position `impl Trait`.** The defining scope is the one function body. Nothing to decide.
- **TAIT.** Originally "code within the enclosing module" ([impl trait initiative](https://rust-lang.github.io/impl-trait-initiative/explainer/tait.html)). Today's nightly requires each defining item to opt in with `#[define_opaque(Alias)]`, an attribute that provides "a list of type aliases and other opaque-type-containing type definitions to an item with a body" ([core docs](https://doc.rust-lang.org/nightly/core/prelude/v1/attr.define_opaque.html)). Only the crate that declares the alias may define it.
- **ATPIT.** "Any other associated item on the same trait `impl` or a child of these associated items" may define it, with no attribute, because the opaque type already appears in the method's signature as `Self::Assoc` ([dev guide: TAIT](https://rustc-dev-guide.rust-lang.org/opaque-types-type-alias-impl-trait.html)).

Whatever the scope, the defining uses together must produce one type: "Any other 'defining use site' needs to produce the exact same type" (same source).

### Why Defining Uses Must Be Fully Generic

*A generic alias's hidden type is a function of its parameters. A defining use at one specific argument only tells you that function's value at one point, which isn't enough to know it everywhere.*

Write the alias as $\mathrm{Foo}\langle T\rangle = \mathrm{hidden}(T)$. A defining use `fn foo<U>() -> Foo<U> { Vec::<U>::new() }` tells the compiler $\mathrm{hidden}(U) = \mathrm{Vec}\langle U\rangle$ for an arbitrary $U$, so it knows $\mathrm{hidden}$ for every argument. A use `fn foo() -> Foo<u32> { 5u32 }` only says $\mathrm{hidden}(\mathrm{u32}) = \mathrm{u32}$. What is `Foo<String>`? Nothing says. E0792 gives the unsound case this would allow: with `type Foo<T> = impl Default` defined only at `u32`, a caller could write `Foo::<&'static mut String>::default()` ([E0792](https://doc.rust-lang.org/nightly/error_codes/E0792.html)). rustc 1.97 nightly features:

```text
error[E0792]: expected generic type parameter, found `u32`
2 | type Foo<T> = impl std::fmt::Debug;
  |          - this generic parameter must be used with a generic type parameter
4 | fn foo() -> Foo<u32> { 5u32 }
  |             ^^^^^^^^
```

Lifetimes get a weaker version of the same rule. T-types' Mini-TAIT proposal fixed "once modulo regions": several defining uses in one item that differ only in lifetimes must be provably equal, because trait solving has to be lifetime-agnostic ([Mini-TAIT, Nov 2023](https://hackmd.io/CDj92gZdTzilDWORdKhLQA)).

### Auto Traits Leak

*Rust lets `Send` and `Sync` see through opaque types, so callers don't have to promise them in every signature. The price is that the compiler sometimes has to know the hidden type before it's been decided.*

Return-position `impl Future` is `Send` if the hidden future is, without writing `+ Send`. TAIT and ATPIT keep this. Outside the defining scope the compiler reveals the hidden type "only to prove that specific bound" ([dev guide: inference](https://rustc-dev-guide.rust-lang.org/opaque-types-impl-trait-inference.html)). Inside the defining scope, the hidden type may still be undecided, so the question has no answer yet; see the demo under How It Works. [[Auto Trait Leakage]] covers the rule outside TAIT: its history, the semver hazard and how rustc implements the peek. This was one of the motivations for restricting which items count as defining: the TAIT defining-scope design note lists cycle errors "when a function in the defining scope doesn't constrain the hidden type but inspects its auto traits" ([defining scope design](https://hackmd.io/i-xpzf-LR7q75pSRTDVSaA)).

---

## ***How We Got Here***

---

*Rust shipped the unnamed form in 2018 and has spent the years since deciding how the named form should pick its defining uses. Swift shipped the unnamed form in 2019 and left naming for later.*

```mermaid
timeline
    title Naming opaque types
    1988 : Mitchell and Plotkin, abstract types have existential type
    2016 : RFC 1522 conservative impl Trait (stable in Rust 1.26, 2018)
    2017 : RFC 2071 existential type, named and in associated types
    2018 : RFC 2515 replaces it with type Alias = impl Trait
    2019 : Swift SE-0244 opaque result types, opaque typealias left as future work
    2021 : Swift named opaque result types prototyped
    2022 : Swift SE-0328 structural opaque types
    2023 : RPITIT stable in Rust 1.75, ATPIT split from TAIT, Mini-TAIT signature restriction
    2025 : define_opaque attribute makes TAIT defining uses explicit
    2026 : Next-gen solver on nightly (Aug), stabilization FCP (Oct), default on main (Dec)
```

- **2017, RFC 2071.** Proposed `existential type Adder: Fn(usize) -> usize;`, associated `existential type`s in impls, and `impl Trait` in `let`, `const` and `static` ([RFC 2071](https://github.com/rust-lang/rfcs/blob/master/text/2071-impl-trait-existential-types.md)). Its tracking issues, #63063 and #63065, are still the ones the feature gates point to today.
- **2018, RFC 2515.** Kept the semantics, replaced the syntax with `type Foo = impl Bar;`, and stated that "using `Baz` in multiple locations constrains all occurrences of the inferred type to be the same" ([RFC 2515](https://rust-lang.github.io/rfcs/2515-type_alias_impl_trait.html)).
- **2019, Swift SE-0244.** Shipped `some P` returns and sketched "opaque typealiases" as an alternative it did not adopt, noting that a named alias would need "some way that would have to be designed" to reveal the underlying type to the implementation ([SE-0244](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0244-opaque-result-types.md)).
- **2021 to 2022, Swift prototypes.** Benjamin Driscoll's pitches covered structural opaque types (`(some P)?`, shipped as SE-0328) and named ones like `func f() -> <T where T: Sequence> T`. Douglas Gregor reported in January 2022 that named opaque result types worked "so long as they don't add any additional requirements", with design questions open ([Swift Forums](https://forums.swift.org/t/future-work-on-opaque-result-types/50999)).
- **2023, splitting and narrowing.** ATPIT moved to its own feature gate (`impl_trait_in_assoc_type`, PR #110237) ([Unstable Book](https://doc.rust-lang.org/unstable-book/language-features/type-alias-impl-trait.html)). T-types' Mini-TAIT proposal committed to a "signature restriction": an item could define the alias only if the alias appeared in its signature, which "eliminates spurious cycle errors" and leaves "room for the new trait solver" ([Mini-TAIT](https://hackmd.io/CDj92gZdTzilDWORdKhLQA)).
- **2024 to 2025, explicit defining uses.** A design note argued the signature heuristic makes functions defining "when you don't want them to" and that explicit annotation "always matches user intent, by definition" ([defining scope design](https://hackmd.io/i-xpzf-LR7q75pSRTDVSaA)). By March 2025 rustc had the `#[define_opaque]` attribute (follow-up PRs such as [#138954](https://github.com/rust-lang/rust/pull/138954), March 26, 2025, track it in incremental hashing). I didn't pin down the PR that introduced it.
- **2026, the solver.** See Where It Is Now.

---

## ***How It Works***

---

*The examples below were compiled on December 11, 2026 with rustc 1.97.0 using `RUSTC_BOOTSTRAP=1` to unlock nightly features, and g++ 13.3. Nightly behaviour may have moved since 1.97; the error codes and rules are the ones documented on today's nightly.*

### Rust Type Alias impl Trait

*Declare the alias, mark the functions that define it, then use it anywhere as an ordinary type.*

```rust
#![feature(type_alias_impl_trait)]
pub type Evens = impl Iterator<Item = u32>;

#[define_opaque(Evens)]
pub fn evens(n: u32) -> Evens { (0..n).filter(|x| x % 2 == 0) }

pub struct Holder { pub it: Evens }   // now allowed: the closure-typed iterator in a field

fn main() {
    let h = Holder { it: evens(10) };
    println!("{}", std::any::type_name::<Evens>());
    println!("size = {}", std::mem::size_of::<Holder>());
    println!("sum = {}", h.it.sum::<u32>());
}
```

```text
core::iter::adapters::filter::Filter<core::ops::range::Range<u32>, tait::evens::{{closure}}>
size = 8
sum = 20
```

The field is stored inline (8 bytes: the range's two `u32`s; the closure captures nothing), with no box or vtable. As with return-position `impl Trait`, the type checker treats `Evens` opaquely and code generation sees the real type ([[Monomorphization]]).

Three ways to get it wrong, each with its own error on rustc 1.97:

| Mistake | Error |
|---|---|
| No item defines the alias (drop `#[define_opaque]`) | `unconstrained opaque type ... must be used in combination with a concrete type within the same crate`, plus `expected opaque type, found Filter<...>` at the return |
| Two defining uses disagree (`1u32` and `2i64`) | `concrete type differs from previous defining opaque type use: expected u32, got i64` |
| Defining use at a concrete argument (`Foo<u32>`) | E0792 `expected generic type parameter, found u32` |

Using the alias as a *parameter* type is not argument-position `impl Trait`. `fn take_alias(x: Alias)` accepts only the one hidden type; passing a user's own type that implements the trait is an error, while `fn take_impl(x: impl Trait)` accepts it ([Unstable Book](https://doc.rust-lang.org/unstable-book/language-features/type-alias-impl-trait.html)).

### Rust Associated Type impl Trait

*ATPIT is TAIT where the alias lives in an impl block. It is the clean answer to "name the future my `async` method returns".*

```rust
#![feature(impl_trait_in_assoc_type)]
use std::future::Future;

pub trait Service {
    type Response;
    type Future: Future<Output = Self::Response>;
    fn call(&self, req: u32) -> Self::Future;
}

pub struct Doubler;
impl Service for Doubler {
    type Response = u32;
    type Future = impl Future<Output = u32>;   // the async block's type, named
    fn call(&self, req: u32) -> Self::Future { async move { req * 2 } }
}

fn assert_send<T: Send>(_: &T) {}
fn main() {
    let f = Doubler.call(21);
    assert_send(&f);   // Send leaks through from the hidden async block
    println!("{}", std::any::type_name::<<Doubler as Service>::Future>());
    println!("size = {}", std::mem::size_of_val(&f));
}
```

```text
<atpit::Doubler as atpit::Service>::call::{{closure}}
size = 8
```

The hidden type is the compiler's state machine for the `async` block (printed as `call::{{closure}}`), 8 bytes here, no allocation (see [[Async Await and Stackless Coroutines]] for how that state machine is built). The 2024 project goal put the motivation plainly: ATPIT "allows impls to provide more complex types as the value of an associated type, particularly anonymous types like closures and futures" ([ATPIT goal](https://goals.rust-lang.org/2024h2/ATPIT.html)). Stable Rust covers the common case differently: since 1.75 `async fn` and `-> impl Trait` in traits desugar to anonymous associated types ([[Opaque Result Types and Type Erasure]]). What stable can't do is let a *caller* name or bound those, which is what return type notation is for ([[Async Functions Through Trait Objects]]).

### Inside the Defining Scope - an Ambiguity Demo

*Asking whether an opaque type is `Send` works outside its defining scope and fails inside one that doesn't fix it, because inside, the type is a question still being answered.*

```rust
#![feature(type_alias_impl_trait)]
use std::future::Future;
pub type Fut = impl Future<Output = ()>;

#[define_opaque(Fut)]
pub fn make() -> Fut { async {} }

#[define_opaque(Fut)]                          // remove this line and it compiles
pub fn check() { fn is_send<T: Send>() {} is_send::<Fut>(); }
```

| Compiler mode | Result for `check` with `#[define_opaque(Fut)]` |
|---|---|
| old solver (rustc 1.97) | `error[E0283]: type annotations needed: cannot satisfy Fut: Send` |
| `-Znext-solver` (rustc 1.97) | `error[E0282]: type annotations needed` |
| attribute removed (non-defining use) | compiles: `Fut` is rigid, and its `Send` is read from `make`'s hidden type |

Inside `check`, `Fut` may be defined by `check` itself, so the solver treats it like an inference variable that nothing constrains, and `Fut: Send` is ambiguous. Outside, it's rigid, and auto-trait leakage asks `make`'s finished hidden type. Making defining scopes explicit turns this from a surprise into a choice: don't list an alias in `#[define_opaque]` unless the item really defines it.

### How rustc Finds the Hidden Type

*Each defining body is type-checked with the opaque type treated as something to solve for; the borrow checker then fixes lifetimes, and the per-body answers must agree.*

**Old implementation.** While checking a defining body, rustc replaces the opaque type with an inference variable (`replace_opaque_types_with_inference_vars`), so "all return sites share the same inference variable". When a site registers a hidden type, `handle_opaque_type` either records it or, if one exists, equates the new and old hidden types, and adds the opaque's bounds as obligations. The `type_of` query for the opaque then walks the defining scope, borrow-checks each defining item and compares results. The borrow checker "is also the source of truth when it comes to hidden types", because only it knows which lifetimes in the hidden type correspond to the alias's lifetime parameters ([dev guide: inference](https://rustc-dev-guide.rust-lang.org/opaque-types-impl-trait-inference.html)).

**Next-generation solver.** Opaque types become aliases like associated types, handled by the same `normalizes-to` machinery "whenever possible" ([dev guide: new solver](https://rustc-dev-guide.rust-lang.org/solve/opaque-types.html)):

```mermaid
flowchart TD
    Q["Normalize Alias(args) to some type X"] --> S{"In Alias's defining scope?"}
    S -- no --> R["NoSolution: the alias is rigid, use its bounds"]
    S -- yes --> P{"Are args all placeholders, i.e. fully generic?"}
    P -- ambiguous --> A["Ambiguous"]
    P -- no --> R2["NoSolution"]
    P -- yes --> L{"Opaque type storage already has an entry with equal args?"}
    L -- yes --> U["Unify stored hidden type with X"]
    L -- no --> I["Insert X as the hidden type"]
    U --> B["Check the alias's item bounds hold for X"]
    I --> B
```

Read top to bottom: outside the defining scope the alias never unfolds; inside, it unfolds only at fully generic arguments (the E0792 rule falls out of the placeholder check), and the first use records the hidden type that later uses must match. Regions are ignored in the placeholder check and handled at the end of borrow checking. Because "opaque types in their defining-scope can be defined anywhere, whether when simply relating types or in the trait solver", the result no longer depends on the order in which the checker meets uses, which the old design struggled with.

### Why TAIT Waits on the Next-Generation Solver

*Return-position `impl Trait` could be special-cased by reading one function's signature. Named opaques can appear anywhere a type can, so their handling had to move into the trait solver proper.*

- **The old shortcut.** For RPIT, rustc "special-cased `impl Trait` from the method signature when type checking the method body", so the rework "mostly does not matter for RPIT"; the August 2026 post says the only observable change is with recursive calls ([Rust Blog](https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/)).
- **What TAIT adds.** A TAIT can be defined through a struct field, a `let`, a nested projection, or a trait obligation the solver meets halfway through. Mini-TAIT's temporary rule "cannot normalize to opaque" (rejecting projections that normalize to an opaque type) shows the kind of case the old solver couldn't handle ([Mini-TAIT](https://hackmd.io/CDj92gZdTzilDWORdKhLQA)).
- **RTN hits the same issues.** An RTN stabilization PR was closed because RTN can name opaque types in arbitrary positions; lcnr noted this means "we get nearly all implementation issues preventing TAIT" ([RTN goal](https://goals.rust-lang.org/2026/rtn.html)). That is why the 2026 goal stabilizes TAIT and RTN together; see [[Trait Solving]] for the solver itself.
- **The plan stated by the solver team.** The October 2026 stabilization PR: "The most immediate impact will likely be the stabilization of TAIT/RTN, which was blocked on our rework of opaque types" ([#164209](https://github.com/rust-lang/rust/pull/164209)).

### Swift - Names Only Through Associated Types

*Swift has no syntax that refers to an existing opaque type. You can only reach one by asking a conforming type for its associated type.*

The Swift generics book states the gap: "the Swift language does not have a syntax for referencing an opaque archetype; the `some` keyword *declares* an opaque archetype" ([Compiling Swift Generics, ch. 13](https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/opaque-result-types.tex), read from `main` on December 11, 2026). But associated type inference gives a side door:

```swift
struct Horses: Sequence {
  func makeIterator() -> some IteratorProtocol {
    return ["Noby", "Neo"].makeIterator()
  }
}
func ride(_: Horses.Element) { ... }   // names the opaque iterator's Element
```

Inference deduces that `Horses.Iterator` is the opaque type `makeIterator()` returns and synthesizes type aliases `Iterator` and `Element`, which "allow us to refer to these opaque archetypes by name" (same source). This is Swift's equivalent of ATPIT, except the name comes for free and the defining use is whichever method the conformance inference picks.

Module interface files need to print those synthesized aliases, and there is no source syntax to print, so the compiler uses an internal attribute only allowed in interface files:

```swift
public typealias Iterator =
  @_opaqueReturnTypeOf("$s5horse6HorsesV12makeIteratorQryF", 0) __
```

The mangled name identifies the declaring function and `0` the opaque parameter; `__` is a dummy. The book adds that the printer "actually used an emoji prior to Swift 5.5". Because Swift resolves opaque types at run time across resilient library boundaries ([[Swift Witness Tables and Resilience]]), the name is only for the type checker; the underlying type still comes from the callee's opaque type descriptor.

### C++ and OCaml for Contrast

*C++ can always name a deduced return type, because deduction there never hides anything. OCaml names abstract types first and writes the representation by hand.*

```cpp
auto evens(unsigned n) {
    return std::views::iota(0u, n) | std::views::filter([](unsigned x) { return x % 2 == 0; });
}
using Evens = decltype(evens(0));   // name the deduced type
struct Holder { Evens it; };        // store it in a field
// g++ 13.3 -std=c++20 -O2: sum=20 size=16
```

`decltype` gives the *real* type: callers may depend on every detail of it, and changing the implementation can break them. That is the trade Rust and Swift opaque types refuse to make. OCaml goes the other way: the signature names `type 'a queue` and hides it, but the implementer writes the representation explicitly ([OCaml manual](https://ocaml.org/manual/moduleexamples.html)), which is impossible when the representation is a closure or compiler-generated state machine.

| | Name the type | Hide the type | Hidden type can be unnameable (closure, async block) |
|---|---|---|---|
| C++ `decltype(f())` | yes | no | yes |
| OCaml abstract type | yes | yes | no |
| Rust RPIT, Swift `some` | no | yes | yes |
| Rust TAIT / ATPIT | yes | yes | yes |
| Swift associated-type inference | indirectly | yes | yes |

---

## ***Where It Is Now***

---

*As of December 11, 2026, the Rust pieces are implemented on nightly and waiting on the trait solver's stabilization, which is merged on `main` but not yet in a stable release. I didn't find a current Swift proposal for naming them.*

**Rust (checked against rustc source on December 11, 2026)**

- **Still unstable on `main`:** `type_alias_impl_trait` (#63063), `impl_trait_in_assoc_type` (#63063), `impl_trait_in_bindings` (#63065) and `return_type_notation` (#109417), per [`unstable.rs`](https://github.com/rust-lang/rust/blob/main/compiler/rustc_feature/src/unstable.rs). Current stable is 1.100.1 (November 27, 2026) ([RELEASES.md](https://github.com/rust-lang/rust/blob/main/RELEASES.md)).
- **Next-generation solver.** Enabled by default on nightly on August 21, 2026 ([Rust Blog](https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/)). lcnr's stabilization PR entered final comment period on October 14, 2026, targeting 1.101 ([#164209](https://github.com/rust-lang/rust/pull/164209)). In the source today, `main` (version 1.102.0) defaults `NextSolverConfig` to `Globally`, while the `beta` branch (1.101.0) still defaults to `Coherence` unless the build sets `CFG_DEFAULT_NEXT_SOLVER_GLOBALLY`, the switch that turned it on for nightly ([config.rs](https://github.com/rust-lang/rust/blob/main/compiler/rustc_session/src/config.rs)). That matches a November 29 report that the solver "will finally land in Rust 1.102.0" ([Glonce](https://glonce.com/rustc-s-next-trait-solver-is-due-in/)). I could not find an official post explaining the move from 1.101 to 1.102.
- **TAIT and RTN.** The 2026 goal "Prepare TAIT + RTN for stabilization" (owners Niko Matsakis and TC) still says stabilization "is intended to happen late this year", with TC researching "what lang work TAIT requires" ([RTN goal](https://goals.rust-lang.org/2026/rtn.html)). I found no stabilization PR or FCP for TAIT as of today; with the solver not stable until 1.102, stable TAIT in 2026 is not possible.
- **Open bits from the docs.** The new-solver guide still lists FIXMEs: higher-ranked opaque types are unsupported ("trying to define them right now should always error"), and method calls on an unconstrained opaque inside its defining scope currently succeed where they "arguably" should be ambiguous ([dev guide](https://rustc-dev-guide.rust-lang.org/solve/opaque-types.html)).

**Swift (December 2026)**

- Still no source syntax for referring to an existing opaque type; interface files still use `@_opaqueReturnTypeOf` ([generics book, `main`](https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/opaque-result-types.tex)). Swift 6.4's opaque-type change was SE-0521's `some P?` parsing ([[Opaque Result Types and Type Erasure]]), not naming.

---

## ***Trade-offs & Open Problems***

---

*The design questions are all about the defining scope: how big it is, whether it's written or guessed, and what the compiler may assume about the alias inside it.*

| Choice | Benefit | Cost |
|---|---|---|
| Implicit scope (whole module) | no annotations | functions become defining by accident; cycle errors; "a constraining use and a type mismatch error are indistinguishable" |
| Signature restriction (Mini-TAIT) | no spurious cycles; easier for incremental compilation and rust-analyzer | forces module reshuffles and helper functions |
| Explicit `#[define_opaque]` | matches intent; local to read | annotation noise; one more thing to stabilize |
| ATPIT's impl scope | natural, no attribute | only for associated types |
| Swift's inference-only names | no new syntax | can't name an opaque type that isn't an associated type witness |

Quotes in the first rows are from the [defining scope design note](https://hackmd.io/i-xpzf-LR7q75pSRTDVSaA) and [Mini-TAIT](https://hackmd.io/CDj92gZdTzilDWORdKhLQA).

**Open problems**

- **Auto-trait leakage is a semver hazard ([[Auto Trait Leakage]]).** A named opaque future that is `Send` today stops being `Send` if the implementation adds an `Rc`, and every downstream `Send` bound breaks without the signature changing. Return type notation gives callers a way to *require* it, but the leak itself stays.
- **Lifetimes.** Defining uses that differ only in lifetimes must be provably equal ("once modulo regions"), and the borrow checker, not type checking, decides the hidden type's regions. Errors here are among the hardest Rust diagnostics to read.
- **Higher-ranked opaques** (an opaque type under `for<'a>`) are not supported by the new solver yet.
- **Tooling.** rust-analyzer needs the same defining-scope rules; Mini-TAIT gave easier tooling as a reason for the signature restriction.
- **Swift.** Named opaque result types (`-> <T where T: Sequence> T`) raise the same scoping questions Rust spent years on, plus ABI: a name would have to be stable across resilient library versions.
- **Is a name enough?** Even with TAIT, a caller who needs a property the alias doesn't promise must go back to the library author; [[Unsized Return Values and In-Place Initialization]] and [[Async Functions Through Trait Objects]] cover the cases where the type's size, not its name, is the obstacle.

---

## ***Resources***

---

*Theory, then Rust design history and compiler docs, then current status, then Swift.*

**Theory**

- Mitchell, Plotkin, "Abstract Types Have Existential Type", TOPLAS 1988 ([PDF](https://homepages.inf.ed.ac.uk/gdp/publications/Abstract_existential.pdf)).
- [OCaml manual, ch. 2, the module system](https://ocaml.org/manual/moduleexamples.html): abstract types via signatures.

**Rust design**

- [RFC 2071](https://github.com/rust-lang/rfcs/blob/master/text/2071-impl-trait-existential-types.md) (2017) and [RFC 2515](https://rust-lang.github.io/rfcs/2515-type_alias_impl_trait.html) (2018).
- [impl trait initiative: TAIT explainer](https://rust-lang.github.io/impl-trait-initiative/explainer/tait.html).
- [Mini-TAIT proposal from T-types (Nov 2023)](https://hackmd.io/CDj92gZdTzilDWORdKhLQA); [TAIT defining scope design note](https://hackmd.io/i-xpzf-LR7q75pSRTDVSaA).

**Rust reference and compiler docs**

- Unstable Book: [type_alias_impl_trait](https://doc.rust-lang.org/unstable-book/language-features/type-alias-impl-trait.html), [impl_trait_in_assoc_type](https://doc.rust-lang.org/unstable-book/language-features/impl-trait-in-assoc-type.html); [`#[define_opaque]`](https://doc.rust-lang.org/nightly/core/prelude/v1/attr.define_opaque.html); [E0792](https://doc.rust-lang.org/nightly/error_codes/E0792.html).
- rustc dev guide: [opaque types (TAIT)](https://rustc-dev-guide.rust-lang.org/opaque-types-type-alias-impl-trait.html), [impl Trait inference](https://rustc-dev-guide.rust-lang.org/opaque-types-impl-trait-inference.html), [opaque types in the new solver](https://rustc-dev-guide.rust-lang.org/solve/opaque-types.html).

**Rust status (2026)**

- [Enabling the next-generation trait solver on nightly (Aug 21, 2026)](https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/); [stabilization PR #164209](https://github.com/rust-lang/rust/pull/164209); [Glonce, Nov 29, 2026](https://glonce.com/rustc-s-next-trait-solver-is-due-in/).
- Project goals: [TAIT + RTN (2026)](https://goals.rust-lang.org/2026/rtn.html), [ATPIT (2024h2)](https://goals.rust-lang.org/2024h2/ATPIT.html).
- Source read December 11, 2026: [`unstable.rs`](https://github.com/rust-lang/rust/blob/main/compiler/rustc_feature/src/unstable.rs), [`config.rs`](https://github.com/rust-lang/rust/blob/main/compiler/rustc_session/src/config.rs), [RELEASES.md](https://github.com/rust-lang/rust/blob/main/RELEASES.md).

**Swift**

- [SE-0244](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0244-opaque-result-types.md), section "Opaque type aliases".
- Pestov, *Compiling Swift Generics*, ch. 13 ([opaque-result-types.tex](https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/opaque-result-types.tex)).
- [Future work on opaque result types (2021, 2022 update)](https://forums.swift.org/t/future-work-on-opaque-result-types/50999); [Structural opaque result types pitch (2021)](https://forums.swift.org/t/structural-opaque-result-types/50998).

**Measurements and error output in this note** come from rustc 1.97.0 (stable, nightly features unlocked with `RUSTC_BOOTSTRAP=1`) and g++ 13.3, run December 11, 2026.

---

## ***Related Notes***

---

*Where the unnamed form, the solver and the runtime side of opaque types are covered.*

- [[Opaque Result Types and Type Erasure]]: the unnamed `some P` / `impl Trait` this note builds on, and how it compares to `any` / `dyn`.
- [[Trait Solving]]: the next-generation trait solver that TAIT, ATPIT and RTN wait on.
- [[Async Functions Through Trait Objects]]: return type notation and `async fn` in `dyn Trait`, blocked on the same opaque-type work.
- [[Type Systems and Inference]]: inference in general, and the Rust next-generation solver's timeline.
- [[Swift Witness Tables and Resilience]]: how Swift's opaque types stay hidden at run time across library versions.
- [[Monomorphization]]: why a named opaque type costs nothing at run time in Rust.
- [[Closure Conversion and Defunctionalization]]: where the unnameable closure types come from.
- [[Async Await and Stackless Coroutines]]: the compiler-generated future types ATPIT names.
- [[Unsized Return Values and In-Place Initialization]]: returning values whose size, not just name, only the callee knows.
- [[Existential Specialization]]: removing the boxes you'd otherwise use instead of a named opaque type.
- [[Auto Trait Leakage]]: why `Send` sees through opaque types, the query cycles it causes, and how Swift and OxCaml avoid it.
- [[ML Module Systems and Abstract Types]]: the named existentials TAIT descends from, with representations written by hand and sealed by signatures.
