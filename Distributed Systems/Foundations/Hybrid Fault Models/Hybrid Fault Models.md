---
tags:
  - distributed-systems
  - foundations
  - failure-models
  - byzantine
  - consensus
status: complete
sources:
  - https://csl.sri.com/papers/csl-93-2/
  - https://ntrs.nasa.gov/api/citations/19940006716/downloads/19940006716.pdf
  - https://unpaywall.org/10.1007%2F3-540-56188-9_11
  - https://www.cs.utexas.edu/ftp/techreports/tr04-07.pdf
  - https://www.cs.utexas.edu/~lorenzo/papers/clement-sosp09.pdf
  - https://www.dpss.inesc-id.pt/~mpc/pubs/tc13-minimal.pdf
  - https://www.dpss.inesc-id.pt/~rodrigo/vft_eurosys15.pdf
  - https://web.eecs.umich.edu/~manosk/assets/papers/xft-osdi16-liu.pdf
  - https://www.usenix.org/conference/osdi16/technical-sessions/presentation/liu
  - https://arxiv.org/pdf/1804.01626
  - https://arxiv.org/pdf/1904.10067
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2022.38
  - https://eprint.iacr.org/2023/954
  - https://eprint.iacr.org/2025/1112
  - https://www.usenix.org/conference/usenixsecurity26/presentation/shrestha
  - https://decentralizedthoughts.github.io/2026-01-24-two-round-ps
  - https://arxiv.org/pdf/2607.04789
  - https://anza.xyz/blog/alpenglow-a-new-consensus-for-solana
created: 2026-11-29
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Ways a Node Can Be Wrong|Three Ways a Node Can Be Wrong]]
    - [[#Why a Crash Is Cheaper Than a Lie|Why a Crash Is Cheaper Than a Lie]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Core Bound: n = 3f + 2c + 1|The Core Bound: n = 3f + 2c + 1]]
    - [[#The Same Bound Under Other Names: UpRight and VFT|The Same Bound Under Other Names: UpRight and VFT]]
    - [[#Synchronous Hybrids|Synchronous Hybrids]]
    - [[#XFT: Betting That Lies and Partitions Don't Coincide|XFT: Betting That Lies and Partitions Don't Coincide]]
    - [[#Alive-but-Corrupt: Attackers Who Want Safety Broken, Not Liveness|Alive-but-Corrupt: Attackers Who Want Safety Broken, Not Liveness]]
    - [[#Fast Paths With Crash Slack: FaB, SBFT, Hydrangea, Orcaella|Fast Paths With Crash Slack: FaB, SBFT, Hydrangea, Orcaella]]
    - [[#Not to Be Confused With: Trusted-Component Hybrids|Not to Be Confused With: Trusted-Component Hybrids]]
    - [[#Cheat Sheet|Cheat Sheet]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A hybrid fault model counts different kinds of failure separately instead of pricing every failure as the worst kind. Because a crashed node can't lie, it costs fewer replicas to tolerate than a Byzantine one, so separating the two buys back nodes, latency or both.*

- **The idea:** classic [[Byzantine Fault Tolerance]] sizes the system as if every faulty node lies ($n = 3f + 1$). In practice most failures are crashes and slowdowns, and only a few nodes (if any) are malicious or corrupted. Hybrid models give each kind its own budget: $f$ Byzantine, $c$ crash, and in some models a third class such as alive-but-corrupt.
- **The headline bound:** under partial synchrony, tolerating $f$ Byzantine plus $c$ crash faults needs $n \ge 3f + 2c + 1$ ([Abraham, Dolev, Kagan, Stern, DISC 2022](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2022.38) state $n > 3f + 2k$ for partial synchrony). Each Byzantine fault costs 3 replicas, each crash only 2.
- **It keeps being rediscovered:** Thambidurai and Park's avionics model (1988), UpRight's $2u + r + 1$ (SOSP 2009), Visigoth (EuroSys 2015), XFT (OSDI 2016), Flexible BFT's alive-but-corrupt faults (CCS 2019), and in 2025 to 2026 a wave of fast-finality protocols (Hydrangea, Orcaella, Alpenglow's "20+20").
- **When it pays off:** when crashes dominate your real failure mix and you can still name a credible bound on liars. When you can't separate them (a silent node might be a liar waiting to equivocate), the hybrid model collapses back to pure Byzantine counting.

## ***The Problem***
---
*A single number $f$ forces you to choose between under-protecting (assume crashes only) and over-paying (assume every failure lies). Real fleets sit in between.*

[[Failure Models]] gives two classic price tags: $2f + 1$ nodes to survive $f$ crashes ([[Paxos]], [[Raft]]) and $3f + 1$ nodes to survive $f$ Byzantine nodes ([[Byzantine Fault Tolerance]]). That leaves a designer with an awkward choice:

- **Assume crashes only** and one corrupted or malicious node can break safety. CometBFT's docs point out that crash-fault systems like etcd and ZooKeeper can be broken by a single Byzantine fault (see [[Byzantine Fault Tolerance]]). Hardware that computes wrong answers without stopping, the theme of [[Silent Data Corruption]], is exactly such a fault.
- **Assume everything is Byzantine** and you pay for the worst case on every failure, including the far more common ones. A node that lost power can't equivocate, yet a $3f + 1$ protocol charges it the same as an attacker.

UpRight's authors put the cost argument plainly: if you have a crash-tolerant system that stays up through $u$ failures, "to use UpRight to also remain right despite $r$ commission failures, add $r$ machines." A 5-node crash-tolerant cluster ($u = 2$) becomes a 6-node cluster that also survives one liar, instead of the 7 nodes pure BFT would need for $f = 2$ ([UpRight, SOSP 2009](https://www.cs.utexas.edu/~lorenzo/papers/clement-sosp09.pdf)).

The question hybrid models answer: **how many nodes, and how much latency, do you need if you are told separately how many nodes may lie and how many may only stop?**

## ***Foundations***
---
*Two ideas carry the whole note: faults differ in what they can do to an honest node's view, and quorum overlap only has to beat the liars, not the crashes.*

### Three Ways a Node Can Be Wrong

The oldest hybrid taxonomy comes from flight-control computers. Thambidurai and Park split faults into three modes, as described by Lincoln and Rushby ([NASA CR-4527, 1993](https://ntrs.nasa.gov/api/citations/19940006716/downloads/19940006716.pdf)):

| Mode | What honest receivers see | Modern name |
|---|---|---|
| **Manifest (benign)** | "Detectably missing values" or values every good receiver can tell are bad | Crash, omission, failed checksum |
| **Symmetric** | "The same wrong value to every nonfaulty receiver" | Consistent corruption, a node that lies but doesn't equivocate |
| **Asymmetric** | "(Possibly) different wrong values" to different receivers | Byzantine, equivocation |

Systems papers later re-cut the same line as **omission vs commission**. UpRight defines an omission failure as a node that "fails to send one or more messages specified by the protocol and sends no incorrect messages" (crashes are a subset), and a commission failure as everything else, including sending a message the protocol doesn't specify ([UpRight](https://www.cs.utexas.edu/~lorenzo/papers/clement-sosp09.pdf)).

### Why a Crash Is Cheaper Than a Lie

Every quorum protocol needs two properties:

- **Availability:** a quorum must still form when every faulty node is silent. With $f$ Byzantine and $c$ crashed nodes, at most $n - f - c$ nodes are guaranteed to answer, so the quorum $q$ can be no bigger than that.
- **Intersection:** any two quorums must share at least one node that will not tell them different stories. A crashed node in the overlap is harmless: it either voted once before it stopped or never voted. Only a Byzantine node in the overlap can vote for both sides. So the overlap must hold at least $f + 1$ nodes.

That asymmetry is the whole trick. Crashes shrink the quorum you can wait for (they hurt availability) but don't threaten the overlap (they don't hurt safety). Byzantine nodes hurt both. The next section turns this into a formula.

## ***How We Got Here***
---
*The hybrid idea started in 1980s avionics, moved into datacenter systems around 2009 to 2016, and became a blockchain-latency tool in 2025 to 2026.*

```mermaid
timeline
    title Hybrid fault models
    1988 : Thambidurai and Park, benign / symmetric / asymmetric faults
    1992 : Garay and Perry, a continuum of failure models (t total, b Byzantine)
    1993 : Lincoln and Rushby find a flaw in the 1988 algorithm and fix it in PVS
    2006 : FaB Paxos, 5f+1 for two-step BFT, parameterized fast path
    2009 : UpRight, n = 2u+r+1 (omission vs commission)
    2013 : MinBFT, 2f+1 with a trusted counter (the other meaning of hybrid)
    2015 : Visigoth, adds slow-but-correct and correlated faults
    2016 : XFT and XPaxos, 2t+1 nodes with Byzantine tolerance outside anarchy
    2019 : SBFT n = 3f+2c+1 fast path : Flexible BFT alive-but-corrupt faults
    2022 : MixSync, n > 2f+k under synchrony, optimal
    2025 : Kudzu : Alpenglow 20+20
    2026 : Hydrangea 3f+2c+k+1 : Orcaella 5f+3c+1 : granular synchrony
```

- **Avionics (1988 to 1993).** Thambidurai and Park proposed the three-mode model with a modified Oral Messages algorithm (*Interactive Consistency with Multiple Failure Modes*, IEEE Symposium on Reliable Distributed Systems, 1988). Their claim was agreement "provided $n > 2a + 2s + b + m$, and $m \ge a$", with $a$, $s$, $b$ the asymmetric, symmetric and benign fault counts and $m$ the number of rounds. Lincoln and Rushby, formally verifying it in PVS for NASA flight-control work, found it fails for $n = 5$, $m = 1$ when the transmitter has a benign fault and one receiver is asymmetric, and published a corrected algorithm ([SRI CSL-93-2](https://csl.sri.com/papers/csl-93-2/)). The motivation was concrete: "a conventional Byzantine fault-tolerant architecture requires $3m + 1$ channels to tolerate $m$ simultaneous faults of any kind" ([NASA CR-4527](https://ntrs.nasa.gov/api/citations/19940006716/downloads/19940006716.pdf)).
- **Theory (1992).** Garay and Perry's *A continuum of failure models* (WDAG 1992) studied consensus where at most $t$ processes fail and at most $b \le t$ of those are Byzantine, proving lower bounds relating $n$, $t$ and $b$ ([Springer](https://unpaywall.org/10.1007%2F3-540-56188-9_11)).
- **Datacenter systems (2009 to 2016).** UpRight wanted BFT that ZooKeeper and HDFS operators would actually deploy, so it priced liars as an add-on to crash tolerance ([SOSP 2009](https://www.cs.utexas.edu/~lorenzo/papers/clement-sosp09.pdf)). Visigoth added slow-but-correct nodes and correlated faults ([EuroSys 2015](https://www.dpss.inesc-id.pt/~rodrigo/vft_eurosys15.pdf)). XFT went further and kept $2t + 1$ nodes, buying Byzantine tolerance by assuming liars and network partitions don't pile up at once ([OSDI 2016](https://www.usenix.org/conference/osdi16/technical-sessions/presentation/liu)).
- **Blockchains (2019 onward).** SBFT used crash slack $c$ to keep its fast path alive at 209 replicas ([arXiv](https://arxiv.org/pdf/1804.01626)). Flexible BFT introduced alive-but-corrupt faults, attackers who want forks rather than outages ([CCS 2019](https://arxiv.org/pdf/1904.10067)). The 2025 to 2026 fast-finality race (see [[One-Round BFT Finality]]) turned crash/Byzantine separation into the main lever for cutting committee size.

## ***How It Works***
---
*Most hybrid results are one quorum-intersection argument applied to different timing assumptions and different fault classes. Learn the core bound and the rest are variations.*

### The Core Bound: n = 3f + 2c + 1

Apply the two properties from [[#Why a Crash Is Cheaper Than a Lie|Foundations]] under partial synchrony:

$$
q \le n - f - c \qquad\text{and}\qquad 2q - n \ge f + 1 \;\;\Longrightarrow\;\; 2(n - f - c) - n \ge f + 1 \;\;\Longrightarrow\;\; n \ge 3f + 2c + 1
$$

**Plain English:** the quorum must be small enough to form with $f + c$ nodes silent, yet two such quorums must overlap in at least $f + 1$ nodes so at least one non-liar sits in the overlap. Solving gives three replicas per Byzantine fault and two per crash. With $c = 0$ it is classic BFT ($3f + 1$); with $f = 0$ it is classic crash tolerance ($2c + 1$). The DISC 2022 MixSync paper states this partial-synchrony requirement as $n > 3f + 2k$ for $f$ Byzantine and $k$ crash faults ([DISC 2022](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2022.38)); the derivation above is the standard intersection argument, written out by us.

**Worked example (6 nodes, $f = 1$, $c = 1$, our arithmetic).** $q = 6 - 1 - 1 = 4$.

- *Liveness:* node A has crashed and node B (the liar) stays silent. Nodes C, D, E, F are left, exactly 4, so a quorum still forms.
- *Safety:* suppose B equivocates, voting X with C, D, E and Y with F. X has its quorum {B, C, D, E}. A quorum for Y needs 4 votes, but only B and F will vote Y; A crashed (and if it voted before crashing, it voted once), and C, D, E already voted X and won't vote again. In general, any two 4-node quorums in 6 nodes share at least $2 \cdot 4 - 6 = 2$ nodes, at most one of which is B, so some node that votes only once sits in both. X and Y can't both commit.
- *Compare:* pure BFT surviving the same two failures must call both of them Byzantine ($f = 2$) and needs 7 nodes. Pure crash tolerance with 5 nodes survives 2 crashes but zero liars. The hybrid count gets "one liar and one crash" for one node more than crash-only.

| Budget for 2 failures | Nodes needed | Survives |
|---|---|---|
| Crash only, $c = 2$ | 5 | 2 crashes, 0 liars |
| Hybrid, $f = 1$, $c = 1$ | 6 | 1 liar + 1 crash, or 2 crashes |
| Pure BFT, $f = 2$ | 7 | 2 liars |

### The Same Bound Under Other Names: UpRight and VFT

**UpRight** counts $u$ = total failures it stays *up* through and $r$ = commission failures it stays *right* through (with $u \ge r$). It is "safe ('right') despite $r$ commission failures and any number of omission failures" and live during synchronous intervals with at most $u$ failures. Its agreement stage needs $2u + r + 1$ nodes and execution needs $u + r + 1$ ([UpRight](https://www.cs.utexas.edu/~lorenzo/papers/clement-sosp09.pdf)). Substitute $u = f + c$ and $r = f$:

$$
2u + r + 1 = 2(f + c) + f + 1 = 3f + 2c + 1
$$

Same bound, different bookkeeping. UpRight's example: $u = 3$, $r = 1$ survives three crashed nodes, or two crashed nodes plus one node sending wrong responses. Its costs were real but bounded: UpRight-ZooKeeper wrote at about 77% of ZooKeeper's throughput with $r = 1$ and used "significantly more CPU cycles" per request; UpRight-HDFS with $r = 1$ wrote at over 70% of HDFS's throughput ([UpRight](https://www.cs.utexas.edu/~lorenzo/papers/clement-sosp09.pdf)).

**Visigoth Fault Tolerance (VFT)** keeps $u$ and adds $s$ (how many correct nodes may be *slow*, past a bound $T$) and $o$ (how many commission faults may be *correlated*, meaning they could hit the same message-collection step). Its tight bound: no consensus exists when $n < u + \min(u, s) + o + 1$, so for $u > s$ it needs $n = u + s + o + 1$. The point is that inside one datacenter, assuming at most one slow node ($s = 1$) is reasonable, and that buys back replicas: the authors report 109% to 159% higher throughput per dollar than asynchronous BFT and up to 79% higher than asynchronous crash tolerance on EC2 ([VFT, EuroSys 2015](https://www.dpss.inesc-id.pt/~rodrigo/vft_eurosys15.pdf)).

### Synchronous Hybrids

With synchrony and signatures, everything gets cheaper, and the hybrid bound still splits the cost per fault class:

| Setting | Bound | Source |
|---|---|---|
| Synchronous, authenticated, $f$ Byzantine + $k$ crash | $n > 2f + k$, optimal for consensus and SMR | MixSync ([DISC 2022](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2022.38)) |
| Synchronous, $t$ Byzantine + $s$ send-omission + $r$ receive-omission | $n > 2t + r + s$ with a cryptographic setup (earlier: $n > 3t + r + s$) | Loss and Stern ([ePrint 2023/954](https://eprint.iacr.org/2023/954)) |
| Synchronous oral messages, $a$ asymmetric, $s$ symmetric, $b$ benign | $n > 2a + 2s + b + m$, $m \ge a$ rounds, as claimed for the 1988 algorithm (flawed; Lincoln and Rushby's corrected algorithm's exact bound not checked here) | Thambidurai and Park, via Lincoln and Rushby ([SRI](https://csl.sri.com/papers/csl-93-2/)) |

Reading the MixSync row: each Byzantine node costs 2 replicas, each crash 1. A 5-node synchronous system can survive 2 Byzantine faults, or 1 Byzantine plus 2 crashes, or 4 crashes (our arithmetic from $n > 2f + k$).

### XFT: Betting That Lies and Partitions Don't Coincide

XFT keeps the crash-tolerant replica count, $n = 2t + 1$, and asks a different question: *when* do Byzantine faults actually hurt? Its answer is "anarchy": at least one replica is non-crash-faulty **and** crash-faulty + non-crash-faulty + partitioned replicas together exceed $t$. Outside anarchy, XFT keeps safety ([XFT, OSDI 2016](https://web.eecs.umich.edu/~manosk/assets/papers/xft-osdi16-liu.pdf)).

- **No liars present:** stays consistent despite any number of crashed or partitioned replicas, like Paxos.
- **Liars present:** needs a majority of replicas to be correct and communicating synchronously.
- **XPaxos** runs each view on a synchronous group of only $t + 1$ active replicas; the rest are passive. A view change has every active replica in the new group collect the latest state and its proof, so a faulty new primary can't drop data. It adds a fault-detection mechanism that catches data-loss faults the first time they occur outside anarchy.
- **Cost:** in geo-replicated EC2 tests, XPaxos "performs almost as well in terms of throughput and latency as a WAN-optimized variant of Paxos" and beat PBFT and Zyzzyva ([XFT](https://web.eecs.umich.edu/~manosk/assets/papers/xft-osdi16-liu.pdf)).

**Worked example from the paper (5 replicas, $t = 2$):** three correct synchronous replicas, one correct but partitioned replica, one non-crash-faulty replica. Faulty + partitioned = 2 ≤ $t$, so this is not anarchy and XFT must stay consistent. The authors note that an authenticated synchronous Byzantine Generals protocol may violate consistency here, because it assumed the partitioned node was on time.

The bet XFT makes: an attacker who controls a replica still needs network trouble at the same moment to cause harm. That suits geo-replication across trusted operators; it is a poor fit when the attacker can also delay the network.

### Alive-but-Corrupt: Attackers Who Want Safety Broken, Not Liveness

Flexible BFT added a third class. Alive-but-corrupt (a-b-c) replicas "may arbitrarily deviate from the protocol in an attempt to break safety", but "if they cannot break safety, they will not try to prevent the system from reaching a (safe) decision" ([Flexible BFT, CCS 2019](https://arxiv.org/pdf/1904.10067)). The motivation is financial: in a blockchain, a fork can pay; an outage usually doesn't.

Because a-b-c nodes always vote, they never hurt availability, only intersection. Flexible Byzantine Quorums split the quorum into $q_r$ (for locking) and $q_c$ (for commit), giving, as fractions of $n$:

$$
\text{Safety: } B + A < q_c + q_r - 1 \qquad \text{Liveness: } B \le 1 - q_c
$$

where $B$ is the Byzantine fraction and $A$ the alive-but-corrupt fraction. **Example from the paper:** $q_r = 0.7$, $q_c = 0.8$ "can tolerate 0.2 Byzantine faults plus 0.3 a-b-c faults" (on the boundary of the strict inequality, as the paper's example is stated). The paper's client profiles include 1/5 Byzantine + 3/10 a-b-c, 1/10 + 1/2, and, for a client that trusts synchrony, 3/10 + 2/5. Different clients can pick different quorums over the same run.

### Fast Paths With Crash Slack: FaB, SBFT, Hydrangea, Orcaella

The second use of hybrid counting is latency. A two-message-delay ("one voting round") commit needs bigger quorums than a three-delay commit, so fast-path protocols pay extra replicas. Separating crashes lets them pay less, or keep the fast path when a few nodes are merely down.

| Protocol | Replicas | Fast path when | Otherwise |
|---|---|---|---|
| FaB Paxos (Martin and Alvisi, TDSC 2006) | $5f + 1$ | Always two-step ([UT TR-04-07](https://www.cs.utexas.edu/ftp/techreports/tr04-07.pdf)) | The later FaB, Zyzzyva, SBFT, Kudzu line uses $3f + 2p + 1$ with a fast path only when at most $p$ misbehave ([Decentralized Thoughts](https://decentralizedthoughts.github.io/2026-01-24-two-round-ps)) |
| SBFT (2019) | $3f + 2c + 1$ | Synchronous and at most $c$ crashed or straggling; commit on $3f + c + 1$ shares | Slower path ([arXiv](https://arxiv.org/pdf/1804.01626)) |
| Kudzu (DISC 2025) | $3f + 2p + 1$ | At most $p$ misbehave | Three rounds (see [[One-Round BFT Finality]]) |
| Hydrangea (USENIX Security 2026) | $3f + 2c + k + 1$ | Total faults (Byzantine or crash) at most $p = \lfloor (c + k)/2 \rfloor$ | Three rounds with $f$ Byzantine and $c$ crash ([ePrint 2025/1112](https://eprint.iacr.org/2025/1112)) |
| Orcaella (Mysten Labs, 2026) | $n \ge 5f + 3c + 1$, quorum $n - f - c$ | Always (unconditional) | Optional 4-delay "resilient path" against extra a-b-c replicas ([arXiv](https://arxiv.org/pdf/2607.04789)) |

- **SBFT** is the systems precedent: without slack, "even a single slow replica may tilt the system from the fast path to the slower path." Its 209-replica deployment ($f = 64$, $c = 8$, so $3 \cdot 64 + 2 \cdot 8 + 1 = 209$) across 15 regions recommended $c \le f/8$ for a few hundred replicas ([SBFT](https://arxiv.org/pdf/1804.01626)).
- **Hydrangea** proves its fast-path threshold is tight: no protocol can commit in two rounds under this model if $p > \lfloor (c + k + 2)/2 \rfloor$ ([ePrint 2025/1112](https://eprint.iacr.org/2025/1112)). Setting $c = k = p$ gives $n = 3f + 3p + 1$ ([Decentralized Thoughts](https://decentralizedthoughts.github.io/2026-01-24-two-round-ps)).
- **Orcaella** prices four kinds of replica: Byzantine (may equivocate), crash (stop without equivocating), alive-but-corrupt (stay live but may equivocate) and correct. "Crashed replicas count against $c$ rather than $f$ and so do not consume the Byzantine budget." Treating the same $c$ crashes as Byzantine would cost $5(f + c) + 1$ replicas (our arithmetic), so the split saves $2c$ ([Orcaella](https://arxiv.org/pdf/2607.04789)).

**Orcaella worked example (from the paper):** $n = 99$, $f = 16$, $c = 6$. Check: $5 \cdot 16 + 3 \cdot 6 + 1 = 99$. Quorum $q = 99 - 16 - 6 = 77$.

- Liveness survives 22 offline replicas (about 22%).
- One-round safety survives 16 equivocators (about 16%).
- The resilient path tolerates $f_{abc} < n - 3f - 2c = 39$ alive-but-corrupt replicas, so $f + f_{abc} \le 54$ (about 54%) equivocators for clients willing to wait 4 delays.

### Not to Be Confused With: Trusted-Component Hybrids

"Hybrid" also names a different idea: give each replica a small trusted component so it *can't* equivocate. MinBFT's USIG is a tamperproof local counter that signs a unique, sequential identifier onto every message; since a faulty server can't get two valid certificates for the same counter value, it can't send different messages under one identifier, and MinBFT and MinZyzzyva need only $2f + 1$ replicas ([Veronese et al., IEEE TC 2013](https://www.dpss.inesc-id.pt/~mpc/pubs/tc13-minimal.pdf)). That is a hybrid *architecture* (trusted plus untrusted parts), not a hybrid *fault count*. It turns would-be asymmetric faults into at most symmetric ones by construction, which is why it reaches the crash-tolerant replica count. The trust moves into the hardware or enclave.

### Cheat Sheet

| Model | Fault classes counted | Replicas | Main assumption |
|---|---|---|---|
| Crash ([[Paxos]], [[Raft]]) | $c$ crash | $2c + 1$ | Nobody lies |
| Classic BFT | $f$ Byzantine | $3f + 1$ | Every failure may lie |
| Hybrid partial synchrony (UpRight, MixSync's bound) | $f$ Byzantine + $c$ crash | $3f + 2c + 1$ | Liars bounded separately |
| VFT | $u$ total, $o$ correlated commission, $s$ slow | $u + s + o + 1$ ($u > s$) | Few slow nodes inside a datacenter |
| XFT | $t$ of crash + Byzantine + partitioned | $2t + 1$ | No anarchy |
| Synchronous hybrid (MixSync) | $f$ Byzantine + $k$ crash | $2f + k + 1$ | Bounded delays, signatures |
| Flexible BFT | Byzantine + alive-but-corrupt | Quorum fractions $q_r, q_c$ | Attackers want forks, not outages |
| Orcaella | $f$ + $c$ (+ a-b-c on resilient path) | $5f + 3c + 1$ | One-round finality always |
| Trusted component (MinBFT) | $f$ | $2f + 1$ | Tamperproof counter per node |

## ***Where It Is Now***
---
*As of November 2026, hybrid counting is mainstream in BFT research and deployed in at least one major chain, while datacenter systems still mostly pick crash-only.*

- **Fast-finality research is built on it (2025 to 2026).** Hydrangea appeared at USENIX Security 2026 with a matching lower bound ([USENIX](https://www.usenix.org/conference/usenixsecurity26/presentation/shrestha)). Orcaella (Mysten Labs, arXiv July 2026) applies $5f + 3c + 1$ to one-round finality and reports 257 ms DAG ordering latency against 339 ms for a $3f + 1$ Mysticeti baseline at low load in the authors' tests (see [[One-Round BFT Finality]]). The paper also cautions that the split is not free: a Byzantine-leaning split has a larger quorum that may have to reach a remote region, so it is "no longer latency-neutral" ([Orcaella](https://arxiv.org/pdf/2607.04789)).
- **Granular synchrony (January 2026).** Abraham, Nayak and Ranchal-Pedrosa note that "folklore" $3f + 2c + 1$ constructions get only a three-round good case, and show a protocol with $n = 3f + 2p + 1$ that commits in 2δ with $p$ Byzantine and 3δ with $f$ Byzantine plus $p$ crashes, under a "granular synchrony" assumption (at most $f$ honest parties delayed beyond Γ before GST) that sits between partial and full synchrony ([Decentralized Thoughts](https://decentralizedthoughts.github.io/2026-01-24-two-round-ps)). The same post notes Alpenglow reaches $3f + 2p + 1$ only by assuming the leader can't equivocate.
- **Deployed: Solana's Alpenglow "20+20".** Alpenglow tolerates "up to 20% adversarial stake and an additional 20% non-responsive stake" ([Anza](https://anza.xyz/blog/alpenglow-a-new-consensus-for-solana)), a hybrid budget in stake rather than nodes; its Votor component has run on Solana mainnet since October 21, 2026 (see [[One-Round BFT Finality]]). Weighted budgets connect to [[Weighted and Dynamic Quorums]] and [[Proof-of-Stake Consensus]].
- **Datacenter systems: still mostly crash-only.** We found no 2026 report of UpRight-, VFT- or XFT-style protocols replacing Raft or Paxos in a major production datastore; etcd, ZooKeeper and Consul remain crash-tolerant (see [[Byzantine Fault Tolerance]]). The pressure that would justify a small $f$ is growing, though: fleet-scale [[Silent Data Corruption]] and [[Gray and Fail-Slow Failures]] are faults that neither stop cleanly nor act maliciously. Whether a small Byzantine budget is the right answer to them, rather than end-to-end checksums ([[End-to-End Data Integrity]]), is our open question, not a claim from the sources.

## ***Trade-offs & Open Problems***
---
*Hybrid models trade a stronger assumption (you can bound liars separately) for fewer replicas or faster commits. The open questions are about whether that assumption holds and how to tell crashes from liars.*

| Choice | Buys | Costs |
|---|---|---|
| Separate $c$ from $f$ under partial synchrony | Each crash costs 2 replicas, not 3 | If a "crashed" node was really a liar holding back, you have one fewer liar of budget than you thought |
| XFT's $2t + 1$ | Crash-tolerant cost with Byzantine safety outside anarchy | Safety rests on liars and partitions not coinciding |
| Alive-but-corrupt class | Higher safety thresholds for clients who accept it | Assumes attacker motives (forks, not outages) |
| Crash slack on a fast path (SBFT, Hydrangea) | Fast path survives stragglers | Extra replicas and bigger messages; fast path still conditional |
| Unconditional fast path (Orcaella) | One-round finality always | $5f + 3c + 1$ replicas, larger quorums on wide-area links |
| Trusted component (MinBFT) | $2f + 1$ replicas | Trust in hardware or enclaves that can themselves fail or be broken |

Open problems:

- **A silent node is ambiguous.** The whole saving depends on a crash never later turning into a vote for the other side. A Byzantine node can act crashed and then equivocate, so it must be charged to $f$. Protocols have to make sure a node counted in $c$ can't be "resurrected" into $f$ territory, and operators have to make sure recovered nodes rejoin cleanly (see [[Reconfiguration]] and crash-recovery in [[Failure Models]]).
- **Who sets the split?** $f$ and $c$ are configuration, and the right split depends on the threat model. Orcaella shows the split changes quorum size and therefore latency across regions ([Orcaella](https://arxiv.org/pdf/2607.04789)).
- **Proof and forensics.** Commission faults leave signed evidence and omissions don't, which is the line [[Accountability and BFT Forensics]] builds on. A hybrid model's two classes line up with "provable" and "not provable" misbehavior.
- **Beyond counting.** Counting faults by kind is one generalization of the threshold model; [[Heterogeneous Quorum Systems]] goes further and lets each participant pick whom it trusts.
- **Evidence gap.** Most 2025 to 2026 results are proofs and authors' testbeds. UpRight and VFT measured real systems, but both are a decade old.

## ***Resources***
---
*Primary papers first, then explainers.*

- [A Formally Verified Algorithm for Interactive Consistency Under a Hybrid Fault Model](https://csl.sri.com/papers/csl-93-2/): Lincoln and Rushby, SRI CSL-93-2, 1993 (also [NASA CR-4527](https://ntrs.nasa.gov/api/citations/19940006716/downloads/19940006716.pdf)). Describes Thambidurai and Park's 1988 model and its flaw.
- [A Continuum of Failure Models for Distributed Computing](https://unpaywall.org/10.1007%2F3-540-56188-9_11): Garay and Perry, WDAG 1992.
- [Fast Byzantine Consensus](https://www.cs.utexas.edu/ftp/techreports/tr04-07.pdf): Martin and Alvisi, UT tech report (FaB Paxos, $5f + 1$).
- [UpRight Cluster Services](https://www.cs.utexas.edu/~lorenzo/papers/clement-sosp09.pdf): Clement et al., SOSP 2009.
- [Efficient Byzantine Fault-Tolerance (MinBFT)](https://www.dpss.inesc-id.pt/~mpc/pubs/tc13-minimal.pdf): Veronese, Correia, Bessani, Lung, Verissimo, IEEE TC 2013.
- [Visigoth Fault Tolerance](https://www.dpss.inesc-id.pt/~rodrigo/vft_eurosys15.pdf): Porto et al., EuroSys 2015.
- [XFT: Practical Fault Tolerance beyond Crashes](https://web.eecs.umich.edu/~manosk/assets/papers/xft-osdi16-liu.pdf): Liu, Viotti, Cachin, Quéma, Vukolić, OSDI 2016 ([USENIX page](https://www.usenix.org/conference/osdi16/technical-sessions/presentation/liu)).
- [SBFT: a Scalable and Decentralized Trust Infrastructure](https://arxiv.org/pdf/1804.01626): Gueta et al., DSN 2019.
- [Flexible Byzantine Fault Tolerance](https://arxiv.org/pdf/1904.10067): Malkhi, Nayak, Ren, CCS 2019.
- [Authenticated Consensus in Synchronous Systems with Mixed Faults (MixSync)](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2022.38): Abraham, Dolev, Kagan, Stern, DISC 2022 brief announcement.
- [Zombies and Ghosts: Optimal Byzantine Agreement in the Presence of Omission Faults](https://eprint.iacr.org/2023/954): Loss and Stern, ePrint 2023/954.
- [Hydrangea: Optimistic Two-Round Partial Synchrony with Improved Fault Resilience](https://eprint.iacr.org/2025/1112): Shrestha, Kate, Nayak, USENIX Security 2026 ([USENIX page](https://www.usenix.org/conference/usenixsecurity26/presentation/shrestha)).
- [Concurrent 2-round and 3-round BFT protocols under granular synchrony](https://decentralizedthoughts.github.io/2026-01-24-two-round-ps): Abraham, Nayak, Ranchal-Pedrosa, Decentralized Thoughts, Jan 2026.
- [Orcaella](https://arxiv.org/pdf/2607.04789): Kokoris Kogias and Sonnino, Mysten Labs, 2026.
- [Alpenglow: A New Consensus for Solana](https://anza.xyz/blog/alpenglow-a-new-consensus-for-solana): Anza, 2025.

## Related Notes

- [[Failure Models]] — The crash, omission and Byzantine classes this note counts separately, and the $2f + 1$ and $3f + 1$ bounds it generalizes.
- [[Byzantine Fault Tolerance]] — The pure-Byzantine baseline ($3f + 1$) that hybrid models relax.
- [[One-Round BFT Finality]] — Where crash/Byzantine separation is used to shrink fast-finality committees (Kudzu, Hydrangea, Orcaella, Alpenglow).
- [[Accountability and BFT Forensics]] — Commission faults leave evidence and omissions don't, the same line hybrid models draw.
- [[Heterogeneous Quorum Systems]] — A different generalization of the threshold model: per-participant trust instead of per-fault-class budgets.
- [[Weighted and Dynamic Quorums]] — Budgets in stake rather than node counts, as in Alpenglow's 20+20.
- [[Proof-of-Stake Consensus]] — The setting where alive-but-corrupt attackers (who want forks, not outages) are most plausible.
- [[Paxos]] — The crash-only baseline ($2f + 1$) that XFT matches in replica count.
- [[Raft]] — Crash-only consensus in etcd and Consul, where one Byzantine node can break safety.
- [[Reliable Broadcast]] — Equivocation, the asymmetric fault hybrid models price highest.
- [[Hardware-Enabled Compute Governance]] — Trusting a small sealed part inside a machine whose owner is the suspect.
- [[Silent Data Corruption]] — Hardware that computes wrong values without stopping, a real-world source of non-crash faults.
- [[Gray and Fail-Slow Failures]] — Slow-but-correct and partially failed nodes, the class Visigoth adds to the count.
- [[Wide-Area Consensus]] — Where XPaxos and Orcaella's quorum-size effects on latency matter.
- [[Reconfiguration]] — Removing and re-admitting nodes without letting a recovered node move from the crash budget into the Byzantine one.
- [[Rational Fault Tolerance]] — splitting nodes by motive (Byzantine, altruistic, rational) instead of by what they can do.
