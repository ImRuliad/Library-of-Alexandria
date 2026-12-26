---
tags:
  - compilers
  - frontier
  - binary-lifting
  - decompilation
  - reverse-engineering
  - type-recovery
  - control-flow-structuring
  - llvm-ir
  - gpu
  - llm-decompilation
status: complete
sources:
  - https://www.cs.tufts.edu/~nr/cs257/archive/cristina-cifuentes/decompilation.pdf
  - https://www.usenix.org/conference/usenixsecurity13/technical-sessions/presentation/schwartz
  - https://www.ndss-symposium.org/wp-content/uploads/2017/09/11_4_2.pdf
  - https://adamdoupe.com/publications/sailr-usenix2024.md
  - https://www.usenix.org/conference/usenixsecurity24/presentation/basque
  - https://people.csail.mit.edu/jrk/helium-final.pdf
  - https://github.com/trailofbits/remill
  - https://www.github.com/lifting-bits/remill/blob/master/docs/LIFE_OF_AN_INSTRUCTION.md
  - https://blog.trailofbits.com/2018/01/23/heavy-lifting-with-mcsema-2-0/
  - https://conf.researchr.org/details/LCTES-2019/LCTES-2019-papers/15/Raising-Binaries-to-LLVM-IR-with-MCTOLL-Work-in-progress-
  - https://sushant94.me/publications/20pldi.pdf
  - https://www-old.cs.utah.edu/~regehr/papers/arm-tv.pdf
  - https://ar5iv.arxiv.org/html/1603.05495
  - https://arxiv.org/abs/1906.03969
  - https://arxiv.org/pdf/2609.16423
  - https://www.ndss-symposium.org/wp-content/uploads/bar2026-28.pdf
  - https://arxiv.org/pdf/2604.27486
  - https://ar5iv.arxiv.org/html/2108.06363
  - https://arxiv.org/html/2403.05286v3
  - https://aclanthology.org/2024.emnlp-main.203.pdf
  - https://www.ndss-symposium.org/wp-content/uploads/2026-f795-paper.pdf
  - https://arxiv.org/html/2509.22114v1
  - https://arxiv.org/pdf/2505.12668
  - https://arxiv.org/pdf/2609.05370
  - https://par.nsf.gov//servlets/purl/10639403
  - https://monkbai.github.io/publication/2020-issta-decompiler-testing
  - https://arxiv.org/pdf/2608.24955
  - https://ghidradocs.com/12.0_PUBLIC/docs/WhatsNew.html
  - https://ghidradocs.com/12.1_PUBLIC/docs/WhatsNew.html
  - https://en.wikipedia.org/wiki/Ghidra
created: 2026-11-29
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Lifting vs Decompiling|Lifting vs Decompiling]]
    - [[#What Compilation Throws Away|What Compilation Throws Away]]
    - [[#Why Disassembly Is Already Hard|Why Disassembly Is Already Hard]]
    - [[#Machine State as Variables|Machine State as Variables]]
    - [[#What Correct Means|What Correct Means]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Pipeline|The Pipeline]]
    - [[#Worked Example: One Loop, Four Forms|Worked Example: One Loop, Four Forms]]
    - [[#Lifting Instructions|Lifting Instructions]]
    - [[#Recovering Control Flow|Recovering Control Flow]]
    - [[#Structuring: From Gotos to Loops|Structuring: From Gotos to Loops]]
    - [[#Type Recovery|Type Recovery]]
    - [[#Dynamic Lifting: Helium|Dynamic Lifting: Helium]]
    - [[#Lifting GPU Binaries|Lifting GPU Binaries]]
    - [[#Validating Lifters|Validating Lifters]]
    - [[#LLM Decompilers|LLM Decompilers]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Binary lifting turns machine code back into a compiler IR such as LLVM IR; decompilation goes further and prints readable source. Both run a compiler backwards, and both have to guess at what the compiler threw away: control structure, types, variable names. The field's 2026 story is LLMs making output more readable while making it harder to trust.*

- **Two products, one pipeline.** A **lifter** (Remill and McSema, llvm-mctoll, arm-tv's lifter, CuLifter) wants IR that *behaves* exactly like the binary so that analyses, recompilation or verification can run on it. A **decompiler** (Ghidra, Hex-Rays, angr, rev.ng, Binary Ninja) wants C that a *person* can read. Lifters care about precision, decompilers about structure and types.
- **The stages mirror a compiler in reverse:** disassemble and build a CFG, lift each instruction into IR over an explicit model of registers, flags and memory, clean up with ordinary [[Dataflow Analysis]] and [[SSA Form]], recover types, then structure the CFG into `if`, `while` and `switch`.
- **Structuring is a solved problem with an unsolved goal.** DREAM (NDSS 2015) showed every CFG can be printed without `goto`; SAILR (USENIX Security 2024) showed that doing so distorts the code, and that most spurious gotos come from specific compiler optimizations that can be undone. On 7,355 functions it cut Hex-Rays' gotos by more than half while staying as close to the source's shape.
- **Types are the hardest guess.** Machine code has registers and byte offsets, not structs. Retypd (PLDI 2016) infers types by subtyping constraints; CuLifter (2026) shows how central the step is for GPU code: switch off type recovery and 86.9% of lifted kernels run wrong.
- **As of November 2026,** GPU binaries became liftable (NVLift at BAR 2026, CuLifter lifting all 11,977 kernels in its corpus with 96.3% of observable ones passing), and LLM decompilers top the readability and re-executability benchmarks, but a September 2026 study found LLM refinement can *raise* build rates from 75% to 90% while *lowering* behavioral agreement with the original from 74% to 62%.

## ***The Problem***
---
*Plenty of code exists only as a binary: malware, closed libraries, firmware, old programs whose source is lost, and the output of compilers you want to check. To analyze, port, patch or verify it you have to get back to something higher-level, and the compiler deliberately destroyed most of what made it high-level.*

People lift and decompile binaries for very different reasons, and the reason decides what "good output" means:

| Use | Needs | Typical tool |
|---|---|---|
| Malware and vulnerability analysis | Readable C fast, types and names good enough to follow | Ghidra, Hex-Rays, Binary Ninja |
| Running source-level analyses on binaries | Correct, structured code | Phoenix's motivating case ([Schwartz et al.](https://www.usenix.org/conference/usenixsecurity13/technical-sessions/presentation/schwartz)) |
| Recompiling, hardening or porting a binary | IR that behaves exactly like the original | McSema/Remill, llvm-mctoll, MirrorBall |
| Validating a compiler backend | Machine code as IR, compared to the input IR | arm-tv ([[Translation Validation]]) |
| Rewriting old kernels into a DSL | The algorithm, not the instructions | Helium ([[Verified Lifting]]) |
| GPU security analysis and portability | SASS as analyzable IR | NVLift, CuLifter |

The shared obstacle: optimization is a many-to-one function. Many source programs compile to the same instructions, so going back means choosing one plausible preimage, and the compiler's [[Classic Optimizations]], [[Loop Optimizations]], inlining and [[Code Layout]] all push the binary further from any readable source.

## ***Foundations***
---
*Five ideas carry the rest of the note: lifting and decompiling are points on one spectrum, compilation erases specific kinds of information, even finding the instructions is undecidable, a lifted program is just the CPU's state written as variables, and "correct" has to be defined before it can be measured.*

### Lifting vs Decompiling

A lifter stops at IR; a decompiler keeps going. The difference matters because the two optimize for opposite things.

| | Lifter | Decompiler |
|---|---|---|
| Output | LLVM IR, VEX, p-code, BIL, TCG | C-like pseudocode |
| Reader | A compiler or analysis | A person |
| Must preserve | Every observable effect, including flags and odd corners | The gist; readable beats exact |
| Fails by | Wrong semantics (a real bug) | Ugly output, or wrong code that looks right |
| Can recompile | Yes, that is often the point | Rarely without hand edits |

Most decompilers lift internally first: Ghidra lifts to its own p-code IR, and NVLift's proof of concept even pipes lifted LLVM IR into the RetDec decompiler to get pseudo-C ([NVLift, BAR 2026](https://www.ndss-symposium.org/wp-content/uploads/bar2026-28.pdf)).

### What Compilation Throws Away

| Lost | Why it is gone | Recovered by |
|---|---|---|
| Control structure | Lowered to conditional jumps; jump threading, tail merging and block layout reshape it | [[#Structuring: From Gotos to Loops\|structuring]] |
| Types | Registers and memory hold bits; one stack slot can be reused for an `int` and a pointer | [[#Type Recovery\|type recovery]] |
| Variables | Allocated to registers and spill slots by [[Register Allocation]] | SSA and liveness |
| Names | Stripped binaries keep none | Library signatures, learned models |
| Function boundaries and calls | Inlining, tail calls, custom [[Calling Conventions and ABIs]] | Prologue patterns, call-site analysis |
| Expressions | Strength reduction, `lea` tricks, idioms like [[Division by Constants and Strength Reduction\|`x / 10` as a multiply]] | Idiom recognition, expression simplification |

Some of this survives: symbol tables in unstripped binaries, DWARF debug info, unwind tables ([[Stack Unwinding and Exception Tables]]), and metadata such as Objective-C runtime structures, which Ghidra 12.1's analyzers read to resolve `objc_msgSend` targets ([Ghidra 12.1 notes](https://ghidradocs.com/12.1_PUBLIC/docs/WhatsNew.html)).

### Why Disassembly Is Already Hard

On x86, instructions are variable length and data can sit between code. Deciding which bytes are instructions is undecidable in general (it reduces to deciding where indirect jumps can go). Tools use **linear sweep** (decode everything, misreading data), **recursive descent** (follow control flow from known entries, missing code reached only through indirect jumps), or combinations with heuristics. Ddisasm writes those analyses and heuristics as Datalog rules to produce *reassembleable* disassembly with symbols, and reported being faster and more accurate than Ramblr ([Flores-Montoya and Schulte, USENIX Security 2020](https://arxiv.org/abs/1906.03969)).

The other extreme is to refuse to decide. MirrorBall (Sep 2026) decodes at *every* byte offset, lifts the whole superset of interpretations, and turns indirect branches into a dispatch-table lookup over it. All 12 SPECint 2006 benchmarks recompiled and produced matching output, at the cost of a 49.6x mean blow-up in basic blocks and a 3.74x mean slowdown on the same ISA ([Huang et al.](https://arxiv.org/pdf/2609.16423)).

### Machine State as Variables

The core trick of every lifter: the CPU is a state machine, so model its state as program variables and each instruction as a function on that state.

$$
\text{step}_{\iota} : (R, F, M) \to (R', F', M')
$$

*In words: each instruction $\iota$ takes the register file $R$, the flags $F$ and memory $M$, and produces new ones. Lifting writes this function in IR; a lifted program is these functions chained along the CFG.*

The flags are where naive lifters go wrong. `add` on x86 updates six status flags; a lifter must compute them all, then rely on dead-code elimination to delete the ones nobody reads. Memory must be modelled carefully too: arm-tv's lifter allocates the 29 general registers, stack pointer, frame pointer, link register, four flags, 32 vector registers and a 4 KB stack as IR values and fills unused state with `freeze poison` so the solver can try adversarial values ([[Translation Validation]]).

### What Correct Means

Four standards are in use, from strongest to weakest:

| Standard | Meaning | Used by |
|---|---|---|
| Proven equivalence | For all inputs, lifted IR and machine code agree (or refine) | arm-tv, Dasgupta et al. per instruction |
| Matched behavior on fuzzed inputs | Agree on a large generated input set | Decompile-Diverge (2026) |
| Re-executability | Recompiles and passes the shipped tests | LLM4Decompile, Idioms |
| Readability and structure | Few gotos, close to the source's CFG | DREAM, SAILR |

Most decompiler papers report the last two. The 2026 lesson ([[#LLM Decompilers|below]]) is that they can move in the opposite direction from the first two.

## ***How We Got Here***
---
*Decompilation started as a compiler-construction exercise, became a security tool, split into lifters for machines and decompilers for people, and is now being reshaped by learned models and pulled onto GPUs.*

```mermaid
timeline
    title Binary lifting and decompilation
    1994-1995 : Cifuentes' thesis and dcc - decompiler as a reversed compiler
    2013 : Phoenix - semantics-preserving structuring (USENIX Security)
    2015 : DREAM - goto-free structuring (NDSS)
         : Helium - trace-based lifting of stencils to Halide (PLDI)
    2016 : Retypd - polymorphic type inference for machine code (PLDI)
    2018 : McSema 2.0 on Remill
    2019 : Ghidra released by the NSA as open source
         : llvm-mctoll (LCTES WIP)
    2020 : Lifter validation with K semantics (PLDI)
         : Ddisasm (USENIX Security)
    2022 : DIRTY - learned names and types (USENIX Security)
    2024 : SAILR - compiler-aware structuring (USENIX Security)
         : LLM4Decompile (EMNLP)
    2025 : arm-tv lifts AArch64 for backend validation (OOPSLA)
         : Decompile-Bench (NeurIPS)
    2026 : NVLift (BAR) and CuLifter lift NVIDIA SASS
         : Idioms (NDSS), SK2Decompile (ICLR)
         : Decompile-Diverge, MirrorBall
```

| Year | Milestone | Why it mattered |
|---|---|---|
| 1994-95 | Cifuentes' thesis and the **dcc** prototype for Intel 80286/DOS ([SPE 1995](https://www.cs.tufts.edu/~nr/cs257/archive/cristina-cifuentes/decompilation.pdf)) | Set the architecture still used: machine-dependent front end, a language- and machine-independent middle that removes registers and condition codes by dataflow, and a back end that structures and prints. Introduced library signatures to recognize compiler runtime code. |
| 2013 | **Phoenix** ([Schwartz et al.](https://www.usenix.org/conference/usenixsecurity13/technical-sessions/presentation/schwartz)) | Showed classic structural analysis is not semantics-preserving; recovered 30x more structure than prior algorithms and was 114% more correct than Hex-Rays on 107 coreutils programs. |
| 2015 | **DREAM** ([Yakdan et al.](https://www.ndss-symposium.org/wp-content/uploads/2017/09/11_4_2.pdf)) | Pattern-independent structuring with zero gotos on coreutils and malware. |
| 2015 | **Helium** ([Mendis et al.](https://people.csail.mit.edu/jrk/helium-final.pdf)) | Lifting to a DSL instead of to C, from dynamic traces. |
| 2016 | **Retypd** ([Noonan et al.](https://ar5iv.arxiv.org/html/1603.05495)) | Subtyping instead of unification for binary types. |
| 2018 | **McSema 2.0** ([Trail of Bits](https://blog.trailofbits.com/2018/01/23/heavy-lifting-with-mcsema-2-0/)) | Split the instruction lifter out as Remill, a reusable library. |
| 2019 | **Ghidra** open-sourced ([Wikipedia](https://en.wikipedia.org/wiki/Ghidra)) | A free, retargetable decompiler for everyone; now the default baseline in papers. |
| 2020 | **Scalable Validation of Binary Lifters** ([Dasgupta et al.](https://sushant94.me/publications/20pldi.pdf)) | Formal semantics turned against a production lifter; found 29 instruction bugs in McSema. |
| 2024 | **SAILR** ([Basque et al.](https://adamdoupe.com/publications/sailr-usenix2024.md)) | Reframed the goal from "no gotos" to "match the source". |
| 2024-26 | **LLM decompilers** (LLM4Decompile, Idioms, SK2Decompile) | Learned refinement of decompiler output; large gains on re-executability benchmarks. |
| 2026 | **NVLift, CuLifter** | GPU machine code (SASS) lifted to LLVM IR. |

## ***How It Works***
---
*A lifter is a decoder plus a table of instruction semantics plus a CFG builder; a decompiler adds type recovery and structuring on top, then prints. Each stage has a known failure mode, and the worked example shows all of them on one loop.*

### The Pipeline

```mermaid
flowchart LR
    subgraph Front["Front end (per ISA)"]
        B["Binary (ELF, PE, cubin)"] --> D["Disassemble"]
        D --> CFG["Recover CFG and functions"]
        CFG --> L["Lift instructions to IR"]
    end
    subgraph Middle["Middle (ISA-independent)"]
        L --> O["SSA, copy propagation, dead flags removal"]
        O --> T["Recover types and variables"]
    end
    subgraph Back["Back end (per output)"]
        T --> S["Structure CFG into if/while/switch"]
        S --> C["Print C"]
        O --> R["Recompile or analyze the IR"]
    end
```

The lifter path exits after the middle box; the decompiler path continues. Cifuentes' 1995 split into front end, "universal decompiling machine" and back end is essentially this picture ([Cifuentes and Gough](https://www.cs.tufts.edu/~nr/cs257/archive/cristina-cifuentes/decompilation.pdf)).

### Worked Example: One Loop, Four Forms

**Source.** A loop over an array of structs:

```c
struct pt { int x; int y; };
int sum_x(const struct pt *p, int n) {
    int s = 0;
    for (int i = 0; i < n; i++)
        s += p[i].x;
    return s;
}
```

**Machine code.** Real output of GCC 13.3 at `-O1` on x86-64 (compiled for this note; Intel syntax):

```asm
sum_x:
   0:  endbr64
   4:  test   esi,esi
   6:  jle    25            ; n <= 0 -> return 0
   8:  mov    rax,rdi       ; cursor = p
   b:  movsxd rsi,esi
   e:  lea    rcx,[rdi+rsi*8] ; end = p + n*8 bytes
  12:  mov    edx,0x0       ; s = 0
  17:  add    edx,DWORD PTR [rax]   ; s += *(int*)cursor
  19:  add    rax,0x8       ; cursor += 8 bytes
  1d:  cmp    rax,rcx
  20:  jne    17
  22:  mov    eax,edx
  24:  ret
  25:  mov    edx,0x0
  2a:  jmp    22
```

Already the compiler has erased three things: the index `i` (turned into a pointer bump by strength reduction), the struct (only "read 4 bytes at offset 0, step 8 bytes" remains), and the `for` loop (now a guarded do-while, rotated by [[Loop Optimizations]]).

**Lifted IR.** Illustrative, in the style of Remill (hand-written for this note, not tool output). Registers live in a `State` struct, memory is reached through intrinsics, and every instruction updates flags:

```llvm
define %Memory* @sub_17(%State* %st, i64 %pc, %Memory* %mem) {
  %rax  = load i64, i64* %st.rax
  %v    = call i32 @__remill_read_memory_32(%Memory* %mem, i64 %rax)
  %edx  = load i32, i32* %st.edx
  %sum  = add i32 %edx, %v
  store i32 %sum, i32* %st.edx
  ; ... six flag computations for add, mostly dead ...
  %rax2 = add i64 %rax, 8
  store i64 %rax2, i64* %st.rax
  ; ... flags for add, then cmp rax, rcx sets ZF ...
  %zf   = icmp eq i64 %rax2, %rcx
  br i1 %zf, label %blk_22, label %blk_17
}
```

After LLVM's mem2reg, instcombine and DCE, the flag computations vanish and the loads and stores of `State` fields become SSA values, which is why lifters target LLVM at all: the cleanup is free.

**Decompiled C.** Illustrative, in the style Ghidra typically prints (hand-written for this note):

```c
int sum_x(int *param_1, int param_2) {
  int iVar1 = 0;
  int *piVar2;
  if (0 < param_2) {
    piVar2 = param_1;
    do {
      iVar1 = iVar1 + *piVar2;
      piVar2 = piVar2 + 2;
    } while (piVar2 != param_1 + (long)param_2 * 2);
  }
  return iVar1;
}
```

Every part of the gap is a section below: `int *` instead of `struct pt *` is [[#Type Recovery|type recovery]] failing to see the 8-byte stride as a struct, the `do`/`while` with a guard is [[#Structuring: From Gotos to Loops|structuring]] faithfully printing the rotated loop, and `param_1`, `iVar1` are the missing names that DIRTY and LLM decompilers try to restore.

### Lifting Instructions

There are three ways to get instruction semantics, and they trade effort for trust:

| Source of semantics | Example | Strength | Weakness |
|---|---|---|---|
| Hand-written per instruction | Remill (C++ semantics compiled to bitcode), arm-tv's hand-written AArch64 lifter | Readable, fast to debug | Bugs: Dasgupta et al. found 29 in McSema's |
| Derived from a vendor spec | arm-tv's second lifter, built by partially evaluating Arm's ASL with ASLp; Sail models ([[Mechanized Language Specifications]]) | Matches the architecture's own definition | Spec coverage and the partial evaluator become the trusted base |
| Borrowed from an emulator | MirrorBall reuses QEMU's TCG semantics via S2E | Huge instruction coverage, battle-tested | Emulator-shaped IR (registers as thread-locals) that optimizers can't clean |

Remill's design is the clearest example of the first. Each instruction has a C++ **semantics function**; for `mov` it is a template that writes a zero-extended read of the source into the destination. Memory is threaded explicitly so writes are totally ordered:

```cpp
template <typename D, typename S>
DEF_SEM(MOV, D dst, const S src) {
  WriteZExt(dst, Read(src));
  return memory;
}
// push ebx; mov ebx, [esp+8] becomes:
ESP -= 4;
memory = __remill_write_memory_32(memory, ESP, EBX);
EBX = __remill_read_memory_32(memory, ESP + 0x8);
```

Every lifted block has the same signature, `Memory *f(State *state, addr_t pc, Memory *memory)`, and control transfers the lifter can't resolve (like `int 0x80`) become calls to intrinsics such as `__remill_async_hyper_call` ([Remill, Life of an Instruction](https://www.github.com/lifting-bits/remill/blob/master/docs/LIFE_OF_AN_INSTRUCTION.md)). Remill supports x86 and amd64 with AVX and AVX-512, AArch64, and 32- and 64-bit SPARC, with AArch32 in progress ([repo](https://github.com/trailofbits/remill)). McSema used Remill as its instruction lifter from version 2.0 ([Trail of Bits](https://blog.trailofbits.com/2018/01/23/heavy-lifting-with-mcsema-2-0/)). Microsoft's **llvm-mctoll** takes a different route, raising LLVM's own `MachineInstr` representation of x86-64 and Arm binaries back to IR inside the LLVM tree ([LCTES 2019 WIP](https://conf.researchr.org/details/LCTES-2019/LCTES-2019-papers/15/Raising-Binaries-to-LLVM-IR-with-MCTOLL-Work-in-progress-)).

### Recovering Control Flow

Direct jumps are easy; indirect ones are the problem. A `jmp [rax*8 + table]` from a `switch` needs value analysis to bound `rax` and find the table; a call through a function pointer or vtable may need whole-program [[Pointer and Alias Analysis]]; a tail call looks like a jump into another function. Lifters handle what they can't resolve in one of three ways:

1. **Ask a disassembler.** McSema relied on an external CFG recovered by IDA Pro or Binary Ninja, which is why MirrorBall's authors rejected McSema and Remill: those externally recovered CFGs "reintroduce the heuristics" they wanted to avoid ([MirrorBall](https://arxiv.org/pdf/2609.16423)).
2. **Emit a dispatcher.** Unresolved targets go to a runtime lookup from original address to lifted block. Sound but slow, and it blocks optimization.
3. **Lift everything.** MirrorBall's superset approach, above.

Non-returning calls are a quieter source of error: if the lifter thinks `exit()` or `error(1, ...)` returns, it invents a fall-through edge into whatever bytes come next. SAILR treats non-returning behavior per call site for this reason ([SAILR](https://adamdoupe.com/publications/sailr-usenix2024.md)).

### Structuring: From Gotos to Loops

A CFG is a graph; C wants a tree of nested statements. **Structuring** finds that tree. Classic **structural analysis** matches regions of the CFG against schemas (if-then, if-then-else, while, do-while, switch) and collapses them, emitting `goto` where nothing matches. Cifuentes' algorithm already aimed for the minimum number of gotos and merged short-circuit conditions into `&&` and `||` ([Cifuentes and Gough](https://www.cs.tufts.edu/~nr/cs257/archive/cristina-cifuentes/decompilation.pdf)). Optimized code makes matching fail often, especially when it contains [[Irreducible Control Flow]], which C's structured loops cannot express.

Three positions emerged:

| Algorithm | Idea | Gotos | Cost |
|---|---|---|---|
| Structural analysis (Hex-Rays, Ghidra, Phoenix) | Match schemas; goto on failure | Many | Least distortion where it matches |
| **DREAM** (2015) | Compute each node's *reaching condition* from the region header, sequence guarded nodes, then refine: group nodes under complementary conditions ($c$ and $\lnot c$) into if-else. Rewrite multi-entry and multi-exit loops into single-entry, single-exit ones, adding Boolean variables where needed | **Zero** on coreutils and malware ([NDSS 2015](https://www.ndss-symposium.org/wp-content/uploads/2017/09/11_4_2.pdf)) | Code no longer looks like the source |
| **SAILR** (2024) | Find which compiler passes create gotos, and *undo* them: re-duplicate condensed blocks, merge duplicated ones, revert lowered switches | Only spurious ones removed | About 0.5% more structural distance than Hex-Rays |

The reaching condition of a node $n$ from header $h$ is the disjunction over all paths of the conjunction of branch conditions taken:

$$
\text{rc}(h, n) = \bigvee_{\pi : h \leadsto n} \; \bigwedge_{e \in \pi} \text{cond}(e)
$$

*In words: the Boolean condition under which control reaches $n$. Executing each node under its reaching condition, in topological order, is always correct; DREAM's refinement then simplifies these conditions into nested ifs.*

SAILR's key observation is that the source itself has gotos (Linux 6.1 has 3,754), so "zero" is the wrong target, and that the extra ones come from a short list of GCC transformations: jump threading, software thread cache reordering and loop header copying (which *duplicate* blocks), common-subexpression elimination, switch conversion and cross jumping (which *condense* them), plus builtin inlining and switch lowering ([SAILR](https://adamdoupe.com/publications/sailr-usenix2024.md)). Its evaluation on 7,355 functions from 26 Debian packages, compiled with GCC 9.5 at `-O2`:

| Decompiler | Gotos (source has 1,367) | Mean CFG edit distance to source (lower is closer) |
|---|---|---|
| SAILR | 2,673 | 22.64 |
| Hex-Rays | 6,115 | 22.52 |
| Ghidra | 6,575 | 25.5 |
| Phoenix | 8,497 | 22.64 |
| DREAM | 0 | 45.99 |
| rev.ng | 0 | 71.29 |

*In words: DREAM and rev.ng reach zero gotos by producing code whose shape is twice to three times as far from the source as everyone else's. SAILR keeps Hex-Rays' closeness with less than half its gotos.* SAILR is implemented in angr.

### Type Recovery

Machine code operates on bit-vectors at addresses. Type recovery gathers evidence from how values are *used* and solves for types:

- `add edx, [rax]` means `rax` holds a pointer to something 4 bytes wide that is added as an integer.
- `rax += 8` in the loop means `rax` points into an array with 8-byte elements, or into a struct of size 8.
- Passing a value to `malloc`'s result position or `strlen`'s argument pins its type from a known signature.

Early systems unified type variables, so one bad fact (a zero constant later reused as a pointer, a stack slot reused for two variables) poisoned everything connected to it. **Retypd** models value flow as *subtype* constraints instead ([Noonan, Loginov and Cok, PLDI 2016](https://ar5iv.arxiv.org/html/1603.05495)). For the example loop it would generate constraints like

$$
\tau_{\texttt{rdi}} \sqsubseteq \tau_{\texttt{rax}}, \qquad \tau_{\texttt{rax}}.\mathsf{load}.\sigma_{32}@0 \sqsubseteq \tau_{\texttt{edx}}
$$

*In words: whatever `rdi` holds flows into `rax`, and loading 32 bits at offset 0 through `rax` yields something that flows into `edx`.* A bad constraint then only weakens nearby types rather than spreading. Retypd infers polymorphic signatures for functions like `memcpy`, supports recursive structs, and summarizes what is known about a value as a **sketch** of its capabilities (readable, writable, has a field at offset 8), which heuristics later turn into C types. It reported about 98% recall on pointer `const` annotations and runs inside GrammaTech's CodeSurfer for Binaries on x86, x86-64 and Arm. This is [[Type Systems and Inference]] run backwards, with the program fixed and the types unknown.

Learned models attack the parts constraints can't: **names** and **struct layouts that the code only partly touches**. DIRTY retrained a transformer on decompiler output to predict variable names and types together ([Chen et al., USENIX Security 2022](https://ar5iv.arxiv.org/html/2108.06363)). Idioms (NDSS 2026) predicts the function *and* its user-defined struct definitions jointly, using neighboring functions in the call graph as context; on its REALTYPE dataset it reached 48.7% type accuracy at `-O0` against 10.1 to 28.2% for BinSub, Retypd and TRex, though the best structural accuracy for whole struct definitions was only 15.1% ([Dramko, Le Goues and Schwartz](https://www.ndss-symposium.org/wp-content/uploads/2026-f795-paper.pdf)).

### Dynamic Lifting: Helium

Static analysis of heavily optimized, vectorized code is "nearly impossible", so **Helium** (PLDI 2015) watched the code run instead ([Mendis et al.](https://people.csail.mit.edu/jrk/helium-final.pdf)):

1. **Localize.** Run Photoshop with and without the filter and diff basic-block coverage: about 500,850 executed blocks narrowed to 3,850.
2. **Trace.** Record an instruction trace and memory dump of the filter function with DynamoRIO.
3. **Reconstruct buffers.** Group accessed addresses into regions and merge regions separated by a constant stride, recovering buffer dimensions, strides and extents.
4. **Build expression trees.** Walk back from each output value to its inputs, canonicalize, and cluster identical tree shapes.
5. **Solve for indices.** Assume affine index functions and solve linear systems to get one symbolic expression per cluster; input-dependent branches become `select` chains.
6. **Emit Halide** and autotune.

It lifted seven Photoshop CS6 filters fully and four IrfanView filters, averaging 1.75x standalone on Photoshop and 4.97x on IrfanView. It proves nothing: the lift is validated by testing, assumes the input exercises every branch, and fixes parameters such as blur radius. Closing that gap with proofs is the subject of [[Verified Lifting]].

### Lifting GPU Binaries

NVIDIA ships GPU code as SASS, an undocumented, per-architecture ISA (see [[PTX and SASS]] and [[CUDA Binary Compatibility and Fatbins]]). Before 2026 the common tools stopped short of IR: CuLifter's authors note that NVBit, SASSI and the disassemblers instrument or print SASS but do not recover analyzable LLVM IR from it.

| | NVLift (BAR 2026) | CuLifter (arXiv, Apr 2026) |
|---|---|---|
| Group | Purdue ([paper](https://www.ndss-symposium.org/wp-content/uploads/bar2026-28.pdf)) | Georgia Tech ([paper](https://arxiv.org/pdf/2604.27486)) |
| Architectures | SM75 (Turing) | SM75, SM90, SM100, SM120; legacy SM35, SM52 |
| Semantics from | PTX docs, community reverse engineering, checked by stepping in cuda-gdb | Instruction semantics plus a type-recovery pass |
| Coverage | 47 of 163 Turing instructions, about 88% of 90 million instruction occurrences in 18 NVIDIA libraries | All 11,977 kernels in eight suites (HeCBench, cuBLAS, CUTLASS, FlashAttention, cuDNN, CUDA SDK) lifted to valid LLVM IR |
| Correctness | 5 of 11 kernels match; 6 hit illegal memory accesses | 3,452 of 3,584 observable kernels (96.3%) pass, run through LLVM's CPU backend |
| Decompile to C | RetDec on the lifted IR: 7 of 10 kernels | Not a goal |

CuLifter is the clearest demonstration that **types are the crux**: SASS has one untyped register file, so it seeds candidate types from typed opcodes and propagates constraints along def-use edges to a fixpoint, inserting a bitcast where constraints conflict and preferring integers when ambiguous. It reaches 97.1% accuracy on the kind of type and 87.4% exact. With type recovery switched off, 86.9% of kernels execute incorrectly; on HeCBench the pass rate falls from 100% to 13.1%. It lifts the whole corpus in under five hours on one core, median 1.8 s per cubin, and fails mainly on transcendental approximations and floating-point reductions. Its limits: pointers are typed as 64-bit integers, packed 16-bit types are mapped to `float`, texture and SM90 cluster features are unsupported, and correctness is checked by CPU emulation, not on a GPU.

### Validating Lifters

A lifter bug silently corrupts everything downstream, so lifters are now validated like compilers ([[Compiler Testing and Fuzzing]], [[Translation Validation]]).

**Per instruction against a formal ISA.** Dasgupta et al. (PLDI 2020) symbolically executed each x86-64 instruction under their K-framework semantics (774 mnemonics, 3,155 variants) and McSema's lifted IR for it, and asked Z3 whether the two agree. Of 1,349 Haswell variants they could check, 29 failed, all confirmed as McSema bugs ([paper](https://sushant94.me/publications/20pldi.pdf)).

**Per program by composition and matching.** For whole functions they built a reference IR by stitching together the validated per-instruction IR, normalized both IRs with LLVM passes, and checked that their data-dependence graphs are isomorphic. On 2,348 functions from LLVM's single-source benchmarks, a fixed pass sequence matched 93%, and an autotuned one 2,254 (96%); program-level matching caught injected bugs that per-instruction checks would miss, such as swapped operands. Most real bugs, though, were in single instructions.

**Lifting to validate someone else.** arm-tv lifts the AArch64 assembly LLVM's backend emitted back to LLVM IR and checks it refines the backend's input with Alive2; it has two lifters, one hand-written and one derived from Arm's ASL spec ([[Translation Validation]]).

**Decompilers by differential fuzzing.** Decompile, recompile, and compare against the original: Liu and Wang's ISSTA 2020 work is an earlier example ([page](https://monkbai.github.io/publication/2020-issta-decompiler-testing)), and BIN2WRONG (Yang and Nagy, 2025) mutates source, compiler, flags and binary format together with AFL++. It found 48 semantic bugs in seven decompilers (Binary Ninja, angr, r2ghidra, Reko, Relyze, RetDec, rev.ng), 30 confirmed; 68.75% were in data, type and value recovery, 20.83% in expressions and 10.42% in control structure ([paper](https://par.nsf.gov//servlets/purl/10639403)). *The structuring papers measure the part that breaks least.*

### LLM Decompilers

Two designs:

- **End-to-end:** assembly in, C out. LLM4Decompile-End.
- **Refinement:** a classical decompiler's output in, better C out. LLM4Decompile-Ref, Idioms, SK2Decompile.

**LLM4Decompile** (EMNLP 2024) released open models from 1.3B to 33B parameters and the HumanEval-Decompile benchmark: 164 C programs, scored by **re-executability**, meaning the decompiled function recompiles and passes the original assertions. The 22B refinement model averaged 64.18% against 20.12% for raw Ghidra and 16.01% for GPT-4o; at `-O0` it reached 80.49%, falling to about 58 to 60% at `-O1` to `-O3` ([paper](https://arxiv.org/html/2403.05286v3)). Decompile-Bench (NeurIPS 2025 Datasets and Benchmarks) scaled the training and test data to millions of real binary-source function pairs ([paper](https://arxiv.org/pdf/2505.12668)). SK2Decompile (ICLR 2026) splits the job in two: recover the program's *skeleton* (structure and semantics) first, then the *skin* (names and types) ([paper](https://arxiv.org/html/2509.22114v1)).

Then the reckoning. **"When LLM Decompilers Recompile More and Preserve Less"** (Liu, Micinski and Raff, Sep 2026) fuzzes the *original* function with AFL++ and compares every candidate's observable post-state against it ([paper](https://arxiv.org/pdf/2609.05370)):

| Finding | Number |
|---|---|
| LLM4Decompile on 291 GitHub library functions: build rate | 75% (Ghidra) to **90%** |
| Same functions: behavior matches the original on all inputs | 74% (Ghidra) to **62%** |
| Candidates that passed their shipped tests but diverged on fuzzed inputs | 4.9% of 12,133 |
| Nova on HumanEval-Decompile: passing candidates that diverged | 13% |
| LLM4Decompile builds of CVE functions that no longer crash on the exploit | 25 (8.7%) |

The failure mode is qualitative, not just statistical. Classical decompilers leave their uncertainty visible (`undefined4`, `param_1`, `goto`); LLM rewrites replace it with plausible fields, types, callees and constants that compile and change behavior. For security work, a decompiler that *removes the vulnerability* from its output is worse than an ugly one.

## ***Where It Is Now***
---
*As of November 29, 2026: classical decompilers still run the field, GPU lifting is new and moving fast, learned decompilers lead the readability benchmarks, and the year's strongest result is a warning about how those benchmarks measure correctness.*

| Area | State (dated) |
|---|---|
| **Ghidra** | 12.0 (December 2025) made PyGhidra the default scripting engine ([12.0 notes](https://ghidradocs.com/12.0_PUBLIC/docs/WhatsNew.html)); 12.1 recovers C bitfields by name in reads and writes, replaced the Objective-C analyzers to resolve `objc_msgSend` targets, added a Hexagon processor and fetches DWARF from debuginfod servers ([12.1 notes](https://ghidradocs.com/12.1_PUBLIC/docs/WhatsNew.html)). The latest 12.1 patch number is not confirmed from a primary source. |
| **Practice vs research** | An August 2026 survey of 66 to 72 studies finds Ghidra and Hex-Rays still dominate practice; neural decompiler papers peaked in 2025 (13 studies); research is concentrated on GCC and Clang, x86 and x86-64, ELF; Arm, MIPS, PE, Mach-O and obfuscated code get much less attention; type recovery is the largest single task area ([Abusabha and Hwang](https://arxiv.org/pdf/2608.24955)). |
| **Structuring** | SAILR's compiler-aware approach is the state of the art for faithfulness, shipped in angr (USENIX Security 2024). |
| **GPU lifting** | NVLift (BAR, Feb 2026) and CuLifter (arXiv, Apr 2026) lift NVIDIA SASS to LLVM IR; CuLifter covers Turing through Blackwell-generation SM120 and an 11,977-kernel corpus. Neither lifts AMD GPU code; CASS, the nearest AMD work, translates to RDNA3 assembly at 37.5% accuracy rather than to IR ([CuLifter](https://arxiv.org/pdf/2604.27486)). |
| **Lifting for validation** | arm-tv (OOPSLA 2025) and riscv-tv lift backend output to validate LLVM; see [[Translation Validation]]. |
| **Static recompilation** | MirrorBall (Sep 2026) shows full static recompilation of SPECint 2006 without CFG heuristics is possible, at 3.74x mean slowdown same-ISA and 6.64x to AArch64 on 9 benchmarks; the authors call it a baseline, not production-ready ([paper](https://arxiv.org/pdf/2609.16423)). |
| **LLM decompilers** | Idioms (NDSS 2026) and SK2Decompile (ICLR 2026) lead their benchmarks on readability, types and re-executability; Decompile-Diverge (Sep 2026) shows re-executability overstates behavioral correctness and that refinement can lose vulnerabilities. |
| **Decompiler bugs** | Differential fuzzing (BIN2WRONG, 2025) keeps finding semantic bugs, mostly in type and value recovery. |

## ***Trade-offs & Open Problems***
---
*Every stage trades readability against faithfulness, and every evaluation metric captures only one side. The open problems are measurement, types, indirect control flow and trusting learned output.*

- **Readable vs faithful.** DREAM's zero gotos cost structural fidelity; SAILR keeps fidelity by keeping some gotos; LLMs maximize readability at a measurable cost in behavior. No tool gets both, and the right point depends on whether a person or a program reads the output.
- **Soundness vs coverage in CFG recovery.** Heuristic disassembly misses code or misreads data; the superset approach is sound but blows up code 49.6x and slows it 3.74x. Narrowing the superset with *sound* analysis is MirrorBall's stated next step.
- **Type recovery is the weak link.** It dominates decompiler bugs (68.75% in BIN2WRONG) and gates GPU lifting (CuLifter without it: 86.9% wrong). Whole-struct recovery is still poor: Idioms' best structural accuracy is 15.1%.
- **Optimization level is a cliff.** LLM4Decompile falls from 80% at `-O0` to about 60% at `-O1`; Idioms reports the same sharp drop from `-O0` to `-O1`. Benchmarks built at `-O0` overstate real-world accuracy.
- **What do we measure?** The 2026 survey counts only one metric designed specifically for decompilation, no standard benchmark and unreliable ground truth for optimized code ([Abusabha and Hwang](https://arxiv.org/pdf/2608.24955)). Re-executability on shipped tests misses 4.9% to 13% of divergent candidates. The same weakness of test-based oracles shows up in [[Reward Hacking in Code Benchmarks]].
- **Trusted semantics.** Every lifter's correctness rests on its instruction semantics. Spec-derived lifters (ASL, Sail) move trust to the vendor's spec; hand-written ones had 29 bugs in 1,349 checked x86 variants. For GPUs there is no public spec, so NVLift had to confirm behavior by single-stepping hardware.
- **Lifted IR is hard to optimize.** Registers kept as `State` fields or thread-locals block promotion to SSA, which is much of MirrorBall's slowdown, and memory threaded through intrinsics hides aliasing from LLVM.
- **Scope.** Obfuscated binaries, self-modifying code, JIT output, multithreaded programs and C++ exceptions are largely out of scope for research lifters (MirrorBall excludes several of these explicitly).
- **Legal and ethical uncertainty.** The survey lists it as an open socio-technical problem, alongside users' limited awareness of what decompilers get wrong.

## ***Resources***
---
*Start with Cifuentes for the architecture, SAILR for structuring today, Retypd for types, Remill's docs for how a lifter is built, and the 2026 Decompile-Diverge paper before trusting any LLM decompiler number.*

**Foundations and structuring**
- [Decompilation of Binary Programs](https://www.cs.tufts.edu/~nr/cs257/archive/cristina-cifuentes/decompilation.pdf): Cifuentes and Gough, Software: Practice and Experience 25(7), 1995 (dcc).
- [Native x86 Decompilation Using Semantics-Preserving Structural Analysis and Iterative Control-Flow Structuring](https://www.usenix.org/conference/usenixsecurity13/technical-sessions/presentation/schwartz): Schwartz, Lee, Woo and Brumley, USENIX Security 2013 (Phoenix).
- [No More Gotos](https://www.ndss-symposium.org/wp-content/uploads/2017/09/11_4_2.pdf): Yakdan et al., NDSS 2015 (DREAM).
- [Ahoy SAILR! There is No Need to DREAM of C](https://www.usenix.org/conference/usenixsecurity24/presentation/basque): Basque et al., USENIX Security 2024 ([text](https://adamdoupe.com/publications/sailr-usenix2024.md)).

**Lifters and disassembly**
- [Remill](https://github.com/trailofbits/remill) and [Life of an Instruction](https://www.github.com/lifting-bits/remill/blob/master/docs/LIFE_OF_AN_INSTRUCTION.md): Trail of Bits.
- [Heavy lifting with McSema 2.0](https://blog.trailofbits.com/2018/01/23/heavy-lifting-with-mcsema-2-0/): Trail of Bits, 2018.
- [Raising Binaries to LLVM IR with MCTOLL](https://conf.researchr.org/details/LCTES-2019/LCTES-2019-papers/15/Raising-Binaries-to-LLVM-IR-with-MCTOLL-Work-in-progress-): Yadavalli and Smith, LCTES 2019 WIP.
- [Datalog Disassembly](https://arxiv.org/abs/1906.03969): Flores-Montoya and Schulte, USENIX Security 2020 (Ddisasm).
- [No Bit Left Behind](https://arxiv.org/pdf/2609.16423): Huang, Chen, Baron and Franz, arXiv Sep 2026 (MirrorBall).
- [Helium](https://people.csail.mit.edu/jrk/helium-final.pdf): Mendis et al., PLDI 2015.

**Types and names**
- [Polymorphic Type Inference for Machine Code](https://ar5iv.arxiv.org/html/1603.05495): Noonan, Loginov and Cok, PLDI 2016 (Retypd).
- [Augmenting Decompiler Output with Learned Variable Names and Types](https://ar5iv.arxiv.org/html/2108.06363): Chen et al., USENIX Security 2022 (DIRTY).
- [Idioms](https://www.ndss-symposium.org/wp-content/uploads/2026-f795-paper.pdf): Dramko, Le Goues and Schwartz, NDSS 2026.

**GPU lifting**
- [NVLift](https://www.ndss-symposium.org/wp-content/uploads/bar2026-28.pdf): Wan, Tan and Tian, BAR 2026.
- [CuLifter: Lifting GPU Binaries to Typed IR](https://arxiv.org/pdf/2604.27486): Zhao, Pu, Jeong, Ahn and Kim, arXiv 2026.

**Validation and testing**
- [Scalable Validation of Binary Lifters](https://sushant94.me/publications/20pldi.pdf): Dasgupta, Dinesh, Venkatesh, Adve and Fletcher, PLDI 2020.
- [Translation Validation for LLVM's AArch64 Backend](https://www-old.cs.utah.edu/~regehr/papers/arm-tv.pdf): Berger et al., OOPSLA 2025 (arm-tv).
- [How Far We Have Come: Testing Decompilation Correctness of C Decompilers](https://monkbai.github.io/publication/2020-issta-decompiler-testing): Liu and Wang, ISSTA 2020.
- [BIN2WRONG](https://par.nsf.gov//servlets/purl/10639403): Yang and Nagy, 2025.

**LLM decompilation**
- [LLM4Decompile](https://arxiv.org/html/2403.05286v3): Tan et al., EMNLP 2024 ([ACL Anthology](https://aclanthology.org/2024.emnlp-main.203.pdf)).
- [Decompile-Bench](https://arxiv.org/pdf/2505.12668): NeurIPS 2025 Datasets and Benchmarks.
- [SK2Decompile](https://arxiv.org/html/2509.22114v1): ICLR 2026.
- [When LLM Decompilers Recompile More and Preserve Less](https://arxiv.org/pdf/2609.05370): Liu, Micinski and Raff, arXiv Sep 2026.

**Survey and tools**
- [The Evolution of Binary Decompilation in the Modern Era](https://arxiv.org/pdf/2608.24955): Abusabha and Hwang, arXiv Aug 2026.
- Ghidra [12.0](https://ghidradocs.com/12.0_PUBLIC/docs/WhatsNew.html) and [12.1](https://ghidradocs.com/12.1_PUBLIC/docs/WhatsNew.html) release notes.

## ***Related Notes***
---
*The compiler stages a lifter runs in reverse, the verification work that checks lifters, and the GPU notes on the ISA CuLifter reads.*

- [[Simulation Proofs for Compiler Correctness]] — Covers DeCompCert (November 2026), a decompiler for CompCert's AArch64 output with a simulation proof for each accepted result.
- [[Verified Lifting]] — Lifting loops into a DSL with a proof; Helium is its unproven ancestor.
- [[Translation Validation]] — arm-tv and riscv-tv lift backend output back to IR to check it.
- [[Irreducible Control Flow]] — Why optimized binaries resist structuring into C loops.
- [[Control-Flow Structurization]] — The same graph-to-structure problem on GPUs, where it is required for divergence.
- [[Loop-Nesting Forests]] — Finding loops in arbitrary CFGs, the first step of structuring.
- [[Jump Threading]] — One of the optimizations SAILR undoes because it creates gotos.
- [[Type Systems and Inference]] — Retypd is type inference with subtyping, run on machine code.
- [[Dataflow Analysis]] — How lifters remove dead flags and decompilers rebuild expressions.
- [[SSA Form]] — What lifted register state becomes after cleanup.
- [[Intermediate Representations]] — LLVM IR, p-code and the other IRs lifters target.
- [[LLVM]] — Remill, McSema, llvm-mctoll and CuLifter all emit LLVM IR.
- [[Pointer and Alias Analysis]] — Resolving indirect calls and jumps in binaries.
- [[Vulnerability Reachability Analysis]] — Binary call graphs used to check whether a patched library function is reachable.
- [[Calling Conventions and ABIs]] — What a lifter must assume at every call and return.
- [[Stack Unwinding and Exception Tables]] — Metadata that survives stripping and helps find functions.
- [[Mechanized Language Specifications]] — Sail and ASL ISA models that spec-derived lifters are built from.
- [[Compiler Testing and Fuzzing]] — Differential testing, now applied to decompilers.
- [[Reward Hacking in Code Benchmarks]] — Test-based oracles overstating correctness, the same flaw as re-executability.
- [[Program Synthesis]] — Helium and verified lifting search for a program that matches observed behavior.
- [[Dynamic Binary Translation]] — Translating binaries at run time (QEMU, DynamoRIO) instead of lifting them ahead of time.
- [[Cross-Architecture Binaries and Emulation]] — Rosetta 2 and Arm64EC, production static and dynamic translation.
- [[PTX and SASS]] — The NVIDIA ISA that NVLift and CuLifter lift.
- [[CUDA Binary Compatibility and Fatbins]] — Where SASS lives inside a CUDA binary.
- [[Inlining]] — How much code compilers inline at each optimization level, which decompilers and binary similarity tools must undo.
- [[Division by Constants and Strength Reduction]] — What the magic numbers in disassembly mean and how to get the divisor back.
- [[Verified Assembly and Machine-Code Proofs]] — Lifting with a proof attached: decompilation into logic, Isla traces, and what can be proved about a binary.
