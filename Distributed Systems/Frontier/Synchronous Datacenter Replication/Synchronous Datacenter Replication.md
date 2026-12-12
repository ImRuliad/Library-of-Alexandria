---
aliases:
  - Synchronous SMR in Data Centers
  - Lock-Step Replication
  - Round-Based Replication
  - Chora
  - SSR
  - Watchmaker
tags:
  - distributed-systems
  - consensus
  - replication
  - frontier
  - synchrony
  - smartnic
  - fpga
  - datacenter
status: complete
sources:
  - https://arxiv.org/html/2507.12792v1
  - https://arxiv.org/pdf/2507.12792
  - https://arxiv.org/abs/2507.12792
  - https://www.microsoft.com/en-us/research/wp-content/uploads/2026/09/ssr26ma.pdf
  - https://drops.dagstuhl.de/entities/document/10.4230/OASIcs.NINeS.2026.26
  - https://drops.dagstuhl.de/storage/01oasics/oasics-vol139-nines2026/OASIcs.NINeS.2026.26/OASIcs.NINeS.2026.26.pdf
  - https://swystems.usi.ch/publication/rovelli-so-cc-2025/
  - https://daviderovell0.github.io/assets/pdf/nano-consensus-preprint.pdf
  - https://arxiv.org/pdf/2608.24622
  - https://swystems.usi.ch/files/RovelliEugsterDCC.pdf
  - https://lamport.azurewebsites.net/pubs/using-time.pdf
  - https://groups.csail.mit.edu/tds/papers/Lynch/jacm88.pdf
  - https://www.cse.chalmers.se/edu/year/2012/course/EDA122/course-material-2012/Time_triggered_architecture.pdf
  - https://www.usenix.org/legacy/events/osdi08/tech/full_papers/mao/mao_html/index.html
  - https://files.usenix.org/s3fs-public/cdn/nsdi15-paper-ports.pdf
  - https://usenix.org/node/194955
  - https://arxiv.org/pdf/2010.06288
  - https://www.usenix.org/conference/nsdi23/presentation/alimadadi
  - https://decentralizedthoughts.github.io/2019-11-12-Sync-HotStuff
  - https://research.google/pubs/sundial-fault-tolerant-clock-synchronization-for-datacenters/
created: 2026-12-11
updated: 2026-12-11
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Timing Models|Three Timing Models]]
    - [[#What Synchrony Buys in Theory|What Synchrony Buys in Theory]]
    - [[#Rounds, and Why They Waste Time|Rounds, and Why They Waste Time]]
    - [[#Measuring How Synchronous a Network Is|Measuring How Synchronous a Network Is]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Two Camps, Timing for Safety or Timing for Speed|Two Camps, Timing for Safety or Timing for Speed]]
    - [[#Chora, Pulsing Rounds With a Responsive Fallback|Chora, Pulsing Rounds With a Responsive Fallback]]
    - [[#Worked Example, Three Replicas in Pulsing Mode|Worked Example, Three Replicas in Pulsing Mode]]
    - [[#Watchmaker, Running Like Clockwork|Watchmaker, Running Like Clockwork]]
    - [[#Nano-Consensus and scarHW, Consensus on the NIC|Nano-Consensus and scarHW, Consensus on the NIC]]
    - [[#SSR, a Synchronous Data Plane and a Software Control Plane|SSR, a Synchronous Data Plane and a Software Control Plane]]
    - [[#The Systems Side by Side|The Systems Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A small group of 2025 to 2026 research systems run state machine replication in lock-step rounds of one to thirty microseconds inside a data center. They are faster than leader-based Paxos and Raft because every replica sends one message per round, but they differ sharply in what happens when the timing assumption fails: some fall back to a normal protocol, some halt, and some only work if timing never fails.*

- **The idea.** Textbook consensus assumes the network can delay a message for any amount of time, so it uses timeouts and extra messages. A modern data center network, with [[Kernel Bypass Networking|kernel bypass]], FPGA SmartNICs and [[Clock Synchronization|hardware-synchronized clocks]], behaves almost like the *synchronous* model from theory: messages arrive within a known bound and clocks agree closely. These systems design for that case. Chora's authors put it as "modern data center systems can be designed to provide strong synchrony properties in the common case" ([Wan et al., 2025](https://arxiv.org/html/2507.12792v1)).
- **The shape.** All replicas propose in parallel, each replica multicasts one message per round that carries both its new proposal and its acknowledgments, and log order comes from (round, replica id) rather than from a leader. In Chora, POPUC and SSR a command commits about two rounds after it is proposed.
- **The split.** *Timing for safety:* Watchmaker (UPenn, NINeS 2026) and Nano-consensus (USI, SoCC 2025) are correct only while the timing bounds hold. *Timing for speed:* Chora (NUS, v2 Nov 2026), scarHW (USI, Aug 2026) and SSR (Max Planck and Microsoft Research, APSys 2026) stay safe when timing breaks, by switching to a responsive mode, treating late messages as lost, or halting the fast path and recovering in software.
- **The numbers, all from the authors.** Chora: 3.92 million ops/s with five RDMA replicas, 2.87x Mu. Watchmaker: about 3x Nezha's throughput without batching and a 540 µs failover. Nano-consensus: 1.03 µs median consensus latency on an FPGA. SSR: 14.9x and 24.9x a modeled NOPaxos baseline, but in a simulator.
- **Where it is now (Dec 2026).** Research only. No production database or coordination service uses lock-step rounds; the closest deployed relatives are leader-based hardware offloads and [[Clock-Assisted Consensus|clock-assisted]] fast paths.

## ***The Problem***
---
*Leader-based consensus spends most of its time on messages and waiting, not on work. Inside one data center a network round trip is only a few microseconds, so per-message costs and timeout slack dominate, and the leader becomes the bottleneck.*

In [[Raft]] or Multi-[[Paxos]], every command goes to the leader, which sends it to every follower and collects acknowledgments. The leader handles $O(N)$ messages per command while followers handle $O(1)$. In a wide-area network that is fine, because the round trip dominates. In a data center with [[RDMA and Datacenter Transports|RDMA]] or DPDK the round trip is a couple of microseconds, and the leader's message processing becomes the limit. Chora's measurements show it plainly: with seven replicas Multi-Paxos reached 0.69 million ops/s, under a third of the 2.44 million a round-based design reached on the same DPDK stack ([Wan et al., v1, Table 1](https://arxiv.org/html/2507.12792v1)).

The other cost is **timeouts sized for the worst case**. A protocol that must survive arbitrary delay cannot tell a slow replica from a dead one, so it waits generously before acting, and its failover takes milliseconds or seconds even when the network almost never delays a packet by more than a few microseconds. The [[Asynchronous Consensus|FLP result]] says no deterministic protocol can avoid this entirely under asynchrony; practical protocols assume *partial synchrony* and pay for it with conservative timers ([[Failure Models]]).

The question these systems ask: if the network and clocks inside one data center are in practice predictable to within microseconds, what do you gain by designing for that, and how do you stay safe on the rare occasions when it is not?

## ***Foundations***
---
*You need three ideas: the three timing models from theory, what a known delay bound lets a protocol do, and why rounds waste time unless they are sized tightly. The rest of the note is about turning a data center into something close to the synchronous model.*

### Three Timing Models

| Model | What it assumes | Consequence |
|---|---|---|
| **Asynchronous** | No bound on message delay or processing speed | Deterministic consensus is impossible with even one crash ([[Asynchronous Consensus]]) |
| **Partially synchronous** | A bound exists but is unknown, or holds only after an unknown Global Stabilization Time (GST) | Safety never depends on timing; liveness waits for good periods. Paxos, Raft, PBFT live here |
| **Synchronous** | A known bound $\Delta$ on message delay, and on clock skew $\Phi$ if clocks are used | Protocols can proceed in lock-step rounds and treat silence as information |

Dwork, Lynch and Stockmeyer defined partial synchrony in 1988 in two versions: one where "fixed bounds ... exist, but they are not known a priori" and one where "the bounds are known, but are only guaranteed to hold starting at some unknown time T" ([DLS, JACM 1988](https://groups.csail.mit.edu/tds/papers/Lynch/jacm88.pdf)). Every production consensus system uses this model, because it never lets a late message break safety. See [[Failure Models]] and [[Time and Clocks]].

### What Synchrony Buys in Theory

A known bound lets a node learn something from *not* hearing a message. Lamport made this the core of a 1984 paper: "Using clocks, one can convey information by not doing something" ([Lamport, TOPLAS 1984](https://lamport.azurewebsites.net/pubs/using-time.pdf)). If replica B was due to speak in round 7 and said nothing by the end of round 7, B is faulty. No timeout guesswork is needed, so failover can take one or two rounds.

It also changes how many replicas you need:

| Failures | Partial synchrony | Synchrony |
|---|---|---|
| Crash (fail-stop) | $N \ge 2f+1$ ([DLS](https://groups.csail.mit.edu/tds/papers/Lynch/jacm88.pdf)) | Any number: DLS note that $N$-resilient protocols exist even for authenticated Byzantine faults, "and, therefore, also for fail-stop" |
| Byzantine, no signatures | $N \ge 3f+1$ | $N \ge 3f+1$ |
| Byzantine SMR with signatures | $N \ge 3f+1$ ([[Byzantine Fault Tolerance]]) | $f < N/2$, e.g. Sync HotStuff ([Nayak and Ren, 2019](https://decentralizedthoughts.github.io/2019-11-12-Sync-HotStuff)) |

The catch, stated by the Sync HotStuff authors: "a single failed message can result in safety loss." A synchronous protocol counts any node that misses the bound as faulty, so one slow packet at an honest node can use up the fault budget. That is why the systems below either measure their bounds obsessively or refuse to let timing touch safety. The [[Hybrid Fault Models]] note covers the middle ground of protocols that mix assumptions.

### Rounds, and Why They Waste Time

A **round-based** protocol has every replica send one message per round and act only at round boundaries. Its appeal is message efficiency: each replica sends one multicast per round regardless of how many commands it carries or acknowledges, so the bottleneck message cost per command is $O(1)$ instead of the leader's $O(N)$. The cost is **pipeline bubbles**, Chora v2's term for time a replica spends idle inside a round ([Wan et al., v2](https://arxiv.org/pdf/2507.12792)):

- **Propagation bubble.** A conventional round must last long enough for messages sent at its start to arrive and be processed before it ends:

$$
T_{\text{conventional}} \approx \delta + N t \qquad\qquad T_{\text{decoupled}} \approx N t
$$

where $\delta$ is the one-way propagation delay and $t$ the time to process one peer's message. In plain English: a conventional round waits for the wire *and* the work; a round that lets replicas process messages that belong to earlier rounds only waits for the work.

*Worked example, from Chora's three-replica RDMA testbed:* propagation was $\delta = 2.32$ µs and processing about $0.77$ µs. A conventional round is about $2.32 + 0.77 = 3.09$ µs, of which three quarters is waiting. A decoupled round is about $0.77$ µs, and Chora measured about $0.83$ µs on average, so roughly 3.7 times as many rounds per second ([v2](https://arxiv.org/pdf/2507.12792)).

- **Jitter bubble.** Rounds must also include slack for variation in delay and processing, so a replica that finishes early waits for the boundary. This is where the network's predictability matters.

### Measuring How Synchronous a Network Is

Chora v1 defines an $x$-th percentile **synchrony coefficient** as the ratio of mean to tail delay ([Wan et al., v1](https://arxiv.org/html/2507.12792v1)):

$$
S^{x} = \frac{\mu(d)}{p_{x}(d)}
$$

In plain English: if you size a round to cover the $x$-th percentile delay, $S^x$ is the fraction of that round the average message actually needs; $S = 1$ is perfectly synchronous. v2 restates it as "the fraction of a round spent on useful processing once the round is bounded to cover that variation."

*Worked example.* Mean delay 2.0 µs and p99 delay 2.2 µs gives $S^{99} = 2.0/2.2 \approx 0.91$: rounds sized for the tail are 91% useful. Mean 2.0 µs and p99 20 µs gives $S^{99} = 0.1$: rounds must last 20 µs and are 90% idle on average, which wipes out the benefit. Chora's emulation found throughput tracked $S$: sampled $S^{90}$ values of 0.26, 0.11 and 0.05 gave correspondingly lower efficiency.

## ***How We Got Here***
---
*Synchronous replication is old: safety-critical control systems have run on time-triggered rounds since the 1990s. Data centers spent two decades on asynchronous-safe protocols, then hardware offloads and nanosecond clocks made the synchronous assumption look realistic again.*

```mermaid
timeline
    title From time-triggered control to microsecond replication
    1984 : Lamport, state machines driven by synchronized clocks
    1988 : Dwork, Lynch, Stockmeyer define partial synchrony
    2003 : Time-Triggered Architecture in flight and brake-by-wire
    2008 : Mencius rotates log slots among replicas
    2015 : Speculative Paxos, approximate synchrony in data centers
    2016 : Consensus in a Box runs Zab on an FPGA
    2019 : Sync HotStuff, practical synchronous BFT
    2020 : Mu, RDMA consensus in microseconds
         : Sundial, 100 ns clock bounds at Google
    2023 : Waverunner offloads Raft replication to SmartNICs
    2025 : Chora v1, pulsing rounds with a responsive mode
         : Nano-consensus on an FPGA IPU
    2026 : Watchmaker, quasi-synchronous SMR
         : scarHW and POPUC, mostly-synchronous on FPGAs
         : SSR, synchronous data plane on SmartNICs
         : Chora v2 reframes synchrony as a performance property
```

**The synchronous tradition (1984 to 2003).** Lamport's "Using Time Instead of Timeout" ran a state machine "in real clock time," with each process issuing commands at clock ticks so that "process failure does not impede system progress," assuming synchronized clocks, bounded delay and a Byzantine-tolerant broadcast ([TOPLAS 1984](https://lamport.azurewebsites.net/pubs/using-time.pdf)). The Time-Triggered Architecture took the idea to safety-critical hardware: nodes share "a fault-tolerant global time base," communication follows "an a priori–specified time-division multiple access (TDMA) schedule," and a faulty node is "consistently detected by the membership protocol and isolated within two TDMA rounds." Honeywell chose it for flight control in 2000, and it was used in brake-by-wire and train-control work ([Kopetz and Bauer, Proc. IEEE 2003](https://www.cse.chalmers.se/edu/year/2012/course/EDA122/course-material-2012/Time_triggered_architecture.pdf)). Watchmaker's fixed transmission slots are this design moved into a data center.

**The partially synchronous era.** General-purpose systems went the other way after DLS: Paxos, Viewstamped [[Replication]] and later [[Raft]] never rely on timing for safety, because shared networks and garbage-collected servers can stall for seconds. One idea from this era matters here: **Mencius** (OSDI 2008) pre-assigned log slots round-robin to replicas so every replica could propose without a single leader, with idle replicas skipping their slots ([Mao, Junqueira, Marzullo](https://www.usenix.org/legacy/events/osdi08/tech/full_papers/mao/mao_html/index.html)). Chora's slot assignment and skipping descend from it, and Mencius is one of Chora's baselines.

**Data centers rediscover predictability (2015 to 2020).** Speculative Paxos argued for "approximate synchrony in data center networks" and built on mostly-ordered multicast ([Ports et al., NSDI 2015](https://files.usenix.org/s3fs-public/cdn/nsdi15-paper-ports.pdf)); that ordering line is in [[Network-Ordered Replication]]. Consensus in a Box put ZooKeeper's atomic broadcast on an FPGA, arguing that "consensus (atomic broadcast) can be removed from the critical path of performance by moving it to hardware" ([István et al., NSDI 2016](https://usenix.org/node/194955)). Mu replicated a request in about 1.3 µs over RDMA ([Aguilera et al., OSDI 2020](https://arxiv.org/pdf/2010.06288)); see [[RDMA and Datacenter Transports]]. Google's Sundial reached a "~100ns time-uncertainty bound under various types of failures" ([Li et al., OSDI 2020](https://research.google/pubs/sundial-fault-tolerant-clock-synchronization-for-datacenters/)), which made microsecond rounds plausible on the clock side; see [[Clock Synchronization]] and [[PTP in Practice]].

**Hardware offload without synchrony (2023).** Waverunner offloaded only Raft's replication path to FPGA SmartNICs and kept leader election and recovery in software, reaching a 99th percentile latency of 1.8 µs ([Alimadadi et al., NSDI 2023](https://www.usenix.org/conference/nsdi23/presentation/alimadadi)). Its fast-path/slow-path split reappears in SSR, and it is the baseline for Nano-consensus and scarHW.

**Synchrony comes back (2025 to 2026).** In a short span, five groups built replication on datacenter synchrony, described below. They share the bet that a single data center, or a dedicated part of one, can be made predictable enough to run in lock-step most of the time.

## ***How It Works***
---
*All five systems run rounds of one to thirty microseconds, give every replica its own log slots, and (where the papers say) commit about two rounds after a proposal. What separates them is what they do when a message misses its round: trust the bound, fall back, treat it as lost, or halt.*

### Two Camps, Timing for Safety or Timing for Speed

| | Timing for safety | Timing for speed |
|---|---|---|
| Systems | Watchmaker, Nano-consensus | Chora, scarHW (POPUC), SSR |
| A late message is | A fault the bounds rule out by construction | A missing message: retransmit, skip, or halt |
| If the bounds break | Correctness is not guaranteed | Still safe; slower, stalled or halted |
| What it buys | Fewer replicas, one-way protocols, sub-ms failover | Safety that does not depend on the network team |

Watchmaker says it plainly: it "is the first practical SMR protocol that relies on fine-grained synchrony for correctness" ([Newatia et al.](https://drops.dagstuhl.de/storage/01oasics/oasics-vol139-nines2026/OASIcs.NINeS.2026.26/OASIcs.NINeS.2026.26.pdf)). Chora v2 says the opposite of itself: strong synchrony is "a common-case performance property rather than an additional safety assumption" ([v2](https://arxiv.org/pdf/2507.12792)).

### Chora, Pulsing Rounds With a Responsive Fallback

Chora (Yiliang Wan, Jialin Li and others at NUS, A*STAR and ETH Zurich) is a crash-fault protocol for $N = 2f+1$ replicas with quorum $q = f+1$; "Byzantine behavior is outside of our scope."

- **Slots.** Within a view, log slots are assigned round-robin, so replica $i$ owns slots $nR + i$ (plus a view base). Every replica proposes in parallel; restricting slots to one replica turns Chora into a single-leader protocol.
- **Pulses.** In *pulsing mode*, each replica sends one multicast per round carrying a proposal for its next slot and a cumulative acknowledgment, "so each message doubles as a proposal and an ack" ([v1](https://arxiv.org/html/2507.12792v1)).
- **Commit rule.** A replica "commits and executes a command once it receives quorum acknowledgment for all proposals up to the command." With replicas' cumulative acknowledgment indices sorted in descending order $a_{(1)} \ge a_{(2)} \ge \dots \ge a_{(N)}$:

$$
\text{committed prefix} = a_{(q)}, \qquad q = f + 1
$$

In plain English: the log is committed up to the highest slot that at least a majority of replicas have stored. *Example:* with three replicas, acknowledgments $\{A{:}\,5,\ B{:}\,2,\ C{:}\,4\}$ sort to $5, 4, 2$; $q = 2$, so slots up to 4 are committed.
- **Decoupled rounds.** A Chora round "doesn't require nodes to process messages from the same round": each replica processes peers' pulses from earlier rounds, which removes the propagation bubble. In v2 the runtime enforces a hard minimum round length $\tau$ and a soft deadline $T$ that a controller tunes online, on a dedicated core with DPDK and either RDMA (RoCEv2 unreliable datagrams for hardware multicast) or UDP.
- **Gaps and laggards.** Missing proposals are repaired with PROPOSE-NACK, PROPOSE-RECOVER and NO-OP messages; a lagging replica proposes NO-OPs over its slots so others are not blocked (the Mencius skip). A view change collects a quorum of votes and can exclude a failed replica.
- **Responsive mode.** "Chora falls back to a responsive mode when our synchrony property is violated": replicas send on receipt, like an ordinary partially synchronous protocol. In v2, replicas report clock health (sync status and error bound) and pipeline health (overruns, quota misses, messages per committed operation); on sustained degradation a controller disseminates a switch with a monotonic sequence number, and it switches back only after a longer healthy window, because "different entry and return thresholds prevent repeated switching." Both modes share the log, so no view change is needed. The paper gives no numeric thresholds.
- **Safety.** v1's appendix proves "If a command c is committed at slot s, no other command can be committed at s" using quorum intersection and log-matching arguments. The proof is about the protocol, not the implementation.

```mermaid
stateDiagram-v2
    [*] --> Pulsing
    Pulsing --> Responsive: sustained overruns, quota misses or bad clock health
    Responsive --> Pulsing: longer healthy window
    Pulsing --> ViewChange: replica failure suspected
    Responsive --> ViewChange: replica failure suspected
    ViewChange --> Pulsing: new view installed
    note right of Responsive
        Same log and ack state.
        Sends on receipt, like Multi-Paxos.
    end note
```

### Worked Example, Three Replicas in Pulsing Mode

A simplified run of Chora's pulsing mode with replicas A, B, C ($N = 3$, $f = 1$, $q = 2$). Slot $3r + i$ belongs to replica $i$ (A = 0, B = 1, C = 2). Each pulse is written `P(slot, ack)`, where `ack` is the highest contiguous slot the sender has stored.

| Round | A sends | B sends | C sends | What each replica knows after processing |
|---|---|---|---|---|
| 0 | P(0, -) | P(1, -) | P(2, -) | Everyone stored slots 0, 1, 2 |
| 1 | P(3, ack 2) | P(4, ack 2) | P(5, ack 2) | Acks $\{2, 2, 2\}$, $a_{(2)} = 2$: commit slots 0 to 2 |
| 2 | P(6, ack 5) | P(7, ack 5) | P(8, ack 5) | Commit slots 3 to 5 |

Three commands commit per round with three messages sent in total, one per replica, and a command commits two rounds after it is proposed. With rounds of about 1 µs that is roughly 2 µs plus execution.

Now C's round-1 pulse arrives late. In round 1, A and B process only each other's pulses: acks are A = 2 (own), B = 2, and slot 5 is missing. Slots 0 to 2 still commit (two acks suffice), but slots 6 onward wait behind the hole at 5. A and B send PROPOSE-NACK for slot 5; C, as owner, re-proposes it, and the log moves on. If C stays late round after round, pipeline health degrades and the group switches to responsive mode, or a view change excludes C. Nothing unsafe happens either way, which is the point of Chora's design.

```mermaid
sequenceDiagram
    participant A
    participant B
    participant C
    Note over A,C: Round 0
    A->>B: P(0)
    A->>C: P(0)
    B->>A: P(1)
    B->>C: P(1)
    C->>A: P(2)
    C->>B: P(2)
    Note over A,C: Round 1: proposals plus acks
    A->>B: P(3, ack 2)
    A->>C: P(3, ack 2)
    B->>A: P(4, ack 2)
    B->>C: P(4, ack 2)
    C->>A: P(5, ack 2)
    C->>B: P(5, ack 2)
    Note over A,C: Two of three acks cover slot 2, so slots 0 to 2 commit
```

### Watchmaker, Running Like Clockwork

Watchmaker (Karan Newatia, Andreas Haeberlen, Linh Thi Xuan Phan and others at UPenn, NINeS, March 2026) assumes a **quasi-synchronous** single-tenant data center with a dedicated replica network, a dedicated clock network and no cross traffic, where "the system has the means to guarantee" its bounds ([Newatia et al.](https://drops.dagstuhl.de/storage/01oasics/oasics-vol139-nines2026/OASIcs.NINeS.2026.26/OASIcs.NINeS.2026.26.pdf)).

- **Bounds.** $\Delta = 30$ µs message delay and clock error $\Phi = \pm 3$ µs, with "a 15 µs transmission window for each replica." Clocks resynchronize from a shared external pulse wired to each server's RS-232 CTS pin.
- **TDMA sends.** Replicas transmit only in fixed slots, checked offline by simulating the network so that "queue overflows cannot occur." A dedicated core spins on the TSC and sends at the scheduled instant, inside "a small kernel of our own" (1,434 lines of C++ plus 132 of assembler, with its own X710 NIC driver).
- **Commit.** Packets carry sequence numbers and high-water marks; a replica executes a request once every live replica's high-water mark covers it.
- **Failures.** Up to $k$ consecutive missing packets on a link are treated as corruption and retransmitted; a longer gap means a crash, replicas exchange DEAD messages and skip the dead replica's slots. The authors call the bound on consecutive losses "the key 'leap of faith' that the quasi-synchronous model requires." Execution stops when the live set lacks a majority, so it runs $2f+1$ replicas when partitions are in scope, though the abstract says it "needs only half as many replicas to tolerate the same number of faults" in its model.
- **Evidence for the model.** A 24-hour run sent 6 billion packets over 10 Gbps with "exactly zero" omissions or corruptions, inter-arrival times between 13 and 17 µs. The paper does not analyze what happens if a packet exceeds $\Delta$, noting only that "proofs for the synchronous model will not necessarily hold in the quasi-synchronous model."
- **Numbers (three replicas).** 700K requests/s without batching, "about three times as high as Nezha's," 28M/s with batching; 262 µs median and 443 µs p99 latency at 95% load against Nezha's p99 over 59 ms; crash downtime about 540 µs versus about 300 ms for NOPaxos and 4 s for Nezha. On stock Linux with DPDK it falls to 545K requests/s at 4.5 ms median.

### Nano-Consensus and scarHW, Consensus on the NIC

Davide Rovelli, Patrick Eugster and colleagues at USI (with SAP) argue for treating a cluster as a "large digital circuit," using programmable network devices to send ultra-low-jitter clock packets so that timeouts become reliable ([Rovelli and Eugster, DCC](https://swystems.usi.ch/files/RovelliEugsterDCC.pdf)). Two systems follow.

**Nano-consensus** (SoCC, November 2025) runs on the FPGA of an Altera F2000X-PL IPU ([Rovelli et al.](https://swystems.usi.ch/publication/rovelli-so-cc-2025/); [preprint](https://daviderovell0.github.io/assets/pdf/nano-consensus-preprint.pdf)). Messages go over redundant multicast trees; a receiver that gets fewer copies than trees within its window reports a network fault. Its one-way imposition protocol has the lowest-id live process impose a value that followers simply adopt, with no quorum, so it claims to tolerate $n-1$ crashes, the synchronous bound from the Foundations table. The measured interaction bound was 1.41 µs (maximum 1.48 µs over about 115 billion packets in a 40-day test), with a 2 µs timeout. On a detected network fault nodes perform a "safe exit" and "simply stop processing consensus messages." Reported results: 1.03 µs median consensus latency and 2 µs failover, on a three-node cluster. Safety depends on the network staying synchronous; the preprint itself has some inconsistent speedup figures between abstract and body.

**scarHW** (arXiv, August 2026) is the same group's move to timing-for-speed ([Rovelli et al.](https://arxiv.org/pdf/2608.24622)). Its POPUC protocol does "collaborative consensus": "all replicas propose values simultaneously and, after two rounds, output an ordered array." Bounds on interaction latency and clock drift are used for performance only; late messages are discarded and count as omission failures, so "scarHW guarantees consistent replication despite any number of omission failures." With $N = 2t+1$, a replica that sees more than $t$ failures "self-declares itself faulty and quits execution," and the cluster stalls at $t+1$ failures, as an asynchronous service would. The protocol is specified and model-checked in TLA+ with Apalache. On AMD Alveo U50 SmartNICs with 2.7 µs rounds it reports up to 2.5x Waverunner's throughput above three replicas and runs up to 59 replicas; the paper calculates a ceiling of about 140 nodes from the Ethernet MTU.

### SSR, a Synchronous Data Plane and a Software Control Plane

SSR (Yuke Ma and Yiting Xia at the Max Planck Institute for Informatics, Paolo Costa at Microsoft Research, APSys, September 2026) starts from the observation that "normal-case replication is timing-sensitive and repetitive, while failure recovery is irregular" ([Ma, Costa, Xia](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/09/ssr26ma.pdf)). The fabric gives bounded delivery and precise clocks; host software does not. So it splits along that line.

```mermaid
flowchart LR
    subgraph R1[Replica]
        H1[Host control plane<br/>election, state transfer,<br/>reconfiguration]
        N1[SmartNIC data plane<br/>synchronous rounds]
        H1 <-->|PCIe DMA, MMIO| N1
    end
    subgraph R2[Replica]
        H2[Host control plane]
        N2[SmartNIC data plane]
        H2 <--> N2
    end
    N1 <-->|round messages over the fabric| N2
    H1 <-.->|RPC, only during recovery| H2
```

- **Rounds.** Synchronized hardware clocks align round boundaries; a round length $\Delta$ covers fabric delay, NIC processing and clock error. A message counts only if it arrives before its round closes; late, stale or wrong-round messages are ignored. Every active replica proposes one command per round, ordered by (round, replica id), and proposals commit two rounds later with no leader.
- **Sound sets.** Each replica carries a bitmap of replicas it considers sound. It commits only when a majority $q = \lfloor |M|/2 \rfloor + 1$ supports the same bitmap. The set may only shrink and must include the sender, which "prevents the fast path from expanding or silently forking under ambiguous evidence."
- **Halt and recover.** If any check fails, "the data plane halts and raises an interruption to the control plane." Host software elects a coordinator, gathers committed prefixes, repairs laggards by state transfer, and installs a new configuration (fresh run id, membership and activation round) with two-phase commit; see [[Reconfiguration]].
- **Safety.** Same-round agreement follows from majority intersection; divergent sound sets are exposed in the next round, so at least one branch halts before both can keep externalizing commands; run ids keep recovery from creating conflicting fast-path commits. In the authors' words, "safety remains in the data plane."
- **Evaluation caveat.** The results come from a protocol-level simulator using round lengths measured on a Tofino and Alveo U200 testbed, excluding host-to-NIC costs. With 2 µs rounds it reports 14.9x (3 replicas) and 24.9x (5 replicas) the throughput of the best baseline (a best-case NOPaxos model and Watchmaker modeled at 30 µs), 4 µs fast-path commits and about 0.15 ms recovery. The authors are "actively building a full-system FPGA SmartNIC implementation."

### The Systems Side by Side

| System | Runs on | Round or bound | Safety if timing breaks | On trouble | Faults | Evidence |
|---|---|---|---|---|---|---|
| Chora (NUS, 2025 to 2026) | Host, DPDK with RDMA or UDP | About 0.8 to 1 µs rounds | Safe (partial synchrony) | Switch to responsive mode; view change | $f$ crashes of $2f+1$ | Testbed and AWS EC2 |
| Watchmaker (UPenn, 2026) | Custom kernel, external clock pulse | $\Delta = 30$ µs, $\Phi = \pm 3$ µs | Not guaranteed | Over $k$ losses means crash; halt without majority | Crashes; $2f+1$ with partitions | 3-replica testbed |
| Nano-consensus (USI, 2025) | FPGA on an IPU | 2 µs timeout, 1.41 µs measured | Not guaranteed | Safe exit: stop processing | $n-1$ crashes | 3-node cluster |
| scarHW / POPUC (USI, 2026) | FPGA SmartNIC | 2.7 µs rounds | Safe (late = omission) | Self-declare faulty, quit; stall at $t+1$ | $t$ of $2t+1$, crash and omission | Up to 59 replicas |
| SSR (MPI and MSR, 2026) | FPGA SmartNIC plus host | 2 µs rounds | Safe per its fast-path theorem | Halt; host recovery and reconfiguration | Majority of membership | Simulator |

## ***Where It Is Now***
---
*As of December 2026 synchronous datacenter replication is a research topic with five active designs, all crash-fault only, none in production. The field is moving toward timing for speed with a safe fallback, and toward FPGA SmartNICs as the place where tight rounds are achievable.*

- **The safety question is settling toward fallback.** Chora's November 2026 revision (v2, retitled "Reducing Pipeline Bubbles in Message-Efficient State Machine Replication") reframed the work from "practical network synchrony" to message efficiency, with correctness under partial synchrony and synchrony only for throughput ([arXiv history](https://arxiv.org/abs/2507.12792)). The USI group made the same move from Nano-consensus (2025, safety depends on timing) to scarHW (2026, safe under any omissions). Watchmaker is the clearest remaining case for trusting the bounds, and it requires a dedicated, single-tenant network to justify them.
- **Hardware is where the tight rounds are.** Nano-consensus, scarHW and SSR run the protocol on FPGA SmartNICs; Chora and Watchmaker show the price of host software, from Watchmaker's custom kernel to its drop from 700K to 545K requests/s and 4.5 ms median on stock Linux. With Tofino switches discontinued ([[In-Network Computing]]), NICs and DPUs are the remaining programmable devices; see [[SmartNIC and DPU Offload]].
- **The cloud is the hard case.** Chora v2's AWS EC2 runs show the gain shrinking: inside one availability zone it reached 0.88 million ops/s against 0.79 for its own responsive mode; across zones 0.65 against 0.36 for Multi-Paxos ([v2](https://arxiv.org/pdf/2507.12792)). Shared tenancy brings jitter that rounds must absorb, which lowers $S$.
- **Clocks are good enough; host timing is not.** Sundial-class fabrics give about 100 ns uncertainty ([Google](https://research.google/pubs/sundial-fault-tolerant-clock-synchronization-for-datacenters/)), and PTP with hardware timestamping is common ([[PTP in Practice]]). The variable part is the host: interrupts, scheduling and PCIe, which is why SSR keeps the host off the fast path.
- **Relation to clock-assisted consensus.** [[Clock-Assisted Consensus]] (Nezha, Tiga, Accord) uses clocks to *order* requests so a fast path succeeds, and its rule is to "depend on clock synchronization for performance but not for correctness." The timing-for-speed systems here adopt that same rule but use synchrony for the protocol's *rounds* rather than for request ordering. Watchmaker reports beating Nezha by about 3x on throughput and by orders of magnitude on tail latency, on its own dedicated hardware.
- **Not yet:** no Byzantine version (all five are crash-only), no independent benchmark across the five, and no production adoption. The production relatives remain leader-based offloads like Waverunner and RDMA consensus like Mu; see [[RDMA and Datacenter Transports]].

## ***Trade-offs & Open Problems***
---
*Lock-step rounds buy message efficiency and fast, deterministic failover, at the cost of sensitivity to jitter, scaling limits on round size, and either a safety bet on timing or a fallback path that must itself be correct.*

| Choice | You get | You pay |
|---|---|---|
| Leader-based, partially synchronous ([[Raft]], Multi-Paxos) | Safety never depends on timing; runs anywhere | Leader handles $O(N)$ messages per command; failover takes ms to s |
| Leader-based hardware offload (Waverunner, Mu) | Microsecond replication; simple hardware | Leader still the bottleneck; recovery in software |
| Rounds with fallback (Chora, scarHW, SSR) | $O(1)$ messages per replica per round; leaderless; safe | Rounds sized for the tail; jitter costs throughput; a second path to get right |
| Rounds that trust the bound (Watchmaker, Nano-consensus) | Fewer replicas; sub-ms or µs failover; simplest fast path | Correct only while the bound holds; needs dedicated hardware and network |
| [[Network-Ordered Replication\|Network ordering]] (NOPaxos) | Near-unreplicated speed | Needs switch control; Tofino discontinued |
| [[Clock-Assisted Consensus\|Clock deadlines]] (Nezha, Tiga) | Works for cloud tenants; clocks never affect safety | Every request waits for the slowest expected arrival |

Open problems worth tracking:
- **One slow replica.** In lock-step, a replica that is slow but alive either stretches every round or gets excluded. Chora skips its slots with NO-OPs, Watchmaker declares it dead after $k$ misses, SSR shrinks its sound set and halts. Each is a policy for [[Gray and Fail-Slow Failures]], and none has been tested against real fail-slow traces.
- **When to fall back and come back.** Chora v2 uses hysteresis between pulsing and responsive modes but publishes no thresholds; switching too eagerly loses the gain, too late stalls the log. This is the crash-fault cousin of [[Asynchronous Fallback Protocols]].
- **Scaling the round.** Each replica processes $N-1$ pulses per round, so even a decoupled round ($T \approx Nt$) grows linearly with $N$, and per-round state such as SSR's sound-set bitmaps grows too; scarHW computes a ceiling of about 140 nodes from the Ethernet MTU. Larger groups need hierarchy, sharding ([[Scaling Replicated State Machines]]) or batching.
- **Byzantine faults.** All five are crash-only. Synchronous BFT exists in theory (Sync HotStuff tolerates $f < N/2$), but the "single failed message can result in safety loss" problem is worse when an attacker can delay packets. See [[Byzantine Fault Tolerance]] and [[Byzantine Clock Synchronization]].
- **Verifying the hardware.** Chora has a protocol proof, scarHW a TLA+ model, SSR lemmas; none verifies the FPGA or host implementation. Bugs in fast-path optimizations are common elsewhere ([[Formal Methods in Practice]], [[Deterministic Simulation Testing]]).
- **Evaluation gaps.** SSR's numbers are simulated, Nano-consensus and Watchmaker ran on three nodes, and every comparison uses the authors' own reimplementations of baselines. An independent head-to-head, ideally with fault injection ([[Fault Injection and Chaos Engineering]]), does not exist yet.
- **Who owns the bound?** Timing-for-safety designs make the network and clock teams part of the correctness argument. A switch firmware change, a new tenant or a PTP grandmaster failover ([[Clock Synchronization]]) becomes a consensus risk, which is a strong reason most groups moved to fallback designs.

## ***Resources***
---
*The five 2025 to 2026 systems, the theory they rest on, and the hardware offload line they build on.*

**The systems**
- [Building State Machine Replication Using Practical Network Synchrony](https://arxiv.org/html/2507.12792v1): Yiliang Wan, Jialin Li and colleagues (NUS, A*STAR, ETH Zurich), arXiv v1, 18 July 2025 (Chora; pulsing and responsive modes, Table 1 throughput, proof).
- [Reducing Pipeline Bubbles in Message-Efficient State Machine Replication](https://arxiv.org/pdf/2507.12792): Wan, Choi, Shivaraman, Shenoi, Liu, Luo, Sun, Ruan, Li, arXiv v2, 25 November 2026 (Chora reframed; RDMA and AWS results; [abstract page](https://arxiv.org/abs/2507.12792)).
- [Running Distributed Systems like Clockwork](https://drops.dagstuhl.de/storage/01oasics/oasics-vol139-nines2026/OASIcs.NINeS.2026.26/OASIcs.NINeS.2026.26.pdf): Newatia, Gifford, Lu, Haeberlen, Phan, NINeS 2026, published 19 March 2026 (Watchmaker; [record](https://drops.dagstuhl.de/entities/document/10.4230/OASIcs.NINeS.2026.26)).
- [Nano-consensus: Ultra-fast, Quorum-less Coordination on the Wire](https://swystems.usi.ch/publication/rovelli-so-cc-2025/): Rovelli, Chuprikov, Berdesinski, Pahlevan, Jahnke, Eugster, SoCC 2025 ([preprint](https://daviderovell0.github.io/assets/pdf/nano-consensus-preprint.pdf)).
- [Scalable datacenter replication with mostly-synchronous consensus on hardware](https://arxiv.org/pdf/2608.24622): Rovelli, Berdesinski, Otoni, Eugster, arXiv, 25 August 2026 (scarHW and POPUC).
- [SSR: Synchronous State Machine Replication with a Timing-Aligned Split Architecture](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/09/ssr26ma.pdf): Ma, Costa, Xia, APSys 2026.
- [Digital Cluster Circuits for Reliable Datacenters](https://swystems.usi.ch/files/RovelliEugsterDCC.pdf): Rovelli and Eugster (the position paper behind Nano-consensus and scarHW).

**Theory and history**
- [Using Time Instead of Timeout for Fault-Tolerant Distributed Systems](https://lamport.azurewebsites.net/pubs/using-time.pdf): Lamport, TOPLAS, April 1984.
- [Consensus in the Presence of Partial Synchrony](https://groups.csail.mit.edu/tds/papers/Lynch/jacm88.pdf): Dwork, Lynch, Stockmeyer, JACM 1988.
- [The Time-Triggered Architecture](https://www.cse.chalmers.se/edu/year/2012/course/EDA122/course-material-2012/Time_triggered_architecture.pdf): Kopetz and Bauer, Proceedings of the IEEE, 2003.
- [Mencius: Building Efficient Replicated State Machines for WANs](https://www.usenix.org/legacy/events/osdi08/tech/full_papers/mao/mao_html/index.html): Mao, Junqueira, Marzullo, OSDI 2008.
- [Sync HotStuff](https://decentralizedthoughts.github.io/2019-11-12-Sync-HotStuff): Nayak and Ren, Decentralized Thoughts, November 2019.

**Hardware and datacenter precursors**
- [Designing Distributed Systems Using Approximate Synchrony in Data Center Networks](https://files.usenix.org/s3fs-public/cdn/nsdi15-paper-ports.pdf): Ports et al., NSDI 2015 (Speculative Paxos).
- [Consensus in a Box: Inexpensive Coordination in Hardware](https://usenix.org/node/194955): István, Sidler, Alonso, Vukolić, NSDI 2016.
- [Microsecond Consensus for Microsecond Applications](https://arxiv.org/pdf/2010.06288): Aguilera et al., OSDI 2020 (Mu).
- [Sundial: Fault-tolerant Clock Synchronization for Datacenters](https://research.google/pubs/sundial-fault-tolerant-clock-synchronization-for-datacenters/): Li et al., OSDI 2020.
- [Waverunner: An Elegant Approach to Hardware Acceleration of State Machine Replication](https://www.usenix.org/conference/nsdi23/presentation/alimadadi): Alimadadi et al., NSDI 2023.

## ***Related Notes***
---
*The timing models underneath, the protocols these systems replace or fall back to, and the hardware and clocks they depend on.*

- [[Failure Models]] — Asynchronous, partially synchronous and synchronous models and their fault bounds.
- [[Time and Clocks]] — Physical and logical time, and why bounds on clocks matter.
- [[Asynchronous Consensus]] — FLP, and what protocols do without any timing assumption.
- [[Hybrid Fault Models]] — Protocols that mix timing and fault assumptions.
- [[Paxos]] — Multi-Paxos, the single-leader baseline Chora beats.
- [[Raft]] — The leader-based protocol Waverunner offloads.
- [[Replication]] — Viewstamped Replication and primary-backup, the partially synchronous mainstream.
- [[Leaderless Consensus]] — EPaxos and Fast Paxos, leaderless by dependency tracking rather than rounds.
- [[Clock-Assisted Consensus]] — Clocks to order requests for a fast path, with clocks never affecting safety.
- [[Network-Ordered Replication]] — Ordering from switches: Speculative Paxos and NOPaxos.
- [[Scaling Replicated State Machines]] — Other ways to take load off the leader.
- [[Reconfiguration]] — How SSR's control plane and Chora's view change install a new membership.
- [[Byzantine Fault Tolerance]] — The fault model none of these systems handle yet.
- [[Clock Synchronization]] — PTP, Huygens, Sundial and cloud time services.
- [[PTP in Practice]] — Hardware timestamping and the precision these rounds rely on.
- [[RDMA and Datacenter Transports]] — Mu, FaRM and the transports Chora runs on.
- [[Kernel Bypass Networking]] — DPDK and why host software is the jitter source.
- [[In-Network Computing]] — Programmable switches and the end of Tofino.
- [[Gray and Fail-Slow Failures]] — The slow-but-alive replica that lock-step handles badly.
- [[Tail Latency and Hedging]] — Why tails, not means, size a round.
- [[Formal Methods in Practice]] — TLA+ and proofs, as used by scarHW and Chora.
- [[Fault Injection and Chaos Engineering]] — How the missing independent evaluation could be done.
- [[SmartNIC and DPU Offload]] — Planned: the NIC and DPU platforms these protocols run on.
- [[RDMA Consensus]] — Planned: DARE, APUS, Mu and Hermes, leader-based microsecond consensus.
- [[Asynchronous Fallback Protocols]] — Planned: fast path plus fallback, and when to switch.
- [[Byzantine Clock Synchronization]] — Planned: keeping clocks bounded when some are malicious.
