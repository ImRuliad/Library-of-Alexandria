---
aliases:
  - Optimistic Oracles
  - Optimistic Oracle
  - Challenge Windows
  - Challenge Window
  - Challenge Period
  - Dispute Window
  - Liveness Period
  - UMA Optimistic Oracle
  - UMA DVM
  - Data Verification Mechanism
tags:
  - distributed-systems
  - frontier
  - blockchain
  - rollups
  - oracles
  - fault-proofs
  - mechanism-design
status: complete
sources:
  - https://docs.uma.xyz/protocol-overview/how-does-umas-oracle-work
  - https://docs.uma.xyz/protocol-overview/dvm-2.0
  - https://docs.uma.xyz/developers/setting-custom-bond-and-liveness-parameters
  - https://medium.com/uma-project/introducing-umas-optimistic-oracle-d92ce5d1a4bc
  - https://www.openzeppelin.com/news/uma-optimistic-asserter-audit
  - https://www.openzeppelin.com/news/uma-dvm-2-0-audit
  - https://www.openzeppelin.com/news/uma-and-across-incremental-audit
  - https://blog.uma.xyz/articles/how-umas-optimistic-oracle-resolves-osnap-disputes
  - https://anzen.substack.com/p/anzen-x-uma-increased-governance
  - https://blog.uma.xyz/articles/the-economics-of-truth
  - https://blog.uma.xyz/articles/managed-proposers
  - https://blog.uma.xyz/articles/ai-is-helping-us-find-the-truth
  - https://docs.uma.xyz/polymarket-v2-migration/overview
  - https://docs.polymarket.com/concepts/resolution
  - https://goldsky.com/blog/index-prediction-market-outcomes
  - https://www.theblock.co/post/348171/polymarket-says-governance-attack-by-uma-whale-to-hijack-a-bets-resolution-is-unprecedented
  - https://www.theblock.co/post/366507/polymarket-uma-oracle-update
  - https://dev.to/criestefani/polymarkets-disputes-moved-to-umas-managed-oracle-274-of-disputed-proposals-are-reversed-not-31od
  - https://insidetheoddsx.substack.com/p/who-decides-a-disputed-polymarket
  - https://discourse.uma.xyz/t/uma-upgrade-implementing-the-dispute-router/2326
  - https://github.com/x-pertknight/uma-disputes-live
  - https://dev.to/criestefani/361-addresses-can-answer-for-polymarket-one-of-them-gives-44-of-the-answers-3ig0
  - https://docs.uma.xyz/using-uma/default-proposer-whitelist
  - https://docs.across.to/developer-docs/how-across-works/readme/disputing-root-bundles
  - https://forum.across.to/t/reduce-root-bundle-liveness-to-60-minutes/1876
  - https://across.to/blog/The-Intents-bridge-How-Across-uses-optimistic-verification-to-lower-costs
  - https://blog.uma.xyz/articles/case-study-how-uma-secures-across-protocol
  - https://arxiv.org/pdf/1908.04756
  - https://arxiv.org/pdf/2502.20334
  - https://ethresear.ch/t/optimistic-rollups-the-challenge-period-and-strong-censorship-attacks/21721
  - https://forum.ethbeat.org/t/stage-1-update-minimum-challenge-period-reduction-from-7d-to-5d/425
  - https://cryptobriefing.com/l2beat-rebrands-ethbeat-privacy-staking/
  - https://docs.optimism.io/op-stack/fault-proofs/reference
  - https://docs.arbitrum.io/how-arbitrum-works/bold/bold-economics-of-disputes
  - https://blog.arbitrum.io/zk-settlement-is-coming/
  - https://hoge.gg/silence-is-a-yes-1inch-neutron-governance-attack-2026/
  - https://crypto.news/safedao-8-suspected-governance-attacks/
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Accept Unless Disputed|Accept Unless Disputed]]
    - [[#The Watcher Has to See It and Be Heard|The Watcher Has to See It and Be Heard]]
    - [[#Two Kinds of Backstop, Bisection and Votes|Two Kinds of Backstop, Bisection and Votes]]
    - [[#Bonds Pay for the Checking|Bonds Pay for the Checking]]
    - [[#How Long a Window Has to Be, Worked|How Long a Window Has to Be, Worked]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#UMA's Optimistic Oracle, Step by Step|UMA's Optimistic Oracle, Step by Step]]
    - [[#The DVM Vote|The DVM Vote]]
    - [[#Polymarket, Two Disputes Then a Vote|Polymarket, Two Disputes Then a Vote]]
    - [[#Across, Hourly Root Bundles|Across, Hourly Root Bundles]]
    - [[#oSnap, Optimistic Governance Execution|oSnap, Optimistic Governance Execution]]
    - [[#Rollup Fault Proofs, the Same Pattern With Days|Rollup Fault Proofs, the Same Pattern With Days]]
    - [[#Choosing a Window, Capital Against Safety|Choosing a Window, Capital Against Safety]]
    - [[#The Designs Side by Side|The Designs Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*An optimistic oracle lets anyone post a claim with a bond and treats it as true unless someone posts a matching bond to dispute it before a challenge window closes; only disputes go to an expensive judge (a token-holder vote, or an on-chain bisection game). The window is the one number that turns "at least one honest watcher exists" into actual safety, and every second of it is paid for in latency or locked capital.*

- **The pattern:** propose with a bond → wait out the window → settle. Disputes are rare by design: UMA reported 98.6% of requests settling undisputed ([UMA, Apr 2025](https://blog.uma.xyz/articles/the-economics-of-truth)).
- **The backstop decides what can be judged.** Rollup fault proofs ([[Proof-of-Stake Consensus|Ethereum]] re-executes one disputed instruction) can only judge computation. UMA's **DVM** (staked UMA holders voting in a 24-hour commit, 24-hour reveal round) can judge real-world facts like "did Ukraine sign the minerals deal", which makes it far more flexible and far easier to capture.
- **Window sizes span three orders of magnitude:** Across root bundles 60 minutes, UMA's default and Polymarket's 2 hours, OP Stack and Arbitrum fault proofs about 7 days, and ETHBEAT (formerly L2BEAT) has allowed Stage 1 rollups 5 days since April 30, 2026.
- **Choosing the window** is a trade between capital cost (relayers and withdrawers wait), watcher liveness (someone must notice and get a transaction included), and censorship resistance. Berger, Felten, Mamageishvili and Sudakov give a clean bound: a defender facing a briber wins if the window $T$ (in blocks) satisfies $T > N - 1 + N A / D$, with $N$ moves, attacker budget $A$ and defender budget $D$.
- **Late 2026:** Polymarket runs almost entirely on UMA's **Managed** Optimistic Oracle V2 (whitelisted proposers, permissionless disputes); one analyst's on-chain count finds 27.4% of disputed Polymarket proposals reversed over Dec 2025 to Dec 2026. New resolver roles and a council-based **DisputeRouter** (live since November 25, 2026) show the drift from "anyone proposes, token holders judge" toward managed resolution.

## ***The Problem***

---

*Contracts can only check what they can compute. Everything else (a sports score, a fill on another chain, a vote on Snapshot, the result of executing a million rollup transactions) has to be brought in by someone, and the question is how to make lying unprofitable without paying a committee to vote on every answer.*

A smart contract on one chain cannot see the world. To pay out a prediction market, repay a [[Intent-Based Interop and Solvers|cross-chain solver]], execute a DAO's off-chain vote, or let a user withdraw from a rollup, it needs someone to tell it a fact. There are four broad ways to get one:

| Approach | Who you trust | Cost per answer | Example |
|---|---|---|---|
| Trusted reporter or multisig | The reporter | Cheap | Admin-set price, bridge multisig (see [[Cross-Chain Bridge Security]]) |
| Committee votes every time | A quorum of signers | Every answer pays for the quorum | Price-feed committees, attester sets |
| Validity proof | Math and the proof system | Proving cost every time (see [[Proving Markets and Prover Incentives]]) | ZK rollups, [[Succinct Light Clients]] |
| **Optimistic: accept unless disputed** | **At least one honest, awake, funded watcher, plus the dispute judge** | **Cheap when nobody lies; a delay on every answer** | **UMA, Across, OP Stack and Arbitrum fault proofs** |

The optimistic row is attractive because the expensive part (a vote or a bisection game) only runs when someone lies, and if lying costs a bond, nobody should. The cost moves somewhere else: every answer waits out a challenge window, and safety now rests on watchers being able to act within that window. Getting the window wrong in either direction is costly. Too short, and a watcher who is offline, outbid, or censored misses it. Too long, and users wait days for withdrawals and relayers need far more capital.

## ***Foundations***

---

*Five ideas carry the whole topic: the one-honest-watcher assumption, the fact that a watcher must also get its dispute on-chain in time, the split between judging computation and judging facts, bonds as the payment for checking, and a formula that says how long a window has to be against a briber.*

### Accept Unless Disputed

UMA's 2021 announcement states the whole idea in one line: "Anyone can push an answer on chain, and there will only be a dispute if it's wrong" ([UMA, May 13, 2021](https://medium.com/uma-project/introducing-umas-optimistic-oracle-d92ce5d1a4bc)). The safety argument is a [[Byzantine Fault Tolerance|1-of-N honesty]] assumption, much weaker than the honest-majority assumption of a committee: if any single party in the world checks the claim and is willing to dispute, a false claim fails.

```mermaid
stateDiagram-v2
    [*] --> Proposed: claim + proposer bond
    Proposed --> Settled: window passes, no dispute
    Proposed --> Disputed: disputer posts bond
    Disputed --> Judged: vote (DVM) or bisection game
    Judged --> Settled: winner takes part of loser's bond
    Settled --> [*]
```

### The Watcher Has to See It and Be Heard

"At least one honest watcher" quietly assumes three things: the watcher is running, it can check the claim within the window, and its dispute transaction gets included before the window closes. The third is a [[Failure Models|liveness]] property of the chain the dispute is posted on, which is why challenge windows are really bets about censorship.

L2BEAT's donnoh laid out the stakes for rollups in February 2025: the 7-day window was originally set to "allow a social response in case of a 51% consensus attack and prevent funds from being stolen" ([ethresear.ch, Feb 11, 2025](https://ethresear.ch/t/optimistic-rollups-the-challenge-period-and-strong-censorship-attacks/21721)). A plain account on Ethereum cannot be robbed by censorship alone, but an optimistic rollup can, because censorship can run down the honest party's clock. The post's tentative timeline gives a day to detect a 51% censorship attack, until day 6 to coordinate a hard fork that slashes the censors, and leaves the honest player about one day to finish the game.

### Two Kinds of Backstop, Bisection and Votes

What happens after a dispute decides what the system can judge.

| | Interactive bisection (fault proofs) | Token-holder vote (UMA's DVM) |
|---|---|---|
| What it can judge | Only deterministic computation | Any question people can agree on, including real-world events |
| How it decides | Narrow a disagreement over millions of steps down to one instruction, then re-execute it on L1 | Staked holders commit secret votes, reveal, majority wins and minority is slashed |
| Trust | The L1 and the VM implementation | The honesty of a majority of participating stake |
| Failure mode | Bugs in the VM; delay and censorship of moves | Vote buying or whale capture; ambiguous questions |

Bisection comes from Truebit (Teutsch and Reitwießner, November 16, 2017): a Solver posts Merkle roots of machine-state snapshots, the Challenger finds the first one that differs, the interval shrinks each round, and the judges (Ethereum miners at the time) check only the final single step ([arXiv 1908.04756](https://arxiv.org/pdf/1908.04756)). The DVM is a Schelling-point vote, described by UMA as "a Schelling point mechanism where UMA stakers resolve disputes in return for staking rewards" ([UMA docs](https://docs.uma.xyz/protocol-overview/how-does-umas-oracle-work)). Its security is the [[Restaking and Shared Security#Cost of Corruption Versus Profit From Corruption|cost of corruption versus profit from corruption]] question: UMA frames the price of truth as "exactly the cost of corruption" ([UMA, Apr 2025](https://blog.uma.xyz/articles/the-economics-of-truth)). Faults that leave no on-chain evidence and must be judged this way are the subject of [[Subjective Slashing and Dispute Resolution]].

### Bonds Pay for the Checking

Truebit took on the problem that bonds are meant to solve, the [[Verifier's Dilemma and Watcher Incentives|verifier's dilemma]]: if checking is costly and cheating is rare, rational verifiers stop checking, and then cheating becomes profitable. The paper argues "we need both an incentive to partake in verification and an incentive to perform checks correctly", and its answer was forced errors with jackpots, about one deliberate wrong answer per thousand tasks ([arXiv 1908.04756](https://arxiv.org/pdf/1908.04756)).

Optimistic oracles answer it with bonds instead: the liar's bond becomes the disputer's reward. UMA's guidance is that "In most cases, you will want to set a bond higher than the minimum", because the bond is the disputer's reason to act, while a very high bond makes frequent proposals hard to run and can price out disputers ([UMA docs](https://docs.uma.xyz/developers/setting-custom-bond-and-liveness-parameters)). A bond lowers the rate of cheating at which checking stops paying, but never to zero ([[Verifier's Dilemma and Watcher Incentives#When Checking Stops Paying|the arithmetic]]). The bond has to cover three things at once: make a false claim lose money, pay a watcher enough to bother, and not be so large that honest disputers cannot post it.

### How Long a Window Has to Be, Worked

Berger, Felten, Mamageishvili and Sudakov (Offchain Labs and ETH Zurich, February 27, 2025) model **economic censorship**: in each block an attacker can bribe the block proposer to leave out the defender's transaction, using up the defender's time at the cost of the bribe ([arXiv 2502.20334](https://arxiv.org/pdf/2502.20334)). With one proposer per round, the attacker (budget $A$) can stop a defender (budget $D$) who must land $N$ moves in a window of $T$ blocks exactly when

$$\frac{T - N + 1}{N}\cdot D \le A \qquad\Longleftrightarrow\qquad \text{defender wins iff } T > N - 1 + \frac{N\,A}{D}.$$

*In plain English:* each block the defender is willing to pay about $D/N$ to get in; to keep it out, the attacker has to outbid that in nearly every block of the window. A longer window, fewer required moves, or a bigger defender budget all push the attacker's required spend up linearly.

**Example (the paper's own numbers for Arbitrum):** one week is about $T = 50{,}000$ blocks, the honest party needs about $N = 60$ transactions, and the attacker could profit up to roughly $A = \$10$B of bridged assets. Then $D \ge A\,N/(T - N + 1) = 10^{10}\cdot 60 / 49{,}941 \approx \$12$M. Accounting for the roughly 2% of block proposers who ignore bribes ("special rounds") lowers it to about \$5.6M, and spreading the work across $m \approx 20$ proposers or committee members cuts it by about $m$ again, into the sub-million range ([arXiv 2502.20334](https://arxiv.org/pdf/2502.20334)).

**Two more readings of the same formula (my arithmetic, illustrative):**

| Window | $T$ (12 s blocks) | Moves $N$ | Attacker budget $A$ | Defender needs $D \gtrsim$ |
|---|---|---|---|---|
| 7 days | 50,000 | 60 | \$10B | \$12.0M |
| 5 days | 36,000 | 60 | \$10B | \$16.7M |
| 2 hours, one-move dispute | 600 | 1 | \$5M | \$8.3k |

Shortening a rollup's window from 7 to 5 days raises the defender's required budget by about 39% under this model. The 2-hour row extrapolates the formula to a single-transaction dispute, as in UMA or Across: because a dispute is one move, even a short window forces the attacker to outbid every one of 600 blocks, so a modest-value claim is cheap to defend against bribery. What a short window does not survive is a watcher that is simply down for two hours, which the formula does not model.

## ***How We Got Here***

---

*Fault proofs and optimistic oracles grew from the same 2017 to 2021 idea, then specialized: rollups chose long windows and bisection, UMA chose short windows and votes, and 2025 to 2026 brought the first serious arguments about how short each can safely get, along with a quiet move toward managed proposers.*

```mermaid
timeline
    2017 : Truebit verification game (Nov)
    2021 : UMA Optimistic Oracle announced (May)
    2022 : Across v2 audited (May)
         : DVM 2.0 audited (Dec)
    2023 : OOv3 asserter audited (Jan)
         : oSnap disputes explained (Jul)
         : Across 120-minute window (Nov)
    2024 : Across proposes 60-minute window (Apr)
    2025 : Censorship and challenge period debate (Feb)
         : Economic censorship games paper (Feb)
         : Polymarket Ukraine market dispute (Mar)
         : Managed proposers, UMIP-189 (Aug)
    2026 : MOOV2 resolvers and DisputeRouter audited (Jan)
         : Stage 1 minimum cut to 5 days (Apr 30)
         : L2BEAT renamed ETHBEAT (Nov 4)
         : Polymarket V2 and DisputeRouter live (Nov)
```

- **Nov 16, 2017, Truebit.** Interactive verification games with Solver, Challenger and Judges, bisection over Merkle-rooted state snapshots, and forced errors to keep verifiers working ([arXiv 1908.04756](https://arxiv.org/pdf/1908.04756)). This is the ancestor of every rollup fault proof.
- **May 13, 2021, UMA's Optimistic Oracle.** A requesting contract sets a dispute window "from a few minutes to a few days"; disputes go to the DVM, where "UMA token holders resolve the dispute over a 48 hour period"; "The system is optimistic because disputes are designed to be very rare". Early users were KPI options and DAO migrations ([UMA](https://medium.com/uma-project/introducing-umas-optimistic-oracle-d92ce5d1a4bc)).
- **2022, Across v2 and DVM 2.0.** OpenZeppelin audited Across V2's HubPool and SpokePools on May 11, 2022 (see [[Intent-Based Interop and Solvers#Across, Optimistic Bundles|Across]]) and DVM 2.0 on December 2, 2022 ([audit](https://www.openzeppelin.com/news/uma-dvm-2-0-audit)), which added staking and slashing for voters.
- **Jan 30, 2023, OOv3.** OpenZeppelin publishes its audit of UMA's `OptimisticAsserter`, whose main call is `assertTruth` and which "uses the same incentive mechanism as the Optimistic Oracle" ([audit](https://www.openzeppelin.com/news/uma-optimistic-asserter-audit)). UMA's docs present this assert-a-truth design as Optimistic Oracle V3; the audit itself does not use that name.
- **Jul 2023, oSnap.** UMA explains how its oracle checks that Snapshot votes passed before a Safe executes them ([UMA](https://blog.uma.xyz/articles/how-umas-optimistic-oracle-resolves-osnap-disputes)).
- **Nov 2023 to Apr 2024, Across shortens its window.** Across's November 2023 post cites "UMA's 120-minute challenge window" ([Across](https://across.to/blog/The-Intents-bridge-How-Across-uses-optimistic-verification-to-lower-costs)); it was cut to 90 minutes, and on April 8, 2024 Nick Pai proposed 60 ([forum](https://forum.across.to/t/reduce-root-bundle-liveness-to-60-minutes/1876)).
- **Feb 2025, how short can rollups go?** donnoh's ethresear.ch post and the Berger et al. paper put numbers on strong and economic censorship (see [[#How Long a Window Has to Be, Worked|above]]).
- **Mar 2025, the Ukraine market.** Polymarket's \$7 million "Ukraine agrees to Trump mineral deal before April?" market resolved "yes" after a large UMA holder's votes, though Ukraine had not agreed; Polymarket called it "unprecedented" and said it "wasn't a market failure", so no refunds ([The Block, Mar 26, 2025](https://www.theblock.co/post/348171/polymarket-says-governance-attack-by-uma-whale-to-hijack-a-bets-resolution-is-unprecedented)).
- **Aug 2025, managed proposers.** UMIP-189 passed on August 6; Polymarket moved toward the Managed Optimistic Oracle V2 (MOOV2), where only whitelisted addresses propose and "Disputes remain 100% permissionless" ([The Block](https://www.theblock.co/post/366507/polymarket-uma-oracle-update); [UMA](https://blog.uma.xyz/articles/managed-proposers)).
- **Jan 2026, resolvers and a dispute router.** OpenZeppelin's diff audit (published March 2, 2026) covers MOOV2 resolver roles, a bounded `minimumDisputeWindow`, and a new DisputeRouter in which "a council can resolve a price request locally, or escalate it" ([audit](https://www.openzeppelin.com/news/uma-and-across-incremental-audit)).
- **Apr 30, 2026, Stage 1 at 5 days.** ETHBEAT (then L2BEAT) lowered the Stage 1 minimum challenge period for optimistic rollups from 7 to 5 days, keeping 7 for Stage 2 ([forum](https://forum.ethbeat.org/t/stage-1-update-minimum-challenge-period-reduction-from-7d-to-5d/425)). L2BEAT renamed itself ETHBEAT on November 4, 2026 ([Crypto Briefing](https://cryptobriefing.com/l2beat-rebrands-ethbeat-privacy-staking/)).

## ***How It Works***

---

*Every system here is the same three-step loop with different parameters: who may propose, how big the bond is, how long the window is, and what judges a dispute. The interesting engineering is in those parameters and in what happens when a dispute delays everything.*

### UMA's Optimistic Oracle, Step by Step

UMA's docs describe five steps ([how UMA's oracle works](https://docs.uma.xyz/protocol-overview/how-does-umas-oracle-work)):

1. **Request.** A contract posts a question with resolution instructions, a proposer reward, a bond amount and a minimum challenge period.
2. **Proposal.** Anyone (or, on MOOV2, a whitelisted proposer) posts an answer and a bond. "Each request can only be proposed once."
3. **Challenge period.** Anyone can dispute. If nobody does, the proposal settles and the proposer gets the reward and the bond back.
4. **Dispute.** The disputer posts its own bond. "Each proposal can only be disputed once."
5. **Escalation.** The dispute goes to the DVM; when it resolves, both bonds are settled.

```mermaid
sequenceDiagram
    participant R as Requester contract
    participant O as Optimistic Oracle
    participant P as Proposer
    participant W as Watcher / disputer
    participant V as DVM (UMA stakers)
    R->>O: request(question, reward, bond, liveness)
    P->>O: propose(answer) + bond
    Note over O: challenge window (default 2 h)
    alt nobody disputes
        O->>P: reward + bond back
        O->>R: answer settled
    else watcher sees a wrong answer
        W->>O: dispute() + bond
        O->>V: price request
        Note over V: 24 h commit, 24 h reveal
        V->>O: resolved answer
        O->>W: own bond + half of proposer's bond
        O->>R: resolved answer
    end
```

**Defaults and payouts** ([custom bond and liveness](https://docs.uma.xyz/developers/setting-custom-bond-and-liveness-parameters)):

- "The default liveness window is two hours", and "At this time, it is generally not recommended to set a challenge window shorter than two hours."
- On OOv3, a successful disputer receives half of the proposer's bond; the other half goes to UMA's Store. With a 10,000 USDC bond each side, the winner (whichever it is) ends with 15,000 USDC and the Store with 5,000 USDC.
- UMA suggests longer windows (a day or more) for high-value, rarely paid cases like insurance, and two hours for frequent, lower-value, easily automated requests. For users who cannot wait, it suggests a "designated waiter" who advances funds immediately and is repaid after the window, with Across's relayers as the example.

Burning half the loser's bond is what stops a proposer and a disputer controlled by the same person from recycling one bond risk-free: if they collude, they still lose a quarter of the combined stake.

### The DVM Vote

The DVM is the court of last resort for every UMA-based system ([DVM 2.0](https://docs.uma.xyz/protocol-overview/dvm-2.0); [how UMA works](https://docs.uma.xyz/protocol-overview/how-does-umas-oracle-work)):

| Parameter | Value |
|---|---|
| Round | 24 h commit (secret votes), then 24 h reveal; rounds switch at 24:00 UTC |
| Entry | A dispute must be at least 4 hours old to join a round |
| GAT (participation) | 5 million UMA must vote, or the vote rolls to the next round |
| SPAT (agreement) | 65% of staked UMA must vote and agree on one answer |
| Slashing | 0.1% of stake per missed or wrong vote, paid to correct voters pro rata |
| Rolls | A vote that fails GAT or SPAT rolls; deletable after rolling 4 times |
| Unstake | One-week delay |

*In plain English:* a dispute raised just after a round's cutoff waits up to a day for the next round, then takes two days to vote, so a disputed answer typically takes two to three days, and longer if it rolls. Commit-reveal keeps voters from copying each other, which is what makes the Schelling point work (it stops helping when the right answer rarely changes: [[Peer Prediction and Truthful Reporting#Cheap Signals|cheap signals]]). The one-week unstake delay is UMA's defense against someone buying tokens, voting, and dumping them before the price reacts ([Anzen, Apr 2024](https://anzen.substack.com/p/anzen-x-uma-increased-governance)).

### Polymarket, Two Disputes Then a Vote

Polymarket is UMA's largest user, and its adapter adds one extra round before the vote ([Polymarket docs](https://docs.polymarket.com/concepts/resolution)):

- A proposer posts an answer with a bond, "typically \$750 pUSD", and "there's a 2-hour challenge period where anyone can dispute the outcome".
- A **first dispute** reopens the question for a new proposal. The disputed request is still judged, but only to settle its two bonds, and the market no longer waits for it ([Inside the Odds](https://insidetheoddsx.substack.com/p/who-decides-a-disputed-polymarket)). Evidence is debated for 24 to 48 hours in UMA's Discord.
- A **second dispute** escalates to the DVM, and "The voting process takes approximately 48 hours". Undisputed markets resolve "~2 hours after proposal"; disputed ones take "4-6 days total".

The extra round means a single careless or malicious proposal costs the market a reset rather than a two-day wait. The flip side showed up in UMA's August 2025 numbers: inexperienced proposers kept submitting wrong answers, sometimes encouraged by people who then disputed them for profit. With a "dispute rate of ~1.3%" but usage up nearly 500% in a year, UMA added **managed proposers**: per-market whitelists, defaulting for Polymarket to addresses with 20+ proposals in 3 months above 95% accuracy (37 addresses at launch). Over the prior three months, whitelisted proposers had made 96% of proposals at 99.7% accuracy, against 85.8% for everyone else ([UMA, Aug 12, 2025](https://blog.uma.xyz/articles/managed-proposers)).

The Polymarket V2 migration goes further: requests go through a new `PolymarketOOReporter` contract, rule clarifications are stored on the MOOV2 contract, and to stop proposal front-running "Proposers must submit Polymarket V2 proposals via the API. Onchain proposal transactions will be blocked" ([UMA docs](https://docs.uma.xyz/polymarket-v2-migration/overview)).

### Across, Hourly Root Bundles

Across uses the oracle as an accounting check rather than a fact source (the user-facing side is in [[Intent-Based Interop and Solvers#Across, Optimistic Bundles|Intent-Based Interop]]):

- A **dataworker** reads deposits and fills across every chain and proposes a **root bundle** to the HubPool on Ethereum: Merkle roots for pool rebalances, relayer refunds and slow relays.
- The proposal carries a bond in the **Across Bond Token (ABT)**, a WETH-like token whose custom `transferFrom` limits which addresses can propose; the nominal bond is 0.45 ABT ([Across docs](https://docs.across.to/developer-docs/how-across-works/readme/disputing-root-bundles)).
- Anyone can re-derive the bundle with the open-source validator script and dispute it with the same bond, which sends the question to the DVM; voters run the same `validateRootBundle` script ([UMA verification guide](https://docs.uma.xyz/verification-guide/across)).
- The window has shrunk from 120 to 90 to 60 minutes. Pai's April 2024 proposal argued that "95% of validator runs" finish in "<< 5 minutes", so 60 minutes "imposes very little additional security risk", and that it lets "Relayer capital to be recycled 33% times more frequently" ([forum](https://forum.across.to/t/reduce-root-bundle-liveness-to-60-minutes/1876)). UMA's 2025 case study says "typically one hour" ([UMA](https://blog.uma.xyz/articles/case-study-how-uma-secures-across-protocol)).

The design point: users are paid in seconds by relayers, and only relayers wait for the window. The window's cost has been turned into relayer working capital, which is exactly the "designated waiter" UMA recommends.

### oSnap, Optimistic Governance Execution

oSnap lets a DAO's off-chain Snapshot vote execute on-chain through a Safe: a proposer asserts that a batch of transactions passed the vote, and "All proposals are subject to a challenge window where anyone can dispute the transaction by posting a bond" ([UMA, Jul 2023](https://blog.uma.xyz/articles/how-umas-optimistic-oracle-resolves-osnap-disputes)). The important limit is that "the DVM does not make a decision on whether a transaction can be executed — its role is to ascertain whether the proposer or disputer is correct." A dispute simply blocks execution and the transaction must be resubmitted. Anzen, which used a 2 WETH bond, points out the consequence: even a 51% attacker on the DVM could "only be able to gain bonds from an honest disputer", not take the treasury ([Anzen](https://anzen.substack.com/p/anzen-x-uma-increased-governance)). Designing the oracle so a dispute fails safe is a strong pattern whenever the vote is the weakest part.

The older route from a Snapshot vote to a Safe, the Zodiac Reality module on Reality.eth, has the same shape and was attacked repeatedly in late 2026. In September a newly funded wallet claimed, with a 0.1 ETH bond, that transfers out of 1inch's treasury of about \$4.76 million had been approved ([hoge.gg](https://hoge.gg/silence-is-a-yes-1inch-neutron-governance-attack-2026/)). From December 12 to 18, SafeDAO and Safenet saw eight suspected attempts ([crypto.news](https://crypto.news/safedao-8-suspected-governance-attacks/)). No theft was reported, but each one needed somebody to post a counter-bond in time. [[DAO Governance Attacks#When Silence Means Yes|DAO Governance Attacks]] walks through the bond ladder.

### Rollup Fault Proofs, the Same Pattern With Days

Optimistic rollups are optimistic oracles for one question: "is this the state root after these transactions?" Because the answer is computation, the backstop is bisection, not a vote, but the window is about a hundred times longer, because the value at stake is the whole bridge (see [[Shared Sequencers]] for where settlement sits in a rollup's confirmation ladder).

| | OP Stack (standard defaults) | Arbitrum One (BoLD) |
|---|---|---|
| Window | Each side's chess clock up to 3.5 days (302,400 s); 3 h minimum time to respond, extended before a VM step | About 7 days; a last-second dispute can stretch confirmation to 14 days |
| After the game | 3.5-day finality delay on the result; 7-day proof maturity delay on withdrawals | Confirmation once the window and any challenge end |
| Bonds | Per move, growing about 9.5% per depth: about 0.08 ETH at the top, about 60 ETH at depth 73, about 691 ETH to play to the bottom | 3,600 ETH to become a proposer; 555 WETH and 79 WETH per sub-challenge level |
| Anti-delay | Exponential bonds make deep spam costly | Resource ratio 6.46: an attacker spends \$6.46 per \$1 of defense; honest bonds always returned, 1% bounty on confiscated funds |
| Sources | [OP docs](https://docs.optimism.io/op-stack/fault-proofs/reference) | [Arbitrum docs](https://docs.arbitrum.io/how-arbitrum-works/bold/bold-economics-of-disputes) |

Arbitrum sizes its proposer bond from the delay cost: a one-week delay on about \$3.4B of bridged assets is about \$3.27M of opportunity cost, so the bond should exceed \$3.7M. That is the delay attack priced explicitly, and the same reasoning applies to any optimistic oracle: an attacker who expects to lose the dispute may still profit from the delay it causes. How users get out when the sequencer itself censors is a separate mechanism, covered in [[Rollup Escape Hatches and Forced Inclusion]].

### Choosing a Window, Capital Against Safety

Three costs pull the window in opposite directions.

**1. Capital (pulls shorter).** Money waiting for the window is working capital someone has to supply. By Little's law (see [[Queueing Theory for Systems]]), the capital locked equals the rate money flows in times the time it waits:

$$L = \lambda \cdot W, \qquad W = W_{\text{bundle}} + W_{\text{window}}.$$

*In plain English:* halving the wait halves the float. **Example (illustrative figures):** a relayer filling \$2M per hour, repaid after waiting for the next hourly bundle (about 1 h) plus a 60-minute window, has about $2\text{M} \times 2 = \$4$M tied up. With the old 90-minute window it would be $2\text{M} \times 2.5 = \$5$M, and with a 7-day rollup-style window \$338M. This is why Across, which repays relayers, pushed its window down, and why "fast withdrawal" liquidity providers on 7-day rollups charge fees.

**2. Watcher liveness (pulls longer).** The window must cover the time to notice, check, and land a transaction, plus outages. Across's checks take minutes; a Polymarket question may need hours of human research; a rollup dispute needs dozens of moves. ETHBEAT's 5-day Stage 1 minimum is built this way: 1 day for soft (economic) censorship, from the Offchain Labs analysis, plus 4 days for network delays, "an 8x more conservative bound" than an earlier 12-hour proposal ([forum, Apr 30, 2026](https://forum.ethbeat.org/t/stage-1-update-minimum-challenge-period-reduction-from-7d-to-5d/425)).

**3. Censorship and social recovery (pulls longest).** Against a 51% attack on L1 itself, only a social response (a fork) can help, and that takes days. ETHBEAT chose to exclude this case from Stage 1, arguing that requiring 51%-attack safety at Stage 1 "doesn't follow the progression of decentralization that Stages are supposed to represent", while keeping 7 days for Stage 2.

| Factor | Short window works when... | Long window needed when... |
|---|---|---|
| Value at stake | Small per claim, or a dispute only blocks (oSnap) | A whole bridge can be drained |
| Checking time | Automated, deterministic, minutes (Across) | Human research or a multi-move game |
| Moves per dispute | One transaction | Dozens of bisection moves |
| Who waits | A paid intermediary (relayer) | The end user |
| Backstop | Can be re-run or reset cheaply | Only a social fork |

### The Designs Side by Side

| System | Question | Proposer | Bond | Window | Judge | Undisputed latency |
|---|---|---|---|---|---|---|
| UMA OOv3 (default) | True/false assertion | Anyone | Set per request, above a minimum | 2 h | DVM | About 2 h |
| Polymarket on MOOV2 | Market outcome | Whitelist (V2 via API) | About \$750 pUSD | 2 h, one reset | DVM after 2nd dispute | About 2 h; 4 to 6 days disputed |
| Across | Refund and rebalance bundle | Restricted by ABT | 0.45 ABT nominal | 60 min | DVM | Next bundle plus 1 h |
| oSnap | "This Snapshot vote passed" | Anyone | DAO's choice (e.g. 2 WETH) | DAO's choice | DVM decides bonds only | The window |
| OP Stack | Rollup state root | Permissionless or permissioned game type | Exponential per move | 3.5 d clocks, then delays | L1 bisection (Cannon) | About 7 days for withdrawals |
| Arbitrum BoLD | Rollup state root | Bonded proposers | 3,600 ETH | About 7 d (6 d 8 h on Arbitrum One per ETHBEAT) | L1 bisection | About 7 days |

## ***Where It Is Now***

---

*As of December 26, 2026 for Polymarket and UMA, and December 19 for the rest: Polymarket's disputes run almost entirely on UMA's managed oracle with whitelisted proposers and a proposer API, a meaningful share of disputed answers get reversed, UMA has built council-based escalation, and optimistic rollups may now run 5-day windows at Stage 1.*

- **Polymarket on MOOV2.** An independent on-chain count of UMA `DisputePrice` events on Polygon (December 29, 2025 to December 13, 2026) found 4,747 disputes, 4,728 on Polymarket questions, 91.5% on the managed oracle. Of 3,908 disputes paired with a final answer, **27.4%** ended with a different answer than the one disputed (12.1% on the old oracle alone); sports led at 33.1%. The old oracle's last dispute was November 17, 2026, and the new `PolymarketOOReporter` contract, first disputed on September 22, 2026, accounted for 24.6% of disputes in the last 30 days ([Cristian de Estefani, Dec 13, 2026](https://dev.to/criestefani/polymarkets-disputes-moved-to-umas-managed-oracle-274-of-disputed-proposals-are-reversed-not-31od); one analyst's method, categories from a keyword classifier). That doesn't mean that three in four disputes fail. In a separate count of 1,752 disputes settled in the 90 days to November 17, 60.9% ended as "too early", 25.6% overturned the answer and 13.5% upheld it ([uma-disputes-live](https://github.com/x-pertknight/uma-disputes-live)). A too-early proposal often names the outcome that later proves right, so the disputer wins and the final answer still matches. [[Prediction Market Resolution#Too Early, the Most Common Verdict|Prediction Market Resolution]] sets the two measures side by side.
- **Polymarket V2.** New markets moved to V2 contracts on November 9, 2026 ([Goldsky](https://goldsky.com/blog/index-prediction-market-outcomes)), two days ahead of the tentative date on UMA's migration page ([UMA docs](https://docs.uma.xyz/polymarket-v2-migration/overview)). UMA is now one of three reporter types there; see [[Prediction Market Resolution#Polymarket V2: Oracles as Plug-Ins|oracles as plug-ins]]. In samples, the share of proposals sent through Risk Labs' API went from none in late September to 97% in the week before Christmas. The proposer list had grown to 361 addresses, and one of them made 44% of all proposals ([de Estefani, Dec 2026](https://dev.to/criestefani/361-addresses-can-answer-for-polymarket-one-of-them-gives-44-of-the-answers-3ig0)). The rule for joining is now at least 5 proposals in six months with over 95% accuracy ([UMA docs](https://docs.uma.xyz/using-uma/default-proposer-whitelist)).
- **Managed resolution.** MOOV2 now has resolver and resolver-admin roles ("Only resolvers can settle"), a bounded `minimumDisputeWindow`, and a DisputeRouter that lets a council resolve locally or escalate. OpenZeppelin found no critical or high issues and recommended clearer documentation of "the dispute router's trust assumptions, especially around oracle fallback" ([audit, Mar 2, 2026](https://www.openzeppelin.com/news/uma-and-across-incremental-audit)). The router went live on November 25, 2026, for every dispute on UMA's Polygon oracles. A council run by Risk Labs can rule "too early" or copy an answer that has already settled, and forwards the rest; after four days anyone can forward ([UMA forum](https://discourse.uma.xyz/t/uma-upgrade-implementing-the-dispute-router/2326), [Inside the Odds](https://insidetheoddsx.substack.com/p/who-decides-a-disputed-polymarket)). See [[Prediction Market Resolution#The Dispute Router: a Filter Before the Vote|the Dispute Router]].
- **AI proposers.** UMA's Optimistic Truth Bot proposes answers off-chain to Polymarket with an "Overseer" that rejects low-confidence answers; about 95% accuracy on specialized markets and 78% across all types, "still in its experimental phase and not actively proposing onchain" as of June 30, 2025; UMA's stated aim is "a hybrid model where AI proposes and humans decide" ([UMA](https://blog.uma.xyz/articles/ai-is-helping-us-find-the-truth)). Whether it proposes on-chain by late 2026 was not confirmed.
- **Across** keeps the roughly one-hour window and restricted proposers; its January 2026 audit scope was SpokePool and deposit-handler changes, not the dispute path ([audit](https://www.openzeppelin.com/news/uma-and-across-incremental-audit)).
- **Rollups.** Stage 1 optimistic rollups (Arbitrum One, Base, OP Mainnet, Ink, Unichain) "can now reduce" to 5 days; Arbitrum One's 6 days 8 hours, described as a configuration error, already meets it ([forum](https://forum.ethbeat.org/t/stage-1-update-minimum-challenge-period-reduction-from-7d-to-5d/425)). Base has: its proposals resolve after 5 days, or 1 day when both of its proof types back the same root. OP Mainnet's delays still add up to 7 days (ETHBEAT's [Base](https://ethbeat.org/layer2s/projects/base) and [OP Mainnet](https://ethbeat.org/layer2s/projects/op-mainnet) pages, read December 26, 2026). Ink and Unichain were not checked. On August 20, 2026, Arbitrum announced ZK settlement: a validity proof plus a committee's agreement would confirm results in hours, with the dispute game kept underneath. It has no date and needs a DAO vote ([Arbitrum](https://blog.arbitrum.io/zk-settlement-is-coming/)).
- **Theory.** The rollup community still has no agreed lower bound for strong censorship; replies to donnoh's thread through October 2025 argue for formal justification, multi-chain dispute publication, or an enshrined censorship oracle ([ethresear.ch](https://ethresear.ch/t/optimistic-rollups-the-challenge-period-and-strong-censorship-attacks/21721)). [[Fast Confirmation Rules]] and FOCIL-style inclusion lists, which donnoh says could cut soft-censorship bounds to "a couple of days", are the L1 changes that would move these numbers.

## ***Trade-offs & Open Problems***

---

*The hard problems are not the happy path but the edges: disputes used as a delay weapon, votes that can be bought, questions that are honestly ambiguous, and the slow trade of permissionless proposing for fewer bad answers.*

- **Window length is a three-way trade.** Capital (shorter), watcher liveness (longer), censorship and social recovery (longest). Intermediaries like relayers let the user skip the wait but concentrate the capital cost, which in turn concentrates who can afford to be a relayer (see solver concentration in [[Intent-Based Interop and Solvers#Where It Is Now|Intent-Based Interop]]).
- **Bond sizing has no formula.** UMA says "There are no exact answers to how high or low your bond should be." Too low and wrong proposals are cheap; too high and honest disputers cannot post it. Polymarket's newcomers losing bonds to bait-and-dispute shows the bond can also become a trap for honest but careless users.
- **Disputes as delay.** A dispute always buys time: a DVM round of 2 to 3 days, longer if the vote rolls, and up to 14 days for a last-second BoLD challenge. If the attacker profits from the delay (a market expiring, a liquidation window, a bridge exit) losing a bond may be cheap. Arbitrum prices this into its 3,600 ETH bond; most UMA integrations do not state a delay-cost model (my reading).
- **Proposal front-running.** Whoever proposes first gets the reward, so proposers race; OpenZeppelin flagged that "The first proposer can front-run default request settings" (partially resolved), and Polymarket V2 moved proposing off-chain into an API to stop it ([audit](https://www.openzeppelin.com/news/uma-and-across-incremental-audit); [UMA docs](https://docs.uma.xyz/polymarket-v2-migration/overview)).
- **Vote capture.** The DVM's safety is UMA's cost of corruption. A 0.1% slash per wrong vote is small next to a bribe or a position in the market being judged, and the March 2025 Ukraine market showed a large holder swinging an outcome Polymarket itself said was premature. oSnap's "dispute only blocks" design limits the damage; Polymarket's does not, since the vote is the payout (my reading). [[Prediction Market Resolution#What a Vote Can Secure|What a vote can secure]] puts numbers on it.
- **Ambiguous questions.** Many disputes are about what the question meant, not what happened. Polymarket's V2 puts clarifications on-chain on MOOV2, and sports' 33.1% reversal rate in the analyst's data suggests rules, not lies, drive much of the dispute load (my reading).
- **Permissionless drift.** Whitelisted proposers, resolver roles, a proposer API and a council path each fix a real problem, but together they move Polymarket's oracle from "anyone proposes, token holders judge" toward a managed service with an open dispute right. Critics quoted by The Block called the whitelist a step toward centralization ([The Block](https://www.theblock.co/post/366507/polymarket-uma-oracle-update)).
- **Strong censorship has no technical answer yet.** For rollups, a 51% censoring L1 is handled only by a social fork; ETHBEAT's 5-day Stage 1 bound explicitly excludes it. Proposals include inclusion lists, enshrined censorship oracles and posting disputes on several chains.
- **Watchers are a public good.** The [[Verifier's Dilemma and Watcher Incentives|verifier's dilemma]] never fully goes away: if disputes are rare, few people run watchers, and the 1-of-N assumption quietly becomes 1-of-few. Across's open validator script and UMA's AI bot are attempts to make watching cheap enough that someone always does it.

## ***Resources***

---

*Primary sources first: UMA's and Across's docs, Polymarket's resolution docs, OpenZeppelin audits, the rollup teams' parameter references, and the two 2025 analyses of how long a window must be.*

- **UMA:** [how the oracle works](https://docs.uma.xyz/protocol-overview/how-does-umas-oracle-work); [DVM 2.0](https://docs.uma.xyz/protocol-overview/dvm-2.0); [setting bond and liveness](https://docs.uma.xyz/developers/setting-custom-bond-and-liveness-parameters); [2021 announcement](https://medium.com/uma-project/introducing-umas-optimistic-oracle-d92ce5d1a4bc); [managed proposers](https://blog.uma.xyz/articles/managed-proposers), Aug 2025; [economics of truth](https://blog.uma.xyz/articles/the-economics-of-truth), Apr 2025; [Optimistic Truth Bot](https://blog.uma.xyz/articles/ai-is-helping-us-find-the-truth), Jun 2025; [Polymarket V2 migration](https://docs.uma.xyz/polymarket-v2-migration/overview); [oSnap disputes](https://blog.uma.xyz/articles/how-umas-optimistic-oracle-resolves-osnap-disputes), Jul 2023.
- **Audits (OpenZeppelin):** [DVM 2.0](https://www.openzeppelin.com/news/uma-dvm-2-0-audit), Dec 2022; [Optimistic Asserter](https://www.openzeppelin.com/news/uma-optimistic-asserter-audit), Jan 2023; [MOOV2, DisputeRouter and Across](https://www.openzeppelin.com/news/uma-and-across-incremental-audit), Mar 2026.
- **Polymarket:** [resolution docs](https://docs.polymarket.com/concepts/resolution); The Block on the [Ukraine market](https://www.theblock.co/post/348171/polymarket-says-governance-attack-by-uma-whale-to-hijack-a-bets-resolution-is-unprecedented) (Mar 2025) and [MOOV2](https://www.theblock.co/post/366507/polymarket-uma-oracle-update) (Aug 2025); [who decides a disputed market](https://insidetheoddsx.substack.com/p/who-decides-a-disputed-polymarket), Dec 2026; [disputes rebuilt from logs](https://github.com/x-pertknight/uma-disputes-live), Nov 2026; [dispute reversal analysis](https://dev.to/criestefani/polymarkets-disputes-moved-to-umas-managed-oracle-274-of-disputed-proposals-are-reversed-not-31od), Dec 2026.
- **Across:** [disputing root bundles](https://docs.across.to/developer-docs/how-across-works/readme/disputing-root-bundles); [60-minute liveness proposal](https://forum.across.to/t/reduce-root-bundle-liveness-to-60-minutes/1876), Apr 2024; [optimistic intents bridge](https://across.to/blog/The-Intents-bridge-How-Across-uses-optimistic-verification-to-lower-costs), Nov 2023; [UMA case study](https://blog.uma.xyz/articles/case-study-how-uma-secures-across-protocol), May 2025.
- **Governance:** [Anzen on oSnap](https://anzen.substack.com/p/anzen-x-uma-increased-governance), Apr 2024.
- **Theory:** Teutsch and Reitwießner, [Truebit](https://arxiv.org/pdf/1908.04756), 2017; Berger, Felten, Mamageishvili and Sudakov, [Economic Censorship Games in Fraud Proofs](https://arxiv.org/pdf/2502.20334), Feb 2025; donnoh, [challenge period and strong censorship](https://ethresear.ch/t/optimistic-rollups-the-challenge-period-and-strong-censorship-attacks/21721), Feb 2025.
- **Rollups:** [OP Stack fault proof parameters](https://docs.optimism.io/op-stack/fault-proofs/reference); [BoLD economics](https://docs.arbitrum.io/how-arbitrum-works/bold/bold-economics-of-disputes); ETHBEAT [Stage 1 at 5 days](https://forum.ethbeat.org/t/stage-1-update-minimum-challenge-period-reduction-from-7d-to-5d/425), Apr 2026; [L2BEAT renamed ETHBEAT](https://cryptobriefing.com/l2beat-rebrands-ethbeat-privacy-staking/), Nov 2026.

## ***Related Notes***

---

*Where the pieces of this note come from and where they lead.*

- [[Intent-Based Interop and Solvers]] — Across's user side: relayers pay in seconds and wait out the window for refunds.
- [[Verifier's Dilemma and Watcher Incentives]] — why watchers stop watching, what would keep them awake, and who does it today.
- [[Prediction Market Resolution]] — how Polymarket and Kalshi decide outcomes, and why most disputes are about timing.
- [[Subjective Slashing and Dispute Resolution]] — using optimistic oracles and votes to judge faults with no signed evidence.
- [[Peer Prediction and Truthful Reporting]] — what voting with the majority rewards, and the alternatives.
- [[Restaking and Shared Security]] — cost of corruption versus profit from corruption, and Symbiotic resolvers that can use UMA.
- [[Accountability and BFT Forensics]] — the evidence-based alternative: proving who misbehaved instead of voting on it.
- [[Offchain Resolution and CCIP-Read Gateways]] — ENS verifiers that accept optimistic rollup roots after about 6 hours instead of the full window.
- [[Shared Sequencers]] — where optimistic settlement sits in a rollup's confirmation ladder.
- [[Rollup Escape Hatches and Forced Inclusion]] — the other censorship defense rollups need.
- [[Upgradeable Contracts and Admin Keys]] — upgrade timelocks, the same window-sizing problem with exiting in place of disputing.
- [[DAO Governance Attacks]] — false claims that a vote passed, and the other ways to win a DAO's vote.
- [[Fast Confirmation Rules]] — faster L1 confirmation that changes what a short window can rely on.
- [[Cross-Chain Bridge Security]] — optimistic bridges with fraud windows among other bridge designs.
- [[Succinct Light Clients]] and [[Proving Markets and Prover Incentives]] — the validity-proof alternative that removes the window at a proving cost.
- [[Proof-of-Stake Consensus]] — the L1 whose liveness every dispute depends on.
- [[Queueing Theory for Systems]] — Little's law behind the capital cost of a window.
- [[Failure Models]] and [[Byzantine Fault Tolerance]] — the 1-of-N honest assumption against honest-majority committees.
- [[Bribery and Commitment Attacks on Consensus]] — bribing voters instead of proposers, and alarm designs whose bribe grows with $n^2$.
