---
aliases:
  - Hardware-Enabled Mechanisms
  - Hardware-Enabled Governance Mechanisms
  - On-Chip Governance
  - Compute Governance
  - Offline Licensing
  - FlexHEG
  - Workload Attestation
tags:
  - distributed-systems
  - frontier
  - security
  - attestation
  - hardware
  - gpu
  - policy
status: complete
sources:
  - https://arxiv.org/pdf/2505.03742
  - https://www.cnas.org/publications/reports/secure-governable-chips
  - https://www.rand.org/content/dam/rand/pubs/working_papers/WRA3000/WRA3056-1/RAND_WRA3056-1.pdf
  - https://www.rand.org/pubs/conf_proceedings/CFA3056-1.html
  - https://arxiv.org/pdf/2404.18308
  - https://arxiv.org/html/2509.07637
  - https://arxiv.org/pdf/2506.15093
  - https://arxiv.org/pdf/2506.03409
  - https://arxiv.org/pdf/2303.11341
  - https://arxiv.org/abs/2208.03567
  - https://arxiv.org/pdf/2507.15916
  - https://arxiv.org/html/2604.04712v1
  - https://arxiv.org/abs/2602.09369
  - https://arxiv.org/html/2606.19262
  - https://arxiv.org/html/2609.00309
  - https://arxiv.org/html/2605.29359
  - https://arxiv.org/abs/2606.05433
  - https://arxiv.org/abs/2606.00279
  - https://arxiv.org/pdf/2606.10724
  - https://arxiv.org/abs/2607.18069
  - https://intelligence.org/wp-content/uploads/A-system-overview-for-near-term-low-trust-AI-compute-verification.pdf
  - https://arxiv.org/pdf/2507.02770
  - https://chipsalliance.github.io/caliptra-web/docs/2.1/index.html
  - https://developer.nvidia.com/blog/introducing-nvidia-fleet-intelligence-for-real-time-gpu-fleet-visibility-and-optimization/
  - https://docs.nvidia.com/fleet-intel/agent/overview/
  - https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs
  - https://blogs.nvidia.com/blog/no-backdoors-no-kill-switches-no-spyware
  - https://www.govinfo.gov/content/pkg/BILLS-119s6088enr/xhtml/BILLS-119s6088enr.html
  - https://www.congress.gov/119/bills/s1705/BILLS-119s1705is.htm
  - https://www.rollcall.com/2026/12/21/chips-export-package-cleared-for-trumps-signature
  - https://abcnews.com/Politics/trump-hell-sign-chip-export-control-bill-congress/story?id=139175009
  - https://www.freemalaysiatoday.com/category/business/2026/12/18/lutnick-says-chip-tracking-requirement-in-the-works
  - https://www.semiconductors.org/sia-statement-on-congressional-passage-of-semiconductor-export-control-legislation
  - https://www.csis.org/analysis/architecture-ai-leadership-enforcement-innovation-and-global-trust
  - https://www.centerforcybersecuritypolicy.org/insights-and-research/congress-proposed-chip-security-act-threatens-to-create-new-cyber-vulnerabilities-in-u-s-semiconductors
  - https://action.safe.ai/news/the-chip-security-act-separating-fact-from-fiction
  - https://itif.org/publications/2024/03/21/us-policymakers-should-reject-kill-switches-for-ai
  - https://en.people.cn/n3/2025/0731/c90000-20347686.html
  - https://pcgamer.com/nvidia-lhr-lite-hash-rate-mining-gpu-limiter-full-bypass-unlock
  - https://thehackernews.com/2025/10/new-teefail-side-channel-attack.html
created: 2026-12-26
updated: 2026-12-26
---

# Hardware-Enabled Compute Governance

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Four Questions a Chip Could Answer|Four Questions a Chip Could Answer]]
    - [[#The Prover Owns the Machine|The Prover Owns the Machine]]
    - [[#Keys, Counters and Fresh Nonces|Keys, Counters and Fresh Nonces]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Identity and State: What GPU Attestation Proves Today|Identity and State: What GPU Attestation Proves Today]]
    - [[#Offline Licensing: a Lease Measured in Work|Offline Licensing: a Lease Measured in Work]]
    - [[#Limiting the Cluster Instead of the Chip|Limiting the Cluster Instead of the Chip]]
    - [[#Proving What Was Computed|Proving What Was Computed]]
    - [[#Watching From Outside the Chip|Watching From Outside the Chip]]
    - [[#FlexHEG: a Guard Processor in a Sealed Box|FlexHEG: a Guard Processor in a Sealed Box]]
    - [[#The Mechanisms Side by Side|The Mechanisms Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#The Law|The Law]]
    - [[#The Argument For and Against|The Argument For and Against]]
    - [[#Products and Research|Products and Research]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Compute governance asks AI chips to give trustworthy evidence about themselves, or to enforce limits on themselves, while they sit in the hands of someone who may want to cheat. Identity checks exist today. Proving what a chip was used for is still research.*

- **The idea:** AI training at the frontier needs large numbers of specialised chips, so the chips are a place to check rules. Proposals range from "prove which chip you are" to "stop working unless you hold a licence" ([O'Gara et al., 2025](https://arxiv.org/pdf/2505.03742)).
- **The hard part:** ordinary [[Confidential Computing|remote attestation]] protects a customer from a cloud. Here the *owner* of the machine is the suspect, has physical access, and has years to work on it.
- **What works now:** a recent NVIDIA GPU can sign a statement about its identity and firmware ([IBM Research and Ohio State](https://arxiv.org/pdf/2507.02770)). That says nothing about which model it trained.
- **What is on paper:** offline licences that meter work ([Petrie, 2024](https://arxiv.org/pdf/2404.18308)), limits on how many chips can be joined together ([RAND, 2024](https://www.rand.org/content/dam/rand/pubs/working_papers/WRA3000/WRA3056-1/RAND_WRA3056-1.pdf)), and sealed guard processors ([FlexHEG, 2025](https://arxiv.org/pdf/2506.15093)).
- **As of December 26, 2026:** Congress has passed S. 6088, whose Section 4 would make Commerce require a "chip security mechanism" on exported data-centre AI chips within a year. It is about detecting *diversion*, not about how chips are used. The president said on December 24 that he would sign it; no source I read shows it signed ([enrolled text](https://www.govinfo.gov/content/pkg/BILLS-119s6088enr/xhtml/BILLS-119s6088enr.html), [ABC News](https://abcnews.com/Politics/trump-hell-sign-chip-export-control-bill-congress/story?id=139175009)).
- **Location has its own note.** Signed pings, landmarks and their limits are in [[Secure Localization and Position Verification]]. This note covers everything else.

## ***The Problem***

---

*A rule about AI computing is only as good as the evidence behind it. This section shows what someone would want to check, and why a self-report isn't enough.*

Several existing or proposed rules turn on facts that only the chip's operator can see:

| Rule or promise | Fact someone must check | Example |
|---|---|---|
| Export control | The chip is still with the approved buyer | S. 6088, Section 4 ([text](https://www.govinfo.gov/content/pkg/BILLS-119s6088enr/xhtml/BILLS-119s6088enr.html)) |
| Compute threshold | How much computation went into one model | The EU AI Act's 10^25 FLOP line ([Ansari, 2026](https://arxiv.org/html/2604.04712v1)) |
| International agreement | No undeclared large training runs | Proposed treaties between rival states ([Baker et al., 2025](https://arxiv.org/pdf/2507.15916)) |
| Private promise | "We ran the model we said we ran, on your data only" | Inference audits ([Cankaya, 2026](https://arxiv.org/abs/2606.00279)) |

In distributed-systems terms this is a familiar shape. A *verifier* wants to know the state of a remote node it doesn't control, over a channel the node's owner does control. The node may stay silent, replay old messages, or lie. It is [[Failure Models|Byzantine]], with one extra twist: the liar can open the case and touch the circuits.

Two features make chips an attractive place to check. They are countable physical objects, and few companies make them. Data-centre AI chips were under 0.00025% of all chips produced as of 2023 ([O'Gara et al.](https://arxiv.org/pdf/2505.03742)).

## ***Foundations***

---

*Three ideas carry the rest: which question a mechanism answers, who the attacker is, and the small set of hardware parts nearly every design reuses.*

### Four Questions a Chip Could Answer

*The grouping below is this note's own, drawn from the mechanisms in [O'Gara et al.](https://arxiv.org/pdf/2505.03742).*

1. **Who are you?** Identity and firmware state. This is attestation.
2. **Where are you?** Location. Covered in [[Secure Localization and Position Verification]].
3. **What are you doing?** Usage: how much work, training or inference, joined to how many other chips.
4. **Will you stop if told to?** Enforcement: licences, throttles and off-switches.

Moving down the list, each answer needs more from the chip and more trust in whoever holds the keys. The first two *report*. The third reports something commercially sensitive. The fourth *acts*.

### The Prover Owns the Machine

Attestation usually protects a tenant from a landlord. In governance the roles flip, as the table shows:

| | Confidential computing | Compute governance |
|---|---|---|
| **Suspect** | The cloud operator, or malware on the host | The chip's owner |
| **Who wants the attestation** | The person whose data is inside | A regulator, vendor or treaty partner |
| **Physical attacks** | Vendors usually declare them out of scope | The central threat |
| **Silence** | An outage | Possibly a violation |

The gap in the third row is real. After the TEE.fail attack in October 2025, AMD and Intel both said physical attacks of that kind are outside their products' scope. The researchers also used stolen CPU attestation keys to undermine NVIDIA's GPU confidential computing ([The Hacker News](https://thehackernews.com/2025/10/new-teefail-side-channel-attack.html)).

CNAS sorts adversaries into three settings, which set how strong the hardware must be ([Aarne, Fist and Withers, 2024](https://www.cnas.org/publications/reports/secure-governable-chips), as described by [O'Gara et al.](https://arxiv.org/pdf/2505.03742)):

- **Minimally adversarial:** attackers "do not spend much on attacks".
- **Covertly adversarial:** they are "more willing to spend substantial resources", but don't want to be caught.
- **Openly adversarial:** they will spend "very significant resources" and don't care who knows.

My reading of what follows from that: against the second kind, tamper *evidence* can be enough, since being found out is the deterrent. Against the third, only tamper *resistance* helps.

Ansari compares the realistic goal to nuclear inspection: "not absolute tamper-proofing but the IAEA model of tamper-evident assurance" ([2026](https://arxiv.org/html/2604.04712v1)). That is the same bargain as [[Accountability and BFT Forensics]]: you can't prevent every fault, so you make sure it leaves a mark.

### Keys, Counters and Fresh Nonces

Nearly every design uses the same parts:

- **A device key** made at manufacture that never leaves the chip. It turns "a chip said this" into "*this* chip said this".
- **Measured boot.** Each stage of firmware is hashed before it runs, so the chip can sign a statement of what it is running ([[Boot Process]]).
- **A fresh random number (nonce)** from the verifier, so an old answer can't be replayed.
- **A counter that only goes up**, kept in secure storage. It blocks reuse of an old licence and rollback to old, vulnerable firmware. [[Stateful Signature Key Management for Validators]] has the same rollback problem.
- **A meter** the owner can't reset. Ordinary performance counters don't qualify, because users can control them ([O'Gara et al.](https://arxiv.org/pdf/2505.03742)).

**Caliptra** is the open-source version of the first three, a root-of-trust block that chip makers can build in. It holds a hardware identity generated during manufacturing whose key "shall never be exposed externally", records the measurements of each firmware stage, and signs them. Its certificates carry two signatures, one classical and one post-quantum (ML-DSA-87). Its threat model puts *non-invasive* physical attacks in scope and *invasive* ones out ([Caliptra 2.1 specification](https://chipsalliance.github.io/caliptra-web/docs/2.1/index.html)). For governance, that last line matters: a determined owner may be willing to go further than the design assumes.

## ***How We Got Here***

---

*The idea moved from academic proposals in 2023 to a bill passed by Congress in December 2026. What passed is the narrowest part of it.*

```mermaid
timeline
    title From on-chip governance papers to a chip security bill
    2021 to 2022 : NVIDIA ships a mining limiter, bypassed within about a year
    2023 : Shavit proposes sampling chips for evidence of training
    2024 : CNAS and RAND reports
         : Firmware design for offline licensing
    2025 : FlexHEG reports and the O'Gara et al. survey
         : Chip Security Act introduced
         : China questions NVIDIA over tracking and shutdown
    2026 : First telemetry and power-trace classifiers
         : NVIDIA Fleet Intelligence with GPU attestation
         : Congress passes S. 6088
```

- **2021 to 2022, a commercial preview.** NVIDIA sold gaming GPUs with a limiter that slowed cryptocurrency mining. By May 2022 mining software had bypassed it fully ([PC Gamer](https://pcgamer.com/nvidia-lhr-lite-hash-rate-mining-gpu-limiter-full-bypass-unlock)). It wasn't a governance tool, but it shows what happens when a chip must recognise a forbidden workload and owners profit from hiding it.
- **March 2023, catching a big run by sampling.** Yonadav Shavit proposed that chips log occasional hashes of the weights in memory, and that inspectors sample chips and check the logs ([arXiv 2303.11341](https://arxiv.org/pdf/2303.11341)).
- **January 2024, two reports.** CNAS argued that much of the needed technology already ships in commercial chips but needs hardening ([CNAS](https://www.cnas.org/publications/reports/secure-governable-chips)). RAND described *offline licensing* and *fixed set*, and called it "premature to definitively endorse" such mechanisms for GPUs ([RAND](https://www.rand.org/content/dam/rand/pubs/working_papers/WRA3000/WRA3056-1/RAND_WRA3056-1.pdf)).
- **April 2025, the survey and the ambitious version.** O'Gara and nine co-authors set out four mechanism families ([arXiv 2505.03742](https://arxiv.org/pdf/2505.03742)). FlexHEG proposed a sealed guard processor beside every accelerator ([Petrie, Aarne, Ammann and Dalrymple](https://arxiv.org/pdf/2506.15093)).
- **May 2025, the first bill.** The Senate's Chip Security Act, S. 1705, would have required location verification within 180 days ([text](https://www.congress.gov/119/bills/s1705/BILLS-119s1705is.htm)).
- **July and August 2025, the backlash.** China's internet regulator summoned NVIDIA over alleged tracking and "remote shutdown" abilities in its H20 chip ([People's Daily Online](https://en.people.cn/n3/2025/0731/c90000-20347686.html)). NVIDIA answered that its GPUs "do not and should not have kill switches and backdoors" ([NVIDIA](https://blogs.nvidia.com/blog/no-backdoors-no-kill-switches-no-spyware)).
- **December 2026, a narrower bill passes.** See [[#The Law|The Law]].

## ***How It Works***

---

*Six approaches, from the one that ships today to the most ambitious. For each: what evidence it produces, and what it leaves out.*

### Identity and State: What GPU Attestation Proves Today

An NVIDIA data-centre GPU carries a device identity key fused into the hardware. Asked for a report, it signs 64 measurement records with a key derived from fused secrets and its firmware measurements. The verifier checks the certificate chain up to NVIDIA, asks NVIDIA's service whether anything has been revoked, and compares the measurements with NVIDIA's published reference values ([Gu et al.](https://arxiv.org/pdf/2507.02770)).

A pass means: *this is a genuine NVIDIA GPU running firmware that NVIDIA recognises.* It doesn't mean:

- **Anything about the workload.** The report covers firmware and configuration. It doesn't name a model, a dataset or a number of operations.
- **That the chip will keep answering.** The same paper notes that neither CPU nor GPU confidential computing addresses availability. An owner can unplug it.
- **That outsiders can check how it works.** The internals are proprietary, so the authors couldn't independently confirm how the measurements are produced.

There is also a scaling step. A training run may use tens of thousands of GPUs, and someone has to combine all those reports into one trustworthy claim. O'Gara et al. list aggregating attestations across many GPUs as an open question ([arXiv 2505.03742](https://arxiv.org/pdf/2505.03742)).

### Offline Licensing: a Lease Measured in Work

The chip refuses to run, or runs slowly, unless it holds a valid licence for a set amount of work. "Offline" means that the licence is just a signed message. It can arrive on a USB stick, so the chip never has to call home.

Petrie's firmware design checks four things: the signature is right, the device ID matches, the licence number is higher than any used before, and the allowance makes sense. The chip adds the allowance to its meter, counts down as it works, and halts at zero ([arXiv 2404.18308](https://arxiv.org/pdf/2404.18308)).

```mermaid
sequenceDiagram
    participant R as Licence issuer
    participant O as Chip owner
    participant C as AI chip
    O->>R: request for device 7, with records
    R->>R: check policy, sign licence
    R->>O: licence 12, device 7, 10^15 cycles
    O->>C: load licence (network or USB)
    C->>C: signature valid? device 7? 12 above last used 11?
    C->>C: record 12, add 10^15 to the meter
    loop while meter is above zero
        C->>C: compute, count cycles down
    end
    Note over C: meter reaches zero, halt or throttle
```

*Worked example.* The paper's sample licence grants $10^{15}$ clock cycles. At an assumed 1.5 GHz (my figure), that lasts:

$$
\frac{10^{15}}{1.5 \times 10^{9}} \approx 6.7 \times 10^{5}\ \text{seconds} \approx 7.7\ \text{days}
$$

*In plain English:* the issuer has to be asked again about once a week of full use. An idle chip uses up nothing, so its owner can go much longer without asking.

That makes it a cousin of the lease in [[Leases and Fencing]]. Both expire unless renewed, so silence fails safe for the issuer. The differences are instructive:

| | Lease | Offline licence |
|---|---|---|
| **Runs out after** | Time | Work done |
| **Needs a trusted clock** | Yes, or bounded drift | No, but needs a trusted meter |
| **Replay stopped by** | Fencing token that only rises | Licence number that only rises |
| **Can be stockpiled** | No | Yes. Petrie lists saving unused licences as a weakness |
| **If the issuer vanishes** | The holder loses the lease | The chips stop working |

The last row cuts both ways. If the issuer's signing key leaks, anyone can forge licences. If it is destroyed, every chip that depends on it goes dark. Proposals therefore split the authority, so that say two of three regulators must sign ([Petrie, 2024](https://arxiv.org/pdf/2404.18308)).

**From firmware to silicon.** Petrie estimated a firmware proof of concept in about 3 months and a best-case rollout within 12, while saying plainly that a firmware-only design "is not fully secure". His 2025 follow-up puts thousands of small independent checks throughout the chip's logic, so that no single point controls the whole. At 10,000 blocks of 40,000 transistors each, that's $4 \times 10^{8}$ transistors, about 0.5% of an 80-billion-transistor H100. It's a paper design with no prototype ([arXiv 2509.07637](https://arxiv.org/html/2509.07637)).

### Limiting the Cluster Instead of the Chip

Frontier training needs many chips exchanging data quickly. So limit the *connections* and leave each chip alone.

RAND's **fixed set** lets chips talk at full speed only to a preauthorised group, tentatively under 65 GPUs, and caps bandwidth to everything outside it ([RAND](https://www.rand.org/content/dam/rand/pubs/working_papers/WRA3000/WRA3056-1/RAND_WRA3056-1.pdf)). O'Gara et al. describe an adjustable version, where chips encrypt their links and the keys decide who can join ([arXiv 2505.03742](https://arxiv.org/pdf/2505.03742)). In effect it's authenticated [[Gossip and Membership|cluster membership]], with the membership list signed by an outsider.

The appeal is that small users notice nothing. The weakness is that training is learning to need less bandwidth. [[Multi-Datacenter Training]] covers the methods, which exist for ordinary engineering reasons. Rahman modelled someone using them to stay under per-site reporting limits and estimated that reaching 10^25 FLOP would take 34 separate 16-GPU nodes and about \$30.7 million, with roughly 3 times the cost of a centralised run at 100 Mbps ([2026](https://arxiv.org/html/2605.29359)). The estimate extrapolates from experiments with models of 16 billion parameters or fewer, and the author calls the uncertainty substantial at the largest scales. His proposed answers are mostly not on the chip: whistleblowers, chip tracking, financial forensics, and caps on memory as well as compute.

### Proving What Was Computed

This is the most useful evidence and the least mature. Three routes:

**1. Sample and re-run.** Shavit's design has three layers. Chips log hashes of their weights at random times. Owners keep a transcript of each training run. Inspectors pull a random sample of chips and re-run pieces of the transcript to see whether they lead to the logged hashes ([arXiv 2303.11341](https://arxiv.org/pdf/2303.11341)). A registry of who owns which chip stops anyone from keeping a second, unlisted pile.

The strength is in the statistics. If a fraction $x$ of chips would show evidence, the chance that a random sample of $s$ chips catches at least one is:

$$
P(\text{caught}) = 1 - (1 - x)^{s}
$$

*In plain English:* each extra inspection multiplies down the chance of getting away with it. You don't need to watch every chip.

*Worked example.* Take 1,000 chips and a GPT-3-sized run hidden among them for a month. Using the paper's numbers, about 11% of the chips would hold evidence ($x \approx 0.109$).

| Chips sampled that month | Chance of catching it |
|---|---|
| 5 | 44% |
| 10 | 68% |
| 20 | 90% |
| 40 | 99% |

Twenty a month is about 243 a year, which matches the paper's own table for 90% confidence. The catch is what a sample proves. "Proof of learning", the scheme this builds on, was later shown to be forgeable at low cost, and the authors tie a robust version to open problems in learning theory ([Fang et al., 2022](https://arxiv.org/abs/2208.03567)).

**2. Exact replay.** Re-running only helps if honest re-runs match. GPUs were thought too non-deterministic for that. Cankaya reports that common inference engines are in fact deterministic once you record details such as the batch, and that bit-exact re-computation works across several NVIDIA models ([2026](https://arxiv.org/abs/2606.00279)). Exact matching matters because a tolerance for "close enough" is also room to hide something. It also overlaps with [[Silent Data Corruption]]: a mismatch may be a cheat, or a faulty chip.

**3. Zero-knowledge proofs.** The prover shows a training step was done correctly without revealing the model. Peigné, Nguyen and Wang argue this isn't out of reach at frontier scale if proofs are made only for randomly challenged steps, with commitments published as training goes. Their paper is a design with a catalogue of open problems ([June 2026, revised October](https://arxiv.org/abs/2606.05433)). They also point out a hole that no per-run proof closes: weights trained elsewhere can be brought in without being counted. [[Recursive Proof Aggregation]] covers how many small proofs become one.

### Watching From Outside the Chip

If the chip can't be trusted to report on itself, measure it from outside.

| Signal | Result | Limits the authors state |
|---|---|---|
| **Built-in telemetry** (power, memory, clocks) | 98.2% accuracy at spotting training across 9 GPU models; 43 to 87% on the hardest disguised workloads ([Rahman and Tajdari, June 2026](https://arxiv.org/html/2606.19262)) | Assumes that the readings can't be faked. One machine, up to 8 GPUs |
| **Current drawn by the card** | 97% accuracy at telling training from inference and non-AI work on unseen models ([Gargiulo and Kulp, 2026](https://arxiv.org/html/2609.00309)) | One GPU model. Needs a probe on site |
| **Timing challenges** | Tests based on proof-of-work, [[Verifiable Delay Functions and Randomness Beacons\|verifiable delay functions]] and memory access show whether a GPU is busy, with no trusted firmware ([Monfared et al., February 2026](https://arxiv.org/abs/2602.09369)) | Shows load, not purpose |
| **Network hashing** | A gateway logs hashes of all traffic in and out, so records can be challenged later ([Cankaya et al., ICML 2026](https://arxiv.org/pdf/2606.10724)) | Design only. Covers traffic at the site's edge, not between chips |

The timing row uses the trick from [[Proofs of Storage and Retrievability]]: ask for something only quick to answer if the resource is really there and really free.

The disguise results are worth reading in context. In the current-draw study, the disguises tested cost 28% to 69% of training throughput. So a detector that isn't perfect can still make cheating expensive. Both papers tested limited sets of disguises and say so.

### FlexHEG: a Guard Processor in a Sealed Box

FlexHEG ("flexible hardware-enabled guarantees") puts two things around each accelerator: a small **guarantee processor** that sees what the chip does and checks it against a ruleset, and a **secure enclosure** that detects tampering and wipes the keys ([Part I](https://arxiv.org/pdf/2506.15093), [Part II](https://arxiv.org/pdf/2506.03409)).

```mermaid
flowchart LR
    subgraph box["Tamper-detecting enclosure"]
        G["Guarantee processor<br/>rules, keys, meter"]
        A["AI accelerator"]
        G ---|sits on the data path| A
    end
    S["k of n signers"] -->|signed rule updates| G
    G -->|signed certificates only| V["Verifier"]
    G <-->|encrypted links to approved peers| P["Other guarded chips"]
```

*The verifier gets a yes or no about a rule. It doesn't get the raw data. Diagram simplified from the reports.*

Three choices stand out for a systems reader:

- **Rules are updatable, but by a quorum.** Changes need signatures from $k$ of $n$ named parties, and different changes can need different thresholds. [[Upgradeable Contracts and Admin Keys]] is the same question in another field: who holds the upgrade key, and what can they do with it?
- **The guard is small on purpose.** It's easier to audit than a whole accelerator.
- **Retrofit or build in?** Built-in is stronger, but the report estimates 3.7 to 7.9 years for such chips to displace the rest. Add-on boxes come sooner and are easier to detach.

Estimated encryption overhead on an H100 is about 3% for NVLink traffic. The authors are "confident that some variant of this proposal is technically feasible". They also warn of "significant potential for abuse" in any comprehensive system for controlling compute.

### The Mechanisms Side by Side

*Readiness follows [Ansari's 2026 feasibility review](https://arxiv.org/html/2604.04712v1), which rates published work and isn't an independent test. The "main gap" column is this note's summary.*

| Mechanism | Question it answers | Readiness | Main gap |
|---|---|---|---|
| **GPU attestation** | Which chip, which firmware? | Near-term with today's TEEs; governance-grade needs R&D | Silent on usage; physical attacks |
| **Location check** | Roughly where? | Software near-term; hardware needs R&D | See [[Secure Localization and Position Verification]] |
| **Offline licence** | May it keep working? | Hardware-enforced version needs R&D | Meter and key protection; who issues |
| **Cluster limits** | How many together? | External limits near-term; on-chip speculative | Low-bandwidth training |
| **On-chip FLOP meter** | How much work? | Needs R&D | Which chips add up to one run? |
| **Workload evidence** | Training or inference? Which run? | Cooperative settings now; adversarial near-term | Disguised or split workloads |
| **Proof of training** | Was it this exact run? | Needs R&D | Forgeable or too costly today |

Ansari's summary finding is that the mechanisms a treaty would need most are the least mature.

## ***Where It Is Now***

---

*As of December 26, 2026, the United States is close to requiring diversion checks on exported AI chips. Nothing I found requires a chip to report or limit what it computes.*

### The Law

**S. 6088, the Export Controls Modernization Act of 2026.** The Senate passed it by unanimous consent on December 20 and the House 331 to 0 on December 21 ([Roll Call](https://www.rollcall.com/2026/12/21/chips-export-package-cleared-for-trumps-signature)). It lifted its chip provisions out of the annual defence bill, which had stalled. On December 24 the president said "you know I'll sign it", after voicing reservations ([ABC News](https://abcnews.com/Politics/trump-hell-sign-chip-export-control-bill-congress/story?id=139175009)). **I found no report of a signature, so treat it as passed, not yet law.**

Section 4, "Chip Security", says ([enrolled text](https://www.govinfo.gov/content/pkg/BILLS-119s6088enr/xhtml/BILLS-119s6088enr.html)):

- **What:** covered chips that are exported, re-exported or transferred abroad must be secured by a mechanism that "enables reliable verification" of whether they were illegally diverted.
- **How:** any software, firmware, hardware or physical method that Commerce finds good enough. The listed examples are on-site audits, periodic attestations by a US-headquartered entity, and "ping-based location verification through a trusted landmark server". An "attestation" in this list is a company's statement, not a chip's signature.
- **Which chips:** products under certain export classifications designed or marketed for data centres. General-purpose CPUs and network switch chips are excluded.
- **When, counted from enactment:** a report to Congress on a first assessment in 210 days, proposed rules in 270 days, an interim final rule within one year, and a look at stronger mechanisms within two years.
- **What it doesn't direct:** nothing in the section "may be construed to direct" Commerce to require a mechanism that hinders a chip's function, "such as a kill switch or geofencing mechanism", or a location check that "requires physical changes to hardware", or one that meaningfully undermines cybersecurity.

The wording of that last point matters. It says the section doesn't *order* a kill switch. As I read the text, it isn't a separate ban on one. The section also has no requirement to meter, license or attest *computation*.

**Commerce's own rule.** On December 17 Commerce Secretary Howard Lutnick told a Senate committee that a rule was coming "within the next couple of weeks" requiring chipmakers to put location verification software on their chips, and that products would have to "shut down" if they arrive in China ([Reuters via FMT](https://www.freemalaysiatoday.com/category/business/2026/12/18/lutnick-says-chip-tracking-requirement-in-the-works)). I found no published text. If it includes a shutdown, it would go further than Section 4 directs.

### The Argument For and Against

*These are each side's own claims, not findings of this note. Most were made about earlier versions of the bill or about on-chip governance in general.*

| Question | Supporters say | Critics say |
|---|---|---|
| **Is it needed?** | Smuggling is large and urgent. CAIS Action Fund cites an estimate of 140,000 chips smuggled to China in 2024 ([CAIS AF](https://action.safe.ai/news/the-chip-security-act-separating-fact-from-fiction)) | More enforcement staff and intelligence matter more: "Hardware mandates cannot replace intelligence-driven enforcement" ([CSIS](https://www.csis.org/analysis/architecture-ai-leadership-enforcement-innovation-and-global-trust)) |
| **Is it safe?** | It needs no hardware change and reads no workload data, so it isn't a new Clipper chip ([CAIS AF](https://action.safe.ai/news/the-chip-security-act-separating-fact-from-fiction)) | Any added control "could serve as the entry point for an attack" ([Center for Cybersecurity Policy and Law](https://www.centerforcybersecuritypolicy.org/insights-and-research/congress-proposed-chip-security-act-threatens-to-create-new-cyber-vulnerabilities-in-u-s-semiconductors)); built-in kill switches would be "a gift to hackers and hostile actors" ([NVIDIA](https://blogs.nvidia.com/blog/no-backdoors-no-kill-switches-no-spyware)) |
| **Does it work?** | Prototypes exist on H100s ([CAIS AF](https://action.safe.ai/news/the-chip-security-act-separating-fact-from-fiction)) | Location methods are "brittle and untested at scale" ([Center for Cybersecurity Policy and Law](https://www.centerforcybersecuritypolicy.org/insights-and-research/congress-proposed-chip-security-act-threatens-to-create-new-cyber-vulnerabilities-in-u-s-semiconductors)) |
| **What does it do to trade?** | Verification lets the US sell *more* to trusted partners ([CAIS AF](https://action.safe.ai/news/the-chip-security-act-separating-fact-from-fiction)) | Buyers may fear a remote shutdown and go elsewhere ([ITIF, 2024](https://itif.org/publications/2024/03/21/us-policymakers-should-reject-kill-switches-for-ai)) |

After passage, the Semiconductor Industry Association said it shares the goal of stopping diversion, still has concerns about some provisions, and wants close consultation on the rules ([SIA, December 21](https://www.semiconductors.org/sia-statement-on-congressional-passage-of-semiconductor-export-control-legislation)). The CSIS paper sets out the supporters' case as well, including the description of these tools as "minimally invasive".

### Products and Research

- **NVIDIA Fleet Intelligence** became generally available on May 11, 2026. An open-source, read-only agent collects GPU telemetry, and on Blackwell and Vera Rubin it also runs a daily attestation against NVIDIA's reference values ([NVIDIA](https://developer.nvidia.com/blog/introducing-nvidia-fleet-intelligence-for-real-time-gpu-fleet-visibility-and-optimization/), [agent docs](https://docs.nvidia.com/fleet-intel/agent/overview/)).
- **From optional to required, for some.** On November 30 NVIDIA said it will require the tool for "non-US Neocloud providers", so they can "verify the identity and location of their products for BIS audits". It gave no date and didn't define "Neocloud". It said more than 100,000 GPUs are covered ([NVIDIA](https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs)).
- **Finer throttles.** Ma, Malek, Forzani and Wentzlaff (July 2026) propose limiting a GPU's cache and memory access as an adjustable alternative to a full shutdown, with performance cuts of up to 80% ([arXiv 2607.18069](https://arxiv.org/abs/2607.18069)).
- **Evidence without trusted chips.** A 2026 line of work gives up on trusting the accelerator. It would hash traffic with devices both sides can inspect, then replay random samples in a sealed room: "capture everything, challenge and audit random samples after". The author lists many parts as unbuilt ([Cankaya, MIRI draft](https://intelligence.org/wp-content/uploads/A-system-overview-for-near-term-low-trust-AI-compute-verification.pdf)).
- **The sceptical baseline.** RAND-led authors judge that security features in "the current and next generation of AI chips appear unlikely to be robust", and that staff interviews and whistleblower programmes "could be most readily available" ([Baker et al., 2025](https://arxiv.org/pdf/2507.15916)).

## ***Trade-offs & Open Problems***

---

*The mechanisms that reveal least are the ones that exist. Everything stronger runs into the same few questions about physical access, privacy and who holds the keys.*

- **The attacker has the chip.** CNAS notes commercial security features generally aren't built to resist a well-resourced attacker with physical access. It put hardening at 18 months to 4 years ([CNAS](https://www.cnas.org/publications/reports/secure-governable-chips)).
- **One flaw, millions of copies.** Every chip of a model shares a design. Hardware flaws often can't be patched, so a break may mean replacing chips ([Baker et al.](https://arxiv.org/pdf/2507.15916)). That's correlated failure, the thing [[Hybrid Fault Models]] warns about when a protocol leans on a trusted component.
- **Silence is ambiguous.** A chip that stops answering may be stolen, broken, in a crate or behind a firewall. Treat silence as guilt and honest users suffer; ignore it and it becomes the way out. [[Gossip and Membership|Failure detectors]] face the same choice between false alarms and missed failures.
- **Counting across chips.** A rule about one training run needs a fact about thousands of chips together. A meter on each says nothing about which ones worked on the same model.
- **Evidence leaks secrets.** Workload evidence can reveal what a company is building. Designs answer by releasing only a yes or no, a hash, or a zero-knowledge proof, and each is harder to build than a plain log.
- **False alarms cost real money.** A tamper sensor that wipes keys by mistake could take down part of a cluster ([O'Gara et al.](https://arxiv.org/pdf/2505.03742)).
- **Who holds the key?** A licence issuer or rule-setter gains power over every chip that listens. Splitting the authority limits abuse by one party and makes emergency fixes slower. O'Gara et al. call this "primarily a policy question, not a technical question".
- **Simple may beat clever.** At a RAND workshop, several experts argued that technically simpler solutions may be more secure, and that broad designs carry more misuse risk ([RAND, 2025](https://www.rand.org/pubs/conf_proceedings/CFA3056-1.html)).
- **Not confirmed here.** Whether S. 6088 has been signed, the text of Commerce's rule, and how far NVIDIA's requirement has been enforced.

## ***Resources***

---

*Start with O'Gara et al. for the map, Petrie for licensing, Shavit for the sampling idea, and the bill text for what the law actually says.*

- [O'Gara et al., "Hardware-Enabled Mechanisms for Verifying Responsible AI Development"](https://arxiv.org/pdf/2505.03742), 2025: the survey of four mechanism families.
- [Ansari, "Hardware-Level Governance of AI Compute"](https://arxiv.org/html/2604.04712v1), April 2026: 20 mechanisms rated for feasibility.
- [Aarne, Fist and Withers, "Secure, Governable Chips"](https://www.cnas.org/publications/reports/secure-governable-chips), CNAS, January 2024.
- [Kulp et al., "Hardware-Enabled Governance Mechanisms"](https://www.rand.org/content/dam/rand/pubs/working_papers/WRA3000/WRA3056-1/RAND_WRA3056-1.pdf), RAND, January 2024, and the [workshop insights](https://www.rand.org/pubs/conf_proceedings/CFA3056-1.html), June 2025.
- Petrie, [firmware-based offline licensing](https://arxiv.org/pdf/2404.18308) (May 2024) and [embedded off-switches](https://arxiv.org/html/2509.07637) (2025).
- FlexHEG [Part I: overview](https://arxiv.org/pdf/2506.15093) and [Part II: technical options](https://arxiv.org/pdf/2506.03409), April 2025.
- [Shavit, "What does it take to catch a Chinchilla?"](https://arxiv.org/pdf/2303.11341), 2023, and [Fang et al. on breaking proof of learning](https://arxiv.org/abs/2208.03567).
- [Baker et al., "Verifying International Agreements on AI"](https://arxiv.org/pdf/2507.15916), 2025: six layers of evidence, including staff interviews and whistleblowers.
- Detection studies: [Rahman and Tajdari](https://arxiv.org/html/2606.19262), [Gargiulo and Kulp](https://arxiv.org/html/2609.00309), [Monfared et al.](https://arxiv.org/abs/2602.09369), [Rahman on distributed training](https://arxiv.org/html/2605.29359).
- [Gu et al. on NVIDIA GPU confidential computing](https://arxiv.org/pdf/2507.02770) and the [Caliptra 2.1 specification](https://chipsalliance.github.io/caliptra-web/docs/2.1/index.html).
- Law: [S. 6088 as enrolled](https://www.govinfo.gov/content/pkg/BILLS-119s6088enr/xhtml/BILLS-119s6088enr.html) and the 2025 [S. 1705 as introduced](https://www.congress.gov/119/bills/s1705/BILLS-119s1705is.htm).

## ***Related Notes***

---

*The hardware underneath, the location half of the same policy, and older distributed-systems ideas that these designs reuse.*

- [[Secure Localization and Position Verification]]: where a chip is, and the signed-ping test the bill lists as an example.
- [[Confidential Computing]]: attestation, TEEs and the running list of attacks on them.
- [[TEE-Attested Block Building]]: what happened when a live system rested its trust on attestation.
- [[Boot Process]] and [[Integrity Measurement and IPE]]: measured boot and signing what a machine runs.
- [[Leases and Fencing]]: authority that expires, and numbers that only go up.
- [[Hybrid Fault Models]] and [[Failure Models]]: protocols that lean on a small trusted part inside an untrusted node.
- [[Accountability and BFT Forensics]]: making cheating leave evidence instead of preventing it.
- [[Multi-Datacenter Training]] and [[Distributed Training]]: training with less communication, which weakens cluster limits.
- [[Proofs of Storage and Retrievability]] and [[Verifiable Delay Functions and Randomness Beacons]]: challenges that show a resource is really there, or that time really passed.
- [[Recursive Proof Aggregation]]: turning many small proofs into one.
- [[Upgradeable Contracts and Admin Keys]] and [[Stateful Signature Key Management for Validators]]: who controls updates, and why rollback is dangerous.
- [[Silent Data Corruption]]: when a mismatch on replay is a broken chip, not a cheat.
- Planned: [[Tamper-Evident Logs and Auditing]].
