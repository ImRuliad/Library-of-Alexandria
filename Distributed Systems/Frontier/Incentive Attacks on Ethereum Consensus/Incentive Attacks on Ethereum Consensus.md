---
aliases:
  - Staircase Attack
  - Staircase Attack-II
  - BunnyFinder
  - Pyrrhic Victory Attack
  - Discouragement Attacks
  - Griefing Factor
tags:
  - distributed-systems
  - frontier
  - consensus
  - blockchain
  - ethereum
  - proof-of-stake
  - incentives
  - fork-choice
  - security
status: complete
sources:
  - https://www.usenix.org/conference/usenixsecurity24/presentation/zhang-mingfei
  - https://eprint.iacr.org/2023/1622.pdf
  - https://ethresear.ch/t/staircase-attack-ii-in-ethereum-pos/22099
  - https://ethresear.ch/t/liveness-attack-in-ethereum-pos-protocol-using-randao-manipulation/22241
  - https://www.ndss-symposium.org/wp-content/uploads/2026-s281-paper.pdf
  - https://ethresear.ch/t/voting-delay-attack-punishing-honest-validators-in-pos/15421
  - https://arxiv.org/pdf/2102.02247
  - https://eips.ethereum.org/assets/eip-2982/ef-Discouragement-Attacks.pdf
  - https://ethresear.ch/t/addressing-systemic-risks-discouragement-attacks-against-centralized-validator-sets/19067
  - https://eips.ethereum.org/EIPS/eip-7716
  - https://ethereum.github.io/consensus-specs/specs/altair/beacon-chain/
  - https://ethereum.github.io/consensus-specs/specs/deneb/beacon-chain/
  - https://ethereum.github.io/consensus-specs/specs/electra/beacon-chain/
  - https://www.github.com/ethereum/consensus-specs/blob/dev/specs/phase0/fork-choice.md
  - https://eth2book.info/latest/part3/forkchoice/phase0/
  - https://newreleases.io/project/github/OffchainLabs/prysm/release/v4.0.6
  - https://eprint.iacr.org/2025/097.pdf
  - https://etherworld.co/ethereum-protocol-update-acdc-189/
created: 2026-12-20
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#How Ethereum Pays Attesters|How Ethereum Pays Attesters]]
    - [[#Griefing Factors and Discouragement|Griefing Factors and Discouragement]]
    - [[#The Lever: Withholding and Release Timing|The Lever: Withholding and Release Timing]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Baseline: Just Stop Attesting|The Baseline: Just Stop Attesting]]
    - [[#The Staircase Attack|The Staircase Attack]]
    - [[#Staircase Attack-II|Staircase Attack-II]]
    - [[#Selfish Mining Against Honest Reorgs|Selfish Mining Against Honest Reorgs]]
    - [[#The Pyrrhic Victory Attack|The Pyrrhic Victory Attack]]
    - [[#RANDAO Manipulation as a Liveness Attack|RANDAO Manipulation as a Liveness Attack]]
    - [[#How BunnyFinder Searches for Them|How BunnyFinder Searches for Them]]
    - [[#What Deneb and Electra Changed|What Deneb and Electra Changed]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Most attacks on Ethereum's fork choice are judged by whether they reorg blocks. A second family barely touches the head: it makes honest validators vote for the wrong checkpoint, or for nothing that counts, so they lose rewards or pay penalties while the attacker loses less. None of it is slashable, several attacks still work in late 2026, and the defences so far are fork-choice tweaks rather than a fix.*

- **The goal is the paycheck, not the block.** An *incentive attack* lowers honest validators' rewards, or turns them into penalties, using only withholding and release timing. If honest stakers earn less than they should, some leave, and the attacker's share of stake and rewards grows. Buterin named this a *discouragement attack* in 2018 ([ef-Discouragement-Attacks](https://eips.ethereum.org/assets/eip-2982/ef-Discouragement-Attacks.pdf)).
- **Staircase (USENIX Security 2024).** Withheld attestations and a withheld last block of an epoch move the justified checkpoint *after* honest validators have voted, so the fork choice prunes the branch they voted on and their target votes earn penalties. At $f \ge 8N/27 \approx 29.6\%$ of stake, honest validators' expected attestation income goes to zero or below, every epoch ([Zhang, Li, Duan](https://eprint.iacr.org/2023/1622.pdf)). The authors report that a fork-choice change effective with Deneb (March 2024) reduced its success rate but did not fully prevent it.
- **Staircase-II (Apr 2025).** A Byzantine first-slot proposer delays its block by 4 s so honest targets split between two checkpoints and neither reaches 2/3. With about 33% of stake it penalizes all honest validators for the attacked epochs; it can be launched with probability 1/9 ([ethresear.ch](https://ethresear.ch/t/staircase-attack-ii-in-ethereum-pos/22099)). Reported, acknowledged, not addressed ([BunnyFinder](https://www.ndss-symposium.org/wp-content/uploads/2026-s281-paper.pdf)).
- **BunnyFinder (NDSS 2026).** A failure-injection framework that ran 9,354 attack instances on real Prysm and Teku testnets, flagged 3,121 as incentive flaws, reproduced five known attacks and found three new ones: a selfish-mining strategy it says is profitable from 13.4% stake (fixed in Prysm v4.0.6), staircase-II and the *pyrrhic victory* attack, where the attacker loses 5.1% of its rewards to cost honest validators 19.9% ([NDSS 2026](https://www.ndss-symposium.org/wp-content/uploads/2026-s281-paper.pdf)).
- **Where it is now (Dec 20, 2026).** Two of the three new attacks are still listed as not addressed. The structural fixes on the table are a reorg-resilient fork choice such as Available Attestation ([[Reorg-Resilient Fork Choice]]), reward rules that penalize correlated misses rather than wrong targets ([EIP-7716](https://eips.ethereum.org/EIPS/eip-7716), still Draft and declined for the Hegotá fork; see [[Validator Reward Design and Anti-Correlation Penalties]]), and the move to single-slot or few-slot finality that removes epoch-long voting windows ([[One-Round BFT Finality]]).

## ***The Problem***

---

*Ethereum pays validators for voting correctly and fines them for voting wrongly or late. "Correct" is judged against a chain that an attacker can reshape after the vote, so an honest validator can do everything right and still be fined.*

- **Rewards depend on what happens later.** An attestation's source and target votes are checked against the chain that eventually includes it. If the attacker releases withheld votes that move the justified checkpoint, honest votes cast a few slots earlier now point at a pruned branch and miss the target flag. Missing target is penalized; missing head is not ([Altair spec](https://ethereum.github.io/consensus-specs/specs/altair/beacon-chain/)).
- **Rewards depend on everyone else.** Each validator's reward for a flag scales with the fraction of stake that also earned it. An attacker that simply stops voting shrinks everyone's pay ([Altair spec](https://ethereum.github.io/consensus-specs/specs/altair/beacon-chain/)).
- **Nothing here is slashable.** Withholding and late release are not protocol violations, so [[Accountability and BFT Forensics|accountable safety]] has nothing to point at. The same is true of the reorg attacks in [[Proposer Boost and Reorg Attacks]].
- **The stake threshold is below 1/3.** Safety and liveness proofs for [[Proof-of-Stake Consensus|Gasper]] assume an adversary under 1/3. Incentive attacks start well below that: 29.6% for staircase, 13.4% claimed for selfish mining, 30% for the 2020 sub-1/3 finality-delay attack ([Neuder et al.](https://arxiv.org/pdf/2102.02247)).
- **Small losses compound.** Validators are businesses with thin margins. A persistent 20% cut in income for honest operators and a smaller cut for the attacker shifts the stake distribution over months, which is exactly what discouragement aims for ([ef-Discouragement-Attacks](https://eips.ethereum.org/assets/eip-2982/ef-Discouragement-Attacks.pdf)).

## ***Foundations***

---

*Three ideas carry the rest: how attesters are paid flag by flag, how to measure what an attack costs each side, and why the attacker's one tool, choosing when to release a message, is enough.*

### How Ethereum Pays Attesters

Since Altair (2021) every attestation can earn three *participation flags*. Each flag has a weight out of 64; the remaining weight goes to sync committees and proposers ([Altair spec](https://ethereum.github.io/consensus-specs/specs/altair/beacon-chain/)).

| Flag | Weight | Condition (Altair) | Penalty if missed |
|---|---|---|---|
| Timely source | 14/64 | Correct source, included within $\sqrt{32} \approx 5$ slots | Yes, same weight |
| Timely target | 26/64 | Correct target, included within 32 slots (Deneb removed this limit) | Yes, same weight |
| Timely head | 14/64 | Correct head, included in the next slot | No |
| Sync committee | 2/64 | Sync committee duty | (separate) |
| Proposer | 8/64 | Paid to the block's proposer for included votes | (separate) |

The reward for a flag is

$$
\text{reward}_i = \text{base}_i \cdot \frac{w}{64} \cdot \frac{\text{participating balance with that flag}}{\text{total active balance}}
$$

**In plain English:** you get your flag's slice of your base reward, multiplied by the share of all stake that also earned the flag. Miss source or target and you pay the flag's slice as a penalty instead. No rewards are paid during an [[Inactivity Leak Attacks and Partition Safety|inactivity leak]] ([Altair spec](https://ethereum.github.io/consensus-specs/specs/altair/beacon-chain/)).

**Worked example.** A validator with base reward 64 units does everything right while 90% of stake also does. It earns $64 \cdot \frac{54}{64} \cdot 0.9 = 48.6$ units. If its target vote is discarded because the branch it voted on was pruned, it loses the 26-unit target reward (scaled to 23.4) *and* pays a 26-unit penalty. That swing of about 49 units from one pruned vote is why the staircase papers count rewards as $W_r = 54$ and penalties as $W_p = 40$ ([Zhang, Li, Duan](https://eprint.iacr.org/2023/1622.pdf)).

### Griefing Factors and Discouragement

Buterin's December 2018 paper sets the vocabulary ([ef-Discouragement-Attacks](https://eips.ethereum.org/assets/eip-2982/ef-Discouragement-Attacks.pdf)):

- **Discouragement attack.** Act maliciously, at some cost to yourself, to reduce other validators' revenue so they quit. Fewer validators means more reward per remaining validator, and a smaller honest set is cheaper to attack later.
- **Griefing factor.** A mechanism has griefing factor $G$ if an attacker can spend 1 unit of its own money to destroy $G$ units of others'.

$$
G = \frac{\text{loss imposed on others}}{\text{loss borne by the attacker}}
$$

- **Why participation-scaled rewards.** If rewards were a fixed pot, an attacker censoring others would have infinite $G$ (it loses nothing, they lose everything). Scaling each reward by the participation fraction bounds it: Buterin finds a 50% attacker censoring others has $G$ of about 2 to 3, and a minority attacker about 1 for small attacks and about 1/2 for large ones. That is the design reason behind the formula above.
- **Defences the paper lists.** Collective penalties, a minority soft fork to remove a detected attacker, limits on exit rates during an attack, and avoiding reward curves that pay more as validators leave. It concludes that these attacks are among the hardest to defend against and that none of the mitigations is perfect.

An attack is worth running when $G$ is high, or when the attacker gains in absolute terms (it is paid more than its fair share while honest validators are paid less). [BunnyFinder](https://www.ndss-symposium.org/wp-content/uploads/2026-s281-paper.pdf) sorts outcomes into four classes on that basis: I, both sides rewarded but honest below fair share; II, both penalized; III, attacker rewarded and honest penalized; IV, attacker penalized and honest rewarded below fair share.

### The Lever: Withholding and Release Timing

Every attack below uses the same two moves, both legal:

- **Withhold.** Do not broadcast a block or attestation you created. It stays valid and can be released later.
- **Release on purpose.** Choose the moment, so that some honest nodes see it before a deadline and others after, or so that it lands after honest validators have voted.

Two protocol facts make this powerful:

- **Late votes still count.** An attestation can be included well after its slot (until the end of the next epoch since Deneb), and it then counts towards justification ([Deneb spec](https://ethereum.github.io/consensus-specs/specs/deneb/beacon-chain/)).
- **Justification drives the fork choice.** The fork choice starts from the latest justified checkpoint and filters out branches that do not agree with it ([fork-choice spec](https://www.github.com/ethereum/consensus-specs/blob/dev/specs/phase0/fork-choice.md)). So a release that justifies a checkpoint can prune the branch honest validators were voting on. This is the filter-side attack surface described in [[Reorg-Resilient Fork Choice]].

## ***How We Got Here***

---

*The worry is as old as the beacon chain design; the concrete attacks arrived once researchers modelled Gasper's justification rules closely, and automation took over in 2025 to 2026.*

```mermaid
timeline
    title Incentive attacks on Ethereum consensus
    2018 : Discouragement attacks and griefing factors (Buterin)
    2020 : Sub-1/3 reorg and finality-delay attacks (Neuder et al.)
    2021 : Altair participation flags
    2023 : Voting delay attack thread (Apr)
         : Staircase reported to the EF (Apr)
         : Prysm v4.0.6 fixes a sandwich attack on honest reorgs
    2024 : Deneb, EIP-7045 (Mar)
         : Staircase at USENIX Security
         : Discouragement against a concentrated actor proposed (Mar)
         : EIP-7716 anti-correlation penalties drafted (May)
    2025 : Staircase-II (Apr) and RANDAO liveness attack (Apr)
         : Electra, cross-committee aggregates
    2026 : BunnyFinder at NDSS
```

- **2018.** Buterin's *Discouragement Attacks* (Dec 16) defines griefing factors and argues for participation-scaled rewards ([PDF](https://eips.ethereum.org/assets/eip-2982/ef-Discouragement-Attacks.pdf)).
- **2020.** Neuder, Moroz, Rao and Parkes show a 30% staker can delay finality by withholding the epoch-boundary block and its attestations, about once an hour, at a cost the authors put at 100 to 1,200 USD of forgone rewards per delay at 2020 prices (WINE 2020 workshop; [arXiv 2102.02247](https://arxiv.org/pdf/2102.02247)).
- **2021.** Altair replaces phase-0 rewards with the participation flags above ([Altair spec](https://ethereum.github.io/consensus-specs/specs/altair/beacon-chain/)).
- **2023.** In April, mart1i1n posts a *voting delay attack* that releases a withheld justifying block mid-epoch so honest target votes are penalized, and proposes that mismatched source or target votes should not be penalized at all; potuz replies that the withholding variant was already described and patched in the 2023 fork-choice disclosure ([ethresear.ch](https://ethresear.ch/t/voting-delay-attack-punishing-honest-validators-in-pos/15421)). The same month, Zhang, Li and Duan report the staircase attack to the Ethereum Foundation ([ePrint 2023/1622](https://eprint.iacr.org/2023/1622.pdf)). The Capella-era fork-choice update adds the rule that keeps a branch viable if its voting source is at most two epochs old ([eth2book](https://eth2book.info/latest/part3/forkchoice/phase0/)). Prysm v4.0.6 lists a fix for a "sandwich attack" on honest reorgs ([changelog](https://newreleases.io/project/github/OffchainLabs/prysm/release/v4.0.6)).
- **2024.** Deneb ships in March with EIP-7045, which widens attestation inclusion to two epochs and pays the target flag at any inclusion delay ([Deneb spec](https://ethereum.github.io/consensus-specs/specs/deneb/beacon-chain/)). Staircase appears at [USENIX Security 2024](https://www.usenix.org/conference/usenixsecurity24/presentation/zhang-mingfei). themandalore proposes running a discouragement attack *on purpose* against a dominant staking pool ([ethresear.ch](https://ethresear.ch/t/addressing-systemic-risks-discouragement-attacks-against-centralized-validator-sets/19067)). EIP-7716 is drafted on May 25 ([EIP-7716](https://eips.ethereum.org/EIPS/eip-7716)).
- **2025.** Staircase-II (Apr 7) and a RANDAO-based liveness attack (Apr 30) appear on ethresear.ch, both from mart1i1n ([staircase-II](https://ethresear.ch/t/staircase-attack-ii-in-ethereum-pos/22099); [RANDAO](https://ethresear.ch/t/liveness-attack-in-ethereum-pos-protocol-using-randao-manipulation/22241)). The same group's Available Attestation fork choice is accepted at USENIX Security 2025 ([ePrint 2025/097](https://eprint.iacr.org/2025/097.pdf)). Electra changes attestations to aggregate across committees, capping a block at 8 of them ([Electra spec](https://ethereum.github.io/consensus-specs/specs/electra/beacon-chain/)).
- **2026.** BunnyFinder (Li, Zhang, Lu, Xu, Yan, Duan) appears at NDSS in February ([NDSS 2026](https://www.ndss-symposium.org/wp-content/uploads/2026-s281-paper.pdf)).

## ***How It Works***

---

*Each attack is a recipe of what to withhold, when to release it and which honest votes it turns into penalties. The worked numbers show where each stake threshold comes from.*

### The Baseline: Just Stop Attesting

The crudest attack is the first variant of BunnyFinder's pyrrhic victory: every attacker validator stops broadcasting attestations ([NDSS 2026](https://www.ndss-symposium.org/wp-content/uploads/2026-s281-paper.pdf)). With attacker stake $\beta$ and all honest validators voting correctly, the reward formula gives (my calculation from the [Altair spec](https://ethereum.github.io/consensus-specs/specs/altair/beacon-chain/), attestation flags only):

$$
\frac{\text{honest income}}{\text{fair share}} = 1 - \beta,
\qquad
\frac{\text{attacker loss}}{\text{fair share}} = \frac{54 + 40}{54} \approx 1.74,
\qquad
G = \frac{(1-\beta)\,\beta \cdot 54}{\beta \cdot 94} = \frac{54(1-\beta)}{94}
$$

**In plain English:** honest validators keep the fraction of stake that still votes; the attacker forfeits its 54 units of reward and pays 40 units of source and target penalties. Each unit the attacker burns costs honest validators well under one unit.

**Worked example.** $\beta = 1/3$: honest validators get 67% of fair share, the attacker ends at about $-74\%$ (a 174% swing), and $G \approx 0.38$. BunnyFinder measured about 67% and about 180% for this variant and classed it as ineffective, which matches. Every smarter attack below is an attempt to raise $G$ above this baseline, ideally so the attacker loses nothing.

### The Staircase Attack

Zhang, Li and Duan, *Max Attestation Matters: Making Honest Parties Lose Their Incentives in Ethereum PoS*, USENIX Security 2024 ([paper](https://eprint.iacr.org/2023/1622.pdf); [USENIX](https://www.usenix.org/conference/usenixsecurity24/presentation/zhang-mingfei)).

**Warm-up, one validator.** A Byzantine first-slot proposer of an epoch withholds its block and releases it at the end of the slot. Honest attesters in that slot already voted with the old target and are penalized: an expected $(N-f)/32$ penalized validators, or about $(N-f)/40$ when the release has to beat honest reorgs.

**The full attack.**

1. Byzantine validators withhold all their attestations for the epoch.
2. The last Byzantine proposer of the epoch packs those attestations into its block and withholds the block.
3. Honest validators keep voting. Without the attacker's votes they cannot justify the epoch on their branch.
4. In the middle of the next epoch, the attacker releases the block. Its branch now carries more than $2N/3$ for the new target, the latest justified checkpoint moves, and the fork choice prunes the branch honest validators voted on. Their target votes in that window are discarded and penalized.
5. The last Byzantine proposer of that epoch does the same again, so the losses step down epoch after epoch: the staircase.

The paper splits honest votes into $A_1$ (cast before release, now penalized) and $A_2$ (cast after, rewarded at a participation rate $R \approx 2/3$). Using $W_r = 54$ and $W_p = 40$, so $W_r \le \frac{27}{20}W_p$, its Theorem 1 gives honest validators' expected attestation income per epoch as

$$
I_{\text{hon}} = \frac{\left(\frac{4}{15}N - \frac{9}{10}f\right) W_p\, I_{\text{base}}}{N - f},
\qquad
I_{\text{hon}} \le 0 \iff f \ge \frac{8}{27}N \approx 29.6\%\,N
$$

**In plain English:** once the attacker holds about 29.6% of stake, the penalties on honest votes cast before each release cancel all the rewards on votes cast after it.

**Worked example.** Take $N = 27$ equal validators and $f = 8$ attackers. Then $\frac{4}{15} \cdot 27 = 7.2$ and $\frac{9}{10} \cdot 8 = 7.2$, so $I_{\text{hon}} = 0$: the 19 honest validators work every epoch for nothing, while the attackers avoid penalties but earn about a third less than their fair share. With 9 attackers, $7.2 - 8.1 < 0$ and honest validators lose money. In the paper's own runs (1,000 validators, 225 epochs) $f = 296$ drove honest loss to 100% of fair share and $f = 333$ to about 120%.

**Why the release works every epoch.** A Byzantine proposer lands in the epoch's final slots often enough: the paper's Lemma 1 puts the condition at 98.84% for its setting. For today's parameters it models a modified attack at $f = 0.33N$ that continues only when a Byzantine proposer falls in the last four slots, $1 - (0.67)^4 \approx 80.25\%$, and computes honest income at about 28.9% of fair share in the long run.

**A size condition.** Lemma 3 needs the blocks to be able to carry enough withheld attestations. With 900,000 validators and `MAX_ATTESTATIONS` = 128 the paper says the condition fails, so the attack as specified worked only below 16,384 validators unless the attestation limit were raised (to 2,048) or committees cut (from 64 to 4). The paper suggests studying a sweet spot for `MAX_ATTESTATIONS`. See [[#What Deneb and Electra Changed]] for why this has moved since.

**Mitigation.** The authors describe a fork-choice change: a branch is not pruned if its justified epoch is within two epochs of the current one, which they say took effect with Deneb in March 2024. It lowers the success probability but does not stop an attacker that delays its votes longer. Their other proposals: relax pruning so the honest branch stays in the tree, and lower penalties relative to rewards. The spec's version of the rule is `voting_source.epoch + 2 >= current_epoch` in `filter_block_tree` ([fork-choice spec](https://www.github.com/ethereum/consensus-specs/blob/dev/specs/phase0/fork-choice.md)); eth2book places it in the Capella-era update, consensus-specs PR #3290 ([eth2book](https://eth2book.info/latest/part3/forkchoice/phase0/)), and the paper credits Deneb. Those two dates do not agree, and neither source reconciles them.

### Staircase Attack-II

Posted by mart1i1n on April 7, 2025, and written up as a new BunnyFinder finding ([thread](https://ethresear.ch/t/staircase-attack-ii-in-ethereum-pos/22099); [NDSS 2026](https://www.ndss-symposium.org/wp-content/uploads/2026-s281-paper.pdf)).

```mermaid
sequenceDiagram
    participant A as Attacker (about 1/3)
    participant H as Honest validators
    Note over A,H: Epoch 0, slot 0 (attacker proposes)
    A->>A: Build b0, hold it 4 s
    H->>H: Slot-0 committee votes target = b (previous epoch's block)
    A-->>H: Release b0 late
    H->>H: Slots 1-31 vote target = b0
    A->>A: Withhold all own attestations, pack them in b31, hold b31
    Note over H: Honest targets split, neither side reaches 2/3
    Note over A,H: Epoch 1, slot 32 (attacker proposes again)
    A->>A: Delay b32 by 4 s, withhold attestations again
    Note over H: Epoch 1 cannot be justified either
    Note over A,H: Epoch 2
    A-->>H: Release b31 with withheld attestations
    Note over H: b0 justified, b31's branch becomes canonical, honest votes on the other branch are discarded
```

**The arithmetic.** In mart1i1n's worked example honest stake is 67%. If the slot-0 block arrives on time, honest votes alone justify the epoch. If it is 4 s late, the slot-0 committee's honest votes point at the old target and only slots 1 to 31 point at the new one:

$$
0.67 \times \frac{31}{32} \approx 0.649 < \frac{2}{3}
$$

so justification waits for the attacker's withheld votes, and the attacker decides which branch gets them.

**Cost and reach.** It needs Byzantine first-slot proposers in two consecutive epochs, probability 1/9 at a third of stake, so it cannot run every epoch; when it runs at 33.3%, "all honest validators" are penalized for the attacked epochs. BunnyFinder's measured rewards: honest $-48.1$ (default strategy) and $-56.1$ (after reinforcement-learning tuning), attacker $-34.7$ and $-28.9$. Tuning raised attack success from 35.0% to 97.0%.

**Evidence and dispute.** potuz challenged the post in the thread: how an unattested slot-0 block becomes canonical, whether the attacker needs more than 33%, and whether a full slot-0 committee could justify anything at all. mart1i1n answered that slots 1 to 31 suffice, then on May 21, 2025 reported a 256-validator local testnet with 85 attacker validators (about 33%), the honest-reorg mechanism disabled and an 8 s delay, in which honest votes split and neither side reached 2/3 ([thread](https://ethresear.ch/t/staircase-attack-ii-in-ethereum-pos/22099)). The honest-reorg feature being off in that run matters, since honest proposers may reorg a late first-slot block (see the next attack and the RANDAO thread).

**Status.** Reported, acknowledged, not addressed ([NDSS 2026](https://www.ndss-symposium.org/wp-content/uploads/2026-s281-paper.pdf)). BunnyFinder also hit a synchronization deadlock in Prysm while running this attack (acknowledged, not addressed).

### Selfish Mining Against Honest Reorgs

BunnyFinder's first new attack turns Ethereum's honest-reorg feature ([[Proposer Boost and Reorg Attacks]]) against honest proposers ([NDSS 2026](https://www.ndss-symposium.org/wp-content/uploads/2026-s281-paper.pdf)):

| Slot | Proposer | What happens |
|---|---|---|
| 0 | Honest | $b_0$; honest attesters vote for it |
| 1 | Attacker | $b_1$ broadcast 4 s late; honest attesters vote $b_0$, attacker attesters vote $b_1$ |
| 2 | Honest | $b_2$ built on $b_0$, trying to honest-reorg the late $b_1$; honest attesters vote $b_2$, attacker attesters still vote $b_1$ |
| 3 | Attacker | $b_3$ built on $b_1$, not on the fork-choice head $b_2$; with proposer boost its branch wins and $b_2$ is orphaned |

The attacker loses nothing it owned and orphans an honest block, taking its rewards and transactions. The paper calls it profitable "by controlling only 13.4% stake", deriving $\beta > 2/15$ from

$$
\frac{2\beta}{32} + \frac{0.4n}{32} > \frac{2(n-\beta)}{32}
$$

**A caution on that number.** As written, with $\beta$ as a fraction of $n = 1$, this inequality solves to $\beta > 0.4$, not $2/15$ (and $2/15$ is 13.3%, not 13.4%). The paper does not explain the gap, so treat 13.4% as the paper's reported result rather than something the printed derivation shows. My check, not the authors'.

**Fix.** Found on Prysm 4.0.5; the paper says Prysm v4.0.6 fixed it with a `REORG_PARENT_WEIGHT_THRESHOLD` check, and the v4.0.6 changelog lists a fix for a "sandwich attack" on honest reorgs ([changelog](https://newreleases.io/project/github/OffchainLabs/prysm/release/v4.0.6)). In the spec, an honest proposer reorgs a late head only if the head has under 20% of a committee's weight and its parent over 160% (`REORG_PARENT_WEIGHT_THRESHOLD` = 160), and never on the first slot of an epoch ([fork-choice spec](https://www.github.com/ethereum/consensus-specs/blob/dev/specs/phase0/fork-choice.md)). The parent-strength check means attacker votes held on $b_1$ keep $b_0$ from looking strong enough to reorg around.

### The Pyrrhic Victory Attack

The third new BunnyFinder attack accepts losses to inflict bigger ones ([NDSS 2026](https://www.ndss-symposium.org/wp-content/uploads/2026-s281-paper.pdf)):

- **Variant 1, withhold attestations.** The basic version is [[#The Baseline: Just Stop Attesting|the baseline above]] and is ineffective. Tuned instances do better: the best has the attacker lose 5.1% of its rewards while honest validators lose 19.9%, a ratio of about 4 between the two percentage losses (my arithmetic; the paper gives no stake fraction, so this is not a griefing factor in Buterin's absolute sense). Optimization raised the share of effective instances from 60.78% to 70.78% over 2,010 new instances.
- **Variant 2, wrong checkpoints.** Attacker attestations are withheld for slots 1 to 31; the slot-31 block is delayed, and the slot-32 block is built on it and delayed too, so honest attestations in slot 32 carry wrong source and target and are penalized. Both sides lose (class II).
- **Stake.** The paper does not state the stake fraction for either variant.
- **Status.** Reported, acknowledged in meetings, not addressed.

Why build an attack that costs the attacker? Because discouragement pays later: if honest operators leave, the remaining set earns more per validator ([ef-Discouragement-Attacks](https://eips.ethereum.org/assets/eip-2982/ef-Discouragement-Attacks.pdf)).

### RANDAO Manipulation as a Liveness Attack

Linked from the staircase-II thread, mart1i1n's April 30, 2025 post combines the staircase release with RANDAO's last-revealer choice ([thread](https://ethresear.ch/t/liveness-attack-in-ethereum-pos-protocol-using-randao-manipulation/22241); RANDAO itself is explained in [[Verifiable Delay Functions and Randomness Beacons]]):

1. **Epoch 1.** The Byzantine first-slot proposer delays $b_1$ by 8 s so honest attesters in that first slot miss it, and the attacker builds a private chain on $b_1$ that would justify epoch 1 once released.
2. **Epoch 2.** Same delay, so the public chain cannot justify epoch 2. On the private chain, the attacker picks which of its blocks to include so that the RANDAO mix at the end of epoch 2 makes it the first-slot proposer of epoch 4; the post counts $\lfloor 2^{32/3} \rfloor$ possible mixes and puts that success at 1/3.
3. **Epoch 3.** It releases the private chain at the start of the last slot. The public chain's justified checkpoint is still epoch 0; the private chain's is epoch 1, so `filter_block_tree` prunes the public chain and only attacker blocks remain canonical.
4. **Repeat.** Epochs 4 and 5 reuse the RANDAO set in epochs 2 and 3, and the cycle continues.

With one third of stake, the attacker would decide which transactions reach the canonical chain. potuz replied (May 31, 2025) that an honest proposer can reorg a late first-slot block; mart1i1n revised the attack to a 4 s delay with first-slot attestations broadcast immediately, which the author says prevents the honest reorg. The author says the attack "can be fully prevented" by Available Attestation ([thread](https://ethresear.ch/t/liveness-attack-in-ethereum-pos-protocol-using-randao-manipulation/22241)). This is a censorship and liveness attack more than an incentive one, but it uses the same pruning lever, and honest validators' votes on the pruned chain are lost with it. No source read reports a test or a client response.

### How BunnyFinder Searches for Them

*BunnyFinder: Finding Incentive Flaws for Ethereum Consensus* treats incentive attacks the way fuzzers treat bugs ([NDSS 2026](https://www.ndss-symposium.org/wp-content/uploads/2026-s281-paper.pdf)):

```mermaid
flowchart LR
    G["Strategy Generator<br/>delays in 4 s units,<br/>rewrite parent, head,<br/>source, target"] --> E["Strategy Executor<br/>JSON strategy injected into<br/>Prysm and Teku on a testnet"]
    E --> S["State Analyzer<br/>honest and Byzantine payoffs,<br/>Byzantine Advantage = R_B - R_h"]
    S --> O["Strategy Optimizer<br/>PPO with LSTM tunes<br/>delays and targets"]
    O --> G
```

- **Search space.** Change message *order* (delays) and *content* (a block's parent, an attestation's head, source and target). Heuristics: delays in whole 4-second units, never release early.
- **Execution.** Real clients with injection points, slot time cut from 12 s to 3 s so an instance runs in 4.8 minutes instead of 19, on up to three 16-vCPU AWS machines.
- **Results.** 12,896 theoretical instances, 9,354 generated, 3,121 flagged as incentive flaws (2,586 class I, 466 class II, 2 class III, 67 class IV). Five known attacks reproduced (ex-ante reorg, sandwich reorg, unrealized justification, justification withholding, staircase), three new ones, two implementation flaws (the Prysm deadlock and an incorrect reorg log message, the latter fixed).
- **Limits.** Optimization still needs expert input, equal validator weights are assumed, and the paper is internally inconsistent in places: about 120 vs 145 hours of experiments, 32.9% vs 33.4% flaw rate (3,121/9,354 is 33.4%), and the selfish-mining derivation above.

This is the incentive-level counterpart of [[Differential Testing of Consensus Clients]] and [[Deterministic Simulation Testing]]: run the real clients under an adversarial schedule and check an oracle, here a payoff rule rather than a state root.

### What Deneb and Electra Changed

| Change | What it did | Effect on these attacks |
|---|---|---|
| Two-epoch voting source rule (spec `filter_block_tree`) | A branch stays viable if its voting source is at most 2 epochs old | Staircase authors: lowers success, does not prevent it |
| EIP-7045, Deneb (Mar 2024) | Attestations includable through the end of the next epoch; target flag paid at any inclusion delay | Honest late votes still earn target credit. It also lets withheld votes released up to about two epochs later still count and be paid (my reading; staircase-II's release two epochs later fits inside it) |
| EIP-7549, Electra (2025) | One attestation aggregates across committees; `MAX_ATTESTATIONS_ELECTRA` = 8 | Changes the block-capacity condition in the staircase paper's Lemma 3, which was written for 128 per-committee aggregates; no source read re-analyses staircase under it |

Sources: [Deneb spec](https://ethereum.github.io/consensus-specs/specs/deneb/beacon-chain/); [Electra spec](https://ethereum.github.io/consensus-specs/specs/electra/beacon-chain/); [fork-choice spec](https://www.github.com/ethereum/consensus-specs/blob/dev/specs/phase0/fork-choice.md); [staircase paper](https://eprint.iacr.org/2023/1622.pdf).

## ***Where It Is Now***

---

*As of December 20, 2026: the attacks are published and acknowledged, two of the three newest are unaddressed, and the structural answers are proposals, not deployed changes.*

| Attack | Stake | Status (as of the source) |
|---|---|---|
| Staircase | 29.6% (every epoch); 33% variant at about 80% per epoch | Mitigated, not prevented, per its authors |
| Staircase-II | About 33%, launch odds 1/9 | Acknowledged, not addressed |
| Selfish mining vs honest reorgs | 13.4% claimed | Fixed in Prysm v4.0.6 |
| Pyrrhic victory | Not stated | Acknowledged, not addressed |
| RANDAO liveness | 1/3 | Discussed in thread; author points to Available Attestation |
| Withholding attestations (baseline) | Any | Inherent; griefing factor below 1 |

Sources: [NDSS 2026](https://www.ndss-symposium.org/wp-content/uploads/2026-s281-paper.pdf); [staircase paper](https://eprint.iacr.org/2023/1622.pdf); [RANDAO thread](https://ethresear.ch/t/liveness-attack-in-ethereum-pos-protocol-using-randao-manipulation/22241).

- **Fork-choice fixes.** The authors behind staircase and BunnyFinder proposed Available Attestation (USENIX Security 2025), which they say prevents these reorgs ([ePrint 2025/097](https://eprint.iacr.org/2025/097.pdf)). No source read shows it scheduled for mainnet; the wider set of reorg-resilience proposals and their status is in [[Reorg-Resilient Fork Choice]].
- **Reward fixes.** EIP-7716 (dapplion, Wahrstätter, Buterin, Kyne) is still Draft, and core developers declined it for Hegotá on October 15, 2026 ([EtherWorld, ACDC #189](https://etherworld.co/ethereum-protocol-update-acdc-189/)); [[Validator Reward Design and Anti-Correlation Penalties]] has the formula, costs and history. It scales the penalty for validators that missed both source and target in a slot by how far that slot's offline stake exceeds a moving average, up to 256x, and never penalizes head votes or timely-source-wrong-target votes, so its authors argue that view-splitting and timing games do not trigger the scaled penalty. Penalties are burned rather than paid to online validators because redistribution would reward whoever knocks competitors offline ([EIP-7716](https://eips.ethereum.org/EIPS/eip-7716)).
- **Discouragement as policy.** The 2024 proposal to exclude a dominant pool's attestations from aggregates shows the lever can be pointed at anyone. aelowsson computed griefing factors of about 12.5 for attestations (about 12.2 with the Altair weights, by my calculation, because that sum counts the source vote at 26 parts instead of 14) and 14 for sync committee exclusion, far above the baseline above, because excluded validators also pay source and target penalties ([ethresear.ch](https://ethresear.ch/t/addressing-systemic-risks-discouragement-attacks-against-centralized-validator-sets/19067)).
- **The longer path.** Epoch-long voting windows are what give these attacks room. Single-slot and few-slot finality, [[Decoupled Consensus and Heartbeat Committees|decoupled heartbeat committees]] and [[Orbit and Validator Set Rotation|rotating validator subsets]] change who votes and when, and each will need its own incentive analysis.

## ***Trade-offs & Open Problems***

---

*Every fix trades one form of harm for another: fewer penalties make lazy validators cheaper, stricter pruning makes reorgs easier, and rewards that depend on others will always be griefable.*

- **Penalize wrong targets or not.** The 2023 voting-delay thread and the staircase paper both suggest smaller or no penalties for mismatched source or target ([voting delay](https://ethresear.ch/t/voting-delay-attack-punishing-honest-validators-in-pos/15421); [staircase](https://eprint.iacr.org/2023/1622.pdf)). That removes the attacker's lever but also the main reason a lazy or misconfigured validator cares about voting correctly. EIP-7716 takes a middle path by penalizing only *correlated, fully missed* votes harder.
- **Pruning vs reorg resilience.** Keeping more branches viable protects honest votes from being discarded but gives the fork choice more branches to pick from, which is the bouncing-attack surface ([[Reorg-Resilient Fork Choice]]).
- **Honest reorgs are double-edged.** They curb timing games ([[Proposer Boost and Reorg Attacks]]) and stop a late first-slot block, but BunnyFinder's selfish mining shows they create a new branch point an attacker can steer. Every threshold (20%, 160%, no reorgs at epoch boundaries) is a patch with its own analysis.
- **Participation-scaled rewards are griefable by design.** Buterin chose them to *bound* the griefing factor, not remove it. Any reward that depends on others' behaviour can be lowered by others' misbehaviour ([ef-Discouragement-Attacks](https://eips.ethereum.org/assets/eip-2982/ef-Discouragement-Attacks.pdf)).
- **Search is ahead of proof.** BunnyFinder finds attacks by running them; nobody has a proof that Gasper's incentives are attack-free below some stake threshold, and the open thresholds in this note (13.4%, 29.6%, 33%) each come from one paper's model.
- **Unverified numbers.** The selfish-mining derivation does not reproduce its threshold; staircase-II's testnet run disabled honest reorgs; the RANDAO attack has no reported test; staircase's block-capacity condition predates Electra. Each is worth re-checking before it is cited as settled.
- **Who measures it on mainnet?** No source read reports detecting any of these attacks in the wild. Distinguishing a staircase release from ordinary network delay would need per-validator inclusion statistics of the kind the 2024 concentrated-actor thread proposed to monitor.

## ***Resources***

---

*Start with Buterin's paper for the economics, the staircase paper for the first concrete attack, and BunnyFinder for the current catalogue. The ethresear.ch threads show how client developers pushed back.*

**Papers**
- [Discouragement Attacks](https://eips.ethereum.org/assets/eip-2982/ef-Discouragement-Attacks.pdf), Vitalik Buterin, Dec 2018.
- [Low-cost attacks on Ethereum 2.0 by sub-1/3 stakeholders](https://arxiv.org/pdf/2102.02247), Neuder, Moroz, Rao, Parkes, 2020.
- [Max Attestation Matters: Making Honest Parties Lose Their Incentives in Ethereum PoS](https://eprint.iacr.org/2023/1622.pdf), Zhang, Li, Duan, [USENIX Security 2024](https://www.usenix.org/conference/usenixsecurity24/presentation/zhang-mingfei).
- [BunnyFinder: Finding Incentive Flaws for Ethereum Consensus](https://www.ndss-symposium.org/wp-content/uploads/2026-s281-paper.pdf), Li, Zhang, Lu, Xu, Yan, Duan, NDSS 2026.
- [Available Attestation](https://eprint.iacr.org/2025/097.pdf), Zhang, Li, Lu, Duan, 2025.

**Threads**
- [Voting Delay Attack: Punishing Honest Validators in PoS](https://ethresear.ch/t/voting-delay-attack-punishing-honest-validators-in-pos/15421), Apr to Jul 2023.
- [Staircase Attack-II in Ethereum PoS](https://ethresear.ch/t/staircase-attack-ii-in-ethereum-pos/22099), Apr to May 2025.
- [Liveness attack in Ethereum PoS protocol using RANDAO manipulation](https://ethresear.ch/t/liveness-attack-in-ethereum-pos-protocol-using-randao-manipulation/22241), Apr to Jun 2025.
- [Addressing systemic risks: discouragement attacks against centralized validator sets](https://ethresear.ch/t/addressing-systemic-risks-discouragement-attacks-against-centralized-validator-sets/19067), Mar 2024.

**Specs and EIPs**
- [Altair beacon chain](https://ethereum.github.io/consensus-specs/specs/altair/beacon-chain/) (participation flags and weights), [Deneb](https://ethereum.github.io/consensus-specs/specs/deneb/beacon-chain/) (EIP-7045), [Electra](https://ethereum.github.io/consensus-specs/specs/electra/beacon-chain/) (EIP-7549).
- [Fork choice](https://www.github.com/ethereum/consensus-specs/blob/dev/specs/phase0/fork-choice.md) and [eth2book's annotated fork choice](https://eth2book.info/latest/part3/forkchoice/phase0/).
- [EIP-7716: Anti-correlation attestation penalties](https://eips.ethereum.org/EIPS/eip-7716).
- [Prysm v4.0.6 changelog](https://newreleases.io/project/github/OffchainLabs/prysm/release/v4.0.6).

## ***Related Notes***

---

*The reorg attacks these grew out of, the fork-choice rules they exploit, and the protocols that might retire them.*

- [[Reorg-Resilient Fork Choice]] — the filter side these attacks use, bouncing, unrealized justification and Available Attestation.
- [[Proposer Boost and Reorg Attacks]] — ex-ante and ex-post reorgs, proposer boost and honest reorgs of late blocks.
- [[Inactivity Leak Attacks and Partition Safety]] — what happens to rewards and stake when finality stalls for long.
- [[Verifiable Delay Functions and Randomness Beacons]] — RANDAO and its last-revealer bias.
- [[Proof-of-Stake Consensus]] — Gasper, LMD-GHOST and Casper FFG.
- [[Accountability and BFT Forensics]] — why withholding is never slashable.
- [[Validator Reward Design and Anti-Correlation Penalties]] — why the reward rules look the way they do, and the 2026 attempts to change them.
- [[Differential Testing of Consensus Clients]] and [[Deterministic Simulation Testing]] — testing real clients under adversarial schedules.
- [[One-Round BFT Finality]] and [[Decoupled Consensus and Heartbeat Committees]] — designs that shrink the epoch-long window.
- [[Orbit and Validator Set Rotation]] — rotating who votes, which changes who can be griefed.
- [[Secret Leader Election]] — hiding proposers, which would make "Byzantine proposer in the last slot" harder to plan around.
- [[Restaking and Shared Security]] — when validator income also secures other systems, griefing it has wider reach.
- [[Bribery and Commitment Attacks on Consensus]] — changing what rational validators want to do, instead of making honest ones lose.
- [[Rational Fault Tolerance]] — protocol designs that assume validators follow the money.
