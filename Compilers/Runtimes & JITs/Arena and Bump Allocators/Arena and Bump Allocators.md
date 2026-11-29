---
tags:
  - compilers
  - runtimes
  - memory-management
  - allocators
  - arenas
  - bump-allocation
  - regions
  - llvm
  - rustc
  - v8
  - tlab
  - go
  - zig
  - rust
status: complete
sources:
  - https://www.cs.princeton.edu/research/techreps/719
  - https://people.cs.umass.edu/%7Eemery/pubs/berger-oopsla2002.pdf
  - https://gcc.gnu.org/onlinedocs/libiberty/Obstacks.html
  - https://apr.apache.org/docs/apr/group__apr__pools.html
  - https://www.llvm.org/doxygen/Allocator_8h_source.html
  - https://llvm.org/doxygen/classllvm_1_1BumpPtrAllocatorImpl.html
  - https://rustc-dev-guide.rust-lang.org/memory.html
  - https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_arena/lib.rs.html
  - https://chromium.googlesource.com/v8/v8/+/4882bb6a8ae842a3c797caf1e9ec794de6fef291/src/zone/zone.h
  - https://fitzgen.com/2019/11/01/always-bump-downwards.html
  - https://coredumped.dev/2024/03/25/bump-allocation-up-or-down/
  - https://docs.rs/crate/bumpalo/3.20.2/source/README.md
  - https://docs.rs/crate/bump-scope/2.2.0/source/CHANGELOG.md
  - https://shipilev.net/jvm/anatomy-quarks/4-tlab-allocation
  - https://cs.cornell.edu/%7Easampson/blog/flattening.html
  - https://docs.rs/crate/cranelift-entity/0.134.3/source/README.md
  - https://protobuf.dev/reference/cpp/arenas
  - https://docs.rs/crate/protobuf/4.35.0-rc.2/source/src/upb/arena.rs
  - https://nullprogram.com/blog/2023/09/27/
  - https://nullprogram.com/blog/2025/10/16/
  - https://dum-e.deib.polimi.it/docs/en/cpp/memory/monotonic_buffer_resource.html
  - https://www.mintlify.com/ziglang/zig/api/arena
  - https://ziglang.org/download/0.16.0/release-notes.html
  - https://ziglang.org/news/0.16.0-released/
  - https://pkg.odin-lang.org/core/mem/virtual/
  - https://docs.oracle.com/en/java/javase/25/core/memory-segments-and-arenas.html
  - https://openjdk.org/jeps/454
  - https://github.com/golang/go/issues/51317
  - https://go.googlesource.com/proposal/+/HEAD/design/70257-memory-regions.md
  - https://github.com/golang/go/issues/70257
  - https://goals.rust-lang.org/2026/allocators-1.0.html
  - https://arxiv.org/pdf/2309.02983
  - https://gcc.gnu.org/onlinedocs/gcc-16.1.0/gccint/Type-Information.html
  - https://v8.dev/blog/optimizing-v8-memory
  - https://clang.llvm.org/doxygen/ASTContextAllocate_8h_source.html
  - https://en.wikipedia.org/wiki/Region-based_memory_management
created: 2026-11-28
updated: 2026-11-28
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Bump Pointer|The Bump Pointer]]
    - [[#Chunks, Growth and Big Objects|Chunks, Growth and Big Objects]]
    - [[#What an Arena Gives Up|What an Arena Gives Up]]
    - [[#The Family - Obstacks, Pools, Reaps and Scratch Marks|The Family - Obstacks, Pools, Reaps and Scratch Marks]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Worked Example - An Arena in a Dozen Lines|Worked Example - An Arena in a Dozen Lines]]
    - [[#Bump Up or Bump Down|Bump Up or Bump Down]]
    - [[#Inside Compilers - LLVM, Clang, rustc and V8|Inside Compilers - LLVM, Clang, rustc and V8]]
    - [[#Arenas of Indices|Arenas of Indices]]
    - [[#Destructors and Ownership Across Arenas|Destructors and Ownership Across Arenas]]
    - [[#Bump Allocation Inside a Garbage Collector|Bump Allocation Inside a Garbage Collector]]
    - [[#Implementations Side by Side|Implementations Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*An arena hands out memory by moving one pointer forward (or backward) through a big block, and frees everything it handed out in one step. That makes allocation a handful of instructions and freeing almost free, at the price of never freeing one object early. Nearly every production compiler is built on arenas, and every fast garbage collector allocates the same way.*

- **The fast path is a pointer bump and a bounds check.** Hanson's 1988 arena allocator cost, per byte allocated, "almost half the cost of quick fit and less than twice the cost of stack allocation" ([Hanson, Princeton TR-191-88](https://www.cs.princeton.edu/research/techreps/719)). Rust's `bumpalo` reaches about 2.7 ns per allocation ([Fitzgerald 2019](https://fitzgen.com/2019/11/01/always-bump-downwards.html)).
- **Compilers live on them.** LLVM's `BumpPtrAllocator` is the workhorse arena of LLVM and Clang ([Allocator.h](https://www.llvm.org/doxygen/Allocator_8h_source.html)); rustc allocates types once in an arena and every `'tcx` reference "refers to arena-allocated data" ([rustc dev guide](https://rustc-dev-guide.rust-lang.org/memory.html)); V8's parser and compilers allocate in `Zone`s whose chunks "cannot be deallocated individually" ([V8 zone.h](https://chromium.googlesource.com/v8/v8/+/4882bb6a8ae842a3c797caf1e9ec794de6fef291/src/zone/zone.h); [V8 blog](https://v8.dev/blog/optimizing-v8-memory)).
- **Servers use them per request.** Apache's pools free a whole connection's memory at once ([APR](https://apr.apache.org/docs/apr/group__apr__pools.html)); C++ protobuf recommends one arena per request because allocation is a large share of protobuf CPU time ([protobuf.dev](https://protobuf.dev/reference/cpp/arenas)); Google's Go arena experiment saved "up to 15% in CPU and memory usage" for large applications ([golang/go#51317](https://github.com/golang/go/issues/51317)).
- **The costs are retention and safety.** Region allocators in a 2002 study used 23% more peak memory on average than freeing promptly ([Berger, Zorn, McKinley](https://people.cs.umass.edu/%7Eemery/pubs/berger-oopsla2002.pdf)), and an unchecked arena turns a kept pointer into a use-after-free. [[Region-Based Memory Management]] is the line of work that makes the second cost go away with types.
- **As of November 2026:** Zig 0.16 (April 2026) made `ArenaAllocator` lock-free and thread-safe ([release notes](https://ziglang.org/download/0.16.0/release-notes.html)); Rust's 2026 "Allocators 1.0" goal aims to stabilize the `Allocator` trait that arena crates plug into ([goal](https://goals.rust-lang.org/2026/allocators-1.0.html)); Go's arena package is still "on hold indefinitely" while its `region.Do` replacement has a design but no prototype ([#51317](https://github.com/golang/go/issues/51317), [#70257](https://github.com/golang/go/issues/70257)).

## ***The Problem***
---
*A general-purpose `malloc` pays to support any object dying at any time. Most compiler and server data dies in batches (after a pass, a function, a request), so that generality is wasted work, and one `free` per object is a lot of wasted work.*

A compiler parsing a large file creates millions of small objects (tokens, AST nodes, types, IR instructions) that all stay alive until some phase ends and then all die together. With `malloc`/`free` each of them costs a size-class lookup and a free-list push on the way in and the same on the way out, plus a header. With a tracing collector they cost little on the way in, but every collection that runs while they are alive traces them again ([[Garbage Collection]]).

| | `malloc` / `free` | Tracing GC | Arena |
|---|---|---|---|
| Allocate | size-class bins, thread cache, maybe a lock | bump pointer in a thread-local buffer | bump pointer |
| Free one object | `free(p)`: find its bin, push it | nothing; collector finds it dead | not supported (or only the last one) |
| Free a batch of *n* | *n* calls | done by the collector, on its schedule | one call: reset the pointer or return the chunks |
| Per-object header | usually 8 to 16 bytes | type/mark header | none |
| Locality | depends on free-list history | good after compaction | objects allocated together sit together |
| Who guarantees safety | the programmer | the collector | the programmer, a type system, or nobody |

The last row is where arenas get dangerous and where [[Region-Based Memory Management]] gets interesting. The rest of the table is why arenas keep winning benchmarks: Berger, Zorn and McKinley found that a good general-purpose allocator matched six of eight custom allocators, and the two it could not match were region allocators, by up to 44% ([OOPSLA 2002](https://people.cs.umass.edu/%7Eemery/pubs/berger-oopsla2002.pdf)).

## ***Foundations***
---
*Four ideas carry the rest: the bump itself, how an arena grows when a chunk fills up, what it deliberately cannot do, and the handful of variants (obstacks, pools, reaps, scratch marks) that each give some of that back.*

### The Bump Pointer

An arena holds a current chunk with a cursor `ptr` and a limit `end`. To allocate `n` bytes aligned to `a` (a power of two), round the cursor to the alignment, add `n`, and check the limit:

$$p' = \big((p + a - 1) \land \lnot(a - 1)\big) + n, \qquad \text{succeed if } p' \le \mathit{end}$$

In plain English: move the cursor up to the next multiple of `a`, that is where the object goes, and the cursor's new home is just past the object. If that would run past the end of the chunk, take the slow path. Nothing is recorded about the object: no size, no header, no list entry. That is why it is fast and why the arena cannot later free that object alone.

Bumping *downward* from the end of the chunk replaces the round-up with a mask:

$$p' = (p - n) \land \lnot(a - 1), \qquad \text{succeed if } p' \ge \mathit{start}$$

Read: step back `n` bytes, then clear the low bits to align down. Clearing bits can never overflow, so one overflow check disappears ([Fitzgerald 2019](https://fitzgen.com/2019/11/01/always-bump-downwards.html)); [[#Bump Up or Bump Down|Bump Up or Bump Down]] covers whether that matters.

### Chunks, Growth and Big Objects

When the current chunk is full the slow path gets a new one from an upstream allocator (usually `malloc` or the OS). The policies are similar everywhere:

- **Geometric growth.** C++'s `std::pmr::monotonic_buffer_resource` obtains buffers whose sizes follow "a geometric progression" ([cppreference](https://dum-e.deib.polimi.it/docs/en/cpp/memory/monotonic_buffer_resource.html)). rustc's arenas start at a 4 KiB page and double until they reach 2 MiB huge pages, a choice that "scales well, from arenas that are barely used up to arenas that are used for 100s of MiBs" ([rustc_arena](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_arena/lib.rs.html)). LLVM doubles more slowly: slab *i* is $4096 \cdot 2^{\min(30,\ \lfloor i/8 \rfloor)}$ bytes, so the size doubles every 8 slabs ([Allocator.h](https://www.llvm.org/doxygen/Allocator_8h_source.html)).
- **Big objects get their own chunk.** LLVM forces allocations above `SizeThreshold` "into their own slab", which it calls a custom-size slab ([BumpPtrAllocatorImpl](https://llvm.org/doxygen/classllvm_1_1BumpPtrAllocatorImpl.html)). Otherwise one big request would waste the rest of a fresh chunk.
- **Reserve, then commit.** Odin's virtual-memory arenas reserve a large address range (1 GiB by default on 64-bit) and commit pages as the cursor advances, so the arena never moves and never chains chunks ([core:mem/virtual](https://pkg.odin-lang.org/core/mem/virtual/)).
- **Reset keeps capacity.** Zig's `reset(.retain_capacity)` keeps the largest buffer for the next round, and LLVM's `Reset()` frees "all but the current slab" ([Zig ArenaAllocator](https://www.mintlify.com/ziglang/zig/api/arena); [BumpPtrAllocatorImpl](https://llvm.org/doxygen/classllvm_1_1BumpPtrAllocatorImpl.html)). A server that resets one arena per request touches warm memory every time.

```mermaid
flowchart LR
    A["alloc(n, align)"] --> B{"aligned ptr + n<br/>fits in chunk?"}
    B -- "yes (fast path)" --> C["ptr += n<br/>return old ptr"]
    B -- "no (slow path)" --> D{"n above<br/>big-object threshold?"}
    D -- yes --> E["malloc a chunk of exactly n<br/>(current chunk untouched)"]
    D -- no --> F["malloc next chunk<br/>(size grows geometrically)"]
    F --> C
    G["reset / free_all"] --> H["drop or rewind every chunk<br/>(one operation)"]
```

### What an Arena Gives Up

- **Individual free.** Most arenas ignore it. LLVM's `Deallocate` only poisons the bytes for AddressSanitizer, with the comment "Bump pointer allocators are expected to never free their storage" ([Allocator.h](https://www.llvm.org/doxygen/Allocator_8h_source.html)); `monotonic_buffer_resource::do_deallocate` is a no-op ([cppreference](https://dum-e.deib.polimi.it/docs/en/cpp/memory/monotonic_buffer_resource.html)). Zig's arena frees an allocation only if it is the most recent one ([Zig ArenaAllocator](https://www.mintlify.com/ziglang/zig/api/arena)).
- **Destructors.** V8's zone objects are never deleted individually and their destructors "will not be called" ([zone.h](https://chromium.googlesource.com/v8/v8/+/4882bb6a8ae842a3c797caf1e9ec794de6fef291/src/zone/zone.h)); `bumpalo` documents that "allocated objects' Drop implementations are not invoked" ([bumpalo](https://docs.rs/crate/bumpalo/3.20.2/source/README.md)). An object that owns a heap buffer or a file handle leaks it. [[#Destructors and Ownership Across Arenas|Destructors and Ownership Across Arenas]] shows the workarounds.
- **Prompt reuse.** A dead object's bytes stay unusable until the whole arena goes. That is the retention cost in [[#Trade-offs & Open Problems|Trade-offs & Open Problems]].
- **Safety, unless something supplies it.** A pointer that outlives `arena_free` dangles. The answers are a type system ([[Region-Based Memory Management]], Rust lifetimes), a run-time check (Java's closed-arena exception, Go's unmapped pages), or programmer discipline.

### The Family - Obstacks, Pools, Reaps and Scratch Marks

| Variant | What it adds back | Example |
|---|---|---|
| **Obstack** | Stack-ordered freeing: free an object and everything allocated after it; grow the newest object in place | GNU libc and libiberty; "a pool of memory containing a stack of objects" where "the last object allocated must always be the first one freed" ([libiberty](https://gcc.gnu.org/onlinedocs/libiberty/Obstacks.html)) |
| **Pool hierarchy** | Nested lifetimes: clearing a pool "destroys all subpools" and runs registered cleanups | Apache APR, one pool per connection with sub-pools per request ([APR](https://apr.apache.org/docs/apr/group__apr__pools.html); [Berger et al.](https://people.cs.umass.edu/%7Eemery/pubs/berger-oopsla2002.pdf)) |
| **Reap** | Individual deletion inside a region, falling back to heap-like reuse | Berger et al.; 0% to 8% slower than pure regions, and 21% to 47% faster than the Lea allocator on the region benchmarks ([OOPSLA 2002](https://people.cs.umass.edu/%7Eemery/pubs/berger-oopsla2002.pdf)) |
| **Scratch mark** | Save the cursor, allocate temporaries, rewind to the mark | Odin's `arena_temp_begin`/`arena_temp_end` ([core:mem/virtual](https://pkg.odin-lang.org/core/mem/virtual/)); Wellons passes the arena header *by value* so a callee's allocations vanish when it returns ([nullprogram 2023](https://nullprogram.com/blog/2023/09/27/)); the `bump-scope` crate's scopes and checkpoints ([changelog](https://docs.rs/crate/bump-scope/2.2.0/source/CHANGELOG.md)) |
| **Typed arena** | One type per arena, so destructors can run at the end | rustc's `TypedArena<T>`, LLVM's `SpecificBumpPtrAllocator<T>` |
| **Index arena** | Objects referred to by 32-bit indices, not pointers | Cranelift's `PrimaryMap`, flattened ASTs ([[#Arenas of Indices|Arenas of Indices]]) |

## ***How We Got Here***
---
*Arenas started as a systems trick and never stopped being one. The research thread (regions with type systems) branched off in 1994; the engineering thread kept refining the same bump-and-reset loop for compilers, servers and garbage collectors.*

```mermaid
timeline
    title Arenas and bump allocation
    1967 : Ross's AED "zones" free many objects at once
    1988 : Hanson's arena allocator (Princeton TR-191-88)
    1980s-90s : GNU obstacks used in GCC and libc
              : Apache pools, nested per connection and request
    1994 : Tofte-Talpin regions make arenas type-safe
    2002 : Berger, Zorn, McKinley measure custom allocators; reaps
    2000s : LLVM BumpPtrAllocator and V8 Zones under compilers
          : TLAB bump allocation standard in JVMs
    2017 : C++17 std::pmr::monotonic_buffer_resource
    2019 : bumpalo switches to bumping downward
    2022 : Go arena experiment (later put on hold)
    2024 : Java FFM API final with Arena (JDK 22)
         : Go memory regions design (region.Do)
    2026 : Zig 0.16 lock-free ArenaAllocator
         : Rust Allocators 1.0 project goal
```

| Year | Milestone | Why it mattered |
|---|---|---|
| 1967 | Ross's AED zones ([Wikipedia](https://en.wikipedia.org/wiki/Region-based_memory_management)) | Bulk freeing as a named idea |
| 1988 | Hanson, "Fast allocation and deallocation of memory based on object lifetimes" ([TR-191-88](https://www.cs.princeton.edu/research/techreps/719)) | Allocate everything with the same lifetime "from a list of large arenas", free the list at once; ANSI C code included; lcc is one of the region-allocator programs Berger et al. later measured |
| 1980s-90s | GNU obstacks ([libiberty](https://gcc.gnu.org/onlinedocs/libiberty/Obstacks.html)) | GCC's obstack use is one of the region benchmarks in the 2002 study (`176.gcc`); today GCC instead manages most of its IR with its own garbage collector driven by `GTY(())` markers ([GCC internals](https://gcc.gnu.org/onlinedocs/gcc-16.1.0/gccint/Type-Information.html)) |
| 1990s | Apache pools ([APR](https://apr.apache.org/docs/apr/group__apr__pools.html)) | Nested pools turn request lifetimes into allocator structure |
| 1994 | Tofte and Talpin | Regions with a soundness proof; see [[Region-Based Memory Management]] |
| 2002 | *Reconsidering Custom Memory Allocation* ([OOPSLA](https://people.cs.umass.edu/%7Eemery/pubs/berger-oopsla2002.pdf)) | Showed most custom allocators were not worth it, regions were, and their space cost was real |
| 2017 | C++17 polymorphic memory resources ([cppreference](https://dum-e.deib.polimi.it/docs/en/cpp/memory/monotonic_buffer_resource.html)) | An arena in the C++ standard library, pluggable into standard containers |
| 2019 | "Always bump downwards" ([Fitzgerald](https://fitzgen.com/2019/11/01/always-bump-downwards.html)) | Shaved the fast path; rustc's `DroplessArena` cites it ([rustc_arena](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_arena/lib.rs.html)) |
| 2022-23 | Go arenas, `GOEXPERIMENT=arenas` ([#51317](https://github.com/golang/go/issues/51317)) | 15% wins inside Google, then "on hold indefinitely due to serious API concerns" (17 January 2023) |
| 2024 | JEP 454 final in JDK 22 ([JEP](https://openjdk.org/jeps/454)) | Java gets confined, shared, automatic and global arenas for off-heap memory |
| 2024 | Go memory regions design ([design doc](https://go.googlesource.com/proposal/+/HEAD/design/70257-memory-regions.md)) | Arena-like bulk freeing without API changes, using a write barrier |
| 2026 | Zig 0.16 ([release notes](https://ziglang.org/download/0.16.0/release-notes.html)) | Thread-safe arena without a lock |

## ***How It Works***
---
*A minimal arena fits in a dozen lines; everything after that is engineering around four questions: which direction to bump, how a compiler threads arenas through its data structures, what to do about destructors, and how a garbage collector reuses the same fast path.*

### Worked Example - An Arena in a Dozen Lines

Chris Wellons's C arena is two pointers. Allocation takes a size, an alignment and a count, so callers never multiply sizes by hand, and it zeroes memory by default ([nullprogram 2023](https://nullprogram.com/blog/2023/09/27/)):

```c
typedef struct {
    char *beg;
    char *end;
} arena;

void *alloc(arena *a, ptrdiff_t size, ptrdiff_t align, ptrdiff_t count)
{
    ptrdiff_t padding = -(uintptr_t)a->beg & (align - 1);
    ptrdiff_t available = a->end - a->beg - padding;
    if (available < 0 || count > available/size) {
        abort();  // one possible out-of-memory policy
    }
    void *p = a->beg + padding;
    a->beg += padding + count*size;
    return memset(p, 0, count*size);
}
```

- `-(uintptr_t)a->beg & (align - 1)` is the number of bytes to the next multiple of `align`: the round-up from [[#The Bump Pointer|The Bump Pointer]], written as padding.
- `count > available/size` checks for overflow without multiplying first, so a huge `count` cannot wrap around and pass.
- There is no `free`. Passing `arena` *by value* to a helper gives it a private cursor: whatever it allocates is reclaimed when it returns, because the caller's copy of `beg` never moved. That one convention gives scratch memory with no API.

A compiler pass in this style allocates its temporary maps and work lists from a scratch arena, writes its results into a longer-lived arena it was handed by pointer, and returns. Nothing in the pass frees anything.

### Bump Up or Bump Down

Here are both fast paths in C, without the overflow checks a real allocator also needs:

```c
// Upward: round up, then add.
void *bump_up(char **ptr, char *end, size_t n, size_t a) {
    uintptr_t p = ((uintptr_t)*ptr + a - 1) & ~(uintptr_t)(a - 1);
    if (p + n > (uintptr_t)end) return slow_path(n, a);
    *ptr = (char *)(p + n);
    return (void *)p;
}

// Downward: subtract, then mask.
void *bump_down(char **ptr, char *start, size_t n, size_t a) {
    uintptr_t p = ((uintptr_t)*ptr - n) & ~(uintptr_t)(a - 1);
    if (p < (uintptr_t)start) return slow_path(n, a);
    *ptr = (char *)p;
    return (void *)p;
}
```

| | Bump up | Bump down |
|---|---|---|
| Overflow checks needed | round-up add and size add | size subtract only |
| Fitzgerald's count (2019) | 3 branches, 13 instructions | 2 branches, 11 instructions; `bumpalo` got "up to 19% better allocation throughput" |
| Growing the newest object (`realloc`) | in place: just move the cursor | must copy, because the object's start moves |
| With an enforced minimum alignment | a 2024 reply reworked it to 1 branch and found it "the optimal strategy the majority of the time" | still 2 branches |

Sources: [Fitzgerald 2019](https://fitzgen.com/2019/11/01/always-bump-downwards.html); [coredumped.dev 2024](https://coredumped.dev/2024/03/25/bump-allocation-up-or-down/). The practical lesson is that the direction matters less than fixing a minimum alignment (8 or 16 bytes) so most alignment arithmetic folds away at compile time. LLVM does exactly that: sizes are rounded up to `MinAlign` so the fast path "can skip realigning" unless a caller asks for more ([Allocator.h](https://www.llvm.org/doxygen/Allocator_8h_source.html)). rustc's `DroplessArena` bumps down, citing Fitzgerald ([rustc_arena](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_arena/lib.rs.html)).

Because the fast path is this short, it is always inlined; the allocator's real cost is how often the slow path runs, which geometric chunk growth keeps to $O(\log n)$ calls for $n$ bytes.

### Inside Compilers - LLVM, Clang, rustc and V8

**LLVM.** `BumpPtrAllocatorImpl<Alloc, SlabSize = 4096, SizeThreshold = SlabSize, GrowthDelay = 8>` allocates "as if by bump-pointer" from slabs obtained from `MallocAllocator` by default ([doxygen](https://llvm.org/doxygen/classllvm_1_1BumpPtrAllocatorImpl.html)). Useful extras:

- `identifyObject(ptr)` returns a stable index for any pointer the allocator handed out, which gives deterministic IDs for debugging and serialization ([doxygen](https://llvm.org/doxygen/classllvm_1_1BumpPtrAllocatorImpl.html)).
- `Deallocate` calls `__asan_poison_memory_region`, so [[Sanitizers|AddressSanitizer]] still catches a use of memory the code *said* it was done with, even though the bytes are not reused ([Allocator.h](https://www.llvm.org/doxygen/Allocator_8h_source.html)).
- `SpecificBumpPtrAllocator<T>` holds one type, which "allows calling the destructor in DestroyAll()": it walks every slab in `sizeof(T)` steps and runs `~T()` ([Allocator.h](https://www.llvm.org/doxygen/Allocator_8h_source.html)).

Clang declares placement `operator new` overloads taking an `ASTContext`, so AST nodes are created as `new (Context) IntegerLiteral(...)` and come from the context's allocator rather than the global heap ([ASTContextAllocate.h](https://clang.llvm.org/doxygen/ASTContextAllocate_8h_source.html)).

**rustc.** "Since A LOT of data structures are created during compilation, for performance reasons, we allocate them from a global memory pool. Each are allocated once from a long-lived *arena*" ([rustc dev guide](https://rustc-dev-guide.rust-lang.org/memory.html)). Two things follow:

- **Interning.** Before building a type, rustc checks whether an equal one exists; if so "we just get the same pointer we had before", so type equality is pointer equality ([rustc dev guide](https://rustc-dev-guide.rust-lang.org/memory.html)).
- **The arena's lifetime is a type parameter.** "The lifetime of that buffer is `'tcx`", and a reference with lifetime `'tcx` "refers to arena-allocated data". The borrow checker therefore proves that nothing in the compiler keeps a type past the arena, which is [[Region-Based Memory Management]] applied to the compiler's own heap.

`rustc_arena` supplies `TypedArena<T>`, which runs `T`'s destructors when the arena is dropped, and `DroplessArena`, which holds many types but asserts `!mem::needs_drop::<T>()` so it never has to ([rustc_arena](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_arena/lib.rs.html)).

**V8.** A `Zone` "supports very fast allocation of small chunks of memory"; chunks "cannot be deallocated individually, but instead the Zone supports deallocating all chunks in one fast operation". One revision of `zone.h` sizes segments between 8 KB and 32 KB, and `ZoneObject`'s `operator delete` is `UNREACHABLE()` ([zone.h](https://chromium.googlesource.com/v8/v8/+/4882bb6a8ae842a3c797caf1e9ec794de6fef291/src/zone/zone.h)). "Zones are used throughout V8's parser and compilers", and lifetime is the whole game: when Chrome 55 began freeing a background-parse zone immediately after compilation instead of keeping it alive, V8's peak zone memory fell by about 40% on average on desktop ([V8 blog, October 2016](https://v8.dev/blog/optimizing-v8-memory)). For a [[JIT Compilation|JIT]], the zone is the compile job's scratch heap. The [[Sea of Nodes]] note shows why this matters inside the optimizer: discarding the most recently allocated node is just moving the high-water mark back.

### Arenas of Indices

Instead of pointers into an arena, store objects in one growable array and refer to them by 32-bit index:

```rust
// Pointer tree                       // Flattened (index arena)
enum Expr {                           struct ExprRef(u32);
    Num(i64),                         enum Expr {
    Binary(BinOp,                         Num(i64),
           Box<Expr>, Box<Expr>),         Binary(BinOp, ExprRef, ExprRef),
}                                     }
                                      struct ExprPool(Vec<Expr>);
```

Adrian Sampson measured an interpreter over about 100 million AST nodes: 3.1 s with boxed nodes, 1.3 s flattened, a 2.4x speedup; skipping frees alone brought the boxed version to 1.9 s, so freeing had been about 38% of its time ([Sampson 2023](https://cs.cornell.edu/%7Easampson/blog/flattening.html)). Indices are half the size of pointers, survive serialization and reallocation of the array, and sidestep Rust's ownership rules for graphs with cycles. Cranelift builds its whole IR this way: its `PrimaryMap` "creates its own keys when elements are inserted", using "densely numbered entity references" ([cranelift-entity](https://docs.rs/crate/cranelift-entity/0.134.3/source/README.md)). The price is that a stale index is not caught by the type system either; it just reads the wrong node.

### Destructors and Ownership Across Arenas

Arena memory is freed in bulk, but objects can own things outside the arena (heap strings, file handles). Four strategies:

| Strategy | How | Example |
|---|---|---|
| Forbid them | Only accept types with no destructor | rustc `DroplessArena` asserts `!needs_drop` ([rustc_arena](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_arena/lib.rs.html)) |
| One type per arena | Walk the slabs and destroy each `T` | rustc `TypedArena<T>`, LLVM `SpecificBumpPtrAllocator<T>` |
| Destructor list | Push a record (pointer, count, type-erased destroy function) when a non-trivial object is allocated; pop and run in reverse when the arena dies | Wellons's C++ sketch, October 2025 ([nullprogram](https://nullprogram.com/blog/2025/10/16/)); protobuf's `Reset()` "runs registered destructors" ([protobuf.dev](https://protobuf.dev/reference/cpp/arenas)) |
| Opt-in box | Wrap the value in an arena box that runs `Drop` when the box goes away | `bumpalo::boxed::Box` ([bumpalo](https://docs.rs/crate/bumpalo/3.20.2/source/README.md)) |

Ownership gets harder when objects move between arenas. In C++ protobuf, moving a message is cheap only on the heap; "if the source message is on arena, it performs a *deep copy*", and `Swap()` copies across different arenas unless you call `UnsafeArenaSwap()` ([protobuf.dev](https://protobuf.dev/reference/cpp/arenas)). upb, the C core behind newer protobuf runtimes, instead lets two arenas `fuse`, which keeps the memory of both alive "until both `self` and `other` have been dropped" ([protobuf Rust upb](https://docs.rs/crate/protobuf/4.35.0-rc.2/source/src/upb/arena.rs)): cross-arena pointers become legal by merging lifetimes.

### Bump Allocation Inside a Garbage Collector

Almost every allocation in a modern JVM is an arena allocation into a **thread-local allocation buffer (TLAB)**; objects too large for a TLAB take the slow path. Each thread takes a block of the heap and bumps through it; only when the block runs out does it call into the VM. The JIT inlines the fast path: load the TLAB cursor, add the object size, compare with the TLAB end, store the new cursor, write the header and zero the fields ([Shipilev, JVM Anatomy Quark #4](https://shipilev.net/jvm/anatomy-quarks/4-tlab-allocation)).

| Configuration (Epsilon GC, 50M objects) | Time | Allocation rate |
|---|---|---|
| TLAB 256 KB, 1 thread | 223.1 ms/op | 2635.9 MB/s |
| `-XX:-UseTLAB`, 1 thread | 2785.0 ms/op | 580.5 MB/s |
| TLAB 4 MB default, 2 threads | 407.7 ms | 4190.7 MB/s |
| `-XX:-UseTLAB`, 2 threads | 8490.6 ms | 422.96 MB/s |

Source: [Shipilev](https://shipilev.net/jvm/anatomy-quarks/4-tlab-allocation), single-run anecdotal numbers by the author's own description. The difference from an arena is what happens at reset: the collector traces live objects out (copying, compacting, or Immix's line marking) so the buffer can be reused, instead of assuming everything died. "Pointer bump requires a contiguous chunk of memory", which is why bump allocation and compaction go together ([Shipilev](https://shipilev.net/jvm/anatomy-quarks/4-tlab-allocation); [[Garbage Collection]]). [[Escape Analysis]] attacks the remaining per-object cost by not heap-allocating at all.

### Implementations Side by Side

| | LLVM `BumpPtrAllocator` | rustc arenas | V8 `Zone` | `bumpalo` | Zig `ArenaAllocator` | C++ `monotonic_buffer_resource` | Java `Arena` |
|---|---|---|---|---|---|---|---|
| Direction | up | `DroplessArena` down | not stated | down | not stated | not specified | n/a |
| Chunk policy | 4 KiB, doubling every 8 slabs | 4 KiB doubling to 2 MiB | 8-32 KB segments (one revision) | chunks from the global allocator | buffers from a child allocator | geometric | per segment |
| Single free | no (ASan poison only) | no | no | no | only the newest | no | no |
| Destructors | `SpecificBumpPtrAllocator` | `TypedArena` | never | opt-in `Box` | none (no destructors in Zig) | none | n/a |
| Safety check | none | `'tcx` lifetime | none | Rust lifetimes on `&'bump T` | none | none | `IllegalStateException` after close; confined arenas pinned to one thread |
| Thread safety | no | no | no | no (`!Sync`) | yes since 0.16, lock-free | "not thread-safe" | confined or shared |

Sources: [Allocator.h](https://www.llvm.org/doxygen/Allocator_8h_source.html); [rustc_arena](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_arena/lib.rs.html); [zone.h](https://chromium.googlesource.com/v8/v8/+/4882bb6a8ae842a3c797caf1e9ec794de6fef291/src/zone/zone.h); [Fitzgerald](https://fitzgen.com/2019/11/01/always-bump-downwards.html); [Zig](https://ziglang.org/download/0.16.0/release-notes.html); [cppreference](https://dum-e.deib.polimi.it/docs/en/cpp/memory/monotonic_buffer_resource.html); [Java docs](https://docs.oracle.com/en/java/javase/25/core/memory-segments-and-arenas.html).

## ***Where It Is Now***
---
*As of November 2026 arenas are standard equipment in systems languages, an unresolved design question in Go, a deterministic-deallocation tool in Java, and the default way compiler front ends hold their data. The movement is toward safer and more composable arenas, not faster ones.*

| System | State, November 2026 | Source |
|---|---|---|
| **Zig** | 0.16.0 (released April 2026) made `heap.ArenaAllocator` "lock-free and thread-safe", with "comparable performance" single-threaded and a slight speedup over the old mutex wrapper; removed `ThreadSafeAllocator`, calling it "an anti-pattern" | [Release notes](https://ziglang.org/download/0.16.0/release-notes.html); [announcement](https://ziglang.org/news/0.16.0-released/) |
| **Rust** | `Allocator` trait still unstable a decade after RFC 1398; the 2026-2027 "Allocators 1.0" goal revives the working group, stabilizes the base trait first, then fallible collections; funding partial, "the biggest bottleneck remains review and testing time". Arena crates bridge the gap through `allocator-api2` (`bumpalo`) and scoped allocators (`bump-scope` 2.2.0, February 2026) | [Goal](https://goals.rust-lang.org/2026/allocators-1.0.html); [bumpalo](https://docs.rs/crate/bumpalo/3.20.2/source/README.md); [bump-scope](https://docs.rs/crate/bump-scope/2.2.0/source/CHANGELOG.md) |
| **Go** | Arena package "on hold indefinitely" since 17 January 2023; Ian Lance Taylor (September 2023): "exceptionally unlikely that we would ever add functionality for freeing memory". The `region.Do` design tracks region pointers written into outside memory with a write barrier ("fading") and estimates 1.1-4.5% barrier cost; "There is no prototype yet" | [#51317](https://github.com/golang/go/issues/51317); [design](https://go.googlesource.com/proposal/+/HEAD/design/70257-memory-regions.md); [#70257](https://github.com/golang/go/issues/70257) |
| **Java** | FFM API final since JDK 22; `Arena.ofConfined()` gives bounded, deterministic lifetimes for off-heap memory and makes use-after-close an exception rather than a crash | [Java 25 docs](https://docs.oracle.com/en/java/javase/25/core/memory-segments-and-arenas.html); [JEP 454](https://openjdk.org/jeps/454) |
| **Protobuf** | C++ arenas recommended per request; newer runtimes (including Rust protobuf 4.x) sit on upb arenas that can be fused | [protobuf.dev](https://protobuf.dev/reference/cpp/arenas); [upb arena.rs](https://docs.rs/crate/protobuf/4.35.0-rc.2/source/src/upb/arena.rs) |
| **Compilers** | LLVM, Clang, rustc and V8 still built on the designs above; Odin and Zig make passing an allocator (often an arena) an everyday language convention | [Allocator.h](https://www.llvm.org/doxygen/Allocator_8h_source.html); [rustc dev guide](https://rustc-dev-guide.rust-lang.org/memory.html); [Odin](https://pkg.odin-lang.org/core/mem/virtual/) |
| **Verona** | Each region picks a strategy, including arenas where "allocations in the region persist until the region itself is deallocated" | [Arvidsson et al.](https://arxiv.org/pdf/2309.02983) |

Two trends stand out. Systems languages are making arenas *composable*: thread-safe without locks (Zig), pluggable into standard collections (Rust's allocator goal, C++ PMR), scoped by convention (Odin's temp allocator, Wellons's by-value arenas). Garbage-collected languages are looking for arenas that do not leak into APIs: Go rejected an arena parameter on every function and is weighing a dynamic scope instead, and Java confined arenas to off-heap memory, where the collector was never in charge anyway.

## ***Trade-offs & Open Problems***
---
*Arenas trade memory, flexibility and (without types) safety for speed and simplicity. The open problems are about keeping the speed while giving some of the rest back.*

- **Retention.** One long-lived object keeps its arena's memory alive. Berger et al. measured region peak footprints from 6% (`175.vpr`) to 63% (`lcc`) above prompt freeing, averaging 23%, and excess retention "up to 230%" ([OOPSLA 2002](https://people.cs.umass.edu/%7Eemery/pubs/berger-oopsla2002.pdf)). Reaps, typed sub-arenas and resetting per request are the usual mitigations.
- **Lifetime bugs.** An unchecked arena makes use-after-free cheap to write and invisible to tools that watch `free`. LLVM's ASan poisoning on `Deallocate` and Go's unmapping of freed arenas ("stale pointers fault") recover some checking ([Allocator.h](https://www.llvm.org/doxygen/Allocator_8h_source.html); [#51317](https://github.com/golang/go/issues/51317)); Rust's `'tcx` and Java's closed-arena exceptions make it a compile-time or clean run-time error.
- **API pollution.** Using arenas well means threading an arena parameter through every function that allocates, which is exactly why Go's proposal stalled ([memory regions design](https://go.googlesource.com/proposal/+/HEAD/design/70257-memory-regions.md)). Implicit context allocators (Odin) and dynamic scopes (`region.Do`) are two answers; neither is proven at scale in a GC'd language.
- **Arenas versus escape analysis.** In Go, choosing an arena "forces that allocation to come from an arena", which blocks stack allocation the compiler would otherwise have done ([design doc](https://go.googlesource.com/proposal/+/HEAD/design/70257-memory-regions.md)). An arena can make a well-optimized program slower.
- **Cross-arena references.** Protobuf deep-copies, upb fuses, Rust forbids by lifetime. No approach is both cheap and flexible.
- **Concurrency.** Most arenas are single-threaded; Zig showed a lock-free arena can match a single-threaded one, but the contention cost of one shared cursor under heavy parallel allocation is a workload question, not a solved one.
- **Destructors in languages that expect them.** C++ and Rust arenas either ban non-trivial destructors, restrict arenas to one type, or keep a destructor list that adds a little back to every such allocation.
- **Index arenas trade one bug for another.** Indices remove dangling pointers from the type system's concerns but not stale-handle bugs; generational indices catch some of them at a check per access.

## ***Resources***
---
*Start with Wellons for a working mental model, Fitzgerald and the coredumped reply for the fast path, the rustc dev guide and LLVM's `Allocator.h` for how compilers use arenas, and Berger et al. for the honest numbers on space.*

- [Fast Allocation and Deallocation of Memory Based on Object Lifetimes](https://www.cs.princeton.edu/research/techreps/719): Hanson, Princeton TR-191-88, 1988. The arena allocator, with ANSI C code.
- [Reconsidering Custom Memory Allocation](https://people.cs.umass.edu/%7Eemery/pubs/berger-oopsla2002.pdf): Berger, Zorn, McKinley, OOPSLA 2002. Regions versus general-purpose allocators; reaps; space costs.
- [Obstacks](https://gcc.gnu.org/onlinedocs/libiberty/Obstacks.html): GNU libiberty manual.
- [APR memory pools](https://apr.apache.org/docs/apr/group__apr__pools.html): Apache Portable Runtime reference.
- [llvm/Support/Allocator.h](https://www.llvm.org/doxygen/Allocator_8h_source.html) and [BumpPtrAllocatorImpl](https://llvm.org/doxygen/classllvm_1_1BumpPtrAllocatorImpl.html): LLVM's bump allocator source and docs.
- [Memory management in rustc](https://rustc-dev-guide.rust-lang.org/memory.html): rustc dev guide on arenas, interning and `'tcx`; [rustc_arena source](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_arena/lib.rs.html).
- [V8 zone.h](https://chromium.googlesource.com/v8/v8/+/4882bb6a8ae842a3c797caf1e9ec794de6fef291/src/zone/zone.h): V8's compiler arena; [Optimizing V8 memory consumption](https://v8.dev/blog/optimizing-v8-memory), V8 blog, October 2016, on zone lifetimes.
- [always bump downwards](https://fitzgen.com/2019/11/01/always-bump-downwards.html): Nick Fitzgerald, 2019; and the reply [Bump Allocation: Up or Down?](https://coredumped.dev/2024/03/25/bump-allocation-up-or-down/), coredumped.dev, 2024.
- [bumpalo](https://docs.rs/crate/bumpalo/3.20.2/source/README.md) and [bump-scope](https://docs.rs/crate/bump-scope/2.2.0/source/CHANGELOG.md): Rust bump allocators.
- [JVM Anatomy Quark #4: TLAB allocation](https://shipilev.net/jvm/anatomy-quarks/4-tlab-allocation): Aleksey Shipilëv. Bump allocation inside a GC, with numbers.
- [Flattening ASTs](https://cs.cornell.edu/%7Easampson/blog/flattening.html): Adrian Sampson, 2023. Index arenas for compilers and interpreters.
- [cranelift-entity](https://docs.rs/crate/cranelift-entity/0.134.3/source/README.md): Cranelift's index-arena maps.
- [C++ Arena Allocation Guide](https://protobuf.dev/reference/cpp/arenas): protobuf; and [upb's Rust Arena](https://docs.rs/crate/protobuf/4.35.0-rc.2/source/src/upb/arena.rs) for fusing.
- [Arena allocator tips and tricks](https://nullprogram.com/blog/2023/09/27/) and [Speculations on arenas and non-trivial destructors](https://nullprogram.com/blog/2025/10/16/): Chris Wellons.
- [std::pmr::monotonic_buffer_resource](https://dum-e.deib.polimi.it/docs/en/cpp/memory/monotonic_buffer_resource.html): cppreference mirror.
- [Zig ArenaAllocator](https://www.mintlify.com/ziglang/zig/api/arena) and [Zig 0.16.0 release notes](https://ziglang.org/download/0.16.0/release-notes.html).
- [Odin core:mem/virtual](https://pkg.odin-lang.org/core/mem/virtual/): reserve-and-commit arenas and temp marks.
- [Memory Segments and Arenas](https://docs.oracle.com/en/java/javase/25/core/memory-segments-and-arenas.html): Java 25 core libraries guide; [JEP 454](https://openjdk.org/jeps/454).
- [Go proposal: arena](https://github.com/golang/go/issues/51317), [memory regions design](https://go.googlesource.com/proposal/+/HEAD/design/70257-memory-regions.md) and [discussion #70257](https://github.com/golang/go/issues/70257).
- [Allocators 1.0](https://goals.rust-lang.org/2026/allocators-1.0.html): Rust project goal, 2026-2027.
- [Reference Capabilities for Flexible Memory Management](https://arxiv.org/pdf/2309.02983): Arvidsson et al., OOPSLA 2023. Verona's per-region strategies.

## ***Related Notes***
---
*Arenas are the unchecked, engineering-first sibling of regions, the allocation fast path of every copying collector, and the memory model under most compiler IRs in this vault.*

- [[Region-Based Memory Management]] — Arenas with a safety proof: Tofte-Talpin, Cyclone, Rust lifetimes, OxCaml `local`.
- [[Garbage Collection]] — Bump allocation plus tracing; Immix bump-allocates into free lines.
- [[Escape Analysis]] — Avoids the heap entirely, and competes with arenas for the same allocations in Go.
- [[Reference Counting and Reuse]] — The opposite trade: free each object the moment it dies.
- [[Sea of Nodes]] — Graph IRs allocated in arenas, where undoing a speculative node is a cursor move.
- [[LLVM]] — `BumpPtrAllocator` under Clang's AST and much of LLVM's data.
- [[JIT Compilation]] — Per-compile-job zones in V8 and HotSpot.
- [[Sanitizers]] — ASan poisoning keeps arena use-after-free detectable.
- [[Flow-Sensitive Borrow Checking]] — The checker that makes rustc's `'tcx` arena references safe.
- [[Capture Checking and Capabilities]] — Scoping a capability to an arena so nothing escapes it.
- [[Intermediate Representations]] — Where pointer-based and index-based IR designs differ.
- [[Memory Allocators]] — The OS and `malloc` side: buddy, slab, glibc, jemalloc, tcmalloc, mimalloc.
- [[Data Layout Optimization]] — Automatic pool allocation and allocator hints that place related objects together.
- [[Hardened Allocators and Type Isolation]] — Allocators that group objects by type for security rather than by lifetime for speed.
