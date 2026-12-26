---
aliases:
  - Governance Attacks
  - Governance Takeover
  - Flash-Loan Voting
  - Vote Sniping
  - Proposal Guardian
  - Optimistic Governance Attack
tags:
  - distributed-systems
  - frontier
  - blockchain
  - ethereum
  - security
  - governance
  - voting
  - quorums
status: complete
sources:
  - https://arxiv.org/abs/2406.15071
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol316-aft2024/LIPIcs.AFT.2024.28/LIPIcs.AFT.2024.28.pdf
  - https://arxiv.org/html/2607.26204v1
  - https://arxiv.org/pdf/2604.25959
  - https://www.usenix.org/system/files/usenixsecurity25-fabrega-entropy.pdf
  - https://hackingdistributed.com/2018/07/02/on-chain-vote-buying
  - https://knowledge.haruko.io/applications-how/governance/moving-beyond-coin-voting-governance
  - https://docs.openzeppelin.com/contracts/governance
  - https://docs.openzeppelin.com/contracts/api/governance
  - https://docs.compound.xyz/v2/governance/
  - https://www.theblock.co/post/82721/makerdao-issues-warning-after-a-flash-loan-is-used-to-pass-a-governance-vote
  - https://medium.com/immunefi/hack-analysis-beanstalk-governance-attack-april-2022-f42788fc821e
  - https://www.certik.com/blog/revisiting-beanstalk-farms-exploit
  - https://www.coinbase.com/blog/exploiting-governance-with-metamorphic-proposals
  - https://www.theblock.co/post/231637
  - https://forum.arbitrum.foundation/t/dao-discussion-vote-buying-services/28934
  - https://www.hypernative.io/insights/blog/governance-attacks-explained
  - https://blockaid.io/blog/governance-takeovers-how-22m-was-drained-and-how-to-stop-them
  - https://www.quillaudits.com/blog/hack-analysis/bonk-dao-governance-takeover-exploit
  - https://rekt.news/bonkdao-rekt
  - https://defimon.xyz/blog/term-finance-hack-august-2026
  - https://blocksec.com/blog/web3-security-term-finance-mayachain-exploits
  - https://www.coindesk.com/markets/2026/08/24/ethereum-lending-app-term-finance-loses-usd8-5-million-after-attacker-buys-voting-power
  - https://forum.moonwell.fi/t/governance-notice-unverified-proposal-on-moonriver-mip-r39/2143
  - https://forum.cosmos.network/t/neutron-governance-attack-cosmos-hub-response-and-recovery-update/17369
  - https://itokenly.com/hacks/neutron-governance-astroport-drop
  - https://sigintzero.com/blog/neutron-9-4m-governance-admin-takeover
  - https://hoge.gg/silence-is-a-yes-1inch-neutron-governance-attack-2026/
  - https://gov.1inch.network/t/1ip-xx-fund-the-governance-defense-safe-with-2-5-eth-to-formalize-and-automate-reality-module-defense/1006
  - https://crypto.news/safedao-8-suspected-governance-attacks/
  - https://paragraph.com/@unlockprotocol/beyond-the-dao-governance-responsibility-and-the-legacy-of
  - https://www.comp.xyz/t/recent-governance-activity-in-context-the-record-since-2024/8120
  - https://www.comp.xyz/t/proposal-guardian-cancellation-of-proposal-619/8221
  - https://daotimes.com/compound-multisig-cancels-vote-to-end-its-own-veto-power/
  - https://www.comp.xyz/t/snapshot-governance-updated-voting-framework/8265
  - https://thedefiant.io/news/defi/compound-tmc-proposes-taking-over-execution-of-dao-decisions
  - https://www.comp.xyz/t/interim-risk-and-execution-framework/8333
  - https://www.comp.xyz/t/compound-v3-upgrades-service-patch-2-and-partial-liquidations/8353
  - https://docs.ens.domains/dao/proposals/5.10/
  - https://docs.ens.domains/dao/proposals/6.50/
  - https://www.theblock.co/news/ecosystems/2026-06-30-ens-co-founder-nick-johnson-blocks-security-council-renewal-with-80-of-votes-406767
  - https://crypto.news/ens-dao-activates-two-year-veto-council-after-20m-bonkdao-attack/
  - https://github.com/lidofinance/dual-governance/blob/main/docs/mechanism.md
created: 2026-12-25
updated: 2026-12-26
---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Life of a Proposal|The Life of a Proposal]]
    - [[#Two Meanings of Quorum|Two Meanings of Quorum]]
    - [[#The Price of a Majority|The Price of a Majority]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Borrowed Votes and Snapshots|Borrowed Votes and Snapshots]]
    - [[#Bought Votes and Empty Rooms|Bought Votes and Empty Rooms]]
    - [[#Late Votes|Late Votes]]
    - [[#Rented Votes|Rented Votes]]
    - [[#Proposals That Aren't What They Say|Proposals That Aren't What They Say]]
    - [[#When Silence Means Yes|When Silence Means Yes]]
    - [[#Votes That Reach Further Than Expected|Votes That Reach Further Than Expected]]
    - [[#Who Can Say Stop|Who Can Say Stop]]
    - [[#A Defender's Checklist|A Defender's Checklist]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*In a governance attack nothing is broken into. The attacker gets enough votes, the vote passes, and the contracts do what the vote says. The defence is to make winning cost more than it pays, and to leave someone awake with the power to stop it.*

- **The mechanism.** Many protocols let token holders vote on proposals, and a passed proposal can move the treasury or change the code. Tokens can be bought, borrowed or rented. If a majority costs less than what it controls, the vote is for sale.
- **It is cheap because few people vote.** An average of about 5% of token supply took part in votes across the DAOs in a 2024 study ([SoK: Attacks on DAOs](https://drops.dagstuhl.de/storage/00lipics/lipics-vol316-aft2024/LIPIcs.AFT.2024.28/LIPIcs.AFT.2024.28.pdf)). In August 2026 about half an ether plus \$25 was enough to take control of six Term Finance vaults holding \$8.5 million ([Defimon](https://defimon.xyz/blog/term-finance-hack-august-2026)).
- **Flash loans are the solved part.** Counting votes at a past block stops them. It does nothing about tokens that were really bought.
- **A timelock without a veto is only a warning.** Unlock's holders watched a hostile proposal wait out its two days in public, and nobody had the power to cancel it.
- **A veto is a power of its own.** In October 2026 Compound's guardian multisig cancelled a passed vote that would have removed the guardian. In December the DAO handed execution to a committee.
- **Where it stands, December 25, 2026.** The year's takeovers include BonkDAO (about \$20 million), Term (\$8.5 million) and Neutron (about \$6.2 million withdrawn). The trend is towards veto councils, higher thresholds and less power for a plain token vote.

## ***The Problem***

---

*A DAO replaces an administrator with a vote. That removes the single key an attacker could steal, and creates a market in which the same power can be bought openly.*

[[Upgradeable Contracts and Admin Keys]] asks who can change a contract's code. For a large group of protocols the answer is "whoever wins a token vote". This note is about what happens when the wrong person wins.

A **DAO** (decentralized autonomous organization) is a set of contracts that holds money or permissions and acts when a vote passes. Usually one token is one vote. The appeal is real: no founder can run off with the funds. But look at it as an access-control system:

| Property | Ordinary admin key | Token vote |
|---|---|---|
| How an attacker gets it | Steal it | Buy, borrow or rent it on an open market |
| Is getting it illegal or detectable? | A theft; usually leaves traces | An ordinary trade |
| Who the voters are | Known | Unknown, and changes every block |
| What limits the damage | The role's permissions | Whatever proposals are allowed to do, often everything |

The code can be perfect. [QuillAudits' report](https://www.quillaudits.com/blog/hack-analysis/bonk-dao-governance-takeover-exploit) on BonkDAO's loss found no contract bug, no stolen key and no flash loan, so an audit that only looks for bugs would have passed it.

How often does it happen? The SoK paper collected 28 incidents up to 2024 and sorted their methods into four groups. Some attacks used more than one, so the counts add up to more than 28 ([AFT 2024](https://drops.dagstuhl.de/storage/00lipics/lipics-vol316-aft2024/LIPIcs.AFT.2024.28/LIPIcs.AFT.2024.28.pdf)):

| Group | Incidents | What it covers |
|---|---|---|
| **Token control** | 14 | Buying, borrowing or already holding enough votes |
| **Human and interface** | 9 | Misleading descriptions, spam, infiltration, vote timing |
| **Code and protocol** | 9 | Bugs in the governance contracts or in something they depend on |
| **Bribery** | 4 | Paying others for their votes |

The authors point out that audits mostly find problems in the third group, while many real attacks exploit the people.

## ***Foundations***

---

*Three things explain almost every case: the steps a proposal goes through, why "quorum" here gives none of the safety it gives in consensus, and the simple arithmetic of what a majority costs.*

### The Life of a Proposal

Most on-chain systems follow the pattern of Compound's Governor, now packaged by OpenZeppelin ([guide](https://docs.openzeppelin.com/contracts/governance)):

```mermaid
stateDiagram-v2
    [*] --> Pending: propose (needs the proposal threshold)
    Pending --> Active: voting delay ends, votes are fixed at a snapshot
    Active --> Defeated: quorum missed or more against
    Active --> Succeeded: quorum met and more for
    Succeeded --> Queued: enters the timelock
    Queued --> Executed: delay ends
    Pending --> Canceled
    Active --> Canceled
    Queued --> Canceled: only if someone holds this power
    Executed --> [*]
```

| Setting | What it means | What it should stop | Compound's values ([docs](https://docs.compound.xyz/v2/governance/)) |
|---|---|---|---|
| **Proposal threshold** | Votes needed to propose | Spam and drive-by proposals | 25,000 COMP |
| **Voting delay** | Time between proposal and snapshot | Surprise; gives holders time to delegate | 2 days |
| **Voting period** | How long votes are accepted | Missing the vote | 3 days |
| **Quorum** | Minimum votes for the result to count | Deciding with almost nobody present | 400,000 COMP in favour |
| **Timelock** | Wait between passing and executing | Instant theft; gives time to leave or cancel | 2 days |

Each row is a price or a delay. An attack usually finds the row set to zero.

One more detail matters. In many tokens, votes count only after the holder **delegates** them, to someone else or to themselves. A study of 48 Ethereum DAOs found that 36 need some such registration, and that on average only 21% of tokens were registered. In 14 of the 36, more tokens sat in exchanges and lending protocols than were registered to vote ([Pahari et al., Apr 2026](https://arxiv.org/pdf/2604.25959)). Those are tokens an attacker can buy or borrow, set against holders who aren't in the room.

### Two Meanings of Quorum

Elsewhere in this vault a quorum is a safety proof. In [[Paxos]] or [[Byzantine Fault Tolerance]], any two quorums overlap in at least one honest member, so two conflicting decisions can't both pass. That works because the members are known and a bounded number of them are faulty. [[Weighted and Dynamic Quorums]] extends the idea to unequal votes, still under a bound on faulty weight.

A governance quorum is only a turnout rule:

| | Consensus quorum | Governance quorum |
|---|---|---|
| Membership | Known, changed by agreement ([[Reconfiguration]]) | Whoever holds tokens at the snapshot |
| Assumption on bad weight | Below 1/3 or 1/2 | None; it is for sale |
| What it guarantees | Overlap with an earlier decision | That enough weight showed up |
| Who can supply it | Several members | One buyer |

BonkDAO shows the last row. The quorum was 879.95 billion BONK, 1% of supply. One wallet supplied 99.87% of the yes votes ([QuillAudits](https://www.quillaudits.com/blog/hack-analysis/bonk-dao-governance-takeover-exploit)). A quorum that a single account can meet doesn't measure agreement at all. It is a price tag.

[[Proof-of-Stake Consensus]] also sells voting weight, with a difference: validators who sign conflicting votes can be slashed. A DAO voter who passes a ruinous proposal normally loses nothing except the token's fall in price.

### The Price of a Majority

Suppose the attacker votes alone with $v$ votes, others cast $a$ votes against, quorum is $q$, and a simple majority of votes cast wins. The attacker needs

$$
v \;\ge\; \max(q,\; a + 1)
$$

In plain English: enough to meet quorum, and enough to beat whoever turns up to object. When nobody turns up, quorum is the whole price. When many do, the objectors set it.

Buying tokens isn't the full cost, because they can be sold afterwards or borrowed in the first place. The attack pays when

$$
V_{\text{reach}} \;>\; \underbrace{(p_{\text{buy}} - p_{\text{sell}})\,v}_{\text{loss on resale}} \;+\; \text{fees} \;+\; \text{risk of being stopped}
$$

where $V_{\text{reach}}$ is everything a passed proposal can take: the treasury, plus user funds behind upgradeable contracts, plus open approvals.

*Worked example, BonkDAO.* Quorum $q$ = 879.95 billion. Votes against: 0.71 billion. So $v$ had to be about 880 billion, and the attacker assembled 882.2 billion for about \$4.4 million. The treasury transfer was worth about \$20 million. Even if every bought token had ended up worthless, the trade paid more than four times over.

The same division for other 2026 cases (ratios are my arithmetic from the figures cited; the last column ignores resale):

| Case | Spent on votes | Taken or at risk | Ratio |
|---|---|---|---|
| BonkDAO, Jul 6 | About \$4.4 million | About \$20 million taken | About 4.5 |
| Neutron, Sep 22 | 20,199 USDC | About \$6.24 million withdrawn | About 310 |
| Moonwell on Moonriver, Mar 24 | About \$1,808 | About \$1.08 million at risk, stopped | About 600 |
| BarnBridge, Jul 15 | About \$600 | About \$776,600 taken | About 1,300 |
| Term Finance, Aug 23 | About \$976 (0.5 ETH plus \$25) | About \$8.5 million taken | About 8,700 |

The lesson in the table is that the cheapest targets aren't the ones with the smallest treasuries. They are the ones where **the token has collapsed or nobody has registered to vote, while the vote still controls something valuable**.

## ***How We Got Here***

---

*The first warnings were about vote buying, in 2018. Flash loans then made borrowed votes nearly free, snapshots closed that hole, and by 2026 attackers were simply buying tokens in protocols that people had stopped watching.*

```mermaid
timeline
    title Attacks by vote
    2018 : Dark DAOs described, hidden vote-buying cartels (Jul)
    2020 : A flash loan helps pass a MakerDAO vote (Oct)
    2021 : Buterin argues against coin voting alone (Aug)
    2022 : Build Finance taken over (Feb)
         : Beanstalk, about $182M in damage (Apr 17)
    2023 : Tornado Cash, a proposal that changed after the vote (May 20)
         : Synthetify, a test of who is watching (Oct 17)
    2024 : Compound Proposal 289 passes in the last half hour (Jul)
         : ENS seats a veto council with a two-year limit (Jul)
         : Compound adds a Proposal Guardian (Aug)
    2025 : LobbyFi sells 19.3M Arbitrum votes for 5 ETH (Mar)
    2026 : Moonwell stopped (Mar)
         : TOP DAO (Jun), BonkDAO and BarnBridge (Jul), Term (Aug), Neutron (Sep)
         : Compound's guardian cancels its own removal (Oct 31)
         : Unlock DAO (Dec 1)
```

- **Dark DAOs, July 2018.** Daian and co-authors argued that on-chain voting "fundamentally degrades to plutocracy", because contracts can pay for votes and check that they were delivered. With trusted hardware, a buying cartel could hide even its own existence ([Hacking, Distributed](https://hackingdistributed.com/2018/07/02/on-chain-vote-buying)).
- **MakerDAO, October 2020.** A team borrowed about \$7 million of MKR inside one transaction to push through its own oracle whitelisting. It was not thought to be malicious. Maker's response was to give holders more time to react and to look for longer-term fixes ([The Block](https://www.theblock.co/post/82721/makerdao-issues-warning-after-a-flash-loan-is-used-to-pass-a-governance-vote)).
- **Beanstalk, April 17, 2022.** The same trick used for theft. See [[#Borrowed Votes and Snapshots|below]].
- **Synthetify, October 2023.** The attacker bought enough tokens to outvote the largest holders, then filed more than 20 meaningless proposals over two months to see whether anyone would react. Nobody did. The next one took the treasury ([SoK](https://arxiv.org/abs/2406.15071)).
- **Compound, 2024.** A group led by a trader known as Humpy won a vote to move 499,000 COMP, about \$24 million. It was settled by a truce, and the DAO then created an address that can cancel proposals. The sequel is in [[#Where It Is Now|Where It Is Now]].

## ***How It Works***

---

*Each attack exploits one assumption: that votes are held rather than borrowed, that voters are paying attention, that the text matches the code, or that someone will object. Going through them one by one shows which setting closes which hole.*

### Borrowed Votes and Snapshots

A **flash loan** lends any amount with no collateral, on the condition that it is repaid within the same transaction. If votes are counted from current balances, anyone can hold a majority for a few seconds at the cost of a fee.

Beanstalk needed three design choices to line up ([Immunefi](https://medium.com/immunefi/hack-analysis-beanstalk-governance-attack-april-2022-f42788fc821e); [CertiK](https://www.certik.com/blog/revisiting-beanstalk-farms-exploit)):

1. Voting power came from deposits, and counted immediately.
2. An emergency path let a proposal execute as soon as it had two-thirds support, once it was a day old.
3. So voting and execution could happen in one transaction.

The attacker filed the proposal, waited a day, borrowed about \$1 billion in stablecoins plus some BEAN and LUSD, reached more than 78% of the vote, executed and repaid. The protocol's losses were put at about \$182 million and the attacker kept roughly \$76 million. The one-day wait had been public, but the hostile *votes* appeared only at the moment of execution.

**The fix is to read the past.** Record every account's votes by block and count them at a snapshot block $s$ that is already over:

$$
\text{weight}(x) = \text{votes}(x, s), \qquad s < b_{\text{vote}}
$$

In plain English: what counts is what you held at an earlier block. A flash loan begins and ends inside one block, so at the end of every past block its holdings are zero.

*Worked example (illustrative block numbers).*

| Block | Event | Attacker's recorded votes | Counts? |
|---|---|---|---|
| 1,000 | Proposal created | 0 | |
| 15,400 | Snapshot, after the voting delay | 0 | This is the only number that matters |
| 15,900 | Borrows 10 million, votes, repays, all in one transaction | 0 at the end of the block | Weight is 0 |

This is the same idea as reading from a snapshot in [[MVCC and Version Garbage Collection|a multi-version database]]: everyone's vote is evaluated against one consistent past version. OpenZeppelin gives double voting as the reason for it, since tokens can't be counted, passed on and counted again.

Two limits:

- **The snapshot stops borrowing for a second, not for a week.** BonkDAO's attacker bought some tokens on exchanges and borrowed others against collateral, and held them across the vote ([Rekt](https://rekt.news/bonkdao-rekt)).
- **The vote outlives the holding.** After the snapshot the tokens can be sold while the votes still count. Unlock's team saw decisive addresses sell after voting ([Unlock](https://paragraph.com/@unlockprotocol/beyond-the-dao-governance-responsibility-and-the-legacy-of)). Someone voting to destroy value can avoid most of the price fall. Locking voted tokens until execution would prevent it, at the cost of discouraging honest voters.

It isn't fully retired as an attack, either. Blockaid's 2026 list includes Unicly, where voting power was flash-borrowed for a single block, and the "Token of Power" (TOP) DAO, where a buyer with just over half of a 16,384-token supply created, passed and executed a proposal in one transaction ([Blockaid](https://blockaid.io/blog/governance-takeovers-how-22m-was-drained-and-how-to-stop-them)).

### Bought Votes and Empty Rooms

The commonest pattern of 2026 needs no trick. The attacker looks for a protocol whose electorate has gone, and becomes it.

**Term Finance, August 2026**, is the extreme case. Every vault came with its own small DAO. Depositors could vote only if they first wrapped their vault shares into a second token. In sixteen months, one address had wrapped 0.05 shares ([Defimon](https://defimon.xyz/blog/term-finance-hack-august-2026)).

| Quantity | Value |
|---|---|
| Wrapped votes before the attack (ETH vault) | 0.05 |
| Bought and wrapped by the attacker for 0.5 ETH | 0.4852 |
| Total at the snapshot | 0.5352 |
| Attacker's share | 90.66% |
| Minimum participation, 5% of *wrapped* supply | 0.0268 votes |
| Votes needed to propose | 0 |

The participation rule was a percentage of the wrong total. Five percent of an empty room is nobody. BlockSec's conclusion was the same: both checks were relative, so nothing set a floor on how much capital or how many voters a decision needed ([BlockSec](https://blocksec.com/blog/web3-security-term-finance-mayachain-exploits)). In the five USDC vaults the wrapped supply was zero, and 5 USDC in each bought all of it.

The ETH vault's proposal was public from August 17 to August 23, yet noticing it would not have let depositors outvote it. Votes were fixed at the moment the proposal was created, with no voting delay, so shares wrapped afterwards didn't count. The useful reaction was to withdraw (my reading). Once the money had gone, the largest depositor wrapped its shares and held 99.98% of the vote, for the next proposal.

**The room can also empty over time.** BarnBridge was dormant, and about \$600 of tokens passed what looked like a routine proxy upgrade. The new code collected USDC through old approvals from about 50 wallets ([Blockaid](https://blockaid.io/blog/governance-takeovers-how-22m-was-drained-and-how-to-stop-them)). That is the standing danger of [[Approval and Permit Phishing|unlimited approvals]]: the permission stays after everyone, users included, has stopped watching.

**Defences that fit this case:**

- Set quorum and thresholds as **absolute amounts checked against the value controlled**, and review them when the token price falls. After an attempt in September 2026, Olas raised its proposal threshold from 5,000 to 250,000 tokens and its quorum from 3% to 10% ([Hypernative](https://www.hypernative.io/insights/blog/governance-attacks-explained)).
- Measure participation against all deposits, not only those that opted in.
- When a project winds down, reduce what its governance can do before the voters leave.

### Late Votes

**Vote sniping** means holding back a large vote until the last minutes, so opponents see a proposal that is losing and don't react.

Compound's Proposal 289 in July 2024 is the measured example. It passed 682,191 to 633,636, and 563,591 of the votes for it (82%) arrived in the last 170 blocks, about 34 minutes ([Pahari et al., Jul 2026](https://arxiv.org/html/2607.26204v1)). Neutron's attacker staked eleven minutes before the close, and that stake was 84.7% of the yes votes ([incident summary citing the post-mortem](https://itokenly.com/hacks/neutron-governance-astroport-drop)). Unlock's final vote turned in the last 96 seconds.

The standard repair is an extension. OpenZeppelin's `GovernorPreventLateQuorum` guarantees a minimum voting period after quorum is reached ([docs](https://docs.openzeppelin.com/contracts/api/governance)):

$$
t_{\text{end}} = \max(t_{\text{deadline}},\; t_{\text{quorum}} + E)
$$

In plain English: if quorum is reached late, the vote stays open for at least another $E$, so there is always time to answer.

*Worked example, Proposal 289.* Before the final rush there were 682,191 − 563,591 = 118,600 votes for, below Compound's quorum of 400,000. So quorum was reached inside the last 34 minutes. With $E$ = 2 days (illustrative), voting would have run about two more days, and the margin to beat was under 50,000 votes. (My calculation. Compound didn't have this rule.)

The rule has a gap that follows from its definition. It reacts to *quorum* arriving late, not to the *result* flipping late. If a proposal has already met quorum and is losing, a last-minute vote can turn it without any extension. Lido closes the gap differently: on the last day, votes can only be cast **against**. The same study found that only four of 48 DAOs (Lido, Frax, Origin and Angle) resisted sniping at all.

### Rented Votes

Buying influence doesn't require buying tokens. Buterin's 2021 essay describes the separation: a token bundles an economic interest with a vote, and lending, wrapping or custody can pull them apart, so the voter is no longer the one who suffers from a bad vote ([essay, republished copy](https://knowledge.haruko.io/applications-how/governance/moving-beyond-coin-voting-governance)).

The arithmetic is a collective-action problem. If a bad decision costs each voter $D$, and one voter changes the outcome with probability $p$, then a voter thinking only of their own payoff accepts a bribe $B$ whenever

$$
B > p \cdot D
$$

*Worked example (illustrative).* The decision would cost each voter \$1,000 and there is a 1% chance that a given vote decides it. Any bribe above \$10 is worth taking. With 1,000 such voters, an attacker spends a little over \$10,000 to cause \$1 million of harm.

There is a working market. In March 2025 one buyer paid **5 ETH (about \$10,000)** on LobbyFi to direct **19.3 million ARB of votes, worth about \$6.5 million**, in an election for an Arbitrum oversight committee. Votes for an earlier proposal had sold for 0.0652 ETH. The candidate said they hadn't asked for them and disclosed it. In the discussion several delegates argued against a ban, because a public market can at least be seen, and a ban would push deals out of sight ([Arbitrum forum](https://forum.arbitrum.foundation/t/dao-discussion-vote-buying-services/28934)).

A bribe works because the buyer can check delivery, and on-chain votes are public receipts. Hiding them weakens that and also removes the running tally that sniping relies on. In the 48-DAO study only Illuvium kept votes sealed until the end. The 2018 article's warning still stands, though: trusted hardware can let a voter prove how they voted even when the ballot is secret.

### Proposals That Aren't What They Say

Voters mostly read titles. What executes is a list of encoded calls. The gap has taken several forms:

| Trick | Example | What a check would show |
|---|---|---|
| **Title and payload differ** | Unlock: an "AI integration" proposal with three ownership transfers. BonkDAO: a reform plan with a treasury transfer to the proposer's wallet | Decoded calls that name admin functions or a new recipient |
| **Copy of an honest proposal** | Moonwell's #74 imitated #73. Tornado Cash's claimed to match one already passed | A line-by-line comparison with the original |
| **Spam as cover** | Synthetify; Unlock, with 48 attack-related proposals in September 2026 alone | A list ranked by what each proposal can do, not by date |
| **Code replaced after the vote** | Tornado Cash, May 2023 | The code at the target address differs from what was voted on |

The last one is a **time-of-check to time-of-use** bug at the level of an organization. Voters approved an *address*. The contract there was later destroyed and different code placed at the same address, which then ran with governance's full power. It gave the attacker 1.2 million votes, and 483,000 TORN left the vault ([Coinbase](https://www.coinbase.com/blog/exploiting-governance-with-metamorphic-proposals); [The Block](https://www.theblock.co/post/231637)). Ethereum's 2024 Dencun upgrade closed that particular route (see [[Upgradeable Contracts and Admin Keys#How We Got Here|the upgrade note]]), but the general rule remains: **approve code, not an address**. A proposal that calls a proxy has the same weakness today, because the proxy's target can change between the vote and execution (my reading). The defence is to record a hash of the target's code when the proposal is made and refuse to execute if it differs.

BonkDAO's transfer was visible on the voting site for the whole period ([Rekt](https://rekt.news/bonkdao-rekt)). Being public isn't the same as being read. That is the case for tools that decode and simulate every proposal and alert on dangerous calls, in the way [[Transaction Simulation for Wallet Security]] does for a single user.

### When Silence Means Yes

Some DAOs vote off-chain on Snapshot, which costs nothing, and then need a way to act on the result. One common bridge is an [[Optimistic Oracles and Challenge Windows|optimistic oracle]]: anyone may claim "this proposal passed" and post a bond, and the claim becomes true unless somebody disputes it in time.

That turns the usual failure around. The attacker needs no votes at all, only for nobody to be watching. On September 14, 2026 a fresh wallet funded with about 0.2 ETH made such a claim against 1inch's treasury of about \$4.76 million, with a 0.1 ETH bond ([hoge.gg](https://hoge.gg/silence-is-a-yes-1inch-neutron-governance-attack-2026/)). It was fended off. Between December 12 and 18, SafeDAO and the related Safenet faced eight suspected attempts of the same kind. No theft had resulted when they were described on December 18, though five answers were still open ([crypto.news](https://crypto.news/safedao-8-suspected-governance-attacks/)).

Defending has a cost and a rhythm. In the module 1inch uses, each answer must at least double the previous bond, and every new answer restarts a 72-hour timer:

| Step | Who | Answer | Bond (ETH) |
|---|---|---|---|
| 1 | Attacker | Yes | 0.1 |
| 2 | DAO | Invalid | 0.2 |
| 3 | Attacker | Yes | 0.4 |
| 4 | DAO | Invalid | 0.8 |
| 5 | Attacker | Yes | 1.6 |
| 6 | DAO | Asks for arbitration, about 0.36 ETH | |

This is the ladder in [1inch's own defence plan](https://gov.1inch.network/t/1ip-xx-fund-the-governance-defense-safe-with-2-5-eth-to-formalize-and-automate-reality-module-defense/1006), which asked for 2.5 ETH set aside so that someone can always respond. The forum page doesn't show whether it was approved. Winning returns the bonds. The real requirement is that a person with funds is awake within every window, every time, while the attacker can try as often as they like.

SafeDAO found a subtler problem. Two honest defenders gave *different* blocking answers, "no" and "invalid", and one of them could lose their bond although the attack was stopped. Rules for defenders have to be as exact as rules for proposers.

### Votes That Reach Further Than Expected

$V_{\text{reach}}$ is often larger than anyone wrote down.

**Neutron, September 22, 2026.** Neutron is a Cosmos chain. Two applications on it, Astroport and Drop, guarded their contracts with their own multisigs. But the chain's own governance could change the administrator of **any** contract, and did so immediately when a proposal passed. All the stake behind that vote was worth about \$113,000 ([SigIntZero](https://sigintzero.com/blog/neutron-9-4m-governance-admin-takeover)).

```mermaid
sequenceDiagram
    participant A as Attacker
    participant G as Neutron chain governance
    participant C as Astroport and Drop contracts
    participant H as Cosmos Hub validators
    A->>G: Proposal 9, "AI Agent Takeover", eleven admin changes
    Note over G: One earlier proposal with this payload was rejected, another withdrawn
    A->>G: 11 minutes before close, stakes 31.6M NTRN bought for 20,199 USDC
    G->>C: Vote passes, admin rights move at once
    A->>C: Replaces the code in ten contracts and withdraws
    Note over G: Neutron halts about 5 hours later
    A->>H: Part of the ATOM is bridged to the Hub
    Note over H: Validators holding over 1/3 stop their nodes
    H->>H: Restart after about 24.5 hours, 1,227,121 ATOM moved to a multisig
```

About \$6.24 million was withdrawn by the post-mortem's prices, of which it counts \$4.01 million as secured ([summary with primary links](https://itokenly.com/hacks/neutron-governance-astroport-drop)). Other counts reach \$9.4 million; the post-mortem avoids counting the same ATOM twice.

Two lessons:

- **An application inherits its platform's governance.** A careful multisig on top means nothing if a vote underneath can replace it. This is the "weakest path" rule from [[Upgradeable Contracts and Admin Keys#Every Path to the Code Pointer|the upgrade note]], one layer down.
- **The last defence was social.** Cosmos Hub validators stopped a chain that hadn't been attacked, agreed on a one-time edit to its state, and restarted with more than two-thirds of voting power on the new binary ([Cosmos Hub forum](https://forum.cosmos.network/t/neutron-governance-attack-cosmos-hub-response-and-recovery-update/17369)). It worked because one address still held most of the funds. It also shows that a supermajority of validators can move anyone's balance, a power usually left unsaid.

### Who Can Say Stop

A timelock gives time. Someone still has to be able to use it. For a hostile proposal to be stopped,

$$
T_{\text{notice}} + T_{\text{agree}} + T_{\text{cancel}} \;<\; D_{\text{vote}} + D_{\text{timelock}}
$$

and the cancel power has to exist, be held by someone who is paying attention, and not be removable by the vote itself. Each condition has failed in practice:

| What was missing | Case | Detail |
|---|---|---|
| **No veto at all** | Unlock, Dec 2026 | No canceller role. Lawyers had advised against keeping such a power when the foundation was set up |
| **A veto pointed at the wrong party** | Term, Aug 2026 | Depositors could veto the *managers'* changes. Nothing could cancel a proposal of the vault's DAO, and its first act was to set the managers' seven-day delay to zero |
| **A veto nobody used** | Term again; Yuan Finance | Five veto votes in ten months closed with no votes cast. Yuan had a vetoer that didn't act |
| **A veto about to expire** | ENS, Jul 2026 | One holder defeated the council's renewal weeks before its powers ended |
| **A veto that is itself disputed** | Compound, 2026 | See [[#Where It Is Now|Where It Is Now]] |

The MPI-SWS and VU Amsterdam study found **15 of 48 DAOs had neither a vetoer nor a trusted party certifying results**. Of ten attacks where someone acquired tokens to win a vote, five failed, and in the failed cases a trusted party could veto or refuse to certify ([Pahari et al.](https://arxiv.org/html/2607.26204v1)). That is the best evidence I found that a veto works.

Designs differ in who holds the power and what limits it:

| Design | Who can stop a proposal | Limits on that power | Example |
|---|---|---|---|
| **Proposer drops below threshold** | Anyone, if the proposer's votes fall too low | Automatic | Compound; Moonwell's hostile proposal was cancelled after two days, and its team described this rule |
| **Guardian or council** | A multisig | Cancel only; often with an end date or written grounds | ENS (5 of 8, two years); Compound (5 of 9, later 5 of 11) |
| **Dual governance** | The people affected, by locking their own assets | Costly to use; can delay, and block while objectors leave | Lido |
| **Exit or fork** | Nobody; objectors take their share and go | Needs assets that can be split | Nouns; The DAO's 2016 fork |
| **Optimistic, reversed** | Anyone with a bond | Works only if watched | 1inch, SafeDAO |

**Lido's version, worked.** LDO holders govern, but stakers bear the risk. Stakers who object lock stETH in a contract. Once the locked share $R$ reaches 1%, execution is delayed by

$$
L(R) = 5 + \frac{R - 1\%}{10\% - 1\%} \times 40 \ \text{days}, \qquad 1\% \le R < 10\%
$$

In plain English: the more people object, the longer everyone gets to leave, from 5 days up to 45. If 4% is locked, the delay is $5 + \tfrac{3}{9}\times 40 \approx 18.3$ days. At 10%, once the longest delay has passed, execution stops until the objectors have withdrawn ([mechanism](https://github.com/lidofinance/dual-governance/blob/main/docs/mechanism.md)). An attacker who buys every LDO vote still can't rush out stETH holders. It suits a protocol whose users can be counted by what they hold, and fits a plain treasury DAO less well.

OpenZeppelin warns about the other side: giving anyone besides the Governor the power to cancel "is risky", since they could block every approved proposal, including one to remove them ([guide](https://docs.openzeppelin.com/contracts/governance)).

### A Defender's Checklist

**When designing:**

1. Write down everything a passed proposal can reach, including proxies, approvals, and rights inherited from the chain underneath. That is $V_{\text{reach}}$.
2. Compare it with the cost of meeting quorum at *today's* price and liquidity. Repeat this whenever the token falls sharply.
3. Count votes at a past block, with a voting delay long enough for holders to notice and register. Without the delay, the snapshot locks the defenders out too, as at Term.
4. Put a timelock on every path, emergency paths included, and make shortening it wait out the current delay.
5. Name who can cancel, by address. Limit them to cancelling, and set an end date.
6. Extend voting when quorum arrives late.
7. Keep the largest powers (minting, upgrades, the whole treasury) behind a second approval or a spending cap.

**When watching** ([[Onchain Threat Monitoring and Shared Blocklists]] covers the tooling; signals are from [Hypernative](https://www.hypernative.io/insights/blog/governance-attacks-explained)):

| Stage | Signal |
|---|---|
| Before a proposal | A wallet goes from nothing to near quorum; a new account funded through a mixer buys the token; staking or wrapping in a dormant vault |
| Proposal filed | Admin calls in the payload, an empty or copied description, a target with no code or no history, no forum discussion, filing at a weekend |
| Voting | One address supplies most of the support; large votes near the close |
| Queued | Code at the target has changed; the clock is running and nobody has acknowledged the alert |

**If you only hold a deposit:** find out who can cancel and how long the delay is compared with your withdrawal time, and revoke approvals to protocols you no longer use.

## ***Where It Is Now***

---

*As of December 25, 2026. Attacks by vote have become routine against small and fading protocols, and larger DAOs are answering by moving power from token holders to councils. Compound shows how far that can go, and why it is contested.*

**The year's cases:**

| Date (2026) | Target | How | Result |
|---|---|---|---|
| Mar 24 to 26 | Moonwell (Moonriver) | About \$1,808 of tokens reached quorum | Cancelled; nothing lost ([forum](https://forum.moonwell.fi/t/governance-notice-unverified-proposal-on-moonriver-mip-r39/2143)) |
| Jun 9 | "Token of Power" (TOP) DAO | Bought just over half of a tiny supply; no timelock | \$1.59 million ([Blockaid](https://blockaid.io/blog/governance-takeovers-how-22m-was-drained-and-how-to-stop-them)) |
| Jul 6 | BonkDAO (Solana) | Bought a 1% quorum; zero execution delay | About \$20 million |
| Jul 15 | BarnBridge | About \$600 in a dormant DAO | About \$776,600 from about 50 users |
| Aug 23 | Term Finance | Opt-in electorate was empty | About \$8.5 million; vaults closed for good ([CoinDesk](https://www.coindesk.com/markets/2026/08/24/ethereum-lending-app-term-finance-loses-usd8-5-million-after-attacker-buys-voting-power)) |
| Sep 14 to 20 | 1inch | False claim that a vote had passed | Fended off |
| Sep 22 | Neutron, Astroport, Drop | Late stake; chain governance over all contracts | About \$6.24 million withdrawn, about 64% secured |
| Dec 1 | Unlock DAO (Base) | Months of proposals, then a late vote; no canceller | Treasury drained; company winding down |
| Dec 12 to 18 | SafeDAO, Safenet | Eight suspected false claims | No theft reported; five still open on Dec 18 |

Blockaid counted seven takeovers worth about \$22 million between June 9 and August 6 alone. Totals for the year vary with what is counted, and I found no authoritative one.

**Unlock shows attrition.** In September its holders voted down waves of hostile proposals, sometimes with more than 39 million votes against. The one that passed in November met 8.25 million against and 12.79 million for. The defenders had the votes and couldn't keep turning them out. In the team's words: "The capacity to defend a DAO is not the same as its ability to mobilize that capacity when it matters most" ([Unlock](https://paragraph.com/@unlockprotocol/beyond-the-dao-governance-responsibility-and-the-legacy-of)). An attacker has to win once.

**ENS renewed its veto, after a fight.** ENS's council, created in 2024, could only cancel, and its power was built to expire after two years, on July 24, 2026 ([EP 5.10](https://docs.ens.domains/dao/proposals/5.10/)). In late June co-founder Nick Johnson voted about 3.26 million ENS against renewal, roughly half of all delegated tokens, objecting that members had said they would veto proposals they disagreed with ([The Block](https://www.theblock.co/news/ecosystems/2026-06-30-ens-co-founder-nick-johnson-blocks-security-council-renewal-with-80-of-votes-406767)). A new council followed in July: eight elected members, five needed to act, a written mandate, a way to remove members ([election proposal](https://docs.ens.domains/dao/proposals/6.50/)), and an end date of July 16, 2028. Disliking a policy isn't grounds for a veto ([crypto.news](https://crypto.news/ens-dao-activates-two-year-veto-council-after-20m-bonkdao-attack/)). Johnson is one of the eight.

**Compound ran the whole argument in one year.** The sequence, with attributions as the sources make them:

1. The guardian created in 2024 was renewed in February 2026, until 2030, by 1.59 million votes to 50,000. Among its grounds for cancelling are that one entity controls a vote, or that more than 400,000 COMP oppose a passing proposal ([Foundation's record](https://www.comp.xyz/t/recent-governance-activity-in-context-the-record-since-2024/8120); [guardian](https://www.comp.xyz/t/proposal-guardian-cancellation-of-proposal-619/8221)).
2. From September, a position of about 1.77 million COMP began deciding votes, including the defeat of a security patch, 627,000 to 1.77 million. The Compound Foundation links it to Humpy, and describes that as inference from on-chain evidence.
3. The guardian cancelled Proposals 612 and 613 on October 7, and 618 on October 22 before voting on it had opened.
4. Proposal 619 would have ended the guardian's veto. It passed 1,908,209 to 1,092,085, with all but 68 of the votes in favour from two linked addresses. **The guardian cancelled it on October 31.**
5. Critics replied that 618 contained nothing malicious, that a small committee had overruled a completed vote, and that there is no appeal ([DAO Times](https://daotimes.com/compound-multisig-cancels-vote-to-end-its-own-veto-power/)).
6. In November a working group limited off-chain votes to a list of 24 addresses holding about 1.3 million COMP, leaving out the disputed position. The sentiment vote on it drew 1.2 million for and 1.9 million against, nearly all of the latter from one address ([forum](https://www.comp.xyz/t/snapshot-governance-updated-voting-framework/8265)).
7. In December, Proposal 629 moved control of the main timelock from the token vote to a committee, which acts on those off-chain votes and which the guardian can cancel ([The Defiant](https://thedefiant.io/news/defi/compound-tmc-proposes-taking-over-execution-of-dao-decisions); [proposal](https://www.comp.xyz/t/interim-risk-and-execution-framework/8333)). A Foundation post says it passed ([forum](https://www.comp.xyz/t/compound-v3-upgrades-service-patch-2-and-partial-liquidations/8353)). I couldn't find the final count, or confirmation that the handover has executed.

Both readings fit the facts. One is that a DAO defended itself against a single buyer. The other is that a DAO decided that token votes should stop deciding, once someone it distrusted held the most tokens.

## ***Trade-offs & Open Problems***

---

*Every defence moves power to someone. The open questions are how to make a majority expensive without shutting out honest minorities, and how to check a guardian without giving the attacker the same tool.*

| Defence | Stops | Costs |
|---|---|---|
| Past-block snapshot | Flash loans | Nothing much; votes can still be sold afterwards |
| Higher quorum | Cheap majorities | Honest proposals fail when turnout is low |
| Higher proposal threshold | Spam, drive-by attempts | Only large holders can propose |
| Longer timelock | Surprise | Slow fixes for real bugs, as in [[Upgradeable Contracts and Admin Keys#Timelocks and the Exit Inequality\|Compound's 2021 case]] |
| Late-vote extension | Some sniping | Longer votes; misses late flips after quorum |
| Secret ballots | Bribes that need proof; bandwagons | More machinery; delegates can't be held to account |
| Guardian | Anything it notices | A small group can block everything |
| Voter list | Hostile buyers | It is no longer an open token vote |

- **Low turnout pulls both ways.** Raise quorum and nothing passes. Lower it and anything does. Delegation helps by concentrating attention, and concentrates power as well: in 39 of 48 DAOs the ten largest hold more than half the votes ([Pahari et al., Apr 2026](https://arxiv.org/pdf/2604.25959)). ENS's episode shows one delegate being both the strongest protection against a raid and able to switch off another one.
- **"One entity" can't be proved on chain.** Compound's guardian relies on linking addresses. Splitting a position over many wallets is free, which is also why giving small holders extra weight, as quadratic voting does, invites Sybil attacks. The Voting-Bloc Entropy paper measures decentralization by grouping voters whose interests move together, and finds quadratic voting can make a DAO *more* centralized once identities can be split ([USENIX Security 2025](https://www.usenix.org/system/files/usenixsecurity25-fabrega-entropy.pdf)). See [[Proof of Personhood and Sybil-Resistant Rate Limiting]] (planned).
- **Attack or takeover?** Buying shares to change a company's direction is ordinary business. The clean cases, such as a disguised transfer to the proposer, are easy to call. Compound's 2024 vote was public, argued over, and won. No setting in a contract can tell the two apart, which is why the hard cases end up with people.
- **Who guards when nobody is paid to?** Several losses followed wind-downs. I found no standard way to retire a DAO safely, for example by automatically cutting its powers when participation or token value falls below a floor.
- **Voters bear little of the cost.** Buterin suggested destroying the tokens that voted for a ruinous proposal in a fork. No large DAO that I found does this. [[Subjective Slashing and Dispute Resolution]] covers the wider problem of punishing faults that leave no proof.
- **The data is partial.** The two 48-DAO studies picked Ethereum DAOs by treasury size in May 2024, so the small, dormant ones attacked in 2026 are exactly what they miss. Settings may have changed since. Several 2026 figures here come from security vendors and news reports, not from the teams.

## ***Resources***

---

*Research first, then the documentation for the standard contracts, then incident reports, with those written by the affected teams marked.*

- [Feichtinger, Fritsch, Heimbach, Vonlanthen, Wattenhofer, SoK: Attacks on DAOs](https://drops.dagstuhl.de/storage/00lipics/lipics-vol316-aft2024/LIPIcs.AFT.2024.28/LIPIcs.AFT.2024.28.pdf) (AFT 2024; [arXiv](https://arxiv.org/abs/2406.15071)): the taxonomy and 28 incidents
- [Pahari et al., On Exercising Governance Power in Decentralized Autonomous Organizations](https://arxiv.org/html/2607.26204v1) (Jul 2026) and [On the Centralization of Governance Power](https://arxiv.org/pdf/2604.25959) (Apr 2026): vetoes, sniping and who holds votes in 48 DAOs
- [Fábrega et al., Voting-Bloc Entropy](https://www.usenix.org/system/files/usenixsecurity25-fabrega-entropy.pdf) (USENIX Security 2025)
- [On-Chain Vote Buying and the Rise of Dark DAOs](https://hackingdistributed.com/2018/07/02/on-chain-vote-buying) (Jul 2018) and Buterin's [Moving beyond coin voting governance](https://knowledge.haruko.io/applications-how/governance/moving-beyond-coin-voting-governance) (2021, read in a republished copy)
- OpenZeppelin: [governance guide](https://docs.openzeppelin.com/contracts/governance) and [API](https://docs.openzeppelin.com/contracts/api/governance), including `GovernorPreventLateQuorum` and `GovernorProposalGuardian`; [Compound governance docs](https://docs.compound.xyz/v2/governance/); [Lido's Dual Governance mechanism](https://github.com/lidofinance/dual-governance/blob/main/docs/mechanism.md)
- Beanstalk: [Immunefi](https://medium.com/immunefi/hack-analysis-beanstalk-governance-attack-april-2022-f42788fc821e), [CertiK](https://www.certik.com/blog/revisiting-beanstalk-farms-exploit). Tornado Cash: [Coinbase](https://www.coinbase.com/blog/exploiting-governance-with-metamorphic-proposals)
- 2026 overviews: [Hypernative, the four steps](https://www.hypernative.io/insights/blog/governance-attacks-explained) and [Blockaid, governance takeovers](https://blockaid.io/blog/governance-takeovers-how-22m-was-drained-and-how-to-stop-them) (both sell monitoring)
- By the teams involved: [Unlock](https://paragraph.com/@unlockprotocol/beyond-the-dao-governance-responsibility-and-the-legacy-of), [Cosmos Hub on Neutron](https://forum.cosmos.network/t/neutron-governance-attack-cosmos-hub-response-and-recovery-update/17369), [Compound Foundation's record](https://www.comp.xyz/t/recent-governance-activity-in-context-the-record-since-2024/8120), [Compound's guardian on Proposal 619](https://www.comp.xyz/t/proposal-guardian-cancellation-of-proposal-619/8221), [Moonwell](https://forum.moonwell.fi/t/governance-notice-unverified-proposal-on-moonriver-mip-r39/2143), [1inch's defence plan](https://gov.1inch.network/t/1ip-xx-fund-the-governance-defense-safe-with-2-5-eth-to-formalize-and-automate-reality-module-defense/1006)
- Term Finance: [Defimon](https://defimon.xyz/blog/term-finance-hack-august-2026) (most detailed), [BlockSec](https://blocksec.com/blog/web3-security-term-finance-mayachain-exploits). BonkDAO: [QuillAudits](https://www.quillaudits.com/blog/hack-analysis/bonk-dao-governance-takeover-exploit), [Rekt](https://rekt.news/bonkdao-rekt)

## ***Related Notes***

---

*What a vote can change, how other systems use quorums safely, and the tools that watch for trouble.*

- [[Upgradeable Contracts and Admin Keys]] — what a passed vote usually controls, timelocks, and the metamorphic trick in detail.
- [[Optimistic Oracles and Challenge Windows]] — the "true unless disputed" pattern behind oSnap and SafeSnap.
- [[Weighted and Dynamic Quorums]], [[Paxos]] and [[Byzantine Fault Tolerance]] — quorums that prove something, because membership and faults are bounded.
- [[Reconfiguration]] — changing the rules of a group using those same rules.
- [[Proof-of-Stake Consensus]] — votes for sale, with slashing attached.
- [[Accountability and BFT Forensics]] — what it takes to prove misbehaviour, which a legal vote doesn't leave.
- [[Restaking and Shared Security]] — veto committees and the cost-of-corruption argument in another setting.
- [[Liquid Staking and Stake Concentration]] — what a captured vote over a fifth of all stake would reach, and why stakers can't leave quickly.
- [[Incentive Attacks on Ethereum Consensus]] — attacks that follow the rules and still pay.
- [[Approval and Permit Phishing]] — why old approvals raise what a takeover is worth.
- [[Stablecoin Freezes and Issuer Blacklists]] — what issuers can do after the money moves.
- [[Onchain Threat Monitoring and Shared Blocklists]] and [[Transaction Simulation for Wallet Security]] — watching and previewing.
- [[MVCC and Version Garbage Collection]] — reading at a past version, the idea behind vote snapshots.
- [[Bribery and Commitment Attacks on Consensus]] — the same trade over blocks instead of treasuries: P + ε, bribery contracts and why slashing sets the price.
- [[Subjective Slashing and Dispute Resolution]] — veto windows, juries and token forks for judging what no contract can prove.
- [[Prediction Market Resolution]] — token votes deciding payouts, with a council screening what reaches them.
- Planned: [[Cross-Chain Bridge Security]], [[Proof of Personhood and Sybil-Resistant Rate Limiting]].
