---
tags:
  - compilers
  - backends
  - code-generation
  - security-hardening
  - pointer-authentication
  - aarch64
  - arm64e
  - control-flow-integrity
  - llvm
  - gcc
  - rust
  - linux
  - apple
status: complete
sources:
  - https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/armv8-a-architecture-2016-additions
  - https://qualcomm.com/documents/whitepaper-pointer-authentication-armv83
  - https://gcc.gnu.org/ml/gcc-patches/2017-01/msg00376.html
  - https://gcc.gnu.org/pipermail/gcc-patches/2018-November/509784.html
  - https://clang.llvm.org/docs/PointerAuthentication.html
  - https://llvm.org/docs/PointerAuth.html
  - https://releases.llvm.org/21.1.0/tools/clang/docs/ReleaseNotes.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240318/1324250.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20241111/1500693.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20230109/1116239.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20231218/1265442.html
  - https://www.scs.stanford.edu/~zyedidia/arm64/paciasppc.html
  - https://llvm.googlesource.com/llvm-project/+show/ba767d0bbbde4107700ff66ecfd97eb75d85a35d/bolt/docs/BinaryAnalysis.md
  - https://llvm.org/devmtg/2024-10/slides/techtalk/Korobeynikov-Adding-Pointer-Authentication-ABI-support.pdf
  - https://github.com/ARM-software/abi-aa/blob/main/pauthabielf64/pauthabielf64.rst
  - https://www.kernel.org/doc/html/latest/arch/arm64/pointer-authentication.html
  - https://lore.kernel.org/lkml/20200331151131.GA17516@mbp/t/
  - https://developer.arm.com/community/arm-community-blogs/b/operating-systems-blog/posts/arm-security-features-for-linux-system-administrators
  - https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/enabling-pac-and-bti-on-aarch64
  - https://developer.arm.com/community/arm-community-blogs/b/operating-systems-blog/posts/control-flow-integrity
  - https://www.fedoraproject.org/wiki/Changes/Aarch64_PointerAuthentication
  - https://bugs.launchpad.net/bugs/2040321
  - https://developer.apple.com/documentation/xcode/enabling-enhanced-security-for-your-app.md
  - https://projectzero.google/2019/02/examining-pointer-authentication-on.html
  - https://www.usenix.org/conference/usenixsecurity23/presentation/cai-zechao
  - https://par.nsf.gov/servlets/purl/10384338
  - https://arxiv.org/abs/1811.09189
  - https://arxiv.org/pdf/2512.12729.pdf
  - https://archive.fosdem.org/2026/events/attachments/PACVA3-pauthabi-baremetal/slides/266952/fosdem202_z2tuja4.pdf
  - https://discourse.llvm.org/t/eurollvm-2026-pauthabi-roundtable-meeting-notes/90640
  - https://discourse.llvm.org/t/rfc-aarch64-full-support-for-elf-pointer-authentication-abi-pauthabi/91333
  - https://doc.rust-lang.org/nightly/rustc/platform-support/aarch64-unknown-linux-pauthtest.html
  - https://goals.rust-lang.org/2026/aarch64_pointer_authentication_pauthtest.html
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Spare Bits in a 64-bit Pointer|Spare Bits in a 64-bit Pointer]]
    - [[#Keys, Modifiers and the Five Operations|Keys, Modifiers and the Five Operations]]
    - [[#What a Signature Can and Cannot Promise|What a Signature Can and Cannot Promise]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#pac-ret - Signing the Return Address|pac-ret - Signing the Return Address]]
    - [[#The Flag Matrix and What Each Variant Emits|The Flag Matrix and What Each Variant Emits]]
    - [[#BTI and the Implicit Landing Pad|BTI and the Implicit Landing Pad]]
    - [[#Unwinding a Signed Return Address|Unwinding a Signed Return Address]]
    - [[#arm64e - Signing Code and Data Pointers Across an ABI|arm64e - Signing Code and Data Pointers Across an ABI]]
    - [[#Discriminators and Blending|Discriminators and Blending]]
    - [[#The __ptrauth Qualifier|The __ptrauth Qualifier]]
    - [[#Inside LLVM - Intrinsics, Bundles and Signed Constants|Inside LLVM - Intrinsics, Bundles and Signed Constants]]
    - [[#Never Leaving a Raw Pointer Around - Oracles and Checked Sequences|Never Leaving a Raw Pointer Around - Oracles and Checked Sequences]]
    - [[#ELF and the PAuth ABI|ELF and the PAuth ABI]]
    - [[#The Operating System's Half|The Operating System's Half]]
    - [[#Attacks - Gadgets, Brute Force and PACMAN|Attacks - Gadgets, Brute Force and PACMAN]]
    - [[#What It Costs|What It Costs]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Pointer authentication (Arm PAC, from Armv8.3-A) hides a short keyed MAC in the unused top bits of a 64-bit pointer. The compiler signs a pointer when it is stored and checks it before it is used, so a pointer an attacker overwrote fails the check and the program stops instead of jumping where the attacker wants.*

- **The mechanism.** `pac*` computes a signature of a pointer from a secret key (held in system registers, out of reach of user code) and a 64-bit "modifier", and writes it into the pointer's spare high bits; `aut*` recomputes it and, if it doesn't match, leaves the pointer unusable or traps. There are five 128-bit keys: two for code (IA, IB), two for data (DA, DB) and one generic (GA) ([Linux docs](https://www.kernel.org/doc/html/latest/arch/arm64/pointer-authentication.html)).
- **Two ways compilers use it.** The cheap one is **pac-ret**: sign the link register on entry, check it before `ret`, using the stack pointer as the modifier. It costs one or two instructions per non-leaf function, its instructions run as NOPs on pre-v8.3 cores, and it is turned on by `-mbranch-protection=pac-ret` or `standard` in GCC and Clang. The ambitious one is an **ABI that signs everything control-flow relevant**: function pointers, C++ vtable pointers and virtual function slots, block and Objective-C pointers, init/fini arrays. That is Apple's **arm64e** and its ELF cousin, the **PAuth ABI** (`aarch64-linux-pauthtest`).
- **The compiler's real job.** Choosing which key and which *discriminator* (salt) each kind of pointer gets, so that a validly signed pointer can't be swapped into the wrong slot; and making sure the code never leaves a raw or freshly authenticated pointer where an attacker could swap it before use, and never signs an attacker's value (a *signing oracle*).
- **The known weak spots.** The signature is short: 7 bits for Linux user space with a 48-bit address space and TBI, 16 bits in the M1 macOS kernel. Without the FPAC extension a failed check doesn't trap immediately, so guesses can be cheap. PACMAN (ISCA 2022) used speculative execution to test guesses without crashing, finding a 16-bit PAC in about 3 minutes ([PACMAN](https://par.nsf.gov/servlets/purl/10384338)).
- **Late 2026:** pac-ret plus BTI is the default build flag for Fedora (a change targeted at Fedora 33), Android 12 and later, Chromium and much of the Arm Linux world; Ubuntu's request to make GCC default to it is still open. Apple ships arm64e for its own code and, through Xcode's Enhanced Security capability, for third-party apps. Upstream Clang gained the `__ptrauth` qualifier in Clang 21; ELF PAuth ABI work continues through an RFC for signing "profiles" (July 2026), and Rust has a Tier 3 `aarch64-unknown-linux-pauthtest` target and a 2026 project goal.

---

## ***The Problem***

---

*Control-flow hijacking needs one thing: a code pointer in writable memory that the attacker can overwrite. Return addresses, function pointers and vtable pointers are all such pointers, and C and C++ give no way to notice they changed.*

A return address saved on the stack, a function pointer in a struct, and the vtable pointer at the start of every polymorphic C++ object are all ordinary words of memory. A buffer overflow, a use-after-free or an arbitrary-write bug lets an attacker replace any of them, and the next `ret`, indirect call or virtual call goes wherever the attacker chose: into return-oriented (ROP) or jump-oriented (JOP) gadget chains built from code that already exists.

Software defences each cover part of this:

| Defence | What it protects | Its gap |
|---|---|---|
| [[Stack Protector and Canaries]] | Return address against *contiguous* stack overflows | Doesn't see a targeted write; one secret shared by the whole process |
| Shadow stacks (CET, [[Code-Pointer Integrity and SafeStack|ShadowCallStack]]) | Return addresses | Nothing for forward edges; needs a hidden or protected stack |
| Clang CFI, kCFI, Windows CFG | Indirect calls go to *some* valid function of the right type | Any valid target of that type is still allowed |
| [[Software Fault Isolation]] | Contains code within a sandbox | Not a defence inside the sandbox |

Pointer authentication attacks the problem at its root for every kind of pointer at once: the pointer itself carries a proof that the program produced it. If the stored value changes, the proof no longer fits. Arm's own summary: Armv8.3-A "authenticates the contents of a register before it is used as the address for an indirect branch or data reference" ([Arm, October 2016](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/armv8-a-architecture-2016-additions)).

The hardware supplies only the instructions. Everything else is a compiler and ABI decision: which pointers to sign, with which key, with what salt, and where in the instruction stream the raw pointer is allowed to exist.

---

## ***Foundations***

---

*Three ideas make the rest readable: where the signature lives, what goes into it, and what kind of guarantee a short MAC can give.*

### Spare Bits in a 64-bit Pointer

AArch64 addresses don't use all 64 bits. With a 48-bit virtual address space, bits 63 to 48 of a valid user pointer are all zero (sign extension), and with Top Byte Ignore (TBI) bits 63 to 56 are a tag the hardware ignores on loads. PAC puts its signature in whatever upper bits remain. Linux gives the width as "55 minus the virtual address size configured by the kernel" when TBI is on ([Linux docs](https://www.kernel.org/doc/html/latest/arch/arm64/pointer-authentication.html)):

| Configuration | PAC width |
|---|---|
| Linux user space, 52-bit VA, TBI | $55 - 52 = 3$ bits |
| Linux user space, 48-bit VA, TBI | $55 - 48 = 7$ bits |
| Linux user space, 39-bit VA, TBI | $55 - 39 = 16$ bits |
| macOS 12.2.1 kernel on M1 (48-bit VA, 16 KB pages) | 16 bits ([PACMAN](https://par.nsf.gov/servlets/purl/10384338)) |
| iOS 12 kernel on A12 | about 24 bits ([Project Zero](https://projectzero.google/2019/02/examining-pointer-authentication-on.html)) |

The arithmetic matters: a 7-bit signature can be guessed with probability $2^{-7} = 1/128$ per try. PAC is a probabilistic defence whose strength is set by the memory map, not by the cipher.

### Keys, Modifiers and the Five Operations

A signature is a keyed function of three inputs:

$$\text{PAC} = \text{trunc}_n\big(E_K(\text{pointer},\ \text{modifier})\big)$$

*In words: encrypt the pointer and a 64-bit modifier under a 128-bit secret key, keep only as many bits as fit in the pointer's spare bits.* The standard algorithm is the QARMA block cipher, though an implementation may use its own ([Arm](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/armv8-a-architecture-2016-additions)); Apple's evidently does ([Project Zero](https://projectzero.google/2019/02/examining-pointer-authentication-on.html)).

- **Keys** live in system registers the kernel sets. Linux assigns "random key values to each process at exec*() time", shared by all threads and "preserved across fork()" ([Linux docs](https://www.kernel.org/doc/html/latest/arch/arm64/pointer-authentication.html)).
- **The modifier** (Clang's docs call it the *discriminator*) is the salt. For return addresses it is the stack pointer; for pointers stored in memory it is usually the storage address, a small constant, or both blended.

The operations, in [Clang's terms](https://clang.llvm.org/docs/PointerAuthentication.html):

| Operation | AArch64 | Meaning |
|---|---|---|
| sign | `pacia`, `pacib`, `pacda`, `pacdb` (+ `paciasp` etc.) | Raw pointer + key + discriminator to signed pointer |
| auth | `autia` ... `autdb` (+ `retaa`, `braa`, `ldraa`) | Signed pointer to raw pointer; must fail for values not produced by sign |
| strip | `xpaci`, `xpacd`, `xpaclri` | Remove the signature without checking (debuggers, crash logs) |
| sign_generic | `pacga` | A signature of arbitrary data, with the GA key |
| blend | a `movk` | Combine an address and a 16-bit constant into one discriminator |

The `paciasp`, `autiasp`, `paci1716` and `xpaclri` forms are encoded in the **HINT space**, so on cores without PAC they execute as NOPs. That is why one binary can carry pac-ret everywhere ([GCC patch, January 2017](https://gcc.gnu.org/ml/gcc-patches/2017-01/msg00376.html)).

### What a Signature Can and Cannot Promise

*Integrity only, and only for the exact (pointer, key, modifier) triple.*

- **It detects modification.** An attacker who writes a new value into a signed slot must also produce the right signature, which needs the key.
- **It doesn't detect substitution.** A *different* pointer that was validly signed with the same key and modifier passes. If every C function pointer is signed with key IA and discriminator 0, any signed function pointer can replace any other. Clang's docs call these **substitution attacks** and **access path attacks** (replacing the object's vtable pointer rather than the function pointer itself) ([Clang](https://clang.llvm.org/docs/PointerAuthentication.html)).
- **It doesn't give secrecy or memory safety.** Non-pointer data, bounds and lifetimes are untouched. Clang's docs put it plainly: "ultimately CFI cannot make the program sound."
- **Anything that signs on the attacker's behalf breaks it.** A *signing oracle* is "a bit of code which can be exploited by an attacker to sign an arbitrary pointer"; an *authentication oracle* tells the attacker whether a guess was right without stopping the program ([Clang](https://clang.llvm.org/docs/PointerAuthentication.html)).

So the compiler's two duties are diversity (pick discriminators so substitution is narrow) and hygiene (never build an oracle).

---

## ***How We Got Here***

---

*From an architecture extension in 2016 to a cheap default on every Arm Linux distribution, and in parallel a full signed ABI at Apple that took six years to reach upstream LLVM.*

```mermaid
timeline
    title Pointer authentication in compilers
    2016 : Armv8.3-A announced with PAC and the QARMA cipher (Oct)
    2017 : Qualcomm whitepaper (Jan) : GCC -msign-return-address patch (Jan)
    2018 : Apple A12 ships arm64e : GCC -mbranch-protection patch combines PAC and BTI (Nov)
    2019 : Linux 5.0 user-space PAC : Project Zero bypasses iOS kernel PAC : PARTS at USENIX Security
    2020 : Linux 5.7 in-kernel PAC : Fedora 33 targets -mbranch-protection=standard
    2022 : PACMAN (ISCA) : Chromium enables PAC (M101, M102) : first Android 12 devices with PAC and BTI
    2023 : FEAT_PAuth_LR assembler support in LLVM (Dec) : M1 PAC study at USENIX Security
    2024 : LLVM 19 takes most of Apple's front end and an experimental pauthtest ABI : checked auth sequences
    2025 : BOLT pac-ret gadget scanner proposed (Jan) : Clang 21 adds __ptrauth
    2026 : Bare-metal PAuth ABI at FOSDEM (Jan) : EuroLLVM roundtable (Apr) : profiles RFC (Jul) : Rust pauthtest target
```

- **The architecture (2016 to 2017).** Arm announced PAC as part of the Armv8-A 2016 additions ([Arm](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/armv8-a-architecture-2016-additions)). Qualcomm's January 2017 whitepaper laid out the design rationale and the compiler use of return-address signing ([Qualcomm](https://qualcomm.com/documents/whitepaper-pointer-authentication-armv83)). Jiong Wang's GCC patch the same month added `-msign-return-address=none|non-leaf|all`, emitting HINT-space `paciasp`/`autiasp`, and `retaa` when compiling for v8.3 ([GCC](https://gcc.gnu.org/ml/gcc-patches/2017-01/msg00376.html)).
- **Branch protection (2018).** With BTI arriving in Armv8.5, GCC folded both into one switch, `-mbranch-protection=` ([GCC patch, November 2018](https://gcc.gnu.org/pipermail/gcc-patches/2018-November/509784.html)); `-msign-return-address` became the legacy spelling.
- **arm64e (2018 onward).** Apple's A12 was the first shipping PAC hardware, and Apple built a full ABI around it in its downstream Clang, presented at the 2019 LLVM Developers' Meeting; until 2024 it was "only available in Apple downstream clang fork" ([Korobeynikov, LLVM Dev Meeting 2024](https://llvm.org/devmtg/2024-10/slides/techtalk/Korobeynikov-Adding-Pointer-Authentication-ABI-support.pdf)).
- **Operating systems (2019 to 2022).** Linux added user-space PAC in 5.0 ([Arm](https://developer.arm.com/community/arm-community-blogs/b/operating-systems-blog/posts/arm-security-features-for-linux-system-administrators)) and "In-kernel Pointer Authentication support (previously only offered to user space)" in 5.7 ([arm64 pull for 5.7](https://lore.kernel.org/lkml/20200331151131.GA17516@mbp/t/)). Fedora targeted `-mbranch-protection=standard` as the default build flag for Fedora 33 ([Fedora](https://www.fedoraproject.org/wiki/Changes/Aarch64_PointerAuthentication)). Arm validated PAC and BTI across AOSP 12, received the first Android 12 devices with the hardware in January 2022, and Chromium turned on PAC in M101 (C++) and M102 (V8 code) ([Arm](https://developer.arm.com/community/arm-community-blogs/b/operating-systems-blog/posts/control-flow-integrity)).
- **Attacks (2019 to 2023).** Project Zero broke iOS 12's kernel PAC through signing gadgets in February 2019 ([Azad](https://projectzero.google/2019/02/examining-pointer-authentication-on.html)); PACMAN showed a speculative PAC oracle on M1 in 2022; Cai et al. mapped Apple's undocumented hardware diversifiers and found four attack surfaces in XNU, fixed with a CVE ([USENIX Security 2023](https://www.usenix.org/conference/usenixsecurity23/presentation/cai-zechao)).
- **Upstreaming (2024 to 2026).** LLVM 19 took most of Apple's front-end patches plus generic codegen, ELF relocations and an experimental `pauthtest` ABI for AArch64 Linux ([Korobeynikov](https://llvm.org/devmtg/2024-10/slides/techtalk/Korobeynikov-Adding-Pointer-Authentication-ABI-support.pdf)); Clang 21 added the `__ptrauth` qualifier ([release notes](https://releases.llvm.org/21.1.0/tools/clang/docs/ReleaseNotes.html)).

---

## ***How It Works***

---

*Return-address signing first, since it is what most Arm binaries carry today; then the signed ABI, the IR that implements it, and the attacks that shaped it.*

### pac-ret - Signing the Return Address

On AArch64 `bl` puts the return address in the link register `x30`. A leaf function never spills it; a non-leaf function saves it in its frame record, where an overflow can reach it. pac-ret signs `x30` with key IA and the stack pointer as modifier *before* it is saved, and authenticates it *after* it is reloaded.

```c
void g(void);
int f(int x) { g(); return x + 1; }   /* non-leaf: saves x30 */
int leaf(int x) { return x * 3; }      /* leaf: x30 never leaves the register */
```

Clang 18.1.3, `--target=aarch64-linux-gnu -O2 -mbranch-protection=standard`, disassembled with `llvm-objdump --mattr=+pauth,+bti`:

```text
<f>:
   0: paciasp                      ; x30 = sign(x30, key IA, modifier SP)
   4: stp   x29, x30, [sp, #-0x20]! ; signed return address goes to the stack
   8: str   x19, [sp, #0x10]
   c: mov   x29, sp
  10: mov   w19, w0
  14: bl    g
  18: add   w0, w19, #0x1
  1c: ldr   x19, [sp, #0x10]
  20: ldp   x29, x30, [sp], #0x20  ; reload the (possibly overwritten) value
  24: autiasp                      ; x30 = auth(x30, key IA, modifier SP)
  28: ret                          ; a bad signature leaves x30 non-canonical
<leaf>:
  2c: bti   c                      ; landing pad for indirect calls
  30: add   w0, w0, w0, lsl #1
  34: ret
```

If the stored value was overwritten, `autiasp` produces a pointer with a corrupted top (or traps immediately with FPAC), and `ret` to it faults. Using the stack pointer as modifier means a return address signed in one frame doesn't verify in a frame at a different depth, which limits replay of old signed return addresses, though two calls at the same stack depth still share a modifier.

### The Flag Matrix and What Each Variant Emits

*The same function compiled six ways, by Clang 18.1.3 (instructions added to `f` only).*

| Flags | Prologue | Epilogue | Added | Notes |
|---|---|---|---|---|
| none | | `ret` | 0 | |
| `-mbranch-protection=pac-ret` | `hint #25` (`paciasp`) | `hint #29` (`autiasp`); `ret` | 2 | NOP on v8.0; emits `.cfi_negate_ra_state` |
| `pac-ret+leaf` | same, also in `leaf` | same | 2 per function | Signs even functions that never spill `x30` |
| `pac-ret+b-key` | `hint #27` (`pacibsp`) | `hint #31` (`autibsp`) | 2 | B key, as Apple uses for returns |
| `-march=armv8.3-a -mbranch-protection=pac-ret` | `paciasp` | `retaa` | 1 | `retaa` authenticates and returns in one instruction; v8.3 only |
| `pac-ret+pc` (FEAT_PAuth_LR) | `pacm`, `paciasp` | `adr x16, <paciasp>`, `pacm`, `autiasp`, `ret` | 4 | `pacm` (HINT #39) asks a PAuth_LR core to mix the PC into the next sign or auth |
| `standard` | `paciasp` | `autiasp` | 2 (+ `bti c` on functions without `paciasp`) | = `bti` + `pac-ret` |

The `+pc` variant uses FEAT_PAuth_LR, an extension LLVM gained assembler support for in December 2023 ([LLVM](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20231218/1265442.html)). Its instructions such as `paciasppc` take two modifiers, "SP" and "the value of PC" ([PACIASPPC](https://www.scs.stanford.edu/~zyedidia/arm64/paciasppc.html)), so a signed return address is also bound to the function that signed it. When the target isn't known to have the extension, the compiler emits the HINT-space `pacm` in front of `paciasp` and `autiasp`, so one binary runs everywhere: PAuth_LR cores mix in the PC, older cores ignore it. The epilogue needs `adr x16, <address of paciasp>` to hand the authenticating instruction the PC used at signing time, which is why the cost doubles.

The binary also gets an ELF `GNU_PROPERTY_AARCH64_FEATURE_1_AND` note. `readelf -n` shows `Properties: AArch64 feature: BTI, PAC` for a marked binary ([Arm](https://developer.arm.com/community/arm-community-blogs/b/operating-systems-blog/posts/arm-security-features-for-linux-system-administrators)). For BTI the note is mandatory, and "every object file must have the support, or the support is stripped from the GNU notes in the linker produced binary" ([Arm, November 2024](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/enabling-pac-and-bti-on-aarch64)).

### BTI and the Implicit Landing Pad

*BTI handles the forward edge pac-ret doesn't: it marks where an indirect branch may land.*

With BTI enforced, an indirect call may only land on a `bti c` (or a compatible instruction). In the demo, `leaf` got a `bti c` but `f` did not: the architecture treats `paciasp`/`pacibsp` as an implicit `BTI C` landing pad. That holds only when the OS sets the relevant SCTLR bits; an LLVM review noted that Linux sets BT0 unconditionally, which makes `PACI*SP` act as a landing pad at EL0, and debated whether compilers should rely on it at all ([D101920](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20230109/1116239.html)). The newer `paciasppc` likewise "has an implicit BTI" ([PACIASPPC](https://www.scs.stanford.edu/~zyedidia/arm64/paciasppc.html)).

BTI is coarse: any `bti c` is a valid target for any indirect call. That is why the arm64e approach of signing the function pointers themselves is the stronger forward-edge story. The planned [[Control-Flow Integrity and Shadow Stacks]] note compares BTI with Clang CFI, CET IBT and Windows CFG.

### Unwinding a Signed Return Address

A signed `x30` on the stack is not a valid address, so every unwinder, profiler and debugger must know to strip or authenticate it. The compiler marks the region where `x30` is signed with `.cfi_negate_ra_state` (in the demo, right after `paciasp` and `autiasp`), which becomes a DWARF CFI operation that toggles the "return address is signed" state. Debuggers get the mask of PAC bits through the `NT_ARM_PAC_MASK` regset ([Linux docs](https://www.kernel.org/doc/html/latest/arch/arm64/pointer-authentication.html)). FEAT_PAuth_LR needed one more DWARF instruction, since the unwinder must now also know the signing PC; libunwind support was proposed in October 2024 ([libunwind PR #112171](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20241014/631337.html)). See [[Stack Unwinding and Exception Tables]].

### arm64e - Signing Code and Data Pointers Across an ABI

*pac-ret is local to one function. Signing pointers that live in memory between functions changes the ABI, because the caller and callee, the dynamic linker and the runtime all have to agree on keys and discriminators.*

Apple's arm64e splits the keys by purpose: A keys for "primarily 'global' purposes like signing v-tables and function pointers", B keys for "primarily 'local' purposes like signing return addresses" ([Clang](https://clang.llvm.org/docs/PointerAuthentication.html)). The default schemas, from the same page:

| Pointer | Key | Address diversity | Constant discriminator |
|---|---|---|---|
| Return address | IB | (stack pointer on entry) | none |
| C function pointer | IA | no | 0 |
| C++ vtable pointer | DA | yes | hash of the primary base's vtable identifier |
| Virtual function slot in a vtable | IA | yes | hash of the original method name |
| C++ member function pointer | IA | no | hash of the member pointer type |
| Block invoke, copy and destroy | IA | yes | 0 |
| ObjC `isa`, `super` | DA | yes | `0x6AE1`, `0x25DA` |
| ObjC method list, `class_ro_t` | DA | yes | `0xC310`, `0x61F8` |
| Ordinary data pointers | not signed by default | | |

Reading the table: a vtable pointer is bound both to *where it is stored* (address diversity, so it can't be copied into another object) and to *which class hierarchy* it belongs to (the type hash). A C function pointer, by contrast, is bound to nothing but the key, so any signed C function pointer can stand in for another; `-fptrauth-function-pointer-type-discrimination` narrows that to pointers of the same function type ([Clang](https://clang.llvm.org/docs/PointerAuthentication.html)). This is the type-based modifier idea from PARTS, which hashed LLVM element types to the same end ([Liljestrand et al., USENIX Security 2019](https://arxiv.org/abs/1811.09189)).

Because callers must hand callees signed function pointers and the runtime must sign vtables it builds, arm64e code and plain arm64 code can't be freely mixed. Apple's Xcode documentation makes this the price of entry: enabling Enhanced Security turns on `ENABLE_POINTER_AUTHENTICATION`, and "Xcode builds your app for the `arm64e` architecture" ([Apple](https://developer.apple.com/documentation/xcode/enabling-enhanced-security-for-your-app.md)).

### Discriminators and Blending

On arm64e a constant discriminator is 16 bits, "the range from 0 to 65535", and blending overwrites "the high 16 bits of the pointer with the low 16 bits of the integer" ([Clang](https://clang.llvm.org/docs/PointerAuthentication.html)). In AArch64 code that is a single `movk`. Here is LLVM 18's `llc` lowering a sign of `p` with key IA and a blend of the slot address with `0x1234` (4660), before storing it into that slot:

```llvm
define i64 @signslot(ptr %slot, i64 %p) {
  %a = ptrtoint ptr %slot to i64
  %d = call i64 @llvm.ptrauth.blend(i64 %a, i64 4660)
  %s = call i64 @llvm.ptrauth.sign(i64 %p, i32 0, i64 %d)
  store i64 %s, ptr %slot
  ret i64 %s
}
```

```text
signslot:
    mov   x9, x0
    mov   x8, x0
    movk  x9, #4660, lsl #48   ; discriminator = slot address with 0x1234 in bits 63:48
    pacia x1, x9               ; sign p with key IA
    mov   x0, x1
    str   x1, [x8]
    ret
```

The address part makes the value valid only in that slot; the constant part makes it valid only for that *kind* of slot. A signed pointer copied with `memcpy` to another address no longer verifies, which is why arm64e code must re-sign address-diverse fields when it copies objects, and why the C++ front end can't treat such classes as trivially copyable in the usual way.

### The __ptrauth Qualifier

*Clang 21 brought Apple's way of choosing a schema per field into upstream Clang.*

The syntax is `__ptrauth(key, address, discriminator)`, where `key` is a `ptrauth_key` constant, `address` is 0 or 1 and `discriminator` a constant; it applies to C object and function pointers and to pointer-sized integers ([Clang](https://clang.llvm.org/docs/PointerAuthentication.html)). A hand-rolled vtable, the case Clang's docs use for substitution attacks, can give each field its own schema:

```c
#include <ptrauth.h>

struct ops {
  int  (* __ptrauth(ptrauth_key_function_pointer, 1, 0x1A01) read)(void *, char *, int);
  int  (* __ptrauth(ptrauth_key_function_pointer, 1, 0x1A02) write)(void *, const char *, int);
  void (* __ptrauth(ptrauth_key_function_pointer, 1, 0x1A03) close)(void *);
};
```

Every store to `read` signs with key IA and `blend(&ops->read, 0x1A01)`; every load authenticates the same way. Swapping `close` into `read`, or copying an `ops` from one object into another, fails. (Not compiled here: Clang 18 on this machine predates the qualifier and rejects `-fptrauth-intrinsics`.) Apple tells app developers to use `__ptrauth` for "variables in your code that store data and function pointers", and warns that storing a raw pointer into such a variable, or copying it to a variable with a different schema, crashes ([Apple](https://developer.apple.com/documentation/xcode/enabling-enhanced-security-for-your-app.md)).

### Inside LLVM - Intrinsics, Bundles and Signed Constants

[[LLVM]] represents pointer authentication with a small set of IR constructs ([LLVM PointerAuth](https://llvm.org/docs/PointerAuth.html)):

- **Intrinsics.** `llvm.ptrauth.sign`, `.auth`, `.strip`, `.resign`, `.sign_generic` and `.blend`. Their keys map to `PAC{I,D}{A,B}`, `AUT...`, `XPAC{I,D}`, `PACGA` and `MOVK`.
- **The `"ptrauth"` operand bundle.** An indirect call through a signed pointer is written as `call i32 %f(i32 %x) [ "ptrauth"(i32 0, i64 42) ]`, not as `auth` followed by `call`. The reason: an authenticated raw pointer held in an SSA value could be spilled to memory between the two, where an attacker could overwrite it. The bundle lets the back end emit `blraa`/`blrab`, or `autia` and `blr` back to back.
- **`resign` as one pseudo-instruction** so the raw pointer between the old and new signature "is never spilled".
- **A `ptrauth` constant expression** for signed pointers in global initializers (vtables, init arrays), equivalent to `blend` then `sign`, lowered to authenticated relocations (`@AUTH(ia,12,addr)` in assembly).

On this machine LLVM 18 can lower `sign` and `blend` but stops with "Cannot select: intrinsic %llvm.ptrauth.auth": general auth lowering came with the LLVM 19 upstreaming. That is a useful reminder of how recently this left Apple's fork.

### Never Leaving a Raw Pointer Around - Oracles and Checked Sequences

*Most of the hard engineering is making sure the generated code can't be turned against the signature.*

Without FPAC, a failed `aut` doesn't trap. It returns a poisoned pointer, and the fault happens only when that pointer is used. Two dangers follow:

1. **A resign oracle.** `auth` then `sign` with a different key: if the auth failed silently, the sign step happily signs the poisoned value, and in early hardware the result leaked the correct PAC. Project Zero's "fourth weakness" on iOS 12 was exactly an `AUTIA` followed by `PACIZA`, where the output flipped only one PAC bit and revealed the true signature ([Azad](https://projectzero.google/2019/02/examining-pointer-authentication-on.html)).
2. **A tail-call signing oracle.** Under pac-ret, a function that authenticates `x30` and then tail-calls another passes `x30` along; the callee's prologue *signs* whatever is in `x30`. If the authentication had failed, "the callee may re-sign the invalid return address" ([LLVM #110705](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20241111/1500693.html)).

LLVM's answers, both from 2024:

- **Checked auth and resign** (Ahmed Bougacha). Three modes: unchecked; *poison*, which detects failure with `XPAC` plus `CMP` and yields the stripped result "to avoid leaking"; and *trap*, which adds a `BRK #0xC470 + key` on failure. The trap sequence, adapted from the PR's code comments with the pointer in `x16` and the blended discriminator in `x17` ([PR #79024](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240318/1324250.html)):

```text
    mov   x17, x0
    movk  x17, #disc, lsl #48    ; discriminator = blend(address, disc)
    autia x16, x17               ; authenticate (no trap without FPAC)
    mov   x17, x16
    xpaci x17                    ; what the pointer looks like stripped
    cmp   x16, x17               ; equal only if authentication succeeded
    b.eq  Lsuccess
    brk   #0xc470                ; IA failure (IB c471, DA c472, DB c473)
Lsuccess:                        ; resign, if any, happens here
```

On an FPAC core "you get traps whether you want them or not", so no check is emitted. The comments call the check sequence "expensive", which is one reason FPAC matters.

- **LR checks before tail calls.** Before every tail call in a pac-ret function, LLVM can emit a check that `x30` authenticated cleanly, for example `mov x16, x30; xpaclri; cmp x30, x16; b.eq ok; brk #0xc470`, or a two-instruction `eor`/`tbz` test of the high bits when TBI is off; the method is chosen with `-aarch64-authenticated-lr-check-method=` ([LLVM #110705](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20241111/1500693.html)).

The sequences work in `x16` and `x17`, the AAPCS64 intra-procedure-call scratch registers, which no caller expects to survive a call.

To check binaries after the fact, BOLT's `llvm-bolt-binary-analysis --scanners=pac-ret` (January 2025) verifies that every return's target register is either never written in the function or "last written by an authenticating instruction", catching both compiler bugs and hand-written assembly ([BOLT docs](https://llvm.googlesource.com/llvm-project/+show/ba767d0bbbde4107700ff66ecfd97eb75d85a35d/bolt/docs/BinaryAnalysis.md)).

### ELF and the PAuth ABI

*Linux and bare metal need the same pieces Apple built into Mach-O and dyld, but in ELF.*

The Arm ABI document [pauthabielf64](https://github.com/ARM-software/abi-aa/blob/main/pauthabielf64/pauthabielf64.rst) defines authenticated relocations. `R_AARCH64_AUTH_ABS64` (`0xE100`) stores the signing schema in the relocated field itself: address diversity in bit 63, key in bits 61:60, discriminator in bits 47:32 ([LLVM PointerAuth](https://llvm.org/docs/PointerAuth.html)). The dynamic loader reads the schema, computes the target address and signs it at load time.

```mermaid
flowchart LR
  A["Compiler: ptrauth constant<br/>in vtable or init array"] --> B["Assembler: .quad sym@AUTH(ia,12,addr)"]
  B --> C["Linker: R_AARCH64_AUTH_ABS64 or AUTH_RELATIVE<br/>schema packed in the field"]
  C --> D["Loader: compute address, sign with<br/>this process's key and blended discriminator"]
  D --> E["Runtime: aut or blraa before every use"]
```

What the ELF side still needed, as of the 2024 status talk: signed GOT and TLS support, the `__ptrauth` qualifier, RELRO and PLT GOT signing decisions, dynamic-loader support for shared libraries and lazy binding, and C library work on constructors, `atexit`, `setjmp`/`longjmp` and signals ([Korobeynikov](https://llvm.org/devmtg/2024-10/slides/techtalk/Korobeynikov-Adding-Pointer-Authentication-ABI-support.pdf)). The reference platform for the experimental `aarch64-linux-pauthtest` triple is a patched musl sysroot built with Access Softek's scripts; the Rust target page requires dynamic linking and Clang 22.1.0 or newer ([Rust](https://doc.rust-lang.org/nightly/rustc/platform-support/aarch64-unknown-linux-pauthtest.html)). See [[Linking and LTO]] and [[Executable Loading and Dynamic Linking]] for the relocation and loader machinery.

### The Operating System's Half

The compiler emits instructions; the kernel owns the keys.

- **Key lifetime.** Random keys per process at `exec`, shared across threads, kept across `fork`, and resettable with `prctl(PR_PAC_RESET_KEYS)` ([Linux docs](https://www.kernel.org/doc/html/latest/arch/arm64/pointer-authentication.html)). Like the stack canary in [[Stack Protector and Canaries]], keys inherited across `fork` let a forking server's children share signatures, so a crash in one child is a cheap guess for the next.
- **Discovery.** `HWCAP_PACA` and `HWCAP_PACG` advertise address and generic authentication.
- **The kernel itself.** With `ARM64_PTR_AUTH_KERNEL`, Linux is "compiled with HINT space pointer authentication instructions protecting function returns" and still runs on hardware without PAC.
- **Virtual machines.** KVM exposes PAC to a guest only when each vCPU is created with the ptrauth flags, and otherwise hides the key registers.

Apple goes further in hardware: Cai et al. found "several hardware-based diversifiers", undocumented, which keep pointers signed in one domain (user, kernel, a particular process) from verifying in another ([USENIX Security 2023](https://www.usenix.org/conference/usenixsecurity23/presentation/cai-zechao)); Project Zero's 2019 attempts to forge kernel PACs from user space or across keys all failed for that reason ([Azad](https://projectzero.google/2019/02/examining-pointer-authentication-on.html)).

### Attacks - Gadgets, Brute Force and PACMAN

| Attack | How | What stopped or limited it |
|---|---|---|
| **Signing gadgets** (iOS 12, 2019) | Find kernel code that signs a pointer the attacker controls (a `PACIZA` in `sysctl_unregister_oid()` reached through a kext's stop routine), then bootstrap full A-key forgery | Apple scrubbed gadgets; this is why compilers avoid sign-after-auth patterns |
| **Brute force** | Guess the PAC; without FPAC, failed guesses need not crash | About 16 million guesses for ~24 bits, estimated at 15 minutes on iOS 12 ([Azad](https://projectzero.google/2019/02/examining-pointer-authentication-on.html)); FPAC and crash-on-failure policies |
| **PACMAN** (ISCA 2022) | Put the `aut` and the use of its result on a mispredicted branch; a valid PAC produces a real speculative memory access or fetch that leaves a TLB or cache trace, an invalid one is silently squashed | 2.69 ms per guess, 2.94 minutes on average for a 16-bit PAC, 45 of 50 runs correct; demonstrated a kernel control-flow hijack on M1 macOS, using a bug in a test kernel extension ([PACMAN](https://par.nsf.gov/servlets/purl/10384338)) |
| **Substitution** | Swap one validly signed pointer for another with the same schema | Address and type discrimination |
| **Pointer leak and replay** | Read a signed pointer and write it back later at the same address | Not prevented by PAC alone; the stack-pointer modifier only helps for return addresses at different depths |

PACMAN's suggested defences are compiler-facing as much as hardware: fences or `isb` after `aut` to keep speculation from using the result (at a "significant performance cost"), extending invisible-speculation schemes to the TLB, and taint tracking that treats `aut` outputs as secret ([PACMAN](https://par.nsf.gov/servlets/purl/10384338)). See [[Spectre Mitigations in Compilers]] and [[Transient Execution Attacks and Mitigations]].

### What It Costs

*pac-ret is close to free; signing every pointer is not.*

| Scheme | Measurement | Overhead |
|---|---|---|
| Return-address signing (PARTS, simulated PAC cost on Cortex-A53) | nbench geometric mean | under 0.5% |
| Forward-edge code pointers (PARTS) | nbench | about 0% |
| Data pointer signing (PARTS) | nbench, all schemes on | 19.5% |
| PACBTI on Cortex-M85 (RunPBA, 2025) | CoreMark-Pro; BEEBS | 1.1%; 4.7%, worst case 28% (recursion) |

Sources: [PARTS](https://arxiv.org/pdf/1811.09189), [RunPBA](https://arxiv.org/pdf/2512.12729.pdf). PARTS had no PAC hardware: it replaced each PAC operation with four dependent `eor` instructions tuned to the estimated 4-cycle QARMA latency, about 6 to 8 cycles per sign or auth with the modifier setup. Treat its numbers as estimates.

Code size follows directly from the demo table: 8 bytes per non-leaf function for HINT-space pac-ret, 4 bytes with `retaa` on v8.3-only builds, 16 bytes with `+pc` on cores without PAuth_LR, plus checked-auth and tail-call sequences where the ABI signs more. Where BTI is on but unenforced, its instructions are NOPs that still cost a slot: "you will still pay a cycle count penalty on the NOP operation" ([Arm](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/enabling-pac-and-bti-on-aarch64)).

---

## ***Where It Is Now***

---

*As of December 2026: return-address signing is a routine default on Arm Linux and Android, full pointer signing is Apple's and slowly becoming everyone's, and the ELF ABI is still being designed in public.*

- **Distributions and platforms.** Fedora targeted `-mbranch-protection=standard` as the default RPM flag from Fedora 33 ([Fedora](https://www.fedoraproject.org/wiki/Changes/Aarch64_PointerAuthentication)). Ubuntu added an arm64 code-reuse mitigation to its package build flags through dpkg 1.22.0ubuntu1, but the request for GCC itself to default to `-mbranch-protection=standard` is still marked New and High priority ([Launchpad #2040321](https://bugs.launchpad.net/bugs/2040321)). Arm describes major distributions as generally enabling PAC and BTI for their AArch64 packages ([Arm](https://developer.arm.com/community/arm-community-blogs/b/operating-systems-blog/posts/arm-security-features-for-linux-system-administrators)). Android and Chromium have shipped PAC since 2022, and Arm recommends `-mbranch-protection=standard` for NDK code ([Arm](https://developer.arm.com/community/arm-community-blogs/b/operating-systems-blog/posts/control-flow-integrity)).
- **Apple.** arm64e signs return addresses, function pointers, vtables and Objective-C metadata in Apple's own code. Third-party apps opt in through Xcode's Enhanced Security capability, which also enables typed allocators, zero-initialized stack variables, libc++ hardening and, on A19 and M5 hardware, memory tagging; a further `arm64e.x1` slice adds hardware-checked pointer-arithmetic overflow ([Apple](https://developer.apple.com/documentation/xcode/enabling-enhanced-security-for-your-app.md)). See [[Hardened Allocators and Type Isolation]] and [[Hardware Memory Safety]].
- **Upstream Clang and LLVM.** Clang 21 added `__ptrauth` and Objective-C signing of `isa`, `super`, method lists, `class_ro_t` and `SEL` ivars, and deprecated `__has_feature(ptrauth_*)` in favour of the `__PTRAUTH__` macro ([Clang 21 notes](https://releases.llvm.org/21.1.0/tools/clang/docs/ReleaseNotes.html)). The experimental `aarch64-linux-pauthtest` target and `ptrauth.h` are upstream ([Smith, FOSDEM, January 31, 2026](https://archive.fosdem.org/2026/events/attachments/PACVA3-pauthabi-baremetal/slides/266952/fosdem202_z2tuja4.pdf)).
- **The ELF ABI.** At EuroLLVM (April 22, 2026) the roundtable said the "test" in pauthtest was meant to discourage production use but "the implementation has stabilised", and that a Linux signing schema needs its own RFC; a weekly PAuth ABI call runs Mondays ([notes](https://discourse.llvm.org/t/eurollvm-2026-pauthabi-roundtable-meeting-notes/90640)). Peter Smith's July 17, 2026 RFC proposes `-mpauthabi-profile=none|custom|platform`, with bare-metal modifiers such as `+strict+relro+noakey+v2` and an ELF marking that records a platform ID and a 64-bit version ([RFC](https://discourse.llvm.org/t/rfc-aarch64-full-support-for-elf-pointer-authentication-abi-pauthabi/91333)). His bare-metal proof of concept runs C and C++ with signed globals and vtables on QEMU, but with keys "hardwired to test values" and no exceptions or RTTI ([FOSDEM](https://archive.fosdem.org/2026/events/attachments/PACVA3-pauthabi-baremetal/slides/266952/fosdem202_z2tuja4.pdf)). No public ELF platform has committed to an ABI yet.
- **Rust.** `-Z branch-protection` gives pac-ret; the Tier 3 `aarch64-unknown-linux-pauthtest` target adds signed `extern "C"` function pointers, signed init/fini entries and, behind `-Z ptrauth-elf-got`, a signed GOT. `core`, `alloc` and `std` build and pass their tests; C++ interop (vtables, member function pointers) and configurable schemas are missing ([Rust](https://doc.rust-lang.org/nightly/rustc/platform-support/aarch64-unknown-linux-pauthtest.html)). An accepted 2026 project goal plans C interop, then C++ interop, then a PAC ABI for native Rust ([Rust goals](https://goals.rust-lang.org/2026/aarch64_pointer_authentication_pauthtest.html)).
- **Hardware.** FEAT_PAuth_LR (`pac-ret+pc`) is supported in LLVM and libunwind; FPAC, which makes a failed `aut` trap at once and removes the need for checked sequences, is optional.

---

## ***Trade-offs & Open Problems***

---

*PAC buys cheap, deployable integrity for pointers at the price of short signatures, ABI breaks for anything beyond return addresses, and a constant fight against oracles.*

- **Signature width versus address space.** Bigger virtual address spaces and TBI tags shrink the PAC. A 7-bit Linux user-space PAC is a speed bump against an attacker who can retry without consequence; it only works where a failure kills the process and restarting is not free.
- **Fork and key sharing.** Keys persist across `fork`, so pre-forking servers give an attacker many tries against the same key. `PR_PAC_RESET_KEYS` exists but only helps code that doesn't need to share signed pointers with its parent.
- **Diversity versus compatibility.** Discriminator 0 on C function pointers keeps C's freedom to cast and compare function pointers, at the cost of substitution. Type discrimination breaks code that casts between function types; address discrimination breaks `memcpy` of structs and makes types non-trivially copyable.
- **ABI break.** arm64e and pauthtest code can't be linked with unsigned code where signed pointers cross the boundary. Every change to the signing schema is an ABI break ([FOSDEM](https://archive.fosdem.org/2026/events/attachments/PACVA3-pauthabi-baremetal/slides/266952/fosdem202_z2tuja4.pdf)), which is why the ELF side is moving slowly and why profiles are being debated.
- **Oracles in the compiler and the runtime.** Every `sign` of a value that came from memory, every resign, every tail call is a potential oracle. LLVM's checked sequences and BOLT's scanner are partial answers; hand-written assembly, JITs (which must sign the code pointers they emit; see [[JIT Code Memory Protection]]) and runtime code such as `setjmp`/`longjmp` and signal frames are recurring weak points.
- **Speculation.** PACMAN shows that "check then use" leaks through microarchitectural state. Fencing every `aut` would cost too much, and the hardware fix belongs to the core designers.
- **Data pointers.** Signing all data pointers cost about 19.5% in PARTS; arm64e signs only chosen ones. Which data pointers are worth signing is a policy question per codebase, now exposed to developers through `__ptrauth`.
- **Coverage is not memory safety.** PAC protects pointers, not the data they point to, and not against reading or replaying valid signed pointers. It pairs with [[Hardware Memory Safety|memory tagging]], [[Sanitizers]] and bounds-checked code; [[Code-Pointer Integrity and SafeStack]] covers a software approach to the same goal.

---

## ***Resources***

---

*Architecture and design first, then compiler and ABI documents, then OS documentation, then attacks and measurements, then the 2026 state of the work.*

**Architecture and design**

- Arm, [Armv8-A architecture: 2016 additions](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/armv8-a-architecture-2016-additions) (October 2016): the announcement, QARMA.
- Qualcomm, [Pointer Authentication on ARMv8.3 (whitepaper, January 2017)](https://qualcomm.com/documents/whitepaper-pointer-authentication-armv83).
- [PACIASPPC](https://www.scs.stanford.edu/~zyedidia/arm64/paciasppc.html): FEAT_PAuth_LR instruction reference (Arm ARM extract).

**Compilers and ABI**

- Clang, [Pointer Authentication](https://clang.llvm.org/docs/PointerAuthentication.html): the arm64e model, schemas, `__ptrauth`, oracles. The single best document on the subject.
- LLVM, [Pointer Authentication](https://llvm.org/docs/PointerAuth.html): IR intrinsics, operand bundles, `ptrauth` constants, relocations.
- [Clang 21.1.0 release notes](https://releases.llvm.org/21.1.0/tools/clang/docs/ReleaseNotes.html): `__ptrauth` and Objective-C signing.
- Jiong Wang, [Return address protection on AArch64 (GCC patch, January 2017)](https://gcc.gnu.org/ml/gcc-patches/2017-01/msg00376.html); [-mbranch-protection patch (November 2018)](https://gcc.gnu.org/pipermail/gcc-patches/2018-November/509784.html).
- Ahmed Bougacha, [Lower auth/resign into checked sequence (LLVM PR #79024)](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240318/1324250.html).
- [Move emission of LR checks in tail calls to AsmPrinter (LLVM #110705)](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20241111/1500693.html).
- [D101920 discussion on PACI*SP as implicit landing pads](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20230109/1116239.html).
- [FEAT_PAuthLR assembler support](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20231218/1265442.html) and [libunwind PR #112171](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20241014/631337.html).
- [BOLT Binary Analysis docs](https://llvm.googlesource.com/llvm-project/+show/ba767d0bbbde4107700ff66ecfd97eb75d85a35d/bolt/docs/BinaryAnalysis.md): the pac-ret gadget scanner.
- Arm, [PAuth ABI extension to ELF (pauthabielf64)](https://github.com/ARM-software/abi-aa/blob/main/pauthabielf64/pauthabielf64.rst).
- Anton Korobeynikov, [Adding Pointer Authentication ABI support (LLVM Dev Meeting 2024)](https://llvm.org/devmtg/2024-10/slides/techtalk/Korobeynikov-Adding-Pointer-Authentication-ABI-support.pdf).
- Apple, [Enabling enhanced security for your app](https://developer.apple.com/documentation/xcode/enabling-enhanced-security-for-your-app.md).

**Operating systems and distributions**

- Linux, [Pointer authentication in AArch64 Linux](https://www.kernel.org/doc/html/latest/arch/arm64/pointer-authentication.html).
- [arm64 updates for 5.7](https://lore.kernel.org/lkml/20200331151131.GA17516@mbp/t/): in-kernel PAC.
- Arm, [Arm security features for Linux system administrators](https://developer.arm.com/community/arm-community-blogs/b/operating-systems-blog/posts/arm-security-features-for-linux-system-administrators); Bill Roberts, [Enabling PAC and BTI on AArch64 (November 2024)](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/enabling-pac-and-bti-on-aarch64); [Control flow integrity (Android, Chromium)](https://developer.arm.com/community/arm-community-blogs/b/operating-systems-blog/posts/control-flow-integrity).
- [Fedora change: Aarch64 Pointer Authentication & Branch Target Enablement](https://www.fedoraproject.org/wiki/Changes/Aarch64_PointerAuthentication); [Ubuntu Launchpad #2040321](https://bugs.launchpad.net/bugs/2040321).

**Attacks and measurements**

- Brandon Azad, [Examining Pointer Authentication on the iPhone XS (Project Zero, February 2019)](https://projectzero.google/2019/02/examining-pointer-authentication-on.html).
- Ravichandran, Na, Lang, Yan, [PACMAN: Attacking ARM Pointer Authentication with Speculative Execution (ISCA 2022)](https://par.nsf.gov/servlets/purl/10384338).
- Cai et al., [Demystifying Pointer Authentication on Apple M1 (USENIX Security 2023)](https://www.usenix.org/conference/usenixsecurity23/presentation/cai-zechao).
- Liljestrand et al., [PAC it up: Towards Pointer Integrity using ARM Pointer Authentication (PARTS, USENIX Security 2019)](https://arxiv.org/abs/1811.09189).
- Cirne et al., [RunPBA: Runtime attestation for microcontrollers with PACBTI](https://arxiv.org/pdf/2512.12729.pdf): Cortex-M85 overheads.

**2026 state**

- Peter Smith, [Experimenting with the AArch64 PAuth ABI on bare-metal (FOSDEM 2026)](https://archive.fosdem.org/2026/events/attachments/PACVA3-pauthabi-baremetal/slides/266952/fosdem202_z2tuja4.pdf).
- [EuroLLVM 2026 PAuthABI roundtable notes](https://discourse.llvm.org/t/eurollvm-2026-pauthabi-roundtable-meeting-notes/90640); [RFC: Full support for ELF PAuthABI (July 2026)](https://discourse.llvm.org/t/rfc-aarch64-full-support-for-elf-pointer-authentication-abi-pauthabi/91333).
- Rust, [aarch64-unknown-linux-pauthtest](https://doc.rust-lang.org/nightly/rustc/platform-support/aarch64-unknown-linux-pauthtest.html) and [2026 project goal](https://goals.rust-lang.org/2026/aarch64_pointer_authentication_pauthtest.html).

---

## ***Related Notes***

---

*The neighbouring defences, the ABI and toolchain pieces PAC changes, and the attacks it has to survive.*

- [[Stack Protector and Canaries]]: the older return-address defence, and the same fork problem with shared secrets.
- [[Control-Flow Integrity and Shadow Stacks]]: BTI, Clang CFI, kCFI, CET and shadow stacks as the alternatives and complements.
- [[Code-Pointer Integrity and SafeStack]]: protecting code pointers by isolation instead of signatures.
- [[Calling Conventions and ABIs]]: frame records and why arm64e is a separate ABI.
- [[Stack Frame Layout and Slot Coloring]]: where the signed return address sits in the frame.
- [[Stack Unwinding and Exception Tables]]: `.cfi_negate_ra_state` and unwinding signed return addresses.
- [[Linking and LTO]] and [[Executable Loading and Dynamic Linking]]: authenticated relocations and load-time signing.
- [[Virtual and Interface Dispatch]]: the vtable pointers and slots arm64e signs.
- [[Spectre Mitigations in Compilers]] and [[Transient Execution Attacks and Mitigations]]: the speculative side channels behind PACMAN.
- [[JIT Code Memory Protection]]: JITs that must emit signed pointers and keep their write routines unreachable.
- [[Hardened Allocators and Type Isolation]]: Apple's typed allocator, which tracks signed-pointer granules.
- [[Software Fault Isolation]]: Cage uses PAC to stop pointer reuse across Wasm instances.
- [[Hardware Memory Safety]] and [[Kernel Security Hardening]]: memory tagging and the kernel's own use of PAC.
- [[Sanitizers]]: finding the memory bugs that PAC only makes harder to exploit.
- [[LLVM]]: where the intrinsics and lowering live.
