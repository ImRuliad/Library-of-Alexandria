---
tags:
  - compilers
  - frontier
  - floating-point
  - rounding-error
  - numerical-analysis
  - herbie
  - fptaylor
  - daisy
  - satire
  - fpbench
  - mixed-precision
  - precision-tuning
  - e-graphs
status: complete
sources:
  - https://fpbench.cs.washington.edu/pldi15-paper.pdf
  - https://fpbench.cs.washington.edu
  - https://fpbench.cs.washington.edu/doc/2.3/release-notes.html
  - https://fpbench.cs.washington.edu/doc/2.3/error.html
  - https://uwplse.org/2024/05/09/Herbie-Numerical-Compiler.html
  - https://pavpanchekha.com/blog/pherbie-default.html
  - https://arxiv.org/abs/2410.14025v3
  - https://arxiv.org/html/2603.24812
  - https://arxiv.org/html/2410.07468v1
  - https://users.cs.utah.edu/docs/techreports/2015/pdf/UUCS-15-001.pdf
  - https://api.crossref.org/works/10.1145%2F3230733
  - https://arxiv.org/pdf/2004.11960
  - https://dl.acm.org/doi/10.5555/3433701.3433768
  - https://people.mpi-sws.org/~eva/papers/tacas18_daisy_toolpaper.pdf
  - https://arxiv.org/pdf/1410.0198
  - https://arxiv.org/pdf/1805.02436
  - https://arxiv.org/abs/0801.0523
  - https://fptalks.org/
  - https://github.com/FPBench/FPBench
  - https://link.springer.com/10.1007/978-3-319-54292-8_6
  - https://www.davidhbailey.com/dhbpapers/precimonious.pdf
  - https://popl17.sigplan.org/details/POPL-2017-papers/6/Rigorous-Floating-point-Mixed-Precision-Tuning
  - https://2025.splashcon.org/details/OOPSLA/159/Cost-of-Soundness-in-Mixed-Precision-Tuning
  - https://arxiv.org/html/2606.08339v1
  - https://arxiv.org/pdf/1705.10416
  - https://extremecomputingtraining.anl.gov/sites/atpesc/files/2026-07/compiler-MP.pdf
  - https://arxiv.org/html/2501.14550v2
  - https://arxiv.org/pdf/2501.14598
  - https://arxiv.org/pdf/2604.15633
  - https://arxiv.org/pdf/2605.04232
  - https://arxiv.org/html/2610.35420
  - https://malyzajko.github.io/papers/oopsla2026.pdf
created: 2026-11-29
updated: 2026-11-29
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Rounding Model|The Rounding Model]]
    - [[#Measuring Error - Ulps, Bits and Forward vs Backward|Measuring Error - Ulps, Bits and Forward vs Backward]]
    - [[#Cancellation and Conditioning|Cancellation and Conditioning]]
    - [[#Sound Bounds vs Sampled Error|Sound Bounds vs Sampled Error]]
    - [[#First-Order Error and the Taylor View|First-Order Error and the Taylor View]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Tool Map|The Tool Map]]
    - [[#Herbie - Sample, Localize, Rewrite, Split|Herbie - Sample, Localize, Rewrite, Split]]
    - [[#Measured - Bits of Error in sqrt(x+1) - sqrt(x)|Measured - Bits of Error in sqrt(x+1) - sqrt(x)]]
    - [[#FPTaylor - Symbolic Taylor Expansions|FPTaylor - Symbolic Taylor Expansions]]
    - [[#Measured - One Expression, Six Answers|Measured - One Expression, Six Answers]]
    - [[#Satire - Scaling Sound Bounds|Satire - Scaling Sound Bounds]]
    - [[#Daisy and Rosa - A Compiler for Reals|Daisy and Rosa - A Compiler for Reals]]
    - [[#Mixed-Precision Tuning|Mixed-Precision Tuning]]
    - [[#Dynamic Tools on Whole Programs|Dynamic Tools on Whole Programs]]
    - [[#Type Systems for Rounding Error|Type Systems for Rounding Error]]
    - [[#Getting Into Compilers|Getting Into Compilers]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Compilers make floating-point code either bit-exact or fast, but neither tells the programmer how wrong the answer is. A family of research tools does: some measure error by sampling against a high-precision oracle, some prove worst-case bounds, some rewrite formulas to be more accurate, and some pick the cheapest precision that still meets an error target. In 2026 they are starting to look like compiler passes.*

- **Four questions, four kinds of tool.** *How much* error can this formula have (sound bounds: FPTaylor, Satire, Daisy, Gappa, Fluctuat)? *Where* does it come from in a big program (dynamic analysis: Herbgrind, FPChecker)? *Can I write it better* (Herbie)? *Can I use less precision* (tuners: Precimonious, FPTuner, Daisy)?
- **Herbie** (PLDI 2015) samples inputs, computes the true answer at high precision, finds the operations that lose the most bits, and searches an [[E-Graphs and Equality Saturation|e-graph]] of algebraic rewrites for a more accurate formula. It recovered "up to 60 bits lost to rounding error" on textbook examples ([Herbie](https://fpbench.cs.washington.edu/pldi15-paper.pdf)).
- **FPTaylor** (FM 2015, TOPLAS 2019) models every rounding as a small perturbation, takes a first-order Taylor expansion in those perturbations, and maximizes it with rigorous global optimization. It gave the tightest bound on 12 of 15 benchmarks against Gappa, Fluctuat and Rosa ([FPTaylor](https://users.cs.utah.edu/docs/techreports/2015/pdf/UUCS-15-001.pdf)).
- **Measured here:** for $t/(t+1)$ on $[0, 999]$, the largest error found by 200,000 random samples was $1.647 \times 10^{-16}$; FPTaylor's published bound is $1.663 \times 10^{-16}$ (within about 1%), while Gappa, Fluctuat and Rosa report bounds 340 to 1,300,000 times larger. Rewriting $\sqrt{x+1} - \sqrt{x}$ as $1/(\sqrt{x+1} + \sqrt{x})$ cut average error from **29.2 bits** to **0.16 bits** over 8,000 sampled doubles.
- **Soundness costs precision; sampling costs guarantees.** An OOPSLA 2025 comparison found dynamic precision tuners can exceed the allowed error "by up to 9 orders of magnitude", while sound tuners are overly conservative under tight targets ([Isychev and Lohar](https://2025.splashcon.org/details/OOPSLA/159/Cost-of-Soundness-in-Mixed-Precision-Tuning)).
- **As of November 2026:** Herbie 2.3 is current, with a Rust interval engine, Python and Julia targets and an egglog backend; its authors describe it as a "numerical compiler" with per-target cost models. A 2026 prototype LLVM pass used Herbie-found primitives to make two map projections in PROJ both faster and more accurate ([GrowLibm](https://arxiv.org/html/2603.24812)). Mainstream compilers still ship none of this, and an OOPSLA 2026 study of 10 million GitHub functions found the standard benchmark suite unrepresentative of real code ([Gilot et al.](https://malyzajko.github.io/papers/oopsla2026.pdf)).

## ***The Problem***
---
*Rounding error is invisible: the program runs, the numbers look plausible, and nothing flags that half the digits are noise. Compilers can't help, because their job is to preserve (or knowingly relax) floating-point semantics, not to judge whether the formula was a good one.*

[[Floating-Point Semantics]] covers what compilers promise: without fast-math, the bits are fixed by IEEE 754 and evaluation order; with it, the compiler may reassociate and contract as if floats were reals. Neither mode answers the question a numerical programmer actually has: *how close is this result to the real-number answer I meant?*

A two-line example shows the gap. Both lines compute the same real number:

```c
double a = sqrt(x + 1) - sqrt(x);        // what the textbook says
double b = 1 / (sqrt(x + 1) + sqrt(x));  // same value over the reals
```

For $x = 10^{15}$ the first gives `1.862645149230957e-08` and the second `1.5811388300841893e-08`, which is the correctly rounded answer. The first is wrong in its *leading* digit. For $x = 10^{17}$ the first returns exactly `0.0`. No warning, no exception, no sanitizer report (measured below).

Who needs answers, and to which question:

| Question | Who asks it | Tool family |
|---|---|---|
| What is the worst error over all inputs in a range? | Embedded control, safety certification, libm authors | Sound static bounds: FPTaylor, Satire, Daisy, Gappa, Fluctuat, Rosa |
| Which operation in my 100,000-line program loses the bits? | Scientific computing, game physics, graphics | Dynamic shadow execution: Herbgrind, FPChecker, FPSanitizer |
| Is there a more accurate way to write this formula? | Library authors (math.js, Rust's `asinh`), anyone with a numerical bug | Rewriting: Herbie, Daisy's rewriter |
| Can I run this in float, half or BF16 instead of double? | HPC on GPUs whose FP64 throughput has stalled | Precision tuners: Precimonious, FPTuner, Daisy, PROMISE |
| What bound does this compiler transformation preserve? | Compiler writers, [[Translation Validation]] | Mostly open; type systems like Bean and NumFuzz are the start |

The last row is why this is a compilers topic. A compiler that knew error bounds could reassociate when it is harmless, refuse when it isn't, lower a variable to `float` when the bound allows, and pick an accurate library primitive when one exists. Today those decisions are made by flags (`-ffast-math`) and by hand.

## ***Foundations***
---
*Five ideas carry the rest: the standard rounding model, how error is measured (ulps, bits, forward and backward), why subtraction of nearly equal numbers is the usual culprit, the split between sound and sampled analysis, and the first-order Taylor bound that most sound tools compute.*

### The Rounding Model

IEEE 754 requires `+ - * /` and `sqrt` to be correctly rounded. That gives every operation a simple error model, used by every tool in this note:

$$
\mathrm{fl}(x \circ y) = (x \circ y)(1 + \delta) + \eta, \qquad |\delta| \le u, \quad |\eta| \le \eta_{\min}
$$

*In words: the computed result is the exact result times a factor within one unit roundoff of 1, plus a tiny absolute term that only matters for subnormal results.* For binary64, $u = 2^{-53} \approx 1.11 \times 10^{-16}$; FPTaylor uses $\eta_{\min} = 2^{-1075}$ for double precision ([FPTaylor](https://users.cs.utah.edu/docs/techreports/2015/pdf/UUCS-15-001.pdf)). Library functions like `exp` and `sin` get a larger $\delta$, taken from the library's documented accuracy, which is one reason [[Correctly Rounded Math Libraries]] make analysis easier.

### Measuring Error - Ulps, Bits and Forward vs Backward

| Measure | Definition | Used by |
|---|---|---|
| **Absolute error** | $\lvert \tilde{f} - f \rvert$ | FPTaylor, Satire, Daisy (default) |
| **Relative error** | $\lvert \tilde{f} - f \rvert / \lvert f \rvert$ | Most numerical analysis; undefined at $f = 0$ |
| **Ulps** | Number of floats between $\tilde{f}$ and the float nearest $f$ | libm accuracy tables |
| **Bits of error** | $\log_2(n + 1)$ where $n$ is the ulp distance | Herbie ([docs](https://fpbench.cs.washington.edu/doc/2.3/error.html)) |
| **Backward error** | Smallest input perturbation that makes the exact function produce $\tilde{f}$ | Numerical linear algebra; Bean |

Herbie's bits of error compress a huge range into 0 to 64: 0 bits is the correctly rounded answer, 1 bit means one ulp off, 64 bits means the answer is garbage (Herbie also charges a NaN the maximum). Its "percentage accuracy" is the average over sampled inputs ([Herbie docs](https://fpbench.cs.washington.edu/doc/2.3/error.html)).

**Backward error** flips the question. A program is backward stable if its output is the *exact* answer for *slightly perturbed inputs*: "exactly the right solution to nearly the right problem" ([Bean](https://arxiv.org/html/2501.14550v2)). Forward error is then roughly backward error times the problem's condition number, which separates "my algorithm is bad" from "my problem is sensitive".

### Cancellation and Conditioning

Most catastrophic error comes from subtracting two nearly equal numbers that each carry a little rounding error. The subtraction itself is exact (Sterbenz's lemma), but it exposes the earlier errors: if $\sqrt{x+1}$ and $\sqrt{x}$ agree in their first 15 digits, their difference has only the digits that were already noise.

The **relative condition number** measures how much a function amplifies relative input error:

$$
\kappa_f(x) = \left| \frac{x \, f'(x)}{f(x)} \right|
$$

*In words: if the input is off by a relative amount $\epsilon$, the output is off by about $\kappa \epsilon$.* For $f(x) = x - 1$ near $x = 1$, $\kappa$ blows up, so no formula can help with an inexact input. For $\sqrt{x+1} - \sqrt{x}$ the *function* is well conditioned ($\kappa \approx 1/2$ for large $x$); only the *formula* is bad. That distinction is exactly what Herbie exploits: if the problem is well conditioned, some rewrite usually exists.

### Sound Bounds vs Sampled Error

| | Sound (static) | Sampled (dynamic) |
|---|---|---|
| **Answer** | "Error is at most $B$ for every input in the box" | "Error was at most $e$ on the inputs we tried" |
| **Can be wrong by** | Overestimating (loose bound) | Underestimating (missed the bad input) |
| **Needs** | Input ranges; often small, loop-free code | Representative inputs; a high-precision oracle |
| **Scale** | Hundreds to ~270,000 operations (Satire) | Whole applications (Herbgrind: "hundreds of thousands of lines") |
| **Typical use** | Certification, tuning with guarantees | Finding bugs, guiding rewrites |

The [[Abstract Interpretation]] note covers the math sound tools build on. The two classic domains both struggle here. **Interval arithmetic** loses correlations: in $t/(t+1)$ it treats the two $t$'s as independent, so the bound on the quotient is far too wide. **Affine arithmetic** keeps linear correlations but approximates nonlinear operations, which is where much of the looseness in Fluctuat and Rosa comes from ([FPTaylor](https://users.cs.utah.edu/docs/techreports/2015/pdf/UUCS-15-001.pdf)).

### First-Order Error and the Taylor View

Treat each rounding $\delta_i$ as a variable. The computed result is a function $\tilde{f}(x, \delta_1, \dots, \delta_k)$ with $\tilde{f}(x, 0, \dots, 0) = f(x)$. Expanding in the $\delta$'s:

$$
\tilde{f}(x, \boldsymbol{\delta}) = f(x) + \sum_{i=1}^{k} \frac{\partial \tilde{f}}{\partial \delta_i}(x, \mathbf{0})\, \delta_i + R_2(x, \boldsymbol{\delta})
$$

so

$$
\lvert \tilde{f} - f \rvert \;\le\; u \cdot \max_{x \in I} \sum_{i=1}^{k} \left| \frac{\partial \tilde{f}}{\partial \delta_i}(x, \mathbf{0}) \right| \;+\; M_2
$$

*In words: each rounding contributes its size times how strongly the output depends on it; add those up, take the worst input in the range, and add a small second-order remainder $M_2$ that carries a factor of $u^2$.* FPTaylor, Satire, Daisy's optimization mode, FPTuner and ProbTaylor all start from this formula. They differ in how they compute the derivatives (symbolically, or by reverse-mode differentiation in Satire), how they maximize over $x$ (branch-and-bound, SMT, interval subdivision), and what they do with the result (prove a bound, tune precisions, or give a probabilistic threshold).

## ***How We Got Here***
---
*Rounding-error analysis began as hand proofs by numerical analysts in the 1960s. Tools arrived in the 2000s for certification, and from 2013 the programming-languages community added search, sampling and compiler infrastructure. The 2020s turned the tools toward scale, mixed precision and compilation.*

```mermaid
timeline
    title Floating-point error tools
    1960s : Wilkinson's backward error analysis by hand
    2000s : Gappa and Fluctuat certify bounds for embedded and libm code
    2013 : Precimonious tunes precision by search over LLVM types (SC)
    2014 : Rosa compiles real-valued specs to sound floating-point code
    2015 : Herbie rewrites for accuracy (PLDI) and FPTaylor bounds by symbolic Taylor (FM)
    2016 : FPBench and FPCore give tools a shared format
    2017 : FPTuner sound mixed precision by optimization (POPL)
    2018 : Daisy framework (TACAS), Herbgrind root causes (PLDI), Herbie plus Daisy (FM)
    2020 : Satire scales sound bounds past 200,000 operators (SC)
    2021 : Herbie learns precision and cost trade-offs (ARITH)
    2024 : Chassis and Herbie as a target-aware numerical compiler
    2025 : Bean types backward error (PLDI) and the cost of soundness study (OOPSLA)
    2026 : GrowLibm LLVM pass, ProbTaylor, Shel, Herbie 2.3, GitHub floating-point study
```

- **Hand analysis.** Wilkinson's backward error analysis (1960s) and Higham's textbook gave the framework every tool encodes: the $(1+\delta)$ model and the $\gamma_n = nu/(1-nu)$ constants that bound $n$ accumulated roundings. That notation is still being refined: an October 2026 paper proposes $\gamma_n = (1-u)^{-n} - 1$, which stays defined when $nu \ge 1$ and handles division ([Carson, Ma and Shao](https://arxiv.org/html/2610.35420)).
- **Certification tools (2000s).** Gappa (proofs about rounded expressions, used to certify libm code ([de Dinechin, Lauter and Melquiond](https://arxiv.org/abs/0801.0523)); see [[Correctly Rounded Math Libraries]]) and Fluctuat (abstract interpretation with affine forms) targeted avionics and math libraries. They needed expert hints or manual subdivision for tight bounds ([FPTaylor comparison](https://users.cs.utah.edu/docs/techreports/2015/pdf/UUCS-15-001.pdf)).
- **Precision tuning by search (2013).** Precimonious, from Berkeley with William Kahan and James Demmel among the authors, ran delta-debugging over variable types in LLVM bitcode and got speedups up to 41% on 9 of 12 programs, with the explicit caveat "No guarantees are made for other inputs" ([Precimonious, SC13](https://www.davidhbailey.com/dhbpapers/precimonious.pdf)).
- **Compiling reals (2014).** Darulova and Kuncak's Rosa (first presented as "Sound Compilation of Reals", POPL 2014) takes a Scala program over a `Real` type, a precondition giving input ranges and a postcondition giving the tolerable output error, and picks the first type from a user's list (fixed-point widths, single, double, double-double, quad-double) that provably meets it ([Towards a Compiler for Reals](https://arxiv.org/pdf/1410.0198)). Daisy later generalized the idea.
- **Herbie (2015).** Panchekha, Sanchez-Stern, Wilcox and Tatlock combined sampling against arbitrary precision with e-graph rewriting and input-range splitting, and fixed real bugs in math.js ([Herbie](https://fpbench.cs.washington.edu/pldi15-paper.pdf)). It is one of the first big e-graph applications ([[E-Graphs and Equality Saturation]]).
- **FPTaylor (2015).** Solovyev, Gopalakrishnan and colleagues at the University of Utah showed that symbolic Taylor forms plus global optimization beat interval and affine methods, and that the result could be checked in HOL Light ([tech report](https://users.cs.utah.edu/docs/techreports/2015/pdf/UUCS-15-001.pdf); journal version in [TOPLAS 2019](https://api.crossref.org/works/10.1145%2F3230733)).
- **A shared format (2016).** FPBench defined FPCore, an S-expression language for floating-point computations, and a benchmark suite, with exporters to C, JavaScript, Daisy, Gappa and FPTaylor input ([FPBench](https://github.com/FPBench/FPBench), [NSV 2016 paper](https://link.springer.com/10.1007/978-3-319-54292-8_6)). It is why these tools can be compared and chained.
- **Sound tuning and composition (2017 to 2018).** FPTuner turned mixed-precision choice into a quadratically constrained quadratic program over FPTaylor-style error terms, guaranteeing an error target across all inputs ([POPL 2017](https://popl17.sigplan.org/details/POPL-2017-papers/6/Rigorous-Floating-point-Mixed-Precision-Tuning)). Daisy and Herbie were chained so that Daisy checks Herbie's unsound improvements with a sound bound ([Becker et al., FM 2018](https://arxiv.org/pdf/1805.02436)).
- **Scale (2018 to 2020).** Herbgrind ran Herbie's analysis on binaries under Valgrind ([PLDI 2018](https://arxiv.org/pdf/1705.10416)); Satire made sound bounds incremental and abstracted, reaching 270,000-operator programs ([arXiv](https://arxiv.org/pdf/2004.11960), [SC 2020](https://dl.acm.org/doi/10.5555/3433701.3433768)).
- **Cost and targets (2021 onward).** Herbie began returning a Pareto curve of accuracy against cost instead of one most-accurate program; cost-aware search became the default in 2022, "only about twice as slow as accuracy-only Herbie" ([Panchekha, Aug 2022](https://pavpanchekha.com/blog/pherbie-default.html)). Chassis (2024) and Herbie's platforms made the target's operators and costs part of the input ([Chassis](https://arxiv.org/abs/2410.14025v3)).

## ***How It Works***
---
*Herbie and FPTaylor are the two designs to understand: one samples and rewrites, the other bounds and proves. Everything else is a variation on scale (Satire), precision choice (FPTuner, Daisy, Precimonious), whole programs (Herbgrind, FPChecker), types (Bean, NumFuzz), or a compiler around them (Chassis, GrowLibm).*

### The Tool Map

| Tool | Kind | Input | Output | Sound? |
|---|---|---|---|---|
| **Herbie** | Rewriter / numerical compiler | FPCore expression, input ranges | Pareto set of more accurate or faster programs | No (sampled) |
| **FPTaylor** | Static bound | Expression, input box | Absolute error bound, optional HOL Light certificate | Yes |
| **Satire** | Static bound at scale | Large straight-line program | Per-output error bounds | Yes (first-order) |
| **Daisy** | Analysis and optimization framework | Scala-like real program with ranges | Bounds, rewritten or mixed-precision C/Scala, fixed-point code | Yes |
| **Gappa, Fluctuat, Rosa** | Static bound | Expression or program | Bound; Gappa also a Coq proof | Yes |
| **FPTuner** | Sound precision tuner | Expression, error target | Precision per operation, casts inserted | Yes |
| **Precimonious** | Dynamic precision tuner | LLVM program, test inputs | Type configuration | No |
| **Herbgrind** | Dynamic root-cause analysis | x86 binary | Suspect expressions, handed to Herbie | No |
| **FPChecker** | Dynamic checker (Clang/LLVM) | C/C++ source, a run | NaN, infinity, cancellation and per-line error reports | No |
| **Bean, NumFuzz** | Type systems | Programs in their languages | Backward or forward error bound by typing | Yes |

### Herbie - Sample, Localize, Rewrite, Split

```mermaid
flowchart TD
    A[FPCore expression and input ranges] --> B[Sample inputs]
    B --> C[Ground truth at high precision with Rival]
    C --> D[Local error per operation]
    D --> E[Rewrite worst sites in an e-graph]
    D --> F[Series expansion near 0 and infinity]
    E --> G[Candidate programs]
    F --> G
    G --> H[Measure error and estimate cost]
    H --> I{Pareto-optimal?}
    I -- keep --> J[Regime inference: split input range]
    J --> K[Accuracy and speed trade-off curve]
    I -- drop --> L[Discard]
```

The original algorithm ([PLDI 2015](https://fpbench.cs.washington.edu/pldi15-paper.pdf)):

1. **Sample** 256 inputs uniformly over floating-point *bit patterns*, so tiny and huge magnitudes are as likely as values near 1.
2. **Compute ground truth** at enough precision that the answer is right. Herbie now uses its own interval library, Rival, which raises precision until the result interval is narrow enough, much like [[Correctly Rounded Math Libraries|Ziv's strategy]] in libm ([Reval](https://arxiv.org/html/2410.07468v1)).
3. **Localize error.** For each operation, evaluate its arguments exactly, then apply the operation in floating point and exactly. The difference is its *local error*; average it over the samples and focus on the worst sites.
4. **Rewrite** those sites using 126 real-number identities (commutativity, fraction arithmetic, difference of squares, log and exp rules) in an e-graph, then **expand series** around 0 and infinity for cases rewriting cannot fix, like $e^x - 1$ near 0.
5. **Infer regimes**: a dynamic program picks which candidate to use on which input interval, charging one bit per branch to avoid overfitting.

Its quadratic-formula example ends with three regimes: a rewritten form for $b < 0$ (to avoid cancellation), the textbook form in the middle, and a series form $-b/a + c/b$ for $b > 10^{127}$, where $b^2$ would overflow ([Herbie](https://fpbench.cs.washington.edu/pldi15-paper.pdf)).

### Measured - Bits of Error in sqrt(x+1) - sqrt(x)

To see Herbie's metric in action, the two formulas from the Problem section were evaluated in CPython 3.13 (IEEE binary64, `math.sqrt` is the hardware correctly rounded square root) on 8,000 inputs drawn uniformly over bit patterns of positive doubles below $10^{300}$, following Herbie's sampling. The reference was computed with Python's `decimal` at 1,300 digits and rounded to the nearest double; error is Herbie's $\log_2(n+1)$ with $n$ the ulp distance. Measured November 29, 2026.

| Input range | Samples | $\sqrt{x+1} - \sqrt{x}$ (avg bits) | $1/(\sqrt{x+1} + \sqrt{x})$ (avg bits) |
|---|---|---|---|
| $[0, 1)$ | 4,065 | 0.03 | 0.06 |
| $[1, 10^8)$ | 124 | 12.98 | 0.33 |
| $[10^8, 10^{16})$ | 100 | 38.14 | 0.44 |
| $[10^{16}, 10^{150})$ | 1,736 | 61.78 | 0.26 |
| $[10^{150}, 10^{300})$ | 1,975 | 61.33 | 0.26 |
| **All** | 8,000 | **29.24** (max 61.96) | **0.16** (max 2.0) |

Single points tell the same story:

| $x$ | Naive result | Rewritten result | Correct (rounded) | Naive bits | Rewritten bits |
|---|---|---|---|---|---|
| $10^{6}$ | `0.0004999998750463419` | `0.0004999998750000625` | `0.0004999998750000625` | 18.7 | 0.0 |
| $10^{12}$ | `5.00003807246685e-07` | `4.999999999998749e-07` | `4.99999999999875e-07` | 35.1 | 1.0 |
| $10^{15}$ | `1.862645149230957e-08` | `1.5811388300841893e-08` | `1.5811388300841893e-08` | 49.6 | 0.0 |
| $10^{17}$ | `0.0` | `1.5811388300841896e-09` | `1.5811388300841898e-09` | 62.0 | 1.0 |

Three things to read from this:

- **Half the samples are below 1**, because Herbie-style sampling over bit patterns gives every exponent equal weight. That is deliberate: a programmer's "typical" inputs are not the only ones that run.
- **On $[0, 1)$ the naive formula is very slightly better** (0.03 versus 0.06 bits). Regime inference exists for this, but a split would cost a bit, so the rewritten form wins everywhere.
- **The oracle itself is the hard part.** The first run of this script used 200 decimal digits. For $x$ above about $10^{200}$, `Decimal(x) + 1` silently rounded away the 1, the "exact" answer became 0, and the *correct* formula appeared to have 10.8 bits of average error. Nothing failed; the reference was just wrong. Fixed-precision references fail silently, which is why Herbie computes ground truth with an interval library that knows when its answer is not yet precise enough ([Reval](https://arxiv.org/html/2410.07468v1)).

### FPTaylor - Symbolic Taylor Expansions

FPTaylor computes the first-order formula from Foundations symbolically, then maximizes it over the input box with rigorous branch-and-bound on intervals ([FPTaylor](https://users.cs.utah.edu/docs/techreports/2015/pdf/UUCS-15-001.pdf)):

1. Replace each operation by its rounded model, $\mathrm{fl}(e) = e(1+\delta_i) + \eta_i$.
2. Differentiate the whole expression symbolically with respect to each $\delta_i$ at $\delta = 0$. These derivatives are ordinary real functions of the inputs, so no correlation is lost.
3. Bound the second-order remainder $M_2$ cheaply with interval arithmetic; it carries $u^2$, so it is usually negligible. A large $M_2$ is reported as a warning, often a sign of a near-zero denominator.
4. Maximize $\sum_i \lvert \partial \tilde f / \partial \delta_i \rvert$ over the inputs with a global optimizer (interval branch-and-bound by default; NLopt and Z3 are optional, the first fast but not rigorous).
5. Optionally emit a certificate that HOL Light checks, producing a theorem $\forall x \in I.\ \lvert \mathrm{fl}(f)(x) - f(x) \rvert \le e$. Building the certificates found a parenthesization bug in FPTaylor itself.

FPTaylor also uses an *improved rounding model*: the absolute error of rounding a value in a known range is at most half an ulp *of that range*, which can be much smaller than $u$ times a crude magnitude bound. Its bounds were 1.1 to 2.4 times the best known lower bounds on polynomial and rational benchmarks, and 1.3 to 3.5 times on transcendental ones.

### Measured - One Expression, Six Answers

FPTaylor's first microbenchmark is $f(t) = t/(t+1)$ for $t \in [0, 999]$ in double precision. Working the first-order formula by hand:

$$
\tilde f = \frac{t}{(t+1)(1+\delta_1)}(1+\delta_2), \qquad \frac{\partial \tilde f}{\partial \delta_1}\Big|_0 = -\frac{t}{t+1}, \qquad \frac{\partial \tilde f}{\partial \delta_2}\Big|_0 = \frac{t}{t+1}
$$

*In words: the addition's error and the division's error each pass through with weight $t/(t+1)$, which is below 1.* With the plain model, the bound is $2u \cdot \frac{999}{1000} \approx 2.218 \times 10^{-16}$. The improved model tightens the division term: the quotient lies in $[0, 1)$, where half an ulp is at most $2^{-54}$, so the bound becomes roughly $2^{-53} + 2^{-54} \approx 1.665 \times 10^{-16}$, consistent with FPTaylor's published figure.

Against that, a sampled search (200,000 uniform random $t$, error measured against `decimal` at 1,300 digits, same machine and date as above):

| Method | Result for $t/(t+1)$, $t \in [0, 999]$ | Kind |
|---|---|---|
| Random sampling (this note) | $1.647 \times 10^{-16}$ largest error found, at $t \approx 255.93$ | Lower bound on the true worst case |
| FPTaylor | $1.663 \times 10^{-16}$ | Sound upper bound |
| First-order, plain model (hand, this note) | $2.218 \times 10^{-16}$ | Sound to first order |
| Gappa | $5.695 \times 10^{-14}$ | Sound |
| Fluctuat | $5.667 \times 10^{-11}$ | Sound |
| Rosa | $2.217 \times 10^{-10}$ | Sound |

Tool figures from [FPTaylor](https://users.cs.utah.edu/docs/techreports/2015/pdf/UUCS-15-001.pdf). The true worst case lies between the first two rows, so FPTaylor is within about 1% of optimal here, while the tools that track ranges with intervals or affine forms lose two to six orders of magnitude, mostly because they cannot see that the numerator and denominator move together. On harder benchmarks FPTaylor is not always best: on `carbonGas`, Gappa with hints ($6.00 \times 10^{-9}$) and Fluctuat with subdivision ($8.88 \times 10^{-9}$) beat FPTaylor's $9.99 \times 10^{-9}$, at the price of manual effort.

### Satire - Scaling Sound Bounds

FPTaylor's symbolic derivatives grow with every path through the expression; on a 442-operator 1D heat stencil it needed about 8 hours just to build the Taylor form and its optimizer then failed. Satire (Das, Briggs, Gopalakrishnan, Krishnamoorthy, Panchekha) restructured the same first-order analysis ([Satire](https://arxiv.org/pdf/2004.11960)):

- **Reverse-mode differentiation.** A forward pass records each operation's local error; a backward pass computes each node's "path strength" to the output, as automatic differentiation does, instead of copying error expressions down every path.
- **Abstraction.** Chosen cut points are replaced by fresh variables whose ranges and errors are bounded first, so each optimizer query stays small. A cost function based on depth, operator count and fan-out picks the cuts.
- **Results.** The same 1D heat stencil took about 2.1 seconds. Satire bounded a 1,024-point FFT (about 43,000 operators) at about $1.1 \times 10^{-12}$ against a $4.98 \times 10^{-12}$ analytical bound from prior work, and a 270,000-operator 2D heat stencil in about 5 hours. On FPTaylor's own small benchmarks it was tighter on more than half, about 4.5 times faster on average, and usually within the same order of magnitude.
- **Cost of abstraction.** Each cut forgets correlations across it, which hurts in cancellation-heavy code such as FDTD stencils, and the analysis is first-order only.

### Daisy and Rosa - A Compiler for Reals

Daisy (Darulova et al., TACAS 2018) treats the *real-valued* program as the specification and floating-point or fixed-point code as the compilation target ([Daisy](https://people.mpi-sws.org/~eva/papers/tacas18_daisy_toolpaper.pdf)):

- **Range analysis**: intervals, affine arithmetic, or SMT-refined intervals (Z3 or dReal).
- **Error analysis**: a dataflow analysis parametric in the range domain, or an FPTaylor-style optimization over the Taylor form; interval subdivision to tighten either.
- **Optimization**: a genetic-programming rewriter that searches for equivalent forms with smaller bounds, and mixed-precision assignment.
- **Code generation** to C or Scala, including fixed-point code with the bit shifts written out. At 32 bits, fixed-point was often more accurate than `float`.

Daisy also serves as a *checker* for unsound tools. Chaining Herbie into Daisy on 105 FPBench benchmarks: Daisy verified that Herbie's output was no less accurate on 37 of the 48 it could analyze, but Herbie's rewrites made the sound bound *looser* on 11. Combined, the two cut the bound on average by 12.79x, against 10.14x for Herbie alone and 1.2x for Daisy's rewriter alone ([Becker et al.](https://arxiv.org/pdf/1805.02436)). A tighter bound proves a better guarantee, not necessarily a smaller real error.

### Mixed-Precision Tuning

The question is: which variables or operations can drop from `double` to `float` (or BF16, or E5M2) while the output still meets an error target? Two schools:

| | Dynamic (search) | Sound (optimization) |
|---|---|---|
| **Examples** | Precimonious (SC13), PROMISE with custom formats (2026), FPChecker-guided tuning | FPTuner (POPL 2017), Daisy, Herbie's precision mode |
| **How** | Lower types, run test inputs, keep configurations that pass (delta debugging) | Express error as a function of per-operation precision, solve for the cheapest assignment that provably meets the target |
| **Strength** | Whole programs, loops, real speedups | Guarantee for every input in range |
| **Weakness** | No guarantee off the test set | Small straight-line code; conservative under tight targets |

The OOPSLA 2025 head-to-head on FPBench found that dynamic tools are not consistently faster, that sound tools with regime inference match or beat them on small straight-line programs, and that standalone sound tools are overly conservative, while dynamic tools "can exceed the maximum allowed error by up to 9 orders of magnitude" ([Isychev and Lohar](https://2025.splashcon.org/details/OOPSLA/159/Cost-of-Soundness-in-Mixed-Precision-Tuning)). Precimonious's own verification found configurations for NAS `ep` and `cg` often failed on new input classes at tight thresholds ([Precimonious](https://www.davidhbailey.com/dhbpapers/precimonious.pdf)).

Low-precision hardware is why this matters now. Laguna's July 2026 training slides list FP16/BF16 tensor throughput rising from 1,979 TFLOPS (H100) to 4,000 (Rubin) while FP64 goes from 34 to 33 ([ATPESC 2026](https://extremecomputingtraining.anl.gov/sites/atpesc/files/2026-07/compiler-MP.pdf)). A 2026 extension of the PROMISE tuner to custom exponent and significand widths found, averaged over Rodinia kernels and LU factorization, that 43% of variables fit in 32 bits or less and 28% in 16 bits or less, concluding that "FP64 is systematically over-provisioned" for the accuracies tested ([Chen, Hilaire and Jézéquel](https://arxiv.org/html/2606.08339v1)). The GPU side of this, using low precision and recovering accuracy, is in [[Mixed-Precision Iterative Refinement and HPL-MxP]] and [[Low-Precision Formats - FP8, FP4 and MX]].

### Dynamic Tools on Whole Programs

Sound tools stop at a few hundred thousand operations of straight-line code. For whole programs, the practical approach is **shadow execution**: run every floating-point operation a second time in high precision and compare.

- **Herbgrind** (PLDI 2018) shadows every value in a Valgrind tool with 1,000-bit MPFR numbers, computes each operation's local error, and tracks which operations *influence* an output, a branch or a float-to-int conversion, so it only reports error that matters. It then anti-unifies the concrete computations into a symbolic expression and hands it to Herbie. It found a division by zero in Polybench's Gram-Schmidt (fixed in 4.2.0) and a cancellation in a GROMACS dihedral-angle routine that later GROMACS versions fixed similarly. Cost: a 574x slowdown on FPBench ([Herbgrind](https://arxiv.org/pdf/1705.10416)).
- **FPChecker** instruments C/C++ through Clang and LLVM to report NaNs, infinities and cancellation; version 0.6 adds per-source-line absolute and relative error for FP32 programs from a higher-precision shadow ([ATPESC 2026](https://extremecomputingtraining.anl.gov/sites/atpesc/files/2026-07/compiler-MP.pdf)). It is the floating-point analogue of a [[Sanitizers|sanitizer]].
- **Stochastic arithmetic** (Verificarlo, Verrou, CADNA) perturbs roundings randomly and runs the program several times; the spread of results estimates how many digits are significant ([ATPESC 2026](https://extremecomputingtraining.anl.gov/sites/atpesc/files/2026-07/compiler-MP.pdf)). This is related to, but not the same as, the hardware [[Stochastic Rounding on GPUs|stochastic rounding]] used in training.

A classic Herbgrind case shows why dynamic tools catch bugs static ones miss: a PID controller loop adds 0.2 to `t` fifty times and tests `t < 10.0`. After fifty additions `t` is about $3.5 \times 10^{-15}$ below 10, so the loop runs 51 times. The fix counts integers and computes `t` from them.

### Type Systems for Rounding Error

A different line asks whether error bounds can be *compositional*, so a compiler could check them like types instead of re-solving a global optimization:

- **NumFuzz** (Kellison and Hsu) adapts the Fuzz sensitivity type system: graded comonadic types track how much a function amplifies input distance, and a graded monad tracks local rounding error, measured with Olver's relative precision $\mathrm{RP}(\tilde x, x) = \lvert \ln(\tilde x / x) \rvert$. Inference is linear in program size and handled a 128 by 128 matrix multiply of over 4 million operations ([dissertation](https://arxiv.org/pdf/2501.14598)).
- **Bean** (PLDI 2025) types *backward* error. Each linear variable carries a grade bounding the perturbation the program may push onto it; addition charges $\varepsilon$ per operand and multiplication $\varepsilon/2$, with $\varepsilon = u/(1-u)$. A 2-element dot product types with $3\varepsilon/2$ on each input. Its soundness theorem says a well-typed program's floating-point result equals the exact result on inputs perturbed within the grades. Linearity is the limitation: it rejects $x \cdot y + y$ because $y$ is reused, and it has no square root ([Bean](https://arxiv.org/html/2501.14550v2)).
- **Shel and eggshel** (April 2026) relax Bean's definition so that backward error lenses compose without non-expansiveness, admit square root and logarithm, and allow correlated reuse; eggshel searches for a proof with [[E-Graphs and Equality Saturation|egglog]]. It bounds $x + x \cdot y$ with $\varepsilon$ on each input and a Cholesky entry $\ell_{22}$ with $2\varepsilon$ on $a_{11}$ and $3\varepsilon$ on $a_{21}$ and $a_{22}$ ([Zielinski and Hsu](https://arxiv.org/pdf/2604.15633)).

### Getting Into Compilers

The research tools all take a single expression in FPCore and return a better one. A compiler needs the reverse: find expressions in real code, decide which rewrite is worth it *on this target*, and emit it. Three pieces now exist.

**Herbie as a target-aware compiler.** Its authors reframed it as compiling real-valued math to floating-point code tuned for a target. A *platform* lists the available operators, their implementations and costs (for example AVX intrinsics priced by Skylake latencies, or Python, which has no FMA and whose math functions vary less in speed than C's, so transcendental calls are penalized less). Herbie rewrites in a real-valued IR (SpecIR), lowers tiles to implemented operators (ImplIR), and uses typed extraction so it never produces a mixed-precision expression the platform can't run ([UW PLSE, May 2024](https://uwplse.org/2024/05/09/Herbie-Numerical-Compiler.html)). Chassis carried this to nine targets (instruction sets, libraries and languages) with a cost-opportunity heuristic and instruction selection, reporting 3.5x better accuracy-performance trade-offs than Clang and up to 2.0x better than Herbie ([Saiki et al.](https://arxiv.org/abs/2410.14025v3)). This is [[Instruction Selection]] with accuracy as a second cost.

**Library learning.** GrowLibm (2026) mines Herbie's search for primitives that would help a whole workload if an expert implemented them accurately, such as `log1pmd`, `invgud` and `pow1ms`. With those implemented, Herbie reached fixed-accuracy kernel speedups of about 1.6x on PROJ, 2x on CoolProp and 2.2x on Basilisk. A prototype **LLVM pass** found 26 replacement sites across five PROJ projections: two became both faster (by up to 5.1%) and more accurate, two traded 3.9% and 6.5% slowdowns for accuracy ([GrowLibm](https://arxiv.org/html/2603.24812)). It is a numerical [[Superoptimization|superoptimizer]] feeding a libm, a natural partner to [[Correctly Rounded Math Libraries]].

**Shared IR.** FPCore is the de facto interchange: FPBench exports it to C, JavaScript and the input languages of Daisy, Gappa and FPTaylor ([FPBench](https://github.com/FPBench/FPBench)). A compiler pass that emitted FPCore for hot expressions could reach every tool in this note.

## ***Where It Is Now***
---
*As of November 29, 2026: the tools are mature research systems with a shared format, Herbie has become a multi-target numerical compiler, 2026 papers push probabilistic and compositional bounds, and the first compiler-pass prototypes exist. GCC and LLVM still ship no accuracy analysis, and the benchmark suite everyone uses has been shown to be unrepresentative.*

| Area | State (dated) |
|---|---|
| **Herbie** | 2.3 is the current release on the project site (checked Nov 29, 2026). Search now explores all candidates in parallel; Rival 3, its real-arithmetic engine, was ported to Rust; platforms can load operators from external libraries, with new Python and Julia platforms; the egglog backend gives better results than egg but is "still significantly slower". About 7% faster than 2.2 with about 9% better output, and the release notes say coding agents, mostly Codex, wrote most of the new code ([2.3 notes](https://fpbench.cs.washington.edu/doc/2.3/release-notes.html)). |
| **Compiler integration** | GrowLibm's LLVM pass on PROJ is a research prototype (2026, OOPSLA artifact) ([paper](https://arxiv.org/html/2603.24812)). FPChecker, the LLVM-based tool in Laguna's 2026 training material, detects and measures error rather than repairing it ([ATPESC, Jul 2026](https://extremecomputingtraining.anl.gov/sites/atpesc/files/2026-07/compiler-MP.pdf)). No mainstream compiler uses error bounds to decide fast-math or precision. |
| **Probabilistic bounds** | ProbTaylor (May 2026) applies Markov's inequality to higher moments of FPTaylor's first-order form, giving thresholds that hold with chosen confidence (such as 99%) for input distributions. It reports thresholds "significantly tighter" than FPTaylor's worst case on moderate ranges and speedups of 18x to over 3,500x against the earlier PAF tool ([Tao et al.](https://arxiv.org/pdf/2605.04232)). The GPU side is the $\sqrt{n}$ probabilistic analysis in [[Stochastic Rounding on GPUs]]. |
| **Compositional bounds** | Bean (PLDI 2025) and Shel/eggshel (Apr 2026) for backward error; NumFuzz for forward error. Prototypes, first-order languages. |
| **Agents in the loop** | Laguna's LULESH case study had an AI agent (GPT 5.4) instrument the code with FPChecker and propose precision configurations with about an hour of human guidance; the best gave a 6.28% to 10.91% figure-of-merit speedup with final-energy relative error around $10^{-7}$ ([ATPESC 2026](https://extremecomputingtraining.anl.gov/sites/atpesc/files/2026-07/compiler-MP.pdf)). |
| **Benchmarks** | An OOPSLA 2026 study of 447,209 GitHub projects (about 10 million floating-point functions) found 62 to 64% of projects use floating point, mostly in a few files. FPBench has far fewer conditionals than real code and overrepresents transcendental functions: only about 1.5% of its functions combine a loop, a conditional and a call, against 26% of C functions in the wild. Extracted real benchmarks have a median of 30 lines versus 3 for FPBench ([Gilot, Wrigstad and Darulova](https://malyzajko.github.io/papers/oopsla2026.pdf)). |
| **Numerical analysis** | New error notation and modular, trackable bounds for block LU and triangular solves, including compensated and Ozaki-style accurate products (Oct 2026) ([Carson, Ma and Shao](https://arxiv.org/html/2610.35420)). |

## ***Trade-offs & Open Problems***
---
*Every tool picks two of: sound, tight, and scalable. Real code has loops, branches, calls and libraries, which the sound tools barely handle. And the step from "better expression" to "compiler pass that changes my program" needs a story about trust that doesn't exist yet.*

- **Sound, tight or scalable.** FPTaylor is sound and tight but small; Satire scales by abstraction and loses correlations; dynamic tools scale to whole binaries and guarantee nothing. The 9-orders-of-magnitude overshoot from dynamic tuners ([OOPSLA 2025](https://2025.splashcon.org/details/OOPSLA/159/Cost-of-Soundness-in-Mixed-Precision-Tuning)) is the price of skipping proof; the conservatism of standalone sound tuners is the price of proof.
- **Loops, branches and modularity.** Bounds for loops need invariants or unrolling (Satire handled 70 Lorenz iterations by abstraction, FPTaylor timed out beyond 10). Branches whose condition flips under rounding make the real and float programs take different paths. The GitHub study's point is that real floating-point code is "typically modular, with most function bodies containing multiple calls to others", so tools need interprocedural summaries ([Gilot et al.](https://malyzajko.github.io/papers/oopsla2026.pdf)); the type-system work is one route.
- **Input ranges are the hidden spec.** Every static bound is relative to a box the user supplies. Wrong ranges give a valid proof of the wrong thing, and Satire notes optimizers converge poorly on ranges that straddle zero.
- **First order only.** Nearly all tools bound $M_2$ crudely or ignore it. That is fine when errors are small and fails exactly where error is large.
- **Library functions.** Tools need an error bound for `exp`, `sin` and `pow`, and the right one depends on the libm the program links ([[Correctly Rounded Math Libraries]]); GPU device math is looser still.
- **The oracle problem.** Sampling tools are only as good as their reference. The measurement in this note silently produced wrong "exact" values with 200 digits. Adaptive interval evaluation (Rival, Reval) fixes this at a cost.
- **Trusting the rewrite.** Herbie's output is better *on average over samples*. Becker et al. found its rewrites loosened the sound bound on 11 of 48 benchmarks, and a rewrite that is more accurate on average can still change behavior the programmer relied on. A compiler pass would need either a sound checker (Daisy-style) or [[Translation Validation]] over reals, which does not exist in production.
- **Interaction with fast-math.** A compiler that rewrites for accuracy and one that reassociates for speed are pulling the same expression in opposite directions, and fast-math rewrites ([[Floating-Point Semantics]]) can undo an accuracy fix. No compiler yet carries "this expression was arranged for accuracy, don't touch it" except by disabling flags.
- **Benchmarks shape the field.** FPBench reflects "what existing tools can handle rather than how developers write code" ([Gilot et al.](https://malyzajko.github.io/papers/oopsla2026.pdf)); the 2026 dataset of real functions is the obvious next benchmark.
- **Agents.** Coding agents now write most of Herbie's code and drive tuning on LULESH. They make whole-program tuning cheaper to attempt, but a tolerance-checked result found by an agent has the same weakness as any dynamic tuner, and the same incentive problems as [[Reward Hacking in Code Benchmarks|benchmark-checked code]].

## ***Resources***
---
*Primary papers for each tool, the documentation and blog posts for current status, and the 2026 work.*

**Rewriting and numerical compilation**
- [Automatically Improving Accuracy for Floating Point Expressions](https://fpbench.cs.washington.edu/pldi15-paper.pdf): Panchekha, Sanchez-Stern, Wilcox and Tatlock, PLDI 2015 (Herbie).
- [The Herbie project](https://fpbench.cs.washington.edu), [Herbie 2.3 release notes](https://fpbench.cs.washington.edu/doc/2.3/release-notes.html), [What is Error?](https://fpbench.cs.washington.edu/doc/2.3/error.html).
- [Herbie, the Numerical Compiler](https://uwplse.org/2024/05/09/Herbie-Numerical-Compiler.html): UW PLSE blog, May 2024; platforms, SpecIR and ImplIR.
- [Cost-aware Herbie by default](https://pavpanchekha.com/blog/pherbie-default.html): Pavel Panchekha, August 2022.
- [Target-Aware Implementation of Real Expressions](https://arxiv.org/abs/2410.14025v3): Saiki et al., 2024 (Chassis).
- [Numerical Superoptimization for Library Learning](https://arxiv.org/html/2603.24812): Regehr, Briles, Tatlock and Panchekha, 2026 (GrowLibm and the LLVM pass).
- [Fast Real Evaluation Through Sound Mixed-Precision Tuning](https://arxiv.org/html/2410.07468v1): Yadrov and Panchekha, 2024 (Reval, built on Rival).

**Sound bounds**
- [Rigorous Estimation of Floating-Point Round-off Errors with Symbolic Taylor Expansions](https://users.cs.utah.edu/docs/techreports/2015/pdf/UUCS-15-001.pdf): Solovyev et al., 2015 tech report (FPTaylor); [TOPLAS 2019 version](https://api.crossref.org/works/10.1145%2F3230733).
- [An Abstraction-guided Approach to Scalable and Rigorous Floating-Point Error Analysis](https://arxiv.org/pdf/2004.11960): Das et al. (Satire); [SC 2020](https://dl.acm.org/doi/10.5555/3433701.3433768).
- [Daisy: Framework for Analysis and Optimization of Numerical Programs](https://people.mpi-sws.org/~eva/papers/tacas18_daisy_toolpaper.pdf): Darulova et al., TACAS 2018.
- [Towards a Compiler for Reals](https://arxiv.org/pdf/1410.0198): Darulova and Kuncak (Rosa).
- [Combining Tools for Optimization and Analysis of Floating-Point Computations](https://arxiv.org/pdf/1805.02436): Becker, Panchekha, Darulova and Tatlock, FM 2018.
- [Probabilistic Floating-Point Round-Off Analysis via Concentration Inequalities](https://arxiv.org/pdf/2605.04232): Tao, Chen, Fu and Jeannin, May 2026 (ProbTaylor).

**Precision tuning**
- [Precimonious: Tuning Assistant for Floating-Point Precision](https://www.davidhbailey.com/dhbpapers/precimonious.pdf): Rubio-González et al., SC13.
- [Rigorous Floating-point Mixed-Precision Tuning](https://popl17.sigplan.org/details/POPL-2017-papers/6/Rigorous-Floating-point-Mixed-Precision-Tuning): Chiang et al., POPL 2017 (FPTuner).
- [Cost of Soundness in Mixed-Precision Tuning](https://2025.splashcon.org/details/OOPSLA/159/Cost-of-Soundness-in-Mixed-Precision-Tuning): Isychev and Lohar, OOPSLA 2025.
- [Floating-point autotuning with customized precisions](https://arxiv.org/html/2606.08339v1): Chen, Hilaire and Jézéquel, 2026 (PROMISE).
- [Compiler Tools for Mixed-Precision Tuning](https://extremecomputingtraining.anl.gov/sites/atpesc/files/2026-07/compiler-MP.pdf): Ignacio Laguna, ATPESC, July 30, 2026 (FPChecker 0.6 and the tool landscape).

**Dynamic analysis**
- [Finding Root Causes of Floating Point Error](https://arxiv.org/pdf/1705.10416): Sanchez-Stern et al., PLDI 2018 (Herbgrind).

**Types and theory**
- [Bean: A Language for Backward Error Analysis](https://arxiv.org/html/2501.14550v2): Kellison, Zielinski, Bindel and Hsu, PLDI 2025.
- [Type-Based Approaches to Rounding Error Analysis](https://arxiv.org/pdf/2501.14598): Kellison's dissertation (NumFuzz and Bean).
- [Synthesizing Backward Error Bounds](https://arxiv.org/pdf/2604.15633): Zielinski and Hsu, April 2026 (Shel, eggshel).
- [A framework for trackable and modular rounding error analysis](https://arxiv.org/html/2610.35420): Carson, Ma and Shao, October 2026.

**Benchmarks and community**
- [FPBench](https://github.com/FPBench/FPBench) and [Toward a Standard Benchmark Format and Suite for Floating-Point Analysis](https://link.springer.com/10.1007/978-3-319-54292-8_6) (NSV 2016).
- [Floating-Point Usage on GitHub](https://malyzajko.github.io/papers/oopsla2026.pdf): Gilot, Wrigstad and Darulova, OOPSLA 2026.
- [FPTalks](https://fptalks.org/): the community's talk series.

**Measurements in this note** were made on CPython 3.13 (IEEE binary64) on November 29, 2026, with Python's `decimal` module at 1,300 digits as the reference. The code is short enough to rerun: sample doubles by random bit patterns, evaluate both formulas, round the decimal reference to the nearest double, and take $\log_2$ of one plus the ulp distance.

## ***Related Notes***
---
*Where floating-point semantics are defined, the search and verification machinery these tools reuse, and the GPU and ML notes where low precision makes error analysis urgent.*

- [[Floating-Point Semantics]] — IEEE 754, fast-math and what compilers may change; this note is about how wrong the result is, that one about which bits are allowed.
- [[Correctly Rounded Math Libraries]] — The per-call error bounds these tools assume for `exp` and `sin`, and Ziv's strategy, which Rival mirrors.
- [[E-Graphs and Equality Saturation]] — Herbie's rewrite engine, egglog as its newer backend, and eggshel's proof search.
- [[Superoptimization]] — GrowLibm treats Herbie as a numerical superoptimizer.
- [[Abstract Interpretation]] — Interval and affine domains, and why they lose correlations.
- [[Instruction Selection]] — Chassis and Herbie platforms pick target operators with accuracy as a second cost.
- [[Sanitizers]] — FPChecker and FPSanitizer as the floating-point analogue of ASan and UBSan.
- [[Translation Validation]] — Checking a rewrite for every input, which over reals with rounding is still open.
- [[Compiler Testing and Fuzzing]] — Tolerances as weak oracles; sound bounds are a better one.
- [[LLVM]] — Where FPChecker, Precimonious and GrowLibm's prototype pass live.
- [[Dependent and Refinement Types]] — Bean and NumFuzz put quantitative bounds into types.
- [[Program Synthesis]] — Herbie's search is synthesis of an accurate program from a real-valued spec.
- [[Determinism in ML Compilers]] — Reduction order, the other way compilers change numerical results.
- [[LLM-Written Kernels]] — Tolerance-checked generated code, where error analysis would set the tolerance.
- [[Reward Hacking in Code Benchmarks]] — Why test-accepted numerical changes need a stronger check.
- [[Correctness Checking for Generated Kernels]] — Tolerances that scale with rounding-error bounds for GPU kernels.
- [[Stochastic Rounding on GPUs]] — Probabilistic $\sqrt{n}$ error bounds, the GPU counterpart of ProbTaylor.
- [[Mixed-Precision Iterative Refinement and HPL-MxP]] — Recovering double accuracy from low-precision factorizations.
- [[Low-Precision Formats - FP8, FP4 and MX]] — The formats precision tuners now target.
- [[Reproducible Floating-Point Summation]] — Making sums order-independent, a different fix for the same rounding.
- [[Floating-Point Decision Procedures]] — The other question: whether two float expressions are exactly equal, not how far off they are.
