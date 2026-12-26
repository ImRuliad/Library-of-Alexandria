---
aliases:
  - Escape Hatch
  - Rollup Escape Hatch
  - Forced Inclusion
  - Forced Transactions
  - Force Inclusion
  - Delayed Inbox
  - Sequencing Window
  - Exodus Mode
  - Desert Mode
  - Priority Mode
  - Exit Window
  - Walkaway Test
tags:
  - distributed-systems
  - infrastructure
  - blockchain
  - ethereum
  - rollups
  - censorship-resistance
  - liveness
  - availability
status: complete
sources:
  - https://docs.arbitrum.io/how-arbitrum-works/deep-dives/forced-transactions
  - https://docs.arbitrum.io/sequencer
  - https://docs.l2beat.com/code_walkthroughs/arbitrum/sequencing.html
  - https://research.arbitrum.io/t/protecting-l3-chains-from-l2-censorship/9500
  - https://docs.optimism.io/stack/transactions/forced-transaction
  - https://docs.optimism.io/stack/rollup/outages
  - https://specs.optimism.io/protocol/derivation.html
  - https://specs.optimism.io/protocol/deposits.html
  - https://specs.optimism.io/protocol/guaranteed-gas-market.html
  - https://rollup-fortress.github.io/uncensored-book/research/optimism-force-inclusion.html
  - https://docs.l2beat.com/code_walkthroughs/scroll/sequencing.html
  - https://docs.scroll.io/en/technology/overview/scroll-upgrades/euclid-upgrade
  - https://docs.lineth.io/protocol/forced-transactions
  - https://docs.lineth.io/protocol/how-to/forced-transactions
  - https://docs.starkware.co/starkex/README-in-spot-trading.html
  - https://forum.zknation.io/t/zip-18-resubmission-of-the-zksync-v31-upgrade/1163
  - https://forum.aztec.network/t/last-resort-liveness-pricing-aztecs-escape-hatch/8427
  - https://ethbeat.org/stages
  - https://ethbeat.org/layer2s/summary
  - https://ethbeat.org/layer2s/risk/sequencing
  - https://ethbeat.org/layer2s/projects/arbitrum
  - https://ethbeat.org/layer2s/projects/base
  - https://ethbeat.org/layer2s/projects/op-mainnet
  - https://ethbeat.org/layer2s/projects/starknet
  - https://ethbeat.org/layer2s/projects/linea
  - https://ethbeat.org/layer2s/projects/zksync-era
  - https://ethbeat.org/layer2s/projects/zksync-lite
  - https://ethbeat.org/layer2s/projects/scroll
  - https://ethbeat.org/layer2s/projects/lighter
  - https://ethbeat.org/layer2s/projects/loopring
  - https://ethbeat.org/layer2s/projects/abstract
  - https://ethbeat.org/layer2s/projects/lens.md
  - https://ethbeat.org/layer2s/projects/taiko
  - https://ethbeat.org/layer2s/projects/aztecnetworkv6.md
  - https://forum.ethbeat.org/t/stages-update-a-high-level-guiding-principle-for-stage-1/338
  - https://eprint.iacr.org/2020/175/20200214:082136
  - https://dicg-workshop.github.io/2022/papers/gorzny.pdf
  - https://arxiv.org/html/2503.23986
  - https://arxiv.org/pdf/2406.16219
  - https://arxiv.org/html/2512.12732
  - https://www.gate.com/learn/articles/practical-limitations-on-forced-inclusion-mechanisms-for-censorship-resistance/4246
  - https://ethresear.ch/t/unstoppable-sequencing-permissionless-batching-for-rollup-resilience/23194
  - https://ethereum-magicians.org/t/how-arbitrums-freezes-send-transactions-from-an-address-without-its-key/30175
  - https://blockworks.com/news/soneium-mainnet-censorship-complaints
  - https://www.theblock.co/post/298062/linea-decentralization-velocore-hack
  - https://basehub.org/architecture/june-2026-block-production-outage/
  - https://docs.chain.link/data-feeds/l2-sequencer-feeds
  - https://docs.aave.com/developers/core-contracts/priceoraclesentinel
  - https://www.zksync.io/blog/zksync-lite-sunset
  - https://www.cryptotimes.io/2026/06/29/loopring-shuts-down-its-dex-disabling-the-trustless-exit-it-pioneered/
  - https://www.cryptotimes.io/2026/12/14/abstract-shutdown-8-74m-and-4132-eth-still-on-pudgy-penguins-layer-2-ahead-of-dec-15-deadline/
  - https://coinstats.app/news/179480fe40887947a45d82033dfdcd7275cc84dc7e54a9618c771dca1039575a_Blast-L2-Shuts-Down-Sets-November-2027-Claim-Deadline/
  - https://www.kucoin.com/news/flash/scroll-dao-approves-shift-to-permissioned-ai-platform-in-2027
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Locks on the Exit|Three Locks on the Exit]]
    - [[#Two Kinds of Censorship Resistance|Two Kinds of Censorship Resistance]]
    - [[#Forced Inclusion, Forced Exit and Escape|Forced Inclusion, Forced Exit and Escape]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#OP Stack, Inclusion as a Derivation Rule|OP Stack, Inclusion as a Derivation Rule]]
    - [[#Arbitrum, Inclusion as a Call Anyone Can Make|Arbitrum, Inclusion as a Call Anyone Can Make]]
    - [[#Worked Example, Draining Arbitrum's Delay Buffer|Worked Example, Draining Arbitrum's Delay Buffer]]
    - [[#ZK Rollups, Process the Queue or Stop|ZK Rollups, Process the Queue or Stop]]
    - [[#Timeouts That Hand Over Control|Timeouts That Hand Over Control]]
    - [[#Freeze and Prove Your Balance|Freeze and Prove Your Balance]]
    - [[#When the Fallback Is a Person or a Bond|When the Fallback Is a Person or a Bond]]
    - [[#The Exit Window, Worked|The Exit Window, Worked]]
    - [[#The Designs Side by Side|The Designs Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*A rollup is usually run by one company's sequencer. An escape hatch is the set of rules on Ethereum that lets a user act, or at least leave, when that sequencer ignores them or disappears. It only works if three separate things hold, and many rollups today are missing at least one.*

- **The three locks.** To leave without the operator you need your transaction **included**, a new state root **posted** that reflects it, and enough **time** before an upgrade can change the rules. Forced inclusion opens only the first lock.
- **How inclusion is forced.** OP Stack chains do it automatically: nodes derive an L2 block from Ethereum after a 12-hour sequencing window, sequencer or not. Arbitrum lets anyone call `forceInclusion` after 24 hours, or as little as 30 minutes if the sequencer keeps misbehaving. Many ZK rollups can only say "process the queue in order, or stop".
- **When the whole operator is gone.** Older app-specific rollups freeze after 7 to 15 days and let users withdraw with a proof of their balance. Newer designs hand block production to anyone after a timeout (Scroll 7 days, ZKsync's Priority Mode 4 days).
- **As of December 26, 2026:** on ETHBEAT's table of 23 rollups, 12 let users self-sequence, but 5 of the 23 still say "cannot withdraw" if the proposer fails, and 12 list no exit window at all ([ETHBEAT](https://ethbeat.org/layer2s/summary)). 2026 also tested hatches in a way nobody designed for: rollups **shutting down**. Loopring's team upgraded its contract and replaced its self-service exit with a team-run payout; Abstract went into limited operation on December 15 with a Priority Mode that can't be activated.

## ***The Problem***

---

*A rollup inherits Ethereum's safety through proofs, but its liveness comes from an operator. The proofs stop the operator stealing from you. They do nothing to make the operator serve you.*

Take the usual promise: "your funds are secured by Ethereum". A fraud proof or validity proof means the operator can't post a false state. It can still do nothing. If the sequencer never includes your withdrawal, no valid state ever contains it, and your money stays in a contract on Ethereum that you can see and can't open.

This isn't hypothetical. A study by Ishmaev and co-authors collected 32 public incidents on 22 rollups between June 2022 and August 2025; 19 were sequencer-related ([Ishmaev et al.](https://arxiv.org/html/2512.12732)). They fall into two groups that need different answers:

| | **Outage** | **Censorship** |
|---|---|---|
| What happens | The sequencer stops for everyone | The sequencer runs and skips you |
| Example | Base halted for 116 minutes on June 25, 2026 and about 20 minutes the next day, from a block-building bug ([Base Hub](https://basehub.org/architecture/june-2026-block-production-outage/)) | Linea paused its sequencer on June 2, 2024 and chose to "censor attacker addresses" after the Velocore hack ([The Block](https://www.theblock.co/post/298062/linea-decentralization-velocore-hack)) |
| In [[Failure Models\|failure-model]] terms | Crash | Byzantine, or at least selective omission |
| Does waiting fix it? | Usually | No |

The Base case also shows what an escape hatch is *not* for. Both halts ended long before Base's 12-hour window would have run out. Hatches are for long outages, targeted censorship and operators who never come back. Ordinary downtime is a job for [[Reliability Patterns|redundancy]].

## ***Foundations***

---

*Three ideas sort out most of the confusion: the exit has three locks and not one, "eventual" and "real-time" censorship resistance are different guarantees, and the word "escape hatch" covers three different mechanisms.*

### Three Locks on the Exit

```mermaid
flowchart LR
    U[User wants out] --> A{1. Inclusion<br/>is my transaction<br/>in the L2 order?}
    A -->|sequencer or<br/>forced inclusion| B{2. State progress<br/>is there a root on L1<br/>that reflects it?}
    B -->|proposer or<br/>self-propose| C{3. Time<br/>can I finish before<br/>the rules change?}
    C -->|exit window| D[Funds on Ethereum]
    A -.->|no path| X[Stuck]
    B -.->|whitelisted proposer gone| X
    C -.->|instant upgrade| X
```

1. **Inclusion.** The transaction must enter the rollup's ordered input. This is the sequencer's lock, and forced inclusion opens it.
2. **State progress.** Ethereum only pays out against a posted state root. If only a whitelisted **proposer** may post roots, a forced withdrawal sits in the L2's history and Ethereum never hears about it. "Self-propose" opens this lock: anyone may post a root, with a bond and a [[Optimistic Oracles and Challenge Windows#Rollup Fault Proofs, the Same Pattern With Days|challenge window]] or a proof.
3. **Time.** The bridge is an [[Upgradeable Contracts and Admin Keys|upgradeable contract]]. If it can be replaced instantly, both other locks can be changed while you wait.

ETHBEAT's risk table shows why these are separate columns. Mantle and Katana are both rated "self sequence" for sequencer failure and "cannot withdraw" for proposer failure ([ETHBEAT](https://ethbeat.org/layer2s/summary)). You can force your transaction in and still be stuck.

### Two Kinds of Censorship Resistance

- **Real-time:** you are included soon because block producers rotate and one of them is honest. Ethereum gets this from a new proposer every slot, and proposed [[Fair Ordering|inclusion lists]] would strengthen it.
- **Eventual (deterministic):** one party may ignore you now, but a rule on Ethereum caps how long.

Centralized rollups have at best the second kind. A decentralized sequencer set has the first and often lacks the second. ETHBEAT's comparison of eight networks concludes: "No system shown here combines both guarantees today" ([ETHBEAT](https://ethbeat.org/layer2s/risk/sequencing)). [[Based Preconfirmations and Proposer Lookahead|Based rollups]] aim for the first by letting Ethereum's own proposers do the sequencing.

Both rest on an assumption worth saying out loud: Ethereum itself must include your L1 transaction. A hatch turns "trust the sequencer" into "trust Ethereum's inclusion".

### Forced Inclusion, Forced Exit and Escape

| Mechanism | What you can force | What must still work | Typical home |
|---|---|---|---|
| **Forced inclusion** | Any L2 transaction | Someone to compute and post state | General-purpose rollups (OP Stack, Arbitrum) |
| **Forced exit** | Only a withdrawal (or a few listed actions) | The operator, or it gets frozen | App rollups (StarkEx, Loopring, Lighter) |
| **Escape** | Payment on Ethereum against the last proven state | Nothing on L2 at all | The same app rollups, after a freeze |

Forced inclusion is the most general, because a transaction can also unwind a loan or close a position first. Escape is the most robust, because it needs nobody. It is also the hardest to offer on a general chain: a balance is easy to prove, but a share of a liquidity pool is spread over several contracts' storage. That is why it stayed in app rollups.

## ***How We Got Here***

---

*Exits came first, because Plasma had nothing else. Rollups made exits rarer by putting data on Ethereum, and the design question moved to inclusion, then to who can post state, then to upgrades. In 2026 it moved again, to what happens when the operator closes the business.*

```mermaid
timeline
    title Rollup escape hatches
    2018-2020 : Plasma relies on mass exits
              : Lower bounds show the cost can't be designed away (Feb 2020)
              : ZK app rollups ship freeze-and-escape
    2022-2023 : Arbitrum and Optimism take transactions through L1
              : Ideal properties paper (Oct 2022)
              : L3 censorship problem posted (Oct 2023)
    2024 : Linea pauses and censors (Jun)
    2025 : Soneium users go around a blacklist (Jan)
         : Stage 1 principle posted (Jan 29)
         : Scroll enforced mode live (Apr 22)
    2026 : Arbitrum council sends messages as another address (Apr, Oct)
         : ZKsync Lite and Loopring close (May, Jun)
         : Blast, Sophon, Abstract wind down (Oct to Dec)
         : Scroll votes to go permissioned (Dec 24)
```

- **Plasma's limit.** Plasma kept transaction data off Ethereum, so when the operator hid data everyone had to leave at once. Dziembowski and co-authors proved that this family of designs always leaves a costly case, a mass exit or a large on-chain data dump by an honest user, with no way to identify and charge the attacker ([ePrint 2020/175](https://eprint.iacr.org/2020/175/20200214:082136)). Rollups post their data on Ethereum, so anyone can rebuild the state and nobody has to run at the first sign of trouble. [[Data Availability Sampling]] covers that side.
- **What a good hatch looks like.** Gorzny, Lin and Derka's 2022 wish list: a user should escape with *any* state and not only token balances, the hatch should be built in and trigger automatically, and a mass exit should stay possible when Ethereum is congested. Of the 18 systems they surveyed, only Fuel v1 could carry the whole rollup state out, and StarkNet left hatches to each app's developers ([Gorzny et al.](https://dicg-workshop.github.io/2022/papers/gorzny.pdf)).
- **A real bypass.** Sony's Soneium, an OP Stack chain, launched on January 14, 2025 and its sequencer blocked memecoin contracts over intellectual property. Users "were able to trigger" inclusion through the OptimismPortal contract on Ethereum ([Blockworks](https://blockworks.com/news/soneium-mainnet-censorship-complaints), paraphrased). I found no published count of how many did.
- **Inclusion becomes a rating rule.** On January 29, 2025 L2BEAT (renamed ETHBEAT in November 2026) proposed that a Stage 1 rollup is one where, bugs aside, the only way to block an L2-to-L1 message indefinitely is to compromise at least 75% of the Security Council. It follows that the chain needs either a forced transaction path or a council minority that can include for you ([forum](https://forum.ethbeat.org/t/stages-update-a-high-level-guiding-principle-for-stage-1/338)).

## ***How It Works***

---

*Every design starts with a queue on Ethereum that the operator can't edit. They differ in what happens when the operator ignores the queue: nodes process it anyway, anyone may push it, the chain stops, or the chain freezes and pays out.*

### OP Stack, Inclusion as a Derivation Rule

*There is no "force" step. An L2 block is defined as a function of Ethereum's history, and that function includes your deposit whether the sequencer mentions it or not.*

A user calls `depositTransaction` on the `OptimismPortal` contract on Ethereum. The event becomes an L2 transaction. The derivation rules then do the work ([spec](https://specs.optimism.io/protocol/derivation.html)):

- Every Ethereum block $E$ maps to an **epoch** of at least one L2 block, and the first L2 block of that epoch must start with all the deposits from $E$.
- The sequencer has a **sequencing window** to post the batch for that epoch: Ethereum blocks $[E, E+W)$, with $W = 3{,}600$ blocks (12 hours) by default.
- If the window closes with no valid batch, every node derives an **empty batch**: a block with the deposits and nothing else.

$$
t_{\text{included}} \le t_E + W \cdot 12\,\text{s} = t_E + 12\ \text{h}
$$

*In words:* a deposit is on the L2 chain at most 12 hours after its Ethereum block, even if the sequencer never returns. In normal running it lands within the 30-minute limit on how far L2 time may drift from its L1 origin ([Optimism docs](https://docs.optimism.io/stack/transactions/forced-transaction)).

*Example (my times):* the sequencer goes silent at 09:00. Bob deposits a withdrawal transaction at 10:00. At 22:00 the window for the 10:00 Ethereum block closes and every node derives the block holding Bob's transaction. If the sequencer had come back at 14:00, it would first have produced deposit-only blocks, one per Ethereum block, to catch up.

The cost of this rule is a **reorg**. If the sequencer kept taking transactions but failed to post them for 12 hours, those soft-confirmed blocks are dropped and replaced ([Optimism docs](https://docs.optimism.io/stack/rollup/outages)). Some details matter in practice:

- **You pay on Ethereum.** L2 gas for a deposit is bought by burning L1 gas, priced by its own EIP-1559 style market, with at most 20 million L2 gas of deposits per Ethereum block and a target of 2 million ([spec](https://specs.optimism.io/protocol/guaranteed-gas-market.html)). That cap is what keeps the forced lane from flooding the chain, and it is also the ceiling on a mass exit.
- **Included doesn't mean succeeded.** A deposit that fails is "always included" with a failed receipt, and any ETH minted with it stays minted ([spec](https://specs.optimism.io/protocol/deposits.html)).
- **Contracts are aliased.** A deposit from an L1 contract shows up on L2 from a shifted address, so a contract on one side can't impersonate a contract on the other. Ordinary accounts keep their address.

### Arbitrum, Inclusion as a Call Anyone Can Make

*Messages wait in a delayed inbox. After a delay, anyone can call one function that puts the message, and everything queued before it, into the official order.*

```mermaid
sequenceDiagram
    participant U as User
    participant I as Delayed Inbox (L1)
    participant S as Sequencer
    participant Q as Sequencer Inbox (L1)
    participant N as Any L2 node
    U->>I: sendL2Message(signed withdrawal)
    I->>I: append to queue, hash-chained
    S--xQ: no batch reads the message
    Note over U,Q: wait min(24 h, delay buffer)
    U->>Q: forceInclusion(up to my message)
    Q->>Q: append to the official order
    N->>Q: read order, execute the withdrawal
    Note over U,N: then wait out the challenge period to claim on L1
```

The rules, from Arbitrum's docs ([forced transactions](https://docs.arbitrum.io/how-arbitrum-works/deep-dives/forced-transactions)):

- **The sequencer can delay the queue but can't skip or reorder it.** Each message is hashed onto the previous one, so reading message 7 means reading 1 to 6.
- **Eligibility** is counted in Ethereum blocks: the current block must exceed the message's block plus $\min(\text{delayBlocks}, \text{delayBuffer})$. On Arbitrum One `delayBlocks` is 7,200 (24 hours).
- **The delay buffer** (the censorship timeout that came with BoLD) shrinks that wait for a repeat offender. It starts at 14,400 blocks (48 hours), loses every block of delay beyond a 150-block (30-minute) threshold, and regains one block for every 20 that pass. It never falls below the threshold.
- **You pay Ethereum gas twice,** once to send and once to force.
- **Processed doesn't mean executed.** If the nonce has moved, the fee cap is too low or the balance is short, the transaction is dropped with no receipt.

The buffer exists because of what delay does to disputes. If each move in a [[Optimistic Oracles and Challenge Windows#Rollup Fault Proofs, the Same Pattern With Days|fault-proof game]] could be held up for 24 hours, a 50-move game would lose 50 days ([Arbitrum docs](https://docs.arbitrum.io/sequencer)). Ed Felten had raised the problem in October 2023 for chains that settle on Arbitrum itself, where a hostile L2 sequencer could keep delaying one side of an L3 dispute ([forum](https://research.arbitrum.io/t/protecting-l3-chains-from-l2-censorship/9500)). A chain on top of a rollup inherits this in full: if the parent's sequencer is down, its block count stops, and the child's force-inclusion clock stops with it.

### Worked Example, Draining Arbitrum's Delay Buffer

*My arithmetic, using the documented rule. The Arbitrum One sequencer goes silent with a full buffer, and a user sends a new message the moment the previous one has been forced.*

$$
b_{k+1} = \max\!\big(150,\ \min(14400,\ b_k + 0.05\,\Delta - \max(0, d_k - 150))\big), \qquad w_k = \min(7200, b_k)
$$

*In words:* before each message, add 5% of the blocks that passed ($\Delta$), subtract however much the last message was delayed ($d_k$) beyond 30 minutes, and keep the result between the floor and the cap. The wait $w_k$ is the smaller of the buffer and 24 hours.

| Message | Sent at | Buffer (blocks) | Wait | Forced at |
|---|---|---|---|---|
| 1 | 0 h | 14,400 | 24 h | 24.0 h |
| 2 | 24.0 h | 7,709 | 24 h | 48.0 h |
| 3 | 48.0 h | 1,018 | 3.4 h | 51.4 h |
| 4 | 51.4 h | 199 | 40 min | 52.1 h |
| 5 | 52.1 h | 159 | 32 min | 52.6 h |

So the first two waits cost a full day each and the third a few hours, and from then on the chain runs through Ethereum with a delay near 30 minutes. A sequencer that wants its 24 hours back has to behave: the buffer refills one day for every 20 days without long delays.

### ZK Rollups, Process the Queue or Stop

*A validity-proof rollup can make the L1 contract refuse any new state that ignores the queue. This can't make the operator act. It means the operator can't act for others while ignoring you.*

Chaliasos, Firsov and Livshits formalized this rule as "guaranteed processing": when a new state is finalized and the forced queue isn't empty, the head of the queue must be processed and removed. If the L2 makes progress at all, every forced transaction is eventually handled ([CCS '25](https://arxiv.org/pdf/2406.16219)). In practice there are weaker versions:

- **ZKsync's shared stack:** sequencers "cannot selectively skip transactions but can stop processing the queue entirely" ([ETHBEAT](https://ethbeat.org/layer2s/projects/zksync-era)). The operator can also switch on a **transaction filterer** with no delay, which can censor L1-to-L2 messages.
- **Taiko Alethia:** a forced inclusion becomes due after 9 minutes 36 seconds, and a proposer must process up to ten due requests before proposing anything else. Only a whitelisted operator can propose, and there is no fallback, so a stop is a stop for everyone ([ETHBEAT](https://ethbeat.org/layer2s/projects/taiko)).
- **Linea (designed, not live):** each forced transaction gets a deadline block. The contract keeps a rolling hash of all forced transactions, and a proof that misses a deadline reverts, so the chain can't finalize. The operator may also prove that a transaction is *invalid*, for reasons that include a deny-listed address. The docs say the feature is "not yet live" ([docs](https://docs.lineth.io/protocol/forced-transactions)).

Stopping is a real deterrent for a business that earns fees. It is no help against an operator who has already decided to leave. That needs a timeout.

### Timeouts That Hand Over Control

*If the queue isn't served for long enough, the right to produce blocks passes to anyone.*

- **Scroll, enforced batch mode (live since April 22, 2025).** If no batch is finalized, or no queued message processed, for the configured time, anyone may call `commitAndFinalizeBatch` with a ZK proof. The first such call reverts unfinalized batches and locks the regular sequencer out until the contract's owner turns the mode off (since June 2026 that owner is the team's own multisig) ([code walkthrough](https://docs.l2beat.com/code_walkthroughs/scroll/sequencing.html)). ETHBEAT gives the delay as 7 days ([ETHBEAT](https://ethbeat.org/layer2s/projects/scroll)).
- **ZKsync, Priority Mode (v31 contracts, late 2026).** If the oldest queued transaction waits 4 days, anyone can call `activatePriorityMode()`. From then on batches may hold only queue transactions, and anyone can commit, prove and execute one in a single step. It is opt-in and covers only chains on the newer ZKsync OS that settle directly on Ethereum ([ZIP-18](https://forum.zknation.io/t/zip-18-resubmission-of-the-zksync-v31-upgrade/1163)).

A handover is only as good as the number of people able to use it. Someone has to run a prover, rebuild the state from Ethereum's data and pay for it (see [[Proving Markets and Prover Incentives]]).

### Freeze and Prove Your Balance

*The app-rollup answer: if the operator misses a deadline, stop the rollup for good and pay everyone from the last proven state.*

StarkEx is the cleanest example ([StarkWare docs](https://docs.starkware.co/starkex/README-in-spot-trading.html)):

1. The user calls `fullWithdrawalRequest` on Ethereum.
2. The operator has a grace period, 7 days by default, to pay or prove the request invalid.
3. If it does neither, anyone calls `freezeRequest`. No more state updates are accepted.
4. Users submit a Merkle proof of their vault against the frozen root ([[Authenticated Data Structures]]) and withdraw.

ZKsync Lite calls the frozen state **exodus mode** and Lighter calls it **desert mode**, both after 14 days; Loopring's **withdrawal mode** took 15 ([Lite](https://ethbeat.org/layer2s/projects/zksync-lite), [Lighter](https://ethbeat.org/layer2s/projects/lighter), [Loopring](https://ethbeat.org/layer2s/projects/loopring)).

**Why general rollups rarely offer this.** An ERC-20 balance lives inside a token contract, and a pool share inside another contract that holds the tokens. Figueira and co-authors at Zircuit propose **resolver** contracts: small L1 programs that say, for a given app, which storage slots prove what a user owns. Tokens get default resolvers; a Uniswap v2 position needs one that reads the pool's reserves and share supply and works out the user's cut. They also name the price. After anyone escapes, L1 holds less than L2's books say, so restarting the chain probably needs a hard fork ([arXiv 2503.23986](https://arxiv.org/html/2503.23986)). The paper has design walkthroughs and no measured gas costs.

### When the Fallback Is a Person or a Bond

- **Starknet, a council minority.** Users can log a message on Ethereum but "can't force them". If the sequencer ignores it, 3 of the 12 Security Council members can post a proven state that includes it. The threshold is low so that a few honest members are enough. ETHBEAT lists the inclusion delay as unbounded, because "the contact and response process has no protocol deadline" ([ETHBEAT](https://ethbeat.org/layer2s/projects/starknet)).
- **Aztec, a priced hatch.** Aztec has over 3,000 sequencers and no L1 queue. About every three days a randomly drawn candidate may propose blocks without the committee. Joining the candidates takes a bond of 332 million AZTEC and costs a 1.66 million tax even on success; a drawn proposer who doesn't deliver loses 9.6 million ([design post](https://forum.aztec.network/t/last-resort-liveness-pricing-aztecs-escape-hatch/8427); [ETHBEAT](https://ethbeat.org/layer2s/projects/aztecnetworkv6.md)). The bond is set at the estimated loss from buying enough stake to control a committee, so the hatch is never the cheaper attack. That also puts it far out of an ordinary user's reach.

### The Exit Window, Worked

*An upgrade delay is only useful if it is longer than the time it takes to leave.*

$$
\text{exit window} = D_{\text{upgrade}} - D_{\text{inclusion}} - D_{\text{state}}
$$

*In words:* from the day an unwanted upgrade is announced, subtract the longest time a hostile operator can hold your transaction, and the time until Ethereum accepts the state that contains it. What's left is how long you have to notice and decide. If it's zero or negative, the notice period is decoration.

*Example, Arbitrum One's regular upgrade path,* from ETHBEAT's delays ([ETHBEAT](https://ethbeat.org/layer2s/projects/arbitrum)):

| Piece | Time |
|---|---|
| L2 timelock 8 d + outbox challenge 6 d 8 h + L1 timelock 3 d | 17 d 8 h |
| Forced inclusion | − 1 d |
| Challenge period for the user's own withdrawal | − 6 d 8 h |
| **Left for the user** | **10 d** |

That matches the 10-day window ETHBEAT lists; the subtraction is my reconstruction. Starknet's works the same way: an 8-day delay less an assumed day for the council minority leaves 7. The emergency path skips all of it: 9 of 12 Security Council members can upgrade at once.

ETHBEAT also adds up a harsher case, where the regular proposers stop too and the user must post the state themselves ([ETHBEAT](https://ethbeat.org/layer2s/risk/sequencing)):

| Chain | Inclusion | State | Worst-case exit |
|---|---|---|---|
| Base | 12 h | 5 d (with a ZK proof) | 5 d 12 h |
| Arbitrum One | 1 d | 14 d 18 h | 15 d 18 h |
| OP Mainnet | 12 h | 20 d 15 h | 21 d 3 h |
| Starknet | Unbounded | Unbounded | Unbounded |

Forced inclusion is the small number in every finite row. Proving state is the slow part.

**The delay isn't enough by itself.** The CCS paper found a trap in upgrades that change who is allowed to transact. If a new blacklist takes effect while a blacklisted user's transaction is at the head of a must-process queue, the queue can never advance and the rollup freezes. Its fix is a sequence: announce, keep accepting forced transactions for a set time, close the queue, **drain it**, and only then upgrade. The authors say ZKsync Era's design had this flaw before it was deployed and that they worked with the team on it ([CCS '25](https://arxiv.org/pdf/2406.16219)). It is the same discipline as finishing in-flight work before a [[Reconfiguration]].

### The Designs Side by Side

| Chain | If the sequencer ignores you | Longest wait | If the proposer stops | Regular exit window |
|---|---|---|---|---|
| **Base, OP Mainnet** | Nodes derive your deposit | 12 h | Self-propose | None |
| **Arbitrum One** | Anyone calls `forceInclusion` | 24 h, down to 30 min | Self-propose | 10 d |
| **Scroll** | Anyone may produce batches | 7 d | Self-propose (needs a prover) | None |
| **ZKsync Era** | Queue in order, or everything stops | No limit | Replace it through governance | 5 d |
| **Starknet** | 3 of 12 council members | No limit | Council minority | 7 d |
| **Linea** | No live path; in theory anyone can take over the operator role after 6 months | 6 months | Withdrawals frozen | None |
| **Lighter** (app) | Freeze, then prove your balance | 14 d | Escape | None |
| **Aztec v6** | Wait for an honest committee, or the bonded hatch | No limit | Self-propose | Not upgradeable |

Sources: ETHBEAT's [summary](https://ethbeat.org/layer2s/summary) and project pages, read December 26, 2026. "None" means contracts can be upgraded with no on-chain delay.

## ***Where It Is Now***

---

*As of December 26, 2026. Forced inclusion is common, complete exits are not, and this year's shutdowns showed that a hatch the operator can remove is a courtesy.*

**The count.** Of the 23 rollups on ETHBEAT's summary ([ETHBEAT](https://ethbeat.org/layer2s/summary), my tally):

| If the sequencer fails | Rollups | | If the proposer fails | Rollups |
|---|---|---|---|---|
| Self sequence | 12 | | Self propose | 13 |
| Force via L1 | 3 | | Cannot withdraw | 5 |
| Enqueue via L1 (can't force) | 5 | | Governance replaces it | 3 |
| Log via L1 (can't force) | 1 | | Council minority | 1 |
| No mechanism | 1 | | Escape hatch | 1 |
| Decentralized sequencers | 1 | | | |

Twelve list no exit window, including Base and OP Mainnet. An earlier snapshot points the same way: of 129 projects in July 2025, 86% could be upgraded instantly and 50% relied on whitelisted proposers ([Ishmaev et al.](https://arxiv.org/html/2512.12732)).

**2026 was the year rollups closed.** A closing operator is a new test. The chain is healthy and nobody is hostile, but the servers are going off.

| Rollup | What happened | Could users leave on their own? |
|---|---|---|
| **ZKsync Lite** | Blocks stopped May 4; exodus mode was switched on May 12 and balances moved to an L1 claim contract | Yes: Merkle claims anyone can build from published data ([ZKsync](https://www.zksync.io/blog/zksync-lite-sunset), [ETHBEAT](https://ethbeat.org/layer2s/projects/zksync-lite)) |
| **Loopring** | On June 29 a 2-of-3 multisig upgraded the exchange contract with no delay | No longer. Only team-controlled addresses can move assets; balances under \$10 are excluded. The team called it "more centralized than the original self-custody exit mechanism" ([Crypto Times](https://www.cryptotimes.io/2026/06/29/loopring-shuts-down-its-dex-disabling-the-trustless-exit-it-pioneered/), [ETHBEAT](https://ethbeat.org/layer2s/projects/loopring)) |
| **Blast** | Standard withdrawals closed October 26 | Claims through L1 contracts until November 4, 2027 ([CoinStats](https://coinstats.app/news/179480fe40887947a45d82033dfdcd7275cc84dc7e54a9618c771dca1039575a_Blast-L2-Shuts-Down-Sets-November-2027-Claim-Deadline/)) |
| **Abstract** | In "limited operational mode" since December 15; no final date | Only while the operator runs it. Priority Mode "cannot be activated on Abstract". About \$7.17 million was still there ([ETHBEAT](https://ethbeat.org/layer2s/projects/abstract)) |
| **Scroll** | The DAO approved turning it into a permissioned AI network; planned for January 6, 2027 | Users are told to move assets by January 1 ([KuCoin News](https://www.kucoin.com/news/flash/scroll-dao-approves-shift-to-permissioned-ai-platform-in-2027)). Scroll had already dropped to Stage 0 after replacing its 9-of-12 council with a 3-of-4 team multisig on June 1 ([ETHBEAT](https://ethbeat.org/layer2s/projects/scroll)) |

Loopring is the sharpest case. It had the textbook hatch: a forced withdrawal, a 15-day deadline and Merkle exits. But two signatures could replace the contract with no notice, so the hatch lasted only as long as the team wanted it. Before Abstract's date, Yuga Labs' Quit warned that about 4,132 ETH there sat in a shared ZKsync contract that Abstract's own multisig can't move, so recovering it after a full stop would need a ZKsync governance upgrade ([Crypto Times](https://www.cryptotimes.io/2026/12/14/abstract-shutdown-8-74m-and-4132-eth-still-on-pudgy-penguins-layer-2-ahead-of-dec-15-deadline/)). That is one person's analysis, made before the deadline.

**The inbox works in both directions.** The channel that lets a user act without the sequencer also lets a council act without the user. On April 21, 2026 Arbitrum's Security Council moved 30,765 ETH from the KelpDAO attacker's address, and on October 30 it moved about 8,425 ETH and 74.6 million ARB from an address tied to the Binance theft. For October's, it briefly swapped the Inbox contract for a version that names the target address as sender, sent an unsigned message and swapped it back ([Ethereum Magicians](https://ethereum-magicians.org/t/how-arbitrums-freezes-send-transactions-from-an-address-without-its-key/30175)). It is a [[Stablecoin Freezes and Issuer Blacklists|freeze]] at the level of the chain. It needed the instant upgrade path, the same lock that decides whether users can exit.

## ***Trade-offs & Open Problems***

---

*Shorter delays help users and hurt operators who have honest outages. Beyond tuning, the open problems are being included without succeeding, exits that don't scale, and hatches nobody practices using.*

| Choice | You gain | You give up |
|---|---|---|
| Short forcing delay | Fast relief from censorship | Honest outages reorg soft-confirmed blocks sooner |
| Automatic (derivation) | No second transaction, nothing to call | Every node must follow the L1 rule exactly |
| Must-process queue | The operator can't serve others while ignoring you | One poisoned entry can stop the chain |
| Freeze and escape | Works with no operator at all | The rollup is over; complex positions are hard to prove |
| Low-threshold council | Cheap and flexible | No deadline, and you need to reach a person |
| Instant upgrades | Fast bug fixes | Every other guarantee on this page |

- **Included but useless.** init4's 2024 critique: a censor doesn't have to keep you out, only make your transaction fail. A sequencer that sees a forced withdrawal from a lending market can borrow all the liquidity just before it, let it revert, and repay a moment later. Their conclusion is that forced inclusion is never sufficient on chains with rich shared state ([init4](https://www.gate.com/learn/articles/practical-limitations-on-forced-inclusion-mechanisms-for-censorship-resistance/4246)). It guarantees *a* position and not a *good* one, which is the subject of [[Fair Ordering]]. Simple transfers and withdrawals of your own balance are far less exposed.
- **It doesn't scale to everyone.** A forced transaction skips batching, so each pays its own way on Ethereum. One estimate puts a 10-million-user exit at about \$1 billion, assuming 250,000 gas each, 100 gwei and \$4,000 ETH. The same post proposes letting anyone post *batches*, so a dead sequencer leaves a slower chain and not a queue of individual exits; the main objection was the cost of scanning all of Ethereum's data for them ([ethresear.ch, Oct 2025](https://ethresear.ch/t/unstoppable-sequencing-permissionless-batching-for-rollup-resilience/23194)).
- **Fairness during an outage.** While the sequencer is down, only people who know how to use L1 can act, which would let them liquidate everyone else. Lending apps can read a sequencer uptime feed and hold off until a grace period has passed; Chainlink's sample code uses one hour ([Chainlink](https://docs.chain.link/data-feeds/l2-sequencer-feeds)), and Aave's price sentinel blocks borrowing and liquidations meanwhile ([Aave](https://docs.aave.com/developers/core-contracts/priceoraclesentinel)). A forced transaction can therefore meet an app in its paused state.
- **Lawful blocking against guaranteed inclusion.** Linea's design rejects deny-listed addresses and ZKsync's filterer can block messages, and Arbitrum's Inbox has an allowlist and a pause switch that the chain owner controls. The OP Stack derivation rule has no filtering step. Expect more of this argument as rollups court regulated assets.
- **Hatches are untested.** An unused recovery path is an unverified one, the same lesson as [[Backup and Point-in-Time Recovery|backups nobody restores]]. Scroll's own docs say its permissionless mode would need manual steps to recover nodes ([Scroll](https://docs.scroll.io/en/technology/overview/scroll-upgrades/euclid-upgrade)). I found no published drill on a mainnet, and no measurement of how often forced inclusion is used.
- **No rule for closing down.** Stage ratings ask whether a hostile or absent operator can trap you. This year's cases suggest another question: what has to stay on Ethereum, and for how long, when the operator leaves politely?

**A checklist before you put money on a rollup:**

1. If the sequencer ignores me, is there a deadline, and who enforces it?
2. If the company disappears, who can post state, and could I actually run that software?
3. How much notice do I get before an upgrade, after subtracting 1 and the withdrawal delay?
4. Who can upgrade with no notice, and how many people is that?
5. Is my position a plain balance, or something only an app contract can unwind?

## ***Resources***

---

*Protocol docs and specs first, then ETHBEAT's per-chain assessments, then the research, then news for the 2026 events.*

- **Arbitrum:** [Forced transactions](https://docs.arbitrum.io/how-arbitrum-works/deep-dives/forced-transactions) (the best single walkthrough of a hatch), [Sequencer and censorship timeout](https://docs.arbitrum.io/sequencer), [code walkthrough](https://docs.l2beat.com/code_walkthroughs/arbitrum/sequencing.html), [Protecting L3 chains from L2 censorship](https://research.arbitrum.io/t/protecting-l3-chains-from-l2-censorship/9500) (Oct 2023)
- **OP Stack:** [Derivation spec](https://specs.optimism.io/protocol/derivation.html), [Deposits](https://specs.optimism.io/protocol/deposits.html), [Guaranteed gas market](https://specs.optimism.io/protocol/guaranteed-gas-market.html), [Forced transactions](https://docs.optimism.io/stack/transactions/forced-transaction), [Outages](https://docs.optimism.io/stack/rollup/outages), [Uncensored Book on force inclusion](https://rollup-fortress.github.io/uncensored-book/research/optimism-force-inclusion.html)
- **ZK rollups:** [Scroll walkthrough](https://docs.l2beat.com/code_walkthroughs/scroll/sequencing.html) and [Euclid upgrade](https://docs.scroll.io/en/technology/overview/scroll-upgrades/euclid-upgrade), [Linea forced transactions](https://docs.lineth.io/protocol/forced-transactions), [ZIP-18 (Priority Mode)](https://forum.zknation.io/t/zip-18-resubmission-of-the-zksync-v31-upgrade/1163), [StarkEx escape](https://docs.starkware.co/starkex/README-in-spot-trading.html), [Pricing Aztec's Escape Hatch](https://forum.aztec.network/t/last-resort-liveness-pricing-aztecs-escape-hatch/8427)
- **ETHBEAT (formerly L2BEAT):** [Summary](https://ethbeat.org/layer2s/summary), [Sequencing comparison](https://ethbeat.org/layer2s/risk/sequencing), [Stages](https://ethbeat.org/stages), [Stage 1 principle](https://forum.ethbeat.org/t/stages-update-a-high-level-guiding-principle-for-stage-1/338)
- **Papers:** [Chaliasos et al., Towards a Formal Foundation for Blockchain ZK Rollups](https://arxiv.org/pdf/2406.16219) (CCS 2025); [Figueira et al., A Practical Rollup Escape Hatch Design](https://arxiv.org/html/2503.23986) (2025); [Ishmaev et al., Ethical Risk Analysis of L2 Rollups](https://arxiv.org/html/2512.12732); [Gorzny et al., Ideal Properties of Rollup Escape Hatches](https://dicg-workshop.github.io/2022/papers/gorzny.pdf) (2022); [Dziembowski et al., Exploring the Limits of Plasma](https://eprint.iacr.org/2020/175/20200214:082136) (2020)
- **Critiques and proposals:** [init4, Practical Limitations on Forced Inclusion](https://www.gate.com/learn/articles/practical-limitations-on-forced-inclusion-mechanisms-for-censorship-resistance/4246) (Sep 2024), [Unstoppable Sequencing](https://ethresear.ch/t/unstoppable-sequencing-permissionless-batching-for-rollup-resilience/23194) (Oct 2025)

## ***Related Notes***

---

*Who orders the transactions, who proves the state, and who can change the contract: the three locks each have a note of their own.*

- [[Shared Sequencers]] — the sequencer's job, and attempts to stop it being one company.
- [[Based Preconfirmations and Proposer Lookahead]] — rollups sequenced by Ethereum, which aim to need no hatch.
- [[Upgradeable Contracts and Admin Keys]] — the third lock: who can change the bridge, and with how much notice.
- [[Optimistic Oracles and Challenge Windows]] — the challenge period that makes up most of an exit's length.
- [[Fair Ordering]] — inclusion lists on Ethereum, and why position matters as much as inclusion.
- [[Proving Markets and Prover Incentives]] — who would generate proofs if the operator left.
- [[Synchronous Composability Across Rollups]] — designs that keep a privileged sequencer and add forced inclusion as the fallback.
- [[Stablecoin Freezes and Issuer Blacklists]] — blocking at the token level, where no inclusion rule helps.
- [[Intent-Based Interop and Solvers]] — the fast way out while everything is working.
- [[Data Availability Sampling]] — why users can rebuild the state without the operator.
- [[Authenticated Data Structures]] — the Merkle proofs behind every escape claim.
- [[Offchain Resolution and CCIP-Read Gateways]] — reading rollup state on Ethereum through the same posted roots.
- [[Failure Models]] — crash against Byzantine, the split between outage and censorship.
- [[Reconfiguration]] — draining in-flight work before changing the rules.
- [[Backup and Point-in-Time Recovery]] — recovery paths have to be rehearsed.
- [[TEE-Attested Block Building]] — proving a sequencer or batch poster follows its rules, which still can't show what it dropped.
- [[Verifier's Dilemma and Watcher Incentives]] — the other rollup safety net that depends on somebody acting: people who check the results.
- Planned: [[Cross-Chain Bridge Security]].
