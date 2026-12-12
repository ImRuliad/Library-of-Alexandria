---
aliases:
  - NOPaxos
  - Speculative Paxos
  - Ordered Unreliable Multicast
  - Network Ordering
  - In-Network Sequencing
tags:
  - distributed-systems
  - consensus
  - replication
  - in-network-computing
  - datacenter
  - nopaxos
  - hydra
status: complete
sources:
  - https://www.usenix.org/conference/nsdi15/technical-sessions/presentation/ports
  - https://files.usenix.org/s3fs-public/cdn/nsdi15-paper-ports.pdf
  - https://www.drkp.net/papers/nopaxos-osdi16.pdf
  - https://usenix.org/conference/osdi16/technical-sessions/presentation/li
  - https://blog.acolyer.org/2016/12/08/just-say-no-to-paxos-overhead-replacing-consensus-with-network-ordering/
  - https://www.drkp.net/papers/eris-sosp17.pdf
  - https://www.drkp.net/papers/hydra-nsdi23.pdf
  - https://www.usenix.org/conference/nsdi23/presentation/choi
  - https://www.comp.nus.edu.sg/~lijl/papers/neobft-sigcomm23.pdf
  - https://conferences.sigcomm.org/sigcomm/2021/files/papers/3452296.3472909.pdf
  - https://www.vldb.org/pvldb/vol16/p629-geng.pdf
  - https://www.tomshardware.com/news/intel-sunsets-network-switch-biz-kills-risc-v-pathfinder-program
  - https://p4.org/?p=24298
  - https://journals-sol.sbc.org.br/index.php/jisa/article/view/7765
  - https://www.tu-ilmenau.de/fileadmin/Bereiche/IA/vsbs/Publikationen/2025/BKL_ICDCS_2025_P4mCast_Authors_Version.pdf
  - https://arxiv.org/html/2608.14601
  - https://homes.cs.washington.edu/~drkp/bibliography-flat.html
created: 2026-12-11
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Ordering Is the Expensive Half|Ordering Is the Expensive Half]]
    - [[#What the Network Can Promise|What the Network Can Promise]]
    - [[#Message Delays and Quorums|Message Delays and Quorums]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Speculative Paxos and Mostly-Ordered Multicast|Speculative Paxos and Mostly-Ordered Multicast]]
    - [[#NOPaxos and Ordered Unreliable Multicast|NOPaxos and Ordered Unreliable Multicast]]
    - [[#Worked Example, One Dropped Packet and Five Replicas|Worked Example, One Dropped Packet and Five Replicas]]
    - [[#Eris, One Sequencer for Many Shards|Eris, One Sequencer for Many Shards]]
    - [[#Hydra, Many Sequencers Ordered by Clock|Hydra, Many Sequencers Ordered by Clock]]
    - [[#NeoBFT, Ordering for Byzantine Replicas|NeoBFT, Ordering for Byzantine Replicas]]
    - [[#1Pipe, Barriers Instead of Sequencers|1Pipe, Barriers Instead of Sequencers]]
    - [[#The Systems Side by Side|The Systems Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Network-ordered replication lets the data center network put requests in order, so replicas only have to handle the rare dropped packet. In the common case a request commits in one round trip with no coordination between replicas, at close to the speed of an unreplicated server.*

- **The split:** consensus does two jobs, putting requests in one order and making sure every replica gets every request. Inside one data center the network can do the first job almost for free, so replicas only need to fix the second ([NOPaxos, OSDI 2016](https://www.drkp.net/papers/nopaxos-osdi16.pdf)).
- **The primitive:** **ordered unreliable multicast (OUM)**. A sequencer, ideally a programmable switch, stamps each message for a replica group with an increasing number. Every replica that gets two messages gets them in the same order, and a gap in the numbers tells a replica it missed one.
- **The family:** Speculative Paxos (NSDI 2015) bet on a network that is *mostly* ordered; NOPaxos (OSDI 2016) made the order guaranteed and dropped speculation; Eris (SOSP 2017) stretched one sequencer across shards for transactions; Hydra (NSDI 2023) replaced the single sequencer with many, ordered by loosely synchronized clocks; NeoBFT (SIGCOMM 2023) added authentication for Byzantine replicas.
- **The payoff:** NOPaxos ran within 2% of an unreplicated server's throughput and at 4.7x Paxos, with 111 µs latency against Paxos's 240 µs ([NOPaxos](https://www.drkp.net/papers/nopaxos-osdi16.pdf)).
- **The catch:** you must control the switches. Cloud tenants can't, which is why the same research line moved to synchronized clocks ([[Clock-Assisted Consensus]]).
- **Where it is now (Dec 2026):** a research result rather than a product. Intel stopped investing in Tofino in 2023, the design ideas live on in clock-ordered protocols, and 2025 to 2026 work extends the idea to Byzantine settings (NsoBFT) and transparent fault tolerance (OneBarrier).

## ***The Problem***
---
*Paxos and Raft assume a network that can lose, delay and reorder anything. A data center network is far better behaved than that, and the protocols pay for the worst case on every request.*

In [[Paxos|Multi-Paxos]] or [[Raft]], a client sends its request to a leader. The leader picks the request's position in the log, sends it to the followers, waits for a majority to accept it, and replies. That costs four message delays and makes the leader handle every message for every request, so the leader is usually the bottleneck (see [[Scaling Replicated State Machines]]). In the NOPaxos testbed, Paxos's throughput fell as replicas were added, because the leader's work grows with the group ([NOPaxos](https://www.drkp.net/papers/nopaxos-osdi16.pdf)).

[[Leaderless Consensus|Leaderless protocols]] such as Fast Paxos skip the leader, but they need a large quorum of replicas to see concurrent requests in the *same order*. Ordinary IP multicast does not deliver that: in the Speculative Paxos testbed of 12 switches, conventional multicast reordered as many as **25%** of packets ([Speculative Paxos](https://files.usenix.org/s3fs-public/cdn/nsdi15-paper-ports.pdf)). Each reordering sends the fast path into a slower recovery.

Ports and colleagues observed that data center networks are run by one operator, have known topologies and are "more reliable and predictable" than the asynchronous model assumes, and argued for designing the replication protocol and the network together ([NSDI 2015](https://www.usenix.org/conference/nsdi15/technical-sessions/presentation/ports)). The question this note follows is: how much of consensus can the network do, and what is left for the replicas?

## ***Foundations***
---
*Three ideas carry the note: ordering and reliable delivery are separable jobs, a network can promise different strengths of ordering, and the strength you get decides how many replies a client needs and how many message delays a request costs.*

### Ordering Is the Expensive Half

*Agreeing on a total order of messages is equivalent to consensus. Delivering messages reliably, with no order, is much cheaper. Network ordering hands the expensive half to hardware.*

A replicated state machine needs every replica to apply the same requests in the same order. That property is **atomic (total-order) broadcast**, which is equivalent to running consensus once per log slot ([[Asynchronous Consensus#Binary, Multi-Valued and Atomic Broadcast|Asynchronous Consensus]], [[Reliable Broadcast]]). It bundles two guarantees:

| Guarantee | Meaning | Who provides it in network-ordered replication |
|---|---|---|
| **Ordering** | Any two replicas that deliver messages A and B deliver them in the same order | The network: a sequencer stamps sequence numbers |
| **Reliable delivery** | Every replica eventually delivers every committed message | The replicas: a small protocol fills gaps and agrees on no-ops |

NOPaxos's authors frame their primitive exactly this way: the network gives order, the replicas give reliability, and because drops are rare in a data center, the reliability protocol almost never runs ([NOPaxos](https://www.drkp.net/papers/nopaxos-osdi16.pdf)).

### What the Network Can Promise

*Each system in this note asks the network for a slightly different guarantee. The weaker the promise, the more work and risk the replicas take on.*

| Network guarantee | System | What it promises | What it doesn't |
|---|---|---|---|
| None (asynchronous) | Paxos, Raft, VR | Nothing about order or timing | Everything is left to the protocol |
| **Mostly-Ordered Multicast (MOM)** | Speculative Paxos | Concurrent multicasts usually arrive in the same order, "greater than 99.9% probability" | Any hard guarantee; reordering is possible |
| **Ordered Unreliable Multicast (OUM)** | NOPaxos | Same relative order at every receiver, and a drop notification for every message missed, within a *session* | Delivery; messages may be lost |
| **Multi-sequenced groupcast** | Eris | A consistent order across *several* destination groups for one message | Delivery |
| **Partially ordered multi-sequencer groupcast** | Hydra | The OUM and Eris guarantees from many sequencers at once | Persistence of messages |
| **Authenticated Ordered Multicast (AOM)** | NeoBFT | Order plus a proof, checkable by other replicas, that the sequencer assigned it | Delivery; the network may be crash-faulty or Byzantine |
| **Total order with commit barrier** | 1Pipe | A single global order across all hosts, with a reliable variant | Freedom from synchronized host clocks |

Sources: [Speculative Paxos](https://files.usenix.org/s3fs-public/cdn/nsdi15-paper-ports.pdf), [NOPaxos](https://www.drkp.net/papers/nopaxos-osdi16.pdf), [Eris](https://www.drkp.net/papers/eris-sosp17.pdf), [Hydra](https://www.drkp.net/papers/hydra-nsdi23.pdf), [NeoBFT](https://www.comp.nus.edu.sg/~lijl/papers/neobft-sigcomm23.pdf), [1Pipe](https://conferences.sigcomm.org/sigcomm/2021/files/papers/3452296.3472909.pdf).

### Message Delays and Quorums

*Network ordering removes two message delays from every request and, once the order is guaranteed, lets the client settle for a plain majority.*

A **message delay** is one one-way network hop (see [[Leaderless Consensus#Message Delays and Round Trips|Leaderless Consensus]]). Leader-based Paxos needs four: client to leader, leader to followers, followers to leader, leader to client. Network-ordered protocols need two: client to all replicas through the sequencer, then replicas to client.

The number of matching replies a client must collect depends on how much the network guarantees. With $n = 2f + 1$ replicas:

$$
|Q_{\text{SpecPaxos}}| = f + \left\lceil f/2 \right\rceil + 1 \qquad\qquad |Q_{\text{NOPaxos}}| = f + 1 \ \text{(leader included)}
$$

*In words:* Speculative Paxos can't be sure the network ordered things correctly, so it needs a *superquorum*: enough matching replies that any later majority overlaps them in a majority of its own members and can tell what was committed. NOPaxos knows the order is the same everywhere, so a plain majority including the leader is enough. The NOPaxos paper puts it as Fast Paxos needing more than $2n/3$, Speculative Paxos more than $3n/4$, and NOPaxos a simple majority ([NOPaxos](https://www.drkp.net/papers/nopaxos-osdi16.pdf)).

*Example:* with 5 replicas ($f = 2$), a Speculative Paxos client needs 4 identical replies; a NOPaxos client needs 3, one of them from the leader. With 3 replicas ($f = 1$), Speculative Paxos needs all 3 and NOPaxos needs 2. One slow replica out of three stalls Speculative Paxos's fast path but not NOPaxos's.

## ***How We Got Here***
---
*The line runs from "the network is usually ordered" (2015) to "the network guarantees order" (2016), then outward to transactions, many sequencers and Byzantine faults, and finally to clocks when programmable switches stalled.*

```mermaid
timeline
    title Network-ordered replication
    2015 : Speculative Paxos bets on mostly-ordered multicast (NSDI best paper)
    2016 : NOPaxos, ordered unreliable multicast from a sequencer
    2017 : Eris, multi-sequenced groupcast for sharded transactions
    2021 : 1Pipe, total order from in-network barriers
    2023 : Hydra, many sequencers ordered by loose clocks
         : NeoBFT, authenticated ordering for BFT
         : Intel ends investment in Tofino switches
         : Nezha replaces the switch with synchronized clocks
    2025 : Tofino software stack open-sourced
         : P4mCast, atomic multicast in P4 switches
    2026 : NsoBFT, USIG-protected sequencer for BFT
         : OneBarrier, transparent fault tolerance over 1Pipe
```

**Mostly ordered (2015).** Speculative Paxos (Ports, Li, Liu, Sharma, Krishnamurthy at the University of Washington) built Mostly-Ordered Multicast from three network techniques and a replication protocol that executes speculatively and rolls back when the bet fails. It won the NSDI 2015 Best Paper award and reported 40% lower latency and 2.6x the throughput of Paxos ([NSDI 2015](https://www.usenix.org/conference/nsdi15/technical-sessions/presentation/ports)). Its weak point was sensitivity to reordering and drops.

**Guaranteed order (2016).** NOPaxos (Li, Michael, Sharma, Szekeres, Ports) moved the order into a single sequencer, so order became a guarantee and speculation was no longer needed. The title, "Just Say NO to Paxos Overhead", is the thesis: in the common case, no consensus round at all ([OSDI 2016](https://usenix.org/conference/osdi16/technical-sessions/presentation/li)). Adrian Colyer's summary called the idea "replacing consensus with network ordering" ([The Morning Paper](https://blog.acolyer.org/2016/12/08/just-say-no-to-paxos-overhead-replacing-consensus-with-network-ordering/)).

**Across shards (2017).** Eris (Li, Michael, Ports) let one sequencer stamp a message with a separate number for each shard it goes to, so multi-shard transactions get a consistent order with no cross-shard coordination ([SOSP 2017](https://www.drkp.net/papers/eris-sosp17.pdf)).

**Scaling the sequencer out (2021 to 2023).** A single sequencer is a bottleneck and a single point of failure. 1Pipe (Microsoft Research) dropped sequencers entirely and had switches propagate timestamp *barriers* ([SIGCOMM 2021](https://conferences.sigcomm.org/sigcomm/2021/files/papers/3452296.3472909.pdf)). Hydra (Choi, Michael, Li, Ports, Li) kept sequence numbers but used many sequencers whose streams are merged by loosely synchronized clocks ([NSDI 2023](https://www.drkp.net/papers/hydra-nsdi23.pdf)). NeoBFT (Jialin Li's group at NUS) brought the idea to Byzantine fault tolerance ([SIGCOMM 2023](https://www.comp.nus.edu.sg/~lijl/papers/neobft-sigcomm23.pdf)).

**The hardware stalls (2023).** In January 2023 Intel said it would "end future investments in our network switching product line", while still supporting existing customers ([Tom's Hardware](https://www.tomshardware.com/news/intel-sunsets-network-switch-biz-kills-risc-v-pathfinder-program)). The same year, Nezha showed that synchronized clocks could give replicas a common order with no switch support at all ([VLDB 2023](https://www.vldb.org/pvldb/vol16/p629-geng.pdf)). That successor line is [[Clock-Assisted Consensus]].

## ***How It Works***
---
*Each system answers the same two questions differently: who assigns the order, and what do replicas do when a message is missing.*

### Speculative Paxos and Mostly-Ordered Multicast

*Speculative Paxos asks the network to usually deliver multicasts in the same order, executes requests as if it always does, and repairs the log when it doesn't.*

**Building MOM.** Three network techniques, each stronger than the last ([Speculative Paxos](https://files.usenix.org/s3fs-public/cdn/nsdi15-paper-ports.pdf)):

| Technique | How | Effect measured |
|---|---|---|
| **Topology-aware multicast** | Route a group's multicasts through switches equidistant from all members (aggregation switches for a cluster, root switches for the whole data center), so every copy crosses the same number of links | Reordering cut by "2–3 orders of magnitude" on the testbed |
| **High-priority multicast** | Put MOM traffic in a strict-priority hardware queue, limiting queueing behind other traffic to about one packet's transmission time (about 2.4 µs core to top-of-rack) | Further reduced reordering from congestion in simulation |
| **In-network serialization** | Send all of a group's multicasts through one designated switch, which becomes the ordering point; an SDN controller spreads groups across switches and remaps on failure | Eliminated reordering on the testbed |

**The protocol.**
1. The client multicasts its request to all $2f + 1$ replicas.
2. Each replica gives it the next log position, **executes it speculatively**, and replies with the result, the position and a running hash of its log, $h_n = H(h_{n-1} \,\|\, \text{op}_n)$.
3. The client accepts the result once $f + \lceil f/2 \rceil + 1$ replies match on position and hash.
4. Periodically the leader sends a SYNC; once a superquorum of hashes match, those entries become committed and can no longer roll back.
5. If a client times out or sees mismatched hashes, the replicas run **reconciliation**: a view change in which the new leader merges logs, and replicas roll back speculative operations that didn't survive.

**Numbers.** With 3 replicas: 135 µs latency against 171 µs for Fast Paxos and 220 µs for Paxos, and about 100,000 requests per second against about 38,000 for Paxos and Fast Paxos. Batched Paxos matched the throughput, but at 3.5x the latency. The bet has a limit: Speculative Paxos "continues to outperform Paxos until the reordering rate exceeds 0.1%" ([Speculative Paxos](https://files.usenix.org/s3fs-public/cdn/nsdi15-paper-ports.pdf)). Applications also have to be able to roll back speculative operations.

### NOPaxos and Ordered Unreliable Multicast

*NOPaxos makes order a guarantee by putting a counter in the network. Replicas then just log requests in sequence order, and the only protocol work left is deciding what to do about a missing sequence number.*

**OUM.** A sequencer keeps one counter per replica group, increments it for every packet addressed to the group and writes the value into the packet. Within a **session** (the lifetime of one sequencer), the receiver library `libOUM` hands the replica, for each position, either the message, a `DROP-NOTIFICATION`, or `SESSION-TERMINATED` once a new sequencer takes over. Order across sessions is the pair (session number, sequence number) compared lexicographically ([NOPaxos](https://www.drkp.net/papers/nopaxos-osdi16.pdf)).

| Sequencer | Added latency (paper) |
|---|---|
| P4 switch | Expected to be zero, but untested: programmable switches weren't yet available to the authors |
| Middlebox (Cavium Octeon II network processor), used in the evaluation | 8 µs median, 16 µs 99th percentile |
| End host (Linux raw sockets) | Higher; 36% more end-to-end latency than with the middlebox |

**Normal operation.**

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Sequencer (switch)
    participant L as Leader R1
    participant R2 as R2
    participant R3 as R3
    C->>S: request (group G)
    S->>L: request, seq 42
    S->>R2: request, seq 42
    S->>R3: request, seq 42
    Note over L: append to log, execute
    Note over R2,R3: append to log, no execution
    L-->>C: reply with result
    R2-->>C: reply (no result)
    Note over C: f+1 = 2 matching replies including the leader, so done
```

- Every replica appends the request at its sequence number; only the leader executes it and returns a result.
- The client needs matching replies from $f + 1$ replicas **including the leader**. That is one round trip.
- Each replica handles a constant number of messages per request regardless of group size, so throughput did not drop as the group grew from 3 to 9 replicas ([NOPaxos](https://www.drkp.net/papers/nopaxos-osdi16.pdf)).

**Gap agreement (a drop).** A follower that gets a drop notification asks the leader for the missing request. If the *leader* missed it, the leader puts a **NO-OP** in that slot and sends `GAP-COMMIT`; replicas fill the slot with the no-op (even if they had the request) and acknowledge; the leader waits for $f$ acknowledgements. The request's client didn't get a valid quorum and retries.

**View change (sequencer or leader failure).** Views are numbered (leader-num, session-num), with the leader chosen as leader-num mod $n$. A suspected leader, a `SESSION-TERMINATED` or a message from a higher view triggers a [[Replication|Viewstamped Replication]]-style view change: the new leader merges logs from $f + 1$ replicas and broadcasts `START-VIEW`. The controller that installs a new sequencer is itself Paxos-replicated, so session numbers only go up. Measured failover: throughput hit zero, recovered in about 110 ms and reached peak in about 270 ms, mostly waiting for routes to update ([NOPaxos](https://www.drkp.net/papers/nopaxos-osdi16.pdf)).

**Synchronization.** In the background the leader periodically brings replicas' logs into agreement so followers can execute stable operations and catch up.

**Safety does not depend on the network.** NOPaxos tolerates $f$ crashed replicas, and "in the presence of more than f failures, the system still guarantees safety"; dropped, delayed or reordered packets "do not affect NOPaxos's safety guarantees" ([NOPaxos](https://www.drkp.net/papers/nopaxos-osdi16.pdf)). Network trouble costs gap agreements and view changes, not correctness.

**Numbers (5 replicas).** 4.7x the throughput of Paxos and Fast Paxos, 24% more than Speculative Paxos, within 2% of unreplicated throughput and 16 µs of unreplicated latency. At a 1% packet drop rate NOPaxos throughput stayed roughly level with unreplicated, while Speculative Paxos fell to Paxos's level. A transactional key-value store on NOPaxos reached more than 4x Paxos's throughput and came within 4% of unreplicated ([NOPaxos](https://www.drkp.net/papers/nopaxos-osdi16.pdf)).

### Worked Example, One Dropped Packet and Five Replicas

*Walking one drop through both repair paths shows why drops cost little: only the slot that was lost needs agreement, and every other request keeps flowing.*

Five replicas R1 to R5 ($f = 2$), R1 is leader, so a client needs 3 matching replies including R1. The sequencer stamps three requests: A = 41, B = 42, C = 43.

**Case 1: a follower misses B.**

| Step | What happens |
|---|---|
| 1 | R1, R2, R4, R5 receive 41, 42, 43. R3 receives 41 and 43; `libOUM` gives it a drop notification for 42. |
| 2 | B's client already has replies from R1, R2 and R4: 3 matching including the leader, so B committed in one round trip. |
| 3 | R3 asks R1 for request 42, receives it, and fills its log. |

The client never noticed. Cost: one extra request and response to the leader, off the critical path.

**Case 2: the leader misses B.**

| Step | What happens |
|---|---|
| 1 | R2 to R5 receive 42; R1 gets a drop notification. |
| 2 | B's client gets replies from R2 to R5, but none from the leader, so no valid quorum. |
| 3 | R1 writes NO-OP into slot 42 and sends `GAP-COMMIT(42)`. |
| 4 | R2 to R5 replace B with NO-OP in slot 42 and reply; after 2 replies ($f = 2$) the leader treats slot 42 as decided. |
| 5 | B's client times out and resends B; the sequencer stamps it 47, and it commits normally. |

Request C (43) is not blocked by either case; the leader executes it as soon as slot 42 is settled.

### Eris, One Sequencer for Many Shards

*Eris stamps a message going to several shards with one number per shard, all taken atomically from the same sequencer, so independent transactions commit in one round trip with no coordination between shards.*

**Multi-sequenced groupcast.** The sequencer keeps a counter per shard. A message to several shards gets a **multi-stamp**: one ⟨shard, sequence number⟩ pair per destination, all incremented atomically, plus a global **epoch** number that changes when a new sequencer is installed ([Eris](https://www.drkp.net/papers/eris-sosp17.pdf)).

*Example:* counters start at A = 6, B = 2.

| Transaction | Shards | Multi-stamp |
|---|---|---|
| T1 | A, B | {A: 7, B: 3} |
| T2 | B | {B: 4} |
| T3 | A, B | {A: 8, B: 5} |

Shard A executes T1, T3; shard B executes T1, T2, T3. Because both stamps for T1 were taken before both stamps for T3, **every shard that sees both sees T1 first**. That is a single global order without the shards ever talking to each other.

**Two kinds of transaction.**
- **Independent transactions** are one-shot stored procedures where each shard reaches the same commit or abort decision on its own data. Eris commits them "using only a single round trip from the client to all replicas." This is the same restriction [[Deterministic Transactions|deterministic databases]] such as Calvin and Granola use.
- **General (interactive) transactions** are built from independent ones with strict two-phase locking: a preliminary transaction acquires locks and reads, a conclusory one commits or aborts.

**Inside a shard.** One **Designated Learner** replica executes transactions synchronously and replies; the rest just log. A replicated **Failure Coordinator**, off the normal path, handles drops that a whole shard missed and sequencer failover (epoch changes).

**Numbers (15 shards, 3 replicas each).** 1.26 million transactions per second on a single-shard workload, 2.5x Granola, 4.5x Lock-Store and 2.9x TAPIR, at 99 µs latency; on TPC-C, 221,000 new-order transactions per second, within 3% of a non-transactional, unreplicated system. Failover took 130 ms to resume and 300 ms to reach peak throughput ([Eris](https://www.drkp.net/papers/eris-sosp17.pdf)).

### Hydra, Many Sequencers Ordered by Clock

*Hydra keeps the NOPaxos and Eris guarantees but lets many sequencers stamp messages at once. Receivers merge the streams by sequencer clock and wait until every sequencer has moved past a message before delivering it.*

**Why.** A single sequencer means all of a deployment's traffic funnels through one device: a throughput limit, a single point of failure whose recovery depends on rerouting (over 200 ms in prior studies), and a conflict with ECMP load balancing across paths ([Hydra](https://www.drkp.net/papers/hydra-nsdi23.pdf)).

**Stamping.** Each sequencer has a strictly increasing local clock and a per-group sequence counter. It reads the clock, increments the counters and writes both into the packet, atomically. Messages are ordered by clock value, ties broken by sequencer ID. Clocks only need to be **loosely** synchronized: skew slows delivery but can't break safety.

**Delivery rule.** A receiver tracks, for each sequencer $k$, the latest clock value $c_k$ it has seen from it, and delivers message $m$ with clock $c_m$ only when

$$
c_m \le c_{\min} = \min_{k \in \text{sequencers}} c_k
$$

*In words:* deliver a message only once every sequencer has been heard from at or after that time, because only then can no earlier message still be on its way.

*Example:* two sequencers. A receiver has seen S1's messages stamped 100 and 104 and S2's stamped 102. Then $c_{\min} = \min(104, 102) = 102$, so it delivers 100 (S1) and 102 (S2) and holds 104. S2 is idle, so it sends a **flush** carrying its clock, 110. Now $c_{\min} = 104$, and 104 is delivered. Every receiver reaches the order 100, 102, 104, whatever the arrival order.

**Drops and failures.** Gaps in a sequencer's per-group counter reveal drops, which feed the same NOPaxos- or Eris-style repair. Flushes can be periodic, solicited by receivers, adaptive, or aggregated by top-of-rack switches. A sequencer silent for 20 ms (the evaluation's timeout) is removed by a configuration service; replicas agree on the last sequence number to accept from it, and that removal acts as its final flush.

**Built on it.** HydraPaxos (state machine replication from NOPaxos) and HydraTxn (strictly serializable sharded transactions from Eris). The switch sequencer is about 1,040 lines of P4 on an Intel Tofino.

**Numbers.** Throughput grows linearly with switch sequencers, past 250 million groupcasts per second with eight. Failover takes a few hundred microseconds after detection, against Eris staying unavailable during a 100 ms reroute. HydraPaxos came within 5 µs latency and 17% throughput of NOPaxos; HydraTxn delivered 47% more throughput than Eris; a 200 µs clock skew added under 100 µs of latency ([Hydra](https://www.drkp.net/papers/hydra-nsdi23.pdf)). The move from a counter to a clock is the bridge to [[Clock-Assisted Consensus]].

### NeoBFT, Ordering for Byzantine Replicas

*Byzantine replicas could lie about the order they received. NeoBFT has the sequencer attach a proof of the order, so replicas can show each other what the network said.*

**AOM.** Authenticated Ordered Multicast adds an authenticator to each message's (group, sequence, epoch, digest) header, with *transferable* authentication: a replica can prove to others that the sequencer really assigned a number ([NeoBFT](https://www.comp.nus.edu.sg/~lijl/papers/neobft-sigcomm23.pdf)). Two variants:

| Variant | Where | Cost |
|---|---|---|
| HMAC vector | Tofino switch, HalfSipHash, one MAC per receiver | About 9 µs median switch latency; 77 million packets/s with 4 receivers, 5.7 million with 64 |
| Public-key signature | FPGA coprocessor, secp256k1 | About 3 µs median switch latency; 1.1 million packets/s regardless of group size; adds 55 µs to NeoBFT's end-to-end latency |

**Protocol.** $3f + 1$ replicas execute speculatively after one AOM delivery; clients wait for $2f + 1$ matching signed replies. The paper uses a mixed fault model: hosts are Byzantine, and the network is either crash-faulty or Byzantine. A Byzantine sequencer that equivocates (gives different numbers to different replicas) is caught by an extra confirm round among replicas. Drops the leader also saw go to a Byzantine agreement on "message or no-op", backed by drop certificates.

**Numbers (4 replicas).** HMAC NeoBFT reached 2.5x PBFT's throughput, 3.4x HotStuff's and 1.8x Zyzzyva's, with 14.68x lower latency than PBFT; sequencer failover took under 100 ms ([NeoBFT](https://www.comp.nus.edu.sg/~lijl/papers/neobft-sigcomm23.pdf)). The general BFT background is in [[Byzantine Fault Tolerance]].

### 1Pipe, Barriers Instead of Sequencers

*1Pipe gives the whole data center one total order without a sequencer: hosts timestamp messages, switches pass along the minimum timestamp they have seen, and receivers deliver everything below that barrier.*

Senders stamp packets with synchronized host clocks. Each switch tracks a **barrier** per input link and stamps outgoing packets with the minimum barrier across its inputs, so barriers flow through the network with the traffic; receivers deliver messages whose timestamps are below the barrier, and idle links send beacons. A **scattering** groups messages with different contents to different receivers under one timestamp, so they land at the same point in the global order ([1Pipe](https://conferences.sigcomm.org/sigcomm/2021/files/papers/3452296.3472909.pdf)).

- **Best effort** reports losses through a send-failure callback; **reliable** adds a two-phase commit and one extra round trip.
- Best effort added up to 10 µs of latency, reliable up to 21 µs; beacons cost about 0.3% of bandwidth.
- Replication with one scattering to all replicas cut Ceph's 4 KB write latency from 160 µs to 58 µs.

1Pipe is Hydra's delivery rule applied at every switch instead of at the receiver. The difference from NOPaxos: no group membership and no single ordering point, but every switch on the path has to take part.

### The Systems Side by Side

*One table to compare who orders, who repairs, and what each system needs from the network.*

| System | Year | Order comes from | Replicas | Commit path | Drop repair | Needs |
|---|---|---|---|---|---|---|
| Speculative Paxos | 2015 | Topology, priority queues, one serializing switch | $2f+1$ | 1 RTT, superquorum $f + \lceil f/2 \rceil + 1$ | Reconciliation with rollback | SDN control; app rollback |
| NOPaxos | 2016 | One sequencer per group | $2f+1$ | 1 RTT, $f+1$ incl. leader | Gap agreement, no-op | Sequencer on path |
| Eris | 2017 | One sequencer, multi-stamps | $2f+1$ per shard | 1 RTT for independent txns | Failure coordinator | Sequencer for all shards |
| 1Pipe | 2021 | Host clocks + switch barriers | Any | 1 RTT best effort, +1 RTT reliable | 2PC (reliable mode) | Every switch participates |
| Hydra | 2023 | Many sequencers, merged by clock | $2f+1$ | 1 RTT | As NOPaxos/Eris | Loose clock sync among sequencers |
| NeoBFT | 2023 | Authenticating sequencer | $3f+1$ | 1 RTT, $2f+1$ matching | BFT agreement on no-op | HMAC or signature hardware |

## ***Where It Is Now***
---
*As of December 2026, network-ordered replication is a well-studied research line with no public production deployment in the sources read. The hardware it relied on stopped advancing in 2023, and the ideas now mostly live on in clock-ordered protocols and in BFT research.*

**Hardware.** Intel ended future investment in its Tofino switch line in January 2023 while supporting existing products ([Tom's Hardware](https://www.tomshardware.com/news/intel-sunsets-network-switch-biz-kills-risc-v-pathfinder-program)), and published the Tofino P4 software as open source on 15 January 2025 ([P4.org](https://p4.org/?p=24298)). Tofino 2 remains the research platform, but programmable-device work has shifted toward DPUs and SmartNICs (see [[In-Network Computing#Where It Is Now|In-Network Computing]] and the planned [[SmartNIC and DPU Offload]]).

**Clocks took over the cloud case.** Nezha (VLDB 2023) gets a common order from synchronized clocks that cloud tenants can deploy without provider help. It did not beat everything: in one open-loop test it "sacrifices 33% of latency" against the authors' optimized NOPaxos, which still needs a network sequencer ([Nezha](https://www.vldb.org/pvldb/vol16/p629-geng.pdf)). Hydra already used clocks to merge sequencers; Nezha and its successors drop the sequencer altogether. That line, and the Chora and SSR work using datacenter synchrony for the rounds themselves, is in [[Clock-Assisted Consensus]] and the planned [[Synchronous Datacenter Replication]].

**The originating group moved on.** Dan Ports's publication list for 2022 to 2026 has Hydra (NSDI 2023) as its last network-ordering paper; later work there covers switch shared state, partial snapshots and load balancing ([Ports's publications](https://homes.cs.washington.edu/~drkp/bibliography-flat.html)).

**BFT is where new protocols appear (2025 to 2026).** NsoBFT (Journal of Internet Services and Applications, August 2026) protects a network-layer sequencer, run as a virtual network function, with a USIG (a trusted unique sequential identifier generator) (the trusted-counter idea from MinBFT, see the planned [[Trusted-Component BFT]]) so replicas can skip the extra confirmation round NeoBFT needs against a Byzantine network; the authors report lower latency and higher throughput than NeoBFT ([JISA 2026](https://journals-sol.sbc.org.br/index.php/jisa/article/view/7765)). The abstract page gives no figures, so the size of the gain is unconfirmed.

**Atomic multicast in switches (2025).** P4mCast (ICDCS 2025) runs Skeen-style atomic multicast for multiple replica groups across Tofino switches, reporting about 2.7 µs end to end; the authors call the evaluation preliminary, with no comparison against prior systems and switch-crash recovery left as future work ([P4mCast](https://www.tu-ilmenau.de/fileadmin/Bereiche/IA/vsbs/Publikationen/2025/BKL_ICDCS_2025_P4mCast_Authors_Version.pdf)).

**Transparent fault tolerance (2026).** OneBarrier (arXiv, July 2026, by 1Pipe's first author) argues that if the network provides order, a commit barrier and durability, unmodified servers can survive crashes almost for free. It criticizes NOPaxos and Eris for exposing an "explicitly *unreliable*" primitive that applications must be written against. Fifteen unmodified applications, including Redis and PostgreSQL, recovered byte-identically, but the microsecond figures for the network come from a calibrated model, not a switch testbed ([OneBarrier](https://arxiv.org/html/2608.14601)).

My reading: the lasting contribution is the decomposition, ordering in one place and reliability in another, which shows up again in clock-ordered protocols and in [[Shared Logs]] that separate sequencing from storage. The specific dependence on programmable switches is what kept it out of production.

## ***Trade-offs & Open Problems***
---
*The protocols trade a control requirement on the network for near-unreplicated speed. The open questions are about deployability, failover time and what happens when the network itself misbehaves.*

| Choice | Gains | Costs |
|---|---|---|
| Mostly-ordered network (Speculative Paxos) | No special hardware beyond SDN and QoS | Falls behind Paxos above about 0.1% reordering; applications must support rollback |
| Single sequencer (NOPaxos, Eris) | Guaranteed order; simple majority quorums; 1 RTT | Throughput ceiling and single point of failure; failover of 110 to 300 ms waits on route updates |
| Many sequencers (Hydra) | Linear scaling; sub-millisecond failover; works with ECMP | Needs loosely synced sequencer clocks and flush traffic; delivery waits for the slowest sequencer |
| Barriers in every switch (1Pipe) | Data-center-wide order, no groups | Every switch must participate; depends on host clock sync |
| Authenticated ordering (NeoBFT) | BFT in one round trip | HMAC vectors shrink throughput as groups grow; signatures add about 55 µs |
| Clocks instead (Nezha and successors, see [[Clock-Assisted Consensus]]) | Deployable by cloud tenants | Slower than a network sequencer where one exists |

**Open problems.**
- **Deployability.** Every system here needs either control of switch forwarding or a programmable switch on the path. Cloud tenants have neither, and the INC note found no switch-resident coordination in production ([[In-Network Computing]]).
- **The leader still executes.** NOPaxos removes the leader from ordering but not from execution: only the leader returns results, so execution-heavy workloads keep a bottleneck (see [[Parallel State Machine Replication]]).
- **One data center only.** The guarantees rely on a single operator's network. Across regions, [[Wide-Area Consensus]] and clock-based ordering are the alternatives.
- **Multi-tenancy.** A switch's counters and memory are shared. Hydra and Eris give each group its own counter, but the sources read don't show how many groups a production switch could carry alongside other programs.
- **A Byzantine network.** NeoBFT pays an extra round when the sequencer might equivocate; NsoBFT relies on trusted hardware to avoid it. Whether the network should be trusted at all is a design choice, not a solved question.
- **Fairness.** A sequencer decides who goes first, which matters for exchanges and blockchains; that question is covered in [[Fair Ordering]].

## ***Resources***
---
*Primary papers first, then summaries and the 2025 to 2026 follow-ups.*

**Papers**
- [Designing Distributed Systems Using Approximate Synchrony in Data Center Networks](https://files.usenix.org/s3fs-public/cdn/nsdi15-paper-ports.pdf): Ports, Li, Liu, Sharma, Krishnamurthy, NSDI 2015, Best Paper (Speculative Paxos; [USENIX page](https://www.usenix.org/conference/nsdi15/technical-sessions/presentation/ports)).
- [Just Say NO to Paxos Overhead: Replacing Consensus with Network Ordering](https://www.drkp.net/papers/nopaxos-osdi16.pdf): Li, Michael, Sharma, Szekeres, Ports, OSDI 2016 (NOPaxos; [USENIX page](https://usenix.org/conference/osdi16/technical-sessions/presentation/li)).
- [Eris: Coordination-Free Consistent Transactions Using In-Network Concurrency Control](https://www.drkp.net/papers/eris-sosp17.pdf): Li, Michael, Ports, SOSP 2017.
- [1Pipe: Scalable Total Order Communication in Data Center Networks](https://conferences.sigcomm.org/sigcomm/2021/files/papers/3452296.3472909.pdf): Li, Zuo, Bai, Zhang, SIGCOMM 2021.
- [Hydra: Serialization-Free Network Ordering for Strongly Consistent Distributed Applications](https://www.drkp.net/papers/hydra-nsdi23.pdf): Choi, Michael, Li, Ports, Li, NSDI 2023 ([USENIX page](https://www.usenix.org/conference/nsdi23/presentation/choi)).
- [NeoBFT: Accelerating Byzantine Fault Tolerance Using Authenticated In-Network Ordering](https://www.comp.nus.edu.sg/~lijl/papers/neobft-sigcomm23.pdf): Sun, Jiang, Khooi, Li, Li, SIGCOMM 2023.
- [Nezha: Deployable and High-Performance Consensus Using Synchronized Clocks](https://www.vldb.org/pvldb/vol16/p629-geng.pdf): Geng et al., VLDB 2023 (the clock-based successor and its NOPaxos comparison).

**Follow-ups (2025 to 2026)**
- [Reducing Replica Coordination in BFT Consensus through Dependable and Secure In-Network Message Ordering](https://journals-sol.sbc.org.br/index.php/jisa/article/view/7765): da Rocha et al., JISA, August 2026 (NsoBFT).
- [P4mCast: Accelerating and Scaling Fault-Tolerant Atomic Multicast in Multi-Cloud Environment](https://www.tu-ilmenau.de/fileadmin/Bereiche/IA/vsbs/Publikationen/2025/BKL_ICDCS_2025_P4mCast_Authors_Version.pdf): Boughzala, Koldehofe, Lazovik, ICDCS 2025.
- [OneBarrier: What a Network Must Provide for Transparent Fault Tolerance to Be Free](https://arxiv.org/html/2608.14601): Bojie Li, arXiv, July 2026.

**Summaries and context**
- [Just Say NO to Paxos Overhead](https://blog.acolyer.org/2016/12/08/just-say-no-to-paxos-overhead-replacing-consensus-with-network-ordering/): Adrian Colyer, The Morning Paper, December 2016.
- [Intel Sunsets Network Switch Biz](https://www.tomshardware.com/news/intel-sunsets-network-switch-biz-kills-risc-v-pathfinder-program): Tom's Hardware, January 2023.
- [Tofino P4 software open-sourced](https://p4.org/?p=24298): P4.org, 15 January 2025.
- [Dan Ports's publications](https://homes.cs.washington.edu/~drkp/bibliography-flat.html): the originating group's full list.

## ***Related Notes***
---
*The consensus protocols network ordering replaces, the hardware it runs on, and the clock-based line that succeeded it.*

- [[Paxos]] — The consensus round NOPaxos skips in the common case.
- [[Raft]] — The leader-based baseline with four message delays per request.
- [[Replication]] — Viewstamped Replication, whose view change NOPaxos borrows.
- [[Leaderless Consensus]] — Fast Paxos and EPaxos, whose fast paths fail under the reordering MOM removes.
- [[Clock-Assisted Consensus]] — The successor: order from synchronized clocks instead of switches.
- [[In-Network Computing]] — The programmable-switch toolkit, from NetCache to NetChain, and its hardware outlook.
- [[Scaling Replicated State Machines]] — Other ways to take load off the leader.
- [[Parallel State Machine Replication]] — Scaling execution, the part network ordering leaves on the leader.
- [[Deterministic Transactions]] — Calvin-style one-shot transactions, the model Eris's independent transactions follow.
- [[Distributed Transactions]] — Two-phase locking and commit, which Eris's general transactions use.
- [[Byzantine Fault Tolerance]] — PBFT, HotStuff and Zyzzyva, the baselines NeoBFT beats.
- [[Trusted-Component BFT]] — Planned: USIG-style trusted counters, as in NsoBFT.
- [[Asynchronous Consensus]] — Why total-order broadcast is as hard as consensus.
- [[Reliable Broadcast]] — The delivery guarantee replicas still have to provide.
- [[Clock Synchronization]] — The loose sync Hydra and 1Pipe depend on.
- [[Shared Logs]] — Another design that separates sequencing from storage.
- [[Wide-Area Consensus]] — Where network ordering doesn't reach.
- [[Synchronous Datacenter Replication]] — Chora, Watchmaker and SSR: lock-step rounds inside a data center instead of an ordering switch.
- [[Fair Ordering]] — Who goes first when a sequencer or clock decides: Aequitas, Themis, Pompē, cloud exchanges and Tommy.
- [[SmartNIC and DPU Offload]] — Planned: where programmable networking hardware went after Tofino.
- [[RDMA and Datacenter Transports]] — The other way to cut microseconds from replication.
- [[Kernel Bypass Networking]] — Taking the kernel off the request path; Hydra's prototype runs on a DPDK I/O stack.
