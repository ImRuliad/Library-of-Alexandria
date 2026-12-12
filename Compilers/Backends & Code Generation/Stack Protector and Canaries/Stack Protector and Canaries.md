---
tags:
  - compilers
  - backends
  - code-generation
  - stack
  - stack-protector
  - canaries
  - security-hardening
  - safestack
  - shadow-stacks
  - llvm
  - gcc
  - msvc
  - rust
  - swift
status: complete
sources:
  - https://static.usenix.org/publications/library/proceedings/sec98/full_papers/cowan/cowan_html/cowan.html
  - https://www.cs.purdue.edu/homes/xyzhang/fall07/Papers/stackguard.pdf
  - https://dominoweb.draco.res.ibm.com/reports/rt0371.pdf
  - https://gcc.gnu.org/pipermail/gcc-patches/2005-June/173977.html
  - https://gcc.gnu.org/gcc-4.1/changes.html
  - https://gcc.gnu.org/pipermail/gcc-patches/2012-June/342007.html
  - https://outflux.net/blog/archives/2014/01/
  - https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html
  - https://llvm.googlesource.com/llvm-project/+/refs/heads/main/llvm/lib/CodeGen/StackProtector.cpp
  - https://openwall.com/lists/oss-security/2016/10/31/1
  - https://learn.microsoft.com/en-us/cpp/build/reference/gs-buffer-security-check
  - https://learn.microsoft.com/en-us/archive/msdn-magazine/2017/december/c-visual-c-support-for-stack-based-buffer-protection
  - https://learn.microsoft.com/en-us/archive/blogs/michael_howard/hardening-stack-based-buffer-overrun-detection-in-vc-2005-sp1
  - https://crypto.stanford.edu/~dabo/abstracts/brop.html
  - https://css.csail.mit.edu/6.566/2014/readings/brop.pdf
  - https://hmarco.org/renewssp/ssp_technical.html
  - https://www.cs.columbia.edu/~angelos/Papers/2015/dynaguard.pdf
  - https://clang.llvm.org/docs/SafeStack.html
  - https://arxiv.org/pdf/2412.16343
  - https://lkml.iu.edu/hypermail/linux/kernel/2502.2/02884.html
  - https://forums.swift.org/t/stack-protectors-in-swift/60163
  - https://forums.swift.org/t/is-stack-protection-being-forced-on-always/69081
  - https://doc.rust-lang.org/beta/unstable-book/compiler-flags/stack-protector.html
  - https://rust-lang.github.io/rfcs/3855-mitigation-enforcement.html
  - https://github.com/rust-lang/rust/pull/165704
  - https://github.com/rust-lang/rust/pull/165812
  - https://goals.rust-lang.org/2026/rust-for-linux-compiler-features.html
  - https://developer.apple.com/documentation/xcode/enabling-enhanced-security-for-your-app.md
created: 2026-12-11
updated: 2026-12-12
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Stack Smash Overwrites|What a Stack Smash Overwrites]]
    - [[#Three Kinds of Canary Value|Three Kinds of Canary Value]]
    - [[#Where the Reference Canary Lives|Where the Reference Canary Lives]]
    - [[#What a Canary Can and Cannot See|What a Canary Can and Cannot See]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Prologue and Epilogue on x86-64|The Prologue and Epilogue on x86-64]]
    - [[#Which Functions Get a Canary|Which Functions Get a Canary]]
    - [[#Reordering the Frame|Reordering the Frame]]
    - [[#Inside LLVM - sspstrong and the StackProtector Pass|Inside LLVM - sspstrong and the StackProtector Pass]]
    - [[#One Check, Many Targets|One Check, Many Targets]]
    - [[#The Kernel's Canary|The Kernel's Canary]]
    - [[#Windows GS Cookies|Windows GS Cookies]]
    - [[#The Fork Problem|The Fork Problem]]
    - [[#SafeStack - Moving the Buffers Away|SafeStack - Moving the Buffers Away]]
    - [[#Protecting the Return Address Without a Canary|Protecting the Return Address Without a Canary]]
    - [[#Rust and Swift|Rust and Swift]]
    - [[#What Canaries Cost|What Canaries Cost]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A stack protector puts a secret value (the "canary") between a function's local buffers and its saved return address, and checks it before returning. A linear overflow that reaches the return address must trample the canary first, so the program aborts instead of jumping where the attacker wants.*

- **What it is.** In the prologue the compiler copies a per-process random value into the frame; in the epilogue it compares the copy with the original and calls `__stack_chk_fail` (Windows: `__security_check_cookie`) on mismatch. On x86-64 Linux that is four extra instructions plus a never-taken branch (demo below).
- **Who gets one.** Not every function. `-fstack-protector` protects functions with character arrays of 8+ bytes or `alloca`; `-fstack-protector-strong` (Google, GCC 4.9, 2014) adds any local array and any address-taken local; `-fstack-protector-all` protects everything. Kees Cook measured 2.81% of kernel functions protected by the first and 20.5% by the second ([Cook, Jan 2014](https://outflux.net/blog/archives/2014/01/)).
- **The quiet half.** The compiler also **reorders the frame**: buffers go right under the canary, scalars and copied pointer arguments go below the buffers, so an overflow can't silently change a flag or function pointer first ([Etoh and Yoda, IBM, 2000](https://dominoweb.draco.res.ibm.com/reports/rt0371.pdf)).
- **Where the secret lives.** A thread-local slot on x86 Linux (`%fs:40` on x86-64, `%gs:20` on i386), a global `__stack_chk_guard` on AArch64, RISC-V and Apple targets, a module-wide `__security_cookie` XORed with the stack or frame pointer on Windows, and a per-task or per-CPU slot in kernels. glibc zeroes its low byte so string reads stop before leaking it ([Weimer, 2016](https://openwall.com/lists/oss-security/2016/10/31/1)).
- **Its limits.** It detects only *contiguous* writes that reach the canary, only at return, and only if the secret stays secret. Forking servers share the canary with every child, which lets attackers guess it a byte at a time in about a thousand requests ([BROP, IEEE S&P 2014](https://crypto.stanford.edu/~dabo/abstracts/brop.html)).
- **The neighbours.** [[Code-Pointer Integrity and SafeStack|SafeStack]] moves buffers to a separate stack; shadow stacks (Intel CET, Arm's ShadowCallStack) and Arm [[Pointer Authentication|pointer authentication]] protect the return address directly. A 2024 study found shadow stacks catch different overflows from canaries, not a superset ([Depuydt et al.](https://arxiv.org/pdf/2412.16343)).
- **Late 2026:** on by default in Ubuntu's GCC (`-fstack-protector-strong [enabled]` here), in Linux kernel configs (`CONFIG_STACKPROTECTOR_STRONG=y` on this machine), in MSVC (`/GS` is on by default) and in GCC 14's `-fhardened`. Rust has it only as an unstable flag; the December 11, 2026 nightly accepts `none`, `strong` and `all` after `basic` was removed.

---

## ***The Problem***

---

*C and C++ let a function write past the end of a stack array, and the bytes just past that array hold the address the function will jump to when it returns.*

A function's stack frame holds its locals, its saved registers and, above them, the return address its caller pushed. Arrays sit in that frame, and nothing in C checks that a write stays inside one:

```c
int greet(const char *name) {
    char buf[16];
    strcpy(buf, name);   /* name may be longer than 15 characters */
    return buf[0];
}
```

`strcpy` writes upward from `buf[0]` until it copies a NUL. If `name` is 40 bytes, it overwrites everything above `buf`: other locals, saved registers, and the return address. When `greet` returns, `ret` pops whatever the attacker wrote. Before non-executable stacks that meant jumping into shellcode in the buffer itself; since then it means jumping into existing code (return-oriented programming).

Fixing every bug is the real answer, and [[Sanitizers]], [[Hardened C++ Standard Libraries]] and `_FORTIFY_SOURCE` attack the bugs themselves. The stack protector is the cheap backstop for the bugs nobody found: it doesn't know where the bug is, only that a write which crossed from the buffer region into the control region must have crossed the canary on the way.

The demo shows the difference on Linux 6.18 with GCC 13.3, `-O2 -U_FORTIFY_SOURCE` (Ubuntu's fortify would otherwise turn `strcpy` into a checked `__strcpy_chk`):

```text
$ ./smash_none $(python3 -c 'print("A"*40)')
Segmentation fault                (exit 139: ret jumped to 0x4141414141414141)

$ ./smash_ssp  $(python3 -c 'print("A"*40)')
*** stack smashing detected ***: terminated
Aborted                           (exit 134: __stack_chk_fail called abort)
```

Both crash. The difference is *where control went*: without the protector the CPU executed `ret` into attacker-chosen bytes (here a garbage address, so it faulted); with it, the function never reached `ret`.

---

## ***Foundations***

---

*Four ideas carry the rest: the frame layout an overflow walks through, what makes a canary value hard to forge, where the original copy is kept, and the precise class of bugs a canary can and cannot notice.*

### What a Stack Smash Overwrites

*Overflows run toward higher addresses, and on every mainstream ABI that is toward the caller's frame and the return address.*

On x86-64 SysV with a frame pointer, a protected frame looks like this (higher addresses on top):

| Offset from `%rbp` | Contents | Who wrote it |
|---|---|---|
| `+8` | Return address | Caller's `call` |
| `0` | Saved `%rbp` | Prologue |
| `-8` | **Canary copy** | Prologue, from `%fs:40` |
| `-32` to `-17` | `char buf[16]` | Function body |
| `-36` | `int ok` (scalars moved below buffers) | Function body |
| `-56`, `-64` | Spilled pointer arguments | Prologue |

That is the actual layout GCC 13 produced for the [[#Reordering the Frame|reordering demo]] at `-O0`. A write that starts in `buf` and runs upward hits the canary before the saved frame pointer and return address. Arguments passed in registers and spilled *below* the buffers are out of reach too. On AArch64 the return address lives in the link register `x30` and is saved in a frame record; the canary sits between the locals and that record (see [[Calling Conventions and ABIs]]).

### Three Kinds of Canary Value

*A canary only works if the attacker cannot write the right value back while overflowing. There are three classic ways to make that hard.*

| Kind | Value | Why the attacker can't reproduce it | Weakness |
|---|---|---|---|
| **Terminator** | Bytes like NUL, CR, LF, `0xFF` | String functions stop at them, so a `strcpy`-style overflow cannot write them *and* continue | `memcpy`, `read` and integer-indexed loops copy NULs happily |
| **Random** | Chosen at process start | Unknown to the attacker | Leaks (format strings, over-reads) and guessing |
| **Random XOR** | Random value XORed with something per-frame (return address, frame or stack pointer) | Also binds the canary to the frame, so a value leaked from one frame isn't directly valid in another | Needs the XOR in both prologue and epilogue |

StackGuard's 1998 paper used random canary words chosen in `crt0` at startup, one per function ([Cowan et al.](https://www.cs.purdue.edu/homes/xyzhang/fall07/Papers/stackguard.pdf)). Modern glibc is a hybrid: 64 random bits from the kernel's `AT_RANDOM` auxiliary vector entry ([[Executable Loading and Dynamic Linking]]), with the lowest byte forced to zero. On little-endian machines that byte is the first one in memory, so an unterminated string read that runs into the canary stops before printing the random part; Florian Weimer's reading of the code is that this was the intent, at the cost of entropy ("24 bits on 32-bit systems") ([Weimer, Oct 2016](https://openwall.com/lists/oss-security/2016/10/31/1)). The demo below prints canaries ending in `00`. MSVC uses the random-XOR form ([[#Windows GS Cookies|below]]).

### Where the Reference Canary Lives

*The function needs a trusted copy to compare against. Its location is an ABI decision, because every object file in the program must read the same slot.*

| Platform | Reference value | Access |
|---|---|---|
| x86-64 Linux (glibc, musl) | `tcbhead_t::stack_guard` in the thread control block | `%fs:40` ([[Thread-Local Storage]]) |
| i386 Linux | Same, 32-bit TCB | `%gs:20` |
| AArch64, RISC-V, LoongArch Linux | Global `__stack_chk_guard` | Load through the GOT |
| macOS / iOS | Global `___stack_chk_guard` | Load through the GOT |
| Windows (MSVC, clang-cl) | Global `__security_cookie` per module | XORed with `rsp`/`rbp` |
| Linux kernel x86-64 (since 2025) | Per-CPU `__stack_chk_guard`, rewritten on context switch | `%gs:__ref_stack_chk_guard` |
| Linux kernel arm64 | `task_struct::stack_canary` | `sp_el0` + offset |

A TLS slot is cheaper (one segment-relative load, no GOT) and can differ per thread; a global is portable to any target. GCC 8.1 made the location configurable (`-mstack-protector-guard=tls|global|sysreg` with `-reg`, `-offset` and `-symbol` modifiers) so kernels and embedded systems can choose ([Gerst, Feb 2025](https://lkml.iu.edu/hypermail/linux/kernel/2502.2/02884.html)); Clang 18 accepts the same flags in the demos below.

### What a Canary Can and Cannot See

*A canary is a tripwire on one line through the frame. Anything that doesn't cross that line, or crosses it and puts the right value back, goes unseen.*

Caught:
- Contiguous overflows of a stack buffer that reach the return address (the classic smash).

Not caught:
- **Writes that skip the canary.** `buf[i] = x` with an attacker-chosen `i`, or a pointer derived from the buffer, can jump straight to the return address. StackGuard's authors noted that "stray pointers can alter any word" ([Cowan et al.](https://www.cs.purdue.edu/homes/xyzhang/fall07/Papers/stackguard.pdf)).
- **Damage below the canary** used before the function returns: other locals, or function pointers in the same frame if reordering couldn't move them. The check runs only "when the function returns" ([MSDN Magazine, 2017](https://learn.microsoft.com/en-us/archive/msdn-magazine/2017/december/c-visual-c-support-for-stack-based-buffer-protection)).
- **Functions that never return**, such as a loop that `longjmp`s or calls `exit`.
- **Heap, global and intra-object overflows.** Different memory, different defences ([[Hardened Allocators and Type Isolation]]).
- **An attacker who knows the canary**, from a leak or from guessing.

The guessing cost is what makes the forking case special. With $b$ random bytes and a check that tells the attacker "crash" or "no crash" on each attempt:

$$E[\text{tries}]_{\text{whole value}} \approx 2^{8b-1} \qquad\qquad E[\text{tries}]_{\text{byte by byte}} \approx 128\,b,\quad \max = 256\,b$$

*In plain English: guessing all 7 random bytes of a glibc x86-64 canary at once takes about $2^{55}$ tries, hopeless. But if every guess goes to a fresh `fork` of the same process, the attacker can overwrite just one more byte each time, learn when it is right (the child doesn't crash), and move on: about 900 tries on average, at most 1,792.* That is the stack-reading step of Blind ROP, "128 tries on average" per byte ([Bittau et al.](https://css.csail.mit.edu/6.566/2014/readings/brop.pdf)).

---

## ***How We Got Here***

---

*Canaries arrived as a research compiler patch in 1998, became a production GCC feature in 2006 by way of IBM's frame-reordering design, gained a better default heuristic from Google in 2014, and are now one layer among several hardware and compiler defences for the return address.*

```mermaid
timeline
    title Stack protectors and their neighbours
    1998 : StackGuard (Cowan et al., USENIX Security) patches GCC 2.7.2.2 with a canary word
    2000 : IBM ProPolice (Etoh and Yoda) adds frame reordering and argument copies
    2002 : Visual C++ 2002 introduces /GS
    2005 : Richard Henderson reimplements ProPolice for GCC
    2006 : GCC 4.1 ships -fstack-protector
    2007 : Howard describes #pragma strict_gs_check (VC++ 2005 SP1)
    2014 : GCC 4.9 adds -fstack-protector-strong · Linux 3.14 CONFIG_CC_STACKPROTECTOR_STRONG · BROP at IEEE S&P
    2015 : SafeStack lands in Clang · DynaGuard at ACSAC
    2018 : GCC 8.1 adds -mstack-protector-guard-* options
    2022 : Swift stack protector design posted
    2024 : GCC 14 -fhardened bundles -fstack-protector-strong · shadow stack vs canary study
    2025 : x86-64 kernel canary becomes an ordinary per-CPU variable
    2026 : Rust removes -Z stack-protector=basic, stabilization PRs open
```

- **StackGuard (1998).** Crispin Cowan's group at OGI patched GCC 2.7.2.2 in "under 100 lines" to place "a canary word next to the return address" and check it before `ret`. They also built MemGuard, which made return addresses read-only with page protection, and measured it at 36,000% overhead on ctags against 42% for the canary on the same input ([StackGuard paper](https://www.cs.purdue.edu/homes/xyzhang/fall07/Papers/stackguard.pdf)). The canary won.
- **ProPolice (2000).** Hiroaki Etoh and Kunikazu Yoda at IBM Tokyo moved the guard from beside the return address to *below the saved frame pointer and above the arrays*, and added the layout model this note calls reordering: arrays in one region, scalars below them, pointer arguments copied into the safe area. They measured 4% on perl, 1% on ctags and 0% on imapd, and protected only functions with character arrays, so "numeric code sees no overhead" ([Etoh and Yoda, RT0371](https://dominoweb.draco.res.ibm.com/reports/rt0371.pdf)).
- **Into GCC (2005–2006).** Richard Henderson's reimplementation, posted by Jakub Jelinek in June 2005, sorted stack variables into phases ("character arrays", then "other arrays"), created "a decl for the guard at the top of the stack frame", used the global `__stack_chk_guard` by default with a target hook to override it, and called `__stack_chk_fail` on mismatch ([gcc-patches, Jun 2005](https://gcc.gnu.org/pipermail/gcc-patches/2005-June/173977.html)). GCC 4.1 announced that it "can now emit code for protecting applications from stack-smashing attacks" ([GCC 4.1 changes](https://gcc.gnu.org/gcc-4.1/changes.html)).
- **Windows (2002–2007).** `/GS` was "first introduced in Visual C++ 2002" ([MSDN Magazine](https://learn.microsoft.com/en-us/archive/msdn-magazine/2017/december/c-visual-c-support-for-stack-based-buffer-protection)). Michael Howard's 2007 post on `strict_gs_check` shows the heuristic gap that drove later work: an `unsigned int dwReversed[20]` overflow got "no cookie" because the array wasn't a character type ([Howard, Apr 2007](https://learn.microsoft.com/en-us/archive/blogs/michael_howard/hardening-stack-based-buffer-overrun-detection-in-vc-2005-sp1)).
- **The strong heuristic (2012–2014).** Google's Han Shen proposed `-fstack-protector-strong` because plain `-fstack-protector` protected "<2% functions" while `-all` carried a "big performance penalty" on Atom and ARM; Chrome OS had been built with it for "2 quarters" ([gcc-patches, Jun 2012](https://gcc.gnu.org/pipermail/gcc-patches/2012-June/342007.html)). It shipped in GCC 4.9, and Kees Cook added `CONFIG_CC_STACKPROTECTOR_STRONG` for Linux 3.14 ([Cook, Jan 2014](https://outflux.net/blog/archives/2014/01/)).
- **Attacks on the secret (2013–2015).** Byte-by-byte guessing against forking servers became the first step of Blind ROP, which "yielded a shell in under 4,000 requests" ([Bittau et al., S&P 2014](https://crypto.stanford.edu/~dabo/abstracts/brop.html)). RenewSSP and DynaGuard answered by giving each child a fresh canary ([[#The Fork Problem|below]]).

---

## ***How It Works***

---

*From instructions to policy: the code a protected function gets, which functions get it, how the frame is rearranged, how LLVM implements it, how the guard is reached on each platform, and the alternatives that protect the return address in other ways. Every demo was run December 11, 2026 (details under Resources).*

### The Prologue and Epilogue on x86-64

*Load the secret into the frame, do the work, reload and compare, branch to a no-return failure call. Nothing else changes.*

`greet` from [[#The Problem|The Problem]] at `gcc -O2 -U_FORTIFY_SOURCE -fcf-protection=none`:

```asm
# -fno-stack-protector                 # -fstack-protector-strong
greet:                                 greet:
    subq  $24, %rsp                        subq  $40, %rsp
    movq  %rdi, %rsi                       movq  %rdi, %rsi
                                           movq  %fs:40, %rax      # load guard
                                           movq  %rax, 24(%rsp)    # store canary above buf
                                           xorl  %eax, %eax        # scrub it from the register
    movq  %rsp, %rdi                       movq  %rsp, %rdi
    call  strcpy@PLT                       call  strcpy@PLT
    movsbl (%rsp), %eax                    movsbl (%rsp), %eax
                                           movq  24(%rsp), %rdx
                                           subq  %fs:40, %rdx      # zero iff unchanged
                                           jne   .L5
    addq  $24, %rsp                        addq  $40, %rsp
    ret                                    ret
                                       .L5: call __stack_chk_fail@PLT
```

Three details are deliberate:

- **The register is cleared** (`xorl %eax, %eax`) so the canary doesn't linger where a later spill or info leak might expose it.
- **GCC compares with `sub`** and Clang with `cmp` against a fresh load of `%fs:40`; neither keeps the expected value in a callee-saved register across the body, where the overflow could reach its spill slot.
- **`__stack_chk_fail` never returns.** glibc prints `*** stack smashing detected ***: terminated` and aborts; it deliberately does not unwind or run handlers on a corrupted stack. The failure block is cold and placed after the `ret`.

The frame grew by 16 bytes: 8 for the canary, 8 to keep 16-byte alignment.

### Which Functions Get a Canary

*The levels differ only in which functions qualify. The test is about the frame's contents, not about whether a write is actually unsafe.*

| Level | GCC / Clang flag | LLVM attribute | Protects functions that have... |
|---|---|---|---|
| Off | `-fno-stack-protector` | (none) | Nothing |
| Basic | `-fstack-protector` | `ssp` | A character array of at least `ssp-buffer-size` bytes (default 8), or a variable-size `alloca` |
| Strong | `-fstack-protector-strong` | `sspstrong` | Basic, plus "local array definitions" of any type or size, or "references to local frame addresses" ([GCC docs](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html)) |
| All | `-fstack-protector-all` | `sspreq` | Every function |
| Explicit | `-fstack-protector-explicit` | `sspreq` on chosen functions | Functions with `__attribute__((stack_protect))` |

Six small functions compiled at `-O2` with each level, marking which ones call `__stack_chk_fail`:

```c
int f_char16(const char *s) { char b[16]; strcpy(b, s); return b[0]; }
int f_char4 (const char *s) { char b[4];  memcpy(b, s, 3); sink(b); return b[0]; }
int f_int8  (int i)         { int a[8]; for (int k=0;k<8;k++) a[k]=k; sink(a); return a[i&7]; }
int f_addr  (void)          { int x = 1; sink(&x); return x; }
int f_alloca(unsigned n)    { char *p = __builtin_alloca(n); sink(p); return p[0]; }
int f_plain (int a, int b)  { return a * b + 1; }
```

| Level | `char[16]` | `char[4]` | `int[8]` | `&x` escapes | `alloca` | Plain |
|---|---|---|---|---|---|---|
| none | . | . | . | . | . | . |
| `-fstack-protector` | ✓ | . | . | . | ✓ | . |
| `-fstack-protector-strong` | ✓ | ✓ | ✓ | ✓ | ✓ | . |
| `-fstack-protector-all` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

GCC 13.3 and Clang 18.1 gave identical tables. The `int[8]` column is exactly Howard's 2007 `unsigned int dwReversed[20]` miss, and the `&x` column is why strong matters: a callee that receives `&x` can write through it past `x`. Strong is the default most distributions chose because it covers those cases while still skipping the majority of functions, which have no arrays and leak no addresses (Cook's kernel count: 20.5% protected).

### Reordering the Frame

*The canary guards the return address; reordering guards everything else in the frame by putting the buffers where an overflow can only run into the canary.*

```c
int check(const char *pw, const char *input) {
    int ok = 0;          /* declared before the buffer */
    char buf[16];
    strcpy(buf, input);
    if (strcmp(buf, pw) == 0) ok = 1;
    return ok;
}
```

Offsets from `%rbp` at `-O0` (where locals stay in memory, so the layout is visible):

| | `buf` | `ok` | Canary | Can `buf` overflow into `ok`? |
|---|---|---|---|---|
| GCC, no protector | `-32` to `-17` | `-4` | (none) | **Yes**: `ok` is 28 bytes above `buf` |
| GCC, `-fstack-protector` | `-32` to `-17` | `-36` | `-8` | No: `ok` is below `buf` |
| Clang, no protector | `-48` to `-33` | `-20` | (none) | **Yes** |
| Clang, `-fstack-protector` | `-32` to `-17` | `-52` | `-8` | No |

Without the protector, a 29-byte input sets `ok` to nonzero and "logs in" without ever reaching the return address, an attack the canary alone would never see. With it, both compilers move `buf` to the top of the locals, directly under the canary, and push `ok` and the spilled arguments below. This is ProPolice's "location B above location C" model ([Etoh and Yoda](https://dominoweb.draco.res.ibm.com/reports/rt0371.pdf)), and MSVC does the same: likely-to-overflow locals above the others, "overflow-sensitive arguments ... copied to an area below the locals" ([MSDN Magazine](https://learn.microsoft.com/en-us/archive/msdn-magazine/2017/december/c-visual-c-support-for-stack-based-buffer-protection)).

Reordering cannot help when the sensitive data is *in the same object* as the buffer (a `struct { char name[16]; void (*cb)(void); }`); C fixes member order. Microsoft's `/GS` page names the same case for C++: "if you have a buffer and a vtable in an object, a buffer overrun could corrupt the vtable" ([/GS docs](https://learn.microsoft.com/en-us/cpp/build/reference/gs-buffer-security-check)). Stack slot sharing interacts with this too: once slots are coloured (see [[Stack Frame Layout and Slot Coloring]]), the compiler has to keep protected and unprotected objects from sharing a slot, which Henderson's patch already did ("vulnerable and non-vulnerable data are kept from sharing space").

### Inside LLVM - sspstrong and the StackProtector Pass

*Clang only marks the function; a late IR pass decides the layout class of each alloca, inserts the guard store and the checks, and leaves the frame ordering to the code generator.*

Clang attaches the level and threshold as function attributes:

```llvm
define dso_local i32 @greet(ptr nocapture noundef readonly %0) #0 {
  %2 = alloca [16 x i8], align 16
  ...
}
attributes #0 = { ... sspstrong ... "stack-protector-buffer-size"="8" ... }
```

`llvm/lib/CodeGen/StackProtector.cpp` then ([source](https://llvm.googlesource.com/llvm-project/+/refs/heads/main/llvm/lib/CodeGen/StackProtector.cpp)):

1. **Decides whether to protect.** `ssp` looks for `i8` arrays at or over the buffer size (and on Darwin, any top-level array); `sspstrong` accepts any array and any alloca whose address escapes. `HasAddressTaken` counts a store of the pointer, a `ptrtoint`, an unknown user, or a non-constant or out-of-bounds GEP as an escape; loads and returns don't count. Functions marked `safestack` are skipped.
2. **Classifies each alloca** as `SSPLK_LargeArray` (variable-size, or at least the buffer size), `SSPLK_SmallArray` (strong mode only) or `SSPLK_AddrOf` (strong mode, escaping). The frame lowering later places large arrays nearest the guard, then small arrays, then address-taken scalars.
3. **Writes the prologue.** An alloca named `StackGuardSlot` in the entry block, filled by `llvm.stackprotector` from either a target-provided IR load (`getIRStackGuard`, e.g. the `%fs:40` address space load) or the `llvm.stackguard` intrinsic.
4. **Inserts checks** before every `ret`; before a tail call in tail position ("the check has to be inserted before the call rather than between it and the return"); and, when the target asks, before `noreturn` calls that can't unwind. Targets that mix the guard with the frame pointer (Windows) must do the check in SelectionDAG, because "it is impossible to emit the check in IR".
5. **Emits the failure block** calling `__stack_chk_fail` (or the target's `__stack_smash_handler` variant), marked `noreturn` with cold branch weights.

Interactions to know: [[Inlining]] a protected callee into an unprotected caller makes the caller protected (the attribute is merged upward, strongest wins), and tail calls are only kept when the check can come before them.

### One Check, Many Targets

*The pass is shared; only "load the guard" and "report failure" differ. The same C function compiled with `clang -O2 -fstack-protector-strong --target=...`:*

| Target | Guard load | Failure call |
|---|---|---|
| `x86_64-linux-gnu` | `movq %fs:40, %rax` | `__stack_chk_fail@PLT` |
| `i386-linux-gnu` | `movl %gs:20, %ecx` | `__stack_chk_fail@PLT` |
| `aarch64-linux-gnu` | `adrp x8, :got:__stack_chk_guard` · `ldr x8, [x8, :got_lo12:...]` · `ldr x8, [x8]` | `__stack_chk_fail` |
| `riscv64-linux-gnu` | `auipc a1, %got_pcrel_hi(__stack_chk_guard)` ... | `__stack_chk_fail` |
| `arm64-apple-macos` | `adrp x8, ___stack_chk_guard@GOTPAGE` ... | `___stack_chk_fail` |
| `x86_64-pc-windows-msvc` | `movq __security_cookie(%rip), %rax` · `xorq %rsp, %rax` | `__security_check_cookie` |
| `aarch64-pc-windows-msvc` | `adrp x8, __security_cookie` ... | `__security_check_cookie` |
| x86-64, `-mstack-protector-guard=global` | `movq __stack_chk_guard@GOTPCREL(%rip), ...` | `__stack_chk_fail@PLT` |

The global-guard targets pay three dependent loads (page address, GOT entry, value) instead of one; that is the price of not reserving a TLS slot in the ABI. Neither form is per-thread in practice in user space: AArch64's guard is one global, and on x86 glibc copies the same value into every thread's control block.

### The Kernel's Canary

*A kernel has no `%fs` TLS block and many tasks on each CPU, so it picks a guard location per architecture and rewrites it on every context switch.*

- **arm64.** Each task carries its own canary in `task_struct`, and `sp_el0` points at the current task while in the kernel. Compiling with `-mstack-protector-guard=sysreg -mstack-protector-guard-reg=sp_el0 -mstack-protector-guard-offset=1912` (an example offset) gives:

  ```asm
  mrs  x8, SP_EL0
  ldr  x8, [x8, #1912]      // current->stack_canary
  stur x8, [x29, #-8]
  ...
  mrs  x8, SP_EL0
  ldr  x8, [x8, #1912]
  ldur x9, [x29, #-8]
  cmp  x8, x9
  b.ne .LBB0_2              // bl __stack_chk_fail
  ```

- **x86-64.** Older GCC "hardcoded the canary at `%gs:40`", which forced the kernel's per-CPU section to be linked at address 0 with the canary as its first object. Brian Gerst's 2025 series made it an ordinary per-CPU variable written by `__switch_to_asm`, using `-mstack-protector-guard-reg=gs -mstack-protector-guard-symbol=__ref_stack_chk_guard`, which needs GCC 8.1 ([Gerst, Feb 2025](https://lkml.iu.edu/hypermail/linux/kernel/2502.2/02884.html)). Compiled here:

  ```asm
  movq %gs:__ref_stack_chk_guard(%rip), %rax
  ...
  subq %gs:__ref_stack_chk_guard(%rip), %rdx
  ```

This machine's kernel reports `CONFIG_STACKPROTECTOR_STRONG=y`. Kernel stacks have their own guard pages too (`VMAP_STACK`); see [[Kernel Security Hardening]] and [[Thread-Local Storage]].

### Windows GS Cookies

*Same idea, different defaults: a per-module cookie mixed with the frame, a documented "GS buffer" heuristic, and a fail-fast exit.*

- **The value.** `__security_cookie` is "computed once at module load" ([/GS docs](https://learn.microsoft.com/en-us/cpp/build/reference/gs-buffer-security-check)); the CRT entry calls `__security_init_cookie` if the loader hasn't. MSVC XORs it with `rbp`, because without that "leaking the reference cookie at any point during execution ... is sufficient to subvert GuardStack" ([MSDN Magazine](https://learn.microsoft.com/en-us/archive/msdn-magazine/2017/december/c-visual-c-support-for-stack-based-buffer-protection)). Clang targeting MSVC XORs with `rsp`, as the demo shows (`xorq %rsp, %rax`, then the same XOR before `callq __security_check_cookie`).
- **The heuristic.** A "GS buffer" is "an array that is larger than 4 bytes, has more than two elements, and has an element type that is not a pointer type", a pointer-free struct over 8 bytes, an `_alloca` buffer, or anything containing one. `char buf[4]` and `char *p[20]` don't count. `#pragma strict_gs_check(on)` protects regardless; in Howard's sample it raised protected functions "from 39 to 56 ... out of a total of 761" ([Howard](https://learn.microsoft.com/en-us/archive/blogs/michael_howard/hardening-stack-based-buffer-overrun-detection-in-vc-2005-sp1)). `/sdl` turns strict mode on everywhere.
- **Parameters.** "Vulnerable parameters" (pointers, references, structs with pointers) are copied in the prologue "below the storage area for any buffers", except in unoptimized builds, varargs and `naked` functions.
- **Failure.** `__report_gsfailure` calls `__fastfail` on Windows 8 and later, so no exception handler runs on the damaged stack. The check also runs during unwinding on 64-bit.
- **Defaults.** "/GS is on by default." Microsoft's own author measured at most 1.4% time and 0.4% image size in his experiments.

### The Fork Problem

*A canary is chosen once per process. `fork` copies the process, canary included, so every child of a pre-forking server shares one secret with its siblings, and crashing a child costs the attacker nothing.*

Reading `%fs:40` in a parent and two children, twice:

```text
parent pid 1210 canary da4bca3f5a50aa00
child  pid 1211 canary da4bca3f5a50aa00
child  pid 1212 canary da4bca3f5a50aa00
parent pid 1213 canary fab25a13267d4900
child  pid 1214 canary fab25a13267d4900
child  pid 1215 canary fab25a13267d4900
```

Each run gets a fresh canary (from `AT_RANDOM` at `exec`), the low byte is always `00`, and children inherit it unchanged. Against a server that forks per connection, the attacker overflows by exactly one byte past the buffer, tries all 256 values, and watches which connection doesn't die. Blind ROP's stack-reading phase against nginx took about 846 requests ([Bittau et al.](https://css.csail.mit.edu/6.566/2014/readings/brop.pdf)); the whole exploit took under 4,000.

Fixes, none of them mainstream defaults:

| Approach | What it does | Cost and catch |
|---|---|---|
| Re-exec workers | `fork` then `execve` gives each worker a new `AT_RANDOM` | Startup cost; the BROP paper notes servers that re-randomize defeat the attack |
| RenewSSP (Marco-Gisbert and Ripoll) | Preloaded library re-randomizes the canary each time a child is created | "Almost negligible" overhead, no recompilation ([RenewSSP](https://hmarco.org/renewssp/ssp_technical.html)) |
| DynaGuard (ACSAC 2015) | A per-thread **canary address buffer** records where each live canary is, so the child can rewrite all of them | About 1.2% with the GCC plugin; must keep the buffer right through exceptions and `longjmp` ([Petsios et al.](https://www.cs.columbia.edu/~angelos/Papers/2015/dynaguard.pdf)) |

The same weakness appears wherever one canary is shared across a crash boundary; the MSDN article mentions WSL's `fork` emulation in the same breath.

### SafeStack - Moving the Buffers Away

*Instead of guarding the boundary between buffers and the return address, put them on different stacks, so no overflow of one can reach the other.*

Clang's `-fsanitize=safe-stack` (from the [[Code-Pointer Integrity and SafeStack|Code-Pointer Integrity]] work that its documentation cites) splits each thread's stack in two. The **safe stack** (the normal `%rsp` stack) keeps return addresses, register spills and locals the compiler proves are only accessed safely; the **unsafe stack** gets "everything else", typically arrays and address-taken variables ([SafeStack docs](https://clang.llvm.org/docs/SafeStack.html)). The same `greet`:

```asm
greet:
    pushq %r14
    pushq %rbx
    pushq %rax
    movq  __safestack_unsafe_stack_ptr@GOTTPOFF(%rip), %rbx
    movq  %fs:(%rbx), %r14            # unsafe stack pointer (thread-local)
    leaq  -16(%r14), %rdi             # buf lives on the unsafe stack
    movq  %rdi, %fs:(%rbx)            # bump it
    callq strcpy@PLT
    movsbl -16(%r14), %eax
    movq  %r14, %fs:(%rbx)            # pop it
    ...
    retq
```

No canary and no check: `strcpy` can only overrun other unsafe-stack data. The docs report overhead "less than 0.1% on average". The limits are just as explicit: protection against arbitrary writes "is probabilistic and relies on randomization and information hiding" (the safe stack's address must stay secret), "an attacker can overwrite a function pointer on the heap or the unsafe stack", DSOs and `ucontext` aren't supported, and full control-flow protection "requires combining SafeStack with another mechanism" such as CFI. This machine's Clang 18 compiles it but ships no SafeStack runtime, so the demo is assembly only.

### Protecting the Return Address Without a Canary

*Canaries guard the return address indirectly. Three later designs guard it directly, and they catch a different set of bugs.*

| Mechanism | Where | How the return address is protected | Catches non-contiguous writes? |
|---|---|---|---|
| Canary | Any target | Tripwire between buffers and return address | No |
| ShadowCallStack (`-fsanitize=shadow-call-stack`) | AArch64 (Android, Linux kernel), RISC-V | Return address also saved on a separate stack via reserved `x18`; reloaded from there | Yes, if the shadow stack's location stays secret |
| Intel CET shadow stack (`-fcf-protection=return`) | x86-64 with hardware and OS support | Hardware keeps a write-protected copy; `ret` faults on mismatch | Yes |
| Arm [[Pointer Authentication|PAC]] (`-mbranch-protection=pac-ret`) | AArch64 v8.3+ | Return address signed with a key and the stack pointer before saving; `autiasp` fails if it changed | Yes, unless signatures can be forged or reused |

The ShadowCallStack version of `greet`:

```asm
greet:
    str  x30, [x18], #8      // push return address to the shadow stack
    ...
    bl   strcpy
    ...
    ldr  x30, [x18, #-8]!    // pop it back, ignoring the copy in the frame
    ret
```

Do these make canaries redundant? Depuydt, Gülmez, Nyman and Mühlberg tested GCC and Clang on the Juliet suite's sequential stack overflow cases in December 2024. At `-O2` the shadow stack alone detected more than canaries (GCC 1,102 vs 899; Clang 2,069 vs 1,880); at `-O0` the result reversed; 1,217 tests were caught only by the shadow stack and 163 only by canaries, mostly because canary builds also reorder the frame. Their fix was a Clang mode applying canary-style layout without the check (`-fstack-layout-all`), which caught the most of all ([arXiv 2412.16343](https://arxiv.org/pdf/2412.16343)). The lesson: the **layout** half of the stack protector is worth keeping even where hardware takes over the **check** half. See [[Control-Flow Integrity and Shadow Stacks]] and [[Hardware Memory Safety]].

### Rust and Swift

*Memory-safe languages need canaries less, but not never: unsafe code, FFI and the optimizer's own stack slots can still hold overflowable buffers.*

- **Rust.** Safe Rust can't overflow a stack array, so rustc emits no canaries by default. The unstable `-Z stack-protector` maps to LLVM's attributes. In the December 11, 2026 nightly (1.102), `rustc --print stack-protector-strategies` still lists `basic`, but the flag rejects it ("one of (`none` (default), `strong`, or `all`) was expected"), matching the merged-or-pending PR titled "Remove `-Z stack-protector=basic`" ([#165812](https://github.com/rust-lang/rust/pull/165812)). Strong mode protects functions with "a local variable of `[T; N]` type, regardless of `T` and `N`" or one whose address is taken, with the caveat that "a local variable being borrowed is not equivalent to its address being taken". A `[u8; 16]` passed to `black_box` got `%fs:40` and `__stack_chk_fail` under `strong` and nothing under `none`. `-C stack-protector` is not accepted on stable 1.97 or that nightly; a "Stabilize stack-protector (try 2)" PR exists ([#165704](https://github.com/rust-lang/rust/pull/165704); its current state could not be read here). RFC 3855's mitigation enforcement would make `-C stack-protector=strong` deny linking with crates built without it unless `-C allow-partial-mitigations=stack-protector` is given ([RFC 3855](https://rust-lang.github.io/rfcs/3855-mitigation-enforcement.html)), because mixed builds leave protection holes.
- **Swift.** Erik Eckstein's 2022 design protects only where Swift code can create a raw pointer to stack memory: `withUnsafeMutablePointer(to:)` on a local, stack addresses passed to C, stack-promoted class and array buffers, and `inout` values moved into local slots; SIL analysis finds `alloc_stack` with an `address_to_pointer` use, at about 5% code size if protection were unconditional ([Swift Forums, Sep 2022](https://forums.swift.org/t/stack-protectors-in-swift/60163)). Embedded Swift users in 2024 reported needing `-Xfrontend -disable-stack-protector` to drop the `__stack_chk_*` dependency ([Swift Forums](https://forums.swift.org/t/is-stack-protection-being-forced-on-always/69081)), which suggests it is on by default in recent toolchains; the first release with it is not confirmed here.

### What Canaries Cost

*Per protected call: a load, a store, a load-compare and a predictable branch. Overall: usually well under 1%, because most functions don't qualify.*

| Measurement | Result | Source |
|---|---|---|
| Kernel text size, regular vs strong | +0.33% vs +2.24% | [Cook, 2014](https://outflux.net/blog/archives/2014/01/) |
| SPEC CPU 2017, `-strong` (rate / speed) | 0.09% / 0.42% | [Depuydt et al.](https://arxiv.org/pdf/2412.16343) |
| SPEC CPU 2017, `-all` | 2.18% / 3.21% | Same |
| MSVC `/GS` with strict checks, worst program | 1.4% time, 0.4% image | [MSDN Magazine](https://learn.microsoft.com/en-us/archive/msdn-magazine/2017/december/c-visual-c-support-for-stack-based-buffer-protection) |
| ProPolice, perl / ctags / imapd (2000) | 4% / 1% / 0% | [Etoh and Yoda](https://dominoweb.draco.res.ibm.com/reports/rt0371.pdf) |
| Worst-case microbenchmark here: 2×10⁸ calls of a tiny function with a 32-byte buffer | 5.36–5.43 ns → 6.07–6.61 ns per call (three runs each) | This note |

The microbenchmark is the pathological case the MSDN author describes, "a program that spends most of its time calling protected functions that do little work": roughly one nanosecond and a few bytes of stack per call. Binary size is the other cost; Ubuntu's `/usr/bin/git` contains 2,142 calls to `__stack_chk_fail`, one per protected function (418 in `bash`, 198 in `python3.12`).

---

## ***Where It Is Now***

---

*As of December 2026: the strong heuristic is the de facto default for C and C++ on Linux and in kernels, `/GS` is on by default on Windows, the debate has moved to how canaries and shadow stacks should be combined, and Rust is close to a stable flag.*

- **GCC.** `-fstack-protector-strong` is on by default in Ubuntu 24.04's GCC 13.3 (`gcc -Q --help=common`, December 11, 2026). GCC 14's `-fhardened` umbrella enables `-fstack-protector-strong` with `_FORTIFY_SOURCE=3`, `_GLIBCXX_ASSERTIONS`, `-ftrivial-auto-var-init=zero`, PIE, full RELRO, `-fstack-clash-protection` and `-fcf-protection=full` on GNU/Linux ([GCC docs](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html); see [[Hardened C++ Standard Libraries]]).
- **Clang.** The driver default depends on the target: Clang 18 passes `-stack-protector 2` (strong) for OpenBSD and `1` (basic) for macOS, and none for generic Linux, FreeBSD or Android, where distributions and the NDK add flags. Ubuntu's Clang 18 emitted no canary for `greet` without flags, unlike Ubuntu's GCC.
- **MSVC.** `/GS` on by default; `/sdl` adds strict mode.
- **Linux kernel.** `CONFIG_STACKPROTECTOR_STRONG=y` on this machine's 6.18 kernel. The x86-64 canary moved off the fixed `%gs:40` slot to a per-CPU variable in 2025 ([Gerst](https://lkml.iu.edu/hypermail/linux/kernel/2502.2/02884.html)); arm64 uses per-task canaries through `sp_el0`. Rust code in the kernel relies on unstable `-Zsanitizer=shadow-call-stack` (arm64, riscv64) and kCFI flags, which the Rust project's 2026 goal aims to stabilize ([Rust project goals](https://goals.rust-lang.org/2026/rust-for-linux-compiler-features.html)).
- **Shadow stacks and their peers.** Where hardware shadow stacks are enabled, the 2024 measurements argue for keeping canary-style layout alongside them ([[Control-Flow Integrity and Shadow Stacks]]). Apple's Xcode Enhanced Security capability (documentation read December 2026) is built around pointer authentication, hardware memory tagging, typed allocation and zero-initialized stack variables, and does not list stack protector settings ([Apple](https://developer.apple.com/documentation/xcode/enabling-enhanced-security-for-your-app.md); [[Hardware Memory Safety]]).
- **Rust.** `-Z stack-protector` is still unstable in the December 11, 2026 nightly, with `basic` removed; stabilization as `-C stack-protector` with partial-mitigation enforcement is in review, state unconfirmed.
- **Swift.** Emits protectors where unsafe pointers to stack memory exist, on by default in recent toolchains.

---

## ***Trade-offs & Open Problems***

---

*A canary is cheap because it is narrow. Every widening (more functions, per-fork renewal, per-frame secrets) costs something, and some gaps can't be closed by a canary at all.*

- **Coverage versus cost.** Basic misses non-character arrays and address-taken scalars; all costs 2–3% on SPEC. Strong is the compromise, but its "address taken" test depends on what survives optimization, so the same source can be protected at `-O0` and not at `-O2`, or the reverse. The Juliet results show optimization also *removes* vulnerable code, so detection rates change with `-O` level.
- **Detection, not prevention.** A detected smash is still a crash. That converts code execution into denial of service; the MSDN author calls it mitigating "by introducing different potential vulnerabilities, in particular, DoS and data loss".
- **The secret must stay secret.** Format-string bugs, uninitialized-memory leaks and over-reads can disclose the canary; the zero low byte only stops string-based leaks. A process-wide canary is one leak away from useless for the whole process lifetime.
- **Fork.** Every pre-forking server shares one canary with all its children. Renewal schemes work but none ships by default; the practical fix is re-exec or an architecture that doesn't crash-and-retry for free.
- **Non-contiguous and intra-frame writes.** Indexed writes, pointer writes and same-struct overflows pass under the tripwire. Bounds checking (`-fbounds-safety`, hardened libraries, [[Sanitizers]]) and memory tagging address those; canaries can't.
- **Return-only check.** Corruption used before return, or in functions that `longjmp` out, is never checked. LLVM can also check before `noreturn` calls when a target asks for it.
- **ABI coupling.** The guard location is part of the platform ABI. Moving it (the x86-64 kernel's `%gs:40`) or changing it per thread needs compiler options and coordinated runtimes, and objects compiled with different `-mstack-protector-guard` settings can't be mixed.
- **Mixed builds.** One unprotected library leaves its frames unguarded; Rust's mitigation-enforcement RFC tries to make that a link-time error instead of a silent gap.
- **Canaries versus shadow stacks.** Hardware shadow stacks catch writes that skip the canary but not data-only attacks on locals; canary layout protects locals but not skipped writes. Whether toolchains should ship "layout without check" when shadow stacks are on, as Depuydt et al. propose, is open.

---

## ***Resources***

---

*Primary papers and design documents first, then compiler sources and documentation, then attacks on canaries, then alternatives.*

**Origins**

- Cowan et al., [StackGuard: Automatic Adaptive Detection and Prevention of Buffer-Overflow Attacks (USENIX Security 1998)](https://static.usenix.org/publications/library/proceedings/sec98/full_papers/cowan/cowan_html/cowan.html); [PDF](https://www.cs.purdue.edu/homes/xyzhang/fall07/Papers/stackguard.pdf).
- Hiroaki Etoh and Kunikazu Yoda, [Protecting from stack-smashing attacks (IBM RT0371, 2000)](https://dominoweb.draco.res.ibm.com/reports/rt0371.pdf): ProPolice and the safe frame model.

**GCC and LLVM**

- Jakub Jelinek / Richard Henderson, [reimplementation of IBM stack-smashing protector (Jun 2005)](https://gcc.gnu.org/pipermail/gcc-patches/2005-June/173977.html); [GCC 4.1 changes](https://gcc.gnu.org/gcc-4.1/changes.html).
- Han Shen, [Add a new option -fstack-protector-strong (Jun 2012)](https://gcc.gnu.org/pipermail/gcc-patches/2012-June/342007.html); Kees Cook, [-fstack-protector-strong (Jan 2014)](https://outflux.net/blog/archives/2014/01/).
- [GCC Instrumentation Options](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html): the levels and `-fhardened`.
- [LLVM StackProtector.cpp](https://llvm.googlesource.com/llvm-project/+/refs/heads/main/llvm/lib/CodeGen/StackProtector.cpp).
- Florian Weimer, [glibc canary zero byte (Oct 2016)](https://openwall.com/lists/oss-security/2016/10/31/1).
- Brian Gerst, [x86/stackprotector: per-CPU canary (Feb 2025)](https://lkml.iu.edu/hypermail/linux/kernel/2502.2/02884.html).

**Windows**

- Microsoft, [/GS (Buffer Security Check)](https://learn.microsoft.com/en-us/cpp/build/reference/gs-buffer-security-check).
- [Visual C++ Support for Stack-Based Buffer Protection (MSDN Magazine, Dec 2017)](https://learn.microsoft.com/en-us/archive/msdn-magazine/2017/december/c-visual-c-support-for-stack-based-buffer-protection).
- Michael Howard, [Hardening stack-based buffer overrun detection in VC++ 2005 SP1 (Apr 2007)](https://learn.microsoft.com/en-us/archive/blogs/michael_howard/hardening-stack-based-buffer-overrun-detection-in-vc-2005-sp1).

**Attacks and fork-safe canaries**

- Bittau et al., [Hacking Blind (IEEE S&P 2014)](https://crypto.stanford.edu/~dabo/abstracts/brop.html); [PDF](https://css.csail.mit.edu/6.566/2014/readings/brop.pdf).
- Hector Marco-Gisbert and Ismael Ripoll, [RenewSSP technical notes](https://hmarco.org/renewssp/ssp_technical.html).
- Petsios et al., [DynaGuard (ACSAC 2015)](https://www.cs.columbia.edu/~angelos/Papers/2015/dynaguard.pdf).

**Alternatives and comparisons**

- [Clang SafeStack documentation](https://clang.llvm.org/docs/SafeStack.html).
- Depuydt, Gülmez, Nyman and Mühlberg, [Do we still need canaries in the coal mine? (arXiv, Dec 2024)](https://arxiv.org/pdf/2412.16343).
- Apple, [Enabling enhanced security for your app](https://developer.apple.com/documentation/xcode/enabling-enhanced-security-for-your-app.md); Rust project, [Stabilize Rust for Linux compiler features (2026 goal)](https://goals.rust-lang.org/2026/rust-for-linux-compiler-features.html).

**Rust and Swift**

- [Unstable book: -Z stack-protector](https://doc.rust-lang.org/beta/unstable-book/compiler-flags/stack-protector.html); [RFC 3855, Mitigation enforcement](https://rust-lang.github.io/rfcs/3855-mitigation-enforcement.html); PRs [#165704 (stabilize, try 2)](https://github.com/rust-lang/rust/pull/165704) and [#165812 (remove basic)](https://github.com/rust-lang/rust/pull/165812), known here by title only (GitHub fetches were rate-limited).
- Erik Eckstein, [Stack protectors in Swift (Sep 2022)](https://forums.swift.org/t/stack-protectors-in-swift/60163); [Is stack protection being forced on always? (2023–2024)](https://forums.swift.org/t/is-stack-protection-being-forced-on-always/69081).

**Demos in this note** were run December 11, 2026 on Linux 6.18 x86-64 (Intel Xeon @ 2.10 GHz) with GCC 13.3.0 (Ubuntu 24.04), Clang 18.1.3 (including `--target=` cross assembly for i386, AArch64, RISC-V, Apple and Windows targets), rustc 1.97.0 and rustc 1.102.0-nightly (2026-12-11). The MSRC 2009 post on GS cookie effectiveness redirected to a generic blog index and was not used.

---

## ***Related Notes***

---

*The frame the canary sits in, the defences that complement it, and the runtime pieces that place the secret.*

- [[Calling Conventions and ABIs]]: frame records, where the return address lives on each ABI.
- [[Stack Frame Layout and Slot Coloring]]: how compilers order and share frame slots, which reordering builds on.
- [[Dynamic Stack Allocation and Stack Probes]]: the other stack hardening flag; `alloca` triggers protection under every level.
- [[Static Stack Usage Analysis]]: canaries and alignment add to every protected frame's size.
- [[Control-Flow Integrity and Shadow Stacks]]: CET, ShadowCallStack and PAC as direct return-address protection.
- [[Pointer Authentication]]: pac-ret, arm64e and the signed alternative to a canary, with the same fork problem for its keys.
- [[Code-Pointer Integrity and SafeStack]]: CPI, SafeStack's split stacks and ShadowCallStack, and the attacks on hiding their location.
- [[Spectre Mitigations in Compilers]] and [[Constant-Time Code Generation]]: other security transformations in the back end.
- [[Sanitizers]]: finding the overflows instead of tripping on them.
- [[Hardened C++ Standard Libraries]]: `-fhardened` and bounds-checked containers.
- [[Hardened Allocators and Type Isolation]]: the heap's equivalents (guard pages, canaries in allocators).
- [[Stack Unwinding and Exception Tables]]: why the check also runs during unwinding on Windows x64.
- [[Inlining]]: protection attributes merge upward when callees are inlined.
- [[Undefined Behavior and Compiler Semantics]]: a stack overflow is UB, and optimization can remove or reshape the vulnerable code.
- [[Thread-Local Storage]], [[Executable Loading and Dynamic Linking]] and [[Processes and Threads]]: `%fs:40`, `AT_RANDOM` and `fork`.
- [[Kernel Security Hardening]] and [[Hardware Memory Safety]]: the OS and hardware side.
