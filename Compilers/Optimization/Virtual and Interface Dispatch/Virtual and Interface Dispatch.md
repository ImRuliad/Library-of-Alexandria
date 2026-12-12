---
tags:
  - compilers
  - optimization
  - dispatch
  - vtables
  - itables
  - devirtualization
  - guarded-inlining
  - cpp-abi
  - hotspot
  - dotnet
  - llvm
  - go
  - rust
  - dart
status: complete
sources:
  - https://itanium-cxx-abi.github.io/cxx-abi/abi.html
  - https://static.aminer.org/pdf/PDF/000/522/086/the_direct_cost_of_virtual_function_calls_in_c.pdf
  - https://webhome.cs.uvic.ca/~nigelh/Publications/cdt95.pdf
  - https://cseweb.ucsd.edu/~calder/abstracts/POPL-94.html
  - https://projectsweb.cs.washington.edu/research/projects/cecil/www/pubs/hierarchy.html
  - https://research.google/pubs/fast-static-analysis-of-c-virtual-function-calls
  - https://researcher.watson.ibm.com/publications/efficient-implementation-of-java-interfaces-invokeinterface-considered-harmless
  - https://research.swtch.com/interfaces
  - https://github.com/dotnet/runtime/blob/e85a67216aefdb3000a3d5b99512e5e791e7b9fb/docs/design/coreclr/botr/virtual-stub-dispatch.md
  - https://mail.openjdk.org/pipermail/hotspot-dev/2023-May/073474.html
  - https://mail.openjdk.org/pipermail/hotspot-dev/2024-November/097773.html
  - https://mail.openjdk.org/pipermail/hotspot-compiler-dev/2020-February/036902.html
  - https://llvm.org/docs/TypeMetadata.html
  - https://clang.llvm.org/docs/LTOVisibility.html
  - https://arxiv.org/pdf/2003.04228
  - https://discourse.llvm.org/t/rfc-dynamic-type-profiling-and-optimizations-in-llvm/74600
  - https://discourse.llvm.org/t/rfc-vtable-type-profiling-for-samplefdo/87283
  - https://llvm.org/devmtg/2021-11/slides/2021-RelativeVTablesinC.pdf
  - https://dart.googlesource.com/sdk/+/stable/runtime/vm/compiler/aot/dispatch_table_generator.cc
  - https://rust-lang.github.io/rfcs/3324-dyn-upcasting.html
  - https://lwn.net/Articles/1016365
  - https://openjdk.org/jeps/450
  - https://forums.swift.org/t/what-are-the-benefits-of-witness-table-over-vtable/78562
  - https://github.com/apple/swift/blob/master/docs/OptimizationTips.rst
  - https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-10/runtime
  - https://startdebugging.net/2026/09/dotnet-11-jit-devirtualizes-generic-virtual-methods/
  - https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-8/
  - https://openjdk.org/jeps/519
created: 2026-12-10
updated: 2026-12-12
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Dispatch Is a Table Lookup|Dispatch Is a Table Lookup]]
    - [[#Why Single Inheritance Is Easy|Why Single Inheritance Is Easy]]
    - [[#Why Interfaces Are Hard|Why Interfaces Are Hard]]
    - [[#What a Dispatch Costs on Real Hardware|What a Dispatch Costs on Real Hardware]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#C++ Vtables Under the Itanium ABI|C++ Vtables Under the Itanium ABI]]
    - [[#Java Vtables and Itables in HotSpot|Java Vtables and Itables in HotSpot]]
    - [[#Other Answers to Interface Dispatch|Other Answers to Interface Dispatch]]
    - [[#Selector-Indexed Tables and Row Displacement|Selector-Indexed Tables and Row Displacement]]
    - [[#Static Devirtualization|Static Devirtualization]]
    - [[#Guarded Devirtualization and Inlining|Guarded Devirtualization and Inlining]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A virtual or interface call picks its target from the receiver's run-time class. Compilers make that cheap with precomputed tables, and make it disappear with devirtualization: proving or guessing the class so the call becomes direct and can be inlined.*

- **Vtables.** With single inheritance, each class gets an array of method pointers and every override keeps its parent's slot. A virtual call is two loads and an indirect call: load the class pointer from the object, load the slot, call. That is the whole C++ and Java `invokevirtual` story ([Itanium C++ ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html), [Driesen and Hölzle 1996](https://static.aminer.org/pdf/PDF/000/522/086/the_direct_cost_of_virtual_function_calls_in_c.pdf)).
- **Interfaces break the slot trick.** A class can implement many interfaces, so no single slot number works for an interface method in every implementing class. Runtimes answer with **itables** searched at call time (HotSpot), **hashed tables** with conflict stubs (Jikes RVM's IMT), **per-pair tables built lazily** (Go's itabs), **fat pointers** that carry the table (Rust `dyn`), or **call-site stubs and caches** (.NET virtual stub dispatch).
- **Global tables.** A third family numbers every selector and packs all classes' rows into one shared array by **row displacement**; Dart's AOT compiler does this today ([dispatch_table_generator.cc](https://dart.googlesource.com/sdk/+/stable/runtime/vm/compiler/aot/dispatch_table_generator.cc)).
- **Devirtualization is the real win.** The table lookup is rarely the cost; the lost inlining is. Static devirtualization uses known types, `final`, class hierarchy analysis and whole-program information (LLVM's whole-program devirtualization). Guarded devirtualization tests the likely class or vtable and inlines the fast path, from profiles (HotSpot, .NET Dynamic PGO, LLVM indirect-call promotion).
- **Late 2026.** LLVM compares vtable pointers instead of function pointers in promoted calls and is wiring the same into sample-based PGO; .NET 10 and 11 devirtualize array interfaces and generic virtual methods; HotSpot's 2024 attempt to replace the linear itable scan with hashing found prediction, not lookup structure, decides the cost.

---

## ***The Problem***

---

*Object-oriented code says "call `area()` on whatever this is". The compiler usually cannot see what it is, so the call target is decided at run time, and an unknown target blocks inlining and every optimization that follows it.*

Take a C++ function that sums two virtual calls:

```cpp
struct Shape {
  virtual double area() const = 0;
  virtual double perimeter() const = 0;
  virtual ~Shape();
};
double total(const Shape& s) { return s.area() + s.perimeter(); }
```

Clang 18 at `-O2` compiles `total` to two indirect calls, each through a freshly loaded vtable pointer (actual output, unwind directives removed):

```asm
_Z5totalRK5Shape:
    push  rbx
    sub   rsp, 16
    mov   rbx, rdi
    mov   rax, qword ptr [rdi]      ; load vptr
    call  qword ptr [rax]           ; slot 0: area()
    movsd qword ptr [rsp + 8], xmm0
    mov   rax, qword ptr [rbx]      ; load vptr AGAIN
    mov   rdi, rbx
    call  qword ptr [rax + 8]       ; slot 1: perimeter()
    addsd xmm0, qword ptr [rsp + 8]
    add   rsp, 16
    pop   rbx
    ret
```

Three costs show up even in this tiny function:

1. **Dependent loads before the call.** The target address needs the object, then the vtable. On a modern core that chain is cheap only if the branch predictor guesses the target ([Driesen and Hölzle](https://static.aminer.org/pdf/PDF/000/522/086/the_direct_cost_of_virtual_function_calls_in_c.pdf)).
2. **Lost inlining.** If `s` were a `Square` whose `area()` is `side * side`, inlining would turn the call into one multiply. Through the vtable, the compiler sees nothing, so it also cannot do [[Escape Analysis]], constant folding or [[Vectorization]] across the call.
3. **Conservative reloads.** The second `mov rax, [rbx]` exists because, as far as the C++ object model lets the compiler assume by default, `area()` might have replaced the object with another of a different dynamic type (placement `new`). Fixing that needs a language-level guarantee (see [[#Static Devirtualization|Static Devirtualization]]).

Interfaces make the first cost worse (the slot is not fixed), and managed runtimes add a fourth constraint: classes load at run time, so any proof that "only one class implements this" can be broken later and must be undone ([[Deoptimization and Speculation]]).

---

## ***Foundations***

---

*Four ideas carry the rest: dispatch as a two-dimensional table, the prefix property that makes single inheritance a one-dimensional lookup, the reason interfaces lose that property, and the hardware cost of an indirect call.*

### Dispatch Is a Table Lookup

*Every dispatch scheme is a compressed encoding of one big function from (class, selector) to method.*

$$
\mathit{dispatch} : C \times S \to M \cup \{\bot\}
$$

*In words: given the receiver's class and the method name (the selector), return the method to run, or "message not understood".* The obvious encoding, **selector table indexing (STI)**, stores the full $|C| \times |S|$ array. It dispatches in about four instructions but is enormous: Vitek and Horspool computed 16 MB of tables for the ObjectWorks Smalltalk library and noted such tables are "typically more than 90%" empty ([Vitek and Horspool 1995](https://webhome.cs.uvic.ca/~nigelh/Publications/cdt95.pdf)). Every practical scheme is a way to keep the fast lookup and drop the empty cells.

| Scheme | What it stores | Lookup | Who uses it |
|---|---|---|---|
| Method lookup + cache | Per-class method dictionaries | Hash probe, cached per site or globally | Smalltalk, Python, JS slow paths |
| [[Inline Caches and Code Patching\|Inline cache]] | Last class and target at each call site | Compare and jump | Self, HotSpot, V8, .NET |
| **Vtable** | One row per class, columns only for that class's own virtual methods | Two loads | C++, Java `invokevirtual`, C#, Swift classes |
| **Itable / interface table** | Per (class, interface) row | Search or hash, then load | Java `invokeinterface`, Go, Rust `dyn` |
| **Compressed global table** | All rows packed into one array | Load cid, add selector offset, load | Dart AOT, research systems |

### Why Single Inheritance Is Easy

*If a subclass's table starts with its parent's table, a method keeps its slot number in every subclass, so the call site can use a constant index.*

Number a class's virtual methods in declaration order; a subclass copies its parent's numbering, replaces the entries it overrides and appends new methods. Then for any class $D$ that derives from $B$, slot $i$ of $D$'s table means the same method name as slot $i$ of $B$'s table. That **prefix property** turns the 2-D lookup into "load row pointer, load column $i$". The Itanium C++ ABI and HotSpot's vtables both follow it ([Itanium ABI §2.5](https://itanium-cxx-abi.github.io/cxx-abi/abi.html)).

```mermaid
flowchart LR
    subgraph SV["Shape vtable"]
      S0["0: area = pure"] --- S1["1: perimeter = pure"]
    end
    subgraph QV["Square vtable"]
      Q0["0: Square::area"] --- Q1["1: Square::perimeter"] --- Q2["2: Square::diagonal (new)"]
    end
    S0 -. same slot .-> Q0
    S1 -. same slot .-> Q1
```

C++ multiple inheritance keeps the property per base by giving an object one vptr per non-primary base and adjusting `this` with **thunks**, small entry points that add an offset before jumping to the real method ([Itanium ABI §1.1, §2.5](https://itanium-cxx-abi.github.io/cxx-abi/abi.html)).

### Why Interfaces Are Hard

*A class implements several interfaces, and each interface is implemented by unrelated classes, so no slot numbering can be a prefix of every implementing class's table.*

Interface `Comparable.compareTo` might be slot 7 in `String` and slot 3 in `Integer`, because those classes have unrelated superclass chains. The call site knows only the interface and the method. So interface dispatch needs one more step: find the right row for *this* interface inside *this* class, then index it. The design space is about how to make that step cheap in time and space:

| Approach | Extra step | Space | Example |
|---|---|---|---|
| Search the class's list of implemented interfaces | Linear scan, usually short | Small | HotSpot itable stubs |
| Hash the interface method into a fixed-size per-class table | One load; rare conflict stub | Fixed per class | Jikes RVM IMT |
| Build each (interface, class) table on first conversion | Done at conversion, cached | Only pairs actually used | Go itabs |
| Pass the table with the pointer | None at call time | Two words per reference | Rust `dyn Trait`, Go interface values |
| Cache at the call site | Compare and jump, else shared cache | Stubs per site | .NET virtual stub dispatch |

The same row-finding problem shows up without a call: `x instanceof Comparable` asks whether the row exists at all, which is the subject of [[Subtype Checking]].

### What a Dispatch Costs on Real Hardware

*The instructions are few; what matters is the dependency chain through two loads into an indirect branch, and whether the branch predictor guesses the target.*

Driesen and Hölzle modelled a C++ virtual call (in the multiple-inheritance form with a `this` delta) as a chain whose worst case is

$$
T_{\text{vcall}} \approx 2L + B + 1
$$

*In words: two load latencies $L$ back to back, plus a branch-misprediction penalty $B$, plus one cycle; when the branch target buffer predicts the target correctly, $B$ drops out and the cost is $2L + 1$.* They measured a median of 5.2% of execution time spent in dispatch for their C++ benchmarks and 13.7% (maximum 47%) when every function was made virtual ([OOPSLA 1996](https://static.aminer.org/pdf/PDF/000/522/086/the_direct_cost_of_virtual_function_calls_in_c.pdf)). Thirty years on, the same rule holds: Andrew Haley found HotSpot's megamorphic interface calls ran at 4 to 5 ns in a JMH benchmark only because the targets were predictable, and took about four times as long once the call pattern was randomized ([hotspot-dev, Nov 2024](https://mail.openjdk.org/pipermail/hotspot-dev/2024-November/097773.html)). [[Microarchitectural Performance Models]] covers how predictors and load latency combine; [[Spectre Mitigations in Compilers]] covers why some builds turn every indirect call into a slower retpoline.

---

## ***How We Got Here***

---

*Dynamic languages spent the 1980s making lookup fast with caches; C++ fixed slots at compile time; the 1990s measured the cost and invented class hierarchy analysis; Java's interfaces revived table design; and since 2015 the work has moved into link-time and profile-guided devirtualization.*

```mermaid
timeline
    title Virtual and interface dispatch
    1984 : Deutsch and Schiffman - inline caches for Smalltalk sends
    1994 : Calder and Grunwald - measure and predict indirect calls in C++
    1995 : Dean, Grove, Chambers - class hierarchy analysis
         : Vitek and Horspool - compact selector-indexed tables
    1996 : Driesen and Hoelzle - direct cost of C++ virtual calls
         : Bacon and Sweeney - RTA resolves 71% of virtual calls
    2001 : Alpern et al. - hashed interface method tables in Jikes RVM
    2009 : Go itabs built lazily per interface and type pair
    2020 : C2 polymorphic guarded inlining proposal
         : Invariant vptrs modelled in LLVM
    2021 : Relative vtables halve vtable size on Fuchsia
    2023 : .NET 8 turns Dynamic PGO on by default
         : HotSpot itable stub scans once instead of twice
    2024 : LLVM vtable-based indirect call promotion
         : HotSpot hashed itable experiment, negative result
    2025 : Rust trait upcasting stable, vtable profiling for SampleFDO proposed
    2026 : .NET 11 devirtualizes generic virtual methods
```

- **Caches before tables (1984).** Smalltalk-80 implementations looked methods up by name and cached the answer at the call site, which is the origin of [[Inline Caches and Code Patching]].
- **Indirect calls as a hardware problem (1994).** Calder and Grunwald measured C++ programs and found that better prediction of indirect calls, plus compile-time "if" tests for the likely target, could double the instructions between mispredicted control transfers ([POPL 1994](https://cseweb.ucsd.edu/~calder/abstracts/POPL-94.html)). That if-test is the ancestor of every guarded devirtualization below.
- **Static analysis of the hierarchy (1995 to 1996).** Dean, Grove and Chambers showed that knowing the whole class hierarchy lets a compiler bind calls whose selector has only one possible override ([ECOOP 1995](https://projectsweb.cs.washington.edu/research/projects/cecil/www/pubs/hierarchy.html)). Bacon and Sweeney added which classes are actually instantiated (Rapid Type Analysis); their most precise algorithm resolved 71% of virtual calls in C++ programs ([OOPSLA 1996](https://research.google/pubs/fast-static-analysis-of-c-virtual-function-calls)). [[Call Graph Construction]] treats CHA and RTA in depth.
- **Tables for dynamic languages (1995).** Vitek and Horspool compared selector coloring, row displacement and compact tables, shrinking ObjectWorks's dispatch tables from megabytes to a few hundred KB ([Vitek and Horspool](https://webhome.cs.uvic.ca/~nigelh/Publications/cdt95.pdf)).
- **Java interfaces (2001).** Alpern, Cocchi, Fink, Grove and Lieber argued that `invokeinterface` need not be slower than `invokevirtual` if each class carries a small hashed **interface method table** with conflict-resolution stubs ([IBM Research](https://researcher.watson.ibm.com/publications/efficient-implementation-of-java-interfaces-invokeinterface-considered-harmless)).
- **Structural interfaces (2009).** Go, whose types implement interfaces implicitly, builds an itab for each (interface, concrete type) pair on first use, because "there are too many (interface type, concrete type) pairs, and most won't be needed" ([Cox](https://research.swtch.com/interfaces)).
- **Link time and profiles (2015 on).** LLVM gained type metadata so link-time optimization can see all vtables a call might use ([Type Metadata](https://llvm.org/docs/TypeMetadata.html)); Google modelled vptr invariance ([Padlewski et al.](https://arxiv.org/pdf/2003.04228)); and profile-guided promotion moved from function-pointer to vtable-pointer comparisons ([Liu et al., 2023 RFC](https://discourse.llvm.org/t/rfc-dynamic-type-profiling-and-optimizations-in-llvm/74600)).

---

## ***How It Works***

---

*Six pieces: the C++ vtable, Java's vtables and itables, the other interface schemes, global selector tables, static devirtualization, and guarded devirtualization.*

### C++ Vtables Under the Itanium ABI

*GCC and Clang on non-Windows targets lay out vtables as the Itanium C++ ABI says, so code from different compilers can call each other's virtual functions.*

A vtable is a read-only array of fixed components. In order ([Itanium ABI §2.5.2](https://itanium-cxx-abi.github.io/cxx-abi/abi.html)):

| Component | Present when | Purpose |
|---|---|---|
| vcall offsets | Virtual bases with overridden functions | Adjust `this` when the overrider lives in a different subobject |
| vbase offsets | Class has virtual bases | Find each virtual base subobject |
| offset-to-top | Always | Distance from this vptr to the start of the whole object (used by `dynamic_cast<void*>`) |
| typeinfo pointer | Always (zero if no RTTI) | RTTI for `typeid` and `dynamic_cast` |
| virtual function pointers | Always | Slots in declaration order; the object's vptr points here (the **address point**) |

The address point "may not be the beginning of the virtual table": the components above it sit at negative offsets, which is why slot 0 is at `[vptr + 0]` in the assembly above. The class's own (**primary**) table and copies for its non-primary bases (**secondary** tables) form a **virtual table group**; entries in secondary tables point at thunks that adjust `this` first ([Itanium ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html)).

The LLVM IR Clang emits for `total` (Clang 18, `-O2`) shows the two-load pattern directly:

```llvm
%2 = load ptr, ptr %0, align 8, !tbaa !5          ; vptr
%3 = load ptr, ptr %2, align 8                    ; slot 0
%4 = tail call noundef double %3(ptr noundef nonnull align 8 dereferenceable(8) %0)
%5 = load ptr, ptr %0, align 8, !tbaa !5          ; vptr reloaded
%6 = getelementptr inbounds ptr, ptr %5, i64 1    ; slot 1
%7 = load ptr, ptr %6, align 8
%8 = tail call noundef double %7(ptr noundef nonnull align 8 dereferenceable(8) %0)
```

Windows uses the Microsoft C++ ABI with a different layout, and Fuchsia uses **relative vtables**, where each slot is a 32-bit offset from the vtable instead of a 64-bit pointer. That needs no dynamic relocations, so vtables become truly read-only and shared, halves their size on 64-bit targets, and saved about 20 MB (1.1%) of memory across Fuchsia, at the price of an extra add per call and an ABI break ([Chan, LLVM Dev 2021](https://llvm.org/devmtg/2021-11/slides/2021-RelativeVTablesinC.pdf)). [[Calling Conventions and ABIs]] places vtable layout in the wider ABI.

### Java Vtables and Itables in HotSpot

*HotSpot keeps a vtable and an itable inside each class's metadata. Virtual calls use the vtable like C++; interface calls must first find the right part of the itable.*

**Layout.** Each `InstanceKlass` ends with its vtable (an array of `Method*`, prefix-ordered by superclass) followed by its itable. The itable starts with a list of (interface, offset) pairs, terminated by a null entry, and then, for each interface, the array of `Method*` for that interface's methods in the interface's own order ([klassVtable.cpp](https://android.googlesource.com/platform/libcore/+/26881980fde/src/hotspot/share/oops/klassVtable.cpp)).

**Call sites.** A compiled `invokevirtual` or `invokeinterface` starts as an [[Inline Caches and Code Patching|inline cache]]; only when a site goes megamorphic does it jump to a shared **vtable stub** or **itable stub** for its slot. The vtable stub is the C++ sequence: load the receiver's klass, load `Method*` from the vtable slot, jump to its compiled entry. The itable stub has to search:

1. Load the receiver's klass.
2. Walk the (interface, offset) list until the entry for the resolved interface is found, which also proves the receiver implements it. HotSpot's source calls the two interfaces REFC (the one the call site resolved) and DEFC (the one that declares the method), and checks both. If the walk misses, the stub jumps to the handle-wrong-method stub, which re-resolves the call so that the runtime raises `IncompatibleClassChangeError`.
3. Find the entry for the interface that declares the method (it can differ from the one named at the call site), load the `Method*` at the method's itable index, and jump.

Until 2023 the stub made two separate passes over the list for steps 2 and 3. Boris Ulasevich merged them into one loop that compares against both interfaces, after async-profiler showed applications spending "up to 10% in itable_stubs"; he measured 1 to 10% on synthetic benchmarks and 3% on Renaissance's Naive Bayes ([JDK-8305959](https://mail.openjdk.org/pipermail/hotspot-dev/2023-May/073474.html)).

**Why not hash?** In November 2024 Andrew Haley tried replacing the linear search with a hash table, and separately a direct (interface method → implementation) map. Neither won: hashing helped only "with far more interfaces than typical Java code uses", and his conclusion was that "as long as the target of a megamorphic invokeinterface is well predicted, it'll be fast". He did not submit a PR ([hotspot-dev](https://mail.openjdk.org/pipermail/hotspot-dev/2024-November/097773.html)).

### Other Answers to Interface Dispatch

*Each language picked a point on the time, space and flexibility curve that fits its type system.*

- **Jikes RVM IMT (2001).** Each class gets a fixed-size interface method table; an interface method signature hashes to a slot. If two methods implemented by one class land in the same slot, the slot holds a small conflict-resolution stub that tests a hidden method identifier and jumps ([Alpern et al.](https://researcher.watson.ibm.com/publications/efficient-implementation-of-java-interfaces-invokeinterface-considered-harmless)). The common case costs the same as a virtual call.
- **Go itabs.** An interface value is two words: an itab pointer and a data pointer. The itab holds the concrete type and the function pointers for the interface's methods only, in the interface's order. The runtime builds it by walking both sorted method lists, O(n_i + n_t), and caches it, so a call is "a few memory fetches and one indirect call" ([Cox, 2009](https://research.swtch.com/interfaces)).
- **Rust trait objects.** `&dyn Trait` is a fat pointer to the data plus a vtable for that (type, trait) pair, made at compile time where the coercion happens. Trait upcasting (`dyn Sub` to `dyn Super`, stable since Rust 1.86 in April 2025, [LWN](https://lwn.net/Articles/1016365)) needs the subtrait's vtable to reach each supertrait's vtable: the first supertrait's entries are embedded as a prefix, and others get a stored pointer to their own vtable ([RFC 3324](https://rust-lang.github.io/rfcs/3324-dyn-upcasting.html), [Rust 1.86](https://blog.rust-lang.org/2025/04/03/Rust-1.86.0/)). A trait whose methods return `impl Trait` or are `async fn` can't be used as `dyn` at all; see [[Opaque Result Types and Type Erasure]] and [[Async Functions Through Trait Objects]].
- **Swift.** Class methods dispatch through a vtable by default; `final`, `private` and whole-module optimization let the compiler prove no override exists and call directly ([Swift OptimizationTips](https://github.com/apple/swift/blob/master/docs/OptimizationTips.rst)). Protocol requirements dispatch through witness tables, one per conformance; an existential (`any P`) is a value paired with its witness table, which makes it the Swift relative of a Go itab ([Pestov on the Swift Forums](https://forums.swift.org/t/what-are-the-benefits-of-witness-table-over-vtable/78562)). The table layout, existential containers and resilient conformances are covered in [[Swift Witness Tables and Resilience]].
- **.NET virtual stub dispatch (VSD).** CoreCLR uses vtables for virtual calls but stubs for interface calls. Each site calls through an indirection cell that first points to a **lookup stub** (one per dispatch token); after resolution it points to a **dispatch stub** that compares the receiver's type with one cached type; when that fails "frequently enough" the cell is backpatched to a **resolve stub** that probes a global (token, type) cache, falling back to a C++ resolver. At the end of a GC, polymorphic sites are randomly promoted back to monomorphic in case they have settled ([BOTR](https://github.com/dotnet/runtime/blob/e85a67216aefdb3000a3d5b99512e5e791e7b9fb/docs/design/coreclr/botr/virtual-stub-dispatch.md)). It was chosen over global interface maps to cut startup working set with precompiled code; VSD for ordinary virtual calls was tried and turned off as slower.

```mermaid
stateDiagram-v2
    [*] --> Lookup: JIT compiles site
    Lookup --> Dispatch: resolver creates (token, type) stub
    Dispatch --> Dispatch: receiver type matches
    Dispatch --> Resolve: misses often, cell backpatched
    Resolve --> Resolve: global cache hit
    Resolve --> Dispatch: after GC, random re-promotion
```

### Selector-Indexed Tables and Row Displacement

*Give every selector a column number across the whole program and compress the giant table so rows overlap only where cells are empty.*

Three classical compressions ([Vitek and Horspool](https://webhome.cs.uvic.ca/~nigelh/Publications/cdt95.pdf)):

| Technique | Idea | ObjectWorks result |
|---|---|---|
| Selector coloring | Selectors never understood by the same class share a column (graph coloring) | ~1.15 MB data, up to 43% empty |
| Row displacement | Slide each class's row along one master array until its filled cells hit only empty cells | ~819 KB tables, 33% empty |
| Compact tables with partitioning | Split into shared equal-sized partitions | 221 KB data, 11-cycle dispatch |

Because colored or displaced columns are shared, a hit on the wrong method is possible, so the callee's prologue checks the selector (in Vitek and Horspool's scheme, comparing an expected colour).

**Dart today.** Dart's AOT compiler builds one global dispatch table indexed by `selector offset + class id`. Classes' cids are grouped into ranges per selector, and a `RowFitter` places the most-called selectors first at an optimal offset, then small offsets, then the rest, filling the table "top-down" so subclasses override superclasses ([dispatch_table_generator.cc](https://dart.googlesource.com/sdk/+/stable/runtime/vm/compiler/aot/dispatch_table_generator.cc)). This works because AOT Dart sees the whole program ([[Closed-World AOT Compilation]]), so selector numbers never change after compilation; the call site is a load of the class id, an add and one indexed load. The generator itself does not contain the call-site code, so the exact sequence is inferred from the layout.

### Static Devirtualization

*Prove the receiver's class, or prove that only one method can answer, and replace the indirect call with a direct one.*

| Evidence | Example | Mechanism |
|---|---|---|
| Exact type known locally | Object built in the same function | Ordinary constant propagation of the vptr store |
| `final` class or method | `Square final` | Front end emits a direct call |
| Whole hierarchy visible | One override of `Codec::encode` in the program | CHA, RTA, LLVM whole-program devirtualization |
| Vptr cannot change | Two calls on the same object | `-fstrict-vtable-pointers`, `invariant.group` |

**`final` in action.** For `struct Square final : Shape`, Clang 18 compiles `double sq(const Square& s) { return s.area(); }` with no vtable at all:

```asm
_Z2sqRK6Square:
    movsd xmm0, qword ptr [rdi + 8]
    mulsd xmm0, xmm0
    ret
```

**Whole-program devirtualization in LLVM.** With `-flto -fwhole-program-vtables`, Clang tags each vtable with `!type` metadata (offset, type identifier) and each virtual call with `llvm.type.test` on the loaded vptr, plus `!vcall_visibility` saying whether code outside the LTO unit can see the vtable ([Type Metadata](https://llvm.org/docs/TypeMetadata.html)). At link time the pass knows every vtable compatible with the call and so every possible target. A small program, compiled with Clang 18 and lld (actual output):

```cpp
struct Codec { virtual int encode(int x) const = 0; virtual ~Codec() {} };
struct Rle : Codec { int encode(int x) const override { return x * 2 + 1; } };
__attribute__((noinline)) int run(const Codec* c, int x) { return c->encode(x); }
int main(int argc, char**) { Rle r; return run(&r, argc); }
```

```asm
; -O2 -flto -fvisibility=hidden               (no WPD)
_Z3runPK5Codeci:
    mov rax, QWORD PTR [rdi]
    mov rax, QWORD PTR [rax]
    jmp rax

; -O2 -flto -fvisibility=hidden -fwhole-program-vtables
_Z3runPK5Codeci:
    lea eax, [rsi*2+0x1]
    ret
```

`run` is never inlined, so this is not ordinary inlining: the pass saw that `Rle::encode` is the only implementation reachable through a `Codec` vtable, made the call direct, and the inliner did the rest. The pre-LTO bitcode shows the hook, `tail call i1 @llvm.type.test(ptr %3, metadata !"_ZTS5Codec")` followed by `llvm.assume`. The same pass can also store constant return values next to vtables (virtual constant propagation, described in [[Linking and LTO]]).

The catch is **LTO visibility**: the optimization is only sound if nothing outside the LTO unit derives from the class. Clang gives classes with non-hidden visibility public LTO visibility, and "it is effectively an ODR violation" to define a hidden class in more than one linkage unit ([LTO Visibility](https://clang.llvm.org/docs/LTOVisibility.html)). That is why the example needs `-fvisibility=hidden`.

**Invariant vptrs.** By default C++ compilers reload the vptr after every call (the `total` example), because the callee could legally end the object's lifetime and build a different one in the same storage. Padlewski, Pszeniczny and Smith modelled the real rule with `invariant.group` metadata on vptr loads and stores, plus `llvm.launder.invariant.group` for placement `new` and `std::launder`; it is behind `-fstrict-vtable-pointers` and gave 0.8% on Google's benchmarks, 4.6% on a virtual-heavy set and over 30% on some Protocol Buffers microbenchmarks ([arXiv 2003.04228](https://arxiv.org/pdf/2003.04228)). With the flag, Clang 18 loads the vptr once in `total`:

```asm
    mov   r14, qword ptr [rdi]      ; vptr loaded once, kept in r14
    call  qword ptr [r14]
    ...
    call  qword ptr [r14 + 8]
```

### Guarded Devirtualization and Inlining

*When the class cannot be proved, test for the likely one and inline it, keeping the virtual call as the fallback.*

The transformation, in pseudo-IR:

```text
; before
fp = load [load [obj] + 8*slot]
call fp(obj)

; after, function-pointer guard (classic indirect-call promotion)
fp = load [load [obj] + 8*slot]
if fp == &Square::area:   <inlined body of Square::area>
else:                     call fp(obj)

; after, vtable guard (LLVM, 2024)
vp = load [obj]
if vp == &vtable_for_Square + 16:   <inlined body>
else:                               call load [vp + 8*slot](obj)
```

The vtable guard moves the second load off the hot path, which is exactly the motivation in Mingming Liu's RFC: "moving the vtable load of funcptr out of the critical path and into the fallback". It needs vtable value profiles in the PGO data; the prototype gained about 0.3% throughput on internal workloads, and a cost model stops at about four extra ALU operations ([LLVM RFC](https://discourse.llvm.org/t/rfc-dynamic-type-profiling-and-optimizations-in-llvm/74600); see [[Profile-Guided Optimization]] for how value profiles are collected). The vtable compare also exposes later [[Jump Threading]] and devirtualization after inlining.

Whether a guard pays is a weighted average:

$$
T_{\text{guarded}} = p \,(c_{\text{test}} + c_{\text{inline}}) + (1 - p)\,(c_{\text{test}} + c_{\text{vcall}})
$$

*In words: with probability $p$ the receiver is the guessed class and you pay a compare plus the inlined body; otherwise you pay the compare plus the original virtual call. It wins when $p$ is high and inlining exposes more optimization; it loses when $p$ is low, because every miss pays for the test too.*

**JITs and speculation.** A JIT has two advantages: live profiles and the ability to undo. HotSpot's C2 reads each call site's receiver-type profile. One receiver above `TypeProfileMajorReceiverPercent` gets a guarded inline whose miss path is an uncommon trap (deoptimization); two receivers get bimorphic inlining; more fall back to a virtual or interface call. "The maximum number of guards for types at any call site is two" in mainline C2; Ludovic Henry's 2020 patch to raise it reported close to 20% on an Apache Pinot benchmark with three or four guards and noted that Graal and Zing already go wider ([hotspot-compiler-dev](https://mail.openjdk.org/pipermail/hotspot-compiler-dev/2020-February/036902.html)). When class hierarchy analysis shows only one loaded implementation, C2 can skip the type test entirely and register a dependency that invalidates the code if a new subclass loads ([[Deoptimization and Speculation]]).

The three regimes are easy to see. Running an interface call `s.area()` over arrays holding one, two or three concrete classes on OpenJDK 21 with `-XX:+PrintInlining -XX:-TieredCompilation` (actual output, trimmed):

```text
1 class:   @ 27   Sq::area (10 bytes)   inline (hot)
            \-> TypeProfile (185511/185511 counts) = Sq
2 classes: @ 27   Ci::area (14 bytes)   inline (hot)
           @ 27   Sq::area (10 bytes)   inline (hot)
3 classes: @ 27   Shape::area (0 bytes)   virtual call
```

The third case goes through the inline cache, then the itable stub. .NET's equivalent is guarded devirtualization driven by Dynamic PGO, on by default since .NET 8, which also guards delegate calls (guarding more than one type stays off by default); for polymorphic sites it gives "a type check plus an inlined fast path rather than a direct call" ([.NET 8 performance](https://devblogs.microsoft.com/dotnet/performance-improvements-in-net-8/), [startdebugging, 2026](https://startdebugging.net/2026/09/dotnet-11-jit-devirtualizes-generic-virtual-methods/)).

```mermaid
flowchart TD
    A[virtual or interface call site] --> B{exact type or final?}
    B -- yes --> D[direct call, inline]
    B -- no --> C{whole hierarchy visible and one target?}
    C -- yes --> D
    C -- no --> E{profile shows a dominant class?}
    E -- yes --> F[guard on class or vtable, inline fast path]
    E -- no --> G{interface?}
    G -- no --> H[vtable load and indirect call]
    G -- yes --> I[itable search, IMT, itab or stub cache]
    F -- miss --> H
    F -- miss in a JIT --> J[deoptimize and recompile]
```

---

## ***Where It Is Now***

---

*As of December 2026 the table layouts are settled; the activity is in better profiles for guarded devirtualization, removing abstraction cost in managed runtimes, and measuring what dispatch really costs.*

- **LLVM.** Vtable-based indirect call promotion from instrumented profiles landed in 2024. The July 2025 SampleFDO RFC adds vtable types recovered from sampled loads (a load whose data address symbolizes to a `_ZTV` vtable symbol) and found vtable loads take a median 0.76% of precise cycles across Google's top 50 SampleFDO binaries; as of June 2026 the profile format is on main but "the SampleProfileLoader is not yet wired up to consume the virtual callsite type counts", with that work planned for Q4 2026 ([SampleFDO RFC](https://discourse.llvm.org/t/rfc-vtable-type-profiling-for-samplefdo/87283)). [[Data Layout Optimization]] uses the same data-access profiles for vtable and global placement.
- **.NET.** .NET 10 (November 2025) can "devirtualize and inline array interface methods", which lets `foreach` over an `IEnumerable<int>` that is really an array approach a plain loop, and it propagates exact return types from inlinees to devirtualize later calls ([.NET 10 runtime](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-10/runtime)). .NET 11 devirtualizes generic virtual methods, which have no single vtable slot; in one benchmark the call went from 6.7 ns and 24 bytes allocated to 1.8 ns and none, because inlining let the receiver be stack-allocated ([startdebugging](https://startdebugging.net/2026/09/dotnet-11-jit-devirtualizes-generic-virtual-methods/)).
- **HotSpot.** The itable stub is the single-pass version from 2023; the 2024 hashing work is a documented negative result ([Haley](https://mail.openjdk.org/pipermail/hotspot-dev/2024-November/097773.html)). Compact object headers became a product feature in JDK 25, opt-in with `-XX:+UseCompactObjectHeaders` ([JEP 519](https://openjdk.org/jeps/519)). They fold a 22-bit compressed class pointer into the mark word ([JEP 450](https://openjdk.org/jeps/450)), the header word that every vtable and itable stub reads first; making them the default is still a draft JEP with no target release.
- **Rust.** Trait upcasting is stable (1.86, [LWN](https://lwn.net/Articles/1016365)), so supertrait vtable pointers are part of every multi-supertrait `dyn` vtable ([RFC 3324](https://rust-lang.github.io/rfcs/3324-dyn-upcasting.html)).
- **Security pressure.** Indirect calls are where control-flow hijacks land, so production C++ builds increasingly check them: Clang's `-fsanitize=cfi-vcall` uses the same type metadata and LTO visibility rules as whole-program devirtualization ([LTO Visibility](https://clang.llvm.org/docs/LTOVisibility.html)); see [[Control-Flow Integrity and Shadow Stacks]] and [[Spectre Mitigations in Compilers]].

---

## ***Trade-offs & Open Problems***

---

*Every scheme trades table space, call-site speed, load-time work and how much of the program must be visible. Devirtualization trades soundness assumptions and profile quality for inlining.*

| Choice | Gains | Costs |
|---|---|---|
| Vtables | Two loads, no search | Fixed slots are ABI; adding a virtual breaks binary compatibility in C++ |
| Itable search | Small tables, flexible class loading | Linear scan per megamorphic call; cost hidden by prediction |
| Hashed IMT | Virtual-call speed for interfaces | Conflict stubs; fixed table size per class |
| Lazy itabs (Go) | Space only for used pairs | Work and a cache lookup at conversion time |
| Fat pointers (Rust) | No lookup at call | Two-word references; upcasting needs extra vtable pointers |
| Global row displacement | One indexed load for any selector | Needs a closed world; table rebuilt per program |
| Relative vtables | Read-only, half size, no relocations | ABI break, extra add per call |
| Whole-program devirtualization | Direct calls and inlining | Unsound if visibility is wrong (an ODR violation that fails silently) |
| Guarded devirtualization | Inlining for the common class | Code growth; mispredicted guards; stale profiles |

Open problems:

- **Benchmarks that lie.** Haley's 4x gap between predictable and randomized call patterns means dispatch microbenchmarks often measure the branch predictor ([hotspot-dev](https://mail.openjdk.org/pipermail/hotspot-dev/2024-November/097773.html)). See [[Compiler Benchmarking Methodology]].
- **Profiles that erase themselves.** Once vtable promotion removes a load, the next sampled profile no longer sees it, which makes iterative sample-based PGO unstable; the SampleFDO RFC proposes recording the transformation as metadata as future work ([RFC](https://discourse.llvm.org/t/rfc-vtable-type-profiling-for-samplefdo/87283)).
- **Open worlds.** Dynamic loading, plugins and reflection keep most hierarchies open. JITs handle that with deoptimization; AOT compilers need closed-world assumptions or a run-time fallback ([[Closed-World AOT Compilation]], [[Mixed-Mode AOT Binaries]], [[Reflection in Static Analysis]]).
- **How many guards.** Mainline C2 stops at two; Graal and Zing go wider. Each extra guard adds code and a compare to every miss, and the best width depends on the workload ([C2 proposal](https://mail.openjdk.org/pipermail/hotspot-compiler-dev/2020-February/036902.html)).
- **Security cost.** CFI checks and retpolines make every remaining indirect call slower, which raises the value of devirtualization but also of getting its soundness right.

---

## ***Resources***

---

*Primary sources first, then implementation docs and current work.*

**Papers**
- Driesen and Hölzle, [The Direct Cost of Virtual Function Calls in C++](https://static.aminer.org/pdf/PDF/000/522/086/the_direct_cost_of_virtual_function_calls_in_c.pdf), OOPSLA 1996.
- Calder and Grunwald, [Reducing Indirect Function Call Overhead in C++ Programs](https://cseweb.ucsd.edu/~calder/abstracts/POPL-94.html), POPL 1994.
- Dean, Grove and Chambers, [Optimization of Object-Oriented Programs Using Static Class Hierarchy Analysis](https://projectsweb.cs.washington.edu/research/projects/cecil/www/pubs/hierarchy.html), ECOOP 1995.
- Bacon and Sweeney, [Fast Static Analysis of C++ Virtual Function Calls](https://research.google/pubs/fast-static-analysis-of-c-virtual-function-calls), OOPSLA 1996.
- Vitek and Horspool, [Compact Dispatch Tables for Dynamically Typed Object Oriented Languages](https://webhome.cs.uvic.ca/~nigelh/Publications/cdt95.pdf), 1995.
- Alpern, Cocchi, Fink, Grove and Lieber, [Efficient Implementation of Java Interfaces: invokeinterface Considered Harmless](https://researcher.watson.ibm.com/publications/efficient-implementation-of-java-interfaces-invokeinterface-considered-harmless), OOPSLA 2001.
- Padlewski, Pszeniczny and Smith, [Modeling the Invariance of Virtual Pointers in LLVM](https://arxiv.org/pdf/2003.04228), 2020.

**Specifications and implementation docs**
- [Itanium C++ ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html), §2.5 virtual table layout.
- [LLVM Type Metadata](https://llvm.org/docs/TypeMetadata.html) and [Clang LTO Visibility](https://clang.llvm.org/docs/LTOVisibility.html).
- [.NET Book of the Runtime: Virtual Stub Dispatch](https://github.com/dotnet/runtime/blob/e85a67216aefdb3000a3d5b99512e5e791e7b9fb/docs/design/coreclr/botr/virtual-stub-dispatch.md).
- [HotSpot klassVtable.cpp](https://android.googlesource.com/platform/libcore/+/26881980fde/src/hotspot/share/oops/klassVtable.cpp).
- [Dart dispatch_table_generator.cc](https://dart.googlesource.com/sdk/+/stable/runtime/vm/compiler/aot/dispatch_table_generator.cc).
- Russ Cox, [Go Data Structures: Interfaces](https://research.swtch.com/interfaces), 2009.
- [Rust RFC 3324: dyn upcasting](https://rust-lang.github.io/rfcs/3324-dyn-upcasting.html); [Swift OptimizationTips](https://github.com/apple/swift/blob/master/docs/OptimizationTips.rst).

**Engineering discussions and current work**
- [JDK-8305959: Improve itable_stub](https://mail.openjdk.org/pipermail/hotspot-dev/2023-May/073474.html) (2023); [Redesign interface dispatch: progress report](https://mail.openjdk.org/pipermail/hotspot-dev/2024-November/097773.html) (2024).
- [Polymorphic Guarded Inlining in C2](https://mail.openjdk.org/pipermail/hotspot-compiler-dev/2020-February/036902.html) (2020).
- [RFC: Dynamic type profiling and optimizations in LLVM](https://discourse.llvm.org/t/rfc-dynamic-type-profiling-and-optimizations-in-llvm/74600) (2023); [RFC: VTable type profiling for SampleFDO](https://discourse.llvm.org/t/rfc-vtable-type-profiling-for-samplefdo/87283) (2025).
- [Relative VTables in C++](https://llvm.org/devmtg/2021-11/slides/2021-RelativeVTablesinC.pdf), LLVM Dev Meeting 2021.
- [What's new in the .NET 10 runtime](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-10/runtime); [.NET 11 generic virtual method devirtualization](https://startdebugging.net/2026/09/dotnet-11-jit-devirtualizes-generic-virtual-methods/).

---

## ***Related Notes***

---

*Where dispatch tables come from, what replaces them, and what pays for them.*

- [[Inline Caches and Code Patching]] — The per-site cache that sits in front of vtable and itable stubs in HotSpot, V8 and .NET.
- [[Call Graph Construction]] — CHA, RTA and points-to analysis: the precision that static devirtualization depends on.
- [[Linking and LTO]] — Where whole-program devirtualization and virtual constant propagation run.
- [[Profile-Guided Optimization]] — Value profiles and indirect-call promotion, including vtable comparisons.
- [[Deoptimization and Speculation]] — How JITs undo CHA-based and guarded devirtualization when they guess wrong.
- [[JIT Compilation]] — Tiers that collect receiver profiles and act on them.
- [[Monomorphization]] — Avoiding dispatch altogether by compiling one copy per type; `dyn` is the opposite choice.
- [[Closed-World AOT Compilation]] — The closed world that makes global dispatch tables and aggressive devirtualization sound.
- [[Mixed-Mode AOT Binaries]] — .NET Native AOT dispatch cells and AOT binaries that keep a run-time fallback.
- [[Calling Conventions and ABIs]] — Vtable layout as part of the C++ ABI.
- [[Escape Analysis]] — Often blocked by virtual calls; unblocked when they inline.
- [[Classic Optimizations]] — Inlining and the cleanups that devirtualization exposes.
- [[Jump Threading]] — Simplifies the branches that vtable guards leave behind.
- [[Data Layout Optimization]] — Data-access profiles that also find hot vtables.
- [[Microarchitectural Performance Models]] — Indirect branch prediction and load latency, the real cost of a dispatch.
- [[Spectre Mitigations in Compilers]] — Retpolines make indirect calls expensive.
- [[Control-Flow Integrity and Shadow Stacks]] — Checking indirect call targets, using the same type metadata.
- [[Reflection in Static Analysis]] — Why real hierarchies are rarely closed.
- [[Quickening and Interpreter Specialization]] — Interpreters' version of caching the dispatch decision in the instruction stream.
- [[Compiler Benchmarking Methodology]] — Why dispatch microbenchmarks mostly measure the branch predictor.
- [[Subtype Checking]] — `instanceof` and casts: displays, HotSpot's primary and secondary supers, and the 2024 hashed table.
- [[Swift Witness Tables and Resilience]] — Protocol witness tables kept beside the value, existentials, and dispatch across Swift's resilience boundary.
- [[Pattern Matching Compilation]] — The alternative to a virtual call: test the class case by case, as Java's pattern `switch` does.
- [[Generic Variance and Reified Casts]] — Bridge methods for erased generics, and devirtualization inside .NET's shared generic code.
- [[Opaque Result Types and Type Erasure]] — When a language hides a type statically (`impl Trait`, `some P`) versus erasing it behind a vtable (`dyn Trait`, `any P`), and dyn compatibility rules.
- [[Existential Specialization]] — Devirtualization for existentials: Swift's concrete existential peephole and existential specializer, Rust `dyn` after inlining, `std::function`.
- [[Inlining]] — What happens to a devirtualized call next: the cost model that decides whether it is inlined.
- [[JIT Inlining Heuristics]] — C2's type-profile rules (two rows, 90% majority) and TurboFan's four-target polymorphic inlining.
- [[Enum Dispatch]] — Replacing an open interface with a closed enum so the call becomes a tag `match` with inlinable arms.
- [[Async Functions Through Trait Objects]] — A vtable slot needs one signature, so per-impl futures need a box or a size in the vtable.
- [[Runtime Type Metadata and Reflection]] — The typeinfo pointer in slot −1 of the vtable, and the type records that sit beside dispatch tables.
- [[Pointer Authentication]] — arm64e signs vtable pointers and each virtual function slot so a corrupted object can't redirect dispatch.
