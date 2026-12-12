---
tags:
  - compilers
  - predication
  - if-conversion
  - conditional-faulting
  - masked-loads
  - first-faulting-loads
  - hyperblock
  - psi-ssa
  - ia-64
  - apx
  - avx-512
  - sve
  - rvv
  - vectorization
  - llvm
  - gcc
status: complete
sources:
  - https://doi.org/10.1145/567067.567085
  - https://web.eecs.umich.edu/~mahlke/courses/583f25/lectures/583L4.pdf
  - https://web.eecs.umich.edu/~mahlke/courses/583f18/reading/mahlke_micro92.pdf
  - https://www.cl.cam.ac.uk/teaching/0304/CompArch/ia64-tut1.pdf
  - https://microarch.org/micro34/abstracts/stoutchinin.html
  - https://arxiv.org/pdf/0705.2126
  - https://www.cs.princeton.edu/courses/archive/spring24/cos217/reading/ArmInstructionSetOverview.pdf
  - https://www.theregister.com/2024/04/12/gcc_14_sinks_itanic
  - https://arxiv.org/pdf/1803.06185
  - https://www.scs.stanford.edu/~zyedidia/arm64/ldff1b_z_p_br.html
  - https://doc.rust-lang.org/core/arch/aarch64/fn.svldnf1_s8.html
  - https://fprox.substack.com/p/riscv-vector-extension-part5-2-load-store-memory
  - https://docs.riscv.org/reference/isa/unpriv/v-st-ext.html
  - https://LLVM.org/devmtg/2013-11/slides/Demikhovsky-Poster.pdf
  - https://arxiv.org/pdf/2304.07940
  - https://kanrobert.github.io/rfc/All-about-APX-conditional-ISA
  - https://cdrdv2-public.intel.com/861610/355828-007-intel-apx-spec.pdf
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240624/1392499.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240617/1386618.html
  - https://github.com/llvm/llvm-project/pull/118946
  - https://github.com/llvm/llvm-project/pull/242389
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Utils/SimplifyCFG.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86TargetTransformInfo.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86.td
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassBuilderPipelines.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/docs/LangRef.md
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20250310/1586997.html
  - https://github.com/llvm/llvm-project/pull/128593
  - https://github.com/llvm/llvm-project/pull/152422
  - https://github.com/llvm/llvm-project/pull/151300
  - https://github.com/llvm/llvm-project/pull/229027
  - https://github.com/llvm/llvm-project/pull/156470
  - https://github.com/llvm/llvm-project/pull/238045
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20250331/1599413.html
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/LoopVectorizationLegality.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VPlanTransforms.cpp
  - https://discourse.llvm.org/t/rfc-supporting-more-early-exit-loops/84690
  - https://www.mail-archive.com/gcc-patches@gcc.gnu.org/msg343357.html
  - https://inbox.sourceware.org/gcc-patches/1d06e4aa-6e76-4e8a-b9bb-3ec6af05c779@gmail.com/T
  - https://gcc.gnu.org/gcc-15/changes.html
  - https://gcc.gnu.org/gcc-16/changes.html
  - https://go.mail-archive.com/gcc-patches@gcc.gnu.org/msg354863.html
  - https://developer.arm.com/community/arm-community-blogs/b/tools-software-ides-blog/posts/p1-gcc-14
  - https://github.com/gcc-mirror/gcc/blob/master/gcc/tree-vect-data-refs.cc
created: 2026-11-29
updated: 2026-11-29
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Guards, Predicates and Masks|Guards, Predicates and Masks]]
    - [[#From Control Dependence to Predicates|From Control Dependence to Predicates]]
    - [[#Why Memory Is the Hard Part|Why Memory Is the Hard Part]]
    - [[#Suppress, Defer or Truncate|Suppress, Defer or Truncate]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Full Predication - IA-64, Hyperblocks and Psi-SSA|Full Predication - IA-64, Hyperblocks and Psi-SSA]]
    - [[#Scalar Conditional Faulting - Intel APX CFCMOV|Scalar Conditional Faulting - Intel APX CFCMOV]]
    - [[#Masked Vector Memory - AVX-512, SVE and RVV|Masked Vector Memory - AVX-512, SVE and RVV]]
    - [[#Measured - One Guarded Gather, Four Targets|Measured - One Guarded Gather, Four Targets]]
    - [[#First-Faulting Loads - Loops That Stop on Data|First-Faulting Loads - Loops That Stop on Data]]
    - [[#Early-Exit Vectorization in LLVM and GCC|Early-Exit Vectorization in LLVM and GCC]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Predication runs an instruction under a guard instead of branching around it. Arithmetic is easy to guard; memory is not, because a load or store on the wrong path can fault. Conditional faulting is the family of hardware features that let a compiler run such memory operations anyway, with the fault switched off for the lanes or paths that should not have run.*

- **The idea.** [[Branch Lowering and If-Conversion|If-conversion]] turns "do this only if `c`" into "do this under predicate `c`". For `x = a + b` a [[Branch Lowering and If-Conversion|select]] is enough. For `x = *p` it is not: if `p` is only valid when `c` holds, loading it unconditionally can crash the program. Compilers therefore leave most guarded loads and almost all guarded stores as branches unless the hardware can *suppress the fault* when the guard is false.
- **Three hardware answers.** *Full predication* guards every instruction (IA-64's 64 predicate registers, 32-bit Arm). *Scalar conditional faulting* guards a few instructions: Intel APX's `CFCMOV` loads or stores only when its condition holds and suppresses the fault otherwise. *Masked vector memory* guards each lane: AVX-512's `k` registers, SVE's `p` registers and RVV's `v0` mask keep masked-off lanes from touching memory at all. A fourth kind, *first-faulting loads* (SVE `LDFF1`, RVV `vle*ff.v`), lets a vector load run off the end of a buffer: only the first lane may fault, and the hardware reports how many lanes really loaded.
- **In the compiler.** LLVM IR has no predicated instructions; it has `select`, `llvm.masked.load`/`store` (masked-off lanes "are not accessed"), the vector-predication `llvm.vp.*` family and, since August 2025, `llvm.vp.load.ff` for first-faulting loads. SimplifyCFG hoists a guarded scalar load or store into a one-lane `<1 x i1>` masked operation when the target says it has conditional faulting. Theory has a predicated SSA too: Psi-SSA (MICRO 2001).
- **Measured here (Clang 18).** One loop, `if (idx[i] >= 0) a[i] = b[idx[i]];`, compiled four ways: AVX-512 became a masked gather plus a masked store, RVV became `vluxei64.v ... v0.t` plus `vse32.v ... v0.t`, and both AVX2 and SVE on Neoverse V1 stayed scalar because the cost model said vectorizing "is not beneficial". A hand-written SVE `strlen` with `svldff1` compiled to a seven-instruction `setffr`/`ldff1b`/`rdffr` loop.
- **As of 29 November 2026.** LLVM turned on APX's `CF` feature by default on 25 November 2026, but only the register form of `CFCMOV`; the memory form, the one that suppresses faults, is gated behind a tuning flag "which no CPU sets". GCC master has no `CFCMOV` support. For loops that stop on data, `vp.load.ff` is in LLVM but the patches that make the vectorizer use it (RISC-V) or add an SVE equivalent are still open; GCC 15 and 16 vectorize such loops by peeling for alignment instead.

## ***The Problem***
---
*Three small loops show what blocks if-conversion: a load that is only valid on one path, a store that must not happen on the other path, and a loop that does not know where its data ends.*

```c
// 1. Guarded load: p may be NULL when c is false
int x = 0; if (c) x = *p;

// 2. Guarded gather and store: idx[i] < 0 means "no entry"
for (int i = 0; i < n; i++)
  if (idx[i] >= 0) a[i] = b[idx[i]];

// 3. Data-dependent exit: the length is found by reading
size_t i = 0; while (s[i] != 0) i++;
```

Turning each into straight-line or vector code means executing memory operations whose guard has not been checked yet, or for elements the scalar loop would never reach. Each operation carries a different hazard:

| Operation | Hazard if run when the guard is false | What the hardware must provide |
|---|---|---|
| **Load** | Page fault or segmentation fault on an invalid address (`NULL`, past the end of an array, a negative index) | Suppress the fault for inactive lanes, or defer it until someone uses the value |
| **Store** | Corrupts memory the program never meant to write, and cannot be undone | Do not perform the write at all for inactive lanes |
| **Divide, FP op** | Divide-by-zero trap, floating-point exception flags | Masked arithmetic, or exceptions suppressed for inactive lanes |
| **Load past a data-dependent end** | Reading beyond the last valid byte, possibly into an unmapped page | Stop at the first bad lane and say how far it got |

Without such hardware, the compiler can only if-convert a memory operation it can *prove* is safe, for example a load from a stack object or a global array of known size (see [[Undefined Behavior and Compiler Semantics]] for why speculated loads also need well-defined semantics). Everything else stays a branch. In vector code that means no vectorization at all: a loop with a guarded load either becomes masked or stays scalar.

## ***Foundations***
---
*Four ideas carry the topic: what a guard, predicate and mask are; how control dependence becomes a predicate; why memory, not arithmetic, is the real obstacle; and the three ways hardware deals with a fault that should not happen.*

### Guards, Predicates and Masks

*A predicate is a one-bit register that says whether an instruction takes effect. A mask is a vector of such bits, one per lane. What differs between ISAs is how many there are, which instructions can use them, and what happens to the destination of a lane that is switched off.*

| ISA | Guard storage | What can be guarded | Inactive lanes or false guard |
|---|---|---|---|
| **IA-64 (Itanium)** | 64 one-bit predicate registers `p0`–`p63`; compares write a predicate *and its complement* ([Knies, Hot Chips 1999](https://www.cl.cam.ac.uk/teaching/0304/CompArch/ia64-tut1.pdf)) | Almost every instruction | Instruction is squashed: no effect |
| **AArch32** | Condition flags, a 4-bit condition on every instruction, `IT` blocks in Thumb | Every instruction | Squashed; A64 removed this ([ARMv8 overview](https://www.cs.princeton.edu/courses/archive/spring24/cos217/reading/ArmInstructionSetOverview.pdf)) |
| **x86 APX** | Condition flags | `CFCMOV` (load, store, register move) and `CCMP`/`CTEST` | `CFCMOV`: memory faults suppressed ([Kan, 2023](https://kanrobert.github.io/rfc/All-about-APX-conditional-ISA)) |
| **AVX, AVX2** | A vector register's sign bits | Only `vmaskmov`/`vpmaskmov` loads and stores, and gathers | Load: zero; store: lane not written |
| **AVX-512** | 8 mask registers `k0`–`k7` | Almost every instruction | *Merging* (keep old value) or *zeroing* with `{z}` ([Demikhovsky, 2013](https://LLVM.org/devmtg/2013-11/slides/Demikhovsky-Poster.pdf)) |
| **SVE** | 16 predicate registers `p0`–`p15`; only `p0`–`p7` may govern memory and arithmetic ([Stephens et al., 2017](https://arxiv.org/pdf/1803.06185)) | Almost every instruction | Merging `/m` or zeroing `/z`; loads zero inactive elements |
| **RVV 1.0** | `v0` as mask, plus the `vl` length register | Most instructions via the `vm` bit | Mask- and tail-*agnostic* (`ma`, `ta`) lets hardware leave anything there |

Two terms recur. A **governing predicate** decides which lanes an instruction acts on. **Agnostic** inactive lanes are a contract that the program will not read them, which frees the hardware from preserving them.

### From Control Dependence to Predicates

*If-conversion assigns every basic block a predicate that is true exactly when control would have reached that block, then replaces branches with predicate definitions. The predicate comes from control dependence: which branches decide whether the block runs.*

The algorithm usually taught is Park and Schlansker's **RK** construction. It computes each block's *control dependence set* from the post-dominator tree, creates one predicate per distinct set (the set **K**), and guards every instruction in block `bb` with its predicate **R(bb)** ([EECS 583, 2025](https://web.eecs.umich.edu/~mahlke/courses/583f25/lectures/583L4.pdf)). Branches become compare-to-predicate instructions (`cmpp` in the lecture's notation), which can write two predicates at once. A source-level diamond:

```text
// before                         // after if-conversion
    bgt a, 0, L1                  p2, p3 = cmpp.UN.UC (a > 0) if T
    div e, f, g                   div e, f, g if p3
    jump L2                       add e, f, g if p2
L1: add e, f, g
L2: ...
```

*(From the EECS 583 lecture's example.)* `UN` writes the compare result and `UC` its complement; both write 0 when their own guard is false. When a block is reachable along several paths, its predicate is the OR of several conditions, which needs **OR-type** predicates that accumulate. Only acyclic regions can be converted: a loop still needs a branch back to its header.

In equation form, if block $b$ is control dependent on edges $e_1, \dots, e_k$, and edge $e_j$ is taken when its branch is reached and its condition $c_j$ holds, then

$$
R(b) \;=\; \bigvee_{j=1}^{k} \big( R(\mathrm{src}(e_j)) \wedge c_j \big)
$$

*In words: a block runs if any branch that controls it was reached and went its way.*

### Why Memory Is the Hard Part

*Once arithmetic is predicated or turned into `select`, the remaining branches are almost all guarding memory. The compiler may only remove them if it can prove the access safe or the hardware makes an unsafe access harmless.*

A load is **safe to speculate** when its address is known to be dereferenceable at that point, for any value the program could have. LLVM's `isSafeToSpeculativelyExecute` and `isDereferenceableAndAlignedInLoop` check this from allocation sizes, `dereferenceable` attributes and alignment. A store is never safe to speculate in this sense: even if the address is valid, writing it on the wrong path changes memory. That is why middle-end if-conversion turns `if (c) x = a; else x = b;` into a `select` but leaves `if (c) *p = v;` as a branch on targets without masked or conditional stores (see [[Branch Lowering and If-Conversion#Triangles, Diamonds and What Can Be Speculated|Triangles, Diamonds and What Can Be Speculated]]).

Vector code makes this worse. A vector iteration touches VF elements at once, so a loop that the scalar code would stop at element 3 still reads elements 4 to 15. If those cross into an unmapped page, the vector version faults where the scalar program did not.

### Suppress, Defer or Truncate

*Hardware has found three ways to let a memory operation run without letting its fault escape. Each matches a different compiler problem.*

| Strategy | How it works | Examples | What it lets the compiler do |
|---|---|---|---|
| **Suppress** | Inactive lanes or false-guarded instructions perform no access, so they cannot fault | AVX-512 / SVE / RVV masked loads and stores, AVX `vmaskmov`, APX `CFCMOV` | If-convert guarded loads and stores; vectorize loops with conditional memory ops |
| **Defer** | The load runs early; a fault sets a poison bit on the result instead of trapping; a later check traps or jumps to recovery code | IA-64 `ld.s` + NaT bit + `chk.s` ([Knies, 1999](https://www.cl.cam.ac.uk/teaching/0304/CompArch/ia64-tut1.pdf)) | Hoist loads above the branch that guards them (control speculation) |
| **Truncate** | The first lane faults normally; a fault in any later lane stops the load there and reports how many lanes succeeded | SVE `LDFF1` + FFR, RVV `vle*ff.v` + `vl` | Vectorize loops whose length is found by reading (`strlen`, `find`) |

Suppression needs to know the guard before the access. Deferral and truncation do not: they let the access run first and sort out validity afterwards.

## ***How We Got Here***
---
*Predication began as a vectorization trick, became the centerpiece of EPIC and VLIW compilers, was dropped by mainstream scalar ISAs once branch predictors got good, and came back lane by lane in vector ISAs and fault by fault in x86 APX.*

```mermaid
timeline
    title Predication and conditional faulting
    1983 : Allen et al. - if-conversion for vectorization
    1991 : Park and Schlansker - RK predicate assignment
    1992 : Mahlke et al. - hyperblocks
    1999 : IA-64 - predicates, ld.s, NaT, chk.s
    2001 : Psi-SSA (MICRO-34)
    2011 : ARMv8 A64 drops general predication
    2013 : LLVM masked load and store intrinsics for AVX-512
    2017 : SVE - predicates, first-faulting loads, FFR
    2023 : Intel APX - CFCMOV
    2024 : LLVM SimplifyCFG hoists conditional loads and stores
    2025 : vp.load.ff, GCC 15 early-break vectorization
    2026 : LLVM enables APX CF (register form only)
```

| Year | Milestone | Why it mattered |
|---|---|---|
| 1983 | Allen, Kennedy, Porterfield, Warren, *Conversion of Control Dependence to Data Dependence* ([POPL](https://doi.org/10.1145/567067.567085)) | If-conversion invented so vectorizers could handle loops with `if` |
| 1991 | Park and Schlansker's RK algorithm (as taught in [EECS 583](https://web.eecs.umich.edu/~mahlke/courses/583f25/lectures/583L4.pdf)) | Systematic predicate assignment from control dependence, from HP Labs |
| 1992 | Mahlke et al., hyperblocks ([MICRO-25](https://web.eecs.umich.edu/~mahlke/courses/583f18/reading/mahlke_micro92.pdf)) | Selective if-conversion: include frequent paths, exclude rare or hazardous ones |
| 1999 | IA-64 described at Hot Chips ([Knies](https://www.cl.cam.ac.uk/teaching/0304/CompArch/ia64-tut1.pdf)) | Full predication plus control speculation (`ld.s`/`chk.s`) and data speculation (`ld.a`/ALAT) in a commercial ISA |
| 2001 | Stoutchinin, *Efficient Static Single Assignment Form for Predication* ([MICRO-34](https://microarch.org/micro34/abstracts/stoutchinin.html)) | ψ-functions let SSA optimizations work on predicated code |
| 2011 | ARMv8 removes predication from A64 ([overview](https://www.cs.princeton.edu/courses/archive/spring24/cos217/reading/ArmInstructionSetOverview.pdf)) | "Modern branch predictors work well enough"; only `CSEL` and `CCMP` survive |
| 2013 | Intel proposes masked memory intrinsics for LLVM ([Demikhovsky poster](https://LLVM.org/devmtg/2013-11/slides/Demikhovsky-Poster.pdf)) | "Predicated memory accesses in LLVM IR would be helpful!": the origin of `llvm.masked.load`/`store` |
| 2017 | Stephens et al., *The ARM Scalable Vector Extension* ([IEEE Micro](https://arxiv.org/pdf/1803.06185)) | Predicate-driven loops, first-faulting loads and the FFR as first-class compiler targets |
| 2023 | Intel APX conditional ISA explained by its LLVM author ([Kan](https://kanrobert.github.io/rfc/All-about-APX-conditional-ISA)); Linux 6.7 removes IA-64 and GCC 14 declares it obsolete ([The Register](https://www.theregister.com/2024/04/12/gcc_14_sinks_itanic)) | Conditional faulting arrives on x86 as full predication leaves the toolchains |
| 2024 | LLVM SimplifyCFG hoists loads and stores with conditional faulting ([PR 96878](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240624/1392499.html)); `store(cmov(load))` becomes a conditional store ([PR 118946](https://github.com/llvm/llvm-project/pull/118946)); GCC `CFCMOV` if-conversion patches posted ([gcc-patches](https://www.mail-archive.com/gcc-patches@gcc.gnu.org/msg343357.html)) | Compilers start using scalar conditional faulting |
| 2025 | `llvm.vp.load.ff` merged ([PR 128593](https://github.com/llvm/llvm-project/pull/128593)); LLVM vectorizes early-exit loops over known objects ([PR 133099](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20250331/1599413.html)); GCC 15 vectorizes early exits by peeling for alignment ([GCC 15](https://gcc.gnu.org/gcc-15/changes.html)) | Loops that stop on data become vectorizable |
| 2026 | LLVM enables APX `CF` by default but gates memory-form `CFCMOV` ([PR 242389](https://github.com/llvm/llvm-project/pull/242389)) | Register form in production; fault suppression still opt-in |

## ***How It Works***
---
*Five mechanisms, from oldest to newest: full predication and its SSA form; scalar conditional faulting on x86; masked vector memory; first-faulting loads; and how vectorizers use them for loops that exit on data.*

### Full Predication - IA-64, Hyperblocks and Psi-SSA

*With full predication, if-conversion is universal: any acyclic region can become one block. The compiler's job shifts from "can I convert this?" to "should I?", and its IR needs a way to say that two definitions of one variable live under different predicates.*

**Hyperblocks.** Converting everything wastes issue slots on paths that rarely run. Mahlke et al. defined a hyperblock as "a set of predicated basic blocks" where "control may only enter from the top, but may exit from one or more locations", and chose blocks by execution frequency, size and hazards such as calls and unresolvable memory accesses ([MICRO 1992](https://web.eecs.umich.edu/~mahlke/courses/583f18/reading/mahlke_micro92.pdf)). The EECS 583 heuristics still summarize the choice: resource use adds up across paths, dependence height is the maximum across paths, and hazards should be excluded unless they sit on the main path ([lecture](https://web.eecs.umich.edu/~mahlke/courses/583f25/lectures/583L4.pdf)). Hyperblocks pair with the superblocks and trace scheduling described in [[Instruction Scheduling]].

**Control speculation on IA-64.** Predication handles the arithmetic; IA-64 handled the faulting load separately. `ld.s` performs the load early and, if it would fault, sets the destination register's 65th bit, the **NaT** ("not a thing") bit, instead of trapping. NaT propagates through arithmetic. A `chk.s` placed where the original load was checks the bit and branches to recovery code that redoes the load non-speculatively ([Knies, Hot Chips 1999](https://www.cl.cam.ac.uk/teaching/0304/CompArch/ia64-tut1.pdf)). This is the *defer* strategy: the compiler can hoist `x = *p` above `if (c)` and pay for the fault only if the program really needed the value.

**Psi-SSA.** After if-conversion there is no join point, so a φ-function has nowhere to go. Stoutchinin's ψ-function "merges values that are defined under different predicates" in a single block ([de Ferrière, 2007](https://arxiv.org/pdf/0705.2126); original [MICRO-34, 2001](https://microarch.org/micro34/abstracts/stoutchinin.html)):

```text
// before if-conversion          // after if-conversion
if (p) a = op1;                  p?  a = op1
else   b = op2;                  !p? b = op2
x = phi(a, b)                    x = psi(p?a, !p?b)
```

Argument order records which definition came last, so overlapping predicates resolve to the later one. With ψ, constant propagation, dead-code elimination and register allocation can work on predicated code as on ordinary SSA (see [[SSA Form]]).

### Scalar Conditional Faulting - Intel APX CFCMOV

*APX adds conditional moves whose memory operand is only touched when the condition holds. A guarded scalar load or store can then become one instruction with no branch, if the compiler chooses to use it.*

**The instruction.** APX promotes `CMOV` to EVEX encodings and adds `CFCMOVcc`. Its author for LLVM, Shengchen Kan, describes the "CF" as meaning "all memory faults are suppressed when the condition code evaluates to false and the r/m operand is a memory operand" ([Kan, 2023](https://kanrobert.github.io/rfc/All-about-APX-conditional-ISA)). With a memory source it is a conditional load; with a memory destination it is a conditional store; with registers only it is a zeroing register-to-register `CMOV`. The full definition is section 8.2 of the [APX specification, revision 7.0](https://cdrdv2-public.intel.com/861610/355828-007-intel-apx-spec.pdf). The companion `CCMP`/`CTEST` set flags conditionally, but unlike `CFCMOV` a false condition does not suppress a fault from their memory operand.

Kan's example turns a guarded copy into two instructions after the compare:

```c
if (*p > n) *p = *q;
```

```asm
# after comparing *p with n (from Kan's post, not compiled here)
cfcmovgl  (%rsi), %eax      # load *q only if greater; no fault otherwise
cfcmovgl  %eax, (%rdi)      # store to *p only if greater
```

**The LLVM pipeline.** Three pieces cooperate:

1. **SimplifyCFG** hoists simple (non-volatile, non-atomic) loads and stores out of the arms of a branch into masked one-lane operations, if the target reports `hasConditionalLoadStoreForType`. The branch condition becomes a `<1 x i1>` mask, and the other arm uses its negation ([PR 96878](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240624/1392499.html)). On LLVM main the options `simplifycfg-hoist-loads-with-cond-faulting` and `-stores-` default to true, the threshold `hoist-loads-stores-with-cond-faulting-threshold` is 6, and the default pipeline enables the hoisting in its late SimplifyCFG run ([SimplifyCFG.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Utils/SimplifyCFG.cpp), [PassBuilderPipelines.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassBuilderPipelines.cpp), read 29 November 2026).
2. **The X86 cost hook** answers yes only for 16-, 32- and 64-bit integers (and one-element vectors of them), and only if the subtarget has `CF` *and* `prefer-cf-mem-operand` ([X86TargetTransformInfo.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86TargetTransformInfo.cpp)).
3. **Instruction selection** turns the one-lane masked operations into `CLOAD`/`CSTORE` nodes and `CFCMOV`, and a DAG combine rewrites `store(cmov(load x), y)` into a conditional store ([PR 118946](https://github.com/llvm/llvm-project/pull/118946)).

The IR transformation, written by hand in the shape of the PR's tests (illustrative, not run here because Clang 18 predates the pass):

```llvm
; before: load only on the 'then' path
then:
  %v = load i32, ptr %p, align 4
  br label %join
join:
  %x = phi i32 [ %v, %then ], [ 0, %entry ]

; after SimplifyCFG with conditional faulting
  %m  = bitcast i1 %c to <1 x i1>
  %v1 = call <1 x i32> @llvm.masked.load.v1i32.p0(ptr align 4 %p, <1 x i1> %m, <1 x i32> poison)
  %v  = bitcast <1 x i32> %v1 to i32
  %x  = select i1 %c, i32 %v, i32 0
```

The one-lane vector is a trick: `llvm.masked.load` already has exactly the semantics needed, "the masked-off lanes are not accessed" ([LangRef](https://github.com/llvm/llvm-project/blob/main/llvm/docs/LangRef.md)), so no new IR instruction was required.

**GCC.** Intel's 2024 patches add a `cfmovcc` optab and teach the RTL if-converter two new cases: a load from possibly-trapping memory on one arm becomes a conditional move (`noce_try_cmove_load_mem_notrap`), and a store to possibly-trapping memory with a register source becomes a conditional store (`noce_try_cmove_store_mem_notrap`) ([gcc-patches](https://www.mail-archive.com/gcc-patches@gcc.gnu.org/msg343357.html)). GCC 15 shipped "all of new feature support for Intel APX except for CFCMOV" ([GCC 15](https://gcc.gnu.org/gcc-15/changes.html)), and on 29 November 2026 GCC master's `optabs.def`, `ifcvt.cc` and `i386.md` contained no `CFCMOV` support.

### Masked Vector Memory - AVX-512, SVE and RVV

*Per-lane masks are the most widely used form of conditional faulting today. They make a vector load or store act only on the lanes whose guard is true, which is what lets a vectorizer handle `if` inside a loop and a partial last iteration.*

**IR semantics.** `llvm.masked.load` is "equivalent to a regular vector load instruction followed by a 'select' between the loaded and the passthru values, predicated on the same mask, except that the masked-off lanes are not accessed", which "prevents exceptions on memory accesses to masked-off lanes". Only masked-on lanes need to be in bounds of an allocation, and masked-off lanes "are also not considered accessed for the purpose of data races or `noalias` constraints" ([LangRef](https://github.com/llvm/llvm-project/blob/main/llvm/docs/LangRef.md)). Targets without masked memory may lower it to branches around scalar loads. `llvm.masked.gather`/`scatter` do the same for indexed access, and the `llvm.vp.*` family adds an explicit vector length (EVL) operand for RVV-style strip-mining (see [[Vectorization#Tails, Epilogues and Masked Loops|Tails, Epilogues and Masked Loops]]).

**What hardware does with a masked-off lane that points at bad memory.** It must not fault, but it may be slow. Choi, Kim and Shin found that AVX/AVX2 `vmaskmov` loads and stores "can suppress the exceptions caused by invalid or inaccessible memory accesses", but "trigger a microcode assist" when they do: on Ice Lake a masked access to a mapped user page averaged about 13 cycles and to an unmapped page about 110 ([arXiv 2304.07940](https://arxiv.org/pdf/2304.07940)). They used that timing difference to break kernel address-space randomization, so fault suppression is also a side channel (see [[Transient Execution Attacks and Mitigations]]).

### Measured - One Guarded Gather, Four Targets

*The same loop, compiled by Clang 18.1.3 with `-O2`/`-O3` on 29 November 2026 for four vector ISAs. Two targets vectorized it with masks; two kept the branch because their cost models judged masked gathers too expensive. Assembly only; none of it was run.*

```c
void guarded(int *restrict a, const int *restrict b, const int *restrict idx, int n) {
  for (int i = 0; i < n; i++)
    if (idx[i] >= 0)
      a[i] = b[idx[i]];      // b[-1] would be out of bounds: must not be read
}
```

The gather is the dangerous part: for a negative `idx[i]` the address is invalid, so a vectorizer may only gather under a mask.

**AVX-512** (`-O2 -march=skylake-avx512 -mprefer-vector-width=512`), main loop, 16 elements per trip:

```asm
vpcmpltd   (%rdx,%r9), %zmm0, %k1          # k1 = lanes with idx >= 0 (zmm0 = -1)
vpmovzxdq  (%rdx,%r9), %zmm1                # widen indices, low 8
vpmovzxdq  32(%rdx,%r9), %zmm2              # widen indices, high 8
kshiftrw   $8, %k1, %k2                     # mask for the high half
vpgatherqd (%rsi,%zmm2,4), %ymm3 {%k2}      # gather only active lanes
kmovq      %k1, %k2                         # gathers consume their mask, so copy it
vpgatherqd (%rsi,%zmm1,4), %ymm2 {%k2}
vinserti64x4 $1, %ymm3, %zmm2, %zmm1
vmovdqu32  %zmm1, (%rdi,%r9) {%k1}          # masked store: inactive a[i] untouched
```

**RVV** (`-O3 --target=riscv64-linux-gnu -march=rv64gcv`), main loop:

```asm
vl2re32.v  v8, (a4)                 # load idx
vmsgt.vi   v0, v8, -1               # v0 = idx > -1
vsetvli    zero, zero, e64, m4, ta, ma
vzext.vf2  v12, v8                  # widen to 64-bit offsets
vsll.vi    v8, v12, 2               # scale by 4
vsetvli    zero, zero, e32, m2, ta, ma
vluxei64.v v12, (a1), v8, v0.t      # masked indexed load (gather)
vse32.v    v12, (a5), v0.t          # masked store
```

**AVX2** (`-O2 -march=haswell`) has masked gathers and `vpmaskmovd` stores, but the vectorizer chose a 4x unrolled scalar loop with a `js` branch per element. **SVE** (`-O3 -mcpu=neoverse-v1`) likewise stayed scalar, with the remark "the cost-model indicates that vectorization is not beneficial". The masks were available on both; what decided the outcome was the modeled cost of gathers on those cores (see [[Microarchitectural Performance Models]]).

### First-Faulting Loads - Loops That Stop on Data

*A loop like `strlen` does not know how far it may read until it has read. A first-faulting load lets one vector load go as far as memory allows and reports where it had to stop, so the loop can check only the lanes that are real.*

**SVE.** `LDFF1*` loads under a governing predicate. The first active element is accessed normally and can fault; later elements use a non-faulting access, and on a suppressed fault the instruction clears the corresponding bit of the **first-fault register (FFR)** and every bit after it ([Stephens et al.](https://arxiv.org/pdf/1803.06185); [LDFF1B pseudocode](https://www.scs.stanford.edu/~zyedidia/arm64/ldff1b_z_p_br.html)). Inactive elements "will not cause a read from Device memory or signal a fault, and are set to zero". Lanes past a cleared FFR bit hold "CONSTRAINED UNPREDICTABLE" values, so software must read FFR (`RDFFR`) and only use lanes it marks. SVE also has `LDNF1*`, non-faulting loads where no element traps, governed the same way ([svldnf1 docs](https://doc.rust-lang.org/core/arch/aarch64/fn.svldnf1_s8.html)).

Formally, with active lanes $A$ and first active lane $a_0$: if lane $a_0$ would fault, the instruction traps. Otherwise let

$$
k \;=\; \min\big(\{\, j \in A \mid \text{access to lane } j \text{ would fault} \,\} \cup \{\mathrm{VL}\}\big),
\qquad \mathrm{FFR}_j \leftarrow \mathrm{FFR}_j \wedge [\, j < k \,]
$$

*In words: everything before the first bad lane is loaded and marked valid, and nothing from that lane onward can be trusted. The hardware may also stop earlier for any reason, which is why `k` is "at most" the first faulting lane in practice.*

**RVV.** Unit-stride fault-only-first loads (`vle8ff.v` and friends) work the same way with the `vl` register: "if an exception occurs on the first element ... vl is left unchanged and a trap is taken", otherwise "the trap is not taken and vl is modified to the index of the trapping elements" ([fprox summary of RVV 1.0](https://fprox.substack.com/p/riscv-vector-extension-part5-2-load-store-memory); [RVV spec](https://docs.riscv.org/reference/isa/unpriv/v-st-ext.html)).

**A worked example.** `strlen` written with the SVE ACLE intrinsics, compiled with Clang 18 (`-O2 -march=armv8-a+sve`; illustrative, compiled but not run):

```c
size_t sve_strlen(const char *s) {
  size_t i = 0;
  svbool_t all = svptrue_b8();
  for (;;) {
    svsetffr();                                            // FFR = all true
    svuint8_t v  = svldff1_u8(all, (const uint8_t *)s + i); // may stop early
    svbool_t ok  = svrdffr();                              // lanes really loaded
    svbool_t nul = svcmpeq_n_u8(ok, v, 0);                 // zero bytes among them
    if (svptest_any(ok, nul))
      return i + svcntp_b8(ok, svbrkb_b_z(ok, nul));       // lanes before the 0
    i += svcntp_b8(all, ok);                               // advance by lanes loaded
  }
}
```

```asm
.LBB0_1:                          // loop
    cntp    x9, p1, p0.b          // how many lanes loaded last time
    setffr
    add     x8, x9, x8
    ldff1b  { z0.b }, p1/z, [x0, x8]
    rdffr   p0.b, p1/z            // p0 = valid lanes
    cmpeq   p2.b, p0/z, z0.b, #0  // also sets flags: any zero?
    b.eq    .LBB0_1
.LBB0_2:
    brkb    p1.b, p0/z, p2.b      // lanes before the first zero
    cntp    x9, p0, p1.b
    add     x0, x9, x8
```

`BRKB` ("break before") is the partitioning instruction the SVE paper describes for "a before-break vector partition": it keeps the lanes strictly before the first true lane of `p2` ([Stephens et al.](https://arxiv.org/pdf/1803.06185)). The compare sets the condition flags directly, so no separate `ptest` survives.

**In LLVM IR.** `llvm.vp.load.ff` returns the loaded vector and the "index of the first lane that could not be read for some reason or `evl` if all lanes could be read"; lanes at or above that index are poison, and the result "must be at least 1" when `evl` is non-zero. It "can be reduced for any reason", which lets targets without such loads emulate it with a single guarded scalar load ([LangRef](https://github.com/llvm/llvm-project/blob/main/llvm/docs/LangRef.md); [PR 128593](https://github.com/llvm/llvm-project/pull/128593), merged 5 August 2025). An SVE-shaped alternative, `llvm.masked.load.first.fault`, returns data plus a predicate of valid lanes ([PR 156470](https://github.com/llvm/llvm-project/pull/156470), open).

### Early-Exit Vectorization in LLVM and GCC

*Vectorizers can handle a loop with a `break` that depends on loaded data only if every vector load is safe. Today they get that safety from proof or from alignment; first-faulting loads are the general answer, and are arriving now.*

The problem, as Arm's Graham Hunter put it: vector iterations read elements the scalar loop would never reach, and since C pointers rarely carry a length, requiring every access to be provably dereferenceable rules out many common loops ([RFC, Feb 2025](https://discourse.llvm.org/t/rfc-supporting-more-early-exit-loops/84690)). Both compilers refuse the simple case in Clang 18 and GCC 13, which this run checked:

```c
int find(const int *a, int n, int key) {
  for (int i = 0; i < n; i++) if (a[i] == key) return i;
  return -1;
}
```

Clang 18: "loop not vectorized: could not determine number of loop iterations". GCC 13: "not vectorized: control flow in loop". Since then, four approaches have competed:

| Approach | Safe because | Where it stands (29 Nov 2026) |
|---|---|---|
| **Prove dereferenceability** | Load is from an `alloca` or global of known size | LLVM vectorizes such loops ([PR 133099](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20250331/1599413.html), merged June 2025; a RISC-V test showed a 5% SPEC 2017 geomean gain) |
| **Peel for alignment** | An aligned vector load cannot cross a page, so it faults only if the scalar loop would have | GCC 15 for fixed-length vectors ([GCC 15](https://gcc.gnu.org/gcc-15/changes.html); [Coplan, 2024](https://go.mail-archive.com/gcc-patches@gcc.gnu.org/msg354863.html)); GCC 16 adds masked peeling for length-agnostic loops and uncounted loops ([GCC 16](https://gcc.gnu.org/gcc-16/changes.html)) |
| **First-faulting loads** | Hardware truncates at the first bad lane | LLVM legality accepts read-only early-exit loops whose unprovable loads are unit-stride ([PR 152422](https://github.com/llvm/llvm-project/pull/152422), merged September 2025), but code generation with `vp.load.ff` ([PR 151300](https://github.com/llvm/llvm-project/pull/151300)) and a RISC-V-only `-enable-first-faulting-load` path ([PR 229027](https://github.com/llvm/llvm-project/pull/229027)) are still open |
| **Mask side effects after the exit** | Stores run only in lanes before the break | LLVM main handles "uncountable exit with side effects" if the exit's load is dereferenceable; tail folding of such loops is open ([PR 238045](https://github.com/llvm/llvm-project/pull/238045)) |

LLVM's own comment lists the remaining gap: "We will need to support speculative or first-faulting loads before we can remove this restriction" ([VPlanTransforms.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VPlanTransforms.cpp)), and its legality check rejects strided cases with "Cannot vectorize early exit loop with strided fault-only-first load" ([LoopVectorizationLegality.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/LoopVectorizationLegality.cpp)). Arm's GCC team said in 2024 that SVE first-faulting loads would lift GCC's load restriction in GCC 15 ([Arm blog](https://developer.arm.com/community/arm-community-blogs/b/tools-software-ides-blog/posts/p1-gcc-14)); GCC master on 29 November 2026 still relies on "safe speculative read" checks and alignment in `tree-vect-data-refs.cc`, with no first-faulting internal function ([source](https://github.com/gcc-mirror/gcc/blob/master/gcc/tree-vect-data-refs.cc)). Hand-written routines such as those in [[SIMD Text Search]] use the same page-alignment argument by hand.

## ***Where It Is Now***
---
*As of 29 November 2026: masked vector memory is routine, first-faulting loads are in the IR but not yet in the vectorizers, and x86's scalar conditional faulting is supported by LLVM but switched off for every CPU.*

- **LLVM and APX.** On 25 November 2026 LLVM added `CF` to the Diamond Rapids and Nova Lake feature lists and to `-mapxf`, and now selects register-form `CFCMOV` (a select with zero) whenever `CF` is available. Memory-form `CFCMOV`, the conditional-faulting load and store, "is gated on the new tuning feature prefer-cf-mem-operand, which no CPU sets", and that flag controls the SimplifyCFG cost hook, the conditional-store combine and the `CLOAD`/`CSTORE` patterns ([PR 242389](https://github.com/llvm/llvm-project/pull/242389); [X86.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86.td)). The PR description gives no reason for the gate.
- **GCC and APX.** No `CFCMOV` on master (checked 29 November 2026). GCC 16's `-march=novalake` enables APX_F ([GCC 16](https://gcc.gnu.org/gcc-16/changes.html)).
- **Masked vector loops.** GCC 16 tries a masked vector epilogue with AVX-512 and peels for alignment with masks on length-agnostic targets ([GCC 16](https://gcc.gnu.org/gcc-16/changes.html)); LLVM folds tails with masks or EVL by default on RISC-V (see [[Vectorization]]).
- **First-faulting loads.** `llvm.vp.load.ff` is in LangRef with RISC-V lowering; vectorizer support and the SVE `masked.load.first.fault` intrinsic are open pull requests. GCC does not use `LDFF1` in its vectorizer yet.
- **Full predication.** IA-64 is gone from Linux (6.7) and GCC (obsolete in 14, removed in 15) ([The Register](https://www.theregister.com/2024/04/12/gcc_14_sinks_itanic)). Predicated scalar code survives in LLVM's post-RA `IfConversion` pass for 32-bit Arm and Hexagon (see [[Branch Lowering and If-Conversion#Machine-Level If-Conversion in LLVM and GCC|Machine-Level If-Conversion]]), and per lane on GPUs (see [[Warp Divergence and Warp-Level Primitives]]).

## ***Trade-offs & Open Problems***
---
*Suppressing a fault is cheaper than branching only when the guard is unpredictable and the suppression itself is fast. Both conditions are workload- and core-specific, and the IR still lacks a single answer for loads whose validity is only known after reading.*

- **Predication executes both sides.** A predicated block costs issue slots whether or not it runs; the hyperblock lesson, convert selectively by frequency, still applies to masked vector code and `CFCMOV` alike (see [[Branch Lowering and If-Conversion#A Cost Model for Branch Versus Select|A Cost Model for Branch Versus Select]]).
- **Suppression can be slow.** A masked-off lane that hits an unmapped page costs a microcode assist on Intel AVX/AVX2 (about 110 vs 13 cycles in Choi et al.). Code that masks off out-of-range pointers in a hot loop can pay this repeatedly, and the timing leaks address-space layout.
- **Cost models disagree with the ISA.** In the measurement above, AVX2 and Neoverse V1 both had the masked instructions and both declined. Getting gather and masked-store costs right per core is the deciding factor, not legality.
- **First-faulting loads are speculative reads.** Reading past an object's end is undefined in C; the compiler may only emit it through an intrinsic whose semantics make the extra lanes poison, and tools must understand it: [[Sanitizers]] flag over-reads, and Arm's MTE tag granularity can make an over-read fault even inside a page, as Hunter's RFC notes. The interaction with [[Memory Models and Pointer Provenance|pointer provenance]] is part of why `vp.load.ff` says lanes outside the first lane's allocation are poison.
- **x86 has no vector first-faulting load.** Hunter's RFC notes that x86 has no such speculative load ([Hunter RFC](https://discourse.llvm.org/t/rfc-supporting-more-early-exit-loops/84690)), so x86 early-exit vectorization depends on alignment peeling or proof.
- **Two IR shapes for one idea.** `vp.load.ff` (length-based, RISC-V) and `masked.load.first.fault` (predicate-based, SVE) are proposed side by side; which one vectorizers target is unsettled.
- **Security cuts both ways.** Branch-free conditional loads help [[Constant-Time Code Generation]] (no secret-dependent branch), but whether the hardware's suppressed path takes the same time as the real one is a microarchitectural property compilers cannot see. Deferred and suppressed faults are also close cousins of the transient execution behind [[Spectre Mitigations in Compilers|Spectre]].
- **Open:** profitability models for `CFCMOV` memory forms once hardware ships; predicate-aware register allocation and scheduling for masked code; and getting first-faulting loads through the whole vectorizer, including stores after the exit and interleaving.

## ***Resources***
---
*Start with the SVE paper for the modern picture, Kan's post for APX, and the EECS 583 lecture for the classic algorithm; then read LangRef's masked and VP intrinsics and the open LLVM pull requests to see where the frontier is.*

**Papers and lectures**
- [Conversion of Control Dependence to Data Dependence](https://doi.org/10.1145/567067.567085): Allen, Kennedy, Porterfield, Warren, POPL 1983.
- [EECS 583 Class 4: If-conversion](https://web.eecs.umich.edu/~mahlke/courses/583f25/lectures/583L4.pdf): Scott Mahlke, University of Michigan, 2025 (RK algorithm, `cmpp`, hyperblock heuristics).
- [Effective Compiler Support for Predicated Execution Using the Hyperblock](https://web.eecs.umich.edu/~mahlke/courses/583f18/reading/mahlke_micro92.pdf): Mahlke et al., MICRO 1992.
- [IA-64 Application Architecture Tutorial](https://www.cl.cam.ac.uk/teaching/0304/CompArch/ia64-tut1.pdf): Allan Knies, Hot Chips 1999.
- [Efficient Static Single Assignment Form for Predication](https://microarch.org/micro34/abstracts/stoutchinin.html): Stoutchinin, MICRO-34, 2001; [Improvements to the Psi-SSA Representation](https://arxiv.org/pdf/0705.2126): de Ferrière, 2007.
- [The ARM Scalable Vector Extension](https://arxiv.org/pdf/1803.06185): Stephens et al., IEEE Micro 2017.
- [AVX Timing Side-Channel Attacks against Address Space Layout Randomization](https://arxiv.org/pdf/2304.07940): Choi, Kim, Shin, 2023.

**ISA references**
- [Intel APX specification, rev. 7.0](https://cdrdv2-public.intel.com/861610/355828-007-intel-apx-spec.pdf) (section 8.2 `CFCMOVcc`), and [All about APX conditional ISA](https://kanrobert.github.io/rfc/All-about-APX-conditional-ISA), Shengchen Kan, 2023.
- [SVE LDFF1B](https://www.scs.stanford.edu/~zyedidia/arm64/ldff1b_z_p_br.html) (formatted Arm pseudocode).
- [RISC-V V extension](https://docs.riscv.org/reference/isa/unpriv/v-st-ext.html) and [fprox's RVV load/store guide](https://fprox.substack.com/p/riscv-vector-extension-part5-2-load-store-memory).

**Compiler sources and discussions**
- LLVM: [LangRef](https://github.com/llvm/llvm-project/blob/main/llvm/docs/LangRef.md) (`llvm.masked.load`, `llvm.vp.load.ff`), [SimplifyCFG.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Utils/SimplifyCFG.cpp), [X86TargetTransformInfo.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86TargetTransformInfo.cpp), [LoopVectorizationLegality.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/LoopVectorizationLegality.cpp), [VPlanTransforms.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Vectorize/VPlanTransforms.cpp).
- LLVM pull requests: [96878 conditional-faulting hoisting](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240624/1392499.html), [118946 conditional store combine](https://github.com/llvm/llvm-project/pull/118946), [242389 APX CF by default](https://github.com/llvm/llvm-project/pull/242389), [128593 vp.load.ff](https://github.com/llvm/llvm-project/pull/128593), [152422](https://github.com/llvm/llvm-project/pull/152422), [151300](https://github.com/llvm/llvm-project/pull/151300), [229027](https://github.com/llvm/llvm-project/pull/229027), [156470](https://github.com/llvm/llvm-project/pull/156470), [238045](https://github.com/llvm/llvm-project/pull/238045).
- [RFC: Supporting more early-exit loops](https://discourse.llvm.org/t/rfc-supporting-more-early-exit-loops/84690), Graham Hunter, 2025.
- [Masked memory intrinsics proposal](https://LLVM.org/devmtg/2013-11/slides/Demikhovsky-Poster.pdf), Elena Demikhovsky, LLVM Dev Meeting 2013.
- GCC: [APX CFCMOV if-conversion patch](https://www.mail-archive.com/gcc-patches@gcc.gnu.org/msg343357.html) and [series](https://inbox.sourceware.org/gcc-patches/1d06e4aa-6e76-4e8a-b9bb-3ec6af05c779@gmail.com/T), 2024; [early-break alignment peeling](https://go.mail-archive.com/gcc-patches@gcc.gnu.org/msg354863.html), 2024; [GCC 14 early break (Arm blog)](https://developer.arm.com/community/arm-community-blogs/b/tools-software-ides-blog/posts/p1-gcc-14); [GCC 15](https://gcc.gnu.org/gcc-15/changes.html) and [GCC 16](https://gcc.gnu.org/gcc-16/changes.html) release notes.

## ***Related Notes***
---
*The branch-versus-select decision this note extends, the vectorizer that consumes masks, and the security and hardware notes that explain the costs.*

- [[Branch Lowering and If-Conversion]] — The parent topic: when a branch becomes a `select`, and which shapes can be speculated.
- [[Vectorization]] — Masked loops, tail folding and early-exit loops are where masks and first-faulting loads pay off.
- [[SIMD Text Search]] — Hand-written `strlen`/`memchr` kernels and the page-alignment trick for reading past the end.
- [[Constant-Time Code Generation]] — Branch-free code as a security property; conditional loads without secret-dependent branches.
- [[Instruction Scheduling]] — Traces, superblocks and VLIW scheduling, the context hyperblocks were built for.
- [[Instruction Selection]] — Where one-lane masked loads become `CFCMOV` and masked intrinsics become `k`-masked instructions.
- [[SSA Form]] — φ-functions, which Psi-SSA extends to predicated code.
- [[SSA Form]] and [[Intermediate Representations]] — Dominance and post-dominance, the inputs to control dependence and predicate assignment.
- [[Undefined Behavior and Compiler Semantics]] — Why speculated loads need poison and `freeze`, and why reading past an object is UB.
- [[Memory Models and Pointer Provenance]] — Which lanes of a speculative load belong to which allocation.
- [[Sanitizers]] — Tools that must understand masked and first-faulting over-reads.
- [[Microarchitectural Performance Models]] — Gather and masked-store costs that decide whether masked code is generated.
- [[Loop Optimizations]] — Peeling and versioning, the alternatives to masking.
- [[Spectre Mitigations in Compilers]] — Speculation the compiler did not ask for, and how to contain it.
- [[Transient Execution Attacks and Mitigations]] — The hardware side, including fault-suppression timing.
- [[Warp Divergence and Warp-Level Primitives]] — Per-lane predication on GPUs.
- [[LLVM]] — Where most of the passes and intrinsics described here live.
- [[Control-Flow Structurization]] — Exec masks on GPUs and the structure they need.
- [[Worst-Case Execution Time Analysis]] — Single-path code: predication used so every input takes the same path and timing is easy to bound.
- [[Single-Path Code and Time-Predictable Compilation]] — The whole-program version: every branch if-converted, every loop run to its bound, on the fully predicated Patmos processor.
