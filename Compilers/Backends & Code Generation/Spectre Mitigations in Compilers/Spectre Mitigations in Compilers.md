---
tags:
  - compilers
  - security
  - spectre
  - speculative-execution
  - speculative-load-hardening
  - retpoline
  - index-masking
  - lfence
  - jit
  - webassembly
  - llvm
  - gcc
  - msvc
status: complete
sources:
  - https://spectreattack.com/spectre.pdf
  - https://support.google.com/faqs/answer/7625886
  - https://lists.llvm.org/pipermail/llvm-dev/2018-March/122085.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20180716/570362.html
  - https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.2/LLVM/llvm/html/SpeculativeLoadHardening.html
  - https://learn.microsoft.com/en-us/cpp/build/reference/qspectre
  - https://devblogs.microsoft.com/cppblog/more-spectre-mitigations-in-msvc/
  - https://paulkocher.com/doc/MicrosoftCompilerSpectreMitigation.html
  - https://lwn.net/SubscriberLink/759423/a5b2551b2383f529/
  - https://docs.kernel.org/staging/speculation.html
  - https://docs.kernel.org/admin-guide/hw-vuln/indirect-target-selection.html
  - https://lkml.rescloud.iu.edu/2112.1/03097.html
  - https://webkit.org/?p=8048
  - https://v8.dev/blog/spectre
  - https://v8.dev/docs/untrusted-code-mitigations
  - https://arxiv.org/abs/1902.05178
  - https://developer.chrome.com/blog/enabling-shared-array-buffer
  - https://golang.google.cn/wiki/Spectre
  - https://docs.wasmtime.dev/api/src/wasmtime_cranelift/bounds_checks.rs.html
  - https://arxiv.org/abs/2102.12730
  - https://www.usenix.org/conference/usenixsecurity21/presentation/narayan
  - https://www.usenix.org/conference/usenixsecurity23/presentation/zhangzhiyuan-slh
  - https://eprint.iacr.org/2022/1270
  - https://arxiv.org/pdf/2502.03203v3
  - https://arxiv.org/html/2611.18463
  - http://www.mail-archive.com/cfe-commits@lists.llvm.org/msg623437.html
  - https://rust-lang.github.io/rust-project-goals/2026/Rust-for-Linux-compiler.html
  - https://doc.rust-lang.org/unstable-book/compiler-flags/function-return.html
  - https://blog.quarkslab.com/clang-hardening-cheat-sheet-ten-years-later.html
created: 2026-11-29
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Bounds Check That Lies|The Bounds Check That Lies]]
    - [[#Three Threat Models|Three Threat Models]]
    - [[#The Mitigation Menu|The Mitigation Menu]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Fences - Stop Speculation Outright|Fences - Stop Speculation Outright]]
    - [[#Index Masking - Clamp Without a Branch|Index Masking - Clamp Without a Branch]]
    - [[#Speculative Load Hardening|Speculative Load Hardening]]
    - [[#Measured - SLH Versus lfence|Measured - SLH Versus lfence]]
    - [[#Retpolines, Return Thunks and Straight-Line Speculation|Retpolines, Return Thunks and Straight-Line Speculation]]
    - [[#JITs and Sandboxes - From Poisoning to Process Isolation|JITs and Sandboxes - From Poisoning to Process Isolation]]
    - [[#Cryptographic Code - Selective and Ultimate SLH|Cryptographic Code - Selective and Ultimate SLH]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Spectre made every compiler a security tool overnight: a correct program can leak secrets through code the CPU runs speculatively and then throws away. Compilers answer with four families of rewrites (fences, branch-free index masking, speculative load hardening, and thunks that starve the branch predictor), each trading coverage against cost, and for untrusted code in the same process none of them was enough.*

- **The core trick.** Spectre variant 1 ("bounds check bypass") trains a branch, then feeds an out-of-bounds index; the CPU speculatively reads past the check and leaves a cache footprint that reveals the byte ([Kocher et al., 2018](https://spectreattack.com/spectre.pdf)). The architectural result is discarded, so no amount of ordinary correctness reasoning sees a bug. The hardware side is in [[Transient Execution Attacks and Mitigations]]; this note is about what compilers emit.
- **Fences** (`lfence` on x86, `CSDB`/`SB` on Arm) stop speculation and are simple, but on every branch they are "catastrophic": LLVM measured -74.8% throughput on Google microbenchmarks. MSVC's `/Qspectre` inserts them only at recognised patterns and, in Paul Kocher's February 2018 test, protected 2 of 15 vulnerable functions.
- **Index masking** clamps an index with arithmetic the CPU does not predict (`and`, `cmov`), so a speculated access stays in bounds. It is the Linux kernel's `array_index_nospec()`, WebKit's power-of-two masks, Go's `-spectre=index` and Wasmtime's `select_spectre_guard`.
- **Speculative Load Hardening (SLH)**, Chandler Carruth's LLVM pass (2018), threads a "misprediction predicate" through every branch with `cmov` and ORs it into loaded values and addresses, so a mispredicted path computes garbage. It cost -36.4% versus -74.8% for fences in LLVM's own numbers; on this machine it made a binary search 1.6x slower and a histogram 1.7x slower, where fences made them 2.2x and 13.4x slower.
- **Variant 2 (branch target injection)** is handled by **retpolines**: indirect calls go through a thunk that the return predictor handles and that traps speculation in a `pause; lfence` loop. Retbleed (2022) added **return thunks** and Intel's ITS (2025) added more patching, all built on the same compiler flags.
- **JITs lost.** V8's poisoning cost under 20% on Octane but could not stop variant 4; Google concluded that "speculative vulnerabilities on today's hardware defeat all language-enforced confidentiality" and moved Chrome to **site isolation** ([Mcilroy et al., 2019](https://arxiv.org/abs/1902.05178)).
- **As of November 2026:** the toolbox is stable and mostly opt-in (Clang `-mspeculative-load-hardening`, GCC `__builtin_speculation_safe_value`, MSVC `/Qspectre*`, Go `-spectre`); the kernel is the heaviest user, via retpoline and return-thunk flags that Rust is still stabilising; and research has moved to provably complete, selective variants of SLH for cryptographic code.

## ***The Problem***
---
*Compilers reason about what a program does when it runs correctly. Spectre attacks what the processor does while it is guessing, which the compiler never modelled and cannot see.*

Every optimizing compiler assumes that a branch guards what follows it: inside `if (x < size)`, the index is in bounds, and [[Bounds Check Elimination]] uses exactly that fact to delete later checks. Out-of-order CPUs break the assumption for a few hundred instructions at a time. They predict the branch, run ahead, and roll back the registers if the guess was wrong, but not the caches, predictors or port contention that the speculative instructions touched. An attacker who can measure those (a timer and a probe array are enough) can read memory that the program never architecturally reads.

So the compiler is asked to do three unusual things:

1. **Reason about wrong paths.** Code that is dead on every correct execution still matters if the CPU might execute it speculatively.
2. **Defeat its own optimizations.** A mask that is a no-op on correct paths looks redundant to every pass that runs after it; a branch-free select is exactly what a profitability heuristic might turn back into a branch ([[Branch Lowering and If-Conversion]]).
3. **Pay for it everywhere.** Gadgets are ordinary code (array lookups, `switch` tables, virtual calls), so a complete mitigation touches almost every load and every indirect branch.

The difficulty is that cheap mitigations are incomplete and complete ones are expensive, and the attacks keep finding predictors the last mitigation did not cover.

## ***Foundations***
---
*You need three ideas: what a speculative gadget looks like in source and assembly, who the attacker is (the right mitigation depends on it), and the menu of rewrites compilers can apply.*

### The Bounds Check That Lies

*This is the canonical variant 1 gadget from the Spectre paper. The check is correct; the leak happens in the shadow of the branch.*

```c
extern unsigned char array1[16];
extern unsigned char array2[256 * 512];
extern size_t array1_size;

unsigned char victim(size_t x) {
  if (x < array1_size)
    return array2[array1[x] * 512];   // secret byte picks a cache line
  return 0;
}
```

Clang 18 at `-O2` (non-PIC, built here on 29 November 2026):

```asm
victim:
    cmpq   %rdi, array1_size(%rip)
    jbe    .LBB0_1                 ; predicted "in bounds" after training
    movzbl array1(%rdi), %eax      ; speculative out-of-bounds read: the secret
    shll   $9, %eax
    movzbl array2(%rax), %eax      ; secret-dependent load: the cache footprint
    retq
.LBB0_1:
    xorl   %eax, %eax
    retq
```

*In plain words: if `array1_size` is not in cache, the `cmpq` takes a long time to resolve, and the CPU runs the two loads with whatever `x` the attacker sent. The first reads any byte of memory relative to `array1`; the second touches one of 256 cache lines chosen by that byte. Afterwards the attacker times accesses to `array2` to see which line is warm.*

The pattern needs two things: an **access** that reads out of bounds under misprediction, and a **transmitter** that turns the value into a microarchitectural change (usually a second, dependent load). Mitigations attack one or the other.

### Three Threat Models

*"Spectre-safe" means different things depending on where the attacker's code runs. The cost a project will accept follows from which of these it faces.*

| Setting | Attacker controls | What must hold | Typical answer |
|---|---|---|---|
| **Kernel or privileged service** | Inputs (syscall arguments, requests) and code in another process or privilege level | No gadget in the victim leaks under attacker-chosen inputs; predictors cannot be steered across the boundary | Hand-placed `array_index_nospec()`, retpolines or eIBRS, return thunks, predictor flushes ([[Kernel Security Hardening]]) |
| **Same-process untrusted code** (JavaScript, Wasm, plugins) | The code itself, compiled by your JIT | Generated code cannot read outside its sandbox even speculatively | JIT masking and poisoning first; in browsers, process isolation in the end ([[Software Fault Isolation]], [[WebAssembly]]) |
| **Cryptographic code** | Inputs, plus a co-located spy | Secrets never influence memory addresses or branches, even on wrong paths ("speculative constant-time") | Type systems and selective SLH, verified per program ([[Constant-Time Code Generation]]) |

The second row is the hardest. In the first, the attacker must find a gadget that already exists; in the second, they write one, and V8's engineers showed they can build a universal read gadget from ordinary language features ([Mcilroy et al., 2019](https://arxiv.org/abs/1902.05178)).

### The Mitigation Menu

*Every compiler mitigation is one of these, or a combination. The columns that matter are which variant it stops and what it costs.*

| Technique | Stops | How | Cost profile | Where |
|---|---|---|---|---|
| **Speculation barrier** | v1 (and others, locally) | `lfence` after a branch or before a load; Arm `CSDB`, `SB` | Very high if broad; near zero if placed by hand | MSVC `/Qspectre`, `/Qspectre-load`; GCC builtin on x86; LLVM `-x86-slh-lfence` |
| **Index masking** | v1, at known array accesses | Branch-free clamp: `and` with a mask, or `cmov` to 0 | Low (a few instructions per access) | Linux `array_index_nospec()`, WebKit, Go `-spectre=index`, Wasmtime |
| **Speculative load hardening** | v1, program-wide | Track misprediction in a register; poison loaded values or addresses | Medium (10% to 50%, per LLVM) | Clang/LLVM x86 and AArch64; GCC `-mtrack-speculation` on AArch64 |
| **Pointer poisoning** | Type-confusion flavour of v1 | XOR pointers with per-type keys so a wrong-type access lands in unmapped memory | Low | WebKit (2018) |
| **Retpoline** | v2 (branch target injection) | Replace indirect `call`/`jmp` with a return-based thunk | Medium to high for call-heavy code | GCC `-mindirect-branch=thunk`, Clang `-mretpoline`, Go `-spectre=ret` |
| **Return thunk** | Retbleed, SRSO, ITS (return variants) | Route every `ret` through one patched location | Medium (kernel measured double-digit %) | GCC `-mfunction-return=thunk-extern`, Clang equivalent, Rust `-Zfunction-return` |
| **SLS hardening** | Straight-line speculation past `ret`/`jmp` | Emit `int3` (x86) or a barrier after unconditional control flow | Code size (about 2.4% kernel text) | GCC, Clang `-mharden-sls` |
| **Isolation** | Everything in-process | Put secrets in another address space | Memory and IPC | Chrome site isolation, Firefox Fission ([[Address Space Isolation]]) |

## ***How We Got Here***
---
*The disclosure of January 2018 produced a burst of compiler work within weeks, a sober reassessment in 2019, and a long tail of variant-specific flags as new predictors were attacked.*

```mermaid
timeline
    title Compiler responses to Spectre
    2018 : Retpoline (Google) and GCC/LLVM thunk flags (Jan)
         : MSVC /Qspectre, WebKit index masking, browser timer cuts (Jan)
         : Kocher shows /Qspectre misses 13 of 15 gadgets (Feb)
         : LLVM SLH RFC (Mar) and design doc (Jul)
         : GCC __builtin_speculation_safe_value (Jul)
         : Chrome site isolation broadly deployed (May)
    2019 : V8 "A year with Spectre" and "Spectre is here to stay"
    2020 : MSVC /Qspectre-load and -load-cf
         : Go 1.15 -spectre=index,ret
    2021 : Swivel hardens Wasm (USENIX Security)
         : Straight-line speculation flags for the kernel (Dec)
    2022 : Retbleed brings return thunks
    2023 : Ultimate SLH and typed selective SLH for crypto
    2025 : ITS patches retpoline sites per cache line
         : FSLH mechanised in Rocq
```

- **January 2018: retpolines.** Google's Paul Turner published the retpoline construct for branch target injection ([Google](https://support.google.com/faqs/answer/7625886)), and GCC and LLVM shipped thunk-emitting flags in the same month so the Linux kernel could be rebuilt. The kernel patches the thunk calls at boot to the best option for the CPU (see [[Transient Execution Attacks and Mitigations]]).
- **January 2018: quick fixes in browsers and MSVC.** WebKit shipped index masking and the first pointer poisoning on 8 January, cut timer precision to 1 ms and disabled `SharedArrayBuffer` ([Pizlo, WebKit](https://webkit.org/?p=8048)). MSVC added `/Qspectre` in Visual Studio 2017 15.5.5, inserting barriers where "speculative execution may bypass bounds checks" ([Microsoft](https://learn.microsoft.com/en-us/cpp/build/reference/qspectre)).
- **February 2018: the pattern-matching critique.** Paul Kocher wrote 15 vulnerable variants of the gadget; `/Qspectre` protected only the 2 that resembled the paper's code, and he warned of "a potentially false sense of security" ([Kocher](https://paulkocher.com/doc/MicrosoftCompilerSpectreMitigation.html)). The lesson stuck: a mitigation must be complete by construction, with analysis used only to *remove* protection where it is provably safe.
- **March to July 2018: SLH.** Chandler Carruth's RFC proposed tracking misprediction in data flow rather than blocking it ([llvm-dev](https://lists.llvm.org/pipermail/llvm-dev/2018-March/122085.html)); the design document landed with the x86 pass in July ([r337391](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20180716/570362.html)). Richard Earnshaw's GCC series, "based on a technique by Chandler Carruth," added `__builtin_speculation_safe_value` and an AArch64 tracker register with `CSDB` barriers ([LWN, July 2018](https://lwn.net/SubscriberLink/759423/a5b2551b2383f529/)).
- **2018 to 2019: JITs give up on completeness.** V8 shipped register-based "speculation poisoning" (v6.4.388.18), measured under 20% on Octane where fences and retpolines cost 2 to 3x, then found variant 4 "simply infeasible in software" and relied on site isolation ([Titzer and Sevcik, April 2019](https://v8.dev/blog/spectre)).
- **2020: broader opt-in flags.** MSVC added `/Qspectre-load` (a barrier after every load) and `/Qspectre-load-cf` (only before control flow) ([Microsoft, March 2020](https://devblogs.microsoft.com/cppblog/more-spectre-mitigations-in-msvc/)); Go 1.15 added `-spectre=index` and `-spectre=ret` ([Go wiki](https://golang.google.cn/wiki/Spectre)).
- **2021 to 2025: the tail.** Straight-line speculation hardening (December 2021, GCC 12 with backports to 11), return thunks after Retbleed (2022), and Intel's Indirect Target Selection (2025), whose kernel fix moves retpoline sites into the upper half of a cache line. Meanwhile academic work turned SLH into something provable ([USLH](https://www.usenix.org/conference/usenixsecurity23/presentation/zhangzhiyuan-slh), [typed selective SLH](https://eprint.iacr.org/2022/1270), [FSLH](https://arxiv.org/pdf/2502.03203v3)).

## ***How It Works***
---
*Each technique below is shown as the code a compiler actually emits. All listings were produced in this run (29 November 2026) with Clang 18.1.3, GCC 13.3 and Go 1.24.7 on x86-64 Linux, plus Clang targeting AArch64, unless a source is cited.*

### Fences - Stop Speculation Outright

*A barrier after the branch makes the CPU wait for the comparison before issuing the load. It is the only mitigation that is easy to reason about, and the one nobody can afford everywhere.*

On x86, `lfence` does not let later instructions start until earlier ones complete, so a fence at the top of each branch target closes the window. Clang's SLH pass can be asked to do only that (`-mllvm -x86-slh-lfence`):

```asm
victim:
    cmpq   %rdi, array1_size(%rip)
    jbe    .LBB0_1
    lfence                          ; wait until the compare has resolved
    movzbl array1(%rdi), %eax
    shll   $9, %eax
    movzbl array2(%rax), %eax
    retq
.LBB0_1:
    lfence
    xorl   %eax, %eax
    retq
```

GCC's `__builtin_speculation_safe_value(x)` takes the same route on x86, where it has no tracker register: the in-bounds path became `lfence` followed by the load. MSVC's three switches pick different coverage:

| MSVC switch | What gets a barrier | Notes |
|---|---|---|
| `/Qspectre` | Recognised bounds-check-bypass patterns | Off by default; "no guarantee that all possible instances of variant 1 are instrumented" ([docs](https://learn.microsoft.com/en-us/cpp/build/reference/qspectre)) |
| `/Qspectre-load` | Every load (`lfence` after it; indirect `jmp [rax]` becomes loads, `lfence`, `jmp`) | "The performance impact is very high" ([MSVC blog](https://devblogs.microsoft.com/cppblog/more-spectre-mitigations-in-msvc/)) |
| `/Qspectre-load-cf` | Only loads feeding `jmp`, `call`, `ret` | A subset of the above; x86 and x64 only |

`__declspec(spectre(nomitigation))` exempts a hot function, which is the right granularity: the barrier is cheap when a human places one where a gadget is known to exist.

### Index Masking - Clamp Without a Branch

*If the index is forced into range by arithmetic rather than by a branch, the CPU has nothing to mispredict. This is the cheapest complete fix for a known array access, and the one most production code uses.*

The kernel's API states the contract directly: `array_index_nospec(index, size)` "returns a sanitized index value that is bounded to [0, size) even under cpu speculation conditions" ([kernel docs](https://docs.kernel.org/staging/speculation.html)), and callers insert it between the check and the access:

```c
if (index >= MAX_ARRAY_ELEMS)
    return 0;
index = array_index_nospec(index, MAX_ARRAY_ELEMS);
return array[index];
```

Go's `-spectre=index` applies the same idea to every bounds-checked slice access. Without the flag, `func Load(s []byte, i int) byte { return s[i] }` compiles to a compare, a branch to `panicIndex`, and the load. With it, two instructions appear between the branch and the load:

```asm
    CMPQ    DI, BX              ; i < len(s)?
    JCC     panic               ; architecturally: out of bounds -> panicIndex
    MOVL    $0, CX
    CMOVQCC CX, DI              ; if i >= len(s) (carry clear), i = 0  -- data dependence, not prediction
    MOVBLZX (AX)(DI*1), AX      ; the load can only ever see s[0..len)
```

*In plain words: the `cmov` re-applies the bounds check as a data dependency. The CPU predicts branches, not `cmov` results, so on the mispredicted path the index has already been forced to zero.* The Go team quotes 5 to 10% for `index` and 10 to 15% for `ret`, and says Google does not use either for its own Go programs ([Go wiki](https://golang.google.cn/wiki/Spectre)).

Variants of the same move:

- **WebKit** ANDs indices with a mask derived from the length rounded up to a power of two. This keeps reads "within a bounded region" rather than exactly in bounds; the cost was not measurable on Speedometer and ARES-6 and under 2.5% on JetStream ([WebKit, January 2018](https://webkit.org/?p=8048)).
- **Wasmtime/Cranelift** replaces the trapping branch on a dynamic Wasm heap with `select_spectre_guard(oob, 0, addr)`, so an out-of-bounds access becomes a load from address 0, which faults. The offset must be added *before* the select, or speculation could still reach "much of the first 4GiB"; when guard pages already cover every 32-bit index, no check (and no guard) is emitted at all ([bounds_checks.rs](https://docs.wasmtime.dev/api/src/wasmtime_cranelift/bounds_checks.rs.html); see [[Software Fault Isolation]] for the three code shapes).

The weakness is coverage. Masking protects the accesses someone thought to mask; anything else (a `switch` table, a pointer field read on a mispredicted type check) is unprotected unless a compiler applies it everywhere.

### Speculative Load Hardening

*SLH does not stop speculation; it makes speculation useless. A register carries "are we on a mispredicted path?" through the program, and every load whose value could leak is ORed with it.*

The pass keeps a **predicate state** $\pi$ in a register: $0$ on correct paths, all-ones on mispredicted ones. At each conditional edge it re-tests the branch condition with a `cmov`, which the CPU does not predict:

$$\pi' = \begin{cases} -1 & \text{if the edge's condition is false (we should not be here)} \\ \pi & \text{otherwise} \end{cases}$$

and before a loaded value can reach a transmitter it is hardened:

$$v' = v \mathbin{|} \pi \qquad\text{or, for an address,}\qquad a' = a \mathbin{|} \pi$$

*In plain words: on a correct path, ORing with zero changes nothing. On a wrong path every hardened value becomes all-ones and every hardened address points to the top of the address space, so the secret never reaches the cache.* The state only ever moves from 0 to -1, so nested branches accumulate it ([LLVM design doc](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.2/LLVM/llvm/html/SpeculativeLoadHardening.html)).

The same `victim` with `-mspeculative-load-hardening`:

```asm
victim:
    movq   %rsp, %rcx
    movq   $-1, %rax
    sarq   $63, %rcx          ; recover predicate from the stack pointer's top bit
    cmpq   %rdi, array1_size(%rip)
    jbe    .LBB0_1
    cmovbeq %rax, %rcx        ; in-bounds edge: if actually x >= size, poison
    movzbl array1(%rdi), %eax ; may read a secret speculatively...
    shll   $9, %eax
    orq    %rcx, %rax         ; ...but the address built from it is poisoned
    movzbl array2(%rax), %eax ; so this load goes to an invalid address
    orb    %cl, %al           ; harden the returned value too
    jmp    .LBB0_3
.LBB0_1:
    cmovaq %rax, %rcx         ; out-of-bounds edge: if actually x < size, poison
    xorl   %eax, %eax
.LBB0_3:
    shlq   $47, %rcx
    orq    %rcx, %rsp         ; hand the predicate to the caller in RSP's high bits
    retq
```

Three design choices are visible:

- **The first load is not hardened, the second is.** SLH protects against *leaking* loaded data, so it lets `array1[x]` happen and poisons the value before it can form an address. Hardening values rather than addresses is preferred where possible because data-invariant arithmetic can run before the OR, keeping more instruction-level parallelism.
- **Calls and returns.** The predicate crosses function boundaries in the high bits of `%rsp` (`shlq $47; orq` on return, `sarq $63` on entry). A poisoned stack pointer also makes speculative returns read garbage. The alternatives (an `lfence` per call, a TLS slot, a new ABI) were rejected; per-call fences could slow recursive code "2x or more" ([design doc](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.2/LLVM/llvm/html/SpeculativeLoadHardening.html); compare [[Calling Conventions and ABIs]]).
- **Indirect calls are out of scope.** Variant 2 jumps "to arbitrary gadgets that don't include the checks," so SLH relies on retpolines for indirect calls. In the Clang 18 build here, turning on SLH also turned an ordinary function-pointer call into `callq __llvm_retpoline_r11`.

On AArch64 the same pass uses `csetm`/`csel` for the predicate, `and` to apply it (the poisoned value is 0 rather than all-ones), and a `CSDB` barrier after each hardening, which the architecture defines as making those conditional selects safe under speculation:

```asm
    cmp    sp, #0
    csetm  x16, ne            ; predicate from the stack pointer (0 = poisoned)
    ...
    csel   x16, x16, xzr, hi  ; in-bounds edge
    ldrb   w8, [x8, x0]
    and    w8, w8, w16        ; harden the loaded byte
    csdb
```

GCC's AArch64 `-mtrack-speculation` follows the same plan with a dedicated tracker register and the stack-pointer encoding, but exposes it only through `__builtin_speculation_safe_value` rather than hardening every load ([LWN](https://lwn.net/SubscriberLink/759423/a5b2551b2383f529/)).

**What SLH does not cover**, by its own design document: variant 2; secrets already in registers; code that was not recompiled; loads at constant offsets (so the low 2 GB and memory near code should be unmapped); and timing leaks from instructions other than loads. Zhang et al. showed the last one matters: "variable-time arithmetic instructions leak secret information even if they are executed only speculatively," so no SLH variant then in LLVM stopped every v1 attack ([USENIX Security 2023](https://www.usenix.org/conference/usenixsecurity23/presentation/zhangzhiyuan-slh)).

### Measured - SLH Versus lfence

*LLVM's 2018 numbers and a small benchmark run here agree on the shape: SLH costs tens of percent, fences cost multiples, and the gap widens on branchy loops.*

LLVM's design document (Haswell, `-march=haswell`):

| Workload | lfence everywhere | SLH | SLH advantage |
|---|---|---|---|
| Google microbenchmark suite | -74.8% | -36.4% | 2.5x |
| Large server, QPS (ThinLTO + PGO) | -62% | -29% | 1.8x |

The document expects 10% to 50% overhead for most programs, "with most large applications seeing a 30% overhead or less."

A two-kernel benchmark run in this session (Clang 18.1.3 `-O2`, a 4-vCPU cloud Intel Xeon at 2.3 GHz, best of 5, two runs that agreed within 5%): a binary search over a 4 MiB sorted array with 4 Mi random keys, and a 16 MiB byte histogram with a data-dependent `if`.

| Build | Binary search (ns per query) | Histogram (ns per byte) |
|---|---|---|
| `-O2` | 269 to 277 | 0.85 to 0.86 |
| `-O2 -mspeculative-load-hardening` | 427 to 448 (1.6x) | 1.46 to 1.47 (1.7x) |
| `... -mllvm -x86-slh-lfence` | 604 to 610 (2.2x) | 11.6 to 11.8 (13.4x) |

*Reading the table: the binary search is dominated by cache misses, so fences only add the waits that misses already impose; the histogram runs at about a cycle per byte, so a fence on every iteration's branch destroys the pipeline.* This is one machine and two small kernels, not a general result.

### Retpolines, Return Thunks and Straight-Line Speculation

*Variant 2 and its successors poison branch predictors rather than bounds checks, so the compiler's job is to make sure no indirect branch or return consults an attacker-trainable predictor.*

GCC 13 with `-mindirect-branch=thunk -mfunction-return=thunk -mharden-sls=all` turns `return fp(v) + 1;` into:

```asm
call_it:
    subq   $8, %rsp
    movq   %rdi, %rax
    movl   %esi, %edi
    call   __x86_indirect_thunk_rax   ; was: call *%rdi
    addq   $8, %rsp
    addl   $1, %eax
    jmp    __x86_return_thunk         ; was: ret

__x86_indirect_thunk_rax:
    call   .LIND3                     ; push a return address the RSB will predict
.LIND2:
    pause                             ; speculation lands here and spins harmlessly
    lfence
    jmp    .LIND2
.LIND3:
    mov    %rax, (%rsp)               ; overwrite the return address with the real target
    ret                               ; architecturally goes to *%rax
    int3                              ; -mharden-sls: stop straight-line speculation
```

*In plain words: the return stack buffer predicts that `ret` goes back to `.LIND2`, so the CPU speculates into a trap loop instead of a target chosen by the attacker; when the `ret` retires, the real target is taken.* The cost is a guaranteed misprediction per indirect call, which is why retpolines punish virtual dispatch, interpreters and jump tables, and why some hardened builds turn jump tables off ([[Branch Lowering and If-Conversion]]).

The related flags, as the kernel uses them:

| Flag (GCC / Clang) | Emits | Why |
|---|---|---|
| `-mindirect-branch=thunk-extern` / `-mretpoline-external-thunk` | Calls to named thunks the kernel provides | The kernel patches each site at boot (retpoline, `lfence; jmp`, or a plain indirect branch on CPUs with eIBRS) |
| `-mfunction-return=thunk-extern` | `jmp __x86_return_thunk` instead of `ret` | Retbleed and AMD's SRSO: returns fall back to the trainable predictor on some cores |
| `-mindirect-branch-cs-prefix` | A `cs` prefix on thunk calls | Gives the patcher a byte of room to rewrite a call site in place |
| `-mharden-sls=all` | `int3` after `ret` and indirect `jmp` | Straight-line speculation: some CPUs run past an unconditional transfer |

Straight-line speculation hardening was merged into the kernel in December 2021 behind `CONFIG_SLS`, tested with GCC 11 and 12; kernel text grew from 22,267,751 to 22,804,126 bytes, "roughly 2.4% additional text" ([commit](https://lkml.rescloud.iu.edu/2112.1/03097.html)). Intel's ITS (CVE-2024-28956) is the newest user: affected pre-Alder Lake cores mispredict indirect branches and returns in the lower half of a cache line, so the kernel moves vulnerable retpoline sites to thunks whose branch sits in the upper half, "relying on existing retpoline support in the kernel and in compilers" ([kernel docs](https://docs.kernel.org/admin-guide/hw-vuln/indirect-target-selection.html)).

One interaction surprised this run: Ubuntu's GCC enables `-fcf-protection` by default, and GCC rejects `-mindirect-branch` and `-mfunction-return` together with it ("are not compatible"). Retpolines and CET's indirect-branch tracking both rewrite indirect branches, so a build has to choose; see [[Control-Flow Integrity and Shadow Stacks]].

### JITs and Sandboxes - From Poisoning to Process Isolation

*A JIT is the hardest case: the attacker supplies the program. Browser engines tried compiler mitigations first, measured them, and then changed the architecture instead.*

- **V8** reserved a register as a "poison" that tracks mispredicted branches (the same idea as SLH, applied in TurboFan, the interpreter's dispatch and function calls), masked Wasm indices on 32-bit platforms, and avoided fences and retpolines because they caused "a 2–3× slowdown on the Octane benchmark." Poisoning cost "less than 20%" on Octane ([V8, 2019](https://v8.dev/blog/spectre)); the docs put it at negligible on Speedometer and up to 15% on compute-heavy code, enabled by default only where the embedder lacks process isolation ([V8 docs](https://v8.dev/docs/untrusted-code-mitigations)).
- **Why it was not enough.** Variant 4 (speculative store bypass) leaks through store-to-load forwarding, which no compiler-inserted mask covers, and the team concluded full software mitigation was infeasible. Their paper with Mcilroy, Tebbi and Verwaest generalised it: "untrusted code can construct a universal read gadget to read all memory in the same address space," and side channels "are not mere bugs, but in fact lie at the foundation of optimization" ([arXiv 1902.05178](https://arxiv.org/abs/1902.05178)). Chrome deployed site isolation "for as many platforms as possible by May 2018" and stopped assuming language-enforced confidentiality inside a renderer.
- **Timers and shared memory.** Browsers coarsened `performance.now()` (Chrome from 5 to 100 microseconds, WebKit to 1 ms) and disabled `SharedArrayBuffer`, which can build a high-resolution timer. Chrome re-enabled it only for cross-origin-isolated pages (COOP plus COEP), on Android Chrome 88 and desktop Chrome 92 ([Chrome blog](https://developer.chrome.com/blog/enabling-shared-array-buffer)).
- **WebKit's pointer poisoning** made type checks branchless: pointers are XORed with a per-type key with high bits set, chosen at compile time, so reading an object as the wrong type dereferences unmapped memory ([WebKit](https://webkit.org/?p=8048)).
- **Wasm outside the browser.** Edge platforms run many tenants' Wasm in one process, which is the same-process threat model. Swivel (Narayan et al., USENIX Security 2021) compiles Wasm into "linear blocks" whose memory accesses are masked, uses a separate return stack and flushes the BTB on transitions; probabilistic variants cost at most 10.3% (SFI) and 6.1% (CET) on SPEC CPU 2006, deterministic ones 47.3% and 96.3% geomean ([arXiv](https://arxiv.org/abs/2102.12730)). Production runtimes such as Wasmtime ship the narrower `select_spectre_guard` hardening instead (above, and in [[Software Fault Isolation]]).

### Cryptographic Code - Selective and Ultimate SLH

*Crypto libraries already avoid secret-dependent branches and addresses. That discipline makes it possible to prove Spectre v1 safety for a whole program and to harden only the few loads that need it.*

**Speculative constant-time** extends the usual constant-time rule ("no secret-dependent branches, addresses or variable-time instructions") to mispredicted paths. Shivakumar et al. (IEEE S&P 2023) enforce it with a value-dependent information-flow type system in the Jasmin framework that tracks whether execution may be misspeculating, hardening only where the type system demands it; the overhead was under 1% for Kyber and essentially zero for X25519 ([ePrint 2022/1270](https://eprint.iacr.org/2022/1270)).

At the other end, **Ultimate SLH** (Zhang, Barthe, Chuengsatiansup, Schwabe and Yarom, USENIX Security 2023) also hardens the operands of variable-time arithmetic and claims "full protection against Spectre v1," at a cost later work puts at about 150% on SPEC ([FSLH](https://arxiv.org/pdf/2502.03203v3)). **Flexible SLH** (Blanco, Ducruet, Harwig and Hriţcu, 2025) unifies the two: a mechanised proof in Rocq that value and address variants of SLH enforce a relative security guarantee for arbitrary programs, and speculative constant-time for programs that were constant-time already. The open engineering question is getting that selectivity into mainstream compilers; see [[Constant-Time Code Generation]].

## ***Where It Is Now***
---
*As of November 2026: the mitigations are mature, mostly opt-in and rarely used outside kernels, hypervisors and crypto. The live work is in kernel patching for new hardware variants, Rust parity for kernel builds, and provable selective hardening.*

- **Clang/LLVM.** `-mspeculative-load-hardening` (x86-64 and AArch64) and per-function `speculative_load_hardening` attributes remain supported; a November 2025 change made the flag "benign" for Clang modules so hardened and unhardened module builds can share artifacts, which shows it is still used in production builds ([cfe-commits](http://www.mail-archive.com/cfe-commits@lists.llvm.org/msg623437.html)). Quarkslab's January 2026 hardening guide still lists it with a "notable performance impact" and advises against the `lfence` variant ([Quarkslab](https://blog.quarkslab.com/clang-hardening-cheat-sheet-ten-years-later.html)).
- **GCC.** `__builtin_speculation_safe_value` is the portable primitive (tracker-based on AArch64 with `-mtrack-speculation`, `lfence` on x86, as observed here); retpoline, return-thunk, CS-prefix and SLS flags are what the kernel builds with.
- **MSVC.** `/Qspectre`, `/Qspectre-load` and `/Qspectre-load-cf` are all still off by default, and Spectre-mitigated runtime libraries are a separate install ([docs](https://learn.microsoft.com/en-us/cpp/build/reference/qspectre)).
- **Linux.** The compiler flags are now plumbing for whatever the newest variant needs: ITS (2025) patches retpoline sites per cache-line half and moves vulnerable returns to a static thunk ([kernel docs](https://docs.kernel.org/admin-guide/hw-vuln/indirect-target-selection.html)). The hardware story is in [[Transient Execution Attacks and Mitigations]].
- **Rust.** Rust for Linux uses `-Zfunction-return` today; `-Zretpoline`, `-Zretpoline-external-thunk`, `-Zindirect-branch-cs-prefix` and `-Zharden-sls` are listed as needed and still unstable in the 2026 project goal ([Rust project goals](https://rust-lang.github.io/rust-project-goals/2026/Rust-for-Linux-compiler.html); [unstable book](https://doc.rust-lang.org/unstable-book/compiler-flags/function-return.html)). Rust has no SLH flag of its own.
- **Go.** `-spectre=index,ret` exists since Go 1.15 and was still accepted by Go 1.24.7 here; Google calls it defence in depth and does not use it ([Go wiki](https://golang.google.cn/wiki/Spectre)).
- **Browsers and JITs.** Process isolation is the primary defence; V8's poisoning is off where site isolation is on, and `SharedArrayBuffer` needs cross-origin isolation. Wasm runtimes keep targeted masking such as Wasmtime's spectre guards.
- **Research.** Mechanised SLH (FSLH, 2025) and type-guided selective hardening are the active threads; a November 2026 arXiv preprint, *VellSSLH*, proposes sound type-guided selective SLH at the LLVM IR level ([arXiv 2611.18463](https://arxiv.org/html/2611.18463); only the title and abstract listing were seen, the paper could not be fetched in this run).

## ***Trade-offs & Open Problems***
---
*Every point on the curve is a bet: cheaper mitigations assume you know where the gadgets are, complete ones assume you can afford them, and all of them assume the hardware does not invent a new predictor tomorrow.*

- **Completeness versus cost.** Pattern-based fences are cheap and miss most gadgets (2 of 15 in Kocher's test); SLH covers all loads for tens of percent; USLH closes the arithmetic leaks for roughly 150%; full barriers cost multiples. Selective schemes win only when a type system or proof tells you where secrets are, which is realistic for crypto and unrealistic for a web server.
- **Optimizers fight mitigations.** A mask that is a no-op on correct paths is dead code to any pass that reasons only about correct paths. LLVM's SLH is a late machine-level pass that runs after the IR optimizer, and source-level masks need compiler barriers (inline assembly or an optimizer-opaque value, as in the kernel's mask helpers) so they survive optimization, the same problem [[Constant-Time Code Generation]] faces.
- **Only recompiled code is protected.** Libraries, inline assembly and JIT output built without the flag are holes. Hardened builds need hardened runtimes (MSVC ships separate libraries for this reason).
- **Indirect branches pay twice.** Retpolines turn every virtual call into a forced misprediction, which hurts exactly the code (interpreters, OO dispatch, [[Inline Caches and Code Patching]]) that relies on the indirect predictor. Hardware fixes (eIBRS, BHI controls) let the kernel drop retpolines on new CPUs, until a variant like Retbleed or ITS brings thunks back.
- **CET and retpolines conflict.** Both rewrite indirect branches; GCC refuses to combine `-fcf-protection` with thunk flags, so a distribution choosing CET by default has to choose again for kernels and hardened builds.
- **The compiler cannot see the attacker's predictor.** Variant 4 (store bypass) and cross-privilege predictor poisoning are fixed by microcode and OS controls, not code generation. For untrusted code in your process, the field's conclusion remains: isolate it.
- **Open:** selective SLH driven by types in mainstream compilers; cheap protection against speculative variable-time arithmetic; a portable language-level "speculation-safe" primitive (GCC has one, Clang 18 rejected `__builtin_speculation_safe_value` when tried here); and validating mitigations, since a missed site is silent until someone finds the gadget.

## ***Resources***
---
*Read the Spectre paper for the gadget, the LLVM SLH design document for the best explanation of compiler-side tracking, V8's two pieces for why JITs gave up, then the kernel docs for how the flags are used today.*

**Papers**
- [Spectre Attacks: Exploiting Speculative Execution](https://spectreattack.com/spectre.pdf): Kocher et al., 2018 (IEEE S&P 2019).
- [Spectre is here to stay: An analysis of side-channels and speculative execution](https://arxiv.org/abs/1902.05178): Mcilroy, Sevcik, Tebbi, Titzer, Verwaest, February 2019.
- [Swivel: Hardening WebAssembly against Spectre](https://www.usenix.org/conference/usenixsecurity21/presentation/narayan): Narayan et al., USENIX Security 2021 ([arXiv](https://arxiv.org/abs/2102.12730)).
- [Ultimate SLH: Taking Speculative Load Hardening to the Next Level](https://www.usenix.org/conference/usenixsecurity23/presentation/zhangzhiyuan-slh): Zhang, Barthe, Chuengsatiansup, Schwabe, Yarom, USENIX Security 2023.
- [Typing High-Speed Cryptography against Spectre v1](https://eprint.iacr.org/2022/1270): Shivakumar et al., IEEE S&P 2023.
- [FSLH: Flexible Mechanized Speculative Load Hardening](https://arxiv.org/pdf/2502.03203v3): Blanco, Ducruet, Harwig, Hriţcu, 2025.

**Compiler design documents and docs**
- [Speculative Load Hardening design document](https://rocm.docs.amd.com/projects/llvm-project/en/docs-7.2.2/LLVM/llvm/html/SpeculativeLoadHardening.html) (mirror of LLVM's `SpeculativeLoadHardening.md`) and the [RFC](https://lists.llvm.org/pipermail/llvm-dev/2018-March/122085.html): Carruth, 2018.
- [Retpoline: a software construct for preventing branch-target-injection](https://support.google.com/faqs/answer/7625886): Google, 2018.
- [/Qspectre](https://learn.microsoft.com/en-us/cpp/build/reference/qspectre) and [More Spectre mitigations in MSVC](https://devblogs.microsoft.com/cppblog/more-spectre-mitigations-in-msvc/): Microsoft.
- [Spectre V1 defense in GCC](https://lwn.net/SubscriberLink/759423/a5b2551b2383f529/): Corbet, LWN, July 2018.
- [Speculation](https://docs.kernel.org/staging/speculation.html) and [Indirect Target Selection](https://docs.kernel.org/admin-guide/hw-vuln/indirect-target-selection.html): Linux kernel documentation.
- [Go Wiki: Spectre](https://golang.google.cn/wiki/Spectre).
- [Wasmtime bounds_checks.rs](https://docs.wasmtime.dev/api/src/wasmtime_cranelift/bounds_checks.rs.html): the `select_spectre_guard` lowering.

**Critiques and engine write-ups**
- [Spectre Mitigations in Microsoft's C/C++ Compiler](https://paulkocher.com/doc/MicrosoftCompilerSpectreMitigation.html): Kocher, February 2018.
- [What Spectre and Meltdown Mean For WebKit](https://webkit.org/?p=8048): Pizlo, January 2018.
- [A year with Spectre: a V8 perspective](https://v8.dev/blog/spectre): Titzer and Sevcik, April 2019; [Untrusted code mitigations](https://v8.dev/docs/untrusted-code-mitigations).
- [SharedArrayBuffer updates in Android Chrome 88 and Desktop Chrome 92](https://developer.chrome.com/blog/enabling-shared-array-buffer).
- [Clang Hardening Cheat Sheet, Ten Years Later](https://blog.quarkslab.com/clang-hardening-cheat-sheet-ten-years-later.html): Quarkslab, January 2026.

## ***Related Notes***
---
*The hardware side of the attacks, the passes these mitigations interact with, and the sandboxes that rely on them.*

- [[Transient Execution Attacks and Mitigations]] — The attacks themselves and the OS-level defences (KPTI, IBRS, buffer clearing).
- [[Bounds Check Elimination]] — The optimization Spectre v1 undercuts: a check that exists can still be speculated past.
- [[Branch Lowering and If-Conversion]] — `cmov` and `csel`, the branch-free selects every masking scheme relies on, and jump tables under retpolines.
- [[Software Fault Isolation]] — Wasmtime's three bounds-check code shapes, including the Spectre-guarded one.
- [[WebAssembly]] — Linear memory, guard pages and masking.
- [[JIT Compilation]] — Why same-process untrusted code ended up behind process isolation.
- [[Constant-Time Code Generation]] — Keeping secret-dependent code branch-free through the optimizer: barriers, pass flags, `ct.select`, DIT and Zkt; speculative constant-time extends it.
- [[Control-Flow Integrity and Shadow Stacks]] — Planned: CET and kCFI, which also rewrite indirect branches and conflict with retpolines.
- [[Calling Conventions and ABIs]] — SLH smuggles its predicate through the stack pointer to avoid an ABI change.
- [[Inline Caches and Code Patching]] — Indirect dispatch that retpolines make expensive; the kernel's boot-time patching of thunk sites.
- [[Microarchitectural Performance Models]] — Predictors, fences and the cost of a forced misprediction.
- [[Hardened Allocators and Type Isolation]] — Another layer of the same defence-in-depth stack.
- [[Stack Protector and Canaries]] — The oldest compiler-inserted security check in the back end.
- [[Kernel Security Hardening]] — Where most compiler Spectre flags are actually used.
- [[Address Space Isolation]] — The isolation answer, in the kernel.
- [[Undefined Behavior and Compiler Semantics]] — Why a mask that is a no-op on correct paths is fair game for the optimizer.
- [[LLVM]] — Home of the SLH pass and the retpoline lowering.
- [[Pointer Authentication]] — PACMAN, a speculative oracle for pointer signatures, and the fences it would take to close it.
- [[Verified Assembly and Machine-Code Proofs]] — Machine-code proofs whose models leave speculation out.
- [[Secure Compilation and Property Preservation]] — What a compiler can promise against hostile code, with and without a clock, and why the order of hardening passes matters.
