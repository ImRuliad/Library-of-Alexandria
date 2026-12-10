---
tags:
  - compilers
  - optimization
  - branch-prediction
  - static-analysis
  - profile
  - llvm
  - gcc
  - rust
status: complete
sources:
  - https://infoscience.epfl.ch/items/c4096de3-8684-4012-9f20-4e2884766bc1
  - https://minds.wisc.edu/items/0a3a187b-6f8b-4c60-a485-851bdf1df2c1/full
  - https://minds.wisc.edu/items/374f3e30-cf85-4c3a-a49f-f3b62dc31034
  - https://home.cs.colorado.edu/~martin/Papers/toplas-calder.pdf
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/BranchProbabilityInfo.cpp
  - https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/LowerExpectIntrinsic.cpp
  - https://www.llvm.org/docs/BranchWeightMetadata.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20110530/121774.html
  - https://lists.llvm.org/pipermail/llvm-branch-commits/2020-December/017177.html
  - https://llvm.googlesource.com/llvm-project/+/1daf2994de49d1ecba4bee4e6842aa8a564cbc96/llvm/test/Transforms/InstCombine/err-rep-cold.ll
  - https://discourse.llvm.org/t/rfc-update-branch-weights-metadata-to-allow-tracking-branch-weight-origins/75032
  - https://discourse.llvm.org/t/rfc-profile-information-propagation-unittesting/73595
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20250630/1669686.html
  - https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20240701/595621.html
  - https://github.com/gcc-mirror/gcc/blob/master/gcc/predict.def
  - https://github.com/gcc-mirror/gcc/blob/master/gcc/predict.cc
  - https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html
  - https://open-std.org/jtc1/sc22/WG21/docs/papers/2018/p0479r5.html
  - https://doc.rust-lang.org/std/hint/fn.cold_path.html
  - https://arxiv.org/abs/2202.06728
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Probabilities, Frequencies and Why Both Matter|Probabilities, Frequencies and Why Both Matter]]
    - [[#Where a Static Guess Can Come From|Where a Static Guess Can Come From]]
    - [[#Combining Evidence|Combining Evidence]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Ball-Larus Heuristics|The Ball-Larus Heuristics]]
    - [[#LLVM - BranchProbabilityInfo|LLVM - BranchProbabilityInfo]]
    - [[#GCC - The Predictor Table|GCC - The Predictor Table]]
    - [[#Worked Example - One File, Two Compilers|Worked Example - One File, Two Compilers]]
    - [[#Programmer Hints - expect, likely and cold_path|Programmer Hints - expect, likely and cold_path]]
    - [[#Worked Example - The Same Hint, Two Strengths|Worked Example - The Same Hint, Two Strengths]]
    - [[#What the Guesses Drive|What the Guesses Drive]]
    - [[#Why Splitters Distrust Static Estimates|Why Splitters Distrust Static Estimates]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Most programs are compiled without a profile, yet block layout, inlining, register allocation and splitting all ask "how often does this branch go each way?". Static branch prediction answers from the code alone, with rules of thumb that are right about three times in four, and programmer hints that override them.*

- **The question.** Every optimizer decision that trades one path against another needs a probability per branch edge. With [[Profile-Guided Optimization]] those come from counts. Without it, the compiler guesses from the shape of the code, and the guess feeds the same machinery: LLVM stores it as `branch_weights` or computes it in `BranchProbabilityInfo`; GCC stores it on CFG edges marked `(guessed)`.
- **The rules of thumb** go back to Ball and Larus's "Branch Prediction for Free" (PLDI 1993): loop back edges are taken, loop exits are not; pointer comparisons usually find pointers unequal or non-null; integer tests against zero usually fail; paths that call, store or return early are the rare ones. Their heuristics missed about 20% of dynamic branches on MIPS, against 8% for a perfect static predictor in a later study ([Calder et al., TOPLAS 1997](https://home.cs.colorado.edu/~martin/Papers/toplas-calder.pdf)).
- **LLVM** first estimates *block weights* (unreachable, `noreturn`, exception pads and blocks calling `cold` functions are cold), propagates them, scales loop exits by a trip count of 31, then falls back to pointer, zero-compare and floating-point heuristics with a 20:12 split. The first rule that applies wins ([BranchProbabilityInfo.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/BranchProbabilityInfo.cpp)).
- **GCC** keeps a table of 53 named predictors, each with a measured hit rate, in [predict.def](https://github.com/gcc-mirror/gcc/blob/master/gcc/predict.def). Strong ones (`__builtin_expect`, `noreturn`, loop exits) win by first match; the rest are combined with Dempster-Shafer evidence theory.
- **Hints.** `__builtin_expect`, C++20 `[[likely]]`/`[[unlikely]]` and Rust's `core::hint::cold_path` override the guess. Measured here: Clang turns `[[unlikely]]` into a 1:2000 weight (0.05%), GCC into 10%. Same source, a 200x difference in what the optimizer believes.
- **As of December 2026:** LLVM's "profcheck" effort makes every pass keep or explicitly mark branch weights (`!{!"unknown"}`), with a 2026 internal study reporting about 0.23% CPU savings from the fixes; rustc 1.97 emits weights tagged `"expected"` so tools can tell a hint from a profile; learned static predictors exist (Raman and Li, 2022) but the shipping compilers still use hand-written rules.

---

## ***The Problem***

---

*Compilers make hundreds of decisions that only make sense relative to how often code runs, and most builds never measure it. Guessing badly is cheaper than not guessing at all, but only if later passes know how much to trust the guess.*

Take one function:

```c
int parse(const char *s, int *out) {
  if (s == NULL) {             /* error path */
    fprintf(stderr, "null\n");
    return -1;
  }
  int n = atoi(s);
  if (n < 0) abort();          /* never comes back */
  *out = n;
  return 0;
}
```

A human sees at once that the two `if` bodies are rare. The compiler has to *decide* that, because several passes depend on it:

- [[Code Layout]] wants the common path to fall through and the rare blocks moved to the end, or into a separate cold section.
- [[Inlining]] wants to spend its size budget at hot call sites and lower it under a `__builtin_expect(..., 0)`.
- [[Register Allocation]] wants spills and reloads placed where they run least often, which needs block *frequencies*, built from edge probabilities.
- [[Branch Lowering and If-Conversion]] wants to know whether a branch is biased (keep it a branch) or a coin flip (make it a `cmov`).
- [[Partial Inlining and Function Outlining]] wants to know which regions are cold enough to cut out.

Profiles answer all of these with numbers, but most code is built without one: libraries compiled once for everyone, open-source packages, debug and CI builds. For those builds the compiler has only the program text. Static branch prediction is the set of rules that turns that text into probabilities, plus the ways a programmer can correct them.

The catch is trust. A guess is a guess. A pass that would cost a lot if wrong (moving code to another page, refusing to inline) needs to know whether "1% likely" came from a million measured runs or from "it compares a pointer to null".

---

## ***Foundations***

---

*A branch probability is a fraction on each outgoing edge; a block frequency is how often a block runs relative to the function entry. Static prediction produces the first, an analysis turns it into the second, and passes consume both.*

### Probabilities, Frequencies and Why Both Matter

*Probabilities are local to one branch; frequencies are global to the function. You get frequencies by pushing probabilities through the control-flow graph.*

For a block $b$ with predecessors $p$, the frequency (relative to entry, which is 1) is

$$
\mathrm{freq}(b) = \sum_{p \in \mathrm{pred}(b)} \mathrm{freq}(p)\,\Pr(p \to b)
$$

*In words: a block runs as often as the paths into it, each weighted by how likely the branch is to send control there.*

Loops make this recursive. For a loop whose back edge is taken with probability $p_{\text{back}}$ each time round, the header's frequency is multiplied by

$$
\frac{1}{1 - p_{\text{back}}}
$$

*In words: if you come back 31 times out of 32, you expect to run the body 32 times per entry.* That is exactly the number LLVM's loop heuristic produces: back edge 124/128 = 96.9%, so about 32 iterations per entry ([BranchProbabilityInfo.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/BranchProbabilityInfo.cpp)). LLVM's `BlockFrequencyInfo` and GCC's `estimate_bb_frequencies` do this propagation over the loop structure (see [[Loop-Nesting Forests]]).

The distinction matters because a branch can be "50/50" and still sit in a block that never runs, and a "99% unlikely" edge inside a loop of a million iterations still runs ten thousand times.

### Where a Static Guess Can Come From

*There are four kinds of evidence, from weakest to strongest: code shape, library knowledge, language semantics, and the programmer's word.*

| Evidence | Examples | Strength |
|---|---|---|
| **Code shape** | Loop back edges, loop exits, comparisons against zero or null, early returns | Weak: right roughly two thirds to nine tenths of the time per rule |
| **Library and attribute knowledge** | `noreturn` (`abort`, `exit`), `cold` functions, `malloc` returning non-null, writes to `stderr` | Strong for `unreachable`/`noreturn`; medium otherwise |
| **Language semantics** | Panics, failed bounds checks, Fortran allocation failures, exception paths | Strong: the language says these are errors |
| **Programmer hints** | `__builtin_expect`, `[[likely]]`, `[[unlikely]]`, `cold_path()`, `__attribute__((cold))` | As strong as the compiler chooses to make them |

### Combining Evidence

*Several rules can fire on the same branch and disagree. Compilers either take the first rule in a fixed priority order, or combine them as independent evidence.*

**First match** puts the rules in an order (usually by measured accuracy) and uses the first that applies. Simple and predictable, but it throws away agreement: three weak rules all pointing the same way count as one.

**Dempster-Shafer combination**, proposed for branches by Wu and Larus (1994), treats each rule as independent evidence. For two rules saying the edge is taken with probabilities $p$ and $q$:

$$
p \oplus q = \frac{pq}{pq + (1-p)(1-q)}
$$

*In words: when two independent witnesses agree, believe it more than either alone; when they disagree, they partly cancel.* Two 70% rules give 84%; a 70% and a 30% give 50%. GCC uses this rule for its weaker predictors, and you can watch it in the worked example below. Calder et al. later found that on their benchmarks Dempster-Shafer "does not combine the evidence well enough to improve branch prediction" over a good fixed order ([TOPLAS 1997](https://home.cs.colorado.edu/~martin/Papers/toplas-calder.pdf)). LLVM uses first match throughout.

---

## ***How We Got Here***

---

*The rules came from 1990s studies of C and Fortran on RISC machines. They moved into production compilers almost unchanged, and the last decade's work has been about keeping weights intact rather than guessing better.*

```mermaid
timeline
    title Static branch prediction
    Before 1993 : BTFN hardware rule, backward taken forward not taken
    1993 : Ball and Larus, Branch Prediction for Free (PLDI)
    1994 : Wu and Larus, static branch frequency with Dempster-Shafer
    1997 : Calder et al., evidence-based static prediction with machine learning (TOPLAS)
    2011 : BranchProbabilityInfo lands in LLVM
    2018 : C++20 likely and unlikely attributes (P0479R5)
    2020 : LLVM unifies cold-path heuristics as estimated block weights
    2022 : Raman and Li learn branch probabilities from datacenter profiles
    2023 : LLVM RFCs - expected tag on branch weights, profile propagation checks
    2024 : x86 taken-branch hint prefix support in LLVM (Redwood Cove)
    2025 : profcheck lands in LLVM, unknown branch weights
    2026 : Rust stabilizes cold_path
```

- **Hardware's own rule.** Processors had a static rule of their own: the "backward taken, forward not taken" (BTFN) rule assumes backward branches close loops. On Calder et al.'s 43 programs it missed 34% of branches, against 25% for the Ball-Larus heuristics and 8% for a perfect static predictor ([TOPLAS 1997](https://home.cs.colorado.edu/~martin/Papers/toplas-calder.pdf)). Compilers exploited it by laying out the likely path as fall-through, which is still what block placement does.
- **Ball and Larus (1993)** used natural-loop analysis for loop branches and a handful of heuristics for the rest, on C and Fortran; the abstract calls them "simple and require little program analysis, yet ... effective in terms of coverage and miss rate" ([EPFL Infoscience record](https://infoscience.epfl.ch/items/c4096de3-8684-4012-9f20-4e2884766bc1); [UW TR1137](https://minds.wisc.edu/items/0a3a187b-6f8b-4c60-a485-851bdf1df2c1/full)).
- **Wu and Larus (1994)** went from a *direction* to a *probability* per branch, combining heuristics with Dempster-Shafer theory, and used them to estimate program profiles without running the program ([UW TR1248](https://minds.wisc.edu/items/374f3e30-cf85-4c3a-a49f-f3b62dc31034)). This is the design GCC follows.
- **Calder et al. (1997)** trained a neural net and a decision tree on about 30 static features per branch, using a corpus of profiled programs, and predicted unseen programs at a 20% miss rate versus 25% for the heuristics on the Alpha ([TOPLAS 1997](https://home.cs.colorado.edu/~martin/Papers/toplas-calder.pdf)). This is the ancestor of [[ML-Guided Optimization]].
- **LLVM (2011).** Jakub Staszak posted the patch that "introduces BranchProbabilityInfo for BasicBlocks" ([llvm-commits, June 2011](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20110530/121774.html)). Its heuristics are the same families Ball and Larus named: loop, pointer, zero-compare, call.
- **LLVM (2020).** Evgeniy Brevnov's "[BPI] Improve static heuristics for 'cold' paths" replaced first-match handling of unreachable, cold, noreturn and unwind blocks with *estimated block weights* that are propagated through the IR, because the old way "ignored the relative hotness of other paths" and loop exits are now "estimated as 'cold' paths relative to back edges" ([commit, Dec 2020](https://lists.llvm.org/pipermail/llvm-branch-commits/2020-December/017177.html)).
- **Language hints.** GCC's `__builtin_expect` long predates C++20, which standardized `[[likely]]` and `[[unlikely]]`: they let implementations optimize for paths "arbitrarily more likely than any alternative path of execution" ([P0479R5](https://open-std.org/jtc1/sc22/WG21/docs/papers/2018/p0479r5.html)). Rust stabilized `core::hint::cold_path` in 1.95 ([docs](https://doc.rust-lang.org/std/hint/fn.cold_path.html); see [[Partial Inlining and Function Outlining]]).

---

## ***How It Works***

---

*Both production compilers run a static predictor early, attach probabilities to every conditional edge, and recompute frequencies from them whenever a pass needs them. They differ in how they rank and combine rules, and in how loudly they trust a hint.*

### The Ball-Larus Heuristics

*Nine rules, applied in a fixed order. Each one picks the edge that looks like the "normal" case for typical C and Fortran code.*

As summarized by Calder et al. ([TOPLAS 1997, Table I](https://home.cs.colorado.edu/~martin/Papers/toplas-calder.pdf)):

| Heuristic | Rule | Intuition |
|---|---|---|
| **Loop branch** | Back edge to the loop head taken; loop exit not taken | Loops iterate |
| **Pointer** | Pointer compared to null, or two pointers compared: predict the "not equal" side | Pointers are usually valid and distinct |
| **Opcode** | Integer compared to zero or a constant: predict the false side of `==`, and that values are not negative | Error codes and special values are rare |
| **Guard** | A successor that uses a branch operand before redefining it, and doesn't postdominate the branch, is taken | The test guards the use |
| **Loop exit** | Inside a loop, with no successor a loop head: the exiting edge is not taken | Mid-loop `break`s are rare |
| **Loop header** | A non-postdominating successor that is a loop header or preheader is taken | Code is there to run its loop |
| **Call** | A non-postdominating successor containing a call is not taken | Calls are often error handling |
| **Store** | A non-postdominating successor containing a store is not taken | Stores often update rare state |
| **Return** | A successor containing a return is not taken | Early returns are often error exits |

Ball and Larus reported about a 20% overall miss rate on MIPS; Calder et al. measured 25% on the Alpha across 43 programs.

### LLVM - BranchProbabilityInfo

*LLVM computes block weights first, then edge probabilities in a fixed order where the first source that applies wins. Weights are integers whose ratios become probabilities.*

From [BranchProbabilityInfo.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/BranchProbabilityInfo.cpp) on `main`:

1. **Estimate block weights** once per function. Blocks that end in `unreachable` get weight 0, or 1 if they contain a `noreturn` call (so `exit()` is very rare, not impossible). Exception landing pads get 1. Blocks calling a function marked `cold` get `0xffff`. Everything else defaults to `0xfffff`, so a cold block is about 1/16 as likely as a normal one. Weights propagate to dominating blocks they postdominate, without crossing loop boundaries.
2. **For each conditional branch**, in order, the first that applies decides:
    - **Metadata** already on the branch (from a profile, `llvm.expect`, or a frontend), unless the unreachable heuristic is stronger.
    - **Estimated heuristics**: probabilities from the successors' block weights, with loop-exiting edges divided by a trip count of $124/4 = 31$.
    - **Pointer heuristic**: `p == q` or `p == null` unlikely, 12:20.
    - **Zero heuristic**: `x == 0` and `x < 0` unlikely, `x == -1` unlikely, and for `strcmp`, `memcmp` and friends, "equal" is unlikely ("We consider it likely that the strings are not equal."), all 12:20.
    - **Floating-point heuristic**: equality between floats unlikely, 12:20, and an `isnan`-style unordered test gets $1 : (2^{20}-1)$.
3. If nothing applies, the branch is 50/50.

A related trick lives elsewhere: InstCombine's library-call simplifier marks calls like `fprintf(stderr, ...)` and `fwrite(..., stderr)` as `cold`, so error reporting feeds the cold-block rule. The test that checks it is titled "Test the static branch probability heuristics for error-reporting functions" ([err-rep-cold.ll](https://llvm.googlesource.com/llvm-project/+/1daf2994de49d1ecba4bee4e6842aa8a564cbc96/llvm/test/Transforms/InstCombine/err-rep-cold.ll)).

### GCC - The Predictor Table

*GCC names every predictor and gives it a hit rate measured on benchmarks. Predictors flagged "first match" win outright; the rest are combined as evidence.*

[predict.def](https://github.com/gcc-mirror/gcc/blob/master/gcc/predict.def) defines 53 entries; "HITRATE is the probability that edge predicted by predictor as taken will be really taken". A selection:

| Predictor | Hit rate | First match? |
|---|---|---|
| `__builtin_expect` | very likely (90% by default, `--param builtin-expect-probability`) | yes |
| `__builtin_expect_with_probability` | the given probability | yes |
| `noreturn call`, `cold function call` | very likely | yes |
| `malloc returned non-NULL` | very likely | yes |
| `loop exit` | 89% | yes |
| `hot label` / `cold label` (C++ `[[likely]]`/`[[unlikely]]`) | 90% | yes |
| `negative return` | 98% | no |
| `fp_opcode` | 90% | no |
| `loop guard` | 73% | no |
| `null return` | 71% | no |
| `pointer` | 70% | no |
| `call` | 67% | no |
| `early return` | 66% | no |
| `opcode values nonequal` | 66% | no |
| `indirect call`, `polymorphic call`, `recursive call` | even | no |

There are also language-specific ones: ten Fortran predictors (overflow checks, failed allocations, absent dummy arguments) encode what the Fortran runtime knows about its own error paths. The flag comment reads "Use given predictor without Dempster-Shaffer theory if it matches using first_match heuristics" ([predict.cc](https://github.com/gcc-mirror/gcc/blob/master/gcc/predict.cc)); when none applies, GCC sets the edges "evenly and hope[s] for the best". Guessing is on at `-O`, `-O2`, `-O3` and `-Os` and turned off by `-fno-guess-branch-probability` ([GCC manual](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html)).

### Worked Example - One File, Two Compilers

*The same two functions run through GCC 13.3 and Clang 18.1 show first-match versus Dempster-Shafer, cold calls, and noreturn handling.*

```c
struct node { int key; struct node *next; };
int find(struct node *p, int key) {
  while (p) {                  /* loop branch */
    if (p->key == key)         /* also an equality test */
      return 1;
    p = p->next;
  }
  return 0;
}
int parse(const char *s, int *out) {
  if (s == NULL) {             /* pointer, early return, negative return */
    fprintf(stderr, "null\n");
    return -1;
  }
  int n = atoi(s);
  if (n < 0) abort();          /* noreturn */
  *out = n;
  return 0;
}
```

**GCC** (`gcc -O2 -fdump-tree-profile_estimate-details`), abridged:

```text
;; find: the key == key test inside the loop
  first match heuristics: 5.50%
  combined heuristics: 5.50%
  opcode values nonequal (on trees) heuristics of edge 3->4 (ignored): 34.00%
  loop exit heuristics of edge 3->4: 5.50%
  early return (on trees) heuristics of edge 3->4 (ignored): 34.00%

;; parse: the s == NULL test
  call heuristics of edge 2->4 (edge pair duplicate): 33.00%
  call heuristics of edge 2->3 (edge pair duplicate): 33.00%
  DS theory heuristics: 0.45%
  combined heuristics: 0.45%
  pointer (on trees) heuristics of edge 2->3: 30.00%
  early return (on trees) heuristics of edge 2->3: 34.00%
  negative return heuristics of edge 2->3: 2.00%

;; parse: the n < 0 test
Edge 4->5 is unlikely because it enters unlikely block
;; basic block 5, count 0 (precise), probably never executed
```

- In `find`, the loop-exit predictor is first-match, so the opcode and early-return votes are ignored. It printed 5.50%, half of the table's 11%, which fits the 11% being shared between the loop's two exits.
- In `parse`, the call predictor cancels itself because *both* sides call something. The remaining three are combined by the formula above: $0.30 \oplus 0.34 = 0.181$, then $0.181 \oplus 0.02 = 0.0045$, the 0.45% GCC printed.
- The `abort()` path is not "unlikely" but "never" with a *precise* zero count, and GCC moved it to `parse.cold` in `.text.unlikely`. The NULL path, guessed at 0.45%, stayed in the main body.

**Clang** (`opt -passes='...,print<branch-prob>'` on Clang's `-O2` IR before optimization):

```text
find:
  edge %3 -> %10 probability is 0x04000000 / 0x80000000 = 3.12%
  edge %4 -> %10 probability is 0x04000000 / 0x80000000 = 3.12%
parse:
  edge %2 -> %4 probability is 0x078780e3 / 0x80000000 = 5.88%
  edge %7 -> %10 probability is 0x00000800 / 0x80000000 = 0.00%
```

- Both loop exits get $4/128 = 3.12\%$: the loop heuristic beats the zero heuristic.
- The NULL path gets 5.88%, which is $\mathtt{0xffff} / (\mathtt{0xffff} + \mathtt{0xfffff})$: InstCombine had turned the `fprintf` into `fwrite(..., stderr)` and marked it `cold`, so the cold-block weight decided it. The pointer heuristic (37.5%) never ran.
- The `abort()` edge is $2^{-20}$: weight 1 for `noreturn` against `0xfffff`.
- Clang moved both rare blocks after the `ret`, but kept them in the same section; without a profile it doesn't split functions.

The two compilers agree on direction everywhere and disagree on strength by up to a factor of ten, from different rules. Neither number is "the" probability: both are guesses that only need to be good enough to order blocks and price decisions.

### Programmer Hints - expect, likely and cold_path

*Hints override the guess. In LLVM they become ordinary branch weights; in GCC they become first-match predictors.*

| Language | Hint | Meaning |
|---|---|---|
| C, C++ (GCC, Clang) | `__builtin_expect(e, v)` | `e` usually equals `v` |
| C, C++ | `__builtin_expect_with_probability(e, v, p)` | ... with probability `p` |
| C++20 | `[[likely]]`, `[[unlikely]]` on a statement or label | This path is "arbitrarily more (un)likely" |
| C, C++ | `__attribute__((cold))` on a function | Calls to it are rare; its callers' paths are cold |
| Rust | `#[cold]` on a function, `core::hint::cold_path()` in a block | Same idea; panics are treated as cold |

In LLVM, Clang emits `llvm.expect`, and `LowerExpectIntrinsic` "lowers the 'expect' intrinsic to LLVM metadata". For `llvm.expect.with.probability` each weight is $\lceil p \cdot (2^{31}-2) + 1 \rceil$; for plain `llvm.expect` it uses fixed likely and unlikely weights. Switches get one weight per case, with only the expected case likely ([LowerExpectIntrinsic.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/LowerExpectIntrinsic.cpp)). The resulting metadata may carry an `"expected"` tag, recording that the weights came from a hint rather than a profile ([Branch Weight Metadata](https://www.llvm.org/docs/BranchWeightMetadata.html); [RFC](https://discourse.llvm.org/t/rfc-update-branch-weights-metadata-to-allow-tracking-branch-weight-origins/75032)). The fixed weights and their effect on selects are shown in [[Branch Lowering and If-Conversion]].

### Worked Example - The Same Hint, Two Strengths

*C++20 leaves the strength of `[[unlikely]]` to the implementation, and the two big compilers chose differently.*

```cpp
int slow(int);
int f(int x) {
  if (x > 100) [[unlikely]] return slow(x);
  return x + 1;
}
int g(int x) {
  if (__builtin_expect(x > 100, 0)) return slow(x);
  return x + 1;
}
```

GCC 13.3 (`-fdump-tree-profile_estimate-details`):

```text
f:  cold label heuristics of edge 2->3: 10.00%
g:  __builtin_expect heuristics of edge 2->3: 10.00%
```

Clang 18.1 (`-O2 -emit-llvm`), identical for both functions:

```llvm
br i1 %2, label %3, label %5, !prof !5
!5 = !{!"branch_weights", i32 1, i32 2000}
```

And rustc 1.97 for `if x > 100 { cold_path(); return slow(x); }`, plus a `match` whose `None` arm panics:

```llvm
!3 = !{!"branch_weights", !"expected", i32 1, i32 2000}
!4 = !{!"branch_weights", !"expected", i32 2000, i32 1}
```

So a hint means 10% in GCC and 0.05% in Clang and Rust. The gap matters for thresholds: a pass that treats "below 1%" as cold will act on a Clang hint and ignore a GCC one. Rust's documentation for `cold_path` warns that using it wrongly "can actually *decrease* performance" ([docs](https://doc.rust-lang.org/std/hint/fn.cold_path.html)), which is true of every hint here.

### What the Guesses Drive

*Static probabilities are consumed by the same passes as profiles, so a wrong guess moves code, changes inlining and changes where spills go.*

- **Block placement** puts the likely successor as fall-through and pushes cold blocks to the end ([[Code Layout]]).
- **Inlining** lowers the threshold at call sites under an unlikely hint ([[Inlining]] shows a call site dropping to a threshold of 45).
- **Select versus branch**: biased branches stay branches, unbiased ones may become `cmov` ([[Branch Lowering and If-Conversion]]).
- **Register allocation and spill placement** weigh by block frequency ([[Register Allocation]]).
- **Loop transforms** use trip-count guesses: GCC has a `loop iterations` predictor and caps static guesses with `--param max-predicted-iterations` ([[Loop Optimizations]]).
- **Hardware hints**: since July 2024, LLVM can emit Intel's taken-branch hint prefix (`3EH`), honored "starting with Redwood Cove", on branches whose probability is above a threshold (50% by default); it is off by default, behind a hidden option and the `branch-hint` target feature ([commit](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20240701/595621.html)).

### Why Splitters Distrust Static Estimates

*Moving code to another section is expensive to undo at run time, so compilers only do it on evidence much stronger than a heuristic.*

The worked example shows the pattern. GCC split `abort()` into `parse.cold` because the block's count was `0 (precise)` and "probably never executed", but left the 0.45% NULL path in place: a guessed 0.45% is "maybe hot" in GCC's terms. Clang reordered both blocks but split neither. Both behaviours follow from the same reasoning:

- **Heuristics are calibrated on averages.** A 70% rule is wrong 30% of the time, and the branches it gets wrong are exactly the ones a program cares about (a parser that mostly sees malformed input, a cache that mostly misses).
- **The cost is asymmetric.** Putting a hot block in a cold section costs a far jump, an iTLB miss and a cold cache line every time it runs; leaving a cold block in place costs a little density.
- **So splitting keys on near-certain coldness**: `unreachable`, `noreturn`, `cold` callees, programmer hints, or a real profile. LLVM's Machine Function Splitter and Propeller work from profiles ([[Code Layout]]); LLVM's IR hot/cold splitting looks for cold "sinks" ([[Partial Inlining and Function Outlining]]).

---

## ***Where It Is Now***

---

*As of December 2026 the rules themselves have barely changed in a decade. The work is on not losing weights between passes, telling hints from measurements, and learning better guesses from fleet profiles.*

- **Weights that survive.** Mircea Trofin's 2023 RFC argued that passes silently drop profile data and "the information is gone". Its first phase landed in 2025: `-DLLVM_ENABLE_PROFCHECK=On` injects synthetic profiles and fails tests where a pass leaves a non-trivial branch with no weights, a profcheck buildbot started in August 2025, and known failures are tracked in `llvm/utils/profcheck-xfail.txt`. A 2026 internal study reported about 0.23% CPU and 0.18% RAM savings from the fixes ([RFC thread](https://discourse.llvm.org/t/rfc-profile-information-propagation-unittesting/73595)).
- **Saying "I don't know".** Since mid-2025 a pass that cannot compute weights marks the branch `!prof !{!"unknown"}` instead of leaving it bare, so "unknown" and "forgot" are different states ([commit](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20250630/1669686.html)).
- **Hints that say so.** The `"expected"` tag lets MisExpect diagnostics and profile tools distinguish a hint from a measurement; rustc 1.97 emits it for `cold_path` and panic paths (measured here).
- **Learned probabilities.** Raman and Li (2022) trained a model on more than 7 million examples from about 40 million static branches; it cut error against true probabilities by 20 to 50% versus the compiler's heuristics, gave a 1.0% geomean speedup over Clang `-O3` on 40 internal benchmarks, and reached about 60% of the gain of limited SamplePGO on a search service ([arXiv 2202.06728](https://arxiv.org/abs/2202.06728)). Upstream LLVM and GCC still ship the hand-written rules described above.
- **In practice**, large deployments mostly sidestep static prediction with sampled profiles ([[Profile-Guided Optimization]], [[Sample-Profile Inlining]]), and static rules matter most for code built without them: libraries, distributions and debug builds.

---

## ***Trade-offs & Open Problems***

---

*Static prediction is cheap and usually right in direction, but its magnitudes are invented, its rules encode 1990s assumptions, and hints have no agreed strength.*

- **Direction versus magnitude.** Heuristics were validated on *which way* a branch goes. Optimizers consume *how much*. GCC's 0.45% and Clang's 5.88% for the same NULL check are both plausible and both made up.
- **Rules age.** "Calls are rare" and "stores are rare" made sense for 1990s C. Modern C++ and Rust code calls constantly and wraps errors in `Result` values, where the error path is an ordinary return.
- **Hints have no common scale.** The standard says "arbitrarily more likely"; GCC reads 90%, Clang 99.95%. Code tuned with one compiler's hints can behave differently under the other.
- **Wrong hints are sticky.** A hint outranks every heuristic in both compilers, and nothing checks it without a profile; LLVM's MisExpect diagnostics can only compare hints against a profile.
- **Combination is unsolved.** First match ignores agreement; Dempster-Shafer assumes independence the rules don't have (pointer and early-return tests often fire together on the same error check). Calder et al. found neither clearly better.
- **Learned predictors versus reproducibility.** A trained model can beat the rules, but it adds a model to the compiler that must stay deterministic across builds and versions (see [[ML-Guided Optimization]]).

---

## ***Resources***

---

*Papers that set up the field, the source files that implement it today, and the hint documentation.*

**Papers**

- T. Ball, J. R. Larus, "Branch Prediction for Free", PLDI 1993, pp. 300 to 313, DOI 10.1145/155090.155119 ([EPFL Infoscience](https://infoscience.epfl.ch/items/c4096de3-8684-4012-9f20-4e2884766bc1); [UW TR1137](https://minds.wisc.edu/items/0a3a187b-6f8b-4c60-a485-851bdf1df2c1/full)).
- Y. Wu, J. R. Larus, "Static Branch Frequency and Program Profile Analysis", MICRO-27, 1994 ([UW TR1248](https://minds.wisc.edu/items/374f3e30-cf85-4c3a-a49f-f3b62dc31034)).
- B. Calder, D. Grunwald, M. Jones, D. Lindsay, J. Martin, M. Mozer, B. Zorn, ["Evidence-Based Static Branch Prediction Using Machine Learning"](https://home.cs.colorado.edu/~martin/Papers/toplas-calder.pdf), TOPLAS 19(1), 1997. The best single summary of the heuristics and their measured miss rates.
- E. Raman, X. D. Li, ["Learning Branch Probabilities in Compiler from Datacenter Workloads"](https://arxiv.org/abs/2202.06728), 2022.

**LLVM**

- [BranchProbabilityInfo.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/BranchProbabilityInfo.cpp), [LowerExpectIntrinsic.cpp](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/Scalar/LowerExpectIntrinsic.cpp), [Branch Weight Metadata](https://www.llvm.org/docs/BranchWeightMetadata.html).
- [Original BPI patch (2011)](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20110530/121774.html); [estimated block weights (2020)](https://lists.llvm.org/pipermail/llvm-branch-commits/2020-December/017177.html); [err-rep-cold.ll](https://llvm.googlesource.com/llvm-project/+/1daf2994de49d1ecba4bee4e6842aa8a564cbc96/llvm/test/Transforms/InstCombine/err-rep-cold.ll).
- [RFC: branch weight origins](https://discourse.llvm.org/t/rfc-update-branch-weights-metadata-to-allow-tracking-branch-weight-origins/75032); [RFC: profile propagation unittesting (profcheck)](https://discourse.llvm.org/t/rfc-profile-information-propagation-unittesting/73595); ["unknown" MD_prof](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20250630/1669686.html); [x86 branch hint](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20240701/595621.html).

**GCC**

- [predict.def](https://github.com/gcc-mirror/gcc/blob/master/gcc/predict.def) (every predictor and hit rate), [predict.cc](https://github.com/gcc-mirror/gcc/blob/master/gcc/predict.cc), [Optimize Options](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html). `gcc --help=params` documents `builtin-expect-probability` (default 90%), `max-predicted-iterations` and `predictable-branch-outcome`.

**Hints**

- [P0479R5: likely and unlikely attributes](https://open-std.org/jtc1/sc22/WG21/docs/papers/2018/p0479r5.html); [Rust `core::hint::cold_path`](https://doc.rust-lang.org/std/hint/fn.cold_path.html).

**Run locally for this note** (December 10, 2026): GCC 13.3.0, Clang 18.1.3 and rustc 1.97.0 on x86-64 Ubuntu. GCC probabilities from `-fdump-tree-profile_estimate-details`, LLVM probabilities from `opt -passes='sroa,instcombine,simplifycfg,loop-simplify,print<branch-prob>'` on Clang's unoptimized `-O2` IR, assembly from `-S`. No timings were taken.

---

## ***Related Notes***

---

*Where the guesses come from when there is a profile, and the passes that act on them.*

- [[Profile-Guided Optimization]] — Real counts instead of guesses; what static prediction stands in for.
- [[Code Layout]] — Block placement and function splitting, the biggest consumers of branch probabilities.
- [[Branch Lowering and If-Conversion]] — Branch weight metadata, hint weights, and the branch-versus-select decision.
- [[Partial Inlining and Function Outlining]] — Hot/cold splitting and where coldness comes from.
- [[Inlining]] — How unlikely hints lower inlining thresholds.
- [[Register Allocation]] — Spill placement weighted by block frequency.
- [[Loop Optimizations]] — Trip-count guesses and loop rotation.
- [[Loop-Nesting Forests]] — The loop structure frequency propagation walks.
- [[Dominator Tree Algorithms]] — Dominance and postdominance, which several heuristics test.
- [[Undefined Behavior and Compiler Semantics]] — Why `unreachable` lets the compiler call a path impossible.
- [[Precise Hardware Sampling]] — LBR and BRBE, which measure branches instead of guessing.
- [[Sample-Profile Inlining]] — Sampled profiles at fleet scale, the alternative most large deployments use.
- [[ML-Guided Optimization]] — Learned replacements for hand-written heuristics, including learned branch probabilities.
- [[Microarchitectural Performance Models]] — How the hardware's own predictor turns a misplaced branch into lost cycles.
- [[Jump Threading]] — A CFG transform that must keep branch weights consistent when it duplicates paths.
- [[Compiler Benchmarking Methodology]] — Why layout changes from different guesses can swamp small measured effects.
