---
aliases:
  - Execution Tickets
  - Execution Auctions
  - Attester-Proposer Separation
  - APS
  - APS-Burn
  - randEAs
  - Execution Proposer
  - Slot Auctions
  - Multi-Slot MEV
  - Multi-Block MEV
tags:
  - distributed-systems
  - frontier
  - blockchain
  - ethereum
  - mev
  - mechanism-design
  - auctions
  - leader-election
status: complete
sources:
  - https://ethresear.ch/t/execution-tickets/17944
  - https://ethresear.ch/t/economic-analysis-of-execution-tickets/18894
  - https://ethresear.ch/t/execution-auctions-as-an-alternative-to-execution-tickets/19894
  - https://ethresear.ch/t/on-block-space-distribution-mechanisms/19764
  - https://ethresear.ch/t/mev-resistant-dynamic-pricing-auction-of-execution-proposal-rights/20024
  - https://ethresear.ch/t/sealed-execution-auction/20060
  - https://ethresear.ch/t/mechan-stein-alt-franken-ism/20321
  - https://ethresear.ch/t/does-multi-block-mev-exist-analysis-of-2-years-of-mev-data/20345
  - https://ethresear.ch/t/proposers-do-play-dice-introducing-random-execution-auctions-randeas/20938
  - https://ethresear.ch/t/agent-based-simulation-of-execution-tickets/21254
  - https://ethresear.ch/t/exploring-sophisticated-execution-proposers-for-ethereum/21386
  - https://ethresear.ch/t/three-tier-staking-3ts-unbundling-attesters-includers-and-execution-proposers/21648
  - https://ethresear.ch/t/toward-a-general-model-for-proposer-selection-mechanism-design/21790
  - https://ethresear.ch/t/future-proofing-preconfirmations/22618
  - https://ethresear.ch/t/temporal-liquidity-heterogeneous-demand-and-ethereums-single-execution-lane/25840
  - https://ethresear.ch/t/epbs-distilled/25800
  - https://paragraph.com/@barnab%C3%A9/gDzCJKmCp0fA7IEonJoq
  - https://paragraph.com/@julianma/9kgroLpvtuF5EsyPHpGJ
  - https://paragraph.com/@julianma/Y9Lulfnw2JZwbgxz6F4T
  - https://collective.flashbots.net/t/isolating-attesters-from-mev/3837
  - https://collective.flashbots.net/t/when-ahead-of-time-allocation-fails-the-transition-to-kairos/5640
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2026.20
  - https://arxiv.org/html/2408.03116
  - https://arxiv.org/html/2408.11255v1
  - https://arxiv.org/html/2501.16090
  - https://arxiv.org/html/2511.18328v1
  - https://vitalik.eth.limo/general/2024/10/20/futures3.html
  - https://blockonomi.com/vitalik-buterin-unveils-ethereums-block-building-roadmap-ahead-of-glamsterdam-protocol-upgrade/
  - https://sigmaprime.io/blog/glamsterdam-eip7732/
  - https://eips.ethereum.org/EIPS/eip-7732
  - https://eips.ethereum.org/EIPS/eip-7917
  - https://ethereum.org/roadmap/hegota/
  - https://strawmap.org
  - https://blog.ethereum.org/2026/02/18/protocol-priorities-update-2026
  - https://www.theblock.co/post/382960/ethgas-raises-12-million-in-token-round-as-it-launches-ethereum-blockspace-futures-market-with-800-million-in-liquidity-commitments
  - https://www.coindesk.com/business/2026/11/03/ethgas-courts-wall-street-with-ethereum-blockspace-but-compensation-for-missed-trades-is-zero
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Jobs Hidden in One Validator|Three Jobs Hidden in One Validator]]
    - [[#Selling Contents, Selling a Slot, Selling the Future|Selling Contents, Selling a Slot, Selling the Future]]
    - [[#Multi-Slot MEV|Multi-Slot MEV]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Execution Tickets, Step by Step|Execution Tickets, Step by Step]]
    - [[#What a Ticket Is Worth|What a Ticket Is Worth]]
    - [[#Execution Auctions|Execution Auctions]]
    - [[#Who Runs the Sale|Who Runs the Sale]]
    - [[#The Lookahead Dial|The Lookahead Dial]]
    - [[#Why Selling Early Concentrates the Market|Why Selling Early Concentrates the Market]]
    - [[#Lottery or Auction|Lottery or Auction]]
    - [[#Hybrids|Hybrids]]
    - [[#A Live Experiment, Arbitrum Timeboost|A Live Experiment, Arbitrum Timeboost]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*An Ethereum validator does two very different jobs: it votes on blocks, which should be boring, and now and then it gets to fill one, which can be very lucrative. **Attester-proposer separation (APS)** takes the second job away from validators and has the protocol sell it directly. The idea is clean, but every version that sells the job early enough to be useful also seems to hand it to the strongest buyer. As of December 2026 it is research, with no scheduled upgrade.*

- **The idea.** Validators keep voting and proposing the small consensus block. The right to propose the **execution payload** (the transactions) is sold by the protocol to anyone, and the money is burned ([Drake and Neuder, Dec 2023](https://ethresear.ch/t/execution-tickets/17944)).
- **Two main designs.** **Execution tickets** sell lottery tickets: one is drawn per slot. **Execution auctions** sell a named slot, for example 32 slots ahead ([Burian and Crapis, Jun 2024](https://ethresear.ch/t/execution-auctions-as-an-alternative-to-execution-tickets/19894)).
- **How it differs from ePBS.** [[Enshrined Proposer-Builder Separation]] lets a validator sell *its own* block safely. The validator is still the seller and still gets the money. APS removes the validator from the sale.
- **The central dial is lookahead.** Sell early and you get calm validators, stable prices and room for preconfirmations. You also let someone buy several slots in a row. Sell at the last moment and it is the other way round ([Stouka and McMenamin](https://ethresear.ch/t/future-proofing-preconfirmations/22618)).
- **The main objection.** Whoever is strongest *on average* wins every early sale, then resells at a markup. In one model a builder with half the blocks today ends up with about 80% ([Pai and Resnick](https://arxiv.org/html/2408.03116)).
- **The closest live test went badly.** Arbitrum sold a 60-second fast lane ahead of time. Its two dominant bidders ended up buying through a reseller, and the share of the top bid reaching Arbitrum fell from about 63% to 15% ([Flashbots, 2026](https://collective.flashbots.net/t/when-ahead-of-time-allocation-fails-the-transition-to-kairos/5640)).
- **Status.** Inclusion lists were meant to come first, and they were declined for the Hegotá upgrade on December 10, 2026 ([ethereum.org](https://ethereum.org/roadmap/hegota/)). I found no APS proposal scheduled for any fork.

## ***The Problem***

---

*Proof of stake works best when validators are many, ordinary and hard to bribe. The right to order transactions is worth the most to a few specialists. Bundle the two and the specialists' money leaks into consensus.*

Selling blocks through [[Blockspace Auctions and Builder Markets|builders]] already spares validators from *building*. It doesn't stop them from being *paid* for it, and the payment itself causes trouble:

- **Lumpy income.** In the first half of 2026 the top 0.1% of slots held about 25% of MEV ([ePBS, distilled](https://ethresear.ch/t/epbs-distilled/25800)). A solo staker who proposes about three times a year may never see one. A large pool always does, so pools can advertise steadier returns.
- **Timing games.** A block is worth more the longer you wait, so a proposer gains by publishing as late as it dares ([[Proposer Boost and Reorg Attacks]]). That is a consensus role behaving like a trading desk.
- **Reasons to reorganise.** If one block holds a fortune, somebody may prefer to rewrite history than to build on it.
- **A leak in the protocol's own economics.** Burian and Crapis put it as a principal-agent problem: "While the protocol creates MEV, it leaks it to proposers" ([ethresear.ch](https://ethresear.ch/t/execution-auctions-as-an-alternative-to-execution-tickets/19894)).

Enshrined PBS doesn't touch any of these. It makes the trade between validator and builder trustless, and the validator still collects. APS asks a more basic question: **why is the validator the seller at all?**

There is a second motive, which has grown with the push for bigger blocks. If validators no longer produce payloads, the protocol can demand far better hardware from those who do, while keeping voting cheap. Julian Ma calls unsophisticated proposers "a bottleneck for protocol development" ([Jan 2025](https://ethresear.ch/t/exploring-sophisticated-execution-proposers-for-ethereum/21386)).

## ***Foundations***

---

*Three ideas carry the rest: a validator's work splits into separable jobs, there are three quite different things you can sell when you sell "a block", and owning two slots in a row can be worth more than owning two separate ones.*

### Three Jobs Hidden in One Validator

| Job | What it needs | Who should do it |
|---|---|---|
| **Attesting** | A little stake, a modest computer, honesty | As many people as possible |
| **Including** (forcing transactions in) | A view of the mempool | Many people, a few per slot |
| **Execution proposing** (choosing and ordering) | Speed, capital, private order flow | Whoever is best, kept in check by the others |

This is the logic of **unbundling**: jobs with big economies of scale will centralise anyway, so separate them and let the decentralised roles hold the centralised one to account. *Three-tier staking* takes it furthest, with a different stake and election rule for each row ([Thiery, Jan 2025](https://ethresear.ch/t/three-tier-staking-3ts-unbundling-attesters-includers-and-execution-proposers/21648)).

After ePBS, a slot already has two parts, which APS builds on:

- the **beacon block**, from a randomly chosen validator ([[Proof-of-Stake Consensus]]);
- the **execution payload**, the transactions, released later in the slot.

APS changes who gets to provide the second part.

### Selling Contents, Selling a Slot, Selling the Future

"Selling a block" can mean three things:

| What is sold | When | What the buyer commits to | Example |
|---|---|---|---|
| **A block** (block auction) | During the slot | Exact contents, by hash | MEV-Boost; [[Enshrined Proposer-Builder Separation\|ePBS]] |
| **A slot** (slot auction) | During the slot | Only that it will deliver something | Proposed ePBS variant |
| **A future slot** | Minutes to months ahead | To show up when called | Execution tickets, execution auctions |

Julian Ma described the first two as options: a block bid is a claim on one future state, a slot bid is a claim on many, so slot bids should be higher ([Dec 2022](https://paragraph.com/@julianma/9kgroLpvtuF5EsyPHpGJ)). EIP-7732, as shipped, is a block auction: the bid names a block hash ([EIP-7732](https://eips.ethereum.org/EIPS/eip-7732)).

The further ahead you sell, the less anyone knows about what the slot will be worth. Researchers call the changing part **value in flight**. Close to the slot, the price is a sharp guess about *this* block. Far ahead, it is "more like a bet on the average" ([Monnot, Apr 2024](https://paragraph.com/@barnab%C3%A9/gDzCJKmCp0fA7IEonJoq)).

### Multi-Slot MEV

**Multi-slot MEV** (also multi-block MEV) is the extra profit from controlling consecutive slots:

$$
V(\text{slots } t \text{ and } t{+}1 \text{ together}) \;>\; V(t) + V(t{+}1)
$$

*In plain English:* two slots in a row are worth more to one owner than to two separate owners.

*Worked example (illustrative).* ETH trades at 3,000 on an onchain pool and on an exchange. The exchange price moves to 3,010 during slot 1 and 3,030 during slot 2.

- **Separate owners.** Owner 1 takes the 10-point gap at the end of slot 1. Owner 2 takes the 20-point gap in slot 2.
- **One owner.** It can leave the pool untouched in slot 1, keep everyone else out, and take the whole 30-point gap in slot 2. Arbitrage profit grows with roughly the *square* of the gap, so one 30 is worth about 900 units against $10^2 + 20^2 = 500$.

The same trick works on price oracles and liquidations. In each case the harm comes from **freezing the state** for a slot: ordinary users can't trade while the owner waits. Monnot argues that this is where toxic multi-block MEV mostly comes from, which is why inclusion lists and missed-slot penalties are the standard remedies ([same post](https://paragraph.com/@barnab%C3%A9/gDzCJKmCp0fA7IEonJoq)).

**Does it happen today?** There is no clear sign of it. Across about 4.3 million slots from September 2022 to May 2024, runs of blocks by the same builder were *rarer* than random assignment at the same market shares would give. Average payments did rise with run length, from about 0.05 ETH for single slots to 0.08 for runs of nine, and the author couldn't say why ([Stichler, Aug 2024](https://ethresear.ch/t/does-multi-block-mev-exist-analysis-of-2-years-of-mev-data/20345)). His explanation for the absence matters here: today's last-moment auction makes the strategy risky, because a rival can win the next slot and take the prize. **Selling slots early removes that risk.**

## ***How We Got Here***

---

*The idea was sketched in 2023, went through an intense year of design and criticism in 2024, and then went quiet while Ethereum shipped the smaller step, ePBS. The most useful new evidence since came from a rollup.*

```mermaid
timeline
    title Separating attesters from execution proposers
    2022 : Block vs slot auctions (Dec)
    2023 : Drake presents attester-proposer separation
         : Execution tickets post (Dec 23)
    2024 : Economic analysis of tickets (Mar)
         : Execution auctions drawn, then specified (Apr, Jun)
         : Fairness vs price accuracy (Jun)
         : Centralization critique (Aug)
         : Buterin prefers APS to PBS (Oct)
         : randEAs and ticket simulations (Nov, Dec)
    2025 : Three-tier staking (Jan)
         : Preconfirmation trade-off mapped (Jun)
         : EIP-7732, a block auction, picked for Glamsterdam (Aug)
    2026 : Timeboost bidders move to a reseller (Feb)
         : Buterin's block-building plan centres on ePBS and FOCIL (Mar)
         : FOCIL declined for Hegota (Dec 10)
```

- **2023, the idea.** Justin Drake presented it as Attester-Proposer Separation at a Columbia workshop. He and Mike Neuder wrote it up as **execution tickets** on December 23 ([ethresear.ch](https://ethresear.ch/t/execution-tickets/17944)).
- **March 2024, first economics.** Jonah Burian and Davide Crapis derived what a ticket is worth and concluded that with efficient pricing, tickets capture all the value of future blocks in expectation ([ethresear.ch](https://ethresear.ch/t/economic-analysis-of-execution-tickets/18894)).
- **April to June 2024, auctions instead.** Barnabé Monnot drew the family tree from block auctions to **execution auctions**, first called APS-Burn ([Paragraph](https://paragraph.com/@barnab%C3%A9/gDzCJKmCp0fA7IEonJoq)). Burian and Crapis then argued they are simpler than tickets and "seem to be superior" ([ethresear.ch](https://ethresear.ch/t/execution-auctions-as-an-alternative-to-execution-tickets/19894)).
- **August 2024, the backlash.** Mallesh Pai and Max Resnick argued both designs centralise building even with no multi-slot MEV at all, and called them "inherently flawed and unworkable" ([arXiv 2408.03116](https://arxiv.org/html/2408.03116)). The same month Burian, Crapis and Fahad Saleh found that tickets end up with whoever extracts the most or borrows the cheapest ([arXiv 2408.11255](https://arxiv.org/html/2408.11255v1)).
- **October 2024, a place on the map.** Vitalik Buterin wrote that "Recently, APS is preferred over PBS, because it further reduces incentives for proposers to co-locate with builders". He listed the auction design as work still to do ([The Scourge](https://vitalik.eth.limo/general/2024/10/20/futures3.html)).
- **2025, the smaller step wins.** Developers chose block-auction ePBS for Glamsterdam. One client engineer had argued for waiting, partly because slot auctions and MEV burn were "still in active research" ([Sigma Prime, Jul 2025](https://sigmaprime.io/blog/glamsterdam-eip7732/)).
- **2026, evidence from elsewhere.** Arbitrum's ahead-of-time auction stopped working as intended in February ([[#A Live Experiment, Arbitrum Timeboost|below]]).

## ***How It Works***

---

*Start with the two basic designs and what the thing being sold is worth. Then look at who can be trusted to run the sale, what changes as you sell earlier or later, and why early sales favour the strongest buyer. The section ends with hybrids and with the one place something like this has been tried.*

### Execution Tickets, Step by Step

The protocol keeps a pool of outstanding tickets. Each is good for one execution block, at a slot nobody knows in advance ([Drake and Neuder](https://ethresear.ch/t/execution-tickets/17944)).

```mermaid
sequenceDiagram
    participant S as Ticket holders
    participant E as Protocol
    participant B as Beacon proposer
    participant A as Attesters
    participant X as Execution proposer
    S->>E: buy ticket (price burned)
    Note over E: draw a validator and a ticket at random
    B->>A: beacon block + inclusion list
    A-->>A: vote on beacon block
    Note over X: holder of the drawn ticket
    X->>A: execution block that respects the list
    A-->>A: vote on execution block
    Note over E: ticket used up, a new one goes on sale
```

- **Two lotteries.** The usual one picks a validator to propose the beacon block. A second one picks a ticket.
- **Two proposals and two votes per slot.** ePBS already has this shape, with a payload committee doing the second vote.
- **Collateral.** A ticket holder posts a bond, which it loses for proposing two blocks or for not showing up.
- **An inclusion list from the validator.** Without it, whoever wins the ticket decides alone what gets in.

The authors call tickets "orthogonal to PBS". A ticket holder can still run a builder auction for its slot, and most probably would.

### What a Ticket Is Worth

Suppose one slot's rewards average $\mu$, $n$ tickets are outstanding, and money costs $d$ per slot. Each ticket has a $1/n$ chance per slot, so it waits $n$ slots on average:

$$
\mathbb{E}[V_{\text{ticket}}] = \frac{\mu}{1 + n\,d}
$$

*In plain English:* a ticket is worth an average block, less the interest you lose while waiting ([Burian and Crapis](https://ethresear.ch/t/economic-analysis-of-execution-tickets/18894)).

*Worked example (my arithmetic).* Take the original post's figure of about 800 ETH a day in MEV-Boost payments. That is $800 / 7{,}200 \approx 0.11$ ETH per slot. Use a 3.4% yearly cost of money.

| Tickets outstanding | Average wait | Value of one ticket |
|---|---|---|
| 1,000 | 3.3 hours | 0.1100 ETH |
| 100,000 | 13.9 days | 0.1097 ETH |
| 2,628,000 (a year of slots) | 1 year | 0.1064 ETH |

Interest barely matters. What does matter is everything the formula leaves out:

- **Risk.** Most of the value sits in rare slots, so a ticket is a lottery ticket in the ordinary sense too. Buyers who dislike risk pay less than the average.
- **Unequal buyers.** The best buyer needs to pay only what the second best would. If they earn $\mathbb{E}[R_1]$ and $\mathbb{E}[R_2]$ per block, the protocol's share is

$$
\chi = \frac{\mathbb{E}[R_2]}{\mathbb{E}[R_1]}
$$

*In plain English:* the protocol collects the runner-up's value, the same rule as in any [[Blockspace Auctions and Builder Markets#Why the Winner Pays the Runner-Up's Value|block auction]]. *Worked example (illustrative):* if the best buyer earns 0.12 ETH per block and the next 0.10, the protocol gets 83%, and the best buyer holds **every** ticket ([Burian, Crapis and Saleh, Prop. 5](https://arxiv.org/html/2408.11255v1)).

### Execution Auctions

Skip the lottery and sell a specific slot. During slot $N$, the right to propose the payload of slot $N+32$ goes to the highest bidder ([Burian and Crapis](https://ethresear.ch/t/execution-auctions-as-an-alternative-to-execution-tickets/19894)):

1. Bidders broadcast bids for slot $N+32$.
2. The beacon proposer of slot $N$ commits to the highest one.
3. Attesters vote for its block only if that bid is at least as high as the best they saw.
4. The winning bid is burned.
5. At slot $N+32$ the winner proposes the payload, or sells the job on.

| | Execution tickets | Execution auctions |
|---|---|---|
| **What you buy** | A random future slot | A named slot |
| **Randomness needed** | Yes, and it must be hard to bias | No |
| **Buyer's risk** | When it comes up, and what it's worth | Only what it's worth |
| **Buying slots in a row** | Hard; the draw decides | Easy; bid on each |
| **Distance from today's design** | A new ticket market | "A clear path" from ePBS |

The randomness row decides more than it seems to. Ethereum's random beacon (RANDAO, see [[Verifiable Delay Functions and Randomness Beacons]]) can be nudged by whoever proposes last. Drawing a ticket just before its slot would need fresh randomness that "would be biasable", so the simplest version, where the winner proposes the very next block, may not be possible today.

### Who Runs the Sale

The protocol can't see bids. Somebody has to collect them, and that is the validator the design was meant to take out of the money. Three problems follow:

- **The collector can cheat.** It could ignore a high bid and take a bribe from a lower one. Attesters guard against that by refusing blocks whose winning bid is lower than what they saw. This is the **MEV-burn** technique, and it depends on attesters seeing roughly the same bids at the same time.
- **Bid late, avoid the check.** A bid that arrives after attesters stop looking can't be enforced, so bidders who cooperate can all wait. Anders Elowsson's **sealed execution auction** replies with sealed bids that are opened after the deadline and a second-price rule. A colluder can then break ranks simply by bidding honestly ([Jul 2024](https://ethresear.ch/t/sealed-execution-auction/20060)).
- **A posted price has a weak spot too.** With an EIP-1559-style price (up when demand is high, down when low), a sudden jump in demand leaves the price too low for a moment. The proposer then controls who gets the bargain ([Elowsson, Jul 2024](https://ethresear.ch/t/mev-resistant-dynamic-pricing-auction-of-execution-proposal-rights/20024)).

So APS shrinks validators' exposure without ending it. Quintus Kilbourn and Christoph Schlegel conclude that the task of handing out the right is itself worth something. The further ahead the sale and the more slots it covers, the less it pays to interfere, because a slot's value a year out hardly moves from one second to the next ([Flashbots](https://collective.flashbots.net/t/isolating-attesters-from-mev/3837)).

### The Lookahead Dial

Most of the disagreement comes down to one parameter: how long before the slot is its owner known?

```mermaid
flowchart LR
    J["Just in time<br/>(same slot)"] --> K["One or two slots ahead,<br/>chosen at random"]
    K --> L["32 slots ahead<br/>(6.4 minutes)"]
    L --> M["Weeks or months<br/>(ticket pool)"]
```

| Sold... | Price reflects | Validator timing games | Multi-slot MEV | Proposer preconfirmations |
|---|---|---|---|---|
| **In the same slot** | This block's real value | Strong | Prevented: you don't yet know if you own the next slot | None |
| **Early, but slot revealed about one slot ahead** | An average | Weak | Prevented or limited | Short ones, during the slot |
| **32 slots ahead** | An average, plus known events | Weak | Exposed: buy neighbours on purpose | All kinds |

The price and timing columns are my summary. The last two follow Stouka and McMenamin, who state the conflict directly: while RANDAO is the only randomness available, there is a trade-off between preventing multi-slot MEV and supporting [[Based Preconfirmations and Proposer Lookahead|preconfirmations]] ([Jun 2025](https://ethresear.ch/t/future-proofing-preconfirmations/22618)). The reason is simple. **A promise about a future block needs a known future owner, and a known future owner can plan.**

*Worked example (illustrative).* A user wants a promise that a trade will land four slots from now.

- **32-slot execution auction.** The owner of slot $N+4$ has been known for minutes. The user asks it directly. The same public schedule shows a trading firm that it already owns $N+4$ and could still bid for $N+5$.
- **Same-slot auction.** Nobody owns $N+4$ yet, so nobody can promise. Nobody can plan around it either.

### Why Selling Early Concentrates the Market

Pai and Resnick's argument needs no multi-slot tricks. Take two builders whose values for a block are uncertain until the slot arrives:

- Builder 1: anywhere between 0 and 1.25, all equally likely.
- Builder 2: anywhere between 0 and 1.

**Sold at the last moment,** each knows its value and the higher one wins. Builder 1 wins 60% of blocks.

**Sold early,** neither knows. Builder 1 is better *on average*, so it outbids Builder 2 every single time. When the slot arrives, it either uses the right or resells it to Builder 2. As a reseller it asks a monopolist's price, a markup above its own value. Sometimes Builder 2 has the better block and still finds the price too high. So Builder 1 ends up building 80%.

| | Last moment | Early, with resale |
|---|---|---|
| **Who wins the sale** | Whoever has the better block | Builder 1, always |
| **Blocks built by Builder 1** | 60% | 80% |
| **Average sale price** | 0.37 | 0.60 |

I checked all six entries with a two-million-round simulation. The table shows something the critique doesn't dwell on: in this model the early sale brings the protocol **more** money. Builder 2 bids hard because losing means facing a monopolist. More revenue and more concentration arrive together.

> The paper prints Builder 1's willingness to pay as 0.758. I get 0.627. The paper's figure uses an expected profit of 33/40 = 0.825, which is more than the slot is worth on average even when the better builder always gets it (0.758), so I think it is an arithmetic slip. The ranking, and the conclusion, are the same either way.

With three builders whose strengths match shares of 50%, 40% and 10%, the paper's early sale turns them into 79.5%, 17.1% and 3.4% ([arXiv 2408.03116](https://arxiv.org/html/2408.03116)). That example assumes a steep resale markup of three times. The authors report that a 10% markup gives the same direction of result, numerically and not as a proof.

### Lottery or Auction

If the strongest buyer always wins an auction, why not give others a chance? Neuder, Pranav Garimidi and Tim Roughgarden compare two rules for buyers with values $v_1 = 4$ and $v_2 = 2$ ([Jun 2024](https://ethresear.ch/t/on-block-space-distribution-mechanisms/19764)):

| Rule | Bids | Shares of blocks | Protocol earns |
|---|---|---|---|
| **Winner takes all** (an auction) | Just over 2 | 100% / 0% | 2 |
| **Proportional** (tickets: your share of blocks is your share of spending) | 8/9 and 4/9 | 67% / 33% | 4/3 |

The authors call this "a fundamental trade-off" between fairness and price accuracy. Spreading the right around costs the protocol a third of its income here, and the price then says less about what blocks are really worth.

The two ticket results in this note seem to clash: here tickets are shared 2 to 1, and in Burian, Crapis and Saleh one buyer takes them all. The difference is supply. With **unlimited** tickets at a fixed price, you buy more chances, and rivals dilute you. With a **fixed** number in circulation, tickets are scarce goods, and the highest bidder buys them all ([discussion](https://ethresear.ch/t/toward-a-general-model-for-proposer-selection-mechanism-design/21790)). Whether "execution tickets" spread out block production therefore depends on a detail that the name doesn't settle.

Pascal Stichler simulated six designs with buyers of mixed ability ([arXiv 2501.16090](https://arxiv.org/html/2501.16090)):

| Design | Largest buyer's share | HHI | MEV captured |
|---|---|---|---|
| Simple first-price auction | 93.2% | 8,718 | 79.8% |
| Refundable tickets, automated market maker price | 89.0% | 7,991 | 75.8% |
| 1559-style posted price | 76.2% | 6,063 | 40.2% |
| Fixed second-price auction | 69.8% | 5,951 | 69.8% |
| Just-in-time second-price slot auction | 52.2% | 4,742 | 76.6% |
| First-price, resale allowed | 48.9% | 3,458 | 77.2% |

*HHI is the sum of squared shares: 10,000 is a monopoly. The buyers are assumed and don't react to each other's bids, so read this as a ranking only. Some rows in the paper carry a second, undefined MEV figure; I give the first.*

- **None of them scores well on decentralisation.** The author says so himself.
- **Resale helped here,** because specialists bought the slots they were good at. In Pai and Resnick, resale is where the harm happens. The simulation lets competition set the resale price; the theory gives it to a monopolist. Which is closer to life is an empirical question, and the Arbitrum case below is the best evidence so far.
- **The 1559-style price did worst.** It captured about half as much as the others and swung up and down.

### Hybrids

Each hybrid tries to break one link in the lookahead table:

- **Random execution auctions (randEAs).** Win an auction for a *window*, say slots $N+16$ to $N+32$. Your exact slot is revealed one slot ahead. You can plan for a window but not for neighbours. It weakens as the window fills: someone holding the last three unassigned rights knows exactly what it will get ([Thiery, Nov 2024](https://ethresear.ch/t/proposers-do-play-dice-introducing-random-execution-auctions-randeas/20938)).
- **Mechan-stein.** Sell the slot 32 ahead, but force its owner to auction the **top of the block** (say, the first 5 million gas) at the last moment. The time-sensitive arbitrage is there, so owning two slots in a row buys less. FOCIL handles censorship. Potuz replied that he knew of no safety proof for a small committee deciding a payload sold that far ahead ([Neuder, Aug 2024](https://ethresear.ch/t/mechan-stein-alt-franken-ism/20321)).
- **Harberger lease.** The owner must keep a public price at which anyone can buy the slot until shortly before it. Raising that price costs money, which is burned. That attacks the reseller's markup directly. Its author accepts that it does little against multi-slot MEV, and argues that a lottery does little either, since holders can trade privately ([Ma, Jul 2024](https://paragraph.com/@julianma/Y9Lulfnw2JZwbgxz6F4T)).

**How good a defence is randomness?** *Worked example (my check of a figure in Burian and Crapis).* A buyer holds 95 of 100 tickets, and each used ticket is replaced by one belonging to someone else. The chance of winning 20 slots in a row is

$$
\frac{95}{100}\cdot\frac{94}{100}\cdots\frac{76}{100} \approx 4.2\%
$$

*In plain English:* long runs are unlikely even for a near-monopolist. Short ones aren't: five in a row has a 70% chance. A run of two may be all an attacker needs.

### A Live Experiment, Arbitrum Timeboost

I found no chain that sells whole execution slots this way inside its protocol. Arbitrum came closest. From April 2025 its **Timeboost** auction sold a one-minute fast lane (a 200 ms head start) with bidding closing 15 seconds before the minute began ([[Fair Ordering]] has the mechanism). It tests three claims made above.

**Can bidders forecast value ahead of time?** Poorly for one round, well on average. In August 2025 bids tracked profit in the same minute with a correlation of only 0.25 to 0.33 for the two main bidders. Averaged over an hour it was 0.88 ([Mamageishvili et al.](https://arxiv.org/html/2511.18328v1)). That matches "a bet on the average".

**Does it concentrate?** Wintermute and Selini won nearly every round.

**Does resale undo the auction?** From February 12, 2026 both firms cut back their own bidding and bought access through **Kairos**, a reseller, which then won 75% to 80% of rounds. The part of the top bid that Arbitrum collected fell from about 63% to about 15%. Searchers' total profit stayed about the same, so value moved from the protocol to the participants without much being created ([Öz, Schlegel and Mamageishvili](https://collective.flashbots.net/t/when-ahead-of-time-allocation-fails-the-transition-to-kairos/5640); [AFT 2026](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2026.20)).

The mechanism differs from Pai and Resnick's. There, one strong buyer beats the field. Here, two strong buyers stopped competing. Both start from the same place: **an early sale with few serious bidders and a resale market behind it.** The authors apply the lesson to Ethereum with care. They judge its builder market to be less concentrated than Timeboost's was, and note that Ethereum would have fewer emergency levers, such as raising a reserve price. Arbitrum has since replaced Timeboost with 125 ms priority-fee rounds ([[Fair Ordering]]).

Limits of the analogy: a fast lane isn't a monopoly on a block, Timeboost had one operator, and a minute covers about 240 of Arbitrum's blocks.

## ***Where It Is Now***

---

*As of December 26, 2026, APS is a research direction with no spec, no EIP that I could find, and no fork. Ethereum is about to ship the block auction it was meant to go beyond, and the piece that was supposed to come first has just been dropped.*

- **Ethereum's plan is a block auction.** ePBS is due on mainnet on January 26, 2027 ([[Enshrined Proposer-Builder Separation#Where It Is Now|details]]). Bids commit to a block hash, and proposers keep the money.
- **APS isn't in the published priorities.** The Ethereum Foundation's February 2026 priorities don't mention it ([EF](https://blog.ethereum.org/2026/02/18/protocol-priorities-update-2026)). Neither does the text of the long-range *strawmap* page. Its actual diagram is an embedded drawing that I couldn't read ([strawmap.org](https://strawmap.org)).
- **Buterin's emphasis has moved.** In October 2024 he named "FOCIL + APS" as one of the main paths. His March 2, 2026 post on block building presents ePBS as what stops builder centralisation from spreading to stakers, then a much larger version of FOCIL. The report I read doesn't mention APS ([Blockonomi](https://blockonomi.com/vitalik-buterin-unveils-ethereums-block-building-roadmap-ahead-of-glamsterdam-protocol-upgrade/)).
- **The prerequisite slipped.** The case for specialised proposers rests on many validators being able to force transactions in. Ma argued the move should come *after* FOCIL ([Jan 2025](https://ethresear.ch/t/exploring-sophisticated-execution-proposers-for-ethereum/21386)). Core developers declined FOCIL for Hegotá on December 10, after its champions withdrew their support ([ethereum.org](https://ethereum.org/roadmap/hegota/)).
- **Current discussion has moved on.** Neuder, co-author of the tickets post, wrote the main 2026 analysis of the post-ePBS market without mentioning APS ([ePBS, distilled](https://ethresear.ch/t/epbs-distilled/25800)). An August 2026 post cites tickets and auctions mainly to say they arrange supply among proposers and builders, while users still can't say *when* they need a transaction to land ([Guo](https://ethresear.ch/t/temporal-liquidity-heterogeneous-demand-and-ethereums-single-execution-lane/25840)).
- **A private market is doing it anyway.** ETHGas lets validators sell whole blocks, and runs of consecutive blocks, up to 64 slots ahead ([The Block, Dec 2025](https://www.theblock.co/post/382960/ethgas-raises-12-million-in-token-round-as-it-launches-ethereum-blockspace-futures-market-with-800-million-in-liquidity-commitments)). That is ahead-of-time sale of execution rights without the burn, and Ethereum's fixed [[Based Preconfirmations and Proposer Lookahead|proposer lookahead]] makes it practical. How much of it is used is unclear. In November 2026 its founder said compensation for missed commitments was set to zero, and that validators qualified for a separate institutional product, still in development, were about 5% of the network ([CoinDesk](https://www.coindesk.com/business/2026/11/03/ethgas-courts-wall-street-with-ethereum-blockspace-but-compensation-for-missed-trades-is-zero)). I found no trading volumes.

**Not read:** *Sybil-Proof Allocation Mechanisms for Block-Production Rights* ([arXiv 2612.21054](https://arxiv.org/abs/2612.21054v1), Dec 2026) looks directly relevant to the lottery-or-auction question. The fetch service's limit stopped me from opening it, so nothing here rests on it.

## ***Trade-offs & Open Problems***

---

*APS moves a problem more than it removes one: out of the validator set, where concentration would threaten consensus, and into a market where concentration is close to certain. Whether that is a good trade depends on how well the rest of the protocol can restrain a dominant proposer.*

| Choice | Buys | Costs |
|---|---|---|
| **Protocol sells the right** | Validators' income is even; MEV is burned for all holders | A new market to defend; validators still run it |
| **Tickets with a random slot** | Runs of slots are hard to buy | Needs unbiasable randomness; buyers discount for risk |
| **Auction 32 slots ahead** | Simple; close to ePBS; long preconfirmations | Neighbouring slots can be bought on purpose |
| **Same-slot sale** | Accurate price; no multi-slot planning | Keeps timing games; no proposer preconfirmations |
| **Resale allowed** | The right can move to whoever has the best block | A reseller can take the margin, or replace the auction |
| **Proportional shares** | More than one producer | Less revenue; needs open-ended supply |

- **Is a concentrated market acceptable?** Supporters say execution rights are "inherently centralizing" whatever you do, so contain them. Critics answer that the design adds concentration of its own. The gap between a builder with 50% of blocks and one with 80% is the gap between a strong firm and a single point of failure.
- **Censorship resistance has to come from somewhere else.** Today a censoring builder can lose the next slot. A holder of 32 slots can't. Without inclusion lists, APS looks unsafe, and inclusion lists currently have no fork.
- **Liveness leaves the security budget.** In proof of stake, halting the chain means controlling a third of the stake. Under APS, halting *transactions* might only require outbidding everyone for a while: roughly $x \cdot \mu$ for $x$ slots, or about 35 ETH for 32 slots at 0.11 each if nobody bids back. That figure is my arithmetic from [Burian and Crapis's rule](https://ethresear.ch/t/execution-auctions-as-an-alternative-to-execution-tickets/19894), and real prices would rise under attack. Bonds and missed-slot penalties would have to close the gap.
- **Collusion among bidders** is hard to rule out. One forum proof claims that no collusion-proof way to allocate the right exists. A commenter disputes the proof, though not the worry ([Feb 2025](https://ethresear.ch/t/toward-a-general-model-for-proposer-selection-mechanism-design/21790)). Timeboost shows bidders drifting out of competition with no formal cartel needed.
- **Randomness is the missing ingredient.** Good last-moment randomness would allow an early sale with a late reveal, and most of the lookahead conflict would ease. That ties this topic to [[Verifiable Delay Functions and Randomness Beacons]].
- **It changes what needs hiding.** If only beacon proposers are ordinary validators and their blocks carry no transactions, there is less to gain from attacking them. [EIP-7917](https://eips.ethereum.org/EIPS/eip-7917) says APS would reduce the need for [[Secret Leader Election]].
- **The rivals.** Critics prefer to *split* the monopoly on a slot over selling it early: several proposers at once, stronger inclusion lists, or shorter slots ([Pai and Resnick](https://arxiv.org/html/2408.03116)). Buterin sees "FOCIL + APS" as a possible stepping stone to one such design, BRAID.

## ***Resources***

---

*Read the original tickets post, then Monnot's pictures for the family tree, then Pai and Resnick for the objection. The Kairos post is the best evidence from a running system.*

**Designs**
- [Execution Tickets](https://ethresear.ch/t/execution-tickets/17944), Drake and Neuder, Dec 2023.
- [More pictures about proposers and builders](https://paragraph.com/@barnab%C3%A9/gDzCJKmCp0fA7IEonJoq), Monnot, Apr 2024.
- [Execution Auctions as an Alternative to Execution Tickets](https://ethresear.ch/t/execution-auctions-as-an-alternative-to-execution-tickets/19894), Burian and Crapis, Jun 2024.
- [MEV resistant dynamic pricing](https://ethresear.ch/t/mev-resistant-dynamic-pricing-auction-of-execution-proposal-rights/20024) and [Sealed execution auction](https://ethresear.ch/t/sealed-execution-auction/20060), Elowsson, Jul 2024.
- [Enshrined Harberger Lease](https://paragraph.com/@julianma/Y9Lulfnw2JZwbgxz6F4T), Ma, Jul 2024, and his earlier [Block vs. Slot Auction PBS](https://paragraph.com/@julianma/9kgroLpvtuF5EsyPHpGJ), Dec 2022.
- [Mechan-stein](https://ethresear.ch/t/mechan-stein-alt-franken-ism/20321), Neuder, Aug 2024.
- [randEAs](https://ethresear.ch/t/proposers-do-play-dice-introducing-random-execution-auctions-randeas/20938), Nov 2024, and [Three-Tier staking](https://ethresear.ch/t/three-tier-staking-3ts-unbundling-attesters-includers-and-execution-proposers/21648), Jan 2025, Thiery.

**Economics**
- [Economic Analysis of Execution Tickets](https://ethresear.ch/t/economic-analysis-of-execution-tickets/18894), Burian and Crapis, Mar 2024.
- [MEV Capture and Decentralization in Execution Tickets](https://arxiv.org/html/2408.11255v1), Burian, Crapis and Saleh, 2024.
- [Centralization in Attester-Proposer Separation](https://arxiv.org/html/2408.03116), Pai and Resnick, 2024.
- [On block-space distribution mechanisms](https://ethresear.ch/t/on-block-space-distribution-mechanisms/19764), Neuder, Garimidi and Roughgarden, Jun 2024.
- [Galaxy Era: Agent-based Simulation of Execution Tickets](https://arxiv.org/html/2501.16090), Stichler, 2024, with a [short forum version](https://ethresear.ch/t/agent-based-simulation-of-execution-tickets/21254).
- [Does multi-block MEV exist?](https://ethresear.ch/t/does-multi-block-mev-exist-analysis-of-2-years-of-mev-data/20345), Stichler, Aug 2024.
- [Toward a General Model for Proposer Selection](https://ethresear.ch/t/toward-a-general-model-for-proposer-selection-mechanism-design/21790), Feb 2025 (the main proof is disputed in the replies).

**Ahead-of-time auctions in practice**
- [TimeBoost: Do Ahead-of-Time Auctions Work?](https://arxiv.org/html/2511.18328v1), Mamageishvili et al., Nov 2025 (authors include Offchain Labs, which built Timeboost).
- [When Ahead-of-Time Allocation Fails](https://collective.flashbots.net/t/when-ahead-of-time-allocation-fails-the-transition-to-kairos/5640), Öz, Schlegel and Mamageishvili, 2026, and the [AFT 2026 paper](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.AFT.2026.20).

**Context**
- [Isolating Attesters From MEV](https://collective.flashbots.net/t/isolating-attesters-from-mev/3837), Kilbourn and Schlegel.
- [Exploring Sophisticated Execution Proposers](https://ethresear.ch/t/exploring-sophisticated-execution-proposers-for-ethereum/21386), Ma, Jan 2025.
- [Future-Proofing Preconfirmations](https://ethresear.ch/t/future-proofing-preconfirmations/22618), Stouka and McMenamin, Jun 2025.
- [Possible futures of the Ethereum protocol, part 3](https://vitalik.eth.limo/general/2024/10/20/futures3.html), Buterin, Oct 2024.

## ***Related Notes***

---

*The step before this one, the market it would replace, the promises it would enable, and the randomness it is waiting for.*

- [[Enshrined Proposer-Builder Separation]] — the block auction shipping first; APS starts where it stops.
- [[Blockspace Auctions and Builder Markets]] — why auctions pay the runner-up's value, and how concentrated today's bidders are.
- [[Based Preconfirmations and Proposer Lookahead]] — what a known future proposer makes possible.
- [[Fair Ordering]] — inclusion lists, FOCIL's fate, and Timeboost's mechanism.
- [[Proof-of-Stake Consensus]] — attesting, proposing and the random choice of proposer.
- [[Proposer Boost and Reorg Attacks]] — timing games and reorgs, two of the problems APS is meant to reduce.
- [[Secret Leader Election]] — hiding the proposer, which matters less if the proposer has nothing to sell.
- [[Verifiable Delay Functions and Randomness Beacons]] — why late, unbiasable randomness is hard.
- [[Validator Reward Design and Anti-Correlation Penalties]] — the other half of validator income.
- [[Private Order Flow and Protected Transactions]] — why some buyers are stronger than others.
- [[TEE-Attested Block Building]] — another way to restrain a dominant builder.
- [[Shared Sequencers]] — selling ordering rights across rollups.
- [[Synchronous Composability Across Rollups]] — needs one party to control several chains' blocks at once.
- Planned: [[Application-Controlled Ordering]], [[Encrypted Mempools and Threshold Decryption]].
