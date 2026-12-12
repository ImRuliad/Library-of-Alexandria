---
tags:
  - compilers
  - runtimes
  - swift
  - generics
  - witness-tables
  - existentials
  - resilience
  - library-evolution
  - abi
status: complete
sources:
  - https://forums.swift.org/t/what-are-the-benefits-of-witness-table-over-vtable/78562
  - https://llvm.org:443/devmtg/2017-10/slides/Pestov-McCall-ImplementingGenerics.pdf
  - https://faultlore.com/blah/swift-abi/
  - https://github.com/apple/swift/blob/typelist-existential/docs/ABI/TypeLayout.rst
  - https://fuchsia.googlesource.com/third_party/swift/+/115f7a43e006a33e81039ca67932db42fcb16b64/docs/ABI/TypeMetadata.rst
  - https://fuchsia.googlesource.com/third_party/swift/+/refs/heads/upstream/main/docs/LibraryEvolution.rst
  - https://fuchsia.googlesource.com/third_party/swift/+/a62ebd9650c2de5ce8174d0b16a3894e974235f2/test/IRGen/protocol_resilience.sil
  - https://swift.org/blog/library-evolution/
  - https://swift.org/blog/abi-stability-and-more/
  - https://forums.swift.org/t/pitch-library-evolution-for-stable-abis/23026
  - https://forums.swift.org/t/resilient-dynamic-dispatch-abi-notes-and-mini-proposal/5066
  - https://forums.swift.org/t/swift-abi-stability-manifesto/4987
  - https://forums.swift.org/t/se-0143-dynamic-casting-for-conditional-conformances/7208
  - https://github.com/apple/swift-evolution/blob/main/proposals/0335-existential-any.md
  - https://emergetools.com/blog/posts/SwiftProtocolConformance
  - https://wwdcnotes.com/notes/wwdc22/110363
  - https://forums.swift.org/t/pitch-speed-up-protocol-conformance-checks-on-first-launch-using-bloom-filters/70225
  - https://www.llvm.org/devmtg/2023-10/slides/techtalks/Rexin-CompactValueWitnessesInSwift.pdf
  - https://forums.swift.org/t/accepted-se-0460-explicit-specialization/78583
  - https://forums.swift.org/t/pitch-controlling-function-definition-visibility-in-clients/82372
  - https://forums.swift.org/t/accepted-se-0497-controlling-function-definition-visibility-in-clients/83068
  - https://swift.org/blog/swift-6.3-released/
  - https://forums.swift.org/t/updating-the-embedded-swift-vision/88930
  - https://swift.org/blog/embedded-swift-improvements-coming-in-swift-6.4/
  - https://www.cs.tufts.edu/~nr/cs257/archive/phil-wadler/class.pdf
created: 2026-12-10
updated: 2026-12-11
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Type Metadata|Type Metadata]]
    - [[#Value Witness Tables|Value Witness Tables]]
    - [[#Protocol Witness Tables|Protocol Witness Tables]]
    - [[#Resilience Domains|Resilience Domains]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Compiling One Generic Function for Every Type|Compiling One Generic Function for Every Type]]
    - [[#Associated Types and Witness Table Layout|Associated Types and Witness Table Layout]]
    - [[#Generic Type Metadata Is Built at Run Time|Generic Type Metadata Is Built at Run Time]]
    - [[#Existential Containers|Existential Containers]]
    - [[#Resilient Structs and Enums|Resilient Structs and Enums]]
    - [[#Resilient Protocols and Conformances|Resilient Protocols and Conformances]]
    - [[#Dynamic Casts and Conformance Lookup|Dynamic Casts and Conformance Lookup]]
    - [[#Clawing Speed Back - Specialization and Reabstraction|Clawing Speed Back - Specialization and Reabstraction]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Swift compiles generic code once and passes "how to work with this type" as hidden run-time arguments: type metadata, a value witness table for size and copying, and a protocol witness table per conformance. The same machinery lets Apple change a library's types between OS releases without recompiling apps, at a measurable cost in speed and launch time.*

- **Witness tables are vtables kept beside the value, not inside it.** A class carries its vtable in every instance; a protocol conformance like `Int: P` is a separate global table, so any type, including `Int` and structs, can conform after the fact ([Pestov, Swift Forums 2025](https://forums.swift.org/t/what-are-the-benefits-of-witness-table-over-vtable/78562)).
- **Unspecialized generics take metadata and tables as extra parameters.** `func f<T>(_ t: T)` lowers to something like `f(opaque *result, opaque *t, type *T)`, and copying a `T` is an indirect call through `T`'s value witness table ([Pestov and McCall, LLVM Dev Meeting 2017](https://llvm.org:443/devmtg/2017-10/slides/Pestov-McCall-ImplementingGenerics.pdf)). This is the Haskell dictionary-passing idea extended to layout and memory management.
- **Existentials (`any P`) package a value with its witnesses**: a three-word inline buffer (or a pointer to a heap box), the type's metadata, then one witness table per protocol ([TypeLayout.rst](https://github.com/apple/swift/blob/typelist-existential/docs/ABI/TypeLayout.rst)).
- **Resilience reuses all of this across library boundaries.** With library evolution on, a client does not know a non-`@frozen` struct's size or fields, so it handles even concrete library types the way it handles a generic `T`. Inside the library, layouts are known and code is fast; "Type layouts are always the same on both sides of the resilience boundary!" ([Desires, 2019](https://faultlore.com/blah/swift-abi/)).
- **The visible cost is dynamic lookup.** `as? P` must find a conformance at run time by scanning conformance records; Emerge Tools measured over 100 ms of launch time in large apps in 2021, and Apple moved the work into dyld's precomputed closures on iOS 16 ([Emerge Tools, 2021](https://emergetools.com/blog/posts/SwiftProtocolConformance); [WWDC22 notes](https://wwdcnotes.com/notes/wwdc22/110363)).
- **As of December 2026:** Swift 6.3 (March 2026) added pre-specialization and `@export(implementation)` for ABI-stable libraries; Embedded Swift, which has no unspecialized generics, allows every `any` type from Swift 6.4 but still cannot call a generic function on one.

---

## ***The Problem***

---

*Swift wanted three things at once: protocols that any type can adopt, generic code that need not be copied per type, and system libraries that can change underneath already-shipped apps. Templates and monomorphization give none of the last two.*

Consider a library shipped inside an operating system:

```swift
// In a system framework, version 1
public struct Temperature {          // not @frozen
    public var kelvin: Double
}

public protocol Describable {
    func describe() -> String
}

public func log<T: Describable>(_ items: [T]) { ... }
```

```swift
// In an app compiled against version 1
extension Temperature: Describable {           // retroactive conformance
    public func describe() -> String { "\(self)" }
}
log([Temperature(...)])
```

Three facts make this hard:

| Requirement | Why the usual answers fail |
|---|---|
| The framework may add a field to `Temperature` in version 2 | If the app hard-coded `Temperature`'s size (8 bytes) into its stack frames and arrays, version 2 would corrupt memory. C libraries hide such types behind a heap-allocated pointer, which costs an allocation and indirection every time. |
| The app conforms a framework type to a protocol the framework never heard of | A C++ or Java-style vtable lives inside the object, laid out by whoever defined the class. A struct has no header to put it in, and the app cannot change the framework's layout. |
| `log` is compiled once, inside the framework, before the app existed | [[Monomorphization]] needs the source of `log` at the call site and produces a new copy per type; the OS framework ships one compiled `log` for every app. |

Rust and C++ answer the third row by instantiating templates in the client, which is why neither has a stable ABI for generic APIs ([Desires, 2019](https://faultlore.com/blah/swift-abi/); see [[Calling Conventions and ABIs]]). Swift's 2019 library evolution pitch stated its goal plainly: Swift should be "a good language for libraries with binary compatibility concerns, such as those shipped as part of Apple's OSs" ([Cohen, Swift Forums 2019](https://forums.swift.org/t/pitch-library-evolution-for-stable-abis/23026)).

Swift's answer is to make everything type-dependent a run-time argument, and then work hard to optimize those arguments away wherever the compiler can see across the boundary.

---

## ***Foundations***

---

*Four pieces carry the design: type metadata (one record per type), value witness tables (how to size, copy and destroy a value), protocol witness tables (how a type satisfies a protocol), and the resilience domain (where the compiler is allowed to assume it knows everything).*

### Type Metadata

*Every Swift type has a run-time metadata record that identifies it and points at its value witness table.*

- The record starts with a pointer-sized **kind** field at offset 0. "The value witness table pointer is at offset -1 from the metadata pointer", the word just before it ([TypeMetadata.rst](https://fuchsia.googlesource.com/third_party/swift/+/115f7a43e006a33e81039ca67932db42fcb16b64/docs/ABI/TypeMetadata.rst)).
- For a generic type such as `Pair<T>`, the record holds a **generic argument vector**: metadata for each type argument first, then the witness tables those arguments need, in declaration order.
- Struct metadata then holds a **field offset vector**: each field's byte offset, stored as a pointer-sized integer. This is what lets code that does not know `Pair<T>`'s layout at compile time read its fields.

Metadata for non-generic types is emitted statically; generic instances are created at run time on first use and then reused (see [[#Generic Type Metadata Is Built at Run Time|below]]).

### Value Witness Tables

*A value witness table (VWT) is the per-type table of "value semantics" operations, so code that knows nothing about a type can still store, copy and destroy it.*

The ABI document calls it a "vtable of functions that implement the value semantics of the type" that also "records the size, alignment, stride, and other fundamental properties of the type" ([TypeMetadata.rst](https://fuchsia.googlesource.com/third_party/swift/+/115f7a43e006a33e81039ca67932db42fcb16b64/docs/ABI/TypeMetadata.rst)). Aria Desires put it more bluntly: "the vtable of basic stuff you might want to know about any type" ([2019](https://faultlore.com/blah/swift-abi/)).

| Entry | Plain meaning | C++ analogue |
|---|---|---|
| `size`, `stride`, `alignment` | How many bytes to allocate, how far apart array elements sit | `sizeof`, `alignof` |
| `initializeWithCopy`, `assignWithCopy` | Copy a value (retaining any references inside it) | copy constructor, copy assignment |
| `initializeWithTake`, `assignWithTake` | Move a value | move constructor, move assignment |
| `destroy` | Release what the value owns | destructor |
| extra inhabitants | Unused bit patterns, so `Optional<T>` can store `nil` without an extra tag byte | none built in |

The slides from the team that built it make the C++ comparison directly: "Just like copy ctor, move ctor, dtor, operator= in C++", but "generated by compiler" ([Pestov and McCall, 2017](https://llvm.org:443/devmtg/2017-10/slides/Pestov-McCall-ImplementingGenerics.pdf)). The 2023 "compact value witnesses" work and how VWTs relate to unboxed values are covered in [[Value Types and Flattening]].

### Protocol Witness Tables

*A protocol witness table (PWT) is the run-time form of one conformance, "type X conforms to protocol P": an array of function pointers and links to related tables.*

Slava Pestov's one-paragraph comparison is the clearest statement of the difference from a vtable: "A vtable is a table of function pointers attached to a class instance"; a witness table is the same thing "for a protocol conformance", and "the vtable is always part of the value, while a witness table is separate from the value itself" ([Swift Forums, 2025](https://forums.swift.org/t/what-are-the-benefits-of-witness-table-over-vtable/78562)).

Being separate is what makes retroactive conformance work. An extension like `extension Int: P { func foo() {} }` "will generate a global symbol that stores the witness table for 'Int: P'" in whichever module wrote the extension, and generic callers are simply passed a pointer to it. Rust's trait vtables and Go's itabs (see [[Virtual and Interface Dispatch]]) follow the same idea; Doug Gregor noted in the same thread that the split is largely a matter of naming.

The 2017 slides list three properties worth remembering ([Pestov and McCall](https://llvm.org:443/devmtg/2017-10/slides/Pestov-McCall-ImplementingGenerics.pdf)):

- A PWT is the "Runtime representation of a protocol conformance".
- Lifetime: "Like type metadata: created when needed, live forever".
- Unlike type metadata, witness tables are "not guaranteed to be unique", so runtime code cannot compare table pointers to decide whether two conformances are the same.

**Lineage.** Passing a table of operations as a hidden argument is Wadler and Blott's dictionary-passing translation of Haskell type classes ([1989](https://www.cs.tufts.edu/~nr/cs257/archive/phil-wadler/class.pdf)). Swift's twist is that the "dictionary" also covers layout and memory management via the VWT, because Swift values are unboxed and can be any size. See [[Type Systems and Inference]] and [[Monomorphization]] for where dictionary passing sits among generics strategies.

### Resilience Domains

*A resilience domain is the set of code that is always compiled and shipped together, so the compiler may use private details freely inside it and must treat them as unknown across it.*

Swift's design document defines it as "A grouping for code that will always be recompiled and distributed together, and can thus take advantage of details about a type even if it changes in the future" ([LibraryEvolution.rst](https://fuchsia.googlesource.com/third_party/swift/+/refs/heads/upstream/main/docs/LibraryEvolution.rst)). In practice a domain is one module built with `-enable-library-evolution` (or one app plus its statically linked packages without it).

The key move is that resilience is not a separate mechanism. A client that does not know `Temperature`'s layout treats it exactly like an unknown generic `T`: it asks the metadata for size and fields and calls VWT functions. Unspecialized generics and binary compatibility are one feature, built once.

---

## ***How We Got Here***

---

*Swift's generics design was settled before 1.0 to support separate compilation; the 2017 to 2020 ABI work turned it into a stable binary interface for Apple's OSs, and the years since have been about the cost: launch time, code size, and the modes (Embedded Swift) that cannot afford it.*

```mermaid
timeline
    title Swift witness tables and resilience
    1989 : Wadler and Blott, dictionary passing for type classes
    2017 : ABI Stability Manifesto and resilient dispatch notes
         : Pestov and McCall explain generics lowering at LLVM Dev Meeting
         : SE-0143 dynamic casts for conditional conformances designed
    2019 : Swift 5 ABI stable on Apple platforms
         : Library evolution pitch adds @frozen
         : Aria Desires explains the design to Rust users
    2020 : Library evolution blog post
    2021 : Emerge Tools measures conformance lookups at launch
    2022 : iOS 16 dyld precomputes protocol checks
         : SE-0335 spells existentials as any P
    2023 : Compact value witnesses
    2025 : SE-0460 @specialized and SE-0497 @export accepted
    2026 : Swift 6.3 ships both
         : Embedded Swift allows all any types in 6.4
```

| Period | What changed | Source |
|---|---|---|
| **2017** | Andrew Trick's notes weigh how clients should call methods on resilient classes and protocols: export one entry point per method ("We're forced to export all those symbols in perpetuity"), export vtable offsets, or resolve lazily. John McCall objected to extra indirection because "It adds a load dependency to non-resilient dispatch, which is probably what we should be optimizing for." | [Swift Forums, Feb 2017](https://forums.swift.org/t/resilient-dynamic-dispatch-abi-notes-and-mini-proposal/5066) |
| **2017** | Pestov and McCall present the lowering of generics, witness tables and abstraction patterns at the LLVM Developers' Meeting. | [Slides](https://llvm.org:443/devmtg/2017-10/slides/Pestov-McCall-ImplementingGenerics.pdf) |
| **Dec 2017** | Doug Gregor: "Right now, dynamic casting that queries a conditional conformance will always fail." His design stores the mangled conditional requirements in each conformance record so the runtime can check them and build the witness table. | [SE-0143 thread](https://forums.swift.org/t/se-0143-dynamic-casting-for-conditional-conformances/7208) |
| **Feb 2019** | Swift 5 declares the ABI stable on Apple platforms; the runtime moves into the OS, "like the Objective-C runtime". Module stability and library evolution are still in progress. | [Rose, Swift.org](https://swift.org/blog/abi-stability-and-more/) |
| **Apr 2019** | Ben Cohen pitches `-enable-library-evolution` and `@frozen`; resilient types' size and layout "can only be determined at runtime". | [Swift Forums](https://forums.swift.org/t/pitch-library-evolution-for-stable-abis/23026) |
| **Feb 2020** | Pestov's Swift.org post documents library evolution, `@frozen` and `@inlinable` for framework authors. | [Swift.org](https://swift.org/blog/library-evolution/) |
| **2021 to 2024** | Launch-time cost of conformance lookups becomes visible in big apps; iOS 15 and 16 add dyld-level caching; a 2024 pitch proposes bloom filters. | [Emerge](https://emergetools.com/blog/posts/SwiftProtocolConformance), [WWDC22 notes](https://wwdcnotes.com/notes/wwdc22/110363), [pitch](https://forums.swift.org/t/pitch-speed-up-protocol-conformance-checks-on-first-launch-using-bloom-filters/70225) |
| **2025 to 2026** | Explicit specialization and visibility controls for ABI-stable libraries; Embedded Swift gains existentials. | See [[#Where It Is Now|Where It Is Now]] |

---

## ***How It Works***

---

*The pieces compose: generic functions receive metadata and witness tables, witness tables point at other witness tables for associated types, generic metadata is instantiated lazily, existentials bundle a value with its witnesses, and resilience routes library types through the same paths.*

### Compiling One Generic Function for Every Type

*An unspecialized generic function receives one hidden metadata argument per type parameter and one witness table per protocol requirement, and does every type-dependent operation through them.*

Swift's ability to "compile a generic function into a single implementation that can handle every substitution dynamically" is the core of the design ([Desires, 2019](https://faultlore.com/blah/swift-abi/)). A small example, with a C-like sketch of the lowering in the style of the 2017 slides (illustrative, not exact compiler output):

```swift
protocol Shape { func area() -> Double }

func bigger<T: Shape>(_ a: T, _ b: T) -> T {
    a.area() >= b.area() ? a : b
}
```

```c
// T's metadata and the "T: Shape" witness table become extra parameters.
// Values of type T are passed and returned indirectly, by address.
void bigger(opaque *result, opaque *a, opaque *b,
            type *T, ShapeWT *T_is_Shape) {
  double x = T_is_Shape->area(a, T, T_is_Shape);   // witness-table call
  double y = T_is_Shape->area(b, T, T_is_Shape);
  opaque *winner = (x >= y) ? a : b;
  T->vwt->initializeWithCopy(result, winner, T);   // copy via value witness
}
```

The slides show the same pattern: `void f(opaque *result, opaque *t, type *T)` with a copy written as `T->vwt->copy_init(copy, t, T);`, and constrained generics receiving tables like `CollectionWT *C_is_Collection` ([Pestov and McCall](https://llvm.org:443/devmtg/2017-10/slides/Pestov-McCall-ImplementingGenerics.pdf)). Each call passes "a reference to the 'Int: P' witness table" when the argument is an `Int` ([Pestov, 2025](https://forums.swift.org/t/what-are-the-benefits-of-witness-table-over-vtable/78562)).

Two consequences follow:

- **One table per call, not per value.** Because the caller passes one `T` and one table, `[T]` is homogeneous: every element shares the same witnesses. Contrast `[any Shape]`, where each element carries its own (below).
- **Local variables of unknown size** are allocated using the metadata, as in the slides' `opaque *l = alloca(Element->vwt->size);`.

The runtime also cheapens common cases: "We dynamically detect generic type instantiations which are trivial (POD)" and give them simple witnesses ([slides](https://llvm.org:443/devmtg/2017-10/slides/Pestov-McCall-ImplementingGenerics.pdf)).

### Associated Types and Witness Table Layout

*A witness table holds more than methods: accessor functions for associated types, links to base-protocol tables, and accessors for the associated types' own conformances.*

The 2017 slides give the shape of the `Collection` witness table ([Pestov and McCall](https://llvm.org:443/devmtg/2017-10/slides/Pestov-McCall-ImplementingGenerics.pdf)):

```c
struct CollectionWT {
  SequenceWT *Self_is_Sequence;                              // base conformance
  type *(*SubSequence)(type *Self, CollectionWT *wt);        // associated type
  CollectionWT *(*SubSequence_is_Collection)(...);           // associated conformance
  Int (*startIndex)(opaque *self, type *Self, ...);          // requirement
  ...
};
```

Finding `C.Element` inside a generic function on `C: Collection` is a short chain: follow the base conformance to the `Sequence` table, then call its accessor, `type *Element = C_is_Sequence->Element(C, C_is_Sequence);`. Each associated type is reached through an accessor function that takes `Self`'s metadata and the witness table, rather than stored as a plain pointer.

```mermaid
flowchart LR
    C["C's metadata"] --> F["bigger&lt;C&gt;(...)"]
    WT["C: Collection<br/>witness table"] --> F
    WT --> SEQ["C: Sequence<br/>witness table"]
    SEQ -->|"Element accessor"| EL["C.Element metadata"]
    EL --> VWT["value witness table:<br/>size, copy, destroy"]
```

### Generic Type Metadata Is Built at Run Time

*A generic type's metadata, including its field offsets, is instantiated from a compiler-emitted pattern the first time a particular argument list is used.*

For `struct Pair<T> { var first: T; var second: T }`, the compiler cannot know where `second` starts until it knows `T`. The slides spell it out: the runtime builds `type *PairOfT = get_generic_metadata(&Pair_pattern, T);` and you "Must instantiate Pair<T> to compute field offsets" ([Pestov and McCall](https://llvm.org:443/devmtg/2017-10/slides/Pestov-McCall-ImplementingGenerics.pdf)). Code then reads `second` at `base + PairOfT->fieldOffsets[1]`.

Concretely, for `T = Int8` the offsets are 0 and 1; for `T = Double` they are 0 and 8. Specialized code knows these constants; unspecialized code looks them up.

### Existential Containers

*An existential (`any P`) is a fixed-size box: room for a small value inline, the dynamic type's metadata, and one witness table per protocol in the composition.*

Swift's layout document ([TypeLayout.rst](https://github.com/apple/swift/blob/typelist-existential/docs/ABI/TypeLayout.rst)):

```c
struct OpaqueExistentialContainer {         // any P, any P & Q
  void *fixedSizeBuffer[3];
  Metadata *type;
  WitnessTable *witnessTables[NUM_WITNESS_TABLES];
};

struct ClassExistentialContainer {          // any P where P: AnyObject
  HeapObject *value;
  WitnessTable *witnessTables[NUM_WITNESS_TABLES];
};
```

- **Inline or boxed.** The buffer, "three pointers in size and pointer-aligned", either "directly contains the value, if its size and alignment are both less than or equal to the fixed-size buffer's, or contains a pointer to a side allocation owned by the existential container." On a 64-bit target that is 24 bytes: a `CGPoint` fits, a struct of four `Double`s goes to the heap.
- **Class-bound protocols skip the metadata word** because class instances "always have a reference to their own type metadata". With no witness tables, the container is one pointer, ABI-compatible with Objective-C `id`.
- **A class instance is a special case of the same idea.** Pestov: "An existential type is then just a value together with a witness table", and "A class instance in Swift is just a special kind of existential type" ([Swift Forums, 2025](https://forums.swift.org/t/what-are-the-benefits-of-witness-table-over-vtable/78562)).

| `[any Shape]` (existentials) | `[T] where T: Shape` (generic) |
|---|---|
| Each element is 40 bytes (24-byte buffer, metadata, one table) | Each element is `T`'s own stride |
| Elements may have different types | All elements share one type |
| Large values are boxed one by one | No boxing |
| Each call loads the element's own witness table | One table for the whole call |

Passing an existential to a generic function "opens" it: the compiler passes the stored metadata and witness table as the `T` and `T: P` arguments. That is why Embedded Swift, which compiles generics only by specialization, cannot do it (see [[#Where It Is Now|Where It Is Now]]).

SE-0335 introduced the `any` spelling to make the cost explicit: "existential types require dynamic memory unless the value is small enough to fit within an inline 3-word buffer", and code using them "incurs pointer indirection and dynamic method dispatch that cannot be optimized away". Its authors also observed that "the need for the dynamism they provided is relatively rare compared to the need for generics" ([SE-0335](https://github.com/apple/swift-evolution/blob/main/proposals/0335-existential-any.md)).

### Resilient Structs and Enums

*With library evolution on, a client treats a non-frozen library type as having unknown size and fields, exactly like a generic parameter; `@frozen` publishes the layout and makes it permanent.*

When a framework is built with `-enable-library-evolution` (Xcode's `BUILD_LIBRARY_FOR_DISTRIBUTION`, which also emits a textual `.swiftinterface`), its public structs and enums are **resilient** by default ([Pestov, Swift.org 2020](https://swift.org/blog/library-evolution/)). What changes for a client:

| Operation on library type `Temperature` | Client in the same resilience domain | Client across the boundary |
|---|---|---|
| Allocate a local | Fixed-size stack slot | Size from metadata, then a dynamic stack allocation |
| Copy | Inline `memcpy` or field-by-field retain | Call `initializeWithCopy` through the VWT |
| Read `kelvin` | Load at a constant offset | Call a getter exported by the library |
| Pass as an argument | Direct, in registers if small | Indirectly, by address |

Inside the framework none of this applies; the framework's own code sees concrete layouts. Hence "Type layouts are always the same on both sides of the resilience boundary!": both sides agree on the bytes, only the client is denied the knowledge ([Desires, 2019](https://faultlore.com/blah/swift-abi/)).

What a library may change without breaking binaries ([LibraryEvolution.rst](https://fuchsia.googlesource.com/third_party/swift/+/refs/heads/upstream/main/docs/LibraryEvolution.rst); [Swift.org](https://swift.org/blog/library-evolution/)):

| Change | Resilient (default) | `@frozen` |
|---|---|---|
| Add or reorder stored properties of a struct | Allowed | Breaks binaries |
| Add an enum case | Allowed; clients must `switch` with `@unknown default` | Breaks binaries |
| Reorder enum cases | Allowed | Breaks binaries |
| Add or remove `@frozen` itself | Breaks binaries | Breaks binaries |
| Change a function's parameter or return types | Breaks binaries | Breaks binaries |

`@inlinable` is the function-level counterpart: it makes a body "available to clients as part of the module's public interface", but "Clients are not required to inline a function marked @inlinable", and its body may reference only public or `@usableFromInline` declarations, so it can never leak private layout ([LibraryEvolution.rst](https://fuchsia.googlesource.com/third_party/swift/+/refs/heads/upstream/main/docs/LibraryEvolution.rst)).

### Resilient Protocols and Conformances

*A resilient protocol can gain requirements with defaults, so a conformance compiled against version 1 has a witness table that is completed at run time, from a template plus the protocol's default witness table.*

The rules: "A new associated type requirement may be added as long as it has a default", and a new non-type requirement may be added "as long as it has an unconstrained default implementation in a protocol extension of the protocol itself"; all members may be reordered ([LibraryEvolution.rst](https://fuchsia.googlesource.com/third_party/swift/+/refs/heads/upstream/main/docs/LibraryEvolution.rst)).

That breaks the assumption that a witness table is a fixed array laid out by whoever wrote the conformance. Swift's compiler test for protocol resilience shows the replacement mechanism ([protocol_resilience.sil](https://fuchsia.googlesource.com/third_party/swift/+/a62ebd9650c2de5ce8174d0b16a3894e974235f2/test/IRGen/protocol_resilience.sil)):

1. **The protocol owns a default witness table.** The protocol's descriptor records, per requirement, either nothing or a relative pointer to its default implementation.
2. **The conformance ships a template and a list of the witnesses it provides,** keyed by requirement descriptor rather than by slot number.
3. **Clients get the table from an accessor.** For a conformance to a protocol in another resilience domain, the generated code is commented `// Resilient conformance -- must call a runtime function`: a caching accessor calls `swift_getGenericWitnessTable` once, which lays the table out for the protocol as it exists at run time, filling gaps from defaults, and stores the result atomically. A conformance inside the domain is marked `// Fragile conformance -- no runtime calls needed` and returns a static table.

Calls to requirements of a resilient protocol from outside its module also cannot assume slot numbers. The Swift.org post describes protocol witness tables as instantiated at run time and requirement calls going through **dispatch thunks**, small functions exported by the library that know the real layout ([Swift.org](https://swift.org/blog/library-evolution/)); this is the "single per-method entry point" option from Trick's 2017 notes ([Swift Forums](https://forums.swift.org/t/resilient-dynamic-dispatch-abi-notes-and-mini-proposal/5066)).

```mermaid
sequenceDiagram
    participant App as App code
    participant Acc as Conformance accessor
    participant RT as Swift runtime
    participant Lib as Library dispatch thunk
    App->>Acc: need "Temperature: Describable" table
    Acc->>RT: first call: swift_getGenericWitnessTable(template)
    RT-->>Acc: table laid out for the protocol's current version, defaults filled
    Acc-->>App: cached table pointer
    App->>Lib: describe(value, T, table)
    Lib->>Lib: load the right slot, call the witness
```

### Dynamic Casts and Conformance Lookup

*`as? P` cannot be answered from a hierarchy, because conformances live in whichever module declared them; the runtime searches every loaded image's conformance records, then caches the answer.*

Class casts in Swift are ancestor checks like those in [[Subtype Checking]]. Protocol casts are different: the conformance `Int: P` might be declared in any loaded module, so "Protocol conformance records are emitted into their own section", each naming a protocol descriptor, a type and a witness table (or accessor), and the runtime scans them "in response to a `swift_conformsToProtocol()` query" ([TypeMetadata.rst](https://fuchsia.googlesource.com/third_party/swift/+/115f7a43e006a33e81039ca67932db42fcb16b64/docs/ABI/TypeMetadata.rst)).

Emerge Tools' 2021 investigation describes the path on Apple platforms and measured it ([Martin, Emerge Tools](https://emergetools.com/blog/posts/SwiftProtocolConformance)):

- Order of lookup: a dyld-managed cache (from iOS 15), then the runtime's own concurrent hash map (from Swift 5.4), then a full scan of the `__swift5_proto` section. A scan is linear: "a single conformance lookup is O(n) and looking up every possible conformance is O(n^2)".
- The cache key is the exact type and protocol pair, so a check of the same protocol on a new type is a miss.
- Triggers include `as?`/`as!` to a protocol type, instantiating generic metadata whose parameters are constrained, decoding, and string interpolation.

| Case (iPhone 7, iOS 15.1, test app with 100k conformances) | Time |
|---|---|
| First check (pages in metadata) | about 20 ms |
| Cache miss | about 3.8 ms |
| Negative answer | 0.9 ms |
| Cache hit | about 0.0004 ms |
| Real apps (Uber, DoorDash, Grab), at launch | "Consistently over 100ms" |

Conditional conformances complicate the lookup: a record for `Array: P where Element: P` must check the condition by looking up `Element: P`, and the resulting table must carry the condition's own witness tables, because "this accessor also needs to be passed the witness tables for any conditional requirements" ([Gregor, SE-0143 thread](https://forums.swift.org/t/se-0143-dynamic-casting-for-conditional-conformances/7208)).

Apple's main fix moved work out of launch: from iOS 16, tvOS 16 and watchOS 9, protocol checks "are pre-computed as part of the dyld closure for the app executable and any dylib it uses at launch", and this applies to existing apps ([WWDC22 session 110363 notes](https://wwdcnotes.com/notes/wwdc22/110363)). In a 2024 pitch, an engineer whose app had "100,000+ protocol conformance records" wrote that "Swift does a linear search whenever it needs to create type metadata for a type", and proposed bloom filters; Joe Groff suggested per-protocol tables or sorted records, and on removing dead conformances said "Not currently, though that is a code size optimization that we've long wanted to do" ([Swift Forums, Feb 2024](https://forums.swift.org/t/pitch-speed-up-protocol-conformance-checks-on-first-launch-using-bloom-filters/70225)). The thread shows no merged change.

### Clawing Speed Back - Specialization and Reabstraction

*Everything above is the fallback. When the optimizer can see both the generic body and the concrete type, it specializes and passes nothing; reabstraction thunks bridge the two worlds.*

- **Specialization.** "Generic code can be specialized as an optimization", and the "Optimizer generates specializations when source is available"; a fully specialized call avoids "passing type metadata, looking up field offsets, etc." ([Pestov and McCall](https://llvm.org:443/devmtg/2017-10/slides/Pestov-McCall-ImplementingGenerics.pdf)). Across modules, that means `@inlinable`. See [[Monomorphization]] for the selective-specialization family this belongs to.
- **Devirtualization of witness calls.** Once `T` is known, the witness table is a constant and the call becomes direct, the protocol version of the class devirtualization in [[Virtual and Interface Dispatch]].
- **Reabstraction.** A closure `(Int) -> Int` passed where a generic `(T) -> U` is expected must change convention, from integers in registers to values by address. Swift wraps it in a reabstraction thunk, which Desires describes as code that will "wrap a function with the wrong ABI in a function with the right one" ([2019](https://faultlore.com/blah/swift-abi/)); the 2017 slides give the shape `void thunk(Int *ret, Int *arg, void *thunk_ctxt)`. The rule behind it: "Multi-representation types substituted for generic parameters use most general representation."

The trade-off is stated plainly by both the designers and outside readers: "A polymorphic implementation can't be inlined or optimized as well as a monomorphic one (without a JIT)" ([Desires, 2019](https://faultlore.com/blah/swift-abi/)). Swift chose that cost at ABI boundaries in return for code size and binary compatibility, and pays it only where the optimizer cannot see through.

---

## ***Where It Is Now***

---

*As of December 2026, the machinery is stable and the work is at the edges: giving ABI-stable libraries finer control over what clients may specialize or inline, cutting the metadata that dynamic features need, and making Embedded Swift handle existentials without unspecialized generics.*

- **Explicit specialization (Swift 6.3, March 2026).** SE-0460 was accepted on March 17, 2025, and Swift 6.3 ships the attribute that pre-builds copies of a generic function for chosen types ([acceptance](https://forums.swift.org/t/accepted-se-0460-explicit-specialization/78583); [Swift 6.3 release](https://swift.org/blog/swift-6.3-released/)). Details and the callee-side redispatch check are in [[Monomorphization]].
- **`@export` for function bodies (Swift 6.3).** SE-0497 was accepted on November 6, 2025 ([acceptance](https://forums.swift.org/t/accepted-se-0497-controlling-function-definition-visibility-in-clients/83068)). Doug Gregor's pitch formalizes the underscored `@_alwaysEmitIntoClient` and `@_neverEmitIntoClient`, after discussions that "discussed cases where treating everything as inlinable everywhere causes problems" ([pitch, Sep 2025](https://forums.swift.org/t/pitch-controlling-function-definition-visibility-in-clients/82372)). The Swift 6.3 announcement describes `@export(implementation)` as exposing a function's implementation from an ABI-stable library so clients can optimize it ([Swift.org, Mar 24, 2026](https://swift.org/blog/swift-6.3-released/)). Gregor also floated eventually deprecating `@inlinable` in favour of the new spelling.
- **Embedded Swift and existentials (Aug 2026).** Embedded Swift has no unspecialized generics, so it cannot use witness-table-based generic code at all. The vision update of August 11, 2026 says "existentials are permitted, and generate type metadata to support them", but "that type metadata is minimal and only emitted for those types that are placed inside an existential", and the remaining limits "all stem from the lack of unspecialized generics" ([Gregor, Swift Forums](https://forums.swift.org/t/updating-the-embedded-swift-vision/88930)). The Swift 6.4 post (Aug 20, 2026) adds: "Now, all `any` types are available in Embedded Swift, including `Any` itself", where before only `AnyObject`-constrained ones were; but "Specifically, a generic function cannot be called on an `any` type", because opening it would need the unspecialized code path ([Swift.org](https://swift.org/blog/embedded-swift-improvements-coming-in-swift-6.4/)).
- **Value witnesses.** Compact value witnesses (2023) replaced much per-type witness code with layout strings interpreted at run time, reporting about 10% code size reductions ([Rexin](https://www.llvm.org/devmtg/2023-10/slides/techtalks/Rexin-CompactValueWitnessesInSwift.pdf)); see [[Value Types and Flattening]].
- **Platforms.** Binary compatibility across compiler versions is guaranteed on Apple platforms; elsewhere, library evolution and module interfaces work only when every binary uses the same compiler ([Swift.org, 2020](https://swift.org/blog/library-evolution/)). Swift 6.3 shipped the first official Swift SDK for Android ([Swift.org](https://swift.org/blog/swift-6.3-released/)); I found no 2026 announcement of a stable ABI on Linux, Windows or Android.
- **Conformance lookup.** dyld's precomputed closures (iOS 16 and later) remain Apple's fix for launch-time lookups; the 2024 bloom-filter pitch did not lead to a merged change that I could find.

---

## ***Trade-offs & Open Problems***

---

*Swift bought separate compilation, retroactive conformance and a stable OS ABI with indirection. The open questions are how much of that indirection can be removed without giving back what it bought.*

| Choice | What it buys | What it costs |
|---|---|---|
| Witness tables outside the value | Retroactive conformance for structs, enums and built-in types | A table must be found or passed for every generic use; `as? P` needs a global search |
| One compiled body per generic function | Small binaries, generic APIs in OS libraries | Indirect calls even for copy and destroy; values of unknown size passed by address |
| Resilient layouts | Fields and cases can be added between OS releases | Clients call getters, size values at run time and cannot keep library structs in registers |
| `@frozen` / `@inlinable` | Client-side speed back | The published layout or body is a promise for the life of the ABI; adding or removing `@frozen` is itself a break |
| Runtime-instantiated metadata and tables | Generic types and conformances that need no client recompilation | First-use instantiation cost and launch-time work |

Open problems:

- **Conformance lookup scales with the app.** Records are emitted per image and scanned linearly; dead conformances are not stripped, per Joe Groff in 2024 ([Swift Forums](https://forums.swift.org/t/pitch-speed-up-protocol-conformance-checks-on-first-launch-using-bloom-filters/70225)). Precomputation helps only for images known at install time.
- **Witness tables are not unique.** Because they are "not guaranteed to be unique" ([slides](https://llvm.org:443/devmtg/2017-10/slides/Pestov-McCall-ImplementingGenerics.pdf)), identity tests must compare descriptors, not table pointers.
- **Resilience cost is hard to see.** Library evolution has no source-level marker beyond `@frozen` and `@unknown default`; the cost shows up as getters, indirect passing and VWT calls in profiles. The 2019 pitch noted the manual C alternative (a heap-allocated "impl" object) is worse ([Cohen](https://forums.swift.org/t/pitch-library-evolution-for-stable-abis/23026)).
- **Existentials vs generics.** SE-0335 made `any` explicit to steer users toward generics, but heterogeneous collections still need existentials, and in Embedded Swift an existential cannot flow into generic code at all.
- **Which body belongs in the interface.** `@inlinable` exposes a body forever; SE-0497's `@export` splits "emit a symbol" from "expose the implementation", but the right default for libraries is still argued, with some preferring to leave ABI policy to the build system ([pitch thread](https://forums.swift.org/t/pitch-controlling-function-definition-visibility-in-clients/82372)).
- **Other languages.** Rust's trait objects and `crabi`, C++ templates and .NET's JIT-time instantiation each pick a different point on this trade-off; the cross-language picture is planned for [[Library Evolution and Resilient ABIs]].

---

## ***Resources***

---

*Swift's own design documents and the 2017 talk first, then outside explanations and measurements.*

**Design and implementation**

- Pestov and McCall, "Implementing Swift Generics", LLVM Developers' Meeting 2017 ([slides](https://llvm.org:443/devmtg/2017-10/slides/Pestov-McCall-ImplementingGenerics.pdf)).
- Swift ABI docs: [TypeLayout.rst](https://github.com/apple/swift/blob/typelist-existential/docs/ABI/TypeLayout.rst) (existential containers), [TypeMetadata.rst](https://fuchsia.googlesource.com/third_party/swift/+/115f7a43e006a33e81039ca67932db42fcb16b64/docs/ABI/TypeMetadata.rst) (metadata, VWT, conformance records; an older snapshot).
- [LibraryEvolution.rst](https://fuchsia.googlesource.com/third_party/swift/+/refs/heads/upstream/main/docs/LibraryEvolution.rst): resilience domains and the allowed changes.
- Compiler test [protocol_resilience.sil](https://fuchsia.googlesource.com/third_party/swift/+/a62ebd9650c2de5ce8174d0b16a3894e974235f2/test/IRGen/protocol_resilience.sil): default witness tables and resilient conformance accessors.
- Trick, McCall, Groff, "Resilient dynamic dispatch ABI notes" ([Swift Forums, 2017](https://forums.swift.org/t/resilient-dynamic-dispatch-abi-notes-and-mini-proposal/5066)).
- Gregor, "Dynamic casting for conditional conformances" ([Swift Forums, 2017](https://forums.swift.org/t/se-0143-dynamic-casting-for-conditional-conformances/7208)).
- Pestov, "What are the benefits of witness table over vtable?" ([Swift Forums](https://forums.swift.org/t/what-are-the-benefits-of-witness-table-over-vtable/78562)).

**Library evolution and ABI**

- [Swift ABI Stability Manifesto](https://forums.swift.org/t/swift-abi-stability-manifesto/4987) (2017).
- Rose, "ABI Stability and More" ([Swift.org, 2019](https://swift.org/blog/abi-stability-and-more/)); Cohen, "Library Evolution for Stable ABIs" pitch ([2019](https://forums.swift.org/t/pitch-library-evolution-for-stable-abis/23026)); Pestov, "Library Evolution in Swift" ([Swift.org, 2020](https://swift.org/blog/library-evolution/)).
- [SE-0335: Introduce existential `any`](https://github.com/apple/swift-evolution/blob/main/proposals/0335-existential-any.md); [SE-0460 acceptance](https://forums.swift.org/t/accepted-se-0460-explicit-specialization/78583); [SE-0497 pitch](https://forums.swift.org/t/pitch-controlling-function-definition-visibility-in-clients/82372) and [acceptance](https://forums.swift.org/t/accepted-se-0497-controlling-function-definition-visibility-in-clients/83068).
- [Swift 6.3 Released](https://swift.org/blog/swift-6.3-released/); [Updating the Embedded Swift vision](https://forums.swift.org/t/updating-the-embedded-swift-vision/88930); [Embedded Swift improvements coming in Swift 6.4](https://swift.org/blog/embedded-swift-improvements-coming-in-swift-6.4/).

**Explainers and measurements**

- Aria Desires, "How Swift Achieved Dynamic Linking Where Rust Couldn't" ([Faultlore, 2019](https://faultlore.com/blah/swift-abi/)): the best outside explanation of resilience.
- Noah Martin, "The Surprising Cost of Protocol Conformances in Swift" ([Emerge Tools, 2021](https://emergetools.com/blog/posts/SwiftProtocolConformance)).
- WWDC22 "Improve app size and runtime performance" ([community notes](https://wwdcnotes.com/notes/wwdc22/110363)).
- Bloom filter pitch for conformance lookup ([Swift Forums, 2024](https://forums.swift.org/t/pitch-speed-up-protocol-conformance-checks-on-first-launch-using-bloom-filters/70225)).
- Rexin, "Compact Value Witnesses in Swift" ([LLVM Dev Meeting 2023](https://www.llvm.org/devmtg/2023-10/slides/techtalks/Rexin-CompactValueWitnessesInSwift.pdf)).
- Wadler and Blott, "How to make ad-hoc polymorphism less ad hoc" ([POPL 1989](https://www.cs.tufts.edu/~nr/cs257/archive/phil-wadler/class.pdf)).

---

## ***Related Notes***

---

*Where witness tables meet dispatch, generics strategies, layout and the ABI.*

- [[Algebraic Data Type Representation]] — Swift's frozen enum layout rules: extra inhabitants, spare bits and added tag bits.
- [[Virtual and Interface Dispatch]] — Vtables, itables, Go itabs and Rust trait objects; witness tables are Swift's version kept beside the value.
- [[Monomorphization]] — The opposite strategy, and Swift's selective specialization and `@specialized`.
- [[Value Types and Flattening]] — Value witness tables, compact value witnesses and the existential inline buffer as a boxing boundary.
- [[Subtype Checking]] — Class casts as ancestor tests; protocol casts here need a global conformance search instead.
- [[Calling Conventions and ABIs]] — `swiftcc`, Swift's stable ABI on Apple platforms, and Rust's and Go's choices.
- [[Type Systems and Inference]] — Protocols, associated types and dictionary passing as a generics strategy.
- [[Linking and LTO]] — Where conformance records and dead-code stripping meet, and why records are hard to sort or prune.
- [[Inline Caches and Code Patching]] — Per-site caching, the dynamic-language cousin of caching witness table accessors.
- [[Reference Counting and Reuse]] — What the copy and destroy witnesses do for reference-holding values.
- [[Closed-World AOT Compilation]] — The opposite assumption: a whole program with no unknown clients, where all of this can be resolved statically.
- [[Library Evolution and Resilient ABIs]] — Planned: shipping compiled generic libraries across Swift, .NET, Rust and C++.
- [[Generic Variance and Reified Casts]] — Casts against generic types on the JVM and .NET.
- [[Opaque Result Types and Type Erasure]] — `some P` versus `any P`: opaque type descriptors that keep a result's type hidden across the resilience boundary, and hand-written erasers like `AnyIterator`.
- [[Existential Specialization]] — The SIL passes that turn an existential back into its concrete type and hand it to the generic specializer.
- [[Async Functions Through Trait Objects]] — Rust's open problem that Swift's async function pointers, which carry their frame size, sidestep.
- [[Trait Solving]] — Compile-time conformance lookup, coherence and the Requirement Machine, compared with rustc and GHC.
- [[Runtime Type Metadata and Reflection]] — How Swift's metadata and `Mirror` compare with C++ RTTI, HotSpot, .NET, Go and Rust, and what stripping reflection metadata costs.
- [[Dynamic Stack Allocation and Stack Probes]] — What metadata-sized `alloca`s cost and how compilers keep runtime-sized frames from skipping the guard page.
