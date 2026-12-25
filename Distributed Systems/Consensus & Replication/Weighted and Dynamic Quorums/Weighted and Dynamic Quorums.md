---
tags:
  - distributed-systems
  - consensus
  - replication
  - quorums
  - weighted-voting
  - dynamic-voting
status: draft
sources:
  - https://www.andrew.cmu.edu/course/15-440-sp15/assets/READINGS/gifford79.pdf
  - https://www.cs.purdue.edu/homes/bb/cs542-20Spr/readings/reliability/How%20to%20assign%20Votes-JACM-garcia-molina.pdf
  - https://www.cs.princeton.edu/research/techreps/538
  - https://cse.iitkgp.ac.in/~agupta/distsys/Voting-Jajodia-Mutchler.pdf
  - https://learn.microsoft.com/azure-stack/hci/concepts/quorum
  - https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/jj612870(v=ws.11)
  - https://learn.microsoft.com/en-us/archive/blogs/microsoft_press/from-the-mvps-understanding-the-windows-server-failover-cluster-quorum-in-windows-server-2012-r2
  - https://zenodo.org/records/57942
  - https://arxiv.org/pdf/2011.01671
  - https://arxiv.org/html/2306.03185v2
  - https://www.vldb.org/pvldb/vol18/p1439-zhang.pdf
  - https://muratbuffalo.blogspot.com/2025/08/cabinet-dynamically-weighted-consensus.html
  - https://arxiv.org/html/2512.20485v1
  - https://www.vldb.org/pvldb/vol19/p3565-dharmawan.pdf
  - https://docs.cosmos.network/cometbft/next/spec/consensus/Byzantine-Consensus-Algorithm
  - https://developers.redhat.com/articles/2024/11/27/dynamic-kafka-controller-quorum
  - https://ar5iv.labs.arxiv.org/html/1608.06696
created: 2026-11-29
updated: 2026-12-25
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Votes, Thresholds and Overlap|Votes, Thresholds and Overlap]]
    - [[#What Votes Can and Cannot Express|What Votes Can and Cannot Express]]
    - [[#Two Meanings of Dynamic|Two Meanings of Dynamic]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Gifford's Weighted Voting|Gifford's Weighted Voting]]
    - [[#Dynamic Voting: Majority of the Last Survivors|Dynamic Voting: Majority of the Last Survivors]]
    - [[#Windows Failover Clustering: Dynamic Quorum in Production|Windows Failover Clustering: Dynamic Quorum in Production]]
    - [[#WHEAT and AWARE: Weights for Geo-Replicated BFT|WHEAT and AWARE: Weights for Geo-Replicated BFT]]
    - [[#Cabinet: Reweighting Every Round|Cabinet: Reweighting Every Round]]
    - [[#Orca: Election Quorums That Shrink|Orca: Election Quorums That Shrink]]
    - [[#Stake-Weighted BFT|Stake-Weighted BFT]]
    - [[#Changing Weights Is Itself a Consensus Problem|Changing Weights Is Itself a Consensus Problem]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Weighted quorums give some nodes more say than others; dynamic quorums change who counts as nodes fail and return. Both can cut latency or keep a cluster up through more failures, but every gain rests on an extra assumption, and changing the weights safely is as hard as consensus itself.*

- **Weighted.** Each node holds $v_i$ votes and a quorum is any set holding more than half the total. Gifford introduced this for replicated files in 1979, with read and write quorums sized in votes rather than nodes ([Gifford, SOSP 1979](https://www.andrew.cmu.edu/course/15-440-sp15/assets/READINGS/gifford79.pdf)).
- **Dynamic.** The quorum is recomputed from the nodes still alive. Jajodia and Mutchler's dynamic voting needs a majority of the nodes that took part in the *last* update, not of all nodes ([TODS 1990](https://cse.iitkgp.ac.in/~agupta/distsys/Voting-Jajodia-Mutchler.pdf)); Windows Server failover clusters have done this by default since 2012 ([Microsoft, 2012 docs](<https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/jj612870(v=ws.11)>); [current docs](https://learn.microsoft.com/azure-stack/hci/concepts/quorum)).
- **The shared catch.** Shrinking the quorum after each failure only helps if failures arrive one at a time with enough gap to notice each. Simultaneous failures still stop the cluster. The good designs keep this an availability assumption, not a safety one.
- **Recent consensus work.** WHEAT and AWARE give faster replicas more votes in geo-replicated BFT and pick the best layout from live latency measurements ([Berger et al., TDSC 2020](https://arxiv.org/pdf/2011.01671)). Cabinet reweights a [[Raft]] cluster every round (PVLDB 2025). Orca shrinks the election quorum as failures are detected (PVLDB 2026).
- **The critique.** Once you write down the election quorum Cabinet needs, it behaves like [[Flexible Quorums]] that take the fastest $t+1$ replies; the weights add bookkeeping, not safety ([Demirbas, Aug 2025](https://muratbuffalo.blogspot.com/2025/08/cabinet-dynamically-weighted-consensus.html)).
- **Where it is now (Nov 2026):** In production, weights mean stake in BFT blockchains such as CometBFT and node votes in Windows clusters. No mainstream Raft or Paxos database is known to reweight votes at run time. "Dynamic quorum" in Kafka KRaft means changing membership, which is [[Reconfiguration]], not this.

## ***The Problem***
---
*One node, one vote treats every replica as equally fast, equally reliable and equally likely to fail. Real clusters are not like that, and a fixed majority also ignores that failures usually arrive one at a time.*

A majority quorum asks "more than half of $N$". Two assumptions hide in that:

| Hidden assumption | When it breaks | Cost |
|---|---|---|
| Every node is equal | Mixed hardware, replicas in near and far regions, a slow disk ([[Gray and Fail-Slow Failures]]) | Every commit waits for the $\lceil (N+1)/2 \rceil$-th fastest reply, which may be a far or slow node ([[Tail Latency and Hedging]]) |
| $N$ is fixed | Nodes fail and return over hours | A 5-node cluster stops after 3 failures even if they came days apart and the survivors could have agreed among themselves |

Weights attack the first: let the nodes you trust or can reach quickly carry more votes. Dynamic quorums attack the second: after a failure is confirmed, recount the majority among the survivors. Both have to keep the property that makes consensus safe: any two quorums that could act on conflicting values must share a node ([[Paxos]], [[Flexible Quorums]]).

## ***Foundations***
---
*A weighted quorum is a counting rule over votes instead of nodes. The overlap argument carries over unchanged, but which node sets can be quorums is now a design choice, and so is when that choice may change.*

### Votes, Thresholds and Overlap

*If every quorum holds more than half of all votes, two quorums cannot be disjoint, because together they would hold more than all the votes there are.*

Give node $i$ a non-negative vote $v_i$, with total $V = \sum_i v_i$. Gifford's rule for a read quorum of $r$ votes and a write quorum of $w$ votes ([Gifford, 1979](https://www.andrew.cmu.edu/course/15-440-sp15/assets/READINGS/gifford79.pdf)):

$$
r + w > V \qquad\qquad 2w > V \;\text{ (when writes must be ordered by the quorum itself)}
$$

In plain English: any read quorum and any write quorum together hold more votes than exist, so they share a node; with the second rule, any two write quorums share a node too. Gifford's own paper needs only the first, because his writers already hold a lock ([[Replication]]).

Worked example: three nodes with votes $\langle 2, 1, 1 \rangle$, so $V = 4$. With $r = 2$ and $w = 3$: node A alone (2 votes) is a read quorum; A plus either other node (3 votes) is a write quorum; B and C together (2 votes) can read but not write. Every read set of 2 votes meets every write set of 3 votes because $2 + 3 > 4$.

Nodes with $v_i = 0$ hold data but never affect quorums. Gifford called them **weak representatives** and noted they "can be introduced at any time" because they don't change which sets are quorums, the same idea as a learner or non-voting replica in [[Reconfiguration]].

### What Votes Can and Cannot Express

*Votes are a compact way to describe a family of quorums, but not every useful family can be written as votes.*

A **coterie** is a family of node sets in which any two sets intersect and no set contains another. Garcia-Molina and Barbara showed that every vote assignment defines a coterie, but not the reverse ([JACM 1985](https://www.cs.purdue.edu/homes/bb/cs542-20Spr/readings/reliability/How%20to%20assign%20Votes-JACM-garcia-molina.pdf)):

- **Six nodes is where they diverge.** They give a six-node coterie that no vote assignment produces; for five or fewer nodes every non-dominated coterie they found had a vote assignment.
- **Odd totals are never wasteful.** If the total number of votes is odd, the assignment is non-dominated, meaning no other assignment is available in strictly more failure cases. With 4 nodes at 1 vote each ($V = 4$, even), a 2-2 split stops both halves; giving one node an extra vote fixes it.
- **Search blows up.** The number of non-dominated coteries grows doubly exponentially, so designers use votes as a practical heuristic.

That last point is why grid quorums and the zone-aware quorums in [[Flexible Quorums]] are written as structures, not votes: they are coteries that vote counting can't express.

### Two Meanings of Dynamic

*"Dynamic quorum" names three different things in practice. Only two of them are this note's subject.*

| What changes | Example | Safety rests on |
|---|---|---|
| The weights | Cabinet, AWARE | Weights agreed through the log before they are used |
| Which nodes count, as failures are detected | Dynamic voting, Windows clusters, Orca | Each change committed by a quorum of the previous configuration |
| The membership itself | Kafka KRaft's "dynamic quorum" (KIP-853), etcd learners | [[Reconfiguration]] protocols |

The first two are reconfigurations in disguise: each changes which sets are quorums. The difference from ordinary [[Reconfiguration]] is that they happen automatically and often, every failure or even every round, rather than when an operator adds a machine. Kafka's "dynamic controller quorum" uses the word for the third meaning: controllers can be added and removed at run time without a restart ([Red Hat, Nov 2024](https://developers.redhat.com/articles/2024/11/27/dynamic-kafka-controller-quorum)).

## ***How We Got Here***
---
*Weighted and dynamic voting were worked out for replicated files in the 1980s, then mostly forgotten by consensus papers that assumed majorities. They came back in two waves: geo-replicated BFT in the 2010s and heterogeneous Raft clusters in the 2020s.*

```mermaid
timeline
    title Weighted and dynamic quorums
    1979 : Gifford's weighted voting for replicated files
    1985 : Garcia-Molina and Barbara relate votes to coteries
         : Barbara, Garcia-Molina and Spauster on dynamic vote reassignment
    1987 : Jajodia and Mutchler's dynamic voting at SIGMOD and VLDB
    2012 : Windows Server 2012 adds dynamic quorum
    2013 : Windows Server 2012 R2 adds dynamic witness
    2015 : WHEAT weights fast replicas in geo-replicated BFT
    2016 : Flexible Paxos separates election and commit quorums
    2019 : AWARE tunes weights and leader from live latency
    2023 : Weight reassignment shown to be consensus-hard
    2025 : Cabinet reweights Raft every round
    2026 : Orca shrinks election quorums as failures are detected
```

- **Static weights (1979 to 1985).** Gifford's weighted voting let a file suite give fast or reliable copies more votes and size reads and writes separately ([SOSP 1979](https://www.andrew.cmu.edu/course/15-440-sp15/assets/READINGS/gifford79.pdf)). Garcia-Molina and Barbara asked how to choose the votes and showed votes are a strict subset of all quorum families ([JACM 1985](https://www.cs.purdue.edu/homes/bb/cs542-20Spr/readings/reliability/How%20to%20assign%20Votes-JACM-garcia-molina.pdf)).
- **Moving votes after failures (1985 to 1990).** Barbara, Garcia-Molina and Spauster proposed policies that "dynamically reassign votes" when nodes or links fail, letting each node choose its new vote on its own ([Princeton TR, 1985](https://www.cs.princeton.edu/research/techreps/538)). Jajodia and Mutchler's dynamic voting instead keeps one vote per site but counts only the sites that took part in the latest update; the journal version (TODS 1990) extends their 1987 SIGMOD and VLDB papers ([Jajodia and Mutchler](https://cse.iitkgp.ac.in/~agupta/distsys/Voting-Jajodia-Mutchler.pdf)).
- **Clusters (2012 to 2013).** Windows Server 2012 introduced dynamic quorum for failover clusters, and 2012 R2 added a dynamic witness, changing the advice to "ALWAYS configure a witness" ([Microsoft Press MVP blog](https://learn.microsoft.com/en-us/archive/blogs/microsoft_press/from-the-mvps-understanding-the-windows-server-failover-cluster-quorum-in-windows-server-2012-r2)).
- **Geo-replicated BFT (2015 to 2020).** WHEAT added spare replicas and gave the best-connected ones more votes in BFT-SMaRt ([Sousa and Bessani, 2015](https://zenodo.org/records/57942)); AWARE made the choice automatic from measured latencies ([Berger et al.](https://arxiv.org/pdf/2011.01671)).
- **Theory and Raft (2016 to 2026).** [[Flexible Quorums|Flexible Paxos]] (2016) showed only election and commit quorums must meet. Heydari, Silvestre and Bessani proved that general weight reassignment is as hard as consensus (ICDCS 2023). Cabinet (2025) and Orca (2026) brought weights and failure-driven quorums to Raft.

## ***How It Works***
---
*Each design below picks a different thing to vary, votes per node, which nodes count, or both, and pays for it with a different assumption. The worked examples show the arithmetic.*

### Gifford's Weighted Voting

*Votes and the two thresholds let one file suite behave like a single server, a read-one/write-all scheme or anything in between.*

Gifford's paper gives three configurations for three copies, each copy unavailable 1% of the time ([Gifford, 1979](https://www.andrew.cmu.edu/course/15-440-sp15/assets/READINGS/gifford79.pdf)):

| | Votes | $r$ / $w$ | Read latency, blocking | Write latency, blocking |
|---|---|---|---|---|
| Example 1 (copy latencies 75, 65, 65 ms) | $\langle 1, 0, 0 \rangle$ | 1 / 1 | 65 ms, $10^{-2}$ | 75 ms, $10^{-2}$ |
| Example 2 (75, 100, 750 ms) | $\langle 2, 1, 1 \rangle$ | 2 / 3 | 75 ms, $2 \times 10^{-4}$ | 100 ms, $10^{-2}$ |
| Example 3 (75, 750, 750 ms) | $\langle 1, 1, 1 \rangle$ | 1 / 3 | 75 ms, $10^{-6}$ | 750 ms, $3 \times 10^{-2}$ |

Example 1 is a single server with two zero-vote caches. Example 2 puts the weight on the nearby copy so most writes finish at 100 ms without touching the 750 ms copy. Example 3 is read-one/write-all: cheap, very available reads, expensive writes.

Changing $r$, $w$ or the votes is itself a write: the new rules go into the version prefix of a set of copies that is both a write quorum under the old rules and one under the new rules, and readers always discover the newest rules before forming a read quorum. That is the same "commit the change with the old quorum" pattern every later design uses.

### Dynamic Voting: Majority of the Last Survivors

*Instead of a majority of all copies, ask for a majority of the copies that took part in the latest update. The quorum shrinks as failures happen, one update at a time.*

Each copy stores a version number, the **update sites cardinality** $SC$ (how many sites took part in the last update it joined) and, for ties, the **distinguished site** $DS$ (the highest-ranked of those sites in a fixed order). A partition may update if it holds more than half of the $SC$ sites that hold the current version; **dynamic-linear voting** also accepts exactly half if the partition includes $DS$ ([Jajodia and Mutchler, TODS 1990](https://cse.iitkgp.ac.in/~agupta/distsys/Voting-Jajodia-Mutchler.pdf)).

Worked example, five sites ordered A > B > C > D > E:

1. All five update together. $SC = 5$.
2. The network splits {A, B, C} from {D, E}. {A, B, C} holds 3 of 5 current copies, so it updates. Now $SC = 3$ at A, B, C.
3. B crashes. {A, C} holds 2 of 3, so it updates. Now $SC = 2$, $DS = $ A.
4. C crashes. {A} holds exactly 1 of 2 and includes $DS$, so under dynamic-linear voting A alone can still update.

A static majority would have stopped at step 3, since {A, C} is only 2 of 5. The reverse case shows the price: if at step 4 A crashed instead of C, the partition {B, C, D, E} holds four of five sites but only one of the two current copies and not $DS$, so dynamic voting blocks where a static majority would have carried on.

Two assumptions do the work. Updates must be frequent, because $SC$ only shrinks when an update runs, and recovering sites must catch up before they count. The paper found dynamic-linear voting more available than any static scheme, weighted voting included, for four or more sites under its failure model.

### Windows Failover Clustering: Dynamic Quorum in Production

*The longest-running mainstream use of dynamic voting is in Windows Server failover clusters, where it is on by default.*

Microsoft's description: "Whenever surviving nodes successfully verify they're the majority, the definition of majority is updated to be among just the survivors" ([Microsoft Learn, updated Feb 2025](https://learn.microsoft.com/azure-stack/hci/concepts/quorum)). Votes are removed from nodes that leave and given back when they rejoin, and "by default, dynamic quorum management is enabled" ([Windows Server 2012 docs](<https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/jj612870(v=ws.11)>)). Two mechanisms keep the vote total odd:

- **Dynamic quorum** zeroes one node's vote when the count of voters is even and no witness exists. An administrator can mark which node loses its vote first with `LowerQuorumPriorityNodeID`, for example a disaster-recovery node, so the primary site survives a link cut ([Microsoft Press MVP blog](https://learn.microsoft.com/en-us/archive/blogs/microsoft_press/from-the-mvps-understanding-the-windows-server-failover-cluster-quorum-in-windows-server-2012-r2)).
- **Dynamic witness** gives the witness (a disk, file share or cloud blob) a vote only when the node count is even.

| Nodes | Survives one failure | One failure, then another | Two at once |
|---|---|---|---|
| 2 | 50/50 | No | No |
| 2 + witness | Yes | No | No |
| 3 | Yes | 50/50 | No |
| 3 + witness | Yes | Yes | No |

The last column is the catch every dynamic scheme shares. With four nodes, quorum "requires 3 votes", yet "with dynamic quorum, the cluster stays up even if you lose three nodes", provided they fail one after another so the cluster can recount between them. Simultaneous failures leave no time to recount (all quotes [Microsoft Learn](https://learn.microsoft.com/azure-stack/hci/concepts/quorum)).

### WHEAT and AWARE: Weights for Geo-Replicated BFT

*In a wide-area BFT system the slowest replica in a quorum sets the latency. Adding a few spare replicas and giving the best-placed ones extra votes lets quorums finish with nearby nodes.*

WHEAT runs $n = 3f + 1 + \Delta$ replicas, $\Delta$ of them spares. The $2f$ best-connected replicas get $V_{max}$ votes, the rest $V_{min}$, and a quorum needs $Q_v$ votes ([Berger et al., TDSC 2020](https://arxiv.org/pdf/2011.01671)):

$$
V_{min} = 1 \qquad V_{max} = 1 + \frac{\Delta}{f} \qquad Q_v = 2(f + \Delta) + 1
$$

In plain English: a quorum is between $2f + 1$ and $n - f$ replicas, smaller when it is made of the heavy ones.

Worked example, $f = 1$, $\Delta = 1$, so $n = 5$: two replicas weigh 2, three weigh 1, total 7, and $Q_v = 5$. The two heavy replicas plus any light one make a quorum of 3 nodes ($2 + 2 + 1 = 5$); without both heavy replicas it takes 4 ($2 + 1 + 1 + 1$). Any two quorums share at least $5 + 5 - 7 = 3$ votes, more than the 2 votes one faulty replica can hold, so they share a correct replica, as [[Byzantine Fault Tolerance]] requires.

AWARE automates the choice. Replicas measure one-way latencies with challenge numbers so a faulty replica can't fake being fast, order those measurements through the log so everyone holds the same latency matrix, and run the same deterministic search over weight layouts and leader positions. They switch only when the predicted gain beats a threshold, to avoid flapping. On five AWS regions with $f = 1$, the best layout was 38.7% faster than the median layout and 63.9% faster than the worst, and in a Hyperledger Fabric ordering service median latency seen from Sydney fell from 830 ms to 579 ms ([Berger et al.](https://arxiv.org/pdf/2011.01671)). Crashed replicas report infinite latency, so their heavy votes move elsewhere.

### Cabinet: Reweighting Every Round

*Cabinet gives a Raft cluster geometric weights and hands the biggest ones to whoever answered fastest last round, so commits can finish with the $t + 1$ fastest nodes.*

The application picks a failure threshold $1 \le t \le \lfloor (n-1)/2 \rfloor$. Weights form a geometric sequence $r^{n-1}, \dots, r, 1$ with $1 < r < 2$, and the consensus threshold is half the total, $CT = W/2$. The weights must satisfy ([Zhang et al., PVLDB 2025](https://www.vldb.org/pvldb/vol18/p1439-zhang.pdf)):

$$
\sum_{i=1}^{t} w_{(i)} \;<\; CT \;<\; \sum_{i=1}^{t+1} w_{(i)}
$$

In plain English: the $t + 1$ heaviest nodes (the **cabinet**) can commit alone, but the $t$ heaviest cannot, so losing any $t$ nodes still leaves enough weight, and the nodes outside the cabinet can never reach $CT$ by themselves.

Worked example, $n = 5$, $t = 1$, $r = 1.5$: weights 5.06, 3.38, 2.25, 1.5, 1 sum to 13.19, so $CT = 6.59$. The leader alone (5.06) is short; the leader plus the next fastest (8.44) is enough. If the leader fails, the other four hold 8.13 and can still commit.

Each round the leader sends every follower its new weight in AppendEntries, tagged with a weight clock. Replies are ranked by arrival: the first follower to answer gets the second-highest weight next round, and so on, and the update takes effect only if the entry commits. Elections keep Raft's rules but need $n - t$ votes, which overlap any commit set of $t + 1$ or more nodes. On 50 heterogeneous nodes running YCSB-A over MongoDB, Cabinet reached 27,999 TPS against Raft's 10,136.

The critique: with elections at $n - t$ and commits at $t + 1$, the scheme is a [[Flexible Quorums|flexible quorum]], and "flexible Paxos already uses the fastest t+1 responses, without bothering with weights". Weighted commit quorums also intersect each other, which Raft's leader rule already makes unnecessary, and reweighting every round adds per-slot state ([Demirbas, Aug 2025](https://muratbuffalo.blogspot.com/2025/08/cabinet-dynamically-weighted-consensus.html)). Where weights could still earn their keep, he suggests, is in quorums designed only for election-commit overlap, weighted by failure probability, or smaller read quorums for follower reads.

### Orca: Election Quorums That Shrink

*Orca keeps a small fixed commit quorum and lets the election quorum shrink as the leader detects failed nodes, so the cluster survives more failures as long as they come in small bursts.*

Orca assumes at most $k$ nodes fail within a **failure window**, a stretch too short to detect the first failure before the $k$-th. The commit quorum is fixed at $k + 1$; the election quorum depends on the set $F_d$ of detected failures ([Dharmawan, Annigeri, Amiri, PVLDB 2026](https://www.vldb.org/pvldb/vol19/p3565-dharmawan.pdf)):

$$
\lvert Q_r \rvert = k + 1 \qquad \lvert Q_e \rvert = n - k - \lvert F_d \rvert \qquad \lvert Q_e \rvert + \lvert F_d \rvert + \lvert Q_r \rvert = n + 1
$$

In plain English: the nodes known to be down are excluded from both quorums, and among the rest an election quorum and a commit quorum still overlap by one.

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> LeaderSuspects : retries exceed threshold
    LeaderSuspects --> Failed : FailureDetection entry applied
    Failed --> Recovering : leader hears from node again
    Recovering --> Active : RecoveryDetection entry commits
    note right of Failed : not counted in election or commit quorums
```

Worked example, $n = 7$, $k = 2$: commits need 3 nodes, elections initially $7 - 2 - 0 = 5$. Two nodes crash; the leader retries each three times, then appends FailureDetection entries, which commit with 3 nodes. Now $\lvert F_d \rvert = 2$ and elections need 3 of the 5 remaining voters ($3 + 2 + 3 = 8 = n + 1$). After a third and a fourth detected failure, elections need 2 and then 1, and commits still have the 3 live nodes they need. Orca keeps going until $n - k - 1 = 4$ nodes have failed, against $k$ for FlexiRaft and $\lfloor n/2 \rfloor$ for Raft.

Safety does not depend on $k$: moving to a new configuration takes a commit quorum, so nodes still on an old configuration can gather at most $n - \lvert F_d \rvert - \lvert Q_r \rvert$ votes, fewer than the old election quorum. What $k$ buys is liveness. In local tests Orca stopped only after 5 leader failures, against 3 for FlexiRaft and 4 for Raft. Its limits are the dynamic-voting ones again: more than $k$ simultaneous failures that include the leader can halt it, and recovering nodes don't vote until their recovery entry commits, which can stall cases FlexiRaft would survive.

### Stake-Weighted BFT

*In [[Proof-of-Stake Consensus|proof-of-stake]] chains the weights are money, not speed. The overlap rule is the same, with a two-thirds threshold.*

CometBFT, the consensus engine behind Cosmos chains, counts votes by validator voting power. A block commits with precommits from "more than 2/3" of the voting power, proposers are picked "in proportion to their voting power", and safety assumes less than a third of voting power is Byzantine ([CometBFT spec](https://docs.cosmos.network/cometbft/next/spec/consensus/Byzantine-Consensus-Algorithm)). Two sets each holding more than $2/3$ of the power share more than $1/3$, which must include honest power. Weights change as stake moves, through the chain's own committed transactions, so each change is ordered by the same consensus it affects.

### Changing Weights Is Itself a Consensus Problem

*You cannot move votes around in the background and hope replicas agree. Every design above routes weight changes through the log for a reason.*

Heydari, Silvestre and Bessani define weight reassignment for a weighted-majority storage system with fixed membership and fault threshold $f$, requiring that any $f$ servers always hold less than half the total weight ([ICDCS 2023, extended version](https://arxiv.org/html/2306.03185v2)):

- **General reassignment is consensus-hard,** so it can't be solved in an asynchronous system with failures.
- **Pairwise transfers** that keep the total constant are consensus-hard too.
- **A restricted variant is solvable without consensus:** only a server may give away its own weight, and every server keeps at least $W_0 / (2(n-f))$ of the initial total $W_0$. With $f = 2$ and $n = 7$ that floor is $0.7$ of an initial weight of 7. They use it to build dynamic-weighted atomic storage on top of ABD.

That result explains the designs: Cabinet commits weight changes atomically with log entries, AWARE orders latency reports through consensus and computes the same answer everywhere, Orca commits FailureDetection entries, and Gifford writes new rules with an old quorum.

## ***Where It Is Now***
---
*As of November 2026, weights are routine where they mean stake (BFT chains) or administrative votes (Windows clusters), and dynamic recounting of the majority is the default in Windows Server failover clusters. Per-round weights for Raft and Paxos remain research prototypes.*

| Where | What varies | Status, Nov 2026 |
|---|---|---|
| Windows Server failover clusters | Node and witness votes, recounted among survivors | On by default since 2012 (quorum) and 2012 R2 (witness); docs updated Feb 2025 ([Microsoft](https://learn.microsoft.com/azure-stack/hci/concepts/quorum)) |
| CometBFT and Cosmos chains | Validator voting power | Production; commit at more than two thirds of power ([spec](https://docs.cosmos.network/cometbft/next/spec/consensus/Byzantine-Consensus-Algorithm)) |
| BFT-SMaRt with WHEAT and AWARE | Votes per replica, leader placement | Research system; AWARE evaluated in a Hyperledger Fabric ordering service ([TDSC 2020](https://arxiv.org/pdf/2011.01671)) |
| Cabinet | Per-round weights in Raft | PVLDB 2025 prototype in Go; code on GitHub; disputed benefit over flexible quorums ([Demirbas](https://muratbuffalo.blogspot.com/2025/08/cabinet-dynamically-weighted-consensus.html)) |
| WOC | Per-object weights with a leaderless fast path | arXiv, Dec 2025; reports up to about 4x Cabinet's throughput at low conflict, below it above roughly 75% conflict ([Fonseca and Zhang](https://arxiv.org/html/2512.20485v1)) |
| Orca | Election quorum vs detected failures | PVLDB 2026 prototype on Raft ([Dharmawan et al.](https://www.vldb.org/pvldb/vol19/p3565-dharmawan.pdf)) |
| Kafka KRaft "dynamic quorum" | Membership, not weights | Production since 3.9; see [[Reconfiguration]] |

Two observations as of late 2026:

- **Production prefers fixed shapes.** The systems in [[Flexible Quorums]] (FlexiRaft, Vitess durability policies) and [[Witness Replicas]] vary *where* quorums sit, by region or role, and keep the rules static. This run found no public documentation of run-time vote weights in a mainstream Raft or Paxos database.
- **Research has shifted from "can it be safe" to "is it worth it".** Cabinet's reception, Orca's emphasis on liveness rather than speed, and WOC's per-object approach all point to the same question: what does a weight buy that taking the fastest replies, or moving the leader, doesn't?

## ***Trade-offs & Open Problems***
---
*Weights and dynamic quorums trade a simple rule for a cleverer one plus an assumption. The assumption is usually about how failures arrive, and it fails exactly in the correlated outages you most care about.*

| Choice | Gains | Pays |
|---|---|---|
| Static weights (Gifford, Windows node votes) | Encodes known differences in reliability or location; tie-breaks even splits | Weights go stale as hardware and networks change; a heavy node failing takes many votes with it |
| Latency-driven weights (WHEAT, AWARE, Cabinet) | Commits finish with the fastest nodes | Measurement and reweighting overhead; weights must be agreed through consensus; risk of flapping |
| Recount among survivors (dynamic voting, Windows, Orca) | Survives far more failures if they are spread out | Simultaneous failures still stop the cluster; recovering nodes wait before they count |
| Stake weights (CometBFT) | Ties influence to economic stake | Safety assumes less than a third of *stake*, not of nodes, is faulty |

Open problems:

- **Is it more than flexible quorums?** For crash-fault consensus with a strong leader, election-commit overlap is the only overlap needed, and taking the fastest $t + 1$ replies already gets most of the latency win ([[Flexible Quorums]]). The open question is whether weights help reads, failure-probability-aware quorums or BFT, where commit quorums must overlap each other.
- **Correlated failure.** A failure window of $k$ (Orca) or "one after another" (Windows) assumes independent failures. Racks, zones and power domains fail together; Orca's authors advise sizing $k$ by failure domain ([[Zonal Isolation and Cell-Based Architecture]]).
- **Fast is not the same as reliable.** Weighting by recent latency hands votes to the nodes that answered quickly, not the ones least likely to crash; Cabinet's own authors note fast nodes may not stay cabinet members on complex networks.
- **False detections.** Orca's detection is passive and resolved through elections; a node wrongly marked failed shrinks quorums and then has to wait to rejoin. How aggressive to make the detector is the same question as in [[Gossip and Membership]] and [[Leases and Fencing]].
- **Verification.** Each scheme adds per-round state that interacts with elections and log matching. TLA+ specs exist for flexible Paxos and Raft but, as far as found, not for Cabinet or Orca ([[Formal Methods in Practice]], [[Deterministic Simulation Testing]]).

## ***Resources***
---
*Read Gifford for the arithmetic, Jajodia and Mutchler for dynamic voting, then the Windows quorum page for how it looks in production. For consensus, read AWARE, then Cabinet together with Demirbas's critique, then Orca.*

- [Weighted Voting for Replicated Data](https://www.andrew.cmu.edu/course/15-440-sp15/assets/READINGS/gifford79.pdf): David Gifford, SOSP 1979.
- [How to Assign Votes in a Distributed System](https://www.cs.purdue.edu/homes/bb/cs542-20Spr/readings/reliability/How%20to%20assign%20Votes-JACM-garcia-molina.pdf): Garcia-Molina and Barbara, JACM 1985. Coteries, domination, why six nodes is where votes stop being enough.
- [Policies for Dynamic Vote Reassignment](https://www.cs.princeton.edu/research/techreps/538): Barbara, Garcia-Molina, Spauster, Princeton TR, 1985.
- [Dynamic Voting Algorithms for Maintaining the Consistency of a Replicated Database](https://cse.iitkgp.ac.in/~agupta/distsys/Voting-Jajodia-Mutchler.pdf): Jajodia and Mutchler, ACM TODS 1990.
- [Understanding cluster and pool quorum](https://learn.microsoft.com/azure-stack/hci/concepts/quorum): Microsoft Learn; and the [MVP explainer](https://learn.microsoft.com/en-us/archive/blogs/microsoft_press/from-the-mvps-understanding-the-windows-server-failover-cluster-quorum-in-windows-server-2012-r2) on dynamic quorum and witness history.
- [Separating the WHEAT from the Chaff](https://zenodo.org/records/57942): Sousa and Bessani, 2015.
- [AWARE: Adaptive Wide-Area Replication for Fast and Resilient Byzantine Consensus](https://arxiv.org/pdf/2011.01671): Berger, Reiser, Sousa, Bessani, IEEE TDSC 2020.
- [How Hard is Asynchronous Weight Reassignment?](https://arxiv.org/html/2306.03185v2): Heydari, Silvestre, Bessani, ICDCS 2023.
- [Cabinet: Dynamically Weighted Consensus Made Fast](https://www.vldb.org/pvldb/vol18/p1439-zhang.pdf): Zhang et al., PVLDB 2025; read with [Murat Demirbas's review](https://muratbuffalo.blogspot.com/2025/08/cabinet-dynamically-weighted-consensus.html).
- [WOC: Dual-Path Weighted Object Consensus Made Efficient](https://arxiv.org/html/2512.20485v1): Fonseca and Zhang, arXiv 2025.
- [Orca](https://www.vldb.org/pvldb/vol19/p3565-dharmawan.pdf): Dharmawan, Annigeri, Amiri, PVLDB 2026.
- [CometBFT Byzantine consensus algorithm](https://docs.cosmos.network/cometbft/next/spec/consensus/Byzantine-Consensus-Algorithm): voting-power quorums in production.

## ***Related Notes***
---
*Weighted and dynamic quorums are flexible quorums that change at run time, which makes them reconfiguration problems too.*

- [[Flexible Quorums]] — Which overlaps safety needs; the baseline these schemes are measured against.
- [[Reconfiguration]] — Changing members or quorum rules safely; KRaft's "dynamic quorum".
- [[Replication]] — Gifford's quorum inequality and quorum replication in general.
- [[Witness Replicas]] — Voters without data, and Gifford's zero-vote copies.
- [[Paxos]] — The overlap argument weighted quorums preserve.
- [[Raft]] — The base for Cabinet and Orca.
- [[Byzantine Fault Tolerance]] — Why BFT quorums must overlap in a correct node; WHEAT and stake weights.
- [[Gray and Fail-Slow Failures]] — Slow nodes, the motivation for latency weights.
- [[Tail Latency and Hedging]] — Waiting for the $k$-th fastest reply.
- [[Gossip and Membership]] — Failure detection, which dynamic quorums depend on.
- [[Zonal Isolation and Cell-Based Architecture]] — The correlated failures that break "one at a time".
- [[Formal Methods in Practice]] — Specs for quorum rules.
- [[Wide-Area Consensus]] — Leader placement, zone quorums and local reads across regions, including Beware.
- [[Heterogeneous Quorum Systems]] — Instead of unequal votes in one system, each node declares its own quorums (Stellar, XRP Ledger UNLs).
- [[Proof-of-Stake Consensus]] — Stake weights in depth: CometBFT voting power, Ethereum's Casper FFG, slashing and validator-set churn.
- [[DAO Governance Attacks]] — What a weighted quorum is worth when anyone can buy the weight and nothing bounds the bad share.
- [[Inactivity Leak Attacks and Partition Safety]] — What a dynamic quorum does in a partition: each side shrinks the other until both reach two thirds.
- [[Orbit and Validator Set Rotation]] — A stake-weighted quorum with a seat cap: Ethereum's top-balance core plus sampled orbit seats, and how rotation shrinks quorum overlap.
