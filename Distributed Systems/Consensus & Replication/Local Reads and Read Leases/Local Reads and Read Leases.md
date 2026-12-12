---
aliases:
  - Read Leases
  - Local Linearizable Reads
  - Linearizable Reads
  - Quorum Leases
  - Roster Leases
tags:
  - distributed-systems
  - consensus
  - replication
  - leases
  - linearizability
  - geo-distribution
status: complete
sources:
  - https://www.cs.bu.edu/~jappavoo/jappavoo.github.com/451/papers/raft-extended.pdf
  - https://aphyr.com/posts/316-jepsen-etcd-and-consul
  - https://css.csail.mit.edu/6.824/2014/papers/megastore.pdf
  - https://www.pdl.cmu.edu/ftp/associated/moraru-socc14.pdf
  - https://emptysqua.re/blog/review-paxos-quorum-leases/
  - https://files.usenix.org/s3fs-public/cdn/hotstorage19-paper-charapko.pdf
  - https://arxiv.org/pdf/2001.09804
  - https://arxiv.org/html/2404.05470v1
  - https://arxiv.org/pdf/2610.00702
  - https://www.usenix.org/conference/osdi26/presentation/hu-guanzhou
  - https://www.usenix.org/system/files/osdi26-hu-guanzhou.pdf
  - https://arxiv.org/abs/2509.07158
  - https://arxiv.org/html/2512.15659v2
  - https://tikv.org/blog/lease-read/
  - https://pkg.go.dev/go.etcd.io/raft/v3
  - https://www.mongodb.com/docs/manual/reference/read-concern-linearizable/
  - https://docs.cloud.google.com/spanner/docs/whitepapers/life-of-reads-and-writes
  - https://docs.cockroachlabs.com/docs/stable/follower-reads.md
  - https://cockroachlabs.com/blog/distributed-database-leader-leases
  - https://cockroachlabs.com/blog/cockroachdbs-resilience-25-2
  - https://arxiv.org/pdf/2610.30114
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Makes a Read Linearizable|What Makes a Read Linearizable]]
    - [[#Read Quorums Must Meet Write Quorums|Read Quorums Must Meet Write Quorums]]
    - [[#Communication or Time|Communication or Time]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Leader Reads|Leader Reads]]
    - [[#Quorum Reads Without the Leader|Quorum Reads Without the Leader]]
    - [[#Local Reads Under Leases|Local Reads Under Leases]]
    - [[#Worked Example, a Quorum Lease in a 5-Node Group|Worked Example, a Quorum Lease in a 5-Node Group]]
    - [[#Bodega, Roster Leases|Bodega, Roster Leases]]
    - [[#Ditto, Switching Read Schemes at Run Time|Ditto, Switching Read Schemes at Run Time]]
    - [[#Timestamped and Bounded-Staleness Reads|Timestamped and Bounded-Staleness Reads]]
    - [[#The Read Paths Side by Side|The Read Paths Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Consensus makes writes correct by construction, but a read answered from one replica's memory can be stale. Every read path either pays communication on each read (ask the leader, ask a quorum) or pays it in advance with a lease, which makes writes wait for the lease holders and makes safety depend on clocks running at about the same rate.*

- **The danger:** a leader that has been replaced without knowing it keeps answering from old state. Jepsen showed exactly this in etcd and Consul in 2014 ([Kingsbury](https://aphyr.com/posts/316-jepsen-etcd-and-consul)).
- **The rule behind every scheme:** a read must contact at least one node that saw every completed write, so every read quorum must intersect every write quorum ([Thiessen et al.](https://arxiv.org/html/2404.05470v1)). A *local* read has a read quorum of one node, so every write must reach that node.
- **The menu:** reads through the leader (log, ReadIndex, leader lease), quorum reads that skip the leader ([PQR](https://files.usenix.org/s3fs-public/cdn/hotstorage19-paper-charapko.pdf)), local reads under leases at chosen replicas ([Megastore](https://css.csail.mit.edu/6.824/2014/papers/megastore.pdf), [Paxos Quorum Leases](https://www.pdl.cmu.edu/ftp/associated/moraru-socc14.pdf), [Bodega](https://www.usenix.org/conference/osdi26/presentation/hu-guanzhou)), and reads at a past timestamp that any replica can serve ([CockroachDB follower reads](https://docs.cockroachlabs.com/docs/stable/follower-reads.md)).
- **As of December 2026:** Bodega (OSDI 2026) lets any chosen replica serve linearizable reads locally and reports 5.6× to 13.1× faster average reads on WAN clusters; Ditto (2026) treats the whole menu as one family and switches between schemes at run time; [[Leases and Fencing|LeaseGuard and CockroachDB leader leases]] fold the leader's read lease into the log itself.

## ***The Problem***

---

*Most replicated workloads read far more than they write, and in a wide-area deployment the leader is usually far from most readers. Making reads both fast and current is the central performance problem of strongly consistent replication.*

Reads dominate. The Toronto group behind Ditto cites Google's ads workload, where reads outnumber writes by three orders of magnitude ([Thiessen et al., 2024](https://arxiv.org/html/2404.05470v1)). If every read has to go to the leader, then:

- **Latency:** a reader in another region pays a wide-area round trip for every read, even though a replica sits in its own datacenter ([[Wide-Area Consensus]]).
- **Throughput:** the leader serves every read, so it is a bottleneck no matter how many replicas you add ([[Scaling Replicated State Machines]]).

The obvious fix, answering from the nearest replica's memory, is wrong. That replica may not have applied the latest write yet, and even the leader may have been deposed. Raft's authors put it plainly: "a leader must check whether it has been deposed before processing a read-only request (its information may be stale if a more recent leader has been elected)" ([Raft paper §8](https://www.cs.bu.edu/~jappavoo/jappavoo.github.com/451/papers/raft-extended.pdf)).

The cost of skipping that check is not theoretical. In 2014 Jepsen found that etcd's "consistent" reads did not go through the log; they "simply return the local state if the current node considers itself a leader." Consul had the same bug, and its stopgap of cutting the leader lease from 1 s to 300 ms did not make it correct, because garbage-collection pauses and VM migrations can exceed any such window ([Kingsbury](https://aphyr.com/posts/316-jepsen-etcd-and-consul)). The question this note answers: what is the cheapest read that is still [[Consistency Models|linearizable]], and what does each answer cost writes, failover and clock assumptions?

## ***Foundations***

---

*A linearizable read needs two things: a position in the log at least as new as every write that finished before the read began, and a replica that has applied the log up to that position. Read schemes differ only in how they get the position and who serves the read.*

### What Makes a Read Linearizable

Linearizability says each operation appears to take effect at one instant between its start and its end ([[Consistency Models]]). For a read, that means it must reflect every write that **completed** before the read **started**. Writes still in flight may or may not be visible, but once one reader sees a write, every later reader must too.

The Toronto group splits every read algorithm into the same two steps ([Thiessen et al.](https://arxiv.org/html/2404.05470v1); [Panas, Ditto](https://arxiv.org/pdf/2610.00702)):

1. **Stamp:** assign the read a log index at least as large as the index of every completed write.
2. **Wait:** answer from a replica only after it has applied every write up to that index.

ReadIndex, quorum reads and lease reads are all ways to do step 1 cheaply. Step 2 is why even a correct read can stall: the serving replica may have to wait for a write to commit before it can answer.

### Read Quorums Must Meet Write Quorums

*Any read scheme is a pair of quorum systems, one for reads and one for writes. The only safety requirement is that they always overlap.*

$$
\forall R \in \mathcal{R},\;\; \forall W \in \mathcal{W}:\quad R \cap W \neq \varnothing
$$

**In plain English:** whichever set of nodes a read contacts, and whichever set of nodes acknowledged a completed write, at least one node is in both. That node knows about the write, so the read can't miss it. This is the same overlap argument as [[Flexible Quorums]], applied to reads ([Thiessen et al.](https://arxiv.org/html/2404.05470v1)).

**Worked example, 5 nodes A to E, leader A:**

| Read scheme | Read quorums $\mathcal{R}$ | Write quorums $\mathcal{W}$ must be | What one crash does |
|---|---|---|---|
| Leader reads | $\{A\}$ | Any majority containing A (true anyway: the leader takes part in every write) | Nothing new; leader failover already pauses reads |
| Majority reads | Any 3 of 5 | Any 3 of 5 | Nothing; any 3 survivors still form both |
| Local reads at every node | $\{A\},\{B\},\dots,\{E\}$ | All 5 | Any crash blocks all writes |
| Local reads at B and C only | $\{B\},\{C\}$ | A majority that also contains B and C, e.g. $\{A,B,C\}$ | A crash of B blocks writes until B's right to read lapses |

The last two rows are the whole story of local reads. Shrinking the read quorum to one node forces that node into every write quorum. A lease is what lets the system drop a dead reader from the write quorum safely: once its lease has expired, it is no longer allowed to read, so writes no longer need it.

### Communication or Time

*A read can learn the current index by asking other nodes, or it can rely on a promise that was made earlier and holds for a fixed time. The second is a lease, and it trades messages for an assumption about clocks.*

A **lease** is a promise, valid for a fixed duration, that nothing conflicting will happen without the holder's involvement ([[Leases and Fencing]]). For reads it takes two forms:

- **Leader lease:** a majority promises not to elect anyone else for a while, so the leader can answer from its own state without a heartbeat round.
- **Read lease** (quorum lease, roster lease): a majority promises not to commit writes to some keys without the holder's acknowledgment, so the holder can answer reads on those keys locally.

Both depend on clocks agreeing on how long a second is, not on what time it is. Raft's paper notes the leader "could rely on the heartbeat mechanism to provide a form of lease, but this would rely on timing for safety (it assumes bounded clock skew)" ([Raft paper §8](https://www.cs.bu.edu/~jappavoo/jappavoo.github.com/451/papers/raft-extended.pdf)). Bodega states the precise version: clock **drift** between nodes must be bounded by a small $t_\Delta$, while clock **skew** need not be, because its guard phase absorbs skew ([Hu et al., OSDI 2026](https://www.usenix.org/system/files/osdi26-hu-guanzhou.pdf)). A paused process breaks either form, exactly as it breaks a lock lease ([[Time in Virtual Machines]], [[Leases and Fencing]]).

## ***How We Got Here***

---

*Read leases are as old as leases themselves. The field moved from leader-only reads, to letting a few chosen replicas read locally, to letting any replica do so and switching schemes as conditions change.*

```mermaid
timeline
    title Linearizable reads in replicated systems
    1989 : Gray and Cheriton define leases
    2011 : Megastore coordinators serve local reads, invalidated by writes
    2014 : Raft paper describes ReadIndex and the lease alternative
         : Jepsen finds stale reads in etcd and Consul
         : Paxos Quorum Leases at SoCC
    2019 : Paxos Quorum Reads skip the leader
    2020 : Hermes serves local reads using invalidations
    2024 : Toronto group frames reads as reconfigurable quorum systems
    2025 : CockroachDB 25.2 survives partitions with leader leases
    2026 : Bodega roster leases at OSDI, LeaseGuard at SIGMOD, Ditto
```

- **1989:** leases begin as a way to keep file caches consistent ([[Leases and Fencing]]).
- **2011, Megastore:** each replica's coordinator "tracks a set of entity groups for which its replica has observed all Paxos writes," and the replica reads those locally. A write cannot commit until "all full replicas must have accepted or had their coordinator invalidated." Average reads took "tens of milliseconds," most of them local ([Baker et al.](https://css.csail.mit.edu/6.824/2014/papers/megastore.pdf)).
- **2014:** the Raft paper gives the clock-free read (a no-op at the start of each term plus a heartbeat round) and notes the lease shortcut ([§8](https://www.cs.bu.edu/~jappavoo/jappavoo.github.com/451/papers/raft-extended.pdf)). Jepsen's etcd and Consul analysis shows what happens when the check is skipped ([Kingsbury](https://aphyr.com/posts/316-jepsen-etcd-and-consul)). Moraru, Andersen and Kaminsky publish Paxos Quorum Leases ([SoCC 2014](https://www.pdl.cmu.edu/ftp/associated/moraru-socc14.pdf)).
- **2019:** Charapko, Ailijiang and Demirbas show reads can bypass the leader by asking a majority of followers ([HotStorage 2019](https://files.usenix.org/s3fs-public/cdn/hotstorage19-paper-charapko.pdf)).
- **2020:** Hermes makes every replica a local reader by invalidating keys before writing them ([Katsarakis et al., ASPLOS 2020](https://arxiv.org/pdf/2001.09804)).
- **2024 to 2026:** the Toronto group recasts all of these as read-write quorum systems that can be switched at run time ([Thiessen et al.](https://arxiv.org/html/2404.05470v1); [Panas](https://arxiv.org/pdf/2610.00702)); Bodega generalizes leadership into a roster of local readers ([OSDI 2026](https://www.usenix.org/conference/osdi26/presentation/hu-guanzhou)); LeaseGuard and CockroachDB rework the leader lease ([[Leases and Fencing]]).

## ***How It Works***

---

*Four families, in order of how close the read gets to the client: through the leader, through a follower quorum, at one leased replica, and at any replica but in the past.*

### Leader Reads

*The leader is the one node guaranteed to have every committed write. The only question is how it proves it is still the leader.*

The three options and their costs are covered in [[Raft#Read Paths|Raft's Read Paths]]: put the read through the log (a full write), ReadIndex (one heartbeat round to a majority, no disk write), or a leader lease (no round trip, clocks trusted). etcd's default is the clock-free ReadIndex; its lease mode requires CheckQuorum and is only as safe as the clocks ([etcd/raft](https://pkg.go.dev/go.etcd.io/raft/v3)).

Production systems sit at different points:

| System | Leader read | Detail |
|---|---|---|
| **etcd** | ReadIndex by default; lease read optional | `ReadOnlySafe` vs `ReadOnlyLeaseBased` ([etcd/raft](https://pkg.go.dev/go.etcd.io/raft/v3)) |
| **TiKV** | Lease read | The lease is renewed by writes, not heartbeats, and lasts at most 9 s against a 10 s default election timeout, so "the older leader lease is expired when the next leader is elected." It uses the raw monotonic clock because NTP can change the normal monotonic clock's rate ([TiKV](https://tikv.org/blog/lease-read/)) |
| **MongoDB** | No lease; `readConcern: "linearizable"` on the primary only | The primary confirms with secondaries that it can still commit majority writes, so these reads "may be significantly slower"; guarantees apply only to single-document reads, and the docs say to always set `maxTimeMS` ([MongoDB docs](https://www.mongodb.com/docs/manual/reference/read-concern-linearizable/)) |
| **CockroachDB** | Leaseholder reads; since 25.2 "every Raft leader also holds the range's lease" | One replica is authority for both reads and writes, so a surviving leader keeps serving through partitions ([Cockroach Labs](https://cockroachlabs.com/blog/cockroachdbs-resilience-25-2)) |
| **LeaseGuard** (MongoDB research, SIGMOD 2026) | "The log is the lease" | A leader gets its lease by committing an entry; a new leader can serve 99% of reads at once by inheriting the old lease, where classic leases block all reads after an election ([Davis et al.](https://arxiv.org/html/2512.15659v2)) |

Leader reads keep writes untouched. Their cost is distance: a client in another region pays the round trip to the leader on every read.

### Quorum Reads Without the Leader

*If you ask enough followers, one of them must have seen the latest completed write. The catch is that followers know what they accepted, not what committed.*

**Paxos Quorum Reads (PQR)** ask a majority of followers for the highest slot each has accepted, take the maximum, then run a *rinse* step: check one follower until that slot has executed. Without rinsing, a read could return an uncommitted value. With no writes in flight the read finishes in one round trip; under conflicts it needs two or more, though the authors saw no read take more than two. In their 5-node AWS test at 75% writes, PQR matched leader-read latency with about 12% more peak throughput ([Charapko et al.](https://files.usenix.org/s3fs-public/cdn/hotstorage19-paper-charapko.pdf)). The grid version, the 2×3 worked example and the throughput bound live in [[Scaling Replicated State Machines#Linearizable Reads Without the Leader|Scaling Replicated State Machines]]; with [[Flexible Quorums]], the read quorum can shrink at the price of larger write quorums.

Quorum reads take load off the leader and need no clocks, but they are still at least one round trip to several nodes, so they don't make reads local.

### Local Reads Under Leases

*A read lease turns the write path into the read path's guarantee: if every write to x must reach me before it commits, I can read x from my own memory.*

Three designs show the range.

**Megastore coordinators (2011).** Every full replica reads locally from its coordinator's list of up-to-date entity groups. Writes either reach every replica or invalidate its coordinator first. A coordinator must hold a majority of [[Coordination Services|Chubby]] locks in remote datacenters to serve; if it loses them it treats everything as out of date. The cost: when a datacenter with live coordinators vanishes, writers must wait for its Chubby locks to expire, which "risks a brief (tens of seconds) write outage" ([Baker et al.](https://css.csail.mit.edu/6.824/2014/papers/megastore.pdf)).

**Paxos Quorum Leases (PQL, 2014).** Leases are granted per object to the replicas that read it most, not to everyone. "The lease-granters must be a majority of nodes, to prevent conflicting grants." A write to a leased object is acknowledged only after every holder of that lease acknowledges it, so holders read locally with no extra round trip. The prototype served about 80% of reads from the nearest node, and when a holder fails, writes to its objects wait until its lease expires, "on the order of 10 seconds" ([Davis's review](https://emptysqua.re/blog/review-paxos-quorum-leases/); [Moraru et al.](https://www.pdl.cmu.edu/ftp/associated/moraru-socc14.pdf)). Davis's verdict: "a clever idea," best kept for specific data with the right access pattern, with ordinary Paxos for the rest.

**Hermes (2020).** Every replica reads locally. A write first broadcasts an invalidation (INV) carrying the new value and a Lamport timestamp; the key turns Invalid at each replica, and "a read may complete if and only if the key is in a Valid state." Once all live replicas acknowledge, the coordinator sends VAL and the key is readable again. A read that finds a key Invalid for too long replays the write itself, so a crashed coordinator can't leave keys stuck. Safety rests on membership leases: "Nodes are operational as long as their lease is valid," and membership changes wait for old leases to expire. On 5 nodes at 1% writes, the authors report 770 million requests per second, 4.5× their ZAB baseline and 12% above CRAQ ([Katsarakis et al.](https://arxiv.org/pdf/2001.09804)). Hermes is invalidation-based replication, close kin to cache coherence; see [[Linearizable Caches]] (planned) and [[Caching and Invalidation]], and [[Replication#Chain Replication|CRAQ]] for the chain-replication version of reading at any node.

### Worked Example, a Quorum Lease in a 5-Node Group

*One object, two lease holders, one write and one crash, to show where the time goes.*

Setup: replicas L (leader), A, B, C, D. Object `x` is read mostly near A and B, so a majority (L, C, D) grants A and B a read lease on `x` lasting 10 s. The rule the leader follows:

$$
\text{ack}(w \text{ on } x) \;\iff\; \text{acks from a majority } Q \;\text{ and from every holder } h \in H(x)
$$

**In plain English:** a write to a leased object is done only when a normal majority has it and every current lease holder has it too. Here $H(x) = \{A, B\}$.

```mermaid
sequenceDiagram
    participant W as Writer
    participant L as Leader L
    participant A as Holder A
    participant B as Holder B
    participant C as Replica C
    participant R as Reader near A
    W->>L: put x = 7 (t = 0 ms)
    L->>A: Accept x = 7
    L->>B: Accept x = 7
    L->>C: Accept x = 7
    C-->>L: ack (t = 20 ms)
    A-->>L: ack (t = 60 ms)
    Note over L: majority {L, C, A} reached at 60 ms, but B has not acked
    B-->>L: ack (t = 90 ms)
    L-->>W: ok (t = 90 ms)
    R->>A: get x (t = 100 ms)
    A-->>R: 7, served locally (t = 101 ms)
```

1. Without the lease, the write would be done at 60 ms. Waiting for B, the farthest holder, adds 30 ms. This is the write tax that buys local reads.
2. The reader near A gets a current value in about 1 ms instead of a round trip to L.
3. Now B crashes at t = 2 s. The next write to `x` can't collect B's ack. The leader stops renewing B's lease and waits for it to run out at t = 12 s (lease length plus a drift margin in practice). Until then, writes to `x` stall; reads at A keep working.

The timings are illustrative; the rule and the stall on holder failure are from the PQL paper and Davis's review ([Moraru et al.](https://www.pdl.cmu.edu/ftp/associated/moraru-socc14.pdf); [Davis](https://emptysqua.re/blog/review-paxos-quorum-leases/)).

### Bodega, Roster Leases

*Bodega makes "who may read locally" part of the cluster's configuration, next to "who is leader," and changes it in two message rounds instead of waiting out leases.*

Bodega (Hu, Arpaci-Dusseau and Arpaci-Dusseau, University of Wisconsin) calls itself "the first consensus protocol that serves linearizable reads locally from any desired node" ([arXiv 2509.07158](https://arxiv.org/abs/2509.07158)). The pieces ([Hu et al., OSDI 2026](https://www.usenix.org/system/files/osdi26-hu-guanzhou.pdf)):

| Piece | What it does |
|---|---|
| **Roster** | Cluster metadata naming the leader and, per key or key range, a set of *responders* that serve local reads. The leader responds for every key. Each roster carries its own ballot |
| **Roster leases** | All-to-all: every node grants and receives leases. A node's roster is stable when a majority grants it leases. Guard messages carry the highest slot the sender has accepted; a node reads locally only after committing up to the $m$-th smallest of those thresholds |
| **Write rule** | MultiPaxos, except the leader commits only after a majority of AcceptReplies *and* replies from every responder for that key, "an unavoidable penalty that any local linearizable read algorithm must pay" |
| **Optimistic holding** | A responder whose latest write to the key is committed answers at once. If that write is accepted but not committed, it holds the read until the commit arrives, which takes "at most one RTT" without failures. The client can retry elsewhere after a timeout |
| **Early accept notes** | Followers tell responders they accepted a write; with a majority of notes a responder knows the write will commit, which "halves the expected holding time" for interfered reads. Optional |
| **Roster change** | Announce a higher ballot, revoke old leases, start new guards: about 75 ms on their WAN, roughly two cluster round trips |

Defaults are a 120 ms heartbeat, about 1.2 s failure timeout and 2.5 s lease. When a responder crashes, writes needing its reply block; reads keep working; a survivor proposes a roster without it and the cluster waits out the lease, about 2.6 s in their experiment.

**Results.** On five real WAN sites and an emulated geo cluster, Bodega's abstract reports average reads 5.6× to 13.1× faster than prior approaches under moderate write interference, with slightly slower writes because writes must reach all responders. At 10% writes on WAN, throughput was about 6,000 requests per second against about 3,400 for quorum leases and 1,800 for leader leases. Against etcd and ZooKeeper in their non-linearizable modes, Bodega "matches (and sometimes surpasses)" them ([Hu et al.](https://www.usenix.org/system/files/osdi26-hu-guanzhou.pdf)).

**Bugs found later.** EPFL's AI-GREEMENT agent, building on Bodega's lease reads, found two linearizability bugs in the Bodega design: one when early-accept is on (which the shipped implementation disables) and one from retries getting fresh request IDs. See [[AI-Assisted Protocol Design#Proving It in Lean, and the Bugs That Fell Out|AI-Assisted Protocol Design]] for the trace ([Burgelin et al.](https://arxiv.org/pdf/2610.30114)). The paper does not say whether the Bodega authors confirmed them.

### Ditto, Switching Read Schemes at Run Time

*No single read scheme wins everywhere: the best one depends on where clients are, how often they write and how jittery the network is. Ditto lets one system move between them while staying linearizable.*

Ditto (Aleksey Panas, University of Toronto, arXiv 2026) describes every read algorithm as a read-write quorum system plus a *stamping* mechanism: invalidation, eager or delayed. It covers Leader Reads, PQL, CHT and Pairwise (local reads) and PQR and EdgePQR (quorum reads), and adds *Pairwise Quorums*, which brings delayed stamping (the lowest read blocking) to quorums larger than one node. The read configuration lives in a separate linearizable configuration layer, itself a MultiPaxos instance whose own reads are local ([Panas](https://arxiv.org/pdf/2610.00702)).

The safety trap is switching: "Reconfiguration can violate linearizability if handled naively," because a new read quorum may include nodes that earlier writes never reached. Ditto fixes this with a **wall index**: after a change, readers fetch the latest prepare index from the leader and stamp at least that high, so the old quorums "pass the torch" ([Panas](https://arxiv.org/pdf/2610.00702)). This is, roughly, the read-side analogue of the handover rules in [[Reconfiguration]].

One result shows why switching matters. After a 600 ms latency spike, a static local-read setup kept 188 ms reads but writes rose to 640 ms; Ditto moved to a quorum configuration and held both reads and writes to 222 ms worst case. The overhead is a zero-latency configuration read per operation plus a few seconds during each switch. The paper hard-codes when to switch: "policy design is left to future work" ([Panas](https://arxiv.org/pdf/2610.00702)). Megastore, Hermes and Bodega fall outside its model.

### Timestamped and Bounded-Staleness Reads

*If the client can accept a value that was current a few seconds ago, any replica can answer without talking to anyone. Closed timestamps make that safe and precise.*

- **Spanner.** A strong read at a non-leader replica "typically makes an RPC to the leader to ask for the timestamp of the last transaction" it must apply, unless it can already prove it is caught up from its own state and TrueTime. A read at a past timestamp "may avoid an extra RPC to the leader" ([Spanner whitepaper](https://docs.cloud.google.com/spanner/docs/whitepapers/life-of-reads-and-writes)).
- **CockroachDB follower reads.** Each range has a *closed timestamp*: "no new writes can ever be introduced at or below that timestamp." The leaseholder advances it and tells followers, and "any replica in a range can serve a read for a key as long as the time at which the operation is performed ... is less than or equal to the range's closed timestamp." `follower_read_timestamp()` picks a time far enough back to be local with high probability; the docs say to expect data "at least 4.2 seconds in the past." Bounded-staleness reads (`with_max_staleness()`) pick the freshest timestamp that can be served locally ([CockroachDB docs](https://docs.cockroachlabs.com/docs/stable/follower-reads.md)).
- **Current reads everywhere, paid by writes.** CockroachDB GLOBAL tables stamp writes in the future and commit-wait, so the present is already closed at every replica; see [[Wide-Area Consensus#Reading Locally|Wide-Area Consensus]] and [[Time and Clocks]].

These reads are not linearizable unless the timestamp is the present. They are serializable snapshots, which is often what an application actually needs ([[Consistency Models]]).

### The Read Paths Side by Side

*The trade is always the same three-way split: read latency, write latency, and what a failure blocks.*

| Read path | Read cost | Write cost | What a failure blocks | Clocks | Examples |
|---|---|---|---|---|---|
| Through the log | A full write | None extra | Nothing extra | No | Any Raft or Paxos |
| ReadIndex | One round trip leader to majority | None | Reads during leader failover | No | etcd default |
| Leader lease | Local at leader only | None | Reads until the old lease expires | Bounded drift | TiKV, CockroachDB, LeaseGuard |
| Quorum reads (PQR) | One to two round trips to followers | None, or larger write quorums with flexible quorums | Nothing extra | No | PQR research systems |
| Read leases (PQL, Megastore) | Local at holders | Must reach every holder | Writes to a dead holder's keys until its lease expires (about 10 s PQL; tens of seconds Megastore) | Bounded drift | Megastore; research |
| Roster leases (Bodega) | Local at any responder, may hold up to about one RTT | Must reach every responder | Writes needing the dead responder, about 2.6 s in tests | Bounded drift, skew tolerated | Research (OSDI 2026) |
| Invalidation (Hermes) | Local at any valid replica | All live replicas | Writes until membership lease expires | Bounded drift | Research |
| Closed-timestamp reads | Local at any replica | None | Nothing | Bounded offset for freshness | CockroachDB, Spanner stale reads |

Sources: the sections above.

## ***Where It Is Now***

---

*As of December 2026, production systems mostly serve linearizable reads at the leader under a lease and offer stale follower reads for everything else. Research has moved to local linearizable reads anywhere, reconfigurable at run time, and to proving the lease logic correct.*

- **Bodega (OSDI 2026):** roster leases make local readers part of configuration and change them in about two round trips ([Hu et al.](https://www.usenix.org/conference/osdi26/presentation/hu-guanzhou)). Its implementation, Summerset, is a protocol-generic key-value store in async Rust.
- **Ditto (arXiv, 2026):** one framework for the whole menu, with safe run-time switching and an open question on when to switch ([Panas](https://arxiv.org/pdf/2610.00702)).
- **Leader leases built into the log (SIGMOD 2026):** LeaseGuard raises LogCabin write throughput from about 1,000 to about 10,000 per second and makes consistent reads take zero round trips; CockroachDB's leader leases make the Raft leader and the leaseholder the same replica and cut lease-maintenance CPU by up to 85% ([Davis et al.](https://arxiv.org/html/2512.15659v2); [Cockroach Labs](https://cockroachlabs.com/blog/distributed-database-leader-leases)). Details in [[Leases and Fencing]].
- **Lease bugs keep turning up.** The LeaseGuard authors list HashiCorp Raft (consistency violations, reported 2016), etcd Raft (stale reads from lease-timeout miscalculations, reported 2024), TiDB (about 10 s unavailability after an election), and note MongoDB avoids leases altogether ([Davis et al.](https://arxiv.org/html/2512.15659v2)). AI-GREEMENT's Lean proofs found two more in Bodega's design ([Burgelin et al.](https://arxiv.org/pdf/2610.30114)); see [[Formal Methods in Practice]].
- **Read paths as building blocks.** AI-GREEMENT builds its hot-key path on PQL and Bodega's lease reads, and its read-heavy workloads beat Bodega on mean latency by about a third at 5% writes ([[AI-Assisted Protocol Design]]).

## ***Trade-offs & Open Problems***

---

*Every local-read scheme moves cost from reads to writes and from messages to clocks. The open problems are about controlling that cost when the network or the workload changes.*

| Choice | Gain | Cost |
|---|---|---|
| ReadIndex over leases | No clock assumption | One round trip per read batch ([Raft paper](https://www.cs.bu.edu/~jappavoo/jappavoo.github.com/451/papers/raft-extended.pdf)) |
| Leader lease | Zero-round-trip reads at the leader | Unsafe if clocks drift past the bound or the leader pauses ([Kingsbury](https://aphyr.com/posts/316-jepsen-etcd-and-consul)) |
| More lease holders | More reads local | Every write waits for the slowest holder; one far or slow holder sets write tail latency ([Davis](https://emptysqua.re/blog/review-paxos-quorum-leases/)) |
| Longer leases | Fewer renewals | Longer write stall when a holder dies |
| Stale follower reads | Local, no write cost | Not current; seconds behind ([CockroachDB docs](https://docs.cockroachlabs.com/docs/stable/follower-reads.md)) |

Open problems:

- **When to switch.** Ditto shows switching is safe and pays off, but leaves the policy open, assumes rare reconfigurations, and does not analyse read throughput ([Panas](https://arxiv.org/pdf/2610.00702)).
- **Gray failures.** A slow but live holder keeps renewing its lease, so it can slow writes for as long as it stays slow (my reading of the PQL and Bodega write rules); LeaseGuard addresses a "faux leader" version of this on the leader side ([Davis et al.](https://arxiv.org/html/2512.15659v2)). See [[Gray and Fail-Slow Failures]].
- **Clock assumptions.** Most schemes need only bounded drift, but LeaseGuard's inherited reads need correct time intervals like TrueTime or ClockBound ([Davis et al.](https://arxiv.org/html/2512.15659v2)); Ditto lists bounded-skew clocks as future work ([Panas](https://arxiv.org/pdf/2610.00702)). See [[Clock Synchronization]].
- **Getting it right.** Read paths are short to describe and easy to get subtly wrong, as the 2014 Jepsen results, the LeaseGuard bug list and the Bodega findings all show. Formal models now come with new protocols (Bodega ships a TLA+ appendix), but implementations still drift from them.
- **Local reads under Byzantine faults.** A lease holder that lies breaks every scheme here; BFT read paths are a separate line of work ([[Byzantine Fault Tolerance]]).

## ***Resources***

---

*Start with the Raft paper's §8 and the Jepsen etcd/Consul post for why reads are hard, then the PQL paper, Bodega and Ditto in that order.*

- [In Search of an Understandable Consensus Algorithm (extended), §8](https://www.cs.bu.edu/~jappavoo/jappavoo.github.com/451/papers/raft-extended.pdf): Ongaro and Ousterhout.
- [Jepsen: etcd and Consul](https://aphyr.com/posts/316-jepsen-etcd-and-consul): Kyle Kingsbury, 2014.
- [Megastore: Providing Scalable, Highly Available Storage for Interactive Services](https://css.csail.mit.edu/6.824/2014/papers/megastore.pdf): Baker et al., CIDR 2011.
- [Paxos Quorum Leases: Fast Reads Without Sacrificing Writes](https://www.pdl.cmu.edu/ftp/associated/moraru-socc14.pdf): Moraru, Andersen, Kaminsky, SoCC 2014; [A. Jesse Jiryu Davis's review](https://emptysqua.re/blog/review-paxos-quorum-leases/).
- [Linearizable Quorum Reads in Paxos](https://files.usenix.org/s3fs-public/cdn/hotstorage19-paper-charapko.pdf): Charapko, Ailijiang, Demirbas, HotStorage 2019.
- [Hermes: a Fast, Fault-Tolerant and Linearizable Replication Protocol](https://arxiv.org/pdf/2001.09804): Katsarakis et al., ASPLOS 2020.
- [Towards Reconfigurable Linearizable Reads](https://arxiv.org/html/2404.05470v1): Thiessen, Khazma, Panas, de Lara, 2024.
- [Ditto: Generalized Reconfigurable Linearizable Reads](https://arxiv.org/pdf/2610.00702): Panas, 2026.
- [Bodega: Localized Linearizable Reads at Anywhere Anytime via Roster Leases](https://www.usenix.org/conference/osdi26/presentation/hu-guanzhou): Hu, Arpaci-Dusseau, Arpaci-Dusseau, OSDI 2026 ([paper PDF](https://www.usenix.org/system/files/osdi26-hu-guanzhou.pdf)).
- [LeaseGuard: Raft Leases Done Right](https://arxiv.org/html/2512.15659v2): Davis, Demirbas, Deng.
- [How TiKV Uses Lease Read](https://tikv.org/blog/lease-read/), [MongoDB linearizable read concern](https://www.mongodb.com/docs/manual/reference/read-concern-linearizable/), [Life of Spanner Reads and Writes](https://docs.cloud.google.com/spanner/docs/whitepapers/life-of-reads-and-writes), [CockroachDB follower reads](https://docs.cockroachlabs.com/docs/stable/follower-reads.md).

## ***Related Notes***

---

*The read paths here sit on top of the consensus, lease and clock notes; the notes below go deeper on each piece.*

- [[Leases and Fencing]]: what a lease promises, why pauses break it, and LeaseGuard and CockroachDB leader leases in detail.
- [[Raft]]: ReadIndex, follower reads and lease reads in Raft systems.
- [[Paxos]]: the protocol PQL, PQR and Bodega extend.
- [[Scaling Replicated State Machines]]: PQR and compartmentalized reads with a worked grid example.
- [[Wide-Area Consensus]]: local reads as the main WAN lever, and CockroachDB GLOBAL tables.
- [[Flexible Quorums]]: the quorum-intersection rule that read quorums follow.
- [[Reconfiguration]]: changing quorums safely, which Ditto applies to reads.
- [[AI-Assisted Protocol Design]]: A-GREEMENT builds on PQL and Bodega reads and found two Bodega bugs.
- [[Consistency Models]]: linearizable vs stale and snapshot reads.
- [[Time and Clocks]] and [[Clock Synchronization]]: the drift and offset bounds leases rely on.
- [[Replication]]: CRAQ and chain replication's read-anywhere design.
- [[Caching and Invalidation]] and [[Linearizable Caches]] (planned): invalidation-based reads like Hermes.
- [[Coordination Services]]: Chubby locks behind Megastore's coordinators.
- [[Distributed SQL]]: leaseholder reads and follower reads in CockroachDB and Spanner.
- [[Gray and Fail-Slow Failures]]: slow lease holders that hold up writes.
- [[Formal Methods in Practice]]: proving read paths, and the bugs proofs find.
