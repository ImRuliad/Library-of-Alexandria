---
aliases:
  - Private Order Flow
  - Protected Transactions
  - Private Mempools
  - Protect RPCs
  - Order-Flow Auctions
  - OFA
  - MEV-Share
  - MEV Blocker
  - Flashbots Protect
tags:
  - distributed-systems
  - frontier
  - blockchain
  - ethereum
  - mev
  - privacy
  - market-design
status: complete
sources:
  - https://docs.flashbots.net/flashbots-protect/overview
  - https://docs.flashbots.net/flashbots-protect/settings-guide
  - https://docs.flashbots.net/flashbots-protect/mev-share
  - https://docs.flashbots.net/flashbots-mev-share/overview
  - https://writings.flashbots.net/announcing-protect
  - https://www.theblock.co/amp/post/227310/flashbots-mev-share-ethereum-users
  - https://docs.mevblocker.io/concepts/order-flow-auction
  - https://docs.mevblocker.io/reference/api/transaction-endpoints
  - https://www.theblock.co/post/225023/ethereum-projects-come-together-on-mev-blocker-rpc-launch-to-share-profits-with-users
  - https://cow.fi/learn/special-mechanisms-group-acquires-mev-blocker-rpc-to-advance-state-of-the-art-backrunning-auction-infrastructure
  - https://dealroom.co/news/164919-gattaca-buys-mev-startup-blink-labs-handing-tokentus-a-portfolio-exit
  - https://buildernet.org/blog/introducing-buildernet
  - https://buildernet.org/docs/architecture
  - https://blog.stake.fish/mev-boost-relays-2026/
  - https://arxiv.org/html/2609.28115v1
  - https://arxiv.org/html/2505.19708v1
  - https://arxiv.org/pdf/2509.16052
  - https://arxiv.org/html/2410.12352v3
  - https://arxiv.org/html/2407.13931v1
  - https://arxiv.org/html/2603.27739v1
  - https://ben-weintraub.com/files/flashbots.pdf
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2026.22
  - https://greenfieldcapital.com/2026/08/10/the-state-of-ethereum-block-building-since-2024-part-ii-the-supply-side-builder-economics-and-orderflow-relationships/
created: 2026-12-25
updated: 2026-12-26
---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What the Public Mempool Leaks|What the Public Mempool Leaks]]
    - [[#How Much a Sandwich Can Take|How Much a Sandwich Can Take]]
    - [[#Private Means Trusted|Private Means Trusted]]
    - [[#Selling the Backrun Instead|Selling the Backrun Instead]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Path of a Protected Transaction|The Path of a Protected Transaction]]
    - [[#What Each Service Hides and Whom You Trust|What Each Service Hides and Whom You Trust]]
    - [[#Hints: The Privacy and Refund Dial|Hints: The Privacy and Refund Dial]]
    - [[#Refunds by Example|Refunds by Example]]
    - [[#Exclusive Flow and Builder Concentration|Exclusive Flow and Builder Concentration]]
    - [[#Where Protection Leaks|Where Protection Leaks]]
    - [[#The Double Use: Freezes and Escapes|The Double Use: Freezes and Escapes]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*A protected transaction skips Ethereum's public mempool and goes straight to a short list of block builders, sometimes through an auction that sells the right to trade after it and pays the sender back. It hides your trade from the crowd of bots, but only by trusting every party in that short list, and research in 2026 shows that the list leaks.*

- **What it is.** A "protect RPC" is a wallet endpoint that sends transactions privately instead of gossiping them to every node. The big Ethereum ones are Flashbots Protect (with MEV-Share), MEV Blocker, and Blink. They promise no front-running or sandwiching, no fees for reverted transactions, and refunds ([Flashbots](https://docs.flashbots.net/flashbots-protect/overview); [MEV Blocker](https://docs.mevblocker.io/concepts/order-flow-auction)).
- **Order-flow auctions (OFAs).** Instead of hiding everything, MEV-Share and MEV Blocker show searchers a trimmed view of your transaction and let them bid to **backrun** it (trade right after it). The default is that 90% of the winning bid goes back to you ([MEV-Share](https://docs.flashbots.net/flashbots-mev-share/overview); [MEV Blocker](https://docs.mevblocker.io/concepts/order-flow-auction)).
- **Whom you trust.** The RPC operator, every builder it forwards to, and every searcher who sees hints. Default Protect goes only to the Flashbots builder; its fast mode goes to all registered builders ([settings guide](https://docs.flashbots.net/flashbots-protect/settings-guide)).
- **It concentrates the builder market.** Private flow is a small share of transactions but most of the value. One measurement put exclusive transactions at 84% of fees in a sample of blocks ([Pahari and Canidio](https://arxiv.org/pdf/2509.16052)); builders who get it win more auctions and get sent more of it (see [[Blockspace Auctions and Builder Markets]]).
- **It leaks.** From July 2023 to June 2026, one entity ran 30,607 sandwiches on Ethereum transactions that had been sent privately, likely by matching MEV-Share and MEV Blocker feeds or using searchers' full-transaction access; reorged blocks exposed 2,875 more private victims ([Heimbach et al., Sep 2026](https://arxiv.org/html/2609.28115v1)).
- **It cuts both ways.** The same privacy shields people from sandwiches and shields freeze targets racing a stablecoin issuer; both sides of USDT freeze races used private channels, and evaders also paid proposers directly 122 times ([Wu et al.](https://arxiv.org/html/2603.27739v1); see [[Stablecoin Freezes and Issuer Blacklists]]).
- **As of December 25, 2026.** MEV Blocker now belongs to Consensys's Special Mechanisms Group (January 2026), Blink to Gattaca (October 2026), and Ethereum's in-protocol builder auction ([[Enshrined Proposer-Builder Separation]]) is set for mainnet on January 26, 2027. Encrypted mempools are the main proposed replacement, but they also block the auctions that pay users back ([SoK, AFT 2026](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2026.22)).

## ***The Problem***

---

*On a public chain, a pending transaction is broadcast to everyone before it is ordered. Anyone who can place a transaction before or after it can profit from knowing it, so broadcasting your trade is like announcing a large stock order to the floor before it executes.*

Ethereum nodes gossip pending transactions to each other through the public mempool so that whoever builds the next block can include them. That openness is a feature for censorship resistance (many parties can include you) and a bug for anything price-sensitive. A swap on an automated market maker (AMM) moves the price, and the transaction says exactly how far the sender will let it move (its slippage limit). A bot that sees it can buy first, let the victim buy at a worse price, and sell straight after: a **sandwich**. The ordering power behind this is covered in [[Fair Ordering]].

Since 2020 the practical answer has been to not broadcast. Send the transaction privately to the parties who build blocks, and nobody else sees it until it lands. That moves the problem rather than solving it:

- **Someone still sees it.** The builder, the RPC operator and, in an auction, searchers all see some or all of the transaction before it is ordered.
- **Private flow is valuable flow.** Builders that receive private transactions can build more valuable blocks and win more of the block auction, which concentrates block building (see [[Enshrined Proposer-Builder Separation]] and [[Blockspace Auctions and Builder Markets]]).
- **Privacy is neutral.** A channel that hides a retail swap from a sandwich bot equally hides a sanctioned address's escape from an issuer's freeze.

This note covers the systems people use today: what they hide, whom they ask you to trust, how their auctions pay users, where they leak, and what might replace them.

## ***Foundations***

---

*Four ideas carry the rest: what a pending transaction reveals, how much a sandwich can take from it, why "private" always means "trusted by someone", and how an auction can sell the harmless part of the opportunity back to the user.*

### What the Public Mempool Leaks

A signed Ethereum transaction carries its target contract, its calldata (which function, which tokens, how much, what minimum output), its gas price and its sender. For a swap the calldata includes `amountOutMin`, the worst price the sender will accept. Everything a sandwich needs is there.

Two kinds of trading on someone else's transaction matter here:

| Strategy | Placement | Effect on the sender |
|---|---|---|
| **Front-run / sandwich** | Before (and after) the victim | Worse price, up to the slippage limit |
| **Backrun** | Right after the victim | None directly; it captures the price gap the victim's trade opened (arbitrage against other venues) |

Backrunning is the harmless half. That asymmetry is what order-flow auctions exploit.

### How Much a Sandwich Can Take

On a constant-product AMM with reserves $x$ (token sold) and $y$ (token bought), any trade keeps $x \cdot y = k$ (ignoring fees). If a victim trades in $\Delta x$ expecting $\hat{y}$ out and sets slippage tolerance $s$, they accept any output of at least

$$
y_{\min} = (1 - s)\,\hat{y}
$$

The attacker picks a front-run size $a$ that pushes the victim's output exactly to $y_{\min}$, then sells back after the victim. The victim's loss is bounded by the slippage they allowed:

$$
\text{loss} = \hat{y} - y_{\text{received}} \le s \cdot \hat{y}
$$

*In plain English:* the slippage setting is the most a sandwich can take, and a sandwich bot's job is to take nearly all of it. The attacker's profit is roughly the victim's loss, minus pool fees and gas.

*Worked example (illustrative numbers, computed with no pool fee).* A pool holds 1,000 ETH and 2,000,000 USDC. A user swaps 20,000 USDC for ETH with 1% slippage. Expected output is 9.901 ETH, so the minimum is 9.802 ETH.

1. The bot buys first with about 10,126 USDC and receives about 5.037 ETH.
2. The user's swap now returns 9.802 ETH, exactly the minimum. The user lost about 0.099 ETH (about \$198 at \$2,000).
3. The bot sells its 5.037 ETH back and ends with about 202 USDC profit, before gas.

Sent privately to an honest builder, the same swap returns 9.901 ETH.

### Private Means Trusted

A private transaction is still seen by whoever handles it before inclusion. Call the set of parties who see the plaintext (or enough of it to act) before the block is final the **exposure set** $E$:

$$
E = \{\text{RPC operator}\} \cup \{\text{builders it forwards to}\} \cup \{\text{searchers who see hints}\} \cup \{\text{anyone who sees a block that later reorgs}\}
$$

*In plain English:* the transaction is safe from a sandwich only if nobody in $E$ sandwiches it or passes it on. Sending to more builders makes inclusion faster and more certain (more chances to land) but grows $E$; sending to one builder shrinks $E$ but makes that builder a single point of censorship and delay. Every service in this note is a choice of $E$.

This is the old [[Byzantine Fault Tolerance|Byzantine]] trade-off in market form: the system is safe only while every party in the trusted set behaves, and there is no protocol check that they do. A builder that front-runs its own private flow, or a searcher that reuses hints outside the auction, breaks nothing the chain can detect.

### Selling the Backrun Instead

If a backrun doesn't hurt the user and is worth money, the user can sell it. An **order-flow auction** shows searchers a limited view of the transaction (a hint), lets them bid for the right to place a backrun right after it, and makes the winning searcher's bundle pay part of its bid back to the user. The builder includes the user's transaction and the backrun together, atomically, so nobody can insert a trade in front ([MEV-Share](https://docs.flashbots.net/flashbots-mev-share/overview)). Done well, the user is shielded from front-running and gets paid for the value they created. Done badly, the hint is enough to front-run with, which is the leak in [[#Where Protection Leaks|Where Protection Leaks]].

## ***How We Got Here***

---

*Private relaying began as a way for searchers to stop fighting in the public mempool, became a retail product in 2021, turned into auctions that pay users in 2023, and by 2026 is being rebuilt around trusted hardware and an in-protocol builder auction.*

```mermaid
timeline
    title Private order flow on Ethereum
    2021 : Flashbots bundles dominate private MEV
         : Flashbots Protect public beta (Oct 6)
    2022 : The Merge, MEV-Boost relays
         : IMC paper finds 80%+ of MEV via Flashbots
    2023 : MEV Blocker launches (Apr 5)
         : MEV-Share beta (Apr 20)
    2024 : BuilderNet, TEE builders sharing flow (Nov 18)
    2025 : Private RPC benchmark (Feb)
         : Issuers and evaders both route freezes privately
    2026 : SMG (Consensys) buys MEV Blocker (Jan 26)
         : Protected-flow sandwich study (Sep)
         : Gattaca buys Blink (Oct 22)
         : Glamsterdam ePBS set for Jan 26, 2027
```

- **2021 to 2022, private pools take over MEV.** Searchers sent bundles straight to miners through Flashbots instead of fighting gas wars in public. Weintraub et al. found 81.1% of MEV extracted from November 2021 to March 2022 went through Flashbots and 13.2% through other private pools, with only 5.6% public. Private pools didn't stop sandwiches: 81.15% of the 99,928 sandwiches they found used Flashbots. Extraction moved out of view rather than going away ([IMC 2022](https://ben-weintraub.com/files/flashbots.pdf)).
- **Oct 6, 2021, Protect for users.** Flashbots launched a public beta of Protect, an RPC that routed transactions needing front-running protection to Flashbots and sent plain transfers and approvals to the public mempool. The pitch was front-running protection, no fees for failed transactions and block priority ([Flashbots](https://writings.flashbots.net/announcing-protect)).
- **Apr 2023, auctions that pay users.** CoW Swap, Agnostic Relay and Beaver Build launched MEV Blocker on April 5, with at least 90% of winning backrun bids going to users ([The Block](https://www.theblock.co/post/225023/ethereum-projects-come-together-on-mev-blocker-rpc-launch-to-share-profits-with-users)). Flashbots released the MEV-Share beta inside Protect on April 20, with user-set privacy hints ([The Block](https://www.theblock.co/amp/post/227310/flashbots-mev-share-ethereum-users)).
- **2023 to 2024, the concentration problem is measured.** Öz et al. found exclusive flow made up 66.69% of block value using 19.6% of gas, and three builders produced about 80% of blocks from October 2023 to March 2024 ([arXiv 2407.13931](https://arxiv.org/html/2407.13931v1)). Wang et al. found private flow at about 12% of transactions but 54.59% of block value, with the top three builders winning over 95% of auctions ([arXiv 2410.12352](https://arxiv.org/html/2410.12352v3)).
- **Nov 18, 2024, BuilderNet.** Flashbots, Beaverbuild and Nethermind launched a builder network running in trusted execution environments (TEEs), where each instance shares the flow it receives with the others and refunds are paid by an open rule. It was pitched as a way to "neutralize exclusive orderflow deals" ([BuilderNet](https://buildernet.org/blog/introducing-buildernet)). The hardware is covered in [[Confidential Computing]], the design and what became of it in [[TEE-Attested Block Building]].
- **2025, freezes go private.** USDT's issuer returned to private submission at scale in 2025 (74 observed private submissions), and USDC's issuer adopted it from December 2024; evaders had used private channels since November 2022 ([Wu et al.](https://arxiv.org/html/2603.27739v1)).
- **2026, consolidation and audit.** Consensys's Special Mechanisms Group bought MEV Blocker (announced January 26), Gattaca bought Blink's operator (October 22), and Heimbach et al. published the first cross-chain study of sandwiches on protected flow (September 23).

## ***How It Works***

---

*Follow one swap from wallet to block, then compare what each service shows and to whom. The interesting parts are the knobs (hints, builder lists, refund splits) and the places where the trust assumptions break.*

### The Path of a Protected Transaction

```mermaid
sequenceDiagram
    participant W as Wallet
    participant R as Protect RPC / OFA node
    participant S as Searchers
    participant B as Builders
    participant P as Proposer
    W->>R: eth_sendRawTransaction (signed swap)
    R->>R: simulate; drop if it would revert
    R-->>S: hint (hash, pool, "a swap happened")
    S->>R: backrun bundle + bid
    R->>R: simulate bundles, pick best rebate for user
    R->>B: user tx + winning backrun (atomic), refund condition
    B->>P: block bid (via relay or, after ePBS, in protocol)
    P-->>W: included; refund paid to tx.origin
```

1. **Submit.** The wallet sends a normal signed transaction to the RPC instead of a public node.
2. **Simulate.** The RPC checks the transaction would succeed. Protect doesn't include reverting transactions unless the sender sets `canRevert` ([settings guide](https://docs.flashbots.net/flashbots-protect/settings-guide)); MEV Blocker's `/noreverts` endpoint gives the same guarantee ([MEV Blocker endpoints](https://docs.mevblocker.io/reference/api/transaction-endpoints)).
3. **Hint and auction.** The RPC shares a hint with searchers and collects backrun bundles. MEV-Share nodes accept only backruns ([MEV-Share](https://docs.flashbots.net/flashbots-mev-share/overview)). MEV Blocker picks the bundle with the highest rebate for the user, not the highest fee to the validator ([MEV Blocker](https://docs.mevblocker.io/concepts/order-flow-auction)).
4. **Forward.** The user's transaction and the winning backrun go to builders as an atomic bundle, with the condition that the user is paid.
5. **Retry or drop.** Default Protect retries for 25 blocks and then drops the transaction ([settings guide](https://docs.flashbots.net/flashbots-protect/settings-guide)).
6. **Refund.** The refund goes to `tx.origin` (or a chosen address) in the same block.

### What Each Service Hides and Whom You Trust

| Service and mode | Who sees the transaction before inclusion | Refund | Notes |
|---|---|---|---|
| **Flashbots Protect, default** | Flashbots builder; MEV-Share searchers see `hash` and `default_logs` | 90% of MEV to `tx.origin`, 10% to validator; 100% of gas refund | Retries 25 blocks; reverting transactions not included ([settings](https://docs.flashbots.net/flashbots-protect/settings-guide)) |
| **Flashbots Protect, fast** | All registered builders; full transaction (minus signature) to searchers in TEEs, chosen hints to others | Larger share to validators to speed inclusion | Bigger exposure set for faster landing |
| **Flashbots Protect, `hint=hash` only** | Builders; searchers see only a hash | Very likely smaller refund | Flashbots calls this full privacy ([MEV-Share page](https://docs.flashbots.net/flashbots-protect/mev-share)) |
| **MEV Blocker, `/fast`** | Curated searchers with API keys (no signatures; slippage stripped from swaps; some decoys); bonded builders | 90% of backrun value to user; 90% of attributable builder fees as gas rebates | Builders pay weekly dues, not per-transaction fees ([MEV Blocker](https://docs.mevblocker.io/concepts/order-flow-auction)) |
| **MEV Blocker, `/fullprivacy`** | Builders only | None | "Maximum privacy, no rebates" ([endpoints](https://docs.mevblocker.io/reference/api/transaction-endpoints)) |
| **Blink, Merkle** | Approved searchers see the full transaction | Small or none in the 2025 benchmark | Merkle later merged into Blink ([Heimbach et al.](https://arxiv.org/html/2609.28115v1); [benchmark](https://arxiv.org/html/2505.19708v1)) |
| **BuilderNet** | BuilderNet, run without external operators; since September 2026 its builder nodes are not in TEEs ([docs](https://buildernet.org/docs/architecture)) | Refund rule based on value contributed | Launched as TEEs run by several approved operators ([BuilderNet](https://buildernet.org/blog/introducing-buildernet)); see [[TEE-Attested Block Building]] |
| **Public mempool** | Everyone | None | Most resistant to a single censor |

Two patterns stand out. Every refund needs someone to see enough to price the backrun, so refund and privacy pull against each other. And adding builders (Protect's `builder` parameter, fast mode) requires "trusting that builder", in Flashbots' own words ([settings guide](https://docs.flashbots.net/flashbots-protect/settings-guide)).

### Hints: The Privacy and Refund Dial

MEV-Share hints are the clearest version of the dial. Each one reveals a field; naming any hint turns off the unnamed ones ([settings guide](https://docs.flashbots.net/flashbots-protect/settings-guide)):

| Hint | Reveals |
|---|---|
| `hash` | Transaction or bundle hash only (alone, this is full privacy) |
| `default_logs` | For Curve, Balancer and Uniswap-style swaps, only the pool and the fact that a swap happened |
| `logs` | All logs the transaction emits |
| `contract_address` | The contract called |
| `function_selector` | The 4-byte function ID (and the contract) |
| `calldata` | The full input data (and selector and contract) |
| `full` | Everything except the signature |

Flashbots offers three presets: default (hash plus partial swap logs), Max Privacy (`hint=hash`, which "will very likely decrease refunds"), and Max Refund (calldata, contract, selector and logs) ([MEV-Share page](https://docs.flashbots.net/flashbots-protect/mev-share)). A searcher who sees only "a swap happened in pool P" can still bid blind: send a backrun that checks the pool's state after the user's trade and arbitrages whatever gap it finds.

### Refunds by Example

*Worked example (illustrative numbers).* A user swaps on a DEX and opens a price gap worth 0.02 ETH to arbitrage against another venue.

| Step | Default MEV-Share split |
|---|---|
| Searchers compete; winning bid | 0.018 ETH (searcher keeps 0.002) |
| User refund (90% of bid) | 0.0162 ETH to `tx.origin` |
| Validator share (10%) | 0.0018 ETH |

The refund condition rides with the bundle, so a builder that includes the backrun without paying the user produces an invalid bundle under MEV-Share's terms. That is a contractual check, not a chain rule: the builder has to honour it.

How much users actually get depends on searcher competition and hint quality. CoW DAO's own benchmark sent 273 identical transactions through four RPCs from December 6, 2024 to January 16, 2025. Average backrun value per transaction was 0.00350 ETH on MEV Blocker, 0.00173 on Blink, 0.00108 on Merkle and 0.00088 on Flashbots; MEV Blocker and Flashbots returned all of it to users. Mean blocks to inclusion ranged from 1.34 (MEV Blocker) to 1.86 (Merkle) ([arXiv 2505.19708](https://arxiv.org/html/2505.19708v1)). The authors are from CoW DAO, then a co-owner of MEV Blocker, the sample is about five weeks, and several differences are only marginally significant, so read it as one data point.

### Exclusive Flow and Builder Concentration

Private flow is a minority of transactions and a majority of builder revenue:

| Study | Window | Private or exclusive share |
|---|---|---|
| Öz et al. | Oct 2023 to Mar 2024 | Exclusive flow 66.69% of block value, 19.6% of gas ([arXiv 2407.13931](https://arxiv.org/html/2407.13931v1)) |
| Wang et al. | Jan 2023 to May 2024 | Private flow about 12% of transactions, 54.59% of block value ([arXiv 2410.12352](https://arxiv.org/html/2410.12352v3)) |
| Pahari and Canidio | 8 minutes, Dec 3, 2024 (15,097 relay blocks) | 642 of 5,576 included transactions exclusive but 84% of fees (77.2% after re-labelling) ([arXiv 2509.16052](https://arxiv.org/pdf/2509.16052)) |

The mechanism is a feedback loop. A builder with more private flow can build a more valuable block, so it can bid less aggressively and still win; flow providers send their flow to builders that win often; so the winner gets more flow. Wang et al. found the top three builders bid 26.87% lower than others while winning over 95% of auctions, and model the loop as converging to monopoly. Some exclusivity is direct: Wintermute sent over 95% of its bundles to rsync-builder ([arXiv 2410.12352](https://arxiv.org/html/2410.12352v3)). Pahari and Canidio found named sender-builder relationships explained only about 7% of exclusive value, so most exclusivity comes from elsewhere ([arXiv 2509.16052](https://arxiv.org/pdf/2509.16052)). The auction side of this story is in [[Blockspace Auctions and Builder Markets]]; the in-protocol auction that changes the relay part is [[Enshrined Proposer-Builder Separation]].

### Where Protection Leaks

Heimbach, Solmaz, Öz and Ferreira Torres studied sandwiches on protected flow across six chains from July 1, 2023 to June 30, 2026 ([arXiv 2609.28115](https://arxiv.org/html/2609.28115v1)):

| Chain | Sandwiches on protected flow | Attackers | Gross profit |
|---|---|---|---|
| Solana | 28,042,725 | 8,631 bots | \$383.4M |
| Tron | 38,567 | 12 bots (4 entities) | \$0.90M |
| Ethereum | 30,607 | 7 bots (1 entity) | \$0.62M |
| Base | 1,889 | 4 bots | \$3,031 |

Arbitrum and Monad showed no persistent attackers. On Ethereum, the authors point to three exposure paths and rule out builders as a concentrated source:

- **Cross-feed correlation.** MEV-Share identifies transactions by a double-hashed ID; MEV Blocker shares real transactions mixed with decoys. A searcher on both feeds can double-hash MEV Blocker's hashes and match them against MEV-Share, which separates real transactions from decoys and combines details neither feed gives alone. 28.3% of attributed victims appear in both feeds; the authors call this "a plausible exposure mechanism", not a confirmed one.
- **Full disclosure to approved searchers.** Blink appears for 62.2% of attributed victims and is the only OFA seen for 33.4%. Since Blink and Merkle give approved searchers the whole transaction, no inference is needed, though the authors stress this doesn't prove the attacker got it there.
- **Reorgs.** A block that is broadcast and then dropped publishes its private transactions. Across 9,297 reorged blocks (January 2024 to June 2026), 56,730 swaps were private when proposed; 2,875 were later sandwiched, including 793 that never reappeared in the public mempool. One bot hit 55% of those. See [[Proposer Boost and Reorg Attacks]] for why reorgs happen.

The authors conclude that front-running protection can give "substantially weaker guarantees than users expect". In the language of the exposure set: $E$ included searchers on two feeds whose combination nobody designed for, plus anyone watching blocks that later reorged.

### The Double Use: Freezes and Escapes

Stablecoin freezes are ordinary transactions racing other transactions ([[Stablecoin Freezes and Issuer Blacklists]]). Wu et al.'s data shows both sides use private channels ([arXiv 2603.27739](https://arxiv.org/html/2603.27739v1)):

| Side | Private submission observed |
|---|---|
| USDT evaders | From November 2022, 116 instances |
| USDT issuer | Sporadic from March 2022, then 74 at scale in 2025 |
| USDC issuer and evaders | Issuer from December 2024; both sides afterwards "in small but comparable numbers" |
| Direct payments | 122 cases of evaders sending ETH straight to block fee recipients outside the fee mechanism |

The authors call all of these lower bounds, because private routing is mostly invisible onchain. They used public Flashbots Protect and MEV-Share data to flag possible private submissions, and don't classify each event by channel. The lesson is structural: privacy that protects a retail swap from a bot equally protects a laundering address from an issuer, and whoever controls ordering ends up selling to both.

## ***Where It Is Now***

---

*As of December 25, 2026: the main protect RPCs have changed hands, the builder market is about to move partly in-protocol, a peer-reviewed SoK frames encrypted mempools as the alternative, and the first large audit of "protected" flow has shown it leaks.*

- **Ownership.** MEV Blocker was acquired by Special Mechanisms Group, Consensys's mechanism design group (announced January 26, 2026). At that point it reported more than 4.5 million unique users and 6,177 ETH in rebates paid; CoW DAO stays focused on CoW Protocol and CoW Swap ([CoW DAO](https://cow.fi/learn/special-mechanisms-group-acquires-mev-blocker-rpc-to-advance-state-of-the-art-backrunning-auction-infrastructure)). Gattaca, a London infrastructure company, bought Blink Labs' operator on October 22, 2026; the seller said Blink processes more than 15 million transactions a day across chains ([dealroom](https://dealroom.co/news/164919-gattaca-buys-mev-startup-blink-labs-handing-tokentus-a-portfolio-exit)). Consensys also makes MetaMask, so one company now owns a major wallet and a major OFA.
- **Products today.** Protect's default sends only to the Flashbots builder with a 90/10 refund split; its `/fast` endpoint shares full transactions with searchers running in TEEs ([settings guide](https://docs.flashbots.net/flashbots-protect/settings-guide)). MEV Blocker's current docs describe bonded builders paying weekly dues, curated searchers with API keys, decoys, and 90% rebates ([MEV Blocker](https://docs.mevblocker.io/concepts/order-flow-auction)).
- **BuilderNet left its enclaves.** Its docs say that while it is "transitioning to a new security model" its nodes "are not running in TEEs", though backrunning and routing services still are ([BuilderNet](https://buildernet.org/docs/architecture)). For now, sending it private flow means trusting the operator again. Its share of MEV-Boost blocks was 15.0% in October 2026, down from 29.8% a year earlier ([stake.fish](https://blog.stake.fish/mev-boost-relays-2026/)). See [[TEE-Attested Block Building]].
- **Audit.** The September 2026 study found one entity running 30,607 sandwiches on Ethereum protected flow, with the largest bot active from November 2025 to June 2026 ([arXiv 2609.28115](https://arxiv.org/html/2609.28115v1)).
- **Protocol changes.** Glamsterdam, with enshrined PBS (EIP-7732), is live on testnets and set for Ethereum mainnet on January 26, 2027 (see [[Enshrined Proposer-Builder Separation]]). It replaces the relay's escrow role but not private order flow. FOCIL inclusion lists, declined for Hegotá on December 10, 2026 ([ethereum.org](https://ethereum.org/roadmap/hegota/)), would guarantee inclusion but not position, and wouldn't cover private MEV transactions (see [[Fair Ordering]]).
- **Encrypted mempools ([[Encrypted Mempools and Threshold Decryption]]).** Passerat-Palmbach's SoK (AFT 2026, October 2) traces threshold-encrypted mempools from Shutter and Ferveo to designs with batched decryption, silent setup, epochless encryption and collision-free encoding, and maps them onto Ethereum's EIP-8105 and LUCID debate. It argues they block toxic MEV but also block the same-block auctions that refund users, and proposes "programmable privacy", where trusted code acts on encrypted state before it is revealed ([AFT 2026](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2026.22)).

## ***Trade-offs & Open Problems***

---

*Every design here trades who sees your transaction against how fast it lands and how much you get back, and none of the trust is checked by the protocol. The open questions are whether hardware or cryptography can shrink the trusted set without killing refunds, and what neutral ordering means when privacy helps both victims and evaders.*

- **Privacy vs refund.** A refund needs searchers to see enough to price a backrun; full privacy pays nothing. Hints and decoys try to give searchers just enough, and the 2026 audit shows that combining feeds can undo the trimming.
- **Privacy vs inclusion.** Fewer builders means a smaller exposure set but slower inclusion and a single point of censorship. More builders means faster landing and more parties to trust.
- **Trust is contractual.** Refund conditions, "no front-running" promises, searcher curation and TEE attestations are enforced by reputation, bonds and hardware vendors, not by consensus. A dishonest member of the exposure set leaves no protocol-visible trace.
- **Concentration.** Private flow rewards builders who already win, which threatens censorship resistance and lowers proposer revenue in Wang et al.'s model ([arXiv 2410.12352](https://arxiv.org/html/2410.12352v3)). BuilderNet's flow sharing was one counter, but its share of blocks roughly halved in the year to October 2026 ([stake.fish](https://blog.stake.fish/mev-boost-relays-2026/)); Greenfield suggests slower blocks and lost flow relationships, as a hypothesis ([Greenfield](https://greenfieldcapital.com/2026/08/10/the-state-of-ethereum-block-building-since-2024-part-ii-the-supply-side-builder-economics-and-orderflow-relationships/); see [[Blockspace Auctions and Builder Markets]]).
- **Vertical integration.** A wallet company owning an OFA (Consensys and MEV Blocker), or an OFA operator also running builders or searchers, raises the question of whose interest the routing serves.
- **Reorgs as a leak.** Any private transaction in a block that later reorgs becomes public. Reducing reorgs ([[Reorg-Resilient Fork Choice]]) is also a privacy fix.
- **Dual use.** The same channels protect users from sandwiches and help freeze targets outrun issuers. Neutral ordering and censorship resistance can't tell the two apart ([[Stablecoin Freezes and Issuer Blacklists]]).
- **Encrypted mempools.** They promise to hide contents from everyone until the order is fixed, but need a threshold committee or other trust, add latency, and remove the backrun auctions that pay users ([AFT 2026](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2026.22)). Whether "programmable privacy" in TEEs can keep refunds without reopening the leak is open.
- **Measurement.** Every figure here is a lower bound: private flow is invisible until it lands, and only some services publish data.

## ***Resources***

---

*Official docs for how the services behave; three measurement papers for concentration; the 2026 audit and the freeze paper for where protection fails; the SoK for what comes next.*

- [Flashbots Protect overview](https://docs.flashbots.net/flashbots-protect/overview), [settings guide](https://docs.flashbots.net/flashbots-protect/settings-guide) and [MEV-Share refunds](https://docs.flashbots.net/flashbots-protect/mev-share)
- [Flashbots, MEV-Share overview](https://docs.flashbots.net/flashbots-mev-share/overview)
- [Flashbots, Announcing Flashbots Protect](https://writings.flashbots.net/announcing-protect) (Oct 6, 2021)
- [The Block, Flashbots rolls out MEV-Share](https://www.theblock.co/amp/post/227310/flashbots-mev-share-ethereum-users) (Apr 20, 2023)
- [MEV Blocker, order flow auction](https://docs.mevblocker.io/concepts/order-flow-auction) and [transaction endpoints](https://docs.mevblocker.io/reference/api/transaction-endpoints)
- [The Block, MEV Blocker launch](https://www.theblock.co/post/225023/ethereum-projects-come-together-on-mev-blocker-rpc-launch-to-share-profits-with-users) (Apr 5, 2023)
- [CoW DAO, SMG acquires MEV Blocker](https://cow.fi/learn/special-mechanisms-group-acquires-mev-blocker-rpc-to-advance-state-of-the-art-backrunning-auction-infrastructure) (Jan 26, 2026)
- [dealroom, Gattaca buys Blink Labs](https://dealroom.co/news/164919-gattaca-buys-mev-startup-blink-labs-handing-tokentus-a-portfolio-exit) (Oct 22, 2026)
- [BuilderNet, Introducing BuilderNet](https://buildernet.org/blog/introducing-buildernet) (Nov 18, 2024) and [current overview](https://buildernet.org/docs/architecture)
- [stake.fish, MEV-Boost relays in 2026](https://blog.stake.fish/mev-boost-relays-2026/) (Oct 29, 2026), builder shares
- [Heimbach, Solmaz, Öz and Ferreira Torres, No Place to Hide: An Analysis on Protected Order Flow Sandwich Attacks](https://arxiv.org/html/2609.28115v1) (arXiv, Sep 23, 2026)
- [Vinyas and Janicot, Private MEV Protection RPCs: Benchmark Study](https://arxiv.org/html/2505.19708v1) (CoW DAO, Feb 24, 2025)
- [Pahari and Canidio, How Exclusive are Ethereum Transactions? Evidence from non-winning blocks](https://arxiv.org/pdf/2509.16052) (Nov 2025)
- [Wang et al., Private Order Flows and Builder Bidding Dynamics](https://arxiv.org/html/2410.12352v3)
- [Öz, Sui, Thiery and Matthes, Who Wins Ethereum Block Building Auctions and Why?](https://arxiv.org/html/2407.13931v1) (Jul 2024)
- [Wu et al., Ordering Power is Sanctioning Power](https://arxiv.org/html/2603.27739v1) (arXiv, Mar 29, 2026)
- [Weintraub, Ferreira Torres, Nita-Rotaru and State, A Flash(bot) in the Pan](https://ben-weintraub.com/files/flashbots.pdf) (IMC 2022)
- [Passerat-Palmbach, SoK: Encrypted Mempools Through the MEV Lens](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2026.22) (AFT 2026)

## ***Related Notes***

---

*Where ordering power comes from, the markets private flow feeds, and the other places the same trust trade-off shows up.*

- [[Fair Ordering]] — why transaction order is worth money, sandwiches, and protocol-level fixes including encrypted mempools and FOCIL.
- [[Enshrined Proposer-Builder Separation]] — the builder auction moving into Ethereum's protocol; private flow is what builders compete on.
- [[Blockspace Auctions and Builder Markets]] — how the block auction works, why exclusive flow concentrates it, and the merging that gives losing builders a share.
- [[Stablecoin Freezes and Issuer Blacklists]] — freezes as an ordering race, with both issuers and evaders going private.
- [[Based Preconfirmations and Proposer Lookahead]] — private order-flow and inclusion deals with proposers.
- [[Intent-Based Interop and Solvers]] — solvers and batch auctions, another way to hide trades and share surplus.
- [[Bundler and Paymaster Markets]] — sponsored transactions pushed onto private mempools.
- [[Proposer Boost and Reorg Attacks]] and [[Reorg-Resilient Fork Choice]] — reorgs, which publish private transactions.
- [[Approval and Permit Phishing]] — revoking a phished permission is a race that private submission can help win.
- [[Transaction Simulation for Wallet Security]] — the simulation step wallets and RPCs run before sending.
- [[TEE-Attested Block Building]] — builders inside trusted hardware: what an attestation proves, and why BuilderNet's nodes stepped out of it.
- [[Confidential Computing]] — the TEEs behind fast-mode searchers and, until 2026, BuilderNet's nodes.
- [[Byzantine Fault Tolerance]] — the general problem of a trusted set that might misbehave.
- [[Proof-of-Stake Consensus]] — slots, proposers and builders on Ethereum.
- Planned: [[Encrypted Mempools and Threshold Decryption]] (the main proposed replacement) and [[Transaction Relay and Mempool Sync]] (how the public mempool gossips what private flow avoids).
