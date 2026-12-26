---
aliases:
  - Fast Confirmation Rule
  - FCR
  - Ethereum Fast Confirmation
  - Confirmation Rules
  - Safe Block Tag
  - Safe Head
tags:
  - distributed-systems
  - frontier
  - consensus
  - blockchain
  - ethereum
  - proof-of-stake
  - synchrony
  - bridges
status: complete
sources:
  - https://arxiv.org/abs/2405.00549
  - https://arxiv.org/html/2405.00549v3
  - https://ethereum.github.io/consensus-specs/phase0/fast-confirmation/
  - https://ethereum.github.io/consensus-specs/gloas/fast-confirmation/
  - https://eth2book.info/latest/part3/forkchoice/phase0/
  - https://notes.ethereum.org/@adiasg/safe-head
  - https://eprint.iacr.org/2023/280.pdf
  - https://consensus.ethereum.foundation/themes/fast-confirmation
  - https://blog.ethereum.org/2025/08/29/protocol-update-003
  - https://ethresear.ch/t/fast-confirmation-rule-on-safe-head-in-prysm/22167
  - https://circle.com/blog/exploring-confirmation-rules-for-ethereum
  - https://github.com/ethereum/pm/issues/1982
  - https://eipsinsight.com/calls/fcr/011
  - https://ethereum-magicians.org/t/fast-confirmation-rule-fcr-12-august-4-2026/29050
  - https://investigations.ethpandaops.io/2026-03/fast-confirmation-rule
  - https://investigations.ethpandaops.io/2026-05/fcr-implementation-divergence
  - https://ethpandaops.io/posts/fcr-simulator/
  - https://blog.chainsafe.io/fast-confirmation-in-lodestar/
  - https://github.com/sigp/lighthouse/releases
  - https://github.com/OffchainLabs/prysm/releases/tag/v7.2.0
  - https://docs.gnosis.io/bridges/fast-confirmation-rule
  - https://www.ankr.com/docs/changelog/ethereum-fast-confirmation-2026-10-22/
  - https://www.alchemy.com/docs/ethereum/fast-confirmation-fcr
  - https://docs.chainstack.com/docs/ethereum-fast-confirmation
  - https://www.tokenpost.com/news/technology/49518
  - https://www.dwellir.com/blog/ethereum-safe-block-fast-confirmation
  - https://www.dwellir.com/blog/ethereum-safe-flag-when-to-switch
  - https://cointelegraph.com/news/ethereum-cuts-bridge-times-98-percent-13-seconds-fast-confirmation-rule
  - https://docs.optimism.io/node-operators/reference/op-node-config
  - https://eth-fabric.github.io/website/education/l1-reorgs
  - https://arxiv.org/html/2512.20715v2
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Confirmation Is Not Finality|Confirmation Is Not Finality]]
    - [[#Three Block Tags|Three Block Tags]]
    - [[#Why Depth Means Little in Proof of Stake|Why Depth Means Little in Proof of Stake]]
    - [[#Proposer Boost and the Synchrony Bound|Proposer Boost and the Synchrony Bound]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Safety Inequality|The Safety Inequality]]
    - [[#Worked Example: One Slot or Two|Worked Example: One Slot or Two]]
    - [[#Keeping FFG From Filtering the Block Out|Keeping FFG From Filtering the Block Out]]
    - [[#The Per-Slot Loop and the Fallback|The Per-Slot Loop and the Fallback]]
    - [[#How It Reaches Applications|How It Reaches Applications]]
    - [[#What Changes Under ePBS|What Changes Under ePBS]]
- [[#What Each Kind of User Can Safely Do|What Each Kind of User Can Safely Do]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Ethereum blocks take 13 to 19 minutes to finalize. The Fast Confirmation Rule lets a node say, after about one slot, that a block will stay in the chain, as long as the network delivers votes on time and at most a quarter of the stake is malicious. It needs no fork, ships inside consensus clients, and shows up to applications through the existing `safe` block tag.*

- **What it is.** A *confirmation rule* is a function a node runs on its own view of votes to decide which blocks will remain canonical. The Fast Confirmation Rule (FCR) counts [[Proof-of-Stake Consensus|LMD-GHOST]] head votes for a block and confirms it once its support beats a threshold that already allows for the adversary's stake and for proposer boost ([consensus-specs, phase0 fast-confirmation](https://ethereum.github.io/consensus-specs/phase0/fast-confirmation/)).
- **The guarantee.** If messages from honest validators reach other honest validators by the end of their slot (a delay of under about 8 seconds) and at least 75% of stake is honest, a confirmed block stays in every honest validator's canonical chain ([EF consensus research](https://consensus.ethereum.foundation/themes/fast-confirmation); [Asgaonkar et al., arXiv 2405.00549](https://arxiv.org/html/2405.00549v3)). It is a *synchronous* guarantee with no slashing behind it, unlike finality.
- **The speed.** Best case one slot (12 s); typically 1 to 2 slots. Replaying a year of mainnet data through four clients' code produced zero false confirmations in 5.15 million slot evaluations, with about 96% of slots confirmed within 12 seconds ([ethPandaOps, May 26, 2026](https://ethpandaops.io/posts/fcr-simulator/)).
- **Where it is now (Dec 2026).** In the spec; shipped behind a flag in Lighthouse 8.3.0 (Oct 19, 2026), Prysm 7.2.0 (Sep 2026) and Lodestar; Teku had it merging to master in August with no release found. Gnosis's Ethereum-to-Gnosis bridges have used it since Oct 8, 2026; Ankr's mainnet `safe` tag follows it since Oct 22; QuickNode and Alchemy offer it opt-in. No client enables it by default.

## ***The Problem***
---
*Users want to act on an L1 transaction in seconds, but the only proven guarantee Ethereum gives arrives in minutes. Everything in between has been a guess dressed up as a block count.*

- **Finality is slow by design.** [[Proof-of-Stake Consensus|Casper FFG]] justifies and then finalizes checkpoints one epoch apart, so a block is final roughly 13 to 19 minutes after it is proposed ([Protocol Update 003](https://blog.ethereum.org/2025/08/29/protocol-update-003)). Making finality itself faster means new consensus, which is the long road covered in [[One-Round BFT Finality]].
- **People don't wait.** Exchanges crediting deposits, bridges releasing funds on another chain, and [[Intent-Based Interop and Solvers|solvers]] filling cross-chain intents all act before finality. Most use a "k blocks deep" rule with no formal guarantee; canonical bridges wait about 13 minutes ([Cointelegraph, Mar 18, 2026](https://cointelegraph.com/news/ethereum-cuts-bridge-times-98-percent-13-seconds-fast-confirmation-rule)).
- **The `safe` tag was barely faster than finality.** Since the Merge, asking a node for the `safe` block returned the latest justified checkpoint, which trails the head by about an epoch, 6 to 13 minutes ([Alchemy](https://www.alchemy.com/docs/ethereum/fast-confirmation-fcr)).
- **The ask.** "Receive fast and strong L1 confirmations in 15-30 seconds instead of waiting 13-19 minutes for full finality" was one of the Ethereum Foundation's three UX goals in August 2025, with "provable safety" under stated adversary models ([Protocol Update 003](https://blog.ethereum.org/2025/08/29/protocol-update-003)).

## ***Foundations***
---
*Four ideas: confirmation is weaker than finality and says so; Ethereum's API already has a slot for a middle answer; depth alone says nothing in proof of stake; and the threshold has to beat proposer boost, which is why the rule needs synchrony.*

### Confirmation Is Not Finality

| Property | FFG finality | Fast confirmation | k-deep heuristic |
|---|---|---|---|
| Network assumption | Safe under arbitrary delays (partial synchrony) | Synchrony: honest votes arrive by end of slot | None stated |
| Adversary tolerated | Under 1/3 of stake for safety | At most 25% of stake (spec constant) | None stated |
| What a violation costs the attacker | At least 1/3 of stake slashed ([[Accountability and BFT Forensics|accountable safety]]) | Nothing: a reorg can happen "without any adversarial behavior and without slashing" if synchrony breaks | Nothing |
| Typical latency | 13 to 19 min | 12 to 24 s | $k \times 12$ s |
| Can it move backward? | No | Yes, falls back to finalized | Yes |

Sources: [spec](https://ethereum.github.io/consensus-specs/phase0/fast-confirmation/), [EF research page](https://consensus.ethereum.foundation/themes/fast-confirmation), [Chainstack](https://docs.chainstack.com/docs/ethereum-fast-confirmation). The authors put it plainly: the rule "is not a replacement for the FFG Finalization Rule, but it is rather complementary to it" ([arXiv v3](https://arxiv.org/html/2405.00549v3)). This is the [[CAP and PACELC|availability-versus-safety]] split that the ebb-and-flow literature formalizes ([[Ebb-and-Flow Protocols and Dynamic Availability]]): a protocol cannot be both live under unknown participation and final ([SoK: Speedy Secure Finality, Theorem II.4](https://arxiv.org/html/2512.20715v2)). FCR lives on the available side and borrows the synchrony assumption that side already makes (see [[Failure Models]]).

### Three Block Tags

Ethereum's JSON-RPC lets a caller ask for `latest`, `safe` or `finalized`. The consensus client tells the execution client which block hash is safe and which is finalized on each fork-choice update, so changing what "safe" means is a consensus-client change only: "no hard fork or new JSON-RPC method" ([Dwellir, Sep 7, 2026](https://www.dwellir.com/blog/ethereum-safe-block-fast-confirmation)).

| Tag | Without FCR | With FCR |
|---|---|---|
| `latest` | Current head | Current head |
| `safe` | Latest justified checkpoint, about 32 to 64 blocks behind | Latest fast-confirmed block, usually 1 to 2 blocks behind; equals `finalized` during fallback |
| `finalized` | Finalized checkpoint, 64 to 96 blocks behind | Unchanged |

Source: [Chainstack](https://docs.chainstack.com/docs/ethereum-fast-confirmation).

### Why Depth Means Little in Proof of Stake

In proof of work, each block on top costs energy, so depth measures attack cost. In Ethereum, a block's survival depends on how much stake has voted for it, not on how many blocks sit above it: a chain of blocks nobody voted for can be dropped as easily as one ([Circle Research](https://circle.com/blog/exploring-confirmation-rules-for-ethereum)). So FCR counts votes, which is also why the same idea appears as a "fast optimistic rule" inside single-slot-finality designs ([D'Amato, Zanolini, ePrint 2023/280](https://eprint.iacr.org/2023/280.pdf)).

### Proposer Boost and the Synchrony Bound

[[Proof-of-Stake Consensus|LMD-GHOST]] adds a temporary *proposer boost* to a timely block: 40% of one slot's committee weight. It was 70% in the first implementation (Nov 2021), cut to 33% in May 2022 and raised to 40% a few days later after an off-by-one fix; too high makes ex-post reorgs easy, too low makes ex-ante reorgs and balancing attacks easy ([eth2book](https://eth2book.info/latest/part3/forkchoice/phase0/)). A confirmation rule has to assume the next proposer's boost might be thrown behind a rival, so the boost appears in the threshold. The attacks behind the boost and its honest-reorg use are in [[Proposer Boost and Reorg Attacks]].

Timing: attesters vote 4 seconds into a 12-second slot. If those votes reach every honest node by the end of the slot, the network delay is under 8 seconds; that is FCR's synchrony assumption ([EF research page](https://consensus.ethereum.foundation/themes/fast-confirmation)).

## ***How We Got Here***
---
*Four years from a research note to a production flag: a safe-head rule sketched around the Merge, a paper in 2024, an EF push in 2025, a spec merged and four clients shipping in 2026.*

```mermaid
timeline
    title Fast confirmation on Ethereum
    2022 : Merge, safe tag returns justified checkpoint
    2023 : Simple SSF paper uses a fast optimistic rule (D'Amato, Zanolini)
    2024 : May, FCR paper on arXiv (v2 Nov)
         : Nov, Circle prototype, avg 69 s on mainnet
    2025 : Apr, Prysm experimental safe-head flag
         : Aug, EF Protocol Update 003 targets Q1 2026
    2026 : Mar, 25% threshold merged into spec PR
         : May, ethPandaOps replay, zero false confirmations
         : Sep-Oct, Prysm 7.2.0 and Lighthouse 8.3.0 ship it behind a flag
         : Oct 8, Gnosis bridges go live
```

- **The safe-head note (undated).** Aditya Asgaonkar's HackMD note defines a block as safe if its LMD weight from slot $t$ to the current slot $T$ beats $(T - t + 1)W + W_p + B$, where $W$ is committee weight, $W_p$ proposer boost and $B$ the stake an attacker will sacrifice, assuming under 50% adversarial stake and a 4-second delay bound, and evaluated only 8 to 12 seconds into a slot ([note](https://notes.ethereum.org/@adiasg/safe-head)). The date and its tie to the `safe` tag are not on the page; the link is my inference.
- **The paper (May 2024).** Asgaonkar, D'Amato, Saltini, Zanolini and Zhang proved an LMD-GHOST rule safe and monotone under synchrony, then added FFG checks so a confirmed block can't be filtered out by justification. With the parameters then in force it needed $\beta \lesssim 0.246$ ([arXiv v3](https://arxiv.org/html/2405.00549v3)). arXiv lists v1 (May 1, 2024) and v2 (Nov 7, 2024) on the abstract page; a v4 exists, and on the July 21, 2026 call the team said an updated paper "closely matches the implementation" with proofs in an appendix ([FCR call #11](https://eipsinsight.com/calls/fcr/011)).
- **Circle's prototype (Nov 2024).** Six days of mainnet data, assuming 30% adversarial stake willing to lose 10% to slashing: average confirmation 69 s, and none of 56 observed reorgs touched a confirmed block ([Circle](https://circle.com/blog/exploring-confirmation-rules-for-ethereum)).
- **Prysm's experiment (Apr 2025).** Terence Tsao's `safe-block=fast-confirmation` flag. With a 33% threshold a block could not confirm within one slot (about two slots needed); at 25% it confirmed in under a slot, about 8 s. Over 12 hours: 8 head reorgs, 0 safe-block reorgs, apart from reorgs during initial sync ([ethresear.ch](https://ethresear.ch/t/fast-confirmation-rule-on-safe-head-in-prysm/22167)).
- **The push (Aug 2025 onward).** The EF named Roberto Saltini and Mikhail Kalinin as spec leads and targeted "all consensus layer clients" in Q1 2026 ([Protocol Update 003](https://blog.ethereum.org/2025/08/29/protocol-update-003)). Bi-weekly breakout calls ran from early 2026; the adversarial-threshold change, an underflow fix and a long-standing discrepancy fix merged into the spec PR by the March 17 call ([pm #1982](https://github.com/ethereum/pm/issues/1982)). The last recurring call was Aug 4, 2026 ([FCR #12](https://ethereum-magicians.org/t/fast-confirmation-rule-fcr-12-august-4-2026/29050)).

## ***How It Works***
---
*Each slot, the node checks whether its current confirmed block is still safe and then walks down the canonical chain, confirming each next block whose vote support clears a threshold and whose epoch will not be overruled by FFG. If anything looks wrong, it falls back to the finalized block.*

### The Safety Inequality

For a block $b$ with parent $p$, at current slot $s$, the spec compares $b$'s LMD-GHOST support (stake whose latest vote is for $b$ or a descendant, excluding slashed and equivocating validators) with a threshold ([spec](https://ethereum.github.io/consensus-specs/phase0/fast-confirmation/)):

$$
\text{support}(b) \;>\; \frac{M + P + 2A - D}{2}
$$

- $M$ = maximum possible support: committee weight from slot $p.\text{slot}+1$ to $s - 1$.
- $P$ = proposer boost, 40% of one committee ([eth2book](https://eth2book.info/latest/part3/forkchoice/phase0/)).
- $A$ = adversarial weight: 25% of the committee weight from $b$'s slot to $s - 1$, minus stake already caught equivocating (`CONFIRMATION_BYZANTINE_THRESHOLD = 25`).
- $D$ = a discount for $p$'s own votes cast in empty slots between $p$ and $b$, above the adversarial weight for those slots; zero when $b$ directly follows $p$.

Rearranged, with $D = 0$:

$$
\text{support}(b) - A \;>\; \frac{M + P}{2}
$$

**In plain English:** take away every vote the adversary could have given $b$ and then withdraw; what is left, all honest, must still be more than half of every vote that could exist plus the next proposer's boost. Honest validators who have already voted for $b$ keep voting for it while their messages arrive on time, so that honest majority can only grow; the paper's key lemma is that once honest support passes this bar it does not fall while synchrony holds ([arXiv v3](https://arxiv.org/html/2405.00549v3)). This is a proof sketch in my words, not the paper's. A block is confirmed only if every ancestor back to the last confirmed block also passes.

### Worked Example: One Slot or Two

Let $W$ be one slot's committee weight (total active stake divided by 32). Block $b$ is proposed in slot 100 on a parent from slot 99.

**Checking at slot 101** (votes from slot 100 only):

| Term | Value |
|---|---|
| $M$ (slots 100 to 100) | $1.00W$ |
| $P$ | $0.40W$ |
| $A$ (25% of slot 100) | $0.25W$ |
| Threshold $(M + P + 2A)/2$ | $(1.00 + 0.40 + 0.50)W / 2 = 0.95W$ |

So $b$ is confirmed one slot after its own if **more than 95%** of slot 100's committee voted for it. ethPandaOps used exactly this 95% cut-off as its proxy for own-slot confirmation; 96.9% of 1,074,543 slots from Nov 2025 to Mar 2026 cleared it, falling to 80.4% on Dec 4, 2025, the day of the Fusaka-related network disruption ([ethPandaOps, Mar 24, 2026](https://investigations.ethpandaops.io/2026-03/fast-confirmation-rule)).

**Checking at slot 102** if only 90% voted in slot 100 (two committees now count):

| Term | Value |
|---|---|
| $M$ (slots 100 to 101) | $2.00W$ |
| $P$ | $0.40W$ |
| $A$ (25% of slots 100 to 101) | $0.50W$ |
| Threshold | $(2.00 + 0.40 + 1.00)W / 2 = 1.70W$ |

If 95% of slot 101's committee votes for $b$ or its child, support is $0.90W + 0.95W = 1.85W > 1.70W$, and $b$ confirms one slot late.

**Two consequences you can read straight off the numbers.**
- *A 33% assumption cannot confirm in one slot:* $(1 + 0.4 + 0.66)/2 = 1.03W$ exceeds the whole committee. That is what Prysm measured in 2025 ([ethresear.ch](https://ethresear.ch/t/fast-confirmation-rule-on-safe-head-in-prysm/22167)) and why the spec settled on 25%.
- *A little stake can slow it down:* a validator group holding just over 5% of a committee can withhold its votes and keep support at or below 95%, pushing confirmation to the next slot. This matches the provider guidance that an adversary "with over 5% of stake can delay confirmation by additional slots" ([Dwellir](https://www.dwellir.com/blog/ethereum-safe-block-fast-confirmation)). Delay, not a false confirmation.

### Keeping FFG From Filtering the Block Out

LMD-GHOST only runs from the latest justified checkpoint. A block with strong head votes could still drop out of the canonical chain if a conflicting checkpoint gets justified. So for blocks in the current epoch the spec also requires that the current epoch's target *will* be justified, judged from LMD votes because FFG votes for the epoch are still arriving ([spec](https://ethereum.github.io/consensus-specs/phase0/fast-confirmation/)):

$$
3 \cdot H \;\ge\; 2 \cdot T_{\text{active}}, \qquad H = \big(F - \min(A, F)\big) + \frac{(T_{\text{active}} - W_{\text{so far}}) \cdot 75}{100}
$$

where $F$ is FFG support seen so far, $T_{\text{active}}$ the total active balance and $W_{\text{so far}}$ the committee weight that has already had its turn. **In plain English:** count the honest FFG support already visible, assume the adversary's share of it vanishes, add 75% of the stake that hasn't voted yet, and check that this still reaches two thirds. **Example:** halfway through an epoch with 50% of stake's votes seen and all of them for the target, $H = (0.50 - 0.125) + 0.5 \cdot 0.75 = 0.75$ of stake, and $3 \times 0.75 = 2.25 \ge 2$, so the target will be justified. A separate check says no *conflicting* checkpoint can reach one third.

### The Per-Slot Loop and the Fallback

```mermaid
stateDiagram-v2
    [*] --> Finalized: node starts (confirmed root = finalized)
    Finalized --> Confirmed: next canonical block passes the threshold
    Confirmed --> Confirmed: each slot, advance to latest passing descendant
    Confirmed --> Finalized: confirmed block older than previous epoch, not canonical, or fails epoch-start recheck
    Finalized --> Justified: epoch start, observed justified checkpoint qualifies
    Justified --> Confirmed: descendants pass again
```

- **Once per slot** the client updates its view (after past-slot attestations are applied, before the attestation deadline) and then asks for the latest confirmed block ([spec](https://ethereum.github.io/consensus-specs/phase0/fast-confirmation/)).
- **Fallback.** If the confirmed block is older than the previous epoch, has left the canonical chain, or fails the chain-wide recheck at an epoch boundary, the confirmed root becomes the finalized block. At the next epoch start the rule may restart from the observed justified checkpoint ([spec](https://ethereum.github.io/consensus-specs/phase0/fast-confirmation/); [Chainstack](https://docs.chainstack.com/docs/ethereum-fast-confirmation)). This is the stall-or-reset behaviour Lodestar's docs describe: the signal "can advance, stall, or reset" ([ChainSafe](https://blog.chainsafe.io/fast-confirmation-in-lodestar/)).
- **Restarts.** Only fork-choice state is saved to disk, so a restarted node starts again from finalized; persisting the confirmed root was judged unsafe under the synchrony assumption ([FCR call #11](https://eipsinsight.com/calls/fcr/011)).

### How It Reaches Applications

```mermaid
sequenceDiagram
    participant Net as Gossip network
    participant CL as Consensus client (FCR on)
    participant EL as Execution client
    participant App as App / bridge validator
    Net->>CL: slot 100 block, then attestations by ~4 s
    Note over CL: slot 101 starts: apply slot-100 votes,<br/>run on_fast_confirmation
    CL->>EL: forkchoiceUpdated(head, safe = block 100, finalized)
    App->>EL: eth_getBlockByNumber("safe")
    EL-->>App: block 100 (about 12-24 s after proposal)
    Note over App: act if the action is reversible or<br/>its value fits the synchrony risk
```

Clients also expose a `fast_confirmation` event on `/eth/v1/events` (Lighthouse 8.3.0, Prysm 7.2.0) and Prometheus metrics ([Lighthouse releases](https://github.com/sigp/lighthouse/releases); [Prysm v7.2.0](https://github.com/OffchainLabs/prysm/releases/tag/v7.2.0)).

### What Changes Under ePBS

Glamsterdam's [[Enshrined Proposer-Builder Separation|ePBS]] (Gloas on the consensus side) splits the beacon block from its execution payload. The Gloas spec takes the safe execution hash from the confirmed block's payload bid, because "only the parent payload of a confirmed beacon block is safe" ([Gloas spec](https://ethereum.github.io/consensus-specs/gloas/fast-confirmation/)). Client teams expect `safe` confirmation time to double to two slots after the fork ([FCR call #11](https://eipsinsight.com/calls/fcr/011)).

## ***What Each Kind of User Can Safely Do***
---
*The guarantee is conditional, so the question is not "is it safe?" but "what does it cost me if synchrony breaks today?" Reversible and capped actions can use it; irreversible, uncapped ones should keep waiting for finality.*

| User | Reasonable use of FCR | Keep on `finalized` | Why |
|---|---|---|---|
| Exchange deposits | Show pending, give provisional credit you can claw back | Withdrawals of that credit to other chains | A reversible database row does not make the customer's next action reversible ([Dwellir, Sep 20](https://www.dwellir.com/blog/ethereum-safe-flag-when-to-switch)) |
| Bridges (L1 to other chain) | Release funds after confirmation, with per-transfer limits and a reorg monitor | During forks or instability | Gnosis does exactly this: own nodes per validator, mixed clients, fallback to finality during hard forks, alert if a confirmed block is reorged ([Gnosis docs](https://docs.gnosis.io/bridges/fast-confirmation-rule)) |
| [[Intent-Based Interop and Solvers\|Solvers]] | Price fills on confirmed deposits instead of k-deep guesses | Very large fills | Expected loss is $p_{\text{fail}} \cdot V$; FCR shrinks $p$ but not to zero |
| Rollups that derive from L1 | Derive from confirmed blocks instead of a fixed depth | L2 `finalized` | OP Stack nodes default `--sequencer.l1-confs` to 4 blocks and recommend 4 for verifiers; they still reorg if L1 reorgs deeper ([OP docs](https://docs.optimism.io/node-operators/reference/op-node-config)). FCR could replace the fixed 4 with a vote-based signal; no OP or Arbitrum change to do so was found |
| Based rollups and [[Synchronous Composability Across Rollups\|synchronous composability]] | Nothing new for the head: they must reorg with L1 in real time | – | FCR confirms a block about a slot later, after composability has already been used ([eth-fabric](https://eth-fabric.github.io/website/education/l1-reorgs)); [[Based Preconfirmations and Proposer Lookahead\|preconfirmations]] cover the sub-slot window |
| Optimistic systems | Count a challenge or dispute as landed sooner | The challenge period itself | Censorship, not reorgs, sets the window ([[Optimistic Oracles and Challenge Windows]]) |
| Indexers, UIs | Use `safe` as the display head | – | Track `safe` by hash, not number: it can move backward or change hash at the same height ([Alchemy](https://www.alchemy.com/docs/ethereum/fast-confirmation-fcr)) |

**A rule of thumb for a bridge (my suggestion, not from a source).** A false confirmation needs more than 25% of stake or a broken network, and nobody is slashed for it. So cap value per confirmation window at an amount you'd be willing to lose to a rare synchrony failure, and wait for finality above it. Gnosis's page notes that a separate limits page applies; whether its limits were tuned for FCR was not stated ([Gnosis docs](https://docs.gnosis.io/bridges/fast-confirmation-rule)).

## ***Where It Is Now***
---
*December 2026: the spec is merged, three clients ship it off by default, one bridge and several RPC providers use it on mainnet, and nobody has seen a false confirmation. Teku, Nimbus and Grandine trail, and ePBS will slow it to two slots.*

**Clients (as of Dec 19, 2026)**

| Client | Status | Flag / default |
|---|---|---|
| Lighthouse | Released in 8.3.0 (Oct 19, 2026; rc Oct 1); about 30 ms per slot | `--enable-fast-confirmation`, off by default; advised "only on non-validating beacon nodes" for now ([releases](https://github.com/sigp/lighthouse/releases); [call #11](https://eipsinsight.com/calls/fcr/011)) |
| Prysm | Released in 7.2.0 (notes dated Sep 25, 2026) | `--enable-fast-confirmation`; default not stated, appears opt-in ([v7.2.0](https://github.com/OffchainLabs/prysm/releases/tag/v7.2.0)) |
| Lodestar | Spec tests passing; deployed to a staking environment; announced Jul 6, 2026 | `--chain.fastConfirmation`, "experimental and disabled by default" ([ChainSafe](https://blog.chainsafe.io/fast-confirmation-in-lodestar/)) |
| Teku | Proof of concept, then merging to master in smaller PRs from August, behind an experimental flag; 150 to 200 ms per slot unoptimized | No Teku release through 26.10.3 mentions it ([Teku releases](https://github.com/Consensys/teku/releases/); [call #12](https://ethereum-magicians.org/t/fast-confirmation-rule-fcr-12-august-4-2026/29050)) |
| Grandine | PR open (grandinetech/grandine#656), in the ethPandaOps replay | Not released as far as found |
| Nimbus | Reviewing spec, found edge cases (Apr 2026) | No implementation found |

**Evidence so far.** ethPandaOps replayed mainnet attestations through Lighthouse, Lodestar, Grandine and Teku code (Lighthouse from May 29, 2025; others from Dec 2025 or Jan 2026, to May 20, 2026): no client ever confirmed a block that was not on the finalized chain, across 5.15 million slot evaluations; 95.8% of slots confirmed within 12 s for three clients and 97.4% for Teku ([ethPandaOps](https://ethpandaops.io/posts/fcr-simulator/)). Teku's higher rate came from an extra `parentBlockSupport` discount term not in the spec, which lowered its threshold by about 272k ETH in one example slot; the investigation did not report a fix ([ethPandaOps, May 14, 2026](https://investigations.ethpandaops.io/2026-05/fcr-implementation-divergence)). That is a spec-conformance bug that happened to make Teku *less* safe, which is the case [[Differential Testing of Consensus Clients|differential testing]] exists for.

**Mainnet users**

| Who | Since | What |
|---|---|---|
| Gnosis xDai bridge and Omnibridge | Oct 8, 2026 | Ethereum-to-Gnosis transfers confirm in about 12 s instead of about 13 min; reverse direction unchanged; no contract change ([Gnosis](https://docs.gnosis.io/bridges/fast-confirmation-rule)) |
| Ankr RPC | Oct 22, 2026 | Mainnet `safe` follows FCR on Lighthouse 8.3.1; Sepolia earlier ([Ankr](https://www.ankr.com/docs/changelog/ethereum-fast-confirmation-2026-10-22/)) |
| QuickNode RPC | Nov 4, 2026 (beta) | Opt-in per mainnet endpoint ([TokenPost](https://www.tokenpost.com/news/technology/49518)) |
| Alchemy RPC | Date not stated | Opt-in on request; claims fallback to latest justified when FCR can't advance ([Alchemy](https://www.alchemy.com/docs/ethereum/fast-confirmation-fcr)) |
| Chainstack RPC | Date not stated | Hoodi only; mainnet and Sepolia `safe` still justified ([Chainstack](https://docs.chainstack.com/docs/ethereum-fast-confirmation)) |

No rollup, exchange or Circle product was found to have adopted it. Circle's 2024 post names no plans ([Circle](https://circle.com/blog/exploring-confirmation-rules-for-ethereum)).

**Open decisions.** Whether `safe` should default to finalized rather than justified when FCR is off was debated on the July and August calls without a decision; one reason given was uncertainty over who still reads justified through `safe` ([call #11](https://eipsinsight.com/calls/fcr/011); [call #12](https://ethereum-magicians.org/t/fast-confirmation-rule-fcr-12-august-4-2026/29050)). The August call also noted that "decoupled consensus will eventually deprecate the current FCR" ([call #12](https://ethereum-magicians.org/t/fast-confirmation-rule-fcr-12-august-4-2026/29050)). Glamsterdam, which brings the two-slot slowdown, forked Hoodi on Dec 15, 2026 and is reported for mainnet on Jan 26, 2027 (see [[Proof-of-Stake Consensus]]).

## ***Trade-offs & Open Problems***
---
*FCR buys speed with assumptions that are hard to observe from the outside and carry no penalty when they break. Most open work is about making those assumptions visible, testing that clients agree, and replacing the rule with real fast finality.*

| Trade-off | Upside | Cost |
|---|---|---|
| Synchrony assumption | One-slot confirmation | A long partition or delayed attestations can reorg a confirmed block with no one slashed ([spec](https://ethereum.github.io/consensus-specs/phase0/fast-confirmation/)) |
| 25% adversary bound | Confirms in one slot at 95% participation | Weaker than finality's 1/3; a 5% group can delay it |
| Local, per-node rule | No fork, no protocol change | Two nodes can disagree on `safe`; a `safe` response doesn't say which algorithm produced it ([Dwellir](https://www.dwellir.com/blog/ethereum-safe-flag-when-to-switch)) |
| Falls back instead of failing | Never claims more than it can show | `safe` can move backward; a stalled `safe` looks like a healthy node unless you alert on lag |

- **Incentives under real money.** Historical data can't show what validators would do once confirmations guard large bridge flows; Circle flagged this risk in 2024 ([Circle](https://circle.com/blog/exploring-confirmation-rules-for-ethereum)). An attacker with over 25% of stake who can also delay messages could profit from a false confirmation at no slashing cost.
- **Verification.** An LLM-generated Lean formalization was shared in July 2026; Roberto Saltini cautioned that its link to the model's assumptions must be checked "before claiming formal verification" ([call #11](https://eipsinsight.com/calls/fcr/011)). [[Differential Testing of Consensus Clients|Differential fuzzing]] between client pairs was proposed with no owner ([call #11](https://eipsinsight.com/calls/fcr/011)).
- **Observing synchrony.** A user cannot see whether the assumption held for a given block. Gnosis's per-slot reorg monitor is the only production check found ([Gnosis](https://docs.gnosis.io/bridges/fast-confirmation-rule)).
- **Range sync and restarts.** Clients have seen apparent reversions while syncing or after restarts; Lodestar added a PR to disable FCR during range sync ([call #11](https://eipsinsight.com/calls/fcr/011)).
- **Replacement.** FCR is a bridge to faster finality, not the end state: single-slot or few-slot finality ([[One-Round BFT Finality]]) would give a slashing-backed guarantee in seconds and make FCR largely unnecessary.

## ***Resources***
---
*The spec and the paper for the rule itself; ethPandaOps for evidence; client releases and provider pages for what is deployed.*

- [Fast Confirmation spec, phase0](https://ethereum.github.io/consensus-specs/phase0/fast-confirmation/) and [Gloas changes](https://ethereum.github.io/consensus-specs/gloas/fast-confirmation/): constants, threshold, FFG checks, fallback.
- [A Fast Confirmation Rule for the Ethereum Consensus Protocol](https://arxiv.org/abs/2405.00549) (Asgaonkar, D'Amato, Saltini, Zanolini, Zhang, 2024; [v3 HTML](https://arxiv.org/html/2405.00549v3)): model, lemmas, safety and monotonicity theorems.
- [EF consensus research: Fast confirmation](https://consensus.ethereum.foundation/themes/fast-confirmation): assumptions in one paragraph, talks, short explainer.
- [Safe Block Confirmation Rule note](https://notes.ethereum.org/@adiasg/safe-head) (Asgaonkar): the earlier 50%-adversary rule.
- [eth2book, fork choice](https://eth2book.info/latest/part3/forkchoice/phase0/): proposer boost and its history.
- [ethPandaOps FCR simulator](https://ethpandaops.io/posts/fcr-simulator/), [mainnet analysis](https://investigations.ethpandaops.io/2026-03/fast-confirmation-rule), [implementation divergence](https://investigations.ethpandaops.io/2026-05/fcr-implementation-divergence).
- [Circle Research: Exploring confirmation rules for Ethereum](https://circle.com/blog/exploring-confirmation-rules-for-ethereum): k-deep vs vote-based, mainnet prototype.
- [Prysm safe-head experiment](https://ethresear.ch/t/fast-confirmation-rule-on-safe-head-in-prysm/22167) (Terence Tsao, Apr 2025).
- Breakout calls: [#6](https://github.com/ethereum/pm/issues/1982), [#11](https://eipsinsight.com/calls/fcr/011), [#12](https://ethereum-magicians.org/t/fast-confirmation-rule-fcr-12-august-4-2026/29050).
- Deployment: [Lighthouse releases](https://github.com/sigp/lighthouse/releases), [Prysm v7.2.0](https://github.com/OffchainLabs/prysm/releases/tag/v7.2.0), [Lodestar](https://blog.chainsafe.io/fast-confirmation-in-lodestar/), [Gnosis bridges](https://docs.gnosis.io/bridges/fast-confirmation-rule), [Ankr](https://www.ankr.com/docs/changelog/ethereum-fast-confirmation-2026-10-22/), [Alchemy](https://www.alchemy.com/docs/ethereum/fast-confirmation-fcr), [Chainstack](https://docs.chainstack.com/docs/ethereum-fast-confirmation).
- Operator guidance: [Dwellir: safe tag moves to fast confirmation](https://www.dwellir.com/blog/ethereum-safe-block-fast-confirmation) and [rollout checklist](https://www.dwellir.com/blog/ethereum-safe-flag-when-to-switch).
- [SoK: Speedy Secure Finality](https://arxiv.org/html/2512.20715v2) (Saraswat, Nag, 2026): confirmation, finality and the adaptivity impossibility.

## ***Related Notes***
---
*The consensus FCR reads from, the faster finality that would replace it, and the cross-chain systems that act on it.*

- [[Proof-of-Stake Consensus]] — Gasper, LMD-GHOST, Casper FFG and the finality FCR is measured against.
- [[One-Round BFT Finality]] — Minimmit and the road to slashing-backed finality in seconds.
- [[Failure Models]] — synchrony, partial synchrony and what each assumption buys.
- [[CAP and PACELC]] — the availability-versus-safety split behind ebb-and-flow protocols.
- [[Accountability and BFT Forensics]] — why finality violations are slashable and fast confirmations are not.
- [[Proposer Boost and Reorg Attacks]] — the 40% boost in the threshold, and the reorgs it prevents and enables.
- [[Enshrined Proposer-Builder Separation]] — Gloas, payload bids and the two-slot slowdown.
- [[Based Preconfirmations and Proposer Lookahead]] — sub-slot promises from proposers, a different kind of fast confirmation.
- [[Quick Slots and Slot Deadlines]] — shorter slots, which would shorten every confirmation measured in slots.
- [[Intent-Based Interop and Solvers]] — solvers pricing reorg risk on deposits.
- [[Synchronous Composability Across Rollups]] — rollups that must reorg with L1.
- [[Optimistic Oracles and Challenge Windows]] — where faster L1 confirmation does and doesn't shorten windows.
- [[Prediction Market Resolution]] — paid is not the same as final: exchanges that reversed settled markets.
- [[Succinct Light Clients]] — light clients that follow finalized headers, the slower guarantee FCR sits beside.
- [[Transaction Simulation for Wallet Security]] — why simulating against `safe` doesn't protect a pending transaction from state changes ahead of it.
- [[Cross-Chain Bridge Security]] — (planned) what bridges risk when they act before finality.
- [[Weak Subjectivity and Checkpoint Sync]] — (planned) why restarted nodes fall back to finalized.
- [[Differential Testing of Consensus Clients]] — the mainnet replay that found Teku's extra discount term, and the other ways clients are checked against each other.
- [[Ebb-and-Flow Protocols and Dynamic Availability]] — the theory behind an available head plus a finalized prefix, and the decoupled designs that would replace Gasper.
- [[Bribery and Commitment Attacks on Consensus]] — what happens to head-block confidence if voters are paid rather than honest.
