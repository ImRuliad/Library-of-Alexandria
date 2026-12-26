---
aliases:
  - Peer Prediction
  - Bayesian Truth Serum
  - Proper Scoring Rules
  - Information Elicitation Without Verification
  - Schelling Point Oracles
tags:
  - distributed-systems
  - foundations
  - game-theory
  - mechanism-design
  - incentives
  - oracles
  - sybil-resistance
status: complete
sources:
  - https://apps.dtic.mil/sti/pdfs/ADA459827.pdf
  - https://nmiller.web.illinois.edu/documents/research/elicit.pdf
  - https://stafforini.com/works/prelec-2004-bayesian-truth-serum/
  - https://nel.mit.edu/wp-content/uploads/2016/10/creating-truth-telling.pdf
  - https://arxiv.org/pdf/1401.3451
  - https://econcs.seas.harvard.edu/resource/witkowskiaaai12pdf
  - https://arxiv.org/pdf/1303.0799.pdf
  - https://econcs.seas.harvard.edu/resource/gaoec14pdf
  - https://blog.ethereum.org/2014/03/28/schellingcoin-a-minimal-trust-universal-data-feed
  - https://arxiv.org/pdf/1603.03151
  - https://arxiv.org/pdf/1603.07319
  - https://arxiv.org/pdf/1606.07042
  - https://arxiv.org/pdf/1911.00272
  - http://www.arisfilosratsikas.com/papers/decentralized_oracles.pdf
  - https://www.ijcai.org/proceedings/2020/18
  - https://www.eecg.toronto.edu/~veneris/BRAINS20202.pdf
  - https://arxiv.org/html/2406.01794v5
  - https://arxiv.org/pdf/2409.07277
  - https://arxiv.org/html/2601.20299v1
  - https://arxiv.org/pdf/2608.25267
  - https://arxiv.org/abs/2609.20789
  - https://pith.science/paper/2609.20789
  - https://arxiv.org/pdf/2610.35888
  - https://arxiv.org/pdf/2611.08366
  - https://arxiv.org/html/2612.14735v1
  - https://neurips.cc/virtual/2026/poster/155068
  - https://www.bittensor.com/docs/internals/consensus
  - https://www.bittensor.com/docs/guides/validating
  - https://guides.learnbittensor.org/learn/weight-copying-in-bittensor
  - https://guides.learnbittensor.org/concepts/commit-reveal
  - https://medium.com/flarenetwork/flare-analytics-report-02-reviewing-the-impact-of-the-secondary-ftso-reward-band-74f26acc188
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Paying for Honest Forecasts|Paying for Honest Forecasts]]
    - [[#One Example for the Whole Note|One Example for the Whole Note]]
    - [[#Paying for Agreement, and Why It Fails|Paying for Agreement, and Why It Fails]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Peer Prediction: Score the Forecast, Not the Match|Peer Prediction: Score the Forecast, Not the Match]]
    - [[#Bayesian Truth Serum: Surprisingly Common Answers|Bayesian Truth Serum: Surprisingly Common Answers]]
    - [[#Many Tasks: Subtract the Agreement You Get for Free|Many Tasks: Subtract the Agreement You Get for Free]]
    - [[#Determinants: Truth as the Dominant Choice|Determinants: Truth as the Dominant Choice]]
    - [[#Numbers Instead of Labels: CRPS Oracles|Numbers Instead of Labels: CRPS Oracles]]
    - [[#Side by Side|Side by Side]]
    - [[#Cheap Signals|Cheap Signals]]
    - [[#Coalitions and Sybils|Coalitions and Sybils]]
    - [[#When the Answer Itself Is Worth Money|When the Answer Itself Is Worth Money]]
    - [[#Mixing In a Little Ground Truth|Mixing In a Little Ground Truth]]
    - [[#What Networks Run Instead|What Networks Run Instead]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Some answers can never be checked, or cost too much to check. Peer prediction pays people by comparing their answers with each other, in a way that makes honesty the best reply to honesty. It is a good way to pay for effort and a poor way to guard a large prize.*

- **Paying for agreement isn't enough.** If you saw something unusual, you expect others to disagree with you, so matching them means hiding it.
- **The fix is to score what your answer implies about others.** In *peer prediction*, your report is turned into a forecast of a peer's report, and the forecast is graded. An honest report gives the best forecast.
- **Later versions need less knowledge.** *Bayesian truth serum* asks each person to predict the crowd. *Multi-task* methods subtract the agreement you would get by chance. *DMI* makes truth a dominant strategy with twice as many tasks as there are possible answers.
- **Honesty is an equilibrium, not the only one.** In the basic versions, everyone giving the same lazy answer can pay more. In a 2014 experiment, players paid by peer prediction mostly drifted away from the truth, and players paid a flat fee mostly told it.
- **Three things break it:** a shared signal that is cheaper than the real one, a coalition or one operator behind many identities, and outside money that depends on the answer.
- **Where it is now (Dec 26, 2026).** I found no large production oracle that pays by peer prediction. Networks pay for closeness to a stake-weighted median and lean on deposits. The active research is about language models, as raters and as the ones being rated.

## ***The Problem***

---

*Consensus makes nodes agree. It doesn't make what they agree on true, and for some questions no node can prove anything.*

[[Byzantine Fault Tolerance]] works because a bad message can be recognized. Signatures don't match, two votes conflict, or a block fails when it is re-executed. Many useful questions have no such test:

- Was this storage node reachable at 14:05?
- Is this model's answer any good?
- What was the price of ETH a second ago, across all exchanges?
- Did this validator censor a transaction, or was its network slow?

The usual answers each cover a part. [[Optimistic Oracles and Challenge Windows]] accept a claim unless someone disputes it, which needs a disputer who knows better. [[Subjective Slashing and Dispute Resolution]] sends the question to a jury or a fork. [[Verifier's Dilemma and Watcher Incentives]] plants known errors to see who is paying attention.

All of them end with people reporting what they saw. This note is about the layer underneath: **how do you pay a reporter so that telling you what they saw is their best move, when you will never learn whether it was right?**

## ***Foundations***

---

*Two ideas carry the rest. When the truth does come out, there are payments that make honest forecasting optimal. When it doesn't, paying for agreement looks like a substitute and isn't.*

### Paying for Honest Forecasts

Start with the easy case. You ask someone for the chance of rain, and tomorrow you find out. How do you pay them so that they give their real belief?

A **scoring rule** pays $S(p, x)$ for forecast $p$ when $x$ happens. It is **strictly proper** if your expected payment is highest only when you report exactly what you believe ([Gneiting and Raftery](https://apps.dtic.mil/sti/pdfs/ADA459827.pdf)). Three common ones:

| Rule | Pays | Notes |
|---|---|---|
| **Quadratic** (Brier, 1950) | $1 - (p - x)^2$ for a yes/no event, $x \in \{0,1\}$ | Bounded, easy to put in a contract |
| **Logarithmic** (Good, 1952) | $\log p(x)$ | Minus infinity if you called something impossible and it happened |
| **CRPS** | Compares a whole distribution with one number | For prices, temperatures and other quantities |

**Worked example.** You believe rain is 70% likely, under the quadratic rule.

- Say 70%: expected pay is $0.7(1 - 0.09) + 0.3(1 - 0.49) = 0.79$.
- Say 100% to look confident: $0.7(1) + 0.3(0) = 0.70$.

**In plain English:** exaggerating wins a little when you are right and loses more when you are wrong. A linear rule, such as paying $p$ if it rains and $1-p$ if it doesn't, isn't proper: it would push you to say 100%.

All this needs $x$. The rest of the note is about what to do without it.

### One Example for the Whole Note

A storage network hires checkers to say whether a node is *good* or *bad*. (The numbers are mine, and so are all calculations from this example.)

- 5% of nodes are bad.
- A checker who does the work sees the right answer 90% of the time, independently of the others.

Suppose you do the work and see **bad**. Two facts follow from Bayes' rule:

| You saw | Chance the node is bad | Chance a random other checker also saw bad |
|---|---|---|
| Nothing yet | 5% | 14% |
| Bad | 32% | **36%** |
| Good | 1% | **10%** |

Look at the last column. Seeing *bad* makes it *more* likely than before that others saw bad (36% against 14%), and still *less than half* likely. Every mechanism here uses the first fact. The naive one is wrecked by the second.

### Paying for Agreement, and Why It Fails

The obvious scheme is to pay \$1 when two checkers match. You saw *bad*. If the other checker is honest:

- Report *bad*: you match 36% of the time.
- Report *good*: you match 64% of the time.

So you lie. Rare, important observations are exactly the ones that get hidden. And if everyone always says *good*, nobody has to run a check at all, and everyone matches 100% of the time.

This scheme is called **output agreement**. Its hope is a **Schelling point**: with no way to talk, people settle on the answer that stands out, and the truth stands out. That works when most people see the same thing, such as a public price. It fails when honest people often see different things.

## ***How We Got Here***

---

*Economists and psychologists built the theory to grade product reviews and opinion surveys. Blockchains rediscovered the simplest version in 2014, and language models have now made the subject urgent again.*

```mermaid
timeline
    title Paying for answers nobody can check
    1950 : Quadratic scoring rule (Brier)
    2004 : Bayesian truth serum (Prelec)
    2005 : Peer prediction (Miller, Resnick, Zeckhauser)
    2009 : Collusion bounds (Jurca, Faltings)
    2012 : Truth serum for three or more people
    2013 : Many tasks, chance agreement subtracted (Dasgupta, Ghosh)
    2014 : Lab test goes badly : SchellingCoin (Buterin)
    2016 : Correlated agreement : Cheap-signal critique
    2019 : DMI, truth as dominant strategy
    2020 : Oracles with outside incentives to lie
    2024 : Peer prediction for blockchain verifiers
    2026 : Language models as raters and as rated
```

- **2004 and 2005: two founding ideas.** Drazen Prelec publishes a survey method that rewards answers "more common than collectively predicted" ([abstract](https://stafforini.com/works/prelec-2004-bayesian-truth-serum/)). A year later, Miller, Resnick and Zeckhauser publish *peer prediction*, aimed at online reviews ([paper](https://nmiller.web.illinois.edu/documents/research/elicit.pdf)).
- **2009 to 2013: practical versions.** Work on coalitions, small groups and many tasks removes assumptions one at a time.
- **2014: two reality checks.** A lab experiment finds that people don't settle on the truthful equilibrium. The same year Vitalik Buterin proposes *SchellingCoin*, which pays anyone whose price report lands between the 25th and 75th percentile ([post](https://blog.ethereum.org/2014/03/28/schellingcoin-a-minimal-trust-universal-data-feed)). That is output agreement with a tolerance band.
- **2016: the sharpest objection.** Gao, Wright and Leyton-Brown argue that if raters can coordinate on anything cheaper than the real work, comparing raters with each other makes matters worse ([paper](https://arxiv.org/pdf/1606.07042)).
- **2024 to 2026: new raters.** Blockchain verifiers, then language models. A model is a rater that can be copied at will, and that shares its habits with every other copy of itself.

## ***How It Works***

---

*First five designs, each removing a weakness of an earlier one, then what breaks them and what networks run instead. The common trick is to pay for information about your peers and not for looking like them.*

### Peer Prediction: Score the Forecast, Not the Match

The center knows the statistics in the table above. When you report *bad*, it doesn't ask whether your peer said *bad*. It computes the forecast your report implies, "36% chance the peer says bad", and pays you by a proper scoring rule on that forecast. The authors put it this way: the score "is based on the updated beliefs about the next signal, not simply matching a rater's report to the next one" ([paper](https://nmiller.web.illinois.edu/documents/research/elicit.pdf)).

**Worked example**, quadratic rule, peer honest:

| You saw | Report *bad* (forecast 36%) | Report *good* (forecast 10%) |
|---|---|---|
| Bad | **0.770** | 0.707 |
| Good | 0.843 | **0.906** |

Honesty wins in both rows. If you saw *bad*, then "36%" really is your best forecast of your peer, and a proper rule pays best for the best forecast. You are rewarded for the *information* in your report.

Two costs come with it:

- **The center must know the statistics.** It needs the base rate and the accuracy, and all raters must agree with it on them.
- **Silly equilibria survive, and pay more.** If everybody always says *good*, each earns 0.989 on every task. Honest checkers earn 0.887 on average. Kong, Ligett and Schoenebeck note the general problem: "typically, the truth-telling equilibrium does not have the highest expected payoff". They redesign the payments so that it does, for yes/no signals and enough raters, and show that this is impossible with only two ([paper](https://arxiv.org/pdf/1603.07319)).

### Bayesian Truth Serum: Surprisingly Common Answers

What if the center knows nothing? Then ask each person two questions: *what is your answer?* and *what share of people will give each answer?*

An answer earns an information score:

$$
\text{info}(k) = \log \frac{\bar{x}_k}{\bar{y}_k}
$$

where $\bar{x}_k$ is the share who gave answer $k$ and $\bar{y}_k$ is the (geometric) average of the shares that people predicted. Predictions are graded separately, by a log rule.

**Worked example.** 30% say they saw problems with a provider. The crowd had predicted 20%. "Problems" scores $\log(0.30/0.20) = +0.41$. "No problems" was given by 70% and predicted at 80%, so it scores $\log(0.70/0.80) = -0.13$. The minority answer wins.

**Why honesty pays.** Your own experience shifts your guess about others. If you hit problems, you think problems are more common than people who didn't. So you expect the average person to *underestimate* your answer, and an underestimated answer is what scores.

It has limits. The original proof needs a very large crowd. With three people, Witkowski and Parkes give a case where honesty expects $-0.45$ and lying $+0.30$. Their *robust* version works for any group of three or more on yes/no questions ([AAAI 2012](https://econcs.seas.harvard.edu/resource/witkowskiaaai12pdf)). It also asks people for probabilities, which many find hard.

It does seem to work on humans who get feedback. Weaver and Prelec asked people which items they recognized and slipped in invented ones. Claims to know the fakes fell from 20% to 14% in one study and from 24% to 13% in another ([paper](https://nel.mit.edu/wp-content/uploads/2016/10/creating-truth-telling.pdf)).

### Many Tasks: Subtract the Agreement You Get for Free

Distributed systems rarely ask one question. A checker rates hundreds of nodes, and that gives a better tool: compare agreement on the *same* task with agreement across *different* tasks ([Dasgupta and Ghosh, 2013](https://arxiv.org/pdf/1303.0799.pdf)).

$$
\text{pay} = \Pr[\text{match on the same task}] - \Pr[\text{match on unrelated tasks}]
$$

**In plain English:** always saying *good* makes you match on the same node, and also on unrelated ones. The difference is zero. You only earn when your answers move together with your peer's *because you looked at the same thing*.

**Worked example.** Two honest checkers match on the same node 82.0% of the time. On unrelated nodes they match $0.14^2 + 0.86^2 = 75.9\%$ of the time. The pay is 0.061.

| Strategy, everyone using it | Pay |
|---|---|
| Honest work | **0.061** |
| Always *good* | 0 |
| Independent coin flips | 0 |
| Everyone swaps the labels | 0.061 |

If you saw *bad* and your peer is honest, reporting it is now worth $0.357 - 0.14 = +0.217$ and hiding it $-0.217$. The rare observation has become the valuable one.

With more than two possible answers, some different answers go together (*slow* and *unreachable*, say). **Correlated agreement** (Shnayder and others, 2016) handles this by paying for any pair of answers that co-occur more than chance. No strategy beats truth in expectation, and no lazy strategy ties it ([paper](https://arxiv.org/pdf/1603.03151)). It needs to know which pairs go together, or to learn it from the reports.

### Determinants: Truth as the Dominant Choice

So far truth is a best reply *if the others are truthful*. Yuqing Kong's **DMI** mechanism drops that condition ([2019](https://arxiv.org/pdf/1911.00272)).

Split the shared tasks into two halves. For each half, count how often you said $c$ while your peer said $c'$, and put the counts in a table $M$. Then:

$$
\text{pay} = \det(M_1)\cdot\det(M_2)
$$

**In plain English:** for a yes/no question the determinant is (both yes × both no) − (yes/no × no/yes). It is zero when the answers are unrelated and grows as they line up. Any garbling of your own reports multiplies it by a number of size at most one, *whatever your peer is doing*. So distorting your answers can only shrink your pay or leave it as it was.

It needs only $2C$ tasks for $C$ possible answers, so **four** tasks for good/bad, and no knowledge of the statistics.

**Worked example** (simulated, four tasks, matching the formula). Honest work pays 0.0037 on average. If one checker flips a fifth of its answers at random, its pay falls to 0.0013, or 36% of that. Constant answers pay 0. Swapping *good* and *bad* throughout pays the full 0.0037.

The assumptions left are that tasks look alike in advance, and that each rater uses the same strategy on all of them. The last line of the example is a limit that no such method escapes: counts of agreement can't tell a language from its mirror image.

### Numbers Instead of Labels: CRPS Oracles

Prices and sensor readings aren't labels, and two honest readings never match exactly. The **continuous ranked probability score** handles this. A report is a bell curve, "100, give or take 2", and the score is how far that curve is from a peer's number. If the curve is a single point, CRPS is just the absolute error ([Gneiting and Raftery](https://apps.dtic.mil/sti/pdfs/ADA459827.pdf)).

**Worked example** (penalty, lower is better; the peer's number really is spread around 100 by 2):

| Report | Average penalty |
|---|---|
| 100 ± 2, honest | **1.13** |
| 100 ± 1, overconfident | 1.22 |
| 100 ± 4, vague | 1.31 |
| 103 ± 2, shifted | 2.29 |

So it rewards honest *uncertainty* too, which a median band can't do.

An October 2026 paper by Song and others builds an oracle on this for carbon credits, and finds that honest reporters aren't enough ([arXiv 2610.35888](https://arxiv.org/pdf/2610.35888)). The landowner can wet or dry the soil before anyone measures. Every sensor then tells the truth about a staged scene. Their answer is to use sensors that react *differently* to the trick.

**Worked example** (mine, noise left out). True carbon is 50. The owner's trick adds 10 to a sensor of sensitivity 1.0, and 2 to one of sensitivity 0.2. The readings are 60 and 52. Two equations, $50$ and $10$ as the only solution, so both the truth and the trick are exposed. If both sensors had sensitivity 1.0, they would read 60 and 60, which looks exactly like honest soil at 60.

The paper proves that this difference is not just helpful but necessary: with equal sensitivities, no rule based only on the reports can deter the owner. It is the same lesson as client diversity or independent failure domains ([[Failure Models]]). **Ten copies of one sensor are one sensor.**

The evidence is early. The tampering was simulated, detection is weak (29% of cases when the manipulation doubles the value, at a 5% false-alarm rate), and there is no contract yet.

### Side by Side

| Design | Must be known in advance | What reporters give | Truth is | Lazy "everyone says the same" |
|---|---|---|---|---|
| **Output agreement**, median bands | Nothing | An answer | Best reply only if the crowd likely saw the same | Pays the most |
| **Peer prediction** (2005) | Base rates and accuracies | An answer | Best reply to truth | Can pay more than truth |
| **Bayesian truth serum** (2004) | Nothing, but a large crowd | An answer and a forecast | Best reply to truth | No surprise, so no information score |
| **Agreement minus chance** (2013) | Nothing for yes/no, but several tasks | Answers | Best reply to truth, and pays the most | Pays 0 |
| **Correlated agreement** (2016) | Which answers go together | Answers | Best reply; nothing pays more | Pays 0 |
| **DMI** (2019) | Nothing, but $2C$ similar tasks | Answers | Dominant | Pays 0 |
| **CRPS peers** (2026) | Sensor noise and sensitivities | A number and its spread | Best reply to truth | Not analyzed in general |

### Cheap Signals

*Every proof above says "among strategies of this kind". Real attackers use a cheaper signal, extra identities or outside money. The next three sections are the ones to check before using any of this in a protocol.*

Pay for correlation and you get correlation, from whatever source is cheapest. Checkers who should probe a node can look at its hosting provider. Peer reviewers can look at the length of a paper. If all of them use the same shortcut, their answers move together perfectly.

**Worked example.** All checkers derive the answer from a hash of the node's ID, which gives a shared fair coin. They match on the same node 100% of the time and on unrelated nodes 50% of the time. The pay is **0.5, eight times what honest work earns**, for no work and no information.

Subtracting chance agreement doesn't help, because this isn't chance. Gao, Wright and Leyton-Brown argue the problem "is unavoidable whenever agents are able to coordinate using low-cost signals" ([paper](https://arxiv.org/pdf/1606.07042)).

Bittensor shows it live. Its validators score AI services and earn more when their scores match the stake-weighted consensus. The cheapest signal is *the other validators' published scores*. Copiers "historically earned better vtrust and dividends per TAO" than those doing the work ([docs](https://www.bittensor.com/docs/guides/validating)). The defense is commit-reveal: scores stay encrypted until a later round, so a copier has only old ones. The docs are open about the limit: it "only defends a subnet whose rankings actually change". If the right answer today is the same as yesterday's, a stale copy is a correct copy.

### Coalitions and Sybils

A coalition brings its own cheap signal, a private agreement.

**Worked example.** Take 20 checkers, each scored against a random other one with chance agreement subtracted. A group of $k$ follows a shared secret coin and the rest work honestly.

| Group size | Pay per member | Pay if they had worked |
|---|---|---|
| 3 of 20 | 0.053 | 0.061 |
| 4 of 20 | **0.079** | 0.061 |
| 6 of 20 | **0.132** | 0.061 |
| 10 of 20 | **0.237** | 0.061 |

The break-even is $\frac{k-1}{19} \times 0.5 = 0.061$, so about 17% of the seats. That is far below the third that [[Byzantine Fault Tolerance]] allows, and the group did no work. The threshold falls further when the honest signal is weaker.

Better-designed payments do better. Jurca and Faltings compute them case by case ([JAIR 2009](https://arxiv.org/pdf/1401.3451)):

| Colluders | Can payments stop them? |
|---|---|
| Up to about a third, no side payments | Yes, "almost for free" |
| Up to half, different roles, no side payments | Yes in more than 95% of their random test cases |
| Over half, same conditions | Truth can't be made their dominant strategy |
| Everyone, sharing the money | No |
| One operator with all identities but one | Possible in their model, but simulated cost grows exponentially past half |

The last row is the Sybil case, and it assumes that the center knows the statistics and has the budget. In open networks the identities themselves must cost something, which is why these systems are weighted by stake.

Stake weighting brings its own bind. If rewards are proportional to stake, splitting changes nothing. If small stakes get extra *weight*, splitting pays. One 2020 oracle design gives votes less than proportional weight and rewards *more* than proportional, so that large holders can't dominate and splitting loses money. Its authors support this with worked examples and not with a proof ([paper](https://www.eecg.toronto.edu/~veneris/BRAINS20202.pdf)).

### When the Answer Itself Is Worth Money

All the proofs assume that reporters care only about the payment. An oracle's reporters often hold a position in the outcome.

Let $G$ be the honest score minus the lying score, $\alpha$ the dollars paid per point, and $V$ what the lie earns elsewhere. Truth holds only if

$$
\alpha \, G > V
$$

**Worked example.** In the agreement-minus-chance scheme, a checker who saw *bad* has $G = 0.217 - (-0.217) = 0.434$. If hiding it is worth \$10,000, then $\alpha$ must be above about \$23,000 per point, *on every question where such an offer might exist*.

Goel, Filos-Ratsikas and Faltings study such a case: users report whether a provider broke its service agreement, and get refunds if it did, so everybody gains from saying it did ([IJCAI 2020](https://www.ijcai.org/proceedings/2020/18), [preprint](http://www.arisfilosratsikas.com/papers/decentralized_oracles.pdf)).

- **Good news:** one reporter among $n$ moves the outcome only a little, so the side payment has to beat about $1/n$ of the refund and not all of it (more if your observation says little about what others saw). Truth then becomes an equilibrium at a modest price.
- **Bad news:** everybody lying is still an equilibrium, and it can't be made less profitable than truth without a loss to the platform. Adding a known share of honest reporters removes it in their model.

That $1/n$ is lost when votes can be bought or one party holds many. Then the attacker weighs the *whole* prize against the reporters' payments, which is the subject of [[Bribery and Commitment Attacks on Consensus]] and of [[Prediction Market Resolution#What a Vote Can Secure|what a vote can secure]]. Peer prediction gives an honest reporter a reason to work. It isn't a security budget.

### Mixing In a Little Ground Truth

If you can check *some* answers, how should you spend the checks?

- **Use them to kill lazy equilibria.** In the 2013 model, adding one trusted rater who is sometimes picked as the peer, with any probability above zero, means that "nobody works" is no longer an equilibrium ([Theorem 10](https://arxiv.org/pdf/1303.0799.pdf)).
- **Or drop the peers.** Gao, Wright and Leyton-Brown compare peer prediction plus spot checks with spot checks alone: pay a flat fee, and score only the tasks you check. Under their conditions, the simple version needs *fewer* checks to make honest work the best choice. The peers bring a lazy equilibrium with them, and the checks have to pay for removing it.

**Worked example** (mine, for the simple version). Checking costs a rater 1 cent of effort. A checked task pays \$5 per point of agreement minus chance, measured against the truth. Honest work earns $0.90 - 0.824 = 0.076$ points, or 38 cents. So spot-checking about one task in 38 already makes work worth it.

For a network this is the practical advice: **if you can plant or verify even 3% of the tasks, start there.** Planted errors, attention tests and audits are covered in [[Verifier's Dilemma and Watcher Incentives]].

The two can be combined well. Zhao, Chen and Zhou plant known "flags" and pay verifiers by comparing reports, so no dispute round is needed ([arXiv 2406.01794](https://arxiv.org/html/2406.01794v5)). Every honest action has a profit margin of $\delta$ and payments stay within $\pm N$. It tolerates $\frac{\delta}{2N}(n-1)$ malicious verifiers. In their example $\delta = 0.2$ and $N \approx 7.2$, so 100 verifiers tolerate *one* (my arithmetic). Honest reporting is cheap to buy, and robustness isn't.

### What Networks Run Instead

*Deployed systems use output agreement with money at stake. It works to the extent that honest nodes see nearly the same thing.*

| System | Rule | What it relies on |
|---|---|---|
| **SchellingCoin** (2014 proposal) | Commit, reveal, pay the middle half | Nobody controls half. Buterin also warns of "micro-cheating", many small nudges in one direction |
| **Flare's price oracle** | Pays reports close to the weighted median. As of May 2023 its sister network Songbird paid 70% to a narrow band and 30% to a wider one, and the share of providers rewarded rose from about 25% to 66% ([report](https://medium.com/flarenetwork/flare-analytics-report-02-reviewing-the-impact-of-the-secondary-ftso-reward-band-74f26acc188)) | A public price that everyone can see |
| **Bittensor's Yuma Consensus** | Clips each score to the highest value that at least half the stake supports ([docs](https://www.bittensor.com/docs/internals/consensus)) | An honest majority of stake that actually evaluates |
| **UMA, Kleros, Augur** | Vote with the majority or lose something | Juries and forks, in [[Subjective Slashing and Dispute Resolution]] |

**Worked example, Yuma clipping.** Three validators with stakes 40, 35 and 25 score a service 0.2, 0.3 and 0.8. At least 50% of stake supports 0.3 (35 + 25), and only 25% supports 0.8. The consensus is 0.3 and the third validator's 0.8 is cut to 0.3. If the third one is an insider inflating a friend, the rule has worked. If it is the only one that noticed a great new service, the rule has taught it to keep quiet. From inside the system the two look the same.

That is the output-agreement problem from the start of this note. Medians are robust to a dishonest minority because they ignore minorities, including the informed ones.

**When is that fine?** When honest reports are nearly identical, like a liquid price, the chance that an honest peer agrees is far above half, and hiding what you saw doesn't pay. When honest reports differ, as with quality, harm or intent, it isn't fine.

```mermaid
flowchart TD
    A{Can the answer be proved?} -->|yes| P[Use a proof or re-execution]
    A -->|no| B{Can you check a few percent,<br/>or plant known cases?}
    B -->|yes| S[Flat fee plus spot checks]
    B -->|no| C{Do honest reporters see<br/>nearly the same thing?}
    C -->|yes| M[Median with stake and commit-reveal]
    C -->|no| D{Many similar tasks,<br/>independent raters?}
    D -->|yes| K[Agreement minus chance, or DMI]
    D -->|no| J[Jury, reputation, or a trusted party]
    M --> V{Is a lie worth more than<br/>the rewards and stake?}
    K --> V
    V -->|yes| X[Cap the value at risk]
```

*The chart is my summary of the sections above.*

## ***Where It Is Now***

---

*As of December 26, 2026: solid theory, thin evidence with people, little use in production, and a sudden second life with language models.*

- **Human evidence is still weak.** The best-known test ran a two-answer game with 2,031 Mechanical Turk workers. In the first of its four peer-prediction designs, about 46% of games ended with everyone giving the same uninformative answer, up from 8% at the start, and fewer than 4% ended truthful. With a flat fee and no comparison, two thirds of players were truthful throughout ([Gao et al., 2014](https://econcs.seas.harvard.edu/resource/gaoec14pdf)). A recent survey by Lehmann finds the evidence on truth-telling "limited and generally weak", and blames complexity: people can't respond to incentives they don't understand ([survey](https://arxiv.org/pdf/2409.07277)).
- **Models judging models.** A paper at ICLR 2026 scores a model's answer by how much it helps a *small* model predict another model's answer. It holds up against deceptive models over 100 times the judge's size. Asking a model to act as judge does worse than guessing at gaps of 5 to 20 times. The proofs cover one deceiver at a time, not collusion ([arXiv 2601.20299](https://arxiv.org/html/2601.20299v1)). See [[LLM Evaluation and Benchmarks]] and [[Reward Models and Process Supervision]].
- **Truth serum as a training signal.** An August 2026 paper uses it to reward a small model for not flattering the user. Answers that flip under pressure fell from 23% to 4%, from one run per setup. Its authors add a warning worth keeping: "Our results say nothing about correctness" ([arXiv 2608.25267](https://arxiv.org/pdf/2608.25267)).
- **Agent swarms: the limits, measured.** Witt and Klinger (December 2026) pay language-model agents by excess agreement. When all six agents rotate their answer labels, group accuracy falls from 80.8% to 1.4% and the peer score doesn't move at all. In a short live test the payment rule made no clear difference to accuracy ([arXiv 2612.14735](https://arxiv.org/html/2612.14735v1)).
- **Auditing for cheap signals.** *Speakeasy* (Yu and Zhang, NeurIPS 2026) adds an audit to any peer-prediction rule. Its abstract says that several classic rules stop being truthful once raters can ask a language model, and that the audit restores them on a set of ICLR reviews ([abstract](https://neurips.cc/virtual/2026/poster/155068)). I could read only the abstract, because arXiv's fetch limit was reached.
- **Rankings.** Chen, Feng, Schoenebeck and Yu show that paying for pairwise agreement between *rankings* is truthful for a broad family of models, even for raters who dislike risk ([arXiv 2611.08366](https://arxiv.org/pdf/2611.08366), November 2026).
- **One rater, many copies.** A September 2026 preprint by Zachary Robertson replaces peers with repeated runs of the same worker. It needs the runs to be independent draws ([arXiv 2609.20789](https://arxiv.org/abs/2609.20789); I read the abstract and a [third-party summary](https://pith.science/paper/2609.20789)).
- **In networks.** I found research designs and no large live oracle that pays by peer prediction. A search can miss one.

## ***Trade-offs & Open Problems***

---

*The method turns "is it true?" into "is it informative about the others?". Those are close when raters are independent and disinterested, and far apart when they aren't.*

- **Informative isn't true.** If all raters share a bias, they are paid in full for reporting it. No comparison between raters can find an error they have in common.
- **Independence is the hidden requirement.** Three model-based checkers built on one base model are nearly one rater. So are ten price reporters reading one exchange. The proofs assume differences that a network has to create on purpose.
- **Simple or strong.** DMI has the best guarantee, and few people could say why it pays what it pays. Output agreement is easy to explain and rewards the wrong thing. Software agents may change this balance, since they can be tuned to a formula. That also makes them better at finding its holes.
- **Noise in the payments.** With few tasks, a multi-task score is mostly luck. In the simulated example, honest work earns 0.0037 per round of four tasks on a scale where one good round can pay 1. Risk-averse operators may prefer a flat fee.
- **Relabeling.** If everyone calls *good* "bad", most schemes pay the same. In practice a few known answers or the plain meaning of words fixes it. A coordinated attacker can still use it to hide.
- **Who sets the statistics?** The older designs need base rates, and some new ones need sensor sensitivities. Whoever sets those parameters can bias the outcome, which makes them a governance target ([[DAO Governance Attacks]]).
- **Privacy against audit.** Commit-reveal stops copying, and it also delays the data. For a fast price feed that delay is a cost. For slow-changing facts it doesn't stop copying at all.

## ***Resources***

---

*Start with the 2005 paper for the idea, the 2014 experiment for the doubts, and the 2016 critique before using any of it.*

**Foundations**
- [Strictly Proper Scoring Rules, Prediction, and Estimation](https://apps.dtic.mil/sti/pdfs/ADA459827.pdf), Gneiting and Raftery, technical report, 2004.
- [Eliciting Informative Feedback: The Peer-Prediction Method](https://nmiller.web.illinois.edu/documents/research/elicit.pdf), Miller, Resnick, Zeckhauser, Management Science, 2005.
- [A Bayesian Truth Serum for Subjective Data](https://stafforini.com/works/prelec-2004-bayesian-truth-serum/), Prelec, Science, 2004 (abstract read); [Creating Truth-Telling Incentives with the Bayesian Truth Serum](https://nel.mit.edu/wp-content/uploads/2016/10/creating-truth-telling.pdf), Weaver and Prelec, 2013.
- [A Robust Bayesian Truth Serum for Small Populations](https://econcs.seas.harvard.edu/resource/witkowskiaaai12pdf), Witkowski and Parkes, AAAI 2012.

**Many tasks**
- [Crowdsourced Judgement Elicitation with Endogenous Proficiency](https://arxiv.org/pdf/1303.0799.pdf), Dasgupta and Ghosh, 2013.
- [Informed Truthfulness in Multi-Task Peer Prediction](https://arxiv.org/pdf/1603.03151), Shnayder, Agarwal, Frongillo, Parkes, 2016.
- [Dominantly Truthful Multi-task Peer Prediction with a Constant Number of Tasks](https://arxiv.org/pdf/1911.00272), Kong, 2019.

**Doubts, coalitions and evidence**
- [Trick or Treat: Putting Peer Prediction to the Test](https://econcs.seas.harvard.edu/resource/gaoec14pdf), Gao, Mao, Chen, Adams, 2014.
- [Peer-Prediction Makes Things Worse](https://arxiv.org/pdf/1606.07042), Gao, Wright, Leyton-Brown, 2016.
- [Putting Peer Prediction Under the Micro(economic)scope](https://arxiv.org/pdf/1603.07319), Kong, Ligett, Schoenebeck, 2016.
- [Mechanisms for Making Crowds Truthful](https://arxiv.org/pdf/1401.3451), Jurca and Faltings, JAIR 2009.
- [Mechanisms for Belief Elicitation Without Ground Truth](https://arxiv.org/pdf/2409.07277), Lehmann, survey.

**Oracles and networks**
- [SchellingCoin](https://blog.ethereum.org/2014/03/28/schellingcoin-a-minimal-trust-universal-data-feed), Buterin, Mar 2014.
- [Peer-Prediction in the Presence of Outcome Dependent Lying Incentives](https://www.ijcai.org/proceedings/2020/18), Goel, Filos-Ratsikas, Faltings, IJCAI 2020; [preprint](http://www.arisfilosratsikas.com/papers/decentralized_oracles.pdf).
- [A Truth-Inducing Sybil Resistant Decentralized Blockchain Oracle](https://www.eecg.toronto.edu/~veneris/BRAINS20202.pdf), 2020.
- [It Takes Two](https://arxiv.org/html/2406.01794v5), Zhao, Chen, Zhou.
- [Manipulation-Resistant Oracles via Continuous Peer Prediction](https://arxiv.org/pdf/2610.35888), Song et al., Oct 2026.
- Bittensor: [Yuma Consensus](https://www.bittensor.com/docs/internals/consensus), [validating](https://www.bittensor.com/docs/guides/validating), [weight copying](https://guides.learnbittensor.org/learn/weight-copying-in-bittensor), [commit-reveal](https://guides.learnbittensor.org/concepts/commit-reveal).

**Language models**
- [Truthfulness Despite Weak Supervision](https://arxiv.org/html/2601.20299v1), ICLR 2026.
- [Mitigating LLM Sycophancy: Bayesian Truth Serum Approach](https://arxiv.org/pdf/2608.25267), Mytsyk, Zhang, Krishnamurthy, Aug 2026.
- [Governing AI Agent Swarms via Cost-Aware Multi-Task Peer Prediction](https://arxiv.org/html/2612.14735v1), Witt and Klinger, Dec 2026.
- [Speakeasy](https://neurips.cc/virtual/2026/poster/155068), Yu and Zhang, NeurIPS 2026 (abstract read).
- [Information Elicitation by Ordinal Agreement](https://arxiv.org/pdf/2611.08366), Chen, Feng, Schoenebeck, Yu, Nov 2026.

## ***Related Notes***

---

*The systems that depend on unverifiable reports, and the attacks on them.*

- [[Verifier's Dilemma and Watcher Incentives]] — getting people to check when nobody seems to cheat, with planted errors.
- [[Subjective Slashing and Dispute Resolution]] — juries, forks and other ways to judge what can't be proved.
- [[Optimistic Oracles and Challenge Windows]] — accept unless disputed.
- [[Prediction Market Resolution]] — an oracle question with a large prize attached.
- [[Bribery and Commitment Attacks on Consensus]] — buying reports, including the P + ε attack on Schelling votes.
- [[Rational Fault Tolerance]] — protocols for nodes that follow their interest.
- [[Restaking and Shared Security]] — deposits as the backing for services like these.
- [[DAO Governance Attacks]] — capturing the votes that set the parameters.
- [[Proofs of Storage and Retrievability]] — replacing "was it stored?" with a proof.
- [[Byzantine Fault Tolerance]] and [[Failure Models]] — agreement, and why independence matters.
- [[Onchain Threat Monitoring and Shared Blocklists]] — another job where reports are hard to grade.
- [[LLM Evaluation and Benchmarks]] and [[Reward Models and Process Supervision]] — where the language-model side continues.
