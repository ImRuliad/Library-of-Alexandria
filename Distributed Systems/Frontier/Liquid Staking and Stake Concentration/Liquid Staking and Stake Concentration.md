---
aliases:
  - Liquid Staking
  - Liquid Staking Tokens
  - Stake Concentration
  - LST
  - Lido
  - stETH
  - Validator Exit Queue
  - EIP-8061
tags:
  - distributed-systems
  - frontier
  - proof-of-stake
  - correlated-failures
  - ethereum
  - blockchain
  - queueing
status: complete
sources:
  - https://notes.ethereum.org/@djrtwo/risks-of-lsd
  - https://hackmd.io/@sacha/lido-on-ethereum-final
  - https://thedefiant.io/news/defi/lido-rejects-self-limiting
  - https://www.theblock.co/news/defi/2022-06-30-lido-community-strongly-against-limiting-its-ethereum-staking-dominance-155070
  - https://research.lido.fi/t/why-doesnt-lido-self-limit/6206
  - https://research.lido.fi/t/proposal-a-new-purpose-vision-and-mission-for-the-lido-dao/12224
  - https://research.lido.fi/t/goose-4-lido-dao-goals-for-2027/12236
  - https://research.lido.fi/t/triggerable-withdrawals-framework-in-the-lido-protocol/10299
  - https://lido.fi/ldo-hub/reports/h1-2026
  - https://lido.fi/scorecard
  - https://operatorportal.lido.fi/validator-set-updates/august-validator-set-updates-2
  - https://operatorportal.lido.fi/modules/curated-module-v2-1
  - https://blog.lido.fi/a-new-lido-core-upgrade-for-protocol-sustainability-and-a-leaner-ethereum/
  - https://blog.lido.fi/just-how-fast-are-ethereum-withdrawals-using-the-lido-protocol/
  - https://blog.lido.fi/loe-rocklogic-gmbh-slashing-incident
  - https://blog.lido.fi/post-mortem-launchnodes-slashing-incident/
  - https://docs.lido.fi/guides/oracle-spec/accounting-oracle
  - https://www.rocklogic.at/blog/glamsterdam-mainnet-date
  - https://en.bloomingbit.io/feed/news/125538
  - https://www.bit.fan/en/news/list/ethereum-staking-institutions-eip7251-centralization-analysis-f7dd6e5c-en-keyName-8568df30
  - https://cryptoslate.com/bitmines-staked-eth-equals-nearly-12-of-ethereums-active-stake-but-who-controls-it/
  - https://coinmarketcap.com/academy/article/bitmine-bmnr-holds-5-percent-ethereum-supply
  - https://eprint.iacr.org/2023/605
  - https://arxiv.org/html/2404.00644v3
  - https://arxiv.org/html/2401.08610v3
  - https://arxiv.org/pdf/2605.01025
  - https://ethresear.ch/t/unbundling-staking-towards-rainbow-staking/18683
  - https://ethresear.ch/t/key-insights-from-a-formal-framework-of-the-ethereum-staking-market/22813
  - https://eips.ethereum.org/EIPS/eip-8061
  - https://ethereum.org/roadmap/glamsterdam/
  - https://ethereum.github.io/consensus-specs/gloas/beacon-chain/
  - https://blog.stake.fish/eth-exit-queue-passes-entry-december-2026-explained/
  - https://beincrypto.com/ethereum-staking-exit-queue-eip-8061/
  - https://bsc.news/news/ethereum-exit-queue-1-4-million-lido
  - https://www.techflowpost.com/en-US/article/36352/eth-exit-queue-buyers-vs-sellers-steth-liquidity
  - https://www.kiln.fi/post/kiln-responds-to-infrastructure-issue-with-validator-exit-funds-remain-protected
  - https://www.figment.io/insights/ethereums-exit-queue-hits-record-high-what-stakers-need-to-know/
  - https://www.galaxy.com/insights/research/why-eth-unstaking-queue-swelled
  - https://fortune.com/2022/06/29/crypto-winter-crash-nansen-three-arrows-capital-celsius-ether-staked-depeg/
  - https://thedefiant.io/news/defi/steth-depeg
  - https://protos.com/depeg-of-3b-restaking-token-ezeth-causes-over-60m-in-defi-liquidations
  - https://governance.aave.com/t/rseth-incident-report-april-20-2026/24580
  - https://research.glassnode.com/anatomy-of-a-liquidity-freeze/
  - https://governance.aave.com/t/direct-to-aip-closing-the-weth-deficit-on-aave-v3-ethereum-core/26798
  - https://governance.aave.com/t/market-report-aave-during-the-4-5-december-crash/26674
  - https://bitsandcoins.substack.com/p/29-cents-of-bad-debt-and-a-07-exit
  - https://blog.stake.fish/lido-broader-mission-onchain-finance-explained/
  - https://www.theblock.co/news/ecosystems/2025-09-11-ssv-labs-ceo-protocol-not-compromised-validator-slashing-incidents-370299
  - https://forum.cosmos.network/t/signaling-proposal-draft-add-liquid-staking-module-to-the-cosmos-hub/10368
  - https://forum.cosmos.network/t/set-validator-liquid-staking-cap-to-100/11579
  - https://www.datawallet.com/crypto/solana-staking-statistics-and-trends
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What the Thresholds Mean|What the Thresholds Mean]]
    - [[#Share Has to Be Measured at the Right Layer|Share Has to Be Measured at the Right Layer]]
    - [[#Why Fungibility Pulls Toward a Gatekeeper|Why Fungibility Pulls Toward a Gatekeeper]]
    - [[#Loss Grows With the Square of the Failure|Loss Grows With the Square of the Failure]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#From Deposit to Token|From Deposit to Token]]
    - [[#The Exit Queue Is a Shared Resource|The Exit Queue Is a Shared Resource]]
    - [[#What a Discount Measures|What a Discount Measures]]
    - [[#Loops: How a Slow Exit Becomes a Fast Failure|Loops: How a Slow Exit Becomes a Fast Failure]]
    - [[#Two Oracles, Two Ways to Fail|Two Oracles, Two Ways to Fail]]
    - [[#Four Runs Compared|Four Runs Compared]]
    - [[#Limits That Have Been Tried|Limits That Have Been Tried]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Liquid staking pools many people's stake, spreads it over professional operators and hands back a tradable token. That creates two shared failure points: whoever chooses the operators, and the slow exit everyone in the pool depends on. This note is about how those fail, not about whether to hold the tokens.*

- **The fault bound assumes independence.** [[Proof-of-Stake Consensus]] is safe while less than a third of stake fails together. A pool puts a large share of stake behind one set of contracts and one governance vote. Lido held about 22% of staked ETH on November 24, 2026, by its own contributors' figure ([Lido forum](https://research.lido.fi/t/proposal-a-new-purpose-vision-and-mission-for-the-lido-dao/12224)).
- **One share number hides several.** In Lido's case the DAO reaches 22%, but no single operator runs more than 1% of all stake ([scorecard](https://lido.fi/scorecard), Q4 2025). Which number matters depends on what fails.
- **Exits are rationed.** Ethereum lets 256 ETH leave per epoch, about 57,600 ETH a day, shared by everyone. In mid-December 2026 about 1.5 million ETH was waiting, some 26 days' worth ([BeInCrypto](https://beincrypto.com/ethereum-staking-exit-queue-eip-8061/)). At that rate a 22% pool would need about 170 days to leave (my arithmetic).
- **The token trades instantly and redeems slowly.** Any rush shows up as a discount, or as a lending market running out of ETH. The four episodes compared below each failed in a different place.
- **How a lender prices the token decides how it fails.** A market price can set off a liquidation spiral. A redemption rate ignores the discount, and in April 2026 it also ignored 116,500 rsETH that had nothing behind it ([Aave incident report](https://governance.aave.com/t/rseth-incident-report-april-20-2026/24580)).
- **Next:** EIP-8061 is due on mainnet January 26, 2027. It lifts exit capacity about five times at today's stake, and shortens the weak subjectivity period from about 15.7 to 7 days ([EIP-8061](https://eips.ethereum.org/EIPS/eip-8061)).

## ***The Problem***

---

*Staking locks money up, needs technical skill and pays more reliably at scale. Each of those pushes stake toward a few large intermediaries, while the protocol's safety argument assumes many independent ones.*

A solo Ethereum staker needs 32 ETH, a machine that stays online, and patience to get the money back. A **liquid staking protocol** removes all three demands. You deposit any amount, operators run the validators, and you receive a **liquid staking token** (LST) such as stETH that you can sell or lend out at any time.

It's a good deal for each user, which is why it grows. The costs land on the system:

| What the user gets | What the system gets |
|---|---|
| No need to choose or run a validator | Someone else chooses for everyone: a DAO, a company or an algorithm |
| A token everyone accepts | A network effect, so the largest token attracts the most use |
| Losses shared across the pool | Weak individual reason to care which operators are careless |
| Instant exit by selling the token | A promise that is instant only while buyers exist |
| Extra yield by borrowing against it | Lenders exposed to validator risk they never chose |

The distributed-systems version is short. A BFT protocol with weights $w_i$ tolerates faulty weight below $1/3$. Nothing in the proof says faults are independent, but every estimate of how *likely* a one-third fault is does. Pooling changes that estimate without changing a line of the protocol. [[Zonal Isolation and Cell-Based Architecture]] is how one company avoids this inside its own systems. An open network can't assign stake to cells.

## ***Foundations***

---

*Four ideas: what each threshold lets a group do, which layer's share to measure, why a tradable token needs someone at the gate, and why losses grow faster than the failure that causes them.*

### What the Thresholds Mean

| Share of stake failing or acting together | What it can do on Ethereum |
|---|---|
| More than $1/3$ | Stop finality by not voting. Blocks continue, and the [[Inactivity Leak Attacks and Partition Safety\|inactivity leak]] starts |
| More than $1/2$ | Steer the fork choice, so it can censor transactions or other validators' votes |
| $2/3$ or more | Finalize whatever it likes, censored blocks included |

Danny Ryan's 2022 essay *The Risks of LSD* applied these thresholds to pools. His argument was about profit as much as attack: past a threshold, operators who coordinate can earn more from MEV and timing than those who don't, so the pool that is already largest gets better returns and grows. He advised against allocating to any protocol above 25% of stake ([Ryan](https://notes.ethereum.org/@djrtwo/risks-of-lsd)).

Smaller shares matter too. A 2026 paper models an attacker who bets against a pool's token and then uses [[Verifiable Delay Functions and Randomness Beacons|RANDAO bias]] and forking to lower that pool's block share. In its simulations, a party with 20% of stake cuts a 20% pool's block share by about 8.3% ([Yang et al.](https://arxiv.org/pdf/2605.01025)). That assumes instant message delivery and an attacker who ignores their own losses. Whether the token's price would then fall enough to pay for the attack rests on a statistical fit to past prices, which is the weaker half of the argument.

### Share Has to Be Measured at the Right Layer

*"Lido has 22%" is true of its contracts and governance. It isn't true of any operator, client or data center. Each layer is its own failure domain, with its own share.*

```mermaid
flowchart TB
    G["Governance and contracts<br/>one DAO: about 22% of stake"]
    G --> O["Operators<br/>each under 1% of stake"]
    O --> C["Client software<br/>top two execution clients: about 1/3 of curated validators each"]
    O --> H["Hosting<br/>about 44% of curated validators in public cloud"]
```

**Worked example** (my arithmetic, mixing dates, so read it as an order of magnitude). Take 22% for the pool and 90% of that in the curated module ([Lido, July 2026](https://blog.lido.fi/a-new-lido-core-upgrade-for-protocol-sustainability-and-a-leaner-ethereum/)), with client and hosting shares from the Q2 2026 metrics ([operator portal](https://operatorportal.lido.fi/validator-set-updates/august-validator-set-updates-2)):

| What fails | Share of all stake hit through this pool |
|---|---|
| One operator makes a key-handling mistake | under 1% |
| A bug in one leading execution client | $0.22 \times 0.90 \times 1/3 \approx 6.6\%$ |
| Every public cloud at once (an upper bound) | $0.22 \times 0.90 \times 0.44 \approx 8.7\%$ |
| A contract bug or captured governance | 22% |

Two things follow. The pool's *operational* risk is much smaller than its headline share. And the client row isn't really about the pool: the same bug hits everyone else running that client, which is why [[Differential Testing of Consensus Clients|client diversity]] is counted across the network.

The layers also change how you count the parties needed to stop finality. At the end of June 2026 the largest holders were Lido (about 21.2%), Bitmine (11.5%), Coinbase (10.9%) and Binance (7.9%) ([Bit.Fan, citing Lido's H1 report](https://www.bit.fan/en/news/list/ethereum-staking-institutions-eip7251-centralization-analysis-f7dd6e5c-en-keyName-8568df30)). Count Lido as one party and three are enough: $21.2 + 11.5 = 32.7$, just short, and Coinbase takes it over. Count Lido as separate operators and the other three reach only 30.3%, so it takes at least four.

Ownership can mislead in the other direction as well. Bitmine reports its own ETH as staked, but hasn't said how it is divided between its MAVAN validators and outside providers, or which clients and hosts they use, so its 11.8% in September can't be assigned to a single operator ([CryptoSlate](https://cryptoslate.com/bitmines-staked-eth-equals-nearly-12-of-ethereums-active-stake-but-who-controls-it/)).

### Why Fungibility Pulls Toward a Gatekeeper

*If every token is identical, every holder shares every loss. Then letting holders pick their own validators becomes an attack.*

Tzinas and Zindros showed that a pool can't fully offer both of these when some participants are hostile ([2023/605](https://eprint.iacr.org/2023/605)):

- **Proportional representation:** your stake goes to the validator you chose.
- **Fair punishment:** you lose only if the validator *you* chose misbehaves.

**Worked example** (mine). A pool holds 1,000 ETH behind one token, and depositors may pick validators. An attacker deposits 10 ETH and points it at a validator they run. The validator misbehaves for some outside gain and is slashed completely. The pool drops by 10 ETH, or 1%. The attacker's tokens lose 0.1 ETH and everyone else loses 9.9.

So a pool with one interchangeable token needs something at the door:

| Gate | How it works | What it concentrates |
|---|---|---|
| Curated list | Token holders of a DAO approve operators | Power over the whole pool in one vote |
| Operator bond | Operators post their own ETH, which is lost first | Little, but growth is limited by bond capital |
| One company | An exchange runs or hires the validators | Everything |
| Separate token per validator | No sharing of losses | Little, but the tokens are hard to trade |

This is why the largest pool ended up with a governance token above its operators, and why Ryan aimed at that layer: a vote that can remove operators can also tell them what to do. Lido added bonds to its curated operators in July 2026, starting at 11 ETH for the first key ([Curated Module v2](https://operatorportal.lido.fi/modules/curated-module-v2-1)). That moves the first loss onto the operator without changing who holds the gate.

### Loss Grows With the Square of the Failure

Ethereum's correlation penalty takes a share $\min(3S/T, 1)$ of each slashed validator's balance, where $S/T$ is the fraction of all stake slashed around the same time ([[Proof-of-Stake Consensus#Slashing: Turning Evidence Into Punishment|slashing]]). For a pool with share $P$ whose operators get a fraction $f$ of total stake slashed, the token loses

$$
L = \frac{f}{P} \cdot \min(3f,\, 1)
$$

**In plain English:** the first factor is how much of the pool was hit, the second is how hard. Both grow with $f$, so doubling the failure quadruples the loss.

| Slashed together | Loss for those validators | Loss for a 22% pool's token |
|---|---|---|
| 0.5% of stake (one mid-sized operator) | 1.5% | 0.03% |
| 1% (one operator at Lido's soft limit) | 3% | 0.14% |
| 5% (several operators, one shared bug) | 15% | 3.4% |
| 22% (the whole pool) | 66% | 66% |

(My calculation. It leaves out the small initial penalty and missed rewards.)

Real cases sit at the very top of this table. In April 2023, 11 Lido validators run by RockLogic were slashed after a Prysm restart re-imported deleted keys, for a projected 13.77 ETH in all ([post-mortem](https://blog.lido.fi/loe-rocklogic-gmbh-slashing-incident)). In October 2023, 20 run by Launchnodes were slashed when two data centers were live at once, for about 28.7 ETH, and the operator paid ([post-mortem](https://blog.lido.fi/post-mortem-launchnodes-slashing-incident/)). In September 2025 the same mistake cost a cluster of 39 validators at Ankr ([The Block](https://www.theblock.co/news/ecosystems/2025-09-11-ssv-labs-ceo-protocol-not-compromised-validator-slashing-incidents-370299)). All three were failovers that left two signers running, the problem [[Leases and Fencing]] exists to solve. Splitting a validator's key across machines is the other answer ([[Distributed Validator Technology]], planned).

So far, slashing has hurt pools far less than liquidity has.

## ***How We Got Here***

---

*First staking had no exit at all, and the debate was about size. Once exits opened, the trouble moved to queues, leverage and collateral.*

```mermaid
timeline
    title Liquid staking and its failure modes
    2020 : Beacon chain and Lido launch, no withdrawals
    2022 : The Risks of LSD (Ryan)
         : stETH falls to about 0.93 ETH (May to Jun)
         : Lido votes against a self-limit (Jun)
    2023 : Withdrawals open with Shanghai (Apr)
         : Cosmos Hub adopts a 25% cap on liquid stake (Sep)
    2024 : ezETH crash, no withdrawals yet (Apr)
    2025 : Pectra, 2,048 ETH validators and forced exits (May)
         : ETH borrow spike unwinds loops (Jul)
         : Kiln exits everything, queue passes 2.6M ETH (Sep)
    2026 : Unbacked rsETH drains Aave's WETH (Apr)
         : Curated operators post bonds (Jul)
         : Exit queue back above 1.4M ETH (Dec)
    2027 : EIP-8061 due with Glamsterdam (Jan 26)
```

- **The self-limit vote (June 24 to July 1, 2022).** With Lido near a third of stake, a proposal asked whether it should cap itself. More than 99% of voting LDO said no ([The Block](https://www.theblock.co/news/defi/2022-06-30-lido-community-strongly-against-limiting-its-ethereum-staking-dominance-155070), written a day before close; [The Defiant](https://thedefiant.io/news/defi/lido-rejects-self-limiting)). Supporters of a cap feared one governance vote over a third of the network. Opponents said the stake would go to exchanges, which are worse on every layer in the diagram above. Vitalik Buterin suggested fees that rise once a pool passes 15% ([collected arguments](https://hackmd.io/@sacha/lido-on-ethereum-final)).
- **What happened to the share.** It never settled the argument by crossing the line for long. One data provider puts the peak at 33.4% in May 2023 ([Bloomingbit, citing Unfolded](https://en.bloomingbit.io/feed/news/125538)), while a Lido forum post that December described it as steady near 32% ([forum](https://research.lido.fi/t/why-doesnt-lido-self-limit/6206)). It then fell because others grew: since January 2024 total stake rose 15.7 million ETH and Lido's by 550,000 (same Bloomingbit report).
- **Pectra (May 2025).** Validators could now hold up to 2,048 ETH, and a contract that owns the withdrawal address could force an exit. Lido switched its version on in October 2025, so an operator that ignores an exit request can be exited by anyone ([framework](https://research.lido.fi/t/triggerable-withdrawals-framework-in-the-lido-protocol/10299)). Before that, only the operator's own key could start an exit, a weakness Ryan had pointed out.

## ***How It Works***

---

*Follow the money in, then out. The way out has a fixed width, and nearly everything that goes wrong with these tokens happens while people wait in it or try to avoid it.*

### From Deposit to Token

A pool has four moving parts: a contract that takes ETH and issues tokens, operators that run validators, an **oracle** that reports validator balances back to the contract, and a withdrawal queue. The token's value grows in one of two ways ([SoK on LSTs](https://arxiv.org/html/2404.00644v3)):

- **Rebasing** (stETH): one token stays worth about 1 ETH and your balance goes up.
- **Reward-bearing** (rETH, cbETH, wstETH): your balance is fixed and each token redeems for more ETH over time.

Either way there are two prices. The **redemption rate** is backing divided by tokens, which the contract knows. The **market price** is what someone will pay now. Most of what follows is about the gap between them.

Getting out looks like this for Lido ([withdrawal explainer](https://blog.lido.fi/just-how-fast-are-ethereum-withdrawals-using-the-lido-protocol/)):

```mermaid
sequenceDiagram
    participant H as Holder
    participant P as Pool contract
    participant O as Operators
    participant E as Ethereum exit queue
    H->>P: request withdrawal of 100 stETH
    Note over P: buffer = new deposits + rewards + earlier exits
    alt buffer covers it
        P-->>H: ETH within about a day
    else buffer too small
        P->>O: exit these validators
        O->>E: join the shared queue (256 ETH per epoch)
        E-->>P: ETH, after queue + delay + sweep
        P-->>H: ETH, weeks later in a rush
    end
```

The buffer is why small withdrawals are quick, and why speed vanishes when many leave: deposits, which fill the buffer, dry up at the same moment.

If a loss is under way, first-out shouldn't mean unhurt. Lido's **bunker mode** stops paying requests at the old rate during a mass slashing or a drop in total balances, until the loss is known and shared ([oracle spec](https://docs.lido.fi/guides/oracle-spec/accounting-oracle)). It's the pool's defense against a bank run by the best-informed.

### The Exit Queue Is a Shared Resource

Ethereum limits how much stake can leave per epoch, so that validators can't misbehave and be gone before evidence appears ([[Accountability and BFT Forensics]]). The queue is a single line with a fixed service rate, so the wait for whoever joins last is just

$$
W = \frac{Q}{\mu}, \qquad \mu = 256\ \text{ETH/epoch} \times 225\ \text{epochs/day} = 57{,}600\ \text{ETH/day}
$$

**In plain English:** divide the ETH ahead of you by what leaves in a day. This is the fluid version of [[Queueing Theory for Systems#Little's Law|Little's law]].

| Case | ETH leaving | Wait today | Wait under EIP-8061 |
|---|---|---|---|
| Peak of December 2026 | 1.5M | 26 days | 4.9 days |
| Record, September 2025 ([BSC News](https://bsc.news/news/ethereum-exit-queue-1-4-million-lido)) | 2.68M | 47 days | 8.8 days |
| All of a 22% pool | 9.8M | 170 days | 32 days |

(My calculation at 44.5 million ETH staked, where EIP-8061 allows $\lfloor 44.5\text{M}/32{,}768 \rfloor = 1{,}358$ ETH per epoch ([Gloas spec](https://ethereum.github.io/consensus-specs/gloas/beacon-chain/)).)

Three consequences:

- **One operator's caution is everyone's delay.** On September 9, 2025, Kiln began exiting *all* its Ethereum validators after a possible compromise of its infrastructure, and quoted 10 to 42 days ([Kiln](https://www.kiln.fi/post/kiln-responds-to-infrastructure-issue-with-validator-exit-funds-remain-protected)). That was about 1.6 million ETH, and the wait for anyone joining the line passed 45 days ([Figment](https://www.figment.io/insights/ethereums-exit-queue-hits-record-high-what-stakers-need-to-know/)). It was the responsible move, and it used up a resource others needed.
- **Fear of the queue makes the queue.** If you might want your ETH next month, you have to ask now. The December 2026 line began to grow on December 1, before the sharpest price drop ([stakefish](https://blog.stake.fish/eth-exit-queue-passes-entry-december-2026-explained/)).
- **"Move your stake elsewhere" isn't a quick remedy.** At today's rate, users could not leave a captured 22% pool in less than about half a year, even with nobody else in line. That is the practical gap in the argument that market pressure disciplines large pools. It's also why Lido's [[DAO Governance Attacks|dual governance]] stretches a disputed vote's delay as more stakers object.

### What a Discount Measures

A buyer who pays less than redemption value and then waits is lending money. If the wait is $T$ days and they want an annual return $k$, the fair price is

$$
p = (1 + k)^{-T/365}
$$

**Worked example.** On December 22, 2026 the queue was about 24.8 days plus 5.3 for the final sweep, so $T \approx 30$. At $k = 5\%$, $p = 0.996$: a 0.4% discount. That happens to be what stETH's discount reached in early December ([TechFlow](https://www.techflowpost.com/en-US/article/36352/eth-exit-queue-buyers-vs-sellers-steth-liquidity)).

So a small discount is just the price of waiting. It grows when $T$ is long, when $T$ is unknown, or when the backing itself is in doubt:

| Episode | Discount | What was missing |
|---|---|---|
| stETH, June 2022 | about 7% ([The Defiant](https://thedefiant.io/news/defi/steth-depeg)) | No withdrawals existed, so $T$ had no end date |
| ezETH, April 24, 2024 | 18% on one measure, a price near \$700 on Uniswap ([[Restaking and Shared Security#Liquid Restaking Tokens\|details]]) | No withdrawals, one main trading pool |
| rETH, December 4, 2026 | up to 7% ([Aave market report](https://governance.aave.com/t/market-report-aave-during-the-4-5-december-crash/26674)) | Almost no ETH held for redemptions |
| stETH, same night | up to about 3%, back to 0.25% within the hour (same report) | Only buyers, briefly |

The last two rows are the useful pair. Same chain, same night, same kind of asset, and the difference was how quickly someone could turn the token back into ETH.

### Loops: How a Slow Exit Becomes a Fast Failure

LSTs are popular loan collateral. Deposit one worth 1 ETH, borrow 0.9 ETH, buy more, repeat. With loan-to-value $\ell$ the position grows to at most

$$
M = \frac{1}{1 - \ell}, \qquad \text{net yield} = yM - b(M - 1)
$$

for staking yield $y$ and borrow rate $b$.

**Worked example.** With $\ell = 0.9$, $M = 10$. At $y = 2.6\%$ the loop breaks even when $b = 26/9 \approx 2.9\%$. At $b = 2.4\%$ it earns 4.4%. At $b = 4\%$ it loses 10% a year. A borrow rate that moves by one or two points turns thousands of positions from profit to loss together.

```mermaid
flowchart LR
    A["ETH leaves the lending pool"] --> B["Borrow rate rises"]
    B --> C["Loops lose money"]
    C --> D["Unwind: need ETH now"]
    D --> E["Sell the token: discount widens"]
    D --> F["Redeem: exit queue grows"]
    F -->|longer wait| E
    E -->|buyers borrow ETH to buy the discount| A
```

July 2025 ran this loop for real. One large holder pulled ETH out of Aave, borrow rates hit 18%, the spread between staking and borrowing fell to −2.25%, and the validator exit wait went from under an hour to more than eight days ([Galaxy](https://www.galaxy.com/insights/research/why-eth-unstaking-queue-swelled)). Nothing was hacked and no validator failed. The arrow from the discount back to borrowing is real too: in December 2026, wallets borrowed WETH to buy discounted tokens just as it was running short ([Aave market report](https://governance.aave.com/t/market-report-aave-during-the-4-5-december-crash/26674)).

This has the shape of a [[Queueing Theory for Systems#Retries, Feedback and Metastability|metastable failure]]: a trigger that passes, and a feedback loop that keeps the system in its bad state (my comparison, not one the sources make).

### Two Oracles, Two Ways to Fail

*A lender has to put a price on the token. Both reasonable choices are wrong in one situation.*

| Lender uses | During a rush for the exit | When the backing is gone |
|---|---|---|
| **Market price** | Discount triggers liquidations, which sell more, which widens the discount | Reacts within minutes |
| **Redemption rate** | Ignores the discount. No spiral, and loans stay open | Keeps lending against nothing |

**The spiral.** A study of 442 looped stETH positions (537,123 ETH, December 2020 to August 2023) simulated a sale of 170,000 stETH in a model where liquidations push the price down. It ended with 440 of 442 positions liquidated and about 16 times more ETH sold than without the loops ([Xiong et al.](https://arxiv.org/html/2401.08610v3)). In April 2024 ezETH showed a small version: about 10,000 ezETH was liquidated on each of two lenders, though averaged price feeds spared most borrowers below 5x leverage ([Protos](https://protos.com/depeg-of-3b-restaking-token-ezeth-causes-over-60m-in-defi-liquidations)).

**The blind spot.** Aave prices these tokens at their redemption rate, so a discount alone doesn't liquidate anyone. On December 4 and 5, 2026 that worked: \$399 million of debt was liquidated over twelve hours with almost no bad debt ([Aave market report](https://governance.aave.com/t/market-report-aave-during-the-4-5-december-crash/26674)). Eight months earlier the same choice was the hole. On April 18, 2026 an attacker forged a message to Kelp DAO's bridge, which trusted a single verifier ([[Succinct Light Clients]] covers that half), and received 116,500 rsETH. They deposited 89,567 on Aave and borrowed 82,650 WETH ([incident report](https://governance.aave.com/t/rseth-incident-report-april-20-2026/24580)). The liquidation threshold was never reached, because the oracle went on quoting the canonical rate ([Glassnode](https://research.glassnode.com/anatomy-of-a-liquidity-freeze/)).

The redemption rate answers "what is one honest token worth?" It can't answer "are there more tokens than there should be?" That is a separate check, supply against backing, and it has to run somewhere. The incident report gives the broken invariant: the bridge must hold at least as many rsETH as exist on other chains. Afterwards it held 40,373 against 152,577.

The damage then spread to people who had never touched the token. Within about 90 minutes there was no WETH left to withdraw from Aave's main market. Over 29 hours its available liquidity fell 41%, with some depositors borrowing stablecoins as their only way out (Glassnode).

### Four Runs Compared

| | stETH 2022 | July 2025 | rsETH, April 2026 | December 2026 |
|---|---|---|---|---|
| Trigger | Terra's collapse, then forced sellers | One holder withdrew ETH from Aave | Forged bridge message | ETH fell about 16% in hours |
| What ran out | Buyers in one trading pool | Cheap ETH to borrow | ETH in the lending pool | Liquidators' cash |
| Validators at fault | No | No | No | No |
| Exit route | None | 8-day queue | Token frozen | Queue grew to 26 days |
| Who lost | Sellers and lenders to failed funds | Loopers | WETH lenders were locked in, then partners and the DAO paid | Borrowers |
| How it ended | Withdrawals opened in 2023 | Rates fell back | A joint rescue fund | Tokens recovered, queue still long |

Sources: [Fortune on Nansen's report](https://fortune.com/2022/06/29/crypto-winter-crash-nansen-three-arrows-capital-celsius-ether-staked-depeg/), Galaxy, Glassnode and Aave as above; the 16% fall is from [Bits and Coins](https://bitsandcoins.substack.com/p/29-cents-of-bad-debt-and-a-07-exit).

The third row is the point. Consensus faults are the risk everyone modeled, and none of these runs involved one.

### Limits That Have Been Tried

| Approach | Example | Status |
|---|---|---|
| Voluntary cap | Lido's 2022 vote | Rejected |
| Cap in the protocol | Cosmos Hub: at most 25% of all stake may be liquid, chosen to leave room below a third ([2023 proposal](https://forum.cosmos.network/t/signaling-proposal-draft-add-liquid-staking-module-to-the-cosmos-hub/10368)) | In use in September 2023; I didn't confirm today's settings |
| Operator's own money | Cosmos: 1 ATOM of validator bond admits up to 250 of liquid stake. Rocket Pool and Lido's community and curated modules use ETH bonds | Live |
| Spread within the pool | New deposits go to operators with the fewest validators ([Lido's module docs](https://operatorportal.lido.fi/modules/curated-module-v2-1)) | Live |
| Let token holders object | Dual governance | Live |
| Penalize shared failure | EIP-7716 ([[Validator Reward Design and Anti-Correlation Penalties]]) | Declined for Hegotá |
| Split the roles | Rainbow staking: slashable "heavy" work for operators, unslashed "light" work for everyone else ([Monnot, 2024](https://ethresear.ch/t/unbundling-staking-towards-rainbow-staking/18683)) | Research |

A cap works on Cosmos because the chain itself issues the liquid shares and can count them. Ethereum can't see which validators belong to a pool, so a protocol cap would only teach pools to split up. Even on Cosmos, a second cap of 50% per validator turned out to block *small* validators, and a proposal two weeks after launch asked to disable it ([forum, September 2023](https://forum.cosmos.network/t/set-validator-liquid-staking-cap-to-100/11579)).

## ***Where It Is Now***

---

*As of December 26, 2026: Lido is smaller in share and no longer the only large concentration, the exit queue is long, and a fix for the queue is a month away.*

| Measure | Value | Date and source |
|---|---|---|
| ETH staked | about 44.5M, 36.4% of supply | Dec 15 ([BeInCrypto](https://beincrypto.com/ethereum-staking-exit-queue-eip-8061/)) |
| Lido's share | 23.93% → 21.18% over the first half of 2026; "~22%" in November | [H1 report](https://lido.fi/ldo-hub/reports/h1-2026); [forum, Nov 24](https://research.lido.fi/t/proposal-a-new-purpose-vision-and-mission-for-the-lido-dao/12224) |
| Bitmine's staked ETH | 5,227,037, about 11.7% of stake (my division) | Dec 20, company figure via [CoinMarketCap](https://coinmarketcap.com/academy/article/bitmine-bmnr-holds-5-percent-ethereum-supply) |
| Exit queue | 1,403,468 ETH, 25.5 days; Dec 17 high of 1,516,366 | Dec 23 ([BSC News](https://bsc.news/news/ethereum-exit-queue-1-4-million-lido)) |
| Lido's part of that queue | 309,668 ETH, about 22% | same |
| Permissionless operators in Lido | about 8% of its stake; approved ceiling 20% | Dec 10 ([GOOSE-4 thread](https://research.lido.fi/t/goose-4-lido-dao-goals-for-2027/12236)) |
| Solana, for comparison | 16.6% of staked SOL is liquid | Q1 2026 ([Datawallet](https://www.datawallet.com/crypto/solana-staking-statistics-and-trends)) |

- **The concentration question has moved.** The four largest holders had about half of all stake at mid-year. The fastest-growing one is a listed company staking its own money, and it is less open about its operators than Lido is. Lido's exits in December match its share of stake, so the queue doesn't look like a run on Lido in particular.
- **Lido dropped decentralization from its stated purpose.** A vote that closed December 21 replaced "Keep Ethereum decentralized, accessible to all, and resistant to censorship" with "Build the foundations for onchain finance", by 57.9 million LDO to 10.7 million. Contributors say decentralization still matters for stETH. The author said Lido will pursue as much of it as it can afford ([forum](https://research.lido.fi/t/proposal-a-new-purpose-vision-and-mission-for-the-lido-dao/12224); [stakefish](https://blog.stake.fish/lido-broader-mission-onchain-finance-explained/)).
- **Fewer, larger validators.** Lido planned to merge more than 265,000 curated validators into 2,048 ETH ones, taking the network from about 880,000 validators to 628,000 ([July 2026](https://blog.lido.fi/a-new-lido-core-upgrade-for-protocol-sustainability-and-a-leaner-ethereum/)). This cuts network messages. It doesn't change who controls stake, though each key now carries up to 64 times more.
- **The exit fix has a date.** EIP-8061 ships in Glamsterdam. Core developers confirmed January 26, 2027 on their December 17 call. The formal announcement was still to come on December 20 ([RockLogic](https://www.rocklogic.at/blog/glamsterdam-mainnet-date)).
- **The April loss is nearly settled.** rsETH's backing was fully restored by May 26. Aave's main market still carried a deficit of 52,964 WETH, and a plan to close it was posted December 17 and not yet executed ([Aave](https://governance.aave.com/t/direct-to-aip-closing-the-weth-deficit-on-aave-v3-ethereum-core/26798)).

## ***Trade-offs & Open Problems***

---

*Every fix here trades one kind of safety for another. The exit queue shows it most clearly: it protects the chain by trapping the people inside.*

| Choice | Buys | Costs |
|---|---|---|
| Slow exits | Time to catch and punish cheaters; a long weak subjectivity period | Discounts, runs, stake that can't leave a bad pool |
| Fast exits (EIP-8061) | Smaller discounts; market pressure that works | New nodes must trust a checkpoint about 7 days old at most, not 15.7 (figures at 36M ETH staked) |
| One interchangeable token | Deep trading, easy to use | Shared losses, so a gatekeeper |
| Curated operators | Known, diverse, reliable | One vote controls the list |
| Operators with bonds | Open entry, first loss on the operator | Capital limits growth |
| Redemption-rate pricing | No liquidation spiral | Blind to missing backing |

- **Does making exits easier help large pools or hurt them?** EIP-8061's authors argue that slow exits favor big providers, since they can hold reserves and issue a tradable token while a solo staker just waits. That's plausible and untested. A useful thing to watch after January is whether liquid tokens lose share.
- **Nobody measures correlation across pools.** Lido publishes client, hosting and country figures. Exchanges and Bitmine mostly don't. The number that matters for safety, how much stake shares one client *and* one cloud *and* one operator, can't be computed from public data.
- **Lower rewards may concentrate stake further.** One 2025 model finds that cutting issuance shrinks decentralized options more than centralized ones ([Beccuti et al.](https://ethresear.ch/t/key-insights-from-a-formal-framework-of-the-ethereum-staking-market/22813); the work was funded by cyber.Fund). EIP-8363 would cut it ([[Validator Reward Design and Anti-Correlation Penalties#EIP-8363: Changing the Total Without Changing the Duties|tapered burn]]).
- **Who counts the supply?** After April, the open engineering question is where a check of tokens against backing should live: in the bridge, the token, or the lender.
- **Would the chain fork to rescue a pool?** If a bug slashed a fifth of all stake, pressure to undo it would be enormous. Whether a token can be too big to fail has no protocol answer, only the social one described in [[Restaking and Shared Security]].

## ***Resources***

---

*Read Ryan for the argument, EIP-8061 for the queue, and the two Aave reports for how it fails in practice.*

**The size debate**
- [The Risks of LSD](https://notes.ethereum.org/@djrtwo/risks-of-lsd), Danny Ryan, 2022.
- [Arguments for and against limiting Lido](https://hackmd.io/@sacha/lido-on-ethereum-final), 2022; [Why doesn't Lido self-limit?](https://research.lido.fi/t/why-doesnt-lido-self-limit/6206), December 2023.
- [Lido's scorecard](https://lido.fi/scorecard): its own assessment, with figures.

**Theory and measurement**
- [The Principal–Agent Problem in Liquid Staking](https://eprint.iacr.org/2023/605), Tzinas and Zindros, 2023.
- [SoK: Liquid Staking Tokens](https://arxiv.org/html/2404.00644v3), 2024.
- [Leverage Staking with Liquid Staking Derivatives](https://arxiv.org/html/2401.08610v3), 2023 to 2024.
- [Your Loss is My Gain: Low Stake Attacks on Liquid Staking Pools](https://arxiv.org/pdf/2605.01025), 2026.
- [Unbundling staking: Towards rainbow staking](https://ethresear.ch/t/unbundling-staking-towards-rainbow-staking/18683), Barnabé Monnot, February 2024.

**The queue**
- [EIP-8061](https://eips.ethereum.org/EIPS/eip-8061); [ethereum.org on Glamsterdam](https://ethereum.org/roadmap/glamsterdam/).
- [stakefish on the December 2026 queue](https://blog.stake.fish/eth-exit-queue-passes-entry-december-2026-explained/); [Galaxy on July 2025](https://www.galaxy.com/insights/research/why-eth-unstaking-queue-swelled).

**Incidents**
- [Aave: rsETH incident report](https://governance.aave.com/t/rseth-incident-report-april-20-2026/24580) and [December 4 to 5 market report](https://governance.aave.com/t/market-report-aave-during-the-4-5-december-crash/26674); [Glassnode: Anatomy of a Liquidity Freeze](https://research.glassnode.com/anatomy-of-a-liquidity-freeze/).
- Lido post-mortems: [RockLogic](https://blog.lido.fi/loe-rocklogic-gmbh-slashing-incident), [Launchnodes](https://blog.lido.fi/post-mortem-launchnodes-slashing-incident/).

## ***Related Notes***

---

*The consensus rules underneath, the other ways stake gets reused, and the general theory of shared failure and queues.*

- [[Proof-of-Stake Consensus]] — quorums in stake, slashing and churn, which this note stresses with concentration.
- [[Restaking and Shared Security]] — the same stake backing more services, and liquid restaking tokens on top.
- [[Subjective Slashing and Dispute Resolution#Two Keys: a Reporter and a Settler|Subjective Slashing and Dispute Resolution]] — how Lido penalizes operators who keep block rewards that belong to the pool.
- [[Validator Reward Design and Anti-Correlation Penalties]] — pricing shared failure when ownership can't be seen.
- [[Distributed Validator Technology]] (planned) — one validator across several operators.
- [[Inactivity Leak Attacks and Partition Safety]] — what follows when more than a third stops voting.
- [[Accountability and BFT Forensics]] — why exits have to be slow at all.
- [[DAO Governance Attacks]] and [[Upgradeable Contracts and Admin Keys]] — capturing the layer above the operators, and dual governance as a brake.
- [[Succinct Light Clients]] — the bridge half of the rsETH loss.
- [[Queueing Theory for Systems]] — Little's law and metastability.
- [[Zonal Isolation and Cell-Based Architecture]] — designing out shared failure when you own the machines.
- [[Differential Testing of Consensus Clients]] — the client layer of the same problem.
- [[Leases and Fencing]] — the two-active-signers mistake behind the slashings here.
- [[Orbit and Validator Set Rotation]] — how consolidation and large balances change who votes.
- [[Blockspace Auctions and Builder Markets]] — concentration one step along, among block builders.
- [[Onchain Threat Monitoring and Shared Blocklists]] — noticing supply and backing drift apart.
- [[Bribery and Commitment Attacks on Consensus]] — how a pool's size changes whether it goes along with a commitment attack.
