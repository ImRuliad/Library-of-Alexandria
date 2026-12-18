---
tags:
  - distributed-systems
  - frontier
  - storage
  - ssd
  - nvme
  - reliability
  - telemetry
  - field-studies
status: complete
sources:
  - https://research.facebook.com/file/334236058437521/a-large-scale-study-of-flash-memory-failures-in-the-field.pdf
  - https://www.usenix.org/conference/fast16/technical-sessions/presentation/schroeder
  - https://files.usenix.org/s3fs-public/cdn/fast16-papers-schroeder.pdf
  - https://usenix.org/conference/fast20/presentation/maneas
  - https://files.usenix.org/s3fs-public/cdn/fast20-maneas.pdf
  - https://www.usenix.org/system/files/login/articles/login_summer20_02_maneas.pdf
  - https://usenix.org/conference/atc19/presentation/xu
  - https://www.usenix.org/system/files/atc19-xu_0.pdf
  - https://usenix.org/conference/fast21/presentation/han
  - https://files.usenix.org/s3fs-public/cdn/fast21-han.pdf
  - https://www.usenix.org/node/280681
  - https://www.usenix.org/system/files/atc22-lu.pdf
  - https://www.usenix.org/system/files/fast26-wang-shuyang.pdf
  - https://usenix.org/conference/fast13/technical-sessions/presentation/zheng
  - https://arxiv.org/pdf/1711.11427
  - https://arxiv.org/abs/1706.08642v3
  - https://learn.microsoft.com/windows/win32/api/nvme/ns-nvme-nvme_health_info_log
  - https://www.opencompute.org/wp-content/uploads/2026/12/Datacenter-NVMe-SSD-Specification-v2.8-FINAL.pdf
  - https://www.hpe.com/us/en/services/sas-ssd-advisory.html
created: 2026-12-18
updated: 2026-12-18
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#How NAND Loses Bits|How NAND Loses Bits]]
    - [[#The Read Recovery Ladder|The Read Recovery Ladder]]
    - [[#Wear Is Measured, Not Guessed|Wear Is Measured, Not Guessed]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Failure Modes by Cause|Failure Modes by Cause]]
    - [[#Wear-Out Versus Sudden Death|Wear-Out Versus Sudden Death]]
    - [[#Power Loss and the Capacitor|Power Loss and the Capacitor]]
    - [[#Firmware Time Bombs|Firmware Time Bombs]]
    - [[#Not the Drive at All|Not the Drive at All]]
    - [[#Correlated SSD Failures|Correlated SSD Failures]]
    - [[#The NVMe SMART and Health Log|The NVMe SMART and Health Log]]
    - [[#OCP Extended Logs and Vendor Telemetry|OCP Extended Logs and Vendor Telemetry]]
    - [[#Warning Time by Cause|Warning Time by Cause]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*SSDs rarely die from wearing out. In the field they fail from bad chips, controller and DRAM faults, power-loss capacitors, firmware bugs and things outside the drive, and each cause gives a different amount of warning. Telemetry is how a fleet tells these apart, and the standard NVMe health log is too coarse to do it alone.*

- **Wear-out is rare in practice.** At NetApp, 99% of 1.4 million SSDs had not used even 1% of their rated program/erase cycles, and drives with *less* use were replaced more often ([Maneas et al., FAST 2020](https://usenix.org/conference/fast20/presentation/maneas)). At Google, age mattered independently of wear ([Schroeder et al., FAST 2016](https://www.usenix.org/conference/fast16/technical-sessions/presentation/schroeder)).
- **Uncorrectable errors are common, replacements are not.** 20% to 63% of Google's drives saw at least one uncorrectable error in four years (over 80% for two eMLC models), yet most models had only 4% to 6% of drives replaced in that time ([Schroeder et al.](https://files.usenix.org/s3fs-public/cdn/fast16-papers-schroeder.pdf)).
- **Infant mortality is long and correlated.** NetApp saw failure rates rise for 12 to 15 months and stay 2 to 3 times higher than later in life, and 46% of consecutive replacements in a RAID group came within a day of the previous one ([Maneas et al.](https://www.usenix.org/system/files/login/articles/login_summer20_02_maneas.pdf)).
- **Each cause warns differently.** At Tencent, 51% of drives flagged for NAND uncorrectable errors failed within a week, while 71% of drives flagged for DRAM errors failed more than 30 days later; capacitor health that drops to zero under heavy load means failure within a week ([FailureMiner, FAST 2026](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf)).
- **NVMe SSDs fail slow more than they fail stop.** At Alibaba, 1.41% of NVMe SSDs had slowdowns of at least 2x for 5 minutes against 0.20% of hard drives, and only about 0.22% of fail-slow drives went on to fail outright ([Lu et al., ATC 2022](https://www.usenix.org/system/files/atc22-lu.pdf)).
- **Now (Dec 2026):** the OCP Datacenter NVMe SSD Specification v2.8 (Nov 17, 2026) requires extended health, latency-monitor, error-recovery and host- and controller-initiated telemetry logs ([OCP](https://www.opencompute.org/wp-content/uploads/2026/12/Datacenter-NVMe-SSD-Specification-v2.8-FINAL.pdf)), and production predictors read 85 vendor telemetry attributes instead of the 24 in standard SMART ([FailureMiner](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf)).

## ***The Problem***
---
*Storage systems are designed around how drives fail: how often, how suddenly, and how many at once. Most of that design came from hard drives, and SSDs break the assumptions in ways that matter for repair, redundancy and alerting.*

A hard drive is mostly a mechanical device whose decline often shows up as bad sectors ([[Drive Failure Prediction]] covers the SMART counters for that). An SSD is a small computer: a controller running firmware, a DRAM cache holding the mapping table, NAND chips that leak charge, and capacitors that hold enough energy to flush the cache when power drops ([[Flash and Log-Structured File Systems]] covers the NAND and the flash translation layer). Any of these parts can end the drive, and they fail on very different clocks.

That matters in three places:

- **Repair planning.** [[Durability Modeling]] needs failure rates and repair windows. If failures come in bursts, from a firmware bug or a bad batch, independent-failure models overstate durability.
- **Alerting.** A predictor that waits for media errors gets a week of warning on NAND failures but nothing useful on a firmware crash ([[Drive Failure Prediction]]).
- **Latency.** An SSD that is retrying reads is not failed, but at microsecond latencies it can stall a whole cluster ([[Gray and Fail-Slow Failures]]).

So the question for a fleet is not "is this drive healthy?" but "which part is failing, and how long do I have?"

## ***Foundations***
---
*Three ideas explain most of what follows: NAND cells lose charge in predictable ways, the controller hides most of those errors behind a ladder of recovery steps, and wear is a measured quantity that the drive reports.*

### How NAND Loses Bits

*Every NAND read has raw bit errors. The question is only whether the controller can still correct them. These are the mechanisms that make raw errors grow.*

From Cai, Ghose, Haratsch, Luo and Mutlu's survey of flash errors ([arXiv 1711.11427](https://arxiv.org/pdf/1711.11427)):

| Mechanism | What happens | Why it matters |
|---|---|---|
| Program/erase cycling | Charge gets trapped in the tunnel oxide, so cell voltage distributions shift and widen | Sets endurance: about 3,000 cycles for 1x-nm MLC and about 1,000 for 1x-nm TLC |
| Data retention | Charge leaks from the cell over time | Called the dominant error source; a 1x-nm MLC cell holds only about 100 electrons |
| Cell-to-cell interference | Programming one cell raises its neighbours' voltage | Coupling grew from 0.060 at 2y-nm to 0.110 at 1x-nm |
| Read disturb | Reading a page slightly programs the unread cells around it | Grows with read count on the same block |
| Program errors | Intermediate data read during multi-step programming is wrong and gets written | A firmware-visible error, not a physical one |

The same survey notes that raw bit error rate also grows with device *age* at a fixed cycle count, which matches Google's field data below. The trend behind all of it is density: more bits per cell and smaller cells mean fewer electrons per state and narrower margins ([Cai et al., arXiv 1706.08642](https://arxiv.org/abs/1706.08642v3)).

Field data does not always match the lab. Facebook found read disturb "is not a predominant source of errors" in its fleet: a platform that read over twice as much as it wrote showed no significant difference in failures between heavy and light readers ([Meza et al., SIGMETRICS 2015](https://research.facebook.com/file/334236058437521/a-large-scale-study-of-flash-memory-failures-in-the-field.pdf)).

### The Read Recovery Ladder

*When a read has too many raw errors, the controller tries harder and harder before giving up. Each rung costs time, and each rung has its own counter in good telemetry.*

```mermaid
flowchart TD
    A["Read page"] --> B{"Hard-decision ECC<br/>corrects it?"}
    B -->|yes| OK["Return data<br/>(invisible to host)"]
    B -->|no| C["Read retry at shifted voltages,<br/>soft-decision decoding"]
    C --> D{"Corrected?"}
    D -->|yes| S["Return data<br/>OCP: Soft ECC Error Count +1"]
    D -->|no| E["Rebuild from parity across dies<br/>(XOR / superpage parity)"]
    E --> F{"Recovered?"}
    F -->|yes| X["Return data<br/>OCP: XOR Recovery Count +1"]
    F -->|no| U["Error to host<br/>NVMe: Media Errors +1<br/>OCP: Uncorrectable Read Error Count +1"]
```

*Counter names from the [OCP Datacenter NVMe SSD Specification v2.8](https://www.opencompute.org/wp-content/uploads/2026/12/Datacenter-NVMe-SSD-Specification-v2.8-FINAL.pdf) and the [NVMe health log](https://learn.microsoft.com/windows/win32/api/nvme/ns-nvme-nvme_health_info_log); recovery steps from [Cai et al.](https://arxiv.org/pdf/1711.11427).*

Two consequences follow. First, most errors never reach the host, so host-visible error counts say little about how close a drive is to the edge. Second, the middle rungs are slow, which is why a drive full of marginal pages can turn into a fail-slow drive long before it fails ([[Gray and Fail-Slow Failures]], [[Tail Latency and Hedging]]). FailureMiner found 73% of SSDs whose bad-block count rose also showed rising read retries ([FAST 2026](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf)).

### Wear Is Measured, Not Guessed

*Endurance is rated in total bytes written, but the flash sees more writes than the host sends. The drive reports both, so the ratio can be computed instead of assumed.*

$$\text{WAF} = \frac{\text{bytes written to NAND}}{\text{bytes written by host}}, \qquad \text{Percentage Used} \approx \frac{\text{P/E cycles consumed}}{\text{rated P/E cycles}}$$

*In words:* write amplification (WAF) is how many bytes the flash actually programs for each byte the host writes ([[SSD Interference and Data Placement]] explains where it comes from). Percentage Used is the drive's own estimate of rated life consumed; it can go above 100, and 100 "may not indicate an NVM subsystem failure" ([NVMe health log](https://learn.microsoft.com/windows/win32/api/nvme/ns-nvme-nvme_health_info_log)).

*Worked example (illustrative numbers).* The NVMe Data Units Written field counts thousands of 512-byte units, so a reading of $2.0\times10^{9}$ means $2.0\times10^{9} \times 512{,}000 \approx 1.02$ PB written by the host ([NVMe](https://learn.microsoft.com/windows/win32/api/nvme/ns-nvme-nvme_health_info_log)). If the OCP extended log's Physical Media Units Written field, which the spec says is usable for calculating write amplification, shows 2.3 PB ([OCP v2.8](https://www.opencompute.org/wp-content/uploads/2026/12/Datacenter-NVMe-SSD-Specification-v2.8-FINAL.pdf)), then

$$\text{WAF} = 2.3 / 1.02 \approx 2.25$$

For a 3.84 TB drive rated at 1 drive write per day for 5 years, the rated host writes are $3.84 \times 365 \times 5 \approx 7{,}000$ TB, so 1.02 PB is about 15% of the rating. The lesson from the field is that the second number is rarely the one that ends a drive (below).

Facebook found that host-reported writes "can overstate the amount of data actually written to flash chips" because of OS buffering and controller tricks, so host counters alone are a poor proxy for wear ([Meza et al.](https://research.facebook.com/file/334236058437521/a-large-scale-study-of-flash-memory-failures-in-the-field.pdf)).

## ***How We Got Here***
---
*Lab studies first predicted that SSDs would wear out on a schedule. A decade of field studies from Facebook, Google, Alibaba, NetApp and Tencent showed instead that SSDs die young, fail in groups, fail slow, and fail for reasons the standard health log cannot see. Telemetry grew to match.*

```mermaid
timeline
    title SSD failure in the field
    2013 : Power-fault tests break 13 of 15 SSDs
    2015 : Facebook - failure rate is not monotonic in wear
    2016 : Google - many uncorrectable errors, few replacements
    2017 : Cai et al. survey of flash error mechanisms
    2019 : Alibaba - 10K SSD-related system failures, a third not the SSD
         : HPE 32,768-hour firmware bug
    2020 : NetApp - 1.4M SSDs, long infant mortality, firmware matters
         : HPE 40,000-hour firmware bug
    2021 : Alibaba - correlated SSD failures in nodes and racks
    2022 : Alibaba - NVMe SSDs fail slow
    2026 : FailureMiner on 85 telemetry attributes
         : OCP Datacenter NVMe SSD spec v2.8
```

| Year | Finding | Why it mattered | Source |
|---|---|---|---|
| 2013 | 13 of 15 commodity SSDs from 5 vendors showed bit corruption, shorn or unserializable writes, metadata corruption or total failure under injected power faults | Power loss is a failure mode of its own, not just a crash | [Zheng et al., FAST 2013](https://usenix.org/conference/fast13/technical-sessions/presentation/zheng) |
| 2015 | Facebook: "SSD failure rates do not increase monotonically with flash chip wear"; they rise, fall as weak blocks retire, then rise again; the top 10% of drives cause over 80% of errors | Replaced the wear-out model with a two-population model | [Meza et al.](https://research.facebook.com/file/334236058437521/a-large-scale-study-of-flash-memory-failures-in-the-field.pdf) |
| 2016 | Google, 10 models, 6 years: raw bit error rate is "a poor predictor" of uncorrectable errors; "SLC drives are not generally more reliable than MLC drives" | Broke the lab metrics (RBER, UBER) as field predictors | [Schroeder et al.](https://files.usenix.org/s3fs-public/cdn/fast16-papers-schroeder.pdf) |
| 2019 | Alibaba, about 450,000 SSDs: 34.4% of SSD-related system failures were not caused by the SSD | Failure diagnosis has to include the slot, cable and rack | [Xu et al., ATC 2019](https://www.usenix.org/system/files/atc19-xu_0.pdf) |
| 2019 to 2020 | HPE SAS SSDs fail at exactly 32,768 and 40,000 power-on hours without a firmware update | A failure that hits every drive of an age at once | [HPE advisory](https://www.hpe.com/us/en/services/sas-ssd-advisory.html) |
| 2020 | NetApp, 1.4 million SSDs: average annual replacement 0.22%, firmware version can change it by an order of magnitude | Enterprise SSDs replace far less often than disks, but not independently | [Maneas et al.](https://files.usenix.org/s3fs-public/cdn/fast20-maneas.pdf) |
| 2021 | Alibaba, about one million SSDs: 12.9% of failures intra-node, 18.3% intra-rack | Quantified correlated SSD failure for redundancy planning | [Han et al., FAST 2021](https://files.usenix.org/s3fs-public/cdn/fast21-han.pdf) |
| 2022 | Alibaba NVMe fleet: higher replacement rate than SATA/SAS and far more fail-slow drives | Moved attention from death to slowness | [Lu et al., ATC 2022](https://www.usenix.org/system/files/atc22-lu.pdf) |
| 2026 | Tencent: cause-specific telemetry rules, each with its own warning time | Made "which part is failing" a practical question | [FailureMiner](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf) |

## ***How It Works***
---
*This section walks through each way an SSD fails, what the field data says about each, and then what telemetry exists to tell them apart and how much warning each cause gives.*

### Failure Modes by Cause

*An SSD can end because the media, the controller's memory, the power-loss circuit, the firmware or something outside it fails. The field symptom often hides which.*

| Cause | Typical symptom | Warning | Evidence |
|---|---|---|---|
| NAND (bad blocks, bad chips, uncorrectable reads) | Media errors, read-only mode, spare exhausted | Days to a week once uncorrectables start | 30% to 80% of Google drives grew bad blocks and 2% to 7% bad chips; half of drives with two bad blocks reached about 200 ([Schroeder et al.](https://files.usenix.org/s3fs-public/cdn/fast16-papers-schroeder.pdf)); [FailureMiner](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf) |
| Controller DRAM | Correctable ECC errors, then drive loss | Often over 30 days | 83% of failures flagged by DRAM rules were whole-drive loss; failure above 60% when errors span more than three addresses vs 3.7% for one ([FailureMiner](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf)) |
| Power-loss capacitor | Capacitor health falls; drive may disable its write cache | One week to two months depending on load | [FailureMiner](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf); NVMe critical warning bit 4 ([NVMe](https://learn.microsoft.com/windows/win32/api/nvme/ns-nvme-nvme_health_info_log)) |
| Firmware | Drive hangs, vanishes or fails at a fixed age | None from the drive itself | [HPE advisory](https://www.hpe.com/us/en/services/sas-ssd-advisory.html); firmware version swings replacement rates 2x to over 10x ([Maneas et al.](https://www.usenix.org/system/files/login/articles/login_summer20_02_maneas.pdf)) |
| Interconnect and PCIe | Drive unfound, link errors | Rising link error counts | PCIe error counters raise failure rates 34x and 9x ([FailureMiner](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf)); 13.9% of Alibaba fixes were cables ([Xu et al.](https://www.usenix.org/system/files/atc19-xu_0.pdf)) |
| Environment and workload | Error bursts, fail-slow | Hours to weeks | Passive heating raised idle SSD temperatures by up to 28 C and caused 57% more device errors after 128 hours ([Xu et al.](https://www.usenix.org/system/files/atc19-xu_0.pdf)) |

What the host sees is coarser. In Alibaba's NVMe fleet, failure tickets split into I/O failure 49.55%, boot failure 19.59%, SMART threshold 14.15%, link 11.07% and drive lost 5.65%, with no breakdown by component ([Lu et al.](https://www.usenix.org/system/files/atc22-lu.pdf)). In its earlier SATA study, "Drive Unfound" was 53.7% of SSD-related failures ([Xu et al.](https://www.usenix.org/system/files/atc19-xu_0.pdf)). A drive that disappears from the bus tells you nothing about why.

### Wear-Out Versus Sudden Death

*The intuitive model says an SSD wears out like a pencil. The field says most SSDs are replaced long before that, and the young ones fail most.*

```mermaid
stateDiagram-v2
    [*] --> EarlyDetection: new drive
    EarlyDetection --> EarlyFailure: weak blocks found and retired
    EarlyFailure --> UsefulLife: weak population gone
    UsefulLife --> Wearout: strong blocks near endurance
    EarlyDetection --> Failed: infant mortality
    UsefulLife --> Failed: firmware, DRAM, capacitor, chip
    Wearout --> Failed: spare exhausted
```

*Lifecycle periods from [Meza et al.](https://research.facebook.com/file/334236058437521/a-large-scale-study-of-flash-memory-failures-in-the-field.pdf); failure causes from the studies in the table above.*

- **Facebook's three periods.** Failure rate rose until about 3 TB written for 720 GB and 1.2 TB drives (10 TB for 3.2 TB drives), fell until about 15, 28 and 75 TB respectively, then rose again. The authors explain it with two block populations, a weak one that fails early and a strong one that wears out later ([Meza et al.](https://research.facebook.com/file/334236058437521/a-large-scale-study-of-flash-memory-failures-in-the-field.pdf)).
- **NetApp's long youth.** Replacement rates rose for 12 to 15 months, then declined slowly for another 6 to 12, with no rise near end of rated life because "99% of drives do not even use up 1% of their PE cycle limit". eMLC drives under 1% rated life used were replaced at 1.25x the rate of those above it ([Maneas et al.](https://www.usenix.org/system/files/login/articles/login_summer20_02_maneas.pdf)).
- **Google's age effect.** Raw errors grew with age independently of cycles, and RBER and uncorrectable rates grew roughly linearly, not exponentially, with wear ([Schroeder et al.](https://files.usenix.org/s3fs-public/cdn/fast16-papers-schroeder.pdf)).
- **NVMe is different again.** Alibaba found infant mortality "is not notable in NVMe SSD", but drives with write amplification at or below 1 had about 2.19x the average replacement rate ([Lu et al.](https://www.usenix.org/system/files/atc22-lu.pdf)).

**Replacement rates by technology.**

| Fleet | Rate | Source |
|---|---|---|
| NetApp SATA/SAS, all models | 0.22% average yearly replacement, range 0.07% to about 1.2% | [Maneas et al.](https://files.usenix.org/s3fs-public/cdn/fast20-maneas.pdf) |
| NetApp 3D-TLC vs eMLC | About 1.5x higher at similar usage | [Maneas et al.](https://www.usenix.org/system/files/login/articles/login_summer20_02_maneas.pdf) |
| Alibaba SATA, 2018 to 2019 | 1.16% annual failure overall; MLC 0.55% average; 3D-TLC models 3.29% and 3.92% | [Han et al.](https://files.usenix.org/s3fs-public/cdn/fast21-han.pdf) |
| Alibaba NVMe, 2019 to 2020 | 0.98% average, 0.69% median yearly replacement, about 2.8x the NetApp SATA/SAS figures | [Lu et al.](https://www.usenix.org/system/files/atc22-lu.pdf) |
| Google, 10 models | 4% to 6% replaced within 4 years for most models, about 10% for the worst two | [Schroeder et al.](https://files.usenix.org/s3fs-public/cdn/fast16-papers-schroeder.pdf) |

These are not directly comparable, since fleets count replacements, tickets and failures differently ([[Drive Failure Prediction]] covers how labels shape such numbers).

### Power Loss and the Capacitor

*An SSD acknowledges writes from its DRAM cache. A bank of capacitors gives it enough energy to save that cache, and its mapping table, if power fails. When the capacitors age, that promise quietly breaks.*

- **What goes wrong.** Without working power-loss protection, an acknowledged write can be lost, half-written ("shorn"), applied out of order, or the mapping table itself can be corrupted. Zheng et al. found unexpected behaviour in 13 of 15 SSDs across more than 3,000 injected power faults ([FAST 2013](https://usenix.org/conference/fast13/technical-sessions/presentation/zheng)). That breaks the ordering that [[Write-Ahead Logging]] and [[Crash Consistency]] rely on.
- **What the drive reports.** The NVMe health log has an Unsafe Shutdowns counter (power lost without a shutdown notice) and critical-warning bit 4, "the volatile memory backup device has failed" ([NVMe](https://learn.microsoft.com/windows/win32/api/nvme/ns-nvme-nvme_health_info_log)). Vendor telemetry adds a capacitor health value.
- **How fast it goes.** In FailureMiner's data, capacitor health dropping to zero under heavy workload meant failure within a week, within a month under light workload, and one to two months for a slow decline ([FAST 2026](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf)).
- **It also slows drives.** Of Alibaba's 100 slowest NVMe drives sent back to vendors, 33 had bad capacitors and 46 had bad chips ([Lu et al.](https://www.usenix.org/system/files/atc22-lu.pdf)).

### Firmware Time Bombs

*Some SSD failures are not random at all. A firmware bug tied to a counter fails every affected drive when it reaches the same value.*

HPE's advisories describe SAS SSDs that fail at 32,768 power-on hours ("3 years, 270 days, 8 hours") on firmware older than HPD8, and others at 40,000 hours ("4 years, 206 days 16 hours") on firmware older than HPD7, warning of "drive failure and data loss" without the update ([HPE](https://www.hpe.com/us/en/services/sas-ssd-advisory.html)).

*Why this is the worst case for redundancy (my reasoning, not HPE's statement).* Drives bought together and powered on together reach the same hour count within hours of each other, so every replica or parity member on those drives can fail together. 32,768 is $2^{15}$, which suggests a counter overflow, though the advisory does not give the cause. No health counter warns about it; only firmware tracking does. NetApp's data says the same in milder form: earlier firmware versions could show "an order of magnitude higher ARR than later versions", and about 70% of drives never changed firmware during the study ([Maneas et al.](https://www.usenix.org/system/files/login/articles/login_summer20_02_maneas.pdf)).

### Not the Drive at All

*Many "SSD failures" are slot, cable, backplane or rack problems. Replacing the drive does not fix them and pollutes the failure labels.*

In Alibaba's study of about 10,000 SSD-related system failures out of over 150,000 tickets, 34.4% were not caused by the SSD; plugging drives into the wrong slots caused 20.1%, cables were the fix in 13.9% and failed SSDs in 31.2%. A threshold of 17 or more interface CRC errors identified bad interconnects and cut repair time by 21.1% ([Xu et al., ATC 2019](https://www.usenix.org/system/files/atc19-xu_0.pdf)). The fail-slow hardware study reached the same conclusion across component types: about 39% of root causes were external, so "swapping the part often doesn't fix it" ([[Gray and Fail-Slow Failures]]).

### Correlated SSD Failures

*SSD failures cluster in nodes, racks, batches and firmware versions. That cluster is what loses data.*

| Study | Correlation | Source |
|---|---|---|
| NetApp | 46% of consecutive replacements in a RAID group within a day, 52% within a week | [Maneas et al.](https://www.usenix.org/system/files/login/articles/login_summer20_02_maneas.pdf) |
| Alibaba SATA | 12.9% of failures intra-node, 18.3% intra-rack (30-minute window); chance of another failure in an affected node 26.3% to 64.3% | [Han et al.](https://files.usenix.org/s3fs-public/cdn/fast21-han.pdf) |
| Alibaba NVMe | Correlation within a node up to 14.69x that of SATA SSDs, mostly at 1-day to 1-month gaps | [Lu et al.](https://www.usenix.org/system/files/atc22-lu.pdf) |

Han et al.'s trace-driven simulation found two-way replication lost data with 59.9% probability and three-way with 10.1% under these patterns, erasure coding did better than replication, and "lazy recovery is less suitable than eager recovery" ([FAST 2021](https://files.usenix.org/s3fs-public/cdn/fast21-han.pdf)). SMART was little help here: the strongest correlation with clustered failures was 0.23, for reported uncorrectable errors. NetApp's authors concluded that "correlated failures due to infant mortality are likely to be a bigger threat" than wear-out ([Maneas et al.](https://www.usenix.org/system/files/login/articles/login_summer20_02_maneas.pdf)). These are the inputs [[Durability Modeling]] and [[Erasure Coding]] need when the drives are SSDs.

### The NVMe SMART and Health Log

*Every NVMe drive exposes one fixed 512-byte health page. It is standard and easy to collect, but it reports outcomes, not causes.*

Fields from the NVMe SMART / Health Information log, as documented by [Microsoft](https://learn.microsoft.com/windows/win32/api/nvme/ns-nvme-nvme_health_info_log):

| Field | Meaning | What it tells you |
|---|---|---|
| Critical Warning bits 0 to 4 | Spare below threshold; temperature out of range; reliability degraded by media or internal errors; media read-only; volatile memory backup failed | The drive's own verdict; current state, not history |
| Available Spare / Threshold | Remaining spare blocks as 0 to 100% | Bad-block growth |
| Percentage Used | Vendor estimate of life used; may exceed 100 | Wear, which field data says rarely ends a drive |
| Data Units Read / Written | Thousands of 512-byte units | Host traffic, not NAND traffic |
| Power-On Hours, Power Cycles | Counters | Age, and exposure to hour-count firmware bugs |
| Unsafe Shutdowns | Power lost without notice | Stress on power-loss protection |
| Media and Data Integrity Errors | Unrecovered errors: uncorrectable ECC, CRC failure, LBA tag mismatch | The top rung of the recovery ladder |
| Error Information Log Entries | Lifetime count | Any command-level error |
| Warning / Critical Composite Temperature Time | Minutes above each threshold | Thermal stress |

What it lacks is what predictors need: nothing on DRAM errors, capacitor health, read retries, soft-decode rates, or link errors. Google's data shows why the obvious counter is weak: raw bit error rate did not predict uncorrectable errors, and uncorrectable errors did not track read counts, so UBER was "not meaningful" ([Schroeder et al.](https://www.usenix.org/conference/fast16/technical-sessions/presentation/schroeder)). Alibaba found SMART had "negligible correlation" with fail-slow ([Lu et al.](https://www.usenix.org/system/files/atc22-lu.pdf)).

### OCP Extended Logs and Vendor Telemetry

*Hyperscalers wrote their own requirements so that every vendor's drive reports the same deeper counters. Vendor telemetry goes further still.*

The OCP Datacenter NVMe SSD Specification, written by Meta, Microsoft, HPE, Dell and Google, requires a 512-byte SMART / Health Information Extended log (C0h) ([v2.8, Nov 17, 2026](https://www.opencompute.org/wp-content/uploads/2026/12/Datacenter-NVMe-SSD-Specification-v2.8-FINAL.pdf)). Fields include:

- **Physical Media Units Written and Read:** bytes to and from NAND, for computing write amplification.
- **Bad User NAND Blocks and Bad System NAND Blocks:** raw retired-block counts and normalized spare.
- **XOR Recovery Count, Soft ECC Error Count, Uncorrectable Read Error Count:** the rungs of the recovery ladder above.
- **End to End Correction Counts:** detected and corrected end-to-end errors ([[End-to-End Data Integrity]]).

The same spec requires an Error Recovery log, a Latency Monitor log, a Hardware Component log, a Telemetry String log, and both host-initiated and controller-initiated telemetry logs, with controller-initiated captures carrying a vendor-specific reason code. Counters must persist across power cycles and saturate instead of wrapping, and the health logs must refresh at least every ten minutes ([OCP v2.8](https://www.opencompute.org/wp-content/uploads/2026/12/Datacenter-NVMe-SSD-Specification-v2.8-FINAL.pdf)).

Vendor telemetry is richer again. Samsung PM9A3 drives at Tencent expose 85 telemetry attributes against 24 in standard SMART logs, including NAND uncorrectables, DRAM correctable ECC errors, capacitor health, PCIe error counters, bad blocks, read retries and end-to-end errors ([FailureMiner](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf)). The trade-off is portability: vendor attributes differ between models, which is the drift problem [[Drive Failure Prediction]] describes.

### Warning Time by Cause

*Lead time is what turns a prediction into a safe migration. For SSDs it depends on which part is failing.*

| Signal (FailureMiner joint decision) | What happened after the alarm | Source |
|---|---|---|
| NAND uncorrectable errors with rising reads | 51% failed within a week; 76% of those were handled within two days | [FAST 2026](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf) |
| DRAM correctable errors spreading to new addresses | 71% failed more than 30 days later | [FAST 2026](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf) |
| Capacitor health falling | Within a week (heavy load) to two months (slow decline) | [FAST 2026](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf) |
| Fail-slow episodes | Rarely led to outright failure: 10 drives, about 0.22%, after a mean of 73 days | [Lu et al.](https://www.usenix.org/system/files/atc22-lu.pdf) |
| Firmware hour-count bug | No device signal; only inventory of firmware and power-on hours | [HPE](https://www.hpe.com/us/en/services/sas-ssd-advisory.html) |

*Worked example (illustrative numbers).* A 7.68 TB SSD drained at 1 GB/s takes $7.68\times10^{12} / 10^{9} \approx 7{,}700$ s, about two hours. A NAND alarm with a week of warning is ample; the catch is the other 49% of NAND alarms that do not fail within a week, and the base-rate arithmetic in [[Drive Failure Prediction]] that makes most alarms false. A DRAM alarm leaves a month, so the right action is to stop placing new data there and drain at leisure, not to pull the drive. A firmware time bomb gives zero device warning, so the only defence is an inventory that knows which drives run which firmware and how many hours they have.

## ***Where It Is Now***
---
*As of December 2026, the field has moved from asking whether SSDs wear out to asking which component is failing. Standards have caught up with deeper counters, production predictors read vendor telemetry, and fail-slow is treated as a failure mode in its own right.*

- **OCP v2.8 (Nov 17, 2026).** The hyperscaler SSD spec now requires the extended health, error-recovery, latency-monitor, hardware-component and telemetry-string logs, plus host- and controller-initiated telemetry, with counters that persist and saturate ([OCP](https://www.opencompute.org/wp-content/uploads/2026/12/Datacenter-NVMe-SSD-Specification-v2.8-FINAL.pdf)). Earlier 2026 work on the NVMe standard itself is in [[NVMe and User-Space Storage]].
- **Cause-specific prediction in production (Feb 2026).** FailureMiner turned a random forest with 117,404 decisions into a few rules by cause and ran them over 350,000 Tencent SSDs for over a year ([FAST 2026](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf)); the model side is in [[Drive Failure Prediction]], along with SMARTTalk's LLM explanations (OSDI 2026).
- **Fail-slow as a first-class failure.** Alibaba's NVMe data, with fail-slow drives about 6x as common as among hard drives at a 5-minute threshold and 51x at 60 minutes, made slowness a fleet metric ([Lu et al.](https://www.usenix.org/system/files/atc22-lu.pdf)); detection and tolerance are covered in [[Gray and Fail-Slow Failures]].
- **Denser NAND keeps raising the stakes.** Field data so far shows 3D-TLC replaced more often than eMLC (1.5x at NetApp; 3.3% to 3.9% vs 0.55% at Alibaba in 2018 to 2019) ([Maneas et al.](https://www.usenix.org/system/files/login/articles/login_summer20_02_maneas.pdf), [Han et al.](https://files.usenix.org/s3fs-public/cdn/fast21-han.pdf)). I found no comparable public field study of QLC datacenter SSDs as of December 2026.
- **The public data is old.** The largest open field studies of SSD failure (Google, Facebook, NetApp, Alibaba) cover drives deployed between about 2010 and 2021, so current PCIe Gen5 drives are mostly described only in vendor and hyperscaler papers.

## ***Trade-offs & Open Problems***
---
*The tensions are between standard and rich telemetry, between acting early and acting right, and between treating drives as independent and planning for the clusters that actually lose data.*

| Choice | Gain | Cost |
|---|---|---|
| Standard NVMe health log only | Every drive, every vendor, no integration work | Outcomes, not causes; little warning on DRAM, capacitor and firmware failures |
| OCP extended logs | Same deeper counters across vendors | Only on drives built to the spec |
| Vendor telemetry | Cause-specific signals with known lead times | Differs per model and firmware; predictors drift |
| Replace on first media error | Removes risky drives early | Google: 20% to 63% of drives get one, so this replaces most of the fleet |
| Drain on warning, replace later | Cheap when wrong | Needs spare capacity and repair bandwidth ([[Anti-Entropy and Repair]]) |
| Rolling firmware updates | Removes known time bombs and bad versions | Each update is itself a fleet-wide change that can fail together |

Open problems:

- **Labels.** A drive "fails" when an operator replaces it, and a third of Alibaba's SSD-related failures were not the SSD ([Xu et al.](https://www.usenix.org/system/files/atc19-xu_0.pdf)), so cause-level ground truth is scarce.
- **Silent wrong data.** A drive can return wrong data without any error, which no health log reports; end-to-end checksums are the defence ([[Silent Data Corruption]], [[End-to-End Data Integrity]], [[Block-Layer Data Protection]]).
- **Correlation in models.** Durability models still mostly assume independent drives, while every large SSD study finds clustering by node, rack, age and firmware ([[Durability Modeling]], [[Failure Models]]).
- **Fail-slow root cause.** Of Alibaba's 100 slowest drives, 21 had no explanation after vendor analysis ([Lu et al.](https://www.usenix.org/system/files/atc22-lu.pdf)).
- **Power-loss testing in the field.** Lab work shows power faults corrupt data, but fleets learn a capacitor has failed only from a health bit or after a crash.

## ***Resources***
---
*Read Meza et al. and Schroeder et al. for why wear-out is not the story, Maneas et al. for replacement rates and correlation, Lu et al. for NVMe and fail-slow, and FailureMiner and the OCP spec for what telemetry can tell you today.*

**Field studies**
- [A Large-Scale Study of Flash Memory Failures in the Field](https://research.facebook.com/file/334236058437521/a-large-scale-study-of-flash-memory-failures-in-the-field.pdf): Meza, Wu, Kumar and Mutlu (CMU, Facebook), SIGMETRICS 2015.
- [Flash Reliability in Production: The Expected and the Unexpected](https://www.usenix.org/conference/fast16/technical-sessions/presentation/schroeder): Schroeder, Lagisetty and Merchant (Toronto, Google), FAST 2016 ([PDF](https://files.usenix.org/s3fs-public/cdn/fast16-papers-schroeder.pdf)).
- [Lessons and Actions: What We Learned from 10K SSD-Related Storage System Failures](https://usenix.org/conference/atc19/presentation/xu): Xu, Zheng, Qin, Xu and Wu (Ohio State, Iowa State, Alibaba), USENIX ATC 2019 ([PDF](https://www.usenix.org/system/files/atc19-xu_0.pdf)).
- [A Study of SSD Reliability in Large Scale Enterprise Storage Deployments](https://usenix.org/conference/fast20/presentation/maneas): Maneas, Mahdaviani, Emami and Schroeder (Toronto, NetApp), FAST 2020 ([PDF](https://files.usenix.org/s3fs-public/cdn/fast20-maneas.pdf), [;login: summary](https://www.usenix.org/system/files/login/articles/login_summer20_02_maneas.pdf)).
- [An In-Depth Study of Correlated Failures in Production SSD-Based Data Centers](https://usenix.org/conference/fast21/presentation/han): Han, Lee et al. (CUHK, Alibaba), FAST 2021 ([PDF](https://files.usenix.org/s3fs-public/cdn/fast21-han.pdf)).
- [NVMe SSD Failures in the Field: the Fail-Stop and the Fail-Slow](https://www.usenix.org/node/280681): Lu, Xu et al. (SJTU, Alibaba), USENIX ATC 2022 ([PDF](https://www.usenix.org/system/files/atc22-lu.pdf)).

**Mechanisms and prediction**
- [Understanding the Robustness of SSDs under Power Fault](https://usenix.org/conference/fast13/technical-sessions/presentation/zheng): Zheng, Tucek, Qin and Lillibridge, FAST 2013.
- [Errors in Flash-Memory-Based Solid-State Drives: Analysis, Mitigation, and Recovery](https://arxiv.org/pdf/1711.11427) and [Error Characterization, Mitigation, and Recovery in Flash-Memory-Based Solid-State Drives](https://arxiv.org/abs/1706.08642v3): Cai, Ghose, Haratsch, Luo and Mutlu.
- [FailureMiner: A Joint Key Decision Mining Scheme for Practical SSD Failure Prediction and Analysis](https://www.usenix.org/system/files/fast26-wang-shuyang.pdf): Wang et al. (Samsung, Tencent), FAST 2026.

**Specifications and advisories**
- [NVME_HEALTH_INFO_LOG](https://learn.microsoft.com/windows/win32/api/nvme/ns-nvme-nvme_health_info_log): Microsoft's documentation of the NVMe SMART / Health log fields.
- [OCP Datacenter NVMe SSD Specification v2.8](https://www.opencompute.org/wp-content/uploads/2026/12/Datacenter-NVMe-SSD-Specification-v2.8-FINAL.pdf): Open Compute Project, November 17, 2026.
- [HPE SAS SSD remediation guide](https://www.hpe.com/us/en/services/sas-ssd-advisory.html): the 32,768-hour and 40,000-hour firmware issues.

## ***Related Notes***
---
*This note explains why SSDs fail and what they report; the notes below cover how fleets predict, tolerate and plan around those failures.*

- [[Drive Failure Prediction]] — Models that turn this telemetry into alerts, and why base rates make most alerts false.
- [[Gray and Fail-Slow Failures]] — SSDs that slow down instead of dying.
- [[Durability Modeling]] — Where correlated SSD failure rates belong.
- [[SSD Interference and Data Placement]] — Garbage collection and write amplification inside the drive.
- [[Flash and Log-Structured File Systems]] — NAND, the flash translation layer and wear leveling.
- [[NVMe and User-Space Storage]] — The NVMe interface the health log comes from.
- [[Silent Data Corruption]] — Wrong data with no error reported.
- [[End-to-End Data Integrity]] — Checksums and scrubbing above the drive.
- [[Block-Layer Data Protection]] — Protection information that catches some drive errors.
- [[Crash Consistency]] — What power-loss protection is supposed to guarantee.
- [[Write-Ahead Logging]] — Relies on acknowledged writes surviving power loss.
- [[Erasure Coding]] — Redundancy schemes compared under correlated SSD failures.
- [[Anti-Entropy and Repair]] — The repair loop a failed drive starts.
- [[Fleet Health and Hardware Screening]] — Detect, quarantine and repair loops for hardware fleets.
- [[Failure Models]] — Independent versus correlated failures.
- [[Tail Latency and Hedging]] — Why a slow drive hurts at scale.
