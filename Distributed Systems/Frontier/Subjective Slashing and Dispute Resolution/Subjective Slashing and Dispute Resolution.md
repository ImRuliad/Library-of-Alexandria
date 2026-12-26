---
aliases:
  - Subjective Slashing
  - Intersubjective Faults
  - Intersubjective Slashing
  - Intersubjective Forking
  - Veto Committee
  - Slashing by Forking
  - Subjectivocracy
  - Token Forking
  - Kleros
  - Augur Fork
tags:
  - distributed-systems
  - frontier
  - slashing
  - cryptoeconomics
  - mechanism-design
  - dispute-resolution
  - oracles
  - blockchain
status: complete
sources:
  - https://docs.eigencloud.xyz/html/EIGEN_Token_Whitepaper-converted-xodo.html
  - https://docs.eigencloud.xyz/eigenlayer/developers/howto/build/slashing/slashing-veto-committee-design
  - https://docs.eigencloud.xyz/eigenlayer/concepts/slashing/slashing-concept
  - https://docs.eigencloud.xyz/eigenlayer/reference/safety-delays-reference
  - https://forum.eigenlayer.xyz/t/there-is-no-global-veto-committee-on-eigenlayer/14339
  - https://forum.eigenlayer.xyz/t/eigenyields-yield-avs-slashed-250m-on-march-29-2026-delegator-funds-redirected-to-vaults-via-redistributable-slashing/14799
  - https://www.eigenlabs.org/blog/eigencloud-technical-blog/
  - https://www.coindesk.com/de/tech/2024/05/01/the-protocol-eigenlayers-intersubjective-forking-is-objectively-not-done
  - https://docs.symbiotic.fi/core-modules/resolvers
  - https://docs.symbiotic.fi/integrate/networks/slashing
  - https://docs.symbiotic.fi/modules/vault/slashing
  - https://resources.symbiotic.fi/resolvers
  - https://deepwiki.com/symbioticfi/core/2.3.2-veto-slasher
  - https://blog.ethereum.org/2015/02/14/subjectivity-exploitability-tradeoff/
  - https://ar5iv.labs.arxiv.org/html/1501.01042
  - https://www.augur.net/blog/augur-cryptos-first-algorithmic-fork/
  - https://www.augur.net/blog/phase-2-the-fork-migration/
  - https://www.augur.net/blog/post-fork-announcements/
  - https://www.augur.net/blog/q2-2026-progress-report/
  - https://cryptobriefing.com/augur-rep-migration-deadline-coinbase/
  - https://support.kraken.com/ca/articles/augur-migration
  - https://thedefiant.io/news/defi/augur-reveals-augur-lituus-oracle-whitepaper
  - https://kleros.io/yellowpaper.pdf
  - https://docs.kleros.io/court/overview
  - https://docs.kleros.io/kleros-faq
  - https://blog.kleros.io/kleros-live-stream-14-october-2026-ai-jurors-on-prediction-market-disputes-a-permissionless-agentic-court-on-gnosis-and-william-at-4s/
  - https://cryptoslate.com/kleros-already-has-courts-for-ai-agents-and-now-wants-them-to-become-judges/
  - https://blogs.law.ox.ac.uk/oblb/blog-post/2026/09/guessing-really-not-judging-reply-eidenmuller-and-hochgurtel
  - https://arxiv.org/pdf/2610.20666
  - https://arxiv.org/html/2611.31866
  - https://realityeth.github.io/docs/html/whitepaper.html
  - https://github.com/RealityETH/subjectivocracy/
  - https://codex.thegraph.com/ecosystem-updates/governance/graph-improvement-proposals-gips/0009-arbitration-charter
  - https://thegraph.com/docs/en/graph-horizon/what-changes/
  - https://forum.thegraph.com/t/clarifying-the-arbitration-council-s-stance-on-dispute-rulings/6569
  - https://forum.thegraph.com/t/request-for-information-about-disputes-gdr-47/6810
  - https://forum.thegraph.com/t/request-for-information-about-disputes-gdr-46/6738
  - https://docs.lido.fi/staking-modules/csm/penalties
  - https://docs.lido.fi/run-on-lido/csm/troubleshooting/mev-stealing
  - https://docs.lido.fi/run-on-lido/cm-v2/penalties
  - https://research.lido.fi/t/community-staking-module-committee/8333?page=2
  - https://developers.polkadot.com/node-infrastructure/run-a-validator/staking-mechanics/offenses-and-slashes/
  - https://paritytech.github.io/polkadot/book/protocol-disputes.html
  - https://research.parity.io/Polkadot/security/slashing/amounts
  - https://kusama.polkassembly.io/referenda/459
  - https://forum.polkadot.network/t/staking-updates-nominators-no-longer-slashable-2-day-unbonding/18063
  - https://cointelegraph.com/news/steem-community-resists-takeover-hard-fork-launches-hive-network
  - https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/attack-and-defense/
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Kinds of Fault|Three Kinds of Fault]]
    - [[#Two Ways to Be Wrong|Two Ways to Be Wrong]]
    - [[#The Verdict Has to Beat the Exit|The Verdict Has to Beat the Exit]]
    - [[#Who Judges the Judges|Who Judges the Judges]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Committees That Can Say No|Committees That Can Say No]]
    - [[#Two Keys: a Reporter and a Settler|Two Keys: a Reporter and a Settler]]
    - [[#An Arbitrator With a Charter|An Arbitrator With a Charter]]
    - [[#Everyone Re-Executes, Then Votes|Everyone Re-Executes, Then Votes]]
    - [[#Drawn Juries|Drawn Juries]]
    - [[#Forking the Token|Forking the Token]]
    - [[#EIGEN: Forking Without Breaking DeFi|EIGEN: Forking Without Breaking DeFi]]
    - [[#The Designs Side by Side|The Designs Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Some faults are obvious to every person watching and impossible to prove to a contract: a wrong price, withheld data, stolen block rewards. Punishing them needs a judge, and every design in this note is a different answer to who the judge is, how long they get, and what happens when the judge is the one who cheats.*

- **The gap.** [[Accountability and BFT Forensics|Signed evidence]] lets a contract slash by itself. Everything else needs people, or software run by people, to say what happened. EigenLayer calls these **intersubjective faults**: ones "which can be attributed with broad agreement by all observant outside observers" ([EIGEN whitepaper](https://docs.eigencloud.xyz/html/EIGEN_Token_Whitepaper-converted-xodo.html)).
- **Five judges are in real use:** a committee that can veto, a reporter plus a separate settler, a named arbitrator with written rules, a vote by all validators after re-running the work, and a jury drawn at random by stake.
- **One judge of last resort:** fork the token. Each answer gets its own copy, and holders choose which copy is worth something. A dishonest majority wins its own fork and nothing else.
- **2026 gave the first full test.** Augur ran a fork from start to finish between April 8 and August 3. The true side won with 6,398,081 REP against 1,786. But only 58.2% of supply moved at all, on a question whose answer nobody seriously doubted ([Augur, Aug 5](https://www.augur.net/blog/post-fork-announcements/)).
- **Two clocks decide most designs.** The verdict has to arrive before the stake can leave, which rules out slow courts in a 7-day vault. And silence has to mean something: on Symbiotic it means *slash*, on Lido it means *release*.
- **As of December 26, 2026,** small, dull systems do nearly all the work (Lido's committee, The Graph's arbitrators). I found no public case of a restaking service using an outside court as its slashing judge, and no record of an EIGEN fork.

## ***The Problem***

---

*Slashing deters only if it fires on guilty operators and not on innocent ones. For most useful services, no contract can tell the two apart.*

A [[Proof-of-Stake Consensus|proof-of-stake]] chain can punish double voting because the crime is its own proof: two signatures that conflict. Anyone can hand both to a contract, and the contract needs no opinion.

Now take the services that [[Restaking and Shared Security|restaking]] was meant to secure:

| Service | The fault | What a contract can see |
|---|---|---|
| Price oracle | Reports 1 BTC = 1 USD | A signed number. Whether it is wrong depends on the outside world |
| Data availability | Refuses to hand over a blob | Nothing. Silence looks the same as a slow network |
| Staking pool operator | Keeps block rewards that belong to the pool | A payment to some address, with no sign of whose it should be |
| Indexer | Returns a wrong query result | A signed answer, but not the correct one |
| AI or off-chain compute | Runs a cheaper model than promised | A signed output |

The first row is the whitepaper's own example. Any person can see that the price is wrong, and no contract can.

There are three ways out. You can turn the fault into provable form, with [[Recursive Proof Aggregation|validity proofs]], bisection games or [[Data Availability Sampling|sampling]]. That is the best answer when it exists. You can leave the fault unpunished and rely on reputation. Or you can let somebody judge, which is the subject here.

Judging creates a new risk. A rule like "slash if the committee says so" turns the committee into a party that can take everyone's stake. The design problem is to give a judge enough power to punish the guilty, and not enough to rob the innocent.

## ***Foundations***

---

*Four ideas carry the topic: which faults people can agree on, the two ways a judge can be wrong, the race between the verdict and the withdrawal, and the regress of judging the judge.*

### Three Kinds of Fault

*Sort a fault by who can tell that it happened. That decides the strongest punishment available.*

The EIGEN whitepaper splits faults into three groups ([whitepaper](https://docs.eigencloud.xyz/html/EIGEN_Token_Whitepaper-converted-xodo.html)):

| Kind | Who can tell | Examples | Strongest tool |
|---|---|---|---|
| **Objective** | A contract, from mathematics and signatures | Double signing, an invalid state transition | Automatic slashing |
| **Intersubjective** | Any reasonable person who was watching | A price that is plainly wrong, long censorship, withheld data | A judge, with a fork behind it |
| **Not attributable** | Only the victim | Nodes that quietly pool their shares of a secret | None. Prevent it instead |

Two details matter in practice.

**"Watching" is part of the definition.** If a server refuses you a file today and serves it tomorrow, a person who arrives tomorrow cannot tell who is lying. The people judging had to be there, which is why data withholding is harder to judge than a wrong price that stays on record.

**The line is drawn by rules written beforehand.** The whitepaper separates a *setup phase*, which "requires consensus", from an *execution phase*, which "requires purely local information". In setup everyone agrees on the test. In execution each person runs that test alone and should get the same result as everyone else. When they don't, the paper calls it **intersubjective collapse**: observers split, and any verdict is just one side winning.

**Worked example** (from the whitepaper's oracle case). Operators are promised that they can only be slashed if their price is off by more than 1%. Between 1% and 5% they "may or may not" be. So an error of 0.8% is safe, an error of 40% is plainly a fault, and an error of 3% is left to people's judgment. The paper calls that middle band a buffer zone. A careful operator stays under 1% and never has to care how the judging goes, and two honest observers whose price feeds differ slightly aren't forced into opposite verdicts at a hard line.

### Two Ways to Be Wrong

*A judge can miss a guilty operator or punish an innocent one. Who receives the slashed money decides which mistake people will push for.*

This is my own simple model, to make the trade visible. Let $S$ be the slashable stake, $g$ what a cheat earns, $q$ the chance that a guilty operator is punished, and $f$ the chance that an innocent operator is punished once accused.

Cheating doesn't pay when:

$$
q \, S > g
$$

**In plain English:** a judge who catches only half of all cheats needs twice the stake to deter the same theft.

Now give the accuser a bond $b$, lost if the accusation fails, and a share $r$ of the slashed stake. A *false* accusation pays when:

$$
f \, r \, S > (1 - f)\, b \quad\Longleftrightarrow\quad f > \frac{b}{rS + b}
$$

**Worked example.** Stake is \$1M and the bond is \$10,000.

| What happens to slashed stake | Accuser's share $r$ | False accusations pay once the judge errs more than |
|---|---|---|
| Burned | 0 | Never |
| One tenth to the accuser | 0.1 | 9.1% of the time |
| All of it to the accuser | 1 | 1.0% of the time |

With full redistribution, a judge who is wrong once in a hundred cases is already a money machine for liars. The same arithmetic applies to a service that slashes its own operators and pays itself. This is why EigenLayer's docs say redistribution needs careful incentive design ([docs](https://docs.eigencloud.xyz/eigenlayer/developers/howto/build/slashing/slashing-veto-committee-design)), and why Augur burns 20% of the losing side's stake in an ordinary dispute ([Augur whitepaper](https://ar5iv.labs.arxiv.org/html/1501.01042)).

Burning isn't free either: the victim gets nothing back. Every design has to choose between compensating victims and keeping accusers honest.

### The Verdict Has to Beat the Exit

*Stake is only a deposit while it is locked. If the operator can withdraw before the judge has finished, the slash hits an empty account.*

Add up every step between the fault and the slash:

$$
T_{\text{detect}} + T_{\text{file}} + \sum_{i=0}^{m} T_{\text{round } i} + T_{\text{execute}} \;\le\; L
$$

$L$ is how long stake stays slashable after the fault, and $m$ is the number of appeals.

**In plain English:** every appeal makes the verdict more trustworthy and pushes it closer to the moment the money is gone.

The numbers on both sides come from different systems:

| Locks ($L$) | | Judges | |
|---|---|---|---|
| Symbiotic's docs example, one epoch | 7 days | Symbiotic veto window in the same example | 5 days |
| EigenLayer deallocation delay | about 14 days | [[Optimistic Oracles and Challenge Windows#The DVM Vote\|UMA vote]], no reruns | 2 to 3 days |
| Polkadot, before an approved slash applies | 27 days | A small on-chain court with 72-hour appeal windows (Accord), no appeal | about 4 days |
| The Graph's limit on old faults | two thawing periods | Augur's 2026 fork, first dispute to final split | 117 days |

Sources: [Symbiotic](https://docs.symbiotic.fi/integrate/networks/slashing), [EigenLayer](https://docs.eigencloud.xyz/eigenlayer/reference/safety-delays-reference), [Polkadot](https://developers.polkadot.com/node-infrastructure/run-a-validator/staking-mechanics/offenses-and-slashes/), [The Graph](https://codex.thegraph.com/ecosystem-updates/governance/graph-improvement-proposals-gips/0009-arbitration-charter), [Accord](https://arxiv.org/pdf/2610.20666), [Augur](https://www.augur.net/blog/post-fork-announcements/).

**Worked example.** Take the 7-day epoch with a 5-day veto window. Only 2 days are left for noticing the fault, filing the request and executing the slash, all three together. If the network uses UMA as its resolver, a vote that fails to reach agreement and rolls once takes 4 to 5 days, which just about fits. A second roll does not. And a fault noticed on day 3 can't be punished at all.

A fork is far slower than any of these locks. So a fork can only serve as a backstop if it can cancel stake wherever it has moved to, which is what forking the token itself does.

### Who Judges the Judges

*A committee can be bought, so add a vote to check it. A vote can be bought, so add a bigger vote. The regress ends either in people you simply trust or in a fork.*

In February 2015 Vitalik Buterin described the choice as a trade between two properties ([Ethereum blog](https://blog.ethereum.org/2015/02/14/subjectivity-exploitability-tradeoff/)):

- A mechanism is **exploitable** if "the protocol provides intrinsic opportunities for profitable attacks". Any vote that a contract obeys is like this at some size: buy the majority and you win.
- A mechanism is **subjective** if "external information is required to securely interact with them". You can't be robbed by the vote, but you have to know something the protocol can't tell you.

The far end of the second kind he called **subjectivocracy**. On disagreement, split into two forks, one for each decision. "All forks are allowed to exist; it's left up to the surrounding community to decide which forks they care about."

He didn't suggest running everything that way. His proposal was to use an ordinary vote for routine questions and keep the split as "a sort of fallback and incentivizer-of-last-resort". Every serious design since has that shape: a cheap judge on top, and a fork, or a group of trusted people, at the bottom.

```mermaid
flowchart TD
    A[Someone reports a fault] --> B{Can a contract check it?}
    B -->|yes| C[Slash automatically]
    B -->|no| D[First judge: committee, optimistic claim or small jury]
    D -->|nobody objects| E[Verdict stands]
    D -->|appeal with a larger bond| F[Bigger judge: more jurors or a token vote]
    F -->|accepted| E
    F -->|the judge itself looks captured| G{What is at the bottom?}
    G -->|trusted people| H[Council or governance decides]
    G -->|a forkable token| I[Fork: one copy per answer]
    I --> J[Holders, exchanges and apps choose a copy]
```

## ***How We Got Here***

---

*The idea of a fork as judge is from 2015. Courts and arbitrators went live first because they are simpler. Restaking revived the question in 2023, and 2026 supplied the first evidence about forks.*

```mermaid
timeline
    title Judging faults that leave no proof
    2015 : Subjectivity and exploitability trade-off (Buterin, Feb)
         : Augur proposes a token that forks over disputes
    2018 : Kleros opens its court on Ethereum
    2020 : Hive forks from Steem and leaves out hostile stake (Mar)
    2023 : EigenLayer whitepaper proposes a veto committee
    2024 : EIGEN whitepaper, slashing by forking (Apr)
         : Symbiotic describes resolvers (Aug)
    2025 : EigenLayer drops the shared veto committee (Jan)
    2026 : Augur forks (Apr to Aug)
         : Polkadot stops slashing nominators (Jul)
         : AI jurors decide cases on Kleros (Aug to Oct)
```

- **February 2015, the theory.** Buterin's post, above. Augur's paper from the same period built the first concrete version, a reporting token that splits when a dispute gets large enough ([Augur whitepaper](https://ar5iv.labs.arxiv.org/html/1501.01042)). The EIGEN paper credits Augur with "the idea of designing a token that forks at an application layer".
- **2018, a court.** Kleros launched on Ethereum with jurors drawn from people who stake its PNK token ([Kleros docs](https://docs.kleros.io/court/overview)).
- **March 2020, a fork used as punishment.** After exchanges used customer deposits to vote out Steem's elected block producers, the community launched Hive as a copy of the chain on March 20. It left out the stake bought by Justin Sun, along with accounts that had voted for the takeover ([Cointelegraph](https://cointelegraph.com/news/steem-community-resists-takeover-hard-fork-launches-hive-network)). No contract could have ruled on that. It was a judgment by people, carried out by choosing which ledger to run.
- **2023 to January 2025, the veto committee comes and goes.** EigenLayer's first design let several services slash the same stake, so one shared committee had to be able to stop bad slashes. Once each service could only touch its own slice, the shared committee was dropped ([EigenLayer forum, Jan 7, 2025](https://forum.eigenlayer.xyz/t/there-is-no-global-veto-committee-on-eigenlayer/14339); see [[Restaking and Shared Security#EigenLayer: Operators, Operator Sets and Unique Stake|unique stake]]).
- **April 2024, EIGEN.** Eigen Labs published the design for a staking token that can be forked over intersubjective faults. CoinDesk's headline two days after the announcement called the forking "Objectively Not Done", and the project itself said its first version matched the full protocol "to only a limited extent" ([CoinDesk, May 1, 2024](https://www.coindesk.com/de/tech/2024/05/01/the-protocol-eigenlayers-intersubjective-forking-is-objectively-not-done)).
- **April to August 2026, Augur forks for real.** Covered [[#Forking the Token|below]].

## ***How It Works***

---

*Six designs, from the least machinery to the most. For each one, look at three things: who can start a slash, who can stop it, and what happens if everybody does nothing.*

### Committees That Can Say No

*The simplest safeguard. The service decides to slash, and a separate party gets a fixed time to cancel.*

**Symbiotic** builds this into the vault. A network files a request with `requestSlash`. During the veto window, the network's chosen **resolver** may call `vetoSlash`. If it doesn't, the network calls `executeSlash` ([Symbiotic docs](https://docs.symbiotic.fi/integrate/networks/slashing)). [[Restaking and Shared Security#Symbiotic: Vaults, Networks and Veto Slashing|Restaking and Shared Security]] has the full sequence. Three details decide how much protection this gives:

- **Silence approves.** If the resolver doesn't act, the request is "considered approved for slashing by the resolver" ([docs](https://docs.symbiotic.fi/core-modules/resolvers)). A resolver that is offline protects nobody.
- **No resolver may mean no waiting.** A reading of the contract code says that when a network has set no resolver, a request can be executed immediately, without the veto window ([DeepWiki](https://deepwiki.com/symbioticfi/core/2.3.2-veto-slasher)). Symbiotic's docs don't address the case, and I didn't confirm it in the source, so check before relying on a "veto" vault.
- **Changing the judge is slow on purpose.** The first resolver applies at once. A later change waits a set number of epochs, at least 3 according to the same code reading, so that stakers have "a chance to exit before a change in the dispute set takes effect" ([docs](https://docs.symbiotic.fi/modules/vault/slashing)).

Symbiotic says a resolver can be a contract that checks proofs, a committee, or an existing system such as UMA, Kleros or Reality.eth ([Aug 2024](https://resources.symbiotic.fi/resolvers)).

**EigenLayer** provides nothing: "No vetoes are provided by the EigenLayer protocol." Its docs tell services to build delays and vetoes themselves, point to an example contract called `VetoableSlasher`, and give one hard limit, which is that the whole process must finish inside the deallocation delay ([EigenLayer docs](https://docs.eigencloud.xyz/eigenlayer/developers/howto/build/slashing/slashing-veto-committee-design)). Slashed funds then wait about 7 days before they can be burned or paid out ([delays](https://docs.eigencloud.xyz/eigenlayer/reference/safety-delays-reference)), but the docs I read describe no way to reverse a slash in that time.

A veto only protects against wrongful slashes. It does nothing when the service should have slashed and didn't, and a captured resolver can shield a guilty operator by vetoing everything.

### Two Keys: a Reporter and a Settler

*Split the power in two. One party can freeze money but not take it. Another can take it, but only after a freeze.*

Lido's Community Staking Module lets anyone run validators for the pool with a small bond. An operator who proposes a block must send its fees and any extra profit from ordering transactions (MEV) to the pool. If the money goes elsewhere, the chain records only an ordinary payment. So the penalty has two steps ([Lido docs](https://docs.lido.fi/staking-modules/csm/penalties)):

```mermaid
stateDiagram-v2
    [*] --> Free
    Free --> Locked: committee reports, bond is frozen
    Locked --> Free: operator pays back, plus a fine
    Locked --> Free: committee withdraws the report
    Locked --> Burned: DAO motion settles the penalty
    Locked --> Free: nobody settles in time
    Burned --> [*]
```

- **Size:** the stolen amount plus a fixed fine of 0.1 ETH, or 0.05 ETH for some operator types ([Lido](https://docs.lido.fi/run-on-lido/csm/troubleshooting/mev-stealing)).
- **Default:** *release*. If neither side acts, the bond unlocks. For Lido's newer curated module the period is 60 days ([Lido](https://docs.lido.fi/run-on-lido/cm-v2/penalties)); the community module's docs don't state theirs.
- **In use:** in January 2026 the committee reported two cases, of 0.00604 and 0.00364 ETH. Both operators paid the amount plus the 0.1 ETH fine. No thefts were reported in the second or third quarters of 2026 ([Lido forum](https://research.lido.fi/t/community-staking-module-committee/8333?page=2)).

For the first case the total was 0.10604 ETH, about 17 times what was taken. That is the $qS > g$ condition at work on a small scale: a fixed fine makes petty theft pointless even if some of it is missed.

### An Arbitrator With a Charter

*One named arbitrator decides, and the written rules say when they must not punish.*

On The Graph, indexers answer database queries and submit a **proof of indexing** (POI), a hash that commits to the work they did. Anyone, called a *fisherman*, can post a deposit and dispute one. The arbitrator then redoes the work and compares ([arbitration charter](https://codex.thegraph.com/ecosystem-updates/governance/graph-improvement-proposals-gips/0009-arbitration-charter)).

The interesting part is a third verdict, the **draw**, where nobody loses anything. The charter requires or encourages it when:

- the inputs needed to redo the work are not available
- the fault is older than two thawing periods
- the same fault was already judged
- the mismatch probably comes from a software bug, and not from the operator

This is a judge that knows its own error rate. In the model above, a draw lowers $f$, the chance of punishing the innocent, at the price of a lower $q$.

**Two real cases.** In January 2026 a fisherman showed that an indexer run by P2P.org had submitted a POI that differed from everyone else's. The council traced the split to one point in time and couldn't tell whether the cause was a bug or missing blocks from a data provider, though it thought bad input data was more likely. It ruled a draw and gave the indexer 7 days to fix it ([GDR-47](https://forum.thegraph.com/t/request-for-information-about-disputes-gdr-47/6810)). In October 2025 an indexer had submitted another indexer's POI for work it hadn't finished. That dispute was accepted, and the operator said they had been slashed ten times in about four months ([GDR-46](https://forum.thegraph.com/t/request-for-information-about-disputes-gdr-46/6738)).

Since the Horizon upgrade, scheduled for December 2025, the arbitrator can choose the slash up to 10% of the indexer's stake, with 2.5% as the recommended amount ([The Graph docs](https://thegraph.com/docs/en/graph-horizon/what-changes/)). The council also says that it "very rarely" punishes fishermen for losing, since that would stop people from looking ([May 2025](https://forum.thegraph.com/t/clarifying-the-arbitration-council-s-stance-on-dispute-rulings/6569)).

The arbitrator isn't held back by any contract. The charter says that the only remedy for a bad one is to be replaced by governance.

### Everyone Re-Executes, Then Votes

*When the work can be repeated, let the whole validator set repeat it and slash whichever side loses. When the set is truly split, slash nobody.*

Polkadot secures many smaller chains, called parachains, and checks their blocks with small random groups. If any validator disagrees with a statement about a block, a **dispute** opens and all validators are called on to check it. It concludes when two thirds agree either way, and "the losing side of the dispute is slashed" ([Polkadot implementers' guide](https://paritytech.github.io/polkadot/book/protocol-disputes.html)).

The research behind the amounts treats the split case with care ([slashing amounts](https://research.parity.io/Polkadot/security/slashing/amounts)):

- Vouching for an invalid block costs 100% of the stake, since it is an attack on the whole network.
- If more than a third say *valid* and more than a third say *invalid*, the block is treated as invalid and "we slash no-one". The authors' reason is that with a split that deep they "don't know who the culprits are". It is a protocol-level answer to intersubjective collapse.

Slashes are also held for 27 days before they apply, and governance can cancel them in that time ([Polkadot docs](https://developers.polkadot.com/node-infrastructure/run-a-validator/staking-mechanics/offenses-and-slashes/)). It doesn't always work. On Kusama, Polkadot's sister network, a referendum asked to cancel a slash that its author blamed on a bug in the validator software. The author expected the technical verdict to come too late, the referendum failed, and the author says the affected people had already been compensated instead ([referendum 459](https://kusama.polkassembly.io/referenda/459)). An appeal that is slower than the penalty is not an appeal.

### Drawn Juries

*Pick a few people at random, pay those who agree with the final result, and fine the rest. Let the loser ask for a bigger jury.*

Kleros is the best-known version. Jurors stake PNK, and a random draw weighted by stake picks the panel. After the last appeal, jurors who voted for the winning answer share the fees and the deposits of those who didn't. Each juror risks a fixed share $\alpha$ of the court's minimum stake per vote. "Each new appeal instance will have twice the previous number of jurors plus one" ([yellow paper](https://kleros.io/yellowpaper.pdf)).

A juror isn't paid for being right. A juror is paid for matching the others, and the bet is that the truth is the easiest answer to match on. This is called a **Schelling point**. The bet fails when a juror saw something that most others didn't, since matching then means hiding it ([[Peer Prediction and Truthful Reporting#Paying for Agreement, and Why It Fails|worked example]]).

**What a bigger jury buys.** Panels go 3, 7, 15, 31. Suppose each juror is independently right with probability $p$, or that an attacker owns a share $a$ of the stake. (My calculation; it matches the figures in the [Accord paper](https://arxiv.org/pdf/2610.20666) where they overlap.)

| Panel | Right, $p = 0.55$ | Right, $p = 0.7$ | Captured, $a = 0.4$ | Captured, $a = 0.6$ |
|---|---|---|---|---|
| 3 | 57% | 78% | 35% | 65% |
| 7 | 61% | 87% | 29% | 71% |
| 15 | 65% | 95% | 21% | 79% |
| 31 | 71% | 99% | 13% | 87% |

**In plain English:** appeals amplify whatever the pool already is. If the pool is mostly honest and informed, a bigger panel is nearly always right. If an attacker owns most of the stake, a bigger panel makes them win more often. If jurors share the same wrong belief, more of them doesn't help.

Bribery works differently from capture. [[Bribery and Commitment Attacks on Consensus#P Plus Epsilon: Paying Only When You Fail|P plus epsilon]] was first described for exactly this kind of vote: promise jurors a bonus only if they lose, and the bribe costs nothing when it works. The usual answer is that the attacker must hold every round. Accord prices that. If the victim always appeals, the briber has to buy a majority of each panel, so with panels of 3, 7, 15 and 31 that is $2 + 4 + 8 + 16 = 30$ seats, not 2. This fails if the victim runs out of money to appeal, or is paid to stop.

If a majority of staked PNK turns hostile, Kleros says the community can fork the attacker out ([FAQ](https://docs.kleros.io/kleros-faq)). That is still a plan on paper: past a set size "any further appeal would result in a forking vote". The same document says that there is currently "no formal mechanism for facilitating such a fork" ([yellow paper](https://kleros.io/yellowpaper.pdf)).

Reality.eth is a common way to reach such a court cheaply. Anyone answers a question with a bond, each new answer must at least double the last bond, and a chosen arbitrator, which can be Kleros, is only called if someone pays for it ([Reality.eth](https://realityeth.github.io/docs/html/whitepaper.html)). [[DAO Governance Attacks#When Silence Means Yes|DAO Governance Attacks]] shows that ladder under attack.

### Forking the Token

*Don't count votes to find the truth. Give each answer its own copy of the token, make every holder pick one, and let the lie own a worthless copy.*

Augur is the design to study because it has now been run. Its REP token pays people to report outcomes, and disputes grow in rounds ([whitepaper](https://ar5iv.labs.arxiv.org/html/1501.01042)).

**The ladder.** To overturn the current answer in favour of outcome $\omega$, disputers must raise a bond of

$$
B(\omega, n) = 2A_n - 3S(\omega, n)
$$

where $A_n$ is all REP staked on the question so far and $S(\omega, n)$ is what is already on $\omega$.

**Worked example.** Start with 1 REP on Yes.

| Round | Bond raised for | Size | Yes total | No total |
|---|---|---|---|---|
| 1 | No | $2(1) - 3(0) = 2$ | 1 | 2 |
| 2 | Yes | $2(3) - 3(1) = 3$ | 4 | 2 |
| 3 | No | $2(6) - 3(2) = 6$ | 4 | 8 |
| 4 | Yes | $2(12) - 3(4) = 12$ | 16 | 8 |

After every round, the leading side has exactly twice the stake of the other. So the losers' stake is worth 50% of the winners'. Burn a fifth of it, and the winners earn 40%, which is the return the whitepaper promises. The reward for disputing a lie is fixed in advance and paid by the liar.

**The trigger.** A single bond of 2.5% of all REP, about 275,000 of 11 million, starts a fork. Bonds under 0.02% are handled immediately, and above that each round can last up to a week. Going from 0.02% to 2.5% is a factor of 125, about seven doublings. So a fork takes roughly seven weekly rounds to reach (my arithmetic), close to the eight weeks it took in 2026.

**The fork.** Each possible answer becomes a separate **universe** with its own REP. For up to 60 days, holders move their tokens, one for one, into the universe of their choice. The move can't be undone, tokens can't cross between universes, and anything not moved is left behind. All other disputes wait.

```mermaid
sequenceDiagram
    participant D as Disputers
    participant A as Augur contracts
    participant H as REP holders
    participant X as Exchanges and apps
    D->>A: bonds double, round after round
    A->>A: one bond reaches 2.5% of REP
    Note over A: Fork: universe Yes and universe No
    H->>A: migrate REP to Yes or to No, one way
    X->>A: migrate for customers, or refuse
    Note over A: 60 days pass, or over half of REP picks one universe
    A->>X: apps and fees follow the truthful universe
    Note over H: REP left behind stays in the old universe
```

**Why a majority can't win.** Suppose an attacker holds 60% of the token. In an ordinary vote they win. In a fork they move their 60% into the false universe, where nobody trades, and the other 40% becomes the whole token in the real one. The attacker has destroyed their own stake. That is also a slash of a kind no earlier judge can manage: it punishes a majority.

Augur's paper makes the condition precise. The system is sound if more than half of all REP moves to the true universe, or, failing that, if REP is worth enough compared with the money resting on its answers. For its worst case it asks for a REP market value of at least 3 times the open bets that pay Augur fees, and aims for 5 ([whitepaper](https://ar5iv.labs.arxiv.org/html/1501.01042)).

**The 2026 test, known as the Moon Fork.** Long-time contributor Micah Zoltu forced a fork on purpose, staking a pool of about 200,000 REP on the wrong side of a settled question: whether NASA's Artemis II lifted off in the first week of April ([Augur](https://www.augur.net/blog/augur-cryptos-first-algorithmic-fork/); [Q2 report](https://www.augur.net/blog/q2-2026-progress-report/)).

| Measure | Result |
|---|---|
| Dispute opened | April 8, 2026 |
| Migration opened | early June |
| Migration closed | August 3, 2026, 01:00 UTC |
| Moved to Yes (true) | 6,398,081 REP |
| Moved to No (false) | 1,786 REP |
| Never moved | 4,600,132 REP, 41.8% of supply |

Read it twice. The mechanism worked: bonds filled because the 40% return was attractive, and nobody could pause or override it. But the paper's comfortable case assumes that at least half of all REP reaches the true side, and the real figure was 58.2%. That is 8 points of margin, on a question with an obvious answer, months of warning and a public campaign.

Much of the turnout also depended on a few companies. Kraken, OKX and Bitpanda moved customers' tokens and made up "a meaningful share", while Coinbase told customers that it would not ([Augur](https://www.augur.net/blog/post-fork-announcements/); [Crypto Briefing](https://cryptobriefing.com/augur-rep-migration-deadline-coinbase/)). In late July, about a week before the deadline, only 33.6% of supply had moved. Kraken's move for its customers ran from July 27 to 31 ([Kraken](https://support.kraken.com/ca/articles/augur-migration)). *My reading:* a fork replaces "trust the majority of voters" with "trust that holders and exchanges are awake", which is a better assumption but not a free one.

### EIGEN: Forking Without Breaking DeFi

*A token that can fork is awkward money. EIGEN splits the job in two, so that the staked token can fork while the traded one doesn't have to notice.*

If REP sits in a lending contract during a fork, the contract can't choose a universe. The whitepaper's answer is a wrapper ([EIGEN whitepaper](https://docs.eigencloud.xyz/html/EIGEN_Token_Whitepaper-converted-xodo.html)):

- **bEIGEN** is staked, and it is the token that forks.
- **EIGEN** wraps it for trading and lending. A holder can later redeem it for whichever fork of the underlying token they want, so an app can hold EIGEN without tracking forks. The protection has limits: the paper's basic version leaves out holders who are inactive during the redemption window, and passive holders are safe only if they agree with the fork that the wrapper's governance picks.

To punish a dishonest majority of stakers, a challenger points to a new bEIGEN contract in which those stakers' balances are gone, and burns a deposit of the old token to do it. If the new fork wins, the challenger can redeem that deposit there. If not, it is gone. It is there because each challenge costs everybody attention: every holder has to look and decide.

Two conditions protect the exit. A fork is meant to slash more than half of the staked bEIGEN, so a small quarrel doesn't qualify. And staked tokens stay locked for longer than the redemption window, so that attackers can't turn their stake back into plain EIGEN and escape onto the good fork.

The aim is to settle these faults "without forking the Ethereum chain itself". A fork of Ethereum is the only tool that could slash restaked ETH for an intersubjective fault, and [[Restaking and Shared Security#Which Faults Can Be Slashed|Buterin has asked the community to resist that]].

This is also why EIGEN can't be used in redistributable slashing: the docs say that the exclusion is there "to support its use in intersubjective faults" ([EigenLayer docs](https://docs.eigencloud.xyz/eigenlayer/concepts/slashing/slashing-concept)).

Edmund Edgar's Reality.eth project explored a close relative: a whole rollup that forks, together with its bridge and token, over whether its arbitrator can still be trusted. Assets that live natively on the rollup exist on both sides and are safe. Assets bridged from Ethereum can't be copied, so they are only as safe as the governance token is valuable ([subjectivocracy repo](https://github.com/RealityETH/subjectivocracy/)). The same limit holds for EIGEN and REP: **forking protects what forks**.

### The Designs Side by Side

*The column to look at first is the default. It tells you which side has to stay awake.*

| Design | Who can start a slash | Who can stop it | If nobody acts | Can it punish a dishonest majority? |
|---|---|---|---|---|
| Symbiotic veto | The network | Its resolver | **Slash** goes through | No |
| EigenLayer service | The service | Whatever the service built | Depends on the service | No |
| Lido delayed penalty | Detection committee | The committee, or a DAO that doesn't settle | **Released** | No |
| The Graph | Any fisherman, with a deposit | The arbitrator | No slash; the deposit can be reclaimed | No |
| Polkadot dispute | Any validator | A two-thirds vote; governance for 27 days | **Slash** applies after 27 days | No |
| Kleros-style jury | Any party who pays | An appeal to a larger jury | The last ruling stands | No, short of a fork |
| Augur, EIGEN | Anyone who raises the bond | Holders, by moving elsewhere | Tokens left behind lose their value | **Yes** |

## ***Where It Is Now***

---

*As of December 26, 2026: committees and arbitrators handle real cases every month, jury courts are testing AI jurors, the token fork has worked once as a drill, and restaking's own fork has not been used.*

- **Augur after the fork.** The surviving token is REPv2_Yes_1, listed by Kraken as AUGUR, and unmigrated REP can't be converted by anyone ([Q2 report](https://www.augur.net/blog/q2-2026-progress-report/)). The next version, **Augur Lituus**, is in development. Its whitepaper re-creates and auctions the missing REP after a fork, so that an attacker would have to buy control twice. The project puts the cost of an attack at about 134% of the token's full value, against about 92% in the old design ([The Defiant, Jan 29, 2026](https://thedefiant.io/news/defi/augur-reveals-augur-lituus-oracle-whitepaper)). I didn't find an independent check of those figures.
- **EIGEN's fork.** I found no record of an EIGEN fork, and no announcement that the full mechanism is live. EigenVerify, the dispute service meant to use it as a final backstop, was on a developer network in June 2025 with mainnet planned for the third quarter of 2025 ([Eigen Labs](https://www.eigenlabs.org/blog/eigencloud-technical-blog/)). I couldn't confirm its status since.
- **Outside courts as slashing judges.** Symbiotic has named UMA, Kleros and Reality.eth as possible resolvers since August 2024. I found no public example of a live network using one.
- **Slashing without a judge.** The EigenYields case shows the gap. In March 2026 a service slashed its own delegators' stake and sent it to its own vaults, and nothing in the protocol asked for a reason. Some delegators later recovered funds through receipt tokens, and one wrote that the process had worked as promised. Estimates of the total range from \$74M to \$250M, and I found no ruling by anyone ([EigenLayer forum](https://forum.eigenlayer.xyz/t/eigenyields-yield-avs-slashed-250m-on-march-29-2026-delegator-funds-redirected-to-vaults-via-redistributable-slashing/14799)).
- **AI jurors.** Kleros's Agentic Commerce Court decided 139 cases on Arbitrum between August 19 and October 14, 2026: 100 were unanimous, 33 split and 6 tied. The jurors were test agents run by team members and early participants, and no case had been appealed ([Kleros, Oct 2026](https://blog.kleros.io/kleros-live-stream-14-october-2026-ai-jurors-on-prediction-market-disputes-a-permissionless-agentic-court-on-gnosis-and-william-at-4s/)). In December the cooperative elected co-founder Federico Ast as president, on a plan where AI agents rule first and people hear appeals ([CryptoSlate, Dec 22](https://cryptoslate.com/kleros-already-has-courts-for-ai-agents-and-now-wants-them-to-become-judges/)). Kleros's older court has resolved over 1,500 disputes since 2018, and its version 2 is still in beta ([docs](https://docs.kleros.io/court/overview)).
- **Fewer people exposed.** Polkadot stopped slashing nominators, the people who only delegate, on July 6, 2026. Validators' own stake still is ([Polkadot forum](https://forum.polkadot.network/t/staking-updates-nominators-no-longer-slashable-2-day-unbonding/18063)). If judges make mistakes, one answer is to let fewer bystanders pay for them.
- **Is it judging at all?** Two law scholars argued in 2026 that jurors who are paid to match the crowd are guessing, not judging. Kleros's founders replied that real courts also sit somewhere between the two ([Oxford Business Law Blog, Sep 22](https://blogs.law.ox.ac.uk/oblb/blog-post/2026/09/guessing-really-not-judging-reply-eidenmuller-and-hochgurtel)). They describe an alternative design where jurors must give reasons and aren't punished for dissent.
- **How much stake a vote needs.** A November 2026 paper studied 3,029 disputed markets that relied on UMA, and had to set aside 24 where more money rode on the answer than all of UMA's stake could secure ([arXiv 2611.31866](https://arxiv.org/html/2611.31866)). [[Prediction Market Resolution#What a Vote Can Secure|Prediction Market Resolution]] works through the numbers.

## ***Trade-offs & Open Problems***

---

*Every added layer of judgment fixes one failure and adds a delay or a new party to trust. The hard questions are about attention, ambiguity and who gets the money.*

- **Fast or fair.** Appeals need time and locked stake is short on it. Longer locks make better justice possible and make staking less attractive. No design here escapes the inequality in [[#The Verdict Has to Beat the Exit|the verdict has to beat the exit]].
- **Which way silence points.** Default-slash suits faults that need quick action, and it demands a resolver who never sleeps. Default-release protects operators, and lets a guilty one go if the committee forgets. I haven't seen a service explain its choice in public docs.
- **Compensate or burn.** Paying victims is fair, and pays liars once the judge's error rate passes a low bar. Capping the accuser's share, burning part of the stake and allowing draws all help. None removes the incentive.
- **Forks spend attention.** A fork works because everybody looks. Augur needed about four months of coordination for a single question, which had no real opponents. A token securing fifty services can't ask for that often, so the threat has to be credible while the use stays rare.
- **Exchanges as voters.** Whoever holds customers' tokens decides for them in a fork. In 2026 one large exchange migrated and another refused. In a real fight, that choice could be the whole outcome.
- **Forks only protect what forks.** Bridged dollars, a loan already paid out or a rollup's withdrawn ETH can't be copied into the honest universe. The fork punishes the thief and doesn't return the money, so the staked value still has to exceed the value at risk, as in [[Restaking and Shared Security#Cost of Corruption Versus Profit From Corruption|cost of corruption]].
- **Ambiguity beats every design.** All of these assume that honest observers would agree. When the rule itself is unclear, a jury becomes a coin toss, a vote becomes politics and a fork becomes a real split. Good written rules, buffers between "wrong" and "punishable", and a draw verdict do more than a stronger judge.
- **AI jurors share their mistakes.** The jury arithmetic needs *independent* errors. Agents built on a few similar models can be wrong together, and then the 31st juror adds nothing. Kleros itself says that a split vote among its agents marks a hard case and does not measure accuracy.
- **The base chain has the same problem.** If a majority of Ethereum's validators censor, no contract can prove it. The documented last resort is for people to coordinate outside the protocol and follow an honest minority's fork, and the docs admit that some users would lose out ([ethereum.org](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/attack-and-defense/)). [[Accountability and BFT Forensics#Trade-offs & Open Problems|Accountability and BFT Forensics]] covers why slashing alone may not stop such a group.

## ***Resources***

---

*Read Buterin's 2015 post for the idea, the Augur paper for the only fork design that has been run, and the EIGEN paper for the vocabulary. The Graph's forum is the best place to watch a judge at work.*

**Theory and design papers**

- [The Subjectivity / Exploitability Tradeoff](https://blog.ethereum.org/2015/02/14/subjectivity-exploitability-tradeoff/) (Buterin, Feb 2015): why every vote is exploitable at some size.
- [Augur: a Decentralized Oracle and Prediction Market Platform (v2.0)](https://ar5iv.labs.arxiv.org/html/1501.01042): bond ladder, fork and security theorem.
- [EIGEN: The Universal Intersubjective Work Token](https://docs.eigencloud.xyz/html/EIGEN_Token_Whitepaper-converted-xodo.html) (Eigen Labs, 2024): fault classes, setup and execution, the wrapper.
- [Kleros yellow paper](https://kleros.io/yellowpaper.pdf): juror payoffs, appeals, the planned fork.
- [Accord](https://arxiv.org/pdf/2610.20666) (Oct 2026): jury capture odds and bribe costs with numbers.
- [The Oracle Is Not Enough](https://arxiv.org/html/2611.31866) (Nov 2026): matching stake to the value at risk in each dispute.
- [Reality.eth whitepaper](https://realityeth.github.io/docs/html/whitepaper.html) and the [subjectivocracy repo](https://github.com/RealityETH/subjectivocracy/).

**The 2026 fork**

- Augur: [plan](https://www.augur.net/blog/augur-cryptos-first-algorithmic-fork/), [migration phase](https://www.augur.net/blog/phase-2-the-fork-migration/), [results](https://www.augur.net/blog/post-fork-announcements/), [Q2 report](https://www.augur.net/blog/q2-2026-progress-report/). The project's own account.
- [Crypto Briefing](https://cryptobriefing.com/augur-rep-migration-deadline-coinbase/) on Coinbase and mid-migration turnout; [The Defiant](https://thedefiant.io/news/defi/augur-reveals-augur-lituus-oracle-whitepaper) on Lituus.

**Production rules**

- Symbiotic: [resolvers](https://docs.symbiotic.fi/core-modules/resolvers), [slashing for networks](https://docs.symbiotic.fi/integrate/networks/slashing), [slashing in vaults](https://docs.symbiotic.fi/modules/vault/slashing), [resolver types](https://resources.symbiotic.fi/resolvers); code reading on [DeepWiki](https://deepwiki.com/symbioticfi/core/2.3.2-veto-slasher).
- EigenLayer: [veto design](https://docs.eigencloud.xyz/eigenlayer/developers/howto/build/slashing/slashing-veto-committee-design), [slashing](https://docs.eigencloud.xyz/eigenlayer/concepts/slashing/slashing-concept), [no global veto committee](https://forum.eigenlayer.xyz/t/there-is-no-global-veto-committee-on-eigenlayer/14339).
- The Graph: [charter](https://codex.thegraph.com/ecosystem-updates/governance/graph-improvement-proposals-gips/0009-arbitration-charter), [council's stance](https://forum.thegraph.com/t/clarifying-the-arbitration-council-s-stance-on-dispute-rulings/6569), [Horizon changes](https://thegraph.com/docs/en/graph-horizon/what-changes/).
- Lido: [penalties](https://docs.lido.fi/staking-modules/csm/penalties), [committee reports](https://research.lido.fi/t/community-staking-module-committee/8333?page=2).
- Polkadot: [disputes](https://paritytech.github.io/polkadot/book/protocol-disputes.html), [amounts](https://research.parity.io/Polkadot/security/slashing/amounts), [offenses](https://developers.polkadot.com/node-infrastructure/run-a-validator/staking-mechanics/offenses-and-slashes/).

## ***Related Notes***

---

*The provable half of the problem, the systems that need the unprovable half judged, and the attacks on judges.*

- [[Accountability and BFT Forensics]] — faults that prove themselves, and the limits of that proof.
- [[Restaking and Shared Security]] — the services that need subjective slashing, unique stake, and Symbiotic's veto timing.
- [[Optimistic Oracles and Challenge Windows]] — UMA's vote and how long a dispute window has to be.
- [[Bribery and Commitment Attacks on Consensus]] — P plus epsilon and why bribed votes can be free.
- [[DAO Governance Attacks]] — bond ladders under attack, and councils as the last check.
- [[Liquid Staking and Stake Concentration]] — the pools whose operators Lido's committee polices.
- [[Validator Reward Design and Anti-Correlation Penalties]] — penalties that scale automatically, with no judge.
- [[Proof-of-Stake Consensus]] — objective slashing and the social layer beneath it.
- [[Upgradeable Contracts and Admin Keys]] — security councils, another group that holds the last word.
- [[Prediction Market Resolution]] — councils, votes and committees deciding real money outcomes every day.
- [[Verifier's Dilemma and Watcher Incentives]] — why anyone would raise a dispute in the first place, and why penalties for dissent teach checkers to copy.
- [[Peer Prediction and Truthful Reporting]] — payments that reward an informative answer and not a matching one, and where they break.
