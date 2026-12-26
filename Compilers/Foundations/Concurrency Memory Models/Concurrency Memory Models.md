---
tags:
  - compilers
  - memory-model
  - concurrency
  - atomics
  - c
  - cpp
  - rust
  - llvm
  - weak-memory
status: complete
sources:
  - https://www.scs.stanford.edu/~zyedidia/docs/papers/boehm_threadlib.pdf
  - https://courses.cs.duke.edu/spring15/cps210/readings/javamm-popl05.pdf
  - https://www.cl.cam.ac.uk/~mom22/cacm10.pdf
  - https://user.it.uu.se/~tjawe125/publications/batty11mathematizing.html
  - https://www.cl.cam.ac.uk/~pes20/cpp/cpp0xmappings.html
  - https://zenodo.org/record/32522/files/article.pdf
  - https://plv.mpi-sws.org/c11comp/
  - https://plv.mpi-sws.org/scfix
  - https://sf.snu.ac.kr/publications/jeehoon-popl2017.pdf
  - https://www.cl.cam.ac.uk/~pes20/armv8-mca
  - https://open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0668r5.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240122/1284454.html
  - https://www.llvm.org/docs/Atomics.html
  - https://docs.riscv.org/reference/isa/v20260120/unpriv/mm-eplan.html
  - https://www.open-std.org/JTC1/SC22/wg21/docs/papers/2015/n4455.html
  - https://www.open-std.org/JTC1/sc22/wg21/docs/papers/2016/p0062r1.html
  - https://peizhaoo.github.io/drafts/oopsla18_oota_extended.pdf
  - https://ar5iv.labs.arxiv.org/html/2401.09474
  - https://github.com/herd/herdtools7
  - https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3475r2.pdf
  - https://people.kernel.org/paulmck/the-immanent-deprecation-of-memory_order_consume
  - https://en.wikipedia.org/wiki/C%2B%2B26
  - https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3692r4.pdf
  - https://people.kernel.org/paulmck/c-pointer-zap-and-oota-progress
  - https://clang.llvm.org/c_status.html
  - https://doc.rust-lang.org/std/sync/atomic/enum.Ordering.html
  - https://doc.rust-lang.org/nightly/nightly-rustc/miri/concurrency/weak_memory/index.html
  - https://rust.googlesource.com/miri/+/HEAD/doc/genmc.md
  - https://arxiv.org/abs/2502.06293v1
  - https://lwn.net/SubscriberLink/1053142/8ec93e58d5d3cc06/
  - https://lwn.net/Articles/1053625/
created: 2026-11-28
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Sequential Consistency and Data-Race Freedom|Sequential Consistency and Data-Race Freedom]]
    - [[#What Hardware Actually Does|What Hardware Actually Does]]
    - [[#Litmus Tests|Litmus Tests]]
    - [[#The C11 and C++11 Model|The C11 and C++11 Model]]
    - [[#Out-of-Thin-Air Values|Out-of-Thin-Air Values]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#One Program, Four Machines|One Program, Four Machines]]
    - [[#The Mapping Tables|The Mapping Tables]]
    - [[#What the Optimizer May and May Not Do|What the Optimizer May and May Not Do]]
    - [[#Atomics Versus Plain Accesses in LLVM|Atomics Versus Plain Accesses in LLVM]]
    - [[#Consume and Dependency Ordering|Consume and Dependency Ordering]]
    - [[#Testing Compilers Against the Model|Testing Compilers Against the Model]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A concurrency memory model is the contract that says which values a load in one thread may see from stores in other threads. It exists because both the compiler and the CPU reorder memory accesses, and without a contract no one can say which reorderings are bugs.*

- **The default contract is "data-race-free programs are sequentially consistent".** If every conflicting access is ordered by locks or atomics, the program behaves as if threads simply took turns; a data race on a plain variable is [[Undefined Behavior and Compiler Semantics|undefined behavior]] in C and C++. Java adopted this guarantee in 2005 ([Manson, Pugh and Adve](https://courses.cs.duke.edu/spring15/cps210/readings/javamm-popl05.pdf)), and C11/C++11 followed.
- **Atomics come with orderings.** `relaxed`, `acquire`, `release`, `acq_rel` and `seq_cst` let a programmer pay only for the ordering they need. A release store that is read by an acquire load creates a *synchronizes-with* edge, and *happens-before* is built from those edges plus program order.
- **The compiler's job is a mapping and a set of forbidden moves.** Each atomic operation maps to a fixed instruction sequence per architecture (plain `mov` on x86 for almost everything, `ldar`/`stlr` on AArch64, fences on RISC-V and Power; [Cambridge mappings](https://www.cl.cam.ac.uk/~pes20/cpp/cpp0xmappings.html), [RISC-V](https://docs.riscv.org/reference/isa/v20260120/unpriv/mm-eplan.html)). The optimizer may still reorder and delete accesses, but it may never invent a store that another thread could see ([LLVM Atomics guide](https://www.llvm.org/docs/Atomics.html)).
- **The formal model took a decade to get right.** Batty et al. formalized C++11 in 2011 and found flaws in the drafts ([POPL 2011](https://user.it.uu.se/~tjawe125/publications/batty11mathematizing.html)); in 2015 common optimizations were shown invalid under it ([Vafeiadis et al.](https://plv.mpi-sws.org/c11comp/)); in 2017 the `seq_cst` rules were shown unsound for Power ([RC11](https://plv.mpi-sws.org/scfix)), which C++20 repaired ([P0668](https://open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0668r5.html)).
- **Out-of-thin-air values are the last big hole.** The standard only says implementations "should" avoid values that justify themselves. In June 2026 C++29 adopted P3692, a note saying that a compiler which only does thread-at-a-time analysis on real hardware does not produce them ([McKenney](https://people.kernel.org/paulmck/c-pointer-zap-and-oota-progress)).
- **`memory_order_consume` is gone in practice.** Every known compiler promoted it to acquire, and C++26 deprecated it and made it mean acquire ([P3475R2](https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3475r2.pdf)). Rust's orderings are "the same as those of C++20" without consume ([Rust docs](https://doc.rust-lang.org/std/sync/atomic/enum.Ordering.html)).

## ***The Problem***
---
*Every classic optimization was designed for one thread. Run the same code with two threads and some of those optimizations add reads and writes that another thread can observe, so a correct program breaks without any source change.*

Hans Boehm's 2005 paper "Threads Cannot Be Implemented as a Library" is the clearest statement of the problem ([PLDI 2005](https://www.scs.stanford.edu/~zyedidia/docs/papers/boehm_threadlib.pdf)). Pthreads treated `lock` and `unlock` as opaque calls and let the compiler optimize everything else as if single-threaded. That left nobody defining what a data race is, so nobody could say when the compiler was allowed to create one. Boehm's three examples are still the standard list of what goes wrong:

| Transformation | Source | What the compiler did | Why it breaks |
|---|---|---|---|
| **Speculative store** | `if (x == 1) ++y;` | `++y; if (x != 1) --y;` | Writes `y` even when the source never does, racing with a thread that owns `y` |
| **Register promotion** | A global updated in a loop under a lock taken only `if (mt)` | Keeps the global in a register across the loop and writes it back | Adds reads and writes "while the lock is not held" |
| **Adjacent field rewrite** | Thread 1 writes `x.a`, thread 2 writes `x.b`, both bit-fields | Each write is a read-modify-write of the whole word | One thread's update to the other field "may be lost" |

None of these is wrong for one thread, and several production compilers really did the register promotion before backing it out (same paper). The fix Boehm argued for is the one every language now has: a **language-level memory model** that the compiler is required to respect, with races allowed only through specially marked operations.

The hardware adds a second layer. On x86, each core buffers its stores before they reach memory, so this program (the *store buffering* test) can end with both reads returning 0, an outcome no interleaving of the four instructions can produce ([x86-TSO, CACM 2010](https://www.cl.cam.ac.uk/~mom22/cacm10.pdf)):

```c
// x = y = 0 initially
// Thread 0          // Thread 1
x = 1;               y = 1;
r0 = y;              r1 = x;
// x86 allows r0 == 0 && r1 == 0
```

So a memory model has to answer two questions at once: which reorderings the compiler may make, and what the compiler must emit so the hardware does not make the rest.

## ***Foundations***
---
*Five ideas carry the topic: sequential consistency and the data-race-free guarantee, how real CPUs weaken it, litmus tests as the unit of specification, the C11/C++11 axiomatic model built on happens-before, and the out-of-thin-air problem that model has never fully solved.*

### Sequential Consistency and Data-Race Freedom

*Sequential consistency (SC) is the intuitive model: the result is some interleaving of the threads' operations, each thread's in program order. It is too expensive to give every access, so languages give it only to programs without data races.*

Under SC, any execution is a single global sequence of memory operations that respects each thread's program order. Programmers reason about SC easily; compilers and CPUs cannot implement it cheaply, because it forbids the store buffers, caches and reorderings that make machines fast (the store buffering result above is not SC).

The way out is the **DRF-SC guarantee**: a *data race* is two accesses to the same location from different threads, at least one a write, not ordered by synchronization. If no SC execution of a program has a data race, every execution of it is SC. Java's 2005 model is built on exactly this: it "guarantees sequential consistency to data-race-free programs" ([Manson, Pugh and Adve](https://courses.cs.duke.edu/spring15/cps210/readings/javamm-popl05.pdf)). The languages differ on what racy programs get:

| Language | Racy plain accesses | Why |
|---|---|---|
| **Java** | Defined but weak results, with a "causality" rule against self-justifying values | Java must keep untrusted code type-safe, so "program semantics must be completely defined" (same paper) |
| **C and C++** | Undefined behavior | Lets the compiler assume no other thread is watching a plain variable |
| **Rust** | Undefined behavior, but safe Rust cannot express a data race | Follows the C++20 model for atomics ([Rust docs](https://doc.rust-lang.org/std/sync/atomic/enum.Ordering.html)) |

### What Hardware Actually Does

*CPUs differ in how far they relax SC. x86 relaxes only one ordering; Arm, Power and RISC-V relax almost all of them and give programmers barrier instructions to put order back.*

- **x86 (TSO).** The x86-TSO model gives each hardware thread a FIFO store buffer; a load checks its own buffer first, then memory. Buffered stores drain later, one at a time. `MFENCE` waits for the buffer to drain, and `LOCK`-prefixed instructions act as full synchronization points ([x86-TSO](https://www.cl.cam.ac.uk/~mom22/cacm10.pdf)). The only reordering visible to software is a store followed by a load to a different address.
- **Arm and Power.** Loads and stores to different addresses may be reordered in all four combinations unless a dependency or barrier orders them, which is why the mappings below need `dmb`, `lwsync`, `ldar` or `stlr` ([Cambridge mappings](https://www.cl.cam.ac.uk/~pes20/cpp/cpp0xmappings.html)). Arm's original ARMv8 model was also *non-multicopy-atomic*: "writes could become visible to some other threads before becoming visible to all". Arm dropped that, since it "has not been exploited in production implementations", and now specifies a multicopy-atomic model with a formal axiomatic definition ([Pulte et al., POPL 2018](https://www.cl.cam.ac.uk/~pes20/armv8-mca)).
- **RISC-V (RVWMO).** Weak by default, with `fence` instructions that name which earlier and later access kinds they order (`fence rw,w`, `fence r,rw`) and `.aq`/`.rl` bits on atomic instructions ([RISC-V spec](https://docs.riscv.org/reference/isa/v20260120/unpriv/mm-eplan.html)).

The manuals used to be the problem. Before x86-TSO, Intel and AMD described their ordering in informal prose, and the x86-TSO authors found that "some are simply wrong, prohibiting behaviour that actual processors do exhibit" ([CACM 2010](https://www.cl.cam.ac.uk/~mom22/cacm10.pdf)).

### Litmus Tests

*A litmus test is a tiny multi-threaded program plus a question: is this final state allowed? Memory models are specified, tested and argued about almost entirely in litmus tests.*

| Test | Shape | Asks | x86 | Arm / Power / RISC-V, plain accesses |
|---|---|---|---|---|
| **SB** (store buffering) | each thread stores one variable then loads the other | can both loads see 0? | Allowed | Allowed |
| **MP** (message passing) | T0: `data = 1; flag = 1`. T1: reads `flag` then `data` | can T1 see `flag == 1` but `data == 0`? | Forbidden | Allowed without barriers |
| **LB** (load buffering) | each thread loads one variable then stores the other | can both loads see the other thread's later store? | Forbidden | Allowed on Arm and Power |
| **LB+deps** | LB where each store's value depends on its load | can a value appear from nowhere? | Forbidden | Forbidden by real hardware; the language model's problem (below) |

The tool suite **herdtools7** is how these are run: `herd7` simulates a model written in the `.cat` language, `litmus7` runs the same test on real silicon, and `diy7` generates tests from short specifications ([herdtools7](https://github.com/herd/herdtools7)).

### The C11 and C++11 Model

*C11 and C++11 define memory semantics axiomatically: a candidate execution is a set of events with relations between them, and it is allowed if it satisfies a list of consistency axioms. Happens-before is the central relation, and a data race is defined in terms of it.*

A program's memory events are linked by a few relations:

- **sb** (sequenced-before): program order within one thread.
- **rf** (reads-from): which store each load takes its value from.
- **mo** (modification order): a total order of all stores to one atomic location, which every thread agrees on.
- **sw** (synchronizes-with): a `release` store (or a later store in its *release sequence*) read by an `acquire` load.

Happens-before, ignoring consume (which C++26 removed, below), is the transitive closure of program order and synchronization:

$$
\mathit{hb} \;=\; (\mathit{sb} \,\cup\, \mathit{sw})^{+}
$$

In plain English: event A happens before B if you can walk from A to B by steps that are either "earlier in the same thread" or "a release that an acquire read".

A **data race** is a pair of accesses to the same location, from different threads, at least one a write and at least one non-atomic, that are not ordered by $\mathit{hb}$ in either direction. A program with a race in any consistent execution has undefined behavior. Atomic accesses never race with each other; `relaxed` atomics just give no ordering beyond the single location's $\mathit{mo}$.

The orderings sit in a ladder of cost and guarantee:

| C/C++ order | LLVM IR | Guarantee | Typical use |
|---|---|---|---|
| (plain access) | NotAtomic | none; a racy load "returns undef" in LLVM | data protected by a lock |
| — | Unordered | no tearing, no synchronization; "intended to match the Java memory model for shared variables" | JVM and other safe-language front ends |
| `relaxed` | Monotonic | one total order per address, no cross-location ordering | counters, statistics |
| `acquire` / `release` | Acquire / Release | release-to-acquire publishes everything before the release | locks, message passing |
| `acq_rel` | AcquireRelease | both, for read-modify-writes and fences | compare-and-swap in a lock-free structure |
| `seq_cst` | SequentiallyConsistent | acquire/release plus "a total ordering exists between all SequentiallyConsistent operations" | the default; flags where SB must be forbidden |

(LLVM column and quotes from the [LLVM Atomics guide](https://www.llvm.org/docs/Atomics.html).)

The 2011 formalization by Batty, Owens, Sarkar, Sewell and Weber turned the committee's prose into mathematics, fixed problems in the draft, proved the proposed x86 mapping correct against x86-TSO, and shipped the **Cppmem** tool for running litmus tests against the model ([POPL 2011](https://user.it.uu.se/~tjawe125/publications/batty11mathematizing.html)).

### Out-of-Thin-Air Values

*Relaxed atomics are allowed to be reordered, and a careless axiomatic model then allows a value to justify its own existence. Everyone agrees this must be forbidden; nobody has found a precise rule that forbids it without also forbidding real optimizations.*

```c
// x = y = 0 initially, all accesses relaxed atomics
// Thread 0           // Thread 1
r1 = x;               r2 = y;
y = r1;               x = r2;
// Can r1 == r2 == 42?
```

Each store writes what its own thread just loaded, and 42 appears nowhere in the program. Yet in the C++11 axioms, an execution where each load reads the other thread's store of 42 satisfies every rule: $\mathit{rf}$ and $\mathit{sb}$ form a cycle, but nothing forbids the cycle. P3692 states it plainly: "all of x, y, r1, and r2 might have final values of 42" under the formal model ([P3692R4](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3692r4.pdf)).

There are two obvious rules and both have costs:

- **Forbid the cycle outright.** Require

  $$\mathrm{acyclic}(\mathit{sb} \cup \mathit{rf})$$

  which in words says that no load may read from a store that is, through some chain, after it in program order. RC11 and model checkers like GenMC take this route ([RC11](https://plv.mpi-sws.org/scfix), [Miri-GenMC](https://rust.googlesource.com/miri/+/HEAD/doc/genmc.md)). It also forbids plain LB, which Arm and Power hardware can show, so a compiler must emit something (a fake dependency, branch or barrier) after relaxed loads. Ou and Demsky measured that cost on ARMv8 at "no overhead on average and a maximum overhead of 6.3% on 43 concurrent data structures" ([OOPSLA 2018](https://peizhaoo.github.io/drafts/oopsla18_oota_extended.pdf)).
- **Forbid only cycles through real dependencies.** Allow plain LB but ban it when each store's value *depends* on the load. The trouble is that "depends" is not syntactic: a compiler that proves `r1` is always 0 can delete the dependency. Java tried to define this with its causality rules ([JMM](https://courses.cs.duke.edu/spring15/cps210/readings/javamm-popl05.pdf)), and the 2017 *promising semantics* tried with an operational model where threads may "promise" future writes they can always fulfil ([Kang et al., POPL 2017](https://sf.snu.ac.kr/publications/jeehoon-popl2017.pdf)).

## ***How We Got Here***
---
*The history runs in two strands that keep meeting: hardware vendors writing down what their chips do, and language designers trying to give programmers something portable on top. The Cambridge, MPI-SWS and Kent groups did much of the formal work, and the standards committee adopted their fixes.*

```mermaid
timeline
    title Concurrency memory models, compiler view
    2005 : Java memory model (JSR-133) with DRF-SC and causality
         : Boehm, threads cannot be a library
    2010 : x86-TSO, a precise model of x86
    2011 : C11 and C++11 atomics
         : Batty et al. formalize the C++11 model, Cppmem
    2013 : cmmtest finds gcc introducing stores
    2015 : Common optimizations shown invalid under C11
    2017 : RC11 repairs seq_cst, Power mapping was unsound
         : Promising semantics for relaxed atomics
    2018 : ARMv8 becomes multicopy-atomic
         : P0668 revises seq_cst for C++20
    2024 : LLVM LangRef aligned with the C++20 model
         : Telechat model-based testing finds an LLVM AArch64 bug
    2025 : P3475 deprecates memory_order consume for C++26
    2026 : C++29 adopts P3692, the out-of-thin-air recipe
```

- **2005, Java and Boehm.** Java's revised model gave DRF-SC plus causality rules for racy code ([POPL 2005](https://courses.cs.duke.edu/spring15/cps210/readings/javamm-popl05.pdf)); Boehm showed C and C++ needed the same ([PLDI 2005](https://www.scs.stanford.edu/~zyedidia/docs/papers/boehm_threadlib.pdf)).
- **2010 to 2011, formal hardware and language models.** x86-TSO replaced vendor prose with an abstract machine formalized in HOL4 ([CACM 2010](https://www.cl.cam.ac.uk/~mom22/cacm10.pdf)). Batty et al. formalized C++11 and proved the x86 mapping ([POPL 2011](https://user.it.uu.se/~tjawe125/publications/batty11mathematizing.html)), and the mapping tables for Power, Arm and Itanium were collected at Cambridge ([mappings](https://www.cl.cam.ac.uk/~pes20/cpp/cpp0xmappings.html)).
- **2013 to 2015, compilers meet the model.** Morisset, Pawan and Zappa Nardelli wrote down which eliminations and reorderings are sound and built `cmmtest`; it found gcc bugs that were "in all cases ... wrongly introduced writes, speculated by the LIM or IFCVT", silent wrong-code bugs that were fixed ([PLDI 2013](https://zenodo.org/record/32522/files/article.pdf)). Vafeiadis et al. then showed the model was too strict in another direction: it "does not permit many of common source-to-source program transformations", such as roach-motel reordering, so it could not serve as an IR semantics ([POPL 2015](https://plv.mpi-sws.org/c11comp/)).
- **2017 to 2020, repairs.** Lahav et al. found that "both suggested compilation schemes to the Power architecture are unsound" for `seq_cst`, and proposed RC11 ([PLDI 2017](https://plv.mpi-sws.org/scfix)). P0668 fixed the standard instead of the hardware mapping, introducing "strongly happens before" so that existing cheap mappings stay correct ([P0668R5](https://open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0668r5.html)).
- **2024 to 2026, cleanup.** LLVM's LangRef was updated in January 2024 to say the `seq_cst` total order "is *not* guaranteed to be fully consistent with the *happens-before* partial order" when mixed with weaker accesses, matching C++20 ([llvm-commits](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240122/1284454.html)). Consume was deprecated for C++26, and C++29 took the out-of-thin-air note (see [[#Where It Is Now|Where It Is Now]]).

## ***How It Works***
---
*From the compiler's side the model is three things: a lowering of each atomic operation to instructions, a list of transformations that are legal around atomics and plain accesses, and tools that check both. The examples here are real compiler output.*

### One Program, Four Machines

*The same release/acquire handoff compiles to no barriers at all on x86, to special load and store instructions on AArch64, and to explicit fences on RISC-V and Power. The source and the IR say exactly the same thing on all four.*

```c
#include <stdatomic.h>
int data;
atomic_int ready;

void producer(void) {
    data = 42;
    atomic_store_explicit(&ready, 1, memory_order_release);
}
int consumer(void) {
    while (!atomic_load_explicit(&ready, memory_order_acquire)) { }
    return data;            // guaranteed to be 42: the acquire read the release
}
```

The LLVM IR (Clang 18.1, `-O2`, compiled in this run) keeps the ordering on the instruction and leaves `data` as a plain access:

```llvm
define void @producer() {
  store i32 42, ptr @data, align 4
  store atomic i32 1, ptr @ready release, align 4
  ret void
}
; in @consumer
  %2 = load atomic i32, ptr @ready acquire, align 4
  ...
  %5 = load i32, ptr @data, align 4
```

The backends then lower that one IR to four different things (Clang 18.1 `-O2`, address setup trimmed):

| | `producer` | `consumer` loop |
|---|---|---|
| **x86-64** | `movl $42, data` ; `movl $1, ready` | `movl ready, %eax` ; `testl` ; `je` |
| **AArch64** | `str w9, [data]` ; `stlr w10, [ready]` | `ldar w9, [ready]` ; `cbz` |
| **RISC-V 64** | `sw` data ; `fence rw, w` ; `sw` ready | `lw` ready ; `fence r, rw` ; `beqz` |
| **Power64 LE** | `stw` data ; `lwsync` ; `stw` ready | `lwz` ready ; `cmpd` ; `bne- .+4` ; `isync` ; `beq` |

Read across the rows:

- **x86 needs nothing**, because TSO already keeps store-store and load-load order. The release and acquire only stop the *compiler* from reordering.
- **AArch64** has dedicated store-release (`stlr`) and load-acquire (`ldar`) instructions.
- **RISC-V** spells out the ordering: `fence rw, w` means "all earlier reads and writes before any later write", exactly what release needs.
- **Power** uses the lightweight `lwsync` before the release store, and for acquire the "load; compare; branch; `isync`" idiom, which works because Power does not let later loads run ahead of an `isync` that follows a branch depending on the load.

For `seq_cst` the picture changes where it costs most. On x86, the `seq_cst` store becomes `xchgl %eax, ready` (a locked instruction that drains the store buffer) while the `seq_cst` load stays a plain `movl`. On Power, the store gets a full `sync` and the load gets `sync` before it as well. This is the store buffering test again: forbidding SB is what `seq_cst` buys, and it is the one thing x86 has to pay for.

### The Mapping Tables

*Each architecture has one agreed lowering for each atomic operation. The key word is agreed: code built by two compilers is linked together, so every compiler for a platform must pick the same scheme or mixed binaries break.*

| Operation | x86 | AArch64 | RISC-V | Power |
|---|---|---|---|---|
| load relaxed | `mov` | `ldr` | `lw` | `ld` |
| load acquire | `mov` | `ldar` | `lw; fence r,rw` | `ld; cmp; bc; isync` |
| load seq_cst | `mov` | `ldar` | `fence rw,rw; lw; fence r,rw` | `hwsync; ld; cmp; bc; isync` |
| store relaxed | `mov` | `str` | `sw` | `st` |
| store release | `mov` | `stlr` | `fence rw,w; sw` | `lwsync; st` |
| store seq_cst | `xchg` (or `mov; mfence`) | `stlr` | `fence rw,w; sw` | `hwsync; st` |
| fence acquire/release | nothing | `dmb ish ld` / `dmb ish` | `fence r,rw` / `fence rw,w` | `lwsync` |
| fence seq_cst | `mfence` | `dmb ish` | `fence rw,rw` | `hwsync` |

(x86, AArch64 and Power from the [Cambridge mappings](https://www.cl.cam.ac.uk/~pes20/cpp/cpp0xmappings.html); RISC-V from Table 16 of the [RVWMO explanatory material](https://docs.riscv.org/reference/isa/v20260120/unpriv/mm-eplan.html). Power's `hwsync` is the `sync` in the output above.)

The x86 table hides a real choice. A `seq_cst` store and a `seq_cst` load only need a fence between them, so it could go on the load instead (`mfence; mov`). The Cambridge page recommends putting it on the store only, because "mixing the two across compilers can produce incorrectly compiled programs". Arm had the same issue: the AArch32 `seq_cst` mapping "does not interwork with the ARMv7 mapping" (same page). Read-modify-writes that the hardware lacks are expanded in LLVM's `AtomicExpand` pass into load-linked/store-conditional loops, and sizes the target cannot do atomically become `__atomic_*` library calls that may use locks ([LLVM Atomics guide](https://www.llvm.org/docs/Atomics.html)).

### What the Optimizer May and May Not Do

*The rules come down to one asymmetry. Removing or merging accesses, and moving them into a synchronized region, is generally fine. Adding an access that another thread could observe, or moving one out of a synchronized region, is not.*

| Transformation | Legal? | Source |
|---|---|---|
| Speculative load of a plain variable | Yes: a racy load "returns undef" in LLVM, which is not UB by itself | [LLVM guide](https://www.llvm.org/docs/Atomics.html) |
| Adding a store on a path that did not store | **No**: the `x += 1` in a loop must not become "a temporary plus one final store" if the loop might not run | [LLVM guide](https://www.llvm.org/docs/Atomics.html) |
| Eliminating redundant loads and stores (read-after-read, overwritten write, ...) | Yes, unless a release-acquire pair in the same thread sits between them | [Morisset et al.](https://zenodo.org/record/32522/files/article.pdf) |
| Reordering two accesses to different locations | Yes if neither is a synchronization action | [Morisset et al.](https://zenodo.org/record/32522/files/article.pdf) |
| Moving a store from before an acquire to after it, or a load from after a release to before it ("roach motel": in but not out) | Yes | [LLVM guide](https://www.llvm.org/docs/Atomics.html) |
| Moving accesses out of an acquire/release region | No | same |
| Dead-store elimination across atomics, even `seq_cst` | Yes, as long as it does not cross a synchronization point | [N4455](https://www.open-std.org/JTC1/SC22/wg21/docs/papers/2015/n4455.html) |
| Fusing relaxed RMWs: two `fetch_add(1)` into one `fetch_add(2)` | Legal, but "compilers aren't known to do this yet" (2015) | [N4455](https://www.open-std.org/JTC1/SC22/wg21/docs/papers/2015/n4455.html) |
| Replacing an atomic with a plain access | No, passes must check `isSimple()` / `isUnordered()` | [LLVM guide](https://www.llvm.org/docs/Atomics.html) |
| Splitting, narrowing or rematerializing an atomic | No, even for Unordered | [LLVM guide](https://www.llvm.org/docs/Atomics.html) |

The speculative-store row is the one with history: it is Boehm's example, it is what `cmmtest` caught gcc doing in loop-invariant motion and if-conversion ([PLDI 2013](https://zenodo.org/record/32522/files/article.pdf)), and it is the rule [[Loop Optimizations|loop-invariant code motion]] and if-conversion must obey: a store may only be hoisted or sunk to a point where the original program was already certain to store ([LLVM guide](https://www.llvm.org/docs/Atomics.html)). Fusing relaxed atomics is legal but contentious: P0062 points out that a loop doing `progress++` a million times on an `atomic<int>` may legally be turned into one store of the total, after which the progress bar "always pauses at zero and then jumps to 100%" ([P0062R1](https://www.open-std.org/JTC1/sc22/wg21/docs/papers/2016/p0062r1.html)).

### Atomics Versus Plain Accesses in LLVM

*The difference is visible in a few lines of IR: a plain counter loop collapses to one add, while the relaxed atomic loop keeps every increment even though merging them would be legal.*

```c
int plain;
atomic_int progress;
void bump_plain(int n)  { for (int i = 0; i < n; i++) plain++; }
void bump_atomic(int n) { for (int i = 0; i < n; i++)
    atomic_fetch_add_explicit(&progress, 1, memory_order_relaxed); }
int sum_plain(void) { return plain + plain; }
int twice(void) {
    return atomic_load_explicit(&progress, memory_order_relaxed)
         + atomic_load_explicit(&progress, memory_order_relaxed); }
```

Clang 18.1 at `-O2` (this run, trimmed):

```llvm
define void @bump_plain(i32 %0) {        ; whole loop becomes one load, add n, store
  %4 = load i32, ptr @plain
  %5 = add i32 %4, %0
  store i32 %5, ptr @plain
}
define void @bump_atomic(i32 %0) {       ; unrolled by 8, but every RMW kept
  %18 = atomicrmw add ptr @progress, i32 1 monotonic
  %19 = atomicrmw add ptr @progress, i32 1 monotonic
  ; ... six more
}
define i32 @sum_plain() {                ; two loads merged into one
  %1 = load i32, ptr @plain
  %2 = shl nsw i32 %1, 1
}
define i32 @twice() {                    ; two relaxed loads both kept
  %1 = load atomic i32, ptr @progress monotonic
  %2 = load atomic i32, ptr @progress monotonic
}
```

Two lessons. First, a plain variable shared without synchronization is a bug even if "it works": the compiler legally made one store out of `n`, because a race would be UB. This is the register promotion of [[#The Problem|The Problem]], now legal because the language says racy programs have no meaning. Second, LLVM treats atomics conservatively in practice and does not use the freedom N4455 and P0062 describe, which is exactly the default P0062's author argued for.

### Consume and Dependency Ordering

*Arm and Power order a load before any later access whose address depends on it, for free. `memory_order_consume` was meant to expose that to C++, and it failed because compilers routinely delete dependencies.*

The idea was RCU-style publication: reader code loads a pointer and then dereferences it, and the address dependency alone orders the two on weak hardware, so no barrier is needed. On Power the mapping table lists consume as `ld`, "preserving dependencies until kill_dependency" ([Cambridge mappings](https://www.cl.cam.ac.uk/~pes20/cpp/cpp0xmappings.html)), much cheaper than acquire's `cmp; bc; isync`.

The trouble is that the standard's notion of dependency is semantic and the optimizer is free to break it: if it can prove the pointer equals some known value, it can replace the dereference with a direct access, and the dependency is gone. P3475 records the result: "All current compilers essentially map it to memory_order::acquire", and the feature "complicates the memory model appreciably" ([P3475R2](https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3475r2.pdf)). McKenney notes the loss falls on "PowerPC and some ARM implementations" and on the Linux kernel's hopes for language-level RCU ([blog](https://people.kernel.org/paulmck/the-immanent-deprecation-of-memory_order_consume)). The kernel keeps using its own memory model (LKMM) and `READ_ONCE`-based idioms that rely on GCC and Clang not breaking dependencies in practice; see [[Lock-Free Data Structures and Memory Ordering]] and [[Read-Copy-Update (RCU)]].

### Testing Compilers Against the Model

*A concurrency miscompilation hides in sequential-looking code and shows up only when another thread races with it on hardware weak enough to expose it. That is why the tools here work from the model rather than from random testing.*

- **Differential trace checking.** `cmmtest` compiles sequential C, records the memory trace, and checks that every difference from the reference trace is one of the sound eliminations or reorderings ([PLDI 2013](https://zenodo.org/record/32522/files/article.pdf)).
- **Model-based litmus testing.** Téléchat compiles litmus tests, simulates the compiled code with herd7 under the architecture model, and compares against the source model. It found an LLVM AArch64 bug where an acquire `atomic_exchange` became `SWP` and a later dead-register optimization changed its destination to the zero register `WZR`; architecturally that no longer counts as a read for acquire purposes, so ordering was lost (LLVM issue #68428). The paper's point: "this bug disappears under direct observation", and newer hardware relaxations can expose old compiler bugs ([Geeson 2024](https://ar5iv.labs.arxiv.org/html/2401.09474)). See [[Compiler Testing and Fuzzing]].
- **Program-level checking.** For user code, Miri emulates weak memory with per-location store buffers; it "will never generate weak memory behaviours forbidden by the C++11 model" but cannot produce all allowed ones ([Miri](https://doc.rust-lang.org/nightly/nightly-rustc/miri/concurrency/weak_memory/index.html)). Miri-GenMC instead explores every execution the model allows for bounded programs, using GenMC's optimal [[Partial Order Reduction|dynamic partial order reduction]], excluding load buffering ([Miri-GenMC](https://rust.googlesource.com/miri/+/HEAD/doc/genmc.md)). ThreadSanitizer checks happens-before at run time with vector clocks ([[Sanitizers]]).

## ***Where It Is Now***
---
*As of 28 November 2026: C++ has the cleanest model it has had, with consume gone and an official answer on out-of-thin-air; Rust tracks C++20; the formal side is still working on a precise out-of-thin-air rule.*

| Area | State, late 2026 |
|---|---|
| **C++26** | Deprecates `memory_order::consume` and `kill_dependency`, removes `[[carries_dependency]]`; consume "has the same meaning" as acquire ([P3475R2](https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3475r2.pdf)). WG21 shipped C++26 in March 2026 ([Wikipedia](https://en.wikipedia.org/wiki/C%2B%2B26)). |
| **C++29 working draft** | At Brno in June 2026, P3692R4 was voted in: a non-normative note that an implementation doing "only thread-at-a-time analysis" does not produce out-of-thin-air values for UB-free programs. Pointer-zap fixes (P2414R12, P3347R6, based on P2434) were voted in at the same meeting ([McKenney, 16 June 2026](https://people.kernel.org/paulmck/c-pointer-zap-and-oota-progress)); see [[Memory Models and Pointer Provenance]]. |
| **C2y** | Clang's C2y status page lists WG14 paper N3607, "Retire the concept of consume operations" ([Clang C status](https://clang.llvm.org/c_status.html)). |
| **Rust** | Orderings "the same as those of C++20", with no `Consume` variant ([Rust docs](https://doc.rust-lang.org/std/sync/atomic/enum.Ordering.html)). In the kernel, a December 2025 series adding Rust `READ_ONCE`/`WRITE_ONCE` was set aside in favor of relaxed operations on the kernel's `Atomic` type, which "makes the intent of the access explicit" ([LWN, January 2026](https://lwn.net/SubscriberLink/1053142/8ec93e58d5d3cc06/)). |
| **LLVM** | LangRef follows the C++20 `seq_cst` semantics since January 2024 ([llvm-commits](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240122/1284454.html)); the optimizer still does not fuse relaxed atomics (Clang 18 output above). |
| **Checking tools** | Miri-GenMC is documented as "not yet fully implemented" ([Miri-GenMC](https://rust.googlesource.com/miri/+/HEAD/doc/genmc.md)); RustMC, also built on GenMC, model-checks unmodified concurrent Rust including FFI into C and C++ ([arXiv 2502.06293](https://arxiv.org/abs/2502.06293v1)). |
| **Formal OOTA work** | P3692 points to Mark Batty's work on modular relaxed dependencies for the compiler-optimization side, which it leaves out of scope ([P3692R4](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3692r4.pdf)). |

The P3692 recipe is worth reading closely because it is how compilers are now told to think. Treat atomics as *quasi-volatile*: the compiler "is allowed to omit, merge, or reorder them but not invent them". Because "real-world CPUs cannot store something until they have determined its value", a thread-local compiler on real hardware cannot close an out-of-thin-air cycle, and the paper concludes that avoiding it "requires no changes to the standard or to user practices for portable code" ([P3692R4](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3692r4.pdf)). McKenney adds the limit: it does not help atemporal tools such as herd7 and Cppmem, which do not model time ([blog](https://people.kernel.org/paulmck/c-pointer-zap-and-oota-progress)).

## ***Trade-offs & Open Problems***
---
*The core trade is the same everywhere in this topic: a stronger model is easier to program and to verify, and a weaker one is cheaper on hardware and leaves the optimizer more room. Most open problems are places where that trade has not been settled.*

- **Out-of-thin-air has a practical answer, not a formal one.** P3692 works for compilers that analyse one thread at a time and target real hardware. It leaves open what counts as a "valid optimization" (decided case by case), whole-program or inter-thread optimizers, and verification tools that reason without time ([McKenney](https://people.kernel.org/paulmck/c-pointer-zap-and-oota-progress)). The strict alternative, forbidding all load buffering, costs little on average on ARMv8 but up to 6.3% in some data structures ([Ou and Demsky](https://peizhaoo.github.io/drafts/oopsla18_oota_extended.pdf)).
- **`seq_cst` is the default and the most confusing part.** It took a published unsoundness result and a standard revision to settle ([RC11](https://plv.mpi-sws.org/scfix), [P0668](https://open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0668r5.html)). Kernel developers discussing a redesign in January 2026 argued for dropping special `seq_cst` accesses in favor of operations bracketed by `seq_cst` fences, and noted that the claim "almost nobody will need anything but sequential consistent variables" has been shown wrong ([LWN comments](https://lwn.net/Articles/1053625/)).
- **Dependency ordering has no language home.** With consume gone, RCU readers on Power and some Arm cores pay for acquire or rely on compiler behavior the standard does not promise; P3475 itself names the Linux kernel, some Android code, and "Power and GPUs" as remaining users ([P3475R2](https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3475r2.pdf)).
- **Optimizing atomics: allowed but unwanted.** Fusing relaxed operations and moving atomic stores past loops are legal, but they can destroy responsiveness, as in the progress-bar example; programmers lack a standard way to say "don't" ([P0062R1](https://www.open-std.org/JTC1/sc22/wg21/docs/papers/2016/p0062r1.html)).
- **Compiler testing must follow hardware.** A compiler that was correct on yesterday's cores can be wrong on a more relaxed one, so test generators and models have to be updated as architectures relax ([Geeson 2024](https://ar5iv.labs.arxiv.org/html/2401.09474)).
- **Mixed-size and mixed-atomicity accesses.** Rust and kernels access the same bytes atomically and non-atomically, or at different widths. Miri treats racing mixed-size atomics as UB ([Miri](https://doc.rust-lang.org/nightly/nightly-rustc/miri/concurrency/weak_memory/index.html)), and the C++ model has no objects-of-different-sizes story.
- **GPUs and scopes.** GPU models add scoped atomics (block, device, system), another axis the CPU model above does not cover; see [[CUDA Memory Model and Atomics]] and [[GPU Memory Model Testing and Verification]].

## ***Resources***
---
*Start with Boehm 2005 for the motivation, the x86-TSO paper for hardware, then the Cambridge mapping page and LLVM's Atomics guide for the compiler's view. The rest is for depth.*

**Foundational papers**
- [Threads Cannot Be Implemented as a Library](https://www.scs.stanford.edu/~zyedidia/docs/papers/boehm_threadlib.pdf): Boehm, PLDI 2005. Why the compiler must know about threads.
- [The Java Memory Model](https://courses.cs.duke.edu/spring15/cps210/readings/javamm-popl05.pdf): Manson, Pugh and Adve, POPL 2005. DRF-SC and causality.
- [x86-TSO](https://www.cl.cam.ac.uk/~mom22/cacm10.pdf): Sewell, Sarkar, Owens, Zappa Nardelli and Myreen, CACM 2010.
- [Mathematizing C++ Concurrency](https://user.it.uu.se/~tjawe125/publications/batty11mathematizing.html): Batty, Owens, Sarkar, Sewell and Weber, POPL 2011.
- [Simplifying ARM Concurrency](https://www.cl.cam.ac.uk/~pes20/armv8-mca): Pulte et al., POPL 2018. ARMv8 becomes multicopy-atomic.

**Compilers and the model**
- [Compiler Testing via a Theory of Sound Optimisations in the C11/C++11 Memory Model](https://zenodo.org/record/32522/files/article.pdf): Morisset, Pawan and Zappa Nardelli, PLDI 2013.
- [Common Compiler Optimisations are Invalid in the C11 Memory Model](https://plv.mpi-sws.org/c11comp/): Vafeiadis et al., POPL 2015.
- [Repairing Sequential Consistency in C/C++11](https://plv.mpi-sws.org/scfix): Lahav et al., PLDI 2017 (RC11).
- [A Promising Semantics for Relaxed-Memory Concurrency](https://sf.snu.ac.kr/publications/jeehoon-popl2017.pdf): Kang, Hur, Lahav, Vafeiadis and Dreyer, POPL 2017.
- [Towards Understanding the Costs of Avoiding Out-of-Thin-Air Results](https://peizhaoo.github.io/drafts/oopsla18_oota_extended.pdf): Ou and Demsky, OOPSLA 2018.
- [Weak Memory Demands Model-based Compiler Testing](https://ar5iv.labs.arxiv.org/html/2401.09474): Geeson, 2024 (Téléchat).

**Reference material**
- [C/C++11 mappings to processors](https://www.cl.cam.ac.uk/~pes20/cpp/cpp0xmappings.html): Cambridge, the canonical lowering tables.
- [RVWMO explanatory material](https://docs.riscv.org/reference/isa/v20260120/unpriv/mm-eplan.html): RISC-V spec, includes the C/C++ mapping table.
- [LLVM Atomic Instructions and Concurrency Guide](https://www.llvm.org/docs/Atomics.html): orderings, legal optimizations, `AtomicExpand`.
- [herdtools7](https://github.com/herd/herdtools7): herd7, litmus7, diy7 and `.cat` models.

**Standards papers and status**
- [N4455 No Sane Compiler Would Optimize Atomics](https://www.open-std.org/JTC1/SC22/wg21/docs/papers/2015/n4455.html) and [P0062R1 When should compilers optimize atomics?](https://www.open-std.org/JTC1/sc22/wg21/docs/papers/2016/p0062r1.html).
- [P0668R5 Revising the C++ memory model](https://open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0668r5.html).
- [P3475R2 Defang and deprecate memory_order::consume](https://open-std.org/JTC1/SC22/WG21/docs/papers/2025/p3475r2.pdf).
- [P3692R4 How to Avoid OOTA Without Really Trying](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p3692r4.pdf).
- [C++ Lifetime-End Pointer-Zap and OOTA Progress](https://people.kernel.org/paulmck/c-pointer-zap-and-oota-progress): McKenney, June 2026.

**Practice**
- [Rust `Ordering` docs](https://doc.rust-lang.org/std/sync/atomic/enum.Ordering.html), [Miri weak memory](https://doc.rust-lang.org/nightly/nightly-rustc/miri/concurrency/weak_memory/index.html), [Miri-GenMC](https://rust.googlesource.com/miri/+/HEAD/doc/genmc.md).
- [READ_ONCE(), WRITE_ONCE(), but not for Rust](https://lwn.net/SubscriberLink/1053142/8ec93e58d5d3cc06/): LWN, January 2026.

## ***Related Notes***
---
*The neighbors: the other meaning of "memory model", the UB contract a data race falls under, the optimizations the model constrains, and the OS, GPU and distributed-systems notes that look at the same ideas from their side.*

- [[Simulation Proofs for Compiler Correctness]]: how compiler proofs cope with a target that chooses, one thread at a time.
- [[Memory Models and Pointer Provenance]]: the memory *object* model; pointer zap is where the two meet.
- [[Undefined Behavior and Compiler Semantics]]: data races are UB, and the forward-progress rule that lets compilers move stores past loops.
- [[Classic Optimizations]] and [[Loop Optimizations]]: redundancy elimination and code motion, the passes the model constrains.
- [[Instruction Selection]] and [[Instruction Scheduling]]: where the mapping tables and fence placement become instructions.
- [[LLVM]] and [[Intermediate Representations]]: atomic orderings as IR attributes.
- [[Sanitizers]]: ThreadSanitizer checks happens-before at run time.
- [[Partial Order Reduction]]: the DPOR algorithms (TruSt, optimal DPOR) that GenMC and Nidhugg use to explore executions under these models.
- [[Compiler Testing and Fuzzing]], [[Translation Validation]] and [[Verified Compilers]]: checking that compilers respect the model.
- [[Reference Counting and Reuse]]: atomic reference counts and their cost.
- [[Green Threads and Virtual Threads]] and [[JIT Compilation]]: runtimes that must emit correct barriers.
- [[GPU Kernel Compilers]]: atomics and ordering on accelerators.
- [[Lock-Free Data Structures and Memory Ordering]], [[Locks and Synchronization]] and [[Read-Copy-Update (RCU)]]: the programmer's and kernel's view, including LKMM.
- [[Rust in the Linux Kernel]]: Rust atomics mapped onto the kernel memory model.
- [[CUDA Memory Model and Atomics]] and [[GPU Memory Model Testing and Verification]]: scoped GPU models.
- [[Consistency Models]]: the same vocabulary (sequential consistency, linearizability) for distributed systems.
- [[Free-Threaded CPython]]: relaxed counters, atomic shared refcounts and optimistic lock-free reads in CPython without a GIL.
- [[Well-Structured Transition Systems]]: why state reachability for programs under TSO is decidable but at a hyper-Ackermannian cost, via FIFO store buffers seen as channels.
