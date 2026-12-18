---
tags:
  - distributed-systems
  - data-and-storage
  - durability
  - reliability
  - mttdl
  - markov-models
  - correlated-failures
  - erasure-coding
  - storage
status: complete
sources:
  - https://web.mit.edu/6.033/2015/wwwdocs/papers/Patterson88.pdf
  - https://www.usenix.org/legacy/events/nsdi06/tech/full_papers/nath/nath.pdf
  - https://www.cs.utoronto.ca/~bianca/papers/fast07.pdf
  - https://pages.cs.wisc.edu/~remzi/Classes/739/Fall2015/Papers/latent-sigmetrics07.pdf
  - https://static.usenix.org/event/hotstorage10/tech/full_papers/Greenan.pdf
  - https://www.cs.princeton.edu/courses/archive/spring13/cos598C/Ford.pdf
  - https://www.usenix.org/conference/osdi10/availability-globally-distributed-storage-systems
  - https://files.usenix.org/s3fs-public/cdn/atc13-cidon.pdf
  - https://www.usenix.org/conference/atc13/technical-sessions/presentation/cidon
  - http://adslab.cse.cuhk.edu.hk/pubs/srds17simedc.pdf
  - https://www.backblaze.com/blog/cloud-storage-durability/
  - https://cloud.google.com/blog/products/storage-data-transfer/understanding-cloud-storage-11-9s-durability-target
  - https://allthingsdistributed.com/2023/07/building-and-operating-a-pretty-big-storage-system.html
  - https://ucare.cs.uchicago.edu/pdf/sc23-mlec.pdf
  - https://arxiv.org/abs/2512.10425v1
  - https://www.backblaze.com/blog/backblaze-drive-stats-for-2025/
  - https://arxiv.org/pdf/2611.27122
  - https://aws.amazon.com/s3/storage-classes/
  - https://learn.microsoft.com/azure/storage/common/storage-redundancy
created: 2026-12-13
updated: 2026-12-13
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Durability Is Not Availability|Durability Is Not Availability]]
    - [[#MTTDL and the Markov Chain|MTTDL and the Markov Chain]]
    - [[#From MTTDL to Annual Loss Probability|From MTTDL to Annual Loss Probability]]
    - [[#Why Disks Are Not Exponential|Why Disks Are Not Exponential]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Inputs: Failure Rates and Repair Windows|The Inputs: Failure Rates and Repair Windows]]
    - [[#Latent Sector Errors and Scrubbing|Latent Sector Errors and Scrubbing]]
    - [[#Correlated Failures|Correlated Failures]]
    - [[#Placement: Copysets and Scatter Width|Placement: Copysets and Scatter Width]]
    - [[#Simulation Instead of Closed Forms|Simulation Instead of Closed Forms]]
    - [[#Better Metrics: Probability and Magnitude of Loss|Better Metrics: Probability and Magnitude of Loss]]
    - [[#What Eleven Nines Claims Mean|What Eleven Nines Claims Mean]]
    - [[#The Risks the Model Leaves Out|The Risks the Model Leaves Out]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A durability model turns disk failure rates, repair times and placement into a number like "eleven nines". The math is simple; the inputs and assumptions are where it goes wrong. Correlated failures, slow repair and human or software error decide real data loss far more than the code or the number of copies.*

- **The classic tool.** Mean time to data loss (MTTDL) from a Markov chain: copies fail at a rate $\lambda$, get repaired at a rate $\mu$, and data is lost when the chain reaches "no copies left". Patterson, Gibson and Katz's RAID paper (1988) gave the closed form still quoted today, $\text{MTTF}_{\text{disk}}^2 / (\text{group terms} \times \text{MTTR})$ ([Patterson et al.](https://web.mit.edu/6.033/2015/wwwdocs/papers/Patterson88.pdf)).
- **The repair window is the lever.** Data is lost only if enough extra failures land *during* a repair. Halving repair time roughly doubles MTTDL for mirrors and quadruples it for three copies.
- **The assumptions break.** Disks do not fail at a constant rate (replacement rates 2% to 4% a year against 0.88% on datasheets, Weibull shape below 1, weekly correlation 0.72; [Schroeder and Gibson, FAST 2007](https://www.cs.utoronto.ca/~bianca/papers/fast07.pdf)), and failures come in bursts: at Google 37% of node failures were part of a burst, and assuming independence overestimated stripe availability by at least two orders of magnitude ([Ford et al., OSDI 2010](https://www.cs.princeton.edu/courses/archive/spring13/cos598C/Ford.pdf)).
- **Placement matters as much as redundancy.** With random three-way replication, a power outage that kills 1% of a 5,000-node cluster loses data almost surely; constraining replicas to few "copysets" cut that to 0.15% for RAMCloud ([Cidon et al., ATC 2013](https://files.usenix.org/s3fs-public/cdn/atc13-cidon.pdf)).
- **Better metrics.** Probability of data loss over a mission time, and how much is lost (NOMDL: bytes lost per usable TB in, say, 10 years), computed by simulation ([Greenan, Plank and Wylie, HotStorage 2010](https://static.usenix.org/event/hotstorage10/tech/full_papers/Greenan.pdf)).
- **What "eleven nines" means.** About a $10^{-11}$ chance per object per year from *hardware*, under the provider's model. Google calls software bugs "potentially the single biggest risk to data durability" ([Google Cloud, 2021](https://cloud.google.com/blog/products/storage-data-transfer/understanding-cloud-storage-11-9s-durability-target)), and Backblaze argues nines past about the eighth are swamped by war, disasters and billing mistakes ([Backblaze, 2018](https://www.backblaze.com/blog/cloud-storage-durability/)).
- **Now (Dec 2026):** S3, GCS and Azure LRS publish 11 nines, Azure ZRS 12 and geo-redundant Azure 16; Backblaze's 2025 fleet ran at a 1.36% annualized failure rate; an October 2026 study of 13 years of Backblaze data finds the drive model moves array loss risk by four orders of magnitude and that shared "bad years" must be modeled ([Amer and Long, arXiv 2611.27122](https://arxiv.org/pdf/2611.27122)).

## ***The Problem***
---
*Every storage system promises not to lose your data, and every one of them is built from parts that fail daily. Durability modeling is how designers pick a code, a placement and a repair budget, and how vendors turn that into a number; the problem is that the number is easy to compute and easy to get badly wrong.*

A cluster with 100,000 disks at a 1.36% annual failure rate replaces about 1,360 disks a year, nearly four a day. Redundancy ([[Replication]] or [[Erasure Coding]]) means one lost disk loses nothing. The question is how likely it is that *enough* failures pile up on the *same* data before repair catches up, and what that likelihood depends on.

Designers need answers to concrete choices:

| Choice | Question the model has to answer |
|---|---|
| 3 replicas vs RS (10, 4) vs a wide LRC | How many simultaneous losses does each survive, and how often do that many happen? |
| Repair bandwidth budget | How much durability does finishing repair in 6 hours instead of 6 days buy? |
| Placement across racks and zones | What happens when a whole rack, power domain or zone fails at once? |
| Scrub interval | How long can a latent bad sector sit undetected before a rebuild trips on it? |
| Published SLA | What can honestly be promised, and what does it leave out? |

The catch is that the standard model answers these assuming failures are independent and memoryless, which real hardware and real data centers violate ([[Failure Models]]). A model that ignores correlation can be off by orders of magnitude, and in the optimistic direction.

## ***Foundations***
---
*Four ideas carry the topic: durability (did we lose bytes forever) is different from availability (can we read them now); MTTDL comes from a small Markov chain; MTTDL converts to a yearly loss probability; and real disks break the constant-failure-rate assumption the chain relies on.*

### Durability Is Not Availability
---
*Availability is whether data can be read right now; durability is whether it still exists at all. Most outages are availability events, and a durability model counts only permanent loss.*

Google's fleet data shows the gap: fewer than 10% of node-unavailability events lasted longer than 15 minutes, and short events, though the most frequent, had little impact on cluster-level availability ([Ford et al.](https://www.cs.princeton.edu/courses/archive/spring13/cos598C/Ford.pdf)). A reboot makes a fragment *unavailable*; a dead disk makes it *lost*. A durability model must not start a repair for every reboot (wasting bandwidth) nor ignore a disk that will not come back (widening the window for a second loss). Cloud price lists separate the two: S3 Standard is designed for 11 nines of durability but 99.99% availability ([AWS](https://aws.amazon.com/s3/storage-classes/)).

### MTTDL and the Markov Chain
---
*Model each redundancy group as states counting how many copies are alive; failures move it down, repairs move it up, and MTTDL is the expected time to reach the absorbing "data lost" state.*

For a group of three replicas, each failing at rate $\lambda$ (1/MTTF) and repaired one at a time at rate $\mu$ (1/MTTR):

```mermaid
stateDiagram-v2
    direction LR
    S3: 3 copies
    S2: 2 copies
    S1: 1 copy
    S0: Data lost
    S3 --> S2: 3λ
    S2 --> S1: 2λ
    S1 --> S0: λ
    S2 --> S3: μ
    S1 --> S2: μ
```

Solving for the expected time to absorption, and using that repairs are far faster than failures ($\mu \gg \lambda$):

$$
\text{MTTDL}_{2\text{-way}} \approx \frac{\mu}{2\lambda^2} = \frac{\text{MTTF}^2}{2\,\text{MTTR}}, \qquad
\text{MTTDL}_{3\text{-way}} \approx \frac{\mu^2}{6\lambda^3} = \frac{\text{MTTF}^3}{6\,\text{MTTR}^2}
$$

*In words:* each extra copy multiplies MTTDL by roughly $\text{MTTF}/\text{MTTR}$, the number of repairs you can finish in one disk lifetime. And MTTR appears with a power one less than the number of copies, so repair speed matters more the more redundancy you have. Patterson's RAID formula is the same idea for a group of $G$ data and $C$ check disks with one-failure tolerance: $\text{MTTF}_{\text{group}} = \text{MTTF}_{\text{disk}}^2 / [(G+C)(G+C-1)\,\text{MTTR}]$ ([Patterson et al., 1988](https://web.mit.edu/6.033/2015/wwwdocs/papers/Patterson88.pdf)).

*Worked example.* Take Backblaze's 2025 fleet rate, AFR $= 1.36\%$, so $\lambda = 0.0136$ per year (an MTTF of about 644,000 hours), and a 24-hour repair, $\mu = 365$ per year.

| Scheme | Formula | MTTDL per group |
|---|---|---|
| Mirror | $365 / (2 \times 0.0136^2)$ | about 987,000 years |
| Three replicas | $365^2 / (6 \times 0.0136^3)$ | about 8.8 billion years |
| Three replicas, 6-day repair ($\mu \approx 61$) | $61^2 / (6 \times 0.0136^3)$ | about 250 million years |

Patterson's own table checks the formula: 100 data disks mirrored ($G=1$, $C=1$) with 30,000-hour disks and a 1-hour MTTR gives $30{,}000^2 / (200 \times 1 \times 1) = 4.5$ million hours, "over 500 years", and RAID levels 3 to 5 with $G = 10$ give about 820,000 hours ([Patterson et al.](https://web.mit.edu/6.033/2015/wwwdocs/papers/Patterson88.pdf)).

### From MTTDL to Annual Loss Probability
---
*MTTDL is a mean over an infinite horizon; what anyone cares about is the chance of losing something this year across the whole fleet, which scales with the number of groups.*

If loss is (approximately) a Poisson process with rate $1/\text{MTTDL}$ per group, then over a mission time $t$ and $N$ independent groups:

$$
P(\text{any loss in } t) = 1 - e^{-N t / \text{MTTDL}} \approx \frac{N t}{\text{MTTDL}} \quad \text{when } N t \ll \text{MTTDL}
$$

*In words:* a big fleet turns a huge per-group MTTDL into a real yearly risk. *Worked example:* one million mirrored pairs, each with MTTDL 987,000 years, give $N t / \text{MTTDL} \approx 1.01$ for one year: you expect to lose about one pair's data every year, even though "a pair lasts a million years". Three replicas with the same disks and repair give $10^6 / 8.8 \times 10^9 \approx 1.1 \times 10^{-4}$ per year.

This is exactly Greenan, Plank and Wylie's complaint: MTTDL "literally measures the expected time to failure over an infinite interval", produces values like a 1,400-year MTTDL for an archive no one will run that long, and cannot be compared across systems of different sizes ([HotStorage 2010](https://static.usenix.org/event/hotstorage10/tech/full_papers/Greenan.pdf)).

### Why Disks Are Not Exponential
---
*The Markov chain assumes every disk fails at a constant rate, independent of age and of every other disk. Field data says failure rates depend on age, vary wildly by model and cluster in time.*

Schroeder and Gibson's field study (FAST 2007) is the reference:

- **Datasheets understate failures.** Datasheet MTTFs of 1 to 1.5 million hours imply AFRs of 0.58% to 0.88%; observed annual replacement rates "typically exceed 1%, with 2-4% common and up to 13% observed on some systems", a weighted average of 3.01% ([Schroeder and Gibson](https://www.cs.utoronto.ca/~bianca/papers/fast07.pdf)).
- **Wear-out starts early.** Replacement rates rose steadily from year one rather than flattening, so the textbook bathtub's flat middle is short.
- **Time between replacements is not exponential.** The exponential fit was rejected; Weibull with shape 0.71 to 0.76 (a decreasing hazard) fit best, and replacements were correlated week to week (0.72) and month to month (0.79). Two drives failing within the same hour was four times as likely as the exponential model predicts, which is exactly the event that kills a RAID group during rebuild.

The Weibull hazard, which the Markov chain cannot express, is

$$
h(t) = \frac{\beta}{\eta}\left(\frac{t}{\eta}\right)^{\beta - 1}
$$

*In words:* with shape $\beta < 1$ risk falls with age (infant mortality), $\beta = 1$ is the constant-rate exponential, and $\beta > 1$ is wear-out. A 2026 fit to 13 years of Backblaze data uses two competing Weibulls, an early-life shape of 0.339 and a wear-out shape of 1.597, giving the bathtub shape ([Amer and Long](https://arxiv.org/pdf/2611.27122)). *Example:* at $\beta = 1.6$, a drive at 8 years carries $2^{0.6} \approx 1.5$ times the hazard it had at 4 years, so an aging fleet's repair windows overlap more often than a constant-rate model expects.

## ***How We Got Here***
---
*The closed-form MTTDL came with RAID in 1988. Field studies around 2007 showed the inputs were wrong, Google and others in 2010 showed correlation dominates, and the 2010s moved to simulation, placement-aware analysis and honest caveats on published nines.*

```mermaid
timeline
    title Durability modeling
    1988 : Patterson, Gibson and Katz - RAID paper with MTTF formulas under independent exponential failures
    2006 : Nath et al. at NSDI - subtleties of correlated failures in wide-area storage
    2007 : Schroeder and Gibson at FAST - field replacement rates and non-exponential failures
         : Bairavasundaram et al. at SIGMETRICS - latent sector errors on 1.53 million disks
    2010 : Ford et al. at OSDI - Google failure bursts and Markov models with correlation
         : Greenan, Plank and Wylie - MTTDL called meaningless, NOMDL proposed
    2013 : Cidon et al. at ATC - Copysets and the frequency vs size of loss
    2017 : SimEDC - simulation of erasure-coded data centers with rack failures
    2018 : Backblaze publishes its 11 nines Poisson calculation and why it does not matter
    2021 : Google explains Cloud Storage's 11 nines and names software bugs as the top risk
    2023 : Multi-level erasure coding analysis at SC with burst-failure modeling
         : AWS describes S3 durability reviews borrowed from threat modeling
    2025 : Cascaded Parity LRCs quantify MTTDL loss from wide groups
    2026 : Backblaze 2025 Drive Stats at 1.36 percent AFR
         : Amer and Long model 13 years of Backblaze drive lifetimes with shared shocks
```

**RAID and the closed form (1988).** Patterson, Gibson and Katz assumed failures were exponential and independent, the same assumptions disk manufacturers make, and noted that an earthquake or power surge could violate independence ([Patterson et al.](https://web.mit.edu/6.033/2015/wwwdocs/papers/Patterson88.pdf)). That assumption became the default for two decades.

**Correlation shows up (2006).** Nath, Yu, Gibbons and Seshan studied wide-area failure traces and found that rare large failures, about 1% of events, "have a dominant effect on system availability", that extra fragments give diminishing returns under correlation, and that a design that looked 1.5 nines better under independence (8-of-16 coding versus 1-of-4 replication) was about 2 nines worse under correlated failures ([NSDI 2006](https://www.usenix.org/legacy/events/nsdi06/tech/full_papers/nath/nath.pdf)).

**The inputs are wrong (2007).** Schroeder and Gibson's replacement study (above) and Bairavasundaram et al.'s analysis of latent sector errors in 1.53 million disks ([SIGMETRICS 2007](https://pages.cs.wisc.edu/~remzi/Classes/739/Fall2015/Papers/latent-sigmetrics07.pdf)) made it clear that both whole-disk failures and partial failures needed better models.

**Correlation dominates (2010).** Google's OSDI paper defined a failure burst as failures each within 120 seconds of the next, found 37% of failures were in bursts, with most large bursts tied to rack or multi-rack events, and built Markov models with bursts. Its sharpest finding: without correlation, a 10% cut in recovery time for RS (6, 3) cut unavailability by 19%; with correlated failures, even a 90% cut bought only 6% ([Ford et al.](https://www.cs.princeton.edu/courses/archive/spring13/cos598C/Ford.pdf)). The same year Greenan, Plank and Wylie argued for dropping MTTDL altogether.

**Placement and simulation (2013 on).** Copysets reframed the problem as which nodes share data, not just how many copies there are ([Cidon et al.](https://files.usenix.org/s3fs-public/cdn/atc13-cidon.pdf)), and simulators such as SimEDC modeled racks, bandwidth-limited repair and production failure traces ([Zhang, Han and Lee](http://adslab.cse.cuhk.edu.hk/pubs/srds17simedc.pdf)).

**Honest nines (2018 on).** Providers began explaining their numbers: Backblaze published its Poisson calculation with the caveat that "System design and reality can diverge" ([Backblaze](https://www.backblaze.com/blog/cloud-storage-durability/)); Google and AWS stressed software, operators and process ([Google Cloud](https://cloud.google.com/blog/products/storage-data-transfer/understanding-cloud-storage-11-9s-durability-target); [Warfield, 2023](https://allthingsdistributed.com/2023/07/building-and-operating-a-pretty-big-storage-system.html)).

## ***How It Works***
---
*A practical durability analysis picks failure and repair inputs from field data, adds partial failures and correlated bursts, accounts for placement, runs a simulation when closed forms stop fitting, and reports probability and size of loss over a real time horizon, with the non-hardware risks listed separately.*

### The Inputs: Failure Rates and Repair Windows
---
*Two numbers drive everything: how often components fail, and how long data stays under-protected afterward. The second includes detection delay, queueing for repair bandwidth and the rebuild itself.*

- **Failure rate.** Use field data for the actual drive models, not datasheets. Backblaze's fleet ran at 1.36% AFR in 2025, down from 1.55% in 2024, with a lifetime AFR of 1.30% ([Backblaze Drive Stats 2025](https://www.backblaze.com/blog/backblaze-drive-stats-for-2025/)), but individual models differ by a factor of about 95 ([Amer and Long](https://arxiv.org/pdf/2611.27122)).
- **Repair window.** Detection time plus waiting plus rebuild. Backblaze's calculation assumes 6.5 days (156 hours) for a 17+3 Vault: roughly one day per TB plus a day of lag before rebuilding starts ([Backblaze](https://www.backblaze.com/blog/cloud-storage-durability/)). Distributed systems shrink this by rebuilding a dead disk's fragments in parallel on many nodes, which is why [[Erasure Coding]] spends so much effort on repair cost and why repair bandwidth competes with user traffic ([[Anti-Entropy and Repair]]).
- **Unavailable vs lost.** A system waits some time before declaring a node dead; too short wastes repair bandwidth on reboots, too long leaves a real loss unrepaired. Google's data (over 90% of unavailability events under 15 minutes) argues for waiting minutes, not seconds, before treating a node as lost ([Ford et al.](https://www.cs.princeton.edu/courses/archive/spring13/cos598C/Ford.pdf)).

The worked example in [[#MTTDL and the Markov Chain|MTTDL and the Markov Chain]] shows the repair window's leverage: going from a 24-hour to a 6-day repair cut three-replica MTTDL from 8.8 billion to about 250 million years, a factor of $6^2 = 36$.

### Latent Sector Errors and Scrubbing
---
*A disk can die partly: a few sectors become unreadable and nobody notices until something reads them. If that something is a rebuild, the sector is lost even though "only one disk failed".*

Bairavasundaram et al. found that 3.45% of 1.53 million disks developed latent sector errors over 32 months, 8.5% of nearline disks and 1.9% of enterprise disks. Over 60% of errors were found by background scrubbing (86.6% for nearline), errors clustered within about 10 MB of each other, and 40% to 80% arrived within a minute of the previous one ([SIGMETRICS 2007](https://pages.cs.wisc.edu/~remzi/Classes/739/Fall2015/Papers/latent-sigmetrics07.pdf)).

For a single-parity group this is the classic double fault: one disk dies, and the rebuild must read every sector of every survivor. Greenan et al.'s example uses a 2.6% chance of hitting a sector error when reading a whole disk ([HotStorage 2010](https://static.usenix.org/event/hotstorage10/tech/full_papers/Greenan.pdf)). *Example:* an 8-disk single-parity array rebuilding one disk reads 7 survivors, so $1 - 0.974^7 \approx 17\%$ of rebuilds would hit at least one bad sector. That is why single parity is no longer considered enough for large disks, and why scrubbing ([[End-to-End Data Integrity]]) is part of the durability budget: the scrub interval is the repair window for latent errors. Greenan et al. also note that Markov models overstate this risk by counting any sector error during rebuild as loss, when only the not-yet-rebuilt part of the failed disk is exposed.

### Correlated Failures
---
*The biggest gap between model and reality: whole racks, power domains, firmware batches and software rollouts take out many disks at once, which independent-failure models treat as near-impossible.*

Sources of correlation, roughly from most to least physical:

| Source | What fails together | Defence |
|---|---|---|
| Power or cooling loss in a room or rack | Every node on that feed; 0.5% to 1% of nodes failing to reboot after a cluster power outage ([Cidon et al.](https://files.usenix.org/s3fs-public/cdn/atc13-cidon.pdf)) | Spread copies across racks and power domains |
| Network or top-of-rack switch | A rack becomes unavailable (usually not lost) | Rack-aware placement |
| Same drive model and batch | Elevated failure rates in the same years | Mix models, track per-model rates |
| Bad firmware or software rollout | Anything the change touched | Staged rollouts by zone, [[Change Risk and Deployment Analytics]] |
| Site disaster | A building or zone | Multi-zone or multi-region copies ([[Zonal Isolation and Cell-Based Architecture]]) |
| Operator or bug-driven deletion | Logical data everywhere at once | Versioning, retention locks, [[Backup and Point-in-Time Recovery]] |

Google's results show why this dominates: assuming independence overestimated availability "by at least two orders of magnitude, and eight in the case of RS(8,4)"; rack-aware placement raised stripe MTTF by about 3x; and replicating across cells (R = 2×2 with one-day inter-cell recovery) beat four replicas in one cell by about two orders of magnitude, because it protects against correlated failures ([Ford et al.](https://www.cs.princeton.edu/courses/archive/spring13/cos598C/Ford.pdf)). The same paper found that cutting *node* failure rates by 10% raised availability by 18%, while cutting disk failure rates by 10% helped by under 1.5%: at fleet scale, nodes and racks, not disks, are the failures that matter.

The Backblaze-based 2026 study adds a temporal kind of correlation: drive failures share calendar-year "shocks", and its 95% forecast ranges covered only 44% of outcomes without them versus 92% with them. "Planning for an average year is not enough" ([Amer and Long](https://arxiv.org/pdf/2611.27122)).

### Placement: Copysets and Scatter Width
---
*How chunks are spread decides whether a burst loses data. Random placement spreads risk thin, so almost any large burst loses something small; constrained placement makes loss rare but bigger when it happens.*

A **copyset** is "a distinct set of nodes that contain all copies of a given chunk", and the **scatter width** $S$ is "the number of nodes that store copies for each node's data" ([Cidon et al.](https://files.usenix.org/s3fs-public/cdn/atc13-cidon.pdf)). A burst loses data exactly when it contains a whole copyset in use.

$$
P(\text{loss} \mid f \text{ of } N \text{ nodes fail}) = 1 - \left(1 - \frac{\binom{f}{R}}{\binom{N}{R}}\right)^{\#\text{copysets in use}}
$$

*In words:* each copyset in use is a lottery ticket the burst can win; random placement buys nearly every ticket, constrained placement buys few. *Worked example:* $N = 5{,}000$ nodes, $R = 3$, a power outage kills $f = 50$ (1%). One copyset is wiped with probability $\binom{50}{3}/\binom{5000}{3} \approx 9.4 \times 10^{-7}$. With random placement of 10 million chunks, almost every chunk has its own copyset, so about 9.4 chunks are expected to be lost and some loss is essentially certain. Split the nodes into 1,667 fixed groups of three instead, and $P \approx 1{,}667 \times 9.4 \times 10^{-7} \approx 0.16\%$, close to the 0.15% Cidon et al. report for RAMCloud, down from 99.99% with random placement.

The price is that a loss, when it comes, takes a whole copyset's data: Cidon et al. estimate a 5,000-node RAMCloud cluster would lose data once in about 625 years under one outage a year, but about 64 GB at a time, against about 344 MB per outage with random placement. Fewer copysets also means fewer nodes help with each rebuild, which lengthens repair, so scatter width is a knob between rebuild speed and burst exposure. The same tension appears in erasure-coded storage: SimEDC found that packing a stripe into fewer racks cut probability of loss by 80% (RS (9, 6)) and 89% (LRC (16, 12, 2)) under independent failures by cutting cross-rack repair traffic, but did worse once rack-level correlated failures were added, because it tolerates fewer rack losses ([Zhang, Han and Lee](http://adslab.cse.cuhk.edu.hk/pubs/srds17simedc.pdf)). See [[Locality-Aware Data Placement]] and [[Partitioning]] for the placement machinery itself.

### Simulation Instead of Closed Forms
---
*Once failures are Weibull, repairs share bandwidth and bursts hit racks, closed forms stop working, so production analyses use Monte Carlo or discrete-event simulation over the real topology.*

A simulator draws component lifetimes from fitted distributions, injects bursts, models detection and bandwidth-limited repair over the actual rack layout, and records each loss event and its size over a mission time. Rare events need tricks: the SC 2023 multi-level erasure coding study used a roughly 13,000-line simulator with splitting (simulating local-pool failures first, then injecting them at the next level), dynamic programming over burst layouts, and a Markov chain only to validate the simplest repair policy ([Wang et al., SC 2023](https://ucare.cs.uchicago.edu/pdf/sc23-mlec.pdf)). Its setup is a realistic template: 57,600 disks in 60 racks, 8 enclosures per rack, a 1% AFR, a 30-minute detection time.

Its results show how much the repair *policy*, not the code, moves durability: smarter repair methods for the same (10+2)/(17+3) layout added 0.9 to 6.6 nines, then another 0.6 to 4.1, then 0.1 to 1.2, while cutting repair traffic from about 26,400 TB to 880 TB to 3.1 TB. And the same paper's guidance on correlation: two-level coding "is more robust to scattered failures" but "susceptible to data loss under highly localized failure bursts" ([Wang et al.](https://ucare.cs.uchicago.edu/pdf/sc23-mlec.pdf)).

### Better Metrics: Probability and Magnitude of Loss
---
*Report how likely loss is within a realistic period and how much would be lost, normalized by capacity, so systems of different sizes and designs can be compared.*

Greenan, Plank and Wylie propose $\text{MDL}_t$, the expected bytes lost within mission time $t$, and its normalized form

$$
\text{NOMDL}_t = \frac{\text{MDL}_t}{D}
$$

*In words:* expected bytes lost per usable byte (they use bytes per usable TB) within $t$ years, where $D$ is usable capacity. For an 8-disk single-parity array of 1 TB drives over 10 years, they report an MTTDL of 37.6 years but a NOMDL of 14.41 bytes lost per usable TB; the first is a meaningless "average lifetime" for a system nobody runs for 37 years, the second says what to expect ([HotStorage 2010](https://static.usenix.org/event/hotstorage10/tech/full_papers/Greenan.pdf)). Probability of data loss (PDL) over a period and NOMDL are what simulators like SimEDC report, and the copyset result above is an example of why both are needed: two designs can trade a lower PDL for a higher magnitude.

### What Eleven Nines Claims Mean
---
*A published "eleven nines" is an annual, per-object hardware-loss probability from the provider's own model. It says little about bugs, operators, deletion, or whether your write was replicated yet.*

Eleven nines means a $10^{-11}$ chance per object per year. Google translates it as "even with one billion objects, you would likely go a hundred years without losing a single one" ($10^9 \times 10^{-11} = 0.01$ a year), and Backblaze as storing a million objects for ten million years to expect one loss ([Google Cloud](https://cloud.google.com/blog/products/storage-data-transfer/understanding-cloud-storage-11-9s-durability-target); [Backblaze](https://www.backblaze.com/blog/cloud-storage-durability/)).

Backblaze's published calculation shows how such numbers are made. Each file is 17 data plus 3 parity shards on 20 drives; data is lost only if 4 drives in a Vault fail within one 156-hour repair window. With an effective AFR of 0.41% (the observed 0.81% halved on the assumption of a 50% chance of full recovery through a data recovery service):

$$
\lambda_{156\text{h}} = \frac{0.0041 \times 20}{8760 / 156} \approx 0.00146, \qquad P(4 \text{ failures in a window}) = \frac{\lambda^4 e^{-\lambda}}{4!} \approx 1.9 \times 10^{-13}
$$

*In words:* the expected number of drive failures among the 20 in one repair window is tiny, and four of them at once is tinier still; over 56 windows a year that comes to about $10^{-11}$, 11 nines (their internal number was 12, published as 11) ([Backblaze](https://www.backblaze.com/blog/cloud-storage-durability/)). Every input is a choice: double the AFR and the annual loss probability rises $2^4 = 16$-fold; double the repair window and it rises about 8-fold, since each window is 16 times riskier but there are half as many windows a year.

What the published numbers cover differs:

| Service | Published durability | Scope |
|---|---|---|
| Amazon S3 Standard, IA, Glacier classes | 11 nines | At least three AZs ([AWS](https://aws.amazon.com/s3/storage-classes/)) |
| S3 One Zone-IA, S3 Express One Zone | 11 nines | One AZ; One Zone data "may be lost" if the zone is lost or damaged ([AWS](https://aws.amazon.com/s3/storage-classes/)) |
| Google Cloud Storage | 11 nines annual | "applies to a single region" ([Google Cloud](https://cloud.google.com/blog/products/storage-data-transfer/understanding-cloud-storage-11-9s-durability-target)) |
| Azure LRS / ZRS | 11 / 12 nines over a year | One datacenter / three or more zones ([Microsoft](https://learn.microsoft.com/azure/storage/common/storage-redundancy)) |
| Azure GRS, GZRS | 16 nines | Secondary region copied asynchronously, so a regional failure "might result in data loss" of recent writes ([Microsoft](https://learn.microsoft.com/azure/storage/common/storage-redundancy)) |

Two lessons: identical nines on single-zone and multi-zone S3 classes show that the number is a hardware model within the stated scope, not a statement about zone loss; and Azure's 16 nines sits beside an explicit recovery point gap, which is a [[Backup and Point-in-Time Recovery|recovery point objective]], not a durability number.

### The Risks the Model Leaves Out
---
*Real data loss in well-run systems comes mostly from software bugs, operator mistakes, deletion and lost keys. These are managed with process and guardrails, not with more parity.*

- **Software bugs.** Google: "Software bugs are potentially the single biggest risk to data durability"; human error is "arguably the biggest risk", and accidental deletion the most common cause of loss. Its defences are staged rollouts by zone, checksums at rest and in transit, and customer-side versioning, retention locks and backups, because the 11-nines target "does not obviate the need to back up your data" ([Google Cloud](https://cloud.google.com/blog/products/storage-data-transfer/understanding-cloud-storage-11-9s-durability-target)).
- **Encryption keys.** With customer-managed keys, "the durability of the encryption keys will determine the durability of the data" (same source).
- **Process risk.** S3 runs a *durability review* for any change that can affect its durability posture, borrowing the threat model from security: "It's a human mechanism that's not in the statistical 11 9s model, but it's every bit as important" ([Warfield, 2023](https://allthingsdistributed.com/2023/07/building-and-operating-a-pretty-big-storage-system.html)).
- **Business and world risk.** Backblaze argues that past about the eighth nine, armed conflict, multi-site natural disasters and billing failures (an expired card leading to deletion "simply because the system is operating as designed") dominate ([Backblaze](https://www.backblaze.com/blog/cloud-storage-durability/)).
- **Silent corruption.** A model that counts only missing fragments misses wrong ones; checksums and scrubbing turn corruption into erasures ([[Silent Data Corruption]], [[End-to-End Data Integrity]]).

## ***Where It Is Now***
---
*As of December 13, 2026: providers still publish 11 to 16 nines from hardware models, practitioners treat them as design targets rather than guarantees, and research has moved to simulation with field-fitted, per-model, correlated failure data and to the durability cost of wide stripes.*

- **Published targets.** S3 lists 11 nines for every storage class including single-AZ ones; Azure lists 11 (LRS), 12 (ZRS) and 16 (GRS, GZRS) nines, with Geo Priority replication bounding block-blob RPO at 15 minutes ([AWS](https://aws.amazon.com/s3/storage-classes/); [Microsoft](https://learn.microsoft.com/azure/storage/common/storage-redundancy)).
- **Field failure rates.** Backblaze's 2025 Drive Stats (February 12, 2026) report 349,462 data drives at a 1.36% AFR for 2025, down from 1.55% in 2024, with one 7.5-year-old 8 TB model at 10.29% in Q4 ([Backblaze](https://www.backblaze.com/blog/backblaze-drive-stats-for-2025/)).
- **Better lifetime models (October 2026).** Amer and Long fit 13 years of Backblaze data (504,624 drives, 99 models, about 2 million drive-years, 31,881 failures). Knowing which drive models are installed matters more than which lifetime distribution is used; the fixed three-part bathtub common in storage simulators "predicts 2.4 times the observed failures"; SMART-warned drives fail at 16.27% a year versus 0.40%; and in an illustrative array experiment, changing the drive model changed estimated loss risk by four orders of magnitude. The authors stress these are sensitivity results, not Backblaze's actual loss probability; the report is a draft (SSL-TR-2026-001, v0.1) ([arXiv 2611.27122](https://arxiv.org/pdf/2611.27122)). How such warnings feed proactive repair, and what they do to the effective failure rate, is in [[Drive Failure Prediction]].
- **Wide stripes cost durability.** Cascaded Parity LRCs (December 2025) compute an MTTDL of $2.66 \times 10^{17}$ years for an Azure-style (6, 2, 2) LRC against $1.90 \times 10^{14}$ for (24, 2, 2), a thousandfold drop from widening local groups ([Yu et al.](https://arxiv.org/abs/2512.10425v1); details in [[Erasure Coding]]).
- **Multi-level coding.** Two-level schemes (network-level plus enclosure-level coding) are analyzed with burst-aware simulation; the SC 2023 study reports about 39 nines for a (17+3)/(17+3) layout under its model, which illustrates how high model nines go once correlated and operational risks are set aside ([Wang et al.](https://ucare.cs.uchicago.edu/pdf/sc23-mlec.pdf)).
- **Decentralized storage.** Proof systems check that providers still hold data, but say nothing about two "independent" providers on the same cloud region failing together ([[Proofs of Storage and Retrievability]]).

## ***Trade-offs & Open Problems***
---
*Every durability lever costs something: more parity costs storage, faster repair costs bandwidth, wider spread costs repair locality, and fewer copysets make losses rarer but larger. The open problems are inputs (correlation, shared shocks, software risk) that models still handle poorly.*

| Lever | Buys | Costs |
|---|---|---|
| More redundancy (copies or parity) | Survives more simultaneous losses | Storage; diminishing returns under correlated failures ([Nath et al.](https://www.usenix.org/legacy/events/nsdi06/tech/full_papers/nath/nath.pdf)) |
| Faster repair | MTTDL grows as $\text{MTTR}^{-(r-1)}$ for $r$ copies | Repair bandwidth that competes with user traffic; little help once bursts dominate ([Ford et al.](https://www.cs.princeton.edu/courses/archive/spring13/cos598C/Ford.pdf)) |
| Spread across racks and zones | Survives rack and zone loss | Cross-domain repair traffic and latency |
| Fewer copysets | Rare loss under bursts | Bigger loss when it happens; slower rebuild |
| Frequent scrubbing | Shorter window for latent errors | Disk bandwidth; passes lengthen as disks grow |
| Wide stripes | Overhead near 1x | Lower MTTDL, costlier repair |
| Versioning, retention, backups | Protection from bugs and deletion | Storage and operational overhead |

Open problems:

- **Modeling correlation honestly.** Burst distributions come from a few fleets' traces; shared calendar "shocks" (bad drive batches, bad years) are only now being modeled explicitly ([Amer and Long](https://arxiv.org/pdf/2611.27122)).
- **Software and human risk.** No published durability number quantifies bugs or operator error, though providers say these dominate. Review processes and staged rollouts are the state of the art ([Warfield](https://allthingsdistributed.com/2023/07/building-and-operating-a-pretty-big-storage-system.html); [[Fault Injection and Chaos Engineering]]).
- **Comparable metrics.** NOMDL and mission-time PDL are better than MTTDL, but vendors still publish annual nines from undisclosed models, so claims across providers cannot be compared.
- **Scrub versus capacity.** Disk capacity grows faster than the bandwidth a scrub may use, so the window for latent errors keeps growing ([[End-to-End Data Integrity]]).
- **Durability of what was acknowledged.** Asynchronous geo-replication, write caches and lazy encoding leave windows where acknowledged data has less protection than the headline number ([[Crash Consistency]], [[Erasure Coding]] on lazy encoding).

## ***Resources***
---
*Start with Patterson for the closed form, Schroeder and Gibson and Ford et al. for why it breaks, Greenan et al. for better metrics, Cidon et al. for placement, and Backblaze's and Google's posts for how the published nines are made and what they leave out.*

**Papers**
- [A Case for Redundant Arrays of Inexpensive Disks (RAID)](https://web.mit.edu/6.033/2015/wwwdocs/papers/Patterson88.pdf): Patterson, Gibson and Katz, SIGMOD 1988. The MTTF formulas.
- [Subtleties in Tolerating Correlated Failures in Wide-area Storage Systems](https://www.usenix.org/legacy/events/nsdi06/tech/full_papers/nath/nath.pdf): Nath, Yu, Gibbons and Seshan, NSDI 2006.
- [Disk failures in the real world: What does an MTTF of 1,000,000 hours mean to you?](https://www.cs.utoronto.ca/~bianca/papers/fast07.pdf): Schroeder and Gibson, FAST 2007.
- [An Analysis of Latent Sector Errors in Disk Drives](https://pages.cs.wisc.edu/~remzi/Classes/739/Fall2015/Papers/latent-sigmetrics07.pdf): Bairavasundaram et al., SIGMETRICS 2007.
- [Availability in Globally Distributed Storage Systems](https://www.cs.princeton.edu/courses/archive/spring13/cos598C/Ford.pdf): Ford et al. (Google), OSDI 2010 ([USENIX page](https://www.usenix.org/conference/osdi10/availability-globally-distributed-storage-systems)).
- [Mean Time to Meaningless: MTTDL, Markov Models, and Storage System Reliability](https://static.usenix.org/event/hotstorage10/tech/full_papers/Greenan.pdf): Greenan, Plank and Wylie, HotStorage 2010.
- [Copysets: Reducing the Frequency of Data Loss in Cloud Storage](https://files.usenix.org/s3fs-public/cdn/atc13-cidon.pdf): Cidon et al., USENIX ATC 2013 ([USENIX page](https://www.usenix.org/conference/atc13/technical-sessions/presentation/cidon)).
- [A Simulation Analysis of Reliability in Erasure-Coded Data Centers](http://adslab.cse.cuhk.edu.hk/pubs/srds17simedc.pdf): Zhang, Han and Lee (CUHK), SimEDC.
- [Design Considerations and Analysis of Multi-Level Erasure Coding in Large-Scale Data Centers](https://ucare.cs.uchicago.edu/pdf/sc23-mlec.pdf): Wang et al., SC 2023.
- [Making Wide Stripes Practical: Cascaded Parity LRCs](https://arxiv.org/abs/2512.10425v1): Yu et al., December 2025.
- [Drive Failure and Lifetime Simulation in the Backblaze Drive Statistics Corpus, 2013-2026](https://arxiv.org/pdf/2611.27122): Amer and Long (Santa Clara University), draft of October 17, 2026.

**Engineering posts and docs**
- [Backblaze Durability Calculates at 99.999999999% and Why It Doesn't Matter](https://www.backblaze.com/blog/cloud-storage-durability/): Brian Wilson, July 2018. The full Poisson calculation.
- [How Cloud Storage delivers 11 nines of durability](https://cloud.google.com/blog/products/storage-data-transfer/understanding-cloud-storage-11-9s-durability-target): Noer and Moulton, Google Cloud, January 2021.
- [Building and operating a pretty big storage system called S3](https://allthingsdistributed.com/2023/07/building-and-operating-a-pretty-big-storage-system.html): Andy Warfield, 2023. Durability reviews.
- [Backblaze Drive Stats for 2025](https://www.backblaze.com/blog/backblaze-drive-stats-for-2025/): February 2026.
- [Amazon S3 storage classes](https://aws.amazon.com/s3/storage-classes/) and [Azure Storage redundancy](https://learn.microsoft.com/azure/storage/common/storage-redundancy): published durability targets and their scope.

## ***Related Notes***
---
*Durability modeling sits under every storage note: it is how the codes, placements and repair loops elsewhere in the vault get turned into a number, and where that number's limits are spelled out.*

- [[Failure Models]] — Independent vs correlated failures, the assumption every durability model starts from.
- [[Erasure Coding]] — The codes being modeled; repair cost, wide stripes and their MTTDL.
- [[Object Storage]] — Where published nines live; binomial loss math for replicas and RS codes.
- [[Replication]] — Full copies and the baseline three-replica MTTDL.
- [[Anti-Entropy and Repair]] — The repair loop whose speed sets the window for a second loss.
- [[End-to-End Data Integrity]] — Checksums and scrubbing, the repair window for latent errors.
- [[Silent Data Corruption]] — Wrong bytes that a missing-fragment model does not count.
- [[Backup and Point-in-Time Recovery]] — Protection against the deletion and bug risks the nines leave out.
- [[Crash Consistency]] — Whether acknowledged writes are actually durable, before any replica math applies.
- [[Zonal Isolation and Cell-Based Architecture]] — Failure domains that bound correlated failures.
- [[Locality-Aware Data Placement]] — Placement policies that set copysets and scatter width.
- [[Partitioning]] — How data is spread across nodes in the first place.
- [[Gray and Fail-Slow Failures]] — Partial failures that slow repair and blur unavailable vs lost.
- [[Drive Failure Prediction]] — SMART and ML predictors that start repair before a drive dies, lowering the effective failure rate.
- [[Change Risk and Deployment Analytics]] — Software rollouts, a leading correlated-failure source.
- [[Fault Injection and Chaos Engineering]] — Testing that repair and placement behave as modeled.
- [[Queueing Theory for Systems]] — Repair queues competing for bandwidth, which stretch the repair window.
- [[Proofs of Storage and Retrievability]] — Proving data is held, which says nothing about correlated provider failure.
- [[Data Availability Sampling]] — Erasure-coded availability in adversarial networks, a different durability question.
- [[Checkpointing]] — Durable tiers behind in-memory checkpoint copies.
- [[SSD Failure Modes and Telemetry]] — SSD replacement rates, long infant mortality and node, rack and firmware-correlated SSD failures to feed the model.
