---
tags:
  - compilers
  - optimization
  - interprocedural
  - constant-propagation
  - specialization
  - cloning
  - devirtualization
  - llvm
  - gcc
  - rust
status: complete
sources:
  - https://llvm.org/docs/doxygen/FunctionSpecialization_8h_source.html
  - https://llvm.org/docs/doxygen/FunctionSpecialization_8cpp_source.html
  - https://llvm.org/devmtg/2021-11/slides/2021-IntroducingFunctionSpecialisationAndCanWeEnableItByDefault.pdf
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210607/925905.html
  - https://discourse.llvm.org/t/rfc-should-we-enable-function-specialization/61518?page=2
  - https://releases.llvm.org/16.0.0/docs/ReleaseNotes.html
  - https://github.com/llvm/llvm-project/pull/113442
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20241014/1480121.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20250825/1715224.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20260330/1889309.html
  - https://releases.llvm.org/23.1.0/docs/ReleaseNotes.html
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/IPOOptions.td
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassBuilderPipelines.cpp
  - https://gnu.googlesource.com/gcc/+/refs/heads/master/gcc/ipa-cp.cc
  - https://github.com/gcc-mirror/gcc/blob/master/gcc/params.opt
  - https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html
  - https://gcc.gnu.org/pipermail/gcc-patches/2011-July/317984.html
  - https://gcc.gnu.org/pipermail/gcc-patches/2025-July/688667.html
  - https://gcc.gnu.org/pipermail/gcc/2025-October/246838.html
  - https://gcc.gnu.org/gcc-16/changes.html
  - https://gcc.gnu.org/pipermail/gcc-announce/2026/000190.html
  - https://pages.cs.wisc.edu/~fischer/cs701.f14/INTERPROCEDURAL-ANALYSIS-AUX/SummaryFns.html
  - https://ftp.math.utah.edu/pub/tex/bib/idx/complngs/19/2/105_117.html
  - https://cs.brown.edu/research/pubs/techreports/reports/CS-91-22.html
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Constants Across a Call|Constants Across a Call]]
    - [[#Jump Functions|Jump Functions]]
    - [[#Propagate, Clone or Inline|Propagate, Clone or Inline]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#LLVM - FunctionSpecialization Inside IPSCCP|LLVM - FunctionSpecialization Inside IPSCCP]]
    - [[#LLVM - The Cost Model|LLVM - The Cost Model]]
    - [[#GCC - IPA-CP and constprop Clones|GCC - IPA-CP and constprop Clones]]
    - [[#Worked Example - A Comparator Argument|Worked Example - A Comparator Argument]]
    - [[#Why a Small Function Gets Declined|Why a Small Function Gets Declined]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Function specialization makes a copy of a function for one particular constant argument, so the copy can fold that constant the way an inlined body would, while every other caller keeps the original. LLVM and GCC both do it by default, but each guards it with a cost model that decides most functions aren't worth a copy.*

- **The move.** If `sort(v, n, asc)` and `sort(v, n, desc)` are the hot calls, compile `sort.asc` and `sort.desc`, where the comparator is a known function, the indirect call becomes direct, and the comparison gets inlined. Callers with an unknown comparator still call the original. This is interprocedural constant propagation plus cloning, the "procedure cloning" of Cooper, Hall and Kennedy ([Comput. Lang. 19(2), 1993](https://ftp.math.utah.edu/pub/tex/bib/idx/complngs/19/2/105_117.html)).
- **LLVM** runs it inside `IPSCCP`, before the inliner, on purpose: "By propagating function pointers, indirect calls become direct calls. This exposes inlining opportunities" ([FunctionSpecialization.h](https://llvm.org/docs/doxygen/FunctionSpecialization_8h_source.html)). Clones are named `f.specialized.N`. It has been on by default since LLVM 16 (2023), except at `-Os`/`-Oz` ([LLVM 16 notes](https://releases.llvm.org/16.0.0/docs/ReleaseNotes.html)).
- **GCC** calls it IPA-CP. `-fipa-cp` (at `-O2`) rewrites functions that always receive the same constant; `-fipa-cp-clone` (at `-O3`) adds clones for constants seen only in some contexts ([GCC options](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)). Clones are named `f.constprop.N`.
- **The gate that matters most.** Current LLVM skips any function under `funcspec-min-function-size` = 500 cost units, on the theory that small functions will simply be inlined ([IPOOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/IPOOptions.td)). That is why a small `#[inline(never)]` Rust function taking a `fn` pointer or a vtable isn't specialized by rustc 1.97 (LLVM 22), though LLVM 18 did specialize the same C function.
- **Measured here.** An insertion sort called with two constant comparators ran in 0.16 to 0.18 s with GCC 13 `-O3` against 0.63 to 0.66 s with cloning turned off; Clang 18: 0.21 s against 0.66 to 0.77 s; rustc 1.97: 0.24 to 0.28 s forced against 0.63 to 0.67 s by default.
- **As of December 2026:** LLVM 23.1 lists no change to interprocedural optimizations; LLVM main renamed `-force-specialization` to `-funcspec-force`. GCC 16.1 (April 30, 2026) makes IPA-CP decide in three sweeps with a falling threshold, and propagates constants through callback functions such as OpenMP's `GOMP_parallel` bodies.

---

## ***The Problem***

---

*Library code is written once for every caller, so its hot loops are full of decisions that each particular caller has already made. Inlining would resolve them, but the function is too big or called too often to inline everywhere.*

Three shapes come up again and again:

```c
/* 1. A function pointer: qsort-style callbacks, visitors, allocators */
void isort(int *v, int n, int (*less)(int, int));
isort(v, n, asc);                /* every call through `less` is indirect */

/* 2. A mode or flag: one function, several algorithms behind a switch */
void blend(unsigned char *dst, const unsigned char *src, int n, int mode);
blend(d, s, n, 1);               /* the switch is decided per pixel, per call */

/* 3. A configuration constant: sizes, strides, unroll factors */
void conv(float *out, const float *in, int width, int k);
conv(out, in, w, 3);             /* k = 3 would let the inner loop fully unroll */
```

In each case the caller knows something the callee has to rediscover on every iteration. The textbook fix is [[Classic Optimizations#Inlining and Its Cost Model|inlining]]: paste the body into the caller, and constant folding, [[Classic Optimizations|SCCP]] and dead-code elimination do the rest. Inlining fails here for ordinary reasons. The body may be large, there may be dozens of call sites, the function may be marked `noinline`, or it may be recursive.

Specialization gets most of inlining's benefit for a fraction of the code: one copy per distinct constant, shared by every call site that passes that constant. The cost is a second (or third) copy of the body, so the compiler must decide when the copy pays for itself. That decision is what this note is mostly about.

---

## ***Foundations***

---

*Three ideas from the 1980s and early 1990s still describe these passes: a constant-propagation lattice that crosses calls, jump functions that summarize what a call passes, and cloning when callers disagree.*

### Constants Across a Call

*Interprocedural constant propagation runs the usual lattice over the whole call graph, so a parameter is constant if every call passes the same constant.*

Intraprocedural SCCP (Wegman and Zadeck, [Brown CS-91-22, 1991](https://cs.brown.edu/research/pubs/techreports/reports/CS-91-22.html)) gives each value a lattice state: unknown yet ($\top$), a single constant $c$, or overdefined ($\bot$). The interprocedural version treats a formal parameter as the meet of the actual arguments at every call site:

$$
\mathrm{val}(p) \;=\; \bigsqcap_{s \,\in\, \mathrm{callsites}(f)} \mathrm{val}(\mathrm{arg}_s)
$$

**In plain English:** a parameter is the constant 4 only if every caller passes 4. One caller passing 8, or a variable, drops it to "overdefined", and the callee gets nothing. Both LLVM's `IPSCCP` and the first job of GCC's IPA-CP work this way; the [[Dataflow Analysis]] note has the general lattice machinery, and [[Call Graph Construction]] covers how the call sites are found in the first place.

The meet is the problem. In real programs the same library function is called with `asc` from one place and `desc` from another, so the lattice answers "overdefined", and plain propagation gives up.

### Jump Functions

*A jump function is a summary of one call site: given what the caller's own parameters are, what does each argument of the call evaluate to?*

Callahan, Cooper, Kennedy and Torczon introduced jump functions in "Interprocedural Constant Propagation" (Symposium on Compiler Construction, 1986). A jump function $J_{s,f}$ exists for each call site $s$ and each formal $f$ of the callee; it "summarizes the (dataflow) effects of all paths from the start of the procedure" containing the call ([Fischer, CS 701 notes](https://pages.cs.wisc.edu/~fischer/cs701.f14/INTERPROCEDURAL-ANALYSIS-AUX/SummaryFns.html)). The cheap kinds are still the ones compilers use:

| Kind | Meaning | Example |
|---|---|---|
| Constant | The argument is a literal or a known constant | `f(x, 4)` |
| Pass-through | The argument is one of the caller's own formals, maybe with a simple operation | `g(int n) { f(n + 1); }` |
| Unknown | Anything else | `f(rand())` |

GCC's IPA-CP uses exactly these three as its base, and says its algorithm "is to a certain extent based on" the Callahan et al. paper and Cooper, Hall and Kennedy's "A Methodology for Procedure Cloning" ([ipa-cp.cc](https://gnu.googlesource.com/gcc/+/refs/heads/master/gcc/ipa-cp.cc)). Pass-through jump functions are what let a constant travel several calls deep: `main` passes 4 to `g`, `g` passes `n` to `f`, so `f` sees 4. LLVM gets the same effect differently, by solving SCCP over the whole module at once instead of building per-call-site summaries.

### Propagate, Clone or Inline

*When callers agree, rewrite the callee in place; when they disagree, copy it per constant; when it's small, inline it and skip both.*

| Situation | What the compiler does | Code size | GCC flag / LLVM pass |
|---|---|---|---|
| Every caller passes the same constant | Fold the constant into the one function | No growth | `-fipa-cp` (`-O2`) / plain `IPSCCP` |
| Callers pass a few different constants | One clone per profitable constant, callers redirected | One body per clone | `-fipa-cp-clone` (`-O3`) / FunctionSpecialization |
| Callee is small or has one caller | Inline it | Body copied into each caller | Inliner |

Cooper, Hall and Kennedy's cloning paper framed the middle row: partition the call sites by the constants they pass, then decide which partitions deserve their own copy ([Comput. Lang., April 1993](https://ftp.math.utah.edu/pub/tex/bib/idx/complngs/19/2/105_117.html)). Specialization sits between the other two rows: unlike [[Monomorphization]], which must copy a generic function for every type to compile it at all, specialization is optional, so it lives or dies by its cost model. [[Partial Evaluation and Self-Specializing Interpreters|Partial evaluation]] is the general form of the same idea: run a program on its known inputs to produce a residual program for the rest.

---

## ***How We Got Here***

---

*The theory is from 1986 to 1993; GCC rebuilt its IPA-CP around real cloning in 2011; LLVM took until 2023 to turn its pass on, and has spent the time since tuning when not to use it.*

```mermaid
timeline
    title Function specialization in production compilers
    1986 : Callahan, Cooper, Kennedy and Torczon - jump functions for interprocedural constant propagation
    1991 : Wegman and Zadeck - sparse conditional constant propagation
    1993 : Cooper, Hall and Kennedy - A Methodology for Procedure Cloning
    2005 : GCC ipa-cp.c (Razya Ladelsky, IBM)
    Jul 2011 : Martin Jambor posts "New IPA-CP with real function cloning"
    Jun 2021 : Sjoerd Meijer lands LLVM FunctionSpecialization, off by default
    Nov 2021 : LLVM Dev Meeting talk - can we enable it by default?
    Dec 2022 : Merged into IPSCCP and enabled (ships in LLVM 16)
    Oct 2024 : LLVM specializes literal constants by default, min-size gate always applies
    Oct 2025 : GCC propagates constants into callback functions (OpenMP bodies)
    Apr 2026 : GCC 16.1 - IPA-CP decides in sweeps; LLVM checks optsize per function
```

- **GCC.** `ipa-cp.c` carries a 2005 copyright, and its header credits Razya Ladelsky (IBM) and Martin Jambor (SUSE) ([ipa-cp.cc header](https://gnu.googlesource.com/gcc/+/refs/heads/master/gcc/ipa-cp.cc)). In July 2011 Jambor posted the rewrite titled "New IPA-CP with real function cloning", with the changelog line "ipa-cp.c: Reimplemented" ([gcc-patches](https://gcc.gnu.org/pipermail/gcc-patches/2011-July/317984.html)). Its design is the one described below: propagate values over the call graph in topological order, estimate effects, then decide on clones.
- **LLVM, first attempt.** Sjoerd Meijer's 2021 pass built on an earlier Phabricator patch by Matthew Simpson (D36432), according to the 2021 talk. His first commit (June 11, 2021) said "The pass is off by default, so needs to be enabled on the command line" ([llvm-commits](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210607/925905.html)).
- **The case for turning it on.** The November 2021 LLVM Dev Meeting talk reported, for SPEC 2017's MCF, 2 functions specialized, about a 10% speedup and a 20% compile-time increase in the LTO link step; the CTMark geomean compile-time increase was +0.28%. The 2021 model specialized when `SpecializationBonus(Arg) > SpecializationCost(F)`, with the bonus scaled by loop depth and the inline cost at each call. Meijer also noted "GCC has this enabled by default at -O3, so we're missing out" ([slides](https://llvm.org/devmtg/2021-11/slides/2021-IntroducingFunctionSpecialisationAndCanWeEnableItByDefault.pdf)).
- **Enabled, inside IPSCCP (2022).** The RFC thread shows why it took a year: the SCCP solver kept state for instructions already erased, which caused crashes (Alexandros Lamprineas, August 2022), and compile time under LTO was still high. Folding the specializer into IPSCCP (D126455) "showed approximately 40% compile time reduction relative to separate FuncSpec/IPSCCP", and enabling it (D140210) was approved in December 2022 ([Discourse RFC](https://discourse.llvm.org/t/rfc-should-we-enable-function-specialization/61518?page=2)). LLVM 16 shipped it "enabled by default at all optimization levels except Os, Oz", and noted that it exposed a miscompilation in SPEC's 502.gcc_r under LTO plus PGO without `-fno-strict-aliasing` ([LLVM 16 notes](https://releases.llvm.org/16.0.0/docs/ReleaseNotes.html)).
- **Literal constants (2024).** Until October 2024, LLVM specialized only on pointer arguments (function pointers and constant globals) unless `-funcspec-for-literal-constant` was given. PR #113442 turned literal specialization on by default ([PR #113442](https://github.com/llvm/llvm-project/pull/113442)). A companion change made the minimum-size rule unconditional: "When specializing literal constants is enabled, always require functions to be larger than MinFunctionSize, to prevent excessive specialization" ([PR #112711 review](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20241014/1480121.html)). The second change is the one users notice, as the measurements below show.

---

## ***How It Works***

---

*Both compilers analyze the whole module, score each (function, constant) pair by what the constant would let them delete or speed up, pick the best few within a size budget, clone, and redirect calls. They differ in where the pass sits and how the score is computed.*

### LLVM - FunctionSpecialization Inside IPSCCP

*The specializer is a client of the IPSCCP solver: the solver says which arguments are constants at which call sites, the specializer clones, and the solver runs again on the clones.*

```mermaid
flowchart TD
    A["IPSCCP solves the whole module"] --> B{"Candidate function?<br/>has a body and arguments, not interposable,<br/>not optsize, not noduplicate"}
    B -- no --> Z["leave it"]
    B -- yes --> C{"Size at least<br/>funcspec-min-function-size?"}
    C -- no --> Z
    C -- yes --> D["For each call site: which arguments<br/>are constant there but overdefined overall?"]
    D --> E["Score: inlining bonus for function pointers,<br/>then code-size and latency savings"]
    E --> F{"Above the thresholds,<br/>within codesize growth?"}
    F -- no --> Z
    F -- yes --> G["Max-heap: keep the best<br/>funcspec-max-clones per function"]
    G --> H["Clone as f.specialized.N,<br/>redirect matching calls"]
    H --> I["Re-solve with the clones;<br/>repeat up to funcspec-max-iters"]
```

What the source says about each step ([FunctionSpecialization.cpp](https://llvm.org/docs/doxygen/FunctionSpecialization_8cpp_source.html)):

- **Candidates.** A function is skipped if it is a declaration, has no arguments, is interposable (could be replaced at link time), is `noduplicate`, has `optsize`, or is already a specialization. Since April 2026 the `optsize` check is per function inside the pass rather than a pipeline-level switch on `-Os`/`-Oz`: "This ensures consistent behavior for per-function attributes" (Nikita Popov, [PR #189952](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20260330/1889309.html)).
- **Interesting arguments.** Pointer arguments always qualify; integers, floats and structs only when literal specialization is on. `byval` arguments don't, because "SCCP solver does not propagate byval arguments". An argument the solver already proved constant for every caller doesn't either; plain IPSCCP handles that case without a clone.
- **Which constants.** A constant actual argument, or a value the solver proved constant. The address of a *mutable* global is refused unless `-funcspec-on-address` is set, since its contents can change between calls; constant globals, such as a vtable, are allowed.
- **Iteration.** Specializing can expose new constants, for example a clone that now returns a constant, or a recursive call whose argument becomes constant in the clone. The pass reruns up to `funcspec-max-iters` times (10).
- **Placement in the pipeline.** The module pipeline runs `IPSCCPPass(IPSCCPOptions(/*AllowFuncSpec=*/!isLTOPreLink(Phase)))`, so specialization is off in the compile step of an LTO build and runs at link time; the full-LTO pipeline runs `IPSCCPPass(IPSCCPOptions(/*AllowFuncSpec=*/true))` ([PassBuilderPipelines.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassBuilderPipelines.cpp)). Right after IPSCCP, `CalledValuePropagation` attaches `!callees` metadata listing the possible targets of indirect calls that were not specialized; it shows up in the Rust output below.

### LLVM - The Cost Model

*A specialization has to clear one of two bars: a big enough inlining bonus from a function pointer, or enough deleted code and saved cycles from any constant. Both bars are percentages of the original function's size.*

The header comment puts it this way: "The bonus itself is expressed as codesize and latency savings", estimated by an `InstCostVisitor` that constant-folds instructions as if the argument were the constant, and walks blocks that would become dead ([FunctionSpecialization.h](https://llvm.org/docs/doxygen/FunctionSpecialization_8h_source.html)). "Function pointers are not handled by the InstCostVisitor": they get a separate inlining bonus, the inline cost of each indirect call through the argument that would become direct. In the source, the decision is ([FunctionSpecialization.cpp](https://llvm.org/docs/doxygen/FunctionSpecialization_8cpp_source.html)):

$$
\text{accept} \iff
\underbrace{I > \tfrac{\theta_I}{100}\,S}_{\text{inlining bonus}}
\;\lor\;
\Big(\underbrace{C \ge \tfrac{\theta_C}{100}\,S}_{\text{dead code}} \;\land\; \underbrace{L \ge \tfrac{\theta_L}{100}\,S}_{\text{latency}} \;\land\; \tfrac{G + (S - C)}{S} \le \gamma \Big)
$$

**In plain English:** $S$ is the function's size, $I$ the inlining bonus, $C$ the code that becomes dead, $L$ the cycles saved (weighted by block frequency), and $G$ the code already added by earlier clones of the same function. A function-pointer constant that unlocks inlining worth more than three times the function's size is accepted outright. Otherwise the clone must delete at least a fifth of the body *and* save latency worth a fifth of it, without the function's clones together growing past three times its size. The accepted ones go into a max-heap, and at most `funcspec-max-clones` (3) per function survive.

The defaults have moved. LLVM 18 values below were read from `opt -print-all-options` on Ubuntu's LLVM 18.1.3; current values from `IPOOptions.td` on LLVM main, where the options now live ([IPOOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/IPOOptions.td)):

| Option | LLVM 18 | LLVM main (Dec 2026) | What it controls |
|---|---|---|---|
| `funcspec-for-literal-constant` | off | on | Specialize on integer, float and struct constants, not only pointers |
| `funcspec-min-function-size` | 300 | 500 | Smallest function considered (cost units, roughly instructions) |
| `funcspec-min-inlining-bonus` | 300 | 300 | Inlining bonus needed, as a percentage of size |
| `funcspec-min-codesize-savings` | 20 | 20 | Dead code needed, percentage of size |
| `funcspec-min-latency-savings` | 40 | 20 | Latency saved needed, percentage of size |
| `funcspec-max-codesize-growth` | 3 | 3 | Total clone size allowed, as a multiple of the original |
| `funcspec-max-clones` | 3 | 3 | Clones kept per function |
| `funcspec-max-iters` | 10 | 10 | Rounds of specialize-and-resolve |
| `force-specialization` | off | renamed `funcspec-force` | Specialize every constant call site, no cost model |

The size gate has one more twist. In the source, the minimum size is required when `!funcspec_force && (funcspec_for_literal_constant || !F.isNoInline())`. With literal specialization off (LLVM 18 and earlier), a `noinline` function skipped the size check, because it couldn't be inlined anyway. With literal specialization on (LLVM 20 onward), every function must be at least 500 units.

### GCC - IPA-CP and constprop Clones

*GCC builds jump functions per call site, propagates values along the call graph, and then decides about clones in several sweeps, each with a lower bar than the last.*

The `ipa-cp.cc` header lays out three stages ([ipa-cp.cc](https://gnu.googlesource.com/gcc/+/refs/heads/master/gcc/ipa-cp.cc)):

1. **Intraprocedural analysis.** Compute jump functions for every call site: pass-through, constant or unknown, plus richer forms described in `ipa-prop.h` (for example, values stored in aggregates passed by reference).
2. **Interprocedural analysis.** Traverse the call graph's strongly connected components from callers to callees, propagating known values into per-parameter lattices that can hold a short list of values (`ipa-cp-value-list-size`, 8), and estimate the local effect of each value. Then, in the same order, clone "functions which we know are called with the same values in all contexts" and "decide about extra specialized clones of functions just for some contexts".
3. **Materialization.** The call graph code creates the clones and redirects calls.

The same machinery also propagates types for devirtualization, value ranges (`-fipa-vrp`) and known bits (`-fipa-bit-cp`), all on at `-O2` ([GCC options](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)). Cloning for some contexts is the `-O3` part. Without a profile, `good_cloning_opportunity_p` computes:

$$
\text{evaluation} = 1000 \cdot \frac{\text{time\_benefit} \times \text{freq\_sum}}{\text{size\_cost}} \cdot (1 - \text{penalties}),
\qquad
\text{clone} \iff \text{evaluation} \ge \text{threshold} \cdot \frac{\text{sweeps}}{\text{current sweep}}
$$

**In plain English:** estimated time saved, times how often the specialized calls run, per unit of added code. Recursive functions lose 40% (`ipa-cp-recursion-penalty`), and functions that contain a single call to another function lose 15%. With a profile, the time saved is weighed against the whole program's run time instead. The threshold is `ipa-cp-eval-threshold`, 500 in GCC 13 to 16. GCC 16 added `ipa-cp-sweeps` (3): the decision stage traverses the call graph three times, and the bar on sweep $k$ is $500 \times 3 / k$, so the first sweep only accepts clones three times better than the old threshold and the last sweep is back at 500. The best opportunities claim the size budget first. That budget is `ipa-cp-unit-growth`, 10% growth of the unit, measured from at least 16,000 instructions (`ipa-cp-large-unit-insns`) ([params.opt, GCC 16 branch](https://github.com/gcc-mirror/gcc/blob/releases/gcc-16/gcc/params.opt)).

On the `blend` example from [[#The Problem|The Problem]] (`layer_avg` passes mode 1, `layer_mul` passes 3, `layer_any` passes a variable), GCC 13 `-O3 -fdump-ipa-cp-details` printed, for each clone:

```text
Considering blend/0 for cloning.
     good_cloning_opportunity_p (time: 33.3636, size: 13, freq_sum: 1) -> evaluation: 2566.43, threshold: 500
  Creating a specialized node of blend/0.
```

The output has `blend.constprop.0` (mode 3, about 175 instructions, multiply by `imul`/`pmullw`), `blend.constprop.1` (mode 1, about 197 instructions, a vectorized average built from `pand`, `psrlw` and `paddb`) and the original `blend` (about 697 instructions, after the vectorizer and loop unswitching made a copy of the loop per case) for `layer_any`. Clang 18 made no clones of `blend` (literal constants were off in LLVM 18); with `-mllvm -funcspec-for-literal-constant` it made two.

### Worked Example - A Comparator Argument

*A function-pointer argument is the case specialization was built for: the clone turns an indirect call into a compare instruction.*

```c
typedef int (*cmp_t)(int, int);
static int asc(int a, int b)  { return a < b; }
static int desc(int a, int b) { return a > b; }

__attribute__((noinline))
static void isort(int *v, int n, cmp_t less) {
  for (int i = 1; i < n; i++) {
    int x = v[i], j = i - 1;
    while (j >= 0 && less(x, v[j])) { v[j + 1] = v[j]; j--; }
    v[j + 1] = x;
  }
}
void sort_up(int *v, int n)   { isort(v, n, asc); }
void sort_down(int *v, int n) { isort(v, n, desc); }
```

Before optimization, the inner loop of `isort` contains `%34 = call i32 %27(i32 noundef %28, i32 noundef %33)`, an indirect call through `less`. Clang 18 `-O3` produced `isort.specialized.1` and `isort.specialized.2`, redirected the callers (`tail call fastcc void @isort.specialized.2(ptr noundef %0, i32 noundef %1)` in `sort_up`), and in the `desc` clone the call is gone:

```llvm
11:
  %12 = phi i64 [ %8, %7 ], [ %13, %18 ]
  %13 = add nsw i64 %12, -1
  ...
  %16 = load i32, ptr %15, align 4
  %17 = icmp sgt i32 %10, %16          ; desc(x, v[j]) inlined as x > v[j]
  br i1 %17, label %18, label %21
```

GCC 13 `-O3` made `isort.constprop.0` and `isort.constprop.1`, with the comparison inlined as `cmpl %edx, %ecx; jg`. Timing 3 rounds of sorting 20,000 integers each way (December 10, 2026, Intel Xeon at 2.3 GHz, three runs each):

| Build | Clones | Time |
|---|---|---|
| GCC 13 `-O3` | `isort.constprop.0`, `.1` | 0.16 to 0.18 s |
| GCC 13 `-O3 -fno-ipa-cp-clone` | `isort.constprop.0` only (for `n` = 20000, passed by every caller) | 0.63 to 0.66 s |
| Clang 18 `-O3` | `isort.specialized.1`, `.2` | 0.21 to 0.25 s |
| Clang 18 `-O3 -mllvm -funcspec-max-clones=0` | none | 0.66 to 0.77 s |

The `-fno-ipa-cp-clone` row shows GCC's two jobs separately: with cloning off, it still made one `constprop` version, because every caller passes the same `n`. That is the all-contexts case, which needs no clone decision. The comparator differs between callers, so without cloning the indirect call stays, and the sort is about four times slower.

### Why a Small Function Gets Declined

*Current LLVM treats a small function as the inliner's job, even when the inliner has been told not to touch it.*

The same sort in Rust, built with rustc 1.97.0 (LLVM 22.1.6) at `-C opt-level=3`:

```rust
#[inline(never)]
fn isort(v: &mut [i32], less: fn(i32, i32) -> bool) { /* same loop */ }
#[no_mangle] pub fn sort_up(v: &mut [i32])   { isort(v, asc) }
#[no_mangle] pub fn sort_down(v: &mut [i32]) { isort(v, desc) }
```

By default no clone is made: `isort` keeps `tail call noundef zeroext i1 %less(i32 noundef %x, i32 noundef %_11), !callees !4`, the `!callees` list naming `asc` and `desc`. With `-C llvm-args=-force-specialization` both clones appear. Lowering only the size gate (`-funcspec-min-function-size=1`) also gives both clones, so the inlining bonus alone would have accepted them; the gate is what refused. Stepping the gate found `isort` measures between 50 and 60 units and the Rust `blend` between 30 and 40, an order of magnitude under 500. A benchmark binary with one CGU and explicit `isort(&mut v, asc)` / `isort(&mut w, desc)` calls ran in 0.63 to 0.67 s by default against 0.24 to 0.28 s forced, and 0.27 to 0.31 s with the gate lowered to 1.

This explains the [[Existential Specialization]] result: a non-inlined `fn scaled(s: &dyn Shape, k: u32)` receives a constant vtable, which is a pointer to a constant global and so is allowed, but `scaled` is far below 500 units, so LLVM 22 never scores it. LLVM 18 would have scored the equivalent C function, because it was `noinline` and literal specialization was off.

Two notes on the Rust experiment. First, the first version of the benchmark chose the comparator with `if r % 2 == 0 { asc } else { desc }` inside a loop. Built with rustc's defaults (several codegen units, then local ThinLTO), the forced build was 3.3 times faster, but the IR from `--emit=llvm-ir` showed no clones, and with `-C codegen-units=1` forcing made no clones at all. My reading of the pipeline source: at IPSCCP's early position the argument is a `select`, not a constant, and specialization is disabled in the pre-link step; in the ThinLTO backend the loop has already been unrolled into separate constant calls, so the specializer can act there. This is inferred from [PassBuilderPipelines.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassBuilderPipelines.cpp) and the outputs, not traced with debug logs (the installed LLVM builds lack `-debug-only`). Second, these numbers show mechanism, not how much a real program gains.

---

## ***Where It Is Now***

---

*As of December 2026, both implementations are mature and on by default; the recent work is about when to clone, where in the pipeline, and reaching constants hidden behind callbacks.*

- **LLVM 23.1 (2026).** The release notes' "Changes to Interprocedural Optimizations" section is empty ([LLVM 23.1 notes](https://releases.llvm.org/23.1.0/docs/ReleaseNotes.html)). Rust 1.97 uses LLVM 22.1.6, so it has the 500-unit gate and literal specialization on.
- **LLVM main (24 development).** The pass options moved into `IPOOptions.td`, and `force-specialization` is now an alias of `funcspec-force`, with the comment "TODO: Remove the old spelling after 2027-05" ([IPOOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/IPOOptions.td)). Earlier changes: the `optsize` check moved into the pass in April 2026 ([PR #189952](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20260330/1889309.html)), and an August 2025 pull request was titled "Skip SCCP on blocks of dead functions and poison their callsites" ([PR #154668](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20250825/1715224.html)); I could read only its title.
- **GCC 16.1 (April 30, 2026).** IPA-CP decides in sweeps (`ipa-cp-sweeps`, 3) as described above ([GCC 16 params.opt](https://github.com/gcc-mirror/gcc/blob/releases/gcc-16/gcc/params.opt); [GCC 16.1 announcement](https://gcc.gnu.org/pipermail/gcc-announce/2026/000190.html)). Josef Melcr's patch "enables constant propagation to outlined OpenMP kernels" through a `callback` attribute that "captures the notion of a function calling one of its arguments with some of its parameters as arguments", modeled on Clang's attribute; besides `GOMP_parallel` it covers "pthread functions, qsort and others" ([gcc-patches, July 2025](https://gcc.gnu.org/pipermail/gcc-patches/2025-July/688667.html)). It was committed as "Enable constant propagation to OpenMP kernels" in October 2025 ([GNU Tools Weekly News](https://gcc.gnu.org/pipermail/gcc/2025-October/246838.html)), and IPA-CP now removes the extra callback edges once propagation ends. GCC 16 also extended speculative devirtualization to "general indirect function calls" with more than one target ([GCC 16 changes](https://gcc.gnu.org/gcc-16/changes.html)), a profile-driven alternative for indirect calls that specialization can't prove.
- **GCC trunk (17 development).** `ipa-cp-eval-threshold` defaults to 1100 instead of 500 ([params.opt, master](https://github.com/gcc-mirror/gcc/blob/master/gcc/params.opt)), so with three sweeps the bars are 3300, 1650 and 1100. I found the value in the source but not the commit message explaining it, so the reason is not confirmed here.

---

## ***Trade-offs & Open Problems***

---

*Every clone is a bet that the constant matters more than the extra code. The heuristics making that bet are coarse, sit at one fixed point in the pipeline, and can't see constants that appear later.*

| Concern | What happens | Mitigation today |
|---|---|---|
| Code size | Each clone is a full copy of the body | LLVM: 3 clones per function, growth at most 3x; GCC: 10% unit growth |
| Compile time | More functions for the backend to compile; the 2021 MCF case cost 20% at LTO link | Size gate; analysis inside IPSCCP rather than a separate pass |
| Small functions | Assumed to be inlined; if they aren't (`noinline`, recursion, too many callers), the constant is lost | Mark the call site or function so it inlines, or restructure; no per-function "please specialize" attribute exists yet |
| Phase ordering | LLVM specializes before inlining and unrolling, so constants that appear later are missed (the `select` example above) | ThinLTO and full LTO give a second, later chance |
| Cross-module calls | A constant passed from another file is invisible without LTO | [[Linking and LTO]], with `-flto` in GCC or full or Thin LTO in LLVM |
| Debugging and profiles | Clones appear as `f.specialized.2` or `f.constprop.0` in stacks and profiles | The suffix keeps the original name in front |
| Miscompilation surface | More code paths through IPSCCP; turning it on in LLVM 16 exposed a latent bug in 502.gcc_r | Normal testing; [[Translation Validation]] still struggles with interprocedural passes |

Open questions:

- **Asking for it.** The LLVM header lists "a function-specialization attribute on arguments" as an idea, to steer specialization and control its cost ([FunctionSpecialization.h](https://llvm.org/docs/doxygen/FunctionSpecialization_8h_source.html)). Today programmers get the effect by hand with templates, generics ([[Monomorphization]]) or `#[inline(always)]` on a small wrapper.
- **A later pass.** The same header suggests "a post-inlining specialization pass could be more aggressive about literal constants", which would catch the constants that inlining and unrolling expose.
- **Profiles.** GCC's evaluation already uses execution counts when a profile is present ([[Profile-Guided Optimization]] turns on `-fipa-cp-clone` even at `-O2`). LLVM's latency estimate uses block frequencies, but its acceptance thresholds are fractions of function size, so a hot small function and a cold small function are refused alike.
- **Learned heuristics.** The thresholds are hand-tuned constants, the kind of decision [[ML-Guided Optimization]] has replaced for inlining; there is no published learned policy for specialization in either compiler that I found.

---

## ***Resources***

---

*Compiler source first, since the cost models live there, then the design history, then the papers.*

**LLVM**

- [FunctionSpecialization.h](https://llvm.org/docs/doxygen/FunctionSpecialization_8h_source.html) (the design comment) and [FunctionSpecialization.cpp](https://llvm.org/docs/doxygen/FunctionSpecialization_8cpp_source.html).
- [IPOOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/IPOOptions.td) for current defaults; [PassBuilderPipelines.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassBuilderPipelines.cpp) for where it runs.
- Sjoerd Meijer, [Introducing function specialisation, and can we enable it by default? (LLVM Dev Meeting 2021)](https://llvm.org/devmtg/2021-11/slides/2021-IntroducingFunctionSpecialisationAndCanWeEnableItByDefault.pdf); [first commit, June 2021](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210607/925905.html).
- [RFC: Should we enable Function Specialization?](https://discourse.llvm.org/t/rfc-should-we-enable-function-specialization/61518?page=2) and [LLVM 16 release notes](https://releases.llvm.org/16.0.0/docs/ReleaseNotes.html).
- [PR #113442 literal constants by default](https://github.com/llvm/llvm-project/pull/113442), [PR #112711 min-size logic](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20241014/1480121.html), [PR #154668](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20250825/1715224.html), [PR #189952](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20260330/1889309.html).

**GCC**

- [ipa-cp.cc](https://gnu.googlesource.com/gcc/+/refs/heads/master/gcc/ipa-cp.cc) (the three-stage design comment and `good_cloning_opportunity_p`); [params.opt](https://github.com/gcc-mirror/gcc/blob/master/gcc/params.opt).
- [Optimize Options: -fipa-cp, -fipa-cp-clone, -fipa-vrp, -fipa-bit-cp](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html).
- Martin Jambor, [New IPA-CP with real function cloning (July 2011)](https://gcc.gnu.org/pipermail/gcc-patches/2011-July/317984.html); Josef Melcr, [constant propagation to OpenMP kernels (July 2025)](https://gcc.gnu.org/pipermail/gcc-patches/2025-July/688667.html).
- [GCC 16 changes](https://gcc.gnu.org/gcc-16/changes.html).

**Foundations**

- D. Callahan, K. D. Cooper, K. Kennedy, L. Torczon, "Interprocedural Constant Propagation", Symposium on Compiler Construction, 1986, pp. 152 to 161; summarized in [Fischer's CS 701 notes on jump functions](https://pages.cs.wisc.edu/~fischer/cs701.f14/INTERPROCEDURAL-ANALYSIS-AUX/SummaryFns.html).
- K. D. Cooper, M. W. Hall, K. Kennedy, ["A Methodology for Procedure Cloning"](https://ftp.math.utah.edu/pub/tex/bib/idx/complngs/19/2/105_117.html), Computer Languages 19(2), 1993.
- M. N. Wegman, F. K. Zadeck, ["Constant Propagation with Conditional Branches"](https://cs.brown.edu/research/pubs/techreports/reports/CS-91-22.html), 1991.

**Experiments in this note** were run on December 10, 2026 with GCC 13.3, Clang/LLVM 18.1.3 and rustc 1.97.0 (LLVM 22.1.6) on an Intel Xeon at 2.3 GHz. They show mechanism, not portable numbers. Function sizes were found by stepping `-funcspec-min-function-size`, since the installed builds have no debug output.

---

## ***Related Notes***

---

*Where the constants come from, what else copies code to exploit them, and what the clones enable next.*

- [[Classic Optimizations]] — SCCP, IPSCCP and the inliner's cost model; specialization is the middle ground between them.
- [[Existential Specialization]] — The same pass applied to a constant vtable, and the Rust case it declined.
- [[Monomorphization]] — Mandatory cloning per type for generics, against optional cloning per value here.
- [[Virtual and Interface Dispatch]] — Devirtualization by class hierarchy, whole-program analysis and speculation, the other ways an indirect call becomes direct.
- [[Partial Evaluation and Self-Specializing Interpreters]] — Specializing a whole program on its known inputs.
- [[Call Graph Construction]] — How the call sites that feed IPA-CP are found, including indirect calls.
- [[Dataflow Analysis]] — The lattices and meet operations behind interprocedural constant propagation.
- [[Linking and LTO]] — Whole-program visibility, and the link-time slot where LLVM runs the specializer.
- [[Profile-Guided Optimization]] — Execution counts that steer GCC's cloning decisions.
- [[Closure Conversion and Defunctionalization]] — Function values compiled to data; defunctionalization replaces calls through function values with a switch over a closed set, another way to remove the indirect call.
- [[Inlining]] — The alternative to cloning: copying the callee into one caller, and how the two passes share call sites.
- [[Partial Inlining and Function Outlining]] — Another way to get inlining's benefit without copying the whole callee: inline only its fast path.
- [[OpenMP Compilation]] — Outlined parallel bodies and the callback edges that let constants reach them.
- [[JIT Inlining Heuristics]] — How JITs pick call sites to inline from the profiles they collect themselves.
