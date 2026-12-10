---
tags:
  - compilers
  - backends
  - code-generation
  - jit
  - baseline-jit
  - copy-and-patch
  - stencils
  - relocations
  - template-jit
  - cpython
  - deegen
  - webassembly
status: complete
sources:
  - https://arxiv.org/abs/2011.13127
  - https://arxiv.org/pdf/2011.13127
  - https://2021.splashcon.org/details/splash-2021-oopsla/40/Copy-and-Patch-Compilation-A-Fast-Compilation-Algorithm-for-High-Level-Languages-and
  - https://sillycross.github.io/2023/05/12/2023-05-12/
  - https://arxiv.org/html/2411.11469v2
  - https://2026.splashcon.org/details/oopsla-2026/46/Deegen-A-JIT-Capable-VM-Generator-for-Dynamic-Languages
  - https://peps.python.org/pep-0744/
  - https://peps.python.org/pep-0774/
  - https://peps.python.org/pep-0836/
  - https://raw.githubusercontent.com/python/cpython/main/Tools/jit/README.md
  - https://raw.githubusercontent.com/python/cpython/main/Tools/jit/template.c
  - https://raw.githubusercontent.com/python/cpython/main/Tools/jit/_stencils.py
  - https://raw.githubusercontent.com/python/cpython/main/InternalDocs/jit.md
  - https://github.com/python/cpython/pull/113465
  - https://www.i-programmer.info/news/216-python/19246-cpython-dropping-experimental-jit.html
  - https://realpython.com/python-news-december-2026/
  - https://www.usenix.org/legacy/event/usenix05/tech/freenix/full_papers/bellard/bellard_html/index.html
  - https://lists.gnu.org/archive/html/qemu-devel/2009-03/msg00156.html
  - https://www2.cs.arizona.edu/~collberg/Teaching/553/2011/Resources/jit.pdf
  - https://bibtex.github.io/PLDI-1998-PiumartaR.html
  - https://www.usenix.org/legacy/events/jvm01/gagnon/gagnon_html/node4.html
  - https://fikovnik.net/publications/mplr26.pdf
  - https://www.pinaraf.info/2024/03/look-ma-i-wrote-a-new-jit-compiler-for-postgresql/
  - https://arxiv.org/abs/2505.22610
  - https://v8.dev/blog/sparkplug
  - https://gcc.gnu.org/gcc-15/changes.html
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Template JITs and Where the Templates Come From|Template JITs and Where the Templates Come From]]
    - [[#Relocations Are Holes|Relocations Are Holes]]
    - [[#Continuation-Passing Stencils and Tail Calls|Continuation-Passing Stencils and Tail Calls]]
    - [[#The Calling Convention as a Register Allocator|The Calling Convention as a Register Allocator]]
    - [[#Variants and Supernodes|Variants and Supernodes]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Build Time - From C to a Stencil Library|Build Time - From C to a Stencil Library]]
    - [[#A Real Stencil, Compiled and Patched|A Real Stencil, Compiled and Patched]]
    - [[#Run Time - Plan, Select, Copy, Patch|Run Time - Plan, Select, Copy, Patch]]
    - [[#CPython - Micro-ops as Stencils|CPython - Micro-ops as Stencils]]
    - [[#Deegen - Stencils Generated From Bytecode Semantics|Deegen - Stencils Generated From Bytecode Semantics]]
    - [[#What the Numbers Say|What the Numbers Say]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Copy-and-patch builds machine code by gluing together pre-compiled snippets ("stencils") and writing run-time values into their blanks ("holes"). An ordinary C compiler writes the snippets ahead of time, so a JIT gets good-quality code at close to `memcpy` speed without containing an instruction encoder, a register allocator or an optimizer of its own.*

- **The idea.** Write each operation (a bytecode, a micro-op, an AST node) as a small C function. Mark the values you will only know at JIT time as references to undefined `extern` symbols. Compile with Clang at `-O2`. The object file's **relocation records** then say exactly which bytes need which value. At run time, compiling a sequence of operations is: copy each stencil's bytes into a buffer, patch the holes, done ([Xu and Kjolstad, OOPSLA 2021](https://arxiv.org/abs/2011.13127)).
- **Why it is fast to compile.** There is no IR, no instruction selection and no register allocation at run time. The 2021 paper generated code "two orders of magnitude faster than LLVM -O0" and, for WebAssembly, 4.9x to 6.5x faster than V8's Liftoff ([paper](https://arxiv.org/pdf/2011.13127)).
- **Why the code is decent.** The stencils were optimized by LLVM, and tail calls in *continuation-passing style* let consecutive stencils fall through into each other. The output ran 14% faster than LLVM `-O0` code and about 22 to 25% slower than `-O1` to `-O3`.
- **Who uses it.** Deegen, which generates a Lua interpreter and baseline JIT from bytecode semantics ([OOPSLA 2026](https://arxiv.org/html/2411.11469v2)); CPython's experimental JIT from 3.13 ([PEP 744](https://peps.python.org/pep-0744/)); a research JIT for GNU R ([MPLR 2026](https://fikovnik.net/publications/mplr26.pdf)); experiments in PostgreSQL ([pg-copyjit, 2024](https://www.pinaraf.info/2024/03/look-ma-i-wrote-a-new-jit-compiler-for-postgresql/)).
- **The catch.** Quality is capped at "good templates": no optimization across stencils unless you pre-build fused variants, registers are only shared through a fixed calling convention, and the JIT is tied to one C compiler's object-file output.
- **As of December 2026**, CPython's JIT, the best-known user, is on its way out of CPython's main branch after its PEP was withdrawn. The technique itself is spreading into research VMs and analysis tools.

---

## ***The Problem***

---

*Every JIT has a cheap first tier, and the cheaper that tier is to build and run, the sooner a program gets out of the interpreter. Hand-written baseline compilers are fast but cost a lot of engineering per instruction set; LLVM gives great code but is far too slow and heavy for a first tier.*

A [[JIT Compilation|JIT]] usually has a ladder of tiers (see [[Tiering Policies and Warm-up]]): an interpreter, a *baseline* compiler that turns bytecode into machine code quickly with little optimization, and an optimizing compiler for hot code. The baseline tier has an odd set of requirements:

| Requirement | Why |
|---|---|
| **Compile in microseconds** | It runs on lukewarm code, so compile time competes directly with execution time. |
| **Beat the interpreter clearly** | Otherwise there is no reason to leave the interpreter (see [[Quickening and Interpreter Specialization]]). |
| **Be cheap to maintain** | It has to cover *every* bytecode, on every CPU the runtime supports, and stay in sync with the interpreter. |

The traditional answers each miss one:

- **Hand-written template JITs** such as V8's Sparkplug compile "in a single linear pass over the bytecode", mostly emitting calls to builtins shared with the interpreter ([V8, 2021](https://v8.dev/blog/sparkplug)). Fast, but every bytecode needs a hand-written emitter per architecture.
- **LLVM at run time** gives excellent code, but PEP 744 notes it brings "heavy runtime dependencies" ([PEP 744](https://peps.python.org/pep-0744/)), and even `-O0` is two orders of magnitude slower to compile than copy-and-patch ([Xu and Kjolstad](https://arxiv.org/pdf/2011.13127)).
- **Single-pass baseline compilers** such as Liftoff for [[WebAssembly]] are fast but are still full code generators with their own instruction encoders and simple register allocation.

Copy-and-patch asks: what if the C compiler that already builds the VM also wrote the baseline tier's machine code, once, at build time?

---

## ***Foundations***

---

*Five ideas carry the whole technique: templates, relocations as holes, tail-calling stencils, a calling convention reused as a register allocator, and many pre-built variants. Each is old; the 2021 paper's contribution was combining them systematically.*

### Template JITs and Where the Templates Come From

*A template JIT emits a fixed machine-code pattern per operation. Copy-and-patch is a template JIT whose templates are written in C and compiled by an optimizing compiler, instead of being written in assembly.*

A template is a fixed sequence of instructions for one operation, with blanks for operands. The question is who writes the templates. Sparkplug and many older baseline JITs write them by hand through a macro assembler. Copy-and-patch writes them as C, lets Clang/LLVM do [[Instruction Selection]] and [[Register Allocation]] *inside* each template, then lifts the resulting bytes out of the object file. The JIT itself never needs to know how to encode an x86 or AArch64 instruction.

### Relocations Are Holes

*A compiler cannot know the address of an undefined external symbol, so it leaves zeros and writes a relocation record saying how to fill them in. Copy-and-patch abuses that mechanism: every run-time constant becomes a fake symbol, and every relocation against it becomes a hole.*

When a compiler emits a reference to a symbol defined elsewhere, it writes placeholder bytes and a *relocation* that tells the linker where the bytes are, which symbol they need and how to encode it (see [[Linking and LTO#Relocations|Relocations]] and [[Compiler, Assembler, Linker, and Loader]]). Two encodings cover most holes:

$$
\text{absolute: } V = S + A \qquad\qquad \text{PC-relative: } V = S + A - P
$$

Here $S$ is the symbol's value, $A$ is a constant addend stored with the relocation, and $P$ is the address of the bytes being patched. In plain English: an absolute hole receives the value itself; a PC-relative hole (a branch or a RIP-relative load) receives the *distance* from the patch site to the target.

Copy-and-patch declares run-time values as `extern` symbols and uses `&symbol` as the value. The C compiler then produces machine code that already has the value folded into the right instruction (an immediate, a displacement, a branch offset) and a relocation pointing at it. The paper says the extern trick "forces Clang to emit information into the object code that identifies the locations of those missing values" ([Xu and Kjolstad](https://arxiv.org/pdf/2011.13127)).

Two consequences follow from pretending values are addresses:

- **Code models limit sizes.** In x86-64's default small code model, symbols are assumed to live in the low 2 GiB, so a hole may be only a 32-bit sign-extended field (`R_X86_64_32S`). Bigger constants need a different code model or a 64-bit hole.
- **The optimizer makes address assumptions.** LLVM assumes a symbol's address is non-zero and suitably bounded, so the paper notes that macro-defined constants "cannot be compared with each other or with 0". Deegen adds a *constant range analysis* that keeps every hole within $[1, 2^{31} - 2^{24})$ and evaluates anything outside that range at run time instead ([Xu, 2023](https://sillycross.github.io/2023/05/12/2023-05-12/)).

### Continuation-Passing Stencils and Tail Calls

*If every stencil ends by tail-calling "whatever comes next", the compiler emits a jump to a hole at the end; when the next stencil is placed right after, that jump becomes a jump of zero bytes and can be deleted.*

A stencil cannot `return` to the JIT between operations; that would cost a call and a return per bytecode. Instead each stencil is written in [[CPS and ANF|continuation-passing style]]: its last act is a call to a *continuation*, the next stencil, made as a guaranteed tail call so Clang lowers it to a plain `jmp`. When the JIT lays stencil B directly after stencil A, A's final jump targets the very next byte and is removed. The paper reports that when a stencil has a fixed non-conditional predecessor, its jump is guaranteed to be elided ([Xu and Kjolstad](https://arxiv.org/pdf/2011.13127)).

This is why copy-and-patch depends on *guaranteed* tail calls (`__attribute__((musttail))`, see [[Guaranteed Tail Calls]]). CPython's JIT README says Clang is needed because "it's the only C compiler with support for guaranteed tail calls" ([README](https://raw.githubusercontent.com/python/cpython/main/Tools/jit/README.md)); GCC 15 has since added "A `musttail` statement attribute ... to enforce tail calls" ([GCC 15 changes](https://gcc.gnu.org/gcc-15/changes.html)), though CPython's tooling still targets LLVM.

### The Calling Convention as a Register Allocator

*Stencils pass live values to the next stencil as function arguments, so the calling convention decides which register each value lives in. Choosing a convention where every argument goes in a register turns parameter passing into cross-stencil register allocation.*

The 2021 paper compiles stencils with LLVM's GHC calling convention, in which all parameters travel in registers and all registers are caller-saved. A value handed to the continuation as a new argument ends up in a known register; a *pass-through* parameter keeps a value alive in its register across a stencil that does not use it ([Xu and Kjolstad](https://arxiv.org/pdf/2011.13127)). CPython does the same with Clang's `preserve_none` convention: every stencil receives the executor, frame, stack pointer, thread state and three cached top-of-stack values in registers ([template.c](https://raw.githubusercontent.com/python/cpython/main/Tools/jit/template.c); see [[Calling Conventions and ABIs#Custom Conventions - preserve_most, preserve_none, swiftcc|Custom Conventions]]).

### Variants and Supernodes

*One stencil per operation is not enough to get good code. The paper pre-builds every useful combination: operands in registers or on the stack, literal operands, and fused groups of operations.*

A single "add" stencil that always loads both operands from memory would be slow. So each operation gets *variants*, one per combination of operand location (register or stack slot), literal-ness, number of pass-through values and so on. Fused groups of nodes, *supernodes*, let LLVM optimize across operation boundaries, much like an interpreter's superinstructions (see [[Quickening and Interpreter Specialization#Superinstructions|Superinstructions]]). The combinations multiply, so they are generated by C++ templates ("metavars") with a filter for invalid ones; the paper's high-level-language library held 98,831 stencils (about 17.5 MB), while its WebAssembly library had 1,666 stencils (about 35 kB) and no supernodes ([Xu and Kjolstad](https://arxiv.org/pdf/2011.13127)).

---

## ***How We Got Here***

---

*Copying compiler-generated machine code out of an interpreter is a 1990s idea. What changed by 2021 was a robust way to find the holes (relocations rather than byte-diffing), guaranteed tail calls in Clang, and a library of variants large enough to rival a real baseline compiler.*

```mermaid
timeline
    title From copied handlers to stencil libraries
    1998 : Piumarta and Riccardi - selective inlining copies handler code within basic blocks
    2004 : Ertl and Gregg - gforth patches copied fragments by diffing two compiled instances
    2005 : QEMU dyngen - micro-ops in C, holes found via relocations to __op_param symbols
    2009 : QEMU 0.10 ships TCG, no longer requires GCC 3.x
    2021 : Xu and Kjolstad - copy-and-patch, OOPSLA
    2023 : Deegen baseline JIT for LuaJIT Remake
    2024 : CPython 3.13 experimental copy-and-patch JIT; pg-copyjit for PostgreSQL
    2026 : Deegen at OOPSLA; R JIT at MPLR; CPython JIT PEP withdrawn
```

- **Selective inlining (1998).** Piumarta and Riccardi's PLDI paper removed interpreter dispatch inside a basic block by concatenating copies of the handlers' machine code, at the cost of extra memory ([citation](https://bibtex.github.io/PLDI-1998-PiumartaR.html); [Gagnon's summary](https://www.usenix.org/legacy/events/jvm01/gagnon/gagnon_html/node4.html)). Fragments with no operands needed no patching.
- **Retargetable JITs from C fragments (2004).** Ertl and Gregg turned gforth's interpreter into a native-code compiler by copying fragments and *patching* their operands. They found each operand's position by compiling two instances that differed only in their constants and diffing the machine code. Retargeting from 386 to PowerPC took "less than a person-day", and the result was up to 1.87x faster than gforth's previous best interpreter ([PACT 2004](https://www2.cs.arizona.edu/~collberg/Teaching/553/2011/Resources/jit.pdf)).
- **QEMU's dyngen (2003 to 2008).** Bellard's emulator split each guest instruction into "micro operations", each "a small piece of C code" compiled by GCC. The `dyngen` tool parsed ELF, PE-COFF or Mach-O, copied each micro-op's code, and patched constants through "relocations to __op_param1" ([USENIX 2005](https://www.usenix.org/legacy/event/usenix05/tech/freenix/full_papers/bellard/bellard_html/index.html)). This is copy-and-patch in all but name. Its weakness was fragility: it "depends very much on the exact GCC version", and each micro-op had to compile to a single return. QEMU 0.10 (March 2009) brought "TCG support" and "No longer requires GCC 3.x" ([announcement](https://lists.gnu.org/archive/html/qemu-devel/2009-03/msg00156.html)), replacing copied fragments with a small hand-written code generator.
- **Copy-and-patch (2021).** Xu and Kjolstad made the idea systematic: stencils as tail-calling C++ templates, a register-passing calling convention as the register allocator, tens of thousands of generated variants and supernodes, and hole discovery from standard relocation records rather than byte-diffing ([OOPSLA 2021](https://arxiv.org/abs/2011.13127)).
- **Generated VMs and CPython (2023 to 2026).** Haoran Xu's Deegen generated stencils directly from bytecode semantics ([2023 post](https://sillycross.github.io/2023/05/12/2023-05-12/)). Brandt Bucher's CPython pull request "GH-113464: A copy-and-patch JIT compiler" landed for 3.13 ([PR #113465](https://github.com/python/cpython/pull/113465); [PEP 744](https://peps.python.org/pep-0744/)).

---

## ***How It Works***

---

*The work splits cleanly in two. At build time, a C compiler turns templates into a stencil library of bytes plus hole descriptions. At run time, the JIT picks stencils, copies them and fills holes, with no compiler in sight.*

```mermaid
flowchart LR
    subgraph BT["Build time (once, with LLVM)"]
        A["Operation semantics in C/C++<br/>(holes = extern symbols)"] --> B["Clang -O2<br/>object file per variant"]
        B --> C["Extractor reads code bytes<br/>+ relocation records"]
        C --> D["Stencil library<br/>bytes, hole list, patch kinds"]
    end
    subgraph RT["Run time (every compile, no LLVM)"]
        E["Bytecode / uops / AST"] --> F["Plan registers and stack slots"]
        F --> G["Select most specific<br/>stencil variant per op"]
        G --> H["memcpy stencils into<br/>executable buffer"]
        H --> I["Patch holes:<br/>constants, offsets, branch targets"]
        I --> J["Drop jumps to next byte,<br/>flush icache, run"]
    end
    D --> G
```

### Build Time - From C to a Stencil Library

*The extractor is the only architecture-specific part, and all it does is translate the platform's relocation types into "write value X at offset Y in format Z".*

1. **Write the operation** once, in C, with holes as `extern` symbols and a tail call to a continuation hole.
2. **Instantiate variants** (register configurations, literal operands, supernodes) and compile each with Clang.
3. **Parse the object file.** For each stencil, keep the code bytes and turn every relocation into a hole: offset, which value, and how to encode it (32 or 64 bits, absolute or PC-relative). The paper's MetaVar tool emits a `Stencil` struct per variant and a static hash map from configuration to stencil ([Xu and Kjolstad](https://arxiv.org/pdf/2011.13127)).
4. **Emit the library** as C source compiled into the runtime. CPython writes it to `jit_stencils.h` under the `regen-jit` build target ([InternalDocs/jit.md](https://raw.githubusercontent.com/python/cpython/main/InternalDocs/jit.md)).

The relocation zoo is real work. CPython's extractor handles ELF, Mach-O and COFF relocations for x86-64, i686 and AArch64, from `R_X86_64_PLT32` and `R_X86_64_GOTPCRELX` to `R_AARCH64_MOVW_UABS_G0_NC` and Apple's `ARM64_RELOC_PAGE21`, plus custom AArch64 kinds of its own. It builds a small global offset table in each stencil's data section for external symbols, and uses trampolines for AArch64 branches to symbols outside the stencil group ([_stencils.py](https://raw.githubusercontent.com/python/cpython/main/Tools/jit/_stencils.py)).

### A Real Stencil, Compiled and Patched

*Here is the whole technique on one 12-byte function, compiled with Clang 18 at `-O2` for this note.*

```c
typedef long i64;
typedef struct Frame Frame;
typedef void (*Cont)(Frame *f, i64 *sp, i64 acc);

extern char _JIT_IMM;        /* hole: an immediate operand */
extern char _JIT_CONTINUE;   /* hole: the next stencil      */

void add_imm(Frame *f, i64 *sp, i64 acc) {
    i64 k = (i64)&_JIT_IMM;  /* the hole's "address" is the value */
    acc += k;
    __attribute__((musttail))
    return ((Cont)&_JIT_CONTINUE)(f, sp, acc);
}
```

`clang -O2 -c -fno-pic` then `llvm-objdump -d -r` gives, on x86-64:

```text
0: 48 8d 92 00 00 00 00   leaq  (%rdx), %rdx
        0000000000000003:  R_X86_64_32S   _JIT_IMM
7: e9 00 00 00 00         jmp   0xc
        0000000000000008:  R_X86_64_PLT32 _JIT_CONTINUE-0x4
```

LLVM chose `lea` with a 32-bit displacement to compute `acc + k`, and turned the tail call into `jmp`. The two relocations are the two holes:

| Hole | Offset | Kind | What the JIT writes |
|---|---|---|---|
| `_JIT_IMM` | 3 | `R_X86_64_32S`: absolute, 32-bit sign-extended | The operand, if it fits in 32 bits |
| `_JIT_CONTINUE` | 8 | `R_X86_64_PLT32`: PC-relative, $S + A - P$ with $A = -4$ | Distance to the next stencil |

Patch with an operand of 42 and place the next stencil right after this one (at offset 12). The branch field gets $12 + (-4) - 8 = 0$:

```text
48 8d 92 2a 00 00 00   lea  rdx, [rdx + 42]
e9 00 00 00 00         jmp  +0              ; jump to the next byte: delete it
```

The finished operation is one 7-byte instruction. The same source for AArch64 shows why extractors need per-architecture care: the immediate arrives as an `adrp`/`add` pair with `R_AARCH64_ADR_PREL_PG_HI21` and `R_AARCH64_ADD_ABS_LO12_NC` (an address split into a page and an offset), and the tail call as `b` with `R_AARCH64_JUMP26`. Pretending a constant is an address works, but the encoding the compiler picks for "an address" may be clumsy for a small integer.

### Run Time - Plan, Select, Copy, Patch

*The compile pipeline is a couple of tree walks and a `memcpy` per node. The paper's description of patching is literally "a memcpy ... and a few scalar additions".*

In the paper's high-level-language compiler ([Xu and Kjolstad](https://arxiv.org/pdf/2011.13127)):

1. **Register planning.** A post-order walk assigns temporaries to registers up to a budget, a simplified Sethi-Ullman scheme; values live across a call are spilled because every register is caller-saved.
2. **Stack layout.** Locals and spills get stack offsets, reused when lifetimes end.
3. **Selection.** A second walk picks the most specific stencil for each node, including supernodes found by tree pattern matching, and links continuations.
4. **Copy.** A depth-first walk copies stencils contiguously, dropping jumps to the immediately following stencil.
5. **Patch.** Fill literals, stack offsets and remaining branch targets.

Compile time is therefore linear in the output:

$$
T_{\text{compile}} \approx \sum_{i} \bigl(c_{\text{copy}} \cdot |\text{stencil}_i| + c_{\text{patch}} \cdot \text{holes}_i\bigr)
$$

In plain English: compiling costs roughly the time to copy the bytes plus a few arithmetic operations per hole, with no pass whose cost grows faster than the program. The paper measured more than 300 MB of machine code per second on one core for large WebAssembly modules. It also tried a mem2reg pass: up to 10% faster code, but about 3x slower compilation, so it was left out of the benchmarks.

### CPython - Micro-ops as Stencils

*CPython's JIT used copy-and-patch as a pure back end: the tracing front end and optimizer decide what to compile, and every micro-op becomes one stencil generated from the same definitions as the interpreter.*

- **Pipeline.** Hot loops in the [[Quickening and Interpreter Specialization|specializing interpreter]] are recorded as traces of *micro-ops* (uops), optimized, and wrapped in an executor. With `--enable-experimental-jit`, `_PyJIT_Compile` in `Python/jit.c` fills "stencils for the implementation of the micro ops" with run-time information ([InternalDocs/jit.md](https://raw.githubusercontent.com/python/cpython/main/InternalDocs/jit.md)).
- **One template for every uop.** `Tools/jit/template.c` contains a `switch` with a `CASE` placeholder that the build replaces with one uop's body from `Python/bytecodes.c`. Holes include `_JIT_OPARG`, `_JIT_OPERAND0`/`_JIT_OPERAND1` (with 16- and 32-bit forms), `_JIT_TARGET`, `_JIT_JUMP_TARGET` and `_JIT_ERROR_TARGET`. Each stencil ends with a `musttail` call through `_JIT_CONTINUE` using `preserve_none` ([template.c](https://raw.githubusercontent.com/python/cpython/main/Tools/jit/template.c)).
- **Why CPython chose it.** LLVM at run time would add "heavy runtime dependencies"; copy-and-patch "allows a high-quality template JIT compiler to be generated from the same DSL" as the interpreter, so a change to a bytecode updates the JIT "for all JIT-supported platforms, at once". The initial implementation was about 900 lines of build-time Python and 500 lines of run-time C ([PEP 744](https://peps.python.org/pep-0744/)).
- **The cost of LLVM at build time.** Builders need a specific LLVM: initially 16, later 19 ([PEP 774](https://peps.python.org/pep-0774/)), and 21 in the current README ([README](https://raw.githubusercontent.com/python/cpython/main/Tools/jit/README.md)). PEP 774 proposed checking pre-built stencils for six platforms into the repository instead; they totalled 7.2 MB, against an estimate of 0.18 MB. It was withdrawn on 20 October 2026 ([PEP 774](https://peps.python.org/pep-0774/)).

### Deegen - Stencils Generated From Bytecode Semantics

*Deegen pushes the idea furthest: instead of hand-writing stencils, it derives them from the same C++ bytecode semantics that generate the interpreter, and adds inline caches and hot-cold splitting on top.*

Deegen lowers each bytecode's C++ semantics to LLVM IR with the bytecode's operands treated as run-time constants, propagates them so that derived expressions like `slot * 8` also become holes, and emits a per-bytecode code generator function that copies the stencil and computes those derived values at JIT time ([Xu, 2023](https://sillycross.github.io/2023/05/12/2023-05-12/)). On top of plain copy-and-patch it adds:

- **Hot-cold splitting** at the assembly level, using LLVM block frequencies, so slow paths move out of line (see [[Code Layout]]).
- **Inline caches as stencils.** Each IC case is itself a copy-and-patch stencil chained into a patchable region; placing one case inline ("inline slab") adds about 4% on average (see [[Inline Caches and Code Patching]]).
- **Tiering pieces** in the OOPSLA 2026 version: profiling, tier-up and OSR entry ([arXiv 2411.11469](https://arxiv.org/html/2411.11469v2)).

The 2023 post measured 19.1 million Lua bytecodes compiled per second, 1.62 GB of machine code per second, and all 44 benchmarks (17,197 bytecodes) compiled in "less than one millisecond total". The price is size: an average of 91 bytes of machine code per Lua bytecode. See [[Partial Evaluation and Self-Specializing Interpreters#Deegen - Generating the Tiers From Bytecode Semantics|Deegen]] for how it compares with Truffle, RPython and weval.

### What the Numbers Say

*Copy-and-patch consistently lands between a template baseline and an optimizing compiler: much faster to compile than either, code quality near LLVM `-O0` to `-O1`, and well short of a tracing or optimizing JIT.*

| System | Compile speed | Code quality | Source |
|---|---|---|---|
| Paper, C-like DSL | Up to 276x faster than LLVM `-O0`; 1083 to 1435x faster than `-O1` to `-O3` | 14% faster than `-O0`; 22%, 25%, 24% slower than `-O1`, `-O2`, `-O3`; interpreter 6 to 27x slower | [OOPSLA 2021](https://arxiv.org/pdf/2011.13127) |
| Paper, TPC-H Q5 | 178 µs to generate code vs 326 µs to build the AST | (as above) | same |
| Paper, WebAssembly | 4.9 to 6.5x faster than Liftoff; 12.7 to 18.5x faster than Wasmer SinglePass | 39% (Coremark) and 63% (PolyBenchC) faster than Liftoff; within about 5% of Wasmer Cranelift | same |
| Deegen baseline JIT (Lua) | 19.1 M bytecodes/s | 4.60x faster than PUC Lua; about 33% slower than LuaJIT's tracing JIT, faster on 13 of 44 benchmarks | [2023 post](https://sillycross.github.io/2023/05/12/2023-05-12/); [OOPSLA 2026](https://2026.splashcon.org/details/oopsla-2026/46/Deegen-A-JIT-Capable-VM-Generator-for-Dynamic-Languages) |
| CPython 3.13 JIT | 3 to 60 s added to the *build* | "about as fast as the existing specializing interpreter"; 10 to 20% more memory | [PEP 744](https://peps.python.org/pep-0744/) |
| CPython 3.15 JIT | (not reported) | 4 to 12% geometric-mean gain on pyperformance | [PEP 836](https://peps.python.org/pep-0836/) |
| pg-copyjit (PostgreSQL 16) | "a few hundreds microseconds" | `SELECT 42`: about 0.6 ms vs 1.6 ms (LLVM, unoptimized) and 6.6 ms (LLVM, optimized) | [2024 post](https://www.pinaraf.info/2024/03/look-ma-i-wrote-a-new-jit-compiler-for-postgresql/) |

CPython's modest numbers are a lesson in where speed comes from: the stencils are only as good as the uops they implement and the front end that picks them. CPython's gains arrived only after the front end was rewritten to record traces and remove reference-count work (see [[JIT Compilation#Python|JIT Compilation, Python]]).

---

## ***Where It Is Now***

---

*As of 10 December 2026: the flagship industrial user, CPython, is removing its copy-and-patch JIT from main for lack of an accepted PEP, while research systems keep adopting the technique, now for program analysis as well as speed.*

- **CPython.** The Steering Council's six-month window for an accepted JIT PEP closed on 5 December 2026, after PEP 836 was withdrawn on 19 October; "the JIT code is expected to leave the `main` branch during the 3.16 cycle", and Python 3.15 "still ships with it" ([Real Python, 7 Dec 2026](https://realpython.com/python-news-december-2026/); [I Programmer, 28 Oct 2026](https://www.i-programmer.info/news/216-python/19246-cpython-dropping-experimental-jit.html)). When I fetched them on 10 December 2026, `Tools/jit/README.md` and `template.c` were still on CPython's main branch, so the removal had not landed yet. The reasons given were bandwidth, performance evaluation and tooling integration, not the copy-and-patch back end itself (see [[JIT Compilation]]).
- **Deegen** appeared at OOPSLA 2026 as "A JIT-Capable VM Generator for Dynamic Languages", with a generated interpreter and copy-and-patch baseline JIT for Lua; its optimizing tier is still future work ([SPLASH 2026](https://2026.splashcon.org/details/oopsla-2026/46/Deegen-A-JIT-Capable-VM-Generator-for-Dynamic-Languages); [arXiv](https://arxiv.org/html/2411.11469v2)).
- **R and dynamic analysis.** Kocourek, Křikava, Donat-Bouillud and Vitek (MPLR 2026, June) built analyses on RCP, a copy-and-patch JIT for GNU R with 117 stencils (68 kB). Analysis hooks are "plugin stencils" compiled by the same C toolchain, so debug information comes with them; type tracing ran at 1.00x the uninstrumented JIT, and perf profiling worked through the gdb JIT interface ([MPLR 2026](https://fikovnik.net/publications/mplr26.pdf)). This is a new use: copy-and-patch as a cheap way to *instrument* code, not just speed it up.
- **Databases.** pg-copyjit showed copy-and-patch suits PostgreSQL's expression JIT, where LLVM's compile cost often exceeds the gain on short queries; the author called it experimental and not production-safe in 2024 ([pinaraf](https://www.pinaraf.info/2024/03/look-ma-i-wrote-a-new-jit-compiler-for-postgresql/)). I found no later release of it.
- **The neighbouring idea: TPDE.** TPDE (2025) also derives target instructions from code "written in high-level language through LLVM's Machine IR", but emits code through generated encoders rather than copied bytes, and compiles LLVM-IR "8--24x faster than LLVM -O0" with on-par run time on SPECint 2017 ([arXiv 2505.22610](https://arxiv.org/abs/2505.22610)). It shows the same "let LLVM write the templates" move applied to a general back end with real register allocation.

---

## ***Trade-offs & Open Problems***

---

*Copy-and-patch buys compile speed and maintainability with code quality and toolchain coupling. Most open problems are about recovering what is lost at stencil boundaries.*

| Trade-off | What you gain | What you pay |
|---|---|---|
| **Optimization stops at stencil edges** | No run-time optimizer to write or run | No constant folding, CSE or scheduling across operations unless a supernode was pre-built |
| **Registers via calling convention** | Cross-stencil register use for free | Fixed register budget; every register caller-saved, so calls force spills; no real allocation across stencils (Deegen lists this as unimplemented) |
| **Variants and supernodes** | Code close to hand-tuned templates | Library size explodes combinatorially: 98,831 stencils (17.5 MB) in the paper; build times of minutes |
| **C compiler writes the code** | No instruction encoder; new targets mostly "just work" | Tied to Clang/LLVM output and its relocation choices; QEMU's dyngen died of exactly this dependency on one GCC version |
| **Holes as fake addresses** | Values folded straight into instructions | Code-model limits on hole size; optimizer assumes non-zero, bounded addresses; awkward encodings on AArch64 |
| **Generated from interpreter semantics** | JIT stays in sync with the interpreter | JIT speed is capped by how the operations are defined (CPython's lesson) |
| **Fast, linear compilation** | Microsecond compiles, good for short-running code | Machine code is large (Deegen: 91 bytes per Lua bytecode), which costs memory and instruction cache (see [[Code Cache Management]]) |

Open problems:

- **Register allocation across stencils** without giving up linear-time compilation. The paper notes a full Sethi-Ullman ordering is possible but unimplemented; mem2reg bought 10% for 3x compile time.
- **Tooling integration.** Debuggers, profilers and unwinders need to understand JIT frames (see [[Stack Unwinding and Exception Tables]], [[Sampling Profilers and Safepoint Bias]] and [[Debug Information and DWARF]]). The R work shows stencils can carry their own unwind information; CPython's Steering Council named debugger and profiler integration as a gap.
- **Security.** Stencils patched with attacker-influenced constants are subject to the same JIT-spraying concerns as any JIT, and the buffer must still obey W^X (see [[JIT Code Memory Protection#JIT Spraying and Constant Blinding|JIT Spraying and Constant Blinding]]). I found no published work on constant blinding inside copy-and-patch holes.
- **Concurrency.** CPython's JIT never supported the free-threaded build (see [[Free-Threaded CPython]]); installing and patching code safely across threads is still open for stencil JITs.
- **Toolchain portability.** Depending on one LLVM version is a packaging problem for every distributor, as PEP 774's 7.2 MB of checked-in stencils showed.

---

## ***Resources***

---

*Read the 2021 paper first; it is unusually clear about both the mechanism and its limits. Then Haoran Xu's 2023 post for how far the idea goes with inline caches, and CPython's `Tools/jit` for a production-sized extractor.*

**Papers**
- Haoran Xu and Fredrik Kjolstad, [Copy-and-Patch Compilation: A Fast Compilation Algorithm for High-Level Languages and Bytecode](https://arxiv.org/abs/2011.13127), OOPSLA 2021 ([pdf](https://arxiv.org/pdf/2011.13127); [SPLASH page](https://2021.splashcon.org/details/splash-2021-oopsla/40/Copy-and-Patch-Compilation-A-Fast-Compilation-Algorithm-for-High-Level-Languages-and)).
- Haoran Xu and Fredrik Kjolstad, [Deegen: A JIT-Capable VM Generator for Dynamic Languages](https://arxiv.org/html/2411.11469v2), OOPSLA 2026 ([SPLASH page](https://2026.splashcon.org/details/oopsla-2026/46/Deegen-A-JIT-Capable-VM-Generator-for-Dynamic-Languages)).
- M. Anton Ertl and David Gregg, [Retargeting JIT Compilers by Using C-Compiler Generated Executable Code](https://www2.cs.arizona.edu/~collberg/Teaching/553/2011/Resources/jit.pdf), PACT 2004.
- Fabrice Bellard, [QEMU, a Fast and Portable Dynamic Translator](https://www.usenix.org/legacy/event/usenix05/tech/freenix/full_papers/bellard/bellard_html/index.html), USENIX ATC FREENIX 2005.
- Ian Piumarta and Fabio Riccardi, Optimizing Direct-threaded Code by Selective Inlining, PLDI 1998 ([citation](https://bibtex.github.io/PLDI-1998-PiumartaR.html)).
- Kocourek, Křikava, Donat-Bouillud and Vitek, [Leveraging Copy-and-Patch JIT Compilation for Low-Overhead Dynamic Program Analysis](https://fikovnik.net/publications/mplr26.pdf), MPLR 2026.
- Schwarz, Kamm and Engelke, [TPDE: A Fast Adaptable Compiler Back-End Framework](https://arxiv.org/abs/2505.22610), 2025.

**CPython**
- [PEP 744 - JIT Compilation](https://peps.python.org/pep-0744/); [PEP 774 - Removing the LLVM requirement for JIT builds](https://peps.python.org/pep-0774/) (withdrawn); [PEP 836](https://peps.python.org/pep-0836/) (withdrawn).
- Source: [Tools/jit/README.md](https://raw.githubusercontent.com/python/cpython/main/Tools/jit/README.md), [template.c](https://raw.githubusercontent.com/python/cpython/main/Tools/jit/template.c), [_stencils.py](https://raw.githubusercontent.com/python/cpython/main/Tools/jit/_stencils.py), [InternalDocs/jit.md](https://raw.githubusercontent.com/python/cpython/main/InternalDocs/jit.md); the original [PR #113465](https://github.com/python/cpython/pull/113465).
- News: [I Programmer, Oct 2026](https://www.i-programmer.info/news/216-python/19246-cpython-dropping-experimental-jit.html); [Real Python, Dec 2026](https://realpython.com/python-news-december-2026/).

**Engineering posts**
- Haoran Xu, [Building a baseline JIT for Lua automatically](https://sillycross.github.io/2023/05/12/2023-05-12/), May 2023.
- Pierre Ducroquet (pinaraf), [Look ma, I wrote a new JIT compiler for PostgreSQL](https://www.pinaraf.info/2024/03/look-ma-i-wrote-a-new-jit-compiler-for-postgresql/), Mar 2024.
- V8, [Sparkplug - a non-optimizing JavaScript compiler](https://v8.dev/blog/sparkplug), May 2021 (the hand-written template alternative).

**Toolchain**
- [GCC 15 release notes](https://gcc.gnu.org/gcc-15/changes.html) (`musttail`); [QEMU 0.10.0 announcement](https://lists.gnu.org/archive/html/qemu-devel/2009-03/msg00156.html).

---

## ***Related Notes***

---

*Where stencils come from, where they run, and what a stencil JIT gives up.*

- [[JIT Compilation]] — The tiers around a baseline JIT, and the story of CPython's JIT.
- [[Quickening and Interpreter Specialization]] — The specializing interpreter whose uops CPython turned into stencils; superinstructions as the interpreter's version of supernodes.
- [[Partial Evaluation and Self-Specializing Interpreters]] — Deegen next to Truffle, RPython and weval: other ways to get a JIT from an interpreter.
- [[Multi-Stage Programming]] — Stencils as staged code whose second stage is a `memcpy`.
- [[Tiering Policies and Warm-up]] — Why a cheap baseline tier matters.
- [[Instruction Selection]] — The job copy-and-patch hands to LLVM at build time.
- [[Register Allocation]] — The job it mostly skips, and approximates with a calling convention.
- [[Calling Conventions and ABIs]] — GHC convention and `preserve_none`, the stencils' register protocol.
- [[Guaranteed Tail Calls]] — (planned) `musttail`, the feature every stencil ends with.
- [[CPS and ANF]] — Continuation-passing style, the shape stencils are written in.
- [[Linking and LTO]] — Relocations, the mechanism that marks every hole.
- [[Compiler, Assembler, Linker, and Loader]] — Object files and relocation records from the Linux side.
- [[LLVM]] — The build-time dependency, and its relocation and code-model choices.
- [[Inline Caches and Code Patching]] — Deegen's inline caches are stencils too.
- [[Code Layout]] — Hot-cold splitting inside stencils.
- [[Code Cache Management]] — Where copied stencils live, and why their size matters.
- [[JIT Code Memory Protection]] — W^X and constant blinding for a buffer full of patched stencils.
- [[WebAssembly]] — The paper's second front end, against Liftoff.
- [[Deoptimization and Speculation]] — What a baseline stencil JIT does not do, and an optimizing tier must.
- [[Free-Threaded CPython]] — The build CPython's JIT never supported.
- [[Stack Unwinding and Exception Tables]] — Unwinding through JIT frames, a pain point for stencil JITs.
- [[Debug Information and DWARF]] — (planned) Carrying debug info with stencils.
- [[Sampling Profilers and Safepoint Bias]] — Naming JIT code for perf, which stencil JITs must do too.
- [[Baseline Compilers]] — (planned) Sparkplug, Liftoff, Winch and other first tiers that copy-and-patch competes with.
- [[Fast Compiler Back Ends]] — (planned) TPDE and other ways to let LLVM write templates while keeping register allocation.
