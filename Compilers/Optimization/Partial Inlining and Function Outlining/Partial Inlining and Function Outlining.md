---
tags:
  - compilers
  - optimization
  - interprocedural
  - inlining
  - outlining
  - hot-cold-splitting
  - code-size
  - llvm
  - gcc
  - rust
status: complete
sources:
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/PartialInlining.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/HotColdSplitting.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Utils/CodeExtractor.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/IPOOptions.td
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassesOptions.td
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassBuilderPipelines.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassRegistry.def
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/AnalysisOptions.td
  - https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Analysis/TargetTransformInfoImpl.h
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/MachineOutliner.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/docs/ReleaseNotes.md
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20090608/078674.html
  - https://lists.llvm.org/pipermail/llvm-dev/2017-November/118783.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20170925/489606.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20180903/585404.html
  - https://lists.llvm.org/pipermail/llvm-dev/2019-January/129684.html
  - https://lists.llvm.org/pipermail/llvm-dev/2017-July/115666.html
  - https://lists.llvm.org/pipermail/llvm-dev/2020-August/144012.html
  - https://discourse.llvm.org/t/ir-outliner-status-interest/89672
  - https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/ipa-split.cc
  - https://gcc.gnu.org/pipermail/gcc-patches/2010-June/287546.html
  - https://gcc.gnu.org/pipermail/gcc/2023-October/242613.html
  - https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html
  - https://developers.redhat.com/blog/2014/10/29/rhel7-gcc-optimizations-partial-inlining
  - https://era.library.ualberta.ca/files/dn39x275d/TR04-25.pdf
  - https://doc.rust-lang.org/std/attribute.cold.html
  - https://doc.rust-lang.org/std/hint/fn.cold_path.html
  - https://doc.rust-lang.org/src/core/panicking.rs.html
  - https://researchr.org/publication/SuganumaYN03
created: 2026-12-10
updated: 2026-12-11
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Moves, One Primitive|Three Moves, One Primitive]]
    - [[#What Can Be Cut Out|What Can Be Cut Out]]
    - [[#Where Coldness Comes From|Where Coldness Comes From]]
    - [[#The Bargain in One Line|The Bargain in One Line]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#GCC - ipa-split and the part Clone|GCC - ipa-split and the part Clone]]
    - [[#Worked Example - GCC Splits a Hash Lookup|Worked Example - GCC Splits a Hash Lookup]]
    - [[#LLVM - The CodeExtractor|LLVM - The CodeExtractor]]
    - [[#LLVM - The Partial Inliner|LLVM - The Partial Inliner]]
    - [[#Worked Example - A Logging Guard in Clang and GCC|Worked Example - A Logging Guard in Clang and GCC]]
    - [[#Why the Same Lookup Did Not Split in Clang|Why the Same Lookup Did Not Split in Clang]]
    - [[#LLVM - HotColdSplitting|LLVM - HotColdSplitting]]
    - [[#Worked Example - Outlining an Error Path|Worked Example - Outlining an Error Path]]
    - [[#Outlining for Size - The IR Outliner and the Machine Outliner|Outlining for Size - The IR Outliner and the Machine Outliner]]
    - [[#Outlining by Hand - cold, cold_path and Panics|Outlining by Hand - cold, cold_path and Panics]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*[[Inlining]] is all or nothing per call site, which is a bad deal for a function that is a cheap test on top of a big, rarely run body. Partial inlining cuts the rare body out into its own function and inlines only the cheap part; hot/cold splitting does the same cut purely to keep cold code out of the way. GCC does the first at `-O2` by default; LLVM has both passes but runs neither unless asked.*

- **The move.** Take `if (cheap_test) return fast; ...big slow body...`. Outline the slow body into `f.part` (GCC) or `f.N.extracted` (LLVM), leaving `f` as a few instructions that test and then tail-call the part. Now `f` is small enough to inline everywhere, so callers get the fast path with no call at all, and only the rare case pays for a call. GCC's design comment states the payoff: inlining the header but not the part "leads to performance improvement similar as inlining" the whole thing, at a fraction of the growth ([ipa-split.cc](https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/ipa-split.cc)).
- **One primitive, three goals.** Every variant is *function outlining* (also called region extraction): move a region of a function into a new function and replace it with a call. Done to **enable inlining**, it is partial inlining. Done to **improve locality** by moving cold code away from hot code, it is hot/cold splitting. Done to **save bytes** by replacing repeated sequences with calls to one copy, it is size outlining (LLVM's machine outliner).
- **GCC** runs `ipa-split` (`-fpartial-inlining`, on at `-O2`, `-O3` and `-Os`). It looks for *articulation points* in the control-flow graph, prices each split by size and frequency, and refuses a split whose part would run more than 70% as often as the function's entry (`partial-inlining-entry-probability`).
- **LLVM** has `PartialInliner` (pattern-matches an early-return guard; with a profile, can outline several cold regions) and `HotColdSplitting` (grows a region around a cold "sink" block and outlines it with the `cold` and `minsize` attributes). Both sit in the default pipeline behind flags that are off: `-mllvm -enable-partial-inlining` and `-mllvm -hot-cold-split` ([PassesOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassesOptions.td)). Production LLVM splitting happens later, in machine code, with the Machine Function Splitter and Propeller (see [[Code Layout]]).
- **Measured here** (GCC 13.3, Clang 18.1, x86-64). A three-probe hash lookup: GCC made a 37-byte `lookup` header, a 135-byte `lookup.part.0`, and a 165-byte caller with three inlined probes; Clang instead inlined the whole lookup three times, for a 651-byte caller. A logging guard: Clang's partial inliner fired (`trace partially inlined into work`) and dropped the cost of the call site from 410 to 10.
- **As of December 2026:** LLVM `main` (the LLVM 24 cycle) has removed the size-oriented IR Outliner "due to lack of a maintainer and the presence of correctness issues" ([release notes](https://github.com/llvm/llvm-project/blob/main/llvm/docs/ReleaseNotes.md)). Rust 1.95 stabilized `core::hint::cold_path`, a way for programmers to mark cold code for these passes.

---

## ***The Problem***

---

*Many functions are a fast common case wrapped around a slow rare one. Whole-function inlining can't tell the two apart, so it either copies the slow part into every caller or gives up and leaves the fast part behind a call.*

Look at the functions that real programs call most often: a hash table lookup that almost always hits its first slot, a logging call whose level check almost always says "don't log", a vector push that almost always has room, a bounds-checked access that almost never fails. Each has the same shape:

```c
int lookup(int key) {
    struct entry *e = &table[key & 4095];
    if (e->key == key)        /* 99% of calls stop here */
        return e->val;
    /* probe the whole table, log, maybe rehash: dozens of instructions */
}
```

The inliner (see [[Inlining]]) sees one function with one size. If the slow body is big, the function is "too costly to inline" and every call pays a call and return to execute three instructions. If the inliner is generous, the slow body gets copied into every caller, bloating the instruction cache with code that never runs. Neither is what a human would write. A human would write the fast test inline and call a helper for the rest, and that is exactly the transformation this note is about.

The same cut solves a second problem with no inlining in sight. Even a function nobody inlines mixes hot and cold blocks in one stretch of memory. Cold error handling sitting between hot loop blocks wastes instruction cache lines, iTLB entries and fetch bandwidth (see [[Code Layout]]). Moving cold regions into separate functions, ideally in a separate section, packs the hot code tightly.

---

## ***Foundations***

---

*Outlining is the inverse of inlining: a region becomes a function and its place in the original is taken by a call. What makes it hard is deciding which regions are legal to cut, which are cold, and whether the call costs less than what it saves.*

### Three Moves, One Primitive

*The same extraction step serves three different goals, and the goal decides the cost model.*

| Name | What is outlined | Why | Where it ships |
|---|---|---|---|
| **Partial inlining** | The rarely run *tail* of a function, so the remaining header is small | Make the header cheap enough to inline at every call site | GCC `ipa-split` (default at `-O2`); LLVM `PartialInliner` (off by default) |
| **Hot/cold splitting** | Cold regions anywhere in a function | Locality: keep hot code dense in cache and pages | LLVM `HotColdSplitting` (off by default); in machine code, LLVM's Machine Function Splitter and GCC's `-freorder-blocks-and-partition` (see [[Code Layout]]) |
| **Size outlining** | Instruction sequences repeated across many functions | Fewer bytes: one copy, many calls | LLVM `MachineOutliner`; the IR Outliner until its removal in 2026 (see [[Binary Size Reduction]]) |

The first two pick a region by *frequency* and want it to be cold. The third picks a region by *repetition* and doesn't care about frequency, which is why size outlining without a profile slows programs down: it happily outlines from hot paths.

### What Can Be Cut Out

*A region can become a function only if control enters it in one place and values crossing its edges can be passed as arguments and results.*

The new function needs one entry, so the region must be **single-entry**: every block except the first has all its predecessors inside the region. Values defined before the region and used inside become **inputs** (parameters). Values defined inside and used after become **outputs**, returned through pointer arguments to stack slots in the caller. If the region has several exits, the outlined function returns a small integer saying which exit was taken and the caller switches on it.

LLVM's `CodeExtractor`, the utility every LLVM outlining pass shares, spells out what blocks it refuses ([CodeExtractor.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Utils/CodeExtractor.cpp)):

- **Address-taken blocks** (`blockaddress`): "taking the address of a basic block moved to another function is illegal".
- **Exception handling split across the boundary**: an `invoke`'s unwind destination, and every handler of a `catchswitch`, must be inside the region too, and the first block can't be a landing pad.
- **`musttail` calls**, because the outlined function has a different signature from its caller and "We can't usually honor" their calling-convention rules.
- **`llvm.experimental.deoptimize`**, which must return the enclosing function's return type (see [[Deoptimization and Speculation]]).
- **`va_start` and `alloca`**, unless the client asks for them explicitly.
- **`eh.typeid.for`**, which "we miscompile" in outlined copies.

GCC's `ipa-split` adds its own rules: it won't split `main`, `noreturn`, `malloc`-like or `returns_twice` functions, or functions already known to be unlikely executed ([ipa-split.cc](https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/ipa-split.cc)). The 2010 patch lists more rejections: the part may not use non-SSA locals or parameters, its entry block may not have PHIs, and it may not contain EH constructs that can't be replayed ([Hubicka, 2010](https://gcc.gnu.org/pipermail/gcc-patches/2010-June/287546.html)).

### Where Coldness Comes From

*A splitter is only as good as its idea of which code is cold. Profiles are best; without them, compilers fall back on a few strong static signals.*

| Signal | Example | Used by |
|---|---|---|
| **Profile counts** | A block below the profile summary's cold threshold (see [[Profile-Guided Optimization]]) | LLVM HotColdSplitting and multi-region partial inlining; GCC |
| **Branch weights from the programmer** | `__builtin_expect`, C++ `[[unlikely]]`, Rust `cold_path()` | [[Static Branch Prediction\|Static branch probability]], then both compilers |
| **Calls to `cold` functions** | `__attribute__((cold))`, Rust `#[cold]` | LLVM marks the calling block cold, except sanitizer traps |
| **Unreachable ends** | A block that ends in `unreachable`, for example after `abort()` | LLVM, unless the call before it is a `noreturn` call such as `longjmp` that may be warm |
| **Exception handling** | Landing pads, `resume` | LLVM treats EH pads as unlikely executed |

The LLVM rules in the last three rows come from `unlikelyExecuted` in [HotColdSplitting.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/HotColdSplitting.cpp). Without a profile, LLVM also counts a successor as cold when its branch weight is at most the complement of the target's "predictable branch" threshold, which is 99% by default, so at most 1% ([TargetTransformInfoImpl.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Analysis/TargetTransformInfoImpl.h)).

### The Bargain in One Line

*Outlining trades a call on the cold path for a smaller hot path. It wins when the cold path really is cold.*

Let $S_R$ be the size of the region, $c$ the cost of the call sequence (argument setup, the call, output reloads), and $p$ the fraction of executions of the function that enter the region. Roughly:

$$\Delta\text{size}_{\text{hot}} = -S_R + c \qquad\qquad \Delta\text{time} \approx p \cdot c_{\text{call}} - (\text{gains from better inlining and locality})$$

**In plain English:** the hot part shrinks by the region minus the new call, and the program slows by the call overhead times how often the region actually runs. Partial inlining adds a second term to the gains: removing a full call on the $1 - p$ fast executions. That is why both compilers insist that $p$ be small (GCC refuses $p > 0.7$; LLVM's hot/cold pass wants blocks below its cold threshold) and that $S_R$ be bigger than $c$.

---

## ***How We Got Here***

---

*Splitting procedures into hot and cold parts goes back to 1990s link-time layout work; partial inlining entered production compilers in 2009 to 2010 and has changed little since. The 2020s moved splitting down into machine code.*

```mermaid
timeline
    title Partial inlining and outlining
    1990 : Pettis and Hansen procedure splitting for code layout
    1997 : Muth and Debray partial inlining in the ALTO link-time optimizer
    2003 : Suganuma et al. region-based compilation and partial inlining in a Java JIT
    2004 : Zhao and Amaral function outlining in the Open Research Compiler
    2009 : LLVM PartialInliner first commit (Owen Anderson)
    2010 : GCC ipa-split and -fpartial-inlining at -O2 (Jan Hubicka)
    2016 : LLVM MachineOutliner for code size (Jessica Paquette)
    2017 : LLVM multi-region partial inlining with PGO (Graham Yiu); proposal to enable by default
    2018 : LLVM HotColdSplitting pass (Aditya Kumar, Sebastian Pop)
    2020 : Machine Function Splitter RFC; IR Outliner lands in LLVM
    2026 : IR Outliner removed from LLVM main; Rust stabilizes cold_path
```

- **Layout first.** Pettis and Hansen's 1990 code positioning already split procedures into used and unused parts (the details are in [[Code Layout]]).
- **Research outlining.** Zhao and Amaral's survey of the field summarizes three early lines of work. Muth and Debray (1997) moved cold code out at link time, but their cold units "cannot return to the unit containing the hot code", so hot code had to be cloned. Way and Pollock partially cloned regions by hand on high-level IR. Suganuma et al. (PLDI 2003) did partial inlining in a Java JIT, relying on on-stack replacement to leave the inlined fast path (see [[On-Stack Replacement]]). Zhao and Amaral then outlined early in the Open Research Compiler's backend for Itanium, cutting large hot SPEC2000 functions by 11.6% to 49.8% on average with at most 0.15% more calls at run time ([Function Outlining, TR04-25](https://era.library.ualberta.ca/files/dn39x275d/TR04-25.pdf)).
- **LLVM 2009.** Owen Anderson committed "an early implementation of a partial inlining pass" for functions whose bodies are entirely guarded by an if statement ([r73338, June 14, 2009](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20090608/078674.html)).
- **GCC 2010.** Jan Hubicka added `ipa-split.c` with `-fpartial-inlining` enabled at `-O2` ([June 25, 2010](https://gcc.gnu.org/pipermail/gcc-patches/2010-June/287546.html)). It has been on by default in GCC ever since.
- **LLVM 2017.** Graham Yiu (IBM) added multi-region outlining driven by profiles ([D38190](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20170925/489606.html)) and proposed turning the partial inliner on by default. On POWER8 it gained 0.06% (SPEC2006) and 0.10% (SPEC2017) geomean while code size grew 3.90% and 1.05% ([llvm-dev, Nov 2, 2017](https://lists.llvm.org/pipermail/llvm-dev/2017-November/118783.html)). It stayed off.
- **LLVM 2018.** Aditya Kumar and Sebastian Pop committed `HotColdSplitting` ([r341669, Sep 7, 2018](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20180903/585404.html)). Vedant Kumar at Apple reported in January 2019 that with splitting on, "the set of the most-frequently-accessed 95% (99%) of code pages was 10% (resp. 3.6%) smaller", internal benchmark geomeans rose 1.58%, 0.56% and 0.27%, and the LLVM test suite was "in the noise" ([llvm-dev, Jan 25, 2019](https://lists.llvm.org/pipermail/llvm-dev/2019-January/129684.html)).
- **2020: move it into codegen.** Snehasish Kumar's Machine Function Splitter RFC argued that outlining cold IR regions into functions adds spills and setup code, while splitting machine blocks into another section adds none ([RFC, Aug 2020](https://lists.llvm.org/pipermail/llvm-dev/2020-August/144012.html)). That approach, plus Propeller and BOLT, is how large deployments split today.

---

## ***How It Works***

---

*GCC splits a function once, in place, by searching its CFG for the best cut. LLVM has a shared extraction utility and two passes that use it, one shaped around early returns and one around cold blocks.*

### GCC - ipa-split and the part Clone

*GCC's pass runs early, on every function, and rewrites the function itself into a header that tail-calls a clone named `f.part.N`.*

The design comment in [ipa-split.cc](https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/ipa-split.cc) describes three steps:

1. Collect size and time for each basic block, with time weighted by the block's estimated frequency.
2. Walk the CFG depth first to find **articulation points**: blocks such that "there is no backward edge bypassing it". Cutting the CFG at such a block separates everything after it from everything before it, so the part has a single entry.
3. If an acceptable split point is found, create a clone containing only the blocks after the cut and make the original call it.

Each candidate is checked against a few rules, and the dump says which one failed:

- **"incoming frequency is too large"**: the part would run in more than `partial-inlining-entry-probability` percent (default 70) of calls, so "the function would end up calling the part anyway" ([Hubicka, 2010](https://gcc.gnu.org/pipermail/gcc-patches/2010-June/287546.html)).
- **"header size is too large for inline candidate"**: the header plus the new call must still fit the inline limits, `max-inline-insns-single` for functions declared `inline` and `max-inline-insns-auto` otherwise (70 and 15 in GCC 13 at `-O2`, from `gcc -Q --help=params`).
- **Too small to pay**: the part must be bigger than the call overhead, which counts the call plus the moves for arguments and the return value.

Among accepted cuts, GCC keeps the one with the lowest frequency that leaves the smallest header. The clone is created with suffix `part`, so it appears in symbols as `lookup.part.0`. GCC then lets its ordinary inliner decide whether to inline the now-small header into callers; ipa-split never inlines anything itself.

The heuristic sometimes cuts in the wrong place. In October 2023 a user reported GCC moving the *short* path of a function into the part and leaving the expensive work in the header, adding a call on the fast path ([gcc list](https://gcc.gnu.org/pipermail/gcc/2023-October/242613.html)). Static frequency estimates are only as good as the branch hints.

### Worked Example - GCC Splits a Hash Lookup

*A lookup whose first probe usually hits. GCC 13.3 at `-O2` on x86-64, read from the compiler's own dump and output.*

```c
int lookup(int key) {
    struct entry *e = &table[key & 4095];
    if (__builtin_expect(e->key == key, 1))
        return e->val;
    slow_lookups++;
    for (int i = 0; i < 4096; i++) {
        if (table[i].key == key) {
            fprintf(stderr, "probe hit at %d for %d\n", i, key);
            return table[i].val;
        }
    }
    fprintf(stderr, "miss for %d\n", key);
    return -1;
}

int sum3(int a, int b, int c) { return lookup(a) + lookup(b) + lookup(c); }
```

`gcc -O2 -fdump-tree-fnsplit-details` shows the search. Excerpts:

```text
Split point at BB 3
  header time: 18.131963 header size: 29
  split time: 0.900000 split size: 1
  Refused: incoming frequency is too large.
Split point at BB 6
  header time: 17.595734 header size: 22
  Refused: header size is too large for inline candidate
Split point at BB 4
  header time: 7.900000 header size: 7
  split time: 11.131963 split size: 23
  bbs: 4, 5, 6, 7, 8, 9
  SSA names to pass: 14
  Accepted!
  New best split point!
...
Splitting function at:
Split point at BB 4
```

BB 4 is the start of the slow path. Only one value (`key`, SSA name 14) crosses the cut. The result:

```asm
lookup:                          # 37 bytes
    movl    %edi, %edx
    leaq    table(%rip), %rax
    andl    $4095, %edx
    cmpl    %edi, (%rax,%rdx,8)
    jne     .L14
    movl    4(%rax,%rdx,8), %eax
    ret
.L14:
    jmp     lookup.part.0         # tail call into the slow path
```

And in `sum3` all three probes are inline, each falling into `call lookup.part.0` only on a miss. Sizes from `nm -S`:

| Compiler | `lookup` | Outlined part | `sum3` | Calls on the all-hit path |
|---|---|---|---|---|
| GCC 13 `-O2` | 37 B | `lookup.part.0`: 135 B | 165 B | 0 |
| GCC 13 `-O2 -fno-partial-inlining` | not inlined | none | 3 calls to `lookup` | 3 |
| Clang 18 `-O2` | 171 B | none | 651 B (whole body inlined three times) | 0 |

Clang reached zero calls the expensive way: its inliner judged the whole function cheap enough and copied the slow loop and both `fprintf` calls three times. GCC got the same fast path in a quarter of the bytes. This is a size comparison only; a loop this small fits in L1 either way.

### LLVM - The CodeExtractor

*Every LLVM outlining pass hands a set of blocks to `CodeExtractor`, which builds the new function, the call, and the plumbing for values that cross the boundary.*

Its header describes the job as tearing "out a code region, such as an individual loop or a parallel section, into a new function, replacing it with a call to the new function" ([CodeExtractor.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Utils/CodeExtractor.cpp)). OpenMP parallel bodies are cut out the same way (see [[OpenMP Compilation]]). Clients include the partial inliner, hot/cold splitting and the block extractor pass (`extract-blocks` in [PassRegistry.def](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassRegistry.def)). The file also names parallel sections as a use, and has an option to pack all arguments into one struct "when converting extracted functions to pthread-based code".

The extractor:

- Computes **inputs** (values "defined in the function being code extracted, but not in the region") and **outputs**. Outputs become pointer parameters to allocas in the caller.
- Splits PHI nodes in exit blocks that have more than one incoming value from the region into two levels, so part of the merge happens inside the new function.
- Can sink allocas into the new function when their lifetime markers show they are used only inside the region, so a local the cold code needs moves out of the hot frame.
- Inserts a block named `codeRepl` in the original function that calls the new one and branches to the right exit.

The legality rules are the ones listed under [[#What Can Be Cut Out|What Can Be Cut Out]].

### LLVM - The Partial Inliner

*LLVM's partial inliner clones a function, outlines the body of the clone, inlines the small clone into callers that pass a second cost check, and throws the clone away.*

The pass ([PartialInlining.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/PartialInlining.cpp)) "performs partial inlining, typically by inlining an if statement that surrounds the body of the function". It skips functions that are address-taken, `alwaysinline`, `noinline`, have no callers, or whose entry is cold by profile. Then it tries two ways to find the region:

**Multi-region mode** (only with a profile, `mr-partial-inlining`, on by default). Walk the CFG depth first from the entry. For every edge taken with probability at most 10% (`cold-branch-ratio`) out of a block that ran at least 100 times (`min-block-execution`), take the subtree that edge dominates. Keep it if it has a single predecessor and a single exit, and if its inline cost is at least 10% of the whole function's (`min-region-size-ratio`). Each such region is outlined separately, which is how a function with several cold error paths sprinkled through a hot body can be partially inlined.

**Single-region mode** (the fallback, and the only one without a profile). Pattern-match a *guard*: the entry block must end in a conditional branch where one successor is a block ending in `ret`. If neither is, but one successor branches to the other (a triangle), absorb it and look again, up to 5 blocks in total (`max-num-inline-blocks`). Everything except these guard blocks and the return block is outlined as one region.

Then the costs. In `tryPartialInline` and `shouldPartialInline`:

1. **Is the region bigger than the call?** If the call sequence to the outlined function costs more than the region it replaces, stop ("OutlineRegionTooSmall").
2. **Is the new, small function inlinable here?** Ask the regular inline cost model (see [[Inlining]]) about each call site, now against the much smaller clone. `always` means the whole function should just be inlined; `never` or over the threshold means no.
3. **Does the saved call outweigh the outlined call?** The savings are the cost of the removed call site. The runtime cost is the cost of calling the outlined function, weighted by how often that call runs relative to the entry. Without a profile that frequency is distrusted: if the static estimate is 45% or more, it is raised to at least 75% (`outline-region-freq-percent`), because guessed probabilities "usually not biased enough".

The pass works on a **clone** so that callers it rejects, and anyone taking the function's address, keep the original. At the end the clone is deleted and any remaining uses point back at the original. A consequence, shown below: if the original has external linkage, its full body stays in the binary next to the new outlined copy.

The pass runs at the start of the module optimization pipeline, after the main CGSCC inliner, and in the full-LTO post-link pipeline, but only when `enable-partial-inlining` is set, which defaults to false ([PassBuilderPipelines.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassBuilderPipelines.cpp), [PassesOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassesOptions.td)). A comment there admits that in ThinLTO's pre-link phase, "It isn't clear whether this is really the right place to run this".

### Worked Example - A Logging Guard in Clang and GCC

*The textbook case: a trace function that returns at once unless logging is on. Clang 18.1 and GCC 13.3 at `-O2`, x86-64.*

```c
int log_level;            /* usually 0 = quiet */

void trace(int level, const char *what, int a, int b) {
    if (level > log_level)
        return;
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    fprintf(stderr, "[%ld.%09ld] %s a=%d b=%d\n", (long)ts.tv_sec, ts.tv_nsec, what, a, b);
    /* three more conditional fprintf calls and a flush */
}

int work(int a, int b) {
    trace(3, "enter work", a, b);
    int r = a * 3 + b;
    trace(3, "leave work", r, b);
    return r;
}
```

Without partial inlining, Clang refuses: `'trace' not inlined into 'work' because too costly to inline (cost=410, threshold=225)`. With `-mllvm -enable-partial-inlining -Rpass=partial-inlining -Rpass-analysis=partial-inlining`:

```text
remark: trace can be partially inlined into work with cost=10 (threshold=225)
remark: trace partially inlined into work
remark: trace can be partially inlined into work with cost=10 (threshold=45)
remark: trace partially inlined into work
remark: Partially inlined into at least one caller
```

The cost fell from 410 to 10. The second call site was judged against 45, which is LLVM's `inline-cold-callsite-threshold` ([AnalysisOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/AnalysisOptions.td)); presumably the static estimator now saw that call as cold, but the remark doesn't say why. The result in `work`:

```asm
work:
    ...
    cmpl   $0x3, log_level(%rip)
    jl     .skip1                       # level 3 > log_level: no call at all
    lea    "enter work"(%rip), %rdi
    mov    %r14d, %esi
    mov    %ebx, %edx
    call   trace.7.extracted            # level is gone: it was a constant
.skip1:
    lea    (%r14,%r14,2), %ebp          # r = a*3 + b
    ...
```

The constant `level` was folded into the guard, and the outlined function takes only three arguments. GCC produces the same structure with its own names (`cmpl $0x2, log_level; jg` then `call trace.part.0`).

Where the two differ is what happens to `trace` itself:

| Build | `trace` | Outlined body | `work` | Total |
|---|---|---|---|---|
| Clang 18 `-O2` | 264 B | none | 65 B | 329 B |
| Clang 18 `-O2` + partial inliner | 264 B (unchanged) | `trace.7.extracted`: 252 B | 73 B | 589 B |
| Clang 18, `trace` made `static` | deleted | 252 B | 73 B | 325 B |
| GCC 13 `-O2` | 31 B (header only) | `trace.part.0`: 303 B | 92 B | 426 B |

Because `trace` is exported, LLVM must keep the original for other translation units, so the slow body now exists twice. GCC rewrites `trace` itself into a 31-byte header, so other callers share the one part. Once `trace` is `static`, LLVM deletes the original and the total is about what it was.

### Why the Same Lookup Did Not Split in Clang

*LLVM's single-region mode matches a shape, not an idea. Small differences in how the source lowers to IR decide whether it fires.*

Running the hash lookup from the GCC example through Clang with `-enable-partial-inlining` (after making the slow path big enough that full inlining is refused, cost 345 against 225) produced no partial-inlining remark at all. The IR shows why:

```llvm
define i32 @lookup(i32 %0) {
  ...
  %6 = icmp eq i32 %5, %0
  br i1 %6, label %7, label %10, !prof !10    ; entry: hit or miss
7:                                            ; the hit
  %9 = load i32, ptr %8
  br label %61                                ; not a ret
...
61:
  %62 = phi i32 [ %9, %7 ], ...               ; every return merged here
  ret i32 %62
}
```

The early `return e->val` became a block that loads the value and *branches* to a merged return block. The partial inliner needs an entry successor that ends in `ret` (or a triangle leading to one), and finds neither. Loading `val` before the test, so the hit edge carries no work, didn't help either: LLVM sank the load back into the hit block. The `void` logging function matched because its early return has nothing to compute. GCC's articulation-point search has no such shape requirement, which is part of why it fires far more often.

### LLVM - HotColdSplitting

*Find a cold block, grow the largest region it dominates or post-dominates, and outline it if the code removed outweighs a penalty for the call.*

From the pass's design comment: "When the splitting pass finds a cold block (referred to as 'the sink'), it grows a maximal cold region around that block. The maximal region contains all blocks (post-)dominated by the sink" ([HotColdSplitting.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/HotColdSplitting.cpp)). Blocks are visited in reverse postorder, which "performs better (outlines more)" because the first region to claim a block keeps it. Regions can't overlap.

It won't split functions that are `alwaysinline`, `noinline`, `noreturn` (which "may be a trampoline"), built with ASan, HWASan, TSan or MSan, or that use a scoped (Windows-style) EH personality. A function that is cold as a whole (`cold` attribute, `coldcc`, or a cold profile entry) is not split; it is already out of the way.

**The profitability test.** The *benefit* is the summed code-size cost of the region's non-terminator instructions. The *penalty*, in units of the target's basic instruction cost, is:

$$\text{penalty} = 2 + 2\,(n_{in} + n_{out}) + 3\,n_{out} + \max(s - 1,\,0) - [\text{region never returns}]\cdot|R|$$

where $n_{in}$ is inputs, $n_{out}$ is outputs plus exit PHIs that must be split, and $s$ is the number of distinct blocks outside the region it can exit to. Outline only if benefit > penalty, and never if $n_{in} + n_{out} > 4$ (`hotcoldsplit-max-params`).

**In plain English:** start with a fixed charge of 2 for the split (`hotcoldsplit-threshold`). Charge 2 for every value that has to be passed in or out, and 3 more for every output, because it costs a stack slot, a store and a reload. Charge 1 for every extra exit, because the caller needs a switch. If the region can never return (it ends in `abort()` or `unreachable`), refund one unit per block, since no code after the call has to survive. Then outline only if the instructions removed cost more than all that.

**What the outlined function gets.** The call is marked `noinline`, the new function is named `f.cold.N`, gets the `cold` and `minsize` attributes, and uses the `coldcc` calling convention where the target says that pays (see [[Calling Conventions and ABIs]]). With `-enable-cold-section` it goes into a section named `__llvm_cold`; otherwise it lands in `.text.unlikely.` like any cold function on ELF.

**Where it runs.** Late, at the end of the module optimization pipeline (but not in LTO pre-link) and in the full-LTO post-link pipeline. The comment explains the trade: "Splitting is done late to avoid hiding context from other optimizations and inadvertently regressing performance. The tradeoff is that this has a higher code size cost than splitting early." The switch, `hot-cold-split`, defaults to false.

### Worked Example - Outlining an Error Path

*A summing loop with an abort path. Clang 18.1 `-O2 -mllvm -hot-cold-split`, x86-64.*

```c
__attribute__((cold, noinline)) void report(const char *msg, long v);

long checked_sum(const int *xs, long n) {
    long total = 0;
    for (long i = 0; i < n; i++) {
        if (xs[i] < 0) {                       /* error path */
            report("negative input", xs[i]);
            fprintf(stderr, "at index %ld of %ld\n", i, n);
            abort();
        }
        total += xs[i];
    }
    return total;
}
```

The error block is cold three times over (it calls a `cold` function, ends in `abort` then `unreachable`, and never returns). The IR after splitting:

```llvm
define i64 @checked_sum(ptr %0, i64 %1) {
  ...
12:
  call void @checked_sum.cold.1(i32 %10, i64 %7, i64 %1) #5   ; #5 = noinline
  ret i64 0
  ...
}

; Function Attrs: cold minsize noreturn nounwind uwtable
define internal void @checked_sum.cold.1(i32 %0, i64 %1, i64 %2) {
  %5 = sext i32 %0 to i64
  tail call void @report(ptr @.str, i64 %5)
  %6 = load ptr, ptr @stderr
  %7 = tail call i32 (ptr, ptr, ...) @fprintf(ptr %6, ptr @.str.1, i64 %1, i64 %2)
  tail call void @abort()
  unreachable
}
```

Three inputs (the bad value, `i`, `n`) and no outputs, so it is under the four-parameter limit. The loop shrank from 103 to 50 bytes, and the 60-byte cold function went to `.text.unlikely.` (or `__llvm_cold` with `-mllvm -enable-cold-section`). The hot loop is now one load, one test, one add and the loop branch:

```asm
checked_sum:
    test   %rsi, %rsi
    jle    .zero
    ...
.loop:
    mov    (%rdi,%rsi,4), %ecx
    test   %ecx, %ecx
    js     .cold                  # rare: jump out of the loop
    add    %rcx, %rax
    inc    %rsi
    cmp    %rsi, %rdx
    jne    .loop
    ret
.cold:
    push   %rax
    mov    %ecx, %edi
    call   checked_sum.cold.1
    xor    %eax, %eax             # dead: the callee never returns
    pop    %rcx
    ret
```

The tail after the call is wasted bytes: the outlined function is `noreturn`, but the `ret i64 0` the extractor left behind survives because the pass runs after the cleanups. It is small, and it is the kind of leftover the Machine Function Splitter avoids by not creating a call at all.

### Outlining for Size - The IR Outliner and the Machine Outliner

*Size outlining looks for the same instructions repeated across functions and replaces each copy with a call. LLVM kept the machine-code version and has dropped the IR version.*

The **MachineOutliner** "Replaces repeated sequences of instructions with function calls" by putting "every instruction from every basic block in a suffix tree" and asking it for repeats; each target says how much an outlined frame and a call cost ([MachineOutliner.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/MachineOutliner.cpp), from Jessica Paquette's 2016 LLVM Dev Meeting talk). It works after register allocation, so it sees exact bytes. Its defaults per target, and its newer profile-guided mode, belong to [[Binary Size Reduction]].

The **IR Outliner** tried the same at the IR level, finding similar regions across functions with an `IRSimilarity` analysis. An earlier 2017 proposal for an IR-level outliner reported 10.5% geomean size reduction over `-Oz` on the x86-64 test suite, but also SPEC slowdowns of 1.25% to 3.5%, which the author put down to outlining from hot paths without a profile ([llvm-dev, July 2017](https://lists.llvm.org/pipermail/llvm-dev/2017-July/115666.html)). The pass that was eventually merged in 2020 was never enabled by default. In February 2026 a thread asked who maintained it; one participant judged it "so restricted in what it can actually outline that it's a little pointless to enable", and by July the removal PR said it "has major bugs and no active maintainer" ([discourse](https://discourse.llvm.org/t/ir-outliner-status-interest/89672)). It is gone from `main`.

### Outlining by Hand - cold, cold_path and Panics

*Programmers and language runtimes do this transformation themselves all the time, by putting the slow path in a separate function and marking it cold.*

The manual form of partial inlining is a small inline function that tests and returns, plus a `noinline` cold helper for the rest. Rust's standard library does this for every panic. `core::panicking::panic` carries `#[cfg_attr(not(panic = "immediate-abort"), inline(never), cold)]` with the comment "Never inline unless panic=immediate-abort to avoid code bloat at the call sites as much as possible", and `panic_bounds_check` adds `optimize(size)` ([panicking.rs](https://doc.rust-lang.org/src/core/panicking.rs.html)). So, unless the program is built with `panic=immediate-abort`, every `v[i]` compiles to a compare and a branch to a shared cold function rather than an inlined panic.

The hints available:

| Language | Mark a function cold | Mark a branch cold |
|---|---|---|
| C, C++ (GCC, Clang) | `__attribute__((cold))` | `__builtin_expect`, C++20 `[[unlikely]]` |
| Rust | `#[cold]`, often with `#[inline(never)]` ([docs](https://doc.rust-lang.org/std/attribute.cold.html)) | `core::hint::cold_path()`, stable since 1.95 ([docs](https://doc.rust-lang.org/std/hint/fn.cold_path.html)) |

Rust's documentation for `cold_path` warns that "Using `cold_path` can actually *decrease* performance if the branch is called more than expected." The same holds for every hint in this table: they feed the coldness signals the passes above trust.

JIT compilers have a stronger version. Instead of outlining a cold path, a speculating JIT may not compile it at all and leave a trap that deoptimizes back to the interpreter if it is ever reached (see [[Deoptimization and Speculation]]); Suganuma's 2003 partial inlining used on-stack replacement the same way.

---

## ***Where It Is Now***

---

*As of December 10, 2026: GCC partially inlines by default, LLVM does not, and LLVM's production splitting happens in machine code.*

| Compiler | Partial inlining | Hot/cold splitting | Size outlining |
|---|---|---|---|
| **GCC** (13.3 checked locally; GCC 16 changes list nothing here) | `-fpartial-inlining`, on at `-O2`, `-O3`, `-Os`; off at `-O0` | Block partitioning `-freorder-blocks-and-partition`, on for x86 at `-O2` and up ([GCC docs](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html); see [[Code Layout]]) | None comparable |
| **LLVM `main`** (LLVM 24 cycle) | `PartialInliner`, off (`-mllvm -enable-partial-inlining`) | `HotColdSplitting`, off (`-mllvm -hot-cold-split`); production uses Machine Function Splitter and Propeller | MachineOutliner; IR Outliner removed |
| **rustc 1.97** (LLVM 22) | Inherits LLVM's default: off | Off | Through LLVM |

Other current facts:

- **Option names moved.** LLVM's partial-inliner and hot/cold options now live in the TableGen file [IPOOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/IPOOptions.td). The old spellings `-disable-partial-inlining` and `-disable-mr-partial-inlining` are aliases scheduled for removal "after 2027-05".
- **IR Outliner removal.** The LLVM release notes in progress for the next release say: "The IR Outliner has been removed, due to lack of a maintainer and the presence of correctness issues." The removal PR deleted the pass, the `IRSimilarity` analysis and the `llvm-sim` tool, about 18,700 lines ([discourse](https://discourse.llvm.org/t/ir-outliner-status-interest/89672)).
- **Profiles keep growing in importance.** LLVM `main` also added `-pgo-treat-zero-mismatch-as-cold` and `-pgo-treat-missing-func={none,cold,hot}`, which decide whether functions a profile doesn't cover are marked `cold`. That attribute is exactly what HotColdSplitting and the inline cost model read ([release notes](https://github.com/llvm/llvm-project/blob/main/llvm/docs/ReleaseNotes.md)).
- **Programmer hints.** `core::hint::cold_path` (Rust 1.95) joined C++20's `[[unlikely]]` as a stable way to say which branch to cut.

---

## ***Trade-offs & Open Problems***

---

*Outlining works only when the compiler knows what is cold, and every split leaves behind a call, a second symbol and harder debugging.*

- **Wrong guesses cost twice.** If an "unlikely" path is common, the program pays a call on it and loses the optimizations that crossed the old boundary. Without profiles, compilers lean on hints, `abort`-like calls and EH. The 2017 IR outliner's SPEC slowdowns and the 2023 GCC report of a fast path pushed into the part are both this problem.
- **Calls are not free.** Outputs need stack slots, stores and reloads; live values cross the call in callee-saved registers; and the caller must preserve state around it. The Machine Function Splitter RFC made exactly this argument for splitting blocks instead of functions ([Kumar, 2020](https://lists.llvm.org/pipermail/llvm-dev/2020-August/144012.html)).
- **Optimization barriers.** Once a region is a separate function, the optimizer sees a call. That is why LLVM's HotColdSplitting runs late, and why GCC refuses splits that would leave the part running most of the time.
- **Code growth from clones.** LLVM's partial inliner leaves an exported function's original body in place, so the slow code can exist twice (589 bytes against 329 in the example above). GCC rewrites in place and avoids that.
- **Shape sensitivity.** LLVM's single-region mode pattern-matches an early `ret` and misses the common "return a value loaded on the fast path" shape. GCC's articulation-point search is more general but bounded by inline limits.
- **Tooling.** Every split function has two symbols, two address ranges, its own unwind entry (see [[Stack Unwinding and Exception Tables]]) and names like `foo.part.0` or `foo.cold.1` in profiles and stack traces. Profilers must merge them back, and sampled profiles (see [[Sample-Profile Inlining]]) must map counts across the split.
- **Open: cooperation with the inliner.** Partial inlining runs as a separate pass after the main inliner in LLVM, and before it decides in GCC. In neither compiler does the main inliner rank "inline only the header" as one of its own options for a call site; it is a separate pass that reshapes the callee first.
- **Open: profile-free coldness.** Better static predictors for which code is cold, without PGO, would make IR outlining safer to turn on by default. Enabling LLVM's passes by default was proposed in 2017 and evaluated at Apple in 2019, where a reply noted that static profiles weren't helping much (see [[#How We Got Here|How We Got Here]]); neither pass is on by default in December 2026.

---

## ***Resources***

---

*Compiler source first, because the heuristics only exist there, then the design threads and the papers behind them.*

**LLVM**

- [PartialInlining.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/PartialInlining.cpp), [HotColdSplitting.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/HotColdSplitting.cpp), [CodeExtractor.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Utils/CodeExtractor.cpp), [MachineOutliner.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/CodeGen/MachineOutliner.cpp).
- Defaults: [IPOOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/IPO/IPOOptions.td), [PassesOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassesOptions.td), [AnalysisOptions.td](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/AnalysisOptions.td), [TargetTransformInfoImpl.h](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/Analysis/TargetTransformInfoImpl.h); pipeline placement in [PassBuilderPipelines.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Passes/PassBuilderPipelines.cpp). All read December 10, 2026.
- History: [first PartialInliner commit (2009)](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20090608/078674.html); [D38190 multi-region partial inlining](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20170925/489606.html); [RFC: Enable Partial Inliner by default (2017)](https://lists.llvm.org/pipermail/llvm-dev/2017-November/118783.html); [Hot cold splitting pass commit (2018)](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20180903/585404.html); [Status update on the hot/cold splitting pass (2019)](https://lists.llvm.org/pipermail/llvm-dev/2019-January/129684.html); [RFC: IR-level interprocedural outliner for code size (2017)](https://lists.llvm.org/pipermail/llvm-dev/2017-July/115666.html); [RFC: Machine Function Splitter (2020)](https://lists.llvm.org/pipermail/llvm-dev/2020-August/144012.html); [IR Outliner Status/Interest (2026)](https://discourse.llvm.org/t/ir-outliner-status-interest/89672).
- [LLVM release notes in progress](https://github.com/llvm/llvm-project/blob/main/llvm/docs/ReleaseNotes.md) (IR Outliner removal, PGO coldness options).

**GCC**

- [ipa-split.cc](https://gnu.googlesource.com/gcc.git/+/refs/heads/trunk/gcc/ipa-split.cc), the design comment and the refusal reasons.
- Jan Hubicka, [Partial inlining (June 2010)](https://gcc.gnu.org/pipermail/gcc-patches/2010-June/287546.html), the original patch and its cost model.
- [Optimize Options](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html): `-fpartial-inlining`, `-freorder-blocks-and-partition`.
- Jeff Law, [RHEL7 GCC optimizations: partial inlining (Red Hat Developer, 2014)](https://developers.redhat.com/blog/2014/10/29/rhel7-gcc-optimizations-partial-inlining), a gentle walkthrough with a `test.part.0` example.
- [Question about function splitting (gcc list, 2023)](https://gcc.gnu.org/pipermail/gcc/2023-October/242613.html), a split in the wrong place.

**Rust**

- [`#[cold]`](https://doc.rust-lang.org/std/attribute.cold.html), [`core::hint::cold_path`](https://doc.rust-lang.org/std/hint/fn.cold_path.html), [core/panicking.rs](https://doc.rust-lang.org/src/core/panicking.rs.html).

**Papers**

- P. Zhao, J. N. Amaral, [Function Outlining](https://era.library.ualberta.ca/files/dn39x275d/TR04-25.pdf), University of Alberta TR04-25 (about 2004), with a survey of Muth and Debray, Way and Pollock, and Suganuma et al.
- T. Suganuma, T. Yasue, T. Nakatani, ["A Region-Based Compilation Technique for a Java Just-In-Time Compiler"](https://researchr.org/publication/SuganumaYN03), PLDI 2003 (summarized in Zhao and Amaral).
- K. Pettis, R. C. Hansen, "Profile Guided Code Positioning", PLDI 1990 (see [[Code Layout]]).

**Run locally for this note** (December 10, 2026): GCC 13.3.0 and Clang 18.1.3 on x86-64 Ubuntu; all sizes from `nm -S`, remarks from `-Rpass*`, GCC decisions from `-fdump-tree-fnsplit-details`. No benchmark timings were taken.

---

## ***Related Notes***

---

*The notes this one leans on, and the ones that take the same idea elsewhere in the compiler.*

- [[Inlining]] — The whole-function decision that partial inlining works around, and its cost model.
- [[Code Layout]] — Hot/cold splitting in machine code: Machine Function Splitter, GCC partitioning, BOLT and Propeller.
- [[Function Specialization]] — The other way to get inlining's benefits without copying the whole body: clone per constant argument.
- [[Profile-Guided Optimization]] — Where trustworthy coldness comes from.
- [[Binary Size Reduction]] — Size outlining with the machine outliner, function merging and identical code folding.
- [[Sample-Profile Inlining]] — How sampled profiles drive inlining, and must survive split functions.
- [[Calling Conventions and ABIs]] — `coldcc` and the cost of the call an outlined region adds.
- [[Stack Unwinding and Exception Tables]] — Why every split fragment needs its own unwind entry.
- [[Linking and LTO]] — Where LLVM runs both passes in the full-LTO post-link pipeline, and section placement.
- [[Deoptimization and Speculation]] — The JIT alternative: don't compile the cold path at all.
- [[On-Stack Replacement]] — The mechanism Suganuma's JIT partial inlining relied on.
- [[Register Allocation]] — Where values live across the new call, and the spills splitting can add.
- [[ML-Guided Optimization]] — Learned inlining decisions, made per call site.
- [[Classic Optimizations]] — The scalar passes that lose sight of code once it moves into another function.
- [[OpenMP Compilation]] — The OpenMPIRBuilder outlines parallel regions with this same CodeExtractor.
- [[Static Branch Prediction]] — How compilers guess coldness without a profile, and how strong each hint is.
- [[JIT Inlining Heuristics]] — The JIT size limits that refuse callees too big to inline whole.
- [[Dynamic Stack Allocation and Stack Probes]] — Why `alloca` lifetimes constrain inlining and outlining (`stacksave`/`stackrestore`).
