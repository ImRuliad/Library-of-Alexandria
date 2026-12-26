---
aliases:
  - ePBS
  - Enshrined PBS
  - EIP-7732
  - Proposer-Builder Separation
  - PBS
  - Payload Timeliness Committee
  - PTC
tags:
  - distributed-systems
  - frontier
  - consensus
  - blockchain
  - mev
  - fork-choice
status: complete
sources:
  - https://eips.ethereum.org/EIPS/eip-7732
  - https://ethereum.github.io/consensus-specs/specs/gloas/beacon-chain
  - https://rig.ethereum.org/post/eip-7732-enshrined-proposer-builder-separation
  - https://ethereum.org/roadmap/glamsterdam/
  - https://ethresear.ch/t/epbs-distilled/25800
  - https://ethresear.ch/t/two-slot-proposer-builder-separation/10980
  - https://ethresear.ch/t/why-enshrine-proposer-builder-separation-a-viable-path-to-epbs/15710
  - https://ethresear.ch/t/payload-timeliness-committee-ptc-an-epbs-design/16054
  - https://ethresear.ch/t/execution-tickets/17944
  - https://ethresear.ch/t/minimal-epbs-beacon-chain-changes/18653
  - https://ethresear.ch/t/dynamic-penalties-for-epbs/23472
  - https://ethresear.ch/t/future-proofing-preconfirmations/22618
  - https://arxiv.org/html/2509.24849
  - https://arxiv.org/abs/2601.12989
  - https://arxiv.org/abs/2506.18189
  - https://collective.flashbots.net/t/trustless-payments-and-relays/5761
  - https://paragraph.com/@barnab%C3%A9/gDzCJKmCp0fA7IEonJoq
  - https://etherworld.co/eip-7732-epbs-selected-as-glamsterdam-headliner
  - https://etherworld.co/ethereum-protocol-update-acde-251/
  - https://thedefiant.io/news/blockchains/ethereum-s-glamsterdam-goes-live-on-final-testnet
  - https://thedefiant.io/news/blockchains/ethereum-targets-jan-26-for-glamsterdam-mainnet-upgrade
  - https://blog.ethereum.org/2026/02/18/protocol-priorities-update-2026
  - https://relay-docs.ultrasound.money/epbs/post-epbs/
  - https://research.lido.fi/t/ethereum-mev-extraction-and-rewards-part-2-revisiting-stance-in-light-of-epbs/11818
  - https://blog.stake.fish/mev-boost-relays-2026/
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Proposers, Builders and MEV|Proposers, Builders and MEV]]
    - [[#MEV-Boost and the Relay|MEV-Boost and the Relay]]
    - [[#The Fair-Exchange Problem|The Fair-Exchange Problem]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Slot, Step by Step|The Slot, Step by Step]]
    - [[#Builders as a New Staked Role|Builders as a New Staked Role]]
    - [[#Trustless Payment and the 60% Rule|Trustless Payment and the 60% Rule]]
    - [[#The Payload Timeliness Committee|The Payload Timeliness Committee]]
    - [[#Fork Choice With Empty and Full Blocks|Fork Choice With Empty and Full Blocks]]
    - [[#Deferred Execution and the Longer Window|Deferred Execution and the Longer Window]]
    - [[#The Free Option Problem|The Free Option Problem]]
    - [[#What Happens to Relays|What Happens to Relays]]
    - [[#What Happens to Preconfirmations|What Happens to Preconfirmations]]
    - [[#Beyond ePBS, APS and Execution Tickets|Beyond ePBS, APS and Execution Tickets]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Ethereum validators already sell the right to fill their blocks to specialist **builders**, but they do it through trusted off-protocol middlemen called **relays**. Enshrined PBS (EIP-7732, the headliner of the Glamsterdam upgrade) moves that sale into the protocol: the proposer commits to a builder's signed bid, the builder reveals the payload later, and a 512-member committee votes on whether it arrived on time. It also spreads block work across the slot, which is what lets Ethereum raise blob and gas limits.*

- **The split:** the beacon block no longer carries transactions. It carries a `SignedExecutionPayloadBid`: the builder's commitment to a block hash and a value paid to the proposer. The builder publishes the actual payload by the middle of the slot ([EIP-7732](https://eips.ethereum.org/EIPS/eip-7732)).
- **Trustless payment:** builders are a new staked role (minimum 1 ETH) in their own registry. The bid is taken from the builder's balance if the payload lands, or if the beacon block won at least 60% of the slot's attestation weight even when the builder never reveals ([EIP-7732](https://eips.ethereum.org/EIPS/eip-7732)).
- **Payload Timeliness Committee (PTC):** 512 validators per slot vote at 75% of the slot on whether the payload and its blob data appeared on time; the next slot's fork choice uses those votes to decide between the "full" and "empty" versions of the block ([EIP-7732](https://eips.ethereum.org/EIPS/eip-7732)).
- **Why it matters for scaling:** ethereum.org says ePBS widens the propagation window from 2 seconds to about 9 seconds, because attesters no longer have to download and execute the block before voting ([ethereum.org](https://ethereum.org/roadmap/glamsterdam/)).
- **The catch:** builders gain a short **free option** to withhold a block once prices move, which Flashbots researchers estimate is profitable in about 0.82% of blocks on average and several percent on volatile days ([Mazorra et al.](https://arxiv.org/html/2509.24849)); and most observers expect relays to survive anyway ([Neuder, Aug 2026](https://ethresear.ch/t/epbs-distilled/25800); [Flashbots, Jun 2026](https://collective.flashbots.net/t/trustless-payments-and-relays/5761)).
- **As of December 19, 2026:** live on Sepolia since Oct 6 and on Hoodi since Dec 15, where missed slots rose and participation fell from 93.5% to about 84% at the fork ([ethereum.org](https://ethereum.org/roadmap/glamsterdam/); [The Defiant](https://thedefiant.io/news/blockchains/ethereum-s-glamsterdam-goes-live-on-final-testnet)). EtherWorld reports developers confirmed mainnet for Jan 26, 2027 on the Dec 17 execution-layer call ([EtherWorld](https://etherworld.co/ethereum-protocol-update-acde-251/)).

## ***The Problem***

---

*Whoever builds a block can earn a lot from ordering it, and building well takes capital, data and speed that ordinary validators don't have. So validators sell the job, and today the sale depends on a few trusted relays sitting outside the protocol. ePBS is Ethereum's attempt to make that sale safe for both sides without a middleman.*

In [[Proof-of-Stake Consensus]], a validator picked for a slot proposes the block. The order of transactions in that block is worth money (see [[Fair Ordering]]): arbitrage between exchanges, liquidations, sandwich trades. Capturing it well needs order flow, fast infrastructure and constant tuning, so a solo staker can't compete with a professional. If proposing well required that, staking would centralize into whoever builds best.

**Proposer-builder separation (PBS)** splits the two jobs: builders compete to produce the most valuable block and bid for the right to have it proposed; proposers just pick the highest bid. Since the Merge this runs off-protocol through MEV-Boost, which Neuder and Drake counted at about 90% of blocks in May 2023, with six relays run by five entities handling about 99% of those ([ethresear.ch](https://ethresear.ch/t/why-enshrine-proposer-builder-separation-a-viable-path-to-epbs/15710)). Neuder still describes MEV-Boost as how "about 90% of Ethereum blocks are built today" in August 2026 ([ePBS, distilled](https://ethresear.ch/t/epbs-distilled/25800)).

That arrangement has four problems the ePBS literature keeps coming back to ([Neuder and Drake, 2023](https://ethresear.ch/t/why-enshrine-proposer-builder-separation-a-viable-path-to-epbs/15710)):

| Problem | What it looks like |
|---|---|
| **Trust** | Proposers must trust the relay to pay and to release the block; builders must trust it not to steal their transactions |
| **Censorship** | Relays are a small set of companies; some were pressured to filter OFAC-sanctioned transactions |
| **Brittleness** | The external-block path isn't covered by spec tests; the "Low-Carb Crusader" unbundling exploit (over $20M) hit a relay bug, and the relay fix destabilized consensus, with reorgs up about 5x |
| **Funding** | Relays cost roughly $20k to $100k a year each to run, before engineering, with no revenue model |

There is a second, less visible problem: **time**. Today the whole block, transactions and blobs included, must reach every attester and be executed before the attestation deadline 4 seconds into the slot ([ePBS, distilled](https://ethresear.ch/t/epbs-distilled/25800)). That deadline caps how big blocks and blob counts can get (see [[Data Availability Sampling]]).

## ***Foundations***

---

*Three ideas carry the rest of the note: what a builder does and why it pays, what a relay does in MEV-Boost, and why selling a block between two parties who don't trust each other is a fair-exchange problem.*

### Proposers, Builders and MEV

- **Slot and proposer.** Ethereum time is cut into 12-second slots; one validator per slot is chosen, weighted by stake, to propose ([[Proof-of-Stake Consensus]]). Other validators **attest**, voting for the block they see as the head.
- **MEV.** Maximal extractable value is the profit available from choosing which transactions go in and in what order ([[Fair Ordering]]). Most of it is concentrated in a few slots: in the first half of 2026 the top 1% of slots held about 41% of MEV and the top 0.1% about 25% ([ePBS, distilled](https://ethresear.ch/t/epbs-distilled/25800)).
- **Builder.** A specialist that assembles a block (execution payload) from public and [[Private Order Flow and Protected Transactions|private order flow]] and bids to the proposer for inclusion.
- **Execution payload vs beacon block.** The beacon block is the consensus wrapper (votes, slashings, deposits); the execution payload is the list of transactions and their resulting state. Before ePBS the payload sits inside the beacon block.

### MEV-Boost and the Relay

In MEV-Boost the proposer never sees the builder's transactions before committing:

1. Builders send full blocks to a **relay**, which simulates them and keeps the best bid.
2. The proposer asks the relay for the best header and signs it **blind**.
3. The relay, now holding the proposer's signature, publishes the full block.

The relay is a trusted escrow: the proposer trusts it to publish the block and to have checked the payment; the builder trusts it not to leak or reuse its transactions.

### The Fair-Exchange Problem

Selling a block is a **fair exchange**: the proposer gives a signature (commitment), the builder gives a block and a payment. Fair exchange is impossible without a trusted third party, the result preconfirmation research also leans on ([[Based Preconfirmations and Proposer Lookahead#Trade-offs & Open Problems|Based Preconfirmations]]). ePBS makes **the protocol itself** the third party: the builder's stake guarantees payment, and the validator set, through the PTC and fork choice, guarantees the builder's block isn't replaced. EIP-7732's motivation states the goal directly: an honest proposer is paid whatever the builder does, and an honest builder's payload becomes canonical whatever the proposer does ([EIP-7732](https://eips.ethereum.org/EIPS/eip-7732)).

## ***How We Got Here***

---

*Enshrined PBS is older than MEV-Boost. The two-slot design came in 2021, the relay-based stopgap shipped with the Merge in 2022, and the 2023 committee idea turned ePBS into something small enough to implement. It took until August 2025 to win a fork and until late 2026 to reach testnets.*

```mermaid
timeline
    title From two-slot PBS to Glamsterdam
    2021 : Two-slot PBS (Buterin, Oct)
    2022 : MEV-Boost ships with the Merge (Sep)
    2023 : Why enshrine PBS (Neuder, Drake, May)
         : Payload Timeliness Committee design (Jul)
         : Execution tickets (Dec)
    2024 : Minimal ePBS beacon changes (Feb)
         : Slot vs block auction pictures (Apr)
         : EIP-7732 created (Jun 28)
    2025 : Free option paper (Sep)
         : Selected as Glamsterdam CL headliner (Aug)
         : Dynamic penalties proposal (Nov)
    2026 : Trustless payments and relays (Jun)
         : ePBS distilled (Aug)
         : Sepolia (Oct 6), Hoodi (Dec 15)
         : Mainnet set for Jan 26, 2027
```

- **Oct 10, 2021.** Buterin's *two-slot PBS*: a beacon block commits to the winning builder's header in one slot, and the builder releases the body with attestations in the next; "The builder has a period of ~5.33-8 seconds during which to publish" ([ethresear.ch](https://ethresear.ch/t/two-slot-proposer-builder-separation/10980)).
- **Sep 2022.** The Merge ships without in-protocol PBS; MEV-Boost with relays becomes the de facto market (see [[#MEV-Boost and the Relay|MEV-Boost]]).
- **May 25, 2023.** Neuder and Drake, *Why enshrine PBS?*: the case against relays (trust, censorship, brittleness, funding), six properties an ePBS should have, and optimistic relaying as an interim step ([ethresear.ch](https://ethresear.ch/t/why-enshrine-proposer-builder-separation-a-viable-path-to-epbs/15710)).
- **Jul 6, 2023.** Neuder and D'Amato, crediting Potuz, propose the **Payload Timeliness Committee**: a slice of each slot's attesters votes only on whether the payload was released on time. The builder "is never given a proposer boost or explicit LMD-GHOST weight," and gets *same-slot* payload safety rather than full safety ([ethresear.ch](https://ethresear.ch/t/payload-timeliness-committee-ptc-an-epbs-design/16054)).
- **Dec 23, 2023.** Drake and Neuder's **execution tickets**: sell the right to propose execution blocks directly, separately from beacon proposing ([ethresear.ch](https://ethresear.ch/t/execution-tickets/17944)).
- **Feb 12, 2024.** Terence Tsao's *Minimal ePBS*: the beacon block carries only the builder's signed header and bid, "This differs from today, where a beacon block includes a full execution payload" ([ethresear.ch](https://ethresear.ch/t/minimal-epbs-beacon-chain-changes/18653)).
- **Apr 23, 2024.** Barnabé Monnot maps block-auction ePBS, slot-auction ePBS and execution auctions, and stresses relays don't become obsolete ([Paragraph](https://paragraph.com/@barnab%C3%A9/gDzCJKmCp0fA7IEonJoq)).
- **Jun 28, 2024.** EIP-7732 is created by D'Amato, Flaig, Monnot, Neuder, Potuz, Traglia and Tsao ([EIP-7732](https://eips.ethereum.org/EIPS/eip-7732); [RIG](https://rig.ethereum.org/post/eip-7732-enshrined-proposer-builder-separation)).
- **Aug 2025.** On All Core Devs Consensus #162, ePBS is picked as Glamsterdam's consensus-layer headliner (Scheduled for Inclusion), with [[Fair Ordering|FOCIL]] left as Considered; developers cited its "maturity and independent implementability" ([EtherWorld, Aug 11, 2025](https://etherworld.co/eip-7732-epbs-selected-as-glamsterdam-headliner)).
- **Sep 2025 to Jan 2026.** Mazorra, Öz, Schlegel and Wu quantify the builder's **free option** ([arXiv 2509.24849](https://arxiv.org/html/2509.24849)); Schlegel and Mazorra propose **dynamic penalties** for withheld payloads (Nov 19, 2025) ([ethresear.ch](https://ethresear.ch/t/dynamic-penalties-for-epbs/23472)); Wang et al. simulate ePBS under MEV and find profit concentration rising sharply (Jan 2026) ([arXiv 2601.12989](https://arxiv.org/abs/2601.12989)).
- **2026.** Flashbots researchers predict relays survive (Jun 8) ([Flashbots Collective](https://collective.flashbots.net/t/trustless-payments-and-relays/5761)); Neuder publishes six conjectures on the post-ePBS market (Aug 24) ([ethresear.ch](https://ethresear.ch/t/epbs-distilled/25800)). Glamsterdam goes live on Sepolia on Oct 6 and on Hoodi on Dec 15 after an October postponement ([ethereum.org](https://ethereum.org/roadmap/glamsterdam/); [The Defiant](https://thedefiant.io/news/blockchains/ethereum-s-glamsterdam-goes-live-on-final-testnet)).

## ***How It Works***

---

*Follow one slot: the proposer commits to a bid, attesters vote on a small beacon block, the builder reveals, the PTC checks timeliness, and the next slot executes. Then look at the parts that make it trustless (staked builders, the 60% payment rule, fork choice with full and empty blocks) and the parts that didn't go away (the free option, relays, preconfirmations).*

### The Slot, Step by Step

Deadlines are fixed in basis points of the 12-second slot ([EIP-7732](https://eips.ethereum.org/EIPS/eip-7732)):

| Time | Deadline (bps) | Who | What |
|---|---|---|---|
| before t=0 | — | Builders | Send signed bids to the proposer (directly, or over the `execution_payload_bid` gossip topic) |
| t=0 | — | Proposer | Publishes a beacon block containing one `SignedExecutionPayloadBid` and no transactions |
| t=3 s | 2500 (25%) | Attesters | Vote for the beacon block; they only check consensus data, not the payload |
| t=6 s | 5000 (50%) | Builder | `PAYLOAD_DUE_BPS`: the `SignedExecutionPayloadEnvelope` (transactions) must be out; builder also sends blob data columns |
| t=9 s | 7500 (75%) | PTC (512) | Vote whether the payload was seen by t=6 and whether blob data is available |
| t=12 s to t=15 s | next slot | Next proposer and attesters | Execute and validate the payload; build on "full" or "empty" |

```mermaid
sequenceDiagram
    participant B as Builder
    participant P as Proposer (slot N)
    participant A as Attesters
    participant C as PTC (512)
    participant N as Proposer (slot N+1)
    B->>P: Signed bid (block hash, value)
    Note over P: t=0
    P->>A: Beacon block with bid, no transactions
    Note over A: t=3, vote on beacon block
    A-->>B: Attestations visible on gossip
    B->>C: Payload envelope + blob columns (by t=6)
    Note over C: t=9, vote payload_present, blob_data_available
    C->>N: Payload attestations
    Note over N: t=12, executes payload, builds on FULL or EMPTY
```

The builder waits between t=3 and t=6 to see how many attestations the beacon block got before deciding to reveal; Neuder notes this "forces them to shoulder more risk of payloads being published without becoming canonical" ([ePBS, distilled](https://ethresear.ch/t/epbs-distilled/25800)).

### Builders as a New Staked Role

- **Registry.** Builders are not validators. They have their own registry, are "not subject to validator churn," and never attest or propose. A builder joins or tops up through an execution-layer deposit contract (request type `0x03`) and exits through an exit contract (`0x04`); withdrawal credentials use the prefix `0xB0` ([EIP-7732](https://eips.ethereum.org/EIPS/eip-7732)).
- **Stake.** As little as 1 ETH. A bid is accepted only if the builder's balance covers the minimum deposit plus every pending payment and withdrawal plus the new bid.
- **Exit.** Only when the builder has no pending payments or withdrawals; `MIN_BUILDER_WITHDRAWABILITY_DELAY` is 64 epochs (about 6.8 hours).
- **Self-building.** A proposer who builds its own block uses the special index `BUILDER_INDEX_SELF_BUILD` and a bid of zero, so solo stakers need no builder stake ([EIP-7732](https://eips.ethereum.org/EIPS/eip-7732)).

### Trustless Payment and the 60% Rule

When the beacon block is processed, the bid becomes a `BuilderPendingPayment`. It turns into a real withdrawal to the proposer in either of two cases ([EIP-7732](https://eips.ethereum.org/EIPS/eip-7732)):

$$
\text{pay}(v) =
\begin{cases}
v & \text{if the payload is included on-chain, or } W_{\text{same-slot}} \ge 0.6 \cdot W_{\text{slot}} \\
0 & \text{otherwise}
\end{cases}
$$

*In plain English:* the builder pays the bid $v$ if its block made it in. If it didn't, the builder still pays when the beacon block it was committed to collected at least 60% of the slot's possible attestation weight in that slot, because then the beacon block was safe and the builder had no good reason to hold back. A proposer that gets slashed loses its pending payments.

**Worked example (12-second slot, bid 0.05 ETH):**

| Case | Same-slot attestation weight | Payload revealed? | Builder pays | Why |
|---|---|---|---|---|
| 1 | 92% | Yes, at t=5.1 s, PTC 480 of 512 yes | 0.05 ETH | Payload included |
| 2 | 92% | No (builder withholds) | 0.05 ETH | Beacon block was safe; withholding is the builder's choice |
| 3 | 41% (proposer was late, block arrived at t=2.8 s) | No | 0 | Builder could reasonably fear a reorg; "honestly refuse" |

Case 3 is the honest-refusal path Neuder describes: "a builder can honestly refuse to publish a payload when the beacon block's attestation weight is weak" ([ePBS, distilled](https://ethresear.ch/t/epbs-distilled/25800)). Case 2 is where the [[#The Free Option Problem|free option]] lives.

**Trusted payments remain.** A bid can also carry an `execution_payment`, an ordinary transfer inside the payload, exactly like MEV-Boost today. Bids on the public gossip topic must not use it ([EIP-7732](https://eips.ethereum.org/EIPS/eip-7732)). Neuder conjectures builders will "strongly prefer" trusted payments, because trustless ones lock capital in the consensus layer, and that proposers will accept them, since "Either you trust the builder, or you don't" ([ePBS, distilled](https://ethresear.ch/t/epbs-distilled/25800)).

### The Payload Timeliness Committee

- **Size and selection.** `PTC_SIZE` is 512, sampled by effective balance from the slot's beacon committees, the same weighted sampling used to pick proposers. A full attestation committee is around 30,000 ([EIP-7732](https://eips.ethereum.org/EIPS/eip-7732); [ePBS, distilled](https://ethresear.ch/t/epbs-distilled/25800)).
- **Vote.** Each member sends a `PayloadAttestationMessage` with two bits: `payload_present` (envelope seen before t=6) and `blob_data_available`. Members don't execute the payload.
- **Threshold.** Both bits count as timely only with more than `PTC_SIZE // 2` = 256 votes.
- **Carried on-chain.** The next block includes up to 4 aggregated payload attestations for the previous slot.
- **Security.** The EIP estimates an attacker with 35% of stake would wait an expected 205,000 years to control a PTC majority. PTC members who vote both ways go unpunished; raising the threshold to 2/3 or adding slashing was considered and left out for simplicity ([EIP-7732](https://eips.ethereum.org/EIPS/eip-7732)).

*Worked example:* in slot $N$ the builder reveals at t=5.8 s. Because of a slow link to one region, 301 of 512 PTC members saw it before t=6 and 289 saw all blob columns by t=9. Both exceed 256, so slot $N$'s **FULL** version is timely. Had only 250 seen the blobs, the data check would fail and fork choice would lean to **EMPTY** unless the slot $N+1$ proposer, holding the payload and having verified it, builds on FULL.

### Fork Choice With Empty and Full Blocks

Fork-choice nodes become pairs $(\text{root}, \text{status})$, status $\in \{\textsf{PENDING}, \textsf{EMPTY}, \textsf{FULL}\}$. A pending beacon block always has an EMPTY child and gets a FULL child only once the node has received and verified the payload ([EIP-7732](https://eips.ethereum.org/EIPS/eip-7732)).

```mermaid
stateDiagram-v2
    [*] --> PENDING: beacon block with bid
    PENDING --> EMPTY: always available
    PENDING --> FULL: payload received and verified locally
    FULL --> Canonical: PTC timely (both bits) or next proposer builds on it
    EMPTY --> Canonical: otherwise
```

- Which child wins is decided by a **tiebreaker, not attestation weight**: FULL is preferred if the payload verified and either the PTC met both thresholds or the proposer-boosted next block builds on it.
- Attestations reuse their old, unused `index` field to say whether they see the parent's payload (0 = empty or current block, 1 = full); an attestation saying 1 is ignored until the voter has the payload.
- Blob data-availability checks move from `on_block` to `on_execution_payload_envelope`, so a beacon block can be accepted before its blobs arrive.
- **Builder safety.** The builder can't be unbundled in the same slot. A colluding group controlling consecutive proposers and over 20% of stake can still reorg a builder's payload and make it pay ([EIP-7732](https://eips.ethereum.org/EIPS/eip-7732)).

### Deferred Execution and the Longer Window

The payload envelope doesn't commit to a post-state root and doesn't change the beacon state. Its effects settle in the **next** block: that block supplies the previous payload's execution requests (deposits, withdrawals, consolidations, builder requests), which are checked against the root committed in the bid, the builder payment is settled, and an availability bit is set. If the parent payload is missing, that list must be empty. Withdrawals are the exception: they are deducted immediately and the next payload must honour them, so total supply can't drift between parent and child ([EIP-7732](https://eips.ethereum.org/EIPS/eip-7732)).

What this buys is time on the critical path:

| | Before ePBS | With ePBS |
|---|---|---|
| Attesters must have | Full block, blobs, executed | Beacon block only |
| Attestation deadline | t=4 s | t=3 s |
| Payload must arrive | Before t=4 s, with execution done | By t=6 s (PTC), blobs judged at t=9 s |
| Execution deadline | t=4 s | Next slot's attestation deadline, about t=15 s |
| Propagation window (ethereum.org) | 2 s | about 9 s |

Sources: [EIP-7732](https://eips.ethereum.org/EIPS/eip-7732), [ePBS, distilled](https://ethresear.ch/t/epbs-distilled/25800), [ethereum.org](https://ethereum.org/roadmap/glamsterdam/). The EIP puts it as the next proposer getting half a slot to validate, and attesters about three quarters of a slot. My reading of the 2 s and 9 s figures: today a block has to spread in roughly the first 2 s so attesters can still execute it before t=4; under ePBS payload and blob data can keep propagating until the PTC's t=9 judgement. That extra room is what the Ethereum Foundation ties to further blob increases (see [[Data Availability Sampling]]).

### The Free Option Problem

Once the proposer has committed to a bid, the builder holds a short option: reveal if the block is still profitable, withhold if the market moved against it. If the beacon block is strong, the bid is owed either way (case 2 above), so the bid is a sunk cost and withholding carries no extra penalty ([Mazorra et al.](https://arxiv.org/html/2509.24849); [EIP-7732](https://eips.ethereum.org/EIPS/eip-7732)).

$$
\text{withhold} \iff \Pi_{\text{reveal}}(t) < \Pi_{\text{withhold}} \quad\text{with } v \text{ paid in both}
$$

*In plain English:* the builder compares what its block is worth at reveal time with what an empty slot is worth; the bid doesn't enter the decision because it's paid regardless.

*Illustrative example:* a builder's block contains a DEX trade worth +2 ETH at the slot-start price, and it bid 0.3 ETH. By t=5 s the exchange price has moved so the same trade would lose 1.5 ETH. Revealing nets $-1.5$; withholding nets $0$ (the 0.3 ETH is owed in both cases), so it withholds and the slot is empty.

What the Flashbots paper found, using an earlier spec's timing (payload by t=4, blobs by t=10, about an 8-second usable window) ([arXiv 2509.24849](https://arxiv.org/html/2509.24849)):

- Exercise is profitable in about **0.82%** of blocks on average, about **0.3%** once MEV carried over from an empty slot is accounted for, and spikes to several percent (about 6% in the abstract) on volatile days.
- It depends heavily on the builder: one builder heavy in exchange-to-DEX arbitrage would exercise in 23.44% of its blocks, others under 1%.
- Shortening the window to 6 s cuts exercise by over a third; a static penalty of 0.075 ETH cuts it by about 75%; a dynamic penalty averages 0.096% exercise with about 0.104 ETH average penalty.

EIP-7732 lists the free option under security considerations and mentions variable penalties as a proposed mitigation ([EIP-7732](https://eips.ethereum.org/EIPS/eip-7732)); the dynamic penalty proposal (8 ETH cap, about 0.03 ETH mean penalty in backtests) is not in the EIP's specification ([ethresear.ch](https://ethresear.ch/t/dynamic-penalties-for-epbs/23472)). Neuder calls the free option his "main issue" with ePBS and says client teams plan circuit breakers and deny-lists for builders who withhold ([ePBS, distilled](https://ethresear.ch/t/epbs-distilled/25800)).

### What Happens to Relays

ePBS removes the *need* for relays, not relays themselves. The two 2026 analyses agree on the direction:

- **Neuder (Aug 2026):** relays will register as in-protocol builders, and "the vertical integration of builders and relays... is probably the inevitable endgame"; peer-to-peer bids "will not be relevant" because bids are latency-sensitive and gossip allows one bid per builder per slot; builders will authenticate bid requests, which could turn today's open auction into a sealed one ([ePBS, distilled](https://ethresear.ch/t/epbs-distilled/25800)). Commenters pushed back: p2p bids may be a useful floor for proposers who don't connect directly.
- **Flashbots (Jun 2026):** "we dare to predict that relays will remain to exist in some shape or form post Glamsterdam," for uncollateralized or under-collateralized bids, extra services and block merging; a second-price relay alongside the first-price in-protocol channel would unravel ([Flashbots Collective](https://collective.flashbots.net/t/trustless-payments-and-relays/5761); [[Blockspace Auctions and Builder Markets#What a Sealed In-Protocol Channel Does|worked example]]). Block merging has been live since September 2026 ([[Blockspace Auctions and Builder Markets#Block Merging and Multi-Party Blocks|details]]).
- **Concentration.** Wang et al.'s simulation has the Gini coefficient of profits rising from 0.17 without ePBS to 0.84 with it, with 95.4% of block value going to proposers and a few efficient builders capturing most of the rest ([arXiv 2601.12989](https://arxiv.org/abs/2601.12989)). This is a model, not a measurement.

### What Happens to Preconfirmations

Proposer preconfirmations assume the proposer decides what goes in its block. Under ePBS it doesn't: "the beacon proposer cannot safely issue preconfirmations, as the builder who ultimately wins the auction has no obligation to honor them," unless auctions are mandatory and builders are staked and slashable for ignoring proposer constraints ([Stouka and McMenamin](https://ethresear.ch/t/future-proofing-preconfirmations/22618)). Builder-issued, conditional preconfs (mev-commit) fit the new world better. Details in [[Based Preconfirmations and Proposer Lookahead#What a Preconfirmation Promises|Based Preconfirmations and Proposer Lookahead]].

### Beyond ePBS, APS and Execution Tickets

EIP-7732 is a **block auction**: the proposer still picks the builder, just in protocol. The longer research path separates who attests from who earns MEV entirely. [[Execution Tickets and Attester-Proposer Separation]] covers the designs, the economics and the objections; in short:

- **Attester-proposer separation (APS).** Drake's name for the general idea; the execution-tickets post says it was first presented under that name ([ethresear.ch](https://ethresear.ch/t/execution-tickets/17944)).
- **Execution tickets.** The protocol sells one-time tickets; a lottery picks a ticket holder to propose the execution block, while a validator still proposes the beacon block with an inclusion list. The ticket price is burned. The authors call tickets "orthogonal to PBS" ([ethresear.ch](https://ethresear.ch/t/execution-tickets/17944)).
- **Execution auctions.** Sell execution rights 32 slots ahead, which Monnot argues helps with long-lived preconfirmations ([Paragraph](https://paragraph.com/@barnab%C3%A9/gDzCJKmCp0fA7IEonJoq)).
- **Tension with preconfs.** APS forces a choice "between a property known as *multi-slot MEV prevention* and *compatibility with preconfirmations*" ([Future-proofing](https://ethresear.ch/t/future-proofing-preconfirmations/22618)).

- **The main objection.** Selling early favours whoever is strongest on average, who then resells at a markup ([[Execution Tickets and Attester-Proposer Separation#Why Selling Early Concentrates the Market|worked example]]).

I found no scheduled EIP for APS or execution tickets as of December 2026; the Ethereum Foundation's 2026 priorities don't mention them ([EF, Feb 2026](https://blog.ethereum.org/2026/02/18/protocol-priorities-update-2026)). FOCIL, which EIP-7732 says it is "fully compatible" with, was due to be the next block-production change in Hegotá but was declined on December 10, 2026 (see [[Fair Ordering#Where It Is Now|Fair Ordering]]).

## ***Where It Is Now***

---

*As of December 19, 2026, ePBS is weeks from mainnet: the spec is in Last Call, both public testnets have forked, and the mainnet date is set. The open questions are economic (free option, relays, concentration), not whether it ships.*

- **Spec.** EIP-7732 is Standards Track: Core, in **Last Call** with a deadline of Nov 1, 2026 ([EIP-7732](https://eips.ethereum.org/EIPS/eip-7732)). The consensus-spec fork is named **Gloas** ([consensus-specs](https://ethereum.github.io/consensus-specs/specs/gloas/beacon-chain)); the Glamsterdam meta-EIP is EIP-7773.
- **Glamsterdam.** ePBS ships with block-level access lists (EIP-7928), new gas costs for state creation and access, and other changes ([ethereum.org](https://ethereum.org/roadmap/glamsterdam/)).
- **[[Testnet Lifecycle and Shadow Forks|Testnets]].** Live on Sepolia since **Oct 6, 2026** ([ethereum.org](https://ethereum.org/roadmap/glamsterdam/)). Hoodi was postponed in October to study a gas change, then forked on **Dec 15** at epoch 143,616 and finalized, but with 13 missed slots in each of the first two epochs (1 the epoch before) and stake-weighted participation down from 93.5% to 83.7% and 84.3% ([The Defiant](https://thedefiant.io/news/blockchains/ethereum-s-glamsterdam-goes-live-on-final-testnet)). I found no public explanation of the missed slots.
- **Mainnet.** Developers first set Jan 26, 2027 as a target on Dec 3 ([The Defiant, Dec 3](https://thedefiant.io/news/blockchains/ethereum-targets-jan-26-for-glamsterdam-mainnet-upgrade)); EtherWorld reports it "confirmed" on All Core Devs Execution #251 on Dec 17 ([EtherWorld](https://etherworld.co/ethereum-protocol-update-acde-251/)). ethereum.org (site updated Dec 17) still says "Date not yet confirmed," and I found no mainnet epoch.
- **Penalties.** No penalty for withheld payloads beyond the bid is in the spec; client-side circuit breakers and builder deny-lists are the planned defence ([ePBS, distilled](https://ethresear.ch/t/epbs-distilled/25800)).
- **Market.** Relays have begun to publish plans. Ultra Sound's docs offer builders three ways to bid through it after the fork and prefer an open auction among authenticated builders, with a sealed second-price auction as the backup ([Ultra Sound](https://relay-docs.ultrasound.money/epbs/post-epbs/)). A Titan representative said in September that it isn't planning a direct builder endpoint and expects relays to register as builders ([Lido forum](https://research.lido.fi/t/ethereum-mev-extraction-and-rewards-part-2-revisiting-stance-in-light-of-epbs/11818)). See [[Blockspace Auctions and Builder Markets]].
- **Staking pools** need changes to monitor builders trustlessly ([ethereum.org](https://ethereum.org/roadmap/glamsterdam/)).

## ***Trade-offs & Open Problems***

---

*ePBS trades one trusted party for protocol complexity, and it removes the relay's job without removing the relay's business. Its biggest gains are on the timing side; its biggest open question is whether builders and proposers will actually use the trustless path.*

| Choice | Buys | Costs |
|---|---|---|
| Bid in beacon block, payload later | Smaller critical-path block; about 9 s propagation window; execution spread over the slot | Builder holds a free option; empty slots when it is used |
| Staked builders, 60% payment rule | Proposer paid without trusting anyone | Capital locked in the consensus layer; builders may prefer trusted payments |
| Small PTC (512) | Cheap timeliness vote | No penalty for equivocation; partition attacks with a malicious PTC member possible |
| Tiebreaker instead of weight for FULL/EMPTY | Simpler fork choice, one post-state per block | Requests settle a slot late; new and complex fork-choice code paths |
| Gossip bid path | Permissionless floor for any builder | Neuder expects it unused; direct connections favour big builders |
| Keep trusted `execution_payment` | Builders can bid above their stake | Relays and reputation survive; the trust problem is optional, not gone |

- **Free option.** Penalties deter withholding but raise the bar for new builders; a shorter window reduces it but eats into the execution and blob time ePBS was meant to create ([arXiv 2509.24849](https://arxiv.org/html/2509.24849)). Shorter slots would shrink it too: with the same bps at 10 s the payload deadline is 5 s ([[Quick Slots and Slot Deadlines]]).
- **Honest refusal vs abuse.** Builders have legitimate reasons to withhold (a weak beacon block), so circuit breakers that punish withholding can punish the wrong thing ([ePBS, distilled](https://ethresear.ch/t/epbs-distilled/25800)).
- **Auction format.** Authenticated, direct bids may make the auction sealed; open auctions leak information to rivals, sealed ones favour builders with private order flow ([Flashbots Collective](https://collective.flashbots.net/t/trustless-payments-and-relays/5761)). The theory is in [[Blockspace Auctions and Builder Markets#What a Sealed In-Protocol Channel Does|Blockspace Auctions and Builder Markets]].
- **Concentration.** Builder concentration is already high: one builder, Titan, made 52.4% of MEV-Boost blocks in October 2026 ([stake.fish](https://blog.stake.fish/mev-boost-relays-2026/); see [[Blockspace Auctions and Builder Markets]] for why); simulations suggest ePBS raises profit inequality ([arXiv 2601.12989](https://arxiv.org/abs/2601.12989)).
- **Censorship.** ePBS doesn't stop a builder from leaving transactions out; that is FOCIL's job ([[Fair Ordering]]).
- **Preconfirmations.** Proposer preconfs need builders bound to proposer constraints, which EIP-7732 doesn't provide ([[Based Preconfirmations and Proposer Lookahead]]).
- **Formal treatment.** Neuder asks for "a more formal theoretical treatment" of the payment and fork-choice guarantees ([ePBS, distilled](https://ethresear.ch/t/epbs-distilled/25800)).

## ***Resources***

---

*Read the EIP for the mechanism, Neuder's "ePBS, distilled" for the market view, the PTC post for why the design looks the way it does, and the free option paper for the main known weakness.*

**Specs**
- [EIP-7732: Enshrined Proposer-Builder Separation](https://eips.ethereum.org/EIPS/eip-7732) — D'Amato, Flaig, Monnot, Neuder, Potuz, Traglia, Tsao; Last Call.
- [Gloas beacon-chain spec](https://ethereum.github.io/consensus-specs/specs/gloas/beacon-chain) (consensus-specs).
- [RIG post on EIP-7732](https://rig.ethereum.org/post/eip-7732-enshrined-proposer-builder-separation), Jun 2024.
- [Glamsterdam on ethereum.org](https://ethereum.org/roadmap/glamsterdam/).

**Design history**
- [Two-slot proposer/builder separation](https://ethresear.ch/t/two-slot-proposer-builder-separation/10980), Buterin, 2021.
- [Why enshrine Proposer-Builder Separation?](https://ethresear.ch/t/why-enshrine-proposer-builder-separation-a-viable-path-to-epbs/15710), Neuder and Drake, 2023.
- [Payload-timeliness committee (PTC)](https://ethresear.ch/t/payload-timeliness-committee-ptc-an-epbs-design/16054), Neuder and D'Amato, 2023.
- [Minimal ePBS: beacon chain changes](https://ethresear.ch/t/minimal-epbs-beacon-chain-changes/18653), Tsao, 2024.
- [Execution tickets](https://ethresear.ch/t/execution-tickets/17944), Drake and Neuder, 2023.
- [More pictures about proposers and builders](https://paragraph.com/@barnab%C3%A9/gDzCJKmCp0fA7IEonJoq), Monnot, 2024.

**Analysis**
- [ePBS, distilled](https://ethresear.ch/t/epbs-distilled/25800), Neuder, Aug 2026.
- [The Free Option Problem of ePBS](https://arxiv.org/html/2509.24849), Mazorra, Öz, Schlegel, Wu, 2025 to 2026.
- [Dynamic penalties for ePBS](https://ethresear.ch/t/dynamic-penalties-for-epbs/23472), Schlegel and Mazorra, 2025.
- [Trustless payments and relays](https://collective.flashbots.net/t/trustless-payments-and-relays/5761), Flashbots, Jun 2026.
- [Enshrined PBS in the presence of MEV](https://arxiv.org/abs/2601.12989), Wang, Feng, Li, Xu, 2026.
- [SoK: Current state of Ethereum's ePBS](https://arxiv.org/abs/2506.18189), Koegler, 2025 (survey).
- [Future-proofing preconfirmations](https://ethresear.ch/t/future-proofing-preconfirmations/22618), Stouka and McMenamin, 2025.

**News and status**
- [ePBS selected as Glamsterdam headliner](https://etherworld.co/eip-7732-epbs-selected-as-glamsterdam-headliner), EtherWorld, Aug 2025.
- [Glamsterdam goes live on Hoodi](https://thedefiant.io/news/blockchains/ethereum-s-glamsterdam-goes-live-on-final-testnet) and [Jan 26 mainnet target](https://thedefiant.io/news/blockchains/ethereum-targets-jan-26-for-glamsterdam-mainnet-upgrade), The Defiant, Dec 2026.
- [ACDE #251 update](https://etherworld.co/ethereum-protocol-update-acde-251/), EtherWorld, Dec 17, 2026.
- [EF protocol priorities 2026](https://blog.ethereum.org/2026/02/18/protocol-priorities-update-2026).

## ***Related Notes***

---

*Where ePBS sits: the consensus it changes, the ordering market it reshapes, the data it makes room for, and the preconfirmations it complicates.*

- [[Proof-of-Stake Consensus]] — slots, attestations, LMD-GHOST and Glamsterdam's place on the roadmap.
- [[Proposer Boost and Reorg Attacks]] — the 3 s attestation deadline, boost withheld after proposer equivocation, and honest reorgs under Gloas.
- [[Quick Slots and Slot Deadlines]] — what these bps deadlines become at 10 s slots, and why that change was set aside.
- [[Fair Ordering]] — MEV, why block order is worth money, and FOCIL inclusion lists, the censorship half ePBS leaves out.
- [[Based Preconfirmations and Proposer Lookahead]] — why proposer preconfs break once builders build in-protocol.
- [[Data Availability Sampling]] — the blob scaling that the longer propagation window unlocks.
- [[Gossipsub and Its Successors]] — the gossip layer carrying bids, payloads and PTC votes.
- [[Secret Leader Election]] and [[Validator Network Anonymity]] — protecting the proposer, who still picks the bid.
- [[Accountability and BFT Forensics]] — slashing evidence; the PTC equivocation that ePBS leaves unpunished.
- [[Restaking and Shared Security]] — dedicated builder stake versus restaked collateral, and the cascade risk of reusing it.
- [[Synchronous Composability Across Rollups]] — Buterin's sequenced-plus-based design assumes an ePBS L1 and sells the rollup's slot-end block into the builder market.
- [[Bundler and Paymaster Markets]] — ERC-4337 bundlers as small builders, bundle frontrunning, and the bundler-as-builder argument.
- [[Execution Tickets and Attester-Proposer Separation]] — the step beyond ePBS: the protocol, not the validator, sells the right to build.
- [[Blockspace Auctions and Builder Markets]] — how the block auction runs, why one builder wins half of it, and what the new sealed channel does to relays.
- [[Private Order Flow and Protected Transactions]] — the private and exclusive flow builders compete on, and why it concentrates the market ePBS leaves in place.
- [[TEE-Attested Block Building]] — the hardware route to a trustworthy builder, and why BuilderNet's nodes left it in 2026.
- Planned: [[Encrypted Mempools and Threshold Decryption]], [[Distributed Validator Technology]].
- [[Differential Testing of Consensus Clients]] — Gloas fork choice compliance tests, the Lodestar PTC signature gap they missed, and the multi-client ePBS scenarios.
- [[Non-Finality Resilience Testing]] — Glamsterdam devnet-9's non-finality test and the ePBS proof of concept that survived about an hour without blocks.
- [[Testnet Lifecycle and Shadow Forks]] — the devnet, Platåberget, Sepolia and Hoodi path Glamsterdam took in 2026.
- [[Bribery and Commitment Attacks on Consensus]] — votes that can't be punished, such as the payload committee's, are the cheap ones to buy.
