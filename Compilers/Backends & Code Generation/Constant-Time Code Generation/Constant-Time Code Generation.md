---
tags:
  - compilers
  - security
  - cryptography
  - constant-time
  - side-channels
  - code-generation
  - llvm
  - gcc
  - jasmin
  - verification
  - risc-v
  - arm
status: complete
sources:
  - https://www.imperialviolet.org/2010/04/01/ctgrind.html
  - https://www.usenix.org/conference/usenixsecurity16/technical-sessions/presentation/almeida
  - https://eprint.iacr.org/2016/1123
  - https://pldi19.sigplan.org/event/pldi-2019-papers-fact-a-dsl-for-timing-sensitive-computation
  - https://arxiv.org/abs/1808.01348
  - https://eprint.iacr.org/2019/926
  - https://binsec.github.io/nutshells/sp-20.html
  - https://arxiv.org/pdf/1912.08788
  - https://eprint.iacr.org/2021/650
  - https://github.com/jasmin-lang/jasmin/wiki/Constant-time-verification
  - https://lists.infradead.org/pipermail/linux-arm-kernel/2022-November/787697.html
  - https://kyberslash.cr.yp.to/faq.html
  - https://tches.iacr.org/index.php/TCHES/article/view/12046
  - https://github.com/antoonpurnal/clangover
  - https://groups.google.com/a/list.nist.gov/g/pqc-forum/c/hqbtIGFKIpU
  - https://gofetch.fail/
  - https://www.usenix.org/conference/usenixsecurity24/presentation/chen-boru
  - https://arxiv.org/html/2410.13489v2
  - https://arxiv.org/html/2507.06112v1
  - https://www.cryptojedi.org/papers/letsdoit-20250428.pdf
  - https://cr.yp.to/papers/cryptoint-20250424.pdf
  - https://discourse.llvm.org/t/rfc-constant-time-execution-guarantees-in-llvm/86700
  - https://discourse.llvm.org/t/rfc-constant-time-coding-support/87781
  - https://github.com/llvm/llvm-project/pull/166702
  - https://github.com/llvm/llvm-project/pull/166703
  - https://blog.trailofbits.com/2025/12/02/introducing-constant-time-support-for-llvm-to-protect-cryptographic-code/
  - https://reviews.llvm.org/D155690
  - https://riscv-software-src.github.io/riscv-unified-db/manual/html/isa/20240411/exts/Zkt.html
  - https://go.googlesource.com/go/+/HEAD/src/crypto/subtle/dit.go
  - https://doc.rust-lang.org/std/hint/fn.select_unpredictable.html
  - https://mbed-tls.readthedocs.io/en/latest/kb/testing/testing-constant-flow/
  - https://groups.google.com/a/list.nist.gov/g/pqc-forum/c/4zmi10if7_k
  - https://lkml.iu.edu/hypermail/linux/kernel/2603.2/06523.html
  - https://cedarcrypt.org/res/slides/Anjan.pdf
  - https://arxiv.org/pdf/2610.20754
  - https://eprint.iacr.org/2026/2653
  - https://github.com/awslabs/s2n-bignum/blob/main/SOUNDNESS.md
  - https://eprint.iacr.org/2026/2510
created: 2026-11-29
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Leaks - The Constant-Time Leakage Model|What Leaks - The Constant-Time Leakage Model]]
    - [[#The Programmer's Toolkit - Masks Instead of Branches|The Programmer's Toolkit - Masks Instead of Branches]]
    - [[#Why the Compiler Is the Weak Link|Why the Compiler Is the Weak Link]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#How Optimizers Break Constant-Time Code|How Optimizers Break Constant-Time Code]]
    - [[#Worked Example - A Mask Becomes a Branch|Worked Example - A Mask Becomes a Branch]]
    - [[#Defence 1 - Optimization Barriers|Defence 1 - Optimization Barriers]]
    - [[#Defence 2 - Turning Off the Guilty Passes|Defence 2 - Turning Off the Guilty Passes]]
    - [[#Defence 3 - Constant-Time Intrinsics in LLVM|Defence 3 - Constant-Time Intrinsics in LLVM]]
    - [[#Defence 4 - Languages and Compilers That Preserve Constant Time|Defence 4 - Languages and Compilers That Preserve Constant Time]]
    - [[#The Hardware Half - DIT, DOIT and Zkt|The Hardware Half - DIT, DOIT and Zkt]]
    - [[#Checking the Binary|Checking the Binary]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Cryptographic code hides secrets from timing attacks by never branching on them, never indexing memory with them, and never feeding them to instructions whose speed depends on their value. C has no way to say "this must stay branch-free", so optimizers that see a mask as a disguised `if` can and do put the branch back. The fixes come in layers: barriers that hide values from the optimizer, flags that turn off the guilty passes, a proposed `llvm.ct.select` intrinsic, languages and verified compilers that preserve the property by construction, CPU modes that promise data-independent timing, and tools that check the final binary.*

- **The rule.** "Constant time" in cryptography doesn't mean O(1). It means the program's branches, memory addresses and variable-latency operations depend only on public data, so an attacker who measures time, cache state or branch-predictor state learns nothing about the key.
- **The gap.** Source-level constant-time code is a promise about the *source*. Compilers only promise the same output, not the same timing, so an optimization that is correct and faster can reintroduce a secret-dependent branch. A 2025 study of 5,716 compiled binaries found secret-dependent control flow in 7.5% of them, including formally verified HACL* code ([Schneider et al., ASIA CCS 2025](https://arxiv.org/html/2410.13489v2)).
- **The fixes today.** Inline-asm value barriers and `volatile` tricks (BoringSSL, Bernstein's [cryptoint](https://cr.yp.to/papers/cryptoint-20250424.pdf)); compiler flags that disable a handful of passes at about 1% cost ([Geimer and Maurice, 2025](https://arxiv.org/html/2507.06112v1)); DSLs like [[#Defence 4 - Languages and Compilers That Preserve Constant Time|Jasmin and FaCT]]; and a CompCert variant proven to preserve constant time ([Barthe et al., POPL 2020](https://eprint.iacr.org/2019/926)).
- **Where it's going.** Trail of Bits' `__builtin_ct_select` / `llvm.ct.select` gives C a branch-free select the optimizer must respect, but it was not in LLVM main as of late November 2026. Meanwhile the hardware side is fragmenting: Arm DIT and RISC-V Zkt exist, while Intel's DOITM is, in a kernel maintainer's words, "dead" for Linux.

## ***The Problem***
---
*Timing attacks recover keys from tiny, repeatable time differences, and the compiler is free to create those differences. Understanding why is the difference between trusting a crypto library and knowing what it actually guarantees.*

A classic example: a secret-dependent branch in RSA or ECC square-and-multiply lets an attacker who can time many operations read the key bit by bit. Modern attacks need far less: a single-cycle difference repeated enough times can be enough, and the attacker can be a co-located process watching the cache or branch predictor rather than a stopwatch on the network.

Cryptographers respond by writing code that has the same instruction trace for every secret. The trouble is that they write it in C, and C's semantics say nothing about time. Two concrete failures show the shape of the problem:

- **Clangover (2024).** The ML-KEM (Kyber) reference implementation's `poly_frommsg` is constant time at the source level, but "Clang has been observed to produce insecure assembly" containing a secret-dependent branch on x86 with Clang 15 to 18 at `-Os`, `-O1`, and `-O2`/`-O3` with `-fno-vectorize`. Purnal's proof of concept recovers an ML-KEM-512 secret key in 5 to 10 minutes of end-to-end decapsulation timing on a Core i7-13700H ([clangover](https://github.com/antoonpurnal/clangover); [pqc-forum disclosure](https://groups.google.com/a/list.nist.gov/g/pqc-forum/c/hqbtIGFKIpU); CVE-2024-37880).
- **KyberSlash (2024).** The source line `t = (((t << 1) + KYBER_Q/2)/KYBER_Q) & 1;` divides a secret by a public constant. Whether that is safe depends on code generation: on Intel and AMD, `gcc -O3` turns the division into a multiply, while `gcc -Os` emits a hardware divide; RISC-V gets a divide at both levels; and on a Raspberry Pi 2, `gcc -Os` calls the `__divsi3` library routine, which branches on its inputs. AMD Zen 2 and SiFive U74 dividers then vary by one to 62 cycles depending on the value ([KyberSlash FAQ](https://kyberslash.cr.yp.to/faq.html); [TCHES 2025](https://tches.iacr.org/index.php/TCHES/article/view/12046)).

The second case shows the compiler choosing between a safe and an unsafe lowering based on an *optimization level*. The first shows it inventing a branch the programmer never wrote. Neither is a compiler bug in the usual sense: both programs compute the right answer.

## ***Foundations***
---
*Constant-time is a noninterference property over a leakage model: what the hardware is assumed to reveal. Everything in this note is either a way to write code that satisfies that model, or a way to stop the compiler and the CPU from breaking the model's assumptions.*

### What Leaks - The Constant-Time Leakage Model

The standard "cryptographic constant-time" model, used by [ct-verif](https://www.usenix.org/conference/usenixsecurity16/technical-sessions/presentation/almeida), the CompCert work and Jasmin, says an execution leaks three things:

| Leaks | Why | Example |
|---|---|---|
| **Branch conditions** | Different paths take different time and leave different predictor and instruction-cache state | `if (key_bit) multiply();` |
| **Memory addresses** | Cache lines touched are observable by a co-located attacker | `sbox[secret_byte]` (table-based AES) |
| **Operands of variable-time instructions** | Some instructions' latency depends on their values | Division, and on some cores multiplication |

Write a program's leakage on input $s$ as $\mathrm{leak}(P, s)$, the trace of branch outcomes, addresses and variable-time operands. Split each input into public and secret parts, $s = (p, k)$. Then:

$$
P \text{ is constant-time} \iff \forall p, k_1, k_2.\; \mathrm{leak}(P, (p, k_1)) = \mathrm{leak}(P, (p, k_2))
$$

*In plain English: run the program twice with the same public inputs and different secrets; if the attacker-visible trace is identical, the program is constant-time.* It is a two-run ("relational") property (see [[Relational Verification and Hyperproperties]]), which is why tools that check it run the program twice symbolically or compare two traces.

A compiler **preserves** constant time if

$$
P \text{ is constant-time at source level} \implies \mathrm{compile}(P) \text{ is constant-time at target level}
$$

*In plain English: compiling must never introduce a leak the source didn't have.* Ordinary compiler correctness ([[Verified Compilers]], [[Translation Validation]]) says nothing about this, because it only relates *outputs*, not traces.

### The Programmer's Toolkit - Masks Instead of Branches

Constant-time C replaces control flow with arithmetic. The core trick is a mask: a word that is all zeros or all ones.

```c
// Illustrative, untested. bit must be 0 or 1.
static inline uint32_t ct_select_u32(uint32_t bit, uint32_t a, uint32_t b) {
    uint32_t mask = -bit;              // 0x00000000 or 0xFFFFFFFF
    return (a & mask) | (b & ~mask);   // a if bit == 1, b if bit == 0
}
```

The same pattern builds everything else: equality tests that produce a mask, conditional swaps for Montgomery ladders, the final subtraction in [[Multiword Arithmetic and Montgomery Multiplication#The Last Subtraction Leaks|Montgomery multiplication]], and table lookups that read *every* entry and keep one with a mask (the "scan the whole table" lookup Trail of Bits uses as its running example, after [Sprenkels](https://blog.trailofbits.com/2025/12/02/introducing-constant-time-support-for-llvm-to-protect-cryptographic-code/)). Division by a secret is replaced with Barrett-style multiply-and-shift, and early-exit comparisons (`memcmp`) are replaced with an OR-accumulate over the whole buffer.

### Why the Compiler Is the Weak Link

The masked code above *means* a select. A good optimizer is supposed to notice that and simplify it: LLVM's InstCombine canonicalizes "bitmask arithmetic into a `select`" ([Schneider et al.](https://arxiv.org/html/2410.13489v2); [Geimer and Maurice](https://arxiv.org/html/2507.06112v1)). Once the code is a `select`, later passes are free to lower it as `cmov`, as a masked sequence, or as a branch, choosing whichever the cost model says is fastest ([[Branch Lowering and If-Conversion]]). Nothing in the IR records that the condition is secret, so there is nothing for the cost model to respect.

This is the same structural problem [[Spectre Mitigations in Compilers]] faces: a defensive idiom is, to an optimizer reasoning only about input/output behavior, just a slow way to write something simpler. [[Undefined Behavior and Compiler Semantics]] makes it worse, because the optimizer can assume facts (like `bit` being 0 or 1) that let it collapse the mask.

## ***How We Got Here***
---
*The field moved from "write careful C and hope" to tools that check binaries, then to languages and compilers that preserve the property by proof, and finally, after a run of compiler-introduced leaks in 2024 and 2025, toward first-class support in mainstream compilers.*

```mermaid
timeline
    title Constant-time code generation
    2010 : ctgrind - Valgrind treats secrets as uninitialized memory
    2016 : ct-verif - verifying constant time on LLVM IR (USENIX Security)
         : dudect - statistical timing tests
    2019 : FaCT DSL (PLDI) and CT-Wasm (POPL)
    2020 : Constant-time preserving CompCert (POPL)
         : Binsec/Rel checks binaries (S&P)
    2021 : Jasmin structured leakage (CCS)
    2022 : Linux arm64 runs the kernel with DIT set
    2024 : KyberSlash and clangover - compiler-chosen leaks in ML-KEM
         : GoFetch - prefetchers break constant-time on Apple M1
    2025 : Breaking Bad and Fun with flags measure compiler-introduced leaks
         : LLVM RFCs, then llvm.ct.select and __builtin_ct_select patches
    2026 : DOITM declared dead for Linux
         : CTGREP finds 7 guilty LLVM passes, 48 library fixes
```

| Year | Event | Why it mattered |
|---|---|---|
| 2010 | Langley's **ctgrind**: mark secrets as uninitialized so Valgrind's Memcheck flags any branch or index that depends on them; it found a non-constant-time access in OpenSSL's `BN_mod_exp_mont_consttime` ([ImperialViolet](https://www.imperialviolet.org/2010/04/01/ctgrind.html)) | Checking the *binary* the compiler produced, cheaply |
| 2016 | **ct-verif** (Almeida, Barbosa, Barthe, Dupressoir, Emmi) verifies constant time on optimized LLVM IR ([USENIX Security 2016](https://www.usenix.org/conference/usenixsecurity16/technical-sessions/presentation/almeida)); **dudect** tests timing statistically ([ePrint 2016/1123](https://eprint.iacr.org/2016/1123)) | Formal and black-box checking, both after optimization |
| 2019 | **FaCT** (Cauligi et al.): a crypto DSL whose "secrecy type system" transforms high-level code into constant-time LLVM bitcode ([PLDI 2019](https://pldi19.sigplan.org/event/pldi-2019-papers-fact-a-dsl-for-timing-sensitive-computation)); **CT-Wasm** adds secret types to WebAssembly ([POPL 2019](https://arxiv.org/abs/1808.01348)) | The language, not the programmer, carries the secrecy information |
| 2020 | Barthe et al. modify CompCert and "prove that the modified CompCert compiler preserves constant-time" ([POPL 2020](https://eprint.iacr.org/2019/926)); **Binsec/Rel** checks binaries by relational symbolic execution and shows gcc `-O0` and clang `-O3 -m32 -march=i386` introducing violations that "cannot be detected by LLVM verification tools" ([S&P 2020](https://binsec.github.io/nutshells/sp-20.html)) | Preservation by proof, and evidence that IR-level checks miss backend leaks |
| 2021 | **Jasmin** compiler's structured-leakage proofs ([CCS 2021](https://eprint.iacr.org/2021/650)) | A production crypto language with a constant-time-preserving compiler |
| 2022 | Ard Biesheuvel's patch makes Linux run kernel code with Arm **DIT** set, since "we have no idea whether or not running privileged code with DIT disabled" leaks ([linux-arm-kernel](https://lists.infradead.org/pipermail/linux-arm-kernel/2022-November/787697.html)) | Hardware timing guarantees, used by default |
| 2024 | **KyberSlash**, **clangover** and **GoFetch** ([USENIX Security 2024](https://www.usenix.org/conference/usenixsecurity24/presentation/chen-boru)) | Leaks from the compiler's division and branch choices, and from a prefetcher that dereferences data that "looks like" a pointer |
| 2025 | **Breaking Bad** ([ASIA CCS 2025](https://arxiv.org/html/2410.13489v2)) and **Fun with flags** ([arXiv 2507.06112](https://arxiv.org/html/2507.06112v1)) quantify compiler-introduced leaks; LLVM RFCs ([June](https://discourse.llvm.org/t/rfc-constant-time-execution-guarantees-in-llvm/86700), [August](https://discourse.llvm.org/t/rfc-constant-time-coding-support/87781)); Trail of Bits' patch stack ([blog, Dec 2025](https://blog.trailofbits.com/2025/12/02/introducing-constant-time-support-for-llvm-to-protect-cryptographic-code/)) | The problem is measured at scale and mainstream compilers start to respond |
| 2026 | RustCrypto ML-DSA variable-time division, CVE-2026-22705 ([pqc-forum, Jan](https://groups.google.com/a/list.nist.gov/g/pqc-forum/c/4zmi10if7_k)); DOITM "dead" for Linux ([LKML, Mar](https://lkml.iu.edu/hypermail/linux/kernel/2603.2/06523.html)); **CTGREP** ([ePrint 2026/2653, Oct](https://eprint.iacr.org/2026/2653)) | Source-level slips continue, the x86 hardware story stalls, and analysis moves to whole compilation chains |

## ***How It Works***
---
*First, which passes break constant-time code and what that looks like in IR and assembly. Then the four software defences, from cheapest and weakest to strongest, the hardware modes they depend on, and the tools that check the result.*

### How Optimizers Break Constant-Time Code

The studies agree that a small set of transformations does most of the damage. Geimer and Maurice's "key insight is that a small set of passes are at the root of most leaks" ([Fun with flags](https://arxiv.org/html/2507.06112v1)):

| Transformation | Compiler | What it does to constant-time code |
|---|---|---|
| **InstCombine mask-to-select** | LLVM | Recognizes `(a & m) \| (b & ~m)` as `select`, handing the choice of lowering to later passes |
| **x86 cmov converter / CodeGenPrepare select-to-branch** | LLVM | Turns a `select` into a branch when the cost model prefers it ([[Branch Lowering and If-Conversion]]) |
| **Loop unswitching** | LLVM, GCC | Hoists a loop-invariant condition out of the loop and duplicates the loop, turning a masked condition into a real branch ([[Loop Optimizations]]) |
| **Jump threading, path splitting** | GCC | Duplicates paths so a known condition can skip work, creating secret-dependent paths |
| **Loop vectorization** | LLVM | Needed disabling for LLVM's RSA-BearSSL benchmark ([[Vectorization]]) |
| **Splitting compound conditions** | LLVM | In BoringSSL's P-256 point addition, one branch became several, leaking which sub-condition held ([Breaking Bad](https://arxiv.org/html/2410.13489v2)) |
| **Arithmetic shortcuts** | LLVM, GCC | Botan's GHASH key schedule on RISC-V (LLVM 15, `-O2`) skipped an XOR when a carry was zero; GCC skipped carry addition for Botan's 128-bit type on MIPS and i386 even at `-O0` |
| **Division lowering** | GCC, LLVM | [[Division by Constants and Strength Reduction\|Multiply-by-reciprocal]] at `-O3`. GCC may use a hardware or library divide at `-Os` ([KyberSlash](https://kyberslash.cr.yp.to/faq.html)). Clang 18 on x86-64 still multiplies at `-Os` but divides at `-Oz` (own test, Dec 26) |

Breaking Bad profiled 8 libraries across GCC 5 to 13, LLVM 5 to 18, 7 optimization levels and 6 architectures. Five libraries had compiler-induced leaks (HACL*, Botan, BearSSL, BoringSSL, libsodium); 429 of 5,716 binaries (7.5%) had secret-dependent control flow and 368 (6.4%) secret-dependent memory access. LLVM 12 and later showed a spike, and "less commonly used processor architectures" (MIPS, RISC-V, i386) were hit hardest, while "mainstream processor architectures, such as x86-64 and aarch64" were less affected ([Schneider et al.](https://arxiv.org/html/2410.13489v2)). Not every leak is a branch: in BearSSL's modular exponentiation, LLVM turned a mask into a `cmov` that fed an *address* computation, leaking through memory access instead.

### Worked Example - A Mask Becomes a Branch

The sketch below shows the chain of steps the studies describe. It is illustrative: the exact output depends on the compiler version, target and cost model, and none of it was compiled for this note.

Source, written to be branch-free:

```c
uint32_t pick(uint32_t bit, uint32_t a, uint32_t b) {
    uint32_t mask = -bit;
    return (a & mask) | (b & ~mask);
}
```

IR before InstCombine, still masked:

```llvm
%mask = sub i32 0, %bit
%t    = and i32 %a, %mask
%nm   = xor i32 %mask, -1
%f    = and i32 %b, %nm
%r    = or  i32 %t, %f
```

After InstCombine, once the optimizer knows `%bit` is 0 or 1 (from a `zext i1`, a range, or the caller after [[Linking and LTO|inlining]]), the pattern is a select:

```llvm
%c = icmp ne i32 %bit, 0
%r = select i1 %c, i32 %a, i32 %b
```

In the backend, a `select` can become `cmov` (fine) or a branch (a leak), whichever the cost model prefers. On i386 without `cmov`, or on targets without a conditional-move instruction, the branch is the default lowering:

```asm
; Illustrative i386 output: a secret-dependent branch
    test  ecx, ecx
    jne   .Ltrue
    mov   eax, edx      ; b
    ret
.Ltrue:
    mov   eax, esi      ; a
    ret
```

This is exactly the shape Breaking Bad reports for HACL* on RISC-V and i386, where InstCombine's select "produced a branch" ([Schneider et al.](https://arxiv.org/html/2410.13489v2)).

**A real case (own test, Dec 26, 2026).** The masked final subtraction of a 256-bit [[Multiword Arithmetic and Montgomery Multiplication#The Last Subtraction Leaks|Montgomery multiplication]], written in Rust without any `if`, still becomes two conditional jumps with rustc 1.100.1 (LLVM 23.1.5) at `-O` for plain x86-64. LLVM merges the four masked words into one choice between two arrays, then jumps over the copy. The mask came straight from the borrow of the subtraction, so the optimizer knew that it was all zeros or all ones. The same algorithm in C with GCC 13 and Clang 18 kept its masks.

### Defence 1 - Optimization Barriers

The oldest fix hides the mask from the optimizer so it cannot prove anything about it. An empty inline-assembly statement that claims to modify a register does this:

```c
// Illustrative: the "value barrier" idiom
static inline uint32_t value_barrier_u32(uint32_t x) {
    __asm__("" : "+r"(x));   // compiler must assume x may have changed
    return x;
}

uint32_t pick(uint32_t bit, uint32_t a, uint32_t b) {
    uint32_t mask = value_barrier_u32(-bit);
    return (a & mask) | (b & ~mask);
}
```

Because the optimizer can no longer see that `mask` is `-bit`, it cannot rewrite the expression as a select. Bernstein's **cryptoint** library (2025) goes further: it criticizes "the 2019 BoringSSL value barrier" as too narrow and instead perturbs every two-result operation with a global `volatile` zero ("optblocker") and provides real assembly for 64-bit Intel/AMD, 64-bit and 32-bit ARM, and 32-bit SPARC, checked by symbolic-execution equivalence testing on six targets ([cryptoint](https://cr.yp.to/papers/cryptoint-20250424.pdf)). Rust's `subtle` crate plays the same role in that ecosystem.

Barriers work today with any compiler, but they are folklore rather than a contract: a future pass that looks through empty asm, or a target that lowers the surrounding code differently, breaks them silently. A July 2026 practitioner talk calls a `ct_barrier` "must have" and still warns that code that is "Fine today" may not be "tomorrow" ([Cedarcrypt 2026](https://cedarcrypt.org/res/slides/Anjan.pdf)).

Note that performance hints are not barriers. Rust's `core::hint::select_unpredictable` (stable since 1.88) asks for a `cmov`/`csel`, but its documentation says the lowering "is not guaranteed (on any platform) and should not be relied upon when trying to write cryptographic constant-time code" ([Rust docs](https://doc.rust-lang.org/std/hint/fn.select_unpredictable.html)).

### Defence 2 - Turning Off the Guilty Passes

If a few passes cause most leaks, compile crypto code without them. Geimer and Maurice's flag sets ([Fun with flags](https://arxiv.org/html/2507.06112v1)):

| Compiler | Flags |
|---|---|
| LLVM | `-mllvm --x86-cmov-converter=false -mllvm --disable-cgp-select2branch=true -mllvm --unswitch-threshold=1`, plus `-fno-vectorize` where needed |
| GCC | `-fno-unswitch-loops -fno-thread-jumps -fno-split-paths` |

Disabling them "removed all compiler-introduced violations" in their constant-time benchmarks for both compilers, at a cost relative to `-O3` of about 0.4% to 1.1% (GCC 13) and 0.8% to 3.3% (LLVM 18) on BearSSL and MbedTLS, within the noise. The weakness is that `-mllvm` options are internal and unversioned, and the list is only as complete as the benchmarks; the 2026 CTGREP study found seven problematic LLVM passes and reports improving on this flag mitigation ([ePrint 2026/2653](https://eprint.iacr.org/2026/2653)).

### Defence 3 - Constant-Time Intrinsics in LLVM

Two 2025 RFCs asked LLVM for real support, and the community's answer shaped the design:

- **June 2025, a function attribute.** `timing_attack_hardening` plus `-mtiming-attack-hardening` would stop the optimizer introducing non-constant-time operations and make instruction selection fail if it couldn't emit constant-time instructions. Reviewers pushed back: nikic said a function-level attribute is too coarse because "all optimizations are going to be wrong by default"; efriedma worried that "we'd inevitably screw this up, so nobody would trust it"; others noted attributes are "extremely fragile" across inlining and that Arm DIT mode switches argue for caller-controlled granularity ([RFC 86700](https://discourse.llvm.org/t/rfc-constant-time-execution-guarantees-in-llvm/86700)).
- **August 2025, intrinsics.** Trail of Bits, with ETH Zürich's System Security Group, proposed "a new intrinsic and a corresponding Clang builtin" instead ([RFC 87781](https://discourse.llvm.org/t/rfc-constant-time-coding-support/87781)).

The design, as posted in the patch stack ([#166702](https://github.com/llvm/llvm-project/pull/166702), [#166703](https://github.com/llvm/llvm-project/pull/166703), with per-target PRs for x86, AArch64, ARM, RISC-V, MIPS and WebAssembly):

```c
// Clang builtin (proposed)
uint32_t r = __builtin_ct_select(cond, a, b);
```

```llvm
; IR intrinsic (proposed); the optimizer treats it as a barrier
%r = call i32 @llvm.ct.select.i32(i1 %cond, i32 %a, i32 %b)
```

| Target | Lowering ([Trail of Bits](https://blog.trailofbits.com/2025/12/02/introducing-constant-time-support-for-llvm-to-protect-cryptographic-code/)) |
|---|---|
| x86-64 | `cmov` |
| AArch64 | `CSEL` |
| i386, ARMv7 | Masked bitwise arithmetic (no suitable conditional move) |
| Others | Generic SelectionDAG fallback: `mask = -(cond)`, `result = (T & mask) \| (F & ~mask)` |

Review raised real backend questions: the first version used `ARITH_FENCE` to stop DAG combines from re-forming a select, and arsenm asked for a dedicated barrier node; Arm's reviewer suggested the cheaper `F ^ ((T ^ F) & mask)` and noted that targets without a constant-time conditional move still need bit-twiddling; topperc asked whether RISC-V needs Zkt at all, since it adds no instructions ([#166702 review](https://github.com/llvm/llvm-project/pull/166702)). The authors report "minimal performance overhead" and "100% preservation of constant-time properties across all tested optimization levels" on the Breaking Bad suite, as preliminary results, and integration with HACL*, Fiat-Crypto and BoringSSL; `__builtin_ct_expr` and a `__builtin_ct<op>` family are sketched for later ([Trail of Bits](https://blog.trailofbits.com/2025/12/02/introducing-constant-time-support-for-llvm-to-protect-cryptographic-code/)).

A select is the right first primitive because it is what masks *mean*; but it covers only one of the three leakage channels. It says nothing about secret-indexed memory or variable-time instructions like division, which still rely on the programmer, on Defence 4, or on the hardware.

### Defence 4 - Languages and Compilers That Preserve Constant Time

The principled fix is to make secrecy part of the language and prove the compiler respects it.

- **Jasmin** is an assembly-like language for high-assurance crypto whose compiler is proven to preserve constant time via "structured leakage" ([CCS 2021](https://eprint.iacr.org/2021/650)). The compiler can also emit an EasyCrypt model instrumented with a `leakages` variable, so constant time is stated and proved as "equal public inputs imply equal leakage" ([Jasmin wiki](https://github.com/jasmin-lang/jasmin/wiki/Constant-time-verification)). The speculative variant of this property is covered in [[Spectre Mitigations in Compilers]].
- **FaCT** lets programmers write ordinary `if` statements on secrets; its secrecy type system rewrites them into constant-time LLVM bitcode, and the authors implemented routines from OpenSSL, libsodium and curve25519-donna ([PLDI 2019](https://pldi19.sigplan.org/event/pldi-2019-papers-fact-a-dsl-for-timing-sensitive-computation)).
- **CT-Wasm** adds secret types to [[WebAssembly]] so the engine's own compiler cannot leak them ([POPL 2019](https://arxiv.org/abs/1808.01348)).
- **Constant-time CompCert** shows a mainstream-style optimizing C compiler can be modified "to eliminate sources of potential leakage" and proven to preserve the property, reusing CompCert's correctness proof ([POPL 2020](https://eprint.iacr.org/2019/926); [[Verified Compilers]]).

**Masking** needs more than constant time: here even the register reuse that a compiler chooses can recombine two shares of a secret. An [October 2026 paper](https://eprint.iacr.org/2026/2510) proves preservation for a model of Jasmin's core passes. See [[Secure Compilation and Property Preservation#What the Attacker Can Measure|Secure Compilation]].

The catch is that verification stops at the ISA. These proofs assume the leakage model above, so they are only as good as the hardware's timing promises.

### The Hardware Half - DIT, DOIT and Zkt

A constant-time program is constant-time only if the instructions it uses really have data-independent latency. Three ISAs now say so explicitly ([Reineke, 2026](https://arxiv.org/pdf/2610.20754)):

| Mechanism | How it's enabled | What it covers | Status, late 2026 |
|---|---|---|---|
| **Arm FEAT_DIT** | `PSTATE.DIT` bit, settable from user space | A listed set of instructions; the list has changed over time (RET was removed in 2021-12) | Linux sets DIT for kernel code ([2022 patch](https://lists.infradead.org/pipermail/linux-arm-kernel/2022-November/787697.html)); Go's `crypto/subtle.WithDataIndependentTiming` sets it around a function, its goroutines and cgo calls, and is a no-op on other architectures ([dit.go](https://go.googlesource.com/go/+/HEAD/src/crypto/subtle/dit.go)). On Apple M3, setting DIT also disables the data memory-dependent prefetcher behind GoFetch; on M1 and M2 it does not ([gofetch.fail](https://gofetch.fail/)) |
| **Intel DOIT / DOITM** | A mode bit in an MSR, so the OS must set it | Most instructions; rotations, `BSWAP` and double-precision shifts are not on the list ([Let's DOIT](https://www.cryptojedi.org/papers/letsdoit-20250428.pdf)) | Linux never enabled it. In March 2026 Dave Hansen wrote that "DOITM itself is dead" and there is "almost no chance of Linux ever doing anything with the existing, public DOITM architecture" ([LKML](https://lkml.iu.edu/hypermail/linux/kernel/2603.2/06523.html)) |
| **RISC-V Zkt** | Always on in cores that implement it | Basic integer arithmetic, logic, shifts, `slt*`, multiplication, Zbkb/Zbkc/Zbkx and all scalar crypto instructions; **excludes** division and remainder, loads and stores, and branches ([Zkt](https://riscv-software-src.github.io/riscv-unified-db/manual/html/isa/20240411/exts/Zkt.html)) | A 2023 LLVM patch marks Zkt instructions with a constant-time flag in the RISC-V backend so tools can check generated code ([D155690](https://reviews.llvm.org/D155690)) |

These lists turn instruction selection into part of the security story: a compiler targeting "DOIT-safe" code must avoid rotates on secrets, and one targeting Zkt must never emit a hardware divide on a secret. Let's DOIT found that 25 of 44 Libjade implementations needed changes to comply with DOIT, and that avoiding rotations cost more than 65% on reference ChaCha20 while vectorized AVX2 code was "barely affected" ([Arranz-Olmos et al., 2025](https://www.cryptojedi.org/papers/letsdoit-20250428.pdf)). The authors ask compiler developers for "options that check generated assembly against these instruction subsets", which no mainstream compiler offered as of late 2026.

None of these modes defeat speculation ([[Transient Execution Attacks and Mitigations]]) or frequency scaling, and Reineke notes that precisely capturing them as hardware-software leakage contracts "remains an open research question" ([2026](https://arxiv.org/pdf/2610.20754)).

### Checking the Binary

Because every layer above can fail, crypto projects check the compiled output:

| Tool | Approach | Strength | Limit |
|---|---|---|---|
| **ctgrind / Valgrind Memcheck** | Mark secrets undefined with `VALGRIND_MAKE_MEM_UNDEFINED`; Memcheck reports branches and indexes on them | "Works with any compiler" and with inline asm | 20x to 30x slowdown; dynamic, so only covers executed paths ([Mbed TLS](https://mbed-tls.readthedocs.io/en/latest/kb/testing/testing-constant-flow/)) |
| **MemorySanitizer** | Same idea with Clang's [[Sanitizers\|MSan]] shadow memory | 2x to 3x slowdown | Clang-only; blind to uninstrumented asm and libc ([Mbed TLS](https://mbed-tls.readthedocs.io/en/latest/kb/testing/testing-constant-flow/)) |
| **dudect** | Statistical test on measured timings | Black box, any platform | Can miss small or rare leaks ([ePrint 2016/1123](https://eprint.iacr.org/2016/1123)) |
| **ct-verif** | Verification on optimized LLVM IR | Sound for the IR | Misses backend-introduced leaks |
| **Binsec/Rel** | Relational symbolic execution on binaries | Reported a 700x speedup over standard approaches on 338 crypto binaries ([S&P 2020](https://binsec.github.io/nutshells/sp-20.html)) | Bounded; per binary |
| **saferewrite** | Flags `warning-div` and `warning-mul` on secret operands in machine code | Targets KyberSlash-style variable-time instructions ([KyberSlash FAQ](https://kyberslash.cr.yp.to/faq.html)) | Narrow focus |
| **CTGREP** | Differential analysis across the whole compilation chain | 7 libraries, 3 Clang versions, 6 platforms, thousands of configurations; led to 48 fixes ([ePrint 2026/2653](https://eprint.iacr.org/2026/2653)) | New (October 2026) |

Mbed TLS has wired both Valgrind and MSan constant-flow tests into its CI since 2.24.0 ([Mbed TLS](https://mbed-tls.readthedocs.io/en/latest/kb/testing/testing-constant-flow/)).

```mermaid
flowchart LR
    S[Constant-time C source] --> FE[Clang/GCC front end]
    FE --> IC[InstCombine: masks become select]
    IC --> MO[Loop unswitching, jump threading, vectorization]
    MO --> ISel[Instruction selection: select to cmov or branch]
    ISel --> HW[CPU: DIT / DOIT / Zkt timing]
    B1[Value barriers, ct.select] -.blocks.-> IC
    B2[Flags: disable passes] -.blocks.-> MO
    B3[Per-target ct.select lowering] -.controls.-> ISel
    C1[ct-verif] -.checks.-> MO
    C2[ctgrind, MSan, Binsec/Rel, CTGREP] -.checks.-> ISel
```

*Where each defence and checker sits in the pipeline. IR-level checks like ct-verif cannot see leaks that instruction selection introduces.*

## ***Where It Is Now***
---
*As of 29 November 2026: the problem is well measured, the tooling is mature, and mainstream compilers still lack a supported way to say "this must stay constant time". Most production crypto relies on barriers, careful flags and binary checks.*

- **LLVM.** The `llvm.ct.select` / `__builtin_ct_select` stack is the leading proposal. The Clang patch was still in premerge testing in May 2026, and its reviewers have asked for language-extension documentation and a release note ([#166703](https://github.com/llvm/llvm-project/pull/166703)), and `ct.select` was not in LLVM main's intrinsic list when checked on 29 November 2026 (see [[Branch Lowering and If-Conversion]]). Rust Crypto, BearSSL and PuTTY maintainers have expressed interest ([Trail of Bits](https://blog.trailofbits.com/2025/12/02/introducing-constant-time-support-for-llvm-to-protect-cryptographic-code/)).
- **GCC.** No comparable builtin or attribute was found in searches for this note; protection relies on flags such as `-fno-thread-jumps` and source-level barriers.
- **Measurement.** CTGREP (October 2026) extends Breaking Bad's binary profiling to the whole compilation chain, finds seven problematic LLVM passes, and led to 48 fixes in seven libraries ([ePrint 2026/2653](https://eprint.iacr.org/2026/2653)).
- **Source slips continue.** RustCrypto's ML-DSA had `r1.0 /= TwoGamma2::U32;` on secret data, CVE-2026-22705; as Kannwischer put it, "You can't really blame the compiler" for a division the developer wrote, and the fix is a lint against division and remainder ([pqc-forum, Jan 2026](https://groups.google.com/a/list.nist.gov/g/pqc-forum/c/4zmi10if7_k)).
- **Hardware.** Arm DIT is usable and used (Linux kernel, Go); RISC-V Zkt is always on where implemented; Intel's DOITM is stalled for Linux ([LKML, Mar 2026](https://lkml.iu.edu/hypermail/linux/kernel/2603.2/06523.html)). Practitioner advice in July 2026: use a barrier library such as `subtle`, enable DIT on arm64, enable Spectre mitigations because "A constant-time program alone won't save!", and run several tools because "None of them is a silverbullet!" ([Cedarcrypt 2026](https://cedarcrypt.org/res/slides/Anjan.pdf)).
- **Verified stacks.** Jasmin (Libjade), HACL* and [[Multiword Arithmetic and Montgomery Multiplication#Generators and Proofs|Fiat-Crypto]] remain the strongest guarantees, though Breaking Bad found that HACL*'s verified C still leaked after compilation by a mainstream compiler, which is exactly the gap a constant-time-preserving backend would close ([Schneider et al.](https://arxiv.org/html/2410.13489v2)). The other way to close it is to prove the final bytes: the s2n-bignum functions that AWS-LC uses now have constant-time proofs on Arm and x86 machine code ([s2n-bignum](https://github.com/awslabs/s2n-bignum/blob/main/SOUNDNESS.md); see [[Verified Assembly and Machine-Code Proofs]]).

## ***Trade-offs & Open Problems***
---
*Every defence trades generality for trust. The deep open problem is that compilers, ISAs and proofs each describe a different slice of what "constant time" means, and nothing yet connects them end to end.*

| Defence | Effort | Guarantee | Main weakness |
|---|---|---|---|
| Value barriers | Low | None formal; works with current compilers | Can silently stop working with a new pass |
| Disabling passes | Low | Empirical, for tested benchmarks | Internal flags; incomplete list |
| `ct.select` intrinsic | Low once landed | Compiler contract for selects | Covers selects only, not memory or variable-time ops; not yet upstream |
| DSL + verified compiler | High | Proof of preservation | Separate language; proofs end at the ISA |
| Binary checking | Medium | Finds leaks in what ships | Dynamic tools miss paths; static tools are bounded |

- **Granularity.** A function attribute is easy to use but fights inlining and makes "all optimizations wrong by default"; an intrinsic is precise but only covers what it names ([RFC 86700](https://discourse.llvm.org/t/rfc-constant-time-execution-guarantees-in-llvm/86700)). The RFC's author ruled out modeling secrets in LLVM's IR as too heavy, which is why both proposals mark operations rather than data.
- **Beyond branches.** Spills can copy secrets to the stack, and memory addresses and division need their own treatment. nikic raised compiler-introduced copies of secrets explicitly, and secret erasure is a separate property Binsec/Rel also checks ([Binsec/Rel journal version](https://arxiv.org/pdf/2209.01129)).
- **Instruction lists that move.** Arm's DIT list has changed, Intel's DOIT list excludes rotations that ChaCha20 and Keccak need, and nothing in mainstream compilers checks generated code against these lists ([Let's DOIT](https://www.cryptojedi.org/papers/letsdoit-20250428.pdf)).
- **Microarchitecture keeps finding new channels.** GoFetch showed a prefetcher dereferencing data that "looks like" a pointer breaks the separation between data and addresses that constant-time code relies on ([gofetch.fail](https://gofetch.fail/)); speculation needs speculative constant time on top ([[Spectre Mitigations in Compilers]]).
- **Performance.** Strict instruction subsets can be expensive: DOIT-compliant reference ChaCha20 was over 65% slower ([Let's DOIT](https://www.cryptojedi.org/papers/letsdoit-20250428.pdf)).
- **Contracts.** Formalizing DIT, DOIT and Zkt as hardware-software leakage contracts, including speculation, is open ([Reineke, 2026](https://arxiv.org/pdf/2610.20754)).

## ***Resources***
---
*Start with Breaking Bad and Fun with flags for the problem, the Trail of Bits post for the LLVM design, and Let's DOIT for the hardware side.*

**Measurements of the problem**
- [Breaking Bad: How Compilers Break Constant-Time Implementations](https://arxiv.org/html/2410.13489v2): Schneider, Lain, Puddu, Dutly, Čapkun; ASIA CCS 2025.
- [Fun with flags: How Compilers Break and Fix Constant-Time Code](https://arxiv.org/html/2507.06112v1): Geimer and Maurice, 2025.
- [Analyzing Compiler-induced Constant-time Violations with Compiler at Scale](https://eprint.iacr.org/2026/2653): Liu, Martínez Gavier, Zhang, Böhme, Barthe; ePrint 2026/2653 (CTGREP).
- [KyberSlash FAQ](https://kyberslash.cr.yp.to/faq.html) and [paper](https://tches.iacr.org/index.php/TCHES/article/view/12046): Bernstein et al., TCHES 2025.
- [clangover](https://github.com/antoonpurnal/clangover): Purnal, 2024.
- [GoFetch](https://gofetch.fail/): Chen et al., [USENIX Security 2024](https://www.usenix.org/conference/usenixsecurity24/presentation/chen-boru).

**Compiler support**
- [RFC: Constant Time Execution Guarantees in LLVM](https://discourse.llvm.org/t/rfc-constant-time-execution-guarantees-in-llvm/86700), June 2025, and [RFC: Constant-Time Coding Support](https://discourse.llvm.org/t/rfc-constant-time-coding-support/87781), August 2025.
- [Introducing constant-time support for LLVM to protect cryptographic code](https://blog.trailofbits.com/2025/12/02/introducing-constant-time-support-for-llvm-to-protect-cryptographic-code/): Trail of Bits, December 2025; patches [#166702](https://github.com/llvm/llvm-project/pull/166702) and [#166703](https://github.com/llvm/llvm-project/pull/166703).
- [The cryptoint library](https://cr.yp.to/papers/cryptoint-20250424.pdf): Bernstein, 2025.
- [D155690: Mask instructions in Zkt as constant-time](https://reviews.llvm.org/D155690): LLVM RISC-V, 2023.

**Languages and verified compilation**
- [Formal verification of a constant-time preserving C compiler](https://eprint.iacr.org/2019/926): Barthe et al., POPL 2020.
- [Structured Leakage and Applications to Cryptographic Constant-Time and Cost](https://eprint.iacr.org/2021/650): Jasmin, CCS 2021; [Jasmin constant-time verification](https://github.com/jasmin-lang/jasmin/wiki/Constant-time-verification).
- [FaCT: A DSL for Timing-Sensitive Computation](https://pldi19.sigplan.org/event/pldi-2019-papers-fact-a-dsl-for-timing-sensitive-computation): Cauligi et al., PLDI 2019.
- [CT-Wasm: Type-Driven Secure Cryptography for the Web Ecosystem](https://arxiv.org/abs/1808.01348): Watt et al., POPL 2019.

**Checking tools**
- [ctgrind](https://www.imperialviolet.org/2010/04/01/ctgrind.html): Langley, 2010.
- [Verifying Constant-Time Implementations](https://www.usenix.org/conference/usenixsecurity16/technical-sessions/presentation/almeida): ct-verif, USENIX Security 2016.
- [Dude, is my code constant time?](https://eprint.iacr.org/2016/1123): Reparaz, Balasch, Verbauwhede, 2016.
- [Binsec/Rel](https://binsec.github.io/nutshells/sp-20.html): Daniel, Bardin, Rezk, S&P 2020 ([paper](https://arxiv.org/pdf/1912.08788)).
- [Tools for testing constant-flow code](https://mbed-tls.readthedocs.io/en/latest/kb/testing/testing-constant-flow/): Mbed TLS.

**Hardware**
- [Let's DOIT: Using Intel's Extended HW/SW Contract for Secure Compilation of Crypto Code](https://www.cryptojedi.org/papers/letsdoit-20250428.pdf): Arranz-Olmos et al., 2025.
- [Zkt extension](https://riscv-software-src.github.io/riscv-unified-db/manual/html/isa/20240411/exts/Zkt.html): RISC-V.
- [arm64: Enable data independent timing (DIT) in the kernel](https://lists.infradead.org/pipermail/linux-arm-kernel/2022-November/787697.html): Biesheuvel, 2022.
- [Go crypto/subtle dit.go](https://go.googlesource.com/go/+/HEAD/src/crypto/subtle/dit.go).
- [Foundations of Hardware-Software Leakage Contracts](https://arxiv.org/pdf/2610.20754): Reineke, 2026.

**Practice**
- [Practical Constant-Time Programming](https://cedarcrypt.org/res/slides/Anjan.pdf): Cedarcrypt, July 2026.

## ***Related Notes***
---
*The passes that break constant-time code, the speculative extension of the property, and the verification machinery that can prove it is preserved.*

- [[Simulation Proofs for Compiler Correctness]] — Why an ordinary correctness proof misses leaks, and the cube that catches them.
- [[Branch Lowering and If-Conversion]] — Where `select` becomes `cmov` or a branch; the cost models constant-time code must defeat.
- [[Predication and Conditional Faulting]] — Masked and conditionally faulting loads, which remove branches around memory but can leak through fault-suppression timing.
- [[Spectre Mitigations in Compilers]] — Speculative constant time, selective SLH and Jasmin's speculative type system.
- [[Transient Execution Attacks and Mitigations]] — Speculation leaks that constant-time code alone does not stop.
- [[Instruction Selection]] — Where per-target `ct.select` lowering and DIT/Zkt instruction subsets apply.
- [[Classic Optimizations]] — InstCombine and SimplifyCFG, which turn masks into selects.
- [[Loop Optimizations]] — Loop unswitching, one of the main culprits.
- [[Jump Threading]] — GCC's jump threading and path splitting introduce secret-dependent paths.
- [[Vectorization]] — Sometimes has to be disabled for constant-time RSA.
- [[Undefined Behavior and Compiler Semantics]] — Range facts that let the optimizer collapse a mask.
- [[Verified Compilers]] — CompCert's constant-time-preserving variant.
- [[Translation Validation]] — Checking one compilation at a time; constant time needs a relational version.
- [[Sanitizers]] — MemorySanitizer, reused as a constant-time checker.
- [[Microarchitectural Performance Models]] — Variable-latency dividers and why Zkt excludes them.
- [[CPU Microbenchmarking and Instruction Tables]] — Measuring which instructions have data-dependent latency.
- [[Correctly Rounded Math Libraries]] — Another place worst-case, not average, timing matters.
- [[Single-Path Code and Time-Predictable Compilation]] — The real-time twin: one path for every input rather than every secret, with Constantine's control- and data-flow linearization compared.
- [[WebAssembly]] — CT-Wasm's secret types.
- [[Software Fault Isolation]] — Confidentiality sandboxing, where timing channels are the gap.
- [[Linking and LTO]] — Cross-module inlining exposes masks to more optimization.
- [[Kernel Security Hardening]] — Where DIT is turned on for kernel code.
- [[CRC and GF(2) Code Generation]] — Table lookups indexed by data, and the multiply- or shift-based forms that avoid them.
- [[Division by Constants and Strength Reduction]] — When a compiler keeps the real divide, the choice behind KyberSlash.
- [[Bit Permutation Code Generation]] — Table-free ways to permute bits, and `PEXT` on older AMD chips, whose running time depends on the mask.
- [[Multiword Arithmetic and Montgomery Multiplication]] — Why big-number code loses its carries in a compiler, and a masked subtraction that LLVM 23 turns into a branch.
- [[Verified Assembly and Machine-Code Proofs]] — How the property is stated and proved for finished machine code, as two runs with the same event list.
- [[Relational Verification and Hyperproperties]] — Why leaks are statements about two runs, and why a correct compiler doesn't have to preserve them.
- [[Secure Compilation and Property Preservation]] — The general theory of which properties survive compilation, and how masking against power analysis is preserved.
