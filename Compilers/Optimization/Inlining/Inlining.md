---
tags:
  - compilers
  - optimization
  - interprocedural
  - inlining
  - cost-model
  - llvm
  - gcc
  - rust
  - jit
status: complete
sources:
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/InlineCost.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Analysis/InlineCost.h
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/AnalysisOptions.td
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/IPOOptions.td
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassesOptions.td
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/Inliner.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/InlineOrder.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassBuilderPipelines.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Analysis/TargetTransformInfoImpl.h
  - https://llvm.org/docs/MLGO.html
  - https://releases.llvm.org/23.1.0/docs/ReleaseNotes.html
  - https://releases.llvm.org/13.0.0/docs/ReleaseNotes.html
  - https://discourse.llvm.org/t/approaches-to-the-inliner-blowing-up/89971
  - https://discourse.llvm.org/t/rfc-lastcalltostaticbonus-rebalance-a-code-size-heuristic-against-runtime-performance/93028
  - https://github.com/llvm/llvm-project/issues/223012
  - https://github.com/llvm/llvm-project/pull/111104
  - https://github.com/llvm/llvm-project/pull/181827
  - https://github.com/llvm/llvm-project/issues/181821
  - https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/ipa-inline.cc
  - https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html
  - https://gcc.gnu.org/pipermail/gcc-patches/2019-January/514494.html
  - https://gcc.gnu.org/gcc-10/changes.html
  - https://gcc.gnu.org/gcc-16/changes.html
  - https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_mir_transform/cross_crate_inline.rs.html
  - https://github.com/rust-lang/rust/releases/tag/1.75.0
  - https://en.cppreference.com/w/cpp/language/inline.html
  - https://mail.openjdk.org/pipermail/leyden-dev/2025-September/002706.html
  - https://cacm.acm.org/research/an-analysis-of-inline-substitution-for-a-structured-programming-language
  - https://www.ideals.illinois.edu/items/100605
  - https://groups.csail.mit.edu/cag/crg/papers/ayers97inlining.pdf
  - https://legacy.cs.indiana.edu/~dyb/pubs/inlining.pdf
  - https://api.crossref.org/works/10.1145%2F3503222.3507744
  - https://arxiv.org/abs/2101.04808v1
  - https://arxiv.org/html/2601.21096
  - https://arxiv.org/html/2512.14045v1
  - https://bbv.xania.org/202512/17-inlining-the-ultimate-optimisation
  - https://doc.rust-lang.org/beta/unstable-book/compiler-flags/inline-mir.html
  - https://systems-rg.github.io/slides/2022-04-15-inlining.pdf
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What the Substitution Does|What the Substitution Does]]
    - [[#Why It Pays and What It Costs|Why It Pays and What It Costs]]
    - [[#Decisions Interact|Decisions Interact]]
    - [[#Order - Bottom-Up, Top-Down or by Priority|Order - Bottom-Up, Top-Down or by Priority]]
    - [[#What Programmers Can Say|What Programmers Can Say]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#LLVM - Where the Inliner Runs|LLVM - Where the Inliner Runs]]
    - [[#LLVM - Simulating the Inlined Body|LLVM - Simulating the Inlined Body]]
    - [[#LLVM - The Threshold and Its Adjustments|LLVM - The Threshold and Its Adjustments]]
    - [[#LLVM - Cost-Benefit With a Profile|LLVM - Cost-Benefit With a Profile]]
    - [[#LLVM - Keeping Recursion and Blow-Up in Check|LLVM - Keeping Recursion and Blow-Up in Check]]
    - [[#Worked Example - Reading Clang's Inline Remarks|Worked Example - Reading Clang's Inline Remarks]]
    - [[#GCC - Early Inliner and the Badness Heap|GCC - Early Inliner and the Badness Heap]]
    - [[#Worked Example - GCC at -O2 Against -O3|Worked Example - GCC at -O2 Against -O3]]
    - [[#noinline Is Not noipa|noinline Is Not noipa]]
    - [[#Rust - inline Means Available|Rust - inline Means Available]]
    - [[#JITs - Inlining With a Profile and a Way Back|JITs - Inlining With a Profile and a Way Back]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Inlining replaces a call with a copy of the callee, and almost every other optimization depends on it. Whether a given call gets inlined is decided by a cost model that estimates the callee's size after the call's own arguments simplify it, then compares that estimate with a budget that moves with the optimization level, hints, profile data and a few large bonuses.*

- **Why it matters.** The saved call is minor. The real gain is that the caller gets a private copy of the callee to specialize, so constants, aliasing facts and loop shapes cross what used to be a call boundary ([Godbolt, Dec 2025](https://bbv.xania.org/202512/17-inlining-the-ultimate-optimisation)). [[Classic Optimizations]] has the introductory example; this note is the cost model in depth.
- **LLVM** walks the call graph bottom-up, one strongly connected component at a time, and for each call site *simulates* the inlined body with the actual arguments. Each surviving instruction costs `5`, each call adds a `25` penalty, and the total is compared with a threshold of `225` at `-O2`, `250` at `-O3`, `50` at `-Os`, `5` at `-Oz`, `325` for a callee with an inline hint, `45` at a cold call site and `3000` at a profile-hot one ([InlineCost.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Analysis/InlineCost.h), [AnalysisOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/AnalysisOptions.td)).
- **Three bonuses dominate the outcome.** A callee that folds to one basic block gets 50% more budget, mostly-vector code gets 150% more, and the last call to a `static` function gets a 15000 credit, because inlining it lets the original be deleted ([TargetTransformInfoImpl.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Analysis/TargetTransformInfoImpl.h)).
- **GCC** works in two stages. An *early inliner* runs per function before the interprocedural passes and allows only tiny growth (`early-inlining-insns` = 6 at `-O2`, 14 at `-O3` in GCC 13). The *IPA inliner* then greedily picks edges from a Fibonacci heap ordered by "badness", roughly benefit over cost, until the unit has grown 40% ([ipa-inline.cc](https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/ipa-inline.cc), `gcc -Q --help=params`).
- **Measured here (Clang 18, GCC 13, rustc 1.97).** A switch-on-`mode` helper cost `135` at a call with a constant mode and `700` at a call without one, so only the first was inlined. A 40-call `static` function cost `-13245` with one caller and `1755` once a second caller appeared. GCC `-O3` inlined that helper into all three callers where `-O2` and Clang `-O3` inlined it into one.
- **`noinline` does not stop interprocedural optimization.** Clang and GCC both folded a constant argument into a `noinline` callee; only GCC's `noipa` stopped it, and LLVM 23.1 added a `noipa` IR attribute for the same purpose ([LLVM 23.1 notes](https://releases.llvm.org/23.1.0/docs/ReleaseNotes.html)).
- **As of December 2026:** LLVM is debating how to stop exponential inlining ([Discourse, Feb to Sep 2026](https://discourse.llvm.org/t/approaches-to-the-inliner-blowing-up/89971)) and whether the 15000 last-call bonus, unchanged since 2009, is too large ([RFC, Dec 1 2026](https://discourse.llvm.org/t/rfc-lastcalltostaticbonus-rebalance-a-code-size-heuristic-against-runtime-performance/93028)). Neither has a decision. Learned policies replace the hand heuristic only for code size ([[ML-Guided Optimization]]).

---

## ***The Problem***

---

*Each call site is a yes or no question, but the answers interact, the payoff shows up only after later passes run, and a compiler has to answer thousands of them in milliseconds. That is why every production inliner is a fast estimate wrapped in limits.*

A compiler deciding whether to inline `f` into `g` at one call site has to predict three things it cannot see yet:

| Question | Why it's hard |
|---|---|
| How big is `f` *here*? | Its size depends on the arguments. A `switch (mode)` with a constant `mode` collapses to one arm; with an unknown `mode` it keeps all of them. |
| What will later passes do with the merged code? | The win usually comes from passes that run *after* inlining: constant folding, [[Escape Analysis\|SROA and escape analysis]], [[Pointer and Alias Analysis\|alias analysis]], [[Vectorization]]. The inliner has to guess. |
| What happens to the rest of the program? | Inlining `f` into `g` makes `g` bigger, which may stop `g` from being inlined into *its* callers, raise register pressure ([[Register Allocation]]) or push hot code out of the instruction cache ([[Code Layout]]). |

On top of that, the work is large and nested. If `f` calls `g` four times, `g` calls `h` four times and `h` calls `i` four times, inlining everything copies `i` 64 times ([Discourse example, 2026](https://discourse.llvm.org/t/approaches-to-the-inliner-blowing-up/89971)). A greedy inliner that accepts each step on its own merits can still blow up compile time and code size.

So the engineering problem is to make a decision that is cheap (it runs at every call site, often repeatedly), stable (the same input gives the same output, regardless of the order functions are visited), and usually right, with hard caps for when it isn't.

---

## ***Foundations***

---

*Four ideas explain every inliner: substitution with argument binding, the enabling effect, the fact that decisions are not independent, and the order the call graph is walked in. A fifth, the attributes programmers use to steer it, matters because they don't all mean what their names suggest.*

### What the Substitution Does

*Inlining copies the callee's body into the caller, replaces the parameters with the actual arguments, and turns each `return` into a jump to the code after the call.*

In SSA form ([[SSA Form]]) the copied body's returns feed a φ-node that becomes the call's value. A small LLVM IR sketch (hand-written to show the shape, not compiler output):

```llvm
; before
define i32 @clamp(i32 %v, i32 %lo, i32 %hi) {
  %a = call i32 @llvm.smax.i32(i32 %v, i32 %lo)
  %b = call i32 @llvm.smin.i32(i32 %a, i32 %hi)
  ret i32 %b
}
define i32 @user(i32 %x) {
  %r = call i32 @clamp(i32 %x, i32 0, i32 20)
  ret i32 %r
}

; after inlining clamp into user: parameters replaced by 0 and 20
define i32 @user(i32 %x) {
  %a.i = call i32 @llvm.smax.i32(i32 %x, i32 0)
  %b.i = call i32 @llvm.smin.i32(i32 %a.i, i32 20)
  ret i32 %b.i
}
```

The `.i` suffix is LLVM's convention for inlined values. The mechanics also have to handle exceptions (a call that can throw becomes an `invoke` whose unwind edge goes to the caller's handler, see [[Stack Unwinding and Exception Tables]]), stack allocations (they move to the caller's entry block), debug information (the copy records that it was inlined from `clamp`, so a debugger and a profiler can still name it), and attributes that may not be compatible between caller and callee.

### Why It Pays and What It Costs

*The direct saving is a call and a return. The large saving is everything that becomes possible once the callee's code sits next to the caller's facts.*

The call overhead is a few instructions: argument moves dictated by the ABI ([[Calling Conventions and ABIs]]), the call, a prologue and epilogue, and the caller-saved registers the call clobbers. Inlining removes all of that. More importantly, it lets other passes see across the boundary:

- **Constant arguments fold.** A `mode` or a comparator passed as a constant prunes the callee's body. [[Function Specialization]] gets this effect without inlining by cloning instead.
- **Memory becomes registers.** An address passed to an unknown call *escapes*, so the caller must keep the object in memory. Once the callee is inlined the address often no longer escapes, and SROA turns the object into SSA values ([[Escape Analysis]]).
- **Indirect calls become direct.** A function pointer or virtual call whose target is known only in the caller can be devirtualized after inlining, and then inlined in turn ([[Virtual and Interface Dispatch]]).
- **Loops get optimized as a whole.** A call inside a loop blocks vectorization and most loop transforms ([[Loop Optimizations]], [[Vectorization]]).

The costs are code size, instruction-cache and branch-predictor pressure, longer live ranges for the register allocator, and compile time, because every later pass now processes the copied code too.

### Decisions Interact

*The value of inlining one call depends on which other calls were inlined, so the "best" set of decisions is a search over combinations, not a sum of individual scores.*

The cleanest formulation goes back to Scheifler (CACM, 1977), who framed inline substitution as minimizing execution time under a size constraint and solved it approximately with run-time statistics ([CACM abstract](https://cacm.acm.org/research/an-analysis-of-inline-substitution-for-a-structured-programming-language)). Written as an optimization over the set $S$ of call-graph edges to inline:

$$
\max_{S \subseteq E} \; \mathrm{benefit}(S) \quad \text{subject to} \quad \mathrm{size}(S) \le B
$$

**In plain English:** choose which calls to inline so the program runs as fast as possible without exceeding a size budget $B$. If each edge's benefit and size were independent this would be a knapsack problem. They aren't: inlining `g` into `f` changes `g`'s size as seen by `f`'s callers, and inlining `h` into `g` changes what inlining `g` into `f` costs.

Theodoridis, Grosser and Su (ASPLOS 2022) made the exact search feasible by splitting the call graph into independent components and searching each one, which let them compute *optimal* inlining for code size on real programs. They found LLVM's `-Os` heuristic inlining too aggressively in 23.7% of cases, and their autotuner produced code at 84.74% of `-Os` size ([paper metadata](https://api.crossref.org/works/10.1145%2F3503222.3507744); figures from a [reading-group summary](https://systems-rg.github.io/slides/2022-04-15-inlining.pdf), not the paper itself). Production compilers can't spend hours, so they use greedy approximations.

### Order - Bottom-Up, Top-Down or by Priority

*The order in which call sites are considered decides what each decision can see, and three orders are in use.*

| Order | How it works | Who uses it | Strength / weakness |
|---|---|---|---|
| **Bottom-up over SCCs** | Visit callees before callers ([[Call Graph Construction]]); simplify each callee first, then decide whether to inline it into callers. | LLVM's default CGSCC inliner | Callers see an already cleaned-up callee, so the size estimate is realistic. No global view: each step looks fine and the total can explode. |
| **Top-down / online** | Start at the caller and recursively inline into it, optimizing the body for each call context as it goes. | Waddell and Dybvig's Chez Scheme inliner ([1997/2004](https://legacy.cs.indiana.edu/~dyb/pubs/inlining.pdf)); JIT compilers that build a tree from the method being compiled | Sees the context, so it can be polyvariant (different decisions for different callers). Needs effort and size counters to terminate. |
| **Global priority queue** | Score every call edge, repeatedly inline the best one and re-score its neighbours, until a whole-unit budget runs out. | GCC's IPA inliner (badness heap), LLVM's optional module inliner | Spends the budget where it pays most. Has to update scores after each step and relies on whole-program visibility ([[Linking and LTO]]). |

### What Programmers Can Say

*Source annotations range from a hint the compiler may ignore to an order it must obey, and one common annotation, `noinline`, controls less than people assume.*

| Annotation | Meaning |
|---|---|
| C/C++ `inline` | In C++ it means "multiple definitions are permitted", not "please inline". cppreference: compilers "are free to use inline substitution for any function that's not marked `inline`, and are free to generate function calls to any function marked `inline`" ([cppreference](https://en.cppreference.com/w/cpp/language/inline.html)). Clang still turns it into an `inlinehint` that raises the threshold from 225 to 325 (shown below). |
| `__attribute__((always_inline))`, `[[clang::always_inline]]` | Inline whenever legal, ignoring the cost model. LLVM runs a separate `AlwaysInliner` before the main inliner. As of LLVM 23.1 it no longer bypasses the target-feature compatibility checks ([notes](https://releases.llvm.org/23.1.0/docs/ReleaseNotes.html)). |
| `__attribute__((noinline))`, `#[inline(never)]` | Never inline this function. Interprocedural analysis still reads its body, so constants can still be propagated into it (see [[#noinline Is Not noipa]]). |
| GCC `__attribute__((flatten))` | Inline every call *inside* this function, recursively, where possible. GCC skips the caller growth limits for it ([ipa-inline.cc](https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/ipa-inline.cc)). |
| GCC `noipa`, LLVM `noipa` (23.1) | Treat the definition as opaque to interprocedural analysis. In LLVM 23.1 it "does *not* control inlining", so it is paired with `noinline` when both are wanted ([notes](https://releases.llvm.org/23.1.0/docs/ReleaseNotes.html)). |
| `cold`, `__builtin_expect`, `[[unlikely]]` (see [[Static Branch Prediction]]) | Lower the budget at that call site or for that callee (45 in LLVM). |
| Rust `#[inline]` | Mainly makes the function's body available to other crates (see [[#Rust - inline Means Available]]). |

---

## ***How We Got Here***

---

*Inlining was studied as an execution-time-versus-size trade-off in the 1970s, became profile-guided in the early 1990s, grew whole-program in the late 1990s and 2000s, and since 2021 has had learned policies for code size.*

```mermaid
timeline
    title Inlining in compilers
    1977 : Scheifler (CACM) - inline substitution as time minimization under a size constraint, tested on CLU
    1991 : Chang and Hwu - profile-guided automatic inline expansion for C (Illinois IMPACT)
    1997 : Ayers, Gottlieb and Schooler (PLDI) - aggressive cross-module inlining and cloning, SPECint95 x1.32
    1997 : Waddell and Dybvig (SAS) - online, polyvariant inlining with effort and size counters in Chez Scheme
    2004 : Hubicka (GCC Summit) - GCC's call graph module, the base of its interprocedural inliner
    2009 : LLVM's last-call-to-static bonus reaches the value 15000 it still has
    2019 : GCC drops overall growth from the badness metric to fix LTO regressions
    2020 : GCC 10 enables -finline-functions at -O2 and retunes the inliner
    2021 : MLGO learns inlining for size in LLVM; LLVM 13 deprecates the legacy pass manager
    2022 : Theodoridis, Grosser and Su (ASPLOS) - optimal inlining for code size by partitioned search
    2023 : Rust 1.75 makes small leaf functions cross-crate inlinable automatically
    2026 : LLVM 23.1 adds noipa; debates on exponential inlining and the last-call bonus
```

A few of these deserve a sentence each:

- **Profile guidance arrived early.** Chang and Hwu's 1991 Illinois report used execution profiles to decide which calls to expand ([IDEALS record](https://www.ideals.illinois.edu/items/100605)). Profile-guided inlining is still the biggest single lever [[Profile-Guided Optimization]] pulls.
- **Aggressive inlining pays when the back end is strong.** HP's PA-RISC compiler inlined across modules with profile feedback and a growth budget defaulting to 100%. It raised SPECint95 by a factor of 1.32 (up to 1.80), with code growth "typically on the order of 20%" ([Ayers et al., PLDI 1997](https://groups.csail.mit.edu/cag/crg/papers/ayers97inlining.pdf)).
- **Higher-order languages need online inlining.** In Scheme a call's target is often a lambda bound earlier, so Waddell and Dybvig inline while optimizing, deciding on the size of the callee *after* it is specialized to the call's arguments, with counters to guarantee termination. They report speedups up to 4.57× ([TR 484](https://legacy.cs.indiana.edu/~dyb/pubs/inlining.pdf)).
- **GCC's metric keeps being retuned.** In January 2019 Jan Hubicka removed the "overall growth" term from badness because small functions like Firefox's `IsHTMLWhitespace` stopped being inlined under LTO, and raised `inline-unit-growth` from 20 ([gcc-patches](https://gcc.gnu.org/pipermail/gcc-patches/2019-January/514494.html)). GCC 13 ships 40. GCC 10 then enabled `-finline-functions` at `-O2` "retuned for better code size versus runtime performance trade-offs" ([GCC 10 changes](https://gcc.gnu.org/gcc-10/changes.html)).
- **The 2009 date** for the 15000 bonus is the RFC's claim ([RFC](https://discourse.llvm.org/t/rfc-lastcalltostaticbonus-rebalance-a-code-size-heuristic-against-runtime-performance/93028)); I didn't check the commit history.

---

## ***How It Works***

---

*LLVM and GCC answer the same question in different shapes: LLVM simulates each call site against a moving threshold inside a bottom-up walk, and GCC orders all call edges globally by a benefit-to-cost ratio. Both are easiest to understand through their own diagnostic output, which every example below comes from.*

### LLVM - Where the Inliner Runs

*The inliner is the outer loop of LLVM's middle end: it walks the call graph bottom-up, and the whole function simplification pipeline runs inside it on each function.*

From [PassBuilderPipelines.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassBuilderPipelines.cpp) on `main`: the module pipeline first runs `AlwaysInlinerPass`, then either the module inliner (if `-enable-module-inliner`, off by default) or `buildInlinerPipeline`, which wraps a CGSCC pass manager in a `ModuleInlinerWrapperPass`. Inside, the inliner and the function simplification passes are repeated up to `max-devirt-iterations` = 4 times per SCC when a pass turned an indirect call into a direct one ([AnalysisOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/AnalysisOptions.td)).

```mermaid
flowchart TD
    A["AlwaysInliner<br/>(always_inline callees)"] --> B["ModuleInlinerWrapper"]
    subgraph CGSCC["For each SCC, callees before callers"]
        C["Inliner: ask InlineAdvisor<br/>for each call site"] --> D["Function simplification<br/>SROA, EarlyCSE, InstCombine,<br/>SimplifyCFG, GVN, LICM ..."]
        D -->|"indirect call became direct<br/>(up to 4 rounds)"| C
    end
    B --> CGSCC
    CGSCC --> E["Later module passes<br/>(dead argument elimination, ...)"]
    E --> F["Partial inliner, late passes"]
```

The decision itself is delegated to an `InlineAdvisor`: the default heuristic advisor described below, the ML advisor ([[ML-Guided Optimization]], enabled with `-enable-ml-inliner=release`, [MLGO docs](https://llvm.org/docs/MLGO.html)), or a replay advisor that repeats decisions from a remarks file (`-cgscc-inline-replay`). The advisor only *recommends*; legality (recursion, incompatible attributes, varargs, and so on) stays in the pass.

### LLVM - Simulating the Inlined Body

*`InlineCostCallAnalyzer` walks the callee as if it had been inlined at this call site, folding what the actual arguments let it fold, and adds up a cost for what remains.*

The analyzer starts at the callee's entry, maps each formal parameter to the call's actual argument, and visits instructions in order. Any instruction it can simplify with the known values (constant arguments, known pointers, values proven by dominating conditions) costs nothing, and a branch on a value that folds sends the walk down only the taken successor, so dead blocks are never visited. Everything else is charged ([InlineCost.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/InlineCost.cpp), defaults from [AnalysisOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/AnalysisOptions.td) and [InlineCost.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Analysis/InlineCost.h)):

| Item | Default | Note |
|---|---|---|
| Ordinary instruction | `inline-instr-cost` = 5 | The unit everything else is scaled by. |
| Load or store | +`inline-memaccess-cost` = 0 | Extra on top of the instruction cost. |
| Call inside the callee | +`inline-call-penalty` = 25 | Targets can change it. |
| Indirect call that becomes direct | Analyzed with `IndirectCallThreshold` = 100 | If the nested callee would itself be cheap, part of the cost is waived. |
| Call to a `coldcc` function | +`ColdccPenalty` = 2000 | |
| Loops, only when the caller is `minsize` | +`LoopPenalty` = 25 per loop | Added after the walk. |
| Call site credit | −(5 per argument + 5 + 25) | The argument setup, call and penalty that disappear. |

The walk stops as soon as cost reaches the threshold, unless `-inline-cost-full` is set, because most call sites are rejected and finishing the walk would waste time.

### LLVM - The Threshold and Its Adjustments

*The budget a callee must fit under depends on the optimization level, then on attributes and call-site hotness, then on target hooks, and finally gets speculative bonuses that are taken back if the walk shows they don't apply.*

`updateThreshold` in [InlineCost.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/InlineCost.cpp) applies these in order:

| Step | Rule | Value |
|---|---|---|
| Base | `-O1`/`-O2` | 225 (`inlinedefault-threshold`) |
| | `-O3` | 250 (`OptAggressiveThreshold`) |
| Caller size attributes | `optsize` (`-Os`) / `minsize` (`-Oz`) | min(base, 50) / min(base, 5) |
| Callee hint | callee has `inlinehint` | max(current, 325) |
| Hot call site | profile says hot | 3000 (`hot-callsite-threshold`) |
| Locally hot, `-O3` only | no profile summary, but the block runs ≥ 60× as often as the caller's entry | 525 |
| Cold call site | profile says cold, or the block runs < 2% as often as the caller's entry; all bonuses disabled | min(current, 45) |
| Cold or hot callee by profile | | min(current, 45) / max(current, 325) |
| Target hooks | `adjustInliningThreshold`, then `× getInliningThresholdMultiplier()` | Multiplier is 1 by default, 11 on AMDGPU |

With a sampled (AutoFDO or CSSPGO) profile, a separate inliner inside the sample loader runs before this one and re-inlines the hot call sites the profiled binary had inlined; [[Sample-Profile Inlining]] covers that pass and its own thresholds.

Then three bonuses are added. The first two are a percentage of the threshold and are *speculative*: added at the start of the walk and withdrawn when the callee turns out not to qualify.

$$
T_{\text{start}} = T + \underbrace{0.5\,T}_{\text{single block}} + \underbrace{1.5\,T}_{\text{vector}}, \qquad \text{cost}_{\text{start}} = -\,\text{callsite credit} - \underbrace{15000}_{\text{last call to static}}
$$

**In plain English:** the analyzer assumes the best case, a callee that simplifies to a single basic block of mostly vector code, and gives it up to three and a half times the budget. As soon as it meets a block with more than one successor, it takes back the single-block half. At the end it takes back the whole vector bonus if no more than a tenth of the instructions are vector instructions, or half of it if no more than half are. The 15000 credit is subtracted from the *cost* only when this is the sole call to a function with local linkage, because inlining it lets the original function be deleted, so it can only shrink the program ([TargetTransformInfoImpl.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Analysis/TargetTransformInfoImpl.h) for 150% and 15000; `SingleBBBonusPercent = 50` in InlineCost.cpp). The decision is then simply:

$$
\text{inline} \iff \text{cost} < \max(1,\ T_{\text{final}})
$$

### LLVM - Cost-Benefit With a Profile

*With an instrumentation profile, LLVM first tries a different question for hot call sites: how many cycles does inlining save per unit of size?*

When an instrumentation profile is present and the call site is hot, `costBenefitAnalysis` computes the cycles saved, which is 5 for every instruction or branch the arguments fold, weighted by how often its block runs, plus the call site cost, all scaled by the call site's count. It divides by the size, after subtracting cold blocks and a 100-unit allowance (`inline-size-allowance`) so tiny callees always pass ([InlineCost.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/InlineCost.cpp)).

$$
R = \frac{\text{cycle savings}}{\text{size}}, \qquad
\text{accept if } R \cdot m_s \ge H, \qquad \text{reject if } R \cdot m_p < H
$$

**In plain English:** $H$ is the count above which a block counts as hot in this program. Inline if the savings per unit of size, multiplied by $m_s$, reach that hotness level; refuse if, multiplied by $m_p$, they don't; otherwise fall back to the threshold test. Both multipliers default to 8, so on a target that keeps the defaults the two tests are complementary and the fallback never happens.

### LLVM - Keeping Recursion and Blow-Up in Check

*Bottom-up inlining has two failure modes, infinite inlining through recursion and exponential growth through chains of small functions, and LLVM has a separate guard for each.*

- **Inline history.** When a call site created by inlining would inline the same function again through a cycle, the inliner refuses. History is tracked only where it can matter, through non-trivial SCCs or formerly indirect calls, to save compile time ([Inliner.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/Inliner.cpp)).
- **Intra-SCC cost multiplier.** When inlining a function from a child SCC exposes a call back into that SCC, the new call site gets a `function-inline-cost-multiplier` attribute of 2, and the multiplier compounds with each further round (`intra-scc-cost-multiplier` = 2, [IPOOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/IPOOptions.td)). Inlining through recursive structures gets exponentially more expensive rather than unbounded.
- **Idempotency.** The CGSCC inliner is designed so running it twice gives the same result. That rules out the obvious fix for exponential growth, a running per-function budget, because the budget would depend on visit order and past runs. That tension is the 2026 debate in [[#Where It Is Now]].
- **The module inliner.** `-enable-module-inliner` replaces the SCC walk with a priority queue over all call sites. Its default priority is callee size (smallest first), with `cost`, `cost-benefit` and `ml` as alternatives (`inline-priority-mode`, [InlineOrder.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/InlineOrder.cpp)). It is off by default as of December 2026 ([PassesOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassesOptions.td)).

### Worked Example - Reading Clang's Inline Remarks

*Clang prints the cost and threshold for every decision with `-Rpass=inline -Rpass-missed=inline`, which makes the model above directly visible.*

All runs: Clang/LLVM 18.1.3, x86-64, December 10, 2026. Example 1 is a "do everything" helper with one `switch` arm per mode:

```c
int g(int);
static int op(int mode, int x) {
  switch (mode) {
  case 0: return g(x) + g(x + 1) + g(x + 2) + g(x + 3);
  case 1: return g(x * 3) ^ g(x * 5) ^ g(x * 7) ^ g(x * 9);
  case 2: return g(x - 1) - g(x - 2) - g(x - 3) - g(x - 4);
  case 3: return g(x << 1) | g(x << 2) | g(x << 3) | g(x << 4);
  default: return x;
  }
}
int known(int x)          { return op(3, x); }    // mode is a constant
int unknown(int m, int x) { return op(m, x); }    // mode is unknown
int third(int m, int x)   { return op(m + 1, x); }
```

```text
$ clang -O2 -c a.c -Rpass=inline -Rpass-missed=inline
'op' inlined into 'known' with (cost=135, threshold=337)
'op' not inlined into 'unknown' because too costly to inline (cost=700, threshold=225)
'op' not inlined into 'third' because too costly to inline (cost=700, threshold=225)
```

Reading it:

- **Constant `mode`:** the walk folds the `switch`, visits only `case 3`, and charges four calls: cost 135. The callee stayed one block, so the 50% single-block bonus stayed: 225 + 112 = 337.
- **Unknown `mode`:** all five arms are charged, 700, and the multi-block callee loses the bonus back to 225. Note this is the *same* function: inline cost is a property of the call site, not the callee.
- **Other levels:** at `-O3` the constant call gets 250 + 125 = 375 and the others still fail (700 > 250). At `-Os` the base is 50, and even the constant call fails at 135 > 75.

Example 2 is the last-call bonus. A `static` function with 40 calls in one block:

```text
$ clang -O2 -c b.c ...           # one caller
'big' inlined into 'once' with (cost=-13245, threshold=337)

$ clang -O2 -c b2.c ...          # same function, a second caller added
'big' not inlined into 'once' because too costly to inline (cost=1755, threshold=337)
'big' not inlined into 'twice' because too costly to inline (cost=1755, threshold=337)
```

$1755 - 15000 = -13245$. A callee five times over budget is inlined because nothing else calls it, and adding one unrelated caller flips the decision for both. That is exactly the behaviour the December 2026 RFC questions for large hot functions.

Example 3 is hints and coldness. A nine-call function used three ways:

```text
'plain'  not inlined into 'a1' (cost=360, threshold=337)        // no hint
'hinted' inlined into 'a2'     (cost=360, threshold=487)        // static inline: 325 + 162
'hinted' not inlined into 'a3' (cost=320, threshold=45)         // under __builtin_expect(..., 0)
```

The C `inline` keyword alone moved the decision. The call under an unlikely branch is a cold call site: the threshold drops to 45 and no bonuses apply.

### GCC - Early Inliner and the Badness Heap

*GCC inlines in two passes: a cheap per-function early inliner that strips abstraction overhead before analysis, and a whole-unit inliner that spends a growth budget on the edges with the best benefit-to-cost ratio.*

From the design comment in [ipa-inline.cc](https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/ipa-inline.cc):

1. **`pass_early_inlining`** runs on each function in reverse postorder right after it enters SSA form. It makes local decisions without whole-unit analysis and accepts only small growth (`early-inlining-insns`). Its purpose is removing C++ abstraction penalties, such as one-line accessors and wrappers, so the interprocedural analyses see clean code.
2. **`pass_ipa_inline`** works on the whole unit (the whole program under LTO). It greedily inlines "small functions" in order of *badness*, a key in a Fibonacci heap that "roughly corresponds to negation of benefit to cost ratios", with ties broken by edge ID for stable results. It then removes functions that became unreachable and finally inlines functions called once that are not exported.

Hubicka's 2019 patch describes the profile-guided badness as the negative of:

$$
\text{goodness} = \frac{\text{time saved} \times \text{caller count}}{\text{caller growth} \times \text{combined size}}
$$

**In plain English:** prefer edges that save the most time per execution, are executed often, and add the least code to the caller, scaled down for edges into already big functions ([gcc-patches, Jan 2019](https://gcc.gnu.org/pipermail/gcc-patches/2019-January/514494.html)). I could not read today's `edge_badness` itself, so treat this as the 2019 shape.

Each candidate also passes limit checks before it is even considered. In GCC 13 (`gcc -O2/-O3 -Q --help=params`):

| Parameter | `-O2` | `-O3` | What it limits |
|---|---|---|---|
| `early-inlining-insns` | 6 | 14 | Growth the early inliner accepts |
| `max-inline-insns-single` | 70 | 200 | Size of functions *declared* `inline` |
| `max-inline-insns-auto` | 15 | 30 | Size of functions the compiler picks on its own |
| `inline-heuristics-hint-percent` | 200 | 600 | How much hints (loop bounds become known, indirect call becomes direct) raise those limits |
| `inline-min-speedup` | 30 | 15 | % speedup that overrides the size limits |
| `inline-unit-growth` | 40 | 40 | Total unit growth, % |
| `large-function-insns` / `large-function-growth` | 2700 / 100 | 2700 / 100 | A caller above 2700 may grow at most 100% |
| `large-stack-frame` / `large-stack-frame-growth` | 256 / 1000 | 256 / 1000 | Stack frame growth |
| `max-inline-recursive-depth` | 8 | 8 | Recursive inlining depth |

In GCC 13 the `-O2` and `-O3` limits differ, which is why `-O3` inlines so much more in GCC than in LLVM, whose `-O3` threshold is only 11% above `-O2`. `always_inline` callees skip the growth and size checks entirely, and a `flatten` caller skips the caller growth limits ([ipa-inline.cc](https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/ipa-inline.cc)).

### Worked Example - GCC at -O2 Against -O3

*The same `a.c` as the Clang example, with `-fopt-info-inline-all`, shows the early inliner declining everything and the IPA inliner deciding differently per level.*

GCC 13.3, December 10, 2026:

```text
$ gcc -O2 -c a.c -fopt-info-inline-all
will not early inline: known/1->op/0, growth 15 exceeds --param early-inlining-insns
will not early inline: unknown/2->op/0, growth 81 exceeds --param early-inlining-insns
not inlinable: unknown/2 -> op/0, --param max-inline-insns-auto limit reached
Inlined op/5 into known/1 which now has time 13.000000 and size 22, net change of +15.

$ gcc -O3 -c a.c -fopt-info-inline-all
Inlined op/5 into known/1 which now has time 13.000000 and size 22, net change of +15.
Inlined op/7 into unknown/2 which now has time 49.800001 and size 88, net change of +81.
Inlined op/0 into third/3 which now has time 50.800001 and size 89, net change of -7.
```

- GCC also sizes the call in context: growth 15 with the constant `mode`, 81 without, the same split as Clang's 135 and 700.
- At `-O2` only the constant call fits; at `-O3` all three do. Clang `-O3` inlined only one.
- The last inline reports a *net change of −7*: once `op` has no callers left, its offline body is deleted, so the third inline shrinks the unit. This is GCC's equivalent of LLVM's last-call bonus, applied as an accounting fact rather than a fixed credit.

### noinline Is Not noipa

*Marking a function `noinline` keeps the call, but interprocedural passes still read the body and can still specialize it for its callers.*

```c
__attribute__((noinline)) static int scale(int mode, int x) {
  return mode == 2 ? x << 1 : x * mode;
}
int use(int x) { return scale(2, x) + 1; }
```

| Compiler, December 10, 2026 | Body of `scale` that was emitted |
|---|---|
| Clang 18 `-O2` | `leal (%rdi,%rdi), %eax`: `mode` removed, the body is just `x * 2` |
| GCC 13 `-O2` | `scale.constprop.0: leal (%rdi,%rdi), %eax`: an IPA-CP clone with `mode = 2` |
| GCC 13 `-O2` with `noipa` | `cmpl $2, %edi` … `imull`: the original, unspecialized code |

LLVM's interprocedural sparse conditional constant propagation saw that `scale` is internal and has one caller, so it propagated `2` into it. GCC's IPA-CP made a clone ([[Function Specialization]]). rustc 1.97 does the same to an `#[inline(never)]` function. If you need the function to stay exactly as written, for benchmarks, for a stable symbol, or to keep a security check in place, you need `noipa` (GCC, or LLVM IR from 23.1 on) or a function that isn't internal.

### Rust - inline Means Available

*In Rust, where each crate is compiled separately, `#[inline]` is mostly about making a function's body visible to other crates, and since Rust 1.75 small leaf functions get that automatically.*

A non-generic Rust function is normally compiled once, in its own crate, so a caller in another crate sees only a declaration and LLVM can't inline it without [[Linking and LTO|LTO]]. `#[inline]` makes the body available for codegen in every crate that uses it. Generic functions are always available, because they are instantiated in the using crate ([[Monomorphization]]).

Since Rust 1.75, "Automatically enable cross-crate inlining for small functions" ([PR #116505](https://github.com/rust-lang/rust/releases/tag/1.75.0)). The rule, from [`cross_crate_inline.rs`](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_mir_transform/cross_crate_inline.rs.html):

- `#[inline]`, `#[inline(always)]` and the internal `#[inline(force)]` are always cross-crate inlinable; `#[inline(never)]` never is. Source annotations are obeyed first.
- Otherwise a function qualifies only if it has **no calls, no unwinding, no landing pads, and at most a small number of MIR statements**, a budget an unstable `-Zcross-crate-inline-threshold` flag can change.
- No inference happens under incremental compilation, where more inlining would mean more recompilation after small edits.

rustc also has its own **MIR inliner**, which inlines before code generation to cut the work LLVM has to do; its unstable `-Zinline-mir` flag is documented with "default: no" ([unstable book](https://doc.rust-lang.org/beta/unstable-book/compiler-flags/inline-mir.html)), and I didn't confirm which optimization levels turn it on by default. Everything after that is LLVM's inliner with the thresholds above. In rustc 1.97 the old `-C inline-threshold` flag is gone: passing it gives "error: `-C inline-threshold`: this option has been removed (consider using `-Cllvm-args=--inline-threshold=...`)" (tested December 10, 2026).

### JITs - Inlining With a Profile and a Way Back

*A JIT inlines with a real profile and can undo a wrong guess, so it inlines speculatively through virtual calls that an ahead-of-time compiler must treat as unknown.*

A JIT compiles a hot method and builds an inlining tree from its call sites using the interpreter's profile: which receiver classes each virtual call has seen ([[Inline Caches and Code Patching]]). It can inline the common target behind a guard and fall back to [[Deoptimization and Speculation|deoptimization]] if the guard fails. HotSpot's C2 limits are in bytecode bytes: hot call sites may inline methods up to `FreqInlineSize` = 325 bytes, others only up to `MaxInlineSize` = 35 ([Fei Gao, leyden-dev, Sep 2025](https://mail.openjdk.org/pipermail/leyden-dev/2025-September/002706.html)).

The weakness is the same as LLVM's: bytecode size is a poor proxy for the machine code a callee becomes. Gao's proposal records profiled compiled sizes and uses them to avoid over-inlining, reporting a 3 to 5% smaller code cache with no performance change, and it was posted to Project Leyden's list because Leyden's training runs ([[AOT Caches and Training Runs]]) are a natural place to collect such a profile. [[JIT Inlining Heuristics]] covers the full rule sets of C2, Graal, V8 and .NET; [[JIT Compilation]] and [[Tiering Policies and Warm-up]] cover where these decisions sit in a JIT's life.

---

## ***Where It Is Now***

---

*As of December 2026 the default inliners are unchanged in their structure: hand-tuned cost models, with learned policies only for code size. The live work is about runaway growth, a 17-year-old bonus, and the caller-side benefits the cost model doesn't see.*

- **LLVM `main`, read December 10, 2026.** All the defaults in this note come from `main` ([InlineCost.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/InlineCost.cpp), [AnalysisOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/AnalysisOptions.td)). They now live in TableGen option files rather than scattered `cl::opt`s, which is why `opt --help-hidden` in LLVM 18 lists the flags but not their defaults. Code on `main` exempts call sites in functions with a non-callable calling convention, such as GPU kernel entry points, from the cold call site threshold. I couldn't date that change.
- **LLVM 23.1** added the `noipa` attribute and stopped `alwaysinline` from bypassing target-feature compatibility checks: "Inlining will only be performed if it is safe to do so" ([notes](https://releases.llvm.org/23.1.0/docs/ReleaseNotes.html)).
- **Exponential inlining.** Arthur Eubanks opened "Approaches to the inliner blowing up" on February 24, 2026 ([Discourse](https://discourse.llvm.org/t/approaches-to-the-inliner-blowing-up/89971)). Two patches compete: [#111104](https://github.com/llvm/llvm-project/pull/111104) adds the inlined function's cost to the call sites it creates, and [#181827](https://github.com/llvm/llvm-project/pull/181827) stops the `-O3` "locally hot" boost (threshold 525) from applying to call sites created by inlining. On [issue #181821](https://github.com/llvm/llvm-project/issues/181821) one reproducer shrank from about 9.5 MB of output to 25 KB with #181827. In the thread Nikita Popov argued the fix "has to come in the form of a generic limit of function growth due to inlining", recorded in a function attribute "so as to preserve idempotence", while Chandler Carruth called limiting the locally hot boost "a bit more promising as a short-term improvement". As of `main` on December 10, 2026, the 525 locally hot threshold still applies to every call site, so neither change has landed in that form.
- **The last-call bonus.** On December 1, 2026, an RFC argued the 15000 credit is unbounded and merges chains of single-caller functions into large hot functions with poor instruction-cache behaviour, proposing a size cap such as `Cost < Threshold * 4` or smaller per-target values. Eli Friedman and Arthur Eubanks replied that inlining a single-use function is a canonicalization and that block layout, BOLT or Propeller should fix the layout instead; on December 8 the author proposed detecting the specific switch-dispatch pattern (draft PR #250190). No decision yet ([RFC](https://discourse.llvm.org/t/rfc-lastcalltostaticbonus-rebalance-a-code-size-heuristic-against-runtime-performance/93028)).
- **Caller-side benefits.** [Issue #223012](https://github.com/llvm/llvm-project/issues/223012), reduced from Folly's `small_vector`, shows a callee rejected at the normal threshold whose inlining would let the *caller* prove a size stays zero and delete much of its own code. The cost model only measures how the callee simplifies, not the caller.
- **Learned inlining is for size only.** LLVM's MLGO policy decides inlining for size in production builds ([MLGO docs](https://llvm.org/docs/MLGO.html), [Trofin et al., 2021](https://arxiv.org/abs/2101.04808v1)), and Google's 2026 Magellan work used AlphaEvolve to write C++ inlining heuristics that beat the hand-written size heuristic by 5.23% ([Chen et al., 2026](https://arxiv.org/html/2601.21096)). The speed inliner remains the hand-tuned model above. Details in [[ML-Guided Optimization]].
- **GCC 16** lists no inliner change; its related news is speculative devirtualization, which "now handles general indirect function calls and supports speculating of more than one target" and so creates more direct calls for the inliner to consider ([GCC 16 changes](https://gcc.gnu.org/gcc-16/changes.html)).
- **Inlining and binary analysis.** An NDSS 2026 paper measured inlining ratios around 33% at `-O1` to `-O3` and showed that aggressive ("extreme") inlining, reaching 79.64% of functions in coreutils, cuts the accuracy of ML-based binary analysis ([Abusabha et al.](https://arxiv.org/html/2512.14045v1)). See [[Binary Lifting and Decompilation]].

---

## ***Trade-offs & Open Problems***

---

*Every inliner trades the same few things against each other, and the unsolved problems are all about information the decision doesn't have when it is made.*

| Choice | Gains | Costs |
|---|---|---|
| Higher threshold | More specialization, fewer calls in hot loops | Code size, i-cache misses, compile time, register pressure |
| Bottom-up SCC walk (LLVM) | Callees are already simplified, so estimates are realistic; idempotent | No global budget; exponential growth possible |
| Global priority queue (GCC IPA, LLVM module inliner) | Spends a budget where it pays most | Needs whole-unit view and re-scoring; order affects results |
| Large last-call bonus | Code size never grows from it; enables deletion of the original | Can merge many single-caller functions into one huge hot function |
| Profile-driven thresholds | Budget goes to hot paths | Only as good as the profile's coverage ([[Profile-Guided Optimization]]) |
| Speculative inlining (JITs) | Inlines through virtual calls | Needs guards and deoptimization, and recompilation when wrong |

Open problems:

- **Predicting downstream benefit.** The cost model sees what folds in the callee, not what the caller gains, nor whether a loop will vectorize afterwards ([issue #223012](https://github.com/llvm/llvm-project/issues/223012)).
- **A global budget that stays idempotent.** The 2026 LLVM discussion has candidates (growth attributes, priority ordering, penalizing depth) but no agreed design ([Discourse](https://discourse.llvm.org/t/approaches-to-the-inliner-blowing-up/89971)).
- **Speed, not just size, from learned policies.** Size is cheap to measure; run time needs benchmarks and is noisy ([[Compiler Benchmarking Methodology]]), which is why ML inliners so far target size.
- **Proxies for size.** IR instruction counts (LLVM), GCC's size estimates and bytecode bytes (HotSpot) all mispredict final machine code size.
- **Separate compilation.** Without LTO, a callee in another file or crate can't be inlined at all; with LTO, the inliner has the whole program but compile time grows ([[Linking and LTO]]).
- **Side effects outside performance.** Inlining changes stack traces, symbol tables and the shape binary analysis tools rely on ([Abusabha et al.](https://arxiv.org/html/2512.14045v1)).

---

## ***Resources***

---

*Compiler source for the current numbers, mailing-list threads for the reasoning, then the papers.*

**LLVM**

- Cost model: [InlineCost.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/InlineCost.cpp) (`updateThreshold`, `costBenefitAnalysis`, `getCallsiteCost`), [InlineCost.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Analysis/InlineCost.h) (`InlineConstants`), [TargetTransformInfoImpl.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Analysis/TargetTransformInfoImpl.h) (15000, 150%, multipliers).
- Defaults: [AnalysisOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/AnalysisOptions.td), [IPOOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/IPOOptions.td), [PassesOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassesOptions.td).
- Driver and order: [Inliner.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/Inliner.cpp), [InlineOrder.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/InlineOrder.cpp), [PassBuilderPipelines.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassBuilderPipelines.cpp).
- 2026 discussion: [Approaches to the inliner blowing up](https://discourse.llvm.org/t/approaches-to-the-inliner-blowing-up/89971), [PR #111104](https://github.com/llvm/llvm-project/pull/111104), [PR #181827](https://github.com/llvm/llvm-project/pull/181827), [LastCallToStaticBonus RFC](https://discourse.llvm.org/t/rfc-lastcalltostaticbonus-rebalance-a-code-size-heuristic-against-runtime-performance/93028), [issue #223012](https://github.com/llvm/llvm-project/issues/223012).
- [LLVM 23.1 release notes](https://releases.llvm.org/23.1.0/docs/ReleaseNotes.html), [LLVM 13 release notes](https://releases.llvm.org/13.0.0/docs/ReleaseNotes.html), [MLGO docs](https://llvm.org/docs/MLGO.html).

**GCC**

- [ipa-inline.cc](https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/ipa-inline.cc) (design comment, limit checks, early inliner).
- [Optimize Options](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html) (`-finline-small-functions`, `-finline-functions`, `-fearly-inlining`, `-fpartial-inlining`); parameter defaults from `gcc -Q --help=params`.
- Jan Hubicka, [Remove overall growth from badness metrics (Jan 2019)](https://gcc.gnu.org/pipermail/gcc-patches/2019-January/514494.html); [GCC 10 changes](https://gcc.gnu.org/gcc-10/changes.html); [GCC 16 changes](https://gcc.gnu.org/gcc-16/changes.html).

**Rust, C++, JVM**

- [cross_crate_inline.rs](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_mir_transform/cross_crate_inline.rs.html), [Rust 1.75.0 release](https://github.com/rust-lang/rust/releases/tag/1.75.0), [`-Zinline-mir`](https://doc.rust-lang.org/beta/unstable-book/compiler-flags/inline-mir.html).
- [cppreference: inline specifier](https://en.cppreference.com/w/cpp/language/inline.html).
- Fei Gao, [Leverage profiled compiled size to avoid aggressive inlining (leyden-dev, Sep 2025)](https://mail.openjdk.org/pipermail/leyden-dev/2025-September/002706.html).

**Papers and explainers**

- R. W. Scheifler, ["An analysis of inline substitution for a structured programming language"](https://cacm.acm.org/research/an-analysis-of-inline-substitution-for-a-structured-programming-language), CACM 1977.
- P. P. Chang, W. W. Hwu, ["Profile-Guided Automatic Inline Expansion for C Programs"](https://www.ideals.illinois.edu/items/100605), Illinois CSL report, 1991.
- A. Ayers, R. Gottlieb, R. Schooler, ["Aggressive Inlining"](https://groups.csail.mit.edu/cag/crg/papers/ayers97inlining.pdf), PLDI 1997.
- O. Waddell, R. K. Dybvig, ["Fast and Effective Procedure Inlining"](https://legacy.cs.indiana.edu/~dyb/pubs/inlining.pdf), SAS 1997 (expanded TR 484, 2004).
- T. Theodoridis, T. Grosser, Z. Su, ["Understanding and Exploiting Optimal Function Inlining"](https://api.crossref.org/works/10.1145%2F3503222.3507744), ASPLOS 2022, pp. 977 to 989.
- M. Trofin et al., [MLGO](https://arxiv.org/abs/2101.04808v1), 2021; Chen et al., [Magellan](https://arxiv.org/html/2601.21096), 2026.
- O. Abusabha et al., ["A Deep Dive into Function Inlining and its Security Implications for ML-based Binary Analysis"](https://arxiv.org/html/2512.14045v1), NDSS 2026.
- Matt Godbolt, ["Inlining - the ultimate optimisation"](https://bbv.xania.org/202512/17-inlining-the-ultimate-optimisation), December 2025.

**Experiments in this note** were run on December 10, 2026 with Clang/LLVM 18.1.3, GCC 13.3 and rustc 1.97.0 (LLVM 22.1.6), x86-64, using the compilers' own remarks (`-Rpass=inline`, `-fopt-info-inline-all`, rustc's `-C remark=inline`) and assembly output. The thresholds quoted from LLVM `main` match what LLVM 18 printed for every case shown. Numbers are the compilers' internal units, not timings.

---

## ***Related Notes***

---

*What inlining enables, what substitutes for it, and where the information it lacks would come from.*

- [[Classic Optimizations]] — The scalar passes inlining feeds, an introductory inlining example, and phase ordering.
- [[Function Specialization]] — Cloning a callee per constant argument; the alternative when inlining is too big.
- [[Partial Inlining and Function Outlining]] — Inlining only a function's cheap guard and outlining the rest, for callees too big to inline whole.
- [[Virtual and Interface Dispatch]] — Devirtualization, which turns indirect calls into inlinable direct ones.
- [[Existential Specialization]] — Specializing code that calls through a vtable or witness table.
- [[Monomorphization]] — Why generic code is always available for inlining in Rust and C++.
- [[Call Graph Construction]] — The graph and SCCs the bottom-up inliner walks.
- [[Escape Analysis]] — SROA and scalar replacement, the most common payoff of inlining.
- [[Profile-Guided Optimization]] — Hot and cold call sites, and the cost-benefit path.
- [[Sample-Profile Inlining]] — The inliner that replays decisions from AutoFDO and CSSPGO profiles before this one runs.
- [[ML-Guided Optimization]] — MLGO and Magellan, learned inlining for size.
- [[Linking and LTO]] — Cross-module inlining, and why separate compilation blocks it.
- [[Code Layout]] — The instruction-cache side of code growth, and the fix proposed for over-inlining.
- [[Register Allocation]] — Where longer live ranges from inlining get paid for.
- [[Partial Evaluation and Self-Specializing Interpreters]] — Inlining and specialization taken to a whole program.
- [[Closure Conversion and Defunctionalization]] — Higher-order calls that inlining has to see through.
- [[Inline Caches and Code Patching]] — The receiver profile a JIT uses to inline virtual calls.
- [[Deoptimization and Speculation]] — How a JIT undoes a speculative inline.
- [[JIT Compilation]] — Inlining in a compiler that runs while the program does.
- [[Binary Lifting and Decompilation]] — Inlined code is what decompilers and binary similarity tools have to undo.
- [[Static Branch Prediction]] — How hints and heuristics mark call sites cold when there is no profile.
- [[JIT Inlining Heuristics]] — HotSpot C2, Graal, V8 and .NET thresholds and the profile-driven guarded inlining behind them.
- [[Stack Frame Layout and Slot Coloring]] — Why inlined callees' buffers usually share stack space instead of adding up.
