---
tags:
  - distributed-systems
  - consensus
  - replication
  - reconfiguration
  - membership
status: complete
sources:
  - https://www.cs.bu.edu/~jappavoo/jappavoo.github.com/451/papers/raft-extended.pdf
  - https://groups.google.com/g/raft-dev/c/t4xj6dJTP6E
  - https://will62794.github.io/distributed-systems/2024/02/09/note-on-raft-reconfig-bug.html
  - https://people.csail.mit.edu/idish/sigactNews/DC-col37-Mar10.pdf
  - https://lamport.azurewebsites.net/pubs/stoppable.pdf
  - https://microsoft.com/en-us/research/uploads/prod/2009/08/Vertical-Paxos-and-Primary-Backup-Replication-.pdf
  - https://people.csail.mit.edu/idish/ftp/AKMMS-reconfigure.pdf
  - https://journalpub.escholarship.org/jsys/article/57187/galley/43384/download
  - https://www.usenix.org/conference/atc12/technical-sessions/presentation/shraer
  - https://malkhi.com/files/ZooKeeperReconfig-ATC2012.pdf
  - https://zookeeper.apache.org/doc/r3.6.4/zookeeperReconfig.html
  - https://arxiv.org/abs/2102.11960
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.OPODIS.2021.26
  - https://www.cockroachlabs.com/blog/joint-consensus-raft/
  - https://pkg.go.dev/go.etcd.io/raft/v3
  - https://etcd.io/docs/v3.3/learning/learner/
  - https://developers.redhat.com/articles/2024/11/27/dynamic-kafka-controller-quorum
  - https://kafka.apache.org/44/operations/kraft/
  - https://pmcfadin.github.io/cassandra6-docs-workzone/operators/draft/tcm-overview.html
  - https://pldi22.sigplan.org/details/pldi-2022-pldi/19/Adore-Atomic-Distributed-Objects-with-Certified-Reconfiguration
  - https://arxiv.org/abs/2504.14802v2
  - https://blog.openacid.com/distributed/raft-adaptive-config-change/
  - https://github.com/etcd-io/raft/issues/558
  - https://antithesis.com/blog/2026/verifying-formal-models/
  - https://github.com/camunda/camunda/issues/57386
  - https://github.com/valkey-io/valkey/issues/3926
created: 2026-11-29
updated: 2026-12-25
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Configuration Is|What a Configuration Is]]
    - [[#The One Invariant: Old and New Must Meet|The One Invariant: Old and New Must Meet]]
    - [[#Voters, Learners and Other Roles|Voters, Learners and Other Roles]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Four Families of Reconfiguration|Four Families of Reconfiguration]]
    - [[#Configuration in the Log: the Alpha Window|Configuration in the Log: the Alpha Window]]
    - [[#Stop and Restart: Stoppable Paxos|Stop and Restart: Stoppable Paxos]]
    - [[#Joint Consensus|Joint Consensus]]
    - [[#Single-Server Changes|Single-Server Changes]]
    - [[#Worked Example: The 2015 Single-Server Bug|Worked Example: The 2015 Single-Server Bug]]
    - [[#Applied or Appended?|Applied or Appended?]]
    - [[#An Outside Master: Vertical Paxos and Matchmakers|An Outside Master: Vertical Paxos and Matchmakers]]
    - [[#Logless Configuration: MongoDB|Logless Configuration: MongoDB]]
    - [[#Adding a Node Safely: Learners|Adding a Node Safely: Learners]]
    - [[#Removing a Node Safely|Removing a Node Safely]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#In Production|In Production]]
    - [[#Bugs and Verification in 2025 and 2026|Bugs and Verification in 2025 and 2026]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Reconfiguration is how a consensus group changes who votes without ever letting two leaders decide differently. Every safe method comes down to one rule: no decision may be made by the old members alone or the new members alone once the other side might also be deciding.*

- **The danger.** If old and new configurations each believe they are in charge, a majority of the old set and a majority of the new set can be disjoint, and both can commit conflicting values. Going from {S1, S2, S3} to {S1, S4, S5} in one step lets {S2, S3} and {S4, S5} each form a majority.
- **The fixes.** [[Raft]] offers **joint consensus** (decide with majorities of old *and* new during the switch) and **single-server changes** (one member at a time, so any two majorities overlap). [[Paxos]] variants put the configuration in the log a fixed **α** commands ahead, **stop** one state machine and start another, or let an outside **master** pick configurations (Vertical Paxos, Matchmaker Paxos).
- **The practice.** New nodes join as non-voting **learners** until they catch up, then get promoted. Removing a node means taking it out of the voter set *before* shutting it down.
- **Why it keeps breaking.** Reconfiguration touches elections, commitment and recovery at once. Ongaro's own single-server design had a bug (2015) that lost committed entries, and in November 2026 model checking found a joint-consensus bug in etcd/raft ([etcd-io/raft#558](https://github.com/etcd-io/raft/issues/558)).
- **Where it is now (Nov 2026):** etcd has had learners since v3.4; Kafka's KRaft controllers became dynamic in 3.9 and could be converted from static in 4.1; Cassandra 6.0 moves membership into a Paxos-backed metadata log; OpenRaft (Oct 2026) skips the joint phase whenever old and new quorums already overlap.

## ***The Problem***
---
*A replicated system that can never change its members will eventually lose them all. But changing members is a distributed decision itself, and the servers can't all switch at the same instant.*

A five-node [[Raft]] or [[Paxos]] group tolerates two failures. Over months, disks die, machines get retired, zones get drained and capacity needs to grow. Each time, someone must replace a member. Without reconfiguration, the only options are a full stop-and-restart with a new static config file, or a **rolling restart** that changes each server's file one at a time.

Rolling restarts are not just slow; they can lose data. The ZooKeeper reconfiguration paper gives the case: expand a two-server ensemble with three new servers. If the three new ones start first, they form a majority of five on their own, elect a leader and serve, and the two old servers' committed data is lost ([Shraer et al., ATC 2012](https://malkhi.com/files/ZooKeeperReconfig-ATC2012.pdf)). Avoiding that takes carefully ordered restarts, sometimes several per server, done by hand.

The deeper problem: servers learn about a new configuration at different times. During that window some servers count votes against the old member list and some against the new one. Any method has to guarantee that the two counts can't both produce a winner.

| Goal | Why it's hard |
|---|---|
| **Safety** | Two majorities from different configurations may not overlap |
| **Availability during the change** | The cluster should keep committing while members change |
| **Liveness after failures** | A change half-finished when the leader crashes must still finish or roll back cleanly |
| **No disruption** | Removed or new servers shouldn't trigger elections or slow commits |

## ***Foundations***
---
*A configuration is a member list plus a rule for what counts as a quorum. Safety needs every quorum that could decide in the old configuration to share a node with every quorum that could decide in the new one, until the old one is provably finished.*

### What a Configuration Is

A configuration $C$ is the set of voting members and the quorum system over it. For plain majorities, a quorum is any subset of more than $|C|/2$ members. With [[Flexible Quorums]] the configuration can also announce separate election and commit quorum sizes, and [[Witness Replicas]] add members that vote but hold little or no data. Every one of those choices is part of "the configuration", and changing any of them is a reconfiguration.

Configurations are themselves replicated state. Systems store them in one of three places:

- **In the replicated log** as special entries (Raft, Stoppable Paxos, SMART).
- **In a separate replicated record** beside the log (MongoDB's logless protocol).
- **In an outside service** that names each configuration (Vertical Paxos's master, Matchmaker Paxos's matchmakers, Cassandra 6.0's metadata service).

### The One Invariant: Old and New Must Meet

For majority quorums, two configurations $C$ and $C'$ are safe to switch between directly when every majority of $C$ intersects every majority of $C'$. That holds exactly when the two smallest majorities can't fit side by side in the combined membership:

$$
\left(\left\lfloor \tfrac{|C|}{2} \right\rfloor + 1\right) + \left(\left\lfloor \tfrac{|C'|}{2} \right\rfloor + 1\right) > |C \cup C'|
$$

**In plain English:** if you add the size of a smallest old majority to the size of a smallest new majority and the total is more than the number of distinct servers involved, the two majorities are forced to share at least one server. That shared server remembers what the other side decided and refuses to contradict it. OpenRaft uses this exact test to decide when it can skip the joint phase ([OpenACID blog, Oct 2026](https://blog.openacid.com/distributed/raft-adaptive-config-change/)).

**Worked examples:**

| From → to | Smallest majorities | Distinct servers | Overlap forced? |
|---|---|---|---|
| {S1,S2,S3} → {S1,S2,S3,S4} (add one) | 2 + 3 = 5 | 4 | Yes |
| {S1,S2,S3,S4,S5} → {S1,S2,S3,S4} (remove one) | 3 + 3 = 6 | 5 | Yes |
| {S1,S2,S3} → {S1,S4,S5} (replace two) | 2 + 2 = 4 | 5 | No: {S2,S3} and {S4,S5} are disjoint |
| {S1,S2,S3} → {S1,S2,S4} (replace one) | 2 + 2 = 4 | 4 | No: old {S1,S3} and new {S2,S4} are disjoint |

The last row surprises people: swapping one server for another in a three-node group is *not* a single-server change. It is an add plus a remove, and doing both at once breaks the overlap. That is why CockroachDB built joint consensus to move a replica atomically ([Grieger, 2019](https://www.cockroachlabs.com/blog/joint-consensus-raft/)).

Lamport, Malkhi and Zhou point out a subtlety: the new configuration doesn't need to overlap the old one at all *if* the old configuration is guaranteed to stop deciding before the new one starts. Overlap is one way to get safety; a clean handoff is the other ([Reconfiguring a State Machine, SIGACT News 2010](https://people.csail.mit.edu/idish/sigactNews/DC-col37-Mar10.pdf)). During the handoff, progress then needs enough live servers from both configurations.

### Voters, Learners and Other Roles

| Role | Votes in elections | Counts toward commit | Gets the log | Typical use |
|---|---|---|---|---|
| **Voter** | Yes | Yes | Yes | Normal member |
| **Learner** (Raft "non-voting member", etcd learner) | No | No | Yes | New node catching up before promotion |
| **Observer** (ZooKeeper) | No | No | Yes | Read scale-out, remote regions |
| **Witness** | Yes | Yes (often) | Partial or none | Cheap tie-breaker; see [[Witness Replicas]] |
| **Removed but running** (ZooKeeper) | No | No | Yes, still ACKs | Transitional state after removal ([ZooKeeper docs](https://zookeeper.apache.org/doc/r3.6.4/zookeeperReconfig.html)) |

Roles let a system bring a node up to date *before* it can affect quorums. Most production reconfiguration is a sequence of role changes: add as learner, wait, promote to voter; or demote, wait, remove.

## ***How We Got Here***
---
*Reconfiguration was named as part of state machine replication from the start, then neglected for two decades. Most of today's designs date from 2006 to 2012, and the bugs and proofs since then show how hard the details are.*

```mermaid
timeline
    title Reconfiguration milestones
    2006 : SMART (Lorch et al.) implements configuration in the log with a window
    2008 : Stoppable Paxos (Lamport, Malkhi, Zhou)
    2009 : Vertical Paxos with an outside configuration master
         : DynaStore reconfigures atomic storage without consensus
    2010 : Reconfiguring a State Machine (SIGACT News) compares the approaches
    2012 : ZooKeeper 3.5 dynamic reconfiguration design (ATC)
    2014 : Raft paper specifies joint consensus
         : Ongaro's dissertation adds single-server changes and learners
    2015 : Ongaro reports the single-server bug and its fix
    2019 : etcd 3.4 adds learners; CockroachDB 19.2 ships joint consensus
    2020 : Matchmaker Paxos
    2021 : MongoDB's logless reconfiguration proof (OPODIS)
    2022 : Adore mechanizes a reconfigurable consensus proof (PLDI)
    2024 : Kafka 3.9 dynamic KRaft quorums
    2025 : ReCraft adds split and merge to Raft (DSN)
    2026 : etcd/raft joint-consensus bug found by model checking
```

**Early neglect (to 2007).** State machine replication assumed members could be replaced, but the protocols said little about how. Lamport, Malkhi and Zhou later described reconfiguration as vital in practice yet poorly understood ([SIGACT News 2010](https://people.csail.mit.edu/idish/sigactNews/DC-col37-Mar10.pdf)), and Google's Chubby team listed membership changes among the parts the Paxos papers left unspecified ([[Paxos]]).

**The window approach (2006).** SMART (Lorch et al., "The SMART way to migrate replicated stateful services", 2006) is cited by Lamport, Malkhi and Zhou as a practical implementation of the "configuration takes effect α commands later" method ([SIGACT News 2010](https://people.csail.mit.edu/idish/sigactNews/DC-col37-Mar10.pdf)).

**The Microsoft trio (2008 to 2010).** Lamport, Malkhi and Zhou wrote Stoppable Paxos (2008), Vertical Paxos (PODC 2009 brief announcement; MSR-TR-2009-63) and then a survey comparing α-windows, stop-and-start and group-communication view changes ([Stoppable Paxos](https://lamport.azurewebsites.net/pubs/stoppable.pdf); [Vertical Paxos](https://microsoft.com/en-us/research/uploads/prod/2009/08/Vertical-Paxos-and-Primary-Backup-Replication-.pdf)).

**Storage without consensus (2009 to 2010).** For atomic read/write registers, RAMBO-style systems used consensus to pick each next configuration, while DynaStore showed registers can be reconfigured with no consensus at all, using weak snapshots to build a graph of proposed changes ([Aguilera, Keidar, Malkhi, Martin, Shraer, EATCS Bulletin 2010](https://people.csail.mit.edu/idish/ftp/AKMMS-reconfigure.pdf)). This matters for [[Leaderless Consensus|leaderless]] and quorum-replicated stores; this note focuses on consensus groups.

**ZooKeeper goes dynamic (2012).** Shraer, Reed, Malkhi and Junqueira designed reconfiguration for ZooKeeper's primary/backup protocol, shipped in ZooKeeper 3.5.0 ([ATC 2012](https://www.usenix.org/conference/atc12/technical-sessions/presentation/shraer); [docs](https://zookeeper.apache.org/doc/r3.6.4/zookeeperReconfig.html)).

**Raft makes it concrete (2014 to 2015).** The Raft paper specified joint consensus; Ongaro's dissertation added single-server changes and catching-up non-voting members. In 2015 Ongaro reported that single-server changes could lose committed entries when two leaders in different terms started changes from the same configuration, and gave the fix ([raft-dev](https://groups.google.com/g/raft-dev/c/t4xj6dJTP6E); [Schultz, 2024](https://will62794.github.io/distributed-systems/2024/02/09/note-on-raft-reconfig-bug.html)).

**Production hardening and proofs (2019 to 2026).** etcd 3.4 added learners; CockroachDB contributed joint consensus to etcd/raft (19.2, Nov 2019) ([etcd](https://etcd.io/docs/v3.3/learning/learner/); [Cockroach Labs](https://www.cockroachlabs.com/blog/joint-consensus-raft/)). MongoDB published a proof and TLA+ spec of its logless protocol, described as the first published safety proof for a Raft-based reconfiguration protocol ([OPODIS 2021](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.OPODIS.2021.26)). Adore claimed "the first mechanized proof of safety of a reconfigurable consensus protocol" ([PLDI 2022](https://pldi22.sigplan.org/details/pldi-2022-pldi/19/Adore-Atomic-Distributed-Objects-with-Certified-Reconfiguration)).

## ***How It Works***
---
*There are four ways to make the handoff safe: decide the configuration in the log ahead of time, stop the old group explicitly, require both groups to agree during the switch, or let a separate service name the configurations. Real systems combine one of these with learners and careful removal.*

### Four Families of Reconfiguration

| Family | Idea | Examples | Main cost |
|---|---|---|---|
| **Configuration in the log** | A config entry at slot $i$ governs slots $i+\alpha$ onward | SMART, Lamport's $R_\alpha$, Raft single-server (α = 1 in spirit) | Limits pipelining to α; padding no-ops to switch fast |
| **Stop and restart** | A stop command ends the old state machine; a new one starts from its final state | Stoppable Paxos, group communication view changes | Brief pause at the boundary |
| **Joint quorums** | During the switch, decide with quorums of old *and* new | Raft joint consensus, ZooKeeper, etcd `ConfChangeV2` | Two-step change; needs majorities in both |
| **Outside configuration service** | A separate replicated master or registry names each ballot's configuration | Vertical Paxos, Matchmaker Paxos, Cassandra 6.0 CMS, many Multi-Raft systems' placement drivers | Another consensus group to run |

### Configuration in the Log: the Alpha Window

In Lamport's $R_\alpha$, the state machine's state includes the current configuration. A command $\textsf{rcfg}(C)$ chosen at log slot $i$ makes $C$ the configuration for slot $i+\alpha$ and later ([SIGACT News 2010](https://people.csail.mit.edu/idish/sigactNews/DC-col37-Mar10.pdf)).

$$
\textsf{config}(j) = \text{the } C \text{ from the latest } \textsf{rcfg}(C) \text{ chosen at a slot } i \le j - \alpha
$$

**In plain English:** the leader can work on up to α slots at once, because the configuration for each of them was fixed α slots earlier and everyone agrees on it. With α = 1 there's no concurrency across a reconfiguration; with α = 10 the leader can pipeline 10 slots.

**Worked example (α = 3).** `rcfg({S1,S2,S4})` is chosen at slot 100. Slots 101 and 102 are still decided by the old configuration {S1,S2,S3}, because $102 - 3 = 99 < 100$. Slot 103 is the first decided by {S1,S2,S4}, because $103 - 3 = 100$. Meanwhile the leader may already be running slots 101 to 103 in parallel, since each one's configuration is known. If the operator wants the switch to happen at once, the leader fills 101 and 102 with no-ops.

The paper names two drawbacks: switching quickly means filling α − 1 slots with no-ops, and with α > 1 several reconfiguration commands can land in one window, so a configuration may choose several successors, which can happen when a failure makes two processes think they lead ([Stoppable Paxos](https://lamport.azurewebsites.net/pubs/stoppable.pdf)).

### Stop and Restart: Stoppable Paxos

A **stoppable** state machine accepts a special stop command. Once a stop is chosen at slot $i$, nothing can be chosen at any slot $j > i$. Reconfiguration then means: choose a stop that names the next configuration, and start a fresh state machine in that configuration, numbering its commands from $i + 1$ ([Lamport, Malkhi, Zhou, 2008](https://lamport.azurewebsites.net/pubs/stoppable.pdf)).

Stoppable Paxos changes only when a leader may send phase 2a: it may not propose command $i$ if a stop was, or may have been, chosen at a lower slot. It adds no messages or delays. The 2010 survey observes that group communication view changes are essentially this "brick wall" approach, the difference being who picks the next view: the new group there, the old configuration here ([SIGACT News 2010](https://people.csail.mit.edu/idish/sigactNews/DC-col37-Mar10.pdf)).

### Joint Consensus

Raft's original method moves through an intermediate **joint configuration** $C_{old,new}$ ([Raft paper §6](https://www.cs.bu.edu/~jappavoo/jappavoo.github.com/451/papers/raft-extended.pdf)):

1. The leader appends $C_{old,new}$ to its log. From then on, elections and commits need a majority of $C_{old}$ **and** a majority of $C_{new}$, counted separately.
2. Once $C_{old,new}$ is committed, the leader appends $C_{new}$.
3. Once $C_{new}$ is committed, $C_{old}$ can no longer decide anything; servers not in $C_{new}$ can be shut down, and a leader not in $C_{new}$ steps down.

$$
\text{decide in } C_{old,new} \iff \text{majority}(C_{old}) \land \text{majority}(C_{new})
$$

**In plain English:** during the switch no group can decide alone, so neither "old-only" nor "new-only" leaders can arise. The joint configuration overlaps $C_{old}$ (it contains an old majority) and overlaps $C_{new}$ (it contains a new majority), so each step individually passes the overlap test from [[#The One Invariant: Old and New Must Meet|Foundations]].

```mermaid
sequenceDiagram
    participant L as Leader S1
    participant O as Old members S2, S3
    participant N as New members S4, S5
    Note over L,N: C_old = {S1,S2,S3}, C_new = {S1,S4,S5}
    N->>N: Join as learners, catch up
    L->>O: Append C_old,new
    L->>N: Append C_old,new
    O-->>L: Ack (S2) gives majority of C_old
    N-->>L: Ack (S4) gives majority of C_new
    Note over L: C_old,new committed
    L->>O: Append C_new
    L->>N: Append C_new
    N-->>L: Ack (S4) gives majority of C_new
    Note over L: C_new committed, S2 and S3 may shut down
```

**Worked example: why CockroachDB wanted it.** A range has replicas in zones A, B and C and must move the zone-A replica to another node in zone A. As add-then-remove, the intermediate configuration has four replicas, two of them in zone A. If zone A fails, two of four survive, short of the three needed, and the range stops. In the joint configuration {A1,B,C} && {A2,B,C}, losing zone A still leaves B and C, a majority of each side ([Grieger, 2019](https://www.cockroachlabs.com/blog/joint-consensus-raft/)). See [[Zonal Isolation and Cell-Based Architecture]].

The Raft paper adds three refinements: new servers first join as non-voting members, a leader not in $C_{new}$ steps down once $C_{new}$ commits, and servers ignore RequestVote messages while they believe a current leader exists, so removed servers that time out can't disrupt the cluster ([Raft paper §6](https://www.cs.bu.edu/~jappavoo/jappavoo.github.com/451/papers/raft-extended.pdf)).

### Single-Server Changes

Ongaro's dissertation simplified the common case: add or remove one voter at a time. From the table in [[#The One Invariant: Old and New Must Meet|Foundations]], a one-server change always forces overlap, so the configuration can switch directly with no joint phase. Bigger changes become a series of single steps. This is what most Raft libraries implement, and etcd/raft documents that "membership changes happen one node at a time" with `ConfChangeV2` reserved for joint changes such as replacing a voter ([etcd/raft](https://pkg.go.dev/go.etcd.io/raft/v3)).

Two rules make it safe:

1. **One change in flight.** A leader may not propose a new change while an earlier one is uncommitted. etcd/raft disallows proposing any change "while any uncommitted change appears in the leader's log" ([etcd/raft](https://pkg.go.dev/go.etcd.io/raft/v3)).
2. **The 2015 fix.** A newly elected leader may not append a configuration entry until it has committed an entry from its own term ([raft-dev](https://groups.google.com/g/raft-dev/c/t4xj6dJTP6E)).

### Worked Example: The 2015 Single-Server Bug

Rule 1 alone is not enough. Two leaders in different terms can each start a single-server change from the same parent configuration, and the two *children* need not overlap each other even though each overlaps the parent ([Schultz, 2024](https://will62794.github.io/distributed-systems/2024/02/09/note-on-raft-reconfig-bug.html)). Here is one such run, using Raft's rule that a server uses a configuration as soon as it's appended:

| Step | What happens | Configs held |
|---|---|---|
| 0 | Parent $C$ = {S1,S2,S3,S4}, majority 3. S1 leads term 1 | All: $C$ |
| 1 | S1 proposes $D = C + \text{S5}$ (majority 3 of 5). It reaches only S5, then S1 is cut off | S1, S5: $D$ |
| 2 | S2 times out, wins term 2 with votes from S2, S3, S4 (majority of $C$) | |
| 3 | S2 proposes $E = C - \text{S4}$ = {S1,S2,S3} (majority 2). S3 acks: $E$ is committed. S2 commits client write **Y** on S2, S3 | S2, S3: $E$ |
| 4 | S1 reconnects, times out, campaigns for term 3 under $D$. S4 (last log term 0) and S5 (holds $D$) grant: {S1,S4,S5} is a majority of $D$ | |
| 5 | S1 leads term 3 and overwrites S2 and S3's conflicting entries. **Y is lost** | |

$D$'s majority {S1,S4,S5} and $E$'s majority {S2,S3} are disjoint. With the fix, S2 must first commit a term-2 entry under $C$ before step 3, which needs a majority of $C$, say S2, S3, S4. S4 then has a term-2 entry, so in step 4 its log is newer than S1's and it refuses to vote. S1 gets only S1 and S5, two of five, and loses. The term-2 commit "disables" the stale sibling configuration $D$. MongoDB gets the same effect by writing the new term into the configuration on election ([Schultz, 2024](https://will62794.github.io/distributed-systems/2024/02/09/note-on-raft-reconfig-bug.html)).

### Applied or Appended?

Raft's specification switches a server to a new configuration when the entry is **appended**. etcd/raft switches when the entry is **applied** (after commit) and rejects new changes while one is unapplied ([etcd/raft](https://pkg.go.dev/go.etcd.io/raft/v3)). Cockroach Labs kept etcd's approach when adding joint consensus, because changing it would have been a large investment for every library user, and found previously unknown potential correctness problems along the way ([Grieger, 2019](https://www.cockroachlabs.com/blog/joint-consensus-raft/)).

| Approach | Pro | Con |
|---|---|---|
| **On append** (Raft spec) | Matches the proofs; a server never acts on a config it hasn't stored | A config entry can later be truncated, so a server must revert to the previous config |
| **On apply** (etcd/raft) | Configs only move forward; simpler for the application | Diverges from the paper's proofs, so the safety argument must be redone; concurrent proposals must be filtered |

Both choices have bitten real systems. Valkey's in-progress Raft cluster applies on apply and lets several `NODE_JOIN` entries be in flight, and a 2026 issue proposes switching to config-on-append plus learners to avoid losing committed entries ([valkey#3926](https://github.com/valkey-io/valkey/issues/3926)). Camunda's Zeebe went the other way and found that config-on-append combined with three departures from Raft (votes refused based on the voter's own config, uncommitted configs dropped on restart, inconsistent quorum counting) turned transient failures into permanent deadlocks ([camunda#57386](https://github.com/camunda/camunda/issues/57386)).

### An Outside Master: Vertical Paxos and Matchmakers

Instead of agreeing on configurations inside the group, let a separate, already-replicated service name the configuration for each ballot.

**Vertical Paxos** (Lamport, Malkhi, Zhou, 2009) uses an auxiliary **configuration master**, itself a replicated state machine, that picks the acceptors and leader for each ballot. Configurations change "vertically", from one ballot to the next, even in the middle of agreeing on a single command. Because the master knows which earlier ballots completed, a new leader only reads from the previous active configuration. Making every single acceptor a read quorum (and all acceptors the write quorum) tolerates $k$ failures with $k+1$ acceptors, which gives classic primary-backup as a special case ([Vertical Paxos](https://microsoft.com/en-us/research/uploads/prod/2009/08/Vertical-Paxos-and-Primary-Backup-Replication-.pdf)).

| Variant | New configuration... | Leader must read from |
|---|---|---|
| Vertical Paxos I | Accepts commands immediately; old one kept for reads | Possibly several older configurations if leaders fail in a row |
| Vertical Paxos II | Starts inactive; master activates it after state transfer | Only the previous active configuration |

**Matchmaker Paxos** (Whittaker et al., JSys 2021) replaces the master with $2f+1$ **matchmakers** that keep a log of configurations by round. A leader starting round $i$ sends its configuration to the matchmakers, collects every earlier configuration from $f+1$ of them, runs phase 1 against those older configurations and phase 2 only in its own. A garbage-collection message retires old configurations once a value is safely stored. Measured in one data center with $f = 1$, a reconfiguration activated new acceptors in about a millisecond, retired old ones in about five, and changed median latency by roughly 2% ([Matchmaker Paxos](https://journalpub.escholarship.org/jsys/article/57187/galley/43384/download)). This design is a building block of [[Scaling Replicated State Machines]].

Many sharded systems do a coarse version of this: a placement or metadata service decides membership for thousands of small consensus groups. See [[Cluster Metadata and Routing]] and [[Auto-Sharding]].

### Logless Configuration: MongoDB

MongoDB's replication is Raft-like, but its **MongoRaftReconfig** protocol keeps the configuration out of the operation log entirely ([Schultz, Zhou, Dardik, Tripakis, OPODIS 2021](https://arxiv.org/abs/2102.11960)):

- A configuration is (members, version, term), ordered by term then version. Servers keep only the newest one and push it to anyone with an older one: no config log, no truncation, no rollback.
- A primary may reconfigure only when old and new quorums overlap, a quorum of the current config already has its config version and term, a quorum is in its term, and all earlier-term committed oplog entries are committed on a quorum of the current config.
- A voter grants votes only to candidates whose config is at least as new as its own; a new primary first rewrites its config with its term.

Because reconfiguration doesn't wait behind pending oplog entries, the paper shows it can swap out degraded secondaries and restore majority-write commits while a standard Raft-style reconfiguration would keep timing out until the degradation ended.

### Adding a Node Safely: Learners

```mermaid
stateDiagram-v2
    [*] --> Learner: add as learner
    Learner --> Learner: replicate log or snapshot
    Learner --> Voter: promote once caught up
    Voter --> Learner: demote (some systems)
    Voter --> Removed: remove from config
    Learner --> Removed: remove
    Removed --> [*]: shut down after removal commits
```

Adding a voter that has no data raises the quorum size immediately while contributing nothing, so the cluster can lose availability. etcd lists the classic cases: adding a member to a one-node cluster jumps the quorum to two before the new node is running, so the leader loses quorum; and a new member can split a cluster 2-and-2 so neither side has a majority ([etcd learner design](https://etcd.io/docs/v3.3/learning/learner/)).

Learners fix this. A learner receives the log but doesn't vote and doesn't count toward commits, so it changes nothing about quorums while it catches up. etcd added `member add --learner` and `member promote` in v3.4; promotion is refused until the learner's log has caught up, and a learner can't become leader ([etcd](https://etcd.io/docs/v3.3/learning/learner/)). Kafka's dynamic KRaft quorum follows the same pattern: start the new controller as an observer, watch it catch up with `kafka-metadata-quorum.sh describe --replication`, then run `add-controller` ([Kafka docs](https://kafka.apache.org/44/operations/kraft/)).

**Worked example (etcd, one to three nodes).** Starting with a single member S1:

1. `member add S2 --learner`. Quorum stays 1. S2 starts, receives a snapshot, catches up.
2. `member promote S2`. Now two voters, quorum 2. Both are live, so commits continue.
3. `member add S3 --learner`, catch up, promote. Three voters, quorum 2: the cluster now tolerates one failure.

Without step 1, adding S2 as a voter before it starts leaves S1 needing an ack from a node that doesn't exist yet.

### Removing a Node Safely

- **Remove first, then shut down.** Kafka requires `remove-controller` (by ID and directory ID) before shutdown, and a running controller re-registers itself if merely unregistered ([Kafka docs](https://kafka.apache.org/44/operations/kraft/)).
- **Confirm the change took effect.** In ZooKeeper a committed reconfig only means the activation message went out; to be sure before shutting down removed servers, do a quorum write and wait for it to commit ([ZooKeeper docs](https://zookeeper.apache.org/doc/r3.6.4/zookeeperReconfig.html)).
- **Avoid two-node clusters.** If one member of a two-member etcd cluster dies before the other learns the removal committed, the survivor can neither progress nor remove the dead member ([etcd/raft](https://pkg.go.dev/go.etcd.io/raft/v3)).
- **Remove the unhealthy member before adding its replacement**, so the quorum doesn't grow while one voter is already down ([etcd](https://etcd.io/docs/v3.3/learning/learner/)).
- **Keep removed servers quiet.** Raft servers ignore vote requests while they have a live leader; Pre-Vote (see [[Raft]]) stops removed or partitioned servers from bumping terms.
- **Hand off leadership deliberately.** Removing the leader causes a brief unavailability; ZooKeeper measured that designating the new leader in advance saved up to about a second compared with waiting for an election ([ATC 2012](https://malkhi.com/files/ZooKeeperReconfig-ATC2012.pdf)).

## ***Where It Is Now***
---
*As of November 2026, every major consensus-based system supports online membership changes, almost always as single-server steps plus learners. The research and bug-hunting frontier is in proving implementations correct and in reconfigurations bigger than a member swap, such as splitting and merging groups.*

### In Production

| System | Method (Nov 2026) |
|---|---|
| **etcd** | Single-server changes; learners since v3.4; etcd/raft also offers `ConfChangeV2` joint changes used by CockroachDB ([etcd/raft](https://pkg.go.dev/go.etcd.io/raft/v3)) |
| **CockroachDB** | Joint consensus for atomic replica moves since 19.2 ([Cockroach Labs](https://www.cockroachlabs.com/blog/joint-consensus-raft/)) |
| **Apache Kafka (KRaft)** | Dynamic controller quorum (KIP-853) in 3.9 for new clusters; upgrading a static quorum to dynamic arrived in 4.1 (`kraft.version=1`) ([Red Hat, Nov 2024](https://developers.redhat.com/articles/2024/11/27/dynamic-kafka-controller-quorum); [Kafka 4.4 docs](https://kafka.apache.org/44/operations/kraft/)) |
| **ZooKeeper** | Dynamic reconfiguration since 3.5.0; disabled by default since 3.5.3 (`reconfigEnabled`), restricted to authorized users; incremental changes for majority quorums, bulk for other quorum systems ([docs](https://zookeeper.apache.org/doc/r3.6.4/zookeeperReconfig.html)). See [[Coordination Services]] |
| **MongoDB** | Logless MongoRaftReconfig with a TLA+ spec and proof ([OPODIS 2021](https://arxiv.org/abs/2102.11960)) |
| **Apache Cassandra 6.0** | Transactional Cluster Metadata (CEP-21): joins, leaves and replacements become multi-step sequences committed at new epochs in a log ordered by a small Paxos-backed metadata service; gossip still detects failures but no longer decides membership (draft 6.0 docs) ([TCM overview](https://pmcfadin.github.io/cassandra6-docs-workzone/operators/draft/tcm-overview.html)). See [[Gossip and Membership]] and [[Cluster Metadata and Routing]] |
| **OpenRaft** | Adaptive: writes the new config directly when old and new quorums overlap, else uses a joint config (Oct 2026) ([OpenACID](https://blog.openacid.com/distributed/raft-adaptive-config-change/)) |
| **Camunda Zeebe** | Fixed reconfiguration deadlocks and added two-phase join (promotable member, then promotion) on main, with backports tracked to 8.8 and 8.9 ([camunda#57386](https://github.com/camunda/camunda/issues/57386)) |

### Bugs and Verification in 2025 and 2026

- **etcd/raft joint-consensus bug (Nov 2026).** A follower that persists a log entry but crashes before persisting its commit index can restart unaware that a joint configuration change committed, campaign under the old configuration, and win with old-configuration votes alone. Two nodes then apply different entries at the same index. The example joint change is {1,2,3} → {1,4,5}. A maintainer called it "a valid bug" while noting etcd itself uses single-server changes and its self-registration may prevent it; the issue and fix PR were open as of Nov 19, 2026 ([etcd-io/raft#558](https://github.com/etcd-io/raft/issues/558)).
- **How it was found.** Antithesis's Padhye and Wayne model-checked etcd-raft's membership-change model with TLC and tried to prove it in Lean via Veil; the proof failed on a trigger outside the bounded model checker's reach, exposing the bug. They left membership changes out of their HashiCorp Raft model entirely ([Antithesis, Nov 2026](https://antithesis.com/blog/2026/verifying-formal-models/)). See [[Formal Methods in Practice]].
- **ReCraft (DSN 2025).** Extends Raft reconfiguration from member changes to splitting and merging whole clusters, without an outside coordinator and with minimal blocking, with claimed safety and liveness proofs and an etcd-based implementation ([arXiv 2504.14802](https://arxiv.org/abs/2504.14802v2)). This connects reconfiguration to [[Auto-Sharding]] and [[Partitioning]].
- **Skipping the joint phase.** OpenRaft's overlap test generalizes "single-server" to "any change whose majorities are forced to overlap", for example adding two voters to an even-sized group ([OpenACID, Oct 2026](https://blog.openacid.com/distributed/raft-adaptive-config-change/)).

## ***Trade-offs & Open Problems***
---
*Each method trades simplicity, speed of change and how many failures the cluster can absorb mid-change. The unsolved part is mostly engineering: implementations keep departing from the proven design in small ways that turn out to matter.*

| Method | Simplicity | Change speed | Mid-change fault tolerance | Notes |
|---|---|---|---|---|
| Single-server | High | Slow for big changes (one step each) | Intermediate configs can be weaker (e.g. 4 replicas, 2 in one zone) | Needs the 2015 term rule |
| Joint consensus | Medium | Any change in two steps | Survives what both old and new survive | Needs majorities of both while joint |
| α window | Medium | Up to α slots, or pad with no-ops | Same as configs involved | Multiple reconfigs per window are subtle |
| Stop and restart | High conceptually | Pause at the boundary | Needs both groups live at handoff | Clean separation of state machines |
| Outside master | Simple in the group | Fast (Matchmaker: about a round trip) | Depends on master's availability | Another consensus system to operate |
| Logless (MongoDB) | Medium | Doesn't wait on the data log | Same as single-server | Config and data commit rules must stay consistent |

Open problems:

- **Implementations drift from proofs.** Config-on-apply versus on-append, persisting configs only on commit, refusing votes based on the voter's own config: each looks harmless and each has caused data loss or deadlock somewhere ([etcd-io/raft#558](https://github.com/etcd-io/raft/issues/558); [camunda#57386](https://github.com/camunda/camunda/issues/57386); [valkey#3926](https://github.com/valkey-io/valkey/issues/3926)). [[Deterministic Simulation Testing]] and proofs against the *implementation's* rules, not the paper's, are the current answer.
- **Crash-recovery interacts with configs.** The 2026 etcd/raft bug hinges on what is persisted when; Raft-style proofs usually assume log and metadata are durable together. See [[Failure Models]] and [[Write-Ahead Logging]].
- **Changing quorum rules, not just members.** Announcing a new commit quorum size with [[Flexible Quorums]], adding [[Witness Replicas]], or reweighting votes at run time are all reconfigurations; per-round and adaptive quorum schemes suggest more freedom than production uses ([[Weighted and Dynamic Quorums]]).
- **Big topology changes.** Splitting and merging groups (ReCraft), moving a group between regions, or changing thousands of groups at once still rely on careful sequencing and outside coordinators in most systems.
- **Liveness during changes.** Joint consensus needs a majority of both configurations; if the new members never come up, the change can't finish and the operator must know how to abort.
- **Byzantine settings.** The 2010 survey notes most methods carry over if the underlying consensus tolerates malicious servers, but malicious clients proposing reconfigurations must be guarded against ([SIGACT News 2010](https://people.csail.mit.edu/idish/sigactNews/DC-col37-Mar10.pdf)). See [[Byzantine Fault Tolerance]].

## ***Resources***
---
*Start with the Raft paper's section 6 and Schultz's bug notes for intuition, then the 2010 survey for the whole design space.*

- [In Search of an Understandable Consensus Algorithm (extended)](https://www.cs.bu.edu/~jappavoo/jappavoo.github.com/451/papers/raft-extended.pdf): Ongaro and Ousterhout, 2014. §6 is joint consensus.
- [Bug in single-server membership changes](https://groups.google.com/g/raft-dev/c/t4xj6dJTP6E): Diego Ongaro, raft-dev, 2015.
- [Notes on Raft's Reconfiguration Bug](https://will62794.github.io/distributed-systems/2024/02/09/note-on-raft-reconfig-bug.html): Will Schultz, Feb 2024.
- [Reconfiguring a State Machine](https://people.csail.mit.edu/idish/sigactNews/DC-col37-Mar10.pdf): Lamport, Malkhi, Zhou, SIGACT News 41(1), March 2010.
- [Stoppable Paxos](https://lamport.azurewebsites.net/pubs/stoppable.pdf): Lamport, Malkhi, Zhou, 2008.
- [Vertical Paxos and Primary-Backup Replication](https://microsoft.com/en-us/research/uploads/prod/2009/08/Vertical-Paxos-and-Primary-Backup-Replication-.pdf): Lamport, Malkhi, Zhou, 2009.
- [Reconfiguring Replicated Atomic Storage: A Tutorial](https://people.csail.mit.edu/idish/ftp/AKMMS-reconfigure.pdf): Aguilera, Keidar, Malkhi, Martin, Shraer, EATCS Bulletin 2010.
- [Matchmaker Paxos](https://journalpub.escholarship.org/jsys/article/57187/galley/43384/download): Whittaker et al., JSys 2021.
- [Dynamic Reconfiguration of Primary/Backup Clusters](https://malkhi.com/files/ZooKeeperReconfig-ATC2012.pdf): Shraer, Reed, Malkhi, Junqueira, USENIX ATC 2012; and the [ZooKeeper reconfig docs](https://zookeeper.apache.org/doc/r3.6.4/zookeeperReconfig.html).
- [Design and Analysis of a Logless Dynamic Reconfiguration Protocol](https://arxiv.org/abs/2102.11960): Schultz, Zhou, Dardik, Tripakis, OPODIS 2021.
- [Availability and region failure: Joint consensus in CockroachDB](https://www.cockroachlabs.com/blog/joint-consensus-raft/): Tobias Grieger, Nov 2019.
- [etcd learner design](https://etcd.io/docs/v3.3/learning/learner/) and [etcd/raft package docs](https://pkg.go.dev/go.etcd.io/raft/v3).
- [Kafka KRaft operations (4.4)](https://kafka.apache.org/44/operations/kraft/) and [Dynamic Kafka controller quorum](https://developers.redhat.com/articles/2024/11/27/dynamic-kafka-controller-quorum): Valeri and Chen, Red Hat, Nov 2024.
- [Cassandra 6.0 TCM overview (draft docs)](https://pmcfadin.github.io/cassandra6-docs-workzone/operators/draft/tcm-overview.html).
- [Adore](https://pldi22.sigplan.org/details/pldi-2022-pldi/19/Adore-Atomic-Distributed-Objects-with-Certified-Reconfiguration): Honoré, Shin, Kim, Shao, PLDI 2022.
- [ReCraft](https://arxiv.org/abs/2504.14802v2): Xiong et al., DSN 2025.
- [Adaptive Membership Changes in OpenRaft](https://blog.openacid.com/distributed/raft-adaptive-config-change/): OpenACID blog, Oct 2026.
- [Verifying formal models of Raft implementations](https://antithesis.com/blog/2026/verifying-formal-models/): Padhye and Wayne, Antithesis, Nov 2026; and [etcd-io/raft#558](https://github.com/etcd-io/raft/issues/558).

## ***Related Notes***
---
*Reconfiguration sits on top of the core consensus protocols and underneath everything that moves data or members around.*

- [[Raft]] — Joint consensus, single-server changes, learners and Pre-Vote in context.
- [[Paxos]] — The protocol whose papers left membership unspecified.
- [[Flexible Quorums]] — Changing announced quorum sizes is a reconfiguration.
- [[Weighted and Dynamic Quorums]] — Quorums that change at run time.
- [[DAO Governance Attacks]] — Votes that change the voting rules themselves, with members nobody can list in advance.
- [[Witness Replicas]] — Cheap Paxos auxiliaries exist only to reconfigure.
- [[Scaling Replicated State Machines]] — Matchmakers as part of compartmentalized Paxos.
- [[Coordination Services]] — ZooKeeper's dynamic reconfiguration and etcd's learners.
- [[Gossip and Membership]] — Failure detection versus authoritative membership.
- [[Cluster Metadata and Routing]] — Epochs and metadata services that sequence topology changes.
- [[Auto-Sharding]] — Moving and splitting replica groups.
- [[Replication]] — The broader replication design space.
- [[Zonal Isolation and Cell-Based Architecture]] — Why intermediate configurations must respect failure domains.
- [[Formal Methods in Practice]] — TLA+ and proofs for reconfiguration rules.
- [[Deterministic Simulation Testing]] — Finding config-change bugs before production.
- [[Failure Models]] — Crash-recovery assumptions that reconfiguration bugs exploit.
