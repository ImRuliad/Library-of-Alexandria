---
aliases:
  - Order Fairness
  - Order-Fair Consensus
  - Ordered Consensus
  - Fair Sequencing
tags:
  - distributed-systems
  - frontier
  - consensus
  - byzantine-fault-tolerance
  - fairness
  - mev
  - financial-exchanges
status: complete
sources:
  - https://eprint.iacr.org/2020/269
  - https://eprint.iacr.org/2020/269.pdf
  - https://eprint.iacr.org/2021/1465
  - https://www.cs.cornell.edu/lorenzo/papers/Zhang20Byzantine.pdf
  - https://www.usenix.org/conference/osdi20/presentation/zhang-yunhao
  - https://www.usenix.org/node/318518
  - https://arxiv.org/abs/2112.06615
  - https://crypto.unibe.ch/2022/04/14/quickfairorder.html
  - https://arxiv.org/html/2411.09981v3
  - https://arxiv.org/pdf/2306.15743
  - https://arxiv.org/pdf/2504.02194
  - https://arxiv.org/pdf/2510.14186
  - https://arxiv.org/abs/1904.05234v1
  - https://econ.umd.edu/publicationprofile/2087
  - https://www.govinfo.gov/content/pkg/FR-2016-03-24/html/2016-06632.htm
  - https://www.sigops.org/s/conferences/hotos/2021/papers/hotos21-s06-ghalayini.pdf
  - https://arxiv.org/pdf/2303.16139
  - https://www.microsoft.com/en-us/research/publication/dbo-response-time-fairness-for-cloud-hosted-financial-exchanges/
  - https://arxiv.org/html/2402.09527v11
  - https://arxiv.org/pdf/2510.13664
  - https://docs.arbitrum.io/how-arbitrum-works/timeboost
  - https://collective.flashbots.net/t/when-ahead-of-time-allocation-fails-the-transition-to-kairos/5640
  - https://docs.arbitrum.io/how-arbitrum-works/timeboost/how-to-use-timeboost
  - https://arxiv.org/html/2511.18328v1
  - https://eips.ethereum.org/EIPS/eip-7805
  - https://www.theblock.co/news/ecosystems/2026-01-28-ethereum-researchers-propose-focil-as-censorship-resistance-headliner-for-hegota-upgrade-387368
  - https://www.theblock.co/amp/post/305028/gnosis-shutter-mev
  - https://ethereum.org/roadmap/hegota/
  - https://cryptonews.net/news/ethereum/33851392/
created: 2026-12-12
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Two Different Questions, Who Decides and Who Was First|Two Different Questions, Who Decides and Who Was First]]
    - [[#The Condorcet Paradox|The Condorcet Paradox]]
    - [[#Absolute vs Relative Ordering|Absolute vs Relative Ordering]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Aequitas and Themis, Ordering by Vote|Aequitas and Themis, Ordering by Vote]]
    - [[#Pompē, Ordering by Median Timestamp|Pompē, Ordering by Median Timestamp]]
    - [[#Worked Example, Byzantine Timestamps Against the Median|Worked Example, Byzantine Timestamps Against the Median]]
    - [[#Blind and Random Ordering|Blind and Random Ordering]]
    - [[#Sequencer Fairness for Exchanges|Sequencer Fairness for Exchanges]]
    - [[#Tommy, Probabilistic Fair Ordering|Tommy, Probabilistic Fair Ordering]]
    - [[#The Approaches Side by Side|The Approaches Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Classic consensus only promises that every replica agrees on **some** order. Fair ordering adds a third property: the agreed order should follow when transactions actually arrived (or were sent), so no single leader, sequencer or fast trader can choose who goes first.*

- **Why it matters:** when the order decides who wins a trade, an auction or a token swap, the party that picks the order can profit from it. In blockchains this is MEV, front-running and sandwich attacks ([Flash Boys 2.0](https://arxiv.org/abs/1904.05234v1)); in stock exchanges it is the latency race ([Budish et al., QJE 2015](https://econ.umd.edu/publicationprofile/2087)).
- **The core impossibility:** "majority of nodes saw A before B" is not transitive. With three nodes and three transactions you can get A before B, B before C and C before A, a Condorcet cycle, so perfect receive-order fairness is impossible once any node can be faulty ([Aequitas, CRYPTO 2020](https://eprint.iacr.org/2020/269.pdf)).
- **Three families of answers:** vote-based **relative** ordering that batches cycles together (Aequitas, Themis, Quick Order Fairness); timestamp-based **absolute** ordering that takes the median of $2f+1$ timestamps (Pompē, Wendy, Hashgraph); and **blind or random** ordering that hides content with threshold encryption or shuffles it ([SoK, Li and Pournaras](https://arxiv.org/html/2411.09981v3)).
- **Exchanges are the second home of the problem:** cloud-hosted exchanges can't buy equal-length cables, so CloudEx (HotOS 2021), DBO (SIGCOMM 2023), Jasper/Onyx and Tommy (HotNets 2025) rebuild fairness from synchronized clocks, delivery-relative clocks or probability.
- **Where it is now (Dec 2026):** the OSDI 2026 paper *Equal Opportunity* argues that limiting Byzantine influence isn't enough, because honest-looking speed advantages still bias the order, and adds controlled randomness ([Zhang et al.](https://www.usenix.org/node/318518)). In production, Arbitrum dropped its Timeboost express-lane auction for per-transaction priority-fee ordering, and Ethereum dropped FOCIL inclusion lists from the Hegotá upgrade on December 10, 2026 ([ethereum.org](https://ethereum.org/roadmap/hegota/)); FOCIL would guarantee inclusion but deliberately not order ([EIP-7805](https://eips.ethereum.org/EIPS/eip-7805)).

## ***The Problem***
---
*In leader-based [[Byzantine Fault Tolerance|BFT]] and in any system with a central sequencer, one party decides the order. If ordering is worth money, that party (or whoever pays it, or whoever is simply closest to it) can extract value at everyone else's expense.*

[[Paxos]], [[Raft]] and PBFT give **safety** (all correct replicas apply the same sequence) and **liveness** (requests eventually commit). Neither property cares *which* sequence. A Byzantine PBFT or HotStuff leader can legally put its own transaction in front of yours, as long as everyone agrees on the result ([Pompē, OSDI 2020](https://www.cs.cornell.edu/lorenzo/papers/Zhang20Byzantine.pdf)). Kelkar, Zhang, Goldfeder and Juels proposed order-fairness as "a third consensus property" for exactly this reason ([Aequitas](https://eprint.iacr.org/2020/269)).

Concretely, the attacks look like this:

| Attack | What the orderer does | Where it shows up |
| --- | --- | --- |
| **Front-running** | sees your large buy, inserts its own buy first, profits from the price move you cause | DEXes, any visible mempool |
| **Back-running** | places its trade right after yours to capture the arbitrage you created | DEXes, liquidations |
| **Sandwich** | front-runs and back-runs you in one block | AMM swaps |
| **Censorship / delay** | leaves your transaction out, or holds it until the opportunity is gone | any leader-based chain |
| **Latency race** | not an attack by the orderer: the fastest participant simply arrives first and wins | stock exchanges, rollup sequencers |

Daian et al. measured bots bidding up fees in "priority gas auctions" to win block position and named the resulting profit **miner extractable value** (now *maximal* extractable value, MEV), warning that it is a "systemic risk to consensus-layer security" ([Flash Boys 2.0](https://arxiv.org/abs/1904.05234v1)). Budish, Cramton and Shim showed the same race in traditional markets: the continuous limit order book processes orders one at a time, so even public information creates arbitrage rents that go to whoever is fastest, fuelling an arms race in speed ([QJE 2015](https://econ.umd.edu/publicationprofile/2087)).

So "fair ordering" covers two related goals:

1. **Remove the orderer's discretion** (Byzantine setting): a malicious leader or a minority of nodes should not be able to pick the order.
2. **Remove or neutralize speed advantages** (exchange setting): participants who reacted equally fast should be treated equally, even if the network delivered their messages at different times.

## ***Foundations***
---
*Fair ordering needs a definition of "first" that faulty nodes can't fake, and the obvious definitions break down. These three ideas explain every protocol below.*

### Two Different Questions, Who Decides and Who Was First

There is no global clock that says when a transaction was *sent* ([[Time and Clocks]]). Nodes only know when they *received* it, and different nodes receive messages in different orders. Every fair-ordering scheme therefore picks a proxy for "first":

- **Receive order, by vote:** if enough nodes received A before B, A goes first ([Aequitas](https://eprint.iacr.org/2020/269.pdf)).
- **Receive time, by timestamp:** each node stamps arrival time from its own clock, and the system combines the stamps robustly ([Pompē](https://www.cs.cornell.edu/lorenzo/papers/Zhang20Byzantine.pdf)). This needs reasonably [[Clock Synchronization|synchronized clocks]].
- **Send time or response time:** exchanges care about how fast a participant *reacted* to market data, which needs either synchronized clocks at the edges (CloudEx) or clocks measured relative to data delivery (DBO).

### The Condorcet Paradox

Majority preference among three or more voters can be cyclic. Fair-ordering protocols inherit this from social choice theory.

Take three nodes $N_1, N_2, N_3$ and three transactions $x, y, z$ arriving in rotated orders:

| Node | Received order |
| --- | --- |
| $N_1$ | x, y, z |
| $N_2$ | y, z, x |
| $N_3$ | z, x, y |

Count pairwise majorities: $x$ before $y$ at $N_1, N_3$ (2 of 3); $y$ before $z$ at $N_1, N_2$ (2 of 3); $z$ before $x$ at $N_2, N_3$ (2 of 3). The majority says $x \prec y \prec z \prec x$, which no linear order can satisfy. Kelkar et al. prove that no protocol achieves consistency, liveness and receive-order fairness together when the network is asynchronous (or the external delay bound is large), and that this holds even for $\gamma = 1$ once a single node can be corrupted ([Aequitas, Theorems 4.3 and 4.4](https://eprint.iacr.org/2020/269.pdf)).

The paradox isn't only theoretical. Vafadar and Khabbazian show a client can *manufacture* a cycle by sending a few transactions to different node groups across a short pause, trapping honest transactions inside it; in their simulation two adversarial transactions with a pause of 50 average transaction gaps trapped about 49 honest ones ([Condorcet Attack](https://arxiv.org/pdf/2306.15743)).

### Absolute vs Relative Ordering

*The field splits on whether a transaction's position comes from a number attached to it (absolute) or from pairwise comparisons with other transactions (relative).*

- **Relative ordering** asks "did a $\gamma$ fraction of nodes see A before B?" and builds a dependency graph. Cycles become a single batch. The guarantee is **$\gamma$-batch-order-fairness**: if at least a $\gamma$ fraction of nodes received A before B, A lands in an earlier or the same batch ([SoK](https://arxiv.org/html/2411.09981v3)).
- **Absolute ordering** gives each transaction one robust timestamp and sorts by it. The guarantee is **ordering linearizability**: if every correct node's timestamp for A is below every correct node's timestamp for B, A comes first ([Pompē](https://www.cs.cornell.edu/lorenzo/papers/Zhang20Byzantine.pdf)).

The trade: relative ordering needs no clocks but tolerates fewer faults and pays $O(m^2)$ to compare $m$ transactions; absolute ordering keeps the usual $n \ge 3f+1$ and sorts in $O(m \log m)$, but trusts clocks and only orders transactions whose timestamps are clearly separated ([SoK, Tables 2 and 3](https://arxiv.org/html/2411.09981v3)).

## ***How We Got Here***
---
*Fair ordering grew out of two communities at once: blockchain researchers fighting MEV and networking researchers trying to move exchanges into the cloud. They met around 2025 when both started treating clock error as the thing to model.*

```mermaid
timeline
    title Fair ordering, from exchanges and blockchains
    2015 : Frequent batch auctions (Budish, Cramton, Shim)
    2016 : SEC reviews IEX and its 350 microsecond speed bump
    2019 : Flash Boys 2.0 names MEV
    2020 : Aequitas defines order-fairness (CRYPTO)
         : Pompe, ordering linearizability (OSDI)
    2021 : CloudEx, fair exchange in the cloud (HotOS)
    2022 : Quick Order Fairness, n > 3f (FC)
    2023 : Themis, standard liveness (CCS)
         : DBO, response time fairness (SIGCOMM)
    2025 : Arbitrum Timeboost goes live (April)
         : FairDAG on DAG consensus (PVLDB)
         : Tommy, probabilistic ordering (HotNets)
    2026 : Equal Opportunity and Pompe-SRO (OSDI)
         : FOCIL scheduled for Hegota, then declined (Dec 10)
         : Arbitrum replaces Timeboost with priority-fee rounds
```

- **Physical fairness (to 2016).** On-premise exchanges equalize access with equal-length cables and fan-out switches ([DBO](https://arxiv.org/pdf/2303.16139)). IEX went further and *slowed everyone down*: its POP/coil delay adds "350 microseconds of one-way latency," equivalent to about 38 miles of fiber, as described in the SEC's 2016 review of its exchange application ([Federal Register, Mar 2016](https://www.govinfo.gov/content/pkg/FR-2016-03-24/html/2016-06632.htm)). Budish et al. argued for discrete time instead, auctions every tenth of a second ([QJE 2015](https://econ.umd.edu/publicationprofile/2087)).
- **MEV becomes a consensus problem (2019 to 2020).** Flash Boys 2.0 made ordering a security concern. Aequitas (Kelkar, Zhang, Goldfeder, Juels) formalized receive-order fairness and its impossibility ([CRYPTO 2020](https://eprint.iacr.org/2020/269)); Pompē (Zhang, Setty, Chen, Zhou, Alvisi) took the timestamp route and separated ordering from consensus ([OSDI 2020](https://www.usenix.org/conference/osdi20/presentation/zhang-yunhao)).
- **Better protocols (2021 to 2023).** Quick Order Fairness (Cachin, Mićić, Steinhauer, Zanolini) reached the optimal one-third resilience with quadratic messages ([FC 2022](https://crypto.unibe.ch/2022/04/14/quickfairorder.html)); Themis (Kelkar, Deb, Long, Juels, Kannan) fixed Aequitas's weak liveness and plugged into HotStuff ([CCS 2023](https://eprint.iacr.org/2021/1465)).
- **Exchanges move to the cloud (2021 to 2025).** CloudEx used Huygens clock sync with hold-and-release buffers ([HotOS 2021](https://www.sigops.org/s/conferences/hotos/2021/papers/hotos21-s06-ghalayini.pdf)); DBO removed the need for synchronized clocks ([SIGCOMM 2023](https://www.microsoft.com/en-us/research/publication/dbo-response-time-fairness-for-cloud-hosted-financial-exchanges/)); Jasper/Onyx scaled multicast to about 1,000 receivers ([arXiv 2402.09527](https://arxiv.org/html/2402.09527v11)).
- **Probability and randomness (2025 to 2026).** Tommy turned clock error into a probability of order ([HotNets 2025](https://arxiv.org/pdf/2510.13664)); Equal Opportunity added a secret random oracle to Pompē ([OSDI 2026](https://www.usenix.org/node/318518)).

## ***How It Works***
---
*Every protocol below does two things: it collects each node's local view of arrival, then combines those views with a rule that faulty nodes can't steer. The rule is what differs.*

### Aequitas and Themis, Ordering by Vote

*Aequitas showed that vote-based fairness can sit on top of any consensus protocol; Themis made it fast enough to use and live under standard assumptions.*

**Aequitas** runs three stages ([CRYPTO 2020](https://eprint.iacr.org/2020/269.pdf)):

1. **Gossip.** Each node FIFO-broadcasts transactions in the order it received them, so every node knows every other node's local order.
2. **Agreement.** For each transaction, nodes run set Byzantine agreement on *whose* local logs will decide its position, so a faulty node can't count twice or be counted selectively.
3. **Finalization.** Nodes build a graph with an edge $A \to B$ when enough logs put A first, condense strongly connected components (the Condorcet cycles) into single blocks, and output blocks in topological order.

The fault bound depends on the fairness parameter $\gamma$:

$$
n > \frac{4f}{2\gamma - 1} \quad\text{(asynchronous)}, \qquad n > \frac{2f}{2\gamma - 1} \quad\text{(synchronous)}
$$

*In plain English:* the stronger the fairness you ask for ($\gamma$ near 1), the more honest nodes you need; at $\gamma = 1$ the asynchronous protocol needs $n > 4f$, more than BFT's usual $n > 3f$. *Worked example:* with $f = 1$ and $\gamma = 1$, you need at least 5 nodes; with $\gamma = 0.75$, $4f/(2\gamma-1) = 4/0.5 = 8$, so you need 9 nodes. The intuition from the SoK: after up to $f$ liars, the honest votes must still form a majority, $\gamma n - f > n/2$ ([SoK](https://arxiv.org/html/2411.09981v3)).

Aequitas had **weak liveness**: in its leaderless form a transaction can be stuck until later transactions "flush it out," and a long cycle can stall delivery even with all nodes honest ([Aequitas](https://eprint.iacr.org/2020/269.pdf); [SoK](https://arxiv.org/html/2411.09981v3)).

**Themis** keeps $\gamma$-batch-order-fairness with $n \ge 4f+1$ but gets standard liveness ([CCS 2023](https://eprint.iacr.org/2021/1465)). It is leader-based on HotStuff: the leader collects local orders, builds the graph and proposes; replicas check that the proposal respects the graph. Its key trick is **batch unspooling**, which lets it commit transactions inside a cycle before the whole cycle has been observed, instead of waiting indefinitely ([SoK](https://arxiv.org/html/2411.09981v3)). Inside a cycle Themis breaks a Hamiltonian cycle at one point, which is exactly what the Condorcet attack exploits ([Vafadar and Khabbazian](https://arxiv.org/pdf/2306.15743)).

**Quick Order Fairness** keeps the relative approach but defines *differential* order fairness, ties it to standard consensus validity, and tolerates up to one third of processes faulty with quadratic amortized messages ([arXiv 2112.06615](https://arxiv.org/abs/2112.06615)). The SoK notes its liveness depends on all nodes behaving, a weakness in practice ([SoK](https://arxiv.org/html/2411.09981v3)).

### Pompē, Ordering by Median Timestamp

*Pompē asks every node for a timestamp, takes the median of $2f+1$, and fixes the order before consensus starts, so the leader only decides what is in a slot, not where things go.*

Pompē runs with $n = 3f+1$ and splits each command's life into two phases ([OSDI 2020](https://www.cs.cornell.edu/lorenzo/papers/Zhang20Byzantine.pdf)):

```mermaid
sequenceDiagram
    participant C as Proposer of command c
    participant R1 as Node 1
    participant R2 as Node 2
    participant R3 as Node 3
    participant R4 as Node 4 (Byzantine)
    Note over C,R4: Ordering phase
    C->>R1: request timestamp(c)
    C->>R2: request timestamp(c)
    C->>R3: request timestamp(c)
    C->>R4: request timestamp(c)
    R1-->>C: signed ts 100
    R2-->>C: signed ts 102
    R4-->>C: signed ts 1 (lie)
    Note over C: first 2f+1 = 3 replies, median = 100
    C->>R1: sequence(c, ts 100, 3 signatures)
    C->>R2: sequence(c, ts 100, 3 signatures)
    C->>R3: sequence(c, ts 100, 3 signatures)
    R1-->>C: accept
    R2-->>C: accept
    R3-->>C: accept
    Note over C,R4: Consensus phase: leader runs HotStuff on a time-slot, replicas sort by timestamp
```

1. **Ordering phase.** Collect signed timestamps from $2f+1$ nodes, take the **median** as the command's timestamp, and broadcast it with the signatures; once $2f+1$ nodes accept, the command is *sequenced*. Nodes refuse timestamps below a threshold that tracks already-stable commands, so you can't backdate into history.
2. **Consensus phase.** A standard leader-based BFT protocol (SBFT or HotStuff in the paper) agrees on the set of sequenced commands for each time slot. Every replica sorts them by timestamp, breaking ties by hash.

**Why the median is safe:** among $2f+1$ replies at most $f$ are Byzantine. Sorted, the median has at least $f$ values at or below it and $f$ at or above, so it can't be lower than the lowest correct timestamp or higher than the highest correct one ([Pompē, Lemma 4.1](https://www.cs.cornell.edu/lorenzo/papers/Zhang20Byzantine.pdf)).

$$
\min_{i \in \text{correct}} t_i(c) \;\le\; \operatorname{median}\big(t_1(c),\dots,t_{2f+1}(c)\big) \;\le\; \max_{i \in \text{correct}} t_i(c)
$$

*In plain English:* lying nodes can nudge the timestamp around inside the range honest nodes reported, but never outside it. That gives **ordering linearizability**: if all correct stamps for $c_1$ precede all correct stamps for $c_2$, $c_1$ goes first.

Pompē's numbers: in one datacenter with 4 nodes, Pompē-HotStuff reached 361,687 commands/s versus HotStuff's 253,360 (about 40% more) at about 6% more latency; across three datacenters it kept 315,753 commands/s while HotStuff dropped to 6,160, because ordering work is spread over all nodes rather than funnelled through the leader ([Pompē](https://www.cs.cornell.edu/lorenzo/papers/Zhang20Byzantine.pdf)).

### Worked Example, Byzantine Timestamps Against the Median

*The median bounds a liar, but only within the honest range. When two commands' honest ranges overlap, Byzantine nodes and fast networks still decide.*

Four nodes ($f = 1$). Two commands, $a$ and $b$, reach the honest nodes at these local times (µs):

| Node | $t(a)$ | $t(b)$ |
| --- | --- | --- |
| N1 (honest) | 100 | 103 |
| N2 (honest) | 102 | 101 |
| N3 (honest) | 104 | 105 |
| N4 (Byzantine) | wants $b$ first | |

- **Case 1, separated:** if every honest $t(a)$ were below every honest $t(b)$ (say $b$ arrived at 110, 111, 112), any median for $a$ is at most 104 and any median for $b$ at least 110. $a$ wins no matter what N4 says.
- **Case 2, overlapping (the table above):** honest ranges are $a \in [100, 104]$ and $b \in [101, 105]$. The proposer of $b$ asks N2, N3, N4; N4 replies 0, so the replies sort to $\{0, 101, 105\}$ and the median is 101. The proposer of $a$ happens to hear from N1, N3, N4 first; N4 replies 999, so the replies sort to $\{100, 104, 999\}$ and the median is 104. Result: $b$ (101) precedes $a$ (104), and ordering linearizability is not violated, because the honest ranges overlap.

This is the "Byzantine democracy" Pompē's authors acknowledge: Byzantine nodes can still exploit timing, delay or selectively include timestamped commands ([Pompē](https://www.cs.cornell.edu/lorenzo/papers/Zhang20Byzantine.pdf)). The SoK adds that prior definitions missed a node *swapping* medians between two commands, and proposes **f-robust median order**: $a$ is robustly before $b$ if the $(n/2+f+1)$-th smallest timestamp of $a$ is below the $(n/2-f)$-th smallest of $b$ ([SoK, Definition 2](https://arxiv.org/html/2411.09981v3)). Equal Opportunity (OSDI 2026) goes further: even with no Byzantine nodes, a participant on a faster network or closer to the nodes lands consistently earlier inside the honest range, so it adds randomness to equalize such cases ([Zhang et al.](https://www.usenix.org/node/318518)).

### Blind and Random Ordering

*If the orderer can't read a transaction until its position is fixed, it can't front-run it. If positions within a batch are random, being slightly faster stops paying.*

- **Blind ordering (commit, then reveal).** Users encrypt transactions to a threshold key held by a committee; the key is released only after the order is final. The SoK calls this "the only effective protection against local reordering," noting time-lock puzzles are weaker because solving time varies ([SoK](https://arxiv.org/html/2411.09981v3)). Gnosis Chain shipped a Shutter-based encrypted mempool in July 2024, where a threshold of "Keypers" cooperate to decrypt; users opt in by adding a separate RPC ([The Block, Jul 2024](https://www.theblock.co/amp/post/305028/gnosis-shutter-mev)). Blind ordering doesn't help against a latency race on public information, and it adds a decryption round.
- **Random ordering.** Helix, BlindPerm and permutation modules (Π³, MEVade) shuffle transactions within a committed batch so every ordering is equally likely ([SoK](https://arxiv.org/html/2411.09981v3)). **Pompē-SRO** combines both ideas: a *secret random oracle*, built from trusted hardware or threshold verifiable random functions, randomizes ordering among "equally qualified" candidates, and the authors report it mitigates front-running and sandwich attacks at a moderate latency cost ([OSDI 2026](https://www.usenix.org/node/318518)).

### Sequencer Fairness for Exchanges

*A financial exchange is a single sequencer with no Byzantine nodes; the threat is unequal network delay. Cloud exchanges rebuild "equal-length cables" in software.*

An exchange owes participants two kinds of fairness: **outbound** (everyone gets market data at the same time) and **inbound** (orders are processed in the order participants produced them).

- **CloudEx** (Stanford/NYU, HotOS 2021) synchronizes gateway clocks with Huygens to a 99th-percentile offset of about 159 ns. Gateways *hold* market data until $t_R = t_M + d_h$ and then release it together; the sequencer *holds* each order until $d_s$ after its gateway timestamp, then releases in timestamp order. Without resequencing, 24.6% of orders were processed out of order; with clock sync and $d_s = 0$ that fell to 8.4%, and a controller tunes $d_h, d_s$ in 5 µs steps to hit a target unfairness ([CloudEx](https://www.sigops.org/s/conferences/hotos/2021/papers/hotos21-s06-ghalayini.pdf)). See [[Clock Synchronization]] and [[PTP in Practice]].
- **DBO** (Microsoft, UIUC, UW, SIGCOMM 2023) targets **response time fairness**: order trades by how fast each participant responded *after receiving* the data. A release buffer at each participant's NIC paces data and keeps a **delivery clock**, "latest data point delivered plus time since then," measured locally, so no clock sync is needed. An ordering buffer at the exchange sorts trades by delivery clock and releases one only after heartbeats show nothing earlier is pending. On Azure with 10 participants at 125K trades/s it reached 100% fairness (57.61% with direct delivery) at 47.19 µs average and 67.41 µs p999 latency ([DBO](https://arxiv.org/pdf/2303.16139)).

```mermaid
flowchart LR
    ME[Matching engine] -->|market data point k| RB1[Release buffer at P1]
    ME -->|market data point k| RB2[Release buffer at P2]
    RB1 -->|delivers k, starts delivery clock| P1[Participant 1]
    RB2 -->|delivers k, starts delivery clock| P2[Participant 2]
    P1 -->|order tagged k plus 12 us| OB[Ordering buffer]
    P2 -->|order tagged k plus 9 us| OB
    OB -->|P2 first, then P1, once heartbeats confirm| ME
```

*Worked example:* data point $k$ reaches P1 at a wall time of 1,000 µs and P2 at 1,040 µs (P2's path is slower). P1 answers 12 µs after delivery, P2 after 9 µs. By arrival at the exchange P1 is first (1,012 vs 1,049), but by delivery clock P2 reacted faster ($k$+9 vs $k$+12), so DBO lets P2's order go first. DBO only guarantees this for responses within its horizon $\delta$ (20 µs in the paper) and trusts the release buffers, which the authors propose putting in provider-controlled SmartNICs ([DBO](https://arxiv.org/pdf/2303.16139)).

- **Jasper/Onyx** (NYU, Stanford, TUM, UIUC, Rutgers) scales CloudEx-style hold-and-release to about 1,000 receivers with an overlay multicast tree (fan-out about 10), packet spraying and [[Tail Latency and Hedging|hedged]] proxies; it reports a median multicast latency of 129 µs at 100 participants on AWS, 43% below AWS Transit Gateway, with a delivery window under 1 µs. Its inbound sequencer releases an order only after seeing higher-timestamped orders or heartbeats from every participant, so a gateway failure blocks it ([arXiv 2402.09527](https://arxiv.org/html/2402.09527v11)).

### Tommy, Probabilistic Fair Ordering

*Instead of pretending clocks are exact or giving up when they aren't, Tommy computes how likely it is that one message really came first, and only orders the pairs it is confident about.*

Tommy (Haseeb, Geng, Mittal, Panda, Narayana, Sivaraman, HotNets 2025) defines **likely-happened-before** $a \xrightarrow{p} b$: the probability that $a$ was sent before $b$ ([arXiv 2510.13664](https://arxiv.org/pdf/2510.13664)). Each client learns the distribution of its clock offset from the sequencer (from ordinary sync probes) and ships it to the sequencer. For two independent, zero-mean Gaussian offsets with spreads $\sigma_a, \sigma_b$ and observed timestamps $t_a < t_b$:

$$
P(a \text{ before } b) = \Phi\!\left(\frac{t_b - t_a}{\sqrt{\sigma_a^2 + \sigma_b^2}}\right)
$$

*In plain English:* the further apart the stamps are relative to the combined clock uncertainty, the surer you are. $\Phi$ is the standard normal CDF; the paper states the Gaussian case reduces to a closed-form normal CDF and uses an FFT convolution for arbitrary distributions. *Worked example:* both clients have $\sigma = 10$ µs, so the denominator is about 14.1 µs. A gap of 10 µs gives $\Phi(0.71) \approx 0.76$, just above the paper's threshold of 0.75, so the sequencer puts a batch boundary between them. A gap of 5 µs gives $\Phi(0.35) \approx 0.64$, so both land in the same batch and neither is ranked ahead.

The sequencer keeps the more likely direction for each pair, forms a tournament graph, cuts batches where confidence exceeds the threshold, and waits until a "safe time" (true times before it with probability such as 0.999) before emitting. Because $\xrightarrow{p}$ isn't always transitive, cycles can appear, and removing the fewest edges to break them is NP-hard (Gaussian offsets happen to be transitive). The paper lists **Byzantine clients manipulating timestamps** as open, pointing to Pompē as a starting point ([Tommy](https://arxiv.org/pdf/2510.13664)). The same group's deadline-based protocols are covered in [[Clock-Assisted Consensus]].

### The Approaches Side by Side

*Pick by threat model: Byzantine orderers need vote or median schemes; a trusted exchange with unequal networks needs clock- or delivery-based sequencing; content-based front-running needs blinding.*

| Approach | Example systems | Fault tolerance | Needs clocks | Ordering cost | Main weakness |
| --- | --- | --- | --- | --- | --- |
| Vote, relative | Aequitas, Themis | $n \ge 4f+1$ at $\gamma = 1$ | no | $O(m^2 n)$ | Condorcet cycles, fewer faults tolerated |
| Vote, differential | Quick Order Fairness | $n > 3f$ | no | $O(m^2 n)$ | liveness needs good behaviour |
| Median timestamp | Pompē, Wendy, Hashgraph | $n \ge 3f+1$ | yes | $O(n \log n)$ | overlapping honest ranges still exploitable |
| Random / blind | BlindPerm, Shutter, Pompē-SRO | $n \ge 3f+1$ | no | $O(m)$ | extra crypto round, speed edge on public info remains |
| Exchange sequencer | CloudEx, Jasper/Onyx | trusted sequencer | yes (ns) | priority queue | unfair when delay exceeds hold window |
| Delivery clock | DBO | trusted buffers | no | priority queue | only within horizon $\delta$, trusts NIC buffers |
| Probabilistic | Tommy | trusted sequencer (Byzantine clients open) | yes, modelled | pairwise, NP-hard cycles | batches when uncertain |

Fault tolerance and complexity rows for BFT protocols follow the SoK's Tables 2 and 3 ([SoK](https://arxiv.org/html/2411.09981v3)); exchange rows come from each system's paper.

## ***Where It Is Now***
---
*As of December 2026, fair ordering is an active research area with a fresh OSDI result, but production systems mostly settle for auctions, inclusion guarantees or opt-in encryption rather than full order-fairness.*

- **Research (2025 to 2026).**
  - *Equal Opportunity* (OSDI 2026, July) reframes the goal: limiting Byzantine influence is not enough, because adversaries with faster networks or proximity to infrastructure bias outcomes without breaking prior conditions. Its secret random oracle and Pompē-SRO give "equally qualified" candidates equal chances ([USENIX](https://www.usenix.org/node/318518)).
  - *FairDAG* (PVLDB vol. 19, 2025) moves fair ordering onto DAG-based consensus, where every replica proposes. FairDAG-RL needs only $n > 3f$ at $\gamma = 1$ versus Themis's $n > 4f$, and beat Themis's geo-distributed throughput by at least 42.1%; FairDAG-AB beat Pompē's throughput by 30.2% at $f = 5$ ([arXiv 2504.02194](https://arxiv.org/pdf/2504.02194)). See [[Byzantine Fault Tolerance#DAG-Based BFT|DAG-based BFT]].
  - *Proof-carrying fair ordering* (AUTIG, preprint) attacks Themis's cost: the leader keeps an incremental graph and ships a proof so followers verify in $O(|P|)$ instead of rebuilding an $O(|B|^2)$ graph ([arXiv 2510.14186](https://arxiv.org/pdf/2510.14186)).
  - The Leeds SoK proposes a "fair consensus factory" that cut Themis's latency by about 40% in its Rust HotStuff experiments ([SoK](https://arxiv.org/html/2411.09981v3)).
- **Rollup sequencers.** Arbitrum One ran **Timeboost** from April 2025: a 60-second express lane sold in a sealed-bid second-price auction, with non-express transactions delayed 200 ms ([Arbitrum docs](https://docs.arbitrum.io/how-arbitrum-works/timeboost)). An August 2025 study found three firms won nearly all rounds, with Wintermute and Selini splitting roughly 97% ([Mamageishvili et al.](https://arxiv.org/html/2511.18328v1)). In February 2026 both moved to buying access through the reseller Kairos, and Arbitrum's share of the top bid fell from about 63% to 15% ([Flashbots](https://collective.flashbots.net/t/when-ahead-of-time-allocation-fails-the-transition-to-kairos/5640); [[Execution Tickets and Attester-Proposer Separation#A Live Experiment, Arbitrum Timeboost|what it means for Ethereum]]). By December 2026 Arbitrum's docs describe Timeboost as decommissioned and replaced by **PGA**: 125 ms rounds (two per 250 ms block) ordered by priority fee, ties broken by arrival, with 97% of fees to the DAO, because Timeboost needed custom tooling and a 60-second single controller didn't suit latency-sensitive AMMs ([Arbitrum PGA docs](https://docs.arbitrum.io/how-arbitrum-works/timeboost/how-to-use-timeboost)). This is a deliberate choice to *sell* order transparently rather than make it fair.
- **Ethereum.** FOCIL (EIP-7805) has a 16-member inclusion-list committee per slot; attesters won't extend a payload that ignores valid lists unless the block is full ([EIP-7805](https://eips.ethereum.org/EIPS/eip-7805)). It was the scheduled consensus headliner for the Hegotá upgrade until December 10, 2026, when it was declined after its champions withdrew support for including it ([Hegotá roadmap](https://ethereum.org/roadmap/hegota/)); all six execution-client teams had backed dropping it on December 3, to focus on quantum-safe cryptography ([CryptoNews](https://cryptonews.net/news/ethereum/33851392/)). It stays on the research agenda with no fork assigned. FOCIL "is unopinionated about the placement of transactions" and doesn't cover blobs or private MEV transactions, so it fixes censorship, not ordering ([The Block, Jan 2026](https://www.theblock.co/news/ecosystems/2026-01-28-ethereum-researchers-propose-focil-as-censorship-resistance-headliner-for-hegota-upgrade-387368)). See [[Proof-of-Stake Consensus]].
- **Exchanges.** The cloud-exchange line (CloudEx, DBO, Jasper/Onyx, Tommy) remains research prototypes and course deployments; we found no public report of a major exchange running one of these designs in production as of late 2026.

## ***Trade-offs & Open Problems***
---
*Every fairness guarantee is weaker than it sounds: it only orders transactions that are clearly separated, it costs fault tolerance or latency, and it can't remove an honest speed advantage without randomness or batching.*

- **Fairness vs fault tolerance.** Vote-based schemes need $n > 4f$ at full strength, versus $n > 3f$ for plain BFT; newer work (Quick Order Fairness, FairDAG-RL) narrows this ([SoK](https://arxiv.org/html/2411.09981v3); [FairDAG](https://arxiv.org/pdf/2504.02194)).
- **Fairness vs latency.** Hold windows (CloudEx $d_s, d_h$), heartbeat waits (DBO, Jasper) and safe-time waits (Tommy) all trade delay for confidence. Larger windows mean fewer unfair orders but slower markets ([CloudEx](https://www.sigops.org/s/conferences/hotos/2021/papers/hotos21-s06-ghalayini.pdf)).
- **Liveness vs fairness.** Waiting to hear from every participant (Jasper's sequencer, Tommy's fixed client set) means one failed gateway or client stalls ordering ([Jasper](https://arxiv.org/html/2402.09527v11); [Tommy](https://arxiv.org/pdf/2510.13664)). Aequitas's long cycles can stall it even with no faults.
- **Byzantine timestamp manipulation.** The median bounds a liar to the honest range, but within overlapping ranges liars and fast clients still decide ([Pompē](https://www.cs.cornell.edu/lorenzo/papers/Zhang20Byzantine.pdf)); clients lying about their own timestamps or clock-offset distributions is open in Tommy, and [[Securing Time|attacks on time sources]] widen the honest range itself.
- **Manufactured cycles.** Clients can deliberately create Condorcet cycles to scramble honest transactions; ranked-pairs ordering, decrypt-then-order and fast broadcast each help partially ([Condorcet Attack](https://arxiv.org/pdf/2306.15743)).
- **Dissemination.** A transaction seen by fewer than $f+1$ honest nodes can be suppressed or have its metadata falsified ([SoK](https://arxiv.org/html/2411.09981v3)), so fair ordering depends on [[Reliable Broadcast]] reaching enough nodes first.
- **Which rule is right?** Arrival order, random order and fee order each have defenders; the SoK notes fee-based ordering may give higher social welfare, and Arbitrum's move from Timeboost to priority fees shows production systems often choose a transparent auction over fairness ([SoK](https://arxiv.org/html/2411.09981v3); [Arbitrum](https://docs.arbitrum.io/how-arbitrum-works/timeboost/how-to-use-timeboost)).
- **Trust in hardware.** DBO trusts release buffers, Pompē-SRO can use TEEs, and blind ordering trusts a key committee; each moves trust rather than removing it (see [[TEE-Attested Block Building]]) ([DBO](https://arxiv.org/pdf/2303.16139); [Equal Opportunity](https://www.usenix.org/node/318518)).

## ***Resources***
---
*Start with the SoK for the map, then Aequitas for the impossibility, Pompē for the timestamp route, and DBO or Tommy for the exchange side. Equal Opportunity is the newest word.*

**Papers**
- [Order-Fairness for Byzantine Consensus (Aequitas)](https://eprint.iacr.org/2020/269.pdf): Kelkar, Zhang, Goldfeder, Juels, CRYPTO 2020.
- [Themis: Fast, Strong Order-Fairness in Byzantine Consensus](https://eprint.iacr.org/2021/1465): Kelkar, Deb, Long, Juels, Kannan, CCS 2023.
- [Byzantine Ordered Consensus without Byzantine Oligarchy (Pompē)](https://www.cs.cornell.edu/lorenzo/papers/Zhang20Byzantine.pdf): Zhang, Setty, Chen, Zhou, Alvisi, OSDI 2020.
- [Equal Opportunity: A Correctness Condition for Ordered Consensus](https://www.usenix.org/node/318518): Zhang et al., OSDI 2026.
- [Quick Order Fairness](https://arxiv.org/abs/2112.06615): Cachin, Mićić, Steinhauer, Zanolini, FC 2022.
- [SoK: Consensus for Fair Message Ordering](https://arxiv.org/html/2411.09981v3): Li and Pournaras, University of Leeds.
- [Condorcet Attack Against Fair Transaction Ordering](https://arxiv.org/pdf/2306.15743): Vafadar and Khabbazian.
- [FairDAG: Consensus Fairness over Multi-Proposer Causal Design](https://arxiv.org/pdf/2504.02194): Kang, Chen, Dinh, Sadoghi, PVLDB 2025.
- [Proof-Carrying Fair Ordering (AUTIG)](https://arxiv.org/pdf/2510.14186): Ren et al., preprint.
- [Flash Boys 2.0](https://arxiv.org/abs/1904.05234v1): Daian et al., 2019 (IEEE S&P 2020).
- [The High-Frequency Trading Arms Race](https://econ.umd.edu/publicationprofile/2087): Budish, Cramton, Shim, QJE 2015.
- [CloudEx: A Fair-Access Financial Exchange in the Cloud](https://www.sigops.org/s/conferences/hotos/2021/papers/hotos21-s06-ghalayini.pdf): Ghalayini et al., HotOS 2021.
- [DBO: Response Time Fairness for Cloud-Hosted Financial Exchanges](https://arxiv.org/pdf/2303.16139): Goyal et al., SIGCOMM 2023.
- [Design and Implementation of a Scalable Financial Exchange in the Public Cloud (Jasper/Onyx)](https://arxiv.org/html/2402.09527v11): Haseeb et al.
- [Beyond Lamport, Towards Probabilistic Fair Ordering (Tommy)](https://arxiv.org/pdf/2510.13664): Haseeb et al., HotNets 2025.
- [TimeBoost: Do Ahead-of-Time Auctions Work?](https://arxiv.org/html/2511.18328v1): Mamageishvili et al.

**Specs and docs**
- [EIP-7805: Fork-choice enforced Inclusion Lists (FOCIL)](https://eips.ethereum.org/EIPS/eip-7805)
- [Ethereum Hegotá roadmap page](https://ethereum.org/roadmap/hegota/)
- [Arbitrum Timeboost (decommissioned)](https://docs.arbitrum.io/how-arbitrum-works/timeboost) and [PGA ordering](https://docs.arbitrum.io/how-arbitrum-works/timeboost/how-to-use-timeboost)
- [SEC notice on IEX's exchange application, Federal Register, Mar 24 2016](https://www.govinfo.gov/content/pkg/FR-2016-03-24/html/2016-06632.htm)

## ***Related Notes***
---
*Fair ordering sits between consensus, clocks and markets; these notes cover the pieces it builds on.*

- [[Byzantine Fault Tolerance]]: the consensus layer fair ordering adds a third property to.
- [[Clock-Assisted Consensus]]: deadlines and synchronized clocks for speed; Tommy and Aspen come from the same line.
- [[Network-Ordered Replication]]: a network sequencer decides the order, which is where fairness questions start.
- [[Leaderless Consensus]]: removing the leader is one way to remove its ordering power.
- [[Clock Synchronization]] and [[PTP in Practice]]: what timestamp-based fairness depends on.
- [[Time and Clocks]]: happened-before, which Tommy's likely-happened-before extends.
- [[Securing Time]]: attacks on time sources widen the window an attacker can exploit.
- [[Reliable Broadcast]]: fair ordering needs transactions to reach enough honest nodes first.
- [[Proof-of-Stake Consensus]]: Ethereum's slots, proposers and the forks that carry FOCIL.
- [[Enshrined Proposer-Builder Separation]]: Ethereum's builder market moved in-protocol (EIP-7732); FOCIL is its censorship-resistance complement.
- [[Execution Tickets and Attester-Proposer Separation]]: selling ordering rights ahead of time, with Timeboost as the test case.
- [[Blockspace Auctions and Builder Markets]]: who wins the right to order an Ethereum block, what they pay, and how open and sealed auctions compare.
- [[Based Preconfirmations and Proposer Lookahead]]: based rollups hand L2 ordering to L1 proposers, and preconfirmations sell early, slashable promises about it.
- [[Accountability and BFT Forensics]]: proving misbehaviour, which ordering manipulation usually escapes.
- [[Shared Sequencers]]: one ordering service for many rollups, and why it makes latency races more wasteful under first-come ordering.
- [[Synchronous Composability Across Rollups]]: one builder ordering L1 and several rollups at once, and the cross-domain MEV that creates.
- [[Rollup Escape Hatches and Forced Inclusion]]: rollups' version of guaranteed inclusion, and why a forced transaction can still be made to fail.
- [[Tail Latency and Hedging]]: hedged multicast in Jasper.
- [[Intent-Based Interop and Solvers]]: CoW's batch auctions with uniform clearing prices, and solvers seeing order flow first.
- [[Stablecoin Freezes and Issuer Blacklists]]: issuer freezes are transactions too, and targets now pay proposers to get their escape ordered first.
- [[Proposer Boost and Reorg Attacks]]: timing games, where proposers delay blocks to capture more MEV, and the honest reorgs that limit them.
- [[TEE-Attested Block Building]]: running the orderer in trusted hardware so outsiders can check which ordering code it runs.
- [[Private Order Flow and Protected Transactions]]: the off-protocol answer in production today: protect RPCs and order-flow auctions that hide swaps from sandwich bots by trusting builders and searchers, and how that leaks.
- [[Bribery and Commitment Attacks on Consensus]]: paying or threatening voters, and the price of silencing an inclusion-list committee.
