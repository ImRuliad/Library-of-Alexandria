---
aliases:
  - Proposer Boost
  - Proposer Score Boost
  - Reorg Attacks
  - Ex-Ante Reorg
  - Ex-Post Reorg
  - Honest Reorgs
  - Late Block Reorgs
  - Timing Games
tags:
  - distributed-systems
  - frontier
  - consensus
  - blockchain
  - ethereum
  - proof-of-stake
  - fork-choice
  - mev
  - synchrony
status: complete
sources:
  - https://eth2book.info/latest/part3/forkchoice/phase0/
  - https://github.com/ethereum/consensus-specs/blob/dev/specs/phase0/fork-choice.md
  - https://ethereum.github.io/consensus-specs/specs/gloas/fork-choice
  - https://github.com/ethereum/consensus-specs/blob/master/configs/mainnet.yaml
  - https://arxiv.org/abs/2102.02247
  - https://arxiv.org/abs/2110.10086
  - https://arxiv.org/pdf/2203.01315
  - https://ethereum.org/developers/docs/consensus-mechanisms/pos/attack-and-defense/
  - https://blog.ethereum.org/2021/11/02/finalized-no-31/
  - https://lighthouse-book.sigmaprime.io/advanced_re-orgs.html
  - https://www.paradigm.xyz/2023/04/mev-boost-ethereum-consensus
  - https://arxiv.org/pdf/2305.09032
  - https://ethresear.ch/t/timing-games-implications-and-possible-mitigations/17612
  - https://hackmd.io/@dataalways/latency-is-money
  - https://collective.flashbots.net/t/the-role-of-relays-in-reorgs/4247
  - https://ethresear.ch/t/the-second-slot-itch-statistical-analysis-of-reorgs/16333
  - https://ethresear.ch/t/post-pectra-effects-on-ethereum-reorg-rate-propagation-and-block-size/23018
  - https://ethresear.ch/t/is-the-slot-0-reorg-cost-fixable-epbs-attestation-deadline-study/25338
  - https://ethresear.ch/t/timing-the-head-in-ethereum-pos/25766
  - https://ethresear.ch/t/view-merge-as-a-replacement-for-proposer-boost/13739
  - https://eprint.iacr.org/2025/097.pdf
  - https://arxiv.org/html/2602.11147
  - https://eips.ethereum.org/EIPS/eip-8198
  - https://investigations.ethpandaops.io/2026-01/slot-13505944-reorged
  - http://observatory.ethp2p.dev/2026/04/18/missed-slots
  - https://www.github.com/ChainSafe/lodestar/pull/6298
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Weight, Latest Messages and the 4-Second Deadline|Weight, Latest Messages and the 4-Second Deadline]]
    - [[#Ex-Ante and Ex-Post Reorgs|Ex-Ante and Ex-Post Reorgs]]
    - [[#Balancing Attacks|Balancing Attacks]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Proposer Boost in the Spec|Proposer Boost in the Spec]]
    - [[#Worked Example: An Ex-Ante Reorg With and Without Boost|Worked Example: An Ex-Ante Reorg With and Without Boost]]
    - [[#Why 40 Percent: The Two-Sided Trade-off|Why 40 Percent: The Two-Sided Trade-off]]
    - [[#Honest Reorgs of Late Blocks|Honest Reorgs of Late Blocks]]
    - [[#Worked Example: Reorging a Late Block|Worked Example: Reorging a Late Block]]
    - [[#Timing Games|Timing Games]]
    - [[#What Gloas Changes|What Gloas Changes]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Ethereum's fork choice gives a timely block a temporary bonus worth 40% of one slot's votes. That bonus stops cheap attacks where a small staker withholds a block and releases it to knock out an honest one, but it also hands every proposer a weapon: the power to orphan a block that collected too few votes. Ethereum now uses that weapon on purpose against late blocks, which in turn shapes how late proposers dare to publish.*

- **The attack it fixes.** In LMD-GHOST, a block's survival depends on how many validators' latest votes sit under it. An attacker who withholds a block plus its own votes, then releases them just as the next honest block appears, can tip the honest committee onto the attacker's branch. This *ex-ante reorg* was shown for a 30% staker in 2021 ([Neuder et al., arXiv 2102.02247](https://arxiv.org/abs/2102.02247)), and later refined to need far less stake ([Schwarz-Schilling et al., arXiv 2110.10086](https://arxiv.org/abs/2110.10086)).
- **The fix.** *Proposer boost*: a block that arrives before the attestation deadline gets extra fork-choice weight equal to `PROPOSER_SCORE_BOOST` = 40% of one slot's committee, for that slot only ([consensus-specs](https://github.com/ethereum/consensus-specs/blob/dev/specs/phase0/fork-choice.md)). It shipped at 70% in Nov 2021, dropped to 33% on May 9, 2022 and settled at 40% on May 20, 2022 after an off-by-one in the analysis ([eth2book](https://eth2book.info/latest/part3/forkchoice/phase0/)).
- **The catch.** Too large, and a malicious proposer can use its own boost to orphan the previous honest block (an *ex-post reorg*). Too small, and ex-ante reorgs and balancing attacks come back. 40% is a compromise, and it "does not scale with participation" ([eth2book](https://eth2book.info/latest/part3/forkchoice/phase0/)).
- **Honest reorgs.** Since Lighthouse v3.4.0 and Prysm v4.0 (2023), a proposer may build on the *parent* of a late, weak head (under 20% of a committee's votes) and let its boost orphan it, under eight safety checks in `get_proposer_head` ([Lighthouse book](https://lighthouse-book.sigmaprime.io/advanced_re-orgs.html); [Paradigm](https://www.paradigm.xyz/2023/04/mev-boost-ethereum-consensus)). That caps how far *timing games*, deliberately late proposals to collect more MEV, can go.
- **Where it is now (Dec 19, 2026).** Mainnet reorg rate about 0.11% to 0.12% of slots in 2025 ([wanify](https://ethresear.ch/t/post-pectra-effects-on-ethereum-reorg-rate-propagation-and-block-size/23018)), with the first slot of each epoch orphaned about 7x as often as others ([CPerezz, Jul 2026](https://ethresear.ch/t/is-the-slot-0-reorg-cost-fixable-epbs-attestation-deadline-study/25338)). Glamsterdam (Gloas, ePBS), on Hoodi since Dec 15 and targeted for mainnet Jan 26, 2027, moves the attestation deadline to 3 s and withholds boost from a block whose weak parent's proposer equivocated ([Gloas fork choice](https://ethereum.github.io/consensus-specs/specs/gloas/fork-choice)). View-merge, the proposed replacement for proposer boost, is still not scheduled.

## ***The Problem***

---

*Ethereum picks its head block by counting votes, and votes arrive over a network with delay. Anyone who controls when their own block and votes appear can split honest validators' views, and nothing they do is slashable.*

- **Releases are free to time.** A proposer chooses when to publish; an attester chooses when to send. Withholding and then releasing is not a protocol violation: "none of the adversarial actions are slashable protocol violations" ([Schwarz-Schilling et al.](https://www.arxiv.org/pdf/2110.10086)). So [[Accountability and BFT Forensics|accountable safety]] protects *finalized* blocks but says nothing about the head.
- **The head is what most users act on.** Wallets, exchanges, [[Intent-Based Interop and Solvers|solvers]] and [[Based Preconfirmations and Proposer Lookahead|preconfirmations]] work at the head or a slot or two behind it, long before [[Proof-of-Stake Consensus|Casper FFG]] finality 13 to 19 minutes later. A reorg there undoes transactions people already acted on.
- **Reorgs pay.** An attacker that orphans the block before its own can re-include that block's transactions and MEV in its own block, or front-run them ([Neuder et al.](https://arxiv.org/abs/2102.02247)). An honest-but-rational staker has a reason to try.
- **Lateness pays too.** Block value grows during the slot, by about 0.0065 ETH per second in 2023 data ([Schwarz-Schilling et al., arXiv 2305.09032](https://arxiv.org/pdf/2305.09032)). Every proposer is tempted to publish later, which pushes blocks toward the deadline where honest attesters miss them.

So the fork choice has to do two contradictory things: protect a block that was on time from being knocked out after the fact, and still let the chain drop a block that showed up too late to be seen.

## ***Foundations***

---

*Three ideas carry the rest: how LMD-GHOST weighs blocks and why timing is everything, the two directions a reorg can come from, and the balancing attack that motivated proposer boost in the first place.*

### Weight, Latest Messages and the 4-Second Deadline

- **LMD-GHOST.** From the justified checkpoint, walk down the block tree, and at each fork take the child whose subtree holds the most stake, counting only each validator's latest head vote ([[Proof-of-Stake Consensus|Proof-of-Stake Consensus]]; [eth2book](https://eth2book.info/latest/part3/forkchoice/phase0/)).
- **Committees.** Each epoch, every validator attests once; the 32 slots each get about 1/32 of the stake as their committee. "Committee weight" $W$ below means one slot's share of the total.
- **The deadline.** A 12-second slot has the proposal at $t = 0$ and attestations at $t = 4$ s (`ATTESTATION_DUE_BPS` = 3333, a third of the slot) ([mainnet config](https://github.com/ethereum/consensus-specs/blob/master/configs/mainnet.yaml)). An attester votes for whatever its fork choice says at that moment. A block seen at 4.1 s gets no votes from that node.
- **Synchrony is the whole game.** If every message arrived instantly there would be nothing to exploit. Attacks live in the gap between when a message is sent and when each honest node sees it (see [[Failure Models]] and [[Clock Synchronization]]); nodes whose clocks drift more than 4 s "can be considered Byzantine (faulty)" for LMD-GHOST ([eth2book](https://eth2book.info/latest/part3/forkchoice/phase0/)).

### Ex-Ante and Ex-Post Reorgs

| | Ex-ante reorg | Ex-post reorg |
|---|---|---|
| When the attacker acts | Before the victim block exists: it prepares a hidden block and votes | After the victim block is public |
| What it uses | Withheld block plus withheld attestations, released at the right moment | Its own proposal (and boost) in the next slot, plus votes it held back from the victim |
| Victim | The *next* honest block, which loses to the released branch | The *previous* honest block, which the attacker builds around |
| What proposer boost does | Defends: the honest block's boost outweighs the hidden votes | Enables: the attacker's boost outweighs the victim's votes |

Sources: [ethereum.org, attack and defense](https://ethereum.org/developers/docs/consensus-mechanisms/pos/attack-and-defense/); [eth2book](https://eth2book.info/latest/part3/forkchoice/phase0/). The *sandwich reorg* is a variant that combines both directions around one honest block; a 2025 paper attributes it to the original 70% boost ([Zhang et al., ePrint 2025/097](https://eprint.iacr.org/2025/097.pdf)).

### Balancing Attacks

Neu, Tas and Tse showed in 2020 that a few adversarial validators can keep honest validators split between two forks by releasing votes so that about half see one side first, stalling finality ([[Proof-of-Stake Consensus|Proof-of-Stake Consensus]]; [eth2book](https://eth2book.info/latest/part3/forkchoice/phase0/)). The refined 2021 version needs only $O(1/\sqrt{W_\text{honest}})$ of a committee per slot, using a "sway" vote released at a tuned moment; in their simulation on a 750-node replica of the gossip network, a release time within about 10 ms of optimal stalled liveness for dozens of slots ([Schwarz-Schilling et al.](https://www.arxiv.org/pdf/2110.10086)). Proposer boost was introduced to break this: one timely proposer can tip the balance decisively. A 2022 follow-up showed an LMD-specific balancing attack using equivocations that boost can stop only if the boost outweighs the adversary's equivocating votes by more than a constant factor ([Neu, Tas, Tse, arXiv 2203.01315](https://arxiv.org/pdf/2203.01315)). The spec answered by ignoring the votes of validators caught equivocating (`equivocating_indices`) ([eth2book](https://eth2book.info/latest/part3/forkchoice/phase0/)).

## ***How We Got Here***

---

*Attack papers in 2020 and 2021 drove a patch in late 2021; tuning in 2022 set the number; 2023 turned the patch into a tool against late blocks; 2024 to 2026 measured the side effects and rewrote the slot for ePBS.*

```mermaid
timeline
    title Proposer boost and reorgs on Ethereum
    2020 : Sep, balancing attack (Neu, Tas, Tse)
    2021 : Feb, ex-ante reorg by a 30% staker (Neuder et al.)
         : Oct, refined attacks need far less stake
         : Nov 23, proposer boost merged at 70%
    2022 : Mar, avalanche and LMD balancing attacks
         : May 9, boost cut to 33%; May 20, set to 40%
         : May 25, seven-block reorg on mainnet
         : Sep, view-merge proposed as a replacement
    2023 : Lighthouse v3.4.0 and Prysm v4.0 reorg late blocks
         : May, timing games paper (0.0065 ETH per second)
         : Dec, timing games mitigations post
    2024 : Relay and builder reorg study (Flashbots)
    2025 : Post-Pectra reorg rate about 0.11%
    2026 : Jul, slot-0 orphan study for ePBS deadlines
         : Dec 15, Glamsterdam on Hoodi with 3 s attestation deadline
```

- **Feb 2021.** Neuder, Moroz, Rao and Parkes show a staker with under a third of stake (30% in their analysis) can withhold blocks and attestations and release them "at an opportune time" to reorg and then double-spend or front-run ([arXiv 2102.02247](https://arxiv.org/abs/2102.02247)).
- **Oct 2021.** Schwarz-Schilling, Neu, Monnot, Asgaonkar, Tas and Tse refine both the reorg and the balancing attack. Their 1-reorg example needs 200 validators, about 0.09% of stake, with over 99.6% chance of success on a given day; combining the two gives long-range reorgs for "vanishingly small" stake ([arXiv 2110.10086](https://www.arxiv.org/pdf/2110.10086)).
- **Nov 2021.** The EF had called "proposer boosting" one of "two simple fixes to the forkchoice", "formally analyzed by Stanford researchers" and in draft spec since April ([Finalized no. 31, Nov 2, 2021](https://blog.ethereum.org/2021/11/02/finalized-no-31/)). It merged into the consensus specs on Nov 23 at 70%, with no recorded rationale (PR 2730); Vitalik's original mitigation had discussed 25% ([eth2book](https://eth2book.info/latest/part3/forkchoice/phase0/)).
- **May 2022.** After more detailed analysis, 33% (PR 2888, May 9), then 40% (PR 2895, May 20) because of an off-by-one in that analysis. It was not a hard fork, so nodes ran mixed values, which contributed to a seven-block reorg on May 25, 2022 ([eth2book](https://eth2book.info/latest/part3/forkchoice/phase0/)).
- **Sep 2022.** Francesco D'Amato proposes **view-merge**: attesters freeze their view before the slot and the proposer ships the votes it used, so attesters vote on the merged view. It "does not lend itself to be weaponized" and works in low participation, unlike boost ([ethresear.ch](https://ethresear.ch/t/view-merge-as-a-replacement-for-proposer-boost/13739)).
- **2023.** Honest reorgs ship: Lighthouse from v3.4.0 (on by default in its current docs), Prysm "as of v4.0 – the Capella release". Worst observed hour: 13 blocks (4.3%) reorged, about 5x normal, as relay latency pushed blocks past the deadline ([Paradigm](https://www.paradigm.xyz/2023/04/mev-boost-ethereum-consensus); [Lighthouse book](https://lighthouse-book.sigmaprime.io/advanced_re-orgs.html)).
- **2023 to 2024.** Timing games are named and measured ([Schwarz-Schilling et al.](https://arxiv.org/pdf/2305.09032); [Caspar and Mike, Dec 2023](https://ethresear.ch/t/timing-games-implications-and-possible-mitigations/17612); [Data Always, Feb 2024](https://hackmd.io/@dataalways/latency-is-money)).

## ***How It Works***

---

*Boost is a few lines in the fork choice; honest reorgs are an optional function with eight conditions; timing games are what proposers do in the space between them. Gloas keeps all three and adjusts each for ePBS.*

### Proposer Boost in the Spec

From the phase0 fork choice ([consensus-specs](https://github.com/ethereum/consensus-specs/blob/dev/specs/phase0/fork-choice.md)):

1. **Timeliness.** On receiving a block, `record_block_timeliness` marks it timely if it is for the current slot and arrived before the attestation deadline (4 s).
2. **Who gets it.** `update_proposer_boost_root` sets the boost on the *first* timely block of the slot, and only if its shuffling dependent root matches the current head's (so a block from a competing view of committee assignments is not boosted).
3. **How much.** In `get_weight`, the boosted block and all its ancestors gain `calculate_committee_fraction(state, 40)`: 40% of total active balance divided by 32.
4. **How long.** `on_tick` resets `proposer_boost_root` at the start of each slot.

$$
\text{weight}(B) \;=\; \sum_{v:\ \text{latest vote of } v \text{ is in } B\text{'s subtree}} \text{stake}(v) \;+\; \begin{cases} 0.4\,W & \text{if } B \text{ is or precedes the boosted block} \\ 0 & \text{otherwise} \end{cases}
$$

**In plain English:** a block's weight is the stake of everyone whose latest vote is for it or a descendant, plus, for the current slot only, a bonus worth 40% of a committee if it is on the path to the slot's first on-time block.

### Worked Example: An Ex-Ante Reorg With and Without Boost

This follows ethereum.org's illustration with $W = 100$ votes per committee and an attacker holding 30 votes in every committee ([ethereum.org](https://ethereum.org/developers/docs/consensus-mechanisms/pos/attack-and-defense/)).

```mermaid
sequenceDiagram
    participant Att as Attacker (30 of 100 per slot)
    participant H as Honest validators (70 of 100)
    Note over Att,H: Slot n+1, attacker proposes
    Att->>Att: Build B on A, sign 30 votes for B, keep all private
    H->>H: See nothing new, 70 vote for A
    Note over Att,H: Slot n+2, honest proposer
    H->>H: Propose C on A at t=0
    Att->>H: Release B and its 30 votes just before C spreads
    Note over H: Compare B (30) with C (0 votes yet, or 40 with boost)
```

| Slot $n+2$, at $t \approx 4$ s | B (attacker) | C (honest) | Head |
|---|---|---|---|
| No boost | 30 | 0 | B, so the 70 honest votes go to B and C is orphaned |
| Boost 40% | 30 | 0 + 40 | C, and the 70 honest votes cement it |

The table counts only the votes under each sibling; both share A's earlier weight. The attack fails with boost because the boost (40) beats the hidden votes (30). In this simple count the attacker needs more than 40 hidden votes; ethereum.org puts the bar at "more than a third of each committee", which suggests it counts the attacker's votes from more than one slot.

### Why 40 Percent: The Two-Sided Trade-off

The tuning history says "too high makes ex-post reorgs easy, too low makes ex-ante reorgs easy" ([eth2book](https://eth2book.info/latest/part3/forkchoice/phase0/)). A simplified model shows why there is a crossover. Let $\beta$ be the attacker's share of each committee and $b$ the boost as a fraction of $W$:

$$
\text{ex-ante succeeds if } \beta > b, \qquad \text{ex-post succeeds if } b + \beta > 1 - \beta \;\Longleftrightarrow\; \beta > \frac{1 - b}{2}
$$

**In plain English:** ex-ante needs hidden votes larger than the honest block's boost; ex-post needs the attacker's boost plus its own withheld votes to beat all honest votes for the victim. Setting the two equal gives $b = (1-b)/2$, so $b = 1/3$, the 33% chosen in May 2022.

| Boost $b$ | Ex-ante needs $\beta >$ | Ex-post needs $\beta >$ | Weaker side |
|---|---|---|---|
| 70% (2021) | 70% | 15% | Ex-post |
| 33% (May 9, 2022) | 33% | 33.5% | Balanced |
| 40% (since May 20, 2022) | 40% | 30% | Ex-post |

This model is mine, not the spec authors'; it ignores network delay, ties and multi-slot strategies, and it does not reproduce the off-by-one correction that moved the value to 40% ([eth2book](https://eth2book.info/latest/part3/forkchoice/phase0/)), so treat the table as the shape of the trade-off rather than exact security levels. It also shows the participation problem: $W$ counts *assigned* stake, so if only 40% of validators are online, $b = 0.4W$ matches every honest vote and "proposers can reorg at will" ([eth2book](https://eth2book.info/latest/part3/forkchoice/phase0/)).

### Honest Reorgs of Late Blocks

Boost lets any proposer overturn a head whose weight is below $0.4W$. Since a late block that missed the deadline has few votes, honest proposers can use that power on purpose. The spec calls the helpers optional ([consensus-specs](https://github.com/ethereum/consensus-specs/blob/dev/specs/phase0/fork-choice.md)). `get_proposer_head` returns the head's parent only if **all** of these hold:

| Check | Constant | Why |
|---|---|---|
| Head arrived after the attestation deadline | `block_timeliness` | Never punish an on-time block |
| Not the first slot of an epoch | `is_shuffling_stable` | Proposer shuffling could change |
| Parent's unrealized justification equals head's | `is_ffg_competitive` | Don't lose FFG progress |
| Finalized within the last 2 epochs | `REORG_MAX_EPOCHS_SINCE_FINALIZATION` = 2 | Don't add instability to a struggling chain |
| We are proposing early in our slot | `PROPOSER_REORG_CUTOFF_BPS` = 1667 (about 2 s) | Our own block must still win the boost |
| Head is one slot after parent, and we are one slot after head | single-slot only | Reorg at most one block |
| Head weight under 20% of a committee, counting equivocators | `REORG_HEAD_WEIGHT_THRESHOLD` = 20 | Our 40% boost must clearly win |
| Parent weight over 160% of a committee | `REORG_PARENT_WEIGHT_THRESHOLD` = 160 | The missing votes went to the parent, not hoarded by an attacker |

The current spec adds a second branch: if the head is weak, we are one slot after it, and its proposer equivocated (two blocks for the same slot), reorg it even when the other checks fail. The client also suppresses the usual `forkchoiceUpdated` to its execution engine so it builds on the parent ([Lighthouse book](https://lighthouse-book.sigmaprime.io/advanced_re-orgs.html)).

```mermaid
flowchart TD
    S[Proposer for slot N+1 at t under 2 s] --> L{Head from N arrived after 4 s?}
    L -- no --> K[Build on head]
    L -- yes --> E{Epoch start, FFG change, or no finality in 2 epochs?}
    E -- yes --> K
    E -- no --> W{Head under 20% and parent over 160%?}
    W -- no --> K
    W -- yes --> R[Build on parent; boost orphans the late head]
```

### Worked Example: Reorging a Late Block

Use Paradigm's numbers, adding a parent figure ([Paradigm](https://www.paradigm.xyz/2023/04/mev-boost-ethereum-consensus)). Block $b_1$ for slot $n$ arrives 4.6 s into the slot, after a slow relay. Only 19% of slot $n$'s committee saw it before voting; 81% voted for its parent HEAD from slot $n-1$, which also holds most of slot $n-1$'s votes, about $0.97W$.

| Quantity | Value | Check |
|---|---|---|
| $b_1$ timely? | arrived at 4.6 s > 4.0 s | late |
| $b_1$ weight | $0.19W$ | $< 0.20W$, weak |
| HEAD's subtree weight | $0.97W + 0.81W + 0.19W = 1.97W$ | $> 1.60W$, strong |
| Proposer of $n+1$ ready at | 1.2 s | $\le 2.0$ s, on time |
| New block $b_2$ on HEAD vs $b_1$ | $0.40W$ boost vs $0.19W$ | $b_2$ wins; slot $n+1$ attesters vote $b_2$ |

Had $b_1$ reached 21% of its committee, the proposer would build on it, even though boost alone ($0.40W$) would still beat it. The 20% bar is deliberately lower than the boost so honest reorgs keep a safety margin.

### Timing Games

A proposer who publishes later sees more transactions and higher builder bids, but risks missing the deadline and getting orphaned. That trade-off is the *timing game*:

- **Value of waiting.** About 0.0065 ETH per second in 2023 auctions. Winning bids were signed at a median 774 ms after the slot start, mostly from signing latency, with Kraken, Coinbase and Lodestar users significantly later than others ([Schwarz-Schilling et al.](https://arxiv.org/pdf/2305.09032)).
- **Where the cliff is.** Blocks whose winning bid arrived before 1,500 ms were "almost never" reorged; fork rates rise sharply after 2,500 ms, and the network-wide expected value peaks at a 2,250 ms delay. Kiln, Attestant and P2P appeared to play timing games without higher fork rates; Coinbase's noisy setup accounted for about half of forked blocks ([Data Always, Feb 2024](https://hackmd.io/@dataalways/latency-is-money)).
- **It is zero-sum.** Extra MEV for one proposer comes out of the next slot's auction. Relays cut off `getHeader` at t = 3 s and `getPayload` at t = 4 s, and some relays added latency to sell the delay as a service ([Caspar and Mike, Dec 2023](https://ethresear.ch/t/timing-games-implications-and-possible-mitigations/17612); [Flashbots, Dec 2024](https://collective.flashbots.net/t/the-role-of-relays-in-reorgs/4247)).
- **Attesters as enforcers.** Equilibrium analysis finds many equilibria: whatever deadline attesters coordinate on, proposers follow, because "a proposer receives a zero pay-off unless her block earns sufficiently many attestations" ([Schwarz-Schilling et al.](https://arxiv.org/pdf/2305.09032)). Honest reorgs make that threat concrete.
- **Who pays.** A late block costs honest attesters who voted for the parent their head reward. A Prysm experiment posted in Aug 2026 measured a 15.06% average reward loss for honest validators under a timing-game setup and proposed a distance-weighted head reward that cut it to 4.71%; these are lab figures, not mainnet ([Timing the Head](https://ethresear.ch/t/timing-the-head-in-ethereum-pos/25766)).

### What Gloas Changes

Glamsterdam's consensus side (Gloas) brings [[Enshrined Proposer-Builder Separation|ePBS]], which splits a slot into a beacon block and a later builder payload. The fork choice changes accordingly ([Gloas fork choice](https://ethereum.github.io/consensus-specs/specs/gloas/fork-choice); [mainnet config](https://github.com/ethereum/consensus-specs/blob/master/configs/mainnet.yaml)):

| Item | Before Gloas | Gloas |
|---|---|---|
| Attestation deadline | 4 s (3333 bps) | 3 s (`ATTESTATION_DUE_BPS_GLOAS` = 2500) |
| What attesters must have | Full block, executed | Beacon block only; payload judged by the PTC at 9 s |
| Block timeliness | One flag | Two: before the attestation deadline and before the PTC deadline |
| Boost value | 40% | 40% (unchanged) |
| When boost applies | First timely block | Same, but **withheld** if the boosted block's parent is weak, from the previous slot, and that parent's proposer had another block seen before the PTC deadline |
| Honest reorg | `get_proposer_head` | Same checks, keeps the parent's payload status (FULL or EMPTY), and drops the epoch-boundary shuffling check |

Two readings of mine, not stated in the spec text: withholding boost in the equivocation case stops a proposer who publishes two blocks from using the next proposer's boost to pick which one survives; and dropping the shuffling check fits the deterministic proposer lookahead (EIP-7917, see [[Based Preconfirmations and Proposer Lookahead]]), which fixes next-epoch proposers in advance. Under ePBS a colluding group with consecutive proposers and over 20% of stake can still reorg a builder's revealed payload ([[Enshrined Proposer-Builder Separation#Fork Choice With Empty and Full Blocks|ePBS fork choice]]).

## ***Where It Is Now***

---

*As of December 19, 2026: reorgs are rare and almost always single-block, the expensive ones cluster at epoch boundaries and on locally built blocks, and the protocol is about to shorten the window everyone plays in.*

**Rates on mainnet.**

| Period | Measure | Value | Source |
|---|---|---|---|
| Merge to mid-2023 | Reorged blocks; missed slots | 1,410 (0.059%), all but 4 one block deep; 17,906 (0.757%) | [Nero_eth](https://ethresear.ch/t/the-second-slot-itch-statistical-analysis-of-reorgs/16333) |
| May to Sep 2024 | Reorged blocks by relay | about 1 in 300 overall; local builds over 10x Ultrasound's rate | [Flashbots](https://collective.flashbots.net/t/the-role-of-relays-in-reorgs/4247) |
| Jan to Apr 2025 vs May to Aug 2025 | Reorged slots, pre vs post Pectra | 0.1224% vs 0.1121% | [wanify](https://ethresear.ch/t/post-pectra-effects-on-ethereum-reorg-rate-propagation-and-block-size/23018) |
| 21 months to mid-2026 | Orphan rate, slot 0 vs others | 1.17% vs 0.16% (7.1x); slot 0 rose from 0.58% (2024 H2) to 1.73% (2026 H1) | [CPerezz](https://ethresear.ch/t/is-the-slot-0-reorg-cost-fixable-epbs-attestation-deadline-study/25338) |
| Apr 18, 2026 (one day) | Missed slots | 15 of 7,202 (0.21%), 9 from solo stakers | [ethp2p observatory](http://observatory.ethp2p.dev/2026/04/18/missed-slots) |

The 2024 and 2025 figures disagree by about 3x; they count different things (reorging *auctions* per relay versus reorged *slots*) and I could not reconcile them, so compare within a source, not across.

**What causes them.** Propagation time predicts reorgs best: a logistic model on the maximum of block and blob propagation reached ROC-AUC 0.982, and slots slower than 3,900 ms had about a 26.7% reorg chance ([wanify](https://ethresear.ch/t/post-pectra-effects-on-ethereum-reorg-rate-propagation-and-block-size/23018)). Orphaned slot-0 blocks were first seen at a median 4.4 s versus 2.1 s for survivors, and about 62% were locally built versus 11% of survivors ([CPerezz](https://ethresear.ch/t/is-the-slot-0-reorg-cost-fixable-epbs-attestation-deadline-study/25338)). Not every orphan is a reorg in the attack sense: slot 13,505,944 (Jan 20, 2026) was orphaned because the proposer's node was 19 slots behind and built on a stale parent ([ethPandaOps](https://investigations.ethpandaops.io/2026-01/slot-13505944-reorged)).

**Clients.** Lighthouse reorgs late blocks by default (`--disable-proposer-reorgs` turns it off) ([Lighthouse book](https://lighthouse-book.sigmaprime.io/advanced_re-orgs.html)); Prysm has done so since v4.0 ([Paradigm](https://www.paradigm.xyz/2023/04/mev-boost-ethereum-consensus)). Lodestar's first implementation (Jan to Mar 2024) put it behind a flag, off by default, and was split into smaller PRs ([lodestar #6298](https://www.github.com/ChainSafe/lodestar/pull/6298)). I did not find current defaults for Teku, Nimbus or Lodestar.

**The deadline debate for ePBS.** Moving attestations to 3 s would leave about 16% of today's surviving slot-0 blocks "seen late", and 2 s about 61%. CPerezz recommends about 3 s now and 2 s only after the slow local-build path is fixed; Terence proposed 3 s at slot 0 and 2 s elsewhere ([ethresear.ch, Jul 2026](https://ethresear.ch/t/is-the-slot-0-reorg-cost-fixable-epbs-attestation-deadline-study/25338)). The Gloas config went with 3 s (2500 bps) ([mainnet config](https://github.com/ethereum/consensus-specs/blob/master/configs/mainnet.yaml)).

**Next.** Glamsterdam forked Hoodi on Dec 15, 2026 and is targeted for mainnet on Jan 26, 2027 (see [[Enshrined Proposer-Builder Separation]]). EIP-8198 "Quick Slots" (Draft, Mar 2026) would cut slots to 10 s while keeping every deadline, including `PROPOSER_REORG_CUTOFF_BPS`, in basis points, which shrinks each window by a sixth: the reorg cutoff would move from 2 s to about 1.67 s ([EIP-8198](https://eips.ethereum.org/EIPS/eip-8198)). It was moved out of Hegotá on Nov 12, 2026, and has no fork; see [[Quick Slots and Slot Deadlines]]. View-merge does not appear in the Gloas fork choice.

## ***Trade-offs & Open Problems***

---

*Proposer boost is a patch that trades one attack surface for another and assumes most validators are online. Honest reorgs discipline late proposers but also make network slowness costlier. The clean fix, a fork choice that is [[Reorg-Resilient Fork Choice|reorg-resilient by construction]], is still research.*

| Design | Fixes | Costs |
|---|---|---|
| Proposer boost (40%) | Cheap ex-ante reorgs, basic balancing | Ex-post reorgs at about 30% of a committee (simplified model); breaks under low participation; multi-slot attackers |
| Honest reorgs (20% / 160%) | Late blocks, unbounded timing games | Slow but honest proposers (solo, distant regions, local builders) lose blocks; spikes when relays lag |
| Ignoring equivocators | LMD balancing with equivocations | Only after slashing evidence is seen |
| View-merge | Boost's weaponization and participation problems | Extra message per slot (up to about 2 MB without a cap; a 256 KB cap lowers tolerated adversary from about 0.38 to 0.35-0.37); removes the lever against late blocks ([fradamt](https://ethresear.ch/t/view-merge-as-a-replacement-for-proposer-boost/13739)) |
| Available attestation (research) | All known reorg attacks in experiments, 0 of 500 honest blocks reorged | New attestation rule, requires a 33.3% bar per block; not adopted ([Zhang et al.](https://eprint.iacr.org/2025/097.pdf)) |

- **Boost does not scale with participation.** At 40% online, any proposer can reorg at will ([eth2book](https://eth2book.info/latest/part3/forkchoice/phase0/)). This matters most in exactly the events, mass outages or client bugs, where the chain is already fragile.
- **Fairness of honest reorgs.** Data Always argues that the protocol "isn't a level playing field": low-latency operators can delay more profitably, while noisy setups and distant solo stakers absorb the reorgs ([Latency is Money](https://hackmd.io/@dataalways/latency-is-money)). Upbit, which falls back to local building and sits 100 to 300 ms away, orphans 31% of its own slot-0 blocks ([CPerezz](https://ethresear.ch/t/is-the-slot-0-reorg-cost-fixable-epbs-attestation-deadline-study/25338)).
- **Boost helps a proposer that threatens voters.** If the next proposer commits to dropping votes for the current block, payoff-maximizing voters may comply, and boost means it needs only a little over 60% of the committee to do so ([[Bribery and Commitment Attacks on Consensus]]).
- **Confirmation rules have to price boost in.** [[Fast Confirmation Rules|The Fast Confirmation Rule]] adds the next proposer's 40% boost to its threshold, which is why it needs 95% of a committee to confirm in one slot.
- **Head votes and rewards.** Late blocks shift losses onto honest attesters; distance-weighted head rewards are one proposal, untested on mainnet ([Timing the Head](https://ethresear.ch/t/timing-the-head-in-ethereum-pos/25766)). Two-proposer slots that pay by arrival time are another, so far only simulated ([Rasheed, Desai, Gujar, arXiv 2602.11147](https://arxiv.org/html/2602.11147)).
- **Faster finality may retire the question.** If [[One-Round BFT Finality|finality in seconds]] replaces LMD-GHOST plus FFG, head reorgs matter for a few seconds instead of minutes; until then, boost and its tuning stay load-bearing.

## ***Resources***

---

*Specs and the annotated spec for mechanics; the attack papers for why boost exists; measurement posts for what happens on mainnet.*

**Specs**
- [Phase0 fork choice](https://github.com/ethereum/consensus-specs/blob/dev/specs/phase0/fork-choice.md) and [Gloas fork choice](https://ethereum.github.io/consensus-specs/specs/gloas/fork-choice); [mainnet config](https://github.com/ethereum/consensus-specs/blob/master/configs/mainnet.yaml) for deadlines and thresholds.
- [eth2book, fork choice](https://eth2book.info/latest/part3/forkchoice/phase0/) (Ben Edgington): proposer boost history with PR numbers, equivocation handling, timing.
- [EIP-8198: Quick Slots](https://eips.ethereum.org/EIPS/eip-8198).

**Attacks**
- [Low-cost attacks on Ethereum 2.0 by sub-1/3 stakeholders](https://arxiv.org/abs/2102.02247) (Neuder, Moroz, Rao, Parkes, 2021).
- [Three Attacks on Proof-of-Stake Ethereum](https://arxiv.org/abs/2110.10086) (Schwarz-Schilling, Neu, Monnot, Asgaonkar, Tas, Tse, 2021).
- [Two Attacks On Proof-of-Stake GHOST/Ethereum](https://arxiv.org/pdf/2203.01315) (Neu, Tas, Tse, 2022): avalanche and LMD balancing.
- [ethereum.org: attack and defense](https://ethereum.org/developers/docs/consensus-mechanisms/pos/attack-and-defense/): plain-language walk-through with the 30-vote example.
- [Available Attestation](https://eprint.iacr.org/2025/097.pdf) (Zhang, Li, Lu, Duan, 2025): taxonomy of reorg attacks and a proposed fix.

**Late blocks and timing games**
- [Time is Money](https://arxiv.org/pdf/2305.09032) (Schwarz-Schilling, Saleh, Thiery, Pan, Shah, Monnot, 2023).
- [Timing Games: Implications and Possible Mitigations](https://ethresear.ch/t/timing-games-implications-and-possible-mitigations/17612) (Caspar and Mike, 2023).
- [Latency is Money](https://hackmd.io/@dataalways/latency-is-money) and [The Role of Relays in Reorgs](https://collective.flashbots.net/t/the-role-of-relays-in-reorgs/4247) (Data Always, 2024).
- [Time, slots, and the ordering of events](https://www.paradigm.xyz/2023/04/mev-boost-ethereum-consensus) (Konstantopoulos, Neuder, 2023): honest reorgs explained with a worked case.
- [Lighthouse book: late block re-orgs](https://lighthouse-book.sigmaprime.io/advanced_re-orgs.html).
- [Timing the Head in Ethereum PoS](https://ethresear.ch/t/timing-the-head-in-ethereum-pos/25766) (2026).

**Measurements**
- [The Second-Slot Itch](https://ethresear.ch/t/the-second-slot-itch-statistical-analysis-of-reorgs/16333) (Nero_eth, 2023); [Post-Pectra effects](https://ethresear.ch/t/post-pectra-effects-on-ethereum-reorg-rate-propagation-and-block-size/23018) (wanify, 2025); [Slot-0 reorg cost](https://ethresear.ch/t/is-the-slot-0-reorg-cost-fixable-epbs-attestation-deadline-study/25338) (CPerezz, 2026).
- [ethPandaOps: orphaned slot 13505944](https://investigations.ethpandaops.io/2026-01/slot-13505944-reorged); [missed slots, Apr 18, 2026](http://observatory.ethp2p.dev/2026/04/18/missed-slots).

**Alternatives**
- [View-merge as a replacement for proposer boost](https://ethresear.ch/t/view-merge-as-a-replacement-for-proposer-boost/13739) (fradamt, 2022).
- [Let Leaders Play Games](https://arxiv.org/html/2602.11147) (Rasheed, Desai, Gujar, 2026).

## ***Related Notes***

---

*The consensus this patches, the systems that act on the head before finality, and the slot redesign that moves every deadline.*

- [[Proof-of-Stake Consensus]] — LMD-GHOST, Casper FFG and the balancing attack in context.
- [[Fast Confirmation Rules]] — why its one-slot threshold has to include the next proposer's boost.
- [[Enshrined Proposer-Builder Separation]] — Gloas, the 3 s deadline, PTC votes and payload reorgs.
- [[Based Preconfirmations and Proposer Lookahead]] — promises made at the head, and the deterministic lookahead.
- [[Fair Ordering]] — MEV, the money behind timing games.
- [[Execution Tickets and Attester-Proposer Separation]] — taking the reason to publish late away from validators altogether.
- [[Blockspace Auctions and Builder Markets]] — the builder auction whose late, rising bids make waiting pay.
- [[Gossipsub and Its Successors]] — the propagation delays every attack exploits.
- [[Secret Leader Election]] and [[Validator Network Anonymity]] — keeping proposers from being targeted at their slot.
- [[Accountability and BFT Forensics]] — why finality violations are slashable and head reorgs are not.
- [[Failure Models]] and [[Clock Synchronization]] — synchrony and clock assumptions behind the 4 s deadline.
- [[One-Round BFT Finality]] — finality in seconds, which would shrink the window reorgs matter in.
- [[Intent-Based Interop and Solvers]] and [[Synchronous Composability Across Rollups]] — systems that carry L1 reorg risk.
- [[Differential Testing of Consensus Clients]] — how clients are tested to make identical fork-choice decisions, and the cases (future attestations) where they didn't.
- [[Quick Slots and Slot Deadlines]] — EIP-8198, which would shrink every deadline here by a sixth.
- [[Inactivity Leak Attacks and Partition Safety]] — the bouncing attack on justification and the leak-driven attacks that end in conflicting finality.
- [[Reorg-Resilient Fork Choice]] — view-merge, Goldfish, RLMD-GHOST, available attestation and 2-Prop compared, and the FFG-filter attacks.
- [[Validator Reward Design and Anti-Correlation Penalties]] — why head votes pay only in the next slot, and how a proposer can use that as a threat.
- [[Incentive Attacks on Ethereum Consensus]] — BunnyFinder's selfish mining against honest reorgs and the attacks that target rewards rather than the head.
- [[Bribery and Commitment Attacks on Consensus]] — reorgs done with money or threats instead of the attacker's own stake.
