---
tags:
  - distributed-systems
  - consensus
  - replication
  - quorums
  - flexible-paxos
status: draft
sources:
  - https://arxiv.org/abs/1608.06696v1
  - https://ar5iv.labs.arxiv.org/html/1608.06696
  - https://fpaxos.github.io/
  - https://arxiv.org/abs/1902.06776
  - https://arxiv.org/pdf/2203.03058
  - https://arxiv.org/pdf/2008.02671v2.pdf
  - https://ar5iv.labs.arxiv.org/html/1703.08905
  - https://ar5iv.arxiv.org/html/2012.15762
  - https://jack-vanlightly.com/blog/2022/6/9/applying-flexible-paxos-to-raft
  - https://mail.vldb.org/cidrdb/papers/2023/p83-yadav.pdf
  - https://muratbuffalo.blogspot.com/2024/09/flexiraft-flexible-quorums-with-raft.html
  - https://planetscale.com/blog/consensus-algorithms-at-scale-part-2
  - https://vitess.io/docs/user-guides/configuration-basic/durability_policy/
  - https://www.vldb.org/pvldb/vol18/p1439-zhang.pdf
  - https://www.vldb.org/pvldb/vol19/p3565-dharmawan.pdf
  - https://arxiv.org/html/2509.07157v1
  - https://arxiv.org/pdf/2603.28788
  - https://mohsenlesani.github.io/companion/dc26/DC26.pdf
created: 2026-11-29
updated: 2026-11-29
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Quorums and Why They Overlap|Quorums and Why They Overlap]]
    - [[#Two Jobs, Two Quorums|Two Jobs, Two Quorums]]
    - [[#Three Numbers Every Configuration Has|Three Numbers Every Configuration Has]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Flexible Paxos Rule|The Flexible Paxos Rule]]
    - [[#Worked Example: Five Nodes, Commit Quorum of Two|Worked Example: Five Nodes, Commit Quorum of Two]]
    - [[#Choosing Sizes With Counting Quorums|Choosing Sizes With Counting Quorums]]
    - [[#Grid Quorums|Grid Quorums]]
    - [[#Zone-Aware Grids (WPaxos)|Zone-Aware Grids (WPaxos)]]
    - [[#Raft Needs One More Overlap|Raft Needs One More Overlap]]
    - [[#FlexiRaft at Meta|FlexiRaft at Meta]]
    - [[#Fast Paths Under the Same Rule|Fast Paths Under the Same Rule]]
    - [[#Witnesses and Cheap Paxos as Special Cases|Witnesses and Cheap Paxos as Special Cases]]
    - [[#Beyond Flexible Paxos: Per-Round Quorums|Beyond Flexible Paxos: Per-Round Quorums]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#In Production|In Production]]
    - [[#Research in 2025 and 2026|Research in 2025 and 2026]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Classic consensus makes every quorum a majority, so any two quorums overlap. Flexible Paxos showed that only the quorum used to take over leadership has to overlap the quorum used to commit, which lets you shrink the quorum you pay for on every write and pay for it during the rare leader change instead.*

- **The rule.** In [[Paxos]], every phase 1 (leader election) quorum must intersect every phase 2 (commit) quorum. Two commit quorums never need to meet. With simple counting: $|Q_1| + |Q_2| > N$ ([Howard, Malkhi, Spiegelman, OPODIS 2016](https://arxiv.org/abs/1608.06696v1)).
- **What it buys.** In a 10-node cluster, commits can wait for 3 acknowledgements instead of 6, as long as a new leader must hear from 8. Commits get faster and survive more crashed nodes; leader changes get harder.
- **What it costs.** A smaller commit quorum means fewer copies of each committed write, and a bigger election quorum means a new leader can't be chosen after fewer failures. Which nodes fail starts to matter, not only how many.
- **Raft is stricter.** [[Raft]] grants one vote per term, so its election quorums must also overlap *each other*, or two leaders can win the same term ([Demirbas on FlexiRaft, 2024](https://muratbuffalo.blogspot.com/2024/09/flexiraft-flexible-quorums-with-raft.html)).
- **Special cases.** Grid quorums, zone-aware quorums (WPaxos), Cheap Paxos auxiliaries, [[Witness Replicas|witnesses]] and Fast Paxos fast paths are all instances of "pick quorum families that cross-intersect" ([[Leaderless Consensus]]).
- **Where it is now (Nov 2026):** Meta runs MySQL on FlexiRaft with commit quorums confined to the leader's region (CIDR 2023). Vitess exposes the commit side as named durability policies (v24 docs, April 2026). Research has moved on to quorums that change at run time: weighted by node speed (Cabinet, PVLDB 2025), shrinking as failures are detected (Orca, PVLDB 2026) and traded against erasure-coded shards (Crossword, 2025).

## ***The Problem***
---
*Majority quorums make every write wait for more than half the cluster. That cost grows with cluster size and with distance, yet the thing majorities protect against, two leaders deciding differently, only comes up when leadership changes.*

A [[Replication|replicated]] log built on [[Paxos]] or [[Raft]] does two kinds of work:

| Work | How often | Who must answer under majorities |
|---|---|---|
| Commit a command (phase 2, AppendEntries) | Every write | $\lfloor N/2 \rfloor + 1$ nodes |
| Take over leadership (phase 1, RequestVote) | Rarely: on crash, partition or planned move | $\lfloor N/2 \rfloor + 1$ nodes |

The common path pays the same price as the rare one. Three things make that expensive:

- **Size.** A 100-node group needs 51 replies per write; Cabinet's authors use Spanner's quorum growing to "51 replies in 100 nodes" as their motivating case ([Zhang et al., PVLDB 2025](https://www.vldb.org/pvldb/vol18/p1439-zhang.pdf)).
- **Distance.** In Meta's 9-voter, three-region MySQL example, plain Raft needs 5 votes per commit and at least 2 must cross a region boundary ([Yadav and Rahut, CIDR 2023](https://mail.vldb.org/cidrdb/papers/2023/p83-yadav.pdf)). See [[CAP and PACELC]] for why that round trip is the latency floor.
- **Stragglers.** Waiting for the $k$-th fastest of $N$ replies means one more slow node can push every commit into the tail ([[Tail Latency and Hedging]], [[Gray and Fail-Slow Failures]]).

The question Flexible Paxos answered is which overlaps safety actually depends on, so that the common path can stop paying for the ones it doesn't.

## ***Foundations***
---
*A quorum is a set of nodes whose answers together are enough to act. Consensus is safe because quorums overlap: whoever acts later is forced to hear from someone who saw what was done earlier.*

### Quorums and Why They Overlap

*Overlap is how knowledge passes between leaders. Without it, a new leader can miss a value that was already chosen and choose a different one.*

A **quorum system** is a family of node sets. Classic Paxos uses a family in which any two members intersect:

$$
\forall\, Q, Q' \in \mathcal{Q} : \; Q \cap Q' \neq \emptyset
$$

In plain English: pick any two quorums and they share at least one node. Majorities have this property for free, because two sets each holding more than half the nodes can't avoid each other. With $N = 5$, any 3 nodes and any other 3 nodes share at least one ($3 + 3 = 6 > 5$).

Why it matters: in Paxos a value is **chosen** once a quorum of acceptors has accepted it. A later proposer runs phase 1 against a quorum and must adopt the highest-ballot value it hears about. If its quorum overlaps the one that accepted the chosen value, at least one reply carries that value, so the later proposer re-proposes it instead of something new ([[Paxos]]).

### Two Jobs, Two Quorums

*Phase 1 and phase 2 do different jobs, so they can use different quorum families. Only the handoff between them needs an overlap.*

| | Phase 1 (prepare / promise) | Phase 2 (accept / accepted) |
|---|---|---|
| Purpose | Learn what earlier ballots may have chosen; block older ballots | Get a value accepted durably |
| In Multi-Paxos | Once per leader change | Once per log slot (every write) |
| In Raft terms | RequestVote | AppendEntries reaching the commit quorum |
| Quorum written | $Q_1$ | $Q_2$ |

Lamport's safety argument only ever uses one overlap: the phase 1 quorum of a newer ballot meeting the phase 2 quorum of an older one. It never needs two phase 2 quorums to meet, and in Paxos it doesn't need two phase 1 quorums to meet either, because ballot numbers are unique to a proposer ([Howard et al., 2016](https://ar5iv.labs.arxiv.org/html/1608.06696)).

### Three Numbers Every Configuration Has

*Once quorum sizes differ, "how many failures can this survive?" splits into three questions with three different answers.*

| Question | Governed by | Tolerates |
|---|---|---|
| How many permanently lost nodes before a committed write can vanish? | Copies at commit, $\lvert Q_2 \rvert$ | $\lvert Q_2 \rvert - 1$ |
| How many crashed nodes before writes stop (leader alive)? | Nodes outside a commit quorum | $N - \lvert Q_2 \rvert$ |
| How many crashed nodes before no new leader can be elected? | Nodes outside an election quorum | $N - \lvert Q_1 \rvert$ |

Under majorities with $N = 2f + 1$, all three answers are $f$, which is why they usually get collapsed into one. Flexible quorums pull them apart. The same split appears in [[Witness Replicas]], where the gap between "voters needed" ($2f + 1$) and "copies needed" ($f + 1$) is what witnesses exploit, and in [[Failure Models]], where crash-recovery and permanent loss are separate cases.

## ***How We Got Here***
---
*Weighted and non-majority quorums are older than Paxos, but consensus papers kept using majorities everywhere until 2016. Flexible Paxos made the minimal overlap explicit, and later work generalised it per round, per fast path and per failure.*

```mermaid
timeline
    title From majorities to flexible quorums
    1979 : Gifford's weighted voting for replicated data
    1998 : Paxos with majority quorums
    2004 : Cheap Paxos fixes one phase 2 quorum of main processors
    2006 : Fast Paxos adds larger fast quorums
    2009 : Vertical Paxos reconfigures through an outside master
    2016 : Flexible Paxos, intersection only across phases
    2017 : WPaxos zone-aware grid quorums for the WAN
    2019 : Generalised and Relaxed Paxos, per-round quorums
    2021 : Fast Flexible Paxos and grid acceptors in Compartmentalized Paxos
    2023 : FlexiRaft runs MySQL at Meta
    2025 : Cabinet weighted quorums and Crossword shard-sized quorums
    2026 : Orca dynamic election quorums
```

- **Before 2016.** Gifford's weighted voting (1979) let read and write quorums differ as long as they overlapped, and the Flexible Paxos paper cites it as a quorum system FPaxos could adopt. Within consensus, Cheap Paxos already "fixes a single phase 2 quorum until a leader replacement occurs", and Fast Paxos used bigger quorums for its fast rounds, but both kept the assumption that all quorums intersect ([Howard et al., 2016](https://ar5iv.labs.arxiv.org/html/1608.06696)).
- **Flexible Paxos (2016).** Howard, Malkhi and Spiegelman proved that "intersection is required only across phases", model-checked a TLA+ spec with disjoint phase 2 quorums, and patched LibPaxos3 to take quorum sizes as parameters ([FPaxos site](https://fpaxos.github.io/)). Sugu Sougoumarane, who led the Vitess work at YouTube, describes the same gap analysis behind Vitess and calls FlexPaxos "an additional knob that allows you to achieve a more meaningful performance vs. safety trade-off" ([PlanetScale, Sept 2020](https://planetscale.com/blog/consensus-algorithms-at-scale-part-2)).
- **Wide-area grids (2017).** WPaxos arranged nodes by zone so commits use nearby zones and leadership moves per object ([Ailijiang et al.](https://ar5iv.labs.arxiv.org/html/1703.08905)).
- **Per-round rules (2019 to 2021).** Howard and Mortier recast consensus as write-once registers and showed that a round's phase 1 only has to meet the phase 2 quorums of *earlier* rounds, then relaxed even that ([Generalised solution](https://arxiv.org/abs/1902.06776), [Relaxed Paxos](https://arxiv.org/pdf/2203.03058)). Fast Flexible Paxos applied the idea to fast rounds ([ICDCN 2021](https://arxiv.org/pdf/2008.02671v2.pdf)), and Compartmentalized Paxos used grid acceptors to spread write load ([Whittaker et al.](https://ar5iv.arxiv.org/html/2012.15762)).
- **Raft and production (2022 to 2023).** Jack Vanlightly worked through flexible Raft and, in 2022, knew of no production implementation ([Vanlightly](https://jack-vanlightly.com/blog/2022/6/9/applying-flexible-paxos-to-raft)). A year later Meta published FlexiRaft, running MySQL ([CIDR 2023](https://mail.vldb.org/cidrdb/papers/2023/p83-yadav.pdf)).

## ***How It Works***
---
*Pick a family of commit quorums and a family of election quorums such that every election quorum meets every commit quorum. Everything else, grids, zones, weights, fast paths, is a way of constructing those two families for a particular cluster.*

### The Flexible Paxos Rule

*The whole idea fits in one line. The rest of the note is about what it lets you build and what it costs.*

$$
\forall\, Q_1 \in \mathcal{Q}_1,\; \forall\, Q_2 \in \mathcal{Q}_2 : \; Q_1 \cap Q_2 \neq \emptyset
$$

In plain English: whatever election quorum a new leader gathers, it contains at least one node from whatever commit quorum the old leader used. The paper states it as "all possible combinations consisting of a phase 1 and a phase 2 quorum will intersect in at least one acceptor" ([Howard et al., 2016](https://ar5iv.labs.arxiv.org/html/1608.06696)).

Not required:

- Two commit quorums may be disjoint. Two leaders can't both be committing in the same ballot, so nothing needs to reconcile them.
- In Paxos, two election quorums may be disjoint, since ballots are unique per proposer. (Raft differs; see below.)

```mermaid
flowchart LR
    subgraph Old["Ballot b: old leader"]
        C["Commit quorum Q2<br/>accepted value v"]
    end
    subgraph New["Ballot b' > b: new leader"]
        E["Election quorum Q1<br/>promises + reported values"]
    end
    C -- "must share at least one acceptor" --> E
    E -- "re-proposes v" --> R["v stays chosen"]
```

### Worked Example: Five Nodes, Commit Quorum of Two

*With $N = 5$, $Q_2 = 2$ is safe only if $Q_1 = 4$. Walking through a crash shows why 3 is not enough.*

Setup: acceptors A to E, commit quorum 2, election quorum 4 ($2 + 4 = 6 > 5$).

```mermaid
sequenceDiagram
    participant A as A (leader, ballot 1)
    participant B
    participant C
    participant D
    participant E as E (candidate, ballot 2)
    A->>B: accept(ballot 1, slot 7, x)
    B-->>A: accepted
    Note over A,B: 2 of 5 accepted: x is chosen, client told OK
    Note over A: A crashes
    E->>B: prepare(ballot 2)
    E->>C: prepare(ballot 2)
    E->>D: prepare(ballot 2)
    B-->>E: promise, slot 7 has (ballot 1, x)
    C-->>E: promise, slot 7 empty
    D-->>E: promise, slot 7 empty
    Note over E: E's own promise makes 4 = Q1
    E->>B: accept(ballot 2, slot 7, x)
    Note over E: x is re-proposed, not replaced
```

1. A leads ballot 1 and commits $x$ to slot 7 with replies from $\{A, B\}$: that is $Q_2$.
2. A crashes. E runs phase 1 for ballot 2 and needs 4 promises: $\{B, C, D, E\}$.
3. Any 4 of the 5 nodes must include A or B. A is down, so B is in E's quorum, reports $(1, x)$, and E must re-propose $x$.
4. Had $Q_1$ been 3, E could have finished phase 1 with $\{C, D, E\}$, heard nothing about slot 7, and proposed $y$. Slot 7 would then hold $x$ (already acknowledged) and $y$: a safety violation. The arithmetic shows it: $3 + 2 = 5 \not> 5$.

The availability picture for this configuration: writes keep committing with 3 nodes down (the leader plus any one other is a commit quorum), but if 2 nodes are down no new leader can be elected. A committed write lives on 2 nodes, so losing both disks in that pair loses it.

### Choosing Sizes With Counting Quorums

*With "any $k$ nodes" quorums, the rule becomes a sum. Every point on the line trades write latency and availability against durability and leader-change availability.*

$$
|Q_1| + |Q_2| > N \quad\Longrightarrow\quad |Q_1| = N - |Q_2| + 1 \text{ (the smallest safe choice)}
$$

The paper's example: 10 nodes, commit quorum 3, election quorum 8. FPaxos then tolerates up to $|Q_2| - 1$ failures with full progress; with between $|Q_2|$ and $N - |Q_2|$ failures, replication continues but a new leader can't be elected ([Howard et al., 2016](https://ar5iv.labs.arxiv.org/html/1608.06696)).

All minimal choices for $N = 5$:

| $\lvert Q_2 \rvert$ (commit) | $\lvert Q_1 \rvert$ (election) | Lose this many disks safely | Writes continue with this many down | Elections continue with this many down | Allowed in Raft? |
|---|---|---|---|---|---|
| 3 | 3 | 2 | 2 | 2 | Yes (classic) |
| 2 | 4 | 1 | 3 | 1 | Yes |
| 1 | 5 | 0 | 4 | 0 | Yes |
| 4 | 2 | 3 | 1 | 3 | No: two 2-node election quorums can be disjoint |
| 5 | 1 | 4 | 0 | 4 | No |

The Raft column comes from the extra overlap Raft needs; Vanlightly's valid Raft pairings for 5 nodes are 5/3, 4/3, 3/3, 2/4 and 1/5 (replication/election) ([Vanlightly, 2022](https://jack-vanlightly.com/blog/2022/6/9/applying-flexible-paxos-to-raft)). His conclusion is that lowering the commit quorum hurts safety and, once you count electability, availability too, while raising it buys safety at the cost of write availability. The tuning that pays off is usually not "smaller commit quorum" in the abstract but "commit quorum shaped like the failure domains", which is where grids and zones come in.

The FPaxos benchmark showed the latency side: with 8 replicas, a commit quorum of 4 cut latency from 42 ms to 37 ms and raised throughput from 198 to 264 requests per second over a simulated 20 ms RTT network. Part of the gain came from sending messages only to a quorum rather than to every replica ([Howard et al., 2016](https://ar5iv.labs.arxiv.org/html/1608.06696)).

### Grid Quorums

*Arrange acceptors in a grid, use rows for one phase and columns for the other. Every row meets every column, but two columns never meet, so different writes can go to different columns.*

Compartmentalized Paxos ([[Scaling Replicated State Machines]]) uses an $r \times w$ grid with $r, w \ge f + 1$: "Every row forms a read quorum, and every column forms a write quorum" ([Whittaker et al.](https://ar5iv.arxiv.org/html/2012.15762)). For $f = 1$, a 2 × 3 grid of six acceptors:

| | Column 1 | Column 2 | Column 3 |
|---|---|---|---|
| **Row 1** | a1 | a2 | a3 |
| **Row 2** | a4 | a5 | a6 |

- **Phase 1** (new leader): any full row, e.g. $\{a1, a2, a3\}$.
- **Phase 2** (each command): any full column, e.g. $\{a2, a5\}$. Spreading commands round-robin over the three columns means each acceptor handles a third of the commands. With majorities every acceptor handles at least half ([Whittaker et al.](https://ar5iv.arxiv.org/html/2012.15762)).
- **One failure** (say a5): column 2 and row 2 are gone, but columns 1 and 3 and row 1 remain. Everything still works.
- **Two failures** in different rows and different columns (a1 and a5): column 3 still commits, but no complete row is left, so the group can't change leaders. Two failures in the same column (a2 and a5) leave both rows broken too. The *placement* of failures decides availability, which is the main operational cost of grids.

The Flexible Paxos paper notes the extremes: a $1 \times N$ grid makes a single node a commit quorum and needs all nodes for election; an $N \times 1$ grid is the reverse and tolerates $f$ failures with only $f + 1$ acceptors ([Howard et al., 2016](https://ar5iv.labs.arxiv.org/html/1608.06696)).

### Zone-Aware Grids (WPaxos)

*Make the grid's columns failure zones. Commits then need only the local zone plus a few neighbours, while leader changes reach across most zones.*

WPaxos is a multi-leader Paxos for the WAN ([[Wide-Area Consensus#Many Leaders: Per-Object Stealing (WPaxos)|more in Wide-Area Consensus]]): the key space is split among leaders, each object has its own log, and a leader "steals" an object by running phase 1 for it with a higher ballot ([Ailijiang et al.](https://ar5iv.labs.arxiv.org/html/1703.08905)). Its quorums, for $Z$ zones of $l$ nodes, tolerating $f_z$ zone failures and $f_n$ node failures per zone:

$$
|Q_1| = (f_n + 1)(Z - f_z) \qquad |Q_2| = (l - f_n)(f_z + 1)
$$

Why they intersect: $Q_1$ covers $Z - f_z$ zones and $Q_2$ covers $f_z + 1$, which add to $Z + 1 > Z$, so they share a zone. Inside that zone $Q_1$ has $f_n + 1$ nodes and $Q_2$ has $l - f_n$, adding to $l + 1 > l$, so they share a node.

Worked example, the paper's four zones of three nodes with $f_z = f_n = 1$:

| | Zones touched | Nodes per zone | Total |
|---|---|---|---|
| Commit quorum $Q_2$ | 2 (the leader's zone and one neighbour) | 2 of 3 | 4 of 12 |
| Election quorum $Q_1$ | 3 of 4 | 2 of 3 | 6 of 12 |
| Plain majority | any | any | 7 of 12 |

A commit waits on its own zone and the nearest other zone, about one short WAN hop, instead of 7 nodes scattered across the planet. On AWS across five regions, the paper reports average latency about 15 times lower than EPaxos in some regions at roughly 70% access locality ([Ailijiang et al.](https://ar5iv.labs.arxiv.org/html/1703.08905)). The gain depends on locality: objects accessed from everywhere get stolen back and forth. See [[Zonal Isolation and Cell-Based Architecture]] for why zones are the natural failure unit.

### Raft Needs One More Overlap

*Paxos ballots are unique per proposer, Raft terms are not. So Raft must also keep any two election quorums overlapping, or two candidates can each win the same term.*

FlexiRaft states Raft's requirement as two conditions ([Yadav and Rahut, 2023](https://mail.vldb.org/cidrdb/papers/2023/p83-yadav.pdf)):

$$
\forall\, C \in \mathcal{C},\ E \in \mathcal{E} : C \cap E \neq \emptyset
\qquad\text{and}\qquad
\forall\, E, E' \in \mathcal{E} : E \cap E' \neq \emptyset
$$

In plain English: every election quorum meets every commit quorum (so the winner's voters include someone holding every committed entry, and the up-to-date-log check forces the winner to have them), and every two election quorums meet (so at most one candidate collects a quorum of votes in a term, since each node votes once per term). For counting quorums: $|E| + |C| > N$ and $2|E| > N$.

Example of the failure the second condition prevents: 5 nodes, election quorum 2. In term 9, candidate A gets votes from $\{A, B\}$ and candidate D from $\{D, E\}$. Both are leader for term 9, and Raft's log-matching property (same index and term implies same entry) breaks. Demirbas points out that Raft needs this constraint and Paxos doesn't, and wished the FlexiRaft paper had called the difference out ([Demirbas, 2024](https://muratbuffalo.blogspot.com/2024/09/flexiraft-flexible-quorums-with-raft.html)). A TLA+ spec of flexible Raft is on the [FPaxos site](https://fpaxos.github.io/); see [[Formal Methods in Practice]].

### FlexiRaft at Meta

*Meta replaced semi-synchronous MySQL replication with Raft and then made the commit quorum follow the leader's region. Commits stay local; elections have to find out where the last leader was.*

Meta's MySQL fleet moved to Raft because semi-sync split consensus between MySQL and outside automation, which made leader election and commit logic hard to reason about. Plain Raft then made every commit wait for a majority across regions ([Yadav and Rahut, CIDR 2023](https://mail.vldb.org/cidrdb/papers/2023/p83-yadav.pdf)). FlexiRaft defines quorums over **groups** (disjoint sets of servers, usually a region) and offers two modes:

| Mode | Commit quorum | Election quorum | Survives |
|---|---|---|---|
| Static | Fixed rule, e.g. majority in 2 of 5 US groups *or* 2 of 3 European groups | Computed from the commit rule; for that example, majority in 4 of 5 US groups *and* 2 of 3 European groups | Loss of any whole group in that example, the leader's included |
| Dynamic | Majority of the leader's own group | Majority in the last known leader's group if the candidate's term directly follows it; with no known leader, a "pessimistic" majority in every group; if voters' histories reveal a later leader, a majority in that leader's group too, which can grow to the pessimistic quorum | Losing a majority of the leader's group stops both commits and elections |

Dynamic mode is the one the paper calls "a popular choice in our setup today". Over a million commits per algorithm, average commit latency was 12 ms for semi-sync, 12 ms for FlexiRaft and 29 ms for plain Raft, and FlexiRaft's latency stayed flat as voters grew from 3 to 12 while Raft's rose. The implementation is open source in kuduraft ([Yadav and Rahut, 2023](https://mail.vldb.org/cidrdb/papers/2023/p83-yadav.pdf)). Demirbas's reading: the win is WAN latency, not tail latency, and dynamic mode "optimizes for local operations but is less available" ([Demirbas, 2024](https://muratbuffalo.blogspot.com/2024/09/flexiraft-flexible-quorums-with-raft.html)).

Worked example, 3 regions × 3 voters, leader in region 1:

- Plain Raft: commit needs 5 of 9 votes, at least 2 from regions 2 or 3.
- FlexiRaft dynamic: commit needs 2 of the 3 voters in region 1, all in-region.
- Region 1's leader dies; a region-2 candidate in the next term needs a majority of region 1 (to meet every possible commit quorum of the old leader). If one more region-1 voter is down besides the dead leader, only one of three can answer, and the group waits until region 1 recovers: the price of keeping commits local.

### Fast Paths Under the Same Rule

*Fast Paxos lets clients skip the leader if a larger quorum agrees. The flexible view keeps the one overlap it really needs and drops the others.*

Lamport's Fast Paxos requires, for classic quorum size $q_c$ and fast quorum size $q_f$ ([Howard, Charapko, Mortier, ICDCN 2021](https://arxiv.org/pdf/2008.02671v2.pdf)):

$$
2q_c > n \qquad q_c + 2q_f > 2n \qquad 3q_f > 2n
$$

Fast Flexible Paxos splits phase 1 ($q_1$) from classic phase 2 ($q_{2c}$) and fast phase 2 ($q_{2f}$) and needs only:

$$
q_1 + q_{2c} > n \qquad q_1 + 2q_{2f} > 2n
$$

In plain English: a new leader's phase 1 must meet any classic commit quorum, and must meet any *pair* of fast quorums (two fast quorums might have accepted conflicting values, and the leader has to see which one could have won). Fast quorums no longer have to meet each other three at a time.

Worked example from the paper's evaluation, $n = 11$: Fast Paxos needs $q_c = 6$, $q_f = 9$; FFP used $q_1 = 9$, $q_{2f} = 7$, $q_{2c} = 3$. Check: $9 + 3 = 12 > 11$ and $9 + 14 = 23 > 22$. The paper reports 5 to 8% lower latency on conflict-free workloads in an 11-node Paxi cluster ([ICDCN 2021](https://arxiv.org/pdf/2008.02671v2.pdf)). Leaderless protocols such as EPaxos and Atlas apply the same kind of reasoning to their fast and slow quorums ([[Leaderless Consensus]]).

### Witnesses and Cheap Paxos as Special Cases

*Many "special member" designs are flexible quorums under another name. The intersection rule is the quick test of whether a witness layout is safe.*

| Design | As quorum families | Check |
|---|---|---|
| Cheap Paxos (2004) | One fixed $Q_2$ of main processors; auxiliaries only join $Q_1$ to replace a failed main | FPaxos says it "generalizes" this ([Howard et al., 2016](https://ar5iv.labs.arxiv.org/html/1608.06696)) |
| MongoDB arbiter (primary, secondary, arbiter) | $Q_1$: any 2 of 3 voters; $Q_2$: both data-bearing members for a majority write | Every 2-of-3 set includes the primary or the secondary, so it meets $Q_2$ |
| Election-only voters in general | In $\mathcal{Q}_1$ sets, never in $\mathcal{Q}_2$ sets | Safe as long as each election quorum still includes someone from every commit quorum |
| Fixed announced $Q_2$ | A leader picks one $Q_2$ (say $f + 1$ nodes of $100f$) and announces it, so successors only need to meet that one | Sketched in FPaxos as "akin to Paxos reconfiguration" |

The last row is where flexible quorums meet [[Reconfiguration]]: once a leader can announce which commit quorum it uses, changing that announcement is a membership change and needs the same care. [[Witness Replicas]] covers what each kind of witness stores and the durability gap a data-less witness leaves.

### Beyond Flexible Paxos: Per-Round Quorums

*Flexible Paxos still asks a new leader to meet the commit quorums of every earlier ballot. Later work shows it only needs to rule out values that could still be chosen.*

Howard and Mortier model consensus as rounds of write-once registers. Each round can have its own quorums, and a round's phase 1 only needs to intersect the phase 2 quorums of *earlier* rounds ([Generalised solution, 2019](https://arxiv.org/abs/1902.06776)). Relaxed Paxos goes further: if a proposer learns that a value was already proposed in an earlier round, "its phase one no longer needs to intersect with the phase two quorums" of that round or earlier ones ([Howard and Mortier](https://arxiv.org/pdf/2203.03058)).

Worked example from the Relaxed Paxos paper: proposer p1 gets one phase 1 reply, from an acceptor that holds value A from round 0. Since round 0 can only ever choose A, p1 "could safely proceed to phase two after one P1B message" instead of waiting for a full phase 1 quorum. These results are mostly theory so far, but they mark the outer edge of what quorum design can safely drop.

## ***Where It Is Now***
---
*As of November 2026, flexible quorums are in production in region-aware MySQL replication and in Vitess's durability settings, and FlexiRaft is still the main published production Raft design using them. Research has shifted from fixed quorum shapes to quorums that adapt to node speed, detected failures and payload size.*

### In Production

*The deployments that use the idea do it to keep commits inside a region or cell. Few expose arbitrary quorum sizes.*

- **Meta MySQL (FlexiRaft).** Dynamic, leader-region commit quorums described in 2023 as a popular choice in Meta's setup, open-sourced in kuduraft ([CIDR 2023](https://mail.vldb.org/cidrdb/papers/2023/p83-yadav.pdf)). No later public update on its share of the fleet was found.
- **Vitess.** The commit side is a keyspace's **durability policy**: `semi_sync` (one ack from a REPLICA), `cross_cell` (one ack from a REPLICA in a different cell from the primary), the `_with_rdonly_ack` variants and `none`. Reparent operations "use the durability rules while choosing the correct candidate for promotion" (Vitess v24 docs, updated April 15, 2026) ([Vitess](https://vitess.io/docs/user-guides/configuration-basic/durability_policy/)). Sougoumarane's framing is that durability, not majority, is the requirement: "you can build a consensus system with fifty nodes, but still only have a quorum size of two" ([PlanetScale, 2020](https://planetscale.com/blog/consensus-algorithms-at-scale-part-2)).
- **Witness regions.** Spanner, DynamoDB multi-region strong consistency and Aurora DSQL use non-data or log-only voters to get three-region quorums at two-region cost; see [[Witness Replicas]]. These keep majority-style counting but change what members store.
- **Tooling.** The [FPaxos site](https://fpaxos.github.io/) lists LibFPaxos, Paxi and FrankenPaxos prototypes, a ZooKeeper fork and TLA+ specs for Flexible Paxos and flexible Raft. Simulation and model checking matter more here than for majorities, because the unsafe configurations look plausible; see [[Deterministic Simulation Testing]].

### Research in 2025 and 2026

*Recent papers treat the quorum as something the protocol picks at run time rather than a constant in a config file.*

| Work | Venue | Idea | Headline result |
|---|---|---|---|
| Cabinet ([Zhang et al.](https://www.vldb.org/pvldb/vol18/p1439-zhang.pdf)) | PVLDB 18, 2025 | Weighted quorums; the leader reweights each round so faster nodes count more; $f$ tunable from 1 to $\lfloor (N-1)/2 \rfloor$, election quorum $N - f$ | 27,999 vs 10,136 TPS for Raft on heterogeneous YCSB-A with $N = 50$ |
| Crossword ([Hu et al.](https://arxiv.org/html/2509.07157v1)) | arXiv, Sept 2025 | Erasure-code each entry; trade shards per server $c$ against reply quorum $q$ with $q + c \ge n + 1$ | Up to 2.3x under dynamic workloads; 1.32x TPC-C in CockroachDB with 5-way replication |
| Orca ([Dharmawan et al.](https://www.vldb.org/pvldb/vol19/p3565-dharmawan.pdf)) | PVLDB 19, 2026 | Commit quorum $k + 1$; election quorum $n - k - \lvert F_d \rvert$ shrinks as failures $F_d$ are detected | Stops making progress only after 5 leader failures, vs 3 for FlexiRaft and 4 for Raft (local tests) |
| Legible Consensus ([Mason](https://arxiv.org/pdf/2603.28788)) | arXiv, March 2026 | Crumbling-wall quorums mapped onto network tiers (Earth, LEO, Moon, Mars) | 3 of 4 tiers keep global consensus during a Mars blackout (simulation, design-level) |
| Satrapy ([Li, Chan, Lesani](https://mohsenlesani.github.io/companion/dc26/DC26.pdf)) | Distributed Computing, May 2026 | Byzantine quorums where each node picks its own quorums; intersection plus availability is not enough, adds "quorum subsumption" | Practical protocol with finite state and messages |

Cabinet and Orca are covered in depth, with the older weighted and dynamic voting schemes they build on, in [[Weighted and Dynamic Quorums]].

Crossword's worked example: with $n = 5$ and a 3-shard Reed-Solomon code, $c = 1$ shard per server needs $q = 5$ replies, $c = 3$ (a full copy each) needs $q = 3$; the protocol picks per entry, using small shards for big payloads on slow links and small quorums for small payloads ([Hu et al., 2025](https://arxiv.org/html/2509.07157v1)). See [[Erasure Coding]] for the codes themselves and [[Erasure-Coded Consensus]] for how Crossword compares with RS-Paxos, CRaft, FlexRaft and eAID.

## ***Trade-offs & Open Problems***
---
*A flexible quorum moves risk around rather than removing it. The questions are which failures you expect, how often leaders change, and whether your tooling can tell a safe configuration from an unsafe one.*

| Choice | Gains | Pays |
|---|---|---|
| Smaller commit quorum | Lower write latency, more tolerance of slow or crashed followers | Fewer copies per commit; harder leader change |
| Larger commit quorum | More durable commits | Writes stall sooner |
| Grid or zone quorums | Spread load; commits stay near the leader | Availability depends on *where* failures land |
| Leader-region commit (FlexiRaft dynamic) | Region-local commits | A regional outage stops elections until the old region answers |
| [[Weighted and Dynamic Quorums|Weighted or dynamic quorums]] (Cabinet, Orca) | Track real node speed or health | Correctness rests on extra assumptions, such as at most $k$ failures inside a detection window for Orca |

Open problems:

- **Leader changes are not as rare as the theory assumes.** Rolling restarts, deploys and [[Gray and Fail-Slow Failures|gray failures]] trigger elections, and each one now needs the big quorum. Pre-vote and leader leases help ([[Leases and Fencing]]).
- **Correlated loss.** A commit quorum of 2 in the same rack or zone can be lost together. Shaping quorums around failure domains (zones, cells) matters more than their size.
- **Reads.** A linearizable read served by a quorum of followers rather than the leader has to meet every commit quorum, so a small $Q_2$ forces large read quorums. (This follows from the same rule; the vault's planned note on local reads covers the protocols.)
- **Changing quorums safely.** Moving between configurations, or announcing a new fixed $Q_2$, is a [[Reconfiguration]] problem, and the per-round results suggest more freedom than current systems use.
- **Raft libraries.** Vanlightly called flexible Raft "fraught with consequences for safety, availability and latency" ([2022](https://jack-vanlightly.com/blog/2022/6/9/applying-flexible-paxos-to-raft)); the election-overlap rule and the up-to-date check have to be changed together, and getting either wrong is silent until a failover.
- **Byzantine and open membership.** Flexible ideas carry over to [[Byzantine Fault Tolerance]] only with larger overlaps (finalizing in one Byzantine voting round needs quorums of $n - f$ out of $n \ge 5f + 1$; see [[One-Round BFT Finality]]), and [[Heterogeneous Quorum Systems|heterogeneous quorum systems]] (Satrapy) show that intersection alone stops being enough when nodes choose their own quorums.

## ***Resources***
---
*Start with the Flexible Paxos paper; it is short and has the counting and grid examples. Then Vanlightly for Raft, FlexiRaft for a production design, and Howard and Mortier for how far the idea goes.*

- [Flexible Paxos: Quorum Intersection Revisited](https://arxiv.org/abs/1608.06696v1): Howard, Malkhi, Spiegelman, OPODIS 2016. The core theorem, counting and grid quorums, LibFPaxos benchmarks.
- [Flexible Paxos site](https://fpaxos.github.io/): implementations, TLA+ specs for Flexible Paxos and flexible Raft, talks and a reading list.
- [A Generalised Solution to Distributed Consensus](https://arxiv.org/abs/1902.06776) and [Relaxed Paxos](https://arxiv.org/pdf/2203.03058): Howard and Mortier. Per-round quorums and write-once registers.
- [Fast Flexible Paxos](https://arxiv.org/pdf/2008.02671v2.pdf): Howard, Charapko, Mortier, ICDCN 2021.
- [WPaxos: Wide Area Network Flexible Consensus](https://ar5iv.labs.arxiv.org/html/1703.08905): Ailijiang, Charapko, Demirbas, Kosar. Zone-aware grid quorums and object stealing.
- [Scaling Replicated State Machines with Compartmentalization](https://ar5iv.arxiv.org/html/2012.15762): Whittaker et al., VLDB 2021. Grid acceptors as one of several scaling moves.
- [Applying Flexible Paxos to Raft](https://jack-vanlightly.com/blog/2022/6/9/applying-flexible-paxos-to-raft): Jack Vanlightly, 2022. Failure accounting per quorum pairing.
- [FlexiRaft: Flexible Quorums with Raft](https://mail.vldb.org/cidrdb/papers/2023/p83-yadav.pdf): Yadav and Rahut, Meta, CIDR 2023; with [Murat Demirbas's review](https://muratbuffalo.blogspot.com/2024/09/flexiraft-flexible-quorums-with-raft.html).
- [Consensus Algorithms at Scale, Part 2](https://planetscale.com/blog/consensus-algorithms-at-scale-part-2): Sugu Sougoumarane, 2020; and [Vitess durability policies](https://vitess.io/docs/user-guides/configuration-basic/durability_policy/).
- [Cabinet](https://www.vldb.org/pvldb/vol18/p1439-zhang.pdf) (PVLDB 2025), [Orca](https://www.vldb.org/pvldb/vol19/p3565-dharmawan.pdf) (PVLDB 2026), [Crossword](https://arxiv.org/html/2509.07157v1) (2025): adaptive quorums.
- [Legible Consensus](https://arxiv.org/pdf/2603.28788) (2026) and [Satrapy](https://mohsenlesani.github.io/companion/dc26/DC26.pdf) (Distributed Computing 2026): quorum geometry for tiered networks and heterogeneous quorum systems.

## ***Related Notes***
---
*Flexible quorums sit between the core protocols and the designs that bend them: witnesses, fast paths and wide-area replication.*

- [[Paxos]] — The protocol whose two phases get separate quorums.
- [[Raft]] — Needs the extra election-election overlap.
- [[Witness Replicas]] — Voters without full data; many layouts are flexible quorums in disguise.
- [[Leaderless Consensus]] — Fast and slow quorums in EPaxos, Atlas and successors.
- [[Wide-Area Consensus]] — WPaxos object stealing, DPaxos expanding quorums and leader placement across regions.
- [[Replication]] — Quorum replication and the broader design space.
- [[Reconfiguration]] — Changing members or announced quorums safely.
- [[Scaling Replicated State Machines]] — Grid acceptors as one step in compartmentalized Paxos, and quorum reads that skip the leader.
- [[Weighted and Dynamic Quorums]] — Votes per node and quorums that change at run time: Gifford, dynamic voting, Cabinet, Orca.
- [[Failure Models]] — Crash, recovery and permanent loss, which the three tolerance numbers separate.
- [[CAP and PACELC]] — Why the commit round trip sets latency across regions.
- [[Zonal Isolation and Cell-Based Architecture]] — The failure domains good quorums are shaped around.
- [[Erasure Coding]] — The codes Crossword trades against quorum size.
- [[Erasure-Coded Consensus]] — Coded log entries and the $k$-fragment quorum overlap they need.
- [[Formal Methods in Practice]] — TLA+ specs that check quorum rules.
- [[AI-Assisted Protocol Design]] — Design searches that must respect these intersection rules.
- [[Heterogeneous Quorum Systems]] — Byzantine quorums each node picks for itself; Stellar, Satrapy and quorum subsumption.
- [[One-Round BFT Finality]] — Byzantine protocols that buy a round with bigger quorums and a lower fault threshold.
