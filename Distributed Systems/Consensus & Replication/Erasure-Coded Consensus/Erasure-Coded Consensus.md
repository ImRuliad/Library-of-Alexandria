---
aliases:
  - Erasure-Coded Raft
  - Coded Consensus
  - RS-Paxos
  - CRaft
  - FlexRaft
tags:
  - distributed-systems
  - consensus
  - replication
  - erasure-coding
  - raft
  - paxos
  - bandwidth
status: complete
sources:
  - https://madsys.cs.tsinghua.edu.cn/publication/when-paxos-meets-erasure-code-reduce-network-and-storage-cost-in-state-machine-replication/HPDC2014-mu.pdf
  - https://www.usenix.org/conference/fast20/presentation/wang-zizhong
  - https://files.usenix.org/s3fs-public/cdn/fast20-wang_zizhong.pdf
  - https://scholars.cityu.edu.hk/en/publications/adaptive-erasure-coded-data-maintenance-for-consensus-in-distribu/
  - https://www.cse.cuhk.edu.hk/~pclee/www/pubs/icpp23.pdf
  - https://www.cse.cuhk.edu.hk/~pclee/www/pubs/tpds24flexraft.pdf
  - https://arxiv.org/html/2509.07157v1
  - https://www.arxiv.org/abs/2509.07157
  - https://arxiv.org/abs/2603.24761
  - https://arxiv.org/pdf/2603.24761
  - https://arxiv.org/html/2603.24761v1
  - https://arxiv.org/html/2603.11797
  - https://www.usenix.org/conference/nsdi22/presentation/yang
  - https://arxiv.org/abs/2608.15469
  - https://arxiv.org/pdf/2608.15469
created: 2026-12-12
updated: 2026-12-25
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Fragments Instead of Copies|Fragments Instead of Copies]]
    - [[#The Overlap Rule|The Overlap Rule]]
    - [[#Two Costs to Count|Two Costs to Count]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#RS-Paxos, Bigger Quorums|RS-Paxos, Bigger Quorums]]
    - [[#CRaft, Coded or Full Copies|CRaft, Coded or Full Copies]]
    - [[#HRaft and FlexRaft, Degrading Gradually|HRaft and FlexRaft, Degrading Gradually]]
    - [[#Crossword, Choosing Per Entry|Crossword, Choosing Per Entry]]
    - [[#eAID, Send Extra Then Prune|eAID, Send Extra Then Prune]]
    - [[#Worked Example, One Slow Follower in a 5-Node Group|Worked Example, One Slow Follower in a 5-Node Group]]
    - [[#Leader Change, Reads and Snapshots|Leader Change, Reads and Snapshots]]
    - [[#Byzantine Settings and the Carnot Bound|Byzantine Settings and the Carnot Bound]]
    - [[#The Protocols Side by Side|The Protocols Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Classic consensus ships and stores every log entry in full on every server. Erasure-coded consensus sends each server a fragment instead, which cuts leader bandwidth and log storage by roughly the code rate, but a later leader now needs several fragments, not one copy, so every protocol in this family is a different answer to "what happens when servers are slow or down?"*

- **The one rule:** any committed entry must be rebuildable from whatever survives, so every commit quorum and every recovery quorum must overlap in at least $k$ distinct fragments, where $k$ is how many fragments the code needs. Paxos and [[Raft]] are the case $k = 1$.
- **The answers so far:** shrink fault tolerance and grow quorums ([RS-Paxos, HPDC 2014](https://madsys.cs.tsinghua.edu.cn/publication/when-paxos-meets-erasure-code-reduce-network-and-storage-cost-in-state-machine-replication/HPDC2014-mu.pdf)); code only when everyone is up and fall back to full copies otherwise ([CRaft, FAST 2020](https://www.usenix.org/conference/fast20/presentation/wang-zizhong)); weaken the code step by step as servers fail ([FlexRaft, ICPP 2023](https://www.cse.cuhk.edu.hk/~pclee/www/pubs/icpp23.pdf)); pick shards per server against quorum size per entry ([Crossword, 2025](https://arxiv.org/html/2509.07157v1)); or send extra fragments up front and delete them once everyone answers ([eAID, formerly Rafture, 2026](https://arxiv.org/abs/2603.24761)).
- **The payoff:** CRaft saved 66% of storage and cut write latency by up to 60.8% against Raft on EC2 ([Wang et al.](https://www.usenix.org/conference/fast20/presentation/wang-zizhong)); Crossword reports 1.32x TPC-C throughput inside a patched CockroachDB ([Hu et al.](https://arxiv.org/html/2509.07157v1)).
- **As of December 2026:** every system here is a research prototype; none of the papers reports a production deployment. The newest work moves the idea to Byzantine settings (eAVID, August 2026) and proves lower bounds on how little a BFT leader can send ([Carnot bound, 2026](https://arxiv.org/html/2603.11797)).

## ***The Problem***

---

*When entries are large, the leader's outgoing link, not the consensus logic, sets throughput. Full replication multiplies every byte by the number of followers, on the wire and on disk.*

In a 5-server [[Raft]] group the leader sends each 1 MB entry to four followers: 4 MB out of one network card per 1 MB of client data, and 5 MB of log on disk across the group. With large values (objects, blobs, big batches) that fan-out is the bottleneck. [[Scaling Replicated State Machines]] covers the generic fixes (batching, relays, separating data from ordering). [[Erasure Coding]] offers a sharper one: split the entry into $k$ pieces, add parity, and send each server a piece. With $k = 3$ the leader sends 4 × 1/3 MB ≈ 1.33 MB instead of 4 MB.

The catch is that consensus safety rests on a single overlapping server having the whole value. RS-Paxos's authors state the cost plainly: coding cuts network transmission and disk I/O, but at the price of tolerating fewer failures ([Mu et al., HPDC 2014](https://madsys.cs.tsinghua.edu.cn/publication/when-paxos-meets-erasure-code-reduce-network-and-storage-cost-in-state-machine-replication/HPDC2014-mu.pdf)). Every later design tries to keep the savings without paying that price, and the question this note answers is how each one does it and what it costs instead.

## ***Foundations***

---

*Three ideas carry the whole family: an $(k, m)$ code rebuilds data from any $k$ of $k + m$ fragments; quorums must overlap in $k$ fragments, not one server; and cost is counted as bytes the leader sends plus bytes the group stores.*

### Fragments Instead of Copies

A Reed-Solomon code with parameters $(k, m)$ turns an entry of size $B$ into $k + m$ fragments of size $B/k$, and any $k$ of them rebuild the entry (details in [[Erasure Coding]]). CRaft, for example, used RS(3, 2) for 5 servers and RS(3, 4) for 7, so each server holds one third of each entry ([Wang et al., FAST 2020](https://files.usenix.org/s3fs-public/cdn/fast20-wang_zizhong.pdf)). A full copy is the degenerate code $k = 1$.

### The Overlap Rule

In Paxos and Raft, a value is chosen when a majority stores it, and a new leader asks a majority before acting. Two majorities of $N = 2F + 1$ share at least one server, which holds the whole value. With fragments, that one server holds only $1/k$ of it. The general condition, which every protocol below satisfies in its own way, is:

$$
\left|\; \bigcup_{s \,\in\, Q_c \cap Q_r} \mathrm{frag}(s) \;\right| \;\ge\; k \quad \text{for every commit quorum } Q_c \text{ and recovery quorum } Q_r
$$

When each server holds $c$ distinct fragments and no two servers hold the same one, this becomes

$$
c \cdot \big(|Q_c| + |Q_r| - N\big) \;\ge\; k
$$

*In words:* the servers a new leader is guaranteed to hear from, that also stored the entry, must between them hold enough different fragments to decode it.

*Worked check,* $N = 5$, $F = 2$, recovery from a majority $|Q_r| = 3$:

| Scheme | $k$ | Fragments per server $c$ | Commit quorum $\lvert Q_c\rvert$ | $c \cdot (\lvert Q_c\rvert + \lvert Q_r\rvert - N)$ |
|---|---|---|---|---|
| Raft (full copies) | 1 | 1 | 3 | 1 × 1 = 1 ≥ 1 |
| CRaft, coded path | 3 | 1 | 5 | 1 × 3 = 3 ≥ 3 |
| FlexRaft with 1 server down | 2 | 1 | 4 | 1 × 2 = 2 ≥ 2 |
| Crossword, 2 shards each | 3 | 2 | 4 | 2 × 2 = 4 ≥ 3 |
| eAID middle tier | 3 | 2 | 4 | 2 × 2 = 4 ≥ 3 |

RS-Paxos does not keep the majority recovery quorum: it grows both quorums instead ($|Q_r| = |Q_c| = 4$, $1 \times 3 = 3 \ge 3$), which is exactly why it tolerates fewer failures. The same overlap reasoning, applied to read and write quorums of different sizes, is the subject of [[Flexible Quorums]].

### Two Costs to Count

The FlexRaft paper normalizes cost per byte of entry, with $f$ servers down and the leader keeping a full copy ([Zhang, Kang, Lee, ICPP 2023](https://www.cse.cuhk.edu.hk/~pclee/www/pubs/icpp23.pdf)):

$$
\text{network} = \frac{N - f - 1}{k}, \qquad \text{storage} = \frac{N - f - 1}{k} + 1
$$

*In words:* each live follower gets $1/k$ of the entry, and the leader keeps all of it. For $N = 5$, $f = 0$, $k = 3$: network $4/3 \approx 1.33$ and storage $\approx 2.33$, against 4 and 5 for Raft.

## ***How We Got Here***

---

*The idea started as Paxos with a weaker guarantee, was made safe for Raft with a fallback, then spent five years removing the cost of that fallback. Since 2022 the same tools have spread to Byzantine protocols, where bandwidth is the main limit on throughput.*

```mermaid
timeline
    title Erasure coding inside consensus
    2005 : Cachin and Tessaro, erasure-coded asynchronous dispersal
    2014 : RS-Paxos, coded Paxos with bigger quorums
    2020 : CRaft, coded Raft with full-copy fallback
    2021 : HRaft, extra fragments on healthy servers
    2022 : DispersedLedger, agree first and download later
    2023 : FlexRaft, the code weakens as servers fail
    2025 : Crossword, shards per server chosen per entry
    2026 : Rafture renamed eAID, send extra then prune
         : Carnot bound on BFT leader bandwidth
         : eAVID brings pruning to Byzantine dispersal
```

- **2014, RS-Paxos** (Mu, Chen, Wu, Zheng, Tsinghua; HPDC) showed coded Paxos could save over 50% of network transmission and disk I/O if the group tolerates one fewer failure ([paper](https://madsys.cs.tsinghua.edu.cn/publication/when-paxos-meets-erasure-code-reduce-network-and-storage-cost-in-state-machine-replication/HPDC2014-mu.pdf)).
- **2020, CRaft** (Wang et al., Tsinghua; FAST) kept Raft's full fault tolerance by switching between coded and complete-entry replication ([paper](https://files.usenix.org/s3fs-public/cdn/fast20-wang_zizhong.pdf)).
- **2021, HRaft** (Jia, Xu, Sung, Mostafa; SRDS short paper) proposed degrading gradually by placing extra coded blocks on healthy servers instead of falling back to full copies ([record](https://scholars.cityu.edu.hk/en/publications/adaptive-erasure-coded-data-maintenance-for-consensus-in-distribu/)).
- **2022, DispersedLedger** (Yang, Park, Alizadeh, Kannan, Tse; NSDI) applied coded dispersal to asynchronous BFT: nodes agree on blocks before downloading them, reporting about 2x HoneyBadger's throughput and 74% lower latency on a wide-area deployment ([NSDI](https://www.usenix.org/conference/nsdi22/presentation/yang)).
- **2023, FlexRaft** (Zhang, Kang, Lee; ICPP) picked the largest $k$ the live servers allow ([paper](https://www.cse.cuhk.edu.hk/~pclee/www/pubs/icpp23.pdf)); a journal extension added FlexRaft+, which recovers a failed server without re-encoding ([extended paper](https://www.cse.cuhk.edu.hk/~pclee/www/pubs/tpds24flexraft.pdf)).
- **2025, Crossword** (Hu, Chen, Arpaci-Dusseau, Arpaci-Dusseau; arXiv, September 8) made shards-per-server a per-entry choice and ported it to CockroachDB ([arXiv](https://www.arxiv.org/abs/2509.07157)).
- **2026, Rafture → eAID** (Kerur, Agrawal, Malkhi, Reiter, later with Wieder; UCSB and Duke; arXiv v1 March 25 as "Rafture", v2 June 2 as "eAID") sends extra fragments when it expects stragglers and prunes them later ([arXiv](https://arxiv.org/abs/2603.24761)). The **Carnot bound** (Lewis-Pye and O'Grady) gave lower bounds for coded BFT dissemination ([arXiv](https://arxiv.org/html/2603.11797)), and **eAVID** (Kerur, Malkhi, Reiter; August 16, revised October 8) carried eAID's pruning into Byzantine dispersal ([arXiv](https://arxiv.org/abs/2608.15469)).

## ***How It Works***

---

*Each protocol below changes one thing: the quorum size, the fallback, the code, the per-entry choice, or what happens after commit. The worked example at the end shows why the newest ones focus on a single slow follower rather than on failures.*

### RS-Paxos, Bigger Quorums

RS-Paxos keeps Paxos's two phases and changes what is stored ([Mu et al.](https://madsys.cs.tsinghua.edu.cn/publication/when-paxos-meets-erasure-code-reduce-network-and-storage-cost-in-state-machine-replication/HPDC2014-mu.pdf)):

- **Phase 1:** the proposer collects $Q_R$ promises; each carries the acceptor's highest-ballot coded piece. If enough pieces of one value are present, the proposer must re-propose it; otherwise it may propose its own.
- **Phase 2:** the proposer encodes the value with a code needing $X$ pieces and sends each acceptor a $1/X$ piece; the value is chosen at $Q_W$ acknowledgements.
- **Quorum sizing:** the paper sets $Q_R + Q_W - X = N$, giving fault tolerance $F = \min(Q_R, Q_W) - X$, best when $Q_R = Q_W$.

CRaft's authors restate the tolerance as $F - (k-1)/2$ for $N = 2F + 1$ ([Wang et al.](https://files.usenix.org/s3fs-public/cdn/fast20-wang_zizhong.pdf)). *Worked example,* $N = 5$, $X = 3$: both quorums are 4, so one failure stops progress where Raft would survive two. On EC2 with $N = 5$, $Q = 4$, $X = 3$, RS-Paxos reported up to about 2.5x write throughput for large objects and up to 30% lower latency, with read performance about equal to Paxos. A view change that alters $N$ can force re-coding, for example from $\theta(3, 5)$ to $\theta(4, 6)$ when a sixth server joins ([Mu et al.](https://madsys.cs.tsinghua.edu.cn/publication/when-paxos-meets-erasure-code-reduce-network-and-storage-cost-in-state-machine-replication/HPDC2014-mu.pdf); see [[Reconfiguration]]).

### CRaft, Coded or Full Copies

CRaft keeps Raft's majority quorums and puts the extra overlap into the commit step instead ([Wang et al., FAST 2020](https://files.usenix.org/s3fs-public/cdn/fast20-wang_zizhong.pdf)):

1. From its latest heartbeat replies, the leader estimates how many servers are reachable. If at least $F + k$, it tries the coded path; if not, it sends complete entries.
2. **Coded path:** the entry commits once at least $F + k$ servers store a fragment. If that fails, the leader retries with complete entries.
3. **Complete path:** the entry commits at $F + 1$ full copies, exactly as in Raft.

The decision is made per entry. With $N = 5$, $k = 3$, the coded path needs all 5 servers ($F + k = 5$); with $N = 7$, $k = 3$, it needs 6 of 7. In the EC2 experiments, RS-Raft (an RS-Paxos-style Raft) tolerated 1 failure at $N = 5$ and 2 at $N = 7$, where CRaft tolerated 2 and 3; at 5 healthy servers out of 7, CRaft fell back to full copies and its throughput dropped. Headline numbers: 66% less storage, up to 60.8% lower write latency (20% to 45% at $N = 5$), and about 180% ($N = 5$) to 250% ($N = 7$) higher peak write throughput than Raft. The Raft leader sent about 2.5x the bytes CRaft's did at $N = 7$, against an ideal of about 3x for $k = 3$ (same source).

### HRaft and FlexRaft, Degrading Gradually

CRaft's fallback is all or nothing: lose one server too many and costs jump to plain Raft's. FlexRaft's authors note it "switches to full-copy replication when the number of failed servers is larger than N − F − k" ([Zhang et al.](https://www.cse.cuhk.edu.hk/~pclee/www/pubs/icpp23.pdf)).

- **HRaft** (SRDS 2021) keeps a fixed $k$ but stores additional coded blocks on healthy servers when some fail, so the fallback is gradual ([abstract](https://scholars.cityu.edu.hk/en/publications/adaptive-erasure-coded-data-maintenance-for-consensus-in-distribu/)). The short paper reports no measurements.
- **FlexRaft** (ICPP 2023) changes $k$ itself. With $N' = N - f$ live servers it uses $k = N' - F$ and $m = N - k$, the largest $k$ for which $F + k$ servers can still store a chunk. For $N = 5$: RS(3, 2) with no failures, RS(2, 3) with one, full copies with two. The leader encodes with the current $k$; if fewer than $F + k - 1$ followers succeed, it lowers $k$, re-encodes and retries, down to $k = 1$. A follower overwrites a stored chunk only with one from a smaller $k$, so stale chunks never replace newer ones ([Zhang et al.](https://www.cse.cuhk.edu.hk/~pclee/www/pubs/icpp23.pdf)).

On Alibaba Cloud at 1 Gbps with $N = 7$ and two failures, FlexRaft cut commit latency by 44.51% against CRaft and 19.37% against HRaft; with one failure, by 61.20% and 14.26%. The journal version's FlexRaft+ avoids re-encoding healthy servers' chunks after a failure and cut commit latency a further 21.71% when a server fails ([extended paper](https://www.cse.cuhk.edu.hk/~pclee/www/pubs/tpds24flexraft.pdf)).

*Cost for* $N = 5$ *by failures, using the formulas in Foundations:*

| Servers down $f$ | Raft (network / storage) | CRaft | FlexRaft |
|---|---|---|---|
| 0 | 4 / 5 | 1.33 / 2.33 ($k = 3$) | 1.33 / 2.33 ($k = 3$) |
| 1 | 3 / 4 | 3 / 4 (falls back) | 1.5 / 2.5 ($k = 2$) |
| 2 | 2 / 3 | 2 / 3 (falls back) | 2 / 3 ($k = 1$) |

### Crossword, Choosing Per Entry

Crossword (UW-Madison) treats the code and the quorum as a dial set per log instance ([Hu et al.](https://arxiv.org/html/2509.07157v1)). With $n$ servers, majority $m = \lceil n/2 \rceil$, a code with $m$ data shards, $c$ shards per server assigned round-robin (server $s$ gets shards $s$ to $s + c - 1$, wrapping) and quorum $q$, fault tolerance stays at the classic level whenever

$$
n \;\ge\; q \;\ge\; m \quad\text{and}\quad q + c \;\ge\; n + 1
$$

*In words:* fewer shards per server needs a bigger quorum, and the line $q + c = n + 1$ lists the cheapest valid pairs. For $n = 5$: $(c, q) = (1, 5), (2, 4), (3, 3)$. $c = 1$ is RS-Paxos-like with all servers required; $c = 3$ is a full copy with a majority.

The leader fits a per-follower latency model $t_s(v) = d_s + v / b_s$ (fixed delay plus size over bandwidth) over a 2-second sliding window, and for each entry of size $v_p$ picks the $c$ whose $(q-1)$-th fastest predicted reply is earliest. Small entries on fast links get full copies; big entries on slow links get small shards. After commit, followers lazily gossip to fill in missing shards so a future leader rarely has to reconstruct. Results: up to 2.3x over MultiPaxos/Raft and 1.9x over RS-Paxos/CRaft under changing workloads; 38% less log storage at 64 KB values; and in CockroachDB v24.3 (about 1.6k changed lines, with size thresholds of 4 KB and 8 KB instead of the model), 1.32x aggregate TPC-C throughput with 5-way replication. Failover takes about 2x longer than classic protocols, but less than RS-Paxos and CRaft (same source). The full $(c, q)$ trade-off also appears in [[Flexible Quorums]].

### eAID, Send Extra Then Prune

eAID (first posted as Rafture) fixes the code and varies how many fragments each server gets ([Kerur et al.](https://arxiv.org/pdf/2603.24761)):

- **One code for everything.** The leader encodes each entry into $(F+1) \times N$ distinct fragments of size $B/(F+1)$, any $F + 1$ of which rebuild it, split into $N$ disjoint sets of $F + 1$.
- **Send for the failures you expect.** If the leader expects $F + t'$ responsive servers, it sends each $f_{per} = \lceil (F+1)/t' \rceil$ fragments and commits at $F + t'$ acknowledgements, keeping $f_{per} \cdot t' \ge F + 1$. In the Raft integration the tiers are $(N, 1)$, $(\lceil 3N/4 \rceil, 2)$ and $(F+1, F+1)$, stepping down on timeout.
- **Prune without coordinating.** As more acknowledgements arrive, the leader broadcasts the count $|Q|$, and every server keeps only $r = \lceil (F+1)/(|Q| - F) \rceil$ of its fragments. Since no two servers share a fragment, it doesn't matter which ones it drops. The leader piggybacks two log indices on heartbeats, one for entries acknowledged by $\lceil 3N/4 \rceil$ servers (keep 2) and one for all $N$ (keep 1), so no per-entry metadata is needed.

The v1 paper reported storage reductions up to 50% from pruning ([Rafture v1](https://arxiv.org/html/2603.24761v1)). In v2's latency model ($N = 11$, replies with mean 0.8 ms), full-copy fallback needed an extra round trip on 22.5% of entries against under 1% for eAID; on a 5-node YCSB-A run, eAID-KV reached about 9.4 Mbps against FlexRaft's 8.5 ([eAID v2](https://arxiv.org/pdf/2603.24761)). The paper's prototype is forked from FlexRaft, and its experiments compare only against FlexRaft; CRaft and HRaft are discussed but not measured.

### Worked Example, One Slow Follower in a 5-Node Group

*Why the newer designs care about stragglers:* with $N = 5$ and $F = 2$, CRaft's coded path needs all five servers, so a single slow follower costs a retry. eAID's middle tier commits at four.

Setup: entry of $B = 3$ MB, followers S2 to S5, S5 slow (gray, not dead; see [[Gray and Fail-Slow Failures]]).

- **CRaft** ($k = 3$): the leader sends 1 MB fragments to S2 to S5 (4 MB). S5 doesn't answer in time, so only 4 servers hold a fragment, short of $F + k = 5$. The leader resends complete 3 MB entries and commits at 3 full copies. Total sent: 4 MB of fragments, then at least 6 MB of full copies, and two round trips.
- **eAID**, if the leader expects a straggler and uses the $(4, 2)$ tier ($t' = 2$, $f_{per} = \lceil 3/2 \rceil = 2$): it sends each follower 2 fragments of 1 MB (8 MB). S2, S3, S4 acknowledge; with the leader that is 4 holders, so the entry commits in one round trip. Any 2 crashes leave at least 2 holders with 4 distinct fragments, enough to rebuild from 3.
- **Later,** S5 acknowledges. $|Q| = 5$, so $r = \lceil 3/(5-2) \rceil = 1$: every server drops to 1 fragment, 5 MB in total, the same as a perfect coded commit.

```mermaid
sequenceDiagram
    participant L as Leader S1
    participant A as S2
    participant B as S3
    participant C as S4
    participant D as S5 (slow)
    Note over L: encode 3 MB entry into 15 fragments of 1 MB, any 3 rebuild it
    L->>A: 2 fragments
    L->>B: 2 fragments
    L->>C: 2 fragments
    L->>D: 2 fragments
    A-->>L: ack
    B-->>L: ack
    C-->>L: ack
    Note over L: 4 of 5 hold 2 each, commit (2 x 2 = 4 >= 3)
    D-->>L: ack (late)
    L->>A: heartbeat, all 5 acked
    L->>B: heartbeat, all 5 acked
    Note over A,D: each server keeps 1 fragment, drops the other
```

The price: eAID sent 8 MB up front versus CRaft's 4 MB on its first try, and if the leader guesses "no stragglers" ($f_{per} = 1$) and is wrong, it too must send more. The gain is one round trip instead of two on the common slow-follower case.

### Leader Change, Reads and Snapshots

- **A new leader may hold only fragments.** CRaft's LeaderPre asks at least $F + 1$ servers for their pieces of every unapplied entry, rebuilds those with $k$ fragments or a full copy, and deletes the first unrecoverable entry and everything after it. That breaks Raft's Leader Append-Only property; the paper proves safety still holds (Theorem 4) ([Wang et al.](https://files.usenix.org/s3fs-public/cdn/fast20-wang_zizhong.pdf)). FlexRaft extends the same step, using each chunk's stored $k$ to judge recoverability ([Zhang et al.](https://www.cse.cuhk.edu.hk/~pclee/www/pubs/icpp23.pdf)). eAID collects any $F + 1$ fragments with the same term and index ([Kerur et al.](https://arxiv.org/pdf/2603.24761)).
- **Reads.** The leader keeps full copies so reads stay local. After failover, a new leader without the data must first gather fragments: CRaft's first such "recovery read" took up to about 140% longer than in Raft; later reads of the same key were comparable ([Wang et al.](https://files.usenix.org/s3fs-public/cdn/fast20-wang_zizhong.pdf)). RS-Paxos saw the same effect as slower recovery on read-heavy workloads ([Mu et al.](https://madsys.cs.tsinghua.edu.cn/publication/when-paxos-meets-erasure-code-reduce-network-and-storage-cost-in-state-machine-replication/HPDC2014-mu.pdf)). See [[Local Reads and Read Leases]] for the read paths this complicates.
- **Snapshots.** CRaft notes snapshots still work but are harder to deploy because different servers hold different fragments (same source); log compaction in [[Raft]] assumes any server can ship a full snapshot.

### Byzantine Settings and the Carnot Bound

With Byzantine nodes, a server may lie about its fragment or a leader may send inconsistent ones, so coded dissemination adds commitments (usually Merkle roots) and is built on [[Reliable Broadcast]] and verifiable dispersal.

- **DispersedLedger** (NSDI 2022) lets nodes agree on an order of coded blocks before downloading them, so slow nodes don't hold back fast ones ([Yang et al.](https://www.usenix.org/conference/nsdi22/presentation/yang)); see [[Asynchronous Consensus]].
- **The Carnot bound** (Lewis-Pye and O'Grady, 2026) defines the *data expansion rate* as total bytes sent divided by payload size ($n/k$ for an $(n, k)$ code). Protocols with 2-round finality (one voting round) cannot go below about 2.5; with 3-round finality (a second voting round), rates near 1.5 ($n \ge 3f + 1$) or 1.33 ($n \ge 4f + 1$) under attack, and close to 1 when few nodes are actually faulty, are possible. The intuition: with a high reconstruction threshold and only one vote, some correct nodes can end up able to decode while others can't, with no second round to detect it ([arXiv](https://arxiv.org/html/2603.11797)). The latency side of that trade is in [[One-Round BFT Finality]].
- **eAVID** (August 2026) carries eAID's pruning to Byzantine dispersal with $N = 3F + 1$: each node gets two half-size fragments of a $(2F+1, 2N)$ code and drops one after hearing from all $N$. In a 10-node DispersedSimplex prototype (an erasure-coded [[Simplex Consensus|Simplex]]) it stored 42.4% less (76.8 MB vs 133.4 MB for 500 blocks) with matching throughput, but 14.4% more when $F$ nodes stayed silent, and retrieval needs $2F + 1$ nodes instead of $F + 1$ ([Kerur, Malkhi, Reiter](https://arxiv.org/pdf/2608.15469)).

Erasure-coded block propagation in production chains is covered in [[Reliable Broadcast]] and the planned [[Erasure-Coded Block Propagation]].

### The Protocols Side by Side

| Protocol | Fault tolerance at $N = 5$ | When the code changes | Extra cost when servers are slow or down | Evidence |
|---|---|---|---|---|
| Raft / Paxos | 2 | Never ($k = 1$) | None | — |
| RS-Paxos (2014) | 1 | View change only | Stops at 2 failures | EC2 prototype |
| CRaft (2020) | 2 | All-or-nothing per entry | Full copies once one server is missing ($k = 3$) | EC2, FAST |
| HRaft (2021) | 2 | Extra blocks on healthy servers | Grows with failures | Short paper, no numbers |
| FlexRaft (2023) | 2 | $k = N' - F$ as servers fail | Re-encode and retry | Alibaba Cloud, ICPP |
| Crossword (2025) | 2 | $(c, q)$ per entry from latency model | Picks larger $c$; lazy gossip after | Own KV store and CockroachDB |
| eAID (2026) | 2 | Fixed code, varies fragments per server | Sends extra up front, prunes later | Fork of FlexRaft, compared only to it |

## ***Where It Is Now***

---

*As of December 12, 2026: erasure-coded consensus is an active research line with working prototypes but no production deployments in any paper reviewed here. Production systems get similar savings from witnesses and data/order separation instead.*

- **Crash-fault designs converge on adaptivity.** The 2025 to 2026 work (Crossword, eAID) no longer asks whether to code but how much, per entry, from live latency measurements or failure estimates ([Crossword](https://arxiv.org/html/2509.07157v1), [eAID v2, June 2026](https://arxiv.org/abs/2603.24761)).
- **The closest thing to production** is Crossword's CockroachDB v24.3 prototype, a patch to CockroachDB's Raft package that the authors built for evaluation ([Hu et al.](https://arxiv.org/html/2509.07157v1)). Crossword's arXiv entry lists no venue as of its only version (September 8, 2025) ([arXiv](https://www.arxiv.org/abs/2509.07157)).
- **Name change.** Rafture's v2 (June 2, 2026) is titled "eAID: Elastic Asynchronous Information Dispersal with Post-Dissemination Pruning" and adds an author; older citations to "Rafture" point to the same work ([arXiv](https://arxiv.org/abs/2603.24761)).
- **Byzantine side moving fastest.** eAVID (v2 October 8, 2026) and the Carnot bound tie coded dissemination to BFT latency and bandwidth limits ([eAVID](https://arxiv.org/abs/2608.15469), [Carnot](https://arxiv.org/html/2603.11797)).
- **What production uses instead.** Groups cut storage with replicas that store less or nothing ([[Witness Replicas]]), cut leader bandwidth with relays, batching and shared logs ([[Scaling Replicated State Machines]], [[Shared Logs]]), and erasure-code data at the storage layer underneath consensus ([[Erasure Coding]], [[Object Storage]]).

## ***Trade-offs & Open Problems***

---

*Coding trades bytes for round trips, CPU and recovery work. The open problems are the parts of a real system the papers mostly leave out: snapshots, membership changes, small entries and proofs.*

| Choice | Gains | Costs |
|---|---|---|
| Bigger quorums (RS-Paxos) | Simple; always coded | Fewer failures tolerated |
| Full-copy fallback (CRaft) | Raft's fault tolerance | One slow server erases the savings; extra round trip |
| Weaker code on failure (FlexRaft) | Near-minimum cost at each failure count | Re-encoding and retry on the critical path |
| Per-entry dial (Crossword) | Matches best static choice across workloads | Latency model and tuning; ~2x failover gap vs classic |
| Send extra, prune later (eAID) | One round trip with stragglers | More bytes up front; relies on the leader's estimate |
| Any coded scheme | 1/k bytes per follower | Encode CPU (Crossword: about 1 ms per 1 MB at (5,3)); slower first read after failover |

Open problems:

- **Small entries don't benefit.** Crossword beat RS-Paxos/CRaft by 1.9x on small payloads precisely by not coding them ([Hu et al.](https://arxiv.org/html/2509.07157v1)); coding pays only when bytes, not round trips, dominate.
- **Snapshots and compaction** with fragments spread across servers are flagged as harder but not designed in detail ([CRaft](https://files.usenix.org/s3fs-public/cdn/fast20-wang_zizhong.pdf)).
- **Membership changes** can force re-coding of the whole log; RS-Paxos sketches optimizations only for special cases ([Mu et al.](https://madsys.cs.tsinghua.edu.cn/publication/when-paxos-meets-erasure-code-reduce-network-and-storage-cost-in-state-machine-replication/HPDC2014-mu.pdf); [[Reconfiguration]]).
- **Breaking Leader Append-Only.** Deleting unrecoverable entries during leader change adds a new code path to the part of the protocol where Raft bugs tend to hide; the papers back it with written proofs (CRaft's Theorem 4, and FlexRaft+'s Theorem 4 for its extension), so model checking it is an obvious next step ([[Formal Methods in Practice]]).
- **Composition with other savings.** How coded entries combine with [[Flexible Quorums]], [[Witness Replicas]] and [[Wide-Area Consensus]] placement is largely unexplored outside Crossword's $(c, q)$ line.
- **BFT limits.** The Carnot bound shows one-vote BFT protocols pay about 2.5x in leader bandwidth; whether a practical protocol can approach 1x without giving back the latency is open ([arXiv](https://arxiv.org/html/2603.11797)).

## ***Resources***

---

*Read CRaft first for the safety argument, then Crossword for the modern design space. RS-Paxos shows the original trade, FlexRaft and eAID the two ways to soften CRaft's fallback.*

- [When Paxos Meets Erasure Code: Reduce Network and Storage Cost in State Machine Replication](https://madsys.cs.tsinghua.edu.cn/publication/when-paxos-meets-erasure-code-reduce-network-and-storage-cost-in-state-machine-replication/HPDC2014-mu.pdf): Mu, Chen, Wu, Zheng, HPDC 2014 (RS-Paxos).
- [CRaft: An Erasure-coding-supported Version of Raft for Reducing Storage Cost and Network Cost](https://www.usenix.org/conference/fast20/presentation/wang-zizhong): Wang et al., FAST 2020 ([PDF](https://files.usenix.org/s3fs-public/cdn/fast20-wang_zizhong.pdf)).
- [Adaptive Erasure Coded Data Maintenance for Consensus in Distributed Networks](https://scholars.cityu.edu.hk/en/publications/adaptive-erasure-coded-data-maintenance-for-consensus-in-distribu/): Jia, Xu, Sung, Mostafa, SRDS 2021 (HRaft).
- [FlexRaft: Minimizing Network and Storage Costs for Consensus with Flexible Erasure Coding](https://www.cse.cuhk.edu.hk/~pclee/www/pubs/icpp23.pdf): Zhang, Kang, Lee, ICPP 2023; extended as [FlexRaft: Exploiting Flexible Erasure Coding for Minimum-Cost Consensus and Fast Recovery](https://www.cse.cuhk.edu.hk/~pclee/www/pubs/tpds24flexraft.pdf).
- [Crossword: Adaptive Consensus for Dynamic Data-Heavy Workloads](https://arxiv.org/html/2509.07157v1): Hu, Chen, Arpaci-Dusseau, Arpaci-Dusseau, arXiv 2025.
- [eAID: Elastic Asynchronous Information Dispersal with Post-Dissemination Pruning](https://arxiv.org/abs/2603.24761): Kerur, Agrawal, Malkhi, Reiter, Wieder, arXiv 2026 (v1 titled [Rafture: Erasure-coded Raft with Post-Dissemination Pruning](https://arxiv.org/html/2603.24761v1)).
- [The Carnot Bound: Limits and Possibilities for Bandwidth-Efficient Consensus](https://arxiv.org/html/2603.11797): Lewis-Pye and O'Grady, arXiv 2026.
- [DispersedLedger: High-Throughput Byzantine Consensus on Variable Bandwidth Networks](https://www.usenix.org/conference/nsdi22/presentation/yang): Yang, Park, Alizadeh, Kannan, Tse, NSDI 2022.
- [eAVID: Asynchronous Verifiable Information Dispersal with Post-Dissemination Pruning](https://arxiv.org/abs/2608.15469): Kerur, Malkhi, Reiter, arXiv 2026.

## ***Related Notes***

---

*The codes come from the storage notes, the quorum logic from the consensus notes, and the bandwidth motive from the scaling notes.*

- [[Erasure Coding]]: Reed-Solomon, MDS codes and repair; a short CRaft and RS-Paxos summary.
- [[Raft]]: the protocol CRaft, FlexRaft and eAID modify, including log compaction.
- [[Paxos]]: the phases RS-Paxos keeps and the quorums it grows.
- [[Flexible Quorums]]: quorum intersection in general, and Crossword's $(c, q)$ trade in that frame.
- [[Scaling Replicated State Machines]]: leader bandwidth as the bottleneck, and the non-coding fixes.
- [[Witness Replicas]]: the production way to store less per replica.
- [[Reliable Broadcast]]: erasure-coded broadcast and dispersal under Byzantine faults.
- [[One-Round BFT Finality]]: the Carnot bound's latency side.
- [[Asynchronous Consensus]]: DispersedLedger and other asynchronous BFT protocols.
- [[Simplex Consensus]]: the protocol under DispersedSimplex, and TON's erasure-coded variant.
- [[Byzantine Fault Tolerance]]: the threat model for eAVID and coded BFT.
- [[Reconfiguration]]: membership changes that can force re-coding.
- [[Local Reads and Read Leases]]: read paths that assume a full local copy.
- [[Gray and Fail-Slow Failures]]: the slow followers eAID and Crossword design around.
- [[Formal Methods in Practice]]: checking leader-change logic like LeaderPre.
- [[Shared Logs]] and [[Object Storage]]: other places coding sits relative to ordering.
- [[Data Availability Sampling]]: coded data checked by random sampling instead of quorum overlap (PeerDAS, Celestia, Walrus).
- [[Proofs of Storage and Retrievability]]: proving coded data is still held, Filecoin through Walrus.
- Planned: [[Erasure-Coded Block Propagation]].
