---
tags:
  - distributed-systems
  - consensus
  - byzantine
  - finality
  - quorums
  - blockchain
status: complete
sources:
  - https://eprint.iacr.org/2023/463.pdf
  - https://iacr.org/submit/files/slides/2023/tcc/tcc2023/120/slides.pdf
  - https://simplex-blog.pages.dev
  - https://simplex-blog.pages.dev/protocol/
  - https://simplex-blog.pages.dev/crashfaults/
  - https://decentralizedthoughts.github.io/2025-06-18-simplex
  - https://decentralizedthoughts.github.io/2025-07-18-two-round-Simplex
  - https://decentralizedthoughts.github.io/2025-09-24-Kuplex
  - https://decentralizedthoughts.github.io/2026-04-26-complex/
  - https://decentralizedthoughts.github.io/2026-05-25-chapter-simplex/
  - https://www.scs.stanford.edu/26wi-cs244c/notes/simplex.txt
  - https://eprint.iacr.org/2023/1916.pdf
  - https://layerzero.network/blog/can-simplex-keep-a-secret
  - https://docs.rs/commonware-consensus/latest/commonware_consensus/simplex/
  - https://189316aa.monorepo-eu0.pages.dev/blogs/threshold-simplex.html
  - https://tempo.com/docs/concepts/blockspace/finality/
  - https://docs.ton.org/foundations/whitepapers/simplex
  - https://app.blockworks.com/report/state-of-the-open-network-q1-2026
  - https://miningpool.co.uk/news/ton-network-activates-sub-second-block-finality-in-three-phase-mainnet-upgrade-on-7-april/
  - https://github.com/ava-labs/Simplex
  - https://github.com/ava-labs/avalanchego/releases
  - https://github.com/ava-labs/avalanchego/pull/5154
  - https://newreleases.io/project/github/ava-labs/avalanchego/release/v1.15.0
  - https://arxiv.org/pdf/2508.10862v7
  - https://arxiv.org/html/2506.09823v1
  - https://arxiv.org/html/2606.14404
  - https://arxiv.org/pdf/2609.32985
  - https://eprint.iacr.org/2026/639
  - https://arxiv.org/abs/2611.01323
  - https://github.com/NethermindEth/goldfish-destabilization
  - https://consensus.ethereum.foundation/themes/fast-finality
  - https://arxiv.org/pdf/2504.12218
created: 2026-12-25
updated: 2026-12-25
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Model and the Two Clocks|The Model and the Two Clocks]]
    - [[#Notarized, Finalized, Dummy|Notarized, Finalized, Dummy]]
    - [[#The Hidden Lock Problem|The Hidden Lock Problem]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#One Iteration, Step by Step|One Iteration, Step by Step]]
    - [[#Why It Is Safe|Why It Is Safe]]
    - [[#Why It Makes Progress|Why It Makes Progress]]
    - [[#Worked Example: Four Nodes, One Crashed Leader|Worked Example: Four Nodes, One Crashed Leader]]
    - [[#When a Block and a Dummy Both Get Notarized|When a Block and a Dummy Both Get Notarized]]
    - [[#The Late-Vote Leak and C-Simplex|The Late-Vote Leak and C-Simplex]]
    - [[#From Paper to Production|From Paper to Production]]
    - [[#The Family Tree|The Family Tree]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Simplex is a leader-based [[Byzantine Fault Tolerance]] protocol from 2023 whose whole trick fits in one sentence: in every round, an honest node votes either "this block is final" or "skip this round", never both. That rule replaces the view-change machinery that makes older protocols hard to prove and hard to code.*

- **What it is.** Benjamin Chan and Rafael Pass's protocol for $n$ nodes with fewer than $n/3$ Byzantine, under partial synchrony ([ePrint 2023/463](https://eprint.iacr.org/2023/463.pdf)). A leader proposes, nodes vote twice, and a block is final three message delays after it was proposed.
- **The trick.** If a round stalls, nodes vote for a *dummy block* at that height. A quorum of dummy votes proves nothing was finalized there, so the next leader can build past it with no locks to check and no extra wait.
- **The numbers.** Proposal to finality in $3\delta$, a new block every $2\delta$, and $3.5\delta + 1.5\Delta$ expected when a third of leaders are bad, where $\delta$ is the real network delay and $\Delta$ the assumed worst case ([paper, Table 1](https://eprint.iacr.org/2023/463.pdf)).
- **The catch in the paper.** As written, a node may still vote for a leader's block *after* timing out. That is safe, but it lets a leader peek at randomness embedded in the votes; LayerZero and Commonware published the leak and the fix in January 2026 ([LayerZero](https://layerzero.network/blog/can-simplex-keep-a-secret)).
- **Where it is now (Dec 2026).** Variants run in production on TON (since April 9, 2026) and on Tempo, and an experimental engine ships in AvalancheGo. Solana's Votor and the one-round protocol Minimmit both borrow its structure (see [[One-Round BFT Finality]]).

## ***The Problem***
---
*Replacing a bad leader is the hard part of BFT consensus. It is where the complexity, the subtle bugs and the worst latency live, and rotating leaders every block, as blockchains want to, turns that rare case into the main path.*

- **The normal case is easy, the handover is not.** Classic protocols such as PBFT keep one leader and run a separate *view change* to replace it. The paper calls that phase "expensive or complex" ([ePrint 2023/463](https://eprint.iacr.org/2023/463.pdf)). The new leader has to work out what the old one might already have finalized, from reports that may be incomplete or false.
- **Rotation makes handover constant.** Public chains want each validator to get a fair turn at proposing, so the leader changes every block. Chan's site points out that PBFT's slightly better latency comes from keeping one leader, which gives up that fairness ([simplex-blog](https://simplex-blog.pages.dev)).
- **Pipelining trades one problem for another.** HotStuff-style chains get a new block every $2\delta$ by overlapping rounds, but they need several honest leaders *in a row* to finalize anything. When a third of leaders are faulty, runs of honest leaders are uncommon, and expected latency climbs ([TCC slides](https://iacr.org/submit/files/slides/2023/tcc/tcc2023/120/slides.pdf)).
- **Goal.** Fast blocks, fast finality, only *one* honest leader needed to make progress, and a proof short enough to teach in a class. The slides state that last goal outright.

## ***Foundations***
---
*Three ideas carry the rest of the note: the difference between the real network delay and the assumed one, the two kinds of quorum certificate, and the "hidden lock" that Simplex was designed to avoid.*

### The Model and the Two Clocks

Simplex assumes *partial synchrony*: the network can misbehave for an unknown time, but after some unknown moment (GST, the global stabilization time) every message arrives in time. See [[Failure Models]].

| Symbol | Meaning | Who knows it |
|---|---|---|
| $\delta$ | How long messages *actually* take after GST | Nobody |
| $\Delta$ | An upper bound the protocol *assumes*, used to set timers | Everyone; it is a config value |
| $n$, $f$ | Number of nodes, number of Byzantine nodes, $f < n/3$ | Everyone |

$\Delta$ has to be generous, so it is often many times $\delta$. A protocol that finishes a good round in multiples of $\delta$, without waiting out any $\Delta$, is called *optimistically responsive*. Simplex's good-case times contain no $\Delta$.

The other assumptions are light: signatures with a public-key directory, a collision-resistant hash, and a shared random function that names the leader of each round ([paper](https://eprint.iacr.org/2023/463.pdf)).

### Notarized, Finalized, Dummy

| Object | Made of | Meaning |
|---|---|---|
| **Notarization** for block $b_h$ | Votes for $b_h$ from at least $2n/3$ nodes | $b_h$ is the only real block that can be notarized at height $h$. Safe to build on, not yet final. |
| **Dummy block** $\bot_h$ | A placeholder with no parent and no transactions | "Nothing agreed at height $h$" |
| **Notarization** for $\bot_h$ | Votes for $\bot_h$ from at least $2n/3$ nodes | Height $h$ was not finalized and never will be on its own. Safe to skip. |
| **Finalization** for height $h$ | `finalize h` messages from at least $2n/3$ nodes | The real block at $h$, and every ancestor, is permanent |

Other write-ups use other words for the same objects: Commonware says *nullify* for a dummy vote, TON and Solana say *skip*, Shoup says *complaint*, and Tendermint-style descriptions say *view-change* or *no-commit certificate*.

### The Hidden Lock Problem

Tendermint and its relatives stop conflicting decisions with **locks**: once a node sees a certificate for a block, it refuses proposals built on anything older. That is safe, but it can block progress:

1. In round 5, one honest node, P4, sees a certificate for block $X$ and locks on it. The message reaches nobody else in time.
2. The round 6 leader has not heard of $X$ and honestly proposes a block on top of an older certificate.
3. P4 refuses to vote. If Byzantine nodes also stay silent, the round fails, though the leader did nothing wrong.

The usual cure is to make each new leader wait $2\Delta$ before proposing, long enough to hear about every lock. The paper calls this the "hidden lock problem" and notes that its own proposer "never needs to wait extra time" ([paper](https://eprint.iacr.org/2023/463.pdf)). HotStuff's cure is an extra voting phase instead, covered in [[Byzantine Fault Tolerance]].

Simplex changes the question a voter asks. Not "is this parent at least as new as my lock?" but "do I have proof that every round between this parent and now was skipped?" ([Decentralized Thoughts](https://decentralizedthoughts.github.io/2025-06-18-simplex)). P4's private knowledge of $X$ no longer matters. The round 6 leader could only leave round 5 by seeing a certificate for it, either for $X$ or for the dummy, and it passes that certificate on. If it was the dummy's, $X$ was not finalized and abandoning it is safe.

## ***How We Got Here***
---
*Simplex did not invent its parts. It took notarize-then-finalize voting from the Internet Computer line and timeouts-as-votes from the chained protocols, and found the combination that needs no other rules.*

```mermaid
timeline
    title Simplex and its relatives
    1999 : PBFT, stable leader and a view change
    2018 : Tendermint and HotStuff, rotating leaders with locks
    2020 : Streamlet, a teaching protocol with simple rules but slow
    2021 : Internet Computer Consensus, notarize and finalize votes
    2023 : Simplex published, spring preprint and TCC paper
         : DispersedSimplex adds erasure coding and stable leaders
    2025 : Commonware's Rust engine embeds threshold signatures
         : Votor and Minimmit build faster paths on the same skeleton
    2026 : Jan, late-vote leak and C-Simplex fix published
         : Apr 9, TON mainnet switches to a Simplex variant
         : Signature-free Simplex variants for a post-quantum world
```

- **Internet Computer Consensus (ICC).** Uses the same notarize and finalize votes. Shoup describes the main difference: when a leader fails, ICC falls over to another party's proposal, where Simplex just times out ([ePrint 2023/1916](https://eprint.iacr.org/2023/1916.pdf)). ICC also relies on threshold signatures, which need a trusted or distributed key setup ([paper](https://eprint.iacr.org/2023/463.pdf)).
- **Streamlet.** Simplex's rival for "easiest to teach", but its latency is counted in $\Delta$, not $\delta$: $6\Delta$ to confirm a proposal ([paper, Table 1](https://eprint.iacr.org/2023/463.pdf)).
- **Simplex (2023).** Chan and Pass, posted in spring 2023 and published at TCC 2023 ([simplex-blog](https://simplex-blog.pages.dev)).
- **DispersedSimplex.** Victor Shoup's follow-up, "Sing a Song of Simplex" (DISC 2024), called the original "a wonderfully simple, efficient, and elegant protocol" and filled in what it left vague, chiefly how proposals and skip certificates travel ([ePrint 2023/1916](https://eprint.iacr.org/2023/1916.pdf)).
- **Adoption.** Commonware's Rust library, then Tempo, TON and Avalanche, turned it into production code; see [[#Where It Is Now|Where It Is Now]].

## ***How It Works***
---
*Each round is propose, vote, finalize, with a timer as the only escape hatch. The proofs are two applications of quorum overlap, so once the voting rule is clear the rest follows.*

### One Iteration, Step by Step

Rounds are called *iterations* and are numbered by block height $h$. On entering iteration $h$, each node does the following ([paper](https://eprint.iacr.org/2023/463.pdf); [protocol page](https://simplex-blog.pages.dev/protocol/)):

1. **Start a timer** of $3\Delta$. If it fires while still in iteration $h$, vote for the dummy block $\bot_h$.
2. **Propose** (leader only). Extend a notarized chain of height $h - 1$ with one new block and send it to everyone.
3. **Vote** for the first valid proposal from the leader, after checking that its parent chain is notarized.
4. **Advance.** On seeing *any* notarized block at height $h$, real or dummy, move to iteration $h + 1$ and forward the notarized chain to everyone. If the timer has not fired, cancel it and send `finalize h`.
5. **Finalize.** On `finalize h` from at least $2n/3$ nodes, output the notarized chain at height $h$.

Step 4 hides the key rule. A node that times out sends a dummy vote; a node that advances in time cancels the timer and sends `finalize`. So **each honest node sends a dummy vote or a finalize message for a height, never both**.

```mermaid
stateDiagram-v2
    [*] --> Entered
    Entered: Entered iteration h, timer 3Δ running
    TimedOut: Sent dummy vote for h
    Finalizing: Sent finalize h
    Next: Iteration h+1
    Entered --> TimedOut: timer fires
    Entered --> Finalizing: any height-h block notarized in time
    TimedOut --> Next: any height-h block notarized
    Finalizing --> Next: at once
    Next --> [*]
```

Finalization is off to the side. Nodes do not wait for it before starting the next iteration, which is why blocks come every $2\delta$ while finality takes $3\delta$.

### Why It Is Safe

Everything rests on the overlap between two quorums of at least $2n/3$ nodes:

$$
|Q_1 \cap Q_2| \;\ge\; \frac{2n}{3} + \frac{2n}{3} - n \;=\; \frac{n}{3} \;>\; f
$$

**In plain English:** any two quorums share at least a third of the nodes, and fewer than a third are Byzantine, so at least one honest node is in both. Whatever an honest node refuses to do twice, two quorums cannot both have done.

Apply it twice ([paper, Lemmas 3.2 and 3.3](https://eprint.iacr.org/2023/463.pdf)):

- **One real block per height.** An honest node votes for at most one leader proposal at height $h$. So two different real blocks cannot both be notarized there.
- **Final means not skippable.** An honest node sends `finalize h` or a dummy vote, never both. So if height $h$ is finalized, $\bot_h$ can never be notarized.

Together: once $h$ is finalized, any chain that reaches past $h$ must contain *some* notarized block at height $h$. It cannot be the dummy, so it is the one real block, and hash links fix all of its ancestors. No timing assumption appears anywhere in the argument, so safety holds even when the network is fully asynchronous.

**Small check with $n = 4$, $f = 1$.** A quorum is 3 of 4. If P1, P2 and P3 sent `finalize 7`, a notarized $\bot_7$ would need 3 dummy votes, so at least 2 of them from P1, P2 and P3. At most one of those is Byzantine, and the other cannot have sent both.

### Why It Makes Progress

After GST, two facts are enough ([paper, Lemmas 3.5 and 3.6](https://eprint.iacr.org/2023/463.pdf)):

- **Honest leader:** the block is finalized within $3\delta$ of the leader entering the iteration: $\delta$ for the proposal, $\delta$ for votes, $\delta$ for finalize messages. The $3\Delta$ timer cannot fire first.
- **Faulty leader:** everyone has moved on within $3\Delta + \delta$: the timer, plus one delay for the dummy votes.

If each leader is independently faulty with probability at most $1/3$, the expected number of bad leaders before a good one is at most $\frac{1}{2/3} - 1 = \frac{1}{2}$. So the expected time is

$$
3\delta + \tfrac{1}{2}\,(3\Delta + \delta) \;=\; 3.5\,\delta + 1.5\,\Delta
$$

**In plain English:** pay for half a bad leader on average, then one good one. Only one honest leader is ever needed, which is where the advantage over pipelined protocols comes from.

| Protocol | Proposal to final | New block every | Expected, a third of leaders faulty | At $\delta = \Delta = 80$ ms |
|---|---|---|---|---|
| **Simplex** | $3\delta$ | $2\delta$ | $3.5\delta + 1.5\Delta$ | 400 ms |
| Algorand Agreement (no sortition) | $3\delta$ | $3\delta$ | $4\delta + 2\Delta$ | 480 ms |
| ICC | $3\delta$ | $2\delta$ | $5.5\delta + 1.5\Delta$ | 560 ms |
| Jolteon / pipelined Fast-HotStuff | $5\delta$ | $2\delta$ | $10.87\delta + 9.5\Delta$ | about 1,600 ms |
| Chained HotStuff | $7\delta$ | $2\delta$ | $19.31\delta + 12.18\Delta$ | about 2,500 ms |
| Streamlet | $6\Delta$ | $2\Delta$ | $35.56\Delta$ | about 2,800 ms |

Formulas are from the paper's Table 1; the last column evaluates them at 80 ms, the scenario on [Chan's site](https://simplex-blog.pages.dev), which lists 400, 480, 560, 1,600, 2,480 and 2,880 ms. These are analytical figures from the protocol's own authors, not measurements.

### Worked Example: Four Nodes, One Crashed Leader

Illustrative numbers: $n = 4$, $f = 1$, quorum 3, every message takes $\delta = 50$ ms, and the timer bound is $\Delta = 200$ ms. P2 is crashed. Leaders are P1, P2, P3 for heights 1, 2, 3.

```mermaid
sequenceDiagram
    participant P1
    participant P2 as P2 (crashed)
    participant P3
    participant P4
    Note over P1,P4: Iteration 1, leader P1
    P1->>P3: propose b1 (0 ms)
    P1->>P4: propose b1
    Note over P1,P4: 50 ms, vote b1 to all
    Note over P1,P4: 100 ms, b1 notarized, send finalize 1, enter iteration 2
    Note over P1,P4: 150 ms, b1 FINAL
    Note over P1,P4: Iteration 2, leader P2 is silent
    Note over P1,P4: 700 ms, 3Δ timer fires, vote dummy 2
    Note over P1,P4: 750 ms, dummy 2 notarized, enter iteration 3
    Note over P1,P4: Iteration 3, leader P3
    P3->>P1: propose b3, parent b1, skipping 2 (750 ms)
    P3->>P4: propose b3
    Note over P1,P4: 850 ms, b3 notarized
    Note over P1,P4: 900 ms, b3 FINAL
```

- The crashed leader cost $3\Delta + \delta = 650$ ms, from 100 ms to 750 ms.
- P3 proposed the instant it entered iteration 3. A Tendermint-style leader would first have waited $2\Delta = 400$ ms.
- P1 and P4 accept $b_3$'s parent at height 1 because they hold 3 dummy votes for height 2.
- Most of the 650 ms is the timer, not the network. That is the reason every production version shortens this path.

### When a Block and a Dummy Both Get Notarized

Nothing stops $b_h$ and $\bot_h$ from *both* being notarized. A node may vote for the block, fail to see a quorum in time, and then vote for the dummy. This surprises people, so here it is with $n = 4$ and a Byzantine leader P2 at height 2:

1. P1, P2 and P3 vote for $b_2$, so $b_2$ is notarized, but only P1 receives all three votes in time. P1 sends `finalize 2` and moves on.
2. P3 and P4 time out and vote for $\bot_2$. P2 joins them, so $\bot_2$ is notarized too.
3. `finalize 2` has P1's message and at most P2's: 2 of the 3 it needs. Height 2 cannot be finalized directly.

Now the next leader may extend either one, and both are safe because neither is final. If it extends $b_2$ and its own block is finalized, $b_2$ becomes final as an ancestor. If it extends the chain through $\bot_2$, then $b_2$ is dropped and its transactions go back in the queue. A Stanford CS244C lecture frames this neatly as two separate questions per slot: is this value safe to build on, and did that answer arrive in time? The second exists so that a round stuck on the first can still end ([CS244C notes](https://www.scs.stanford.edu/26wi-cs244c/notes/simplex.txt)).

### The Late-Vote Leak and C-Simplex

The rule in step 3 has no condition on the timer. A node that has already voted for the dummy may still vote for the leader's block if it turns up late. The safety proof never needed to forbid it. But many chains hide a random value in the certificates: the votes in each round combine into a threshold signature whose hash picks the next leader (see [[Verifiable Delay Functions and Randomness Beacons]]). That opens a hole ([LayerZero and Commonware, Jan 8, 2026](https://layerzero.network/blog/can-simplex-keep-a-secret)):

1. The Byzantine leader withholds its proposal.
2. Everyone times out, and $\bot_h$ is notarized. Its certificate reveals the round's random value.
3. The leader now builds $b_h$ *knowing* that value, and late votes can still notarize it.

Randomness that was supposed to be unpredictable when the block was made is not. Consensus stays safe; anything in the block that depends on the random value does not.

**C-Simplex**, the version in Commonware's library, adds two rules:

| Rule | Effect |
|---|---|
| Do not vote for the leader's block once the timer has fired or a dummy vote has been sent | Closes the leak |
| If no proposal has been voted for within $2\Delta$, vote to skip right away | A silent leader costs $2\Delta + \delta$, not $3\Delta + \delta$ |

In the example above, the skip would come at 550 ms instead of 750 ms. The worst case, a leader that sends conflicting proposals, stays at $3\Delta + \delta$ ([Decentralized Thoughts](https://decentralizedthoughts.github.io/2025-09-24-Kuplex)). A further variant, Kuplex, brings that worst case to $2\Delta + 2\delta$ with a few more message types. The LayerZero and Commonware authors argue that voting less can't break safety, and they had to adjust one step of the liveness proof (Lemma 3.5) to match.

### From Paper to Production

The paper leaves gaps on purpose. Each implementation fills the same ones:

| Gap in the paper | Commonware (Rust) | TON Catchain 2.0 (C++) | Avalanche (Go) |
|---|---|---|---|
| Proposals carry the whole notarized chain | Missing certificates fetched in the background on demand | A resolver asks random peers, retrying from 0.5 s up to a 30 s cap | Lagging nodes copy blocks and certificates from peers |
| Slow recovery from a silent leader | $2\Delta$ leader timer; skip at once if the leader has been inactive lately | Timeout grows exponentially with windows since the last finalization, capped at 100 s | Votes to skip only when the application hints a block is due |
| One leader per block | Optional stable-leader terms | Leader windows of $L$ slots | Rotates every round |
| Lost messages | Periodic rebroadcast of votes and the best certificate | "Standstill" rebroadcast every 10 s | Resend after a configurable wait |
| Crash and restart | Votes synced to a [[Write-Ahead Logging\|write-ahead log]] before sending | Not covered in the whitepaper | Every step in a write-ahead log |
| Node counts | $2f + 1$ of $3f + 1$ participants | Voting weight, quorum $\lfloor 2W/3 \rfloor + 1$ | Epochs; membership changes at a finalized block ([[Reconfiguration]]) |

Sources: [Commonware docs, v2026.11.0](https://docs.rs/commonware-consensus/latest/commonware_consensus/simplex/), [TON whitepaper, Mar 10, 2026](https://docs.ton.org/foundations/whitepapers/simplex), [ava-labs/Simplex README](https://github.com/ava-labs/Simplex).

Two of these deserve a closer look:

- **The write-ahead log is part of the safety argument.** "Never both" must survive a reboot. A node that sends `finalize 9`, crashes, forgets, and then votes dummy for 9 is Byzantine as far as the proof is concerned. Commonware syncs its journal before any vote leaves the machine.
- **Certificates shrink with threshold signatures.** Commonware's threshold version packs a quorum into a certificate of about 240 bytes that anyone can check against one fixed public key, at the price of a distributed key generation and a resharing step whenever validators change ([Commonware, Jan 2025](https://189316aa.monorepo-eu0.pages.dev/blogs/threshold-simplex.html)). Threshold certificates also hide *who* signed, which matters for accountability below. See the planned [[Threshold Cryptography for Consensus]].

### The Family Tree

```mermaid
flowchart TD
    S["Simplex 2023<br/>n over 3 faults, 2 voting rounds"]
    S --> D["DispersedSimplex<br/>erasure-coded blocks, stable leaders"]
    S --> C["C-Simplex, Kuplex<br/>faster skips"]
    S --> X["Complex<br/>constant number of certificates"]
    S --> F["Votor, Minimmit, two-round Simplex<br/>finality in 1 voting round, fewer faults"]
    S --> G["Generic Simplex, Simple-IT<br/>no signatures"]
    S --> Y["Delta-Sync Simplex<br/>synchronous networks"]
    S --> K["Crash-fault Simplex<br/>a cousin of Paxos and Raft"]
```

- **DispersedSimplex** splits each block into erasure-coded fragments so the leader's uplink stops being the bottleneck, keeping $3\delta$ and $2\delta$. Shoup estimates about 18 MB/s for roughly 100 nodes on 1 Gb/s links, and about 40 MB/s with stable leaders; both are back-of-envelope figures, not tests ([ePrint 2023/1916](https://eprint.iacr.org/2023/1916.pdf)). See [[Erasure Coding]] and [[Erasure-Coded Consensus]].
- **Complex** (Ittai Abraham, April 2026) attacks the one thing that grows without limit in Simplex: a node must keep a skip certificate for every skipped view. Complex mixes Tendermint-style locks with a skip certificate for only the previous view, so storage stays constant while the bad-case view time stays at $3\Delta + \delta$ ([Decentralized Thoughts](https://decentralizedthoughts.github.io/2026-04-26-complex/)).
- **Minimmit** keeps the "leave the round on a small certificate" idea and raises the node count to $5f + 1$, so one voting round finalizes. Its authors say Simplex's separation of moving on from finalizing inspired the design ([Minimmit v7](https://arxiv.org/pdf/2508.10862v7)). In their simulator (50 nodes, ten regions, 32 KB blocks) Simplex took 194.6 ms per view and 494 ms per transaction, and Minimmit cut the latter by 25.8%. [[One-Round BFT Finality]] has the full comparison and the independent [two-round Simplex](https://decentralizedthoughts.github.io/2025-07-18-two-round-Simplex) version.
- **Votor**, the voting half of Solana's Alpenglow, is listed on Chan's site as "based on Simplex with large modifications" for its fast path ([simplex-blog](https://simplex-blog.pages.dev)).
- **Signature-free.** Simplex forwards certificates, which needs signatures that others can check, and those are what a quantum computer breaks. Shoup's early signature-free version doubled latency to $6\delta$. **Simple-IT** (v2, October 2026) gets $4\delta$, or $3\delta$ on an optimistic path ([arXiv 2606.14404](https://arxiv.org/html/2606.14404)). **Generic Simplex** (September 2026) reaches the optimal $3\delta$ at $f < n/3$ and $2\delta$ at $f < n/5$, with longer timeouts ([arXiv 2609.32985](https://arxiv.org/pdf/2609.32985)). The other route is new signatures; see [[Post-Quantum Signature Aggregation]].
- **Synchronous.** Abraham, Nayak, Ren and Tas give "$\Delta$-Sync" and "$2\Delta$-Sync" Simplex protocols for networks with a known delay bound ([ePrint 2026/639](https://eprint.iacr.org/2026/639)).
- **Crash faults.** If nodes only crash, a leader can't send two different proposals, so the proposal itself counts as a notarization and one round disappears. Quorums drop to a majority. The result "looks a lot like Log Paxos" with rotating leaders ([crash-fault page](https://simplex-blog.pages.dev/crashfaults/)). Compare [[Paxos]] and [[Raft]].

## ***Where It Is Now***
---
*As of late December 2026, Simplex is no longer a teaching protocol. Two public networks finalize with a variant of it, and the research has moved from "is it simple?" to "what breaks when it meets randomness, accountability and dynamic validator sets?"*

| Network | Status | Reported performance |
|---|---|---|
| **TON** (Catchain 2.0) | Mainnet since April 9, 2026, after votes on April 2 and 7 | Blocks every ~400 ms (from ~2.5 s); finality under 1 s (from ~10 s), with 380 validators at the end of Q1 ([Blockworks](https://app.blockworks.com/report/state-of-the-open-network-q1-2026)) |
| **Tempo** (Commonware engine) | Mainnet, permissioned validators | 550 ms block target, 537 ms average over 10,000 blocks in November 2026, finality under 1 s ([Tempo docs](https://tempo.com/docs/concepts/blockspace/finality/)) |
| **Avalanche L1s** | Experimental engine and settings since AvalancheGo v1.14.2 (March 30, 2026) | None published ([releases](https://github.com/ava-labs/avalanchego/releases)) |
| **Solana** (Votor) | Mainnet since October 21, 2026; a heavily modified relative | See [[One-Round BFT Finality]] |

- **TON** is the largest public validator set we found on a close Simplex variant. Its whitepaper proves safety and probability-1 liveness even if some messages are lost *after* GST, and it is candid that the code differs from the text in places, including a timeout-reset bug its authors plan to fix ([TON whitepaper](https://docs.ton.org/foundations/whitepapers/simplex)). The before-and-after figures come from Blockworks; [another report](https://miningpool.co.uk/news/ton-network-activates-sub-second-block-finality-in-three-phase-mainnet-upgrade-on-7-april/) puts the old finality at 2 to 4 seconds.
- **Avalanche.** The standalone Go repository is deprecated because the code moved into AvalancheGo ([README](https://github.com/ava-labs/Simplex)). Work continued in v1.15.0, the Helicon release of September 2026 ([release notes](https://newreleases.io/project/github/ava-labs/avalanchego/release/v1.15.0)). The pull request that lets a chain be *created* with Simplex was still open in the copy we read, from late September ([#5154](https://github.com/ava-labs/avalanchego/pull/5154)). Separately, the Frosty paper uses Simplex as the fallback when Avalanche's sampling-based protocol stalls ([arXiv 2506.09823](https://arxiv.org/html/2506.09823v1)).
- **Ethereum** has tried it on paper. The first decoupled-consensus design that Nethermind tested paired the Goldfish fork choice and a stabilization gadget with Simplex finality. They report that its *confirmations* could be broken under synchrony by one malicious proposer ([goldfish-destabilization](https://github.com/NethermindEth/goldfish-destabilization)). Confirmations are the fast, pre-finality signal, so we read this as a result about the combination, not a break of Simplex's own safety; we saw only the repository's summary, not the full report. The later Goldilocks design is in [[Decoupled Consensus and Heartbeat Committees]].
- **Moving-target attackers.** A November 2026 paper studies an adversary that keeps crashing whoever is about to lead. Its ML-FVS protocol extends a fixed-view Simplex with several leaders per view ([arXiv 2611.01323](https://arxiv.org/abs/2611.01323); see [[Asynchronous Consensus]]).

## ***Trade-offs & Open Problems***
---
*Simplex buys simplicity and a good bad-case with quadratic messaging and a hard dependence on well-chosen timers. The open questions are mostly about what happens when more than a third of the nodes go missing.*

| Gain | Cost |
|---|---|
| No view-change protocol, no locks, no leader wait | To vote, a node needs a skip certificate for every height between the parent and now, so storage grows with skipped rounds and catching up needs a fetch protocol |
| One honest leader is enough to finalize | A new leader each block means no steady pipelining; stable leaders fix that and give up some fairness |
| Good case runs at network speed | A crashed leader still costs $2\Delta$ to $3\Delta$, usually far more than the good case |
| $3\delta$ finality at one-third faults | $2\delta$ is possible only by tolerating about a fifth ([[One-Round BFT Finality]]) |
| All-to-all votes, no leader bottleneck for votes | $O(n^2)$ messages per round; HotStuff sends $O(n)$ through the leader, with more delays ([[Byzantine Fault Tolerance]]) |

- **Who do you blame when it stops?** If a third of nodes go offline, finality halts, by design. Ethereum also wants to know *who* was at fault, so it can drain their stake and resume. The Ethereum Foundation's consensus team lists as an open problem: "How can Simplex-style protocols attribute liveness failures and resume finalizing?" ([EF fast finality page](https://consensus.ethereum.foundation/themes/fast-finality)). The general theory says such blame is possible only if the network is asynchronous less than half the time and fewer than half the nodes are adversarial, and it is worked out for Tendermint-style protocols ([Accountable Liveness](https://arxiv.org/pdf/2504.12218)). See [[Accountability and BFT Forensics]] and [[Inactivity Leak Attacks and Partition Safety]].
- **Small certificates versus evidence.** Commonware's docs describe their threshold certificates as non-attributable: they prove a quorum signed, not which nodes. Chains that slash need the larger, per-signer kind ([Commonware docs](https://docs.rs/commonware-consensus/latest/commonware_consensus/simplex/)).
- **Setting $\Delta$.** Too low and honest leaders get skipped; too high and each crash hurts. TON's growing timeouts and Commonware's inactive-leader shortcut are two answers, and neither is in the original proofs.
- **Simple on paper is not simple in code.** Fetching, rebroadcast, restarts and epochs outweigh the protocol itself in every codebase above, and the late-vote leak was written up almost three years after the protocol. We found no published machine-checked proof of Simplex or of a production variant. See [[Formal Methods in Practice]] and [[Deterministic Simulation Testing]].
- **Evidence gap.** The comparisons are analytical or come from simulators built by a protocol's own authors. We found no independent head-to-head measurement of a deployed Simplex against a deployed Tendermint or HotStuff chain.

## ***Resources***
---
*Start with the protocol page, which fits on one screen, then the Decentralized Thoughts post for what changed relative to Tendermint. The LayerZero post is the best lesson in how a safe protocol can still leak.*

- [Simplex Consensus: A Simple and Fast Consensus Protocol](https://eprint.iacr.org/2023/463.pdf) (Chan, Pass, TCC 2023), with [slides](https://iacr.org/submit/files/slides/2023/tcc/tcc2023/120/slides.pdf).
- [simplex-blog](https://simplex-blog.pages.dev) (Chan): [protocol in a nutshell](https://simplex-blog.pages.dev/protocol/), [crash-fault version](https://simplex-blog.pages.dev/crashfaults/), adopters.
- [From Tendermint to Simplex](https://decentralizedthoughts.github.io/2025-06-18-simplex) (Ling Ren, June 2025): four changes turn one into the other. The same blog's [Simplex chapter](https://decentralizedthoughts.github.io/2026-05-25-chapter-simplex/) (May 2026) maps the whole series, including [two-round Simplex](https://decentralizedthoughts.github.io/2025-07-18-two-round-Simplex), [C-Simplex and Kuplex](https://decentralizedthoughts.github.io/2025-09-24-Kuplex) and [Complex](https://decentralizedthoughts.github.io/2026-04-26-complex/).
- [Stanford CS244C lecture notes](https://www.scs.stanford.edu/26wi-cs244c/notes/simplex.txt) (Winter 2026): Simplex as two questions per slot, with erasure coding and stable leaders.
- [Sing a Song of Simplex](https://eprint.iacr.org/2023/1916.pdf) (Shoup, DISC 2024): DispersedSimplex.
- [Can Simplex Keep a Secret?](https://layerzero.network/blog/can-simplex-keep-a-secret) (LayerZero and Commonware, Jan 2026).
- Implementations: [Commonware module docs](https://docs.rs/commonware-consensus/latest/commonware_consensus/simplex/), [threshold-simplex post](https://189316aa.monorepo-eu0.pages.dev/blogs/threshold-simplex.html), [TON Catchain 2.0 whitepaper](https://docs.ton.org/foundations/whitepapers/simplex), [ava-labs/Simplex](https://github.com/ava-labs/Simplex), [Tempo finality docs](https://tempo.com/docs/concepts/blockspace/finality/).
- Descendants: [Minimmit](https://arxiv.org/pdf/2508.10862v7), [Simple-IT](https://arxiv.org/html/2606.14404), [Generic Simplex](https://arxiv.org/pdf/2609.32985), [synchronous Simplex](https://eprint.iacr.org/2026/639), [Frosty](https://arxiv.org/html/2506.09823v1).
- Status: [Blockworks on TON, Q1 2026](https://app.blockworks.com/report/state-of-the-open-network-q1-2026), [AvalancheGo releases](https://github.com/ava-labs/avalanchego/releases), [EF fast finality](https://consensus.ethereum.foundation/themes/fast-finality).

## ***Related Notes***
---
*The protocols Simplex simplifies, the ones that build on it, and the systems problems it leaves to the implementer.*

- [[Byzantine Fault Tolerance]] — PBFT, HotStuff and the $3f + 1$ quorum argument Simplex reuses.
- [[One-Round BFT Finality]] — Votor and Minimmit: the same skeleton with one voting round and fewer tolerated faults.
- [[Proof-of-Stake Consensus]] — Tendermint's locks and termination rule, and how votes become stake.
- [[Decoupled Consensus and Heartbeat Committees]] — the Ethereum design whose first variant used Simplex for finality.
- [[Accountability and BFT Forensics]] — what can be proven about who broke or stalled a protocol.
- [[Asynchronous Consensus]] — what to do when no timer value is right; ML-FVS.
- [[Reliable Broadcast]] — the echo and ready votes that replace certificates in signature-free versions.
- [[Erasure-Coded Consensus]] and [[Erasure Coding]] — the dispersal step in DispersedSimplex and TON.
- [[Verifiable Delay Functions and Randomness Beacons]] — the threshold beacon that the late-vote leak exposed.
- [[Paxos]] and [[Raft]] — the crash-fault protocols that crash-fault Simplex resembles.
- [[Write-Ahead Logging]] — why a vote must hit disk before the network.
- [[Reconfiguration]] — changing the validator set between epochs.
- [[Weighted and Dynamic Quorums]] — counting stake or weight instead of nodes, as TON does.
- [[Failure Models]] — partial synchrony and Byzantine faults defined.
- Planned: [[Threshold Cryptography for Consensus]], [[Asynchronous Fallback Protocols]].
