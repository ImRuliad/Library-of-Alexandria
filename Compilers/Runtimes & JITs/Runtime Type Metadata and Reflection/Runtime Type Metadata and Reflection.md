---
tags:
  - compilers
  - runtimes
  - type-metadata
  - reflection
  - rtti
  - swift
  - dotnet
  - go
  - rust
  - cpp
  - java
  - binary-size
status: complete
sources:
  - https://itanium-cxx-abi.github.io/cxx-abi/abi.html
  - https://itanium-cxx-abi.github.io/cxx-abi/cxx-abi-dev/archives/1999-October/000297.html
  - https://gcc.gnu.org/onlinedocs/gcc/C_002b_002b-Dialect-Options.html
  - https://llvm.org/docs/HowToSetUpLLVMStyleRTTI.html
  - https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html
  - https://openjdk.org/groups/hotspot/docs/HotSpotGlossary.html
  - https://openjdk.org/jeps/450
  - https://openjdk.org/jeps/519
  - https://openjdk.org/jeps/8361187
  - https://github.com/dotnet/runtime/blob/main/docs/design/coreclr/botr/type-loader.md
  - https://github.com/dotnet/runtime/blob/main/docs/design/coreclr/botr/type-system.md
  - https://github.com/dotnet/runtime/blob/v8.0.0/src/coreclr/nativeaot/docs/reflection-in-aot-mode.md
  - https://go.dev/src/internal/abi/type.go
  - https://go.dev/src/internal/abi/iface.go
  - https://go.dev/src/cmd/link/internal/ld/deadcode.go
  - https://appliedgo.net/spotlight/reflection-binary-size/
  - https://github.com/swiftlang/swift/blob/main/docs/ABI/TypeMetadata.rst
  - https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/BinaryFormat/Swift.def
  - https://swift.org/blog/how-mirror-works/
  - https://forums.swift.org/t/pitch-3-opt-in-reflection-metadata/58852
  - https://forums.swift.org/t/returned-for-revision-se-0379-opt-in-reflection-metadata/62390
  - https://swift.org/blog/embedded-swift-improvements-coming-in-swift-6.4/
  - https://doc.rust-lang.org/std/any/index.html
  - https://doc.rust-lang.org/std/any/fn.type_name.html
  - https://doc.rust-lang.org/std/ptr/struct.DynMetadata.html
  - https://www.kernel.org/doc/rustdoc/next/core/any/struct.TypeId.html
  - https://github.com/rust-lang/rust/pull/142789
  - https://goals.rust-lang.org/2026/min-type-reflection.html
  - https://gcc.gnu.org/gcc-16/changes.html
  - https://isocpp.org/blog/2026/04/gcc-16.1
  - https://isocpp.org/blog/2025/06/reflection-voted-into-cpp26-whole-new-language-herb-sutter
created: 2026-12-11
updated: 2026-12-11
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Four Questions a Type Record Answers|Four Questions a Type Record Answers]]
    - [[#Identity - Pointer Equality or a Hash|Identity - Pointer Equality or a Hash]]
    - [[#Hot and Cold Metadata|Hot and Cold Metadata]]
    - [[#Run-Time Versus Compile-Time Reflection|Run-Time Versus Compile-Time Reflection]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#C++ - Typeinfo Hangs Off the Vtable|C++ - Typeinfo Hangs Off the Vtable]]
    - [[#Java HotSpot - The Klass Pointer in Every Header|Java HotSpot - The Klass Pointer in Every Header]]
    - [[#.NET - MethodTable and EEClass|.NET - MethodTable and EEClass]]
    - [[#Go - abi.Type, Itabs and the Linker|Go - abi.Type, Itabs and the Linker]]
    - [[#Swift - Metadata Records and Mirror|Swift - Metadata Records and Mirror]]
    - [[#Rust - No RTTI, Only TypeId and Vtables|Rust - No RTTI, Only TypeId and Vtables]]
    - [[#Side by Side|Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Every runtime that does dynamic casts, garbage collection or reflection keeps a record per type in the binary or heap. What goes in that record, and whether the program pays for it when it never asks, is one of the clearest design splits between C++, Java, .NET, Go, Swift and Rust.*

- **The record answers four questions:** what type is this (identity), how big is it and where are its pointers (layout), what can it do (method tables, conformances), and what is it called (names, fields, for reflection and printing). Fast paths need the first three; only reflection needs the fourth.
- **Every object or interface value points at it.** HotSpot puts a "klass pointer" in "every object header" ([HotSpot glossary](https://openjdk.org/groups/hotspot/docs/HotSpotGlossary.html)); the CLR puts "a pointer to a type system data structure (MethodTable) at the head of every managed object" ([BotR](https://github.com/dotnet/runtime/blob/main/docs/design/coreclr/botr/type-system.md)); a Go `any` is a `*abi.Type` plus a data word ([iface.go](https://go.dev/src/internal/abi/iface.go)); C++ reaches typeinfo through the vtable, so only polymorphic classes have it.
- **Identity is usually pointer equality,** made true by the linker or the runtime: Itanium C++ typeinfo is unique after "symbol preemption or COMDAT" merging, and every Swift type "has a unique metadata record" ([Itanium ABI §2.9.3](https://itanium-cxx-abi.github.io/cxx-abi/abi.html), [TypeMetadata.rst](https://github.com/swiftlang/swift/blob/main/docs/ABI/TypeMetadata.rst)). Rust is the exception: `TypeId` is a 16-byte opaque value built from a hash, not a pointer.
- **Names and fields are the expensive part.** Swift reflection metadata was estimated at "5-10% of the binary" in large apps ([pitch #3](https://forums.swift.org/t/pitch-3-opt-in-reflection-metadata/58852)); one non-constant `MethodByName` call grew a stripped Go binary from 1.54 MB to 2.20 MB in my test below. Hence `-fno-rtti`, Swift's `-disable-reflection-metadata`, Native AOT's optional reflection metadata, and Embedded Swift.
- **As of December 11, 2026:** JDK 25 ships 8-byte compact object headers with a 22-bit class pointer (JEP 519); GCC 16 implements C++26 static reflection behind `-std=c++26 -freflection`; Rust has no run-time reflection and its 2026 "min type reflection" goal is compile-time only; Embedded Swift (6.4) now supports every `any` type, including `Any`.

## ***The Problem***

---

*A compiler knows every type statically, then mostly throws that knowledge away. Whatever the program will still ask about types at run time has to be written into the output, and it is paid for in size, startup and secrecy whether or not it is used.*

Several run-time operations need type facts that the static type at the use site doesn't give:

| Operation | Needs | Example |
|---|---|---|
| Downcast / type test | identity, and the supertype chain | `dynamic_cast<Circle*>(s)`, `x is String`, `v.(io.Reader)` |
| Garbage collection | size and pointer map of each object | Go's `PtrBytes` and `GCData`, the CLR's MethodTable layout data |
| Generic code that isn't specialized | size, alignment, copy/destroy | Swift value witness tables ([[Swift Witness Tables and Resilience]]) |
| Interface or virtual calls | method tables | vtables, itabs, witness tables ([[Virtual and Interface Dispatch]]) |
| Exceptions | identity to match `catch` clauses | C++ `catch (const Shape&)` ([[Stack Unwinding and Exception Tables]]) |
| Printing and debugging | names, field names | Swift `print`, Go `%v`, Rust `type_name` |
| Reflection | everything, by string | `Class.forName`, `reflect.Value.MethodByName`, `Mirror` |

The first rows are cheap and fixed per type. The last rows are open-ended: a reflective program can ask about any member of any type by name, so the compiler can't tell what to keep. That is the same unsoundness problem [[Reflection in Static Analysis]] covers from the analyzer's side; this note is about the data the compiler emits and the runtime reads.

## ***Foundations***

---

*A type record is a struct the compiler lays out and the runtime trusts. Four questions decide its contents, one design choice decides how identity is checked, and a split between hot and cold data decides how much of it is touched in steady state.*

### Four Questions a Type Record Answers

---

*Identity, layout, behavior and names. Every runtime answers the first three somewhere; the fourth is where they differ most.*

```mermaid
flowchart LR
    O["object / interface value"] --> T["type record"]
    T --> I["identity<br/>(pointer or hash)"]
    T --> L["layout<br/>(size, align, pointer map)"]
    T --> B["behavior<br/>(vtable, itab, witness tables)"]
    T --> N["names & members<br/>(reflection, printing)"]
    N -.->|"often split out, optional, strippable"| X["reflection metadata"]
```

- **Identity** answers "is this exactly `T`?" and is the base of every cast.
- **Layout** lets generic runtime code (the GC, `memcpy`-like copies, unspecialized generics) handle a value it has no static type for.
- **Behavior** is the dispatch tables. They are type metadata too, and in HotSpot "the klass contains a C++ style vtable" ([glossary](https://openjdk.org/groups/hotspot/docs/HotSpotGlossary.html)).
- **Names and members** serve reflection, serializers, debuggers and string formatting. They are big (strings), rarely hot, and make reverse engineering easier.

### Identity - Pointer Equality or a Hash

---

*Comparing two type records should be one compare. Getting that requires one canonical record per type across separately compiled pieces, which the linker or runtime must arrange.*

- **Unique by linking.** The Itanium C++ ABI says two type_info pointers are equivalent "only if the pointers are equal", and implementations must make that hold "for example through symbol preemption or COMDAT sections" ([§2.9.3](https://itanium-cxx-abi.github.io/cxx-abi/abi.html)). See [[Linking and LTO]] for COMDAT. The same section allows comparing classes by the address of their name string.
- **Unique by the runtime.** Swift: "Every type has a unique metadata record; two metadata pointer values are equal iff the types are equivalent" ([TypeMetadata.rst](https://github.com/swiftlang/swift/blob/main/docs/ABI/TypeMetadata.rst)); generic instances are created on first use and cached. The CLR's `TypeHandle` "constitutes the identity of a type in that two handles are equal if and only if they represent the same type" ([type loader](https://github.com/dotnet/runtime/blob/main/docs/design/coreclr/botr/type-loader.md)).
- **A hash instead of a pointer.** Rust doesn't guarantee one vtable per type (they are duplicated across codegen units and identical ones can be merged, [DynMetadata docs](https://doc.rust-lang.org/std/ptr/struct.DynMetadata.html)), so identity is a separate `TypeId`. A hash trades a uniqueness guarantee for not needing any global table. With $n$ distinct types and a uniformly random $b$-bit hash, the chance of any collision is about

$$
p \approx \frac{n^2}{2^{b+1}}
$$

  *In words:* with $b = 128$ and even $n = 10^9$ types, $p \approx 10^{18}/2^{129} \approx 1.5\times10^{-21}$. Rust's docs don't state a collision bound; they promise only that `TypeId` is opaque and its layout may change between releases.

### Hot and Cold Metadata

---

*Steady-state code touches only identity, layout and dispatch; names and member lists are read by the loader, the JIT and reflection. Splitting the two keeps caches warm and makes the cold half optional.*

The CLR is explicit: "`MethodTable` itself is meant to only store "hot" data that are needed in program steady state", while "`EEClass` stores "cold" data that are typically only needed by type loading, JITing or reflection" ([BotR](https://github.com/dotnet/runtime/blob/main/docs/design/coreclr/botr/type-loader.md)). Go keeps names in an `UncommonType` that is "present only for defined types or types with methods" ([type.go](https://go.dev/src/internal/abi/type.go)). Swift puts field names and types in separate reflection sections the runtime finds by scanning ([How Mirror Works](https://swift.org/blog/how-mirror-works/)). Once the cold half is separate, a closed-world compiler can drop it ([[Closed-World AOT Compilation]]).

### Run-Time Versus Compile-Time Reflection

---

*Compile-time reflection asks the compiler about a type while generating code, so nothing is kept for run time unless the generated code keeps it. That is why C++26 and Rust's 2026 plans both chose it.*

C++26 static reflection (P2996) and Rust's "min type reflection" goal let code inspect a type's fields during compilation and generate, say, a serializer. Rust's goal explains why its functions "can't be run at runtime": that "would require a global table mapping every `TypeId` to its representation" ([min type reflection](https://goals.rust-lang.org/2026/min-type-reflection.html)). That global table is exactly what Java, .NET, Go and Swift ship. [[Compile-Time Reflection]] will cover these designs in depth, and [[Multi-Stage Programming]] covers the general idea of running code at compile time to produce code.

## ***How We Got Here***

---

*Run-time type records came with dynamic casts and garbage collection, then grew into full reflection in managed runtimes. The 2020s pushed back: AOT compilers, embedded targets and app-size budgets made metadata something to strip, and new languages moved reflection to compile time.*

```mermaid
timeline
    title Runtime type metadata
    1999 : Itanium C++ ABI RTTI layout drafted (type_info, si/vmi class info)
    2018 : "How Mirror Works" documents Swift's reflection sections
    2023 : SE-0379 opt-in Swift reflection metadata returned for revision
    2025 : JDK 24 experimental compact headers (JEP 450) : JDK 25 compact headers product (JEP 519) : Rust TypeId::of const-stable in 1.91 : C++26 adopts static reflection
    2026 : GCC 16.1 ships -freflection : Embedded Swift 6.4 supports all any types : Rust min type reflection goal
```

- **C++ RTTI.** `typeid`, `dynamic_cast` and exception matching need type records. The Itanium ABI's RTTI design was being written in October 1999 ([ABI list](https://itanium-cxx-abi.github.io/cxx-abi/cxx-abi-dev/archives/1999-October/000297.html)) and attaches it to vtables, so classes without virtual functions pay nothing. Projects that want none build with `-fno-rtti`, and LLVM itself uses "its own hand-rolled form of RTTI which is much more efficient and flexible" ([LLVM docs](https://llvm.org/docs/HowToSetUpLLVMStyleRTTI.html)).
- **Managed runtimes.** Java and .NET put a type pointer in every object because the GC, casts and virtual calls all need it, then expose the same records through reflection APIs. HotSpot's header was two words, a mark word and a klass pointer ([glossary](https://openjdk.org/groups/hotspot/docs/HotSpotGlossary.html)); Project Lilliput folded them into one ([JEP 450](https://openjdk.org/jeps/450)).
- **Go** made reflection a standard package built directly on the same `abi.Type` records the runtime uses for interfaces, maps and the GC ([type.go](https://go.dev/src/internal/abi/type.go)), with the linker paying the price when reflection is open-ended ([deadcode.go](https://go.dev/src/cmd/link/internal/ld/deadcode.go)).
- **Swift** needed metadata for unspecialized generics and library evolution, and added reflection records for `Mirror`, the debugger and SwiftUI. SE-0379 tried to make those records opt-in; on January 4, 2023 the Language Workgroup accepted the goal "in principle" but rejected changing the default without a way to measure the impact ([decision](https://forums.swift.org/t/returned-for-revision-se-0379-opt-in-reflection-metadata/62390)).
- **Rust** chose no run-time type records beyond vtables and `TypeId`, and is adding compile-time reflection instead.

## ***How It Works***

---

*Six runtimes, the same four questions. For each: where the pointer to the record lives, what the record holds, and how a cast or a reflective call uses it.*

### C++ - Typeinfo Hangs Off the Vtable

---

*Only polymorphic classes carry RTTI, because the only way to find an object's dynamic type is its vptr. The typeinfo pointer is the vtable word just before the address point.*

From the Itanium ABI ([§2.5, §2.9](https://itanium-cxx-abi.github.io/cxx-abi/abi.html)):

- Vtable entry −2 is **offset-to-top** (how far this vptr is from the start of the complete object); entry −1 is the **typeinfo pointer**. All of a class's vtables point to the same typeinfo.
- `std::type_info` holds `__type_name`, "a pointer to a NTBS representing the mangled name of the type".
- Class typeinfo comes in three shapes: `__class_type_info` (no bases), `__si_class_type_info` (one public non-virtual base at offset zero, adds `__base_type`), and `__vmi_class_type_info` (everything else: flags for repeated or diamond inheritance, a base count, and one `__base_class_type_info` per direct base whose `__offset_flags` hold the base offset plus virtual/public bits).

`dynamic_cast` is a library call that walks that base graph. A small example compiled with GCC 13.3 at `-O2` (my test, December 11, 2026):

```cpp
struct Shape { virtual ~Shape(); virtual double area() const = 0; };
struct Circle : Shape { double r; double area() const override; };
Circle* as_circle(Shape* s) { return dynamic_cast<Circle*>(s); }
```

```asm
as_circle(Shape*):
    test   %rdi,%rdi            # null stays null
    je     .Lnull
    xor    %ecx,%ecx
    lea    typeinfo for Circle(%rip),%rdx
    lea    typeinfo for Shape(%rip),%rsi
    jmp    __dynamic_cast        # runtime walks the typeinfo graph
```

`nm` on the object shows `typeinfo for Shape`, `typeinfo for Circle`, `typeinfo name for Shape` and `typeinfo name for Circle`, plus references to the `__class_type_info` and `__si_class_type_info` vtables: each polymorphic class costs a typeinfo object and its mangled name string.

Mark the target `final` and Clang 18 needs no RTTI walk at all, because a final class's objects all have the same vptr:

```asm
as_circle(Shape*):              # clang++ 18.1.3 -O2, Circle is final
    test   %rdi,%rdi
    je     .Lnull
    mov    %rdi,%rax
    lea    vtable for Circle+0x10(%rip),%rcx
    cmp    %rcx,(%rdi)           # one compare against the vptr
    je     .Ldone
.Lnull:
    xor    %eax,%eax
.Ldone:
    ret
```

**Turning it off.** `-fno-rtti` disables "information about every class with virtual functions" used by `dynamic_cast` and `typeid`; "exception handling uses the same information, but G++ generates it as needed", and mixing RTTI and non-RTTI code "may not work" ([GCC manual](https://gcc.gnu.org/onlinedocs/gcc/C_002b_002b-Dialect-Options.html)). GCC 13.3 rejects the example above with "'dynamic_cast' not permitted with '-fno-rtti'". Tools that need RTTI break too: UBSan's `-fsanitize=vptr` is "Incompatible with `-fno-rtti`" ([Clang docs](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html), see [[Sanitizers]]).

**Hand-rolled RTTI.** LLVM gives each class hierarchy a `Kind` enum stored in the base object and a static `classof`. With enum values in preorder, "a `classof` that checks a range of the first child's `Kind` and the last child's `Kind`" answers `isa<>` for a whole subtree ([LLVM docs](https://llvm.org/docs/HowToSetUpLLVMStyleRTTI.html)), the same preorder-range trick [[Subtype Checking]] describes for JVMs.

### Java HotSpot - The Klass Pointer in Every Header

---

*Every Java object points at its class's metadata, the Klass, which holds the vtable, the supertype display used by casts, and the field layout the GC walks. `java.lang.Class` is the reflective face of it.*

- The **object header** has a mark word ("synchronization state and identity hash code") and a **klass pointer** that "points to another object (a metaobject) which describes the layout and behavior of the original object" ([HotSpot glossary](https://openjdk.org/groups/hotspot/docs/HotSpotGlossary.html)).
- The Klass carries the vtable and the primary/secondary supers arrays that make `instanceof` fast; [[Subtype Checking]] walks through them, and [[Virtual and Interface Dispatch]] through itables.
- Header size used to be "between 96 bits (12 bytes) and 128 bits (16 bytes)" on 64-bit; compact headers merge both words into 64 bits and "reduce the bits available to identify a class to 22", with class pointers compressed ([JEP 450](https://openjdk.org/jeps/450)). JEP 450 notes today's class space has a theoretical limit of about three million classes.
- Payoff: on one SPECjbb2015 setting JEP 519 reports 22% less heap and 8% less CPU time, and a JSON parser benchmark ran 10% faster ([JEP 519](https://openjdk.org/jeps/519)). The type pointer is one of the two fixed costs of every object, so shrinking it pays everywhere; [[Object Header Layout]] will cover the header itself.

### .NET - MethodTable and EEClass

---

*The CLR splits a type into a hot MethodTable that every object points at and a cold EEClass for the loader, JIT and reflection. Generic instantiations over reference types share one EEClass and share code through `__Canon`.*

- "a pointer to a type system data structure (MethodTable) at the head of every managed object" lets the GC find an object's layout ([type system](https://github.com/dotnet/runtime/blob/main/docs/design/coreclr/botr/type-system.md)).
- "Each `MethodTable` points to one `EEClass`", and "Multiple generic type `MethodTable`s can point to single `EEClass`"; "all instantiations containing reference types share the same `EEClass` and its `MethodDesc`s", with the instantiation where every argument is `System.__Canon` used "as representatives of all instantiations" ([type loader](https://github.com/dotnet/runtime/blob/main/docs/design/coreclr/botr/type-loader.md)). Value-type instantiations each get their own. This is why .NET generics are reified (see [[Generic Variance and Reified Casts]]) without one copy of everything per instantiation.
- **Native AOT** inverts the default: "reflection metadata (names of types, list of their methods, fields, signatures, etc.) is *optional*", "only used by the reflection stack and is not necessary to execute non-reflection code", and the runtime "has its own minimal version of the metadata". An experimental reflection-free mode "demonstrates how far reflection trimming can get" ([Native AOT docs](https://github.com/dotnet/runtime/blob/v8.0.0/src/coreclr/nativeaot/docs/reflection-in-aot-mode.md)). Trimming annotations and their analysis are covered in [[Closed-World AOT Compilation]] and [[Reflection in Static Analysis]].

### Go - abi.Type, Itabs and the Linker

---

*Go has one type descriptor shared by the GC, maps, interfaces and `reflect`. Interfaces carry it directly, which makes type switches cheap, and open-ended reflective method lookup makes the linker keep every exported method.*

The descriptor ([type.go](https://go.dev/src/internal/abi/type.go)):

| Field | Meaning (Go's comments) |
|---|---|
| `Size_`, `Align_`, `FieldAlign_` | size and alignment |
| `PtrBytes` | "number of (prefix) bytes in the type that can contain pointers" |
| `Hash` | "hash of type; avoids computation in hash tables" |
| `TFlag` | flags, e.g. `TFlagUncommon`, `TFlagNamed`, `TFlagRegularMemory` |
| `Kind_` | "what kind of type this is (string, int, ...)", 27 kinds |
| `Equal` | "function for comparing objects of this type" |
| `GCData` | "GC type data for the garbage collector" |
| `Str` | "string form" (an offset to the name) |
| `PtrToThis` | "type for pointer to this type, may be zero" |

Named types and types with methods add an `UncommonType` with the package path, method counts and an offset to a `[mcount]Method` array, each `Method` holding a name, a type and two code offsets.

Interface values carry the descriptor ([iface.go](https://go.dev/src/internal/abi/iface.go)): an empty interface is `{Type *Type; Data unsafe.Pointer}`; a non-empty one is `{ITab *ITab; Data}` where the `ITab` records the interface, the concrete `Type`, a `Hash` ("copy of Type.Hash. Used for type switches.") and a variable-sized method array, with "fun[0]==0 means Type does not implement Inter". The hash copy in the itab exists so type switches don't have to chase the `Type` pointer to get it.

**The linker cost.** Go's dead-code pass handles direct and interface calls statically, but for a function the compiler flagged as doing reflective method lookup it says "we give up on static analysis, and mark all exported methods of all reachable types as reachable" ([deadcode.go](https://go.dev/src/cmd/link/internal/ld/deadcode.go)). The trigger is `Method(i)`, or `MethodByName` with a non-constant name; importing `text/template` is enough ([Applied Go, 2024](https://appliedgo.net/spotlight/reflection-binary-size/)). My test with Go 1.24.7, both built with `-ldflags=-s`:

```go
v := reflect.ValueOf(Point{3, -4})
m := v.MethodByName("Norm1")              // constant name:  1,540,280 bytes
m := v.MethodByName(os.Args[0][:0]+"Norm1") // computed name: 2,199,736 bytes (+43%)
```

Same program, same output (`7`); the only change is whether the linker can see the string.

### Swift - Metadata Records and Mirror

---

*Swift needs metadata for correctness, not only reflection: unspecialized generics and resilient libraries read size, layout and witness tables from it. Field names live in separate reflection sections that `Mirror`, the debugger and SwiftUI read, and those are what people try to strip.*

**Core metadata** ([TypeMetadata.rst](https://github.com/swiftlang/swift/blob/main/docs/ABI/TypeMetadata.rst), which itself warns parts are "out of date"):

- A kind word at offset 0 ("Struct metadata has a kind of 1"; enum 2, tuple 9, function 10; class metadata uses 0 or, with Objective-C interop, an isa pointer); "The value witness table pointer is at offset -1 from the metadata pointer".
- Class metadata adds a superclass pointer and an inline vtable. Nominal type descriptors reference the mangled name and the fields.
- The details of value witness tables, generic instantiation and existentials are in [[Swift Witness Tables and Resilience]].

**Reflection sections.** LLVM's object-file support lists them ([Swift.def](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/BinaryFormat/Swift.def)): `__swift5_fieldmd` (field descriptors), `__swift5_reflstr` (field name strings), `__swift5_typeref` (mangled type references), `__swift5_assocty`, `__swift5_builtin`, `__swift5_capture`, alongside conformance and protocol lists (`__swift5_proto`, `__swift5_protos`).

**How `Mirror` reads a struct** ([Mike Ash, How Mirror Works, 2018](https://swift.org/blog/how-mirror-works/)):

1. Get the type's context descriptor from its metadata.
2. Search registered field descriptors, then the ones in the binary, matching by mangled name (cached after the first hit). The article calls this "quite complex" because types don't point directly at their field descriptors.
3. For each field record, take the name, and turn the mangled field type into metadata with `_getTypeByMangledName`, substituting the base type's generic arguments.
4. Read the value at `base + fieldOffset[i]` from the struct metadata. Enums read the tag first and use it as the field index; tuples read labels from a space-separated list.

**Stripping it.** Flags `-disable-reflection-metadata` and `-reflection-metadata-for-debugger-only` exist; without the metadata, `print` and `dump` still work with less detail (an enum prints `E(rawValue: 0)` instead of `a`), and a Vapor build without it "failed to run properly" ([pitch #3](https://forums.swift.org/t/pitch-3-opt-in-reflection-metadata/58852)). Reported sizes in that thread: a Vapor template went from 32 MB to 30 MB, and one large app had about 10 MB of metadata in over 100 MB.

**Embedded Swift** is the far end: specialize everything, emit as little metadata as possible. Its 6.4 update says dynamic features can grow code size "due to requiring additional metadata", and that now "all `any` types are available in Embedded Swift, including `Any` itself", though generic functions still can't be called on `any` values ([Swift blog, Aug 20, 2026](https://swift.org/blog/embedded-swift-improvements-coming-in-swift-6.4/)).

### Rust - No RTTI, Only TypeId and Vtables

---

*Rust keeps no per-type record that objects point at. Trait-object vtables carry size, alignment and drop; `TypeId` gives identity for `'static` types; everything richer is opt-in through traits and derives.*

- A `dyn Trait` vtable holds "type size", "type alignment", a `drop_in_place` pointer and the trait's methods, and vtable pointers are not a reliable identity: equal types can get different vtables across codegen units and different types can share a deduplicated one ([DynMetadata](https://doc.rust-lang.org/std/ptr/struct.DynMetadata.html)).
- **`TypeId`** is "a globally unique identifier for a type", only for `'static` types, "an opaque object which does not allow inspection of what's inside", and its layout is "subject to change without prior notice between Rust releases" ([core docs](https://www.kernel.org/doc/rustdoc/next/core/any/struct.TypeId.html)). PR #142789 changed it to `16 / size_of<usize>()` pointer-sized chunks of the stable hash, so const evaluation can compare `TypeId`s without letting code read the hash ([PR](https://github.com/rust-lang/rust/pull/142789)). `TypeId::of` became usable in `const` in Rust 1.91.0.
- **`Any`** is a trait whose vtable method returns the `TypeId`; `&dyn Any` "is limited to testing whether a value is of a specified concrete type, and cannot be used to test whether a type implements a trait" ([std::any](https://doc.rust-lang.org/std/any/index.html)).
- **`type_name`** is "intended for diagnostic use", not unique, and "may change between versions of the compiler" ([docs](https://doc.rust-lang.org/std/any/fn.type_name.html)).

My test with rustc 1.97.0:

```rust
use std::any::{Any, TypeId, type_name};
fn describe(x: &dyn Any) -> &'static str {
    if x.is::<i32>() { "i32" } else if x.is::<String>() { "String" } else { "unknown" }
}
const ID: TypeId = TypeId::of::<Vec<u8>>();   // const since 1.91
// describe(&5i32), describe(&String::new()), describe(&1.0f64) -> i32 String unknown
// size_of::<TypeId>() -> 16
// type_name::<Option<String>>() -> core::option::Option<alloc::string::String>
```

There is no way to ask "is this `dyn Any` a `Display`?" because nothing at run time maps types to their trait impls. Field-level reflection is done by derive macros that generate code per type, or by crates such as `bevy_reflect` and `facet`, which the 2026 Rust goal says "will still exist" alongside compile-time reflection ([goal](https://goals.rust-lang.org/2026/min-type-reflection.html)).

### Side by Side

---

*Where the type pointer lives, what identity costs, and what you can turn off.*

| | Pointer to type record | Identity check | Names and fields at run time | Off switch |
|---|---|---|---|---|
| C++ (Itanium) | vtable slot −1, polymorphic classes only | typeinfo address (COMDAT-unique) | mangled name only | `-fno-rtti` (exceptions still emit what they need) |
| Java (HotSpot) | klass pointer in every header (22 bits with compact headers) | Klass pointer compare | full | none in HotSpot; reachability metadata in Native Image |
| .NET (CoreCLR) | MethodTable pointer in every object | TypeHandle compare | full, in cold EEClass + metadata | Native AOT: optional, trimmed |
| Go | `*abi.Type` / `*ITab` in interface values | hash then pointer | names and methods | none; linker keeps what reflection could reach |
| Swift | metadata in existentials, generic args, class isa | metadata pointer (unique) | field descriptors in `__swift5_*` | `-disable-reflection-metadata`, Embedded Swift |
| Rust | vtable in `dyn` pointers (size, align, drop, methods) | 16-byte `TypeId` | `type_name` only | nothing to turn off |

## ***Where It Is Now***

---

*As of December 11, 2026: the managed runtimes are shrinking the per-object cost of the type pointer, AOT toolchains treat names and members as optional, and C++ and Rust are building reflection that runs in the compiler.*

- **Java.** Compact object headers are a product feature since JDK 25 (JEP 519). A JEP draft proposes making them "the default object header layout" and deprecating the 12-byte layout; it is still a draft with no target release ([JEP draft 8361187](https://openjdk.org/jeps/8361187)).
- **C++.** GCC 16 lists P2996R13 Reflection as implemented, "enabled by `-std=c++26 -freflection`", and raises the default dialect to `-std=gnu++20` ([GCC 16 changes](https://gcc.gnu.org/gcc-16/changes.html)); GCC 16.1 was announced in April 2026 ([isocpp](https://isocpp.org/blog/2026/04/gcc-16.1)). This reflection is compile-time and adds no run-time type records.
- **Rust.** The "min type reflection" goal (accepted, 2026-2027) has a `#[rustc_comptime]` attribute, comptime methods on `TypeId` with `FieldId` and `VariantId`, and demos that debug-print or serialize arbitrary types without trait bounds; the 2026 aim is to stabilize a minimal subset ([goal](https://goals.rust-lang.org/2026/min-type-reflection.html)). Run-time reflection is explicitly out of scope.
- **Swift.** Opt-in reflection metadata (SE-0379) has not come back since it was returned for revision in January 2023, as far as I found; the strip flags remain the tool. Embedded Swift 6.4 widened what it supports (all `any` types), and its announcement still warns that dynamic features cost code size through extra metadata.
- **.NET.** Native AOT keeps reflection metadata optional and trimmed by analysis; the details of the annotations are in [[Closed-World AOT Compilation]].
- **Go.** The `reflect`-driven dead-code fallback is still in the current linker source ([deadcode.go](https://go.dev/src/cmd/link/internal/ld/deadcode.go)).

## ***Trade-offs & Open Problems***

---

*More metadata buys more dynamic behavior and better tooling, at the price of size, startup, a fixed per-object header cost, and easier reverse engineering. The hard part is that nobody can say in advance which records a program will ask for.*

| Choice | Buys | Costs |
|---|---|---|
| Type pointer in every object (Java, .NET) | casts, GC, virtual calls, reflection all from one word | a header word, or part of one, in every object; class-count limits when compressed |
| Type pointer only where needed (C++ vptr, Go/Swift existentials, Rust `dyn`) | zero cost for plain data | no dynamic type for values outside those containers |
| Pointer identity | one compare | needs linker merging or a runtime uniquing table; shared-library edge cases |
| Hash identity (Rust `TypeId`) | no global table, works in `const` | 16 bytes; uniqueness is probabilistic |
| Full names and members | reflection, serializers, debuggers, rich printing | size (5-10% of large Swift apps by one estimate), leaks names, blocks dead-code removal |
| Strip names (`-fno-rtti`, Swift flags, Native AOT) | smaller, harder to reverse | breaks code that reflects; debug output gets worse |

**Open problems**

- **Knowing what to keep.** Every stripping scheme needs either annotations or an analysis that is unsound in the presence of strings; [[Reflection in Static Analysis]] covers the analyses.
- **Debuggers.** The Swift workgroup wanted LLDB to import full reflection metadata from dSYM or PDB files so release binaries could ship without it ([decision](https://forums.swift.org/t/returned-for-revision-se-0379-opt-in-reflection-metadata/62390)); debug info is a second copy of type metadata that most toolchains already produce ([[Debug Information and DWARF]]).
- **Uniqueness across shared libraries.** C++ typeinfo is unique only if the dynamic linker merges it; the ABI allows comparing name-string addresses instead, and mixing `-fno-rtti` code with RTTI code "may not work" ([GCC](https://gcc.gnu.org/onlinedocs/gcc/C_002b_002b-Dialect-Options.html)).
- **Header bits versus class count.** Each bit taken from the class pointer gives memory back but caps how many classes can be loaded; JEP 450 already plans a new encoding to keep a similar number of classes in fewer bits.
- **Compile-time reflection doesn't cover plugins.** Code generated at compile time can't describe types loaded later. Rust and C++ accept that; Java and .NET rely on it.

## ***Resources***

---

*Specs and runtime design docs first, then the reflection proposals, then measurements.*

**Specs and design docs**

- [Itanium C++ ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html): §2.5 vtables, §2.9 RTTI layout and type_info equality.
- [GCC C++ dialect options](https://gcc.gnu.org/onlinedocs/gcc/C_002b_002b-Dialect-Options.html): `-fno-rtti`.
- [How to set up LLVM-style RTTI](https://llvm.org/docs/HowToSetUpLLVMStyleRTTI.html).
- [HotSpot glossary](https://openjdk.org/groups/hotspot/docs/HotSpotGlossary.html); [JEP 450](https://openjdk.org/jeps/450), [JEP 519](https://openjdk.org/jeps/519), [JEP draft: compact headers by default](https://openjdk.org/jeps/8361187).
- Book of the Runtime: [Type Loader Design](https://github.com/dotnet/runtime/blob/main/docs/design/coreclr/botr/type-loader.md), [Type System Overview](https://github.com/dotnet/runtime/blob/main/docs/design/coreclr/botr/type-system.md); [Reflection in Native AOT](https://github.com/dotnet/runtime/blob/v8.0.0/src/coreclr/nativeaot/docs/reflection-in-aot-mode.md).
- Go source: [internal/abi/type.go](https://go.dev/src/internal/abi/type.go), [internal/abi/iface.go](https://go.dev/src/internal/abi/iface.go), [cmd/link deadcode.go](https://go.dev/src/cmd/link/internal/ld/deadcode.go).
- Swift: [TypeMetadata.rst](https://github.com/swiftlang/swift/blob/main/docs/ABI/TypeMetadata.rst), [LLVM Swift.def section list](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/BinaryFormat/Swift.def), [How Mirror Works](https://swift.org/blog/how-mirror-works/) (2018).
- Rust: [std::any](https://doc.rust-lang.org/std/any/index.html), [type_name](https://doc.rust-lang.org/std/any/fn.type_name.html), [DynMetadata](https://doc.rust-lang.org/std/ptr/struct.DynMetadata.html), [TypeId](https://www.kernel.org/doc/rustdoc/next/core/any/struct.TypeId.html), [PR #142789](https://github.com/rust-lang/rust/pull/142789).

**Reflection proposals and status**

- [Swift pitch #3: opt-in reflection metadata](https://forums.swift.org/t/pitch-3-opt-in-reflection-metadata/58852) and the [SE-0379 decision](https://forums.swift.org/t/returned-for-revision-se-0379-opt-in-reflection-metadata/62390).
- [Rust 2026 goal: min type reflection](https://goals.rust-lang.org/2026/min-type-reflection.html).
- [Herb Sutter: reflection voted into C++26](https://isocpp.org/blog/2025/06/reflection-voted-into-cpp26-whole-new-language-herb-sutter) (June 2025).
- [GCC 16 changes](https://gcc.gnu.org/gcc-16/changes.html) (C++26 reflection), [GCC 16.1 on isocpp.org](https://isocpp.org/blog/2026/04/gcc-16.1).
- [Embedded Swift improvements in 6.4](https://swift.org/blog/embedded-swift-improvements-coming-in-swift-6.4/).

**Measurements and tooling**

- [MethodByName inflates your binary size](https://appliedgo.net/spotlight/reflection-binary-size/) (Applied Go, 2024).
- [Clang UBSan docs](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html): `-fsanitize=vptr` needs RTTI.
- Local tests (December 11, 2026): GCC 13.3 and Clang 18.1.3 `dynamic_cast` codegen, Go 1.24.7 binary sizes, rustc 1.97.0 `TypeId`.

## ***Related Notes***

---

*Where the dispatch tables, cast algorithms, stripping analyses and Swift's metadata are covered in depth.*

- [[Swift Witness Tables and Resilience]]: Swift metadata, value witness tables and existential containers in detail.
- [[Reflection in Static Analysis]]: how analyzers and closed-world compilers decide which reflective targets exist.
- [[Closed-World AOT Compilation]]: Native Image reachability metadata and .NET trimming annotations.
- [[Subtype Checking]]: the supertype displays and preorder ranges stored in type records.
- [[Virtual and Interface Dispatch]]: vtables, itables and the Itanium vtable layout.
- [[Generic Variance and Reified Casts]]: why reified generics need type arguments at run time.
- [[Opaque Result Types and Type Erasure]]: `any`/`dyn` boxes that carry metadata or vtables.
- [[Monomorphization]]: how specializing generics avoids passing type records.
- [[Garbage Collection]]: the pointer maps the collector reads from type records.
- [[Stack Unwinding and Exception Tables]]: C++ catch matching against typeinfo.
- [[Sanitizers]]: UBSan's vptr check, which reads RTTI.
- [[Linking and LTO]]: COMDAT merging that keeps typeinfo unique.
- [[Compile-Time Reflection]]: C++26 P2996, Rust's comptime reflection goal and Zig's `@typeInfo`.
- [[Object Header Layout]]: the mark word, klass pointer and compact headers in detail.
- [[Multi-Stage Programming]]: compile-time code generation, the model behind C++26 and Rust reflection.
- [[Debug Information and DWARF]]: the other copy of type metadata a toolchain emits.
- [[Dynamic Value Representation]]: how dynamically typed runtimes tag values instead of pointing at a type record.
- [[Interning and Hash-Consing]]: the uniquing that makes type identity a pointer compare.
