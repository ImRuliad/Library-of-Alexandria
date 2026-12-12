---
tags:
  - compilers
  - backends
  - code-generation
  - stack
  - alloca
  - vla
  - stack-probes
  - stack-clash
  - security-hardening
  - llvm
  - gcc
  - rust
  - windows
status: complete
sources:
  - https://man7.org/linux/man-pages/man3/alloca.3.html
  - https://www.open-std.org/jtc1/sc22/WG14/www/docs/n2778.pdf
  - https://en.wikipedia.org/wiki/C23_(C_standard_revision)
  - https://www.qualys.com/2017/06/19/stack-clash/stack-clash.txt
  - https://kunit.googlesource.com/linux/+/1be7107fbe18eed3e319a6c3e83c78254b693acb%5E%21
  - https://developers.redhat.com/blog/2019/04/30/stack-clash-mitigation-in-gcc-why-fstack-check-is-not-the-answer/
  - https://developers.redhat.com/blog/2020/05/22/stack-clash-mitigation-in-gcc-part-3
  - https://www.phoronix.com/news/LLVM-Stack-Clash-Protection-20
  - https://developer.arm.com/community/arm-community-blogs/b/tools-software-ides-blog/posts/p2-whats-new-in-llvm-18
  - https://llvm.googlesource.com/llvm-project/+/708a478d6739aea20a8834cea45490f05b07ca10
  - https://llvm.googlesource.com/llvm-project.git/+/refs/heads/main/clang/test/CodeGen/stack-clash-protection.c
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20260330/1892480.html
  - https://releases.llvm.org/23.1.0/docs/ReleaseNotes.html
  - https://bugzilla.redhat.com/show_bug.cgi?id=2242327
  - https://gcc.gnu.org/pipermail/gcc-patches/2024-July/658580.html
  - https://devblogs.microsoft.com/oldnewthing/20260311-00/?p=112134
  - https://devblogs.microsoft.com/oldnewthing/20260312-00/?p=112136
  - https://devblogs.microsoft.com/oldnewthing/20260319-00/?p=112152
  - https://devblogs.microsoft.com/oldnewthing/20260320-00/?p=112154
  - https://nullprogram.com/blog/2024/02/05
  - https://docs.rs/crate/compiler_builtins/latest/source/src/probestack.rs
  - https://rust.googlesource.com/rust/+/HEAD/tests/assembly-llvm/stack-probes.rs
  - https://github.com/rust-lang/rust/pull/27338
  - https://github.com/rust-lang/rust/pull/142911
  - https://mail-archive.com/rust-dev@mozilla.org/msg06296.html
  - https://gnu.googlesource.com/gcc/+/2cd99677eca681bc7f2f5df076740586139d4e58/libgcc/generic-morestack.c
  - https://lkml.indiana.edu/hypermail/linux/kernel/1810.3/02834.html
  - https://linux.slashdot.org/story/18/10/29/1935253
  - https://docs.adacore.com/gnat_ugx-docs/html/gnat_ugx/gnat_ugx/the_stacks.html
  - https://forums.swift.org/t/accepted-with-modifications-se-0322-temporary-uninitialized-buffers/52532
  - https://forums.swift.org/t/pitch-add-withtemporaryallocation-using-output-raw-span/84923
created: 2026-12-11
updated: 2026-12-11
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Stack Is Reserved, Then Committed on Touch|The Stack Is Reserved, Then Committed on Touch]]
    - [[#Three Ways to Ask for Runtime-Sized Stack Memory|Three Ways to Ask for Runtime-Sized Stack Memory]]
    - [[#Function Lifetime Versus Block Lifetime|Function Lifetime Versus Block Lifetime]]
    - [[#The Probing Invariant|The Probing Invariant]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#alloca and VLAs in LLVM IR|alloca and VLAs in LLVM IR]]
    - [[#Inlining a Function That Calls alloca|Inlining a Function That Calls alloca]]
    - [[#Stack Clash, Reproduced|Stack Clash, Reproduced]]
    - [[#Inline Probes on Linux - x86-64 and AArch64|Inline Probes on Linux - x86-64 and AArch64]]
    - [[#Implicit Probes and the Caller Contract|Implicit Probes and the Caller Contract]]
    - [[#Windows - chkstk on Three Architectures|Windows - chkstk on Three Architectures]]
    - [[#Rust - From probestack to Inline Probes|Rust - From probestack to Inline Probes]]
    - [[#Split Stacks and morestack|Split Stacks and morestack]]
    - [[#Second Stacks and Stack-First Buffers - Ada and Swift|Second Stacks and Stack-First Buffers - Ada and Swift]]
    - [[#What Probes Cost|What Probes Cost]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Allocating stack memory whose size is only known at run time (`alloca`, C99 variable-length arrays) is the cheapest allocation there is, a single subtraction from the stack pointer. It is also the easiest way to move the stack pointer past the one unmapped page that is supposed to catch overflows, so compilers now "probe" every page they allocate.*

- **What it is.** `alloca(n)` and `char buf[n]` both lower to "subtract `n` from `sp`". No free list, no lock, and the memory disappears when the function (for `alloca`) or the block (for a VLA) ends.
- **Why it's dangerous.** The OS catches stack overflow with an unmapped **guard** region below the stack. In 2017 Linux had a 4 KiB guard page, and Qualys showed that any allocation larger than the gap can **jump** it and land in the heap or a library, turning overflow into memory corruption: the **Stack Clash** ([Qualys](https://www.qualys.com/2017/06/19/stack-clash/stack-clash.txt)). The demo below reproduces it on Linux 6.18 in 30 lines.
- **The compiler fix.** `-fstack-clash-protection` (GCC 8, LLVM 11 for x86, LLVM 18 for AArch64) allocates at most one page at a time and touches each page as it goes, so the first access past the stack always lands in the guard. Windows compilers have long done the same with `_chkstk` (its x86 convention dates back to the 8086), for a different reason: Windows stacks commit one page at a time behind a single guard page ([Chen, Mar 2026](https://devblogs.microsoft.com/oldnewthing/20260311-00/?p=112134)).
- **The kernel fix.** Linux raised the gap to 1 MiB (256 pages) in June 2017, explicitly as a mitigation, "not a complete fix" ([commit 1be7107fbe18](https://kunit.googlesource.com/linux/+/1be7107fbe18eed3e319a6c3e83c78254b693acb%5E%21)).
- **The language fix.** Remove the feature: the Linux kernel went VLA-free in 4.20 (2018), C23 keeps automatic VLAs optional, Rust removed `unsized_locals` in 1.89 (2025). What remains are explicit, bounded designs: Ada's separate **secondary stack**, Swift's stack-first `withUnsafeTemporaryAllocation`, and green-thread runtimes that check the stack bound in every prologue ([[Green Threads and Virtual Threads]]).
- **Late 2026:** probes are on by default in major Linux distributions (this note's Ubuntu 24.04 GCC 13.3 reports `-fstack-clash-protection [enabled]`), rustc emits inline probes on x86-64, AArch64, POWER and s390x Linux, and LLVM 23 added Hexagon. RISC-V got LLVM support in December 2024 and GCC support work in 2024 after Fedora had to turn the flag off on riscv64.

---

## ***The Problem***

---

*Three facts collide: a thread's stack has a hard bottom, the only thing marking it is unmapped memory, and code that subtracts a large number from `sp` never touches the memory in between.*

A thread's stack is a contiguous range of addresses that grows downward. Below its lowest mapped page, something else may be mapped: the heap, a shared library, another thread's stack, an `mmap` region. The OS leaves an unmapped gap between them, so that a stack that grows too far faults instead of overwriting its neighbour.

That only works if the stack grows *gradually*. A fixed frame of a few hundred bytes moves `sp` by less than a page, and the next push or store touches the gap. But:

| Code | What `sp` does | What gets touched |
|---|---|---|
| `char buf[256];` | Moves 256 bytes | The next store, inside or just below the old stack |
| `char buf[65536];` | Moves 64 KiB in one `sub` | Only what the function later writes, maybe the low end |
| `char buf[n];` or `alloca(n)` with `n` from input | Moves by whatever the input says | Whatever the function writes, often only a few bytes |

If `n` is larger than the gap and the code writes near the new `sp`, the write lands in whatever is mapped below. Nothing faults. Qualys found exactly this pattern in glibc, Exim, sudo, `ld.so` and `su` on Linux, plus OpenBSD and Solaris programs, and turned it into local root exploits ([Qualys, Jun 2017](https://www.qualys.com/2017/06/19/stack-clash/stack-clash.txt)). The kernel commit that answered it notes that "glibc uses as large as 64kB alloca() in many commonly used functions" ([1be7107fbe18](https://kunit.googlesource.com/linux/+/1be7107fbe18eed3e319a6c3e83c78254b693acb%5E%21)), so even a 64 KiB guard was too small.

The same mechanism has a non-security side. A program that blows its stack with a large VLA should crash with a clean stack overflow, not corrupt its heap and fail an hour later. And on Windows, where stacks commit memory lazily behind a single guard page, a frame that skips the guard is "simply an invalid memory access, and the process would crash" even when plenty of reserved stack remains ([Chen](https://devblogs.microsoft.com/oldnewthing/20260311-00/?p=112134)).

---

## ***Foundations***

---

*Four ideas carry the rest: how an OS hands out stack memory, the language features that allocate on it at run time, how long that memory lives, and the one rule a probing compiler has to keep.*

### The Stack Is Reserved, Then Committed on Touch

*Both Linux and Windows reserve a stack's address range up front and back it with memory only when it's touched. The guard is what makes "touched" detectable.*

| | Linux main thread | Windows thread |
|---|---|---|
| Size limit | `RLIMIT_STACK` (commonly 8 MiB; `ulimit -s` printed 8192 here) | Reserve size from the PE header or `CreateThread` |
| How it grows | A fault just below the stack VMA extends it, if within the limit | Touching the single guard page commits it and moves the guard down |
| What stops it | A **guard gap**: the kernel refuses to grow the stack within `stack_guard_gap` of another mapping (1 MiB by default since 2017) | Reaching the end of the reserve |
| What a skip does | Writes into whatever is mapped below the gap | Faults on uncommitted reserve, crashing even if space remains |

Windows: "The system maintains only one guard page, namely the page that is just below the allocated portion of the stack", and when touched, "the system converts it to a committed page, updates the stack limit" ([Chen](https://devblogs.microsoft.com/oldnewthing/20260311-00/?p=112134)). That is why Windows compilers have *always* probed: the first touch past the committed region must be the guard page, so stack memory has to be touched in order. Linux didn't need ordered touches for correctness, only for safety, which is why probing there only arrived after 2017. See [[Virtual Memory and Paging]] for demand paging itself.

### Three Ways to Ask for Runtime-Sized Stack Memory

*All three end up as the same instruction, a variable subtraction from `sp`; they differ in who sees the size and how long the memory lives.*

| Feature | Language | Size known at | Freed at | Status |
|---|---|---|---|---|
| `alloca(n)` | C (not ISO; glibc, MSVC `_alloca`) | Run time | Function return | Non-standard; "If the allocation causes stack overflow, program behavior is undefined" ([man alloca(3)](https://man7.org/linux/man-pages/man3/alloca.3.html)) |
| VLA `T a[n]` | C99; optional in C11 onward | Run time | End of enclosing block | C23 makes variably modified *types* mandatory but keeps automatic VLAs optional ([N2778](https://www.open-std.org/jtc1/sc22/WG14/www/docs/n2778.pdf), [C23](https://en.wikipedia.org/wiki/C23_(C_standard_revision))) |
| Compiler-introduced dynamic allocas | Swift generics, Rust's old unsized locals | Run time, from type metadata | Scope end | Swift uses them for values of unknown size ([[Swift Witness Tables and Resilience]]); Rust removed its locals form in 1.89 ([[Unsized Return Values and In-Place Initialization]]) |

N2778's reasoning for the C23 split is worth keeping: a *type* like `double (*x)[n]` costs nothing and lets compilers check bounds, while a VLA object on the stack has "higher implementation overhead and security concerns", so the second stays optional (signalled by `__STDC_NO_VLA__`) ([Uecker, N2778, 2021](https://www.open-std.org/jtc1/sc22/WG14/www/docs/n2778.pdf)).

### Function Lifetime Versus Block Lifetime

*The one semantic difference between `alloca` and a VLA decides whether a loop's stack use is the largest request or the sum of all of them.*

For a loop that runs $k$ times requesting sizes $s_1, \dots, s_k$:

$$\text{peak}_{\text{alloca}} = F + \sum_{i=1}^{k} s_i \qquad\qquad \text{peak}_{\text{VLA}} = F + \max_{i} s_i$$

where $F$ is the fixed frame. *In plain English: `alloca` memory is only released when the function returns, so a loop keeps stacking allocations on top of each other; a VLA is released at the end of each iteration, so only the biggest one counts.* The IR in [[#alloca and VLAs in LLVM IR|the first demo]] shows the mechanism: the VLA's block is bracketed by `stacksave`/`stackrestore`, the `alloca`'s is not.

### The Probing Invariant

*Every stack-clash implementation enforces the same three rules; the rest is engineering to make them cheap.*

Red Hat's statement of the design behind GCC's `-fstack-clash-protection` ([part 3, 2020](https://developers.redhat.com/blog/2020/05/22/stack-clash-mitigation-in-gcc-part-3)):

1. "No single allocation can be greater than a page." Larger requests are split into page-sized steps.
2. "As pages are allocated, emit instructions to probe them."
3. Sub-page allocations with no probe between them must not add up to more than a page.

Arm's description of LLVM 18's AArch64 version adds the ordering: probes access the stack "in decreasing address order", and the stack pointer stays above or inside the guard area at all times ([Arm, LLVM 18](https://developer.arm.com/community/arm-community-blogs/b/tools-software-ides-blog/posts/p2-whats-new-in-llvm-18)). With guard size $G$ and a probe interval $P \le G$, a frame of $S$ bytes needs

$$n_{\text{probes}} = \left\lceil \frac{S}{P} \right\rceil$$

touches. *In plain English: one touch per page, so a 1 MiB frame with 4 KiB pages costs 256 probes* (the figure nullprogram gives for Windows, [2024](https://nullprogram.com/blog/2024/02/05)). Because each touch is at most one page below the last one, the first touch beyond the stack must hit the guard, however small the guard is. That is why probing works with a 4 KiB guard where a bigger gap alone does not.

---

## ***How We Got Here***

---

*Windows compilers probed long before Unix ones because Windows stacks demanded it; Unix compilers ignored the problem until a 2017 exploit wave, then built a better probe in about a year. Meanwhile languages slowly backed away from implicit stack allocation.*

```mermaid
timeline
    title Dynamic stack allocation and probing
    1980s : The x86 stack-check helper's calling convention starts on the 16-bit 8086 (Windows x86-32 _chkstk keeps it)
    1999 : C99 adds variable-length arrays
    2011 : C11 makes VLAs optional (__STDC_NO_VLA__)
    2013 : Rust abandons segmented stacks ("rely on the OS and MMU")
    2014 : Go 1.3 replaces segmented stacks with copying stacks
    2015 : Rust 1.4 drops morestack, relies on guard pages and probes
    2017 : Qualys Stack Clash (June 19) · Linux 1 MiB guard gap the same day · Rust adds __rust_probestack
    2018 : GCC 8 ships -fstack-clash-protection (x86, POWER, Z, AArch64) · Linux 4.20 is VLA-free
    2020 : LLVM 11 adds x86 stack clash protection after reverts
    2023 : Fedora disables the flag on riscv64 because GCC has no RISC-V back-end support
    2024 : LLVM 18 AArch64 probes · RISC-V GCC patches · LLVM RISC-V support (Dec)
    2025 : Rust 1.89 removes unsized_locals and rejects dynamic allocas
    2026 : LLVM 23 adds Hexagon inline probes · Raymond Chen's chkstk retrospective series
```

- **Windows, always.** The x86-32 `_chkstk` convention "dates back to the 16-bit 8086" ([Chen, x86-32](https://devblogs.microsoft.com/oldnewthing/20260312-00/?p=112136)), because Windows-family stacks commit one page at a time.
- **Unix, "just map more".** Segmented stacks (GCC split stacks, early Go and Rust) solved small stacks for green threads, not overflow safety. Rust gave them up in November 2013: a stack boundary in a hot loop caused "unpredictable and severe drops in performance", FFI needed stack switches, and "switching stacks has a cost" ([Anderson, rust-dev](https://mail-archive.com/rust-dev@mozilla.org/msg06296.html)). Rust 1.4 (October 2015) stopped using `morestack` and moved to "guard pages and stack probes (though stack probes are not yet implemented on any platform but Windows)" ([PR #27338](https://github.com/rust-lang/rust/pull/27338), RELEASES.md).
- **The 2017 break.** Qualys published on June 19, 2017; Hugh Dickins's commit raising the gap is dated the same day. Qualys recommended a 1 MiB gap as a short-term fix and recompiling userland with `-fstack-check` as the long-term one ([Qualys](https://www.qualys.com/2017/06/19/stack-clash/stack-clash.txt)).
- **Why not `-fstack-check`.** It already existed, for Ada. Red Hat's analysis of why it was the wrong tool: it was designed for whole programs compiled with it, so functions "can skip the first 1-3 pages when they probe"; on some targets it allocates first and probes after, so a signal in between runs on a stack pointing into the heap; "The probes do not touch every allocated page"; and its probes write beyond the stack, which breaks Valgrind ([Red Hat, 2019](https://developers.redhat.com/blog/2019/04/30/stack-clash-mitigation-in-gcc-why-fstack-check-is-not-the-answer/)). Jeff Law's team wrote a new option instead.
- **Spreading it.** GCC 8 covered x86, POWER, Z and AArch64; Fedora 27 and later enable it by default; RHEL 8 builds the whole distribution with it ([Red Hat part 3](https://developers.redhat.com/blog/2020/05/22/stack-clash-mitigation-in-gcc-part-3)). LLVM's x86 version was merged and reverted more than once in early 2020 for breaking macOS, Windows and Arm builds ([Phoronix, Feb 2020](https://www.phoronix.com/news/LLVM-Stack-Clash-Protection-20)) before landing in LLVM 11.
- **Removing the feature instead.** Linux 4.20 globally enabled `-Wvla` once "the last few trees with their VLA removals have landed" ([Kees Cook, Oct 2018](https://lkml.indiana.edu/hypermail/linux/kernel/1810.3/02834.html)); the reasons reported were stack security, small run-time overhead and Clang's lack of VLAs-in-structs ([Slashdot/Phoronix](https://linux.slashdot.org/story/18/10/29/1935253)).

---

## ***How It Works***

---

*From IR to assembly: how the two C features lower, how inlining keeps their lifetimes honest, a real stack clash and the probes that stop it, the Windows helpers, Rust's path, split stacks, and two runtimes that keep dynamic sizes off the main stack.*

### alloca and VLAs in LLVM IR

*Both become an `alloca` instruction with a runtime operand. The VLA also gets `stacksave` and `stackrestore` around its block, which is the whole difference in lifetime.*

```c
void use(char *, unsigned long);
void with_vla(unsigned long n) {
    for (int i = 0; i < 4; i++) {
        char buf[n];          /* freed at the end of each iteration */
        use(buf, n);
    }
}
void with_alloca(unsigned long n) {
    for (int i = 0; i < 4; i++) {
        char *buf = __builtin_alloca(n);  /* lives until return */
        use(buf, n);
    }
}
```

`clang -O1 -fno-unroll-loops -S -emit-llvm` (Clang 18.1.3, run December 11, 2026), loop bodies:

```llvm
; with_vla
  %5 = call ptr @llvm.stacksave.p0()
  %6 = alloca i8, i64 %0, align 16
  call void @use(ptr noundef nonnull %6, i64 noundef %0)
  call void @llvm.stackrestore.p0(ptr %5)

; with_alloca
  %5 = alloca i8, i64 %0, align 16
  call void @use(ptr noundef nonnull %5, i64 noundef %0)
```

Reading it: `stacksave` records `sp`, the `alloca` subtracts `n`, and `stackrestore` puts `sp` back, so each iteration reuses the same memory. The `alloca` version has no restore: four iterations take $4n$ bytes. Two consequences for the rest of the compiler:

- **No promotion to registers.** `mem2reg` and SROA only promote *static* allocas, ones with a constant size in the entry block ([[SSA Form]], [[Escape Analysis]]). A dynamic alloca stays in memory, and the function needs a frame pointer to address its fixed slots, because `sp` moves by an unknown amount (the `pushq %rbp; movq %rsp, %rbp` in the x86 `vla` output below).
- **[[Stack Frame Layout and Slot Coloring|Frame layout]] is split.** Fixed slots are addressed from the frame pointer, dynamic space from `sp`. Unwinders must restore `sp` from the frame pointer, which is why the CFI for such functions uses `%rbp` ([[Stack Unwinding and Exception Tables]]).

### Inlining a Function That Calls alloca

*Inlining would turn a function-lifetime `alloca` into a caller-lifetime one and grow the caller's stack in a loop. LLVM either declines or adds a `stacksave`/`stackrestore` pair to keep the original lifetime.*

```c
static inline void helper(unsigned long n) { char *p = __builtin_alloca(n); use(p, n); }
void caller(unsigned long n) { for (int i = 0; i < 1000; i++) helper(n); }
```

At `clang -O2`, `helper` was **not** inlined: the loop body is `tail call fastcc void @helper(i64 noundef %0)`. With `__attribute__((always_inline))` the inliner wraps the inlined body:

```llvm
  %5 = call ptr @llvm.stacksave.p0()
  %6 = alloca i8, i64 %0, align 16
  call void @use(ptr noundef nonnull %6, i64 noundef %0)
  call void @llvm.stackrestore.p0(ptr %5)
```

*Plain English: when inlined, the callee's dynamic allocation is freed where the callee would have returned, so `caller` still uses only $n$ bytes, not $1000n$.* This is also why outlining passes refuse to move `alloca` into a new function unless asked ([[Partial Inlining and Function Outlining]]), and why [[Inlining]] heuristics treat dynamic allocas as a cost.

### Stack Clash, Reproduced

*Thirty lines of C put a "heap" mapping 2 MiB below the stack, beyond Linux's 1 MiB guard gap, and use a VLA to write into it with no fault. The same code compiled with probes dies on the guard instead.*

The program reads `/proc/self/maps` to find the stack, maps 1 MiB at `stack_low - 3 MiB` with `MAP_FIXED_NOREPLACE`, fills it with `'H'`, then calls:

```c
__attribute__((noinline)) static void victim(unsigned long n) {
    char buf[n];                 /* VLA sized by "attacker" input */
    memset(buf, 'X', 64);        /* writes only the lowest 64 bytes */
    __asm__ volatile("" :: "r"(buf) : "memory");
}
```

with `n` chosen so that `buf` starts in the middle of the mapping, and a `SIGSEGV` handler on a `sigaltstack` ([[Signals and IPC]]). Run December 11, 2026 on Linux 6.18, `ulimit -s` 8192, GCC 13.3 and Clang 18.1.3:

```text
== gcc -O1 -fno-stack-clash-protection
no fault: the VLA jumped the guard gap and overwrote heap at offset 524256
== gcc -O1 -fstack-clash-protection
SIGSEGV: a probe hit the guard gap
== clang -O1 -fno-stack-clash-protection
no fault: the VLA jumped the guard gap and overwrote heap at offset 524256
== clang -O1 -fstack-clash-protection
SIGSEGV: a probe hit the guard gap
```

Reading it: without probes, `sp` moves about 2.5 MiB in one instruction and the `memset` writes into the mapping, 32 bytes short of its midpoint (`524256` = 512 KiB − 32). With probes, the code walks down a page at a time; the kernel grows the stack until the next page would be within 1 MiB of the mapping, refuses, and the probe faults. That is Qualys's "clash, run, jump, smash" with the jump step taken away.

```mermaid
flowchart TB
    subgraph noProbe["No probes: one sub"]
        A1["stack (grows down)"] --> A2["guard gap, 1 MiB, unmapped"]
        A2 --> A3["mapping below: write lands here"]
        A1 -. "sp -= n jumps over the gap" .-> A3
    end
    subgraph withProbe["With probes: one page per step"]
        B1["stack"] --> B2["page touched, stack grows"]
        B2 --> B3["next page is inside the gap: SIGSEGV"]
    end
```

### Inline Probes on Linux - x86-64 and AArch64

*Two shapes: a fixed frame gets a "subtract a page, touch it, repeat" loop in the prologue; a VLA gets the same loop sized at run time. GCC and Clang emit nearly identical code.*

```c
void big_frame(void) { char buf[65536]; use(buf, sizeof buf); }
void vla(unsigned long n) { char buf[n]; use(buf, n); }
```

`clang -O2` (x86-64), without and with `-fstack-clash-protection`:

```asm
# big_frame, no protection
	subq	$65544, %rsp
	movq	%rsp, %rdi
	...
# big_frame, -fstack-clash-protection
	movq	%rsp, %r11
	subq	$65536, %r11
.LBB0_1:
	subq	$4096, %rsp
	movq	$0, (%rsp)          # probe: touch the new page
	cmpq	%r11, %rsp
	jne	.LBB0_1
	subq	$8, %rsp
```

The VLA version computes the target `sp` into `%rdi`, then:

```asm
.LBB1_2:
	xorq	$0, (%rsp)          # probe without changing the value
	subq	$4096, %rsp
	cmpq	%rsp, %rdi
	jl	.LBB1_2
.LBB1_3:
	movq	%rdi, %rsp
```

GCC 13.3 uses `orq $0, (%rsp)` for the probe (an OR with zero writes back the same value, so the page is touched for writing without changing data) and handles the sub-page remainder of a VLA separately: it probes whole pages in a loop, then subtracts the remainder and probes its top with `orq $0, -8(%rsp,%rdx)`.

AArch64, `clang --target=aarch64-linux-gnu -O2 -fstack-clash-protection`:

```asm
	stp	x29, x30, [sp, #-32]!     # entry store also counts as a probe
	sub	x9, sp, #16, lsl #12      # target = sp - 65536
.LBB0_1:
	sub	sp, sp, #1, lsl #12       # one page
	cmp	sp, x9
	str	xzr, [sp]                 # probe
	b.ne	.LBB0_1
```

In IR the request is just a function attribute. Clang's own test checks that `-fstack-clash-protection -mstack-probe-size=8192` produces `"probe-stack"="inline-asm"` and `"stack-probe-size"="8192"` on large frames, VLAs and `__builtin_alloca` alike, for x86-64, s390x, POWER (both endians), AArch64 and LoongArch ([stack-clash-protection.c](https://llvm.googlesource.com/llvm-project.git/+/refs/heads/main/clang/test/CodeGen/stack-clash-protection.c)). Each back end's frame lowering then expands the attribute into a loop like the ones above.

### Implicit Probes and the Caller Contract

*A probe on every page would be expensive if counted naively. In practice the ABI already touches the stack at known points, and the compiler counts those touches.*

Red Hat lists the free probes: the x86 `call` pushing the return address, ABIs that store a back-chain pointer at `*sp` atomically with the allocation (POWER), callee register saves into caller-provided space, and register pushes at function entry. With them, "less than 2% of the functions in glibc require explicit probing in their prologues" on x86 and POWER, and frames under a page need none ([part 3](https://developers.redhat.com/blog/2020/05/22/stack-clash-mitigation-in-gcc-part-3)).

The contract has two sides:

| Side | Must guarantee |
|---|---|
| **Caller** | When it calls, the most recent probe is close enough to `sp` that the callee's unprobed bytes plus the caller's can't exceed the guard |
| **Callee** | It may allocate up to the agreed unprobed amount without probing; anything more is probed page by page |

On x86 the `call` instruction itself writes at `sp`, so every callee starts with a fresh probe. AArch64's `bl` writes the return address to `x30`, not memory, so there's no free probe at a call; that's why the AArch64 output above probes inside the loop rather than relying on the call. Mixing protected and unprotected code weakens the guarantee for the protected code, which is why the Red Hat team built a scanner that checks objects, executables and shared libraries for violations ([part 3](https://developers.redhat.com/blog/2020/05/22/stack-clash-mitigation-in-gcc-part-3)).

### Windows - chkstk on Three Architectures

*Windows compilers call a helper for any frame over a page. Its calling convention changed with each architecture, and only on x86-32 does it move the stack pointer itself.*

Clang 18 output for the same `big_frame`:

```asm
; x86_64-pc-windows-msvc
	movl	$65576, %eax        ; frame size in bytes
	callq	__chkstk            ; probe, don't move rsp
	subq	%rax, %rsp

; aarch64-pc-windows-msvc
	mov	x15, #4096          ; frame size in 16-byte units: 4096 * 16 = 65536
	bl	__chkstk
	sub	sp, sp, x15, lsl #4
```

| Architecture | Size passed in | Moves `sp`? | Notes |
|---|---|---|---|
| x86-32 `_chkstk` | `eax`, bytes | **Yes**: it "touched each page of the stack, adjusted the stack pointer, and then returned *with the adjusted stack pointer*" | A "callee-dirty" convention that "returns with *more* stack than it started" ([Chen, x86-32](https://devblogs.microsoft.com/oldnewthing/20260312-00/?p=112136)) |
| x64 `__chkstk` | `rax`, bytes | No: "stack has been validated (but not adjusted)" | Preserves `r10`/`r11`; the msvcrt copy probes by reading, the ucrtbase copy by writing; leaving the adjustment to the caller "preserves compliance with shadow stacks" ([Chen, x64](https://devblogs.microsoft.com/oldnewthing/20260319-00/?p=112152)) |
| ARM64 `__chkstk` | `x15`, 16-byte "paragraphs" | No | Clobbers `x16`, `x17`; probes with `ldr xzr, [x17]` one page at a time ([Chen, arm64](https://devblogs.microsoft.com/oldnewthing/20260320-00/?p=112154)) |

MinGW's libgcc provides `___chkstk_ms` with the same x64 semantics. nullprogram's 2024 replacement reads the committed-stack limit from the Thread Information Block (`gs:0x10`) and skips the loop when no new page needs committing; the measured gain was "tiny" ([nullprogram](https://nullprogram.com/blog/2024/02/05)). The shadow-stack remark connects to [[Control-Flow Integrity and Shadow Stacks]]: a helper that returns with a different `sp` than it was called with is awkward when the CPU checks returns against a second stack.

### Rust - From probestack to Inline Probes

*Safe Rust must not turn a stack overflow into memory corruption, so Rust has probed on Linux since about 2017, when its `probestack` helper was written. It started with that out-of-line helper and moved to LLVM's inline loop.*

`compiler_builtins` still defines `__rust_probestack` for x86 and x86-64 (not Windows, which has its own helpers). Its comment: it "is called in the prologue of functions whose stack size is larger than the guard page, for example larger than 4096 bytes on x86", with the frame size in `%rax` ([probestack.rs](https://docs.rs/crate/compiler_builtins/latest/source/src/probestack.rs)). Today's compiler doesn't call it on mainstream targets. The rustc test suite asserts `CHECK-NOT: __rust_probestack` and checks that `sp` moves by 4096 at a time on x86-64, i686 and AArch64 ([stack-probes.rs](https://rust.googlesource.com/rust/+/HEAD/tests/assembly-llvm/stack-probes.rs)).

`rustc 1.97 -O` on a 64 KiB local array (x86-64, Intel syntax):

```asm
	mov	r11, rsp
	sub	r11, 65536
.LBB0_1:
	sub	rsp, 4096
	mov	qword ptr [rsp], 0
	cmp	rsp, r11
	jne	.LBB0_1
```

The LLVM IR carries `"probe-stack"="inline-asm"`, the same attribute Clang emits. The target specs of rustc 1.102.0-nightly (December 11, 2026) list `"stack-probes":{"kind":"inline"}` for x86-64, AArch64, POWER 64 LE and s390x Linux; the `riscv64gc-unknown-linux-gnu` spec has no `stack-probes` entry, and the Windows MSVC target relies on `__chkstk`. Rust's removal of dynamic allocas in 2025 ([PR #142911](https://github.com/rust-lang/rust/pull/142911)) means only fixed frames need probing in safe Rust; see [[Unsized Return Values and In-Place Initialization]].

### Split Stacks and morestack

*Split stacks answer a different question, "how do I make stacks small", but use the same prologue position: compare `sp` with a limit, and call the runtime if it's too low.*

`gcc -O2 -fsplit-stack` on `big_frame` (this GCC also has stack clash protection on by default, so both appear):

```asm
big_frame:
	leaq	-65544(%rsp), %r11
	cmpq	%fs:112, %r11       ; stack limit kept in the thread control block
	jb	.L5                 ; not enough room: get a new segment
.L2:
	... probe loop as before ...
.L5:
	movl	$65544, %r10d       ; bytes needed
	xorl	%r11d, %r11d        ; bytes of stack arguments to copy
	call	__morestack
	ret
	jmp	.L2
```

`__morestack` hands off to libgcc's `__generic_morestack`, which is "responsible for allocating a new stack segment and for copying a parameter block from the old stack"; the function body then runs on the new segment. On return, libgcc doesn't free the segment: "We don't actually release the stack segment, we just move back to the previous one", so a later overflow can reuse it ([generic-morestack.c](https://gnu.googlesource.com/gcc/+/2cd99677eca681bc7f2f5df076740586139d4e58/libgcc/generic-morestack.c)). Even with reuse, each crossing still switches stacks, which is the "hot split" Anderson described when a loop calls across a segment boundary. Go replaced segments with copying in 1.3; Go and OCaml 5 keep the prologue check but grow by doubling and moving the stack, which needs precise [[Safepoints and Stack Maps]]. [[Green Threads and Virtual Threads]] covers the three designs and their numbers; [[Effect Handlers and Delimited Continuations]] covers OCaml's fibers.

The relation to probes: a split-stack or copying runtime catches overflow *exactly*, by comparison, before touching anything. That makes guard pages and probes unnecessary for those stacks, at the price of a compare and a branch in every prologue and a runtime that owns the stack.

### Second Stacks and Stack-First Buffers - Ada and Swift

*Two languages keep runtime-sized data off the call stack without paying for `malloc` each time: Ada with a dedicated LIFO stack, Swift with an API that tries the stack and may fall back to the heap.*

**Ada's secondary stack.** Ada functions can return values of unconstrained type, like a `String` whose length the callee picks. "GNAT provides each task with a separate secondary stack that objects of unconstrained types are returned on." On full runtimes it is sized at run time and "grows in increments of this value unless an object larger than this value needs to be placed on the stack", limited by free heap. On Light and Embedded runtimes it is fixed at build time, and a too-small stack raises `Storage_Error` from `System.Secondary_Stack.SS_Allocate`. Size it per task with the `Secondary_Stack_Size` aspect or for the program with `gnatbind -D`; `pragma Restrictions (No_Secondary_Stack)` turns calls to such functions into compile errors ([GNAT, The Primary and Secondary Stacks](https://docs.adacore.com/gnat_ugx-docs/html/gnat_ugx/gnat_ugx/the_stacks.html)). It's a [[Region-Based Memory Management|region]] with stack discipline, or a bump allocator ([[Arena and Bump Allocators]]) reset at scope exit, and an overflow becomes an exception instead of a clash.

**Swift's `withUnsafeTemporaryAllocation`.** SE-0322 (accepted October 2021) gives a scoped buffer with a "clear signal that stack allocation is desired", and "allows for a fallback to heap allocation while leaving the circumstances for doing so implementation-defined" ([acceptance](https://forums.swift.org/t/accepted-with-modifications-se-0322-temporary-uninitialized-buffers/52532)). The core team rejected a caller-supplied threshold. A February 2026 pitch by Max Desiatov wraps it in a safe `OutputSpan` version, "potentially optimized to stack allocations" ([pitch](https://forums.swift.org/t/pitch-add-withtemporaryallocation-using-output-raw-span/84923)). The design point: the *language* owns the decision, so it can refuse to put a huge or unbounded buffer on the stack.

### What Probes Cost

*Roughly a nanosecond and a half per extra page on this machine, and nothing for frames under a page. Treat the numbers as an order of magnitude only.*

A loop calling three functions 50 million times, `gcc -O2`, on a 4-vCPU cloud VM (Intel Xeon @ 2.10 GHz), two runs each, December 11, 2026:

| Function | No protection (ns/call) | `-fstack-clash-protection` (ns/call) |
|---|---|---|
| 256-byte array | 2.37, 2.31 | 2.18, 2.16 |
| 16 KiB fixed array | 2.29, 2.09 | 3.60, 3.83 |
| 16 KiB VLA | 1.27, 1.26 | 3.61, 3.86 |

Reading it: a 16 KiB frame needs $\lceil 16384 / 4096 \rceil = 4$ probes, and costs about 1.5 ns more per call; a small frame costs nothing extra (the small difference is noise). Real programs rarely call functions with multi-page frames in hot loops, which is why distributions turned it on everywhere. Red Hat gives no aggregate cost figure, only the "less than 2%" of glibc functions that need any explicit probe ([part 3](https://developers.redhat.com/blog/2020/05/22/stack-clash-mitigation-in-gcc-part-3)). Benchmark caveats in [[Compiler Benchmarking Methodology]] apply.

---

## ***Where It Is Now***

---

*As of December 2026: probing is on by default in mainstream Linux toolchains and in Rust; new back ends add it as they mature; and the languages that allowed implicit dynamic stack allocation have mostly stopped.*

- **GCC.** `-fstack-clash-protection` since GCC 8 (2018) on x86, POWER, Z and AArch64 ([Red Hat](https://developers.redhat.com/blog/2020/05/22/stack-clash-mitigation-in-gcc-part-3)). Ubuntu 24.04's GCC 13.3 reports it `[enabled]` by default (`gcc -Q --help=common`, December 11, 2026). On RISC-V, GCC had no back-end support in 2023, its generic fallback miscompiled stack updates relative to stack writes, and Fedora disabled the flag for riscv64 in October 2023 ([Fedora bug 2242327](https://bugzilla.redhat.com/show_bug.cgi?id=2242327)). Raphael Zinsly's 2024 RISC-V patches include vector-frame probing reviewed by Jeff Law in July 2024 ([gcc-patches](https://gcc.gnu.org/pipermail/gcc-patches/2024-July/658580.html)); which GCC release first carries full support is not confirmed here.
- **LLVM.** x86 since LLVM 11; AArch64 prologue and dynamic-alloca probing in LLVM 18 ([Arm](https://developer.arm.com/community/arm-community-blogs/b/tools-software-ides-blog/posts/p2-whats-new-in-llvm-18)); RISC-V committed December 10, 2024, with unrolled probes for small frames and a loop for large ones ([708a478](https://llvm.googlesource.com/llvm-project/+/708a478d6739aea20a8834cea45490f05b07ca10)); Clang's tests also cover s390x, POWER and LoongArch. **LLVM 23** release notes (page updated August 2026): "Stack clash protection can use `probe-stack=inline-asm`" for Hexagon ([LLVM 23.1.0](https://releases.llvm.org/23.1.0/docs/ReleaseNotes.html)); the PR notes that Hexagon's older frame-limit check missed frames of 16 KiB or more and frame-pointer-less prologues ([PR #190568](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20260330/1892480.html)).
- **Rust.** Inline probes on x86-64, AArch64, POWER 64 LE and s390x Linux per nightly target specs (December 11, 2026); `__rust_probestack` remains in `compiler_builtins` for x86 targets that still use it. Unsized locals and dynamic allocas were removed in 2025.
- **Windows.** Unchanged design, now documented in Raymond Chen's March 2026 series on x86-32, x64 and ARM64 `chkstk`.
- **Linux kernel.** Userland stacks keep the 1 MiB `stack_guard_gap` default (tunable with the `stack_guard_gap=` boot parameter). The kernel itself has been built with `-Wvla` since 4.20; kernel stacks use separate guard mechanisms (`VMAP_STACK`, see [[Kernel Security Hardening]]).
- **C.** C23: variably modified types mandatory, automatic VLAs optional ([C23](https://en.wikipedia.org/wiki/C23_(C_standard_revision))). `alloca` remains outside ISO C.
- **Swift.** SE-0322's stack-first temporary buffers ship; a safe `OutputSpan` wrapper was pitched in February 2026.

---

## ***Trade-offs & Open Problems***

---

*Probing makes overflow detectable, not impossible; the remaining choices are about where the bound lives, who pays for checking it, and what happens when foreign code doesn't play along.*

- **Probes detect, they don't bound.** A probed VLA of attacker-controlled size still crashes the process: a denial of service instead of code execution. Bounding the size (or not using a VLA) is still the programmer's job; the kernel's choice was to remove VLAs altogether. Proving a whole program's worst case fits is [[Static Stack Usage Analysis]].
- **Whole-program property.** One unprotected library can allocate an unprobed page-sized frame just before calling protected code. The guarantee is as strong as the least-protected object in the address space, which is why distributions rebuild everything and Red Hat scans binaries.
- **Gap size versus address space.** A bigger guard gap helps code that isn't probed but wastes address space and breaks programs that map memory close to the stack; Qualys notes even a large gap "can be defeated by a very large stack-based buffer". Probing makes the gap size matter much less, but only for probed code.
- **Back-end coverage lags.** Every architecture needs its own prologue and dynamic-alloca lowering, plus a decision about which ABI stores count as implicit probes. RISC-V and Hexagon only got there in 2024–2026; RISC-V's GCC gap forced a distribution to turn the protection off.
- **Signals and the allocate-then-probe window.** Any sequence that moves `sp` past unprobed memory and then probes leaves a window where a signal handler runs on a stack pointing into another mapping. Correct implementations probe before or as they move `sp`, never after; `sigaltstack` helps handlers survive real overflows ([[Signals and IPC]]).
- **Shadow stacks and CFI.** Helpers that return with a different `sp` (x86-32 `_chkstk`, split-stack `__morestack`) are awkward under hardware shadow stacks; x64's caller-adjusts convention avoids it. See [[Control-Flow Integrity and Shadow Stacks]].
- **Sanitizers and tools.** Probes that write beyond the stack (old `-fstack-check`) confuse Valgrind; ASan must add redzones around each dynamic alloca ([[Sanitizers]]).
- **Language design.** Implicit stack allocation (Rust's unsized locals, C VLAs) is cheap but invisible. The designs that survive make the bound explicit (Ada's sized secondary stack), make the fallback the runtime's choice (Swift), or check every prologue and grow (Go). Whether a future Rust in-place-initialization design reopens any of this is open ([[Unsized Return Values and In-Place Initialization]]).

---

## ***Resources***

---

*Primary documents first, then compiler and runtime sources, then the demo environment.*

**The attack and the kernel response**

- Qualys, [The Stack Clash (Jun 19, 2017)](https://www.qualys.com/2017/06/19/stack-clash/stack-clash.txt): the clash, run, jump, smash method and the exploits.
- Hugh Dickins, [mm: larger stack guard gap, between vmas (commit 1be7107fbe18, Jun 19, 2017)](https://kunit.googlesource.com/linux/+/1be7107fbe18eed3e319a6c3e83c78254b693acb%5E%21).
- Kees Cook, [VLA removal for v4.20-rc1 (Oct 28, 2018)](https://lkml.indiana.edu/hypermail/linux/kernel/1810.3/02834.html); [Slashdot/Phoronix summary](https://linux.slashdot.org/story/18/10/29/1935253).

**C**

- [alloca(3) man page](https://man7.org/linux/man-pages/man3/alloca.3.html).
- Martin Uecker, [N2778, Variably-Modified Types (2021)](https://www.open-std.org/jtc1/sc22/WG14/www/docs/n2778.pdf); [C23 overview](https://en.wikipedia.org/wiki/C23_(C_standard_revision)).

**GCC and LLVM**

- Red Hat, [Stack Clash mitigation in GCC: why -fstack-check is not the answer (2019)](https://developers.redhat.com/blog/2019/04/30/stack-clash-mitigation-in-gcc-why-fstack-check-is-not-the-answer/) and [part 3 (2020)](https://developers.redhat.com/blog/2020/05/22/stack-clash-mitigation-in-gcc-part-3).
- GCC [libgcc generic-morestack.c](https://gnu.googlesource.com/gcc/+/2cd99677eca681bc7f2f5df076740586139d4e58/libgcc/generic-morestack.c): split-stack runtime support.
- [Clang stack-clash-protection.c test](https://llvm.googlesource.com/llvm-project.git/+/refs/heads/main/clang/test/CodeGen/stack-clash-protection.c).
- Phoronix, [LLVM finally buttoning up its stack-clash protection for x86 (Feb 2020)](https://www.phoronix.com/news/LLVM-Stack-Clash-Protection-20).
- Arm, [What's new in LLVM 18](https://developer.arm.com/community/arm-community-blogs/b/tools-software-ides-blog/posts/p2-whats-new-in-llvm-18).
- [RISC-V stack clash protection, LLVM commit 708a478 (Dec 2024)](https://llvm.googlesource.com/llvm-project/+/708a478d6739aea20a8834cea45490f05b07ca10); [Hexagon PR #190568 (Apr 2026)](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20260330/1892480.html); [LLVM 23.1.0 release notes](https://releases.llvm.org/23.1.0/docs/ReleaseNotes.html).
- [Fedora bug 2242327, -fstack-clash-protection on riscv64](https://bugzilla.redhat.com/show_bug.cgi?id=2242327); [RISC-V vector stack-clash patch review (Jul 2024)](https://gcc.gnu.org/pipermail/gcc-patches/2024-July/658580.html).

**Windows**

- Raymond Chen, The Old New Thing: [How compilers keep large allocations from skipping the guard page (Mar 11, 2026)](https://devblogs.microsoft.com/oldnewthing/20260311-00/?p=112134), [x86-32 (Mar 12)](https://devblogs.microsoft.com/oldnewthing/20260312-00/?p=112136), [amd64 (Mar 19)](https://devblogs.microsoft.com/oldnewthing/20260319-00/?p=112152), [arm64 (Mar 20)](https://devblogs.microsoft.com/oldnewthing/20260320-00/?p=112154).
- Chris Wellons, [An improved chkstk function on Windows (Feb 2024)](https://nullprogram.com/blog/2024/02/05).

**Rust**

- [compiler_builtins probestack.rs](https://docs.rs/crate/compiler_builtins/latest/source/src/probestack.rs); [rustc stack-probes.rs test](https://rust.googlesource.com/rust/+/HEAD/tests/assembly-llvm/stack-probes.rs).
- Brian Anderson, [Abandoning segmented stacks in Rust (Nov 4, 2013)](https://mail-archive.com/rust-dev@mozilla.org/msg06296.html); [PR #27338, morestack removal (Rust 1.4)](https://github.com/rust-lang/rust/pull/27338); [PR #142911, Remove support for dynamic allocas](https://github.com/rust-lang/rust/pull/142911).

**Ada and Swift**

- [GNAT User's Guide, The Primary and Secondary Stacks](https://docs.adacore.com/gnat_ugx-docs/html/gnat_ugx/gnat_ugx/the_stacks.html).
- [SE-0322 acceptance (Oct 2021)](https://forums.swift.org/t/accepted-with-modifications-se-0322-temporary-uninitialized-buffers/52532); [withTemporaryAllocation pitch (Feb 2026)](https://forums.swift.org/t/pitch-add-withtemporaryallocation-using-output-raw-span/84923).

**Demos in this note** were run December 11, 2026 on Linux 6.18 x86-64 (4 vCPUs, Intel Xeon @ 2.10 GHz) with GCC 13.3.0 (Ubuntu 24.04), Clang 18.1.3 (including `--target=aarch64-linux-gnu`, `x86_64-pc-windows-msvc` and `aarch64-pc-windows-msvc` assembly), rustc 1.97.0 and rustc 1.102.0-nightly (2026-12-11). The GCC split-stacks wiki page refused the fetch, so the split-stack description comes from the compiler's own output and libgcc's source.

---

## ***Related Notes***

---

*Where the neighbouring pieces live: the frame layout and ABI, other stack designs, and the language features that create dynamic sizes.*

- [[Calling Conventions and ABIs]]: frame layout, red zones and who owns which stack bytes.
- [[Green Threads and Virtual Threads]]: segmented, copying and heap-parked stacks, and Go's prologue checks.
- [[Unsized Return Values and In-Place Initialization]]: Rust's unsized locals, why they were removed, and Ada's secondary stack for returns.
- [[Swift Witness Tables and Resilience]]: dynamic allocas sized from type metadata.
- [[Stack Unwinding and Exception Tables]]: unwinding frames whose size isn't fixed.
- [[Static Stack Usage Analysis]]: bounding the worst-case stack before the program runs, and why `alloca` and VLAs break the bound.
- [[Safepoints and Stack Maps]]: what a runtime needs to move a stack.
- [[Effect Handlers and Delimited Continuations]]: fibers and stack switching in OCaml 5.
- [[Control-Flow Integrity and Shadow Stacks]]: why helpers that move `sp` are awkward under shadow stacks.
- [[Sanitizers]]: redzones around stack and dynamic allocations.
- [[Stack Protector and Canaries]]: the other stack hardening flag; every protector level guards functions that call `alloca`.
- [[Escape Analysis]]: proving a heap object can live on the stack instead.
- [[Inlining]] and [[Partial Inlining and Function Outlining]]: how dynamic allocas constrain both.
- [[SSA Form]]: why only static allocas become registers.
- [[Region-Based Memory Management]] and [[Arena and Bump Allocators]]: LIFO allocation off the call stack.
- [[Undefined Behavior and Compiler Semantics]]: `alloca` overflow is undefined behaviour.
- [[Virtual Memory and Paging]], [[Signals and IPC]] and [[Kernel Security Hardening]]: the OS side of guard pages, `sigaltstack` and kernel stacks.
- [[Stack Frame Layout and Slot Coloring]]: the fixed part of the frame above the dynamic area, and when a base pointer is needed.
