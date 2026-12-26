---
aliases:
  - Market Resolution
  - Prediction Market Oracles
  - Outcome Resolution
  - Polymarket Resolution
  - Kalshi Settlement
  - Dispute Router
  - Market Outcome Review
  - Too Early
tags:
  - distributed-systems
  - frontier
  - oracles
  - prediction-markets
  - dispute-resolution
  - event-time
  - mechanism-design
  - blockchain
status: complete
sources:
  - https://docs.polymarket.com/concepts/resolution
  - https://docs.polymarket.com/resources/contracts
  - https://github.com/Polymarket/polymarket-v2-external/blob/main/docs/oracle.md
  - https://0xkowloon.gitbook.io/the-polymarket-book/market-resolution
  - https://gist.github.com/cag/65dc3ddfa03f067dd41ca7121ee3120f
  - https://gnosis-conditional-tokens.readthedocs.io/en/latest/developer-guide.html
  - https://reports.chainsecurity.com/Polymarket/ChainSecurity_Polymarket_NegRiskAdapter_Audit.pdf
  - https://goldsky.com/blog/index-prediction-market-outcomes
  - https://discourse.uma.xyz/t/uma-upgrade-implementing-the-dispute-router/2326
  - https://docs.uma.xyz/using-uma/default-proposer-whitelist
  - https://docs.uma.xyz/polymarket-v2-migration/overview
  - https://blog.uma.xyz/articles/managed-proposers
  - https://www.openzeppelin.com/news/uma-and-across-incremental-audit
  - https://insidetheoddsx.substack.com/p/who-decides-a-disputed-polymarket
  - https://bitquery.io/investigations/who-decides-polymarket-disputes
  - https://dev.to/criestefani/361-addresses-can-answer-for-polymarket-one-of-them-gives-44-of-the-answers-3ig0
  - https://dev.to/criestefani/polymarkets-disputes-moved-to-umas-managed-oracle-274-of-disputed-proposals-are-reversed-not-31od
  - https://github.com/x-pertknight/uma-disputes-live
  - https://arxiv.org/html/2611.31866
  - https://arxiv.org/pdf/2609.15368v1
  - https://arxiv.org/html/2610.29578
  - https://arxiv.org/html/2604.15674v1
  - https://arxiv.org/html/2601.01706v1
  - https://docs.kalshi.com/getting_started/market_lifecycle
  - https://docs.kalshi.com/api-reference/market/get-market
  - https://kalshi-public-docs.s3.amazonaws.com/regulatory/rulebook/Kalshi%20DCM%20Rulebook%20v.1.32.docx.pdf
  - https://www.cftc.gov/sites/default/files/filings/orgrules/26/03/rules03022640155.pdf
  - https://www.cftc.gov/filings/orgrules/rules0519263722.pdf
  - https://public-inspection.federalregister.gov/2026-19409.pdf
  - https://www.oddsshopper.com/articles/prediction-markets/kalshi-settlement-review-window
  - https://www.oddsshopper.com/articles/prediction-markets/kalshi-stat-corrections-settlement
  - https://www.oddsshopper.com/articles/prediction-markets/kalshi-vs-polymarket-settlement-rules
  - https://defirate.com/prediction-markets/how-contracts-settle/
  - https://www.theblock.co/news/ecosystems/2026-03-01-kalshi-ceo-defends-khamenei-market-design-after-backlash-says-platform-will-reimburse-all-fees-391678
  - https://settlementinsight.com/kalshi-khamenei-lawsuit
  - https://www.theblock.co/news/business/2026-06-01-strategy-bitcoin-sale-timing-throws-wrench-20-million-polymarket-pool-403213
  - https://www.cryptotimes.io/2026/12/17/polymarket-faces-fresh-lawsuit-over-no-ruling-on-strategy-bitcoin-sale-market/
  - https://www.gamblinginsider.com/news/110468/kalshi-polymarket-cardi-b-halftime-settlement-cftc-complaint
  - https://gamblinginsider.com/news/228938/polymarket-venezuela-leader-maduro-ruling-rodriguez-kalshi
  - https://thedefiant.io/news/defi/polymarket-s-usd7m-ukraine-mineral-deal-debacle-traced-to-oracle-whale
  - https://finance.yahoo.com/news/did-zelensky-wear-suit-ukrainian-170629082.html
  - https://cryptonews.com/news/zelenskyy-suit-controversy-ends-in-no-on-polymarket-traders-cry-foul/
  - https://www.rivermarkets.com/insights/kalshi-michigan-premature-settlement.html
  - https://www.financemagnates.com/fintech/polymarkets-arbitration-model-faces-conflict-of-interest-questions/
  - https://www.govinfo.gov/content/pkg/FR-2026-12-09/pdf/2026-25000.pdf
  - https://www.willkie.com/publications/2026/12/cftc-sticks-the-landing-finalized-prediction-markets-rule-tracks-the-proposal
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Agreement Is Easy, Validity Is Hard|Agreement Is Easy, Validity Is Hard]]
    - [[#When a Question Becomes Answerable|When a Question Becomes Answerable]]
    - [[#Event Time or Report Time|Event Time or Report Time]]
    - [[#What a Vote Can Secure|What a Vote Can Secure]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#From an Answer to a Payout|From an Answer to a Payout]]
    - [[#Polymarket: The Path of a Disputed Answer|Polymarket: The Path of a Disputed Answer]]
    - [[#Too Early, the Most Common Verdict|Too Early, the Most Common Verdict]]
    - [[#Who Can Afford to Dispute|Who Can Afford to Dispute]]
    - [[#The Dispute Router: a Filter Before the Vote|The Dispute Router: a Filter Before the Vote]]
    - [[#Polymarket V2: Oracles as Plug-Ins|Polymarket V2: Oracles as Plug-Ins]]
    - [[#Kalshi: One Operator and a Review Committee|Kalshi: One Operator and a Review Committee]]
    - [[#Taking an Answer Back|Taking an Answer Back]]
    - [[#One Event, Two Answers|One Event, Two Answers]]
    - [[#Explaining the Rules Mid-Market|Explaining the Rules Mid-Market]]
    - [[#The Designs Side by Side|The Designs Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*A prediction market has to turn something that happened in the world into one number that a contract pays out on. The hard part is rarely getting everyone to agree on the number. It is knowing when the question can be answered at all, and what the question meant.*

- **Two designs dominate.** On Polymarket's international exchange, a listed address proposes an answer with a bond and anyone may dispute it. The second dispute sends the market to a vote of UMA token holders. On Kalshi, the exchange decides, and a three-member committee can review the outcome before money moves.
- **Most disputes are about timing.** Of 1,752 UMA disputes settled in the 90 days to November 17, 2026, 60.9% ended as "too early", 25.6% overturned the answer and 13.5% upheld it ([uma-disputes-live](https://github.com/x-pertknight/uma-disputes-live)). The proposer had often picked a plausible answer before the event was over.
- **This is the late-data problem from stream processing.** "It happened" can be confirmed as soon as someone sees it. "It didn't happen by May 31" can only be confirmed after May 31, plus however long the news may take to arrive. Markets that don't state that allowance end up in court.
- **The vote is small next to the money.** About 18.6 million UMA was staked on December 10, 2026. By one analyst's ratio that is worth roughly \$5.6 million, and nine wallets cast about 60% of the votes ([Inside the Odds](https://insidetheoddsx.substack.com/p/who-decides-a-disputed-polymarket)).
- **Late 2026 moved checks earlier.** Since November 25, a council run by Risk Labs screens disputes before the vote. Since November 9, Polymarket's V2 contracts let its operators pick the oracle for each market, and give an admin a way to set the result.

This note is about how outcomes are decided. [[Optimistic Oracles and Challenge Windows]] covers how long a dispute window should be, and [[Subjective Slashing and Dispute Resolution]] covers juries, councils and token forks as judges.

## ***The Problem***

---

*Everything a market holds is released by one write. Whoever makes that write, and whatever rules bind them, decide who gets the money.*

A binary market takes in \$1 for each pair of shares, one YES and one NO. When it ends, one side is worth \$1 and the other nothing. Until then the contract holds the money and waits for a single value from outside.

A chain or an exchange can't look up that value. Someone has to say it, and three separate things can go wrong:

| What fails | What it looks like | Real case |
|---|---|---|
| **The value is wrong** | The answer doesn't match what happened | Kalshi first paid the losing side of a Michigan football game (Sep 2026) |
| **The value comes too soon** | The answer may turn out right, but nobody could know it yet | Over half of all disputed Polymarket proposals |
| **The question has two readings** | Everyone agrees on the facts and not on what they mean for the contract | Whether dancing in a halftime show is "performing" (Feb 2026) |

Stronger cryptography fixes none of the three. The first needs checking, the second needs patience, and the third needs better rules written before anybody trades.

The scale makes small error rates matter. In the 90 days from September 26 to December 24, 2026, UMA's managed oracle received 2,846,341 proposals, nearly all of which nobody disputed ([de Estefani, Dec 2026](https://dev.to/criestefani/361-addresses-can-answer-for-polymarket-one-of-them-gives-44-of-the-answers-3ig0)). No human reads that many.

## ***Foundations***

---

*Four ideas: what "correct" means when the input comes from outside the system, when a question becomes answerable, which clock the rules use, and how much money a vote can protect.*

### Agreement Is Easy, Validity Is Hard

*Consensus protocols promise that everyone decides the same value. A market also needs that value to be true, and no protocol can check that by itself.*

[[Byzantine Fault Tolerance|Consensus]] is usually described by three properties. They map onto market resolution like this:

| Property | In a consensus protocol | In a market | Difficulty |
|---|---|---|---|
| **Agreement** | No two correct nodes decide differently | Every holder is paid from the same result | Easy: one contract or one database holds it |
| **Validity** | The decision was somebody's real input | The result matches the world, as the rules define it | **Hard** |
| **Termination** | A decision is eventually reached | The market pays out | Medium: waiting is safe but locks people's money |

Agreement comes free because there is a single place to write. That is also why it tells you nothing. A vote where 99% of the weight agrees shows that voters matched each other, and not that they matched the world.

There is a second catch. Validity is defined *by the rules*, so two honest checkers with the same facts can still disagree. [[Subjective Slashing and Dispute Resolution#Three Kinds of Fault|Subjective Slashing]] calls that intersubjective collapse.

### When a Question Becomes Answerable

*A "yes" can be known the moment it happens. A "no" has to wait for the deadline, and then a bit longer.*

Take the question "Will X happen by deadline $D$?" The statement "X has happened" is **stable**: once true, it stays true. [[Distributed Snapshots#What a Snapshot Guarantees|Stable properties]] are the ones you can detect safely from any later observation. "X hasn't happened" isn't stable before $D$, because it can stop being true at any minute.

So the two answers become safe at different times:

$$
t_{\text{yes}} = t_{\text{published}}(X), \qquad t_{\text{no}} = D + L
$$

**In plain English:** you can answer yes once evidence that X happened is public. You can answer no only after the deadline has passed *and* you have waited $L$, long enough for news of a last-minute X to arrive.

This is what a **watermark** does in a stream processor, and $L$ is its *allowed lateness* ([[Watermarks and Late Data#When Is a Record Late|when is a record late]]). An event has a time at which it happened and a later time at which it was seen. Closing a window at $D$ with $L = 0$ silently drops anything that happened in time and was reported late.

**Worked example.** A market asks whether a company will do something by 23:59 on May 31.

| Case | Happened | Reported | Answer if $L = 0$ | Answer if $L$ = 3 days |
|---|---|---|---|---|
| A | May 20 | May 20 | Yes, from May 20 | Yes, from May 20 |
| B | May 29 | June 1 | **No** | **Yes** |
| C | Never | — | No, from June 1 | No, from June 3 |

Case B is real, and the next section returns to it. Choosing $L = 3$ days pays case C's holders later. Choosing $L = 0$ gets case B wrong if you think the contract is about when things *happen*. Neither choice is a mistake as long as it is written down first.

### Event Time or Report Time

*Many of 2026's bitter disputes come down to one missing phrase: does the rule count when it happened, or when the world found out?*

| Market | What happened | When it was reported | Which clock was used |
|---|---|---|---|
| Polymarket, Strategy sells bitcoin by May 31 | Sold 32 BTC between May 26 and 31, 2026 | SEC filing on June 1 | **Report time.** A note added on June 1 said confirmation outside the window "does not qualify". It resolved No ([The Block](https://www.theblock.co/news/business/2026-06-01-strategy-bitcoin-sale-timing-throws-wrench-20-million-polymarket-pool-403213), [Crypto Times](https://www.cryptotimes.io/2026/12/17/polymarket-faces-fresh-lawsuit-over-no-ruling-on-strategy-bitcoin-sale-market/)) |
| Kalshi, Khamenei leaves office | Died in air strikes on February 28, 2026 | Hours later | **Both, in two texts.** The filed terms said last price "prior to the death". The market page said "prior to confirmed reporting of death" ([The Block](https://www.theblock.co/news/ecosystems/2026-03-01-kalshi-ceo-defends-khamenei-market-design-after-backlash-says-platform-will-reimburse-all-fees-391678)) |
| Polymarket, date the 2025 US shutdown ends | Funding bill signed November 12 | The federal personnel office updated its page on November 13 | **Report time, stated up front.** It paid November 13 ([OddsShopper](https://www.oddsshopper.com/articles/prediction-markets/kalshi-vs-polymarket-settlement-rules)) |

What each side said, for the two that are still disputed:

- **Strategy.** Holders of Yes say the filing shows that the sale took place inside the window, which is what the question asked. Holders of No say that nothing public confirmed a sale when the window closed. At least two lawsuits followed, and no court has ruled on the merits as of mid-December 2026.
- **Khamenei.** Kalshi's CEO said the rules exist "to prevent people from profiting from death", and that the price used was the one at 1:14 AM ET, before the death. Trading went on until about 2:59 PM. The plaintiffs in two suits say the death rule wasn't shown on the page where people traded. Kalshi called its earlier wording "grammatically ambiguous" and refunded fees and some losses. Both suits were listed as stayed in November ([Settlement Insight](https://settlementinsight.com/kalshi-khamenei-lawsuit)).

*My reading:* report time is easier to check and event time is closer to what people think they are betting on. Either works. What fails is leaving it open, because the choice then gets made after everybody knows who gains from it.

### What a Vote Can Secure

*A vote protects a market only while buying the vote costs more than the market would pay.*

This is the [[Restaking and Shared Security#Cost of Corruption Versus Profit From Corruption|cost of corruption]] argument. Liu and coauthors at Yale and Duke apply it to markets ([arXiv 2611.31866](https://arxiv.org/html/2611.31866)). If wrongly settling market $j$ could earn an attacker up to $\pi_j$, and it takes a share $\alpha$ of the committed stake to win, then the stake behind that market should be at least

$$
r_j = \frac{\pi_j}{\alpha}
$$

UMA needs 65% of all staked tokens to back an answer, so $\alpha = 0.65$.

**In plain English:** to win, an attacker must control 65% of the stake. For that share to be worth at least the prize, the whole stake has to be worth about 1.54 times the prize.

**Worked example (my arithmetic).** Inside the Odds says one large June 2026 market traded \$345 million, "about 62 times the value of all the stake". That puts all staked UMA near \$5.6 million.

| | Share needed | If they already hold that much of today's stake | If they buy and stake new tokens on top |
|---|---|---|---|
| Force an answer | 65% | about \$3.6M | about \$10.3M |
| Block every answer | just over 35% | about \$1.9M | about \$3.0M |

The last column is larger because new tokens raise the total as well. To reach a share $\alpha$ of the new total, a newcomer adds $\frac{\alpha}{1-\alpha}$ times the current stake, which is 1.86 times for 65%. That is about 34.6 million UMA, or 37.5% of all tokens in circulation. By the paper's rule, a \$5M prize calls for \$7.7M of stake, more than exists.

Two warnings. Trading volume overstates the prize, since the same dollar trades many times. And these are values at today's price: buying a third of a token's supply would push the price up, while an attacker who wins still owns the tokens afterwards and loses only what they fall by.

The paper measured the gap more carefully. Of 3,029 disputed Polymarket markets, using open interest instead of volume, it had to set 24 aside because they needed more stake than UMA had.

UMA's penalty adds little. A wrong vote costs 0.1% of stake, so a false vote with \$3.6 million behind it costs about \$3,600 if it fails, and nothing if it succeeds. [[Bribery and Commitment Attacks on Consensus#P Plus Epsilon: Paying Only When You Fail|P plus epsilon]] explains why paying voters to be wrong can be cheaper still.

## ***How We Got Here***

---

*The first designs let anyone report. Volume, mistakes and a few loud failures then pushed each venue toward fewer, better-known parties.*

```mermaid
timeline
    title How outcomes get decided
    2024 : Negative-risk markets audited for Polymarket (Apr)
    2025 : Ukraine mineral deal market (Mar)
         : Zelenskyy suit market (Jul)
         : Only listed proposers on Polymarket (Aug)
    2026 : Kalshi rewrites its rule on deaths (Mar)
         : Polymarket V2 with pluggable oracles (Nov 9)
         : Dispute Router goes live (Nov 25)
         : US regulator finalizes its rule (Dec 9)
```

- **March 2025, Ukraine.** A \$7 million market on a minerals deal paid Yes although no deal had been agreed. A researcher traced about 25% of the votes to three accounts of one large holder. Another user said that the votes came from the usual voters. Polymarket's note that it was too early to resolve arrived too late to matter, and it gave no refunds because "this wasn't a market failure" ([The Defiant](https://thedefiant.io/news/defi/polymarket-s-usd7m-ukraine-mineral-deal-debacle-traced-to-oracle-whale)).
- **July 2025, the suit.** Over \$237 million traded on whether Ukraine's president would wear a suit before July. Those saying yes pointed to press reports of a suit at a NATO meeting. Those saying no pointed to a similar outfit in May that had been ruled not a suit. The rules asked for "a consensus of credible reporting", UMA's voters found none, and it paid No ([Cryptonews](https://cryptonews.com/news/zelenskyy-suit-controversy-ends-in-no-on-polymarket-traders-cry-foul/), [Benzinga](https://finance.yahoo.com/news/did-zelensky-wear-suit-ukrainian-170629082.html)).
- **August 2025, a list of proposers.** Polymarket limited proposing to addresses with a good record ([UMA](https://blog.uma.xyz/articles/managed-proposers)). [[Optimistic Oracles and Challenge Windows#Polymarket, Two Disputes Then a Vote|Optimistic Oracles]] has the numbers behind that.
- **March 2026, Kalshi's rule on deaths.** Two days after the Khamenei market closed, Kalshi filed a rule covering contracts whose subject dies: it may settle at the last price before the death, or before news that made the death foreseeable. If no price is fair, its committee sets one ([CFTC filing](https://www.cftc.gov/sites/default/files/filings/orgrules/26/03/rules03022640155.pdf), effective March 17). The filing names nobody.
- **November and December 2026.** Polymarket's V2 contracts, UMA's Dispute Router and the final US rule all arrived within a month. They are covered below.

## ***How It Works***

---

*Follow one answer from the first proposal to the payout. At each step, ask who may act, how long the others have to object, and whether the step can be undone.*

### From an Answer to a Payout

*On chain, resolving a market means writing a small vector once.*

Polymarket's original markets use Gnosis's **Conditional Tokens** contract. Each question is registered with the address of its oracle, a question ID and a number of outcomes, and those three are hashed into a condition ID ([developer guide](https://gnosis-conditional-tokens.readthedocs.io/en/latest/developer-guide.html)). The oracle's address is part of the ID, so it can't be swapped later.

The oracle then calls `reportPayouts` with one number per outcome:

| Answer | Vector for [YES, NO] | YES pays | NO pays |
|---|---|---|---|
| Yes | [1, 0] | \$1.00 | \$0 |
| No | [0, 1] | \$0 | \$1.00 |
| Unknown | [1, 1] | \$0.50 | \$0.50 |

The function refuses a second call: `require(payoutDenominator[conditionId] == 0, "payout denominator already set")` ([source](https://gist.github.com/cag/65dc3ddfa03f067dd41ca7121ee3120f)). It is a write-once register. That is what lets people redeem without asking anyone, and it means a wrong answer can't be corrected there.

The oracle address belongs to an **adapter** contract, which turns UMA's replies into vectors. UMA has a fourth reply, "too early", which has no vector. The adapter handles it by asking again.

### Polymarket: The Path of a Disputed Answer

*The first dispute gets a fresh question. The second gets a vote.*

```mermaid
sequenceDiagram
    participant P as Listed proposer
    participant O as UMA oracle
    participant A as Polymarket adapter
    participant D as Anyone
    participant V as UMA voters
    P->>O: Answer "Yes" + bond
    Note over O: 2 hours to object
    D->>O: Dispute + matching bond
    O->>A: Disputed
    A->>O: Ask the same question again
    Note over O,V: The first dispute is judged too,<br/>but only to settle its bonds
    P->>O: New answer + bond
    alt Nobody disputes
        O->>A: Final after 2 hours
    else Second dispute
        O->>V: Vote, 24 h commit + 24 h reveal
        V->>O: Yes, No, 50/50 or too early
        O->>A: This answer decides the market
    end
    A->>A: Write the payout vector
```

Three details matter:

- **The first dispute is still judged.** The adapter drops that request and stops waiting for it, but UMA must settle the two bonds. "A first dispute does not decide the market" ([Inside the Odds](https://insidetheoddsx.substack.com/p/who-decides-a-disputed-polymarket)). About 90% of all settled disputes are first disputes ([uma-disputes-live](https://github.com/x-pertknight/uma-disputes-live)), so most of the voters' work never touched a market.
- **"Too early" loops.** If the vote on a second dispute says too early, the adapter asks again. A study of 185,550 questions found 75 with two or more resets, and one with four ([arXiv 2609.15368](https://arxiv.org/pdf/2609.15368v1)).
- **It can get stuck.** An answer needs over 65% of *all* staked UMA, so tokens that don't vote count against everybody. After four failed rounds, about ten days, the vote is deleted. Then only Polymarket's admin can move the market, by pausing it and setting the payout by hand an hour later.

**How long it takes.** An undisputed answer can be settled after 2 hours. On the managed oracle only approved resolvers may press that button ([audit](https://www.openzeppelin.com/news/uma-and-across-incremental-audit)). A disputed request took a median of 73 to 85 hours to settle in most months, and 9 in 10 finished within about 99 hours ([uma-disputes-live](https://github.com/x-pertknight/uma-disputes-live)). Polymarket's docs give 4 to 6 days for a market that goes to a vote ([docs](https://docs.polymarket.com/concepts/resolution)).

### Too Early, the Most Common Verdict

*Three independent counts agree that more than half of disputes end with "you couldn't have known that yet".*

| Source | Period | Counted | Too early | Answer changed | Answer upheld |
|---|---|---|---|---|---|
| [uma-disputes-live](https://github.com/x-pertknight/uma-disputes-live) | 90 days to Nov 17, 2026 | 1,752 disputes | 60.9% | 25.6% | 13.5% |
| [Bitquery](https://bitquery.io/investigations/who-decides-polymarket-disputes) | Sep 6 to Oct 8, 2026 | 470 disputes put to a vote | 52% | 28% | 20% |
| [Liu et al.](https://arxiv.org/html/2611.31866) | to June 2026 | 3,323 votes | 54% | not split | not split |

**Two numbers that seem to clash.** Another count says that only 27.4% of disputed Polymarket answers were reversed ([de Estefani](https://dev.to/criestefani/polymarkets-disputes-moved-to-umas-managed-oracle-274-of-disputed-proposals-are-reversed-not-31od)). The table says that disputers win 80% to 87% of the time. Both can be right, because they measure different things:

- *Did the disputer win?* Yes, if the verdict is "too early" or a different answer.
- *Did the market's final answer differ from the disputed one?* Not if someone says "Yes" on Tuesday, is ruled too early, and the event really happens on Friday.

So most successful disputes stop an answer that was premature and later turned out right. The disputer still did something useful. Without the dispute, the market would have paid out on a guess.

**Why propose early?** The first valid answer earns the reward, averaging about \$0.97 on the managed oracle, and proposers race for it. Being wrong costs about \$500, the bond plus UMA's fee. Break-even is one overturned answer in roughly 516 (my arithmetic: $500/0.97 + 1$). The actual rate in late 2026 was 1,665 overturned out of 2,846,341, or 1 in 1,710. Of those, 1,297 were ruled too early ([de Estefani](https://dev.to/criestefani/361-addresses-can-answer-for-polymarket-one-of-them-gives-44-of-the-answers-3ig0)). At that rate, racing pays.

All of these counts see only what somebody disputed. A wrong answer that nobody noticed is in none of them.

### Who Can Afford to Dispute

*A dispute is a bet that you are right, at poor odds. That keeps out noise, and it also keeps out honest people who are only fairly sure.*

Let $b$ be the bond and $f$ UMA's fee. A disputer who loses gives up $b + f$. One who wins gets that back plus half the other side's bond. With probability $p$ of being right, disputing pays when

$$
p \cdot \frac{b}{2} > (1-p)(b+f) \quad\Longleftrightarrow\quad p > \frac{b+f}{1.5\,b+f}
$$

| Bond $b$ | Fee $f$ | At stake | Won if right | Must be right at least |
|---|---|---|---|---|
| \$500 | \$250 | \$750 | \$250 | 75% |
| \$250 | \$250 | \$500 | \$125 | 80% |

**In plain English:** you should dispute only if you are at least three quarters sure. Observed success rates of 80% to 87% sit just above that line, which is what you'd expect if disputers do this for a living. (The amounts are from Inside the Odds. The threshold is my arithmetic, and it ignores any position the disputer holds in the market.)

It isn't always careful work. On one football match in September 2026, four wallets disputed 46 markets in 42 minutes and lost every one, about \$23,000 in bonds ([Bitquery](https://bitquery.io/investigations/who-decides-polymarket-disputes)). [[Verifier's Dilemma and Watcher Incentives]] takes up the general question of who checks when cheating is rare.

### The Dispute Router: a Filter Before the Vote

*If most disputes only need someone to say "not yet", don't call a two-day vote for each one.*

UMA handled 796 votes in October 2026, against 104 a year earlier. Its proposal counts 2,253 "too early" results in 4,298 votes over twelve months ([UMA forum](https://discourse.uma.xyz/t/uma-upgrade-implementing-the-dispute-router/2326); the post's own totals differ between sections). Since November 25, a contract called the **Dispute Router** has sat between the oracle on Polygon and the vote.

```mermaid
flowchart TD
    A[Dispute filed] --> B{Council, run by Risk Labs}
    B -->|too early| C[Bonds settled, no vote]
    B -->|a later request already settled this question| D[Copy that answer to settle the bonds]
    B -->|anything else| E[Token holder vote]
    B -->|no action for 4 days| F[Anyone may forward it]
    F --> E
```

The design limits what the council can do wrong:

- **It can't invent an answer.** It may say too early or copy an answer that already settled. "The council never introduces a new answer."
- **Its mistakes hurt bonds, not markets.** UMA says a wrong ruling would cost somebody a bond, or make a market ask its question again. Second disputes, the ones that decide a market, are meant to go to the vote.
- **It can't stall forever.** After four days anyone can push the dispute through.

Two limits remain. Its rulings are final, and the vote can't overturn them ([OpenZeppelin audit](https://www.openzeppelin.com/news/uma-and-across-incremental-audit)). And the promise about second disputes is policy: Inside the Odds read the code and says that nothing in it stops the council from ruling on one.

In its first week the router received 87 disputes. The council forwarded 60, settled 10 and still had 17 open. All nine second disputes went to the vote.

### Polymarket V2: Oracles as Plug-Ins

*Instead of one oracle for every market, each market gets a list of reporters, a threshold and an arbitrator.*

New markets moved to V2 contracts on November 9, 2026 ([Goldsky](https://goldsky.com/blog/index-prediction-market-outcomes)). At the centre is an **OracleAggregator** ([contract docs](https://github.com/Polymarket/polymarket-v2-external/blob/main/docs/oracle.md)):

```mermaid
stateDiagram-v2
    [*] --> Active: operator sets reporters, thresholds and window
    Active --> Active: enough reporters agree, result proposed
    Active --> Resolved: window passes, finalized
    Active --> ArbitrationRequested: enough disputes in the window
    ArbitrationRequested --> Resolved: arbitrator decides
    Active --> Resolved: admin sets the result
    ArbitrationRequested --> Resolved: admin sets the result
    Resolved --> [*]
```

| Reporter | Where the answer comes from | Good for |
|---|---|---|
| UMA module | A settled answer from UMA's managed oracle | Questions people have to judge |
| Chainlink module | Start and end price from a data store: Yes if the end is at or above the start | Short up-or-down price markets |
| Address module | Named addresses submit it directly | Whatever the operator chooses |

Each module counts as one vote toward the reporting threshold. A setting with two or three modules could therefore act like a small [[Weighted and Dynamic Quorums|quorum]] of oracles, where one bad source isn't enough.

What to look at in any given market is its settings:

- **The objection window can be anything from zero to 7 days.** At zero, a result can be final in the same block and nobody can object.
- **An admin can set the result** at any stage before it is resolved, even while finalizing that one market is paused. The same person who can rescue a stuck market can decide one.
- **The Chainlink module trusts whoever writes the prices.** It doesn't check Chainlink's signatures itself.

I didn't find a public list of which settings live markets use. [[Upgradeable Contracts and Admin Keys]] covers how to read this kind of power.

Proposing has also moved off the open chain. To stop bots copying a pending answer and taking the reward, UMA routes proposals through Risk Labs' own service, and says that direct ones will be blocked for V2 markets ([UMA docs](https://docs.uma.xyz/polymarket-v2-migration/overview)). In samples, the share using it rose from none in late September to 97% in the week before Christmas ([de Estefani](https://dev.to/criestefani/361-addresses-can-answer-for-polymarket-one-of-them-gives-44-of-the-answers-3ig0)).

### Kalshi: One Operator and a Review Committee

*No bonds and no vote. The exchange names its source in advance, reads it, and may ask a committee to check before paying.*

Kalshi is a US-regulated exchange. Each contract names a **source agency**, "the agency that publishes the Underlying and/or Expiration Value" ([rulebook v1.32](https://kalshi-public-docs.s3.amazonaws.com/regulatory/rulebook/Kalshi%20DCM%20Rulebook%20v.1.32.docx.pdf)), such as a statistics bureau, a league or a news agency. Its public API shows the steps ([lifecycle docs](https://docs.kalshi.com/getting_started/market_lifecycle)):

```mermaid
stateDiagram-v2
    [*] --> active
    active --> closed: close time
    closed --> determined: result entered, timer starts
    determined --> disputed: result challenged
    disputed --> amended: result changed, timer restarts
    determined --> finalized: timer ends, positions paid
    amended --> finalized: timer ends, positions paid
    finalized --> [*]
```

The timer, `settlement_timer_seconds`, is a challenge window like UMA's. The difference is who hears the challenge:

- **Review happens inside.** Before settlement, Kalshi may start a review "at its sole discretion". The Outcome Review Committee has three standing members, two of them public directors, and decides within 24 hours ([Federal Register](https://public-inspection.federalregister.gov/2026-19409.pdf), [OddsShopper](https://www.oddsshopper.com/articles/prediction-markets/kalshi-settlement-review-window)). A trader's own request to settle counts as a suggestion ([DeFi Rate](https://defirate.com/prediction-markets/how-contracts-settle/)).
- **There is a third outcome.** If a result can't be determined, Kalshi may pay both sides at the last traded price. On-chain markets have only 50/50 for that.
- **Late corrections don't count.** "Revisions to the Underlying made after Expiration will not be accounted for" ([contract terms](https://www.cftc.gov/filings/orgrules/rules0519263722.pdf)). That is a watermark with no allowed lateness, stated openly.

Polymarket's separate US exchange also settles centrally, through its own clearing house and without UMA ([DeFi Rate](https://defirate.com/prediction-markets/how-contracts-settle/)).

### Taking an Answer Back

*Every venue makes mistakes. The designs differ in whether a mistake can be repaired after the money has moved.*

**A central operator can reverse itself.** On September 5, 2026, a football game looked over. Western Michigan led, the clock read zero and its players were celebrating. Officials then restored one second, and Michigan scored and won 13–12. Kalshi had already paid out for Western Michigan. It took those payouts back and paid the other side ([River Markets](https://www.rivermarkets.com/insights/kalshi-michigan-premature-settlement.html)). In January it had misgraded several markets on NFL win totals. It first offered refunds, then paid in full after complaints became public ([OddsShopper](https://www.oddsshopper.com/articles/prediction-markets/kalshi-stat-corrections-settlement)).

In [[Fast Confirmation Rules#Confirmation Is Not Finality|confirmation versus finality]] terms, "finalized" at Kalshi means *paid*, and not *can't change*.

**A write-once contract can't.** After `reportPayouts`, holders can redeem at once and nothing pulls the money back. All the protection has to come before the write.

**Linked markets need an extra guard.** An election with ten candidates can be ten yes-or-no markets, of which exactly one should end Yes. UMA answers each question separately, so nothing in the oracle prevents two Yes answers. Polymarket's **negative-risk** contracts enforce the rule themselves:

- The adapter refuses a second Yes in the same group.
- Each answer waits one hour, and an admin can flag it in that time and set another.
- Auditors noted what remains: if *every* market in a group ends No, the error may only show once some have been paid ([ChainSecurity, Apr 2024](https://reports.chainsecurity.com/Polymarket/ChainSecurity_Polymarket_NegRiskAdapter_Audit.pdf)).

It is the familiar trouble with an invariant that spans several independently decided records, as in [[Distributed Transactions]].

### One Event, Two Answers

*Two markets with nearly the same title can both follow their rules and pay opposite sides.*

**Across venues.** Cardi B danced in the Super Bowl halftime show on February 8, 2026, and didn't sing. Polymarket's rules leaned on "consensus of credible reporting", most outlets said that she performed, and it paid Yes. Kalshi's rules counted dancing as performing but not merely being on stage, and it later added that background dancing without singing didn't count. It paid both sides at the last price, 26 cents for Yes and 74 for No. A trader complained to the regulator that this remedy was arbitrary ([Gambling Insider](https://www.gamblinginsider.com/news/110468/kalshi-polymarket-cardi-b-halftime-settlement-cftc-complaint), [DeFi Rate](https://defirate.com/prediction-markets/how-contracts-settle/)).

**On one venue.** Polymarket lists two markets on who leads Venezuela. One asks who *officially holds* the post of head of state, the other who *actually exercises* its powers. US forces captured Nicolás Maduro in January 2026, and the country's top court gave his powers to Delcy Rodríguez as acting president. On December 23 Polymarket said that Maduro "has not been formally removed or replaced", which points the first market to Maduro while the second pointed to Rodríguez at about 99 cents. Those who disagree say that the rules don't exclude acting leaders, and point out that the United States recognizes Rodríguez as head of state. Neither market had settled when this was written; both are due on December 31 ([Gambling Insider](https://gamblinginsider.com/news/228938/polymarket-venezuela-leader-maduro-ruling-rodriguez-kalshi)).

Researchers call this **semantic non-fungibility**. Markets about one event can differ in their *source*, their *time window* and their *exceptions*, so their shares can't be treated as the same thing. About 6% of events are listed on more than one venue, and matching markets still differ in price by 2% to 4% on average ([Gebele and Matthes, Jan 2026](https://arxiv.org/html/2601.01706v1)). Their example is New York's temperature: Kalshi reads the Central Park station and Polymarket reads LaGuardia airport.

*For a systems reader:* a market title is a display name. The key is the full rule text. Any program that joins markets by title is joining on the wrong column.

### Explaining the Rules Mid-Market

*A clarification changes what a running contract means. It is a schema change made while people hold the data.*

Polymarket can add "additional context" to a live market. Its docs say that such a note can't change the question's "fundamental intent", is published on chain, and should be considered by voters ([docs](https://docs.polymarket.com/concepts/resolution)). V2 stores these notes on the oracle contract itself.

The study of 185,550 questions found 1,570 on-chain updates. It then placed them against each oracle request they touched, 1,711 placements in all ([arXiv 2609.15368](https://arxiv.org/pdf/2609.15368v1)):

| When the update came | Count | Share |
|---|---|---|
| Before the first request | 58 | 3.4% |
| After the request, before any answer | 1,426 | 83.3% |
| After a first answer was in | 17 | 1.0% |
| Around a second round | 159 | 9.3% |
| After the oracle had settled | 51 | 3.0% |

Most arrive while the outcome is still open, which is when they do the least harm. The trouble sits in the last three rows, where people may already know which side gains. The Strategy note came on the day the sale was announced. Ukraine's came too late to be used.

Better rules at the start help more. Across 529,408 markets, 0.31% were disputed. The odds were about five times higher when no source was named than when a machine feed was, and rose by 23% for each extra school grade of reading difficulty ([Mahrous and Di Pietro, Oct 2026](https://arxiv.org/html/2610.29578)). These are correlations, not proof of cause.

### The Designs Side by Side

*Read the last column first. It shows what the other columns are protecting.*

| | Who answers | Who can object | Who decides then | Last resort | Can a paid result change? |
|---|---|---|---|---|---|
| **Polymarket, original contracts** | Listed proposers | Anyone with a bond | UMA token holders | Polymarket's admin | No |
| **Polymarket V2** | The market's chosen reporters | Its chosen disputers | Its chosen arbitrator | An admin, until the result is final | The docs imply not |
| **Kalshi** | The exchange, from a named source | The API has a disputed state; traders can only suggest | A three-person committee | The exchange; then courts or the regulator | Yes, it has been |
| **[[Subjective Slashing and Dispute Resolution#Forking the Token\|Augur]]** | Anyone who stakes | Anyone with a larger bond | Growing bonds, then a fork | The fork | No |

*My reading:* each design ends in someone you have to trust. The useful differences are how early that person can step in, whether you can see it, and whether they can act without a reason.

## ***Where It Is Now***

---

*As of December 26, 2026: resolution at scale is handled by a handful of automated proposers, one screening council and a small voting bloc, while courts and a new US rule start to shape how contracts are written.*

**How concentrated each step is on Polymarket's UMA path:**

| Step | Who may | Who does |
|---|---|---|
| **Propose** | 361 listed addresses (Dec 25) | One contract made 44.4% of proposals in 90 days and 56.3% in December ([de Estefani](https://dev.to/criestefani/361-addresses-can-answer-for-polymarket-one-of-them-gives-44-of-the-answers-3ig0)) |
| **Dispute** | Anyone | 196 addresses in the same 90 days; earlier, five wallets filed 42% ([Bitquery](https://bitquery.io/investigations/who-decides-polymarket-disputes)) |
| **Screen** | The council | Risk Labs appoints it |
| **Vote** | Anyone who stakes UMA | About 425 wallets, down from 1,793 a year before; nine of them cast about 60% ([Inside the Odds](https://insidetheoddsx.substack.com/p/who-decides-a-disputed-polymarket)) |

- **Is concentration changing results?** Not visibly. Bitquery removed the nine largest voters from 489 votes and no result flipped. Inside the Odds found three votes in 491 where the largest voter was decisive. Both add that agreement isn't accuracy, and neither can say whether the large wallets follow the consensus or set it.
- **Conflicts of interest.** The Wall Street Journal linked at least 60% of active UMA voters to Polymarket accounts, and found a voter with money on the market in about one dispute in five ([Finance Magnates' summary, May 2026](https://www.financemagnates.com/fintech/polymarkets-arbitration-model-faces-conflict-of-interest-questions/); I didn't read the original). UMA's docs describe no rule that makes such a voter step aside, as far as I could find.
- **The proposers held up.** The largest one went silent for 13.7 hours on November 9, and others filed 4,227 answers in that time. A list of 361 with one dominant member still has spares.
- **Sports drive the growth.** Bitquery put over four in five disputed markets in sports and esports.
- **Models as judges.** Given the evidence after a dispute started, the best model tested matched UMA's final answer 89.6% of the time on 259 markets. Asked beforehand which markets would be disputed, the best reached 57% where guessing gives 50% ([Wen et al., Apr 2026](https://arxiv.org/html/2604.15674v1)). Matching the vote isn't the same as being right.
- **Courts.** By early December at least 37 trader suits against Polymarket were before one federal court, and it was asking for arbitration ([Crypto Times](https://www.cryptotimes.io/2026/12/17/polymarket-faces-fresh-lawsuit-over-no-ruling-on-strategy-bitcoin-sale-market/)). Kalshi has asked for arbitration as well.
- **Regulation.** The US derivatives regulator published a final rule on December 9, effective February 8, 2027 ([Federal Register](https://www.govinfo.gov/content/pkg/FR-2026-12-09/pdf/2026-25000.pdf)). It decides which contracts get a public-interest review by looking at what their *settlement* depends on. A law firm's example: a contract on a leader leaving office involves assassination unless its terms rule that path out ([Willkie](https://www.willkie.com/publications/2026/12/cftc-sticks-the-landing-finalized-prediction-markets-rule-tracks-the-proposal)). I found no required dispute process in the parts I read.

## ***Trade-offs & Open Problems***

---

*Better judges help less than better questions. After that, the choices are about speed, about who holds the override, and about what happens when nobody checks.*

- **Fast or sure.** Traders want their money in minutes, while certainty about "didn't happen" takes as long as the slowest honest source. The Michigan game shows what happens when a system reads "clock at zero" as "game over".
- **The lateness allowance is rarely stated.** Kalshi comes closest: its terms set an expiration time after the event and ignore later revisions. The Strategy market's rules, as reported, gave only a deadline. One more field, "evidence accepted until", would have settled that case in advance. It would also let a machine reject a "No" that comes too soon.
- **The unseen error rate.** Every figure here starts from disputes. With millions of proposals a quarter, somebody should re-check a random sample of *undisputed* answers. I found no published audit of that kind.
- **Small stake, large markets.** Fixing it means more stake, a cap on what one vote may decide, or a second court for large markets. Liu and coauthors propose the last, and estimate that 99% of markets would need at most about \$120 in voter rewards at a middle cost assumption. That is a simulation, and it leaves out ambiguous questions.
- **Power moves toward the filter.** The council exists because most disputes are easy. But it is also one more party that can rule without appeal, and proposals now pass through one company's service. Each step is reasonable. Together they leave open disputes as the main part that nobody controls.
- **An override cuts both ways.** Without an admin, a stuck vote locks money forever. With one, the vote is advice. A public log with reasons and a delay before it takes effect, as in [[Upgradeable Contracts and Admin Keys#Timelocks and the Exit Inequality|timelocks]], would keep most of the benefit.
- **Judges with a stake.** Token votes can't tell a careful voter from one who holds the losing side. A wallet can be split, so a ban on conflicted voters is easy to dodge. The defence left is to make lying cost more than any position could earn.
- **Correlated sources.** "A consensus of credible reporting" counts outlets, but outlets copy each other. Ten articles citing one wire story are one source. Three oracle modules that read the same feed are one vote.

## ***Resources***

---

*Start with Inside the Odds for a clear account of the vote, then Polymarket's V2 oracle document and Kalshi's lifecycle page for the two state machines.*

**How the systems work**
- Polymarket: [resolution](https://docs.polymarket.com/concepts/resolution), [contracts](https://docs.polymarket.com/resources/contracts), [V2 OracleAggregator](https://github.com/Polymarket/polymarket-v2-external/blob/main/docs/oracle.md); a third-party code walk through the [adapter](https://0xkowloon.gitbook.io/the-polymarket-book/market-resolution).
- UMA: [Dispute Router proposal](https://discourse.uma.xyz/t/uma-upgrade-implementing-the-dispute-router/2326), [who may propose](https://docs.uma.xyz/using-uma/default-proposer-whitelist), [V2 migration](https://docs.uma.xyz/polymarket-v2-migration/overview), [OpenZeppelin audit](https://www.openzeppelin.com/news/uma-and-across-incremental-audit).
- Kalshi: [market lifecycle](https://docs.kalshi.com/getting_started/market_lifecycle), [market fields](https://docs.kalshi.com/api-reference/market/get-market), [rulebook](https://kalshi-public-docs.s3.amazonaws.com/regulatory/rulebook/Kalshi%20DCM%20Rulebook%20v.1.32.docx.pdf), [rule on deaths](https://www.cftc.gov/sites/default/files/filings/orgrules/26/03/rules03022640155.pdf).
- Payout contracts: [Conditional Tokens guide](https://gnosis-conditional-tokens.readthedocs.io/en/latest/developer-guide.html), [negative-risk audit](https://reports.chainsecurity.com/Polymarket/ChainSecurity_Polymarket_NegRiskAdapter_Audit.pdf).

**Measurements**
- [Who Decides a Disputed Polymarket Market](https://insidetheoddsx.substack.com/p/who-decides-a-disputed-polymarket) (Dec 11, 2026): votes, stake and the router's first week.
- [uma-disputes-live](https://github.com/x-pertknight/uma-disputes-live): a year of disputes with method and code; [Bitquery](https://bitquery.io/investigations/who-decides-polymarket-disputes) on proposers, disputers and voters.
- de Estefani: [361 proposers](https://dev.to/criestefani/361-addresses-can-answer-for-polymarket-one-of-them-gives-44-of-the-answers-3ig0) and [27.4% reversed](https://dev.to/criestefani/polymarkets-disputes-moved-to-umas-managed-oracle-274-of-disputed-proposals-are-reversed-not-31od).

**Papers**
- [The Oracle Is Not Enough](https://arxiv.org/html/2611.31866): stake against value at risk, and a two-tier design.
- [Resolution Is Not Settlement, Part I](https://arxiv.org/pdf/2609.15368v1): every stage of 185,550 questions, reconstructed from logs.
- [What Prediction-Market Contracts Reveal at Launch](https://arxiv.org/html/2610.29578): what predicts a dispute.
- [Semantic Non-Fungibility](https://arxiv.org/html/2601.01706v1): why matching markets don't match.
- [Can LLMs Help Decentralized Dispute Arbitration?](https://arxiv.org/html/2604.15674v1)

## ***Related Notes***

---

*The oracle underneath, the judges behind it, and the older systems problems this one turns out to be.*

- [[Optimistic Oracles and Challenge Windows]] — bonds, windows and UMA's vote in detail.
- [[Subjective Slashing and Dispute Resolution]] — juries, arbitrators and Augur's 2026 fork.
- [[Bribery and Commitment Attacks on Consensus]] — what it costs to buy a vote.
- [[Watermarks and Late Data]] — event time, lateness and when a window may close.
- [[Distributed Snapshots]] — stable properties, the ones that are safe to detect late.
- [[Restaking and Shared Security]] — cost of corruption against profit from corruption.
- [[DAO Governance Attacks]] — the same token votes, guarding treasuries.
- [[Upgradeable Contracts and Admin Keys]] — reading who holds the override.
- [[Fast Confirmation Rules]] — provisional answers against final ones.
- [[Byzantine Fault Tolerance]] — agreement, validity and termination.
- [[Distributed Transactions]] — invariants across separately decided records.
- [[Weighted and Dynamic Quorums]] — thresholds over unequal voters.
- [[Verifier's Dilemma and Watcher Incentives]] — why most systems can't count on people like these disputers.
- [[Peer Prediction and Truthful Reporting]] — paying for honest reports directly, and why that can't carry a large prize.
- Planned: [[Oracle Extractable Value]].
