---
aliases:
  - Anti-Correlation Penalties
  - Correlated Attestation Penalties
  - EIP-7716
  - EIP-8363
  - Tapered Issuance Burn
tags:
  - distributed-systems
  - frontier
  - consensus
  - blockchain
  - ethereum
  - proof-of-stake
  - incentives
  - mechanism-design
  - correlated-failures
status: complete
sources:
  - https://ethereum.github.io/consensus-specs/specs/altair/beacon-chain/
  - https://ethereum.github.io/consensus-specs/specs/deneb/beacon-chain/
  - https://ethereum.github.io/consensus-specs/specs/gloas/beacon-chain
  - https://eth2book.info/latest/part2/incentives/rewards/
  - https://eth2book.info/latest/part2/incentives/penalties
  - https://eips.ethereum.org/assets/eip-2982/ef-Discouragement-Attacks.pdf
  - https://ethresear.ch/t/supporting-decentralized-staking-through-more-anti-correlation-incentives/19116
  - https://ethresear.ch/t/analysis-on-correlated-attestation-penalties/19244
  - https://ethresear.ch/t/a-concrete-proposal-for-correlated-attester-penalties/19341
  - https://ethresear.ch/t/diseconomies-of-scale-anti-correlation-penalties-eip-7716/20114
  - https://eips.ethereum.org/EIPS/eip-7716
  - https://github.com/ethereum/EIPs/pull/11962
  - https://github.com/ethereum/consensus-specs/pull/5452
  - https://github.com/OisinKyne/7716
  - https://ethresear.ch/t/properties-of-issuance-level-consensus-incentives-and-variability-across-potential-reward-curves/18448
  - https://ethresear.ch/t/faq-ethereum-issuance-reduction/19675
  - https://ethresear.ch/t/practical-endgame-on-issuance-policy/20747
  - https://ethresear.ch/t/properties-of-issuance-offsets-and-increased-penalties-under-low-zero-negative-issuance-policies/25292
  - https://eips.ethereum.org/EIPS/eip-8363
  - https://ethereum-magicians.org/t/eip-8363-tapered-issuance-burn/29263/271
  - https://defiprime.com/ethereum-tapered-issuance-burn-eip-8363
  - https://www.theblock.co/news/ecosystems/2026-10-01-ethereum-staking-reward-burn-proposal-eip-8363-pulled-hegota-upgrade-417419
  - https://www.tokenpost.com/news/technology/46021
  - https://blog.ethereum.org/en/2026/09/07/protocol-hegota-eips
  - https://ethlabs.org/writings/hegota-view.html
  - https://etherworld.co/ethereum-protocol-update-acdc-184/
  - https://etherworld.co/ethereum-protocol-update-acdc-189/
  - https://www.blockdaemon.com/blog/q3-2026-staking-report-ethereum-solana
  - https://ethresear.ch/t/timing-the-head-in-ethereum-pos/25766
  - https://ethresear.ch/t/voting-delay-attack-punishing-honest-validators-in-pos/15421
  - https://ethresear.ch/t/addressing-systemic-risks-discouragement-attacks-against-centralized-validator-sets/19067
  - https://arxiv.org/pdf/2407.19479
  - https://raw.githubusercontent.com/solana-foundation/solana-improvement-documents/main/proposals/0326-alpenglow.md
  - https://docs.cosmos.network/sdk/latest/modules/slashing/README.md
created: 2026-12-25
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Micro and Macro Incentives|Micro and Macro Incentives]]
    - [[#The Base Reward and the Square Root|The Base Reward and the Square Root]]
    - [[#Where the 64 Parts Go|Where the 64 Parts Go]]
    - [[#Correlated Failure as a Price|Correlated Failure as a Price]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#What Each Vote Is Worth|What Each Vote Is Worth]]
    - [[#Why Rewards Scale With Participation and Penalties Do Not|Why Rewards Scale With Participation and Penalties Do Not]]
    - [[#Paying the Proposer to Include Votes|Paying the Proposer to Include Votes]]
    - [[#EIP-7716: The First Design and Why It Did Nothing|EIP-7716: The First Design and Why It Did Nothing]]
    - [[#EIP-7716: The 2026 Design|EIP-7716: The 2026 Design]]
    - [[#What a Correlated Outage Would Cost|What a Correlated Outage Would Cost]]
    - [[#Head Votes and Wrong Targets|Head Votes and Wrong Targets]]
    - [[#EIP-8363: Changing the Total Without Changing the Duties|EIP-8363: Changing the Total Without Changing the Duties]]
    - [[#Other Chains, Other Choices|Other Chains, Other Choices]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*A proof-of-stake protocol runs on two dials: how much it pays in total, and how it splits that pay across duties. Ethereum has barely touched either since 2021. In 2026 two proposals tried, one making validators that fail together pay more, one burning rewards as stake grows, and neither made it into Hegotá, the fork planned after Glamsterdam.*

- **Today's rule is flat.** Each epoch a validator can earn 54/64 of its *base reward* for a correct, on-time vote, and loses 40/64 if it misses. The penalty is the same whether it fails alone or with a third of the network ([Altair spec](https://ethereum.github.io/consensus-specs/specs/altair/beacon-chain/)). Staying online about 43% of the time is enough to break even ([eth2book](https://eth2book.info/latest/part2/incentives/penalties)).
- **That flatness favors big, uniform operators.** Running everything on one client in one cloud is cheap, and the protocol doesn't charge for the shared risk. *Anti-correlation penalties* would.
- **EIP-7716's first design did nothing.** A 2026 re-analysis found that its counter gave every outage the same tiny extra penalty, whatever its size or length. The rewritten version multiplies the missed-target penalty by up to 256 when many validators go offline together: a day-long outage of 10% of stake would cost about 21 times today's price ([EIP-7716](https://eips.ethereum.org/EIPS/eip-7716)). My own simulation of the formula reproduces that figure.
- **EIP-8363 goes after the total.** It leaves duties and penalties alone and burns a share of everyone's ideal reward, reaching 100% at 60.25 million ETH staked ([EIP-8363](https://eips.ethereum.org/EIPS/eip-8363)).
- **Where it is now (Dec 25, 2026).** EIP-8363 was withdrawn from the Hegotá fork on October 1 and moved to its own process ([Ethereum Magicians](https://ethereum-magicians.org/t/eip-8363-tapered-issuance-burn/29263/271)). EIP-7716 was declined for Hegotá on October 15 ([EtherWorld](https://etherworld.co/ethereum-protocol-update-acdc-189/)). Both are still Draft, and mainnet still uses the 2021 weights.

## ***The Problem***

---

*Slashing deals with provable cheating. Everything else a validator should do, such as voting on time, on the right chain, on independent infrastructure, has to be bought with rewards and penalties that anyone can try to game.*

[[Proof-of-Stake Consensus]] covers how votes finalize blocks and how double-signing is slashed. Most of what a validator does wrong is not slashable: it is late, offline or badly connected. The reward rules handle that, and they have to satisfy several goals that pull against each other:

| Goal | What it asks of the rules | What it conflicts with |
|---|---|---|
| Vote correctly and quickly | Pay by correctness and by inclusion delay | An attacker can make honest votes late or wrong ([[Incentive Attacks on Ethereum Consensus]]) |
| Don't make attacks on rivals profitable | Your loss should hurt me too | Rewards that depend on others can always be lowered by others |
| Keep small validators viable | Low variance, forgiving penalties | Forgiving penalties are also cheap for careless large operators |
| Discourage shared failure | Charge more when many fail at once | Bystanders who fail at the same moment pay too |
| Don't overpay for security | Issue less as stake grows | Small rewards make MEV the main income and weaken every rule above |

The correlated-failure row is the one distributed-systems engineers will recognize. The BFT bound of one third assumes independent faults ([[Byzantine Fault Tolerance]]). Real validators share clients, clouds and operators, so faults arrive in clumps, the same problem that [[Zonal Isolation and Cell-Based Architecture]] solves by design inside one company. An open protocol can't assign validators to zones. It can only make clumping expensive.

## ***Foundations***

---

*Four ideas carry the rest: splitting per-duty incentives from the total payout, the square-root curve that sets the total, the 64-part split, and why a failure's price can depend on how many others failed.*

### Micro and Macro Incentives

Researchers separate two questions ([Elowsson, June 2026](https://ethresear.ch/t/properties-of-issuance-offsets-and-increased-penalties-under-low-zero-negative-issuance-policies/25292)):

- **Micro incentives:** what do you gain by doing this duty rather than skipping it? This is the *spread* $r + p$ between the reward $r$ for doing it and the penalty $p$ for missing it.
- **Macro incentives:** what do you earn overall for staking at all? This decides how much ETH gets staked.

A rule can move one without the other. Paying $(+14, -14)$ and paying $(0, -28)$ give the same spread of 28, so the same reason to show up, but the second pays nothing for staking. That is the idea behind every "lower issuance, same security" proposal, and the catch is that shifting from reward to penalty changes who can hurt whom.

### The Base Reward and the Square Root

Everything is priced in *base rewards*. For total active stake $D$ and `BASE_REWARD_FACTOR` $F = 64$ ([Altair spec](https://ethereum.github.io/consensus-specs/specs/altair/beacon-chain/)):

$$
b = \frac{10^9 \cdot 64}{\sqrt{D_{\text{gwei}}}} \;\text{gwei per staked ETH per epoch},
\qquad
\text{yield} \propto \frac{1}{\sqrt{D}},
\qquad
\text{total issuance} \propto \sqrt{D}
$$

**In plain English:** when more people stake, each earns less, but the total paid out still rises, only slowly.

**Worked example.** At $D = 40$ million ETH, $\sqrt{4 \times 10^{16}} = 2 \times 10^8$, so $b = 320$ gwei per ETH and a 32 ETH validator has a base reward of 10,240 gwei per epoch. Over a year of about 82,180 epochs that is a maximum of about 2.63% (my calculation; [EIP-8363](https://eips.ethereum.org/EIPS/eip-8363) quotes 2.62% and about 1,054,000 ETH a year).

The exponent matters for attacks. Write the yield as $D^{-p}$. Buterin's 2018 paper calls $p = 0$ a fixed interest rate and $p = 1$ a fixed pot shared by everyone, and picks $p = 1/2$ as the compromise ([Discouragement Attacks](https://eips.ethereum.org/assets/eip-2982/ef-Discouragement-Attacks.pdf)). The larger $p$ is, the more each remaining validator gains when others leave, so the larger the prize for driving them out.

**Worked example.** Suppose attacks push out 20% of stake, from 40 to 32 million ETH. With $p = 1/2$ the survivors' yield rises by $1/\sqrt{0.8} - 1 \approx 12\%$. With a fixed pot it rises by $1/0.8 - 1 = 25\%$. In Buterin's simple three-validator example small attacks stop paying only when $p \le 1/2$; Elowsson argues that once the attacker's own stake is accounted for, the danger line is $p > 1$ ([Elowsson, Jan 2024](https://ethresear.ch/t/properties-of-issuance-level-consensus-incentives-and-variability-across-potential-reward-curves/18448)).

### Where the 64 Parts Go

Altair (2021) split each base reward into 64 parts. [[Incentive Attacks on Ethereum Consensus#How Ethereum Pays Attesters|Incentive Attacks]] lists the conditions for each flag; the split itself is:

```mermaid
pie showData
    title Base reward split (parts of 64)
    "Target vote" : 26
    "Source vote" : 14
    "Head vote" : 14
    "Block proposer" : 8
    "Sync committee" : 2
```

The target vote gets the most because it is the one that finalizes the chain. The proposer's 8 parts come out as an extra 1/7 on top of every reward it helps someone else earn, which is the same thing as 1/8 of the total ($8/56 = 1/7$) ([eth2book](https://eth2book.info/latest/part2/incentives/rewards/)).

### Correlated Failure as a Price

Ethereum already charges for correlation in one place. A slashed validator's second penalty is proportional to three times the stake slashed around the same time, so a lone mistake is cheap and a third of the network equivocating together loses everything ([[Proof-of-Stake Consensus#Slashing: Turning Evidence Into Punishment|slashing]]). Anti-correlation penalties apply the same shape to ordinary downtime.

The appeal is that the protocol doesn't need to know who anyone is. It can't tell that 20,000 validators belong to one exchange, but it can see that they all went missing in the same slot. An operator can hide its identity more easily than it can hide shared failures.

The other mechanism that reacts to mass outages, the [[Inactivity Leak Attacks and Partition Safety|inactivity leak]], only starts when more than a third of stake is missing and finality stops. Between 1% and 33% offline, which is where one operator, one client or one cloud region lands, today's rules see nothing special.

## ***How We Got Here***

---

*The reward split was settled in 2021. The two open debates, correlation and total issuance, both took shape in early 2024, went quiet, and came back together in mid-2026.*

```mermaid
timeline
    title Validator reward design on Ethereum
    2018 : Discouragement Attacks paper, participation-scaled rewards
    2021 : Altair, 64-part split and participation flags
    2023 : Voting-delay thread asks to stop penalizing wrong targets (Apr)
    2024 : Reward-curve analysis (Elowsson, Jan)
         : Anti-correlation incentives proposed (Buterin, Mar)
         : EIP-7045 pays the target flag at any inclusion delay (Mar)
         : EIP-7716 drafted (May)
    2025 : Prysm outage after Fusaka, about 30% offline at peak (Dec 4)
    2026 : EIP-7716 rewritten (Jul to Sep)
         : EIP-8363 tapered burn published (Aug 4)
         : EIP-8363 withdrawn from Hegota (Oct 1)
         : EIP-7716 declined for Hegota (Oct 15)
         : Issuance roundtable at Devcon (Nov 4)
```

- **2018.** Buterin works out why each reward should shrink when others are missing, which is still the rule today ([Discouragement Attacks](https://eips.ethereum.org/assets/eip-2982/ef-Discouragement-Attacks.pdf)).
- **2021.** Altair introduces the current weights. It kept the expected reward the same but raised its variance, because more of it now comes from rare proposer and sync-committee duties ([eth2book](https://eth2book.info/latest/part2/incentives/rewards/)).
- **March to July 2024.** Buterin shows that validators in the same cluster miss votes together far more often than chance predicts, and suggests scaling the penalty by recent misses with a cap of 4 ([Mar 26](https://ethresear.ch/t/supporting-decentralized-staking-through-more-anti-correlation-incentives/19116)). Toni Wahrstätter replays about 9.3 billion attestations and finds that large entities such as Lido, Coinbase and Kiln would have paid more, and solo stakers and Rocket Pool operators less ([Apr 9](https://ethresear.ch/t/analysis-on-correlated-attestation-penalties/19244)). Buterin's counter-based formula follows ([Apr 19](https://ethresear.ch/t/a-concrete-proposal-for-correlated-attester-penalties/19341)) and becomes EIP-7716 on May 25. Commenters already thought a cap of 4 was too low to change anyone's behavior. The EIP later went Stagnant.
- **October 2024.** Elowsson proposes capping issuance at 0.5% of supply a year ([Practical endgame](https://ethresear.ch/t/practical-endgame-on-issuance-policy/20747)).
- **July to September 2026.** Oisín Kyne shows that the drafted mechanism has almost no effect, and replaces it ([thread](https://ethresear.ch/t/supporting-decentralized-staking-through-more-anti-correlation-incentives/19116/18); [EIPs PR #11962](https://github.com/ethereum/EIPs/pull/11962)).
- **August 4, 2026.** Six authors, including Justin Drake and dapplion, publish the Tapered Issuance Burn two days before the deadline for Hegotá proposals ([defiprime](https://defiprime.com/ethereum-tapered-issuance-burn-eip-8363)).

## ***How It Works***

---

*First what the current rules pay and why they are shaped that way, then the two proposed changes with the arithmetic behind each.*

### What Each Vote Is Worth

Per epoch, in units of the validator's base reward, assuming everyone else votes correctly ([eth2book](https://eth2book.info/latest/part2/incentives/penalties)):

| Outcome | Included next slot | Within 5 slots | Later (target still counts) | Never |
|---|---|---|---|---|
| Source, target and head right | +0.844 | +0.625 | +0.188 | −0.625 |
| Source and target right | +0.625 | +0.625 | +0.188 | −0.625 |
| Only source right | −0.188 | −0.188 | −0.625 | −0.625 |

"Later" was capped at 32 slots until Deneb (March 2024) removed the delay limit on the target flag ([Deneb spec](https://ethereum.github.io/consensus-specs/specs/deneb/beacon-chain/)).

**Worked example.** Using the 10,240 gwei base reward from above, a perfect epoch pays 8,640 gwei and a missed one costs 6,400. A validator online a fraction $u$ of the time earns $0.844u - 0.625(1-u)$, which crosses zero at $u = 0.625/1.469 \approx 42.5\%$. One day offline takes roughly one day online to win back.

That is lenient on purpose: it keeps home stakers from being ruined by a power cut. Buterin argued in 2024 that with participation near 99% the protocol was more lenient than it needed to be, and that at least doubling the penalty "seems completely fair" ([thread](https://ethresear.ch/t/properties-of-issuance-level-consensus-incentives-and-variability-across-potential-reward-curves/18448)).

### Why Rewards Scale With Participation and Penalties Do Not

Every flag reward is multiplied by the share of stake that also earned that flag. The reason is attacks between validators. If pay didn't depend on others, a majority that censored a minority would lose nothing, and could gain once the victims left. With scaling, hurting others lowers your own pay, so the *griefing factor* (damage done per unit spent) is bounded: about 2 to 3 for an attacker with half the stake, and between about 1/2 and 1 for a minority ([Discouragement Attacks](https://eips.ethereum.org/assets/eip-2982/ef-Discouragement-Attacks.pdf); [[Incentive Attacks on Ethereum Consensus#Griefing Factors and Discouragement|griefing factors]]).

A side effect is that a 10% drop in participation cuts total attestation issuance by about 19%, since fewer validators earn and each earns less ([eth2book](https://eth2book.info/latest/part2/incentives/rewards/)).

Penalties don't scale at all. A missed vote costs 40/64 of a base reward whatever everyone else did. That is the gap EIP-7716 targets.

### Paying the Proposer to Include Votes

A vote earns nothing until some proposer puts it in a block. The proposer gets 1/7 of whatever rewards it unlocks, so dropping votes costs it money, just much less than it costs the voter:

$$
G_{\text{exclude vote}} = \frac{(14 + 26 + 14) + (14 + 26)}{54/7} \approx 12.2
\qquad
G_{\text{exclude sync vote}} = \frac{2 + 2}{2/7} = 14
$$

**In plain English:** for each unit a proposer gives up by leaving a vote out, the voter loses about 12: its reward plus its penalty. This is my calculation from the [Altair weights](https://ethereum.github.io/consensus-specs/specs/altair/beacon-chain/). Elowsson gives 14 for sync votes too, and about 12.5 for attestations from a sum that counts the source vote at 26 parts ([thread](https://ethresear.ch/t/addressing-systemic-risks-discouragement-attacks-against-centralized-validator-sets/19067)).

The number looks alarming, but an attestation left out by one proposer can be picked up by the next, so an attacker needs to control many proposers in a row. A sync-committee vote has no second chance, which makes it the weaker spot.

The head vote is the other soft spot, because it only pays if included in the very next slot. One proposer therefore controls it alone. Sarenche and co-authors show how that becomes a threat: the next proposer announces that it will drop any head vote that doesn't support its reorg, and payoff-maximizing voters comply. In their model a single proposer can orphan the previous block this way. Their fix, *DAG votes*, has the next slot's whole committee attest to which votes were on time, so no single proposer decides ([Commitment Attacks](https://arxiv.org/pdf/2407.19479)). [[Bribery and Commitment Attacks on Consensus]] works through the payoffs and the fix, and [[Proposer Boost and Reorg Attacks]] covers the reorgs themselves.

### EIP-7716: The First Design and Why It Did Nothing

Buterin's 2024 formula kept a running counter so that the *average* penalty would match today's ([Apr 2024](https://ethresear.ch/t/a-concrete-proposal-for-correlated-attester-penalties/19341)). In each slot:

$$
\text{factor} = \min\!\left(\frac{4096 \cdot \text{missing balance in slot}}{N \cdot \text{total balance}},\; 4\right),
\qquad
N \leftarrow \max(1,\; N + \text{factor}) - 1
$$

When factors run above 1, the counter $N$ grows until they come back to 1. That self-correction is the flaw. The counter has to climb by a fixed amount for a given change in participation, and the sum of the excess factors is exactly that climb.

**Worked example** (my arithmetic, following [Kyne's argument](https://github.com/OisinKyne/7716)). A slot holds 1/32 of the stake, so if a fraction $m$ is missing, the counter settles at $N = 4096\,m/32 = 128m$. An outage that takes an extra 10% offline moves $N$ up by 12.8. So the excess factors over the *whole outage* add up to 12.8 slots' worth, and since each validator votes in one slot of 32, it pays $12.8/32 = 0.4$ extra missed votes in total. Over a day-long outage of 225 epochs that is an increase of about 0.2%. Raising the cap from 4 to 400 would only squeeze the same 12.8 into fewer slots.

Kyne's figures agree: in a 10% outage lasting a day, a validator loses about \$6.17 under the drafted rule, the same as if it had failed alone ([July 2026](https://ethresear.ch/t/supporting-decentralized-staking-through-more-anti-correlation-incentives/19116/18)). The general lesson is that a controller built to hold the average steady will cancel the very signal it was meant to send.

### EIP-7716: The 2026 Design

The rewrite drops the balancing counter and compares each slot with a slow moving average ([EIP-7716](https://eips.ethereum.org/EIPS/eip-7716)):

1. **Who counts as offline.** Validators assigned to slot $s$ that earned *neither* the source nor the target flag. Someone who voted on the wrong target isn't offline.
2. **Excess.** The slot's offline balance $B_s$ minus the moving average $S$, or zero if negative.
3. **Factor.** With $D/32$ the stake assigned to one slot:

$$
f_s = \min\!\left(1 + \left\lfloor \frac{765 \cdot \max(B_s - S,\, 0)}{D/32} \right\rfloor,\; 256\right)
$$

4. **Penalty.** Multiply only the missed-target penalty, and only for offline validators: $f_s \cdot \frac{26}{64} \cdot \text{base reward}$. Source penalties, all rewards and the inactivity leak stay as they are.
5. **Update.** $S \leftarrow S + (B_s - S)/2^{16}$, a half-life of about 6.3 days.

**In plain English:** the protocol remembers how many validators are normally missing. If a slot is worse than normal, everyone missing from it pays more, in proportion to how much worse. The slope is chosen so the multiplier hits its ceiling exactly when a third of stake is missing ($765 = 3 \times 255$).

```mermaid
xychart-beta
    title "Penalty multiplier at the start of an outage"
    x-axis "Extra stake offline" ["0%", "1%", "5%", "10%", "20%", "33.4%", "40%"]
    y-axis "Multiplier on the missed-target penalty" 0 --> 260
    line [1, 8, 39, 77, 154, 256, 256]
```

(Plotted from the formula above, assuming no offline stake beforehand beyond the average.)

A few properties follow:

- **Small failures stay cheap.** The floor means the factor is 1 until the excess passes $1/765 \approx 0.13\%$ of stake, about 52,000 ETH or 1,600 validators of 32 ETH at 40 million staked (my calculation). A home staker or a modest operator failing alone never sees it.
- **It is front-loaded.** The average catches up with a lasting outage, so the price is highest at the start. It punishes shared failure, not slow recovery.
- **It can't be dodged by consolidating.** Everything is weighted by balance: 4,000 ETH failing together costs the same as two large validators or 125 small ones.
- **It is linear on purpose.** Affected stake times factor already makes the network-wide total quadratic in outage size, like the slashing rule. The authors rejected a steeper curve.
- **The extra is burned.** Paying it to validators that stayed online would reward anyone who knocked a rival offline.
- **It has a worst case.** An outage that never ends costs a validator about $0.2 \times m$ of its principal, for a fraction $m$ of stake offline: 2% for a 10% outage, about 6.7% at one third.

### What a Correlated Outage Would Cost

The EIP's table, per 32 ETH validator at about 40 million ETH staked, where the outage itself lasts 24 hours unless noted ([EIP-7716](https://eips.ethereum.org/EIPS/eip-7716)):

| Stake offline together | You are down for | Cost vs today | Share of principal |
|---|---|---|---|
| Just you | 24 h | 1x | about 0.01% |
| 1% | 24 h | about 3x | 0.03% |
| 5% | 24 h | about 11x | 0.12% |
| 10% | 6 h | about 22x | 0.06% |
| 10% | 24 h | about 21x | 0.22% |
| 10% | 72 h (you recover two days late) | about 8x | 0.24% |
| 20% | 24 h | about 41x | 0.43% |
| 40%, finality lost | 24 h | about 5.6x | 0.90% |

**Worked example.** A day offline today costs 225 missed epochs. Each one forfeits 8,640 gwei of reward and adds 6,400 of penalty, about 0.0034 ETH in all. With 10% offline the factor starts at 77 and has decayed to about 69 a day later, averaging about 73. The target penalty becomes $73 \times 4{,}160$ gwei per epoch, and the day costs about 0.071 ETH, or 21 times as much. I simulated the formula slot by slot (12 s slots, 40 million ETH, 0.3% normally offline) and got 3.0x, 11.0x, 21.9x, 21.0x and 41.1x for the 1%, 5%, 10% at 6 h, 10% at 24 h and 20% rows, matching the table.

Two readings help here. The multiple counts lost rewards as well as penalties, which is why it is far below the factor of 77. And at 40% the multiple falls because the inactivity leak already makes today's outcome expensive.

The EIP also replays four mainnet incidents, giving what each would have cost as a multiple of today's rules:

| Incident | Peak offline | First design | 2026 design |
|---|---|---|---|
| Finality incidents, May 11 and 12, 2023 | 69% | 1.16x | 79x |
| Besu halt, Jan 6, 2024 | 12.4% | 1.04x | 3.4x |
| Nethermind bug, Jan 21, 2024 | 18.8% | 1.01x | 14x |
| Prysm outage after Fusaka, Dec 4, 2025 | 29.8% | 1.01x | 45x |

The Prysm figure is higher than the drop from about 97% to about 77% participation quoted in [[Differential Testing of Consensus Clients]]. The EIP reports the peak offline share, and the other source gives a participation level, so they aren't measuring the same thing.

### Head Votes and Wrong Targets

Two parts of the current rules are regularly challenged, and EIP-7716 deliberately leaves both alone.

- **Head votes** pay only if included in the next slot and are never penalized. They are the vote most exposed to a proposer who publishes late. An August 2026 proposal would pay part of the head reward for voting on a recent ancestor of the true head. In the author's Prysm experiment, honest validators' losses in a timing-game setup fell from 15.06% to 4.71%. The post gives no formula or paper, and a reply argues that mainnet proposers have little reason to run that attack ([Timing the Head](https://ethresear.ch/t/timing-the-head-in-ethereum-pos/25766)).
- **Wrong targets.** An attacker can release withheld blocks so that honest target votes end up on a dead branch and get fined. The 2023 voting-delay thread proposes no penalty for a mismatched source or target, since slashing and the leak already protect safety and liveness ([thread](https://ethresear.ch/t/voting-delay-attack-punishing-honest-validators-in-pos/15421)). The obvious objection is that a lazy or misconfigured validator would then have little reason to fix itself. EIP-7716 sits between the two: wrong targets keep today's flat fine, and only a complete absence is scaled up.

Requiring *both* flags to be missing also protects validators from proposers. The source flag needs inclusion within five slots, so a run of missed blocks can make healthy validators miss it. The target flag has a much longer window.

### EIP-8363: Changing the Total Without Changing the Duties

The square-root curve never stops paying for more stake. EIP-8363 leaves it in place and takes some of the money back ([EIP-8363](https://eips.ethereum.org/EIPS/eip-8363)):

$$
\beta = \min\!\left(\left(\frac{D}{60{,}250{,}000\ \text{ETH}}\right)^{3/2},\; 1\right)
$$

Each epoch every active validator is charged $\beta$ times the reward a *perfect* validator would have earned, and that ETH is destroyed. The charge doesn't depend on how the validator behaved, so the spread between doing and skipping a duty is unchanged.

| ETH staked | Yield today | Share burned | Net yield |
|---|---|---|---|
| 20M | 3.72% | 19% | 3.01% |
| 30M | 3.04% | 35% | 1.97% |
| 40M | 2.63% | 54% | 1.21% |
| 50M | 2.35% | 76% | 0.57% |
| 60.25M | 2.14% | 100% | 0% |

(My calculation from the spec's formulas, consensus rewards only and after the transition; the 50M and 60.25M rows match [defiprime's table](https://defiprime.com/ethereum-tapered-issuance-burn-eip-8363).) To soften the change, `BASE_REWARD_FACTOR` would double to 128 at activation and step back down to 64 over about 18 months.

Two consequences are easy to miss:

- **Downtime gets relatively dearer.** The burn is charged whether or not you are online. The break-even uptime moves from 42.5% to $0.425 + 0.574\,\beta$, about 74% at 40 million ETH (my calculation, attestations only). The EIP puts recovery time from an outage at about 3.8 times today's.
- **The effective curve gets steep.** Near 40 million ETH the net yield behaves like $D^{-p}$ with $p \approx 2.3$, well past the $p = 1$ that Elowsson treats as the danger line. If 20% of stake left, the rest would see net yield rise from 1.21% to 1.80%, about 49%, against 12% today. This is my calculation; it ignores MEV and fees, which would soften it. The EIP says the burn creates no new griefing vector because everyone is charged alike. A commenter asked in August 2026 how the burn affects discouragement attacks, and the thread shows no answer ([Elowsson's June 2026 thread](https://ethresear.ch/t/properties-of-issuance-offsets-and-increased-penalties-under-low-zero-negative-issuance-policies/25292)).

### Other Chains, Other Choices

| | Reward for voting | Penalty for missing | Correlation priced? |
|---|---|---|---|
| Ethereum today | By flag and inclusion delay, scaled by participation | 40/64 of base reward | Only for slashing |
| Ethereum with EIP-7716 | Same | Same, times up to 256 on the target part | Yes, for being offline |
| Cosmos SDK chains | Set by each chain | Slash and jail after too many missed blocks in a window ([SDK docs](https://docs.cosmos.network/sdk/latest/modules/slashing/README.md)) | No; the threshold is per validator |
| Solana Alpenglow (as specified in SIMD-0326) | Half of the validator's stake-weighted share of slot issuance per included vote; the leader that includes it earns the same amount | No reward; removed from the active set if it earned nothing in an epoch | No; every validator also burns an admission fee, initially 1.6 SOL per epoch ([SIMD-0326](https://raw.githubusercontent.com/solana-foundation/solana-improvement-documents/main/proposals/0326-alpenglow.md)) |

Solana pays the including leader far more than Ethereum does: as much as the voter, against one seventh. By the arithmetic above, dropping someone's vote there costs the leader exactly what it costs the voter (my reading of the formula).

## ***Where It Is Now***

---

*As of December 25, 2026: the rules on mainnet are Altair's, with one Deneb change. Both reform proposals exist as written drafts, both were turned away from Hegotá, and neither has another fork to aim for.*

| Item | Status | Detail |
|---|---|---|
| Flag weights and base reward | Live since 2021 | The parts of the [Gloas spec](https://ethereum.github.io/consensus-specs/specs/gloas/beacon-chain) I read (Glamsterdam, planned for January 26, 2027) show no change to them; the head flag will also require the right payload status |
| EIP-7716 | Draft; Declined for Inclusion in Hegotá, Oct 15, 2026 | [EtherWorld, ACDC #189](https://etherworld.co/ethereum-protocol-update-acdc-189/) |
| EIP-7716 executable spec | Written on top of the Heze fork; open when last read (a late-September copy of the page) | [consensus-specs #5452](https://github.com/ethereum/consensus-specs/pull/5452) |
| EIP-8363 | Draft; withdrawn from Hegotá, Oct 1, 2026 | [Ethereum Magicians](https://ethereum-magicians.org/t/eip-8363-tapered-issuance-burn/29263/271) |
| EIP-8390, dropping the sync committee | Draft | See [[Succinct Light Clients]] |
| Distance-weighted head reward | Forum post, no EIP found | [Timing the Head](https://ethresear.ch/t/timing-the-head-in-ethereum-pos/25766) |

- **Why EIP-7716 was declined.** Developers objected to a new field in the beacon state, extra fork complexity, and tying it to wider changes in validator economics ([EtherWorld](https://etherworld.co/ethereum-protocol-update-acdc-189/)). The Ethereum Foundation's protocol team had called it "a good idea, but not a high priority in a fork where we are keeping CL scope light" ([Sept 7](https://blog.ethereum.org/en/2026/09/07/protocol-hegota-eips)). Ethlabs saw no "clear evidence that such a fairly large change in the staking incentives is warranted", and expects incentives to be reworked anyway as part of decoupled consensus ([Ethlabs](https://ethlabs.org/writings/hegota-view.html); [[Decoupled Consensus and Heartbeat Committees]]).
- **Why EIP-8363 was withdrawn.** Its authors agreed that "a fork scoping exercise was not the right venue to settle an issuance policy change". They laid out a path of workshops and forums, starting at Devcon in November, with a forum at EthCC in April 2027 meant to bring one agreed draft back to core developers ([Oct 1 post](https://ethereum-magicians.org/t/eip-8363-tapered-issuance-burn/29263/271)). Critics had cited solo stakers' costs, DeFi products built on staking yield, and the short notice ([defiprime](https://defiprime.com/ethereum-tapered-issuance-burn-eip-8363); [The Block](https://www.theblock.co/news/ecosystems/2026-10-01-ethereum-staking-reward-burn-proposal-eip-8363-pulled-hegota-upgrade-417419)).
- **Devcon.** The issuance roundtable was scheduled for November 4 ([TokenPost](https://www.tokenpost.com/news/technology/46021)). I found no published outcome.
- **Meanwhile stake keeps growing.** More than 43 million ETH was staked by early October, about 36% of supply, and the benchmark reward rate slipped from 2.66% to 2.60% over the third quarter ([Blockdaemon](https://www.blockdaemon.com/blog/q3-2026-staking-report-ethereum-solana)).

## ***Trade-offs & Open Problems***

---

*Every rule here is a transfer of risk. The open questions are who ends up holding it, and whether operators would respond the way the designers hope.*

| Choice | Buys | Costs |
|---|---|---|
| Flat, mild penalties (today) | Home stakers survive outages | Shared infrastructure is free |
| Penalties that scale with correlation | A price on monoculture, with no identity needed | Bystanders pay during a crisis; knocking a rival offline hurts it more |
| Redistributing penalties | Keeps issuance neutral | Pays attackers |
| Burning part of rewards | Caps issuance, keeps the per-duty spread | Longer recovery, steeper effective curve, tighter margins for small operators |
| Cutting `BASE_REWARD_FACTOR` instead | One-line change | Weakens every duty incentive compared with MEV |

- **Will operators diversify, or just harden?** A large operator can answer a correlation penalty by spreading across clients and clouds, or by making one setup more reliable. Commenters have raised this since 2024, and replaying old data can't settle it because behavior would change ([19244](https://ethresear.ch/t/analysis-on-correlated-attestation-penalties/19244)). [[Distributed Validator Technology]] is a third answer that the penalties might encourage.
- **Bystanders.** Six hours offline during someone else's 40% crisis would cost about three weeks of rewards under EIP-7716 ([EIP-7716](https://eips.ethereum.org/EIPS/eip-7716)). An always-online minority client is safe; an unlucky home staker is not.
- **Denial of service as a weapon.** Burning the penalty removes the direct payoff, but a scaled penalty still raises the damage from attacking a competitor's network. One commenter raised this in July 2026, and Kyne's answer is that the penalty pushes operators to remove the shared weakness first ([thread](https://ethresear.ch/t/supporting-decentralized-staking-through-more-anti-correlation-incentives/19116)). [[Validator Network Anonymity]] is the complementary defense.
- **MEV is outside all of this.** Elowsson suggests, as a rough guideline, that attestation rewards should be more than half of a validator's income and never fall below a quarter ([Jan 2024](https://ethresear.ch/t/properties-of-issuance-level-consensus-incentives-and-variability-across-potential-reward-curves/18448)). Below that, what matters is winning blocks and not being slashed. That limits how far issuance can fall unless MEV is burned or shared as well ([[Enshrined Proposer-Builder Separation]]).
- **Rewards vs penalties at low issuance.** Keeping the spread while cutting pay means bigger penalties, and bigger penalties raise the griefing factor. Elowsson's per-duty *offsets* are one attempt to avoid that ([June 2026](https://ethresear.ch/t/properties-of-issuance-offsets-and-increased-penalties-under-low-zero-negative-issuance-policies/25292)).
- **Rotating committees change the statistics.** EIP-7716 relies on every slot holding a fair sample of all stake. If only part of the set votes, or some validators vote rarely, what counts as "more missing than usual" has to be redefined ([[Orbit and Validator Set Rotation]]).
- **Stake concentration is upstream of all of it.** Correlation penalties price the shared failure of a large pool, not its size. [[Liquid Staking and Stake Concentration]] shows how one pool's 22% breaks down into operators, clients and hosts.

## ***Resources***

---

*Read eth2book for how the current rules work, then the two EIPs. The ethresear.ch threads hold most of the reasoning and nearly all of the disagreement.*

**How it works today**
- [eth2book: rewards](https://eth2book.info/latest/part2/incentives/rewards/) and [penalties](https://eth2book.info/latest/part2/incentives/penalties), Ben Edgington.
- [Altair](https://ethereum.github.io/consensus-specs/specs/altair/beacon-chain/), [Deneb](https://ethereum.github.io/consensus-specs/specs/deneb/beacon-chain/) and [Gloas](https://ethereum.github.io/consensus-specs/specs/gloas/beacon-chain) beacon chain specs.
- [Discouragement Attacks](https://eips.ethereum.org/assets/eip-2982/ef-Discouragement-Attacks.pdf), Vitalik Buterin, Dec 2018.

**Anti-correlation penalties**
- [EIP-7716](https://eips.ethereum.org/EIPS/eip-7716), dapplion, Wahrstätter, Buterin, Kyne; [model and figures](https://github.com/OisinKyne/7716) (its README describes an earlier calibration, with a cap of 128, than the EIP's current 256).
- [Supporting decentralized staking through more anti-correlation incentives](https://ethresear.ch/t/supporting-decentralized-staking-through-more-anti-correlation-incentives/19116), Buterin, Mar 2024, with Kyne's 2026 posts.
- [Analysis on correlated attestation penalties](https://ethresear.ch/t/analysis-on-correlated-attestation-penalties/19244), Wahrstätter, Apr 2024; [A concrete proposal](https://ethresear.ch/t/a-concrete-proposal-for-correlated-attester-penalties/19341), Buterin, Apr 2024; [Diseconomies of scale](https://ethresear.ch/t/diseconomies-of-scale-anti-correlation-penalties-eip-7716/20114), Wahrstätter, Jul 2024.

**Issuance**
- [EIP-8363: Tapered Issuance Burn](https://eips.ethereum.org/EIPS/eip-8363); [discussion](https://ethereum-magicians.org/t/eip-8363-tapered-issuance-burn/29263/271).
- Anders Elowsson: [Properties of issuance level](https://ethresear.ch/t/properties-of-issuance-level-consensus-incentives-and-variability-across-potential-reward-curves/18448) (Jan 2024), [FAQ](https://ethresear.ch/t/faq-ethereum-issuance-reduction/19675) (May 2024), [Practical endgame](https://ethresear.ch/t/practical-endgame-on-issuance-policy/20747) (Oct 2024), [Issuance offsets](https://ethresear.ch/t/properties-of-issuance-offsets-and-increased-penalties-under-low-zero-negative-issuance-policies/25292) (June 2026).

**Votes, proposers and other chains**
- [Breaking the Balance of Power: Commitment Attacks on Ethereum's Reward Mechanism](https://arxiv.org/pdf/2407.19479), 2024.
- [Timing the Head in Ethereum PoS](https://ethresear.ch/t/timing-the-head-in-ethereum-pos/25766), Aug 2026; [Voting delay attack](https://ethresear.ch/t/voting-delay-attack-punishing-honest-validators-in-pos/15421), Apr 2023.
- [SIMD-0326: Alpenglow](https://raw.githubusercontent.com/solana-foundation/solana-improvement-documents/main/proposals/0326-alpenglow.md); [Cosmos SDK slashing](https://docs.cosmos.network/sdk/latest/modules/slashing/README.md).

**Status**
- [EF Hegotá tier list](https://blog.ethereum.org/en/2026/09/07/protocol-hegota-eips); [Ethlabs' view](https://ethlabs.org/writings/hegota-view.html); EtherWorld on [ACDC #184](https://etherworld.co/ethereum-protocol-update-acdc-184/) and [#189](https://etherworld.co/ethereum-protocol-update-acdc-189/).

## ***Related Notes***

---

*What the rewards are paying for, how attackers bend them, and the designs that would change who gets paid.*

- [[Incentive Attacks on Ethereum Consensus]] — how withholding and release timing turn honest votes into penalties.
- [[Proof-of-Stake Consensus]] — quorums, slashing and the correlation penalty this note extends to downtime.
- [[Inactivity Leak Attacks and Partition Safety]] — what takes over when more than a third of stake is missing.
- [[Proposer Boost and Reorg Attacks]] — timing games and reorgs, the pressure on head votes.
- [[Orbit and Validator Set Rotation]] — consolidation bonuses and paying validators that vote only sometimes.
- [[Decoupled Consensus and Heartbeat Committees]] — the redesign expected to rework incentives.
- [[Quick Slots and Slot Deadlines]] — how rewards and penalties rescale when slots shrink.
- [[Enshrined Proposer-Builder Separation]] — builder payments and MEV, the income issuance competes with.
- [[Succinct Light Clients]] — the proposal to remove the sync committee and its 2 parts in 64.
- [[Differential Testing of Consensus Clients]] — the client bugs behind most correlated outages.
- [[Restaking and Shared Security]] — extra yield, and extra shared risk, on the same stake.
- [[Subjective Slashing and Dispute Resolution]] — penalties that need a judge, because no formula can see the fault.
- [[Distributed Validator Technology]] and [[Liquid Staking and Stake Concentration]] — spreading one validator across machines, and pools large enough to be one failure.
- [[Zonal Isolation and Cell-Based Architecture]] — designing out correlated failure when you control the machines.
- [[Reorg-Resilient Fork Choice]] — fixing wrong-target losses in the fork choice instead of the rewards.
- [[Bribery and Commitment Attacks on Consensus]] — what a voter's reward is worth to someone who wants to buy or threaten it, with a price list and DAG votes in detail.
- [[Verifier's Dilemma and Watcher Incentives]] — rewards for signing don't show that the signer checked anything.
- [[Rational Fault Tolerance]] — the general theory of making each protocol step worth taking.
