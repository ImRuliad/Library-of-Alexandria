---
tags:
  - distributed-systems
  - consensus
  - byzantine
  - finality
  - quorums
  - blockchain
  - frontier
status: complete
sources:
  - https://arxiv.org/abs/2508.10862v7
  - https://arxiv.org/pdf/2508.10862v7
  - https://arxiv.org/html/2508.10862v6
  - https://fc26.ifca.ai/preproceedings/171.pdf
  - https://dankradfeist.de/tempo/2025/12/31/minimmit-simple-fast-consensus.html
  - https://www.cs.utexas.edu/ftp/techreports/tr04-07.pdf
  - https://arxiv.org/abs/2102.12825v3
  - https://decentralizedthoughts.github.io/2021-03-03-2-round-bft-smr-with-n-equals-4-f-equals-1
  - https://eprint.iacr.org/2026/1520
  - https://arxiv.org/abs/2102.07240v3
  - https://anza.xyz/blog/alpenglow-a-new-consensus-for-solana
  - https://raw.githubusercontent.com/solana-foundation/solana-improvement-documents/main/proposals/0326-alpenglow.md
  - https://helius.dev/blog/alpenglow
  - https://solanacompass.com/news/what-solanas-alpenglow-upgrade-changes-validator-costs-finality-and-96-fast-path-finalization-from-the-test-cluster
  - https://arxiv.org/abs/2510.01216v1
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2025.42
  - https://www.usenix.org/conference/usenixsecurity26/presentation/shrestha
  - https://arxiv.org/pdf/2607.04789
  - https://www.alphaxiv.org/abs/2607.21021
  - https://arxiv.org/html/2603.11797v1
  - https://notes.ethereum.org/@yannvon/S1wIxIDqbe
  - https://crypto.news/vitalik-buterin-breaks-down-ethereum-strawmaps-plan-for-faster-slots-and-finality/
  - https://crypto.news/ethereum-eyes-faster-tougher-finality-with-minimmit/
  - https://github.com/ethereum/ethereum-org-website/issues/19895
  - https://tempo.com/docs/concepts/blockspace/finality/
created: 2026-11-29
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Counting Rounds: Three Names for the Same Thing|Counting Rounds: Three Names for the Same Thing]]
    - [[#Why Classic BFT Needs Two Voting Rounds|Why Classic BFT Needs Two Voting Rounds]]
    - [[#The Recovery Argument Behind 5f+1|The Recovery Argument Behind 5f+1]]
    - [[#Signatures Buy Two Nodes: 5f-1|Signatures Buy Two Nodes: 5f-1]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Minimmit: Two Thresholds, One Vote|Minimmit: Two Thresholds, One Vote]]
    - [[#Votor: Fast and Slow Paths in Parallel|Votor: Fast and Slow Paths in Parallel]]
    - [[#Tunable Fast Paths: Kudzu, Hydrangea and Orcaella|Tunable Fast Paths: Kudzu, Hydrangea and Orcaella]]
    - [[#DAGs and Information-Theoretic Versions: Odontoceti and Quintus|DAGs and Information-Theoretic Versions: Odontoceti and Quintus]]
    - [[#The Bandwidth Price: Erasure Coding Floors|The Bandwidth Price: Erasure Coding Floors]]
    - [[#Side by Side|Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Classic [[Byzantine Fault Tolerance]] with $n = 3f + 1$ nodes needs two rounds of voting before a block is final. One-round protocols finalize after a single vote by shrinking the tolerated fault fraction from one third to about one fifth, and Solana and Ethereum are both betting that the trade is worth it.*

- **The trade.** With $n \ge 5f + 1$ nodes, a block that collects $n - f$ votes in one round (about 80% of the nodes) can be final at once, because any value the next leader might be tricked into proposing instead can gather at most $2f$ supporters, which is fewer than the $n - 3f$ that the final value is guaranteed to show ([Martin, Alvisi, FaB Paxos](https://www.cs.utexas.edu/ftp/techreports/tr04-07.pdf); [Xiang, 2021](https://decentralizedthoughts.github.io/2021-03-03-2-round-bft-smr-with-n-equals-4-f-equals-1)).
- **The exact bound.** FaB claimed $5f + 1$ was necessary; with signatures and nodes that both propose and vote, $5f - 1$ is necessary and sufficient ([Kuznetsov, Tonkikh, Zhang, 2021](https://arxiv.org/abs/2102.12825v3)). Without signatures, $5f + 1$ is achievable and is what Quintus targets ([ePrint 2026/1520](https://eprint.iacr.org/2026/1520)).
- **Minimmit** (Commonware and LSE, 2025) splits the thresholds: $2f + 1$ votes are enough to move to the next view, $n - f$ votes finalize. It has no slow path ([arXiv v7](https://arxiv.org/abs/2508.10862v7)).
- **Solana's Votor** (part of Alpenglow) runs a one-round fast path at 80% of stake and a two-round slow path at 60% at the same time, and finalizes on whichever finishes first ([Anza](https://anza.xyz/blog/alpenglow-a-new-consensus-for-solana); [SIMD-0326](https://raw.githubusercontent.com/solana-foundation/solana-improvement-documents/main/proposals/0326-alpenglow.md)).
- **Where it is now (Nov 2026):** Votor has run Solana mainnet since October 21, 2026 ([Helius](https://helius.dev/blog/alpenglow)). Ethereum's February 2026 strawmap names Minimmit as the route to finality in seconds, but ethereum.org's own November 2026 audit calls it a roughly 2029 target with no fork assigned ([ethereum.org issue #19895](https://github.com/ethereum/ethereum-org-website/issues/19895)). Research in 2026 has moved to hybrid crash/Byzantine models (Hydrangea, Orcaella), DAG and signature-free versions, and the bandwidth cost of skipping a round.

## ***The Problem***
---
*Every voting round in a geo-distributed validator set costs a wide-area message delay, and at Ethereum's scale a round costs minutes. Removing one round is the largest latency cut left once the network itself is fixed.*

- **Rounds are the latency.** Leader-based BFT protocols such as PBFT, Tendermint and [[Simplex Consensus|Simplex]] finalize after a proposal and two voting rounds, three message delays in the good case. At $n = 3f + 1$, three rounds is optimal, which Minimmit's authors cite as the known result ([Minimmit](https://arxiv.org/pdf/2508.10862v7)), and why newer DAG protocols like Mysticeti also stop at three (see [[Byzantine Fault Tolerance]] and [[Leaderless Consensus]]).
- **Across a planet, a round is about 100 ms.** In Minimmit's 50-node, ten-region simulation, a full view of the three-round Simplex protocol took about 195 ms and end-to-end transaction latency about 494 ms; every round cut removes a wide-area hop ([Minimmit v7, Table 3](https://arxiv.org/pdf/2508.10862v7)). [[Wide-Area Consensus]] covers why those hops dominate.
- **On Ethereum, a round is minutes.** Casper FFG justifies and then finalizes checkpoints a full epoch apart, so finality takes about 16 minutes (two 6.4-minute epochs plus expected waiting); an Ethereum Foundation research note estimates that saving one voting round could speed finality by up to 40% ([EF note](https://notes.ethereum.org/@yannvon/S1wIxIDqbe)). See [[Proof-of-Stake Consensus]].
- **The catch.** Finality is the property people pay for: an exchange credits a deposit, a bridge releases funds. Making it faster by lowering the fault threshold changes what an attacker has to control, so the question is not only "how fast" but "safe against whom".

## ***Foundations***
---
*Everything here is quorum intersection arithmetic. The one new idea is that safety has to survive not only two conflicting votes but also a leader change, where the next leader must recover a possibly final value from an incomplete set of reports.*

### Counting Rounds: Three Names for the Same Thing

Papers count differently, which makes "one-round" and "two-round" mean the same protocol:

| Name | What is counted | Minimmit-style protocol | PBFT-style protocol |
|---|---|---|---|
| Voting rounds | Rounds of votes after the proposal | 1 | 2 |
| "$k$-round finality" | Message delays including the proposal | 2 | 3 |
| Good-case latency | Multiples of actual delay $\delta$ | $2\delta$ | $3\delta$ |
| "Two-step" / "fast" (FaB, Kuznetsov et al.) | Message delays from proposal to decision | 2 | 3 |

This note says *one-round finality* for "one voting round", the backlog's and Ethereum's usage. Minimmit, Hydrangea and Quintus call the same thing "2-round finality" or "two-round good case" ([Minimmit](https://arxiv.org/abs/2508.10862v7); [Hydrangea](https://www.usenix.org/conference/usenixsecurity26/presentation/shrestha); [Quintus](https://eprint.iacr.org/2026/1520)).

### Why Classic BFT Needs Two Voting Rounds

Two quorums of size $q$ out of $n$ overlap in at least

$$
|Q_1 \cap Q_2| \;\ge\; 2q - n
$$

**In plain English:** count both quorums; anything above $n$ was counted twice, so those nodes are in both. With $n = 3f + 1$ and $q = 2f + 1$, the overlap is at least $f + 1$, so at least one honest node is in both, and an honest node votes once per view. That alone stops two conflicting blocks from both collecting a quorum *in the same view* (see [[Byzantine Fault Tolerance]], [[Flexible Quorums]]).

The second round exists for *view changes*. If a block got $2f + 1$ votes, as few as $f + 1$ of them are honest, and the next leader only hears from $n - f = 2f + 1$ nodes, which may include just one of those honest voters. One report cannot be told apart from a Byzantine lie, so the next leader cannot know the block might be final. PBFT and its descendants fix this by voting twice: the first quorum *locks* honest nodes on the block, the second makes it final, and the lock is what the next leader is guaranteed to see.

### The Recovery Argument Behind 5f+1

Skip the second round and the next leader must recover a possibly final block from vote reports alone. Let the finalize quorum be $n - f$ and suppose block $B$ was finalized:

- At least $(n - f) - f = n - 2f$ honest nodes voted for $B$.
- The new leader collects $n - f$ view-change reports, so it misses at most $f$ nodes. At least $n - 3f$ reports come from honest $B$ voters.
- If the old leader equivocated, a conflicting $B'$ can be backed by the remaining honest nodes, at most $(n - f) - (n - 2f) = f$, plus up to $f$ Byzantine nodes: at most $2f$ reports.

The leader can always pick $B$ if $B$'s guaranteed support beats the worst case for $B'$:

$$
n - 3f \;>\; 2f \quad\Longleftrightarrow\quad n \;\ge\; 5f + 1
$$

**In plain English:** a final block must still look like the clear favourite after the adversary hides $f$ of its votes and throws $2f$ votes behind a rival. This is the counting behind FaB Paxos's $5f + 1$ acceptors ([Martin, Alvisi](https://www.cs.utexas.edu/ftp/techreports/tr04-07.pdf)) and behind Dankrad Feist's intuition that one-round finality "can only tolerate less than 20%" malicious nodes ([Feist, Dec 2025](https://dankradfeist.de/tempo/2025/12/31/minimmit-simple-fast-consensus.html)).

**Worked example ($n = 6$, $f = 1$).** Finalize needs $n - f = 5$ votes.
1. Leader P1 (Byzantine) sends block $B$ to P2 to P5 and $B'$ to P6. P2 to P5 vote $B$, and P1 adds its own vote for $B$: 5 votes, $B$ is final.
2. P1 then goes silent. The next leader P2 collects $n - f = 5$ reports: P2, P3, P4, P5 report $B$ and P6 reports $B'$.
3. At worst the adversary removes one $B$ report from that set and has P1 report $B'$ instead: 3 reports for $B$ ($n - 3f = 3$), 2 for $B'$ ($2f = 2$). $B$ still wins, so P2 re-proposes $B$ and nothing final is undone.

With $n = 5$, $f = 1$ the same attack gives 2 against 2, a tie, and the protocol cannot safely choose. That is exactly the failure Xiang describes for $n = 5f$ ([Decentralized Thoughts](https://decentralizedthoughts.github.io/2021-03-03-2-round-bft-smr-with-n-equals-4-f-equals-1)).

### Signatures Buy Two Nodes: 5f-1

FaB's lower bound assumed separate proposer and acceptor roles. If the same nodes propose and vote and the leader signs its proposal, a report set containing two different leader-signed blocks *proves* the leader equivocated, and the recovering leader can wait for one more report from a non-leader to break the tie. That tightens the bound to

$$
n \;\ge\; 5f - 1 \quad\text{(authenticated, two message delays)}
$$

so $n = 4, f = 1$ works ([Kuznetsov, Tonkikh, Zhang, 2021](https://arxiv.org/abs/2102.12825v3); [Xiang, 2021](https://decentralizedthoughts.github.io/2021-03-03-2-round-bft-smr-with-n-equals-4-f-equals-1)). The general version with a fast-path fault budget $t \le f$ is $n \ge 3f + 2t - 1$; Minimmit's authors cite Kuznetsov et al. as showing this is optimal ([Minimmit v7](https://arxiv.org/pdf/2508.10862v7)). Practical protocols still use $5f + 1$, as Minimmit does "for simplicity", because the two extra nodes complicate view changes for little gain at large $n$. Without signatures (information-theoretic), $5f + 1$ is the target, and Quintus (2026) achieves it with $2\delta$ good-case latency ([ePrint 2026/1520](https://eprint.iacr.org/2026/1520)).

## ***How We Got Here***
---
*The idea is twenty years old; what changed in 2025 is that blockchains with hundreds of geo-distributed validators made one saved round worth more than the lost fault tolerance.*

```mermaid
timeline
    title One-round BFT finality
    2004 : FaB Paxos tech report, two-step consensus with 5f+1 acceptors
    2021 : Kuznetsov, Tonkikh, Zhang show 5f-1 is tight with signatures
         : Abraham, Nayak, Ren, Xiang give a 2-round SMR for n equals 4
    2025 : May, Alpenglow (Votor fast and slow paths) and Kudzu
         : Hydrangea adds crash faults to the count
         : Aug, Minimmit separates view-change and finality thresholds
         : Sep, Odontoceti brings 5f+1 to an uncertified DAG
    2026 : Feb, Ethereum strawmap targets seconds finality via Minimmit
         : Jul, Orcaella and Quintus, hybrid and signature-free bounds
         : Oct 21, Votor live on Solana mainnet
```

- **FaB Paxos (UT Austin TR-04-07, 2004).** Martin and Alvisi showed Byzantine consensus can decide in two message delays with $5f + 1$ acceptors, against $3f + 1$ for slower protocols, and argued $5f + 1$ was necessary ([UT Austin TR-04-07](https://www.cs.utexas.edu/ftp/techreports/tr04-07.pdf)). It is the Byzantine cousin of Fast Paxos (see [[Paxos]]), which also buys a round with bigger quorums.
- **The bound corrected (2021).** Kuznetsov, Tonkikh and Zhang showed the "$5f + 1$ is necessary" claim was a mistake for authenticated protocols where processes play every role; $5f - 1$ is tight ([arXiv](https://arxiv.org/abs/2102.12825v3)). Abraham, Nayak, Ren and Xiang reached the same number via good-case latency of Byzantine broadcast: 2-round PBFT-style partially synchronous broadcast is possible if and only if $n \ge 5f - 1$ ([arXiv 2102.07240](https://arxiv.org/abs/2102.07240v3); [Decentralized Thoughts](https://decentralizedthoughts.github.io/2021-03-03-2-round-bft-smr-with-n-equals-4-f-equals-1)).
- **Blockchains pick it up (2025).** Anza's Alpenglow (May 2025) proposed replacing Solana's TowerBFT and Proof-of-History, with Votor for voting and Rotor for data ([Anza](https://anza.xyz/blog/alpenglow-a-new-consensus-for-solana)). Kudzu (DISC 2025) and Hydrangea (USENIX Security 2026) made the fast path conditional on a tunable number of faults ([Kudzu](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2025.42); [Hydrangea](https://www.usenix.org/conference/usenixsecurity26/presentation/shrestha)). Minimmit (August 2025) dropped the slow path entirely ([arXiv](https://arxiv.org/abs/2508.10862v7)), and Odontoceti (September 2025) ported $5f + 1$ to a Mysticeti-style DAG ([arXiv](https://arxiv.org/abs/2510.01216v1)).
- **Adoption (2026).** Minimmit appears in the Financial Cryptography 2026 pre-proceedings ([FC 2026](https://fc26.ifca.ai/preproceedings/171.pdf)), Ethereum's strawmap names it as the path to seconds-level finality, and Votor went live on Solana on October 21, 2026.

## ***How It Works***
---
*Two designs dominate: Minimmit's single path with split thresholds, and Votor's fast path racing a classic slow path. The rest of the field tunes how many and what kind of faults the fast path tolerates.*

### Minimmit: Two Thresholds, One Vote

Minimmit runs in partial synchrony with $n \ge 5f + 1$ and a PKI, in views with a rotating leader $v \bmod n$ ([Minimmit v6](https://arxiv.org/html/2508.10862v6); [v7](https://arxiv.org/pdf/2508.10862v7)). Its key insight, in the authors' words, is that "view progression and transaction finality can operate on different quorum thresholds". Leaving a view on a certificate before anything is final comes from [[Simplex Consensus|Simplex]], whose dummy block is the ancestor of the nullification below.

| Object | Size | Effect |
|---|---|---|
| Vote for block $b$ | 1 signature | Each processor votes for at most one block per view |
| **M-notarisation** ("mini") | $2f + 1$ votes | Enough to leave the view and to build on $b$ |
| **L-notarisation** ("large") | $n - f$ votes | $b$ and its ancestors are **final** |
| Nullification | $2f + 1$ `nullify(v)` | Leave view $v$ with no block |

Rules:
1. **Propose.** The leader of view $v$ extends the block from the latest earlier view $v'$ that has an M-notarisation. Processors vote only if they also see nullifications for every view between $v'$ and $v$.
2. **Advance.** Move to view $v + 1$ on an M-notarisation or a nullification for $v$. Before leaving on an M-notarisation, a processor that has not voted votes for that block, so the leader's block can still reach $n - f$.
3. **Nullify.** Send `nullify(v)` when the $2\Delta$ timer fires before voting, or after seeing $2f + 1$ messages that are nullifies or votes for a different block than one's own.
4. **Finalize.** An L-notarisation finalizes.

Safety: an L-notarisation ($n - f$) and a conflicting M-notarisation ($2f + 1$) overlap in at least $(n - f) + (2f + 1) - n = f + 1$ processors, so no conflicting block can even be built on once a block is final, and no nullification can form for that view either. Liveness is where $5f + 1$ bites: if $2f + 1$ honest processors vote for one block, the remaining $n - 3f$ must still be able to produce $2f + 1$ nullify messages, which needs $n - 3f \ge 2f + 1$ ([Minimmit v6](https://arxiv.org/html/2508.10862v6)).

```mermaid
sequenceDiagram
    participant L as P1 leader
    participant P2
    participant P3
    participant P4
    participant P5
    participant P6
    Note over L,P6: n = 6, f = 1, M = 2f+1 = 3, L = n-f = 5
    L->>P2: propose b (parent M-notarised)
    L->>P3: propose b
    L->>P4: propose b
    L->>P5: propose b
    L->>P6: propose b
    P2->>P3: vote b (to all)
    P3->>P4: vote b (to all)
    Note over P2,P6: after 3 votes, M-notarisation, move to view v+1 and build on b
    P4->>P5: vote b (to all)
    P5->>P6: vote b (to all)
    Note over L,P6: after 5 votes, L-notarisation, b is final (2 message delays)
```

Moving on at $2f + 1$ is why Minimmit's *view* latency is short: the next leader proposes before the current block is final, so finality of one block overlaps proposal of the next. In the authors' simulation (50 processors, ten AWS regions, 32 KB blocks), view latency was 146 ms against 190 ms for Kudzu and 195 ms for Simplex, and transaction latency 366 ms against 410 ms and 494 ms; v7 reports this as 23.1% and 10.7% better than Kudzu ([Minimmit v7](https://arxiv.org/pdf/2508.10862v7)). Earlier versions compared against a Votor-only "R-Alpenglow" and reported 25.8% and 16.9% gains over Simplex and R-Alpenglow ([v6](https://arxiv.org/html/2508.10862v6)). All of these come from the authors' own [[Deterministic Simulation Testing|deterministic simulator]], not a deployment.

Feist notes a side benefit: a chain can keep growing with about 40% of nodes online, if the online ones are honest, because only the $2f + 1$ threshold gates progress ([Feist](https://dankradfeist.de/tempo/2025/12/31/minimmit-simple-fast-consensus.html)).

### Votor: Fast and Slow Paths in Parallel

Votor is the voting half of Solana's Alpenglow (Rotor, the data half, is separate). It uses stake, not node counts ([SIMD-0326](https://raw.githubusercontent.com/solana-foundation/solana-improvement-documents/main/proposals/0326-alpenglow.md)):

| Certificate | Built from | Threshold (of stake) |
|---|---|---|
| Fast-finalization | Notarize votes | 80% |
| Notarization | Notarize votes | 60% |
| Notar-fallback | Notarize or notar-fallback votes | 60% |
| Skip | Skip or skip-fallback votes | 60% |
| Finalization | Finalize votes (round two) | 60% |

```mermaid
flowchart LR
    P[Block proposed in slot s] --> V1[Round 1, each validator casts notarize or skip vote]
    V1 -->|80 percent notarize| FF[Fast-finalized, 1 round]
    V1 -->|60 percent notarize| N[Notarized]
    N --> V2[Round 2, finalize votes]
    V2 -->|60 percent finalize| SF[Finalized, 2 rounds]
    V1 -->|60 percent skip| SK[Slot skipped]
```

Both paths run at once, and "finalization happens as soon as the faster of the two paths terminates" ([Anza](https://anza.xyz/blog/alpenglow-a-new-consensus-for-solana)). The design targets a "20+20" model: safety with up to 20% adversarial stake, and liveness with up to another 20% of stake offline ([Anza](https://anza.xyz/blog/alpenglow-a-new-consensus-for-solana); [Helius](https://helius.dev/blog/alpenglow)).

Why the numbers fit (our arithmetic, following the overlap rule in [[#Why Classic BFT Needs Two Voting Rounds|Foundations]]): a fast-finalization certificate (80%) and a notarization of a different block in the same slot (60%) would share at least $80 + 60 - 100 = 40\%$ of stake, which is more than the 20% adversary, so some honest validator would have voted twice. The slow path gets its safety the classic way, from a second round. Liveness at 40% offline-or-faulty works because 60% thresholds can still be met by the 60% that remains. Leaders hold four-slot windows, and a skip in the first slot lets validators skip the rest of the window in one go ([Helius](https://helius.dev/blog/alpenglow)).

The difference from Minimmit: Votor keeps a slow path, so it still finalizes when 60% but not 80% vote, at the price of waiting for finalization before the next view in the evaluated variant. Minimmit's authors also argue Votor's extra crash tolerance rests on assumptions that do not hold in partial synchrony ([Minimmit v7](https://arxiv.org/pdf/2508.10862v7)).

### Tunable Fast Paths: Kudzu, Hydrangea and Orcaella

Instead of lowering $f$ for everyone, these protocols keep a fast path for the common case of few *actual* faults:

| Protocol | Committee | One-voting-round finality when | Otherwise |
|---|---|---|---|
| Kudzu (DISC 2025) | $n = 3f + 2p + 1$ | At most $p$ replicas misbehave | Classic latency with $f$ Byzantine; erasure-coded dissemination ([DISC](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2025.42)) |
| Hydrangea (USENIX Security 2026) | $n = 3f + 2c + k + 1$ | Total faults (Byzantine or crash) at most $p = \lfloor (c + k)/2 \rfloor$ | Three rounds with $f$ Byzantine and $c$ crash faults; authors prove the fast-path bound tight ([USENIX](https://www.usenix.org/conference/usenixsecurity26/presentation/shrestha)) |
| Orcaella (Mysten Labs, 2026) | $n \ge 5f + 3c + 1$, quorum $n - f - c$ | Always (no fallback needed) | Clients may wait 4 message delays for a "resilient path" safe against extra alive-but-corrupt replicas ([arXiv](https://arxiv.org/pdf/2607.04789)) |

Orcaella's point is that a pure count such as Minimmit's treats every silent replica as a possible equivocator. Separating crashes ($c$) from Byzantine faults ($f$) lets the committee shrink when crashes are the likely failure. Example from the paper: $n = 99$, $f = 16$, $c = 6$, quorum 77; about 22% can fail before liveness is lost and 16% can equivocate while one-round finality stays safe. Its DAG version measured 257 ms ordering latency against 339 ms for a $3f + 1$ Mysticeti baseline at low load ([Orcaella](https://arxiv.org/pdf/2607.04789)). See [[Hybrid Fault Models]] for the crash/Byzantine split and where it comes from.

### DAGs and Information-Theoretic Versions: Odontoceti and Quintus

- **Odontoceti** (Vander Vos, 2025) is an uncertified DAG protocol in the Mysticeti family with $n = 5f + 1$ and a new commit rule, the first DAG protocol to commit in two rounds. It reports 300 ms median latency at 10,000 tx/s and 20 to 25% lower latency than a production protocol in the author's tests ([arXiv](https://arxiv.org/abs/2510.01216v1)). Compare [[Leaderless Consensus]] and [[Asynchronous Consensus]] for DAG background.
- **Quintus** (Liu, Malkhi, Nayak, Shrestha, 2026) drops signatures entirely: $f < n/5$, $2\delta$ good case, $O(n^2)$ messages per view, in a fixed-cadence version ($3\Delta$ views) and a responsive one ([ePrint 2026/1520](https://eprint.iacr.org/2026/1520)). It is the information-theoretic counterpart to the $5f - 1$ authenticated bound.
- **Multimmit** (Lewis-Pye, O'Grady, Clabby, 2026) has many producers disseminate blocks in parallel under $n \ge 5f + 1$ and finalizes leader blocks after one voting round; it reports 383 to 411 ms median latency from 100k to 1M tx/s across 50 validators in 13 regions, and proves that raising resilience alone cannot remove Raptr's second voting round ([alphaXiv](https://www.alphaxiv.org/abs/2607.21021)).

### The Bandwidth Price: Erasure Coding Floors

Big blocks force leaders to send erasure-coded fragments rather than whole blocks (see [[Erasure Coding]], [[Erasure-Coded Consensus]] and the planned [[Erasure-Coded Block Propagation]]). The *data expansion rate* is total bytes sent divided by block size. Lewis-Pye and O'Grady prove that protocols with one voting round cannot get below

$$
\frac{5f + 1}{2f + 2} \;\to\; 2.5
$$

so E-Minimmit's rate of about 2.5 is essentially optimal for its class, while protocols that spend a second voting round can reach about 1.33 ($n \ge 4f + 1$) or 1.5 ($n \ge 3f + 1$) under attack and close to 1 in the good case ([Carnot bound, WIP 2026](https://arxiv.org/html/2603.11797v1)).

**In plain English:** at $f = 9$ ($n = 46$), each block costs a leader $46/20 = 2.3$ times its size in uploads; a two-round protocol could ship near 1 times. When the leader's uplink is the bottleneck, one-round finality can cost throughput even as it saves latency.

### Side by Side

| Protocol | Resilience | Voting rounds to final (good case) | Slow path | Status, Nov 2026 |
|---|---|---|---|---|
| PBFT, Tendermint, Simplex | $n \ge 3f + 1$ | 2 | n/a | Deployed widely |
| FaB Paxos | $5f + 1$ acceptors | 1 | View change | Research |
| Minimmit | $n \ge 5f + 1$ | 1 | None | FC 2026 paper; Ethereum candidate |
| Votor (Alpenglow) | 20% adversarial + 20% offline stake | 1 at 80%, 2 at 60% | Concurrent | Solana mainnet since Oct 21, 2026 |
| Kudzu | $n = 3f + 2p + 1$ | 1 if at most $p$ faulty | Yes | DISC 2025 |
| Hydrangea | $n = 3f + 2c + k + 1$ | 1 if faults are few enough | Yes (3 rounds) | USENIX Security 2026 |
| Orcaella | $n \ge 5f + 3c + 1$ | 1 | Optional resilient path | arXiv 2026 |
| Odontoceti | $n = 5f + 1$ | 1 (DAG) | None | arXiv 2025 |
| Quintus | $n \ge 5f + 1$, no signatures | 1 | None | ePrint 2026 |

## ***Where It Is Now***
---
*As of November 2026, one-round finality is in production on Solana, on Ethereum's long-range roadmap, and the subject of a burst of 2026 papers that refine the fault model rather than the basic idea.*

**Solana (live).**
- Alpenglow's Votor took over Solana mainnet on October 21, 2026, in epoch 1064; Rotor is not live, so blocks still propagate over Turbine ([Helius, updated Oct 26, 2026](https://helius.dev/blog/alpenglow); [SIMD-0326](https://raw.githubusercontent.com/solana-foundation/solana-improvement-documents/main/proposals/0326-alpenglow.md)).
- Anza's simulations with mainnet stake predicted about 150 ms median finality, against about 12.8 seconds under TowerBFT ([Anza](https://anza.xyz/blog/alpenglow-a-new-consensus-for-solana)). On the community test cluster, 96% of blocks finalized via the one-round fast path over about three months, with 214 ms average slots ([SolanaCompass, Aug 7, 2026](https://solanacompass.com/news/what-solanas-alpenglow-upgrade-changes-validator-costs-finality-and-96-fast-path-finalization-from-the-test-cluster)). We found no primary measurement of mainnet finality since the switch; see [[Proof-of-Stake Consensus]] for one third-party sample.

**Ethereum (planned).**
- Finality today takes about 16 minutes under Casper FFG ([EF note](https://notes.ethereum.org/@yannvon/S1wIxIDqbe)).
- The strawmap published by Justin Drake on February 25, 2026 sketches seven forks through 2029, with slots shrinking from 12 seconds toward 2 seconds and finality falling to 6 to 16 seconds via Minimmit ([crypto.news, Feb 26, 2026](https://crypto.news/vitalik-buterin-breaks-down-ethereum-strawmaps-plan-for-faster-slots-and-finality/)).
- In March 2026 Vitalik Buterin wrote that, under the parameters then proposed, Minimmit's formal fault tolerance falls from Casper FFG's 33% to about 17%, while the stake needed to finalize a bad history rises from 67% to 83% and censorship still needs 50% ([crypto.news, Mar 6, 2026](https://crypto.news/ethereum-eyes-faster-tougher-finality-with-minimmit/)). Those figures match finalizing at about five sixths of stake; we could not read his original thread.
- An Ethereum Foundation research note on one-round finality considers raising the threshold to 80% or 83% and lists the open parts: economic security, safety while finality is stalled, combining a one-round gadget with an available chain, and fork choice ([EF note](https://notes.ethereum.org/@yannvon/S1wIxIDqbe)).
- ethereum.org's November 24, 2026 roadmap audit records the path as single-slot finality, then three-slot finality, then Minimmit under Lean Ethereum, and calls finality in seconds a roughly 2029 target with no fork assignment ([issue #19895](https://github.com/ethereum/ethereum-org-website/issues/19895)).

**Elsewhere.** Tempo, whose researcher Dankrad Feist wrote the Minimmit explainer above, documents [[Simplex Consensus|Simplex]] BFT with the classic one-third bound, sub-second finality and a 550 ms block target (537 ms measured over 10,000 mainnet blocks in November 2026) on a permissioned validator set; it does not mention Minimmit ([Tempo docs](https://tempo.com/docs/concepts/blockspace/finality/)).

**Research (2026).** Hybrid crash/Byzantine counting (Orcaella, Hydrangea), signature-free protocols (Quintus), parallel producers (Multimmit) and bandwidth lower bounds (Carnot) all appeared this year; see [[#How It Works|How It Works]].

## ***Trade-offs & Open Problems***
---
*One-round finality buys one message delay with a third of the fault tolerance. Whether that is a good deal depends on how real systems fail: by equivocation, which the lower threshold makes cheaper, or by going offline, which the higher threshold makes more disruptive.*

| Gain | Cost |
|---|---|
| One fewer wide-area round (about a third of good-case latency) | Byzantine tolerance drops from under 33% to under 20% (or about 17% in Ethereum's proposed parameters) |
| Stronger finality against a minority: overriding a final block needs more stake (83% vs 67% on Ethereum) | Weaker liveness without a slow path: 20% of stake offline can stall finality in Minimmit |
| Fast view changes (Minimmit) let proposals overlap finality | Erasure-coded dissemination needs at least about 2.5 times the block size |
| Simpler protocol with no lock round | Need $5f + 1$ nodes, or more for hybrid models; larger committees mean more signatures to aggregate |

- **Which threshold matters?** Raising finalization to 80% or more strengthens finality against a colluding minority but lets 20% halt finality; the EF note treats safety during such stalls as open ([EF note](https://notes.ethereum.org/@yannvon/S1wIxIDqbe)). Buterin's argument is that, under attack or client bugs, the network is more likely to see competing chains than wrongly finalized ones, which communities can recover from more easily ([crypto.news](https://crypto.news/ethereum-eyes-faster-tougher-finality-with-minimmit/)).
- **Stake, not nodes.** The theory counts processors; Votor and Ethereum count stake. Mapping $n \ge 5f + 1$ onto weighted votes is the same problem as [[Weighted and Dynamic Quorums]], and Ethereum's validator count makes aggregation, not the protocol, the main bottleneck, more so once BLS is replaced by post-quantum signatures ([[Post-Quantum Signature Aggregation]]).
- **Accountability.** Casper FFG guarantees that at least one third of stake can be identified and slashed after a safety violation ([EF note](https://notes.ethereum.org/@yannvon/S1wIxIDqbe)). How much is provably slashable under one-round rules is part of the open economic-security question; see [[Accountability and BFT Forensics]].
- **Crash versus Byzantine.** Pure counts treat every silent node as malicious. Hybrid models (Orcaella, Hydrangea) recover resilience when crashes dominate, but disagree on how to price alive-but-corrupt replicas ([Orcaella](https://arxiv.org/pdf/2607.04789)).
- **Asynchrony.** Every protocol here is partially synchronous; none keeps one-round finality through asynchronous periods. See [[Asynchronous Consensus]] and the planned [[Asynchronous Fallback Protocols]].
- **Evidence gap.** The Minimmit, Odontoceti and Orcaella numbers are from the authors' own simulators or testbeds, and Minimmit's headline gains changed between arXiv versions as the baseline changed. Solana is the only large deployment, and its post-launch finality has not been published by Anza.

## ***Resources***
---
*Read Xiang's post for the counting argument, the Minimmit paper for the cleanest protocol, SIMD-0326 for the deployed one, and the EF note for why Ethereum wants it.*

- [Minimmit: Fast Finality with Even Faster Blocks](https://arxiv.org/abs/2508.10862v7) (Chou, Lewis-Pye, O'Grady; arXiv v7 Jan 2026; [v6 HTML](https://arxiv.org/html/2508.10862v6); [FC 2026 pre-proceedings](https://fc26.ifca.ai/preproceedings/171.pdf)).
- [Minimmit: simple fast consensus](https://dankradfeist.de/tempo/2025/12/31/minimmit-simple-fast-consensus.html) (Dankrad Feist, Dec 31, 2025): the 80% and 40% intuition.
- [Fast Byzantine Paxos](https://www.cs.utexas.edu/ftp/techreports/tr04-07.pdf) (Martin, Alvisi; UT Austin TR-04-07): the original two-step protocol.
- [Revisiting Optimal Resilience of Fast Byzantine Consensus](https://arxiv.org/abs/2102.12825v3) (Kuznetsov, Tonkikh, Zhang, 2021): the $5f - 1$ bound.
- [2-round BFT SMR with n=4, f=1](https://decentralizedthoughts.github.io/2021-03-03-2-round-bft-smr-with-n-equals-4-f-equals-1) (Zhuolun Xiang, Decentralized Thoughts, 2021).
- [Quintus](https://eprint.iacr.org/2026/1520) (Liu, Malkhi, Nayak, Shrestha; ePrint 2026): information-theoretic two-round BFT at $n = 5f + 1$.
- [Alpenglow announcement](https://anza.xyz/blog/alpenglow-a-new-consensus-for-solana) (Kniep, Sliwinski, Wattenhofer, Anza, May 2025), [SIMD-0326](https://raw.githubusercontent.com/solana-foundation/solana-improvement-documents/main/proposals/0326-alpenglow.md), and [Helius explainer](https://helius.dev/blog/alpenglow) (updated Oct 26, 2026).
- [Kudzu](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2025.42) (Shoup, Sliwinski, Vonlanthen, DISC 2025).
- [Hydrangea](https://www.usenix.org/conference/usenixsecurity26/presentation/shrestha) (Shrestha, Kate, Nayak, USENIX Security 2026).
- [Orcaella](https://arxiv.org/pdf/2607.04789) (Kokoris Kogias, Sonnino, Mysten Labs, 2026).
- [Odontoceti](https://arxiv.org/abs/2510.01216v1) (Vander Vos, 2025).
- [Multimmit](https://www.alphaxiv.org/abs/2607.21021) (Lewis-Pye, O'Grady, Clabby, 2026) and [The Carnot Bound](https://arxiv.org/html/2603.11797v1) (Lewis-Pye, O'Grady, WIP 2026).
- [All You Need to Know About One-Round Finality](https://notes.ethereum.org/@yannvon/S1wIxIDqbe) (Ethereum Foundation consensus research note).
- Ethereum roadmap context: [strawmap coverage](https://crypto.news/vitalik-buterin-breaks-down-ethereum-strawmaps-plan-for-faster-slots-and-finality/), [Buterin on Minimmit vs Casper FFG](https://crypto.news/ethereum-eyes-faster-tougher-finality-with-minimmit/), [ethereum.org issue #19895](https://github.com/ethereum/ethereum-org-website/issues/19895).

## ***Related Notes***
---
*The classic protocols this shortens, the quorum arithmetic it relies on, and the systems that run it.*

- [[Byzantine Fault Tolerance]] — the $3f + 1$ model, PBFT, HotStuff, Mysticeti and the three-round bound.
- [[Simplex Consensus]] — the two-round protocol whose skip certificates and early view changes Votor and Minimmit build on.
- [[Proof-of-Stake Consensus]] — Casper FFG, Gasper, Tendermint and the deployed Votor and Minimmit plans in context.
- [[Reliable Broadcast]] — Bracha's echo and ready rounds; good-case latency of broadcast is where the $5f - 1$ result came from.
- [[Flexible Quorums]] — trading quorum sizes for fewer or faster rounds, in the crash-fault setting.
- [[Paxos]] — Fast Paxos, the crash-fault ancestor of buying a round with a bigger quorum.
- [[Weighted and Dynamic Quorums]] — counting stake instead of nodes.
- [[Wide-Area Consensus]] — why every round across regions is expensive.
- [[Leaderless Consensus]] and [[Asynchronous Consensus]] — DAG protocols such as Mysticeti and Odontoceti.
- [[Erasure Coding]] — the codes behind Rotor, Kudzu and E-Minimmit dissemination.
- [[Erasure-Coded Consensus]] — coded log replication in crash-fault Raft and Paxos, and the Carnot bound in that family.
- [[Failure Models]] — partial synchrony, crash versus Byzantine faults.
- [[Heterogeneous Quorum Systems]] — another way of changing who must agree.
- [[Accountability and BFT Forensics]] — accountable safety, forensic support by protocol, accountable liveness
- [[Post-Quantum Signature Aggregation]] — how votes get counted once BLS is gone: leanXMSS with leanVM proofs, lattice multi-signatures, or fewer voters.
- [[Hybrid Fault Models]] — the $f$ Byzantine plus $c$ crash budgets behind SBFT, Hydrangea and Orcaella.
- [[Fast Confirmation Rules]] — Ethereum's interim answer: a synchronous, unslashable confirmation in about a slot while fast finality is built.
- [[Ebb-and-Flow Protocols and Dynamic Availability]] — the sleepy-model side: Majorum's three-slot finality and the 0.382 and 0.293 latency thresholds.
- [[Rational Fault Tolerance]] — the same $5f+1$ overlap used to rule out forks by rational coalitions (SNARE).
- Planned: [[Asynchronous Fallback Protocols]], [[Erasure-Coded Block Propagation]], [[Threshold Cryptography for Consensus]].
