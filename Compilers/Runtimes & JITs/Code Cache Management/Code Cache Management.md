---
tags:
  - compilers
  - runtimes
  - jit
  - code-cache
  - memory-management
  - hotspot
  - v8
  - javascriptcore
  - dotnet
  - art
  - luajit
  - webassembly
  - dynamic-binary-translation
status: complete
sources:
  - https://openjdk.org/jeps/197
  - https://openjdk.org/jeps/8328186
  - https://openjdk.org/jeps/8335368
  - https://mail.openjdk.org/pipermail/hotspot-dev/2022-August/062587.html
  - https://mail.openjdk.org/pipermail/jdk-changes/2025-October/034090.html
  - https://mail.openjdk.org/pipermail/hotspot-compiler-dev/2025-October/097337.html
  - https://github.com/openjdk/jdk/pull/27858
  - https://github.com/openjdk/jdk/pull/32458
  - https://bugs.openjdk.org/browse/JDK-8326205
  - https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/code/codeCache.cpp
  - https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/runtime/hotCodeCollector.cpp
  - https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/opto/c2_globals.hpp
  - https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/runtime/globals.hpp
  - https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/compiler/compilerDefinitions.cpp
  - https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/code/nmethod.cpp
  - https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/cpu/aarch64/macroAssembler_aarch64.hpp
  - https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/cpu/x86/c2_globals_x86.hpp
  - https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/utilities/globalDefinitions.hpp
  - https://raw.githubusercontent.com/v8/v8/main/src/wasm/wasm-code-manager.cc
  - https://developer.arm.com/community/arm-community-blogs/b/servers-and-cloud-computing-blog/posts/optimizing-code-cache-performance-for-large-code-footprint-in-java-applications
  - https://virtuslab.com/blog/software-development/jep-544-project-leyden-takes-the-next-step/
  - https://v8.dev/blog/short-builtin-calls
  - https://chromium.googlesource.com/v8/v8.git/+/refs/heads/main/src/heap/code-range.h
  - https://raw.githubusercontent.com/v8/v8/main/src/common/globals.h
  - https://raw.githubusercontent.com/v8/v8/main/src/flags/flag-definitions.h
  - https://raw.githubusercontent.com/v8/v8/main/src/wasm/jump-table-assembler.h
  - https://raw.githubusercontent.com/v8/v8/main/src/wasm/wasm-code-manager.h
  - https://raw.githubusercontent.com/WebKit/WebKit/main/Source/JavaScriptCore/jit/ExecutableAllocator.cpp
  - https://github.com/dotnet/coreclr/blob/1f4f005ff53b0d8321c5fb0223d4db8c01e6f212/Documentation/design-docs/jump-stubs.md
  - https://android.googlesource.com/platform/art/+/refs/heads/android16-release/runtime/jit/jit_code_cache.h
  - https://luajit.org/running.html
  - https://raw.githubusercontent.com/LuaJIT/LuaJIT/v2.1/src/lj_mcode.c
  - https://raw.githubusercontent.com/LuaJIT/LuaJIT/v2.1/src/lj_trace.c
  - https://www.cse.iitm.ac.in/~krishna/courses/2022/odd-cs6013/BalaDusterwaldBanerjiaPLDI2000.pdf
  - https://www.cecs.uci.edu/~papers/micro03/pdf/hazelwood-GenerationalCache.pdf
  - https://commit.csail.mit.edu/papers/2005/RIO-cacheconscap.pdf
created: 2026-11-28
updated: 2026-12-09
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Lives in a Code Cache|What Lives in a Code Cache]]
    - [[#Why the Cache Must Be Close Together|Why the Cache Must Be Close Together]]
    - [[#Why Freeing Code Is Harder Than Freeing Data|Why Freeing Code Is Harder Than Freeing Data]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Reserving the Range|Reserving the Range]]
    - [[#Allocating Inside It|Allocating Inside It]]
    - [[#Segmenting by Lifetime|Segmenting by Lifetime]]
    - [[#Deciding What to Throw Away|Deciding What to Throw Away]]
    - [[#When the Cache Fills|When the Cache Fills]]
    - [[#Reaching Across the Range|Reaching Across the Range]]
    - [[#Moving Hot Code Together|Moving Hot Code Together]]
    - [[#Writing Code Safely|Writing Code Safely]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A JIT has to put the machine code it makes somewhere. That somewhere, the code cache, is a memory allocator with unusual rules: the memory must be executable, close enough for short jumps, safe to free only when no thread is running it, and laid out so hot code stays together.*

- A **code cache** (HotSpot's *CodeCache*, V8's *code range*, JavaScriptCore's *executable pool*, ART's *JIT code cache*, LuaJIT's *mcode areas*) is one large reservation of virtual memory that a [[JIT Compilation|JIT]] carves into compiled methods, stubs and trampolines.
- It is reserved **up front and contiguous** so calls inside it fit in short PC-relative branches: about ±2 GB on x86-64, ±128 MB for a direct `bl` on AArch64. HotSpot's shared default limit is 2 GB; V8 reserves 128 to 512 MB; JavaScriptCore reserves 1 GB on x86-64.
- **Freeing code is the hard part.** A compiled method can only go once no thread is executing it, no frame will return into it and no call site still jumps to it. Modern runtimes tie this to the garbage collector ([[Garbage Collection]]) or to reference counts.
- **Policies split by lifetime.** HotSpot segments its cache into non-method, profiled and non-profiled heaps (JEP 197, JDK 9), and since the `jdk-27-ga` tag has an experimental fourth *hot* heap that a background thread fills by **relocating** the hottest C2 methods next to their callees.
- **When it fills**, runtimes either evict (HotSpot ages out cold methods, V8 flushes old bytecode, LuaJIT flushes every trace) or stop compiling. HotSpot's "CodeCache is full. Compiler has been disabled." is the classic production symptom.
- Writes into the cache go through **W^X** schemes (permission flips, double mapping, per-thread permissions), covered in depth in [[Inline Caches and Code Patching]].

## ***The Problem***
---
*Ahead-of-time compilers hand code to the linker and loader, which map it once and never change it. A JIT keeps generating, replacing and discarding code for the life of the process, so it needs its own allocator, and that allocator faces constraints no data allocator has.*

Think of a running JVM or browser tab. Over minutes it might compile tens of thousands of methods at several tiers ([[Tiering Policies and Warm-up]]), recompile some after [[Deoptimization and Speculation|deoptimization]], add per-loop [[On-Stack Replacement]] versions, and generate stubs for calls and [[Inline Caches and Code Patching|inline caches]]. Most of that code becomes garbage: a tier-3 method is replaced by its tier-4 version, a class is unloaded, a speculation fails. The runtime must answer four questions continuously:

| Question | Why it is hard |
|---|---|
| **Where does new code go?** | It must land in executable memory, near the code it calls, without a system call per method. |
| **When can old code go?** | A thread may be running it, a frame may return into it, a patched call site may still point at it. |
| **What if there is no room?** | Evicting live-but-cold code costs a recompile later; refusing to compile leaves the program in a slow tier forever. |
| **Is hot code close together?** | Code arrives in compile order and leaves holes, so the hottest paths end up scattered across pages, hurting the instruction cache, iTLB and branch predictors ([[Code Layout]]). |

Get it wrong and the symptoms are dramatic: a server that suddenly runs 10x slower because its compiler shut off, a crash with "out of memory within range" ([.NET jump stubs doc](https://github.com/dotnet/coreclr/blob/1f4f005ff53b0d8321c5fb0223d4db8c01e6f212/Documentation/design-docs/jump-stubs.md)), or a profiler that attributes samples to the wrong function because an address was reused ([[Sampling Profilers and Safepoint Bias]]).

## ***Foundations***
---
*Three facts drive every design: what kinds of things share the cache, why they must sit inside one bounded range, and why "is this code dead?" needs help from the whole runtime.*

### What Lives in a Code Cache

*Not just compiled methods: stubs, adapters, trampolines and metadata compete for the same space.*

| Kind | HotSpot name | Lifetime | Notes |
|---|---|---|---|
| Interpreter and runtime stubs | non-nmethods (buffers, adapters, runtime stubs) | Whole process | Fixed size, known early |
| Profiled code (lower tiers) | tier 2 and 3 nmethods | Short: replaced when the method tiers up | Carries profiling counters |
| Optimized code (top tier) | tier 1 and 4 nmethods | Long: often lives forever | The code that matters for throughput |
| Per-call-site stubs | inline cache stubs, trampolines | Tied to their method | AArch64 needs one trampoline per far call |
| Metadata | relocation info, [[Safepoints and Stack Maps|oop maps]], deopt scopes | Tied to their method | HotSpot has been moving it *out* of the code cache |

That last row matters more than it looks. Arm reported that backporting three OpenJDK patches that shrink the nmethod header and move immutable and mutable data out of the code cache cut the non-profiled code heap from 229 MB to 149 MB (39%) on a large application, with fewer instruction cache, iTLB and branch misses ([Arm, Sept 2025](https://developer.arm.com/community/arm-community-blogs/b/servers-and-cloud-computing-blog/posts/optimizing-code-cache-performance-for-large-code-footprint-in-java-applications)).

### Why the Cache Must Be Close Together

*Short branches are fast and patchable; long ones need a register and an extra hop. So JITs reserve one range sized to the branch reach of the CPU.*

A direct call encodes its target as an offset from the current instruction. The offset width sets the reach:

| ISA | Direct call | Reach | What runtimes do beyond it |
|---|---|---|---|
| x86-64 | `call rel32` (5 bytes) | ±2 GB | .NET emits 12-byte jump stubs (`mov rax, imm64; jmp rax`) placed in range ([.NET](https://github.com/dotnet/coreclr/blob/1f4f005ff53b0d8321c5fb0223d4db8c01e6f212/Documentation/design-docs/jump-stubs.md)) |
| AArch64 | `bl imm26` | ±128 MB | HotSpot uses `adrp`-based far calls (±4 GB) or trampolines in a stub section ([macroAssembler_aarch64.hpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/cpu/aarch64/macroAssembler_aarch64.hpp)); JavaScriptCore chains jump islands |
| PPC64 | 26-bit branch | ±32 MB | V8 limits each Wasm code space to 32 MB ([globals.h](https://raw.githubusercontent.com/v8/v8/main/src/common/globals.h)) |

Out-of-range calls are not just bigger. They go through the **indirect** branch predictor, which some Spectre v2 mitigations ([[Spectre Mitigations in Compilers|retpolines]]) disable, and on Apple M1 "indirect calls to a call target further away than 4 GiB always seem to be mispredicted" ([V8 blog, 2021](https://v8.dev/blog/short-builtin-calls)). That is why runtimes care where even their *ahead-of-time* builtins sit relative to JIT code.

### Why Freeing Code Is Harder Than Freeing Data

*A data object is dead when nothing points to it. Code is dead only when nothing points to it, no thread is executing it, and no stack frame will return into it.*

Code is referenced in ways a normal heap trace does not see:

- **Return addresses** on thread stacks. In HotSpot this got harder with virtual threads, whose stacks live in the Java heap ([[Green Threads and Virtual Threads]]).
- **Patched call sites and inline caches** in *other* compiled methods ([[Inline Caches and Code Patching]]).
- **Dispatch tables**: a method's entry point stored in its `Method*`, a vtable, or a Wasm jump table.
- **Threads in the middle of the code** right now, which can only be checked at a [[Safepoints and Stack Maps|safepoint]] or after a handshake.

So every runtime frees code in two steps: first make it unreachable for *new* entries (patch the entry, mark it *not entrant*, redirect the jump table slot), then free it once every thread has been seen outside it. This is the same *quiescence* idea as [[Read-Copy-Update (RCU)]] in operating systems.

## ***How We Got Here***
---
*Dynamic binary translators hit bounded code caches first and studied eviction policies; language VMs then rediscovered the problem at scale and moved from sweepers to GC-driven unloading and lifetime segmentation.*

```mermaid
timeline
    title Code cache management milestones
    2000 : Dynamo flushes its whole fragment cache on phase changes
    2003 : Hazelwood and Smith - generational trace cache
    2005 : DynamoRIO - non-precise flushing, adaptive cache sizing
    2017 : HotSpot segmented code cache ships in JDK 9 (JEP 197)
    2021 : V8 short builtin calls copy builtins into the code range
    2022 : HotSpot removes the code cache sweeper (JDK 20)
    2025 : HotSpot nmethod relocation (JDK 26, experimental)
    2026 : HotSpot HotCodeHeap and HotCodeCollector (JDK 27 tag, experimental)
```

- **Dynamo (2000).** HP's dynamic optimizer kept hot traces in a *fragment cache* and simply flushed all of it when it detected a program phase change, on the theory that a new phase needs a new working set ([Bala, Duesterwald, Banerjia, PLDI 2000](https://www.cse.iitm.ac.in/~krishna/courses/2022/odd-cs6013/BalaDusterwaldBanerjiaPLDI2000.pdf)). Whole-cache flushing is still LuaJIT's policy today.
- **Generational trace caches (2003).** Hazelwood and Smith noted that a circular FIFO buffer beat LRU because it causes no fragmentation, then split the cache into nursery, probation and persistent regions (best split 45%, 10%, 45%), cutting misses by 18% on average over a unified cache ([MICRO-36](https://www.cecs.uci.edu/~papers/micro03/pdf/hazelwood-GenerationalCache.pdf)). This is the same insight as generational [[Garbage Collection]]: most code dies young.
- **DynamoRIO (2005).** Bruening and Amarasinghe tackled *consistency* (code must be flushed when the original changes, for example when a library is unmapped) with "non-precise flushing": unlink fragments now, delete them once each thread has left the cache. For capacity they grew the cache only when evicted fragments kept being regenerated: "Only if a significant portion of new fragments are regenerated should the cache be larger than it is." At a 10-per-50 threshold the cache shrank by about a third with a 3.5% slowdown ([CGO 2005](https://commit.csail.mit.edu/papers/2005/RIO-cacheconscap.pdf)).
- **HotSpot segmented code cache (JEP 197).** [[Tiering Policies and Warm-up|Tiered compilation]] grew compiled code "by a factor of 2X--4X", and one heap mixed short-lived profiled code with long-lived optimized code, so the sweeper scanned everything and optimized code fragmented. JEP 197 split the cache into three heaps by lifetime ([JEP 197](https://openjdk.org/jeps/197)).
- **V8 short builtin calls (2021).** Embedding builtins in the Chrome binary saved memory but put them far from JIT code. V8 9.1 copies them into the code range on desktops with enough memory, at 1.2 to 1.4 MiB per V8 instance ([V8 blog](https://v8.dev/blog/short-builtin-calls)).
- **Sweeper removal (2022).** HotSpot's code cache sweeper and the GC's class unloading were both trying to free nmethods, and with Loom neither could do it alone: "the worst of both worlds". Erik Österlund replaced the sweeper with GC-driven unloading plus a coldness heuristic ([hotspot-dev](https://mail.openjdk.org/pipermail/hotspot-dev/2022-August/062587.html)).
- **Relocation (2025 to 2026).** Amazon's Chad Rakoczy added `nmethod::relocate()`, a deep copy of a compiled method with its references fixed up, committed 4 October 2025 ([jdk-changes](https://mail.openjdk.org/pipermail/jdk-changes/2025-October/034090.html)). That made it possible to *move* hot code into a dedicated heap rather than only choose where to put it at compile time.

## ***How It Works***
---
*Eight mechanisms, from the raw reservation to writing bytes into it: reserve a range, allocate inside it, segment by lifetime, decide what dies, cope with a full cache, reach outside the range, move hot code together, and write code safely.*

### Reserving the Range

*Every runtime reserves its maximum up front and commits pages lazily, so the range is contiguous and its size is a hard ceiling.*

| Runtime | Default reservation | Source |
|---|---|---|
| HotSpot (x86-64, tiered) | 48 MB base, multiplied by 5 when C1 profiling is on: **240 MB** | `c2_globals_x86.hpp`, `compilerDefinitions.cpp` |
| HotSpot hard limit | `CODE_CACHE_SIZE_LIMIT` = 2 GB unless a platform overrides it | [globalDefinitions.hpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/utilities/globalDefinitions.hpp) |
| V8 code range (x64) | 128 MB with pointer compression and no external code space, else 512 MB; 64 MB minimum | [globals.h](https://raw.githubusercontent.com/v8/v8/main/src/common/globals.h) |
| V8 code range (ARM64, RISC-V64) | 128 MB or 256 MB by the same rule | same |
| JavaScriptCore | 1 GB on x86-64; 512 MB on ARM64 with jump islands, 128 MB without; 32 MB elsewhere | [ExecutableAllocator.cpp](https://raw.githubusercontent.com/WebKit/WebKit/main/Source/JavaScriptCore/jit/ExecutableAllocator.cpp) |
| ART | `kMaxCapacity = 64 MB` | [jit_code_cache.h](https://android.googlesource.com/platform/art/+/refs/heads/android16-release/runtime/jit/jit_code_cache.h) |
| LuaJIT | 64 KB areas, 2048 KB total (`-Omaxmcode`) | [LuaJIT docs](https://luajit.org/running.html) |

Running `java -XX:+PrintCodeCache` on a small program with OpenJDK 21 (verified locally, 4 cores) shows the three default segments adding up to 240 MB, almost all of it untouched:

```text
CodeHeap 'non-profiled nmethods': size=120032Kb used=3Kb max_used=3Kb free=120028Kb
CodeHeap 'profiled nmethods': size=120028Kb used=10Kb max_used=10Kb free=120017Kb
CodeHeap 'non-nmethods': size=5700Kb used=1244Kb max_used=1255Kb free=4455Kb
CodeCache: size=245760Kb, used=1257Kb, max_used=1268Kb, free=244500Kb
 total_blobs=312, nmethods=12, adapters=207, full_count=0
```

The reservation is cheap because only touched pages are committed; the cost is address space and the fact that you cannot grow past it later. On Windows, V8 and JavaScriptCore also keep a writable page at the start of the range for unwind data ([code-range.h](https://chromium.googlesource.com/v8/v8.git/+/refs/heads/main/src/heap/code-range.h)), which ties into [[Stack Unwinding and Exception Tables]].

### Allocating Inside It

*Inside the range, the allocator is an ordinary free-list or segregated allocator, tuned for few large objects and rare frees.*

- **HotSpot** divides each code heap into fixed segments (`CodeCacheSegmentSize`, the "smallest unit of allocation") and keeps a free list of runs of segments. Allocation is first-fit; the free list is coalesced on free. `-XX:+PrintCodeCache` reports `max_used` so you can see the high-water mark.
- **JavaScriptCore** uses libpas's `jit_heap` inside its fixed pool and keeps a quarter of the pool (at least 256 KB) in reserve: `executablePoolReservationFraction = 0.25` ([ExecutableAllocator.cpp](https://raw.githubusercontent.com/WebKit/WebKit/main/Source/JavaScriptCore/jit/ExecutableAllocator.cpp)).
- **V8 Wasm** reserves code spaces per module and grows them; a new space reserves the maximum of the needed size plus jump-table overhead, twice the overhead, or a quarter of the total already reserved, so reservations grow geometrically ([wasm-code-manager.cc](https://raw.githubusercontent.com/v8/v8/main/src/wasm/wasm-code-manager.cc)).
- **LuaJIT** allocates machine code top-down in its current area and starts a new area when it runs out, up to `maxmcode` ([lj_mcode.c](https://raw.githubusercontent.com/LuaJIT/LuaJIT/v2.1/src/lj_mcode.c)).

Fragmentation shows up as "free but not contiguous". Filling a 3 MB HotSpot cache with `-Xcomp` (OpenJDK 21, verified locally) ends with 12 KB free and compilation "disabled (not enough contiguous free space left)".

### Segmenting by Lifetime

*Put code with similar lifetimes together so short-lived code does not fragment long-lived code, and so each region can be scanned and sized on its own.*

HotSpot's segmented code cache turns on when tiered compilation is on and `ReservedCodeCacheSize >= 240M` ([compilerDefinitions.cpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/compiler/compilerDefinitions.cpp)). The address-space order in `CodeCache::initialize_heaps` puts the optional hot heap right next to the optimized code:

```mermaid
block-beta
    columns 4
    A["profiled nmethods<br/>tier 2, 3<br/>short-lived"] B["non-nmethods<br/>stubs, adapters<br/>forever"] C["hot nmethods<br/>relocated C2 code<br/>optional"] D["non-profiled nmethods<br/>tier 1, 4<br/>long-lived"]
```

| Heap | Flag | Default share |
|---|---|---|
| Non-nmethods | `NonNMethodCodeHeapSize` | Fixed base plus compiler buffers (5.7 MB in the run above) |
| Profiled | `ProfiledCodeHeapSize` | Half of what remains |
| Non-profiled | `NonProfiledCodeHeapSize` | The other half, minus the hot heap |
| Hot (experimental) | `HotCodeHeapSize` | 20% of the non-profiled heap: "An application usually has ~20% hot code" ([codeCache.cpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/code/codeCache.cpp)) |

If a heap fills, allocation falls back to a neighbour (non-profiled to profiled and back) before the compiler gives up. The JEP warned of the downside: with fixed sizes "it may happen that the compilers are shut off even if there is still space available" in another heap ([JEP 197](https://openjdk.org/jeps/197)).

V8 segments differently: Wasm code lives in per-module code spaces separate from JavaScript code, and each Wasm function is reached through a **jump table** with one slot per function, so replacing a function (lazy compile, tier-up from Liftoff to TurboFan) is one slot patch ([jump-table-assembler.h](https://raw.githubusercontent.com/v8/v8/main/src/wasm/jump-table-assembler.h); see [[WebAssembly]]).

### Deciding What to Throw Away

*Code becomes garbage in two ways: it is replaced (definitely dead once off every stack), or it is merely unused (cold, and a guess). Runtimes treat the two very differently.*

```mermaid
stateDiagram-v2
    [*] --> InUse: installed
    InUse --> NotEntrant: replaced by higher tier or deoptimized
    InUse --> Cold: not called for N GC cycles
    InUse --> Relocated: copied to hot heap
    Relocated --> NotEntrant: old copy marked unused
    NotEntrant --> Unloading: no frame on any stack
    Cold --> Unloading: GC decides it is cold
    Unloading --> [*]: memory freed after global sync
```

**HotSpot (JDK 20 onward).** The GC owns unloading. Nmethod *entry barriers* record the GC epoch in which each method was last used. A not-entrant method that is not on any stack "can just be removed"; any other method is cold if

$$
\text{epoch}_{\text{last completed marking}} > \text{epoch}_{\text{nmethod}} + 2 \cdot N_{\text{cold}}
$$

([nmethod.cpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/code/nmethod.cpp)). In words: if a method has not been entered for about $2N$ GC cycles, it may go. $N$ itself adapts to pressure:

$$
t_{\text{cold}} = \frac{F - F_{\text{aggr}}}{\bar{r}_{\text{alloc}} \cdot \text{NmethodSweepActivity}}, \qquad N_{\text{cold}} = \max\!\left(\frac{t_{\text{cold}}}{\bar{t}_{\text{GC}}},\ 2\right)
$$

where $F$ is free code cache, $F_{\text{aggr}}$ is the aggressive threshold (`StartAggressiveSweepingAt`, 10% of the cache), $\bar{r}_{\text{alloc}}$ is the average code allocation rate, and `NmethodSweepActivity` defaults to 4 ([codeCache.cpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/code/codeCache.cpp)). In words: estimate how long until the cache hits the red zone, divide by four, and call anything unused for that long cold. With no allocation pressure, nothing ages out at all.

**V8.** Bytecode that has not run recently is flushed (`--flush-bytecode`, on by default, after `--bytecode-old-time` = 180 seconds), and so is the code that depends on it. Flushing Sparkplug baseline code is behind `--flush-baseline-code`, off by default and implied by `--future` ([flag-definitions.h](https://raw.githubusercontent.com/v8/v8/main/src/flags/flag-definitions.h)). Wasm code is **reference counted**: the jump table holds one reference, scopes hold others, and when the table's reference would drop to zero the code joins a "potentially dead" set that the engine's code GC frees once no stack uses it (`--wasm-code-gc`, on by default) ([wasm-code-manager.h](https://raw.githubusercontent.com/v8/v8/main/src/wasm/wasm-code-manager.h)).

**ART.** The JIT code cache collects when it reaches its current capacity ("do not GC until reaching four times the initial capacity"), marking code found on thread stacks and freeing the rest, and grows toward 64 MB. Code inherited from the zygote sits in a shared region that "is writable only by the zygote, and readable by all children" ([jit_code_cache.h](https://android.googlesource.com/platform/art/+/refs/heads/android16-release/runtime/jit/jit_code_cache.h)).

### When the Cache Fills

*Before it fills, collect more aggressively. When it fills, either evict everything or stop compiling.*

HotSpot triggers a code-cache GC on allocation. Let $u$ be the used fraction, $f = 1-u$ the free fraction, and $\Delta$ the fraction allocated since the last unloading. With `SweeperThreshold` $s = 15\%$:

$$
\text{GC if } f \le 10\% \quad\text{or}\quad \Delta > \begin{cases} s & u \le s \\ s \cdot f & u > s \end{cases}
$$

([codeCache.cpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/code/codeCache.cpp)). In words: once the cache is more than 15% used, the allocation budget between GCs shrinks as free space shrinks, so collections come faster as the cache gets fuller. Below 10% free it forces an aggressive GC.

If allocation still fails, HotSpot disables the compiler. The demo above prints exactly the source's messages:

```text
[warning][codecache] CodeCache is full. Compiler has been disabled.
[warning][codecache] Try increasing the code cache size using -XX:ReservedCodeCacheSize=
```

Other runtimes:

| Runtime | Policy when full |
|---|---|
| LuaJIT | `lj_trace_flushall`: throw away every trace and start again; if even the first area fails, turn the JIT off ([lj_trace.c](https://raw.githubusercontent.com/LuaJIT/LuaJIT/v2.1/src/lj_trace.c)) |
| JavaScriptCore | Avoid getting there: tier-up thresholds are multiplied by `available / (available - allocated)`, so hot code must be hotter to earn space as the pool fills (see below) |
| V8 Wasm | Total committed Wasm code is capped at 4095 MB per process "to make certain attacks that rely on heap spraying harder"; beyond that, an out-of-memory crash ([globals.h](https://raw.githubusercontent.com/v8/v8/main/src/common/globals.h)) |

JavaScriptCore's back-pressure ([ExecutableAllocator.cpp](https://raw.githubusercontent.com/WebKit/WebKit/main/Source/JavaScriptCore/jit/ExecutableAllocator.cpp)):

$$
m = \max\!\left(1,\ \frac{A}{A - U}\right)
$$

where $A$ is bytes available (pool minus the reserve) and $U$ is bytes allocated plus the new code's estimated size. In words: at half full the threshold doubles; at 90% full it is ten times higher. [[Tiering Policies and Warm-up]] covers how that multiplier feeds the execution counters.

### Reaching Across the Range

*When code must call something outside its branch reach, the runtime inserts an indirection, and the code cache must hold that indirection within reach too.*

- **HotSpot on AArch64** emits a direct `bl` to a *trampoline* in the method's stub section; the trampoline loads a 64-bit address and branches. If the target turns out to be in range when the code is installed, the `bl` is patched to go direct and the trampoline is left in place for later re-patching ([macroAssembler_aarch64.hpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/cpu/aarch64/macroAssembler_aarch64.hpp)). Far branches are only used when `ReservedCodeCacheSize` exceeds the 128 MB branch range.
- **JavaScriptCore on ARM64** splits its pool into regions with **jump islands** between them; a long jump chains near jumps from island to island, so each region is at most `nearJumpRange` minus two island sizes ([ExecutableAllocator.cpp](https://raw.githubusercontent.com/WebKit/WebKit/main/Source/JavaScriptCore/jit/ExecutableAllocator.cpp)).
- **.NET** puts jump stubs in the same code heap as the caller and keeps 2% of each heap free for them by default (`CodeHeapReserveForJumpStubs`); when no in-range memory exists the process dies with "out of memory within range" ([.NET](https://github.com/dotnet/coreclr/blob/1f4f005ff53b0d8321c5fb0223d4db8c01e6f212/Documentation/design-docs/jump-stubs.md)).
- **V8** copies its embedded builtins into the code range when the machine has at least 4 GB ("short builtin calls"), and Wasm modules get a *far jump table* per code space for runtime stubs ([flag-definitions.h](https://raw.githubusercontent.com/v8/v8/main/src/flags/flag-definitions.h), [jump-table-assembler.h](https://raw.githubusercontent.com/v8/v8/main/src/wasm/jump-table-assembler.h)).

A simplified AArch64 trampoline call, as HotSpot lays it out (illustrative, adapted from the source comment):

```asm
// main code section
    bl    tramp            // ±128 MB reach
// stub section of the same nmethod
tramp:
    ldr   x8, 1f           // load the real target
    br    x8
1:  .quad target_address   // 64-bit destination, patchable
```

### Moving Hot Code Together

*Where code lands is decided by when it was compiled, not how hot it is. Relocation fixes that after the fact.*

The problem: a large service's hottest C2 methods end up spread across hundreds of megabytes. The JDK-8326205 description says code sparsity appears when code cache use exceeds 32 MB on Graviton 2, straining the branch target buffer ([PR 27858](https://github.com/openjdk/jdk/pull/27858)). Arm saw 4 to 6% lower throughput on Neoverse N2 just by inflating the code cache about 10x under DaCapo ([Arm](https://developer.arm.com/community/arm-community-blogs/b/servers-and-cloud-computing-blog/posts/optimizing-code-cache-performance-for-large-code-footprint-in-java-applications)).

Two designs were proposed. The 2024 JEP draft (owner Dmitry Chuyko, building on a BellSoft prototype) placed methods marked `Hot` by a compiler directive into an 8 MB hot heap *at compile time*, leaving the choice of what is hot to external profilers ([JEP draft 8328186](https://openjdk.org/jeps/8328186)). The design that landed (Amazon, JDK-8326205) finds hot code itself and moves it:

```mermaid
sequenceDiagram
    participant C as HotCodeCollector thread
    participant T as Java threads
    participant H as hot code heap
    participant G as GC
    C->>C: sleep HotCodeStartupDelaySeconds (120)
    loop every HotCodeIntervalSeconds (300)
        C->>C: skip unless new C2 nmethods are at most 5% of all
        C->>T: sample last Java frame PC every 5 to 15 ms for 120 s
        C->>C: sort nmethods by sample count
        C->>H: relocate hottest, plus callees HotCodeCallLevel (1) deep
        Note over C,H: stop when 80% of samples hit the hot heap or it is full
    end
    G->>G: later frees the old copies
```

Each relocation deep-copies the nmethod; "the corresponding Java method is updated to reference the new nmethod, while the old one is marked as unused" and "the garbage collector handles final cleanup" ([review thread](https://mail.openjdk.org/pipermail/hotspot-compiler-dev/2025-October/097337.html)). Because relocation needs no deoptimization or recompile, it is cheap enough to repeat. All the defaults above are read from [c2_globals.hpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/opto/c2_globals.hpp) and [hotCodeCollector.cpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/runtime/hotCodeCollector.cpp). Reported results: jython 9.0% faster on a c6g.metal (Graviton 2) instance ([PR 27858](https://github.com/openjdk/jdk/pull/27858)), and "up to a 20% latency reduction" for an internal service with a 512 MB cache (cited in [[Code Layout]]).

Enabling it (experimental):

```bash
java -XX:+UnlockExperimentalVMOptions -XX:+HotCodeHeap -XX:+NMethodRelocation \
     -Xlog:hotcode=info -jar app.jar
```

`HotCodeHeap` requires C2, the segmented code cache and `NMethodRelocation`; the VM disables it with a warning otherwise ([compilerDefinitions.cpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/compiler/compilerDefinitions.cpp)). Not run here: JDK 27 is not installed locally, so the command is illustrative.

### Writing Code Safely

*Every byte written into the cache must respect W^X and reach the instruction stream of every core. This note only summarizes; the details are in Inline Caches and Code Patching.*

- **W^X.** Pages are writable or executable, never both. Runtimes flip permissions, map the same physical pages twice (RW and RX), or use per-thread permissions: Apple `MAP_JIT` and Intel PKU, which V8 uses by default (`--memory-protection-keys`) ([flag-definitions.h](https://raw.githubusercontent.com/v8/v8/main/src/flags/flag-definitions.h)). See [[Inline Caches and Code Patching#Writing Code Under W^X|Writing Code Under W^X]] and [[JIT Code Memory Protection]].
- **Instruction cache coherence.** On Arm, freshly written code needs cache maintenance before it runs. V8's Wasm jump table relies on `ic ivau` broadcasting to all cores, and on old code staying alive "until it is garbage collected", so a core that briefly runs the old target is harmless ([jump-table-assembler.h](https://raw.githubusercontent.com/v8/v8/main/src/wasm/jump-table-assembler.h)).
- **Profilers and debuggers.** Every allocation, move and free must be announced (perf maps, jitdump `JIT_CODE_MOVE`, JVMTI `CompiledMethodLoad`), or tools misattribute samples. HotSpot's relocation commit added a JVMTI test for exactly this ([jdk-changes](https://mail.openjdk.org/pipermail/jdk-changes/2025-October/034090.html)); see [[Sampling Profilers and Safepoint Bias]].
- **No JIT at all.** V8's `--jitless` mode disables "runtime allocation of executable memory" entirely, running only the interpreter and regexp interpreter, for platforms that forbid writable code ([flag-definitions.h](https://raw.githubusercontent.com/v8/v8/main/src/flags/flag-definitions.h)).

## ***Where It Is Now***
---
*As of November 2026: the reservation-plus-allocator design is universal and stable; the action is in moving hot code together after compilation, shrinking what sits in the cache, and loading ahead-of-time code into it.*

- **HotSpot hot code heap.** `HotCodeHeap`, `HotCodeCollector` and the `hot nmethods` code heap are in OpenJDK master and in the `jdk-27-ga` tag but not in `jdk-27+15` (checked against the tags on GitHub, 29 November 2026), so they arrived during JDK 27 development as experimental options. `nmethod::relocate()` (`-XX:+NMethodRelocation`, experimental) is in the `jdk-26-ga` tag. Rough edges remain: an open PR (JDK-8390662) changes the collector to stop relocating when the hot heap overflows instead of spilling into other heaps, and its stress test still failed under ZGC ([PR 32458](https://github.com/openjdk/jdk/pull/32458)). The JBS issue JDK-8326205 still read "Unresolved" when fetched, which conflicts with the code being in the tag; trust the source tree.
- **Leyden AOT code.** JEP 544, Ahead-of-Time Code Compilation, stores compiled method code in the AOT cache so a startup compile request can be met by "a matching method ... found in the AOT cache"; the VM checks CPU features first and falls back to the JIT if they do not match ([JEP draft](https://openjdk.org/jeps/8335368)). A VirtusLab write-up (22 October 2026) ran it on JDK 28 early-access build 28-ea+20 ([VirtusLab](https://virtuslab.com/blog/software-development/jep-544-project-leyden-takes-the-next-step/)); JEP 544 is targeted to JDK 28 ([inside.java, October 2026](https://inside.java/2026/10/25/jep544-target-jdk28/); see [[AOT Caches and Training Runs]]). HotSpot's source has had an `AOTCodeCache` since the `jdk-26-ga` tag. Loaded AOT code still lives in, and competes for, the code cache.
- **Shrinking what is in the cache.** HotSpot keeps moving nmethod data out of the code cache; Arm's backport measured a 39% smaller non-profiled heap ([Arm](https://developer.arm.com/community/arm-community-blogs/b/servers-and-cloud-computing-blog/posts/optimizing-code-cache-performance-for-large-code-footprint-in-java-applications)). Transparent huge pages for the code cache (`-XX:+UseTransparentHugePages`) are the other standard iTLB fix.
- **V8.** Code range sizes depend on whether the external code space (code objects outside the pointer compression cage) is enabled: up to 512 MB on x64 with it, 128 MB without ([globals.h](https://raw.githubusercontent.com/v8/v8/main/src/common/globals.h)). Baseline code flushing remains off by default; bytecode flushing at 180 s is on ([flag-definitions.h](https://raw.githubusercontent.com/v8/v8/main/src/flags/flag-definitions.h), read 29 November 2026).
- **JavaScriptCore** reserves 1 GB on x86-64 and uses jump islands on ARM64 to go past the 128 MB branch range ([ExecutableAllocator.cpp](https://raw.githubusercontent.com/WebKit/WebKit/main/Source/JavaScriptCore/jit/ExecutableAllocator.cpp), main, read 29 November 2026).

## ***Trade-offs & Open Problems***
---
*Every choice trades memory against compile work and locality against simplicity. The open questions are how to size segments without guessing, how to evict without recompile storms, and how to keep hot code together cheaply.*

| Choice | Gains | Costs |
|---|---|---|
| One big heap | No wasted space between segments | Short-lived code fragments long-lived code; whole-heap scans |
| Fixed segments (HotSpot) | Separate lifetimes, cheaper scans, better locality | A full segment can stop compilation while others have room |
| Flush everything (Dynamo, LuaJIT) | Trivial, no fragmentation, adapts to phase changes | Recompiles the whole working set; pauses |
| Age out cold code (HotSpot, V8) | Keeps the working set, frees memory under pressure | A wrong guess means a recompile and a stay in slower tiers |
| Large reservation | Rarely full; fewer evictions | Wider spread of code, so more iTLB and branch target misses; more address space |
| Relocate hot code | Locality without recompiling | Copy cost, more patching, profiler and debugger bookkeeping, a new failure mode when the hot heap fills |

- **Static segment sizes.** JEP 197 and the hot heap both admit that fixed sizes "waste memory or force allocations into another heap"; dynamic resizing is listed as future work in the hot heap draft ([JEP draft 8328186](https://openjdk.org/jeps/8328186)).
- **Coldness is a guess.** HotSpot's heuristic only ages code under allocation pressure, and LuaJIT has none. A program whose phases alternate can evict and recompile the same code repeatedly; DynamoRIO's regeneration ratio is one of the few published signals for detecting that ([CGO 2005](https://commit.csail.mit.edu/papers/2005/RIO-cacheconscap.pdf)).
- **Layout across methods.** Relocation groups hot callers and callees, but ordering *inside* the hot heap reuses the plain allocator, which the hot heap JEP explicitly left as a non-goal. Applying [[Code Layout]] algorithms such as call-graph ordering to a live code cache is open.
- **Per-loop code.** [[On-Stack Replacement]] produces one method per hot loop, and [[Deoptimization and Speculation|deopt metadata]] and [[Safepoints and Stack Maps|stack maps]] add to every method's footprint. How much of that should live in the cache at all is still being answered by moving data out.
- **AOT code in the cache.** Caching compiled code across runs (Leyden, ART's boot images, V8's code cache for scripts) raises new questions: how to key it, when to discard it, and whether OSR code is worth storing.
- **Security.** A large executable region is an attack surface; V8 caps Wasm code per process to make heap spraying harder, and W^X schemes push their cost into startup. See [[Software Fault Isolation]] for running untrusted code in the same process.

## ***Resources***
---
*Primary sources first: JEPs and source files for exact behaviour, then the binary-translation papers that framed the eviction problem.*

**HotSpot**
- [JEP 197: Segmented Code Cache](https://openjdk.org/jeps/197): the three-heap design and its motivation.
- [JEP draft 8328186: Hot Code Heap](https://openjdk.org/jeps/8328186): Dmitry Chuyko's directive-based design.
- [RFR 8290025: Remove the Sweeper](https://mail.openjdk.org/pipermail/hotspot-dev/2022-August/062587.html): Erik Österlund, August 2022.
- [8316694: Implement relocation of nmethod within CodeCache](https://mail.openjdk.org/pipermail/jdk-changes/2025-October/034090.html) and [its review](https://mail.openjdk.org/pipermail/hotspot-compiler-dev/2025-October/097337.html): Chad Rakoczy, October 2025.
- [PR 27858: Grouping frequently called C2 nmethods in CodeCache](https://github.com/openjdk/jdk/pull/27858) and [PR 32458](https://github.com/openjdk/jdk/pull/32458): the HotCodeCollector and a follow-up fix.
- Source: [codeCache.cpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/code/codeCache.cpp), [hotCodeCollector.cpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/runtime/hotCodeCollector.cpp), [c2_globals.hpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/opto/c2_globals.hpp), [globals.hpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/runtime/globals.hpp), [compilerDefinitions.cpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/compiler/compilerDefinitions.cpp), [nmethod.cpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/code/nmethod.cpp), [macroAssembler_aarch64.hpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/cpu/aarch64/macroAssembler_aarch64.hpp), [c2_globals_x86.hpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/cpu/x86/c2_globals_x86.hpp).
- [Optimizing code cache performance for large code footprint in Java applications](https://developer.arm.com/community/arm-community-blogs/b/servers-and-cloud-computing-blog/posts/optimizing-code-cache-performance-for-large-code-footprint-in-java-applications): Yanqin Wei, Arm, September 2025.
- [JEP draft: Ahead-of-Time Code Compilation](https://openjdk.org/jeps/8335368) and [VirtusLab on JEP 544](https://virtuslab.com/blog/software-development/jep-544-project-leyden-takes-the-next-step/) (secondary, October 2026).

**V8 and JavaScriptCore**
- [Short builtin calls](https://v8.dev/blog/short-builtin-calls): Toon Verwaest, V8 blog, May 2021.
- [code-range.h](https://chromium.googlesource.com/v8/v8.git/+/refs/heads/main/src/heap/code-range.h), [globals.h](https://raw.githubusercontent.com/v8/v8/main/src/common/globals.h), [flag-definitions.h](https://raw.githubusercontent.com/v8/v8/main/src/flags/flag-definitions.h), [jump-table-assembler.h](https://raw.githubusercontent.com/v8/v8/main/src/wasm/jump-table-assembler.h), [wasm-code-manager.h](https://raw.githubusercontent.com/v8/v8/main/src/wasm/wasm-code-manager.h).
- [JavaScriptCore ExecutableAllocator.cpp](https://raw.githubusercontent.com/WebKit/WebKit/main/Source/JavaScriptCore/jit/ExecutableAllocator.cpp): fixed pool, jump islands, memory pressure multiplier.

**.NET, ART, LuaJIT**
- [Jump stubs design doc](https://github.com/dotnet/coreclr/blob/1f4f005ff53b0d8321c5fb0223d4db8c01e6f212/Documentation/design-docs/jump-stubs.md): .NET's answer to the ±2 GB limit.
- [ART jit_code_cache.h](https://android.googlesource.com/platform/art/+/refs/heads/android16-release/runtime/jit/jit_code_cache.h): Android 16 branch.
- [LuaJIT running docs](https://luajit.org/running.html), [lj_mcode.c](https://raw.githubusercontent.com/LuaJIT/LuaJIT/v2.1/src/lj_mcode.c), [lj_trace.c](https://raw.githubusercontent.com/LuaJIT/LuaJIT/v2.1/src/lj_trace.c).

**Binary translation papers**
- [Dynamo: A Transparent Dynamic Optimization System](https://www.cse.iitm.ac.in/~krishna/courses/2022/odd-cs6013/BalaDusterwaldBanerjiaPLDI2000.pdf): Bala, Duesterwald, Banerjia, PLDI 2000.
- [Generational Cache Management of Code Traces in Dynamic Optimization Systems](https://www.cecs.uci.edu/~papers/micro03/pdf/hazelwood-GenerationalCache.pdf): Hazelwood and Smith, MICRO-36, 2003.
- [Maintaining Consistency and Bounding Capacity of Software Code Caches](https://commit.csail.mit.edu/papers/2005/RIO-cacheconscap.pdf): Bruening and Amarasinghe, CGO 2005.

## ***Related Notes***
---
*The vault notes nearest to Code Cache Management: the ideas it builds on and the ones that build on it.*

- [[JIT Compilation]] — The code generator that fills the cache.
- [[Tiering Policies and Warm-up]] — Tiers multiply code volume; JavaScriptCore raises thresholds as executable memory fills.
- [[On-Stack Replacement]] — Per-loop OSR methods add to code cache pressure.
- [[Deoptimization and Speculation]] — Deopt makes methods not entrant, the first step toward freeing them.
- [[Inline Caches and Code Patching]] — W^X, i-cache maintenance and patching the code that lives here.
- [[Safepoints and Stack Maps]] — Stack maps and deopt scopes are part of every method's footprint; safepoints decide when code can be freed.
- [[Garbage Collection]] — HotSpot and V8 Wasm free code through the collector.
- [[Code Layout]] — Why scattered hot code costs instruction cache, iTLB and branch predictor misses.
- [[Sampling Profilers and Safepoint Bias]] — Reused and moved code breaks naive perf maps.
- [[Green Threads and Virtual Threads]] — Heap-allocated stacks are why HotSpot's sweeper had to go.
- [[WebAssembly]] — V8's per-module code spaces, jump tables and lazy compilation.
- [[Stack Unwinding and Exception Tables]] — Unwind data for JIT code on Windows is reserved at the start of the code range.
- [[Software Fault Isolation]] — Another way to bound what generated code can touch.
- [[Read-Copy-Update (RCU)]] — The same "unpublish, wait for every reader, then free" pattern in the kernel.
- [[Spectre Mitigations in Compilers]] — Retpolines and return thunks, which change what indirect calls into and out of the code cache cost.
- [[AOT Caches and Training Runs]] — Leyden's cached code, which is loaded into and competes for the code cache.
- [[JIT Code Memory Protection]] — How writes into the cache stay W^X, and who may open the write window.
- [[JIT Inlining Heuristics]] — The inlining limits that decide how big each compiled method gets, and the profiled-size proposal that shrank the cache 3 to 5%.
