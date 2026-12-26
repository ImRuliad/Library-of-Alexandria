---
tags:
  - distributed-systems
  - consensus
  - byzantine
  - quorums
  - proof-of-stake
  - ethereum
  - cometbft
  - slashing
status: complete
sources:
  - https://arxiv.org/pdf/2003.03052
  - https://eth2book.info/latest/part2/consensus/casper_ffg
  - https://eth2book.info/latest/part2/building_blocks/committees/
  - https://ethereum.org/fr/developers/docs/consensus-mechanisms/pos/gasper.md
  - https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/weak-subjectivity/
  - https://ethereum.org/roadmap/single-slot-finality/
  - https://ethereum.org/roadmap/beacon-chain.md
  - https://ethereum.github.io/consensus-specs/electra/beacon-chain/
  - https://chorus.one/reports-research/ethereums-pectra-upgrade-slashing-explained
  - https://blog.stake.fish/ethereum-validator-consolidation-2026/
  - https://blockworks.co/news/ethereum-devs-finality-issue
  - https://arxiv.org/pdf/2009.04987
  - https://arxiv.org/pdf/1807.04938
  - https://docs.cosmos.network/cometbft/next/spec/consensus/Proposer-Selection
  - https://docs.cosmos.network/cometbft/next/spec/abci/Methods.md
  - https://docs.cosmos.network/cometbft/next/spec/consensus/Byzantine-Consensus-Algorithm
  - https://docs.cosmos.network/sdk/latest/modules/slashing/README.md
  - https://cosmos.network/blog/the-cosmos-stack-roadmap-2026
  - https://github.com/cometbft/cometbft/releases/tag/v0.39.0
  - https://github.com/cometbft/cometbft/releases/tag/v0.40.0
  - https://github.com/cometbft/cometbft/releases
  - https://arxiv.org/abs/1710.09437
  - https://arxiv.org/abs/2010.06785
  - https://arxiv.org/pdf/2307.15561
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2025.43
  - https://helius.dev/blog/alpenglow
  - https://coincub.com/price-prediction/solanas-alpenglow-upgrade-is-live/
  - https://arxiv.org/html/2508.10862v6
  - https://github.com/ethereum/ethereum-org-website/issues/19895
  - https://www.theblock.co/news/ecosystems/2026-11-27-ethereum-devs-schedule-glamsterdam-upgrade-hoodi-447051
  - https://blog.ethereum.org/2026/10/22/glamsterdam-hoodi-delay
  - https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule
  - https://ethereum.org/roadmap/glamsterdam/
  - https://eips.ethereum.org/EIPS/eip-8390
  - https://thedefiant.io/news/blockchains/ethereum-s-glamsterdam-goes-live-on-final-testnet
  - https://etherworld.co/ethereum-protocol-update-acde-251/
created: 2026-11-29
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Stake as Voting Power|Stake as Voting Power]]
    - [[#Why Two Thirds of Stake|Why Two Thirds of Stake]]
    - [[#Accountable Safety|Accountable Safety]]
    - [[#Nothing at Stake, Long-Range Attacks and Weak Subjectivity|Nothing at Stake, Long-Range Attacks and Weak Subjectivity]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Tendermint and CometBFT: BFT With Voting Power|Tendermint and CometBFT: BFT With Voting Power]]
    - [[#Proposer Selection by Stake|Proposer Selection by Stake]]
    - [[#Changing the Validator Set|Changing the Validator Set]]
    - [[#Ethereum: A Finality Gadget on Top of a Fork Choice|Ethereum: A Finality Gadget on Top of a Fork Choice]]
    - [[#Committees: Not Everyone Votes on Everything|Committees: Not Everyone Votes on Everything]]
    - [[#Slashing: Turning Evidence Into Punishment|Slashing: Turning Evidence Into Punishment]]
    - [[#The Inactivity Leak: Liveness Under Mass Outage|The Inactivity Leak: Liveness Under Mass Outage]]
    - [[#Weighted Committees and Weight Reduction|Weighted Committees and Weight Reduction]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Proof-of-stake (PoS) consensus is [[Byzantine Fault Tolerance|BFT consensus]] where votes are weighted by locked money instead of counted per machine, and where the protocol can prove who cheated and destroy their deposit. The quorum math is the familiar "more than two thirds", but measured in stake, and the validator set changes every few blocks or every epoch.*

- **Votes are stake.** A block or checkpoint commits when validators holding more than $2/3$ of total stake sign it. Safety assumes less than $1/3$ of *stake*, not of machines, is Byzantine ([CometBFT spec](https://docs.cosmos.network/cometbft/next/spec/consensus/Byzantine-Consensus-Algorithm); [Gasper](https://arxiv.org/pdf/2003.03052)). This is [[Weighted and Dynamic Quorums|weighted quorums]] where the weights are money.
- **Accountable safety.** If two conflicting blocks are ever finalized, at least $1/3$ of stake must have signed contradictory votes, and those signatures are evidence that the chain can use to slash them ([eth2book](https://eth2book.info/latest/part2/consensus/casper_ffg)). Classic BFT only says "safety holds if $f < n/3$"; PoS adds "and if it breaks, we know whom to blame".
- **Two production families.** CometBFT (formerly Tendermint) finalizes every block with a PBFT-style protocol among a few hundred validators ([Buchman, Kwon, Milosevic](https://arxiv.org/pdf/1807.04938)). Ethereum runs a longest-chain-like fork choice (LMD-GHOST) and a finality gadget (Casper FFG) on top, with hundreds of thousands of validators split into committees ([Gasper, 2020](https://arxiv.org/pdf/2003.03052)).
- **Membership is part of the state.** Validators join, leave, change stake and get jailed through the chain's own transactions, so every [[Reconfiguration]] is ordered by the consensus it affects. CometBFT applies a change two heights later; Ethereum rate-limits entries and exits per epoch.
- **Where it is now (Nov 2026):** Ethereum has about 823,000 active validators holding about 43.8M ETH (Oct 22, 2026), down 24% in validator count since mid-2025 because of Pectra's 2,048 ETH consolidation ([stakefish](https://blog.stake.fish/ethereum-validator-consolidation-2026/)); finality still takes about 15 minutes and seconds-level finality (Minimmit) is a roughly 2029 target ([ethereum.org issue, Nov 2026](https://github.com/ethereum/ethereum-org-website/issues/19895)). Solana switched to stake-weighted Votor finality on Oct 21, 2026 ([Helius](https://helius.dev/blog/alpenglow)).

## ***The Problem***
---
*Classic BFT needs a known list of $3f + 1$ replicas. An open network has no list, and anyone can spin up a thousand identities, so "one node, one vote" collapses.*

[[Byzantine Fault Tolerance]] protocols like PBFT and HotStuff count replicas. That works when an operator decides who the replicas are. In an open system the attacker can create as many nodes as it likes (a Sybil attack), so any threshold on node count is meaningless.

There are four broad answers:

| Answer | What a vote costs | Example | Vault note |
|---|---|---|---|
| Proof of work | Burned energy | Bitcoin | — |
| Proof of stake | Locked, slashable money | Ethereum, Cosmos, Solana | this note |
| Proof of space (and time) | Allocated disk, plus a verifiable delay function as a clock ([[Verifiable Delay Functions and Randomness Beacons]]) | Chia, Spacemesh | [[Proofs of Space and Depth-Robust Graphs]] |
| Per-node trust | Reputation; each node picks whom to trust | Stellar, XRP Ledger | [[Heterogeneous Quorum Systems]] |

Proof of stake keeps the BFT quorum machinery but changes what is counted. That creates four new problems a datacenter BFT system never faces:

1. **Weights change constantly.** Stake is bonded, unbonded, delegated and slashed every block, so the quorum system is reconfigured continuously ([[Reconfiguration]]).
2. **Scale.** Ethereum had about 1.09M validators in August 2025 ([stakefish](https://blog.stake.fish/ethereum-validator-consolidation-2026/)). All-to-all BFT voting at that size does not fit in a 12-second slot, which is why [[#Committees: Not Everyone Votes on Everything|committees]] and signature aggregation exist.
3. **Votes are cheap to fake later.** Once a validator has withdrawn its money, signing a conflicting history costs it nothing ("nothing at stake"), which opens long-range attacks ([ethereum.org](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/weak-subjectivity/)).
4. **Mass outages.** If more than a third of stake goes offline, a BFT protocol stops finalizing. An open chain cannot simply page an operator, so it needs an in-protocol way to recover.

## ***Foundations***
---
*Three ideas carry the whole field: quorums measured in stake, the overlap argument that makes "more than two thirds" safe, and accountability, which turns that overlap into evidence.*

### Stake as Voting Power

*Each validator $i$ has a weight $w_i$, its bonded stake (or a capped "effective balance"). Every BFT threshold is rewritten in terms of total weight $W = \sum_i w_i$.*

| Classic BFT | Proof of stake |
|---|---|
| $n$ replicas, at most $f$ Byzantine, $n \ge 3f + 1$ | Total stake $W$, Byzantine stake $< W/3$ |
| Quorum = $2f + 1$ replicas | Quorum = any set with stake $> 2W/3$ |
| Leader rotation round-robin | Proposer chosen in proportion to stake (usually public in advance; see [[Secret Leader Election]]) |
| Membership changed by an operator | Membership changed by bonding/unbonding transactions |

Tendermint's paper states the model directly: processes have voting power (possibly zero), $n$ is the total voting power, and faulty voting power must be less than a third ([Buchman, Kwon, Milosevic](https://arxiv.org/pdf/1807.04938)). The same overlap rule appears in [[Weighted and Dynamic Quorums]], where weights reflect speed or administrative choice rather than money.

### Why Two Thirds of Stake

*Two sets that each hold more than two thirds of the stake must share more than a third, which is more than the Byzantine stake can be.*

$$
w(Q_1 \cap Q_2) \;\ge\; w(Q_1) + w(Q_2) - W \;>\; \tfrac{2}{3}W + \tfrac{2}{3}W - W \;=\; \tfrac{1}{3}W
$$

**Plain English:** whatever stake is in both quorums is at least what they add up to beyond the total. If both hold more than $2/3$, the shared part holds more than $1/3$. If Byzantine stake is below $1/3$, at least some honest stake is in both quorums, and an honest validator never votes for two conflicting values.

**Worked example.** Four validators: A = 40, B = 25, C = 20, D = 15, total $W = 100$. A quorum needs more than 66.7.

| Set | Stake | Quorum? |
|---|---|---|
| A, B | 65 | No |
| A, B, D | 80 | Yes |
| A, C, D | 75 | Yes |
| B, C, D | 60 | No |

Every quorum contains A, so A alone can block progress (A holds more than a third), but no set without A can commit. Note that A is one machine with 40% of the say: stake concentration, not node count, is what a PoS safety argument depends on.

### Accountable Safety

*PoS protocols are built so that the overlap is not just "some honest validator" but "at least a third of stake that signed two contradictory messages", which is proof anyone can check.*

Casper FFG calls this **accountable safety**: "if conflicting checkpoints are ever finalised, validators representing at least one-third of the staked Ether will be slashed" ([eth2book](https://eth2book.info/latest/part2/consensus/casper_ffg)). Gasper proves the same for Ethereum's full protocol: a view with conflicting finalized blocks is "$(1/3)$-slashable" ([Gasper, Theorem 5.2](https://arxiv.org/pdf/2003.03052)).

In the example above, suppose an attacker gets checkpoint X finalized by {A, B, D} and a conflicting Y by {A, C, D}. Validators A and D signed both. Their two signatures over conflicting targets are the evidence; together they hold 55 of 100, which is at least a third, as the theorem promises.

Not every BFT protocol supports this. **BFT protocol forensics** studies which protocols let you identify culprits after safety breaks; minor variants of the same protocol differ widely, LibraBFT (Diem) has strong support, and no BFT protocol using $2t + 1$ replicas in a synchronous network can provide it ([Sheng et al., CCS 2021](https://arxiv.org/abs/2010.06785)). See [[Accountability and BFT Forensics]] for how culprits are found and which protocols support it.

### Nothing at Stake, Long-Range Attacks and Weak Subjectivity

*Slashing only works while the money is still locked. Old keys whose stake has been withdrawn can sign anything for free, so a new node cannot rebuild the true chain from genesis by counting votes alone.*

PoS chooses between forks by counting historical votes. In a **long-range attack**, validators who were in the set long ago keep or later build an alternative history, possibly after withdrawing their stake, and present it to a node that is new or has been offline ([ethereum.org](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/weak-subjectivity/)).

Ethereum's answer is **weak subjectivity**: a node obtains a recent *checkpoint* (a state root everyone agrees is canonical) from a trusted social source, such as its client, a block explorer or another node, and then proceeds objectively. Checkpoints act as "revert limits", and they must be spaced closer together than the validator withdrawal period, so that anyone who forks the chain is still slashable when the fork is noticed ([ethereum.org](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/weak-subjectivity/)). Cosmos has the same structure in a different form: evidence is accepted for up to one unbonding period, so the unbonding period bounds how long a validator stays accountable ([Cosmos SDK slashing](https://docs.cosmos.network/sdk/latest/modules/slashing/README.md)).

## ***How We Got Here***
---
*PoS consensus is the meeting of two lines: BFT state machine replication, and the effort to replace mining in open blockchains. The modern designs date from 2017 to 2020; the 2025 to 2026 work is about finality latency and validator-set size.*

```mermaid
timeline
    title Proof-of-stake consensus
    1999 : PBFT makes BFT practical (see Byzantine Fault Tolerance)
    2017 : Casper FFG by Buterin and Griffith, a finality gadget with slashing
    2018 : Tendermint paper, BFT with voting power and gossip
    2020 : Gasper combines LMD-GHOST and Casper FFG
         : Ebb-and-flow paper shows a balancing attack on Gasper
         : Ethereum Beacon Chain launches (Dec 1)
    2021 : BFT protocol forensics (CCS)
    2022 : The Merge moves Ethereum to proof of stake (Sep 15)
    2023 : Ethereum loses finality for nine epochs, first inactivity leak (May)
    2024 : Swiper, weight reduction for weighted committees (PODC)
    2025 : Pectra raises max effective balance to 2048 ETH (May 7)
         : Minimmit proposed, later Ethereum's seconds-finality candidate
    2026 : Solana activates Votor stake-weighted finality (Oct 21)
         : CometBFT v0.39 with libp2p networking (Apr)
         : CometBFT v0.40 adds ML-DSA validator keys (Jul)
```

Two design philosophies emerged:

- **Finalize every block (CometBFT).** Run a PBFT-style protocol per height. Simple to reason about, instant finality, but the chain halts when more than a third of stake is unreachable, and the validator set has to stay small enough for all-to-all voting.
- **Available chain plus finality gadget (Ethereum).** Keep producing blocks with a fork choice rule that works with any number of online validators, and finalize a prefix in the background when two thirds agree. Neu, Tas and Tse formalized why you might want both: a dynamically available ledger and a finalized prefix that stays safe under partition, an "ebb-and-flow" pair ([[Ebb-and-Flow Protocols and Dynamic Availability]]; [arXiv 2020](https://arxiv.org/pdf/2009.04987)). This is the [[CAP and PACELC|CAP]] trade-off applied to block production.

## ***How It Works***
---
*CometBFT shows stake-weighted BFT in its simplest form. Ethereum shows what changes at a million validators: committees, aggregation, a fork choice beneath finality, and penalties that scale with how many misbehave together.*

### Tendermint and CometBFT: BFT With Voting Power

*Each height runs rounds of propose, prevote and precommit. A value is decided with precommits from more than two thirds of voting power; locks stop a validator from precommitting two different values.*

Per round, one proposer broadcasts a block. Validators prevote for its ID if it is valid and does not conflict with their lock, otherwise prevote nil. After $2f + 1$ matching prevotes (more than $2/3$ of power) a validator locks on the value and precommits; after $2f + 1$ precommits plus the proposal it decides. In the good case that is three communication steps, like PBFT ([Buchman, Kwon, Milosevic](https://arxiv.org/pdf/1807.04938)).

```mermaid
sequenceDiagram
    participant P as Proposer (stake-weighted pick)
    participant A as Validator A (40)
    participant B as Validator B (25)
    participant C as Validator C (20)
    participant D as Validator D (15)
    P->>A: Proposal(height h, round r, block X)
    P->>B: Proposal
    P->>C: Proposal
    P->>D: Proposal
    Note over A,D: Prevote X if valid and not locked on something else
    A->>B: Prevote X
    B->>C: Prevote X
    D->>A: Prevote X
    Note over A,D: Prevotes from A, B, D = 80 > 66.7: lock on X
    A->>B: Precommit X
    B->>C: Precommit X
    D->>A: Precommit X
    Note over A,D: Precommits = 80 > 66.7: decide X at height h
```

Tendermint's claimed novelty is its termination mechanism. PBFT's view change ships proofs of what might have been decided, which scales poorly over gossip. Tendermint instead tracks `validValue` and `validRound` (the latest value seen with a proposal and $2f + 1$ prevotes) and relies on the gossip property that correct nodes soon see what other correct nodes saw. A new proposer re-proposes `validValue`, so there is no separate recovery mode ([Buchman, Kwon, Milosevic](https://arxiv.org/pdf/1807.04938)). Timeouts grow with the round number so rounds eventually overlap after the network stabilizes (partial synchrony; see [[Failure Models]]). [[Simplex Consensus]] starts from the same message pattern and removes the locks: a certificate that a round was skipped replaces the wait for other nodes' locks.

### Proposer Selection by Stake

*CometBFT picks proposers by weighted round robin: everyone accumulates priority equal to their power each round, the richest priority proposes, then pays back the total.*

Each election ([CometBFT spec](https://docs.cosmos.network/cometbft/next/spec/consensus/Proposer-Selection)):

1. If the spread of priorities exceeds $2P$ (total power $P$), scale them down.
2. Center priorities around zero.
3. Add each validator's voting power to its priority.
4. Elect the highest priority.
5. Subtract $P$ from the winner.

**Worked example** (the spec's own case): p1 has power 1, p2 has power 3, $P = 4$.

| Election | Priorities after step 3 (p1, p2) | Proposer | After step 5 |
|---|---|---|---|
| 1 | 1, 3 | p2 | 1, −1 |
| 2 | 2, 2 | p1 (a tie; the spec's sequence elects p1 here, without stating a rule) | −2, 2 |
| 3 | −1, 5 | p2 | −1, 1 |
| 4 | 0, 4 | p2 | 0, 0 |

Over $P = 4$ elections p2 proposes 3 times and p1 once, exactly in proportion to power, and the cycle repeats. A newly added validator starts at priority $-1.125P$ so that leaving and rejoining cannot jump the queue.

Ethereum does it by sampling: a candidate drawn from the shuffled set is accepted with probability $\text{effective balance} / 2048$ ETH, using a 16-bit random value ([consensus specs, Electra](https://ethereum.github.io/consensus-specs/electra/beacon-chain/)).

### Changing the Validator Set

*The application, not the consensus engine, decides who validates. Changes travel through committed blocks and take effect with a fixed delay so every node switches at the same height.*

In CometBFT the application returns `validator_updates` from `FinalizeBlock` (power 0 removes a validator). An update returned at height $H$ ([ABCI spec](https://docs.cosmos.network/cometbft/next/spec/abci/Methods.md)):

| Height | Effect |
|---|---|
| $H + 1$ | The header's `NextValidatorsHash` commits to the new set |
| $H + 2$ | The new set validates blocks; `ValidatorsHash` changes |
| $H + 3$ | `last_commit` passed to the app reflects the new set |

Example: a delegation at height 100 raises validator D from 15 to 30. Block 101's header announces the new set's hash, block 102 is the first decided with D's 30, and the app sees D's larger weight in commit info at 103. The delay means a block's validators are known before anyone votes on it, which is what lets light clients verify headers. This is [[Reconfiguration]] where the "configuration log entry" is an ordinary transaction.

Ethereum instead rate-limits churn. After Pectra, the amount of stake that can enter or exit per epoch is the larger of 128 ETH and total active balance divided by a quotient, with activations and exits capped at 256 ETH per epoch ([consensus specs](https://ethereum.github.io/consensus-specs/electra/beacon-chain/)). Gasper's safety proof assumes a static set and extends to dynamic sets only if each justified checkpoint is supported by two thirds of *its own* validator set; Byzantine validators exiting to escape slashing is the threat the churn limit bounds ([Gasper §8.6](https://arxiv.org/pdf/2003.03052)). The cap also means a line: in December 2026 about 1.5M ETH was waiting some 26 days to leave. EIP-8061, due with Glamsterdam, uncaps exits and ties them to total stake (1/32,768 per epoch), while activations stay at 256 ETH ([EIP-8061](https://eips.ethereum.org/EIPS/eip-8061); [[Liquid Staking and Stake Concentration#The Exit Queue Is a Shared Resource|what the queue does to pools]]).

### Ethereum: A Finality Gadget on Top of a Fork Choice

*Blocks are produced every 12-second slot and the head is picked by LMD-GHOST. Every 32 slots (one epoch) validators also vote on a checkpoint pair; two consecutive justified checkpoints finalize the first.*

Two votes travel in every attestation ([Gasper](https://arxiv.org/pdf/2003.03052); [eth2book](https://eth2book.info/latest/part2/consensus/casper_ffg)):

- **LMD-GHOST head vote.** Starting from the latest justified checkpoint, walk down the block tree, at each fork taking the child whose subtree has the most stake behind it, counting only each validator's *latest* message.
- **Casper FFG source→target vote.** The source is the highest justified checkpoint the validator knows; the target is the current epoch's checkpoint. If validators with more than $2/3$ of stake publish the same link, it is a **supermajority link** and the target becomes justified. A justified checkpoint followed by a supermajority link to the very next epoch's checkpoint becomes finalized.

The two slashing rules, the "Casper commandments":

$$
\textbf{(S1) double vote: } \; \text{tgt}(\alpha_1) = \text{tgt}(\alpha_2), \; \alpha_1 \ne \alpha_2
$$
$$
\textbf{(S2) surround vote: } \; \text{src}(\alpha_1) < \text{src}(\alpha_2) < \text{tgt}(\alpha_2) < \text{tgt}(\alpha_1)
$$

**Plain English:** never sign two different votes for the same target epoch, and never sign a link whose span strictly contains (or is contained in) another link you signed.

**Worked example.** A validator signs $2 \to 5$ (source epoch 2, target 5). Later it signs $3 \to 4$. Since $2 < 3 < 4 < 5$, the second link is surrounded by the first: slashable under S2. Signing $5 \to 6$ next is fine; signing a second, different vote with target 6 is S1.

**Timing:** slot = 12 s, epoch = 32 slots = 6.4 min. Finalizing takes two epochs, 12.8 minutes in-protocol, pipelined so a checkpoint can finalize every 6.4 minutes ([eth2book](https://eth2book.info/latest/part2/consensus/casper_ffg)); ethereum.org quotes "about 15 minutes" end to end ([ethereum.org](https://ethereum.org/roadmap/single-slot-finality/)).

**Plausible liveness:** with at least two thirds of stake honest, a new block can always be finalized without anyone being slashed, whatever happened before ([Gasper, Theorem 6.1](https://arxiv.org/pdf/2003.03052)). The fork choice has weaker guarantees: the ebb-and-flow paper showed a *balancing attack* in which an adversary controlling message delays keeps honest validators split between two branches so neither reaches two thirds, halting finality ([Neu, Tas, Tse](https://arxiv.org/pdf/2009.04987)). Ethereum's patch for this and for cheap withholding reorgs is proposer boost; see [[Proposer Boost and Reorg Attacks]].

### Committees: Not Everyone Votes on Everything

*With hundreds of thousands of validators, each one attests once per epoch, in one randomly chosen committee for one slot. Committees are sized so capture is astronomically unlikely, and their signatures are aggregated (BLS today; the post-quantum replacement is in [[Post-Quantum Signature Aggregation]]).*

([eth2book, committees](https://eth2book.info/latest/part2/building_blocks/committees/))

- Every active validator is in exactly one committee per epoch; committees vote once and disband.
- Up to 64 committees per slot, 32 slots per epoch, so the whole set votes once every 6.4 minutes.
- Target committee size is 128. Analysis showed 109 members suffice for a $2^{-40}$ capture risk; 128 is the next power of two.
- Membership is fixed at the start of the epoch by the active set and a RANDAO seed from the start of the previous epoch. How RANDAO is mixed, and how much a proposer holding the last slots of an epoch can bias it, is in [[Verifiable Delay Functions and Randomness Beacons]].
- A separate sync committee of 512 validators serves light clients and lasts 256 epochs (a little over 27 hours). It has no slashing condition, and a draft EIP-8390 (August 2026) would remove it in favour of proofs of full-set finality; see [[Succinct Light Clients]].

Committees spread *messages*, not *weight*: FFG justification still needs two thirds of total stake, summed across all of an epoch's committees. The light-client sync committee is the one place where a small sample really stands in for the whole. Designs that let only *part* of the stake vote, and the safety cost of rotating it, are in [[Orbit and Validator Set Rotation]].

### Slashing: Turning Evidence Into Punishment

*Slashing burns part of a misbehaving validator's stake and removes it from the set. Both chains punish isolated mistakes lightly and coordinated ones heavily.*

| | Cosmos SDK (x/slashing) | Ethereum (after Pectra) |
|---|---|---|
| Safety fault | Double sign: slash `SlashFractionDoubleSign` (docs example 5%), jail, **tombstone** (can never rejoin) | Double or surround vote: initial penalty = effective balance / 4096, forced exit |
| Correlation | One slash per "slashing period": a key used to double-sign many blocks is punished once | Extra penalty proportional to $3 \times$ total stake slashed in the surrounding window; withdrawable only after ~36 days (8192 epochs) |
| Liveness fault | Missing too many blocks in a sliding window (example: more than 50 of 100) slashes `SlashFractionDowntime` (example 1%) and jails for `DowntimeJailDuration` (example 600 s); can unjail | Missed attestations earn small, flat penalties ([[Validator Reward Design and Anti-Correlation Penalties\|reward design]]); the inactivity leak during non-finality (below) |
| Evidence window | Up to one unbonding period | Until the validator is withdrawable |

Sources: [Cosmos SDK slashing](https://docs.cosmos.network/sdk/latest/modules/slashing/README.md) (parameter values are the docs' examples; each chain sets its own in genesis), [Chorus One on Pectra](https://chorus.one/reports-research/ethereums-pectra-upgrade-slashing-explained), [consensus specs](https://ethereum.github.io/consensus-specs/electra/beacon-chain/).

The correlation penalty is the clever part. Roughly:

$$
\text{penalty} \approx EB \cdot \min\!\left(\frac{3 \, S}{T},\; 1\right)
$$

where $EB$ is the validator's effective balance, $S$ the stake slashed in the window and $T$ total stake. **Plain English:** a lone validator that double-signs because of a misconfigured backup loses almost nothing; validators who slash together lose in proportion to how many joined them, and if a third of stake equivocates together (exactly what breaking safety requires), $3 \times 1/3 = 1$ and they lose everything. **Example:** a 32 ETH validator slashed alone pays an initial $32/4096 \approx 0.008$ ETH; a 2,048 ETH validator pays 0.5 ETH ([Chorus One](https://chorus.one/reports-research/ethereums-pectra-upgrade-slashing-explained)).

The CometBFT engine itself only reports evidence: `FinalizeBlock` hands the application a `misbehavior` list with types `DUPLICATE_VOTE` and `LIGHT_CLIENT_ATTACK`, and the application decides the punishment ([ABCI spec](https://docs.cosmos.network/cometbft/next/spec/abci/Methods.md)).

```mermaid
stateDiagram-v2
    [*] --> Bonded : stake bonded, in active set
    Bonded --> Jailed : downtime (missed too many blocks)
    Jailed --> Bonded : MsgUnjail after jail period
    Bonded --> Tombstoned : double sign evidence
    Jailed --> Tombstoned : double sign evidence
    Bonded --> Unbonding : delegators undelegate
    Unbonding --> [*] : unbonding period ends, still slashable until then
    Tombstoned --> [*] : delegators must unbond or redelegate
```

### The Inactivity Leak: Liveness Under Mass Outage

*If more than a third of stake goes offline, nobody can reach two thirds. Ethereum slowly drains the absent validators until the online ones are two thirds again, so finality resumes without human intervention.*

The leak starts when the chain has not finalized for more than four epochs; validators not attesting on the chain being extended lose stake gradually until the active ones hold two thirds ([ethereum.org](https://ethereum.org/fr/developers/docs/consensus-mechanisms/pos/gasper.md)). It is a dynamic quorum by another name: [[Weighted and Dynamic Quorums]] recount the majority among survivors; Ethereum shrinks the weight of non-survivors.

It fired for real in May 2023. Prysm (and Teku) struggled with attestations whose targets were two epochs old (validating them meant regenerating old states), participation fell to 30.7% in one epoch, and the chain failed to finalize for nine epochs, nearly an hour. Blocks kept coming because the fork choice does not need two thirds, and the leak applied an estimated 28 ETH of penalties in total. Lighthouse, the majority client, already dropped such attestations, and client diversity is credited with recovery ([Blockworks](https://blockworks.co/news/ethereum-devs-finality-issue)). A CometBFT chain would have halted instead: same root cause, opposite side of the availability-finality trade. The fixes shipped in Prysm v4.0.4 and Teku 23.5.0 ([ethresear.ch](https://ethresear.ch/t/cascading-network-effects-on-ethereums-finality/15871)). The leak's math puts a large outage at weeks, not minutes (a 60/40 split takes about 3,100 epochs, roughly two weeks, to restore two thirds), and keeping clients alive that long is the subject of [[Non-Finality Resilience Testing]]. In a network partition the leak runs on both sides, each draining the other, so a split that lasts about three weeks ends with both sides finalizing different chains and nobody slashable; a Byzantine third can cut that to about two days ([[Inactivity Leak Attacks and Partition Safety]]).

### Weighted Committees and Weight Reduction

*Voting with weights is easy; threshold cryptography, erasure coding and committee sampling are not, because they want a small number of equal shares. Weight reduction maps stake to a few integer "tickets" while keeping the fault threshold.*

Swiper (Tonkikh and Freitas, PODC 2024) defines the problems ([arXiv](https://arxiv.org/pdf/2307.15561)):

- **Weight restriction:** any set with less than $\alpha_w$ of the stake gets less than $\alpha_n$ of the tickets. Lets a protocol written for $n$ equal parties run black-box, one virtual party per ticket.
- **Weight qualification:** any set with more than $\beta_w$ of stake gets more than $\beta_n$ of tickets (useful for erasure-coded storage and broadcast; see [[Erasure Coding]]).
- **Weight separation:** a set of weight $\beta$ always has more tickets than a set of weight $\alpha$. Aptos used a version of it for on-chain randomness.

Because real stake is skewed, the ticket counts are small. For Aptos (104 validators) some settings need only 27 to 235 tickets; for Algorand (42,920 parties) some need 293 to 13,475 ([Swiper, Table 2](https://arxiv.org/pdf/2307.15561)). A DISC 2025 follow-up gives faster Swiper variants, shows all known algorithms can be $\Omega(n)$ from optimal in the worst case, and finds the improved variant near-optimal on real PoS stake distributions ([Zinovyev, DISC 2025](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2025.43)).

## ***Where It Is Now***
---
*As of late November 2026, stake-weighted BFT is the dominant consensus for public chains. The live engineering questions are finality latency, validator-set size and stake concentration, not whether the quorum math works.*

| System | Consensus | Status, Nov 2026 |
|---|---|---|
| Ethereum | Gasper (LMD-GHOST + Casper FFG) | ~823k active validators, ~43.76M ETH effective balance, avg 53.1 ETH each (Oct 22, 2026); 3% of keys (0x02 credentials) hold 41.5% of stake after consolidation ([stakefish](https://blog.stake.fish/ethereum-validator-consolidation-2026/)). Finality ~15 min ([ethereum.org](https://ethereum.org/roadmap/single-slot-finality/)) |
| Ethereum, next fork | Glamsterdam: [[Enshrined Proposer-Builder Separation|ePBS]] (EIP-7732), block-level access lists (EIP-7928) | Live on Sepolia since Oct 6, 2026; Hoodi forked Dec 15, 2026 (epoch 143,616) after an Oct postponement, with more missed slots and participation down from 93.5% to about 84% at the fork ([The Defiant](https://thedefiant.io/news/blockchains/ethereum-s-glamsterdam-goes-live-on-final-testnet); [The Block, Nov 27](https://www.theblock.co/news/ecosystems/2026-11-27-ethereum-devs-schedule-glamsterdam-upgrade-hoodi-447051); [EF blog, Oct 22](https://blog.ethereum.org/2026/10/22/glamsterdam-hoodi-delay); [EF blog, Dec 1](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule)); mainnet Jan 26, 2027: ethereum.org (updated Dec 17) still says "Date not yet confirmed" ([ethereum.org](https://ethereum.org/roadmap/glamsterdam/)), while EtherWorld reports developers confirmed it on the Dec 17 execution-layer call ([EtherWorld](https://etherworld.co/ethereum-protocol-update-acde-251/)); mainnet epoch 505,600 ([RockLogic, Dec 21](https://www.rocklogic.at/blog/glamsterdam-mainnet-date)). Under ePBS proposers can no longer safely issue preconfirmations on their own (see [[Based Preconfirmations and Proposer Lookahead]]). No finality change |
| Ethereum, research | Single-slot finality → 3SF → Minimmit | "Finality in seconds is a long-range target (~2029) with no fork assignment yet" ([ethereum.org issue #19895](https://github.com/ethereum/ethereum-org-website/issues/19895)) |
| CometBFT / Cosmos | Tendermint, voting power | v0.39 (Apr 14) adds libp2p networking and adaptive sync ([release](https://github.com/cometbft/cometbft/releases/tag/v0.39.0)); v0.40.0 (Jul 27) adds a post-quantum `mldsa65` validator key type ([release](https://github.com/cometbft/cometbft/releases/tag/v0.40.0)); GitHub shows no year on either, but the Jan 2026 roadmap scheduled v0.39 for early Q2 2026. v1 and v2 retracted, BLS signing and v1 performance work carried into v0.39; stack targets 500 ms blocks and 5,000 TPS ([Cosmos roadmap, Jan 2026](https://cosmos.network/blog/the-cosmos-stack-roadmap-2026)) |
| Solana | Alpenglow Votor (stake-weighted) | Live since Oct 21, 2026; Rotor block propagation not yet live ([Helius](https://helius.dev/blog/alpenglow)); outside sample measured 404 ms median finality at the RPC edge ([Coincub, citing TokenPost](https://coincub.com/price-prediction/solanas-alpenglow-upgrade-is-live/)) |

Two newer protocol shapes, both expressed in stake:

- **Solana's Votor** finalizes in one round with at least 80% of stake, or in two rounds with at least 60%, running both paths at once; 60% of stake can also skip a slot. Its "20+20" model claims safety with up to 20% adversarial stake and liveness with up to another 20% offline ([Helius](https://helius.dev/blog/alpenglow)). It trades the classic one-third threshold for a faster path; [[One-Round BFT Finality]] explains why one round needs the lower threshold.
- **Minimmit** (Chou, O'Grady, Lewis-Pye) assumes $n \ge 5f + 1$: $2f + 1$ votes (an M-notarisation) are enough to move to the next view, and $n - f$ votes (an L-notarisation) finalize, in one round of voting. In the authors' 50-node, 10-region simulation it cut transaction latency 25.8% versus [[Simplex Consensus|Simplex]] and 16.9% versus a Votor-only Alpenglow ([arXiv v6](https://arxiv.org/html/2508.10862v6)); the January 2026 version compares against Kudzu instead and reports 23.1% lower view latency and 10.7% lower transaction latency ([arXiv v7](https://arxiv.org/abs/2508.10862v7)). The paper counts processors, not stake; mapping it to Ethereum's stake is the open part.

The trend in both: give up some fault tolerance (20% instead of 33%) to finalize in one round trip, which is the same trade [[Flexible Quorums]] and fast Paxos make in crash-fault systems.

## ***Trade-offs & Open Problems***
---
*Stake fixes Sybil resistance but imports economics into the safety argument. Most open problems are about the gap between "less than a third of stake is Byzantine" and who actually controls the stake.*

| Choice | Buys | Costs |
|---|---|---|
| Finalize every block (CometBFT) | Instant finality, simple light clients | Halts when more than a third of stake is down; validator set must stay small |
| Fork choice + finality gadget (Ethereum) | Keeps producing blocks under mass outage; huge validator sets | ~15 min finality; complex interaction between the two layers, balancing attacks, many patches ([ethereum.org](https://ethereum.org/roadmap/single-slot-finality/)) |
| Faster thresholds (Votor, Minimmit) | [[One-Round BFT Finality]] | Tolerates 20% Byzantine instead of 33% |
| Raise max balance (Pectra) | Fewer keys, fewer messages per slot | Stake concentrates into fewer, larger validators |
| Correlation penalties | Mistakes are cheap, attacks expensive | Correlated *bugs* (same client, same cloud) are punished like attacks |
| Weak subjectivity | Stops long-range attacks | New nodes must trust a recent checkpoint from outside the protocol |

Open problems:

- **Stake is not independence.** The $1/3$ bound assumes Byzantine stake is independent. Liquid-staking pools, exchanges, a dominant client or one cloud region can put more than a third of stake behind one failure mode ([[Liquid Staking and Stake Concentration]] works out how much, layer by layer); see the correlated-failure discussion in [[Byzantine Fault Tolerance]] and [[Zonal Isolation and Cell-Based Architecture]]. Restaking adds another: the same stake and operators back other services, so one service's slash or bug can reach the base layer ([[Restaking and Shared Security]]).
- **Faster finality at scale.** Seconds-level finality with hundreds of thousands of validators needs both a one-round protocol and aggregation that keeps up; Ethereum's own target is around 2029 ([ethereum.org issue](https://github.com/ethereum/ethereum-org-website/issues/19895)).
- **Accountability for liveness.** Slashing proves equivocation; it cannot prove censorship or withheld votes, which is why the inactivity leak penalizes absence statistically rather than by evidence.
- **Weighted cryptography.** Threshold signatures, randomness and erasure-coded dissemination over stake are still approximated by weight reduction, with no algorithm guaranteed near-optimal in the worst case ([Zinovyev, DISC 2025](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2025.43)).
- **Dynamic sets in proofs.** Gasper's safety theorem is for a static set; the dynamic version needs extra conditions, and exits are the attack surface ([Gasper §8.6](https://arxiv.org/pdf/2003.03052)). The same gap appears in [[Reconfiguration]] for crash-fault systems.

## ***Resources***
---
*Start with eth2book for Ethereum and the Tendermint paper for CometBFT; the rest are for depth or current status.*

**Papers**
- [Casper the Friendly Finality Gadget](https://arxiv.org/abs/1710.09437) (Buterin, Griffith, 2017): checkpoints, supermajority links, the two slashing rules.
- [Combining GHOST and Casper (Gasper)](https://arxiv.org/pdf/2003.03052) (Buterin et al., 2020): Casper FFG plus LMD-GHOST, slashing conditions, accountable safety, plausible liveness, committees, dynamic sets.
- [The latest gossip on BFT consensus](https://arxiv.org/pdf/1807.04938) (Buchman, Kwon, Milosevic, 2018): Tendermint with voting power, locks and gossip-based termination.
- [Ebb-and-Flow Protocols](https://arxiv.org/pdf/2009.04987) (Neu, Tas, Tse, 2020): availability-finality dilemma, the balancing attack on Gasper.
- [BFT Protocol Forensics](https://arxiv.org/abs/2010.06785) (Sheng et al., CCS 2021): which BFT protocols can identify culprits.
- [Swiper](https://arxiv.org/pdf/2307.15561) (Tonkikh, Freitas, PODC 2024) and [Weight Reduction in Distributed Protocols](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.DISC.2025.43) (Zinovyev, DISC 2025).
- [Minimmit](https://arxiv.org/html/2508.10862v6) (Chou, O'Grady, Lewis-Pye, 2025): one-round finality with $n \ge 5f + 1$.

**Specs and docs**
- [eth2book: Casper FFG](https://eth2book.info/latest/part2/consensus/casper_ffg) and [committees](https://eth2book.info/latest/part2/building_blocks/committees/) (Ben Edgington): the best guided tour of Ethereum's consensus.
- [Ethereum consensus specs, Electra](https://ethereum.github.io/consensus-specs/electra/beacon-chain/): balances, churn, slashing constants, proposer sampling.
- [ethereum.org: Gasper](https://ethereum.org/fr/developers/docs/consensus-mechanisms/pos/gasper.md), [weak subjectivity](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/weak-subjectivity/), [single-slot finality](https://ethereum.org/roadmap/single-slot-finality/).
- [CometBFT consensus algorithm](https://docs.cosmos.network/cometbft/next/spec/consensus/Byzantine-Consensus-Algorithm), [proposer selection](https://docs.cosmos.network/cometbft/next/spec/consensus/Proposer-Selection), [ABCI methods](https://docs.cosmos.network/cometbft/next/spec/abci/Methods.md).
- [Cosmos SDK slashing module](https://docs.cosmos.network/sdk/latest/modules/slashing/README.md).

**Status and analysis**
- [Chorus One: Pectra slashing explained](https://chorus.one/reports-research/ethereums-pectra-upgrade-slashing-explained).
- [stakefish: validator consolidation data, Oct 2026](https://blog.stake.fish/ethereum-validator-consolidation-2026/).
- [Blockworks: May 2023 finality incident report](https://blockworks.co/news/ethereum-devs-finality-issue).
- [Helius: Alpenglow](https://helius.dev/blog/alpenglow) (updated Oct 26, 2026).
- [EF blog: Glamsterdam Hoodi reschedule, Dec 1, 2026](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule); [ethereum.org: Glamsterdam](https://ethereum.org/roadmap/glamsterdam/).
- [The Block: Glamsterdam Hoodi date, Nov 27, 2026](https://www.theblock.co/news/ecosystems/2026-11-27-ethereum-devs-schedule-glamsterdam-upgrade-hoodi-447051); [Cosmos Stack roadmap 2026](https://cosmos.network/blog/the-cosmos-stack-roadmap-2026).

## ***Related Notes***
---
*PoS consensus is BFT with weighted, changing membership; these notes cover each of those pieces on its own.*

- [[Byzantine Fault Tolerance]] — PBFT, HotStuff, the $3f + 1$ bound that PoS restates in stake.
- [[Weighted and Dynamic Quorums]] — the general theory of unequal votes and recounted majorities; stake weights are one case.
- [[Heterogeneous Quorum Systems]] — the other answer to open membership: per-node trust instead of stake.
- [[Reconfiguration]] — changing the member set safely, which PoS chains do every block or epoch.
- [[Flexible Quorums]] — trading fault tolerance for faster quorums, as Votor and Minimmit do.
- [[Failure Models]] — Byzantine faults and partial synchrony.
- [[CAP and PACELC]] — the availability-finality dilemma is CAP for block production.
- [[Ebb-and-Flow Protocols and Dynamic Availability]] — the dilemma as a theorem, the balancing attack, and Goldfish, TOB-SVD and Majorum.
- [[Leaderless Consensus]] — DAG protocols used by newer PoS chains.
- [[Parallel State Machine Replication]] — executing the decided blocks in parallel (Block-STM).
- [[Gossip and Membership]] — how votes and blocks spread through the validator network.
- [[Quick Slots and Slot Deadlines]] — shortening Ethereum's 12 s slot and what rescales with it.
- [[Gossipsub and Its Successors]] — the pub/sub layer Ethereum's votes, blocks and blob columns travel on.
- [[Accountability and BFT Forensics]] — how culprits are proven after a safety violation, which protocols support it, and accountable liveness.
- [[Erasure Coding]] — weight qualification for erasure-coded dissemination.
- [[Wide-Area Consensus]] — validators are spread across the planet, so every round trip is a WAN round trip.
- [[Asynchronous Consensus]] and [[Reliable Broadcast]] — the randomized and broadcast building blocks under DAG-based PoS protocols.
- [[One-Round BFT Finality]] — Minimmit, Votor and the $5f + 1$ arithmetic behind finalizing in one voting round.
- [[Fair Ordering]] — MEV, encrypted mempools, Arbitrum's sequencer auctions and FOCIL inclusion lists.
- [[Data Availability Sampling]] — Ethereum's PeerDAS: validators sample blob columns and vote only for blocks whose data is available.
- [[Post-Quantum Signature Aggregation]] — replacing BLS votes with leanXMSS and STARK aggregation, or with fewer voters (pq-orbit).
- [[Orbit and Validator Set Rotation]] — Orbit SSF, EIP-8558's core and orbit seats, and why a changing voter set erodes accountable safety.
- [[Proofs of Storage and Retrievability]] — Storage as the staked resource: Filecoin's proof of spacetime and WinningPoSt, Arweave's SPoRA.
- [[Proofs of Space and Depth-Robust Graphs]] — Disk as the Sybil resource (Chia, Spacemesh), and why a space-only chain needs a VDF clock.
- [[Restaking and Shared Security]] — reusing the same stake for other services (EigenLayer, Symbiotic, Cosmos Interchain Security) and cascading slashes.
- [[Subjective Slashing and Dispute Resolution]] — punishing faults that no signature proves, and forks as the last resort.
- [[Liquid Staking and Stake Concentration]] — pools as a shared failure, the exit queue, and what happens when staking tokens become loan collateral.
- [[DAO Governance Attacks]] — token votes without slashing, and the Neutron case where \$20,000 of late stake decided a chain's governance.
- [[Verifiable Delay Functions and Randomness Beacons]] — RANDAO and its tail-slot bias, threshold beacons (drand, Aptos) and why Ethereum dropped its VDF plan.
- [[Secret Leader Election]] — hiding the next proposer from DoS: VRF sortition, Whisk (EIP-7441, stagnant), Sassafras, FHE and lattice SSLE, and why Ethereum's schedule is public.
- [[Validator Network Anonymity]] — hiding where a validator runs: attestation-subnet deanonymization, Dandelion, Tor-push, mixnets, sentry nodes and DVT.
- [[Based Preconfirmations and Proposer Lookahead]] — based rollups and preconfirmations, and why the proposer schedule is stored in the beacon state since Fusaka (EIP-7917).
- [[Hash-Based One-Time and Few-Time Signatures]] — Lamport, Winternitz, HORS and SLH-DSA, the one-time keys behind post-quantum validator signatures.
- [[Stateful Signature Key Management for Validators]] — why slashing protection alone can't keep a stateful validator key safe.
- [[Execution Tickets and Attester-Proposer Separation]] — a proposal to stop validators selling blocks at all.
- [[Blockspace Auctions and Builder Markets]] — how proposers sell their block today, and how concentrated the buyers are.
- [[Enshrined Proposer-Builder Separation]] — Glamsterdam's ePBS: builders as a staked role, the Payload Timeliness Committee and full/empty fork choice.
- [[Succinct Light Clients]] — how readers that cannot run a node follow finality: the sync committee, CometBFT skipping verification, ZK bridges, and Mina's chain-as-a-proof.
- [[Fast Confirmation Rules]] — counting LMD-GHOST votes to confirm a block in about a slot under synchrony and a 25% adversary, served through the `safe` tag.
- [[Proposer Boost and Reorg Attacks]] — ex-ante and ex-post reorgs, why the boost is 40%, honest reorgs of late blocks and timing games.
- [[Reorg-Resilient Fork Choice]] — the bouncing attack, unrealized justification, and view-merge as proposer boost's replacement.
- [[Differential Testing of Consensus Clients]] — spec vectors, differential fuzzing and mainnet replay that keep six consensus clients agreeing, and the stake thresholds that make a divergence costly.
- [[Non-Finality Resilience Testing]] — what long non-finality does to clients (Holesky 2025, state growth past 1 TB), the inactivity leak's timescales, and the non-finality devnets and scenarios that test it.
- [[Decoupled Consensus and Heartbeat Committees]] — the proposed successor to Gasper: a sampled heartbeat committee for the head and a separate full-set finality gadget (EIP-8453).
- [[Inactivity Leak Attacks and Partition Safety]] — how the leak turns a long partition into conflicting finality, and the Byzantine strategies that speed it up.
- [[Testnet Lifecycle and Shadow Forks]] — how protocol upgrades are rehearsed on devnets, shadow forks, Sepolia and Hoodi, and why exit queues wear testnets out.
- [[Incentive Attacks on Ethereum Consensus]] — how withholding and release timing turn honest attestations into penalties (staircase, BunnyFinder).
- [[Validator Reward Design and Anti-Correlation Penalties]] — how attestation rewards are split, and the 2026 proposals to charge more for shared outages (EIP-7716) and burn rewards as stake grows (EIP-8363).
- [[Bribery and Commitment Attacks on Consensus]] — what it would cost to buy a head vote compared with a finalized block.
- [[Rational Fault Tolerance]] — how far slashing deters a double spend, and what caps on finalized value add.
