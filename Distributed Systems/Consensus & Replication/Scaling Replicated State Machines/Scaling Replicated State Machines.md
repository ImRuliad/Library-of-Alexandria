---
tags:
  - distributed-systems
  - consensus
  - replication
  - paxos
  - raft
  - throughput
  - compartmentalization
status: draft
sources:
  - https://vldb.org/pvldb/vol14/p2203-whittaker.pdf
  - https://ar5iv.arxiv.org/html/2012.15762
  - https://www2.eecs.berkeley.edu/Pubs/TechRpts/2021/EECS-2021-172.html
  - https://arxiv.org/pdf/2003.07760v1
  - https://rmarcus.info/dbscholar/papers/h5e470a098972091f
  - https://files.usenix.org/s3fs-public/cdn/hotstorage19-paper-charapko.pdf
  - https://infoscience.epfl.ch/record/169647
  - https://infoscience.epfl.ch/record/179912?ln=en
  - https://www.inf.usi.ch/pedone/Paper/2010/2010DSN.pdf
  - https://sands.kaust.edu.sa/classes/CS345/S21/papers/hovercraft.pdf
  - https://www.usenix.org/conference/nsdi20/presentation/ding
  - https://arxiv.org/pdf/2203.05681
  - https://web.eecs.umich.edu/~manosk/assets/papers/Kapritsos12All.pdf
  - https://docs.cockroachlabs.com/docs/v26.3/architecture/replication-layer
  - https://docs.pingcap.com/best-practices/massive-regions-best-practices/
  - https://arxiv.org/html/2603.24761v1
  - https://arxiv.org/html/2603.11797
  - https://arxiv.org/pdf/2610.00702
created: 2026-11-29
updated: 2026-12-12
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Where the Leader's Time Goes|Where the Leader's Time Goes]]
    - [[#Throughput Is Set by the Busiest Component|Throughput Is Set by the Busiest Component]]
    - [[#Decouple, Then Scale|Decouple, Then Scale]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Batching and Pipelining|Batching and Pipelining]]
    - [[#Proxy Leaders|Proxy Leaders]]
    - [[#Acceptor Grids|Acceptor Grids]]
    - [[#More Replicas, Batchers and Unbatchers|More Replicas, Batchers and Unbatchers]]
    - [[#Compartmentalization, Step by Step|Compartmentalization, Step by Step]]
    - [[#Linearizable Reads Without the Leader|Linearizable Reads Without the Leader]]
    - [[#Relay Trees: PigPaxos|Relay Trees: PigPaxos]]
    - [[#Separating Data From Order|Separating Data From Order]]
    - [[#Many Sequencers: Multi-Leader and Multi-Raft|Many Sequencers: Multi-Leader and Multi-Raft]]
    - [[#Scaling Execution|Scaling Execution]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A single [[Paxos]] or [[Raft]] group is usually limited by how much work its leader does, not by the consensus math. Adding replicas normally makes it slower. The fixes are to make each message carry more, to move every job except ordering off the leader, or to run many independent leaders.*

- **The bottleneck:** In MultiPaxos the leader touches at least $3f+4$ messages per command; spread across helpers, that drops to 2 ([Whittaker et al., VLDB 2021](https://vldb.org/pvldb/vol14/p2203-whittaker.pdf)).
- **Three escape routes:**
    1. **Do more per message:** batching and pipelining.
    2. **Keep one sequencer, offload the rest:** proxy leaders, relay trees ([[#Relay Trees: PigPaxos|PigPaxos]]), separate data dissemination from ordering, serve reads and replies from other nodes.
    3. **Use many sequencers:** multi-leader logs (Mencius, ISS) or partition the state into many groups (Multi-Raft).
- **Compartmentalization** (Whittaker et al., 2021) is the systematic version of route 2. It reached about 6× MultiPaxos throughput on writes and 16× on a mixed read-write load, using about 6.66× and 4.33× the machines.
- **In production** (November 2026), databases mostly scale by batching plus partitioning into thousands of small Raft groups, and borrow single ideas such as follower reads and follower-sent snapshots.

## ***The Problem***
---
*Replication is supposed to add fault tolerance, but in leader-based consensus it usually costs throughput, and every extra replica costs more. Knowing why tells you which fix applies.*

In a leader-based protocol every write goes through one node. That node receives the client request, picks its log position, sends it to every acceptor, counts the acknowledgements, tells the replicas, and often replies to the client as well. Its CPU and network card are shared by all of that, while the followers mostly sit and wait.

Adding replicas makes it worse. Each new follower is one more message out and one more message in at the leader for every command. The measurements show it:

| System | What happened as the cluster grew | Source |
|---|---|---|
| Vanilla Raft (microsecond-scale RPC service) | Throughput under the latency target fell 43% going from 3 to 9 nodes | [HovercRaft, EuroSys 2020](https://sands.kaust.edu.sa/classes/CS345/S21/papers/hovercraft.pdf) |
| Paxos, 25 nodes on a LAN | Saturated at about 2,000 requests/s; EPaxos at about 1,000 | [PigPaxos](https://arxiv.org/pdf/2003.07760v1) |
| MultiPaxos, 3 nodes, unbatched | About 25,000 commands/s against about 250,000 for one unreplicated server | [Whittaker et al.](https://vldb.org/pvldb/vol14/p2203-whittaker.pdf) |

Two common answers fall short. "Use a leaderless protocol" ([[Leaderless Consensus]]) spreads the work but brings conflict handling, and EPaxos was the slowest row in the PigPaxos table above. "Shard it" ([[Partitioning]]) multiplies groups but does nothing for one hot group, and turns single-key operations into [[Distributed Transactions]] once they span shards. This note is about making one replicated log go faster, and about where sharding fits when that runs out.

## ***Foundations***
---
*Throughput is set by the busiest component, so the method is to count per-command work at each role and move work off the hot one. Only the sequencing step must stay on one node.*

### Where the Leader's Time Goes

*List the leader's jobs separately. Only one of them, choosing the log position, actually needs a single node.*

| Job | Needs to be on one node? | Why |
|---|---|---|
| Receive client requests | No | Any node can collect requests and forward them |
| **Sequence: assign each command a log slot** | **Yes** | Two sequencers would hand out the same slot ([Whittaker et al.](https://vldb.org/pvldb/vol14/p2203-whittaker.pdf)) |
| Broadcast phase 2a / AppendEntries to acceptors | No | Anyone can forward a slot that was already assigned |
| Collect phase 2b acks and decide "chosen" | No | Counting a quorum is mechanical |
| Tell replicas what was chosen | No | Same as broadcasting |
| Execute the command | No, but every replica must | Each replica applies every command |
| Reply to the client | No | One replica's reply is enough |
| Serve reads | No, with care | Needs a way to know how far the log has reached (see [[#Linearizable Reads Without the Leader|leaderless reads]]) |

Compartmentalization counts the leader's load in MultiPaxos as at least $3f+4$ messages per command. With proxy leaders taking over the broadcast and collection jobs, the leader handles 2: receive the command, send it to one proxy ([Whittaker et al.](https://vldb.org/pvldb/vol14/p2203-whittaker.pdf)).

### Throughput Is Set by the Busiest Component

*Divide each role's capacity by the work one command puts on it. The smallest result is the system's ceiling.*

$$
T_{\max} \;=\; \min_{i}\; \frac{k_i \, C_i}{m_i}
$$

**In plain English:** for each role $i$, $C_i$ is how many messages per second one machine of that role can process, $m_i$ is how many messages one command puts on that role in total, and $k_i$ is how many machines share the role. The system can go no faster than its tightest role. Scaling means raising $k_i$ for that role, or lowering $m_i$.

**Worked example (illustrative numbers):** suppose every machine handles 140,000 messages per second and $f = 1$.

- **MultiPaxos:** the leader sees $3f+4 = 7$ messages per command, so $T_{\max} \le 140{,}000 / 7 = 20{,}000$ commands/s. Acceptors and replicas have slack.
- **With proxy leaders:** the leader sees 2 messages per command, so it allows 70,000 commands/s. Now the proxies carry the broadcast and acknowledgement traffic. If that is, say, 7 messages per command, three proxies allow $3 \times 140{,}000 / 7 = 60{,}000$, so the proxies are the new ceiling. Add a fourth and they allow 80,000, and the leader is the ceiling again at 70,000.

That back-and-forth is exactly what the real ablation shows in [[#Compartmentalization, Step by Step]].

### Decouple, Then Scale

*A role can be scaled only if its machines don't need to coordinate with each other. Decoupling splits a role into a part that needs coordination and parts that don't.*

The compartmentalization paper names two moves ([Whittaker et al.](https://vldb.org/pvldb/vol14/p2203-whittaker.pdf)):

1. **Decouple:** split a component that does several jobs into separate components, for example the leader into a sequencer and a set of broadcasters.
2. **Scale:** add machines to the components that don't need to agree among themselves. Proxy leaders are "embarrassingly parallel" because each one forwards slots the leader already numbered.

Two other splits recur across the literature:

- **Data from order.** The bulk of the bytes is the command payload. Ordering only needs a small ID. Ship payloads directly to everyone, and have the sequencer order IDs ([Ring Paxos](https://www.inf.usi.ch/pedone/Paper/2010/2010DSN.pdf), [S-Paxos](https://infoscience.epfl.ch/record/179912?ln=en), [HovercRaft](https://sands.kaust.edu.sa/classes/CS345/S21/papers/hovercraft.pdf)).
- **Reads from writes.** Reads change nothing, so they can skip the ordering path entirely if the reader can find out how far the log has progressed ([Charapko et al., HotStorage 2019](https://files.usenix.org/s3fs-public/cdn/hotstorage19-paper-charapko.pdf)).

## ***How We Got Here***
---
*Researchers have attacked the leader bottleneck since the late 2000s, first with network tricks and rotating leaders, then with systematic decoupling. Production went the other way, toward many small groups.*

```mermaid
timeline
    title Scaling a replicated log
    2008 : Mencius rotates leadership over log slots
    2010 : Ring Paxos splits multicast data from ring ordering
    2012 : S-Paxos offloads dissemination to all replicas
         : Batching and pipelining modelled for Paxos
         : Eve executes in parallel, then verifies
    2019 : Paxos Quorum Reads serve linearizable reads off the leader
    2020 : HovercRaft adds multicast and switch aggregation to Raft
         : Scalog orders a shared log at 52M records/s
    2021 : Compartmentalized MultiPaxos and PigPaxos
    2022 : ISS turns PBFT, HotStuff and Raft multi-leader
    2026 : Erasure-coded Raft and bandwidth bounds for consensus
```

- **2008, Mencius:** each replica owns a share of the log slots, so leadership work rotates. It runs at the speed of the slowest replica; see [[Leaderless Consensus]].
- **2010, Ring Paxos (DSN):** the coordinator IP-multicasts each value once, a ring of $f+1$ acceptors passes the phase 2b vote along, and the decision carries only the value's ID. It reached 90% of a gigabit link's capacity, against 3% to 4% for the Paxos libraries it compared with ([Marandi et al.](https://www.inf.usi.ch/pedone/Paper/2010/2010DSN.pdf)).
- **2012, S-Paxos (SRDS):** every replica takes client requests and disseminates them; the Paxos core orders request IDs. Throughput then grows with replicas instead of falling ([Biely et al.](https://infoscience.epfl.ch/record/179912?ln=en)).
- **2012, batching and pipelining (ICDCN):** Santos and Schiper modelled both and found "batching by itself is usually sufficient to maximize the throughput in a LAN environment", while WANs need both ([EPFL record](https://infoscience.epfl.ch/record/169647)).
- **2012, Eve (OSDI):** attacked the execution bottleneck instead: execute in parallel, then check that replicas agree ([Kapritsos et al.](https://web.eecs.umich.edu/~manosk/assets/papers/Kapritsos12All.pdf)).
- **2019, Paxos Quorum Reads (HotStorage):** linearizable reads from a quorum of followers ([Charapko et al.](https://files.usenix.org/s3fs-public/cdn/hotstorage19-paper-charapko.pdf)).
- **2020, HovercRaft (EuroSys)** and **Scalog (NSDI):** Raft with multicast, reply load balancing and in-switch aggregation; a shared log that separates storing from ordering ([HovercRaft](https://sands.kaust.edu.sa/classes/CS345/S21/papers/hovercraft.pdf), [Scalog](https://www.usenix.org/conference/nsdi20/presentation/ding)).
- **2021, Compartmentalized MultiPaxos (VLDB)** and **PigPaxos (SIGMOD):** the general decoupling method, and relay trees to cut leader fan-out ([Whittaker et al.](https://vldb.org/pvldb/vol14/p2203-whittaker.pdf), [PigPaxos venue](https://rmarcus.info/dbscholar/papers/h5e470a098972091f)). Whittaker's Berkeley dissertation the same year generalized the approach to multi-leader protocols and to reconfiguration ([EECS-2021-172](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2021/EECS-2021-172.html)), which is the Matchmaker work in [[Reconfiguration]].
- **2022, ISS (EuroSys):** splits each epoch of the log into segments with separate leaders, wrapping existing protocols ([Stathakopoulou et al.](https://arxiv.org/pdf/2203.05681)).

## ***How It Works***
---
*Each technique below removes one role's bottleneck. They stack: real deployments combine batching with one or two of the others.*

### Batching and Pipelining

*Batching packs many commands into one consensus instance. Pipelining starts the next instance before the last one finishes. Together they are the cheapest and most widely used fix.*

- **Batching** divides the leader's per-message cost by the batch size. If the leader can run 20,000 instances per second and each carries 50 commands, the ceiling is 1,000,000 commands per second, until bytes, disk or execution take over.
- **Pipelining** keeps several instances in flight so the leader never idles waiting for a round trip. It matters most when round trips are long.
- **Tuning:** the best values depend on latency, bandwidth, CPU speed and the application. In a LAN batching alone usually maxes out throughput; in a WAN you need both ([Santos and Schiper](https://infoscience.epfl.ch/record/169647)). Raft implementations do the same by sending many entries per AppendEntries and not waiting for one batch's acks before sending the next (see [[Raft]]).

In the compartmentalization experiments, batching alone took MultiPaxos from about 25,000 to about 200,000 commands per second ([Whittaker et al.](https://vldb.org/pvldb/vol14/p2203-whittaker.pdf)). The cost is latency: a command can wait for its batch to fill or for a timeout to fire.

### Proxy Leaders

*The leader only numbers commands. A pool of proxy leaders does the broadcasting and vote counting for it, and any proxy can handle any slot.*

The leader assigns a slot, then sends the phase 2a message to a randomly chosen proxy leader instead of to the acceptors. The proxy sends it to a write quorum, collects $f+1$ phase 2b replies, and tells the replicas the value is chosen. The leader's load falls from at least $3f+4$ messages per command to 2. At least $f+1$ proxies are needed so one failure can't stall commands ([Whittaker et al.](https://vldb.org/pvldb/vol14/p2203-whittaker.pdf)).

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant P as Proxy leader 2
    participant A1 as Acceptor a2
    participant A2 as Acceptor a5
    participant R as Replica r1
    C->>L: put(x, 7)
    Note over L: assign slot 42
    L->>P: Phase2a(slot 42, put(x,7))
    P->>A1: Phase2a(42)
    P->>A2: Phase2a(42)
    A1-->>P: Phase2b(42)
    A2-->>P: Phase2b(42)
    Note over P: f+1 = 2 votes, slot 42 chosen
    P->>R: Chosen(42, put(x,7))
    Note over R: execute slots up to 42 in order
    R-->>C: ok
```

Why this is safe: nothing about Paxos's quorum logic changes. Proxies hold no state the protocol relies on; if one crashes mid-slot, the leader resends the phase 2a to another proxy, and acceptors handle duplicates by ballot and slot. The cost is two extra network delays: compartmentalized MultiPaxos needs six against MultiPaxos's four ([Whittaker et al.](https://vldb.org/pvldb/vol14/p2203-whittaker.pdf)).

### Acceptor Grids

*Once the leader is offloaded, acceptors become the next ceiling, because with majority quorums each acceptor votes on at least half of all commands. A grid lets different commands use disjoint write quorums.*

Arrange acceptors in an $r \times w$ grid with $r, w \ge f+1$. Every column is a write (phase 2) quorum and every row is a read (phase 1) quorum; every row meets every column, so [[Flexible Quorums|Flexible Paxos]]'s overlap rule holds. Spreading commands across $w$ columns means each acceptor sees about $1/w$ of them. More columns make rows longer, so leader election gets more expensive, which the authors accept because phase 1 runs only when the leader changes ([Whittaker et al.](https://vldb.org/pvldb/vol14/p2203-whittaker.pdf)). The full worked example, including which failure placements block a leader change, is in [[Flexible Quorums#Grid Quorums|Flexible Quorums]].

### More Replicas, Batchers and Unbatchers

*Replicas must all execute every command, but only one needs to answer the client. Batching can also move off the leader.*

- **More replicas:** with $n$ replicas, each replies to about $1/n$ of commands. Execution is not divided: each replica still runs everything ([Whittaker et al.](https://vldb.org/pvldb/vol14/p2203-whittaker.pdf)).
- **Batchers:** clients send to a random batcher, which forms a batch when it is full or a timer fires and sends it to the leader. The leader then gets one message per batch.
- **Unbatchers:** after executing a batch, a replica hands the result batch to a random unbatcher, which fans replies back to clients. That moves the reply fan-out off the replicas.

### Compartmentalization, Step by Step

*The ablation shows the method in action: remove the tightest bottleneck, measure, find the next one. Each step's gain stops exactly where another role saturates.*

Setup: AWS m5.xlarge machines (4 vCPUs) in one availability zone, $f = 1$, in-memory state ([Whittaker et al.](https://vldb.org/pvldb/vol14/p2203-whittaker.pdf)).

| Step (unbatched) | Peak throughput (commands/s) | What became the bottleneck |
|---|---|---|
| MultiPaxos, 3 machines | ~25,000 | Leader |
| Decouple: 2 proposers, 2 proxy leaders, 3 acceptors, 2 replicas | ~70,000 | Proxy leaders |
| Scale proxy leaders from 2 to 7 | ~135,000 (plateau) | Throughput stops rising |
| Add a third replica | no gain | Proxy leaders |
| Scale to 10 proxy leaders (final: 2 proposers, 10 proxies, 2×2 grid, 4 replicas = 20 machines) | ~150,000 | Leader |
| Unreplicated server, for reference | ~250,000 | — |

```mermaid
xychart-beta
    title "Unbatched peak throughput (thousand commands/s)"
    x-axis ["MultiPaxos", "Decoupled", "7 proxies", "10 proxies", "Unreplicated"]
    y-axis "k cmds/s" 0 --> 260
    bar [25, 70, 135, 150, 250]
```

With batching the same pattern repeats: about 200,000 for batched MultiPaxos, 200,000 to 300,000 with two batchers and unbatchers at batch size 10, about 500,000 at batch sizes of 50 to 100, and about 800,000 with three unbatchers, against about 1,000,000 unreplicated. Even fully compartmentalized, the write-only system stays below the unreplicated server, because the leader is still one machine ([Whittaker et al.](https://vldb.org/pvldb/vol14/p2203-whittaker.pdf)).

### Linearizable Reads Without the Leader

*A read only needs to know the latest slot that might hold a completed write, then wait for a replica to execute that far. Asking a read quorum of acceptors gives that slot without involving the leader.*

**Paxos Quorum Reads** (Charapko, Ailijiang and Demirbas): the client asks a majority of followers for the highest slot each has accepted, takes the maximum, then asks any one node whether that slot has executed. If not, it retries this "rinse" step until it has. Without the rinse step, their checker found non-linearizable results under contention. With flexible quorums the read quorum can shrink: $N = 5$ with phase-2 quorums of 4 lets reads ask just 2 nodes. In their 5-node test, quorum reads gave about 12% more throughput than leader reads at 75% writes, with smaller gains at lower write ratios ([HotStorage 2019](https://files.usenix.org/s3fs-public/cdn/hotstorage19-paper-charapko.pdf)).

**Compartmentalized leaderless reads** use the same idea on the grid: the client sends a PreRead to one row of acceptors, each returns its *vote watermark* (the largest slot it has voted in), and the client sends Read(x, i) with the maximum watermark $i$ to any replica, which answers once it has executed slot $i$ ([Whittaker et al.](https://vldb.org/pvldb/vol14/p2203-whittaker.pdf)).

$$
i \;=\; \max_{a \,\in\, \text{row}} \; \mathrm{watermark}(a) \;\;\ge\;\; \mathrm{slot}(w) \quad \text{for every write } w \text{ completed before the read began}
$$

**In plain English:** a completed write was voted on by a full column. Every row crosses every column, so at least one acceptor in the row you asked voted on that write, and its watermark is at least that write's slot. Waiting until slot $i$ executes therefore includes every write the reader could have seen complete.

**Worked example, 2×3 grid** (acceptors a1 to a6, rows {a1,a2,a3} and {a4,a5,a6}, columns {a1,a4}, {a2,a5}, {a3,a6}):

1. A write to x in slot 43 completed via column {a2, a5}.
2. A client reads x. It asks row 1: a1 says 41, a2 says 43, a3 says 42. So $i = 43$.
3. It sends Read(x, 43) to replica r2, which has executed up to 42. r2 waits for slot 43, then returns the new value.
4. Had the client picked row 2 instead, a5 would have reported 43. Either row works.

Reads scale with rows and replicas, not with the leader. With 100% reads, unbatched throughput rose roughly linearly to about 650,000 per second with 6 replicas, and batched reads reached about 17.5 million. Mixed loads scale less, because every replica still executes every write. If each replica can process at most $\alpha$ commands per second and a fraction $f_w$ of operations are writes, peak throughput is bounded by $\alpha / f_w$ however many replicas you add ([Whittaker et al.](https://vldb.org/pvldb/vol14/p2203-whittaker.pdf)). For example, with $\alpha = 150{,}000$ and 10% writes, total throughput can't pass 1.5 million per second. The 16× headline figure is for a 90% read workload. One cost: more rows make each column longer, so each write waits on more acceptors and "might increase the tail latency of writes".

For reads in Raft systems (ReadIndex, follower reads, lease reads) see [[Raft#Read Paths|Raft]] and [[Leases and Fencing]]; for local reads under read leases and all read paths side by side, see [[Local Reads and Read Leases]].

### Relay Trees: PigPaxos

*Instead of talking to every follower, the leader talks to one randomly chosen relay per group, which fans out and aggregates replies. Leader load then grows with the number of groups, not the number of nodes.*

PigPaxos statically splits followers into relay groups (by hash, or by region). Each round the leader sends to one random node per group; that relay forwards to its group, collects their replies, and returns one aggregate. Relays are re-picked every round, so no follower stays hot. Correctness is unchanged, because Paxos's safety does not depend on how messages travel ([Charapko, Ailijiang and Demirbas](https://arxiv.org/pdf/2003.07760v1)).

```mermaid
sequenceDiagram
    participant L as Leader
    participant R1 as Relay (group 1, random)
    participant G1 as Rest of group 1
    participant R2 as Relay (group 2, random)
    participant G2 as Rest of group 2
    L->>R1: Phase2a(slot 9)
    L->>R2: Phase2a(slot 9)
    R1->>G1: forward
    R2->>G2: forward
    G1-->>R1: acks (or timeout)
    G2-->>R2: acks (or timeout)
    R1-->>L: aggregated acks
    R2-->>L: aggregated acks
    Note over L: majority reached, slot 9 chosen
```

The paper's load model, for $N$ nodes and $r$ relay groups:

$$
M_{\text{leader}} = 2r + 2 \qquad\qquad M_{\text{follower}} = \frac{2(N - r - 1)}{N - 1} + 2
$$

**In plain English:** the leader handles a request and a reply plus one message out and one in per group. A follower's average load stays between about 2 and 4 messages per round whatever $N$ is.

**Worked example, 25 nodes:**

| Configuration | Leader msgs/round | Average follower msgs/round |
|---|---|---|
| Paxos (every follower its own "group", $r = 24$) | 50 | 2 |
| PigPaxos, $r = 6$ | 14 | 3.50 |
| PigPaxos, $r = 2$ | 6 | 3.83 |

Two groups did best at 25 nodes; the $\sqrt{N}$ heuristic (5 groups) did badly. Measured: Paxos saturated near 2,000 requests per second, PigPaxos near 7,000. At 9 nodes it gave up to 57% more than Multi-Paxos. At low load it starts about 30% slower than Paxos at 25 nodes because of the extra hop. Across 3 regions of 3 nodes it sends 2 cross-region messages per write instead of 6 ([PigPaxos](https://arxiv.org/pdf/2003.07760v1)).

Failures: relays answer with partial results when a timer fires, so a slow follower doesn't stall its group; with one of three groups faulty, peak throughput fell about 3%. A crashed relay cuts off its group for one round; the leader times out and retries with new random relays. The authors also show that with one group and large $N$, follower load approaches 4, the same as the leader's minimum, so deeper trees would not help: the leader stays the bottleneck ([PigPaxos](https://arxiv.org/pdf/2003.07760v1)). The compartmentalization paper's comparison: relays take over only the fan-out, not other leader jobs, so compartmentalization is the more general method ([Whittaker et al.](https://vldb.org/pvldb/vol14/p2203-whittaker.pdf)).

### Separating Data From Order

*Payloads are big and order is small. Send payloads to everyone once, and run consensus only on IDs or metadata.*

| Design | How data travels | What the sequencer orders | Result |
|---|---|---|---|
| **Ring Paxos** (DSN 2010) | Coordinator IP-multicasts each value once | Value IDs, voted around a ring of $f+1$ acceptors | 90% of a gigabit link, throughput flat up to 25 receivers ([Marandi et al.](https://www.inf.usi.ch/pedone/Paper/2010/2010DSN.pdf)) |
| **S-Paxos** (SRDS 2012) | Every replica takes requests and disseminates them | Request IDs | Throughput grows with replicas ([Biely et al.](https://infoscience.epfl.ch/record/179912?ln=en)) |
| **HovercRaft** (EuroSys 2020) | Clients IP-multicast requests to all nodes | Fixed-size metadata; missed requests fetched on demand | ~1M ordered ops/s on 3 nodes under a 500 µs target ([Kogias and Bugnion](https://sands.kaust.edu.sa/classes/CS345/S21/papers/hovercraft.pdf)) |
| **Scalog** (NSDI 2020) | Clients write to storage shards | Periodic cuts across shards, ordered by Paxos | Up to 52M 4 KB records/s, partly emulated ([Ding et al.](https://www.usenix.org/conference/nsdi20/presentation/ding)) |

HovercRaft is worth reading in full because it also offloads replies and reads. For each entry the leader names one replier, picked by join-bounded-shortest-queue, and only that node executes read-only requests and replies. A bounded queue per node limits how many replies a crash can lose. HovercRaft++ moves the leader's fan-out and fan-in into a P4 switch: the leader sends one AppendEntries, the switch multicasts it, aggregates follower replies, and multicasts the commit, holding only soft state. With that, throughput stayed flat from 3 to 9 nodes while vanilla Raft fell 43%. On a 7-node cluster, Redis behind HovercRaft ran YCSB-E at 142,000 operations per second within a 500 µs 99th-percentile target, 4× unreplicated Redis, with no change to Redis itself. On failure it falls back to plain Raft ([HovercRaft](https://sands.kaust.edu.sa/classes/CS345/S21/papers/hovercraft.pdf)). Its fast path relies on IP multicast and, for HovercRaft++, a programmable switch.

The same split, pushed further, is a shared log: storage and ordering become separate services (see [[Shared Logs]] and [[Logs and Streaming]]). A newer variant shrinks the payload instead of multicasting it: erasure-code each entry so the leader sends each follower a fragment (see [[Erasure Coding]] and [[#Where It Is Now]]).

### Many Sequencers: Multi-Leader and Multi-Raft

*When one sequencer is truly the limit, run several. Either split one log's slots among leaders, or split the state so each part has its own log.*

**One log, several leaders.**

- **Mencius** gives each replica a fixed share of slots; covered in [[Leaderless Consensus#Mencius, Rotating Leaders|Leaderless Consensus]].
- **ISS** divides each epoch of the log into segments, each run by its own leader as an independent instance of an existing protocol (PBFT, HotStuff or Raft). Client requests are split into buckets, and each leader proposes only from its buckets, so two leaders never propose the same request; buckets move at epoch changes. On a WAN of 16 datacenters with 128 nodes, ISS raised peak throughput of PBFT, HotStuff and Raft by 37×, 56× and 55× over their single-leader versions ([Stathakopoulou et al.](https://arxiv.org/pdf/2203.05681)). The cost: epochs run one after another, and a new epoch starts only once every slot of the previous one is assigned, so a slow or failed segment leader delays everything behind it. The BFT side of this story continues in [[Byzantine Fault Tolerance#DAG-Based BFT|DAG-based BFT]].

**Many logs (Multi-Raft).** Split the key space into ranges and give each its own Raft group, so leaders spread over all nodes:

- **CockroachDB:** "Raft organizes all nodes that contain a replica of a range into a group"; leader leases make the Raft leader the range's leaseholder, and they replaced epoch-based leases as the default (the docs describe the old regime as applying "prior to CockroachDB v25.2") ([v26.3 docs](https://docs.cockroachlabs.com/docs/v26.3/architecture/replication-layer)).
- **TiKV:** each Region runs its own Raft state machine; the default Region size rose from 96 MiB to 256 MiB in v8.4.0 ([TiDB 8.5 docs](https://docs.pingcap.com/best-practices/massive-regions-best-practices/)).

The catch is per-group overhead. TiKV's Raftstore processes each Region's ticks, heartbeats and log work, and with many Regions heartbeat processing alone can push proposal wait into hundreds of milliseconds. Its remedies are larger Regions, slower ticks, Hibernate Region (idle Regions stop ticking) and Region Merge (on by default since v3.0) ([TiDB docs](https://docs.pingcap.com/best-practices/massive-regions-best-practices/)). Multi-Raft also doesn't help one hot range; that needs [[Auto-Sharding]] or [[Hot Keys and Cache Stampedes|hot-key]] handling, and operations across ranges need [[Distributed Transactions]]. The compartmentalization paper deliberately avoids assuming the state can be key-partitioned ([Whittaker et al.](https://vldb.org/pvldb/vol14/p2203-whittaker.pdf)).

### Scaling Execution

*Once ordering is fast, single-threaded execution on each replica can become the limit. Executing in parallel is hard because replicas must stay identical.*

Every replica runs every command, in order, so faster ordering eventually hits one core per replica. Eve flips the usual order: replicas execute a batch in parallel first, then verify they reached the same state and outputs. A deterministic "mixer" groups requests unlikely to conflict; if replicas diverge, they roll back and re-run the batch sequentially. On TPC-W with 16 threads it got 6.5× over sequential execution, near an unreplicated server's 7.5× ([Kapritsos et al.](https://web.eecs.umich.edu/~manosk/assets/papers/Kapritsos12All.pdf)). The related approach of fixing a conflict-free order before execution is in [[Deterministic Transactions]], and the full set of techniques for parallel execution inside each replica is in [[Parallel State Machine Replication]].

## ***Where It Is Now***
---
*As of November 2026, production systems scale by batching and by running many small Raft groups, and borrow individual offloads. Full compartmentalization remains a research design, and new work is attacking leader bandwidth with erasure coding.*

**Production.**

- Partitioning is the dominant answer. CockroachDB and TiKV both run one Raft group per range or Region, and their tuning guidance is about keeping per-group overhead down ([CockroachDB v26.3](https://docs.cockroachlabs.com/docs/v26.3/architecture/replication-layer), [TiDB 8.5](https://docs.pingcap.com/best-practices/massive-regions-best-practices/)).
- Single offloads are common. CockroachDB's delegated snapshots (v23.1+) "can be sent by a Raft follower on behalf of the leader of a range", and non-voting replicas follow the log and serve follower reads without joining the quorum ([v26.3 docs](https://docs.cockroachlabs.com/docs/v26.3/architecture/replication-layer)). etcd's follower reads via ReadIndex are covered in [[Raft]].
- I found no public documentation of a production database running the full compartmentalized MultiPaxos design (proxy leaders plus grids plus leaderless reads). That is a search result, not proof.

**Research, 2025 to 2026.**

- **Erasure-coded Raft.** Rafture (UCSB and Duke, early 2026; retitled eAID in its June 2026 revision, see [[Erasure-Coded Consensus]]) has the leader send erasure-coded fragments with a fixed code and lets nodes prune extra fragments locally, tolerating up to $N/4$ missing replies without retransmission; in a simulated unstable network it needed four network hops about 5% of the time, against about 40% for CRaft and HRaft. It still relies on the leader to estimate responsiveness, and the paper doesn't measure leader throughput directly ([Kerur et al.](https://arxiv.org/html/2603.24761v1)).
- **Bandwidth bounds.** The Carnot bound (Lewis-Pye and O'Grady, arXiv March 2026, BFT setting) proves that with one voting round the leader must send at least 2.5× the payload in total, so throughput is about link bandwidth divided by that factor. A second voting round lets leaders try more aggressive codes and approach 1× ([arXiv 2603.11797](https://arxiv.org/html/2603.11797)).
- **Adaptive reads.** Ditto (University of Toronto, arXiv 2026) treats leader reads, quorum leases, Paxos Quorum Reads and related schemes as one family and reconfigures the read quorum at run time as network conditions change; the policy for when to switch is left open ([Panas](https://arxiv.org/pdf/2610.00702)). See [[Local Reads and Read Leases]].
- **The stack beyond this note:** shared logs ([[Shared Logs]]), [[Diskless Streaming]], and DAG-based BFT ([[Byzantine Fault Tolerance]]) all apply the data-from-order split at larger scale.

## ***Trade-offs & Open Problems***
---
*Every technique here buys throughput with machines, latency or operational complexity. The leader's sequencing step remains the final limit unless you give up a single total order.*

| Technique | Buys | Costs |
|---|---|---|
| Batching / pipelining | Large throughput gain for almost no design change | Queueing delay; tuning depends on network and load |
| Proxy leaders | Leader handles 2 messages per command | 6 network delays instead of 4; more machines |
| Acceptor grids | Each acceptor sees $1/w$ of writes | Bigger election quorums; availability depends on where failures land |
| Leaderless reads | Reads scale with rows and replicas | Extra rinse round under contention; still bounded by write path |
| Relay trees | Leader load grows with groups, not nodes | ~30% extra latency at low load (25 nodes); relay crash costs a timeout |
| Data/order split | Leader bandwidth freed | Needs multicast or a dissemination layer; recovery for missed payloads |
| Multi-leader log | Several sequencers | Slowest leader paces delivery |
| Multi-Raft | Leaders spread over the cluster | Per-group overhead; cross-group transactions; no help for one hot range |

Open problems:

- **More machines, more failures.** Compartmentalized deployments used 4.33× to 6.66× the machines, which shortens the expected time until $f$ of them fail; the authors rely on fast [[Reconfiguration]] to replace them ([Whittaker et al.](https://vldb.org/pvldb/vol14/p2203-whittaker.pdf)).
- **Manual tuning.** Choosing what to decouple and how many of each role is done by hand through ablations.
- **Latency-sensitive workloads.** The paper itself says to pick latency-optimized protocols such as CURP (see [[Leaderless Consensus]]) when latency matters most.
- **Evaluation scope.** The headline results use $f = 1$ in one availability zone, and compare against an unreplicated server that tolerates no failures. For very read-heavy, low-skew workloads, the authors note CRAQ (see [[Replication]]) can do better with fewer machines.
- **Other protocols.** In 2021 the authors described compartmentalizing Raft and EPaxos as work in progress; I found no published result for either.
- **The single sequencer.** Every single-log design still has one node numbering commands. Going past it means multiple leaders, partitioning, or accepting a partial order, each with its own costs.

## ***Resources***
---
*Start with the compartmentalization paper for the method, PigPaxos for the relay idea, and HovercRaft for a hardware-assisted Raft. The rest fill in history and production practice.*

- [Scaling Replicated State Machines with Compartmentalization](https://vldb.org/pvldb/vol14/p2203-whittaker.pdf): Whittaker, Ailijiang, Charapko, Demirbas, Giridharan, Hellerstein, Howard, Stoica, Szekeres; PVLDB 14, 2021. [Technical report](https://ar5iv.arxiv.org/html/2012.15762) has proofs and the Mencius, S-Paxos and Scalog variants.
- [Compartmentalizing State Machine Replication](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2021/EECS-2021-172.html): Michael Whittaker's Berkeley dissertation, 2021.
- [PigPaxos: Devouring the Communication Bottlenecks in Distributed Consensus](https://arxiv.org/pdf/2003.07760v1): Charapko, Ailijiang, Demirbas; SIGMOD 2021 ([venue](https://rmarcus.info/dbscholar/papers/h5e470a098972091f)).
- [Linearizable Quorum Reads in Paxos](https://files.usenix.org/s3fs-public/cdn/hotstorage19-paper-charapko.pdf): Charapko, Ailijiang, Demirbas; HotStorage 2019.
- [HovercRaft](https://sands.kaust.edu.sa/classes/CS345/S21/papers/hovercraft.pdf): Kogias and Bugnion, EuroSys 2020.
- [Ring Paxos](https://www.inf.usi.ch/pedone/Paper/2010/2010DSN.pdf): Marandi, Primi, Schiper, Pedone; DSN 2010.
- [S-Paxos](https://infoscience.epfl.ch/record/179912?ln=en): Biely, Milosevic, Santos, Schiper; SRDS 2012.
- [Tuning Paxos for High-Throughput with Batching and Pipelining](https://infoscience.epfl.ch/record/169647): Santos and Schiper, ICDCN 2012.
- [Scalog](https://www.usenix.org/conference/nsdi20/presentation/ding): Ding, Chu, Zhao, Li, Alvisi, van Renesse; NSDI 2020.
- [State-Machine Replication Scalability Made Simple (ISS)](https://arxiv.org/pdf/2203.05681): Stathakopoulou, Pavlovic, Vukolić; EuroSys 2022.
- [All about Eve](https://web.eecs.umich.edu/~manosk/assets/papers/Kapritsos12All.pdf): Kapritsos et al., OSDI 2012.
- [CockroachDB replication layer (v26.3)](https://docs.cockroachlabs.com/docs/v26.3/architecture/replication-layer) and [TiDB massive-Regions best practices (8.5)](https://docs.pingcap.com/best-practices/massive-regions-best-practices/): Multi-Raft in production.
- [Rafture](https://arxiv.org/html/2603.24761v1): Kerur, Agrawal, Malkhi, Reiter; arXiv 2026.
- [The Carnot Bound](https://arxiv.org/html/2603.11797): Lewis-Pye and O'Grady, arXiv 2026.
- [Ditto: Generalized Reconfigurable Linearizable Reads](https://arxiv.org/pdf/2610.00702): Panas, arXiv 2026.

## ***Related Notes***
---
*This note sits on top of the consensus basics and next to the other ways of changing a quorum system.*

- [[Paxos]] — MultiPaxos, the protocol being compartmentalized.
- [[Raft]] — Batching, pipelining and read paths in Raft; HovercRaft's base.
- [[Flexible Quorums]] — The overlap rule behind acceptor grids and smaller read quorums.
- [[Weighted and Dynamic Quorums]] — Another way to reshape quorums, for latency rather than load.
- [[Reconfiguration]] — Matchmaker Paxos, and replacing failed machines in a larger deployment.
- [[Leaderless Consensus]] — Mencius, EPaxos and CURP: spreading or skipping the leader instead.
- [[Byzantine Fault Tolerance]] — ISS, Narwhal and DAG protocols: the same data/order split for BFT.
- [[Replication]] — Replicated state machines in general.
- [[Partitioning]] — Splitting state so each part has its own log.
- [[Auto-Sharding]] — Moving ranges around when one gets hot.
- [[Distributed Transactions]] — The price of partitioning.
- [[Erasure Coding]] — Coding log entries to cut leader bandwidth.
- [[Erasure-Coded Consensus]] — RS-Paxos, CRaft, FlexRaft, Crossword and eAID side by side, with the quorum-overlap rule they share.
- [[Shared Logs]] — Storage and ordering as separate services.
- [[Logs and Streaming]] — Logs as the core abstraction.
- [[Leases and Fencing]] — Lease reads and leader leases.
- [[Deterministic Transactions]] — Ordering first so execution can be parallel.
- [[Parallel State Machine Replication]] — Eve, P-SMR, Rolis and Block-STM: using every core once ordering is fast.
- [[Queueing Theory for Systems]] — Why the busiest component sets throughput and latency rises near saturation.
- [[Wide-Area Consensus]] — Leader placement, zone quorums and local reads across regions.
- [[Network-Ordered Replication]] — Taking ordering off the leader entirely by having a switch sequence requests (NOPaxos, Hydra).
- [[Local Reads and Read Leases]] — Quorum reads next to leader reads, read leases and Bodega's roster leases.
