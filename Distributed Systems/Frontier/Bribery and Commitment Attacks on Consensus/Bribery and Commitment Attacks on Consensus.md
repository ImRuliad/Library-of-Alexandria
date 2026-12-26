---
aliases:
  - P + Epsilon Attack
  - Commitment Attacks
  - DAG Votes
  - PayToAttest
  - Bribing Attacks on Consensus
tags:
  - distributed-systems
  - frontier
  - consensus
  - blockchain
  - ethereum
  - proof-of-stake
  - incentives
  - game-theory
  - bribery
status: complete
sources:
  - https://blog.ethereum.org/2015/01/28/p-epsilon-attack
  - https://blog.ethereum.org/2016/12/07/history-casper-chapter-2
  - https://bitcointalk.org/index.php?topic=312668.0
  - https://link.springer.com/doi/10.1007/978-3-662-53357-4_2
  - https://www.cs.umd.edu/~jkatz/papers/whale-txs.pdf
  - https://eprint.iacr.org/2018/581
  - https://www.benthamsgaze.org/2018/01/23/smart-contracts-and-bribes/
  - https://eprint.iacr.org/2019/775/20190703:145535
  - https://eprint.iacr.org/2020/1614
  - https://ethresear.ch/t/schelling-coin-bribery-bidding-wars/7484
  - https://arxiv.org/html/2310.01546v1
  - https://arxiv.org/html/2402.06352v2
  - https://arxiv.org/html/2405.09173v2
  - https://arxiv.org/pdf/2407.19479
  - https://arxiv.org/pdf/2407.19479v1
  - https://arxiv.org/html/2509.17185v2
  - https://ethresear.ch/t/trustless-consensus-manipulation-through-bribing-contracts/23090
  - https://fc26.ifca.ai/program.html
  - https://arxiv.org/pdf/2609.30509
  - https://arxiv.org/html/2602.10892v5
  - https://arxiv.org/pdf/2607.22040
  - https://eprint.iacr.org/2025/1582
  - https://arxiv.org/html/2305.04373v2
  - https://ethereum.github.io/consensus-specs/specs/altair/beacon-chain/
  - https://eips.ethereum.org/EIPS/eip-7732
  - https://github.com/ethereum/consensus-specs/pull/5896
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Byzantine, Altruistic, Rational|Byzantine, Altruistic, Rational]]
    - [[#The Floor Price of a Vote|The Floor Price of a Vote]]
    - [[#Why a Promise Needs a Contract|Why a Promise Needs a Contract]]
    - [[#Four Ways to Structure the Deal|Four Ways to Structure the Deal]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#P Plus Epsilon: Paying Only When You Fail|P Plus Epsilon: Paying Only When You Fail]]
    - [[#Why Many Small Voters Can Be Cheaper|Why Many Small Voters Can Be Cheaper]]
    - [[#The Commitment Attack on Head Votes|The Commitment Attack on Head Votes]]
    - [[#Stronger and Longer Versions|Stronger and Longer Versions]]
    - [[#Buying Votes Through a Contract|Buying Votes Through a Contract]]
    - [[#Buying Exits and Randomness|Buying Exits and Randomness]]
    - [[#A Price List for Ethereum|A Price List for Ethereum]]
    - [[#DAG Votes: Taking the Decision Away From One Proposer|DAG Votes: Taking the Decision Away From One Proposer]]
    - [[#Other Defences|Other Defences]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Consensus proofs count honest nodes. Bribery asks what happens when most nodes are neither honest nor malicious, only paid. The answer depends almost entirely on one thing: whether the vote being bought can be punished afterwards.*

- **Paying can be free.** In the *P + ε attack*, the briber promises a bonus only to voters who deviate *and lose*. Deviating then beats honesty whatever the others do, so everyone deviates, the attack succeeds, and nothing is owed ([Buterin, Jan 2015](https://blog.ethereum.org/2015/01/28/p-epsilon-attack)).
- **Threatening can be free too.** In a *commitment attack*, the next Ethereum proposer announces that it will leave out any vote that supports the current block. Head votes only pay if that proposer includes them, so a rational voter has nothing to gain by refusing ([Sarenche et al.](https://arxiv.org/pdf/2407.19479)).
- **Contracts removed the trust problem.** Since the Pectra upgrade in May 2025, an Ethereum contract can check a validator's signature cheaply. A 2025 paper built working bribery contracts and put the bribe for a short reorg at under 0.09 ETH ([Soóki-Tóth et al.](https://arxiv.org/html/2509.17185v2)).
- **Slashing sets the real price.** By my calculation, all the head votes in one Ethereum slot are worth about 0.09 ETH, while finalizing two conflicting blocks burns at least 14 million ETH. The gap is about 160 million to one.
- **The proposed fix** is *DAG votes*: let the next slot's whole committee, not one proposer, decide which votes were on time.
- **Where it is now (Dec 26, 2026).** I found no public report of a consensus bribery contract being used on mainnet, and no Ethereum proposal (EIP) for DAG votes. The attacks rest on models and prototypes, and so do most of the defences.

## ***The Problem***

---

*A Byzantine fault proof says "safe if fewer than a third are faulty". It says nothing about how much it costs to make a third faulty. If validators follow the money, that cost is the security level.*

[[Byzantine Fault Tolerance]] assumes a fixed set of bad nodes and asks whether the rest can agree. That fits a cluster owned by one company. In an open network the nodes are businesses run by strangers, and they may accept a better offer. Joseph Bonneau made the point for Bitcoin: an attacker doesn't have to *buy* a majority of the mining hardware, it can *rent* one for an hour, and because it holds control only briefly it doesn't care about the coin's long-term value ([Bonneau, 2016](https://link.springer.com/doi/10.1007/978-3-662-53357-4_2)).

Two features of blockchains make this worse than bribery elsewhere:

- **Votes are signed and public.** A voter can prove what it did, so a buyer can check delivery before paying. Secret ballots exist largely to prevent exactly that. [[Vote Buying and Coercion Resistance]] (planned) covers elections and governance; this note is about votes that decide *which block is next*.
- **The chain can enforce the deal.** A smart contract holds the money, checks the signature and pays. Neither side has to trust the other, or even know who it is.

This sits next to three attack families covered elsewhere. [[Proposer Boost and Reorg Attacks]] uses an attacker's own stake and timing to change the head. [[Incentive Attacks on Ethereum Consensus]] uses withholding to make honest votes lose money. [[DAO Governance Attacks]] buys votes over a treasury. Here the attacker needs little stake of its own, because it changes what *other people's* stake wants to do.

## ***Foundations***

---

*Four ideas carry the rest: a third kind of node, the minimum price of its vote, what makes a promise believable, and how the payment rule changes the game.*

### Byzantine, Altruistic, Rational

Most papers here use the **BAR** model, which splits nodes into three kinds ([Soóki-Tóth et al.](https://arxiv.org/html/2509.17185v2)):

| Kind | What it does | How you defend against it |
|---|---|---|
| **Byzantine** | Anything, even at a loss | Quorum sizes |
| **Altruistic** | Follows the protocol, whatever it is offered | Nothing needed |
| **Rational** | Whatever pays most | Rewards and penalties |

Classic proofs have only the first two. The rest of this note is about how large the third group is and what it takes to move it.

Two terms from game theory help. A **Nash equilibrium** is a situation where nobody gains by changing their own choice while the others keep theirs. A choice is **dominant** if it is best *whatever* the others do. Honest voting is usually an equilibrium: if everyone else votes for block A, you should too. It is rarely dominant, and that is the opening.

### The Floor Price of a Vote

A purely rational voter accepts a bribe when it beats what the voter gives up:

$$
b \;>\; \underbrace{\Delta r}_{\text{rewards lost}} + \underbrace{S}_{\text{stake slashed}} + \underbrace{p \cdot V}_{\text{chance of being decisive} \,\times\, \text{own loss if the attack works}}
$$

**In plain English:** you compensate the voter for lost pay, for any fine, and for the damage the attack does to its own holdings, but only in proportion to how likely its single vote is to matter.

**Worked example.** At 43 million ETH staked, a 32 ETH validator earns about 2,160 gwei (0.00000216 ETH) for a correct head vote (my calculation from the [Altair spec](https://ethereum.github.io/consensus-specs/specs/altair/beacon-chain/); [[Validator Reward Design and Anti-Correlation Penalties#Where the 64 Parts Go|reward split]]). A wrong head vote isn't penalized or slashable, so $S = 0$. One voter among tens of thousands is almost never decisive, so $p \approx 0$. The floor price of that vote is 2,160 gwei. Voting for two conflicting checkpoints is slashable, so there $S$ can be the full 32 ETH.

This is a floor, not a market price. Real operators also weigh reputation, contracts with clients and the law, and none of that is in the formula.

### Why a Promise Needs a Contract

A threat works only if the other side believes it. Suppose a proposer says "vote my way or I'll leave your vote out". When the time comes, leaving votes out costs the proposer its own inclusion rewards. A rational voter expects it to give in, so the threat is empty.

A **credible commitment** fixes this by making it more expensive to back down than to follow through. Sarenche and co-authors note that posting collateral in a public contract that burns it if the proposer breaks its word is enough, as long as the collateral exceeds the inclusion reward at stake, which they put at about 0.045 ETH a block. Stake already restaked elsewhere could serve as that collateral ([paper](https://arxiv.org/pdf/2407.19479); [[Restaking and Shared Security]]).

Committing first and visibly is known as a **Stackelberg** move. Landis and Schwartzbach study which games survive once any player can do this. They find that checking it is computationally hard in general, and that two escrow designs with the same purpose can differ completely, one exploitable and one safe ([arXiv 2305.04373](https://arxiv.org/html/2305.04373v2)). So a protocol proven stable on its own can stop being stable once its players also have smart contracts.

### Four Ways to Structure the Deal

*When* the money is paid matters more than how much:

| The deal | Is honest voting still an equilibrium? | Bill if the attack works |
|---|---|---|
| **Guided:** paid for deviating, whatever the outcome | No | The full bribe |
| **Effective:** paid only if the attack succeeds | Yes, if no single party is big enough to matter alone | The full bribe |
| **P + ε:** paid only if the attack *fails* | No, deviating is dominant | Zero |
| **Threat:** no payment, votes for the wrong side are ignored | Yes, but only because voters are indifferent | Zero |

The first two names and results are from Karakostas, Kiayias and Zacharias ([arXiv 2402.06352](https://arxiv.org/html/2402.06352v2)). The other two are worked through below.

## ***How We Got Here***

---

*The idea is as old as Bitcoin forum threads. What changed is enforcement: each decade's version needed less trust between the briber and the bribed.*

```mermaid
timeline
    title Bribery and commitment attacks
    2013 : Feather-forks, a miner's threat with under 50% (Miller, Oct)
    2015 : P + epsilon attack (Buterin, from Miller, Jan)
    2016 : Why buy when you can rent (Bonneau)
    2017 : Whale transactions as in-band bribes (Liao, Katz)
    2018 : Smart contracts for bribing miners (McCorry et al.)
    2019 : Cross-chain bribes that refund on failure (Judmayer et al.)
    2023 : Decentralization cheapens majority attacks (Newman)
    2024 : Counterincentives analysed (Karakostas et al., Feb)
         : Commitment attacks on Ethereum, DAG votes (Jul)
    2025 : Pectra makes signature checks cheap (May)
         : PayToAttest, PayToExit, PayToBias (Sep)
    2026 : Bribery contracts paper at Financial Cryptography (Mar)
         : Too Late to Slash (Sep)
```

- **October 2013: the threat.** Andrew Miller describes a *feather-fork*. A miner with a share $\alpha$ of the hash power announces that it won't build on recent blocks containing a transaction it dislikes, and gives up after a couple of blocks. With $\alpha = 20\%$ it orphans the offending block only 4% of the time ($\alpha^2$). That small risk still gives every other miner a reason to leave out a transaction with a small fee ([Bitcoin Forum](https://bitcointalk.org/index.php?topic=312668.0)). This is the ancestor of the commitment attack.
- **January 2015: the free bribe.** Buterin publishes P + ε, crediting Miller. He argues that proof of work has "virtually no cryptoeconomic security margin", because miners lose only a few block rewards by helping an attack ([post](https://blog.ethereum.org/2015/01/28/p-epsilon-attack)).
- **2015 to 2016: why Ethereum chose deposits.** The bribing attacker was the Casper team's first model of economic security. They found that proof of stake without deposits "could be trivially defeated with small bribes", which led to slashing ([Casper history, ch. 2](https://blog.ethereum.org/2016/12/07/history-casper-chapter-2)).
- **2017 to 2019: tools for proof of work.** Liao and Katz pay miners through oversized transaction fees on the attacker's fork ([PDF](https://www.cs.umd.edu/~jkatz/papers/whale-txs.pdf)). McCorry, Hicks and Meiklejohn write three contracts that pay miners to censor, to rewrite history, or to harm a rival coin ([ePrint 2018/581](https://eprint.iacr.org/2018/581)). Judmayer and co-authors run the contract on a *different* chain and also repay collaborators when the attack fails, claiming costs 85% to 95% below comparable schemes ([ePrint 2019/775](https://eprint.iacr.org/2019/775/20190703:145535)).
- **2024 to 2026: proof of stake.** The work below. The bribery contracts paper appeared at Financial Cryptography in March 2026 ([program](https://fc26.ifca.ai/program.html)).

## ***How It Works***

---

*First the two free attacks, payment on failure and threat. Then the version that pays through contracts, a price list, and what the defences change.*

### P Plus Epsilon: Paying Only When You Fail

Take a vote where everyone who sides with the majority earns $P$ and everyone else earns nothing. Honest voters pick 0. The attacker credibly promises: *if you vote 1 and 1 loses, I pay you $P + \varepsilon$* ([Buterin](https://blog.ethereum.org/2015/01/28/p-epsilon-attack)).

| | You vote 0 | You vote 1 |
|---|---|---|
| Majority votes 0 | $P$ | $P + \varepsilon$ (from the attacker) |
| Majority votes 1 | 0 | $P$ (from the protocol) |

Each row favors voting 1, so your guess about the others no longer matters. If everyone reasons this way, 1 wins, the protocol itself pays the voters, and the attacker owes nothing.

**Worked example.** Ten voters each stand to earn 100. The attacker locks up $10 \times 101 = 1{,}010$ and promises 101 to any 1-voter if 0 wins. All ten vote 1 and collect 100 from the protocol. The attacker unlocks its 1,010 and has spent only the use of the money.

What can go wrong for the attacker:

- **It needs the capital.** The promise has to be fully funded to be believed.
- **Enough honest voters call the bluff.** If a majority stays honest whatever is offered, the attacker pays every bribed voter in full.
- **Someone bids against it.** A party who would lose from the attack can offer a counter-bribe, and the contest turns into who has more money ([Schelling coin bidding wars](https://ethresear.ch/t/schelling-coin-bribery-bidding-wars/7484)). Buterin also considers voters coordinating to split their votes and collect the bribe, but each one still gains by defecting to the attacker.

**Slashing removes the trick.** The bribe is free because success makes deviating *pay*. Suppose instead that deviating means signing two conflicting votes, and the evidence is valid on either fork. The voter then loses its deposit $D$ whether the attack succeeds or not:

| | Not slashable | Slashable |
|---|---|---|
| Attack fails, briber owes each voter | $P + \varepsilon$ | $P + D + \varepsilon$ |
| Attack succeeds, briber owes each voter | 0 | about $D$ |

The right-hand column is my extension of Buterin's table. It assumes the slashing is actually carried out, which [[#Other Defences|a 2026 paper disputes]].

### Why Many Small Voters Can Be Cheaper

More participants should mean more people to corrupt. Newman argues the reverse for proof of work ([arXiv 2310.01546](https://arxiv.org/html/2310.01546v1)). A miner that helps destroy the chain loses its future income, but it only counts that loss in proportion to the chance that *its own* choice decides the outcome. For a small miner that chance is close to zero. The damage is shared by everyone, so each one ignores most of it.

With block reward $R$, attack length $T$ blocks, future income worth $v$ blocks and a decisiveness of at most $f$, the total cost falls from

$$
(T + v)\,R \quad\longrightarrow\quad (T + f v)\,R
$$

**In plain English:** the attacker always repays the mining income lost during the attack, but the much larger loss of future income is discounted by how little each miner matters.

**Worked example.** One of his Bitcoin cases has $T = 2{,}500$, $v = 158{,}000$ and 40% of miners refusing any bribe. Compensating everyone in full would take 160,500 block rewards, about 1 million BTC at 6.25 BTC each (my arithmetic). Newman's scheme has an expected cost of about 1,942 block rewards, or 12,200 BTC (his printed formula gives 2,030, a small mismatch the paper doesn't explain). There is a catch: in a bad run the attacker could owe about 2.35 million BTC, and it has to be able to pay.

This does not carry over to finalized proof-of-stake blocks. Newman himself says that slashing brings short-range attacks back near the full price. For votes that *can't* be slashed, the logic applies unchanged, and it is one reason large pools behave differently from solo stakers below.

### The Commitment Attack on Head Votes

This is the result that makes the topic concrete for Ethereum ([Sarenche, Tas, Monnot, Schwarz-Schilling and Preneel](https://arxiv.org/pdf/2407.19479); first version July 2024, revised May 2025).

**The weak spot.** A head vote pays only if it is included in the very next slot. So one party, the next proposer, decides whether a whole committee gets that part of its reward.

**The setup.** An attacker is due to propose in slot $t+1$ and wants to replace the block $B_t$ with its own. Before slot $t$'s committee votes, it commits publicly: *I will not include any vote that doesn't name the parent, $B_{t-1}$.*

```mermaid
sequenceDiagram
    participant A as Proposer of slot t+1
    participant V as Committee of slot t
    participant H as Proposer of slot t
    A-->>V: Commitment: only votes for B(t-1) will be included
    H->>V: Publishes B(t) on time
    V->>V: Compare payoffs
    V->>A: Most vote for B(t-1)
    A->>V: Publishes its block on B(t-1), with proposer boost
    Note over A,V: B(t) is orphaned, compliant votes are paid
```

Let $r$ be the head-vote reward. Each voter's payoff ([Table 1](https://arxiv.org/pdf/2407.19479)):

| | You comply | You vote honestly |
|---|---|---|
| Attack succeeds | $r$, your vote matches the final chain | 0, wrong head |
| Attack fails | 0, wrong head | 0, your vote was left out |

Voting honestly never earns more, and sometimes earns less. The paper proves there is an equilibrium where the attack succeeds with a single adversarial proposer.

**Worked example.** Take a committee of 100. [[Proposer Boost and Reorg Attacks|Proposer boost]] is worth 40 votes. If 65 comply, only 35 vote for $B_t$. The attacker's block has no votes yet but gets the 40-point boost, so it wins 40 to 35. If at least 40 voters are honest regardless, the attack fails. So the attack needs more than 60% of the committee to be swayed, and the defence is a 40% block that nobody can move.

**What the attacker gains.** Using data from October 2023 to October 2024, the authors estimate that a successful reorg raises the attacker's block income from 0.1246 to 0.1977 ETH. That is 56% more, or about €170. A failed attempt costs it 0.0446 ETH in inclusion rewards.

**Why it isn't certain.** The honest outcome is also an equilibrium. If everyone expects the others to vote for $B_t$, complying earns nothing either. The voters are simply indifferent, and the attacker is betting on which way indifferent voters lean.

### Stronger and Longer Versions

The paper removes the weaknesses one by one:

| Version | What it adds | What it needs |
|---|---|---|
| **Simple** | Reorgs one block | One proposer slot |
| **Strong** | Also excludes offenders from a *later* block. A voter has a 1/32 chance of being on that later committee, so complying is worth at least $r/32$ even if the attack fails. Complying becomes strictly better | Two proposer slots |
| **Extended** | Reorgs a run of $p$ blocks. The proposers in between go along with it, publishing empty blocks | One proposer slot, but $2p \le 32$ so that it fits in an epoch |
| **Selfish-mining style** | Still works when large staking pools take part | More attacker slots than others' slots in the window |

**Pools complicate things.** A pool with many voters in every slot cares about the block it is being asked to orphan and about its votes in neighbouring slots. The simple and extended attacks still have a successful equilibrium as long as each pool's share of a committee is below the 40% boost. The largest pool, Lido, had 27.8% when the paper was written. [[Liquid Staking and Stake Concentration]] has current figures.

**Finality is not at risk directly.** The selfish-mining version can't break safety or liveness for good with less than a third of the stake. But the extended attack can be repeated, and long reorgs prevent new checkpoints from being finalized. No one gets slashed, because no one signs two conflicting messages.

### Buying Votes Through a Contract

Soóki-Tóth, Seres, Kara, Nagy, Pejó and Biczók object that in the commitment attack the voter still has to trust the briber. They build contracts in which nobody trusts anyone ([arXiv 2509.17185](https://arxiv.org/html/2509.17185v2)).

**PayToAttest** works in three steps: the briber deposits money and names the block it wants voted for, validators sign that vote, and the contract checks the combined signature and pays. Two protocol upgrades meant for other purposes made this cheap:

- **EIP-7549** made all committees in a slot sign the same message, so one check covers many voters.
- **EIP-2537** (Pectra, May 2025) gave contracts a built-in operation for Ethereum's validator signatures.

Posting an offer cost about \$2.18 in gas and claiming about \$1.52, at July 2025 prices.

**When it works.** The briber holds a share $\alpha$ of the stake. A share $\beta$ of everyone else is rational. The briber proposes two slots in a row after the honest block it wants to remove. It succeeds when

$$
\underbrace{2(1-\alpha)(1-\beta)}_{\text{honest votes, two slots}} \;\le\; \underbrace{0.4}_{\text{boost}} + \underbrace{\alpha + (1-\alpha)\beta}_{\text{own and bought votes, one slot}}
$$

**In plain English:** honest voters support their block for two slots, the attacker's fork collects votes for only one, and proposer boost makes up part of the difference.

**Worked example** (my calculation from that formula):

| Briber's own stake | Rational share needed among the rest |
|---|---|
| Near 0% | 53% |
| 5% | 51% |
| 30% | 33% |

So the money is trivial, and the real requirements are being drawn as proposer twice running and having about half the validators for sale.

**What the 0.09 ETH covers.** The authors say the total bribe is below 0.09 ETH (about \$334) for every successful combination. My formula puts a full committee's *head-vote* rewards at 0.081 ETH for the roughly 34 million ETH staked in that period, and its *complete* attestation rewards at 0.31 ETH. So the bound fits a bribe that covers only the head vote. That makes sense, because in a short fork the source and target votes stay correct and still pay, although the text describes matching the full reward.

### Buying Exits and Randomness

The same paper has two contracts that don't fork the chain at all:

- **PayToExit** pays validators to leave, which raises the briber's share of what remains. For an entity with 23.9% of stake to reach a third, the model needs about 318,000 validators to exit at 9.23 ETH each. That is about 2.9 million ETH in total (my multiplication), so it only pays for someone with a large outside motive. The paper prints the validator count as 123,611, which is smaller than the number of exits. The arithmetic matches 1,123,611, so a digit seems to be missing. It also names a loophole: a validator can take the money, leave and come back.
- **PayToBias** is an auction for the last few proposers of an epoch, who can each nudge Ethereum's randomness by publishing or skipping a block. The paper gives a working contract but no game-theoretic analysis. [[Verifiable Delay Functions and Randomness Beacons]] explains why those last slots matter.

### A Price List for Ethereum

Putting the pieces together shows what the protocol actually protects. These are floor prices at 43 million ETH staked, assuming every voter approached is purely rational and never decisive. They are my calculations from the [Altair reward rules](https://ethereum.github.io/consensus-specs/specs/altair/beacon-chain/), not market quotes:

| What is bought | Compensation needed | Slashable? |
|---|---|---|
| Every head vote in one slot | about 0.09 ETH | No |
| One slot's committee not voting at all | about 0.61 ETH | No |
| A third of all stake abstaining for one epoch, which blocks finality | at most about 6.5 ETH | No |
| A third of all stake signing conflicting checkpoints | at least 14.3 million ETH | Yes |

**How the first row is computed.** One slot's committee holds $43\text{M}/32 = 1.34$ million ETH. Each ETH earns a base reward of about 309 gwei per epoch, and the head vote is 14/64 of it, or 67.5 gwei. Multiplying gives 0.091 ETH.

The third row covers a single epoch. If finality stays blocked for more than four epochs, the [[Inactivity Leak Attacks and Partition Safety|inactivity leak]] starts draining absent validators and the price climbs quickly.

So Ethereum has two very different security levels. A transaction in the newest block is protected mostly by operators being honest, cautious or hard to coordinate. A finalized one is protected by a fine of at least 14 million ETH. This is the economic reason behind the usual advice to wait for finality ([[Proof-of-Stake Consensus]]), and it is a caveat to put beside [[Fast Confirmation Rules]], which assume honest voters.

### DAG Votes: Taking the Decision Away From One Proposer

Sarenche and co-authors attack the source of the leverage. The trouble isn't the size of the reward but that *one* proposer decides who gets it ([paper, Section 8](https://arxiv.org/pdf/2407.19479)).

1. Slot $t$'s committee votes as it does today.
2. Slot $t+1$'s committee members, along with their own votes, sign a list of the slot-$t$ votes they saw in time. Each such list is called an *evidence*.
3. A slot-$t$ vote counts as timely if **more than half** of slot $t+1$'s committee vouches for it, no matter which proposer includes the evidence or when.

The name comes from the shape this makes, a directed acyclic graph: votes point back to earlier votes, not only blocks to blocks.

**Worked example.** In a committee of 100, a voter ignores the threat and votes honestly. The next proposer leaves the vote out. But 80 members of the next committee saw it on time and say so. A later proposer includes that evidence, and the voter is paid. To make the threat real, the attacker would now have to control about 50 members of that committee instead of one proposer slot.

The paper proves that, in its idealized model, there is an equilibrium where the chain stays safe and live, provided more than half of each committee are solo voters and proposer boost is switched off. With boost the requirement rises to more than 70%. The added cost on mainnet is estimated at about 14 KB per block (14%), and between 0.4 and 1.4 seconds of extra computation depending on the role.

### Other Defences

| Defence | How it helps | Where it stops |
|---|---|---|
| **Slashing** | Turns a tiny floor price into the whole stake | Only covers provable contradictions, not late, missing or unhelpful votes |
| **Finality in one slot** | Shrinks the window in which cheap votes matter | See the disagreement below |
| **Bonus for staying honest** | Karakostas et al. find that a shared reward for not deviating, or slashing, restores honest play for bribes below a bound | "Everyone takes the bribe" can remain an equilibrium too, above all if the token's price drops |
| **Paying one defector a lot** | Raises the bribe per person with the group size | Needs an action that one honest party can take alone |
| **Whistleblowing** | A colluder can prove the conspiracy for a reward | Unconditional security is impossible against colluders who can punish each other by contract ([Kelkar et al., CCS 2025](https://eprint.iacr.org/2025/1582)) |

**One honest party is enough, if it is paid well.** Mouallem, Eyal, Breidenbach and Juels study nodes that should raise an alarm but may be paid to stay quiet. If each silent node is simply fined, the total bribe grows linearly with the number of nodes $n$. If a lone alerter instead collects the fines of everyone who stayed silent, each node has to be bribed as though it might win that whole pot, and the total grows with $n^2$, which they prove is the best possible ([arXiv 2602.10892](https://arxiv.org/html/2602.10892v5), accepted at CCS 2026).

**Worked example.** With 16 nodes and a fine of 1 ETH, simple fines make silence cost about 16 ETH. Under their simultaneous design a bribe pays off only if silence is worth more than $16 \times 15 = 240$ ETH. The result fits watchtowers and [[Optimistic Oracles and Challenge Windows|challenge windows]], where one voice is enough. It doesn't transfer directly to fork choice, which needs a majority. [[Verifier's Dilemma and Watcher Incentives]] looks at who watches in the first place.

**Does fast finality help?** The two main papers disagree on the surface. Soóki-Tóth et al. say single-slot finality would prevent PayToAttest reorgs. The first version of Sarenche et al. says the attack "can even become more destructive" with single-slot finality ([v1, Appendix J](https://arxiv.org/pdf/2407.19479v1)). As I read them they mean different things: once a block is final it can't be cheaply undone, but coerced voters can still keep the next blocks from being finalized. Fast finality turns a safety problem into a liveness one.

**Can the fine be dodged?** Budish, Lewis-Pye and Roughgarden show that with synchronous communication a proof-of-stake protocol can make attacks expensive *for the attacker alone* only while the attacker holds less than two thirds of the stake. Under partial synchrony the limit is one third ([arXiv 2405.09173](https://arxiv.org/html/2405.09173v2)). *Too Late to Slash* (September 2026) argues that a coalition large enough to finalize two blocks can also censor the slashing transactions until it has withdrawn. It uses no bribes at all, only a contract that activates once enough validators have signed up ([arXiv 2609.30509](https://arxiv.org/pdf/2609.30509); [[Accountability and BFT Forensics]]).

## ***Where It Is Now***

---

*As of December 26, 2026: strong theory, working prototype contracts, no public sign of use, and no protocol change aimed at this problem.*

- **No known use on mainnet.** I searched for reports of attestation bribery on Ethereum and found only the research above. That isn't proof of absence, because a private arrangement between a few large operators would leave little trace. Bonneau already remarked in 2016 that new assumptions are needed to explain why such attacks aren't seen.
- **DAG votes aren't on the roadmap.** I found no EIP and no specification for them. The authors say they contacted the Ethereum Foundation when they found the attacks, and two of the five authors work in its research team.
- **Glamsterdam leaves the lever in place.** The upgrade planned for January 26, 2027 keeps the reward weights and the next-slot rule for head votes ([[Validator Reward Design and Anti-Correlation Penalties#Where It Is Now|status]]). It also adds a 512-member payload committee whose votes decide whether a block's contents count as on time. The EIP says there is "no penalty" for members who vote both ways, and it doesn't discuss bribery ([EIP-7732](https://eips.ethereum.org/EIPS/eip-7732); [[Enshrined Proposer-Builder Separation]]). The first version of Sarenche et al. warned that their attack could be aimed at builders under this design.
- **Smaller committees are coming.** The draft decoupled design would hand head votes to about 512 sampled validators per slot ([[Decoupled Consensus and Heartbeat Committees]]). By the reasoning above, the bribe depends on the *reward paid per slot*, not on how many people share it, so fewer voters aren't automatically cheaper. The reward rules were merged into a development branch on November 30, 2026 ([#5896](https://github.com/ethereum/consensus-specs/pull/5896)), but I couldn't read the figures.
- **Inclusion committees have the same problem.** A July 2026 paper estimates that bribing all 16 members of a FOCIL inclusion-list committee to omit one ordinary transaction would cost at most €1.54 per slot, because members earn nothing for including it ([Spiesberger and Hartenstein](https://arxiv.org/pdf/2607.22040)). The paper expected FOCIL in 2026, but it was declined for the Hegotá upgrade in December ([[Fair Ordering#Where It Is Now|Fair Ordering]]).

## ***Trade-offs & Open Problems***

---

*Every model here depends on a number nobody has measured: the share of validators who would really take the money.*

- **How many are rational?** PayToAttest needs about half. The commitment attack needs more than 60% of a committee. Sarenche et al. point out that over 90% of validators already run third-party software to earn more from their blocks, which shows an appetite for profit. Choosing a better-paying block builder is legal and normal, though, and helping to orphan a rival's block is neither obviously. No one has run the experiment.
- **Many equilibria, no prediction.** Most of these theorems say "there is an equilibrium where the attack works", and the same papers list others where it doesn't. Which one people land on depends on communication and expectations. P + ε is the exception, since deviating is dominant there, but it needs funds locked up in advance.
- **Raising rewards is a weak fix.** Doubling the head reward doubles the bribe, from 0.09 to 0.18 ETH, and doubles that part of issuance for good. It also gives the next proposer a bigger stick, since the threat is to withhold that very reward. Changing *who decides* costs less than changing how much is paid.
- **More evidence, more load.** DAG votes add data to every block and work to every slot, at a time when post-quantum signatures are about to make votes much larger ([[Post-Quantum Signature Aggregation]]).
- **Transparency cuts both ways.** A public bribery contract can be seen, so honest validators, the community or a rival bidder can respond. Hidden offers avoid that. The authors of the bribery contracts list private bribes as future work.
- **Useful features are dual use.** Cheap signature checks were added for light clients, bridges and staking pools ([[Succinct Light Clients]]). Any feature that lets a contract verify what validators did also lets it pay them for doing it.
- **Models leave out the outside world.** Reputation, client contracts and prosecution all raise the price for large, identifiable operators. They do little for anonymous ones. That gives concentration an awkward advantage: a few known companies are easier to pressure legally, but also easier to call.

## ***Resources***

---

*Start with Buterin's 2015 post, which is short and has the core idea. Then read Sarenche et al. for Ethereum and Soóki-Tóth et al. for what the contracts look like.*

**The core ideas**
- [The P + ε Attack](https://blog.ethereum.org/2015/01/28/p-epsilon-attack), Vitalik Buterin, Jan 2015.
- [Feather-forks](https://bitcointalk.org/index.php?topic=312668.0), Andrew Miller, Oct 2013.
- [Why Buy When You Can Rent?](https://link.springer.com/doi/10.1007/978-3-662-53357-4_2), Joseph Bonneau, 2016 (abstract read).
- [The History of Casper, Chapter 2](https://blog.ethereum.org/2016/12/07/history-casper-chapter-2), Dec 2016.
- [Schelling coin bribery bidding wars](https://ethresear.ch/t/schelling-coin-bribery-bidding-wars/7484), enjeyw, Jun 2020.

**Ethereum**
- [Commitment Attacks on Ethereum's Reward Mechanism](https://arxiv.org/pdf/2407.19479), Sarenche et al., 2024 to 2025; [first version](https://arxiv.org/pdf/2407.19479v1), with the appendix on future protocol changes.
- [Bribers, Bribers on the Chain](https://arxiv.org/html/2509.17185v2), Soóki-Tóth et al., FC 2026; [forum summary](https://ethresear.ch/t/trustless-consensus-manipulation-through-bribing-contracts/23090).
- [Accountable Transaction Inclusion Lists](https://arxiv.org/pdf/2607.22040), Spiesberger and Hartenstein, Jul 2026.
- [Altair beacon chain spec](https://ethereum.github.io/consensus-specs/specs/altair/beacon-chain/) and [EIP-7732](https://eips.ethereum.org/EIPS/eip-7732).

**Theory and defences**
- [Blockchain Bribing Attacks and the Efficacy of Counterincentives](https://arxiv.org/html/2402.06352v2), Karakostas, Kiayias, Zacharias, 2024.
- [Decentralization Cheapens Corruptive Majority Attacks](https://arxiv.org/html/2310.01546v1), Stephen Newman, AFT 2023.
- [The Economic Limits of Permissionless Consensus](https://arxiv.org/html/2405.09173v2), Budish, Lewis-Pye, Roughgarden, 2024.
- [Resilient Alerting Protocols for Blockchains](https://arxiv.org/html/2602.10892v5), Mouallem et al., CCS 2026.
- [Too Late to Slash](https://arxiv.org/pdf/2609.30509), Chung and Liu-Zhang, Sep 2026.
- [Breaking Omertà](https://eprint.iacr.org/2025/1582), Kelkar et al., CCS 2025 (abstract read).
- [Which Games are Unaffected by Absolute Commitments?](https://arxiv.org/html/2305.04373v2), Landis and Schwartzbach, 2024.

**Proof of work**
- [Smart Contracts for Bribing Miners](https://eprint.iacr.org/2018/581), McCorry, Hicks, Meiklejohn, 2018; [blog version](https://www.benthamsgaze.org/2018/01/23/smart-contracts-and-bribes/).
- [Pay-To-Win](https://eprint.iacr.org/2019/775/20190703:145535), 2019, and [SoK: Algorithmic Incentive Manipulation](https://eprint.iacr.org/2020/1614), 2021, Judmayer et al. (abstracts read).
- [Whale transactions](https://www.cs.umd.edu/~jkatz/papers/whale-txs.pdf), Liao and Katz, 2017.

## ***Related Notes***

---

*The rewards being bribed, the attacks that use stake instead of money, and the designs that would change the price.*

- [[Validator Reward Design and Anti-Correlation Penalties]] — where the size of each vote's reward comes from.
- [[Proposer Boost and Reorg Attacks]] — reorgs with an attacker's own stake and timing.
- [[Incentive Attacks on Ethereum Consensus]] — making honest votes lose money by withholding.
- [[DAO Governance Attacks]] — the same trade, over treasuries instead of blocks.
- [[Vote Buying and Coercion Resistance]] (planned) — secret ballots and receipts.
- [[Proof-of-Stake Consensus]] — finality and slashing, the expensive end of the price list.
- [[Accountability and BFT Forensics]] — proving who misbehaved, and whether the fine can be collected.
- [[Reorg-Resilient Fork Choice]] and [[Fast Confirmation Rules]] — head-block guarantees that assume honest voters.
- [[Decoupled Consensus and Heartbeat Committees]] — smaller head-vote committees.
- [[Enshrined Proposer-Builder Separation]] — the payload committee and builder payments.
- [[Restaking and Shared Security]] — stake as collateral for outside promises.
- [[Subjective Slashing and Dispute Resolution#Drawn Juries|Subjective Slashing and Dispute Resolution]] — jury votes, the kind of vote P plus epsilon was first aimed at, and how appeals raise the price.
- [[Liquid Staking and Stake Concentration]] — how large the pools in these games are.
- [[Optimistic Oracles and Challenge Windows]] — bribing block proposers to run out a clock.
- [[Prediction Market Resolution]] — a live token vote whose stake is small next to the money it decides.
- [[Verifiable Delay Functions and Randomness Beacons]] — the randomness PayToBias sells.
- [[Inactivity Leak Attacks and Partition Safety]] — what makes long abstention expensive.
- [[Secret Leader Election]] and [[Validator Network Anonymity]] — hiding who to approach.
- [[Failure Models]] — where Byzantine and rational faults sit among the others.
- [[Verifier's Dilemma and Watcher Incentives]] — watchers who go quiet because looking doesn't pay, with no bribe needed.
- [[Peer Prediction and Truthful Reporting]] — paying reporters for honesty, and how large the payment must be once a lie earns money elsewhere.
- [[Rational Fault Tolerance]] — the designer's side: protocols built to stay safe when most nodes are for sale.
