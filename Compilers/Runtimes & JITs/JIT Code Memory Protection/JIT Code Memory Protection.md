---
tags:
  - compilers
  - jit
  - runtimes
  - security
  - w-xor-x
  - memory-protection
  - jit-spraying
  - pku
status: complete
sources:
  - https://developer.apple.com/documentation/apple-silicon/porting-just-in-time-compilers-to-apple-silicon
  - https://developer.apple.com/tutorials/data/documentation/browserenginekit/protecting-code-compiled-just-in-time.md
  - https://v8.dev/blog/control-flow-integrity
  - https://chromium.googlesource.com/v8/v8/+/refs/heads/main/src/common/code-memory-access.h
  - https://chromium.googlesource.com/v8/v8/+/refs/heads/main/src/wasm/code-space-access.h
  - https://raw.githubusercontent.com/v8/v8/main/src/flags/flag-definitions.h
  - https://groups.google.com/g/v8-dev/c/OvqzZHemtDI
  - https://docs.google.com/document/u/0/d/1O2jwK4dxI3nRcOJuPYkonhTkNQfbmwdvxQMyXgeaRHo/mobilebasic
  - https://groups.google.com/g/v8-reviews/c/vQyf4P407zc
  - https://v8.dev/blog/jitless
  - https://jandemooij.nl/blog/wx-jit-code-enabled-in-firefox/
  - https://bugzilla.mozilla.org/show_bug.cgi?id=1835876
  - https://bugzilla.mozilla.org/show_bug.cgi?id=1886557
  - https://startdebugging.net/2026/09/what-is-the-w-xor-x-flag-in-dotnet-and-does-native-aot-need-it/
  - https://blogs.windows.com/msedgedev/2017/02/23/mitigating-arbitrary-native-code-execution
  - https://projectzero.google/2018/05/bypassing-mitigations-by-attacking-jit.html
  - https://projectzero.google/2020/09/jitsploitation-three.html
  - https://static.usenix.org/legacy/events/woot10/tech/full_papers/Blazakis.pdf
  - https://www.cs.unc.edu/~fabian/papers/oakland2013.pdf
  - https://www.ndss-symposium.org/wp-content/uploads/2017/09/ndss2017_05B-1_Maisuradze_paper.pdf
  - https://www.blackhat.com/docs/eu-16/materials/eu-16-Reshetova-Randomization-Can't-Stop-BPF-JIT-Spray-wp.pdf
  - https://www.usenix.org/conference/usenixsecurity20/presentation/connor
  - https://www.usenix.org/conference/usenixsecurity22/presentation/schrammel
  - https://i.blackhat.com/USA-20/Wednesday/us-20-Park-NoJITsu-Locking-Down-JavaScript-Engines.pdf
  - https://docs.kernel.org/7.2/core-api/protection-keys.html
  - https://phoronix.com/news/Linux-6.12-ARM64-Changes
  - https://mail.openjdk.org/pipermail/hotspot-dev/2026-February/118388.html
  - https://bugs.openjdk.org/browse/JDK-8330170
  - https://lkml.iu.edu/hypermail/linux/kernel/2603.1/02852.html
  - https://lore.kernel.org/all/cover.1463158442.git.daniel@iogearbox.net/T/
  - https://www.ndss-symposium.org/ndss-paper/nojitsu-locking-down-javascript-engines
created: 2026-12-10
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Page Permissions and the Threat Model|Page Permissions and the Threat Model]]
    - [[#Two Different Attacks Code Injection and Code Shaping|Two Different Attacks Code Injection and Code Shaping]]
    - [[#Process-Wide versus Per-Thread Permissions|Process-Wide versus Per-Thread Permissions]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Scheme 1 Permission Flip|Scheme 1 Permission Flip]]
    - [[#Scheme 2 Double Mapping|Scheme 2 Double Mapping]]
    - [[#Scheme 3 Per-Thread Permissions|Scheme 3 Per-Thread Permissions]]
    - [[#Scheme 4 Out-of-Process JIT|Scheme 4 Out-of-Process JIT]]
    - [[#Apple MAP_JIT and Callback Allowlists|Apple MAP_JIT and Callback Allowlists]]
    - [[#V8 PKU ThreadIsolation and Validated Writes|V8 PKU ThreadIsolation and Validated Writes]]
    - [[#NET Double Mapping|NET Double Mapping]]
    - [[#JIT Spraying and Constant Blinding|JIT Spraying and Constant Blinding]]
    - [[#Comparing the Schemes|Comparing the Schemes]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A JIT has to write machine code and then run it, which is exactly what an attacker wants to do. Every protection scheme is a way to let the JIT write code without letting a memory-corruption bug do the same.*

- **W^X** (write xor execute) means no page is writable and executable at once. A plain JIT breaks this by allocating RWX memory; protected JITs keep code pages executable and open a write window only while they emit or patch code.
- **Four ways to open the window:**
    1. **Permission flip:** `mprotect` the page RW, write, flip back to RX. Simple, process-wide and racy; Firefox shipped it from 2016 and removed it outside Apple silicon in Firefox 116 (2023) for speed ([bug 1835876](https://bugzilla.mozilla.org/show_bug.cgi?id=1835876)).
    2. **Double mapping:** the same physical pages mapped twice, RX to run and RW to write. .NET has done this by default since .NET 7 ([Bughiu](https://startdebugging.net/2026/09/what-is-the-w-xor-x-flag-in-dotnet-and-does-native-aot-need-it/)).
    3. **Per-thread permissions:** a CPU register makes the code writable for the current thread only. Apple silicon `MAP_JIT` ([Apple](https://developer.apple.com/documentation/apple-silicon/porting-just-in-time-compilers-to-apple-silicon)), Intel PKU in V8 ([code-memory-access.h](https://chromium.googlesource.com/v8/v8/+/refs/heads/main/src/common/code-memory-access.h)), and Arm POE as the coming Arm equivalent.
    4. **Out-of-process JIT:** a separate process compiles and maps code into the content process, which can never create code itself. Edge's Chakra did this under Arbitrary Code Guard (2017) ([Microsoft](https://blogs.windows.com/msedgedev/2017/02/23/mitigating-arbitrary-native-code-execution)).
- **W^X alone stops code injection, not code shaping.** In JIT spraying the attacker never writes code; they pick constants that the JIT itself emits as instruction bytes ([Blazakis 2010](https://static.usenix.org/legacy/events/woot10/tech/full_papers/Blazakis.pdf)). The defense is constant blinding and randomized code layout, and it leaks ([DACHSHUND, NDSS 2017](https://www.ndss-symposium.org/wp-content/uploads/2017/09/ndss2017_05B-1_Maisuradze_paper.pdf)).
- **The modern view (2023 to 2026):** a write window only helps if the code that writes into it can't be hijacked, so per-thread permissions are paired with control-flow integrity and *validation of what is written* (V8's `ThreadIsolation`, Apple's allowlisted callbacks plus PAC).

---

## ***The Problem***

---

*An attacker with a memory-corruption bug in a JavaScript engine wants to run native code. A JIT that leaves writable, executable memory lying around gives them that for free.*

A browser's JavaScript engine is the most attacked compiler in the world. A typical exploit turns a type-confusion bug into an arbitrary read/write primitive over the process's memory ([V8 CFI post](https://v8.dev/blog/control-flow-integrity)). With that primitive, the shortest path to running shellcode is:

1. Find a page that is both writable and executable (the JIT code space).
2. Write shellcode into it.
3. Overwrite a function pointer, or a JIT entry point, to jump there.

If JIT memory is RWX, step 1 is trivial: the engine created that page for you. Everything outside the JIT has had **DEP/NX** (data pages not executable) for two decades, so the JIT code heap became the one place in the process where data and code meet.

The engineering problem is that the JIT really does need to write code, and not only once:

| When the runtime writes to code memory | Example | How often |
|---|---|---|
| **Install a compiled function** | Baseline or optimizing tier finishes, copies code in | Once per function per tier |
| **Patch an inline cache** | Call site retargeted to a new stub | Many times during warm-up (see [[Inline Caches and Code Patching]]) |
| **Deoptimize or invalidate** | Overwrite an entry with a jump to the bailout | On speculation failure (see [[Deoptimization and Speculation]]) |
| **Relocate or free** | Code cache compaction, flushing old code | During GC (see [[Code Cache Management]]) |

So the real question is: **how do you let the JIT write, often and cheaply, while denying the same write to an attacker who controls arbitrary memory and may be running on another thread?**

---

## ***Foundations***

---

*Three ideas: what page permissions protect against, the difference between injecting code and shaping it, and why the scope of a permission (process or thread) decides whether a scheme is racy.*

### Page Permissions and the Threat Model

*The MMU checks read, write and execute bits on every access. W^X is a policy on those bits; the threat model says what the attacker can already do.*

Each page table entry carries permission bits: writable, user-accessible, and a no-execute (NX/XD) bit (see [[Virtual Memory and Paging]]). An access that violates them faults. The policy **W^X** is:

$$\forall \text{ page } p:\ \neg\big(\text{writable}(p) \land \text{executable}(p)\big)$$

*In words: at any moment, a page may be writable or executable, but never both.*

The threat model JIT engineers use today is strong. V8 assumes the attacker already has an arbitrary memory read/write primitive and "can trigger a memory write primitive concurrently to other running threads" ([V8 CFI post](https://v8.dev/blog/control-flow-integrity)). Under that model, any protection that is "on for everyone for a few microseconds" is a race the attacker can try to win.

### Two Different Attacks Code Injection and Code Shaping

*W^X addresses only the first of these. Most of the history of this topic is people discovering the second.*

| Attack | What the attacker writes | Stopped by W^X? |
|---|---|---|
| **Code injection** | Their own machine code into a code page | Yes, if they can't open the write window |
| **Code shaping (JIT spraying)** | Nothing into code; they choose *source program* constants the JIT will emit | No, the JIT writes it legitimately |
| **Code reuse (ROP/JOP, JIT-ROP)** | Only data: return addresses, function pointers | No; needs [[Control-Flow Integrity and Shadow Stacks]] |
| **Compiler-input corruption** | The assembler's buffers or the IR before emission | No; needs validation of the emitted code |

The last row is the modern lesson. If an attacker can corrupt the heap buffer the assembler writes into *before* the JIT copies it into the protected region, the JIT will faithfully install their code. Project Zero used exactly this line of attack against JavaScriptCore's hardening: corrupt the assembler's heap buffer before the copy ([Groß 2020](https://projectzero.google/2020/09/jitsploitation-three.html)).

### Process-Wide versus Per-Thread Permissions

*Page tables are shared by every thread in a process. That single fact is why `mprotect`-based W^X is weak and why per-thread permission registers exist.*

`mprotect` changes the page table, which every thread sees. While the JIT thread has a page RW, a second attacker-controlled thread (a Web Worker, say) can write to it. V8 calls the naive flip approach "inherently racy since we need to assume that the attacker can trigger an arbitrary write concurrently" ([V8 CFI post](https://v8.dev/blog/control-flow-integrity)).

**Per-thread permission registers** sit on top of the page table and are part of each thread's register state:

| Hardware | Register | Keys | Can it remove execute? | Kernel support |
|---|---|---|---|---|
| **Intel PKU / MPK** (Skylake server, Tiger Lake client and later) | `PKRU`, written with `WRPKRU` in user mode | 16 | No: "enforced on data access only and have no effect on instruction fetches" | Linux `pkey_alloc`, `pkey_mprotect` ([kernel docs](https://docs.kernel.org/7.2/core-api/protection-keys.html)) |
| **Arm POE** (FEAT_S1POE, Armv8.9) | `POR_EL0` | 8 | Yes: overlays "also apply to instruction fetches" | Linux 6.12 ([kernel docs](https://docs.kernel.org/7.2/core-api/protection-keys.html), [Phoronix](https://phoronix.com/news/Linux-6.12-ARM64-Changes)) |
| **Apple APRR / SPRR** (Apple silicon) | Undocumented; exposed only through `MAP_JIT` APIs | n/a | Yes: flips a region between RW and RX per thread | macOS, iOS |

The key property: flipping the register takes a few cycles, needs no system call, and **only the current thread** gains write access. Another thread racing the JIT sees the code as not writable.

---

## ***How We Got Here***

---

*From RWX code heaps to per-thread permissions with validated writes, driven by a decade of exploits that went around each layer.*

```mermaid
timeline
    title JIT code memory protection
    2010 : JIT spraying (Blazakis) - Flash constants become shellcode
    2013 : JIT-ROP - reading code at run time defeats fine-grained randomization
    2015 : Firefox enables W^X JIT code on Nightly (ships Firefox 46)
    2016 : iOS 10 "bulletproof JIT" - double mapping with a hidden RW view
    2017 : Edge Arbitrary Code Guard + out-of-process JIT ; DACHSHUND finds constant-blinding leaks
    2018 : Project Zero finds holes in Edge's JIT server
    2020 : Apple silicon - MAP_JIT per-thread W^X for all apps ; PKU Pitfalls
    2022 : .NET 7 W^X on by default (double mapping)
    2023 : V8 drops mprotect write protection for PKU ; Firefox 116 back to RWX off Apple silicon
    2024 : Linux 6.12 adds Arm POE
    2026 : HotSpot lazy W^X switching on macOS AArch64 (4M mode flips down to 45K at jshell start-up)
```

- **The RWX era and JIT spraying (2010).** Blazakis showed that ActionScript expressions like `a ^ 0x3c909090 ^ ...` compile to x86 `xor` instructions whose immediates are attacker-chosen bytes; jumping into the middle of them runs a different, attacker-designed instruction stream ([WOOT 2010](https://static.usenix.org/legacy/events/woot10/tech/full_papers/Blazakis.pdf)). The JIT, not the attacker, wrote the shellcode, so even a perfect W^X wouldn't have stopped it. Engines answered with **constant blinding** (below).
- **JIT-ROP (2013).** Snow et al. showed that an attacker can "repeatedly abuse a memory disclosure to map an application's memory layout on-the-fly", find gadgets and compile a ROP payload at run time, concluding that "fine-grained ASLR may not be as promising as first thought" ([IEEE S&P 2013](https://www.cs.unc.edu/~fabian/papers/oakland2013.pdf)). This pushed interest in execute-only memory, which still isn't widely usable (see [[#Where It Is Now|Where It Is Now]]).
- **Firefox W^X (2015 to 2016).** SpiderMonkey made every JIT page "either executable *or* writable, never both", flipping with `mprotect`/`VirtualProtect` through an `AutoWritableJitCode` RAII guard. Measured cost was under 1% on Kraken and Octane, under 3% on SunSpider and under 4% on macOS where `mprotect` is slower. It stayed cheap because Baseline IC stubs are shared and called indirectly, so attaching a stub doesn't write code ([de Mooij 2015](https://jandemooij.nl/blog/wx-jit-code-enabled-in-firefox/)). De Mooij considered double mapping and rejected it because, to be safe, the RW view would have to live in another process.
- **iOS "bulletproof JIT" (2016).** JavaScriptCore mapped the JIT region twice, "once as r-x for execution and once as rw- for writing", with the RW view at a secret address. Project Zero later called it "rather easy to defeat due to the lack of CFI, for example via ROP" ([Groß 2020](https://projectzero.google/2020/09/jitsploitation-three.html)).
- **Out-of-process JIT (2017).** Microsoft's Arbitrary Code Guard (ACG) forbids a process from creating new executable pages or making existing code writable. To keep a JIT, Edge moved Chakra's compiler into a separate sandboxed process that "maps it into the requesting content process" ([Microsoft 2017](https://blogs.windows.com/msedgedev/2017/02/23/mitigating-arbitrary-native-code-execution)). Project Zero's Ivan Fratric then found "multiple issues" in the JIT server itself in 2018 ([Project Zero](https://projectzero.google/2018/05/bypassing-mitigations-by-attacking-jit.html)): moving the JIT out of process moves the attack surface rather than removing it. Edge switched to Chromium and V8 in 2020, which ended this design in a shipping browser.
- **Per-thread permissions (2020).** Apple silicon enforces that "a thread cannot write to a memory region and run instructions in that region at the same time" for all apps ([Apple](https://developer.apple.com/documentation/apple-silicon/porting-just-in-time-compilers-to-apple-silicon)). On iOS, JavaScriptCore combined APRR with pointer authentication and hash checks of emitted code; Project Zero judged APRR alone "fairly easy to bypass", but the combination forced them into narrow bugs such as unsigned code pointers and signal-handler corruption, fixed in iOS 13.6 ([Groß 2020](https://projectzero.google/2020/09/jitsploitation-three.html)).
- **PKU's limits (2020).** Connor et al. showed that PKU-based isolation can be bypassed by using "the kernel as a confused deputy" through system objects (for example `/proc/self/mem` or `mprotect`) ([USENIX Security 2020](https://www.usenix.org/conference/usenixsecurity20/presentation/connor)). Follow-up work such as Jenny filters system calls for PKU-based isolation ([USENIX Security 2022](https://www.usenix.org/conference/usenixsecurity22/presentation/schrammel)). This is why V8's design asks for syscall filtering and memory sealing alongside PKU ([V8 CFI post](https://v8.dev/blog/control-flow-integrity)).
- **.NET (2021 to 2022).** CoreCLR turned W^X on by default in .NET 7 using double mapping; it had been on by default only on macOS arm64 in .NET 6 ([Bughiu](https://startdebugging.net/2026/09/what-is-the-w-xor-x-flag-in-dotnet-and-does-native-aot-need-it/)).
- **Dropping the `mprotect` flip (2022 to 2023).** In August 2022, V8's Hannes Payer told an embedder that code-memory write protection can be switched off with `--nowrite_protect_code_memory` and that "The security benefits of this feature are quite small" ([v8-dev](https://groups.google.com/g/v8-dev/c/OvqzZHemtDI)). By 2023 V8 had disabled it, and Mozilla followed: "Our W^X scheme adds a fair amount of overhead on Speedometer 3 and page load", citing V8's decision and "known ways to bypass it" ([bug 1835876](https://bugzilla.mozilla.org/show_bug.cgi?id=1835876)). Firefox 116 went back to RWX JIT memory in content processes, except on Apple silicon, which doesn't allow RWX allocations and uses `MAP_JIT` instead. The flag no longer exists in V8's current flag list ([flag-definitions.h](https://raw.githubusercontent.com/v8/v8/main/src/flags/flag-definitions.h)).

---

## ***How It Works***

---

*Four schemes for opening a write window, then the three production designs in detail, then the separate problem of attacker-shaped constants.*

```mermaid
flowchart LR
    subgraph Flip["1. Permission flip"]
        A1[Code page RX] -->|mprotect RW| A2[RW: JIT writes<br/>every thread can write] -->|mprotect RX| A1
    end
    subgraph Dual["2. Double mapping"]
        P[(Physical pages)] --- B1[View A: RX<br/>threads run here]
        P --- B2[View B: RW<br/>JIT writes here]
    end
    subgraph PerThread["3. Per-thread permission"]
        C1[Code page<br/>key K] --> C2{This thread's<br/>PKRU / POR / APRR}
        C2 -->|JIT thread, inside scope| C3[writable]
        C2 -->|every other thread| C4[not writable]
    end
    subgraph OOP["4. Out-of-process JIT"]
        D1[JIT process<br/>compiles] -->|maps code into| D2[Content process<br/>can never make code]
    end
```

### Scheme 1 Permission Flip

*Turn the page writable, write, turn it back. Simple and portable, but every flip is a system call plus TLB shootdown, and the window is open to every thread.*

```c
// Minimal flip-based install (POSIX). code_page is page-aligned, len a page multiple.
mprotect(code_page, len, PROT_READ | PROT_WRITE);          // window opens for ALL threads
memcpy(code_page, assembled, n);
mprotect(code_page, len, PROT_READ | PROT_EXEC);           // window closes
__builtin___clear_cache((char *)code_page, (char *)code_page + n);  // i-cache sync (no-op on x86)
```

Costs and weaknesses:

- **Cost:** each `mprotect` takes the kernel's memory-map lock and must invalidate other CPUs' TLB entries for that range. Runtimes batch writes to amortize it, which is why SpiderMonkey's Baseline used shared, indirectly called IC stubs ([de Mooij](https://jandemooij.nl/blog/wx-jit-code-enabled-in-firefox/)).
- **Concurrency:** with background compilation, the main thread may be running code on a page while a compiler thread wants to install new code on it. V8's Wasm fallback therefore switches between R-X and RWX, not R-X and RW-, "due to concurrent compilation and execution", and the header calls it "slow and process-wide" ([code-space-access.h](https://chromium.googlesource.com/v8/v8/+/refs/heads/main/src/wasm/code-space-access.h)). At that point the page is briefly RWX anyway.
- **Race:** a second thread with a write primitive can write during the window.

### Scheme 2 Double Mapping

*Map the same physical memory twice. Nothing is ever RWX, and no permissions change after setup; the secret is where the writable view lives.*

```c
// Linux sketch of a double mapping, the way .NET's "doublemapper" works.
int fd = memfd_create("doublemapper", MFD_CLOEXEC);
ftruncate(fd, size);
void *rx = mmap(NULL, size, PROT_READ | PROT_EXEC,  MAP_SHARED, fd, 0); // threads run here
void *rw = mmap(NULL, size, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0); // JIT writes here
// Install: write through rw + off, run at rx + off. Same bytes, two virtual addresses.
```

- **Pros:** no system call per write, so no flip cost in steady state; no RWX page ever exists.
- **Cons:** every code pointer has two names, so the runtime must translate between them; startup pays for creating views; and the RW view is a plain writable mapping, so security rests on the attacker not finding it. Apple's 2016 version kept the RW address hidden inside execute-only code, and Project Zero noted that once an attacker knows it they "could simply write their shellcode to it" ([Groß 2020](https://projectzero.google/2020/09/jitsploitation-three.html)).
- **Usual fix:** map the RW view only briefly, or keep it in a different process.

### Scheme 3 Per-Thread Permissions

*Tag the code region with a protection key and flip only the current thread's view. This removes the race that makes Schemes 1 and 2 weak.*

```c
// Linux PKU sketch. The code region carries pkey k; by default no thread may write it.
int k = pkey_alloc(0, PKEY_DISABLE_WRITE);
pkey_mprotect(code, size, PROT_READ | PROT_WRITE | PROT_EXEC, k);  // page-table bits allow W+X...
// ...but PKRU says "write disabled" for key k on every thread.

void install(void *dst, const void *src, size_t n) {
  pkey_set(k, 0);              // WRPKRU: this thread only may write key-k pages
  memcpy(dst, src, n);
  pkey_set(k, PKEY_DISABLE_WRITE);  // back to read+execute for this thread
}
```

Note the oddity on x86: the page-table permission is RWX, and PKU provides the "W" half of W^X only per thread. Because PKU "cannot be retracted" for execute, V8 describes its PKU mode as write protection only ([code-memory-access.h](https://chromium.googlesource.com/v8/v8/+/refs/heads/main/src/common/code-memory-access.h)). Arm POE and Apple's APRR can also drop execute, so they give true per-thread W^X.

The remaining holes are not in the register but around it:

- **`WRPKRU` is an unprivileged instruction.** An attacker who can jump to a `WRPKRU` gadget, or into the JIT's own write routine, gets the window. So the write routine needs [[Control-Flow Integrity and Shadow Stacks|CFI]], and the routine must be the only place that opens the window.
- **The kernel ignores PKRU for some accesses.** Kernel threads such as io_uring workers use a default key register value ([kernel docs](https://docs.kernel.org/7.2/core-api/protection-keys.html)), and `/proc/self/mem` or a corrupted `mprotect` call can change protections behind PKU's back ([PKU Pitfalls](https://www.usenix.org/conference/usenixsecurity20/presentation/connor)). V8's design therefore wants syscall filtering after start-up and memory sealing (Apple `VM_FLAGS_PERMANENT`, OpenBSD `mimmutable`) ([V8 CFI post](https://v8.dev/blog/control-flow-integrity)).
- **Signal handlers.** A signal arriving inside the write scope runs with whatever PKRU the kernel sets; V8 suggests a pkey-tagged signal stack so that signal frames can't be corrupted from another thread ([V8 CFI post](https://v8.dev/blog/control-flow-integrity)).

### Scheme 4 Out-of-Process JIT

*If the content process may never create code, compile somewhere else and map the result in. This is the strongest model and the most expensive one.*

Under Windows ACG, "Existing code pages cannot be made writable" and "New, unsigned code pages cannot be created" in the protected process ([Microsoft 2017](https://blogs.windows.com/msedgedev/2017/02/23/mitigating-arbitrary-native-code-execution)). Edge's design:

```mermaid
sequenceDiagram
    participant C as Content process (ACG on)
    participant J as JIT process (own sandbox)
    C->>J: compile request (bytecode, profile)
    J->>J: compile to machine code
    J->>C: map RX code section into C
    C->>C: run code, never writes code memory
```

Costs: an IPC round trip per compile, a second process per tab or site, and a privileged JIT server that now parses attacker-influenced input. Fratric's 2018 audit found "multiple issues" in that server ([Project Zero](https://projectzero.google/2018/05/bypassing-mitigations-by-attacking-jit.html)). Inline-cache patching becomes a cross-process operation too, which pushes designs toward data-driven ICs (see [[Inline Caches and Code Patching]]).

### Apple MAP_JIT and Callback Allowlists

*Apple's design is per-thread W^X plus a rule about which code is allowed to open the window. It's the most complete public API for this today.*

The rules, from Apple's porting guide ([Apple](https://developer.apple.com/documentation/apple-silicon/porting-just-in-time-compilers-to-apple-silicon)):

| Rule | Detail |
|---|---|
| **Entitlement** | Under the Hardened Runtime, `com.apple.security.cs.allow-jit` lets the app call `mmap` with `MAP_JIT`; without it the call fails |
| **One region** | With Hardened Runtime and `allow-jit`, an app "can only create one memory region with the `MAP_JIT` flag set" |
| **Per-thread** | Memory protection means a thread can't write and run a region at the same time; on Apple silicon this applies to all apps |
| **Allowlisted writers** | With `com.apple.security.cs.jit-write-allowlist`, writes go through `pthread_jit_write_with_callback_np(callback, ctx)`; each executable defines at most one allowlist with `PTHREAD_JIT_WRITE_ALLOW_CALLBACKS_NP`, and calling an unlisted callback crashes the app |
| **Freeze early** | Libraries loaded with `dlopen` can add callbacks only with `jit-write-allowlist-freeze-late`, and the app must call `pthread_jit_write_freeze_callbacks_np()` "before the app starts processing untrusted inputs" |
| **Old API** | `pthread_jit_write_protect_np()` isn't available on iOS, and on macOS can't be used once the allowlist entitlement is present |
| **Cache sync** | Call `sys_icache_invalidate` before running new code, because "the instruction caches aren't coherent with data caches" |

`pthread_jit_write_with_callback_np` checks the callback is allowlisted, makes the region "writable, and not executable, for the current thread only", runs the callback, then flips back. Apple adds that the callback "needs to assume that the memory pointed to by the context pointer can be controlled by an attacker, and validate that the instructions to be written are permitted." That sentence is the whole modern threat model in one line: the window is safe only if what passes through it is checked.

For third-party browser engines on iOS (BrowserEngineKit), Apple goes further: the toggles `be_memory_inline_jit_restrict_rwx_to_rw_with_witness` and `..._to_rx_with_witness` must be inlined into the JIT's critical section; on `arm64e` the RW toggle returns a PAC-signed pointer that is checked before jumping into the code; and variables used inside the window must stay in registers or PAC-protected heap memory, not on the stack, "because an attacker might gain control of the stack" ([Apple BrowserEngineKit](https://developer.apple.com/tutorials/data/documentation/browserenginekit/protecting-code-compiled-just-in-time.md)).

HotSpot's macOS/AArch64 port (JEP 391) had to bolt this per-thread model onto a VM that assumed writable code: each VM entry point that might write code needed a W^X mode guard, added "by trial and error" where the JVM crashed ([JDK-8330170](https://bugs.openjdk.org/browse/JDK-8330170)). Lazy switching, integrated on 6 February 2026 as JDK-8328306, defers the move from `WXExec` to `WXWrite` "until we need to write": the thread enters an armed state and switches only on a real write, with a `SIGILL` handler catching any missed write site. In the change's experiments, eager switching flipped modes about 4 million times during `jshell` start-up, costing roughly 100 ms; lazy switching needed about 45 thousand ([hotspot-dev](https://mail.openjdk.org/pipermail/hotspot-dev/2026-February/118388.html)).

### V8 PKU ThreadIsolation and Validated Writes

*V8 treats its own compiler as untrusted: every write to executable memory goes through one choke point that checks the write against write-protected metadata.*

The pieces, from `code-memory-access.h` ([V8](https://chromium.googlesource.com/v8/v8/+/refs/heads/main/src/common/code-memory-access.h)):

- **`RwxMemoryWriteScope`** opens the window. On Apple arm64 it is a wrapper for "APRR/MAP_JIT"; with Intel PKU it flips the key between writable and not writable; elsewhere it is a no-op.
- **`ThreadIsolation`** is "used to protect executable memory using per-thread memory permissions". It "keeps metadata about all JIT regions in write-protected memory": which pages are JIT pages and which allocations live on them.
- **`WritableJitAllocation`**: "All writes to executable memory should go through this object since it adds validation".
- **Flag:** `--memory-protection-keys` defaults to true ("protect code memory with PKU if available"), and `--force-memory-protection-keys` fails start-up if PKU is missing ([flag-definitions.h](https://raw.githubusercontent.com/v8/v8/main/src/flags/flag-definitions.h)).

The reasoning is laid out in V8's 2023 CFI post: once JIT pages are not attacker-writable, the attacker moves to the inputs. Generated code sits in heap `AssemblerBuffer`s, and protecting those "just shifts the problem" because the pointers to them need protecting too. Hence the rule "any write to a pointer that comes from unprotected memory is game over", short self-contained critical sections, and the goal to "validate that it doesn't lead to arbitrary control-flow" before writing anything ([V8 CFI post](https://v8.dev/blog/control-flow-integrity)). In other words, V8 is building a small verifier between its compiler and its code heap, the same shape as the verifier in [[eBPF]] or a [[Software Fault Isolation]] validator, but checking only control-flow safety.

Deployment is the catch. A comment in V8's CFI design doc cites about 20% PKU support on Linux and about 1% on ChromeOS, with no PKU on macOS or Windows ([V8 CFI plans](https://docs.google.com/document/u/0/d/1O2jwK4dxI3nRcOJuPYkonhTkNQfbmwdvxQMyXgeaRHo/mobilebasic)). On machines without PKU or `MAP_JIT`, V8's JS code space has no write protection at all, and Wasm code falls back to the slow `mprotect` R-X/RWX switch ([code-space-access.h](https://chromium.googlesource.com/v8/v8/+/refs/heads/main/src/wasm/code-space-access.h)).

When even that isn't enough, V8 can run with no JIT: `--jitless` will "Disable runtime allocation of executable memory", running JavaScript in the Ignition interpreter and regular expressions in the regexp interpreter. When it shipped in V8 7.4 (2019) it cost about 40% on Speedometer 2.0 and about 80% on the Web Tooling Benchmark, but only about 6% on a YouTube TV app simulation ([flag-definitions.h](https://raw.githubusercontent.com/v8/v8/main/src/flags/flag-definitions.h), [V8 jitless](https://v8.dev/blog/jitless)).

### NET Double Mapping

*CoreCLR patches code constantly (call counting, tiering, virtual stub dispatch), so it chose a scheme with no per-write system call.*

From Bughiu's 2026 write-up of the runtime's design ([Bughiu](https://startdebugging.net/2026/09/what-is-the-w-xor-x-flag-in-dotnet-and-does-native-aot-need-it/)):

| Aspect | Detail |
|---|---|
| **Knob** | `DOTNET_EnableWriteXorExecute` (1 by default since .NET 7; `System.Runtime.EnableWriteXorExecute` in `runtimeconfig.json` from .NET 9) |
| **Linux** | `memfd_create("doublemapper", MFD_CLOEXEC)`; count views with `grep -c doublemapper /proc/<pid>/maps` |
| **FreeBSD / other Unix** | `shm_open(SHM_ANON)` / a POSIX shm object unlinked immediately |
| **macOS arm64** | No second mapping: `MAP_JIT` with per-thread `pthread_jit_write_protect_np`, so the "writable view" is the same address |
| **API inside the runtime** | `ExecutableAllocator` and the RAII `ExecutableWriterHolder` |
| **Cost** | "5 to 10 percent startup regression" on ASP.NET benchmarks, about 10% worse time to first request, no measurable steady-state difference; an early regression from creating a fresh writable mapping for each of about 50,000 jitted methods was fixed by caching the last mapping |
| **Native AOT** | Doesn't read the flag: no JIT and no `ExecutableAllocator` (see [[Closed-World AOT Compilation]]) |

The pattern (cost at start-up, nothing at steady state) matches the "install once, patch rarely" profile from [[Tiering Policies and Warm-up]].

### JIT Spraying and Constant Blinding

*W^X can't stop the JIT from writing attacker-chosen bytes if the source program asked for them. Constant blinding stops the bytes from appearing verbatim.*

**The attack.** A JavaScript function like

```javascript
function f(a) { return a ^ 0x3c909090 ^ 0x3c909090 ^ 0x3c909090; }
```

compiles on x86 to a run of `xor eax, imm32` instructions. Each is the opcode byte `35` followed by the 4 immediate bytes, little-endian:

```text
offset: 0   1   2   3   4   5   6   7   8   9  ...
bytes : 35  90  90  90  3C  35  90  90  90  3C ...
intended:  xor eax,0x3c909090 | xor eax,0x3c909090 | ...
from +1 :  nop nop nop | cmp al,0x35 | nop nop nop | cmp al,0x35 ...
```

Started at offset 1, the CPU sees three `nop`s, then `3C 35` (`cmp al, 0x35`) swallows the next opcode, and the pattern repeats. Replace the `90`s with useful 3-byte instructions and the attacker has a shellcode that the JIT wrote legitimately ([Blazakis 2010](https://static.usenix.org/legacy/events/woot10/tech/full_papers/Blazakis.pdf)). Spraying many copies makes a random jump likely to land in one.

**Constant blinding.** Never emit an attacker-chosen immediate verbatim. Pick a random key $R$ at compile time and emit

$$\text{mov}\ \ r,\ (K \oplus R);\qquad \text{xor}\ \ r,\ R$$

*In words: the register still ends up holding $K$, because $(K \oplus R) \oplus R = K$, but neither immediate in the code stream is the attacker's constant.*

```text
; unblinded                      ; blinded (R = 0x5ad1e2f7 chosen at compile time)
xor eax, 0x3c909090              mov ecx, 0x66417267     ; 0x3c909090 ^ 0x5ad1e2f7
                                 xor ecx, 0x5ad1e2f7
                                 xor eax, ecx
```

It costs an extra instruction and a register per constant, so engines skip "small" constants and some tiers. Maisuradze et al.'s DACHSHUND fuzzed Chrome and Edge JITs looking for constants that survive: they found 22 unique leaking patterns in Chrome (only from the optimizing compiler) and 21 in Edge (baseline and optimizing), including blinded constants "that second-stage code optimizers revert to a non-protected form", and showed 32-bit constants survive, not just 2-byte ones ([NDSS 2017](https://www.ndss-symposium.org/wp-content/uploads/2017/09/ndss2017_05B-1_Maisuradze_paper.pdf)). Firefox was left out of that study because SpiderMonkey didn't blind constants.

The same attack hit the Linux kernel's BPF JIT, where Reshetova et al. argued "randomization can't stop BPF JIT spray" ([Black Hat EU 2016](https://www.blackhat.com/docs/eu-16/materials/eu-16-Reshetova-Randomization-Can't-Stop-BPF-JIT-Spray-wp.pdf)); the kernel added generic constant blinding in 2016, which rewrites every 32- and 64-bit immediate into a masked register sequence before JIT compilation. It is controlled by the `net.core.bpf_jit_harden` sysctl (0 off by default, 1 for unprivileged users, 2 for everyone), and the documentation says it "trades off performance, but can mitigate JIT spraying" ([netdev, May 2016](https://lore.kernel.org/all/cover.1463158442.git.daniel@iogearbox.net/T/)); and a 2026 patch series proposes moving blinding from each architecture's JIT into the verifier ([LKML, Mar 2026](https://lkml.iu.edu/hypermail/linux/kernel/2603.1/02852.html)). The kernel's 7.2 hardening against spraying through reused JIT memory is covered in [[Kernel Security Hardening]].

Other code-shaping defenses:

- **Randomized placement:** random gaps or NOP padding so the sprayed code's offset is unpredictable.
- **Constants out of code:** load constants from a non-executable data section instead of immediates. SpiderMonkey's JIT-spray meta-bug plans exactly this, plus randomized constant locations, position-independent code and execute-only memory ([bug 1886557](https://bugzilla.mozilla.org/show_bug.cgi?id=1886557)).
- **CFI:** spraying needs a jump into the *middle* of an instruction. Landing pads (Intel IBT `endbr64`, Arm BTI) make most such targets fault, which is why CFI is the long-term answer to both spraying and code reuse (see [[Control-Flow Integrity and Shadow Stacks]]).
- **Execute-only memory:** stops JIT-ROP-style reading of code to find gadgets ([Snow et al. 2013](https://www.cs.unc.edu/~fabian/papers/oakland2013.pdf)), but mainstream OS support is patchy; Mozilla's plan notes X-only pages aren't supported on Windows or on LTS Linux distributions ([bug 1886557](https://bugzilla.mozilla.org/show_bug.cgi?id=1886557)).

### Comparing the Schemes

*No scheme is free and none is complete on its own. The right column is what each needs alongside it.*

| Scheme | Race with other threads? | Cost per write | Startup cost | Hardware needed | Still needs |
|---|---|---|---|---|---|
| **RWX (no protection)** | n/a, always writable | None | None | None | Everything |
| **Permission flip** | Yes | Syscall + TLB shootdown | Low | None | CFI; batching |
| **Double mapping** | Yes, if RW view found | None | Views, translation | None | Hiding or short-lived RW view |
| **Per-thread (PKU)** | No | A few cycles | Low | Intel PKU (Linux) | CFI, syscall filter, write validation; no execute removal |
| **Per-thread (APRR, POE)** | No | A few cycles | Low | Apple silicon, Armv8.9 POE | CFI/PAC, write validation |
| **Out-of-process JIT** | No (no writer in process) | IPC per compile/patch | A process | None | Hardened JIT server |
| **No JIT (jitless)** | No | n/a | n/a | None | Accept interpreter speed |

---

## ***Where It Is Now***

---

*As of December 2026: per-thread permissions are the standard where hardware has them, everyone else mostly runs RWX or double-mapped code, and the frontier is validating what goes through the write window.*

| Runtime | Scheme today | Notes |
|---|---|---|
| **V8 (Chrome, Node.js, Deno)** | PKU on x86-64 Linux when available; `MAP_JIT`/APRR on Apple arm64; otherwise no JS code-space write protection | `--memory-protection-keys` on by default; `ThreadIsolation` validates writes ([code-memory-access.h](https://chromium.googlesource.com/v8/v8/+/refs/heads/main/src/common/code-memory-access.h), [flags](https://raw.githubusercontent.com/v8/v8/main/src/flags/flag-definitions.h)) |
| **SpiderMonkey (Firefox)** | RWX in content processes since Firefox 116; `MAP_JIT` with `pthread_jit_write_protect_np` on Apple silicon | JIT-spray meta-bug open, priority lowered to P3, waiting on execute-only memory support ([bug 1835876](https://bugzilla.mozilla.org/show_bug.cgi?id=1835876), [bug 1886557](https://bugzilla.mozilla.org/show_bug.cgi?id=1886557)) |
| **JavaScriptCore (Safari)** | APRR/`MAP_JIT` per-thread W^X with inlined write routine, [[Pointer Authentication|PAC]] and emitted-code checks | Third-party iOS engines must follow the BrowserEngineKit rules ([Apple](https://developer.apple.com/tutorials/data/documentation/browserenginekit/protecting-code-compiled-just-in-time.md)) |
| **CoreCLR (.NET)** | Double mapping, on by default since .NET 7; `MAP_JIT` on macOS arm64 | Startup cost only ([Bughiu](https://startdebugging.net/2026/09/what-is-the-w-xor-x-flag-in-dotnet-and-does-native-aot-need-it/)) |
| **HotSpot (OpenJDK)** | Per-thread W^X on macOS AArch64, now switched lazily (JDK-8328306, Feb 2026) | Elsewhere the code cache is managed as described in [[Code Cache Management]] ([hotspot-dev](https://mail.openjdk.org/pipermail/hotspot-dev/2026-February/118388.html)) |
| **Linux BPF JIT** | Constant blinding via the `bpf_jit_harden` sysctl | 2026 proposal to move blinding into the verifier ([LKML](https://lkml.iu.edu/hypermail/linux/kernel/2603.1/02852.html)) |

- **Hardware.** Linux 6.12 added Arm POE support, which, unlike x86 PKU, can remove execute permission per key ([Phoronix](https://phoronix.com/news/Linux-6.12-ARM64-Changes), [kernel docs](https://docs.kernel.org/7.2/core-api/protection-keys.html)). That makes true per-thread W^X possible on Linux/Arm once CPUs with FEAT_S1POE are common. V8's CFI post named POE as Arm's counterpart to pkeys in 2023 ([V8](https://v8.dev/blog/control-flow-integrity)).
- **The browser trend.** The industry has moved away from "W^X everywhere at any cost". Both V8 and SpiderMonkey dropped the `mprotect` flip because it cost page-load time and didn't hold up against an attacker with a write primitive and a second thread. The effort went instead into making memory corruption less useful in the first place: V8's heap sandbox (see [[Software Fault Isolation]]), CFI, and process isolation (see [[Spectre Mitigations in Compilers]]).
- **No-JIT modes as a security setting.** V8's `--jitless` and similar modes (for example browser settings that turn off the JIT for less-visited sites, noted in [[JIT Compilation]]) remove the code heap as a target at the cost of peak speed.
- **Research.** PKU-based in-process isolation (for example NoJITsu, which uses Intel MPK to protect each memory region of a JavaScript engine according to its role in code generation, [NDSS 2020](https://www.ndss-symposium.org/ndss-paper/nojitsu-locking-down-javascript-engines), and Jenny's syscall filtering) keeps showing that the protection key itself is the easy part and the kernel interface is the hard part ([Jenny](https://www.usenix.org/conference/usenixsecurity22/presentation/schrammel)).

---

## ***Trade-offs & Open Problems***

---

*The write window is a tiny piece of the problem. What goes through it, who can open it, and what the kernel does behind its back are the open questions.*

- **Speed versus protection.** Turning off flip-based W^X improved some Firefox page-load measurements by about 4 to 7% in the 2023 Perfherder alerts (a few got worse), for protection both browser teams judged weak ([bug 1835876](https://bugzilla.mozilla.org/show_bug.cgi?id=1835876)). Per-thread schemes fix the cost but only on hardware that has them; on Windows and most Arm Linux machines today there is no cheap, race-free option.
- **Validated writes are a compiler-verification problem.** Checking that emitted code "doesn't lead to arbitrary control-flow" means decoding and checking every instruction written, for every ISA, without making compilation slow. It is close to an SFI validator (see [[Software Fault Isolation]]) and to [[Translation Validation]], but for a moving target. The alternative is to prove once that the JIT never emits bad code; see [[Verified JIT Compilers]].
- **Inline caches and patching.** Every patch is a write; heavily patching designs pay at every IC transition. This is one reason engines moved IC state into data (see [[Inline Caches and Code Patching]]).
- **Kernel as confused deputy.** PKU can be bypassed through `/proc/self/mem`, `mprotect`, signal frames and kernel threads that don't honor the key register ([PKU Pitfalls](https://www.usenix.org/conference/usenixsecurity20/presentation/connor), [kernel docs](https://docs.kernel.org/7.2/core-api/protection-keys.html)). Memory sealing and syscall filtering help but aren't universal.
- **Constant blinding is incomplete by design.** Engines skip small constants and cheap tiers for speed, and optimizers can undo blinding ([DACHSHUND](https://www.ndss-symposium.org/wp-content/uploads/2017/09/ndss2017_05B-1_Maisuradze_paper.pdf)). Moving constants into data pages and CFI landing pads are the more robust answers.
- **Execute-only memory.** Would stop reading code for gadgets (JIT-ROP) and for constant locations, but OS support is uneven, which is what is holding up SpiderMonkey's plan ([bug 1886557](https://bugzilla.mozilla.org/show_bug.cgi?id=1886557)).
- **Out-of-process JIT** gives the strongest guarantee but costs IPC and a privileged compile server; Edge's version ended when Edge moved to Chromium.
- **i-cache coherence still applies.** Whatever the scheme, after writing code the runtime must make it visible to instruction fetch (Apple's `sys_icache_invalidate`, Arm `ic ivau`, on RISC-V Linux the `riscv_flush_icache` system call, because the default ABI [prohibits `fence.i` in user programs](https://docs.kernel.org/7.3/arch/riscv/cmodx.html)); see [[Inline Caches and Code Patching]]. That call can fail, and a review of [[Verified JIT Compilers|SafeJIT's proof]] caught an engine that ignored the result.

---

## ***Resources***

---

*Primary sources first, then the attack papers that shaped the field.*

**Platform and engine documentation**
- [Porting just-in-time compilers to Apple silicon](https://developer.apple.com/documentation/apple-silicon/porting-just-in-time-compilers-to-apple-silicon) (Apple): `MAP_JIT`, entitlements, callback allowlists.
- [Protecting code compiled just in time](https://developer.apple.com/tutorials/data/documentation/browserenginekit/protecting-code-compiled-just-in-time.md) (Apple BrowserEngineKit): inlined toggles, PAC witnesses.
- [Control-flow Integrity in V8](https://v8.dev/blog/control-flow-integrity) (Röttger, Oct 2023): threat model, pkeys, POE, validated writes.
- V8 source: [code-memory-access.h](https://chromium.googlesource.com/v8/v8/+/refs/heads/main/src/common/code-memory-access.h), [wasm/code-space-access.h](https://chromium.googlesource.com/v8/v8/+/refs/heads/main/src/wasm/code-space-access.h), [flag-definitions.h](https://raw.githubusercontent.com/v8/v8/main/src/flags/flag-definitions.h).
- [V8 CFI plans](https://docs.google.com/document/u/0/d/1O2jwK4dxI3nRcOJuPYkonhTkNQfbmwdvxQMyXgeaRHo/mobilebasic) (design doc, with PKU deployment numbers in comments); [Wasm PKU write protection issue 11714](https://groups.google.com/g/v8-reviews/c/vQyf4P407zc); [v8-dev mmap contention thread](https://groups.google.com/g/v8-dev/c/OvqzZHemtDI) (Aug 2022).
- [JIT-less V8](https://v8.dev/blog/jitless) (V8 blog).
- [W^X JIT-code enabled in Firefox](https://jandemooij.nl/blog/wx-jit-code-enabled-in-firefox/) (de Mooij, 2015); Mozilla [bug 1835876](https://bugzilla.mozilla.org/show_bug.cgi?id=1835876) (W^X off, Firefox 116) and [bug 1886557](https://bugzilla.mozilla.org/show_bug.cgi?id=1886557) (JIT-spray meta-bug).
- [What is the W^X flag in .NET](https://startdebugging.net/2026/09/what-is-the-w-xor-x-flag-in-dotnet-and-does-native-aot-need-it/) (Bughiu, Sep 2026).
- [Mitigating arbitrary native code execution in Microsoft Edge](https://blogs.windows.com/msedgedev/2017/02/23/mitigating-arbitrary-native-code-execution) (Microsoft, 2017).
- [Memory Protection Keys](https://docs.kernel.org/7.2/core-api/protection-keys.html) (Linux kernel docs); [Linux 6.12 Arm POE](https://phoronix.com/news/Linux-6.12-ARM64-Changes) (Phoronix).
- OpenJDK: [JDK-8330170](https://bugs.openjdk.org/browse/JDK-8330170), [JDK-8328306 integrated](https://mail.openjdk.org/pipermail/hotspot-dev/2026-February/118388.html) (Feb 2026).

**Attacks and analyses**
- [Interpreter Exploitation: Pointer Inference and JIT Spraying](https://static.usenix.org/legacy/events/woot10/tech/full_papers/Blazakis.pdf) (Blazakis, WOOT 2010).
- [Just-In-Time Code Reuse](https://www.cs.unc.edu/~fabian/papers/oakland2013.pdf) (Snow et al., IEEE S&P 2013).
- [DACHSHUND: Digging for and Securing Against (Non-)Blinded Constants in JIT Code](https://www.ndss-symposium.org/wp-content/uploads/2017/09/ndss2017_05B-1_Maisuradze_paper.pdf) (Maisuradze et al., NDSS 2017).
- [Randomization Can't Stop BPF JIT Spray](https://www.blackhat.com/docs/eu-16/materials/eu-16-Reshetova-Randomization-Can't-Stop-BPF-JIT-Spray-wp.pdf) (Reshetova et al., Black Hat EU 2016).
- [Bypassing Mitigations by Attacking JIT Server in Microsoft Edge](https://projectzero.google/2018/05/bypassing-mitigations-by-attacking-jit.html) (Fratric, Project Zero, 2018).
- [JITSploitation III: Subverting Control Flow](https://projectzero.google/2020/09/jitsploitation-three.html) (Groß, Project Zero, 2020).
- [PKU Pitfalls](https://www.usenix.org/conference/usenixsecurity20/presentation/connor) (Connor et al., USENIX Security 2020); [Jenny](https://www.usenix.org/conference/usenixsecurity22/presentation/schrammel) (Schrammel et al., USENIX Security 2022).
- [NoJITsu: Locking Down JavaScript Engines](https://www.ndss-symposium.org/ndss-paper/nojitsu-locking-down-javascript-engines) (Park et al., NDSS 2020; [Black Hat USA 2020 slides](https://i.blackhat.com/USA-20/Wednesday/us-20-Park-NoJITsu-Locking-Down-JavaScript-Engines.pdf)).
- [BPF constant blinding series](https://lore.kernel.org/all/cover.1463158442.git.daniel@iogearbox.net/T/) (Borkmann, netdev, May 2016).
- [bpf: Move constants blinding from JIT to verifier](https://lkml.iu.edu/hypermail/linux/kernel/2603.1/02852.html) (LKML, Mar 2026).

---

## ***Related Notes***

---

*The vault notes nearest to JIT code memory protection: where JIT code is written, where it lives, and the other defenses it depends on.*

- [[JIT Compilation]] — The overview; its security table introduced W^X and JIT spraying, which this note covers in depth.
- [[Inline Caches and Code Patching]] — The most frequent writer into code memory, and i-cache maintenance after each write.
- [[Code Cache Management]] — Where JIT code lives, how it is allocated, flushed and compacted.
- [[Tiering Policies and Warm-up]] — Why W^X costs show up at start-up and not at steady state.
- [[Deoptimization and Speculation]] — Invalidation patches that must go through the write window.
- [[Control-Flow Integrity and Shadow Stacks]] — Planned: CET, BTI and PAC, which keep attackers from jumping to the write routine or into sprayed constants.
- [[Software Fault Isolation]] — V8's heap sandbox and validators, the other half of making JIT bugs survivable.
- [[Verified JIT Compilers]] — W^X and the instruction-cache flush as steps in a proof.
- [[Spectre Mitigations in Compilers]] — The process-isolation side of browser hardening.
- [[Hardened Allocators and Type Isolation]] — Making the memory-corruption primitive harder to get in the first place.
- [[Closed-World AOT Compilation]] — Native AOT avoids the problem by never generating code at run time.
- [[WebAssembly]] — Wasm code spaces use the same write scopes, with an `mprotect` fallback.
- [[eBPF]] — The kernel's JIT, with constant blinding and a verifier in front of code emission.
- [[Kernel Security Hardening]] — Linux 7.2's BPF JIT spraying hardening.
- [[Virtual Memory and Paging]] — Page permission bits, NX and the protection-key bits in the PTE.
- [[Transient Execution Attacks and Mitigations]] — Why speculative attacks are handled by isolation rather than by page permissions.
- [[Quickening and Interpreter Specialization]] — Planned: the no-JIT path that rewrites bytecode (data) rather than machine code.
- [[Multi-Stage Programming]] — Planned: generating code at run time from the language side.
- [[Pointer Authentication]] — Arm PAC and arm64e, which sign the code pointers a JIT emits and the witnesses BrowserEngineKit returns.
