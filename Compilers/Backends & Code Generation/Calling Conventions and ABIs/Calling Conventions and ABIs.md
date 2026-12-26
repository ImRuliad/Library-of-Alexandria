---
tags:
  - compilers
  - calling-conventions
  - abi
  - backends
  - x86-64
  - aarch64
  - risc-v
  - llvm
  - swift
  - rust
  - cpp
status: complete
sources:
  - https://www.ucw.cz/~hubicka/papers/abi/node10.html
  - https://learn.microsoft.com/en-us/cpp/build/x64-calling-convention
  - https://student.cs.uwaterloo.ca/~cs452/docs/rpi4b/aapcs64.pdf
  - https://docs.riscv.org/reference/abi/v1.0/riscv-cc-procedure-calling-convention.html
  - https://docs.riscv.org/reference/abi/v1.0/status.html
  - https://itanium-cxx-abi.github.io/cxx-abi/abi.html
  - https://eli.thegreenplace.net/2011/09/06/stack-frame-layout-on-x86-64
  - https://devblogs.microsoft.com/oldnewthing/20040102-00/?p=41213
  - https://www.intel.com/content/dam/develop/external/us/en/documents/vectorcall-regcall-demystified.pdf
  - https://clang.llvm.org/doxygen/classclang_1_1CodeGen_1_1ABIArgInfo.html
  - https://discourse.llvm.org/t/rfc-an-abi-lowering-library-for-llvm/84495
  - https://discourse.llvm.org/t/llvm-abi-library-support-for-aarch64/91777
  - https://libcxx.llvm.org/DesignDocs/UniquePtrTrivialAbi.html
  - https://lists.llvm.org/pipermail/cfe-dev/2016-March/047664.html
  - https://fuchsia.googlesource.com/third_party/swift/+/refs/tags/autoclosure-dragon/docs/CallingConvention.rst
  - https://swift.org/blog/abi-stability-and-more/
  - https://swift.org/blog/library-evolution/
  - https://go.googlesource.com/proposal/+/master/design/40724-register-calling.md
  - https://go.dev/blog/go1.17
  - https://llvm.googlesource.com/llvm-project/+/c166a43c6e6157b1309ea757324cc0a71c078e66
  - https://lore.kernel.org/20230811151847.1594958-1-elver@google.com/
  - https://lwn.net/Articles/1010905
  - https://github.com/rust-lang/rfcs/pull/3470
  - https://gitlab.com/x86-psABIs/x86-64-ABI/-/merge_requests/44
  - https://gcc.gnu.org/pipermail/gcc/2023-July/242154.html
  - https://learn.microsoft.com/en-us/windows/arm/arm64ec-abi
  - https://blogs.windows.com/windowsdeveloper/2021/06/28/announcing-Arm64ec-building-native-and-interoperable-apps-for-windows-11-on-Arm/
  - https://releases.llvm.org/23.1.0/tools/clang/docs/ReleaseNotes.html
  - https://blog.nelhage.com/post/cpython-tail-call/
  - https://developer.apple.com/tutorials/data/documentation/xcode/writing-arm64-code-for-apple-platforms.md
  - https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20240603/584479.html
  - https://lists.llvm.org/pipermail/llvm-bugs/2026-January/137242.html
  - https://lists.infradead.org/pipermail/linux-riscv/2022-July/017350.html
  - https://www.tenable.com/cve/CVE-2024-0151
created: 2026-11-29
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What an ABI Pins Down|What an ABI Pins Down]]
    - [[#Caller-Saved and Callee-Saved Registers|Caller-Saved and Callee-Saved Registers]]
    - [[#Four Ways to Pass an Aggregate|Four Ways to Pass an Aggregate]]
    - [[#Who Owns the Argument|Who Owns the Argument]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#System V x86-64 - Classifying Eightbytes|System V x86-64 - Classifying Eightbytes]]
    - [[#Windows x64 - Four Slots and Power-of-Two Sizes|Windows x64 - Four Slots and Power-of-Two Sizes]]
    - [[#AArch64 and RISC-V|AArch64 and RISC-V]]
    - [[#One Struct, Four ABIs - Measured|One Struct, Four ABIs - Measured]]
    - [[#Who Lowers the ABI in LLVM|Who Lowers the ABI in LLVM]]
    - [[#C++ - Non-Trivial Types and trivial_abi|C++ - Non-Trivial Types and trivial_abi]]
    - [[#Custom Conventions - preserve_most, preserve_none, swiftcc|Custom Conventions - preserve_most, preserve_none, swiftcc]]
    - [[#Language ABIs - Swift Resilience, Rust, Go|Language ABIs - Swift Resilience, Rust, Go]]
    - [[#Bridging Two ABIs - Arm64EC Thunks|Bridging Two ABIs - Arm64EC Thunks]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A calling convention is the contract two separately compiled functions follow at a call: where arguments and results go, which registers survive, and how the stack looks. It is part of the ABI, the binary-level agreement that lets object files from different compilers, languages and years link and run together. Getting it wrong does not fail to compile; it silently corrupts data.*

- **The contract.** Each platform's ABI document fixes argument registers, return registers, which registers the callee must preserve, stack alignment, and how structs are split across registers or passed in memory. x86-64 Linux passes the first six integer arguments in `rdi, rsi, rdx, rcx, r8, r9` ([psABI](https://www.ucw.cz/~hubicka/papers/abi/node10.html)); Windows x64 uses `rcx, rdx, r8, r9` and reserves 32 bytes of "shadow store" on every call ([Microsoft](https://learn.microsoft.com/en-us/cpp/build/x64-calling-convention)).
- **Structs are the hard part.** System V classifies each 8-byte chunk of a struct as INTEGER, SSE or MEMORY and passes anything over 16 bytes in memory; Windows x64 passes only structs of exactly 1, 2, 4 or 8 bytes in a register and everything else "as a pointer to memory allocated by the caller"; AArch64 passes up to four same-type floats in vector registers (an HFA); RISC-V passes up to two pointers' worth in registers.
- **Measured here (Clang 18, `-O2`):** a `struct {int64 x, y}` comes back in `rax:rdx` on Linux x86-64 and in `x0:x1` on AArch64, but through a hidden pointer on Windows x64; a 24-byte struct goes through memory on all four targets tested.
- **LLVM does not know your C ABI.** The frontend must lower structs into the right scalars, `sret`, `byval` and extension attributes before LLVM sees them; Clang does this in per-target code, and every other frontend that wants C interop has had to copy it ([Popov RFC, 2025](https://discourse.llvm.org/t/rfc-an-abi-lowering-library-for-llvm/84495)).
- **Custom conventions are a performance tool.** `preserve_most` makes rarely called slow paths cheap for their callers; `preserve_none` plus guaranteed tail calls power CPython 3.14's new interpreter, first reported as about 10% faster and later revised to roughly 1–5% against a fair baseline ([LWN](https://lwn.net/Articles/1010905); [Elhage](https://blog.nelhage.com/post/cpython-tail-call/)); Go's switch from stack to register arguments gave "about a 5% performance improvement" ([Go 1.17](https://go.dev/blog/go1.17)).
- **As of November 2026:** LLVM's shared ABI lowering library handles the C convention for BPF and non-Windows x86-64 and is gaining AArch64 behind `-fexperimental-abi-lowering` ([Kaylor, Sep to Nov 2026](https://discourse.llvm.org/t/llvm-abi-library-support-for-aarch64/91777)); Rust's stable `crabi` RFC is still open; Swift has kept a stable ABI on Apple platforms since Swift 5 (2019); Intel APX's 16 new registers are caller-saved so that old binaries stay correct.

## ***The Problem***
---
*Separate compilation means a caller and callee are compiled without seeing each other's code. They can only interoperate if both follow the same rules for every bit that crosses the call, and those rules have to stay fixed for decades because old binaries keep running.*

Consider `long f(struct P p)` compiled into a shared library in 2015 and called from a program built today with a different compiler. Neither compiler sees the other's output. They agree only because both read the same document: the platform's psABI (processor-specific ABI). If one thinks `p` arrives in two registers and the other expects a pointer to it, the program does not fail to link. It reads garbage.

This shapes compilers in three ways.

- **It constrains optimization.** Inside one function, the compiler chooses freely. At an external call, it must put values exactly where the ABI says, spill registers the ABI calls volatile, and keep the stack aligned. [[Register Allocation]] sees these as *pre-colored* registers; inlining and [[Linking and LTO|LTO]] help precisely because they remove calls that would otherwise cross the contract.
- **It is surprisingly intricate.** "Pass a struct" depends on its size, field types, alignment, whether C++ thinks it is trivially copyable, and which platform you are on. Nikita Popov's 2025 RFC lists traps such as "Do you think `__int128` and `_BitInt(128)` have the same ABI? Think again" ([RFC](https://discourse.llvm.org/t/rfc-an-abi-lowering-library-for-llvm/84495)).
- **It freezes design choices.** A convention cannot be improved without breaking every existing binary. When Intel added 16 general-purpose registers in APX, they had to be caller-saved, because `setjmp` buffers and context structures already in the field cannot grow ([Matz, gcc list, 2023](https://gcc.gnu.org/pipermail/gcc/2023-July/242154.html)).

Languages that want something better (Swift's error register, Go's register arguments, JITs that scalarize value objects) end up running two conventions side by side and paying for thunks between them.

## ***Foundations***
---
*Four ideas carry the whole topic: the list of things an ABI fixes, the split between registers a callee may clobber and registers it must preserve, the handful of ways an aggregate can cross a call, and the question of who owns, copies and destroys an argument.*

### What an ABI Pins Down

| Layer | What it fixes | Example |
|---|---|---|
| **Calling convention** | Argument and return locations, preserved registers, stack alignment, who pops arguments, varargs protocol | SysV x86-64: `%al` holds an upper bound on vector registers used by a varargs call ([psABI](https://www.ucw.cz/~hubicka/papers/abi/node10.html)) |
| **Data layout** | Size and alignment of each type, struct padding, bitfield packing, `bool` and enum representation | `long` is 64 bits on Linux x86-64 (LP64) but 32 bits on Windows x64 (LLP64) |
| **Stack frame rules** | Red zone, shadow space, frame pointer, unwind tables | SysV leaf functions may use the 128 bytes below `rsp`; Windows has "no concept of red zone whatsoever" ([Bendersky](https://eli.thegreenplace.net/2011/09/06/stack-frame-layout-on-x86-64)); frames over a page call `__chkstk` or probe inline ([[Dynamic Stack Allocation and Stack Probes]]) |
| **Language layer** | Name mangling, vtable layout, exception handling, RTTI, `this` passing | The Itanium C++ ABI, used by GCC and Clang on most non-Windows targets ([Itanium C++ ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html)) |
| **System layer** | Object file format, relocations, TLS, dynamic linking, system call convention | ELF psABI relocation types (see [[Linking and LTO]]) and the kernel's own register convention (see [[System Calls and the User-Kernel Boundary]]) |

The *calling convention* is the first row; this note is mostly about it. *ABI* in everyday use means the whole table: an "ABI break" can come from a changed struct layout just as easily as from a changed register.

### Caller-Saved and Callee-Saved Registers

Every register is either:

- **Caller-saved (volatile, call-clobbered).** The callee may overwrite it. If the caller needs the value after the call, the caller saves it.
- **Callee-saved (nonvolatile, call-preserved).** The callee must return it unchanged. If the callee wants to use it, the callee saves and restores it in its prologue and epilogue.

The split is a bet on typical code. Values live across calls want callee-saved registers (one save per function, not per call); short-lived temporaries and arguments want caller-saved ones (leaf functions save nothing). The platforms divide the same hardware differently:

| Platform | Callee-saved GPRs | Callee-saved vector | Source |
|---|---|---|---|
| SysV x86-64 | `rbx, rbp, r12–r15` | none | [psABI](https://www.ucw.cz/~hubicka/papers/abi/node10.html) |
| Windows x64 | `rbx, rbp, rdi, rsi, rsp, r12–r15` | `xmm6–xmm15` | [Microsoft](https://learn.microsoft.com/en-us/cpp/build/x64-calling-convention) |
| AArch64 (AAPCS64) | `x19–x29`, `sp` | low 64 bits of `v8–v15` | [AAPCS64 2022Q1](https://student.cs.uwaterloo.ca/~cs452/docs/rpi4b/aapcs64.pdf) |

A rough cost model shows why the split matters. If a value is live across $k$ calls in a function called once:

$$
\text{cost}_{\text{caller-saved}} \approx 2k \quad\text{(save and reload around each call)}, \qquad \text{cost}_{\text{callee-saved}} \approx 2 \quad\text{(one push, one pop)}
$$

*In plain English: a value that lives across a loop full of calls wants a callee-saved register, and the allocator will pick one if the convention offers enough of them. A function with no calls wants caller-saved registers, because using them costs nothing.* This is also why changing the split for one hot call (the custom conventions below) can delete whole prologues.

### Four Ways to Pass an Aggregate

| Strategy | What happens | Typical rule |
|---|---|---|
| **In registers, field by field or chunk by chunk** | The struct is split into register-sized pieces | SysV up to 16 bytes; AArch64 HFAs of up to four floats; RISC-V up to $2 \times \text{XLEN}$ |
| **By value on the stack** | Caller copies the bytes into the outgoing argument area | SysV MEMORY-class arguments (LLVM's `byval`) |
| **By hidden reference** | Caller makes a copy in its own frame and passes a pointer to it | Windows x64 for sizes other than 1/2/4/8 bytes; AArch64 and RISC-V for large composites |
| **By hidden return pointer** | For results: caller allocates space and passes its address as an extra first argument (`sret`) | All four ABIs below, for large returns |

The hidden return pointer assumes the caller knows the result's size before the call; what languages do when it doesn't, and how copy elision builds straight into that slot, is in [[Unsized Return Values and In-Place Initialization]].

The hidden-reference and on-stack strategies look similar but differ in who can see the copy: a pointer argument means the callee's parameter lives in the caller's frame, which matters for C++ destructors and for [[Escape Analysis]].

### Who Owns the Argument

An argument passed by value is a new object. Somebody constructs it, and somebody destroys it.

- **C structs** are bags of bytes. Copying is `memcpy`, destruction is nothing, so they can go in registers.
- **C++ types with a non-trivial copy or move constructor or destructor** cannot be copied by bits. The Itanium C++ ABI says a type "non-trivial for the purposes of calls" is passed by having the caller allocate a temporary and pass its address, and the callee uses that address as the parameter ([Itanium C++ ABI §3.1.2.3](https://itanium-cxx-abi.github.io/cxx-abi/abi.html)). The caller then destroys it after the call.
- **Languages with ownership** (Swift, Rust) also decide whether a parameter is *borrowed* (`guaranteed` in Swift's terms) or *consumed* (`owned`), which decides who releases it ([Swift calling convention notes](https://fuchsia.googlesource.com/third_party/swift/+/refs/tags/autoclosure-dragon/docs/CallingConvention.rst)). See [[Linear and Uniqueness Types]] and [[Reference Counting and Reuse]].

## ***How We Got Here***
---
*Calling conventions began as per-compiler habits on register-starved 16-bit machines, multiplied on 32-bit x86, and were consolidated in the 2000s into one register-based psABI per 64-bit platform. Since then the action has moved to custom conventions inside one language and to shared tooling for implementing the old ones correctly.*

```mermaid
timeline
    title Calling conventions and ABIs
    1980s : 16-bit cdecl (caller pops) vs Pascal (callee pops)
          : Win16 exports Pascal convention to save bytes per call
    1990s : 32-bit x86 zoo - cdecl, stdcall, fastcall, thiscall
    2000-2003 : AMD64 System V psABI drafted (Hubicka et al.)
              : Windows x64 designs its own four-slot convention
    2010s : AAPCS64 for AArch64, RISC-V psABI drafts
    2013 : vectorcall and regcall pass vectors in registers
    2016 : swiftcc proposed for LLVM (context and error registers)
    2019 : Swift 5 ABI stable on Apple platforms
    2021 : Go 1.17 register ABI (about 5% faster)
         : Arm64EC announced for Windows 11 on Arm
    2022 : RISC-V psABI 1.0 public review
    2023 : APX extended registers declared caller-saved
    2024 : preserve_none lands in LLVM (x86-64, then AArch64)
    2025 : CPython 3.14 tail-call interpreter
         : LLVM ABI lowering library RFC
    2026 : LLVM ABI library grows AArch64 support
```

| Era | What changed | Why it mattered |
|---|---|---|
| **16-bit (1980s)** | C pushed arguments right to left and let the caller pop them, because varargs needs a fixed first parameter; Pascal pushed left to right and had the callee pop | Callee cleanup saved "three bytes per call site" at a cost of two per function, so "nearly all Win16 functions are exported as Pascal calling convention" ([Raymond Chen, 2004](https://devblogs.microsoft.com/oldnewthing/20040102-00/?p=41213)) |
| **32-bit x86 (1990s)** | `cdecl`, `stdcall` (callee pops, Win32 API), `fastcall` (first arguments in `ecx`/`edx`), `thiscall` | With eight GPRs, most arguments still went through memory; every mismatch was a crash |
| **AMD64 (2000–2003)** | One register convention for all Unix-likes: six integer and eight SSE argument registers, struct classification by eightbyte, red zone ([psABI, 2003 edition](https://www.ucw.cz/~hubicka/papers/abi/node10.html)) | First mainstream ABI to pass small structs in registers by a precise algorithm |
| **Windows x64 (2000s)** | Separate, simpler design: four positional slots shared by integer and float arguments, 32-byte shadow store, power-of-two struct rule ([Microsoft](https://learn.microsoft.com/en-us/cpp/build/x64-calling-convention)) | Easier varargs and debugging; worse for small structs |
| **AArch64, RISC-V (2010s)** | Eight integer and eight vector argument registers; homogeneous float aggregates; RISC-V's two-XLEN aggregate rule, with psABI 1.0 put to public review in July 2022 ([RISC-V review](https://lists.infradead.org/pipermail/linux-riscv/2022-July/017350.html); [AAPCS64](https://student.cs.uwaterloo.ca/~cs452/docs/rpi4b/aapcs64.pdf); [RISC-V](https://docs.riscv.org/reference/abi/v1.0/riscv-cc-procedure-calling-convention.html)) | More registers, cleaner rules learned from x86-64 |
| **Vector conventions (2013)** | MSVC `__vectorcall` and Intel `__regcall` pass vector arguments in XMM registers rather than memory ([Intel](https://www.intel.com/content/dam/develop/external/us/en/documents/vectorcall-regcall-demystified.pdf)) | SIMD math libraries stop bouncing through the stack |
| **Language conventions (2016–2021)** | Swift's `swiftcc` with out-of-band context and error registers ([McCall, 2016](https://lists.llvm.org/pipermail/cfe-dev/2016-March/047664.html)); Go's ABIInternal ([Clements, 2020](https://go.googlesource.com/proposal/+/master/design/40724-register-calling.md)) | Languages stop being limited by C's choices for their internal calls |
| **Performance conventions (2024–2025)** | `preserve_none` and `musttail` let interpreters dispatch by tail call with no register saves ([LLVM commit](https://llvm.googlesource.com/llvm-project/+/c166a43c6e6157b1309ea757324cc0a71c078e66); [LWN](https://lwn.net/Articles/1010905)) | The calling convention becomes a tuning knob, not just a contract |
| **Shared lowering (2025–2026)** | An ABI lowering library inside LLVM so frontends stop re-implementing Clang's per-target code ([RFC](https://discourse.llvm.org/t/rfc-an-abi-lowering-library-for-llvm/84495)) | Fewer silent C-interop miscompiles in Rust, Swift, Zig and others |

## ***How It Works***
---
*Each platform's rules are a small algorithm over the argument's type. The backend implements the register assignment, but the frontend must first decide, per argument, whether it travels as scalars, as a byte copy, or by pointer, and must encode that decision in the IR.*

### System V x86-64 - Classifying Eightbytes

The psABI splits each argument into 8-byte chunks ("eightbytes") and gives each a class ([psABI](https://www.ucw.cz/~hubicka/papers/abi/node10.html)):

| Class | Meaning | Registers |
|---|---|---|
| **INTEGER** | "integral types that fit into one of the general purpose registers" | `rdi, rsi, rdx, rcx, r8, r9`; return in `rax, rdx` |
| **SSE** | Fits in a vector register | `xmm0–xmm7`; return in `xmm0, xmm1` |
| **SSEUP / X87 / X87UP** | Upper halves of vectors, `long double` | |
| **NO_CLASS** | Padding and empty structs | none |
| **MEMORY** | "passed and returned in memory via the stack" | stack; returns use a hidden pointer in `rdi` |

```mermaid
flowchart TD
    A[Argument type] --> B{Larger than 16 bytes,<br/>non-trivial C++ type,<br/>or unaligned field?}
    B -- yes --> M[MEMORY]
    B -- no --> C[Classify each field,<br/>merge per eightbyte]
    C --> D{Merge rules}
    D -->|any MEMORY| M
    D -->|any INTEGER| I[INTEGER]
    D -->|X87 mixed with others| M
    D -->|otherwise| S[SSE]
    I --> R{Enough free<br/>registers of each class?}
    S --> R
    R -- yes --> REG[Pass in GPRs / XMMs]
    R -- no --> M
```

The merge rules, applied to every field that overlaps an eightbyte: equal classes stay; NO_CLASS yields to the other; MEMORY wins over everything; "If one of the classes is INTEGER, the result is the INTEGER"; anything x87 mixed with another class becomes MEMORY; otherwise SSE. If any eightbyte ends up MEMORY, the whole argument goes in memory ([psABI](https://www.ucw.cz/~hubicka/papers/abi/node10.html)).

Worked examples:

| C type | Eightbyte classes | Passed in |
|---|---|---|
| `struct { long x, y; }` | INTEGER, INTEGER | `rdi`, `rsi` |
| `struct { double d; long i; }` | SSE, INTEGER | `xmm0`, `rdi` |
| `struct { float a, b, c, d; }` | SSE, SSE (two floats per eightbyte) | `xmm0`, `xmm1`, each packing two floats |
| `struct { long x, y, z; }` | larger than 16 bytes | MEMORY: copied onto the stack |

For returns, a MEMORY result is written through a pointer the caller passes in `rdi`, and "On return %rax will contain the address that has been passed in by the caller in %rdi" ([psABI](https://www.ucw.cz/~hubicka/papers/abi/node10.html)).

### Windows x64 - Four Slots and Power-of-Two Sizes

Microsoft chose a positional scheme: argument *n* uses slot *n*, whatever its type. Integers in the first four positions go in `rcx, rdx, r8, r9`; floats in those positions go in `xmm0–xmm3` "depending on position" ([Microsoft](https://learn.microsoft.com/en-us/cpp/build/x64-calling-convention)). The other rules:

- **Structs:** "Structs and unions of size 8, 16, 32, or 64 bits ... are passed as if they were integers of the same size. Structs or unions of other sizes are passed as a pointer to memory allocated by the caller." A 16-byte struct always goes by pointer, and so does a 12-byte one.
- **Shadow store:** "The caller must always allocate sufficient space to store four register parameters, even if the callee doesn't take that many parameters": 32 bytes on every call, which the callee may use to spill its register arguments.
- **Returns:** up to 64 bits in `rax` (floats and vectors in `xmm0`); otherwise the caller passes a pointer as the first argument (`rcx`) and the callee returns that pointer in `rax`.
- **Stack:** 16-byte aligned outside prologs and epilogs; no red zone.

The positional design makes varargs simple (a float in slot 2 can also be copied to `rdx`) and makes spilled arguments sit in a predictable place for debuggers. Its cost is that small multi-field structs, common in C++ and Rust, go through memory.

### AArch64 and RISC-V

Both newer ABIs keep separate integer and float register sequences, like System V, with eight of each.

- **AAPCS64.** Arguments in `x0–x7` and `v0–v7`. A *Homogeneous Floating-point Aggregate* (HFA) has "at most four uniquely addressable members" of one float type and is passed in consecutive vector registers. "If the argument type is a Composite Type that is larger than 16 bytes, then the argument is copied to memory" and "replaced by a pointer to the copy". Large results go to a block whose address is passed in `x8`, a register outside the argument sequence ([AAPCS64](https://student.cs.uwaterloo.ca/~cs452/docs/rpi4b/aapcs64.pdf)). Apple's arm64 ABI diverges in a few places: stack arguments "may consume slots on the stack that are not multiples of 8 bytes", a 16-byte-aligned argument may start in an odd-numbered register, and "The caller of a function is responsible for signing or zero-extending any argument with fewer than 32 bits" where the standard expects the callee to do it ([Apple](https://developer.apple.com/tutorials/data/documentation/xcode/writing-arm64-code-for-apple-platforms.md)). That last rule is why mixing Apple and Linux object files for the same CPU breaks.
- **RISC-V.** "Aggregates larger than 2×XLEN bits are passed by reference"; smaller ones go in up to two of `a0–a7`. Under the hardware floating-point convention, "A struct containing two floating-point reals is passed in two floating-point registers"; the measurement below shows a struct of one `double` and one integer split across one register of each kind. Large returns use an implicit first parameter, and the stack is 128-bit aligned at entry ([RISC-V psABI 1.0](https://docs.riscv.org/reference/abi/v1.0/riscv-cc-procedure-calling-convention.html)).

### One Struct, Four ABIs - Measured

Clang 18.1.3 (Ubuntu 24.04), `-O2`, compiled for four targets from the same file. The structs use `long long` so that every field is 64 bits on every target (`long` is 32 bits on Windows):

```c
struct P2 { long long x, y; };          // 16 bytes
struct P3 { long long x, y, z; };       // 24 bytes
struct M  { double d; long long i; };   // mixed float/int
struct F4 { float a, b, c, d; };        // four floats

struct P2 make2(long long a, long long b);
long long sum3(struct P3 p);
double mix(struct M m);
float f4(struct F4 f);
```

The LLVM IR signatures Clang produced show the decisions before any backend work:

| Function | x86-64 Linux | x86-64 Windows | AArch64 Linux | RISC-V 64 Linux |
|---|---|---|---|---|
| `make2` returns `P2` | `{ i64, i64 }` in registers | `sret` pointer | `[2 x i64]` in registers | `[2 x i64]` in registers |
| `sum3(P3)` | `byval(%struct.P3)` on stack | pointer to copy | pointer to copy | pointer to copy |
| `mix(M)` | `double, i64` | pointer to copy | `[2 x i64]` (not an HFA, so both in GPRs) | `double, i64` (one FP and one int register) |
| `f4(F4)` | `<2 x float>, <2 x float>` | pointer to copy | `[4 x float]` (an HFA: `s0–s3`) | `[2 x i64]` (more than two floats, so GPRs) |

And the machine code for `make2` and `sum3`:

```asm
; x86-64 Linux (SysV)
make2:  movq %rsi, %rdx          ; y -> rdx
        movq %rdi, %rax          ; x -> rax
        retq
sum3:   movq 16(%rsp), %rax      ; fields read from the caller's stack copy
        addq  8(%rsp), %rax
        addq 24(%rsp), %rax
        retq

; x86-64 Windows
make2:  movq %rcx, %rax          ; return the hidden pointer
        movq %rdx, (%rcx)        ; store x through it
        movq %r8, 8(%rcx)        ; store y
        retq

; AArch64 Linux
make2:  ret                      ; a and b are already in x0 and x1
```

Reading the table: the same source is register-only on three targets and goes through memory on Windows; `mix` needs one float and one integer register on SysV and RISC-V but two integer registers on AArch64; and `f4` uses four float registers on AArch64, two packed vector registers on SysV, and two integer registers on RISC-V. None of this is visible in the C source, which is why FFI code generators get it wrong.

### Who Lowers the ABI in LLVM

LLVM IR has no notion of "a C struct passed by value under the Windows x64 ABI". Its backends assign *scalar* arguments to registers using TableGen descriptions (see [[LLVM]]), but the frontend must first rewrite each aggregate. Clang records its decision per argument in an `ABIArgInfo` whose kinds include ([Clang docs](https://clang.llvm.org/doxygen/classclang_1_1CodeGen_1_1ABIArgInfo.html)):

| Kind | Meaning | IR it produces |
|---|---|---|
| **Direct** | Pass using a converted LLVM type, possibly coerced | `{ i64, i64 }`, `<2 x float>`, `[2 x i64]` |
| **Extend** | Integer that must be sign- or zero-extended | `i8 signext`, `i16 zeroext` |
| **Indirect** | "Pass the argument indirectly via a hidden pointer" | `ptr byval(...)` or a plain pointer to a temporary; `sret` for results |
| **Expand** | Split an aggregate into its fields as separate arguments | several scalar parameters |
| **CoerceAndExpand** | Coerce to a struct type, then pass its elements separately | used for some returns |
| **Ignore** | Treat as void | empty structs |
| **InAlloca** | Pass in an argument block the caller builds in place | 32-bit Windows C++ |

The **Extend** row hides a question of trust: *who* extends? If the convention makes it the caller's job, the callee uses the whole register unchecked. Between friends that saves an instruction. Across a security boundary it became [CVE-2024-0151](https://www.tenable.com/cve/CVE-2024-0151): entry functions into Arm TrustZone's secure world believed the insecure caller. The compilers now extend there themselves. [[Secure Compilation and Property Preservation#Seen in a Shipping Compiler - Arm TrustZone|The assembly before and after]] is in a note of its own.

The design has a known cost. Popov's RFC: "Every LLVM-based frontend that wants to expose a C FFI interface currently has to manually implement these ABI rules", and doing it wrong "will result in miscompilations". It proposes a separate library with its own small type system, "independent of both the LLVM IR type system and the Clang type system", that Clang and other frontends would share. The main objection in the thread was that "you need to replicate the entire C/C++ type system in order to compute the correct lowering" ([RFC thread, Feb to Mar 2025](https://discourse.llvm.org/t/rfc-an-abi-lowering-library-for-llvm/84495)). The library exists now; see [[#Where It Is Now|Where It Is Now]].

Correctness of the backend side is checked too: [[Translation Validation]] work on AArch64 checks stack alignment, restoration of callee-saved registers, and `signext`/`zeroext` obligations at every call.

### C++ - Non-Trivial Types and trivial_abi

The Itanium rule above means a C++ type with a user-written destructor is never passed in a register, even if it is one pointer wide. `std::unique_ptr<int>` is the classic case. Clang 18, `-O2`, x86-64 Linux, libstdc++:

```cpp
void sink_raw(int*);
void sink_up(std::unique_ptr<int>);
void call_raw(int* p)               { sink_raw(p); }
void call_up(std::unique_ptr<int> p) { sink_up(std::move(p)); }
```

```asm
call_raw:  jmp   sink_raw@PLT              ; one tail call
call_up:   pushq %rbx
           subq  $16, %rsp
           movq  (%rdi), %rax              ; p arrives as a pointer to the caller's object
           movq  %rax, 8(%rsp)             ; build a new temporary in our frame
           movq  $0, (%rdi)                ; null out the moved-from source
           leaq  8(%rsp), %rdi             ; pass a pointer to the temporary
           callq sink_up@PLT
           movq  8(%rsp), %rdi             ; afterwards, destroy the temporary
           testq %rdi, %rdi
           ...   callq _ZdlPv@PLT          ; operator delete if non-null
           ...                             ; plus an exception landing pad
```

One pointer turns into a stack temporary, two memory round trips, a post-call destructor check and an unwind path (see [[Stack Unwinding and Exception Tables]]).

Clang's `[[clang::trivial_abi]]` attribute tells the compiler to pass such a type as if it were trivial: in registers, with the **callee** destroying it. Measured on a minimal owning pointer type (move constructors had bodies in the compiled file; abbreviated here):

```cpp
struct Box  { int* p; Box(Box&&);  ~Box()  { delete p; } };   // Itanium: by reference
struct [[clang::trivial_abi]] TBox { int* p; TBox(TBox&&); ~TBox() { delete p; } };
bool has(Box b)   { return b.p != nullptr; }
bool thas(TBox b) { return b.p != nullptr; }
```

```asm
has:   cmpq  $0, (%rdi)        ; parameter is a pointer into the caller's frame
       setne %al
       retq
thas:  pushq %rbx
       movq  %rdi, %rbx        ; parameter arrives in rdi itself
       ...   callq _ZdlPv@PLT  ; and the callee now runs the destructor
```

libc++ can apply the attribute to `std::unique_ptr` behind an ABI flag. Its design document reports that Google measured gains of up to 1.6% on some large server macrobenchmarks and a small binary-size reduction, but warns that callee destruction can change parameter destruction order in a way that violates the standard ([libc++ design doc](https://libcxx.llvm.org/DesignDocs/UniquePtrTrivialAbi.html)). Because it changes the ABI, it cannot be turned on for existing platforms by default.

### Custom Conventions - preserve_most, preserve_none, swiftcc

Inside one program, nothing forces every call to use the platform convention. LLVM offers alternatives that the compiler or programmer can opt into:

| Convention | Rule | Use |
|---|---|---|
| **`preserve_most`** | On x86-64, "the callee preserves all general purpose registers, except for R11"; on AArch64, all except `x0–x8` and `x16–x18` | Rare slow paths: the hot caller keeps everything in registers. Marco Elver's 2023 Linux patch series proposed a `__preserve_most` attribute for such functions and made it imply `notrace`, because tracing hooks assume the C convention ([kernel patch](https://lore.kernel.org/20230811151847.1594958-1-elver@google.com/)) |
| **`preserve_all`** | Like `preserve_most`, also preserving vector registers | Even rarer paths |
| **`preserve_none`** | "RSP and RBP are the only preserved general registers, all other general registers are caller saved"; float registers follow the C convention; x86-64 first, AArch64 added in June 2024 ([LLVM commit, Feb 2024](https://llvm.googlesource.com/llvm-project/+/c166a43c6e6157b1309ea757324cc0a71c078e66); [AArch64 commit](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20240603/584479.html)) | Interpreters and state machines that tail-call from handler to handler |
| **`tailcc`, `swifttailcc`, `ghccc`** | Conventions where guaranteed tail calls are always possible | Functional languages, Swift async, GHC (see [[Tail Recursion Modulo Cons]]) |
| **`swiftcc`** | C-like, plus out-of-band *context* (`swiftself`) and *error* (`swifterror`) registers, and more registers for results | Swift methods and throwing functions |

The effect of `preserve_most` is easy to see. Same function, Clang 18, x86-64:

```c
void slow(void);
__attribute__((preserve_most)) void slow_pm(void);
long hot(long a, long b, long c, long d)    { slow();    return a + b + c + d; }
long hot_pm(long a, long b, long c, long d) { slow_pm(); return a + b + c + d; }
```

```asm
hot:     pushq %r15; pushq %r14; pushq %r12; pushq %rbx; pushq %rax
         movq %rcx,%rbx; movq %rdx,%r14; movq %rsi,%r15; movq %rdi,%r12
         callq slow@PLT
         ... adds ...
         addq $8,%rsp; popq %rbx; popq %r12; popq %r14; popq %r15
         retq
hot_pm:  pushq %rax                  ; alignment only
         callq slow_pm@PLT           ; a, b, c, d stay in rdi, rsi, rdx, rcx
         addq %rdi, %rsi
         leaq (%rdx,%rcx), %rax
         addq %rsi, %rax
         popq %rcx
         retq
```

Eight saves and restores and four moves disappear; the cost moves into `slow_pm`, which must save every register it touches.

`preserve_none` does the opposite and pays off for tail-call dispatch. CPython 3.14's new interpreter makes each bytecode a separate function that ends in `[[clang::musttail]]` call to the next one. Without `preserve_none`, every handler would save and restore callee-saved registers on entry and exit; with it, those saves vanish. Ken Jin measured about 10% geometric-mean speedup and up to 40% on bytecode-heavy benchmarks ([LWN, Feb 2025](https://lwn.net/Articles/1010905)). Nelson Elhage then showed the gains were "primarily due to inadvertently working around a regression in LLVM 19": Clang 19 had stopped tail-duplicating the old interpreter's computed-goto dispatch, slowing the baseline. Against Clang 18's computed-goto build the gain is roughly 1–5% ([Elhage, Mar 2025](https://blog.nelhage.com/post/cpython-tail-call/)). The calling-convention part is real; the size of the win depends on the compiler; see [[Partial Evaluation and Self-Specializing Interpreters]] and [[JIT Compilation]] for the interpreter context.

Swift's convention came from a concrete complaint: C ABIs "often fail to allocate even small structs to registers" and "tend to only allow two pointers' worth" of results, while Swift wanted about three ("The magic number here is three") ([Swift CallingConvention.rst](https://fuchsia.googlesource.com/third_party/swift/+/refs/tags/autoclosure-dragon/docs/CallingConvention.rst)). John McCall's 2016 RFC added the context and error registers to LLVM and chose callee-saved registers for them so that "Swift code frequently calls C code" without having to save them around every C call ([McCall, cfe-dev 2016](https://lists.llvm.org/pipermail/cfe-dev/2016-March/047664.html)).

### Language ABIs - Swift Resilience, Rust, Go

Above the platform convention, each language decides how much of its own ABI to freeze.

- **Swift: stable, with resilience.** Swift 5 (2019) made the ABI stable on Apple platforms, so "the Swift runtime and standard library will be shipped with the OS" ([Swift blog](https://swift.org/blog/abi-stability-and-more/)). Library evolution goes further: with `-enable-library-evolution`, a non-`@frozen` struct's layout is "opaque across a resilience boundary", so clients don't know its size. The compiler passes such values indirectly with type metadata, as in unspecialized generic code, and computes field offsets at run time. Marking a type `@frozen` publishes its layout and lets clients pass it directly, and adding or removing `@frozen` is itself a binary break ([Pestov, 2020](https://swift.org/blog/library-evolution/)). See [[Value Types and Flattening]] for value witness tables and [[Swift Witness Tables and Resilience]] for resilient layouts, witness tables and conformance lookup.
- **Rust: deliberately unstable.** `repr(Rust)` layout and the `extern "Rust"` convention may change between compiler versions; stable interop goes through `extern "C"` and `repr(C)`, which cannot express `Option`, slices or trait objects. The `crabi` RFC (opened July 2023) proposes an `extern "crabi"` convention with defined layouts for `Option`, `Result`, slices and tuples; it is still open ([RFC 3470](https://github.com/rust-lang/rfcs/pull/3470)).
- **Go: two conventions with bridges.** Go passed every argument on the stack until 1.17. Austin Clements' proposal noted register access is "still roughly 40% faster than accessing arguments on the stack" and predicted "at least a 5–10% throughput improvement"; it kept the old stack convention as ABI0 for hand-written assembly and generates "ABI bridges" between ABI0 and the new ABIInternal ([proposal, 2020](https://go.googlesource.com/proposal/+/master/design/40724-register-calling.md)). Go 1.17 reported "about a 5% performance improvement" and binaries about 2% smaller on amd64 ([Go blog, Aug 2021](https://go.dev/blog/go1.17)).
- **JVM and .NET: chosen at link time.** JITs are free to change conventions because every caller is compiled by the same runtime. HotSpot's C2 passes Valhalla value objects field by field in registers with adapters for interpreted callers, and .NET 10 places promoted struct fields directly in registers; both are covered in [[Value Types and Flattening]].

### Bridging Two ABIs - Arm64EC Thunks

The extreme case is mixing two instruction sets in one process. Arm64EC, announced in June 2021 for Windows 11 on Arm ([Windows blog](https://blogs.windows.com/windowsdeveloper/2021/06/28/announcing-Arm64ec-building-native-and-interoperable-apps-for-windows-11-on-Arm/)), is an AArch64 ABI designed so native code can call emulated x64 code and back ([Microsoft](https://learn.microsoft.com/en-us/windows/arm/arm64ec-abi)):

- **Register mapping.** Arm64EC uses the x64 `CONTEXT` layout: "`RCX` maps to `X0`, `RDX` to `X1`, `RSP` to `SP`". Registers with no x64 counterpart, "`x13`, `x14`, `x23`, `x24`, `x28`, and `v16` through `v31`", cannot be used at all, because they would be lost whenever the OS captures context for exceptions or `GetThreadContext`.
- **Thunks per signature.** Because x64 and AArch64 place arguments differently, the compiler emits an *exit thunk* (Arm64EC to x64) and an *entry thunk* (x64 to Arm64EC) "specifically tailored for each individual function signature".

```mermaid
sequenceDiagram
    participant A as Arm64EC caller
    participant C as Call checker
    participant X as Exit thunk
    participant E as x64 emulator
    participant T as x64 callee
    A->>C: target in x11, exit thunk in x10
    C-->>A: target is x64, so use exit thunk
    A->>X: call
    X->>X: move args to x64 slots (d0 to XMM1, x2 to R8, ...)
    X->>E: dispatch
    E->>T: run emulated
    T-->>E: return in RAX / XMM0
    E-->>A: back to native code
```

This is the same problem Go solves with ABI bridges and Swift solves with reabstraction thunks, at the scale of a whole operating system.

## ***Where It Is Now***
---
*As of November 2026, the platform conventions are stable and change only at the edges, while the real work is in shared tooling to implement them correctly, in performance conventions for interpreters, and in how languages with richer types expose a stable ABI.*

| Area | Status (November 2026) |
|---|---|
| **LLVM ABI lowering library** | Andy Kaylor (Sep 9, 2026): "The current implementation handles only the C calling convention for BPF and non-Windows x86-64 targets." AArch64 skeleton committed; SVE types, homogeneous aggregates and empty-type classification merged by Sep 21; vector classification in review; AMDGPU started; usable for testing behind `-fexperimental-abi-lowering`. By Nov 19, ClangIR could lower basic AArch64 calls through it ([LLVM Discourse](https://discourse.llvm.org/t/llvm-abi-library-support-for-aarch64/91777)) |
| **Clang 23** | Release notes list ABI fixes rather than new conventions: C++20 coroutine resume/destroy functions now use the platform C convention (an ABI break on i686, MIPS O32, PowerPC64 ELFv1 and Lanai); "Fixed incorrect struct return when single large vector (256/512-bit) used on x86-64"; `__regcall` struct passing fixed on non-Windows x86-64; MSVC-compatible global alignment with `-fclang-abi-compat=22` to opt out ([Clang 23.1 notes](https://releases.llvm.org/23.1.0/tools/clang/docs/ReleaseNotes.html)) |
| **Intel APX** | The psABI change makes `r16–r31` caller-saved ([x86-64 psABI MR 44, 2023](https://gitlab.com/x86-psABIs/x86-64-ABI/-/merge_requests/44)); Clang 23 enables V3 unwind info automatically on Windows x64 with `-mapx-features=egpr` ([Clang 23.1 notes](https://releases.llvm.org/23.1.0/tools/clang/docs/ReleaseNotes.html)) |
| **preserve_none** | In Clang for x86-64 and AArch64 since 2024; CPython's tail-call interpreter relies on it; a January 2026 LLVM bug reports AddressSanitizer not respecting it on ARMv8, a reminder that instrumentation assumes the C convention ([llvm-bugs #177519](https://lists.llvm.org/pipermail/llvm-bugs/2026-January/137242.html)) |
| **Rust crabi** | RFC 3470 still open; stable Rust-to-Rust dynamic linking remains through `extern "C"` or third-party crates |
| **Swift** | Stable ABI on Apple platforms since 2019; library evolution is opt-in per framework |
| **Windows on Arm** | Arm64EC and its thunks are how mixed x64/Arm processes run on Windows 11 |

Not verified in this run: whether GCC has gained `preserve_none` (GCC's bug tracker refused automated access), and current benchmark numbers for CPython's tail-call interpreter on GCC builds.

## ***Trade-offs & Open Problems***
---
*Every convention trades speed in common cases against simplicity, debuggability and the cost of ever changing it. The open problems are about describing rich types across language boundaries and implementing old rules without bugs.*

- **Registers versus everything else.** More argument registers and register-passed structs speed up calls but complicate varargs, debugging and unwinding. Windows x64 chose simplicity and pays for it on every 16-byte struct; SysV chose speed and a classification algorithm that FFI libraries keep getting wrong.
- **Caller-saved versus callee-saved.** Any fixed split is wrong for some code. Custom conventions (`preserve_most`, `preserve_none`) and interprocedural register allocation inside LTO fix this for calls the compiler controls, never for calls across a library boundary.
- **Freezing too early.** Once shipped, a convention lasts decades. APX's 16 new registers can only be caller-saved; Itanium's rule for non-trivial C++ types keeps `unique_ptr` out of registers on every Unix-like platform. Fixing either requires a new ABI and a migration.
- **Correctness is hard to test.** ABI bugs show up only when two different compilers meet. Clang 23 alone fixed wrong returns for large single-vector structs and `__regcall` struct passing; the LLVM ABI library exists because every frontend reimplemented these rules ([Popov](https://discourse.llvm.org/t/rfc-an-abi-lowering-library-for-llvm/84495)).
- **Rich types across languages.** C's ABI cannot describe sum types, slices, trait objects, ownership or errors. Swift solved it for itself with resilience and metadata at a performance cost; Rust's `crabi` is unresolved; most cross-language bindings still flatten everything to C.
- **Resilience versus speed.** Swift's library evolution passes non-frozen types indirectly and computes offsets at run time; the author decides per type, permanently, whether to trade future flexibility for speed ([Pestov](https://swift.org/blog/library-evolution/)).
- **Thunks everywhere.** Go's ABI bridges, Swift's reabstraction thunks, Arm64EC entry and exit thunks and JIT adapters all exist because two conventions meet. Each costs code size and a little time, and each is a place for bugs.
- **Instrumentation assumes C.** Tracers, sanitizers and profilers insert code that expects the platform convention; functions with custom conventions must often be excluded, as Linux does with `notrace` for `preserve_most`.
- **Open:** a shared, testable description of each psABI that all frontends use; a stable ABI for languages richer than C; and conventions that adapt per call site without breaking separate compilation.

## ***Resources***
---
*The psABI documents are the ground truth and are more readable than their reputation; Popov's RFC is the best short statement of why implementing them is hard; the Swift and Go design documents show how languages escape C's choices.*

**ABI specifications**
- [System V AMD64 psABI, parameter passing](https://www.ucw.cz/~hubicka/papers/abi/node10.html): Hubička et al., 2003 HTML edition of the classification algorithm. Current source at [gitlab.com/x86-psABIs](https://gitlab.com/x86-psABIs/x86-64-ABI).
- [x64 calling convention](https://learn.microsoft.com/en-us/cpp/build/x64-calling-convention): Microsoft.
- [Procedure Call Standard for the Arm 64-bit Architecture (AAPCS64), 2022Q1](https://student.cs.uwaterloo.ca/~cs452/docs/rpi4b/aapcs64.pdf): Arm.
- [RISC-V psABI 1.0, procedure calling convention](https://docs.riscv.org/reference/abi/v1.0/riscv-cc-procedure-calling-convention.html): RISC-V International.
- [Itanium C++ ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html): non-trivial parameters, mangling, vtables.
- [Arm64EC ABI](https://learn.microsoft.com/en-us/windows/arm/arm64ec-abi): Microsoft.

**Design documents and RFCs**
- [An ABI lowering library for LLVM](https://discourse.llvm.org/t/rfc-an-abi-lowering-library-for-llvm/84495): Nikita Popov, February 2025; [AArch64 support thread](https://discourse.llvm.org/t/llvm-abi-library-support-for-aarch64/91777): Andy Kaylor, September to November 2026.
- [Implementing the Swift calling convention in LLVM and Clang](https://lists.llvm.org/pipermail/cfe-dev/2016-March/047664.html): John McCall, 2016; [Swift CallingConvention.rst](https://fuchsia.googlesource.com/third_party/swift/+/refs/tags/autoclosure-dragon/docs/CallingConvention.rst).
- [Register-based Go calling convention](https://go.googlesource.com/proposal/+/master/design/40724-register-calling.md): Austin Clements, 2020.
- [crABI v1, RFC 3470](https://github.com/rust-lang/rfcs/pull/3470): open since July 2023.
- [Enable std::unique_ptr trivial_abi](https://libcxx.llvm.org/DesignDocs/UniquePtrTrivialAbi.html): libc++ design document.
- [APX r16–r31 caller-saved](https://gitlab.com/x86-psABIs/x86-64-ABI/-/merge_requests/44) and [Michael Matz on why](https://gcc.gnu.org/pipermail/gcc/2023-July/242154.html).

**Engineering posts**
- [The history of calling conventions, part 1](https://devblogs.microsoft.com/oldnewthing/20040102-00/?p=41213): Raymond Chen, 2004 (the series continues through 32-bit x86).
- [Stack frame layout on x86-64](https://eli.thegreenplace.net/2011/09/06/stack-frame-layout-on-x86-64): Eli Bendersky, 2011.
- [ABI Stability and More](https://swift.org/blog/abi-stability-and-more/) (2019) and [Library Evolution in Swift](https://swift.org/blog/library-evolution/) (2020): Swift blog.
- [Python interpreter adds tail calls](https://lwn.net/Articles/1010905): LWN, February 2025.
- [Performance of the Python 3.14 tail-call interpreter](https://blog.nelhage.com/post/cpython-tail-call/): Nelson Elhage, March 2025; the LLVM 19 regression behind the first numbers.
- [Writing ARM64 code for Apple platforms](https://developer.apple.com/tutorials/data/documentation/xcode/writing-arm64-code-for-apple-platforms.md): Apple's divergences from AAPCS64.
- [preserve_none commit](https://llvm.googlesource.com/llvm-project/+/c166a43c6e6157b1309ea757324cc0a71c078e66) and [Linux `__preserve_most`](https://lore.kernel.org/20230811151847.1594958-1-elver@google.com/).
- [vectorcall and regcall demystified](https://www.intel.com/content/dam/develop/external/us/en/documents/vectorcall-regcall-demystified.pdf): Intel, c. 2013.
- [Go 1.17 is released](https://go.dev/blog/go1.17) and [Clang 23.1 release notes](https://releases.llvm.org/23.1.0/tools/clang/docs/ReleaseNotes.html).

## ***Related Notes***
---
*The backend passes that implement the contract, the runtime features that depend on it, and the language features that strain it.*

- [[Register Allocation]] — Argument and return registers are pre-colored; the caller/callee-saved split decides spill costs.
- [[Instruction Selection]] — Lowers calls and returns into the target's call sequences.
- [[Linking and LTO]] — Where separately compiled objects meet; LTO can drop the convention for internal calls.
- [[LLVM]] — TableGen calling-convention descriptions and the frontend-lowering split.
- [[Stack Unwinding and Exception Tables]] — Callee-saved registers and frame layout are what unwind tables describe.
- [[Safepoints and Stack Maps]] — Callee-saved registers decide which references survive a call in registers.
- [[Value Types and Flattening]] — C2's scalarized convention, .NET struct promotion and Swift value witnesses.
- [[Monomorphization]] — Why an `i32` and an `f64` cannot share one compiled body: they travel in different registers.
- [[Tail Recursion Modulo Cons]] — Guaranteed tail calls need matching signatures or conventions like `tailcc`.
- [[Partial Evaluation and Self-Specializing Interpreters]] — Interpreter dispatch, where `preserve_none` and `musttail` matter.
- [[Quickening and Interpreter Specialization]] — Switch, computed-goto and tail-call dispatch compared, and CPython's 3.15 Windows tail-calling build.
- [[JIT Compilation]] — JITs choose conventions per call and generate adapters between tiers.
- [[Inline Caches and Code Patching]] — Patched call sites must still respect the convention.
- [[Code Layout]] — Split hot and cold fragments must still enter and leave with the ABI's stack state.
- [[Floating-Point Semantics]] — x87 return values on 32-bit x86 are one of LLVM's documented NaN-semantics violations.
- [[Undefined Behavior and Compiler Semantics]] — Mismatched prototypes are UB in C and an ABI bug in practice.
- [[Translation Validation]] — Checking callee-saved restoration, stack alignment and extension attributes per call.
- [[Linear and Uniqueness Types]] — Ownership modes decide who destroys a by-value argument.
- [[Reference Counting and Reuse]] — Swift's owned and guaranteed parameter conventions.
- [[Escape Analysis]] — A by-reference parameter lives in the caller's frame and can be captured.
- [[WebAssembly]] — A typed calling convention enforced by the validator rather than a document.
- [[System Calls and the User-Kernel Boundary]] — The kernel's own register convention for system calls.
- [[Data Layout Optimization]] — Field reordering, splitting and peeling, and why ABI-visible layouts block them.
- [[Virtual and Interface Dispatch]] — Itanium vtable components, thunks and relative vtables.
- [[Swift Witness Tables and Resilience]] — Library evolution in depth: resilient structs, default witness tables and runtime-instantiated conformances.
- [[Unsized Return Values and In-Place Initialization]] — `sret` and copy elision, and returning values whose size the caller can't know.
- [[Dynamic Stack Allocation and Stack Probes]] — `alloca`, VLAs, `__chkstk` conventions per architecture and stack-clash probing.
- [[Stack Frame Layout and Slot Coloring]] — The compiler's half of the frame: slot sharing, object ordering, red-zone use and base pointers.
- [[Pointer Authentication]] — pac-ret in the frame record, and arm64e and the ELF PAuth ABI as separate ABIs that sign pointers across calls.
- [[Multiword Arithmetic and Montgomery Multiplication]] — What compilers do with `_BitInt` values once they have arrived.
- [[Secure Compilation and Property Preservation]] — What happens when the caller breaks the convention on purpose: too-wide small arguments and CVE-2024-0151 in Arm's TrustZone compilers.
