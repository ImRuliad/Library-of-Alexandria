---
tags:
  - compilers
  - foundations
  - type-systems
  - generics
  - existential-types
  - opaque-types
  - type-erasure
  - swift
  - rust
  - cpp
status: complete
sources:
  - https://homepages.inf.ed.ac.uk/gdp/publications/Abstract_existential.pdf
  - https://forums.swift.org/t/opaque-result-types/15645/
  - https://forums.swift.org/t/se-0244-opaque-result-types/21252
  - https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/opaque-result-types.tex
  - https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/existential-types.tex
  - https://github.com/swiftlang/swift/blob/main/include/swift/ABI/Metadata.h
  - https://github.com/swiftlang/swift/blob/main/lib/IRGen/GenArchetype.cpp
  - https://github.com/swiftlang/swift/blob/main/test/IRGen/opaque_result_type.swift
  - https://github.com/swiftlang/swift/blob/main/docs/ABI/Mangling.rst
  - https://github.com/swiftlang/swift/blob/main/stdlib/public/core/ExistentialCollection.swift
  - https://www.swift.org/blog/swift-5.7-released/
  - https://forums.swift.org/t/status-of-existentialany/86746
  - https://raw.githubusercontent.com/swiftlang/swift-evolution/main/proposals/0521-improved-optional-opaque-and-any.md
  - https://www.infoq.com/news/2026/09/swift-6-4-released/
  - https://developer.apple.com/videos/play/wwdc2021/10022/
  - https://forums.swift.org/t/swiftui-and-anyview-performance-benchmarks/65717
  - https://doc.rust-lang.org/reference/types/impl-trait.html
  - https://doc.rust-lang.org/reference/items/traits.html
  - https://doc.rust-lang.org/edition-guide/rust-2024/rpit-lifetime-capture.html
  - https://rust-lang.github.io/impl-trait-initiative/explainer/tait.html
  - https://github.com/rust-lang/rust/blob/main/RELEASES.md
  - https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/
  - https://goals.rust-lang.org/2026/rtn.html
  - https://goals.rust-lang.org/2026/afidt-box.html
  - https://open-std.org/JTC1/SC22/WG21/docs/papers/2022/p0792r7.html
created: 2026-12-10
updated: 2026-12-12
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Who Picks the Type|Who Picks the Type]]
    - [[#Static and Dynamic Existentials|Static and Dynamic Existentials]]
    - [[#Three Meanings of Type Erasure|Three Meanings of Type Erasure]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Swift Opaque Results in the Type Checker|Swift Opaque Results in the Type Checker]]
    - [[#Swift Opaque Results Across a Resilience Boundary|Swift Opaque Results Across a Resilience Boundary]]
    - [[#When Swift Sees Through the Opaque Type|When Swift Sees Through the Opaque Type]]
    - [[#Swift Existentials - Erasure and Opening|Swift Existentials - Erasure and Opening]]
    - [[#Rust impl Trait|Rust impl Trait]]
    - [[#Rust dyn Trait and Dyn Compatibility|Rust dyn Trait and Dyn Compatibility]]
    - [[#Hand-Written Erasers|Hand-Written Erasers]]
    - [[#What It Costs - a Measurement|What It Costs - a Measurement]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*There are two ways to hide a concrete type behind a protocol or trait. An opaque type (`some P`, `impl Trait`) hides one fixed type chosen by the function, and the compiler can still specialize through it; an existential or erased type (`any P`, `dyn Trait`, `AnyView`, `std::function`) hides a type that may differ per value, and pays for that with a box and an indirect call.*

- **Opaque types are "reverse generics".** An ordinary generic parameter is picked by the caller; an opaque result type is "like an 'output' generic parameter" fixed by the callee, whose concrete *underlying type* the caller never sees ([Swift generics book, ch. 13](https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/opaque-result-types.tex); [Rust Reference](https://doc.rust-lang.org/reference/types/impl-trait.html)).
- **One function, one underlying type.** Every `return` must produce the same type (Swift allows one exception: different branches of an `if #available` check). A function that needs to return different types per call needs an existential instead.
- **Swift keeps opaque types hidden even at run time across libraries.** The callee's module emits an *opaque type descriptor* holding the underlying type's mangled name and its witness tables; callers ask the runtime (`swift_getOpaqueTypeMetadata2`, `swift_getOpaqueTypeConformance2`) for them. The library can change the underlying type without breaking binary compatibility. When the body is visible, SIL type lowering substitutes the real type and the abstraction disappears.
- **Rust monomorphizes `impl Trait`.** The hidden type is invisible to the type checker but fully known to code generation, so an `impl Iterator` return is the size of the real iterator and calls are static. `dyn Trait` is a two-word fat pointer (data, vtable) and calls jump through the vtable.
- **Existentials cost a container and dispatch.** A Swift `any P` is a three-word inline buffer (or a pointer to a heap box), a metadata pointer and one witness table per protocol. Hand-written erasers like `AnyIterator` add a heap-allocated class box. Apple's WWDC21 talk says `AnyView` hides structure from SwiftUI and "can result in worse performance".
- **Measured here:** summing 200 million filtered `u64`s took about 68 ms through `impl Iterator` and about 1.96 s through `Box<dyn Iterator>` driven by `next()` (rustc 1.97, one Xeon core, December 2026), because the dyn path can't be inlined or vectorized.
- **As of December 2026:** Swift 6.4 (September 2026) accepts `some P?` and `any P?`; mandatory `any` (ExistentialAny) is still opt-in, deferred by the Language Steering Group. Rust 1.100 still has type-alias `impl Trait` (TAIT) and return type notation on nightly, waiting on the next-generation trait solver; `async fn` through `dyn` is a 2026 project goal.

---

## ***The Problem***

---

*Library authors want to return a value without promising its exact type. Sometimes the type is merely ugly or unnameable; sometimes it truly changes from value to value. Those two needs look alike in source but compile very differently.*

Take a lazy filter. In Swift:

```swift
struct Farm {
    var horses: [Horse] = []
    var hungryHorses: some Collection<Horse> {
        return horses.lazy.filter(\.isHungry)
    }
}
```

The real return type is `LazyFilterSequence<Array<Horse>>` ([Swift generics book](https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/opaque-result-types.tex)). Writing it in the signature leaks an implementation detail: switch to a `Set` or a hand-rolled index and every client's signature breaks. Douglas Gregor's 2018 pitch put the cost plainly: types like `LazyCompactMapCollection`, `EnumeratedSequence` and `FlattenSequence` "can significantly increase the surface area of the library" ([Swift Forums, Aug 2018](https://forums.swift.org/t/opaque-result-types/15645/)).

Rust has a harder version. A closure's type has no name, so before `impl Trait` a function returning one had to box it:

```rust
fn returns_closure() -> Box<dyn Fn(i32) -> i32> { Box::new(|x| x + 1) }   // before
fn returns_closure() -> impl Fn(i32) -> i32 { |x| x + 1 }                // after
```

The Reference notes the boxed version "could incur performance penalties from heap allocation and dynamic dispatch" ([Rust Reference](https://doc.rust-lang.org/reference/types/impl-trait.html)).

The second need is different. A drawing app holds `[any Shape]` with circles and squares mixed together; a plug-in system receives a `Box<dyn Handler>` whose type it can't know at compile time. Here the type genuinely varies per value, so something must carry "which type is this, and how do I call it" at run time.

| Need | Example | Right tool |
|---|---|---|
| Hide a type name, keep one type | lazy adaptors, closures, iterator chains | opaque type: `some P`, `impl Trait` |
| Hold different types in one slot | heterogeneous arrays, plug-ins, callbacks stored in a struct | existential: `any P`, `dyn Trait`, hand-written eraser |
| Let the caller pick | `sort<T: Comparable>` | ordinary generic parameter |

---

## ***Foundations***

---

*The theory is old: hiding a representation is an existential type. What's new in Swift and Rust is splitting existentials into a static kind the compiler can see through and a dynamic kind that lives in a box.*

### Who Picks the Type

*A generic parameter is universally quantified and chosen by the caller; an opaque or existential type is existentially quantified and chosen by whoever builds the value.*

Mitchell and Plotkin showed in 1985 (journal version 1988) that abstract data types "will be existential types": a `pack` pairs a hidden representation type with its operations, and an `abstype` open lets code use the operations without ever learning the type ([TOPLAS 10(3), 1988](https://homepages.inf.ed.ac.uk/gdp/publications/Abstract_existential.pdf)). In symbols:

$$
\texttt{sort} : \forall T.\; \mathrm{Comparable}(T) \Rightarrow [T] \to [T]
\qquad
\texttt{hungryHorses} : \exists C.\; \mathrm{Collection}(C) \wedge C.\mathrm{Element} = \mathrm{Horse}.\; C
$$

**In plain English:** `sort` works *for all* `T` the caller might pass. `hungryHorses` promises *there exists* some `C` that is a collection of horses, and the caller has to work with whatever `C` that is using only `Collection`'s operations.

### Static and Dynamic Existentials

*Swift and Rust offer two flavours of "there exists". The difference is how many hidden types one declaration may stand for.*

| | Opaque (`some P`, `impl Trait`) | Existential (`any P`, `dyn Trait`) |
|---|---|---|
| Who fixes the type | The declaration's body, once | Whoever creates each value |
| Can it vary per value? | No: every call returns the same underlying type | Yes |
| Type identity | `f() == f()` type-checks: both are the same opaque type | Two `any Equatable` values may hold different types, so `==` between them doesn't type-check directly |
| Associated types | Preserved: `(some Sequence).Element` is a real (opaque) type | Erased to another existential or forbidden |
| Representation | The underlying type itself (Rust; Swift when visible) or an indirect value sized from metadata (Swift across modules) | Container: value or box + metadata/vtable |
| Calls | Static when specialized | Indirect through a witness table or vtable |

The identity row is the subtle one. The Swift book's example:

```swift
func someEquatable(_ b: Bool) -> some Equatable { return b ? 1 : 2 }

print(someEquatable(false) == someEquatable(true))   // false
print(someEquatable(false) == someEquatable(false))  // true
```

This compiles because both calls have the same opaque type, so `==`'s requirement that both sides share one `Equatable` type is met. Opaque types from *different* declarations are distinct even if they constrain the same protocol ([Swift generics book §13.1](https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/opaque-result-types.tex)).

### Three Meanings of Type Erasure

*"Type erasure" names three different things, and only two of them are this note's subject.*

1. **Erased generics.** Java and TypeScript drop type arguments after checking, so `List<String>` and `List<Integer>` are one runtime class. That is a compilation strategy for generics, covered in [[Generic Variance and Reified Casts]].
2. **Language existentials.** `any P`, `dyn Trait`, Go interface values: the compiler builds the container for you.
3. **Hand-written erasers.** `AnyIterator`, `AnyHashable`, `AnyView`, `AnyPublisher`, C++'s `std::function` and `std::any`: library types that wrap a generic value behind a non-generic interface, usually with a class box or a function-pointer table. Swift's own doc comment calls `AnyIterator` "a type-erased iterator" ([ExistentialCollection.swift](https://github.com/swiftlang/swift/blob/main/stdlib/public/core/ExistentialCollection.swift)).

---

## ***How We Got Here***

---

*Existential types came from type theory in the 1980s; C++ built erasure by hand in libraries; Rust and Swift added static opaque types around 2018 to 2019 and spent the next seven years filling the gaps.*

```mermaid
timeline
    title Opaque and erased types
    1985 to 1988 : Mitchell and Plotkin, abstract types have existential type
    2011 : C++11 std::function, a library eraser with small-buffer storage
    May 2018 : Rust 1.26 stabilizes impl Trait in argument and return position
    Jun 2018 : Rust 1.27 adds the dyn keyword for trait objects
    Mar 2019 : Swift SE-0244 review, opaque result types ship in Swift 5.1
    2022 : Swift 5.6 adds the any keyword (SE-0335)
         : Swift 5.7 (Sep) adds some parameters, structural opaque types, any Collection<Int>, implicit opening
    Dec 2023 : Rust 1.75 stabilizes async fn and impl Trait in traits
    Oct 2024 : Rust 1.82 stabilizes use<..> precise capturing
    Feb 2025 : Rust 2024 edition captures all in-scope lifetimes by default
    Apr 2025 : Rust 1.86 stabilizes trait object upcasting
    Aug 2026 : Rust next-generation trait solver on nightly, the path to TAIT
    Sep 2026 : Swift 6.4 accepts some P? and any P?
```

- **Theory (1985 to 1988).** Mitchell and Plotkin's SOL gave `pack`/`abstype` and the rule that the representation type may not escape the `abstype`'s scope ([TOPLAS 1988](https://homepages.inf.ed.ac.uk/gdp/publications/Abstract_existential.pdf)). That scoping rule is exactly why Swift and Rust forbid an opened existential's type from leaking out of the expression that opened it.
- **Rust (2018).** 1.26.0 (May 10, 2018): "`impl Trait` is now stable allowing you to have abstract types in returns or in function parameters". 1.27.0 (June 21, 2018) added `dyn Trait` as the spelling for trait objects ([RELEASES.md](https://github.com/rust-lang/rust/blob/main/RELEASES.md)).
- **Swift (2018 to 2019).** Gregor's August 2018 pitch proposed `opaque Collection where _.Element == U`, describing opaque types as a static-type-system feature that clients treat like a resilient value type ([pitch](https://forums.swift.org/t/opaque-result-types/15645/)). It became `some P` in SE-0244, reviewed March 5 to 15, 2019 ([SE-0244 review](https://forums.swift.org/t/se-0244-opaque-result-types/21252)), and shipped in Swift 5.1; public opaque types need the Swift 5.1 runtime, since callers rely on the runtime entry points described below.
- **Swift 5.7 (September 12, 2022)** shipped seven related proposals at once: opaque parameters (SE-0341), `some` nested anywhere in a result type (SE-0328), primary associated types so you can write `some Collection<Int>` (SE-0346), constrained existentials `any Collection<Int>` (SE-0353), implicitly opened existentials (SE-0352), existentials for every protocol including ones with `Self` or associated-type requirements (SE-0309), and availability-dependent underlying types (SE-0360) ([Swift 5.7 release](https://www.swift.org/blog/swift-5.7-released/)).
- **Rust (2023 to 2025).** 1.75.0 (Dec 28, 2023) stabilized `async fn` and return-position `impl Trait` in traits. 1.82.0 (Oct 17, 2024) stabilized `+ use<'lt>` precise capturing (RFC 3617), 1.85.0 (Feb 20, 2025) the 2024 edition with new capture defaults, 1.86.0 (Apr 3, 2025) upcasting `dyn Sub` to `dyn Super`, and 1.87.0 (May 15, 2025) `use<..>` in traits ([RELEASES.md](https://github.com/rust-lang/rust/blob/main/RELEASES.md)).

---

## ***How It Works***

---

*The same surface idea compiles three ways: Swift resolves opaque types through runtime descriptors unless it can see the body, Rust always monomorphizes them, and every existential becomes a container plus indirect calls.*

### Swift Opaque Results in the Type Checker

*An opaque result is a small generic signature attached to the function, plus a substitution map from that signature to the real type. Callers only ever see the signature.*

For each declaration with `some` in its result, the compiler builds an *opaque result generic signature*: the function's own generic parameters, plus one new parameter per `some`, each constrained by what follows the keyword ([Swift generics book §13](https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/opaque-result-types.tex)):

| Declaration | Opaque result generic signature |
|---|---|
| `func someEquatable(_ b: Bool) -> some Equatable` | `<τ_0_0 where τ_0_0: Equatable>` |
| `func fullyOpaquePair() -> (some Any, some Any)` | `<τ_0_0, τ_0_1>` |
| `func someSequenceOfInt() -> some Sequence<Int>` | `<τ_0_0 where τ_0_0: Sequence, τ_0_0.Element == Int>` |
| `func someSequenceOfT<T>(_: T) -> some Sequence<T>` | `<τ_0_0, τ_1_0 where τ_0_0 == τ_1_0.Element, τ_1_0: Sequence>` |

The signature needs no function body, which matters because textual module interfaces omit bodies. Only when type-checking the body in its own file does the compiler infer the *underlying type substitution map*: it collects every `return`, requires them to agree, and checks the result against the signature. So this is rejected:

```swift
func invalidUnderlyingType() -> some Sequence<Int> {
    return ["ab", "ba", "aab"]   // error: τ_0_0.Element == Int becomes String == Int
}
```

and so is returning `[1, 2, 3]` on one branch and `["a"]` on the other, since "the underlying type of an opaque result type cannot change while a program is running". The one exception is availability: SE-0360 lets `if #available(macOS 11, *) { return NewWidget() } else { return OldWidget() }` record one substitution map per availability range, because an availability check never changes during a run.

At the call site the result type is an *opaque archetype*. It behaves like a generic parameter inside a function body: you can call `Sequence` methods on it, project `.Element` (another opaque archetype of the same declaration), and pass it to generic functions. An opaque archetype can even witness an associated type, as in `struct Horses: Sequence { func makeIterator() -> some IteratorProtocol {...} }`, where `Horses.Iterator` *is* that opaque type.

### Swift Opaque Results Across a Resilience Boundary

*When the caller can't see the body, Swift does generics "backwards": instead of the caller passing metadata in, the caller asks the runtime for the callee's hidden metadata.*

For an ordinary generic function the caller passes type metadata and witness tables as hidden arguments (see [[Swift Witness Tables and Resilience]]). For an opaque result the information flows the other way. The callee's module emits an **opaque type descriptor**, a context descriptor whose trailing objects are the mangled names of the underlying types and, after them, accessors for the witness tables of each conformance requirement ([Metadata.h `TargetOpaqueTypeDescriptor`](https://github.com/swiftlang/swift/blob/main/include/swift/ABI/Metadata.h)). Swift's own IR test shows it for `func poo() -> some O { return 0 }`:

```llvm
; opaque type descriptor for String.poo()   (mangled suffix ...QOMQ)
@"$sSS18opaque_result_typeE3pooQryFQOMQ" = constant <{ ... }> <{
    i32 0x2_00c4,                                   ; opaque type context, generic, unique, 2 entries
    @"$s18opaque_result_typeMXM",                   ; parent: the module
    @"symbolic Si",                                 ; underlying type: Int
    @"get_witness_table Si18opaque_result_type1OHpyHC"  ; Int: O conformance
}>
```

(from [test/IRGen/opaque_result_type.swift](https://github.com/swiftlang/swift/blob/main/test/IRGen/opaque_result_type.swift), comments condensed). The mangling grammar gives these their own symbols: `MQ` for the descriptor, `Qr`/`Qo` for references to an opaque result type ([Mangling.rst](https://github.com/swiftlang/swift/blob/main/docs/ABI/Mangling.rst)).

A caller in another module then works like this ([Swift generics book §13.3](https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/opaque-result-types.tex); [GenArchetype.cpp](https://github.com/swiftlang/swift/blob/main/lib/IRGen/GenArchetype.cpp)):

```mermaid
sequenceDiagram
    participant C as Caller (app)
    participant R as Swift runtime
    participant L as Library
    Note over C: print(pick(someSequence2(123)))
    C->>R: swift_getOpaqueTypeMetadata2(descriptor, index 0, [Int metadata])
    R->>L: read underlying type name "Array<τ_0_0>" from descriptor
    R-->>C: metadata for Array<Int>
    Note over C: alloca(metadata.size) for the result buffer
    C->>L: someSequence2(resultBuffer, Int metadata, &123)
    C->>R: swift_getOpaqueTypeConformance2(descriptor, index, [Int metadata])
    R-->>C: witness table for Array<Int>: Sequence
    C->>C: call pick(buffer, metadata, witness table)
```

The caller passes the same generic arguments it used for the call, because the underlying type may depend on them (`someSequence2<T>` returns `[T]`). From then on the opaque value is handled exactly like a value of an unknown generic type: size from metadata, copies through the value witness table, calls through the protocol witness table. IRGen marks the archetype's storage as an indirect, resilient type ("Opaque result types can be private and from a different module. In this case we can't access their type metadata from another module").

The payoff is resilience: as long as the opaque result generic signature stays the same, "the layout of the generated opaque type descriptor remains the same, and binary compatibility with the caller is maintained". A system framework can change `some View`'s underlying type in an OS update and old apps still run. Module interfaces refer to an existing opaque type with a special attribute that only interface files may use, for example `public typealias Iterator = @_opaqueReturnTypeOf("$s5horse6HorsesV12makeIteratorQryF", 0) __`.

### When Swift Sees Through the Opaque Type

*Inside one module the hiding is only a type-checker rule. Code generation substitutes the real type, so most opaque results cost nothing.*

Opaque archetypes are replaced by their underlying types during SIL type lowering, not by a separate optimizer pass, whenever the underlying type substitution map is *visible* from the function being lowered ([Swift generics book §13.3](https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/opaque-result-types.tex)):

- the owner is in another module and is `@inlinable`, or that module was built **without** library evolution; or
- the owner is in a primary file of the current module, and either the current function is not `@inlinable` or the owner is also `@inlinable`.

Whole-module builds make every file primary, so the optimization is "most effective in that case". Two more checks apply. The `@inlinable` rule stops serialized SIL from baking in a non-inlinable function's hidden type, and access control must allow it: if the underlying type mentions a `private struct` from another file, the compiler may know the type but can't name its symbols.

Substitution can loop. `func f2() -> some Any { return [f2()] }` defines a type as `Array` of itself, and in general opaque archetype specialization "is Turing-complete, and it is an undecidable problem if this process terminates". The compiler diagnoses simple cycles while type-checking, gives up with a fatal error past `-max-substitution-depth` (default 500) or `-max-substitution-count` (default 120,000), and with separate compilation a mutual cycle can surface only at run time as infinite recursion in metadata instantiation.

### Swift Existentials - Erasure and Opening

*`any P` is a box. Putting a value in is erasure; using it is opening, which turns the box back into a type the generic machinery can handle for the length of one expression.*

The Swift generics book describes the representations ([§14 Runtime Representation](https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/existential-types.tex)):

| Representation | Used for | Layout |
|---|---|---|
| Opaque existential | `any P`, `any P & Q` in general | 3-word buffer (value inline if it fits and is word-aligned, otherwise a pointer to a copy-on-write heap box) + metadata + one witness table per protocol |
| Class existential | `any P` where `P: AnyObject` | one reference-counted pointer + witness tables; metadata comes from the object's isa pointer |
| Objective-C existential | only `@objc` or marker protocols | one pointer, layout-compatible with Objective-C |
| Error existential | `any Error` | one pointer to an `NSError`-compatible heap object holding value and witness table |
| Existential metatype | `any P.Type` | metadata + witness tables |

**Erasure** is an implicit conversion. `let first: any Shape = circle` records the conformance `Circle: Shape`, and IRGen stores a direct reference to its witness table. `let second: any Shape = shape` with `shape: some Shape` stores the witness table the caller passed in.

**Opening** happens when a method is called on an existential, or when it's passed to a generic parameter (implicit since SE-0352). The type checker creates an *existential archetype* for the payload, types the member with it, then checks that the *erased* result type is a supertype of the *opened* one ([§14 Existential opening restrictions](https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/existential-types.tex)):

```swift
protocol Widget { associatedtype Model: Equatable
                  var model: Model { get }
                  var friends: [Self] { get }
                  func wrapInBox() -> Box<Self> }

func use(_ w: any Widget) {
    _ = w.model       // opened: Model of payload; erased: any Equatable  -> OK
    _ = w.friends     // opened: [payload];        erased: [any Widget]    -> OK, Array is covariant
    _ = w.wrapInBox() // opened: Box<payload>;     erased: Box<any Equatable>... not a supertype -> error
}
```

`Box<T>` is invariant, so the last call is rejected (see [[Generic Variance and Reified Casts]] for why user generics are invariant). Before Swift 5.7, `Widget` couldn't be used as an existential at all; SE-0309 replaced that blanket ban with this per-member rule.

Two SIL optimizations remove existentials when they can. The **concrete existential peephole** forwards a value that is erased and immediately opened, so `init_existential_addr` and `witness_method` vanish and a direct `function_ref` to `Circle.draw()` remains at `-O`. **Existential specialization** rewrites `func takesExistential(_ s: any Shape)` into a thunk that opens `s` and calls a generic `takesExistentialImpl(_ s: some Shape)`, so that after inlining the peephole can remove the box entirely. Both passes, and their Rust, C++, Go and .NET counterparts, are covered in [[Existential Specialization]].

### Rust impl Trait

*Rust's opaque types are checked opaquely and compiled transparently: the type checker sees "some Iterator", the code generator sees the exact iterator.*

In argument position, `impl Trait` "is syntactic sugar for a generic type parameter like `<T: Trait>`, except that the type is anonymous" ([Rust Reference](https://doc.rust-lang.org/reference/types/impl-trait.html)). In return position it is an abstract return type: "the function chooses the return type, and the caller cannot choose", and "each possible return value from the function must resolve to the same concrete type". rustc 1.97 says so directly:

```text
error[E0308]: `if` and `else` have incompatible types
 --> d.rs:2:44
2 |     if b { vec![1, 2].into_iter() } else { (0..3).into_iter() }
  |            ----------------------          ^^^^^^^^^^^^^^^^^^ expected `IntoIter<{integer}>`, found `Range<{integer}>`
help: you could change the return type to be a boxed trait object
1 + fn pick(b: bool) -> Box<dyn Iterator<Item = u32>> {
```

Because Rust compiles generics by [[Monomorphization]], the hidden type is concrete in the binary. Run on rustc 1.97 (edition 2024):

```rust
fn evens(n: u32) -> impl Iterator<Item = u32> { (0..n).filter(|x| x % 2 == 0) }
fn evens_dyn(n: u32) -> Box<dyn Iterator<Item = u32>> { Box::new((0..n).filter(|x| x % 2 == 0)) }
// size_of_val(&evens(10))     == 8 bytes   (the Filter<Range<u32>, closure> itself, stored inline)
// size_of_val(&evens_dyn(10)) == 16 bytes  (heap pointer + vtable pointer)
// type_name_of_val(&evens(10)) == "core::iter::adapters::filter::Filter<core::ops::range::Range<u32>, a::evens::{{closure}}>"
```

**Captures.** A hidden type may mention the function's generic parameters, which affects how long the result may live. Rust 2024 made return-position `impl Trait` capture all in-scope generic parameters, lifetimes included, by default; `use<..>` (stable since 1.82) lists exactly what may be captured ([Edition Guide](https://doc.rust-lang.org/edition-guide/rust-2024/rpit-lifetime-capture.html)):

```rust
fn f_2024(_: &()) -> impl Sized {}            // Rust 2024: same as impl Sized + use<'_>
fn f_2021(_: &()) -> impl Sized + use<> {}    // what Rust 2021 inferred: captures nothing
```

`cargo fix --edition` inserted `use<..>` where the old meaning differed, via the `impl_trait_overcaptures` lint.

**In traits.** Since 1.75, "every `impl Trait` in the return type of an associated function in a trait is desugared to an anonymous associated type" whose value each impl's signature fixes. `async fn` in a trait is the same thing with a hidden `Future` type.

**Naming the type.** Callers still can't *write* the hidden type, which hurts when it must go in a struct field. Type alias impl trait (`type OddIntegers = impl Iterator<Item = u32>;`, its hidden type fixed by "code within the enclosing module") solves this but is still nightly-only ([impl trait initiative](https://rust-lang.github.io/impl-trait-initiative/explainer/tait.html)). [[Naming Opaque Types]] covers TAIT, its associated-type cousin, defining uses and why both wait on the new trait solver.

### Rust dyn Trait and Dyn Compatibility

*A trait object is a fat pointer to the data plus a vtable. Only traits whose every method can be called through a fixed-size vtable slot qualify.*

`&dyn Trait` and `Box<dyn Trait>` are two words: data pointer and vtable pointer (see [[Virtual and Interface Dispatch]] for vtable layouts across languages). Compiling these with rustc 1.97 `-O` as a library:

```rust
pub fn area_static(s: &Sq) -> f64 { generic(s) }       // generic(s: &impl Shape)
pub fn area_dyn(s: &dyn Shape) -> f64 { s.area() }
```

```asm
area_static:                       ; impl Trait path: inlined body of Sq::area
    movsd   xmm0, qword ptr [rdi]
    mulsd   xmm0, xmm0
    ret
area_dyn:                          ; dyn path: tail call through vtable slot 3
    jmp     qword ptr [rsi + 24]   ; rsi = vtable; slots 0..2 hold drop, size, align
```

A trait is **dyn compatible** (formerly "object safe") only if, among other rules, every dispatchable method has no type parameters, uses `Self` only in the receiver, takes `&self`, `&mut self`, `Box<Self>`, `Rc<Self>`, `Arc<Self>` or `Pin<P>` of those, and does "not have an opaque return type", meaning no `async fn` and no `-> impl Trait`. Methods marked `where Self: Sized` are left out of the vtable ([Rust Reference, Dyn compatibility](https://doc.rust-lang.org/reference/items/traits.html)). The opaque-return rule follows from layout: each impl's hidden type has a different size, and a vtable slot needs one signature. rustc 1.97:

```text
error[E0038]: the trait `Source` is not dyn compatible
1 | trait Source { fn items(&self) -> impl Iterator<Item = u32>; }
  |                                   ^^^^^^^^^^^^^^^^^^^^^^^^^ ...because method `items` references an `impl Trait` type in its return type
```

This is why "async traits" and trait objects don't mix today, and why crates box futures by hand ([[Async Functions Through Trait Objects]] covers the workarounds and the 2026 design). Since 1.86, a `&dyn Sub` coerces to `&dyn Super` (trait upcasting), which needs the supertrait's vtable reachable from the subtrait's.

### Hand-Written Erasers

*Before language existentials could express everything, libraries erased types by hand: a non-generic struct holding a generic box. The pattern still appears wherever the built-in existential is too weak or too slow.*

Swift's `AnyIterator<Element>` is the textbook shape ([ExistentialCollection.swift](https://github.com/swiftlang/swift/blob/main/stdlib/public/core/ExistentialCollection.swift)):

```swift
public struct AnyIterator<Element> {
    internal let _box: _AnyIteratorBoxBase<Element>        // abstract class, next() traps
    public init<I: IteratorProtocol>(_ base: I) where I.Element == Element {
        self._box = _IteratorBox(base)                     // final subclass storing `base`
    }
    public func next() -> Element? { return _box.next() }  // class dispatch, non-mutating
}
```

Three consequences fall out of the code. Constructing one allocates a class instance. Every `next()` is a class-method dispatch the optimizer can only remove if it inlines the whole chain. And `next()` is not `mutating`: the state lives in a shared reference, so copies of an `AnyIterator` advance together (this follows from the class box; the doc comment does not spell it out). The box is generic over `Base` but its base class is generic only over `Element`, which is how the wrapper's own type stops mentioning `Base`. `AnyHashable`, `AnySequence` and Combine's `AnyPublisher` follow the same idea.

**`AnyView` has a cost beyond dispatch.** SwiftUI identifies views by their *type structure*, and Apple's WWDC21 "Demystify SwiftUI" talk explains what erasure does to that: with each branch wrapped in `AnyView`, "SwiftUI can't see the conditional structure of my code", it "can sometimes prevent helpful diagnostic errors", and "using AnyView when you don't need to can result in worse performance". The recommended fix is `@ViewBuilder`, which turns `if`/`else` into a typed conditional view ([WWDC21 10022](https://developer.apple.com/videos/play/wwdc2021/10022/)). In a 2023 community benchmark (qualitative, no timings published), a `List` of concrete rows stayed equally fast from 1,000 to 1,000,000 rows while per-row `AnyView` was "significantly slower with 100K and 1000K items"; wrapping the whole list once showed "little to no issues with performance" ([Swift Forums, June 2023](https://forums.swift.org/t/swiftui-and-anyview-performance-benchmarks/65717)). That thread's explanations are hypotheses, not Apple's.

**C++** has no language existentials, so erasure is all library: `std::function`, `std::any`, `std::move_only_function`. Measured with libstdc++ (GCC 13, x86-64): `sizeof(std::function<int(int)>)` is 32 bytes against 8 for a function pointer, and `std::any` is 16. P0792 (`std::function_ref`, for C++26) lists the costs of owning wrappers: they allocate when the target doesn't fit a small internal buffer, they can't be passed in registers, compilers in practice can't inline calls through them, they demand copyable or movable targets, and their type-erased copy and move machinery adds code size. `function_ref` is non-owning, never allocates, and is effectively two pointers (a thunk and a bound argument) ([P0792R7](https://open-std.org/JTC1/SC22/WG21/docs/papers/2022/p0792r7.html)).

### What It Costs - a Measurement

*One small benchmark makes the gap concrete. The number is specific to this loop; the reason behind it is general.*

Summing the even numbers below 200,000,000, three runs each, rustc 1.97 `-O`, one core of an Intel Xeon at 2.1 GHz (December 10, 2026):

| Version | Time per run |
|---|---|
| `evens(n).sum()` with `impl Iterator` | 67 to 70 ms |
| `Box<dyn Iterator>`, `while let Some(x) = it.next()` | 1.96 to 1.97 s |

The `impl` version inlines `filter` and the range into one loop that LLVM can unroll and vectorize. The `dyn` version makes 100 million indirect calls to `next()` that LLVM can't see into, and each returns an `Option<u64>`. The ratio (about 28 times here) is far larger than a single virtual call costs; most of it is lost optimization, which is the general lesson: **erasure's main price is the inlining it prevents.** For iterators specifically, calling an internal-iteration method like `sum()` on the `Box<dyn Iterator>` would dispatch once instead of per item; this run measured the per-item path deliberately.

---

## ***Where It Is Now***

---

*As of December 2026, both languages have the core features and are still working on the edges: naming opaque types, async methods through trait objects, and Swift's switch to explicit `any`.*

**Swift (December 2026)**

- **Swift 6.4** was released in September 2026 ([InfoQ, Sep 27 2026](https://www.infoq.com/news/2026/09/swift-6-4-released/)). It implements SE-0521: `some P?` and `any P?` now mean `(some P)?` and `(any P)?`, where before the parser read `some (P?)` and rejected it. The proposal expects "many more parentheses" if a future mode requires `any`, which is part of its motivation ([SE-0521](https://raw.githubusercontent.com/swiftlang/swift-evolution/main/proposals/0521-improved-optional-opaque-and-any.md)).
- **Mandatory `any` is still off.** In a May 2026 forum thread, Xiaodi Wu quoted the Language Steering Group: `ExistentialAny` will "not be enabled by default in Swift 6", and the source-breaking part of SE-0335 is deferred "to a future language revision". Slava Pestov suggested new projects consider "always enabling ExistentialAny" from the start; John Holdsworth suggested withdrawing the proposal "to avoid confusion" ([Swift Forums, May 2026](https://forums.swift.org/t/status-of-existentialany/86746)).
- **Embedded Swift** restricts existentials because everything must be specialized; [[Swift Witness Tables and Resilience]] tracks what 6.4 allows, and [[Monomorphization]] explains why.

**Rust (December 2026)**

- **Stable:** 1.100.1 (November 27, 2026) is current ([RELEASES.md](https://github.com/rust-lang/rust/blob/main/RELEASES.md)). Stable Rust has argument- and return-position `impl Trait`, `impl Trait` in traits, `use<..>`, and trait upcasting. 1.100.0 also checks dyn compatibility of trait objects "in more places".
- **TAIT and RTN wait on the new solver.** The trait-system team enabled the next-generation trait solver ([[Trait Solving]]) on nightly on August 21, 2026, saying the rewrite of opaque type handling "is why the next-generation trait solver is necessary to stabilize TAIT and RTN" ([Rust Blog](https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/)). Return type notation (`T::method(..): Send`, the fix for "the future returned by this trait method must be `Send`") is implemented on nightly; its 2026 goal says stabilization is "intended to happen late this year", together with TAIT, and an earlier stabilization PR was closed because RTN overlaps unresolved TAIT questions ([2026 goal: RTN](https://goals.rust-lang.org/2026/rtn.html)).
- **`async fn` through `dyn`** is an accepted 2026 to 2027 goal, owned by Jack Huey and Santiago Pastorino. Phase 1 makes dyn compatibility per method, so one incompatible method no longer disqualifies a trait; phase 2 adds async dispatch with the caller choosing whether to box (a nightly `dyn_box!` helper is one candidate). The page is explicit that "the goal for 2026 is only to settle on a *specific design*" ([2026 goal: dyn async](https://goals.rust-lang.org/2026/afidt-box.html)).

**C++.** `std::function_ref` (P0792) is part of C++26, adding a non-owning, non-allocating eraser next to the owning `std::function` and C++23's `std::move_only_function`.

---

## ***Trade-offs & Open Problems***

---

*Choosing between generics, opaque types and existentials is a choice about who knows the type and when. Each choice moves cost between compile time, binary size, run time and API flexibility.*

| | Generic parameter | Opaque type | Language existential | Hand-written eraser |
|---|---|---|---|---|
| Who chooses the type | caller | callee, fixed | each value | each value |
| Heterogeneous collections | no | no | yes | yes |
| Run-time cost | none when specialized | none when visible (always in Rust); metadata calls across Swift library boundaries | container, possible heap box, indirect calls | as existential plus its own box |
| Code size | grows per instantiation | grows like generics | one copy | one copy plus wrapper |
| Hides implementation | no | yes | yes | yes |
| Associated types usable | yes | yes | partly (Swift erases to existentials; Rust needs them fixed in `dyn Trait<Assoc = X>`) | only what the wrapper exposes |
| Changing the hidden type later | n/a | ABI-safe in Swift resilient libraries; API-safe in Rust | always fine | always fine |

**Open problems**

- **Opaque types you can't name.** Rust can't yet put a closure-typed iterator in a struct field without boxing or TAIT; Swift has no source syntax to *refer* to an existing opaque type, only the interface-file-only `@_opaqueReturnTypeOf`. See [[Naming Opaque Types]].
- **Bounds on hidden types.** A caller can't add `Send` to an opaque future it receives from a trait method without return type notation (generic calls get no [[Auto Trait Leakage]]), which is why async trait APIs still lean on boxing or macros.
- **Async methods and trait objects.** Rust's dyn compatibility rules exclude any method with an opaque return (see [[Async Functions Through Trait Objects]]). The 2026 design work centres on making the call site choose the allocation, in line with Rust's "make costs visible" stance.
- **Existentials and invariance.** Swift's opening rule rejects members whose result mentions `Self` inside an invariant generic, like `Box<Self>`; the workaround is to lift the opened value into a local generic function.
- **Migration to explicit `any`.** Mechanical `any` insertion across a large codebase could make existential use look intentional where generics would serve better, which is one reason given for deferring it.
- **Undecidable specialization.** Swift's opaque-type substitution is Turing-complete, so the compiler relies on fixed work limits and can still crash at run time on mutually recursive opaque types across modules.
- **Frameworks that rely on types.** `AnyView` shows that erasure can break more than speed: a framework that diffs by type structure loses identity, animations and diagnostics.

---

## ***Resources***

---

*Theory first, then the Swift and Rust primary sources, then the cost discussions.*

**Theory**

- Mitchell, Plotkin, "Abstract Types Have Existential Type", TOPLAS 10(3), July 1988; earlier POPL 1985 ([PDF](https://homepages.inf.ed.ac.uk/gdp/publications/Abstract_existential.pdf)).

**Swift**

- Pestov, *Compiling Swift Generics*, chapters 13 (opaque result types) and 14 (existential types), in the compiler repository: [opaque-result-types.tex](https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/opaque-result-types.tex), [existential-types.tex](https://github.com/swiftlang/swift/blob/main/docs/Generics/chapters/existential-types.tex). Read from `main` on December 10, 2026.
- Compiler source: [`TargetOpaqueTypeDescriptor` in Metadata.h](https://github.com/swiftlang/swift/blob/main/include/swift/ABI/Metadata.h), [GenArchetype.cpp](https://github.com/swiftlang/swift/blob/main/lib/IRGen/GenArchetype.cpp), [opaque_result_type.swift IR test](https://github.com/swiftlang/swift/blob/main/test/IRGen/opaque_result_type.swift), [Mangling.rst](https://github.com/swiftlang/swift/blob/main/docs/ABI/Mangling.rst), [ExistentialCollection.swift](https://github.com/swiftlang/swift/blob/main/stdlib/public/core/ExistentialCollection.swift).
- Design history: [Gregor's "Opaque result types" pitch (Aug 2018)](https://forums.swift.org/t/opaque-result-types/15645/), [SE-0244 review (Mar 2019)](https://forums.swift.org/t/se-0244-opaque-result-types/21252), [Swift 5.7 release (Sep 2022)](https://www.swift.org/blog/swift-5.7-released/).
- Current: [Status of ExistentialAny (May 2026)](https://forums.swift.org/t/status-of-existentialany/86746), [SE-0521](https://raw.githubusercontent.com/swiftlang/swift-evolution/main/proposals/0521-improved-optional-opaque-and-any.md), [InfoQ on Swift 6.4](https://www.infoq.com/news/2026/09/swift-6-4-released/).
- AnyView: [WWDC21 "Demystify SwiftUI"](https://developer.apple.com/videos/play/wwdc2021/10022/), [SwiftUI and AnyView benchmarks thread (2023)](https://forums.swift.org/t/swiftui-and-anyview-performance-benchmarks/65717).

**Rust**

- The Reference: [impl Trait types](https://doc.rust-lang.org/reference/types/impl-trait.html), [dyn compatibility](https://doc.rust-lang.org/reference/items/traits.html).
- [Edition Guide: RPIT lifetime capture rules](https://doc.rust-lang.org/edition-guide/rust-2024/rpit-lifetime-capture.html); [impl trait initiative: TAIT explainer](https://rust-lang.github.io/impl-trait-initiative/explainer/tait.html).
- [RELEASES.md](https://github.com/rust-lang/rust/blob/main/RELEASES.md) for stabilization dates.
- 2026: [next-generation trait solver on nightly](https://blog.rust-lang.org/2026/08/21/enabling-next-solver-on-nightly/), [RTN goal](https://goals.rust-lang.org/2026/rtn.html), [dyn async trait goal](https://goals.rust-lang.org/2026/afidt-box.html).

**C++**

- [P0792R7, `function_ref`](https://open-std.org/JTC1/SC22/WG21/docs/papers/2022/p0792r7.html): the clearest list of what owning erasers cost.

**Measurements in this note** were run locally on December 10, 2026 with rustc 1.97.0 and GCC 13.3; they show direction and mechanism, not portable numbers.

---

## ***Related Notes***

---

*The machinery opaque types and existentials are built from, and the other ways to compile polymorphism.*

- [[Swift Witness Tables and Resilience]] — Metadata, witness tables and existential containers in detail; opaque descriptors reuse all of it.
- [[Monomorphization]] — Why Rust's `impl Trait` is free and what Embedded Swift gives up.
- [[Virtual and Interface Dispatch]] — Vtables, fat pointers and devirtualization behind `dyn Trait` and `any P` calls.
- [[Generic Variance and Reified Casts]] — Java-style generic erasure, the other meaning of "type erasure", and why `Box<Self>` can't be opened.
- [[Type Systems and Inference]] — Universal and existential quantification in the type checker.
- [[Closure Conversion and Defunctionalization]] — Closures get unnameable types; existentials make closure conversion typable.
- [[Subtype Checking]] — Dynamic casts out of an existential ask the runtime this question.
- [[Calling Conventions and ABIs]] — How fat pointers and indirect results are passed.
- [[Algebraic Data Type Representation]] — An enum of known cases is the closed-world alternative to a trait object.
- [[Existential Specialization]] — How compilers recover the concrete type behind `any P`, `dyn Trait` and `std::function` and delete the box.
- [[Enum Dispatch]] — The closed-world alternative to a trait object in practice: `enum_dispatch`, Swift wrapper enums, sealed and closed hierarchies.
- [[Async Functions Through Trait Objects]] — Why `async fn` and `-> impl Trait` methods can't go through `dyn`, the boxing workarounds, and caller-chosen boxing.
- [[Trait Solving]] — How rustc proves trait bounds, and why the new solver's opaque-type handling changed recursive `impl Trait`.
- [[Naming Opaque Types]] — Giving an opaque type a name: Rust TAIT and ATPIT, defining uses, and Swift's associated-type side door.
- [[Auto Trait Leakage]] — Why Rust's `impl Trait` reveals `Send` and `Sync` from the hidden type while `some P` and `dyn Trait` don't.
- [[ML Module Systems and Abstract Types]] — Signatures, sealing and functors: abstract types as named existentials, and first-class modules as the ML counterpart of `any`/`dyn`.
