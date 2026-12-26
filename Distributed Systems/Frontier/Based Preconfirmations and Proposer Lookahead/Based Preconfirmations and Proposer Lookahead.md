---
aliases:
  - Based Preconfirmations
  - Preconfirmations
  - Preconfs
  - Proposer Lookahead
  - Deterministic Proposer Lookahead
  - Based Rollups
  - Based Sequencing
  - EIP-7917
tags:
  - distributed-systems
  - frontier
  - consensus
  - blockchain
  - rollups
  - leader-election
  - mev
status: complete
sources:
  - https://eips.ethereum.org/EIPS/eip-7917
  - https://eips.ethereum.org/EIPS/eip-8449
  - https://eips.ethereum.org/EIPS/eip-7607
  - https://ethresear.ch/t/based-rollups-superpowers-from-l1-sequencing/15016
  - https://ethresear.ch/t/based-preconfirmations/17353
  - https://hackmd.io/@linoscope/eip-7917-from-preconf-protocol
  - https://arxiv.org/html/2510.02947
  - https://ethresear.ch/t/future-proofing-preconfirmations/22618
  - https://ethresear.ch/t/credibly-neutral-preconfirmation-collateral-the-preconfirmation-registry/19634
  - https://ethresear.ch/t/preconfirmation-bidding-increased-block-values-on-holesky/20190
  - https://ethresear.ch/t/combining-preconfirmations-with-based-rollups-for-synchronous-composability/23863/1
  - https://ethresear.ch/t/measuring-validator-economics-under-preconfirmations-early-mainnet-evidence/23066
  - https://eth-fabric.github.io/website/development/l1-components/urc
  - https://www.prnewswire.com/news-releases/taiko-and-fabric--commit-boost-align-to-accelerate-preconfirmations-for-ethereums-based-rollups-302429148.html
  - https://docs.taiko.xyz/protocol/preconfirmations
  - https://docs.taiko.xyz/protocol/shasta-fork
  - https://www.theblock.co/post/366499/based-rollup-taiko-activates-preconfirmations-to-speed-up-its-layer-2-transactions
  - https://paragraph.com/@taiko-labs/taikolights-q3-2025-community-update
  - https://ethbeat.org/layer2s/projects/taiko
  - https://www.nethermind.io/blog/surge-a-based-rollup-template-designed-for-ethereums-future
  - https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule
  - https://ethereum.org/roadmap/glamsterdam/
  - https://thedefiant.io/news/blockchains/ethereum-s-glamsterdam-goes-live-on-final-testnet
  - https://etherworld.co/ethereum-protocol-update-acde-251/
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Sequencing and Based Rollups|Sequencing and Based Rollups]]
    - [[#How Ethereum Picks Proposers|How Ethereum Picks Proposers]]
    - [[#What a Preconfirmation Promises|What a Preconfirmation Promises]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Preconfirmation Lifecycle|The Preconfirmation Lifecycle]]
    - [[#Electing the Preconfer From the Lookahead|Electing the Preconfer From the Lookahead]]
    - [[#Worked Example, How Many Opted-In Proposers Are Enough|Worked Example, How Many Opted-In Proposers Are Enough]]
    - [[#Why the Lookahead Had to Become Deterministic (EIP-7917)|Why the Lookahead Had to Become Deterministic (EIP-7917)]]
    - [[#Telling the Execution Client Early (EIP-8449)|Telling the Execution Client Early (EIP-8449)]]
    - [[#Taiko, a Based Rollup With Preconfirmations in Production|Taiko, a Based Rollup With Preconfirmations in Production]]
    - [[#Other Designs, Builders, Registries and Sidecars|Other Designs, Builders, Registries and Sidecars]]
    - [[#The Designs Side by Side|The Designs Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*A **based rollup** lets Ethereum's own block proposers order its transactions, so it inherits Ethereum's liveness and decentralization but also its 12-second blocks. A **preconfirmation** is a signed, slashable promise from the proposer of an upcoming slot that your transaction will land, which brings confirmations down to hundreds of milliseconds. That only works if everyone knows, reliably and early, who the upcoming proposers are, which is why Ethereum made its proposer schedule fixed and readable in Fusaka, the opposite of what [[Secret Leader Election]] wants.*

- **Based rollup:** "A rollup is said to be based, or L1-sequenced, when its sequencing is driven by the base L1" ([Drake, Mar 2023](https://ethresear.ch/t/based-rollups-superpowers-from-l1-sequencing/15016)). No separate sequencer, no escape hatch; the cost is L1-speed confirmations and no MEV income for the rollup.
- **Based preconfirmations:** an L1 proposer opts in to extra slashing, becomes a *preconfer*, and signs promises to users for a tip. Breaking a promise when your slot was produced (a *safety fault*) is fully slashable; missing your slot (a *liveness fault*) costs an agreed amount. Latency over a direct connection is "on the order of 100ms" ([Drake, Nov 2023](https://ethresear.ch/t/based-preconfirmations/17353)).
- **The lookahead:** the user must ask the *next* opted-in proposer, so preconf protocols live on the proposer schedule. [EIP-7917](https://eips.ethereum.org/EIPS/eip-7917) stores the next two epochs of proposers (64 slots, about 12.8 minutes) in the beacon state so the schedule can no longer shift after it is announced, and contracts can prove it from the beacon root. It shipped in Fusaka on Dec 3, 2025 ([EIP-7607](https://eips.ethereum.org/EIPS/eip-7607)).
- **Next step:** draft [EIP-8449](https://eips.ethereum.org/EIPS/eip-8449) (Oct 2026) would pass a node's own upcoming proposals to its execution client minutes ahead so it can prepare, and warns that visible preparation leaks who proposes soon.
- **As of December 19, 2026:** Taiko runs preconfirmations on mainnet since Aug 2025, but with two whitelisted operators, not the open, stake-secured design the research describes ([L2BEAT/ETHBEAT](https://ethbeat.org/layer2s/projects/taiko)). [[Enshrined Proposer-Builder Separation|Enshrined PBS]] (Glamsterdam, on the Hoodi testnet from Dec 15, mainnet set for Jan 26, 2027) moves block building to builders, after which "the beacon proposer cannot safely issue preconfirmations" unless builders are bound to honour them ([Stouka and McMenamin, 2025](https://ethresear.ch/t/future-proofing-preconfirmations/22618); [ethereum.org](https://ethereum.org/roadmap/glamsterdam/)).

## ***The Problem***

---

*Users want a confirmation in well under a second. A rollup can give one cheaply by trusting a single sequencer, or it can inherit Ethereum's decentralization by letting L1 proposers sequence, and then wait for L1. Preconfirmations try to get both, and they need a schedule of who is allowed to promise.*

A rollup executes transactions off-chain and posts them (or proofs of them) to Ethereum. Someone has to decide the order. Almost every large rollup uses one centralized **sequencer**: it answers instantly with a soft confirmation because it alone decides what comes next. The SoK by Stouka et al. describes Optimism's sequencer issuing execution preconfirmations, including a post-transaction state root, where breaking them costs only reputation ([SoK, ICBC 2026](https://arxiv.org/html/2510.02947)). That is fast, but it is a single point of censorship and failure, which is why rollups bolt on [[Rollup Escape Hatches and Forced Inclusion|escape hatches]].

A **based** rollup removes the sequencer: whoever proposes the next Ethereum block can include the next rollup block, using the same searchers and builders. Drake lists what it buys: L1 liveness, L1 decentralization, no sequencer signatures or escape hatch, and MEV flowing to L1. He also lists what it costs: no MEV income for the rollup and "constrained sequencing", above all no **preconfirmations**, which he called "an open problem" ([Drake, Mar 2023](https://ethresear.ch/t/based-rollups-superpowers-from-l1-sequencing/15016)). Without them a based rollup confirms at L1 speed, one 12-second slot at best.

A preconfirmation is only as good as the party making it. The natural party is the L1 proposer who will actually build the block, because it can enforce the promise itself. So a user needs to know, before sending, which upcoming proposer has opted in, and the rollup's contracts need to check, after the fact, that the right one posted. Both need a **proposer lookahead** that doesn't change once published. Until Fusaka, Ethereum's didn't quite have that property ([EIP-7917](https://eips.ethereum.org/EIPS/eip-7917)).

## ***Foundations***

---

*Three ideas carry the rest of the note: what "based" means for who orders transactions, how Ethereum picks the proposer of each slot and how far ahead that is known, and what exactly a preconfirmation promises and how it is punished.*

### Sequencing and Based Rollups

| Sequencing model | Who orders L2 transactions | Fast confirmations | What can go wrong |
|---|---|---|---|
| Centralized sequencer | One operator (most rollups today) | Yes, trusted | Censorship, downtime; needs an escape hatch |
| Decentralized sequencer set | The rollup's own election or consensus, or a [[Shared Sequencers|shared sequencer]] serving many rollups | Yes, if the set agrees | A second consensus to secure |
| **Based** | Ethereum's L1 proposer (with its builders) | Only with preconfirmations | L1 latency; L1 MEV dynamics apply |

The SoK frames "based" as a choice of L2 proposer election: based L2s delegate proposing to L1 proposers, non-based L2s run their own election, and single-proposer L2s are centralized sequencers ([SoK](https://arxiv.org/html/2510.02947)). Nethermind's Surge, a template on the Taiko stack, is "based" in the plain sense: "Based rollups solve this problem by removing the centralized sequencer altogether" ([Nethermind, Apr 2025](https://www.nethermind.io/blog/surge-a-based-rollup-template-designed-for-ethereums-future)).

### How Ethereum Picks Proposers

A slot is 12 seconds and an epoch is 32 slots (6.4 minutes); see [[Proof-of-Stake Consensus]]. Each slot's proposer is sampled from the active validators, weighted by **effective balance**, using a seed derived from RANDAO (see [[Verifiable Delay Functions and Randomness Beacons]] for how RANDAO is mixed and biased). The seed for an epoch is fixed `MIN_SEED_LOOKAHEAD = 1` epoch in advance, so in principle the next epoch's proposers are computable a full epoch early ([EIP-7917](https://eips.ethereum.org/EIPS/eip-7917)).

The catch was the other input. Effective balances could still change during epoch N, and before Fusaka they were read at the start of epoch N+1, so the schedule for N+1 that everyone computed during N could shift at the boundary. Slashings and penalties of at least 1 ETH could do it, and Pectra's higher maximum effective balance (EIP-7251) added rewards, consolidations and deposits as causes ([EIP-7917](https://eips.ethereum.org/EIPS/eip-7917)).

### What a Preconfirmation Promises

The SoK defines a preconfirmation as "a commitment to a predicate over the future blockchain ledger" ([SoK](https://arxiv.org/html/2510.02947)). The main kinds:

| Kind | Promise | Who can give it | How a violation is proven |
|---|---|---|---|
| **Inclusion** | Transaction appears in the ledger, no promise about where or with what result | Any upcoming proposer; could include inclusion-list members | Show it is *absent* from every relevant block (harder) |
| **Execution** | Transaction appears immediately after a given sequence, so its result is fixed | Only the current proposer, or a future one if every earlier slot is already preconfed | Show a different transaction at that position (easy) |
| **Conditional** | Either of the above, valid only if a condition holds, e.g. "if my builder wins the slot" | Builders (mev-commit) | As above, if the condition held |

Drake's two slashing conditions for a preconfer ([Drake, Nov 2023](https://ethresear.ch/t/based-preconfirmations/17353)):

- **Liveness fault:** the preconfer's slot was missed and the promised transaction wasn't included. The penalty is agreed between user and preconfer, priced from the chance of an accidental miss and the tip.
- **Safety fault:** the slot was produced but conflicts with the promise. "Safety faults are fully slashable since honest preconfers should never trigger safety faults."

Slashing needs collateral the preconfer can lose and evidence anyone can check, the same pattern as [[Accountability and BFT Forensics]]. Drake assumed EigenLayer-style [[Restaking and Shared Security|restaking]]; the SoK warns that reusing stake across protocols risks cascading slashes and that dedicated collateral is safer ([SoK](https://arxiv.org/html/2510.02947)).

## ***How We Got Here***

---

*The idea arrived in two posts by Justin Drake in 2023. 2024 and 2025 built the plumbing (registries, validator sidecars, a fixed lookahead), and 2025 put preconfirmations on mainnet in a permissioned form. 2026 is about what Ethereum's own roadmap does to them.*

```mermaid
timeline
    title Based rollups and preconfirmations
    2023 : Based rollups defined (Mar)
         : Based preconfirmations (Nov)
    2024 : Preconfer registry proposals
         : mev-commit builder preconfs on testnets
    2025 : EIP-7917 created (Mar)
         : Commit-Boost and Fabric, Surge testnet (Apr)
         : Future-proofing preconfs (Jun)
         : Taiko preconfs live, mev-commit about 1% of validators (Aug)
         : Preconfirmations SoK (Oct)
         : Fusaka ships EIP-7917 (Dec 3)
    2026 : Buterin on sequenced plus based blocks (Jan)
         : EIP-8449 draft (Oct)
         : Glamsterdam with ePBS on Hoodi (Dec 15)
```

- **Mar 10, 2023.** Drake defines based rollups and names preconfirmations as their main missing piece, pointing to EigenLayer, inclusion lists and builder bonds as directions ([ethresear.ch](https://ethresear.ch/t/based-rollups-superpowers-from-l1-sequencing/15016)).
- **Nov 8, 2023.** Drake's *based preconfirmations*: opt-in proposer slashing, inclusion lists so a preconfer can force its promised transactions on-chain, precedence by position in the lookahead ([ethresear.ch](https://ethresear.ch/t/based-preconfirmations/17353)).
- **May 24, 2024.** mteam (Spire Labs) proposes an ETH-only `PreconfirmationRegistry` with delegation, underwriters and proposer pools ([ethresear.ch](https://ethresear.ch/t/credibly-neutral-preconfirmation-collateral-the-preconfirmation-registry/19634)); with a proposal by Drake it becomes the starting point of the Universal Registry Contract (URC) ([Fabric](https://eth-fabric.github.io/website/development/l1-components/urc)).
- **Aug 1, 2024.** On Holesky, mev-commit 0.4.3 issued 807 preconfirmations across 415 blocks between Jul 10 and Jul 29; its blocks averaged 0.0093 ETH against 0.0044 ETH for vanilla blocks ([ethresear.ch](https://ethresear.ch/t/preconfirmation-bidding-increased-block-values-on-holesky/20190)).
- **Mar 24, 2025.** Lin Oshitani (Nethermind) and Drake write EIP-7917, motivated in part because "Based preconfirmation protocols rely on a deterministic proposer schedule for smooth operations" ([EIP-7917](https://eips.ethereum.org/EIPS/eip-7917)).
- **Apr 2025.** Taiko backs Commit-Boost, a validator sidecar developed with over 70 teams that "standardizes and simplifies how Ethereum L1 validators opt into preconfirmation protocols", and Fabric, a set of shared based-rollup components ([press release, Apr 15](https://www.prnewswire.com/news-releases/taiko-and-fabric--commit-boost-align-to-accelerate-preconfirmations-for-ethereums-based-rollups-302429148.html)). Nethermind describes Surge, a based-rollup template on the Taiko stack, with a public testnet ([Nethermind, Apr 24](https://www.nethermind.io/blog/surge-a-based-rollup-template-designed-for-ethereums-future)).
- **Jun 16, 2025.** Stouka and McMenamin check preconfs against FOCIL, multiple concurrent proposers, SSLE, attester-proposer separation and ePBS ([ethresear.ch](https://ethresear.ch/t/future-proofing-preconfirmations/22618)).
- **Aug 12, 2025.** Taiko activates preconfirmations on Alethia mainnet in its Pacaya fork, with "a whitelist of approved preconfirmers" ([The Block](https://www.theblock.co/post/366499/based-rollup-taiko-activates-preconfirmations-to-speed-up-its-layer-2-transactions)); Taiko says effective confirmation fell from about 45 s to about 2 s ([Taiko, Oct 2025](https://paragraph.com/@taiko-labs/taikolights-q3-2025-community-update)). In the same month about 1% of validators are opted in to Primev's mev-commit ([ethresear.ch, Sep 2025](https://ethresear.ch/t/measuring-validator-economics-under-preconfirmations-early-mainnet-evidence/23066)).
- **Oct 2025.** *SoK: Preconfirmations* (Stouka, McMenamin, Oshitani, Kyriacou, Botha) appears on arXiv; revised Apr 29, 2026 and accepted to IEEE ICBC 2026 ([arXiv 2510.02947](https://arxiv.org/html/2510.02947)).
- **Dec 3, 2025.** Fusaka activates with EIP-7917 ([EIP-7607](https://eips.ethereum.org/EIPS/eip-7607)).
- **Jan 16, 2026.** Buterin proposes mixing sequenced and based blocks in one rollup for low latency plus synchronous composability with L1 ([ethresear.ch](https://ethresear.ch/t/combining-preconfirmations-with-based-rollups-for-synchronous-composability/23863/1)).
- **Oct 19, 2026.** Csaba Kiraly drafts EIP-8449, Engine API proposal lookahead ([EIP-8449](https://eips.ethereum.org/EIPS/eip-8449)).

## ***How It Works***

---

*First the generic life of a preconfirmation, then how the preconfer is chosen from the lookahead and why EIP-7917 was needed, then the real systems: Taiko's whitelisted based preconfs, builder preconfs (mev-commit), slot auctions (ETHGas) and the shared registry and sidecar underneath them.*

### The Preconfirmation Lifecycle

The SoK splits every design into six steps: **registration** (a registry contract checks eligibility and holds collateral), **election** (who may preconf for which slot), **request** (transaction, tip, type, optional deadline and penalty), **response** (a signed commitment, streamed or batched), **fulfillment** (the block is built to honour it) and **enforcement** (faults are proven and punished). Two more roles appear: a **gateway**, which preconfs on behalf of a proposer who delegates to it, and an **overseer**, which watches preconfers and reports deviations ([SoK](https://arxiv.org/html/2510.02947)).

```mermaid
sequenceDiagram
    participant U as User
    participant P as Preconfer (next opted-in proposer or its gateway)
    participant L2 as Rollup nodes
    participant L1 as Ethereum L1
    participant O as Overseer / anyone
    U->>P: transaction + tip (+ requested liveness penalty)
    P-->>U: signed promise (about 100 ms on a direct link)
    P->>L2: gossip preconfirmed L2 block
    Note over P,L1: preconfer's L1 slot arrives
    P->>L1: propose batch to the rollup inbox (in its own L1 block)
    O->>L1: if the promise is broken: submit signed promise + included block
    L1-->>P: slash collateral (safety fault) or charge agreed penalty (liveness fault)
```

### Electing the Preconfer From the Lookahead

Drake's rule: "Preconfers are given precedence over other preconfers based on their slot position in the proposer lookahead." A user should get a promise from at least the **next** preconfer in the lookahead. Any earlier, non-opted-in proposer may still include that transaction; then the preconfer has nothing left to do for it. Transactions included by non-preconfers are queued and executed only when the next preconfer's slot isn't missed, with preconfed transactions first, so a non-preconfer can't jump ahead of a promise ([Drake, Nov 2023](https://ethresear.ch/t/based-preconfirmations/17353)).

If the first preconfer misses its slot, "a user can fallback to a promise from the second preconfer." Duties can be delegated to a separate preconfer (a gateway), which "can trustlessly front collateral for promise safety faults", while liveness faults are shared between proposer and gateway and arbitrated by a relay ([Drake](https://ethresear.ch/t/based-preconfirmations/17353)).

### Worked Example, How Many Opted-In Proposers Are Enough

If a fraction $p$ of proposers have opted in and slots are assigned independently, the chance that the lookahead of $n$ slots holds at least one preconfer is

$$
\Pr[\text{at least one preconfer in } n \text{ slots}] = 1 - (1-p)^{n}
$$

*In plain English:* the only way to find no preconfer is for every one of the $n$ upcoming proposers to have declined, which gets unlikely fast as $n$ grows. Drake's example used $n = 32$ and $p = 20\%$: $1 - 0.8^{32} \approx 99.92\%$ ([Drake](https://ethresear.ch/t/based-preconfirmations/17353)). The other numbers below are my calculations:

| Opted-in share $p$ | $n = 32$ (one epoch) | $n = 64$ (EIP-7917's two epochs) |
|---|---|---|
| 20% | 99.92% | 99.99994% |
| 5% | 80.6% | 96.2% |
| 1% (mev-commit, Aug 2025) | 27.5% | 47.4% |

*Worked example:* with 1% opted in, a user who sends at a random moment has roughly even odds that nobody in the next 12.8 minutes can promise anything; with 20%, a preconfer is almost always minutes away. The independence assumption is mine and is optimistic: large operators run many validators, so opt-in is correlated by operator. This is also why Taiko does not rely on opt-in yet and uses a whitelist that always has an operator.

### Why the Lookahead Had to Become Deterministic (EIP-7917)

Before Fusaka a contract couldn't read upcoming proposers at all: "only past proposers are visible through the beacon root." Preconf protocols therefore had the first preconfer of each epoch post the next epoch's lookahead **optimistically**, to be checked later once those proposers were in the past, with slashing for a false post ([Oshitani](https://hackmd.io/@linoscope/eip-7917-from-preconf-protocol)). After Pectra this broke: a reward or deposit could change an effective balance at the boundary, the real schedule would differ from the honest post, and "these reward-based lookahead changes are not provable on-chain, unlike slashing events", so an honest poster could be slashed.

EIP-7917's fix ([EIP-7917](https://eips.ethereum.org/EIPS/eip-7917)):

- `BeaconState.proposer_lookahead` is a vector of `(MIN_SEED_LOOKAHEAD + 1) * SLOTS_PER_EPOCH` validator indices, 64 with today's constants: the current epoch's 32 proposers, then the next epoch's.
- `get_beacon_proposer_index` now just reads `proposer_lookahead[state.slot % SLOTS_PER_EPOCH]`.
- At each epoch boundary `process_proposer_lookahead` shifts the vector forward one epoch and fills the freed half with the proposers of epoch `current + MIN_SEED_LOOKAHEAD + 1`.
- Epoch N's proposers are therefore computed at the start of epoch N-1, from balances as of then and the same RANDAO seed as before. Inputs are aligned, which also removes any chance to adjust balances after seeing the RANDAO output: "No such attack has been found so far, but this change removes the possibility."
- Because the vector is in the state, a contract can check any listed proposer with a Merkle proof against the beacon block root (see [[Authenticated Data Structures]]).

*Worked example (my illustration):* it is slot 70, which is slot 6 of epoch 2. The proposer for slot 70 is `proposer_lookahead[6]`; the proposer for slot 100 (slot 4 of epoch 3) is `proposer_lookahead[32 + 4] = proposer_lookahead[36]`. At the boundary into epoch 3 (slot 96), entries 32 to 63 move to 0 to 31 and entries 32 to 63 are refilled with epoch 4. A rollup's inbox contract that receives a batch in slot 100 can verify with one proof that the sender is the validator at index 36 of the lookahead it saw during epoch 2, and that answer can no longer change.

EIP-7917's rationale keeps a door open for [[Secret Leader Election]]: an SSLE design "still rel[ies] on a lookahead, albeit an encrypted one," so the field could become a list of encrypted indices, or be emptied ([EIP-7917](https://eips.ethereum.org/EIPS/eip-7917)).

### Telling the Execution Client Early (EIP-8449)

Today the execution client learns it must build a block only when the consensus client calls `engine_forkchoiceUpdated` with payload attributes: Prysm, Teku and Grandine do it on the parent's import, Lighthouse and Lodestar about 4 s before the slot, Nimbus about 1.5 s before. Since EIP-7917 the consensus client knows its own proposals at least about 6.4 minutes ahead ([EIP-8449](https://eips.ethereum.org/EIPS/eip-8449)). The draft adds:

- `engine_proposalLookaheadUpdatedV1(proposals)`, where each `ProposalV1` holds `slot`, `timestamp`, `suggestedFeeRecipient` and `targetGasLimit`, at most 256 entries, 1 s timeout.
- Each call **replaces** the whole set (idempotent, so it self-corrects after reorgs and restarts), and is **advisory**: it never starts a build; `engine_forkchoiceUpdated` still does, and its attributes win if they differ.
- Uses: fetching blobs for the sparse blobpool (EIP-8070), warming caches, pre-executing pending transactions, scheduling maintenance away from the slot. It argues ePBS, shorter slots, bigger gas limits and FOCIL all shrink the time available.
- **Privacy:** visible preparation, such as fetching full blobs or connecting to more peers, "could reveal that a node will propose soon," so execution clients should randomize when they start and keep proposals out of RPC, metrics and logs. This is the [[Validator Network Anonymity]] problem in a new place.

### Taiko, a Based Rollup With Preconfirmations in Production

Taiko Alethia is the only based rollup I found running preconfirmations on Ethereum mainnet. How it works, from Taiko's docs and L2BEAT's December 2026 page:

- **Phase 1, whitelisted.** Nethermind, Chainbound and Gattaca were the launch preconfers, whitelisted on-chain ([Taiko docs](https://docs.taiko.xyz/protocol/preconfirmations)). L2BEAT now shows two active operators in `PreconfWhitelist`, which "selects a single active operator" per epoch ([L2BEAT/ETHBEAT](https://ethbeat.org/layer2s/projects/taiko)).
- **Epoch-long sequencing rights.** A preconfer holds exclusive rights for a 32-slot epoch (6.4 minutes). In the planned stake-secured design, if the current L1 proposer is a registered preconfer it is chosen, "otherwise, a fallback preconfer is selected" ([Taiko docs](https://docs.taiko.xyz/protocol/preconfirmations)).
- **Blocks every 0.5 to 2 seconds.** The preconfer builds and gossips L2 blocks at a cadence it sets, and the gossip *is* the preconfirmation; users keep the same RPC and get a receipt seconds before the on-chain proposal. "A single on-chain proposal can carry many small blocks," submitted to the `Inbox` through MEV-Boost if the preconfer is the L1 proposer, or through the L1 mempool otherwise.
- **Penalties.** Not including preconfirmed transactions or submitting an incorrect lookahead are slashable, and the user gets nothing: "The penalty serves as a deterrent rather than a restitution mechanism" ([Taiko docs](https://docs.taiko.xyz/protocol/preconfirmations)).
- **Forced inclusion.** Users can queue transactions on L1 (dynamic fee from 0.001 ETH); a request becomes due after 9 min 36 s and each proposal must process up to ten due requests. L2BEAT notes the permissionless fallback isn't used, so "If all whitelisted proposers stop, the queue and the whole chain stop progressing" ([L2BEAT/ETHBEAT](https://ethbeat.org/layer2s/projects/taiko)). Taiko's Shasta docs describe permissionless proposing as the fallback when forced inclusions get too old ([Taiko docs](https://docs.taiko.xyz/protocol/shasta-fork)); the two pages disagree on whether that path is live.

*Worked example (my illustration of the docs' rules):* operator A holds epoch E. A user's swap reaches A's node at second 3 of the epoch; A puts it in the next 2-second L2 block and gossips it, so the user's wallet shows a receipt by about second 5. A keeps building blocks, perhaps over a hundred in the epoch, and posts them in a few batches to the `Inbox`. Before the next epoch starts, the inbox uses the lookahead to check that A was the elected operator; at the boundary operator B takes over and builds on A's last block. If A had gossiped a block containing the swap but posted a batch without it, that mismatch is the slashable evidence.

### Other Designs, Builders, Registries and Sidecars

- **mev-commit (Primev).** **Builders**, not proposers, register on a fast side chain and issue *conditional* preconfs, valid only if they build the named L1 block. Commitments are hidden when issued and opened later; the bid decays over time to reward quick answers; a failed preconf pays the user a compensation named in the request, checked by an oracle ([SoK](https://arxiv.org/html/2510.02947)). It "uses validator opt-ins backed by stake to add credibility to commitments." In August 2025 about 1% of validators were opted in, 8,090 preconfs settled that month, and on Aug 20 11.33% of blocks carried at least one ([ethresear.ch](https://ethresear.ch/t/measuring-validator-economics-under-preconfirmations-early-mainnet-evidence/23066)).
- **ETHGas.** Proposers running Commit-Boost post collateral (restaked or deposited) and sell inclusion preconfs up to 32 slots ahead and whole-block commitments up to 64 slots ahead; violations are checked after finalization and the collateral compensates the user ([SoK](https://arxiv.org/html/2510.02947)).
- **Universal Registry Contract (URC).** One shared, ETH-only, immutable registry ("ideally ~100 lines") where proposers opt in to commitments; the slashing logic itself is "signed EVM bytecode shared offchain", so the registry need not know every protocol's rules ([Fabric](https://eth-fabric.github.io/website/development/l1-components/urc)). The SoK reports that Taiko's permissionless preconf design registers through the URC, elects with an optimistic lookahead that anyone can challenge using EIP-7917, and expects a signed transaction-list commitment every two seconds ([SoK](https://arxiv.org/html/2510.02947)).
- **Commit-Boost and the Constraints API.** A validator sidecar that lets a proposer accept commitments and pass them to builders as constraints the block must satisfy, the same role MEV-Boost plays for block auctions ([SoK](https://arxiv.org/html/2510.02947); [press release](https://www.prnewswire.com/news-releases/taiko-and-fabric--commit-boost-align-to-accelerate-preconfirmations-for-ethereums-based-rollups-302429148.html)).
- **Sequenced plus based blocks.** Buterin's 2026 design (compared with SCOPE and execution tables in [[Synchronous Composability Across Rollups]]) gives a rollup three block types: frequent sequencer-certified blocks, a certified "slot-ending" block near each L1 slot's end, and **based** blocks anyone can build on top of a slot-ending block in the L1 block itself. It keeps low latency and synchronous composability with L1, needs the L2 to revert if L1 reverts, and needs a streaming prover; it gives up full based permissionlessness, which a forced-inclusion channel would restore ([Buterin, Jan 2026](https://ethresear.ch/t/combining-preconfirmations-with-based-rollups-for-synchronous-composability/23863/1)).

### The Designs Side by Side

| Design | Who promises | Kind | Collateral and penalty | Needs the lookahead for | Status (Dec 2026) |
|---|---|---|---|---|---|
| Drake's based preconfs | Next opted-in L1 proposer (or gateway) | Inclusion and execution | Restaked; safety fully slashed, liveness as agreed | Choosing whom to ask; checking who posted | Research design |
| Taiko Phase 1 | Whitelisted operator for the epoch | Execution (L2 blocks every 0.5 to 2 s) | Planned stake; whitelist today | Epoch handover, lookahead checks | Mainnet since Aug 2025, 2 operators |
| Taiko permissionless (per SoK) | URC-registered L1 proposers | Execution | Slashing via overseer, DAO blacklist | Optimistic lookahead, challengeable with EIP-7917 | Planned |
| mev-commit | Builders | Conditional inclusion/execution | Stake; user compensation | Not directly (builder wins the slot) | Mainnet, about 1% of validators in Aug 2025 |
| ETHGas | Proposers via Commit-Boost | Inclusion (32 slots ahead), whole block (64) | Restaked or deposited; pays the user | Selling slots up to two epochs ahead | Per SoK |
| Centralized sequencer (Optimism) | The sequencer | Execution with state root | Reputation only | No | Production |

## ***Where It Is Now***

---

*As of December 19, 2026, the protocol side is done (the lookahead is fixed and provable) and the production side is permissioned. The open question is Glamsterdam: once builders build the payload in-protocol, the proposer, whose identity the lookahead publishes, is no longer the party that can honour a promise.*

- **EIP-7917 is Final and live** since Fusaka on Dec 3, 2025 ([EIP-7917](https://eips.ethereum.org/EIPS/eip-7917); [EIP-7607](https://eips.ethereum.org/EIPS/eip-7607)). Whisk, the SSLE proposal, is Stagnant (see [[Secret Leader Election#Where It Is Now|Secret Leader Election]]), so mainnet has chosen a public, fixed schedule.
- **EIP-8449 is a Draft** (Oct 19, 2026), optional on both sides, negotiated through `engine_exchangeCapabilities` ([EIP-8449](https://eips.ethereum.org/EIPS/eip-8449)).
- **Taiko.** Preconfirmations on mainnet since Aug 12, 2025 ([The Block](https://www.theblock.co/post/366499/based-rollup-taiko-activates-preconfirmations-to-speed-up-its-layer-2-transactions)). L2BEAT rates it Stage 0 with two whitelisted preconfer operators and two whitelisted provers; a governance proposal in its veto period from Dec 3, 2026 replaces both operators and one prover ([L2BEAT/ETHBEAT](https://ethbeat.org/layer2s/projects/taiko)). The open, stake-secured Phase 2 hasn't shipped. (The L2BEAT URL now redirects to ethbeat.org, which links L2BEAT's own repository.)
- **Glamsterdam and ePBS.** Glamsterdam, headlined by [[Enshrined Proposer-Builder Separation|enshrined PBS]] (EIP-7732), was scheduled on the Hoodi testnet for Dec 15, 2026 ([EF blog, Dec 1](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule)); ethereum.org (updated Dec 17) says mainnet is tentatively set for Jan 26, 2027, "if the Hoodi upgrade goes smoothly" ([ethereum.org](https://ethereum.org/roadmap/glamsterdam/)). Hoodi forked on Dec 15 ([The Defiant](https://thedefiant.io/news/blockchains/ethereum-s-glamsterdam-goes-live-on-final-testnet)), and EtherWorld reports developers confirmed Jan 26 on the Dec 17 execution-layer call ([EtherWorld](https://etherworld.co/ethereum-protocol-update-acde-251/)). Under ePBS "the beacon proposer cannot safely issue preconfirmations, as the builder who ultimately wins the auction has no obligation to honor them," unless auctions are mandatory and builders are staked and slashable for ignoring proposer constraints ([Stouka and McMenamin](https://ethresear.ch/t/future-proofing-preconfirmations/22618)). I found no 2026 source describing how a deployed preconf protocol plans to adapt.
- **FOCIL** was scheduled for Hegotá until developers declined it on December 10, 2026 (see [[Fair Ordering#Where It Is Now|Fair Ordering]]); Stouka and McMenamin expect no conflict because proposer election is unchanged, and note includers could themselves offer inclusion-only preconfs ([ethresear.ch](https://ethresear.ch/t/future-proofing-preconfirmations/22618)).
- **Builder preconfs** are the one permissionless design measured on mainnet, at small scale: about 1% of validators in Aug 2025 with early evidence of higher block values that its authors call only "an indication" ([ethresear.ch](https://ethresear.ch/t/measuring-validator-economics-under-preconfirmations-early-mainnet-evidence/23066)). I found no 2026 figures.
- **Research focus** has moved toward [[Synchronous Composability Across Rollups|synchronous composability]] (Buterin's sequenced-plus-based blocks, Puffer reporting composability on a based-rollup testnet in that thread) and toward pricing: the SoK calls execution-preconf pricing a hard open problem ([SoK](https://arxiv.org/html/2510.02947)).

## ***Trade-offs & Open Problems***

---

*The deepest tension is between a public schedule, which preconfirmations need, and a secret one, which protects proposers from targeted attacks. The rest is about who really controls the block, who earns from promising early, and how much of this stays permissioned.*

| Choice | Buys | Costs |
|---|---|---|
| Public, fixed lookahead (EIP-7917) | Users know whom to ask; contracts can verify; no honest-poster slashing; no balance grinding | Attackers know whom to DoS, two epochs ahead (see [[Validator Network Anonymity]]) |
| Secret leader election | Proposer can't be targeted before it acts | Preconfers must reveal themselves, defeating the secrecy for their slot |
| Proposer preconfs | Promiser can enforce the promise | Breaks under ePBS unless builders are bound |
| Builder preconfs | Works with today's builder market | Conditional; a few builders win most auctions |
| Gateways | Solo stakers can join without running preconf infra | Concentration, as with MEV-Boost relays |
| Whitelist (Taiko Phase 1) | Always someone available; simple to operate | Permissioned sequencing; chain halts if operators stop |

- **SSLE versus preconfs.** Drake wrote that "Preconfer discovery in the lookahead remains possible with Single Secret Leader Election," and Stouka and McMenamin sketch how: anonymous preconfers prove eligibility in zero knowledge, an overseer sets a deadline to reveal, tips sit in a contract until after the slot, and proposers "require higher preconfirmation tips" ([Drake](https://ethresear.ch/t/based-preconfirmations/17353); [Future-proofing](https://ethresear.ch/t/future-proofing-preconfirmations/22618)). My reading: a preconfer that reveals itself to collect requests gives up the DoS protection SSLE exists for, so the two can coexist only as an individual trade, not a system-wide one. EIP-8449's privacy section shows the same leak appearing even inside a single node.
- **[[Execution Tickets and Attester-Proposer Separation|Attester-proposer separation]].** APS would make execution proposers harder to DoS and reduce the need for SSLE ([EIP-7917](https://eips.ethereum.org/EIPS/eip-7917)), but it forces a trade-off "between a property known as *multi-slot MEV prevention* and *compatibility with preconfirmations*", and just-in-time auctions likely can't support proposer preconfs ([Future-proofing](https://ethresear.ch/t/future-proofing-preconfirmations/22618)).
- **Waiting is worth money.** A proposer that commits early gives up information it would use to extract MEV later. The SoK cites results that eight independent sub-slot auctions cut expected rewards by about 50% (about 74% in the limit), while dependent sub-slot auctions match a single end-of-slot auction, both ignoring tips; proposers also gain by delaying responses to see more of the mempool ([SoK](https://arxiv.org/html/2510.02947)).
- **Fair exchange.** "Given a promise request, a preconfer may collect the preconf tip without sharing the promise to the user" ([Drake](https://ethresear.ch/t/based-preconfirmations/17353)); the SoK notes fair exchange is impossible without a trusted third party, so relays or overseers become trusted ([SoK](https://arxiv.org/html/2510.02947)).
- **Proving a broken promise.** Execution violations need one counterexample; inclusion violations need proof of absence across every relevant block, which is costlier to verify on-chain ([SoK](https://arxiv.org/html/2510.02947)).
- **Collateral.** Restaked collateral risks cascading slashes across protocols; restitution versus deterrence is a design choice (Taiko pays users nothing, mev-commit and ETHGas compensate them).
- **Centralization.** Preconfer competition favours sophisticated operators; the SoK compares gateways to MEV-Boost, where three builders win over 90% of auctions ([SoK](https://arxiv.org/html/2510.02947); newer shares in [[Blockspace Auctions and Builder Markets]]).
- **Bootstrapping.** At 1% opt-in, most of the time there is no preconfer within 12.8 minutes ([[#Worked Example, How Many Opted-In Proposers Are Enough|worked example]]), so production systems start permissioned and must later open up without losing availability.

## ***Resources***

---

*Read Drake's two posts for the ideas, EIP-7917 for the protocol change, the SoK for the map of designs, and Future-proofing for how Ethereum's roadmap interacts with all of it.*

**Specs**
- [EIP-7917: Deterministic Proposer Lookahead](https://eips.ethereum.org/EIPS/eip-7917): Oshitani and Drake, Final; [Oshitani's note on why preconf protocols need it](https://hackmd.io/@linoscope/eip-7917-from-preconf-protocol).
- [EIP-8449: Engine API Proposal Lookahead](https://eips.ethereum.org/EIPS/eip-8449): Kiraly, Draft.
- [EIP-7607: Fusaka](https://eips.ethereum.org/EIPS/eip-7607).
- [Universal Registry Contract](https://eth-fabric.github.io/website/development/l1-components/urc) (Fabric).

**Papers and research posts**
- [Based rollups: superpowers from L1 sequencing](https://ethresear.ch/t/based-rollups-superpowers-from-l1-sequencing/15016), Drake, 2023.
- [Based preconfirmations](https://ethresear.ch/t/based-preconfirmations/17353), Drake, 2023.
- [SoK: Preconfirmations](https://arxiv.org/html/2510.02947), Stouka, McMenamin, Oshitani, Kyriacou, Botha, IEEE ICBC 2026.
- [Future-Proofing Preconfirmations](https://ethresear.ch/t/future-proofing-preconfirmations/22618), Stouka and McMenamin, 2025.
- [Combining preconfirmations with based rollups for synchronous composability](https://ethresear.ch/t/combining-preconfirmations-with-based-rollups-for-synchronous-composability/23863/1), Buterin, 2026.
- [Credibly neutral preconfirmation collateral: the Preconfirmation Registry](https://ethresear.ch/t/credibly-neutral-preconfirmation-collateral-the-preconfirmation-registry/19634), mteam, 2024.
- [Preconfirmation bidding increased block values on Holesky](https://ethresear.ch/t/preconfirmation-bidding-increased-block-values-on-holesky/20190), 2024.
- [Measuring validator economics under preconfirmations](https://ethresear.ch/t/measuring-validator-economics-under-preconfirmations-early-mainnet-evidence/23066), 2025.

**Systems**
- [Taiko preconfirmations](https://docs.taiko.xyz/protocol/preconfirmations) and [Shasta](https://docs.taiko.xyz/protocol/shasta-fork) docs; [L2BEAT's Taiko page](https://ethbeat.org/layer2s/projects/taiko); [The Block on the Aug 2025 launch](https://www.theblock.co/post/366499/based-rollup-taiko-activates-preconfirmations-to-speed-up-its-layer-2-transactions); [Taiko Q3 2025 update](https://paragraph.com/@taiko-labs/taikolights-q3-2025-community-update).
- [Surge](https://www.nethermind.io/blog/surge-a-based-rollup-template-designed-for-ethereums-future) (Nethermind); [Commit-Boost and Fabric announcement](https://www.prnewswire.com/news-releases/taiko-and-fabric--commit-boost-align-to-accelerate-preconfirmations-for-ethereums-based-rollups-302429148.html).
- [Glamsterdam on ethereum.org](https://ethereum.org/roadmap/glamsterdam/) and the [EF Hoodi reschedule post](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule).

## ***Related Notes***

---

*The election this note makes public, the network-level attacks a public schedule invites, and the consensus, ordering and proof machinery preconfirmations sit on.*

- [[Secret Leader Election]] — the opposite choice: hide the schedule; why Whisk stalled and EIP-7917 shipped.
- [[Validator Network Anonymity]] — where a scheduled proposer lives on the network; EIP-8449's preparation leak.
- [[Proof-of-Stake Consensus]] — slots, epochs, stake-weighted proposer selection and ePBS in Glamsterdam.
- [[Verifiable Delay Functions and Randomness Beacons]] — RANDAO, the seed behind the lookahead.
- [[Fair Ordering]] — who decides the order and MEV; FOCIL inclusion lists; Arbitrum's sequencer auctions.
- [[Accountability and BFT Forensics]] — turning a signed, broken promise into slashable evidence.
- [[Authenticated Data Structures]] — Merkle proofs against the beacon root.
- [[Data Availability Sampling]] — where rollups post their data.
- [[Proving Markets and Prover Incentives]] — Taiko's provers, the other half of a based rollup.
- [[Succinct Light Clients]] — how a contract or wallet learns which beacon state to prove against.
- [[Enshrined Proposer-Builder Separation]] — EIP-7732: builders build the payload in-protocol, which is why proposer preconfs need builders bound to them.
- [[Execution Tickets and Attester-Proposer Separation]] — selling future slots outright: how far ahead the owner is known decides which preconfirmations are possible.
- [[Blockspace Auctions and Builder Markets]] — the auction that decides which builder has to honour a preconfirmation.
- [[Restaking and Shared Security]] — reusing stake as collateral, cascading slashes, and why the URC takes ETH only.
- [[Shared Sequencers]] — the non-L1 way to share ordering: Espresso, Astria (shut down Dec 2025) and Compose.
- [[Synchronous Composability Across Rollups]] — atomic calls between L1 and rollups: SCOPE buys a top-of-block preconfirmation, Buterin's design hands the rollup to L1 builders at slot end, the Ethereum Economic Zone's first mainnet transaction (Oct 2026).
- [[Intent-Based Interop and Solvers]] — solvers that fill before origin-chain finality carry the same reorg question.
- [[Fast Confirmation Rules]] — the attester-vote confirmation that comes a slot after a preconfirmation, with a proof under synchrony.
- [[Proposer Boost and Reorg Attacks]] — how a late or withheld L1 block gets reorged, the risk a preconfirmer carries.
- [[Private Order Flow and Protected Transactions]] — private channels and order-flow auctions that route transactions around the public mempool today.
- [[Rollup Escape Hatches and Forced Inclusion]] — the fallback that non-based rollups need, and Taiko's forced queue beside the others.
- [[TEE-Attested Block Building]] — confirmations backed by attested hardware instead of slashable stake.
- Planned: [[Encrypted Mempools and Threshold Decryption]], [[Distributed Validator Technology]].
