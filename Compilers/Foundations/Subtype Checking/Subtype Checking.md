---
tags:
  - compilers
  - foundations
  - subtype-checking
  - instanceof
  - checkcast
  - type-tests
  - hotspot
  - dotnet
  - go
  - cpp-abi
  - wasm-gc
  - dart
status: complete
sources:
  - https://researcher.draco.res.ibm.com/publications/type-extension-type-test-can-be-performed-in-constant-time
  - https://researchr.org/publication/ClickR02
  - https://static.usenix.org/events/jvm01/full_papers/alpern/alpern.pdf
  - https://www.complang.tuwien.ac.at/andi/papers/oopsla_97.html
  - https://www.complang.tuwien.ac.at/andi/typecheck/index.html
  - https://www.csl.sri.com/papers/toplas89
  - https://www.lirmm.fr/~ducour/Publis/RD-FM-JP-OOPSLA09.pdf
  - https://www.doi.org/10.1145/1922649.1922655
  - https://www.wingolog.org/archives/2026/02/18/two-mechanisms-for-dynamic-type-checks
  - https://github.com/openjdk/jdk/blob/master/src/hotspot/share/oops/klass.hpp
  - https://github.com/openjdk/jdk/blob/master/src/hotspot/share/oops/klass.inline.hpp
  - https://github.com/openjdk/jdk/blob/master/src/hotspot/share/oops/klass.cpp
  - https://mail.openjdk.org/pipermail/hotspot-dev/2024-March/085895.html
  - https://mail.openjdk.org/pipermail/hotspot-dev/2024-April/087822.html
  - https://bugs.openjdk.org/browse/JDK-8180450
  - https://bugs.openjdk.org/browse/JDK-8331341
  - https://bugs.openjdk.org/browse/JDK-8374705
  - https://noise.getoto.net/2022/11/10/seeing-through-hardware-counters-a-journey-to-threefold-performance-increase/
  - https://redhatperf.github.io/post/type-check-scalability-issue
  - https://source.dot.net/System.Private.CoreLib/src/System/Runtime/CompilerServices/CastHelpers.cs.html
  - https://source.dot.net/System.Private.CoreLib/src/libraries/System.Private.CoreLib/src/System/Runtime/CompilerServices/CastCache.cs.html
  - https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-5
  - https://go.dev/src/runtime/iface.go
  - https://go.googlesource.com/go/+/cbcf8efa5f749b4e5bceda8682070cd9cf84bee5
  - https://releases.llvm.org/17.0.1/tools/clang/docs/ReleaseNotes.html
  - https://llvm.org/docs/HowToSetUpLLVMStyleRTTI.html
  - https://dart.googlesource.com/sdk/+/refs/tags/3.6.0-113.0.dev/runtime/docs/compiler/type_testing_stubs.md
  - https://github.com/WebAssembly/gc/issues/335
  - https://codebrowser.dev/rust/crates/wasmparser/src/limits.rs.html
  - https://github.com/WebAssembly/gc/blob/main/proposals/gc/MVP.md
  - https://github.com/openjdk/jdk/blob/master/src/hotspot/share/runtime/arguments.cpp
  - https://github.com/openjdk/jdk/blob/master/src/hotspot/share/opto/subtypenode.cpp
  - https://bytecodealliance.github.io/zulip-archive/stream/225357-git-wasmtime/topic/wasmtime.20.2F.20PR.20.238595.20Wasmtime.28gc.29.3A.20Add.20support.20for.20superty.2E.2E.2E.html
created: 2026-12-10
updated: 2026-12-11
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Subtyping Is Reachability|Subtyping Is Reachability]]
    - [[#One Side Is Usually a Constant|One Side Is Usually a Constant]]
    - [[#Trees Versus DAGs, Closed Versus Open|Trees Versus DAGs, Closed Versus Open]]
    - [[#The Space-Time Corner Cases|The Space-Time Corner Cases]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Range Checks on Preorder Numbers|Range Checks on Preorder Numbers]]
    - [[#Cohen Displays|Cohen Displays]]
    - [[#HotSpot Primary and Secondary Supers|HotSpot Primary and Secondary Supers]]
    - [[#HotSpot's 2024 Hashed Secondary Supers Table|HotSpot's 2024 Hashed Secondary Supers Table]]
    - [[#Interfaces Elsewhere: Trits, Perfect Hashing and Bit Encodings|Interfaces Elsewhere: Trits, Perfect Hashing and Bit Encodings]]
    - [[#Caches in Front of the Slow Path|Caches in Front of the Slow Path]]
    - [[#WebAssembly GC: Designing the Language Around the Test|WebAssembly GC: Designing the Language Around the Test]]
    - [[#Removing Checks in the Compiler|Removing Checks in the Compiler]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A subtype check answers "is this object's class a subtype of T?" at run time. It backs `instanceof`, casts, pattern matching and array stores, so runtimes spend real engineering making it a load and a compare.*

- **Two classic encodings.** For a fixed type tree, number classes in depth-first preorder and test a range: $lo_T \le id(x) \le hi_T$ (Schubert numbering, LLVM's `classof`, Dart AOT). For a tree that grows at run time, give each class a **display**, the array of its ancestors by depth, and test `display(x)[depth(T)] == T` (Cohen 1991).
- **Interfaces are the hard part.** Multiple inheritance turns the tree into a DAG, and neither trick works directly. Answers include linear search plus a cache (old HotSpot), per-interface "trits" (Jalapeño), perfect hashing (Ducournau), and global or per-site caches (.NET, Go).
- **HotSpot combines both.** Up to 8 superclass levels live in a display ("primary supers"); interfaces and deeper classes go in a "secondary supers" array. Since JDK 23 that array is a 64-slot hash table with a bitmap, looked up with a shift, a `popcnt` and a compare, replacing a one-element cache that caused cross-core cache-line ping-pong.
- **Languages now design for it.** WebAssembly GC lets a type declare one supertype and caps subtyping depth at 63 so engines can use displays; Clang 17 turns `dynamic_cast` to a `final` class into one vtable-pointer compare.
- **Late 2026.** The hashed table is on by default on HotSpot's main platforms and backported to JDK 21.0.8; an open HotSpot issue reports JDK 25 slower than JDK 21 on single-interface casts; Go caches type assertions per call site.

---

## ***The Problem***

---

*Managed languages check types at run time far more often than source code suggests. Each check is a question about a type graph that may grow while the program runs, and it sits on hot paths that must cost a few cycles.*

Where the checks come from in Java:

| Source construct | Bytecode | Why it is frequent |
|---|---|---|
| `x instanceof Foo`, `switch (x) { case Foo f -> ... }` | `instanceof` | Pattern matching tests cases in order, so most tests fail |
| `(Foo) x`, and every read from an erased generic | `checkcast` | `List<String>.get(i)` returns `Object`; javac inserts a cast |
| `objArray[i] = v` | `aastore` | Covariant arrays: the store checks `v`'s class against the array's element type |
| `catch (IOException e)` | exception table | The handler matches by subtype |

The shape of a fast answer depends on the target:

- `x instanceof Integer`: `Integer` is a class, so the answer depends on one superclass chain.
- `x instanceof Comparable`: `Comparable` is an interface. `String`, `Integer` and thousands of unrelated classes implement it, so there is no chain to follow.

The cost shows up in production. In 2022 Netflix moved a CPU-bound Java service to 48-vCPU instances and found that about 12% of nodes ran fast and the rest slow, with almost 3x the cycles per instruction. The cause was HotSpot's one-element `secondary_super_cache` sharing a cache line with the array read on every interface check; padding the fields and then disabling cache writes took the service from about 150 to about 350 requests per second ([Netflix TechBlog, 2022](https://noise.getoto.net/2022/11/10/seeing-through-hardware-counters-a-journey-to-threefold-performance-increase/)). Red Hat found the same pattern in Quarkus, Netty, Vert.x and Hibernate in the same year ([Red Hat performance team, 2022](https://redhatperf.github.io/post/type-check-scalability-issue)). A two-load check became a multi-core scalability bug.

---

## ***Foundations***

---

*Four ideas carry the rest: subtyping as reachability in a graph, the asymmetry between a constant target and a dynamic object, the difference between trees and DAGs and between closed and open worlds, and the space-time spectrum of encodings.*

### Subtyping Is Reachability

*Nominal subtyping in class-based languages is the reflexive, transitive closure of the "extends / implements" edges, so a check asks whether one node can reach another.*

$$
S <: T \iff T \in \mathit{anc}(S), \qquad \mathit{anc}(S) = \{S\} \cup \bigcup_{P \in \mathit{parents}(S)} \mathit{anc}(P)
$$

*In words: S is a subtype of T exactly when T is S itself or an ancestor of S.* The relation is a partial order on the class graph. A subtype-test encoding is a data structure that answers ancestor queries without walking the graph. This note covers *nominal* tests on classes; structural subtyping inside a type checker is part of [[Type Systems and Inference]].

### One Side Is Usually a Constant

*In `x instanceof T`, T is written in the source, so the compiler knows it; only x's class is dynamic. Good encodings put the work on T's side at compile time.*

Because T is a constant, its depth, its id, its range bounds or its hash slot become immediates in the generated code. Almost every fast path below is "load something from x's class, compare against a constant derived from T". The HotSpot 2024 table, for example, is only used by C2's fast path when the supertype is a compile-time constant, which its author argued covers almost all checks ([Haley, hotspot-dev, March 2024](https://mail.openjdk.org/pipermail/hotspot-dev/2024-March/085895.html)).

### Trees Versus DAGs, Closed Versus Open

*Two properties of the type graph decide which encoding works: whether each type has one parent, and whether all types are known before the program runs.*

| | Closed world (all types known) | Open world (types load at run time) |
|---|---|---|
| **Single inheritance (tree)** | Preorder range check: one subtract, one compare | Cohen display: one load, one compare |
| **Multiple inheritance (DAG)** | Bit or range encodings computed offline, colorings | Hashing, search plus cache, incremental schemes |

Java classes form a tree; Java interfaces make the full graph a DAG. Dart AOT and statically linked Wasm modules are closed worlds ([[Closed-World AOT Compilation]]); a JVM loading classes is open.

### The Space-Time Corner Cases

*Every scheme is a compromise between two extremes: a full matrix that answers in one load but grows quadratically, and a graph walk that needs no extra space but costs time proportional to depth.*

| Scheme | Time per test | Space | Works for |
|---|---|---|---|
| Walk parent pointers | $O(\text{depth})$ | none | trees |
| Search the ancestor list | $O(\lvert\mathit{anc}\rvert)$ | $O(\lvert\mathit{anc}\rvert)$ per class | DAGs |
| Full bit matrix | $O(1)$ | $O(n^2)$ bits | anything, closed world |
| Preorder ranges | $O(1)$ | two ints per type | trees, closed world |
| Display | $O(1)$ | $O(\text{depth})$ per class | trees, open world |
| Perfect hashing | $O(1)$ | about $O(\lvert\mathit{anc}\rvert)$ per class | DAGs, open world |

Ducournau, Morandat and Privat describe perfect hashing as "the first known technique that is both time-constant and space-linear" for multiple inheritance with dynamic loading ([OOPSLA 2009](https://www.lirmm.fr/~ducour/Publis/RD-FM-JP-OOPSLA09.pdf)). That is the target every other scheme approximates.

---

## ***How We Got Here***

---

*The two core tricks are from the 1980s and early 1990s; the decades since have been about interfaces, concurrency, and languages that shape their type systems so the fast trick applies.*

```mermaid
timeline
    title Subtype checking
    1983 : Schubert et al. number a tree in preorder so ancestry is an interval test
    1989 : Aït-Kaci et al. encode a type lattice as bit vectors
    1991 : Cohen, "Type-extension type tests can be performed in constant time" (TOPLAS) introduces displays
    1997 : Vitek, Horspool and Krall pack bit encodings for multiple subtyping (OOPSLA)
    2001 : Jalapeño uses displays plus implements-trits; Zibin and Gil propose PQ-encoding
    2002 : Click and Rose describe HotSpot's primary and secondary supers (Java Grande)
    2008-2011 : Ducournau's perfect-hashing subtype test and survey of OO implementation
    2020 : .NET 5 puts a cast cache in front of slow casts
    2022 : Netflix and Red Hat trace multi-core slowdowns to the secondary super cache
    2022-2023 : Wasm GC settles on one declared supertype per type and a depth limit of 63
    2023 : Go caches type assertions per call site; Clang 17 compiles dynamic_cast to final classes as one compare
    2024 : HotSpot ships a 64-slot hashed secondary supers table (JDK 23)
```

- **Schubert numbering (1983).** Ducournau's survey credits Schubert and colleagues with numbering a tree depth-first so each node's descendants form a contiguous interval; Wingo notes the same test appears in a 1979 graph-theory text by Shimon Even ([Wingo, Feb 2026](https://www.wingolog.org/archives/2026/02/18/two-mechanisms-for-dynamic-type-checks)).
- **Bit-vector lattices (1989).** Aït-Kaci, Boyer, Lincoln and Nasr encoded partial orders as bit vectors so that order tests, joins and meets become bitwise operations ([TOPLAS 1989](https://www.csl.sri.com/papers/toplas89)).
- **Displays (1991).** Norman Cohen's TOPLAS note showed type-extension tests (Oberon / Ada style single inheritance) in constant time with an ancestor array per type ([IBM record](https://researcher.draco.res.ibm.com/publications/type-extension-type-test-can-be-performed-in-constant-time)). Wingo traces "display" to the 1980s term for such arrays, used by Dybvig for flat closures.
- **Compressed encodings (1997).** Vitek, Horspool and Krall gave three encodings for multiple subtyping; the bit-packed one compressed real hierarchies by about 85% on average and the packed one tested in 4 machine instructions ([OOPSLA 1997](https://www.complang.tuwien.ac.at/andi/papers/oopsla_97.html), [Krall's page](https://www.complang.tuwien.ac.at/andi/typecheck/index.html)).
- **JVMs (2001-2002).** Jalapeño (later Jikes RVM) used displays for classes and a three-valued per-interface array ([Alpern, Cocchi, Grove 2001](https://static.usenix.org/events/jvm01/full_papers/alpern/alpern.pdf)); Click and Rose published HotSpot's design at Java Grande 2002 ([researchr](https://researchr.org/publication/ClickR02)).
- **Perfect hashing (2008-2011).** Ducournau showed a per-class perfect hash of ancestor ids gives constant time and near-linear space with dynamic loading, and measured it against alternatives on several processors ([OOPSLA 2009](https://www.lirmm.fr/~ducour/Publis/RD-FM-JP-OOPSLA09.pdf); survey in [ACM Computing Surveys 2011](https://www.doi.org/10.1145/1922649.1922655)).
- **The concurrency era (2017-2024).** HotSpot's long-standing bug JDK-8180450, "secondary_super_cache does not scale well" (affected versions back to JDK 9), was fixed in 2024 by replacing the scan-plus-cache with a hash table ([JDK-8180450](https://bugs.openjdk.org/browse/JDK-8180450)).

---

## ***How It Works***

---

*Each subsection is one production technique, shown with the data it keeps per class and the instructions a check compiles to.*

### Range Checks on Preorder Numbers

*If every class id is its depth-first preorder number, a class's descendants are exactly the ids between the class's own id and the last id assigned inside its subtree.*

Take this hierarchy, numbered in preorder:

```text
Object   id 0   range [0, 5]
├── Shape    id 1   range [1, 4]
│   ├── Circle   id 2   range [2, 2]
│   └── Polygon  id 3   range [3, 4]
│       └── Square   id 4   range [4, 4]
└── String   id 5   range [5, 5]
```

Then `x is Polygon` is $3 \le id(x) \le 4$. A compiler folds the two compares into one unsigned compare, since `Polygon`'s bounds are constants:

```c
// x is Polygon  <=>  (unsigned)(id(x) - 3) <= (4 - 3)
bool is_polygon(Obj *x) { return (unsigned)(x->cid - 3) <= 1u; }
```

*In words: subtract the low bound; ids below it wrap to huge unsigned numbers, so one compare checks both ends.* A leaf class such as `Square` has a one-element range and the test is equality.

Who uses it:

- **LLVM's own C++ classes.** `isa<>` and `dyn_cast<>` call a static `classof`, and the guide says "you arrange the enum values so that they correspond to a preorder traversal of the class hierarchy tree"; a class with subclasses tests `Kind >= SK_Square && Kind <= SK_LastSquare` ([LLVM docs](https://llvm.org/docs/HowToSetUpLLVMStyleRTTI.html)).
- **Dart AOT.** Type testing stubs, one generated per tested type, load the object's class id and check it against ranges; "in AOT mode in particular this is very fast because we perform a depth-first preorder numbering of classes". A class implemented by unrelated classes needs several ranges, and a failed or non-exhaustive test tail-calls a slow stub backed by a subtype test cache ([Dart VM docs](https://dart.googlesource.com/sdk/+/refs/tags/3.6.0-113.0.dev/runtime/docs/compiler/type_testing_stubs.md)).
- **Closed-world Wasm compilers.** Wingo recommends DFS numbering "only if the set of types T is fixed", as in a whole-module Wasm compiler ([Wingo, Feb 2026](https://www.wingolog.org/archives/2026/02/18/two-mechanisms-for-dynamic-type-checks)).

The catch is the closed world: adding a class in the middle of the tree renumbers everything after it, invalidating every compiled range.

### Cohen Displays

*Store each class's ancestors in an array indexed by depth; a class T at depth d is an ancestor of x exactly when x's array holds T at index d.*

Each class gets its depth and a display of its ancestors from the root down to itself:

| Class | Depth | Display |
|---|---|---|
| Object | 0 | [Object] |
| Shape | 1 | [Object, Shape] |
| Polygon | 2 | [Object, Shape, Polygon] |
| Square | 3 | [Object, Shape, Polygon, Square] |

$$
x <: T \iff \mathit{depth}(x) \ge \mathit{depth}(T) \;\wedge\; \mathit{display}(x)[\mathit{depth}(T)] = T
$$

*In words: if x is deep enough to have an ancestor at T's level, look at that level and see whether it is T.* Since a class's ancestors never change after it loads, adding a new class only adds a new display; nothing is renumbered. That is why displays suit JVMs and CLRs.

The bounds test is the annoying part, and implementations remove it with a fixed-size or padded display. Jalapeño padded every display to at least 6 entries, which covered 98% of classes and removed the bounds check "in almost all cases"; "most dynamic type checks can be performed in four instructions" ([Alpern et al. 2001](https://static.usenix.org/events/jvm01/full_papers/alpern/alpern.pdf)). Wasmtime's Wasm GC type registry stores each type's path to the root and checks whether the supertype sits at index `supertypes(sup).len()` in the subtype's vector, which its author describes as `O(1)` subtype checking ([Wasmtime PR #8595, May 2024](https://bytecodealliance.github.io/zulip-archive/stream/225357-git-wasmtime/topic/wasmtime.20.2F.20PR.20.238595.20Wasmtime.28gc.29.3A.20Add.20support.20for.20superty.2E.2E.2E.html)).

### HotSpot Primary and Secondary Supers

*HotSpot keeps a fixed display of 8 superclass levels and a separate array for everything else, and stores in each class the byte offset where a subclass would record it, so one code sequence serves both cases.*

Each `Klass` has these fields ([klass.hpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/oops/klass.hpp)):

| Field | Holds |
|---|---|
| `_primary_supers[8]` | Display of superclasses at depths 0 to 7 (`_primary_super_limit = 8`) |
| `_secondary_supers` | Array of interfaces, and of superclasses deeper than 7 |
| `_secondary_super_cache` | One-element cache of the last secondary super that matched |
| `_super_check_offset` | Where a subclass stores *this* class: `&_primary_supers[depth]` for a shallow class, `&_secondary_super_cache` otherwise |
| `_secondary_supers_bitmap`, `_hash_slot` | The 2024 hash table (next section) |

The reference version of the check ([klass.inline.hpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/oops/klass.inline.hpp)):

```cpp
inline bool Klass::is_subtype_of(Klass* k) const {
  const juint off = k->super_check_offset();
  const juint secondary_offset = in_bytes(secondary_super_cache_offset());
  if (off == secondary_offset) {
    return search_secondary_supers(k);
  } else {
    Klass* sup = *(Klass**)( (address)this + off );
    return (sup == k);
  }
}
```

When `k` is a constant class, the JIT folds `off` into an immediate and the whole test is one load at a fixed offset from the object's class and one compare. When `k` is an interface, the same load reads the one-element cache; a hit answers immediately, and a miss falls into the secondary search.

```mermaid
flowchart TD
    A["load S = klass(x)"] --> B{"T is primary?<br/>(compile-time constant)"}
    B -- yes --> C["load S + T.super_check_offset<br/>== T ?"]
    C -- equal --> Y["subtype"]
    C -- not equal --> N["not a subtype"]
    B -- no --> D["secondary lookup<br/>(cache, then table or scan)"]
    D --> Y
    D --> N
```

The trouble was the secondary path before 2024. A negative lookup scanned the whole array, and a positive lookup that missed the cache wrote the cache. When two threads tested the same classes against two different interfaces, each kept overwriting the cache, "a cache line ping-pongs between cores, causing a severe slowdown" ([Haley, March 2024](https://mail.openjdk.org/pipermail/hotspot-dev/2024-March/085895.html)). Netflix's 2022 investigation showed both forms: false sharing with the neighbouring `_secondary_supers` field, and true sharing on the cache itself ([Netflix TechBlog](https://noise.getoto.net/2022/11/10/seeing-through-hardware-counters-a-journey-to-threefold-performance-increase/)). The data-layout side of this is the subject of [[Data Layout Optimization]].

### HotSpot's 2024 Hashed Secondary Supers Table

*Since JDK 23, each class's secondary supers array doubles as a compressed 64-slot hash table, with a 64-bit occupancy bitmap that answers most negative queries from one register.*

The design, by Andrew Haley ([RFR, March 2024](https://mail.openjdk.org/pipermail/hotspot-dev/2024-March/085895.html), [JDK-8180450](https://bugs.openjdk.org/browse/JDK-8180450)):

- **Hash slot per interface.** Every class gets `_hash_slot` in 0 to 63, computed once from its name with Java's `String.hashCode` and Fibonacci hashing (multiply by 2654435769, keep the top 6 bits). The name, not an address, is hashed so the value is stable from run to run, "because the hash value for a secondary superclass appears in generated code as a constant". `Cloneable` and `Serializable`, which every array implements, are pinned to slots 0 and 32 so they never sit next to each other ([klass.cpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/oops/klass.cpp)).
- **Bitmap per class.** A class's `_secondary_supers_bitmap` has bit $i$ set when some secondary super occupies slot $i$. Haley describes it as "a simple Bloom filter".
- **Compressed table.** Empty slots are dropped, so the table is the existing `_secondary_supers` array sorted by slot, and old code that scans it linearly still works. Collisions use linear probing.

The lookup ([klass.inline.hpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/oops/klass.inline.hpp)):

```cpp
inline bool Klass::lookup_secondary_supers_table(Klass* k) const {
  uintx bitmap = _secondary_supers_bitmap;
  constexpr int highest_bit_number = SECONDARY_SUPERS_TABLE_SIZE - 1;   // 63
  uint8_t slot = k->_hash_slot;
  uintx shifted_bitmap = bitmap << (highest_bit_number - slot);
  if (((shifted_bitmap >> highest_bit_number) & 1) == 0) {
    return false;                         // slot empty: definitely not a subtype
  }
  int index = population_count(shifted_bitmap) - 1;   // rank of the slot
  if (secondary_supers()->at(index) == k) {
    return true;                          // first probe hit
  }
  // ...check the next bit; if clear, not a subtype; else linear-probe fallback
}
```

*In words: shift the bitmap so T's slot lands in the top bit; if that bit is clear, T is not a secondary super. Otherwise the number of set bits at or below T's slot is T's position in the compressed array, so one load and one compare finish the common case.* In compiled code `slot` is a constant, so the shift is an immediate, and x86 and AArch64 test the top bit with a sign-flag branch and count with `popcnt`.

Measured in the review: positive lookups take "between 3 - 6 cycles, or about 0.9 - 1.8 ns" on current x86 and AArch64, negative ones about 3 to 5 cycles, against 10 to 47 cycles for a negative lookup in a class with 4 interfaces under the old scan. The old cache was slightly faster on a hit (3 to 4 cycles). Hashing adds a few milliseconds at startup, and Renaissance and SPECjvm differences were "immeasurably small". Vladimir Ivanov's survey found Java classes rarely have more than about 20 secondary supers, giving a collision rate around 0.25 ([RFR](https://mail.openjdk.org/pipermail/hotspot-dev/2024-March/085895.html)).

The first version covered C2 with a constant supertype. Follow-up JDK-8331341 extended it to C1 and the interpreter ([JDK-8331341](https://bugs.openjdk.org/browse/JDK-8331341)); the JDK 24 sources call the table lookup from twice as many x86 assembler sites as JDK 23's.

### Interfaces Elsewhere: Trits, Perfect Hashing and Bit Encodings

*Other designs for the DAG case trade memory for a guaranteed single probe, or move the work to class-load or link time.*

| Design | Data | Test | Notes |
|---|---|---|---|
| **Implements trits** (Jalapeño) | Per-class byte array indexed by interface id: YES, NO, MAYBE | One load; MAYBE resolved on first use and stored | Classes share an all-MAYBE array until they need their own; only 21% of types were ever tested against an interface ([Alpern et al.](https://static.usenix.org/events/jvm01/full_papers/alpern/alpern.pdf)) |
| **Perfect hashing** (Ducournau) | Per-class hash parameter $H_C$ and table of ancestor ids | `table_C[id_T & H_C] == id_T` | $H_C$ chosen so the class's ancestor ids don't collide; with bitwise AND, run-time overhead was about 3 to 8% over a coloring baseline, with modulo 17 to 80% because division is slow; adding a cache made it slower ([OOPSLA 2009](https://www.lirmm.fr/~ducour/Publis/RD-FM-JP-OOPSLA09.pdf)) |
| **Bit encodings** (Aït-Kaci; Vitek, Horspool, Krall) | A bit vector per type, chosen so a subtype's bits are a superset of its ancestors' | `(code(x) & code(T)) == code(T)` | Compact but computed offline over the whole hierarchy; the packed encoding tests in 4 instructions ([OOPSLA 1997](https://www.complang.tuwien.ac.at/andi/papers/oopsla_97.html)) |
| **PQ-encoding** (Zibin and Gil, OOPSLA 2001) | Several orderings of the types, built with PQ-trees | Range checks in one of the orderings | Generalizes preorder ranges to multiple inheritance in a closed world |

Perfect hashing is HotSpot's 2024 table taken to its limit: Ducournau picks a per-class mask so the first probe always answers, where HotSpot fixes the table at 64 slots and tolerates rare collisions in exchange for a constant, class-independent hash per interface.

### Caches in Front of the Slow Path

*When the general test is expensive, many runtimes stop trying to make it constant-time and instead cache (class, type) answers, globally or per call site.*

**C++ `dynamic_cast`.** The general case calls the runtime's `__dynamic_cast`, which walks `type_info` structures. Since Clang 17, a cast to a `final` class becomes a direct comparison of the vtable pointer, "in cases where the ABI requires the vtable for a class to be unique"; `-fno-assume-unique-vtables` turns it off, and it is not implemented for the Microsoft ABI ([Clang 17 release notes](https://releases.llvm.org/17.0.1/tools/clang/docs/ReleaseNotes.html)). Clang 18.1.3 at `-O2`:

```cpp
struct Shape { virtual ~Shape(); };
struct Square final : Shape { int side; };
struct Circle : Shape { int r; };
Square* asSquare(Shape* s) { return dynamic_cast<Square*>(s); }
Circle* asCircle(Shape* s) { return dynamic_cast<Circle*>(s); }
```

```asm
_Z8asSquareP5Shape:                    ; final target: one compare
    test  rdi, rdi
    je    .null
    mov   rax, rdi
    lea   rcx, [rip + _ZTV6Square+16]  ; Square's vtable address point
    cmp   qword ptr [rdi], rcx         ; object's vptr == Square's?
    je    .done
.null:
    xor   eax, eax
.done:
    ret

_Z8asCircleP5Shape:                    ; non-final target: runtime walk
    test  rdi, rdi
    je    .null2
    mov   rsi, qword ptr [rip + _ZTI5Shape@GOTPCREL]
    lea   rdx, [rip + _ZTI6Circle]
    xor   ecx, ecx
    jmp   __dynamic_cast@PLT
```

**Go type assertions.** An assertion to a concrete type compares the interface value's itab pointer against the one itab for that (concrete, interface) pair. An assertion to another interface needs the target interface's itab for the object's type, which the runtime finds in a global hash table of itabs (`getitab`, quadratic probing, built lazily) ([iface.go](https://go.dev/src/runtime/iface.go)). Since a change committed in October 2023 (Go 1.22), the compiler puts a per-site cache in front of that runtime call; the commit's benchmark went from 3.78 ns to 1.00 ns per assertion ([commit cbcf8ef](https://go.googlesource.com/go/+/cbcf8efa5f749b4e5bceda8682070cd9cf84bee5)). Go 1.24 on amd64:

```go
func IsSq(x Shape) bool    { _, ok := x.(*Sq); return ok }    // concrete target
func IsNamed(x Shape) bool { _, ok := x.(Named); return ok }  // interface target
```

```asm
a.IsSq:                                   ; whole function
    LEAQ  go:itab.*a.Sq,a.Shape(SB), CX   ; the itab for (*Sq, Shape)
    CMPQ  AX, CX                          ; AX = x's itab
    SETEQ AL
    RET

a.IsNamed:                                ; fast path, abridged
    MOVQ  8(AX), BX                       ; x's dynamic type, from its itab
    MOVQ  a..typeAssert.0(SB), CX         ; this site's cache
    MOVQ  (CX), DX                        ; cache mask
    MOVL  16(AX), SI                      ; type hash
probe:
    ANDQ  DX, SI ; SHLQ $4, SI
    MOVQ  8(SI)(CX*1), R8                 ; cached type in this slot
    CMPQ  R8, BX
    JEQ   hit                             ; hit: load cached itab, done
    TESTQ R8, R8 ; JNE probe              ; occupied by another type: next slot
    CALL  runtime.typeAssert(SB)          ; empty slot: ask the runtime
```

The runtime updates a site's cache only about 1 time in 1000 ("Only bother updating the cache ~1 in 1000 times"), less often as it grows, and publishes a rebuilt table with compare-and-swap, so cold sites never allocate and hot sites stop writing once warm ([iface.go](https://go.dev/src/runtime/iface.go)). Type switches on interfaces get the same per-site cache, storing the matching case index.

**.NET casts.** CoreCLR's casting helpers are C#. `IsInstanceOfClass` walks the parent chain four steps per loop iteration, and `IsInstanceOfInterface` scans the interface map four entries at a time, neither touching a cache; variant generic interfaces, type parameters and other unusual targets go to a global `CastCache` keyed on (source type, target type) ([CastHelpers.cs](https://source.dot.net/System.Private.CoreLib/src/System/Runtime/CompilerServices/CastHelpers.cs.html)). The cache is lock-free: buckets of 8 entries, Fibonacci hashing of the two type handles, and a per-entry version number that writers make odd while writing, so readers retry on a torn read ([CastCache.cs](https://source.dot.net/System.Private.CoreLib/src/libraries/System.Private.CoreLib/src/System/Runtime/CompilerServices/CastCache.cs.html)). Its .NET 5 introduction took `o is IReadOnlyCollection<int>` on a `List<string>` from 56 ns to 3.4 ns ([Performance Improvements in .NET 5](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-5)).

Note the design choice: .NET does not use a display for classes at all, betting that class chains are short and the unrolled walk usually ends in one or two steps.

### WebAssembly GC: Designing the Language Around the Test

*Wasm GC's casts (`ref.test`, `ref.cast`, `br_on_cast`) must run on any engine with predictable cost, so the type system was shaped to make Cohen displays always work.*

- **One declared supertype.** The syntax `sub final? $t* comptype` allows a list of supertypes, but "for the MVP, it is restricted to at most one supertype", so declared types form a forest. The MVP text then spells out the display check: each RTT (run-time type descriptor) carries "a vector of its (direct and indirect) super-RTTs", and a cast checks `n1 >= n2` and compares the `n2`-th entry, noting that multiple supertypes would need "more complex tests" ([GC MVP](https://github.com/WebAssembly/gc/blob/main/proposals/gc/MVP.md)).
- **Final types.** A subtype is only valid if "no supertype is final", so a type marked `final` has no subtypes and a cast to it needs only one descriptor compare, the same move as Clang's `final` optimization ([GC MVP](https://github.com/WebAssembly/gc/blob/main/proposals/gc/MVP.md)).
- **A depth cap.** Engines agreed to limit subtyping depth. In the discussion, one engine implementer preferred 31 to leave room for bit-packing the depth into value types; the OCaml backend's author asked above all for a known cast cost, while Dart's representative and others said 31 was too low; the group settled on 63, which "allows depth to fit in future RTT representation bits", with room to raise it later ([WebAssembly/gc #335](https://github.com/WebAssembly/gc/issues/335)). The Rust `wasmparser` crate enforces `MAX_WASM_SUBTYPING_DEPTH = 63`, a limit "agreed upon with other engines for consistency" ([limits.rs](https://codebrowser.dev/rust/crates/wasmparser/src/limits.rs.html)).
- **Producers adapt.** Because the Wasm type graph only expresses single inheritance, a compiler targeting Wasm GC from a language with interfaces has to lower interface tests itself, for example to class-id range checks when it compiles the whole program at once.

### Removing Checks in the Compiler

*The cheapest check is the one the optimizer proves redundant, so JITs model type tests as first-class IR operations that fold when types are known.*

Jalapeño's optimizing compiler resolved a check at compile time when the object was known to be null, came from a `new` of a known class, or had just passed an `instanceof` for the same type, and inlining exposed more such cases ([Alpern et al. 2001](https://static.usenix.org/events/jvm01/full_papers/alpern/alpern.pdf)). HotSpot's C2 represents the check as a `SubTypeCheck` node whose type computation folds it to true or false when the classes involved are known ([subtypenode.cpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/opto/subtypenode.cpp)). The same facts that power devirtualization ([[Virtual and Interface Dispatch]]): exact types after allocation, `final` classes, and class hierarchy analysis guarded by [[Deoptimization and Speculation]], all remove casts as well as virtual calls.

---

## ***Where It Is Now***

---

*As of December 2026: the 2024 HotSpot table is the default and backported, but HotSpot still keeps the old one-element cache and an open issue reports a regression from it; Go, .NET and Clang lean on caches and `final`; Wasm GC fixed its limits.*

- **HotSpot.** `UseSecondarySupersTable` is a diagnostic flag that defaults to on wherever the platform supports it, which in current mainline is x86-64, AArch64, RISC-V, PPC64 and s390x (z196 or later) but not 32-bit ARM ([arguments.cpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/runtime/arguments.cpp), [globals.hpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/runtime/globals.hpp), per-CPU `vm_version` headers). The table is in JDK 23's sources and not JDK 22's; the fix was backported to JDK 21.0.8 as JDK-8351340 ([JDK-8180450](https://bugs.openjdk.org/browse/JDK-8180450)).
- **The old cache survives.** `_secondary_super_cache` and `UseSecondarySupersCache` are still in mainline. Haley wrote in April 2024, "I want to delete the secondary supers cache soon" ([hotspot-dev](https://mail.openjdk.org/pipermail/hotspot-dev/2024-April/087822.html)). The open issue JDK-8374705 (affects 25, 26, 27; unresolved at the time of writing) reports JDK 21 ahead of both JDK 17 and JDK 25 on single-interface casts, blames C2 still probing the single-slot cache, and proposes either dropping that probe or using the slot deliberately for single-interface queries ([JDK-8374705](https://bugs.openjdk.org/browse/JDK-8374705)).
- **Go.** Per-site caches for interface assertions and type switches are in current releases; the Go 1.24 output above shows the inline probe before `runtime.typeAssert`.
- **.NET.** Class and interface checks are unrolled scans in managed code, with the lock-free `CastCache` for the rest ([CastHelpers.cs](https://source.dot.net/System.Private.CoreLib/src/System/Runtime/CompilerServices/CastHelpers.cs.html)).
- **C++.** Clang's `final`-class `dynamic_cast` is on by default for the Itanium ABI since Clang 17; general casts still call `__dynamic_cast`.
- **Wasm GC.** Depth 63 is the cross-engine limit; Wasmtime has constant-time supertype vectors since May 2024.
- **Theory, retold.** Andy Wingo's February 2026 post restates the field's two workhorses, DFS numbering for closed worlds and Cohen displays for open ones, for implementers of Wasm-targeting compilers ([wingolog](https://www.wingolog.org/archives/2026/02/18/two-mechanisms-for-dynamic-type-checks)).

---

## ***Trade-offs & Open Problems***

---

*No scheme wins everywhere: the closed-world tricks are fastest but break with dynamic loading, the open-world ones pay in memory or in cache traffic, and concurrency turned cache writes into a scalability risk.*

| Choice | Gains | Costs |
|---|---|---|
| Preorder ranges | One subtract and compare, two ints per type | Needs the whole hierarchy; interfaces need several ranges; renumbering on load |
| Displays | Constant time, open world, simple | Depth limit or bounds check; useless for interfaces |
| Search + one-element cache | Tiny memory | Negative tests are linear; cache writes bounce cache lines between cores |
| Hashed table + bitmap (HotSpot) | Constant expected time, fast negatives, no writes | Collisions fall back to probing; slightly slower than a cache hit; hash must be stable across runs for AOT and CDS |
| Perfect hashing | One probe guaranteed | Finding the per-class parameter costs load time; modulo variant slow |
| Global or per-site caches | Handles any type relation, including variance | Warm-up, memory, and write traffic on update |

Open problems:

- **Writes on the read path.** Any cache that a type check writes is shared mutable state. HotSpot moved away from it; Go limits writes by sampling; .NET versions entries. Whether a check may write at all is a design decision with multi-core consequences ([Netflix](https://noise.getoto.net/2022/11/10/seeing-through-hardware-counters-a-journey-to-threefold-performance-increase/), [Red Hat](https://redhatperf.github.io/post/type-check-scalability-issue)).
- **[[Pattern Matching Compilation|Pattern matching]] shifts the mix.** A `switch` over sealed types tests case after case, so most tests fail; schemes tuned for hits (one-element caches) do worst there, which Haley cited against the old cache ([RFR](https://mail.openjdk.org/pipermail/hotspot-dev/2024-March/085895.html)).
- **Interfaces in closed-world targets.** Wasm GC's single-supertype rule means every producer reinvents interface tests in user code; Wasm-level support for multiple supertypes would need a new encoding with the same predictable cost.
- **Profiling blind spots.** Red Hat found Java Flight Recorder gave no useful stacks and async-profiler produced broken ones inside type-check stubs, which hid the problem ([Red Hat](https://redhatperf.github.io/post/type-check-scalability-issue)); see [[Sampling Profilers and Safepoint Bias]].
- **Generic variance.** Covariant arrays and variant generic interfaces in .NET make "is A a subtype of B" depend on type arguments, which is why the general .NET path is a cache rather than an encoding; see [[Generic Variance and Reified Casts]].

---

## ***Resources***

---

*Primary sources first, then implementation code and current discussion.*

**Papers**

- Cohen, "Type-Extension Type Tests Can Be Performed in Constant Time", TOPLAS 1991 ([IBM record](https://researcher.draco.res.ibm.com/publications/type-extension-type-test-can-be-performed-in-constant-time)).
- Aït-Kaci, Boyer, Lincoln, Nasr, "Efficient Implementation of Lattice Operations", TOPLAS 1989 ([SRI](https://www.csl.sri.com/papers/toplas89)).
- Vitek, Horspool, Krall, "Efficient Type Inclusion Tests", OOPSLA 1997 ([page](https://www.complang.tuwien.ac.at/andi/papers/oopsla_97.html), [code](https://www.complang.tuwien.ac.at/andi/typecheck/index.html)).
- Alpern, Cocchi, Grove, "Dynamic Type Checking in Jalapeño", JVM '01 ([PDF](https://static.usenix.org/events/jvm01/full_papers/alpern/alpern.pdf)).
- Click, Rose, "Fast Subtype Checking in the HotSpot JVM", Java Grande 2002 ([researchr](https://researchr.org/publication/ClickR02)).
- Ducournau, Morandat, Privat, "Empirical Assessment of Object-Oriented Implementations with Multiple Inheritance and Static Typing", OOPSLA 2009 ([PDF](https://www.lirmm.fr/~ducour/Publis/RD-FM-JP-OOPSLA09.pdf)).
- Ducournau, "Implementing Statically Typed Object-Oriented Programming Languages", ACM Computing Surveys 2011 ([DOI](https://www.doi.org/10.1145/1922649.1922655)).

**HotSpot**

- [klass.hpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/oops/klass.hpp), [klass.inline.hpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/oops/klass.inline.hpp), [klass.cpp](https://github.com/openjdk/jdk/blob/master/src/hotspot/share/oops/klass.cpp): fields, lookup, hash slot.
- [JDK-8180450 review thread](https://mail.openjdk.org/pipermail/hotspot-dev/2024-March/085895.html), [JDK-8180450](https://bugs.openjdk.org/browse/JDK-8180450), [JDK-8331341](https://bugs.openjdk.org/browse/JDK-8331341), [JDK-8374705](https://bugs.openjdk.org/browse/JDK-8374705).
- Netflix, "Seeing through hardware counters" (2022) ([copy](https://noise.getoto.net/2022/11/10/seeing-through-hardware-counters-a-journey-to-threefold-performance-increase/)); Red Hat, "Journey to a N-fold improvement due to a stealthy scalability issue" (2022) ([post](https://redhatperf.github.io/post/type-check-scalability-issue)).

**Other runtimes**

- Go: [runtime/iface.go](https://go.dev/src/runtime/iface.go), [type-assert cache commit](https://go.googlesource.com/go/+/cbcf8efa5f749b4e5bceda8682070cd9cf84bee5).
- .NET: [CastHelpers.cs](https://source.dot.net/System.Private.CoreLib/src/System/Runtime/CompilerServices/CastHelpers.cs.html), [CastCache.cs](https://source.dot.net/System.Private.CoreLib/src/libraries/System.Private.CoreLib/src/System/Runtime/CompilerServices/CastCache.cs.html), [Performance Improvements in .NET 5](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-5).
- C++ / LLVM: [Clang 17 release notes](https://releases.llvm.org/17.0.1/tools/clang/docs/ReleaseNotes.html), [LLVM-style RTTI](https://llvm.org/docs/HowToSetUpLLVMStyleRTTI.html).
- Dart: [Type Testing Stubs](https://dart.googlesource.com/sdk/+/refs/tags/3.6.0-113.0.dev/runtime/docs/compiler/type_testing_stubs.md).
- Wasm GC: [MVP casting semantics](https://github.com/WebAssembly/gc/blob/main/proposals/gc/MVP.md), [limits discussion #335](https://github.com/WebAssembly/gc/issues/335), [wasmparser limits](https://codebrowser.dev/rust/crates/wasmparser/src/limits.rs.html), [Wasmtime PR #8595](https://bytecodealliance.github.io/zulip-archive/stream/225357-git-wasmtime/topic/wasmtime.20.2F.20PR.20.238595.20Wasmtime.28gc.29.3A.20Add.20support.20for.20superty.2E.2E.2E.html).

**Explainers**

- Andy Wingo, "Two mechanisms for dynamic type checks" (Feb 2026) ([wingolog](https://www.wingolog.org/archives/2026/02/18/two-mechanisms-for-dynamic-type-checks)).

---

## ***Related Notes***

---

*Where type tests sit next to dispatch, speculation and the type system.*

- [[Virtual and Interface Dispatch]] — The sibling problem: picking a method by class rather than testing a class; itables and Go itabs appear in both.
- [[Inline Caches and Code Patching]] — Per-site caching of type answers, the idea Go's assertion caches reuse.
- [[Deoptimization and Speculation]] — How JITs fold casts using class hierarchy facts that later class loading can break.
- [[Type Systems and Inference]] — Static subtyping in the checker; this note is its run-time counterpart.
- [[WebAssembly]] — Wasm GC's cast instructions and the single-supertype design.
- [[Closed-World AOT Compilation]] — The setting where preorder range checks are safe.
- [[Data Layout Optimization]] — False sharing, the root of HotSpot's secondary super cache problem.
- [[Sampling Profilers and Safepoint Bias]] — Why the type-check slowdown was hard to see in profiles.
- [[Value Types and Flattening]] — Value classes are final, so a test against one is a single class compare.
- [[Swift Witness Tables and Resilience]] — Swift's protocol conformance records and how `as? P` searches them at run time.
- [[Pattern Matching Compilation]] — How `switch` and `match` become ordered chains of these tests, and why Java's `typeSwitch` is a linear `instanceof` run.
- [[Generic Variance and Reified Casts]] — Which casts exist in the first place: covariant array stores, javac's inserted `checkcast`s for erased generics, and .NET's variant interface casts.
- [[Runtime Type Metadata and Reflection]] — The type records these checks read, from Itanium typeinfo to HotSpot's Klass and Go's `abi.Type`.
- [[Set-Theoretic Types]] — Static subtyping as set inclusion over unions, intersections and negations, decided by emptiness checks rather than tag tests.
- [[Higher-Order Contracts]] — Function contracts flip blame at argument positions, the run-time twin of contravariant subtyping.
