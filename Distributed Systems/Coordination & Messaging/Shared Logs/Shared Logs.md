---
tags:
  - distributed-systems
  - shared-log
  - state-machine-replication
  - corfu
  - delos
  - scalog
  - lazylog
  - cxl
status: complete
sources:
  - https://web.eecs.umich.edu/~manosk/assets/papers/corfu.pdf
  - https://usenix.org/conference/nsdi12/technical-sessions/presentation/balakrishnan
  - https://blog.acolyer.org/2017/05/02/corfu-a-distributed-shared-log/
  - https://www.cs.yale.edu/homes/mahesh/papers/tangososp.pdf
  - https://blog.acolyer.org/2017/05/03/vcorfu-a-cloud-scale-object-store-on-a-shared-log/
  - https://www.usenix.org/conference/osdi20/presentation/balakrishnan
  - https://files.usenix.org/s3fs-public/cdn/osdi20-balakrishnan.pdf
  - https://muratbuffalo.blogspot.com/2021/10/log-structured-protocols-in-delos-sosp21.html
  - https://jack-vanlightly.com/blog/2025/2/5/an-introduction-to-virtual-consensus-in-delos
  - https://www.usenix.org/conference/nsdi20/presentation/ding
  - https://files.usenix.org/s3fs-public/cdn/nsdi20-paper-ding.pdf
  - https://par.nsf.gov/servlets/purl/10357172
  - https://par.nsf.gov/servlets/purl/10557948
  - https://www.usenix.org/conference/osdi25/presentation/bhat
  - https://www.cs.utexas.edu/~witchel/pubs/chen26sosp-borges.pdf
  - https://www.usenix.org/conference/osdi26/presentation/vickers
  - https://arxiv.org/pdf/2604.07988
  - https://restate.dev/blog/the-anatomy-of-a-durable-execution-stack-from-first-principles/
  - https://www.warpstream.com/blog/the-art-of-being-lazy-log-lower-latency-and-higher-availability-with-delayed-sequencing
  - https://knowledge.broadcom.com/external/article/378470
created: 2026-12-09
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Abstraction|The Abstraction]]
    - [[#Splitting Order From Data|Splitting Order From Data]]
    - [[#When Is the Position Fixed|When Is the Position Fixed]]
    - [[#State Machines Over the Log|State Machines Over the Log]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#CORFU - Token First, Then Write|CORFU - Token First, Then Write]]
    - [[#Tango - Objects, Streams and Transactions|Tango - Objects, Streams and Transactions]]
    - [[#Delos - Virtual Consensus|Delos - Virtual Consensus]]
    - [[#Scalog - Replicate First, Order by Cuts|Scalog - Replicate First, Order by Cuts]]
    - [[#LazyLog and SpecLog - Moving Order Off the Critical Path|LazyLog and SpecLog - Moving Order Off the Critical Path]]
    - [[#Borges - A Shared Log on CXL Memory|Borges - A Shared Log on CXL Memory]]
    - [[#The Designs Side by Side|The Designs Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A shared log is one totally ordered, durable, append-only log that many clients read and write directly, with storage and ordering run as separate services. Build databases, coordination services and queues as state machines that replay it, and the hard parts of replication live in one place.*

- **The idea:** instead of every service running its own [[Paxos]] or [[Raft]] group, put one fault-tolerant log underneath. Services append commands and *play* the log to build in-memory state; the log is the source of truth and the state is a cache ([Tango, SOSP 2013](https://www.cs.yale.edu/homes/mahesh/papers/tangososp.pdf)).
- **Why it scales:** data goes straight to a cluster of storage nodes, and a separate small service only decides the order. Throughput grows with the storage cluster, not with one leader's network card ([CORFU](https://web.eecs.umich.edu/~manosk/assets/papers/corfu.pdf)).
- **The central design question is *when* a record's position is fixed:** before the write (CORFU, Tango), after the record is replicated (Scalog, Boki, Borges), after the client is acknowledged (LazyLog), or predicted early and confirmed later (SpecLog).
- **Delos made the protocol replaceable.** Its *VirtualLog* chains segments, each served by a *Loglet*, and a Loglet only needs a fault-tolerant `seal`. Facebook moved a production log from ZooKeeper to its own Loglet with no downtime ([Delos, OSDI 2020](https://www.usenix.org/conference/osdi20/presentation/balakrishnan)).
- **Now (Dec 2026):** the pattern is everywhere in practice: diskless Kafka is a shared log on [[Object Storage]] ([[Diskless Streaming]]); Confluent runs Conflux, a shared log over DynamoDB, S3 and S3 Express, as the metadata service of its S3-based K2 system (OSDI 2026); Borges (SOSP 2026) runs one on a CXL memory device with a 157 µs median append; and Meta's LogAct (April 2026) puts AI agents on one.

## ***The Problem***
---
*Every replicated service needs an agreed order of updates, and building that order into each service separately is slow to write, hard to change and caps throughput at one leader.*

Classic [[Replication|state machine replication]] gives each service its own consensus group: a leader receives every write, replicates it to followers, and applies it once a majority has it. That design has three costs that grow with the number of services in a company.

| Cost | What happens | Where the shared log helps |
|---|---|---|
| **Engineering** | Each new database or coordination service reimplements leader election, log storage, snapshots, membership changes and recovery | Write it once in the log; services become a few hundred lines of "apply this entry" code. Tango's ZooKeeper clone was under 1,000 lines of Java versus over 13,000 for ZooKeeper ([Tango](https://www.cs.yale.edu/homes/mahesh/papers/tangososp.pdf)) |
| **Throughput** | A single leader's NIC carries every byte, in and out | Clients write data directly to many storage nodes; only small ordering decisions go through one place |
| **Change** | Once deployed, the protocol is frozen. Delos's authors note that "ZooKeeper still runs a decade-old protocol" ([Delos](https://files.usenix.org/s3fs-public/cdn/osdi20-balakrishnan.pdf)) | Virtualize the log so the protocol under it can be swapped live |

A fourth problem is coordination *across* services. If a user record lives in one store and its index in another, keeping them in step needs [[Distributed Transactions|two-phase commit]]. If both are state machines over the same log, one log entry can update both, and every replica sees that entry in the same position ([Tango](https://www.cs.yale.edu/homes/mahesh/papers/tangososp.pdf)).

## ***Foundations***
---
*Four ideas carry the whole topic: the log API, the split between who stores bytes and who orders them, the moment a position is fixed, and building objects by replaying the log.*

### The Abstraction

---

*A shared log is a sequence of numbered slots. Anyone can append, anyone can read any slot, and every reader sees the same entry in the same slot.*

The minimal interface, from CORFU and repeated with small changes in every later system:

| Call | Meaning |
|---|---|
| `append(entry) → position` | Durably add the entry and return its slot |
| `read(position) → entry` | Return what is in the slot, or "not written" |
| `checkTail() → position` | The next slot to be written (used to read "up to now") |
| `trim(position)` | Mark the prefix as garbage-collectable, usually after a checkpoint |
| `fill(position)` | Write junk into a slot so it can never hold a real entry (CORFU's hole filler) |

Three guarantees make it useful:

$$
\textbf{(1) Write-once: } \text{slot } i \text{ holds at most one value, forever.} \qquad
\textbf{(2) Total order: } \forall \text{ readers } R_1,R_2:\ \text{read}_{R_1}(i) = \text{read}_{R_2}(i)
$$

$$
\textbf{(3) Linearizable tail: } \text{if append}(e) \text{ returned } i \text{ before checkTail}() \text{ started, then checkTail}() > i
$$

*In words:* nothing in a slot ever changes, everyone agrees what is in every slot, and once your append has returned, anyone who asks for the tail afterwards will see past it.

*Worked example:* clients A and B append concurrently. A's entry `x=1` lands in slot 7, B's `x=2` in slot 8. A replica that plays the log ends with `x=2`; so does every other replica, because they all see 7 before 8. If C calls `checkTail()` after A's append returned, it gets at least 8 and will apply `x=1` before answering a read of `x`.

### Splitting Order From Data

---

*The bytes and the decision about their order can travel different paths. Bytes go to whichever storage node has room; a tiny service hands out or confirms positions.*

In leader-based consensus, the leader both stores and orders, so the leader's bandwidth is the system's bandwidth. A shared log separates the two:

```mermaid
flowchart LR
    C1[Client] -- "1 small: which slot?" --> S[Sequencer or ordering layer]
    C1 -- "2 big: the bytes" --> D1[(Storage node 1)]
    C2[Client] -- bytes --> D2[(Storage node 2)]
    C3[Client] -- bytes --> D3[(Storage node 3)]
    S -. "positions only" .- D1
```

The ordering service handles only metadata (a counter, or a vector of counts), so one machine can order millions of records per second while the storage cluster carries the data. CORFU's sequencer issued about 200,000 tokens per second in user space over TCP; Tango's optimized one about 570,000 unbatched and over 2 million with batches of four ([CORFU](https://web.eecs.umich.edu/~manosk/assets/papers/corfu.pdf), [Tango](https://www.cs.yale.edu/homes/mahesh/papers/tangososp.pdf)). The same split appears as a metadata tier over a data tier in [[Disaggregated Systems]], [[Cluster Metadata and Routing]] and [[Diskless Streaming]].

### When Is the Position Fixed

---

*Every design has to choose where in a write the global position gets decided. Deciding early simplifies reads and costs write latency; deciding late speeds up writes and pushes the cost onto readers or recovery.*

| Position fixed | Systems | What the writer learns | Main cost |
|---|---|---|---|
| **Before the write** | CORFU, Tango, vCorfu | Its slot, up front | A writer that crashes after taking a slot leaves a *hole* that must be filled; sequencer on every write |
| **After replication, by cuts** | Scalog, Boki, Borges | Its slot, in the ack | One ordering round (often batched) on every write; latency floor set by the cut interval |
| **After the ack (lazy)** | LazyLog's Erwin, WarpStream Lightning Topics | Only "it's durable" | Reads that follow writes closely wait for ordering; no immediate position |
| **Predicted, then confirmed** | SpecLog (Belfast) | A speculative slot early, the real one later | Application must handle a rare mis-speculation |
| **Pluggable** | Delos | Whatever the current Loglet gives | One extra layer of indirection |

[[Diskless Streaming#When Is the Offset Assigned|Diskless Kafka]] faces the same choice with object storage as the storage nodes; most designs there pick "after the data is durable, before the ack".

### State Machines Over the Log

---

*A service built on a shared log keeps no durable state of its own. It appends commands, replays the log into memory, and answers from that copy.*

Tango named the pieces ([Tango](https://www.cs.yale.edu/homes/mahesh/papers/tangososp.pdf)):

- **History:** the object's updates, stored in the log.
- **View:** an in-memory copy on each client, which is soft state and can be rebuilt by replaying the history.
- **Mutators** append a serialized update and do not touch the view.
- **Accessors** first call `checkTail()`, play the log up to that point through an `apply` upcall, then read the view. That gives linearizable reads.

This is the same shape as [[Event Sourcing and CQRS|event sourcing]] and as [[Materialized Views and Derived Data|derived data]]: the log is the system of record and everything else is a deterministic function of it. It is also why replay must be deterministic: two clients that apply the same prefix must reach the same state, or the "same order" guarantee buys nothing ([[Deterministic Transactions]] relies on the same property).

## ***How We Got Here***
---
*The idea came from Microsoft Research in 2012 as a log over flash, became a way to build data structures in 2013, went into production at VMware and Facebook, and from 2020 split into two research lines: making ordering scale (Scalog) and making it cheap in latency (LazyLog, SpecLog, Borges).*

```mermaid
timeline
    2012 : CORFU (NSDI), a shared log over a flash cluster
    2013 : Tango (SOSP), data structures and transactions over a shared log
    2017 : vCorfu (NSDI), materialized streams per object
    2019 : Delos in production at Facebook, switched loglets live on April 2
    2020 : Scalog (NSDI), ordering by cuts : Delos virtual consensus (OSDI)
    2021 : Boki (SOSP), shared logs for serverless : Log-structured protocols in Delos (SOSP)
    2024 : LazyLog (SOSP), order after the ack
    2025 : SpecLog (OSDI), speculative delivery
    2026 : Lightning Topics ship LazyLog ideas : LogAct (Meta) : Conflux and LogDrive (OSDI) : Borges (SOSP) on CXL
```

**Flash makes it possible (2012).** CORFU, by Balakrishnan, Malkhi, Prabhakaran, Wobber, Wei and Davis at Microsoft Research Silicon Valley, observed that flash makes random reads cheap, so a log spread over many drives can serve reads from anywhere. It reached about 200,000 appends per second, limited by the sequencer, and about 400,000 4 KB reads per second on 32 drives ([CORFU](https://web.eecs.umich.edu/~manosk/assets/papers/corfu.pdf)).

**From log to data structures (2013).** Tango, from the same group with Cornell, UCSD and Tel Aviv collaborators, showed that maps, registers, queues, a ZooKeeper clone and a BookKeeper-style ledger could each be written as a few hundred lines over the log, with cross-object transactions for free ([Tango](https://www.cs.yale.edu/homes/mahesh/papers/tangososp.pdf)).

**Playback is the bottleneck (2017).** In Tango every client reads the whole log, so one client can consume only as fast as its NIC. vCorfu (Wei et al., NSDI 2017, at VMware) added *materialized streams*: each object's updates are also stored as their own replicated stream, so replaying one object doesn't mean replaying everything ([Colyer on vCorfu](https://blog.acolyer.org/2017/05/03/vcorfu-a-cloud-scale-object-store-on-a-shared-log/)). The CorfuDB lineage became the datastore inside VMware NSX's manager, which Broadcom's support pages still call "NSX Datastore (CorfuDB)" ([Broadcom KB](https://knowledge.broadcom.com/external/article/378470)).

**Production at Facebook (2017 to 2021).** Facebook needed a control-plane table store with a six-to-nine-month deadline in 2017. Delos shipped on a ZooKeeper-backed Loglet within eight months, then switched a live instance to a custom Loglet on April 2, 2019, and later reported over 1.8 billion transactions a day across deployments ([Delos](https://files.usenix.org/s3fs-public/cdn/osdi20-balakrishnan.pdf)). A 2021 follow-up layered the state machine itself into "engines" (batching, session ordering, log backup, view tracking) so a ZooKeeper-compatible service, Zelos, could reuse them ([Demirbas on the SOSP 2021 paper](https://muratbuffalo.blogspot.com/2021/10/log-structured-protocols-in-delos-sosp21.html)).

**Two research lines (2020 onward).** Cornell's Scalog removed CORFU's sequencer from the write path and ordered already-replicated records in batches, reaching an emulated 52 million appends per second ([Scalog](https://files.usenix.org/s3fs-public/cdn/nsdi20-paper-ding.pdf)). UT Austin's Boki brought the Scalog design to serverless functions ([Boki](https://par.nsf.gov/servlets/purl/10357172)). Then UIUC asked the opposite question, how to make appends *fast* rather than many, and got LazyLog (2024) and SpecLog (2025). Borges (UT Austin, UIUC and others, 2026) pushes latency down with hardware instead: shared CXL memory.

## ***How It Works***
---
*Each design below answers the same two questions differently: who decides a record's position, and what happens to an append when a node fails mid-way.*

### CORFU - Token First, Then Write

---

*Clients get a position from a sequencer, then write the entry straight to the flash pages that hold that position. Storage units are passive; clients do the work.*

**Projection.** Every client holds a read-only *projection*: a map from ranges of log positions to *extents* on storage units. Within a range, a deterministic function maps each position to a page, round-robin by default. Each extent can be a replica set rather than one unit ([CORFU](https://web.eecs.umich.edu/~manosk/assets/papers/corfu.pdf)).

$$
\text{unit}(\ell) = E_{\,(\ell - s) \bmod k}, \qquad \text{page}(\ell) = p_0 + \left\lfloor \frac{\ell - s}{k} \right\rfloor
$$

*In words:* in a range starting at position $s$ striped over $k$ replica sets $E_0 \dots E_{k-1}$, position $\ell$ goes to set number $(\ell - s) \bmod k$, at the next free page there.

*Worked example:* a range starts at $s = 40{,}000$ over $k = 4$ replica sets. Position $45{,}002$: $(45{,}002 - 40{,}000) \bmod 4 = 2$, so set $E_2$, page $p_0 + \lfloor 5{,}002 / 4 \rfloor = p_0 + 1{,}250$. Any client computes the same answer without asking anyone, which is why reads scale linearly with the number of units.

**Write path.** A client asks the sequencer for the next token, then writes to the replicas of that slot in a fixed chain order; the write completes when the last replica has it. Because a page is write-once, two clients racing on the same slot cannot both succeed. With $f+1$ replicas the log survives $f$ failures ([[Replication]] covers chain replication).

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Sequencer
    participant R1 as Replica 1 (head)
    participant R2 as Replica 2 (tail)
    C->>S: next token?
    S-->>C: slot 45002
    C->>R1: write(45002, entry)
    R1-->>C: ok
    C->>R2: write(45002, entry)
    R2-->>C: ok (append complete)
    Note over C,R2: If C crashes after getting the token,<br/>slot 45002 is a hole until someone fills it
```

**The sequencer is only an optimization.** The paper states it "is not required for either safety or progress": clients could probe for the tail themselves, and write-once pages stop collisions. It exists to stop clients contending for the tail ([CORFU](https://web.eecs.umich.edu/~manosk/assets/papers/corfu.pdf)).

**Holes.** A client that takes a token and dies leaves an unwritten slot, and readers must not skip it because a slow writer might still fill it. Any client can call `fill`: copy a value already on a prefix of the chain to the rest, or write junk. CORFU filled holes in about 1 ms, 650 µs on its FPGA prototype.

**Reconfiguration by sealing.** To replace a failed unit, a client *seals* the current projection's epoch on the affected units (they then reject requests from that epoch and report their highest written page), then writes the new projection to an auxiliary store. If someone else already wrote the next projection, it adopts theirs. Sealing took about 5 ms in the prototype ([CORFU](https://web.eecs.umich.edu/~manosk/assets/papers/corfu.pdf)). This seal-then-switch pattern returns in Delos and Boki; [[Reconfiguration]] and [[Leases and Fencing]] cover the general idea of fencing an old configuration.

### Tango - Objects, Streams and Transactions

---

*Tango turns the log into a library for replicated data structures, adds per-object streams so clients skip what they don't need, and gets serializable cross-object transactions from the log order alone.*

**Streams.** Each object has its own stream inside the one log. `readnext(stream)` skips other streams' entries using backpointers: every entry carries, for each stream it belongs to, pointers to that stream's previous $K = 4$ entries, about 12 bytes in a 4 KB entry. A `multiappend` puts one entry in several streams at once, so a transaction touching many objects takes a single slot ([Tango](https://www.cs.yale.edu/homes/mahesh/papers/tangososp.pdf)).

**Optimistic transactions with a deterministic decision.**

1. A transaction runs against local views, records the version of every object it reads (the last log offset that changed it) and buffers its writes.
2. It appends one *commit record* holding the read set with versions and the buffered writes.
3. Every client that plays that record checks whether any object in the read set changed between the recorded version and the commit record's own position. If none did, the writes apply; otherwise the transaction aborted. Because every client sees the same prefix, every client reaches the same verdict without talking to anyone.

$$
\text{commit}(T) \iff \forall\, (o, v) \in \text{ReadSet}(T):\ \text{lastWrite}(o, \text{pos}(T)) = v
$$

*In words:* $T$ commits exactly when, for every object it read, the last write to that object before $T$'s commit record is still the version $T$ saw.

*Worked example:* T1 reads `balance` at version 100 (offset 100 last wrote it) and appends its commit record at offset 110. Meanwhile T2's commit record at offset 105 also wrote `balance`. Every client playing offset 110 sees that `balance` was last written at 105, not 100, so all of them mark T1 aborted. Had T2 landed at 115 instead, T1 commits and T2 is the one that aborts, if it read `balance` too.

Tango says this gives the same isolation as two-phase locking. One gap: a client that doesn't host every object in a transaction can't evaluate the read set, so Tango appends an extra *decision record* for objects marked as needing one. Measured on 18 storage nodes: about 135,000 sub-millisecond reads per second and 38,000 writes per second on one register; 150,000 to 200,000 transactions per second with layered partitioning; sequencer failover under 10 ms ([Tango](https://www.cs.yale.edu/homes/mahesh/papers/tangososp.pdf)).

### Delos - Virtual Consensus

---

*Delos makes the log a chain of segments, each served by a pluggable Loglet. Loglets don't need to tolerate failures themselves; they only need a reliable seal, and the chain lets the system swap protocols with no downtime.*

**Two layers** ([Delos](https://files.usenix.org/s3fs-public/cdn/osdi20-balakrishnan.pdf)):

- **VirtualLog:** what applications see, one log. Internally it is a chain such as `[0 → Loglet A, 100 → Loglet B, 150 → Loglet C (active)]`, stored in a *MetaStore*, a single versioned register with conditional writes.
- **Loglet:** the data plane for one segment, with `append`, `checkTail` (which also returns a seal bit), `readNext`, `seal` and `prefixTrim`. A Loglet needs no leader election, no membership changes and no fault-tolerant append. It only needs `seal` to be highly available.

**Reconfiguration** (to replace a failed node, change protocol, or move storage):

```mermaid
sequenceDiagram
    participant R as Reconfiguring client
    participant A as Active Loglet B
    participant M as MetaStore
    participant N as New Loglet C
    R->>A: seal()
    A-->>R: sealed
    R->>A: checkTail()
    A-->>R: tail = 150, sealed
    R->>M: conditional write chain v7 → v8:<br/>[0→A, 100→B, 150→C]
    M-->>R: ok (or: lost race, fetch v8)
    Note over R,N: Appends now go to C at position 150.<br/>Reads below 150 still go to A or B.
```

If the reconfiguring client dies after sealing, another client rolls the change forward after a timeout. Reconfiguration typically took tens of milliseconds, and virtualization added 100 to 150 µs at p99 to `append` and `checkTail` ([Delos](https://files.usenix.org/s3fs-public/cdn/osdi20-balakrishnan.pdf)).

$$
\text{Seal}(L) \text{ returns} \;\Rightarrow\; \nexists\ \text{append to } L \text{ that succeeds afterwards, and } \text{checkTail}(L) \text{ is final}
$$

*In words:* once a seal succeeds, the Loglet's tail can't move, so the new segment can start exactly there without losing or duplicating entries.

**Why this matters.** Vanlightly argues the Loglet abstraction could do for the next decade of log replication what Raft did for the last, because the Loglet "does not even have to implement fault-tolerant consensus" ([Vanlightly, Feb 2025](https://jack-vanlightly.com/blog/2025/2/5/an-introduction-to-virtual-consensus-in-delos)). He reads Pulsar's managed ledger over BookKeeper as one instance of the pattern and says Confluent built Delos-style replication into Kora, its cloud Kafka engine.

**Loglets Facebook built:** ZKLoglet (on ZooKeeper, for bootstrapping), NativeLoglet (primary-driven, the production default), BackupLoglet (over an HDFS-like store, for cold segments), plus LogDevice and striped Loglets for experiments. Switching production to NativeLoglet cut p99 latency about 10x for multi-gets and indexed queries and about 5x for multi-puts. Each deployment ran on 5 to 9 machines; one cluster was reconfigured 98 times in a month ([Delos](https://files.usenix.org/s3fs-public/cdn/osdi20-balakrishnan.pdf)).

### Scalog - Replicate First, Order by Cuts

---

*Scalog lets each storage server accept records immediately and replicate them inside its shard. A Paxos-replicated ordering layer periodically collects how much each server has replicated and turns those counts into a global order.*

**Data layer.** The log is split into shards; each shard has $f+1$ servers, and each server owns a *segment* that it replicates FIFO to the other servers in its shard. Clients send a record to any server ([Scalog](https://files.usenix.org/s3fs-public/cdn/nsdi20-paper-ding.pdf)).

**Ordering layer.** Each server periodically reports a *local cut*: how many records of each segment in its shard it holds. The ordering layer, a [[Paxos]] group of $2f+1$ replicas with a tree of stateless aggregators in front, takes the element-wise minimum per segment, which marks what is fully replicated, and publishes a *global cut*.

$$
C^{k}_{s} = \min_{r \in \text{replicas}(s)} L^{k}_{r}[s], \qquad
\text{pos}(j\text{th new record of } s) = P^{k-1} + \sum_{s' < s}\left(C^{k}_{s'} - C^{k-1}_{s'}\right) + j
$$

*In words:* in round $k$, segment $s$ has $C^k_s$ records that every replica holds. Records new since the previous cut are numbered in a fixed order (lower shard first, then lower server), starting after the last position $P^{k-1}$ handed out.

*Worked example:* shard 1 has servers A and B, shard 2 has C and D. The previous global cut was (A 10, B 7, C 4, D 9), so positions 0 to 29 are taken. New local cuts arrive: A reports {A 13, B 8}, B reports {A 12, B 9}, C reports {C 6, D 9}, D reports {C 5, D 11}. Minimums: A 12, B 8, C 5, D 9. The new records are A's 11th and 12th (positions 30, 31), B's 8th (32) and C's 5th (33). A's 13th record isn't on B yet and D's 10th and 11th aren't on C yet, so they wait for the next cut. Every server computes the same numbers from the same cut, then acknowledges its clients.

**Why it beats CORFU on scale.** Nothing is ordered until it is replicated, so there are no holes, and the ordering layer handles counts rather than per-record tokens. A 17-shard prototype reached 255,000 ordered writes per second; emulating storage servers, the ordering layer kept up with about 3,500 shards, roughly 52 million writes per second, before Paxos became the bottleneck. Latency was about 1.3 ms, about 1.6 ms at that emulated scale, and shards can be added without global coordination. CORFU paused about 30 ms during a reconfiguration in the same tests; Scalog didn't ([Scalog](https://files.usenix.org/s3fs-public/cdn/nsdi20-paper-ding.pdf)).

**Boki** (SOSP 2021, Jia and Witchel) uses Scalog's ordering for a *metalog* per physical log and Delos's sealing for reconfiguration, and exposes tagged sub-streams ("LogBooks") to serverless functions. On it, durable workflows ran 4.3 to 4.7x faster than Beldi and a queue reached 2.14x Amazon SQS's throughput with up to 15x lower latency; one LogBook sustained about 1.2 million appends per second at 6.4 ms p99 ([Boki](https://par.nsf.gov/servlets/purl/10357172)).

### LazyLog and SpecLog - Moving Order Off the Critical Path

---

*Durability has to happen before the ack, but a global position is only needed when someone reads. LazyLog acknowledges once a record is safe and orders it in the background; SpecLog lets readers start working on a predicted order before it is final.*

**LazyLog** (SOSP 2024, Luo, Bhat, Hu, Alagappan and Ganesan at UIUC) changes the contract: `append` returns only a durability flag, and the system guarantees the record will be bound to its correct linearizable position before anyone can read that position ([LazyLog](https://par.nsf.gov/servlets/purl/10557948)). The authors list workloads where readers are decoupled in time from writers: event sourcing, message queues, journaling, activity logging and log aggregation.

Two implementations, both called Erwin:

- **Erwin-blackbox** treats shards as black boxes (Kafka, primary-backup). Clients write each record to all sequencing-layer replicas in one round trip; a leader orders in the background and pushes records to shards.
- **Erwin-st** splits each record: data goes straight to a shard (needing only durability), metadata goes to the sequencing layer, in parallel. Ordering arrives later from the metadata.

Results: up to 3.8x lower latency than CORFU at the same throughput, about two orders of magnitude lower than Scalog at 1 and 5 shards, and about 700,000 appends per second at 29 µs with 10 shards of 4 KB records. The cost is on reads that chase writes: at a 5,000-per-second append rate almost every read took the slow path and was slower than the eager baseline of about 70 µs ([LazyLog](https://par.nsf.gov/servlets/purl/10557948)).

**SpecLog** (OSDI 2025, Bhat, Hong, Luo, Hu, Ganesan and Alagappan) attacks *end-to-end* latency, from append to the moment a downstream reader can act. Its *fix-ante ordering* decides the shape of the global order ahead of time and makes shards follow it, so a shard can usually predict where its records will land and deliver them speculatively; the application overlaps its work with the log's coordination and rolls back in the rare case the prediction was wrong. Its implementation is called Belfast ([SpecLog](https://www.usenix.org/conference/osdi25/presentation/bhat)).

WarpStream's Lightning Topics (February 2026) are "loosely based on" LazyLog: producers are acknowledged before sequencing and receive offset 0, which is why those topics give up idempotent producers and transactions ([WarpStream](https://www.warpstream.com/blog/the-art-of-being-lazy-log-lower-latency-and-higher-availability-with-delayed-sequencing); [[Diskless Streaming]]).

### Borges - A Shared Log on CXL Memory

---

*Borges puts the log on a CXL memory device shared by a small pod of hosts, so replication and ordering become loads and stores to shared memory instead of network messages.*

Borges (SOSP 2026; Chen, Xiang, Jia, Sun, Kim and Witchel) targets pods of about 8 to 16 hosts attached without switches to Samsung's CMM-H, a CXL Type-3 device with a 48 GB DRAM cache over NAND flash ([Borges](https://www.cs.utexas.edu/~witchel/pubs/chen26sosp-borges.pdf)). It follows Scalog's replicate-then-order shape:

- **Replication first.** Shard servers write records to a primary and a backup CXL device; each replicator publishes a local cut, and the sequencer commits the minimum, so only fully replicated records enter the committed prefix. The sequencer touches only metadata.
- **One writer per word.** Current CXL pods lack cross-host cache coherence, so every shared metadata word has exactly one writer, read by others with plain loads. There are no cross-host atomics on the fast path, and records are cache-line aligned to avoid false sharing. [[CXL Memory Pooling and Sharing]] and [[Partial Failure in Shared Memory]] cover why.
- **Double-buffered index.** The sequencer builds the next index privately and swaps it in with an RCU-style reader announcement, publishing each global cut together with its matching index.
- **Failures** are fail-stop and detected with leases. The sequencer is stateless and restarts from the last fully replicated cut; losing the backup device degrades service, losing the primary pauses commits.

Measured against the authors' CXL ports of Scalog and Boki on an emulated pod (eight VMs, one physical device split into two logical replicas):

| Workload | Borges | Scalog-CXL | Boki-CXL |
|---|---|---|---|
| Append throughput | 161,910 req/s | 74,960 req/s | 60,760 req/s |
| Append p50 / p99 | 157 µs / 184 µs | 406 µs / 529 µs | 403 µs / 511 µs |
| Retwis p50 / p99 | 0.81 ms / 1.7 ms | 4.6 ms / 23.9 ms | 18.1 ms / 70.7 ms |

Client-side Linux TCP/IP was about 60% of Borges's 175 µs append latency in one breakdown, so the network stack, not the log, is now the main cost ([Borges](https://www.cs.utexas.edu/~witchel/pubs/chen26sosp-borges.pdf)).

### The Designs Side by Side

---

*The systems differ mainly in where order is fixed and what has to agree when something fails.*

| System | Year | Position fixed | Ordering service | Reconfiguration | Headline number |
|---|---|---|---|---|---|
| CORFU | 2012 | Before write (token) | Sequencer (optional for safety) | Seal epoch, write new projection | ~200K appends/s |
| Tango | 2013 | Before write | CORFU sequencer with stream backpointers | As CORFU | 150K–200K tx/s |
| vCorfu | 2017 | Before write | Sequencer; per-object materialized streams | As CORFU | Reads beat Cassandra on read-heavy YCSB |
| Delos | 2019–20 | Depends on Loglet | Loglet (NativeLoglet in production) | Seal Loglet, conditional write to MetaStore | 1.8B tx/day across deployments |
| Scalog | 2020 | After replication (cuts) | Paxos group over cuts | Add or finalize shards independently | ~52M writes/s (emulated) |
| Boki | 2021 | After replication (cuts) | Metalog per physical log | Delos-style seal | ~1.2M appends/s per LogBook |
| LazyLog | 2024 | After ack | Background sequencing layer | View change: seal, flush, new view | 29 µs at 700K appends/s |
| SpecLog | 2025 | Predicted early, confirmed later | Fix-ante ordering | — | Lower end-to-end latency (see paper) |
| Borges | 2026 | After replication (cuts) | Stateless sequencer on CXL | Leases; sequencer restarts from last cut | 157 µs p50 append |
| Conflux | 2026 | At the sequencing layer (AtomicLog) | AtomicLog over a LogDrive | Quorum composition of LogDrives | 10x cheaper metadata than DynamoDB alone |

## ***Where It Is Now***
---
*As of December 2026, shared logs are less a research topic than an assumed building block: they sit under diskless Kafka, cloud metadata services, durable execution engines and now AI agents, while research has moved to latency, cloud storage as the log device, and CXL.*

- **Cloud storage as the log device.** Confluent's OSDI 2026 paper (Vickers, Bradstreet, Balakrishnan, Vanlightly and others) splits the Loglet further: a *LogDrive* gives durability on any cloud store and can be striped or quorum-composed, and an *AtomicLog* sequences on top. Their Conflux system runs in production as the metadata service for K2, Confluent's S3-based publish-subscribe system, over DynamoDB, S3 and S3 Express, and cut metadata cost 10x and overall cost 3x compared with using DynamoDB directly for their workloads ([OSDI 2026](https://www.usenix.org/conference/osdi26/presentation/vickers)).
- **Diskless Kafka is a shared log** with object storage as the storage units and a coordinator as the sequencer; Apache Kafka accepted KIP-1150 in March 2026, and WarpStream ships the lazy variant ([[Diskless Streaming]]).
- **Durable execution.** Restate's log, Bifrost, is "based on a mix of Delos (Virtual Consensus) and LogDevice" and is segmented as a virtual log ([Restate, Feb 2025](https://restate.dev/blog/the-anatomy-of-a-durable-execution-stack-from-first-principles/)); Boki's BokiFlow showed the same idea for serverless workflows in 2021. See [[Durable Execution]].
- **AI agents.** Meta's LogAct (arXiv, April 2026; Balakrishnan and colleagues) makes each agent a state machine over a shared "AgentBus": every intended action is appended before it runs, voters can block it, and the log doubles as write-ahead log and audit trail. A rule-based plus LLM voter stopped all unwanted actions in AgentDojo while restoring benign utility to 78.4% ([LogAct](https://arxiv.org/pdf/2604.07988)).
- **CXL.** Borges (SOSP 2026, September) shows a sub-200 µs p99 append on a shared CXL device, though on an emulated pod with modeled cross-host atomics ([Borges](https://www.cs.utexas.edu/~witchel/pubs/chen26sosp-borges.pdf)). MEGALON (OSDI 2026) also uses a shared log to keep index replicas in step over CXL ([[CXL Memory Pooling and Sharing]]).
- **Latency research continues** at UIUC: LazyLog (SOSP 2024) and SpecLog (OSDI 2025).
- **Long-lived production:** CorfuDB as VMware NSX's datastore ([Broadcom KB](https://knowledge.broadcom.com/external/article/378470)) and Delos in Meta's control plane.

## ***Trade-offs & Open Problems***
---
*A shared log moves complexity rather than removing it: ordering is centralized, replay becomes a cost every reader pays, and every application must be deterministic.*

| Choice | Gain | Cost |
|---|---|---|
| Order before write (CORFU) | Writer knows its slot; reads simple | Holes from crashed writers; sequencer on every write |
| Order by cuts (Scalog, Borges) | No holes; very high throughput | Latency floor of one cut interval plus a Paxos round |
| Order after ack (LazyLog) | Microsecond appends | Reads near the tail wait; no immediate position, so no idempotent producers in Lightning Topics |
| Speculative delivery (SpecLog) | Overlaps application work with ordering | Applications must handle rollback |
| Virtualized log (Delos) | Swap protocols live | An extra layer; the MetaStore is its own consensus system |
| One log for everything | Cross-object transactions with no 2PC | Global throughput cap; one log's outage is everyone's outage |

Open problems:

- **Playback cost.** Each reader replays what it subscribes to; Tango capped at one NIC, and vCorfu's materialized streams and Boki's auxiliary-data caches are workarounds rather than solutions. Checkpoints and `trim` are needed to bound recovery, which [[Checkpointing]] and [[Write-Ahead Logging]] discuss.
- **Determinism.** Every replica must apply entries identically. A non-deterministic `apply` (clock reads, hash-map iteration order, library upgrades rolled out unevenly) silently forks state; [[Drift Detection for Derived Data]] is one way to catch it.
- **Blast radius.** Sharing one log across services concentrates failures; Delos ran one log per deployment of 5 to 9 machines rather than one company-wide log.
- **Ordering service scaling.** Scalog's 52 million writes per second is emulated and stops at the Paxos layer; Borges's design stops at one pod per sequencer.
- **Remote reads in transactions.** Tango couldn't generate commit records that depended on objects a client didn't host, and needed decision records instead; cross-shard reads remain the awkward case.
- **Correctness evidence.** None of these systems has a public [[Isolation Testing|Jepsen-style]] analysis found by this note; their guarantees rest on the papers and production use. [[Formal Methods in Practice]] and [[Deterministic Simulation Testing]] are how newer log services are checked.
- **Hardware assumptions.** Borges's cross-host atomics are a performance model, not a real primitive, and the evaluation shares one physical device between two "replicas", so real multi-device pods are still to be measured.

## ***Resources***
---
*Read CORFU and Tango for the idea, Delos for production and virtualization, Scalog for scaling, then LazyLog, SpecLog and Borges for where latency work is going.*

**Papers**
- [CORFU: A Distributed Shared Log](https://web.eecs.umich.edu/~manosk/assets/papers/corfu.pdf): Balakrishnan, Malkhi, Prabhakaran, Wobber, Wei and Davis. First presented at NSDI 2012 ([NSDI page](https://usenix.org/conference/nsdi12/technical-sessions/presentation/balakrishnan)); [Colyer's summary](https://blog.acolyer.org/2017/05/02/corfu-a-distributed-shared-log/).
- [Tango: Distributed Data Structures over a Shared Log](https://www.cs.yale.edu/homes/mahesh/papers/tangososp.pdf): Balakrishnan et al., SOSP 2013.
- [vCorfu: A Cloud-Scale Object Store on a Shared Log](https://blog.acolyer.org/2017/05/03/vcorfu-a-cloud-scale-object-store-on-a-shared-log/): Wei et al., NSDI 2017 (Colyer's summary).
- [Virtual Consensus in Delos](https://www.usenix.org/conference/osdi20/presentation/balakrishnan): Balakrishnan, Flinn et al., OSDI 2020 ([PDF](https://files.usenix.org/s3fs-public/cdn/osdi20-balakrishnan.pdf)).
- [Scalog: Seamless Reconfiguration and Total Order in a Scalable Shared Log](https://www.usenix.org/conference/nsdi20/presentation/ding): Ding, Chu, Zhao, Li, Alvisi and van Renesse, NSDI 2020 ([PDF](https://files.usenix.org/s3fs-public/cdn/nsdi20-paper-ding.pdf)).
- [Boki: Stateful Serverless Computing with Shared Logs](https://par.nsf.gov/servlets/purl/10357172): Jia and Witchel, SOSP 2021.
- [LazyLog: A New Shared Log Abstraction for Low-Latency Applications](https://par.nsf.gov/servlets/purl/10557948): Luo, Bhat, Hu, Alagappan and Ganesan, SOSP 2024.
- [Low End-to-End Latency atop a Speculative Shared Log with Fix-Ante Ordering](https://www.usenix.org/conference/osdi25/presentation/bhat): Bhat et al., OSDI 2025.
- [The LogDrive: Composable Durability for Cloud-Based Shared Logs](https://www.usenix.org/conference/osdi26/presentation/vickers): Vickers et al. (Confluent), OSDI 2026.
- [Borges: A Low-Latency Distributed Shared Log on a CXL Memory/SSD Hybrid](https://www.cs.utexas.edu/~witchel/pubs/chen26sosp-borges.pdf): Chen et al., SOSP 2026.
- [LogAct: Enabling Agentic Reliability via Shared Logs](https://arxiv.org/pdf/2604.07988): Balakrishnan et al. (Meta), arXiv, Apr 2026.

**Analysis**
- [An Introduction to Virtual Consensus in Delos](https://jack-vanlightly.com/blog/2025/2/5/an-introduction-to-virtual-consensus-in-delos): Jack Vanlightly, Feb 2025.
- [Log-structured protocols in Delos (SOSP 21)](https://muratbuffalo.blogspot.com/2021/10/log-structured-protocols-in-delos-sosp21.html): Murat Demirbas, Oct 2021.

**From the builders**
- [The anatomy of a durable execution stack from first principles](https://restate.dev/blog/the-anatomy-of-a-durable-execution-stack-from-first-principles/): Restate, Feb 2025. Bifrost as a virtual log.
- [The Art of Being Lazy(Log)](https://www.warpstream.com/blog/the-art-of-being-lazy-log-lower-latency-and-higher-availability-with-delayed-sequencing): WarpStream, Feb 2026.
- [Troubleshooting NSX Datastore (CorfuDB) Issues](https://knowledge.broadcom.com/external/article/378470): Broadcom knowledge base.

## ***Related Notes***
---
*Shared logs sit between consensus (which they hide) and the databases, queues and streams built on top of them.*

- [[Logs and Streaming]] — Kafka's partitioned log, the per-topic cousin of a shared log.
- [[Diskless Streaming]] — Shared logs rebuilt on object storage, and when offsets are assigned there.
- [[Scaling Replicated State Machines]] — Separating data from order inside one consensus group.
- [[Replication]] — Chain and primary-backup replication used inside log shards.
- [[Paxos]] — The ordering layer in Scalog and the MetaStore in Delos.
- [[Raft]] — The per-service log a shared log replaces.
- [[Reconfiguration]] — Sealing and epoch changes in general.
- [[Leases and Fencing]] — Fencing old configurations; Borges's lease-based failure detection.
- [[Coordination Services]] — ZooKeeper as Delos's first Loglet, and ZooKeeper clones built on shared logs.
- [[Cluster Metadata and Routing]] — Metadata logs as the control plane of larger systems.
- [[Disaggregated Systems]] — The same split of a small ordering tier over a big storage tier.
- [[Distributed Transactions]] — What Tango's log-ordered transactions avoid.
- [[Deterministic Transactions]] — Agreeing on order first, then executing deterministically.
- [[Shared Sequencers]] — The same pattern across blockchain rollups: one BFT-ordered log of bytes, each rollup executing its own namespace.
- [[Materialized Views and Derived Data]] — State derived by replaying a log.
- [[Databases on Object Storage]] — Sequencer-based commit designs on S3.
- [[Object Storage]] — The storage device under Conflux and diskless logs.
- [[CXL Memory Pooling and Sharing]] — The hardware under Borges and MEGALON.
- [[Partial Failure in Shared Memory]] — Why Borges uses one writer per word.
- [[Checkpointing]] — Bounding replay with snapshots and trims.
- [[Write-Ahead Logging]] — The single-node ancestor of the idea.
- [[Durable Execution]] — Planned: Restate, Temporal and workflows on logs.
- [[Event Sourcing and CQRS]] — Planned: the application pattern a shared log serves.
