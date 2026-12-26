---
aliases:
  - Quick Slots
  - EIP-8198
  - Slot Deadlines
  - Shorter Slot Times
  - 6-Second Slots
  - EIP-7782
  - SLOT_DURATION_SCHEDULE
tags:
  - distributed-systems
  - frontier
  - consensus
  - blockchain
  - ethereum
  - proof-of-stake
  - synchrony
  - latency
  - mev
status: complete
sources:
  - https://eips.ethereum.org/EIPS/eip-8198
  - https://github.com/ethereum/EIPs/pull/12217
  - https://github.com/ethereum/consensus-specs/pull/5592
  - https://github.com/ethereum/consensus-specs/tree/master/specs/_features/eip8198
  - https://github.com/ethereum/consensus-specs/blob/master/configs/mainnet.yaml
  - https://ethereum-magicians.org/t/the-case-for-quick-slots-in-hegota/27708
  - https://notes.ethereum.org/@CarlBeek/QuickSlots
  - https://ethereum-magicians.org/t/eip-8198-quick-slots/28057
  - https://eips.ethereum.org/EIPS/eip-7782
  - https://ethereum-magicians.org/t/eip-7782-the-case-for-2x-shorter-slot-times-in-glamsterdam/24616
  - https://www.theblock.co/amp/post/319710/ethereum-proposal-eip-7781-calls-for-slot-time-reduction-from-12-to-8-seconds-to-boost-transaction-throughput
  - https://rig.ethereum.org/post/an-analysis-of-attestation-timings-in-a-6-s-slot
  - https://ethresear.ch/t/an-analysis-of-attestation-timings-in-a-6-s-slot/23016
  - https://ethresear.ch/t/is-the-slot-0-reorg-cost-fixable-epbs-attestation-deadline-study/25338
  - https://collective.flashbots.net/t/a-take-on-quick-slots/5979
  - https://arxiv.org/abs/2509.21475
  - https://arxiv.org/abs/2305.14604
  - https://arxiv.org/html/2509.24849
  - https://cryptoslate.com/why-faster-block-times-wont-fix-ethereums-biggest-market-losses/
  - https://katemgrey.substack.com/p/the-slot-is-a-time-budget
  - https://katemgrey.substack.com/p/what-the-strawmap-moved-this-month
  - https://etherworld.co/ethereum-protocol-update-acdc-188/
  - https://forklog.com/en/ethlabs-proposes-dropping-quick-slots-from-hegota-to-prioritize-post-quantum-security-by-2027/
  - https://forkcast.org/calls/acdc/191/
  - https://github.com/ethereum/execution-specs/issues/3783
  - https://notes.ethereum.org/@ethpandaops/hegota-devnet-0
  - https://theblock.co/news/ecosystems/2026-12-10-ethereum-shelves-non-critical-upgrades-race-quantum-safe-consensus-buterin-says-454252
  - https://ethlabs.org/writings/pq-orbit.html
  - https://hackmd.io/@dataalways/latency-is-money
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#A Slot Is a Time Budget|A Slot Is a Time Budget]]
    - [[#Deadlines in Basis Points|Deadlines in Basis Points]]
    - [[#What Is Counted in Slots and What in Seconds|What Is Counted in Slots and What in Seconds]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Slot Duration Schedule|The Slot Duration Schedule]]
    - [[#Deadlines That Stay in Basis Points|Deadlines That Stay in Basis Points]]
    - [[#Worked Example: One Slot at 12 s and at 10 s|Worked Example: One Slot at 12 s and at 10 s]]
    - [[#Rewards, Penalties and Churn|Rewards, Penalties and Churn]]
    - [[#Execution Layer: Gas, Base Fee and Blobs|Execution Layer: Gas, Base Fee and Blobs]]
    - [[#What Changes for Applications|What Changes for Applications]]
    - [[#Shorter Slots Meet ePBS, Honest Reorgs and Timing Games|Shorter Slots Meet ePBS, Honest Reorgs and Timing Games]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Ethereum makes a block every 12 seconds, and almost every number in the protocol quietly assumes that. "Quick slots" (EIP-8198) would turn the slot length into a scheduled parameter and cut it to 10 seconds, rescaling rewards, penalties, churn and the base fee so they keep their wall-clock meaning, while every deadline inside the slot stays a fixed fraction of it. Core developers took it out of the Hegotá fork on November 12, 2026, to make room for post-quantum work; the spec lives on as a standalone feature.*

- **What it changes.** `SLOT_DURATION_SCHEDULE` maps fork epochs to slot lengths (12,000 ms at genesis, 10,000 ms proposed). 32 slots per epoch stays, so an epoch drops from 384 s to 320 s and two-epoch finality from about 12.8 to about 10.7 minutes ([EIP-8198](https://eips.ethereum.org/EIPS/eip-8198)).
- **What stays the same per second.** Issuance and churn scale by $r = 5/6$ per epoch, the inactivity penalty by $r^2$, gas and blobs per block by about $5/6$, and the base fee's maximum step from 1/8 to 5/48, so per-second rates are unchanged ([EIP-8198](https://eips.ethereum.org/EIPS/eip-8198)).
- **What shrinks.** Every in-slot deadline is a percentage, so every window loses a sixth: under [[Enshrined Proposer-Builder Separation|Gloas]] values, attestations at 2.5 s instead of 3 s, the honest-reorg cutoff at about 1.67 s instead of 2 s ([mainnet config](https://github.com/ethereum/consensus-specs/blob/master/configs/mainnet.yaml)). The EIP says the final values are "to be confirmed by phase 2 testing".
- **Status (Dec 19, 2026).** Draft. Considered for Inclusion in Hegotá on Oct 1, moved to Declined for Inclusion on Nov 12 (ACDC 191), excluded from hegota-devnet-0 (Dec 11). Ethlabs says it "will work on slot reduction in 2028" ([ForkLog](https://forklog.com/en/ethlabs-proposes-dropping-quick-slots-from-hegota-to-prioritize-post-quantum-security-by-2027/); [Kate M Grey](https://katemgrey.substack.com/p/what-the-strawmap-moved-this-month); [hegota-devnet-0](https://notes.ethereum.org/@ethpandaops/hegota-devnet-0)).

## ***The Problem***

---

*A shorter slot is the simplest latency win a chain can ship, but the slot is also the clock that every timeout, reward rate and economic constant is written against. The hard part is not changing one number; it is finding everything that silently depends on it and deciding, for each, whether it should keep its count or its wall-clock meaning.*

Users feel slot time directly. A transaction waits on average half a slot to be included, a rollup posts and reads L1 once per slot, an exchange counts deposits in blocks, and an on-chain market only updates its price once per block. Shorter slots improve all of these at once, which is why Carl Beekhuizen called it potentially the largest UX upgrade in Ethereum's history ([Ethereum Magicians, Feb 10, 2026](https://ethereum-magicians.org/t/the-case-for-quick-slots-in-hegota/27708)).

The costs are of two kinds:

- **Timing.** Within a slot, a block has to be built, gossiped to every attester, checked, voted on and the votes aggregated. Those steps have fixed physical costs (round trips across the planet, signature checks, block execution). Shrinking the slot shrinks every window between them, and the slowest validators and the most distant ones feel it first ([EIP-8198 security considerations](https://eips.ethereum.org/EIPS/eip-8198); [Flashbots, Sep 2026](https://collective.flashbots.net/t/a-take-on-quick-slots/5979)).
- **Accounting.** Rewards are paid per epoch, churn is limited per epoch, the inactivity leak grows per epoch, the base fee moves per block, and gas is limited per block. If slots shrink and nothing else changes, issuance per year, throughput per second and the leak's speed all rise by the same 20%. Contracts that count blocks (timelocks, governance periods, TWAP windows) also silently get shorter in wall-clock time ([EIP-8198](https://eips.ethereum.org/EIPS/eip-8198)).

So a slot change is really an audit: every constant must be sorted into "keeps its count" or "keeps its duration", and the in-slot deadlines need their own decision because they are the thing most likely to break.

## ***Foundations***

---

*Three ideas make the rest readable: the slot as a pipeline of deadlines, why those deadlines are written as fractions of the slot, and which parameters are counts versus durations.*

### A Slot Is a Time Budget

Today (pre-Gloas) a 12 s slot is cut into three phases ([[Proof-of-Stake Consensus]]):

| Phase | Ends at | What has to happen |
|---|---|---|
| Proposal | 4 s (3333 bps) | Block built, gossiped and checked by attesters |
| Attestation | 8 s (6667 bps) | Attestations gossiped to subnets and aggregated |
| Aggregation | 12 s | Aggregates reach the next proposer |

Each deadline is a synchrony assumption: honest nodes behave correctly if messages arrive before it ([[Failure Models]], [[Clock Synchronization]]). Kate M Grey's summary is that block propagation, validation and aggregation all draw on "a few seconds before the vote is due", so shorter slots and bigger blocks compete for the same budget ([The Slot Is a Time Budget, Nov 6, 2026](https://katemgrey.substack.com/p/the-slot-is-a-time-budget)).

[[Enshrined Proposer-Builder Separation]] (Gloas, mainnet Jan 26, 2027) re-cuts the budget: attestations at 2500 bps, the builder's payload due at 5000 bps, the Payload Timeliness Committee votes at 7500 bps, and execution moves into the next slot ([mainnet config](https://github.com/ethereum/consensus-specs/blob/master/configs/mainnet.yaml)).

### Deadlines in Basis Points

The consensus spec writes in-slot deadlines as basis points (1/10,000) of the slot length, not seconds. The helper is

$$
\text{deadline\_ms}(b) = \left\lfloor \frac{b \cdot \text{slot\_ms} + 5000}{10000} \right\rfloor
$$

**In plain English:** a deadline is $b/100$ percent of the slot, rounded to the nearest millisecond. **Example:** `ATTESTATION_DUE_BPS = 3333` at 12,000 ms gives $(3333 \cdot 12000 + 5000) / 10000 = 4000$ ms; at 10,000 ms it gives 3333 ms ([EIP-8198 fork-choice spec](https://github.com/ethereum/consensus-specs/tree/master/specs/_features/eip8198)).

Writing deadlines this way is what makes a slot-length change a config change for timing; the open question is whether the *percentages* are still right at the new length, which nflaig raised on the proposal thread: the `_BPS` percentages may need separate tuning ([Ethereum Magicians, Feb 27, 2026](https://ethereum-magicians.org/t/the-case-for-quick-slots-in-hegota/27708)).

### What Is Counted in Slots and What in Seconds

| Kind | Examples | Rule under EIP-8198 | Effect at 10 s |
|---|---|---|---|
| Per-epoch rates | Base reward, churn limits | Scale by $r$ | Same per day |
| Quadratic in time | Inactivity penalty | Scale by $r^2$ | Leak has same wall-clock speed |
| Per-block rates | Gas limit, blob target, base-fee step | Scale by about $r$ | Same per second |
| Windows in epochs | Slashing windows, withdrawability delay, sync committee period | Keep the count | Shorter in wall-clock time |
| Retention in time | Blob data retention | Defined in ms | Same wall-clock span |
| In-slot deadlines | Attestation, aggregate, reorg cutoff, payload, PTC | Keep basis points | Each window a sixth shorter |

Source for every row: [EIP-8198](https://eips.ethereum.org/EIPS/eip-8198).

## ***How We Got Here***

---

*Shorter slots have been proposed for every fork since late 2024. The first try was a 6 s headliner that tied the change to a fixed number; the second made slot length a schedulable parameter and tried 10 s as a non-headliner. Both were set aside, the second for post-quantum work.*

```mermaid
timeline
    title Shorter Ethereum slots
    2024 : EIP-7781 (8 s) and EIP-7782 (6 s) drafts (Oct)
    2025 : Case for 6 s slots in Glamsterdam (Jun)
         : EIP-7782 dropped from Glamsterdam (Aug 14)
         : RIG attestation-timing study for 6 s (Sep)
    2026 : Case for quick slots in Hegota (Feb 10)
         : EIP-8198 draft (Mar 17)
         : Flashbots take, rewrite to a 10 s schedule (Sep)
         : CFI for Hegota (Oct 1), in heze-devnet-2 at 12 s (Oct)
         : Moved to DFI at ACDC 191 (Nov 12)
         : Excluded from hegota-devnet-0 (Dec 11)
```

- **Oct 2024, two numbers.** Ben Adams proposed 8 s slots (EIP-7781), pitched as about 33% more throughput with no bigger blocks ([The Block, Oct 7, 2024](https://www.theblock.co/amp/post/319710/ethereum-proposal-eip-7781-calls-for-slot-time-reduction-from-12-to-8-seconds-to-boost-transaction-throughput)). EIP-7782 (Adams, Feist, Silva, Harris, Oct 5, 2024) proposed 6 s with gas and blobs halved per block, so throughput stays level, and deadlines at 0, 3,000 and 4,500 ms ([EIP-7782](https://eips.ethereum.org/EIPS/eip-7782)).
- **Jun to Aug 2025, Glamsterdam.** Monnot, Adams, Feist and Ma argued for 6 s in Glamsterdam: faster inclusion and censorship resistance, less arbitrage loss, more frequent auctions, smaller and more frequent staking rewards ([Ethereum Magicians, Jun 20, 2025](https://ethereum-magicians.org/t/eip-7782-the-case-for-2x-shorter-slot-times-in-glamsterdam/24616)). Pushback: Giulio2002 doubted ePBS and 6 s slots could ship in one fork; msoos noted that cross-globe latency leaves only about 30 network round trips in 6 s; rolfyone said issuance and gas effects were undefined. It was dropped from Glamsterdam on Aug 14, 2025 ([Kate M Grey](https://katemgrey.substack.com/p/the-slot-is-a-time-budget)).
- **Sep 2025, measurement.** Maria Silva (EF Robust Incentives Group) studied a week of mainnet: blocks arrive at a 95th percentile of 3.3 s, pure propagation is under 1 s (about 800 ms at the 95th percentile for blocks from the big relays), and attestation subnets reach a supermajority in under 830 ms on average and 1,962 ms at the 95th percentile. Her reading: the start of the slot is not used only for propagation, so there is slack ([RIG](https://rig.ethereum.org/post/an-analysis-of-attestation-timings-in-a-6-s-slot)).
- **Feb to Mar 2026, the schedule idea.** Beekhuizen proposed shipping "quick slots" as a non-headliner beside FOCIL, in three phases: remove the 12 s assumption from clients, characterize consensus-layer bottlenecks the way the execution layer did with perf-nets, then cut the slot step by step. Six seconds is ideal, eight more realistic, and ten still worth shipping; if none is safe, the infrastructure ships with 12 s ([HackMD](https://notes.ethereum.org/@CarlBeek/QuickSlots)). EIP-8198 followed on Mar 17, 2026, by Beekhuizen, Monnot and Busa ([EIP-8198](https://eips.ethereum.org/EIPS/eip-8198)); smartprogrammer proposed modeling the schedule on EIP-7892's blob-parameter-only (BPO) forks so later cuts are config-only ([Ethereum Magicians, Mar 28, 2026](https://ethereum-magicians.org/t/eip-8198-quick-slots/28057)).
- **Sep to Oct 2026, scoping.** In September the draft still used 8 s as a placeholder; the EF protocol cluster put it in B tier ([CryptoSlate, Sep 21, 2026](https://cryptoslate.com/why-faster-block-times-wont-fix-ethereums-biggest-market-losses/)). The rewrite in EIPs PR 12217 retargeted 10 s and introduced `SLOT_DURATION_SCHEDULE` with exact in-formula ratios ([PR 12217](https://github.com/ethereum/EIPs/pull/12217)). It became CFI on Oct 1, 2026, with three of five consensus clients reportedly in favour, on condition that it "must still demonstrate that it can operate safely" ([EtherWorld, ACDC #188](https://etherworld.co/ethereum-protocol-update-acdc-188/)). heze-devnet-2 included it but ran at 12 s, as agreed on ACDT #100 ([execution-specs #3783](https://github.com/ethereum/execution-specs/issues/3783)).
- **Nov 2026, set aside.** Ethlabs' "pqai27" position (Nov 11) said "We will withdraw quick slots from Hegotá"; the next day's consensus call moved it "from CFI to DFI" ([Kate M Grey, Nov 30, 2026](https://katemgrey.substack.com/p/what-the-strawmap-moved-this-month); [ACDC 191](https://forkcast.org/calls/acdc/191/)). On Dec 10 developers agreed to clear Hegotá of non-critical upgrades for post-quantum consensus ([The Block](https://theblock.co/news/ecosystems/2026-12-10-ethereum-shelves-non-critical-upgrades-race-quantum-safe-consensus-buterin-says-454252)).

## ***How It Works***

---

*Follow the spec as it stands on December 18, 2026: a schedule of slot lengths, a piecewise clock, deadlines frozen in basis points, and a set of ratios applied inside the reward, penalty, churn and base-fee formulas. Then see what the shorter windows do to ePBS and to the reorg and timing-game machinery.*

### The Slot Duration Schedule

`SLOT_DURATION_SCHEDULE` lists (epoch, milliseconds) entries: genesis at 12,000 ms, the upgrade at 10,000 ms. Entries must be strictly ascending, activate only at upgrade epochs and be whole seconds ([EIP-8198](https://eips.ethereum.org/EIPS/eip-8198)). The consensus spec implements it as `get_slot_durations()` and `get_slot_duration_ms(epoch)`, and replaces `genesis_time + 12 × slot` with a piecewise sum:

$$
t(s) = t_{\text{genesis}} + \sum_{i} \big(\min(s, S_{i+1}) - S_i\big)^{+} \cdot d_i
$$

where $S_i$ is the first slot of era $i$ and $d_i$ its slot length. **In plain English:** time is the sum, over each era, of the slots spent in it times that era's slot length. **Example:** a fork at slot 1,000,000 with $d_0 = 12$ s and $d_1 = 10$ s puts slot 1,000,100 at $t_{\text{genesis}} + 12{,}000{,}000 + 1{,}000$ s ([`compute_time_at_slot_ms`](https://github.com/ethereum/consensus-specs/tree/master/specs/_features/eip8198)).

The fork-choice store clock moves to milliseconds. `SLOTS_PER_EPOCH` stays 32; `SLOT_DURATION_MS` is deprecated ([EIP-8198](https://eips.ethereum.org/EIPS/eip-8198)). In the spec as of Dec 18, 2026, the feature sits under `_features/eip8198`, upgrades from a Heze state, and has its own `EIP8198_FORK_EPOCH` set to "TBD" ([consensus-specs](https://github.com/ethereum/consensus-specs/tree/master/specs/_features/eip8198)); the EIP text still names `HEZE_FORK_EPOCH`.

### Deadlines That Stay in Basis Points

EIP-8198 does not pick new deadline values. Attestation, aggregate, sync, `PROPOSER_REORG_CUTOFF_BPS` and any payload or inclusion-list deadlines are inherited and "to be confirmed by phase 2 testing", and they are evaluated against the slot length at the fork epoch, so a later fork that changes duration must define its own deadlines ([EIP-8198](https://eips.ethereum.org/EIPS/eip-8198); [fork-choice spec](https://github.com/ethereum/consensus-specs/tree/master/specs/_features/eip8198)). The spec PR deferred the choice explicitly ([consensus-specs #5592](https://github.com/ethereum/consensus-specs/pull/5592)).

Applying today's configured bps to both lengths (my arithmetic with the spec's rounding rule):

| Deadline (bps) | Pre-Gloas at 12 s | Gloas at 12 s | Gloas bps at 10 s |
|---|---|---|---|
| `PROPOSER_REORG_CUTOFF_BPS` (1667) | 2.0 s | 2.0 s | 1.667 s |
| Attestation (3333, Gloas 2500) | 4.0 s | 3.0 s | 2.5 s |
| Aggregate (6667, Gloas 5000) | 8.0 s | 6.0 s | 5.0 s |
| `PAYLOAD_DUE_BPS` (5000) | n/a | 6.0 s | 5.0 s |
| `PAYLOAD_ATTESTATION_DUE_BPS` (7500) | n/a | 9.0 s | 7.5 s |
| `INCLUSION_LIST_DUE_BPS` (7500, FOCIL) | n/a | 9.0 s | 7.5 s |

Config values from the [mainnet config](https://github.com/ethereum/consensus-specs/blob/master/configs/mainnet.yaml).

### Worked Example: One Slot at 12 s and at 10 s

Take a Gloas-era slot $n$ with a relay-sourced block published 800 ms in (the 95th-percentile pure propagation for big-relay blocks, [RIG](https://rig.ethereum.org/post/an-analysis-of-attestation-timings-in-a-6-s-slot)) and an attester whose view of the block lands at 1.8 s:

```mermaid
sequenceDiagram
    participant P as Proposer
    participant A as Attesters
    participant B as Builder
    participant C as PTC
    Note over P,C: slot n starts (t = 0)
    P->>A: beacon block with builder bid (out by 0.8 s)
    Note over A: attestation due: 3.0 s at 12 s slots, 2.5 s at 10 s
    A->>A: vote, then aggregate (due 6.0 s / 5.0 s)
    B->>A: payload envelope and blob columns (due 6.0 s / 5.0 s)
    Note over C: PTC votes on timeliness (9.0 s / 7.5 s)
    Note over P,C: slot n+1 starts (12 s / 10 s), payload executed
```

- **At 12 s:** the attester has 1.2 s of slack before its vote; the builder has until 6 s to reveal.
- **At 10 s:** slack is 0.7 s, the builder's window is 5 s, and a block seen after 1.667 s (instead of 2 s) is past the honest-reorg cutoff if it also gets few votes.
- **Same block, a slow attester at 2.7 s:** on time at 12 s (2.7 < 3.0), late at 10 s (2.7 > 2.5), so it votes for the parent and loses its head reward.

The point: absolute network delays do not shrink with the slot, so a fixed delay eats a larger share of every window.

### Rewards, Penalties and Churn

With $r = d_{\text{new}} / 12{,}000$ ms $= 5/6$ ([EIP-8198 beacon-chain spec](https://github.com/ethereum/consensus-specs/tree/master/specs/_features/eip8198)):

$$
\text{base reward per epoch} \times r, \qquad \text{churn per epoch} \times r, \qquad \text{inactivity penalty} \times r^2
$$

**In plain English:** an epoch is now 5/6 as long, so it pays 5/6 as much and lets 5/6 as many validators in or out; the leak's penalty grows with the *square* of time inactive, so it shrinks by $r^2$. **Example:** a day holds $86{,}400 / 384 = 225$ epochs at 12 s and $86{,}400/320 = 270$ at 10 s; $270 \times 5/6 = 225$, so daily issuance and daily churn are unchanged. The effective `BASE_REWARD_FACTOR` becomes $64 \times 5/6 \approx 53.33$ ([EIP-8198](https://eips.ethereum.org/EIPS/eip-8198)). The leak arithmetic is worked in [[Inactivity Leak Attacks and Partition Safety]].

Rewards are priced at the length of the epoch they pay for, not the one they are processed in, which matters only for the first epoch after the change. Epoch-counted windows keep their counts: `MIN_VALIDATOR_WITHDRAWABILITY_DELAY` falls from about 27.3 to about 22.8 hours; the weak subjectivity period from about 7.0 to about 6.8 days; blob data retention is redefined as `MIN_BLOB_DATA_RETENTION_MS` = 1,572,864,000 ms (about 18.2 days, 4,096 epochs at 12 s, about 4,916 at 10 s) ([EIP-8198](https://eips.ethereum.org/EIPS/eip-8198)). Reviewers on the spec PR disagreed on whether retention should be in seconds or epochs, and terencechain noted the weak subjectivity period and the serving windows could move in opposite directions ([consensus-specs #5592](https://github.com/ethereum/consensus-specs/pull/5592)).

### Execution Layer: Gas, Base Fee and Blobs

- **Base fee.** `BASE_FEE_MAX_CHANGE_DENOMINATOR` stays 8, and a new `BASE_FEE_REFERENCE_SLOT_SECONDS = 12` makes the maximum per-block change $\min(d, 12)/96$: 1/8 at 12 s, 5/48 at 10 s. Headers must carry a `slot_number` greater than the parent's (EIP-7843) ([EIP-8198](https://eips.ethereum.org/EIPS/eip-8198)). **Check:** the maximum rate per second is $0.125/12 = 0.01042$ at 12 s and $(5/48)/10 = 0.01042$ at 10 s, identical.
- **Gas limit.** No consensus rescaling: validators lower their target by $5/6$ (the EIP's example: 100M to about 83.3M) through the usual ±1/1024 per-block steps and an advisory `GAS_LIMIT_SCHEDULE`. If coordination fails, gas per second can overshoot by up to 20% temporarily, which the EIP calls bounded and not a consensus problem ([EIP-8198](https://eips.ethereum.org/EIPS/eip-8198)). Reviewers debated scaling ratios versus targeting a number directly ([consensus-specs #5592](https://github.com/ethereum/consensus-specs/pull/5592)).
- **Blobs.** The EIP changes no blob parameters itself; a separate EIP-7892 `BLOB_SCHEDULE` entry at the same epoch is needed. The PR 12217 rewrite proposed max 21 to 17 and target 14 to 12 ([PR 12217](https://github.com/ethereum/EIPs/pull/12217)). Per second that is a target of $14/12 \approx 1.17$ vs $12/10 = 1.2$ blobs/s and a max of 1.75 vs 1.7 (my arithmetic), close but not exact because blob counts are integers.

### What Changes for Applications

Block-counted logic gets shorter in wall-clock time: timelocks, governance periods, per-block rates, TWAP windows, and any tool computing `genesis_time + 12 × slot`. The EIP-4788 beacon-root and EIP-2935 block-hash buffers keep 8,191 entries, so their coverage falls from about 27.3 to about 22.8 hours, and around the fork some pre-upgrade beacon roots are overwritten early and lookups revert ([EIP-8198](https://eips.ethereum.org/EIPS/eip-8198)). This is the same class of break that the [[Testnet Lifecycle and Shadow Forks|testnet ladder]] exists to catch.

### Shorter Slots Meet ePBS, Honest Reorgs and Timing Games

- **The ePBS free option.** Under Gloas the builder commits a bid in the beacon block and reveals the payload by 50% of the slot, so it holds an option to withhold if prices move. Mazorra et al. found shortening that window to 6 s cuts exercise by over a third ([arXiv 2509.24849](https://arxiv.org/html/2509.24849)); Beekhuizen counts fewer empty blocks among quick slots' benefits ([HackMD](https://notes.ethereum.org/@CarlBeek/QuickSlots)). At 10 s the window is 5 s. See [[Enshrined Proposer-Builder Separation#The Free Option Problem|The Free Option Problem]].
- **The attestation deadline was already contested.** For Gloas at 12 s, CPerezz measured that a 3 s deadline would leave about 16% of today's surviving slot-0 blocks "seen late" and 2 s about 61%; Gloas chose 3 s ([ethresear.ch, Jul 2026](https://ethresear.ch/t/is-the-slot-0-reorg-cost-fixable-epbs-attestation-deadline-study/25338)). Quick slots with Gloas bps would put it at 2.5 s, between those two points; no published measurement covers 2.5 s.
- **Honest reorgs.** Clients reorg a late block that arrives after `PROPOSER_REORG_CUTOFF_BPS` with weak support ([[Proposer Boost and Reorg Attacks]]). Keeping 1667 bps moves that line from 2 s to about 1.67 s, so blocks published in the 1.67 to 2 s band move from safe to reorgable.
- **Timing games.** In 2024 data, fork rates rose sharply once the winning bid arrived after about 2,500 ms, under a 4 s deadline ([Data Always](https://hackmd.io/@dataalways/latency-is-money)). The cliff tracks the attestation deadline, so with shorter deadlines proposers who wait for higher bids have less room, and the value of waiting per second stays similar. No source read for this note quantifies timing games at 10 s.
- **Geography.** Flashbots' take, drawing on Yang, Öz, Wu and Zhang's calibrated simulations, is that cutting 12 to 6 s increased regional reward disparities but left geographic centralization largely unchanged, and that 10 s or 8 s is unlikely to materially increase centralization pressure today ([Flashbots Collective, Sep 3, 2026](https://collective.flashbots.net/t/a-take-on-quick-slots/5979); [arXiv 2509.21475](https://arxiv.org/abs/2509.21475)).

## ***Where It Is Now***

---

*As of December 19, 2026: quick slots are a written, tested feature with no fork. Hegotá was re-scoped around post-quantum consensus, and the slot-reduction line on the roadmap now starts years out.*

- **Not in any fork.** DFI for Hegotá since Nov 12, 2026; excluded from hegota-devnet-0, which launched Dec 11 with post-quantum and account EIPs ([hegota-devnet-0](https://notes.ethereum.org/@ethpandaops/hegota-devnet-0)). As of Nov 25 the Hegotá meta-EIP (EIP-8081) still listed it as Considered, which lagged the call ([Kate M Grey](https://katemgrey.substack.com/p/what-the-strawmap-moved-this-month)).
- **Spec kept alive.** consensus-specs carries `_features/eip8198` on top of Heze with `SLOT_DURATION_MS_EIP8198: 10000` and a TBD fork epoch ([consensus-specs](https://github.com/ethereum/consensus-specs/tree/master/specs/_features/eip8198)). Execution-spec work tested synthetic 12 to 10 to 8 to 6 s eras (109/109 tests) and found no execution invariant that needs runtime slot-length history ([Ethereum Magicians, Sep 23, 2026](https://ethereum-magicians.org/t/eip-8198-quick-slots/28057)).
- **Roadmap.** On the Strawmap, the quick-slots box moved from the Hegotá column to J* (shown as early 2029) between Nov 6 and 15, and the "slot duration decreases" bar now starts at K* ([Kate M Grey](https://katemgrey.substack.com/p/what-the-strawmap-moved-this-month)). Ethlabs: "We still believe in Quick Slots and will work on slot reduction in 2028" ([ForkLog, Nov 12, 2026](https://forklog.com/en/ethlabs-proposes-dropping-quick-slots-from-hegota-to-prioritize-post-quantum-security-by-2027/)).
- **Pulling the other way.** Ethlabs' Orbit design for post-quantum consensus (Dec 10) says the early-slot burst is the main networking constraint and that 32k attesters could work "likely with a later attestation deadline" ([pq-orbit](https://ethlabs.org/writings/pq-orbit.html)), the opposite direction from shorter slots. Proposals to decouple block production from finality argue the large per-slot committee is what ties slot time to finality time ([[Ebb-and-Flow Protocols and Dynamic Availability]]; [[Decoupled Consensus and Heartbeat Committees]]).
- **Gloas first.** Gloas (ePBS) is set for mainnet at epoch 505,600, Jan 26, 2027, with its own 2500/5000/7500 bps deadlines ([mainnet config](https://github.com/ethereum/consensus-specs/blob/master/configs/mainnet.yaml)); any future slot cut would apply on top of those.

## ***Trade-offs & Open Problems***

---

*The benefits are mostly modeled and the costs mostly fall on the slowest participants. The specific unknowns are the safe minimum slot, whether deadlines should stay proportional, and how much of the claimed market gain is real.*

| Choice | Gains | Costs |
|---|---|---|
| Keep deadlines in bps | One knob; no new deadline debate | Every window shrinks; propagation does not |
| Retune deadlines per length | Can protect propagation time | Re-opens debates like the 3 s Gloas choice each fork |
| Keep gas per second | No new EL load or state growth | More, smaller blocks raise per-second CL overhead |
| Keep epoch counts | No change to slashing or sync committee logic | Windows shrink in wall-clock time |
| Scheduled lengths | Later cuts become config changes | Piecewise time everywhere, more test surface |

- **Unknown safe minimum.** The authors say the safe minimum is not known and call 10 s "a reasonable placeholder"; the phase 2 characterization they planned has not reported (see [[Consensus-Layer Performance Characterization]] for the data that does exist; [EIP-8198](https://eips.ethereum.org/EIPS/eip-8198); [Kate M Grey](https://katemgrey.substack.com/p/the-slot-is-a-time-budget)).
- **Slow tail.** Silva's study found validator entities were the strongest predictor of late attestations and that more gas and blobs raise the odds of lateness ([RIG](https://rig.ethereum.org/post/an-analysis-of-attestation-timings-in-a-6-s-slot)). Shorter slots would push more of that tail past the deadline, which CryptoSlate argues could favour larger operators ([CryptoSlate](https://cryptoslate.com/why-faster-block-times-wont-fix-ethereums-biggest-market-losses/)).
- **Market gains are modeled.** The case cites arbitrage loss scaling with the square root of slot time, crediting Milionis et al. ([Ethereum Magicians](https://ethereum-magicians.org/t/the-case-for-quick-slots-in-hegota/27708)); that paper's abstract says "faster blockchains will result in reduced LP losses" because fees cut arbitrage profits in proportion to the fraction of blocks with profitable trades ([arXiv 2305.14604](https://arxiv.org/abs/2305.14604)). Under the square-root model, 12 to 10 s cuts losses by about 9% ($1 - \sqrt{10/12} \approx 0.087$, my arithmetic); CryptoSlate notes price jumps set a floor that shorter intervals don't remove ([CryptoSlate](https://cryptoslate.com/why-faster-block-times-wont-fix-ethereums-biggest-market-losses/)).
- **Finality changes speed, not kind.** Two-epoch finality falls from about 12.8 to 10.7 minutes; settlement policies that count blocks or epochs need review ([Kate M Grey](https://katemgrey.substack.com/p/the-slot-is-a-time-budget)). Seconds-level finality needs a different design ([[One-Round BFT Finality]], [[Fast Confirmation Rules]]).
- **Interaction with fork-choice fixes.** Shorter deadlines tighten the synchrony assumptions proposer boost and honest reorgs rely on; the long-term replacement for both is still research ([[Reorg-Resilient Fork Choice]]).
- **Base-fee composition.** A reviewer argued the base-fee scaling should use the original 12 s reference, not the previous era's length, or a later 10 to 8 s change would compute the wrong factor; the EIP's `BASE_FEE_REFERENCE_SLOT_SECONDS = 12` follows that approach ([PR 12217](https://github.com/ethereum/EIPs/pull/12217); [EIP-8198](https://eips.ethereum.org/EIPS/eip-8198)).

## ***Resources***

---

*Start with the EIP and its spec folder for the mechanism, Beekhuizen's case for the motivation, the RIG timing study and the Gloas deadline study for the data, and Kate M Grey's two posts for the status trail.*

- [EIP-8198: Quick Slots](https://eips.ethereum.org/EIPS/eip-8198), Beekhuizen, Monnot, Busa, 2026.
- [consensus-specs `_features/eip8198`](https://github.com/ethereum/consensus-specs/tree/master/specs/_features/eip8198) and [PR #5592](https://github.com/ethereum/consensus-specs/pull/5592).
- [EIPs PR 12217](https://github.com/ethereum/EIPs/pull/12217), the 10 s schedule rewrite.
- [Consensus mainnet config](https://github.com/ethereum/consensus-specs/blob/master/configs/mainnet.yaml), the deadline bps.
- [The Case for Quick Slots in Hegota](https://ethereum-magicians.org/t/the-case-for-quick-slots-in-hegota/27708) and [HackMD version](https://notes.ethereum.org/@CarlBeek/QuickSlots), Beekhuizen, Feb 2026; [EIP-8198 discussion](https://ethereum-magicians.org/t/eip-8198-quick-slots/28057).
- [EIP-7782](https://eips.ethereum.org/EIPS/eip-7782) and [the case for 6 s slots in Glamsterdam](https://ethereum-magicians.org/t/eip-7782-the-case-for-2x-shorter-slot-times-in-glamsterdam/24616), 2024 to 2025; [EIP-7781 coverage](https://www.theblock.co/amp/post/319710/ethereum-proposal-eip-7781-calls-for-slot-time-reduction-from-12-to-8-seconds-to-boost-transaction-throughput).
- [An analysis of attestation timings in a 6-s slot](https://rig.ethereum.org/post/an-analysis-of-attestation-timings-in-a-6-s-slot), Maria Silva, Sep 2025 ([ethresear.ch](https://ethresear.ch/t/an-analysis-of-attestation-timings-in-a-6-s-slot/23016)).
- [Is the slot-0 reorg cost fixable? ePBS attestation deadline study](https://ethresear.ch/t/is-the-slot-0-reorg-cost-fixable-epbs-attestation-deadline-study/25338), CPerezz, Jul 2026.
- [A Take on Quick Slots](https://collective.flashbots.net/t/a-take-on-quick-slots/5979), Flashbots, Sep 2026; [Geographical Centralization Resilience in Ethereum's Block-Building Paradigms](https://arxiv.org/abs/2509.21475), Yang, Öz, Wu, Zhang.
- [Automated Market Making and Arbitrage Profits in the Presence of Fees](https://arxiv.org/abs/2305.14604), Milionis, Moallemi, Roughgarden.
- [The Free Option Problem of ePBS](https://arxiv.org/html/2509.24849), Mazorra, Öz, Schlegel, Wu.
- [Latency is money](https://hackmd.io/@dataalways/latency-is-money), Data Always, Feb 2024.
- [The Slot Is a Time Budget](https://katemgrey.substack.com/p/the-slot-is-a-time-budget) and [What the Strawmap Moved This Month](https://katemgrey.substack.com/p/what-the-strawmap-moved-this-month), Kate M Grey, Nov 2026.
- Status: [EtherWorld, ACDC #188](https://etherworld.co/ethereum-protocol-update-acdc-188/); [ACDC 191](https://forkcast.org/calls/acdc/191/); [ForkLog on Ethlabs](https://forklog.com/en/ethlabs-proposes-dropping-quick-slots-from-hegota-to-prioritize-post-quantum-security-by-2027/); [heze-devnet v2.0.0 tracker](https://github.com/ethereum/execution-specs/issues/3783); [hegota-devnet-0](https://notes.ethereum.org/@ethpandaops/hegota-devnet-0); [The Block on the Hegotá re-scope](https://theblock.co/news/ecosystems/2026-12-10-ethereum-shelves-non-critical-upgrades-race-quantum-safe-consensus-buterin-says-454252); [Ethlabs pq-orbit](https://ethlabs.org/writings/pq-orbit.html).
- [CryptoSlate on market effects](https://cryptoslate.com/why-faster-block-times-wont-fix-ethereums-biggest-market-losses/), Sep 2026.

## ***Related Notes***

---

*The deadlines this moves, the mechanisms that depend on them, and the redesigns that would change what a slot has to carry.*

- [[Proposer Boost and Reorg Attacks]] — `PROPOSER_REORG_CUTOFF_BPS`, honest reorgs and timing games.
- [[Enshrined Proposer-Builder Separation]] — Gloas's 2500/5000/7500 bps deadlines and the free option.
- [[Inactivity Leak Attacks and Partition Safety]] — the $r^2$ leak rescaling worked through.
- [[Proof-of-Stake Consensus]] — slots, epochs, committees and finality.
- [[Validator Reward Design and Anti-Correlation Penalties]] — where the base reward and per-epoch penalties that get rescaled come from.
- [[Fast Confirmation Rules]] and [[One-Round BFT Finality]] — faster confirmation without, or beyond, shorter slots.
- [[Ebb-and-Flow Protocols and Dynamic Availability]] and [[Decoupled Consensus and Heartbeat Committees]] — splitting block production from finality.
- [[Reorg-Resilient Fork Choice]] — replacing proposer boost with view-merge, whose freeze deadline would shrink with the slot.
- [[Gossipsub and Its Successors]] — the propagation that has to fit in the shorter windows.
- [[Based Preconfirmations and Proposer Lookahead]] — promises that shorter slots would make less urgent.
- [[Clock Synchronization]] and [[Failure Models]] — the synchrony assumptions behind every deadline.
- [[Testnet Lifecycle and Shadow Forks]] and [[Non-Finality Resilience Testing]] — how a timing change would be rolled out and stressed.
- [[Post-Quantum Signature Aggregation]] — the work that took Hegotá's capacity.
- [[Consensus-Layer Performance Characterization]] — what phase 2 was meant to measure, what mainnet data already shows, and what is missing.
- [[Network Simulation for Protocol Design]] — how committee sizes and slot changes are tried in simulation first, and the limits of those timings.
- [[Rational Fault Tolerance]] — why rational leaders delay, and reward designs that price it.
