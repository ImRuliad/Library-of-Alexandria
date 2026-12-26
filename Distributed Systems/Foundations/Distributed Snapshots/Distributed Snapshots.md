---
aliases:
  - Chandy-Lamport
  - Global Snapshot
  - Consistent Cut
tags:
  - distributed-systems
  - foundations
  - snapshots
  - consistent-cuts
  - chandy-lamport
  - checkpointing
  - stream-processing
status: draft
sources:
  - https://www.cs.princeton.edu/courses/archive/fall17/cos418/papers/chandy_lamport.pdf
  - https://pages.cs.wisc.edu/~remzi/Classes/739/Papers/BM93.pdf
  - https://pages.cs.wisc.edu/~remzi/Classes/739/Fall2018/Papers/mattern89.pdf
  - https://www.cs.mcgill.ca/~carl/distsnapmat.pdf
  - https://www.cs.mcgill.ca/~carl/distsnaply.pdf
  - https://arxiv.org/pdf/1601.08039
  - https://cs.cornell.edu/courses/cs717/2001fa/papers/alvisi-survey.pdf
  - https://arxiv.org/abs/1506.08603
  - https://www.vldb.org/pvldb/vol10/p1718-carbone.pdf
  - https://flink.apache.org/2020/10/15/from-aligned-to-unaligned-checkpoints-part-1-checkpoints-alignment-and-backpressure/
  - https://nightlies.apache.org/flink/flink-docs-master/docs/ops/state/checkpointing_under_backpressure
  - https://flink.apache.org/2026/06/25/apache-flink-2.3.0-release-announcement/
  - https://arxiv.org/html/2403.13629v1
  - https://homes.cs.washington.edu/~drkp/papers/beaver-osdi24.pdf
  - https://arxiv.org/abs/2510.06404
  - https://arxiv.org/html/2312.06893v4
  - https://risingwavelabs.github.io/risingwave/design/checkpoint.html
  - https://aws.amazon.com/blogs/storage/taking-crash-consistent-snapshots-across-multiple-amazon-ebs-volumes-on-an-amazon-ec2-instance
  - https://docs.cockroachlabs.com/docs/v26.3/backup
created: 2026-12-10
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Global States and Cuts|Global States and Cuts]]
    - [[#What a Snapshot Guarantees|What a Snapshot Guarantees]]
    - [[#The Lattice of Consistent States|The Lattice of Consistent States]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Chandy-Lamport Step by Step|Chandy-Lamport Step by Step]]
    - [[#Without FIFO Channels: Coloring and Counters|Without FIFO Channels: Coloring and Counters]]
    - [[#Many Initiators, Many Snapshots|Many Initiators, Many Snapshots]]
    - [[#Snapshots of Dataflows: Barriers, Alignment and Unaligned|Snapshots of Dataflows: Barriers, Alignment and Unaligned]]
    - [[#Snapshots by Timestamp|Snapshots by Timestamp]]
    - [[#Where Snapshots Are Used|Where Snapshots Are Used]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A distributed snapshot records a global state (every process's state plus the messages in flight) without stopping the system and without a shared clock. The result may never have existed at one instant, but it is a state the run could have passed through, which is all that recovery and detection need.*

- **The rule.** A set of local states is a *consistent cut* if no message is recorded as received but not as sent. Messages recorded as sent but not received must be captured as *channel state*. [[Checkpointing]] has the orphan-message example.
- **Chandy-Lamport (1985).** Over reliable FIFO channels, the initiator records its state and sends a *marker* on every outgoing channel; a process records its state on the first marker it sees, and records each incoming channel as the messages that arrive between its own recording and that channel's marker ([Chandy and Lamport, ACM TOCS 1985](https://www.cs.princeton.edu/courses/archive/fall17/cos418/papers/chandy_lamport.pdf)). Cost: one marker per channel; nothing pauses.
- **The guarantee.** The recorded state is reachable from the state when the snapshot began, and the state when it ended is reachable from it. So a *stable* property (termination, deadlock, garbage) true in the snapshot is true at the end, and false in the snapshot means it was false at the start.
- **Descendants.** Lai-Yang and Mattern drop the FIFO requirement by coloring messages; vector clocks characterize consistent cuts exactly; Babaoglu and Marzullo turn snapshots into global predicate detection (*Possibly* and *Definitely*).
- **In production.** Flink's asynchronous barrier snapshotting is Chandy-Lamport with *alignment*: on acyclic graphs, an operator waits for the barrier on every input, so no channel state needs saving ([Carbone et al., 2015](https://arxiv.org/abs/1506.08603)). Under backpressure that wait is the problem, so *unaligned* checkpoints (Flink 1.11) save in-flight buffers again. MVCC databases take snapshots by *timestamp* instead of markers.
- **Now (Dec 2026).** Flink 2.3 (June 2026) lets checkpoints complete while a job is still recovering from an unaligned checkpoint; CheckMate (2024) found uncoordinated checkpointing beats Flink-style coordinated checkpointing on skewed workloads; Beaver (OSDI 2024) takes causally consistent *partial* snapshots of cloud services.

## ***The Problem***
---
*You want one picture of a system made of many machines, but you can't stop them all, they share no clock, and messages are always in the air. Each machine photographing itself "at noon" by its own clock gives a picture that may be impossible.*

Chandy and Lamport open with an image: a group of photographers trying to photograph a sky full of migrating birds, too big for one camera, by taking many pictures that must fit together, without disturbing the birds ([Chandy and Lamport, 1985](https://www.cs.princeton.edu/courses/archive/fall17/cos418/papers/chandy_lamport.pdf)).

*Worked example: why "everyone record at noon" fails.* Three bank branches hold A = \$100, B = \$50, C = \$30; total \$180, and money is only moved, never created. At 11:59:59.998 by a correct clock, A sends \$20 to B (A = \$80); B receives it at 12:00:00.001 (B = \$70). Each branch records its balance when its local clock reads 12:00:00.000, but A's clock runs 5 ms slow and B's is correct. A records at real time 12:00:00.005, after the send: \$80. B records at 12:00:00.000, before the receipt: \$50. Nobody recorded the \$20 in flight. The snapshot totals \$160: money vanished. Make A's clock 5 ms *fast* instead and B's slow, and A records \$100 (before sending) while B records \$70 (after receiving): \$200, money created. The first error is a message missing from the channel state; the second is an *orphan* (received in the snapshot, not sent in it). Synchronized clocks shrink the window but cannot close it ([[Clock Synchronization]]); [[#Snapshots by Timestamp|timestamps that respect causality]] can.

What people need snapshots for:

| Use | Why a snapshot | Note |
|---|---|---|
| Recovery | Restart every process from a state the system could have been in | [[Checkpointing]], [[Stream Processing]] |
| Detecting stable properties | Termination, deadlock, unreachable garbage: once true, stay true | [[#What a Snapshot Guarantees|below]] |
| Debugging and monitoring | Ask "was there a moment when two nodes both held the lock?" | [[#The Lattice of Consistent States|below]] |
| Backups across shards | A restore must not show a transfer half applied | [[#Snapshots by Timestamp|below]], [[Database Branching and Zero-Copy Clones]] |

## ***Foundations***
---
*Three ideas: a global state is process states plus channel states; a snapshot is good if its cut is consistent; and a consistent snapshot is a state the run could have passed through, which is enough to answer questions about stable properties.*

### Global States and Cuts

*Draw each process's timeline left to right and a line across all of them: that line is a cut. It is consistent if no message arrow crosses it backwards.*

A **cut** $C$ picks, for each process $p_i$, a prefix of its events, ending at a local state $c_i$. A **global state** is the cut's local states plus, for every channel, the messages sent before the cut and received after it. The cut is **consistent** when it is closed under happens-before ([[Time and Clocks]]): if an event is in the cut, every event that happened before it is too. For messages:

$$
C \text{ is consistent} \iff \forall m:\ \mathrm{recv}(m) \in C \Rightarrow \mathrm{send}(m) \in C
$$

*In plain English:* the picture may show a letter still in the post (sent, not received), but never a letter delivered that nobody sent. The first kind becomes channel state; the second, an orphan, makes the state impossible.

**Vector clocks make the test mechanical.** With vector timestamps $V(e)$, where $V(e)[i]$ counts the events of $p_i$ that happened before or at $e$ ([[Time and Clocks#Vector Clocks|Vector Clocks]]), Mattern showed a cut is consistent exactly when no process's cut state "knows" more of $p_i$'s history than $p_i$'s own cut state. His Theorem 6 says it as: the cut's time (the componentwise maximum of the cut states' vectors) equals the vector of each process's own entry; the inequality below is the same condition ([Mattern, 1989](https://pages.cs.wisc.edu/~remzi/Classes/739/Fall2018/Papers/mattern89.pdf)):

$$
C = (c_1, \dots, c_n) \text{ is consistent} \iff \forall i, j:\ V(c_j)[i] \le V(c_i)[i]
$$

*Worked example.* Two processes. $p_1$ does event $a$ ($V = [1,0]$) then sends $m$ ($V = [2,0]$). $p_2$ receives $m$ ($V = [2,1]$). Cut $\{c_1 = a, c_2 = \mathrm{recv}(m)\}$: $V(c_2)[1] = 2 > V(c_1)[1] = 1$, so $p_2$ knows of $p_1$'s second event, which $p_1$'s cut state does not include: inconsistent (the orphan). Cut $\{c_1 = \mathrm{send}(m), c_2 = \text{before recv}\}$ with $V(c_2) = [0,0]$: $0 \le 2$ and $0 \le 0$, consistent, with $m$ as channel state.

### What a Snapshot Guarantees

*A snapshot algorithm cannot promise the recorded state ever existed at one real instant. It promises something weaker and just as useful: the state lies on some possible run between the start and the end of the snapshot.*

Let $S_\iota$ be the global state when the algorithm starts, $S_\phi$ the state when it finishes, and $S^*$ the recorded state. Chandy and Lamport prove ([1985](https://www.cs.princeton.edu/courses/archive/fall17/cos418/papers/chandy_lamport.pdf)):

$$
S^* \text{ is reachable from } S_\iota, \quad\text{and}\quad S_\phi \text{ is reachable from } S^*
$$

*In plain English:* you can reorder the events that actually happened, keeping each process's order and each message after its send, so that the run passes through exactly $S^*$. The real run and the reordered run look the same to every process.

**Why that is enough for stable properties.** A predicate $y$ is *stable* if once true it stays true (the computation has terminated; these processes are deadlocked; this object is unreachable). Then:

- $y(S^*)$ true $\Rightarrow$ $y(S_\phi)$ true: if the snapshot shows termination, the system has terminated.
- $y(S^*)$ false $\Rightarrow$ $y(S_\iota)$ false: if the snapshot shows no termination, the system had not terminated when the snapshot began.

So repeating snapshots detects a stable property eventually, and never falsely. For recovery the same theorem says that restarting from $S^*$ is restarting from a state some legal run reaches, so no process can tell the difference.

### The Lattice of Consistent States

*For properties that are not stable ("did two nodes ever both think they were leader?"), one snapshot can miss the moment. You need every consistent cut, and they form a lattice you can search.*

The set of consistent cuts of a run, ordered by inclusion, forms a lattice: its bottom is the initial state, its top the final state, and each path from bottom to top is one way of ordering the concurrent events ([Babaoglu and Marzullo, 1993](https://pages.cs.wisc.edu/~remzi/Classes/739/Papers/BM93.pdf)). Two questions about a non-stable predicate $\Phi$ follow:

| Question | Meaning | Use |
|---|---|---|
| **Possibly**($\Phi$) | Some path through the lattice passes a state where $\Phi$ holds | Safety bugs: if two leaders were *possible*, the protocol is wrong even if this run got lucky |
| **Definitely**($\Phi$) | Every path passes such a state | "Did the system certainly reach this checkpoint?" |

The lattice can be exponential in the number of processes, which is why predicate detection research focuses on restricted predicate classes, and why practical tools instead record traces and check them offline ([[Isolation Testing]], [[Formal Methods in Practice]]).

## ***How We Got Here***
---
*The core algorithm is from 1985 and hasn't changed; forty years of work relaxed its assumptions (FIFO, single initiator), connected it to vector time, and finally made it cheap enough to run every few seconds on production dataflows.*

```mermaid
timeline
    title Distributed snapshots
    1978 : Lamport - happens-before and logical clocks
    1985 : Chandy-Lamport distributed snapshots
    1986 : Spezialetti-Kearns concurrent initiators
    1987 : Lai-Yang snapshots without FIFO
    1989 : Mattern - vector time and consistent cuts
    1993 : Mattern - counter-based snapshots and GVT : Babaoglu-Marzullo consistent global states
    2002 : Rollback-recovery survey (Elnozahy et al.)
    2015 : Asynchronous barrier snapshotting (Flink)
    2020 : Flink 1.11 unaligned checkpoints
    2024 : CheckMate protocol comparison : Beaver partial snapshots
    2026 : Flink 2.3 checkpoints during unaligned recovery
```

**The original (1985).** Chandy and Lamport needed a way to detect stable properties in a system with no global clock. Their algorithm assumes reliable, FIFO channels and a strongly connected graph so markers reach everyone; it "can be superimposed on" the computation without changing it ([1985](https://www.cs.princeton.edu/courses/archive/fall17/cos418/papers/chandy_lamport.pdf)).

**Relaxing assumptions (1986 to 1993).** Several processes may start snapshots at once (Spezialetti and Kearns optimized that case); channels may reorder (Lai and Yang piggyback a one-bit color on every message; Mattern replaces message logs with counters) ([Lai and Yang, 1987](https://www.cs.mcgill.ca/~carl/distsnaply.pdf); [Mattern, 1993](https://www.cs.mcgill.ca/~carl/distsnapmat.pdf); [Srivatsa, 2018](https://arxiv.org/pdf/1601.08039)). Mattern's vector time gave the clean characterization of consistent cuts above ([Mattern, 1989](https://pages.cs.wisc.edu/~remzi/Classes/739/Fall2018/Papers/mattern89.pdf)), and his 1993 paper used two cuts to compute *global virtual time* in optimistic parallel simulation.

**From theory to recovery (1990s to 2002).** Checkpointing protocols split into coordinated (snapshot-based), uncoordinated and communication-induced families, plus message logging; the rollback-recovery survey concluded coordinated checkpointing wins on balance ([Elnozahy et al., 2002](https://cs.cornell.edu/courses/cs717/2001fa/papers/alvisi-survey.pdf)). That story is in [[Checkpointing]].

**Dataflows (2015 onward).** The Flink team observed that dataflow graphs are mostly acyclic and that sources are replayable logs, and turned Chandy-Lamport into *asynchronous barrier snapshotting* ([Carbone et al., 2015](https://arxiv.org/abs/1506.08603); [Carbone et al., PVLDB 2017](https://www.vldb.org/pvldb/vol10/p1718-carbone.pdf)). Big state and backpressure then forced the return of channel-state recording in unaligned checkpoints ([Flink blog, 2020](https://flink.apache.org/2020/10/15/from-aligned-to-unaligned-checkpoints-part-1-checkpoints-alignment-and-backpressure/)).

## ***How It Works***
---
*First the classic algorithm with a full worked trace, then the variants that drop its assumptions, then the two forms that run in production today: barrier snapshots in dataflows and timestamp snapshots in databases.*

### Chandy-Lamport Step by Step

*Two rules, one marker per channel. Markers separate "before the snapshot" from "after" on each channel, the way a FIFO channel keeps order.*

**Assumptions:** processes connected by directed, reliable, FIFO channels; the graph is strongly connected; any process may start. **Rules** ([Chandy and Lamport, 1985](https://www.cs.princeton.edu/courses/archive/fall17/cos418/papers/chandy_lamport.pdf)):

1. **Marker sending rule (process $p$).** $p$ records its state; then, for each outgoing channel $c$, $p$ sends one marker along $c$ after recording and "before p sends further messages along c".
2. **Marker receiving rule (process $q$, marker on channel $c$).** If $q$ has not recorded its state: record it, record $c$'s state as empty, and follow the sending rule. Otherwise: record $c$'s state as the messages received on $c$ after $q$ recorded its state and before this marker.

A process is done when it has received a marker on every incoming channel. The recorded pieces are then gathered (each process can send its piece to the initiator, or flood it). The cost is one marker per channel per snapshot, plus buffering of channel state; no process ever blocks.

*Worked example (three branches, all channels FIFO).* Start: A = \$100, B = \$50, C = \$30; total \$180.

| Step | Event | Recorded so far |
|---|---|---|
| 1 | A sends \$20 to B (A = 80); message $m_1$ on A→B | |
| 2 | A starts: records A = 80; sends markers on A→B (behind $m_1$) and A→C | A = 80 |
| 3 | B sends \$10 to C (B = 40); message $m_2$ on B→C | |
| 4 | C gets A's marker: records C = 30, A→C = empty; sends markers on C→A, C→B | C = 30 |
| 5 | C receives $m_2$ (C = 40). C has recorded, no marker yet on B→C: **$m_2$ goes into B→C's state** | B→C = [\$10] |
| 6 | B receives $m_1$ (B = 60). B has not recorded: an ordinary receive | |
| 7 | B gets A's marker: records B = 60, A→B = empty; sends markers on B→A, B→C | B = 60 |
| 8 | B gets C's marker: C→B = empty. C gets B's marker: B→C closes as [\$10]. A gets markers from B and C: B→A, C→A empty | done |

Snapshot: A = 80, B = 60, C = 30, \$10 in transit on B→C. Total **\$180**: nothing lost or duplicated. Yet the real run never had this state at any instant: when B reached \$60 (step 6), C already had \$40 (step 5). The snapshot corresponds to the reordered run in which C received $m_2$ after B received $m_1$, which every process would find indistinguishable from the real one. That is the reachability guarantee at work.

```mermaid
sequenceDiagram
    participant A
    participant B
    participant C
    A->>B: m1 ($20)
    Note over A: record A=80
    A->>B: marker
    A->>C: marker
    B->>C: m2 ($10)
    Note over C: first marker: record C=30
    C->>A: marker
    C->>B: marker
    Note over C: m2 arrives after recording, recorded as B→C state
    Note over B: m1 arrives (B=60), then marker: record B=60
    B->>A: marker
    B->>C: marker
    Note over C: marker on B→C closes channel state [$10]
```

The diagram shows send order; arrival order is as in the table.

**Why FIFO matters.** The marker on channel $c$ is the line between messages that belong to the snapshot and messages that don't. If $m_1$ could overtake the marker on A→B, B would record \$70 after the marker arrived... or record \$50 and then receive \$20 that A's state says was sent before the snapshot but no channel state includes: \$20 lost.

### Without FIFO Channels: Coloring and Counters

*If channels can reorder, a marker no longer separates before from after. The fix is to put the separation on every message instead: each message carries whether its sender had recorded yet.*

**Lai-Yang (1987).** Every process starts *white* and turns *red* when it records its state; every message carries its sender's color ([Lai and Yang, 1987](https://www.cs.mcgill.ca/~carl/distsnaply.pdf)).

- A white process that receives a red message must record its state *before* processing it (otherwise the message would be an orphan).
- A channel's state is the white messages sent on it that the receiver gets after turning red.
- To compute that, each process keeps a history of messages sent and received, which is the algorithm's main cost; no markers are needed for correctness.

**Mattern (1993)** replaces histories with counters. "The messages in transit are precisely the white messages which are received by red processes", so a red process forwards a copy of each white message it receives to the initiator; counters of white messages sent and received tell the initiator how many are still in transit, and it treats the end of the snapshot as a termination-detection problem ([Mattern, 1993](https://www.cs.mcgill.ca/~carl/distsnapmat.pdf)). Three colors used in a cycle let snapshots repeat. The same paper approximates *global virtual time*, the minimum timestamp among unprocessed and in-flight events in an optimistic simulation, below which no rollback can reach: "use two cuts and to make sure that no messages cross both cuts", then take the minimum of the local clocks and of the messages sent between them.

| Algorithm | Channels | Control messages | Extra cost |
|---|---|---|---|
| Chandy-Lamport | FIFO | One marker per channel | Buffer channel state |
| Lai-Yang | Non-FIFO | None required | One color bit per message; message histories |
| Mattern | Non-FIFO | Counters, termination detection | One bit per message; counters |

(Channel and control-message columns per [Srivatsa's 2018 comparison](https://arxiv.org/pdf/1601.08039) and the original papers.)

### Many Initiators, Many Snapshots

*Real systems take snapshots repeatedly and sometimes from several places at once. Markers need IDs, and concurrent snapshots need to be merged or kept apart.*

- **Snapshot IDs.** A system that snapshots periodically tags each marker with a sequence number, so marker 7 and marker 8 can be in flight on the same channel. Flink's checkpoint barriers carry the checkpoint ID for exactly this reason ([[Stream Processing#Checkpoints: Aligned and Unaligned|Stream Processing]]).
- **Concurrent initiators.** If several processes start at once, a naive system runs several independent snapshots. Spezialetti and Kearns (1986) optimized that case and the distribution of the recorded result, still on FIFO channels ([Srivatsa, 2018](https://arxiv.org/pdf/1601.08039)).
- **A coordinator.** Production systems usually avoid the problem: one coordinator (Flink's JobManager, a training job's rank 0) starts every snapshot and collects every acknowledgement.

### Snapshots of Dataflows: Barriers, Alignment and Unaligned

*Stream processors run Chandy-Lamport every few seconds on graphs with thousands of tasks. They cut its cost by exploiting acyclic graphs and replayable sources, then partly undid that when backpressure made the shortcut too slow.*

In a dataflow, a "process" is an operator task and a "channel" is a network buffer between tasks. The sources are replayable logs ([[Logs and Streaming]]), so the snapshot records source offsets, and recovery rewinds them.

| | **Chandy-Lamport** | **Aligned barriers (ABS)** | **Unaligned checkpoints** |
|---|---|---|---|
| Marker on channel | Never overtakes data | Never overtakes data | Overtakes buffered data |
| When a task records | On first marker | After the barrier has arrived on **all** inputs (alignment); inputs that delivered it are paused | On first barrier, at once |
| Channel state saved | Messages arriving between record and marker | **None** on acyclic graphs; a log of records on back edges in cycles | The in-flight buffers the barrier overtook |
| Effect of backpressure | Channel state grows | Checkpoint waits behind queued data | Checkpoint time independent of throughput; checkpoint size grows |
| Source | [Chandy and Lamport](https://www.cs.princeton.edu/courses/archive/fall17/cos418/papers/chandy_lamport.pdf) | [Carbone et al., 2015](https://arxiv.org/abs/1506.08603) | [Flink docs](https://nightlies.apache.org/flink/flink-docs-master/docs/ops/state/checkpointing_under_backpressure) |

**Why alignment removes channel state.** If an operator does not process anything that arrived after the barrier on input 1 until the barrier has arrived on input 2 as well, then at the moment it records, every pre-barrier record has been processed and no post-barrier record has. The cut runs exactly through the barriers, and no message crosses it, so the channel state is empty by construction. ABS "persists only operator state on acyclic execution topologies" and keeps "a minimal record log" for cycles ([Carbone et al., 2015](https://arxiv.org/abs/1506.08603)). The 2017 paper adds that alignment is local and "doesn't halt global progress" ([Carbone et al., 2017](https://www.vldb.org/pvldb/vol10/p1718-carbone.pdf)).

*Worked example (alignment cost).* A join task reads input 1 at 10,000 records/s and input 2, backpressured, at 1,000 records/s with 50,000 records queued ahead of barrier 7. Barrier 7 reaches input 1 first; input 1 is paused. Barrier 7 on input 2 arrives only after its 50,000 queued records drain: about 50 s, during which input 1 is stalled and its own upstream backs up. With an unaligned checkpoint, the task records at the first barrier and saves the 50,000 queued records (and any output buffers the barrier skipped) as channel state; the checkpoint completes in the time it takes to write them. (Numbers are our illustration; the mechanism is from the [Flink blog](https://flink.apache.org/2020/10/15/from-aligned-to-unaligned-checkpoints-part-1-checkpoints-alignment-and-backpressure/).)

So unaligned checkpoints are Chandy-Lamport's channel state brought back, with one twist: the barrier *overtakes* queued data, so the saved channel state is data sent *before* the cut that is still queued, captured at once from buffers rather than collected as it arrives. "Relaxed" ABS without alignment gives at-least-once instead, because post-barrier records leak into the snapshot and are replayed ([Carbone et al., 2017](https://www.vldb.org/pvldb/vol10/p1718-carbone.pdf)).

**Exactly-once to the outside** still needs replayable sources and idempotent or two-phase-commit sinks that commit when a snapshot completes; the snapshot is the commit point ([[Stream Processing#End-to-End Exactly-Once|End-to-End Exactly-Once]], [[Distributed Transactions]]).

### Snapshots by Timestamp

*If every event carries a timestamp that respects causality, "everything at or before time $T$" is a consistent cut by definition. Databases with MVCC take snapshots this way, with no markers at all.*

With Lamport clocks, if $\mathrm{recv}(m)$ has timestamp $\le T$ then $\mathrm{send}(m)$ has a smaller timestamp, so the cut "all events with timestamp $\le T$" can contain no orphan ([[Time and Clocks]]). The noon example failed because physical clocks do not respect causality; hybrid logical clocks and TrueTime-style bounded clocks do, which is why MVCC databases can read "as of $T$" across every shard ([[MVCC and Version Garbage Collection]], [[Distributed Transactions]]).

- **Backups.** CockroachDB's `BACKUP ... AS OF SYSTEM TIME` reads every range at one MVCC timestamp, so the backup is "consistent as of a given timestamp" across the cluster. Writes don't pause; the docs say foreground traffic continues "almost unaffected", though a contending transaction can be pushed to a later timestamp and retry ([CockroachDB docs](https://docs.cockroachlabs.com/docs/v26.3/backup)).
- **Branches and clones** take the same kind of cut at the storage layer ([[Database Branching and Zero-Copy Clones]]).
- **Storage volumes.** Below the database, AWS's multi-volume EBS snapshots give a crash-consistent point in time across all volumes of an instance ([AWS Storage Blog](https://aws.amazon.com/blogs/storage/taking-crash-consistent-snapshots-across-multiple-amazon-ebs-volumes-on-an-amazon-ec2-instance)). Crash-consistent means it looks like a power cut: whatever was not flushed is lost, and the application must recover as after a crash ([[Write-Ahead Logging]]).

The price of the timestamp approach is that the data must be versioned (old versions kept until the snapshot is done, which holds back [[MVCC and Version Garbage Collection|garbage collection]]) and the clocks must respect causality. The price of the marker approach is control messages and channel state.

### Where Snapshots Are Used

*Most uses are one of two things: restart from the snapshot, or evaluate a predicate on it.*

| Use | What is snapshotted | Algorithm in practice | Note |
|---|---|---|---|
| Stream processing recovery | Operator state, source offsets, maybe in-flight buffers | ABS barriers; unaligned | [[Stream Processing]] |
| Training checkpoints | Model and optimizer shards at a step boundary | Coordinated, at a collective barrier | [[Checkpointing]] |
| Termination and deadlock detection | Process states and channels | Chandy-Lamport family | This note |
| Optimistic simulation (GVT) | Minimum unprocessed timestamp | Mattern's counters | This note |
| Database backups and clones | All rows as of $T$ | MVCC timestamp | [[Database Branching and Zero-Copy Clones]] |
| Raft log compaction | One replica's state machine | Local snapshot (no cut needed) | [[Raft]] |
| Debugging distributed services | A causally consistent slice of state | Partial snapshots (Beaver) | [[#Where It Is Now|Where It Is Now]] |

## ***Where It Is Now***
---
*As of December 2026 the algorithm is settled; the work is on making snapshots cheaper under backpressure and recovery, choosing among protocol families with evidence, and snapshotting systems that were never designed for it.*

- **Flink 2.3 (June 25, 2026): checkpoints during recovery (FLIP-547).** Before, after restoring from an unaligned checkpoint a job "could only be triggered after all restored channel state had been fully consumed"; with large in-flight state "no new checkpoint could complete for hours", and a restart in that window redid the whole recovery. Two options (both off by default) now let checkpoints complete during recovery, and "Exactly-once semantics are unchanged" ([Flink 2.3 announcement](https://flink.apache.org/2026/06/25/apache-flink-2.3.0-release-announcement/)).
- **CheckMate (2024).** George Siachamis and colleagues at TU Delft implemented coordinated, uncoordinated and communication-induced checkpointing in one streaming system and compared them under the same workloads ([arXiv 2403.13629](https://arxiv.org/html/2403.13629v1); [code](https://github.com/delftdata/checkmate)). Coordinated checkpointing did best with uniform load, uncoordinated was competitive there and beat it under skew, and the authors argue research should go into uncoordinated protocols because they cope with skew and support cyclic queries. Practice has not followed yet: every major engine still coordinates.
- **Beaver (OSDI 2024).** Classic protocols assume every process can be instrumented and cut off from outside traffic, which is not true of a cloud service. Beaver, "the first practical partial snapshot protocol", takes a causally consistent snapshot of just part of a system while external traffic keeps flowing, using the cloud's software load balancers as the point where outside messages enter, with almost no overhead on user traffic ([Yu et al., OSDI 2024](https://homes.cs.washington.edu/~drkp/papers/beaver-osdi24.pdf); Penn, SJTU, Princeton, Microsoft and UW).
- **Styx.** A TU Delft runtime that runs serializable transactions across stateful functions on a dataflow. It takes no barriers: transactions run in deterministic epochs, and the end of an epoch is already a consistent cut, so Styx snapshots there, asynchronously and incrementally (state deltas to S3 or MinIO, plus input offsets and sequencer counters). Recovery reloads the snapshot, rewinds the input log and replays, and determinism reproduces the same transactions ([Psarakis et al., arXiv 2312.06893](https://arxiv.org/html/2312.06893v4)).
- **Eventually consistent databases.** Ravishankar, Kulkarni and Vaidya (2025, revised May 2026) argue that classic snapshots of fully replicated, eventually consistent stores either cost too much or capture dirty writes from unfinished transactions. They define a size-minimal *transaction-consistent* snapshot and give MuFASA, a fully asynchronous algorithm with $O(n)$ extra messages and one counter on existing messages, which yields strongly consistent snapshots of a weakly consistent run for diagnosing anomalies ([arXiv 2510.06404](https://arxiv.org/abs/2510.06404)).
- **Streaming databases.** RisingWave's design doc says it uses Chandy-Lamport: sources emit barriers every `barrier_interval_ms`, fan-in operators forward a barrier only once it has arrived on every input, each node flushes that epoch's changes, and the meta service then commits them to shared storage. "The snapshot to be read is actually the latest completed checkpoint", so the checkpoint doubles as the version that reads see ([RisingWave design doc](https://risingwavelabs.github.io/risingwave/design/checkpoint.html)).

## ***Trade-offs & Open Problems***
---
*Every snapshot design trades who waits, what is stored and what must be true of the system (FIFO channels, replayable inputs, versioned data, causal clocks).*

| Choice | You gain | You pay |
|---|---|---|
| Markers (Chandy-Lamport) | No pause, no clocks | FIFO channels; channel state to buffer; one marker per channel |
| Coloring (Lai-Yang, Mattern) | Works on non-FIFO channels | A bit on every message; histories or counters |
| Aligned barriers | Small snapshots, no channel state (acyclic) | Stalls under backpressure; checkpoint time tied to throughput |
| Unaligned barriers | Bounded checkpoint time | Bigger snapshots; slower recovery; watermark quirks |
| Timestamp cut (MVCC) | No control messages; any past $T$ readable | Versioned storage; causal clocks; GC held back |
| Crash-consistent storage snapshot | Works for any application | Application must survive a simulated crash |
| Coordinated (one cut) | Simple recovery, no domino effect | Everyone rolls back together |

**Open problems:**

- **Snapshot cost at scale.** One marker per channel is $O(n^2)$ on an all-to-all shuffle with $n$ tasks; dataflow engines with thousands of tasks pay it every checkpoint.
- **Recovery is the slow part.** Unaligned checkpoints shift work from taking a snapshot to restoring it; FLIP-547 is a first fix for jobs stuck replaying channel state.
- **Side effects.** A snapshot can roll internal state back; it cannot unsend an email. The output-commit problem ([[Checkpointing]], [[Reliability Patterns]]) is not solved by snapshots.
- **Systems not built for it.** Microservices with their own databases have no common marker path or timestamp; partial and causal snapshots are research.
- **Non-stable predicates.** Possibly/Definitely detection is exponential in general; production debugging relies on traces and model checking instead.

## ***Resources***
---
*The 1985 paper is short and readable; read it first, then the 1993 survey chapter for the theory and the Flink papers for practice.*

**Foundational papers**
- [Distributed Snapshots: Determining Global States of Distributed Systems](https://www.cs.princeton.edu/courses/archive/fall17/cos418/papers/chandy_lamport.pdf): Chandy and Lamport, ACM TOCS 1985.
- [On Distributed Snapshots](https://www.cs.mcgill.ca/~carl/distsnaply.pdf): Lai and Yang, Information Processing Letters 1987.
- [Virtual Time and Global States of Distributed Systems](https://pages.cs.wisc.edu/~remzi/Classes/739/Fall2018/Papers/mattern89.pdf): Mattern, 1989.
- [Efficient Algorithms for Distributed Snapshots and Global Virtual Time Approximation](https://www.cs.mcgill.ca/~carl/distsnapmat.pdf): Mattern, JPDC 1993.
- [Consistent Global States of Distributed Systems: Fundamental Concepts and Mechanisms](https://pages.cs.wisc.edu/~remzi/Classes/739/Papers/BM93.pdf): Babaoglu and Marzullo, 1993.
- [A Survey of Rollback-Recovery Protocols in Message-Passing Systems](https://cs.cornell.edu/courses/cs717/2001fa/papers/alvisi-survey.pdf): Elnozahy, Alvisi, Wang and Johnson, ACM CSUR 2002.
- [Analysis of Distributed Snapshot Algorithms](https://arxiv.org/pdf/1601.08039): Srivatsa, 2018. Simulated comparison of Chandy-Lamport, Lai-Yang, Spezialetti-Kearns and Mattern.

**Dataflows**
- [Lightweight Asynchronous Snapshots for Distributed Dataflows](https://arxiv.org/abs/1506.08603): Carbone et al., 2015.
- [State Management in Apache Flink](https://www.vldb.org/pvldb/vol10/p1718-carbone.pdf): Carbone et al., PVLDB 2017.
- [From Aligned to Unaligned Checkpoints, Part 1](https://flink.apache.org/2020/10/15/from-aligned-to-unaligned-checkpoints-part-1-checkpoints-alignment-and-backpressure/): Flink blog, Oct 2020; [Checkpointing under backpressure](https://nightlies.apache.org/flink/flink-docs-master/docs/ops/state/checkpointing_under_backpressure) (docs).
- [Flink 2.3.0 release announcement](https://flink.apache.org/2026/06/25/apache-flink-2.3.0-release-announcement/): June 2026.
- [CheckMate: Evaluating Checkpointing Protocols for Streaming Dataflows](https://arxiv.org/html/2403.13629v1): 2024.

**Recent systems**
- [Beaver: Practical Partial Snapshots for Distributed Cloud Services](https://homes.cs.washington.edu/~drkp/papers/beaver-osdi24.pdf): Yu, Zhang, Zhang, Sonchack, Ports and Liu, OSDI 2024.
- [Styx: Transactional Stateful Functions on Streaming Dataflows](https://arxiv.org/html/2312.06893v4): Psarakis, Christodoulou, Siachamis, Fragkoulis and Katsifodimos.
- [Asynchronous Checkpoint for Eventually Consistent Databases](https://arxiv.org/abs/2510.06404): Ravishankar, Kulkarni and Vaidya, arXiv, Oct 2025 (revised May 2026).
- [RisingWave checkpoint design](https://risingwavelabs.github.io/risingwave/design/checkpoint.html).
- [CockroachDB BACKUP](https://docs.cockroachlabs.com/docs/v26.3/backup); [AWS multi-volume crash-consistent EBS snapshots](https://aws.amazon.com/blogs/storage/taking-crash-consistent-snapshots-across-multiple-amazon-ebs-volumes-on-an-amazon-ec2-instance).

## ***Related Notes***
---
*Snapshots rest on causality and feed recovery; these notes cover both sides.*

- [[Progress Tracking in Dataflows]] — Frontiers derived from counts of outstanding work; Falkirk Wheel's rollback at frontiers instead of a global snapshot.
- [[Time and Clocks]] — Happens-before, Lamport and vector clocks, the basis of consistent cuts.
- [[Checkpointing]] — Rollback recovery, the four protocol families, interval math and training checkpoints.
- [[Stream Processing]] — Barrier checkpoints, alignment and exactly-once sinks in Flink.
- [[Watermarks and Late Data]] — Event-time progress, which snapshots must restore consistently.
- [[Logs and Streaming]] — Replayable sources that let a dataflow snapshot store offsets instead of data.
- [[MVCC and Version Garbage Collection]] — Snapshots by timestamp and what they hold back.
- [[Distributed Transactions]] — Snapshot reads across shards; two-phase commit sinks.
- [[Database Branching and Zero-Copy Clones]] — Storage-level snapshots and branches.
- [[Backup and Point-in-Time Recovery]] — Database backups as of one timestamp, and why restoring several systems to one moment is still hard.
- [[Clock Synchronization]] — Why physical clocks alone don't give consistent cuts.
- [[Failure Models]] — The crash-recovery model snapshots are built for.
- [[Raft]] — Local snapshots for log compaction, a different use of the word.
- [[Write-Ahead Logging]] — Crash consistency, what a storage snapshot gives you.
- [[Formal Methods in Practice]] — Checking global predicates over all interleavings.
- [[Streaming State Stores]] — How each task's state is made durable at a snapshot: file uploads, changelogs, or hard links in remote storage.
- [[Durable Execution]] — Workflow state checkpointed to a database step by step.
- [[Prediction Market Resolution]] — Why "it happened" is a stable property and "it hasn't happened" isn't.
