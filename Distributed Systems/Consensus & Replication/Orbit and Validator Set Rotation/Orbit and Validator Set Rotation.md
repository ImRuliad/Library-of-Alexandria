---
aliases:
  - Orbit SSF
  - Vorbit
  - pq-orbit
  - PQ Orbit
  - EIP-8558
  - Consentrifuge
  - Validator Capping
  - Validator Set Rotation
tags:
  - distributed-systems
  - consensus
  - blockchain
  - ethereum
  - proof-of-stake
  - post-quantum
  - quorums
  - finality
status: complete
sources:
  - https://arxiv.org/pdf/1710.09437
  - https://notes.ethereum.org/@adiasg/weak-subjectvity-eth2
  - https://ethereum.github.io/consensus-specs/electra/weak-subjectivity/
  - https://ethresear.ch/t/simplified-active-validator-cap-and-rotation-proposal/9022
  - https://ethresear.ch/t/sticking-to-8192-signatures-per-slot-post-ssf-how-and-why/17989
  - https://ethresear.ch/t/orbit-ssf-solo-staking-friendly-validator-set-management-for-ssf/19928
  - https://ethresear.ch/t/vorbit-ssf-with-circular-and-spiral-finality-validator-selection-and-distribution/20464
  - https://ethresear.ch/t/orbit-ssf-in-practice/20943
  - https://rig.ethereum.org/post/consentrifuge
  - https://ethresear.ch/t/paths-to-ssf-revisited/22052
  - https://ethresear.ch/t/lmd-ghost-with-256-validators-and-a-fast-following-finality-gadget/22856
  - https://ethlabs.org/writings/pq-orbit.html
  - https://ethereum-magicians.org/t/the-fastest-path-to-pqai-consensus-pq-orbit/30718
  - https://eips.ethereum.org/EIPS/eip-8558
  - https://pq.ethereum.org/updates/
created: 2026-12-20
updated: 2026-12-25
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Why a Changing Set Erodes Accountable Safety|Why a Changing Set Erodes Accountable Safety]]
    - [[#Why Random Committees Lose Accountability|Why Random Committees Lose Accountability]]
    - [[#Sampling by Stake Without Changing Expected Pay|Sampling by Stake Without Changing Expected Pay]]
    - [[#Why the Fork Choice Wants Slow Rotation|Why the Fork Choice Wants Slow Rotation]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Three Ways to Pick Who Votes|Three Ways to Pick Who Votes]]
    - [[#Orbit SSF: Threshold Sampling|Orbit SSF: Threshold Sampling]]
    - [[#Vorbit and Consentrifuge|Vorbit and Consentrifuge]]
    - [[#pq-orbit and EIP-8558: Core Seats Plus Orbit Seats|pq-orbit and EIP-8558: Core Seats Plus Orbit Seats]]
    - [[#Economic Finality Under a Core|Economic Finality Under a Core]]
    - [[#Rotation vs a Sampled Heartbeat Committee|Rotation vs a Sampled Heartbeat Committee]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*A proof-of-stake chain with hundreds of thousands of validators can't have all of them sign every round, so it picks a subset. How that subset is picked, and how fast it changes, decides how much stake an attacker must burn to break finality. "Orbit" designs keep a slowly changing core of big validators and rotate small ones through a few seats; in December 2026 a version of this, EIP-8558, became Ethereum's fastest route to post-quantum consensus.*

- **The constraint.** About 44.4 million ETH is staked ([Ethlabs](https://ethlabs.org/writings/pq-orbit.html)), at a 32 ETH minimum, across far more validators than can sign each round (about a million in mid-2024, per [Orbit SSF](https://ethresear.ch/t/orbit-ssf-solo-staking-friendly-validator-set-management-for-ssf/19928)). [[Post-Quantum Signature Aggregation|Post-quantum signatures]] are about 1.9 to 2.2 KB each and can't yet be aggregated cheaply, so EIP-8558 caps a block at 1,024 of them ([EIP-8558](https://eips.ethereum.org/EIPS/eip-8558)).
- **The safety cost of rotation.** Accountable safety comes from two 2/3 quorums overlapping in at least 1/3 of the stake. If the voting set changes by a fraction $r$ between two finalized checkpoints, the guaranteed overlap shrinks to $1/3 - r$ ([Casper FFG](https://arxiv.org/pdf/1710.09437); [Asgaonkar](https://notes.ethereum.org/@adiasg/weak-subjectvity-eth2)). Rotation must be slow, or the voters must be weighted so the big stake barely moves.
- **Orbit SSF (June 2024).** Each validator is active with probability $\min(S/T, 1)$ and paid so expected income stays linear in stake; validators above $T$ are always in, so the set behaves like a slowly rotating full set ([fradamt](https://ethresear.ch/t/orbit-ssf-solo-staking-friendly-validator-set-management-for-ssf/19928)).
- **EIP-8558 / PQ Orbit (December 2026).** 6,144 *core* seats go to the highest-balance validators with sticky membership and a churn budget; 2,048 *orbit* seats are drawn uniformly from everyone else each epoch and paid with a multiplier. Only core votes count for justification, finalization and the fork choice ([EIP-8558](https://eips.ethereum.org/EIPS/eip-8558)).
- **The price.** At today's 2,048 ETH cap a full core holds about 12.6 million ETH, so conflicting finality costs about 4.2 million ETH instead of about 14 million. Raising the cap to 8,192 ETH and consolidating could bring it back.
- **Status, December 25, 2026.** Draft EIP; orb-devnet-0 finalized on December 17; the December 22 consensus call made PQ Orbit the lead change for the Izar fork, whose date and final parameters are open ([pq.ethereum.org](https://pq.ethereum.org/updates/)).

## ***The Problem***

---

*Finality needs a lot of stake behind it, and with a 32 ETH minimum that stake is split across far more signers than a slot can absorb. Something has to give: fewer signers, cheaper signatures, or slower finality.*

Under [[Proof-of-Stake Consensus|Gasper]], every active validator attests once per epoch, spread across 32 slot committees, and BLS signatures from a committee are aggregated into one 96-byte signature. Two pressures break that arrangement:

- **Faster finality.** [[One-Round BFT Finality|Single-slot finality]] would ask every validator to sign every slot. With about a million validators that is far beyond what one slot can gather; Buterin's 2023 target was to stay near 8,192 signatures per slot ([ethresear.ch 17989](https://ethresear.ch/t/sticking-to-8192-signatures-per-slot-post-ssf-how-and-why/17989)).
- **Post-quantum signatures.** BLS is not quantum-safe. Hash-based replacements (leanXMSS) are about 1,894 bytes in EIP-8558's figure, about 2.2 KB in Ethlabs', and only aggregate through a STARK-based VM (leanVM) that isn't ready until mid-2027 ([EIP-8558](https://eips.ethereum.org/EIPS/eip-8558); [Ethlabs](https://ethlabs.org/writings/pq-orbit.html); [[Post-Quantum Signature Aggregation]]).

So either the protocol waits, or it limits how many validators vote. Limiting voters is easy; limiting them *without* making finality cheap to attack, without locking out 32 ETH stakers and without breaking the fork choice is the hard part. This is a [[Weighted and Dynamic Quorums|weighted-quorum]] problem with an extra twist: the quorum system itself changes over time.

## ***Foundations***

---

*Three ideas carry the whole topic: quorums that overlap only if the voter set holds still, committees that make attacks cheap if they're drawn uniformly, and payment rules that keep a lottery fair in expectation. A fourth, about LMD-GHOST, explains why rotation has to be slow.*

### Why a Changing Set Erodes Accountable Safety

Casper FFG finalizes a checkpoint when validators with 2/3 of the stake vote for it. If two conflicting checkpoints both finalize, the two 2/3 quorums overlap in at least 1/3 of the stake, and every validator in the overlap voted twice and can be slashed ([[Accountability and BFT Forensics]]). That argument assumes *one* validator set. Casper FFG's own paper shows that if the set changes arbitrarily, two conflicting checkpoints can be finalized by disjoint sets and nobody is slashable; its fix was to require 2/3 of both the *rear* and *forward* validator sets of a dynasty, which "will usually greatly overlap" ([Buterin and Griffith](https://arxiv.org/pdf/1710.09437)). Gasper extends its proof to dynamic sets the same way ([[Proof-of-Stake Consensus#Changing the Validator Set|Changing the Validator Set]]).

Let $V_1$ and $V_2$ be the voting sets for the two conflicting finalizations, each with total stake $n$, sharing stake $(1-r)\,n$. Each quorum holds at least $2n/3$ of its own set:

$$
|Q_1 \cap Q_2| \;\ge\; \left(\tfrac{2n}{3} - r n\right) + \left(\tfrac{2n}{3} - r n\right) - (1-r)\,n \;=\; \left(\tfrac{1}{3} - r\right) n
$$

*In plain English:* each quorum can put at most $rn$ of its stake outside the shared part, so inside the shared part both quorums are at least $2n/3 - rn$, and two such slices of a $(1-r)n$ pool must overlap by $(1/3 - r)\,n$. Every unit of rotation costs one unit of slashable stake. Ethereum's weak-subjectivity rules call this *safety decay* and size the weak-subjectivity period so it stays at 10% ("the new safety margin that the mechanism can tolerate becomes `1/3 - D`") ([Asgaonkar](https://notes.ethereum.org/@adiasg/weak-subjectvity-eth2); [consensus specs](https://ethereum.github.io/consensus-specs/electra/weak-subjectivity/)). It is the same overlap problem that [[Reconfiguration]] solves for crash-fault systems when they change membership.

*Worked example (this note's arithmetic).* Nine equal validators. $V_1 = \{1,\dots,9\}$.

| Rotation between finalizations | $V_2$ | Quorums an attacker can build | Guaranteed slashable |
|---|---|---|---|
| None ($r = 0$) | $\{1,\dots,9\}$ | Any two 6-of-9 sets share at least 3 | $9 \times 1/3 = 3$ |
| One swapped ($r = 1/9$) | $\{2,\dots,10\}$ | $Q_1=\{1,\dots,6\}$, $Q_2=\{5,\dots,10\}$ share $\{5,6\}$ | $9 \times (1/3 - 1/9) = 2$ |
| Three swapped ($r = 1/3$) | $\{4,\dots,12\}$ | $Q_1=\{1,\dots,6\}$, $Q_2=\{7,\dots,12\}$ share nothing | $0$ |

Buterin's 2021 cap-and-rotation proposal applied exactly this bound: rotate at most 1/64 of the awake set, and only when an epoch finalizes, so two conflicting finalized blocks "can only differ by at most an extra" 1/64 ([ethresear.ch 9022](https://ethresear.ch/t/simplified-active-validator-cap-and-rotation-proposal/9022)).

### Why Random Committees Lose Accountability

The obvious way to cut signers is a random committee, as [[Byzantine Fault Tolerance|BFT]] chains with large sets often do. Buterin's objection is that it "does not provide accountability": an attacker who controls a committee breaks finality, but "the penalty that they incur for such an attack is tiny," because most of the attacker's stake is never selected and can't be slashed ([ethresear.ch 17989](https://ethresear.ch/t/sticking-to-8192-signatures-per-slot-post-ssf-how-and-why/17989)). Slashable stake is bounded by the stake *on the committee*, not the stake in the system. The fix in all Orbit-family designs is to put the big validators on the committee every time and count votes by ETH, so that "breaking finality requires an amount of ETH equal to > 1/3 of the total ETH in the committee", and the committee holds most of the ETH.

### Sampling by Stake Without Changing Expected Pay

If a validator with stake $S$ is active with probability $p(S)$, it should earn the same expected yield per ETH as everyone else, or small stakers are pushed into pools. Orbit SSF uses a threshold $T$ ([fradamt](https://ethresear.ch/t/orbit-ssf-solo-staking-friendly-validator-set-management-for-ssf/19928)):

$$
p(S) = \min\!\left(\frac{S}{T},\, 1\right), \qquad r(S) = R \cdot \max\!\left(1,\, \frac{S}{T}\right), \qquad \mathbb{E}[\text{reward}] = p(S)\, r(S) = \frac{R}{T}\, S
$$

*In plain English:* small validators are picked less often but paid a full share when picked; big validators are always picked and paid in proportion to their size. Either way the expected reward is linear in stake. The cost is variance: small validators get paid in lumps.

*Worked example (this note's arithmetic), $T = 1{,}024$ ETH.* A 32 ETH validator is active with probability $1/32$ and earns $R$ when active, so $R/32$ on average. A 2,048 ETH validator is always active and earns $2R$. Per ETH both earn $R/1{,}024$.

The expected size of the active set is $\frac{1}{T}\sum_i \min(S_i, T) \le D/T$ for total stake $D$; with $T = 4{,}096$ and 120 million ETH that is at most about 30,000 ([fradamt](https://ethresear.ch/t/orbit-ssf-solo-staking-friendly-validator-set-management-for-ssf/19928)). The variance is at most $|V|/4$, so with 4 million minimum-size validators the standard deviation is about 1,000 and the post suggests an explicit cap of 40,000.

### Why the Fork Choice Wants Slow Rotation

LMD-GHOST counts each validator's latest vote. When a different committee votes each slot, an adversary can accumulate weight across several committees and use it to reorg the head ([[Proposer Boost and Reorg Attacks]], [[Reorg-Resilient Fork Choice]]). Orbit SSF rejected fast rotation for this reason, noting that known optimally secure dynamically available protocols with committees "suffer catastrophic failures under short asynchrony". A slowly rotating set "behaves like the full validator set", so protocols proven for a fixed set can be reused ([fradamt](https://ethresear.ch/t/orbit-ssf-solo-staking-friendly-validator-set-management-for-ssf/19928)). Decoupled designs take the opposite route: sample a fresh committee each slot but run a fork choice built for it, Goldfish with vote expiry ([[Decoupled Consensus and Heartbeat Committees]]).

## ***How We Got Here***

---

*The idea that only part of the set should vote at once is as old as Ethereum's proof of stake. What changed is the reason: first validator count, then single-slot finality, and in late 2026 post-quantum signatures that can't be aggregated in time.*

```mermaid
timeline
    title Limiting and rotating Ethereum's voters
    2017 : Casper FFG dynasties stitch rear and forward validator sets
    2021 : Buterin caps awake validators at 2^19 and rotates 1/64 per finalized epoch
    2023 : Sticking to 8,192 signatures per slot, three approaches
    2024 : Orbit SSF (Jun) : Vorbit (Sep) : Orbit SSF in practice (Nov)
    2025 : Consentrifuge (Feb) : Paths to SSF revisited (Mar) : 256-validator heartbeat (Aug)
    2026 : pq-orbit (Dec 10) : EIP-8558 draft (Dec 11) : orb-devnet-0 finalizes (Dec 17)
```

- **2017, dynasties.** Casper FFG defines a block's dynasty as the number of finalized checkpoints before it and requires 2/3 of both rear and forward sets for a supermajority link ([paper](https://arxiv.org/pdf/1710.09437)).
- **March 2021, cap and rotate.** Buterin proposes `MAX_VALIDATOR_COUNT = 2**19` (524,288, "~16.7M ETH") awake validators, with the rest "slept": no rewards, still slashable. The awake set rotates by `ROTATION_RATE = 64`, "up to 1.56% per epoch", only on finalization ([ethresear.ch 9022](https://ethresear.ch/t/simplified-active-validator-cap-and-rotation-proposal/9022)).
- **December 2023, 8,192 signatures.** Three options: decentralized staking pools with 4,096 ETH validators, two-tier staking, or *rotating participation*, where validators above a threshold $M$ are always on the committee and smaller ones are sampled with probability proportional to stake. A napkin Zipf estimate put the cost of attack at about 900,000 ETH, against about 9 million then ([ethresear.ch 17989](https://ethresear.ch/t/sticking-to-8192-signatures-per-slot-post-ssf-how-and-why/17989)).
- **June 2024, Orbit SSF.** fradamt turns rotating participation into a full design with consolidation incentives, crediting Buterin for the idea ([ethresear.ch 19928](https://ethresear.ch/t/orbit-ssf-solo-staking-friendly-validator-set-management-for-ssf/19928)).
- **September 2024, Vorbit.** Elowsson's variant makes activity depend on the whole stake distribution, not only a validator's size ([ethresear.ch 20464](https://ethresear.ch/t/vorbit-ssf-with-circular-and-spiral-finality-validator-selection-and-distribution/20464)).
- **November 2024, Orbit SSF in practice.** Giulio2002 sketches spec changes: per-validator 16-bit randomness from the epoch seed, inclusion with probability $\min(1, b/\texttt{ETH\_CEIL})$ with `ETH_CEIL = 2048 ETH`, and rewards and inactivity scores applied only to committee members ([ethresear.ch 20943](https://ethresear.ch/t/orbit-ssf-in-practice/20943)).
- **February 2025, Consentrifuge.** Elowsson drops aggregation on the fast chain: a core of large validators, a slowly rotating attester set, and a separate aggregated finality gadget ([RIG](https://rig.ethereum.org/post/consentrifuge)).
- **March 2025, two paths.** barnabé frames the choice as the *Orbit path* (open entry, stake-weighted participation, consolidation incentives) versus a *capped set* that makes the top `VALIDATOR_SEATS` by stake active, calling the capped path simpler ([ethresear.ch 22052](https://ethresear.ch/t/paths-to-ssf-revisited/22052)).
- **August 2025, heartbeat sampling.** Buterin proposes about 256 randomly chosen validators per slot for LMD-GHOST plus a full-set finality gadget, gaining simplicity "without needing Orbit-like techniques". Elowsson replies that Consentrifuge used Orbit selection instead and that it is "not clear to me whether they outweigh the benefits of a heavier slowly rotating set" ([ethresear.ch 22856](https://ethresear.ch/t/lmd-ghost-with-256-validators-and-a-fast-following-finality-gadget/22856)).
- **December 2026, PQ Orbit.** With leanVM aggregation slipping to mid-2027, Ethlabs proposes pq-orbit on December 10, a combination of both March 2025 paths: a capped core plus a few orbit seats ([Ethlabs](https://ethlabs.org/writings/pq-orbit.html)). EIP-8558 follows the next day.

## ***How It Works***

---

*Every design here answers the same three questions: who is always in, how the rest are sampled and how often, and whose votes count for what. The answers decide the cost of breaking finality, the yield variance for small stakers and how much the fork choice has to change.*

### Three Ways to Pick Who Votes

| Approach | Who votes | How the set changes | Cost to break finality | Example |
|---|---|---|---|---|
| Uniform random committee | $k$ validators drawn uniformly | Every round | 1/3 of the committee's stake, tiny | What Buterin's 2023 post argues against |
| Stake-weighted threshold (Orbit) | Everyone above $T$, the rest with probability $S/T$ | Small validators churn; big stake stays | About 1/3 of the committee's stake, most of all stake | Orbit SSF, Vorbit |
| Ranked core plus sample | Top $N_c$ by stake, plus $N_o$ uniform | Core slowly by churn budget; sample every epoch | 1/3 of core stake | pq-orbit, EIP-8558 |

### Orbit SSF: Threshold Sampling

Orbit SSF's goals were a cap of about $2^{15}$ active validators, solo staking that stays viable, about 20 million ETH of economic finality within about two epochs, and fast partial finality in 10 to 30 seconds ([fradamt](https://ethresear.ch/t/orbit-ssf-solo-staking-friendly-validator-set-management-for-ssf/19928)). The active set is drawn with $p(S) = \min(S/T, 1)$ above, and a "stable core" of validators at or above $T$ stays in while the rest "rotates out slowly, for example by replacing a small percentage of it every slot"; the post gives no fixed fraction. It suggests the LMD-GHOST voters rotate slowly and the FFG voters may rotate faster.

The catch is consolidation. If every validator stayed at 32 ETH, active stake would be only $(32/T)\,D$, about 1 million ETH at $D = 32$ million and $T = 1{,}024$. So the post adds incentives to consolidate:

- **Collective.** Issuance based on *active* deposits, $I(D_a) = c\sqrt{D_a}$, so everyone earns more if more stake is active.
- **Individual.** A consolidation bonus $y_c = \frac{\min(S,T)}{T}\, g(D_a/D)\, y$ with a decreasing $g$, for example $g(x) = (1-x)/4$, a bonus of up to 25% that fades as consolidation reaches its target.

dapplion called the fading individual curve "the missing piece for MaxEB" ([EIP-7251](https://notes.ethereum.org/@mikeneuder/eip-7251-faq) raised the per-validator cap to 2,048 ETH in Electra, which made consolidation possible).

### Vorbit and Consentrifuge

- **Vorbit** keeps every validator in one regular committee per epoch and fills each committee up to a cap $\hat V_a = 31{,}250$ with *auxiliary* seats drawn by weight $w(s) = (s/2048)^p$, usually $p = 2$. Instead of rotating every epoch it reshuffles in *eras* ("circular finality"), and limits how far validators can shift within an epoch ("spiral finality"). It measures rotation with a ratio $R$, the share of stake replaced between successive committees, cites $R = 0.25$ as a ceiling from earlier Casper FFG discussion, and finds its best settings run at "rather modest rotation ratios", around 90% of stake retained ([Elowsson](https://ethresear.ch/t/vorbit-ssf-with-circular-and-spiral-finality-validator-selection-and-distribution/20464)).
- **Consentrifuge** uses Orbit-style selection for a fast, unaggregated *available chain* with a large-validator core and slow rotation, and a separate finality gadget that aggregates and finalizes only some checkpoints; the max effective balance is "removed or increased significantly" ([RIG](https://rig.ethereum.org/post/consentrifuge)). It is the ancestor of both pq-orbit's core and the decoupled designs.

### pq-orbit and EIP-8558: Core Seats Plus Orbit Seats

EIP-8558 ("Post-Quantum Orbit Consensus", Francesco D'Amato and Terence, created December 11, 2026) keeps Gasper and replaces BLS with unaggregated XMSS signatures. It bounds signatures by bounding attesters ([EIP-8558](https://eips.ethereum.org/EIPS/eip-8558)):

| Constant | Value | Meaning |
|---|---|---|
| `CORE_SIZE` | 6,144 | Seats for the highest-balance validators |
| `ORBIT_SIZE` | 2,048 | Seats drawn from everyone else, each epoch |
| `MAX_ATTESTATION_SIGNATURES_PER_BLOCK` | 1,024 | Signatures a block may carry |
| `MAX_ATTESTER_SLASHINGS_PQ` | 64 (128 signatures) | Slashing evidence per block |
| `MAX_EFFECTIVE_BALANCE_PQ` | 8,192 ETH | New per-validator cap (opt-in via compounding credentials) |
| `ATTESTATION_SUBNET_COUNT_PQ` | 1 | One subnet; no aggregate topic |

All constants are marked provisional. The rules, in order:

1. **Candidates.** Active, unslashed validators, ranked by effective balance, ties broken by a hash of the epoch seed and the index.
2. **Core, sticky.** A core member that is still a candidate keeps its seat. A candidate fills a free seat or displaces the lowest-ranked member if it ranks higher.
3. **Core entry is budgeted.** Entry is limited to "half of the consolidation churn limit, plus the effective balance of the core members that exited or were slashed". During an [[Inactivity Leak Attacks and Partition Safety|inactivity leak]] nobody enters unless a seat is empty.
4. **Orbit, redrawn every epoch.** Up to 2,048 non-core candidates, "drawn uniformly without replacement and without regard to effective balance", seeded from RANDAO.
5. **Lookahead.** The attesting set for epoch $N+2$ is fixed at the end of epoch $N$.
6. **What counts.** Justification and finalization count only core target votes against total core balance; the fork choice and [[Fast Confirmation Rules|fast confirmation]] also use core votes only. Orbit attestations are included, paid and counted toward the builder payment quorum, but carry no safety weight.
7. **Proposers.** Still drawn from all candidates by effective balance, core or not.

```mermaid
stateDiagram-v2
    [*] --> Candidate: active, unslashed
    Candidate --> Core: ranks in top 6,144 and entry budget allows
    Candidate --> Orbit: drawn this epoch (uniform)
    Candidate --> Idle: not drawn
    Orbit --> Idle: next epoch
    Idle --> Orbit: drawn again
    Core --> Core: stays while still a candidate
    Core --> Candidate: displaced by a higher balance
    Core --> [*]: exits or slashed
    note right of Core
        votes count for FFG and fork choice
    end note
    note right of Orbit
        votes paid x(pool size / 2,048), no safety weight
    end note
```

**Pay.** Orbit flag rewards and penalties are "multiplied by the number of candidates the orbit was drawn from, divided by the size of the orbit", so expected income per ETH matches the core, as in Orbit SSF. Inactivity penalties are not scaled, and an orbit validator's inactivity score only moves in epochs it is drawn.

*Worked example (this note's arithmetic, matching the EIP's figure).* With 200,000 candidates outside the core, the multiplier is $200{,}000 / 2{,}048 \approx 97.7$, so a validator is drawn about once every 98 epochs, about $98 \times 6.4 \approx 625$ minutes or 10.4 hours, and is paid about 98 epochs' worth when drawn. Ethlabs' earlier example used 1,024 orbit seats: with about 223,000 orbit-eligible validators that is about once every $223{,}000 / 1{,}024 \approx 218$ epochs, about 23 hours, matching the post's "every ~23h" ([Ethlabs](https://ethlabs.org/writings/pq-orbit.html)).

**Bytes.** 8,192 attesters over 32 slots is 256 signatures per slot. At EIP-8558's 1,894 bytes that is about 485 KB, the EIP's "about 0.48 MB of signatures per slot" that every node receives; Ethlabs' 2.2 KB gives its "0.55 MB" ([EIP-8558](https://eips.ethereum.org/EIPS/eip-8558); [Ethlabs](https://ethlabs.org/writings/pq-orbit.html)).

### Economic Finality Under a Core

Because only core votes finalize and the core changes only through its entry budget, the rotation term $r$ in the safety bound comes from core churn, not from the orbit. Conflicting finality then costs at least about one third of core stake:

$$
C_{\text{revert}} \;\gtrsim\; \tfrac{1}{3}\, D_{\text{core}}, \qquad D_{\text{core}} \le \texttt{CORE\_SIZE} \times \text{MaxEB}
$$

*In plain English:* the more ETH the 6,144 core seats hold, the more an attacker must burn; the per-seat cap limits that.

*Worked numbers (this note's arithmetic).*

| Scenario | Core stake | One third |
|---|---|---|
| Full core at 2,048 ETH (today's cap) | $6{,}144 \times 2{,}048 = 12{,}582{,}912$ ETH | about 4.2 M ETH, the EIP's figure |
| Full core at 8,192 ETH | $6{,}144 \times 8{,}192 \approx 50.3$ M ETH, above all stake | bounded by total stake |
| Ethlabs "Low" consolidation (8,192 cap, 7,168 core seats) | about 26.6 M ETH | about 8.9 M ETH, the post's "about 8.8M" |
| All 44.4 M ETH voting (today) | 44.4 M ETH | about 14.8 M ETH; the post says "about 14.3M" |

Ethlabs' comparison table also says "~4M ETH vs 14M today", next to the 8.8 M ETH in its text; earlier vault notes called this inconsistent. The ~4 M figure matches a full core at *today's* 2,048 ETH cap (the EIP's 4.2 M), while 8.8 M matches the Low scenario under the raised 8,192 ETH cap, so the two likely describe different caps. The post does not show its arithmetic, so this reading is this note's inference.

Two consequences follow:

- **Concentration.** Ranking by balance hands the core to large operators. Ethlabs' example: a staker with 10% of today's stake would hold 16.6% of attesting stake in the Low scenario ([Ethlabs](https://ethlabs.org/writings/pq-orbit.html)). EIP-8558's security section says fork-choice censorship resistance "may be weaker while the core is more concentrated".
- **Churn shrinks with the core.** Activation, exit and consolidation limits are computed from attesting-set stake, so if that set holds under about 2.2 million ETH, consolidation churn falls to at most 32 ETH and new consolidations are rejected. The [[Weak Subjectivity and Checkpoint Sync|weak-subjectivity]] period is computed from core stake plus core entry churn ([EIP-8558](https://eips.ethereum.org/EIPS/eip-8558)).

### Rotation vs a Sampled Heartbeat Committee

Rotation and sampling both shrink the voter set, but they answer different questions. Rotation keeps most of the weight fixed so a fixed-set protocol stays safe; sampling replaces the committee every slot and changes the protocol to match.

| | Ranked core (EIP-8558) | Orbit seats (EIP-8558) | Heartbeat committee ([[Decoupled Consensus and Heartbeat Committees\|decoupled]]) | Gasper today |
|---|---|---|---|---|
| Who | Top 6,144 by balance | 2,048 uniform from the rest | About 512 seats, VRF-sampled by stake each slot | All validators, 1/32 per slot |
| Changes | Slowly, by churn budget | Every epoch | Every slot | By activation and exit churn |
| Vote weight | Effective balance | Zero for safety | One vote per seat | Effective balance |
| Fork choice | LMD-GHOST over core votes | Not counted | Goldfish with vote expiry | LMD-GHOST over all votes |
| Finality | FFG over core, 2/3 of core | Not counted | Separate full-set gadget | FFG over all, 2/3 |
| Aggregation needed | No | No | No on the heartbeat; yes for the gadget | BLS aggregation |
| Slashable on conflicting finality | About 1/3 of core stake | None | 1/3 of all stake, via the gadget | 1/3 of all stake |

The decoupled heartbeat gives each seat one vote so that a few large balances can't dominate a small committee, and it relies on Goldfish's vote expiry so that weight can't pile up across rotating committees. EIP-8558 does the opposite: it weights by balance and makes the voting set change so slowly that LMD-GHOST's fixed-set analysis still applies. Ethlabs calls pq-orbit temporary, to be replaced once leanVM can aggregate full-set votes, "possibly together with pq-dc in one step" ([Ethlabs](https://ethlabs.org/writings/pq-orbit.html)).

## ***Where It Is Now***

---

*As of December 25, 2026, PQ Orbit is a draft EIP running on its first devnet and the chosen lead change for Izar, Ethereum's first post-quantum consensus fork. Its seat counts are still moving and the fork has no date.*

- **The proposal (Dec 10).** Ethlabs (Caspar Schwarz-Schilling, with Francesco and Barnabé) targets Q1 2027 for pq-orbit, about one quarter ahead of pq-gasper (which waits on leanVM, ready March to July 2027) and ahead of pq-dc (about Q4 2027). Its example used 7,168 core and 1,024 orbit seats and a max effective balance of 8,192 ETH, and claimed "60-80% of today's economic security in any given epoch" ([Ethlabs](https://ethlabs.org/writings/pq-orbit.html); [Magicians](https://ethereum-magicians.org/t/the-fastest-path-to-pqai-consensus-pq-orbit/30718)). The post did not say plainly whether orbit votes count for finality; the EIP counts only core votes.
- **The EIP (Dec 11 to 16).** EIP-8558 was opened on December 11 and published as a draft on December 15 with 6,144 core and 2,048 orbit seats. A December 12 revision dropped validator registrations not finalized at the upgrade, changed fork-choice weighting around the upgrade and added attester-slashing limits ([pq.ethereum.org](https://pq.ethereum.org/updates/)).
- **Seat counts in flux (Dec 15).** The experimental consensus-specs pq-orbit branch uses 7,168 core and 1,024 orbit seats. An open EIP revision (PR 12933) would adopt those counts, add a 128-signature per-block cap for the orbit group, and drop the raise to 8,192 ETH; the only 8,192 ETH proposal on the tracker is then the separate EIP-8561. The revision was not merged as of the tracker's December 18 update ([pq.ethereum.org](https://pq.ethereum.org/updates/)).
- **Devnets.** Four clients finalized together in local orb-devnet-0 tests on December 16; the public orb-devnet-0 produced blocks and finalized on December 17 (genesis 00:04:48 UTC). orb-devnet-1 (PQ Orbit with GossipSub transition tests) is drafted with no launch date. Izar is the shared spec base for both PQ designs ([pq.ethereum.org](https://pq.ethereum.org/updates/)).
- **Decision.** ACDC #193 (Dec 10) left the choice between PQ Gasper and PQ Orbit open. ACDC #194 on December 22 named PQ Orbit the lead change for the Izar fork and agreed to stage Izar in two upgrades; final parameters and the activation date are open. consensus-specs v1.7.2 (December 23) added it with 7,168 core and 1,024 sampled seats, not the published EIP's 6,144 and 2,048 ([pq.ethereum.org](https://pq.ethereum.org/updates/); [[Decoupled Consensus and Heartbeat Committees]]).
- **Pushback in the thread (Dec 10 to 15).** dschawid argued orbit votes add almost no FFG or fork-choice weight, so the core alone carries safety. jdetychey and Swarles disputed the claim that censorship resistance "remains as high as it is today", Swarles calling the 60-80% wording "very misleading". pipavlo82 and chugarchugarr raised XMSS signing-state reuse across backups and failover ([[Stateful Signature Key Management for Validators]]). fradamt replied that the solo-staker tail carries little attestation weight anyway: a 10% tail only moves the majority threshold from 50% to 45% of stake "in the core framing" ([Magicians](https://ethereum-magicians.org/t/the-fastest-path-to-pqai-consensus-pq-orbit/30718)).
- **Orbit SSF itself** (the single-slot-finality design) remains a research proposal; nothing in the sources read schedules it.

## ***Trade-offs & Open Problems***

---

*Every lever here trades one of three things against the others: stake behind finality, openness to small stakers, and protocol simplicity. EIP-8558 picks simplicity and speed, and pays in finality stake until consolidation catches up.*

| Choice | Gains | Costs |
|---|---|---|
| Rank core by balance | Most stake per signature; simple | Hands safety to large operators; weaker fork-choice censorship resistance while concentrated |
| Uniform orbit, no safety weight | Small validators keep earning, proposing and proving liveness | They no longer help defend the head or finality |
| Reward multiplier for orbit | Equal expected yield per ETH | Yield variance for small stakers (about 6% a year at today's count, about 2% at 100,000 validators) |
| Raise MaxEB to 8,192 ETH | Core can hold about 50 M ETH | Larger single validators; dropped from EIP-8558 in the open revision |
| Slow core churn | Small safety decay | Slow to admit new large stakers; consolidations stall if attesting stake is small |

- **How much finality is enough?** The EIP says economic finality "should be measured before scheduling the fork"; at today's cap it is about 4.2 M ETH, under a third of today's.
- **Orbit selection is grindable.** The orbit seed comes from RANDAO, so proposers can withhold blocks to bias it, as for committees today ([[Verifiable Delay Functions and Randomness Beacons]]).
- **Griefing and pay.** Paying orbit validators in lumps changes who loses what under the withholding attacks in [[Incentive Attacks on Ethereum Consensus]]; how anti-correlation penalties should treat rarely drawn validators is open ([[Validator Reward Design and Anti-Correlation Penalties]]).
- **Consolidation incentives.** aelowsson asked whether pq-orbit needs an individual consolidation incentive like Orbit SSF's; no author answer appears in the thread ([Magicians](https://ethereum-magicians.org/t/the-fastest-path-to-pqai-consensus-pq-orbit/30718)).
- **Two transitions.** If PQ Orbit ships first, decoupled consensus or PQ Gasper follow later, so validators and tools change consensus twice.
- **The fork boundary.** Pending pre-fork BLS deposits are processed without a signature check, so an attacker's deposit can take a validator's credentials; the EIP says that validator is exited and both deposits are withdrawn to the attacker ([EIP-8558](https://eips.ethereum.org/EIPS/eip-8558)).
- **Signing state.** XMSS keys are stateful, and EIP-8558 lets the signer use any leaf, so nothing on chain catches a repeat. Reusing a leaf through backups, migrations or two signers on one key leaks enough of that leaf to make forgery feasible ([[Stateful Signature Key Management for Validators]]).

## ***Resources***

---

*Primary sources first: the Casper FFG paper and spec notes for the safety bound, the ethresear.ch proposals for the designs, and the EIP plus the Ethereum Foundation's PQ tracker for December 2026 status.*

**Foundations**
- [Casper the Friendly Finality Gadget](https://arxiv.org/pdf/1710.09437): Buterin and Griffith, 2017 (v4, 2019). Dynasties, forward and rear sets.
- [Weak Subjectivity in Eth2.0](https://notes.ethereum.org/@adiasg/weak-subjectvity-eth2): Aditya Asgaonkar. Safety decay, $1/3 - D$.
- [Consensus specs, weak subjectivity](https://ethereum.github.io/consensus-specs/electra/weak-subjectivity/): `SAFETY_DECAY` and the period formula.

**Designs**
- [Simplified Active Validator Cap and Rotation Proposal](https://ethresear.ch/t/simplified-active-validator-cap-and-rotation-proposal/9022): Buterin, March 2021.
- [Sticking to 8192 signatures per slot post-SSF](https://ethresear.ch/t/sticking-to-8192-signatures-per-slot-post-ssf-how-and-why/17989): Buterin, December 2023.
- [Orbit SSF](https://ethresear.ch/t/orbit-ssf-solo-staking-friendly-validator-set-management-for-ssf/19928): fradamt, June 2024.
- [Vorbit SSF](https://ethresear.ch/t/vorbit-ssf-with-circular-and-spiral-finality-validator-selection-and-distribution/20464): Anders Elowsson, September 2024.
- [Orbit SSF in Practice](https://ethresear.ch/t/orbit-ssf-in-practice/20943): Giulio2002, November 2024.
- [Consentrifuge](https://rig.ethereum.org/post/consentrifuge): Anders Elowsson, February 2025 (abstract page).
- [Paths to SSF revisited](https://ethresear.ch/t/paths-to-ssf-revisited/22052): barnabé, March 2025.
- [LMD GHOST with ~256 validators and a fast-following finality gadget](https://ethresear.ch/t/lmd-ghost-with-256-validators-and-a-fast-following-finality-gadget/22856): Buterin, August 2025, with aelowsson's reply.

**PQ Orbit (December 2026)**
- [pq-orbit](https://ethlabs.org/writings/pq-orbit.html): Ethlabs, December 10, 2026; [discussion thread](https://ethereum-magicians.org/t/the-fastest-path-to-pqai-consensus-pq-orbit/30718).
- [EIP-8558: Post-Quantum Orbit Consensus](https://eips.ethereum.org/EIPS/eip-8558): D'Amato and Terence, draft, created December 11, 2026.
- [Post-quantum Ethereum updates and decisions](https://pq.ethereum.org/updates/): devnets, revisions and call outcomes, read December 25, 2026.

## ***Related Notes***

---

*Where the pieces come from and what competes with this design.*

- [[Proof-of-Stake Consensus]] — Gasper, Casper FFG, committees and how Ethereum changes its validator set today.
- [[Weighted and Dynamic Quorums]] — stake-weighted quorums; the core is a weighted quorum with a seat cap.
- [[Accountability and BFT Forensics]] — why overlapping quorums make conflicting finality slashable.
- [[Reconfiguration]] — the crash-fault version of changing who votes without losing overlap.
- [[Decoupled Consensus and Heartbeat Committees]] — the per-slot sampled alternative and PQ-DC.
- [[Post-Quantum Signature Aggregation]] — why signatures can't be aggregated yet; leanXMSS and leanVM.
- [[Hash-Based One-Time and Few-Time Signatures]] — XMSS and the stateful-signature risk.
- [[Stateful Signature Key Management for Validators]] — keeping those keys safe through restores, client switches and failover.
- [[One-Round BFT Finality]] — single-slot finality, the original reason to cap voters.
- [[Fast Confirmation Rules]] — fast confirmation, which EIP-8558 restricts to core votes.
- [[Inactivity Leak Attacks and Partition Safety]] — what happens when the core can't reach 2/3.
- [[Incentive Attacks on Ethereum Consensus]] and [[Validator Reward Design and Anti-Correlation Penalties]] — reward rules that the orbit multiplier changes.
- [[Weak Subjectivity and Checkpoint Sync]] — the period EIP-8558 recomputes from core stake.
- [[Verifiable Delay Functions and Randomness Beacons]] — RANDAO, which seeds orbit draws.
- [[Proposer Boost and Reorg Attacks]] and [[Reorg-Resilient Fork Choice]] — why committees that rotate quickly can be dangerous for LMD-GHOST.
