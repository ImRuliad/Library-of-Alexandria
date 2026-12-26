---
aliases:
  - Reorg Resilience
  - View-Merge
  - View Merge
  - Bouncing Attack
  - Unrealized Justification
  - Available Attestation
  - 2-Prop
tags:
  - distributed-systems
  - frontier
  - consensus
  - blockchain
  - ethereum
  - proof-of-stake
  - fork-choice
  - synchrony
status: complete
sources:
  - https://ethresear.ch/t/analysis-of-bouncing-attack-on-ffg/6113
  - https://ethresear.ch/t/prevention-of-bouncing-attack-on-ffg/6114
  - https://eth2book.info/bellatrix/part3/forkchoice/phase0/
  - https://eth2book.info/latest/part3/forkchoice/phase0/
  - https://notes.ethereum.org/@djrtwo/2023-fork-choice-reorg-disclosure
  - https://github.com/ethereum/pos-evolution/blob/master/pos-evolution.md
  - https://ethresear.ch/t/view-merge-as-a-replacement-for-proposer-boost/13739
  - https://arxiv.org/abs/2209.03255v2
  - https://arxiv.org/pdf/2302.11326
  - https://arxiv.org/html/2411.00558v1
  - https://ethresear.ch/t/integrating-3sf-with-epbs-focil-and-peerdas/22909
  - https://arxiv.org/html/2601.03862v1
  - https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/24527
  - https://arxiv.org/html/2512.20715v2
  - https://eprint.iacr.org/2025/097.pdf
  - https://arxiv.org/html/2602.11147
  - https://ethresear.ch/t/staircase-attack-ii-in-ethereum-pos/22099
  - https://www.ndss-symposium.org/wp-content/uploads/2026-s281-paper.pdf
  - https://notes.ethereum.org/@vbuterin/single_slot_finality
  - https://ethereum.github.io/consensus-specs/specs/gloas/fork-choice
  - https://eth2book.info/latest/part2/consensus/issues
  - https://blog.lambdaclass.com/finality-in-leanconsensus-how-ethlambda-implements-3sf-mini/
  - https://ethresear.ch/t/timing-the-head-in-ethereum-pos/25766
created: 2026-12-19
updated: 2026-12-25
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Reorg Resilience Means|What Reorg Resilience Means]]
    - [[#Two Attack Surfaces: Weight and Filter|Two Attack Surfaces: Weight and Filter]]
    - [[#Why Views Diverge|Why Views Diverge]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Bouncing Attack|The Bouncing Attack]]
    - [[#Worked Example: Two Bounces|Worked Example: Two Bounces]]
    - [[#The 2019 Fix and Why It Was Removed|The 2019 Fix and Why It Was Removed]]
    - [[#Unrealized Justification and Pulled-Up Tips|Unrealized Justification and Pulled-Up Tips]]
    - [[#Does Today's Filter Close Bouncing?|Does Today's Filter Close Bouncing?]]
    - [[#Filter-Side Attacks Since 2023|Filter-Side Attacks Since 2023]]
    - [[#View-Merge|View-Merge]]
    - [[#Worked Example: An Ex-Ante Reorg Under View-Merge|Worked Example: An Ex-Ante Reorg Under View-Merge]]
    - [[#Vote Expiry: Goldfish and RLMD-GHOST|Vote Expiry: Goldfish and RLMD-GHOST]]
    - [[#Available Attestation|Available Attestation]]
    - [[#2-Prop: Two Proposers per Slot|2-Prop: Two Proposers per Slot]]
    - [[#Side by Side|Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*A fork choice is "reorg resilient" if a block from an honest proposer, published on time, can never be knocked out of the chain. Ethereum's fork choice is not, and has been patched rule by rule since 2019. Every design that would make it resilient by construction has the same core trick, freezing votes and merging views, and none has shipped.*

- **The property.** Reorg resilience: "any honest proposal B from a slot t is always in the canonical chain of all active validators" ([RLMD-GHOST, arXiv 2302.11326](https://arxiv.org/pdf/2302.11326)). Goldfish puts it as "honestly produced blocks are guaranteed inclusion in the ledger" ([arXiv 2209.03255](https://arxiv.org/abs/2209.03255v2)).
- **Two ways to break it.** Attacks either change how much *weight* a branch has (ex-ante, sandwich and balancing attacks on [[Proposer Boost and Reorg Attacks|LMD-GHOST]]) or change which branches the fork choice is even *allowed* to consider (bouncing, unrealized justification, justification withholding and staircase attacks on the Casper FFG filter) ([Zhang et al., ePrint 2025/097](https://eprint.iacr.org/2025/097.pdf)).
- **The filter side was patched twice.** The 2019 *bouncing attack* let a sub-third staker stall finality by flipping honest validators between two justified checkpoints ([nrryuya](https://ethresear.ch/t/analysis-of-bouncing-attack-on-ffg/6113)). The fix, `SAFE_SLOTS_TO_UPDATE_JUSTIFIED` = 8, was removed in the 2023 Capella fork-choice fixes because attackers could "still ... split views around" it; *unrealized justification* and "pulled-up" tips replaced it ([2023 disclosure](https://notes.ethereum.org/@djrtwo/2023-fork-choice-reorg-disclosure)).
- **The weight side has a patch, not a fix.** [[Proposer Boost and Reorg Attacks|Proposer boost]] (40%) blocks cheap ex-ante reorgs but can be weaponized and breaks below 40% participation. **View-merge** (fradamt, Sep 2022) replaces it: attesters freeze their view before the slot ends, and the next proposer ships the votes it saw so every honest attester votes on the same view ([ethresear.ch](https://ethresear.ch/t/view-merge-as-a-replacement-for-proposer-boost/13739)).
- **Where it is now (Dec 19, 2026).** Mainnet and the Gloas fork choice still use proposer boost ([Gloas fork choice](https://ethereum.github.io/consensus-specs/specs/gloas/fork-choice)). View-merge lives on inside every next-generation design: Goldfish, RLMD-GHOST, 3SF ("with no need for proposer boost", [Zanolini and Saltini, Aug 2025](https://ethresear.ch/t/integrating-3sf-with-epbs-focil-and-peerdas/22909)) and fradamt's decoupled consensus (Mar 2026). Two outside proposals, *available attestation* (0 of 500 honest blocks reorged in a Prysm testbed) and *2-Prop* two-proposer slots, are prototypes or simulations only.

## ***The Problem***

---

*Ethereum's head is chosen by a two-stage rule: filter the block tree by Casper FFG justification, then weigh what's left by LMD-GHOST votes. An attacker who controls when its blocks and votes appear can move either stage, and none of that timing is slashable.*

- **The head is what people act on.** Finality takes 64 to 95 slots on mainnet ([SoK, arXiv 2512.20715](https://arxiv.org/html/2512.20715v2)), so wallets, [[Fast Confirmation Rules|confirmation rules]], [[Based Preconfirmations and Proposer Lookahead|preconfirmations]] and [[Synchronous Composability Across Rollups|rollups]] work at or near the head. A reorg there undoes what people already relied on.
- **Patches interact.** Each known attack got its own rule: a slot window for justification updates (2019), proposer boost (2021), honest reorgs of late blocks (2023), unrealized justification and a two-epoch voting-source rule (2023), Deneb mitigations for the staircase attack (2024) ([eth2book](https://eth2book.info/latest/part3/forkchoice/phase0/); [BunnyFinder, NDSS 2026](https://www.ndss-symposium.org/wp-content/uploads/2026-s281-paper.pdf)). The 2019 window was itself exploitable, and proposer boost enabled the *sandwich reorg* at its first setting ([Zhang et al.](https://eprint.iacr.org/2025/097.pdf)).
- **Goldfish's authors put it bluntly.** LMD-GHOST is brittle after the attacks and patches, which is why they proposed "a drop-in replacement" rather than another patch ([arXiv 2209.03255](https://arxiv.org/abs/2209.03255v2)).
- **The real question.** Can a fork choice guarantee, from its rules alone, that an on-time honest block survives? That needs every honest attester to see what the honest proposer saw, which is a statement about *synchrony*, not about weights.

## ***Foundations***

---

*Three ideas carry the rest: a precise definition of reorg resilience, the split between weight attacks and filter attacks, and why honest validators end up with different views in the first place.*

### What Reorg Resilience Means

The RLMD-GHOST paper's Definition 6, rewritten with its timing ($\Delta$ is the network delay bound, a slot is $3\Delta$ long there) ([arXiv 2302.11326](https://arxiv.org/pdf/2302.11326)):

$$
\forall\, \text{honest proposal } B \text{ in slot } t,\ \forall\, \text{active honest } v,\ \forall\, r \ge 3\Delta t + \Delta:\quad B \in \text{chain}_v(r)
$$

**In plain English:** once one network delay has passed after an honest proposer publishes, every awake honest validator has that block in its chain, and keeps it forever. **Example.** With $\Delta = 4$ s and slot 10 proposed at $3\Delta \cdot 10 = 120$ s, from $124$ s on no honest validator may ever pick a head that excludes that block, however the adversary times its messages.

Related properties:

| Property | Says | Who gets it |
|---|---|---|
| Reorg resilience | Honest on-time blocks are never reorged (under synchrony) | Goldfish, RLMD-GHOST, 3SF, Majorum, available attestation ([3SF](https://arxiv.org/html/2411.00558v1); [Majorum](https://arxiv.org/html/2601.03862v1); [Zhang et al.](https://eprint.iacr.org/2025/097.pdf)) |
| Asynchrony resilience | Blocks proposed before a short asynchronous period stay canonical for validators that were awake through it | RLMD-GHOST for fewer than $\eta - 1$ slots of asynchrony; not Goldfish ([arXiv 2302.11326](https://arxiv.org/pdf/2302.11326)) |
| Dynamic availability | The chain keeps growing safely as validators come and go | See [[Ebb-and-Flow Protocols and Dynamic Availability]] |

Every one of these results assumes synchrony for the reorg-resilience part. The available-attestation paper says why: in asynchrony an adversary "cannot be distinguished from a slow validator" ([Zhang et al.](https://eprint.iacr.org/2025/097.pdf)).

### Two Attack Surfaces: Weight and Filter

Zhang, Li, Lu and Duan sort the known reorg attacks by what they manipulate ([ePrint 2025/097](https://eprint.iacr.org/2025/097.pdf)):

| Class | Mechanism | Attacks | Covered in |
|---|---|---|---|
| Attack-I, type 1 | Make the attacker's branch heavier | Ex-ante reorg, sandwich reorg | [[Proposer Boost and Reorg Attacks]] |
| Attack-I, type 2 | Keep two branches balanced so neither wins | Balancing attack | [[Proposer Boost and Reorg Attacks]], [[Ebb-and-Flow Protocols and Dynamic Availability]] |
| Attack-II | Change which branches survive the FFG filter | Bouncing, unrealized justification reorg, justification withholding, staircase | This note |

```mermaid
flowchart TD
    T[Block tree] --> F{"Filter by justified checkpoint"}
    F -- no --> X[Branch ignored]
    F -- yes --> W[Weigh survivors by latest votes plus proposer boost]
    W --> H[Head]
    A2["Attack-II, move the justified checkpoint or its timing"] -.-> F
    A1["Attack-I, move votes or boost"] -.-> W
```

### Why Views Diverge

Both classes need honest validators to disagree about what they have seen. A proposer or attester chooses when to publish; the network delivers to different nodes at different times; and the fork choice is a function of each node's *local* view. If every honest node had the same set of messages when it voted, an adversary could add weight but could not split honest votes. The designs below differ mainly in how they force views to agree:

- **Proposer boost** does not equalize views; it adds a temporary weight large enough to overrule most disagreement ([[Proposer Boost and Reorg Attacks]]).
- **View-merge** equalizes views: under a delay bound, everything an honest attester counted is already known to the next proposer, who tells attesters exactly what to add ([fradamt](https://ethresear.ch/t/view-merge-as-a-replacement-for-proposer-boost/13739)).
- **Available attestation** proves a block was seen by at least one honest validator before others build on it ([Zhang et al.](https://eprint.iacr.org/2025/097.pdf)).

## ***How We Got Here***

---

*The filter side was attacked first (2019) and fixed last (2023, 2024); the weight side got proposer boost in 2021 and a proper replacement on paper in 2022 that is still waiting for the next protocol.*

```mermaid
timeline
    title Toward a reorg-resilient fork choice on Ethereum
    2019 : Sep, bouncing attack and the safe-slots fix (nrryuya)
    2020 : Jan, a bouncing variant beats the fix when k > 0
    2021 : Nov, proposer boost merged
    2022 : Apr, unrealized justification attacks found
         : Sep, view-merge proposed and Goldfish paper
    2023 : Feb, RLMD-GHOST
         : Capella fork choice fixes remove the safe-slots rule
    2024 : Staircase attack (USENIX Security)
         : Deneb mitigations
         : Nov, 3-slot finality paper
    2025 : Available attestation and staircase attack-II
         : Aug, 3SF integrated with ePBS and FOCIL, no proposer boost
    2026 : Jan, Majorum
         : Feb, 2-Prop and BunnyFinder at NDSS
         : Mar, decoupled consensus with view-merge
         : Dec, Gloas on Hoodi, still proposer boost
```

- **Sep 2019.** nrryuya (Ryuya Nakamura) analyses the bouncing attack, building on Alistair Stewart's observation that FFG "cannot have liveness in eventually/partially synchronous model regardless of the choice of the fork-choice" ([analysis](https://ethresear.ch/t/analysis-of-bouncing-attack-on-ffg/6113)), and proposes switching justified checkpoints only in the first $k$ slots of an epoch ([prevention](https://ethresear.ch/t/prevention-of-bouncing-attack-on-ffg/6114)). The spec adopts it as `SAFE_SLOTS_TO_UPDATE_JUSTIFIED` = 8 ([eth2book, Bellatrix](https://eth2book.info/bellatrix/part3/forkchoice/phase0/)).
- **Jan 2020.** nrryuya finds "a more complicated bouncing condition" that works against the fix when $k > 0$: "Setting k = 0 fixes this, although this condition would be even less likely to be met in practice" ([prevention thread](https://ethresear.ch/t/prevention-of-bouncing-attack-on-ffg/6114)).
- **Nov 2021.** Proposer boost ships against ex-ante reorgs and balancing attacks ([[Proposer Boost and Reorg Attacks]]).
- **Apr 2022 to early 2023.** EF researchers and client teams study "a class of fork choice attacks that were able to cause long reorgs", which exploited that "FFG information is processed on-chain only at epoch boundaries". Fixes were proposed by June 2022, analysed for about seven months, and landed in the Capella fork-choice spec in early 2023; they removed `best_justified_checkpoint` and `SAFE_SLOTS_TO_UPDATE_JUSTIFIED`, "a massive simplification of the fork choice spec" ([2023 disclosure](https://notes.ethereum.org/@djrtwo/2023-fork-choice-reorg-disclosure)).
- **Sep 2022.** fradamt posts view-merge as "a replacement for proposer boost" ([ethresear.ch](https://ethresear.ch/t/view-merge-as-a-replacement-for-proposer-boost/13739)); D'Amato, Neu, Tas and Tse post Goldfish ([arXiv 2209.03255](https://arxiv.org/abs/2209.03255v2)).
- **Feb 2023.** D'Amato and Zanolini's RLMD-GHOST makes vote expiry a dial ([arXiv 2302.11326](https://arxiv.org/pdf/2302.11326)).
- **2024.** The staircase attack (USENIX Security 2024) makes honest validators lose rewards with 29.6% of stake; "mitigated via the Deneb upgrade" ([staircase-II thread](https://ethresear.ch/t/staircase-attack-ii-in-ethereum-pos/22099)). The 3-slot-finality paper, merging work from ESORICS-CBT 2023, PODC 2024 and CSF 2024, builds its fork choice on view-merge and vote expiry ([arXiv 2411.00558](https://arxiv.org/html/2411.00558v1)).
- **2025.** Available attestation ([ePrint 2025/097](https://eprint.iacr.org/2025/097.pdf)); staircase attack-II (Apr 7) ([ethresear.ch](https://ethresear.ch/t/staircase-attack-ii-in-ethereum-pos/22099)); 3SF integrated with ePBS, FOCIL and PeerDAS, using a Freeze phase (Aug 12) ([ethresear.ch](https://ethresear.ch/t/integrating-3sf-with-epbs-focil-and-peerdas/22909)).
- **2026.** Majorum (Jan) ([arXiv 2601.03862](https://arxiv.org/html/2601.03862v1)); 2-Prop (Feb 12) ([arXiv 2602.11147](https://arxiv.org/html/2602.11147)); BunnyFinder at NDSS (Feb) ([paper](https://www.ndss-symposium.org/wp-content/uploads/2026-s281-paper.pdf)); decoupled consensus (Mar 28) ([ethresear.ch](https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/24527)).

## ***How It Works***

---

*First the filter side: bouncing, the window that tried to stop it, and the unrealized-justification rules that replaced the window. Then the weight side: view-merge, vote expiry, and two outside proposals that attack the problem from different angles.*

### The Bouncing Attack

LMD-GHOST starts its walk from the latest justified checkpoint. Bouncing exploits that starting point. The attacker holds $t < n/3$ of $n$ validators' stake and can see honest votes a little before it must commit its own ("mildly rushing") ([nrryuya](https://ethresear.ch/t/analysis-of-bouncing-attack-on-ffg/6113)).

The **bouncing condition** holds when there is a latest justified checkpoint $C$ and a checkpoint $C'$ that is later than $C$, conflicts with it, and is *justifiable* by the attacker alone:

$$
\frac{2n}{3} - t \;\le\; \text{FFGVotes}(C') \;<\; \frac{2n}{3}
$$

**In plain English:** $C'$ already has enough honest votes that the attacker's own votes would push it over two thirds, but not enough to be justified without them. The attacker keeps its votes back, waits until honest validators start building toward justifying something on the other branch, then releases. The fork choice must jump to the branch with the newer justified checkpoint, and honest votes already cast on the old branch become stranded, leaving a new justifiable checkpoint there. The cycle can repeat "forever, bouncing permanently between the two chains preventing any new block from being finalized" ([pos-evolution](https://github.com/ethereum/pos-evolution/blob/master/pos-evolution.md)).

Getting into the condition needs a split to begin with: either saved LMD votes ($t' > n/6$ held back from an earlier epoch) or about two epochs of biased network delay ([nrryuya](https://ethresear.ch/t/analysis-of-bouncing-attack-on-ffg/6113)). The pos-evolution write-up calls these "very exceptional networking conditions" ([pos-evolution](https://github.com/ethereum/pos-evolution/blob/master/pos-evolution.md)). Once in, it needs no further network help.

### Worked Example: Two Bounces

My illustration of nrryuya's condition, not taken from the sources. $n = 99$ units of stake, attacker $t = 30$, honest 69. Two thirds is 66, so a checkpoint is justifiable by the attacker when it has between 36 and 65 honest votes.

| When | What happens | Justified | Honest head branch |
|---|---|---|---|
| Start | $C$ (epoch 3, branch A) justified. A network split earlier left $C'$ (epoch 4, branch B) with 40 honest votes | $C$ | A |
| Epoch 5, first half | 40 honest validators vote for A's epoch-5 checkpoint $C''$ (40 votes, under 66) | $C$ | A |
| Epoch 5, mid | Attacker releases 30 votes for $C'$: $40 + 30 = 70 \ge 66$ | $C'$ (epoch 4 > 3) | B |
| Epoch 5, second half | Remaining 29 honest vote for B's epoch-5 checkpoint $D$ (29 votes). $C''$ is stuck at 40: justifiable, since $40 + 30 \ge 66$, and later than $C'$ | $C'$ | B |
| Epoch 6, mid | Attacker releases 30 votes for $C''$: $70 \ge 66$ | $C''$ (epoch 5 > 4) | A |

Each release flips the honest majority to the other branch partway through an epoch, so neither branch ever gathers 66 honest votes in one epoch, and nothing finalizes. The attacker never signs two conflicting votes for the same epoch, so nothing is slashable.

### The 2019 Fix and Why It Was Removed

nrryuya's fix: a validator adopts a *conflicting* new justified checkpoint only during the first $k$ slots of an epoch; otherwise it parks it as pending until the next epoch boundary ([prevention](https://ethresear.ch/t/prevention-of-bouncing-attack-on-ffg/6114)). The intuition is a lock: honest votes cast after the window are on a branch honest validators had committed to, so a late release can no longer flip them mid-epoch.

| Parameter | Value | Reason |
|---|---|---|
| $k$ | Must be under `SLOTS_PER_EPOCH`/3; vbuterin suggested nearer 1/6 once offline validators are counted | So the attacker cannot get a conflicting checkpoint justified inside the window ([prevention](https://ethresear.ch/t/prevention-of-bouncing-attack-on-ffg/6114)) |
| `SAFE_SLOTS_TO_UPDATE_JUSTIFIED` | $2^3 = 8$ slots, 96 seconds | "the Store's justified checkpoint may not switch branch during at least the last two-thirds of an epoch" ([eth2book, Bellatrix](https://eth2book.info/bellatrix/part3/forkchoice/phase0/)) |

In the worked example, the release in the middle of epoch 5 would be parked until the start of epoch 6, leaving the 29 late voters on branch A, where $C''$ reaches $40 + 29 = 69 \ge 66$ and is justified.

Three problems sank it:

- **The window edge is a new split point.** An attacker that delivers justifying votes to some honest nodes just before slot 8 and to others just after splits them for an epoch. nrryuya's original post flagged this "last-minute delivery", judging it to need near-direct links to tens of thousands of nodes ([prevention](https://ethresear.ch/t/prevention-of-bouncing-attack-on-ffg/6114)); the 2023 disclosure concluded that mitigations "still allow for an attacker to split views around" the mark ([disclosure](https://notes.ethereum.org/@djrtwo/2023-fork-choice-reorg-disclosure)).
- **$k > 0$ had a counterexample** (Jan 2020), and $k = 0$ would never let a validator switch mid-epoch at all ([prevention thread](https://ethresear.ch/t/prevention-of-bouncing-attack-on-ffg/6114)).
- **It was eth2book's verdict too:** the defence was "not effective" against an adversary that can split honest views and was due for removal ([eth2book, Bellatrix](https://eth2book.info/bellatrix/part3/forkchoice/phase0/)).

### Unrealized Justification and Pulled-Up Tips

The Capella fork choice (store fields from consensus-specs PR #3290) attacks the underlying cause: justification was only *realized* at epoch boundaries, so a block whose own votes already justified a checkpoint looked unjustified until the epoch ended ([eth2book](https://eth2book.info/latest/part3/forkchoice/phase0/)).

- **`unrealized_justifications`.** For every block, the store records what justification *would* be after running `process_justification_and_finalization()` on its post-state, via `compute_pulled_up_tip()`.
- **Pulling up.** For a leaf from a *previous* epoch, `get_voting_source()` returns that unrealized checkpoint, "as if the block sat at the first slot of the next epoch". For a current-epoch leaf it returns the realized `current_justified_checkpoint`.
- **The filter.** `filter_block_tree()` keeps a branch if its voting source matches the store's justified epoch, or, through line D, if

$$
\text{voting source epoch} + 2 \;\ge\; \text{current\_epoch}
$$

**In plain English:** a branch stays viable if its FFG source is at most two epochs old, because an honest validator's target is the current epoch and a surround vote needs more room than that. **Example.** In epoch 10, a branch whose latest justification is epoch 8 stays in the race; one stuck at epoch 7 is dropped ([eth2book](https://eth2book.info/latest/part3/forkchoice/phase0/)).

What this fixed:

| Attack | Before Capella | Fix |
|---|---|---|
| Unrealized justification reorg | A first-slot proposer building on a block with unrealized justification could "reorg out a chain of up to nine blocks at the end of the previous epoch" | Pulled-up voting source in the filter |
| Unrealized justification deadlock | The justified checkpoint could move backwards, forcing honest validators to surround-vote or abstain | Same, plus the formal check below |
| Justification withholding | Several consecutive adversarial proposals at an epoch's end withhold blocks that justify a checkpoint, then release them to filter out the honest branch | @potuz's fix ([disclosure](https://notes.ethereum.org/@djrtwo/2023-fork-choice-reorg-disclosure)) |

Sources: [eth2book](https://eth2book.info/latest/part3/forkchoice/phase0/); [2023 disclosure](https://notes.ethereum.org/@djrtwo/2023-fork-choice-reorg-disclosure). The disclosure also widened equivocation handling to ignore validators slashed in the justified state, and Roberto Saltini's team at Consensys formally verified non-self-slashability, an honest viable head, deadlock freedom and irreversible local finality for the new rules ([eth2book](https://eth2book.info/latest/part3/forkchoice/phase0/)).

### Does Today's Filter Close Bouncing?

The sources read here don't answer this directly, and [[Inactivity Leak Attacks and Partition Safety]] lists it as open for the probabilistic-bouncing analysis. My reading of what they do say:

- **Not in general.** Stewart's result is about FFG itself: no fork choice gives FFG liveness under partial synchrony ([nrryuya](https://ethresear.ch/t/analysis-of-bouncing-attack-on-ffg/6113)). Pulled-up tips change *when* a node notices justification, not the rule that the fork choice must follow the highest justified checkpoint, which eth2book says "can also lead to long reorgs in exceptional circumstances" ([eth2book, Part 2](https://eth2book.info/latest/part2/consensus/issues)).
- **The release step still works.** In the worked example, the attacker's votes justify $C'$ the moment they appear in a block; unrealized justification makes nodes react *sooner*, and nothing parks the switch any more.
- **What changed is the entry cost.** Getting into the bouncing condition still needs a split from saved votes or biased delay. The 2023 rules removed the extra split point the window created, and Gasper's inactivity leak eventually ends a long stall (with its own risks, see [[Inactivity Leak Attacks and Partition Safety]]).

So the honest summary is: Ethereum traded a partial, exploitable defence for a simpler filter and accepted that bouncing, like balancing, needs network control to start. A designed-in answer comes from replacing FFG's epoch-scale voting, which is what [[One-Round BFT Finality|single-slot]] and 3-slot designs do.

### Filter-Side Attacks Since 2023

| Attack | Effect | Stake needed | Status |
|---|---|---|---|
| Staircase (USENIX Security 2024) | Withheld attestations stop justification so honest validators lose rewards | 29.6%, every epoch | "Mitigated via the Deneb upgrade" ([thread](https://ethresear.ch/t/staircase-attack-ii-in-ethereum-pos/22099)) |
| Staircase-II (Apr 2025) | Slot-0 block delayed 4 s splits honest targets so neither reaches 2/3 | About 33%, needs Byzantine first-slot proposers in two epochs; 1/9 success | Acknowledged, not addressed ([BunnyFinder](https://www.ndss-symposium.org/wp-content/uploads/2026-s281-paper.pdf)) |
| Selfish mining (BunnyFinder, NDSS 2026) | Withheld blocks released to gain attestation weight, using proposer boost | 13.4% claimed ("by controlling only 13.4% stake"); the paper's printed inequality solves to 40%, not 2/15 (see [[Incentive Attacks on Ethereum Consensus]]) | Fixed in Prysm v4.0.6 via `REORG_PARENT_WEIGHT_THRESHOLD` per the paper ([BunnyFinder](https://www.ndss-symposium.org/wp-content/uploads/2026-s281-paper.pdf)) |
| Pyrrhic victory (BunnyFinder) | Withheld attestations and blocks for incentive damage | Not stated; best tuned instance costs the attacker 5.1% of its rewards and honest validators 19.9% | Acknowledged, not addressed |

The full mechanics, numbers and reward arithmetic are in [[Incentive Attacks on Ethereum Consensus]]. The staircase-II thread is contested: potuz questioned how the unattested slot-0 block becomes canonical and whether the attacker needs more than 33% or slot 1 as well ([thread](https://ethresear.ch/t/staircase-attack-ii-in-ethereum-pos/22099)). BunnyFinder found these by searching for incentive flaws automatically; its authors also wrote available attestation ([BunnyFinder](https://www.ndss-symposium.org/wp-content/uploads/2026-s281-paper.pdf)).

### View-Merge

fradamt's proposal (Sep 21, 2022) keeps LMD-GHOST but changes *which messages each attester counts* ([ethresear.ch](https://ethresear.ch/t/view-merge-as-a-replacement-for-proposer-boost/13739)):

1. **Freeze.** At a view-freeze deadline in slot $n-1$ (9 s in the proposed 3-3-3-3 slot, after attestations at 3 s and aggregates at 6 s), attesters freeze their fork-choice view and cache everything that arrives later.
2. **Proposer keeps listening.** The proposer of slot $n$ does not freeze. It tracks new blocks, aggregates and equivocation evidence, and with its block propagates a signed message referencing the hashes of everything it used that is not already in the block's ancestry.
3. **Merge and vote.** Attesters vote once they have the proposal, the reference message and the referenced items, or at the attestation deadline. Their voting view is their frozen view plus the referenced items.

The key invariant, under the post's assumption that network delay is below the freeze window $\Delta$:

$$
\delta < \Delta \;\Longrightarrow\; \forall\, \text{honest } i:\; V_i^{\text{frozen}}(n-1) \subseteq V_P(n), \quad\text{so}\quad V_i^{\text{vote}}(n) = V_i^{\text{frozen}} \cup \text{ref}(P) = V_P(n)
$$

**In plain English:** anything an honest attester counted before freezing reached the proposer before it proposed, and the proposer tells everyone what else to count, so every honest attester votes on exactly the proposer's view. They all agree with the proposer's choice of head, which is its own block. **Example:** with 3-second phases and real delays under 3 s, a vote an attester saw at 8.9 s of slot $n-1$ reaches the proposer by 11.9 s, before it proposes at 12 s.

What it claims, in the post's words and numbers:

| Question | View-merge | Proposer boost |
|---|---|---|
| Can it be weaponized? | "does not lend itself to be weaponized", it only adds real attestations | Yes: a malicious proposer's boost helps ex-post reorgs |
| Low participation | Compatible with dynamic availability | "the chain becomes completely insecure when the participation drops below 40%" |
| Consecutive adversarial blocks needed for an ex-ante reorg by a $\beta$ adversary | $(1-2\beta)/\beta$ | $\min\big((1-2\beta)/\beta,\ W_P/\beta\big)$ |
| Honest-case extra data | About 32 KB of aggregates per slot | None |
| Worst case | Up to about 2 MB of references, 4 MB of equivocation evidence (512 KB as indices) | None |
| Late-block lever | Lost: it cannot orphan late blocks the way boost does | Used for [[Proposer Boost and Reorg Attacks#Honest Reorgs of Late Blocks|honest reorgs]] |

**Worked check of the ex-ante row.** With $\beta = 0.2$ and boost $W_P = 0.4$: boost needs $\min(0.6/0.2,\ 0.4/0.2) = \min(3, 2) = 2$ consecutive attacker blocks; view-merge needs $3$. That matches the post's example.

**The cap.** To bound the worst case, the post caps references at 256 KB. Filling the cap needs the adversary to withhold about $7/\beta$ slots of aggregates; the resilience condition $(1-\beta)(1-\beta-\beta/7) > \beta$ then tolerates $\beta \approx 0.37$, against about 0.38 uncapped. A 128 KB cap ($3/\beta$ slots) gives about 0.35, "only a minor loss of resilience". Putting references in the block rather than a sidecar would make "the maximum block size being nearly doubled" at 128 KB ([fradamt](https://ethresear.ch/t/view-merge-as-a-replacement-for-proposer-boost/13739)).

**Late blocks.** The post admits the cost: proposer boost lets proposers orphan late blocks and view-merge doesn't; it suggests retroactive proposer rewards instead, which "might not always suffice" ([fradamt](https://ethresear.ch/t/view-merge-as-a-replacement-for-proposer-boost/13739)). That matters because [[Proposer Boost and Reorg Attacks#Timing Games|timing games]] are disciplined today by exactly that lever.

### Worked Example: An Ex-Ante Reorg Under View-Merge

My illustration. One committee of 10 votes per slot, attacker holds 2 ($\beta = 0.2$), freeze at 9 s, delay under 3 s.

```mermaid
sequenceDiagram
    participant Att as Attacker (2 votes)
    participant H1 as Honest attesters, group 1 (4)
    participant H2 as Honest attesters, group 2 (4)
    participant P as Honest proposer, slot n+2
    Note over Att,P: Slot n+1: attacker proposes B on A, hides B and its 2 votes
    Note over H1,H2: 9 s: honest attesters freeze (they hold A only)
    Att->>H1: 10 s: release B and 2 votes (cached, not counted)
    Note over P: P never saw B before 12 s
    P->>H1: 12 s: block C on A, plus reference list (no B)
    P->>H2: 12 s: same
    Note over H1,H2: View = frozen + references, so head is C
    H1->>P: 4 votes for C
    H2->>P: 4 votes for C
```

| Slot $n+2$ vote | Without boost or view-merge | With view-merge |
|---|---|---|
| Group 1 (saw B at 10 s) | B looks heavier (2 votes vs 0), votes B | Votes C (B is cached, not in view) |
| Group 2 | Votes C | Votes C |
| Result | C gets 4, B gets 2 + 4 = 6: C orphaned | C gets 8, B gets 2: C survives |

If the attacker instead releases B *before* 9 s, the delay bound means the proposer sees it too, so C is built on B. That includes the attacker's block but reorgs nothing honest.

### Vote Expiry: Goldfish and RLMD-GHOST

View-merge makes honest votes agree; vote expiry stops the attacker from banking old votes to release later. The details are in [[Ebb-and-Flow Protocols and Dynamic Availability#Better Available Chains: Goldfish, RLMD-GHOST and Vote Expiry|Ebb-and-Flow Protocols]]; the short form:

- **Goldfish** counts only the previous slot's votes and uses message buffering ("also known as view-merge") ([SoK](https://arxiv.org/html/2512.20715v2)). It is reorg resilient, but the SoK calls it impractical because of "the brittle nature of vote expiry during temporary asynchronous periods".
- **RLMD-GHOST** counts votes from the last $\eta$ slots; buffered messages are merged at set points, the proposer merges right before proposing, and voters merge the proposed view before voting. It does not use proposer boost. It is $\eta$-dynamically available and tolerates fewer than $\eta - 1$ slots of asynchrony ([arXiv 2302.11326](https://arxiv.org/pdf/2302.11326)). A large $\eta$ can bring back long-range balancing attacks ([SoK](https://arxiv.org/html/2512.20715v2)).

### Available Attestation

Zhang, Li, Lu and Duan (Shandong and Tsinghua universities) take a different route, borrowed from weak certificates in BFT protocols ([ePrint 2025/097](https://eprint.iacr.org/2025/097.pdf)):

- **Stable blocks.** A block at slot $t$ is *stable* if it includes at least $\vartheta + 1$ attestations for its parent from slot $t-1$, where $\vartheta$ bounds the Byzantine validators in one committee (with high probability). So at least one honest validator saw the parent.
- **Proposing.** If an AA block from slot $t-1$ exists, build on it; otherwise use the fork choice.
- **Fork choice.** Replace HLMD-GHOST with a longest-chain rule over stable blocks among non-filtered chains, ties broken by the later leaf slot: "We do not introduce the concept of weight in this paper."
- **Forwarding.** Attesters attach signed forwarding info for the block they vote on, so blocks shown to only some honest validators spread.
- **Unstable blocks** can be referenced in a field `u` so their transactions are not lost.

$$
\text{stable}(B_t) \iff \big|\{\text{attestations in } B_t \text{ for } \text{parent}(B_t) \text{ from slot } t-1\}\big| \;\ge\; \vartheta + 1
$$

**In plain English:** you may only extend a block that enough of the previous committee vouched for that at least one honest member must have seen it. **Example.** In the paper's testbed, 16,384 validators give committees of $16{,}384 / 32 = 512$, and $\vartheta = 234$ for a $10^{-9}$ failure bound, so a stable block needs 235 parent attestations, about 46% of the committee; the threshold tends to one third as committees grow.

Results in a LAN testbed running modified Prysm v5.0 with 33.3% Byzantine stake, out of 500 honest blocks:

| Attack | Reorged, vanilla | Reorged, AA |
|---|---|---|
| Ex-ante reorg | 34 | 0 |
| Sandwich reorg | 37 | 0 |
| Staircase | 28 | 0 |
| Unrealized justification, justification withholding | 0 | 0 |

Throughput was "almost identical" (about 110 tx/s peak) with about 1,000 changed lines of Prysm. Reorg resilience holds only under synchrony; the authors expect "some problems when migrating our modified protocol to Ethereum" and leave scaling to a million validators as future work ([ePrint 2025/097](https://eprint.iacr.org/2025/097.pdf)).

### 2-Prop: Two Proposers per Slot

Rasheed, Desai and Gujar (IIIT Hyderabad, Feb 12, 2026) target timing games rather than reorgs ([arXiv 2602.11147](https://arxiv.org/html/2602.11147)). They argue proposer boost and honest reorgs do not solve timing games, because proposers can still delay until they collect just enough votes.

- **Two proposers** $P_0, P_1$ per slot build independently. Attesters vote for every valid block received by the deadline and report which arrived first.
- **Confirmation.** If one block reaches $K = \lfloor 2n/3 \rfloor + 1$ attestations it is confirmed; if both do, on-chain randomness picks one.
- **Payment by arrival order.** When both reach $K$, proposer $i$ gets

$$
R_i = \frac{Y_i}{Y_i + Y_{i^+}}
$$

of the reward, where $Y_i$ counts attesters who saw $B_i$ first. **In plain English:** delaying your block makes fewer attesters see it first, which costs you share. **Example (mine).** Of 100 attesters, 70 see $B_0$ first and 30 see $B_1$ first: whichever block is confirmed, $P_0$ gets 70% of the reward.

- **Results.** With identical proposers, not delaying is a Nash equilibrium. In one heterogeneous example, the fast proposer's equilibrium delay drops from 3.4 s to 0, but its utility falls from 1.87 to 0.96 and the slow proposer's from 0.82 to 0.04. Results rest on non-collusion, rational attesters and Gamma-distributed arrivals; no implementation exists.

### Side by Side

| Design | Side it fixes | Core mechanism | Reorg resilient? | Status, Dec 2026 |
|---|---|---|---|---|
| Safe-slots window (2019) | Filter | Switch justified checkpoint only in first 8 slots | No; window edge splittable | Removed in Capella |
| Unrealized justification (2023) | Filter | Pulled-up tips, two-epoch voting source | No; bouncing still needs only a starting split | Mainnet |
| Proposer boost (2021) | Weight | 40% of a committee for the slot's first timely block | No; weaponizable, fails under 40% participation | Mainnet and Gloas |
| View-merge (2022) | Weight | Freeze views, proposer ships references | Close, under synchrony ("arguably as close to reorg resilience as we can get" with committees) | In 3SF and decoupled designs only |
| Goldfish (2022) | Weight | View-merge + 1-slot vote expiry | Yes, under synchrony; not asynchrony resilient | Research |
| RLMD-GHOST (2023) | Weight | View-merge + $\eta$-slot expiry | Yes, under synchrony; survives $< \eta - 1$ slots of asynchrony | Research; basis of SSF and 3SF |
| Available attestation (2025) | Both | Stable blocks with $\vartheta + 1$ parent votes, longest chain | Yes, under synchrony (Theorem 1) | Prysm prototype |
| 2-Prop (2026) | Incentives | Two proposers, pay by arrival order | Not its goal | Simulation |

## ***Where It Is Now***

---

*As of December 19, 2026: mainnet runs proposer boost on top of the 2023 filter, the Glamsterdam fork keeps it, and every proposed successor protocol replaces it with view-merge. Nothing has been scheduled.*

- **Mainnet.** LMD-GHOST with proposer boost at 40%, honest reorgs of late blocks, and the Capella/Deneb filter with unrealized justification ([eth2book](https://eth2book.info/latest/part3/forkchoice/phase0/); [[Proposer Boost and Reorg Attacks]]).
- **Gloas (Glamsterdam).** Keeps proposer boost at 40%, withholds it in one equivocation case, and moves the attestation deadline to 3 s ([Gloas fork choice](https://ethereum.github.io/consensus-specs/specs/gloas/fork-choice)). It forked the Hoodi testnet on Dec 15, 2026 (see [[Enshrined Proposer-Builder Separation]]). View-merge is not in it.
- **3SF.** Zanolini and Saltini's integration with ePBS, FOCIL and PeerDAS (Aug 2025) adds a Freeze phase at $3\Delta$ that "enables the view-merge mechanism" and doubles as the FOCIL and builder-vote cutoff, "with no need for proposer boost"; a rigorous analysis of the interactions "is still pending" ([ethresear.ch](https://ethresear.ch/t/integrating-3sf-with-epbs-focil-and-peerdas/22909)). The 3SF paper defines reorg resilience and gets it from view-merge plus vote expiry ([arXiv 2411.00558](https://arxiv.org/html/2411.00558v1)).
- **Majorum (Jan 2026).** Defines reorg resilience the same way and discards votes "older than one slot" in its TOB-SVD-based fork choice; the parts read do not mention view-merge or proposer boost ([arXiv 2601.03862](https://arxiv.org/html/2601.03862v1)).
- **Decoupled consensus (Mar 28, 2026).** fradamt's design for a ~512-seat committee freezes votes at a deadline and has the proposer's block carry the votes it saw: "Under synchrony, a block from an honest proposer is voted by all honest committee members." Counting only the previous slot's votes "eliminates this problem entirely", and a stabilization gadget covers asynchrony ([ethresear.ch](https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/24527)). The full design, its EIP-8453 draft and the Goldilocks spec are in [[Decoupled Consensus and Heartbeat Committees]].
- **leanConsensus devnets.** The 3SF-mini write-up I read describes FFG-style justification and a two-thirds "safe target" but not how the head rule treats boost or view-merge ([LambdaClass, Apr 14, 2026](https://blog.lambdaclass.com/finality-in-leanconsensus-how-ethlambda-implements-3sf-mini/)), so I can't say whether the devnets run view-merge.

**Why none has shipped.** No source gives an official reason; these are the obstacles the sources name:

| Obstacle | Applies to | Source |
|---|---|---|
| Extra per-slot message (32 KB normally, a 128 to 256 KB cap under attack) and its gossip and validation path | View-merge | [fradamt](https://ethresear.ch/t/view-merge-as-a-replacement-for-proposer-boost/13739) |
| Loses the lever against late blocks and timing games | View-merge | [fradamt](https://ethresear.ch/t/view-merge-as-a-replacement-for-proposer-boost/13739) |
| Brittle under temporary asynchrony | Goldfish | [SoK](https://arxiv.org/html/2512.20715v2) |
| Needs every validator voting every slot | RLMD-GHOST, SSF | [Zhang et al.](https://eprint.iacr.org/2025/097.pdf); [SoK](https://arxiv.org/html/2512.20715v2) |
| Treated as input to a larger redesign: view-merge "may also feed into work on the SSF fork choice" | All | [vbuterin, SSF note](https://notes.ethereum.org/@vbuterin/single_slot_finality) |
| Prototype only, migration problems expected | Available attestation | [Zhang et al.](https://eprint.iacr.org/2025/097.pdf) |

My reading: replacing proposer boost means changing slot structure and gossip, which is most of the cost of a new consensus protocol, so it has been folded into 3SF and the decoupled designs rather than shipped alone, while near-term forks spend their fork-choice budget on ePBS.

## ***Trade-offs & Open Problems***

---

*Reorg resilience is only ever promised under synchrony, and the mechanism that delivers it gives up the tool Ethereum uses against late blocks. The filter side's attacks are mitigated rather than ruled out.*

- **Synchrony is the price.** Every reorg-resilience theorem here assumes bounded delay; RLMD-GHOST buys a little asynchrony tolerance with $\eta$ and pays in dynamic availability ([arXiv 2302.11326](https://arxiv.org/pdf/2302.11326)). The [[Ebb-and-Flow Protocols and Dynamic Availability|ebb-and-flow]] split exists so a finality layer covers the rest.
- **Late blocks without boost.** Under view-merge, a late but valid block that some attesters froze before seeing still competes on votes; the only proposed counter is reward design (retroactive proposer rewards, [distance-weighted head rewards](https://ethresear.ch/t/timing-the-head-in-ethereum-pos/25766) (see [[Validator Reward Design and Anti-Correlation Penalties#Head Votes and Wrong Targets|reward design]]), or [2-Prop](https://arxiv.org/html/2602.11147)). None is tested on mainnet.
- **Freeze deadlines tighten with shorter slots.** View-merge needs delay under each phase; [[Quick Slots and Slot Deadlines|shorter slots]] shrink every phase, and post-quantum signatures grow the messages that must arrive in time ([[Post-Quantum Signature Aggregation]]).
- **Bouncing is open in theory.** No source read proves or disproves bouncing under unrealized justification, and the probabilistic-bouncing odds were computed for the removed window ([[Inactivity Leak Attacks and Partition Safety]]).
- **[[Incentive Attacks on Ethereum Consensus|Incentive attacks]] keep appearing.** Automated search (BunnyFinder) found a selfish-mining strategy it reports at 13.4% and two attacks still unaddressed in 2026 ([NDSS 2026](https://www.ndss-symposium.org/wp-content/uploads/2026-s281-paper.pdf)); these target rewards as much as the head.
- **Committees.** With sampled committees, fradamt calls view-merge "arguably as close to reorg resilience as we can get" rather than full resilience ([ethresear.ch](https://ethresear.ch/t/view-merge-as-a-replacement-for-proposer-boost/13739)); the decoupled ~512-seat committee will need its own analysis.

## ***Resources***

---

*The bouncing posts and the 2023 disclosure for the filter side; fradamt's post and the Goldfish and RLMD-GHOST papers for view-merge; the AA and 2-Prop papers for outside approaches.*

**Filter side**
- [Analysis of bouncing attack on FFG](https://ethresear.ch/t/analysis-of-bouncing-attack-on-ffg/6113) and [Prevention of bouncing attack on FFG](https://ethresear.ch/t/prevention-of-bouncing-attack-on-ffg/6114) (nrryuya, 2019).
- [2023 fork choice reorg disclosure](https://notes.ethereum.org/@djrtwo/2023-fork-choice-reorg-disclosure) (Danny Ryan).
- [eth2book annotated fork choice](https://eth2book.info/latest/part3/forkchoice/phase0/) and its [Bellatrix version](https://eth2book.info/bellatrix/part3/forkchoice/phase0/) with `SAFE_SLOTS_TO_UPDATE_JUSTIFIED` (Ben Edgington).
- [Evolution of the Ethereum PoS consensus protocol](https://github.com/ethereum/pos-evolution/blob/master/pos-evolution.md) (Luca Zanolini).
- [Staircase Attack-II](https://ethresear.ch/t/staircase-attack-ii-in-ethereum-pos/22099) (2025) and [BunnyFinder](https://www.ndss-symposium.org/wp-content/uploads/2026-s281-paper.pdf) (Li et al., NDSS 2026).

**View-merge and vote expiry**
- [View-merge as a replacement for proposer boost](https://ethresear.ch/t/view-merge-as-a-replacement-for-proposer-boost/13739) (fradamt, 2022).
- [Goldfish](https://arxiv.org/abs/2209.03255v2) (D'Amato, Neu, Tas, Tse) and [RLMD-GHOST](https://arxiv.org/pdf/2302.11326) (D'Amato, Zanolini).
- [3-Slot-Finality Protocol for Ethereum](https://arxiv.org/html/2411.00558v1); [Integrating 3SF with ePBS, FOCIL and PeerDAS](https://ethresear.ch/t/integrating-3sf-with-epbs-focil-and-peerdas/22909); [Majorum](https://arxiv.org/html/2601.03862v1); [Unblocking faster finality with decoupled consensus](https://ethresear.ch/t/unblocking-faster-finality-with-decoupled-consensus/24527).
- [SoK: Speedy Secure Finality](https://arxiv.org/html/2512.20715v2); [Single slot finality](https://notes.ethereum.org/@vbuterin/single_slot_finality) (vbuterin).

**Other approaches**
- [Available Attestation](https://eprint.iacr.org/2025/097.pdf) (Zhang, Li, Lu, Duan, 2025).
- [Let Leaders Play Games](https://arxiv.org/html/2602.11147) (Rasheed, Desai, Gujar, 2026).

**Spec**
- [Gloas fork choice](https://ethereum.github.io/consensus-specs/specs/gloas/fork-choice).

## ***Related Notes***

---

*The patch this would replace, the protocols it would live inside, and the attacks on the filter side.*

- [[Proposer Boost and Reorg Attacks]] — the weight-side attacks, proposer boost, honest reorgs and timing games in detail.
- [[Ebb-and-Flow Protocols and Dynamic Availability]] — Goldfish, RLMD-GHOST, Majorum and the decoupled heartbeat as full protocols.
- [[Decoupled Consensus and Heartbeat Committees]] — view-merge and vote expiry on a sampled heartbeat committee, EIP-8453 and Goldilocks.
- [[Inactivity Leak Attacks and Partition Safety]] — probabilistic bouncing and the leak that ends long stalls.
- [[Proof-of-Stake Consensus]] — Gasper, LMD-GHOST and Casper FFG.
- [[One-Round BFT Finality]] — finality in seconds, which would retire most of the filter side.
- [[Fast Confirmation Rules]] — confirmation at the head, which has to account for boost today.
- [[Enshrined Proposer-Builder Separation]] — the Gloas fork choice that keeps boost.
- [[Quick Slots and Slot Deadlines]] — shorter slots and every deadline view-merge would depend on.
- [[Post-Quantum Signature Aggregation]] — why small committees and per-slot message budgets matter for the next fork choice.
- [[Accountability and BFT Forensics]] — why none of these timing attacks is slashable.
- [[Differential Testing of Consensus Clients]] — how fork-choice changes are tested across clients.
- [[Incentive Attacks on Ethereum Consensus]] — staircase, staircase-II, BunnyFinder's attacks and the reward rules they exploit.
- [[Bribery and Commitment Attacks on Consensus]] — reorgs that work by paying or threatening voters, and DAG votes as a reward-side fix.
