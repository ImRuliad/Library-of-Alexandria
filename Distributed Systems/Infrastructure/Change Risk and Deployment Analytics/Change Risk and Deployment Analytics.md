---
tags:
  - distributed-systems
  - deployment
  - change-management
  - canary
  - risk-prediction
  - aiops
  - reliability
  - infrastructure
status: draft
sources:
  - https://oreilly.com/ideas/tenets-of-sre
  - https://www.usenix.org/conference/nsdi20/presentation/li
  - https://web.eecs.umich.edu/~ryanph/paper/gandalf-nsdi20.pdf
  - https://engineering.fb.com/2025/08/06/developer-tools/diff-risk-score-drs-ai-risk-aware-software-development-meta/
  - https://arxiv.org/abs/2410.06351v1
  - https://mockus.us/papers/UnfreezeMeta.pdf
  - https://arxiv.org/html/2605.30208
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ESEM.2026.86
  - https://arxiv.org/abs/2607.06766
  - https://arxiv.org/html/2511.21964v2
  - https://arxiv.org/pdf/2608.21203
  - https://sailresearch.github.io/sail-website/data/pdfs/TSE_ALarge-ScaleEmpiricalStudyOfJust-in-TimeQualityAssurance.pdf
  - https://tangchq74.github.io/FBDetect-SOSP24.pdf
  - https://arxiv.org/pdf/2205.14762
  - https://cloud.google.com/blog/products/gcp/introducing-kayenta-an-open-automated-canary-analysis-tool-from-google-and-netflix
  - https://cacm.acm.org/practice/canary-analysis-service
  - https://conf.researchr.org/details/icse-2026/icse-2026-software-engineering-in-practice/47/MagmaScope-Identifying-Root-Cause-Changes-for-Emergency-Incident-in-Large-Scale-Clou
  - https://api.crossref.org/works/10.1145%2F3767295.3803614
  - https://dora.dev/capabilities/streamlining-change-approval/
  - https://cd.foundation/blog/2025/10/16/dora-5-metrics/
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Moments to Judge a Change|Three Moments to Judge a Change]]
    - [[#Risk Is a Ranking, Not a Verdict|Risk Is a Ranking, Not a Verdict]]
    - [[#Labels Come From Incidents|Labels Come From Incidents]]
    - [[#Canary Versus Control|Canary Versus Control]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Scoring a Change Before It Lands|Scoring a Change Before It Lands]]
    - [[#Choosing the Gate With Zones, Thresholds and Un-Freezes|Choosing the Gate With Zones, Thresholds and Un-Freezes]]
    - [[#Configuration Changes Need Their Own Model|Configuration Changes Need Their Own Model]]
    - [[#Judging a Change While It Rolls Out|Judging a Change While It Rolls Out]]
    - [[#Blaming the Right Rollout Across a Fleet|Blaming the Right Rollout Across a Fleet]]
    - [[#Finding the Root-Cause Change After an Incident|Finding the Root-Cause Change After an Incident]]
    - [[#Measuring the Whole Loop|Measuring the Whole Loop]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Most outages start with a change, and large companies ship thousands of changes a day, so "be careful" doesn't scale. Change risk analytics scores each change before it lands, judges it statistically while it rolls out, and ties faults back to the change that caused them, so that only the risky few get slowed down.*

- **Why it matters:** Google SRE says "roughly 70% of outages are due to changes in a live system" ([SRE tenets](https://oreilly.com/ideas/tenets-of-sre)). Meta says code changes cause "the plurality of SEVs", with configuration changes another large share ([Meta](https://engineering.fb.com/2025/08/06/developer-tools/diff-risk-score-drs-ai-risk-aware-software-development-meta/)).
- **Before landing:** a model scores each diff or config change for its chance of causing an incident. Meta's **Diff Risk Score (DRS)**, a fine-tuned Llama model, lets low-risk changes land during freezes; Meta landed "10,000+ code changes" during a 2024 partner event that a blanket freeze would have blocked (ibid.).
- **During rollout:** canary analysis compares a small canary group with a fresh control group on a few health metrics. Google's Canary Analysis Service judges "hundreds of thousands of production changes every day" ([CAS](https://cacm.acm.org/practice/canary-analysis-service)); Netflix's sequential tests flag regressions in seconds to about a minute instead of 30+ minutes ([Lindon et al.](https://arxiv.org/pdf/2205.14762)).
- **Across the fleet and after the fact:** Azure's **Gandalf** links faults to rollouts by timing and location and stopped 99.2% of suspicious data-plane rollouts before production ([Li et al., NSDI 2020](https://web.eecs.umich.edu/~ryanph/paper/gandalf-nsdi20.pdf)); ByteDance's **MagmaScope** ranks candidate root-cause changes for an incident, with the right one in the top 10 for 89.8% of 55 real incidents ([ICSE 2026](https://conf.researchr.org/details/icse-2026/icse-2026-software-engineering-in-practice/47/MagmaScope-Identifying-Root-Cause-Changes-for-Emergency-Incident-in-Large-Scale-Clou)).
- **Where it is now (Dec 2026):** risk scores have moved from gating freezes to auto-approving code review (Meta's RADAR) and to config changes (Meta's CORA); open-source and bank-side versions exist; the core limits remain label quality, concurrent changes and latent faults.

## ***The Problem***
---
*A fleet that changes thousands of times a day can't review, stage or freeze every change by hand. The question is which changes deserve the slow path, and, when something breaks, which of many recent changes did it.*

The pressure comes from three directions:

- **Volume.** Azure's infrastructure saw over 300 deployments a day, with about 45% of clusters getting more than one a day and over 70% of rollouts touching several clusters ([Gandalf](https://web.eecs.umich.edu/~ryanph/paper/gandalf-nsdi20.pdf)). At Meta, AI-assisted coding raised diffs per developer per month by 51% year over year ([RADAR](https://arxiv.org/html/2605.30208)).
- **Blunt tools.** The traditional controls are a freeze, which blocks everything during a risky period, and an external approval board. Prime Video calls freezes "blanket deployment freezes that block all changes regardless of risk" ([Kurup et al.](https://arxiv.org/abs/2607.06766)). DORA's research found no support for the idea that a formal external review leads to lower change failure rates, and links such approvals to larger, less frequent releases ([DORA](https://dora.dev/capabilities/streamlining-change-approval/)). In ITIL shops, risk is often a questionnaire the requester fills in; at Royal Bank of Canada it caught about 20% of the changes that later caused major incidents ([SENTRY](https://arxiv.org/pdf/2608.21203)).
- **Attribution.** When a fault appears, many changes landed recently, some faults show up hours or days later, and the faulty change is often not the one that triggered the failure. In one Gandalf case, a network agent rollout was followed by OS crashes 24 to 72 hours later, caused by an old firmware and new driver mismatch on one hardware revision ([Gandalf](https://web.eecs.umich.edu/~ryanph/paper/gandalf-nsdi20.pdf)).

[[Safe Configuration Rollout]] answers "how do we push a change so a bad one hurts few?". This note answers the two questions around it: "which changes are risky?" and "which change was it?".

## ***Foundations***
---
*Four ideas carry the rest: a change can be judged before it lands, while it rolls out, or after an incident; a risk model only ranks changes, and policy decides where to cut; the labels these models learn from come from incident reviews; and a canary is only meaningful next to a fair control.*

### Three Moments to Judge a Change

| Moment | Question | Evidence available | Examples |
|---|---|---|---|
| Before landing | How likely is this diff or config change to cause an incident? | The change itself, its author and history, the files and services it touches | Just-in-time defect prediction, Meta DRS and CORA, Prime Video diff-aware features |
| During rollout | Is the canary worse than the control? | Live metrics from a small slice of production | Google CAS, Kayenta, Netflix sequential tests |
| After faults appear | Which of the recent changes caused this? | Fault signals, deployment records, timing, locations, incident chat | Gandalf, FBDetect, MagmaScope |

The three moments trade certainty for exposure. Before landing, nothing is exposed but the evidence is indirect. During rollout, a few users are exposed and the evidence is direct but noisy. After the fact, the evidence is clearest and the damage is done. The exposure argument from [[Safe Configuration Rollout#Exposure Is Reach at Detection Time|Safe Configuration Rollout]] applies: every hour shaved off detection is fleet you don't break.

### Risk Is a Ranking, Not a Verdict

Incident-causing changes are rare: under 1% of Meta's diffs caused a SEV ([Abreu et al.](https://arxiv.org/abs/2410.06351v1)). With a base rate that low, no model can say "this one will break" with much precision. What it can do is rank, so the useful measure is **recall at k**: of all incident-causing changes, what share land in the top $k$ percent of scores?

$$\text{recall@}k = \frac{\#\{\text{incident-causing changes ranked in top } k\%\}}{\#\{\text{incident-causing changes}\}}, \qquad \text{lift@}k = \frac{\text{recall@}k}{k}$$

*In words:* if you hold back the riskiest $k$ percent, recall@k is the share of future incidents you hold back with them. A random choice of $k$ percent catches $k$ percent of incidents, so lift says how many times better than random the model is.

*Worked example (illustrative numbers, Meta's published recall):* a freeze week has 20,000 diffs, 100 of which would cause a SEV. Meta's risk-aligned iDiffLlama-13B captured 42.3% of SEVs when gating the top 10% of diffs ([Abreu et al.](https://arxiv.org/abs/2410.06351v1)).

| Policy | Diffs held back | SEV diffs held back | Lift |
|---|---|---|---|
| Full freeze | 20,000 | 100 | 1 |
| Random 10% | 2,000 | about 10 | 1 |
| Model, top 10% | 2,000 | about 42 | 4.2 |

The model lets 18,000 diffs land and still holds back four times as many bad ones as a random 10% would. The other 58 bad diffs land, which is why scoring complements staged rollout and canaries and never replaces them.

### Labels Come From Incidents

A model learns from past changes labeled "caused an incident" or not, and those labels are only as good as the incident reviews behind them.

- **SZZ** is the classic way to label code: find bug-fix commits, trace the lines they changed back to the commit that last touched them, and call that commit defect-inducing ([Kamei et al., TSE 2013](https://sailresearch.github.io/sail-website/data/pdfs/TSE_ALarge-ScaleEmpiricalStudyOfJust-in-TimeQualityAssurance.pdf)).
- **Incident review** is what production systems use: at Meta, SEV-causing diffs are "manually derived by area experts" through the SEV review process ([Abreu et al.](https://arxiv.org/abs/2410.06351v1)).

Both miss things. SZZ blames whoever touched a line last; an incident review may name one trigger when two changes combined.

### Canary Versus Control

A canary only means something beside a **control**: a group as alike as possible, running the old version. Kayenta deploys a fresh baseline alongside the canary, with the same code and config as production, so that startup effects and long-running drift don't make the old version look better than it is ([Kayenta](https://cloud.google.com/blog/products/gcp/introducing-kayenta-an-open-automated-canary-analysis-tool-from-google-and-netflix)). Google's CAS gives a PASS, FAIL or NONE verdict and leaves the roll forward or back to the rollout tool ([CAS](https://cacm.acm.org/practice/canary-analysis-service)). The statistics are the same as a production experiment's; see the sample-size discussion in [[Fault Injection and Chaos Engineering]].

## ***How We Got Here***
---
*The idea of scoring a change for risk is older than continuous deployment; what changed is the volume of changes, live telemetry to judge them by, and models that can read a diff.*

```mermaid
timeline
    title Change risk analytics
    2000 : Mockus and Weiss score telecom changes for risk
    2013 : Kamei et al. just-in-time defect prediction across 11 projects
    2018 : Kayenta open-sourced by Google and Netflix
    2020 : Gandalf at Azure (NSDI)
    2022 : Netflix anytime-valid sequential canary tests
    2024 : FBDetect (SOSP) : Meta LLM diff risk models
    2025 : Meta DRS and risk-based un-freeze (TOSEM) : DORA adds rework rate
    2026 : ByteDance Aegis (EuroSys) and MagmaScope (ICSE) : Meta RADAR and CORA : Prime Video diff-aware risk
```

- **2000 to 2013, defect prediction.** Mockus and Weiss modeled the risk of changes to a telecom system using measures like subsystems touched, files modified and lines added; Kamei et al. extended this to individual commits across 11 projects and over 250,000 changes, naming it **just-in-time** quality assurance ([Kamei et al.](https://sailresearch.github.io/sail-website/data/pdfs/TSE_ALarge-ScaleEmpiricalStudyOfJust-in-TimeQualityAssurance.pdf)).
- **2010s, automated canaries.** Google built CAS as a central, passive judge of canaries ([CAS](https://cacm.acm.org/practice/canary-analysis-service)); Google and Netflix open-sourced Kayenta in April 2018, plugged into the Spinnaker deploy tool ([Kayenta](https://cloud.google.com/blog/products/gcp/introducing-kayenta-an-open-automated-canary-analysis-tool-from-google-and-netflix)).
- **2020, fleet-wide attribution.** Gandalf at Azure correlated faults with rollouts across clusters and fed go or no-go decisions straight into the deployment engine ([Gandalf](https://web.eecs.umich.edu/~ryanph/paper/gandalf-nsdi20.pdf)).
- **2022 to 2024, statistics and scale.** Netflix replaced fixed-sample canary tests with anytime-valid sequential tests ([Lindon et al.](https://arxiv.org/pdf/2205.14762)); Meta's FBDetect found CPU regressions as small as 0.005% across about 800,000 time series ([FBDetect](https://tangchq74.github.io/FBDetect-SOSP24.pdf)).
- **2024 to 2026, LLMs read the diff.** Meta's fine-tuned Llama models beat its logistic regression baseline at gating SEV-causing diffs ([Abreu et al.](https://arxiv.org/abs/2410.06351v1)), became DRS ([Meta](https://engineering.fb.com/2025/08/06/developer-tools/diff-risk-score-drs-ai-risk-aware-software-development-meta/)), and spread to review and config (see [[#Where It Is Now|Where It Is Now]]).

## ***How It Works***
---
*A change passes three checkpoints: a risk score decides how much scrutiny it gets before landing, a canary judge decides whether it keeps rolling, and attribution decides which change to stop or revert when faults appear. Each checkpoint feeds labels back into the first.*

```mermaid
flowchart LR
    D[Diff or config change] --> S[Risk score]
    S -->|low| L[Land]
    S -->|high, during freeze| G[Gate: wait, revise,<br/>or approved exception]
    G --> L
    L --> C[Staged rollout]
    C --> J{Canary judge:<br/>canary vs control}
    J -->|PASS| W[Next wave]
    J -->|FAIL| R[Roll back]
    W --> F[Fleet telemetry]
    F --> A[Attribution:<br/>which rollout caused<br/>these faults?]
    A -->|no-go| R
    A --> I[Incident review]
    R --> I
    I -.->|labels| S
```

### Scoring a Change Before It Lands

The classic features describe the change, not the code's meaning. Kamei et al. used 14 in five groups ([Kamei et al.](https://sailresearch.github.io/sail-website/data/pdfs/TSE_ALarge-ScaleEmpiricalStudyOfJust-in-TimeQualityAssurance.pdf)):

| Group | Features | Intuition |
|---|---|---|
| Diffusion | Subsystems, directories and files touched; entropy of the change across files | Scattered changes are harder to reason about |
| Size | Lines added, lines deleted, and a total-lines measure | More code, more room for error |
| Purpose | Is it a bug fix? | Fixes touch code that already failed |
| History | Developers who touched these files, time since last change, unique prior changes | Busy, contested files are risky |
| Experience | Author's prior changes overall, recently and in this subsystem | Newcomers to a subsystem miss its rules |

With logistic regression they reached about 68% accuracy and 64% recall, and an effort-aware model found about 35% of defect-inducing changes while reviewing 20% of changed lines, versus about 20% at random (ibid.).

Modern systems feed the diff itself to a language model:

- **Meta DRS.** The model sees the diff wrapped in markers and learns to emit 0 or 1; the risk score is the probability of the "1" token. Training data was resampled to five non-SEV diffs per SEV diff, and fine-tuning took about 2 to 4 hours on 64 A100s ([Abreu et al.](https://arxiv.org/abs/2410.06351v1)). A BERT-style classifier did worse than logistic regression; the generative Llama models did better.
- **Prime Video.** It uses an LLM as a language-independent *feature extractor* (code complexity, style violations, change type) and avoids developer metadata for privacy and to work on new projects. It reports average recall 0.83 and F1 0.81 across its own data and the public ApacheJIT dataset, and finds that line counts are "noisy" while structural complexity is a much stronger signal ([Kurup et al.](https://arxiv.org/abs/2607.06766)).
- **DRS-OSS.** An open version fine-tunes Llama 3.1 8B with 4-bit QLoRA on ApacheJIT, reaching ROC-AUC 0.895 and recall@30% of 0.864, and ships as a GitHub App that labels pull requests ([Sayedsalehi et al.](https://arxiv.org/html/2511.21964v2)); the fine-tuning method is covered in [[Parameter-Efficient Fine-Tuning]].

### Choosing the Gate With Zones, Thresholds and Un-Freezes

The model ranks; people choose where to cut. Meta's process ([Mockus et al., TOSEM 2025](https://mockus.us/papers/UnfreezeMeta.pdf); [Abreu et al.](https://arxiv.org/abs/2410.06351v1)):

1. **Score the past.** Run the model over 3 to 6 months of past diffs.
2. **Pick a percentile.** Quality engineers, developers and managers choose a threshold by weighing the share of diffs gated against the share of SEVs captured. Different freezes get different thresholds.
3. **Match the zone.** Meta's gating zones get stricter with risk: weekends gate the top 5%, "yellow" periods (medium user impact) the top 10%, "red" periods (high user impact) the top 50%.
4. **Handle the gated diff.** Its author can wait for the freeze to end, revise the diff to lower its score, or escalate for a manager-approved exception with one of a set of standard reasons.

The published results:

| Period | Approach | Gated | Outcome |
|---|---|---|---|
| Historical replay | Expert-listed risky paths | 27.3% | About 38% of SEV-causing diffs caught |
| Historical replay | DiffModel (logistic regression) | 27.3% | 60.8% caught |
| July 2023, record traffic | FileModel | 26% | 74% of diffs landed without interruption; no major SEVs |
| Winter 2023 holidays | DiffModel | 16% | Versus the prior year: landed diffs up 42%, SEVs down 52%, SEV handling cost down 47% |

(All from [Mockus et al.](https://mockus.us/papers/UnfreezeMeta.pdf).) The year-over-year row is observational: the holiday period, traffic and codebase also changed.

### Configuration Changes Need Their Own Model

A config diff is often a one-line value change, so code features say little about it. Meta found DRS "performs poorly" on config, because config risk depends on how critical the target service is, its blast radius and its operational readiness. **CORA** maps config paths to the services that read them and scores on service features ([Sun et al., ESEM 2026](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ESEM.2026.86)):

- A first logistic regression model had 11% better recall than DRS at 5% gating; in a freeze, config landing volume rose 91.4% while outage impact fell.
- A unified LightGBM model trained on Meta-wide data had 25.95% better recall at 10% gating.
- A third version adds richer service features and weights training by SEV severity: 22% better recall at 15% gating.

This is the scoring counterpart of the config pipelines in [[Safe Configuration Rollout]], and of [[Feature Flag Systems]], since flag flips are config changes.

### Judging a Change While It Rolls Out

A canary judge asks one question per metric: is the canary's distribution worse than the control's?

- **Few metrics.** CAS's lesson is that good health metrics are "surprisingly rare" and a few key ones beat feeding in everything; it needs at least five minutes of data per evaluation and covers binaries, configuration and dataset changes ([CAS](https://cacm.acm.org/practice/canary-analysis-service)).
- **Scored verdicts.** Kayenta's judge tests each metric, combines them with weights into a 0 to 100 score, and maps that to success (promote), marginal (ask a human) or failure (roll back) ([Kayenta](https://cloud.google.com/blog/products/gcp/introducing-kayenta-an-open-automated-canary-analysis-tool-from-google-and-netflix)).
- **Sequential tests.** Re-checking a fixed-sample test every minute inflates false alarms. Netflix's anytime-valid tests may be checked after every data point while keeping the false-detection rate controlled. They compare whole distributions, not means, because a mean can hide a heavier tail ([Lindon et al.](https://arxiv.org/pdf/2205.14762)).

*Worked example (Netflix's case studies, ibid.):* a canary raises play-start delay. The sequential p-value drops below 0.01 after about 65 seconds, with the median up by between 11 and 255 ms at 0.99 confidence. In another canary, a bug blocks some playbacks and the test fires in about 11 seconds. A fixed-sample test would have taken 30+ minutes. In 100 simulated runs with no real difference, Kolmogorov-Smirnov and Mann-Whitney tests checked repeatedly raised 64 and 57 false alarms; the sequential test raised none.

What a canary can't see is anything that waits: data that hasn't arrived, a leak that takes a day, a failure on a hardware revision the canary didn't run on. See [[Gray and Fail-Slow Failures]] and [[Health Checking and Capacity Floors]].

### Blaming the Right Rollout Across a Fleet

Gandalf watches the whole fleet rather than one canary ([Li et al.](https://web.eecs.umich.edu/~ryanph/paper/gandalf-nsdi20.pdf)):

1. **Detect.** Cluster raw error messages into fault signatures; flag a signature when it strays more than 4σ from a Holt-Winters forecast trained on 30 days of hourly data.
2. **Vote and veto (time).** A fault *votes* for components deployed on the same node shortly before it, and *vetoes* components deployed after it, since a later deployment can't have caused it. Votes are counted over 1 h, 24 h, 72 h and all-time windows with weights 8, 4, 2 and 1, so faults right after a deployment count most.
3. **Spread (space).** Keep a fault and component pair only if at least 80% of the nodes with the fault also got the component.
4. **Decay.** Down-weight older rollouts so a months-old change doesn't collect blame.
5. **Decide.** A classifier trained on past deployments and team feedback turns impact measures (clusters, nodes, customers affected) into go or no-go, written to a store the deployment engine reads.

*Worked example (illustrative):* a fault signature appears on 40 nodes. Component A rolled out to 38 of them two hours earlier: 38/40 = 0.95, above 0.8, and its votes fall in the heavily weighted 1 h to 24 h windows. Component C reached 12 of the 40 nodes: 0.3, so the pair is ignored. Component B rolled out to 10 of the nodes an hour *after* the faults began: those are vetoes. Gandalf blames A and returns no-go for A's rollout.

A **fast path** on a streaming store decides in about 5 minutes using faults within an hour of each deployment; a **batch path** over 30 days takes about 3 hours and catches latent faults like the firmware case. Results: 92.4% precision and 100% recall on 155 critical data-plane failures over 8 months; 94.9% precision and 99.8% recall on over 1,200 control-plane region-level deployments; 99.2% of suspicious data-plane rollouts stopped before production; full-fleet deployment time cut by more than half. Removing time decay cut precision by 58.8%, which is how much old rollouts pollute naive correlation (ibid.).

### Finding the Root-Cause Change After an Incident

When an incident is already open, the task is ranking candidates for responders:

- **MagmaScope (ByteDance).** Filters thousands of candidate changes by timing, dependency and text similarity, then has an LLM agent reason over the top candidates. It mines the incident response chat for context and uses an LLM to rewrite inconsistent change descriptions into a standard form ("Change Object Rewrite"). On 55 real emergency incidents it put the root-cause change in the top 5 for 74.7% and the top 10 for 89.8%; it has run in production for over a year ([ICSE 2026](https://conf.researchr.org/details/icse-2026/icse-2026-software-engineering-in-practice/47/MagmaScope-Identifying-Root-Cause-Changes-for-Emergency-Incident-in-Large-Scale-Clou)).
- **FBDetect (Meta).** For performance regressions too small for any canary (the full pipeline is in [[Performance Regression Detection]]), it measures CPU per subroutine from stack samples, which cuts variance 100 to 10,000 times, and attributes a regression by combining recent changes to the regressed code or its callees, text similarity with change descriptions, and correlated metrics. Over one month it suggested root causes for 75 of 217 regressions, 71 of them correct in its top three ([FBDetect](https://tangchq74.github.io/FBDetect-SOSP24.pdf)). Most of its work is filtering: a "went-away" detector alone discards 99.7% of change points.

### Measuring the Whole Loop

DORA's delivery metrics put the loop on one dashboard ([CD Foundation](https://cd.foundation/blog/2025/10/16/dora-5-metrics/)):

- **Change failure rate:** "the percentage of changes resulting in a fault, incident, or rollback."
- **Rework rate** (added in 2025): unplanned deployments caused by a production issue, divided by all deployments; 3 of 10 is 30%.
- **Throughput side:** lead time for changes, deployment frequency, and failed deployment recovery time.

A risk gate should move change failure rate down without moving lead time up; a freeze moves both down by stopping change.

## ***Where It Is Now***
---
*As of December 2026, risk scores have moved beyond freezes into everyday code review and into config, hyperscalers publish root-cause-change ranking with LLM agents, and open-source and bank-side versions exist. Every published number is still from one company's own data.*

- **Meta: risk scores approve code review (RADAR, ASE 2026).** RADAR auto-reviews and lands low-to-medium-risk diffs using DRS, an LLM review agent and deterministic checks, sending the rest to humans: 535K+ diffs reviewed and 331K+ landed, peak about 25K a day. RADAR-landed diffs reverted at about a third, and caused production incidents at about a fiftieth, of the rate of other diffs. The authors call these results observational, since low-risk diffs were selected, not randomly assigned ([RADAR](https://arxiv.org/html/2605.30208)). The driver is volume: lines per human-landed diff rose 105.9% year over year (ibid.).
- **Meta: config risk (CORA, ESEM 2026).** Described above; Meta's August 2025 post had listed config risk as a next step, along with agents that write risk-reducing changes and natural-language explanations of scores ([Meta](https://engineering.fb.com/2025/08/06/developer-tools/diff-risk-score-drs-ai-risk-aware-software-development-meta/); [CORA](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ESEM.2026.86)). Meta's Risk Awareness Platform already served "19 use cases" in 2025.
- **ByteDance: before and after.** "Aegis: Proactive Change Risk Detection in Production Cloud Systems: ByteDance's Experience" appeared at EuroSys 2026 (Apr 2026, pp. 1565 to 1580) ([Crossref](https://api.crossref.org/works/10.1145%2F3767295.3803614)); I could read only its metadata, as the ACM page turned my fetch away. MagmaScope covers the after-incident side.
- **Prime Video (arXiv Jul 2026, ASE 2026 industry showcase).** Diff-aware, metadata-free risk scoring aimed at replacing blanket freezes around live events ([Kurup et al.](https://arxiv.org/abs/2607.06766)).
- **Outside big tech.** RBC's SENTRY replaces the change questionnaire with XGBoost plus search over past change requests: ROC-AUC 0.87, and 63% of major-incident changes caught versus about 20% for the questionnaire, kept as decision support for approvers ([SENTRY](https://arxiv.org/pdf/2608.21203)). DRS-OSS (Jan 2026) is the open-source entry point ([DRS-OSS](https://arxiv.org/html/2511.21964v2)).
- **Metrics.** DORA's five metrics (2025) now include rework rate, so "unplanned deploys to fix production" are counted alongside failures ([CD Foundation](https://cd.foundation/blog/2025/10/16/dora-5-metrics/)).

## ***Trade-offs & Open Problems***
---
*Every gate trades developer speed for fewer incidents, and every model inherits the blind spots of its labels. The hard problems are the changes that interact, the faults that wait, and models that change the behavior they predict.*

| Choice | Buys | Costs |
|---|---|---|
| Blanket freeze | Simple, catches every bad change in the window | Blocks every good one; work piles up for after |
| Risk-gated un-freeze | Most changes keep landing | Misses the bad changes below the threshold; needs labels, retraining and an exception process |
| LLM over the diff | Reads what the change does; works across languages | GPU training cost; harder to explain than a logistic regression |
| Metadata features (author, history) | Cheap and strong | Privacy concerns; cold start on new projects (Prime Video's reason to drop them) |
| Fixed-sample canary test | Simple statistics | Slow, or inflated false alarms if peeked at |
| Sequential canary test | Fast, peek any time | Assumes stable traffic over the test; slow metrics still resolve slowly |
| Fleet correlation (Gandalf) | Catches faults no canary saw, including latent ones | Needs good fault signatures; concurrent rollouts blur blame |

**Open problems:**

- **Labels shape the model.** SEV labels come from human reviews and SZZ blames the last toucher. Changes that were gated never got the chance to cause an incident, so a deployed model trains on data its own gate filtered; none of the papers here measure this effect.
- **Gaming and revising.** Meta lets authors revise a gated diff to lower its score ([Abreu et al.](https://arxiv.org/abs/2410.06351v1)). Splitting a risky change into small ones may lower each score without lowering the risk; I found no published measurement of this.
- **Interacting changes.** The worst config incidents involve a change that is harmless alone and fatal with an older one (see [[Safe Configuration Rollout#Configuration Is Input to Latent Code|latent code]]). Per-change scores and per-rollout correlation both assume one culprit.
- **Latent and rare faults.** Gandalf's batch path needs hours; FBDetect still had one incident from a false negative in three years ([FBDetect](https://tangchq74.github.io/FBDetect-SOSP24.pdf)). Hardware-specific faults overlap with [[Fleet Health and Hardware Screening]] and [[Silent Data Corruption]].
- **Evidence quality.** Meta's freeze and RADAR results compare different periods or self-selected diffs, not randomized trials; Prime Video's and DRS-OSS's numbers mix production data with ApacheJIT, whose labels are SZZ-based.
- **Explaining a score.** An engineer blocked by a score wants a reason; Meta lists natural-language explanations as future work, and SENTRY chose XGBoost with SHAP values to stay explainable.

## ***Resources***
---
*Primary papers and engineering posts first, then the canary-analysis and metrics references.*

**Risk scoring and gating**
- Kamei et al., [A Large-Scale Empirical Study of Just-in-Time Quality Assurance](https://sailresearch.github.io/sail-website/data/pdfs/TSE_ALarge-ScaleEmpiricalStudyOfJust-in-TimeQualityAssurance.pdf) (IEEE TSE 2013).
- Abreu et al., [Moving Faster and Reducing Risk: Using LLMs in Release Deployment](https://arxiv.org/abs/2410.06351v1) (arXiv Oct 2024; ICSE 2025 SEIP).
- Mockus et al., [Leveraging Risk Models to Improve Productivity for Effective Code Un-Freeze at Scale](https://mockus.us/papers/UnfreezeMeta.pdf) (ACM TOSEM, Aug 2025).
- Meta Engineering, [Diff Risk Score: AI-driven risk-aware software development](https://engineering.fb.com/2025/08/06/developer-tools/diff-risk-score-drs-ai-risk-aware-software-development-meta/) (Aug 6, 2025).
- Adams et al., [Automating Low-Risk Code Review at Meta: RADAR](https://arxiv.org/html/2605.30208) (arXiv 2026; ASE 2026).
- Sun et al., [CORA: Config Risk Analyzer](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ESEM.2026.86) (ESEM 2026).
- Kurup et al., [Deployment Risk Assessment Using Diff-Aware Features: A Case Study at Prime Video](https://arxiv.org/abs/2607.06766) (arXiv Jul 2026).
- Sayedsalehi, Rigby and Mockus, [DRS-OSS: Practical Diff Risk Scoring with LLMs](https://arxiv.org/html/2511.21964v2) (arXiv, v2 Jan 2026).
- Arulpragasam et al., [SENTRY: Deterministic, Intelligent Risk Assessment for IT Change Management](https://arxiv.org/pdf/2608.21203) (arXiv 2026, RBC).
- Liu et al., [Aegis: Proactive Change Risk Detection in Production Cloud Systems: ByteDance's Experience](https://api.crossref.org/works/10.1145%2F3767295.3803614) (EuroSys 2026; metadata only).

**Rollout judging and attribution**
- Li et al., [Gandalf](https://www.usenix.org/conference/nsdi20/presentation/li) (NSDI 2020); [PDF](https://web.eecs.umich.edu/~ryanph/paper/gandalf-nsdi20.pdf).
- Google, [Canary Analysis Service](https://cacm.acm.org/practice/canary-analysis-service) (CACM practice article).
- Google Cloud, [Introducing Kayenta](https://cloud.google.com/blog/products/gcp/introducing-kayenta-an-open-automated-canary-analysis-tool-from-google-and-netflix) (Apr 10, 2018).
- Lindon, Sanden and Shirikian, [Rapid Regression Detection in Software Deployments through Sequential Testing](https://arxiv.org/pdf/2205.14762) (Netflix, arXiv 2022).
- Meta, [FBDetect: Catching Tiny Performance Regressions at Hyperscale](https://tangchq74.github.io/FBDetect-SOSP24.pdf) (SOSP 2024).
- Li et al., [MagmaScope](https://conf.researchr.org/details/icse-2026/icse-2026-software-engineering-in-practice/47/MagmaScope-Identifying-Root-Cause-Changes-for-Emergency-Incident-in-Large-Scale-Clou) (ICSE 2026 SEIP).

**Practice and metrics**
- Google SRE, [Tenets of SRE](https://oreilly.com/ideas/tenets-of-sre).
- DORA, [Streamlining change approval](https://dora.dev/capabilities/streamlining-change-approval/).
- CD Foundation, [The DORA 4 key metrics become 5](https://cd.foundation/blog/2025/10/16/dora-5-metrics/) (Oct 16, 2025).

## ***Related Notes***
---
*Change risk analytics decides which changes get scrutiny; these notes cover how changes are staged, how failures are detected and contained, and the statistics shared with chaos experiments.*

- [[Safe Configuration Rollout]] — Staging, bake times, last known good and emergency paths; the mechanics this note's gates and judges plug into.
- [[Feature Flag Systems]] — Flags as config changes that need their own risk scoring and staging.
- [[Fault Injection and Chaos Engineering]] — Canary-versus-control experiments, Kayenta, and why small blast radius means little statistical power.
- [[Trace Analysis and Root Cause Localization]] — Localizing the service or call behind an incident from traces, the step that precedes blaming a change.
- [[Performance Regression Detection]] — Finding tiny, lasting CPU and latency shifts across the fleet and tying them to changes (FBDetect, change-point detection, sequential canaries).
- [[Health Checking and Capacity Floors]] — The health signals rollouts are judged on, and how they report "healthy" too soon.
- [[Gray and Fail-Slow Failures]] — Partial and slow failures that canaries and correlation miss.
- [[Zonal Isolation and Cell-Based Architecture]] — The cells and zones that rollout waves move through.
- [[Fleet Health and Hardware Screening]] and [[Silent Data Corruption]] — Hardware-specific faults that look like a bad change.
- [[Drift Detection for Derived Data]] — Catching generated data that changed without a reviewed diff.
- [[Reliability Patterns]] — What keeps a bad change from cascading once it is out.
- [[Parameter-Efficient Fine-Tuning]] — QLoRA and LoRA, used to fine-tune diff risk models on one GPU.
