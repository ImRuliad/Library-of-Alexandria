---
aliases:
  - Inactivity Leak Attacks
  - Partition Safety
  - Conflicting Finalization
  - Double Finality
  - Leak Partition Attack
  - Probabilistic Bouncing Attack
tags:
  - distributed-systems
  - frontier
  - consensus
  - blockchain
  - ethereum
  - proof-of-stake
  - partitions
  - safety
  - incentives
status: complete
sources:
  - https://arxiv.org/html/2404.16363v2
  - https://ethresear.ch/t/inactivity-leak-unveiled/19774
  - https://arxiv.org/pdf/1710.09437v1
  - https://eth2book.info/latest/part2/incentives/inactivity/
  - https://eth2book.info/altair/part3/helper/predicates/
  - https://ethereum.github.io/consensus-specs/electra/beacon-chain/
  - https://ethresear.ch/t/explaining-the-liveness-guarantee/4228
  - https://arxiv.org/abs/2009.04987v2
  - https://arxiv.org/abs/2006.10698
  - https://ethresear.ch/t/analysis-of-bouncing-attack-on-ffg/6113
  - https://ethresear.ch/t/prevention-of-bouncing-attack-on-ffg/6114
  - https://notes.ethereum.org/@djrtwo/2023-fork-choice-reorg-disclosure
  - https://ethereum.org/developers/docs/consensus-mechanisms/pos/attack-and-defense/
  - https://eips.ethereum.org/EIPS/eip-8198
  - https://ethresear.ch/t/why-ethereum-needs-a-dynamically-available-protocol/24418
  - https://arxiv.org/html/2601.03862v1
  - https://arxiv.org/html/2512.20715v2
  - https://github.com/ethereum/EthLib/pull/2035
  - https://cryptodaily.co.uk/2026/07/ethereums-us-node-concentration-finality-risk
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Availability-Finality Dilemma|The Availability-Finality Dilemma]]
    - [[#What the Leak Does on Each Side of a Split|What the Leak Does on Each Side of a Split]]
    - [[#Why Nobody Gets Slashed|Why Nobody Gets Slashed]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Finalization Condition on One Branch|The Finalization Condition on One Branch]]
    - [[#Honest-Only Partitions|Honest-Only Partitions]]
    - [[#Attack 1: Voting on Both Branches|Attack 1: Voting on Both Branches]]
    - [[#Attack 2: Semi-Active Validators|Attack 2: Semi-Active Validators]]
    - [[#Attack 3: Growing Past One Third|Attack 3: Growing Past One Third]]
    - [[#Attack 4: Probabilistic Bouncing|Attack 4: Probabilistic Bouncing]]
    - [[#After the Partition Heals|After the Partition Heals]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Ethereum's inactivity leak restores finality when more than a third of stake goes quiet, but during a network partition each side sees the other side as the quiet one. Leave the partition up long enough and both sides finalize different chains, with nobody slashable; Byzantine validators can make that happen about ten times sooner.*

- **What it is.** The study of how the [[Proof-of-Stake Consensus|inactivity leak]], a liveness mechanism, turns into a safety hole when the network splits. On each branch, the validators on the other side miss votes, so their stake drains until the local side holds two thirds and finalizes.
- **The headline numbers.** With only honest validators in a 50/50 split, "Any network partition lasting longer than 4686 epochs will result in a loss of Safety because of conflicting finalization" (about 20.8 days at 6.4 minutes per epoch). With a third of stake Byzantine and voting on both sides, conflicting finalization comes after about 502 epochs, roughly 2.2 days ([Pavloff, Amoussou-Guenou and Tucci-Piergiovanni, DSN 2024](https://arxiv.org/html/2404.16363v2)).
- **Why slashing doesn't save it.** Honest validators on each side never double vote; they finalize because the other side's *weight* shrank. Casper FFG's authors said so in 2017: the leak "introduces the possibility of two conflicting checkpoints being finalized without any validator getting slashed" ([Casper FFG §4.2](https://arxiv.org/pdf/1710.09437v1)).
- **Where it is now (Dec 2026).** The leak is unchanged in design. EIP-8198 (draft, 10-second slots for Heze) rescales the penalty so the leak keeps the same wall-clock timescale ([EIP-8198](https://eips.ethereum.org/EIPS/eip-8198)); next-generation designs keep the "available chain plus finality gadget" split and the leak as the recovery path ([Zanolini, Mar 2026](https://ethresear.ch/t/why-ethereum-needs-a-dynamically-available-protocol/24418)).

## ***The Problem***
---
*A blockchain that never stops is valuable, and a finalized block that never reverts is valuable. During a partition you can't have both forever, and the leak quietly decides which one gives way after about three weeks.*

- **Finality is a promise.** Exchanges, bridges and [[Succinct Light Clients|light clients]] treat a finalized checkpoint as permanent. Casper FFG's accountable safety says breaking it costs at least a third of stake in slashing ([[Accountability and BFT Forensics]]).
- **The leak is a recovery tool for crashes.** If more than a third of stake goes offline for good, no checkpoint can reach two thirds again. The leak drains the absent validators so the rest regain two thirds without a hard fork ([eth2book](https://eth2book.info/latest/part2/incentives/inactivity/)).
- **A partition looks the same as a crash from inside.** "A protocol cannot distinguish between low participation and a network partition" ([Zanolini, ethresear.ch, Mar 2026](https://ethresear.ch/t/why-ethereum-needs-a-dynamically-available-protocol/24418)). So in a split, each side runs the leak against the other, and each side's finality is real only on its own branch.
- **Attackers can push it along.** A Byzantine minority that can reach both sides can attest on both branches or alternate between them, so each branch reaches two thirds much earlier ([DSN 2024](https://arxiv.org/html/2404.16363v2)).

## ***Foundations***
---
*Three ideas: no protocol is both live under changing participation and safe under partitions; the leak picks liveness on each side; and the resulting split is not slashable, so accountable safety does not cover it.*

### The Availability-Finality Dilemma

[[CAP and PACELC]] has a blockchain version. Neu, Tas and Tse state it as "no blockchain can be live under dynamic participation and safe under temporary network partitions" ([Ebb-and-Flow Protocols, 2020](https://arxiv.org/abs/2009.04987v2)); Lewis-Pye and Roughgarden prove a similar analog of CAP for permissionless protocols under partial synchrony ([Resource Pools and the CAP Theorem, 2020](https://arxiv.org/abs/2006.10698)).

Their answer is an *ebb-and-flow* protocol ([[Ebb-and-Flow Protocols and Dynamic Availability]]) with two ledgers: an available ledger that keeps growing, and a finalized prefix that "falls behind the full ledger when the network partitions" and catches up afterwards. Gasper is built this way: LMD-GHOST extends the chain, Casper FFG finalizes a prefix ([[Proof-of-Stake Consensus]]).

| Design | During a long partition | After it heals |
|---|---|---|
| Classic BFT (CometBFT) | No new blocks unless one side holds two thirds; stays safe | Resumes from one history |
| Ideal ebb-and-flow | Blocks on both sides; finalized prefix frozen | Available chains reorg; finalized prefix intact |
| Gasper with the leak | Blocks on both sides; after ~4,685 epochs both sides finalize | Two finalized histories; social recovery |
| Longest chain (Bitcoin) | Blocks on both sides; no finality to break | Heavier chain wins; deep reorg |

So the leak makes Gasper an ebb-and-flow protocol only for partitions shorter than the leak's clock.

### What the Leak Does on Each Side of a Split

The leak starts after more than four epochs without finality. Each validator carries an inactivity score: $+4$ per epoch it misses a correct target vote, $-1$ when it votes, and each epoch it loses score × effective balance / $2^{26}$ ([eth2book](https://eth2book.info/latest/part2/incentives/inactivity/); the full arithmetic is in [[Non-Finality Resilience Testing#The Inactivity Leak, in Numbers|Non-Finality Resilience Testing]]). In the continuous model of the DSN paper:

| Behavior on a branch | Score after $t$ epochs | Stake after $t$ epochs | Ejected (at 16.75 ETH) |
|---|---|---|---|
| Active every epoch | 0 | $s_0$ | Never |
| Semi-active (every other epoch) | $\approx 3t/2$ | $s_0 e^{-3t^2/2^{28}}$ | Epoch 7,652 |
| Inactive | $4t$ | $s_0 e^{-t^2/2^{25}}$ | Epoch 4,685 |

Source: [DSN 2024](https://arxiv.org/html/2404.16363v2) (the paper gives 7,652 in one place and 7,653 in another).

The key point: the leak only sees *this branch's* blocks. A validator attesting diligently on branch B is "inactive" from branch A's point of view. ethereum.org puts it as identifying validators "failing to attest or attesting contrary to the majority" ([ethereum.org](https://ethereum.org/developers/docs/consensus-mechanisms/pos/attack-and-defense/)).

### Why Nobody Gets Slashed

Casper FFG slashes two things: a double vote (two different votes for the same target epoch) and a surround vote ([eth2book predicates](https://eth2book.info/altair/part3/helper/predicates/)). Accountable safety says conflicting finalization implies at least a third of stake did one of those.

That proof assumes both branches weigh validators the same. The leak breaks this: on branch A the B-side's stake shrinks, on branch B the A-side's shrinks. Each honest validator votes only on its own branch, so there is no equivocation to prove. Hence the FFG paper's warning about conflicting finalization "without any validator getting slashed" ([Casper FFG §4.2](https://arxiv.org/pdf/1710.09437v1)). [[Accountability and BFT Forensics]] covers the general version: accountability is a property of a fixed validator set, and a changing set ([[Reconfiguration]], [[Weighted and Dynamic Quorums]]) needs extra conditions.

## ***How We Got Here***
---
*The trade-off was known from the first FFG paper; it took until 2024 for anyone to put numbers on it, including what an attacker adds.*

```mermaid
timeline
    title Inactivity leak and partition safety
    2017 : Casper FFG paper proposes the leak and flags no-slash conflicting finality (Oct)
    2018 : Liveness guarantee thread, Buterin calls 50/50 splits massively overrated (Nov)
    2019 : Bouncing attack on FFG and its first mitigation (Sep)
    2020 : Ebb-and-flow paper, availability-finality dilemma (Sep)
         : Beacon chain launches with quotient 2^26 (Dec)
    2021-2022 : Altair inactivity scores, Bellatrix quotient 2^24
    2023 : Mainnet's first leak, nine epochs (May)
         : Fork choice fixes remove the bouncing mitigation
    2024 : DSN paper, first analysis of the leak under partitions (Apr to Jun)
    2025 : Pectra raises max effective balance to 2048 ETH (May)
    2026 : EIP-8198 draft rescales the leak for 10 s slots (Mar)
         : EthLib Lean proof that the leak persists until finality advances (Nov)
```

- **2017.** Buterin and Griffith propose the leak for "catastrophic crashes" where more than a third of validators are lost, including through "a network partition". They describe the two-subset split, suggest that "each validator should simply favor whatever finalized checkpoint it saw first", and leave the full recovery algorithm as "an open problem" ([Casper FFG §4.2](https://arxiv.org/pdf/1710.09437v1)).
- **2018.** A thread on the liveness guarantee notes that after the leak "blocks in both network partitions can begin to finalize". Buterin replies that 50/50 splits are "massively overrated as a threat" and that the leak "is primarily there to deal with this '3/4 of the network goes offline at the same time' risk"; in 2020 he adds that its goal is "eventual recovery even in extreme scenarios, and a limited level of service until then" ([ethresear.ch thread](https://ethresear.ch/t/explaining-the-liveness-guarantee/4228)).
- **2019.** Ryuya Nakamura describes the *bouncing attack*: a minority withholds votes and releases them so honest validators keep switching their justified checkpoint between two forks, which can stall finality indefinitely ([analysis](https://ethresear.ch/t/analysis-of-bouncing-attack-on-ffg/6113)). The fix: only switch the justified checkpoint in the first $k$ slots of an epoch ([prevention](https://ethresear.ch/t/prevention-of-bouncing-attack-on-ffg/6114)), which became `SAFE_SLOTS_TO_UPDATE_JUSTIFIED`.
- **2020 to 2022.** The penalty quotient falls from $2^{26}$ to $3 \cdot 2^{24}$ (Altair) to $2^{24}$ (Bellatrix), so the leak runs faster ([eth2book](https://eth2book.info/latest/part2/incentives/inactivity/)). Faster liveness recovery is also a shorter partition-safety clock.
- **2023.** The fork-choice bugfix release removes `SAFE_SLOTS_TO_UPDATE_JUSTIFIED` and `best_justified_checkpoint`, because "Mitigations to the bouncing attack still allow for an attacker to split views" ([fork choice disclosure](https://notes.ethereum.org/@djrtwo/2023-fork-choice-reorg-disclosure)). The same year mainnet runs the leak for real, for nine epochs ([[Non-Finality Resilience Testing]]).
- **2024.** Pavloff, Amoussou-Guenou and Tucci-Piergiovanni publish "Byzantine Attacks Exploiting Penalties in Ethereum PoS" at DSN 2024, called by its own summary "the first theoretical analysis of the inactivity leak" ([ethresear.ch summary, Jun 10, 2024](https://ethresear.ch/t/inactivity-leak-unveiled/19774)).

## ***How It Works***
---
*All the attacks reduce to one inequality per branch: does the stake voting here reach two thirds of the stake this branch still counts? The leak shrinks the denominator; attackers grow the numerator.*

### The Finalization Condition on One Branch

Let a share $a$ of total stake be active on branch A and the rest, $1-a$, be inactive there with remaining balance fraction $x(t)$. A checkpoint can be justified (and then finalized) on A once

$$
\frac{a}{a + (1-a)\,x(t)} \;\ge\; \frac{2}{3}
\quad\Longleftrightarrow\quad
x(t) \le \frac{a}{2(1-a)},
\qquad x(t) = e^{-t^2/2^{25}}
$$

which gives the time to finality on that branch:

$$
t_A = \sqrt{2^{25}\,\ln\!\frac{2(1-a)}{a}}
$$

**In plain English:** the side that is online finalizes once the absent side's balances have shrunk enough that the online side is two thirds of what's left. Smaller online shares need the absent side to shrink further, and because loss grows with the *square* of time, halving the online share doesn't double the wait. The DSN paper uses $\min(t_A, 4685)$, treating ejection at epoch 4,685 as removing the absent stake ([DSN 2024](https://arxiv.org/html/2404.16363v2)).

**Worked example (50/50).** $a = 0.5$: $x \le 0.5$, so $t = \sqrt{2^{25} \ln 2} \approx 4{,}823$ epochs. But 32 ETH validators reach effective balance 16 ETH and are ejected at epoch 4,685, and $32/(32+16) = 2/3$ exactly, so both branches finalize at 4,685: about 20.8 days.

### Honest-Only Partitions

A partition breaks safety only when **both** sides finalize. The larger side finalizes first; the smaller side sets the clock.

| Split (larger / smaller) | Larger side finalizes | Smaller side, decay only | Smaller side, paper's model |
|---|---|---|---|
| 50 / 50 | 4,685 (ejection) | 4,823 | 4,685 |
| 60 / 40 | 3,107 (13.8 days) | 6,072 (27.0 days) | 4,685 |
| 70 / 30 | Immediately (already above 2/3) | 7,189 (32.0 days) | 4,685 |
| 80 / 20 | Immediately | 8,353 (37.1 days) | 4,685 |
| 90 / 10 | Immediately | 9,848 (43.8 days) | 4,685 |

The "decay only" column is this note's arithmetic from the formula above. The two columns differ because of exits: under the current spec an ejected validator joins the exit queue and stays active until its exit epoch, since a validator is active while `activation_epoch <= epoch < exit_epoch` ([eth2book predicates](https://eth2book.info/altair/part3/helper/predicates/)), and "Exiting validators remain subject to the inactivity leak while they sit in the queue" ([eth2book](https://eth2book.info/latest/part2/incentives/inactivity/)). Exits are rate-limited to at most 256 ETH of stake per epoch ([Electra spec](https://ethereum.github.io/consensus-specs/electra/beacon-chain/)), so mass ejections drain slowly and the smaller side's finality is governed by decay, not ejection. That reading is mine, not the paper's; for the 50/50 case it makes no difference.

```mermaid
sequenceDiagram
    participant A as Branch A (60% online)
    participant B as Branch B (40% online)
    Note over A,B: Partition starts, both sides stop finalizing
    Note over A,B: Epoch 5, leak starts on both branches
    A->>A: B-side validators look inactive, score +4 per epoch
    B->>B: A-side validators look inactive, score +4 per epoch
    Note over A: ~Epoch 3,107, B-side down to 75% of balance, A finalizes
    Note over B: ~Epoch 4,685, A-side ejected but queued, still leaking
    Note over B: ~Epoch 6,072, A-side down to 1/3 of balance, B finalizes
    Note over A,B: Conflicting finalized checkpoints, nobody slashable
```

### Attack 1: Voting on Both Branches

Byzantine validators (initial share $\beta_0$) that can reach both sides attest on both, every epoch. On each branch they count as active, so the active share is $p_0(1-\beta_0) + \beta_0$ and the honest validators on the other side are the only ones leaking. Results for $p_0 = 0.5$ ([DSN 2024](https://arxiv.org/html/2404.16363v2)):

| $\beta_0$ | Epochs to conflicting finalization | About |
|---|---|---|
| 0 | 4,685 | 20.8 days |
| 0.1 | 4,066 | 18.1 days |
| 0.15 | 3,622 | 16.1 days |
| 0.2 | 3,107 | 13.8 days |
| 0.33 | 502 | 2.2 days |

**Worked example ($\beta_0 = 0.2$).** On each branch, honest-active is $0.5 \times 0.8 = 0.4$ and Byzantine is $0.2$, so $0.6$ is voting and $0.4$ is leaking. The condition $0.6 \ge \tfrac{2}{3}(0.6 + 0.4x)$ gives $x \le 0.75$, so $t = \sqrt{2^{25}\ln(4/3)} \approx 3{,}107$ epochs, matching the paper. Near $\beta_0 = 1/3$ the voting share is almost two thirds on its own, so the absent side only has to lose about one effective-balance step, which is why the time collapses to a few hundred epochs.

Voting for conflicting targets in the same epoch is a double vote, so these validators *are* slashable. But the evidence only lands once someone includes it in a block after the partition heals; by then "the harm is already done" ([DSN 2024](https://arxiv.org/html/2404.16363v2)).

### Attack 2: Semi-Active Validators

To avoid slashing, Byzantine validators alternate: active on A one epoch, on B the next, never voting twice for one target. Their scores rise slowly ($\approx 3t/2$), so they leak too, but less than honest absentees. To finalize they must be active for two consecutive epochs on one branch, and they choose when. Results for $p_0 = 0.5$: 4,221, 3,819, 3,328 and 556 epochs for $\beta_0$ = 0.1, 0.15, 0.2 and 0.33 ([DSN 2024](https://arxiv.org/html/2404.16363v2)). The paper calls this "approximately eight times faster" at 0.33 and the slashable version "approximately ten times faster"; at 556 versus 502 epochs the two are close.

```mermaid
xychart-beta
    title "Epochs to conflicting finalization, 50/50 split (DSN 2024)"
    x-axis "Initial Byzantine share" [0, 0.1, 0.15, 0.2, 0.33]
    y-axis "Epochs" 0 --> 5000
    bar [4685, 4066, 3622, 3107, 502]
    line [4685, 4221, 3819, 3328, 556]
```

Bars: voting on both branches (slashable). Line: semi-active (not slashable).

### Attack 3: Growing Past One Third

Instead of finalizing, semi-active Byzantine validators can wait. The honest absentees on each branch lose stake faster and are ejected at epoch 4,685; the semi-active ones last until 7,652. Their share on a branch is

$$
\beta(t) = \frac{\beta_0 e^{-3t^2/2^{28}}}{p_0(1-\beta_0) + (1-p_0)(1-\beta_0)e^{-t^2/2^{25}} + \beta_0 e^{-3t^2/2^{28}}}
$$

With $p_0 = 0.5$, "When the initial proportion of Byzantine validators is at least 0.2421, their proportion can eventually increase up to more than 1/3 of validators on both branches" ([DSN 2024](https://arxiv.org/html/2404.16363v2)).

**Worked example.** $\beta_0 = 0.2421$ at $t = 4{,}685$: Byzantine stake is $0.2421 \times e^{-0.2453} \approx 0.1894$, honest-active is $0.5 \times 0.7579 \approx 0.3790$, and the honest absentees have just been ejected. Share $= 0.1894 / (0.3790 + 0.1894) \approx 0.333$. Above one third, they can block finality on either branch or combine it with other attacks that assume a one-third adversary. This example depends on ejection removing the honest absentees at once; with the exit queue they stay counted for longer, which the paper does not model.

### Attack 4: Probabilistic Bouncing

The bouncing attack needs the adversary to keep flipping the justified checkpoint. With the 2019 mitigation it can only continue in an epoch where a Byzantine validator proposes in one of the first $j$ slots, so the chance of keeping it going for $k$ epochs is $(1 - (1-\beta_0)^j)^k$, a formula the DSN paper takes from Neu, Tas and Tse. The window where it works is $\frac{2 - 3\beta_0}{3(1-\beta_0)} < p_0 < \frac{2}{3(1-\beta_0)}$ ([DSN 2024](https://arxiv.org/html/2404.16363v2)).

**Worked example.** $\beta_0 = 1/3$, $j = 8$: one epoch survives with probability $1 - (2/3)^8 \approx 0.961$. Over 7,000 epochs: $0.961^{7000} \approx e^{-279} \approx 10^{-121}$, matching the paper's $1.01 \times 10^{-121}$. The authors conclude the attack only "slightly" aggravates things and is "highly improbable to be a real threat" ([ethresear.ch summary](https://ethresear.ch/t/inactivity-leak-unveiled/19774)).

One caveat this note adds: the $j$-slot rule is `SAFE_SLOTS_TO_UPDATE_JUSTIFIED`, which the 2023 fork-choice fixes removed ([fork choice disclosure](https://notes.ethereum.org/@djrtwo/2023-fork-choice-reorg-disclosure)). The sources read here do not redo the probability for today's fork choice. The reorg side of today's fork choice is in [[Proposer Boost and Reorg Attacks]].

### After the Partition Heals

- **No automatic winner.** Clients refuse to revert finalized checkpoints, so nodes on each side stay on their own chain. The FFG paper's rule is to "favor whatever finalized checkpoint it saw first" ([Casper FFG §4.2](https://arxiv.org/pdf/1710.09437v1)); eth2book accepts that "the beacon chain could permanently split into two independent chains" and says it "formally prioritises availability over consistency" ([eth2book](https://eth2book.info/latest/part2/incentives/inactivity/)).
- **Social recovery.** ethereum.org describes "double finality" as "a permanent schism" and says "the only option is to fall back on a social recovery" ([ethereum.org](https://ethereum.org/developers/docs/consensus-mechanisms/pos/attack-and-defense/)). New nodes then need a trusted checkpoint to know which side to follow ([[Weak Subjectivity and Checkpoint Sync]]).
- **Slashing afterwards.** In Attack 1 the double votes become provable once both branches' attestations meet, but a slashing only takes effect on a chain that includes the evidence, and it does not undo either finalization.

## ***Where It Is Now***
---
*As of Dec 19, 2026: the leak's design and the DSN numbers still stand; the main changes are parameter rescaling for faster slots and formal proofs about when the leak runs.*

- **No protocol change for partition safety.** The DSN paper proposes no mitigation; it says the findings "underscore the critical role of penalty mechanisms in BFT analysis" ([DSN 2024](https://arxiv.org/html/2404.16363v2)). No EIP read for this note targets the partition case.
- **EIP-8198 keeps the clock in wall time.** The draft (created Mar 17, 2026, for 10-second slots at Heze, fork epoch TBD) multiplies the effective inactivity penalty quotient by $36/25$ and scales per-epoch rewards and churn by $5/6$ ([EIP-8198](https://eips.ethereum.org/EIPS/eip-8198)). Check: epochs become 320 s instead of 384 s, and the exponent $t^2 \cdot \tfrac{25}{36} / 2^{25}$ with $t = \tau/320$ equals $(\tau/384)^2 / 2^{25}$, so balances decay the same in wall-clock time $\tau$. The 4,685-epoch figure becomes about $4{,}685 \times 1.2 \approx 5{,}622$ shorter epochs, still about 20.8 days (this note's arithmetic). Core developers moved EIP-8198 out of Hegotá (Declined for Inclusion) on Nov 12, 2026, so no fork currently schedules it. See [[Quick Slots and Slot Deadlines]].
- **Max effective balance 2048 ETH.** Since Pectra (May 2025) large validators can hold up to 2048 ETH ([Electra spec](https://ethereum.github.io/consensus-specs/electra/beacon-chain/)). They don't hit the 16 ETH ejection point within the leak window, so for them the 50/50 time is the pure-decay 4,823 epochs, slightly later than 4,685 (this note's arithmetic, not a published result).
- **Formal proofs.** EthLib, a Lean library of "Formally verified Ethereum primitives" under the ethereum GitHub organization, merged a proof on Nov 11, 2026 that "the inactivity leak lasts until the finalized epoch rises"; "that finalization ends it is not proved" yet ([EthLib #2035](https://github.com/ethereum/EthLib/pull/2035)).
- **Future consensus keeps the split.** Zanolini argues for a dynamically available "heartbeat" chain ([[Decoupled Consensus and Heartbeat Committees]]) from a ~256-validator committee plus a trailing finality gadget, with the leak as the fallback that "gradually penalizes inactive validators, reducing their effective stake" ([ethresear.ch, Mar 17, 2026](https://ethresear.ch/t/why-ethereum-needs-a-dynamically-available-protocol/24418)). Majorum (Jan 2026) is an ebb-and-flow protocol where "a finalized prefix should remain forever safe" ([arXiv 2601.03862](https://arxiv.org/html/2601.03862v1)); the 2025 SoK on speedy finality says 3SF "achieves the same safety and liveness guarantees as Gasper" ([arXiv 2512.20715](https://arxiv.org/html/2512.20715v2)). None of these pages addresses the leak-under-partition case directly. See [[One-Round BFT Finality]].
- **Who could split the network.** A July 2026 article counts about 31.6% of consensus nodes in the US and Lighthouse at about 53.7% of nodes, and frames regional outages, de-peering and BGP problems as finality risks; it stresses that "Node counts are not the same as stake weight" ([Crypto Daily, Jul 11, 2026](https://cryptodaily.co.uk/2026/07/ethereums-us-node-concentration-finality-risk)). Its only data source is Ethernodes, so treat the figures as rough.

## ***Trade-offs & Open Problems***
---
*The leak is a dial between recovering from mass outages and surviving long partitions, and every setting is wrong for one of them.*

- **Faster leak, shorter safety clock.** Raising the penalty rate restores finality sooner after an outage and breaks partition safety sooner. The 2020 to 2022 changes moved the dial toward liveness.
- **Is three weeks long enough?** Buterin's 2018 view is that long 50/50 splits are unlikely; the DSN paper shows a one-third adversary that can reach both sides shrinks three weeks to about two days. How likely a partition is that the adversary straddles is not quantified anywhere this note found.
- **Exit queue versus the model.** The paper treats ejection as instant. Under the current rate-limited exit queue, uneven splits take longer to break and the over-one-third attack's jump is smoothed; nobody has redone the analysis with the queue (this note's reading). EIP-8061, due January 26, 2027, removes the cap on exits and lets about five times as much stake out per epoch at today's total, which moves reality closer to the paper's instant ejection (also this note's reading; [EIP-8061](https://eips.ethereum.org/EIPS/eip-8061)).
- **Detecting a partition.** A client can't tell "they're offline" from "we're cut off". A rule such as "stop finalizing on a leak-only supermajority" would sacrifice the recovery the leak exists for. The 2018 thread suggested a hard-coded waiting period or a hard fork instead ([ethresear.ch](https://ethresear.ch/t/explaining-the-liveness-guarantee/4228)).
- **Accountability for leak-driven finality.** Accountable safety covers a fixed set; there is no slashing rule that blames a validator for finalizing on a branch whose other side was drained. Making the leak itself accountable is open ([[Accountability and BFT Forensics]]).
- **Bouncing under today's fork choice.** The probabilistic bouncing analysis assumes a rule the spec no longer has; its odds under unrealized justification are not worked out in the sources read (see [[Reorg-Resilient Fork Choice#Does Today's Filter Close Bouncing?|Reorg-Resilient Fork Choice]]).

## ***Resources***
---
*Start with the DSN paper and its ethresear.ch summary; the FFG paper and eth2book give the design intent; the rest are background and current status.*

**Papers**
- [Byzantine Attacks Exploiting Penalties in Ethereum PoS](https://arxiv.org/html/2404.16363v2) (Pavloff, Amoussou-Guenou, Tucci-Piergiovanni, DSN 2024) and its [ethresear.ch summary](https://ethresear.ch/t/inactivity-leak-unveiled/19774) (Jun 10, 2024).
- [Casper the Friendly Finality Gadget](https://arxiv.org/pdf/1710.09437v1) (Buterin and Griffith, 2017), §4.2 Catastrophic Crashes.
- [Ebb-and-Flow Protocols: A Resolution of the Availability-Finality Dilemma](https://arxiv.org/abs/2009.04987v2) (Neu, Tas, Tse, 2020).
- [Resource Pools and the CAP Theorem](https://arxiv.org/abs/2006.10698) (Lewis-Pye and Roughgarden, 2020).
- [Majorum: Ebb-and-Flow Consensus with Dynamic Quorums](https://arxiv.org/html/2601.03862v1) (D'Amato et al., Jan 2026) and [SoK: Speedy Secure Finality](https://arxiv.org/html/2512.20715v2).

**Specs and explainers**
- [Upgrading Ethereum: Inactivity](https://eth2book.info/latest/part2/incentives/inactivity/) and [predicates](https://eth2book.info/altair/part3/helper/predicates/) (Ben Edgington).
- [Electra beacon chain spec](https://ethereum.github.io/consensus-specs/electra/beacon-chain/) (ejection, exit churn).
- [PoS attack and defense](https://ethereum.org/developers/docs/consensus-mechanisms/pos/attack-and-defense/) (ethereum.org, updated Nov 10, 2026).
- [EIP-8198: Quick Slots](https://eips.ethereum.org/EIPS/eip-8198).

**Discussion**
- [Explaining the liveness guarantee](https://ethresear.ch/t/explaining-the-liveness-guarantee/4228) (2018 to 2020 thread, Buterin's replies).
- [Analysis of bouncing attack on FFG](https://ethresear.ch/t/analysis-of-bouncing-attack-on-ffg/6113) and [Prevention of bouncing attack on FFG](https://ethresear.ch/t/prevention-of-bouncing-attack-on-ffg/6114) (Nakamura, 2019).
- [Fork Choice Bugfix Disclosure](https://notes.ethereum.org/@djrtwo/2023-fork-choice-reorg-disclosure) (2023).
- [Why Ethereum Needs a Dynamically Available Protocol](https://ethresear.ch/t/why-ethereum-needs-a-dynamically-available-protocol/24418) (Zanolini, Mar 2026).
- [EthLib #2035](https://github.com/ethereum/EthLib/pull/2035) (Lean proof about leak persistence, Nov 2026).

## ***Related Notes***
---
*The consensus being attacked, the operational side of long non-finality, and the theory of partitions and accountability.*

- [[Proof-of-Stake Consensus]] — Gasper, slashing and the inactivity leak as a liveness mechanism.
- [[Liquid Staking and Stake Concentration]] — which pools could put a third of stake offline together, and the exit queue ejected validators join.
- [[Non-Finality Resilience Testing]] — the leak's arithmetic and what weeks of non-finality do to clients.
- [[Accountability and BFT Forensics]] — accountable safety and why it assumes a fixed validator set.
- [[CAP and PACELC]] — the general trade-off this is the blockchain version of.
- [[Ebb-and-Flow Protocols and Dynamic Availability]] — the availability-finality dilemma, Gasper's balancing attack and the Goldfish-to-Majorum line of fixes.
- [[Weighted and Dynamic Quorums]] — the leak as a dynamic quorum that shrinks the absent side.
- [[Proposer Boost and Reorg Attacks]] — today's fork choice and the reorg attacks next to bouncing.
- [[Fast Confirmation Rules]] — confirmations short of finality, which partitions also break.
- [[One-Round BFT Finality]] — faster finality designs that inherit the same dilemma.
- [[Quick Slots and Slot Deadlines]] — EIP-8198 and how it rescales the leak.
- [[Weak Subjectivity and Checkpoint Sync]] — (planned) how nodes pick a side after double finality.
- [[Reconfiguration]] — validator-set change, the root of why accountability fails here.
- [[Succinct Light Clients]] — clients that trust finality and would follow either branch.
- [[Reorg-Resilient Fork Choice]] — the bouncing attack, the removed safe-slots window and unrealized justification in detail.
- [[Validator Reward Design and Anti-Correlation Penalties]] — EIP-7716's scaled penalties, meant for outages too small to trigger the leak.
- [[Incentive Attacks on Ethereum Consensus]] — the sub-1/3 attacks that cost honest validators rewards before any leak starts.
- [[Bribery and Commitment Attacks on Consensus]] — what paying a third of stake to abstain would cost before the leak starts.
