---
aliases:
  - Decoupled Consensus
  - Heartbeat Committee
  - Post-Quantum Heartbeat
  - EIP-8453
  - Goldilocks
  - PQ-DC
  - Stabilization Gadget
tags:
  - distributed-systems
  - frontier
  - consensus
  - blockchain
  - ethereum
  - proof-of-stake
  - committees
  - finality
  - post-quantum
status: complete
sources:
  - https://ethresear.ch/t/lmd-ghost-with-256-validators-and-a-fast-following-finality-gadget/22856
  - https://ethresear.ch/t/why-ethereum-needs-a-dynamically-available-protocol/24418
  - https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/24527
  - https://consensus.ethereum.foundation/
  - https://consensus.ethereum.foundation/blog/upgrading-finality-edition-1
  - https://consensus.ethereum.foundation/blog/upgrading-finality-edition-2
  - https://blog.lambdaclass.com/ethlambda-devnet-5-and-beyond/
  - https://blog.lambdaclass.com/finality-in-leanconsensus-how-ethlambda-implements-3sf-mini/
  - https://blog.ethereum.org/2026/09/07/protocol-priorities
  - https://github.com/ethereum/EIPs/pull/12566
  - https://panews.io/articles/01a16204-109f-7068-b76f-0c0fb5cc3f13
  - https://www.kucoin.com/news/flash/ethereum-researchers-propose-eip-8453-to-shorten-finality-time
  - https://github.com/ethereum/consensus-specs/pull/5791
  - https://github.com/ethereum/consensus-specs/pull/5896
  - https://github.com/NethermindEth/goldfish-destabilization
  - https://ethereum-magicians.org/t/an-ethlabs-view-on-post-quantum-and-post-ai-timelines-pqai27/30351/1
  - https://ethereum-magicians.org/t/all-core-devs-consensus-acdc-193-december-10-2026/30538
  - https://ethlabs.org/writings/pq-orbit.html
  - https://pq.ethereum.org/glossary/
  - https://etherworld.co/etherworld-weekly-edition-392/
  - https://theblock.co/news/ecosystems/2026-12-10-ethereum-shelves-non-critical-upgrades-race-quantum-safe-consensus-buterin-says-454252
  - https://arxiv.org/abs/2209.03255v2
  - https://arxiv.org/html/2601.03862v1
  - https://arxiv.org/html/2411.00558v1
created: 2026-12-19
updated: 2026-12-25
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Why the Attesting Committee Ties Slots to Finality|Why the Attesting Committee Ties Slots to Finality]]
    - [[#Sampling a Committee From Stake|Sampling a Committee From Stake]]
    - [[#The Signature Budget per Slot|The Signature Budget per Slot]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Two Pipelines|The Two Pipelines]]
    - [[#Seats: Stake-Weighted Selection, One Vote Each|Seats: Stake-Weighted Selection, One Vote Each]]
    - [[#A Goldfish Slot on the Heartbeat|A Goldfish Slot on the Heartbeat]]
    - [[#Fast Confirmation at 2 Delta|Fast Confirmation at 2 Delta]]
    - [[#The Stabilization Gadget|The Stabilization Gadget]]
    - [[#The Layered Fork Choice|The Layered Fork Choice]]
    - [[#From Proposal to EIP-8453 and Goldilocks|From Proposal to EIP-8453 and Goldilocks]]
    - [[#How leanConsensus 3SF-mini Differs|How leanConsensus 3SF-mini Differs]]
    - [[#Side by Side|Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Ethereum's next consensus design splits block production from finality: a small, randomly sampled "heartbeat" committee keeps the chain moving every slot, and the whole validator set finalizes it on a separate, slower track. The idea went from blog posts (Aug 2025, Mar 2026) to a draft EIP (EIP-8453, Oct 2026) and a fork-choice spec, but on December 10, 2026 core developers put it after a simpler first post-quantum step.*

- **The coupling it removes.** Today about 1/32 of all validators (around 30,000 per slot) attest in every slot, and the same vote carries both the head vote and the finality vote. Shrinking that committee would speed up slots but stretch the epoch and slow finality; growing it would speed finality but slow slots ([fradamt, ethresear.ch 24527](https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/24527)).
- **The heartbeat.** A committee of about 256 ([Zanolini](https://ethresear.ch/t/why-ethereum-needs-a-dynamically-available-protocol/24418)) or 512 ([fradamt](https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/24527)) validators, chosen secretly by VRF in proportion to stake, runs a [[Ebb-and-Flow Protocols and Dynamic Availability|dynamically available]] fork choice (Goldfish: only last slot's votes count, plus view-merge). It never stops, however many validators go offline.
- **The finality track.** The full validator set votes on its own schedule, off the slot's critical path, with a 2/3 quorum. A *stabilization gadget* (a Majorum prefix under a Goldfish suffix) keeps brief asynchrony from causing deep reorgs when finality can't make progress.
- **Why post-quantum makes it urgent.** Hash-based signatures are about 2.2 to 3 KB each against 96 bytes for BLS, and they don't aggregate natively. 256 of them are about 768 KB per slot, which fits in one broadcast with no aggregation step ([Zanolini](https://ethresear.ch/t/why-ethereum-needs-a-dynamically-available-protocol/24418); see [[Post-Quantum Signature Aggregation]]).
- **Where it is now (Dec 19, 2026).** EIP-8453 "Decoupled Consensus" is an open draft PR (Oct 21) with a Python spec of the *Goldilocks* fork choice and merged incentive specs on the `pq` branch. Nethermind found a finalization-hiding attack in the October spec that the November spec closes. On December 10 the consensus call ruled PQ decoupled consensus out as the *first* post-quantum step; PQ Gasper and PQ Orbit continued in parallel until the December 22 call made PQ Orbit the lead change for the Izar fork ([updates](https://pq.ethereum.org/updates/)); decoupled consensus is one of two candidates for a later fork ([ACDC #193](https://ethereum-magicians.org/t/all-core-devs-consensus-acdc-193-december-10-2026/30538); [pq.ethereum.org glossary](https://pq.ethereum.org/glossary/)).

## ***The Problem***

---

*Ethereum finalizes in about 16 minutes and wants seconds, but every way of speeding up finality in today's design slows down slots, and the other way round. Post-quantum signatures make the per-slot vote load several times heavier still.*

- **Finality is slow.** Minimum time to finality is 768 seconds and the average about 960 seconds (about 16 minutes); 63 to 95 recent blocks are usually unfinalized ([Edgington, May 11, 2026](https://consensus.ethereum.foundation/blog/upgrading-finality-edition-1)). Applications that need settlement either wait or lean on [[Fast Confirmation Rules|probabilistic confirmations]].
- **What users actually need.** In 19 interviews, bridges, interop and intent systems put the sweet spot at 10 to 20 seconds; under a minute counts as a meaningful improvement. "Ethereum doesn't need to get to one second. It just needs to not be 18 minutes" ([Edgington, Jul 10, 2026](https://consensus.ethereum.foundation/blog/upgrading-finality-edition-2)).
- **One vote, two jobs.** Each attestation carries an LMD-GHOST head vote and a Casper FFG source/target vote ([[Proof-of-Stake Consensus]]). The head vote must arrive within the slot; the FFG vote needs a large share of all stake, so the whole validator set is cut into 32 slices and one slice votes per slot. The slot can't end until that slice's votes have been gathered, aggregated and spread.
- **Interactions are fragile.** The coupled design is where [[Reorg-Resilient Fork Choice|bouncing, balancing]] and [[Incentive Attacks on Ethereum Consensus|staircase attacks]] live, patched rule by rule. Zanolini calls the LMD-GHOST/FFG interaction "hard to reason about" ([ethresear.ch 24418](https://ethresear.ch/t/why-ethereum-needs-a-dynamically-available-protocol/24418)).
- **Post-quantum makes it worse.** BLS signatures aggregate for free; their hash-based replacements don't. Putting 30,000 hash-based votes on every slot's critical path needs a STARK aggregation step that isn't ready ([[Recursive Proof Aggregation]]).

## ***Foundations***

---

*Three ideas carry the design: why the size of the per-slot committee sets both slot time and finality time, how to sample a small committee fairly from unequal stake, and how many post-quantum signatures fit in a slot.*

### Why the Attesting Committee Ties Slots to Finality

Today every validator votes once per epoch of 32 slots, so each slot's committee is $N/32$ of the set. Finality needs two FFG rounds (justify, then finalize), each needing 2/3 of all stake, so it can't come faster than two epochs.

$$
T_{\text{final}} \gtrsim 2 \cdot E \cdot T_{\text{slot}}, \qquad \text{committee per slot} = \frac{N}{E}
$$

*In plain English:* if you halve the committee by doubling the epoch length $E$, the slot gets lighter but finality takes twice as many slots. fradamt's example: going to 1/64 committees speeds up slots but makes the epoch 64 slots ([ethresear.ch 24527](https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/24527)).

*Worked example (this note's arithmetic, mainnet-like numbers).* $N = 1{,}000{,}000$, $E = 32$, $T_{\text{slot}} = 12$ s gives about 31,250 attesters per slot and $2 \times 32 \times 12 = 768$ s minimum to finality, matching Edgington's figure. Halve the committee ($E = 64$) and slots may shrink, say to 8 s, but finality becomes $2 \times 64 \times 8 = 1{,}024$ s, slower than before.

The two extremes show the shape of the trade. One validator per slot would need about a million slots for one full voting round, over a day even at 100 ms slots. The whole set in every slot (single-slot finality, [[One-Round BFT Finality|one-round]] and three-slot designs) makes slot time depend on aggregating everyone ([fradamt](https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/24527)). Zanolini puts the aggregation cost at about $\log_C N$ network rounds $\Delta$, where $C$ is how many signatures one subnet can carry, so a coupled slot needs 3Δ to 4Δ ([ethresear.ch 24418](https://ethresear.ch/t/why-ethereum-needs-a-dynamically-available-protocol/24418)).

Decoupling breaks the equation: the slot depends only on a small committee, and finality depends only on how fast the full set can vote, on its own clock.

### Sampling a Committee From Stake

A heartbeat committee is a random sample, so its safety is a statistical claim: with high probability, honest members are a majority of the awake members in each slot. Vitalik's 2025 post states that a size of 256 gives "very low failure rates", citing the 2017 sharding FAQ ([ethresear.ch 22856](https://ethresear.ch/t/lmd-ghost-with-256-validators-and-a-fast-following-finality-gadget/22856)).

$$
\Pr[\text{adversary holds a majority of } n \text{ seats}] = \sum_{i > n/2} \binom{n}{i} p^i (1-p)^{n-i}
$$

*In plain English:* if the adversary controls a fraction $p$ of stake and each seat is drawn independently in proportion to stake, the chance it wins more than half the seats in one slot is a binomial tail.

*Worked example (this note's arithmetic; ignores sleeping members and assumes independent draws):*

| Committee size $n$ | $p = 1/4$ | $p = 1/3$ | $p = 0.4$ |
|---|---|---|---|
| 128 | $3 \times 10^{-10}$ | $3 \times 10^{-5}$ | $9 \times 10^{-3}$ |
| 256 | $2 \times 10^{-18}$ | $1 \times 10^{-8}$ | $5 \times 10^{-4}$ |
| 512 | $2 \times 10^{-34}$ | $3 \times 10^{-15}$ | $2 \times 10^{-6}$ |

At 12-second slots there are about 2.6 million slots a year. With $p = 1/3$, a 256-seat committee would be captured in some slot about once in 28 years; a 512-seat one about once in 140 million years. At $p = 0.4$, even 512 seats are captured a few times a year, which is one reason the heartbeat alone is never trusted for finality.

Two more requirements come from adaptive attackers and from stake. Members must stay secret until they vote (VRF self-selection, the same idea as [[Secret Leader Election]] for proposers), or an attacker can knock out the few hundred that matter ([[Validator Network Anonymity]]). And seats must map from stake without letting a few large balances dominate a small committee ([[Weighted and Dynamic Quorums]]).

### The Signature Budget per Slot

| Signature | Size | Aggregates? | 256 votes | 30,000 votes |
|---|---|---|---|---|
| BLS (today) | 96 bytes | Yes, natively | one 96-byte aggregate | one aggregate per subnet |
| Hash-based (Zanolini's figure) | about 3 KB | No | about 768 KB | about 90 MB |
| leanXMSS (pq-orbit's figure) | about 2.2 KB | Only with leanVM proofs | about 560 KB | about 66 MB |

Sources: [Zanolini](https://ethresear.ch/t/why-ethereum-needs-a-dynamically-available-protocol/24418), [pq-orbit](https://ethlabs.org/writings/pq-orbit.html); the 30,000-vote column and leanXMSS×256 are this note's arithmetic.

*In plain English:* a few hundred post-quantum signatures can simply be concatenated and gossiped; tens of thousands can't, and need a STARK proof that aggregates them ([[Post-Quantum Signature Aggregation]]). leanMultisig's early benchmarks aggregate over a thousand signatures into 300 to 500 KB proofs, under a conjectured security assumption ([Zanolini](https://ethresear.ch/t/why-ethereum-needs-a-dynamically-available-protocol/24418)). Decoupling lets the heartbeat go post-quantum first, with aggregation only on the slower finality track.

## ***How We Got Here***

---

*The pieces are old (committee sampling 2017, Goldfish and view-merge 2022, Majorum Jan 2026); 2025 and 2026 assembled them into one design and pushed it to a draft EIP before the post-quantum deadline reshuffled the order.*

```mermaid
timeline
    title Decoupling block production from finality on Ethereum
    2017 : Sharding FAQ, random committees of a few hundred
    2020 : Gasper couples LMD-GHOST and FFG in one attestation
    2022 : Sep, Goldfish and view-merge
    2023 : RLMD-GHOST and simple single-slot finality
    2024 : Nov, 3-slot finality paper
    2025 : Aug, Vitalik - LMD GHOST with ~256 validators
    2026 : Jan, Majorum
         : Mar, Zanolini heartbeat and fradamt decoupled consensus
         : May-Jul, Upgrading Finality blog series
         : Oct 21, EIP-8453 draft; Oct 22, Goldilocks spec
         : Dec 10, PQ-DC moved behind PQ Orbit or PQ Gasper
```

- **2017 to 2020.** Sampling a few hundred validators per committee came from sharding research; Gasper (2020) then bundled the fork-choice and finality votes into one message per validator per epoch ([[Proof-of-Stake Consensus]]).
- **2022 to 2024.** Goldfish (vote expiry plus view-merge) gave a dynamically available, reorg-resilient fork choice ([arXiv 2209.03255](https://arxiv.org/abs/2209.03255v2)); single-slot and [3-slot finality](https://arxiv.org/html/2411.00558v1) designs kept head and finality votes in one message but made every validator vote every slot or three.
- **August 1, 2025.** Vitalik proposes "an LMD GHOST chain where ~256 validators are randomly selected per slot" and a separate finality protocol over all validators: "Don't try to couple LMD GHOST votes and finalizing consensus votes; treat them as fully separate." He expects about 2δ per heartbeat slot and finality in about 12δ. Replies questioned liveness when the finalized and heartbeat heads conflict (mart1i1n), compared it to Zcash's Trailing Finality Layer, which halts instead (cwgoes), and pointed to [[Orbit and Validator Set Rotation|Orbit-style rotating sets]] (aelowsson) ([ethresear.ch 22856](https://ethresear.ch/t/lmd-ghost-with-256-validators-and-a-fast-following-finality-gadget/22856)).
- **January 2026.** Majorum gives a three-slot ebb-and-flow protocol whose majority-supported fork choice becomes the decoupled design's stabilizer ([arXiv 2601.03862](https://arxiv.org/html/2601.03862v1)).
- **March 2026.** Zanolini argues the first layer must be dynamically available and post-quantum ([ethresear.ch 24418](https://ethresear.ch/t/why-ethereum-needs-a-dynamically-available-protocol/24418)); fradamt gives the mechanics: seat sampling, Goldfish slots, fast confirmation, the stabilization gadget and the layered fork choice ([ethresear.ch 24527](https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/24527)).
- **May to September 2026.** Edgington's blog sets the goal (from about 1,000 s to about 10 s, two orders of magnitude, "Decoupled finality is the big unlock") and the stakeholder target (tens of seconds) ([edition 1](https://consensus.ethereum.foundation/blog/upgrading-finality-edition-1), [edition 2](https://consensus.ethereum.foundation/blog/upgrading-finality-edition-2)). LambdaClass plans a lean devnet 6 with a Goldfish heartbeat ([Jun 16](https://blog.lambdaclass.com/ethlambda-devnet-5-and-beyond/)). The EF's September priorities name decoupled consensus "the leading headliner candidate" for the I* fork and the post-quantum heartbeat for J* ([EF blog](https://blog.ethereum.org/2026/09/07/protocol-priorities)).
- **October to December 2026.** EIP-8453 draft (Oct 21), Goldilocks fork-choice spec (Oct 22 text; Python spec PR Oct 30), incentives merged to the `pq` branch (Nov 30), then the December 10 reordering (see [[#Where It Is Now|Where It Is Now]]).

## ***How It Works***

---

*Two pipelines share one chain: a small committee runs Goldfish every slot, and a full-set gadget trails behind and finalizes. Everything below follows fradamt's March 2026 design unless marked otherwise; EIP-8453 and Goldilocks change details that are still being specified.*

### The Two Pipelines

```mermaid
flowchart LR
    subgraph Heartbeat["Heartbeat: every slot, critical path"]
        P[Proposer, sampled from all validators] --> B[Block with last slot's votes]
        C[~512 VRF-sampled seats] -->|head votes at Δ| B
        B --> G[Goldfish fork choice]
    end
    subgraph Finality["Finality: own schedule, off critical path"]
        A[All validators] -->|FFG-style votes, 2/3 quorum| F[Finality gadget]
    end
    G -->|confirmed blocks only| F
    F -->|justified / finalized checkpoint| G
```

- **Heartbeat.** One proposer per slot, still sampled from everyone; a few hundred seats vote on the head. Small enough that no aggregation round sits in the slot.
- **Finality.** Every validator votes, over as long as it takes to gather and aggregate; the slot never waits for it. The gadget only takes blocks the available protocol already confirmed, so under synchrony it never fights the heartbeat ([fradamt](https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/24527)).
- **Recovery.** If finality stalls because under 2/3 of stake is online, the heartbeat keeps going and the [[Inactivity Leak Attacks and Partition Safety|inactivity leak]] slowly drains absent validators until the gadget can finalize again, with no out-of-band coordination ([Zanolini](https://ethresear.ch/t/why-ethereum-needs-a-dynamically-available-protocol/24418)).

### Seats: Stake-Weighted Selection, One Vote Each

Members are picked with probability proportional to stake, but each seat counts as one vote, so a few big balances can't dominate a small committee. Selection is by VRF, so a member is known only once it has acted ([fradamt](https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/24527)).

$$
s = \max\!\left(1,\ \left\lfloor \frac{B_{\text{total}}}{n_{\text{target}}} \right\rfloor\right), \qquad \text{seats}(v) = \left\lfloor \frac{b_v}{s} \right\rfloor + \text{Bernoulli}\!\left(\frac{b_v \bmod s}{s}\right)
$$

*In plain English:* divide total stake by the target committee size to get the stake one seat is worth. A validator gets one seat for every full seat's worth of balance, plus one more with probability equal to the leftover fraction, decided by its hashed slot signature.

*Worked example.* fradamt's numbers: $n_{\text{target}} = 512$, total stake $2^{25}$ ETH (about 33.5 million), so one seat is $2^{16} = 65{,}536$ ETH and a 1,024 ETH validator gets a seat with probability 1/64. Continuing (this note's arithmetic): a fully consolidated 2,048 ETH validator has a 1/32 chance per slot; a 32 ETH validator has 1/2,048. Because no single validator's balance reaches 65,536 ETH, every validator gets zero or one seat, so the committee's actual size varies around 512. With a million 32 ETH validators it is roughly Poisson with mean 512 and standard deviation about 23. That is why the fast-confirmation threshold is set against the *target* size plus a margin, not the realized size.

### A Goldfish Slot on the Heartbeat

Goldfish is LMD-GHOST with two changes: only the previous slot's votes count (vote expiry), and validators *freeze* their view before the slot ends and adopt the proposer's view at the next slot (view-merge) ([Goldfish](https://arxiv.org/abs/2209.03255v2); [[Reorg-Resilient Fork Choice#View-Merge|View-Merge]]). It tolerates up to half adversarial *awake* stake under synchrony in the sleepy model.

```mermaid
sequenceDiagram
    participant P as Proposer (slot t)
    participant H as Honest seats
    participant N as Next proposer (slot t+1)
    Note over P: time 0
    P->>H: block B_t + the slot t-1 votes P saw
    Note over H: merge P's view with own frozen view
    Note over H: time Δ
    H->>H: vote for head (B_t) and gossip
    Note over H: time 2Δ: fast-confirm check (3/4 of seats)
    Note over H: freeze view at the deadline
    H-->>N: every vote seen by the freeze reaches N
    N->>H: block B_t+1 carries those votes
```

- **Time 0.** The proposer runs the fork choice on the previous slot's votes it has seen and puts them in its block.
- **Time Δ.** Committee members vote on the head, using their frozen view merged with the block's.
- **Freeze.** Views freeze at $2\Delta$ in the base design; the code's deadline is `SLOT_DURATION * 2 // 3`. With fast confirmation an extra Δ goes in, so the slot is 4Δ ([fradamt](https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/24527); Zanolini also gives 3Δ, or 4Δ with fast confirmation).
- **The guarantee.** "Under synchrony, a block from an honest proposer is voted by all honest committee members", because any vote an honest member saw by the freeze reaches the next proposer and is included.
- **Equivocation.** Nodes keep only the first two votes per validator; equivocators get zero weight.

### Fast Confirmation at 2 Delta

"You confirm a block if the votes you see by time $2\Delta$ are at least $3/4$ of the committee's size"; with a sampled committee the bar is $3/4 + \varepsilon$ of the target size ([fradamt](https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/24527)).

$$
\text{confirm}(B) \iff \big|\{\text{votes for } B \text{ seen by } 2\Delta\}\big| \ \ge\ \left(\tfrac{3}{4} + \varepsilon\right) n_{\text{target}}
$$

*In plain English:* if three quarters of the committee visibly backed a block early in the slot, it will still have a majority next slot unless at least half the committee equivocates, which an honest majority rules out. A confirmed block keeps at least 3/4 minus equivocations of support, while any conflicting block has at most 1/4.

*Worked example (this note's arithmetic).* Target 512, $\varepsilon = 0$: you need 384 votes by 2Δ. Suppose 400 seats are honest and awake, all see block $B$ on time, and 112 are adversarial. Honest votes alone clear the bar, so $B$ is fast-confirmed in one slot, about 2Δ after it was proposed. If 150 honest seats were asleep, only 250 honest votes exist; the adversary can't be counted on to add theirs, so no fast confirmation happens and the node falls back to the slower $k$-deep rule (confirm all but the last $k-1$ blocks, safe if some honest proposer shows up in every $k$ slots).

This is the same idea as [[Fast Confirmation Rules|Ethereum's Fast Confirmation Rule]], but on a small, fixed-size committee it is a simple count instead of a weight-and-safety-margin calculation over the whole validator set.

### The Stabilization Gadget

Goldfish forgets every vote older than one slot. That is what makes it dynamically available, and it is also its weakness: a short spell of asynchrony that delays honest votes lets an adversary reorg at will, because there is no memory to fall back on ([fradamt](https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/24527)).

The stabilization gadget adds memory without adding a committee. It runs an available protocol that works on the whole validator set (Majorum, or RLMD-GHOST) with a delay set by one full-set voting round:

1. **Majorum prefix.** Find the highest block whose subtree holds a majority of unexpired latest-message weight.
2. **Goldfish suffix.** From there, run GHOST using the previous slot's committee votes.

Majorum is used instead of LMD-GHOST because LMD-GHOST is "eager" and can output blocks nobody supports; Majorum outputs only majority-supported blocks. Only blocks the heartbeat already confirmed are fed to the gadget, so it never interferes when the network is synchronous. Its job is the gap case: fewer than 2/3 online, so nothing can be justified, plus a stretch of asynchrony. Without it, that combination allows long reorgs.

### The Layered Fork Choice

```mermaid
flowchart TB
    R[Block tree] --> J["1. FFG: latest justified checkpoint"]
    J --> M["2. Majorum: highest majority-supported block (stable chain)"]
    M --> GF["3. Goldfish: GHOST on previous slot's committee votes (available chain)"]
    GF --> Head[Head]
```

In practice this is one available protocol plus one gadget that bundles finality and stabilization into a single full-set voting round ([fradamt](https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/24527)). Each layer can only *narrow* the choice the layer above made, so a justified checkpoint is never reverted by committee votes, and committee votes decide only the unstabilized tip.

*Worked example: a stall with 60% online (illustration of the post's rules).* Slots 100 to 110 run normally; checkpoint at slot 96 is justified. At slot 111 a client bug takes 40% of validators offline, so no new checkpoint can reach 2/3. The heartbeat keeps producing blocks: the sampled committee is drawn from the 60% that are awake plus offline members who simply don't vote, and Goldfish only needs a majority of *awake* seats. Then a 3-slot network stall hits at slot 120. Goldfish alone would let an attacker reorg back past slot 111, since its votes expired. With the gadget, Majorum's majority-supported prefix (say up to slot 118, backed by over half of unexpired full-set weight) is the floor, so only slots 119 to 122 are at risk. Meanwhile the inactivity leak shrinks the offline stake until the online 60% passes 2/3 of effective stake and finality resumes.

### From Proposal to EIP-8453 and Goldilocks

- **EIP-8453 "Decoupled Consensus".** Draft PR #12566, opened October 21, 2026 by Ben Edgington with Francesco D'Amato, Roberto Saltini, Yann Vonlanthen and Mikhail Kalinin: "Separate available-chain voting from finality voting to improve reorg resilience and enable faster finality." Goals: "provide a foundation for a later PQ transition", "improve fork-choice security", "reduce time to finality". "Many aspects remain TBD"; the PR was mainly to get a number, and the editor suggested 8453 ([PR](https://github.com/ethereum/EIPs/pull/12566); [PANews](https://panews.io/articles/01a16204-109f-7068-b76f-0c0fb5cc3f13)). Press reports, citing the draft, describe a ~512-validator head-voting committee, a 2/3 full-set finality quorum, slashable conflicting attestations, and a target of cutting finality "at least fourfold" ([KuCoin](https://www.kucoin.com/news/flash/ethereum-researchers-propose-eip-8453-to-shorten-finality-time)); the EIP body itself was not visible in the PR page read for this note.
- **Goldilocks.** The spec name for Goldfish with locks plus a finality gadget. Kalinin's PR adds a Python spec of the Goldilocks fork choice built on the Heze fork choice, without the restart conditions yet and with the committee-selection algorithm still open (Oct 30) ([consensus-specs #5791](https://github.com/ethereum/consensus-specs/pull/5791)). Attester and proposer incentives for EIP-8453 were merged into the `pq` branch on November 30, restoring `is_in_inactivity_leak` ([#5896](https://github.com/ethereum/consensus-specs/pull/5896)).
- **The first variant was different.** Nethermind's experiments name two designs: Goldfish plus stabilization gadget plus [[Simplex Consensus|Simplex]] finality (the first proposal), and Goldilocks ([goldfish-destabilization](https://github.com/NethermindEth/goldfish-destabilization)).
- **Formal work.** Ethlabs says "the new consensus protocol was formally verified within weeks" ([pqai27 thread](https://ethereum-magicians.org/t/an-ethlabs-view-on-post-quantum-and-post-ai-timelines-pqai27/30351/1)); see [[Formal Methods in Practice]].

**Attacks found in the spec (Nethermind, 2026).**

| Finding | Spec | Result |
|---|---|---|
| Finalization hiding: with at most 1/3 faulty and synchrony, "an adversary makes 3 of 4 honest nodes confirm and fast-lock a block that is then orphaned" | Oct 22 text | Needed the exact $n/2$ fast test |
| Variant without equivocation: three consecutive adversary slots keep an orphaned block shown as confirmed for 22.5 s | Oct 22 text | Also orphans honest proposals |
| Fix: honest nodes must forward votes carried in blocks they accept | Live spec, Nov 10 | Closes every variant tested; today's gossip doesn't forward these, so clients must add it |
| Partitions | Live spec | No finality or lock conflict; finality 2 slots behind head; back 2 to 4 slots after a heal with a majority side, after a $5 + \delta_t$ slot timeout after an even split |
| First (Simplex) variant | Earlier spec | Confirmations breakable under synchrony by one malicious proposer |

Source: [NethermindEth/goldfish-destabilization](https://github.com/NethermindEth/goldfish-destabilization). The same work found Ethereum's existing Fast Confirmation Rule immune, "because it counts votes against the whole committee with an adversarial margin". Executable specs as attack oracles are covered in [[Executable Specifications as Test Oracles]].

### How leanConsensus 3SF-mini Differs

The lean devnets run *3SF-mini*: LMD-GHOST for the head, FFG-style justification at slot distances that are at most 5, perfect squares or pronic numbers, 4-second slots and about 8 seconds to finality in the happy path ([LambdaClass, Apr 14, 2026](https://blog.lambdaclass.com/finality-in-leanconsensus-how-ethlambda-implements-3sf-mini/)). Every validator votes every slot, and one vote carries both head and finality, so it is still *coupled*: fast finality bought with full-set votes on the critical path, which in the lean devnets means recursive leanVM aggregation every slot ([[Recursive Proof Aggregation]]).

Devnet 6 was planned to swap it for the decoupled shape: Goldfish as a "heartbeat committee", known as the "post-quantum heartbeat", because "a small committee emitting head votes reduces bandwidth requirements and removes signature aggregation from the hot path" ([LambdaClass, Jun 16, 2026](https://blog.lambdaclass.com/ethlambda-devnet-5-and-beyond/)).

### Side by Side

| Design | Who votes each slot | Head rule | Finality | Aggregation on critical path? | Status (Dec 2026) |
|---|---|---|---|---|---|
| Gasper (mainnet) | 1/32 of all (~30k) | LMD-GHOST + proposer boost | FFG, 2 epochs (~16 min) | Yes (BLS) | Live |
| 3SF-mini (lean devnets) | All | LMD-GHOST | Same votes, ~8 s happy path | Yes (leanVM) | Devnets |
| PQ Gasper (EIP-8530) | 1/32 of all | LMD-GHOST | FFG | Yes (leanVM) | Draft, depends on leanVM |
| [[Orbit and Validator Set Rotation\|PQ Orbit (EIP-8558)]] | Top-stake core seats + sampled seats, ~256 votes/slot | LMD-GHOST over core votes only | FFG over the core only (sampled seats paid, no safety weight) | No | Draft, devnets |
| Decoupled (EIP-8453, Goldilocks) | ~512 sampled seats (heartbeat) | Goldfish + view-merge + locks | Separate full-set gadget, 2/3 | No (only on finality track) | Draft, after first PQ step |

Sources: [pq.ethereum.org glossary](https://pq.ethereum.org/glossary/), [pq-orbit](https://ethlabs.org/writings/pq-orbit.html), [LambdaClass](https://blog.lambdaclass.com/finality-in-leanconsensus-how-ethlambda-implements-3sf-mini/), [Edgington](https://consensus.ethereum.foundation/blog/upgrading-finality-edition-1). PQ Orbit's EIP-8558 draft uses up to 6,144 core seats and 2,048 sampled seats; it keeps Gasper's coupling but limits how many validators vote, so it is a step toward, not a form of, decoupling.

## ***Where It Is Now***

---

*As of December 19, 2026: decoupled consensus has a draft EIP, a fork-choice spec, incentive specs and an outside attack analysis, but the December 10 consensus call put a simpler post-quantum fork first, so it is now expected as Ethereum's second consensus change of the post-quantum era, not the first.*

- **The reordering (Dec 10, 2026).** On ACDC #193, per the EIPsInsight notes, "PQ-DC was ruled out as a near-term path. The current choice is between PQ-Gasper, which depends on LeanVM, and PQ Orbit"; ACDC #194 on December 22 then picked PQ Orbit as the lead change for Izar, leaving PQ Gasper and decoupled consensus as the options for full attestation later ([plan](https://pq.ethereum.org/plan/)) ([Ethereum Magicians](https://ethereum-magicians.org/t/all-core-devs-consensus-acdc-193-december-10-2026/30538)). The official glossary now says PQ decoupled consensus is "expected to follow the first post-quantum consensus (PQ Gasper or PQ Orbit)" ([pq.ethereum.org](https://pq.ethereum.org/glossary/)). Core developers also agreed to drop non-critical upgrades from Hegotá to speed up quantum-safe consensus ([The Block, Dec 10](https://theblock.co/news/ecosystems/2026-12-10-ethereum-shelves-non-critical-upgrades-race-quantum-safe-consensus-buterin-says-454252)).
- **Why.** Ethlabs' pq-orbit post (Dec 10) gives the timelines: pq-dc has "a hard leanVM dependency", targets H2 2027 and promises "stronger guarantees, faster finality", but is "no longer considered an option as the first step"; pq-orbit has no dependencies and targets Q1 2027 ([Ethlabs](https://ethlabs.org/writings/pq-orbit.html)). A month earlier the same group had called PQ-DC "the desirable end state", and barnabé argued for jumping "straight to the insanely valuable final form of PQ decoupled consensus" ([pqai27 thread, Nov 11 and 18](https://ethereum-magicians.org/t/an-ethlabs-view-on-post-quantum-and-post-ai-timelines-pqai27/30351/1)).
- **Knock-on.** FOCIL specification work on PQ-DC was deferred ([EtherWorld #392, Dec 4](https://etherworld.co/etherworld-weekly-edition-392/)); the EIP-8453 incentive specs sit on the `pq` branch ([#5896](https://github.com/ethereum/consensus-specs/pull/5896)).
- **Roadmap slot.** The EF's September plan named decoupled consensus "the leading headliner candidate" for I* and the post-quantum heartbeat for J*, with quantum resistance across all layers by December 2029 ([EF blog, Sep 7](https://blog.ethereum.org/2026/09/07/protocol-priorities)); Ethlabs reports the EF has since moved the post-quantum target to 2028 ([pqai27](https://ethereum-magicians.org/t/an-ethlabs-view-on-post-quantum-and-post-ai-timelines-pqai27/30351/1)).
- **Finality targets.** Edgington's goal is about 10 s eventually, with decoupling alone a "low single-digit speedup" and several roughly 3× levers (consolidation, batching at origin, Orbit-style rotation, SNARK aggregation, one-round finality, Goldfish) stacked on top ([edition 1](https://consensus.ethereum.foundation/blog/upgrading-finality-edition-1)). Reports on EIP-8453 cite at least a fourfold cut, roughly 16 minutes to 4 ([KuCoin](https://www.kucoin.com/news/flash/ethereum-researchers-propose-eip-8453-to-shorten-finality-time)).
- **Mainnet.** Unchanged: Gasper, 12-second slots, about 16 minutes to finality.

## ***Trade-offs & Open Problems***

---

*Decoupling buys fast slots and a clean place to put post-quantum signatures, at the price of two ledgers, a statistical committee, new attack surface between the layers, and a dependency on aggregation for the finality half.*

- **Two answers to "is it final?".** As with every [[Ebb-and-Flow Protocols and Dynamic Availability|ebb-and-flow]] design, apps choose between the fast available chain and the trailing finalized one. Fast confirmation narrows the gap only when 3/4 of the committee is awake and on time.
- **A sample, not the set.** Heartbeat safety per slot is a probability (see [[#Sampling a Committee From Stake|the table above]]). At 40% adversarial stake even 512 seats are captured a few times a year; the stabilization and finality layers have to absorb that.
- **Secrecy and DoS.** A few hundred members per slot are cheap to attack if they're known in advance. VRF selection hides them until they vote, but the network layer can still leak who they are ([[Validator Network Anonymity]]).
- **Variable committee size.** Seat lottery gives a committee whose size fluctuates (about ±23 around 512 in this note's example), so thresholds use the target plus a margin, which costs some liveness for fast confirmation.
- **Layer interaction is the new attack surface.** The October Goldilocks text allowed finalization hiding under synchrony with at most 1/3 faulty; the fix needs a new gossip duty (forwarding block-carried votes). The first Simplex variant broke confirmations with one bad proposer ([Nethermind](https://github.com/NethermindEth/goldfish-destabilization)). Vitalik's 2025 thread already flagged liveness when the finalized head and heartbeat head disagree ([ethresear.ch 22856](https://ethresear.ch/t/lmd-ghost-with-256-validators-and-a-fast-following-finality-gadget/22856)).
- **Finality still needs the whole set.** Decoupling moves full-set aggregation off the slot but doesn't remove it: economic finality from post-quantum votes still needs leanVM-style aggregation ([EF priorities](https://blog.ethereum.org/2026/09/07/protocol-priorities); [[Post-Quantum Signature Aggregation]]). That is exactly the dependency that moved PQ-DC behind PQ Orbit.
- **Rewards for rare duties.** A 32 ETH validator sits on the heartbeat about once every 2,048 slots; incentives must keep that duty worth doing without large reward variance. Specified for EIP-8453 but not yet public in detail ([#5896](https://github.com/ethereum/consensus-specs/pull/5896)).
- **Two transitions.** If PQ Orbit or PQ Gasper ships first, Ethereum changes consensus twice in a few years, with client and staking-tool churn each time.
- **Unpublished numbers.** No official finality time in seconds has been published for EIP-8453; the EIP body, the committee-selection algorithm and the Goldilocks restart conditions are still open.

## ***Resources***

---

*Start with fradamt's March post for the mechanics, then Edgington's blog for the goal; Nethermind's repo shows how the spec has been attacked.*

**Design posts**
- [LMD GHOST with ~256 validators and a fast-following finality gadget](https://ethresear.ch/t/lmd-ghost-with-256-validators-and-a-fast-following-finality-gadget/22856) (Vitalik Buterin, Aug 1, 2025).
- [Why Ethereum Needs a Dynamically Available Protocol](https://ethresear.ch/t/why-ethereum-needs-a-dynamically-available-protocol/24418) (Luca Zanolini, Mar 17, 2026).
- [Unblocking faster finality with decoupled consensus](https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/24527) (fradamt, Mar 28, 2026).
- [Upgrading Finality 1: Decoupling Consensus](https://consensus.ethereum.foundation/blog/upgrading-finality-edition-1) and [2: What the Ecosystem Told Us](https://consensus.ethereum.foundation/blog/upgrading-finality-edition-2) (Ben Edgington, May and Jul 2026); [EF Protocol Consensus team page](https://consensus.ethereum.foundation/).

**Specs and analysis**
- [EIPs PR #12566: Decoupled Consensus (EIP-8453)](https://github.com/ethereum/EIPs/pull/12566).
- [consensus-specs #5791: Goldilocks fork choice](https://github.com/ethereum/consensus-specs/pull/5791); [#5896: EIP-8453 incentives on `pq`](https://github.com/ethereum/consensus-specs/pull/5896).
- [NethermindEth/goldfish-destabilization](https://github.com/NethermindEth/goldfish-destabilization): simulators, attacks and explainers for both variants.

**Papers**
- [Goldfish: No More Attacks on Ethereum?!](https://arxiv.org/abs/2209.03255v2) (D'Amato, Neu, Tas, Tse).
- [Majorum: Ebb-and-Flow Consensus with Dynamic Quorums](https://arxiv.org/html/2601.03862v1) (Jan 2026).
- [3-Slot-Finality Protocol for Ethereum](https://arxiv.org/html/2411.00558v1).

**Status and alternatives**
- [ACDC #193 notes](https://ethereum-magicians.org/t/all-core-devs-consensus-acdc-193-december-10-2026/30538) (Dec 10, 2026); [pq.ethereum.org glossary](https://pq.ethereum.org/glossary/); [pq-orbit](https://ethlabs.org/writings/pq-orbit.html) (Ethlabs, Dec 10); [pqai27 thread](https://ethereum-magicians.org/t/an-ethlabs-view-on-post-quantum-and-post-ai-timelines-pqai27/30351/1); [EF protocol priorities](https://blog.ethereum.org/2026/09/07/protocol-priorities) (Sep 7).
- [ethlambda: devnet 5 and beyond](https://blog.lambdaclass.com/ethlambda-devnet-5-and-beyond/); [Finality in leanConsensus: 3SF-mini](https://blog.lambdaclass.com/finality-in-leanconsensus-how-ethlambda-implements-3sf-mini/) (LambdaClass).

## ***Related Notes***

---

*The layers this design stacks, and the alternatives it competes with.*

- [[Ebb-and-Flow Protocols and Dynamic Availability]] — the theory: why an available chain plus a finality gadget, Goldfish, Majorum and the sleepy model.
- [[Proof-of-Stake Consensus]] — Gasper, the coupled design this replaces.
- [[Validator Reward Design and Anti-Correlation Penalties]] — today's reward rules, which this redesign is expected to rework.
- [[Reorg-Resilient Fork Choice]] — view-merge and vote expiry, the heartbeat's fork-choice machinery.
- [[Fast Confirmation Rules]] — today's confirmation rule over the full committee.
- [[Post-Quantum Signature Aggregation]] — leanXMSS, leanVM, PQ Gasper and pq-orbit.
- [[Recursive Proof Aggregation]] — the aggregation the finality track still needs.
- [[Weighted and Dynamic Quorums]] — mapping stake to seats.
- [[Orbit and Validator Set Rotation]] — PQ Orbit's slowly rotating core, the alternative to a sampled heartbeat.
- [[Secret Leader Election]] — hiding who acts next, for proposers.
- [[Validator Network Anonymity]] — why small committees need hidden members.
- [[Inactivity Leak Attacks and Partition Safety]] — recovery when finality stalls.
- [[Quick Slots and Slot Deadlines]] — shortening slots inside today's coupled design.
- [[Simplex Consensus]] — the finality protocol in the first variant, and the open question of blaming nodes when it stalls.
- [[One-Round BFT Finality]] — trading fault tolerance for finality speed.
- [[Executable Specifications as Test Oracles]] — running consensus specs to find attacks.
- [[Formal Methods in Practice]] — machine-checked proofs of protocols like this one.
- [[Network Simulation for Protocol Design]] — how the larger per-subnet vote loads are being tested before devnets.
- [[Bribery and Commitment Attacks on Consensus]] — why a bribe's price follows the reward paid per slot, not the size of the committee.
