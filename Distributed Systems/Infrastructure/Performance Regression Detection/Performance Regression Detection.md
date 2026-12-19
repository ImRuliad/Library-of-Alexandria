---
tags:
  - distributed-systems
  - performance
  - regression-detection
  - change-point-detection
  - profiling
  - deployment
  - infrastructure
status: complete
sources:
  - https://tangchq74.github.io/FBDetect-SOSP24.pdf
  - https://usenix.org/system/files/osdi24-chow.pdf
  - https://arxiv.org/pdf/2205.14762
  - https://arxiv.org/pdf/2003.00584
  - https://arxiv.org/abs/2505.06758
  - https://arxiv.org/pdf/2301.03034
  - https://research.google/pubs/pub36575/
  - https://chromium.googlesource.com/chromium/src/+/main/docs/speed/addressing_performance_regressions.md
  - https://web.eecs.umich.edu/~ryanph/paper/gandalf-nsdi20.pdf
  - https://arxiv.org/html/2605.30208
  - https://arxiv.org/pdf/2610.09023
created: 2026-12-10
updated: 2026-12-19
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Places to Catch a Regression|Three Places to Catch a Regression]]
    - [[#Noise Sets the Smallest Regression You Can See|Noise Sets the Smallest Regression You Can See]]
    - [[#Change Points, Not Thresholds|Change Points, Not Thresholds]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Measuring Cost Per Subroutine|Measuring Cost Per Subroutine]]
    - [[#Finding Candidate Change Points|Finding Candidate Change Points]]
    - [[#Filtering Out What Isn't a Regression|Filtering Out What Isn't a Regression]]
    - [[#Attributing a Regression to a Change|Attributing a Regression to a Change]]
    - [[#Catching It Before Production|Catching It Before Production]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*At fleet scale, a change that adds 0.01% CPU wastes thousands of servers, yet it is far below the run-to-run noise of any single measurement. Performance regression detection finds such tiny, lasting shifts across hundreds of thousands of metrics and ties each one to the code or config change that caused it.*

- **Why it matters:** Meta's FBDetect watches about 800,000 time series across hundreds of services on millions of servers and catches regressions as small as 0.005% of CPU; on Meta's serverless platform alone, the regressions it catches each year would otherwise have wasted more than half a million servers ([FBDetect, SOSP 2024](https://tangchq74.github.io/FBDetect-SOSP24.pdf)).
- **The trick for sensitivity:** measure each subroutine's share of sampled stack traces instead of whole-service CPU. That cuts variance 100 to 10,000 times, so a real shift shows up in hours or days instead of weeks or years (ibid.).
- **The trick for precision:** a change-point detector alone would be 99.7% false positives. Filters for shifts that go away, seasonality, duplicates and **cost shifts** (work that moved between functions without growing) cut what reaches a developer by three to four orders of magnitude (ibid.).
- **Places to catch it:** in benchmark CI with change-point detection (MongoDB, Apache Otava), in pre-production A/B tests on replayed traffic (Meta's ServiceLab, down to 0.01% on its serverless platform), in canaries with sequential tests (Netflix), and in production with fleet profiling (FBDetect).
- **Where it is now (Dec 2026):** change-point detection is an Apache incubator project (Otava), and an October 2026 benchmark of 12 methods on MongoDB, SAP HANA and GraalVM data found plain binary segmentation a safe default and argued for using detectors to rank alerts, not to act alone ([Costa et al.](https://arxiv.org/pdf/2610.09023)). The shared limits are attribution among concurrent changes, cost shifts, and slow creep.

## ***The Problem***
---
*A big fleet pays for small regressions many times over, but the signal is tiny, the noise is large, the metrics are many, and the candidate causes number in the thousands each day.*

- **Small effects, big bills.** On Meta's serverless platform, about 800 regressions a year are caught; about a tenth add only 0.005% to 0.01% CPU, which the paper says would still have wasted about 4,000 servers. The median confirmed regression is 0.048% ([FBDetect](https://tangchq74.github.io/FBDetect-SOSP24.pdf)).
- **Noise.** Whole-service CPU moves with traffic mix, time of day, hardware generation and co-located work. Most of MongoDB's benchmarks vary by less than 10%, but "some sensitive tests can fluctuate as much as 20% or more" over a few runs ([Daly et al., ICPE 2020](https://arxiv.org/pdf/2003.00584)).
- **Many metrics, many false alarms.** Testing hundreds of thousands of series means even a strict test fires constantly by chance. In FBDetect's setting, change-point detection by itself would give a 99.7% false-positive rate ([FBDetect](https://tangchq74.github.io/FBDetect-SOSP24.pdf)). MongoDB's threshold alerts meant "looking at 100 things for each useful one" ([Daly et al.](https://arxiv.org/pdf/2003.00584)).
- **Attribution.** Thousands of code and config changes land a day; a regression shows up on a dashboard hours later and must be pinned on one of them, a problem shared with [[Change Risk and Deployment Analytics]].

## ***Foundations***
---
*Regressions can be caught before merge, during rollout or in production; how small a regression you can see is set by noise and sample size; and detection works by finding lasting shifts in a series, not by crossing a line.*

### Three Places to Catch a Regression

| Where | Signal | Strength | Weakness | Examples |
|---|---|---|---|---|
| Benchmark CI | Fixed benchmarks per commit or batch | Cheap to bisect; exact commit range | Benchmarks miss production behavior | MongoDB, Chromium perf bots, [[Compiler Benchmarking Methodology]] |
| Pre-production A/B | Old vs new build on matched machines, replayed traffic | Catches before users see it | Mirroring production is hard; machine-to-machine noise | Meta ServiceLab |
| Canary | Canary vs control on live traffic | Real traffic | Small slice means low power for tiny effects | Netflix sequential tests, Kayenta |
| In-production monitoring | Fleet-wide profiles over time | Full traffic, huge samples | Regression already shipped; attribution is harder | FBDetect, fleet profilers |

FBDetect's authors call in-production monitoring and pre-production testing complementary: production sees everything but late, pre-production sees early but must imitate production ([FBDetect](https://tangchq74.github.io/FBDetect-SOSP24.pdf)).

### Noise Sets the Smallest Regression You Can See

For a metric with mean $\mu$ and standard deviation $\sigma$, detecting a relative shift $\delta$ between "before" and "after" with significance $\alpha$ and power $1-\beta$ needs about

$$
n \approx \frac{2\,(z_{1-\alpha/2} + z_{1-\beta})^2\, c^2}{\delta^2}, \qquad c = \frac{\sigma}{\mu}
$$

samples on each side.

*Plain English:* the samples needed grow with the square of the noise and shrink with the square of the effect. Halving the effect you want to see needs four times the data; cutting variance by 100x needs 100x less data.

*Worked example:* a metric with 5% noise ($c = 0.05$), at $\alpha = 0.05$ and 80% power ($z$ values 1.96 and 0.84, so $(z+z)^2 \approx 7.84$):

| Shift to detect | Samples per side |
|---|---|
| 1% | $2 \cdot 7.84 \cdot 0.05^2 / 0.01^2 \approx 392$ |
| 0.05% | $2 \cdot 7.84 \cdot 0.05^2 / 0.0005^2 \approx 156{,}800$ |
| 0.05%, variance cut 1,000x | about 157 |

This is why FBDetect's subroutine-level metric matters: a 100x to 10,000x variance reduction turns a years-long wait into hours or days ([FBDetect](https://tangchq74.github.io/FBDetect-SOSP24.pdf)). It is also why a canary on 1% of hosts for 30 minutes can catch a crash loop but not a 0.01% CPU regression (see [[Fault Injection and Chaos Engineering]] on small blast radius and low power).

### Change Points, Not Thresholds

A **threshold** alert ("p50 latency up 5% versus last week") fires on noise and misses slow creep. A **change point** is a time where the distribution of a series shifts and stays shifted. Detectors look for the split that best separates "before" from "after":

- **CUSUM** accumulates deviations from the expected mean and flags when the running sum drifts too far; FBDetect uses CUSUM and expectation maximization to propose candidates, then confirms each with a likelihood-ratio chi-squared test at significance 0.01 ([FBDetect](https://tangchq74.github.io/FBDetect-SOSP24.pdf)).
- **E-Divisive means** repeatedly splits a series where a divergence statistic between the "before" and "after" samples is largest, and checks that the split is significant; MongoDB adopted it for benchmark CI ([Daly et al.](https://arxiv.org/pdf/2003.00584)), and it lives on in Hunter and Apache Otava ([Hunter](https://arxiv.org/pdf/2301.03034); [Otava](https://arxiv.org/abs/2505.06758)).
- **Sequential tests** answer "is the canary worse yet?" after every new data point without inflating false alarms ([Lindon et al.](https://arxiv.org/pdf/2205.14762)).

## ***How We Got Here***
---
*Fleet profiling came first at Google, change-point detection came to benchmark CI at MongoDB, sequential tests came to canaries at Netflix, and Meta combined fleet profiling with heavy filtering to reach hundredths of a percent.*

```mermaid
timeline
    title Performance regression detection
    2010 : Google-Wide Profiling - continuous sampling across the fleet
    2010s : Chromium perf dashboard, alerts and bisect bots
    2020 : MongoDB adopts E-Divisive change-point detection (ICPE) : Azure Gandalf ties faults to rollouts
    2022 : Netflix anytime-valid sequential canary tests
    2023 : Hunter (DataStax) makes E-Divisive deterministic
    2024 : Meta ServiceLab (OSDI) and FBDetect (SOSP)
    2025 : Apache Otava (incubating) - incremental change points
    2026 : Twelve change-point methods compared on industrial data
```

- **2010, profile the whole fleet.** Google-Wide Profiling sampled performance data continuously across Google's data centers with "negligible overhead" ([Ren et al., IEEE Micro 2010](https://research.google/pubs/pub36575/)), making "what does this function cost the fleet?" answerable. Modern eBPF profilers continue this; see [[eBPF Whole-System Profilers]].
- **2010s, benchmark dashboards and bisection.** Chromium's perf dashboard raises alerts on lab benchmarks across many bots; a bisect bot runs Pinpoint jobs over the commit range, picks a culprit change and assigns its author a bug. The rule: "If you make a change that regresses measured performance, you will be required to fix it or revert" ([Chromium](https://chromium.googlesource.com/chromium/src/+/main/docs/speed/addressing_performance_regressions.md)).
- **2020, change points in CI.** MongoDB replaced threshold alerts with E-Divisive means: the paper reports "on average 100 tickets in the first project reduced down to 1 useful ticket in the second project", and in one evaluation window 9 notifications led to 6 worth following up and 4 tracked issues, at the cost of alerts that "typically" arrive 5 to 6 days after the commit ([Daly et al.](https://arxiv.org/pdf/2003.00584)). The same year, Azure's Gandalf tied faults to rollouts by time and location ([Gandalf](https://web.eecs.umich.edu/~ryanph/paper/gandalf-nsdi20.pdf)).
- **2022, sequential canaries.** Netflix showed regressions caught in seconds to about a minute instead of 30+ minutes, with false alarms held down under continuous checking ([Lindon et al.](https://arxiv.org/pdf/2205.14762)).
- **2023 to 2025, open-source change points.** DataStax's Hunter replaced E-Divisive's randomized permutation test with a Student's t-test, so runs give the same answer every time (a revert was found in 30 of 30 runs instead of 15 of 30), and split long series into overlapping fixed windows so two nearby changes aren't dropped as one blip ([Hunter, ICPE 2023](https://arxiv.org/pdf/2301.03034)). The code became Apache Otava (incubating); an incremental version for points appended at the end takes the work from $O(n^3)$ to constant time, 18,000x to 300,000x faster than the original ([Ingo, 2025](https://arxiv.org/abs/2505.06758)).
- **2024, tiny regressions at hyperscale.** Meta published ServiceLab (OSDI) for pre-production testing and FBDetect (SOSP) for in-production detection ([FBDetect](https://tangchq74.github.io/FBDetect-SOSP24.pdf)).

## ***How It Works***
---
*FBDetect is the clearest end-to-end design: profile every subroutine, propose change points, throw away almost all of them with targeted filters, then rank candidate changes. Benchmark CI and canaries reuse the middle steps with fewer metrics.*

```mermaid
flowchart LR
    P[Stack sampling profilers] --> TS[Per-subroutine gCPU series]
    TS --> CPD[Change point detector]
    CPD --> WA[Went-away filter]
    WA --> SE[Seasonality filter]
    SE --> SOM[SOM dedup]
    SOM --> CS[Cost-shift filter]
    CS --> PW[Pairwise dedup]
    PW --> RCA[Root cause ranking]
    RCA --> T[Ticket to change author]
```

### Measuring Cost Per Subroutine

- **gCPU.** A subroutine's share of sampled stack traces, including its callees: if 100 samples are taken and `foo` appears in 8, `foo` is 8% ([FBDetect](https://tangchq74.github.io/FBDetect-SOSP24.pdf)).
- **Why it is quieter.** Whole-service CPU sums many independently noisy parts; a single subroutine's share isolates the one that changed. The paper estimates about 12,048 non-trivial subroutines (median gCPU 0.0083%) and models the variance shrinking by roughly $1/\sqrt{k}$ (ibid.).
- **Interpreted code.** Meta's PyPerf walks CPython's virtual stack from an eBPF probe and merges it with native frames; at one sample per server per second its overhead is about 0.8% (ibid.). See [[Sampling Profilers and Safepoint Bias]] for what sampling can and can't see.

### Finding Candidate Change Points

FBDetect proposes candidates with CUSUM and expectation maximization and keeps those that pass a likelihood-ratio chi-squared test at 0.01 ([FBDetect](https://tangchq74.github.io/FBDetect-SOSP24.pdf)). For long-term creep it runs seasonal decomposition first and skips the went-away step (ibid.). In benchmark CI, E-Divisive runs over each benchmark's history and reports the commit range around each split ([Daly et al.](https://arxiv.org/pdf/2003.00584)).

### Filtering Out What Isn't a Regression

| Filter | What it removes | Share of its input removed |
|---|---|---|
| Went-away | Shifts that revert (Mann-Kendall trend test, SAX symbols) | 99.7% |
| Seasonality | Daily and weekly patterns (STL decomposition) | About 22% |
| SOMDedup | Many alerts for one root cause (self-organizing map clustering, O(n)) | About 72% |
| Cost shift | Work moved between subroutines without total growth | About 34% |
| PairwiseDedup | Remaining duplicates across metric types and windows | About 49% |

All figures from [FBDetect](https://tangchq74.github.io/FBDetect-SOSP24.pdf); its Table 3 gives an end-to-end reduction of 1 in 7,779.

*Worked example (illustrative, using the shares above):* start with 100,000 candidate change points in a day. Went-away keeps 300. Seasonality keeps about 234. SOMDedup keeps about 66. Cost shift keeps about 43. PairwiseDedup keeps about 22. Twenty-odd tickets a day across hundreds of services is workable; 100,000 is not.

A **cost shift** is the subtle one: a refactor moves code from `A` to `B`, so `B` looks regressed while the total is flat. FBDetect groups subroutines into "cost domains" (callers, same class, metadata or endpoint prefix, subroutines touched by the same commit) and treats a rise as a shift if the domain total barely moves. Cost shifts were 34% of subroutine-level regressions and 15 of 21 confirmed false positives on its serverless platform ([FBDetect](https://tangchq74.github.io/FBDetect-SOSP24.pdf)).

### Attributing a Regression to a Change

- **Code and stack analysis.** Changes to the regressed subroutine or anything it calls are suspects; FBDetect scores each by the fraction of the regression explained, for example a change touching callees worth 0.04 of a 0.05 rise explains 80% ([FBDetect](https://tangchq74.github.io/FBDetect-SOSP24.pdf)).
- **Text similarity.** Cosine similarity between the regression's context and change descriptions (ibid.).
- **Time-series correlation.** Pearson correlation between config-like metrics and the regression's timing (ibid.), which catches config and flag flips; see [[Feature Flag Systems]].
- **Accuracy.** Over one month on 217 regressions, it suggested root causes for 75 (35%), and 71 were correct in its top three (ibid.).
- **Bisection.** In benchmark CI, the fix is cheaper: rerun the benchmark at commits inside the suspect range until the step is pinned, which Chromium automates ([Chromium](https://chromium.googlesource.com/chromium/src/+/main/docs/speed/addressing_performance_regressions.md)).

### Catching It Before Production

- **Canaries with sequential tests.** Netflix compares whole distributions of canary and control and may check after every data point; in its case studies a play-start delay was flagged after about 65 seconds and a playback bug in about 11 seconds, where a fixed test would have needed 30+ minutes ([Lindon et al.](https://arxiv.org/pdf/2205.14762)). Details are in [[Change Risk and Deployment Analytics]].
- **Pre-production A/B.** Meta's ServiceLab tests code and config changes for about a thousand services and ML models before release. It mainly replays recorded production traffic, which "more accurately represents the production system", and runs old and new builds on "nearly identical machines" matched on server type, CPU architecture, kernel version and datacenter region, with turbo off ([ServiceLab, OSDI 2024](https://usenix.org/system/files/osdi24-chow.pdf)). Machines of the same type still differ (SSD wear, memory vendor, uncore frequency), which is why matching matters. On its serverless platform it flags regressions as small as 0.01% with 25 trials per experiment; the false-positive rate is about 21% of flagged diffs, which is 0.014% of all diffs, and the measured false-negative rate is 32% (ibid.). Over 54 days it tested 15,058 code changes for other services (ibid.). FBDetect and the staged deploy catch what ServiceLab misses, and some services skip ServiceLab and accept the "higher risk of catching issues in production" (ibid.).
- **Testing the test machine.** MongoDB runs canary workloads that check the benchmark hosts themselves and reruns tests when a canary moves ([Daly et al.](https://arxiv.org/pdf/2003.00584)).

## ***Where It Is Now***
---
*As of December 2026, the methods are settled in outline: low-variance metrics, change-point detection, heavy filtering and ranked attribution. The open edges are open-source tooling, new hardware like GPUs, and agents that write more changes than people can review.*

- **Open-source change points.** Apache Otava (incubating) carries MongoDB's and DataStax's E-Divisive work forward ([Ingo, 2025](https://arxiv.org/abs/2505.06758)).
- **Which detector?** Costa, Daly and others from SAP, Oracle and universities compared 12 change-point methods on 14,507 MongoDB series, SAP HANA and 253 GraalVM series, against labels from five annotators per series (arXiv, Oct 2026). With default settings average F1 was 0.70, rising to 0.90 with ideal tuning; binary segmentation (BINSEG) did best overall at 94% precision and 83% recall; MongoDB's E-Divisive variant was strong without tuning. They conclude detectors "are best positioned as tools for prioritization rather than full automation" and warn that aggressive outlier removal can erase real regressions ([Costa et al.](https://arxiv.org/pdf/2610.09023)).
- **Meta's next steps.** FBDetect lists GPU training regressions, fewer cost-shift false positives and correlation with planned capacity changes as future work ([FBDetect](https://tangchq74.github.io/FBDetect-SOSP24.pdf)).
- **More changes per engineer.** AI-assisted coding at Meta raised diffs per developer per month by 51% year over year ([RADAR](https://arxiv.org/html/2605.30208)), so the stream of changes to attribute keeps growing; see [[Change Risk and Deployment Analytics]].

## ***Trade-offs & Open Problems***
---
*Sensitivity, false alarms and delay pull against each other, and attribution gets harder as changes get smaller and more frequent.*

| Choice | Gains | Costs |
|---|---|---|
| Whole-service metrics | Simple, matches the bill | Too noisy for small regressions |
| Subroutine-level metrics | 100x to 10,000x lower variance | Profiler overhead; cost shifts look like regressions |
| Threshold alerts | Instant, easy to explain | Fire on noise, miss creep |
| Change-point detection | Finds lasting shifts | Needs data after the change, so alerts lag (days at MongoDB) |
| Sequential canary tests | Seconds to minutes | Small slices can't see tiny effects |
| In-production detection | Full traffic, real behavior | Cost is paid until the fix lands |

- **Concurrent changes.** With many changes landing together, several may touch the same subroutine; text and timing only rank candidates. FBDetect's manual review put the true attribution failure rate at about 22% after excluding changes it never saw ([FBDetect](https://tangchq74.github.io/FBDetect-SOSP24.pdf)).
- **Cost shifts and false negatives.** Treating a rise as a shift can hide a real regression; Meta had one site incident in three years from a cost-shift false negative (ibid.).
- **Slow creep.** Many tiny regressions below detection add up; long-window detection helps but makes attribution harder.
- **Benchmark realism.** CI benchmarks are cheap but may not resemble production; see [[Compiler Benchmarking Methodology]].
- **Hardware and neighbors.** A shift caused by a new CPU generation, a kernel or a noisy neighbor can look like a code regression; see [[Fleet Health and Hardware Screening]] and [[Gray and Fail-Slow Failures]].

## ***Resources***
---
*Primary papers first, then practice.*

**Papers**
- Yoon et al., [FBDetect: Catching Tiny Performance Regressions at Hyperscale through In-Production Monitoring](https://tangchq74.github.io/FBDetect-SOSP24.pdf) (SOSP 2024).
- Chow et al., [ServiceLab: Preventing Tiny Performance Regressions at Hyperscale through Pre-Production Testing](https://usenix.org/system/files/osdi24-chow.pdf) (OSDI 2024).
- Lindon, Sanden and Shirikian, [Rapid Regression Detection in Software Deployments through Sequential Testing](https://arxiv.org/pdf/2205.14762) (Netflix, arXiv 2022).
- Daly, Brown, Ingo, O'Leary and Bradford, [Change Point Detection in Software Performance Testing](https://arxiv.org/pdf/2003.00584) (ICPE 2020).
- Fleming, Kołaczkowski et al., [Hunter: Using Change Point Detection to Hunt for Performance Regressions](https://arxiv.org/pdf/2301.03034) (ICPE 2023).
- Ingo, [8 Years of Optimizing Apache Otava](https://arxiv.org/abs/2505.06758) (arXiv, May 2025).
- Costa et al., [Evaluating Change Point Detection Methods for Software Performance Regression Analysis](https://arxiv.org/pdf/2610.09023) (arXiv, Oct 2026).
- Ren et al., [Google-Wide Profiling](https://research.google/pubs/pub36575/) (IEEE Micro 2010).
- Li et al., [Gandalf](https://web.eecs.umich.edu/~ryanph/paper/gandalf-nsdi20.pdf) (NSDI 2020).
- Adams et al., [Automating Low-Risk Code Review at Meta: RADAR](https://arxiv.org/html/2605.30208) (arXiv 2026).

**Practice**
- Chromium, [Addressing Performance Regressions](https://chromium.googlesource.com/chromium/src/+/main/docs/speed/addressing_performance_regressions.md).

## ***Related Notes***
---
*Regression detection sits between change risk and fleet operations; these notes cover the change side, the measurement side and the failure modes that look like regressions.*

- [[Trace Analysis and Root Cause Localization]] — Critical-path and root-cause ranking over request traces, the request-level counterpart to profile-based attribution.
- [[Change Risk and Deployment Analytics]] — Scoring changes, canary judging and tying faults to changes; this note is its performance-cost counterpart.
- [[Feature Flag Systems]] — Flag ramps as changes that can regress performance, and correlation with flag flips.
- [[Safe Configuration Rollout]] — Staged rollouts that give detection time to act.
- [[Fault Injection and Chaos Engineering]] — Canary-versus-control statistics and low power in small slices.
- [[Tail Latency and Hedging]] — Latency regressions that show only in the tail.
- [[Fleet Health and Hardware Screening]] — Hardware variation that can look like a code regression.
- [[Gray and Fail-Slow Failures]] — Slow components that drag performance without failing.
- [[Compiler Benchmarking Methodology]] — Noise control, instruction counts and change points in benchmark CI.
- [[eBPF Whole-System Profilers]] and [[Sampling Profilers and Safepoint Bias]] — The profilers that produce per-function cost data.
- [[Metrics Pipelines and Histograms]] — The pipelines that collect and store the time series these detectors read.
- [[Consensus-Layer Performance Characterization]] — Benchmarks, thresholds and passive measurement applied to Ethereum's slot deadlines.
