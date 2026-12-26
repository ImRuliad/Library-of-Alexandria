---
tags:
  - compilers
  - memory-safety
  - heap-hardening
  - type-isolation
  - allocators
  - alloc-token
  - kalloc-type
  - xzone-malloc
  - partitionalloc
  - scudo
  - gwp-asan
  - use-after-free
  - clang
  - llvm
status: complete
sources:
  - https://clang.llvm.org/docs/AllocToken.html
  - https://releases.llvm.org/22.1.0/tools/clang/docs/ReleaseNotes.html
  - https://clang.llvm.org/docs/CXXTypeAwareAllocators.html
  - https://open-std.org/JTC1/SC22/WG21/docs/papers/2026/p2719r7.html
  - https://llvm.org/devmtg/2024-10/slides/techtalk/Hunt-Mitigating-use-after-free-security-vulnerabilities.pdf
  - https://security.apple.com/blog/towards-the-next-generation-of-xnu-memory-safety/
  - https://security.apple.com/blog/memory-integrity-enforcement/
  - https://developer.apple.com/documentation/xcode/adopting-type-aware-memory-allocation.md
  - https://chromium.googlesource.com/chromium/src/+show/main/base/allocator/partition_allocator/PartitionAlloc.md
  - https://chromium.googlesource.com/chromium/src/base/allocator/partition_allocator/+/936619c71ecb17c0e2482cf86be3f3f417b2f683
  - https://security.googleblog.com/2024/01/miracleptr-protecting-users-from-use.html
  - https://llvm.org/docs/ScudoHardenedAllocator.html
  - https://raw.githubusercontent.com/GrapheneOS/hardened_malloc/main/README.md
  - https://www.chromium.org/Home/chromium-security/articles/gwp-asan
  - https://developer.android.com/ndk/guides/gwp-asan
  - https://research.checkpoint.com/2020/safe-linking-eliminating-a-20-year-old-malloc-exploit-primitive/
  - https://usenix.org/legacy/event/sec10/tech/full_papers/Akritidis.pdf
  - https://research.vu.nl/en/publications/type-after-type-practical-and-complete-type-safe-memory-reuse/
  - https://people.cs.umass.edu/~emery/pubs/fp014-berger.pdf
  - https://labs.withsecure.com/blog/isolated-heap-friends-object-allocation-hardening-in-web-browsers
  - https://bugs.webkit.org/show_bug.cgi?id=178108
  - https://docs.webkit.org/Deep%20Dive/Libpas/Libpas.html
  - https://lkml.indiana.edu/2604.3/00839.html
  - https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2606.1/14295.html
  - https://lwn.net/Articles/1078699/
created: 2026-11-29
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Size Classes, Slabs and Free Lists|Size Classes, Slabs and Free Lists]]
    - [[#How a Use-After-Free Becomes a Type Confusion|How a Use-After-Free Becomes a Type Confusion]]
    - [[#What Counts as a Type to an Allocator|What Counts as a Type to an Allocator]]
    - [[#Virtual Versus Physical Isolation|Virtual Versus Physical Isolation]]
    - [[#Deterministic, Randomized and Sampled Defences|Deterministic, Randomized and Sampled Defences]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Getting the Type From the Compiler|Getting the Type From the Compiler]]
    - [[#Clang Allocation Tokens|Clang Allocation Tokens]]
    - [[#Apple's Typed Allocation - kalloc_type and xzone malloc|Apple's Typed Allocation - kalloc_type and xzone malloc]]
    - [[#C++ Type-Aware operator new (P2719)|C++ Type-Aware operator new (P2719)]]
    - [[#Linux - Typed kmalloc Partitions|Linux - Typed kmalloc Partitions]]
    - [[#PartitionAlloc and MiraclePtr|PartitionAlloc and MiraclePtr]]
    - [[#Allocators That Harden Without Types - Scudo and hardened_malloc|Allocators That Harden Without Types - Scudo and hardened_malloc]]
    - [[#Protecting the Allocator's Own Metadata|Protecting the Allocator's Own Metadata]]
    - [[#GWP-ASan - Sampling Instead of Separating|GWP-ASan - Sampling Instead of Separating]]
    - [[#Measured - Reuse and the Memory Cost of Isolation|Measured - Reuse and the Memory Cost of Isolation]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A hardened allocator assumes the program has memory bugs and arranges the heap so those bugs are hard to exploit. Type isolation, its strongest idea, makes sure freed memory is only ever reused for an object of the same kind, which turns most use-after-free bugs from "attacker controls a function pointer" into "a stale pointer reads an object of the right type".*

- **The attack it targets.** Most heap exploits in C and C++ follow one recipe: free an object while a pointer to it survives, get the allocator to hand the same bytes to a different type the attacker controls, then use the stale pointer. Apple's kernel team put it as "almost all attacks hinge at some point on establishing a type confusion" ([Apple, 2022](https://security.apple.com/blog/towards-the-next-generation-of-xnu-memory-safety/)). A general-purpose `malloc` makes this easy, because it sorts memory by *size*, not by *type*.
- **Where compilers come in.** `malloc(n)` receives a byte count, not a type. The type exists only in the source, so the compiler has to recover it (from `sizeof(T)`, a cast, or `new T`) and pass it to the allocator as a small integer. Three schemes do this in late 2026: Apple's typed memory operations (`malloc_type_malloc`, shipping since iOS 17), Clang 22's upstream **allocation tokens** (`-fsanitize=alloc-token`, which rewrites `malloc(n)` into `__alloc_token_malloc(n, id)`), and the C++ proposal **P2719** for `operator new` overloads that receive `std::type_identity<T>`.
- **What the allocator does with it.** Typed allocators keep separate pools per type or per group of types, and never let the virtual addresses of one pool be reused by another (Apple calls this *sequestering*). The cheapest useful split is two-way: objects that contain pointers versus plain data, so an overflow of a byte buffer can't reach a pointer.
- **Hardening without types.** Scudo (Android's default since Android 11), GrapheneOS's hardened_malloc and PartitionAlloc protect their own metadata with checksums, guard pages and out-of-line bookkeeping, and randomize or delay reuse. GWP-ASan samples a tiny fraction of allocations onto guarded pages to catch bugs in the field. MiraclePtr in Chrome quarantines memory that still has references and mitigated 57% of use-after-free bugs in privileged processes ([Google, 2024](https://security.googleblog.com/2024/01/miracleptr-protecting-users-from-use.html)).
- **As of November 2026:** Linux 7.2 (merged June 2026) can partition `kmalloc` caches by compiler-inferred type; PartitionAlloc gained AllocToken support in January 2026; Apple's Memory Integrity Enforcement (September 2025) pairs typed allocators with hardware memory tagging for the objects within one type bucket. The known gap is **page reuse across caches**: once a whole page goes back to the page allocator, type separation no longer holds.

## ***The Problem***
---
*Memory-unsafe code will keep shipping for decades, and its bugs keep getting found. A hardened allocator can't remove the bug, but it decides what the attacker gets when the bug fires, and that is the difference between a crash and a takeover.*

A use-after-free (UAF) is only dangerous because something else moves into the freed memory. Take two unrelated types of the same size:

```c
struct Session { void (*on_close)(void); char name[24]; };  // 32 bytes, holds a code pointer
struct Packet  { char bytes[32]; };                          // 32 bytes, filled from the network

struct Session *s = malloc(sizeof *s);
free(s);                              // bug: s is still used later
struct Packet *p = malloc(sizeof *p); // a normal malloc returns the same 32-byte slot
recv(fd, p->bytes, 32, 0);            // attacker writes 32 chosen bytes
s->on_close();                        // calls an address the attacker chose
```

On this machine's glibc 2.39, `p` really does land at `s`'s old address (see [[#Measured - Reuse and the Memory Cost of Isolation|Measured]]). The allocator did nothing wrong by its own rules: it sorts free memory into size classes, and both requests were 32 bytes. The type confusion comes entirely from that reuse.

The same structure shows up in the other big class of heap bug, the linear overflow. A byte buffer that overruns into its neighbour is harmless if the neighbour is another byte buffer and devastating if the neighbour holds a pointer or a length.

| Bug | What the attacker needs from the heap | What a hardened allocator takes away |
|---|---|---|
| Use-after-free | A different, controllable type in the freed slot | Type isolation; delayed or randomized reuse; quarantine |
| Linear overflow | A sensitive object right after the buffer | Pointer/data separation; guard pages; canaries |
| Double free, invalid free | Corrupt the allocator's free list | Out-of-line metadata; checksummed headers; encoded free-list pointers |
| Any of these, reliably | Predictable placement ("heap feng shui") | Randomization of slots and of type-to-bucket assignment |

The constraint on all of this is cost. An allocator runs on every `malloc` and `free`, so even a few extra instructions or bytes per object show up across a whole browser or kernel. Apple's kernel team started from "a performance budget of 0% CPU and 0% memory impact" ([Apple, 2022](https://security.apple.com/blog/towards-the-next-generation-of-xnu-memory-safety/)), and the whole field is shaped by that kind of budget.

## ***Foundations***
---
*Five ideas explain every design below: allocators sort memory by size, reuse is what makes a dangling pointer exploitable, a "type" can be approximated several ways, isolation can be virtual or physical, and defences are either deterministic, randomized or sampled.*

### Size Classes, Slabs and Free Lists

Modern allocators round each request up to a **size class** and serve each class from **slabs** (runs of pages cut into equal slots), with freed slots kept on a **free list** for fast reuse ([[Memory Allocators]] covers the general design). A free list is usually threaded through the freed objects themselves: the first word of a free slot points to the next free slot. That is cheap, and it is also why a UAF write or an overflow into a freed slot can corrupt the allocator itself.

### How a Use-After-Free Becomes a Type Confusion

```mermaid
sequenceDiagram
    participant P as Program
    participant A as Allocator
    participant X as Attacker input
    P->>A: malloc(32) for Session
    A-->>P: slot S
    P->>A: free(S) (pointer to S kept by mistake)
    X->>P: trigger allocation of a Packet
    P->>A: malloc(32) for Packet
    A-->>P: slot S again (same size class)
    X->>P: fill Packet with chosen bytes
    P->>P: use stale Session pointer, reads attacker bytes as a function pointer
```

The step that turns the bug into an exploit is the second `malloc` returning `S`. If the allocator only ever reused `S` for another `Session`, the stale pointer would see a valid `Session` (possibly someone else's), which is still a bug but no longer lets the attacker forge a code pointer. Akritidis called this property **type-safe memory reuse**: dangling pointers are allowed, but constrained "to point to objects of the same type and alignment" ([Cling, USENIX Security 2010](https://usenix.org/legacy/event/sec10/tech/full_papers/Akritidis.pdf)).

### What Counts as a Type to an Allocator

The allocator never sees C or C++ types, so every system picks a proxy:

| Proxy | Who uses it | Strength | Weakness |
|---|---|---|---|
| Allocation call site (return address) | Cling (2010); Linux `RANDOM_KMALLOC_CACHES` (hash of caller) | No source changes | Wrappers hide the real site; one site can allocate several types |
| Hand-written annotation | IE isolated heap (2014), WebKit `WTF_MAKE_ISO_ALLOCATED` (2017), PartitionAlloc partitions | Precise for the types annotated | Easy to forget; covers only chosen types |
| Type name hash | Clang AllocToken `typehash` modes | Automatic for `sizeof(T)` and `new T` | Two different names with identical layouts stay apart (wasting memory); hash collisions merge unrelated types |
| Structural layout signature | Apple `kalloc_type`, Apple TMO descriptors | Groups types whose bytes mean the same thing (pointer here, data there) | Pointers hidden in integer fields look like data |
| Pointer versus data bit | AllocToken `typehashpointersplit`, Linux 7.2, Apple data heaps | Cheap, coarse, removes the most valuable overlap | Leaves all pointer-holding types sharing space |

Apple's signature is the clearest example of the structural approach: one character per 8-byte granule, `1` for a pointer, `2` for data, `8` for a pointer signed with [[Pointer Authentication|pointer authentication]], `0` for padding. `struct iovec` (a pointer then a length) has signature `"12"` ([Apple, 2022](https://security.apple.com/blog/towards-the-next-generation-of-xnu-memory-safety/)). Two types with the same signature can share memory safely in the sense that matters: a pointer field always overlays a pointer field.

### Virtual Versus Physical Isolation

Separate pools are only separate as long as their memory stays separate. Pages get returned to the operating system under memory pressure and reused later, and a careless design reuses them for a different pool. Two levels of guarantee exist:

- **Virtual isolation (sequestering).** A virtual address range, once given to a type's pool, is never given to another pool. Physical pages can still be released and refetched, but they come back at the same addresses for the same pool. Apple's XNU zone allocator has done this since iOS 14: a sequestered range "cannot be reused by any other zone" ([Apple, 2022](https://security.apple.com/blog/towards-the-next-generation-of-xnu-memory-safety/)). PartitionAlloc promises the same: it "will only reuse an address space region for the same partition" ([PartitionAlloc design](https://chromium.googlesource.com/chromium/src/+show/main/base/allocator/partition_allocator/PartitionAlloc.md)).
- **No isolation below the cache.** Linux's slab caches get pages from the shared page allocator, so a slab page emptied by one cache can be reused by another. This is the **cross-cache attack**, and it is why type partitioning alone does not close the gap in the kernel (see [[Kernel Security Hardening]]).

Virtual isolation costs address space, which 64-bit machines have plenty of. Cling's 2010 paper made exactly this bet: it "utilizes more address space, a plentiful resource on modern machines" ([Cling](https://usenix.org/legacy/event/sec10/tech/full_papers/Akritidis.pdf)).

### Deterministic, Randomized and Sampled Defences

A mitigation can work three ways, and the choice shapes everything:

- **Deterministic** defences always hold (a type pool's addresses are never reused by another pool). The attacker can't win by retrying, but can plan around a fixed layout.
- **Randomized** defences make the attacker guess. If types are assigned at random to $B$ buckets, two specific types share a bucket with probability

$$P(\text{same bucket}) = \frac{1}{B}$$

In plain English: with 16 buckets, an attacker who needs a particular victim type and a particular spray type to collide succeeds about one time in sixteen per boot, and has to discover the assignment or survive many crashes. The catch is that an attacker can often choose among many spray types, so the real odds depend on how many usable types exist.
- **Sampled** defences check a tiny fraction of allocations very thoroughly. They don't stop an attacker; they find bugs in production so they can be fixed (GWP-ASan).

Randomized probabilistic safety goes back to DieHard, which placed objects at random in a heap "at least twice as large as required" to make overflows and dangling pointers unlikely to hit live data ([DieHard, PLDI 2006](https://people.cs.umass.edu/~emery/pubs/fp014-berger.pdf)).

## ***How We Got Here***
---
*The ideas came from research (2006 to 2010) and from browsers under constant attack (2009 to 2017). Operating system vendors then made them system-wide, and from 2024 the compiler became the way to get type information to the allocator without hand annotations.*

```mermaid
timeline
    title Hardened and typed allocation
    2006 : DieHard randomized heap (PLDI)
    2009 : Firefox frame poisoning and type-segregated nsPresArena
    2010 : Cling, type-safe memory reuse from call sites (USENIX Security)
    2014 : PartitionAlloc partitions in Blink (in place by then) : IE isolated heap for DOM objects
    2017 : WebKit IsoHeaps in bmalloc
    2018 : Type-After-Type moves type inference into the compiler (ACSAC)
    2019 : GWP-ASan sampling in Chrome
    2020 : glibc 2.32 safe-linking : Scudo default on Android 11 : iOS 14 sequestered zones
    2021-2022 : iOS 15 kalloc_type : MiraclePtr in Chrome's browser process
    2023 : iOS 17 xzone malloc, typed user-space malloc
    2024 : Apple's typed memory operations talk (LLVM Dev Meeting) : P2719 R0
    2025 : Clang implements P2719 : Apple Memory Integrity Enforcement
    2026 : Clang 22 AllocToken : PartitionAlloc AllocToken support : Linux 7.2 typed kmalloc partitions
```

| Year | Work | What it added |
|---|---|---|
| 2006 | Berger and Zorn, DieHard ([PLDI](https://people.cs.umass.edu/~emery/pubs/fp014-berger.pdf)) | Randomized placement in an oversized heap; "probabilistic memory safety" |
| 2009 | Firefox frame poisoning and `nsPresArena` ([WithSecure](https://labs.withsecure.com/blog/isolated-heap-friends-object-allocation-hardening-in-web-browsers)) | Freed layout frames overwritten with a pattern; "a separate free list is maintained for every object, frame ID and size" |
| 2010 | Akritidis, Cling ([USENIX Security](https://usenix.org/legacy/event/sec10/tech/full_papers/Akritidis.pdf)) | Type-safe reuse with the allocation site as the type; under 2% overhead on most benchmarks, up to 16% |
| by 2014 | PartitionAlloc in Blink, four partitions for nodes, render objects, buffers and general allocations ([WithSecure](https://labs.withsecure.com/blog/isolated-heap-friends-object-allocation-hardening-in-web-browsers)) | Hand-chosen type groups, each in its own address range |
| 2014 | Internet Explorer isolated heap, June 2014 ([WithSecure](https://labs.withsecure.com/blog/isolated-heap-friends-object-allocation-hardening-in-web-browsers)) | "Most of the DOM objects and supporting objects are now allocated on a separate heap" |
| 2017 | Pizlo, WebKit IsoHeaps ([bug 178108](https://bugs.webkit.org/show_bug.cgi?id=178108)) | One heap per annotated type at the virtual-memory level; performance neutral on WebKit's page-load and graphics benchmarks |
| 2018 | van der Kouwe et al., Type-After-Type ([ACSAC](https://research.vu.nl/en/publications/type-after-type-practical-and-complete-type-safe-memory-reuse/)) | Static analysis finds the type of every heap and stack allocation; 4.3% time and 17.4% memory overhead on SPEC CPU2006 |
| 2019 | GWP-ASan in Chrome ([Chromium](https://www.chromium.org/Home/chromium-security/articles/gwp-asan)) | Sampled guarded allocations in production; over sixty bugs found by November 2019, about 90% use-after-free |
| 2020 | glibc safe-linking ([Check Point](https://research.checkpoint.com/2020/safe-linking-eliminating-a-20-year-old-malloc-exploit-primitive/)); Scudo default on Android 11 ([LLVM](https://llvm.org/docs/ScudoHardenedAllocator.html)) | Encoded free-list pointers in the world's most common `malloc`; a hardened allocator as a phone platform's default |
| 2021 | `kalloc_type` in iOS 15 ([Apple](https://security.apple.com/blog/towards-the-next-generation-of-xnu-memory-safety/)) | Compiler-generated layout signatures, randomized per boot into 200 zones |
| 2022 | MiraclePtr ([Google](https://security.googleblog.com/2024/01/miracleptr-protecting-users-from-use.html)) | Reference-counted quarantine in Chrome's browser process from June 2022 |
| 2023 | xzone malloc in iOS 17 ([Apple](https://security.apple.com/blog/memory-integrity-enforcement/)) | Typed allocation for ordinary user-space `malloc` |
| 2024 | Hunt, typed memory operations ([LLVM Dev Meeting](https://llvm.org/devmtg/2024-10/slides/techtalk/Hunt-Mitigating-use-after-free-security-vulnerabilities.pdf)); P2719 R0 ([WG21](https://open-std.org/JTC1/SC22/WG21/docs/papers/2026/p2719r7.html)) | The compiler infers the type at every `malloc` call; a standard way to pass types to `operator new` |
| 2025 | Apple Memory Integrity Enforcement ([Apple](https://security.apple.com/blog/memory-integrity-enforcement/)) | Typed allocators plus always-on hardware tagging for small allocations |
| 2026 | Clang 22 AllocToken ([release notes](https://releases.llvm.org/22.1.0/tools/clang/docs/ReleaseNotes.html)); PartitionAlloc support ([commit](https://chromium.googlesource.com/chromium/src/base/allocator/partition_allocator/+/936619c71ecb17c0e2482cf86be3f3f417b2f683)); Linux 7.2 ([pull](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2606.1/14295.html)) | An upstream, allocator-neutral way for any C or C++ allocator to get a type ID |

Two shifts stand out. First, the browsers' lesson that hand annotations get forgotten (Pizlo noted the IsoHeap annotation is easy to miss on new subclasses, [bug 178108](https://bugs.webkit.org/show_bug.cgi?id=178108)) pushed type inference into the compiler. Second, the granularity moved from "a few hand-picked partitions" to "every type, grouped by layout or hash".

## ***How It Works***
---
*The pipeline has two halves. At compile time the compiler infers a type for each allocation and turns it into a small number; at run time the allocator uses that number to choose a pool and keeps pools apart in the address space.*

```mermaid
flowchart LR
    subgraph CT["Compile time"]
        S["source: malloc(sizeof(struct Session))"] --> I["type inference<br/>sizeof(T), casts, new T"]
        I --> H["type ID: name hash,<br/>layout signature,<br/>pointer bit"]
        H --> R["call rewritten:<br/>__alloc_token_malloc(32, id)<br/>or malloc_type_malloc(32, id)"]
    end
    subgraph RT["Run time"]
        R --> M["allocator maps id<br/>to a partition"]
        M --> P1["pointer-holding pools"]
        M --> P2["plain-data pools"]
        P1 -. never shares addresses with .- P2
    end
```

### Getting the Type From the Compiler

C's `malloc` only gets a size, so the compiler recognizes allocation patterns. Apple's typed memory operations (TMO) infer the type from `sizeof(T)`, `sizeof(T) * N` and `sizeof(T) + sizeof(U)`, and the slides say plainly that the inference is heuristic and "can fail" ([Hunt, 2024](https://llvm.org/devmtg/2024-10/slides/techtalk/Hunt-Mitigating-use-after-free-security-vulnerabilities.pdf)). The Linux patch lists the same family for its macros: `kmalloc(sizeof(T), ...)`, `kmalloc(sizeof(T) * n, ...)` and a cast like `(T *)kmalloc(...)` ([Elver, 2026](https://lkml.indiana.edu/2604.3/00839.html)).

When inference fails, the allocation gets a fallback ID (0 in Linux) and lands in a shared pool. Coverage is therefore a number worth tracking: the Linux patch cut the sites where inference failed from 966 in its RFC to 186 by version 3, helped by the `kmalloc_obj()` family that is shaped for the compiler to recognize ([Elver, 2026](https://lkml.indiana.edu/2604.3/00839.html)).

C++ is easier, because `new T` names the type. That is why the C++ path (P2719) can be exact while the C path is a heuristic.

Wrappers are the classic hole. A project's `my_malloc(size)` hides every caller's type behind one call site. Wrappers marked with the `malloc` or `alloc_size` attribute are handled when Clang inlines them, because the inferred ID flows into the inner call; for others, both Clang and Apple offer a way to mark the wrapper so the compiler rewrites calls to it too (below).

### Clang Allocation Tokens

Clang 22 added **allocation tokens** upstream: "a feature to instrument all allocation functions with a token ID can be enabled via the -fsanitize=alloc-token flag" ([Clang 22 release notes](https://releases.llvm.org/22.1.0/tools/clang/docs/ReleaseNotes.html)). It lives under `-fsanitize` but detects nothing on its own: "the runtime behavior depends entirely on the implementation of a compatible memory allocator" ([AllocToken docs](https://clang.llvm.org/docs/AllocToken.html)).

What changes in the generated code (illustrative, written from the documentation; this machine has Clang 18, which predates the feature):

```c
// source
struct Session *s = malloc(sizeof(struct Session));
char *buf = malloc(n);

// with -fsanitize=alloc-token (default mode typehashpointersplit)
struct Session *s = __alloc_token_malloc(sizeof(struct Session), /* id with the top bit set: has pointers */);
char *buf = __alloc_token_malloc(n, /* fallback token */ 0);                   // no type inferred

// with -fsanitize-alloc-token-fast-abi and -falloc-token-max=16, the token moves into the name
struct Session *s = __alloc_token_11_malloc(sizeof(struct Session));
```

The pieces, all from the [AllocToken docs](https://clang.llvm.org/docs/AllocToken.html):

| Knob | Meaning |
|---|---|
| `-falloc-token-mode=typehashpointersplit` (default) | Hash of the type name; "the top half of the ID space" is for types that contain pointers, the bottom half for those that don't |
| `typehash`, `typefunchash`, `typefunchashpointersplit` | Name hash alone, or mixed with the enclosing function's name (experimental) |
| `random`, `increment` | One ID per allocation site, random or sequential (experimental) |
| `-falloc-token-max=N` | Caps the ID range, so an allocator with 16 partitions gets IDs 0 to 15 |
| `-fsanitize-alloc-token-fast-abi` | Encodes the ID in the function name (`__alloc_token_0_malloc`) instead of an extra argument; better when N is small |
| `-fsanitize-alloc-token-extended` | Also rewrites custom functions marked `malloc` or `alloc_size` |
| `__builtin_infer_alloc_token(args...)` | Returns the ID the compiler would infer for those allocation arguments, without evaluating them |
| `__attribute__((no_sanitize("alloc-token")))` | Opt a function out |

The instrumented calls cover `malloc`, `calloc`, `realloc` and the `operator new` and `new[]` variants; the runtime must provide `__alloc_token_*` versions of each. The builtin is what lets a project with its own allocator API (the Linux kernel, PartitionAlloc) use the inference without renaming its functions. Clang 22 also added a `malloc_span` attribute for functions that return a pointer-and-size pair rather than a bare pointer ([release notes](https://releases.llvm.org/22.1.0/tools/clang/docs/ReleaseNotes.html)).

The pointer split is computed from the type's layout, so the compiler is doing real work beyond hashing a name: it has to look through nested structs and arrays to find any pointer member.

### Apple's Typed Allocation - kalloc_type and xzone malloc

**Kernel (`kalloc_type`, iOS 15).** The compiler builtin `__builtin_xnu_type_signature(T)` produces the layout signature described in [[#What Counts as a Type to an Allocator|Foundations]], and `__builtin_xnu_type_summary(T)` gives an OR of all granules so the compiler can decide at compile time whether a type is data-only ([Apple, 2022](https://security.apple.com/blog/towards-the-next-generation-of-xnu-memory-safety/)). Then:

1. Types of one size class with the same signature, or whose signatures are prefixes of each other, form a *signature group*.
2. Apple set "a budget of 200 zones total" and split it across size classes.
3. At early boot, groups are assigned at random to the zones of their size class, so "bucketing is random for every boot".
4. Each allocation site caches its zone in a `kalloc_type_view`, so the run-time lookup is one load.
5. Pure-data types go to a separate data heap that is *not* sequestered, because "data allocations are often involved in critical performance paths".

The numbers from an iOS 16 beta kernel show how coarse the grouping is in practice: 3,574 types, 1,822 distinct signatures, 1,482 groups, packed into 200 buckets with a median of 11 types each ([Apple, 2022](https://security.apple.com/blog/towards-the-next-generation-of-xnu-memory-safety/)). A clang-based warning, `-Wxnu-typed-allocators`, flagged untyped calls, and about 95% of the mobile kernel was converted by iOS 16.

**User space (xzone malloc, iOS 17).** The same idea for every app's `malloc`. When typed allocation is enabled, "the compiler automatically rewrites calls to `malloc`, `calloc`, `realloc`, `posix_memalign`, related functions, and the C++ `new` operator, to use type-aware equivalents" ([Apple developer docs](https://developer.apple.com/documentation/xcode/adopting-type-aware-memory-allocation.md)). The equivalents take an extra `malloc_type_id_t`:

```c
// what the compiler calls on Apple platforms (names from Apple's docs)
void *p = malloc_type_malloc(sizeof(struct Session), /* type_id */ ...);

// marking a project's own wrapper so its callers get rewritten too
void *my_malloc_typed(size_t size, malloc_type_id_t type_id);
void *my_malloc(size_t size) _MALLOC_TYPED(my_malloc_typed, 1);  // 1 = index of the size argument
```

The descriptor is one 64-bit value: a few bits of semantics (polymorphic, has unions, holds data or code pointers), a few of call-site shape (array or not, fixed or variable size), and a hash of the "structural type", a linearized description of each byte's content. Hunt's measurement: "code size and runtime performance in noise", with most call sites successfully inferred ([Hunt, 2024](https://llvm.org/devmtg/2024-10/slides/techtalk/Hunt-Mitigating-use-after-free-security-vulnerabilities.pdf)). In Xcode it is on with the Enhanced Security capability, or via the `CLANG_ENABLE_C_TYPED_ALLOCATOR_SUPPORT` and `CLANG_ENABLE_CPLUSPLUS_TYPED_ALLOCATOR_SUPPORT` build settings ([Apple developer docs](https://developer.apple.com/documentation/xcode/adopting-type-aware-memory-allocation.md)).

Apple's docs add one design warning that applies to every typed allocator: a `union` that puts a pointer and data in the same bytes defeats the scheme, because "the typed allocator can't protect that memory".

### C++ Type-Aware operator new (P2719)

Louis Dionne and Oliver Hunt (both at Apple), later joined by Vlad Serebrennikov, proposed letting `operator new` and `operator delete` receive the type as a tag ([P2719](https://open-std.org/JTC1/SC22/WG21/docs/papers/2026/p2719r7.html)). Clang already implements it ([Clang docs](https://clang.llvm.org/docs/CXXTypeAwareAllocators.html)):

```cpp
#include <new>
#include <type_traits>

struct S { /* ... */ };

void *operator new(std::type_identity<S>, std::size_t, std::align_val_t);
void  operator delete(std::type_identity<S>, void *, std::size_t, std::align_val_t);

void f() {
  S *s = new S;  // calls ::operator new(std::type_identity<S>(), sizeof(S), alignof(S))
  delete s;      // calls ::operator delete(std::type_identity<S>(), s, sizeof(S), alignof(S))
}
```

The overload can also be a constrained template, which lets a library route a whole family of types (`requires use_special_allocation_scheme<T>`) to its own pools without replacing the global `operator new` for the whole program, and it works for types the library doesn't own. Unlike the C heuristics, there is nothing to infer: the type is exact. As of R7 (July 2026) the paper is in core-wording review after the 2026 Brno meeting ([P2719R7](https://open-std.org/JTC1/SC22/WG21/docs/papers/2026/p2719r7.html)), so it is not part of C++26.

### Linux - Typed kmalloc Partitions

The kernel's slab hardening history (freelist obfuscation, `RANDOM_KMALLOC_CACHES` in 6.6, `SLAB_BUCKETS` in 6.11, `kmalloc_obj()` in 7.0) is in [[Kernel Security Hardening]]. Linux 7.2 adds the compiler step. Marco Elver's patch generalizes the random caches into `KMALLOC_PARTITION_CACHES` with two modes, `KMALLOC_PARTITION_RANDOM` (the old per-caller hash) and `KMALLOC_PARTITION_TYPED`, which is the default when the compiler supports allocation tokens ([Elver, 2026](https://lkml.indiana.edu/2604.3/00839.html)):

```c
// sketch of the idea (illustrative): the kmalloc macros forward their arguments to the builtin
#define kmalloc(...) \
    __kmalloc_partitioned(__VA_ARGS__, __builtin_infer_alloc_token(__VA_ARGS__))
```

- 16 copies of each `kmalloc` size cache, with `-falloc-token-max=16` to match.
- `typehashpointersplit`, so caches 8 to 15 hold pointer-containing types and 0 to 7 hold the rest. After an x86 boot, 12,015 objects sat in the pointer half and 6,673 in the other.
- Requires Clang 22 or later; otherwise the random mode stays.

The 7.2 slab pull describes it as partitioning "based on the allocated object type" that "should be able to deterministically separate types containing a pointer from those that do not" ([Babka, June 2026](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2606.1/14295.html)). The patch itself is modest about it: heap isolation is "a best-effort approach" and does not stop cross-cache attacks, which it leaves to page-allocator shuffling and `init_on_free` ([Elver, 2026](https://lkml.indiana.edu/2604.3/00839.html)). LWN noted the trade-off: the deterministic mapping is predictable to an attacker, so distributions have to choose between typed and random ([LWN, June 2026](https://lwn.net/Articles/1078699/)).

### PartitionAlloc and MiraclePtr

PartitionAlloc, Chromium's allocator, is built around address-space separation ([design doc](https://chromium.googlesource.com/chromium/src/+show/main/base/allocator/partition_allocator/PartitionAlloc.md)):

- Different partitions live in different regions of the address space, and an address range is only ever reused for the same partition.
- Within a partition, a page holds only one size class (bucket), and its address range stays reserved for that bucket even after the physical memory goes back to the OS.
- Memory comes in 2 MiB super pages whose first and last partition pages are permanently inaccessible guard pages, so "linear overflows/underflows cannot corrupt into, out of, or between partitions".
- Metadata lives out of line. The exception is the free-list pointer, which is stored byte-swapped with a differently encoded shadow copy next to it, so a partial overwrite faults instead of pointing somewhere useful.
- These guarantees cover normal buckets, not very large "direct map" allocations, where per-bucket reservation "would waste too much address space".

In January 2026 PartitionAlloc gained AllocToken support: the allocator dispatch table takes the token, `__alloc_token_malloc` and friends are defined, and the token selects between two partition roots ([commit](https://chromium.googlesource.com/chromium/src/base/allocator/partition_allocator/+/936619c71ecb17c0e2482cf86be3f3f417b2f683)). Two roots is exactly the pointer/data split.

**MiraclePtr** (`raw_ptr<T>`, also called BackupRefPtr) attacks the same problem from the pointer side. Pointer fields in Chrome's C++ are a smart-pointer type that bumps a reference count stored with the allocation (about 4 bytes). When an object is freed while such references still exist, PartitionAlloc quarantines it and overwrites it with a pattern instead of reusing it, so a stale access hits poisoned memory. Results reported in January 2024 ([Google](https://security.googleblog.com/2024/01/miracleptr-protecting-users-from-use.html)):

| Measure | Value |
|---|---|
| Use-after-free bugs in privileged processes mitigated | 57% of 168 reports since 2022 |
| Browser-process memory | +5.5% to 8% on desktop, about +2% on Android |
| Other regressions | 1.5% first-input delay on ChromeOS, 1.5% tab startup on Android |
| Policy | Bugs MiraclePtr protects are downgraded one severity level |

### Allocators That Harden Without Types - Scudo and hardened_malloc

Not every hardened allocator uses types. These separate by size class and make reuse unpredictable and corruption detectable.

**Scudo** (LLVM's hardened allocator, default on Fuchsia and on Android since Android 11) puts an 8-byte header on each chunk holding its size class, state (available, allocated, quarantined), allocation type and a 16-bit checksum. The checksum is a CRC32 over a global secret, the chunk's address and the header, "not intended to be cryptographically strong" but enough to catch a corrupted header or a double free ("invalid chunk state") on `free`. Placement within a size class is randomized, large allocations sit between guard pages, and a quarantine that delays reuse is available but off by default because of its cost ([LLVM docs](https://llvm.org/docs/ScudoHardenedAllocator.html)).

**hardened_malloc** (GrapheneOS) goes further on isolation by size: each size class gets its own region with a random base inside a large guard area, all metadata is out of line, a guard slab sits between every slab by default, small allocations are zeroed on free and checked for writes-after-free when reused, each slot gets an 8-byte canary, and slot choice and reuse delay come from a reseeded ChaCha8 generator. On Arm memory tagging hardware, freed slots get a reserved tag, giving deterministic detection of access to freed memory ([README](https://raw.githubusercontent.com/GrapheneOS/hardened_malloc/main/README.md)). It does not use type information.

| Allocator | Separates by | Metadata | Reuse policy | Uses types |
|---|---|---|---|---|
| glibc malloc | Size | Inline headers; encoded tcache and fastbin pointers | Immediate (LIFO per size) | No |
| Scudo | Size | Checksummed inline header | Randomized; optional quarantine | No |
| hardened_malloc | Size, each in its own region | Out of line | Randomized and delayed; quarantines | No |
| PartitionAlloc | Partition, then size | Out of line (encoded free list inline) | Address range kept per bucket; MiraclePtr quarantine | Via partitions, now AllocToken |
| xzone malloc | Type bucket, then size | (not covered here) | Type-segregated | Yes, compiler descriptors |
| `kalloc_type` | Signature group, then size | Out of line | Sequestered, randomized per boot | Yes, compiler signatures |
| Linux SLUB, 7.2 typed | Size, then 16 token partitions | In-page freelist, obfuscated | Pages can move between caches | Yes, AllocToken |

### Protecting the Allocator's Own Metadata

Before an attacker gets to type confusion, there is an easier target: the allocator's free list. If a freed slot's first word is the "next free" pointer, overwriting it makes a later `malloc` return an address of the attacker's choosing. glibc's **safe-linking** (glibc 2.32, 2020) masks those pointers with the address they are stored at ([Check Point](https://research.checkpoint.com/2020/safe-linking-eliminating-a-20-year-old-malloc-exploit-primitive/)):

$$\text{PROTECT}(P) = (L \gg 12) \oplus P$$

In plain English: the stored value is the real pointer XORed with the page number of the slot holding it. Without leaking a heap address, the attacker can't compute what to write, and a wrong guess usually fails glibc's 16-byte alignment check on the decoded pointer ("15 out of 16 times" on 64-bit). It has no memory cost and no measurable speed cost in glibc's benchmarks.

The stronger answer is not to keep metadata next to user data at all, which is what hardened_malloc, PartitionAlloc and XNU do.

### GWP-ASan - Sampling Instead of Separating

GWP-ASan takes a random tiny fraction of allocations and gives each its own page with guard pages around it; freeing unmaps the page, so both overflows and later uses fault immediately with a precise report ([Chromium](https://www.chromium.org/Home/chromium-security/articles/gwp-asan); details in [[Sanitizers]]). Android runs it on randomly chosen system processes and, since Android 14, in a *recoverable* mode on about 1% of app launches: the fault is reported and the app keeps running, with one report per launch and a fixed cost of about 70 KiB per process ([Android](https://developer.android.com/ndk/guides/gwp-asan)). It needs no recompilation. Its job is to find the bugs, so they get fixed; isolation's job is to make the ones not yet found useless.

### Measured - Reuse and the Memory Cost of Isolation

Two small experiments on this run's machine (x86-64, 4 cores, Ubuntu 24.04, glibc 2.39, GCC 13.3 and Clang 18.1 at `-O2`). Clang 18 has no allocation tokens, so the "typed" allocator is a 30-line toy that keeps one free list per token, with the token passed by hand where `-fsanitize=alloc-token` would pass it automatically:

```c
#define NTOK 2
static struct node *freelist[NTOK];
static void *typed_malloc(size_t n, int tok) { /* pop freelist[tok], else bump-allocate from tok's own chunk */ }
static void  typed_free(void *p, int tok)    { /* push onto freelist[tok] only */ }
enum { TOK_DATA = 0, TOK_PTR = 1 };          // the pointer/data split
```

**1. Does a freed `Session` become a `Packet`?**

| Allocator | Freed `Session` at | New `Packet` at | Result |
|---|---|---|---|
| glibc `malloc` (GCC and Clang builds) | `0x...82a0` | `0x...82a0` | Same slot: the UAF from [[#The Problem\|The Problem]] works |
| Toy typed allocator | `0x...2fc010` | `0x...1fb010` | Different pool: the stale pointer can't see attacker bytes |

**2. What does isolation cost when the type mix changes?** Allocate 2,000,000 `Session`s (32 bytes each, every object written), free them all, then allocate 2,000,000 `Packet`s. Peak resident memory, including a 15 MiB array of pointers, identical over three runs:

| Allocator | After the `Session`s | After the `Packet`s |
|---|---|---|
| glibc `malloc` | 108 MiB | 108 MiB (reuses the freed slots) |
| Toy typed allocator | 77 MiB | 139 MiB (+61 MiB: the freed `Session` memory can't hold `Packet`s) |

The first table is the whole security argument; the second is the whole cost argument. glibc pays 16 bytes of header per 32-byte object but recycles memory freely. The toy has no headers but strands 61 MiB, exactly $2{,}000{,}000 \times 32$ bytes, because memory freed by one type is useless to another. Real typed allocators reduce this by returning whole empty pages to the OS while keeping their virtual addresses reserved (PartitionAlloc, XNU sequestering), so the cost becomes address space rather than RAM. That only works when a whole page empties out, which is why fragmentation is the standing complaint about type isolation.

## ***Where It Is Now***
---
*As of November 2026, typed allocation is the default on Apple platforms, available upstream in Clang for anyone's allocator, and rolling into Linux and Chrome. The open frontier is the layer below: pages moving between pools, and objects within one pool.*

| Where | State (dated) | Source |
|---|---|---|
| Clang | Allocation tokens (`-fsanitize=alloc-token`, `__builtin_infer_alloc_token`) released in Clang 22; P2719 type-aware `operator new` implemented | [Clang 22 notes](https://releases.llvm.org/22.1.0/tools/clang/docs/ReleaseNotes.html), [Clang docs](https://clang.llvm.org/docs/CXXTypeAwareAllocators.html) |
| Linux | Typed `kmalloc` partitions merged for 7.2 (June 2026), default when built with Clang 22+; random mode still available | [7.2 slab pull](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2606.1/14295.html), [LWN](https://lwn.net/Articles/1078699/) |
| Chrome | PartitionAlloc accepts AllocToken and picks between two roots (January 2026); MiraclePtr on in all non-renderer processes on Windows and Android since September 2022, and on ChromeOS, macOS and Linux since June 2023 | [commit](https://chromium.googlesource.com/chromium/src/base/allocator/partition_allocator/+/936619c71ecb17c0e2482cf86be3f3f417b2f683), [Google](https://security.googleblog.com/2024/01/miracleptr-protecting-users-from-use.html) |
| Apple | `kalloc_type` (kernel), xzone malloc (user space), libpas (WebKit) all type-aware; since September 2025, hardware tagging (EMTE) is layered on top to separate small allocations within one type bucket, on A19 devices | [Apple MIE](https://security.apple.com/blog/memory-integrity-enforcement/) |
| Android | Scudo default; GWP-ASan on random system processes and, recoverably, on about 1% of app launches since Android 14 | [LLVM](https://llvm.org/docs/ScudoHardenedAllocator.html), [Android](https://developer.android.com/ndk/guides/gwp-asan) |
| C++ standard | P2719 R7 (July 2026) in core-wording review; not in C++26 | [P2719R7](https://open-std.org/JTC1/SC22/WG21/docs/papers/2026/p2719r7.html) |

Apple's Memory Integrity Enforcement write-up states the current division of labour most clearly. Allocators can only protect at page granularity (16 KB on iOS), which fits multi-page allocations but can't stop an attack between two objects in the same type bucket. So Apple relies on the typed allocators first and uses memory tagging "to protect only smaller individual allocations within a type bucket", because tag checking "imposes a performance cost" ([Apple, 2025](https://security.apple.com/blog/memory-integrity-enforcement/)). Type isolation and tagging (see [[Hardware Memory Safety]]) are complements: isolation handles the cross-type attacks cheaply; tags handle same-type reuse and adjacent overflows.

In the kernel, the cross-cache problem is unsolved. Attacks published in 2025 and 2026 free a whole slab page and get it reused by another cache, and `SLAB_VIRTUAL`, the proposal to give the kernel XNU-style sequestering, was still unmerged (details in [[Kernel Security Hardening]]).

## ***Trade-offs & Open Problems***
---
*Isolation buys security with memory, inference buys automation with coverage gaps, and every grouping of types leaves some same-group attack open. The deeper limit is that an allocator only controls where objects go, not what stale pointers do.*

| Design choice | Buys | Costs |
|---|---|---|
| More, finer pools | Fewer types an attacker can overlap | Fragmentation; memory stranded per type (+61 MiB in the toy experiment) |
| Coarse pointer/data split | Cheap; removes the most valuable overlap | All pointer-holding types still share space |
| Randomized type-to-bucket mapping | Attacker must discover or guess the layout | Collisions happen by chance; per-boot discovery may be possible |
| Deterministic mapping | Guaranteed separation of chosen classes | Predictable, so attackers can plan around it (LWN's point on Linux 7.2) |
| Virtual sequestering | Freed pages can't move to another pool | Address space; doesn't help within a pool |
| Quarantine and delayed reuse | Stale pointers hit poisoned memory | Memory held back; MiraclePtr's 5.5% to 8% on desktop |
| Hardware tagging on top | Catches same-type reuse and adjacent overflows | Silicon, tag storage and CPU time; Apple limits it to small allocations |

Open problems:

- **Inference coverage.** C allocations through wrappers, `void *` pools, and `malloc(n)` with a computed size give the compiler nothing to work with. Linux still had 186 sites without a type after targeted cleanup ([Elver, 2026](https://lkml.indiana.edu/2604.3/00839.html)); each one falls into the shared fallback pool.
- **What counts as "data".** Apple lists the known weak spots of signatures: pointers hidden in integer fields look like data, and lengths, offsets and reference counts are treated as data even though corrupting them is as useful to an attacker as corrupting a pointer ([Apple, 2022](https://security.apple.com/blog/towards-the-next-generation-of-xnu-memory-safety/)). XNU added annotations (`__kernel_ptr_semantics`, `__kernel_data_semantics`) for the first problem; the second has no general fix.
- **Same-type attacks.** Type-safe reuse still lets a stale pointer read or write another live object of the same type, for example another user's credentials. Cling's paper says so directly, and it is the gap memory tagging is now used to fill.
- **Page-level reuse.** Separate caches over a shared page allocator leak across the boundary. User-space allocators that keep address ranges per pool avoid it; the Linux kernel has not adopted that.
- **Deterministic versus random.** Typed partitions are predictable; random ones aren't but don't separate types reliably. No allocator yet ships both at once (for example, randomizing which types share a typed partition), and the kernel leaves the choice to distributions.
- **Standardization.** C has no way to pass a type to `malloc`; each vendor has its own ABI (`__alloc_token_*` upstream, `malloc_type_*` on Apple). P2719 gives C++ an exact, portable path, but is not yet in the standard.
- **Measuring benefit.** Only Chrome has published an "X% of real bugs mitigated" figure (MiraclePtr's 57%). For typed partitions there are design arguments and exploit write-ups, but no comparable field data.

## ***Resources***
---
*Start with Apple's kalloc_type post for the clearest explanation of why and how, the Clang AllocToken page for the upstream mechanism, and the PartitionAlloc design doc for address-space isolation done in user space.*

**Compiler support**
- [Allocation Tokens](https://clang.llvm.org/docs/AllocToken.html), Clang documentation; [Clang 22.1.0 release notes](https://releases.llvm.org/22.1.0/tools/clang/docs/ReleaseNotes.html).
- [C++ Type Aware Allocators](https://clang.llvm.org/docs/CXXTypeAwareAllocators.html), Clang documentation; [P2719R7, Type-aware allocation and deallocation functions](https://open-std.org/JTC1/SC22/WG21/docs/papers/2026/p2719r7.html), Dionne, Hunt and Serebrennikov, July 2026.
- [Mitigating use-after-free security vulnerabilities](https://llvm.org/devmtg/2024-10/slides/techtalk/Hunt-Mitigating-use-after-free-security-vulnerabilities.pdf), Oliver Hunt, LLVM Developers' Meeting 2024 (typed memory operations).
- [Adopting type-aware memory allocation](https://developer.apple.com/documentation/xcode/adopting-type-aware-memory-allocation.md), Apple developer documentation.

**Allocators**
- [Towards the next generation of XNU memory safety: kalloc_type](https://security.apple.com/blog/towards-the-next-generation-of-xnu-memory-safety/), Apple Security Research, October 2022.
- [Memory Integrity Enforcement](https://security.apple.com/blog/memory-integrity-enforcement/), Apple Security Research, September 2025.
- [PartitionAlloc Design](https://chromium.googlesource.com/chromium/src/+show/main/base/allocator/partition_allocator/PartitionAlloc.md); [AllocToken support in PartitionAlloc](https://chromium.googlesource.com/chromium/src/base/allocator/partition_allocator/+/936619c71ecb17c0e2482cf86be3f3f417b2f683), January 2026.
- [MiraclePtr: protecting users from use-after-free vulnerabilities on more platforms](https://security.googleblog.com/2024/01/miracleptr-protecting-users-from-use.html), Google Security Blog, January 2024.
- [Scudo Hardened Allocator](https://llvm.org/docs/ScudoHardenedAllocator.html), LLVM documentation.
- [hardened_malloc README](https://raw.githubusercontent.com/GrapheneOS/hardened_malloc/main/README.md), GrapheneOS.
- [Libpas](https://docs.webkit.org/Deep%20Dive/Libpas/Libpas.html), WebKit documentation; [bmalloc should support strictly type-segregated isolated heaps](https://bugs.webkit.org/show_bug.cgi?id=178108), WebKit bug 178108, 2017.

**Kernel**
- [slab: support for compiler-assisted type-based slab cache partitioning (v3)](https://lkml.indiana.edu/2604.3/00839.html), Marco Elver, April 2026; [slab updates for 7.2](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2606.1/14295.html), Vlastimil Babka, June 2026.
- [Hardening the kernel with allocation tokens and bootpatch-SLR](https://lwn.net/Articles/1078699/), LWN, June 2026.

**Sampling and metadata hardening**
- [GWP-ASan: Detect bugs in the wild](https://www.chromium.org/Home/chromium-security/articles/gwp-asan), Chromium, 2019; [GWP-ASan](https://developer.android.com/ndk/guides/gwp-asan), Android NDK guide.
- [Safe-Linking: Eliminating a 20 year-old malloc() exploit primitive](https://research.checkpoint.com/2020/safe-linking-eliminating-a-20-year-old-malloc-exploit-primitive/), Check Point Research, 2020.

**Research lineage**
- Berger and Zorn, [DieHard: Probabilistic Memory Safety for Unsafe Languages](https://people.cs.umass.edu/~emery/pubs/fp014-berger.pdf), PLDI 2006.
- Akritidis, [Cling: A Memory Allocator to Mitigate Dangling Pointers](https://usenix.org/legacy/event/sec10/tech/full_papers/Akritidis.pdf), USENIX Security 2010.
- van der Kouwe et al., [Type-After-Type: Practical and Complete Type-Safe Memory Reuse](https://research.vu.nl/en/publications/type-after-type-practical-and-complete-type-safe-memory-reuse/), ACSAC 2018.
- [Isolated Heap & Friends: Object Allocation Hardening in Web Browsers](https://labs.withsecure.com/blog/isolated-heap-friends-object-allocation-hardening-in-web-browsers), WithSecure Labs, June 2014.

## ***Related Notes***
---
*The detectors that find heap bugs, the hardware and kernel defences that complement allocators, and the language features that remove the bugs instead.*

- [[Sanitizers]] — ASan, HWASan and GWP-ASan find the bugs these allocators make hard to exploit; AllocToken ships under `-fsanitize`.
- [[Hardware Memory Safety]] — Arm MTE and Apple's EMTE, which protect within a type bucket.
- [[Kernel Security Hardening]] — Linux's slab hardening history and the cross-cache attacks typed partitions don't stop.
- [[Code-Pointer Integrity and SafeStack]] — The stack-side version of separating overflowable objects from sensitive ones: SafeStack's unsafe stack and CPI's safe region.
- [[Memory Allocators]] — Size classes, slabs and SLUB, the machinery being hardened.
- [[Arena and Bump Allocators]] — Allocators that group objects by lifetime rather than by type.
- [[Region-Based Memory Management]] — Lifetime-based allocation as a language feature.
- [[Garbage Collection]] — Managed languages, where reuse only happens after no pointer remains.
- [[Reference Counting and Reuse]] — Reuse of freed cells by the compiler, safe because the type system knows no alias remains.
- [[Linear and Uniqueness Types]] — Ruling out use-after-free statically.
- [[Flow-Sensitive Borrow Checking]] — Rust's static answer to dangling pointers.
- [[Undefined Behavior and Compiler Semantics]] — Why a use-after-free has no defined meaning for the compiler to protect.
- [[Memory Models and Pointer Provenance]] — What a pointer to freed memory is, formally.
- [[Pointer and Alias Analysis]] — The type and layout reasoning allocation-type inference builds on.
- [[Data Layout Optimization]] — Placement for speed rather than security; pool allocation by data structure.
- [[Software Fault Isolation]] — Isolation at the granularity of whole modules instead of types.
- [[Bounds Check Elimination]] — Spatial safety checks, the other half of memory safety.
- [[Spectre Mitigations in Compilers]] — Speculative attacks, including on allocator tags.
- [[Hardened C++ Standard Libraries]] — Bounds-checked containers, the library side of hardening C++.
- [[Stack Protector and Canaries]] — The stack's version of a canary, checked at function return.
- [[Transient Execution Attacks and Mitigations]] — Why Apple protects tag values from speculation.
- [[LLVM]] — Where AllocToken and Scudo live.
- [[Pointer Authentication]] — The signed pointers Apple's type signatures track, and arm64e's other protections.
- [[CRC and GF(2) Code Generation]] — How a CRC-32, the core of Scudo's header checksum, is computed with and without a CRC instruction.
