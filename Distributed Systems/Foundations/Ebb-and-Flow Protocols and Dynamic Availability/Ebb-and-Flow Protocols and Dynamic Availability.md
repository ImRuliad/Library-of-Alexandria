---
aliases:
  - Ebb-and-Flow Protocols
  - Dynamic Availability
  - Availability-Finality Dilemma
  - Sleepy Model
  - Snap-and-Chat
tags:
  - distributed-systems
  - foundations
  - consensus
  - blockchain
  - ethereum
  - proof-of-stake
  - partitions
  - dynamic-participation
status: complete
sources:
  - https://arxiv.org/abs/2009.04987v2
  - https://arxiv.org/pdf/2009.04987v2
  - https://arxiv.org/abs/2006.10698
  - https://eprint.iacr.org/2016/918
  - https://arxiv.org/pdf/2105.06075
  - https://arxiv.org/abs/2209.03255v2
  - https://arxiv.org/abs/2302.11326v1
  - https://arxiv.org/html/2309.05347v2
  - https://arxiv.org/html/2310.11331v3
  - https://arxiv.org/html/2601.03862v1
  - https://arxiv.org/html/2512.20715v2
  - https://ethresear.ch/t/why-ethereum-needs-a-dynamically-available-protocol/24418
  - https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/24527
  - https://blog.lambdaclass.com/finality-in-leanconsensus-how-ethlambda-implements-3sf-mini/
  - https://arxiv.org/pdf/2510.06023
  - https://arxiv.org/pdf/2609.03063
  - https://github.com/ethereum/EIPs/pull/12566
  - https://github.com/NethermindEth/goldfish-destabilization
  - https://ethereum-magicians.org/t/all-core-devs-consensus-acdc-193-december-10-2026/30538
  - https://www.kucoin.com/news/flash/ethereum-researchers-propose-eip-8453-to-shorten-finality-time
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Dynamic Participation and the Sleepy Model|Dynamic Participation and the Sleepy Model]]
    - [[#The Availability-Finality Dilemma|The Availability-Finality Dilemma]]
    - [[#Two Ledgers, One Prefix|Two Ledgers, One Prefix]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Snap-and-Chat: Building an Ebb-and-Flow Protocol From Parts|Snap-and-Chat: Building an Ebb-and-Flow Protocol From Parts]]
    - [[#The Balancing Attack on Gasper|The Balancing Attack on Gasper]]
    - [[#Better Available Chains: Goldfish, RLMD-GHOST and Vote Expiry|Better Available Chains: Goldfish, RLMD-GHOST and Vote Expiry]]
    - [[#Deterministic Sleepy Consensus: TOB-SVD and Majorum|Deterministic Sleepy Consensus: TOB-SVD and Majorum]]
    - [[#Accountability Gadgets|Accountability Gadgets]]
    - [[#Side by Side|Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*No blockchain can keep producing blocks when an unknown number of validators are offline and also never revert a block when the network splits. Ebb-and-flow protocols stop choosing: they run an always-live chain and a slower finalized prefix of it, and give each its own guarantee.*

- **The dilemma.** "No blockchain can be live under dynamic participation and safe under temporary network partitions" ([Neu, Tas, Tse, 2020](https://arxiv.org/abs/2009.04987v2)). Lewis-Pye and Roughgarden prove the same shape for permissionless protocols under partial synchrony: "No protocol is both adaptive and has finality" (Thm 4.1 of [Resource Pools and the CAP Theorem](https://arxiv.org/abs/2006.10698), as quoted in the [SoK on speedy finality](https://arxiv.org/html/2512.20715v2)). It is [[CAP and PACELC|CAP]] for block production.
- **The resolution.** Output two ledgers: an available ledger $\mathsf{LOG}_{da}$ that keeps growing as long as most *awake* validators are honest and the network is synchronous, and a finalized ledger $\mathsf{LOG}_{fin}$, always a prefix of it, that stays safe under partitions with fewer than a third of *all* validators Byzantine. During a partition the finalized ledger "falls behind"; afterwards it catches up ([Neu, Tas, Tse](https://arxiv.org/pdf/2009.04987v2)).
- **Ethereum already has this shape.** Gasper is LMD-GHOST (available) under Casper FFG (finality), see [[Proof-of-Stake Consensus]]. But the same paper showed a *balancing attack* that keeps Gasper's fork choice split, so its available half was never provably dynamically available. Goldfish, RLMD-GHOST, TOB-SVD and Majorum are the line of replacements.
- **Where it is now (Dec 2026).** Mainnet still runs Gasper. Ethereum Foundation researchers published Majorum (Jan 2026, finality in three slots), and two March 2026 posts argue for a fully decoupled design: a small sampled committee running a Goldfish-style "heartbeat" chain plus a separate finality gadget over the whole validator set ([Zanolini](https://ethresear.ch/t/why-ethereum-needs-a-dynamically-available-protocol/24418); [fradamt](https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/24527)). That design is now the EIP-8453 draft, expected after the first post-quantum fork ([[Decoupled Consensus and Heartbeat Committees]]).

## ***The Problem***
---
*Classic BFT stops when too many nodes are missing; longest-chain protocols never stop but never finalize. A public chain wants both behaviours, and they contradict each other.*

- **Validators come and go.** In an open proof-of-stake network, nobody knows how many validators are online right now. A protocol that needs two thirds of all stake to answer halts when a cloud region or a popular client goes down; a CometBFT chain does exactly that ([[Proof-of-Stake Consensus]]).
- **Halting is not free.** Zanolini lists what depends on a chain that keeps moving: DeFi liquidations, rollups, bridges and censorship resistance; real outages have taken participation down to about a third, and Solana's February 2024 halt lasted about five hours ([ethresear.ch, Mar 2026](https://ethresear.ch/t/why-ethereum-needs-a-dynamically-available-protocol/24418)).
- **Never halting has its own price.** A protocol that keeps going with whoever is online cannot tell "half the validators crashed" from "the network split in half". Both halves keep building, and when they reconnect one half's blocks are thrown away ([[Inactivity Leak Attacks and Partition Safety]] is the Ethereum version of this story).
- **Exchanges and bridges need a hard promise.** A block that can revert after a partition heals is not good enough for settlement, so someone has to supply finality on top.

## ***Foundations***
---
*Three ideas: the sleepy model says what "validators come and go" means; the dilemma says you can't have liveness under it and partition safety in one ledger; ebb-and-flow says two nested ledgers can each have one.*

### Dynamic Participation and the Sleepy Model

Pass and Shi introduced the *sleepy model*: honest nodes are either "alert" (online, well connected) or "sleepy" (offline or lagging, for any reason), and the adversary decides who sleeps when. Their protocol, a proof-of-stake longest chain with a PKI, stays secure as long as, at every moment, "the number of alert nodes outnumber corrupt ones" ([ePrint 2016/918](https://eprint.iacr.org/2016/918)). The network is synchronous: a message from an alert node reaches other alert nodes within a known bound $\Delta$.

**Dynamic availability** is the property this buys: the protocol is safe and live whenever a majority of the *currently awake* validators are honest, however many are asleep. Zanolini puts the goal as "Ethereum should keep producing a coherent chain as long as most of the stake that is actually awake is honest" ([ethresear.ch](https://ethresear.ch/t/why-ethereum-needs-a-dynamically-available-protocol/24418)). The [[Failure Models]] note covers synchrony and partial synchrony in general.

| Model | What can go wrong | Typical guarantee |
|---|---|---|
| Classic synchronous BFT | Up to $f$ of a fixed $n$ are Byzantine; everyone else online | Safe and live with $f < n/2$ (signatures) |
| Partial synchrony ([[Byzantine Fault Tolerance|PBFT]]-style) | Unbounded delays until an unknown GST | Always safe, live after GST, with $f < n/3$ |
| Sleepy (synchronous, dynamic participation) | Any number of honest nodes asleep at any time | Safe and live while honest awake > Byzantine awake |

### The Availability-Finality Dilemma

A sleepy-model protocol must make progress when only a few validators are visible, because it cannot rule out that everyone else is genuinely asleep. Put the same protocol in a network partition: each side sees the other side as asleep and keeps going on its own. Two sides that both keep confirming blocks have, by definition, broken safety. So:

$$
\text{live under dynamic participation} \;\Longrightarrow\; \text{not safe under (temporary) network partition}
$$

*In words:* if your protocol keeps going no matter how many validators vanish, a partition will make it disagree with itself. Neu, Tas and Tse state it informally, citing the CAP theorem ([arXiv 2009.04987](https://arxiv.org/pdf/2009.04987v2)); Lewis-Pye and Roughgarden prove a formal version in their *resource pools* framework, which separates "adaptive" protocols (Nakamoto-style, work under unpredictable participation) from protocols with finality (PBFT-style) ([arXiv 2006.10698](https://arxiv.org/abs/2006.10698)).

**Worked example (4 validators, all honest).** A, B, C, D run a sleepy protocol. The network splits {A, B} | {C, D} for an hour. From A's side this looks identical to "C and D fell asleep", which the protocol promised to survive, so A and B keep confirming blocks $x_1, x_2, \dots$. C and D, by the same reasoning, confirm $y_1, y_2, \dots$. When the partition heals, one of the two histories must be abandoned. A protocol that instead waits for 3 of 4 votes stays safe during the split, but on the same evidence it would also stall if C and D had truly crashed. No single rule can do both.

### Two Ledgers, One Prefix

The *ebb-and-flow* answer is to stop asking one ledger to do both. A $(\beta_1, \beta_2)$-secure ebb-and-flow protocol outputs two ledgers to every honest node ([Neu, Tas, Tse, Definition 3](https://arxiv.org/pdf/2009.04987v2)):

$$
\begin{aligned}
&\textbf{P1 (finality):}\ \mathsf{LOG}_{fin}\ \text{is always safe, and live after}\ \max\{\mathrm{GST},\mathrm{GAT}\},\ \text{if adversary} < \beta_1 \cdot n \\
&\textbf{P2 (dynamic availability):}\ \mathsf{LOG}_{da}\ \text{is safe and live under synchrony, if adversary} < \beta_2 \cdot |\text{awake}| \\
&\textbf{Prefix:}\ \mathsf{LOG}_{fin} \preceq \mathsf{LOG}_{da}\ \text{for every honest node at every time}
\end{aligned}
$$

*In words:* the finalized ledger behaves like classic BFT ($\beta_1 = 1/3$ of all validators, works through partitions once the network and participation settle; GAT is a "global awake time" after which honest nodes stay awake), the available ledger behaves like a longest chain ($\beta_2 = 1/2$ of the awake ones, needs synchrony), and the finalized one never contradicts the available one. Both thresholds are optimal for their settings ([arXiv 2009.04987](https://arxiv.org/pdf/2009.04987v2)).

**Worked example (the paper's own numbers).** $n = 100$ validators, $f = 25$ Byzantine. Only 26 honest validators stay awake at the low point, so 51 are awake in total and the adversary holds $25/51 \approx 49\%$ of them, just under half: $\mathsf{LOG}_{da}$ stays safe and live. Finalizing needs 67 votes; with 26 honest awake and the adversary refusing to vote, $\mathsf{LOG}_{fin}$ stalls until enough honest validators wake up, then catches up in one step. The paper's simulation used exactly this setup ($\Delta = 1$ s, longest-chain confirmation depth $k = 20$) ([arXiv 2009.04987](https://arxiv.org/pdf/2009.04987v2)).

## ***How We Got Here***
---
*The two halves were studied separately for decades; the 2020 papers named the dilemma, Ethereum's Gasper turned out to be a flawed instance of the fix, and 2022 to 2026 work has been about building an available half that actually is available.*

```mermaid
timeline
    title Availability vs finality, 2016 to 2026
    2016 : Sleepy model of consensus (Pass, Shi)
    2017 : Casper FFG as a finality gadget on top of a chain
    2020 : Resource pools and the CAP theorem (Jun)
         : Ebb-and-flow protocols and the balancing attack on Gasper (Sep)
         : Beacon chain launches on Gasper (Dec)
    2021 : Accountability gadgets
    2022 : Goldfish (Sep)
    2023 : RLMD-GHOST and vote expiry (Feb)
         : Asynchrony-resilient sleepy TOB, TOB-SVD
    2025 : Optimal good-case latency for sleepy consensus (Oct)
    2026 : Majorum (Jan)
         : Heartbeat and decoupled-finality proposals (Mar)
         : Fully fluctuating sleepy consensus (Sep)
```

- **2016 to 2017.** Pass and Shi formalize the sleepy model and give a PoS longest chain that tolerates any number of sleeping nodes ([ePrint 2016/918](https://eprint.iacr.org/2016/918)). Casper FFG is designed as a gadget that finalizes checkpoints of an underlying chain ([[Proof-of-Stake Consensus]]).
- **2020.** Lewis-Pye and Roughgarden prove the CAP-style dichotomy for permissionless protocols (June, [arXiv 2006.10698](https://arxiv.org/abs/2006.10698)). In September, Neu, Tas and Tse name the availability-finality dilemma, define ebb-and-flow protocols, give the *snap-and-chat* construction, and report an attack on Gasper "in the standard synchronous network model" ([arXiv 2009.04987](https://arxiv.org/abs/2009.04987v2); later IEEE S&P 2021, as cited by [D'Amato and Zanolini](https://arxiv.org/abs/2302.11326v1)). The beacon chain launches on Gasper in December anyway, with patches discussed in [[Proposer Boost and Reorg Attacks]].
- **2021.** The same authors show that dynamically available protocols cannot be accountably safe and add *accountability gadgets* ([arXiv 2105.06075](https://arxiv.org/pdf/2105.06075)).
- **2022 to 2024.** Goldfish proposes "a drop-in replacement for LMD GHOST" that is provably secure in the sleepy model ([arXiv 2209.03255](https://arxiv.org/abs/2209.03255v2)). RLMD-GHOST trades some dynamic availability for resilience to bounded asynchrony ([arXiv 2302.11326](https://arxiv.org/abs/2302.11326v1)). D'Amato, Losa and Zanolini make deterministic sleepy protocols survive short asynchrony ([arXiv 2309.05347](https://arxiv.org/html/2309.05347v2)), and TOB-SVD gets decisions down to one vote in the best case ([arXiv 2310.11331](https://arxiv.org/html/2310.11331v3)).
- **2025 to 2026.** Theory pins down the fastest possible sleepy protocols ([arXiv 2510.06023](https://arxiv.org/pdf/2510.06023)) and removes old restrictions on who may sleep ([arXiv 2609.03063](https://arxiv.org/pdf/2609.03063)); Ethereum researchers publish Majorum and argue for decoupling the two layers completely (see [[#Where It Is Now|Where It Is Now]]).

## ***How It Works***
---
*A generic recipe (snap-and-chat), the attack that showed Gasper isn't one, the family of fork choices built to fix it, and the newer protocols that bake finality in.*

### Snap-and-Chat: Building an Ebb-and-Flow Protocol From Parts

Snap-and-chat composes any dynamically available longest-chain protocol $\Pi_{lc}$ (the paper uses Sleepy) with any partially synchronous BFT protocol $\Pi_{bft}$ (a Streamlet variant; HotStuff and PBFT work "with minor changes") ([arXiv 2009.04987, §III](https://arxiv.org/pdf/2009.04987v2)):

1. **Snapshot.** An honest BFT leader takes a snapshot of its current confirmed $\Pi_{lc}$ chain and proposes it as the BFT block's payload (by reference to the tip, not a copy).
2. **Vote only on what you've confirmed.** An honest node votes for a BFT block only if the snapshot is already confirmed in its own $\Pi_{lc}$ view. This is the one change to the BFT protocol, and it stops the adversary from finalizing a chain honest nodes never saw.
3. **Sanitize into $\mathsf{LOG}_{fin}$.** Flatten the snapshots of the finalized BFT chain into one sequence and keep only the first occurrence of each block.
4. **Sanitize into $\mathsf{LOG}_{da}$.** Put $\mathsf{LOG}_{fin}$ in front of the current $\Pi_{lc}$ chain and sanitize again. The prefix property holds by construction.

```mermaid
flowchart LR
    LC["Longest-chain protocol<br/>(Sleepy)"] -->|"snapshot of confirmed chain"| BFT["BFT protocol<br/>(Streamlet / HotStuff / PBFT)"]
    BFT -->|"flatten + dedupe"| FIN["LOG_fin<br/>safe under partitions, f < n/3"]
    FIN -->|"prefix"| DA["LOG_da = LOG_fin + LC chain, deduped<br/>live under dynamic participation, f < awake/2"]
    LC --> DA
```

**Worked example.** The longest chain is $A \to B \to C \to D \to E$. BFT block 1 finalized a snapshot ending at $B$; BFT block 2 finalized a snapshot ending at $D$. Flattening gives $A, B, A, B, C, D$; keeping first occurrences gives $\mathsf{LOG}_{fin} = A, B, C, D$. Then $\mathsf{LOG}_{da} = $ dedupe$(A, B, C, D, A, B, C, D, E) = A, B, C, D, E$. Now suppose a partition causes the longest chain on one side to reorg to $A \to B \to X$. That side's $\mathsf{LOG}_{da}$ becomes dedupe$(A,B,C,D,A,B,X) = A, B, C, D, X$: the available ledger moved, but the finalized $C, D$ stayed in front of it.

The construction is the generic form of what the Accountability note calls an accountability gadget, and of Gasper's LMD-GHOST plus FFG split ([[Accountability and BFT Forensics]]).

### The Balancing Attack on Gasper

Gasper has the two-ledger shape, but its available half is LMD-GHOST, and the ebb-and-flow paper showed it is not secure even without a partition ([arXiv 2009.04987](https://arxiv.org/pdf/2009.04987v2); restated in [D'Amato and Zanolini](https://arxiv.org/abs/2302.11326v1)):

- **Setting.** Synchronous network, but the adversary chooses message delays up to $\Delta$. The paper argues this is more realistic than the random delays assumed in Gasper's original analysis.
- **Start.** Wait for an "opportune" epoch: the first proposer is adversarial (it equivocates, which is slashable) and each slot has a handful of adversarial validators (about six in the first slot, five in middle slots, three in the last).
- **Keep it going.** Honest validators split between a "left" and a "right" chain. The adversary's withheld votes are released to chosen subsets of honest validators just before they run the fork choice, so each half keeps seeing its own side ahead and the two chains stay tied.
- **Result.** Neither branch gets two thirds, so FFG never finalizes, and the flip-flopping fork choice undermines the available ledger's own safety. For large $n$ any positive adversarial fraction $\beta$ suffices, with roughly probability $\beta$ that a given epoch is opportune.

Ethereum's patch was proposer boost, plus later fixes; the attack and its descendants are covered in [[Proposer Boost and Reorg Attacks]]. The deeper fix, replacing LMD-GHOST, is the next section.

### Better Available Chains: Goldfish, RLMD-GHOST and Vote Expiry

The common idea is **vote expiry**: only recent votes count in the fork choice, so an adversary cannot bank old votes and release them strategically.

- **Goldfish** (D'Amato, Neu, Tas, Tse) is "a drop-in replacement for LMD GHOST" that is secure in the sleepy model with an honest majority of awake validators, gives reorg resilience (honest blocks always make it into the ledger), confirmation latency "independent of the desired security level", supports subsampling validators, and composes with finality or accountability gadgets ([arXiv 2209.03255](https://arxiv.org/abs/2209.03255v2)). Only the previous slot's votes count, and *view-merge* freezes views so honest votes reach the next proposer ([fradamt, ethresear.ch](https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/24527)).
- **The catch.** Expiring votes after one slot means one slot of asynchrony can break Goldfish: it is "reorg resilient but not asynchrony resilient" ([SoK](https://arxiv.org/html/2512.20715v2)).
- **RLMD-GHOST** (D'Amato, Zanolini) makes expiry a dial $\eta$: $\eta = 1$ is a Goldfish variant, $\eta = \infty$ an LMD-GHOST variant. Larger $\eta$ survives longer asynchrony but weakens dynamic availability ([arXiv 2302.11326](https://arxiv.org/abs/2302.11326v1); [SoK](https://arxiv.org/html/2512.20715v2)).

The same trade appears in deterministic form in D'Amato, Losa and Zanolini's $\eta$-sleepy model: a protocol whose votes expire after $\eta$ rounds stays safe through any asynchronous period of $\pi < \eta$ rounds, and heals one slot after it ends; but validators that went to sleep within the last $\eta$ rounds still count, so the tolerable Byzantine fraction falls as churn rises, from the usual 1/3 with no churn to possibly stalling at churn $\geq 1/3$ ([arXiv 2309.05347](https://arxiv.org/html/2309.05347v2)).

$$
\pi < \eta \quad\text{(safety through asynchrony)}\qquad \text{vs.}\qquad \gamma < \beta \quad\text{(churn per } \eta \text{ rounds below the fault budget)}
$$

*In words:* the longer you remember votes, the longer an outage you survive, and the less able you are to follow validators that come and go. **Example.** With $\eta = 4$ rounds, a 3-round network stall is safe; a 5-round stall is not. And if a third of the validators that voted in the last 4 rounds have since gone to sleep, the protocol can stop making progress even with no Byzantine validators at all. Fork-choice details (view-merge, proposer boost's replacements) are in [[Reorg-Resilient Fork Choice]].

### Deterministic Sleepy Consensus: TOB-SVD and Majorum

Goldfish and RLMD-GHOST confirm blocks probabilistically. A second line gives deterministic decisions in the sleepy model:

- **TOB-SVD** (D'Amato, Tran, Saltini, Zanolini) tolerates up to half of the active validators Byzantine and "requires only a single phase of voting per decision in the best case": $6\Delta$ best-case latency, $10\Delta$ expected, versus $16\Delta$/$32\Delta$ for Momose-Ren and $4\Delta$/$14\Delta$ (but 3 voting phases) for Malkhi-Momose-Ren ([arXiv 2310.11331, Table 1](https://arxiv.org/html/2310.11331v3)).
- **Majorum** (D'Amato, Saltini, Vonlanthen, Zanolini, Tran; Jan 2026) turns TOB-SVD into a full ebb-and-flow protocol ([arXiv 2601.03862](https://arxiv.org/html/2601.03862v1)):
  - Slots of $4\Delta$; proposals at $4\Delta t$, votes at $4\Delta t + \Delta$; one voting phase per slot.
  - The fork choice picks the longest chain backed by a majority of (unexpired) voting weight; TOB-SVD's decide phase is dropped for a $\kappa$-deep rule plus *fast confirmation* when more than $2n/3$ vote for the same chain in its proposal slot.
  - Votes carry a Casper FFG-style component: more than $2n/3$ justifies, the next round finalizes. For an honest proposal in slot $t$: fast confirmed in $t$, justified in $t+1$, finalized in $t+2$. The authors say this "reduces optimistic time to finality from 64 slots to 3".
  - Like every ebb-and-flow protocol, it "cannot provide strong safety guarantees during network partitions or extended asynchrony" for the available part; the finalized prefix carries that.

**Lower bounds.** Efron, Neu, Tas and Ren show that in the synchronous sleepy model, 2-round good-case Byzantine broadcast is possible if and only if the corruption fraction is at most $1 - 1/\varphi \approx 0.382$, and 1-round Byzantine agreement iff at most $1 - 1/\sqrt{2} \approx 0.293$ ([arXiv 2510.06023](https://arxiv.org/pdf/2510.06023)). So faster sleepy protocols must give up some of the "half of the awake" budget, the same trade [[One-Round BFT Finality]] describes for classic BFT.

### Accountability Gadgets

Neu, Tas and Tse also proved that a dynamically available protocol cannot be accountably safe: a judge cannot convict anyone after a fork without risking an honest node. Their fix checkpoints the available chain with an accountable BFT protocol, so the checkpointed prefix gets $n/3$ accountable safety ([arXiv 2105.06075](https://arxiv.org/pdf/2105.06075)). The details, and the link between accountable safety and finality, are in [[Accountability and BFT Forensics]].

### Side by Side

| Design | Available half | Finality half | Finality latency | Known weakness |
|---|---|---|---|---|
| Gasper (mainnet) | LMD-GHOST + proposer boost | Casper FFG | 64 to 95 slots, ~12 to 15 min ([SoK](https://arxiv.org/html/2512.20715v2)) | Balancing-style attacks; not provably dynamically available |
| Snap-and-chat | Any longest chain (Sleepy) | Any BFT (Streamlet, HotStuff) | BFT latency on top of $k$-deep confirmation | Longest chain is slow to confirm |
| SSF (D'Amato, Zanolini) | RLMD-GHOST | Partially synchronous gadget | One slot | Two messages per validator per slot; aggregation at scale ([SoK](https://arxiv.org/html/2512.20715v2)) |
| 3SF | Head votes merged with FFG votes | Same vote | 3 slots | Needs fewer signatures per slot ([SoK](https://arxiv.org/html/2512.20715v2)) |
| Majorum | TOB-SVD-style majority fork choice | FFG component in the same vote | 3 slots | Fresh (Jan 2026), proofs in appendices |
| Decoupled heartbeat (EIP-8453, Goldilocks) | Goldfish on a ~256 to 512 sampled committee | Separate gadget over all validators, 2/3 quorum | No official figure; reports cite at least 4× faster than Gasper | Draft spec; Oct 2026 text allowed finalization hiding, fixed Nov 10 ([[Decoupled Consensus and Heartbeat Committees]]) |

## ***Where It Is Now***
---
*As of December 2026, Ethereum mainnet still runs Gasper; the research direction has converged on a fully decoupled available chain plus finality gadget, and the theory of sleepy consensus is still moving fast.*

- **Mainnet: unchanged.** Gasper's LMD-GHOST plus FFG with the inactivity leak as recovery, finality in 64 to 95 slots ([SoK](https://arxiv.org/html/2512.20715v2)). What happens to that design under a long partition is in [[Inactivity Leak Attacks and Partition Safety]]; the probabilistic confirmations that sit between head and finality are in [[Fast Confirmation Rules]].
- **Majorum (Jan 7, 2026).** Five authors, four at the Ethereum Foundation, propose the three-slot ebb-and-flow protocol above, in a "generalized partially synchronous sleepy model" with $f < n/3$ as the standing assumption ([arXiv 2601.03862](https://arxiv.org/html/2601.03862v1)).
- **The heartbeat argument (Mar 17, 2026).** Zanolini argues that the next protocol's first layer must be dynamically available: "a fast available chain — the heartbeat — produced by a small randomly-sampled committee" of about 256 validators per slot, from the Goldfish/RLMD-GHOST family, with a separate finality gadget over the full set that trails it. Post-quantum signatures (~3 KB each) make the small committee matter: 256 signatures are about 768 KB, against about 30,000 attestations per slot today ([ethresear.ch 24418](https://ethresear.ch/t/why-ethereum-needs-a-dynamically-available-protocol/24418); see [[Post-Quantum Signature Aggregation]]). A reply raised eventual state machine replication as an alternative; Zanolini answered that reordering honest blocks invites reorg MEV.
- **Decoupled consensus (Mar 28, 2026).** fradamt argues that today "a large committee (consisting of 1/32 of the whole validator set) attests in every slot, in the critical path", tying slot time to finality time. The proposal: a ~512-seat VRF-sampled committee runs Goldfish; a Majorum prefix plus Goldfish suffix forms a stabilization gadget; FFG justification, then Majorum, then Goldfish form the full fork choice; fast confirmation at $2\Delta$ with 3/4 of the committee ([ethresear.ch 24527](https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/24527)). No finality time in seconds is given yet. The design became the EIP-8453 draft (Oct 21, 2026) and the Goldilocks fork-choice spec; the December 10 consensus call put it after PQ Orbit or PQ Gasper. Details in [[Decoupled Consensus and Heartbeat Committees]].
- **leanConsensus devnets (Apr 2026).** The ethlambda client implements "3SF-mini": LMD-GHOST for the head, FFG-style justification at slot distances that are $\leq 5$, perfect squares or pronic numbers, 4-second slots and about 8 seconds to finality in the happy path ([LambdaClass, Apr 14, 2026](https://blog.lambdaclass.com/finality-in-leanconsensus-how-ethlambda-implements-3sf-mini/)). That is still the coupled design the March posts want to move past.
- **Theory.** Optimal good-case latency for sleepy consensus has irrational thresholds (0.382 and 0.293, [arXiv 2510.06023](https://arxiv.org/pdf/2510.06023)). A September 2026 preprint gets *fully fluctuating* participation, where adversarial nodes may also sleep and corrupted nodes may return to honesty, from only a PKI and a VRF, removing a VDF assumption and the old rule that awake honest nodes must outnumber everyone *ever* corrupted ([Nieto, Efron, Neu, Ren, arXiv 2609.03063](https://arxiv.org/pdf/2609.03063)).

## ***Trade-offs & Open Problems***
---
*The dilemma itself is settled; what's open is how much latency, asynchrony tolerance and bandwidth you give up on each side.*

- **Two answers to "is it final?".** Applications must choose which ledger to read. Wallets and bridges reading the available ledger are exposed to reorgs after any asynchrony; those reading the finalized one wait. [[Fast Confirmation Rules]] exist to fill that gap.
- **Asynchrony versus participation.** Vote expiry makes the available chain dynamically available but fragile to short network stalls; longer memory fixes stalls but stops following churn ($\pi < \eta$ against $\gamma < \beta$).
- **Partitions longer than the gadget's patience.** The finalized ledger is only safe as long as the recovery mechanism (Ethereum's inactivity leak) doesn't drain the other side first: about three weeks for an honest 50/50 split ([[Inactivity Leak Attacks and Partition Safety]]).
- **Speed costs resilience.** One- and two-round sleepy protocols need corruption below 29% or 38% of awake stake, not 50% ([arXiv 2510.06023](https://arxiv.org/pdf/2510.06023)); [[One-Round BFT Finality]] has the partial-synchrony version of the same trade.
- **Committees and stake.** Sampled heartbeat committees save bandwidth but have to map stake to seats ([[Weighted and Dynamic Quorums]]), hide who is on the committee, and keep enough honest members awake.
- **No accountability for the available half.** By the 2021 impossibility, only the checkpointed prefix can be accountably safe ([[Accountability and BFT Forensics]]).
- **Unfinished designs.** The decoupled design now has a draft EIP (EIP-8453, Oct 2026) and a Goldilocks fork-choice spec, but its committee selection, restart conditions and finality timing are still open, and on December 10, 2026 it was moved behind a simpler first post-quantum fork ([[Decoupled Consensus and Heartbeat Committees]]). Majorum's full proofs are in appendices not yet checked by outside reviewers.

## ***Resources***
---
*Start with the ebb-and-flow paper's introduction and the SoK; the March 2026 ethresear.ch posts show where Ethereum is heading.*

**Papers**
- [Ebb-and-Flow Protocols: A Resolution of the Availability-Finality Dilemma](https://arxiv.org/abs/2009.04987v2) (Neu, Tas, Tse, 2020; [PDF](https://arxiv.org/pdf/2009.04987v2)).
- [Resource Pools and the CAP Theorem](https://arxiv.org/abs/2006.10698) (Lewis-Pye, Roughgarden, 2020).
- [The Sleepy Model of Consensus](https://eprint.iacr.org/2016/918) (Pass, Shi).
- [The Availability-Accountability Dilemma and its Resolution via Accountability Gadgets](https://arxiv.org/pdf/2105.06075) (Neu, Tas, Tse).
- [Goldfish: No More Attacks on Ethereum?!](https://arxiv.org/abs/2209.03255v2) (D'Amato, Neu, Tas, Tse).
- [Recent Latest Message Driven GHOST](https://arxiv.org/abs/2302.11326v1) (D'Amato, Zanolini).
- [Asynchrony-Resilient Sleepy Total-Order Broadcast Protocols](https://arxiv.org/html/2309.05347v2) (D'Amato, Losa, Zanolini).
- [TOB-SVD: Total-Order Broadcast with Single-Vote Decisions in the Sleepy Model](https://arxiv.org/html/2310.11331v3) (D'Amato, Tran, Saltini, Zanolini).
- [Majorum: Ebb-and-Flow Consensus with Dynamic Quorums](https://arxiv.org/html/2601.03862v1) (D'Amato, Saltini, Vonlanthen, Zanolini, Tran, Jan 2026).
- [Optimal Good-Case Latency for Sleepy Consensus](https://arxiv.org/pdf/2510.06023) (Efron, Neu, Tas, Ren).
- [Fully Fluctuating Sleepy Consensus from Minimal Assumptions](https://arxiv.org/pdf/2609.03063) (Nieto, Efron, Neu, Ren).
- [SoK: Speedy Secure Finality](https://arxiv.org/html/2512.20715v2) (Saraswat, Nag).

**Posts and explainers**
- [Why Ethereum Needs a Dynamically Available Protocol](https://ethresear.ch/t/why-ethereum-needs-a-dynamically-available-protocol/24418) (Zanolini, Mar 17, 2026).
- [Unblocking faster finality with decoupled consensus](https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/24527) (fradamt, Mar 28, 2026).
- [Finality in leanConsensus: How ethlambda Implements 3SF-mini](https://blog.lambdaclass.com/finality-in-leanconsensus-how-ethlambda-implements-3sf-mini/) (LambdaClass, Apr 14, 2026).

## ***Related Notes***
---
*Where the pieces of this note are worked out in depth.*

- [[CAP and PACELC]] — the general availability-versus-consistency trade this note specializes.
- [[Proof-of-Stake Consensus]] — Gasper, Casper FFG and LMD-GHOST, the deployed ebb-and-flow design.
- [[Inactivity Leak Attacks and Partition Safety]] — what happens to Gasper's finalized ledger in a long partition.
- [[Accountability and BFT Forensics]] — accountability gadgets and why available chains can't name culprits.
- [[Fast Confirmation Rules]] — confirmations between the available head and finality.
- [[Proposer Boost and Reorg Attacks]] — Ethereum's patches for balancing and withholding attacks.
- [[Reorg-Resilient Fork Choice]] — view-merge, Goldfish and RLMD-GHOST as fork-choice designs, and the bouncing attack on the FFG filter.
- [[One-Round BFT Finality]] — the classic-BFT version of trading resilience for speed.
- [[Failure Models]] — synchrony, partial synchrony and what each assumption buys.
- [[Weighted and Dynamic Quorums]] — counting stake rather than nodes in committees.
- [[Post-Quantum Signature Aggregation]] — why vote count per slot drives the heartbeat design.
- [[Quick Slots and Slot Deadlines]] — shortening the slot within today's design, the change decoupling would make easier.
- [[Decoupled Consensus and Heartbeat Committees]] — the decoupled heartbeat-plus-gadget design in depth: seats, fast confirmation, stabilization gadget, EIP-8453 and its status.
