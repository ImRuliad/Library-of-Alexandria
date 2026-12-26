---
aliases:
  - Verifier's Dilemma
  - Verifiers' Dilemma
  - Watcher Incentives
  - Attention Challenges
  - Watchtowers
  - Forced Errors
tags:
  - distributed-systems
  - foundations
  - incentives
  - game-theory
  - fault-proofs
  - rollups
  - blockchain
  - mechanism-design
status: complete
sources:
  - https://eprint.iacr.org/2015/702
  - https://www.comp.nus.edu.sg/features/the-dilemma-that-shook-the-blockchain-world-a-decade-on/
  - https://bitcoin.org/spv-mining
  - https://www.math.ucla.edu/~tom/papers/inspection.pdf
  - https://arxiv.org/pdf/1908.04756
  - https://medium.com/offchainlabs/the-cheater-checking-problem-why-the-verifiers-dilemma-is-harder-than-you-think-9c7156505ca1
  - https://medium.com/offchainlabs/cheater-checking-how-attention-challenges-solve-the-verifiers-dilemma-681a92d9948e
  - https://medium.com/offchainlabs/how-not-to-solve-the-verifiers-dilemma-e5fb1af49661
  - https://arxiv.org/pdf/2308.02880
  - https://arxiv.org/pdf/2312.01549
  - https://arxiv.org/pdf/2402.07241
  - https://arxiv.org/html/2406.01794
  - https://arxiv.org/pdf/2505.24393
  - https://arxiv.org/pdf/2512.20864
  - https://arxiv.org/html/2610.12220
  - https://dankradfeist.de/ethereum/2021/09/30/proofs-of-custody.html
  - https://developers.polkadot.com/wiki/learn/learn-parachains-protocol/
  - https://developers.polkadot.com/node-infrastructure/run-a-validator/staking-mechanics/rewards/
  - https://paritytech.github.io/RFCs/proposed/0000-rewards.html
  - https://docs.arbitrum.io/how-arbitrum-works/bold/bold-economics-of-disputes
  - https://docs.arbitrum.io/how-arbitrum-works/bold/bold-faq
  - https://docs.arbitrum.foundation/arbitrum-bold-economics/bold-reimbursing-service-fees
  - https://forum.arbitrum.foundation/t/aip-bold-permissionless-validation-for-arbitrum/23232
  - https://forum.arbitrum.foundation/t/aip-funds-to-bootstrap-the-first-bold-validator/24506
  - https://www.theblock.co/news/ecosystems/2025-02-12-offchain-labs-releases-arbitrum-bold-on-mainnet-for-permissionless-validation-340278
  - https://blog.arbitrum.io/zk-settlement-is-coming/
  - https://specs.optimism.io/fault-proof/stage-one/bond-incentives.html
  - https://docs.optimism.io/use-cases/run-a-fault-proof-challenger
  - https://docs.optimism.io/op-stack/components/op-challenger
  - https://docs.base.org/upgrades/azul/proofs
  - https://ethbeat.org/layer2s/projects/arbitrum
  - https://ethbeat.org/layer2s/projects/op-mainnet
  - https://ethbeat.org/layer2s/projects/base
  - https://ethbeat.org/layer2s/projects/kroma
  - https://research.2077.xyz/the-state-of-fraud-proofs-in-ethereum-l2s
  - https://www.cs.cornell.edu/%7eiddo/pisa.pdf
  - https://www.research-collection.ethz.ch/entities/publication/7d4dbcf0-21d9-420a-a0bf-fbdaf27ec1ab
  - https://github.com/lightningnetwork/lnd/blob/master/docs/watchtower.md
  - https://bitcoinops.org/en/topics/watchtowers/
  - https://www.spark.money/research/lightning-watchtower-economics-incentive-design
  - https://bitcoinmagazine.com/technical/bitmex-research-confirms-lightning-justice-works
  - https://arxiv.org/html/2611.16311
  - https://www.usenix.org/system/files/conference/usenixsecurity26/sec26_prepub_woll.pdf
  - https://www.halborn.com/blog/post/explained-the-truebit-hack-january-2026
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#When Checking Stops Paying|When Checking Stops Paying]]
    - [[#The Equilibrium Nobody Wants|The Equilibrium Nobody Wants]]
    - [[#Why More Watchers Can Mean Less Watching|Why More Watchers Can Mean Less Watching]]
    - [[#Four Things a Watcher Has to Do|Four Things a Watcher Has to Do]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Plant Errors on Purpose|Plant Errors on Purpose]]
    - [[#Attention Challenges|Attention Challenges]]
    - [[#Test Everyone, or Test One at Random|Test Everyone, or Test One at Random]]
    - [[#Make a Blind Signature Dangerous|Make a Blind Signature Dangerous]]
    - [[#Draft the Checkers|Draft the Checkers]]
    - [[#Bounties From the Loser's Bond|Bounties From the Loser's Bond]]
    - [[#Hire a Watchtower|Hire a Watchtower]]
    - [[#One Machine, Many Identities|One Machine, Many Identities]]
    - [[#The Designs Side by Side|The Designs Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Many systems are safe as long as one honest party checks the work. The verifier's dilemma is that checking costs money every day and pays only when somebody cheats, so the better the system works, the less reason anyone has to keep checking it.*

- **The rule of thumb:** a self-interested checker stops when the chance of cheating falls below $C/(R+L)$: the cost of a check, divided by the reward for a catch plus the loss from a miss. Cheats rarer than that are never looked for ([Felten, 2019](https://medium.com/offchainlabs/the-cheater-checking-problem-why-the-verifiers-dilemma-is-harder-than-you-think-9c7156505ca1)).
- **A bigger bond doesn't fix it.** It lowers the threshold and never brings it to zero. Adding watchers who share one reward makes the threshold *higher*.
- **What does fix it, on paper,** is a payoff that doesn't depend on anyone cheating: planted errors, random attention tests, or signatures that are dangerous to give without doing the work.
- **What runs in practice** is mostly none of these. Arbitrum, OP Mainnet and Base rely on bonds, refunds, the chain's own operator and people with money at stake. Lightning's watchtowers mostly work for free.
- **There is little evidence either way.** I found one confirmed case of a fraud proof removing a wrong result on a rollup's main network (Kroma, April 2024), and no public count of how many independent watchers any large rollup has. A system with no disputes looks the same whether everyone is honest or nobody is looking.

## ***The Problem***

---

*"Anyone can check" is a statement about permission. Safety needs somebody who actually does, every time, and permission alone doesn't pay for that.*

Repeating all the work on every node is safe and slow. A cheaper design lets one party do the work, post the answer, and accept it unless someone objects. [[Optimistic Oracles and Challenge Windows|Optimistic oracles]], optimistic rollups and payment channels all work this way. Their safety rests on a small-sounding assumption: at least one honest party is watching.

Look at that from the watcher's side. Say it re-runs every batch of a rollup.

- **Its costs are certain.** A managed Arbitrum node costs about \$1.00 an hour ([Anchuri et al., Oct 2026](https://arxiv.org/html/2610.12220)), about \$8,760 a year.
- **Its income is not.** It earns something only if the operator cheats *and* it is the one that catches it.
- **Its work deters cheating,** which removes its own income.

So the watcher's best plan is to hope that someone else is doing it. If everybody reasons that way, nobody checks. Then cheating becomes safe, and the design has failed without any single rule being broken.

It has happened without any attacker. On July 4, 2015, Bitcoin began enforcing a new rule, and a small miner that hadn't upgraded produced an invalid block. It turned out that "roughly half the network hash rate was mining without fully validating blocks". Those miners built on the bad block, and six blocks were thrown away. Three more went the next day. Several large miners lost over \$50,000 ([bitcoin.org](https://bitcoin.org/spv-mining)). They had publicly signalled that they would enforce the rule. They just hadn't checked.

The same shape turns up outside blockchains. [[Backup and Point-in-Time Recovery|Backups]] that nobody restores and alarms that never fire are also checks whose value is invisible until the day they fail.

## ***Foundations***

---

*One inequality explains why checkers stop. One small game explains where that leaves the system. Two follow-ups explain why adding watchers may not help, and why "it was watching" is not the same as "it would have stopped the theft".*

### When Checking Stops Paying

Use four quantities, following Ed Felten of Offchain Labs, the company behind Arbitrum:

| Symbol | Meaning |
|---|---|
| $C$ | Cost of one check |
| $R$ | Reward for catching a cheat |
| $L$ | What the checker loses if a cheat gets through |
| $X$ | Chance that this particular answer is a cheat |

Checking is worth $R X - C$ on average. Not checking is worth $-L X$. So checking pays only when

$$
X > \frac{C}{R + L}
$$

**In plain English:** below that rate of cheating, looking costs more than it brings in. A cheater who stays under the line is never caught, because nobody rational is looking.

**Worked example (Felten's numbers).** A check costs \$0.10, a catch pays \$75 and a miss costs the checker \$25. The line is $0.10 / 100 = 0.001$. A cheater can falsify one answer in a thousand and go unpunished. A chain that posts thousands of answers a day would see several thefts daily.

Notice what is *not* in the formula: the cheater's own deposit, unless it feeds $R$. A huge deposit stops bribery, because it makes cheating expensive once somebody looks. It doesn't make anyone look. [[Bribery and Commitment Attacks on Consensus|Bribery]] and laziness are separate problems with separate fixes.

**The same sum for real rollups (my arithmetic).** Take \$1.00 an hour for the node and about \$2,722 per ETH, the price implied by the 2026 paper's \$9.8M for 3,600 ETH. If the bounty were a watcher's only income, how often would somebody have to cheat for it to break even?

| Bounty | In ETH | In dollars | Breaks even at one cheat every |
|---|---|---|---|
| Base: the proposer's bond | 0.05 | \$136 | 6 days |
| OP Mainnet: the first bond | 0.08 | \$218 | 9 days |
| Arbitrum: 1% of the challenge bonds (555 + 79 ETH) | 6.34 | \$17,258 | 2 years |

Bond sizes are from [ETHBEAT](https://ethbeat.org/layer2s/projects/base) (read December 26, 2026). This leaves out gas, locked capital and the cost of a proof, and later rounds of an OP Stack dispute carry larger bonds. It is meant for scale only, and it suggests that the bounty is not why anyone runs one. A more likely reason is a large $L$: money on the chain, or a business built on it.

### The Equilibrium Nobody Wants

What happens when the cheater knows all this? The two sides play an **inspection game**, first studied by Melvin Dresher at RAND in 1962 for arms-control treaties: an inspector with limited visits against someone tempted to break the rules ([Ferguson and Melolidakis](https://www.math.ucla.edu/~tom/papers/inspection.pdf)).

There is no stable outcome where both sides do one fixed thing. If the checker always checks, the cheater stops, and then checking is a waste. If the checker never checks, the cheater cheats. What remains is a **mixed equilibrium**, where each side acts at random just often enough to leave the other with no better move. Mamageishvili and Felten work it out for rollups, with $U$ for the cheater's gain and $R$ for its deposit, paid to whoever catches it ([Aug 2023](https://arxiv.org/pdf/2308.02880)):

$$
\pi = \frac{C}{R+L}, \qquad \alpha = \frac{U}{R+U}, \qquad F = \frac{C}{R+L}\cdot\frac{R}{R+U}
$$

Here $\pi$ is how often an answer is false, $\alpha$ is how often the checker checks, and $F$ is how often a false answer gets through.

**In plain English:** the amount of cheating depends on the *checker's* costs, and the amount of checking depends on the *cheater's* prize. That feels backwards and is typical of these games. Raising the prize doesn't bring more cheating. It brings more checking.

**Worked example (the paper's numbers, in units of one check).** $C = 1$, $U = 10^9$, $R = 10^6$, $L = 10^5$.

- False answers: $1 / 1{,}100{,}000 \approx 9.1 \times 10^{-7}$ of the time.
- Missed when false: $10^6 / (1.001 \times 10^9) \approx 0.1\%$.
- Theft succeeds: about $9.1 \times 10^{-10}$ per answer.

That sounds negligible. Now multiply by the billion at stake. The expected loss is about 0.91 per answer, nearly the price of a check, and the checker is paying for a check almost every time as well. In this model the dilemma roughly doubles the cost of verification: once in work, and once more in expected theft (my reading of the formula).

Other models are gloomier. With small stakes and a costly search, Daji Landis finds an equilibrium where the operator is dishonest about 30% of the time ([arXiv 2312.01549](https://arxiv.org/pdf/2312.01549)). Those numbers are chosen for illustration. The robust result is that "always honest, always checked" is not an equilibrium. Zhao, Chen and Zhou prove it for a wide class of designs: if honest work always gets the answer "fine" and checking costs anything at all, no payment rule makes universal checking stable, because you can say "fine" without looking ([arXiv 2406.01794](https://arxiv.org/html/2406.01794)). Their way out is to plant known flaws and score verifiers against each other ([[Peer Prediction and Truthful Reporting#Mixing In a Little Ground Truth|how that works, and how few liars it tolerates]]).

### Why More Watchers Can Mean Less Watching

The usual comfort is that a large crowd of watchers must include one who looks. With self-interested watchers who share one reward, it goes the other way. Each expects a smaller share, so each looks less often.

The table recomputes the paper's equilibrium with the same numbers:

| Watchers | Each one checks | At least one checks | False answers per billion | Successful thefts per billion |
|---|---|---|---|---|
| 1 | 99.90% | 99.90% | 909 | 0.9 |
| 2 | 96.8% | 99.90% | 1,624 | 1.6 |
| 5 | 74.9% | 99.90% | 2,726 | 2.7 |
| 12 | 43.8% | 99.90% | 3,446 | 3.4 |

The chance that somebody checks doesn't move. It is set by the cheater's prize and not by the head count. What changes is the number of attempts, which nearly quadruples. The authors conclude that the number of validators "should be as low as possible".

Don't take that as advice to run one watcher. The model assumes that everyone is always online and that nobody is honest for free. If the single watcher is down, checking falls to zero. Two or three extra also protect against outages and bribes. And one watcher that checks out of principle, or because it holds the assets, breaks the game in everyone's favour. The lesson is narrower: *a crowd that is merely allowed to check adds little*.

### Four Things a Watcher Has to Do

"One honest watcher" hides four separate steps. A mechanism that pays for one says little about the others.

1. **Compute.** Actually do the work, and not copy somebody's answer.
2. **Notice.** Compare the result with the claim inside the window.
3. **Prove.** Produce a valid dispute: the right software version, the right bonds, the money for gas.
4. **Land it.** Get the transaction included before time runs out. [[Optimistic Oracles and Challenge Windows#How Long a Window Has to Be, Worked|How long a window has to be]] covers this one.

Most research is about step 1. The one real rollup case below turned on step 3.

## ***How We Got Here***

---

*The problem was named in 2015 for miners, and attacked in 2017 with fake errors and in 2019 with random tests. The systems that launched afterwards mostly chose bonds and refunds, and the theory has been catching up with that choice since 2023.*

```mermaid
timeline
    1962 : Dresher's inspection game (RAND)
    2015 : Verifier's dilemma named (Luu et al.)
         : Bitcoin miners build on invalid blocks (Jul)
    2017 : Truebit, forced errors and jackpots (Nov)
    2018 : PISA, watchtowers with deposits
    2019 : Felten's three posts, attention challenges (Sep)
         : LND ships free watchtowers (Jul)
    2021 : Proof of custody explained (Sep)
    2023 : Fewer validators is better, in theory (Aug)
    2024 : Kroma's successful challenge (Apr)
    2025 : BoLD opens Arbitrum validation (Feb)
         : Limits of challenge rewards (Dec)
    2026 : Arbitrum announces ZK settlement (Aug)
         : One Node, Two Roles (Oct)
```

- **2015, the name.** Loi Luu, Jason Teutsch, Raghav Kulkarni and Prateek Saxena showed that miners have reason to skip checking expensive transactions, and that an attacker can exploit it either by wasting their time or by slipping in a wrong result ([ePrint 2015/702](https://eprint.iacr.org/2015/702)). The Bitcoin forks happened while the paper was under review. It won the CCS Test of Time award in 2025 ([NUS](https://www.comp.nus.edu.sg/features/the-dilemma-that-shook-the-blockchain-world-a-decade-on/)).
- **2017, Truebit.** Teutsch and Christian Reitwießner designed a market for outsourced computation, with a bisection game to settle disputes and deliberate errors to keep checkers awake ([paper](https://arxiv.org/pdf/1908.04756)). Rollups kept the first idea and dropped the second.
- **2018 to 2020, watchtowers.** Payment channels need someone to watch while you're offline. PISA made that party post a deposit, and Cerberus found a way to pay towers within Bitcoin's limited scripts.
- **September 2019, attention challenges.** Felten argued that a reward for catching cheats can never be enough, and proposed random tests whose penalty doesn't depend on cheating.
- **2023 to 2026, rollup theory.** Papers measured the equilibrium, priced random tests at a few hundred dollars of stake, showed that "first valid challenge wins" rules can leave honest challengers out of pocket, and showed that paying per identity mostly buys more identities.

## ***How It Works***

---

*There are three basic moves: make cheating happen on purpose so that checking pays, make inattention costly by itself, or stop relying on volunteers and assign or hire the checkers.*

### Plant Errors on Purpose

Truebit's answer is the oldest. If real cheats are too rare to reward, add fake ones.

About once in a thousand tasks, the protocol secretly tells the solver to submit a *wrong* answer. Whoever catches it wins a jackpot, and the solver isn't punished. The solver doesn't know in advance which tasks will be picked: it commits to both a right and a wrong answer, and a later block hash decides which one counts. To a checker, a forced error looks like any other task, so it has to check them all ([Truebit, sections 4 and 5](https://arxiv.org/pdf/1908.04756)).

In the formula, $X$ can no longer fall below 1 in 1,000. So the jackpot $J$ has to be at least 1,000 times the cost of a check.

**Stopping one checker from posing as many.** If $k$ checkers find the error, the *total* paid must not exceed

$$
\frac{J}{2^{\,k-1}}
$$

**In plain English:** every extra claimant halves the whole pot.

**Worked example.** The jackpot is \$9,600 and you are the only checker, so you get \$9,600. If you claim under two names, the pot falls to \$4,800 and you own all of it. That is half as much. Now suppose there is one other checker. You each get \$2,400. If you split in two, the pot is \$2,400 and you own two thirds: \$1,600. Splitting never pays.

*(Section 5.3 of the paper sets this as the total. Its step-by-step description in 4.6 reads as if each checker gets that amount. The argument only works for the total.)*

The rule has a cost. With three honest checkers each gets $J/12$, so keeping three of them interested takes a jackpot of 12,000 checks. The authors put the full "verification tax" at 500% to 5,000% of the price of the task. That is still cheaper than having thousands of nodes repeat it. It is a lot for a rollup competing on fees.

[[Fault Injection and Chaos Engineering|Fault injection]] is the everyday relative of this idea: break something on purpose and find out whether anyone notices.

### Attention Challenges

Felten's version drops the fake errors and tests the checker directly. Each checker puts up a deposit $A$. A fraction $P$ of the time, the correct behaviour is to post a small response on-chain. Whether it's your turn depends on the answer to the task, so you can't tell without computing it ([Sep 2019](https://medium.com/offchainlabs/cheater-checking-how-attention-challenges-solve-the-verifiers-dilemma-681a92d9948e)).

Now skipping a check costs $L X + P A$. Checking is better for *every* value of $X$, zero included, as long as

$$
P \cdot A > C
$$

**In plain English:** the expected fine for being caught asleep must be larger than the cost of staying awake. Cheating no longer appears in the condition at all.

**Worked example (Felten's numbers).** A check costs \$0.001, and a checker has to respond 0.3% of the time with a \$3 deposit at risk. The expected fine is $0.003 \times 3 = \$0.009$, nine times the cost. Gas and locked capital come to about \$0.0006 per claim.

```mermaid
sequenceDiagram
    participant A as Asserter
    participant K as Checker (secret k)
    participant B as Chain
    A->>B: input x, random challenge g^r
    K->>K: compute f(x), then h = H(g^rk, f(x))
    alt h is below the threshold (about 0.3% of the time)
        K->>B: short response
    else
        K->>K: stay silent
    end
    Note over B: response window closes
    A->>B: publish f(x)
    A->>A: compute the same h for every checker
    opt a checker answered wrongly or stayed silent when due
        A->>B: reveal r, claim half its deposit
    end
```

The trick is the shared secret $g^{rk}$. Only the asserter, who knows $r$, and this checker, who knows $k$, can compute it. Nobody else can tell the checker whether it's due to answer, and the asserter doesn't publish $f(x)$ until the window has closed. Half of a seized deposit is burned, so the asserter gains less than the checker loses.

### Test Everyone, or Test One at Random

Two later designs change who is tested and how.

**The Randomized Attention Test (RAT)** picks one validator at random with probability $\pi_a$ per submission. It must return the two hashes just below the posted state root, which it can do only if it has built that tree. With $N$ validators, each is tested with probability $\pi_a / N$, so the penalty has to satisfy

$$
c_{\text{off}} \;\ge\; \frac{N \cdot c_m}{\pi_a}
$$

where $c_m$ is the cost of staying attentive for one period. With 10 validators, a 1% test rate and \$0.83 per period, the penalty is about \$830. The authors estimate about \$23 a month in gas for the chain ([Lee and Bak, 2025](https://arxiv.org/pdf/2505.24393)).

**Proof of Diligence** turns the test into a lottery. Each watchtower hashes its execution trace with its private key, using a verifiable random function. If the result is below a threshold, it wins a bounty. For a win chance $\varphi$, the bounty must exceed the cost of one batch divided by $\varphi$. With ten equal towers and a combined win rate of 90%, each wins about one time in five, so the prize has to be about five times the cost. The team ran it with 10 EigenLayer operators on test networks ([Sheng et al., AFT 2024](https://arxiv.org/pdf/2402.07241)). It relies on [[Restaking and Shared Security|restaked]] deposits to punish false claims.

Both are cheap. Both also have a gap at step 1. RAT's authors say that it gives no guarantee of full execution. The 2026 paper says that Proof of Diligence "does not guarantee that a claimant knows the trace", because it certifies a hash of the trace that somebody else could have supplied.

A weaker version of this mistake is worth knowing. Dapper Labs' Flow asked checkers to agree on a secret that comes out of the computation. Felten pointed out that agreement isn't checking. If Alice announces a value, Bob and Charlie do best by repeating it, because the protocol punishes being in the *minority* and not being *wrong*. Nobody has to conspire for that to be stable ([Sep 2019](https://medium.com/offchainlabs/how-not-to-solve-the-verifiers-dilemma-e5fb1af49661)). Votes with penalties for dissent have the same weakness; see [[Subjective Slashing and Dispute Resolution]].

### Make a Blind Signature Dangerous

If checkers already sign something, the signature itself can be the test. Ethereum researchers designed **proof of custody** for validators who might sign that data is available without downloading it.

Each validator has a secret. A function of the data and that secret returns "bomb" about once in 1,024 blobs. Signing a bomb gets you slashed. Only someone with the data can tell which blobs are bombs, and lending your secret to a service is slashable too ([Feist, Sep 2021](https://dankradfeist.de/ethereum/2021/09/30/proofs-of-custody.html)).

**Worked example (Feist's payoffs).** An honest signature nets \$1.00 and a lazy one \$1.10. A bomb costs \$3,000.

| Over 1,024 signatures | Honest | Lazy |
|---|---|---|
| Ordinary blobs (1,023) | \$1,023 | \$1,125.30 |
| The bomb | \$0, recognised and not signed | −\$3,000 |
| Total | **\$1,023** | **−\$1,874.70** |

*(The article prints −\$1,873.60 for the last cell. The sum of its own figures gives the number above.)*

The same trick works for execution, with the trace in place of the data. It stops an honest majority from getting lazy. It doesn't stop a dishonest majority, which can run the function and still hide the data. That is the job of [[Data Availability Sampling]].

### Draft the Checkers

Polkadot's early design counted on volunteers. "Fishermen" were to watch for invalid blocks and collect a reward for reporting them. The docs now list them as deprecated and "not planned for formal implementation".

In their place, validators are drafted. After a block is backed, others pick themselves by a private lottery to re-check it, and announce their assignment. One that announces and then goes quiet is marked a **no-show**, and more checkers are added to cover for it. If two checkers disagree, *every* validator has to check the block, and the losing side is slashed ([Polkadot wiki](https://developers.polkadot.com/wiki/learn/learn-parachains-protocol/)).

Checking becomes a duty, and silence brings in more checkers where elsewhere it would pass as consent. The dilemma isn't gone, though. The docs list what earns validators reward points, and approval checks aren't on it ([rewards](https://developers.polkadot.com/node-infrastructure/run-a-validator/staking-mechanics/rewards/)). A draft proposal wants to make them the main paid work. It warns about validators who skip checks, and says that each check skipped costs the network about 3.25 others ([RFC draft](https://paritytech.github.io/RFCs/proposed/0000-rewards.html), undated).

A rollup can't draft Ethereum's validators, so this option isn't open to most optimistic systems.

### Bounties From the Loser's Bond

This is what the large rollups use. The cheater's bond pays the challenger. The designs differ mainly in how much of it they hand over.

**OP Stack: all of it.** Each wrong move forfeits its bond to the "leftmost" claim that countered it, which rewards finding the *earliest* point of disagreement. The spec names two costs it doesn't cover, running a challenger and locking up capital, and says "we assume that the current bond rewards" are enough overall ([spec](https://specs.optimism.io/fault-proof/stage-one/bond-incentives.html)). Money can matter more than being right: one line of play to full depth costs about 315.6 ETH per side ([docs](https://docs.optimism.io/use-cases/run-a-fault-proof-challenger)).

**Arbitrum's BoLD: 1%.** Honest bonds always come back and gas is refunded, but only 1% of confiscated money goes to those who posted challenge bonds. The rest goes to the DAO. The low figure is deliberate, so that honest parties don't "waste resources competing to be the first" ([docs](https://docs.arbitrum.io/how-arbitrum-works/bold/bold-economics-of-disputes)). It also means that a cheater who challenges itself gets almost nothing back.

**What is paid continuously is locked capital, not checking.** Someone has to keep 3,600 ETH bonded to post Arbitrum's results. The Foundation refunds the lost interest, at about 3% to 4% a year, to the active proposer ([terms](https://docs.arbitrum.foundation/arbitrum-bold-economics/bold-reimbursing-service-fees)). Node running costs aren't refunded, since the FAQ treats them as small.

**Can a bounty ever be enough?** Lee, Nguyen and Lee ask when *every* honest challenger can expect to break even while the cheater still really loses money ([Dec 2025](https://arxiv.org/pdf/2512.20864)). A cheater can challenge itself from a second account and win its own bond back, so some of the bond has to be burned. Their results:

| Rule | Result |
|---|---|
| Only the first valid challenge wins, and the cheater controls ordering | Fails. The cheater's own account always wins the slot |
| Only the first wins, and block builders sell the slot | Can't be guaranteed. Competing for the slot eats the reward |
| Only the first wins, with fair random ordering | Works only for a small crowd. The bond has to grow with the number of challengers |
| Everyone who challenges in time shares | Works if the bond is large enough |

For the last row, with the whole bond paid out, it must be at least the number of challengers times the worst-case cost of a challenge. Twenty challengers at \$5,000 each need \$100,000. The model is a single round, so it doesn't describe BoLD's or OP's multi-round games directly.

### Hire a Watchtower

If you have the most to lose, you can pay someone to watch for you. Payment channels made this concrete. In Lightning, a partner can try to close a channel using an old balance that favours them. You have a limited time to answer with a **justice transaction** that takes the whole balance. If you're offline, you lose. A **watchtower** holds an encrypted version of that transaction and sends it for you.

| Model | How the tower earns | The catch |
|---|---|---|
| **Altruist** | It doesn't. You get everything back, less on-chain fees | Depends on goodwill |
| **Reward** | A share of what it recovers | Fraud is rare, so the income is close to zero |
| **Subscription** | A regular fee | Competes with free, and paid whether or not it's awake |
| **Accountable** ([PISA](https://www.cs.cornell.edu/%7eiddo/pisa.pdf)) | A fee per update, with a signed receipt | The tower locks up a large deposit |

PISA's idea is the strongest. The tower signs a receipt for each job. If it fails to act, the receipt is proof, and the contract takes the tower's deposit. A rational tower sells you out only if the bribe is worth more than the deposit. That needs a contract language which Bitcoin lacks. Cerberus channels get similar guarantees within Bitcoin's scripts ([FC 2020](https://www.research-collection.ethz.ch/entities/publication/7d4dbcf0-21d9-420a-a0bf-fbdaf27ec1ab)).

What shipped was the first row. LND's docs describe altruist towers and say that reward towers "will be enabled in a subsequent release" ([LND](https://github.com/lightningnetwork/lnd/blob/master/docs/watchtower.md)). Altruist support was added in June 2019, and the feature shipped in July ([Bitcoin Optech](https://bitcoinops.org/en/topics/watchtowers/)).

The data shows why nobody made a business of it. From January 2018 to October 2026, 523,815 channels were force-closed and 950 penalties were collected, about 0.18%. A typical month had two ([Kumar, 2026](https://arxiv.org/html/2611.16311)). Even that overstates theft. One week in late September and early October 2026 accounts for 306 of the 950. All but one were on channels opened a median of five blocks earlier by a single party, which also collected the penalties. The study links the wave to a bug in one Lightning client. The figure can also understate it, since a theft that nobody punished looks like an ordinary close.

### One Machine, Many Identities

Suppose a rollup decides to pay for attention. It registers identities, tests them and rewards those that pass. An operator who has run the chain *once* can answer for fifty identities. You wanted fifty independent checkers and bought one with fifty names.

*One Node, Two Roles* (October 2026, mostly Offchain Labs authors) works out how far this goes. Let $c$ be the cost of running the node and $d_a$ the extra cost of each identity. One identity per operator can be stable only if the number of paid operators $A$ satisfies

$$
A \;\le\; 1 + \frac{2 d_a}{c}
$$

**In plain English:** if extra names are cheap next to the node, everyone splits. To get many separate operators, each name has to be expensive in its own right.

**Worked example (the paper's).** The pool is \$90 an hour, shared by 30 identities, so \$3 each. The node costs \$1.00 and each identity \$0.91.

- One identity: $3 - 1 - 0.91 = \$1.09$ profit.
- Two identities: $6 - 1 - 1.82 = \$3.18$ profit.

Everyone has reason to double up, and the same 30 identities can end up as 15 operators. With these costs the bound gives $1 + 1.82 = 2.8$, so at most two operators. On cheaper self-hosted machines, at \$0.41 an hour, it is five.

The authors' tool is a proof that must be made separately for each key and can't be shared, with a cost that the designer can raise. Longer proofs push the bound to about 29. Another way is to let the pool shrink once more than the target number sign up. This is a strange kind of security spending: the work is wasteful on purpose, since waste is what separates one person from thirty.

### The Designs Side by Side

| Design | Pays when nobody cheats? | Shows that the checker computed? | Shows that it could dispute? | In use |
|---|---|---|---|---|
| Truebit forced errors | Yes, by jackpot | Yes | Partly: it has to challenge | Not in any large rollup I found |
| Attention challenge (Felten) | Avoids a fine | Yes | No | Proposed in 2019. I found no deployment |
| RAT | Avoids a fine | Only the state tree | No | Proof of concept on the OP Stack |
| Proof of Diligence | Yes, by lottery | Not fully | No | Ran on test networks |
| Proof of custody | Avoids slashing | Yes, for data | Not relevant | Not in Ethereum today |
| Polkadot approval checks | No separate pay. A no-show brings in others | Only when checkers disagree | Yes, disputes are built in | Yes |
| OP Stack bonds | No | No | Only in a real dispute | Yes |
| BoLD 1% and refunds | Only the proposer's capital | No | Only in a real dispute | Yes |
| Lightning altruist towers | No | No | Only in a real breach | Yes |

The bottom three rows guard the optimistic systems that hold real money today, and they give no signal until something goes wrong.

## ***Where It Is Now***

---

*As of December 26, 2026: validation on the largest optimistic rollups is open to anyone, the paid part goes to locked capital, and the main direction is to need fewer watchers through validity proofs instead of paying more of them.*

**Who actually watches**

| System | Who is expected to watch | What they are paid |
|---|---|---|
| **Arbitrum One** | Every node runs in `watchtower` mode by default. It raises an alert and takes no action on-chain. The Foundation acts as a proposer with DAO money | Nothing for watching. Capital cost for an outside proposer, 1% of confiscated funds in a dispute |
| **OP Mainnet and OP Stack chains** | The docs say that chain operators run at least one challenger, and anyone else may | The loser's bonds |
| **Base** | Base runs its own challenger as a backstop. Anyone with a valid ZK proof can challenge | The proposer's 0.05 ETH bond |
| **Lightning** | You, or a free tower | Usually nothing |

- **Arbitrum had to fund the first one.** The Foundation asked the DAO for 5,134 ETH in 2024, because without an incentive "the ArbitrumDAO holds the risk that no entity will fulfill the role" ([proposal](https://forum.arbitrum.foundation/t/aip-funds-to-bootstrap-the-first-bold-validator/24506)). Of that, 4,234 ETH was for bonds, 500 for other proposers' fees and 400 for gas. BoLD's own proposal says that there are "no protocol level incentives" for taking part in validation ([AIP](https://forum.arbitrum.foundation/t/aip-bold-permissionless-validation-for-arbitrum/23232)). BoLD went live on February 12, 2025 ([The Block](https://www.theblock.co/news/ecosystems/2025-02-12-offchain-labs-releases-arbitrum-bold-on-mainnet-for-permissionless-validation-340278)).
- **An alert isn't a defence.** A default Arbitrum node will tell its owner that something is wrong. Stopping it takes 555 and 79 ETH in challenge bonds, though pooling contracts let people share. The step from "noticed" to "disputed" is the expensive one.
- **Base says it openly.** Explaining why it changed its proof system, its docs say that "if challengers cannot fund every dispute, an incorrect state can finalize", and that "centralized guardrails reduce that risk today" ([docs](https://docs.base.org/upgrades/azul/proofs)). With ZK proofs, a challenger sends one proof and doesn't have to outlast an opponent's bonds.
- **One real case.** On April 1, 2024, a problem in the sequencer of Kroma, a small rollup, produced a wrong result. Twelve challengers filed, and one proof succeeded and removed it. A survey later that year called it "the only successful challenge case known on the mainnet so far" ([2077 Research](https://research.2077.xyz/the-state-of-fraud-proofs-in-ethereum-l2s)). Kroma gave half of its gas fees to the validators who posted results. It closed on June 30, 2025 ([ETHBEAT](https://ethbeat.org/layer2s/projects/kroma)). I found no later case on a large rollup.
- **Bitcoin bridges inherit the problem.** BitVM2 bridges also assume one honest challenger at all times, and a challenger must first put up collateral for the operator's costs. The design lets many people chip in. A full dispute run on Bitcoin's main network in June 2025 took 7 hours 36 minutes and cost 14.9 million satoshis, about 0.15 BTC ([Woll et al., USENIX Security 2026](https://www.usenix.org/system/files/conference/usenixsecurity26/sec26_prepub_woll.pdf)).
- **The exit from the problem.** On August 20, 2026, Arbitrum announced ZK settlement: a validity proof plus a committee's agreement confirms a result in hours, and the dispute game stays underneath for when no proof arrives. There is no date, and it needs a DAO vote ([Arbitrum](https://blog.arbitrum.io/zk-settlement-is-coming/)). A proof is checked by a contract, which can't get bored. The question then moves to who produces the proof; see [[Proving Markets and Prover Incentives]].
- **Truebit's own ending** had nothing to do with verifiers. In January 2026 an attacker took about \$26 million through a pricing flaw in an old, closed-source token contract ([Halborn](https://www.halborn.com/blog/post/explained-the-truebit-hack-january-2026)). A contract whose source nobody outside could read ran for five years before someone looked closely enough.

## ***Trade-offs & Open Problems***

---

*Every fix pays for something that can be measured, and what you want is vigilance, which can't. Keep asking which of the four steps a payment really covers.*

- **Silence can't be read.** No disputes in two years fits a healthy system and an unwatched one equally well. Only planted errors, attention tests or published drills can tell them apart, and I found no large rollup that publishes any of them.
- **Tests measure computing, not fighting.** A node can pass every attention test with an outdated prover, an empty wallet or no staff on a Sunday. RAT's authors cite Kroma's 2024 trouble as an example of what their test wouldn't catch. A live drill on a test network covers more, and is closer to [[Fault Injection and Chaos Engineering|chaos engineering]] than to game theory.
- **Small bounty or big bounty.** A large one starts a race, pays builders and tempts a cheater to challenge itself. A small one leaves only watchers with their own reasons. Burning part of the bond helps with the first problem and makes the second worse.
- **Real watchers aren't the ones in the models.** Exchanges, bridges, [[Intent-Based Interop and Solvers|solvers]] and custodians run nodes anyway, because they need the data and have money at risk. For them $C$ is close to zero and $L$ is large, so the dilemma mostly disappears. The open question is whether their interest lines up with everyone else's. A solver that spots a bad state root might simply stop filling orders and withdraw first (my reading).
- **Shared software, shared blindness.** Ten watchers running the same client have the same bug. The reward schemes count operators, and none I read counts *implementations*.
- **Very rare and very large.** All of these formulas use averages. A theft that happens once in ten years and takes everything is badly described by its average cost, and it is the case that matters.
- **Paying for attention may never be worth it.** If validity proofs become cheap enough, the money is better spent on removing the need for watchers. The dilemma will stay for questions no proof can settle, such as [[Prediction Market Resolution|who won an election]].

**Choosing a design**

| If you have... | Then consider... |
|---|---|
| A bonded set of checkers who sign things | Making blind signatures dangerous (custody-style), or drafting by lottery |
| Open participation and fees to spend | Random attention tests, with a real cost per identity |
| A few large holders who need the data anyway | Making it easy for them to dispute: pooled bonds, gas refunds, tested software |
| Users who go offline | A hired tower with a deposit and signed receipts |
| Work that can be proved cheaply | A validity proof, with watchers as the fallback |

## ***Resources***

---

*Start with Felten's two short posts, then the 2023 paper for the arithmetic. The Truebit paper is the best read on how such schemes get gamed.*

**The problem**

- [Demystifying Incentives in the Consensus Computer](https://eprint.iacr.org/2015/702) (Luu et al., CCS 2015): where the name comes from. I read the abstract and [NUS's account](https://www.comp.nus.edu.sg/features/the-dilemma-that-shook-the-blockchain-world-a-decade-on/).
- [The Cheater Checking Problem](https://medium.com/offchainlabs/the-cheater-checking-problem-why-the-verifiers-dilemma-is-harder-than-you-think-9c7156505ca1) (Felten, Sep 4, 2019): the threshold in one page.
- [Incentive Schemes for Rollup Validators](https://arxiv.org/pdf/2308.02880) (Mamageishvili and Felten, Aug 2023): the equilibrium and the effect of more validators.
- [Incentive Non-Compatibility of Optimistic Rollups](https://arxiv.org/pdf/2312.01549) (Landis).
- [bitcoin.org on the July 2015 forks](https://bitcoin.org/spv-mining).
- [Ferguson and Melolidakis on the inspection game](https://www.math.ucla.edu/~tom/papers/inspection.pdf): history since Dresher.

**Mechanisms**

- [Truebit](https://arxiv.org/pdf/1908.04756) (Teutsch and Reitwießner, 2017): forced errors, jackpots, attacks on both.
- [How attention challenges solve the verifier's dilemma](https://medium.com/offchainlabs/cheater-checking-how-attention-challenges-solve-the-verifiers-dilemma-681a92d9948e) and [How not to solve it](https://medium.com/offchainlabs/how-not-to-solve-the-verifiers-dilemma-e5fb1af49661) (Felten, Sep 2019).
- [Randomized Attention Test](https://arxiv.org/pdf/2505.24393) (Lee and Bak, 2025), [Proof of Diligence](https://arxiv.org/pdf/2402.07241) (Sheng et al., AFT 2024), [It Takes Two](https://arxiv.org/html/2406.01794) (Zhao, Chen and Zhou).
- [One Node, Two Roles](https://arxiv.org/html/2610.12220) (Anchuri et al., Oct 2026): paying for attention without paying for copies, with Arbitrum One prices.
- [(Im)possibility of Incentive Design for Challenge-based Protocols](https://arxiv.org/pdf/2512.20864) (Lee, Nguyen and Lee, Dec 2025).
- [Proofs of custody](https://dankradfeist.de/ethereum/2021/09/30/proofs-of-custody.html) (Feist, 2021); [Polkadot's approval process](https://developers.polkadot.com/wiki/learn/learn-parachains-protocol/) and the [validator rewards draft](https://paritytech.github.io/RFCs/proposed/0000-rewards.html).

**Production rules**

- Arbitrum: [economics](https://docs.arbitrum.io/how-arbitrum-works/bold/bold-economics-of-disputes), [FAQ](https://docs.arbitrum.io/how-arbitrum-works/bold/bold-faq), [service fee](https://docs.arbitrum.foundation/arbitrum-bold-economics/bold-reimbursing-service-fees), [ZK settlement](https://blog.arbitrum.io/zk-settlement-is-coming/).
- OP Stack: [bond incentives](https://specs.optimism.io/fault-proof/stage-one/bond-incentives.html), [running a challenger](https://docs.optimism.io/use-cases/run-a-fault-proof-challenger), [op-challenger](https://docs.optimism.io/op-stack/components/op-challenger). Base: [proofs](https://docs.base.org/upgrades/azul/proofs).
- ETHBEAT pages for [Arbitrum One](https://ethbeat.org/layer2s/projects/arbitrum), [OP Mainnet](https://ethbeat.org/layer2s/projects/op-mainnet) and [Base](https://ethbeat.org/layer2s/projects/base).

**Watchtowers**

- [PISA](https://www.cs.cornell.edu/%7eiddo/pisa.pdf) (McCorry et al., 2018); [Cerberus Channels](https://www.research-collection.ethz.ch/entities/publication/7d4dbcf0-21d9-420a-a0bf-fbdaf27ec1ab) (FC 2020, abstract only); [LND's watchtower docs](https://github.com/lightningnetwork/lnd/blob/master/docs/watchtower.md).
- [What Does It Cost to Force-Close a Lightning Channel?](https://arxiv.org/html/2611.16311) (Kumar, 2026): 974,000 closes, the best data on penalties.
- [Lightning watchtower economics](https://www.spark.money/research/lightning-watchtower-economics-incentive-design) (Spark, Dec 2026): a useful survey from a company with a competing product.
- [BitMEX's 2019 count](https://bitcoinmagazine.com/technical/bitmex-research-confirms-lightning-justice-works), 241 penalties, many of them probably tests.

**Not confirmed**

- The exact cause of the Kroma incident. 2077 Research blames the sequencer's view of Ethereum. The RAT paper calls it a virtual machine misconfiguration. Kroma's own post couldn't be read.
- Whether Arbitrum's 1% covers the 3,600 ETH assertion bond as well. The docs say "confiscated funds", and the original proposal says "challenge bonds". If it does, the bounty is about 42 ETH.
- Whether any outside proposer has collected Arbitrum's service fee.
- "No deployment" and "no later case" mean that searches turned up none, not that none exists.

## ***Related Notes***

---

*Where watchers are assumed, who judges when they speak up, and what replaces them.*

- [[Optimistic Oracles and Challenge Windows]] — the systems that depend on watchers, and how long they need.
- [[Prediction Market Resolution]] — disputers who do earn a living, and what they pay attention to.
- [[Subjective Slashing and Dispute Resolution]] — who decides once a watcher objects.
- [[Bribery and Commitment Attacks on Consensus]] — paying a watcher to stay quiet, and rewards that make this expensive.
- [[Rollup Escape Hatches and Forced Inclusion]] — another safety net that is rarely tested.
- [[Restaking and Shared Security]] — a source of deposits for paid watchers.
- [[Proving Markets and Prover Incentives]] — paying for proofs, the alternative to paying for attention.
- [[Data Availability Sampling]] — what covers the case that proof of custody can't.
- [[Accountability and BFT Forensics]] — faults that prove themselves once somebody looks.
- [[Validator Reward Design and Anti-Correlation Penalties]] — paying for duties on Ethereum.
- [[Failure Models]] — where "at least one honest node" sits among fault assumptions.
- [[Onchain Threat Monitoring and Shared Blocklists]] — watching for attacks as a business.
- [[Fault Injection and Chaos Engineering]] — planted failures in ordinary systems.
- [[Backup and Point-in-Time Recovery]] — the everyday version of a check that nobody runs.
- [[Rational Fault Tolerance]] — committees that skip the check, and protocols designed so that honest work pays.
- [[Peer Prediction and Truthful Reporting]] — paying checkers by comparing their reports, how shared shortcuts and coalitions beat it, and why a few planted cases are often the better buy.
