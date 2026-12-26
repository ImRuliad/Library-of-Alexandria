---
aliases:
  - Blockspace Auctions
  - Block Auctions
  - Builder Markets
  - Builder Concentration
  - MEV-Boost Auction
  - Bid Adjustment
  - Optimistic Relaying
  - Multi-Party Block Construction
  - MPBC
  - Relay Block Merging
tags:
  - distributed-systems
  - frontier
  - blockchain
  - ethereum
  - mev
  - mechanism-design
  - auctions
status: complete
sources:
  - https://ethresear.ch/t/bid-cancellations-considered-harmful/15500
  - https://ethresear.ch/t/empirical-analysis-of-builders-behavioral-profiles-bbps/16327
  - https://ethresear.ch/t/introduction-to-optimistic-v3-relays/22066
  - https://ethresear.ch/t/relay-block-merging-boosting-value-censorship-resistance/22592
  - https://ethresear.ch/t/trustless-payments-right-vibe-more-trust/23531
  - https://ethresear.ch/t/building-towards-multi-party-block-construction/24975
  - https://ethresear.ch/t/epbs-distilled/25800
  - https://collective.flashbots.net/t/the-block-auction-infrastructure-race/4734
  - https://collective.flashbots.net/t/the-geography-of-block-building/5367
  - https://collective.flashbots.net/t/trustless-payments-and-relays/5761
  - https://relay-docs.ultrasound.money/builders/bid-adjustment/
  - https://relay-docs.ultrasound.money/builders/optimistic-relaying-builder-guide/
  - https://relay-docs.ultrasound.money/builders/floor-bid/
  - https://relay-docs.ultrasound.money/builders/bid-forwarding/
  - https://relay-docs.ultrasound.money/epbs/builder-auction/
  - https://relay-docs.ultrasound.money/epbs/post-epbs/
  - https://gist.github.com/JustinDrake/58e531e5b4322c000c8e509368dfbb26
  - https://gist.github.com/blombern/c2550a5245d8c2996b688d2db5fd160b
  - https://research.lido.fi/t/lido-on-ethereum-call-for-relay-providers/2844/33
  - https://research.lido.fi/t/ethereum-mev-extraction-and-rewards-part-2-revisiting-stance-in-light-of-epbs/11818
  - https://docs.blockspace.forum/mpbc/builders/
  - https://everstake.com/resources/blog/multi-party-block-construction-mpbc-ethereum
  - https://ethdaily.io/multi-party-blocks-go-live-on-ethereum
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2026.19
  - https://arxiv.org/html/2606.06633
  - https://arxiv.org/pdf/2607.11240
  - https://arxiv.org/pdf/2603.16333
  - https://arxiv.org/html/2412.18074v2
  - https://arxiv.org/html/2410.12352v3
  - https://arxiv.org/html/2407.13931v1
  - https://arxiv.org/html/2405.01329v4
  - https://arxiv.org/html/2405.01329v5
  - https://arxiv.org/html/2312.14510v3
  - https://arxiv.org/pdf/2311.09083
  - https://arxiv.org/abs/2305.19150v2
  - https://hackmd.io/@dataalways/latency-is-money
  - https://bitquery.io/investigations/ethereum-block-builders-titan-profit
  - https://blog.stake.fish/mev-boost-relays-2026/
  - https://greenfieldcapital.com/2026/08/10/the-state-of-ethereum-block-building-since-2024-part-ii-the-supply-side-builder-economics-and-orderflow-relationships/
  - https://dlnews.com/articles/defi/who-profited-when-a-defi-trader-lost-fifty-million-on-aave-and-cow-swap/
  - https://www.relayscan.io/builder-profit?t=24h
  - https://www.relayscan.io/
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Is Being Sold|What Is Being Sold]]
    - [[#First Price, Second Price, Open and Sealed|First Price, Second Price, Open and Sealed]]
    - [[#Why the Winner Pays the Runner-Up's Value|Why the Winner Pays the Runner-Up's Value]]
    - [[#The Last Look and the Winner's Curse|The Last Look and the Winner's Curse]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#One Slot of the MEV-Boost Auction|One Slot of the MEV-Boost Auction]]
    - [[#Cancellations and the Floor|Cancellations and the Floor]]
    - [[#Optimistic Relaying|Optimistic Relaying]]
    - [[#Bid Adjustment, a Second Price in Disguise|Bid Adjustment, a Second Price in Disguise]]
    - [[#Why the Market Concentrates|Why the Market Concentrates]]
    - [[#Where the Money Goes|Where the Money Goes]]
    - [[#Block Merging and Multi-Party Blocks|Block Merging and Multi-Party Blocks]]
    - [[#What a Sealed In-Protocol Channel Does|What a Sealed In-Protocol Channel Does]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Every 12 seconds Ethereum sells one item: the right to fill the next block. The sale is a fast open auction run by a few relays, and one builder, Titan, wins about half of it. The auction itself is fierce. The concentration comes from what happens before it, in private deals over who gets to see which transactions, and an auction can only make the winner pay what the runner-up could have paid.*

- **The auction.** Builders send whole blocks with bids to **relays**; the proposer takes the highest. Bids are public while the auction runs, so it behaves like an ascending auction in which the winner pays about the second-highest value ([Alextes, Ultra Sound](https://ethresear.ch/t/trustless-payments-right-vibe-more-trust/23531)).
- **The race.** At the busiest relay the best bid changed every 84 ms (median) in early 2023, 20 ms in late 2024 and 13 ms in July 2025 ([Flashbots](https://collective.flashbots.net/t/the-block-auction-infrastructure-race/4734); [Flashbots](https://collective.flashbots.net/t/the-geography-of-block-building/5367)). Relays now accept bids from bonded builders without checking the block first, and hold collateral instead.
- **The concentration.** In October 2026 Titan built 52.4% of MEV-Boost blocks and Quasar 20.6% ([stake.fish](https://blog.stake.fish/mev-boost-relays-2026/)). Profit is far more skewed: in the 30 days to December 10, Titan had 51% of blocks and 93% of builder profit ([Bitquery](https://bitquery.io/investigations/ethereum-block-builders-titan-profit)).
- **The cause.** Exclusive order flow. A block's value is mostly transactions that only one builder has, and the gap between the best and second-best block is what the winner keeps.
- **The counter-move.** Since September 16, 2026, three relays append transactions from losing builders to the winning block and split the extra value four ways ([Everstake](https://everstake.com/resources/blog/multi-party-block-construction-mpbc-ethereum)). The sums are small so far.
- **What changes next.** [[Enshrined Proposer-Builder Separation]] adds a sealed first-price channel straight to the proposer, planned for January 26, 2027. Theory says a second-price relay can't survive beside it, and that open bidding is fragile ([Mazorra, Pan and Schlegel, AFT 2026](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2026.19)).

## ***The Problem***

---

*A block is worth whatever its builder can earn by choosing and ordering transactions. Ethereum wants that value to reach ordinary validators rather than the few who are good at extracting it, so it holds an auction. How well that works depends on the auction's rules and on whether the bidders are anywhere near equal.*

[[Enshrined Proposer-Builder Separation]] explains why building and proposing were split: building well needs private transactions, capital and speed that a home staker doesn't have. Selling the job lets every proposer earn roughly what an expert would, as long as experts compete to buy it. That note covers the *escrow* question (how two parties who don't trust each other swap a block for a payment). This one covers the *market* question.

Three things can go wrong with a market like this:

- **The seller is underpaid.** If the best builder is far ahead, it needs to beat only the second best, and the proposer never sees the difference.
- **The buyers thin out.** Winning brings more order flow, which brings more winning. A market with one serious bidder isn't an auction.
- **The winner decides what gets in.** Whoever builds half the blocks decides what goes into half the blocks. Censorship resistance then rests on one company's policy (see [[Fair Ordering]]).

The same pattern turns up wherever a scarce slot is sold at speed: solver auctions in [[Intent-Based Interop and Solvers]], proof auctions in [[Proving Markets and Prover Incentives]], express lanes on rollups.

## ***Foundations***

---

*Four ideas carry the rest: what the item is and why bidders value it differently, how the four classic auction formats relate, why the seller collects the runner-up's value and not the winner's, and why seeing other bids last is worth so much.*

### What Is Being Sold

The item is the right to choose the contents of one block. To builder $i$ it is worth

$$
v_i = \underbrace{P}_{\text{public transactions}} + \underbrace{S_i}_{\text{private, shared with some rivals}} + \underbrace{X_i}_{\text{exclusive to } i} + \underbrace{T_i}_{\text{its own trading}}
$$

*In plain English:* every builder can collect the fees in the public mempool, so that part cancels out. Builders differ in the private transactions they are sent, the ones **only** they are sent, and what they can earn by trading for themselves, usually arbitrage between an exchange and an onchain pool.

*Worked example (illustrative).* Public fees are worth 0.010 ETH to everyone. Builder A also has 0.050 ETH of exclusive flow, B has 0.020 and C has none. So $v_A = 0.060$, $v_B = 0.030$, $v_C = 0.010$. The mempool, which everybody competes over, decides nothing. This matches the measurements: exclusive transactions made up 66.69% of block value in one six-month study ([Öz et al.](https://arxiv.org/html/2407.13931v1)). [[Private Order Flow and Protected Transactions]] covers where that flow comes from.

### First Price, Second Price, Open and Sealed

| Format | Do bidders see each other? | Winner pays | How a sensible bidder behaves |
|---|---|---|---|
| **English (ascending)** | Yes | Just above where the runner-up quits | Keep raising until your own value |
| **Sealed second-price (Vickrey)** | No | The second-highest bid | Bid your true value |
| **Sealed first-price** | No | Its own bid | **Shade**: bid below your value |
| **Dutch (descending)** | No, until someone stops it | Its own bid | Same as sealed first-price |

Two properties matter for blocks:

- **Second-price needs an honest auctioneer.** The winner has to believe the reported second price. An auctioneer can invent a bid just below the top one, called **shill bidding**.
- **First-price needs guesswork.** Bid too much and you overpay; too little and you lose a block you should have won. Whoever predicts rivals best gains, which favours incumbents.

### Why the Winner Pays the Runner-Up's Value

With $n$ equal bidders whose values are independent and spread evenly between 0 and 1, the first-price equilibrium is to bid a fixed fraction of your value:

$$
b(v) = \frac{n-1}{n}\,v, \qquad \mathbb{E}[\text{revenue}] = \frac{n-1}{n+1}\ \text{ in both first- and second-price auctions}
$$

*In plain English:* bidders in a first-price auction shade by exactly enough that the seller earns, on average, what the second-price rule would have paid. This is **revenue equivalence**. With 3 bidders, each bids two thirds of its value and the seller averages 0.50; with 5, the seller averages 0.67. (I checked both with a 400,000-round simulation: the two formats agreed to three decimals.)

The practical lesson is that the format matters less than **the number of close competitors**. Change the format and the seller gets about the same; add a real rival and it earns more. Equivalence breaks once bidders are unequal, values are linked, or some can react faster, and block building has all three. Two results show the pull in opposite directions:

- **Linked values favour open bidding.** If one builder's high value is a sign that others' are high too, seeing bids makes everyone bolder. A model with five bidders and moderate linkage (correlation 0.5) gives 17% more revenue to open or second-price formats than to sealed first-price ([Adadurov et al., 2026](https://arxiv.org/pdf/2603.16333)). The linkage in that paper is assumed, not measured.
- **Unequal speed favours sealed bidding.** See the next section.

For unequal bidders the seller's shortfall is easy to state. In an ideal ascending auction the winner keeps

$$
\text{winner's surplus} = v_{(1)} - v_{(2)}
$$

*In plain English:* the best builder pays what the second best could afford and keeps the rest. In the example above, A wins at just over 0.030 ETH and keeps 0.030. No choice of open, sealed, first- or second-price rule makes A hand over most of it, because nobody else can threaten to pay more. Yang, Nayak and Zhang measured this gap at 5.6% to 11.5% of proposers' value in 2023, against 0.5% to 1.7% lost to auctions that weren't competitive ([arXiv 2405.01329](https://arxiv.org/html/2405.01329v4)).

### The Last Look and the Winner's Curse

Some of a block's value is a bet on price: buy on an onchain pool, sell on an exchange. That bet's worth changes every few milliseconds until the auction closes. A builder that can still react when others can't has a **last look**.

- **Fast bidder.** Sees the latest price and the latest top bid, then decides whether to outbid.
- **Slow bidder.** Wins mostly when the fast one declined, which is exactly when the price has moved against the trade. Winning is bad news. This is the **winner's curse**.

Pai and Resnick model both halves of this. In the extreme case where the fast bidder always gets to revise, slow bidders bid zero and the fast one always wins. Separately, a trading firm that owns its builder effectively plays a second-price auction, since it can decide late how much profit to take, while an independent builder is stuck in a first-price one. Against three such integrated rivals the independent bids 3/4 of its value and keeps $(3/4)^3 \approx 42\%$ of the surplus it would earn if it were integrated too ([arXiv 2311.09083](https://arxiv.org/pdf/2311.09083)).

## ***How We Got Here***

---

*The auction began as a way to stop bots flooding the network, became a relay business after the Merge, and then turned into an infrastructure race. By 2026 the open questions had moved from speed to structure: who owns the relay, who owns the flow, and whether losing builders can still contribute.*

```mermaid
timeline
    title Ethereum's block auction
    2022 : The Merge, MEV-Boost relays (Sep)
    2023 : Optimistic relaying guide (Mar)
         : Bid cancellations considered harmful (May)
         : Bid adjustment goes live at Ultra Sound (by Dec)
    2024 : Three builders make about 80% of blocks
         : Titan and Beaverbuild near 95% by late in the year
         : BuilderNet (Nov)
    2025 : Header-only bids, optimistic v3 (Apr)
         : Relay block merging proposed (Jun)
         : rsync builder goes quiet (Dec)
    2026 : bloXroute closes its largest relay (Aug)
         : Multi-party blocks go live (Sep 16)
         : Competing auctions paper at AFT (Oct 2)
    2027 : ePBS planned for mainnet (Jan 26)
```

- **2022, relays.** After the Merge, builders bid through relays running MEV-Boost. The relay checks each block, keeps the best bid and hides the contents from the proposer until it commits ([[Enshrined Proposer-Builder Separation#MEV-Boost and the Relay|details]]).
- **March 2023, optimistic relaying.** Checking a block takes time, and time loses auctions. Ultra Sound's draft guide described accepting bids first and checking afterwards, backed by up to 1 ETH of builder collateral ([gist](https://gist.github.com/JustinDrake/58e531e5b4322c000c8e509368dfbb26)).
- **May 2023, order flow theory.** Gupta, Pai and Resnick argued that private flow and trading at the top of the block reinforce each other, so builders owned by trading firms would win more, and showed they did win more when prices were volatile ([arXiv 2305.19150](https://arxiv.org/abs/2305.19150v2)).
- **2023 to 2024, concentration.** Beaverbuild, rsync and Titan made about 80% of blocks from October 2023 to March 2024 ([Öz et al.](https://arxiv.org/html/2407.13931v1)). By late 2024 Beaverbuild and Titan alone won about 95% ([Flashbots](https://collective.flashbots.net/t/the-block-auction-infrastructure-race/4734)).
- **2025, the pair breaks up.** Beaverbuild moved into the shared BuilderNet in May and then lost ground ([[TEE-Attested Block Building]] has that story). Wintermute's rsync went inactive in December, by which time Wintermute's flow was probably going only to Titan ([Greenfield](https://greenfieldcapital.com/2026/08/10/the-state-of-ethereum-block-building-since-2024-part-ii-the-supply-side-builder-economics-and-orderflow-relationships/)).
- **2026, one leader.** Titan kept about half the blocks all year while second place changed hands. bloXroute shut its Max Profit relay on August 26; it had delivered 25% of payloads the previous October ([stake.fish](https://blog.stake.fish/mev-boost-relays-2026/)).

## ***How It Works***

---

*Follow one slot from first bid to signature, then the three tricks relays added to make the auction faster and cheaper to play. After that come the reasons one builder keeps winning, a look at where the money goes, and the two changes that could shift it: merging losers' transactions into the winning block, and a sealed channel that bypasses relays.*

### One Slot of the MEV-Boost Auction

```mermaid
sequenceDiagram
    participant A as Builder A (value 0.060)
    participant B as Builder B (value 0.030)
    participant R as Relay
    participant P as Proposer
    Note over A,R: about 1 to 2 s before the slot starts
    B->>R: block + bid 0.020
    R-->>A: top bid 0.020 (websocket)
    A->>R: block + bid 0.021
    R-->>B: top bid 0.021
    B->>R: block + bid 0.030 (its limit)
    A->>R: block + bid 0.031
    Note over P,R: slot starts
    P->>R: getHeader
    R->>P: header with top bid 0.031
    P->>R: signed header (committed, contents unseen)
    R->>P: block published
```

1. **Before the slot.** Builders rebuild their block many times a second and send each version with a bid. Early bids have mostly disappeared: rsync's first bid moved from about 4 s before the slot in 2023 to 0.5 s before it in 2024 ([Flashbots](https://collective.flashbots.net/t/the-block-auction-infrastructure-race/4734)).
2. **During.** The relay streams the top bid, and builders outbid each other by tiny steps. The median raise fell from about 0.46% to 0.09%, which the same study calls "pennying".
3. **The end isn't fixed.** The auction closes when the proposer asks for a header and signs it. Builders have to guess that moment. Ultra Sound now sells a stream of predicted deadlines ([docs](https://relay-docs.ultrasound.money/builders/)).
4. **Several relays at once.** In one October week, 90.6% of MEV-Boost blocks reached the proposer through more than one relay ([stake.fish](https://blog.stake.fish/mev-boost-relays-2026/)). Relay shares therefore overlap and don't add up to 100%.

**Timing games.** Because value keeps arriving, a proposer gains by asking late. A 2024 estimate found that shifting the whole network's requests about 1.4 s later would raise yield by about 8.5%, with a sharply growing risk of orphaned blocks past that ([Data Always](https://hackmd.io/@dataalways/latency-is-money)). [[Proposer Boost and Reorg Attacks]] covers what keeps this in check.

### Cancellations and the Floor

A **cancellation** replaces your bid with a lower one. A builder holding a trade that has just lost money wants out before the auction closes. Neuder and Thiery's case against them ([ethresear.ch](https://ethresear.ch/t/bid-cancellations-considered-harmful/15500)):

- **They help the leader pay less.** A winning builder can walk its bid down near the end ("bid erosion").
- **They allow bluffs.** Post a huge bid to scare rivals, then withdraw it.
- **They don't bind anyone.** A proposer can ask repeatedly and sign the best header it ever saw, cancelled or not.

They found a cancelled bid that could have won in 9.5% to 12.1% of slots in a one-day sample. Cancellations survived anyway, because a relay that refuses them risks losing builders to one that doesn't. Ultra Sound's current rule is a compromise. Each bid is marked cancellable or not, and the highest non-cancellable bid sets a **floor** that only rises ([docs](https://relay-docs.ultrasound.money/builders/floor-bid/)).

### Optimistic Relaying

A relay's job is to promise the proposer that the block is valid and pays. Checking takes time, so relays stopped checking first. They moved from *prevent* to *punish*, the same trade as optimistic rollups or [[Optimistic Oracles and Challenge Windows|optimistic oracles]]:

| Version | What the builder sends | What is deferred | New risk |
|---|---|---|---|
| Before | Full block | Nothing | Slow bids |
| **v1** | Full block | Checking the block | A bad block can win; collateral pays |
| **v2** | Header first, block alongside | Waiting for the full upload | Block may not arrive |
| **v3** | Header (about 900 bytes) and an address to fetch from | The upload itself, until the proposer commits | Builder offline means a missed slot |

Version 3 exists because blobs made blocks big. A 6-blob block is about 1 MB, and Titan's submissions at the 99th percentile need about 1.25 GB/s. Headers alone need about 1 MB/s plus one block ([Gattaca](https://ethresear.ch/t/introduction-to-optimistic-v3-relays/22066)).

A bid is accepted unchecked if it fits in the builder's remaining collateral; bigger bids are checked first. A bad bid sends the key that signed it back to slow mode, on Ultra Sound, Titan and Aestus together ([docs](https://relay-docs.ultrasound.money/builders/optimistic-relaying-builder-guide/)).

*Worked example (using the documented rule).* A builder posts 1 ETH, of which 0.99 counts. Bids of 0.05 ETH go straight through. In slot 100 one of its keys sends a bad 0.4 ETH bid; 0.4 is held back and the key is demoted. Its other keys can still bid unchecked up to about 0.6 ETH. In a slot worth 30 ETH, everyone without 30 ETH posted is on the slow path. **Collateral buys speed exactly when speed is worth most**, so this is one more advantage for the well funded.

### Bid Adjustment, a Second Price in Disguise

Builders overbid. They can't see the final competition, so the winning bid is often well above what was needed. A relay that knows the other bids can fix that: Ultra Sound rewrites the winner's payment down towards `secondBestBid + 1 WEI` before handing the header over, paying from a wallet the builder has funded ([docs](https://relay-docs.ultrasound.money/builders/bid-adjustment/)).

- **Who gains.** The saving (the **delta**) was all returned to builders at first ([Lido forum, March 2024](https://research.lido.fi/t/lido-on-ethereum-call-for-relay-providers/2844/33)). Today's docs split it 50/50 between builder and relay, only when the adjusted bid wins.
- **Who loses.** The proposer, who would have received the original bid. Early totals were small: 55 ETH off 9,607 in February 2024, or 0.57%.
- **The tail isn't small.** The largest adjustment on record cut a 35.01 ETH bid to 20.64 ETH. That is 14.37 ETH, or 41%, which didn't reach the proposer.

It is also how a relay finally gets paid. Neuder notes that relay funding never had a good solution ([ePBS, distilled](https://ethresear.ch/t/epbs-distilled/25800)).

### Why the Market Concentrates

Four forces push the same way. The first matters most.

**1. Exclusive flow sets the gap.** What a builder has that nobody else has is what it keeps. Wu et al. modelled speed and order flow together and found that latency within a certain range changes little, while builders with better access to flow bid a smaller share of their value and keep more ([arXiv 2412.18074](https://arxiv.org/html/2412.18074v2)). An earlier simulation by the same group put a 10 ms edge at about 0.26 points of win rate ([arXiv 2312.14510](https://arxiv.org/html/2312.14510v3)).

**2. Winning attracts flow.** A trader sends private transactions to whoever will land them soonest. Compare two builders:

$$
\mathbb{E}[\text{slots until inclusion}] = \frac{1}{q}
$$

*In plain English:* if your builder wins a fraction $q$ of blocks, you wait $1/q$ slots on average. *Worked example (my arithmetic):* sending only to a builder with 50% of blocks means about 2 slots, or 24 seconds. Sending only to one with 2% means 50 slots, or 10 minutes. A newcomer therefore has to be sent flow *in addition to* the leader, and flow shared with the leader gives it no edge. Wang et al. show that under this loop the leader's chance of winning converges to 0 or 1 ([arXiv 2410.12352](https://arxiv.org/html/2410.12352v3)).

**3. Entry costs money.** A builder without flow can buy market share by **subsidising**: bidding more than the block is worth. Blocks won at a loss were 70% to 82% of the total around September 2025. By August 2026 over 80% were profitable ([Greenfield](https://greenfieldcapital.com/2026/08/10/the-state-of-ethereum-block-building-since-2024-part-ii-the-supply-side-builder-economics-and-orderflow-relationships/)).

**4. Owning more of the chain helps.** Titan runs a builder and a relay under one parent, Gattaca, and won over 90% of blocks at its own relay in data running to January 2025. Titan says its relay gives no builder preferential treatment ([Flashbots thread](https://collective.flashbots.net/t/the-block-auction-infrastructure-race/4734)).

Greenfield's look at the 50 biggest fee payers shows the result. Twelve send over 75% of their fees to Titan's blocks, three do so to bobTheBuilder, one to BuilderNet, and none to anyone else. The authors read this as a set of bilateral relationships, not permanent power: flow has moved before and can move again. Greenfield discloses an investment in Gattaca.

**Share of blocks and share of profit are different markets.** Quasar grew to a fifth of blocks largely by winning ones nobody profits from: it held about 70% of the "zero-profit" blocks. That is a real service (someone has to build quiet blocks) but it isn't competition for the valuable ones.

### Where the Money Goes

Bitquery read every block from November 11 to December 10, 2026 and followed each payment ([report](https://bitquery.io/investigations/ethereum-block-builders-titan-profit)):

```mermaid
sankey-beta
Paid by bots and users,Validators,14315
Paid by bots and users,Others such as the Aave liquidation Safe,8507
Paid by bots and users,Titan,7069
Paid by bots and users,All other builders (net),499
```

*In plain English:* of 30,390 ETH paid to builders, validators got 47%, others were passed 28%, and builders kept 25%. Titan's part of that was 93%.

| Builder | Share of blocks | Share of payments received | Share of profit |
|---|---|---|---|
| **Titan** | 51% | 74% | 93% (7,069 ETH) |
| **Quasar** | 17% | 1% | 2% (141 ETH) |
| **BuilderNet** | 11% | 19% | negative (−155 ETH) |
| **All others** | 21% | 7% | 7% |

- **It is lumpy.** Two thirds of the month's builder profit came from December 3 to 5, when a crash set off 10,284 liquidations. On the other days all builders together kept about 93 ETH a day.
- **One block shows the gap.** In block 26,559,875 bots paid Titan 348 ETH. It passed on 215 to the Aave Safe and about 28 to the validator, and kept about 106.
- **An older extreme.** On March 12, 2026 a trader lost about \$50 million in a single swap. DL News traced some \$35 million in tips to Titan, of which about \$1.2 million reached the proposer's side, Lido ([DL News](https://dlnews.com/articles/defi/who-profited-when-a-defi-trader-lost-fifty-million-on-aave-and-cow-swap/)). That is $v_{(1)} - v_{(2)}$ at full size: no rival could threaten to pay more, so almost none of it reached the seller.

### Block Merging and Multi-Party Blocks

A losing builder's exclusive transactions are wasted for that slot. **Block merging** rescues them. The relay takes the winning block and appends transactions from other builders that don't conflict with it ([Gattaca, June 2025](https://ethresear.ch/t/relay-block-merging-boosting-value-censorship-resistance/22592)). As **multi-party block construction (MPBC)** it went live on September 16, 2026, run by Aestus, Titan and Ultra Sound ([ETH Daily](https://ethdaily.io/multi-party-blocks-go-live-on-ethereum)).

```mermaid
flowchart LR
    A["Builder A: best block (1.00 ETH)"] -->|base block, unchanged| O["Operator (relay)"]
    B["Builder B: losing block"] -->|transfers, blobs, self-contained bundles| O
    C["Builder C: losing block"] -->|same| O
    O --> S["Re-run, drop reverts"]
    S --> M["Merged block (1.05 ETH)"]
    M --> P["Proposer picks the highest header"]
```

- **Only the end of the block.** Version 1 adds transfers, blobs and bundles that touch nothing contested. Trades in the same pool are left out.
- **Only on top of the winner.** A merged block is delivered only if its base builder still holds the highest single-builder bid ([docs](https://docs.blockspace.forum/mpbc/builders/)).
- **Four equal shares.** The surplus goes 25% each to the base builder, the contributing builder, the operator and the proposer ([Everstake](https://everstake.com/resources/blog/multi-party-block-construction-mpbc-ethereum)).

*Worked example (illustrative).* A's block pays 1.000 ETH. B contributes a transfer worth 0.004 ETH in fees. The merged block is worth 1.004, and A, B, the operator and the proposer get 0.001 each. B lost the auction and still got paid, and its user didn't wait another slot.

The early numbers are modest. About 3% of blocks were multi-party in the first 24 hours. Everstake, one of the validators taking part, reported 203 merged blocks out of 6,148, worth 0.0356 ETH in total. On the ethresear.ch proposal a commenter asked whether builders might now *prefer* to lose and collect a share; the authors answered that winning still pays more, since the winner gets first access to the top of the block.

This helps the long tail and does little about the head. Most value sits in contested state, which version 1 excludes by design. Version 2, planned for around the turn of the year, targets it.

### What a Sealed In-Protocol Channel Does

From January 2027 a proposer can take a signed bid directly from a builder, with payment guaranteed by the protocol. That channel is **sealed and first-price**, and it sits next to the relays. Mazorra, Pan and Schlegel ask what survives beside it ([AFT 2026](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2026.19); [full version](https://arxiv.org/html/2606.06633)).

**A second-price relay unravels.** *Worked example (illustrative, builders know each other's values).* Three builders have values 0.9, 0.7 and 0.4, all bidding honestly in a second-price relay.

1. The relay offers the proposer the second-highest bid, 0.7. The 0.9 builder wins and keeps 0.2.
2. The 0.7 builder leaves and sends the proposer a sealed bid of 0.5 instead.
3. The relay now holds 0.9 and 0.4, so it offers 0.4. It can't see the sealed 0.5.
4. The proposer takes 0.5. The 0.7 builder wins and keeps 0.2, where before it got nothing.

So builders have a reason to leave, and with each one that goes the relay's second price means less. The paper proves the end point: in equilibrium every type uses the first-price channel, whether or not the relay can stop builders bidding in both.

**Open bidding unravels in part.** Builders like *seeing* rivals' bids and dislike *showing* theirs. Fast builders, who can use a last look, stay; slow ones go to the sealed channel.

**The seller may break the seal.** Would the proposer leak bids?

| Fast builders | What the proposer does | Why |
|---|---|---|
| **One** | Gains nothing by leaking | The fast builder would just match the best slow bid |
| **Two or more** | Always leaks, in every sequential equilibrium | The best slow bid becomes a starting price for the fast ones to fight over |

The twist is that a proposer who could *promise* never to leak would earn at least as much as with any other disclosure rule. It just can't make that promise stick alone. Trusted hardware, reputation or a trusted relay could make it for them. Liu et al. simulate an attested sidecar and get 24.5% to 26.9% more proposer revenue than a plain first-price auction, in a small stylised model ([arXiv 2607.11240](https://arxiv.org/pdf/2607.11240)).

## ***Where It Is Now***

---

*As of December 26, 2026: one builder leads by a wide margin in blocks and an overwhelming one in profit, second place changes hands from month to month, and the relays have started publishing how they expect to survive the January fork.*

- **Builder shares.** Share of MEV-Boost blocks by month ([stake.fish](https://blog.stake.fish/mev-boost-relays-2026/)), with a one-day reading from [relayscan](https://www.relayscan.io/) on December 26:

| Builder | Oct 2025 | Oct 2026 | 24 h to Dec 26 |
|---|---|---|---|
| **Titan** | 50.8% | 52.4% | 53.5% |
| **BuilderNet** | 29.8% | 15.0% | 21.4% |
| **Quasar** | 9.6% | 20.6% | 5.2% |
| **Eureka** | 0.1% | 6.5% | 9.9% |

- **Who is second is unsettled.** Quasar and BuilderNet had swapped places in the late-December reading. One day proves little, and holiday traffic is unusual.
- **Concentration hasn't moved much.** The sum of squared shares (HHI, where 10,000 is a monopoly and 2,500 is what four equal firms would score) is at least 3,560 for October 2025 and 3,440 for October 2026. That is my calculation from the four named builders only, so both are lower bounds.
- **Relays are concentrating too.** Ultra Sound carried 92.2% of blocks in late October and Titan's relay 89.1%, counting a block for every relay that delivered it. Aestus and bloXroute's regulated relay were next, at 45.6% and 41.9%.
- **Ultra Sound's plan.** Its docs argue for keeping the auction open among trusted, authenticated builders, call that format "fragile", and name a sealed second-price auction as the backup it will test "in the coming months". Their case is the long tail: the top 1% of slots brought about 37% of proposer earnings over the past year, and a proposer who takes only collateral-backed bids can't be paid more than the builder has staked ([Ultra Sound](https://relay-docs.ultrasound.money/epbs/post-epbs/)). The theory above predicts trouble for the backup.
- **Titan's plan.** A Titan representative said in September that it isn't planning a direct builder endpoint and expects validators to keep using relays, which would register as builders and run an open auction behind that identity ([Lido forum](https://research.lido.fi/t/ethereum-mev-extraction-and-rewards-part-2-revisiting-stance-in-light-of-epbs/11818)).
- **Lido's proposal (August).** Accept collateral-backed bids from any registered builder and trusted bids only from parties its DAO approves. It was put out for comment; I didn't find a final vote.
- **Multi-party blocks** cover relays reaching over 90% of connected validators, with 3% of blocks merged on day one ([Everstake](https://everstake.com/resources/blog/multi-party-block-construction-mpbc-ethereum)). I found no network-wide figure since.

**The profit figures don't agree, because they count differently.** Bitquery subtracts money a builder passes to third parties, such as the Aave Safe, and gets a loss for BuilderNet. Relayscan's one-day table shows BuilderNet 40.6 ETH in profit and Titan 54.6 ([relayscan](https://www.relayscan.io/builder-profit?t=24h)). Greenfield's "surplus" gives Titan 80% to 85% and warns that it misses refunds paid later. Compare shares within one source, not across them.

**Not read:** a December 2026 paper, *Stratified Oligopoly in Ethereum Block Building* ([arXiv 2612.28243](https://arxiv.org/abs/2612.28243)), is directly on this topic. I couldn't open it in this pass, so nothing here rests on it.

## ***Trade-offs & Open Problems***

---

*Most fixes improve the auction, and the auction isn't the weak part. Watch for changes that touch who sees the transactions, and be wary of any single concentration number.*

| Choice | Helps | Costs |
|---|---|---|
| **Open bidding** | Price discovery; may ease entry (relays say so, Flashbots researchers doubt it) | Rewards speed; one defector with a private channel can exploit the public price |
| **Sealed first-price** | Ends the millisecond race; credible if nobody leaks | Rewards whoever predicts rivals best; less visible to researchers |
| **Second-price (bid adjustment)** | Builders can bid true value | Proposers get less; needs trust in the relay; can't hold up beside a sealed first-price channel |
| **Optimistic relaying** | Faster bids, bigger blocks | Occasional missed slots; an edge for the well funded |
| **Merging** | Losing builders earn; users wait less | Trusts operators with full blocks; skips contested state |

- **Does concentration hurt?** Proposers still get the runner-up's value, so revenue holds up while there are two strong builders. The larger worry is censorship and dependence: one operator's outage or policy touches half the blocks. Inclusion lists were the planned answer, and FOCIL was declined for Hegotá, the fork after Glamsterdam ([[Fair Ordering]]).
- **Can flow be made less exclusive?** Sharing it through trusted hardware was BuilderNet's bet, and it lost share. Auctioning it to users' benefit is the [[Private Order Flow and Protected Transactions|order-flow auction]] approach. Hiding it from everyone is the [[Encrypted Mempools and Threshold Decryption|encrypted mempool]] one.
- **Will relays stay neutral?** A company with a builder and a relay sees rivals' bids. Neuder calls that integration "probably the inevitable endgame" ([ePBS, distilled](https://ethresear.ch/t/epbs-distilled/25800)). Ultra Sound says it is seriously considering its own builder.
- **Trusted or collateral-backed payments?** Collateral removes trust and caps the bid. In Ultra Sound's example, a block worth 300 ETH with a runner-up limited to 100 ETH leaves the winner about 200. Requiring trustless bids can therefore favour the richest builder.
- **Is one format right for every block?** Quiet blocks and crash blocks are different markets. Most of the theory assumes equal bidders and one round; real builders are unequal and meet 7,200 times a day, so reputation and tacit collusion matter and are barely modelled.
- **Selling execution rights ahead of time** would replace this auction with a different one, in which speed matters less and forecasting more. The main objection is concentration: in one model, a builder with a modest edge wins every early sale ([[Execution Tickets and Attester-Proposer Separation]]).

## ***Resources***

---

*Start with the infrastructure-race post for how the auction feels in practice, the AFT paper for theory, and the Bitquery report for where the money goes. Several sources have a stake in the market, flagged below.*

**How the auction runs**
- [Bid cancellations considered harmful](https://ethresear.ch/t/bid-cancellations-considered-harmful/15500), Neuder and Thiery, May 2023.
- [Empirical analysis of builders' behavioral profiles](https://ethresear.ch/t/empirical-analysis-of-builders-behavioral-profiles-bbps/16327), Thiery, Aug 2023 (found cancellations in only about 0.04% of blocks, by a narrower measure).
- [The block auction infrastructure race](https://collective.flashbots.net/t/the-block-auction-infrastructure-race/4734) and [The geography of block building](https://collective.flashbots.net/t/the-geography-of-block-building/5367), Data Always at Flashbots, 2025 (Flashbots builds blocks).
- [Introduction to optimistic v3 relays](https://ethresear.ch/t/introduction-to-optimistic-v3-relays/22066), Gattaca, Apr 2025 (Titan's parent), and the [2023 optimistic relaying guide](https://gist.github.com/JustinDrake/58e531e5b4322c000c8e509368dfbb26).
- Ultra Sound relay docs: [bid adjustment](https://relay-docs.ultrasound.money/builders/bid-adjustment/), [collateral](https://relay-docs.ultrasound.money/builders/optimistic-relaying-builder-guide/), [floor bid](https://relay-docs.ultrasound.money/builders/floor-bid/), [bid forwarding](https://relay-docs.ultrasound.money/builders/bid-forwarding/), [bid types after ePBS](https://relay-docs.ultrasound.money/epbs/builder-auction/), [post-ePBS view](https://relay-docs.ultrasound.money/epbs/post-epbs/). Also the [2023 bid adjustment spec](https://gist.github.com/blombern/c2550a5245d8c2996b688d2db5fd160b).
- [Latency is money](https://hackmd.io/@dataalways/latency-is-money), Data Always, Feb 2024.

**Auction theory**
- [Competing Auctions in Intermediated Markets](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2026.19), Mazorra, Pan and Schlegel, AFT 2026 ([full version](https://arxiv.org/html/2606.06633)), with the plain-language [forum post](https://collective.flashbots.net/t/trustless-payments-and-relays/5761).
- [Structural Advantages for Integrated Builders in MEV-Boost](https://arxiv.org/pdf/2311.09083), Pai and Resnick, 2023.
- [Open vs. Sealed](https://arxiv.org/pdf/2603.16333), Adadurov et al., Mar 2026 (theory with assumed parameters; the text has a few internal inconsistencies).
- [From PBS to ePBS: the Microstructure of Block Building](https://arxiv.org/pdf/2607.11240), Liu et al., 2026.
- [Trustless payments: right vibe, more trust?](https://ethresear.ch/t/trustless-payments-right-vibe-more-trust/23531), Alextes of Ultra Sound, Nov 2025.

**Concentration**
- [The Centralizing Effects of Private Order Flow on PBS](https://arxiv.org/abs/2305.19150v2), Gupta, Pai and Resnick, 2023.
- [Who Wins Ethereum Block Building Auctions and Why?](https://arxiv.org/html/2407.13931v1), Öz et al., 2024.
- [Decentralization of Ethereum's Builder Market](https://arxiv.org/html/2405.01329v4), Yang, Nayak and Zhang, 2025.
- [Private Order Flows and Builder Bidding Dynamics](https://arxiv.org/html/2410.12352v3), Wang et al.
- [Strategic Bidding Wars in On-chain Auctions](https://arxiv.org/html/2312.14510v3) (2024) and [From Competition to Centralization](https://arxiv.org/html/2412.18074v2) (2025), Wu et al.
- [The State of Ethereum Block Building, Part II](https://greenfieldcapital.com/2026/08/10/the-state-of-ethereum-block-building-since-2024-part-ii-the-supply-side-builder-economics-and-orderflow-relationships/), Greenfield Capital, Aug 2026 (invested in Gattaca, CoW Protocol and NuConstruct).
- [Titan kept 93% of builder profit](https://bitquery.io/investigations/ethereum-block-builders-titan-profit), Bitquery, Dec 12, 2026.
- [MEV-Boost relays in 2026](https://blog.stake.fish/mev-boost-relays-2026/), stake.fish, Oct 29, 2026.
- [relayscan.io](https://www.relayscan.io/), live relay and builder statistics by Flashbots.

**Merging**
- [Relay block merging](https://ethresear.ch/t/relay-block-merging-boosting-value-censorship-resistance/22592), Gattaca, Jun 2025, and [Building towards multi-party block construction](https://ethresear.ch/t/building-towards-multi-party-block-construction/24975), May 2026.
- [MPBC builder docs](https://docs.blockspace.forum/mpbc/builders/), Blockspace Forum, and [Everstake's explainer](https://everstake.com/resources/blog/multi-party-block-construction-mpbc-ethereum) (a participating validator).

## ***Related Notes***

---

*The protocol change this market is about to meet, the order flow that decides it, and other markets with the same shape.*

- [[Enshrined Proposer-Builder Separation]] — how the builder's payment becomes trustless, the free option, and the fork this market is preparing for.
- [[Private Order Flow and Protected Transactions]] — where exclusive flow comes from and who sees it.
- [[TEE-Attested Block Building]] — BuilderNet's attempt to share flow between rivals, and why it stepped back.
- [[Fair Ordering]] — why order is worth money, inclusion lists, and Arbitrum's move from a sealed second-price lane to priority fees.
- [[Based Preconfirmations and Proposer Lookahead]] — selling promises about a block before the auction ends.
- [[Proposer Boost and Reorg Attacks]] — timing games and what limits a late proposer.
- [[Intent-Based Interop and Solvers]] — solver auctions, which concentrate for similar reasons.
- [[Proving Markets and Prover Incentives]] — auctions for proofs, where the goods are interchangeable.
- [[Optimistic Oracles and Challenge Windows]] — accept first, punish later, in another setting.
- [[Bundler and Paymaster Markets]] — a smaller market feeding this one.
- [[Proof-of-Stake Consensus]] — slots and proposers.
- [[Execution Tickets and Attester-Proposer Separation]] — selling the right to build before anyone knows what the block is worth.
- Planned: [[Application-Controlled Ordering]], [[Encrypted Mempools and Threshold Decryption]].
