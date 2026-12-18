---
tags:
  - distributed-systems
  - frontier
  - drive-failure-prediction
  - smart
  - storage
  - reliability
  - proactive-repair
  - machine-learning
status: complete
sources:
  - https://en.wikipedia.org/wiki/Self-Monitoring,_Analysis_and_Reporting_Technology
  - https://jmlr.org/papers/v6/murray05a.html
  - https://www.usenix.org/legacy/event/fast07/tech/full_papers/pinheiro/pinheiro_html/index.html
  - https://www.backblaze.com/blog/what-smart-stats-indicate-hard-drive-failures/
  - https://nbjl.nankai.edu.cn/_upload/article/files/b8/df/788a01c9442a8597ae8379cb37f1/9d09cee5-cda4-4c0f-9a9b-23405f2b9aba.pdf
  - https://arxiv.org/pdf/1707.01952
  - https://microsoft.com/en-us/research/uploads/prod/2018/04/DiskErrorPrediction_cameraReady_final.pdf
  - https://www.usenix.org/conference/atc18/presentation/xu-yong
  - https://shenzr.github.io/publications/fastpr-dsn19.pdf
  - https://www.cse.cuhk.edu.hk/~pclee/www/pubs/tpds22fastpr.pdf
  - https://weisongshi.org/papers/lu20-diskfailure.pdf
  - https://www.usenix.org/conference/fast20/presentation/lu
  - https://www.usenix.org/system/files/fast23-zhang-yuqi.pdf
  - https://usenix.org/system/files/atc24-zhang-yuqi.pdf
  - https://www.usenix.org/system/files/fast26-wang-shuyang.pdf
  - https://www.usenix.org/system/files/osdi26-akewar.pdf
  - https://www.backblaze.com/blog/backblaze-drive-stats-academic-ai-ml-research/
  - https://ir.backblaze.com/news/news-details/2026/Backblaze-Publishes-2025-Drive-Stats-Report-13-Years-of-Data-Show-a-Growing-Healthier-Drive-Fleet/default.aspx
  - https://arxiv.org/pdf/2611.27122
  - https://arxiv.org/pdf/2610.11114
created: 2026-12-13
updated: 2026-12-13
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What SMART Is and Is Not|What SMART Is and Is Not]]
    - [[#Base Rates: Why 0.1% False Alarms Is Too Many|Base Rates: Why 0.1% False Alarms Is Too Many]]
    - [[#Prediction as a Lower Failure Rate|Prediction as a Lower Failure Rate]]
    - [[#Lead Time and the Migration Window|Lead Time and the Migration Window]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Signals|Signals]]
    - [[#Labels and Honest Evaluation|Labels and Honest Evaluation]]
    - [[#Models: Thresholds, Trees, Sequences, LLMs|Models: Thresholds, Trees, Sequences, LLMs]]
    - [[#Ranking Instead of Classifying|Ranking Instead of Classifying]]
    - [[#Acting on a Prediction|Acting on a Prediction]]
    - [[#Proactive Repair in Erasure-Coded Storage|Proactive Repair in Erasure-Coded Storage]]
    - [[#Prediction Inside Durability Models|Prediction Inside Durability Models]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Drive failure prediction tries to spot a disk or SSD that will fail soon, so the system can copy its data off before it dies. That turns a failure into a planned migration and shortens the window in which a second failure loses data. The hard parts are not the model: they are base rates, honest evaluation, and what to do with an alert that is usually wrong.*

- **SMART is a weak signal on its own.** Drives report counters such as reallocated and pending sectors. A first scan error made a drive 39 times more likely to fail within 60 days, but over 56% of failed drives at Google had none of the four strongest counters and over 36% had zero counts on every SMART variable ([Pinheiro, Weber and Barroso, FAST 2007](https://www.usenix.org/legacy/event/fast07/tech/full_papers/pinheiro/pinheiro_html/index.html)).
- **Warnings still sort risk.** In 13 years of Backblaze data, drives with a SMART warning failed at 16.27% per drive-year against 0.40% for clear drives; a warning raised one-year AUC from 0.64 to 0.73, and gradient-boosted trees reached 0.74 at one year and 0.83 at 90 days while predicting about 19% and 22% too many failures ([Amer and Long, arXiv 2611.27122](https://arxiv.org/pdf/2611.27122)).
- **Base rates dominate.** At Azure only about 3 disks in 10,000 go bad per day, so even a 0.1% false positive rate means roughly nine of every ten alerts are healthy disks (worked out below from [Xu et al., ATC 2018](https://microsoft.com/en-us/research/uploads/prod/2018/04/DiskErrorPrediction_cameraReady_final.pdf)).
- **More than SMART helps.** Adding hourly performance metrics and location to SMART let a CNN-LSTM reach 0.95 MCC at a 10-day horizon on about 380,000 drives (0.77 for the next best method, random forest), and the authors note that "SMART attributes do not always have the strong predictive capability" ([Lu et al., FAST 2020](https://weisongshi.org/papers/lu20-diskfailure.pdf)); Azure's CDEF added system events like file-system errors and ranks disks by cost ([Xu et al.](https://microsoft.com/en-us/research/uploads/prod/2018/04/DiskErrorPrediction_cameraReady_final.pdf)).
- **The payoff is in repair.** Copying data off a soon-to-fail node, mixed with parallel reconstruction, cut repair time by up to 42.6% and 71.7% against migration-only and reconstruction-only ([FastPR, DSN 2019](https://shenzr.github.io/publications/fastpr-dsn19.pdf)); an October 2026 design adds switch aggregation for at least 47.83% more ([IAPRepair](https://arxiv.org/pdf/2610.11114)).
- **Now (Dec 2026):** SSD predictors in production favour precision over recall (FailureMiner: 82.2% precision, 29.6% recall, running over 350,000 SSDs at Tencent for over a year; [FAST 2026](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf)); LLMs enter as explainers over compressed SMART patterns ([SMARTTalk, OSDI 2026](https://www.usenix.org/system/files/osdi26-akewar.pdf)); and survival work says the drive *model* explains more risk than any single drive's counters ([Amer and Long](https://arxiv.org/pdf/2611.27122)).

## ***The Problem***
---
*A storage system loses data when enough failures overlap a repair. If you knew which drive would fail next week, you could move its data now, at your own pace, and the overlap would never happen. The question is how well you can know that, and what a wrong guess costs.*

Every large fleet replaces drives daily. Backblaze's fleet of 344,196 drives ran at a 1.36% annualized failure rate in 2025 ([Backblaze, Feb 2026](https://ir.backblaze.com/news/news-details/2026/Backblaze-Publishes-2025-Drive-Stats-Report-13-Years-of-Data-Show-a-Growing-Healthier-Drive-Fleet/default.aspx)), which is roughly 4,700 failures a year, or about 13 a day. Each one starts a repair, and [[Durability Modeling]] shows that data loss depends on how long those repairs take and whether more failures land inside them.

A reactive repair has three costs:

- **It starts late.** Nothing happens until the drive is declared dead, and declaring too early wastes work on drives that come back ([[Durability Modeling]] covers the unavailable-versus-lost wait).
- **It reads a lot.** Under a $(k+m)$ erasure code, rebuilding one lost chunk reads $k$ chunks from other nodes ([[Erasure Coding]]). Copying from the dying drive while it still works reads one.
- **It competes.** Rebuild traffic shares disks and network with user traffic, which stretches the repair window ([[Queueing Theory for Systems]]).

Prediction promises to fix all three, but it brings its own problems. Failures are rare, so most alerts are false. Drives fail in ways their own counters do not see ([[Gray and Fail-Slow Failures]]). And a predictor that looks excellent in a paper can be far weaker on next month's data.

## ***Foundations***
---
*Four ideas carry the topic: what drives report about themselves, why rare events make alerts unreliable, how a predictor changes the failure rate a durability model sees, and why an alert is useless unless it arrives earlier than the data takes to copy.*

### What SMART Is and Is Not

SMART (Self-Monitoring, Analysis and Reporting Technology) grew out of IBM's 1992 predictive failure analysis, which reported only "device is OK" or "drive is likely to fail soon", and Compaq's IntelliSafe, placed in the public domain in May 1995 ([Wikipedia](https://en.wikipedia.org/wiki/Self-Monitoring,_Analysis_and_Reporting_Technology)).

- **What the standard fixes.** Only the protocol. Each attribute has a normalized value and a vendor-set threshold on a 0 to 254 scale; crossing the threshold on a pre-failure attribute reports the drive as failing. ATA-4 (1998) dropped the required attribute table and kept only an OK or not-OK result ([Wikipedia](https://en.wikipedia.org/wiki/Self-Monitoring,_Analysis_and_Reporting_Technology)).
- **What it leaves to vendors.** What each attribute means. The same ID can mean different things on different drives, and raw values have no standard reading. NVMe SSDs instead expose one fixed 512-byte SMART/Health log with fields such as a critical-warning bitfield, percentage of life used and media errors ([Wikipedia](https://en.wikipedia.org/wiki/Self-Monitoring,_Analysis_and_Reporting_Technology)).
- **Which counters matter.** Backblaze watches five raw counters: 5 (reallocated sectors), 187 (reported uncorrectable errors), 188 (command timeouts), 197 (current pending sectors) and 198 (uncorrectable sectors). In 2016, 76.7% of its failed drives had at least one above zero, against 4.2% of working drives ([Backblaze, Oct 2016](https://www.backblaze.com/blog/what-smart-stats-indicate-hard-drive-failures/)).

| Google 2007 signal | Fail within 60 days, vs drives with zero count |
|---|---|
| First scan error | 39x |
| First offline reallocation | over 21x |
| First probational (pending) count | 16x |
| First reallocation | over 14x |

*Source: [Pinheiro, Weber and Barroso, FAST 2007](https://www.usenix.org/legacy/event/fast07/tech/full_papers/pinheiro/pinheiro_html/index.html), over 100,000 consumer drives.*

The same study is why SMART alone is not trusted: 56% of failed drives showed none of these four signals, and the authors concluded "it is unlikely that an accurate predictive failure model can be built based on these signals alone." The signals were better at describing the population than at singling out one drive. Temperature was linked to failure only at the high end and mostly for older drives ([Pinheiro et al.](https://www.usenix.org/legacy/event/fast07/tech/full_papers/pinheiro/pinheiro_html/index.html)).

### Base Rates: Why 0.1% False Alarms Is Too Many

*When failures are rare, the share of alerts that are real depends far more on the false positive rate than on the detection rate.*

$$\text{precision} = \frac{\text{TPR}\cdot p}{\text{TPR}\cdot p + \text{FPR}\cdot(1-p)}$$

*In words:* $p$ is the fraction of drives that will really fail in the window, TPR is the share of those the model flags, and FPR is the share of healthy drives it flags. Precision is the chance that a flagged drive is really failing.

*Example (Azure numbers).* CDEF's authors report that "at most only 3 disk in ten thousand disks could become faulty" per day, and their model caught 36.50% of faulty disks at a 0.1% false positive rate on one dataset ([Xu et al., ATC 2018](https://microsoft.com/en-us/research/uploads/prod/2018/04/DiskErrorPrediction_cameraReady_final.pdf)). Per 10,000 disks per day:

- True alerts: $3 \times 0.365 \approx 1.1$
- False alerts: $9{,}997 \times 0.001 \approx 10.0$
- Precision: $1.1 / 11.1 \approx 10\%$

So nine of ten alerts point at healthy disks. That is fine if the response is cheap (stop placing new VMs there, live-migrate), and ruinous if the response is "pull the drive". The same arithmetic explains Backblaze's per drive-year numbers: a warned drive fails within a year 16.27% of the time ([Amer and Long](https://arxiv.org/pdf/2611.27122)), so replacing every warned drive at once would replace about six drives per real failure.

### Prediction as a Lower Failure Rate

*A predictor that catches a fraction of failures in time, and gets their data out, removes those failures from the durability model. Because loss needs several failures at once, the gain compounds.*

$$\lambda_{\text{eff}} = \lambda\,(1 - r), \qquad r = \text{TPR} \times \text{MR}$$

*In words:* the effective failure rate is the raw rate times the share of failures that were *not* both predicted and fully migrated. MR, the migration rate, is the share of an at-risk drive's data that actually got copied before it died ([Li et al., SRDS 2016](https://nbjl.nankai.edu.cn/_upload/article/files/b8/df/788a01c9442a8597ae8379cb37f1/9d09cee5-cda4-4c0f-9a9b-23405f2b9aba.pdf)). Basak and Katz model the same effect with $\lambda(1-\text{TPR})$ ([arXiv 1707.01952](https://arxiv.org/pdf/1707.01952)).

In the simple Markov model, a group that survives $m$ failures has $\text{MTTDL} \propto \mu^m / \lambda^{m+1}$ ([[Durability Modeling]]), so

$$\frac{\text{MTTDL}_{\text{with prediction}}}{\text{MTTDL}_{\text{without}}} = (1-r)^{-(m+1)}$$

*Example (my arithmetic under that model, independent exponential failures).* A double-parity group ($m = 2$) with $r = 0.5$ gains $2^3 = 8\times$. With $r = 0.78$ it gains $(1/0.22)^3 \approx 94\times$. That knee is what Basak and Katz report: for 100,000 disks in (8+2) RAID6, MTTDL stays flat at low TPR and passes five years at about 0.78 TPR with 5-hour repairs, or about 0.88 with 10-hour repairs; at 5-hour repairs, going from 85% to 95% TPR raised RAID6 MTTDL from $2.61\times10^3$ to $6.91\times10^6$ days ([arXiv 1707.01952](https://arxiv.org/pdf/1707.01952)). The model assumes independent failures, which [[Durability Modeling]] shows is the weakest assumption of all.

### Lead Time and the Migration Window

*An alert helps only if it comes earlier than the time needed to copy the drive's data away. Otherwise the predicted failure still lands mid-repair.*

- **How long a copy takes.** *Illustrative:* a 20 TB hard drive read at 250 MB/s takes $20\times10^{12} / 2.5\times10^8 = 80{,}000$ s, about 22 hours, before any user traffic competes for the disk.
- **What lead time models give.** CDEF found disk errors appear on average 15.8 days before complete failure ([Xu et al.](https://microsoft.com/en-us/research/uploads/prod/2018/04/DiskErrorPrediction_cameraReady_final.pdf)). Lu et al. chose a 10-day horizon, with MCC falling to 0.89 at 15 days ([FAST 2020](https://weisongshi.org/papers/lu20-diskfailure.pdf)). For SSDs, FailureMiner's alarms vary by cause: 51% of NAND-uncorrectable alarms failed within a week, while 71% of DRAM alarms failed more than 30 days later ([FAST 2026](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf)).
- **Why accuracy is not enough.** Li et al. show the share of at-risk data actually saved falls as migration slows: for one model, MR dropped from 95.11% to 78.54% as the transfer rate fell. With only an hour of warning, at-risk data "could not be completely protected, even if they have been detected", so they give faster migration to drives predicted to die sooner ([SRDS 2016](https://nbjl.nankai.edu.cn/_upload/article/files/b8/df/788a01c9442a8597ae8379cb37f1/9d09cee5-cda4-4c0f-9a9b-23405f2b9aba.pdf)).

## ***How We Got Here***
---
*Prediction went from vendor thresholds inside the drive, to statistical tests on SMART, to large field studies that showed SMART's limits, to fleet-scale models with system and performance signals, and now to SSD telemetry, survival models and LLM explanations.*

```mermaid
timeline
    title Drive failure prediction
    1992 : IBM predictive failure analysis in disk arrays
    1995 : Compaq IntelliSafe becomes SMART
    2005 : Murray et al. beat drive thresholds with ML on SMART
    2007 : Google and CMU field studies show SMART's limits
    2016 : Backblaze publishes its five SMART counters
         : Li et al. measure data saved, not accuracy
    2018 : Azure CDEF ranks disks and live-migrates VMs
    2019 : FastPR couples migration and reconstruction
    2020 : Lu et al. add performance and location signals
    2023 : SSD telemetry predictors at Samsung, Tencent, Alibaba data
    2026 : FailureMiner in production, SMARTTalk LLM explanations
         : Amer and Long survival models on 13 years of data
         : IAPRepair adds in-network aggregation
```

| Year | What changed | Why it mattered | Source |
|---|---|---|---|
| 1992 to 1998 | **Threshold SMART.** Drive firmware compares counters with vendor thresholds and reports OK or failing; ATA-4 keeps only the verdict | Simple and built in, but tuned by vendors to avoid false alarms, so it misses most failures | [Wikipedia](https://en.wikipedia.org/wiki/Self-Monitoring,_Analysis_and_Reporting_Technology) |
| 2005 | **Statistics on SMART.** Multiple-instance naive Bayes, SVMs and rank-sum tests perform "considerably better than the threshold method currently implemented in drives" at low false alarm rates | Showed the raw counters hold more than the vendor verdict | [Murray, Hughes and Kreutz-Delgado, JMLR 2005](https://jmlr.org/papers/v6/murray05a.html) |
| 2007 | **Field data.** Google's 100,000-drive study: strong signals but 56% of failures with none of them | Ended hopes for SMART-only prediction of single drives; see also [[Fleet Health and Hardware Screening]] | [Pinheiro et al.](https://www.usenix.org/legacy/event/fast07/tech/full_papers/pinheiro/pinheiro_html/index.html) |
| 2016 | **Better metrics.** Migration rate and mismigration rate: a model with lower accuracy can save more data (GBRT MR 87.54% vs RNN 78.54%) with fewer needless moves | Judges a predictor by data saved, tying it to the repair system | [Li et al., SRDS 2016](https://nbjl.nankai.edu.cn/_upload/article/files/b8/df/788a01c9442a8597ae8379cb37f1/9d09cee5-cda4-4c0f-9a9b-23405f2b9aba.pdf) |
| 2018 | **Production at cloud scale.** Azure's CDEF uses SMART plus system signals, a cost-sensitive ranking and drift-aware feature selection; it avoids allocating VMs to risky disks and live-migrates VMs away, saving "around 63k minutes of VM downtime per month" | First widely cited deployed loop with an explicit cost of false alarms | [Xu et al., ATC 2018](https://microsoft.com/en-us/research/uploads/prod/2018/04/DiskErrorPrediction_cameraReady_final.pdf) |
| 2019 | **Predictive repair.** FastPR moves a soon-to-fail node's chunks and reconstructs others in parallel | Turned prediction into faster repair in erasure-coded storage | [Shen, Li and Lee, DSN 2019](https://shenzr.github.io/publications/fastpr-dsn19.pdf) |
| 2020 | **Beyond SMART.** Performance and location features on about 380,000 drives in 64 sites | "SMART attributes do not always have the strong predictive capability" | [Lu et al., FAST 2020](https://weisongshi.org/papers/lu20-diskfailure.pdf) |
| 2023 to 2026 | **SSD telemetry.** Multi-view forests, mutation similarity, joint key decisions; precision over 80%, recall about 30% | SSDs fail by cause (NAND, DRAM, capacitor), each with its own warning time ([[SSD Failure Modes and Telemetry]]) | [MVTRF](https://www.usenix.org/system/files/fast23-zhang-yuqi.pdf), [MSFRD](https://usenix.org/system/files/atc24-zhang-yuqi.pdf), [FailureMiner](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf) |

## ***How It Works***
---
*A predictor is a pipeline: collect signals per drive, build features over a time window, score each drive, pick which drives to act on, and act in a way whose cost fits the chance the alert is wrong. Each stage has its own pitfalls.*

```mermaid
flowchart LR
    A["Drive telemetry<br/>SMART or NVMe log"] --> D["Features over a window<br/>(levels, histograms, trends)"]
    B["System events<br/>FS errors, resets, timeouts"] --> D
    C["Performance and location<br/>latency, server, rack"] --> D
    D --> E["Model<br/>trees, sequence nets, survival"]
    E --> F["Rank by risk<br/>and cost"]
    F --> G{"Cheap action?"}
    G -->|yes| H["Stop new placement<br/>live-migrate, drain"]
    G -->|high risk| I["Proactive repair<br/>migrate + reconstruct"]
    I --> J["Retire or test drive"]
    H --> K["Keep watching"]
```

### Signals

*SMART counters are the baseline. The gains in the last decade came from signals outside the drive's own self-report.*

| Signal | Examples | What it adds | Source |
|---|---|---|---|
| HDD SMART | 5, 187, 188, 197, 198; scan errors; pending sectors | Media wear and bad sectors | [Backblaze](https://www.backblaze.com/blog/what-smart-stats-indicate-hard-drive-failures/), [Pinheiro et al.](https://www.usenix.org/legacy/event/fast07/tech/full_papers/pinheiro/pinheiro_html/index.html) |
| SSD telemetry | Up to 85 vendor attributes on Samsung PM9A3 drives; NAND, DRAM and capacitor health | Cause-specific signals with different warning times ([[SSD Failure Modes and Telemetry]]) | [FailureMiner](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf), [MSFRD](https://usenix.org/system/files/atc24-zhang-yuqi.pdf) |
| System events | File-system errors, device resets | Errors the host sees before the drive admits them | [CDEF](https://microsoft.com/en-us/research/uploads/prod/2018/04/DiskErrorPrediction_cameraReady_final.pdf) |
| Performance | 12 disk-level and 18 server-level metrics, hourly | Slowdowns that precede failure; ties to [[Gray and Fail-Slow Failures]] | [Lu et al.](https://weisongshi.org/papers/lu20-diskfailure.pdf) |
| Location | Site, room, rack, server | Shared environment and correlated risk | [Lu et al.](https://weisongshi.org/papers/lu20-diskfailure.pdf) |
| Drive model and age | Model ID, power-on time | Population risk; model moves risk more than lifetime shape | [Amer and Long](https://arxiv.org/pdf/2611.27122) |

On CDEF's data, average TPR was 27.6% with SMART alone, 30.3% with system signals added, and 35.8% after pruning features that did not hold up over time ([Xu et al.](https://microsoft.com/en-us/research/uploads/prod/2018/04/DiskErrorPrediction_cameraReady_final.pdf)).

### Labels and Honest Evaluation

*Most of the gap between papers and production comes from how a model is tested, not which model it is.*

- **What counts as "failed".** Backblaze counts proactive removals of drives that showed "evidence of failing soon" as failures ([Amer and Long](https://arxiv.org/pdf/2611.27122)), so a predictor trained on that data partly learns the operator's own replacement rules. MSFRD counts an alarm as true if it comes within a month of the failure report ([ATC 2024](https://usenix.org/system/files/atc24-zhang-yuqi.pdf)).
- **Split by time, not at random.** CDEF reached 91.64% TPR under cross-validation but 36.50% when trained on the past and tested on the future; the authors argue only the second is realistic ([Xu et al.](https://microsoft.com/en-us/research/uploads/prod/2018/04/DiskErrorPrediction_cameraReady_final.pdf)). SMARTTalk splits by calendar month for the same reason ([OSDI 2026](https://www.usenix.org/system/files/osdi26-akewar.pdf)).
- **Pick metrics that match the action.** With extreme class imbalance, accuracy is meaningless. SSD papers report precision, recall and F0.5, which weights precision twice as much as recall because false alarms cost real work ([FailureMiner](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf)). Li et al. go further and measure data saved ([SRDS 2016](https://nbjl.nankai.edu.cn/_upload/article/files/b8/df/788a01c9442a8597ae8379cb37f1/9d09cee5-cda4-4c0f-9a9b-23405f2b9aba.pdf)).
- **Check calibration as well as ranking.** Amer and Long's boosted model was best at ranking single drives but predicted about 19% too many failures at one year; they conclude that ranking risky drives and forecasting how many drives to buy need separate checks ([arXiv 2611.27122](https://arxiv.org/pdf/2611.27122)).

### Models: Thresholds, Trees, Sequences, LLMs

| Family | Example | Reported result | Source |
|---|---|---|---|
| Vendor thresholds | Built-in SMART status | Conservative, misses most failures | [Wikipedia](https://en.wikipedia.org/wiki/Self-Monitoring,_Analysis_and_Reporting_Technology), [Murray et al.](https://jmlr.org/papers/v6/murray05a.html) |
| Gradient-boosted trees | CDEF (FastTree ranking) | AUC 0.93 vs 0.85 random forest on one dataset | [Xu et al.](https://microsoft.com/en-us/research/uploads/prod/2018/04/DiskErrorPrediction_cameraReady_final.pdf) |
| Gradient-boosted trees | Amer and Long on Backblaze | AUC 0.74 (1 year), 0.83 (90 days) | [arXiv 2611.27122](https://arxiv.org/pdf/2611.27122) |
| Sequence networks | CNN-LSTM with SMART, performance, location | MCC 0.95 at 10 days, vs 0.77 for random forest | [Lu et al.](https://weisongshi.org/papers/lu20-diskfailure.pdf) |
| Multi-view forests | MVTRF on SSD telemetry | +46.1% precision, +57.4% recall on average vs four methods | [FAST 2023](https://www.usenix.org/system/files/fast23-zhang-yuqi.pdf) |
| Mutation similarity | MSFRD | 0.82 precision, 0.33 recall, 0.62 F0.5 | [ATC 2024](https://usenix.org/system/files/atc24-zhang-yuqi.pdf) |
| Mined rules from forests | FailureMiner | 82.2% precision, 29.6% recall, F0.5 0.61 at Tencent | [FAST 2026](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf) |
| LLM over compressed patterns | SMARTTalk | F0.5 0.78 vs 0.75 for the best baseline on Alibaba MB1 | [OSDI 2026](https://www.usenix.org/system/files/osdi26-akewar.pdf) |

Three patterns stand out. Trees remain the workhorse because they handle mixed, sparse counters and can be read. Lu et al. found "no single machine learning model is a winner across all scenarios" ([FAST 2020](https://weisongshi.org/papers/lu20-diskfailure.pdf)). And interpretability keeps coming back: FailureMiner reduced a random forest with 117,404 decisions to three strong "joint key decisions" that operators can check ([FAST 2026](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf)).

**SMARTTalk in brief.** Feeding raw SMART tables to an LLM fails: the paper says they "obscure temporal structure, overwhelm token budgets, and cause models to hallucinate trends", and raw prompting scored F0.5 near zero. SMARTTalk instead cuts each 30-day window into 5-day patches, clusters them into 16 per-attribute and 8 cross-attribute patterns with small self-supervised encoders, turns them into short phrases such as "single late spike", and asks one LLM call for a status, a time-to-failure bucket, an explanation and a recommendation. Time-to-failure error was about 9 to 12 days across models. Its recall stays modest (0.30 to 0.52), and explanations were scored by an LLM judge, not by operators ([OSDI 2026](https://www.usenix.org/system/files/osdi26-akewar.pdf)).

### Ranking Instead of Classifying

*A fleet does not need a yes-or-no verdict on each drive. It needs a list ordered by risk, cut where the cost of acting equals the cost of waiting.*

CDEF ranks disks and picks the top of the list by minimizing a cost that weighs a false positive against a false negative (3:1 in its evaluation), because a false positive wastes a migration while a miss interrupts a VM ([Xu et al.](https://microsoft.com/en-us/research/uploads/prod/2018/04/DiskErrorPrediction_cameraReady_final.pdf)). The same idea runs through [[Fleet Health and Hardware Screening]], where GPU fleets rank nodes by history instead of predicting when each will fail. MSFRD rates SSDs into four levels and sends milder ones to diagnosis instead of replacement, arguing that drives with gray failures such as slowdowns should be diagnosed rather than swapped automatically ([ATC 2024](https://usenix.org/system/files/atc24-zhang-yuqi.pdf)).

### Acting on a Prediction

*The right action depends on how likely the alert is to be right. Cheap, reversible actions can run on weak signals; expensive ones need strong ones.*

| Action | Cost if the alert is false | Used by |
|---|---|---|
| Stop placing new data or VMs on the drive | Slightly less capacity | CDEF picks healthier disks for VM allocation ([Xu et al.](https://microsoft.com/en-us/research/uploads/prod/2018/04/DiskErrorPrediction_cameraReady_final.pdf)) |
| Live-migrate VMs or drain the drive | Bandwidth spent on a healthy drive | CDEF ([Xu et al.](https://microsoft.com/en-us/research/uploads/prod/2018/04/DiskErrorPrediction_cameraReady_final.pdf)) |
| Proactive repair (copy and reconstruct) | Repair traffic, then the drive can be tested and returned | FastPR, IAPRepair ([DSN 2019](https://shenzr.github.io/publications/fastpr-dsn19.pdf), [arXiv 2610.11114](https://arxiv.org/pdf/2610.11114)) |
| Investigate, then schedule replacement | Operator time | Backblaze: a nonzero counter "is a trigger for investigation", judged with RAID and system logs ([Backblaze](https://www.backblaze.com/blog/what-smart-stats-indicate-hard-drive-failures/)) |
| Replace now | A drive and a technician visit | Reserved for strong evidence |

Backblaze's examples show the judgement: a drive with SMART 5 at 10 and SMART 197 at 20 is "deteriorating and should be scheduled for replacement", while one with only 197 at 5 and 198 at 20 might wait "awaiting more data" ([Backblaze](https://www.backblaze.com/blog/what-smart-stats-indicate-hard-drive-failures/)). These are control loops like any other auto-remediation ([[Reconciliation and Control Loops]]), and they need the same brakes: a predictor that suddenly flags many drives in one rack should not be allowed to drain the rack.

### Proactive Repair in Erasure-Coded Storage

*Once a node is predicted to fail, two ways to get its data out compete for different resources. The best plans run both at once.*

- **Migration** copies the soon-to-fail node's chunks straight to healthy nodes. It adds no extra traffic but is limited by that one node's bandwidth.
- **Reconstruction** rebuilds chunks from the other members of each stripe, reading $k$ chunks per lost chunk, but spreads work across the whole cluster.

FastPR schedules both together, using bipartite matching to pick which healthy nodes to read from and where to write. In analysis, proactive repair beat reactive repair by over 30% (33.1% for RS(16,12)); on a 25-instance EC2 cluster running HDFS it cut repair time by up to 42.6% against migration-only and 71.7% against reconstruction-only ([Shen, Li and Lee, DSN 2019](https://shenzr.github.io/publications/fastpr-dsn19.pdf); journal version [TPDS](https://www.cse.cuhk.edu.hk/~pclee/www/pubs/tpds22fastpr.pdf)). It assumes one soon-to-fail node at a time and does not say how much warning it needs; it simply repairs even if the node turns out healthy.

*Example (illustrative numbers).* In RS(14,10), rebuilding a 256 MB chunk reads $10 \times 256 = 2{,}560$ MB across the network; migrating it reads 256 MB from the dying node. If the node has 40,000 chunks, pure reconstruction moves about 102 TB, pure migration about 10 TB through one node's link. FastPR's split sends as much as possible through migration while the rest of the cluster reconstructs the remainder in parallel.

IAPRepair (arXiv, October 2026) observes that healthy receivers become the bottleneck and uses a Tofino programmable switch to add reconstruction partial results in the network, only for blocks that would overload a receiver. It reports at least 47.83% lower repair time than the best baseline, 53.79% to 65.49% lower than FastPR across coding parameters, and handles one to three soon-to-fail nodes; like FastPR, it is "built on existing failure prediction mechanisms" and does not measure how accurate those need to be ([IAPRepair](https://arxiv.org/pdf/2610.11114)). See [[In-Network Computing]] for the switch side.

### Prediction Inside Durability Models

*A predictor changes the numbers a durability model consumes, but only if the model is honest about correlation and the predictor is honest about lead time.*

- **What it changes.** The effective failure rate, as above, and the repair window, because a proactive repair starts before the failure and reads less.
- **What it does not.** Correlated bursts. If a whole batch of one drive model fails in a bad year, a predictor that catches 70% of single failures may still see the burst overwhelm migration bandwidth. Amer and Long find shared calendar "shocks" and that "planning for an average year is not enough" ([arXiv 2611.27122](https://arxiv.org/pdf/2611.27122)); see [[Durability Modeling]] and [[Failure Models]].
- **Where the risk sits.** The same study finds the drive *model* moves risk more than the lifetime curve chosen: warned drives were 22 times as likely to end with a failure flag as with a single removal, and 76.2% of failed drives had a warning by their last day, against 9.5% of drives still in service ([Amer and Long](https://arxiv.org/pdf/2611.27122)). Population-level risk (which model, which batch, which year) and per-drive alerts answer different questions.

## ***Where It Is Now***
---
*As of December 2026, drive prediction is a standard part of cloud fleet operations but a modest one: production SSD predictors aim for few false alarms and accept catching under a third of failures, research has moved to telemetry, survival models and LLM explanations, and the biggest gains come from coupling prediction with repair.*

- **Production SSD prediction (Feb 2026).** FailureMiner's three key decisions have monitored over 350,000 SSDs in Tencent data centers for over a year and predicted the failure of more than one hundred; offline it reaches 82.2% precision and 29.6% recall against 68.1% and 19.6% for the best earlier method ([FAST 2026](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf)).
- **LLMs as explainers (Jul 2026).** SMARTTalk shows LLMs need heavy compression of SMART data to help at all, and then roughly match the best tree models while adding a readable explanation and recommendation ([OSDI 2026](https://www.usenix.org/system/files/osdi26-akewar.pdf)).
- **Open data (Aug 2026).** More than 227 papers have used Backblaze Drive Stats as a primary dataset since 2018, with research moving from fail-or-healthy labels toward days-to-failure and time-to-failure modeling ([Backblaze, Aug 2026](https://www.backblaze.com/blog/backblaze-drive-stats-academic-ai-ml-research/)). The same post describes Backblaze running drives "until they give up the ghost", though its failure counts include proactive removals (see Labels above).
- **Survival view (Oct 2026).** Amer and Long's 13-year study gives the most careful public numbers: SMART warnings separate 16.27% from 0.40% yearly failure, the best per-drive model reaches AUC 0.74 to 0.83 but overpredicts, and forecasts for brand-new drive models can be far off (769 predicted against 126 observed over nine test years, mostly from two large Seagate models in 2020). The report is a draft (v0.1) ([arXiv 2611.27122](https://arxiv.org/pdf/2611.27122)).
- **Proactive repair (Oct 2026).** IAPRepair extends FastPR-style repair with in-network aggregation and multiple soon-to-fail nodes ([arXiv 2610.11114](https://arxiv.org/pdf/2610.11114)).
- **Beyond disks.** For GPUs, time-to-failure prediction has largely failed in production and fleets rank nodes instead ([[Fleet Health and Hardware Screening]]); for storage, slow-but-working drives are handled as fail-slow detection ([[Gray and Fail-Slow Failures]]).

## ***Trade-offs & Open Problems***
---
*Every predictor trades missed failures against false alarms, and the right balance depends on what the alert triggers. The open problems are about data, drift and joining prediction to repair and durability planning.*

| Choice | Gain | Cost |
|---|---|---|
| High precision (few alerts) | Little wasted migration or replacement | Most failures still arrive unannounced (recall about 30% in SSD work) |
| High recall (many alerts) | More failures turned into planned repairs | Repair bandwidth spent on healthy drives, which slows real repairs |
| Long horizon (30+ days) | Time for slow migration and scheduling | Lower accuracy; Lu et al.'s MCC fell from 0.95 to 0.89 going from 10 to 15 days |
| Rich signals (performance, location, events) | Large accuracy gains | Collection cost, privacy of host data, harder to move between fleets |
| Interpretable rules | Operators can trust and audit them | Possibly weaker than a full model |

Open problems:

- **Drift and new models.** Each new drive model, firmware or workload changes what counters mean. CDEF prunes features that stop generalizing ([Xu et al.](https://microsoft.com/en-us/research/uploads/prod/2018/04/DiskErrorPrediction_cameraReady_final.pdf)); SMARTTalk adds new patterns online but needs phrase dictionaries curated per dataset ([OSDI 2026](https://www.usenix.org/system/files/osdi26-akewar.pdf)); Amer and Long's forecasts for new models were far off ([arXiv 2611.27122](https://arxiv.org/pdf/2611.27122)).
- **Labels shaped by policy.** When operators pull drives on SMART warnings and count them as failures, a model learns the policy as much as the physics ([Amer and Long](https://arxiv.org/pdf/2611.27122)).
- **Missed failures with no signal.** Over a third of failed drives in Google's study showed no SMART counts at all ([Pinheiro et al.](https://www.usenix.org/legacy/event/fast07/tech/full_papers/pinheiro/pinheiro_html/index.html)); recall around 30% for SSDs means most failures still need ordinary reactive repair, so [[Erasure Coding]] and [[Anti-Entropy and Repair]] must be sized as if prediction did not exist.
- **Joining prediction to repair.** FastPR and IAPRepair assume a predictor exists and do not state how much lead time or accuracy they need ([TPDS](https://www.cse.cuhk.edu.hk/~pclee/www/pubs/tpds22fastpr.pdf), [IAPRepair](https://arxiv.org/pdf/2610.11114)). Li et al.'s data-saved metrics are the closest bridge, from 2016.
- **Correlated failures.** Predictors score drives one at a time; bursts from a bad batch or a bad year are where data is actually lost ([[Durability Modeling]]).
- **Evaluation of LLM explanations.** SMARTTalk's explanations were scored by an LLM judge, with no human operator study and no latency or cost figures ([OSDI 2026](https://www.usenix.org/system/files/osdi26-akewar.pdf)).

## ***Resources***
---
*Start with Pinheiro et al. for why SMART alone falls short, then CDEF for how a deployed system handles base rates, then Li et al. and FastPR for why the repair side decides the payoff, then Amer and Long for the 2026 state of the data.*

**Papers**
- [Machine Learning Methods for Predicting Failures in Hard Drives: A Multiple-Instance Application](https://jmlr.org/papers/v6/murray05a.html): Murray, Hughes and Kreutz-Delgado, JMLR 2005.
- [Failure Trends in a Large Disk Drive Population](https://www.usenix.org/legacy/event/fast07/tech/full_papers/pinheiro/pinheiro_html/index.html): Pinheiro, Weber and Barroso (Google), FAST 2007.
- [Being Accurate Is Not Enough: New Metrics for Disk Failure Prediction](https://nbjl.nankai.edu.cn/_upload/article/files/b8/df/788a01c9442a8597ae8379cb37f1/9d09cee5-cda4-4c0f-9a9b-23405f2b9aba.pdf): Li et al. (Nankai, Qihoo 360), SRDS 2016.
- [Significance of Disk Failure Prediction in Datacenters](https://arxiv.org/pdf/1707.01952): Basak (NetApp) and Katz (UC Berkeley), arXiv 2017.
- [Improving Service Availability of Cloud Systems by Predicting Disk Error](https://microsoft.com/en-us/research/uploads/prod/2018/04/DiskErrorPrediction_cameraReady_final.pdf): Xu et al. (Microsoft), USENIX ATC 2018 ([USENIX page](https://www.usenix.org/conference/atc18/presentation/xu-yong)).
- [FastPR: Fast Predictive Repair in Erasure-Coded Storage](https://shenzr.github.io/publications/fastpr-dsn19.pdf): Shen, Li and Lee (CUHK), DSN 2019; journal version [Fast Proactive Repair in Erasure-Coded Storage](https://www.cse.cuhk.edu.hk/~pclee/www/pubs/tpds22fastpr.pdf), IEEE TPDS.
- [Making Disk Failure Predictions SMARTer!](https://weisongshi.org/papers/lu20-diskfailure.pdf): Lu et al., FAST 2020 ([USENIX page](https://www.usenix.org/conference/fast20/presentation/lu)).
- [Multi-view Feature-based SSD Failure Prediction](https://www.usenix.org/system/files/fast23-zhang-yuqi.pdf): Zhang et al. (Samsung, Tencent), FAST 2023.
- [MSFRD: Mutation Similarity based SSD Failure Rating and Diagnosis for Complex and Volatile Production Environments](https://usenix.org/system/files/atc24-zhang-yuqi.pdf): Zhang et al. (Samsung, ByteDance), USENIX ATC 2024.
- [FailureMiner: A Joint Key Decision Mining Scheme for Practical SSD Failure Prediction and Analysis](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf): Wang et al. (Samsung, Tencent), FAST 2026.
- [SMARTTalk: Teaching SMART Logs to Talk to LLMs](https://www.usenix.org/system/files/osdi26-akewar.pdf): Akewar, Luo, Bhimani (FIU) and Madireddy (Argonne), OSDI 2026.
- [IAPRepair: In-Network Aggregation Enhanced Proactive Repair for Erasure-Coded Storage System](https://arxiv.org/pdf/2610.11114): Liu et al., arXiv, October 2026.
- [Drive Failure and Lifetime Simulation in the Backblaze Drive Statistics Corpus, 2013-2026](https://arxiv.org/pdf/2611.27122): Amer and Long (Santa Clara University), draft of October 17, 2026.

**Engineering posts and references**
- [What SMART Stats Tell Us About Hard Drives](https://www.backblaze.com/blog/what-smart-stats-indicate-hard-drive-failures/): Backblaze, October 2016. The five counters and how they are used.
- [Backblaze Drive Stats: How an Open Dataset Powers Academic and AI/ML Research](https://www.backblaze.com/blog/backblaze-drive-stats-academic-ai-ml-research/): Backblaze, August 2026.
- [Backblaze 2025 Drive Stats report](https://ir.backblaze.com/news/news-details/2026/Backblaze-Publishes-2025-Drive-Stats-Report-13-Years-of-Data-Show-a-Growing-Healthier-Drive-Fleet/default.aspx): February 2026.
- [Self-Monitoring, Analysis and Reporting Technology](https://en.wikipedia.org/wiki/Self-Monitoring,_Analysis_and_Reporting_Technology): Wikipedia, for the history and the NVMe health log.

## ***Related Notes***
---
*Drive prediction sits between fleet operations and storage reliability: it feeds the repair loop, changes the numbers a durability model uses, and shares its methods with fleet health and gray-failure detection.*

- [[Durability Modeling]] — The failure rates and repair windows that prediction changes.
- [[Fleet Health and Hardware Screening]] — Detect, quarantine and repair loops; rank-not-predict for GPU fleets.
- [[Gray and Fail-Slow Failures]] — Drives that slow down instead of dying, which SMART often misses.
- [[Erasure Coding]] — Why reconstruction reads $k$ chunks and why migration is cheaper.
- [[Anti-Entropy and Repair]] — The reactive repair loop prediction tries to get ahead of.
- [[Silent Data Corruption]] — Wrong data that no failure predictor flags.
- [[End-to-End Data Integrity]] — Scrubbing that surfaces latent errors, a signal predictors use.
- [[SSD Interference and Data Placement]] — SSD internals behind wear and telemetry.
- [[In-Network Computing]] — Programmable switches used by IAPRepair.
- [[Object Storage]] — Where proactive repair and durability targets meet in practice.
- [[Failure Models]] — Independent vs correlated failures, which predictors handle poorly.
- [[Queueing Theory for Systems]] — Repair traffic competing with user traffic.
- [[Reconciliation and Control Loops]] — Auto-remediation loops and their brakes.
- [[Health Checking and Capacity Floors]] — Keeping enough capacity while draining suspect hardware.
- [[SSD Failure Modes and Telemetry]] — Why SSDs fail by cause, what the NVMe and OCP logs report, and the warning time each cause gives.
