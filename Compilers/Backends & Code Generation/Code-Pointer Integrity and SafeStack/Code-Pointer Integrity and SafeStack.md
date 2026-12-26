---
tags:
  - compilers
  - backends
  - code-generation
  - security-hardening
  - code-pointer-integrity
  - safestack
  - shadow-call-stack
  - control-flow-hijacking
  - information-hiding
  - llvm
  - clang
  - fuchsia
  - android
  - linux
  - rust
status: complete
sources:
  - https://www.usenix.org/conference/osdi14/technical-sessions/presentation/kuznetsov
  - https://www.nebelwelt.net/files/14OSDI.pdf
  - https://dslab.epfl.ch/research/cpi
  - https://dslab.epfl.ch/research/cpi/CPI-OSDI14-redist-static.pdf
  - https://www.ieee-security.org/TC/SP2015/papers-archived/6949a781.pdf
  - https://www.usenix.org/conference/usenixsecurity16/technical-sessions/presentation/goktas
  - https://usenix.org/conference/usenixsecurity16/technical-sessions/presentation/oikonomopoulos
  - https://arxiv.org/pdf/1801.06822
  - https://ar5iv.labs.arxiv.org/html/1811.03165
  - https://clang.llvm.org/docs/SafeStack.html
  - https://clang.llvm.org/docs/ShadowCallStack.html
  - https://prereleases.llvm.org/7.0.0/rc1/tools/clang/docs/ShadowCallStack.html
  - https://llvm.org/doxygen/SafeStack_8cpp_source.html
  - https://lists.llvm.org/pipermail/all-commits/Week-of-Mon-20260608/305602.html
  - https://lists.llvm.org/pipermail/llvm-branch-commits/2026-May/093206.html
  - https://github.com/llvm/llvm-project/pull/190126
  - https://github.com/llvm/llvm-project/pull/164855
  - https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20251027/768699.html
  - https://fuchsia.googlesource.com/fuchsia/+show/02930bf563b779128de0a25695432be8a6d0e5c2/docs/concepts/kernel/safestack.md
  - https://fuchsia.googlesource.com/fuchsia/+/2201e1c981d19e54b0e690d458c1c66ae70bf551/docs/zircon/shadow_call_stack.md
  - https://source.android.com/docs/security/test/shadow-call-stack
  - https://lkml.iu.edu/hypermail/linux/kernel/2006.0/00749.html
  - https://lwn.net/Articles/912890/
  - https://www.phoronix.com/news/Dynamic-Shadow-Call-Stack-6.2
  - https://docs.kernel.org/arch/arm64/gcs.html
  - https://www.phoronix.com/news/Intel-Shadow-Stack-Linux-6.6
  - https://llvm.googlesource.com/llvm-project/+/92501396b42411d404729608d0456c9c29b06386
  - https://doc.rust-lang.org/nightly/unstable-book/compiler-flags/sanitizer.html
created: 2026-12-12
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Threat Model - Read and Write Anything|The Threat Model - Read and Write Anything]]
    - [[#Sensitive Pointers and the Type Rule|Sensitive Pointers and the Type Rule]]
    - [[#The Safe Region and How to Wall It Off|The Safe Region and How to Wall It Off]]
    - [[#When Is a Stack Slot Safe|When Is a Stack Slot Safe]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#CPI and CPS - Instrumenting Sensitive Loads and Stores|CPI and CPS - Instrumenting Sensitive Loads and Stores]]
    - [[#The Safe Pointer Store|The Safe Pointer Store]]
    - [[#SafeStack in LLVM - The Pass|SafeStack in LLVM - The Pass]]
    - [[#SafeStack in LLVM - The Runtime and the ABI|SafeStack in LLVM - The Runtime and the ABI]]
    - [[#SafeStack and the Stack Protector Together|SafeStack and the Stack Protector Together]]
    - [[#ShadowCallStack - A Second Stack for Return Addresses Only|ShadowCallStack - A Second Stack for Return Addresses Only]]
    - [[#Dynamic Shadow Call Stack in Linux|Dynamic Shadow Call Stack in Linux]]
    - [[#Attacks on Information Hiding|Attacks on Information Hiding]]
    - [[#Hardening the Safe Region - APM, MPK and Hardware|Hardening the Safe Region - APM, MPK and Hardware]]
    - [[#What It Costs|What It Costs]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Code-Pointer Integrity (CPI) is a compiler instrumentation that gives full memory safety to code pointers only, by moving them into an isolated "safe region" that ordinary loads and stores can't reach. Its cheapest piece, SafeStack, moves everything risky off the real stack, and it is the only piece that made it into a production compiler.*

- **The idea.** Hijacking control flow needs a corrupted code pointer. Kuznetsov, Szekeres, Payer, Candea, Sekar and Song (OSDI 2014) showed you don't need to make *every* pointer safe to stop that: protect the code pointers, plus the pointers that lead to them, and nothing else. On SPEC CPU2006 that meant at most 6.5% of memory accesses needed checks ([OSDI slides](https://dslab.epfl.ch/research/cpi/CPI-OSDI14-redist-static.pdf)).
- **Three levels.** **CPI** keeps sensitive pointers with bounds and temporal metadata in a *safe pointer store*: 8.4% average overhead on SPEC CPU2006. **CPS** (code-pointer separation) only moves code pointers to the safe region, without bounds: 1.9%. **Safe stack** splits each thread's stack into a safe stack (return addresses, spills, locals only touched at constant offsets) and an unsafe stack for everything else: 0.0% average ([paper, Table 1](https://www.nebelwelt.net/files/14OSDI.pdf)).
- **The catch.** On x86-64 the safe region is protected by *information hiding*: it sits at a random address and no pointer to it exists in normal memory. A year later, Evans et al. located it in about 6 seconds with 13 crashes against Nginx ([IEEE S&P 2015](https://www.ieee-security.org/TC/SP2015/papers-archived/6949a781.pdf)); later "thread spraying" and "allocation oracle" attacks found hidden regions in seconds. Hiding is a speed bump, not a wall.
- **What shipped.** Only SafeStack went upstream, in Clang as `-fsanitize=safe-stack` (2015). Its documentation still calls arbitrary-write protection "probabilistic". The sister feature **ShadowCallStack** (`-fsanitize=shadow-call-stack`) keeps a second copy of return addresses through a reserved register (`x18` on AArch64, `gp` on RISC-V); it protects the Linux arm64 kernel (since 5.8) and Android components.
- **Late 2026:** SafeStack is in maintenance with users mostly in Fuchsia's x86-64 ABI; in June 2026 LLVM added `<sanitizer/safestack_interface.h>` and deprecated the old `__builtin___get_unsafe_stack_*` builtins. ShadowCallStack is alive on AArch64, RISC-V and Hexagon. Hardware shadow stacks (Intel CET, Arm GCS, RISC-V Zicfiss) and [[Pointer Authentication]] are taking over the return-address job, and memory protection keys are the realistic way to wall off a safe region.

---

## ***The Problem***

---

*C and C++ let a single bad write change where the program jumps next. Full memory safety stops that but costs too much; control-flow integrity is cheap but leaves room. CPI looked for the cheapest point that still gives a guarantee.*

Every control-flow hijack (ROP, JOP, a vtable swap, a function-pointer overwrite) ends with the program loading an attacker-chosen value from memory and branching to it. The defences that existed in 2014 sat at two extremes:

| Approach | Guarantee | Cost (as reported) | Gap |
|---|---|---|---|
| Full spatial and temporal memory safety (SoftBound + CETS) | No corrupted pointer at all | "up to 4x slowdown" ([Evans et al.](https://www.ieee-security.org/TC/SP2015/papers-archived/6949a781.pdf)) | Too slow to deploy on C/C++ |
| [[Stack Protector and Canaries]] | Detects contiguous stack overflows at return | Well under 1% | Arbitrary writes skip the canary |
| ASLR, DEP | Attacker must find code first | ~0% | Any leak defeats ASLR |
| Control-flow integrity | Indirect branches go to *some* valid target | Low | Many valid targets remain; see [[Control-Flow Integrity and Shadow Stacks]] |

CPI's observation: memory safety is expensive because it checks every pointer, but only a small, statically identifiable set of pointers can change control flow. If the compiler guarantees that those pointers are only ever written by instructions that are *meant* to write them, the attacker can corrupt all the data they like and still not redirect execution. The slides put it as "Memory safety for code pointers only" ([OSDI slides](https://dslab.epfl.ch/research/cpi/CPI-OSDI14-redist-static.pdf)).

That leaves two engineering questions, which shape everything below: *which* pointers count, and *where* to keep them so that a buggy instruction elsewhere can't touch them.

---

## ***Foundations***

---

*Four pieces: what the attacker can do, which pointers are sensitive, where they live, and how a compiler decides a stack slot needs no protection.*

### The Threat Model - Read and Write Anything

The paper assumes the strongest realistic attacker: one that can read and write any memory location in the process (an arbitrary read/write primitive from a heap bug, use-after-free, format string and so on), but can't modify code (W^X holds) and can't tamper with the compiler or loader. The goal is to stop *control-flow hijacking* under that attacker. It doesn't promise to stop data-only attacks, where corrupting a non-pointer value (a privilege flag, a length) changes behaviour without any illegal jump.

Against an arbitrary-write attacker a canary means nothing: the attacker writes the return address directly and never touches the canary. Something has to be *out of reach*.

### Sensitive Pointers and the Type Rule

CPI decides statically, from C/C++ types, which pointers are sensitive. The paper's rule (§3.2.1 and Fig. 7, [paper](https://www.nebelwelt.net/files/14OSDI.pdf)):

$$
\mathrm{sens}(\tau) \iff
\tau \text{ is a function pointer}
\;\lor\; \tau \in \{\texttt{void*}, \texttt{char*}, \text{opaque struct*}\}
\;\lor\; \big(\tau = \sigma{*} \land \mathrm{sens}(\sigma)\big)
\;\lor\; \big(\tau = \texttt{struct}\{f_1{:}\,\sigma_1,\dots\} \land \exists i.\ \mathrm{sens}(\sigma_i)\big)
$$

*In words:* a pointer is sensitive if it is a code pointer, a pointer to something sensitive, a pointer to a struct that contains something sensitive, or a "universal" pointer (`void*`, `char*`, a pointer to a forward-declared struct) that could be cast to any of those.

| Type | Sensitive under CPI? | Why |
|---|---|---|
| `int`, `double` | No | Not a pointer |
| `int *` | No | Can't reach a code pointer |
| `void (*)(int)` | Yes | Code pointer |
| `struct handler *` where `handler` has a function-pointer field | Yes | Points to a struct with a sensitive member |
| `struct handler **` | Yes | Pointer to a sensitive pointer |
| `void *` | Yes | Universal; might hold any of the above |
| `char *` | Yes, except heuristically for string uses | `char*` passed to libc string functions or assigned string constants is treated as a string, not a universal pointer |

CPS, the cheaper variant, uses only the first row: code pointers themselves. The paper argues over-approximation "doesn't hurt security, it only affects performance" ([slides](https://dslab.epfl.ch/research/cpi/CPI-OSDI14-redist-static.pdf)). The `char*` heuristic is the one place where under-approximation could creep in; the authors say they "never observed" a false report from it ([paper](https://www.nebelwelt.net/files/14OSDI.pdf)).

### The Safe Region and How to Wall It Off

The *safe region* holds the safe pointer store and every thread's safe stack. Whatever isolates it has to stop ordinary instructions from reaching it while leaving the instrumented ones fast. The paper and its follow-ups considered:

| Mechanism | Where | Strength | Cost |
|---|---|---|---|
| Segmentation | x86-32 | Deterministic: a dedicated segment register addresses the safe region, other segment limits exclude it | Near zero; x86-64 dropped segment limits |
| Information hiding | x86-64 (the prototype's default), any 64-bit target | Probabilistic: random base, huge sparse region, no pointer to it in regular memory | Near zero |
| [[Software Fault Isolation]] | Any | Deterministic: mask or check every *unsafe* store's address | Extra instructions on most stores |
| Memory protection keys (Intel MPK) | x86-64 since Skylake-SP | Deterministic per thread: the region is write-disabled except inside instrumented code | `WRPKRU` costs "11–260 cycles" ([ERIM](https://arxiv.org/pdf/1801.06822)) |

The paper's x86-64 argument for hiding was the 48-bit address space: the safe region is a needle the attacker can't afford to search for. The 2015 attack showed the haystack was much smaller than assumed (see [[#Attacks on Information Hiding|Attacks on Information Hiding]]).

```mermaid
flowchart LR
    subgraph Regular["Regular memory (attacker can read/write)"]
        H["Heap objects<br/>data fields"]
        U["Unsafe stacks<br/>arrays, address-taken locals"]
        G["Globals"]
    end
    subgraph Safe["Safe region (hidden or isolated)"]
        S["Safe pointer store<br/>value | lower | upper | id"]
        SS["Safe stacks<br/>return addresses, spills, scalar locals"]
    end
    I["Instrumented code<br/>(compiler-emitted accesses)"] -->|sensitive loads/stores| S
    I -->|"%rsp-relative"| SS
    I -->|everything else| Regular
    Bug["Memory bug<br/>(arbitrary write)"] -.->|can reach| Regular
    Bug -.->|"must first find it"| Safe
```

### When Is a Stack Slot Safe

The safe stack is the same idea applied to the stack. A local is safe if the compiler can prove every access to it stays inside it and its address never leaves the function. The paper's criterion: objects "used only inside their function and only through the stack pointer at a constant offset" are "proven-safe", so they need no checks; return addresses and register spills always qualify ([paper](https://www.nebelwelt.net/files/14OSDI.pdf)). LLVM's implementation states it in IR terms, roughly:

$$
\mathrm{safe}(a) \iff \forall u \in \mathrm{uses}^{*}(a):\ \big[\mathrm{off}_u,\ \mathrm{off}_u + \mathrm{size}_u\big) \subseteq [0, |a|) \ \land\ u \text{ does not capture } a
$$

*In words:* every load or store reached through the alloca (following GEPs, casts and phis) must provably fall inside the object, checked with scalar evolution ranges, and the pointer must never be stored, returned, or passed to a call that might keep or use it. That is the same "doesn't escape" question [[Escape Analysis]] asks, answered conservatively and locally, and the same `HasAddressTaken` flavour of analysis that `-fstack-protector-strong` uses to decide which frames get a canary.

---

## ***How We Got Here***

---

*From a research prototype that protected all of FreeBSD to one surviving flag, while hardware slowly absorbed the return-address half of the job.*

```mermaid
timeline
    title Code-pointer protection by isolation
    2014 : CPI, CPS and safe stack at OSDI (Levee prototype on LLVM; FreeBSD userspace rebuilt)
    2015 : Missing the Point(er) locates the hidden safe region (IEEE S&P) : SafeStack lands in Clang
    2016 : Thread spraying and allocation oracles find hidden regions in seconds (USENIX Security)
    2018 : ShadowCallStack documented in Clang 7
    2019 : LLVM 9 removes x86-64 ShadowCallStack : ERIM puts CPI's safe region behind MPK : SoK on shadow stacks
    2020 : Linux 5.8 adds Clang ShadowCallStack for arm64
    2022 : Dynamic shadow call stack for arm64 (Linux 6.2 merge window)
    2025 : Fuchsia drops the SafeStack ABI slot on non-x86-64 machines
    2026 : SafeStack public interface header and deprecated builtins (June)
```

- **2014, the paper.** The Levee prototype (clang front end for types, LLVM passes for CPI, CPS and SafeStack, and a runtime for the safe heap and stacks) rebuilt the FreeBSD userspace and "more than 100 packages", and both CPS and CPI stopped every attack in the RIPE benchmark ([slides](https://dslab.epfl.ch/research/cpi/CPI-OSDI14-redist-static.pdf)).
- **2015, the attack.** Evans, Fingeret, González, Otgonbaatar, Tang, Shrobe, Sidiroglou-Douskos, Rinard and Okhravi attacked the published implementation, calling it an "early preview" whose tables sat at guessable or leakable places ([IEEE S&P 2015](https://www.ieee-security.org/TC/SP2015/papers-archived/6949a781.pdf)). The same year, SafeStack, the part with nothing to look up at run time, went into upstream Clang.
- **2016, the general case.** Two USENIX Security papers showed hidden regions in general, not just CPI's, could be found quickly: Göktaş et al. by forcing the program to create many of them, Oikonomopoulos et al. by measuring how much memory is left between them.
- **2018 to 2022, the return address alone.** Google built ShadowCallStack: just return addresses, through a register so the shadow stack's address need not appear in memory. The x86-64 version was dropped in LLVM 9 after "critical performance and security deficiencies" were found evaluating it with Chromium; AArch64, where `x18` is a spare platform register, became its home ([Clang docs](https://clang.llvm.org/docs/ShadowCallStack.html)).
- **2019 onward, real walls.** ERIM showed MPK could isolate CPI's safe region deterministically at a few percent extra cost; Intel CET, Arm GCS and RISC-V Zicfiss made the shadow stack a hardware feature.

---

## ***How It Works***

---

*Most of this is about which accesses get rewritten and where the second stack's pointer lives. Every assembly listing below was produced on December 12, 2026 with Ubuntu Clang 18.1.3; CPI and CPS are shown as illustrative pseudo-code because Levee is not available here.*

### CPI and CPS - Instrumenting Sensitive Loads and Stores

Take a struct with a function pointer:

```c
struct handler { void (*fn)(int); char name[16]; };

void install(struct handler *h, void (*f)(int)) { h->fn = f; }
void run(struct handler *h, int x)              { h->fn(x); }
```

A `strcpy` into `name` that runs past 16 bytes, or an arbitrary write anywhere, can overwrite `h->fn`. Under CPI the compiler rewrites every load and store whose type is sensitive. Conceptually:

```c
/* Illustrative only: what CPI's instrumentation does, not Levee's real API. */
void install(struct handler *h, void (*f)(int)) {
    /* key = address of the field in regular memory */
    safe_store_set(&h->fn, f, /*lower*/ f, /*upper*/ f + 1, /*id*/ CODE);
}
void run(struct handler *h, int x) {
    entry e = safe_store_get(&h->fn);     /* value + metadata from the safe region */
    if (!in_bounds(e) || !live(e.id)) abort();
    e.value(x);                           /* call through the safe copy */
}
```

The slot inside `struct handler` in regular memory is no longer what the program trusts; the attacker can overwrite it freely. To change the call target they must write the safe store, which they can't address. CPS does the same split without the bounds and temporal metadata, and only for code pointers, which is why it costs a quarter as much. The paper's debug mode keeps both copies, so non-instrumented code that reads the regular slot still works ([paper](https://www.nebelwelt.net/files/14OSDI.pdf)).

Sensitive pointers also get checked on *dereference* under CPI: if `p` is a `struct handler *`, a store through `p->name` is bounds-checked, because `p` is sensitive (it leads to a code pointer). That is where the extra cost over CPS comes from: on SPEC CPU2006 CPS instrumented 2.5% of memory accesses, CPI up to 6.5% ([slides](https://dslab.epfl.ch/research/cpi/CPI-OSDI14-redist-static.pdf)).

### The Safe Pointer Store

The store maps "address of the pointer in regular memory" to "value | upper | lower | id" ([paper, Fig. 2](https://www.nebelwelt.net/files/14OSDI.pdf)). Levee had three layouts, and Evans et al. examined each ([IEEE S&P 2015](https://www.ieee-security.org/TC/SP2015/papers-archived/6949a781.pdf)):

| Layout | Shape | Where its base pointer was kept in the preview | Weakness found |
|---|---|---|---|
| `simpletable` (default) | Direct-mapped array: entry index from the pointer's address | Fixed address, recorded in `__llvm__cpi_table` at a fixed data-segment offset | Readable by anyone who can read the data segment |
| `hashtable` | Hash table | `mmap`ed, address in a local variable | Relies on mmap randomization |
| `lookuptable` | Multi-level table like a page table | `mmap`ed | Same |

Direct mapping is what made the region huge (the attack paper cites 2^42 bytes) and therefore "hideable", but also cheap to locate once you know mmap's entropy. Memory cost reflects the same trade: median 2.1% (hash table) or 5.6% (array) for CPS, and 13.9% (hash table) or 105% (array) for CPI ([paper](https://www.nebelwelt.net/files/14OSDI.pdf)).

### SafeStack in LLVM - The Pass

SafeStack is a codegen-time IR pass (`llvm/lib/CodeGen/SafeStack.cpp`) that runs on functions carrying the `safestack` attribute. For each alloca it walks every use ([LLVM source](https://llvm.org/doxygen/SafeStack_8cpp_source.html)):

| Use of the alloca's address | Verdict |
|---|---|
| Load or store at an offset scalar evolution proves in `[0, size)` | Safe |
| Storing the *address itself* somewhere | Unsafe ("Stored the pointer - conservatively assume it may be unsafe") |
| `ret` of the address | Unsafe ("Information leak") |
| `memcpy`/`memset` with constant, in-range length | Safe; non-constant length is unsafe |
| Call argument | Safe only if `nocapture` and the callee doesn't access memory through it; otherwise unsafe |
| GEP, cast, phi | Follow its uses |

Unsafe allocas move to a frame on the unsafe stack; safe ones stay on the native stack. A real example:

```c
void fill(int *);
int pick(int i) {
  int x;                 /* address escapes to fill(): unsafe */
  int a[4] = {1,2,3,4};  /* constant, folded into a global by -O2 */
  fill(&x);
  return x + a[i & 3];
}
```

IR at `-O2` before the pass: `x` is an ordinary alloca.

```llvm
define i32 @pick(i32 %0) {
  %2 = alloca i32, align 4
  call void @fill(ptr nonnull %2)
  %3 = load i32, ptr %2, align 4
  ...
```

After `safe-stack` (`llc -print-after=safe-stack`): the alloca is gone, replaced by a slot carved out of the thread's unsafe stack, which is bumped on entry and restored before `ret`.

```llvm
define i32 @pick(i32 %0) {
  %unsafe_stack_ptr = load ptr, ptr @__safestack_unsafe_stack_ptr, align 8
  %unsafe_stack_static_top = getelementptr i8, ptr %unsafe_stack_ptr, i32 -16
  store ptr %unsafe_stack_static_top, ptr @__safestack_unsafe_stack_ptr, align 8
  %2 = getelementptr i8, ptr %unsafe_stack_ptr, i32 -4     ; x
  call void @fill(ptr noundef nonnull %2)
  ...
  store ptr %unsafe_stack_ptr, ptr @__safestack_unsafe_stack_ptr, align 8
  ret i32 %9
}
```

A function whose locals all stay safe gets no instrumentation at all; a scalar loop such as `int sum(int n)` compiled to the same code with and without the flag. The paper's estimate was that "less than 25% of functions need such additional stack frames", though its own table ranged from 6.9% (omnetpp) to 75.8% (namd) per benchmark ([paper, Table 2](https://www.nebelwelt.net/files/14OSDI.pdf)).

The pass also does its own [[Stack Frame Layout and Slot Coloring|stack coloring]] for the unsafe frame (lifetime markers are consumed, so the later machine-level coloring doesn't run on these slots), moves dynamic allocas and `stacksave`/`stackrestore` onto the unsafe stack, and after every `setjmp`-like call and every landing pad reloads the unsafe stack pointer from a copy kept on the safe stack, because "the runtime (setjmp and unwind code) is not aware of the unsafe stack" ([LLVM source](https://llvm.org/doxygen/SafeStack_8cpp_source.html)). See [[Stack Unwinding and Exception Tables]] and [[Dynamic Stack Allocation and Stack Probes]].

### SafeStack in LLVM - The Runtime and the ABI

The unsafe stack pointer is per-thread state, so where it lives is an ABI decision:

- **x86-64 Linux and the BSDs.** A thread-local variable `__safestack_unsafe_stack_ptr` in compiler-rt, accessed with initial-exec TLS. On x86-64 the function bump is three instructions:

```asm
greet:
    movq  __safestack_unsafe_stack_ptr@GOTTPOFF(%rip), %r14
    movq  %fs:(%r14), %r15       # current unsafe SP
    leaq  -64(%r15), %rbx        # char buf[64] lives here
    movq  %rbx, %fs:(%r14)       # bump
    ...                          # strcpy(buf, name); use(buf);
    movq  %r15, %fs:(%r14)       # restore
    retq
```

- **Fuchsia.** A fixed slot at a known offset from the thread pointer, `%fs:ZX_TLS_UNSAFE_SP_OFFSET` in user mode and `%gs:ZX_TLS_UNSAFE_SP_OFFSET` in the kernel; Zircon's context switch saves and restores it, and its `setjmp`/`longjmp` handle it automatically ([Fuchsia SafeStack doc](https://fuchsia.googlesource.com/fuchsia/+show/02930bf563b779128de0a25695432be8a6d0e5c2/docs/concepts/kernel/safestack.md)). SafeStack was the default for `*-fuchsia` targets, kernel included.
- **Targets that call a function instead.** The pass can ask the target for a call returning the slot's address (`__safestack_pointer_address`), which LLVM routed through its runtime-libcall tables in 2025 ([LLVM commit](https://llvm.googlesource.com/llvm-project/+/92501396b42411d404729608d0456c9c29b06386)).

The compiler-rt runtime allocates an unsafe stack for the main thread and wraps `pthread_create` so each new thread gets one. That wrapper is the source of the documented limits: "Linking a DSO with SafeStack is not currently supported", programs using `ucontext.h` aren't supported, and signal handlers on a `sigaltstack()` "must not use the unsafe stack" ([Clang docs](https://clang.llvm.org/docs/SafeStack.html)). In April 2026 a PR reported that a statically linked SafeStack binary crashes at address 0 because `dlsym` finds no "next" `pthread_create`; the proposed fix falls back to a weak symbol ([PR #190126](https://github.com/llvm/llvm-project/pull/190126); merge state not confirmed here).

### SafeStack and the Stack Protector Together

The two compose. With `-fstack-protector-strong -fsanitize=safe-stack`, the pass puts the canary at the top of the *unsafe* frame, so an overflow of `buf` that would run into the caller's unsafe objects trips it:

```asm
greet:
    movq  __safestack_unsafe_stack_ptr@GOTTPOFF(%rip), %r14
    movq  %fs:(%r14), %r15
    leaq  -80(%r15), %rbx
    movq  %rbx, %fs:(%r14)
    movq  %fs:40, %r12           # canary, kept in a callee-saved register
    movq  %r12, -8(%r15)         # ...and written at the top of the unsafe frame
    ...                          # strcpy, use
    cmpq  -8(%r15), %r12
    jne   .LBB1_2                # -> __stack_chk_fail
```

The return address needs no canary any more (it is on the safe stack); what the canary now protects is *unsafe data from other unsafe data*. The comparison copy lives in a register or a safe-stack spill, never on the unsafe stack. See [[Stack Protector and Canaries]] for the canary itself.

### ShadowCallStack - A Second Stack for Return Addresses Only

ShadowCallStack keeps the normal frame (so unwinders and debuggers still work) and adds a second copy of the return address on a separate stack addressed by a reserved register. The return actually uses the shadow copy. Same tiny function on three targets:

```c
int g(int);
int f(int x) { return g(x) + 1; }
```

AArch64, `-O2 -ffixed-x18 -fsanitize=shadow-call-stack`:

```asm
f:
    str  x30, [x18], #8          // push LR to the shadow stack (post-increment)
    stp  x29, x30, [sp, #-16]!   // normal frame record, kept for unwinding
    mov  x29, sp
    bl   g
    add  w0, w0, #1
    ldp  x29, x30, [sp], #16
    ldr  x30, [x18, #-8]!        // reload LR from the shadow stack, overriding the frame copy
    ret
```

RISC-V 64, where `gp` (`x3`) plays `x18`'s role:

```asm
f:
    addi gp, gp, 8
    sd   ra, -8(gp)              # push ra
    ...
    call g
    ...
    ld   ra, -8(gp)              # reload ra from the shadow stack
    addi gp, gp, -8
    ret
```

The design choices, from the [Clang docs](https://clang.llvm.org/docs/ShadowCallStack.html), [Android docs](https://source.android.com/docs/security/test/shadow-call-stack) and an older [Zircon doc](https://fuchsia.googlesource.com/fuchsia/+/2201e1c981d19e54b0e690d458c1c66ae70bf551/docs/zircon/shadow_call_stack.md):

- **The pointer lives in a register.** Because `x18` holds the address, it "need not be stored in memory", so a runtime can keep the shadow stack's location hidden from an attacker who can read arbitrary memory. It is still information hiding; the docs note side channels "could still reveal" the address.
- **The register must be reserved everywhere.** Android, Darwin, Fuchsia and Windows reserve `x18`; elsewhere you must pass `-ffixed-x18`, and Clang refuses the flag without it ("only allowed with '-ffixed-x18'", observed here). Any uninstrumented library that clobbers `x18` breaks it, which is why Android recommends SCS only in self-contained components.
- **No runtime in compiler-rt.** The OS or libc allocates the shadow stacks (bionic does). Zircon's shadow stacks were one page with guard pages on both sides, enough for 512 frames.
- **Leaf functions skip it.** Only non-leaf prologues push to the shadow stack ([Android docs](https://source.android.com/docs/security/test/shadow-call-stack)); a leaf never spills the link register, so there is nothing to protect.
- **Hexagon** uses `r18` by default, selectable from `r16`–`r27` with `-mscs-reg=`.
- **On RISC-V with Zicfiss**, the hardware `ssp` register and shadow-stack instructions replace the software sequence under `-fcf-protection=return`.

A trap worth knowing: on x86-64 this Clang 18 accepts `-fsanitize=shadow-call-stack` without a warning and emits no instrumentation at all (`f` was `pushq/callq/popq/retq` either way). The x86-64 back end was removed in LLVM 9; the flag simply does nothing there.

### Dynamic Shadow Call Stack in Linux

The arm64 Linux kernel supports Clang's ShadowCallStack since 5.8 ([arm64 pull for 5.8](https://lkml.iu.edu/hypermail/linux/kernel/2006.0/00749.html)). Running both SCS and [[Pointer Authentication|pac-ret]] is redundant, but a distribution kernel must run on cores with and without PAC. Ard Biesheuvel's dynamic SCS (merged for 6.2) builds the kernel with pac-ret, and at boot, "only if neither [PAC nor BTI] are supported", rewrites each `PACIASP`/`AUTIASP` into an SCS push or pop involving `x30`, a "1:1" conversion. It finds them through the DWARF CFI that already records where the return address is signed, rather than scanning every instruction ([LWN](https://lwn.net/Articles/912890/), [Phoronix](https://www.phoronix.com/news/Dynamic-Shadow-Call-Stack-6.2)). One binary, the strongest available protection on each machine.

### Attacks on Information Hiding

*Every isolation scheme above except segmentation and MPK depends on the attacker not knowing an address. Three attack families showed how quickly that breaks.*

| Attack | Primitive | Result |
|---|---|---|
| Missing the Point(er) (Evans et al., S&P 2015) | Data-pointer overwrite that controls a loop bound in Nginx 1.6.2; timing side channel, or crash-and-retry binary search | Mmap base has "28 bits of entropy, not 48". Crash-tolerant variant: about **6 seconds, 13 crashes** (11 binary-search, 2 to find libc). Crash-free timing variant: about **98 hours** ([paper](https://www.ieee-security.org/TC/SP2015/papers-archived/6949a781.pdf)) |
| Undermining Information Hiding (Göktaş et al., USENIX Security 2016) | **Thread spraying**: make the victim create many threads, so many hidden safe stacks exist | Hidden information "such as CPI's SafeStacks" found "in seconds" in Firefox, Chrome and MySQL ([abstract](https://www.usenix.org/conference/usenixsecurity16/technical-sessions/presentation/goktas)) |
| Poking Holes in Information Hiding (Oikonomopoulos et al., USENIX Security 2016) | **Allocation oracles**: repeatedly allocate large chunks to measure unmapped holes | Infer hidden regions' location "with few or no side-effects" on 32- and 64-bit Linux ([abstract](https://usenix.org/conference/usenixsecurity16/technical-sessions/presentation/oikonomopoulos)) |

The pattern is the same as for canaries in forking servers (see [[Stack Protector and Canaries]]) and for [[Pointer Authentication|PAC]] brute force: a secret that survives a crash, plus an oracle that reveals one bit at a time, loses. Evans et al. also tried cheaper mitigations: a smaller hash-table safe region cost 17% average on SPECint, 131% on omnetpp, and broke three benchmarks.

### Hardening the Safe Region - APM, MPK and Hardware

| Defence | How | Reported cost |
|---|---|---|
| APM (Göktaş et al. 2016) | Authenticating Page Mapper: a user-level page-fault handler that authenticates accesses to hidden pages | 0.0% added to SafeStack, 1.4% with CPI on SPEC CPU2006 ([abstract](https://www.usenix.org/conference/usenixsecurity16/technical-sessions/presentation/goktas)) |
| ERIM (Vahldiek-Oberwagner et al., USENIX Security 2019) | MPK: safe region write-disabled; instrumented writes wrapped in a `WRPKRU` call gate | CPI 4.7% → 5.3%, CPS 1.1% → 2.4% (geomean); omnetpp +144%, xalancbmk +52% from 1.6×10⁷–8.9×10⁷ switches per second ([ERIM](https://arxiv.org/pdf/1801.06822)) |
| Compact register-based shadow stack (Burow et al., S&P 2019) | ShadowCallStack-style, info-hidden | 3.65% SPEC CPU2006 without comparison, 4.31% with fault epilogue; MPX 12.12%, MPK 61.18% for per-call protection ([SoK](https://ar5iv.labs.arxiv.org/html/1811.03165)) |
| Hardware shadow stacks | Intel CET, Arm GCS, RISC-V Zicfiss: the CPU keeps and checks the copy in pages ordinary stores can't write | Covered in [[Control-Flow Integrity and Shadow Stacks]] and [[Kernel Security Hardening]] |

The SoK's numbers explain the field's direction: switching a protection domain on every call and return (MPK) is too expensive for a shadow stack, so software shadow stacks stayed with hiding, and real integrity had to come from hardware. CPI's safe pointer store is written far less often than a return address, which is why MPK suits it better.

### What It Costs

SPEC CPU2006 averages from the paper, plus the Phoronix suite on FreeBSD ([paper](https://www.nebelwelt.net/files/14OSDI.pdf), [slides](https://dslab.epfl.ch/research/cpi/CPI-OSDI14-redist-static.pdf)):

| Level | SPEC CPU2006 (avg) | Phoronix (FreeBSD) | Memory (median) | Accesses instrumented |
|---|---|---|---|---|
| Safe stack | 0.0% (max 4.1%; faster in 9 of 19) | 0.01% | 0.1% | none checked |
| CPS | 1.9% | 0.5% | 2.1–5.6% | 2.5% |
| CPI | 8.4% | 10.5% | 13.9–105% | ≤ 6.5% |

SafeStack can come out *faster* than baseline; a plausible reason (not measured in the paper) is that the native frame shrinks to scalars and spills while arrays move away. Its costs that matter in practice are compatibility, not cycles. The perlbench CPS overhead came from its opcode dispatch through function pointers, which is exactly the instrumented case.

---

## ***Where It Is Now***

---

*As of December 12, 2026: full CPI remains a research design; SafeStack is a maintained niche; ShadowCallStack is deployed on Arm; hardware shadow stacks and PAC are doing the return-address job on new systems.*

- **CPI and CPS.** Never upstreamed. The research line continues through MPK-based isolation and hardware capability work (see [[Hardware Memory Safety]] for CHERI and memory tagging, which make the "safe region" a property of every pointer instead of a place).
- **SafeStack in LLVM.** Tested "on Linux, NetBSD, FreeBSD and macOS" per its docs ([Clang docs](https://clang.llvm.org/docs/SafeStack.html)). 2026 work is cleanup by Jakob Koschel: a PR in May allocating an unsafe `sigaltstack` ([PR #196969 notice](https://lists.llvm.org/pipermail/llvm-branch-commits/2026-May/093206.html)), and commit `69215c5` on June 9 adding `<sanitizer/safestack_interface.h>` with `__safestack_get_unsafe_stack_ptr/bottom/top()` and deprecating the four `__builtin___get_unsafe_stack_*` builtins ([commit notice](https://lists.llvm.org/pipermail/all-commits/Week-of-Mon-20260608/305602.html)). On the April static-linking PR, MaskRay asked what kind of application runs with SafeStack; no answer appears in the thread ([PR #190126](https://github.com/llvm/llvm-project/pull/190126)).
- **Fuchsia.** In October 2025 Roland McGrath's PR stated "The Fuchsia Compiler ABI will no longer provide the unsafe stack for SafeStack on machines other than x86-64", noting targets that default to ShadowCallStack don't need it ([PR #164855](https://github.com/llvm/llvm-project/pull/164855)); a follow-up restored x86-32 Fuchsia support ([PR #165471 notice](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20251027/768699.html)). The rationale was not given in what could be read.
- **ShadowCallStack.** Implemented for AArch64, RISC-V and Hexagon ([Clang docs](https://clang.llvm.org/docs/ShadowCallStack.html)). Used by the arm64 Linux kernel (`CONFIG_SHADOW_CALL_STACK`, dynamic SCS since 6.2) and by Android, kernel and opt-in userspace components (`sanitize: { scs: true }`) ([Android docs](https://source.android.com/docs/security/test/shadow-call-stack)).
- **Rust.** Both are unstable: `-Zsanitizer=safestack` on `x86_64-unknown-linux-gnu` only, `-Zsanitizer=shadow-call-stack` on Android, Fuchsia and bare-metal AArch64 (the last needs `-Zfixed-x18`) and on RISC-V targets; the Unstable Book lists SafeStack among sanitizers that "may be used in production" ([Unstable Book](https://doc.rust-lang.org/nightly/unstable-book/compiler-flags/sanitizer.html)).
- **Hardware takes the return address.** Linux has had x86 user shadow stacks since 6.6 ([Phoronix](https://www.phoronix.com/news/Intel-Shadow-Stack-Linux-6.6)) and Arm's Guarded Control Stack, a hardware shadow stack enabled per thread with `prctl(PR_SET_SHADOW_STACK_STATUS)`, since 6.13 ([kernel GCS docs](https://docs.kernel.org/arch/arm64/gcs.html)). Where those exist, the software ShadowCallStack and the "return address" half of SafeStack have little left to do; SafeStack's other half, keeping overflowable locals away from spills and safe scalars, has no hardware equivalent.

---

## ***Trade-offs & Open Problems***

---

*The ideas are sound; the isolation underneath them was the weak point, and compatibility costs decided adoption.*

- **Hiding is not isolation.** Every attack above beat a secret address, not the instrumentation. A deterministic wall (segments, SFI, MPK, hardware shadow stacks, capabilities) turns CPI's argument into a guarantee; hiding turns it into a probability that crash-tolerant servers and spray-able browsers erode.
- **Only code pointers.** CPI deliberately ignores data-only attacks: overwriting `is_admin`, a length or a file name changes behaviour with no illegal jump. Full memory safety, [[Sanitizers]] in testing, hardened libraries and memory-safe languages cover what CPI chooses not to.
- **The type rule and real C.** `void*` and `char*` being sensitive drags many pointers into the safe store; type confusion through casts or unions, and uninstrumented code that writes a sensitive slot, can make the two copies disagree. CPS sidesteps most of this by protecting less.
- **ABI reach.** SafeStack needs every thread to get an unsafe stack and every non-local exit to restore its pointer: DSOs, `ucontext`, green threads and custom context switches (see [[Green Threads and Virtual Threads]]) all need explicit support. ShadowCallStack needs a register reserved by the whole process, which is easy on Android, Fuchsia and Darwin and hard on a general Linux distribution that loads arbitrary prebuilt code.
- **Silent no-ops.** A hardening flag that compiles cleanly and does nothing (ShadowCallStack on x86-64 in this Clang 18) is worse than an error; build systems need to check that the protection they asked for exists.
- **Information leaks through the safe side.** The safe stack still holds spills of pointers to unsafe-stack objects, and side channels ([[Transient Execution Attacks and Mitigations]], [[Spectre Mitigations in Compilers]]) can read what plain loads can't. The original evaluation predates speculative-execution attacks.
- **Open question:** is there a cheap, deterministic, portable isolation primitive for a *data* region that is written often? MPK is per-thread and x86-only at useful speed; CHERI and memory tagging change the question rather than answer it.

---

## ***Resources***

---

*Primary sources first, then attacks and defences, then the shipping implementations.*

**The design**
- Kuznetsov, Szekeres, Payer, Candea, Sekar, Song. [Code-Pointer Integrity](https://www.nebelwelt.net/files/14OSDI.pdf), OSDI 2014 ([USENIX page](https://www.usenix.org/conference/osdi14/technical-sessions/presentation/kuznetsov), [project page](https://dslab.epfl.ch/research/cpi), [slides](https://dslab.epfl.ch/research/cpi/CPI-OSDI14-redist-static.pdf)).

**Attacks and isolation**
- Evans et al. [Missing the Point(er): On the Effectiveness of Code Pointer Integrity](https://www.ieee-security.org/TC/SP2015/papers-archived/6949a781.pdf), IEEE S&P 2015.
- Göktaş et al. [Undermining Information Hiding (and What to Do about It)](https://www.usenix.org/conference/usenixsecurity16/technical-sessions/presentation/goktas), USENIX Security 2016.
- Oikonomopoulos et al. [Poking Holes in Information Hiding](https://usenix.org/conference/usenixsecurity16/technical-sessions/presentation/oikonomopoulos), USENIX Security 2016.
- Vahldiek-Oberwagner et al. [ERIM: Secure, Efficient In-process Isolation with Protection Keys (MPK)](https://arxiv.org/pdf/1801.06822), USENIX Security 2019.
- Burow, Zhang, Payer. [SoK: Shining Light on Shadow Stacks](https://ar5iv.labs.arxiv.org/html/1811.03165), IEEE S&P 2019.

**Implementations**
- Clang: [SafeStack](https://clang.llvm.org/docs/SafeStack.html), [ShadowCallStack](https://clang.llvm.org/docs/ShadowCallStack.html) (and the [Clang 7 pre-release page](https://prereleases.llvm.org/7.0.0/rc1/tools/clang/docs/ShadowCallStack.html)); [SafeStack.cpp](https://llvm.org/doxygen/SafeStack_8cpp_source.html).
- LLVM 2025–2026 changes: [interface header commit](https://lists.llvm.org/pipermail/all-commits/Week-of-Mon-20260608/305602.html), [unsafe sigaltstack PR](https://lists.llvm.org/pipermail/llvm-branch-commits/2026-May/093206.html), [static executables PR](https://github.com/llvm/llvm-project/pull/190126), [Fuchsia non-x86 de-support](https://github.com/llvm/llvm-project/pull/164855).
- Fuchsia: [SafeStack in Zircon](https://fuchsia.googlesource.com/fuchsia/+show/02930bf563b779128de0a25695432be8a6d0e5c2/docs/concepts/kernel/safestack.md), [shadow call stack](https://fuchsia.googlesource.com/fuchsia/+/2201e1c981d19e54b0e690d458c1c66ae70bf551/docs/zircon/shadow_call_stack.md) (older revision).
- Android: [ShadowCallStack](https://source.android.com/docs/security/test/shadow-call-stack).
- Linux: [arm64 updates for 5.8](https://lkml.iu.edu/hypermail/linux/kernel/2006.0/00749.html), [dynamic SCS (LWN)](https://lwn.net/Articles/912890/), [Phoronix on 6.2](https://www.phoronix.com/news/Dynamic-Shadow-Call-Stack-6.2), [Guarded Control Stack](https://docs.kernel.org/arch/arm64/gcs.html).
- Rust: [Unstable Book, sanitizers](https://doc.rust-lang.org/nightly/unstable-book/compiler-flags/sanitizer.html).

**Demos in this note** were run December 12, 2026 with Ubuntu Clang 18.1.3 and `llc-18` on x86-64 Linux, using `--target=aarch64-linux-gnu` and `--target=riscv64-linux-gnu` for cross assembly. No SafeStack runtime or AArch64 machine was available, so they show generated code, not execution. The Debian wiki's GCS toolchain page refused automated access and was not used.

---

## ***Related Notes***

---

*The neighbouring defences, the back-end machinery SafeStack hooks into, and the analyses that decide what is safe.*

- [[Stack Protector and Canaries]]: the tripwire SafeStack replaces for the return address and composes with for unsafe data.
- [[Pointer Authentication]]: protecting code pointers by signing them instead of isolating them; dynamic SCS swaps one for the other.
- [[Control-Flow Integrity and Shadow Stacks]]: CFI for forward edges and hardware shadow stacks for backward ones.
- [[Hardware Memory Safety]]: CHERI capabilities and memory tagging, which make isolation a property of pointers.
- [[Kernel Security Hardening]]: where SCS, kCFI and shadow stacks are deployed in Linux.
- [[Software Fault Isolation]]: the deterministic alternative to hiding a region.
- [[Sanitizers]]: SafeStack and ShadowCallStack share the `-fsanitize=` spelling but are production mitigations, not bug finders.
- [[Hardened Allocators and Type Isolation]]: the heap-side equivalent of separating dangerous objects from sensitive ones.
- [[Stack Frame Layout and Slot Coloring]], [[Dynamic Stack Allocation and Stack Probes]] and [[Calling Conventions and ABIs]]: the frame SafeStack splits and the register SCS reserves.
- [[Stack Unwinding and Exception Tables]]: why landing pads must restore the unsafe stack pointer and unwinders must understand SCS.
- [[Escape Analysis]] and [[Pointer and Alias Analysis]]: the analyses behind "this local never escapes".
- [[Virtual and Interface Dispatch]] and [[JIT Code Memory Protection]]: other places code pointers live and get protected.
- [[Transient Execution Attacks and Mitigations]] and [[Spectre Mitigations in Compilers]]: side channels that read hidden state.
- [[Secure Compilation and Property Preservation]]: protection stated as a promise about all possible neighbors, not as a list of attacks.
