---
tags:
  - compilers
  - frontier
  - rust
  - borrow-checking
  - view-types
  - partial-borrows
  - lifetimes
  - place-based-lifetimes
  - self-referential
  - mutable-value-semantics
  - hylo
  - swift
status: complete
sources:
  - https://goals.rust-lang.org/2026/roadmap-borrow-checker-within.html
  - https://goals.rust-lang.org/2026/view-types-experiment.html
  - https://github.com/rust-lang/goals/issues/702
  - https://github.com/rust-lang/rust/pull/155939
  - https://smallcultfollowing.com/babysteps/blog/2021/11/05/view-types/
  - https://smallcultfollowing.com/babysteps/blog/2025/02/25/view-types-redux/
  - https://smallcultfollowing.com/babysteps/blog/2026/03/21/view-types-max-min/
  - https://smallcultfollowing.com/babysteps/blog/2026/03/22/max-min-view-types-followup/
  - https://smallcultfollowing.com/babysteps/blog/2024/03/04/borrow-checking-without-lifetimes/
  - https://smallcultfollowing.com/babysteps/blog/2024/06/02/the-borrow-checker-within/
  - https://smallcultfollowing.com/babysteps/blog/2026/02/27/dada-internal-references/
  - https://blog.yoshuawuyts.com/syntactic-musings-on-view-types
  - https://cfallin.org/blog/2024/06/12/rust-path-generics/
  - https://blog.rust-lang.org/2026/05/18/project-goals-2026-04/
  - https://lwn.net/SubscriberLink/1099606/0fe2b8d731fd167f/
  - https://arxiv.org/abs/1903.00982
  - https://research.google/pubs/mutable-value-semantics/
  - https://arxiv.org/abs/2106.12678
  - https://docs.hylo-lang.org/language-tour/functions-and-methods
  - https://docs.hylo-lang.org/language-tour/subscripts
  - https://forums.swift.org/t/pitch-3-compile-time-lifetime-dependency-annotations/84968
created: 2026-11-28
updated: 2026-11-28
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Places and Disjointness|Places and Disjointness]]
    - [[#The Signature Is the Wall|The Signature Is the Wall]]
    - [[#A Lifetime Is Secretly a Set of Places|A Lifetime Is Secretly a Set of Places]]
    - [[#Strong and Weak Updates|Strong and Weak Updates]]
    - [[#Second-Class References|Second-Class References]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Four Features and How They Depend on Each Other|The Four Features and How They Depend on Each Other]]
    - [[#View Types - Field Sets in Signatures|View Types - Field Sets in Signatures]]
    - [[#Privacy, Abstract Fields and Inference|Privacy, Abstract Fields and Inference]]
    - [[#Why a Contiguous Trait Is Needed|Why a Contiguous Trait Is Needed]]
    - [[#Place-Based Lifetimes|Place-Based Lifetimes]]
    - [[#Internal References|Internal References]]
    - [[#The Same Problem in Hylo, Swift and Path Generics|The Same Problem in Hylo, Swift and Path Generics]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Rust's borrow checker can see that `self.a` and `self.b` are separate inside one function, but a function signature hides which fields a call touches, so the whole struct counts as borrowed. View types put a field set into the signature, place-based lifetimes let a type say "borrowed from `self.text`" instead of "lives as long as `'a`", and internal references use that to let a struct point into itself. As of late 2026 only view types have an active rustc experiment.*

- **The gap.** Splitting one function into two can turn legal code into error E0499, because "when a reference to a struct is passed to a function, the whole object counts as used" ([view types goal](https://goals.rust-lang.org/2026/view-types-experiment.html)). The workaround is to pass each field separately.
- **View types.** A type like `Foo.{ b }` or `{b} Foo` means "a `Foo` where only `b` is accessible", so `fn increment_b(foo: &mut Foo.{ b })` borrows only `foo.b` at the call site ([goal](https://goals.rust-lang.org/2026/view-types-experiment.html)). It changes no compiled code: the callee still gets one pointer ([Matsakis, Mar 2026](https://smallcultfollowing.com/babysteps/blog/2026/03/21/view-types-max-min/)).
- **Place-based lifetimes.** Lifetimes that "name the place they borrow from", such as `'map` or `'self.text` ([roadmap](https://goals.rust-lang.org/2026/roadmap-borrow-checker-within.html)). They work because a lifetime is already, underneath, a set of loans on places (see [[Flow-Sensitive Borrow Checking]]).
- **Internal references.** `struct Message { text: String, body: &'self.text str }` borrows nothing from outside itself, so it can be `'static` and sent across threads ([The Borrow Checker Within](https://smallcultfollowing.com/babysteps/blog/2024/06/02/the-borrow-checker-within/)).
- **Other languages chose differently.** Hylo makes references second-class, so they cannot be stored at all ([Racordon et al.](https://research.google/pubs/mutable-value-semantics/)); Swift's `@lifetime(borrow self)` names the *parameter* a non-escapable value depends on ([Swift pitch #3](https://forums.swift.org/t/pitch-3-compile-time-lifetime-dependency-annotations/84968)).
- **As of 28 November 2026:** the `view_types` feature gate is in rustc and lowering to the type system was in progress in July; place-based lifetimes, internal references and full Polonius are all marked "Future" on the 2026 roadmap ([roadmap](https://goals.rust-lang.org/2026/roadmap-borrow-checker-within.html); [goals#702](https://github.com/rust-lang/goals/issues/702)).

## ***The Problem***
---
*The borrow checker reasons about one function at a time, and treats every call as a black box described only by its signature. Today's signatures can say "a mutable borrow of the whole struct", but not "a mutable borrow of these two fields", and not "a borrow of that particular field of mine".*

**Problem 1: refactoring breaks borrows.** This compiles, because inside one function the checker sees two disjoint places ([view types goal](https://goals.rust-lang.org/2026/view-types-experiment.html)):

```rust
let a = &mut foo.a;
let b = &mut foo.b;
*b += 1;
*a += 1;
```

Move the `b` logic into a helper and it stops compiling:

```rust
fn increment_b(foo: &mut Foo) { foo.b += 1; }

let a = &mut foo.a;
increment_b(&mut foo);   // error[E0499]: cannot borrow `foo` as mutable more than once
*a += 1;
```

The helper only touches `b`, but its signature says `&mut Foo`, and the caller has to believe the signature. The usual fix is `fn increment_b(b: &mut u32)` called as `increment_b(&mut foo.b)`. The goal lists the costs: friction when refactoring, one argument per field, no IDE support, and methods forced into associated or free functions ([goal](https://goals.rust-lang.org/2026/view-types-experiment.html)).

The commonest form is a method that iterates over one field and calls a `&mut self` helper that updates another:

```rust
fn process_pushed_messages(&mut self) {
    for message in self.messages.drain(..) {
        self.process_message(message);   // error: `*self` is already borrowed by `self.messages`
    }
}
fn process_message(&mut self, message: String) { /* only updates self.statistics */ }
```

(Pattern from [Matsakis, Mar 2026](https://smallcultfollowing.com/babysteps/blog/2026/03/21/view-types-max-min/); illustrative, error text paraphrased.)

**Problem 2: lifetime parameters say too little.** `fn get_default<'r, K, V>(map: &'r mut HashMap<K, V>, key: K) -> &'r mut V` introduces a name `'r` whose only job is to connect the input to the output. The reader has to trace `'r` to learn that the result is "borrowed from `map`" ([The Borrow Checker Within](https://smallcultfollowing.com/babysteps/blog/2024/06/02/the-borrow-checker-within/)).

**Problem 3: no self-references.** A parsed message wants to keep its `String` and slices into it in one value. Safe Rust cannot express that: the slices need a lifetime, and there is no lifetime for "my own field". The roadmap names the cost as index-based workarounds ([roadmap](https://goals.rust-lang.org/2026/roadmap-borrow-checker-within.html)); Chris Fallin describes re-deriving borrows from indices all through his compiler work on regalloc2 and index-based IRs ([path generics](https://cfallin.org/blog/2024/06/12/rust-path-generics/)).

## ***Foundations***
---
*Five ideas: what a place is and when two places conflict, why the signature is where precision is lost, why a lifetime can be written as a place, what a strong update is, and the alternative of not storing references at all.*

### Places and Disjointness

A **place** is a path to a memory location: a local, a field of a place, or a dereference of a place (`x`, `x.f`, `*x.f`), as defined in [[Flow-Sensitive Borrow Checking]]. Two places *overlap* when one is a prefix of the other. Writing $p \sqsubseteq q$ for "$p$ is a prefix of $q$":

$$\mathrm{overlap}(p, q) \iff p \sqsubseteq q \ \lor\ q \sqsubseteq p$$

*In words: `foo` overlaps `foo.b` (one contains the other), but `foo.a` and `foo.b` are disjoint because neither is a prefix of the other.* A mutable loan conflicts only with accesses to overlapping places, so two mutable loans on disjoint fields can be live at the same time. That is why the first snippet in [[#The Problem|The Problem]] compiles.

### The Signature Is the Wall

Rust's checker is *intraprocedural*: each function body is checked alone, and every call is checked against the callee's signature, never its body. That keeps checking modular (changing a body cannot break callers) and fast. The price is that a signature is a summary, and today's summary language has only whole places: `&mut Foo` means "a loan on all of `*foo`". View types widen the summary language rather than making the checker look inside callees; the March 2026 proposal explicitly avoids inter-procedural inference because of dependencies between methods, non-local errors and compiler complexity ([Matsakis](https://smallcultfollowing.com/babysteps/blog/2026/03/21/view-types-max-min/)).

### A Lifetime Is Secretly a Set of Places

In the Polonius view, a lifetime (an *origin*) is a set of loans, and each loan is a place plus a mode. Matsakis's March 2024 post makes this concrete as a type system with no lifetime variables at all: for `let p = &counter;`, the type of `p` is `& {shared(counter)} u32`, and `counter += 1` is rejected while `p` is live because `p`'s type holds `shared(counter)` ([Borrow checking without lifetimes](https://smallcultfollowing.com/babysteps/blog/2024/03/04/borrow-checking-without-lifetimes/)). He calls it "the basis for polonius, but reformulated as a type system instead of a static analysis". Oxide made the same move in 2019, taking "a new view of lifetimes as an approximation of the provenances of references" ([Weiss et al.](https://arxiv.org/abs/1903.00982)).

Once a lifetime *is* a set of places, letting the programmer write the place (`'map`, `'self.text`) is a surface-syntax change over a model the checker already has. That is the bridge from [[Flow-Sensitive Borrow Checking]] to everything below.

### Strong and Weak Updates

A **weak update** to a location keeps its type the same and only adds possibilities; a **strong update** replaces the location's type. Ordinary Rust assignment is a strong update for initialization (a moved-out variable becomes uninitialized, then initialized again on assignment) but never changes a reference's lifetime. Place-based types need strong updates: if a reference has type "borrowed from `ch.name`" and `ch` is moved to `ch1`, the reference's type must change to "borrowed from `ch1.name`". Dada does exactly this ([Dada internal references](https://smallcultfollowing.com/babysteps/blog/2026/02/27/dada-internal-references/)), and the 2026 roadmap lists "open design questions around strong updates" as a reason view types still need modeling ([roadmap](https://goals.rust-lang.org/2026/roadmap-borrow-checker-within.html)). Type systems that change a location's type over time are also the core of typestate (see [[Typestate and Session Types]]).

### Second-Class References

The other way out is to stop references from being values. In **mutable value semantics**, "references become second-class citizens": they cannot be stored in variables or object fields, so variables never share mutable state, while values can still be mutated "part-wise" in place ([Racordon et al., JOT 2022](https://research.google/pubs/mutable-value-semantics/)). References are "only created implicitly, at function boundaries", which the authors contrast with flow-sensitive type systems that "need complex typing rules" ([Native Implementation of MVS](https://arxiv.org/abs/2106.12678)). If no reference outlives a call, there is nothing to name with a lifetime, and the partial-borrow question becomes "do these two arguments overlap?", which the caller can answer from the argument expressions alone.

## ***How We Got Here***
---
*Two lines met: Rust's move from scope-based to loan-based borrow checking, and a decade of proposals for partial borrows. The 2024 "Borrow Checker Within" post tied them into one roadmap, and the 2026 project goals turned the first step into a rustc experiment.*

```mermaid
timeline
    title From lifetimes to places
    2017 : RFC 2094 NLL, lifetimes as sets of CFG points
    2018 : Polonius, lifetimes as sets of loans
    2019 : Oxide, lifetimes as approximate provenances
    2021 : View types for Rust (Nov) : Native Implementation of Mutable Value Semantics (Val, later Hylo)
    2022 : Mutable Value Semantics in JOT
    2024 : Borrow checking without lifetimes (Mar) : The Borrow Checker Within (Jun) : Path generics, Fallin (Jun)
    2025 : View types redux and abstract fields (Feb) : Syntactic musings on view types, Wuyts (Apr)
    2026 : Dada internal references (Feb) : Swift lifetime pitch 3 (Feb) : Max-min view types (Mar) : view_types feature gate merged (by Jul) : Polonius alpha default on nightly (Aug)
```

- **2021.** Matsakis's first view types post used a `WonkaShipmentManifest` whose `prepare_shipment` moves out of `self.bars` while calling a helper that only reads `golden_tickets`, and proposed `&{golden_tickets} self` and `&mut {bars, mut golden_tickets} self` ([View types for Rust](https://smallcultfollowing.com/babysteps/blog/2021/11/05/view-types/)). It also noted views are "transitive" where privacy is not: privacy "denies you *direct* access, but permits *intermediated* access", a view denies both.
- **2024.** "The Borrow Checker Within" named four steps: conditionally returned references (Polonius), place-based lifetime syntax, view types and interprocedural borrows, and internal references ([post](https://smallcultfollowing.com/babysteps/blog/2024/06/02/the-borrow-checker-within/)). Fallin's path generics proposal appeared ten days later as a generalization ([cfallin.org](https://cfallin.org/blog/2024/06/12/rust-path-generics/)).
- **2025.** "View types redux" added abstract fields (to keep private field names out of signatures) and an inference sketch with place-set variables ([post](https://smallcultfollowing.com/babysteps/blog/2025/02/25/view-types-redux/)).
- **2026.** The Rust Project adopted "The Borrow Checker Within" as a roadmap in its 2026 goals, with a funded Polonius alpha and an accepted but unfunded view types experiment ([roadmap](https://goals.rust-lang.org/2026/roadmap-borrow-checker-within.html)). Matsakis's March "maximally minimal" post cut view types down to a shippable core ([post](https://smallcultfollowing.com/babysteps/blog/2026/03/21/view-types-max-min/)).

## ***How It Works***
---
*View types are a change to the type grammar plus one rule in the borrow checker: a borrow of a view records one loan per listed field. Place-based lifetimes and internal references build on the place-based model of loans, and need strong updates that Rust does not yet have.*

### The Four Features and How They Depend on Each Other

```mermaid
flowchart LR
    PA["Polonius alpha<br/>(2026, nightly)"] --> FP["Full Polonius<br/>(future)"]
    PA --> PL["Place-based lifetimes<br/>'map, 'self.text<br/>(future)"]
    PL --> IR["Internal references<br/>&'self.text str<br/>(future)"]
    VT["View types experiment<br/>Foo.{ b }<br/>(2026)"] --> RV["Richer view types<br/>public APIs, abstract fields<br/>(future)"]
```

The roadmap says place-based lifetimes build on Polonius alpha and internal references depend on place-based lifetimes ([roadmap](https://goals.rust-lang.org/2026/roadmap-borrow-checker-within.html)). View types are independent: they need only the existing NLL machinery that already tracks loans per place.

### View Types - Field Sets in Signatures

**Syntax.** Nothing is settled; the experiment will implement several spellings "for experimentation purposes" ([goal](https://goals.rust-lang.org/2026/view-types-experiment.html)):

| Spelling | Where it came from | Example |
|---|---|---|
| `Ty.{ fields }` | Matsakis follow-up post; the form the rustc parser accepts | `fn increment_b(foo: &mut Foo.{ b })` |
| `Ty.{ .. }` | shorthand for plain `Ty` | `&mut Foo.{ .. }` = `&mut Foo` |
| `Ty.field` | Benno Lossin | `&mut Foo.b` |
| `&mut { fields } Ty` | Yoshua Wuyts | `self: &mut { r } Self` |
| `{ fields } Ty` | 2021 and 2025 posts | `&mut {successful} Self` |
| `Ty { fields }` / `&mut self {fields}` | March 2026 max-min post | `fn process_message(&mut self {statistics}, m: String)` |
| `&mut self is { r }` | Wuyts's 2026 preference, unifying with pattern types | `fn red_mut(&mut self is { r })` |

(Sources: [goal](https://goals.rust-lang.org/2026/view-types-experiment.html), [max-min](https://smallcultfollowing.com/babysteps/blog/2026/03/21/view-types-max-min/), [follow-up](https://smallcultfollowing.com/babysteps/blog/2026/03/22/max-min-view-types-followup/), [Wuyts](https://blog.yoshuawuyts.com/syntactic-musings-on-view-types), [rust#155939](https://github.com/rust-lang/rust/pull/155939).) The `.` form exists partly because `&mut some_variable {messages}` is ambiguous with a struct expression; a reader suggested `&mut self.{statistics}` and Matsakis wrote "I kinda like it?" ([follow-up](https://smallcultfollowing.com/babysteps/blog/2026/03/22/max-min-view-types-followup/)).

**Borrow checking.** The rule in the max-min design is that "each borrow records loans per place", so `&mut self {field1, field2}` creates two mutable loans, on `self.field1` and `self.field2`, instead of one on `*self` ([max-min](https://smallcultfollowing.com/babysteps/blog/2026/03/21/view-types-max-min/)). A method call auto-refs to a view: `self.process_message(m)` desugars to `MessageProcessor::process_message(&mut *self { statistics }, m)`. The conflict disappears because the loans on `self.messages` (from `drain`) and `self.statistics` (from the call) are on disjoint places. Inside the callee, touching a field outside the view is an error.

```rust
#![feature(view_types)]   // illustrative; the gate exists, the semantics were not finished as of mid-2026

impl MessageProcessor {
    fn process_pushed_messages(&mut self) {
        for message in self.messages.drain(..) {     // loan: mut(self.messages)
            self.process_message(message);           // loan: mut(self.statistics), disjoint, OK
        }
    }
    fn process_message(&mut self.{ statistics }, message: String) {
        self.statistics.count += 1;                   // OK
        // self.messages.push(message);               // error: `messages` is not in this view
    }
}
```

Matsakis rejects desugaring a view into one reference per field, citing complexity across the compiler and diagnostics, and runtime changes that aren't needed. **View types are purely static**: `process_message` still receives a single pointer to `self` ([max-min](https://smallcultfollowing.com/babysteps/blog/2026/03/21/view-types-max-min/)). In MIR terms nothing new reaches codegen; the change is in which loans the borrow checker records.

### Privacy, Abstract Fields and Inference

**Privacy.** A view names fields, so it can leak private field names into a public signature. The experiment's answer is blunt: "publicly exposing a view type in a crate's API is a hard error, even if the fields are `pub`" ([goal](https://goals.rust-lang.org/2026/view-types-experiment.html); the feature-gate PR makes views on `pub` or `pub(...)` functions a hard error, [rust#155939](https://github.com/rust-lang/rust/pull/155939)). The max-min post is looser: views must name fields visible where they are written, public methods may name only public fields (`pub fn total_bytes(&self {message_count, average_bytes})`), and a call from outside the module to a method naming a private field fails with "field `messages` is not accessible here" ([max-min](https://smallcultfollowing.com/babysteps/blog/2026/03/21/view-types-max-min/)).

**Abstract fields** are the long-term fix: named groups of real fields that a signature can mention without exposing them, such as `pub abstract experiments = (experiment_names, experiment_data),` ([redux](https://smallcultfollowing.com/babysteps/blog/2025/02/25/view-types-redux/)). Renaming or splitting private fields then leaves the signature unchanged. The same post shows abstract fields in traits (`fn get_data1(&{data1} self) -> u32;`) and as a replacement for `PhantomData`.

**Inference.** The MVP requires explicit field sets; auto-ref handles the common case ([max-min](https://smallcultfollowing.com/babysteps/blog/2026/03/21/view-types-max-min/)). The redux post sketches inference with *place-set variables* that resolve to a set of fields or to `*` (all fields), and a subtyping rule:

$$\{A\}\,T_a \;<:\; \{B\}\,T_b \quad\text{if}\quad B \subseteq A \ \text{ and } \ T_a <: T_b$$

*In words: a view that grants more fields can be used where a view granting fewer is expected, never the reverse.* Constraints are subset and inclusion, solved and generalized the way lifetimes are, and MIR omits the view when the set is `*` ([redux](https://smallcultfollowing.com/babysteps/blog/2025/02/25/view-types-redux/)). The max-min post mentions row polymorphism as a possible later approach (see [[Type Systems and Inference]]).

### Why a Contiguous Trait Is Needed

A `&mut Foo.{ b }` points at a whole `Foo` but grants only `b`. If generic code could `memcpy` it, it would read or overwrite `a`, which someone else may be borrowing. The goal therefore adds a `Contiguous` marker trait, implemented for all non-view types and added as an implicit bound like `Sized`, so `copy::<Foo.{}>` fails to compile ([goal](https://goals.rust-lang.org/2026/view-types-experiment.html)). This is the largest ask of the types team in the goal. It is also why views cannot simply be ordinary types: `size_of::<Foo.{ b }>()` is the size of `Foo`, but only part of those bytes belong to the holder.

### Place-Based Lifetimes

The roadmap describes these as "syntax for lifetimes that name the place they borrow from", with examples `'map` and `'self.text`; the status is "Future" and the formulation "needs bikeshedding" ([roadmap](https://goals.rust-lang.org/2026/roadmap-borrow-checker-within.html)). The 2024 post gives `'x` for "borrowed from the variable `x`" and `'(x.y, z)` for "borrowed from either `x.y` or `z`" ([The Borrow Checker Within](https://smallcultfollowing.com/babysteps/blog/2024/06/02/the-borrow-checker-within/)):

```rust
// today
fn get_default<'r, K: Hash + Eq + Copy, V: Default>(
    map: &'r mut HashMap<K, V>, key: K) -> &'r mut V

// place-based (proposed, illustrative)
fn get_default<K: Hash + Eq + Copy, V: Default>(
    map: &mut HashMap<K, V>, key: K) -> &'map mut V
```

The second signature reads as "the result is borrowed from `map`". Under the hood it is the same origin the checker would infer: the set of loans reachable from the parameter `map`. Because a place can be a field path, the syntax can also be *more precise* than a lifetime parameter: `-> &'self.items T` says the result borrows only `self.items`, which combines naturally with view types.

### Internal References

With place-based lifetimes a struct can name its own fields:

```rust
struct Message {          // proposed, illustrative
    text: String,
    body: &'self.text str,
}
```

`Message` borrows nothing from outside, so it is `'static` and can be sent to another thread through a channel ([The Borrow Checker Within](https://smallcultfollowing.com/babysteps/blog/2024/06/02/the-borrow-checker-within/)). The roadmap says internal references "have been formalized for a simplified Rust variant and need porting to full Rust" ([roadmap](https://goals.rust-lang.org/2026/roadmap-borrow-checker-within.html)).

The formalization is in Dada, Matsakis's experimental language, modeled in the dada-model repository as a "mini Dada" without closures or iterator chains ([Dada internal references](https://smallcultfollowing.com/babysteps/blog/2026/02/27/dada-internal-references/)). Its key moves:

| Dada mechanism | What it buys | What Rust would need |
|---|---|---|
| Types name places: `Vec[ref[list] String]` | the borrow source is visible in the type | place-based lifetimes |
| A class can borrow its own field: `items: Vec[ref[self.list] String]` | internal references | `'self.field` |
| "References are not pointers": a `ref` is a shallow copy | moving the owner does not invalidate the ref | Rust's `&T` stays a pointer, so only heap-backed data survives a move |
| Strong update on move: after `ch1 = ch.give`, `name : ref[ch.name]` becomes `ref[ch1.name]` | moves of borrowed data are tracked in types | strong updates of reference types |
| At merges, types combine: `ref[ch.name, ch1.name]` | sound joins across branches | union origins, as in Polonius |

The pointer point is the crux for Rust. A hypothetical `Vec<&{self.list} str>` stays valid when `list` moves, because the string data lives on the heap and does not move; a `&String` pointing at the inline `String` header would not ([Dada internal references](https://smallcultfollowing.com/babysteps/blog/2026/02/27/dada-internal-references/)). So a Rust version has to distinguish "borrows into heap data owned by the field" from "borrows of the field itself", and the Dada post ties this to the Rust field projections effort.

### The Same Problem in Hylo, Swift and Path Generics

| Design | Can a reference be stored? | How a signature names the borrow source | Partial borrows |
|---|---|---|---|
| Rust today | yes, first-class `&'a T` | lifetime parameter `'a` | only within a function |
| Rust + view types / place lifetimes | yes | field set `Foo.{ b }`, place `'self.text` | across calls, via signatures |
| Hylo (mutable value semantics) | no: `let` and `inout` parameters cannot outlive the call | not needed; `let` parameters "can't be returned, or stored anywhere that outlives the call" | `inout` arguments "must be unique"; overlapping `inout` access is an error |
| Swift `~Escapable` | only non-escapable values, scoped | `@lifetime(borrow self)`, `@lifetime(copy value)`: names the parameter | via exclusivity on `inout` |
| Fallin's path generics | yes | `struct S<path P> { borrow: &'P u32 }`, a generic over a *binding* | `Handle<path {&shape} Container>`, combining with view types |

(Sources: [Hylo functions](https://docs.hylo-lang.org/language-tour/functions-and-methods), [Hylo subscripts](https://docs.hylo-lang.org/language-tour/subscripts), [Swift pitch #3](https://forums.swift.org/t/pitch-3-compile-time-lifetime-dependency-annotations/84968), [path generics](https://cfallin.org/blog/2024/06/12/rust-path-generics/).)

**Hylo** replaces "return a reference into me" with a *subscript* that yields a projection: the caller uses the yielded value while the subscript is suspended, and code after `yield` runs when the projection ends ([Hylo subscripts](https://docs.hylo-lang.org/language-tour/subscripts)). A subscript can even yield one of two arguments mutably:

```hylo
subscript min(_ x: yielded Int, _ y: yielded Int): Int {
  inout { if y > x { &x } else { &y } }
  set   { if y > x { &x = new_value } else { &y = new_value } }
}
```

This is the "borrowed from `x` or `y`" that Rust spells `'(x, y)` in the place-based proposal, but scoped to the call so no type ever has to name it. The price is that a struct cannot hold a reference, so internal references are not expressible; you store indices or copy.

**Swift's** lifetime-dependency attribute is close in spirit to place-based lifetimes: the annotation names the *source parameter* rather than introducing a lifetime variable. A forum reply in the pitch thread contrasts Rust's lifetimes, "pervasive and infectious" for first-class borrows, with Swift's tracking of "second class non-`Escapable` values" ([pitch #3](https://forums.swift.org/t/pitch-3-compile-time-lifetime-dependency-annotations/84968)).

**Path generics** go one step further than `'self.text`: a generic parameter that names a binding, so a type can be tied to a specific value ("branding") without a lifetime. Fallin notes path variables are not a full replacement for lifetimes, since a borrow cannot come from either of two paths ([path generics](https://cfallin.org/blog/2024/06/12/rust-path-generics/)).

## ***Where It Is Now***
---
*As of 28 November 2026, view types are the only one of the four features with code in rustc, and that code was not yet a usable feature in the last public update. Everything else on the roadmap is design work. Dated facts below; anything moving faster than that is noted.*

| Item | Status | Date | Source |
|---|---|---|---|
| Roadmap | "The Borrow Checker Within" is a 2026 Rust Project roadmap with owners Amanda Stjerna, Rémy Rakic, Niko Matsakis (contact), Sasha Pourcelot and tiif | 2026 | [roadmap](https://goals.rust-lang.org/2026/roadmap-borrow-checker-within.html) |
| View types experiment | Goal accepted; teams compiler, lang, types; point of contact Sasha Pourcelot, types champion Oli Scherer; funding listed as "Ask" | 2026 | [goal](https://goals.rust-lang.org/2026/view-types-experiment.html) |
| `view_types` feature gate | Gate added, parser detects `.{` after a type (parsed then discarded at first); views on `pub` fns are a hard error | merged by 26 Jul 2026 | [rust#155939](https://github.com/rust-lang/rust/pull/155939), [goals#702](https://github.com/rust-lang/goals/issues/702) |
| Implementation | PRs #155939, #156016 and #158739 merged; "currently working on the HIR -> `rustc_middle` lowering of view types" in draft PR #159291; no blockers | 26 Jul 2026 (latest update I found) | [goals#702](https://github.com/rust-lang/goals/issues/702) |
| Outside view | At Kangrejos 2026, Josh Triplett said the syntax is undecided, one person is working on it, and prototypes are expected within about a year | reported 22 Oct 2026 | [LWN](https://lwn.net/SubscriberLink/1099606/0fe2b8d731fd167f/) |
| Place-based lifetimes | Future; "has an existing formulation that needs bikeshedding" | 2026 | [roadmap](https://goals.rust-lang.org/2026/roadmap-borrow-checker-within.html) |
| Internal references | Future; formalized for a simplified variant (dada-model) | 2026 | [roadmap](https://goals.rust-lang.org/2026/roadmap-borrow-checker-within.html), [Dada](https://smallcultfollowing.com/babysteps/blog/2026/02/27/dada-internal-references/) |
| Full Polonius | Future; Polonius alpha is the 2026 foundation, on by default on nightly since 4 Aug 2026 and still not stable as of mid-November (see [[Flow-Sensitive Borrow Checking]]) | 2026 | [roadmap](https://goals.rust-lang.org/2026/roadmap-borrow-checker-within.html) |
| Field projections (adjacent) | Lang experiment; `field_of!` landed in rust#152730; t-lang design meeting "extremely positive" | Feb to Apr 2026 | [goals update](https://blog.rust-lang.org/2026/05/18/project-goals-2026-04/) |
| Swift | `@lifetime` attribute in its third pitch (Andrew Trick) | 25 Feb 2026 | [Swift forums](https://forums.swift.org/t/pitch-3-compile-time-lifetime-dependency-annotations/84968) |

I found no public progress update on goals#702 after 26 July 2026, so the lowering may have moved since; treat that row as the last confirmed state, not the current one.

## ***Trade-offs & Open Problems***
---
*Every precise signature is also a promise: view types and place lifetimes trade the abstraction of "I borrow the struct" for precision callers can rely on. The hard parts are semver, privacy, writes through views, and moving data that has internal references.*

- **Precision is a semver commitment.** A signature that borrows `{a}` today cannot borrow `{a, b}` tomorrow without breaking callers who use `b` concurrently. Matsakis flagged semver and documentation hazards in 2021 and suggested views matter most for private helpers ([2021 post](https://smallcultfollowing.com/babysteps/blog/2021/11/05/view-types/)); the experiment bans them on public APIs outright ([goal](https://goals.rust-lang.org/2026/view-types-experiment.html)).
- **Privacy vs naming fields.** Abstract fields fix the leak but add a new declaration form and a mapping the compiler must check ([redux](https://smallcultfollowing.com/babysteps/blog/2025/02/25/view-types-redux/)). The follow-up post floats an alternative: borrow the whole struct when a callee names fields the caller can't see, then coerce ([follow-up](https://smallcultfollowing.com/babysteps/blog/2026/03/22/max-min-view-types-followup/)).
- **Writes, swaps and partial moves.** What does `std::mem::swap` on a `MessageProcessor.{messages}` do? Matsakis expects only the selected fields to change, but it is open; moving out of fields and returning a "partially initialized" value is a proposed future extension ([follow-up](https://smallcultfollowing.com/babysteps/blog/2026/03/22/max-min-view-types-followup/)). These are the strong-update questions the roadmap says still need modeling.
- **Annotation burden vs inference.** Explicit field sets are noisy and repetitive; inference with place-set variables or row polymorphism is deferred, and inter-procedural inference is ruled out for modularity ([max-min](https://smallcultfollowing.com/babysteps/blog/2026/03/21/view-types-max-min/)).
- **Generic code and layout.** The `Contiguous` implicit bound is another `?Sized`-style default that every generic API inherits, and the interaction with pattern types is explicitly not considered yet ([goal](https://goals.rust-lang.org/2026/view-types-experiment.html)).
- **Syntax ambiguity.** `{...}` collides with struct expressions and blocks; every proposal so far has a parsing cost or a readability cost ([max-min](https://smallcultfollowing.com/babysteps/blog/2026/03/21/view-types-max-min/); [Wuyts](https://blog.yoshuawuyts.com/syntactic-musings-on-view-types)).
- **Internal references need address stability.** Rust references are pointers, so moving a struct invalidates pointers into its inline fields. Only borrows into heap data owned by the field survive a move, which the type system must tell apart ([Dada](https://smallcultfollowing.com/babysteps/blog/2026/02/27/dada-internal-references/)).
- **Teaching.** Place-based types are argued to be easier to teach than lifetimes ([Dada](https://smallcultfollowing.com/babysteps/blog/2026/02/27/dada-internal-references/); [The Borrow Checker Within](https://smallcultfollowing.com/babysteps/blog/2024/06/02/the-borrow-checker-within/)), but views add "more invisible borrow-checker state to explain" ([2021 post](https://smallcultfollowing.com/babysteps/blog/2021/11/05/view-types/)).
- **The road not taken.** Mutable value semantics avoids all of this by forbidding stored references; the cost is losing first-class references, and with them internal references and zero-copy views stored in structs ([MVS](https://research.google/pubs/mutable-value-semantics/)). Rust has committed to first-class references, so it pays for precision with richer types instead.
- **No formal model yet for full Rust.** The internal-references formalization is for a simplified language; view types "need modeling" ([roadmap](https://goals.rust-lang.org/2026/roadmap-borrow-checker-within.html)). This is where an executable model such as a-mir-formality would come in (see [[Mechanized Language Specifications]]).

## ***Resources***
---
*Start with the 2024 roadmap post for the big picture and the 2026 goal page for the concrete problem, then the max-min post for the design that is actually being built. Dada and Hylo show the two extremes.*

- [The Borrow Checker Within](https://smallcultfollowing.com/babysteps/blog/2024/06/02/the-borrow-checker-within/): Niko Matsakis, 2 June 2024, the four-step vision.
- [2026 roadmap: The Borrow Checker Within](https://goals.rust-lang.org/2026/roadmap-borrow-checker-within.html): status, owners and dependencies of each feature.
- [View types experiment goal](https://goals.rust-lang.org/2026/view-types-experiment.html), [tracking issue goals#702](https://github.com/rust-lang/goals/issues/702) and [feature-gate PR rust#155939](https://github.com/rust-lang/rust/pull/155939).
- [View types for Rust](https://smallcultfollowing.com/babysteps/blog/2021/11/05/view-types/) (Nov 2021), [View types redux and abstract fields](https://smallcultfollowing.com/babysteps/blog/2025/02/25/view-types-redux/) (Feb 2025), [Maximally minimal view types](https://smallcultfollowing.com/babysteps/blog/2026/03/21/view-types-max-min/) and its [follow-up](https://smallcultfollowing.com/babysteps/blog/2026/03/22/max-min-view-types-followup/) (Mar 2026).
- [Borrow checking without lifetimes](https://smallcultfollowing.com/babysteps/blog/2024/03/04/borrow-checking-without-lifetimes/): the place-based type system under all of this.
- [How Dada enables internal references](https://smallcultfollowing.com/babysteps/blog/2026/02/27/dada-internal-references/): strong updates and place-named types, formalized.
- [Syntactic musings on view types](https://blog.yoshuawuyts.com/syntactic-musings-on-view-types): Yoshua Wuyts, syntax options and the link to pattern types.
- [Path generics in Rust](https://cfallin.org/blog/2024/06/12/rust-path-generics/): Chris Fallin, generics over bindings, virtual fields, branding.
- [Rust features in the future](https://lwn.net/SubscriberLink/1099606/0fe2b8d731fd167f/): LWN, 22 October 2026, Kangrejos talk.
- [Oxide: The Essence of Rust](https://arxiv.org/abs/1903.00982): lifetimes as approximate provenances.
- [Mutable Value Semantics](https://research.google/pubs/mutable-value-semantics/) (JOT 2022) and [Native Implementation of Mutable Value Semantics](https://arxiv.org/abs/2106.12678) (2021): Racordon, Shabalin, Zheng, Abrahams, Saeta.
- [Hylo language tour: functions](https://docs.hylo-lang.org/language-tour/functions-and-methods) and [subscripts](https://docs.hylo-lang.org/language-tour/subscripts).
- [Swift pitch #3: compile-time lifetime dependency annotations](https://forums.swift.org/t/pitch-3-compile-time-lifetime-dependency-annotations/84968).

## ***Related Notes***
---
*These features extend the borrow checker's signatures, so they sit next to the borrow checker itself, the ownership half of Rust's discipline, and the scope-based alternatives in other languages.*

- [[Flow-Sensitive Borrow Checking]] — The checker these features extend: places, loans, origins as loan sets, Polonius alpha.
- [[Linear and Uniqueness Types]] — Ownership and moves; Hylo's `sink` and Swift's noncopyable types.
- [[Region-Based Memory Management]] — Where "regions" and lifetimes come from; Swift's `~Escapable` as a scope-shaped lifetime.
- [[Capture Checking and Capabilities]] — Scala's capture sets name the capabilities a value holds, much as place-based types name the places it borrows.
- [[Type Systems and Inference]] — Place-set variables, subset constraints and row polymorphism for inferring views.
- [[Typestate and Session Types]] — Strong updates that change a location's type, the mechanism Dada uses for moves.
- [[Dependent and Refinement Types]] — Pattern types refine `Self` the way views do; Wuyts proposes one notation for both.
- [[Closure Conversion and Defunctionalization]] — Rust 2021's disjoint closure captures, which views could make smaller.
- [[Pointer and Alias Analysis]] — Disjoint field borrows are exactly the no-alias facts an optimizer wants.
- [[Memory Models and Pointer Provenance]] — Oxide's "lifetimes approximate provenance".
- [[Value Types and Flattening]] — Inline layout is why a move invalidates pointers into a struct's own fields.
- [[Mechanized Language Specifications]] — a-mir-formality and the 2026 executable Rust spec, where view types and place lifetimes would be modeled.
