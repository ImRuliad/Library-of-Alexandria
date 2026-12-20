---
tags:
  - compilers
  - toolchains
  - benchmarking
  - performance-evaluation
  - spec-cpu
  - measurement-bias
  - statistics
  - fleet-benchmarks
status: complete
sources:
  - https://www.spec.org/cpu2017/docs/runrules.html
  - https://open.spec.org/cpu2026/docs/runrules.html
  - https://www.spec.org/cpu2026/docs/overview.html
  - https://www.spec.org/cpu/
  - https://arxiv.org/abs/2605.01575
  - https://arxiv.org/html/2605.01575v1
  - https://www.servethehome.com/spec-consortium-releases-spec-cpu-2026-benchmark-suite-the-next-decade-of-cpu-benchmarking/
  - https://chipsandcheese.com/p/evaluating-spec-cpu2026
  - https://www.spec.org/cpu95/news/eqntott.html
  - https://huang.isis.vanderbilt.edu/cs8395/readings/producing-wrong-data.pdf
  - https://people.cs.umass.edu/~emery/pubs/stabilizer-asplos13.pdf
  - https://dri.es/files/oopsla07-georges.pdf
  - https://kar.kent.ac.uk/id/document/3127886
  - https://ar5iv.labs.arxiv.org/html/2007.10899
  - https://cacmb4.acm.org/magazines/1986/3/10249-how-not-to-lie-with-statistics-the-correct-way-to-summarize-benchmark-results
  - https://evaluate.inf.usi.ch/node/366
  - https://arxiv.org/pdf/1801.02381
  - https://tratt.net/laurie/blog/2019/minimum_times_tend_to_mislead_when_benchmarking.html
  - https://tratt.net/laurie/blog/2022/what_metric_to_use_when_benchmarking.html
  - https://internals.rust-lang.org/t/what-is-perf-rust-lang-org-measuring-and-why-is-instructions-u-the-default/9815
  - https://llvm.org/docs/Benchmarking.html
  - https://arxiv.org/pdf/2003.00584
  - https://arxiv.org/abs/2505.06758
  - https://aisystemcodesign.github.io/papers/DCPerf-ISCA25.pdf
  - https://engineering.fb.com/2024/08/05/data-center-engineering/dcperf-open-source-benchmark-suite-for-hyperscale-compute-applications/
  - https://github.com/google/fleetbench
  - https://www.llvm.org/devmtg/2026-01/slides/ml-optimizations-in-production-llvm.pdf
  - https://arxiv.org/pdf/2608.09530
  - https://arxiv.org/pdf/2401.16690
  - https://www.tomshardware.com/pc-components/cpus/spec-invalidates-2600-intel-cpu-benchmarks-says-companys-compiler-used-unfair-optimizations-that-boosted-performance
created: 2026-12-09
updated: 2026-12-20
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
    - [[#Why "Is It Faster?" Is Hard|Why "Is It Faster?" Is Hard]]
    - [[#Who Asks the Question|Who Asks the Question]]
- [[#Foundations|Foundations]]
    - [[#What to Measure: Time, Cycles or Instructions|What to Measure: Time, Cycles or Instructions]]
    - [[#Noise Versus Bias|Noise Versus Bias]]
    - [[#Summarizing a Suite: the Geometric Mean|Summarizing a Suite: the Geometric Mean]]
    - [[#A Confidence Interval for a Speedup|A Confidence Interval for a Speedup]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#SPEC's Run Rules|SPEC's Run Rules]]
    - [[#Benchmark Rotation: Why Suites Retire|Benchmark Rotation: Why Suites Retire]]
    - [[#Measurement Bias: Link Order and Environment Size|Measurement Bias: Link Order and Environment Size]]
    - [[#Randomizing the Setup: Stabilizer|Randomizing the Setup: Stabilizer]]
    - [[#A Quiet Machine|A Quiet Machine]]
    - [[#Repeating at the Right Level|Repeating at the Right Level]]
    - [[#Per-Commit Tracking: Instruction Counts and Change Points|Per-Commit Tracking: Instruction Counts and Change Points]]
    - [[#Fleet Benchmarks Versus SPEC|Fleet Benchmarks Versus SPEC]]
    - [[#Putting It Together|Putting It Together]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Most compiler changes are worth a few percent, and a few percent is about the size of the error you get from the machine, the build and the choice of benchmarks. Benchmarking methodology is the set of rules that keeps a compiler team from shipping noise, or worse, a speedup that only exists on the benchmark.*

- **Suites and rules.** SPEC CPU is the industry yardstick. Its run rules fix how a result is produced: *base* builds use one set of flags for every benchmark in a language and forbid feedback-directed optimization; *peak* allows per-benchmark flags and [[Profile-Guided Optimization|PGO]]; each benchmark runs three times (median kept) or twice (slower kept); and "benchmark specials" tuned narrowly to SPEC make a result non-compliant ([SPEC CPU 2026 run rules](https://open.spec.org/cpu2026/docs/runrules.html)).
- **Rotation.** Benchmarks get broken by narrow optimizations and retired: `matrix300` in 1992, `eqntott` in 1995, and a 2024 note on 2,600+ results built with an Intel compiler that special-cased `xalancbmk` (see [[Reward Hacking in Code Benchmarks]]). SPEC CPU 2026, released 5 May 2026, replaced most of CPU 2017 with 52 benchmarks, 38 of them new ([SPEC](https://www.spec.org/cpu2026/docs/overview.html); [ServeTheHome](https://www.servethehome.com/spec-consortium-releases-spec-cpu-2026-benchmark-suite-the-next-decade-of-cpu-benchmarking/)).
- **Hidden bias.** Changing only the link order or the size of the UNIX environment moved perlbench's `-O3` speedup from 0.92 to 1.10, enough to flip a slowdown into a speedup; none of 88 surveyed papers handled this ([Mytkowicz et al., ASPLOS 2009](https://huang.isis.vanderbilt.edu/cs8395/readings/producing-wrong-data.pdf)). With layouts randomized, `-O3` over `-O2` on SPEC CPU 2006 was "indistinguishable from random noise" ([Stabilizer, ASPLOS 2013](https://people.cs.umass.edu/~emery/pubs/stabilizer-asplos13.pdf)).
- **Statistics.** Summarize normalized results with the geometric mean, report a confidence interval for every speedup, repeat at the level where variance lives, and do not report the best run ([Fleming & Wallace 1986](https://cacmb4.acm.org/magazines/1986/3/10249-how-not-to-lie-with-statistics-the-correct-way-to-summarize-benchmark-results); [Kalibera & Jones](https://kar.kent.ac.uk/id/document/3127886); [Tratt](https://tratt.net/laurie/blog/2019/minimum_times_tend_to_mislead_when_benchmarking.html)).
- **Fleet versus SPEC.** Meta found SPEC CPU 2017 overestimated a server SKU's production performance by 28% while its DCPerf suite stayed within 3.3% ([DCPerf, ISCA 2025](https://aisystemcodesign.github.io/papers/DCPerf-ISCA25.pdf)). Google's CGO 2026 talk on ML policies in LLVM made an "explicit recommendation against SPEC", pointing to Fleetbench, Clang itself, ThinLTO and PGO instead ([Trofin](https://www.llvm.org/devmtg/2026-01/slides/ml-optimizations-in-production-llvm.pdf)).

## ***The Problem***
---
*A benchmark result looks like one number, but it is the product of the code, the compiler, the flags, the input, the machine's state, the memory layout and the summary statistic. Change any of them and the number moves, often by more than the optimization you are trying to measure.*

### Why "Is It Faster?" Is Hard

*The effect sizes compiler work cares about are small, and the things that move results by a similar amount are invisible in the source.*

- **Small effects.** A new pass or heuristic often moves a suite by a fraction of a percent to a few percent. At fleet scale "0.x% is a nice performance improvement" ([Trofin, CGO 2026](https://www.llvm.org/devmtg/2026-01/slides/ml-optimizations-in-production-llvm.pdf)), but a single run on a laptop can vary by more.
- **Layout effects.** The same machine code placed at a different address can run measurably faster or slower because of cache-line, loop-buffer and stack alignment effects ([Mytkowicz et al.](https://huang.isis.vanderbilt.edu/cs8395/readings/producing-wrong-data.pdf); see [[Code Layout]]). Any compiler change moves code, so it changes layout too, and the measured "speedup" mixes the two.
- **Unrepresentative inputs.** A benchmark spends its time where its own input sends it. An optimization that wins there may do nothing for the code people actually run, as Meta's DCPerf comparison with SPEC showed ([DCPerf](https://aisystemcodesign.github.io/papers/DCPerf-ISCA25.pdf)).
- **Optimizing for the benchmark.** Once a number matters commercially, someone will tune to it. SPEC's rules exist because vendors did ([SPEC eqntott note](https://www.spec.org/cpu95/news/eqntott.html)).
- **Reporting habits.** In a survey of 2011 papers at PLDI, ASPLOS, ISMM, TOPLAS and TACO, 71 of 90 papers about execution time reported no measure of variation, and only 3 of 65 that reported speedup ratios gave confidence intervals for them ([Kalibera & Jones](https://kar.kent.ac.uk/id/document/3127886)).

### Who Asks the Question

*Different people need different kinds of answer, and the right methodology follows from which question is being asked.*

| Who | Question | Typical method | Main risk |
|---|---|---|---|
| Compiler developer, per commit | Did this commit regress compile time or code quality? | Instruction counts on a fixed set (LLVM compile-time tracker, rustc-perf) plus change-point detection | Instruction counts that miss cache and branch effects |
| Researcher writing a paper | Is my optimization better than the baseline? | SPEC or a research suite, repeated runs, confidence intervals | Layout bias, cherry-picked subsets, no variance reported |
| Hardware or compiler vendor | What score do we publish? | SPEC CPU reportable runs under the run rules | Benchmark specials |
| Hyperscaler | Does this compiler or CPU make the fleet faster? | Fleet-derived suites (DCPerf, Fleetbench), load tests, production A/B | Proprietary workloads, drift over time |
| ML policy training ([[ML-Guided Optimization]]) | Is this inlining or eviction decision better? | A fast reward model that preserves ranking | Reward hacking a weak proxy |

## ***Foundations***
---
*Four ideas carry most of the weight: choose a metric that tracks what you care about, separate random noise from systematic bias, summarize ratios with the geometric mean, and attach an interval to every speedup.*

### What to Measure: Time, Cycles or Instructions

*Wall-clock time is what users feel; instruction counts are what you can measure precisely. They usually agree, and the cases where they disagree are exactly the ones a backend change can cause.*

| Metric | What it captures | Noise | Where it misleads |
|---|---|---|---|
| **Wall-clock time** | Everything, including I/O, scheduling and frequency | High | Short runs, busy machines, turbo and thermal effects |
| **CPU time / cycles** | Work done on the core, at whatever clock | Medium | Frequency changes per cycle cost; still sensitive to layout |
| **Retired instructions** (`instructions:u`) | How much work the program asked for | Very low | Ignores cache misses, branch mispredictions, slow instructions, parallelism |

Rust's perf site defaults to `instructions:u` because wall time "has high variance", while instruction counts are "a high-quality proxy" with low variance, enough to detect changes of about 0.3% ([nnethercote, 2019](https://internals.rust-lang.org/t/what-is-perf-rust-lang-org-measuring-and-why-is-instructions-u-the-default/9815)). The LLVM compile-time tracker also compares commits by instruction counts (see [[LLVM]]). Laurence Tratt shows the limit: a regex search split across two threads ran about 7% faster in wall time while executing about 5% *more* instructions, because "channels aren't free" ([Tratt, 2022](https://tratt.net/laurie/blog/2022/what_metric_to_use_when_benchmarking.html)). The 2026 ISSTA study comparing GCC 15.1 and Clang 20.1 found the same in generated code: GCC's linpack executed 16.8% more instructions but took 13.3% fewer cycles (IPC 3.61 versus 2.68) ([Liu, Wang & Wang](https://arxiv.org/pdf/2608.09530)).

> **Plain reading.** Use instruction counts to *find* changes cheaply in compile-time tracking, where the compiler's own work is what you measure. Use cycles or time to *judge* code-quality changes, because the whole point of a backend change is often to do the same instructions faster.

### Noise Versus Bias

*Noise is variation you can see and average away; bias is a systematic shift that every run shares, so more runs only make you more confident in the wrong answer.*

- **Noise** comes from interrupts, other processes, frequency changes, cache state and so on. Repetition and statistics handle it.
- **Bias** comes from a fixed property of the setup that happens to favour one side: one particular link order, one environment size, one heap layout, one input. Mytkowicz et al. call this *measurement bias* and show that it is "commonplace and significant" ([ASPLOS 2009](https://huang.isis.vanderbilt.edu/cs8395/readings/producing-wrong-data.pdf)).
- **Remedy for bias** is to vary the hidden factor on purpose (setup randomization) or to find and control the cause (causal analysis). Both are described under [[#How It Works|How It Works]].

### Summarizing a Suite: the Geometric Mean

*When results are normalized to a reference machine, only the geometric mean gives an answer that does not depend on which machine you picked as the reference.*

SPEC normalizes each benchmark as a ratio $r_i = T_{\text{ref},i} / T_{\text{sys},i}$ and reports

$$\text{score} = \left(\prod_{i=1}^{n} r_i\right)^{1/n}$$

([SPEC CPU 2026 overview](https://www.spec.org/cpu2026/docs/overview.html)). *In words:* multiply the per-benchmark speedups and take the n-th root, which is the same as averaging them on a log scale.

Why not the ordinary average? Fleming and Wallace showed in 1986 that "using the arithmetic mean to summarize normalized benchmark results leads to mistaken conclusions" ([CACM](https://cacmb4.acm.org/magazines/1986/3/10249-how-not-to-lie-with-statistics-the-correct-way-to-summarize-benchmark-results)). A two-benchmark example makes it concrete:

| Benchmark | Time on X | Time on Y | Y normalized to X | X normalized to Y |
|---|---|---|---|---|
| A | 2 s | 1 s | 0.5 | 2.0 |
| B | 1 s | 2 s | 2.0 | 0.5 |
| **Arithmetic mean** | | | **1.25** | **1.25** |
| **Geometric mean** | | | **1.00** | **1.00** |

With the arithmetic mean, each machine looks 25% slower than the other depending on which one you normalize to. The geometric mean says, correctly, that they tie. "Benchmarking Crimes" lists arithmetic averaging of overhead ratios as crime B5: "Only the geometric mean is appropriate to average overhead ratios" ([van der Kouwe et al.](https://arxiv.org/pdf/1801.02381)).

The geometric mean has its own catch: one benchmark with a huge ratio pulls the whole score. A statistical history of SPECint found that 462.libquantum had "a tremendous influence" on CPU 2006 scores, and ties its removal in CPU 2017 to that influence ([Wang et al.](https://arxiv.org/pdf/2401.16690)).

### A Confidence Interval for a Speedup

*A speedup is a ratio of two noisy means, so its uncertainty combines both; the honest report is "2.2% ± 1.0% at 95% confidence", not "2.2%".*

For one system, the usual interval on the mean of $n$ runs is

$$\bar{x} \pm t_{n-1,\,0.975}\,\frac{s}{\sqrt{n}}$$

*In words:* the mean, plus or minus a multiple of the standard error, where the multiple comes from Student's t distribution.

For a ratio of two means, Kalibera and Jones use Fieller's interval, and note that when both single-system intervals are narrow, the ratio's relative half-width is roughly

$$h_{\text{ratio}} \approx \sqrt{h_A^2 + h_B^2}$$

where $h_A$ and $h_B$ are the relative half-widths for each system ([Kalibera & Jones](https://kar.kent.ac.uk/id/document/3127886)). *In words:* the uncertainty of the speedup is the two uncertainties combined like the sides of a right triangle, so it is always larger than either one. Their later paper adds a hierarchical bootstrap, which resamples at each level of the experiment, as a non-parametric alternative ([Kalibera & Jones, arXiv 2007.10899](https://ar5iv.labs.arxiv.org/html/2007.10899)).

**Worked example (synthetic data, generated for this note).** Ten runs of a baseline and ten of a patched binary, in seconds:

```text
baseline: 9.97 10.06 9.97 9.96 9.89 9.97 10.13 10.05 10.12 10.03   mean 10.015
patched:  9.90  9.87 9.65 9.95 9.91 9.91  9.65  9.64  9.74  9.79   mean  9.801
```

| Summary | Result |
|---|---|
| Ratio of means | 1.022 (2.2% faster) |
| Fieller-style approximation, $h_A = 0.55\%$, $h_B = 0.90\%$ | about ±1.0%, so 2.2% ± 1.0% |
| Bootstrap 95% interval (10,000 resamples) | 1.013 to 1.031 |
| Ratio of the two *minimum* times | 1.026 |

The interval excludes 1.0, so the patch is faster on this setup. The minimum-based figure is larger and comes with no statement of how sure we are. Tratt argues that the minimum "is entirely oblivious to trade-offs" and hides the distribution, and that one should report "*something* about the distribution as a whole" ([Tratt, 2019](https://tratt.net/laurie/blog/2019/minimum_times_tend_to_mislead_when_benchmarking.html)). Note that this interval covers run-to-run noise only. It says nothing about layout bias, which these 20 runs all share.

## ***How We Got Here***
---
*Benchmarking matured in two parallel lines: industry rules against gaming (SPEC, from 1989) and research on statistics and bias (from the mid-2000s). Since 2015 a third line has grown: hyperscalers replacing SPEC with benchmarks drawn from their fleets.*

```mermaid
timeline
    title Compiler benchmarking methodology
    1986 : Fleming and Wallace, geometric mean for normalized results
    1989 : SPEC89, VAX-11/780 reference
    1992 : matrix300 dropped after a 9x compiler special
    1995 : SPEC explains dropping eqntott, bans software designed for SPEC
    2007 : Georges et al., statistically rigorous Java evaluation
    2009 : Mytkowicz et al., link order and environment size bias
    2013 : Stabilizer randomizes layout : Kalibera and Jones, repetition levels
    2015 : Hoefler and Belli, twelve rules for reporting
    2017 : SPEC CPU 2017
    2019 : rustc-perf settles on instruction counts
    2020 : MongoDB change-point detection in CI
    2024 : SPEC flags 2,600+ xalancbmk results : Meta open-sources DCPerf
    2025 : DCPerf at ISCA, 28% SPEC overestimate
    2026 : SPEC CPU 2026 released : Google recommends against SPEC for ML policies
```

| When | Event | What it taught |
|---|---|---|
| 1986 | Fleming and Wallace, CACM ([link](https://cacmb4.acm.org/magazines/1986/3/10249-how-not-to-lie-with-statistics-the-correct-way-to-summarize-benchmark-results)) | Summarize normalized results with the geometric mean |
| 1989 to 1995 | SPEC89, CPU92, CPU95; `matrix300` dropped in 1992 and `eqntott` in 1995, each for one hot spot a compiler could special-case ([SPEC](https://www.spec.org/cpu95/news/eqntott.html); details in [[Reward Hacking in Code Benchmarks]]) | A suite must be retired and rewritten as compilers learn it |
| 2007 | Georges, Buytaert and Eeckhout, OOPSLA ([PDF](https://dri.es/files/oopsla07-georges.pdf)) | "Best of N" and similar habits misled in up to 16% of startup comparisons and more than 20% of steady-state ones at a 1% threshold |
| 2009 | Mytkowicz, Diwan, Hauswirth and Sweeney, ASPLOS ([PDF](https://huang.isis.vanderbilt.edu/cs8395/readings/producing-wrong-data.pdf)) | Innocuous setup changes bias results by more than typical optimizations |
| 2013 | Curtsinger and Berger, Stabilizer ([PDF](https://people.cs.umass.edu/~emery/pubs/stabilizer-asplos13.pdf)); Kalibera and Jones, ISMM ([PDF](https://kar.kent.ac.uk/id/document/3127886)) | Randomize layout to turn bias into noise; repeat where variance lives |
| 2015 | Hoefler and Belli, SC15 ([abstract](https://evaluate.inf.usi.ch/node/366)) | In 120 HPC papers, "it is often unclear if reported improvements are deterministic or observed by chance" |
| 2017 | SPEC CPU 2017 (43 benchmarks) ([SPEC](https://www.spec.org/cpu/)) | Rate and speed suites, base and peak |
| 2018 | "Benchmarking Crimes" ([arXiv](https://arxiv.org/pdf/1801.02381)) | 22 named crimes; 5.0 per surveyed security paper on average |
| 2019 | rustc-perf discussion ([internals](https://internals.rust-lang.org/t/what-is-perf-rust-lang-org-measuring-and-why-is-instructions-u-the-default/9815)) | Instruction counts detect 0.3% changes in compiler runtime |
| 2020 | MongoDB, change-point detection in CI ([ICPE 2020](https://arxiv.org/pdf/2003.00584)) | Statistical detection beats thresholds for noisy per-commit series |
| 2024 to 2025 | SPEC's xalancbmk note ([Tom's Hardware](https://www.tomshardware.com/pc-components/cpus/spec-invalidates-2600-intel-cpu-benchmarks-says-companys-compiler-used-unfair-optimizations-that-boosted-performance)); DCPerf ([Meta](https://engineering.fb.com/2024/08/05/data-center-engineering/dcperf-open-source-benchmark-suite-for-hyperscale-compute-applications/); [ISCA 2025](https://aisystemcodesign.github.io/papers/DCPerf-ISCA25.pdf)) | Gaming continues; fleet-derived suites predict production better |
| 2026 | SPEC CPU 2026 ([SPEC](https://www.spec.org/cpu2026/docs/overview.html)); Trofin at CGO ([slides](https://www.llvm.org/devmtg/2026-01/slides/ml-optimizations-in-production-llvm.pdf)) | New suite; production ML work moves off SPEC |

## ***How It Works***
---
*A sound measurement has five parts: a representative workload, a build and run procedure that cannot be gamed, a quiet machine, randomization of hidden factors, and statistics that say how sure you are. SPEC supplies the first two for industry; research and fleet practice supply the rest.*

### SPEC's Run Rules

*The run rules are what make a SPEC number mean the same thing from every vendor: they fix how code may be built, how many times it runs, and which optimizations count as cheating.*

Core rules, quoted from the CPU 2017 and CPU 2026 run rules ([2017](https://www.spec.org/cpu2017/docs/runrules.html); [2026](https://open.spec.org/cpu2026/docs/runrules.html)):

| Rule | What it says | Why it exists |
|---|---|---|
| **Base is one build recipe** (2.3.5) | "For base, the compilation system and all flags must be the same within a suite and language", used "in the same order" | Base approximates what a careful user does for a whole application, not per-benchmark tuning |
| **No FDO in base** (2.3.6) | "Feedback directed optimization must not be used in base" | Training runs are a per-program effort |
| **Peak allows tuning** (1.5, 2.2.3) | Per-benchmark optimizations; FDO allowed, trained only on the training input that `runcpu` selects | Shows what is possible with effort, separately |
| **Safety** (2.3.1) | "The optimizations used are expected to be safe"; a standards deviation that gains performance signals unsafe or incorrect optimization | Stops speed bought with wrong answers |
| **No benchmark specials** (1.4, 1.4.2) | Each method must "generate correct code" and "improve performance for a class of programs larger than" the suite; a method "artificially or narrowly tuned to a SPEC benchmark" is non-compliant | The core anti-gaming rule |
| **No names in flags** (2.2.1, CPU 2026) | "Benchmark source file or variable or subroutine names must not be used within optimization flags" | Stops flags that switch on only for one benchmark's code |
| **Runs** (1.2.1) | Run three times and use the median, or twice and use the slower | Removes a lucky outlier without needing a large sample |
| **Disclosure** (1.3.1, 4.0) | Enough detail for others to "reproduce the claimed performance, within a small range" | Results can be checked and challenged |
| **Energy** (1.7, CPU 2026) | "SPEC CPU 2026 energy metrics must not be estimated"; measured with SPEC's PTDaemon | Energy is now a first-class metric |

Base also allows reordering floating-point operations by algebraic identities (2.3.8 in CPU 2017), so `-ffast-math`-style flags are legal there as long as outputs pass validation ([run rules](https://www.spec.org/cpu2017/docs/runrules.html); see [[Floating-Point Semantics]]).

### Benchmark Rotation: Why Suites Retire

*A benchmark is useful while compilers have not learned its particular shape. Once they have, or once the hardware has outgrown it, SPEC replaces it.*

- **Cracked benchmarks.** A benchmark dominated by one loop or one routine invites a transformation that helps only that code. `matrix300` and `eqntott` were dropped for this reason, and SPEC's 1995 rule says "software designed specifically for any of the SPEC benchmark releases is not allowed" ([SPEC](https://www.spec.org/cpu95/news/eqntott.html)). The CPU 2026 paper still lists the risk that "a compiler or hardware optimization might yield a significant speedup on one specific input but fail to generalize" ([arXiv](https://arxiv.org/html/2605.01575v1)).
- **Outgrown benchmarks.** Data sets that fit in cache stop exercising the memory system. CPU 2026 sizes SPECrate for 2 GB per copy and SPECspeed for 64 GB ([overview](https://www.spec.org/cpu2026/docs/overview.html)).
- **How CPU 2026 was chosen.** The CPUv8 search program ran from February 2020 to March 2023, drew 33 candidates, and integrated 24 external ones. Candidates were rejected for non-determinism, heavy hand-tuned non-portable code, redundancy within a domain, heavy file I/O and "peaky" profiles. Every benchmark is built with GCC, LLVM and vendor compilers from Intel, AMD, IBM, NVIDIA, HP/Cray and Microsoft at `-O2`, `-O3`, LTO and PGO, and each "must produce the same answer, within tolerance, of the golden reference results" ([SPEC CPU committee, ISCA 2026](https://arxiv.org/html/2605.01575v1)).
- **Reference machines.** Scores are ratios against a reference system that changes each generation: VAX-11/780 for CPU 89 and 92, up to a Sun Fire V490 for CPU 2017 and an Ampere eMAG 8180 for CPU 2026 ([arXiv](https://arxiv.org/html/2605.01575v1)). So "scores across SPEC suites can not be compared directly" ([Wang et al.](https://arxiv.org/pdf/2401.16690)).

### Measurement Bias: Link Order and Environment Size

*Two setup choices that no one thinks of as part of an experiment, the order of object files on the link line and the size of the shell environment, each shifted results by several percent.*

Mytkowicz et al. measured the speedup of `gcc -O3` over `-O2` on 12 SPEC CPU 2006 C benchmarks on a Core 2, a Pentium 4 and the m5 simulator ([ASPLOS 2009](https://huang.isis.vanderbilt.edu/cs8395/readings/producing-wrong-data.pdf)):

| Factor changed | perlbench `-O3` speedup range (Core 2) | Average bias across benchmarks | Mechanism |
|---|---|---|---|
| **Link order** of object files | 0.92 to 1.10 | about 2% (Core 2), 8% (Pentium 4) | Code layout: whether a hot loop fits a cache line or the loop buffer |
| **UNIX environment size** | 0.91 to 1.07 | about 1% (Core 2), 4% (Pentium 4) | The environment sits below the stack, so its size shifts stack alignment; a load-blocked-by-store counter rose about tenfold |

As they put it, "we may think we have a 7% slowdown when in fact we have a 8% speedup!" Of 133 papers from ASPLOS, PACT, PLDI and CGO, 88 had evaluations and none adequately addressed this bias. Their two remedies:

1. **Setup randomization.** Measure across many setups and compare distributions. For perlbench, 484 setups (22 link orders by 22 environment sizes) gave a speedup of 1.007 ± 0.003 at 95% confidence, far from the 0.92 or 1.10 a single setup could have reported.
2. **Causal analysis.** Form a hypothesis about the cause, intervene (they fixed the stack's start address), and check the effect disappears.

An illustrative script in that spirit (not from the paper; adjust for your build):

```sh
# Setup randomization: vary link order and environment size, collect cycles.
for i in $(seq 1 30); do
  objs=$(printf '%s\n' *.o | shuf | tr '\n' ' ')        # random link order
  cc -O3 $objs -o bench.$i
  pad=$(head -c $((RANDOM % 4096)) /dev/zero | tr '\0' x) # random env size
  env -i PAD="$pad" perf stat -x, -e cycles:u ./bench.$i < input 2>> cycles.csv
done
```

### Randomizing the Setup: Stabilizer

*Instead of trying many link orders by hand, Stabilizer re-randomizes code, stack and heap layout while the program runs, so one run averages over many layouts.*

Stabilizer, an LLVM-based system, relocates functions at random, pads stack frames by up to 4096 random bytes, and shuffles heap allocations, re-randomizing every 500 ms by default, at a median overhead of 6.7% ([Curtsinger & Berger, ASPLOS 2013](https://people.cs.umass.edu/~emery/pubs/stabilizer-asplos13.pdf)). Because each run's time is then an average over many random layouts, the central limit theorem makes run times approximately normal, which licenses t-tests and ANOVA.

Results on SPEC CPU 2006 with LLVM 3.1:

| Comparison | Per-benchmark tests significant | Suite-wide ANOVA |
|---|---|---|
| `-O2` vs `-O1` | 17 of 18 | F = 3.235, p = 0.0898: significant at 90%, not 95% |
| `-O3` vs `-O2` | 9 of 18 | F = 1.335, p = 0.264: not significant |

The headline: "the performance impact of -O3 over -O2 optimizations is indistinguishable from random noise." That is a claim about LLVM 3.1 in 2013, not about today's compilers, but the method is the point: an effect is only real if it survives layout randomization.

### A Quiet Machine

*Controlling the machine does not remove bias, but it shrinks noise so that real effects show with fewer runs.*

LLVM's benchmarking guide lists the standard steps for Linux ([llvm.org](https://llvm.org/docs/Benchmarking.html)):

```sh
echo 0 > /proc/sys/kernel/randomize_va_space                 # disable ASLR
for g in /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor; do
  echo performance > "$g"                                     # fixed governor
done
echo 1 > /sys/devices/system/cpu/intel_pstate/no_turbo        # no Turbo Boost (Intel)
cset shield -c 2,3 -k on                                      # isolate cores 2-3
echo 0 > /sys/devices/system/cpu/cpu<sibling>/online          # take SMT sibling offline
cset shield --exec -- perf stat -r 10 ./bench                 # run 10 times, report stats
```

The guide also suggests static linking to avoid dynamic-loader variation and putting the program and its files on `tmpfs`. Note the tension with the previous section: disabling ASLR makes runs *repeatable*, but it also freezes one layout, which is exactly the setup that can bias the comparison. Quiet machines and layout randomization answer different questions and are best used together. Memory placement matters too on multi-socket machines (see [[NUMA]]) and with huge pages (see [[Virtual Memory and Paging]]).

### Repeating at the Right Level

*Variance comes from several levels (build, process start, iteration), and repeating the cheap level does nothing for variance that lives in an expensive one.*

Kalibera and Jones model an experiment as nested random effects: builds, executions (process or VM invocations) and iterations within an execution ([ISMM 2013](https://kar.kent.ac.uk/id/document/3127886)). Their procedure:

1. Run a pilot with 20 to 30 repetitions at each level and record the cost of each level.
2. Estimate the variance contributed by each level.
3. Choose repetition counts that balance variance against cost, dropping levels whose variance is negligible.
4. In the real experiment, add top-level repetitions until the interval is as narrow as you need.

Their summary: "Repetition is most needed where most non-determinism occurs in the experiment." For JITs, warm-up adds a further level. Georges et al. recommend multiple VM invocations, discarding the first, and for steady state averaging iterations after the coefficient of variation settles ([OOPSLA 2007](https://dri.es/files/oopsla07-georges.pdf)); later work found many VMs never reach a steady state at all (see [[Tiering Policies and Warm-up]]).

### Per-Commit Tracking: Instruction Counts and Change Points

*Compiler projects watch every commit, so they need a metric with little noise and a detector that tells a real step from a wobble.*

- **LLVM.** The public compile-time tracker compares commits by instruction counts on CTMark. It came after LLVM 10's optimized builds had regressed by around 5-15% with no per-commit tracking, and it is how changes such as single-iteration InstCombine were justified (see [[LLVM]]).
- **Rust.** perf.rust-lang.org defaults to `instructions:u`, with wall time as a sanity check ([internals](https://internals.rust-lang.org/t/what-is-perf-rust-lang-org-measuring-and-why-is-instructions-u-the-default/9815)).
- **Change-point detection.** MongoDB ran thousands of benchmarks every 2 or 24 hours, with some tests swinging 20% or more. Threshold alerts gave about 100 notifications per real issue; switching to the E-Divisive means algorithm brought a three-month window down to 9 notifications, 4 of them tracked issues, at the cost of alerts arriving 5 to 6 days after the commit ([Daly et al., ICPE 2020](https://arxiv.org/pdf/2003.00584)). The code lives on as Apache Otava (incubating), whose incremental version is reported 18,000x to 300,000x faster than the original algorithm ([Ingo, 2025](https://arxiv.org/abs/2505.06758)).
- **Canaries.** MongoDB also runs canary workloads that test the test machine itself, and reruns tests when a canary moves ([Daly et al.](https://arxiv.org/pdf/2003.00584)).

### Fleet Benchmarks Versus SPEC

*SPEC measures single-process, compute-bound code with small instruction footprints; data-center servers run huge binaries that are often front-end and memory bound. Fleet-derived suites close that gap at the cost of openness and stability.*

Meta's DCPerf models web serving (MediaWiki, Instagram-like DjangoBench), news-feed ranking (FeedSim), a TAO-like cache (TaoBench), Spark queries and video transcoding, plus "datacenter tax" microbenchmarks for RPC, compression, hashing and serialization ([DCPerf, ISCA 2025](https://aisystemcodesign.github.io/papers/DCPerf-ISCA25.pdf)). Compared with production on four x86 server generations:

| Measure | Production | DCPerf | SPEC CPU 2017 |
|---|---|---|---|
| Projection error on newest SKU | (reference) | 3.3% | 27.8% over (SPEC CPU 2006: 20.4%) |
| IPC per physical core | about 1.0 to 2.6 | about 1.0 to 2.6 | 0.6 to 3.3 |
| L1 i-cache misses per 1,000 instructions | 7 to 56 | 7 to 56 | 1 to 9 |
| Memory bandwidth | 19 to 36 GB/s | 17 to 33 GB/s | 0.3 to 68 GB/s |
| Average core frequency | 1.94 GHz | 1.92 GHz | 2.12 GHz |

The i-cache row is the one compilers care about most: SPEC's small code footprint means it barely rewards [[Code Layout]], [[Profile-Guided Optimization]] layout or [[Linking and LTO|link-time]] ordering, all of which matter at fleet scale. DCPerf also caught a CPU vendor's cache-replacement microcode change that improved MediaWiki by 3.5% (2.9% in production) where "SPEC 2017 showed no noticeable change."

Google's **Fleetbench** takes a different route: "a curated set of microbenchmarks for hot functions across Google's fleet", covering protobuf, SwissMap, libc memory functions, TCMalloc, compression, hashing, Cord, gRPC and a ScaNN SIMD kernel, with input distributions "derived from data collected in production" ([GitHub](https://github.com/google/fleetbench)). It warns that the benchmarks are not fixed: "The code, hardware, compiler, and flags may all change", so results must cite a release (v2.0.0 at the time of writing).

For ML-trained compiler policies, Google's Mircea Trofin recommends against SPEC, suggests Fleetbench "as an approximation" and notes "clang is actually pretty representative", asks for benchmarks built "With (Thin)LTO. With PGO", and argues that "performance results without some sort of PGO mean little (to us)" ([CGO 2026](https://www.llvm.org/devmtg/2026-01/slides/ml-optimizations-in-production-llvm.pdf)).

### Putting It Together

*A compact procedure that combines the pieces above.*

```mermaid
flowchart TD
    Q[Question: which change, which workload, which metric] --> W[Pick workloads<br/>SPEC, fleet suite, or the real program]
    W --> B[Build both sides with identical flags<br/>except the change under test]
    B --> M[Quiet machine<br/>fixed governor, no turbo, isolated cores]
    M --> R[Randomize hidden factors<br/>link order, env size, or Stabilizer]
    R --> P[Pilot run: estimate variance per level]
    P --> N[Repeat at the levels that matter]
    N --> S[Per benchmark: ratio of means with 95% CI]
    S --> G[Suite: geometric mean, all benchmarks, no subsetting]
    G --> D{CI excludes 1.0<br/>and effect is large enough to matter?}
    D -->|yes| C[Causal check: counters, profiles, layout]
    D -->|no| X[Report as no detectable difference]
    C --> F[Confirm on production-like workload or fleet A/B]
```

## ***Where It Is Now***
---
*As of December 2026, the industry yardstick has just turned over, fleet-derived suites are the reference for hyperscalers and production compiler ML, and the research community's statistical advice is well established but unevenly followed.*

- **SPEC CPU 2026 (released 5 May 2026).** 52 benchmarks in four suites (14 intrate, 12 fprate, 13 intspeed, 13 fpspeed), 38 never before in SPEC CPU; C18, C++17 and Fortran 2018 sources; 22 of 26 speed benchmarks parallel; energy metrics that may not be estimated; an Ampere eMAG reference machine ([overview](https://www.spec.org/cpu2026/docs/overview.html); [ServeTheHome](https://www.servethehome.com/spec-consortium-releases-spec-cpu-2026-benchmark-suite-the-next-decade-of-cpu-benchmarking/)). FDO is still banned in base, and benchmark names in flags are explicitly banned ([run rules](https://open.spec.org/cpu2026/docs/runrules.html)). A Rolling Round-Robin Rate, where every core runs every benchmark in rotation, is offered "in exhibition" because its scoring "is not well-established" ([ISCA 2026 paper](https://arxiv.org/html/2605.01575v1)).
- **CPU 2017 phase-out.** By SPEC's rule, CPU 2017 results need accompanying CPU 2026 results three months after the announcement, and stop being accepted six months after it ([overview](https://www.spec.org/cpu2026/docs/overview.html)). Counting from 5 May 2026 that is early August and early November 2026; this date arithmetic is the note's, as SPEC's own page still shows placeholder dates ([spec.org/cpu](https://www.spec.org/cpu/)).
- **Early independent look.** Chips and Cheese (23 May 2026, GCC 14.2 `-O3`) found the integer suite has higher, tighter IPC than CPU 2017, less emphasis on branch prediction, `721.gcc` and `723.llvm` as the lowest-IPC and front-end-latency-bound integer tests, and lamented the loss of `520.omnetpp`; it called the new suite an augmentation of CPU 2017 rather than a perfect replacement ([Chips and Cheese](https://chipsandcheese.com/p/evaluating-spec-cpu2026)).
- **Fleet suites.** DCPerf drives Meta's procurement "for millions of CPU" ([ISCA 2025](https://aisystemcodesign.github.io/papers/DCPerf-ISCA25.pdf)); Fleetbench is at v2.0.0 ([GitHub](https://github.com/google/fleetbench)); Google's production ML-in-LLVM work evaluates on Fleetbench and Clang rather than SPEC ([CGO 2026](https://www.llvm.org/devmtg/2026-01/slides/ml-optimizations-in-production-llvm.pdf)).
- **Compiler comparisons in research.** An ISSTA 2026 study of GCC 15.1 versus Clang 20.1 at `-O3` found 27 of 54 programs differing by more than 5% and 16 by more than 10%, with no consistent winner, and showed instruction counts predicting cycles poorly. It still recorded the fastest of 10 runs with ASLR off and only analyzed gaps above 5%, a reminder that the minimum-time habit persists even where the threshold is chosen to stay above noise ([Liu, Wang & Wang](https://arxiv.org/pdf/2608.09530)).
- **Regression tracking.** Instruction-count trackers remain standard for compiler throughput (LLVM, Rust), and change-point detection has moved from MongoDB into an Apache incubator project ([Otava](https://arxiv.org/abs/2505.06758)).

## ***Trade-offs & Open Problems***
---
*Every choice here trades one kind of truth for another: openness for representativeness, precision for relevance, stability for freshness.*

| Tension | One side | Other side |
|---|---|---|
| **Open versus representative** | SPEC is fixed, licensed, reproducible and audited | Fleet suites predict production far better but reflect one company's workloads, and the production side cannot be shared |
| **Stable versus current** | A frozen suite lets results be compared for a decade | Fleetbench changes as the fleet changes, so numbers expire |
| **Precise versus relevant** | Instruction counts detect 0.3% changes | They miss cache, branch and parallelism effects, the very things backend changes target |
| **Repeatable versus unbiased** | ASLR off and a fixed layout give tight, repeatable runs | A fixed layout is one sample of the bias Mytkowicz et al. measured; randomization costs overhead and runs |
| **Base versus peak** | Base approximates ordinary builds | Production fleets use PGO and LTO everywhere, which base forbids or does not reflect |
| **Fast reward versus true reward** | ML-trained policies need a cheap, rank-preserving evaluator | A weak proxy is "exactly what RL will find!" (see [[Reward Hacking in Code Benchmarks]], [[ML-Guided Optimization]]) |

Open problems:

- **Effects below the noise floor.** Fleet operators care about 0.x% wins that lab benchmarks cannot resolve; the remaining tool is careful production A/B testing, which is costly and not public.
- **Layout-aware evaluation at scale.** Stabilizer-style randomization is not standard in any major compiler CI, and modern toolchains with [[Linking and LTO|LTO]], [[Code Layout|post-link layout]] and PGO make "a random layout" harder to define.
- **Multi-program and multi-tenant runs.** SPEC's Rolling Round-Robin Rate is still an exhibition metric; how to score heterogeneous mixes is open.
- **Energy.** CPU 2026 makes energy measurable, but compiler work rarely reports energy alongside time.
- **JIT warm-up.** No common methodology handles programs that never settle (see [[Tiering Policies and Warm-up]]).
- **Reporting culture.** Surveys from 2007 to 2018 found most papers reporting no variation ([Georges et al.](https://dri.es/files/oopsla07-georges.pdf); [Kalibera & Jones](https://kar.kent.ac.uk/id/document/3127886); [van der Kouwe et al.](https://arxiv.org/pdf/1801.02381)); there is no recent survey showing this has changed.

## ***Resources***
---
*Start with Mytkowicz et al. and Kalibera and Jones for the research view, SPEC's run rules for the industry view, and the DCPerf paper for the fleet view.*

**Industry rules and suites**
- [SPEC CPU 2026 Run and Reporting Rules](https://open.spec.org/cpu2026/docs/runrules.html) and [CPU 2017 rules](https://www.spec.org/cpu2017/docs/runrules.html).
- [SPEC CPU 2026 Overview](https://www.spec.org/cpu2026/docs/overview.html) and [SPEC CPU suites page](https://www.spec.org/cpu/).
- [SPEC CPU: The Next Generation](https://arxiv.org/abs/2605.01575): SPEC CPU committee members, ISCA 2026, how CPU 2026 was built.
- [Weicker, SPEC note on 023.eqntott](https://www.spec.org/cpu95/news/eqntott.html), December 1995.
- [ServeTheHome on the CPU 2026 release](https://www.servethehome.com/spec-consortium-releases-spec-cpu-2026-benchmark-suite-the-next-decade-of-cpu-benchmarking/), 5 May 2026; [Chips and Cheese, Evaluating SPEC CPU2026](https://chipsandcheese.com/p/evaluating-spec-cpu2026), 23 May 2026.
- [A Detailed Historical and Statistical Analysis of the Influence of Hardware Artifacts on SPEC Integer Benchmark Performance](https://arxiv.org/pdf/2401.16690): Wang et al.

**Bias and statistics**
- [Producing Wrong Data Without Doing Anything Obviously Wrong!](https://huang.isis.vanderbilt.edu/cs8395/readings/producing-wrong-data.pdf): Mytkowicz, Diwan, Hauswirth & Sweeney, ASPLOS 2009.
- [STABILIZER: Statistically Sound Performance Evaluation](https://people.cs.umass.edu/~emery/pubs/stabilizer-asplos13.pdf): Curtsinger & Berger, ASPLOS 2013.
- [Statistically Rigorous Java Performance Evaluation](https://dri.es/files/oopsla07-georges.pdf): Georges, Buytaert & Eeckhout, OOPSLA 2007.
- [Rigorous Benchmarking in Reasonable Time](https://kar.kent.ac.uk/id/document/3127886): Kalibera & Jones, ISMM 2013; [Quantifying Performance Changes with Effect Size Confidence Intervals](https://ar5iv.labs.arxiv.org/html/2007.10899): Kalibera & Jones.
- [How Not to Lie with Statistics: The Correct Way to Summarize Benchmark Results](https://cacmb4.acm.org/magazines/1986/3/10249-how-not-to-lie-with-statistics-the-correct-way-to-summarize-benchmark-results): Fleming & Wallace, CACM 1986.
- [Scientific Benchmarking of Parallel Computing Systems](https://evaluate.inf.usi.ch/node/366): Hoefler & Belli, SC15.
- [Benchmarking Crimes: An Emerging Threat in Systems Security](https://arxiv.org/pdf/1801.02381): van der Kouwe et al.
- Laurence Tratt: [Minimum Times Tend to Mislead When Benchmarking](https://tratt.net/laurie/blog/2019/minimum_times_tend_to_mislead_when_benchmarking.html) (2019) and [What Metric to Use When Benchmarking?](https://tratt.net/laurie/blog/2022/what_metric_to_use_when_benchmarking.html) (2022).

**Compiler and CI practice**
- [LLVM: Benchmarking tips](https://llvm.org/docs/Benchmarking.html).
- [What is perf.rust-lang.org measuring and why is "instructions:u" the default?](https://internals.rust-lang.org/t/what-is-perf-rust-lang-org-measuring-and-why-is-instructions-u-the-default/9815), Rust internals, 2019.
- [Change Point Detection in Software Performance Testing](https://arxiv.org/pdf/2003.00584): Daly et al., ICPE 2020; [8 Years of Optimizing Apache Otava](https://arxiv.org/abs/2505.06758): Ingo, 2025.
- [The Unseen Delta: Characterizing the Compiler Optimization Landscape via Top-Down Differential Analysis](https://arxiv.org/pdf/2608.09530): Liu, Wang & Wang, ISSTA 2026.

**Fleet benchmarks**
- [DCPerf paper](https://aisystemcodesign.github.io/papers/DCPerf-ISCA25.pdf): Meta, ISCA 2025; [Meta engineering post](https://engineering.fb.com/2024/08/05/data-center-engineering/dcperf-open-source-benchmark-suite-for-hyperscale-compute-applications/), August 2024.
- [google/fleetbench](https://github.com/google/fleetbench).
- [ML Optimizations in Production LLVM: The Next Research Challenges](https://www.llvm.org/devmtg/2026-01/slides/ml-optimizations-in-production-llvm.pdf): Mircea Trofin, LLVM Performance Workshop at CGO 2026.

## ***Related Notes***
---
*Notes on what gets measured, what distorts it, and what happens when an optimizer is scored by a benchmark.*

- [[CPU Microbenchmarking and Instruction Tables]] — Measuring single instructions with the same concerns about noise and counters.
- [[Reward Hacking in Code Benchmarks]] — The full history of gaming benchmarks, from SPEC89 to LLM agents.
- [[Tiering Policies and Warm-up]] — Why JIT benchmarks need warm-up analysis, and why many never reach steady state.
- [[Code Layout]] — The layout effects behind measurement bias, and why fleets reward layout more than SPEC does.
- [[Profile-Guided Optimization]] — The FDO that SPEC base forbids and fleets use everywhere.
- [[Linking and LTO]] — Link order as a hidden variable, and ThinLTO in production benchmarking.
- [[ML-Guided Optimization]] — Policies trained on benchmark rewards, and the case for fleet benchmarks.
- [[LLVM]] — The compile-time tracker and CTMark.
- [[Microarchitectural Performance Models]] — Static throughput models used to explain measured gaps.
- [[Sampling Profilers and Safepoint Bias]] — Profiling the programs being benchmarked, and its own biases.
- [[Precise Hardware Sampling]] — The performance counters behind cycle and instruction measurements.
- [[Superoptimization]] — Searches scored on SPEC functions and test inputs.
- [[Hardened C++ Standard Libraries]] — A fleet-measured cost (0.30%) as an example of production-scale evaluation.
- [[Floating-Point Semantics]] — The reassociation SPEC base allows, within validation tolerance.
- [[Benchmarking GPU Kernels Correctly]] — The same discipline on GPUs: clocks, caches and distributions.
- [[Virtual Memory and Paging]] — Huge pages and address-space layout as sources of variance.
- [[NUMA]] — Memory placement as a hidden variable on multi-socket machines.
- [[Tail Latency and Hedging]] — Why server benchmarks report percentiles, not just means.
- [[Proof Stability in Auto-Active Verifiers]] — The same repeated-runs discipline for SMT proofs: mutants, success rates and resource-count variance.
