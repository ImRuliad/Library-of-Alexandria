---
tags:
  - operating-systems
  - concurrency
  - thread-local-storage
  - tls
  - elf
  - dynamic-linking
  - glibc
  - linux
status: complete
sources:
  - https://maskray.me/blog/2021-02-14-explaining-thread-local-storage
  - https://maskray.me/blog/all-about-thread-local-storage
  - https://www.akkadia.org/drepper/tls.pdf
  - https://fuchsia.googlesource.com/fuchsia/+/b0ba8b34057f8cc0dd6819ccf0510c4690d82bfc/zircon/docs/tls.md
  - https://android.googlesource.com/platform//bionic/+/HEAD/docs/elf-tls.md
  - https://www.fsfla.org/~lxoliva/writeups/TLS/paper-gcc2006.pdf
  - https://sourceware.org/pipermail/binutils/2005-September/044168.html
  - https://sourceware.org/bugzilla/show_bug.cgi?id=31372
  - https://bugzilla.redhat.com/show_bug.cgi?id=2263739
  - https://bugzilla.redhat.com/show_bug.cgi?id=2263181
  - https://git.almalinux.org/rpms/redhat-rpm-config/commit/d6d795286a90340b1717411807762f1083345f0f
  - https://gcc.gnu.org/pipermail/gcc/2025-July/246291.html
  - https://gnu.googlesource.com/binutils-gdb/+/0d1e88f8bfb0e62f37bf8a89172cd91373ace5e6
  - https://gitlab.com/gnutools/glibc/-/tags/glibc-2.43
  - https://gitlab.com/gnutools/glibc/-/tags/glibc-2.44
  - https://gcc.gnu.org/gcc-16/changes.html
  - https://gcc.gnu.org/pipermail/gcc-announce/2026/000190.html
  - https://www.sourceware.org/glibc/manual/2.42/html_node/Dynamic-Linking-Tunables.html
  - https://users.rust-lang.org/t/cannot-allocate-memory-in-static-tls-block/133392
  - https://docs.kernel.org/7.3/arch/x86/x86_64/fsgs.html
  - https://lkml.iu.edu/hypermail/linux/kernel/2008.0/02467.html
  - https://lkml.iu.edu/2607.3/09456.html
  - https://lkml.iu.edu/hypermail/linux/kernel/2502.2/02884.html
  - https://lwn.net/Articles/883104
  - https://man7.org/linux/man-pages/man3/pthread_key_create.3p.html
  - https://doc.rust-lang.org/std/macro.thread_local.html
  - https://doc.rust-lang.org/std/thread/struct.LocalKey.html
  - https://openjdk.org/jeps/506
  - https://en.wikipedia.org/wiki/Thread-local
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Ways to Get a Per-Thread Variable|Three Ways to Get a Per-Thread Variable]]
    - [[#The Thread Pointer|The Thread Pointer]]
    - [[#Modules, the Static TLS Block and the DTV|Modules, the Static TLS Block and the DTV]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#From Source to PT_TLS|From Source to PT_TLS]]
    - [[#Memory Layout - Variant I and Variant II|Memory Layout - Variant I and Variant II]]
    - [[#Worked Example - Finding a Variable's Offset|Worked Example - Finding a Variable's Offset]]
    - [[#The Four Access Models|The Four Access Models]]
    - [[#__tls_get_addr and Lazy Allocation|__tls_get_addr and Lazy Allocation]]
    - [[#TLS Descriptors|TLS Descriptors]]
    - [[#Linker Relaxation|Linker Relaxation]]
    - [[#Static TLS Surplus and dlopen|Static TLS Surplus and dlopen]]
    - [[#C++ thread_local and Rust thread_local!|C++ thread_local and Rust thread_local!]]
    - [[#pthread Keys and Emulated TLS|pthread Keys and Emulated TLS]]
    - [[#What the Kernel Does|What the Kernel Does]]
    - [[#Other Platforms - macOS and Windows|Other Platforms - macOS and Windows]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#TLS Descriptors Become the x86-64 Default, Carefully|TLS Descriptors Become the x86-64 Default, Carefully]]
    - [[#glibc 2.44 Fixes TLS in IFUNC Resolvers|glibc 2.44 Fixes TLS in IFUNC Resolvers]]
    - [[#Kernel Side - GS, FS and the Stack Canary|Kernel Side - GS, FS and the Stack Canary]]
    - [[#Languages Move Past Thread-Locals|Languages Move Past Thread-Locals]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Thread-local storage (TLS) gives every thread its own copy of a variable while letting code name it like a global. On ELF systems the compiler, linker, dynamic loader and kernel cooperate so that the common case costs one instruction, and the hard case (a library loaded later with `dlopen`) still works, at the price of a function call.*

- **The idea:** a `__thread` / `_Thread_local` / `thread_local` variable is stored once per thread. Code reaches it as **thread pointer + offset**. The thread pointer is a register the kernel saves and restores per thread: `%fs` base on x86-64, `TPIDR_EL0` on AArch64, `tp` on RISC-V ([Fuchsia TLS doc](https://fuchsia.googlesource.com/fuchsia/+/b0ba8b34057f8cc0dd6819ccf0510c4690d82bfc/zircon/docs/tls.md); [MaskRay](https://maskray.me/blog/all-about-thread-local-storage)).
- **The hard part is finding the offset.** Variables in the executable have offsets fixed at link time (**local-exec**). Variables in libraries loaded at startup sit in the **static TLS block** at offsets fixed when the program starts (**initial-exec**). Variables in libraries opened later live in separately allocated blocks found through a per-thread table, the **DTV** (dynamic thread vector), via `__tls_get_addr` (**general-dynamic** and **local-dynamic**).
- **TLS descriptors** replace that call with an indirect call to a tiny resolver that, for most variables, just returns a stored offset. Oliva and Araújo measured "often well over 2x" faster dynamic TLS in 2006 ([GCC Summit paper](https://www.fsfla.org/~lxoliva/writeups/TLS/paper-gcc2006.pdf)). AArch64 has used them by default for years; x86-64 is only now switching.
- **Where it is now (Dec 2026):** glibc 2.43 (Jan 2026) added `GLIBC_ABI_GNU2_TLS` / `GLIBC_ABI_GNU_TLS` version tags so binaries can demand a glibc whose descriptor resolver is fixed ([glibc 2.43](https://gitlab.com/gnutools/glibc/-/tags/glibc-2.43)); GCC 16.1 (30 April 2026) added `--enable-tls=gnu2` so distributions can make descriptors the x86-64 default ([GCC 16 changes](https://gcc.gnu.org/gcc-16/changes.html)); glibc 2.44 (July 2026) fixed TLS access from IFUNC resolvers ([glibc 2.44](https://gitlab.com/gnutools/glibc/-/tags/glibc-2.44)). Language runtimes keep moving away from thread-locals toward scoped, task-local values ([JEP 506](https://openjdk.org/jeps/506)).

## ***The Problem***
---
*Threads share one address space, so a plain global is shared by all of them. Many things are naturally per thread (`errno`, an allocator cache, a "current request"), and making each one a lock-protected global, or passing it through every function call, is slow or impractical.*

| Need | Why a shared global fails | Why passing a parameter fails |
|---|---|---|
| `errno` | Thread A's failed `read()` would overwrite thread B's error code | Every libc function's signature would change |
| Per-thread allocator caches ([[Memory Allocators]]) | One cache needs a lock on every `malloc`, the thing the cache exists to avoid | `malloc(size)` has no room for a cache argument |
| "Current transaction / request" context | Concurrent requests overwrite each other | Deep call chains, callbacks and third-party code don't carry it |
| Counters and statistics | Every increment bounces a cache line between cores | Same as above |

Wikipedia's summary of the motivation is exactly this: `errno` "looks as if it is global" but must be per thread, and per-thread accumulators avoid mutex locking ([Wikipedia](https://en.wikipedia.org/wiki/Thread-local)).

The goals pull against each other:

- **Speed:** the access should cost about the same as a global, ideally one memory instruction.
- **Generality:** it must work for variables in the executable, in libraries loaded at startup, and in libraries loaded with `dlopen` long after threads exist.
- **Lazy cost:** a process with 10,000 threads that `dlopen`s a plugin with 1 MB of thread-locals should not pay 10 GB up front.
- **Safety:** reading a thread-local from a signal handler or an IFUNC resolver should not crash or deadlock.

## ***Foundations***
---
*Three building blocks: the three programming interfaces (language keyword, library keys, runtime objects), the thread pointer register, and the split between modules whose TLS is fixed at startup and modules loaded later.*

#### **Three Ways to Get a Per-Thread Variable**

| Interface | Example | Who manages storage | Cost per access |
|---|---|---|---|
| Language keyword (ELF TLS) | C11 `_Thread_local`, C23/C++11 `thread_local`, GCC `__thread` | Compiler, linker, `ld.so`, libc | 1 instruction to a function call, depending on model |
| Library keys | POSIX `pthread_key_create` / `pthread_getspecific`, C11 `tss_create`, Win32 `TlsAlloc` | libc, at run time | A function call and an array lookup |
| Runtime objects | Java `ThreadLocal`, .NET `ThreadLocal<T>`, Python `threading.local` | The language runtime (OpenJDK keeps values in a map on each `Thread` object) | A hash or map lookup |

The language-level forms come from C11 (`_Thread_local`, with `thread_local` as a `<threads.h>` macro until C23 made it a keyword) and C++11 (`thread_local`) ([Wikipedia](https://en.wikipedia.org/wiki/Thread-local)). This note is mostly about the first row, because it is where the OS, loader and ABI do the work.

#### **The Thread Pointer**

Every thread has one register whose value is unique to it and which the kernel saves and restores on each context switch ([[Processes and Threads]]):

| Architecture | Thread pointer | How user space reads it |
|---|---|---|
| x86-64 | `%fs` segment base | `mov %fs:off, %reg`, or `rdfsbase` |
| i386 | `%gs` segment base | `mov %gs:off, %reg` |
| AArch64 | `TPIDR_EL0` | `mrs x0, TPIDR_EL0` |
| RISC-V | `tp` (x4) | an ordinary register |
| PowerPC64 | `r13` | an ordinary register, offset 0x7000 from the TCB end |

([Fuchsia TLS doc](https://fuchsia.googlesource.com/fuchsia/+/b0ba8b34057f8cc0dd6819ccf0510c4690d82bfc/zircon/docs/tls.md); [MaskRay](https://maskray.me/blog/all-about-thread-local-storage)). The thread pointer points at or near the **TCB** (thread control block), libc's own per-thread structure. In glibc on x86-64, `struct pthread` sits at `%fs:0` and the DTV pointer at `%fs:8`.

The thread library sets the register when it creates a thread (on Linux, the `CLONE_SETTLS` flag of `clone()`), and the kernel keeps it per task. The same register also anchors other per-thread data: since glibc 2.35, the **rseq** area ([[Restartable Sequences and Per-CPU Data in User Space|restartable sequences]]) that the kernel updates with the current CPU lives in the TCB, at `__rseq_offset` bytes from the thread pointer ([LWN, Jan 2022](https://lwn.net/Articles/883104)).

#### **Modules, the Static TLS Block and the DTV**

The ELF TLS ABI, written up by Ulrich Drepper in *ELF Handling For Thread-Local Storage* ([tls.pdf](https://www.akkadia.org/drepper/tls.pdf)), uses a few terms everywhere:

- **Module:** the executable or one shared object. Each module with thread-locals has a `PT_TLS` program header describing its **TLS image** (initial values plus zero-filled space).
- **Module ID:** a small integer the loader assigns at load time. The executable is module 1.
- **Static TLS set:** the executable plus every library loaded at startup (the transitive `DT_NEEDED` closure). Their blocks are laid out once, at fixed offsets from the thread pointer, in each thread's **static TLS block** ([Fuchsia TLS doc](https://fuchsia.googlesource.com/fuchsia/+/b0ba8b34057f8cc0dd6819ccf0510c4690d82bfc/zircon/docs/tls.md)).
- **Dynamic TLS:** blocks for modules loaded with `dlopen`. They are allocated per thread, separately, usually on first use.
- **DTV (dynamic thread vector):** a per-thread array indexed by module ID. `dtv[m]` points to this thread's block for module `m`. `dtv[0]` holds a **generation counter** used to tell whether this thread's DTV is out of date with respect to modules loaded since ([MaskRay](https://maskray.me/blog/all-about-thread-local-storage)).
- **`tls_index`:** a (module ID, offset within the module's block) pair, which is what `__tls_get_addr` takes.

## ***How We Got Here***
---
*TLS went from a library API (keys) to a compiler feature with an ABI in the early 2000s, then spent two decades making the slow dynamic case faster and the fast static case safer.*

```mermaid
timeline
    title Thread-local storage on Unix-like systems
    1990s : POSIX thread-specific data (pthread keys) and Win32 TlsAlloc, both library calls
    2002 to 2003 : ELF TLS ABI (Drepper), GCC __thread, NPTL with set_thread_area and CLONE_SETTLS
    2005 to 2006 : Oliva and Araujo propose TLS descriptors for IA32 and AMD64, GCC Summit paper
    2011 : C11 _Thread_local and C++11 thread_local standardise the keyword
    2019 : Android API 29 gets native ELF TLS, replacing emulated TLS
    2020 : Linux 5.9 enables FSGSBASE, glibc adds rtld.optional_static_tls
    2022 : glibc 2.35 puts the rseq area in the TCB
    2024 : glibc fixes TLSDESC register clobbering, Fedora and RHEL build with gnu2, Clang x86-64 TLSDESC patches
    2025 to 2026 : GLIBC_ABI_GNU2_TLS tag (binutils, glibc 2.43), GCC 16 --enable-tls=gnu2, JDK 25 scoped values
```

- **Library keys first.** POSIX thread-specific data gives each key a slot in a per-thread array, with an optional destructor run at thread exit. The POSIX rationale explains that it avoids implicit locking so `pthread_getspecific()` can be cheap ([pthread_key_create(3p)](https://man7.org/linux/man-pages/man3/pthread_key_create.3p.html)). It works without compiler help, but every access is a call.
- **ELF TLS and NPTL (2002 to 2003).** Drepper's ABI defined `PT_TLS`, the four access models, the DTV and `__tls_get_addr` ([tls.pdf](https://www.akkadia.org/drepper/tls.pdf)). The Linux kernel added `set_thread_area` and `CLONE_SETTLS` so the new NPTL thread library could give each thread its own thread pointer (see [[Processes and Threads]]).
- **TLS descriptors (2005 to 2006).** Alexandre Oliva's RFC on the binutils list proposed a cheaper calling scheme for IA32 and AMD64 ([RFC, Sep 2005](https://sourceware.org/pipermail/binutils/2005-September/044168.html)); the GCC Summit paper with Guido Araújo measured it ([paper](https://www.fsfla.org/~lxoliva/writeups/TLS/paper-gcc2006.pdf)). AArch64 later adopted descriptors as its default; x86 kept the old dialect as default for almost twenty years.
- **Android catches up (2019).** Bionic's reserved TCB slots (stack guard, sanitizer slots, Go runtime's scan of 384 words from TP) clashed with the ELF layout. Android shipped ELF TLS at API level 29; before that Clang used emulated TLS there ([Bionic ELF TLS](https://android.googlesource.com/platform//bionic/+/HEAD/docs/elf-tls.md); [MaskRay](https://maskray.me/blog/all-about-thread-local-storage)).
- **The 2024 bug that blocked x86-64 descriptors.** GCC assumes a descriptor call clobbers only the result register and flags, but glibc's `_dl_tlsdesc_dynamic` saved only integer registers and could clobber vector state ([sourceware BZ 31372](https://sourceware.org/bugzilla/show_bug.cgi?id=31372); [Red Hat BZ 2263739](https://bugzilla.redhat.com/show_bug.cgi?id=2263739)). The fix uses `xsave`-family instructions to save all caller-saved state.

## ***How It Works***
---
*The compiler marks variables and picks an access model; the linker builds one `PT_TLS` segment per module and may rewrite slow sequences into fast ones; the loader lays out the static TLS block for every thread; and `__tls_get_addr` or a TLS descriptor handles everything loaded later.*

#### **From Source to PT_TLS**

```c
__thread int a;            /* zero-initialised: goes to .tbss */
__thread int b = 42;       /* initialised: goes to .tdata    */
```

*In plain words: the compiler puts thread-locals in sections flagged `SHF_TLS` (`.tdata` for initialised, `.tbss` for zeroed) and gives their symbols type `STT_TLS`. The linker merges those sections into one `PT_TLS` segment per module, and a TLS symbol's value is its offset inside that segment, not an address* ([MaskRay, 2021](https://maskray.me/blog/2021-02-14-explaining-thread-local-storage)).

At startup the loader collects the `PT_TLS` headers of the executable and every startup library, reserves space for all of them in one per-thread region, and, for each new thread, copies `p_filesz` bytes of initial data and zeroes the rest up to `p_memsz` ([MaskRay, 2021](https://maskray.me/blog/2021-02-14-explaining-thread-local-storage)). The `PT_TLS` image sits inside a read-only `PT_LOAD`; only the per-thread copies are writable ([Fuchsia TLS doc](https://fuchsia.googlesource.com/fuchsia/+/b0ba8b34057f8cc0dd6819ccf0510c4690d82bfc/zircon/docs/tls.md)). See [[Executable Loading and Dynamic Linking]] for where this fits in program start-up.

#### **Memory Layout - Variant I and Variant II**

The ABI has two mirror-image layouts, chosen per architecture ([MaskRay](https://maskray.me/blog/all-about-thread-local-storage)):

| | Variant I | Variant II |
|---|---|---|
| Where the static TLS blocks are | **After** the thread pointer (higher addresses) | **Before** the thread pointer (lower addresses) |
| Where the TCB is | Before the blocks; TP points at or near it | TP points at the start of the TCB |
| Architectures | arm, aarch64, mips, powerpc, riscv, alpha, ia64, m68k | i386, x86-64, s390, sparc |
| Offsets of executable TLS | Small positive | Negative |

```mermaid
flowchart LR
    subgraph V2["Variant II (x86-64): one thread's memory"]
        direction LR
        L2["libfoo.so TLS block"] --- L1["libc.so TLS block"] --- E["executable TLS block"] --- TCB["TCB (struct pthread)<br/>fs:0 self pointer, fs:8 DTV"]
    end
    TP(["%fs base = thread pointer"]) --> TCB
    DTV["DTV array<br/>[0] generation<br/>[1] exe block<br/>[2] libc block<br/>[3] libfoo block<br/>[4] plugin.so block (lazy)"]
    TCB -.-> DTV
    DTV -.-> PL["plugin.so TLS block<br/>(malloc'd on first use)"]
```

*The static blocks are at fixed negative offsets from `%fs`. A module opened later with `dlopen` gets a separate block reached only through the DTV.*

Every system has to reserve some words near the thread pointer for itself. ARM and AArch64 reserve two words above TP (`GAP_ABOVE_TP` is 8 bytes on AArch32 and 16 on AArch64), and libcs differ on where the DTV pointer goes (glibc on RISC-V puts it at `tp - 2*sizeof(void*)`, musl at `tp - sizeof(void*)`) ([MaskRay](https://maskray.me/blog/all-about-thread-local-storage)). Bionic's layout fights were all about these reserved words ([Bionic ELF TLS](https://android.googlesource.com/platform//bionic/+/HEAD/docs/elf-tls.md)).

#### **Worked Example - Finding a Variable's Offset**

For Variant II, the executable's block ends exactly at the thread pointer. MaskRay gives the TP offset of the executable's block as

$$
\text{off}_{\text{block}} = -\,\big(\,\text{memsz} + ((-\text{memsz} - \text{vaddr}) \;\&\; (\text{align}-1))\,\big)
$$

*In plain words: go back from the thread pointer by the TLS size, rounded up so the block's start keeps the segment's alignment. With a nicely aligned `p_vaddr` this is just "minus memsz, rounded up to the alignment"; in ordinary cases you can read it as `-p_memsz`* ([MaskRay](https://maskray.me/blog/all-about-thread-local-storage)).

Example with real numbers: an executable's `PT_TLS` has `p_memsz = 20`, `p_align = 8`, and `p_vaddr` a multiple of 8.

- Padding: $(-20) \,\&\, 7 = 4$ (because $-20 \equiv 4 \pmod 8$).
- Block offset: $-(20 + 4) = -24$.
- Variable `b` has `st_value = 4` (its offset inside the segment), so its address is $\text{tp} - 24 + 4 = \text{tp} - 20$.

The compiler emits `movl %fs:b@TPOFF, %eax`, and the linker fills `-20` into the instruction. One instruction, no table, no call.

#### **The Four Access Models**

The model decides how much is known at compile and link time. The x86-64 sequences below are from MaskRay ([MaskRay, 2021](https://maskray.me/blog/2021-02-14-explaining-thread-local-storage)):

| Model | Usable when | x86-64 sequence | Relocations |
|---|---|---|---|
| **Local-exec** | Variable is in the executable itself | `movl %fs:def@TPOFF, %eax` | `R_X86_64_TPOFF32` |
| **Initial-exec** | Variable is in the static TLS set | `movq ref@GOTTPOFF(%rip), %rax` then `movl %fs:(%rax), %eax` | `R_X86_64_GOTTPOFF` (link), `R_X86_64_TPOFF64` (dynamic) |
| **Local-dynamic** | Shared object, variable defined in the same module | `leaq def@tlsld(%rip), %rdi`, `call __tls_get_addr@PLT`, then `movl def@dtpoff(%rax), %edx` | one `R_X86_64_DTPMOD64` per module |
| **General-dynamic** | Anywhere | `data16 leaq def@tlsgd(%rip), %rdi` / `.value 0x6666` / `rex64 call __tls_get_addr@PLT` | `R_X86_64_DTPMOD64` + `R_X86_64_DTPOFF64` |

*In plain words: local-exec bakes the offset into the instruction; initial-exec reads it once from the GOT (the loader fills it in at startup); the two dynamic models ask `__tls_get_addr` for the module's block. Local-dynamic asks once per function for the module's base and then adds link-time offsets, so several variables share one call. The odd `data16` and `rex64` prefixes pad the general-dynamic sequence to 16 bytes so the linker can overwrite it with a faster one.*

How the compiler chooses: `-fpic` code defaults to general-dynamic, `-fpie` and `-fno-pic` can use local-exec for local symbols, and the attribute `__attribute__((tls_model("initial-exec")))` (or `-ftls-model=`) forces a faster model when the programmer knows better. The compiler can never pick local-exec for library code by itself ([Fuchsia TLS doc](https://fuchsia.googlesource.com/fuchsia/+/b0ba8b34057f8cc0dd6819ccf0510c4690d82bfc/zircon/docs/tls.md)). A shared object that uses initial-exec gets the `DF_STATIC_TLS` flag, warning the loader that it needs static TLS space.

```mermaid
flowchart TD
    Q1{"Is the variable defined<br/>in the executable?"} -->|yes| LE["Local-exec<br/>tp + link-time constant"]
    Q1 -->|no| Q2{"Is the module loaded<br/>at program start?"}
    Q2 -->|"yes, and code is built for it"| IE["Initial-exec<br/>tp + offset from GOT"]
    Q2 -->|"no, or unknown"| Q3{"Same module as<br/>the accessing code?"}
    Q3 -->|yes| LD["Local-dynamic<br/>one __tls_get_addr per function"]
    Q3 -->|no| GD["General-dynamic<br/>__tls_get_addr or TLS descriptor per access"]
```

#### **__tls_get_addr and Lazy Allocation**

MaskRay's sketch of the fast path ([MaskRay, 2021](https://maskray.me/blog/2021-02-14-explaining-thread-local-storage)):

```c
void *__tls_get_addr(size_t *v) {          /* v = {module ID, offset} */
  pthread_t self = __pthread_self();
  return (void *)(self->dtv[v[0]] + v[1]);
}
```

*In plain words: look up this thread's block for the module, add the offset. The real function also checks the DTV's generation counter, grows the DTV if new modules were loaded since this thread last looked, and allocates the module's block if this thread has never touched it.*

That slow path is where the policy choices live:

- **glibc** allocates lazily, typically with `malloc`, on a thread's first access, so `__tls_get_addr` is not async-signal-safe in that case ([MaskRay](https://maskray.me/blog/all-about-thread-local-storage)).
- **musl** allocates eagerly at `dlopen`: it blocks signals, takes the thread-list lock and installs a bigger DTV in every running thread, so later accesses never allocate ([MaskRay, 2021](https://maskray.me/blog/2021-02-14-explaining-thread-local-storage)).
- **Bionic** allocates lazily under a mutex and **aborts the process** if allocation fails ([Bionic ELF TLS](https://android.googlesource.com/platform//bionic/+/HEAD/docs/elf-tls.md)).
- **Fuchsia's** loader grows the DTV during `dlopen` so most accesses take the simple path ([Fuchsia TLS doc](https://fuchsia.googlesource.com/fuchsia/+/b0ba8b34057f8cc0dd6819ccf0510c4690d82bfc/zircon/docs/tls.md)).

#### **TLS Descriptors**

A **TLS descriptor** is a two-word GOT entry: a function pointer and an argument. The access code calls the function with a pointer to the descriptor and adds the result to the thread pointer ([Oliva and Araújo, 2006](https://www.fsfla.org/~lxoliva/writeups/TLS/paper-gcc2006.pdf); [MaskRay, 2021](https://maskray.me/blog/2021-02-14-explaining-thread-local-storage)). The loader picks the function per variable:

- If the module is in static TLS, the function is a two-instruction stub that returns the stored TP offset. musl's x86-64 version:

```asm
__tlsdesc_static:
    movq 8(%rax), %rax    # load the offset from the descriptor's second word
    ret
```

- Otherwise the second word points to a (module ID, offset) record, and the function (`_dl_tlsdesc_dynamic` in glibc) does what `__tls_get_addr` does.

Why it is faster even though it is still a call: the resolver promises to **preserve every register except the result**, so the compiler does not have to spill live values around it, unlike a normal call to `__tls_get_addr` ([MaskRay, 2021](https://maskray.me/blog/2021-02-14-explaining-thread-local-storage)). The 2006 measurements, in minimum CPU cycles for a static-TLS variable reached through general-dynamic code ("SGD load"):

| Machine | Old (`__tls_get_addr`) | New (descriptor) |
|---|---|---|
| Pentium III, 32-bit | 64 | 39 |
| Athlon64, 32-bit | 34 | 9 |
| Athlon64, 64-bit | 26 | 9 |

For a variable that really is dynamic ("DGD load") the gain was small (Athlon64 64-bit: 26 to 25 cycles), which matches the design: descriptors make the *common* case fast and leave the rare case about the same ([paper](https://www.fsfla.org/~lxoliva/writeups/TLS/paper-gcc2006.pdf)). The same promise is what made the 2024 glibc bug dangerous: a resolver that clobbered vector registers silently corrupted caller state ([Red Hat BZ 2263739](https://bugzilla.redhat.com/show_bug.cgi?id=2263739)).

Descriptors exist on arm, aarch64, i386, x86-64 and RISC-V (specified September 2023). AArch64 uses them by default; elsewhere GCC selects them with `-mtls-dialect=gnu2` ([MaskRay](https://maskray.me/blog/all-about-thread-local-storage)).

#### **Linker Relaxation**

When the linker sees the whole executable, it knows more than the compiler did and rewrites slow sequences in place, which MaskRay calls "poor man's link-time optimization" ([MaskRay](https://maskray.me/blog/all-about-thread-local-storage)):

| From | To | When |
|---|---|---|
| General-dynamic or TLSDESC | Local-exec | Linking an executable, symbol not preemptible |
| General-dynamic or TLSDESC | Initial-exec | Linking an executable, symbol preemptible (in a startup library) |
| Local-dynamic | Local-exec | Linking an executable |
| Initial-exec | Local-exec | Linking an executable, symbol not preemptible |

This is why `-fpic` static libraries linked into an executable still get one-instruction TLS, and why the general-dynamic sequence has fixed size and padding.

#### **Static TLS Surplus and dlopen**

Initial-exec is fast because it assumes the variable is in the static block, whose size is fixed when each thread is created. A library compiled with initial-exec that is later `dlopen`ed breaks that assumption: there may be no room left. glibc therefore reserves **surplus static TLS** at startup. The tunable `glibc.rtld.optional_static_tls` defaults to **512 bytes per thread**, "cannot be changed once allocated at process startup", and is also used to speed up dynamic TLS where the platform supports it ([glibc manual 2.42](https://www.sourceware.org/glibc/manual/2.42/html_node/Dynamic-Linking-Tunables.html)). musl and Bionic reserve no surplus, so on them initial-exec libraries simply cannot be `dlopen`ed ([Bionic ELF TLS](https://android.googlesource.com/platform//bionic/+/HEAD/docs/elf-tls.md)).

When the surplus runs out, glibc fails the `dlopen` with "cannot allocate memory in static TLS block". A 2025 example: a Rust lint plugin loader `dlopen`ed `librustc_driver.so`, which is built with initial-exec; the fix was to link the driver into the executable so it joined the static set, and the maintainers' advice was "You shouldn't depend on this extra space existing at all" ([users.rust-lang.org, Aug 2025](https://users.rust-lang.org/t/cannot-allocate-memory-in-static-tls-block/133392)).

#### **C++ thread_local and Rust thread_local!**

C and the ELF ABI only know static initial images. C++ allows dynamic initialisation and destructors, so the compiler adds machinery ([MaskRay](https://maskray.me/blog/all-about-thread-local-storage)):

```cpp
thread_local std::string name = compute_name();   // dynamic init: needs a wrapper
constinit thread_local int hits = 0;              // constant init: plain TLS access
```

*In plain words: an access to `name` calls a TLS wrapper function (`_ZTW…`) that calls a TLS init function (`_ZTH…`), which runs the constructor on the thread's first access and registers the destructor with `__cxa_thread_atexit`. `constinit` (C++20) tells the compiler no dynamic init exists, so the wrapper disappears.*

Rust's `thread_local!` makes the same distinction. A `const { … }` initialiser lets std avoid lazy initialisation, and for types that need no `Drop` it avoids tracking any extra state ([Rust docs](https://doc.rust-lang.org/std/macro.thread_local.html)):

```rust
use std::cell::RefCell;
thread_local! {
    pub static FOO: RefCell<Vec<u32>> = const { RefCell::new(Vec::new()) };
}
FOO.with_borrow(|v| assert_eq!(v.len(), 0));
```

Destructors are "best effort": with pthread-based TLS on Unix they do not run for the main thread, values can re-initialise other slots during destruction, and on Windows only the exiting thread may run them at process exit ([LocalKey docs](https://doc.rust-lang.org/std/thread/struct.LocalKey.html)).

#### **pthread Keys and Emulated TLS**

POSIX keys are the library version of the same idea:

```c
static pthread_key_t key;
pthread_key_create(&key, free);           /* destructor runs at thread exit */
pthread_setspecific(key, malloc(64));
char *buf = pthread_getspecific(key);
```

*In plain words: a key is an index into a per-thread array kept by libc. glibc allows 1024 keys and musl 128 ([MaskRay](https://maskray.me/blog/all-about-thread-local-storage)). Destructors run in unspecified order and may be re-run up to `PTHREAD_DESTRUCTOR_ITERATIONS` times while values remain non-NULL ([pthread_key_create(3p)](https://man7.org/linux/man-pages/man3/pthread_key_create.3p.html)).*

**Emulated TLS** (`-femulated-tls`) builds `thread_local` on top of keys for platforms without ELF TLS support: each variable gets an `__emutls_control` record and every access calls `__emutls_get_address`, with no linker relaxation possible. Clang still defaults to it on OpenBSD and on Android below API 29 ([MaskRay](https://maskray.me/blog/all-about-thread-local-storage)).

#### **What the Kernel Does**

The kernel does not know about TLS variables at all; it only owns the thread pointer:

- **Setting it.** On x86-64, `arch_prctl(ARCH_SET_FS)` works on every 64-bit CPU and kernel. Since Linux 5.9 the kernel also enables the **FSGSBASE** instructions (`rdfsbase`, `wrfsbase`), which user space can use without a system call once `HWCAP2_FSGSBASE` is set in `AT_HWCAP2` ([kernel docs](https://docs.kernel.org/7.3/arch/x86/x86_64/fsgs.html); [x86/fsgsbase pull for 5.9](https://lkml.iu.edu/hypermail/linux/kernel/2008.0/02467.html)). Thread libraries normally set it through `clone()`'s `CLONE_SETTLS`.
- **Switching it.** `__switch_to` saves the old task's FS base and loads the new one's ([[Processes and Threads]]). The kernel docs warn applications not to repurpose FS when a threading library manages it, since compilers emit FS-relative accesses for `__thread` ([kernel docs](https://docs.kernel.org/7.3/arch/x86/x86_64/fsgs.html)).
- **Its own "TLS".** Inside the kernel the equivalent is **per-CPU data**, reached through `%gs` on x86-64, not per-thread data. That is why kernel entry swaps GS (`swapgs`) and why user GS bases are delicate during context switches ([GS context-switch docs, Jul 2026](https://lkml.iu.edu/2607.3/09456.html)).

#### **Other Platforms - macOS and Windows**

- **macOS:** every thread-local has a three-word descriptor in `__DATA,__thread_vars` (thunk, key, offset); dyld points the thunk at its getter, so *every* access is an indirect call, even for internal-linkage variables, and Clang ignores `tls_model` there ([MaskRay](https://maskray.me/blog/all-about-thread-local-storage)).
- **Windows:** implicit TLS (`__declspec(thread)`) reads `ThreadLocalStoragePointer` from the Thread Environment Block (`%gs:88` on x86-64) and indexes it with the module's `_tls_index`, much like ELF local-dynamic ([MaskRay](https://maskray.me/blog/all-about-thread-local-storage)). Explicit TLS is `TlsAlloc`/`TlsGetValue`, the Windows counterpart of pthread keys ([Wikipedia](https://en.wikipedia.org/wiki/Thread-local)).

## ***Where It Is Now***
---
*As of December 2026, the ABI is settled; the activity is in making TLS descriptors the safe default on x86-64, closing corner cases in glibc's loader, cleaning up the kernel's own use of segment registers, and language runtimes offering alternatives to thread-locals for virtual threads.*

#### **TLS Descriptors Become the x86-64 Default, Carefully**

| Date | Event |
|---|---|
| Feb to Apr 2024 | glibc fixes `_dl_tlsdesc_dynamic` to save all caller-saved state (x87, SSE, AVX, AMX) with `fnsave`/`fxsave`/`xsave`/`xsavec` variants; Fedora ships it in glibc 2.39-7 ([Red Hat BZ 2263739](https://bugzilla.redhat.com/show_bug.cgi?id=2263739)) |
| Mar 2024 | Clang patches for x86-64 TLSDESC relocations and `-mtls-dialect` are posted; Red Hat closed its request for the option as done in July 2025 ([Red Hat BZ 2263181](https://bugzilla.redhat.com/show_bug.cgi?id=2263181)) |
| May 2024 | Fedora and RHEL build flags add `-mtls-dialect=gnu2` for GCC on x86-64 ([redhat-rpm-config commit](https://git.almalinux.org/rpms/redhat-rpm-config/commit/d6d795286a90340b1717411807762f1083345f0f)) |
| Jul 2025 | H.J. Lu proposes making gnu2 the GCC 16 default; Florian Weimer lays out the risk that binaries break silently on an unfixed glibc ([gcc list](https://gcc.gnu.org/pipermail/gcc/2025-July/246291.html)) |
| Aug 2025 | binutils `ld` gains `--gnu2-tls-tag`: binaries with descriptor calls get a version dependency on `GLIBC_ABI_GNU2_TLS`, so they refuse to start on a glibc without the fix ([binutils commit](https://gnu.googlesource.com/binutils-gdb/+/0d1e88f8bfb0e62f37bf8a89172cd91373ace5e6)) |
| Jan 2026 | glibc 2.43 adds the `GLIBC_ABI_GNU2_TLS` and `GLIBC_ABI_GNU_TLS` version tags (bugs 33129, 33221) ([glibc 2.43](https://gitlab.com/gnutools/glibc/-/tags/glibc-2.43)) |
| 30 Apr 2026 | GCC 16.1 adds the configure option `--enable-tls=gnu2` to choose the default TLS dialect on IA-32 and x86-64 ([GCC 16 changes](https://gcc.gnu.org/gcc-16/changes.html); [release](https://gcc.gnu.org/pipermail/gcc-announce/2026/000190.html)) |

So upstream GCC did not flip the default for everyone; it gave distributions the switch, and the linker tag protects old systems from new binaries. The same GCC 16 release also added native TLS on Windows targets (with `--enable-tls` at configure time) ([GCC 16 changes](https://gcc.gnu.org/gcc-16/changes.html)).

#### **glibc 2.44 Fixes TLS in IFUNC Resolvers**

IFUNC resolvers run during relocation, before the program is fully set up, and some of them read thread-locals. glibc 2.44 (July 2026) fixed a cluster of bugs there: resolvers not seeing static TLS initialisation (34164), a crash when a resolver reads a general-dynamic or TLSDESC variable inside `__tls_get_addr` (34170), and the long-standing static-PIE and static-link cases (28817, 20680) ([glibc 2.44](https://gitlab.com/gnutools/glibc/-/tags/glibc-2.44)). The lesson is the same as with signal handlers: anything that runs "before" or "beside" normal code is where TLS's lazy machinery bites.

#### **Kernel Side - GS, FS and the Stack Canary**

- In early 2025 the x86-64 kernel moved its stack-protector canary off the fixed `%gs:40` slot, which older GCC hard-coded and which forced the per-CPU section to be linked at address 0, to an ordinary per-CPU variable, relying on GCC 8.1's option to name the canary's location ([tip commit, Feb 2025](https://lkml.iu.edu/hypermail/linux/kernel/2502.2/02884.html)). User-space TLS was always FS-based; this removes an old link between the kernel's GS use and a TLS-style fixed offset.
- In July 2026 the kernel added documentation of GS context switching: with FRED's `LKGS` and with FSGSBASE, the subtle part is preserving a full 64-bit user GS base "(e.g. a TLS pointer)", which Linux's ABI promises to keep even when selector and base disagree ([tip commit, Jul 2026](https://lkml.iu.edu/2607.3/09456.html)).

#### **Languages Move Past Thread-Locals**

With millions of virtual threads, a per-thread map is expensive and its semantics are wrong for tasks that move between carriers. JDK 25 (September 2025) finalised **scoped values** (JEP 506), listing three problems with `ThreadLocal`: unconstrained mutability, unbounded lifetime, and expensive inheritance, noting that "if each of a million virtual threads has its own copy of thread-local variables, the memory footprint may be significant" ([JEP 506](https://openjdk.org/jeps/506)). Python's `contextvars` (3.7) plays the same role for asyncio ([Wikipedia](https://en.wikipedia.org/wiki/Thread-local)). See [[Green Threads and Virtual Threads]] for the runtime side.

## ***Trade-offs & Open Problems***
---
*Every access model trades speed against where the code may be loaded; every libc trades startup memory against `dlopen` failures and signal safety; and thread-locals as a programming tool trade convenience against hidden state.*

| Choice | Gain | Cost |
|---|---|---|
| Local-exec / initial-exec | One or two instructions; async-signal-safe | Library can't be `dlopen`ed (musl, Bionic) or only within glibc's 512-byte surplus |
| General-dynamic with `__tls_get_addr` | Works everywhere | A full call that clobbers caller-saved registers; lazy `malloc` is not signal-safe in glibc |
| TLS descriptors | Near static speed for static-TLS variables, same generality | Resolver must preserve all registers (the 2024 bug); still slow for truly dynamic TLS; needs a tagged glibc |
| Eager allocation at `dlopen` (musl) | Signal-safe accesses, no surprise allocation | `dlopen` must touch every thread; memory for threads that never use the module |
| Lazy allocation (glibc, Bionic) | Pay only for threads that use the module | Allocation inside an access; Bionic aborts on failure |
| Surplus static TLS | Lets common initial-exec libraries be `dlopen`ed | Fixed at startup, wasted in every thread, a hidden limit that fails late |
| Emulated TLS / keys | No ABI or loader support needed | Every access is a call; no relaxation; limited key count |

Open problems:

- **Reserved slots near the thread pointer.** Every libc, sanitizer and runtime wants fixed slots near the thread pointer (stack guard, rseq, sanitizer shadow, Go's scan). Each new consumer has to negotiate space; Bionic's document is a case study in how hard that is to change after the fact ([Bionic ELF TLS](https://android.googlesource.com/platform//bionic/+/HEAD/docs/elf-tls.md)).
- **Inline TLS sequences.** Florian Weimer listed inline TLS access sequences as the long-term fix for x86-64 dynamic TLS, but called them "vaporware" for now ([gcc list, Jul 2025](https://gcc.gnu.org/pipermail/gcc/2025-July/246291.html)).
- **Destructors and exit.** C++ and Rust thread-local destructors run in a fragile window: during thread exit, after other TLS may be gone, and sometimes not at all (main thread, Windows process exit) ([LocalKey docs](https://doc.rust-lang.org/std/thread/struct.LocalKey.html)).
- **Per-thread vs per-task.** For M:N runtimes, OS TLS is per carrier thread, not per logical task, so caches keyed by thread silently misbehave ([[Processes and Threads]]; [JEP 506](https://openjdk.org/jeps/506)).
- **Per-thread vs per-CPU.** Per-thread caches scale memory with thread count; per-CPU caches ([[Restartable Sequences and Per-CPU Data in User Space|rseq]]-based in user space, per-CPU variables in the kernel) scale with cores but need restartable sequences to be safe against preemption ([LWN, Jan 2022](https://lwn.net/Articles/883104); [[CPU Scheduling]]).

## ***Resources***
---
*Primary ABI documents first, then libc and toolchain records, then kernel and language references.*

**ABI and design**
- [ELF Handling For Thread-Local Storage](https://www.akkadia.org/drepper/tls.pdf): Ulrich Drepper. The original ABI (the site refused this run's fetch; claims here are checked against the sources below).
- [All about thread-local storage](https://maskray.me/blog/all-about-thread-local-storage) and [Explaining thread-local storage](https://maskray.me/blog/2021-02-14-explaining-thread-local-storage): Fangrui Song (lld maintainer). Variants, models, relocations, descriptors, macOS and Windows; updated January 2026.
- [Fuchsia TLS doc](https://fuchsia.googlesource.com/fuchsia/+/b0ba8b34057f8cc0dd6819ccf0510c4690d82bfc/zircon/docs/tls.md): concise layout and model guide from the Zircon team.
- [Android ELF TLS](https://android.googlesource.com/platform//bionic/+/HEAD/docs/elf-tls.md): Bionic's design doc, including reserved-slot conflicts and why IE libraries can't be `dlopen`ed.
- [Speeding Up Thread-Local Storage Access in Dynamic Libraries](https://www.fsfla.org/~lxoliva/writeups/TLS/paper-gcc2006.pdf): Oliva and Araújo, GCC Summit 2006. TLS descriptors and their measurements.
- [RFC: TLS improvements for IA32 and AMD64/EM64T](https://sourceware.org/pipermail/binutils/2005-September/044168.html): the original descriptor proposal.

**glibc, binutils and GCC records**
- [sourceware BZ 31372](https://sourceware.org/bugzilla/show_bug.cgi?id=31372) and [Red Hat BZ 2263739](https://bugzilla.redhat.com/show_bug.cgi?id=2263739): the TLSDESC register-clobbering bug and fix.
- [Red Hat BZ 2263181](https://bugzilla.redhat.com/show_bug.cgi?id=2263181): Clang `-mtls-dialect=gnu2` on x86-64.
- [redhat-rpm-config commit](https://git.almalinux.org/rpms/redhat-rpm-config/commit/d6d795286a90340b1717411807762f1083345f0f): Fedora and RHEL enable gnu2 descriptors.
- [Switching x86-64 to GNU2 TLS descriptors](https://gcc.gnu.org/pipermail/gcc/2025-July/246291.html): the 2025 GCC default discussion.
- [binutils: Add GLIBC_ABI_GNU2_TLS version dependency](https://gnu.googlesource.com/binutils-gdb/+/0d1e88f8bfb0e62f37bf8a89172cd91373ace5e6).
- [glibc 2.43](https://gitlab.com/gnutools/glibc/-/tags/glibc-2.43) and [glibc 2.44](https://gitlab.com/gnutools/glibc/-/tags/glibc-2.44) release notes.
- [GCC 16 changes](https://gcc.gnu.org/gcc-16/changes.html) and [GCC 16.1 announcement](https://gcc.gnu.org/pipermail/gcc-announce/2026/000190.html).
- [glibc dynamic-linking tunables](https://www.sourceware.org/glibc/manual/2.42/html_node/Dynamic-Linking-Tunables.html): `rtld.optional_static_tls`.
- [Cannot allocate memory in static TLS block](https://users.rust-lang.org/t/cannot-allocate-memory-in-static-tls-block/133392): a 2025 real-world surplus exhaustion.

**Kernel**
- [Using FS and GS segments in user space applications](https://docs.kernel.org/7.3/arch/x86/x86_64/fsgs.html): kernel docs, Linux 7.3.
- [x86/fsgsbase pull for 5.9](https://lkml.iu.edu/hypermail/linux/kernel/2008.0/02467.html).
- [GS context-switch documentation, Jul 2026](https://lkml.iu.edu/2607.3/09456.html) and [stack protector as a per-CPU variable, Feb 2025](https://lkml.iu.edu/hypermail/linux/kernel/2502.2/02884.html).
- [Restartable sequences and glibc 2.35](https://lwn.net/Articles/883104): LWN, Jan 2022.

**Languages**
- [pthread_key_create(3p)](https://man7.org/linux/man-pages/man3/pthread_key_create.3p.html): POSIX thread-specific data.
- [Rust thread_local!](https://doc.rust-lang.org/std/macro.thread_local.html) and [LocalKey](https://doc.rust-lang.org/std/thread/struct.LocalKey.html).
- [JEP 506: Scoped Values](https://openjdk.org/jeps/506).
- [Thread-local storage (Wikipedia)](https://en.wikipedia.org/wiki/Thread-local): per-language overview.

## ***Related Notes***
---
*Where the thread pointer comes from, who lays out TLS at startup, the code that relies on it, and the runtimes that need something else.*

- [[Processes and Threads]] — Threads, `clone()`'s `CLONE_SETTLS`, `__switch_to` loading the FS base; has a short TLS overview that this note expands.
- [[Executable Loading and Dynamic Linking]] — `PT_TLS`, `ld.so` setting up the static TLS block, relocations, GOT and `dlopen`.
- [[Memory Allocators]] — Per-thread caches, the classic thread-local use.
- [[Signals and IPC]] — Why async-signal safety of TLS access matters.
- [[Locks and Synchronization]] — Thread-locals as a way to avoid locks.
- [[Lock-Free Data Structures and Memory Ordering]] — Per-thread state in hazard pointers and epoch schemes.
- [[Read-Copy-Update (RCU)]] — Per-CPU rather than per-thread state in the kernel.
- [[CPU Scheduling]] — rseq, whose area lives in the TCB next to TLS.
- [[Restartable Sequences and Per-CPU Data in User Space]] — The rseq area at `__rseq_offset` from the thread pointer, and per-CPU caches as the alternative to per-thread ones.
- [[System Calls and the User-Kernel Boundary]] — `arch_prctl` and the entry path that swaps GS.
- [[Kernel Security Hardening]] — The stack-protector canary, once at a fixed `%gs` offset.
- [[Linking and LTO]] — The static linker's TLS relocations and relaxations.
- [[Calling Conventions and ABIs]] — TLS is part of the psABI's system layer; descriptor calls use a custom convention.
- [[Green Threads and Virtual Threads]] — Why OS thread-locals don't mean "per task".
- [[Compiler, Assembler, Linker, and Loader]] — The owner's base note on build stages.
