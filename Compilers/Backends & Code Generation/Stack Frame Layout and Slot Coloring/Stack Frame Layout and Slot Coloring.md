---
tags:
  - compilers
  - backends
  - code-generation
  - stack
  - stack-frame
  - stack-coloring
  - register-allocation
  - red-zone
  - frame-pointer
  - llvm
  - gcc
  - rust
status: complete
sources:
  - https://llvm.org/doxygen/StackColoring_8cpp_source.html
  - https://llvm.org/docs/doxygen/StackSlotColoring_8cpp_source.html
  - https://llvm.org/doxygen/LocalStackSlotAllocation_8cpp_source.html
  - https://llvm.org/doxygen/AArch64FrameLowering_8cpp_source.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20120827/149303.html
  - https://gcc.gnu.org/pipermail/gcc-patches/2004-September/148551.html
  - https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html
  - https://gcc.gnu.org/onlinedocs/gcc-4.9.1/gcc/Code-Gen-Options.html
  - https://reviews.llvm.org/D15393
  - https://llvm.googlesource.com/llvm-project/+/92c55a315eab455d5fed2625fe0f61f88cb25499
  - https://llvm.googlesource.com/llvm-project/+/c23b4fbdbb70f04e637b488416d8e42449bfa1fb
  - https://github.com/llvm/llvm-project/pull/170517
  - https://llvm.googlesource.com/llvm-project/+/5daad5bf45b3c7280f7b06979fb580f70e2c4fd0
  - https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20251201/782848.html
  - https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20260216/811268.html
  - https://lists.llvm.org/pipermail/llvm-branch-commits/2026-April/090314.html
  - https://eli.thegreenplace.net/2011/09/06/stack-frame-layout-on-x86-64
  - https://developer.apple.com/tutorials/data/documentation/xcode/writing-arm64-code-for-apple-platforms.md
  - https://github.com/rust-lang/rust/pull/60187
  - https://goals.rust-lang.org/2026/async-future-memory-optimisation.html
  - https://arxiv.org/html/2504.04874v1
  - https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2605.1/02507.html
  - https://lkml.iu.edu/2601.3/04265.html
  - https://lkml.iu.edu/hypermail/linux/kernel/2009.1/03484.html
  - https://forums.swift.org/t/uneconomical-stack-usage-in-non-optimized-builds/39268
  - https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20250414/698245.html
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Lives in a Frame|What Lives in a Frame]]
    - [[#Who Decides the Layout|Who Decides the Layout]]
    - [[#Slot Sharing Is Interval Coloring With Sizes|Slot Sharing Is Interval Coloring With Sizes]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Lifetime Markers in LLVM IR|Lifetime Markers in LLVM IR]]
    - [[#Three Buffers, Measured|Three Buffers, Measured]]
    - [[#When the Program Outlives Its Scope|When the Program Outlives Its Scope]]
    - [[#Spill Slots Get Colored Too|Spill Slots Get Colored Too]]
    - [[#Ordering Objects for Short Encodings|Ordering Objects for Short Encodings]]
    - [[#Red Zones|Red Zones]]
    - [[#Frame Pointers, Base Pointers and Realignment|Frame Pointers, Base Pointers and Realignment]]
    - [[#Inlining Sums or Shares Frames|Inlining Sums or Shares Frames]]
    - [[#Frames That Outlive the Stack - Coroutines|Frames That Outlive the Stack - Coroutines]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Every function that can't keep everything in registers gets a stack frame, and the compiler decides how big it is and where each byte goes. The main trick for keeping frames small is "slot coloring": two variables that are never alive at the same time can share the same bytes, exactly as two values can share a register.*

- **What a frame holds.** The return address, saved callee-saved registers, a saved frame pointer, local variables whose address is taken or that are too big for registers, spill slots from [[Register Allocation]], outgoing stack arguments, and padding for alignment. The ABI fixes some of the shape ([[Calling Conventions and ABIs]]); the compiler chooses the rest.
- **Two kinds of coloring in LLVM.** `StackColoring` merges *local variables* (`alloca`s) using the `llvm.lifetime.start`/`end` markers the front end emits; `StackSlotColoring` merges *spill slots* after register allocation using their live intervals ([StackColoring.cpp](https://llvm.org/doxygen/StackColoring_8cpp_source.html), [StackSlotColoring.cpp](https://llvm.org/docs/doxygen/StackSlotColoring_8cpp_source.html)). GCC does the first job during RTL expansion and exposes it as `-fstack-reuse=all|named_vars|none` ([GCC docs](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html)).
- **Measured here** (Clang 18.1.3 and GCC 13.3, x86-64 Linux): three scoped buffers of 512, 512 and 256 bytes need a 520-byte frame at Clang `-O2`, but 1288 bytes with coloring turned off and 1304 at `-O0`, where Clang emits no lifetime markers. Turning off spill-slot coloring grew a register-heavy function's spill area from 56 to 88 bytes. Turning off LLVM's x86 frame-object ordering grew a function's code from 397 to 529 bytes, because hot variables ended up past the reach of one-byte displacements.
- **Other layout choices.** The x86-64 System V **red zone** lets leaf functions use the 128 bytes below `rsp` without moving it ([Bendersky](https://eli.thegreenplace.net/2011/09/06/stack-frame-layout-on-x86-64)); Windows has none, and the kernel turns it off. Frame pointers, a separate base pointer and dynamic realignment decide which register each slot is addressed from ([AArch64FrameLowering.cpp](https://llvm.org/doxygen/AArch64FrameLowering_8cpp_source.html)).
- **Late 2026:** LLVM restricted lifetime markers to `alloca`s and dropped their size argument in 2025 (first shipped in LLVM 22). Clang's work to give call-argument temporaries tight lifetimes landed, was reverted and was being reapplied through early 2026. Rust has a 2026 project goal to pack async futures, which are frames stored in the heap, much more tightly.

---

## ***The Problem***

---

*Frame size is a budget that matters in three places: deep call chains, small fixed stacks, and code size. A compiler that gives every variable its own slot wastes all three.*

A naive code generator gives every local variable, every compiler temporary and every spilled value its own fixed slot for the whole function. That is simple and always correct, and it can be far too big:

- **Inlining multiplies it.** When [[Inlining]] pastes ten callees into one function, their ten buffers all land in one frame. Without sharing, the frame becomes the *sum* of the callees' frames, though at most one of them was ever live at once. Rotem's 2012 LLVM patch gives exactly this as its motivation: allocas that the inliner brings into a larger function can add up to a lot of space ([llvm-commits, Aug 2012](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20120827/149303.html)).
- **Small stacks are hard limits.** A Linux kernel thread has a small fixed stack, so the kernel builds with `-Wframe-larger-than` set by `CONFIG_FRAME_WARN`, and `-Werror` turns an overrun into a failed build. A May 2026 report shows Clang 22.1.5 producing a 2056-byte frame for one AMD display function against a 2048-byte limit ([LKML, May 2026](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2605.1/02507.html)). Embedded systems and green threads have the same problem ([[Static Stack Usage Analysis]], [[Green Threads and Virtual Threads]]).
- **Bad layouts cost code size.** On x86, a slot within 127 bytes of `rsp` or `rbp` can be reached with a one-byte displacement; anything further needs four bytes. A big, rarely used array placed between the stack pointer and the hot variables makes every access to them longer ([D15393](https://reviews.llvm.org/D15393)).
- **Debug builds suffer most.** Without optimization, nothing is shared, so the same program can overflow its stack at `-O0` and not at `-O2`. Swift users reported this as ["uneconomical stack usage in non-optimized builds"](https://forums.swift.org/t/uneconomical-stack-usage-in-non-optimized-builds/39268), and the measurement below shows Clang `-O0` using 2.5 times the frame of `-O2` for a simple function.

The same freedom that makes sharing possible also creates risk: the compiler can only share a slot if it knows exactly when each variable stops being used. Code that keeps a pointer to a variable after its scope ends then reads someone else's data.

---

## ***Foundations***

---

*Three ideas carry the rest: what goes in a frame and who decides its shape, the pipeline that fills it in, and the graph problem underneath slot sharing.*

### What Lives in a Frame

*The ABI fixes where arguments, the return address and saved registers go relative to the caller; the compiler is free to arrange everything else.*

A typical x86-64 System V frame, from higher addresses (the caller) to lower (the current stack pointer):

| Region | Who fixes it | Notes |
|---|---|---|
| Incoming stack arguments | ABI | Above the return address, owned by the caller |
| Return address | Hardware (`call`) | 8 bytes |
| Saved frame pointer | Compiler choice | Only with frame pointers; links frames into a list ([[Stack Unwinding and Exception Tables]]) |
| Callee-saved registers | ABI says which; compiler says where | `rbx`, `rbp`, `r12` to `r15` if the function uses them |
| Locals and spill slots | Compiler | This is where coloring and ordering happen; the [[Stack Protector and Canaries|stack protector]] puts its canary and arrays near the top |
| Dynamic allocations | Run time | `alloca` and VLAs, below fixed locals ([[Dynamic Stack Allocation and Stack Probes]]) |
| Outgoing stack arguments | Compiler | Reserved once for the biggest call, so calls don't push and pop |
| Red zone | ABI | 128 bytes *below* `rsp` that signal handlers won't touch ([Bendersky](https://eli.thegreenplace.net/2011/09/06/stack-frame-layout-on-x86-64)) |

Windows x64 adds a 32-byte "home space" (register parameter area) that every caller reserves just above the return address, which a callee may use to spill its four register arguments or even small locals ([Bendersky](https://eli.thegreenplace.net/2011/09/06/stack-frame-layout-on-x86-64)). AArch64 keeps a **frame record**, the pair of saved `x29` and `x30`, and on Apple platforms `x29` "must always address a valid frame record" ([Apple](https://developer.apple.com/tutorials/data/documentation/xcode/writing-arm64-code-for-apple-platforms.md)).

### Who Decides the Layout

*Frame layout isn't one pass. It is decided in pieces, from the front end's lifetime markers to the final rewrite of every stack reference into a register plus an offset.*

```mermaid
flowchart TD
    A["Front end: allocas + lifetime.start/end"] --> B["SROA / mem2reg: promote scalars to SSA values"]
    B --> C["Inliner: callee allocas move into the caller's entry block"]
    C --> D["Instruction selection: allocas become frame indices"]
    D --> E["StackColoring: merge locals with disjoint lifetimes"]
    E --> F["Register allocation: spills create new frame indices"]
    F --> G["StackSlotColoring: merge spill slots with disjoint live ranges"]
    G --> H["Prologue/epilogue insertion: save registers, order objects, assign offsets"]
    H --> I["Frame index elimination: rewrite to sp/fp/bp + offset"]
```

Most locals never reach a frame at all: [[SSA Form|mem2reg and SROA]] promote any `alloca` whose address doesn't escape into SSA values in registers ([[Escape Analysis]]). What remains are arrays, address-taken variables, and objects too big or too oddly accessed to split. Some targets with short offset ranges run `LocalStackSlotAllocation`, which "assigns local frame indices to stack slots relative to one another" early and adds virtual base registers for objects likely to be out of range of `sp` or `fp` addressing ([LocalStackSlotAllocation.cpp](https://llvm.org/doxygen/LocalStackSlotAllocation_8cpp_source.html)).

### Slot Sharing Is Interval Coloring With Sizes

*Deciding which variables can share memory is the same graph problem as register allocation, except "registers" are unlimited and each variable has a size. That one difference turns an easy problem into an NP-complete one.*

Give each stack object $v$ a size $s(v)$ and a lifetime $I(v)$, the set of program points where it may hold a value that will be read. Two objects **conflict** if their lifetimes overlap. Any valid layout needs at least

$$F \;\ge\; \max_{t} \sum_{v \,:\, t \in I(v)} s(v)$$

*In plain English: at the busiest point in the function, everything alive at that point needs its own bytes, so the frame can't be smaller than that total.*

If every object had the same size, this would be interval-graph coloring, where a greedy sweep is optimal and meets the bound exactly. With different sizes it becomes the **dynamic storage allocation** problem: place rectangles of fixed width (size) and fixed horizontal position (lifetime) as low as possible. It is NP-complete; the best known approximation is within a factor of $2+\varepsilon$ (Buchsbaum et al., 2003), as surveyed by Lamprakos et al., who note the same problem drives static memory planning in [[ML Compilers]] ([TOPLAS 2025](https://arxiv.org/html/2504.04874v1)).

Production compilers use simpler greedy schemes:

| Compiler | What it merges | Lifetime source | Strategy |
|---|---|---|---|
| LLVM `StackColoring` | Whole locals (`alloca`s) | `lifetime.start`/`end` markers plus a dataflow pass | Sort slots largest first, fold each smaller slot into a larger one it doesn't conflict with; placing several small slots at different offsets inside one large slot is listed as future work in the file's header ([StackColoring.cpp](https://llvm.org/doxygen/StackColoring_8cpp_source.html)) |
| LLVM `StackSlotColoring` | Spill slots | Live intervals of spill slots (`LiveStacks`) | Sort by spill weight, give each slot the first color whose intervals don't overlap it ([StackSlotColoring.cpp](https://llvm.org/docs/doxygen/StackSlotColoring_8cpp_source.html)) |
| GCC (`cfgexpand`) | User locals and temporaries | The scope (block) tree, so variables in the same or nested scopes conflict | Sort by size, greedily union each variable into a non-conflicting partition ([Henderson, 2004](https://gcc.gnu.org/pipermail/gcc-patches/2004-September/148551.html)) |

---

## ***How We Got Here***

---

*Stack sharing moved from "scopes tell us" in GCC to "explicit markers tell us" in LLVM, and the recent work is all about making those markers tighter and simpler.*

```mermaid
timeline
    title Stack frame layout and slot sharing
    2003 : AMD64 System V psABI defines the 128-byte red zone
    2004 : Richard Henderson's GCC RFC coalesces stack slots by scope and size
    2012 : Nadav Rotem's StackColoring pass for LLVM, driven by lifetime markers
    2014 : GCC 4.9 documents -fstack-reuse
    2016 : LLVM x86 orders frame objects by use density for shorter encodings
    2019 : rustc overlaps locals in coroutine layouts
    2025 : LLVM limits lifetime markers to allocas and drops their size argument
    2026 : Clang tightens temporaries' lifetimes; Rust goal to pack async futures
```

- **GCC, 2004.** Henderson rewrote `expand_used_vars` so stack locals are collected first and placed later. Lifetimes were approximated by the scope tree, an interference graph recorded conflicts, and variables were packed greedily by size. He wondered whether to skip it at `-O0` because the cost is quadratic in the number of stack variables ([gcc-patches, Sep 2004](https://gcc.gnu.org/pipermail/gcc-patches/2004-September/148551.html)). GCC 4.9's manual already documents `-fstack-reuse` as controlling "stack space reuse for user declared local/auto variables and compiler generated temporaries" ([GCC 4.9.1](https://gcc.gnu.org/onlinedocs/gcc-4.9.1/gcc/Code-Gen-Options.html)).
- **LLVM, 2012.** LLVM IR has no scopes, so the front end marks lifetimes explicitly. Rotem's patch carried the markers through instruction selection as pseudo-instructions and built live intervals for stack slots before register allocation. He chose to merge in codegen because merging `alloca`s in IR could hinder alias analysis, and he warned that the markers don't form clean regions: optimizations can delete them, and a lifetime may start twice or never end ([llvm-commits](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20120827/149303.html)). The pass replaced an inliner hack that had merged allocas directly.
- **Spill slots.** `StackSlotColoring` handles the other source of stack objects, register-allocator spills, and was already in LLVM 3.1. `StackColoring`'s header says plainly that it "is not StackSlotColoring, which optimizes spill slots" ([StackColoring.cpp](https://llvm.org/doxygen/StackColoring_8cpp_source.html)).
- **Ordering, 2016.** Zia Ansari added a target hook, `orderFrameObjects`, and an x86 version that sorts objects by static uses per byte, reporting 1.24% smaller text on SPEC CPU2000 and a 447 KB smaller Chromium DLL ([D15393](https://reviews.llvm.org/D15393)).
- **Lifetime markers, simplified, 2025.** Nikita Popov's July 2025 change allowed `lifetime.start`/`end` only on `alloca`s ([#149310](https://llvm.googlesource.com/llvm-project/+/92c55a315eab455d5fed2625fe0f61f88cb25499)), and an August 2025 follow-up removed their size argument, since the `alloca` already implies the size, and the ability to mark only a prefix of an `alloca` had never been used ([#150248](https://llvm.googlesource.com/llvm-project/+/c23b4fbdbb70f04e637b488416d8e42449bfa1fb)). LLVM 21 branched in mid-July 2025, so the size removal first ships in LLVM 22.

---

## ***How It Works***

---

*The examples below were run on Ubuntu 24.04 with Clang 18.1.3 and GCC 13.3 for x86-64 Linux, plus Clang's AArch64 targets. Ubuntu's GCC enables the stack protector by default, which adds a canary and a few bytes to its frames.*

### Lifetime Markers in LLVM IR

*Clang tells LLVM when each local's storage starts and stops mattering. Everything stack coloring does follows from those markers.*

```c
void use(char *);
void phases(int which) {
    { char parse_buf[512]; use(parse_buf); }
    { char emit_buf[512];  use(emit_buf);  }
    { char log_buf[256];   use(log_buf);   }
}
```

`clang -O2 -S -emit-llvm` (Clang 18):

```llvm
  %2 = alloca [512 x i8], align 16
  %3 = alloca [512 x i8], align 16
  %4 = alloca [256 x i8], align 16
  call void @llvm.lifetime.start.p0(i64 512, ptr nonnull %2)
  call void @use(ptr noundef nonnull %2)
  call void @llvm.lifetime.end.p0(i64 512, ptr nonnull %2)
  call void @llvm.lifetime.start.p0(i64 512, ptr nonnull %3)
  call void @use(ptr noundef nonnull %3)
  call void @llvm.lifetime.end.p0(i64 512, ptr nonnull %3)
  ...
```

All three `alloca`s sit in the entry block, so their *existence* is the whole function. The markers say when their *contents* matter: before `lifetime.start` and after `lifetime.end`, the memory is dead and any read of it gives an undefined value. In LLVM 22 and later the same markers have no size operand, `call void @llvm.lifetime.start.p0(ptr %2)`, and may only point at an `alloca` ([#150248](https://llvm.googlesource.com/llvm-project/+/c23b4fbdbb70f04e637b488416d8e42449bfa1fb)).

`StackColoring` turns the markers into `LIFETIME_START`/`LIFETIME_END` machine pseudo-instructions, runs a dataflow analysis over the CFG to find where each slot may be in use, then merges slots whose ranges never overlap. It treats some slots as **conservative**, skipping the refinement that would start a lifetime at its first real use instead of at its marker: slots with several start or end markers, exception catch objects, and every slot in a function that calls `setjmp`-like functions. It also checks for slots used outside their marked range and drops their ranges rather than miscompile ([StackColoring.cpp](https://llvm.org/doxygen/StackColoring_8cpp_source.html)). See [[Dataflow Analysis]] for the liveness machinery, and [[Stack Unwinding and Exception Tables]] for why `setjmp` and exceptions make control flow hard to follow.

### Three Buffers, Measured

*With coloring, the three buffers share one 512-byte region; without it, they are laid end to end.*

Clang `-O2`:

```asm
phases:
    subq  $520, %rsp
    movq  %rsp, %rdi        ; parse_buf
    callq use@PLT
    movq  %rsp, %rdi        ; emit_buf: same address
    callq use@PLT
    movq  %rsp, %rdi        ; log_buf: same address again
    callq use@PLT
    addq  $520, %rsp
    retq
```

Clang `-O2 -mllvm -no-stack-coloring`:

```asm
phases:
    subq  $1288, %rsp
    leaq  768(%rsp), %rdi   ; parse_buf
    callq use@PLT
    leaq  256(%rsp), %rdi   ; emit_buf
    callq use@PLT
    movq  %rsp, %rdi        ; log_buf
    callq use@PLT
```

Frame sizes reported by `-fstack-usage`:

| Build | Frame (bytes) | Why |
|---|---|---|
| Clang `-O0` | 1304 | No lifetime markers at `-O0` (none in the IR, checked), so nothing is shared |
| Clang `-O1` or `-O2` | 520 | One 512-byte region plus alignment |
| Clang `-O2 -mllvm -no-stack-coloring` | 1288 | 512 + 512 + 256 + alignment |
| GCC `-O0` | 560 | GCC shares by scope even without optimization |
| GCC `-O2` | 544 | Shared, plus the canary |
| GCC `-O2 -fstack-reuse=none` | 1312 | Sum of all three |

The gap between Clang `-O0` and GCC `-O0` is the practical difference between the two designs. GCC's sharing comes from scopes, which exist at every optimization level. Clang's comes from markers it only emits when optimizing, so a Clang debug build of deeply inlined or macro-heavy code can need several times the stack of a release build. (`-Og` does emit the markers: eight of them for this function.)

### When the Program Outlives Its Scope

*Sharing slots turns a common class of latent bugs, reading a local after its scope has ended, into wrong answers. That is why GCC keeps an escape hatch.*

```c
int stale(void) {
    int *p;
    { int a[4] = {1, 1, 1, 1}; p = a; touch(a); }
    { int b[4] = {2, 2, 2, 2}; touch(b); }
    return *p;            /* undefined: a is out of scope */
}
```

| Build | `stale()` returned |
|---|---|
| GCC `-O0` or `-O2` | 2 (`b` reused `a`'s bytes) |
| GCC `-fstack-reuse=none`, either level | 1 |
| Clang `-O0` | 1 (no markers, no sharing) |
| Clang `-O2` | 2 |
| Clang `-O2 -mllvm -no-stack-coloring` | 1 |

The read is undefined behavior either way ([[Undefined Behavior and Compiler Semantics]]); sharing only makes it visible. GCC's manual frames `-fstack-reuse` as exactly this compatibility switch: "Legacy code extending local lifetime is likely to break with the stack reuse optimization." `named_vars` keeps reuse for named locals but not for compiler temporaries, which matters for C++ code that holds a reference to a temporary past the end of its full expression ([GCC docs](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html)). Clang has no such flag (`clang -fstack-reuse=none` is "unknown argument"); the nearest switch is the hidden LLVM option used above. [[Sanitizers|AddressSanitizer]]'s use-after-scope check (`-fsanitize-address-use-after-scope`) exists to catch these reads.

### Spill Slots Get Colored Too

*After register allocation, values that had to go to memory get their own slots, and a second coloring pass packs those.*

A function with two phases of nine live values each, separated by calls, forces spills in both phases:

```c
long phases(long x) {
    long a0=f(x), a1=f(x+1), /* ... */ a8=f(x+8);
    long s = f(a0^a1^/*...*/a8) + a0*a1 + a2*a3 + a4*a5 + a6*a7 + a8;
    long b0=f(s), b1=f(s+1), /* ... */ b8=f(s+8);
    return f(b0^b1^/*...*/b8) + b0*b1 + b2*b3 + b4*b5 + b6*b7 + b8;
}
```

| `llc -O2` | Prologue |
|---|---|
| Default | 6 pushes, then `subq $56, %rsp` |
| `--disable-ssc` (no spill-slot coloring) | 6 pushes, then `subq $88, %rsp` |

The `a` spills and the `b` spills are never live together, so `StackSlotColoring` lets them share slots, saving 32 bytes here. The pass also deletes trivially dead stack traffic it finds while rewriting, such as a store that writes back a value just loaded from the same slot ([StackSlotColoring.cpp](https://llvm.org/docs/doxygen/StackSlotColoring_8cpp_source.html)). Like `StackColoring`, it gives up in functions that call `setjmp`-like functions. Spill placement itself is covered in [[Register Allocation]].

### Ordering Objects for Short Encodings

*Once sizes are fixed, the order of objects still matters, because addressing modes reach near offsets more cheaply than far ones.*

```c
long hot(long n) {
    long a = n, b = n * 3;   /* used often */
    char big[4096];          /* used once */
    use(&a); use(&b); use(big);
    for (int i = 0; i < 8; i++) { a += b; b ^= a; use(&a); use(&b); }
    return a + b;
}
```

| `llc -O2` | `.text` bytes | Typical access to `a` |
|---|---|---|
| Default (`--stack-symbol-ordering=true`) | 397 | `48 89 7c 24 08    mov %rdi,0x8(%rsp)` (5 bytes) |
| `--stack-symbol-ordering=false` | 529 | `48 89 bc 24 10 10 00 00    mov %rdi,0x1010(%rsp)` (8 bytes) |

Without ordering, objects get offsets in declaration order, so the 4 KiB array lands next to `rsp` and pushes `a` and `b` out of the one-byte displacement range. With ordering, x86 sorts by density (static uses divided by size), putting `a` and `b` nearest the stack pointer. The code here shrank by 25%. Ansari's patch reported 0.26% to 3.75% smaller text across SPEC CPU2000 programs, and a reviewer later reported a 10% slowdown on one LLVM test-suite benchmark with LTO, which the review thread leaves unresolved ([D15393](https://reviews.llvm.org/D15393)). AArch64 has its own `orderFrameObjects` (the `llc` option `--aarch64-order-frame-objects`), and the [[Stack Protector and Canaries|stack protector]] imposes its own ordering by putting arrays next to the canary.

### Red Zones

*The red zone is an ABI promise that the bytes just below the stack pointer won't be overwritten asynchronously. Leaf functions can then use stack memory without moving the stack pointer at all.*

```c
long leaf(long i, long v) {
    long t[8] = {0};
    t[i & 7] = v;
    return t[(i + 1) & 7];
}
```

| Target and flags | Frame setup |
|---|---|
| x86-64 Linux, Clang `-O2` | None: the array lives at `-72(%rsp)`, below the stack pointer |
| x86-64, `-mno-red-zone` | `subq $72, %rsp` ... `addq $72, %rsp` |
| AArch64 Linux | `sub sp, sp, #64` (AAPCS64 defines no red zone) |
| arm64 Apple, `-fno-stack-protector` | `sub sp, sp, #64`: Clang 18 doesn't use Apple's red zone by default |
| arm64 Apple, `-mllvm -aarch64-redzone` | None: stores at `[sp, #-64]` |

The System V x86-64 ABI reserves "the 128-byte area beyond the location pointed to by %rsp" so that "leaf functions may use this area for their entire stack frame, rather than adjusting the stack pointer", saving two instructions ([Bendersky](https://eli.thegreenplace.net/2011/09/06/stack-frame-layout-on-x86-64)). Apple's arm64 ABI makes the same 128-byte promise and warns that a recursive function must still build a proper frame ([Apple](https://developer.apple.com/tutorials/data/documentation/xcode/writing-arm64-code-for-apple-platforms.md)). Windows x64 has no red zone ([[Calling Conventions and ABIs]]). Kernels compile with `-mno-red-zone` because an interrupt taken in kernel mode pushes its frame onto the current stack, right where the red zone is (see [[Interrupts and Exceptions]]); Linux had to add it even to its early boot decompressor when that code started handling exceptions for AMD SEV-ES guests ([LKML, Sep 2020](https://lkml.iu.edu/hypermail/linux/kernel/2009.1/03484.html)).

### Frame Pointers, Base Pointers and Realignment

*Every slot is addressed from some register plus a constant. Which register depends on what else the frame contains, and some frames need three.*

LLVM's AArch64 frame lowering documents the full layout, high addresses first: stack arguments, callee-saved registers including the frame record (`x29`, `x30`), callee-saved SVE registers and SVE objects, an area for over-aligned locals, fixed-size locals and spill slots, then variable-sized objects, with `sp` at the bottom ([AArch64FrameLowering.cpp](https://llvm.org/doxygen/AArch64FrameLowering_8cpp_source.html)). The rules it follows apply to every target:

| Frame contains | Needs | Why |
|---|---|---|
| Nothing unusual | Only `sp` | Offsets from `sp` are constant; the frame pointer is optional |
| Locals with more than the ABI's stack alignment (e.g. a 64-byte-aligned AVX-512 buffer) | Frame pointer | The prologue realigns `sp` by masking, so the distance from the caller's frame is unknown; incoming arguments are reached from `fp` |
| Variable-sized objects (`alloca`, VLAs) | Frame pointer | `sp` moves at run time; fixed locals are reached from `fp` |
| Both of the above | Frame pointer **and** base pointer | Arguments from `fp`, realigned fixed locals from the base pointer, dynamic area from `sp`. On AArch64, where the ABI defines no base pointer, LLVM uses `x19` |

Apple keeps the frame record at the top of the callee-saved area because its compact unwind format expects it there; other AArch64 platforms put it at the bottom so SVE objects can be addressed straight from `fp`. For SME code, LLVM can insert **hazard padding** between objects accessed by general-purpose and floating-point instructions, because a streaming coprocessor with its own cache may conflict with the CPU on nearby addresses ([AArch64FrameLowering.cpp](https://llvm.org/doxygen/AArch64FrameLowering_8cpp_source.html)). Whether to keep a frame pointer at all is mostly an unwinding and profiling question, covered in [[Stack Unwinding and Exception Tables]].

### Inlining Sums or Shares Frames

*Inlining moves a callee's stack objects into the caller's frame. Coloring decides whether they add up or overlap.*

Two sequential calls to helpers with 1 KiB buffers cost one buffer after inlining, because the two lifetimes don't overlap; the same inlining with `-fstack-reuse=none` costs two. [[Static Stack Usage Analysis]] measures this pair across Clang and GCC, and shows GCC's inliner refusing growth past `large-stack-frame` (256 bytes) by more than `large-stack-frame-growth` (1000%). Two cases defeat coloring:

- **Calls in a loop or recursion.** An inlined callee's buffer lives in every iteration's frame, so recursion pays for it at every level, even in iterations that never touch it.
- **Lost markers.** If an optimization drops or widens a marker, the slot becomes live for longer than the source says, or for the whole function. Rotem flagged this in 2012, and `StackColoring` still has a conservative mode for it ([StackColoring.cpp](https://llvm.org/doxygen/StackColoring_8cpp_source.html)).

Clang's long-standing gap is temporaries in call arguments: Clang gave them lifetimes as long as the enclosing scope, so a function that passes many large structs by value to calls in sequence used a separate slot for each. Paul Kirth's 2025 to 2026 patch series tightens this, as described under Where It Is Now ([#170517](https://github.com/llvm/llvm-project/pull/170517)).

### Frames That Outlive the Stack - Coroutines

*A stackless coroutine's frame is stored in a heap or parent object across suspension points, so its layout follows the same coloring logic with a different notion of liveness.*

An `async fn` in Rust or a C++20 coroutine is compiled into a state machine whose saved locals form an object (see [[Async Functions Through Trait Objects]]). Any local live across a suspension point must live in that object, and nesting futures nests their objects. rustc's 2019 coroutine layout change overlapped locals that are each saved at only one suspension point, so no two of them are ever needed together; on one real project the reported future sizes fell by about 44%, from 74,216 to 41,608 bytes at the top level ([rust#60187](https://github.com/rust-lang/rust/pull/60187)).

Rust's 2026 project goal "Async Future Memory Optimisation" (owner Ding Xiang Fei) targets the remaining blow-up: locals that live across several suspension points keep their slots for the future's whole life, which leads to unexpected stack overflows when large futures are built on the stack. The plan is a nightly `-Zpack-coroutine-layout` flag, then a more aggressive packing that allows reuse across several suspension points ([Rust goals 2026](https://goals.rust-lang.org/2026/async-future-memory-optimisation.html)).

---

## ***Where It Is Now***

---

*As of December 2026: the IR-level markers are simpler, Clang is tightening temporaries' lifetimes in steps, and the frame-size limits that matter most (kernels, embedded, async) are getting new tooling rather than new algorithms.*

| Area | State | Source |
|---|---|---|
| LLVM lifetime markers | Only on `alloca`s (July 2025) and with no size argument (August 2025, first in LLVM 22) | [#149310](https://llvm.googlesource.com/llvm-project/+/92c55a315eab455d5fed2625fe0f61f88cb25499), [#150248](https://llvm.googlesource.com/llvm-project/+/c23b4fbdbb70f04e637b488416d8e42449bfa1fb) |
| Clang temporaries | "Limit lifetimes of temporaries to the full expression" landed in December 2025 ([5daad5b](https://llvm.googlesource.com/llvm-project/+/5daad5bf45b3c7280f7b06979fb580f70e2c4fd0)), was reverted on December 6, 2025 because it "caused broken compilation for some cases", and a reapply (#175816) was still in review in February 2026. An April 2026 follow-up adds per-call scopes for arguments without destructors, calling the old marking "overly conservative for most programs" | [revert](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20251201/782848.html), [#175816](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20260216/811268.html), [#191019](https://lists.llvm.org/pipermail/llvm-branch-commits/2026-April/090314.html) |
| Linux kernel frame limits | Clang 22 builds still trip `-Wframe-larger-than` in large driver functions (2056 vs 2048 bytes, May 2026). For Rust code, a January 2026 RFC has the klint tool provide `CONFIG_FRAME_WARN`, citing an 8216-byte frame in nova-core | [LKML May 2026](https://lkml.rescloud.iu.edu/hypermail/linux/kernel/2605.1/02507.html), [LKML Jan 2026](https://lkml.iu.edu/2601.3/04265.html) |
| Rust async frames | 2026 project goal to pack coroutine layouts; nightly flag first | [Rust goals](https://goals.rust-lang.org/2026/async-future-memory-optimisation.html) |
| AArch64 SME | Hazard padding and split SVE object areas are LLVM options for streaming-mode frames | [AArch64FrameLowering.cpp](https://llvm.org/doxygen/AArch64FrameLowering_8cpp_source.html) |
| Placement inside one slot | Still future work in LLVM's `StackColoring`: small slots aren't packed side by side inside a larger one | [StackColoring.cpp](https://llvm.org/doxygen/StackColoring_8cpp_source.html) |

I couldn't confirm whether the Clang temporaries reapply landed after February 2026, or which release first carries it.

---

## ***Trade-offs & Open Problems***

---

*Every byte saved by sharing is a byte whose old contents can now show up somewhere else, and every marker that makes sharing possible is a marker an optimization can get wrong.*

- **Debuggability versus size.** Sharing means a debugger may show a dead variable holding another variable's data, and Clang's `-O0` avoids sharing at the cost of much larger frames. `-Og` and Clang's `-fextend-lifetimes`, which Clang enabled at `-Og` in 2025 ([#118026](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20250414/698245.html)), try to keep variables visible for longer while still optimizing, which works directly against stack coloring.
- **Precise markers versus safety.** Tighter lifetimes shrink frames, but every tightening exposes more programs that read locals or temporaries after their lifetime ends. Clang's temporaries change was reverted once for breaking compilation; GCC keeps `-fstack-reuse` for legacy code.
- **Security.** Reusing a slot leaves the previous variable's bytes there until overwritten, so an uninitialized read can leak data from an earlier scope, which matters for code handling secrets ([[Constant-Time Code Generation]]). The stack protector also constrains ordering ([[Stack Protector and Canaries]]).
- **Whole slots versus packing.** Merging whole slots is fast and easy to reason about; true packing is the NP-complete storage allocation problem, and approximations add compile time for usually small wins.
- **Code size versus locality.** Density ordering shortens instructions and usually improves cache behavior, but the D15393 review records at least one benchmark that slowed by more than 10%.
- **Red zone versus everyone else.** The red zone saves two instructions per leaf call but has to be turned off for kernels, some JIT trampolines and instrumentation that writes below `sp`.
- **Interprocedural layout.** Frame sizes are decided one function at a time, while the limit that matters is the deepest path. [[Static Stack Usage Analysis]] measures that path, but compilers rarely use it to steer inlining or layout, Regehr's stack-driven inlining being the classic exception.

---

## ***Resources***

---

*Source code headers are the best documentation here; the GCC manual and two short histories fill in the rest.*

**Primary sources (code and commits)**
- [LLVM `StackColoring.cpp`](https://llvm.org/doxygen/StackColoring_8cpp_source.html): the lifetime rules, conservative slots, merge order and statistics.
- [LLVM `StackSlotColoring.cpp`](https://llvm.org/docs/doxygen/StackSlotColoring_8cpp_source.html): spill-slot coloring and dead stack access removal.
- [LLVM `LocalStackSlotAllocation.cpp`](https://llvm.org/doxygen/LocalStackSlotAllocation_8cpp_source.html): early local layout and virtual base registers.
- [LLVM `AArch64FrameLowering.cpp`](https://llvm.org/doxygen/AArch64FrameLowering_8cpp_source.html): the frame layout comment, base pointer rules, SME hazard padding.
- [Nadav Rotem, "Stack Coloring optimization"](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20120827/149303.html) (Aug 2012): design and caveats of lifetime markers.
- [Richard Henderson, "coalesce stack slots"](https://gcc.gnu.org/pipermail/gcc-patches/2004-September/148551.html) (Sep 2004): GCC's scope-based partitioning.
- [Zia Ansari, D15393](https://reviews.llvm.org/D15393) (2015 to 2016): x86 frame object ordering with code size numbers.
- [Nikita Popov, #149310](https://llvm.googlesource.com/llvm-project/+/92c55a315eab455d5fed2625fe0f61f88cb25499) and [#150248](https://llvm.googlesource.com/llvm-project/+/c23b4fbdbb70f04e637b488416d8e42449bfa1fb) (2025): lifetime markers only on allocas, no size.
- [Paul Kirth, clang #170517](https://github.com/llvm/llvm-project/pull/170517), [revert](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20251201/782848.html), [#191019](https://lists.llvm.org/pipermail/llvm-branch-commits/2026-April/090314.html): tighter lifetimes for temporaries.

**ABIs and manuals**
- [GCC Code Generation Options](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html): `-fstack-reuse` with examples of code it breaks.
- [Apple, "Writing ARM64 code for Apple platforms"](https://developer.apple.com/tutorials/data/documentation/xcode/writing-arm64-code-for-apple-platforms.md): red zone, frame record, `x18`.
- [Eli Bendersky, "Stack frame layout on x86-64"](https://eli.thegreenplace.net/2011/09/06/stack-frame-layout-on-x86-64) (2011): red zone, frame pointer omission and Windows home space.

**Theory and adjacent work**
- [Lamprakos et al., "Futureproof Static Memory Planning"](https://arxiv.org/html/2504.04874v1) (TOPLAS 2025): the dynamic storage allocation problem and its approximations.
- [rust#60187](https://github.com/rust-lang/rust/pull/60187): overlapping locals in coroutine layouts, with measurements.
- [Rust 2026 goal: Async Future Memory Optimisation](https://goals.rust-lang.org/2026/async-future-memory-optimisation.html).

---

## ***Related Notes***

---

*Notes on what fills a frame, what bounds it and what else lives on the stack.*

- [[Register Allocation]]: where spill slots come from, and the interference-graph coloring that stack coloring copies.
- [[Calling Conventions and ABIs]]: who owns which stack bytes, red zones and home space.
- [[Dynamic Stack Allocation and Stack Probes]]: the variable-sized region at the bottom of the frame, and probing large frames.
- [[Static Stack Usage Analysis]]: turning per-function frame sizes into a whole-program bound, and inlining's effect on it.
- [[Stack Protector and Canaries]]: the canary slot and the layout rules it imposes.
- [[Stack Unwinding and Exception Tables]]: frame pointers, CFA rules and why layouts must be describable.
- [[Inlining]]: the main reason frames grow, and GCC's stack-frame growth limits.
- [[Escape Analysis]] and [[SSA Form]]: why most locals never reach the frame.
- [[Async Functions Through Trait Objects]]: async state machines as frames stored outside the stack.
- [[Safepoints and Stack Maps]]: describing frame slots to a garbage collector.
- [[Undefined Behavior and Compiler Semantics]]: why reading a dead local is allowed to return anything.
- [[Sanitizers]]: use-after-scope detection built on the same lifetime markers.
- [[Worst-Case Execution Time Analysis]]: the other budget embedded systems check statically.
