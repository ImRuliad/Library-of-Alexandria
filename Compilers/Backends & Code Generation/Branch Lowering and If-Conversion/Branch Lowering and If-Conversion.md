---
tags:
  - compilers
  - branch-lowering
  - if-conversion
  - cmov
  - select
  - predication
  - switch-lowering
  - jump-tables
  - branch-prediction
  - pgo
  - llvm
  - gcc
status: complete
sources:
  - https://doi.org/10.1145/567067.567085
  - https://www.cs.tufts.edu/~nr/cs257/archive/robert-bernstein/case.pdf
  - https://experts.arizona.edu/en/publications/correction-to-producing-good-code-for-the-case-statement/
  - https://web.eecs.umich.edu/~mahlke/courses/583f18/reading/mahlke_micro92.pdf
  - https://arxiv.org/pdf/1910.02351v2
  - https://en.wikipedia.org/wiki/Pentium_Pro
  - https://yarchive.net/comp/linux/cmov.html
  - https://www.cs.princeton.edu/courses/archive/spring24/cos217/reading/ArmInstructionSetOverview.pdf
  - https://devblogs.microsoft.com/oldnewthing/20220817-00/?p=106998
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectOptimize.cpp
  - https://github.com/llvm/llvm-project/blob/release/18.x/llvm/lib/CodeGen/SelectOptimize.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86CmovConversion.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/EarlyIfConversion.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SwitchLoweringUtils.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/TargetLoweringBase.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/TargetPassConfig.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/AArch64/AArch64TargetMachine.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/AArch64/AArch64Features.td
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Utils/SimplifyCFG.cpp
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20220314/1018244.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20221128/1100987.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20150323/268142.html
  - https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20150831/137531.html
  - https://www.llvm.org/docs/BranchWeightMetadata.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240219/1305431.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240826/1440155.html
  - https://www.mail-archive.com/gcc-patches@gcc.gnu.org/msg343357.html
  - https://gcc.gnu.org/gcc-15/changes.html
  - https://gcc.gnu.org/gcc-16/changes.html
  - https://github.com/gcc-mirror/gcc/blob/master/gcc/ifcvt.cc
  - https://github.com/gcc-mirror/gcc/blob/master/gcc/tree-if-conv.cc
  - https://github.com/gcc-mirror/gcc/blob/master/gcc/tree-switch-conversion.cc
  - https://github.com/gcc-mirror/gcc/blob/master/gcc/params.opt
  - https://gcc.gnu.org/legacy-ml/gcc-patches/2018-06/msg01437.html
  - https://docs.riscv.org/reference/isa/v20260120/unpriv/zicond.html
  - https://discourse.llvm.org/t/rfc-constant-time-coding-support/87781
  - https://blog.trailofbits.com/2025/12/02/introducing-constant-time-support-for-llvm-to-protect-cryptographic-code/
  - https://lists.llvm.org/pipermail/llvm-branch-commits/2026-May/093466.html
  - https://releases.llvm.org/23.1.0/docs/ReleaseNotes.html
  - https://github.com/llvm/llvm-project/pull/242389
created: 2026-11-29
updated: 2026-12-09
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Branch Costs|What a Branch Costs]]
    - [[#Control Dependence Versus Data Dependence|Control Dependence Versus Data Dependence]]
    - [[#Triangles, Diamonds and What Can Be Speculated|Triangles, Diamonds and What Can Be Speculated]]
    - [[#A Cost Model for Branch Versus Select|A Cost Model for Branch Versus Select]]
    - [[#Five Ways to Lower a Switch|Five Ways to Lower a Switch]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Forming Selects in the Middle End|Forming Selects in the Middle End]]
    - [[#Lowering a Select - cmov, csel and czero|Lowering a Select - cmov, csel and czero]]
    - [[#Measured - Branch Versus cmov|Measured - Branch Versus cmov]]
    - [[#Undoing Selects - SelectOptimize and the x86 cmov Converter|Undoing Selects - SelectOptimize and the x86 cmov Converter]]
    - [[#Machine-Level If-Conversion in LLVM and GCC|Machine-Level If-Conversion in LLVM and GCC]]
    - [[#Predication and Conditional Faulting|Predication and Conditional Faulting]]
    - [[#Branch Probabilities - Hints, Profiles and Metadata|Branch Probabilities - Hints, Profiles and Metadata]]
    - [[#Switch Lowering in LLVM|Switch Lowering in LLVM]]
    - [[#Switch Lowering in GCC|Switch Lowering in GCC]]
    - [[#Measured - Four Switches, Two Compilers|Measured - Four Switches, Two Compilers]]
    - [[#When Branchless Is a Security Property|When Branchless Is a Security Property]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Branch lowering decides how each `if` and `switch` becomes machine code: a conditional jump, a branch-free select (`cmov`, `csel`), a predicated block, a jump table, a bit test, a lookup table or a search tree. The right answer depends on how predictable the condition is, which the compiler usually has to guess.*

- **Two shapes, opposite failure modes.** A branch is nearly free when predicted and costs a pipeline flush (roughly 15 to 20 cycles on modern cores) when not. A select never mispredicts but makes the result wait for the condition *and both inputs*, so it puts work on the critical path that a predicted branch would skip. Linus Torvalds' 2007 summary still holds: a predicted branch "basically go[es] away", while with a predicated instruction "ALL of it is on the critical path" ([LKML via yarchive](https://yarchive.net/comp/linux/cmov.html)).
- **If-conversion** turns control dependence into data dependence (Allen, Kennedy, Porterfield and Warren, POPL 1983). Compilers do it eagerly in the middle end (LLVM's SimplifyCFG folds small diamonds into `select`), then try to *undo* it where it hurts: LLVM's **SelectOptimize** pass (Google, 2022) and **X86CmovConversion** turn selects back into branches when a profile says the condition is predictable or one input is expensive and rarely needed.
- **Switch lowering** splits the case values into clusters and picks, per cluster, a jump table (LLVM: at least 4 cases and at least 10% dense; 40% when optimizing for size), a bit test (a word-sized range with at most 3 destinations), a lookup table (when every case just produces a constant) or a probability-balanced binary search. The clustering is a dynamic program from Kannan and Proebsting (1994), refining Bernstein's 1985 greedy split.
- **Measured here:** summing elements above a threshold over 1 Mi random bytes took 0.67 ns per element with GCC 13's `cmov` and 4.65 to 4.83 ns with a forced branch (about 7x slower); on sorted data the branch won, 0.52 to 0.60 ns versus 0.67. Clang 18 turned a five-vowel `switch` into one subtract, a rotate, one compare and a `bt` against the constant 0x495, and a month-length `switch` into a 12-entry table; GCC 13 used bit tests for both.
- **As of November 2026:** AArch64 runs SelectOptimize only at `-O3` on cores that opt in; x86 relies on its cmov converter. New ISA features widen what can be if-converted: RISC-V **Zicond** (`czero.eqz`/`czero.nez`), Intel **APX** `CCMP`/`CTEST` (in GCC 15) and conditionally faulting `CFCMOV` (LLVM can hoist conditional loads and stores into it, but since 25 November 2026 only behind a tuning flag no CPU sets; see [[Predication and Conditional Faulting]]). Trail of Bits' `__builtin_ct_select`, which forbids the compiler from turning a constant-time select into a branch, was still in review upstream in May 2026.

## ***The Problem***
---
*Source code is full of conditionals, and the cheapest machine form of each depends on run-time behavior the compiler cannot see. Choose a branch for an unpredictable condition and every iteration risks a flush; choose a select for a predictable one and every iteration pays for work it did not need.*

Take one line, `if (a[i] >= t) s += a[i];`. A compiler can emit it two ways:

| Form | x86-64 (GCC 13, measured) | Cost when the condition is predictable | Cost when it is random |
|---|---|---|---|
| **Branch** | `cmp %edx,%eax` / `jl skip` / `add %rax,%rcx` | Almost nothing: the predictor guesses right and the core runs ahead | About half the iterations mispredict and flush the pipeline |
| **Select** | `add %rcx,%rax` / `cmp %edx,%esi` / `cmovge %rax,%rcx` | The `cmovge` waits for the compare and the add every time, and the accumulator chain grows by one instruction per element | The same as when predictable: no flush, ever |

Neither is better in general. The predictor's accuracy is a property of the *data*, which can change from run to run. A static compiler sees only the code, so it guesses with heuristics, uses programmer hints like `__builtin_expect` and `__builtin_unpredictable`, or reads a profile (see [[Profile-Guided Optimization]]).

`switch` statements raise a second version of the same question. A dense set of cases is cheapest as a jump table: one bounds check and one indirect jump. A sparse set wastes memory in a table and is better as a few compares in a balanced tree. A handful of cases that all go to the same place fit in a single bit-test instruction. Cases that only produce constants need no jumps at all, just a load from a table. The compiler must partition the case values and pick a strategy per partition, and the indirect jump of a jump table has its own prediction cost.

Getting this wrong is not catastrophic for correctness, but it shows up in hot loops: the measurement below found a 7x difference from the choice alone.

## ***Foundations***
---
*Five ideas carry the topic: what a branch actually costs on a pipelined core, how if-conversion swaps control dependence for data dependence, which code shapes can be converted safely, a simple cost model that compilers use to decide, and the menu of ways to lower a multiway branch.*

### What a Branch Costs

*A modern core fetches and executes instructions far ahead of the branch that decides whether they should run. When the guess is right the branch is nearly free; when it is wrong, everything fetched after it is thrown away.*

- **Correct prediction.** The front end follows the predicted direction without waiting for the comparison. The branch costs a fetch slot and, if taken, a redirect (see [[Code Layout]] for why taken branches still cost a little).
- **Misprediction.** The core discovers the error only when the branch executes, then flushes every younger instruction and restarts fetch. The cost is roughly the pipeline depth plus the time the condition took to compute, typically 15 to 20 cycles. LLVM models it per CPU as `getMispredictionPenalty()` in the scheduling model (see [[Microarchitectural Performance Models]]).
- **What predictors do well.** Biased branches, loop exits, and patterns that repeat with short history. **What they cannot do:** branches that depend on random data. No predictor can beat 50% on a coin flip.
- **Indirect branches.** A jump table ends in `jmp *%rax`. The indirect predictor guesses the *target* from history; a switch that dispatches on random input mispredicts like any other unpredictable branch.

### Control Dependence Versus Data Dependence

*If-conversion rewrites "do this only if c" as "compute both, then pick using c". The condition stops steering the instruction stream and becomes just another input.*

Allen, Kennedy, Porterfield and Warren introduced the transformation in "Conversion of Control Dependence to Data Dependence" ([POPL 1983](https://doi.org/10.1145/567067.567085)), originally so that vectorizers could handle loops with `if` statements in them. Each statement under a condition gets a guard, and the branch disappears. Mahlke et al. summarise the idea as "control dependences are converted to data dependences" ([MICRO 1992](https://web.eecs.umich.edu/~mahlke/courses/583f18/reading/mahlke_micro92.pdf)).

In SSA form (see [[SSA Form]]) the result of a converted diamond is a `select`, the data-flow twin of a phi node:

$$x_3 = \phi(x_1, x_2) \quad\Longrightarrow\quad x_3 = \mathtt{select}(c,\ x_1,\ x_2)$$

*In plain English: the phi picks a value based on which way control came in; the select picks the same value based on the condition directly, so both incoming values must exist before it runs.*

The machine-level version of `select` is a conditional move (`cmov` on x86, `csel` on AArch64, a `czero` pair on RISC-V), or, on ISAs that support it, *predication*, where every instruction carries a guard predicate and is squashed when the guard is false.

### Triangles, Diamonds and What Can Be Speculated

*If-conversion works on small, single-entry shapes. Its real constraint is that converting means running code that the original program might not have run, so that code must be safe and cheap to run unconditionally.*

```mermaid
flowchart LR
  subgraph Triangle
    A1["entry: c = x < lo"] -->|c| B1["then: y = lo"]
    A1 -->|not c| C1["join: r = phi(y, x+1)"]
    B1 --> C1
  end
  subgraph Diamond
    A2["entry"] -->|c| B2["then"]
    A2 -->|not c| D2["else"]
    B2 --> C2["join: phi"]
    D2 --> C2
  end
  Triangle --> S["after if-conversion: one block, r = select(c, a, b)"]
  Diamond --> S
```

To flatten either shape, the compiler executes both arms every time. That is only allowed when the arms:

- **Cannot fault or trap.** A load through a pointer that is only valid when `c` holds, or a division by a value that is only non-zero when `c` holds, cannot be hoisted. This is why conditionally faulting instructions (ARM's old predication, Intel APX `CFCMOV`, vector masked loads) matter: they let the compiler convert loads and stores too (see [[Predication and Conditional Faulting]]).
- **Have no other side effects.** Stores, calls and volatile accesses stay under the branch unless the target can predicate them.
- **Do not introduce undefined behavior.** In LLVM IR, a speculated value that would be `poison` on the untaken path must not leak into a branch; SelectOptimize inserts `freeze` on the condition when it turns a select back into a branch (see [[Undefined Behavior and Compiler Semantics]]).
- **Are cheap enough.** Every speculated instruction runs on every execution. LLVM's SimplifyCFG caps the speculated cost with `-two-entry-phi-node-folding-threshold` (default 4) and `-phi-node-folding-threshold` (default 2); GCC's RTL if-converter caps it with `max-rtl-if-conversion-insns` (10) and separate predictable and unpredictable cost limits (20 and 40) ([GCC params.opt](https://github.com/gcc-mirror/gcc/blob/master/gcc/params.opt)).

### A Cost Model for Branch Versus Select

*Compilers compare an estimate of the branch's expected latency, misprediction included, with the select's latency, which waits for everything. LLVM's SelectOptimize pass is the clearest written-down version.*

Let $c_T$ and $c_F$ be the latencies of computing the true and false values, $c_{cond}$ the latency of the condition, $p$ the probability the condition is true, $P$ the misprediction penalty and $r$ the assumed misprediction rate. A simplified form of the model in LLVM's [SelectOptimize.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectOptimize.cpp) is:

$$\text{cost}_{branch} = p\,c_T + (1-p)\,c_F + r\cdot\max(P,\ c_{cond})$$

$$\text{cost}_{select} = \max(c_T,\ c_F,\ c_{cond}) + c_{sel}$$

*In plain English: a branch costs the weighted average of the two paths plus the chance of a flush, and a flush hurts more if the condition itself took long to compute. A select costs the slowest of its three inputs plus the select itself, whichever way the condition goes.*

The defaults matter. LLVM assumes $r = 25\%$ (`-mispredict-default-rate`) unless the profile shows the condition is "highly predictable", in which case $r = 0$. The comment in `getMispredictionCost` explains why $c_{cond}$ appears: when the condition sits at the end of a long dependence chain, possibly loop-carried, the misprediction is discovered late and costs more.

In loops the per-iteration latency is not the whole story. A select on a loop-carried value (like the accumulator `s` above) lengthens the loop's critical path every iteration, so SelectOptimize analyses two iterations of the innermost loop and converts only if the critical path shrinks by at least 4 cycles and 12.5%, and keeps shrinking at a rate of at least 25% from the first iteration to the second (LLVM 18 defaults; [source](https://github.com/llvm/llvm-project/blob/release/18.x/llvm/lib/CodeGen/SelectOptimize.cpp)).

### Five Ways to Lower a Switch

*A multiway branch has more options than a two-way one. Each suits a different distribution of case values.*

| Strategy | Code shape | Good when | Cost |
|---|---|---|---|
| **Compare chain** | `cmp; je` repeated | 1 to 3 cases | One compare per case tested |
| **Binary search tree** | Compares on a pivot, recursively | Many sparse cases | About $\log_2 n$ compares |
| **Jump table** | Bounds check, then `jmp *table(,%idx,4)` | Many dense cases | One indirect jump; table memory $\propto$ range |
| **Bit test** | Bounds check, `bt mask, idx`, `jc` | Values within one machine word, few destinations | One shift-and-test per destination |
| **Lookup table** | Bounds check, then load result | Every case only produces a constant | No jumps at all after the bounds check |

Bernstein defined the key quantity, *density*, as the number of cases divided by the size of the range they span, and split clusters whose density was below a threshold (1/2 in IBM's PL.8 compiler) ([Bernstein 1985](https://www.cs.tufts.edu/~nr/cs257/archive/robert-bernstein/case.pdf)):

$$d(i, j) = \frac{j - i + 1}{v_j - v_i + 1}$$

*In plain English: for the sorted case values $v_i$ through $v_j$, density is how much of the table would be filled with real cases rather than "go to default". A density of 1 means a gap-free run; 0.1 means nine wasted slots per useful one.*

## ***How We Got Here***
---
*If-conversion started as a vectorization trick, became the core of predicated VLIW compilation, fell out of favor as branch predictors improved, and came back as a fine-grained, profile-guided decision. Switch lowering went from a greedy split to an optimal dynamic program in a decade and has been refined ever since.*

| Year | Milestone | Why it mattered |
|---|---|---|
| 1983 | Allen, Kennedy, Porterfield, Warren, "Conversion of Control Dependence to Data Dependence" ([POPL](https://doi.org/10.1145/567067.567085)) | Named and formalised if-conversion, for vectorizing loops with conditionals |
| 1985 | Bernstein, "Producing Good Code for the Case Statement" ([SP&E 15(10)](https://www.cs.tufts.edu/~nr/cs257/archive/robert-bernstein/case.pdf)) | Density, greedy splitting at the largest gap, and per-target thresholds (5 cases minimum for a jump table on the 801, 6 on the 68000 and System/370) |
| 1992 | Mahlke et al., hyperblocks ([MICRO-25](https://web.eecs.umich.edu/~mahlke/courses/583f18/reading/mahlke_micro92.pdf)) | Selective if-conversion for predicated wide-issue machines: include frequent paths, leave rare or hazardous ones out |
| 1994 | Kannan and Proebsting, correction to Bernstein ([SP&E 24(2)](https://experts.arizona.edu/en/publications/correction-to-producing-good-code-for-the-case-statement/)) | An $O(n^2)$ dynamic program for the minimum number of dense clusters; still the basis of LLVM's `findJumpTables` |
| 1995 | Pentium Pro ships with `cmov` ([Wikipedia](https://en.wikipedia.org/wiki/Pentium_Pro)) | Gives x86 compilers a branch-free select |
| 2007 | Torvalds' "cmov is a bad idea" thread ([LKML](https://yarchive.net/comp/linux/cmov.html)) | Benchmarked `cmov` 15% slower than a predicted branch on Core 2; good only when the branch is "totally unpredictable" |
| 2011 | ARMv8 drops general predication ([ARMv8 ISA Overview](https://www.cs.princeton.edu/courses/archive/spring24/cos217/reading/ArmInstructionSetOverview.pdf)) | "Modern branch predictors work well enough" that predication did not justify its opcode space; A64 keeps only `CSEL`-family and `CCMP` |
| 2015 | Wennborg's switch lowering rewrite ([D8649](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20150323/268142.html)); Clang `__builtin_unpredictable` ([r246699](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20150831/137531.html)) | LLVM extracts jump tables and bit tests before building the search tree; programmers can mark conditions unpredictable |
| 2018 | GCC switch clustering fix ([Liška](https://gcc.gnu.org/legacy-ml/gcc-patches/2018-06/msg01437.html)) | GCC's cluster-based switch expansion adopts the same jump-table and bit-test cluster model |
| 2019 | Menezes, Pop, Kumar, clustering for indirect predictors ([arXiv](https://arxiv.org/pdf/1910.02351v2)) | Capping jump-table size so the indirect predictor can cope; $O(n \log n)$ |
| 2022 | SelectOptimize ([Apostolakis, D120230](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20220314/1018244.html)); enabled for AArch64 ([D138990](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20221128/1100987.html)) | Profile-guided select-to-branch conversion; a reviewer described the existing behavior as "way too aggressive cmov (in general and in comparison to gcc)" |
| 2024 | Intel APX `CFCMOV` and `CCMP`/`CTEST` in LLVM ([PR 82592](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240219/1305431.html)) and GCC patches ([Kong](https://www.mail-archive.com/gcc-patches@gcc.gnu.org/msg343357.html)) | Conditional faults let loads and stores be if-converted |
| 2025 | GCC 15 ships APX `CCMP`/`CTEST` but not `CFCMOV` ([GCC 15 changes](https://gcc.gnu.org/gcc-15/changes.html)); constant-time RFC ([LLVM Discourse](https://discourse.llvm.org/t/rfc-constant-time-coding-support/87781)) | Branch-free code becomes a security guarantee, not just a speed choice |

## ***How It Works***
---
*The pipeline in LLVM: SimplifyCFG forms selects early and turns constant switches into tables; SelectOptimize and the x86 cmov converter turn some selects back into branches late; early if-conversion converts small machine-level diamonds; switch lowering in SelectionDAG builds jump tables, bit tests and trees. GCC has the same pieces with different names. Code below was compiled locally with Clang 18.1.3 and GCC 13.3 on x86-64 and AArch64 targets.*

### Forming Selects in the Middle End

*Most selects are born in LLVM's SimplifyCFG, which folds a small triangle or diamond into straight-line code whenever the speculated arm is cheap.*

Source:

```c
int clamp_add(int x, int lo) {
  int r;
  if (x < lo) r = lo; else r = x + 1;
  return r;
}
```

After `mem2reg`, the IR still has a diamond and a phi:

```llvm
  %3 = icmp slt i32 %0, %1
  br i1 %3, label %4, label %5
4:
  br label %7
5:
  %6 = add nsw i32 %0, 1
  br label %7
7:
  %.0 = phi i32 [ %1, %4 ], [ %6, %5 ]
  ret i32 %.0
```

After `simplifycfg,instcombine`, the add is speculated and the phi becomes a select:

```llvm
  %3 = icmp slt i32 %0, %1
  %4 = add nsw i32 %0, 1
  %.0 = select i1 %3, i32 %1, i32 %4
  ret i32 %.0
```

The add now runs on both paths; it is one instruction and cannot trap, so the cost cap allows it. This is the default stance of both compilers: in the middle end, a select is easier to optimize than control flow (no blocks to reason about, more freedom for [[Instruction Scheduling]] and [[Vectorization]]), so they form selects aggressively and leave the final decision to the backend. See [[Classic Optimizations]] for SimplifyCFG's other jobs.

### Lowering a Select - cmov, csel and czero

*Each ISA has a different branch-free primitive, and its shape decides how cheap a select is.*

The `clamp_add` select on x86-64, measured:

```asm
# Clang 18 -O2                       # GCC 13 -O2
leal  1(%rdi), %eax                   movl  %esi, %eax
cmpl  %esi, %edi                      leal  1(%rdi), %edx
cmovll %esi, %eax                     cmpl  %esi, %edi
retq                                  cmovge %edx, %eax
                                      ret
```

| ISA | Primitive | Notes |
|---|---|---|
| **x86-64** | `CMOVcc r, r/m` | Since the Pentium Pro (1995). A memory source is always loaded, even when the condition is false, so it can fault |
| **x86-64 with APX** | `CFCMOV`, `CCMP`, `CTEST` | `CFCMOV` suppresses memory faults "when the condition code evaluates to false" ([GCC patch](https://www.mail-archive.com/gcc-patches@gcc.gnu.org/msg343357.html)); `CCMP` chains comparisons into one flag result |
| **AArch64** | `CSEL`, `CSINC`, `CSINV`, `CSNEG`, `CCMP`, `CCMN` | The select picks the first source or a modified second source; `CCMP` lets `a && b && c` end in a single branch ([Raymond Chen](https://devblogs.microsoft.com/oldnewthing/20220817-00/?p=106998)) |
| **AArch32** | Every instruction conditional, plus the Thumb `IT` block | Full predication; A64 removed it ([ARMv8 ISA Overview](https://www.cs.princeton.edu/courses/archive/spring24/cos217/reading/ArmInstructionSetOverview.pdf)) |
| **RISC-V Zicond** | `czero.eqz rd, rs1, rs2`, `czero.nez rd, rs1, rs2` | "If rs2 contains the value zero, this instruction writes the value zero to rd" (and the inverse); a full select is `czero.nez; czero.eqz; add`, a conditional add is two instructions ([RISC-V spec](https://docs.riscv.org/reference/isa/v20260120/unpriv/zicond.html)) |

Zicond's design is worth noticing: instead of a three-input conditional move, which needs three register read ports, it offers two-input "zero this unless" operations and builds selects and conditional arithmetic from them.

### Measured - Branch Versus cmov

*The same loop compiled both ways, on random and on sorted data. The select wins by 7x when the data is random; the branch wins slightly when the data is sorted.*

The kernel:

```c
long sum_above(const int *a, long n, int t) {
  long s = 0;
  for (long i = 0; i < n; i++)
    if (a[i] >= t) s += a[i];
  return s;
}
```

Setup: 1,048,576 ints, each `rand() % 256`, threshold 128 (so the condition is true about half the time); "sorted" is the same array after `qsort`. Vectorization was disabled (`-fno-tree-vectorize`, `-fno-vectorize -fno-slp-vectorize`) to isolate the scalar choice. The branch versions were forced with GCC's `-fno-if-conversion -fno-if-conversion2` and Clang's `-mllvm -x86-cmov-converter-force-all`. Each figure is the best of 15 runs of 20 passes, on a cloud "Intel Xeon Processor @ 2.10GHz" with 4 vCPUs, repeated three times (ranges shown).

| Build | Random data (ns per element) | Sorted data (ns per element) |
|---|---|---|
| GCC 13 `-O2`, `cmovge` (default) | 0.67 | 0.67 to 0.68 |
| GCC 13 `-O2`, branch | 4.65 to 4.83 | 0.52 to 0.60 |
| Clang 18 `-O2`, `cmov` (default, unrolled) | 0.31 to 0.35 | 0.32 |
| Clang 18 `-O2`, branch | 4.31 to 4.46 | 0.36 to 0.41 |

What it shows:

- **Random data:** the branch mispredicts about half the time. Taking GCC's numbers, $(4.7 - 0.55)\,\text{ns} / 0.5 \approx 8\,\text{ns}$ per misprediction, or about 17 cycles if the core ran at its 2.1 GHz base clock (an estimate; the cloud host's actual frequency is unknown).
- **Sorted data:** the predictor is almost always right, and the branch version is 10 to 20% faster than `cmov`, because the `cmovge` sits on the loop-carried accumulator chain and the branch version only adds when needed. This is Torvalds' 2007 point, reproduced.
- **The default was right here,** because the compiler had no profile and random data is the case where being wrong costs the most. With a profile showing a predictable condition, SelectOptimize's loop analysis is the pass that would pick the branch.

GCC's two inner loops, from `objdump`:

```asm
# default (if-converted)              # -fno-if-conversion
10: movslq (%rdi),%rax                10: movslq (%rdi),%rax
    mov    %rax,%rsi                      cmp    %edx,%eax
    add    %rcx,%rax                      jl     1a
    cmp    %edx,%esi                      add    %rax,%rcx
    cmovge %rax,%rcx                  1a: add    $0x4,%rdi
    add    $0x4,%rdi                      cmp    %rsi,%rdi
    cmp    %r8,%rdi                       jne    10
    jne    10
```

### Undoing Selects - SelectOptimize and the x86 cmov Converter

*Because the middle end forms selects eagerly, LLVM has two late passes whose only job is to turn the wrong ones back into branches. Both are conservative and lean on profile data.*

**SelectOptimize** (LLVM IR level, just before instruction selection) groups consecutive selects that share a condition, including select-like idioms such as `or(zext(c), x)`, and decides per group ([source](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectOptimize.cpp)):

- **Never convert** a select marked `!unpredictable`, and skip functions optimized for size.
- **Convert** if the profile says the condition is highly predictable and the target sets `PredictableSelectIsExpensive`.
- **Convert** if one operand is *cold* (taken less than 20% of the time, `-cold-operand-threshold`) and the instructions that compute only that operand are expensive. Converting lets those instructions move into the cold branch, so the common path never pays for them.
- **Convert** a group of 3 or more selects in the latch of a non-innermost loop.
- **In innermost loops,** use the two-iteration critical-path analysis from [[#A Cost Model for Branch Versus Select|the cost model]] instead.

To convert, it splits the block, freezes the condition, emits a conditional branch, sinks each arm's private computation into `select.true.sink` and `select.false.sink` blocks, and replaces each select with a phi. Branch weights are copied from the select so later passes see the same probabilities.

Measured with LLVM 18, on a select whose rare arm needs two divisions:

```c
int f(int c, int a, int b) {
  int d = (a / b) / b;
  return __builtin_expect_with_probability(c == 0, 1, 0.01) ? d : a;
}
```

```asm
// AArch64, -mcpu=neoverse-v2 -O2         // same, -O3
sdiv  w8, w1, w2                          cbz   w0, .LBB0_2
cmp   w0, #0                              mov   w0, w1
sdiv  w8, w8, w2                          ret
csel  w0, w8, w1, eq                    .LBB0_2:
ret                                       sdiv  w8, w1, w2
                                          sdiv  w1, w8, w2
                                          mov   w0, w1
                                          ret
```

At `-O3` the remark reads "Converted to branch because of expensive cold operand." At `-O2` nothing happens, because in LLVM the generic hook is off by default (`-disable-select-optimize` defaults to true in [TargetPassConfig](https://github.com/llvm/llvm-project/blob/release/18.x/llvm/lib/CodeGen/TargetPassConfig.cpp)) and AArch64 adds the pass only "if `getOptLevel() == CodeGenOptLevel::Aggressive`" ([AArch64TargetMachine.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/AArch64/AArch64TargetMachine.cpp)), for cores with the `enable-select-opt` feature ([AArch64Features.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/AArch64/AArch64Features.td)). The x86-64 build of the same function kept both `idivl`s and a `cmovnel` at `-O3`.

Google reported enabling the pass "for all instrPGO-optimized builds, including AArch64", and that "the performance improvements for AArch64 appear to be even more significant than x86" ([D138990](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20221128/1100987.html)); no public numbers were posted with the patches.

**X86CmovConversion** works on machine code after instruction selection. Its header states the rules ([source](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86CmovConversion.cpp)):

- Only `cmov`s in innermost loops, grouped by the flags they read.
- A loop qualifies only if conversion reduces its critical-path depth by a threshold (`-x86-cmov-converter-threshold`).
- A `cmov` qualifies if "the cost of its condition is higher than the average cost of its true-value and false-value by 25% of branch-misprediction-penalty. This assures no degradation even with 25% branch misprediction."
- `-x86-cmov-converter-force-mem-operand` converts any `cmov` with a memory operand, since that load runs whether or not it is needed.

### Machine-Level If-Conversion in LLVM and GCC

*Some branches only become convertible late, after instruction selection reveals how cheap each side really is. Both compilers have if-converters that run on machine code.*

- **LLVM EarlyIfConversion** runs on SSA machine code before register allocation: "Early if-conversion is for out-of-order CPUs that don't have a lot of predicable instructions. The goal is to eliminate conditional branches that may mispredict" ([EarlyIfConversion.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/EarlyIfConversion.cpp)). It handles triangles and diamonds, uses `MachineTraceMetrics` to check that the converted code does not lengthen the critical path, and is enabled per target (AArch64 has `-aarch64-enable-early-ifcvt`).
- **LLVM IfConversion** (post register allocation) is the older pass for truly predicated targets such as 32-bit Arm and Hexagon, where it attaches predicates to whole blocks.
- **GCC RTL if-conversion** (`ifcvt.cc`) runs three times: "ce1 runs before combine, ce2 after combine and ce3 after reload" ([ifcvt.cc](https://github.com/gcc-mirror/gcc/blob/master/gcc/ifcvt.cc)). By default it may make "the cost of an unpredictable branch, plus one" instructions unconditional (`MAX_CONDITIONAL_EXECUTE`). `-fif-conversion` and `-fif-conversion2` control it, which is how the benchmark above forced a branch.
- **GCC tree if-conversion** (`tree-if-conv.cc`) is the original 1983 use case: "a tree level if-conversion of loops. Its initial goal is to help the vectorizer to vectorize loops with conditions" ([tree-if-conv.cc](https://github.com/gcc-mirror/gcc/blob/master/gcc/tree-if-conv.cc)). It produces masked operations that [[Vectorization]] can turn into blends and masked loads.

### Predication and Conditional Faulting

*Full predication lets any instruction be guarded, which makes if-conversion universal but costs encoding space and complicates out-of-order hardware. Recent ISAs instead add a few targeted conditional instructions. The full story, including masked vector memory and first-faulting loads, is in [[Predication and Conditional Faulting]].*

- **Hyperblocks** (Mahlke et al., 1992) are "a set of predicated basic blocks" where "control may only enter from the top, but may exit from one or more locations." Blocks are chosen by execution frequency, size and hazards (calls, unresolvable memory accesses). Performance with blocks included selectively "is generally the highest for all benchmarks and issue rates", hyperblock-specific optimizations gave "an average of 11% speedup" on an 8-issue processor, and "the superblock often performs better than the hyperblock for lower issue rates" ([MICRO 1992](https://web.eecs.umich.edu/~mahlke/courses/583f18/reading/mahlke_micro92.pdf)). The lesson carried over: if-convert selectively, by frequency.
- **Arm's retreat.** "The A64 instruction set does not include the concept of predicated or conditional execution. Benchmarking shows that modern branch predictors work well enough that predicated execution of instructions does not offer sufficient benefit to justify its significant use of opcode space, and its implementation cost in advanced implementations" ([ARMv8 ISA Overview, 2011](https://www.cs.princeton.edu/courses/archive/spring24/cos217/reading/ArmInstructionSetOverview.pdf)).
- **Intel APX's conditional faulting.** `CFCMOV` loads or stores only if the condition holds and suppresses the fault otherwise, so a guarded load like `if (p) x = *p;` can become branch-free. LLVM's SimplifyCFG hoists such loads and stores into masked `<1 x i1>` operations when the target supports conditional faulting ([PR 96878](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240826/1440155.html)); on LLVM main the SimplifyCFG side is on by default, capped at 6 operations (`-hoist-loads-stores-with-cond-faulting-threshold`, [SimplifyCFG.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Utils/SimplifyCFG.cpp), read 29 November 2026), but the X86 hook that allows it now also requires the tuning feature `prefer-cf-mem-operand`, "which no CPU sets" ([PR 242389](https://github.com/llvm/llvm-project/pull/242389), merged 25 November 2026), so in practice x86 does not hoist yet.
- **GPUs** predicate per lane rather than per instruction stream; see [[Warp Divergence and Warp-Level Primitives]] for how divergent branches become masked execution there.

### Branch Probabilities - Hints, Profiles and Metadata

*Every decision above reads a probability. In LLVM it travels as `branch_weights` metadata on branches, switches and selects, and comes from a profile, a programmer's hint, or static heuristics (see [[Static Branch Prediction]]).*

Clang 18 `-O2`, measured:

```c
if (__builtin_expect(err, 0)) slow();                         // likely_ok
return __builtin_unpredictable(c) ? a : b;                    // pick
return __builtin_expect_with_probability(c, 1, 0.9) ? a : b;  // pick_prob
```

```llvm
br i1 %3, label %5, label %4, !prof !5      ; likely_ok: %3 is err == 0
%5 = select i1 %4, i32 %2, i32 %1, !unpredictable !6
%5 = select i1 %4, i32 %2, i32 %1, !prof !7
!5 = !{!"branch_weights", i32 2000, i32 1}
!6 = !{}
!7 = !{!"branch_weights", i32 214748366, i32 1932735283}
```

- `__builtin_expect` becomes a fixed 2000:1 weight for the expected edge.
- `__builtin_expect_with_probability(c, 1, 0.9)` becomes weights in the ratio 1:9 (the select's arms were swapped during optimization, so the larger weight is on its false side).
- `__builtin_unpredictable` attaches `!unpredictable`, which SelectOptimize honours by never converting that select to a branch.
- The metadata format is documented in [Branch Weight Metadata](https://www.llvm.org/docs/BranchWeightMetadata.html); for switches, "branch weights are assigned to every case (including the default case, which is always case #0)," and an optional `expected` field records that the weights came from a builtin rather than a profile. C++20's `[[likely]]` and `[[unlikely]]` attributes feed the same mechanism.

Real profiles are better than hints: they give actual counts, and with hardware branch sampling (LBR on x86, BRBE on Arm; see [[Precise Hardware Sampling]]) they can in principle also give misprediction rates, which the SelectOptimize authors listed as planned work ([D120230 thread](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20220314/1018244.html)). The same probabilities drive block placement; see [[Code Layout]].

### Switch Lowering in LLVM

*LLVM lowers a `switch` in stages: SimplifyCFG first tries to remove it entirely (a lookup table or a range check), then SelectionDAG's switch lowering clusters what is left into jump tables, bit tests and a probability-weighted search tree.*

```mermaid
flowchart TD
  S["switch on x"] --> L{"Every case just yields a constant?"}
  L -->|yes| T["SimplifyCFG: lookup table (and range reduction)"]
  L -->|no| C["Sort cases into clusters of consecutive values with the same target"]
  C --> J["findJumpTables: DP into fewest dense partitions; jump table if >= 4 cases and density >= 10%"]
  J --> B["findBitTestClusters: word-sized range, <= 3 destinations"]
  B --> R["Remaining clusters: binary search tree balanced by probability, up to 3 cases per leaf"]
```

- **Lookup tables and range reduction (SimplifyCFG).** If every case only selects a constant, the switch becomes a bounds check and a load from a `switch.table` global. If the case values share a common stride, SimplifyCFG subtracts the base and divides by the stride (using a rotate, so non-multiples land out of range) to make the range dense.
- **Jump tables.** `findJumpTables` "split[s] Clusters into minimum number of dense partitions" with a dynamic program citing Kannan and Proebsting, breaking ties toward more jump tables ([SwitchLoweringUtils.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SwitchLoweringUtils.cpp)). A partition becomes a table when it has at least `-min-jump-table-entries` cases (default 4) and passes the density test in `isSuitableForJumpTable` ([TargetLoweringBase.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/TargetLoweringBase.cpp)):

$$100 \cdot \text{cases} \ \ge\ \text{range} \cdot d_{min}, \qquad d_{min} = 10\ (\text{speed}),\ 40\ (\text{size})$$

*In plain English: a jump table is allowed when at least 10% of its slots hold real cases, or 40% when optimizing for size. Targets override the minimum entry count (AArch64, PowerPC and RISC-V each have their own `-*-min-jump-table-entries` flag).*

- **Bit tests.** `findBitTestClusters` partitions clusters "into as few subsets as possible, where each subset has a range that fits in a machine word and has <= 3 unique destinations." Each destination gets one mask; a jump table is not built where bit tests would do.
- **The search tree.** What is left becomes a binary tree, balanced by branch probability rather than case count, so likely cases are reached in fewer compares. Unlike a textbook tree, "ours can have up to three values in each leaf."
- **History.** Before Wennborg's 2015 rewrite, LLVM built the tree first and found jump tables and bit tests only inside its nodes; the patch extracted them "before building binary tree" ([D8649](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20150323/268142.html)).

### Switch Lowering in GCC

*GCC has the same building blocks under different names, plus two transforms LLVM handles elsewhere.*

- **Switch conversion** (`tree-switch-conversion.cc`) handles "the lowering of GIMPLE_SWITCH to an indexed load, or a series of bit-test-and-branch expressions" ([source](https://github.com/gcc-mirror/gcc/blob/master/gcc/tree-switch-conversion.cc)). Constant-producing switches become `CSWTCH` arrays when the array is at most 8 times the number of branches (`switch-conversion-max-branch-ratio`).
- **The exponential index transform:** when every case is a power of two, GCC replaces case $2^k$ with $k$, computes the logarithm of the index and checks the index is a power of two, which "shrinks the range of case numbers which helps switch conversion convert switches it otherwise could not."
- **Jump tables** use a growth-ratio test instead of a density percentage: the table may be at most 800% of the comparison count when optimizing for speed, 300% for size (`jump-table-max-growth-ratio-for-speed`, `-for-size`), and needs at least `case-values-threshold` distinct values ([params.opt](https://github.com/gcc-mirror/gcc/blob/master/gcc/params.opt)).
- **Bit tests and decision trees** follow the cluster model fixed in 2018: "we never end with a jump table, or a bit test handling just a single case" ([Liška](https://gcc.gnu.org/legacy-ml/gcc-patches/2018-06/msg01437.html)).

### Measured - Four Switches, Two Compilers

*Four small switches, one per strategy, compiled at `-O2` for x86-64. Both compilers agree on the dense and sparse cases and disagree, instructively, on the other two.*

```c
void dense(int x)  { switch (x) { case 0: f0(); break; /* ... */ case 7: f7(); break; } }
void sparse(int x) { switch (x) { case 1: f0(); break; case 100: f1(); break;
                     case 1000: f2(); break; case 10000: f3(); break; case 100000: f4(); break; } }
void vowel(int c)  { switch (c) { case 'a': case 'e': case 'i': case 'o': case 'u': g(); break;
                     default: h(); } }
int  days(int m)   { switch (m) { case 1: return 31; case 2: return 28; /* ... */ case 12: return 31;
                     default: return 0; } }
```

| Function | Clang 18 | GCC 13 |
|---|---|---|
| `dense` (8 cases, 0 to 7) | Jump table: `cmpl $7`, `ja`, `jmpq *%rax` through `.LJTI0_0` | Jump table: `cmpl $7`, `ja`, `notrack jmp *%rax` through `.L4` |
| `sparse` (5 cases, 1 to 100000) | Binary tree: pivot `cmpl $999` / `jle`, then compare chains on each side | Binary tree: pivot `cmpl $1000` / `je` / `jle` |
| `vowel` (5 values, 1 destination) | `addl $-97`, `rorl %edi`, `cmpl $10`, `ja`, `btl` against **0x495** | `subl $97`, `cmpl $20`, `ja`, `btq` against **0x104111** |
| `days` (12 constant results) | Lookup table: `decl`, `cmpl $11`, load from `.Lswitch.table.days` | Bit tests: `testl $5546` (31-day months), `testl $2640` (30-day months), `cmove` for 28 |

Reading the `vowel` row: the vowels sit at offsets 0, 4, 8, 14 and 20 from `'a'`. GCC tests that offset against a 21-bit mask with bits 0, 4, 8, 14 and 20 set (0x104111). Clang notices every offset is even, so it rotates right by one: even offsets halve to 0, 2, 4, 7 and 10, and odd offsets rotate their low bit into the sign position and fail the `cmpl $10` range check. The mask shrinks to 0x495 (bits 0, 2, 4, 7, 10). That is SimplifyCFG's range reduction feeding the bit-test lowering.

The `days` row shows the "at most 3 destinations" rule in GCC: three distinct results (31, 30, 28) means two bit masks and a final compare, where Clang preferred a 48-byte table and no branches at all. The `notrack` prefix in GCC's jump is for Intel CET indirect-branch tracking, since the target of a jump table is not a marked landing pad.

### When Branchless Is a Security Property

*For cryptographic code the question is not which form is faster but whether timing depends on secrets. A branch on a secret leaks it; a compiler that helpfully turns a careful select back into a branch reintroduces the leak.*

Cryptographers write selections with masks so they run in constant time, but nothing in C stops a compiler from recognising the pattern and emitting a branch, and SelectOptimize exists precisely to do that when it looks profitable. Trail of Bits' proposal adds `__builtin_ct_select(cond, a, b)`, lowered to an `llvm.ct.select.*` intrinsic that optimizers treat as a barrier and backends lower to `cmov` on x86-64, `CSEL` on AArch64, and masked arithmetic on i386, ARMv7 and other targets ([Trail of Bits, Dec 2025](https://blog.trailofbits.com/2025/12/02/introducing-constant-time-support-for-llvm-to-protect-cryptographic-code/); [RFC, Aug 2025](https://discourse.llvm.org/t/rfc-constant-time-coding-support/87781)). Initial results from ETH Zürich reported "minimal performance overhead for most cryptographic operations" and "100% preservation of constant-time properties across all tested optimization levels". The wider story, including the passes that turn masks back into branches, is in [[Constant-Time Code Generation]]. RISC-V gives the hardware half of the guarantee: with the Zkt extension, `czero`'s "timing is independent of the data values in rs1 and rs2" ([RISC-V spec](https://docs.riscv.org/reference/isa/v20260120/unpriv/zicond.html)).

Branch-free selects also appear in Spectre defences: masking an index with the result of a bounds compare, rather than branching on it, keeps speculative execution from reading out of bounds. See [[Spectre Mitigations in Compilers]] and [[Transient Execution Attacks and Mitigations]].

## ***Where It Is Now***
---
*As of November 2026: the algorithms are stable, profile-guided select-to-branch conversion is standard on AArch64 at `-O3`, and the action is in new ISA features that make more code convertible and in guarantees that some code never becomes a branch.*

- **LLVM select handling.** SelectOptimize runs on AArch64 at `-O3` for cores that set `enable-select-opt` (Neoverse and most recent Cortex cores in `AArch64Processors.td`); the generic hook stays off by default and x86 relies on X86CmovConversion (both verified against LLVM 18 behavior and the main-branch sources, 29 November 2026).
- **LLVM switch lowering.** Unchanged in substance since 2015; LLVM 23.1's notes mention only that SystemZ now emits jump tables into the text section ([LLVM 23.1 notes](https://releases.llvm.org/23.1.0/docs/ReleaseNotes.html)).
- **Intel APX.** Since 25 November 2026 LLVM enables `CF` for `-mapxf`, Diamond Rapids and Nova Lake and emits register-form `CFCMOV` by default, while memory-form `CFCMOV` (conditional loads and stores) is gated on a tuning flag no CPU sets ([PR 242389](https://github.com/llvm/llvm-project/pull/242389)); GCC 15 added "all of new feature support for Intel APX except for CFCMOV," including `CCMP`/`CTEST` ([GCC 15](https://gcc.gnu.org/gcc-15/changes.html)), and GCC 16's `-march=novalake` enables APX_F ([GCC 16](https://gcc.gnu.org/gcc-16/changes.html)). GCC master had no `CFCMOV` support when checked on 29 November 2026 (no `cfmovcc` optab or `CFCMOV` patterns).
- **RISC-V.** Zicond 1.0 is in the ratified specification library (January 2026 snapshot), and both compilers can if-convert to `czero` pairs.
- **Constant time.** The `__builtin_ct_select` Clang patch was still open and in premerge testing on 22 May 2026 ([PR 166703 CI report](https://lists.llvm.org/pipermail/llvm-branch-commits/2026-May/093466.html)), and `ct.select` was not in LLVM main's intrinsic list when checked on 29 November 2026.
- **GCC.** The RTL if-converter's three phases and the cluster-based switch expansion on GCC master are as described above (source read 29 November 2026).

## ***Trade-offs & Open Problems***
---
*The core tension is that the best form depends on data the compiler cannot see. Everything else is about how much to trust a profile, how to account for the loop around the branch, and who gets to overrule the optimizer.*

- **Predictability is a property of the input.** The benchmark above flips from a 7x win for `cmov` to a 10 to 20% win for the branch when the same array is sorted. A profile from the wrong workload makes the wrong call confidently.
- **Taken probability is not predictability.** A branch taken 50% of the time can be perfectly predictable (it alternates) or random. Branch weights record only the first; the misprediction rate needs hardware branch records, which few compilers consume yet.
- **Loops change the arithmetic.** A select on a loop-carried value lengthens every iteration; a select feeding a store does not. Per-instruction cost models miss this, which is why SelectOptimize and the x86 converter analyse the innermost loop's critical path.
- **Speculation is limited by safety.** Faulting loads, divisions and stores cannot be speculated without conditional-fault hardware, so many real conditionals stay branches regardless of cost.
- **Jump tables have hidden costs.** An indirect jump on random input mispredicts; the table costs data cache and, in position-independent code, an extra add; CET needs `notrack` or landing pads; and Spectre-v2 defences like retpolines make indirect jumps much slower, so some builds disable jump tables entirely.
- **Optimizers and security disagree.** A transform that is a pure speed win for most code breaks constant-time crypto. Barrier intrinsics like `ct.select` are the proposed fix, but they work only if every pass respects them.
- **Open:** using measured misprediction rates rather than taken counts in the cost model; learned or evolved heuristics for select-versus-branch (as [[ML-Guided Optimization]] has done for inlining and register allocation); and choosing between a jump table, a tree and [[Jump Threading]] for interpreter-style switches, where the indirect predictor's behavior dominates.

## ***Resources***
---
*Start with Allen et al. and Bernstein for the two founding ideas, Torvalds' thread for the hardware intuition, then read SelectOptimize.cpp and SwitchLoweringUtils.cpp, which are both well commented.*

**Papers**
- [Conversion of Control Dependence to Data Dependence](https://doi.org/10.1145/567067.567085): Allen, Kennedy, Porterfield, Warren, POPL 1983.
- [Producing Good Code for the Case Statement](https://www.cs.tufts.edu/~nr/cs257/archive/robert-bernstein/case.pdf): Bernstein, Software: Practice and Experience 15(10), 1985.
- [Correction to "Producing Good Code for the Case Statement"](https://experts.arizona.edu/en/publications/correction-to-producing-good-code-for-the-case-statement/): Kannan and Proebsting, SP&E 24(2), 1994.
- [Effective Compiler Support for Predicated Execution Using the Hyperblock](https://web.eecs.umich.edu/~mahlke/courses/583f18/reading/mahlke_micro92.pdf): Mahlke, Lin, Chen, Hank, Bringmann, MICRO 1992.
- [Clustering case statements for indirect branch predictors](https://arxiv.org/pdf/1910.02351v2): Menezes, Pop, Kumar, 2019.

**Source code and documentation**
- LLVM: [SelectOptimize.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SelectOptimize.cpp), [X86CmovConversion.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Target/X86/X86CmovConversion.cpp), [EarlyIfConversion.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/EarlyIfConversion.cpp), [SwitchLoweringUtils.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/SwitchLoweringUtils.cpp), [TargetLoweringBase.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/TargetLoweringBase.cpp) (jump-table thresholds), [SimplifyCFG.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Utils/SimplifyCFG.cpp).
- LLVM docs: [Branch Weight Metadata](https://www.llvm.org/docs/BranchWeightMetadata.html).
- GCC: [ifcvt.cc](https://github.com/gcc-mirror/gcc/blob/master/gcc/ifcvt.cc), [tree-if-conv.cc](https://github.com/gcc-mirror/gcc/blob/master/gcc/tree-if-conv.cc), [tree-switch-conversion.cc](https://github.com/gcc-mirror/gcc/blob/master/gcc/tree-switch-conversion.cc), [params.opt](https://github.com/gcc-mirror/gcc/blob/master/gcc/params.opt).
- ISA: [ARMv8 Instruction Set Overview](https://www.cs.princeton.edu/courses/archive/spring24/cos217/reading/ArmInstructionSetOverview.pdf) (section 3.2), [RISC-V Zicond](https://docs.riscv.org/reference/isa/v20260120/unpriv/zicond.html), [Raymond Chen on AArch64 conditional execution](https://devblogs.microsoft.com/oldnewthing/20220817-00/?p=106998).

**Threads, patches and posts**
- [Linus Torvalds on cmov](https://yarchive.net/comp/linux/cmov.html), LKML, January 2007.
- [D120230: SelectOptimize](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20220314/1018244.html) and [D138990: enabling it for AArch64](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20221128/1100987.html), Sotiris Apostolakis, 2022.
- [D8649: switch lowering rewrite](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20150323/268142.html), Hans Wennborg, 2015.
- [APX CMOV/CFCMOV in LLVM](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240219/1305431.html), [conditional-faulting hoisting in SimplifyCFG](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240826/1440155.html), [APX CFCMOV in GCC's if-converter](https://www.mail-archive.com/gcc-patches@gcc.gnu.org/msg343357.html), 2024.
- [Constant-time coding support RFC](https://discourse.llvm.org/t/rfc-constant-time-coding-support/87781) and [Trail of Bits announcement](https://blog.trailofbits.com/2025/12/02/introducing-constant-time-support-for-llvm-to-protect-cryptographic-code/), 2025.

## ***Related Notes***
---
*Where the probabilities come from, the passes that form and consume selects, the hardware models behind the cost, and the security uses of branch-free code.*

- [[Algebraic Data Type Representation]] — What a tag `switch` first has to decode: a load, a low-bit test or niche arithmetic.
- [[Code Layout]] — Uses the same branch probabilities to order blocks; fall-throughs versus taken branches.
- [[Profile-Guided Optimization]] — Where real branch weights come from, and how stale profiles mislead these decisions.
- [[Instruction Selection]] — Where `select` becomes `cmov`/`csel` and switches become jump tables in SelectionDAG.
- [[Microarchitectural Performance Models]] — Misprediction penalties and latencies that the cost models read.
- [[Classic Optimizations]] — SimplifyCFG, which forms selects and turns switches into lookup tables.
- [[Jump Threading]] — The other way to remove branches, by duplicating paths, including state-machine switches.
- [[SSA Form]] — Phi nodes and their data-flow twin, `select`.
- [[Vectorization]] — Tree-level if-conversion exists to make conditional loops vectorizable.
- [[Instruction Scheduling]] — Straight-line code after if-conversion gives the scheduler more freedom.
- [[Undefined Behavior and Compiler Semantics]] — Why speculated values need `freeze`, and which operations cannot be speculated.
- [[Bounds Check Elimination]] — Removing the branch altogether, rather than choosing its form.
- [[Spectre Mitigations in Compilers]] — Index masking and the cost of indirect jumps under retpolines.
- [[Transient Execution Attacks and Mitigations]] — The hardware side of speculation attacks.
- [[Constant-Time Code Generation]] — Why crypto code needs selects that never become branches, and the `ct.select` proposal in full.
- [[Partial Evaluation and Self-Specializing Interpreters]] — Interpreters are switch dispatch at their core.
- [[Superoptimization]] — Searches find branch-free sequences that hand-written rules miss.
- [[ML-Guided Optimization]] — Learned heuristics, a candidate replacement for hand-tuned select thresholds.
- [[Predication and Conditional Faulting]] — Full predication, APX `CFCMOV`, masked vector memory and first-faulting loads in depth.
- [[Warp Divergence and Warp-Level Primitives]] — Predication per GPU lane.
- [[LLVM]] — All the LLVM passes described here.
- [[Precise Hardware Sampling]] — Precise mispredict samples and LBR mispredict bits, the data that says which branches deserve a cmov.
- [[Control-Flow Structurization]] — GPU branches lowered to nested exec-mask regions.
- [[Pattern Matching Compilation]] — Where many `switch` statements come from: `match` on tags lowers to one `switchInt` per tested field.
- [[Static Branch Prediction]] — The heuristics behind unprofiled branch weights, and how GCC and Clang weigh the same hint differently.
- [[Single-Path Code and Time-Predictable Compilation]] — If-conversion with no cost model: every input-dependent branch converted so timing is the same for every input.
