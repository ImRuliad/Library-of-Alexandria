---
tags:
  - compilers
  - optimization
  - inlining
  - pgo
  - autofdo
  - csspgo
  - sample-profile
  - thinlto
  - llvm
  - gcc
  - go
status: complete
sources:
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/SampleProfile.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Transforms/IPO/SampleProfile.h
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/IPOOptions.td
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Utils/SampleProfileLoaderBaseUtil.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/tools/llvm-profgen/CSPreInliner.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassBuilderPipelines.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/ProfileData/SampleProfReader.cpp
  - https://github.com/llvm/llvm-project/blob/llvmorg-18.1.3/llvm/lib/Transforms/IPO/SampleProfile.cpp
  - https://github.com/llvm/llvm-project/blob/llvmorg-19.1.0/llvm/lib/Transforms/IPO/SampleProfile.cpp
  - https://github.com/llvm/llvm-project/commit/8d6568b56b
  - https://github.com/llvm/llvm-project/commit/b7fca57493
  - https://github.com/llvm/llvm-project/commit/0b6985a3c6
  - https://lists.llvm.org/pipermail/llvm-dev/2020-August/144101.html
  - https://lists.llvm.org/pipermail/llvm-branch-commits/2021-February/019721.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210329/898727.html
  - https://llvm.org/devmtg/2024-04/slides/TechnicalTalks/He-Yu-Wang-Oh-RevampingSamplingBasedPGO.pdf
  - https://htyu.github.io/paper/Revamping_Sampling_based_PGO_with_Context_sensitivity_and_Pseudo_instrumentation_preprint.pdf
  - https://research.google/pubs/pub45290/
  - https://github.com/llvm/llvm-project/pull/243631
  - https://github.com/llvm/llvm-project/pull/243577
  - https://github.com/llvm/llvm-project/pull/234094
  - https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/auto-profile.cc
  - https://gcc.gnu.org/gcc-16/changes.html
  - https://gcc.gnu.org/pipermail/gcc/2026-April/247990.html
  - https://github.com/golang/go/blob/master/src/cmd/compile/internal/inline/inl.go
  - https://doc.rust-lang.org/unstable-book/compiler-flags/profile-sample-use.html
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Sample Profile Records|What a Sample Profile Records]]
    - [[#Why Counts Force Inlining|Why Counts Force Inlining]]
    - [[#Hot Means the Top 99 Percent|Hot Means the Top 99 Percent]]
    - [[#Context From Inlining Versus Context From Stacks|Context From Inlining Versus Context From Stacks]]
    - [[#What Happens to Instances Not Re-Inlined|What Happens to Instances Not Re-Inlined]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#LLVM - Where the Sample Loader Inlines|LLVM - Where the Sample Loader Inlines]]
    - [[#LLVM - The Replay Inliner (AutoFDO)|LLVM - The Replay Inliner (AutoFDO)]]
    - [[#Worked Example - Replay in Clang 18|Worked Example - Replay in Clang 18]]
    - [[#LLVM - The Priority Inliner (CSSPGO)|LLVM - The Priority Inliner (CSSPGO)]]
    - [[#llvm-profgen - The Global Pre-Inliner|llvm-profgen - The Global Pre-Inliner]]
    - [[#ThinLTO - Pre-Link Holds Back, Post-Link Inlines|ThinLTO - Pre-Link Holds Back, Post-Link Inlines]]
    - [[#Worked Example - An Inline Across Modules|Worked Example - An Inline Across Modules]]
    - [[#GCC - AFDO Early Inline and Offlining|GCC - AFDO Early Inline and Offlining]]
    - [[#Go - Hot Call Sites From pprof|Go - Hot Call Sites From pprof]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A sampled profile (AutoFDO, CSSPGO) is recorded on an already-optimized binary, so its counts are filed under that binary's inlining. Before the compiler can use those counts it has to rebuild the same inline tree, then decide which of the old inlines to keep, which to drop, and which new ones the profile justifies.*

- **The core constraint.** Sampled profiles come from `perf` on a production build, and debug info attributes every sample to an *inline stack* (this line of `checksum`, inlined into `work`, inlined into `main`). Counts for an inlined copy only have somewhere to land if the new build inlines the same call. So the sample loader runs its own inliner *before* the normal one, to "replay" hot inlines from the profiled binary ([SampleProfile.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/SampleProfile.cpp)).
- **AutoFDO-style replay (LLVM's default for plain sample profiles).** A call site is a candidate only if it was inlined in the profiled binary ("The callsite was not inlined in the original binary" is the comment on the rejection path, [SampleProfileLoaderBaseUtil.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Utils/SampleProfileLoaderBaseUtil.cpp)), and it is re-inlined if its inlined samples count as hot. Since LLVM 19 the cost must also stay under 3000; LLVM 18 accepted any cost that was legal.
- **CSSPGO's priority inliner.** Context-sensitive profiles switch LLVM to a top-down, call-count-ordered inliner with a per-function size cap of 12x the original size, clamped to 100 to 10,000 instructions, plus hot and cold thresholds of 3000 and 45 ([SampleProfile.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Transforms/IPO/SampleProfile.h)). Meta reported about 1% geomean on SPEC2006 from this inliner alone, with smaller code ([commit, Feb 2021](https://lists.llvm.org/pipermail/llvm-branch-commits/2021-February/019721.html)).
- **The decision moves into the profiling tool.** `llvm-profgen`'s pre-inliner makes global top-down inline decisions using real machine-code byte sizes from the profiled binary, marks the chosen contexts, and merges the rest into base profiles. The compiler then inlines every marked context unconditionally ([CSPreInliner.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/tools/llvm-profgen/CSPreInliner.cpp)).
- **ThinLTO splits the work.** In pre-link the sample loader inlines what is in the module, records the GUIDs of hot callees defined elsewhere as import hints, and the regular inliner's hot-call-site threshold is set to 0 so it doesn't disturb the profile. Post-link reloads the profile and finishes the inlining after import ([PassBuilderPipelines.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassBuilderPipelines.cpp)).
- **Measured here (Clang 18.1.3, hand-written profile).** A 645-cost function that `-O2` refused to inline (threshold 225) was re-inlined through a two-level inline stack once the profile said it had been, and `main` grew from 301 to 549 bytes. With ThinLTO the same inline happened only at link time, after the pre-link object carried `checksum`'s GUID as an import hint.
- **As of December 2026:** LLVM merged pre-inliner checks that respect indirect-call promotion limits (Dec 7) and import-hint propagation through inlining (Dec 8); patches to honor `always_inline`/`noinline` in the pre-inliner and to recover lost inline contexts are under review. GCC 16 added Arm SPE to `gcc-auto-profile`, and an April 2026 RFC proposes a GCC-native AutoFDO profile tool.

---

## ***The Problem***

---

*Instrumented PGO counts the IR the compiler is about to optimize; sampled PGO counts machine code that has already been inlined, unrolled and laid out. Inlining is where that mismatch bites hardest, because the profile's shape is the previous build's inline tree.*

[[Profile-Guided Optimization]] covers why sampled profiles won in production: no special training build, near-zero overhead, profiles from real traffic. The price is that the profile describes the *output* of the last compile. Three problems follow for [[Inlining]]:

1. **Where do the counts go?** When `checksum` was inlined into `work` in the profiled binary, its samples were recorded under `work`'s inline stack, not under `checksum`. If this build does not inline that call, the samples describe code that doesn't exist and must be moved somewhere else (the standalone `checksum`), losing what was specific to that caller.
2. **Whose decision is it?** The profile is shaped by the last build's inliner, which used no profile or an older one. A profile that only knows about previous inlines "can only replay or prune the previous inlining", as the CSSPGO RFC put it ([He, llvm-dev, Aug 2020](https://lists.llvm.org/pipermail/llvm-dev/2020-August/144101.html)). New hot call sites have no per-caller counts until they are inlined once.
3. **Modules and stale code.** With ThinLTO the caller and callee may sit in different modules, so the pre-link compile cannot inline at all, and any inlining or loop unrolling it does changes the IR the post-link compile must match the profile against. Meanwhile the source moves on between the profiled build and this one.

The rest of this note is how LLVM, GCC and Go answer those three questions, and what it costs.

---

## ***Foundations***

---

*Four ideas carry the whole topic: profiles keyed by inline stacks, a hotness cut-off from the profile summary, two ways of getting calling context, and what happens to samples of inlines that are not repeated.*

### What a Sample Profile Records

*Each function gets a total, an entry count, per-line counts, and nested profiles for every call site that was inlined into it.*

LLVM's text format (the binary and extended-binary formats carry the same tree) gives each function a header `name:total_samples:head_samples`, then indented lines `offset[.discriminator]: count`, where `offset` is the source line minus the function's first line, and nested headers for inlined call sites ([SampleProfReader.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/ProfileData/SampleProfReader.cpp)). The profile used in the worked examples below, as `llvm-profdata show --sample` reads it:

```text
main:1101000:1
 2: 400
 3: 200
 5: 400
 5: work:1100000            # call on main+5 was inlined; work's samples nest here
  1: checksum:1100000       # ...and work+1 inlined checksum
   3: 91000                 # checksum+3 .. checksum+14: the loop body
   ...
   14: 91000
 7: rare:24                 # main+7 inlined rare, which inlined checksum, but cold
  1: checksum:24
   3: 2
   ...
```

**In plain English:** the profile is a tree that mirrors the profiled binary's inlining. `checksum` has no top-level entry at all; every sample it got was inside an inlined copy. A profile converter such as `create_llvm_prof` (AutoFDO) or `llvm-profgen` builds this tree from debug info's inlined-subroutine records; [[Profile-Guided Optimization]] has the collection commands.

### Why Counts Force Inlining

*The loader annotates a function by looking up each instruction's inline stack in the tree, so the IR must have the same inline structure first.*

Annotation reads each instruction's debug location, which after inlining includes the chain of call sites it was inlined through, and looks that chain up in the profile tree. Before any inlining, the IR for `work` contains a plain call to `checksum`; the 1,100,000 samples recorded at `main → work → checksum` cannot be attached to anything. So the loader walks call sites, and wherever the profile has a nested profile for that call site and it is hot, it inlines the callee first, then annotates. LLVM's header comment for the routine says it inlines hot call sites and "add[s] the callee's callsites to the caller", iterating until nothing changes ([SampleProfile.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/SampleProfile.cpp)). GCC's auto-profile pass describes the same step as phase 3 of its pipeline ([auto-profile.cc](https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/auto-profile.cc)).

### Hot Means the Top 99 Percent

*"Hot" is a count threshold derived from the whole profile, not a fixed number.*

The loader builds a profile summary: counts sorted from largest down, with the minimum count needed to cover each cumulative percentile. A count is hot if it is at least the count needed to cover 99% of all samples (LLVM's default hot cut-off of 990000 per million; it is visible as `!{i32 990000, i64 91000, i32 12}` in the summary metadata of the worked example: 12 counts of at least 91000 cover 99%).

$$
H = \min\Big\{\, c \;:\; \sum_{c_i \ge c} c_i \;\ge\; 0.99 \sum_i c_i \Big\}, \qquad \text{callsite hot} \iff \text{total samples of its inlined instance} \ge H
$$

**In plain English:** sort every line count from biggest to smallest and walk down until you have covered 99% of all samples; the count where you stop is the bar. An inlined copy is hot if its total samples reach that bar ([SampleProfileLoaderBaseUtil.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Utils/SampleProfileLoaderBaseUtil.cpp)). With `-fprofile-sample-accurate` or a profile symbol list, anything not cold counts.

### Context From Inlining Versus Context From Stacks

*AutoFDO only has per-caller counts for calls that happened to be inlined; CSSPGO gets them for any call from sampled call stacks.*

| | AutoFDO (line-based) | CSSPGO (context-sensitive) |
|---|---|---|
| Where context comes from | The profiled binary's inline stacks in debug info | Stack samples, virtually unwound by `llvm-profgen` |
| Calls not inlined last time | One merged profile for the callee | A separate profile per call path, e.g. `[main:12 @ bar:3 @ foo]` |
| Block identity | Line offset + discriminator | Pseudo-probe IDs, stable across optimization |
| Who decides inlining | Sample loader replays and prunes | Pre-inliner in `llvm-profgen`, then the loader |
| Sample-loader inliner | Replay (`inlineHotFunctions`) | Priority queue (`inlineHotFunctionsWithPriority`) |

The context format and the "replay or prune" limitation are from the CSSPGO RFC ([He, Aug 2020](https://lists.llvm.org/pipermail/llvm-dev/2020-August/144101.html)); pseudo-probes and the virtual unwinder are covered in [[Profile-Guided Optimization]] and [[Stack Unwinding and Exception Tables]].

### What Happens to Instances Not Re-Inlined

*Samples of an inlined copy that this build doesn't inline are merged back into the callee's standalone profile, or used to scale it.*

If the loader decides not to re-inline `rare → checksum`, those 24 samples are folded into `checksum`'s out-of-line profile (`sample-profile-merge-inlinee`, on by default) rather than thrown away ([IPOOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/IPOOptions.td)). GCC calls this *offlining*: phase 4 of its pass offlines "all functions that has been inlined in the train run but were not inlined in early inlining nor AFDO inline" ([auto-profile.cc](https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/auto-profile.cc)). Merging is lossy, since the callee's profile becomes a blend of every caller, which is exactly the information context-sensitive profiling tries to keep.

---

## ***How We Got Here***

---

*Sample-profile inlining began as a necessity for annotation and became an inliner in its own right once context-sensitive profiles gave it something to decide with.*

```mermaid
timeline
    title Sample-profile inlining
    2013 : LLVM SampleProfileLoader pass (Novillo)
    2015 : Inline stacks in gcov AutoFDO profiles, hot and cold inlined callee tests
    2016 : AutoFDO paper at CGO
    2020 : CSSPGO RFC (context-sensitive, pseudo-probes)
    2021 : Priority inliner in the sample loader, llvm-profgen pre-inliner
    2023 : Go 1.21 PGO, hot call sites from pprof
    2024 : CSSPGO paper at CGO, LLVM 19 caps replay at the hot threshold
    2026 : Pre-inliner ICP limits, import-hint propagation, GCC SPE support
```

| Year | Event | Why it mattered |
|---|---|---|
| 2013 | Diego Novillo lands the `SampleProfileLoader` pass in LLVM ([8d6568b](https://github.com/llvm/llvm-project/commit/8d6568b56b)) | Sampled profiles enter LLVM, first as plain per-line counts |
| 2015 | Inline stacks in AutoFDO's gcov-encoded profiles ([b7fca57](https://github.com/llvm/llvm-project/commit/b7fca57493)); tests for hot and cold inlined functions ([0b6985a](https://github.com/llvm/llvm-project/commit/0b6985a3c6)) | Profiles keyed by inline stacks, and the loader replays hot inlines |
| 2016 | AutoFDO paper: 10.5% geomean, 85% of instrumented FDO's gains ([Chen, Li, Moseley, CGO 2016](https://research.google/pubs/pub45290/)) | Sampled PGO, and with it replayed inlining, becomes Google's default |
| 2020 | CSSPGO RFC from Meta: context-sensitive profiles, pseudo-probes, 2.04% over AutoFDO and 4.06% smaller `.text` on SPEC2006 ([llvm-dev](https://lists.llvm.org/pipermail/llvm-dev/2020-August/144101.html)) | Per-caller counts no longer depend on what was inlined last time |
| Feb 2021 | Call-site prioritized inliner in the sample loader, about 1% on SPEC2006 with smaller code ([commit](https://lists.llvm.org/pipermail/llvm-branch-commits/2021-February/019721.html)) | The loader stops only replaying and starts choosing by call count and size |
| Mar 2021 | Context-sensitive global pre-inliner in `llvm-profgen` ([commit](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210329/898727.html)) | Decisions made offline with whole-program view and real sizes |
| 2024 | CSSPGO paper: 1 to 5% over AutoFDO on Meta server workloads ([CGO 2024](https://htyu.github.io/paper/Revamping_Sampling_based_PGO_with_Context_sensitivity_and_Pseudo_instrumentation_preprint.pdf), [slides](https://llvm.org/devmtg/2024-04/slides/TechnicalTalks/He-Yu-Wang-Oh-RevampingSamplingBasedPGO.pdf)); LLVM 19 makes replay respect the 3000 hot threshold instead of `INT_MAX` ([18.1.3](https://github.com/llvm/llvm-project/blob/llvmorg-18.1.3/llvm/lib/Transforms/IPO/SampleProfile.cpp) vs [19.1.0](https://github.com/llvm/llvm-project/blob/llvmorg-19.1.0/llvm/lib/Transforms/IPO/SampleProfile.cpp)) | Huge functions are no longer re-inlined just because they were before |
| 2026 | See [[#Where It Is Now|Where It Is Now]] | Correctness of import hints and indirect-call contexts under ThinLTO |

---

## ***How It Works***

---

*The same three steps everywhere: find call sites the profile has nested data for, decide which to inline using hotness and size, then reconcile the counts of everything not inlined.*

### LLVM - Where the Sample Loader Inlines

*The loader runs early, right after the first cleanup passes and before the main CGSCC inliner, so later passes see annotated, already-replayed IR.*

```mermaid
flowchart LR
    FE[Clang IR] --> EF["Early cleanup<br/>SimplifyCFG, SROA, EarlyCSE"]
    EF --> SPL["SampleProfileLoader<br/>inline hot profiled call sites,<br/>then annotate counts"]
    SPL --> ICP["Indirect call promotion<br/>(not in LTO pre-link)"]
    ICP --> CG["CGSCC inliner<br/>(threshold 3000 at hot sites,<br/>45 at cold)"]
    CG --> REST[Rest of -O2]
```

The pipeline comment says the profile is annotated "right after early FPM to ensure freshness of the debug info" ([PassBuilderPipelines.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassBuilderPipelines.cpp)). Functions are processed top-down over the profiled call graph (`sample-profile-top-down-load`, on by default), so a caller's decisions are made before its callees are annotated and merged into. The regular cost-model inliner ([[Inlining]]) runs afterwards with the annotated counts, so it can still inline new hot call sites using its own 3000 hot and 45 cold thresholds.

### LLVM - The Replay Inliner (AutoFDO)

*For a plain line-based profile, LLVM re-inlines call sites that the profiled binary inlined and that are hot, and leaves the rest to the normal inliner.*

`inlineHotFunctions` loops over every basic block of the function ([SampleProfile.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/SampleProfile.cpp)):

- **Candidates.** A call is a candidate if the profile has a nested profile for that call site, i.e. it was inlined in the profiled binary.
- **Hotness is per block.** If any candidate in a block is hot, *all* candidates in that block are queued. Otherwise only cold candidates that look good for size (`sample-profile-inline-size`) are queued. The 2021 commit message criticised exactly this, saying all call sites in a block become hot if one is.
- **Indirect calls.** Each profiled target of an indirect call is checked separately; hot targets are promoted to a guarded direct call and inlined.
- **Cost.** `shouldInlineCandidate` runs the normal cost analyzer only to check legality and get a cost. In LLVM 18 the old inliner accepted any cost with threshold `INT_MAX`; since LLVM 19 it compares against the hot-call-site threshold (3000) "to prevent huge functions from being inlined". `always_inline` and `noinline` are honored.
- **Recursion is skipped,** and the loop repeats so a newly inlined body's own profiled call sites get their turn.
- **Afterwards,** samples of profiled call sites that were *not* re-inlined are merged into the callee's base profile, as described in [[#What Happens to Instances Not Re-Inlined|Foundations]].

The flag `-mllvm -disable-sample-loader-inlining` (now `sample-loader-inlining=false`) turns the replay off and only merges, and `-sample-profile-inline-replay=<remarks.yaml>` replays a set of inline decisions from an earlier build's optimization remarks instead of from the profile ([IPOOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/IPOOptions.td)).

### Worked Example - Replay in Clang 18

*A function too big for the normal inliner gets inlined through two levels because the profile says it was; its cold twin does not.*

The source: `checksum` is a loop with twelve calls to a `noinline` helper, called from `work` (hot, called 100,000 times from `main`) and from `rare` (called only if `argc > 5`).

```c
static unsigned checksum(const unsigned char *p, int n) {   // line 7
  unsigned h = 2166136261u;
  for (int i = 0; i < n; i++) {
    h = mix(h ^ (h >> 1), p[i] + 0u);                       // 12 such lines
    ...
  }
  return h;
}
unsigned work(const unsigned char *p, int n) { return checksum(p, n); }
unsigned rare(const unsigned char *p, int n) { return checksum(p, n) + 1; }
int main(int argc, char **argv) {                           // line 34
  ...
  for (int r = 0; r < 100000; r++)
    acc += work(buf, 256);                                  // main+5
  if (argc > 5)
    acc += rare(buf, 256);                                  // main+7
  ...
}
```

Without a profile, `clang -O2 -g -Rpass-missed=inline`:

```text
app.c:27:10: remark: 'checksum' not inlined into 'work' because too costly to inline (cost=645, threshold=225)
app.c:31:10: remark: 'checksum' not inlined into 'rare' because too costly to inline (cost=645, threshold=225)
```

With the hand-written profile from [[#What a Sample Profile Records|Foundations]] (`-fprofile-sample-use=app.prof -Rpass=sample-profile-inline -Rpass-analysis=sample-profile-inline`):

```text
app.c:39:12: remark: previous inlining reattempted for hotness: 'work' into 'main'
app.c:39:12: remark: 'work' inlined into 'main' to match profiling context with (cost=0, threshold=2147483647) at callsite main:5:12;
app.c:27:10: remark: previous inlining reattempted for hotness: 'checksum' into 'main'
app.c:27:10: remark: 'checksum' inlined into 'main' to match profiling context with (cost=695, threshold=2147483647) at callsite work:1:10 @ main:5:12;
app.c:41:12: remark: previous inlining not repeated: 'rare' into 'main'
app.c:31:10: remark: previous inlining not repeated: 'checksum' into 'rare'
```

| | `main` size (`nm -S`) | `checksum` out of line |
|---|---|---|
| `-O2`, no profile | 301 bytes | 260 bytes, called from `work` and `rare` |
| `-O2` + sample profile | 549 bytes | 258 bytes, still needed by `rare` |

**What this shows.** The 1,100,000-sample nest under `main → work → checksum` is hot, so the loader inlined `work` and then, inside that copy, `checksum`, at a cost of 695 that the normal inliner would never accept at 225. `threshold=2147483647` is LLVM 18's `INT_MAX`; on LLVM 19 or later the same call would be checked against 3000 and still pass. The 24-sample `rare` nest is far below the hot bar (91000), so it was "not repeated" and its samples were merged into `checksum`'s own profile.

**Caveats.** The profile is written by hand, not collected with `perf`, and there are no timings. One pitfall found while building it: a profile line whose source line holds several basic blocks (`for (...) acc += work(...)` on one line) gets discriminators in the IR, and a profile entry without them matched nothing, so the whole function stayed unannotated. Real converters emit the discriminators.

### LLVM - The Priority Inliner (CSSPGO)

*With a context-sensitive or probe-based profile, LLVM switches to a top-down inliner that takes the most-called sites first and stops at a size budget.*

When the profile is context-sensitive, pre-inlined or probe-based, the loader turns on call-site prioritized inlining, size-driven inlining of cold sites, recursive inlining, profi inference and ext-TSP block layout ([SampleProfile.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/SampleProfile.cpp)). `inlineHotFunctionsWithPriority` puts every candidate in a priority queue ordered by call-site count and works breadth-first until the queue is empty or the function hits its size limit:

$$
\text{SizeLimit}(F) = \operatorname{clamp}\big(\,12 \cdot \text{size}(F),\; 100,\; 10000\,\big) \text{ IR instructions}
$$

**In plain English:** a function may grow to twelve times its starting size, but never stop below 100 instructions or grow past 10,000. The source comment explains why a cap is needed even though each candidate passed its own cost check: "with top-down inlining, we can grow inliner size significantly with large number of smaller inlinees each pass the cost check." Each candidate's cost is then compared with 3000 if its call-site count is hot, or 45 if not (and cold sites are refused outright unless size inlining is on). Defaults are in [SampleProfile.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Transforms/IPO/SampleProfile.h).

Indirect calls are promoted for at most 3 targets per call site, and targets after the first must pass a 25% relative-hotness check (`sample-profile-icp-max-prom`, `sample-profile-icp-relative-hotness`, `sample-profile-icp-relative-hotness-skip`, [IPOOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/IPOOptions.td)). See [[Virtual and Interface Dispatch]] for what promotion buys.

The 2021 commit gave the reasons for each design choice: top-down "to better leverage context-sensitive profile", prioritized because "with size cap, inlining order also becomes important", so the budget goes to the most beneficial call sites first, and breadth-first so a spent budget leaves a balanced inline tree rather than one deep path ([commit](https://lists.llvm.org/pipermail/llvm-branch-commits/2021-February/019721.html)).

### llvm-profgen - The Global Pre-Inliner

*CSSPGO decides most inlining before the compiler runs, in the tool that turns `perf` data into a profile, using byte sizes measured in the profiled binary.*

The pre-inliner was added because merging a not-inlined context back into the callee's base profile cannot happen across ThinLTO modules, and because size estimated from the previous build's machine code "could also be more accurate than the inline cost estimation in the compiler" ([commit, Mar 2021](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210329/898727.html)). The algorithm in [CSPreInliner.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/tools/llvm-profgen/CSPreInliner.cpp):

1. Build the profiled call graph, dropping cold edges for stability, and visit functions top-down (reverse SCC order, members sorted by call-site hotness).
2. For each function, queue its child contexts in the context trie with their call counts and their byte size *in that context* from the profiled binary.
3. Pop the hottest candidate. Its threshold scales linearly with hotness:

$$
h = \min\!\Big(1,\ \frac{\text{count} - C_{\text{cold}}}{C_{10\%} - C_{\text{cold}}}\Big), \qquad
T = 100 \cdot T_{\text{hot}} \cdot h + T_{\text{cold}} + 1, \qquad \text{inline if size} < T
$$

**In plain English:** $C_{\text{cold}}$ is the cold count cut-off and $C_{10\%}$ the count covering the top 10% of samples. A call site at or above $C_{10\%}$ gets the full threshold, one at the cold cut-off gets almost none; cold sites use $T_{\text{cold}}$ alone. The pre-inliner's defaults are $T_{\text{hot}} = 1500$, $T_{\text{cold}} = 0$ and a size cap up to 50,000, and a context that *was* inlined in the profiled binary gets its threshold multiplied by 100 (`csspgo-preinliner-multiplier-for-previous-inlining`), because the compiler that made that decision "has more insight and knowledge about functions based on their IR and attribures".

4. Mark accepted contexts `ContextShouldBeInlined`, add their children to the queue, and stop at the function's size cap.
5. Merge every context not marked into its base profile, drop them from the output, and set `ProfileIsPreInlined`.

The compiler side is short: when `sample-profile-use-preinliner` is on (the default for pre-inlined profiles), a candidate whose context carries that mark returns `InlineCost::getAlways("preinliner")`, and no negative decisions are needed because those contexts were already merged away ([SampleProfile.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/SampleProfile.cpp)). For a profile that is pre-inlined but not context-sensitive, the loader drops its size budget entirely, since "the contexts in the profile are either all from inlining in the prevoius build or pre-computed by the preinliner with a size cap".

### ThinLTO - Pre-Link Holds Back, Post-Link Inlines

*In ThinLTO the per-module compile must not change the IR in ways that break profile matching later, and must tell the linker which callees the profile wants inlined.*

Several pre-link rules in [PassBuilderPipelines.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassBuilderPipelines.cpp) and [SampleProfile.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/SampleProfile.cpp) exist only for sample profiles:

| Pre-link rule | Why, per the source |
|---|---|
| CGSCC inliner's hot-call-site threshold set to 0 | Hot call-site inlining "makes profile annotation in the backend inaccurate" |
| No indirect call promotion | It "makes it hard for the profile annotation to be accurate in the LTO backend" |
| No full loop unrolling | It "changes IR to makes profile annotation in back compile inaccurate" |
| Sample loader still inlines in-module profiled call sites | The callee body is available, so replay works |
| Hot profiled callees defined in other modules are recorded as import GUIDs | Hot call targets "may not be available in IR because full profile annotation cannot be done until backend compilation" |

The GUIDs go into the caller's `function_entry_count` metadata, and the ThinLTO summary turns them into strong call edges, so the thin link imports those callees and the post-link compile, which reloads the profile, can inline them. With a flattened profile the post-link stage does not reload it. [[Linking and LTO]] covers the summary and import mechanics.

### Worked Example - An Inline Across Modules

*Split `checksum` into its own file and the same inline happens one stage later, carried across by an import hint.*

`lib.c` holds `mix` and `checksum`; `main.c` holds `work`, `rare` and `main` at the same line offsets, so the same profile applies. Compile with `-flto=thin -fprofile-sample-use=app.prof`:

```text
# main.c, pre-link
main.c:16:12: remark: previous inlining reattempted for hotness: 'work' into 'main'
main.c:16:12: remark: 'work' inlined into 'main' to match profiling context with (cost=0, threshold=2147483647) at callsite main:5:12;
main.c:4:10: remark: previous inlining reattempted for hotness: 'checksum' into 'main'
main.c:18:12: remark: previous inlining not repeated: 'rare' into 'main'
main.c:18:12: remark: 'rare' inlined into 'main' with (cost=5, threshold=45) at callsite main:7:12;
```

`checksum` was reattempted but is only a declaration here, so nothing was inlined. The pre-link bitcode (`llvm-dis main.o`) shows what was recorded instead:

```llvm
define dso_local noundef i32 @main(...) !prof !90 { ... }
!90 = !{!"function_entry_count", i64 2, i64 -5705742643245326046}
```

As an unsigned 64-bit number that GUID is 12741001430464225570, the low 8 bytes of `MD5("checksum")`: the hint that `main` wants `checksum` imported. At link time with `ld.lld` (`-Wl,-mllvm,-pass-remarks=sample-profile-inline`):

```text
main.c:4:10: previous inlining reattempted for hotness: 'checksum' into 'main'
main.c:4:10: 'checksum' inlined into 'main' to match profiling context with (cost=635, threshold=2147483647) at callsite work:1:10 @ main:5:12;
main.c:8:10: previous inlining not repeated: 'checksum' into 'main'
```

The final `main` is 549 bytes, the same as in the single-file build. Note the cold `rare` was still inlined in pre-link by the ordinary inliner, under the cold threshold of 45, because its cost was only 5. Run on Clang 18.1.3 and LLD 18 on x86-64 Ubuntu, December 10, 2026; hand-written profile, no timings.

### GCC - AFDO Early Inline and Offlining

*GCC's `-fauto-profile` does the same replay inside its early inliner, then offlines what it didn't repeat.*

The header comment of [auto-profile.cc](https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/auto-profile.cc) lays out the phases:

1. Read the profile at startup into a forest of function instances: top-level functions and the copies inlined into them.
2. An `afdo_offline` step drops instances from other translation units and undoes cross-unit inlining from the training build, so LTO training profiles stay usable.
3. During early optimization, the AFDO inliner inlines a call site when it was inlined in the profiled binary *and* the callee's body was hot, "regardless of the code growth". This is controlled by `-fauto-profile-inlining`, "independent of -fearly-inlining".
4. Instances inlined in training but not inlined now are offlined, merging their samples into the standalone function.
5. Basic-block counts are annotated, with the static estimate (see [[Static Branch Prediction]]) filling gaps.

GCC 16 added Arm SPE as a profiler in `gcc-auto-profile` and says AutoFDO is "now regularly tested on AArch64" ([GCC 16 changes](https://gcc.gnu.org/gcc-16/changes.html)). The Rust compiler exposes LLVM's path as the unstable `-Zprofile-sample-use` ([unstable book](https://doc.rust-lang.org/unstable-book/compiler-flags/profile-sample-use.html)).

### Go - Hot Call Sites From pprof

*Go's PGO is also sample-based, but it uses a call-edge profile from `pprof` and raises the inline budget for hot edges instead of replaying inline stacks.*

Go's CPU profiles give weighted caller-to-callee edges rather than an inline tree. `PGOInlinePrologue` sorts edges by weight and takes the hottest ones until they cover 99% of total edge weight (`inlineCDFHotCallSiteThresholdPercent = 99`); callees on those edges may be inlined at a budget of 2000 (`inlineHotMaxBudget`) instead of the normal 80 (`inlineMaxBudget`), even into big functions ([inl.go](https://github.com/golang/go/blob/master/src/cmd/compile/internal/inline/inl.go)). Both are tunable through `-d=pgoinlinecdfthreshold` and `-d=pgoinlinebudget`. Because the decision is per edge and the profile doesn't depend on the previous build's inlining, Go avoids the replay problem but has no per-context body counts either.

---

## ***Where It Is Now***

---

*As of December 10, 2026: the decision logic is stable, and the work is in keeping profile contexts and import hints correct through ThinLTO and indirect calls.*

- **LLVM, merged in the last month.**
    - The pre-inliner now applies the sample loader's indirect-call promotion limits before planning an inline, so it no longer marks targets the compiler will refuse to promote; before, such a target stayed out of line with its samples stranded under the caller ([PR #243631](https://github.com/llvm/llvm-project/pull/243631), merged Dec 7, 2026; no performance numbers given).
    - When the pre-link inliner inlines and deletes a function, that function's import hints are now merged into the caller (`-sample-profile-propagate-import-hints`, on by default). On one test file critical summary edges went from 91 to 162 for 0.018% more bitcode; the author notes a full-build measurement is still needed ([PR #243577](https://github.com/llvm/llvm-project/pull/243577), merged Dec 8, 2026).
    - Sample-profile inliner options moved to TableGen-declared library options (`IPOOptions.td`, Nov 2026), so their names and defaults are now listed in one file.
- **LLVM, under review.** Wei Wang's patch to honor `always_inline` and `noinline` in the pre-inliner, with `always_inline` callees inlined even past the size budget, opened Oct 21, 2026; review questioned inlining cold `always_inline` library functions outside the budget ([PR #234094](https://github.com/llvm/llvm-project/pull/234094)). Other open patches recover missing inline contexts from top-level profiles and match stale profiles inside eliminated inline frames.
- **GCC.** Kugan Vivekanandarajah's April 2026 RFC proposes a GCC-native AutoFDO profile tool that reads `perf` data or the PMU directly (LBR, BRBE, SPE), because the external Google tools are "not actively maintained" ([gcc list](https://gcc.gnu.org/pipermail/gcc/2026-April/247990.html)).
- **Production.** Meta's 2024 slides put sampled PGO on about 75% of its data-center cycles ([slides](https://llvm.org/devmtg/2024-04/slides/TechnicalTalks/He-Yu-Wang-Oh-RevampingSamplingBasedPGO.pdf)), and the Linux kernel (Clang builds since 6.13) and Android's kernel can be built with AutoFDO profiles, which go through this same loader ([[Profile-Guided Optimization]] has the details).

---

## ***Trade-offs & Open Problems***

---

*Replaying old decisions is safe but conservative; deciding fresh needs context and size data that only CSSPGO collects, and every inline the profile asks for costs code size.*

| Choice | Gains | Costs |
|---|---|---|
| Replay only (AutoFDO) | Counts land exactly where they were measured; simple | Can't discover new profitable inlines; block-level hotness over-inlines; decisions inherit the old build's heuristics |
| Priority inliner | Budgeted, hottest-first, balanced trees | Thresholds tuned on SPEC and Meta servers; a growth cap of 12x is still a lot for some functions |
| Pre-inliner in the profile tool | Global view, real byte sizes, smaller profiles, works across ThinLTO modules | Sizes come from the *previous* build; the compiler must honor every decision or counts are wrong |
| ThinLTO restrictions | Post-link annotation stays accurate | Pre-link optimizes less (no hot inlining, ICP or full unroll); correctness depends on import hints surviving |

Open problems:

- **Feedback loops.** Each build's inlining shapes the next profile. A call that is never inlined never gets per-caller counts under AutoFDO, so a bad decision can persist; CSSPGO breaks the loop for direct calls but still depends on the previous build for sizes.
- **Code size.** Replay ignores growth in GCC ("regardless of the code growth") and was uncapped in LLVM until version 19. The worked example's `main` nearly doubled from one replayed inline. [[Partial Inlining and Function Outlining]] and [[Code Layout]] are the usual counterweights.
- **Stale profiles.** Line offsets drift as code changes; pseudo-probes and stale-profile matching help, but a context lost to refactoring is lost to the inliner too ([[Profile-Guided Optimization]]).
- **Two inliners.** The sample loader and the CGSCC inliner use different thresholds and orders; Meta's 2024 slides list moving more profile-guided inlining out of the CGSCC inliner as future work ([slides](https://llvm.org/devmtg/2024-04/slides/TechnicalTalks/He-Yu-Wang-Oh-RevampingSamplingBasedPGO.pdf)). Whether learned inlining policies ([[ML-Guided Optimization]]) could replace these hand-tuned thresholds is still open.

---

## ***Resources***

---

*The sample loader and pre-inliner sources are the real specification; the papers and commit messages explain why they look the way they do.*

**Papers and talks**

- D. Chen, D. X. Li, T. Moseley, "AutoFDO: Automatic Feedback-Directed Optimization for Warehouse-Scale Applications", CGO 2016, pp. 12 to 23 ([Google Research](https://research.google/pubs/pub45290/)).
- W. He, H. Yu, L. Wang, T. Oh, "Revamping Sampling-Based PGO with Context-Sensitivity and Pseudo-Instrumentation", CGO 2024 ([preprint](https://htyu.github.io/paper/Revamping_Sampling_based_PGO_with_Context_sensitivity_and_Pseudo_instrumentation_preprint.pdf); [EuroLLVM 2024 slides](https://llvm.org/devmtg/2024-04/slides/TechnicalTalks/He-Yu-Wang-Oh-RevampingSamplingBasedPGO.pdf)).

**LLVM**

- [SampleProfile.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/SampleProfile.cpp) (both inliners, ThinLTO import hints), [SampleProfile.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Transforms/IPO/SampleProfile.h) (defaults), [IPOOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/IPOOptions.td) (every flag), [SampleProfileLoaderBaseUtil.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Utils/SampleProfileLoaderBaseUtil.cpp) (hotness test), [CSPreInliner.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/tools/llvm-profgen/CSPreInliner.cpp), [PassBuilderPipelines.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassBuilderPipelines.cpp) (pre-link rules), [SampleProfReader.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/ProfileData/SampleProfReader.cpp).
- [CSSPGO RFC (2020)](https://lists.llvm.org/pipermail/llvm-dev/2020-August/144101.html); [priority inliner commit (2021)](https://lists.llvm.org/pipermail/llvm-branch-commits/2021-February/019721.html); [pre-inliner commit (2021)](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210329/898727.html); [PR #243631](https://github.com/llvm/llvm-project/pull/243631), [PR #243577](https://github.com/llvm/llvm-project/pull/243577), [PR #234094](https://github.com/llvm/llvm-project/pull/234094).

**GCC, Go, Rust**

- [auto-profile.cc](https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/auto-profile.cc) (header comment describes the phases); [GCC 16 changes](https://gcc.gnu.org/gcc-16/changes.html); [standalone AutoFDO tool RFC (2026)](https://gcc.gnu.org/pipermail/gcc/2026-April/247990.html).
- [Go inl.go](https://github.com/golang/go/blob/master/src/cmd/compile/internal/inline/inl.go) (PGO hot call sites and budgets).
- [rustc `-Zprofile-sample-use`](https://doc.rust-lang.org/unstable-book/compiler-flags/profile-sample-use.html).

**Run locally for this note** (December 10, 2026): Clang 18.1.3, LLD 18 and `llvm-profdata` 18 on x86-64 Ubuntu. Hand-written text sample profile (no `perf` on this machine), remarks from `-Rpass=sample-profile-inline -Rpass-analysis=sample-profile-inline -Rpass=inline -Rpass-missed=inline`, sizes from `nm -S`, metadata from `llvm-dis`. No GCC AutoFDO run (no `create_gcov` here) and no timings.

---

## ***Related Notes***

---

*Where the counts come from, what the inliner does without them, and the link-time machinery the ThinLTO split relies on.*

- [[Inlining]] — The cost model the CGSCC inliner applies after the sample loader is done.
- [[Profile-Guided Optimization]] — Collecting AutoFDO and CSSPGO profiles, pseudo-probes, profile inference.
- [[Linking and LTO]] — ThinLTO summaries, imports and why pre-link can't inline across modules.
- [[Static Branch Prediction]] — The estimates that fill gaps where samples are missing.
- [[Precise Hardware Sampling]] — LBR, BRBE and SPE, the hardware behind the samples.
- [[eBPF Whole-System Profilers]] — Fleet-wide sampling that can feed these profiles.
- [[Stack Unwinding and Exception Tables]] — The unwinding that CSSPGO's context comes from.
- [[Partial Inlining and Function Outlining]] — Inlining only the hot part when the whole callee is too big.
- [[Function Specialization]] — Cloning per call site instead of inlining.
- [[Virtual and Interface Dispatch]] — Indirect call promotion before inlining.
- [[Call Graph Construction]] — The profiled call graph the loader walks top-down.
- [[Code Layout]] — The other big consumer of sampled profiles, and the i-cache cost of inlining.
- [[ML-Guided Optimization]] — Learned inlining policies and learned profile inference.
- [[JIT Inlining Heuristics]] — How JITs inline from profiles they collect themselves.
- [[Tiering Policies and Warm-up]] — JIT-side profiling, the online counterpart to sampled PGO.
